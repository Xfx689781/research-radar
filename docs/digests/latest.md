# Research digest · 2026-12-11
<!-- {% raw %} -->

New papers posted from about 2026-12-10 to 2026-12-11 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)** (Computational and systems biology): Scientists often build models of how biological systems change over time by assuming a set of equations in advance. This paper tests a different approach that searches for the equations directly from data, and checks how well it can rediscover known models when measurements are noisy, sparse, or taken infrequently. The authors report that how often data is collected mattered most for recovering the correct equations.
- **[TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)** (Computational and systems biology): Cells control which genes are switched on through regulatory proteins called transcription factors, and mapping which factor controls which gene is a central problem in biology. This paper presents a computer method, TopGAE, that tries to rebuild these maps from noisy single-cell gene activity measurements, starting from an incomplete prior map of likely links. The authors report that it performed best among eight compared methods on their benchmark datasets, including simulated data and human embryonic stem cell perturbation experiments.
- **[Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)** (Combinatorics): This paper is about a family of highly symmetric networks, built from arithmetic over finite fields, whose "girth" (the length of the shortest cycle) is conjectured to follow an exact formula. The author shows that this formula holds in the special case where the underlying field has characteristic 2, which is the case where arithmetic is done modulo 2. The general conjecture, made in 1995, remains open.

## Probability

### [Convergence of Particle Systems to the Porous Medium Equation in the Full Moderate Interaction Regime](https://arxiv.org/abs/2612.15945)
*Inwon Kim, Sangmin Park* · `math.AP` · arXiv:2612.15945v1 · relevance 0.22

- **In one sentence**: This paper proves convergence of interacting particle systems with anti-crowding (pressure-like) interactions to the porous medium equation and related free-boundary problems in the joint limit of many particles and short interaction range, claiming the optimal scaling in both parameters.
- **In plain words**: The paper studies systems of many particles that push away from crowded neighbors, so they resist piling up. When the number of particles becomes very large and the distance over which they interact becomes very small, the overall particle density is known to follow a spreading-type equation with a moving edge. The authors show this limit holds under the best possible relation between the particle count and the interaction range.
- **Why it matters**: Getting the sharpest relation between particle number and interaction range matters for justifying the continuum equations that model crowding and pressure. The abstract does not say what applications or follow-up results it directly enables, so its wider significance is uncertain from this text alone.
- **Background needed**: - Interacting particle system: many random particles whose motion depends on their neighbours.
- Macroscopic limit: the description of the system when the particle count goes to infinity and the interaction range shrinks to zero.
- Porous medium equation: a diffusion equation where density spreads but cannot exceed a set level, so it has degenerate behaviour and a free boundary.
- Relative entropy and free energy: measures of how far the particle distribution is from a reference (Gibbs) distribution; a dissipation estimate shows this distance shrinks over time.
- Gradient flow: a process that moves steadily downhill along an energy landscape.
- Prior work: Oelschläger (1985) pioneered this line; Serfaty and Bresch–Jabin–Wang developed the modulated energy method used here. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study interacting particle systems that exhibit anti-crowding effects by pressure from nearby neighbors. The particle distribution then converges to degenerate diffusion and free-boundary problems in the macroscopic limit, where the number of particles $N$ goes to infinity and interaction length $\varepsilon$ tends to zero. Our results establish the optimal version of convergence results in terms of $N$ and $\varepsilon$, which have been actively pursued since the pioneering work of Oelschl\"{a}ger [Z. Wahrsch. Verw. Gebiete 69 (1985), 279--322]. Our approach builds on the notion of generalized modulated free energy, which approximates the relative entropy between the particle distribution and a modulated Gibbs measure. The core of our argument is then a dissipation estimate of this energy along the particle flow, taking advantage of its gradient flow structure. Our approach is inspired by the work of Oelschl\"{a}ger as well as the modulated (free) energy method of Serfaty and Bresch--Jabin--Wang.

</details>

### [Propagation of chaos for normalized Gaussian attention: noncompact laws and joint limits](https://arxiv.org/abs/2612.16942)
*Soumya Ganguly, Anirvan M. Sengupta* · `math.PR` · arXiv:2612.16942v1 · relevance 0.20

- **In one sentence**: Establishes well-posedness, Wasserstein stability, and propagation of chaos (particles behaving as independent copies of a mean-field limit) for a normalized Gaussian attention dynamics on R^d, across discrete and continuous time and several joint limits, with explicit conditions on inverse temperature and an empirical Bayes application.
- **In plain words**: The paper studies a system of many interacting particles that move under a softmax-style "attention" rule, where each particle is pulled toward others with weights set by Gaussian similarity. It asks when, as the number of particles grows, the system behaves like a single predictable average (propagation of chaos), and under which conditions on the starting distribution and a temperature-like parameter this holds. The abstract reports sharp approximation bounds and convergence results for several classes of starting distributions, and also applies the analysis to estimating a hidden signal from noisy data using a Bayesian method.
- **Why it matters**: Attention is the core operation in modern transformer models, and viewing it as an interacting particle system offers a mathematical lens on why it behaves as it does at scale. The text is a long abstract with many specific results, so its practical reach beyond the stated settings is something a reader should check against the full paper rather than assume.
- **Background needed**: - Interacting particle system: many objects whose motion depends on each other; here, points in space pulled by attention weights.
- Propagation of chaos: as particle count grows, any few particles become statistically independent and follow a single limiting law.
- Wasserstein distance: a way to measure how far apart two probability distributions are, roughly the cost of moving mass to reshape one into the other.
- Inverse temperature: a parameter controlling how sharply the attention weights concentrate on nearby particles; higher means sharper.
- Well-posedness: the system has a unique solution that depends continuously on the initial data.
- Empirical Bayes: estimating a prior from the data itself, then using it to compute posterior estimates.
- Stopping rule: a rule for when to halt an iterative procedure, here used to control estimation error. · level: research-level

<details><summary>Original abstract</summary>

We study propagation of chaos for normalized Gaussian attention on R^d in discrete and continuous time. For initial laws with finite first moment, we prove global well-posedness, quantitative Wasserstein stability, and fixed-bandwidth propagation of chaos. We give sharp empirical approximation bounds in truncated Wasserstein distances for laws with bounded first moment. We obtain quantitative propagation of chaos in joint limits where particle number, inverse temperature, and time may grow. Admissible inverse-temperature ranges depend on the initial law and improve for compactly supported and Gaussian laws, certain orthogonal products, and Gaussian mixtures. Results include uniform-in-time convergence for compactly supported laws at fixed bandwidth and for products of uniform laws on positive-dimensional spheres at logarithmic inverse temperatures. For Gaussian laws, we obtain convergence on polynomially growing time intervals and uniform-in-time convergence of the maximum coupled trajectory error under explicit conditions. For atomic, mixed, and singular continuous initial laws, propagation of chaos holds on bounded rescaled time intervals for arbitrary vanishing bandwidths. Conversely, for every such initial law, the maximum particle displacement vanishes in mean and almost surely when inverse temperature grows sufficiently rapidly relative to particle number. We give dimension-dependent conditions for failure of chaos for Gaussian and spherical laws. For empirical Bayes estimation, we prove quantitative reconstruction and posterior-mean bounds for Gaussian priors with arbitrary covariance. We construct data-dependent stopping rules and determine optimal orders of reconstruction error and excess squared risk among common scalar stopping rules for positive-definite anisotropic and intermediate-rank priors, including dependence on the admissible stopping horizon.

</details>

## Differential geometry

### [Minimal surfaces associated with stable harmonic convex mappings](https://arxiv.org/abs/2612.16103)
*B. Bhowmik, S. Majee* · `math.DG` · arXiv:2612.16103v1 · relevance 0.26

- **In one sentence**: The paper shows that minimal surfaces built as graphs over the range of stable harmonic convex mappings, and their associated surfaces obtained by a convolution operation, are graphs over convex domains and hence globally area-minimizing.
- **In plain words**: The paper studies "minimal surfaces," which are the soap-film-shaped surfaces that take up the least area for their boundary. It starts from a surface drawn as a graph over the image of a special kind of planar map, and it generates new surfaces from it by a mathematical blending operation. The authors show that these new surfaces remain well-behaved graphs over convex regions, so they are guaranteed to be the least-area choice, and they give some explicit examples.
- **Why it matters**: Results that guarantee a surface is globally area-minimizing are rare and useful, since local minimality alone is much weaker. The link between harmonic mappings and minimal surfaces is a established research theme, so the work extends a known line of results; the text itself does not indicate wider applications.
- **Background needed**: - Minimal surface: a surface with locally zero mean curvature, like a soap film; globally area-minimizing means it has the least area among all surfaces with the same boundary.
- Graph over a domain: a surface described as z = f(x, y) over a region in the plane.
- Harmonic mapping: a map between planes whose coordinate functions satisfy Laplace's equation; harmonic maps are linked to minimal surfaces via the Weierstrass-type representations.
- Convex domain: a region where any segment joining two points stays inside it.
- Stable harmonic mapping: one that is locally optimal under small perturbations, in the sense of second-variation of energy.
- Convolution operation: a way of combining two functions by sliding and averaging one over the other, here used to produce new associated surfaces. · level: research-level

<details><summary>Original abstract</summary>

We prove that if a minimal surface $X$ is represented as a graph over the range of a stable harmonic convex mapping, then the minimal surfaces generated from $X$ by means of a certain convolution operation are graphs over convex domains, and therefore, are globally area-minimizing. We also derive that all associated minimal surfaces of a minimal graph over the range of stable harmonic convex mappings are globally area-minimizing. Furthermore, we generate examples of stable harmonic convex mappings and associated globally area-minimizing surfaces.

</details>

### [A class of compact complex manifolds covered by Lie groups](https://arxiv.org/abs/2612.16757)
*Kexiang Cao, Fangyang Zheng* · `math.DG` · arXiv:2612.16757v1 · relevance 0.18

- **In one sentence**: The paper gives necessary and sufficient conditions for simply-connected solvable Lie groups with an abelian codimension-two ideal and a complex structure (in the non-abelian quotient case, step 2 or 3) to admit cocompact lattices, across the generic, half-generic, degenerate, and J-invariant cases.
- **In plain words**: The paper studies a certain family of smooth shapes of even real dimension that carry a complex structure, a way of making the space behave like complex numbers locally. It asks when such a shape can be quotiented by a discrete symmetry group to produce a compact (finite-sized, closed-off) complex manifold. For each of the three kinds of complex structure in this family, the authors state a precise condition that decides whether this is possible.
- **Why it matters**: Compact complex manifolds built from Lie groups are a classic testing ground in complex geometry, since they give explicit examples of compact complex spaces. The text does not say how far the results reach beyond this family, so their wider significance is unclear from the abstract alone.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations, with an algebra of infinitesimal motions (the Lie algebra).
- Solvable and nilpotent: increasingly tame ways a Lie algebra can be built from commutators; "step" measures how many layers of commutators are needed.
- Abelian ideal of codimension two: a subspace whose elements commute with each other and which is preserved by the whole algebra, leaving a two-dimensional remainder.
- Complex structure J: a linear map on the tangent space with J squared equal to minus one, which makes the space locally look like complex coordinates.
- Cocompact lattice: a discrete subgroup whose quotient is compact, giving a compact manifold.
- Complex solvmanifold: a compact complex manifold obtained as a quotient of a solvable Lie group. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a simply-connected Lie group of real dimension $2n$, whose Lie algebra $\g$ contains an abelian ideal $\aaa$ of codimension two and admits a complex structure $J$. We study the existence of cocompact lattices in $G$ when $\g/\aaa$ is non-abelian, in this case $\g$ is not nilpotent but is solvable of step at most $3$. Cao and Zheng studied the complex structures $J$ on such $\g$ and divided them into three cases when $J\aaa \neq \aaa$: the generic, the half-generic, and the degenerate cases. When $J\aaa = \aaa$, the situation is simpler and was studied by Guo and Zheng earlier. For each type of $J$, we give in this paper the necessary and sufficient condition for $G$ to admit a cocompact lattice. We will discuss the biholomorpism type of $(G,J)$ and the topology of the compact quotients, and will also give a number of explicit examples. They form a special class of complex solvmanifolds of step $2$ or $3$.

</details>

## Partial differential equations

### [Global Well-Posedness for the Quintic Neumann Wave Equation in the 3D Friedlander Model](https://arxiv.org/abs/2612.15869)
*Len Meas* · `math.AP` · arXiv:2612.15869v1 · relevance 0.17

- **In one sentence**: The paper proves global-in-time well-posedness in the energy space for the defocusing energy-critical quintic wave equation with Neumann boundary conditions on the 3D Friedlander cylindrical model domain, using dispersive/Strichartz estimates, Neumann elliptic regularity, localized Morawetz multipliers, and boundary trace estimates.
- **In plain words**: This is about how a wave, such as a ripple or vibration, moves inside a region with a curved, cylinder-like wall, where the wall reflects it without letting anything leak out. The authors show that, for a particular nonlinear wave equation in this setting, solutions with finite energy exist and stay well-behaved for all time rather than blowing up. They do this by combining several estimates from analysis, including ones that control how waves spread and how they behave at the boundary.
- **Why it matters**: Global existence results for nonlinear waves at the critical energy level are technically hard, and extending them to domains with boundaries tests how far the existing tools reach. The text does not discuss applications, so any wider connection is uncertain; the work is best seen as a contribution to the mathematical theory of wave equations on curved domains.
- **Background needed**: - Wave equation: a rule describing how vibrations or disturbances spread over time.
- Nonlinear wave equation: the wave's behavior feeds back on itself, so the rule includes a power term (here, a quintic, fifth-power term).
- Well-posedness: solutions exist, are unique, and depend continuously on the starting data.
- Energy space: the class of starting conditions with finite energy, which is the natural setting for the problem.
- Energy-critical: the nonlinearity is at the borderline where energy alone controls the solution; this is what makes the global result delicate.
- Defocusing: the nonlinear term tends to spread waves out rather than concentrate them, which helps prevent blow-up.
- Neumann boundary condition: the rate of change perpendicular to the wall is set to zero, so the wall reflects rather than absorbs.
- Friedlander model: a standard test domain, a half-space with a cylindrical-type geometry in the x, y, z coordinates.
- Strichartz estimates and Morawetz multipliers: standard analytic tools that bound how waves disperse and how their energy moves in space. · level: research-level

<details><summary>Original abstract</summary>

We establish global-in-time well-posedness in the energy space $\mathcal{H}^1_N(\Omega) \times L^2(\Omega)$ for the defocusing energy-critical quintic nonlinear wave equation with homogeneous Neumann boundary conditions in the three-dimensional Friedlander cylindrical model $\Omega = \big\{ \mathbf{x} = (x, y, z) \in \mathbb{R}^3 : x \geq 0, \; (y, z) \in \mathbb{R}^2 \big\}$ equipped with $\Delta = \partial_x^2 + (1+x)\partial_y^2 + \partial_z^2$, which serves as the canonical normal form for cylindrical convex boundaries. The proof combines sharp dispersive and Strichartz estimates without loss of derivatives \cite{Meas2026Neumann}, $L^p$ Neumann elliptic regularity, localized Morawetz multiplier arguments, and boundary trace estimates adapted from Burq, Lebeau, and Planchon \cite{BLP2008} and Burq and Planchon \cite{BP2009}.

</details>

### [Direct proofs of Harnack inequalities for elliptic and parabolic equations in double divergence form](https://arxiv.org/abs/2612.16117)
*Hongjie Dong, Seick Kim, Sungjin Lee* · `math.AP` · arXiv:2612.16117v1 · relevance 0.15

- **In one sentence**: The paper gives direct, compactness-free proofs of Harnack inequalities and Gaussian bounds for nonnegative solutions of elliptic and parabolic equations in double divergence form with Dini mean oscillation coefficients, and shows the L^1 Dini condition is strictly weaker than its L^p counterpart.
- **In plain words**: This is about mathematical equations that describe how quantities such as heat or concentration spread out and smooth over space and time. The Harnack inequality says that a positive solution cannot vary too wildly from one nearby point to another. The authors prove these results with more direct arguments that avoid some heavier machinery, and they give alternative proofs of Gaussian bounds, which describe how a spreading source looks over time.
- **Why it matters**: Harnack inequalities are foundational tools in the theory of partial differential equations, so simpler proofs can make the theory easier to use and extend. The text also reports a counterexample separating two versions of a regularity condition, which clarifies how weak the assumptions can be; the broader impact beyond this area is not stated in the text.
- **Background needed**: - Partial differential equations (PDEs): equations relating a function to its rates of change in space and time.
- Elliptic vs. parabolic equations: elliptic ones describe steady states (no time), parabolic ones describe evolution such as heat flow.
- Double divergence form: a specific structured way of writing the equation's operator.
- Nonnegative solution: a solution that never takes negative values.
- Harnack inequality: a bound saying positive solutions are comparable at nearby points.
- Dini mean oscillation: a mild regularity condition on how much the coefficients vary locally, weaker than continuity.
- Fundamental solution: the basic solution produced by a point source; Gaussian bounds control its size.
- Compactness argument: a proof technique using limits of sequences of functions. · level: research-level

<details><summary>Original abstract</summary>

We give direct proofs of the Harnack inequalities for nonnegative solutions of elliptic and parabolic equations in double divergence form without relying on the theory of normalized adjoint solutions or compactness arguments. The coefficients are assumed to have Dini mean oscillation, only in the spatial variables in the parabolic case. We also give alternative proofs of Gaussian bounds for the fundamental solution. The proof of the upper bound uses only an exponential decay estimate and the semigroup property and applies equally to systems. We also construct a counterexample showing that the $L^1$ Dini mean oscillation condition is strictly weaker than its $L^p$ counterpart for every $p>1$.

</details>

## Harmonic analysis

### [A Bridging Identity Between the Group Fourier Transform and the Strichartz Fourier Transform on the Heisenberg Group](https://arxiv.org/abs/2612.17219)
*R. Lakshmi Lavanya* · `math.CA` · arXiv:2612.17219v1 · relevance 0.13

- **In one sentence**: The paper proves a pointwise identity linking the classical Weyl transform and the Strichartz Weyl transform, specialises it to the operator-valued group Fourier transform and the Strichartz Fourier transform on the Heisenberg group, and uses it to transport known results in both directions, including sharp Bochner-Riesz thresholds for the sublaplacian.
- **In plain words**: This paper is about two ways of decomposing functions on a particular curved mathematical space, the Heisenberg group, which is a standard setting for studying waves and quantum-style position and momentum. The authors show a precise formula connecting the classical transform and a newer one (the Strichartz transform), where earlier work had only linked their sizes. Because of this link, facts proved for one transform can be carried over to the other, and the authors use this to re-derive several known results more simply.
- **Why it matters**: The identity gives a shared route between two transforms that were previously studied separately, so results proved on one side can be read off on the other. The text presents this as a tool for transferring results rather than as a new headline theorem; its wider impact beyond harmonic analysis is not discussed.
- **Background needed**: - Fourier transform: a way of rewriting a function in terms of frequencies; generalised here to non-commutative groups.
- Heisenberg group: a non-commutative group that models position-momentum structure, central to quantum mechanics and analysis.
- Group Fourier transform (GFT): the operator-valued version of the Fourier transform on such a group.
- Strichartz Fourier transform (SFT): a different transform on the same group, built from the Weyl transform, used in the analysis of dispersive equations.
- Weyl transform: a map from functions to operators that underlies both transforms.
- Hardy/Ingham theorems, Pitt and Paley inequalities, Bochner-Riesz thresholds: classical results on decay, weighted norms and multiplier boundedness that the paper transports between the two sides.
- Sublaplacian: the natural second-order differential operator on the Heisenberg group. · level: research-level

<details><summary>Original abstract</summary>

We record a pointwise identity relating the classical Weyl transform and the Strichartz Weyl transform, and show that it specialises to an analogous identity relating the classical, operator-valued group Fourier transform(GFT) on the Heisenberg group to the Strichartz Fourier transform(SFT). This sharpens the previously known relation between these two transforms, which held only at the level of squared norms. This bridging identity transports results in both directions. From the GFT-side, it yields simplified, unified proofs of existing SFT results, including Hardy's and Ingham's theorems. It also yields a kernel-free proof that Strichartz Fourier multiplier operators coincide with classical joint spectral multipliers, recovering the $L^p$-boundedness and translation-invariance results of Dasgupta and Gulia without the explicit convolution-kernel computation. The same mechanism yields a positivity transfer and a weighted Plancherel identity linking the SFT to Sobolev norms. Conversely, the same identity transports a family of weighted norm inequalities for the SFT, including Pitt's inequality, a Heisenberg-Pauli-Weyl uncertainty principle, and Paley's inequality, into corresponding statements for the GFT, previously unavailable outside the case $p=q=2$. We carry both the classical and the recent sharp Bochner-Riesz boundedness thresholds for the sublaplacian to the SFT-side, where this result was previously obtained via the Strichartz Weyl transform. We show that interpolation, the natural argument available on the SFT- side alone, cannot reproduce the sharp threshold. We do not reprove the existing theorems on either side. Our contribution is the bridging identity itself, and the two-directional transport of results between the group Fourier transform and the Strichartz Fourier transform.

</details>

### [Strong comparison principles for the homogeneous fractional $p$-Laplace equation and applications](https://arxiv.org/abs/2612.16154)
*Jiang Li, Zhuang Wang* · `math.AP` · arXiv:2612.16154v1 · relevance 0.11

- **In one sentence**: The paper proves a strong comparison principle for fractional p-harmonic functions (solutions of a nonlocal, nonlinear generalization of the Laplace equation), and uses it for three applications concerning maxima, gradients, and Lipschitz rigidity.
- **In plain words**: The paper studies a family of "smooth-as-possible" balanced functions governed by a nonlocal rule, where the value at each point depends on values across the whole space rather than only nearby points. It shows that if one such function lies below another and they touch at a single point inside a region, then they must coincide everywhere. The authors then use this rule to answer three related questions about when maxima, gradients, and slopes of these functions behave in controlled ways.
- **Why it matters**: Comparison principles are basic tools in the theory of partial differential equations, so a strong version for this nonlocal, nonlinear setting is a useful structural fact. The text does not indicate wider consequences beyond the three listed applications, so further impact is unclear from this text alone.
- **Background needed**: - Laplace equation: the basic equation whose solutions are "harmonic" (balanced, with no local peaks or dips).
- p-Laplacian: a nonlinear version of the Laplace equation, with an exponent p controlling the nonlinearity.
- Fractional (nonlocal) operators: rules where a point's behaviour depends on values far away, typically weighted by a power s between 0 and 1.
- Comparison principle: if one solution lies below another and they agree at one point, they must agree everywhere.
- Sobolev-type spaces W^{s,p}: classes of functions with controlled fractional smoothness and integrability.
- Lipschitz function: a function whose slope is bounded. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish a strong comparison principle for fractional $p$-harmonic functions. More precisely, for $n\ge1$, $0<s<1$, $1<p<\infty$ and a nonempty open set $\Omega\subset\mathbb R^n$, let \[ u,v\in W^{s,p}_{\mathrm{loc}}(\Omega) \cap L_{sp}^{p-1}(\mathbb R^n), \qquad u\le v\quad\text{a.e. in }\mathbb R^n, \] be fractional $p$-harmonic functions in $\Omega$. We prove that if $u(x_0)=v(x_0)$ at some $x_0\in\Omega$, then $u=v$ almost everywhere in $\mathbb R^n$ and pointwise in $\Omega$. {Furthermore, we present three applications of our comparison principles. First, we give a necessary and sufficient condition for finite maxima of fractional \(p\)-harmonic functions to remain fractional \(p\)-harmonic. Second, we establish a maximum principle for the gradients of fractional $p$-harmonic functions. Third, we establish an affine rigidity result for Lipschitz fractional \(p\)-harmonic functions attaining their Lipschitz constant at two distinct points, with at least one of the points lying in \(\Omega\).

</details>

## Complex analysis

### [Rouch\'e's theorem for meromorphic functions: two proofs and a pointwise caveat](https://arxiv.org/abs/2612.15893)
*Marco C. Mandap (Bulacan State University)* · `math.CV` · arXiv:2612.15893v1 · relevance 0.11

- **In one sentence**: Gives two complete proofs of a meromorphic version of Rouché's theorem (poles allowed inside the disk, analytic perturbation), reducing it to the holomorphic case by clearing poles with a polynomial, and explains why the naive pointwise boundary-inequality formulation fails without a normal-form hypothesis, illustrated by an elementary counterexample.
- **In plain words**: This paper is about a standard counting result in complex analysis: Rouché's theorem says that if one function is small compared with another on the edge of a circle, the two functions have the same number of zeros inside. The authors extend this to functions that may blow up (have poles) inside the circle, and give two independent proofs. They also show that a simple, pointwise version of the statement can be false, and give a small example that shows why.
- **Why it matters**: The result is a classical tool for locating roots of equations, so a careful extension to functions with poles is of interest to specialists. The text does not indicate connections beyond complex analysis, and the paper's main new content appears to be the clarification of the pointwise caveat rather than a new theorem.
- **Background needed**: - Holomorphic (analytic) function: a complex function differentiable everywhere in a region; it can be written as a power series locally.
- Meromorphic function: like holomorphic, but allowed to have isolated poles, points where its values blow up.
- Zeros and poles: a zero is a point where the function equals zero; the "divisor" records zeros (positive) and poles (negative) with multiplicities.
- Argument principle: the number of zeros minus poles inside a closed curve equals how many times the function's image winds around the origin.
- Contour integral: integral of a function along a closed loop in the complex plane, used to count zeros.
- Germ: the behaviour of a function near a single point, as opposed to its values on a whole set. · level: intermediate

<details><summary>Original abstract</summary>

Rouch\'e's theorem is usually stated for holomorphic functions: if $|g| < |f|$ on the boundary of a disk, then $f$ and $f+g$ have the same number of zeros inside. We give two complete proofs of the meromorphic zero-count form, in which $f$ may have poles inside the disk and $g$ is analytic, and in which the conclusion is the equality of the positive parts of the divisors. The first proof uses a homotopy of contour integrals and a contour-divisor bridge; the second uses a principal logarithm and the argument principle. Both reduce the meromorphic case to the analytic one by clearing the poles with an explicit polynomial. We then explain a pointwise caveat: the boundary inequality is a statement about values, while the divisor is germ-determined, and the naive pointwise formulation is false without a normal-form hypothesis. An elementary counterexample isolates the mechanism. We close with a survey of the argument principle and related Rouch\'e-type theorems.

</details>

### [Holomorphic retracts of Cartan domains of type IV](https://arxiv.org/abs/2612.15783)
*Gargi Ghosh, W{\l}odzimierz Zwonek* · `math.CV` · arXiv:2612.15783v1 · relevance 0.10

- **In one sentence**: The paper classifies, up to automorphism, all holomorphic retracts of the type IV Cartan domain (Lie ball) L_n and writes down the associated holomorphic retractions, showing each such retract is biholomorphic to a smaller Lie ball L_k or to a complex unit ball B_k with k at most n/2.
- **In plain words**: The paper studies a special bounded region in complex space, called the Lie ball, which is a higher-dimensional cousin of a disc. It asks which smaller regions sit inside it as "smooth, structure-preserving slices" that can be reached by a smooth map that folds the big region onto the slice without moving points already in it. The authors give a complete list of these slices and the folding maps, and show each slice is shaped like a smaller Lie ball or a smaller ball.
- **Why it matters**: This is a complete classification result for a specific family of domains in several complex variables, so it settles the question for this case rather than offering a partial step. Its wider connection is to the geometry of bounded symmetric domains and their automorphisms; the text does not discuss applications beyond that area.
- **Background needed**: - Complex analysis in several variables: functions of several complex numbers, and "holomorphic" meaning complex-differentiable in each variable.
- Holomorphic retract: a subregion S of a domain D such that a holomorphic map from D onto S leaves points of S fixed.
- Biholomorphic: two regions are equivalent if there is a holomorphic one-to-one onto map (with holomorphic inverse) between them.
- Cartan domains: a classical family of bounded, highly symmetric domains in complex space; type IV is the Lie ball.
- Unit ball B_k: the set of complex k-vectors with Euclidean length less than 1.
- Automorphism: a self-map of a domain that is biholomorphic onto itself; results are stated up to these symmetries. · level: research-level

<details><summary>Original abstract</summary>

Let $L_n$ denote the Cartan domain of type IV or Lie ball of dimension $n.$ In this article, we explicitly describe all holomorphic retracts (up to an automorphism) of $L_n$ and determine the associated holomorphic retractions. Any holomorphic retract $L_n$ is biholomorphic either to the lower dimensional Lie ball $L_k$ for $1\leq k \leq n$ or to the open unit ball $\mb B_k$ (with respect to the Euclidean norm) in $\mb C^k$ for $1\leq k \le \frac{n}{2}.$

</details>

## Operator algebras and spectral theory

### [The 2-local derivations of C$^{\ast}$-algebras and group algebras](https://arxiv.org/abs/2612.15620)
*Wenbo Huang, Jiankui Li, Shan Li* · `math.FA` · arXiv:2612.15620v1 · relevance 0.23

- **In one sentence**: The paper proves that every 2-local derivation on any C*-algebra or group algebra is an ordinary derivation.
- **In plain words**: The paper studies a rule for how "rates of change" can be assigned to the elements of certain mathematical systems built from operators or group actions. A 2-local derivation is a looser version of such a rule, one that only needs to behave correctly on any pair of elements at a time. The paper shows that this looser rule always turns out to be a full, standard derivation in these systems.
- **Why it matters**: The result settles a classification question for a broad class of algebras, which is the kind of structural fact specialists rely on. The provided text is only a one-sentence abstract, so its wider significance and techniques cannot be judged from it.
- **Background needed**: - Algebra: a collection of objects (here, operators or group elements) that can be added and multiplied.
- C*-algebra: a closed algebra of bounded operators on a Hilbert space, central to quantum physics and functional analysis.
- Group algebra: an algebra built from a group, where group elements are multiplied linearly.
- Derivation: a map that obeys the product rule, D(xy) = D(x)y + xD(y), the algebraic analogue of differentiation.
- k-local map: a map that agrees with a derivation on every set of k elements at a time, a weaker condition than being a derivation globally. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that every 2-local derivation on any C$^{\ast}$-algebra or group algebra is a derivation.

</details>

### [Ulam stability characterizes nuclearity for $C^*$-algebras](https://arxiv.org/abs/2612.17058)
*Jean Roydor* · `math.OA` · arXiv:2612.17058v1 · relevance 0.17

- **In one sentence**: The paper proves that a C*-algebra is Ulam stable with respect to von Neumann algebras exactly when it is nuclear, mirroring the known characterization of amenable discrete groups by strong Ulam stability.
- **In plain words**: The paper studies whether a mathematical object called a C*-algebra stays close to a true structure-preserving map when a map only approximately preserves multiplication. The authors show that this "approximate map stays near an exact one" property holds exactly for the nuclear C*-algebras, a well-behaved class. For algebras outside that class, they build approximate maps that cannot be corrected into exact ones, which shows the instability.
- **Why it matters**: It gives an operator-algebra version of a known link between stability of approximate maps and amenability for groups, and so places the nuclear class on a new footing. The text does not say what further consequences follow beyond this equivalence.
- **Background needed**: - C*-algebra: an algebra of bounded operators on a Hilbert space (a space of quantum-style measurements), closed under adjoints and norm limits.
- Nuclearity: a tameness condition on a C*-algebra, roughly that it can be approximated by simple finite-dimensional pieces in a consistent way.
- Ulam stability: whether an approximate solution (here, a map that almost preserves multiplication) is always close to an exact one.
- Von Neumann algebra: a C*-algebra closed in the weak operator topology, the setting for many quantum systems.
- Amenability: a property of groups that allows a kind of averaging; nuclear and amenable are the operator-algebra and group-theoretic analogues.
- Free group factor and local lifting property: specialized objects from the theory of von Neumann algebras and lifting of maps; the text uses them as tools without defining them. · level: research-level

<details><summary>Original abstract</summary>

We prove that a $C^*$-algebra is Ulam stable with respect to von Neumann algebras if and only if it is nuclear. This is the $C^*$-algebraic analogue of the characterization of amenability by strong Ulam stability for countable discrete groups. For nuclear $C^*$-algebras, we show that approximate $*$-homomorphisms almost preserve convex combinations in order to approximate them by linear maps. For each nonnuclear $C^*$-algebra $A$, we obtain a measure equivalence embedding of the free group factor $L(\mathbb F_\infty)$ into $A^{**}$. Using this embedding and the failure of the local lifting property for $C^*(\mathbb F_2\times\mathbb F_2)$, we construct almost multiplicative complete contractions from $A$ into a semifinite factor that witness instability.

</details>

## Algebra

### [Every finite-dimensional Lie algebra is a deformation of the abelian Lie algebra](https://arxiv.org/abs/2612.16475)
*A. L. Agore* · `math.RA` · arXiv:2612.16475v1 · relevance 0.22

- **In one sentence**: The paper shows that every n-dimensional Lie algebra arises as a complement of the subalgebra of formal vector fields vanishing at the origin in W_n, describes these as deformations of the abelian algebra of constant vector fields, and relates the linear case to right-symmetric algebras and relative Rota–Baxter operators.
- **In plain words**: The paper studies a classification-style question in algebra: how can all small "symmetry structures" (Lie algebras of a given dimension) be built from one standard object, the algebra of formal vector fields (smooth-style rules for flows in space, written as power series). The authors show that every structure of dimension n can be obtained by bending the simplest case, where all the fields are constant, using a map they call a deformation map. They also report related results for universal enveloping algebras and a negative result for finite-dimensional Hopf algebras.
- **Why it matters**: The result gives a single, explicit way to produce every Lie algebra of a fixed dimension from the abelian case, which is a structural statement about the whole class rather than a single example. The connections to pre-Lie and right-symmetric algebras and to Rota–Baxter operators suggest links to deformation theory and to other areas of algebra, though the text does not say how far these links extend.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that is antisymmetric and satisfies the Jacobi identity; it encodes infinitesimal symmetries.
- Abelian Lie algebra: one where all brackets are zero.
- Formal vector fields: vector fields whose coefficients are formal power series in n variables, over a field of characteristic zero.
- Subalgebra and complement: a complement of a subalgebra L_0 in W_n is a subalgebra K with W_n = L_0 ⊕ K as vector spaces.
- Deformation (Chevalley–Eilenberg cocycle): a way of slightly changing a bracket; the paper generalizes the 1-cocycle notion.
- Hopf algebra and universal enveloping algebra: algebraic structures built from Lie algebras; Hopf algebras also carry compatible multiplication and comultiplication.
- Pre-Lie (left-symmetric) and right-symmetric algebras, and Rota–Baxter operators: algebraic structures related to Lie brackets. · level: research-level

<details><summary>Original abstract</summary>

Let $W_n$ denote the Lie algebra of formal vector fields in $n$ variables over a field $\kk$ of characteristic zero and $L_0$ its subalgebra of vector fields vanishing at the origin. We show that the complements of $L_0$ in $W_n$ are, up to isomorphism, precisely the $n$-dimensional Lie algebras. The Lie bracket of any $n$-dimensional Lie algebra is thereby described as a deformation of the abelian Lie algebra of constant vector fields using deformation maps, a notion that generalizes the Chevalley--Eilenberg $1$-cocycles. Moreover, isomorphic complements are conjugate by a formal change of coordinates, and every isomorphism between them is induced by a unique formal change of coordinates. Similar results hold for universal enveloping algebras, but not for finite-dimensional Hopf algebras: in general, no factorization of a Hopf algebra has all $n$-dimensional Hopf algebras as complements. Finally, we show that the deformation maps with values in the linear vector fields correspond bijectively to the right-symmetric algebra structures on $\kk^n$ and to the relative Rota--Baxter operators of weight zero on $\mathfrak{gl}_n(\kk)$ with respect to its natural module $\kk^n$. The Lie algebras they realize are exactly those admitting a left-symmetric (pre-Lie) structure.

</details>

### [Double Poisson pseudoalgebras over cocommutative Hopf algebras](https://arxiv.org/abs/2612.16816)
*Youjun Tan, Yong Zheng* · `math.RA` · arXiv:2612.16816v1 · relevance 0.16

- **In one sentence**: The paper introduces double Poisson H-pseudoalgebras over a cocommutative Hopf algebra H, builds a noncommutative Schouten–Nijenhuis bracket and Dorfman-type closure criteria for the double Jacobi identity, and applies these to Hamiltonian equations and integrable hierarchies.
- **In plain words**: This is a theoretical algebra paper that extends a known algebraic framework, Poisson-type structures on noncommutative algebras, to a more general setting with extra symmetry data (a Hopf algebra acting as a kind of "differentiation" operator). The authors show that the algebras of representations of such structures inherit a Poisson-type structure, and that a key consistency condition (the double Jacobi identity) can be checked in several equivalent ways. They then use these tools to write down Hamiltonian equations and build integrable hierarchies of equations from operators in a smash product.
- **Why it matters**: It unifies several earlier frameworks (double Poisson algebras, double Poisson vertex algebras, and double multiplicative Poisson vertex algebras) under one definition, and the text suggests links to integrable systems. The text does not establish how far these results will reach beyond this framework, so the broader significance is uncertain.
- **Background needed**: - Poisson algebra: an algebra with a bracket that is a Lie bracket and also satisfies a product rule; it underlies Hamiltonian mechanics.
- Noncommutative setting: the order of multiplication matters, so ordinary tensor-based calculus must be replaced by noncommutative versions.
- Hopf algebra: an algebraic structure that generalizes symmetry groups; a cocommutative Hopf algebra is one with a symmetric coproduct.
- Pseudoalgebra / lambda-bracket: a generalization of algebras in which the bracket depends on a formal parameter, used in vertex algebra theory.
- Jacobi identity: the consistency rule a bracket must satisfy.
- Schouten–Nijenhuis bracket: a bracket on multivector fields used to test Poisson structures.
- Integrable hierarchy: a family of compatible nonlinear evolution equations with conserved structure, as in soliton theory. · level: research-level

<details><summary>Original abstract</summary>

We introduce double Poisson $H$-pseudoalgebras over a cocommutative Hopf algebra $H$, generalizing double Poisson algebras, double Poisson vertex algebras and double multiplicative Poisson vertex algebras, and prove that their representation algebras carry Poisson $H$-pseudoalgebra structures. To relate double Poisson $H$-pseudoalgebra structures to noncommutative bivectors, we construct a double Schouten--Nijenhuis $H$-pseudobracket on the tensor algebra of double $H$-pseudoderivations for finitely generated $H$-differential algebras and relate this tensor algebra to multi-fold $H$-pseudobrackets. The associated noncommutative differential calculus shows that the double Jacobi identity is equivalent both to closure of the graph under the Dorfman $H$-pseudobracket and to compatibility of the double Koszul and Schouten--Nijenhuis $H$-pseudobrackets. As an application, we use the Lie algebra of local functionals induced by a double Poisson $H$-pseudobracket and its action on the underlying algebra to formulate Hamiltonian equations associated to double Poisson $H$-pseudoalgebras and construct integrable hierarchies from operators in a smash product.

</details>

## Representation theory

### [Quantum and $\imath$quantum dualities for metaplectic Gelfand--Graev spaces](https://arxiv.org/abs/2612.16767)
*Valentin Buciumas* · `math.RT` · arXiv:2612.16767v1 · relevance 0.16

- **In one sentence**: The paper builds actions of the quantum group U_q(sl-hat_m) (for metaplectic GL_r) and of an affine iquantum group of type AIII (for metaplectic Sp_2r) on the Iwahori and spherical components of Gelfand-Graev spaces, compatible with the Hecke algebra action, and uses these to relate p-adic intertwining operators to R- and K-matrices and to compute Whittaker model dimensions.
- **In plain words**: This is a paper in pure algebra about symmetry groups that arise from the p-adic numbers, a number system used in number theory. The authors study certain spaces attached to "metaplectic" covers of two classical groups, which are built from functions that encode how these groups act on special solutions called Whittaker models. They show these spaces carry the structure of known quantum symmetry objects, and use that link to count dimensions of these models.
- **Why it matters**: The paper ties together representation theory of p-adic groups with quantum groups and Fock spaces from mathematical physics, giving a new framework and new proofs of some earlier type A results. The text does not indicate wider applications beyond this area, so its reach outside representation theory is uncertain.
- **Background needed**: - p-adic field: a number system (completing the rationals differently from the real numbers) used as the base field for groups studied here.
- Metaplectic cover: a larger group that double-covers or n-covers a classical group such as GL_r or Sp_2r, with extra structure.
- Gelfand-Graev space / Whittaker model: a space of functions encoding a group's representation via a special character; its dimension counts a type of representation-theoretic data.
- Iwahori and spherical components: two standard pieces of a group's representations, tied to specific subgroups.
- Hecke algebra: an algebra of operators acting on these representations.
- Quantum group and iquantum group: deformations of Lie algebra symmetries, with "affine" meaning an infinite extension; iquantum groups are a twisted variant.
- Schur-Weyl duality: a correspondence between actions of a group on tensor spaces and of another algebra, here used in an affine form.
- Intertwining operator, R-matrix, K-matrix: maps between representations and solutions of algebraic equations from integrable systems.
- Fock space: a space of states from physics, here the finite version studied by Kashiwara-Miwa-Stern. · level: research-level

<details><summary>Original abstract</summary>

We study the Iwahori and spherical components of the Gelfand-Graev space associated to Savin's metaplectic $n$-cover of $\operatorname{GL}_r$ and the metaplectic $n$ cover of $\operatorname{Sp}_{2r}$ over a local non-archimedean field. The structure of these spaces as modules over the corresponding Hecke algebras has been described by the work of Gao-Gurevich-Karasiewicz and the author and Patnaik. Using affine Schur-Weyl dualities, we endow these spaces with actions of quantum group $U_q(\widehat{\mathfrak{sl}}_{m})$ in the case of $\operatorname{GL}_r$ and of an affine $\imath$quantum group $U_q^{\mathfrak{c}}(\widehat{\mathfrak{sl}}_{m})$ of type AIII in the case of $\operatorname{Sp}_{2r}$; the actions commute with the action of the corresponding Hecke algebra. Under these identifications, $p$-adic intertwining operators can be connected to R-matrices and K-matrices. As applications, we identify the endomorphism algebras of the Iwahori Gelfand-Graev space over the Iwahori Hecke algebra in terms of quantum affine Schur algebras of type A or C, and we identify the spherical Gelfand-Graev module with the finite Fock space of Kashiwara-Miwa-Stern or with a new type C analogue. We show that dimensions of Whittaker models for Iwahori-spherical representations of the two metaplectic groups can be identified with dimensions of certain representations of affine ($\imath$)quantum groups. In type A, these dimensions are computable by the work of Frenkel-Mukhin and Nakajima. Some of the results in type A are proved by Gao-Gurevich-Karasiewicz, for which we give new proofs.

</details>

### [Regularity of vertex operator algebras and their fixed-point subalgebras](https://arxiv.org/abs/2612.16197)
*Jiancai Sun, Ruochen Yang* · `math.QA` · arXiv:2612.16197v1 · relevance 0.16

- **In one sentence**: For a simple vertex operator algebra of CFT type with a finite group of automorphisms, the paper proves (without assuming self-contragredience) that V is regular if and only if its fixed-point subalgebra V^G is regular.
- **In plain words**: This paper is about a particular algebraic structure that mathematicians use to model symmetries in two-dimensional quantum field theory. It asks when such a structure is "regular," a strong niceness property, and whether that property survives when you keep only the part that is unchanged by a finite group of symmetries. The authors show that the original structure is regular exactly when this symmetric part is regular.
- **Why it matters**: Regularity is a key condition in the theory of vertex operator algebras, because it tends to make the representation theory well behaved. The result removes an earlier extra assumption (self-contragredience), so it applies more widely; the text does not say what further consequences it has.
- **Background needed**: - Vertex operator algebra (VOA): an algebraic model of chiral conformal field theory, the two-dimensional quantum field theory relevant to string theory and statistical physics.
- CFT type: the grading is non-negative with a one-dimensional lowest piece, the vacuum.
- Automorphism: a structure-preserving relabeling of the algebra; a finite group G of automorphisms acts on V.
- Fixed-point subalgebra V^G: the elements left unchanged by every symmetry in G.
- Regular: a strong finiteness and completeness property of the module category, implying every module is a direct sum of simple ones.
- Self-contragredient: a condition relating the algebra to its dual module; the paper drops this assumption. · level: research-level

<details><summary>Original abstract</summary>

Let $(V,Y,\mathbf{1},\omega)$ be a simple vertex operator algebra of CFT type, and let $G$ be a finite subgroup of $\mathrm{Aut}(V,\omega)$. We prove, without assuming that $V$ is self-contragredient, that $V$ is regular if and only if the fixed-point subalgebra $V^G$ is regular. In particular, the fixed-point subalgebra of a regular vertex operator algebra of CFT type under any finite group of automorphisms is regular.

</details>

## Number theory

### [Trilinear Rankin--Cohen Brackets via Representation Theory](https://arxiv.org/abs/2612.16919)
*Andrei Mandelshtam, Shaul Zemel* · `math.NT` · arXiv:2612.16919v1 · relevance 0.38

- **In one sentence**: The paper constructs minimal trilinear operators on modular forms using vector-valued modular forms, and defines maps intended for a follow-up paper on multilinear operators involving more modular forms.
- **In plain words**: This paper is about a way of combining three special functions, called modular forms, to produce a new function of the same kind. Such combinations are a classical tool in number theory, and the authors build the simplest version of a three-input combination using a related family of objects called vector-valued modular forms. The text says these maps will be used in a later paper that extends the idea to more than three inputs.
- **Why it matters**: Rankin–Cohen brackets are established tools for building modular forms from others, so extending them to three inputs is a natural step in the theory. The abstract does not say what new results follow from these operators, so their wider importance is unclear from this text alone.
- **Background needed**: - Modular forms: highly symmetric complex functions on the upper half-plane that transform in a specific way under a group of matrix actions; central to number theory.
- Rankin–Cohen brackets: known operations that take two modular forms and produce a new one, generalizing a derivative-based product.
- Trilinear operator: a rule that takes three inputs and is linear in each one separately.
- Vector-valued modular forms: modular forms whose outputs are vectors rather than single numbers.
- Representation theory: the study of how symmetry groups act on vector spaces, used here to organise the constructions. · level: research-level

<details><summary>Original abstract</summary>

We construct minimal trilinear operators on modular forms using vector-valued modular forms, and define maps that will be used in a sequel paper for considering multilinear operators of more modular forms.

</details>

### [Integral of meromorphic modular forms via a two-variable kernel](https://arxiv.org/abs/2612.17278)
*Kam Cheong Au* · `math.NT` · arXiv:2612.17278v1 · relevance 0.24

- **In one sentence**: The paper evaluates real parts of integrals of meromorphic modular forms with poles at CM points, in terms of real-analytic Eisenstein series and Dirichlet L-functions when the cusp space is trivial and the class group is small, using a two-variable integration kernel and a creative-telescoping identity.
- **In plain words**: This paper is about a family of integrals involving special symmetric functions on the complex plane called modular forms, which are studied in number theory. The authors find closed-form expressions for the real parts of these integrals in terms of other known functions (Eisenstein series and Dirichlet L-functions), under certain conditions on the structure of the space the forms live in. They also say the examples they compute include some not previously recorded in the literature.
- **Why it matters**: Explicit evaluations of such integrals link analytic objects (integrals and L-values) to arithmetic data about imaginary quadratic fields, which is the kind of connection number theorists care about. The abstract also names links to magnetic modular forms, Shintani L-functions and polylogarithms, but the text does not show how far those connections go, so their significance is unclear from this abstract alone.
- **Background needed**: - Modular forms: highly symmetric functions on the upper half of the complex plane, with a transformation rule under a group of matrices.
- Meromorphic: allowed to have isolated poles (points where the function blows up), here placed at special points called CM points.
- CM points: points tied to imaginary quadratic number fields; the class group measures how many essentially different such fields/forms arise.
- Cusp space: a space of modular forms that vanish at the boundary; "trivial" means there are none, which simplifies the result.
- Eisenstein series: standard explicit modular objects, here in a real-analytic (non-holomorphic) version.
- Dirichlet L-functions: infinite series generalising the zeta function, central to counting in number fields.
- Creative telescoping: a technique for turning a sum or integral into an exact identity by finding a telescoping difference.
- Non-critical L-values, Shintani L-functions, polylogarithms: related advanced topics the paper says it connects to; the text does not explain these links. · level: research-level

<details><summary>Original abstract</summary>

We evaluate the real parts of a class of integrals of meromorphic modular forms in terms of real-analytic Eisenstein series, provided the corresponding cusp space is trivial. When the poles lie at CM points and the class group is small, we obtain explicit evaluations in terms of Dirichlet $L$-functions, including examples that have not yet been recorded in the literature. Our method uses a two-variable integration kernel and a creative-telescoping style identity. We also discuss connections to magnetic modular forms, non-critical $L$-values of CM forms, Shintani $L$-functions, and the algebraic theory of polylogarithms.

</details>

## Algebraic geometry

### [A $(-2)$-shifted symplectic structure for the $PU(r)$ monopole equations](https://arxiv.org/abs/2612.15810)
*Martijn Kool, Jan Manschot, Richard P. Thomas* · `math.AG` · arXiv:2612.15810v1 · relevance 0.16

- **In one sentence**: The paper builds a new enumerative invariant on algebraic surfaces from nonabelian Seiberg-Witten equations and (-2)-shifted symplectic structures, with a C* action splitting the moduli space into instanton and monopole fixed loci, and reduces instanton invariants to Hilbert scheme integrals.
- **In plain words**: This work is about counting-type invariants that mathematicians attach to smooth shapes called algebraic surfaces, which are used to study four-dimensional spaces. The authors set up a new version of these invariants using equations from physics (Seiberg-Witten equations, for a gauge group PU(r)). They report that the calculation can be reduced to integrals over simpler spaces called Hilbert schemes, and they use this to re-derive a known formula more simply.
- **Why it matters**: The text claims the approach gives a shorter proof of Mochizuki's formula, two generalisations, and links to Segre invariants, Donaldson and Seiberg-Witten invariants, and Vafa-Witten calculations. It also proposes that the invariants give a mathematical definition of a physics partition function for SQCD on algebraic surfaces. Whether these claims hold in full detail is not something the abstract alone can show.
- **Background needed**: - Algebraic surface: a complex-geometry analogue of a smooth 4-dimensional space, studied with polynomial equations.
- Moduli space: a space whose points are classes of geometric objects (here, sheaves or bundles) of a given type.
- Enumerative invariant: a number or class extracted from a moduli space that counts or measures its objects, often invariant under deformation.
- Seiberg-Witten and Donaldson invariants: invariants of 4-manifolds, the first from physics-inspired equations and the second from instanton (gauge field) moduli spaces.
- Shifted symplectic structure: a derived-geometry generalisation of the symplectic form used to build virtual invariants; (-2)-shifted is the version relevant to surfaces.
- C* action: a rotation-like symmetry by complex scalars whose fixed points localise the calculation.
- Hilbert scheme: a space parametrising subschemes (e.g. points) of a surface, whose integrals are known.
- Partition function / topological twist: physics quantity from a quantum field theory; the twist makes it depend only on topology. · level: research-level

<details><summary>Original abstract</summary>

We define a new enumerative sheaf theory on algebraic surfaces using nonabelian Seiberg-Witten equations and $(-2)$-shifted symplectic structures. The compact moduli space admits a $\mathbb C^*$ action with two fixed loci: the instanton locus (the moduli space of stable sheaves) and the monopole locus parametrising lower rank objects. This ultimately reduces all instanton invariants to known integrals over Hilbert schemes. It gives a much simpler proof of Mochizuki's formula and proves two generalisations. It has applications to the universality of Segre invariants, the equivalence of Donaldson and Seiberg-Witten invariants, and it extends known Vafa-Witten calculations. We argue the invariants provide a mathematical definition of the partition function of topologically twisted $\mathcal N=2$ supersymmetric Yang-Mills theory with gauge group $SU(r)$ and a hypermultiplet in the fundamental representation (SQCD), formulated on an algebraic surface.

</details>

### [Cuspic representation of class-three curves and the attainment problem for numerical ranges](https://arxiv.org/abs/2612.16531)
*Petr Blaschke* · `math.FA` · arXiv:2612.16531v1 · relevance 0.10

- **In one sentence**: The paper completely solves the attainment problem for 3×3 matrices, characterizing which compact subsets of the complex plane arise as numerical ranges, via class-three Kippenhahn curves and a new "cuspic" representation of them.
- **In plain words**: The question is which shapes in the flat complex plane can be produced as "numerical ranges" of small grids of numbers called matrices. The paper answers this completely for 3-by-3 grids. It does so by studying a family of curves linked to these shapes and introducing a new way of describing them.
- **Why it matters**: The numerical range of a matrix is a basic tool linking matrix algebra, geometry and operator theory, so a full answer for the 3×3 case settles a long-standing question for that size. The text does not say how it extends to larger matrices, so any wider impact is uncertain.
- **Background needed**: - Matrix: a rectangular array of numbers that acts on vectors.
- Numerical range: the set of all values obtained by sandwiching a matrix between a unit vector and its conjugate transpose; for a matrix it is a closed, bounded region in the complex plane.
- Attainment problem: deciding which regions can be exactly the numerical range of some matrix of a given size.
- Kippenhahn curve: an algebraic curve (defined by a polynomial equation) associated with a matrix whose region is the matrix's numerical range.
- Class three: a curve of degree-type complexity counted by how many tangent lines pass through a generic point.
- Cusp: a sharp point on a curve where it folds back on itself. · level: research-level

<details><summary>Original abstract</summary>

The attainment problem asks which closed and bounded subsets of the complex plane can be realized as numerical ranges of finite matrices. In this paper, we provide a complete solution to this problem for $3\times3$ matrices. Our approach is based on the study of algebraic curves of class three arising as Kippenhahn curves. We introduce a new representation of these curves, called the cuspic representation, which allows us to formulate necessary and sufficient conditions for attainability in simple geometric terms. Moreover, we explicitly construct a matrix attaining any admissible curve and provide a geometric characterization of the flat portions of its numerical range.

</details>

## Topology

### [Chern-Simons invariants of statistical 3-manifolds](https://arxiv.org/abs/2612.16806)
*Taiju Suzuki* · `math.DG` · arXiv:2612.16806v1 · relevance 0.13

- **In one sentence**: The paper defines an R/Z-valued Chern-Simons invariant for closed oriented statistical 3-manifolds using their torsion-free connection, shows it is invariant under conformal-projective changes, and proves its critical points are exactly the conformally-projectively flat statistical structures.
- **In plain words**: The paper studies a geometric quantity, the Chern-Simons invariant, defined on a three-dimensional shape that carries an extra structure called a statistical structure, a generalization of how a shape measures distances. The authors show the quantity does not change under certain allowed rescalings and reshapings of that structure. They also show that the places where this quantity is "stationary" are exactly the structures that look locally flat in a specific sense.
- **Why it matters**: It extends a known result by Chern and Simons, who characterized locally conformally flat metrics, to the broader setting of statistical manifolds. This is a specialist contribution; the text does not say what applications it may have beyond extending that classical characterization.
- **Background needed**: - A 3-manifold: a closed, three-dimensional curved space with no boundary, oriented (has a consistent sense of handedness).
- Connection: a rule for comparing directions and transporting vectors from point to point on a curved space.
- Torsion-free connection: a connection without a certain twisting term; the statistical structure here is tied to such a connection.
- Statistical manifold: a space with a metric plus a paired connection, used in information geometry.
- Conformal-projective change: a reshaping of the connection that preserves angles and the shape of geodesics (straight-like paths) up to rescaling.
- Chern-Simons invariant: a number, taken modulo 1 (hence R/Z), computed from the geometry of a 3-manifold; critical point means a point where the functional's first variation vanishes.
- Locally conformally flat: locally looks like flat space up to angle-preserving rescaling. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we define an $\mathbb{R}/\mathbb{Z}$-valued Chern-Simons invariant of a closed oriented statistical 3-manifold from the associated torsion-free connection. We first show that this invariant is preserved under conformal-projective changes. Next, viewing this invariant as a functional on the space of all statistical structures on a closed oriented 3-manifold, we prove that its critical points are precisely the conformally-projectively flat statistical structures. This extends the characterization of locally conformally flat metrics by Chern and Simons to statistical manifolds.

</details>

### [Counterexamples to Rognes' connectivity conjecture](https://arxiv.org/abs/2612.16744)
*Benjamin Br\"uck, Jeremy Miller, Kevin Ivan Piterman* · `math.AT` · arXiv:2612.16744v1 · relevance 0.06

- **In one sentence**: The paper disproves Rognes' conjecture that the common basis complex is highly connected for all Euclidean domains and local rings, by exhibiting 15 counterexample rings of integers in quadratic number fields, and finds nonzero high-dimensional rational cohomology of special linear groups for the same rings.
- **In plain words**: This paper is about a conjectured pattern in algebra that relates to how certain number-like systems behave when studied through topology. The authors show the pattern fails for 15 specific rings (systems of integers built from quadratic number fields). For these same rings they also find nonzero structures in a high-dimensional part of a group's cohomology, which answers a question posed by Brück, Santos Rego and Sroka in the negative.
- **Why it matters**: It shows that a conjecture made in the 1990s by Rognes does not hold in the cases tested, so researchers working on algebraic K-theory must be more cautious about extending it. The text does not say how far the failure reaches beyond these 15 rings.
- **Background needed**: - Algebraic K-theory: a family of invariants that assign topological objects (spectra) to rings.
- Rank filtration: a way of sorting the pieces of K-theory by a rank-like quantity.
- Common basis complex: a simplicial complex (a topological space built from triangles and higher analogues) whose structure encodes bases of modules over a ring.
- Connectivity: a measure of how many dimensions of the space have no holes; "highly connected" means it has few low-dimensional holes.
- Euclidean domain: a ring where a division-with-remainder procedure exists, generalizing the integers.
- Special linear group and rational cohomology: matrix groups of determinant one and a standard algebraic-topology invariant of them. · level: research-level

<details><summary>Original abstract</summary>

In the 1990s, Rognes proved that the associated graded of the rank filtration of the algebraic $K$-theory spectrum of a ring is given by the homotopy orbits of the general linear group acting on the suspension of the suspension spectrum of a simplicial complex called the common basis complex. He conjectured that this complex is highly connected for all Euclidean domains and local rings. We disprove this conjecture for 15 Euclidean rings of integers of quadratic number fields. For the same rings, we find nonzero classes in the high-dimensional rational cohomology of special linear groups, which gives a negative answer to a question of Br\"uck--Santos Rego--Sroka.

</details>

## Dynamical systems

### [Second-Type Carleman Linearization of equivariant Dynamical Systems with Permutation Symmetry](https://arxiv.org/abs/2612.15962)
*Panpan Chen, Nader Motee, Qiyu Sun* · `math.DS` · arXiv:2612.15962v1 · relevance 0.19

- **In one sentence**: The paper introduces a symmetry-aware second-type Carleman linearization for analytic nonlinear dynamical systems with permutation symmetry, proves exponential convergence of its finite-section approximation over a finite time interval when the initial state is not too far from the linearization point, and tests it on the Lorenz-96 system against conventional Carleman linearization.
- **In plain words**: The paper studies a way to turn a nonlinear system of equations, the kind that describes weather or fluid-like behaviour, into a larger linear system that a computer can handle more easily. Carleman linearization does this by adding extra auxiliary variables, and this work reduces how many are needed by using the system's symmetry. The authors prove the approximation gets better at an exponential rate for a limited time when the starting point is close enough, and test the method on the Lorenz-96 model.
- **Why it matters**: Reducing the number of auxiliary variables while keeping a provable convergence guarantee matters for simulating large nonlinear systems on computers, including quantum-computing approaches that rely on linear formulations. The text does not establish how broadly the gains apply beyond the Lorenz-96 experiments, so the practical scope is uncertain.
- **Background needed**: - A dynamical system: a rule describing how a state (a list of numbers) changes over time.
- Nonlinear vs. linear: linear systems are far easier to solve; nonlinear ones are harder.
- Carleman linearization: rewrites a nonlinear system as an infinite linear one by adding products of variables as new variables, then truncates it to a finite size.
- Two types: one expands around an equilibrium (a steady state), the other around the initial state of the system.
- Symmetry and equivariance: the rules look the same after certain relabelings of the variables (here, permutations), which can reduce the effective number of unknowns.
- Analytic vector field: the governing rule is smooth enough to be written as a convergent power series near the expansion point.
- Lorenz-96: a standard test model of chaotic atmospheric-like dynamics with cyclic symmetry. · level: research-level

<details><summary>Original abstract</summary>

Equivariant dynamical systems, whose dynamics are equivariant under the action of a symmetry group, arise naturally in numerous applications and exhibit rich structures in which symmetries reduce the effective dimensionality, organize solutions into invariant subspaces, and constrain the possible bifurcation behaviors. In this paper, we propose a symmetry-aware Carleman linearization that incorporates the symmetry structure of the dynamical system to reduce the number of auxiliary variables introduced during linearization, while retaining the exponential convergence of its finite-section approximation. Carleman linearization is commonly classified into two types: one performed around an equilibrium point and the other around the initial state of the dynamical system. In this paper, we introduce a novel Carleman linearization of the second type for nonlinear dynamical systems whose governing vector field is analytic in a neighborhood of the linearization point, and prove that its finite-section approximation converges exponentially over a finite time interval whenever the initial state lies not too far away from the linearization point. Numerical experiments on the Lorenz-96 system are performed to demonstrate the effectiveness of the proposed Carleman linearization and to compare its performance with that of the conventional Carleman linearization.

</details>

### [Computing freezing potentials from prescribed ergodic measures](https://arxiv.org/abs/2612.15809)
*C. Evans Hedges* · `math.DS` · arXiv:2612.15809v1 · relevance 0.12

- **In one sentence**: For a given ergodic measure and its entropy, the paper constructs a continuous potential whose unique equilibrium state is that measure at every inverse temperature β ≥ 1, with the construction computable as a function of the pair (μ, h(μ)) for countable amenable group actions with bounded upper semicontinuous entropy.
- **In plain words**: This paper is about a question in the statistical mechanics of dynamical systems: given a particular long-run pattern of behaviour (an ergodic measure), can we find an energy-like rule under which that pattern is the only stable state at low temperature? The authors show that such a rule, called a "freezing potential," can be built from the pattern and its entropy (a measure of how much disorder it carries). They also show the construction can be carried out by a computable search, given some basic assumptions.
- **Why it matters**: It addresses when a system's equilibrium states can be made to lock into one chosen behaviour as temperature drops, which is a central theme in thermodynamic formalism. The computability aspect links the question to what can be effectively constructed, a theme that may matter for computable dynamics; the text alone does not show how far the results extend beyond the stated setting.
- **Background needed**: - Ergodic measure: a probability description of long-run behaviour of a system that cannot be split into smaller invariant pieces.
- Entropy of a measure: how much unpredictability or information rate the pattern carries.
- Potential (energy function): a continuous function on the space of configurations; equilibrium state: the pattern that maximises pressure (entropy plus energy) at a given inverse temperature β.
- Freezing: as β grows (temperature falls), the equilibrium state stays fixed at the chosen measure.
- Amenable group: a generalised notion of time-symmetry allowing averaging over large regions; here the "time" is a countably infinite discrete group.
- Upper semicontinuous entropy and uniform norm: technical regularity and distance conditions on the entropy and on the functions.
- Computable / overt sets: notions from computability theory describing when a search over open balls can effectively find an answer. · level: research-level

<details><summary>Original abstract</summary>

Given an ergodic measure $\mu$ and its entropy, we compute a continuous potential for which the measure is the unique equilibrium state at every inverse temperature $\beta\geq1$. We can choose this potential as a computable continuous function of the pair $(\mu,h(\mu))$, where the space of potentials carries the uniform norm. We consider continuous actions of countably infinite discrete amenable groups on compact metric spaces with bounded upper semicontinuous entropy. We assume that, given a basic potential, we can compute its norm and approximate its pressure from above. Overt choice gives a freezing potential by a search through open balls.

</details>

## Combinatorics

### [Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)
*Chen Zhang, Lingchao Meng, Xiaoyan Cheng et al.* · `math.CO` · arXiv:2612.15984v1 · relevance 0.21

- **In one sentence**: The paper proves the Füredi et al. girth conjecture for the Lazebnik-Ustimenko graphs D(k,q) when the field has characteristic 2, settling the conjecture in that case.
- **In plain words**: This paper is about a family of highly symmetric networks, built from arithmetic over finite fields, whose "girth" (the length of the shortest cycle) is conjectured to follow an exact formula. The author shows that this formula holds in the special case where the underlying field has characteristic 2, which is the case where arithmetic is done modulo 2. The general conjecture, made in 1995, remains open.
- **Why it matters**: Graphs with large girth and high symmetry matter in coding theory and in the design of networks, so an exact formula for their shortest cycles is useful to those fields. The text does not claim wider consequences, and it only resolves a special case of the conjecture.
- **Background needed**: - A graph is a set of points (vertices) joined by lines (edges); a cycle is a closed loop of edges.
- The girth of a graph is the length of its shortest cycle.
- D(k,q) is a family of bipartite graphs (vertices split into two sides, edges only across) built from a finite field with q elements.
- A finite field of characteristic 2 is one where 1+1=0, such as arithmetic modulo 2 and its extensions.
- The Füredi et al. (1995) conjecture predicts the exact girth of D(k,q); the paper proves it only for characteristic 2. · level: research-level

<details><summary>Original abstract</summary>

Lazebnik-Ustimenko graphs $D(k,q)$ are a well-known family of bipartite graphs with high symmetry and large girth, widely studied in algebraic graph theory and coding theory. In 1995 F\"{u}redi et al. put forward a celebrated conjecture concerning the exact girth of $D(k,q)$, which is still unresolved in full generality. In this paper we settle the conjecture in characteristic 2.

</details>

### [Two-distance embeddings in $\mathbb{R}^d$ with fixed clique covering number](https://arxiv.org/abs/2612.17329)
*Roman Pervutinskiy, Oleg R. Musin* · `math.CO` · arXiv:2612.17329v1 · relevance 0.18

- **In one sentence**: The paper defines dim_2({n_1,...,n_c}), the minimum dimension of a two-distance embedding of a graph whose clique sizes and clique covering number are prescribed, and proves several bounds on it while relating it to combinatorial designs.
- **In plain words**: This paper asks how few dimensions are needed to place the points of a certain kind of network so that only two different distances appear between connected-type pairs. The graph is specified by how large its tightly interconnected groups (cliques) are and how many groups are needed to cover it. The authors define a function that gives this minimum dimension and report several bounds on it, along with observations about the constructions.
- **Why it matters**: Two-distance sets are a classical question in discrete geometry, and the authors link their new function to combinatorial designs, a well-studied area. The text given is only the abstract, so I cannot say how strong the bounds are or how central the connection will prove to be.
- **Background needed**: - Graph: a set of vertices joined by edges.
- Clique: a set of vertices where every pair is joined; clique size is how many vertices it has.
- Clique covering number: the fewest cliques needed so that every vertex belongs to at least one.
- Two-distance embedding: placing the vertices as points in space so that only two distinct distances occur among the relevant pairs.
- Embedding dimension: the number of coordinates needed for the points.
- Combinatorial designs: arrangements of elements into blocks with balance properties, studied for their own sake and for applications. · level: research-level

<details><summary>Original abstract</summary>

We introduce the function $\dim_2(\{n_1, \dots, n_c\})$ that gives the minimum dimension of a two-distance embedding of a graph with prescribed clique sizes and clique covering number. We give several bounds on this function and observations on the corresponding constructions and relate it to known problems in combinatorial designs.

</details>

## Numerical analysis

### [Efficient computation of uncertainty for statistical finite elements using domain decomposition](https://arxiv.org/abs/2612.15562)
*Brandon John O'Connell, Keith Worden, Timothy James Rogers* · `math.NA` · arXiv:2612.15562v1 · relevance 0.20

- **In one sentence**: The paper proposes restricting stochastic modelling of structural uncertainty to non-overlapping subdomains chosen from engineering insight, and applies this to the statistical finite element method (statFEM) for static elasticity problems.
- **In plain words**: Engineering models of structures such as bridges or machine parts are never perfect, and treating every part of the model as uncertain makes the calculations very expensive. This paper proposes treating uncertainty as present only in the parts of the model where engineers are least sure, and letting that uncertainty spread to the rest of the calculated result. The authors report that, in static elasticity test problems, this saves substantial computation while keeping prediction accuracy comparable to conventional approaches.
- **Why it matters**: Uncertainty quantification is often the bottleneck that makes probabilistic simulation impractical for large engineering systems, so a way to cut its cost could matter for practical use. The text only describes numerical studies on static elasticity problems, so how well the savings carry over to harder, larger or dynamic problems is not shown here.
- **Background needed**: - Finite element method: a standard technique that splits a physical object into small pieces (elements) and solves equations for stress, strain or displacement across them.
- Uncertainty quantification: estimating how much a model's predictions could vary given imperfect inputs, assumptions or data.
- Statistical / stochastic finite element method: versions of the finite element method that treat some inputs as random and output a probability-based estimate of the result, not a single number.
- Subdomain / domain decomposition: dividing the model into regions and handling each region separately to reduce the total computing effort.
- Static elasticity: calculating how a solid deforms under a fixed load, with no time-varying motion.
- Dimensionality: the number of random variables the calculation must track; fewer variables generally means cheaper computation. · level: research-level

<details><summary>Original abstract</summary>

Finite element methods underpin modern computational mechanics, however their predictive capabilities are fundamentally limited by modelling uncertainties arising from idealised assumptions, variability, and incomplete knowledge. Consequently, statistical and stochastic finite element methods have been developed as principled tools for appropriately considering and incorporating uncertainty into models. Whilst these methods provide a principled means to quantify uncertainty, their required computational cost can often render them impractical for large-scale or complex systems. However, practical engineering judgement suggests that confidence in model fidelity is often spatially localised to specific materials, components, or subregions of a model; whilst the rest of a domain can be considered well-characterised. This observation motivates a subdomain-based approach to modelling uncertainty, one in which stochasticity is confined to specific regions, where the resulting uncertainty is then propagated to the rest of the solution field. This paper proposes a new approach for modelling structural uncertainty through a subdomain-based approach for stochastic and statistical finite element models. By only considering uncertainty in specific (non-overlapping) subdomains, identified using engineering insight, the proposed method can substantially reduce the dimensionality of the stochastic problem whilst preserving a global estimate of the uncertainty. In this work, the proposed approach is demonstrated for the statistical finite element method (statFEM) and applied to static elasticity problems. Numerical studies show significant computational savings compared to conventional approaches, whilst maintaining prediction accuracy. This framework provides a scalable pathway towards practical stochastic finite element modelling for complex engineering systems with domain knowledge of uncertainty.

</details>

### [Finite element method with fractional left-rectangular and L1 temporal discretizations on a uniform temporal mesh for nonlinear constant-delay subdiffusion equations](https://arxiv.org/abs/2612.16522)
*Kaile Qiu, Weiping Bu* · `math.NA` · arXiv:2612.16522v1 · relevance 0.19

- **In one sentence**: A fully discrete finite element scheme, using the fractional left-rectangular and L1 time discretizations on a uniform mesh, is analysed for nonlinear Riemann–Liouville subdiffusion equations whose source term depends on the solution at a constant time delay, with local truncation error, stability and local-in-time convergence results proved via a novel matrix decomposition.
- **In plain words**: This paper is about computing approximate solutions to a type of equation that models slow, "subdiffusive" spreading, such as heat or substances moving through a medium with memory. The twist is that the driving term depends both on the current state and on the state a fixed time ago. The authors build a numerical method for it, prove it behaves well, and check the results with test problems.
- **Why it matters**: Delay-dependent memory effects appear in many physical and biological models, so reliable numerical methods for them matter for practical simulation. The text reports that the analysis avoids growing Mittag-Leffler functions and relies on a new matrix decomposition, but it does not say how broadly this technique applies beyond the stated problem class.
- **Background needed**: - Subdiffusion: a slower-than-normal spreading process, modelled with a fractional derivative that remembers the whole past.
- Riemann–Liouville fractional derivative: a standard definition of such a memory-based derivative.
- Constant time delay: the source term also depends on the solution at a fixed earlier time.
- Finite element method: a common way to approximate solutions over space by splitting the domain into small pieces.
- Uniform temporal mesh and L1 formula: equally spaced time steps and a standard approximation of the fractional derivative.
- Local truncation error: the error made in one step if the exact solution were used as the starting point.
- Stability and convergence: whether errors stay bounded and shrink as the grid is refined.
- Mittag-Leffler functions: special functions that often appear in fractional-calculus solution formulas; growing ones can make error bounds weak. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a numerical method for nonlinear subdiffusion equations with a Riemann--Liouville fractional derivative and a nonlinear source term that depends on both the current value of the unknown function and its value at a constant time delay. By employing the fractional left rectangular rule and the L1 formula for time discretization on a uniform temporal mesh and the finite element method for spatial discretization, a fully discrete finite element scheme is proposed for the considered problems. Under broader time regularity assumptions and a Lipschitz condition, the local truncation error estimates are established for the above two temporal fractional discretizations, thereby extending the classical results. Since the discretization of the fractional integral of the nonlinear term involves both the unknown function and the delay term, existing methods cannot be directly applied to derive the stability and convergence of the numerical scheme. To overcome this difficulty, we introduce a novel matrix decomposition for the matrix form of the numerical scheme, which enables us to establish stability and local-in-time convergence results for the numerical scheme that do not involve growing Mittag-Leffler functions. Finally, these established theoretical results are validated by some numerical tests.

</details>

## Logic and foundations

### [When is the Rezk completion of a polynomial closed under $\Sigma$ and $\Pi$?](https://arxiv.org/abs/2612.16604)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16604v1 · relevance 0.19

- **In one sentence**: The paper gives conditions under which the Rezk completion (a univalent, "well-behaved" version) of a non-univalent polynomial inherits closure under Σ and Π type formers, with a sufficient projectivity condition and counterexamples showing the condition cannot be dropped.
- **In plain words**: This is about the formal foundations of type theory, the logical system that underlies some proof assistants and programming languages. Aberlé and Spivak describe models of such type theories using "polynomials," and each polynomial can be turned into a more well-behaved version called its Rezk completion. The paper asks when that completed version still supports the basic ways of building new types, and answers with a sufficient condition, plus examples showing that some extra condition is needed.
- **Why it matters**: It clarifies exactly when a model of dependent types can be made univalent without losing its type-forming operations, which matters for using polynomial models as semantics. The authors state that projectivity is not necessary, so the exact boundary is still open; how far the results reach beyond this setting is not stated in the text.
- **Background needed**: - Dependent type theory: a logic in which types can depend on values, used in proof assistants and programming language design.
- Σ and Π types: the type-forming operations for "pairs/families" (Σ) and "functions/dependent products" (Π).
- Homotopy type theory (HoTT): a version of type theory where types are treated like spaces; univalence says equivalent types can be identified.
- Univalence and quotients: a univalent object is one where sameness matches equivalence; the Rezk completion is a universal way to make a structure univalent.
- Polynomial functors: a way of describing families of sets/types via a base set and fibres over each element; here polynomials model type universes.
- Projectivity (choice principle): a form of the axiom of choice saying certain families admit a lifting; the paper's sufficient condition.
- Circle type: a basic higher inductive type from HoTT, used in the counterexamples. · level: research-level

<details><summary>Original abstract</summary>

Aberl\'e and Spivak axiomatise models of dependent type theory as polynomial universes: univalent polynomials in homotopy type theory equipped with cartesian lenses expressing closure under type formers. Every polynomial has a universal univalent quotient, its Rezk completion, and they leave open which conditions on a non-univalent polynomial guarantee that its completion is again closed under $\Sigma$ or $\Pi$. We answer this as follows. (1) The completion of $u$ is closed under a dependent type former $F$ exactly when the image of $u$ in the universe is closed under $F$. (2) A sufficient condition is that $u$ is merely closed under $F$ and that the fibres of $u$ are projective with respect to the unit of the completion, a choice principle that holds automatically for univalent polynomials and for polynomials with finite fibres. (3) The condition cannot be dropped: we exhibit a polynomial with $\Sigma$- and $\Pi$-structures whose completion has no $\Pi$-structure, and a polynomial with a $\Sigma$-structure whose completion has no $\Sigma$-structure. Both counterexamples are theorems of plain homotopy type theory with a circle; no choice-violating model is required. Projectivity is not necessary.

</details>

### [A universe operator and a successor for polynomial universes](https://arxiv.org/abs/2612.16606)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16606v1 · relevance 0.11

- **In one sentence**: In homotopy type theory, the paper studies how to add a successor operation to Awodey's Martin-Löf algebras by defining a univalent closure of Palmgren's polynomial universe operator, proving it is the initial univalent polynomial with unit, Σ and Π structure, and building a successor from it.
- **In plain words**: The paper is about a gap in a formal system that mathematicians use to describe collections of types, namely that it lacks a way to build a "next" collection from a given one. The author works within a computer-checkable foundation for mathematics called homotopy type theory and proposes a way to close a universe of types under the usual construction operations, then defines a successor from that. The text reports proofs about when this closure agrees with a simpler construction, and it leaves open whether a fully univalent version of the superuniverse can be built.
- **Why it matters**: The successor operation is the acknowledged missing piece in matching Martin-Löf algebras with the set-theoretic algebras they are meant to mirror, so the work bears on how type-theoretic and set-theoretic foundations relate. The abstract's significance beyond this specialist setting is not established by the text, and the main open question (a univalent superuniverse) is explicitly unresolved.
- **Background needed**: - Homotopy type theory: a foundation of mathematics in which types behave like spaces and equality is treated carefully; univalence says equivalent types can be identified.
- Universe: a type whose elements are (codes for) other types, letting one talk about families of types inside the theory.
- Polynomial functor / polynomial: a standard way of describing a type-forming operation by a set of positions and directions; Aberlé and Spivak use these for universes.
- Inductive-recursive definitions: defining a universe and a decoding map for its codes at the same time.
- Σ and Π types: dependent pair and function types, the usual ways of forming new types from families.
- Closure operator and initial object: the smallest structure containing given data and satisfying given rules.
- Lens (cartesian): a pair of maps with a lifting property, used here as a compact way to state structure on a universe.
- Algebraic set theory: an approach to set theory using categorical algebra; Zermelo-Fraenkel algebras are its models. · level: research-level

<details><summary>Original abstract</summary>

Awodey's Martin-L\"of algebras are a type-theoretic counterpart of the Zermelo-Fraenkel algebras of algebraic set theory, with one acknowledged gap: they have no successor operation. Working with the polynomial universes of Aberl\'e and Spivak in homotopy type theory, we study what a successor can be. For a polynomial $p$ we consider Palmgren's universe operator, the inductive-recursive universe $\mathcal{U}(p)$ generated by $p$ under $\mathbf{1}$, $\Sigma$ and $\Pi$, and we introduce its univalent closure $\overline{\mathcal{U}}(p)$, defined by a proposition-valued inductive predicate on the universe. We prove that $\overline{\mathcal{U}}(p)$ is the initial univalent polynomial with unit, $\Sigma$- and $\Pi$-structures under $p$, so that $\overline{\mathcal{U}}$ is a closure operator; that the Rezk completion of $\mathcal{U}(p)$ embeds in $\overline{\mathcal{U}}(p)$, with equality exactly when that completion is closed under $\Sigma$ and $\Pi$; that equality holds for finitary $p$ and fails for the polynomial of pointed types. The successor of a polynomial $u$ is $\mathrm{succ}(u)=\overline{\mathcal{U}}(u^{+})$, where $u^{+}$ adjoins a name for the type of positions of $u$; it is the least univalent Martin-L\"of polynomial containing $u$ as an internal family, and it is closed under the polynomial functor of $u$. Finally we formulate a superuniverse structure on a polynomial universe as a single cartesian lens, on a par with the lenses for $\Sigma$ and $\Pi$, and derive from it a universe operator and a successor on positions. Whether a univalent superuniverse can be constructed is left open.

</details>

## Mathematical physics

### [Supersymmetric transfer operators, functional saddle points and sparse random matrices](https://arxiv.org/abs/2612.14776)
*Oleg Evnin* · `cond-mat.dis-nn` · arXiv:2612.14776v1 · relevance 0.14

- **In one sentence**: A review talk on applying supersymmetric integral methods, in the Bray–Rodgers and Fyodorov–Mirlin tradition, to compute averaged matrix resolvents for large sparse random matrices, with links to disordered tight-binding chains and random trees.
- **In plain words**: The text is an abstract for a talk about large networks where each part connects to only a few others, such as social networks or ecosystems. Ordinary tools for studying random matrices do not work well for these sparse cases, so the speaker reviews an alternative approach based on field-theory tricks. The text does not report specific results, so it only describes the topic and its planned scope.
- **Why it matters**: Sparse random matrices model real systems in which each element interacts with few others, so better tools here could matter for ecology, networks and disordered physics. The text itself gives no concrete findings, so its practical impact is unclear from this abstract alone.
- **Background needed**: - A random matrix is a grid of numbers chosen at random; its eigenvalues describe how a system behaves.
- "Sparse" means most entries are zero, so each node links to only a finite average number of others.
- A resolvent is a standard function of a matrix that encodes its eigenvalues; averaging it over randomness is the central calculation.
- Supersymmetric integrals are a mathematical device from statistical field theory that turns such averages into tractable forms.
- Tight-binding chains are simple models of electrons hopping along a line with random site energies.
- Random trees are branching graphs with no loops, often used to model sparse networks.
- May's argument: large, densely connected random systems tend to be unstable, favouring sparser structures. · level: research-level

<details><summary>Original abstract</summary>

Sparse matrices appear naturally in our description of the real world as they encode interactions between multiple agents/degrees-of-freedom/subsystems/nodes where the number of agents N becomes large while the average number of links per agent c remains finite. This limitation may emerge from the inherent properties of the nodes that enable them to interact with only a limited number of other nodes, as in social networks, or the well-known propensity of large systems with all-to-all interactions to form instabilities, originally outlined by May, which forces such systems to settle on more sparse, or modular, interaction patterns. Conventional random matrix methods going back to Wigner and Dyson cannot be applied to such large, sparse random matrices, and nor are they accessible to the free probability methods that gained currency in recent years. A viable approach is to rely instead on statistical field theory technology for the ensemble averaging of matrix resolvents, as pioneered by Bray and Rodgers and recast in the attractive format of supersymmetric integrals by Fyodorov and Mirlin. I will review the latter formulation and its practical uses, as well as displaying connections with the literature on disorder in tight-binding chains and random trees.

</details>

### [Absence of Phase Transitions in the Repulsive Blume--Emery--Griffiths Model on the Square and Honeycomb Lattices](https://arxiv.org/abs/2612.15911)
*Paulo C. Lima* · `math-ph` · arXiv:2612.15911v1 · relevance 0.09

- **In one sentence**: For the spin-one Blume-Emery-Griffiths model on the square (and honeycomb) lattice, the paper proves uniqueness of the Gibbs measure, exponential strong spatial mixing, and joint real analyticity of the pressure throughout the region x≤0, y≤-1, using a connective-constant correlation-decay method adapted from the hard-core model.
- **In plain words**: This paper studies a simple model of magnetic-style particles on a grid, where each site can take three values (for example, a spin of -1, 0, or +1). The authors ask whether the model can show a sudden change in its overall behavior, called a phase transition, under certain energy settings. They prove that, in a large range of those settings, it cannot: at every positive temperature the system settles into one well-defined equilibrium, and small changes in conditions produce smooth changes.
- **Why it matters**: Mean-field theory had predicted phase transitions in this model in two dimensions, including a reentrant ordering in the disordered region; this work shows, as a rigorous result, that these do not occur in the stated region of parameters. The approach, a correlation-decay argument with a computer-checkable algebraic inequality, may be of interest to people studying lattice models beyond this specific case, though the text does not establish wider applications.
- **Background needed**: - Gibbs measure: the probability distribution describing a system in thermal equilibrium at a given temperature.
- Phase transition: a qualitative, abrupt change in the system's large-scale behavior as a parameter varies.
- Spin-one model: each site takes one of three values, here -1, 0, or +1; the 0 state acts as a "vacancy."
- Blume-Emery-Griffiths model: a lattice model with nearest-neighbor interactions for magnetization and for a quadrupolar (sign-squared) term, plus a site-level term.
- Mean-field theory: an approximation that ignores fine local fluctuations; it can predict transitions that exact analysis may not confirm.
- Uniqueness and strong spatial mixing: the influence of boundary conditions fades exponentially with distance, so there is one equilibrium state.
- Pressure and real analyticity: the pressure is the free-energy-like quantity whose smoothness signals the absence of transitions.
- Connective constant: a growth rate for self-avoiding paths on the lattice, used to bound correlations. · level: research-level

<details><summary>Original abstract</summary>

We consider the spin-one Blume-Emery-Griffiths model on the square lattice with nearest-neighbor pair energy $-[\sigma_i\sigma_j+y\sigma_i^2\sigma_j^2+x(\sigma_i^2+\sigma_j^2)]$. Throughout the region $x\leq0$, $y\leq-1$ we prove that, at every positive temperature, the Gibbs measure is unique, it satisfies exponential strong spatial mixing with constants uniform over the region, and the pressure is jointly real analytic in the inverse temperature and both interaction parameters; uniqueness also holds for the limiting zero-temperature specification. The region contains the whole antiquadrupolar-disordered (AD) line, where previous results gave absence of magnetization under additional restrictions and uniqueness and analyticity only at sufficiently high temperature, and the ferromagnetic-antiquadrupolar-disordered (FAD) triple point, where we recover uniqueness and add analyticity of the pressure. In the disordered region it covers the whole sector $x<0$, $y\leq-1$, substantially extending earlier criteria. Consequently, in two dimensions none of the phase transitions predicted by the mean-field theory of Hoston and Berker at FAD and on AD, nor the reentrant ordering it predicts in the disordered region, occur. The same results hold on the honeycomb lattice. The proof adapts the correlation-decay method based on the connective constant of self-avoiding walks, developed for the hard-core model, to this three-state system. It combines an exact multicomponent ratio recursion, a quadratic contraction estimate in nonlinear potential coordinates and an extension of the recursion to complex parameters; a finite algebraic positivity certificate supplies the key quantitative inequality.

</details>

## Optimization and control

### [A Fully Adaptive Method for the Optimal Control of Semilinear Elliptic PDEs Under Uncertainty Using Low-Rank Tensors](https://arxiv.org/abs/2612.16997)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16997v1 · relevance 0.19

- **In one sentence**: The paper develops an adaptive, inexact trust-region optimal control algorithm for semilinear elliptic PDEs with uncertain coefficients, using low-rank tensor representations and balancing spatial, stochastic, and solver errors.
- **In plain words**: The paper studies how to steer a system described by equations with random inputs, such as material properties that are only known approximately, so that it behaves as desired. The authors prove a solution exists, derive the gradient needed for optimization, and build a computational method that automatically decides how accurately to compute each part. The text reports that numerical experiments illustrate how the algorithm works and behaves.
- **Why it matters**: Optimal control under uncertainty matters wherever engineering designs must perform well despite unknown parameters. The main contribution is an error-controlled way to keep the computational cost manageable, which may be relevant to high-dimensional uncertainty problems; the text does not show how broadly it would transfer.
- **Background needed**: - Optimal control: choosing an input (control) to make a system's output as close as possible to a goal.
- Elliptic PDE: a partial differential equation describing steady states, such as heat or pressure settling in a material.
- Semilinear: the equation is linear in its highest-order terms but includes a nonlinear term.
- Uncertain coefficients: some parameters in the equation are random, so the solution is a function of both space and randomness.
- Reduced gradient and adjoint equation: a standard trick that gives the slope of the objective with respect to the control using one extra PDE solve.
- Trust-region method: an optimization method that takes steps only within a region where a local model is trusted; "inexact" means the function and gradient are evaluated only to a set accuracy.
- Low-rank tensors: a compressed way to store high-dimensional arrays, here used for the combined spatial and random variables.
- Discretization: replacing a continuous problem with a finite grid or set of basis functions. · level: research-level

<details><summary>Original abstract</summary>

In this paper, an adaptive algorithm for the numerical solution of optimal control problems under uncertainty is presented. A class of semilinear elliptic partial differential equations (PDEs) with uncertain coefficients is analyzed. It governs an optimal control problem, for which the existence of a solution is shown and an adjoint-based expression of the reduced gradient is derived. Error estimates for a deterministic problem are generalized to the stochastic setting to apply an inexact trust-region algorithm to the problem. This method requires the evaluation of the objective function of the optimal control problem and its gradient up to a certain accuracy. These error bounds are transferred to bounds on the solution of the state and adjoint equation. An adaptive solution technique with low-rank tensors for the arising PDEs is presented. It balances the error contributions stemming from the discretization of the physical and stochastic spaces as well as from the inexact solution of the discrete system. Numerical results illustrate the operation and the properties of the algorithm.

</details>

### [An Inexact Trust-Region Algorithm for Constrained Problems in Hilbert Space and Its Application to the Adaptive Solution of Optimal Control Problems with PDEs](https://arxiv.org/abs/2612.16978)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16978v1 · relevance 0.18

- **In one sentence**: An adaptive inexact trust-region method for minimizing a smooth function over a closed convex set in Hilbert space, with global convergence proved and applied to a semilinear elliptic PDE optimal control problem using a posteriori error estimators.
- **In plain words**: This paper is about finding the best setting for a system described by a partial differential equation (a rule for how something like heat or pressure spreads through space), when the controls must stay within limits. The authors design a step-by-step search method that tolerates approximate function values, approximate gradients (slopes), and approximate projections onto the allowed set. They also show how error estimates can be used to decide how finely to discretize the problem, so the accuracy requirements of the method are met.
- **Why it matters**: The method is aimed at optimization problems where exact computations are too expensive, so approximation is built in and its convergence is proven rather than assumed. The authors note the framework is meant to extend to settings such as optimal control under uncertainty, but the text does not show results for those settings.
- **Background needed**: - Optimization: minimizing a function, here subject to constraints (a closed convex set of allowed choices).
- Trust-region method: at each step, the method trusts a simple local model only within a limited radius, and adjusts that radius based on how well the model predicted the real change.
- Hilbert space: an infinite-dimensional space of functions, used to treat unknowns that are functions rather than finite lists of numbers.
- Optimal control with PDEs: choosing a control input so that a system governed by a partial differential equation behaves as desired.
- Semilinear elliptic PDE: a steady-state equation (no time variable) with a nonlinear term, e.g. describing equilibrium temperature or potential.
- A posteriori error estimator: a computable quantity, calculated after a numerical solution is found, that bounds how wrong that solution may be.
- Adaptive discretization: refining a numerical mesh only where needed, to save computation.
- Inexact evaluation: using approximations of the objective, gradient, or projection with controlled error. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates an adaptive, inexact trust-region algorithm for minimizing a continuously differentiable function on a closed convex set in a Hilbert space. It allows for inexact objective function and gradient evaluations as well as an inexactly computed projection onto the feasible set. The global convergence of the method is proved and the implementation of the algorithm is discussed. The method is applied to the reduced formulation of an optimal control problem governed by a semilinear elliptic partial differential equation. A posteriori error estimators for the state and the adjoint state are developed and it is shown how they can be used to control the adaptive discretization such that all error bounds required by the algorithm are satisfied. The investigations of this paper are carried out in a way that makes them extendible to other settings, such as optimal control problems under uncertainty. Numerical experiments illustrate the adaptive behavior of the method.

</details>

## Statistics theory

### [Interaction in Private Estimation for Gaussian Time Series: More Pain, No Gain](https://arxiv.org/abs/2612.16890)
*Yann Issartel, Timoth\'ee Ly, Fran\c{c}ois Roueff* · `math.ST` · arXiv:2612.16890v1 · relevance 0.10

- **In one sentence**: Shows that for spectral density and fixed-lag autocovariance estimation of Gaussian time series under local differential privacy, sequentially interactive mechanisms do not beat non-interactive ones, so the effective sample size stays at N·α⁴.
- **In plain words**: The paper studies how accurately one can learn the statistical structure of a repeating or correlated signal (such as a time series) when each data point is scrambled to protect the person who produced it. A previous study suggested that letting the data collector ask follow-up questions in rounds could recover much of the accuracy lost to this scrambling. This paper argues that, for these problems, such back-and-forth designs do not help, and simple one-shot methods are already as good as possible.
- **Why it matters**: It is a theoretical result that tells researchers not to spend effort on more complicated interactive privacy schemes for these problems, if the lower bounds hold as stated. Its wider relevance depends on whether the same KL-divergence technique carries over to other private estimation tasks; the text does not say.
- **Background needed**: - Local differential privacy (LDP): each person adds noise to their own data before sending it, so the collector never sees raw values. The noise level is set by a privacy parameter α; smaller α means stronger privacy and more noise.
- Effective sample size: the number of independent observations that would give the same accuracy. Here the usual scaling is N·α² for independent data, but the paper's setting gives only N·α⁴, which is much smaller when α is small.
- Non-interactive vs. sequentially interactive: in non-interactive schemes each person's report is sent independently; in interactive schemes the collector can use earlier reports to shape later questions.
- Minimax rate: the best worst-case error any estimator can achieve.
- Spectral density: the frequency-domain description of how a stationary process's variance is spread across frequencies. Autocovariance measures how a signal correlates with a time-shifted copy of itself.
- KL divergence: a measure of how distinguishable two probability distributions are, used here to prove lower bounds. · level: research-level

<details><summary>Original abstract</summary>

We study two estimation problems for centered stationary Gaussian processes under local differential privacy (LDP): spectral density estimation and fixed-lag autocovariance estimation. When restricted to non-interactive LDP mechanisms, the minimax rates for both problems are known to involve an effective sample size $N\alpha^4$. For small $\alpha$, this is much smaller than the usual $N\alpha^2$ for independent observations. Interestingly, previous work reports that allowing sequentially interactive mechanisms restores the larger effective sample size $N\alpha^2$. Our main result, however, shows that no such improvement is possible: for both problems, the effective sample size remains $N\alpha^4$. Thus, the extra effort of designing sequentially interactive estimators brings no gain: simple non-interactive estimators are already minimax optimal. Our lower bounds rely on a new control of the KL divergence between privatized Gaussian laws, valid uniformly over all sequentially interactive LDP mechanisms.

</details>

### [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](https://arxiv.org/abs/2612.17155)
*Thomas Anato, Mana Sakai, Masaaki Imaizumi* · `stat.ML` · arXiv:2612.17155v1 · relevance 0.10

- **In one sentence**: The paper proves that softmax-attention Transformers can, in-context, adaptively learn regression functions whose smoothness varies across the input domain over Besov classes (including small integrability index), reaching a minimax rate up to a log factor by approximating a multiscale bandwidth-selection kernel estimator.
- **In plain words**: The paper asks whether a Transformer, the kind of neural network behind modern language models, can learn a curve or surface from example input-output pairs given in its prompt, even when the curve is smooth in some places and rough in others. The authors show that it can, and that it does about as well as theory allows, up to a logarithmic factor. Their argument rests on the idea that the attention mechanism can imitate a procedure that tries several local window sizes and picks the best one at each location.
- **Why it matters**: It is a theoretical result about what Transformers can provably learn from context, extending earlier work that handled only uniformly smooth functions. Its relevance beyond statistics theory is uncertain; the text does not discuss practical implications.
- **Background needed**: - Nonparametric regression: estimating an unknown function from noisy data without assuming a fixed formula.
- In-context learning: a model learns a task from examples supplied in its input, with no weight updates.
- Transformer and softmax attention: the neural architecture where each input position weighs others via normalized scores.
- Smoothness and Besov classes: a way of measuring how regular a function is, including spatially varying regularity.
- Minimax rate: the best achievable worst-case error rate for an estimation problem.
- Kernel estimator and bandwidth: a local averaging method where the bandwidth sets the neighborhood size; choosing it adaptively trades bias against variance.
- Integrability index: a parameter describing how the smoothness norm is measured; small values allow more irregular functions. · level: research-level

<details><summary>Original abstract</summary>

We investigate the generalization performance of Transformers in an in-context nonparametric regression setting. While Transformers have been shown to learn general classes of smooth functions in-context, it remains unclear whether Transformers can learn functions whose smoothness varies across the input domain. In this study, we show that softmax Transformers can adapt to spatially heterogeneous smoothness in in-context nonparametric regression over Besov classes, including those with a small integrability index. Specifically, we prove that Transformers can achieve a minimax optimal rate up to a logarithmic factor by adapting to local variations in smoothness across the input domain. A key aspect of our proof is that softmax attention enables Transformers to approximate a multiscale estimation procedure that selects among bandwidths of a fixed-order kernel.

</details>

## Statistical methods and applications

### [Conditional Gaussian Graphical Models for Replicated Multivariate Time Series](https://arxiv.org/abs/2612.16878)
*Zeda Li, Qi Xia* · `stat.ME` · arXiv:2612.16878v1 · relevance 0.20

- **In one sentence**: A frequency-domain conditional graphical model for replicated multivariate time series that estimates covariate-dependent spectral precision matrices by jointly smoothing across frequencies and covariates, with double-asymptotic convergence rates and an EEG application.
- **In plain words**: The paper studies how the web of connections between several signals recorded over time (such as brain activity from many EEG channels) changes depending on a person's characteristics, like age or clinical status. The authors extend an existing method, which only works for one time series at a time, so that it can handle many people's recordings at once and let the connections vary smoothly with each person's covariates. They report simulations showing better accuracy and efficiency than existing alternatives, and an application to resting EEG from patients with first-episode psychosis.
- **Why it matters**: Relating brain connectivity to covariates and to cognition is a common goal in neuroscience and public health, so a method that borrows information across similar subjects could be useful. The text reports theoretical convergence rates and simulation gains, but the strength of the clinical findings can only be judged from the full paper.
- **Background needed**: - Multivariate time series: several signals measured over time, such as EEG channels.
- Graphical model: a network in which nodes are variables and edges show direct, conditional dependence between them.
- Spectral (frequency-domain) view: describes a signal by how its power is spread across frequencies, such as slow or fast brain rhythms.
- Spectral precision matrix: the frequency-by-frequency analogue of the inverse covariance matrix; its nonzero off-diagonal entries indicate conditional connections in that frequency band.
- Replicated time series: one time series recorded for each subject, so many subjects are observed.
- Covariate-dependent: the network itself changes with a measured trait, such as age or symptom score.
- Smoothing: estimates are pooled across neighboring frequencies and neighboring subjects so that noisy single estimates are stabilized.
- Double-asymptotic regime: theory where both the series length and the number of subjects grow. · level: research-level

<details><summary>Original abstract</summary>

Understanding how conditional dependence structures in multivariate time series vary with covariates is essential in many scientific fields, including neuroscience, public health, and economics. Existing frequency-domain approaches based on the spectral precision (inverse spectral) matrix are effective for graphical modeling but are typically limited to a {\it single multivariate time series} and cannot accommodate subject-level heterogeneity. We introduce a frequency-domain conditional graphical model for {\it replicated multivariate time series} that allows estimation of covariate-dependent conditional networks. The proposed method facilitates not only the estimation of covariate-dependent spectral precision matrices but also inference on summary measures such as frequency-band-specific connectivity. Model estimates are obtained by jointly smoothing spectral matrices across both frequencies and covariates, efficiently borrowing information across neighboring subjects. We establish convergence rates under a double-asymptotic regime, demonstrating the efficiency gains from joint estimation across subjects. Simulation studies confirm the accuracy and efficiency of the proposed method compared with existing alternatives. An application to resting-state EEG data from patients with first-episode psychosis reveals clinically meaningful associations between brain connectivity and cognitive performance.

</details>

### [Discrete HAR models for persistent count time series](https://arxiv.org/abs/2612.17081)
*Keerthi Venkatesh, Luiza Piancastelli, Wagner Barreto-Souza* · `stat.ME` · arXiv:2612.17081v1 · relevance 0.16

- **In one sentence**: The paper proposes discrete HAR (dHAR) models for count time series, extending Corsi's continuous HAR framework with an observation-driven discrete conditional distribution whose mean combines daily, weekly and monthly lag averages, and establishes stationarity and ergodicity, conditional maximum likelihood estimation, and simulation checks on standard errors.
- **In plain words**: Many real-world quantities come as whole-number counts, such as deaths per day or trades per minute, and these counts tend to stay high or low for stretches of time. This paper builds a model for such counts that looks at short-term, weekly and monthly patterns together. The authors test it on daily New York City COVID-19 deaths and on daily trading counts for Boeing stock, and report that it captures persistence across these different time spans.
- **Why it matters**: Count data with long memory show up in public health, finance and other fields, so a simple way to model persistence at several horizons may be useful. The text does not indicate how the model compares with existing count-data models beyond its own simulations and two applications, so its wider value is uncertain.
- **Background needed**: - Time series: data recorded in sequence over time, where past values help predict future ones.
- Count data: whole numbers (0, 1, 2, ...), so ordinary continuous-data methods often do not fit well.
- HAR model (Corsi, 2009): a model that averages recent values over day, week and month to capture persistence; this paper adapts it to counts.
- Stationarity: the statistical behaviour of the series does not drift over time; ergodicity means long averages settle to stable values.
- Conditional maximum likelihood: estimating parameters by finding the values that make the observed sequence most probable, given the past.
- Standard errors and bootstrap: measures of how uncertain the estimated parameters are; the paper compares two ways of computing them. · level: research-level

<details><summary>Original abstract</summary>

This paper introduces discrete Heterogeneous AutoRegressive (dHAR) models designed to capture persistent dependencies in count time series inspired by the continuous HAR models by Corsi (2009). The proposed observation-driven framework assumes a discrete conditional distribution given the past observations and incorporates short-term (daily), medium-term (weekly) and long-term (monthly) dependencies into the conditional mean using lag averages of past observations and conditional means. Stationarity and ergodicity of the dHAR models are established. Model parameters are estimated via conditional maximum likelihood, with finite-sample properties evaluated through Monte Carlo simulations alongside a comparison of Hessian-based and parametric bootstrap standard errors. Empirical applications to daily New York City COVID-19 mortality counts (public health) and Boeing trading intensity counts (finance) demonstrate that the dHAR model effectively captures multi-horizon temporal persistence across distinct fields.

</details>

## AI industry news

### [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.15

- **In one sentence**: A news item titled "Phonon TTS now speaks 15 languages," which suggests an update to a text-to-speech system called Phonon, but the body text is missing, so its details cannot be verified.
- **In plain words**: The item appears to be about Phonon, a text-to-speech tool (software that turns written text into spoken audio), now supporting 15 languages. The article body is empty, so I cannot say how it was built, how well it works, or who made it.
- **Why it matters**: Expanding a speech tool to more languages can make it useful to more people, but the text gives no evidence of quality or reach, so its importance is unclear. It may relate to wider efforts to make voice technology work across languages, but that is an inference, not something the item states.
- **Background needed**: - Text-to-speech (TTS): software that reads written text aloud in a synthetic voice.
- Languages supported: a tool may be trained on each language separately, so adding languages takes data and testing.
- Speech quality for less common languages is often weaker than for widely spoken ones.
- The title alone is the only reliable information here; check the original source for details. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.12

- **In one sentence**: A news item titled "The Open Data Behind Nemotron Models" that, as provided, has no body text, so its specific content about the datasets used for NVIDIA's Nemotron models cannot be confirmed.
- **In plain words**: This item appears to be about the publicly shared training data used to build Nemotron, a family of AI language models. The text itself is missing, so I cannot say what data was released, how it was collected, or what results were reported. Only the title is available.
- **Why it matters**: Open training data for AI models matters to people who study how these systems learn and whether their outputs can be checked or reproduced. Without the article text, I cannot say what it claims or how significant it is.
- **Background needed**: - Language models are AI systems trained on large collections of text to predict and generate language.
- Training data is the material a model learns from; whether it is public affects how others can inspect or repeat the work.
- "Open data" usually means datasets that anyone can download and reuse, subject to a license.
- Nemotron is the name of a model family associated with NVIDIA; the title suggests its training data is publicly described or released.
- The full article would be needed to judge the specifics. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [Accelerating Color’s beta development with open models](https://huggingface.co/blog/color-speech)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A short news item titled "Accelerating Color's beta development with open models," but the body text is missing, so its specific content cannot be confirmed.
- **In plain words**: The article appears to be about how a company named Color used open AI models to speed up the testing stage of a product it is building. The text itself is empty, so I cannot say which models were used, what was built, or what results were reached.
- **Why it matters**: Using openly available AI models to speed up product development is a topic of wide interest in the industry, but this item gives too little to judge its significance. It may connect to debates about open versus closed AI models, though this is an inference from the title only.
- **Background needed**: - "Beta" means an early test version of a product, released to a limited group before full launch.
- "Open models" are AI models whose underlying code or weights are publicly available, so companies can adapt them rather than rely only on a provider's service.
- The title alone does not show what Color makes or how much speed-up, if any, was achieved. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [Instinct brings its AI agent to Google Messages with RCS support](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Instinct's AI agent is now reachable through Google Messages via RCS messaging, using a Google partnership and requiring no separate app.
- **In plain words**: An AI assistant called Instinct can now be reached through the standard messaging app on Android phones, Google Messages. Users can chat with it over RCS, the newer texting system that replaces basic SMS, without installing anything new. The article describes this as a partnership with Google and says little beyond that.
- **Why it matters**: It is a small example of AI tools being built into everyday messaging instead of separate apps, which may matter for how people access AI assistants. The article gives no usage figures or details of what the agent can do, so its wider significance is unclear.
- **Background needed**: - AI agent: a software assistant that can carry out tasks for a user, not just answer questions.
- RCS (Rich Communication Services): an upgraded version of standard text messaging that supports features like read receipts and richer media.
- Google Messages: Google's default texting app on many Android phones.
- Partnership: a business arrangement between Instinct and Google; the article does not describe its terms. · level: introductory

<details><summary>Original abstract</summary>

The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download.

</details>

### [Nothing plans to be more than a challenger in AI wearables, says Carl Pei](https://techcrunch.com/2026/12/09/nothing-plans-to-be-more-than-a-challenger-in-ai-wearables-says-carl-pei/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Nothing CEO Carl Pei says the company aims to be a challenger, not a leader, in AI wearables, and that Nothing is not yet an AI-native company in its internal processes.
- **In plain words**: Carl Pei, who runs the consumer electronics company Nothing (known for its transparent-design phones and earbuds), says the firm does not plan to lead the market for AI-powered wearable devices, only to compete as a challenger. He also admits the company is not yet built around AI in how it works internally, and says he wants it to move faster. The text is a short excerpt, so it gives no details on specific products or timelines.
- **Why it matters**: It is a candid statement about strategy from a well-known startup in a crowded market for AI gadgets such as smart earbuds and glasses. Beyond that, the excerpt offers little detail, so its wider significance is unclear.
- **Background needed**: - Nothing is a consumer tech company founded by Carl Pei, a former OnePlus executive, that sells phones, earbuds and other gadgets.
- "AI wearables" means body-worn devices, such as earbuds, watches or glasses, that use artificial intelligence features like voice assistants.
- "Challenger" is a business term for a smaller firm trying to take share from market leaders rather than dominating the market itself.
- "AI-native" describes a company whose products and daily operations are built around AI from the start, rather than adding AI later. · level: introductory

<details><summary>Original abstract</summary>

Pei said that Nothing is not an AI-native company yet in its processes and he wants it to move faster.

</details>

## Model architectures and training

### [LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine](https://arxiv.org/abs/2612.15928)
*Guanxiong Luo, Qianjun Zheng, Tianchi Yu et al.* · `cs.LG` · arXiv:2612.15928v1 · relevance 0.28

- **In one sentence**: LoopBit converts a dense language model checkpoint into a low-bit (mostly ternary) looped model via distillation, adds small 16-bit per-pass corrections initialized from quantization error, and applies loop-only reinforcement learning with LoopCD decoding, reporting gains on reasoning and agentic benchmarks for Qwen3.5-4B.
- **In plain words**: Compressing a language model to very few bits per weight makes it small and cheap, but it tends to lose its ability to work through long chains of reasoning. This paper takes a different route: it reuses one small compressed block of layers several times in a loop, and gives each pass a tiny full-precision correction so that later passes refine the answer instead of repeating the same step. The authors report that, on Qwen3.5-4B, the resulting 1.42 GB model beats a 1.30 GB ordinary compressed model trained on the same data, and that further reinforcement learning applied only to the loop parameters improves several benchmark averages.
- **Why it matters**: It offers a possible way to trade extra computation at run time for better reasoning without increasing the stored model size, which matters for running capable models on small devices. The text reports results on a single model family, so how far the gains generalize to other models or tasks is not shown here.
- **Background needed**: - Quantization: storing model weights with fewer bits (here, mostly "ternary", about 1.6 bits, meaning values of -1, 0 or +1) to shrink file size.
- bf16: a standard 16-bit number format used as the full-precision reference.
- Distillation: training a smaller or compressed model to imitate a larger original model's outputs.
- Looped model: a network that applies the same layers repeatedly, adding computation without adding stored weights.
- Low-rank correction: a small add-on matrix, stored at higher precision, that patches errors left by the compressed core.
- Reinforcement learning (RL) with rollouts: the model generates answers, which are scored and used to update its parameters.
- Benchmarks cited: a "core" average across general tasks, AIME (a competition math exam), and agentic and reasoning tasks. · level: research-level
- Matched keywords: pretraining, distillation, quantization

<details><summary>Original abstract</summary>

Below two bits per weight, distilled language models keep most of their knowledge but lose long-chain reasoning: a $1.30$ GB ternary Qwen3.5-4B retains $86\%$ of the bf16 core score but only $29\%$ of its AIME score. Looping layers adds computation without adding bits, yet strong looped models are pretrained as loops from scratch. We present LoopBit, which converts a dense checkpoint into a low-bit looped model by distillation, with no looped pretraining. Every pass reuses one shared ternary core, and each refinement pass adds its own 16-bit low-rank correction, initialized from the quantization error the previous pass leaves, so the loop learns to refine rather than repeat. Because all pass-specific parameters are 16-bit, reinforcement learning can then train the loop alone, leaving the ternary core, the one-pass model and the file size unchanged; we train it on rollouts decoded with LoopCD, which extrapolates the change a loop makes to the hidden state at no extra compute. On Qwen3.5-4B, the $1.42$ GB LoopBit model ($5.9\times$ smaller than bf16) beats a $1.30$ GB unlooped ternary model trained on the same data by $1.9$ points on the thinking-mode core average and $3.8$ on AIME. Loop-only RL with LoopCD decoding then raises every benchmark average (core $+2.1$, AIME 2025/26 $+6.5$, agentic & reasoning $+7.0$, non-thinking core $+3.1$) with no significant loss on any benchmark, and widens the looped model's lead over its own single pass, which RL leaves unchanged, from $3.4$ to $4.8$ core and from $7.1$ to $11.5$ AIME points.

</details>

### [Darija Transformer: A From-Scratch Transformer Encoder for Algerian Dialect Sentiment Classification](https://arxiv.org/abs/2612.15576)
*Lotfi Djebbar* · `cs.CL` · arXiv:2612.15576v1 · relevance 0.27

- **In one sentence**: A from-scratch Transformer encoder for binary sentiment classification of Algerian Darija social-media comments is compared against a character n-gram TF-IDF SVM and a fine-tuned DziriBERT on one shared split, with a manual audit of corpus labels.
- **In plain words**: The paper looks at teaching a computer to tell whether short online comments written in Algerian Darija (a spoken Arabic dialect mixed with French and a Latin-letter style called arabizi) are positive or negative. The authors built a small neural network from scratch with no prior training and compared it with a simpler word-counting method and with a model that had been pretrained on large amounts of text. The from-scratch model scored 79.4% accuracy, below the simpler method (84.5%) and the pretrained model (87.4%), and a manual check suggested that about a quarter of its apparent mistakes were labelling errors in the dataset rather than model errors.
- **Why it matters**: It gives a measured picture of what a modest-sized, from-scratch model can and cannot do for a low-resource language with messy spelling, and it warns that label quality in such datasets may distort how models are judged. The findings are specific to one corpus of about 11,600 comments, so they are best read as evidence for this setting rather than a general rule.
- **Background needed**: - Sentiment classification: deciding whether a text expresses a positive or negative opinion.
- Low-resource language: a language with little digital text and few tools, so models have less data to learn from.
- Transformer encoder: a neural network design that uses "self-attention" to weigh how words relate to each other within a text.
- Pretraining and fine-tuning: first training a model on large general text, then adapting it to a specific task; the paper's from-scratch model skips the first step.
- TF-IDF with a linear SVM: a classical method that counts word or character fragments and draws a straight dividing line between classes.
- Character n-grams: short sequences of letters used as features, which can cope with inconsistent spelling.
- Arabizi: Arabic written in Latin letters with digits standing for sounds not in the Latin alphabet (for example, 3 for an Arabic letter).
- Macro-F1: an accuracy-style score that averages performance across classes equally.
- Labelling error: a case where the human-assigned "correct" answer in the dataset is itself wrong. · level: intermediate
- Matched keywords: transformer, attention, pretraining

<details><summary>Original abstract</summary>

Algerian Darija is a low-resource language for NLP: it has no standardized orthography and is written with a constant mix of Arabic script, French, and arabizi (Latin-script Arabic with digits standing in for letters), often within a single message. We implement a Transformer encoder entirely from scratch in PyTorch and train it, without any pretraining, for binary sentiment classification of Algerian social-media comments, then place it between two controlled reference points evaluated on the identical split: a TF-IDF linear SVM and a fine-tuned DziriBERT. Before training, we audit candidate corpora quantitatively and reject two commonly used "Algerian dialect" datasets, one of which contains no Latin-script text at all. On the retained corpus (11,658 comments), the 4.65M-parameter from-scratch model reaches 79.4% test accuracy (macro-F1 0.794). This is well above the neural baselines published with the corpus, but below a character n-gram TF-IDF SVM trained on the same split (84.5%) and below DziriBERT (87.4%, 124M parameters); all pairwise differences are statistically significant. With roughly 9,000 labelled examples, self-attention trained from scratch therefore does not match sparse lexical features, and pretraining is what moves beyond them. Finally, a manual re-annotation of a stratified sample of test errors indicates that about a quarter of all apparent errors, and a majority of the errors shared by both neural models, are corpus labelling mistakes rather than model mistakes.

</details>

## Machine learning theory

### [Affine invariant convergence of Fisher--Rao gradient flows and their discretizations for Gaussian variational inference](https://arxiv.org/abs/2612.16109)
*Zheyuan Lai, Yifan Chen* · `math.ST` · arXiv:2612.16109v1 · relevance 0.32

- **In one sentence**: Analyzes convergence of the Fisher--Rao (natural-gradient) flow for Gaussian variational inference, proves its affine invariance, and derives affine-invariant discretizations with global and local convergence guarantees.
- **In plain words**: The paper studies a way of approximating a complicated probability distribution with a simple bell-shaped (Gaussian) one, by repeatedly nudging the approximation downhill. It shows that this particular nudging rule behaves the same way no matter how the problem is stretched, rotated or shifted by an invertible linear change, which a more common method does not. The authors prove the method converges for well-behaved targets and give practical step-by-step versions of it, tested on synthetic examples and Bayesian logistic regression.
- **Why it matters**: Variational inference is a standard tool for approximate Bayesian computation, and the question of which geometry to use for optimisation affects how fast and how reliably it runs. The affine-invariance result and the logarithmic dependence on condition number near the optimum are the main claims; their practical weight depends on how the experiments compare against existing methods, which the summary text does not detail.
- **Background needed**: - Variational inference: approximating a hard-to-compute probability distribution by a simpler family, here Gaussians, found by optimisation.
- Gradient flow: the continuous-time limit of gradient descent, moving a parameter downhill on a loss surface.
- Fisher--Rao / natural gradient: a way of measuring distance between probability distributions that respects their statistical structure, so steps do not depend on how parameters are written.
- Wasserstein gradient flow: an alternative geometry from optimal transport, which the paper contrasts with.
- Affine invariance: results do not change if the problem is rescaled or shifted by an invertible linear map.
- Strong log-concavity and condition number: the target distribution has a single well-shaped peak; the condition number measures how stretched that peak is, and slows convergence when large.
- Discretization: turning the continuous flow into finite update steps (here Riemannian gradient descent and Bregman proximal methods). · level: research-level
- Matched keywords: optimal transport, convergence rate

<details><summary>Original abstract</summary>

Gradient flows provide a common geometric approach to sampling and variational inference. We study the Fisher--Rao gradient flow, also known as the natural-gradient flow, for Gaussian variational inference. In addition to the often-quoted invariance under reparameterization of the variational family, the flow is \emph{affine invariant}: applying an invertible affine map to the target and the initial Gaussian transforms the whole trajectory accordingly, unlike standard Wasserstein gradient flows in optimal transport geometry. For smooth, strongly log-concave targets, we first prove global convergence of the flow at a rate that depends only on the condition number in the best linear coordinates. We derive two natural affine-invariant discretizations using Riemannian gradient descent and Bregman proximal methods. Both have global convergence guarantees with exact or sampled Gaussian expectations, and variance reduction improves the sampling bounds. Near the optimum, the convergence rate of the flow exhibits \textit{logarithmic} rather than linear dependence on the condition number in fixed dimension, and we also provide sharp rates when the dimension and condition number grow together in different scaling regimes. Experiments on synthetic targets and Bayesian logistic regression illustrate the theory and show practical advantages of the Fisher--Rao methods.

</details>

### [Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective](https://arxiv.org/abs/2612.16121)
*Anran Xu, Lindsey J. Heagy, Kamran Karimi et al.* · `cs.LG` · arXiv:2612.16121v1 · relevance 0.30

- **In one sentence**: This paper studies how the learning rate and optimizer dynamics, rather than only the network architecture, shape the implicit regularization of neural-network reparameterization used in geophysical inversion, tested on muon tomography, DC resistivity, and seismic tomography synthetics.
- **In plain words**: Scientists who infer underground structure from indirect measurements sometimes let a small neural network stand in for the unknown model, then fit that network to the data. This paper asks why this works and finds that the step size used during fitting (the learning rate) changes how sharp the recovered boundaries are and how compact the target looks. Tests were run only on computer-generated examples in three survey types.
- **Why it matters**: The work offers a way to tune the behavior of a widely discussed inversion technique through a simple optimizer setting, instead of only through network design. It borrows ideas from supervised deep learning about implicit bias and two-phase learning, but the evidence shown here is limited to synthetic tests, so how far it transfers to real field data is unclear.
- **Background needed**: - Geophysical inversion: estimating hidden subsurface properties (density, resistivity, seismic speed) from surface measurements.
- Regularization: extra constraints that favor plausible answers when data alone are not enough.
- Implicit neural representation / test-time learning: fitting a small neural network to a single dataset, where the network's structure itself acts as a constraint.
- Implicit bias of an optimizer: the tendency of gradient descent to settle on particular solutions among many that fit the data.
- Learning rate: the step size of each update; larger steps can make the loss rise briefly before falling (the "catapult" effect).
- Loss landscape sharpness: how quickly the fit error grows when parameters move away from a solution; flatter minima are usually more stable.
- Positional encoding: transforming input coordinates into sinusoidal features so the network can represent finer detail. · level: research-level
- Matched keywords: implicit bias, convergence rate

<details><summary>Original abstract</summary>

Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversion. These methods provide implicit regularization effects, that can complement explicit regularization. Previous studies have focused on effective neural network architectures, but how these methods learn during an inversion has received little attention. Drawing on studies of implicit regularization in supervised learning, we show that the benefits of TTL come not only from the inductive bias of the network but also from the implicit bias of the optimizer. We find that the learning rate can be tuned to control smoothness of boundaries and compactness of target in inverted geophysical models. We compare sharpness values (curvature of the loss landscape at a limit) and show the catapult effect (loss increases at beginning of learning, before decreasing and converging). We find that a larger learning rate tends to cause the optimization to land in a flatter minimum and that flatter minima are associated with sharper boundaries of the recovered target. We argue that the effect of a large learning rate is associated with two-phase learning, which is a process that allows the optimization to escape a sharp region, which is observed and explained in supervised learning methods. We also find that positional encoding introduces an inductive bias that affects the convergence rate and the features recovered. We test our hypotheses using synthetic examples in three-dimensional muon tomography surveys, two-dimensional direct current resistivity surveys, and two-dimensional seismic tomography surveys.

</details>

## Large language models

### [BAE: Machine Translation Evaluation Beyond Semantic Adequacy](https://arxiv.org/abs/2612.15964)
*Ching Wing Kwok, Yichen Lu, Yuxuan Wang et al.* · `cs.CL` · arXiv:2612.15964v1 · relevance 0.22

- **In one sentence**: BAE proposes a reference-free, rubric-grounded and interpretable method for machine translation evaluation that goes beyond semantic adequacy, with a benchmark (BAE-Bench) and a family of 4B–9B evaluator models (BAE-Series).
- **In plain words**: Automatic tools that grade machine translations often check mainly whether the meaning was kept, and they rarely explain their scores. This paper introduces a grading scheme (a hierarchical rubric) covering translation quality beyond meaning, a benchmark built by deliberately modifying good translations to create graded examples, and a set of models trained to score translations and explain the reasons. According to the abstract, the models beat the baselines tested on the authors' benchmark and show some transfer to another dataset.
- **Why it matters**: Judging translation quality automatically is a practical problem for anyone who relies on machine translation, and explainable scores could make such judgments easier to check. The reported gains are from the authors' own benchmark, so how well they hold up on independent data is not yet established.
- **Background needed**: - Machine translation (MT): software that translates text between languages.
- Evaluation metrics: automatic scores that estimate how good a translation is, often compared against human ratings.
- Semantic adequacy: whether the translation keeps the original meaning.
- COMET: a widely used learned metric for translation quality.
- LLM-based evaluator: a large language model asked to grade a translation.
- Reference-free: scores a translation without needing a human-written reference translation.
- Correlation (Spearman, Pearson): measures of how closely automatic scores track human judgments; higher is better.
- MQM24: a human-annotated translation error dataset used here for cross-lingual testing.
- Zero-shot: applied to a new setting without extra training on it. · level: intermediate

<details><summary>Original abstract</summary>

Machine translation metrics and LLM-based evaluators have made substantial progress in translation evaluation. However, existing methods such as COMET primarily focus on translation correctness and offer limited interpretability. Evaluating overall translation quality beyond semantic adequacy remains challenging. We present BeyondAdeEval (BAE), a reference-free and interpretable method for evaluating translation quality from semantic adequacy to finer-grained quality beyond semantic adequacy. We design BAE-Rubric, a principled, human-aligned hierarchical rubric that formalizes translation quality, guides data construction, and enables our model to learn structured, rubric-grounded rationales. Building on this rubric, we introduce (i) BAE-Bench, a preference-graded translation benchmark constructed through controlled modification of high-quality translations, with 6,960 training samples and a human-annotated test set supporting pointwise scoring and pairwise ranking; and (ii) BAE-Series, a family of evaluation models from 4B to 9B parameters that produces human-aligned, multidimensional, and explainable translation evaluations. On BAE-Bench, our models outperform all evaluated baselines, achieving relative improvements of 28% and 24% in Spearman and Pearson correlation over the strongest learned metrics. We also achieve state-of-the-art performance on T-index (Human) and demonstrate zero-shot cross-lingual generalization on MQM24. Our code and data are available at https://github.com/SeleiXi/BAE

</details>

### [Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models](https://arxiv.org/abs/2612.17084)
*Curtis Siemens* · `cs.CL` · arXiv:2612.17084v1 · relevance 0.14

- **In one sentence**: A training-free method (Semantic Gravity Fields) replaces a transformer's growing key-value cache with a fixed-size field plus an on-disk "orbital memory" for exact recall, evaluated on an unmodified Gemma 4 E2B model on RULER tasks up to 4M tokens.
- **In plain words**: Language models normally need more and more memory the longer a conversation or document gets, so very long inputs are costly or need extra machinery. This paper proposes a way to keep the model's working memory at a fixed small size, saving the exact details to disk and pulling them back in when they are needed. On one small model, the authors report that the method holds up on long-context tests at lengths where a standard memory cache would be far too large.
- **Why it matters**: If the reported results hold up, it suggests long-context memory can be handled without retraining the model, which matters for running models on ordinary hardware. The text is a single preprint with its own benchmarks, so independent replication would be needed before drawing wider conclusions; the authors themselves say the remaining errors lie in how the model uses recalled information.
- **Background needed**: - Key-value (KV) cache: the stored intermediate data a transformer keeps for every token it has read; it grows with input length.
- RULER: a benchmark of long-context tasks (such as finding and reasoning over facts buried in long text) used to test how well models use long inputs.
- Training-free: the method changes how memory is handled at run time and does not retrain the model's weights.
- Streaming cache: a baseline that keeps only a fixed window of recent tokens.
- Effective parameters: the model's size measure (Gemma 4 E2B is described as about 2B effective parameters, trained to 128K tokens).
- Retrieval pipeline: an external search system that fetches relevant text for a model to read. · level: research-level

<details><summary>Original abstract</summary>

A transformer's key-value (KV) cache grows with every token it reads, so long context is usually paid for with memory, with retraining, or with a retrieval pipeline outside the model. We evaluate Semantic Gravity Fields (SGF), a training-free replacement for the KV cache of an unmodified model. SGF keeps a fixed-size field that represents the whole history the model has read, not a window of recent tokens. Beside the field it writes the exact details it may need later to an orbital memory on disk, and brings them back into the model's context when a later turn needs them (orbital recall). On Gemma 4 E2B, a model of about 2B effective parameters trained to 128K tokens, SGF's resident state, what it holds in RAM and GPU memory, is about 19 MB at every length from 4K to 4M tokens. On the 13 RULER tasks SGF matches or beats full KV at five of six lengths up to the trained context, finishing at 87.1 against 72.5 at 128K, and keeps going: 86.3 at 1M, 80.7 at 2M and 82.4 at 4M, where a full-KV cache would need 25.8 GB. The decline from 128K to 4M is not distinguishable from zero. A streaming cache of the same size falls to 10.6 by 128K. At 2M the curve is within a point of the strongest published result, from a 9B model retrained on about 2T tokens. These are the highest scores we found at 1M and 2M for a method that does not train the model. At 4M it is the only full RULER result we found for a method that does not train the model. Two 20,000-turn conversations (8.4M and 9.2M tokens, two model families) run with flat memory, speed and hand-checked failure rate. In a four-year, 2M-token conversation with 424 questions about facts mentioned in passing, E2B answers 71% correctly with thinking on. Most of the remaining misses come from how the model uses what orbital recall gives it, so these scores should rise with larger models.

</details>

## Computer vision

### [Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models](https://arxiv.org/abs/2612.15965)
*Zhengqing Wang, Samuel Li, Pujith Kachana et al.* · `cs.CV` · arXiv:2612.15965v1 · relevance 0.14

- **In one sentence**: A self-supervised method that learns geometry- and motion-focused video representations by encoding cross-frame attention maps as spatiotemporal latent tokens, with asymmetric latent spaces and appearance-free attention to keep appearance out of the representation.
- **In plain words**: This paper is about teaching a computer vision model to understand how the scene in a video moves and how its shape is laid out, without relying on labeled data or on how things look. The authors build on earlier "latent action" models and represent dense motion as a grid of hidden codes that capture which points in one frame match points in the next. They report that this gives strong results on standard geometry and motion benchmarks under their controlled test setup.
- **Why it matters**: Learning geometry and motion without labels could reduce the need for expensive annotated data in tasks like optical flow and camera pose estimation. The text reports competitive optical flow results with far fewer labeled pairs and gains on out-of-distribution camera videos, but these are claims from the authors under controlled settings, and their broader significance as a "new paradigm" remains to be shown by independent work.
- **Background needed**: - Self-supervised learning: training a model on unlabeled data by having it predict parts of its own input.
- Optical flow: estimating how each pixel moves between two video frames.
- Camera pose estimation: working out where a camera was and how it was oriented.
- Latent action models: models that infer the hidden "action" or change linking one frame to the next.
- Attention maps: grids showing which parts of one image a model links to parts of another; here they reveal point-to-point correspondences.
- Latent tokens: compact learned codes representing parts of the data.
- Benchmarks such as Sintel Final (a standard optical flow test set) and out-of-distribution tests (data unlike the training data). · level: research-level

<details><summary>Original abstract</summary>

We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all existing state-of-the-art methods, including VGGT-Omega, on out-of-distribution hand-mounted camera videos. Our results position Latent Attention Models as a potential new paradigm for self-supervised representation learning focused on geometry and motion.

</details>

### [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)
*Jiaxing Yu, Dongyang Ren, Yishuo Xu et al.* · `cs.CV` · arXiv:2612.16990v1 · relevance 0.13

- **In one sentence**: PersistentMem adds a continually updated RGB-D (color plus depth) 3D memory, aligned geometrically, to a video world model so that generated video stays spatially consistent over long rollouts, especially when revisiting earlier scenes.
- **In plain words**: This paper is about AI systems that generate video of a virtual world in response to user actions, such as moving a camera through a scene. These systems tend to drift: when they return to a place they already showed, the layout can look different than before, and the problem gets worse the longer the video runs. The authors propose a memory that stores a 3D picture of the scene, including depth, and keeps it updated as the video is generated.
- **Why it matters**: Keeping a scene consistent over long periods is a core obstacle for using generated video as a stand-in for an interactive environment, such as for simulation or training agents. The text reports that the method is more stable than existing approaches over extended rollouts, but it gives no further quantitative detail in the summary, so the size of the gain is unclear.
- **Background needed**: - Video world model: a generative model that predicts the next video frames given past frames and actions, acting like a simulated environment.
- Spatial consistency: whether objects and layouts stay in the same place and look the same when the camera revisits them.
- RGB-D: images that store color (RGB) plus depth, the distance from the camera to each point.
- Geometric alignment: lining up new views with stored 3D information so they match the same physical space.
- Rollout: running a model forward step by step, feeding its own outputs back in, to produce a long sequence.
- Training strategy: the specific way the model is taught to use the memory; the summary does not describe it in detail. · level: research-level

<details><summary>Original abstract</summary>

Video world models predict future states through video generation conditioned on scene history and interactive controls.Maintaining spatial consistency remains challenging over long-horizons, particularly when revisiting previously established scenes. Recent advances in memory mechanisms have improved generation consistency, yet their effectiveness degrades as generation extends. We present PersistentMem, a continual 3D memory mechanism for long-horizon video world models. Our method maintains a persistent RGB-D memory through geometric alignment and constructs 3D geometry for subsequent video generation. We further introduce a training strategy to effectively integrate this memory into long-term video generation. Extensive experiments demonstrate that PersistentMem maintains more stable spatial consistency than existing methods over extended rollouts.

</details>

## Reinforcement learning

### [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560)
*Ruiqi Shi, Sinno Jialin Pan* · `cs.AI` · arXiv:2612.16560v1 · relevance 0.17

- **In one sentence**: CaIR adds an intrinsic reward to LLM reinforcement learning, where an auxiliary LLM clusters training rollouts by pattern and rewards responses in smaller groups to counter premature convergence.
- **In plain words**: Training language models with reward-based trial and error often makes them settle on a few familiar answer styles and stop trying new ones. This paper proposes a bonus signal that pays the model more for producing unusual kinds of answers. The authors report that it reduces this early settling across math, coding, and professional question-answering tasks, with a 15.0% gain in Pass@16 on Codeforces.
- **Why it matters**: Limited exploration is a known obstacle to getting more out of LLM training, so a practical fix is worth watching. The text does not show how the bonus compares with other exploration methods or how robust the gains are across models, so the broader significance is uncertain.
- **Background needed**: - Reinforcement learning (RL): training by rewarding good outputs and penalizing bad ones.
- Large Language Model (LLM): a text-generating AI model being trained here.
- Rollout: one complete sampled response the model produces during training.
- Premature convergence: the model locks onto a narrow set of answers too early.
- Intrinsic reward: an extra self-generated bonus that encourages exploration, separate from the task's correctness reward.
- Pass@k: the chance that at least one of k sampled attempts solves a problem.
- Codeforces: a competitive programming contest platform used as a coding benchmark. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

</details>

### [Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076)
*Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin et al.* · `cs.CV` · arXiv:2612.16076v1 · relevance 0.17

- **In one sentence**: Video-CER trains video question-answering models with reinforcement learning, using counterfactual sufficiency and necessity rewards from a frozen evidence scorer, so they learn to cite the right time segments without any timestamp annotations.
- **In plain words**: Video AI systems can often answer a question about a clip without showing which moment in the clip supports the answer, which makes their answers hard to check. This paper proposes a training method that teaches a model to point to the relevant time segments using only the question and correct answer, with no hand-labeled timestamps. The authors report gains of 7.6 points on NExT-GQA and 7.2 points on ReXTime in grounded answer accuracy over the base model.
- **Why it matters**: Being able to see which part of a video backs up an answer makes AI video answers easier to verify, which matters for areas like surveillance or medical video review. Avoiding expensive timestamp labels could make this kind of grounding easier to scale, though the text does not show how well it transfers beyond the benchmarks it reports.
- **Background needed**: - Video question answering (VideoQA): a model answers a question about a video.
- Temporal grounding: identifying the specific time span in a video that supports an answer.
- Reinforcement learning (RL): a model improves by receiving reward signals for its outputs, rather than learning from labeled examples alone.
- GRPO (Group Relative Policy Optimization): an RL method that compares several sampled answers to the same question to decide which ones to reinforce.
- Counterfactual reward: a score based on what happens when evidence is kept or removed. Sufficiency asks whether a segment alone supports the answer; necessity asks whether removing it weakens support.
- Frozen evidence scorer: a fixed (not updated during training) model that judges how well the cited segments support the answer.
- Benchmarks: NExT-GQA and ReXTime are standard test sets for grounded video question answering and temporal grounding. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.

</details>

## AI safety and alignment

### [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)
*Tao Han, Haiyan Yin, Jie-Jing Shao* · `cs.CR` · arXiv:2612.16507v1 · relevance 0.33

- **In one sentence**: The paper shows that adversarial image perturbations crafted on a public "sibling" model adapted from the same pretrained checkpoint transfer well to private decision models, and that fusing a bank of public models improves this transfer, with adversarial training helping mainly within the training domain.
- **In plain words**: Companies often build specialized decision-making AI, such as financial risk tools, by quickly adapting a few public base models. This paper argues that this shortcut also makes those tools easier to fool: small, carefully designed changes to images can be crafted on a public relative of a private model and still cause its decisions to flip. The authors also report that combining several public models gives stronger attacks, and that adversarial training helps mostly in the domain it was trained on.
- **Why it matters**: It points to a supply-chain style risk: if many deployed models share ancestors, an attacker with only public models may be able to target private ones, which bears on how such systems are audited and defended. The text reports results on six held-out targets and three seeds, but the abstract alone does not show how broadly these results generalize beyond the tested models and domains.
- **Background needed**: - Adversarial perturbation: a small, often invisible change to an input (here an image) that makes a model give a wrong output.
- Transfer attack: crafting the perturbation on one model (a stand-in) and using it against a different model, without access to the target's internals.
- White-box attack: an attack that uses full access to the target model's internals; used here as a stronger reference point.
- Attack success rate (ASR): the share of inputs the attack changes the model's decision on, here measured among initially correct decisions.
- Fine-tuning from a shared checkpoint: developers start from a public pretrained model and adapt it, so sibling models often share features.
- Adversarial training: training a model on perturbed inputs to make it more robust.
- Benchmarks named: Hateful Memes, FinMME, KIE (key information extraction), and DecisionRobust. · level: research-level
- Matched keywords: alignment, AI safety, red teaming

<details><summary>Original abstract</summary>

Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations flip 55.9\% of initially correct decisions, compared with 15.4\% for the shared ancestor and 62.5\% for white-box attacks on the same targets. Layer-depth and gradient analyses reveal that this sibling advantage crystallizes at the final decision readout and siblings retain shared spatial sensitivities and aligned perturbation directions. We then propose alignment-based fusion rules on a bank of public models to improve transfer across scales. Across six held-out targets and three seeds, fusion raises the mean ASR over a single D3-9B source from 12.9\% to 27.3\% on Hateful Memes, 20.1\% to 48.7\% on FinMME, 13.6\% to 39.6\% on KIE, and 21.0\% to 52.1\% on DecisionRobust. We also evaluate the model-bank attack on two commercial APIs, including Jev. Adversarial training mitigates model-bank attacks within the training domain, whereas its effects on other domains are smaller and less consistent, underscoring the need for lineage-aware defenses for private decision models. Keywords: AI Safety, Jev, System One Models, Adversarial Attacks, Red Teaming

</details>

### [Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts](https://arxiv.org/abs/2612.17306)
*Augusto Camargo* · `cs.AI` · arXiv:2612.17306v1 · relevance 0.29

- **In one sentence**: A conceptual perspective paper that uses analogies from tobacco, urban planning, oncology and philosophy of technology to propose a "Dual Alignment Framework" pairing scrutiny of system behavior with scrutiny of who sets and can revise AI objectives and what evidence backs them.
- **In plain words**: The paper asks a basic question about AI safety: making a system do what its builders intend is not the same as deciding whose intentions count, or whether the people making those choices are accountable. The author works through seven "shifts" in thinking, borrowing lessons from how the tobacco industry, city planners and cancer researchers handled risk. The result is a proposed analytical framework, not a tested solution, that asks both how an AI system behaves and who can authorize, challenge and change its goals.
- **Why it matters**: It pushes AI safety discussion beyond technical control toward legitimacy and institutional accountability, which matters for governance debates. The text itself says the framework is an analytical tool and its analogies do not show that the proposed interventions work, so its practical value remains untested.
- **Background needed**: - AI alignment: getting an AI system to pursue the goals its designers and users actually intend.
- Normative vs. technical alignment: the first concerns which values and goals should be chosen; the second concerns how to make a system reliably follow them.
- Independent safety evaluation: assessment of a system by parties outside the company that built it.
- Tobacco precedent: a historical case where industry claimed good intentions without independent verification of safety.
- Epistemic dispossession: loss of people's ability to know or judge things for themselves, as discussed in the cited talk abstract.
- Analogies are illustrative only; the paper states they do not establish that industries are equivalent or that proposed fixes are effective. · level: intermediate
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them. This perspective examines alignment through seven representational shifts drawing on sociology, industrial history, urban planning, oncology, and philosophy of technology. The tobacco precedent distinguishes declared benevolence from independently supported assurance; urban planning separates operational safety from contested social purposes; oncology motivates differentiated risk assessment and adaptive intervention. A dialogue with Shannon Vallor's AI mirror raises questions about human agency and, drawing on her published talk abstract, epistemic dispossession. Demis Hassabis's call for research outside technology companies connects technical safeguards with independent scrutiny. Each shift makes its assumptions, questions, and limits explicit. Building on work on normative and technical alignment, the article develops a definition-matching distinction, five conceptual propositions, and a Dual Alignment Framework. The framework examines system behavior alongside institutional accountability: who can authorize, contest, and revise objectives, and what evidence supports confidence in the resulting behavior? Reliable behavior and legitimate objective-setting require distinct but interacting forms of scrutiny. The contribution is an analytical instrument for AI safety and governance, not an empirically validated solution. Its analogies establish neither equivalence between industries nor the effectiveness of proposed interventions.

</details>

## Interpretability

### [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)
*Niki van Stein* · `cs.AI` · arXiv:2612.16837v1 · relevance 0.29

- **In one sentence**: The paper applies mechanistic interpretability (reading and editing a language model's internal activations) to the LLM used as a variation operator in LLM-driven automated design of metaheuristics, probing what it encodes, what its prompt inputs it uses, and whether steering it can control exploration versus exploitation.
- **In plain words**: Researchers use AI language models to automatically write search procedures for hard optimization problems, but the model's internal workings have been a black box. This paper looks inside the model while it writes these procedures, checking whether it can tell if its code will crash and what parts of its input it pays attention to. They also nudge its internal state to make the generated procedures either more exploratory or more focused on refining what already works.
- **Why it matters**: It offers a way to understand and control the language model step in automated algorithm design, which the text describes as otherwise opaque. The findings are reported on specific benchmarks (MA-BBOB) and the text does not show how broadly they generalize beyond them.
- **Background needed**: - Metaheuristics: general-purpose search methods (like evolutionary algorithms) for hard optimization problems.
- Variation operator: the step that creates new candidate solutions from existing ones; here a language model writes new code.
- Mechanistic interpretability: studying a neural network's internal activations to find what information it represents and how it is used.
- Activation steering: adding a direction to internal activations to shift the model's behavior without changing its prompt.
- AUROC: a 0 to 1 score for how well a signal separates two classes; 0.85 means fairly good separation, 0.5 is chance.
- AOCC: area over the convergence curve, a performance score for optimizers where higher is better.
- Exploration vs. exploitation: searching widely for new options versus refining the best known ones. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design space and lowers performance on MA-BBOB (-0.19 AOCC), while exploring after an unsteered start improves it. Which steering strength and direction help depends on the problem. Steering gives us a continuous parameter to control next to the prompt and the temperature.

</details>

### [Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives](https://arxiv.org/abs/2612.16160)
*Philine L. Bommer, Marlene Kretschmer, Anna Hedstr\"om et al.* · `cs.LG` · arXiv:2612.16160v1 · relevance 0.25

- **In one sentence**: The paper applies linear probing and four mechanistic interventions (vanilla, multi-layer, and MERA steering, plus probe-initialized LoRA) to the deep learning weather model Aurora, testing them on ENSO phase steering and tropical cyclone wind-bias correction, and releases the open-source MISTIC toolkit.
- **In plain words**: Weather forecasting AI models are very accurate but work like black boxes, so it is hard to check whether they have learned real atmospheric physics. This paper borrows tools from language-model research: it looks for internal "concepts" inside the Aurora model and then nudges them directly. Nudging the El Niño/La Niña signal shifted predicted events in ways that matched known ocean-atmosphere patterns, and a targeted adjustment reduced wind-speed errors for tropical cyclones by 24% overall.
- **Why it matters**: It offers a way to test whether a weather AI has learned physical dynamics and to correct its forecasts without retraining or extra post-processing. The results are reported for specific events and basins, so how far they generalize is not established by this text alone.
- **Background needed**: - Deep learning weather prediction (DLWP): neural networks trained on past weather data to forecast it, as an alternative to physics-based numerical models.
- Aurora: the specific DLWP model studied here.
- Interpretability: methods for understanding what a model has internally learned.
- Linear probe: a simple readout that checks whether a concept (e.g., a climate phase) can be decoded from the model's internal activations.
- Steering: adding a direction to internal activations to push the model's output toward a target behavior.
- LoRA (low-rank adaptation): a lightweight way to adjust a trained model by training a small add-on, rather than the whole network.
- ENSO: El Niño–Southern Oscillation, a periodic warming (El Niño) and cooling (La Niña) of the tropical Pacific that affects weather worldwide.
- Tropical cyclone (TC) maximum sustained wind: the peak wind speed of a hurricane or typhoon, a key forecast quantity.
- Teleconnection: a link where a climate change in one region affects weather far away. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial gradients without revealing internal concepts or enabling internal model adaptation. In contrast, mechanistic interpretability research on large language models uses linear probes to read out internal concepts and mechanistic interventions to steer predictions directly. In DLWP, such methods could validate whether the model learned physical dynamics and enable targeted forecast corrections without retraining or post-processing, but their application remains largely unexplored. Here, we apply linear probing to the DLWP model Aurora, followed by four mechanistic interventions: vanilla steering, multi-layer steering, and MERA steering, alongside probe-initialized low-rank adaptation (Probe-LoRA). We study two cases: (A) assessing the dynamical response to interventions in the El~Ni\~no-Southern Oscillation (ENSO) activations, and (B) correcting forecast biases in tropical cyclone (TC) maximum sustained winds. For ENSO, vanilla additive steering both intensifies and reverses predicted El~Ni\~no and La~Ni\~na phases across all studied events, eliciting canonical teleconnection patterns that validate Aurora's learned dynamics. For TC maximum sustained winds, Probe-LoRA reduces mean wind speed error by $24\%$ pooled and up to $35\%$ in individual basins. Statistical post-processing yields lower scalar wind errors, but unlike mechanistic interventions, it does not maintain physical consistency across forecast variables. To support broader use and further research, we release all methods in the open-source Mechanistic Interpretability and Steering Toolkit for Intelligent Climate (MISTIC).

</details>

## AI for mathematics

### [LeanNTBench: A Lean 4 Benchmark of Textbook and Monograph Number Theory](https://arxiv.org/abs/2612.16713)
*Dakai Guo, Ruichen Qiu, Yunfei Li et al.* · `cs.CL` · arXiv:2612.16713v1 · relevance 0.32

- **In one sentence**: LeanNTBench is a Lean 4 benchmark of 474 number theory problems (707 public proof obligations) drawn from 12 textbooks and monographs, used to measure how four automated proof systems cover different subareas of number theory under a fixed context and a two-hour per-problem budget.
- **In plain words**: This paper introduces a test set of 474 advanced number theory problems, each taken from a published textbook and written in a formal proof language (Lean 4) that a computer can check. The authors ran four automated proof-writing systems on it and recorded which problems each system could fully complete. Simpler topics such as divisibility and congruences were solved by all four systems, while most of the problems none of them solved came from algebraic number theory and arithmetic geometry.
- **Why it matters**: A benchmark that spans many subfields within one area of mathematics makes it possible to see where automated provers are strong and where they fall short, rather than relying on a single overall score. The paper's results are specific to the evaluated systems and supplied contexts, so they describe current coverage gaps rather than general capability; the text does not say how these results will be used beyond the benchmark itself.
- **Background needed**: - Formal proof assistant (Lean 4): software that checks each step of a mathematical proof mechanically, so a proof either compiles or it does not.
- Autoformalization: translating an informal, human-written statement or proof into the formal language.
- Proof obligation: a single claim that must be proved for a problem to count as solved; a problem can contain several.
- Number theory subfields: elementary (divisibility, congruences), algebraic (number fields), elliptic curves, Iwasawa theory, and p-adic Hodge theory are progressively more advanced and abstract.
- Benchmark coverage: the share of problems a system fully completes within the time limit. · level: research-level
- Matched keywords: Lean, autoformalization, formal proof, mathematical reasoning

<details><summary>Original abstract</summary>

Evaluating mathematical reasoning within a single subject requires problems that span different mathematical objects, prerequisites, and proof methods. We introduce \bench{}, a Lean~4 benchmark of 474 source-attributed problems with 707 public proof obligations from 12 textbooks and monographs. The collection covers elementary and analytic number theory, algebraic and local number theory, elliptic curves, Iwasawa theory, and $p$-adic Hodge theory, together with supporting commutative algebra. Every problem includes paired informal and formal statements and reference proofs, supporting statement autoformalization, informal and formal proof generation, and proof autoformalization on the same mathematical content. Our experiments evaluate formal proof generation in a fixed supplied context, with reference proofs withheld and success requiring completion of every public obligation of a problem, including constructions and instances. Four proof-generating systems achieve whole-problem coverage of 54.9--92.4\% under a two-hour per-problem solving budget. All four solve all 46 divisibility, congruence, and residue problems, whereas 33 of the 36 problems left unsolved by all four belong to algebraic number theory or arithmetic geometry. The strongest system solves every problem solved by any of the other three. These results identify differences and remaining gaps in coverage within number theory under the evaluated system configurations and supplied contexts. The accompanying materials provide source attribution, formal targets, reference proofs, and problem-level solver outcomes and checkpoint evidence.

</details>

### [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067)
*Matteo Fischetti* · `cs.AI` · arXiv:2612.17067v1 · relevance 0.28

- **In one sentence**: A black-box multi-agent prompting protocol (CG-Lateral) for frontier LLMs that combines parallel solver waves, counterexample-only auditing, Lean 4 checking and stall-triggered "provocation" prompts, reported on open conjectures and in controlled open-weight ablations.
- **In plain words**: The paper describes a way of organizing several AI language models to work on hard math problems, so they are less likely to keep retreating to the same familiar approach. Each result is checked with a formal proof assistant (Lean 4) where possible, and the authors report 28 resulting preprints. On smaller open models, though, the authors found that many of the apparent gains over simpler baselines disappeared once compute was matched, and only the speed-up from running solvers in parallel held up.
- **Why it matters**: It is a careful attempt to say what actually helps when AI is used for mathematical discovery, including a negative result about the headline advantage. Its real-world weight is still unclear: the case series is curated by the authors, and the ablations use small open models rather than the frontier systems used in the main deployment.
- **Background needed**: - LLM (large language model): an AI system that generates text, here used to attempt proofs and constructions.
- Multi-agent prompting: several model instances working in parallel or passing results between each other, guided by written instructions.
- Lean 4: a programming language and proof assistant that mechanically checks whether a proof is valid.
- Conjecture: a mathematical statement believed to be true but not yet proven.
- Ablation: a controlled experiment that removes or changes one part of a system to see whether it matters.
- Matched caps: giving each compared method the same computation budget, so comparisons are fair.
- Majority voting (Maj@8): sampling eight answers and picking the most common one.
- De Bono provocation: a lateral-thinking technique of deliberately introducing an unexpected prompt to break a rut. · level: research-level
- Matched keywords: Lean, mathlib, mathematical reasoning

<details><summary>Original abstract</summary>

Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual auditing; and (ii) stall-gated de Bono Provocation Operations (PO). Deployed on publicly available frontier Google Gemini, Anthropic Claude, and OpenAI GPT models (as of Dec. 6, 2026) across instances from AlphaEvolve, FrontierMath, geometric covering catalogues, and classical conjectures, the open-research protocol yielded a curated existence case series of 28 Zenodo preprints (13 closed, 15 proved subcases; median active wall-clock 3.8 h; author-logged PO attribution on 10/28). Every archive carries a Lean 4 kernel check (27 zero-dependency Pure Lean 4.36.0; 7 pure + 1 Mathlib/native_decide full statements, 18 finite/algebraic certificate cores, 2 axiomatic interfaces with external DRAT checkers). Five end-to-end journeys trace verbatim cues, audit catches, and Lean 4 formalization alongside non-PO contrast cases. Controlled open-weight ablations (Qwen3.5-9B, Qwen3-32B-FP8; 2,560 matched-cap plus 280 nominal-budget evaluations per method) show that under matched caps accuracy differences vs. Adaptive-Consistency, Wave44-Simple, and Maj@8 are non-significant (not replicating the nominal Block 1 lead over Maj@8), static automated PO templates remain indistinguishable from zero, and 4-wide wave parallelism cuts solver latency by 1.5-2.1x vs. sequential Adaptive-Consistency (while remaining slower than Maj@8 and Wave44-Simple).

</details>

## Robotics and embodied AI

### [ContactFlow: A video action conditioning that transfers across embodiments](https://arxiv.org/abs/2607.26579)
*Sami Azirar, Enrico Pallotta, Jan Nogga et al.* · `cs.RO` · arXiv:2607.26579v2 · relevance 0.18

- **In one sentence**: ContactFlow proposes an embodiment-agnostic action representation, the 3D spatiotemporal trajectories of contact points between an actor and its environment, to condition video world models so that learned dynamics transfer across robots, humans, and simulated actors.
- **In plain words**: Robots that learn by watching often get tied to the exact body that produced the motion, so what they learn does not carry over to a different robot. This paper describes a way to describe a manipulation by tracking where contact happens in 3D and how those contact points move over time, instead of by joint angles or the actor's shape. A video model conditioned on this description, trained on human and simulated data, is reported to predict how a scene will evolve and to transfer to unseen robots better than a model trained on real-robot data using actor-specific controls.
- **Why it matters**: Being able to share one action description across different bodies could reduce the need to collect new robot data for every new machine, which matters for scaling robot learning. The text reports zero-shot and sim-to-real results, but the strength of these gains and the benchmark details are not described in the given text, so the practical impact remains to be checked.
- **Background needed**: - World model: a learned model that predicts how a scene will look in the future, often from video, given an initial view and an action.
- Conditioning: giving the model extra input (here, the action description) that steers its predictions.
- Embodiment: the physical body doing the task (a particular robot arm, a human hand, etc.).
- Kinematics and poses: descriptions of joint angles and body positions, which are specific to one body.
- Contact point: the place where the manipulating body touches an object.
- Zero-shot: working on a new setting without any additional training for it.
- Sim-to-real: transferring a model learned in simulation to the real physical world. · level: research-level

<details><summary>Original abstract</summary>

We propose ContactFlow, an embodiment-agnostic action representation for video world models that encodes manipulation through the spatiotemporal trajectories of 3D contact points between an actor and the environment. We introduce the ContactFlow-335K dataset and a cross-embodiment benchmark, where a ContactFlow-conditioned video world model outperforms published world models zero-shot. Existing approaches condition on embodiment-specific actions, poses, or kinematics, tying the learned dynamics to a particular actor or control space. ContactFlow captures where contact occurs and how it moves over time, which determines how actions affect the environment, providing a common interface across different embodiments. We condition a video world model on ContactFlow to predict future scene evolution from an initial observation. Leveraging human and simulated data alone, the model transfers to unseen robots better than actor-centric conditioning trained with real-robot data. ContactFlow can also be obtained at inference time, which we validate for sim-to-real transfer and action selection.

</details>

### [DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)
*Zirui Li, Zhiqi Mao, Dongming Wu et al.* · `cs.RO` · arXiv:2612.16385v1 · relevance 0.16

- **In one sentence**: DriveSurgeon uses an LLM agent to repair a frozen end-to-end driving policy by directly editing about 265 of its 69 million weights in closed form, guided by closed-loop CARLA and MetaDrive tests and retention checks, without backpropagation or expert actions in the failing situation.
- **In plain words**: Self-driving car software sometimes fails in a specific situation, such as a car cutting in front and needing to brake. The usual fix is retraining on expert examples, which needs correct behaviour for that exact case and can damage skills the car already had. This paper instead has an AI agent make a small number of targeted changes to the network's internal numbers, test them in simulated drives, and keep a change only if ordinary driving still works.
- **Why it matters**: The paper reports that in simulation the repaired policy handled unseen cut-in-and-brake routes much better (strict success from 25.0% to 83.3%) while ordinary routes stayed largely intact, which suggests a repair route that does not need new expert data. These results are simulator-only and from a specific set of towns and environments, so how well they transfer to real vehicles is not established by the text.
- **Background needed**: - End-to-end driving policy: a neural network that maps sensor input directly to driving actions.
- Weights: the numbers inside a network that determine its behaviour; "editing weights" means changing these numbers rather than retraining the whole model.
- Fine-tuning and backpropagation: the standard way to retrain a network from examples, which this method avoids.
- Closed-loop rollout: testing the policy by letting it drive in a simulator and reacting to what happens, rather than scoring single predictions.
- CARLA and MetaDrive: driving simulators used for testing.
- Retention check: verifying that the fix does not break behaviour that already worked.
- Weight-space programming: the general idea of writing new weight values directly, here applied to driving for the first time according to the authors. · level: research-level

<details><summary>Original abstract</summary>

A driving policy that fails in a specific situation is usually repaired by fine-tuning on demonstrations, which needs expert actions where it fails and can erode behaviour that worked before. We present DriveSurgeon, to our knowledge the first application of weight-space programming (WSP) to end-to-end autonomous driving: a large language model (LLM) agent repairs a frozen driving policy by editing a few of its weights directly. The agent reads weights and recorded features, writes new values in closed form, tests them in budgeted closed-loop rollouts, and may submit only a candidate that passes retention checks on ordinary driving; it uses no backpropagation and no expert actions in the failing situation. In CARLA, the agent edits 265 of the 69 million parameters of a TransFuser v6 policy, turning a never-active neuron into a detector of a car cutting in and wiring it to the brake. On cut-in-and-brake routes in two towns the agent never drove, strict success rises from 25.0 % to 83.3 %, and to 75.0 % in a repeat pass, with no route broken, and on 141 ordinary routes it completes 93.6 % in a single pass with no reproducible regression and unchanged route times; an agent that practised only on the failing scenario instead stalled the car on 27.7 % of them. In MetaDrive, all 18 sessions significantly improve a policy under localization drift; with retention checks, drifted success doubles from 21.0 % to 42.9 % while clean success stays at 98.8 %.

</details>

## Security and cryptography

### [Post-quantum cryptography readiness in higher education: Institutional governance, barriers and external prompts](https://arxiv.org/abs/2612.16781)
*Andrew Holmes, Hsia-Ching Chang, Brady D. Lund et al.* · `cs.CY` · arXiv:2612.16781v1 · relevance 0.17

- **In one sentence**: A qualitative interview study of 13 U.S. college and university IT and cybersecurity leaders examines how institutions govern post-quantum cryptography migration, using the technology-organization-environment framework and collective action and assemblage perspectives.
- **In plain words**: Quantum computers may one day break the encryption that protects today's data, so organizations are preparing to switch to new "post-quantum" encryption methods. This paper looks at universities, which hold sensitive student, health and research data for decades but are not directly covered by U.S. federal rules on this switch. The authors interviewed 13 campus IT and security leaders and found that many had no plans, funding and staff knowledge were the main obstacles, and progress depended on outside pushes such as federal mandates, dedicated funding, and vendors.
- **Why it matters**: Most public discussion of post-quantum migration focuses on the technology, so a study of how non-government organizations actually decide and act is useful for planners. The text reports interview findings from a small sample of 13, so the results describe these leaders' experiences rather than the whole sector.
- **Background needed**: - Public-key encryption protects most internet and stored data today; quantum computers could eventually break some of it.
- "Post-quantum cryptography" (PQC) means new encryption methods designed to resist quantum attacks.
- "Legacy systems" are older, hard-to-update computer systems; "IoT devices" are networked everyday devices such as sensors or smart equipment.
- Federal mandates are government rules requiring agencies to adopt specific security steps; universities are not named in them.
- The technology-organization-environment framework explains technology adoption through the tech itself, the organization, and outside pressures.
- Collective action and assemblage perspectives describe how many actors with shared but separate interests coordinate, or fail to, and how loosely linked parts form a working whole.
- This is a qualitative, interview-based study, not a technical test of any encryption method. · level: intermediate

<details><summary>Original abstract</summary>

Post-quantum cryptography (PQC) migration is usually framed as a technical problem, but for organizations outside direct government mandates it is largely a governance problem. Universities hold student, health and research data that stay sensitive for decades, yet U.S. federal PQC mandates do not name them. We interviewed 13 IT and cybersecurity leaders at U.S. colleges and universities in summer 2026 and analyzed the data with the technology-organization-environment framework, collective action and assemblage perspectives. Vulnerability stemmed from legacy systems, IoT devices and older encrypted records; resilience rested on general security controls. Decentralization hindered visibility. About half of participants reported no PQC plans, and only one described concrete goals. Funding, knowledge and capacity were the main barriers, and progress was tied to federal mandates, dedicated funding and vendor adoption. Where mandates do not apply directly, readiness depends as much on connection to agencies, vendors and sector bodies as on internal capacity.

</details>

### [$f$-Differential Privacy Auditing without Distributional Assumptions](https://arxiv.org/abs/2612.15603)
*Antti Koskela* · `cs.LG` · arXiv:2612.15603v1 · relevance 0.14

- **In one sentence**: The paper proposes a black-box auditing method for f-differential privacy that avoids assuming monotone likelihood ratios, smoothness, or a parametric trade-off curve, and provides high-confidence lower bounds on privacy loss.
- **In plain words**: Privacy audits test whether a training method actually protects the data it uses, by checking how well an outside observer can guess whether a given record was included. Standard audits compress the results into one score and move a cutoff up and down, but this only works under certain conditions on the score, and fitting a curve to the results can produce false privacy guarantees. The authors propose a way to estimate the full privacy trade-off without these assumptions, with statistical confidence bounds.
- **Why it matters**: Auditing is how claims of privacy in machine learning get checked in practice, so audits that are both tight and trustworthy matter. The text reports tighter high-confidence bounds than threshold-based audits on toy problems and on black-box auditing of DP-SGD, a common private training method, though the scope of these experiments is limited to what the abstract describes.
- **Background needed**: - Differential privacy: a formal guarantee that an output reveals little about any single person's data.
- f-differential privacy: describes privacy as a trade-off curve between an attacker's false positive and false negative error rates.
- Empirical auditing: estimating privacy loss by running attacks on a trained model, rather than only proving it on paper.
- Threshold sweep: choosing many cutoffs on a score to trace how well an attack separates members from non-members.
- Monotone likelihood ratio: a property of the score that makes threshold sweeps recover the full trade-off; the paper notes this depends on the chosen score, not the mechanism.
- High-confidence lower bound: a privacy-loss estimate that holds with a stated probability, so it is not just a point guess.
- DP-SGD: differentially private stochastic gradient descent, a standard way to train neural networks with privacy. · level: research-level

<details><summary>Original abstract</summary>

Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.

</details>

## Algorithms and complexity

### [Improved Approximation Algorithms for Two Spanning Tree Problems](https://arxiv.org/abs/2612.16418)
*Zhenrui Zhang, An Zhang* · `cs.DS` · arXiv:2612.16418v1 · relevance 0.22

- **In one sentence**: Deterministic approximation algorithms improving the previous 1/2-approximation for Maximum Weight Internal Spanning Tree (to 7/10) and Maximum Leaf Spanning Tree (to 2/3+ε), using fractional relaxations, rounding, and derandomization by conditional expectations.
- **In plain words**: The paper looks at two ways of picking a tree (a connected, cycle-free subset of links) inside a network so that the tree scores as high as possible. One version rewards the tree for having many non-end points, the other for having many endpoints (leaves). For each, the authors give a procedure that is guaranteed to get close to the best possible score, and they improve on the previous guarantee of half of the optimum.
- **Why it matters**: Both problems are standard benchmarks in combinatorial optimization, and better guarantees with a deterministic (repeatable, no coin-flips) method are a measured step forward rather than a dramatic change. The text does not discuss applications, so any wider connection is uncertain.
- **Background needed**: - Spanning tree: a set of edges that connects all vertices of a graph with no cycles.
- Approximation algorithm: a fast method that is guaranteed to reach at least a stated fraction of the best possible answer (e.g., 7/10 of optimum), without necessarily finding the exact best.
- Graph: vertices (points) joined by edges (links).
- Internal vertex: a tree vertex with degree at least 2 (not an endpoint); leaf: a vertex with degree 1.
- Fractional relaxation: solving a version where choices can be partial fractions, then converting ("rounding") back to whole choices.
- Derandomization: replacing random choices with deterministic ones while keeping the same guarantee, via the method of conditional expectations. · level: research-level

<details><summary>Original abstract</summary>

We present deterministic approximation algorithms for two spanning tree problems on connected undirected graphs, improving upon the previous $1/2$-approximation for both. For Maximum Weight Internal Spanning Tree with nonnegative vertex weights, we obtain a $7/10$-approximation algorithm. For Maximum Leaf Spanning Tree, we obtain a $(2/3+\epsilon)$-approximation algorithm. For the first problem, we optimize a concave function of the fractional degrees and use a maximum-entropy rounding scheme on a sparse support with the same degrees. For the second, we round a fractional cover by small rooted trees via a random ordering of the trees followed by cycle repair. To exceed the local $2/3$ bound, we compare additional trees obtained from high-degree vertices, short cycles, and a large-girth leaf bound. Both rounding schemes are derandomized by the method of conditional expectations.

</details>

### [Optimal Bounds for Differentially Private All-Pairs Shortest Paths](https://arxiv.org/abs/2612.16669)
*Anders Aamand, Rasmus Pagh, Lukas Retschmeier* · `cs.DS` · arXiv:2612.16669v1 · relevance 0.13

- **In one sentence**: The paper gives a differentially private algorithm for releasing a synthetic weighted graph whose shortest-path distances approximate the true ones with additive error O(n/ε), matching a previously known lower bound up to constant factors.
- **In plain words**: The paper is about publishing a version of a road-style network (a graph with distances on its links) that reveals useful travel times without exposing the exact length of any single link. The authors show that a simple recipe works: add random noise to each link's length, then floor each result at a minimum value. They prove that the resulting distances are off by at most a error that scales with the number of places in the network, and that this matches the best possible error from an earlier lower-bound result.
- **Why it matters**: It closes a gap between an earlier upper bound (with an extra log factor) and an earlier lower bound, so the question of the optimal error for this private-release problem is settled up to constant factors. It is mainly relevant to researchers in private data analysis and graph algorithms; the text does not discuss practical deployments.
- **Background needed**: - Differential privacy: a guarantee that the released output barely changes if any one underlying data value is changed, so no individual's data can be inferred from it.
- Epsilon (ε): the privacy parameter; smaller means stronger privacy and typically more noise.
- Graph with weights: a network of nodes joined by links, each with a non-negative length.
- Shortest path: the minimum total length of links needed to travel between two nodes.
- Additive error: how far a computed distance may sit from the true one, as a fixed amount added to it.
- Laplace noise: random noise drawn from a distribution with a sharp peak at zero, commonly used to add privacy.
- Big-O notation: describes how the error grows with graph size n, up to constant factors.
- Lower bound: a proof that no algorithm can do better than a given error. · level: research-level

<details><summary>Original abstract</summary>

For an $n$-vertex graph $G=(V,E,w)$, we consider the problem of privately releasing a synthetic graph $\tilde G=(V,E,\tilde w)$ under the $\ell_1$ neighboring relationship on the vector $w$ of non-negative weights, such that the shortest paths in $\tilde G$ are approximate shortest paths in $G$ within some additive error. This problem was introduced by Sealfon [PODS 2016] who showed that there exists an $\varepsilon$-differentially private algorithm for the problem with error $O(n\log(n)/\varepsilon)$ and provided a worst-case lower bound which, after a simple rescaling, implies $\Omega(n/\varepsilon)$ expected maximum error for any $\varepsilon$-differentially private algorithm. We show that the private algorithm which draws independent $Z_e\sim \operatorname{Lap}(1/\varepsilon)$ for each $e\in E$ and defines \[\tilde w(e)=\max(1/\varepsilon,w(e)+Z_e),\] yields a synthetic graph that, with probability $1-\exp(-\Omega(n))$, has maximum error $O(n/\varepsilon)$, thus matching Sealfon's lower bound within constant factors.

</details>

## Programming languages and formal methods

### [How AI Agents Refactor, and How We Perceive It](https://arxiv.org/abs/2612.17282)
*Eman Abdullah AlOmar, Vaansh Virral Sanghrajka, Xing Qian et al.* · `cs.SE` · arXiv:2612.17282v1 · relevance 0.12

- **In one sentence**: An empirical study of refactoring-related pull requests from human developers and five AI coding agents (drawn from the AIDev dataset, 11,345 PRs), examining what is documented, why changes are made, which refactoring operations are used, and how much review effort they require.
- **In plain words**: Software teams increasingly ask AI coding agents to tidy up code, which programmers call refactoring: restructuring code so it works the same but is cleaner. This paper looks at how people ask for these changes in GitHub pull requests (proposed code edits sent for review) and how AI agents respond, compared with human-written ones. The authors mined 11,345 such requests from the AIDev dataset, covering five AI tools such as OpenAI Codex, Devin, GitHub Copilot, Cursor and Claude Code.
- **Why it matters**: AI agents are being used for more routine maintenance work, so it matters whether their refactorings are understandable and easy to review. The text does not report the study's findings, so its conclusions cannot be assessed from this summary alone.
- **Background needed**: - Refactoring: changing the internal structure of code without changing what it does, such as renaming or splitting a function.
- Pull request (PR): a proposed set of code changes submitted on GitHub for others to review before merging.
- AI coding agent: a tool that writes and submits code changes with little step-by-step human direction.
- AIDev dataset: a collection of GitHub pull requests made by humans and AI agents, used here as the source data.
- Text mining: automatically searching written content (here, PR descriptions and changes) for patterns.
- Review effort: how much time and attention human reviewers must spend checking a change. · level: intermediate

<details><summary>Original abstract</summary>

Artificial intelligence (AI) coding agents are rapidly gaining traction and are increasingly employed across a wide range of software engineering tasks. As AI-assisted refactoring tools become more integrated into development workflows, there remains a limited understanding of how devel- opers articulate their refactoring needs when interacting with these agents in GitHub pull requests (PRs), as well as how AI agents process and respond to such refactoring-related PRs. Aims. To address this gap, our objective is to understand the practice of refactoring in human and AI agent PRs, from what (documentation), why (intent), how (refactoring operation), and finally impact (review effort). Method. This paper investigates PRs created by human developers and five widely-used AI agents, includ- ing OpenAI Codex, Devin, GitHub Copilot, Cursor, and Claude Code, analyzing 11,345 refactoring-related PRs derived from the AIDev dataset. Our method involves text mining GitHub PRs for refactoring-related changes and examining developers' and agents' refactoring practices.

</details>

### [Does One Question Suffice? Single-Turn Clarification for Underspecified Code Generation](https://arxiv.org/abs/2612.17115)
*Md Zahidul Haque, Saima Afrin, Antonio Mastropaolo* · `cs.SE` · arXiv:2612.17115v1 · relevance 0.08

- **In one sentence**: A study of single-question clarification for code generation, comparing an initial question-asking system (InfoGain) with a later "read-back" variant that describes the draft program's behavior and invites correction, evaluated on HumanEval-style tasks with a turn-discounted success metric.
- **In plain words**: When a request to write a program is vague, a coding AI may need to ask the user one question before writing code. This paper asks what that single question should be, and reports that the authors' first approach sometimes left a wrong assumption in the code. Their revised approach has the AI describe what its draft does and invite the user to correct it, which scored better in their tests on a small set of programming tasks.
- **Why it matters**: It addresses a practical question about how AI coding assistants handle ambiguous instructions, with results from a shared competition. The text reports ranking and scores only on one benchmark with one model, so how well these gains carry over to other settings is unclear.
- **Background needed**: - Code generation: an AI model writes a program from a natural-language description.
- Underspecified prompt: the description leaves some behavior open to interpretation.
- HumanEval: a common benchmark of small programming problems with automated tests.
- Turn-discounted success (TDS): a score that rewards passing code but reduces credit for each question asked.
- Function signature: the function's name and parameter list, given in the prompt.
- Clarification Challenge: a shared competition at ICSE 2027 where teams submitted clarification systems; the paper reports a sixth-place ranking among 17 entries on a hidden test. · level: research-level

<details><summary>Original abstract</summary>

A natural-language prompt can leave the behavior of a program open to interpretation. If a code model can ask the user one question to clarify that behavior, what should it ask? In the Clarification Challenge at the 2027 International Conference on Software Engineering (ICSE), our initial system, InfoGain, asked a simulated user to choose between plausible behaviors. Failed tests and clarification exchanges showed that answering the question could leave a mistaken assumption in the code. Drawing on two other entries, we tried read-back, describing the draft's behavior and inviting a correction. On HumanEval-style validation tasks, one version combined revised coding instructions with read-back when the prompt supplied a function signature (name and parameters). In two paired comparisons with GPT-4.1-mini, it outscored the initial system by 11.25 and 8.51 points in turn-discounted success (TDS), which discounts passing solutions for each question asked. The final system also used read-back without signatures and adapted calls to generated functions. It scored 78.07% TDS on validation and 75.43% on the organizers' hidden test, sixth among 17 ranked entries. It solved 44 of 121 validation tasks whose prompts omitted at least three requirements.

</details>

## Systems and networking

### [Beyond the Homogeneity Wall: A System-Level Perspective on Emerging Accelerators for Heterogeneous Agent Serving Clusters](https://arxiv.org/abs/2612.15798)
*Haoran Wu, Can Xiao, Hanzhang Shen et al.* · `cs.DC` · arXiv:2612.15798v1 · relevance 0.10

- **In one sentence**: The paper introduces QuettaSim, a simulator that extrapolates from kernel-level measurements to predict end-to-end latency, throughput, power, and cost for cluster-scale LLM serving across many existing and emerging AI accelerators, and argues that single-hardware-type clusters hit a "homogeneity wall" that heterogeneous deployments can exceed.
- **In plain words**: AI models that answer questions or generate text, images, video, and speech run on large clusters of specialized chips, and the many new chip designs are rarely tested at the scale of a whole serving system. This paper presents a simulation tool, QuettaSim, that predicts how such chips would perform in a full cluster for realistic multi-turn, human-agent workloads. Based on its simulations, the authors report that clusters using only one hardware type hit a performance limit, which they call the homogeneity wall, and that mixing different devices, each assigned to the task stage it handles best, can get past it.
- **Why it matters**: As hundreds of AI accelerators are announced, a way to judge them at cluster level rather than chip level could inform hardware and data-center decisions. Whether the simulator's predictions hold beyond the validated setups is not something the text settles, so the findings should be read as model-based estimates.
- **Background needed**: - An accelerator is a specialized chip (such as a GPU) built to run AI workloads quickly.
- LLM serving means running a large language model to respond to user requests, at scale across many chips.
- Kernel-level measurement: timing a small, low-level computation on a single device.
- KV cache: stored intermediate results from earlier parts of a conversation, reused to avoid recomputation.
- Prefill/decode (PD) and related disaggregation: splitting the work of answering a prompt (processing input versus generating output tokens) across different machines.
- Speculative decoding: a technique where a fast draft produces candidate tokens that a larger model checks in batches.
- Simulation: predicting system behavior with a model rather than running every configuration on real hardware.
- Heterogeneous cluster: a cluster mixing different types of hardware. · level: research-level

<details><summary>Original abstract</summary>

Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators. Few studies, however, examine how these accelerators perform in large, interconnected serving systems. We present QuettaSim, a composable framework for cluster-scale LLM serving simulation that enables system-level evaluation of existing and emerging accelerators. QuettaSim extrapolates from a small set of kernel-level measurements to predict end-to-end latency, throughput, power, and cost for realistic multi-turn workloads. It explores parallelization strategies, hierarchical KV caching, PD/AF/PDAF disaggregation, and speculative decoding. We validate QuettaSim using more than 10,000 profiling runs covering 16 device types from five vendors, measurements from a production-scale 96-GPU cluster, and real human-agent traces spanning six task types and multiple modalities, including language, image, video, and speech generation. We then use published specifications to simulate more than 100 types of commercially available and emerging accelerators. Our simulations identify a performance limit for clusters built from a single hardware type today, which we call the homogeneity wall. Heterogeneous deployments can surpass this limit by assigning different devices to the serving stages they execute most efficiently.

</details>

### [HELIOS: An HBM-Based Architecture for End-to-End Hyperdimensional Computing](https://arxiv.org/abs/2612.15743)
*Ahmed Mamdouh, Sabrina Hassan Moon, John Taylor Maurer et al.* · `cs.AR` · arXiv:2612.15743v1 · relevance 0.09

- **In one sentence**: HELIOS is a processing-in-memory system built on High-Bandwidth Memory (HBM) that runs hyperdimensional computing encoding, training, and inference inside the memory stacks to cut data movement for classification tasks.
- **In plain words**: Computers often spend more time and energy moving data between the processor and memory than doing the actual calculation. This paper proposes HELIOS, a memory design that does a particular style of machine learning, hyperdimensional computing, directly inside the memory chips so less data has to travel. The authors report speedups over a CPU and a GPU on four classification datasets (MNIST, ISOLET, UCIHAR, LANG), with energy reductions they describe as over three orders of magnitude.
- **Why it matters**: It suggests a way to make a lightweight learning method faster and more energy-efficient by moving computation to where the data sits, which matters for memory-limited hardware. The reported gains come from the authors' own comparisons, so their size and how they transfer to real workloads are not established by this text alone.
- **Background needed**: - Hyperdimensional computing (HDC): represents information as very long vectors (thousands of numbers) and classifies by combining and comparing them; it is compact and tolerant of errors.
- Data movement bottleneck: moving data between processor and memory often costs more time and energy than computing on it.
- Processing-in-memory (PIM): adding simple computing logic inside or next to memory so data need not travel far.
- High-Bandwidth Memory (HBM): a stack of DRAM chips layered vertically, offering high internal bandwidth and many parallel banks.
- Speedup and energy figures here are the authors' reported results versus a CPU and GPU baseline; the abstract gives no hardware details or cost analysis. · level: research-level

<details><summary>Original abstract</summary>

Hyperdimensional computing (HDC) represents information in a high-dimensional space, offering advantages over deep neural networks (DNNs) such as compact models, robustness to soft errors, and the ability to perform one/few-shot learning without significant accuracy loss. Despite its potential, encoding data into hyperdimensional representations is bottlenecked by data movement between processors and memory in conventional systems. Processing-in-memory (PIM) mitigates this by embedding computation near or within memory, reducing latency and energy consumption. High-Bandwidth Memory (HBM) is a 3D-stacked DRAM technology that provides high internal bandwidth and bank-level parallelism, making it well suited for data-intensive workloads. In this work, we present HELIOS, the first hyperdimensional in-HBM system for fast and energy-efficient classification. By performing encoding, training, and inference near memory, HELIOS eliminates off-chip data movement and fully exploits bank-level parallelism, achieving up to 39.5x training speedup over a CPU and up to 3.2x over a GPU. For inference, near-memory parallelism delivers even larger gains, reaching up to 1247.6x over the CPU and up to 100.0x over the GPU. These performance improvements come with energy reductions of over three orders of magnitude, while maintaining minimal impact on memory capacity, demonstrating HELIOS's hardware and energy-efficient performance on datasets such as MNIST, ISOLET, UCIHAR, and LANG.

</details>

## Human-computer interaction

### [Heads-Up Agentic Interactions: Opportunities and Challenges](https://arxiv.org/abs/2612.16150)
*Shengdong Zhao, Hai-Ning Liang, Haiming Liu et al.* · `cs.HC` · arXiv:2612.16150v1 · relevance 0.10

- **In one sentence**: A position paper proposing a Specify-Monitor-Evaluate cycle for delegating work to AI agents and arguing that optical see-through smart glasses could support it, while listing three open research challenges.
- **In plain words**: As AI systems move from answering questions to carrying out multi-step tasks on their own, people need to tell them what to do, check on them, and judge the results. This paper describes those three human steps as a repeating cycle and suggests smart glasses, which show information over the real world, as a way to do this without pulling people away from what they are physically doing. The text is a set of arguments and research questions rather than a report of experiments or measured results.
- **Why it matters**: Many people will soon run several AI agents at once while doing other things, so how they stay in the loop matters for usability and safety. The idea of pairing agent oversight with heads-up displays is a plausible direction, but the paper offers no tests showing it works.
- **Background needed**: - AI "agents": language-model systems that plan steps, use tools, and work over long periods without constant input.
- Human-AI collaboration: the framing here splits it into specification (saying what is wanted), process (how work is done), and evaluation (judging the output).
- Optical see-through smart glasses: wearable glasses where digital content is overlaid on a clear view of the real world.
- Glanceable display: information designed to be taken in within a quick look.
- Position paper: an argument about a research direction, not an empirical study. · level: intermediate

<details><summary>Original abstract</summary>

Large language models are moving from question-answering systems toward agents that plan, call tools, and execute tasks over extended periods. Building on recent work that decomposes human-AI collaboration into specification, process, and evaluation alignment, we describe three recurring human actions in delegated work: specifying a goal, monitoring progress, and evaluating output. We refer to this pattern as the Specify-Monitor-Evaluate (S-M-E) cycle. When users coordinate multiple concurrent agents, the cycle creates an intermittent rhythm of attention, with high involvement at the beginning and end of a task and lighter monitoring during autonomous execution. The interaction problem is therefore not only how to control an agent, but how to support repeated specification, monitoring, and evaluation without drawing users away from ongoing physical activity. We argue that optical see-through smart glasses are a promising platform for this problem because they combine persistent availability with situated presentation in the physical world. We identify three research challenges for heads-up agentic interaction: low-friction specification, glanceable but information-rich monitoring, and precise correction.

</details>

### [Is it Explanation or Control? An Experimental Study of Counterfactual Explanations and User Control in News Recommender Systems](https://arxiv.org/abs/2612.17106)
*Fehmican Aydemir, Jasmin Kareem, Martijn C. Willemsen* · `cs.HC` · arXiv:2612.17106v1 · relevance 0.08

- **In one sentence**: A 2x2 between-subjects study (pilot N=70, main N=258 on Prolific) of a custom news recommender that varies counterfactual explanations and reading-history control, modeling how agency, transparency, trust and satisfaction relate.
- **In plain words**: Personalized news feeds pick stories using rules people often cannot see or change. The authors built a test news app, NewsFlow, that could show "what would change this recommendation" explanations and let users edit their reading history, then compared how people responded across four versions of the app. They report that explanations made people feel more in control, which in turn made the system seem more transparent and boosted trust and satisfaction, while giving control alone seemed to reduce transparency.
- **Why it matters**: It addresses a practical question for news platforms: whether showing explanations or giving users control better supports trust, and it suggests explanations may be the better priority. The text does not show how well these findings generalize beyond the studied interface and sample, and the authors note that recommendation quality and longer-term behavior were not settled.
- **Background needed**: - Recommender system: software that ranks items (here, news articles) for each user based on past behavior.
- Counterfactual explanation: an explanation of the form "if you had done X differently, the recommendation would have changed to Y."
- Transparency and agency: how well users understand why they see what they see, and how much they feel able to affect it.
- Between-subjects design: each participant sees only one version of the system, so versions are compared across different people.
- 2x2 design: two factors (explanation on/off, control on/off), giving four combinations.
- Pilot study: a small preliminary test used to refine the design before the larger main study.
- Prolific: an online platform where researchers recruit paid participants. · level: intermediate

<details><summary>Original abstract</summary>

Personalized news recommender systems shape what information users encounter online, yet they often operate according to criteria that users cannot easily understand or control. Prior work has studied transparency and control mechanisms in recommender systems, but it remains unclear which of the two drives better user outcomes, and whether counterfactual explanations in particular support user agency. We investigate this through NewsFlow, a custom news recommender interface supporting counterfactual explanations and reading-history control. In a $2 \times 2$ between-subjects design, we vary explanation and control features to evaluate their individual and joint effects on user satisfaction and engagement. We report a pilot study (N=70) that informed our design, followed by a main study (N=258) on Prolific. Combining self-report measures with behavioral interaction data, we model the relationships between perceived transparency, agency, personalization, trust, and satisfaction. Across both studies, we find converging evidence for the role of counterfactual explanations and control in shaping trust and transparency. Explanations increased users' sense of agency, which in turn drove perceived transparency, and transparency positively predicted both trust and satisfaction. Control showed the opposite pattern, reducing rather than enhancing transparency. Combining explanations with control further reduced satisfaction in the main study, but not in the pilot, possibly due to recommendation quality. These results suggest that explanations, more than control, should be prioritized to build trust in news recommender systems, and motivate future work on the role of recommendation quality and longer-term user behavior in explanation and control mechanisms.

</details>

## Information theory

### [Connections between Information Theory and Estimation Theory in Noisy Coded Networks: Precoding on Network Level](https://arxiv.org/abs/2612.15913)
*Samah A. M. Ghanem, Muriel Medard* · `cs.IT` · arXiv:2612.15913v1 · relevance 0.20

- **In one sentence**: The paper proposes a precoding scheme for noisy linear network-coded flows, piggy-backing strong source inputs on weaker ones, which the authors say is necessary and sufficient to reach the cut-set upper bound in high and high/low mixed SNR regimes, with the estimation order at sink nodes guiding which input carries which.
- **In plain words**: This paper looks at how to send several data streams through a network of relay nodes where the signals get corrupted by noise, and how to pre-encode them so the receivers can recover them as efficiently as possible. It builds on recent results linking how much information can be sent reliably with how well the receivers can estimate the sent signals. The authors describe a design where a stronger stream is combined with ("piggy-backed" onto) a weaker one, and they state that the order in which the receivers estimate the signals determines which stream should carry which.
- **Why it matters**: The work sits where communication theory and statistical estimation meet, a link that could matter for designing noisy networks. The text gives only the abstract, so the strength of the results and their practical reach are not clear from it.
- **Background needed**: - Network coding: relay nodes combine incoming data packets rather than only forwarding them.
- Precoding: encoding signals before transmission so the receiver can decode them more easily.
- SNR (signal-to-noise ratio): how strong the desired signal is compared with background noise; "high" and "low" SNR regimes are limiting cases.
- Cut-set upper bound: a theoretical ceiling on the data rate a network can achieve, set by its bottleneck cuts.
- Estimation theory: methods for inferring an unknown signal from noisy observations, such as minimum mean-square error estimation.
- Mutual information: a measure of how much knowing one signal reduces uncertainty about another. · level: research-level

<details><summary>Original abstract</summary>

In this paper, a new class of problems are high- lighted capitalizing on recent proofs of fundamental relations between information theory and estimation theory in noisy linear network-coded flows. Capitalizing on such relations, we provide precoding designs that are adapted to the equivalent network level. In particular, the scheme proposes piggy-backing strong source inputs the weaker ones, a precoding scheme necessary and sufficient to achieve the cut-set upper bound at the high- and high/low mixed-snr regimes. We show that the order of estimation at the sink nodes is fundamental to the selection of which input to piggyback the other.

</details>

### [Quantum Channel Simulation With Unreliable Resources](https://arxiv.org/abs/2612.15748)
*Husein Natur, Uzi Pereg* · `quant-ph` · arXiv:2612.15748v1 · relevance 0.14

- **In one sentence**: The paper extends quantum reverse Shannon channel simulation to the case where the shared entanglement and quantum communication may be unavailable, with the transmitter unaware of availability and the receiver aware, and gives one-shot achievability bounds plus regularized inner and outer bounds on the asymptotic rate region using sequential decoding built from blind source compression and quantum state redistribution.
- **In plain words**: Quantum communication often assumes two parties share fragile entanglement and a reliable quantum channel. This paper asks how to simulate a target quantum channel when those resources may or may not be present, while the sender does not know which case holds and the receiver does. The authors give a single encoding scheme that works in both cases, with a receiver that decodes in two stages.
- **Why it matters**: Entanglement generation is often probabilistic and heralded, so a scheme that does not depend on whether it succeeded is practically motivated for quantum networks. The text does not report experiments or numerical comparisons, so its practical impact is unclear; it also contributes a side result on the optimal rate for universal transfer of a quantum system to a receiver with side information.
- **Background needed**: - Quantum channel: a way of sending quantum states, which can be simulated by using communication and shared entanglement.
- Entanglement: a correlation between quantum systems shared by two parties, used as a resource.
- Quantum reverse Shannon theorem: the known result that quantum channels can be simulated at a rate set by quantum communication and entanglement.
- Achievability/converse bounds: limits showing what rates can be reached (achievability) and what cannot be exceeded (outer bounds).
- One-shot versus asymptotic: single use of a resource versus many uses in the limit of large blocks.
- Quantum state redistribution and source compression: protocols for moving and compressing quantum information using side information.
- Sequential decoding: the receiver recovers information in stages, using earlier results to decode later ones. · level: research-level

<details><summary>Original abstract</summary>

We study the quantum reverse Shannon problem with unreliable resources. In the conventional setting, quantum channel simulation relies on noiseless quantum communication and pre-shared entanglement. However, these resources may not always be available, particularly since entanglement is fragile and difficult to generate and maintain. We consider a model in which the transmitter does not know whether the unreliable resources are available, whereas the receiver knows their status. This asymmetry is motivated by heralded entanglement generation. When the unreliable resources are unavailable, the receiver is required to reconstruct a guaranteed output of the target channel. When the resources are available, the receiver reconstructs an extended output. The challenge is to satisfy both reconstruction requirements using a common encoding scheme that is independent of resource availability. We derive one-shot achievability bounds for a fixed input state and establish regularized inner and outer bounds on the asymptotic quantum communication rate region. Our coding scheme employs sequential decoding. In the first stage, blind quantum source compression enables the receiver to reconstruct the guaranteed output along with auxiliary quantum information. In the second stage, quantum state redistribution enables the reconstruction of the extended output when the unreliable resources are available, using the systems reconstructed in the first stage and the receiver's share of the entanglement resource as side information. As a tool of independent interest, we determine the optimal rate for the universal transfer of a quantum system to a receiver whose quantum side information is generated from the input by a given isometry.

</details>

## High-energy theory and gravity

### [2D Yang-Mills, topological string theory and the AdS/CFT correspondence](https://arxiv.org/abs/2612.15662)
*Matthias R. Gaberdiel, Bob Knighton, Kiarash Naderi* · `hep-th` · arXiv:2612.15662v1 · relevance 0.25

- **In one sentence**: The paper builds a topological string theory whose genus expansion reproduces the 1/N expansion of free chiral 2D Yang-Mills theory via a deformed symmetric product orbifold, and interprets it as a zero-tension sigma model on AdS3.
- **In plain words**: The paper studies a simplified version of gauge theory (the kind of mathematics behind the Standard Model's forces) living in two dimensions, and asks how it connects to string theory. The authors build a version of string theory whose calculations match the expansion of this simpler theory in powers of 1/N, where N is the size of the symmetry group. They then describe this string theory as a model living on a curved space called AdS3, which is the setting used in holographic duality.
- **Why it matters**: It offers a concrete, checkable link between a solvable gauge theory and string theory on AdS3, which is one of the test cases for the AdS/CFT correspondence. The text does not say how far this extends beyond the free chiral case it treats, so the broader significance is uncertain.
- **Background needed**: - Gauge theory: a physics framework describing forces through symmetry groups such as SU(N).
- Large-N expansion: an approximation method that organises calculations in powers of 1/N, where N is the group size.
- Two-dimensional Yang-Mills theory: a simplified gauge theory on a surface, solvable enough to test ideas.
- Branched covering maps: ways of wrapping one surface over another with branch points; these count the terms in the expansion.
- Topological string theory: a simplified string theory whose quantities depend only on the global shape of the worldsheet, organised by genus (number of holes).
- Symmetric product orbifold: a construction built from copies of a space, quotiented by permutations of the copies.
- AdS/CFT correspondence: a duality equating a gravity theory on a curved space (AdS) with a quantum field theory on its boundary.
- Worldsheet sigma model: a description of a string as a surface moving through a target space; string tension controls how stringy it is. · level: research-level

<details><summary>Original abstract</summary>

The large-$N$ limit of two-dimensional Yang-Mills (YM) theory with gauge group $\text{SU}(N)$ has long been known to be closely related to perturbative string theory. 2D YM theory admits a $1/N$ expansion whose coefficients can be organised into topological data of branched covering maps. We construct a topological string theory whose genus expansion recovers the $1/N$ expansion of free chiral 2D YM theory by relating the latter to a deformation of a symmetric product orbifold. We further show how this topological string theory can be understood in terms of a worldsheet sigma model on $\text{AdS}_3$ in the limit of zero string tension, providing a holographic realisation of the worldsheet dual of 2D YM theory.

</details>

### [Instantons in Two-dimensional Yang-Mills from D1-Branes in Dual String Theory](https://arxiv.org/abs/2612.17330)
*Pronobesh Maity* · `hep-th` · arXiv:2612.17330v1 · relevance 0.22

- **In one sentence**: The paper proposes that Euclidean D1-branes wrapping the target torus in a dual bosonic string theory (for chiral 2D Yang-Mills at large N_c) describe Yang-Mills instanton sectors, and reports disc partition and one-point function checks after target space regularization.
- **In plain words**: The paper studies a simplified toy version of gauge theory, two-dimensional Yang-Mills, which is a model of the forces that hold particles together. The authors propose that certain objects in a related string theory, called D1-branes, correspond to "instantons," which are special configurations that matter in the non-perturbative (beyond simple approximation) behavior of the theory. They report that calculations using these objects match an expected quadratic dependence on flux, with no extra correction, and show the expected holonomy phase.
- **Why it matters**: The work offers evidence for extending a proposed duality between a gauge theory and a string theory beyond the simple, approximate regime into the non-perturbative one. Its significance depends on how far the matching holds, which the summary alone cannot settle.
- **Background needed**: - Gauge theory: the mathematical framework behind the strong and electromagnetic forces; Yang-Mills is its basic form.
- Two-dimensional Yang-Mills: a simplified version living in one space and one time dimension, used as a testing ground.
- 't Hooft coupling and large N_c: a limit in which the theory's calculations simplify, with N_c the number of colors.
- Gauge/string duality: the proposed equivalence between a gauge theory and a string theory.
- Instanton: a non-perturbative configuration (a tunneling-like event in the Euclidean, imaginary-time version of the theory) that simple expansions miss.
- D-branes: extended objects in string theory on which open strings end; wrapping means they are curled around a compact dimension (here a torus).
- Disc partition function and one-point function: string-theory quantities computed on a disc-shaped worldsheet, related to the action and to observables.
- Holonomy: a phase acquired by going around a loop in the gauge field.
- Born-Infeld correction: a nonlinear correction to the action of branes, here found to be absent. · level: research-level

<details><summary>Original abstract</summary>

Recently, a bosonic string dual to chiral two-dimensional Yang-Mills at large $N_c$ and finite 't Hooft coupling has been put forward as a non-critical generalization of non-relativistic string theory. We propose that the flux-carrying Euclidean D1-branes that wrap the target torus in this string theory describe the instanton sectors of two-dimensional Yang-Mills. Using a target space regularization, the renormalized disc partition function reproduces the quadratic flux dependence of the instanton action with no Born-Infeld correction, while the disc one-point function exhibits the expected holonomy phase. These results provide evidence for a non-perturbative extension of the duality.

</details>

## Statistical physics

### [Diffusion in systems with quenched random rates: exponential-like tails and log-normal fluctuations](https://arxiv.org/abs/2612.16730)
*Lucianno Defaveri, Eli Barkai* · `cond-mat.stat-mech` · arXiv:2612.16730v1 · relevance 0.13

- **In one sentence**: Theoretical study of diffusion with quenched random hopping rates in thermal and athermal trap models, showing that the disorder-averaged propagator has universal large-distance tails and that sample-to-sample fluctuations are log-normal.
- **In plain words**: The paper asks why particles spreading through messy, disordered materials often follow a bell-like "exponential" pattern in their spread. The authors study simple random-walk models where each site has a fixed but random hopping rate, and they analyze both the average spreading and how much it varies between different samples. They report that the average shape has universal tails set by the hopping rates, while the sample-to-sample variation follows a log-normal pattern.
- **Why it matters**: Exponential-looking spreading shows up in many experiments and simulations of disordered systems, so a microscopic explanation could be useful. The text links the spreading statistics to properties of the random landscape, but its broader connections to real experiments are not assessed here.
- **Background needed**: - Propagator: the probability distribution of where a particle is after time t.
- Quenched disorder: random features (such as hopping rates or energies) that are fixed in each sample and do not change over time.
- Trap models: random-walk models in which a walker waits at sites for random times, with waiting governed by the local rates.
- Thermal vs athermal rates: thermal rates come from energy barriers and temperature; athermal rates are set directly without an energy picture.
- Log-normal distribution: a distribution whose logarithm is normally distributed, so fluctuations are multiplicative.
- Laplace's first law of errors: the early 19th-century idea that errors follow an exponential (double-exponential) distribution.
- Anomalous diffusion: spreading that grows at a rate different from the ordinary square-root-of-time law. · level: research-level

<details><summary>Original abstract</summary>

Across experiments and simulations, particle spreading in a wide range of disordered systems often exhibits exponential statistics reminiscent of Laplace's first law of errors. We investigate the microscopic origin of this behavior for diffusion in systems with quenched random rates, using thermal and athermal trap models, and uncover two distinct forms of universality. The disorder-averaged propagator exhibits universal large-distance statistics governed by the hopping rates and their moments. At the same time, the sample-to-sample fluctuations become log-normal. For thermal models we find a direct relation between fluctuations of $\ln P(x,t)$ and those of the underlying energy landscape, linking fluctuations of the spreading packet to fluctuations of the disordered medium. Athermal models have no energies, and the logarithm of the rates plays the role of the energy. A path expansion further reveals that backtracking trajectories generate correlations between the spreading dynamics and the quenched environment, producing slowly decaying corrections that remain significant over broad spatial ranges. Together, these results connect the mean and fluctuations of the propagator to distinct statistical properties of the disordered landscape and show why Laplace-like statistics arise broadly, irrespective of whether the long-time dynamics is normal or anomalous and of whether the rates are of thermal origin.

</details>

### [Ising theory of topological transitions in planar dimer-loop models](https://arxiv.org/abs/2612.16539)
*Jay Pandey, Kedar Damle* · `cond-mat.stat-mech` · arXiv:2612.16539v1 · relevance 0.12

- **In one sentence**: An effective field theory built on local and dual Ising variables describes the Ising-type transitions between two topologically distinct liquid phases in S=1 frustrated magnets, which map to fully-packed dimer-loop models on planar lattices.
- **In plain words**: This paper studies a special kind of phase change in a two-dimensional magnetic material, where a material moves between two liquid-like states that differ in a topological way. The authors build a theory around simple on/off style variables (Ising variables) that can be defined directly from a covering of the lattice by dimers and loops. They report that in one case the magnetization-like quantity behaves like the familiar ferromagnetic Ising transition, and in the other case the correlations have an additional oscillating part that they link to a known height-field description.
- **Why it matters**: The work offers a unified, quantitative account of several observed critical properties of these transitions, which is useful for understanding topological phase changes in frustrated magnets. Its broader reach beyond this model class is not addressed in the text, so the wider significance should be treated as unclear.
- **Background needed**: - Ising model: a simple model of spins that point up or down, with a well-known critical point in two dimensions where order appears or disappears.
- Critical behavior: how correlations and quantities scale near a phase transition.
- Frustrated magnet: a magnet whose interactions cannot all be satisfied at once, which can lead to unusual liquid-like phases.
- Dimer covering: a way of pairing neighboring lattice sites; "fully-packed" loops means the loops cover the lattice completely.
- Bipartite vs nonbipartite lattice: whether the lattice can be split into two sublattices such that every bond joins them; this changes the oscillating correlations.
- Height field: a coarse-grained surface description of the configurations, used to describe large-scale behavior. · level: research-level

<details><summary>Original abstract</summary>

We develop an effective theory for the Ising character of recently identified phase transitions between two topologically-distinct liquid phases in a class of two-dimensional frustrated spin $S=1$ magnets with competing anisotropies, whose low-temperature physics admits a description in terms of fully-packed dimer-loop models on planar lattices. The key ingredient of this theory is our identification of local Ising variables $\zeta$ and the corresponding dual Ising variables $\tau$, both of which admit a precise operational definition in terms of the original dimer-loop model and its observables. In nonbipartite dimer-loop models, we demonstrate that $\sigma(\vec{r})$, the local uniform magnetization density of $\zeta$, has critical behavior characteristic of the ferromagnetic Ising transition in two dimensions, while the test defect correlators of the dimer-loop model are correctly described by correlators of the dual Ising spin $\tau$. In the bipartite case, we argue that long-distance correlations of the Ising variables $\zeta$ have two components. One of these is controlled by the correlations of $\sigma(\vec{r})$, while the other is an oscillatory component with interesting critical behavior. We parametrize the strength of the corresponding oscillatory part of $\zeta$ by a coarse-grained field $\psi_{I}(\vec{r})$, and relate $\psi_{I}(\vec{r})$ to the height field $h(\vec{r})$ of the usual coarse-grained height theory for such fully-packed models. This provides a complete description of all observed critical properties, as well as properties of the two phases.

</details>

## Condensed matter

### [Quantum metrology with time-reversed interactions in Rydberg atom arrays](https://arxiv.org/abs/2612.16934)
*Qian Liang, Chenxi Huang, Mingsheng Tian et al.* · `cond-mat.quant-gas` · arXiv:2612.16934v1 · relevance 0.20

- **In one sentence**: Experimental demonstration of time-reversing many-body spin dynamics in dipolar-interacting Rydberg atom arrays by switching between two spin encodings with opposite exchange interactions, applied to quantum metrology.
- **In plain words**: The paper is about running the interactions between many tiny quantum particles (here, neutral atoms held in a grid of laser traps) backwards in time. The researchers do this by switching each atom between two internal encodings whose interactions have opposite signs. They use this reversal before taking a measurement, which lets them pick up extra information stored in the links between atoms and make a more sensitive measurement that is less affected by experimental flaws.
- **Why it matters**: Using entangled correlations to measure small signals is a central goal of quantum sensing, so a way to recover hidden information from complex many-body dynamics is of interest. The text reports enhanced sensitivity and reduced sensitivity to imperfections, but the size of these gains and their comparison with other methods are not given in the abstract, so the practical significance is still open.
- **Background needed**: - Entanglement: a quantum link between particles so that their measurements are correlated beyond what classical physics allows.
- Many-body dynamics: how a large group of interacting particles evolves over time; it can scramble information so it is hard to read out.
- Spin: a quantum property of particles (like a tiny magnet) that can point in different directions; used here as the qubit encoding.
- Rydberg atoms: atoms excited to very high energy levels, which interact strongly at long range and can be arranged in programmable arrays by lasers.
- Dipolar interaction: an interaction between particles that falls off with distance, similar in form to the force between two magnets.
- Time reversal: reversing the evolution so the system returns toward its starting state; here achieved by flipping the sign of the interaction.
- Quantum metrology: using quantum states to measure a quantity (like a field or a phase) more precisely than classical methods allow. · level: research-level

<details><summary>Original abstract</summary>

Many-body dynamics can generate quantum entanglement, yet the resulting complex correlations make this resource challenging to harness efficiently for quantum technologies. Here, we realize time reversal of many-body dynamics in programmable arrays of dipolar-interacting Rydberg atoms by coherently switching between two spin encodings with opposite exchange interactions. As a metrological application, we show that reversing the dynamics prior to measurement enables access to additional signal information encoded in spin correlations. By characterizing both the signal response and its fluctuations, we demonstrate enhanced metrological sensitivity with reduced susceptibility to experimental imperfections. Our work establishes reversible control of dipolar interactions as a tool for exploring quantum correlations and many-body dynamics in neutral atom arrays.

</details>

### [Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves](https://arxiv.org/abs/2612.16299)
*Naoki Itsui, Masafumi Udagawa, Takashi Oka* · `cond-mat.mes-hall` · arXiv:2612.16299v1 · relevance 0.16

- **In one sentence**: A theoretical proposal for noninteracting fermions on a honeycomb lattice whose hoppings are periodically modulated by a surface acoustic wave, showing polarization-dependent gapping of Dirac points and an anomalous Floquet phase with chiral edge modes in a space-time crystal.
- **In plain words**: This paper proposes a way to shake a honeycomb-shaped electron system (the lattice found in graphene) using a surface sound wave, which stretches and squeezes the material in a rippling pattern. The authors calculate how the allowed energies of electrons change with the wave's polarization, wavelength, strength and frequency. They report that circularly polarized waves open an energy gap at the Dirac points, and that at certain frequencies the edges carry one-way edge states across both the zero and pi energy gaps even though the bulk bands have zero Chern number.
- **Why it matters**: It extends the idea of periodically driven quantum matter to a moving wave that makes a space-time crystal, and it links the effect to graphene and Kitaev spin liquids such as alpha-RuCl3, where it is suggested a Majorana gap could be opened. The text is a theory proposal only; no experiment is reported, so the practical relevance remains to be tested.
- **Background needed**: - Honeycomb lattice: a hexagonal arrangement of atoms, as in graphene, where electrons behave like massless Dirac particles at special points (Dirac points).
- Floquet systems: periodically driven systems whose energies are described by "quasienergies" defined modulo the drive frequency.
- Chern number and chiral edge modes: a topological count of how bands twist; nonzero values imply one-way currents along edges.
- Space-time crystal: a state periodic in both space and time jointly, though not in either alone, as produced by a traveling wave.
- Surface acoustic wave (SAW): a sound wave travelling along a solid surface that strains the material locally.
- Van Vleck expansion: a high-frequency approximation that yields an effective static Hamiltonian, here including a next-nearest-neighbor hopping.
- Kitaev spin liquid and Majorana fermions: exotic magnetic states whose excitations are Majorana particles; alpha-RuCl3 is a candidate material. · level: research-level

<details><summary>Original abstract</summary>

Periodic driving is a powerful tool for controlling quantum matter and realizing phases without equilibrium counterparts. Most studies consider spatially uniform drives; a propagating wave instead breaks spatial and temporal translations separately while preserving a combined space-time translation, thereby realizing a space-time crystal. Here we study noninteracting fermions on the honeycomb lattice whose nearest-neighbor hoppings are modulated by the strain field of a surface acoustic wave (SAW), a setting motivated by graphene and Kitaev quantum spin liquids. Using the generalized Floquet--Bloch theory of space-time crystals, we compute the bulk and edge quasienergy spectra as functions of the SAW polarization, wave vector, amplitude, and frequency. Circularly polarized SAWs gap out the Dirac points, whereas linearly polarized SAWs leave them gapless. When the SAW frequency is comparable to the bandwidth, the system enters an anomalous Floquet phase, in which chiral edge modes traverse both the zero- and $\pi$-quasienergy gaps while all bulk Floquet bands have zero Chern number. A van Vleck expansion traces the gap to an effective Haldane-type next-nearest-neighbor hopping and relates its magnitude to the strain amplitude, wave vector, and frequency. Finally, we discuss applications to graphene and Kitaev quantum spin liquids and show that a SAW-induced Majorana gap in $\alpha$-RuCl$_3$ can be opened.

</details>

## Particle physics

### [Delayed soliton formation in fuzzy dark matter](https://arxiv.org/abs/2612.17281)
*Wei-Ming Qin, Chen Sun* · `hep-ph` · arXiv:2612.17281v1 · relevance 0.20

- **In one sentence**: Studies how multiple species of ultralight (wave-like) dark matter interact through dynamical friction and diffusion, which speed up or delay the formation of a central soliton core, and tests this with simulations and galaxy rotation-curve data.
- **In plain words**: This paper asks how dark matter made of extremely light, wave-like particles behaves when it comes in several kinds rather than one. In such a mix, the kinds can push and jostle each other, which can either speed up or slow down the formation of a dense central blob (a "soliton") at the center of a galaxy. The authors check these effects with computer simulations and then use galaxy rotation-curve measurements, which show how fast stars orbit at different distances, to set limits on such mixtures.
- **Why it matters**: The text reports that limits drawn from rotation curves for a multicomponent mixture can differ substantially from limits for a simple mix of ultralight and heavy cold dark matter, so the modelling choice matters for what observations rule out. Its relevance to the real universe depends on whether such dark matter exists, which the text does not establish.
- **Background needed**: - Dark matter: unseen matter that makes up most of a galaxy's mass, detected only through gravity.
- Ultralight dark matter (ULDM): hypothetical particles so light that their quantum wave nature shows up on galactic scales.
- Soliton: a stable, smooth, dense lump of wave-like dark matter that can form at the center of a galaxy.
- Multicomponent: made of more than one kind of particle or species.
- Dynamical friction: a drag-like effect where moving masses pull on and slow one another through gravity.
- Diffusion: random jostling that spreads a distribution out over time, here counteracting the clumping.
- Rotation curve: a plot of orbital speed of stars or gas against distance from a galaxy's center; used to infer how mass is distributed.
- Heavy cold dark matter: conventional dark matter made of slow, heavier particles that do not show wave effects on galactic scales. · level: research-level

<details><summary>Original abstract</summary>

We study how the wave nature of multicomponent ultralight dark matter (ULDM) affects gravitational observables through soliton formation. Inter-species dynamical friction and diffusion have competing effects: friction accelerates soliton formation, while diffusion delays it. We verify both effects with numerical simulations. Using galaxy rotation-curve data, we show that the resulting constraints on multicomponent ULDM can differ substantially from those for a mixture of ULDM and heavy cold dark matter.

</details>

### [Swallowed by the Sun: Neutrino Signals from Dark Matter Absorption](https://arxiv.org/abs/2612.15658)
*Sulagna Bhattacharya (Tata Inst., Mumbai), Anupam Ray (Queen's University et al.* · `hep-ph` · arXiv:2612.15658v1 · relevance 0.19

- **In one sentence**: Proposes that dark matter particles crossing the Sun can be absorbed by solar electrons (chi + e -> nu + e), producing a monoenergetic neutrino line, and searches Super-Kamiokande and IceCube data for it, with cold neutron stars as a complementary future target.
- **In plain words**: The paper asks whether dark matter, the invisible material thought to make up most of the universe's mass, could be detected when a passing particle is swallowed by an electron inside the Sun. That swallowing would give off a neutrino (a nearly massless, hard-to-catch particle) with a single, fixed energy, which would point back at the Sun. The authors searched existing data from two neutrino detectors and saw no clear excess from the Sun's direction, which lets them set limits on how likely this process is.
- **Why it matters**: It offers a new way to look for light dark matter that the usual solar searches miss, because those rely on dark matter getting trapped and annihilating in the Sun, which works only above roughly 4 GeV. The text also says the method could be checked with future observations of cold neutron stars, but the strength of that claim rests on the authors' own projections and has not been tested.
- **Background needed**: - Dark matter: unseen matter inferred from gravity; its particle nature is unknown.
- Neutrinos: tiny, weakly interacting particles; detectors such as Super-Kamiokande (Japan) and IceCube (Antarctica) catch them.
- Monoenergetic signal: all neutrinos carry the same energy, so they form a sharp line rather than a broad spread, which makes them easier to pick out from background.
- Cross section: a measure of how likely an interaction is; the paper constrains this for absorption.
- Solar capture-annihilation: the standard idea that dark matter gets trapped in the Sun and annihilates; it is insensitive below about 4 GeV because light particles escape the Sun before being trapped.
- MeV to GeV: the mass range studied, from millions to billions of electron-volts, far lighter than a proton's roughly 1 GeV mass.
- Null result: no statistically significant excess was found, so the paper reports limits rather than a detection. · level: research-level

<details><summary>Original abstract</summary>

We introduce dark matter absorption on celestial bodies as a novel probe for dark matter detection. Dark matter particles from the Galactic halo, while transiting through the solar interior, can be absorbed by solar electrons via $\chi + e \to \nu + e$, producing a mono-energetic neutrino with energy set by the dark matter mass - a sharp spectral signature pointing directly at the Sun and detectable at terrestrial neutrino observatories. We search for this neutrino line with Super-Kamiokande and IceCube data and find no statistically significant excess from the solar direction, placing significant constraints on the dark matter absorption cross section across the MeV - GeV mass range. This absorption mechanism is notably distinct from the canonical solar capture-annihilation paradigm in two key respects: it produces a signal even for non-annihilating dark matter, and remains efficient well below the $\sim 4$ GeV evaporation threshold that renders conventional solar searches insensitive to sub-GeV candidates. We further demonstrate that future observations of cold neutron stars with next-generation telescopes provide strong and complementary sensitivity to this absorption mechanism, probing parameter space inaccessible to solar searches. Taken together, our results establish stellar absorption as a powerful new window to hunt for dark matter.

</details>

## Nuclear physics

### [Experimental Reevaluation of the 68.75 keV $\gamma$-Ray Energy in $^{73}$Ge and Recommended Nuclear Data Value](https://arxiv.org/abs/2612.16131)
*Ethan Todd, Valentin Fondement, Alexander Kavner et al.* · `nucl-ex` · arXiv:2612.16131v1 · relevance 0.11

- **In one sentence**: The paper remeasures the energy of the 68.75 keV gamma ray from the 7/2+ to 9/2+ transition in germanium-73 with a CdZnTe detector, and recommends an updated nuclear data value of 68.7544 ± 0.0037 keV.
- **In plain words**: Detectors made of germanium are used to look for rare particle events, such as possible dark matter or neutrino collisions. A recent experiment hinted that germanium responds more strongly than expected to very small nuclear bumps, but that result relied on an old reference value for a gamma ray emitted by germanium-73. This paper re-measures that gamma-ray energy with a more modern type of detector.
- **Why it matters**: If the old reference value is off, the reported high sensitivity of germanium at low energies could change, which matters for neutrino and dark matter detector calibration. The text says the higher sensitivity "may be genuine" and calls for further systematic studies, so it does not settle the question.
- **Background needed**: - Germanium detectors are used in dark matter and neutrino searches; they detect energy deposited by particles.
- A "nuclear recoil" is the small kick an atomic nucleus receives when hit by a particle; detectors must convert this into a measurable signal.
- "Ionization yield" is the fraction of deposited energy that becomes an electrical signal the detector can read.
- A gamma ray is a high-energy photon emitted when a nucleus drops from one energy state to a lower one; its energy is a fixed fingerprint of that transition.
- Germanium-73 is an isotope of germanium; the 68.75 keV gamma ray is a calibration reference in this context.
- CdZnTe is a semiconductor radiation detector material; the measurement uses it in place of germanium.
- Nuclear data evaluations are compiled reference tables of nuclear properties that other experiments rely on.
- keV (kilo-electronvolt) is a unit of energy; 68.75 keV is a very low energy for gamma rays. · level: research-level

<details><summary>Original abstract</summary>

Understanding the response of radiation detectors to nuclear recoils is crucial for coherent elastic neutrino-nucleus scattering measurements and dark matter direct detection experiments. Recent measurements of the response of high-purity germanium to 255 eV$_\mathrm{nr}$ nuclear recoils suggest a substantially higher-than-expected ionization yield in this low-energy regime. However, these results are directly dependent on a decades-old nuclear data value for the $\gamma$ ray corresponding to the $^{73}$Ge $7/2^+ \rightarrow 9/2^+$ transition. We remeasure the $\sim$68.75 keV $\gamma$ ray with a modern CdZnTe detector to avoid systematic effects that may have affected past reported measurements. We find a value of $68.7523 \pm 0.0144$ keV and ultimately recommend a value of $68.7544 \pm 0.0037$ keV for future nuclear data evaluations. The result suggests that the higher-than-expected sensitivity of germanium to low-energy recoils may be genuine and motivates future systematic studies of detector sensitivity to neutrinos and WIMP dark matter.

</details>

### [Sampling correlated nucleons in $^{16}$O with flow matching generative model](https://arxiv.org/abs/2612.16201)
*Jia-Nan Lu, Yu-Jing Huang, Long-Gang Pang et al.* · `nucl-th` · arXiv:2612.16201v1 · relevance 0.10

- **In one sentence**: This paper benchmarks normalizing flows, diffusion models and Transformer-based flow matching for generating realistic correlated nucleon positions in oxygen-16, using a Monte Carlo sampler built from two- and three-body correlations of VMC ab initio configurations.
- **In plain words**: Atomic nuclei are made of protons and neutrons whose positions are tightly linked to one another, and nuclear collision simulations need many realistic snapshots of those positions. This paper tests several machine-learning "generator" models on the oxygen-16 nucleus to see which ones can produce such snapshots accurately. It reports that a Transformer-based flow-matching model captures the close-range links between nucleons better than the other models tried, and that it samples nucleon positions about 32 times faster.
- **Why it matters**: Faster and more faithful sampling of nuclear shapes could make Monte Carlo simulations of high-energy nuclear collisions and Bayesian parameter fitting less costly. The text does not show how these gains carry over to full collision simulations, so the practical impact remains to be tested.
- **Background needed**: - Monte Carlo sampling: generating many random configurations to estimate averages over a complicated system.
- Ab initio / VMC: first-principles nuclear structure calculations using variational Monte Carlo, starting from the forces between nucleons.
- Generative models: neural networks that learn a distribution from examples and then produce new samples (normalizing flows, diffusion models, flow matching).
- Transformer / attention: a neural-network design that lets each element of an input weigh its relation to all others, useful for capturing pairwise links.
- Short-range correlations: nucleons that sit close together and strongly influence each other's positions.
- Nuclear collision geometry: the fluctuating shape of the overlap region in heavy-ion collisions, which depends on where the nucleons are. · level: research-level

<details><summary>Original abstract</summary>

Correlated nucleon configurations are needed to describe the fluctuating geometry of nuclear collisions. Generative models have demonstrated potential in accelerating Monte Carlo sampling for physical simulations, yet their capability to handle strongly correlated point cloud data, such as atomic nuclei structures, remains unclear, which directly affects their reliability in nuclear physics simulations. Taking the oxygen-16 nucleus as an example, this paper systematically evaluates the performance of generative models-including normalizing flows, diffusion models, and flow matching(FM)-in learning nuclear structures. To construct suitable training data, we developed a Monte Carlo sampler that extracts and reproduces the two- and three-body correlation structures of VMC-based ab initio configurations. By analyzing the single-nucleon distributions, two-nucleon relative-distance densities, and three-nucleon midpoint densities, we find that conventional models face difficulties in precisely reproducing short-range correlations among nucleons. In contrast, Transformer-based flow-matching models are able to effectively capture the underlying patterns of nucleon correlations. The study indicates that the choice of neural network architecture is crucial: the attention mechanism in Transformers provides a key pathway for modeling two-body and three-body correlations. Using the optimized generative model, we achieved a sampling speed improvement of approximately 32 times for nucleon positions. This offers a more efficient solution for Monte Carlo simulations of high-energy nuclear collisions and holds promise for advancing subsequent Bayesian analysis and refined quantitative estimation.

</details>

## Quantum information and computing

### [Optimizing Quantum Error Correction Codes for Biased Noise with Spatial Non-Uniformity and Correlations](https://arxiv.org/abs/2612.16200)
*Remmy Zen, Giacomo Pantaleoni, Omprakash Chandra et al.* · `quant-ph` · arXiv:2612.16200v1 · relevance 0.14

- **In one sentence**: The paper presents a framework that adapts quantum error-correcting codes (surface, color, and bivariate bicycle) to biased, spatially non-uniform, and correlated noise via patch Clifford deformation, global deformation, and direct code search, and benchmarks the trade-offs at code-capacity and circuit level.
- **In plain words**: Quantum computers store information in fragile physical bits that get corrupted by noise, and error-correcting codes are the usual protection. This paper asks whether those codes can be tailored to the specific, lopsided noise a real device has, instead of being designed for idealized random noise. The authors describe three tailoring methods of increasing cost and report that the cheapest one, which tunes a small repeating unit of qubits, still gives a large improvement, reaching 30 to 90 times better logical performance for the largest codes they tested under strong bias.
- **Why it matters**: Most quantum error-correction results assume uniform, uncorrelated noise, so a low-cost way to match codes to measured device noise could matter for near-term experiments. The text reports that the gains depend on having an accurate noise model, so the practical value hinges on how well a device can be characterized.
- **Background needed**: - Qubit: a quantum bit, the basic unit of quantum information; physically fragile.
- Quantum error correction (QEC): spreading one logical bit across many physical qubits so errors can be detected and fixed.
- Code capacity vs. circuit level: idealized noise on data qubits only, versus noise during the actual gates and measurements used to run the code.
- Pauli errors: the basic error types (bit flip X, phase flip Z, and both Y); "biased" noise means one type dominates.
- Clifford deformation: a transformation that reshapes a code's structure while keeping it a valid code.
- Surface, color, bivariate bicycle codes: families of QEC codes, the first two well established, the third a more recent family.
- Logical error rate: how often the protected information is still corrupted after correction. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction (QEC) codes are often designed and evaluated using independent and identically distributed noise. In physical devices, however, the noise is often biased toward one Pauli error, varies across the device, and can be correlated between qubits. We introduce a framework that tailors QEC codes to such noise in both the code-capacity and circuit-level settings. It combines three approaches of increasing cost: patch Clifford deformation, which optimizes a small repeating unit of qubits; global Clifford deformation; and direct code search. We test our framework on the surface, color, and bivariate bicycle codes. First, we find that the optimization needs an accurate model of the target noise. Deformations optimized in the code-capacity setting transfer poorly to the circuit-level setting, the code size matters, and the bias strength need not be known exactly but should not be underestimated. Second, the more costly approaches can give larger gains, but the cheapest one still gives a large gain. Direct code search often finds the best small codes, while patch deformation comes close to global deformation with a search space that does not grow with the code size. The patch improves the logical performance of the largest codes we study by 30-90$\times$ under strong bias. These results suggest that tailoring codes to a characterized device, at least with a patch, is a low-cost way to improve QEC experiments.

</details>

### [A simple route to Heisenberg-limited sensing beyond weak static signals](https://arxiv.org/abs/2612.16230)
*Anjun Chu, Martin Koppenh\"{o}fer, Aashish A. Clerk* · `quant-ph` · arXiv:2612.16230v1 · relevance 0.14

- **In one sentence**: A proposed continuous sensing protocol in which cavity-based dissipative spin squeezing and signal acquisition happen simultaneously, with information read out by homodyne monitoring of emitted light, aiming at near-Heisenberg-limited estimation of quasi-static and weak time-dependent signals.
- **In plain words**: The paper proposes a way to measure faint signals using a large group of tiny quantum spins, such as atoms, whose measurement noise is reduced ("squeezed") below the usual limit. Instead of first preparing the squeezed state and then measuring, the scheme does both at once: the signal is picked up while the spins are continuously squeezed by light leaking out of a cavity, and the result is read from that light. The authors report that this should work over a wider range of signal strengths and for signals that change over time.
- **Why it matters**: Spin squeezing is a known way to beat standard measurement limits, and this work argues it can be extended beyond very small static signals, which may matter for precision sensing. The text is a theoretical proposal, so the claimed sensitivity is not yet confirmed by experiment, and the strength of the claims depends on the detailed analysis in the full paper, which was not provided here.
- **Background needed**: - Spin squeezing: correlating many quantum spins so that one measured quantity has less noise than the usual quantum limit, at the cost of more noise in a conjugate quantity.
- Heisenberg limit: the best precision allowed by quantum mechanics, which improves in proportion to the number of particles or time, faster than the usual square-root scaling.
- Dissipative squeezing: using controlled loss (light leaking from a cavity) to drive the spins into a squeezed steady state, rather than using coherent unitary dynamics.
- Homodyne measurement: a standard optical technique that mixes the emitted light with a reference beam to read out one quadrature of the light's field.
- Quasi-static vs. time-dependent signals: slowly varying or constant parameters versus signals whose waveform changes in time, which the scheme aims to estimate.
- Steady state: the long-time state a system settles into when driving and loss balance out. · level: research-level

<details><summary>Original abstract</summary>

Spin squeezing is a powerful resource for quantum-enhanced metrology, but its high sensitivity to small, static signals is usually viewed as incompatible with more general sensing tasks involving a large dynamic range, or truly broadband, time-dependent signals. Here we propose a continuous sensing protocol that extends cavity-based dissipative spin squeezing to address these more challenging regimes. Rather than the usual approach of separating squeezed-state preparation from signal interrogation, we combine these steps: signal acquisition and dissipative squeezing occur simultaneously. Information is extracted through continuous monitoring of the emitted light via a simple homodyne measurement. For quasi-static signals, our scheme produces a family of parameter-dependent spin-squeezed steady states, enabling quantum-enhanced estimation over an extended dynamic range with sensitivity near the $\pi$-corrected Heisenberg limit. For weak time-dependent signals, the same sensing framework provides broadband quantum-enhanced sensitivity for waveform estimation with Heisenberg scaling. Our results establish dissipative spin squeezing as a dynamical sensing resource rather than solely a state-preparation tool, providing a unified approach to continuous quantum sensing beyond local estimation of static parameters.

</details>

## Optics and atomic physics

### [Tunable Optical Forces in Anisotropic ENZ Pore Metamaterials](https://arxiv.org/abs/2612.15744)
*Atefeh Habibpourmoghadam, Bharan Jac Benny, Thomas Herzog et al.* · `physics.optics` · arXiv:2612.15744v1 · relevance 0.13

- **In one sentence**: Numerical study of how porous indium-tin-oxide (ITO) metamaterials operating near and away from their epsilon-near-zero regime, optionally with a tungsten underlayer, shape and tune optical forces on dielectric nanoparticles, using Maxwell stress tensor calculations.
- **In plain words**: This paper looks at a engineered porous material that can use light to pull or push tiny particles at the nanoscale. The authors show that the pores create light-trapping modes, so the force on a particle can be switched between pulling and pushing by changing the light's wavelength, polarization, or angle. Adding a tungsten layer under the material changes how strongly the trap holds the particle and how stable it is.
- **Why it matters**: Light-driven sorting of nanoparticles and molecules is a possible tool for nanoscale manufacturing, sensing, and separation, and this work proposes a way to tune that control. The text describes calculations only, so its practical value depends on experimental confirmation that is not reported here.
- **Background needed**: - Optical force: light can exert a small push or pull on matter; at the nanoscale this can trap particles.
- Epsilon-near-zero (ENZ): a material condition where its response to light changes sharply, which can concentrate light strongly.
- Metamaterial: an engineered structure whose properties come from its geometry rather than its chemistry alone.
- Pores: small holes in the material that can host particles and trap light.
- Plasmon: a collective wobble of electrons that couples strongly to light.
- Maxwell stress tensor: a standard calculation method for finding the force that electromagnetic fields exert on an object.
- Trap stiffness: how strongly a trap holds a particle in place. · level: research-level

<details><summary>Original abstract</summary>

Porous epsilon near zero (ENZ) metamaterials can act as light-driven sieves by trapping or repelling nanoparticles and selective molecules at the nanoscale range. Here, we present novel platforms to actively control optical forces acting on dielectric nanoparticles founded on ITO pore-based metamaterials operating in and out of their ENZ regime. In contrast to flat ENZ substrates, where optical levitation is primarily governed by optical field confinement between a nanoparticle and substrate, the porous nanostructures support formation of plasmon-modulated cavity modes as a function of incident beam properties. These modes strongly modify the optical force landscape inside and above the pores and enable tunable transitions between attractive and repulsive force regimes, while illumination wavelength, polarization, and incidence angle tune the location and stability of optical traps. Using Maxwell stress tensor calculations, we analyze the influence of the structural composition and anisotropy of the introduced metamaterial on the electrodynamic behaviour of dielectric nanoparticles. Introducing a tungsten underlayer in the substrate further modifies the balance between field confinement and optical loss, leading to modulation of trap stiffness, stability, and spectral conditions for effective force switching and tuning in the near-IR. These results establish a new design principle for optically controlled metamaterials capable of effectively reshaping the force landscape both inside and above pore structures.

</details>

### [Low-noise erbium-doped NALM fiber laser with dispersion wedges for precision applications](https://arxiv.org/abs/2612.16615)
*N. A. Koliada (Institute of Laser Physics SB RAS, Novosibirsk, Russia et al.* · `physics.optics` · arXiv:2612.16615v1 · relevance 0.12

- **In one sentence**: A figure-9 erbium-doped fiber laser mode-locked by a nonlinear amplifying loop mirror is characterized across three net cavity dispersion settings, reporting a ~90 dB intermode beat-note SNR at near-zero dispersion and the first use of intracavity dispersion wedges to tune pulse duration and spectral width.
- **In plain words**: This paper describes a compact pulsed laser built from optical fiber that emits a steady train of very short light pulses. The authors tested how the laser's overall dispersion (how much different colors of light travel at different speeds inside the cavity) changes its output, and they found a setting where the pulse-to-pulse electrical noise signal is unusually clean. They also show that adding wedge-shaped optical elements lets them shorten the pulses from about 200 to 110 femtoseconds and widen the spectrum from 25 to 40 nm without changing the repetition rate or average power.</plain>
<parameter name="why">Lower-noise, tunable pulse sources matter for precision timing, optical measurement, and microwave signal generation, and the text suggests use in metrology, spectroscopy, remote sensing, and navigation. The text itself does not show any field-level impact or direct application tests, so these links are the authors' stated possibilities rather than demonstrated results.</dimension>
<parameter name="background">- Mode-locked laser: a laser that locks many internal frequency modes together so it emits a regular train of ultrashort pulses.
- Erbium-doped fiber: a glass fiber containing erbium ions that amplify light near 1.5 micrometers, a standard telecom wavelength.
- Nonlinear amplifying loop mirror (NALM): a fiber loop whose intensity-dependent behavior acts as an artificial saturable mirror that starts and sustains pulsing.
- Net cavity dispersion: the total amount by which the cavity makes different colors arrive at different times per round trip; "normal" means red-shifted components travel faster in this sense, and values are in ps^2.
- Intermode beat-note SNR: a measure of how clean the electrical signal at the pulse repetition rate is; higher means lower intrinsic noise.
- Dispersion wedges: prism-like glass elements whose thickness varies, used to adjust dispersion inside the cavity.
- Femtosecond: one quadrillionth of a second; spectral width in nm relates to how many colors the pulse contains.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In this work, we propose and experimentally investigate a low-noise figure-9 erbium-doped fiber laser mode-locked via a nonlinear amplifying loop mirror (NALM). We studied the effect of the net cavity dispersion (NCD) on the laser output characteristics. Cavity configurations with NCD values near zero, 0.18 ps^2, and 1.9 ps^2 were realized. At near-zero NCD, a record intermode beat-note signal-to-noise ratio (SNR) of approximately 90 dB was achieved at a 10 kHz resolution bandwidth (RBW), indicating an extremely low level of intrinsic laser noise. To the best of our knowledge, this is the first study of an erbium-doped NALM fiber laser operating at a pulse repetition rate exceeding 50 MHz with a normal NCD greater than 0.18 ps^2, as well as the first demonstration of such a laser with a record-high normal NCD of 1.9 ps^2. In all cases, stable self-starting mode-locking was observed upon increasing the pump laser diode power. Furthermore, intracavity dispersion wedges (DW) were applied for the first time to control the NCD in such lasers, compressing the pulse duration from 200 fs to 110 fs and broadening the optical spectrum from 25 nm to 40 nm while maintaining the pulse repetition rate and average output power. Thus, the laser parameters can be flexibly tailored to specific applications without compromising self-starting mode-locking or output quality. Owing to these capabilities, the developed laser can advance precision optical metrology, microwave photonics, high-resolution spectroscopy, optical remote sensing, and precision navigation and communication systems.

</details>

## Fluids and plasma

### [Influence of polymers on coherent vortices in 2d turbulence](https://arxiv.org/abs/2612.16643)
*G. A. Costanzo, I. V. Kolokolov, V. V. Lebedev* · `physics.flu-dyn` · arXiv:2612.16643v1 · relevance 0.11

- **In one sentence**: A theoretical study of how dilute long-chain polymers modify the stress from polymer chains, and thus the damping, of a coherent vortex produced by the inverse energy cascade in 2D turbulence, below the coil-stretch transition.
- **In plain words**: This paper looks at what happens when a small amount of long polymer molecules is added to a swirling two-dimensional flow, where small eddies merge into one large, organized vortex. Using analytical calculations rather than experiments, the authors work out the first correction that the stretched polymers add to the flow's internal stress. They find this extra effect slows the vortex down, and it does so most strongly near the vortex's center.
- **Why it matters**: Polymer additives are known to alter turbulence, and this work suggests they can weaken the large coherent vortices that form in 2D flows, particularly in the core. The text does not say how far these results carry to real three-dimensional or experimental flows, so that link remains uncertain.
- **Background needed**: - Two-dimensional turbulence: flow confined to a plane, where energy tends to move toward large scales (the "inverse cascade") and can form a large, stable swirling vortex.
- Coherent vortex: a large, organized rotating structure that persists within the chaotic flow.
- Polymers in flow: long chain molecules dissolved in a fluid; they exert extra stress on the fluid as they stretch and relax.
- Polymer stress tensor: a mathematical object describing the internal push or pull the stretched polymers exert on the fluid.
- Coil-stretch transition: the point at which a coiled polymer becomes stretched out by the flow; this paper considers the regime just below it.
- Damping: loss of energy or velocity over time, here from friction at the bottom or from viscosity (internal fluid resistance). · level: research-level

<details><summary>Original abstract</summary>

We investigate theoretically the influence of polymers on the profile of a coherent vortex generated by the inverse cascade in two-dimensional turbulence. Using analytical calculations, we determine the first contribution to the polymer stress tensor below the coil-stretch transition within the coherent vortex. This contribution leads to an additional damping of the coherent vortex. We demonstrate that for two different cases of domination, either bottom friction or viscosity, the damping grows towards the center of the vortex, suppressing the coherent velocity in the central part of the vortex.

</details>

### [Benchmarking of Quantum Linear System Algorithms for Computational Fluid Dynamics in Aerospace Engineering](https://arxiv.org/abs/2612.16714)
*Mohammad Alhawwary, Andrew Gallo, Ishan Gore et al.* · `quant-ph` · arXiv:2612.16714v1 · relevance 0.11

- **In one sentence**: This paper benchmarks two quantum linear system algorithms, HHL and the QPE-optimized LuGo, inside a hybrid quantum-classical Newton solver for the 1D Euler equations of supersonic nozzle flow, on ideal statevector and finite-shot simulators.
- **In plain words**: The paper asks whether quantum computers could speed up the fluid-flow simulations that engineers use to design aircraft and engines. The authors test two quantum linear-equation solvers on a simple test case: supersonic air flowing through a widening nozzle, simulated on classical computers that imitate quantum hardware. They report that the standard HHL method matches the classical answer but needs about 100,000 repeated runs to reach 2% error, while the optimized LuGo method is 28 to 56 times faster end to end, though its circuits are still too deep for today's quantum machines.
- **Why it matters**: It gives a concrete, reproducible yardstick for whether quantum linear-system methods could help industrial fluid simulation, and it shows the practical limits (shot counts, circuit depth, hardware readiness) rather than only theoretical promise. Its impact on real engineering is still uncertain, since the test is a 1D problem run on simulators.
- **Background needed**: - CFD (computational fluid dynamics): computer simulation of how gases and liquids flow.
- Euler equations: simplified equations for inviscid (no friction) compressible flow, such as fast air past a nozzle.
- Implicit discretization and Newton loop: the continuous equations are turned into a large linear system that is solved repeatedly until the solution converges.
- Linear system solver: a method for finding x in Ax = b; quantum versions promise speed-ups for large systems.
- HHL: the canonical quantum linear solver (Harrow, Hassidim, Lloyd). It outputs quantum states, so answers must be estimated from many repeated measurements (shots).
- QPE (quantum phase estimation): a core quantum subroutine used inside HHL; LuGo is an optimized version.
- Condition number: a measure of how sensitive a linear system is to small errors; here it grows with the CFL number (a time-step-size parameter).
- NISQ: noisy intermediate-scale quantum, the current era of small, error-prone quantum hardware.
- Statevector vs finite-shot simulators: ideal noiseless simulation versus simulation with limited repeated measurements. · level: research-level

<details><summary>Original abstract</summary>

Quantum computing for computational fluid dynamics (CFD) has become an active research topic due to its potential to accelerate CFD simulations, especially of high-Reynolds-number (Re) turbulent flows that remain intractable classically. In particular, quantum linear system algorithms (QLSAs) have been projected to offer an exponential speed-up in comparison to linear or polynomial scaling for classical solvers. In this work, we benchmark QLSAs within a hybrid quantum classical CFD workflow in which the linear system arising from the implicit discretization of the Euler equations is solved at every iteration of a nonlinear (Newton) loop, with the goal of establishing a credible and reproducible benchmark of industrial utility. Two algorithms are considered: the canonical Harrow Hassidim Lloyd (HHL) algorithm and LuGo, an optimized quantum phase estimation (QPE) implementation that reduces the cost of constructing the QPE block of HHL. The benchmark is the supersonic flow in a 1D divergent nozzle, solved on ideal statevector and finite-shot simulators. HHL reproduces the classical solution, but about 100k shots are needed to reach 2% relative error, and the matrix condition number, which grows with the CFL number, governs circuit cost, accuracy, and trial-to-trial variability. LuGo delivers 28-56x end-to-end speed-ups over baseline HHL with no loss of accuracy or fidelity, and a structured rewrite of its QPE circuit reduces the depth by about another order of magnitude, yet the resulting circuits remain too deep for current quantum hardware. We also discuss how the evolving quantum software stack affects benchmark reproducibility and identify key improvements required before QLSAs can accelerate industrial CFD in the noisy intermediate-scale quantum (NISQ) era.

</details>

## Biological physics

### [Active thermofluidic transport driven by living microswimmers](https://arxiv.org/abs/2612.17251)
*Nilanjan Mondal, Soumitree Mishra, Anupam Sengupta* · `physics.bio-ph` · arXiv:2612.17251v1 · relevance 0.10

- **In one sentence**: A numerical study using a finite volume model with a first-moment closure of the Fokker-Planck equation shows that collective swimming of microorganisms (bioconvection) can enhance heat transfer in thermally driven flows, by up to 31% spatially averaged and up to 60% locally in upwelling regions.
- **In plain words**: Some tiny swimming microbes, when they gather together, stir the fluid they live in and create slow currents. This paper uses computer simulations, built on experimental data, to ask whether those currents can help move heat through a fluid. The authors report that, across the conditions they tested, the microbes increased overall heat transfer by up to 31%, with larger gains in rising-flow regions.
- **Why it matters**: The work suggests living swimmers could act as a passive-free way to mix fluids and manage temperature, which may matter for sustainable thermal management. The text is limited to simulations, so the idea remains a modelling result that would need experimental and engineering testing before any practical use.
- **Background needed**: - Bioconvection: swimming microorganisms that tend to point or move in a preferred direction (often upward) collectively drive fluid flow, which can become unstable and form patterns.
- Heat transfer and Nusselt number: the Nusselt number compares heat carried by fluid motion to heat carried by conduction alone; higher means more effective heat transfer.
- Rayleigh number: a dimensionless measure of how strongly buoyancy (density differences from temperature) drives flow; the paper considers both thermal and bioconvective versions.
- Fokker-Planck equation: a statistical equation describing how the distribution of swimmer orientations changes over time; a first-moment closure is a simplification that tracks only average orientation.
- Finite volume model: a standard numerical method that divides a fluid region into small cells and solves flow and heat equations on them. · level: research-level

<details><summary>Original abstract</summary>

Self-propelled particles are increasingly being explored for mixing and thermal management, yet the potential of living microswimmers to enhance heat transfer through collective motion remains largely unexplored. Bioconvection, a phenomenon in which swimming microorganisms collectively generate fluid flows, offers an interesting route to explore active thermal transport. Here, using numerical modelling based on experimental data, we investigate how bioconvection develops and influences heat transfer under different thermal conditions. We develop a finite volume model that accounts for microbial reorientation dynamics through a first-moment closure of the Fokker-Planck equation. We identify the swimming conditions that favour stable bioconvective flows and investigate how their interaction with thermally driven flows influences fluid mixing and temperature redistribution across different temperature gradients and confinement. Over a range of thermal and bioconvective Rayleigh numbers, bioconvection enhances spatially averaged heat transfer by up to 31%, while local Nusselt numbers increase by up to 60% within upwelling regions compared with bioconvection-free systems. Our findings reveal how collective microbial swimming can enhance thermal transport, demonstrating a promising avenue in exploring living microswimmers as active thermofluidic agents for sustainable thermal management applications.

</details>

### [Massively Parallel Simulation of Peptide Interactions](https://arxiv.org/abs/2612.17267)
*Charlie B. Tan, Sebastian Pujalte Ojeda, Alex Abrudan et al.* · `q-bio.BM` · arXiv:2612.17267v1 · relevance 0.04

- **In one sentence**: The paper presents Replix, a GPU-based replica exchange molecular dynamics code that runs many distinct peptide systems concurrently, and ReplixDB, a dataset of about 278,000 all-atom implicit-solvent simulations of peptides and peptide pairs.
- **In plain words**: Scientists want to know how a short chain of amino acids (a peptide) folds up and sticks to other chains, based only on its sequence. Detailed computer simulations of these chains are expensive, so past datasets were small and limited to single, short chains. This paper describes a faster way to run many such simulations at once on graphics cards, and uses it to build a large public collection covering chains up to 20 residues long, including pairs of chains and point mutants.
- **Why it matters**: A large, openly available simulation dataset could help train machine-learning models that predict peptide shape and interactions from sequence, which matters for drug and materials design. The authors report an estimated 93% cost reduction relative to OpenMM/OpenMMTools, and they show that two force fields give substantially different predictions for 19% of systems, so the results depend on modelling choices; how well the data predicts real experimental behaviour is not established in the text.</why>
<parameter name="background">- Peptide: a short chain of amino acids; sequence determines its behaviour.
- Molecular dynamics: computer simulation of how atoms move under physical forces over time.
- All-atom: every atom is modelled explicitly, which is accurate but costly.
- Implicit solvent: water is approximated as a continuum rather than simulated molecule by molecule, reducing cost.
- Replica exchange: several copies run at different temperatures and swap configurations to escape traps and sample shapes more thoroughly.
- GPU (graphics processing unit): hardware that performs many calculations in parallel, well suited to simulation.
- Force field: the set of mathematical rules and parameters describing interatomic forces; different ones can give different results.
- Dimer: a complex of two chains; point mutant: a sequence with a single amino acid changed.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Large-scale simulation datasets offer insight into the relationship between peptide sequence, conformation, and interaction. However, computational cost has largely limited existing all-atom peptide datasets to short, isolated chains. Here we introduce Replix, an implementation of replica exchange molecular dynamics that enables concurrent simulation of many distinct molecular systems on graphics processing units. Using Replix, we generate ReplixDB, a dataset of 277,886 all-atom implicit-solvent simulations of 233,179 systems, including 127,340 dimers, at an estimated 93% lower cost than equivalent simulations with OpenMM / OpenMMTools. Chains range from 1 to 20 residues in length, with dimers covering all length pairings. The dataset spans naturally occurring sequences and sparsely populated regions of sequence space, and includes 28,344 point mutants. To probe sensitivity to the choice of force field, we simulate 19% of the systems with two force fields, finding substantial differences in predicted chain compaction and intermolecular association. Replix and ReplixDB are openly available and provide a basis for developing physics-based and machine-learning methods to predict peptide conformations and interactions from sequence.

</details>

## Climate, atmosphere and Earth

### [Ensemble Mean vs. Multiple Climates in Earth System Models: A Proof of Concept Based on the El Ni\~no-Southern Oscillation](https://arxiv.org/abs/2612.16966)
*Dmitry Mukhin, Semyon Safonov* · `physics.ao-ph` · arXiv:2612.16966v1 · relevance 0.14

- **In one sentence**: Proposes a nonlinear, network-based way to group El Niño-Southern Oscillation behaviour across Earth System Model ensemble members into distinct "multiple climates" instead of averaging them, as a proof of concept using MMLEA2 experiments.
- **In plain words**: Climate models give many different simulations of how the El Niño-Southern Oscillation (ENSO), a recurring warm-and-cool cycle in the Pacific Ocean that affects weather worldwide, will behave. The usual practice is to average these simulations together, which the authors argue can hide real differences between them. They group the simulations by how similar their dominant rhythms are, and report that the groups cut across individual models and differ in their cycle lengths and lopsidedness.
- **Why it matters**: Averaging across models is the standard way to project future climate, so a method that separates distinct model behaviours could change how ENSO projections are interpreted. The text is a proof of concept only, and it does not show that the approach reduces projection uncertainty; that claim is stated as a possibility.
- **Background needed**: - Earth System Models (ESMs): computer models of the climate, run many times in ensembles with small differences in starting conditions or model versions.
- ENSO: an irregular Pacific Ocean cycle of warm (El Niño) and cool (La Niña) phases that shifts rainfall and temperature around the globe.
- Ensemble mean: the average of many model runs, often used as the forecast of the forced (externally driven) climate response.
- Linear vs. nonlinear: averaging assumes effects add up neatly; nonlinear systems can settle into different stable states, which averaging can blur.
- Power spectrum: a chart showing how strongly a signal repeats at each time period, here used to find ENSO's dominant cycle length.
- Network modularity (Newman's method): a way to split a network of linked items into groups whose members are more connected to each other than to outsiders.
- Reanalysis: a gridded record of past observations combined with a model, used as the "real world" reference. · level: research-level

<details><summary>Original abstract</summary>

Traditional analysis of Earth System Model (ESM) ensembles relies on a linear decomposition of dynamics into forced and internal components, often using the multi-model mean to project future climate changes. However, this approach overlooks the fundamentally nonlinear nature of the climate system and the hypothesis that models can generate heterogeneous metastable regimes (``multiple climates''). Focusing solely on the ensemble mean obscures the underlying physics and underestimates the amplitude of observed climate changes. In this paper, we propose a nonlinear paradigm for ESM ensemble analysis. We introduce a variance-weighted geometric similarity measure between individual climate realizations, based on intersecting phase subspaces of dominant dynamical modes. Using this metric alongside Newman's spectral modularity maximization, we represent the multi-model ensemble as a network graph and partition it into clusters corresponding to distinct climates. As a proof of concept, we apply this method to the El Ni\~no-Southern Oscillation (ENSO) using MMLEA2 experiments. We demonstrate that the identified clusters transcend individual model boundaries and exhibit unique dynamical properties, revealing significant differences in power spectra (e.g., shifts in dominant periodicities from $\sim$3.5 to 5 years) and statistical skewness. Classifying historical reanalysis observations by evaluating their specific contribution to network modularity allows us to match the real world with a specific generated climate without disrupting the network topology. This approach avoids the physical distortions inherent to linear averaging and may significantly reduce the uncertainty of future ENSO projections.

</details>

### [Spatial Bayesian Quantile Regression for Post-Processing Decadal Climate Forecasts of Extremes](https://arxiv.org/abs/2612.16631)
*Philipp Ertz, Petra Friederichs* · `physics.ao-ph` · arXiv:2612.16631v1 · relevance 0.14

- **In one sentence**: A spatially adaptive Bayesian hierarchical quantile regression model that post-processes decadal climate hindcasts of daily maximum temperature, pooling information across grid cells via 2D Gaussian random fields to calibrate extremes up to the 99th percentile.
- **In plain words**: Climate models that forecast the next several years drift away from the real climate over time, so their raw output is biased. This paper presents a statistical correction method, tested on daily maximum temperatures from the German Weather Service's decadal forecast system, aimed especially at getting the hot extremes right. The authors report that the approach significantly improves the reliability of the forecasts, including extremes up to the 99th percentile.
- **Why it matters**: Decision-makers in farming and forestry have asked for forecasts of extreme events, not just averages, so better-calibrated tail forecasts could matter for planning. The text does not report the size of the improvement or compare it with other methods, so its practical impact is best judged after reading the full paper.
- **Background needed**: - Decadal prediction: climate forecasts covering roughly the next one to ten years, which are less certain than weather forecasts.
- Model drift: the tendency of a climate model's simulated climate to slowly depart from observed climate, creating systematic bias.
- Post-processing / calibration: statistical correction of raw model output so that its probabilities match observed frequencies.
- Quantile regression: a method that models specific percentiles (e.g., the 99th, the value exceeded only 1% of the time) rather than only the average.
- Bayesian hierarchical model: a model that shares information between related parts (here, neighbouring grid cells) through probability distributions on parameters.
- Gaussian random field: a smoothly varying spatial pattern of values with a Gaussian (bell-curve) statistical description.
- Hindcasts and ERA5: past forecasts rerun for known periods, compared against ERA5, a widely used reanalysis dataset that blends observations with a model. · level: research-level

<details><summary>Original abstract</summary>

Decadal climate prediction is a key source of near-term information for climate sensitive sectors such as agriculture and forestry. But numerical climate models drift to their own model climate. This drift introduces biases that need to be corrected with statistical post-processing to provide reliable forecasts products. Decision-makers expressed a particular demand for forecasts of climate variability and extreme events. Since the model drift for extremes may differ from the mean drift, flexible post-processing models for the full distribution of a variable, including tail properties, are necessary. We propose a spatially adaptive Bayesian hierarchical quantile regression model for the calibration of extreme events and non-Gaussian variables. To be able to calibrate extreme quantiles, we pool data in space by modeling the coefficients as 2-dimensional Gaussian random fields. This hierarchical approach enables information sharing across grid cells and makes better use of the information from the prediction system while avoiding overfitting. Compared to independent calibration at each grid cell, the model estimation and spatial consistency are improved. This research is conduct within the German Government (BMFTR) funded project Coming Decade. We train the model on daily maximum temperature hindcasts from the operational decadal prediction system at the German Weather Service (DWD) against ERA5 reanalysis data. The spatial post-processing approach significantly improves the reliability of decadal forecast products, including extremes up to the 99th percentile. This contributes to better decision making for climate-sensitive stakeholders.

</details>

## Cosmology

### [Can peculiar flows drive apparent phantom dark energy?](https://arxiv.org/abs/2612.15859)
*Orlando Luongo, Marco Muccino* · `astro-ph.CO` · arXiv:2612.15859v1 · relevance 0.15

- **In one sentence**: The paper tests whether peculiar (local, non-Hubble) motions of galaxies, reconstructed via Gaussian process regression and Bézier interpolation from DESI BAO, cosmic chronometers, SH0ES, Cosmicflows-4 and K-band data, can account for the Hubble tension and the apparent phantom-like dark energy behaviour, and explores a finite vacuum-to-relativistic-fluid energy conversion as a homogeneous interpretation.
- **In plain words**: The paper asks whether the mismatch in how fast the universe is expanding, and the hints that dark energy behaves oddly, could partly come from the local motion of galaxies rather than from new physics. The authors combine several sets of measurements to reconstruct the matter distribution and the average inward or outward galaxy motion near us. They report that this reconstruction produces a localized bump in the expansion pattern around a redshift of 0.1, and that the apparent dark energy then appears to cross the "phantom" boundary several times.
- **Why it matters**: The Hubble tension is one of the main open puzzles in cosmology, and dark energy behaviour is a central question for the field, so a link between local motion and both problems is worth attention. The authors themselves say the proposed energy conversion does not by itself ease the Hubble tension, and that their results only suggest peculiar motions may contribute, so the claim should be treated as tentative.
- **Background needed**: - Hubble constant (H0): the current expansion rate of the universe; local measurements and early-universe-based measurements disagree (the "Hubble tension").
- Lambda-CDM: the standard model of cosmology, with a cosmological constant (Lambda) as dark energy and cold dark matter.
- Dark energy equation of state: a number w describing how dark energy's pressure relates to its energy density; w below -1 is called "phantom" behaviour.
- Peculiar velocity: a galaxy's motion relative to the smooth overall expansion, caused by nearby mass concentrations.
- Redshift (z): a measure of how far back in time, and how much the universe has expanded, a light source corresponds to.
- Baryon acoustic oscillations (BAO), cosmic chronometers, and Cosmicflows-4 are standard observational datasets used for expansion and velocity measurements.
- Gaussian process regression and Bézier interpolation: statistical curve-fitting methods used to reconstruct smooth functions from noisy data.
- Deceleration parameter and jerk: derivatives of the expansion rate describing how the expansion is speeding up or slowing down.
- The text provides only the abstract, so details of the data analysis and the energy-conversion model cannot be checked here. · level: research-level

<details><summary>Original abstract</summary>

We investigate whether the Hubble tension and the departures from the $\Lambda$CDM expansion history can be interpreted in terms of peculiar motions. Within linear perturbation theory, we relate the apparent variation in the Hubble constant $H_0$ to the matter density contrast and the radial peculiar velocity monopole and jointly reconstruct them by means of Gaussian process regression and B\'ezier interpolation, combining DESI baryonic acoustic oscillations, cosmic chronometers, the SH0ES local determination of $H_0$, Cosmicflows-4 radial velocities and K-band luminosity density measurements. Both reconstructions exhibit a narrow peak in the expansion residual at $z\simeq0.1$ and broader departures at intermediate redshifts. We derive the corresponding cosmographic corrections, finding that peculiar motions leave the present deceleration parameter almost unaltered while reducing the local jerk to $\simeq0.72$. Interpreting the reconstructed expansion within a homogeneous cosmological picture, we obtain an apparent dark energy equation of state that crosses the phantom divide several times. Thus, we explore a finite episode of energy conversion between a vacuum component and a relativistic dark fluid, showing that apparent phantom regimes can coexist with a physically nonphantom dark sector. We further discuss the thermodynamic interpretation of this process in terms of latent heat, entropy production and specific heat. Although the proposed conversion does not independently alleviate the Hubble tension, our results suggest that peculiar motions may contribute to the inferred departures from the standard cosmological model.

</details>

### [Total neutrino mass bounds and evidence for dynamical dark energy: dependence on parametrization and supernova sample](https://arxiv.org/abs/2612.16569)
*Sonej Alam, Md. Wali Hossain* · `astro-ph.CO` · arXiv:2612.16569v1 · relevance 0.14

- **In one sentence**: Compares how cosmological limits on the total neutrino mass shift across three two-parameter dynamical dark energy equation-of-state parametrizations (CPL, PL, MPL) and three supernova datasets, alongside LambdaCDM, using Planck, DESI DR2 BAO and Bayesian evidence.
- **In plain words**: Cosmologists use the large-scale structure and history of the universe to estimate how heavy neutrinos are, and this work asks whether that estimate depends on how one models the changing push of dark energy over cosmic time. The authors fit several models to combined sky and galaxy survey data and find that the neutrino-mass upper limit changes noticeably with the chosen dark energy model. They also find that models which fit the data slightly better do not clearly win once the extra model complexity is penalised.
- **Why it matters**: Neutrino mass is a open question in particle physics, and cosmological bounds are one of the main ways to constrain it, so model-dependence of those bounds matters for interpreting results. The text reports that the evidence for dynamical dark energy is weak or inconclusive, which is a measured rather than decisive conclusion; its broader implications are not established by this text alone.
- **Background needed**: - Neutrinos: nearly massless subatomic particles; their total mass is very small and only bounded so far, not measured directly.
- Dark energy: the unknown cause of the universe's accelerating expansion; LambdaCDM is the standard model with a constant dark energy term.
- Equation of state (w): a number describing how dark energy's pressure relates to its density; a constant w = -1 corresponds to LambdaCDM. Dynamical models let w change over time, and a parametrization is a chosen formula for that change.
- CMB, BAO, supernovae: cosmic microwave background (Planck), baryon acoustic oscillation galaxy-distance measurements (DESI), and exploding-star distance measurements (Pantheon+, DESY5, Union3).
- Chi-squared (chi^2): a measure of how well a model fits data; lower is better.
- Bayesian evidence (ln Z): a score that rewards fit while penalising unnecessary complexity; differences of about 1 or less are inconclusive. · level: research-level

<details><summary>Original abstract</summary>

We investigate how cosmological constraints on the total neutrino mass, $\sum m_\nu$, depend on the parametrization of dynamical dark energy. Alongside $\Lambda$CDM, we consider three two-parameter equation of state parametrizations: Chevallier-Polarski-Linder (CPL), Power-Law (PL), and Modified Power-Law (MPL), comparing the more flexible PL and MPL forms with CPL at fixed parameter dimensionality. CPL and MPL asymptote to a constant equation of state at high redshift, whereas PL evolves monotonically unless its evolution is frozen at early times. We constrain the models using Planck 2018 CMB, DESI DR2 BAO, and three Type Ia supernova compilations: Pantheon+, DESY5, and Union3. For Pantheon+, the $95\%$ CL upper limits on $\sum m_\nu$ are $0.061$, $0.090$, $0.071$, and $0.095$ eV for $\Lambda$CDM, CPL, PL, and MPL, respectively, with PL giving the tightest bound among the dynamical models. For DESY5 and Union3, CPL allows the largest neutrino mass, while PL again yields the tightest bound. These results demonstrate the sensitivity of neutrino mass constraints to the assumed dark energy parametrization. All three dynamical models improve the minimum $\chi^2$ relative to $\Lambda$CDM, but the Bayesian evidence does not consistently favour them. For Pantheon+, $\Delta\ln\mathcal{Z}=-2.75$, $-2.66$, and $-2.80$ for CPL, PL, and MPL, respectively, favouring $\Lambda$CDM. For DESY5, the values ($0.57$, $0.40$, and $0.38$) indicate inconclusive evidence, with a very small numerical preference for dynamical dark energy. For Union3, the values ($-0.544$, $-1.694$, and $-0.684$) favour $\Lambda$CDM, with inconclusive evidence for CPL and MPL and weak evidence for PL. These results demonstrate that neutrino mass constraints depend on the assumed dark energy parametrization and that improved bestfit $\chi^2$ values do not necessarily translate into Bayesian evidence favouring dynamical dark energy.

</details>

## Galaxies

### [Dual AGNs from Supermassive Black Hole Pairs in Horizon Run 5](https://arxiv.org/abs/2612.15611)
*Juhan Kim, Jihye Shin, Jaehyun Lee et al.* · `astro-ph.GA` · arXiv:2612.15611v1 · relevance 0.16

- **In one sentence**: Using the Horizon Run 5 cosmological hydrodynamic simulation, the authors measure the demographics of supermassive black hole pairs and dual AGNs, including number densities, a peak redshift, merger-timescale fractions, and a descriptive excess of later binary captures that is not robust to host matching.
- **In plain words**: This paper studies pairs of giant black holes that sit at the centres of galaxies and are actively feeding, so they shine as quasars or AGN ("dual AGN" when two such pairs are close together). Using a large computer simulation of the universe, the authors count how many such pairs form over cosmic time, and how often the two host galaxies merge. They also find that some pairs seem to be followed by a black hole "capture" more often than single-AGN systems, but the authors say this difference is not robust and does not show that simultaneous activity speeds up the black holes' inspiral.
- **Why it matters**: Dual AGNs are one observable way to trace black holes that will later merge, which matters for gravitational-wave astronomy and for how galaxies grow. The paper is a simulation study, so its predictions would need to be compared with real observations; the authors themselves caution that their "primary" black hole is an assigned guess, not an identified partner.
- **Background needed**: - Supermassive black hole (SMBH): a black hole of millions to billions of solar masses, usually at a galaxy's centre.
- Active galactic nucleus (AGN): a SMBH actively pulling in gas, which makes it very bright.
- Dual AGN: two AGN close enough together to be seen as a pair, typically kiloparsecs apart (a parsec is about 3.26 light-years).
- Cosmological hydrodynamic simulation: a computer model of gas, dark matter and stars evolving over cosmic time.
- Redshift (z): a measure of how far back in time we look; larger z means an earlier epoch. z of about 3 is roughly 11 billion years ago.
- Sink particle: a simulation device that stands in for a black hole and absorbs nearby gas.
- Binary capture and coalescence: capture is when two black holes become gravitationally bound; coalescence is when they finally merge.
- Control sample: a comparison group of single-AGN systems used to check whether pairs differ from non-pairs. · level: research-level

<details><summary>Original abstract</summary>

We present the demographics of supermassive black hole (SMBH) pairs and dual active galactic nuclei (AGNs) in Horizon Run 5 (HR5), a cosmological hydrodynamic simulation with a gigaparsec-scale volume and kiloparsec resolution. During the run, HR5 removes 789,115 SMBH sink particles from close pairs. The recovered sink-particle histories resolve 73 percent of the removals between consecutive outputs. For each resolved removal we assign a primary, the surviving SMBH most likely to have swallowed the removed SMBH, and call the resulting event a possible binary capture. The histories identify neither the actual partner nor any subsequent physical coalescence. Most removed SMBHs remain near the seed mass and dominate the measured rate of possible binary captures. Across the 17 outputs with AGN catalogues, we select 12,620 active pairs with three-dimensional separations from 0.5 to 30 pkpc inside the uncontaminated high-resolution region. Among them, 11,617 reside in two distinct galaxies. At $z=2.848$ the distinct-host pairs have a number density of $(1.45 \pm 0.12) \times 10^{-4}$ cMpc$^{-3}$. A Madau-Dickinson double power law fitted to the measured densities peaks at $z=2.97^{+0.23}_{-0.88}$. Using the control sample of single-AGN systems, we find that the fraction of dual-AGN systems whose two host galaxies merge within 0.5 Gyr agrees with the single-AGN fraction at $z=3.394$ and $z=1.499$. When the matching uses only the SMBH properties, dual AGN candidates undergo later binary captures more frequently than single-AGN pairs. The excess is not robust: it survives the FABLE mass selection and the matching of host properties separately but disappears when both are applied. The assigned primary is not a directly identified partner. We therefore treat the excess as a descriptive difference rather than as evidence for orbital decay accelerated by simultaneous activity.

</details>

### [Stellar streams as a way to classify the tiniest satellites of the Milky Way](https://arxiv.org/abs/2612.17222)
*Ze'ev Vladimir, Andrey Kravtsov, Neal Dalal* · `astro-ph.GA` · arXiv:2612.17222v1 · relevance 0.15

- **In one sentence**: N-body simulations test whether the faint Milky Way satellite UNIONS1/Ursa Major III could be a star cluster that once had a stellar stream, and how stellar and orbital modelling choices change the initial mass it would need to survive to the present.
- **In plain words**: The paper asks whether a very faint object near our galaxy, called UNIONS1 or Ursa Major III, is a star cluster or a tiny dwarf galaxy. The authors simulated it as a cluster that loses stars over time and tracks the trail of stars it leaves behind. They found it would need a starting mass of roughly 2,600 to 34,000 times the mass of the Sun to last until today, and that most of that mass would now sit in a stream of stars along its orbit.
- **Why it matters**: The text says that telling clusters apart from galaxies for these tiny satellites has been hard, and it proposes that the predicted stream could serve as a test. Whether this works depends on future observations of the stream, which the text does not report.
- **Background needed**: - Satellites: small star systems orbiting the Milky Way; some are clusters (compact groups of stars) and others are dwarf galaxies (larger, with more dark matter).
- N-body simulation: a computer model that follows many gravitating bodies (here, stars) over time.
- Stellar stream: a long trail of stars pulled off a cluster as it orbits and loses members.
- Initial mass: the cluster's mass at birth; the paper asks how much it must have started with.
- Massive remnants: dead, heavy stars such as neutron stars or black holes; they speed up mass loss by kicking stars out.
- Binary fraction: the share of stars that come in pairs, which affects how fast a cluster loses stars.
- Large Magellanic Cloud: a satellite galaxy of the Milky Way whose gravity is included in some models. · level: research-level

<details><summary>Original abstract</summary>

Compelling classification of the tiniest satellites of the Milky Way, such as the UNIONS1/Ursa Major III (U1/UMaIII) system, has proved to be elusive so far. We present $N$-body simulations of the U1/UMaIII as a star cluster, exploring the impact of stellar and orbit model choices on its required initial mass and evolution. We find that to survive until the present, the cluster must have started with the mass of $\approx 2.6\times10^3-3.4\times10^4\,M_\odot$, nearly all of which now resides in a stellar stream along its orbit. The required initial mass is higher in models that retain a larger fraction of massive remnants due to their well-known role in accelerating mass loss. The initial size and binary fraction are also important factors: clusters of smaller size ($r_{\rm h,0}\lesssim 1\,\rm pc$) and higher binary fraction require smaller initial mass due to a smaller number of massive remnants. Evolution of the MW potential and inclusion of the Large Magellanic Cloud reduce the required initial mass by another $\approx 30\%$. Even in the most conservative models, the total stream mass should be $\gtrsim 2600\, M_\odot$ and there should be $\gtrsim 80$ observable stream stars within $\pm 3^\circ$ of the remnant. Detecting the stream of the predicted prominence and mass should provide a way to distinguish between cluster and galaxy interpretations of U1/UMaIII and other tiny stellar satellites orbiting near the Milky Way.

</details>

## Exoplanets and planetary science

### [How Pressure Bump Morphology Dictates Planet Formation Efficiency in Protoplanetary Disks](https://arxiv.org/abs/2612.17332)
*Ramadilen Moodelly, Ralph E. Pudritz, Tommy Chi Ho Lau et al.* · `astro-ph.EP` · arXiv:2612.17332v1 · relevance 0.16

- **In one sentence**: Using DustPy dust-gas evolution coupled to the SyMBAp N-body code, this paper varies the amplitude and width of a Gaussian pressure bump centred at 10 au across a 7x7 grid and two fragmentation Stokes number configurations, finding that the disk's fragmentation Stokes number sets whether planet formation happens in one or several generations and that gap amplitude A mainly controls the largest planet and total first-generation planetary mass.
- **In plain words**: Planets are thought to form from dust collecting in rings within young star disks, where pressure bumps trap particles. This study simulates how the shape of such a bump, meaning how tall and how wide it is, affects how many planetesimals (kilometre-scale building blocks) and planets end up forming. The main finding is that the disk's material properties matter most for whether one wave of planets or several waves form, while bump height matters most for how big the planets get.
- **Why it matters**: It links observed dust rings in disks to the question of how efficiently planets form from them, and suggests bump strength may be a more useful predictor than bump width. The text describes simulation results only, so how well these models match real observed disks is not something it establishes.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Pressure bump: a local high-pressure zone in the gas that traps dust drifting inward, like sediment collecting behind a dam.
- ALMA: a radio telescope array that images dust rings in these disks.
- Planetesimal: a kilometre-sized solid body, the building block of planets.
- N-body integrator: software that tracks gravitational interactions among many bodies over time.
- Stokes number: a measure of how strongly a dust grain is coupled to gas; the fragmentation version sets the size at which grains shatter in collisions.
- Gaussian gap: a bell-shaped dip or bump profile, here used to set the initial pressure structure; amplitude sets height, width sets spread.
- Logarithmic pressure gradient: how fast pressure changes with distance, relative to pressure; steeper gradients trap dust more effectively.
- Generation: a round of planet formation; "second generation" means planets formed after the first round had already used up material. · level: research-level

<details><summary>Original abstract</summary>

Pressure bumps in protoplanetary disks are commonly proposed as the locations where ALMA-observed dust rings originate and where the first planetesimals form. We present a planet formation model in which the pressure bump's initial morphology is dictated by a Gaussian gap with amplitude (\(A\)) and width parameter (\(w\)). We explore how these gap parameters affect the resulting distribution of planetesimals and planets formed in the bump. Our simulation framework uses DustPy, a dust and gas evolution code, coupled with SyMBAp, an \(N\)-body integrator, with the initial Gaussian gap centred at 10~au. Our simulations span a $7\times7$ parameter grid ($A$, $w$) under two disk configurations characterised by two values of the fragmentation Stokes number ($\mathrm{St}_{\mathrm{frag}} \propto v_{\mathrm{frag}}^2/\alpha$) that result in planetesimal formation within 1 Myr. Independent of gap geometry, the disk's $\mathrm{St}_{\mathrm{frag}}$ determines whether planet formation proceeds in one generation or several: the higher-\(\mathrm{St}_{\mathrm{frag}}\) configuration imposes a minimum amplitude threshold below which no planet forms at all, and once massive first-generation planets form they consume so much material that a second generation emerges in only 7.7\% of runs. On the other hand, the lower-\(\mathrm{St}_{\mathrm{frag}}\) configuration more readily permits sequential formation across two generations (32.7\% of runs). Within both configurations, we find that \(A\) is the primary factor governing both the mass of the single largest planet and the total planetary mass assembled within the first generation, and that the maximum logarithmic pressure gradient \(G_{\mathrm{max}}\), which combines \(A\) and \(w\), performs comparably well. On the other hand, \(w\) alone plays a secondary role, postponing the onset of planetesimal formation.

</details>

### [Gaia Data Release 4: The Exoplanet Candidate Catalogue](https://arxiv.org/abs/2612.15775)
*Gaia Collaboration, A. Sozzetti, M. Pinamonti et al.* · `astro-ph.EP` · arXiv:2612.15775v1 · relevance 0.11

- **In one sentence**: This paper presents the Gaia DR4 exoplanet candidate catalogue, built from 66 months of Gaia data, combining astrometric, spectroscopic and photometric (transit) detections, with statistical checks, comparisons to external data, and a few newly confirmed planets (Gaia-7b to Gaia-14b).
- **In plain words**: The European Gaia space telescope measures tiny wobbles in the positions of stars as they move across the sky. Those wobbles can reveal orbiting planets. This paper describes a large list of about 8,200 possible planets found this way, plus about 1,000 transit candidates (planets seen crossing in front of their stars), and checks how reliable the list is.
- **Why it matters**: Gaia's position measurements have long been expected to add a lot to our census of planets, especially giant planets far from their stars, so a catalogue of this size is useful for planet statistics. The text does not say how these candidates will change current planet-formation theories, and many entries are candidates rather than confirmed planets.
- **Background needed**: - Astrometry: measuring precise star positions over time; a planet makes its star wobble.
- Spectroscopic candidates: detected through the star's velocity shifts (radial velocity).
- Transit: a dip in starlight when a planet passes in front of its star.
- Candidate vs. confirmed: a candidate is a signal that still needs independent follow-up to be confirmed.
- Jupiter mass (M_J): the unit used for planet masses; the catalogue uses a cutoff of under 30 Jupiter masses.
- Exoplanet probability: a statistical estimate of how likely a companion is to be a planet rather than a small star or brown dwarf.
- Occurrence rate: the fraction of stars that host a given type of planet. · level: research-level

<details><summary>Original abstract</summary>

Exoplanetary science has long been awaiting for key contributions to exoplanet demographics from high-precision astrometry with the Gaia mission. Leveraging 66 months of Gaia data utilized to produce the Data Release 4 (DR4) archive, we present a large catalogue of candidate exoplanets and illustrate some aspects of its impact in the field based on investigations of its information content, quality, and limitations aimed at demonstrating the planet discovery potential achieved by Gaia within the DR4 boundaries. We selected candidates detected by Gaia astrometry, spectroscopy and photometry using a combination of criteria, which include mass thresholds ($< 30$ $M_J$), statistical measures of the confidence of a companion being in the planetary regime, period searches, and visual inspection. The catalogue of astrometric candidates contains $\sim8\,200$ entries, including $\sim500$ in multiple systems and $\sim100$ known exoplanets. Of these, $\sim3\,600$ have mass $< 13$ $M_J$, and $\sim2\,800$ candidates are classified as high-confidence detections (exoplanet probability $>50\%$). About 40 new short-period spectroscopic candidates are selected. The sample of transit candidates amounts to $\sim1\,000$, approximately one third of which are new detections. We discuss the basic statistical properties of the candidates, including benchmark statements on planetary parameters distributions and correlations with stellar properties. We further demonstrate Gaia performance by comparison with external data and catalogues, producing a small sample of new confirmed exoplanets (Gaia-7b through Gaia-14b). Finally, we provide examples of the future scientific exploitation of the catalogue, with a special focus on candidates around the nearest stars, young stars, binaries, white dwarfs, ultra-cool dwarfs, as well as a representative exercise of giant planet occurrence rate calculation within 100 pc.

</details>

## High-energy astrophysics

### [Off by a mile? Identifying lensed gravitational waves from binary black holes in supermassive black hole disks by redshift mismatch](https://arxiv.org/abs/2612.16611)
*Laura Uronen, Justin Janquart, Otto Hannuksela* · `astro-ph.HE` · arXiv:2612.16611v1 · relevance 0.21

- **In one sentence**: The paper proposes using the redshift of lensed gravitational-wave events localised to galactic centres to tell whether a binary black hole formed inside a supermassive black hole's accretion disk (a migration trap) or elsewhere, without relying on population synthesis models.
- **In plain words**: Gravitational waves are ripples in space produced when black holes merge, and some of them may be bent by a massive object on the way to us, like a lens. This paper asks whether, when such a merger can be traced to the centre of its host galaxy, its measured distance can reveal that the two black holes formed in the disk around the galaxy's central supermassive black hole. The authors argue that the strong gravity near that central black hole shifts the signal's apparent redshift, and that this shift can be used to separate this formation route from others.
- **Why it matters**: Knowing where merging black holes form is a long-standing question in gravitational-wave astronomy, and this offers a route that does not depend on uncertain population models. The text does not show observed events or quantitative confidence levels, so its practical reach is still a prediction that depends on future detectors.
- **Background needed**: - Gravitational waves: ripples in spacetime emitted when massive objects such as black holes merge.
- Gravitational lensing: a massive object between us and a source can bend and magnify light or gravitational waves, sometimes producing multiple images.
- Redshift: stretching of a signal to longer wavelengths, caused by motion or by strong gravity; here both relativistic and gravitational effects near a black hole matter.
- Supermassive black hole disk: a gas-rich disk around the central black hole of a galaxy, where binaries can form and migrate.
- Migration trap: a location in such a disk where orbiting objects stall and can merge.
- Population synthesis: computer simulations that predict how many binaries form through each channel; the paper aims to avoid depending on these.
- Luminosity distance: the distance inferred from a signal's brightness, which in gravitational waves is tied to its redshift. · level: research-level

<details><summary>Original abstract</summary>

Localisation of lensed gravitational waves with multi-messenger lens reconstruction can identify binary black holes formed at the centres of their host galaxies. We show that for a gravitational wave event localised to the centre of their host galaxies, we can identify binaries formed in supermassive black hole disks using the relativistic and gravitational redshift caused by proximity to the central black hole. Thus for lensed binary black holes localised to galactic centres, the luminosity distance information of a gravitational-wave event can determine the formation channel of binaries formed in migration traps up to $r \sim O(100)R_S$ independently of population synthesis models. Next-generation detectors will allow us to identify lensed binary black hole mergers close to central supermassive black holes, and thus disentangle formation channels through direct localisation.

</details>

### [Gravitational-Wave Signatures of Cosmic Strings Falling into Black Holes](https://arxiv.org/abs/2612.16390)
*Ishan Swamy, Deobrat Singh* · `hep-th` · arXiv:2612.16390v1 · relevance 0.19

- **In one sentence**: The paper models a cosmic string as a perturbation on a non-rotating black hole spacetime and estimates the gravitational-wave signal produced when such a string falls into a stellar-mass black hole, including polarization behavior for equatorial motion.
- **In plain words**: Cosmic strings are hypothetical thin, line-like flaws in space that might have formed in the early universe, and nobody has seen one yet. This paper asks whether a string falling into a black hole would make ripples in spacetime (gravitational waves) that today's detectors could pick up. The authors report that, for some representative stellar-mass black holes, the predicted signal is strong enough to be detectable, with a signal-to-noise ratio above 8.
- **Why it matters**: If cosmic strings exist, gravitational-wave detectors offer one way to look for them, and this paper suggests black hole and string encounters as a new channel to check. The text does not show how sensitive the result is to its assumptions, so its significance for actual searches remains to be tested.
- **Background needed**: - Cosmic strings: hypothetical one-dimensional defects (like cracks) that could have formed in the early universe.
- Black hole spacetime: the curved geometry of space and time around a black hole, here treated as non-rotating.
- Gravitational waves: ripples in spacetime produced by accelerating masses, detected by instruments such as LIGO and Virgo.
- Signal-to-noise ratio: how strong a signal is relative to background noise; values above about 8 are commonly treated as a detection threshold in gravitational-wave searches.
- Polarization: the two independent shape patterns a gravitational wave can have, called "plus" and "cross."
- Equatorial plane: the flat slice through the black hole's middle, used here to restrict the string's motion.
- Tension: the string's energy per unit length, a key parameter of cosmic strings. · level: research-level

<details><summary>Original abstract</summary>

Cosmic strings --- hypothetical one-dimensional topological defects formed in the early universe --- are yet to be observed, with multiple detection methods such as particle radiation, gravitational waves and lensing being proposed. Here we present a novel framework to search for cosmic strings by modelling them as perturbations within non-rotating black hole spacetime, focusing on their imprint on the resulting gravitational wave emission. We demonstrate that strings falling into stellar mass black holes can produce signals within the sensitivity range of current detectors, with signal-to-noise ratio exceeding 8 for certain representative black holes. For motion confined to the equatorial plane, we find that the cross polarization vanishes, while the plus polarization carries a characteristic dependence on the string tension and the black hole mass and distance. Our results establish black hole-cosmic string interactions as a potential new channel for probing cosmic strings through gravitational-wave observations.

</details>

## Stars and the Sun

### [Three-dimensional hydrodynamical simulations of an eccentric main-sequence star merger: implications for blue straggler formation](https://arxiv.org/abs/2612.17161)
*Jing-Qi Chen, Chen Wang, Taeho Ryu et al.* · `astro-ph.SR` · arXiv:2612.17161v1 · relevance 0.11

- **In one sentence**: A 3D smoothed-particle hydrodynamics simulation (Gadget-4) of a 2 + 1 solar-mass main-sequence binary on an eccentric (e = 0.75) orbit, tracking its coalescence and the structure and rotation of the resulting remnant as a possible blue straggler progenitor.
- **In plain words**: Blue stragglers are stars that look younger and hotter than their neighbours in a star cluster, so they are thought to be made by stars merging or swapping mass. This paper simulates two ordinary Sun-like stars, of 2 and 1 solar masses, that orbit each other closely and collide on their first close approach. It finds the merged star is flattened like a pancake, spins unevenly, and loses only a small amount of mass during the merger.
- **Why it matters**: Blue stragglers are abundant in some intermediate-age open clusters, and this study offers one concrete merger route to them and describes the merged star's initial shape and spin, which later evolution models could use. The text does not show how well this route accounts for the observed population, so its wider significance is still open.
- **Background needed**: - Main-sequence star: a star fusing hydrogen into helium in its core, like the Sun.
- Star cluster and main-sequence turnoff: stars in a cluster of one age all lie on a common sequence; the bright end where stars are just starting to evolve off it is the turnoff.
- Blue straggler: a star that sits above and bluer than that turnoff, so it appears younger than the cluster's age; usually explained by merger or mass transfer.
- Eccentric orbit: an elongated orbit; here e = 0.75 means the stars pass very close at closest approach.
- Smoothed particle hydrodynamics (SPH): a simulation method that represents gas as moving particles to model fluid flow.
- Angular momentum and Keplerian velocity: spin, and the speed a particle would need to orbit at its radius under gravity alone; spinning below this means the material is not flung off.
- Mass loss fraction: the share of the original mass that is ejected; the paper gives a modest dynamical loss and an upper estimate if rotational energy unbinds more. · level: research-level

<details><summary>Original abstract</summary>

Blue straggler stars (BSSs) are found above the main-sequence turnoff (MSTO) of star clusters and are thought to form through mass transfer, stellar mergers, or collisions. Recent Gaia surveys show BSSs are abundant in intermediate-age open clusters with MSTO masses of 1.7 to 2.2 M_sun. Mergers of MS stars on eccentric orbits offer a possible pathway to BSSs formation, but the associated mass loss, angular-momentum redistribution, and remnant structure remain poorly understood. We carry out three dimensional (3D) smoothed particle hydrodynamics (SPH) simulations with the Gadget-4 code of the dynamical coalescence of a 2 M_sun and a 1 M_sun MS binary. The binary is initialized on a bound eccentric orbit (e = 0.75), leading to deep contact and coalescence during the first periastron passage. The merger remnant is strongly oblate and differentially rotating. It contains \sim 72% of its angular momentum contained within a cylindrical radius of 3 R_sun, and its angular velocity remains below about 60% of the local Keplerian value. The dynamical mass loss is modest (\sim 0.037 M_sun, or 1.2% of the initial binary mass). If the full rotational energy adopted in our spin down estimate goes into unbinding material, the total mass loss could reach \sim 8.4%. Our results explore a possible pathway to BSS formation through the dynamical coalescence of an eccentric MS binary and the immediate structural and rotational properties of a potential BSS progenitor.

</details>

### [How Low Can You Go? Gaia Black Hole Companions Constrain the Binary Mass Ratio Distribution for Extremely Low Values of q](https://arxiv.org/abs/2612.16140)
*D. M. Rowan, Serat M. Saad, K. Z. Stanek et al.* · `astro-ph.GA` · arXiv:2612.16140v1 · relevance 0.10

- **In one sentence**: Using 21 black hole binaries found by Gaia DR4, the paper infers the initial mass ratio distribution of massive binaries at very low companion-to-progenitor mass ratios (q about 0.01 to 0.1), fitting a power law while modeling Gaia's selection effects with mock catalogs.
- **In plain words**: Massive stars often come in pairs, and the ratio of the partner's mass to the original star's mass shows how such pairs formed. This paper uses newly discovered Gaia black hole systems, whose black holes are assumed to come from helium cores of their progenitor stars, to estimate that ratio at values far lower than earlier studies of O-type stars could reach. The authors find that a flat pattern (every ratio equally likely) would predict too many heavy companions, while a steeply falling pattern fits better if stars formed at a constant rate; if the population is instead mostly older than about 8 billion years, a flat pattern becomes consistent.
- **Why it matters**: It extends measurements of how binary partners are distributed into a range that was previously hard to observe, which bears on how black hole binaries form and survive. The authors also note that counting black holes paired with white dwarfs could tell the two competing scenarios apart; the text does not show whether that test has been carried out.
- **Background needed**: - Binary star: two stars orbiting each other; their mass ratio is the partner's mass divided by the primary's mass.
- Initial mass ratio: the ratio at birth, before the more massive star evolved and possibly exchanged mass.
- Black hole progenitor: the massive star that collapsed to form the black hole; here its mass is inferred from the helium core left after its outer layers were lost.
- Power-law distribution: a pattern where the chance of a value scales as a power of that value; the exponent gamma sets whether low or high values are favored (gamma = 0 is flat).
- Gaia: a European space telescope measuring precise star positions and motions; its data reveal companions through wobble, and selection effects must be modeled to avoid bias.
- Star formation history: how the rate of star birth changed over cosmic time, here modeled as constant or exponentially declining.
- White dwarf: the dense remnant of a low-mass star.
- Au-scale orbit: an orbit roughly the size of the Earth–Sun distance, scaled to astronomical units. · level: research-level

<details><summary>Original abstract</summary>

The black holes (BHs) discovered in Gaia DR4 allow us to constrain the mass ratio distribution of massive binaries in a regime that was previously inaccessible to observations. Assuming that observed BH masses are set by the helium core masses of their progenitors, we construct the initial mass ratios $q$, the companion mass divided by the initial mass of the BH progenitor, for 21 of the Gaia BH binaries. These mass ratios lie between $q \approx 0.01$ and $0.1$, below the range where the distribution has been measured for O-stars. We fit a power-law distribution, $p(q) \propto q^{\gamma}$, after modeling the Gaia selection function with mock astrometric catalogs of analogs of each system. For a constant star formation rate, we find that a flat distribution ($\gamma = 0$) predicts too many companions more massive than the Sun, and the sample favors $\gamma=-1.46^{+0.42}_{-0.40}$. In this case, reconciling a flat initial mass ratio distribution with the observations would require a binary evolution mechanism where binaries with low-mass companions preferentially survive as star+BH binaries in au-scale orbits. If we instead jointly fit an exponential star formation history and $\gamma$, we find the Gaia BH sample prefers a population that is mostly older than $\sim8$ Gyr with a slope of $\gamma=+0.9^{+1.2}_{-1.1}$, consistent with a flat distribution. The number of BHs with white dwarf (WD) companions can distinguish these two cases: an old population with a flat mass ratio distribution predicts about four times more WD+BH binaries for each star+BH binary than the fit with a constant star formation rate.

</details>

## Chemical physics

### [When the Code Writes Itself: AI Agents Are Reshaping the Development of Complex Software in Quantum Chemistry](https://arxiv.org/abs/2612.15591)
*Kalman Szenes, Markus Reiher* · `physics.chem-ph` · arXiv:2612.15591v1 · relevance 0.15

- **In one sentence**: The paper reports VibeMaquis, a spin-adapted, GPU-accelerated DMRG quantum chemistry program that the authors say was written entirely by AI agents under domain-expert guidance, and benchmarks it against other open-source multi-GPU DMRG codes and a 1024-core CPU code.
- **In plain words**: Researchers built a specialized program for simulating the electrons in molecules, and they say AI coding agents wrote essentially all of its code, with a human expert steering the work. The authors report it was built in a few months, a job they say usually takes years. On their test molecules, run on one computer node with four graphics processors, they report it is several times faster than other open-source multi-GPU programs of this kind and more than ten times faster than a CPU-based alternative using 1024 cores.
- **Why it matters**: It is a concrete, measured case of AI agents producing a large piece of scientific software, which bears on how research code may be written and how scientists are trained. The speed comparisons are reported by the authors on standard benchmarks; the text does not show how broadly they hold across other problems or how the code's accuracy was checked in detail.
- **Background needed**: - Quantum chemistry: computing how electrons arrange themselves in molecules, which determines chemical properties.
- DMRG (density matrix renormalization group): a numerical method for handling strongly correlated electrons, where many electrons interact strongly and simple methods struggle.
- Spin-adapted: the code respects the spin (a quantum property of electrons) symmetry, which reduces computational work.
- GPU: a graphics processor used for highly parallel numerical computing; GH200 is a specific NVIDIA chip model.
- Open-source: source code is publicly available for others to read and reuse.
- Benchmark: a standard test problem used to compare programs' speed.
- AI agents: software systems that carry out multi-step coding tasks with limited step-by-step human instruction. · level: research-level

<details><summary>Original abstract</summary>

Autonomous artificial intelligence (AI) agents are rapidly changing how scientific research and software are produced. We present VibeMaquis, an open-source, spin-adapted, and GPU-accelerated density matrix renormalization group (DMRG) program for quantum chemistry written entirely by AI agents. Guided by domain expertise with comparatively little effort, the agents built the package from scratch in a few months, a task that has traditionally required years of dedicated development. In our measurements on standard benchmark systems, executed on a single node with four GH200 GPUs, VibeMaquis is several times faster than other open-source multi-GPU DMRG programs and more than an order of magnitude faster than the a CPU alternative executed on 1024 cores. Finally, we discuss what this new mode of software development, prompted by a domain expert and facilitated by AI agents, implies for the future quantum chemical software development and the training of domain experts.

</details>

### [Learning Transition States and Reaction Barriers Efficiently through Uncertainty-Driven Dynamics with Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.15586)
*Moin Uddin Maruf, Sungmin Kim, Zeeshan Ahmad* · `physics.chem-ph` · arXiv:2612.15586v1 · relevance 0.14

- **In one sentence**: The paper introduces uncertainty-driven dynamics with active learning (UDD-AL), which biases molecular dynamics toward structures where an ensemble of machine-learning interatomic potentials disagrees, to efficiently generate training data for transition states and reaction barriers, tested on Li+ migration in Li3OCl and benzotriazole deprotonation on Cu(111).</one_liner>
<parameter name="plain">Machine-learned models that stand in for expensive quantum calculations of atomic forces tend to get the energy wrong for the distorted, bond-breaking arrangements that sit at the peak of a chemical reaction. This paper proposes steering simulations toward the atomic arrangements where several such models disagree, so the training data covers those peaks. On a lithium-ion conductor the method reduced the barrier error from 53.8% to 2.6% relative to density functional theory, and on a surface reaction it reproduced the barrier to within 0.05 eV when the simulations were started from interpolated reactant-to-product structures.</plain>
<why>Reaction barriers set how fast chemical processes run, so cheaper and more accurate models of them matter for battery materials and surface catalysis. The text reports gains in data efficiency on two specific systems; whether the approach generalizes to other reactions is not shown here.</why>
<background>
- Potential energy surface (PES): how a system's energy changes with atomic positions; reactions proceed over its saddle points.
- Transition state: the highest-energy configuration along the lowest-energy path between reactant and product; the barrier is the energy needed to reach it.
- Machine learning interatomic potential (MLIP): a fitted model that predicts atomic energies and forces much faster than quantum calculations.
- Ab initio molecular dynamics (AIMD): simulating atomic motion with forces computed from quantum mechanics; accurate but costly.
- Ensemble disagreement: training several models and using their spread in predictions as a signal of where the model is unreliable.
- Active learning: iteratively choosing new training data where the model is weakest.
- Farthest point sampling: selecting structures that are spread out from one another so the training set is diverse.
- Density functional theory (DFT): a common quantum-mechanical method used as the reference for energies.
</background>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

Transition states and reaction barriers govern the rates of chemical transformations, yet they remain among the most difficult features of the potential energy surface (PES) for machine learning interatomic potentials (MLIPs) to reproduce. Trained mostly on near-equilibrium configurations, MLIPs tend to underestimate the energies of the distorted, bond-breaking and bond-forming structures that control reactivity. Here, we show that uncertainty-driven dynamics with active learning (UDD-AL), which biases molecular dynamics toward configurations on which an ensemble of MLIPs disagrees, efficiently generates the data needed to describe transition states. For Li$^+$ migration in the solid electrolyte Li$_3$OCl, MLIPs trained on ab initio molecular dynamics (AIMD) data underestimate the migration barrier unless trained at 700 K, whereas UDD-AL samples the relevant configurations even at 300 K, reducing the barrier error relative to density functional theory from 53.8% to 2.6% and improving the transition-state geometry. Selecting uncertain structures that are also diverse, through farthest point sampling, further reduces the number of active learning iterations required. For the deprotonation of benzotriazole (BTAH) on Cu(111), which couples proton transfer with Cu-N bond formation and molecular reorientation, the uncertainty bias alone is insufficient, but seeding the biased dynamics from images interpolated between reactant and product reproduces the barrier to within 0.05 eV with fewer training structures and iterations. The improved PES also yields MD trajectories that track AIMD more closely. These results show that UDD-AL mitigates the systematic softening of MLIPs and offers a data-efficient route to modeling reaction pathways and the PES away from equilibrium.

</details>

## Materials science

### [Alloy Engineering of Chiral-Anomaly Transport Signatures into a Group-IV Semiconductor](https://arxiv.org/abs/2612.16474)
*Michael D. Randle, Omar Concepci\'on, Patrick Zellekens et al.* · `cond-mat.mes-hall` · arXiv:2612.16474v1 · relevance 0.11

- **In one sentence**: Dilute carbon alloying of GeSn films produces negative longitudinal magnetoresistance and a planar Hall effect whose field, angle, temperature and composition dependence match chiral-anomaly transport reported in topological materials, though the paper does not establish the underlying topological band structure.
- **In plain words**: Chip-compatible semiconductors normally do not show the electrical signatures that appear in exotic "topological" metals and semimetals, which are hard to make and process. This paper reports that adding a small amount of carbon to germanium-tin films gives these signatures: the electrical resistance drops when a magnetic field is aligned with the current, and a related sideways voltage appears. The authors say these responses follow the same pattern seen in known topological materials.
- **Why it matters**: If confirmed, this would suggest a route to chiral-anomaly effects in a material compatible with the silicon-style CMOS manufacturing used in computing, which could matter for future electronics. The text itself says the microscopic theory is not yet worked out and the global topology of the material is unexplored, so the link to practical devices remains speculative.
- **Background needed**: - CMOS: the standard silicon-based chip manufacturing process.
- Chiral anomaly: a quantum effect in certain materials where electrons of opposite "handedness" transfer under parallel electric and magnetic fields, lowering electrical resistance.
- Negative longitudinal magnetoresistance: resistance falling when the magnetic field runs parallel to the current; a hallmark of the chiral anomaly.
- Planar Hall effect: a sideways voltage that depends on the angle between the magnetic field and current within a flat film.
- Topological materials: solids whose electron band structure has protected features that give unusual transport.
- GeSn: germanium-tin alloy, a group-IV semiconductor; carbon is added here in small (dilute) amounts.
- Only the abstract-level text was provided; no device details, data values or error analyses were available. · level: research-level

<details><summary>Original abstract</summary>

Integration of chiral transport phenomena into the CMOS platform underlying modern computation has the potential to transform information processing. However, transport signatures associated with the chiral-anomaly have remained confined largely to low-symmetry, difficult to process materials and have been essentially unexplored in conventional CMOS-compatible semiconductors. Here we show that dilute carbon alloying drives the group-IV semiconductor germanium-tin (GeSn) into a distinct magnetotransport regime. Carbon-alloyed GeSn (CGeSn) films exhibit pronounced negative longitudinal magnetoresistance together with a robust planar Hall effect. The magnetic field, angular, temperature, and composition dependence of these responses follow the transport phenomenology of the chiral-anomaly and closely mirror that reported for established topological materials. Remarkably, these signatures emerge in a material whose global topological electronic structure is as of yet unexplored, revealing an unexpected transport regime beyond current theoretical descriptions of GeSn based alloys. The systematic evolution of this behavior with carbon incorporation demonstrates that material design approaches focused on dilute alloy engineering provide a powerful route to realizing chiral-anomaly transport signatures in conventional semiconductors. These results establish CGeSn as a CMOS-compatible platform for exploring emergent chiral transport phenomena and motivate the development of a microscopic theory capable of explaining their origin.

</details>

### [Large electrostrain ~ 1% in thin polycrystalline BaTiO3 piezoceramic without defect dipoles](https://arxiv.org/abs/2612.16008)
*Getaw Abebe Tina, Gobinda Das Adhikary, Rajeev Ranjan* · `cond-mat.mtrl-sci` · arXiv:2612.16008v1 · relevance 0.10

- **In one sentence**: Thin polycrystalline BaTiO3 ceramics reach about 1% electrostrain without defect dipoles, with the effect attributed to reduced intergranular clamping at small thickness and a deterministic role for oxygen vacancies.
- **In plain words**: Some materials change shape slightly when an electric field is applied, and this is useful for tiny precise actuators. Recent reports claimed that lead-free ceramics can reach about 1% shape change only when chemical tweaks create certain charged defect pairs. This paper uses classic lead-free barium titanate as a test case and reports that about 1% shape change can occur without those defect pairs, when the ceramic is made thin enough.
- **Why it matters**: Lead-free alternatives to lead-based actuator materials are of practical interest, and the paper offers a design route (thickness and oxygen-vacancy control) for miniaturized multiaxial sensors and actuators. Its broader significance depends on whether the thickness-driven effect holds up across other materials and devices, which the text alone does not establish.
- **Background needed**: - Electrostrain: the strain (fractional change in size or shape) produced by an applied electric field.
- Ferroelectric: a material with a spontaneous electric polarization that can be flipped or reoriented by a field; switching domains (regions with uniform polarization) changes shape.
- Polycrystalline ceramic: many small randomly oriented crystal grains; neighboring grains constrain each other (intergranular clamping).
- Barium titanate (BaTiO3): a classic lead-free ferroelectric oxide.
- Defect dipoles: pairs of charged point defects in the crystal that align with the field and are thought to boost strain.
- Oxygen vacancies: missing oxygen atoms that form during high-temperature processing.
- Thin-film/thickness effect: thinner samples have grains less confined in three directions, so they can switch more freely. · level: research-level

<details><summary>Original abstract</summary>

Ferroelectric materials exhibit electric field driven electric field driven phase change and/or reorientation of the ferroelectric-ferroelastic domains. The strain developed in this process makes them useful in the design of compact and energy efficient precision actuators. Recently claims have been made that certain types of chemical modifications which create defect dipoles in Pb-free oxide ferroelectrics can enable them exhibit very large electrostrain ~1% or higher. Using the classical Pb-free BaTiO3 as a model example, we demonstrate here that such large electrostrain can be achieved even without defect dipoles. We show that large electrostrain of ~1% or higher is rather enabled when the thickness is reduced to such an extent that a large fraction of the grains becomes less triaxially constrained and increase their domain switching capability. We also show that the often-ignored oxygen vacancies, formed inevitably during high temperature synthesis of such oxides, play a deterministic role in influencing the electrodeformation behaviour in such a thickness regime. Our results confirm that large electrostrain in Pb-free polycrystalline piezoceramics is primarily caused by the decrease in the intergranular clamping in small thickness regime and is not driven by defect dipoles (created deliberately through chemical modifications or formed unintentionally due to escape of lattice oxygen during the synthesis process). The understanding developed here regarding the control of the electrodeformation behaviour of Pb-free piezoceramics through the control of the thickness and oxygen vacancies can be used for the design and development of miniaturized monolithic multiaxial sensors/actuators

</details>

## Soft matter and polymers

### [Polymer Dynamics in Low-$cis$ Polybutadiene Probed by Diamagnetic Muon Spin Relaxation: Molecular Weight Dependence](https://arxiv.org/abs/2612.16162)
*S. Takeshita, H. Okabe, M. Hiraishi et al.* · `cond-mat.soft` · arXiv:2612.16162v1 · relevance 0.11

- **In one sentence**: Muon spin relaxation measurements of local chain dynamics and packing in amorphous low-cis polybutadiene across its entanglement threshold (Mn 0.45k to 3.3M Da), including Johari-Goldstein-type relaxation modes in shorter chains.
- **In plain words**: This study looks at how the length of rubber-like polymer chains (polybutadiene) affects how their small local parts move and how tightly the chains pack together. The researchers used muons, tiny charged particles implanted in the material, as probes that sense the magnetic surroundings and how they fluctuate. They report that shorter chains show stronger signals consistent with denser local packing, and that the temperature where motion becomes visible shifts upward as chains get shorter.
- **Why it matters**: The text suggests that muon spin relaxation can give microscopic, local information on polymer dynamics that is hard to get otherwise, which may matter for understanding glass transitions in polymers. The text does not show how broadly these findings apply beyond this one polymer, so the wider significance is uncertain.
- **Background needed**: - Polybutadiene: a synthetic rubber; "low-cis" means it is mostly amorphous (no ordered crystal structure).
- Molecular weight (Mn): the average size of the polymer chains; longer chains become entangled, and the paper studies the threshold where this starts.
- Glass transition temperature (Tg): the temperature where a polymer changes from rubbery to glassy and stiff.
- Muon spin relaxation: implanted muons act as tiny magnetic probes; how their spin decays reveals the local magnetic environment and how fast nearby molecular motions fluctuate.
- Johari-Goldstein (JG) process: a secondary, local relaxation motion found in glass-forming materials, distinct from the main structural relaxation.
- Elemental (E) process: a more local motion with a spread of energy barriers, as described in the text.
- Linewidth and fluctuation frequency: measures of how broad the muon signal is and how quickly the surroundings fluctuate. · level: research-level

<details><summary>Original abstract</summary>

The molecular weight ($M_{\rm n}$) dependence of local polymer dynamics and molecular packing in low-$cis$ (amorphous) polybutadiene across the entanglement threshold ($M_{\rm n} = 0.45$k--3.3M Da) was systematically investigated via spin relaxation of diamagnetic muons bonded to the polymer chains. The observed effective linewidth $\Lambda_{\rm eff}(T)$ at the low-temperature limit exhibits a remarkable increase with decreasing $M_{\rm n}$, providing direct microscopic evidence for an increased spatial density of surrounding proton nuclear moments due to the enhanced local packing density in shorter chain systems. With increasing $T$, $\Lambda_{\rm eff}(T)$ exhibits a sharp decrease above $T^*$ due to the molecular motion, where $T^*$ shifts upward from $\approx$100 K to 150 K with decreasing $M_{\rm n}$ (opposite to the glass transition temperature $T_{\rm g}$). Furthermore, the effective fluctuation frequency $\nu_{\rm eff}(T)$ reveals a distinct dichotomy in relaxation modes: while a broad fluctuation mode attributed to the elemental (E) process featuring a distribution of activation energies persists across all molecular weights, highly cooperative multiple modes attributed to the Johari-Goldstein (JG) process emerges predominantly in the shorter-chain regime. These findings demonstrate the unique capability of muon spin relaxation to unravel spatial and temporal correlation of relaxation dynamics in polymers.

</details>

### [SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials](https://arxiv.org/abs/2612.16800)
*Narges Mirdamadi, Paniz Haghighi, Achuth Chandrasekhar et al.* · `cond-mat.soft` · arXiv:2612.16800v1 · relevance 0.07

- **In one sentence**: SOFIA is an LLM-agent framework that turns natural-language objectives into validated Brownian and dissipative particle dynamics simulations in HOOMD-blue, with physics-based checks on results, tested on solvent calibration, colloidal gel formation, invalid requests, and faulty-trajectory diagnosis.
- **In plain words**: Computer simulations of tiny particles suspended in liquids, which help explain how soft materials like gels behave, usually need expert setup and judgment about when the results can be trusted. This paper describes an AI agent that takes a plain-language research goal, builds and runs such simulations on a computing cluster using vetted templates and checks, and then judges whether the output looks physically valid. The authors report that the agent caught all ten faulty simulation runs in a blind test, though it named the exact cause in six of them.
- **Why it matters**: The work matters for anyone hoping to automate simulation workflows, since it reports that the main sources of error were protocol choices such as stopping criteria, run length and system size rather than the code the agent wrote. It may be relevant to computational materials design more broadly, but the text covers only a limited set of tasks and four commercial LLMs, so how far it generalises is unclear.
- **Background needed**: - Particle-based simulation: modelling each particle explicitly to predict bulk material behaviour.
- Brownian dynamics: simulating particles jostled by a surrounding fluid, with random kicks.
- Dissipative particle dynamics (DPD): a coarse-grained simulation method for fluids that conserves momentum.
- Colloidal gel: a network of tiny particles linked together, giving a jelly-like solid, as in paints or foods.
- Coordination number: the average count of neighbours each particle touches; a structural measure.
- Percolation: whether a connected network spans the whole sample.
- Large language model (LLM) agent: an AI system that plans and runs multi-step tasks, here by calling software tools.
- Model Context Protocol (MCP): a standard way for an AI model to connect to external tools and servers.
- Seed-to-seed variation: differences between repeated runs that start from different random numbers. · level: research-level

<details><summary>Original abstract</summary>

Particle-based simulations connect microscopic interactions to the macroscopic behavior of soft materials; however, setting up a physically meaningful simulation and deciding when its results can be trusted still rely heavily on human expertise. Here, we develop SOFIA (SOFt-matter Intelligent Agent), an agentic framework in which a large language model (LLM) agent translates a scientific objective stated in natural language into Brownian dynamics (BD) and dissipative particle dynamics (DPD) workflows in HOOMD-blue, through a Model Context Protocol server that provides validated templates, pre-flight parameter checks, fixed analysis routines, and access to a high-performance computing cluster. We evaluate SOFIA on tasks of increasing complexity: calibrating a DPD solvent against experimental self-diffusion coefficients, forming colloidal gels in implicit and explicit solvent, handling invalid requests, and diagnosing faulty simulations from their trajectories alone. With four commercial LLMs, SOFIA reproduces the coordination number of a converged reference gel within its seed-to-seed variation once a physical stopping criterion replaces a fixed run length, whereas percolation and dynamical observables remain sensitive to run length and system size. In a blind test, SOFIA detected all ten faulted trajectories and identified the exact cause in six; given invalid requests, it caught all seven confidently wrong automated verdicts and never accepted a wrong result. Our results show that the dominant sources of error lie in protocol choices, such as stopping criteria, run length, and system size, rather than in agent-written code, and that physically grounded validation is the key ingredient for autonomous particle-based simulation.

</details>

## AI for chemistry and materials

### [Glutathione Reactivity of Covalent Warheads: Laying the Groundwork for Fault-Tolerant Quantum Computing in Drug Discovery](https://arxiv.org/abs/2612.16840)
*Borna Zandkarimi, Christopher Malbon, Abhishek Mitra et al.* · `physics.chem-ph` · arXiv:2612.16840v1 · relevance 0.29

- **In one sentence**: A quantum-classical workflow benchmarks computed glutathione-reaction barriers of covalent drug warheads against experimental data for 50 compounds, comparing DFT and coupled-cluster methods and estimating logical-qubit needs for fault-tolerant quantum resource estimates.
- **In plain words**: This paper looks at how quickly certain reactive parts of drugs (called "warheads") bond to a natural sulfur-containing molecule in the body, glutathione, which helps cells detoxify. The authors used computer chemistry methods to predict how high the energy barrier to that reaction is, and checked the predictions against lab measurements for 50 compounds. They also estimate how many quantum-computer qubits would be needed to run the hardest part of the calculation.
- **Why it matters**: Predicting how a drug reacts with glutathione matters for judging side effects of covalent drugs, and the paper uses experimental data as a yardstick for future quantum computers. Whether such hardware will actually reach these qubit counts is not established by the text; the claim that targets "may fall within" projected budgets is a projection.
- **Background needed**: - Covalent drugs form a permanent chemical bond with a target protein; a "warhead" is the reactive group doing this.
- Glutathione (GSH) is a common cellular molecule that can react with warheads, so its reactivity is a proxy for off-target effects.
- Activation free energy: the energy barrier a reaction must overcome; lower barriers mean faster reactions.
- DFT (density functional theory) is a standard, cheaper quantum-chemistry method; coupled-cluster (CCSD/CBS) is more accurate but costlier.
- MAE (mean absolute error) is the average size of prediction errors; Spearman correlation measures how well the rankings match.
- Fault-tolerant quantum computing uses error-corrected logical qubits; resource estimates count how many are needed.
- DMRG is a classical method for strongly correlated electrons used here as a reference. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

Fault-tolerant quantum computing (FTQC) could improve molecular electronic-structure predictions, but its near-term value for drug discovery requires experimentally grounded targets. We develop a quantum-classical workflow for predicting glutathione (GSH) reactivity of covalent warheads and benchmark activation free energies against measurements for 50 compounds. Density functional theory (DFT) gives a mean absolute error (MAE) of 6.0 kcal/mol and systematically underestimates reaction barriers. Coupled-cluster singles and doubles with complete-basis-set correction (CCSD/CBS) lowers the MAE to 1.9 kcal/mol and gives a Spearman rank correlation of 0.70. For four diverse warheads, density matrix renormalization group (DMRG) calculations extrapolated to infinite bond dimension reveal coupled-cluster correlation-energy errors of up to 7 kcal/mol. Nevertheless, reactant and transition-state errors largely cancel, keeping barrier errors at or below 0.6 kcal/mol across these cases. Thus, accurate barriers alone do not establish that coupled-cluster correlation energies are accurate, and the extent of cancellation cannot be known in advance. We use these results to define an Additive-Subtractive Composite Reaction-Energy (A-SCORE) workflow that combines full-system coupled-cluster energies, complete-basis-set corrections, active-space corrections, and DFT thermal and entropic contributions. The active-space correction maps to quantum phase estimation. Resource estimates for four transition states span 247-1224 logical qubits, depending on the space-time tradeoff; even the largest active space (84 electrons in 59 orbitals) requires 426 logical qubits at maximum batching, suggesting that all targets may fall within the logical-qubit budgets projected for near-term FTQC hardware. These results establish GSH reactivity as an experimentally validated benchmark for FTQC in drug discovery.

</details>

### [Force-Field-Aligned Equivariant Path Complex Neural Networks for Learning Interatomic Potentials](https://arxiv.org/abs/2612.16752)
*Long Nguyen, Cuong Pham, Kelin Xia et al.* · `cs.LG` · arXiv:2612.16752v1 · relevance 0.28

- **In one sentence**: EPiC is an E(3)-equivariant path complex neural network that builds typed higher-order relations (pairs, angles, torsions, and cross-rank interactions) over molecular configurations to predict energies, forces, and future atomic positions.
- **In plain words**: This paper is about a neural network that learns how molecules hold together and move, which is used to estimate energy and the forces pushing on each atom. Standard models mostly look at pairs of atoms, while this one also explicitly represents groups of three and four atoms that form angles and twists. The authors report that it performs competitively on several molecular benchmarks and on predicting where atoms will be next.</plain>
<parameter name="why">Accurate, fast models of interatomic forces matter for simulating molecules and materials, so better architectures could help that work. The text supports only a claim of competitive performance, not a clear advance over existing methods, so its practical impact is uncertain.</plain>
<parameter name="background">- Interatomic potential / force field: a rule that gives a molecule's energy from atom positions; forces are its gradients.
- Graph neural network: a model that passes messages between connected atoms.
- Topological deep learning: models that use higher-order structures (groups of atoms, not just pairs).
- Path complex: a structure that stores atoms, atom pairs, angle paths (three atoms) and torsion paths (four atoms) as ranked objects.
- E(3)-equivariance: predictions transform correctly under rotation, translation, and reflection of the molecule.
- Conservative forces: forces derived as the gradient of a single energy, so they are physically consistent.
- MD17 / rMD17: standard benchmark datasets of molecular dynamics trajectories.</background>
<parameter name="difficulty">research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Graph neural networks naturally model pairwise interactions but do not explicitly represent the hierarchy of many-body configurations underlying molecular force fields. Topological deep learning provides higher-order computational domains, but molecular path complex models mainly target invariant prediction, while general equivariant frameworks lack force-field-specific path relations. We introduce EPiC, a force-field-aligned E(3)-equivariant path complex architecture for molecular energy, force, and future position prediction. EPiC lifts a molecular configuration into rank-0 atoms, rank-1 local pairs, rank-2 angle paths, and rank-3 torsion paths, and equips them with typed relations that explicitly encode pairwise, angular, proper-torsion, improper-torsion, selected five-body, and cross-rank interactions. Relation-specific invariant geometry is integrated with path complex message passing, while equivariant coordinate updates preserve translation, rotation, and reflection symmetries. The resulting backbone supports invariant energy prediction with conservative forces and direct equivariant position prediction. We establish the permutation and E(3) symmetry properties of EPiC and characterize the primitive interaction orders induced by its typed path relations. Experiments on MD17, rMD17, chemically diverse force field benchmarks, and molecular future position prediction demonstrate competitive performance, highlighting the benefit of making interaction order, atom roles, and geometric context explicit within a unified higher-order representation.

</details>

## Biochemistry

### [PIP3-mediated relief of autoinhibition licenses PDK1 autoactivation](https://www.biorxiv.org/content/10.64898/2026.12.07.771854v1)
*Piëch, L.; Antonioli, S.; De Guzman, L. I. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.07.771854 v1 · relevance 0.08

- **In one sentence**: This paper proposes a structural model in which the PH domain of PDK1 autoinhibits its kinase domain, and shows that PIP3 lipid binding relieves this inhibition, freeing the PH-kinase linker to drive dimerization, membrane engagement, and autophosphorylation of PDK1.
- **In plain words**: Cells use a messenger fat molecule called PIP3 to switch on an enzyme named PDK1, which then helps relay growth signals. The authors propose that in its resting state PDK1 folds so that one of its own parts blocks its active site, and that PIP3 pulls this part away. They report that a few single-point changes break the blocking contact, and that in test-tube experiments on lipid discs, self-activation of PDK1 depended on PIP3.
- **Why it matters**: PDK1 is often called a master regulator of growth-signalling kinases, yet the text notes it is still debated how its own activity is controlled. The work offers a mechanistic framework and a structural basis that the authors suggest could guide more specific allosteric inhibitors; the therapeutic value is their suggestion, not something tested here.
- **Background needed**: - Kinases are enzymes that attach phosphate groups to other proteins, acting as on/off switches in signalling.
- PDK1 is a kinase in the PI3K pathway, which controls cell growth and division.
- PIP3 (phosphatidylinositol-3,4,5-trisphosphate) is a lipid on the inner surface of the cell membrane that acts as a docking signal.
- PH domain: a small protein module that often binds membrane lipids.
- Autoinhibition: a protein's own domain blocks its active site until a signal removes the block.
- Autophosphorylation: an enzyme phosphorylating itself; dimerization means two copies pairing up.
- Allosteric inhibitor: a drug that binds away from the active site to change enzyme activity.
- Nanodiscs: small synthetic lipid bilayer patches used to study membrane proteins in a test tube. · level: research-level

<details><summary>Original abstract</summary>

3-phosphoinositide-dependent kinase 1 (PDK1) is a key signal transducer in the PI3K pathway, which regulates cellular growth and proliferation. Despite its designation as a master kinase that regulates several downstream effector kinases, it remains controversial how PDK1 activity itself is regulated. In this study, we elucidate how phosphatidylinositol-3,4,5-trisphosphate (PIP3) drives kinase activation by relieving PDK1 autoinhibition. We present a structural model of the autoinhibited conformation in which the Pleckstrin homology (PH) domain inhibits the kinase domain and demonstrate that single point mutations are sufficient to disrupt the inhibitory interface. We establish a direct mechanistic link between relief of autoinhibition and activation of PDK1 via dual, but mutually exclusive roles of the PH-kinase interdomain linker. Relief of autoinhibition liberates the linker from its autoinhibitory conformation, thereby promoting dimerization and activation of PDK1. We demonstrate that the autoinhibited conformation is sterically incompatible with membrane engagement, establishing a direct link between PIP3 binding and PDK1 activation. In vitro reconstitution of PDK1 activation on lipid nanodiscs demonstrates that autophosphorylation is strictly dependent on PIP3. In cells, we show that autoinhibited PDK1 is primarily cytoplasmic, while a constitutively active point mutant is localized to the plasma membrane. Our findings establish a mechanistic framework for the activation of PDK1 by PIP3 and provide a structural foundation for the development of more specific allosteric inhibitors with both chemical biology and therapeutic potential.

</details>

### [Local Destabilization Yields Substrate-Specific Alterations in Disease Variants of Human Glutamine Synthetase](https://www.biorxiv.org/content/10.64898/2026.12.06.771785v1)
*Mejia, E.; Tecson, M. C. B.; Martinez, K. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771785 v1 · relevance 0.08

- **In one sentence**: Cryo-EM structures and kinetics of four disease-linked variants at R324 and R341 in human glutamine synthetase show that each raises the Michaelis constant for one specific substrate through local, state-specific disorder rather than global destabilization.
- **In plain words**: Some inherited mutations in glutamine synthetase, an enzyme that makes glutamine and helps the body clear ammonia, cause severe and often fatal disease. The authors looked at four such mutations and found the enzyme still works fairly well overall, but each one makes it bind one particular ingredient much more weakly. Using matched 3D molecular snapshots taken at several stages of the reaction, they traced this weakening to small, localized floppy regions near where that ingredient docks.
- **Why it matters**: It suggests that disease-causing mutations in large enzymes can act by disturbing one step of the reaction cycle rather than by unfolding the whole protein, which may matter for how such variants are understood or treated. The text does not report clinical outcomes or treatments, so any link to therapy is speculative.
- **Background needed**: Enzymes are protein catalysts that speed up chemical reactions; they bind specific ingredients called substrates. KM (Michaelis constant) is a measure of how tightly an enzyme grabs its substrate; a higher KM means weaker binding. kcat measures how fast the enzyme turns over once substrate is bound. Glutamine synthetase assembles into a ring of ten subunits (a decamer) and combines glutamate with ammonia to make glutamine. Cryo-electron microscopy (cryo-EM) freezes molecules and images them to build near-atomic 3D structures. Differential scanning fluorimetry measures how much heat it takes to unfold a protein. Arginine (R) residues at positions 324 and 341 are the mutated sites. · level: research-level

<details><summary>Original abstract</summary>

Disease-associated variants of essential enzymes diminish, but do not eliminate, activity, making them natural probes of how sequence shapes the conformational landscape that governs catalysis. Human glutamine synthetase (GS), the sole enzyme of de novo glutamine synthesis and a major route of ammonia detoxification, carries pathogenic variants that cause severe, often fatal, disease. Here, we combined steady-state kinetics, differential scanning fluorimetry, and matched cryo-electron microscopy (cryo-EM) structures of apo, turnover, and transition-state complexes between 2.2 - 2.8 [A] resolution to define how four variants at R324 and R341 impair GS. All variants assembled into decameric complexes with kcat values within 3.3-fold of wild-type and displayed only modest changes in thermal stability;yet, each mutation raised the KM for a specific substrate by up to 36-fold. The R341C variant led to disorder in Helix8, the substrate-gating E-flap, and adjacent regions, which form the glutamate binding site, in the apo and turnover states, but, adopted a wild-type-like transition state, accounting for its 28-fold increase in KM,Glu with unimpaired kcat. R324C instead largely preserved wild-type-like apo ground state but induced heterogeneity in the {beta}-grasp loop covering the ammonia binding site specifically in the transition state, consistent with its 36-fold increase in KM,NH4+. Additionally, R324C partially dissociated the decamer into constituent pentamers. These results show that these pathogenic GS variants act through local, state-specific structural disorder rather than global destabilization, and they illustrate how matched, multi-state cryo-EM datasets can resolve the local conformational changes that underlie disease in large enzymes.

</details>

## Pharmacology and drug discovery

### [Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase identifies chemical starting points with antiparasitic activity against filarial parasites](https://www.biorxiv.org/content/10.64898/2026.12.08.772196v1)
*Sulyman, A. O.; Ruiz Perez, M.; Partridge, F. A. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.08.772196 v1 · relevance 0.04

- **In one sentence**: Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase (Wb-VRK), with three small-molecule inhibitors (BI-605906, BI-4732, BI-8128) that block the enzyme and reduce viability of Brugia malayi microfilariae in a lab assay.
- **In plain words**: Filarial worms cause lymphatic filariasis, a disabling neglected tropical disease, and current drugs do not reliably kill the adult worms. This study looked at one parasite enzyme, a kinase called VRK, that the worms need to develop and survive. The researchers made the enzyme in the lab, screened a library of drug-like compounds for ones that bind it, and found three that slow its activity at micromolar concentrations and also weaken the worms in a dish.
- **Why it matters**: It offers early chemical starting points for a possible new class of drugs aimed at killing filarial worms rather than only treating symptoms or reducing larvae. The text reports only preliminary activity in laboratory assays, so whether these compounds would work in animals or people is unknown.
- **Background needed**: - Filarial nematodes (roundworms such as Wuchereria bancrofti and Brugia malayi) cause lymphatic filariasis; microfilariae are the larval stage.
- Kinases are enzymes that transfer phosphate groups from ATP to other proteins, switching cell processes on or off; kinase inhibitors are molecules that block this activity.
- VRK is a serine/threonine kinase; human VRK1 is used here as a comparison to test selectivity.
- IC50 is the drug concentration that halves the enzyme's activity; Km for ATP reflects how much ATP the enzyme needs to work efficiently.
- Differential scanning fluorimetry measures how much a binding molecule raises a protein's melting temperature, as a screening signal.
- The MTT assay uses a colour change to estimate metabolic activity as a proxy for cell viability.
- ATP-competitive inhibitors compete with ATP for the same binding site.
- Molecular docking is a computer prediction of how a molecule fits into a protein. · level: research-level

<details><summary>Original abstract</summary>

Filarial nematodes are responsible for debilitating neglected tropical diseases, including lymphatic filariasis, and there is a need for new therapeutic targets and macrofilaricidal agents. Vaccinia-related kinase (VRK) is a serine/threonine protein kinase with essential roles in nematode development, reproduction and survival, but its potential as a therapeutic target in filarial parasites has not been explored. Here, we biochemically characterized VRK from Wuchereria bancrofti (Wb-VRK), and identified small-molecule inhibitors that inhibit Wb-VRK and have activity against the closely related human filarial pathogen, Brugia malayi, in a phenotypic assay. Recombinant Wb-VRK was expressed, purified and demonstrated ATP-dependent kinase activity, with an apparent ATP Km of 84 {micro}M. Screening of the opnMe kinase compound collection using differential scanning fluorimetry identified Wb-VRK binders, three of which produced thermal shifts greater than 2.5 {degrees}C. Subsequent biochemical analysis identified BI-605906, BI-4732 and BI-8128 as concentration-dependent inhibitors of Wb-VRK, with IC50 values of 4.0, 1.8 and 1.6 {micro}M, respectively. BI-605906 preferentially inhibited Wb-VRK over human VRK1, whereas BI-4732 and BI-8128 inhibited both kinases. ATP competition experiments supported an ATP-competitive mechanism of inhibition. All three compounds with Wb-VRK inhibitory activity in biochemical assays were also active against B. malayi microfilariae, in both a motility and 3-(4,5-dimethylthiazol-2-yl)-2,5-diphenyltetrazolium bromide (MTT) assay, a measure of metabolic activity, which is a proxy for viability. The potency in the phenotypic assay tracked biochemical activity suggesting an on-target effect via VRK. Molecular docking predicted binding within the ATP-binding cleft and identified differences in the predicted interactions of BI-605906 with the parasite and human kinase that may contribute to its selectivity. These findings establish Wb-VRK as a tractable biochemical target and identify chemical starting points with preliminary antiparasitic activity, providing a basis for further investigation and development of filarial kinase inhibitors.

</details>

### [Variations in the Inhibition of Human, Mushroom, and Bacterial Isozymes of Tyrosinase](https://www.biorxiv.org/content/10.64898/2026.12.05.771629v1)
*Jin, W.; Yuan, Y.; Ziora, Z. M. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.05.771629 v1 · relevance 0.04

- **In one sentence**: The paper compares how a set of reported tyrosinase inhibitors and resorcinol derivatives behave against human, mushroom, and bacterial tyrosinase enzymes, after expressing human and bacterial versions in the lab.
- **In plain words**: Tyrosinase is an enzyme that helps make melanin, the pigment that colours skin. Drug researchers often screen candidate blockers using the mushroom version of this enzyme because it is cheap and easy to get, even though the human version is what matters for skin treatments. The authors made human and bacterial versions and tested the same set of compounds against all three, finding that their activity patterns differed widely.
- **Why it matters**: If mushroom tyrosinase is a poor stand-in for the human enzyme, many published inhibitor results may not carry over to people, which affects work on hyperpigmentation and possibly melanoma and Parkinson's disease. The text itself is the basis for this claim; the wider impact on drug development is for readers to judge.
- **Background needed**: - Tyrosinase: a copper-containing enzyme that drives the first steps of melanin (pigment) production in animals, plants and microbes.
- Inhibitor: a molecule that slows or blocks an enzyme's activity; a common route to treating excess skin pigmentation.
- Isozyme/isoform: a version of the same enzyme from a different species or gene, which may behave differently.
- Mushroom tyrosinase (mTYR) is widely used as a cheap screening stand-in for the human enzyme (hTYR).
- Resorcinol derivatives: a family of related small chemical compounds, here used as test molecules.
- Structure-activity relationship: how changes in a molecule's shape or chemistry change how well it works.
- Expression: producing a protein in a host cell from its gene so it can be studied. · level: intermediate

<details><summary>Original abstract</summary>

Tyrosinase is a copper-containing enzyme found in animals, plants and microorganisms which controls the synthesis of melanin, via hydroxylation of monophenols to o-diphenols and oxidation of o-diphenols to their corresponding o-quinones. Human tyrosinase is a key biological target to treat hyperpigmentation, with inhibitors also attracting attention for potential as therapeutics for melanoma and Parkinson's disease. However, screening for new tyrosinase inhibitors widely uses mushroom tyrosinase (mTYR) as a substitute for the human isoform due to the limited accessibility of hTYR and widespread commercial availability of mTYR. The approach is based on the rationale that the highly conserved nature of the copper-containing active pocket would provide consistent structure-activity relationships across tyrosinase isoforms, regardless of the intended therapeutic target. However, a number of inhibitors developed through this strategy have shown poor activity when tested against human tyrosinase (hTYR), raising concerns about the applicability of mTYR as a reliable model to develop hTYR inhibitors. In this work, we successfully expressed both hTYR and a bacterial tyrosinase (bTYR), then compared the inhibitory activity of a set of reported tyrosinase inhibitors, as well as a set of resorcinol derivatives, against mTYR, hTYR and bTYR. The results show large variations in activity patterns across the different tyrosinases, demonstrating that the use of mTYR as a model for the routine screening of inhibitors (as seen in almost all published literature) is not a promising avenue for obtaining genuine human tyrosinase inhibitors.

</details>

## Computational and systems biology

### [Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)
*Sordo Vieira, L.; Sauro, H.; Sego, T. J.* · `systems biology` · bioRxiv doi:10.64898/2026.12.08.772326 v1 · relevance 0.20

- **In one sentence**: This paper benchmarks symbolic regression, a data-driven method for discovering equations, on recovering known ODE-based models of biological dynamics under noise, sparse sampling, and low time resolution, and applies it to a human blood coagulation case study.
- **In plain words**: Scientists often build models of how biological systems change over time by assuming a set of equations in advance. This paper tests a different approach that searches for the equations directly from data, and checks how well it can rediscover known models when measurements are noisy, sparse, or taken infrequently. The authors report that how often data is collected mattered most for recovering the correct equations.
- **Why it matters**: Biology experiments often produce limited, noisy data, so knowing when a data-driven equation search can be trusted is practically useful. The blood clotting case study suggests the method can propose several alternative mechanisms, though the text does not establish that any of them is correct.
- **Background needed**: - Ordinary differential equations (ODEs): equations describing how quantities change over time, widely used to model biological systems.
- Mechanistic model: a model built from assumed physical or biochemical steps, meant to reflect how the system actually works.
- Symbolic regression: a search over possible mathematical expressions to find one that fits observed data while staying readable.
- Time resolution and sampling sparsity: how frequently and how many times the system is measured.
- Blood coagulation: the process by which blood forms clots; the case study uses in vitro (lab dish) experiments.
- The text is an abstract-length summary, so specific benchmark results and methods are not available here. · level: research-level

<details><summary>Original abstract</summary>

Mechanistic mathematical modeling of biological dynamical systems is a commonly used approach to formalize assumptions of the underlying biological system and to make predictions on how to manipulate such system. Such models are often made by rational assumptions of how the system works, with such assumptions often being made under opaque and underinformed conditions due to limited knowledge. Ordinary differential equations offer a commonly used framework to formalize dynamical models in systems biology. Symbolic regression offers a complementary, data-driven approach: search for mathematical expressions that explain observed dynamics while retaining an interpretable form, rather than choosing equations in advance, thus limiting a priori hypotheses of how the system works. However, symbolic regression in the field of system biology is challenged by sparse, noisy, and low-resolution data. To assess the robustness of symbolic regression in systems biology, we tested the performance of symbolic regression against a slate of mechanistic models from a variety of disciplines within systems biology, with increasing constraints related to observation noise, time-resolution, and sampling sparsity. We found that time resolution had the most critical effect on recovery of equations. In a case study using data from in vitro experiments in human blood coagulation and a prior model developed from that data, we found that symbolic regression can generate multiple empirically supported mechanistic models that explain clot formation through mechanisms that are distinct from the prior model.

</details>

### [TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)
*Priyadarshi, S.; Natarajan, K.* · `systems biology` · bioRxiv doi:10.64898/2026.12.07.771964 v1 · relevance 0.19

- **In one sentence**: TopGAE is a graph autoencoder that scores directed transcription factor-to-gene edges in gene regulatory networks inferred from single-cell RNA-seq, using constrained allocation and bound-factor terms plus a joint link-prediction and masked-expression feature decoder.
- **In plain words**: Cells control which genes are switched on through regulatory proteins called transcription factors, and mapping which factor controls which gene is a central problem in biology. This paper presents a computer method, TopGAE, that tries to rebuild these maps from noisy single-cell gene activity measurements, starting from an incomplete prior map of likely links. The authors report that it performed best among eight compared methods on their benchmark datasets, including simulated data and human embryonic stem cell perturbation experiments.
- **Why it matters**: Better reconstruction of regulatory networks could help researchers understand how cell identity is controlled and which factors to test in experiments. The text reports benchmark gains but does not show how well predictions hold up in new experimental validation, so the practical value is still to be tested.
- **Background needed**: - Gene regulatory network (GRN): a map of which regulatory proteins (transcription factors) influence which genes, with direction.
- Single-cell RNA sequencing (scRNA-seq): measures gene activity in individual cells; data are sparse and noisy, with many zero readings from technical dropout.
- Prior network: an existing, incomplete map of likely links (here partly from ChIP-seq, a lab method for finding where factors bind DNA).
- Graph neural network / autoencoder: a machine learning model that learns representations of nodes and links in a network by passing information between connected nodes, then compresses and reconstructs it.
- Link prediction: guessing which missing or unobserved links in a network are real.
- AUROC / AUPRC: standard scores for how well predicted links rank true links above false ones.
- Knockdown / overexpression: experiments that reduce or increase a factor's activity to see which genes respond. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing directed gene regulatory networks (GRNs) from single-cell RNA sequencing (scRNA-seq) data is difficult due to technical dropout, high sparsity and cellular heterogeneity. While supervised graph neural networks and autoencoder can leverage incomplete prior networks for representation learning, they aggregate neighbour embeddings, mask individual TF-influence on target genes and overfit these sparse priors over expression variation. Here, we present a topology-informed graph autoencoder (TopGAE) for directed GRN inference from single-cell transcriptomics. TopGAE scores each observed TF-gene edge using two constrained quantities derived from their joint representations (i) an allocation coefficient, normalised over the TFs of each target and (ii) positive, bound factor that independently modulates interaction strength. By keeping TF and gene embedding separate, TopGAE preserves regulatory asymmetry where target genes can pass messages back to their TFs. Furthermore, TopGAE includes a link-prediction-decoder that is optimised together with a feature decoder to reconstruct masked expression profiles, such that latent space retains both network topology and transcriptional state. Using simulated data, TopGAE recovered held-out interactions across six trajectory topologies and three network densities. Applying TopGAE to curated scRNA-seq data in 42 configurations, it provided highest performance (AUROC, AUPRC) among eight different methods, and under cell- and GRN-edge subsampling. Across hESC perturbations (13 TF-knockdown, 36 TF-overexpression), TopGAE scored higher perturbation-induced differential expression performance than with ChIP-seq prior alone. TopGAE offers a practical approach for integrating incomplete chromatin-priors with noisy single-cell expression profiles to infer context-specific regulatory interactions.

</details>

## Neuroscience

### [Understanding to what extent machine learning models for motor imagery decoding base their predictions on trustworthy neurophysiological markers](https://www.biorxiv.org/content/10.64898/2026.12.08.770144v1)
*Zorzet, B. J.; Peterson, V.; Milone, D. H. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.770144 v1 · relevance 0.09

- **In one sentence**: Audit of four deep learning and two classical decoders for left- versus right-hand motor imagery EEG across three public datasets, testing whether they rely on canonical sensorimotor rhythms (mu and beta bands) and central sensorimotor electrodes or on out-of-band and non-motor signal.
- **In plain words**: Brain-computer interfaces read brain signals (recorded from the scalp with EEG) to tell whether a person is imagining moving their left or right hand, which could help in rehabilitation. This paper asks whether the software that decodes these signals is really using the expected motor brain rhythms, or whether it picks up other patterns that happen to be present in the experiment. The authors tested this by removing or isolating certain frequency bands and electrodes and checking how accuracy changed.</plain>
<parameter name="why">If decoders score well for reasons unrelated to motor brain activity, their accuracy can overstate how useful they would be for rehabilitation. The paper argues that such decoders should be checked for what features they use and that experiments should be designed to avoid shortcuts. The text does not report how well these findings transfer to clinical use.</why>
<parameter name="background">- EEG: recording of electrical brain activity through electrodes on the scalp.
- Motor imagery: a person mentally rehearsing a movement without actually moving.
- Sensorimotor rhythms: oscillations in roughly 8–13 Hz (mu) and 13–30 Hz (beta) over the motor cortex that change with movement imagery.
- Decoder/classifier: a model that maps brain signals to a predicted label, here left or right hand.
- Deep learning models (EEGNet, CTNet, ATCNet, SincNet) versus classical common spatial pattern (CSP) pipelines.
- Ablation vs. isolation: removing a frequency band or electrode versus keeping only that band or electrode, then retraining.
- Shortcut learning: a model exploiting unintended cues in the data, such as cue type or visual feedback, instead of the intended brain signal.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Objective: To quantify the extent to which machine learning decoders for motor imagery (MI) brain-computer interfaces (BCIs) rely on canonical sensorimotor rhythms, namely (8--13 Hz) and {beta} (13--30 Hz), and on activity over the sensorimotor cortex, instead of non-sensorimotor signal components that may undermine their utility in neurorehabilitation. Approach: We evaluated four deep learning architectures (EEGNet, CTNet, ATCNet, and SincNet) alongside two classical common spatial pattern pipelines for within-subject left- versus right-hand MI decoding across three public electroencephalography (EEG) datasets (166 participants) differing in cue modality, cue persistence, and feedback. To disentangle feature reliance from intrinsic decoding capacity, we ablated or isolated +{beta} bands (8--30 Hz) and five central sensorimotor electrodes at test time in unconstrained models. Models were retrained on these isolated bands and electrodes. Main results: Reliance on +{beta} rhythms depended primarily on the dataset rather than on the model class. In the cohort with word cues and no feedback, removing +{beta} had minimal impact on nearly all models, whereas restricting inputs to +{beta} caused severe performance drops that persisted after retraining, indicating heavy reliance on out-of-band signals. In contrast, in both cohorts using arrow cues, both manipulations reduced accuracy across most models, with deep networks losing more under +{beta} isolation than ablation, showing that they combine sensorimotor rhythms with complementary out-of-band information. Spatially, restricting inputs to the five central electrodes lowered the accuracy of every model at test time, yet deep networks retrained on these electrodes largely recovered their baseline performance. Significance: High accuracy does not guarantee that motor imagery decoders rely on sensorimotor rhythms, as experimental protocols may introduce shortcuts that models exploit. It is hence critical for decoders intended for neurorehabilitation to be audited in terms of the features they rely upon, and for experimental protocols to be designed to avoid spurious correlations.

</details>

### [Information-guided neuronal sampling for efficient prediction of brain hemodynamics](https://www.biorxiv.org/content/10.64898/2026.12.08.772120v1)
*Singh, S.; Sendi, M. S.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.772120 v1 · relevance 0.09

- **In one sentence**: The paper proposes an active-learning framework that selects which neurons to record from (via simultaneous single-cell calcium imaging and brain-wide fMRI in awake mice) to predict local BOLD hemodynamic signals with fewer neurons, with the advantage under stricter held-out-trial validation reported as animal-dependent.
- **In plain words**: Modern brain recording tools can measure thousands of neurons at once, but it is unclear which ones matter for a given question. The authors tested a method that adaptively picks neurons whose recordings are most useful for predicting blood-flow signals in the brain, using mice that were awake while both neuron activity and whole-brain scans were recorded. They report that a well-chosen set of 20 neurons captured about 97% of the predictive power of the full population under one validation scheme, compared with 63% for random picks.
- **Why it matters**: It addresses a practical bottleneck: how to get the most useful information from limited recordings, which could guide future adaptive experiments. The benefit was not uniform across mice under the stricter test, so the result should be seen as preliminary and not yet a general claim.
- **Background needed**: - Calcium imaging: a method that tracks neuron activity by fluorescence of a calcium-sensitive dye or protein, used as a proxy for firing.
- fMRI / BOLD signal: functional MRI measures blood-oxygen changes that follow brain activity, an indirect and slow readout of neural activity.
- Active learning: a machine-learning strategy where the model chooses which new data points would be most informative to collect next.
- Held-out validation: testing a model on data it was not trained on; "random time-point" splits can be more lenient than "held-out trial" splits because nearby moments in time are similar.
- Model-driven vs diversity-driven selection: choosing neurons by how much they reduce the model's prediction error versus choosing a varied set of neurons.
- Exploratory analysis: a secondary analysis on a subset of data, not a pre-planned main test. · level: research-level

<details><summary>Original abstract</summary>

Advances in neural recording technologies have substantially increased measurement capacity, yet how to identify the most informative neurons for a specific biological objective remains unresolved. Here, we introduce an information-guided neuronal sampling framework integrating active learning with simultaneous single-cell calcium imaging and brain-wide functional magnetic resonance imaging in awake mice. Under random time-point-based validation, strategically selected subsets of 20 neurons recovered approximately 97% of full-population predictive performance for local blood-oxygen-level-dependent fluctuations, compared with 63% for random selection. Model-driven strategies outperformed diversity-driven approaches, highlighting the value of prioritizing target-specific predictive information over neuronal diversity alone. Under more stringent held-out-trial validation, these advantages were animal-dependent. Exploratory analyses in two of five mice showed that expected model change recovered 90% of full-population predictive performance using 12 and 14 neurons, compared with 27 and 28 neurons under random sampling, respectively. Our findings establish a computational foundation for information-efficient neural recording and motivate adaptive experimental systems that prioritize the predictive utility, rather than simply the quantity, of neuronal measurements.

</details>

## Genetics and genomics

### [LD score regression estimates are biased when indirect genetic effects contribute to trait variation](https://www.biorxiv.org/content/10.64898/2026.12.08.772432v1)
*Hatton, A.; EVANS, D. M.* · `genetics` · bioRxiv doi:10.64898/2026.12.08.772432 v1 · relevance 0.12

- **In one sentence**: The paper shows that LD score regression, a method for estimating SNP heritability and genetic correlation from GWAS summary statistics, gives predictably biased results when indirect genetic effects contribute to trait variation, and proposes genomic structural equation modelling to obtain unbiased variance component estimates.
- **In plain words**: Researchers use a statistical shortcut, called LD score regression, to estimate how much of a trait's variation comes from genes, using summary data from large genetic association studies. This paper argues that the shortcut assumes only a person's own genes matter, and that it gives systematically skewed answers when the genes of relatives also influence the trait. The authors show how a different modelling approach can correct this and recover the direct and indirect contributions.
- **Why it matters**: Heritability and genetic correlation estimates from LD score regression are widely used, so a predictable bias would affect many published results. The text does not show how large the bias is in practice, so its real-world impact is still an open question.
- **Background needed**: - SNP heritability: the share of trait variation explained by common genetic variants across the genome.
- Genetic correlation: how much two traits share genetic influences.
- GWAS (genome-wide association study): a scan of many genetic variants across many people to find links with a trait.
- Summary statistics: the per-variant results from a GWAS, used without the raw individual data.
- Linkage disequilibrium (LD): the tendency of nearby genetic variants to be inherited together; LD score measures how many neighbouring variants each one is tied to.
- Direct vs indirect genetic effects: direct effects are a person's own genes acting on the trait; indirect effects come through relatives' genes, for example via parents' genotypes shaping the family environment.
- Cryptic relatedness: hidden genetic relationships between study participants that were not recorded.
- Structural equation modelling: a framework for fitting networks of relationships among variables, here used to separate the variance components. · level: research-level

<details><summary>Original abstract</summary>

Linkage disequilibrium (LD) score regression is a method to estimate SNP heritability and genetic correlation between traits using summary results genome-wide association study (GWAS) data. However, the LD score estimator was derived under the assumption that only direct genetic effects contribute to heritable trait variation. In this manuscript we show that LD score estimators are biased by predictable amounts in the presence of indirect genetic effects. We demonstrate how genomic structural equation modelling can be used to obtain unbiased estimates of the variance components and their standard errors even in the presence of cryptic relatedness. The corollary is that unbiased estimates of the proportion of trait variance due to direct and indirect genetics effects and their covariances can be obtained from marginal summary results GWAS data.

</details>

### [A genome-scale cis-regulatory atlas of human endoderm development](https://www.biorxiv.org/content/10.64898/2026.12.07.772082v1)
*Luo, R.; Turhan, B.; Yang, Y. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.07.772082 v1 · relevance 0.08

- **In one sentence**: A CRISPRi Perturb-seq screen of more than 10,000 candidate cis-regulatory elements during human definitive endoderm differentiation yields a developmental cis-element-to-gene atlas, benchmarked against ENCODE, eQTL data, and the egNexus and CRISProg predictive models.
- **In plain words**: Genes are switched on and off by stretches of DNA that sit near or far from them, often called regulatory elements. This paper maps which elements control which genes while human stem cells turn into definitive endoderm, the embryonic layer that later gives rise to organs such as the gut and liver. The researchers switched off more than 10,000 candidate elements one at a time and read out the effects on gene activity, finding 1,770 links between elements and genes.
- **Why it matters**: The authors report that their developmental map contains far more validated links than an existing cancer-cell-line benchmark (1,770 versus 471), and that a model trained on these data outperformed scE2G and AlphaGenome, especially for distant interactions. This may help interpret disease-linked noncoding variants and train better gene-regulation AI, but the text does not show clinical impact, and the results come from one differentiation system.
- **Background needed**: - Cis-regulatory element (CRE): a stretch of non-coding DNA that controls when and how strongly a nearby or distant gene is expressed.
- CRISPRi: a method using a modified, catalytically inactive Cas9 protein to silence a DNA region without cutting it.
- Perturb-seq: pairing CRISPR perturbations with single-cell RNA sequencing, so each cell shows which perturbation it received and how its gene activity changed.
- Definitive endoderm: an early embryonic cell layer that forms the gut tube and organs derived from it.
- eQTL (expression quantitative trait locus): a genetic variant linked to differences in how much a gene is expressed across individuals.
- Pluripotent stem cells: cells that can become many cell types; here used as a model of early human development.
- ENCODE: a large public project cataloguing functional DNA elements, used here as a reference benchmark.
- AlphaGenome and scE2G: computational models that predict regulatory links from DNA sequence or single-cell data. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing gene regulatory networks during human development requires identifying functional cis-regulatory elements (CREs) and their target genes, yet current large-scale regulatory maps derive largely from steady-state cell lines and miss dynamic interactions that emerge during developmental transitions. Here, we establish a cis-regulatory atlas of human definitive endoderm differentiation by integrating the largest CRE CRISPRi Perturb-seq screen to date in a human developmental system with single-cell multiomics, natural genetic variation, and predictive modeling. Perturbation of more than 10,000 candidate CREs identified 1,770 cis-element-to-gene (cis-E2G) links, compared with 471 in the current ENCODE CRISPR benchmark aggregated from multiple studies in a cancer cell line (K562). Expression quantitative trait locus mapping in a village of 44 genetically diverse human pluripotent stem cell lines provided independent genetic support for these links. We developed egNexus, trained on these perturbation data, which predicted more than 20,000 cis-E2G links and outperformed scE2G and AlphaGenome, particularly for distal interactions, highlighting the importance of context-matched training data, particularly perturbation data. Finally, we developed CRISProg to link CRE perturbations through their target genes to downstream developmental programs. This study provides a foundation for reconstructing developmental regulatory networks, interpreting noncoding variation, and training AI models of gene regulation.

</details>

## Cell and molecular biology

### [Temporal adaptations of neural stem cells drive brain sparing during fetal growth restriction](https://www.biorxiv.org/content/10.64898/2026.12.07.771965v1)
*Zhang, Y.; Serpente, P.; Mau, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.07.771965 v1 · relevance 0.16

- **In one sentence**: In mouse-style maternal malnutrition and hypoxia models of fetal growth restriction, slowed embryonic neurogenesis preserves radial glia, and an Atf4-Ddr2 pathway in these cells supports later catch-up neurogenesis during brain sparing.
- **In plain words**: Some babies grow more slowly in the womb, and their brains often get priority for nutrients and oxygen over other organs; this is called brain sparing. The authors studied two experimental models of slow fetal growth, one caused by maternal malnutrition and one by low oxygen, and found that the developing brain slows the pace at which it produces new nerve cells early on. This keeps a reserve of stem-like cells, called radial glia, which later help the brain catch up.
- **Why it matters**: The text describes a specific molecular chain (Atf4 switching on Ddr2) that it links to keeping the brain's stem cells working under stress, which could matter for understanding growth-restricted pregnancies. The text does not show whether these findings apply to human pregnancies, so that connection remains untested here.
- **Background needed**: - Fetal growth restriction: a baby growing smaller than expected in the womb; the text says it affects about one in seven pregnancies.
- Brain sparing: the body diverting growth resources to the brain at the expense of other organs.
- Neurogenesis: the production of new nerve cells during development.
- Radial glia: neural stem cells that both divide to make more cells and give rise to neurons and glia.
- Atf4 and Ddr2: a gene-regulating protein and a cell-surface receptor that the paper links in a chain; the text does not describe their wider roles.
- Metabolic stress: a cell's strain from shortages of nutrients or oxygen. · level: research-level

<details><summary>Original abstract</summary>

Fetal growth restriction affects one in seven pregnancies. It is often accompanied by brain sparing - a compensatory redistribution of growth that prioritizes the brain over peripheral organs. This is a critical adaptive response but its underlying mechanisms remain unclear. Here, we examine brain sparing in maternal malnutrition and hypoxia models of fetal growth restriction. In both models, we find that the embryonic tempo of neurogenesis is slowed. This strategy conserves proliferative neural stem cells (radial glia), enabling late-born progeny neurons and glia to catch up during subsequent development. Mechanistically, brain sparing requires induction of Activating Transcription Factor 4 (Atf4) in radial glia. In turn, Atf4 upregulates Discoidin Domain Receptor Tyrosine Kinase 2 (Ddr2), which is critical for sustaining radial glial proliferation and catch-up neurogenesis. These findings identify a molecular mechanism for brain sparing, revealing how neural stem cells temporally adapt to metabolic stress to safeguard the developing brain.

</details>

### [Cryo-EM and cryo-ET reveal organelle-scale spiral filaments of a malaria parasite dynamin-related protein for membrane fission](https://www.biorxiv.org/content/10.64898/2026.12.08.766550v1)
*Riccio, A. A.; Rahman, A.; Bouvette, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.08.766550 v1 · relevance 0.14

- **In one sentence**: Cryo-EM and cryo-ET structures show that the malaria parasite dynamin-related protein PfDyn2 assembles into large spiral filaments with an offset "rung" arrangement, sized to match organelles it helps split, and that it is sufficient for membrane fission.
- **In plain words**: Cells constantly pinch off and divide membranes, the thin fatty envelopes around compartments inside them. This paper studies a protein from the malaria parasite that wraps itself into long spiral coils that can squeeze membranes apart. Using freezing-based imaging methods, the authors determined its molecular structure and imaged the coils inside cells, finding that they are roughly as wide as the organelles they divide.
- **Why it matters**: It explains how these proteins can build coils of different widths to split both tiny vesicle necks and much larger organelles, which is a structural question the text says is still open. The text does not establish any medical application, so links to malaria treatment are speculative.
- **Background needed**: - Dynamin-related proteins (Drps): a family of proteins that cut membranes by forming rings or spirals that tighten around them.
- Membrane fission: splitting one membrane into two, as when a vesicle pinches off a cell membrane or an organelle divides.
- Cryo-electron microscopy (cryo-EM): freezing samples and using electron beams to determine 3D molecular structures at near-atomic detail.
- Cryo-electron tomography (cryo-ET): taking many electron images at different tilts to build a 3D picture of structures within intact cells.
- Oligomerization: proteins linking together into repeating assemblies, here forming spirals.
- Organelle: a compartment inside a cell with its own membrane, such as a mitochondrion or apicoplast. · level: research-level

<details><summary>Original abstract</summary>

Dynamin-related proteins (Drps) catalyze membrane fission in key processes including endocytosis and organelle division, acting at sites ranging from narrow necks of endocytic vesicles to large multi-membrane organelles. However, the structural principles governing how Drps assemble large-diameter filaments for organelle fission remain unknown. Here, we show the malaria parasite Drp, PfDyn2, forms large spiral filaments and is sufficient for fission. A cryo-electron microscopy structure identifies oligomerization interfaces, and comparative analysis suggests that repositioning of -helices is associated with increased diameter. Cryo-electron tomography reveals spiral filaments in a rung-offset organization with diameters comparable to target organelles, with implications for membrane constriction and fission. Together, these findings provide structural insight into how Drps assemble spiral filaments of distinct diameters for fission across membrane substrates of different scales.

</details>

## Immunology and microbiology

### [DHX36 binds abasic sites and prevents cGAS-mediated immune detection](https://www.biorxiv.org/content/10.64898/2026.12.07.771726v1)
*Pandya, P.; Zhang, Y.; Newcomb, E. S. P. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.771726 v1 · relevance 0.11

- **In one sentence**: In cells, DNA containing the unusual base 2'-deoxyuridine (dU) fails to activate cGAS; instead SMUG1 excises dU to create abasic sites that DHX36 recognizes, unwinding the DNA and dampening cGAS-driven interferon signaling.
- **In plain words**: Cells have alarm sensors that detect stray DNA and switch on an immune response. This paper looks at a chemically altered DNA building block, 2'-deoxyuridine, which builds up in cancer cells, partly because some chemotherapy drugs cause it to be incorporated into DNA. The authors report that this altered DNA does not set off the alarm, and that a helicase protein called DHX36 helps suppress it.
- **Why it matters**: The work suggests a possible way cancer cells could avoid immune detection, and that blocking DHX36 might make chemotherapy or immunotherapy more effective. The text only describes this as a potential target; it does not test treatments, so the clinical relevance is still unknown.
- **Background needed**: - DNA sensing: cells detect DNA that appears in the wrong place (such as the cytoplasm), which can signal infection or cancer.
- cGAS: a sensor protein that, when activated by DNA, triggers production of interferon-beta, a signaling molecule that drives immune responses.
- Interferon-beta: an antiviral and anti-tumor signal released by cells to recruit immune activity.
- 2'-deoxyuridine (dU): a non-standard DNA building block (normally DNA uses T, C, A, G); it can appear through chemotherapy or enzyme activity.
- SMUG1: a DNA repair enzyme that removes dU, leaving an "abasic site" (a gap with no base).
- DHX36: a helicase, an enzyme that unwinds DNA strands.
- Antimetabolic chemotherapy: drugs that interfere with nucleotide metabolism, affecting DNA building blocks. · level: research-level

<details><summary>Original abstract</summary>

Cytosolic DNA activates cGAS-dependent innate immune responses, including interferon-{beta} (IFN-{beta}) production, essential for controlling infection and tumor growth. The noncanonical base 2'-deoxyuridine (dU) is prevalent in the cancer genome due to incorporation during antimetabolic chemotherapy and cytidine deaminase activity, yet its impact on immune activation remains unexplored. We show that dU-containing DNA fails to activate cGAS. Instead, dU is excised by SMUG1, generating abasic sites that are recognized by the DHX36 helicase, which unwinds the DNA and antagonizes cGAS activation. Disruption of DHX36 restores immune activation by dU-containing DNA. These findings identify DHX36 as a suppressor of DNA sensing and a potential target to enhance immunotherapy, particularly in the context of dU-inducing chemotherapeutics.

</details>

### [Local and systemic immune responses following challenge with human vaginal bacteria in gnotobiotic and germ-free mice](https://www.biorxiv.org/content/10.64898/2026.12.07.772057v1)
*Mejia, M. E.; Ogilvie, L.; Branthoover, H. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.772057 v1 · relevance 0.10

- **In one sentence**: Germ-free and humanized-microbiota mice were challenged with L. crispatus, group B Streptococcus, or Prevotella bivia to compare vaginal, uterine, and splenic immune responses, and to test how well mice model the human vaginal microbiota.
- **In plain words**: The vaginal microbiome is the community of microbes living in the vagina, and its balance affects infection risk. This study tried to build mice carrying human vaginal bacteria, but those communities did not persist. Instead, the researchers briefly exposed germ-free mice and an established humanized mouse line to a helpful bacterium or to two bacteria linked to infection, then tracked immune cells in the vagina, uterus, and spleen.
- **Why it matters**: The work points to a link between brief vaginal microbial exposure and whole-body immunity, specifically spleen B cell subsets, which may matter for understanding vaginal infections. The authors also stress that current mouse models capture the human vaginal microbiota only partly, so the findings are best read as a model-building step rather than a direct explanation of human disease.
- **Background needed**: - Germ-free mice are raised without any microbes; humanized mice are given human microbes to study their effects.
- Lactobacillus (especially L. crispatus) is usually associated with a healthy human vagina.
- Group B Streptococcus (GBS) and Prevotella bivia are bacteria linked to vaginal or reproductive problems, termed pathobionts here.
- Neutrophils are fast-responding immune cells; Siglec-F+ myeloid cells and B cells are other immune cell types measured.
- The spleen is an immune organ; B cells there produce antibodies.
- The abstract gives no effect sizes or statistics, so the strength of the reported differences cannot be judged from it alone. · level: research-level

<details><summary>Original abstract</summary>

In the absence of health-associated Lactobacillus, the human vaginal microbiota may comprise diverse communities, often accompanied by pathobiont colonization and symptoms. Yet, how endogenous vaginal microbes shape mucosal immunity at baseline and following pathobiont exposure remains poorly understood. To investigate this, we generated humanized vaginal microbiota mice by colonizing germ-free (GF) mice with pooled human vaginal communities (HVM) or primarily human vaginal Lactobacillus isolates (HVML). Neither model established persistent communities resembling the human vaginal microbiota. We therefore examined how transient microbial exposure influences mucosal and systemic immunity by administering health-associated L. crispatus or the pathobionts group B Streptococcus (GBS) or Prevotella bivia to GF mice or an established humanized microbiota (HMb) mouse line. Bacterial burdens and immune cell populations in vaginal, uterine, and splenic tissues were assessed over time. Following microbial challenge, GF mice exhibited altered vaginal neutrophil dynamics and reduced uterine Siglec-F+ myeloid frequencies compared with HMb mice. Despite transient colonization, vaginal microbial exposure resolved differences in splenic B cell subsets between GF and HMb mice, supporting that mucosal microbial interactions can influence systemic immunity. These findings highlight the limitations of murine models in recapitulating the human vaginal microbiota while also demonstrating their utility for investigating microbiota-driven immune responses.

</details>

## Cancer biology

### [CD40 agonism and epigenetic reprogramming enhance immunotherapy response in high-risk neuroblastoma](https://www.biorxiv.org/content/10.64898/2026.12.07.772100v1)
*Gao, A.; Reinthaler, S. N.; Feils, A. S. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.772100 v1 · relevance 0.05

- **In one sentence**: In mouse models of high-risk neuroblastoma, adding CD40 agonism and the epigenetic drugs guadecitabine and entinostat to anti-GD2 immunotherapy improved tumor control and survival, with single-cell and imaging analyses showing broad tumor and immune remodeling.
- **In plain words**: Neuroblastoma is a childhood cancer that often survives standard antibody treatment that targets the GD2 marker on tumor cells. This study tested whether two drugs that reset how genes are switched on and off, plus a immune-stimulating signal called CD40 agonism, could help the immune system attack these tumors. In mouse models, the combination improved tumor control and survival, and the authors report that it restored molecules the immune system uses to recognize tumor cells.
- **Why it matters**: Treatment resistance in high-risk neuroblastoma is a serious unmet problem, so a strategy that makes tumors more visible to immune cells is worth following. The findings come from mouse models and cell analyses; the text does not report human trial data, so clinical relevance remains untested here.
- **Background needed**: - Neuroblastoma: a cancer of immature nerve cells, mostly in young children; high-risk cases often return despite treatment.
- Anti-GD2 immunotherapy: antibody treatment that marks a sugar molecule (GD2) on tumor cells so the immune system can target them.
- Immunogenicity and MHC-I: how visible a tumor is to immune cells; MHC-I is a display system that shows fragments of proteins on a cell surface for T-cells to inspect.
- CD40 agonism: activating the CD40 receptor on immune cells to boost their anti-tumor response.
- Epigenetic reprogramming: changing how genes are turned on or off without altering the DNA sequence, here using DNA methyltransferase and histone deacetylase inhibitors.
- Tumor microenvironment: the surrounding tissue, including fibroblasts, immune cells and extracellular matrix, that can either help or block immune attack.
- Single-cell transcriptomics: measuring gene activity in individual cells to map cell types and states.
- Syngeneic models: mice with immune systems matched to the implanted tumor, allowing immune responses to be studied. · level: research-level

<details><summary>Original abstract</summary>

High-risk neuroblastoma remains a leading cause of pediatric cancer mortality despite anti-GD2 immunotherapy, owing in part to poor immunogenicity, defective antigen presentation, and an immunosuppressive tumor microenvironment. Here, we investigated whether CD40 agonism and epigenetic reprogramming could overcome mechanisms of immune resistance in high-risk neuroblastoma. In syngeneic flank and orthotopic high-risk neuroblastoma models, CD40 agonism augmented the antitumor activity of anti-GD2 therapy, while the addition of the DNA methyltransferase inhibitor guadecitabine and the histone deacetylase inhibitor entinostat further improved tumor control and survival. These epigenetic modifier inhibitors restored tumor expression of antigen-processing machinery and MHC-I in murine and human neuroblastoma models, consistent with reversal of immune-evasion programs. Single-cell transcriptomics, ex vivo live-tissue metabolic imaging, and flow cytometric analyses revealed extensive remodeling of tumor, stromal, and immune compartments, including shifts in tumor-cell states, fibroblast composition, extracellular matrix organization, and myeloid-cell activation programs. These changes were accompanied by broad metabolic reprogramming and preceded the delayed accumulation activated, cytotoxic CD8+ T-cells required for therapeutic efficacy. Collectively, these findings identify epigenetic reprogramming as a strategy that restores tumor immunogenicity and promotes coordinated remodeling of the tumor microenvironment, thereby enabling effective anti-GD2/CD40-based immunotherapy in high-risk neuroblastoma.

</details>

### [Patient-derived neuroendocrine tumour organoids reveal apoptotic vulnerabilities targeted by Cabozantinib and Pelcitoclax](https://www.biorxiv.org/content/10.64898/2026.12.08.769866v1)
*Wang, Z. Z.; Kale, J.; Kulathunga, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.08.769866 v1 · relevance 0.05

- **In one sentence**: Patient-derived organoids from gastroenteropancreatic neuroendocrine tumours show apoptosis (programmed cell death) sensitivity to BH3-mimetics, and Cabozantinib combined with Pelcitoclax drives apoptosis via ERK suppression and BIM upregulation.
- **In plain words**: Slow-growing hormone-producing tumours of the gut and pancreas are hard to shrink with current drugs, partly because there are few good lab models of them. The researchers grew small 3D tumour models ("organoids") from patient samples that kept the tumours' hormone-related features and slow growth. They screened drugs on these models and found that a cell-death-promoting drug, Pelcitoclax, worked together with the standard drug Cabozantinib to kill the tumour cells.
- **Why it matters**: The text reports a plausible new combination for a hard-to-treat tumour type and suggests it could be tested in clinical trials. Whether it helps patients is not shown here; the work is preclinical, and the abstract gives no patient outcome data.
- **Background needed**: - Neuroendocrine tumours (NETs): slow-growing tumours arising from hormone-producing cells, here in the gut and pancreas (GEP-NETs).
- Organoids: small 3D clusters of cells grown in the lab from a patient's tumour, used as a stand-in for testing drugs.
- Apoptosis: programmed, self-directed cell death; cancers often evade it.
- BH3-mimetics: drugs that block proteins that protect cells from apoptosis, pushing them toward death.
- BIM: a pro-apoptotic protein that triggers cell death; MAPK/ERK: a growth-signalling pathway that tends to keep cells alive and dividing.
- Cabozantinib: an approved multi-target cancer drug; Pelcitoclax: a BH3-mimetic described as clinically well tolerated. · level: research-level

<details><summary>Original abstract</summary>

Regression of low-grade, well-differentiated gastroenteropancreatic neuroendocrine tumours (GEP-NETs) remains challenging with current therapies, and therapeutic advancements have been hindered by a lack of robust preclinical models. Here, we established a large-scale, reproducible platform for generating GEP-NET patient-derived organoids (PDOs) that faithfully retain neuroendocrine marker expression and low proliferation rate. Functional drug screening revealed that GEP-NET PDOs are apoptosis-competent and sensitive to BH3-mimetics. Pelcitoclax, a clinically well-tolerated BH3-mimetic, synergised with the standard-of-care agent Cabozantinib to induce robust apoptosis in GEP-NET PDOs. Mechanistically, we show that Cabozantinib lowers the apoptotic threshold of NETs by suppression of MAPK/ERK signalling and upregulation of the BH3-only, pro-apoptotic protein BIM. Together, our findings highlight a novel therapeutic vulnerability of low-grade, well-differentiated GEP-NETs, prompting future clinical studies of combination regimens involving BH3-mimetics.

</details>

## Ecology and evolution

### [Contingency, parallelism, and polygenic adaptation underlie insecticide resistance in laboratory Drosophila populations](https://www.biorxiv.org/content/10.64898/2026.12.08.772266v1)
*Darwin, L. J.; Brown, C. P.; Lemieux, F. A. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772266 v1 · relevance 0.11

- **In one sentence**: Experimental evolution in replicate Drosophila population pairs under insecticide or control conditions, tracked by whole-genome sequencing and expression, to test how population history shapes polygenic adaptation to insecticide.
- **In plain words**: Researchers asked whether two populations that started from the same source and split apart will adapt the same way when both face a poison. They grew twelve pairs of large fruit fly populations, some exposed to insecticide and some kept as controls, and sequenced their genomes at several points over 60 generations. They report that partial sweeps (where a gene variant rises in frequency but does not fully take over) were the main pattern, that the path depended partly on each population's history, and that several similar detoxification genes showed changes in activity.</plain>
<parameter name="why">It offers a controlled look at how past events and existing genetic variation can steer evolution toward different outcomes, which matters for understanding resistance to pesticides in pest species. The text does not indicate how far the findings extend beyond fruit flies in the lab.</plain>
<parameter name="background">- Experimental evolution: growing populations under controlled conditions over many generations and watching how they change.
- Selective sweep: when a beneficial gene variant spreads through a population, dragging nearby DNA with it. A partial sweep means it has not yet reached fixation.
- Polygenic adaptation: a trait changed by many genes, each with a small effect, rather than one large-effect gene.
- Historical contingency: the idea that past events and chance shape which evolutionary path is taken.
- Parallel evolution: independent populations arriving at similar genetic changes.
- Standing variation: genetic differences already present in a population before selection begins.
- Paralogous genes: duplicated genes that arose from a common ancestor and may share related functions.
- Gene expression: how actively a gene is being used to make its product.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Adaptive evolution fundamentally depends on the genetic architecture of the trait under selection and the genetic variation available within a population. Accordingly, our understanding of the genetic basis of adaptation now spans a wide spectrum, from selective sweeps at a few independent loci to coordinated polygenic shifts across many. How this process unfolds across recently diverged populations is complicated by their unique demographic histories that form the genetic landscape from which evolution proceeds. Here, we use experimental evolution of increasingly divergent replicate populations of Drosophila to characterize the role of historical contingency in polygenic adaptation. Twelve pairs of large experimental populations, which shared a defined history of population splitting, were exposed to either control or insecticide selection and whole-genome sequenced at intermediate time points over 60 generations of evolution. We show that partial selective sweeps were the dominant mode of evolution and were contingent on a population's history, though many additional sweeps were parallel across diverged populations. Additionally, associated changes in gene expression implicated several paralogous detoxification genes in the evolution of insecticide resistance. Our results highlight how functional redundancy among genes and differences in standing variation create opportunity for historical contingency. This work more broadly contributes to our understanding of the genetic response to directional selection across closely related, but divergent populations and the factors that contribute to differences in their adaptive outcome.

</details>

### [Detecting constraints on mammalian gene order with a neutral model of genome evolution](https://www.biorxiv.org/content/10.64898/2026.12.08.772239v1)
*Moffett, A. S.; Di Pierro, M.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772239 v1 · relevance 0.10

- **In one sentence**: The paper introduces SASQUATCH, a method that uses a branch-dependent correlated breakage model of neutral gene-order evolution, fit to microsynteny block sizes, to flag human–possum gene blocks that may be constrained in therian mammals.
- **In plain words**: Genes sit along chromosomes in an order that tends to get shuffled over evolutionary time as chromosomes break and rearrange. This paper builds a statistical model of how that shuffling should happen by chance, then looks for gene blocks in humans and opossum-like marsupials (possums) that are arranged more consistently than chance would predict. Those unusually stable blocks are proposed as regions where the gene order may have been preserved by natural selection.
- **Why it matters**: It offers a way to test whether gene order itself, not just gene sequence, is kept by selection, and the authors report that most mammalian gene-order change looks neutral, which fits earlier reports. The text does not show how broadly these candidate regions will hold up, so the predictions should be treated as hypotheses.
- **Background needed**: - Synteny: genes that lie in the same order on chromosomes in two species, a sign they descend from a common stretch of ancestral genome.
- Microsynteny block: a short run of such shared-order genes; its length distribution is used to fit the model.
- Neutral model: a baseline describing change that happens by chance with no selection; deviations from it suggest selection.
- Correlated breakage model: a model where chromosome breaks are not independent, so nearby breaks can be linked.
- Purifying selection: natural selection that removes variants harmful to a trait, here gene arrangement, keeping it stable.
- Therian mammals: placental mammals plus marsupials.
- Gene co-expression: genes switching on and off together, used here as one of the features linked to constrained blocks. · level: research-level

<details><summary>Original abstract</summary>

We present a method, called SASQUATCH, which detects potential evolutionary constraints on gene order from comparative analyses of genomes. SASQUATCH relies on an analytical neutral model of gene order evolution, the branch-dependent correlated breakage model (CBM), which we develop here, fit to microsynteny block size distributions. SASQUATCH then detects deviations from the expected behavior under the neutral CBM to identify evolutionary constraints on gene order. Among microsynteny blocks between human and possum, we identify candidate blocks of genes that may be under evolutionary constraint throughout all therian mammals. As compared with unconstrained gene blocks, constrained gene blocks have shorter inter-gene distances, a higher degree of gene conservation, and a higher degree of gene co-expression. Our results are consistent with previous reports that gene order evolution in mammals is mostly neutral, while predicting regions of the ancestral mammalian genome that may be under purifying selection for their gene order. The branch-dependent CBM and SASQUATCH provide powerful tools to study many other aspects of genome evolution and gene-order based phylogenetics.

</details>

## Plant biology

### [Genotype-dependent differential chromatin accessibility and gene expression under salinity stress in chickpea](https://www.biorxiv.org/content/10.64898/2026.12.08.772170v1)
*Singh, S.; Garg, R.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772170 v1 · relevance 0.16

- **In one sentence**: ATAC-seq mapping of open chromatin, integrated with gene expression and activating histone marks, compares salt-sensitive and salt-tolerant chickpea genotypes under control and salt-stress conditions.
- **In plain words**: Salt in soil harms crops such as chickpea, and some varieties cope with it better than others. The researchers compared a salt-sensitive and a salt-tolerant chickpea variety, looking at which parts of the DNA are open and accessible (a sign that genes there can be switched on) with and without salt. They then linked those open regions to which genes were active.
- **Why it matters**: Understanding why some varieties tolerate salt better could help breeders or researchers pick or engineer more resilient crops. The text reports candidate genes linked to root growth, transport, cell wall remodelling and detoxification, but it does not show that these genes cause the tolerance, so the link to crop performance remains to be tested.
- **Background needed**: - Chromatin: DNA wrapped around protein spools (histones); how tightly it is packed affects whether genes can be read.
- Chromatin accessibility: regions that are loosely packed and open, often where regulatory switches sit.
- ATAC-seq: a sequencing method that maps these open regions across the genome.
- Histone marks: chemical tags on histone proteins; "activating" marks are usually linked to active genes.
- Gene expression: how much a gene is being used to make its product, often measured from RNA.
- Genotype: the genetic makeup of a specific variety or line within a species.
- Abiotic stress: non-living stress such as salt, drought or heat. · level: research-level

<details><summary>Original abstract</summary>

Upon exposure to abiotic stresses plants induce stress responses which in turn confers tolerance and better chances of survival. Within the same species, these responses can vary among different genotypes making them either susceptible or resilient to the stress conditions. Chickpea is one of the major crop plant whose growth and yield is impacted by various biotic or abiotic stresses with salinity being one of the major contributors. In this study, we selected salt-sensitive and salt-tolerant genotypes to understand the molecular mechanisms underlying salinity stress responses and the difference between the two genotypes that might contribute towards the differential response to salinity stress. We performed ATAC-seq to identify genome-wide accessible regions in both genotypes under control as well as salt-stressed conditions followed by integration with gene expression data to observe the role of regulatory elements in gene expression. We have also associated activating histone marks to investigate their association with accessible chromatin regions in the two genotypes under control and salt-stress conditions. The analyses identified few candidate genes associated with root growth, transporter activity, cell wall remodelling and detoxification processes that highlight the genotype-dependent stress responses in chickpea.

</details>

### [Thermal acclimation sustains photosynthesis in cotton through increased carboxylation capacity per unit Rubisco under low water availability](https://www.biorxiv.org/content/10.64898/2026.12.08.772465v1)
*Devkota, P.; Smith, N.; van Gestel, N.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772465 v1 · relevance 0.08

- **In one sentence**: In two cotton species grown at two temperatures and two water levels, high growth temperature raised the thermal optimum of photosynthesis and increased Rubisco carboxylation capacity per unit of Rubisco, with species-specific Rubisco activase isoform shifts under water limitation.
- **In plain words**: Plants that grow in hot conditions often adjust how they make sugar from sunlight so they keep working well. This study grew two cotton species in warmer and cooler conditions, with more or less water, and measured how their leaves photosynthesize. The main finding is that the hotter-grown plants got more out of each unit of their key carbon-fixing enzyme, Rubisco, rather than making more of it.
- **Why it matters**: Hot, dry periods often happen together and can limit crop yield, so understanding how cotton adjusts its photosynthesis could inform breeding or management for warmer climates. The text reports results for two cotton species under controlled growth conditions; it does not show field performance or yield, so its relevance to real crops is an open question.
- **Background needed**: - Photosynthesis: the process by which plants turn light, water and carbon dioxide into sugars.
- Rubisco: the main enzyme that captures carbon dioxide in photosynthesis; it is costly for plants to make.
- Thermal acclimation: a plant's long-term adjustment of its physiology after growing at a new temperature.
- Thermal optimum: the temperature at which photosynthesis works best.
- Vcmax and Jmax: standard measures of how fast Rubisco can fix carbon dioxide and how fast the light-driven electron transport step can run; both are reported at a standard 25 °C.
- Rubisco activase (RCA): a helper protein that keeps Rubisco active; it occurs in isoforms (variants), here named RCA-alpha and RCA-beta.
- Field capacity: the amount of water soil holds after draining freely; 40% versus 80% means drier versus wetter soil.
- Pima and Upland: two cultivated cotton species, Gossypium barbadense and G. hirsutum. · level: research-level

<details><summary>Original abstract</summary>

High temperature and low water availability frequently co-occur, yet how they jointly shape the biochemical basis of photosynthetic thermal acclimation is poorly studied. We grew Pima (Gossypium barbadense) and Upland (G. hirsutum) cotton at two growth temperatures (32/24 and 40/32 {degrees}C, day/night) and two water levels (80% and 40% field capacity), and measured temperature responses of light-saturated photosynthesis (Asat), maximum Rubisco carboxylation (Vcmax) and electron transport (Jmax) rates, together with Rubisco content and Rubisco activase (RCA) isoform expression. High growth temperature raised the thermal optimum of Asat by 1.3 {degrees}C and maintained Asat at growth temperature. Vcmax25 and Jmax25 increased by 49% and 40% without any change in Rubisco content, so apparent carboxylation capacity per unit Rubisco increased, while RCA- expression decreased 2.7-fold. Low water availability did not reduce Vcmax25 or Jmax25, but it constrained the upward shift in the thermal optimum of Vcmax and reduced Rubisco content only in plants grown at low temperature. Under low water availability, Upland shifted RCA expression from RCA- towards RCA-{beta}, whereas Pima did not. Thermal acclimation in cotton therefore relies on greater carboxylation capacity per unit Rubisco rather than greater Rubisco investment, with species-specific RCA regulation under water limitation.

</details>

## Bioengineering and synthetic biology

### [Inert decoy lipid nanoparticles for safer RNA therapies](https://www.biorxiv.org/content/10.64898/2026.12.08.772329v1)
*Patel, S. K.; Kim, D. M.; Chakraborty, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.08.772329 v1 · relevance 0.15

- **In one sentence**: The paper tests DIVERT, a co-administration strategy in which empty "decoy" lipid nanoparticles with less ionizable lipid are injected alongside mRNA-loaded LNPs to divert mRNA-LNP uptake from liver Kupffer cells toward hepatocytes, improving protein production and Cas9 gene editing in mice without added liver toxicity.
- **In plain words**: Lipid nanoparticles are tiny fat-like capsules used to deliver mRNA into cells, and at effective doses they can irritate the liver. The authors tried injecting empty capsules at the same time as the mRNA-carrying ones, so that the liver's immune cells (Kupffer cells) soak up the empty decoys instead of the mRNA carriers, which then reach the liver cells that actually make proteins. They report that this shifted delivery toward liver cells, increased protein output and gene editing, and did not add liver toxicity in their experiments.
- **Why it matters**: Liver side effects are a known limit on mRNA-LNP therapies, so a way to raise benefit without raising dose-related toxicity could matter for clinical translation. The text does not show how the approach performs in larger animals or humans, so its generalizability remains to be tested.
- **Background needed**: - Lipid nanoparticles (LNPs): fatty capsules that package mRNA so it can enter cells; the mRNA then tells cells to make a protein.
- mRNA: a short-lived genetic messenger used to instruct cells to make a specific protein.
- Hepatocytes: the main functional cells of the liver, and the target for many gene therapies.
- Kupffer cells: immune cells lining liver blood vessels that engulf foreign particles; they can trigger inflammation and absorb much of the dose.
- Ionizable lipid: a fat component whose charge changes with acidity, helping LNPs escape from cell compartments; it is also linked to toxicity.
- Transaminases: liver enzymes whose elevation in blood signals liver stress or injury.
- Cas9: a gene-editing enzyme that cuts DNA at a chosen site.
- Protein corona: the layer of blood proteins that coats a particle and influences where it goes in the body. · level: research-level

<details><summary>Original abstract</summary>

Given the central role the liver plays in several biological processes, gene therapies targeting the liver have emerged over the past decade as a promising modality to treat conditions ranging from cardiovascular disease to metabolic disorders. Several nanomedicine approaches have been developed to deliver these gene therapies to the liver parenchyma, hepatocytes, in vivo. Amongst those approaches, mRNA-loaded lipid nanoparticles (mRNA-LNPs) have seen the most clinical adoption in recent years. However, mRNA-LNPs are not without toxicity concerns. In several early-stage clinical studies, doses that achieve therapeutic efficacy are often associated with elevations in hepatic transaminases, sometimes resulting in dose-limiting toxicities and limiting clinical translation. This hepatotoxicity is caused, in part, by the rapid sequestration of mRNA-LNPs by Kupffer cells, liver-resident phagocytes that produce inflammatory responses and reduce the delivery of gene therapies to hepatocytes. While some approaches have been proposed to enable the evasion of these phagocytes and thereby improve on-target efficacy, they require high doses, act systemically, or produce modest improvements in hepatocyte delivery. Therefore, there exists a need for more effective strategies to shift mRNA-LNPs away from Kupffer cells and towards hepatocytes without eliciting additional toxicity. Here, we present Decoy Inert Vehicles for Enhanced RNA Translation (DIVERT), a strategy involving the co-administration of cargo-free lipid nanoparticles alongside mRNA-loaded LNPs to improve the efficacy of hepatocyte-directed gene therapies without additional toxicity. First, we identify an optimized decoy nanoparticle formulation (DIVERT-NP) with a reduced amount of ionizable lipid as compared to its mRNA-loaded counterpart. DIVERT-NP is designed to effectively compete with mRNA-LNPs for cellular uptake in vivo without driving endosomal escape, a precursor of LNP-associated cytotoxicity. Next, we demonstrate that co-administration of DIVERT-NP rapidly shifts mRNA-LNP from Kupffer cells to hepatocyte populations and improves hepatic protein production through near-quantitative competition for uptake. We further demonstrate that effective redistribution of mRNA-LNP by DIVERT correlates with the maintenance of a protein corona profile, specifically the presence of opsonins and apolipoproteins, comparable to its mRNA-LNP counterpart. Finally, we demonstrate that this approach can double the production of secreted protein in a model of protein replacement therapy and can increase the gene editing efficiency of a Cas9-based therapy by more than double without additional hepatotoxicity. We present DIVERT-NP co-administration as a safe and generalizable approach to improve the efficacy of mRNA-LNP for gene therapies without additional hepatotoxicity, thereby decoupling toxicity and efficacy of mRNA-LNPs.

</details>

### [Engineering a generalist biosensor for medium-chain oleochemicals](https://www.biorxiv.org/content/10.64898/2026.12.07.771908v1)
*Talla, P.; Zhao, N. N.; Stoler, E. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.07.771908 v1 · relevance 0.10

- **In one sentence**: The authors repurpose the Neisseria gonorrhoeae repressor MtrR, guided by machine learning, into a genetically encoded biosensor (MtrR-FAT) that reports medium-chain fatty acids, fatty alcohols, diols and some monoterpene alcohols in E. coli.
- **In plain words**: Industrial chemicals with medium-length carbon chains are used in lubricants, fuels and cosmetics, but engineered microbes that make them are hard to tune because measuring their output is slow, usually requiring chromatography. This paper describes a protein switch, taken from a bacterium and reworked with machine learning, that lights up or changes activity in the presence of these molecules, offering a faster way to check production. The text reports that the engineered version (MtrR-FAT) responds to nonanoic acid at around 10 micromolar and is broadly responsive to a range of related compounds.
- **Why it matters**: Faster readouts could speed up the search for microbes that make these chemicals more selectively, which the text identifies as a bottleneck for sustainable production. The text presents MtrR as a versatile starting scaffold, but its practical value in real production workflows is not shown in this abstract.
- **Background needed**: - Genetically encoded biosensor: a gene-based sensor, built into a cell, whose output (often fluorescence) changes when a target molecule is present.
- Transcriptional repressor: a protein that switches genes off by binding DNA; it releases DNA when a small molecule binds it, turning the gene on.
- Oleochemicals: chemicals derived from fats and oils, such as fatty acids and fatty alcohols, used in many consumer and industrial products.
- Medium-chain: molecules with roughly 6–12 carbon atoms in a chain.
- Chromatography: a laboratory method for separating and measuring chemicals, accurate but slow.
- Dynamic range and limit of detection: how much the sensor's signal changes, and the lowest concentration it can reliably detect.
- Machine learning-guided design: using computer models trained on data to suggest protein variants to test. · level: research-level

<details><summary>Original abstract</summary>

Medium-chain oleochemicals compose a multibillion-dollar industry of lubricants, fuels, and cosmetics among others, but their sustainable biosynthesis is limited by poor chain-length selectivity and the slow chromatographic measurements needed to quantify products. Genetically-encoded biosensors could relieve this bottleneck, yet none have been reported for medium-chain fatty alcohols or diols. Here, we identify that the multidrug repressor MtrR from Neisseria gonorrhoeae is responsive to medium-chain fatty acids in Escherichia coli. Using machine learning-guided design, we engineer a variant (MtrR-FAT) with a dynamic range over 40-fold and a limit of detection of ~10 uM for nonanoic acid. A systematic analysis of chemical selectivity reveals that MtrR-FAT is broadly responsive to C7-C12 fatty alcohols, C8-C11 diols, and C8-C12 fatty acids, as well as the acyclic monoterpene alcohols geraniol, citronellol, and nerol. MtrR represents a versatile scaffold for genetically-encoded measurement of diverse medium-chain oleochemicals.

</details>

## Mathematical biology (arXiv)

### [Beyond homogeneous mixing: saturation and shielding in epidemic models](https://arxiv.org/abs/2612.16652)
*Juan C. Negro, Guillermo Abramson* · `q-bio.PE` · arXiv:2612.16652v1 · relevance 0.16

- **In one sentence**: The paper proposes two nonlinear incidence terms (saturation of accessible susceptibles and shielding within an expanding infected domain) that capture non-homogeneous mixing in low-dimensional SI and SEIF epidemic models, and compares their thresholds, equilibria and stability with the classical bilinear model.
- **In plain words**: Standard epidemic models assume that everyone mixes with everyone equally, which is often unrealistic. This paper modifies the basic formula for new infections so that transmission slows down in larger populations, using two mechanisms: infected people can only reach a limited number of susceptible people, and infected people partly shield one another as the infected region grows. The authors test these changes on a simple model and on a more detailed one that includes transmission from the environment.
- **Why it matters**: It offers a way to add realistic limits on contact without building explicit spatial or network models, which keeps the analysis simple. The text reports that the saturation version can produce sustained oscillations where the other two settle to a steady endemic state, a difference that may matter for interpreting recurring outbreaks, though the text does not test this against real data.
- **Background needed**: - Compartmental epidemic models split a population into groups such as susceptible (S), infected (I), exposed (E), and so on.
- The "bilinear" or "mass-action" incidence term assumes new infections scale with the product of susceptible and infected numbers, which assumes homogeneous mixing.
- An invasion threshold is the parameter level at which a disease can spread from a few cases.
- An endemic equilibrium is a steady state where the disease persists at a constant level.
- A Hopf bifurcation is a point where a steady state gives way to sustained oscillations.
- Logistic population growth means the population grows toward a fixed carrying capacity. · level: research-level

<details><summary>Original abstract</summary>

We investigate how departures from the homogeneous-mixing assumption can be incorporated into low-dimensional epidemic models without introducing explicit spatial or network structure. We propose two modifications of the classical bilinear contagion term that represent complementary mechanisms limiting disease transmission: saturation of the susceptible population effectively accessible to each infected individual, and shielding of infected individuals within an expanding infected domain. Both mechanisms recover the standard incidence term for small populations while departing from it at larger population sizes. We first analyse these extensions in a simple SI model with logistic population growth. The three models share a common locus of endemic equilibria, but differ in their invasion thresholds, equilibrium stability, and dependence of prevalence on the transmission parameter. In particular, the saturation model exhibits a Hopf bifurcation and sustained oscillations in a parameter regime where the well-mixed and shielding models approach stable endemic equilibria. We then apply the same ideas to a more detailed SEIF model that includes environmental transmission. These results illustrate how phenomenological nonlinear incidence functions can alter epidemic dynamics while retaining a low-dimensional mean-field description.

</details>

### [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
*Jingfeng Pan, Manuel Sch\"urch, Guoye Guan* · `q-bio.QM` · arXiv:2612.15808v1 · relevance 0.10

- **In one sentence**: Frozen embeddings from a pretrained multimodal LLM (Gemma 3 4B), fed text-serialized cell size, age and reporter gene expression (plus optional cell images), are used with lightweight predictors to forecast fate, division timing and future measurements of individual cells in C. elegans embryos, benchmarked against conventional baselines on one wild-type embryo with five cell-level splits.
- **In plain words**: The paper asks whether a large AI language model, normally trained on text and images, can help predict what individual cells in a worm embryo will do next, such as which type of cell they will become and when they will divide. The authors turn each cell's recent history into a short text description, optionally add a picture of the cell, and train simple predictors on top of the model's internal representations. On average across five data splits, this matched the best conventional methods, and adding the image improved the fate predictions.</plain>
<parameter name="why>Worth attention mainly as a benchmark and a test of whether general-purpose language models can be reused for cell-level developmental biology. The text does not show that the approach beats established methods; the reported gains are small and come from one embryo, so its broader usefulness is still open.
- **Background needed**: - C. elegans is a tiny roundworm widely used in developmental biology because its cell lineage is well mapped.
- Time-lapse imaging tracks individual cells over time, recording size, age, and reporter-based gene expression (a fluorescent marker showing a gene is active).
- "Fate" means the cell type a cell eventually becomes; "time to division" is how long until it splits in two.
- A multimodal large language model processes both text and images; "frozen embeddings" are numerical summaries taken from the model without retraining it.
- Lightweight predictors are simple models trained on top of those summaries, used to compare fairly with conventional baselines.
- Train-test splits divide cells into separate sets for fitting and evaluating predictions. · level: intermediate

<details><summary>Original abstract</summary>

Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using cell-resolved time-lapse data from one wild-type embryo and five cell-level train-test splits, we evaluated prediction of terminal fate, time to division and future measurements. Given the same measurements, CellDev-LLM performed comparably to the best conventional baselines: averaged over the five splits, its seven-class fate accuracy was 73.9% (baseline, 73.0%) and its mean absolute error for time to division was 5.50 time points (baseline, 5.55). Adding a segmented image raised fate accuracy to 79.3%. For both tasks, adding cell size and age to gene expression and lengthening the input window improved performance. Together, these tasks and matched baselines provide a benchmark for cell-level developmental prediction with multimodal large language models, in which text and images enter through a single input interface.

</details>

## Epidemiology

### [Recombinant zoster vaccine and the risk of epilepsy in older adults](https://www.medrxiv.org/content/10.64898/2026.12.09.26369918v1)
*Schmick, A.; Schubert, K.-M.; Stattmann, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.09.26369918 v1 · relevance 0.16

- **In one sentence**: A US electronic health record cohort compares seven-year epilepsy incidence in adults aged 60 and older who received the recombinant versus the live zoster vaccine, using a matched design around the 2017 vaccine switch.
- **In plain words**: Shingles vaccines changed in the US in 2017, when a newer non-live version replaced the older live one. This study asked whether people who got the newer shot later had fewer new epilepsy diagnoses over seven years, using patient records. Recipients of the newer vaccine had about a 12% lower hazard (rate of new diagnoses over time), and several checks gave similar results, though some weakened.
- **Why it matters**: If vaccination is linked to lower epilepsy risk, that could matter for preventing late-onset epilepsy in older adults. The authors suggest it may work by reducing known risk factors such as dementia and cardiovascular disease, or by affecting how epilepsy develops, but they say this needs confirmation in prospective studies. The text does not establish causation.
- **Background needed**: - Shingles (herpes zoster) is caused by reactivation of the chickenpox virus; vaccines against it are given to older adults.
- The older zoster vaccine was live (contains weakened virus); the recombinant vaccine is non-live and was introduced in the US in 2017.
- Epilepsy is a condition of recurring seizures; late-onset epilepsy begins in later adulthood.
- Hazard ratio / "hazard": a measure of how quickly new cases occur in one group compared with another; a 12% lower hazard means fewer new diagnoses per unit time.
- Electronic health records: routine clinical data used for research, which can contain coding errors.
- Observational studies can show association but cannot prove the vaccine caused the difference; the authors note the comparison season itself may explain part of the gap, since two live-vaccine seasons also differed by a similar margin. · level: research-level

<details><summary>Original abstract</summary>

The United States replaced the live zoster vaccine with the recombinant vaccine in 2017. Natural experiments of this transition have associated the recombinant vaccine with less dementia and cardiovascular disease, both risk factors for late-onset epilepsy. Using US electronic health records, we compare seven-year epilepsy incidence between adults aged [&ge;]60 years vaccinated with the recombinant vaccine in its first season and matched adults vaccinated with the live vaccine a year earlier. Recipients of the recombinant vaccine had a 12% lower hazard of a new epilepsy diagnosis. Sensitivity analyses addressing vaccine coding, calendar trends and early-vaccinee selection pointed in the same direction, although the association attenuated in some. Two live-vaccine seasons also differed by a similar margin, so part of this difference may reflect the reference season. These findings suggest that the recombinant vaccine may protect against epilepsy, by reducing risk factors or modulating epileptogenesis, which needs confirmation in prospective studies.

</details>

### [Modelling RSV transmission dynamics and impact of immunisation in the tropical north of Western Australia](https://www.medrxiv.org/content/10.64898/2026.12.07.26369904v1)
*Giannini, F.; Hogan, A. B.; Taye, B. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.07.26369904 v1 · relevance 0.06

- **In one sentence**: An age-structured transmission model calibrated to linked hospitalisation data for children under 5 in tropical northern Western Australia estimates how maternal RSVpreF vaccination and nirsevimab could reduce RSV hospitalisations under different seasonal scenarios.
- **In plain words**: Respiratory syncytial virus (RSV) is a common cause of chest infections in babies, and in tropical northern Western Australia its yearly waves are hard to predict. The researchers built a computer simulation of how RSV spreads among young children, fitted it to local hospital records, and tested how well the 2025/2026 vaccine and antibody programme would work if the virus peaked earlier, later, or more or less strongly. They report that the benefit varies with the timing and strength of each season.
- **Why it matters**: Infant RSV programmes are being rolled out in Australia, and the paper gives region-specific estimates for a setting where seasons are irregular and disease burden is high in Aboriginal and Torres Strait Islander children. Its scenario results bear on whether year-round dosing makes sense, though the estimates depend on model assumptions that the text does not fully spell out.
- **Background needed**: - RSV is a virus that commonly causes bronchiolitis and pneumonia in infants and young children.
- Maternal RSVpreF is a vaccine given to pregnant women so that the baby receives protection before birth.
- Nirsevimab is a long-acting antibody given directly to infants to protect them during RSV season.
- A transmission model is a mathematical simulation of how an infection passes between people, grouped by age, used to estimate the effect of interventions.
- "Calibrated" means the model's settings were adjusted so its output matches real observed case counts.
- Temperate regions have RSV peaks in winter; tropical regions like northern WA show less regular timing.
- The text reports results as percentage reductions in hospitalisations, with ranges for different scenarios; it does not give absolute case numbers. · level: research-level

<details><summary>Original abstract</summary>

Introduction Respiratory syncytial virus (RSV) activity in tropical northern Western Australia (WA) exhibits less predictable seasonality than in temperate regions where epidemics typically coincide with winter. Variability in epidemic timing and magnitude presents challenges for the design and evaluation of RSV prevention programs. Since 2025, Australia has implemented a hybrid RSV infant immunisation program comprising maternal RSVpreF vaccination and nirsevimab. In WA, nirsevimab is available year-round in the Kimberley and Pilbara to align with local RSV epidemiology. Methods We developed an age-structured dynamic transmission model calibrated to RSV-hospitalisation time series derived from linked administrative data for children under 5 years in northern WA. The model was stratified to account for the higher disease burden experienced by Aboriginal and/or Torres Strait Islander children. Using observed 2025/2026 coverage of RSVpreF and nirsevimab, we evaluated program impact under alternative assumptions regarding the timing and magnitude of seasonal RSV activity. Results Although annual epidemics occur in tropical northern WA, there is substantial variability in timing and magnitude. Under an average seasonal assumption, the model predicted a 45-49% reduction in RSV-hospitalisations in infants <3 months, and an approximately 25% reduction in 3-to-6-month olds. The predicted reduction in hospitalisations of infants aged <3 months decreased to 35-39% under the assumption of low-seasonality, and increased to 62-65% when high-seasonality was assumed. Slight seasonality in nirsevimab uptake resulted in greater reductions in hospitalisations when epidemic peaks occurred later in the year. Conclusion Scenario analysis supports the use of a year-round infant RSV immunisation program in northern WA. However, program benefits are likely to vary yearly depending on the timing and intensity of epidemics, and some older infants may be unprotected when first exposed to peak RSV activity. This study provides region-specific evidence to inform RSV prevention planning and a framework for future evaluations in similar settings.

</details>

## Infectious diseases

### [Effectiveness of typhoid conjugate vaccine among children after national introduction in Malawi: a test-negative design study](https://www.medrxiv.org/content/10.64898/2026.12.09.26370017v1)
*Patel, P. D.; Driscoll, A. J.; Liang, Y. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370017 v1 · relevance 0.09

- **In one sentence**: A test-negative case-control study estimating single-dose typhoid conjugate vaccine (TCV) effectiveness against blood-culture-confirmed typhoid in Malawian children after national rollout in 2023.
- **In plain words**: Typhoid is a serious fever caused by bacteria that spread through contaminated food and water. Malawi began giving a typhoid vaccine to children nationally in May 2023, and this study checked how well one dose worked in real-world conditions in the city of Blantyre. Among 2,998 children with fever, 37 had typhoid confirmed by blood culture; the vaccine was estimated to cut the odds of typhoid by about 59%.
- **Why it matters**: Most earlier vaccine evidence came from controlled trials, so estimates from routine programmes in sub-Saharan Africa are useful for judging whether the vaccine works once it is rolled out. The confidence intervals are wide (roughly 15% to 80% in the main analysis), and the number of cases was small (37), so the figure should be read as a useful early estimate rather than a settled value.
- **Background needed**: - Typhoid: a bacterial infection (Salmonella Typhi) causing prolonged fever; diagnosed by growing bacteria from blood culture.
- Typhoid conjugate vaccine (TCV): a vaccine that trains the immune system against the typhoid bacterium; here a single dose was studied.
- Vaccine effectiveness (VE): how much a vaccine reduces disease in real-world use, usually estimated as (1 minus odds ratio) times 100%.
- Test-negative design: compares vaccination among children who test positive with those who have fever but test negative, which helps account for people who seek care.
- Odds ratio: a ratio comparing the odds of vaccination in cases versus controls.
- Confidence interval: the range within which the true value is likely to lie given the data.
- Catch-up and routine immunisation: one-off campaign for older children plus ongoing vaccination at scheduled visits. · level: intermediate

<details><summary>Original abstract</summary>

Background While randomised trials demonstrate high typhoid conjugate vaccine (TCV) efficacy, post introduction effectiveness estimates remain limited, particularly in sub Saharan Africa. Malawi introduced TYPHIBEV TCV nationally in May 2023 through catch up and routine immunisation. We estimated the effectiveness of a single dose against blood culture confirmed typhoid. Methods We conducted a test negative case control study nested within a prospective facility based surveillance in Blantyre. Children aged 9 months to <15 years at campaign start who presented with fever between 22 June 2023 and 29 May 2025 were included. Cases were blood culture positive for Salmonella Typhi; controls were culture negative for S. Typhi. Vaccine effectiveness (VE) was estimated as (1- odds ratio) x100% using two participant-based samples (TND A and TND B) and one specimen-based sample (TND C). Primary analyses combined documented and caregiver reported vaccination; sensitivity analyses required documentation of vaccination. Findings Overall, 2998 children contributed 3067 specimens; 37 (1{middle dot}2%) were S{middle dot} Typhi positive. Vaccination coverage was lower among cases than controls (27{middle dot}0% vs 47{middle dot}3%). In the primary specimen based analysis, VE was 58{middle dot}8% (95% CI 14{middle dot}5-80{middle dot}1) and remained similar after adjustment (59{middle dot}3%, 95% CI 15{middle dot}5-80{middle dot}4). Estimates were consistent across primary participant based analyses (58{middle dot}5%, 95% CI 13{middle dot}9 - 80{middle dot}0 for TND A; 58{middle dot}5%, 95% CI 14{middle dot}0 - 80{middle dot} 0 for TND B). In sensitivity analyses restricted to documented vaccination, VE was 79{middle dot}5% (95% CI 32{middle dot}2 - 93{middle dot}8). TCV was not associated with bacteraemia caused by pathogens other than S{middle dot} Typhi. Interpretation A single TCV dose protected against culture confirmed typhoid under programmatic conditions, supporting continued TCV introduction and routine post introduction monitoring in high burden settings.

</details>

### [malariafwd: a genetically explicit forward simulator of Plasmodium vivax transmission with known parasite genealogies](https://www.medrxiv.org/content/10.64898/2026.12.09.26370038v1)
*Ruybal-Pesantez, S.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370038 v1 · relevance 0.08

- **In one sentence**: malariafwd is an R package that runs forward simulations of Plasmodium vivax transmission, tracking meiotic recombination in mosquitoes and the accumulation and reactivation of hypnozoite lineages in humans, while recording each parasite's origin and genealogy.
- **In plain words**: This is a software tool for building computer simulations of how the malaria parasite Plasmodium vivax spreads between people and mosquitoes. Because the simulated parasites are labelled with where they came from, researchers can trace their family trees and see how dormant liver-stage parasites shape infections. The text describes it as a way to test genomic surveillance methods when the true answer is known.
- **Why it matters**: Real parasite samples rarely show their full ancestry, so a simulator where the true genealogy is known can help check whether analysis methods work. The text does not report validation results or specific findings, so its practical impact is best judged from the full paper.
- **Background needed**: - Plasmodium vivax is a malaria parasite that can stay dormant in the liver as hypnozoites, which can later reactivate and cause new infections.
- Forward simulation means generating synthetic populations step by step over time, rather than fitting a model to existing data.
- Meiotic recombination is the shuffling of parental genetic material that happens when the parasite reproduces in mosquitoes.
- A parasite genealogy is the family tree showing which parasites descended from which.
- Genomic surveillance uses genetic sequencing of parasite samples to track transmission and drug resistance.
- R is a widely used programming language for statistics; this is a package (add-on library) for it. · level: research-level

<details><summary>Original abstract</summary>

malariafwd is an R package for forward simulation of Plasmodium vivax transmission and genome-wide parasite ancestry, linking meiotic recombination in mosquitoes with the accumulation and reactivation of genetically explicit hypnozoite lineages in humans. By recording the origin and genealogy of each parasite, malariafwd enables users to examine infection histories, trace parasite genealogies and generate marker genotypes to investigate how dormancy and transmission shape infection burden and parasite relatedness, or to evaluate genomic surveillance methods under known simulated conditions.

</details>

## Public and global health

### [Evaluating Screening and DoxyPEP Interventions for Syphilis-HIV Co-infection in Men Who Have Sex with Men in Los Angeles County](https://www.medrxiv.org/content/10.64898/2026.12.08.26369935v1)
*Liang, C.; Miyashita Ochoa, A.; Avendano, A. C. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.08.26369935 v1 · relevance 0.07

- **In one sentence**: A calibrated individual-level simulation of Los Angeles County men who have sex with men compares outreach syphilis screening, doxycycline post-exposure prophylaxis (DoxyPEP) expansion, their combinations, and care-engagement-targeted strategies on early syphilis and HIV infections averted and health-sector costs from 2027 to 2035.
- **In plain words**: Syphilis is a sexually transmitted infection that is still common among men who have sex with men in the United States, and Los Angeles County has the largest such population of any U.S. county. The authors used a computer model of people's sexual health, infections, testing and treatment to ask which extra prevention steps would prevent the most syphilis and HIV cases and at what cost. They found that expanding screening and giving a short antibiotic after sex (DoxyPEP) both cut projected cases, with DoxyPEP cheaper per syphilis case averted and screening generally cheaper per HIV infection averted, while combining them prevented the most cases at the highest cost.
- **Why it matters**: Decisions about how to spend limited STI prevention budgets are being made now, as DoxyPEP enters routine practice. The paper's trade-offs between preventing syphilis and preventing HIV, and between targeting people in care versus not in care, may inform similar choices elsewhere, but the results are specific to a model calibrated to Los Angeles County and depend on uncertain future transmission and outreach costs.</why>
<parameter name="background">- Syphilis: a bacterial STI; early stages are treatable with antibiotics, and it shares transmission networks with HIV.
- HIV: a virus that weakens the immune system; infection is lifelong without treatment.
- DoxyPEP: taking doxycycline, an antibiotic, after sex to reduce the chance of bacterial STIs.
- Individual-level dynamic simulation: a model that tracks each simulated person over time, including infection, testing, treatment and care.
- Calibration: adjusting a model until its output matches real surveillance data.
- Cost per case averted: extra spending divided by the number of cases prevented compared with doing nothing.
- Uncertainty interval (UI): the range of plausible values given model uncertainty.
- Care engagement: whether a person is in ongoing contact with HIV or health care.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Background Syphilis incidence remains high among men who have sex with men (MSM) in the United States, and Los Angeles County (LAC) has the largest MSM population of any U.S. county, making it a priority setting for syphilis control. As doxycycline post-exposure prophylaxis (DoxyPEP) enters sexually transmitted infection (STI) prevention practice, expanding syphilis screening and DoxyPEP is a timely policy question with uncertain health and economic effects. Because syphilis and HIV share transmission networks and care pathways, we evaluated alternative syphilis prevention strategies using an integrated HIV-syphilis modeling framework. Methods and Findings We used an individual-level dynamic simulation model that captured HIV and syphilis prevention, transmission, disease progression, screening, diagnosis, treatment, and care engagement among MSM in LAC, and was calibrated to local surveillance data. We evaluated outreach screening expansion, DoxyPEP expansion, their combinations, and strategies targeted by care engagement status from 2027 through 2035. Outcomes included cumulative early syphilis cases and HIV infections averted and incremental costs from the health care sector perspective in 2024 US dollars. Under the status quo, the model projected 20,340 (95% uncertainty interval [UI]: 19,894 to 20,776) early syphilis cases and 9,009 (95% UI: 8,989 to 9,029) HIV infections from 2027 through 2035. Outreach screening of 4,000 to 12,000 additional MSM per month averted 7,093 to 13,951 early syphilis cases and 243 to 474 HIV infections, at incremental costs of $107.1 million to $260.6 million. DoxyPEP expansion (6- to 18-fold increases in initiation probability) averted 5,107 to 11,282 early syphilis cases and 60 to 173 HIV infections, at incremental costs of $37.1 million to $116.0 million ($7,264 to $10,286 per early syphilis case averted). Combined strategies averted the most, up to 16,149 (79%) early syphilis cases, at an incremental cost of $357.8 million. Additional HIV treatment accounted for 43% to 55% of the incremental cost of screening expansion. Targeting interventions to individuals engaged in care yielded the lowest costs per early syphilis case averted among main interventions ($5,396 for 12-fold DoxyPEP expansion and $5,975 for outreach screening of 8,000 MSM per month). However, at equal screening volumes, targeting individuals not engaged in care averted more early syphilis cases (11,731 versus 8,652) and HIV infections (424 versus 62). Main limitations include LAC-specific calibration and uncertainty in future transmission intensity and outreach costs. Conclusions In this model-based evaluation, expanding syphilis screening and DoxyPEP reduced projected early syphilis cases and HIV infections, but their economic performance differed by prevention objective and target population. DoxyPEP expansion had lower costs per early syphilis case averted than untargeted screening, whereas screening generally had lower costs per HIV infection averted. Combined strategies achieved the greatest reductions at higher costs. These allocation decisions recur across high-burden settings, so the modeling framework and the trade-offs identified here may inform prevention prioritization in other jurisdictions after local recalibration, helping decision-makers act under care delivery and budget constraints.

</details>

### [The hidden cost of free care: catastrophic out-of-pocket expenditure for outpatient care at a public tertiary hospital in Pakistan](https://www.medrxiv.org/content/10.64898/2026.12.07.26369826v1)
*Awan, P.; Ara, H.; Awan, S. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.07.26369826 v1 · relevance 0.06

- **In one sentence**: A cross-sectional survey of 234 outpatients at a major public tertiary hospital in Islamabad quantifies catastrophic, regressive out-of-pocket costs per visit and low awareness of the hospital's financial-aid programme.
- **In plain words**: Public hospitals in Pakistan are supposed to be free, but patients often pay a lot themselves. This study surveyed 234 outpatients at one large public hospital in Islamabad about what a single visit cost them, including medicines, tests, and time spent. The typical visit cost about PKR 8,300, roughly a fifth of a household's monthly income, and most of that went to medicines and diagnostic tests.
- **Why it matters**: It gives concrete figures on how "free" public care still creates financial hardship and shows that the hospital's own financial-aid programme is almost unknown to patients, which bears on universal health coverage goals. The study covers one hospital in one city, so the results may not generalise to other facilities in Pakistan.
- **Background needed**: - Out-of-pocket (OOP) cost: money patients pay directly, rather than through insurance or the state.
- Catastrophic expenditure: a common health-finance threshold where a health cost exceeds a set share of income; the study uses 10% and 25% of monthly income.
- Regressive payment: a cost that takes a larger share of income from poorer households than from richer ones.
- Concentration, Gini and Kakwani indices: standard inequality measures; a negative Kakwani index means the burden falls more heavily on the poor.
- Gamma GLM and quantile regression: statistical models used to explain cost differences; sensitivity analyses test whether outliers or time valuation change the conclusions.
- Universal health coverage (UHC): the goal that everyone can use needed health services without financial hardship.
- Tertiary hospital: a large specialist referral hospital. · level: intermediate

<details><summary>Original abstract</summary>

Public hospitals in Pakistan are nominally free, yet patients routinely pay out of pocket for care. We quantified the out-of-pocket (OOP) cost of a single outpatient visit at a major public tertiary hospital. We assessed how the burden is distributed across household income and examined awareness of the facility's financial-aid programme. In a cross-sectional study at the outpatient department of the Pakistan Institute of Medical Sciences (PIMS), Islamabad, 234 attendees were surveyed on itemized visit costs (medicines, diagnostics, other), total time at the facility, household income and experience, plus in-depth interviews. Income-related inequality was measured with concentration, Gini and Kakwani indices. The share of visits exceeding catastrophic-expenditure thresholds (10% and 25% of monthly income) was computed; and OOP cost was modelled with a gamma (log-link) generalized linear model and median quantile regression, with sensitivity analyses on outliers and time valuation. The median OOP cost of one visit was PKR 8,300 (IQR 4,525-14,300), equivalent to 19% of median monthly household income, and was dominated by medicines (median PKR 5,000) and diagnostic tests (PKR 3,000). A single visit exceeded 10% of monthly household income for 75% of patients and 25% for 36%. Payments were regressive: roughly flat in absolute terms (concentration index +0.08, 95% CI-0.01 to +0.17) but regressive against unequal incomes (Kakwani index-0.105, 95% CI-0.20 to-0.01), with the poorest spending a median 23% of monthly income per visit versus 10% for the richest. Administrative friction was large in time (median 5.5 hours) but minor in money (about PKR 800). Strikingly, 99.6% were unaware PIMS operates a financialaid programme, and none had applied. A nominally free public hospital visit imposes catastrophic, regressive OOP costs its own financial-protection mechanism fails to reach. Publicizing financial aid and closing medicine and diagnostic supply gaps should be central to the universal-health-coverage agenda.

</details>

## Psychiatry and neurology

### [A Multi-Cohort Modeling Framework for Parkinson's Disease Motor Progression Using Hoehn & Yahr Staging](https://www.medrxiv.org/content/10.64898/2026.12.06.26369716v1)
*Jones, L.; Kuznetsov, N.; Markopolou, K. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369716 v1 · relevance 0.10

- **In one sentence**: An exploratory multi-cohort study that uses time to reaching Hoehn & Yahr stage 3 as an outcome to model motor progression in Parkinson's disease, pooling 38 cohorts from the GP2 consortium with logistic and Cox models and meta-analysis.
- **In plain words**: Parkinson's disease worsens at different speeds for different people, and doctors use a simple 1-to-5 scale (Hoehn & Yahr) to rate how far along someone is. This study pooled data from many research groups, about 14,250 people in total, to see how age, sex and years since diagnosis relate to when people reach stage 3, a point where daily function becomes more affected. The authors report that whether patients were on or off their medication made no significant difference to time to stage 3 in early disease, and that age showed very different effects across cohorts.
- **Why it matters**: Reliable ways to measure how fast Parkinson's progresses matter for choosing patients for clinical trials and for later genetic studies. The paper is framed as exploratory and proposes a modeling approach, so its value depends on whether the approach holds up in other datasets; the abstract alone does not show that.
- **Background needed**: - Parkinson's disease is a progressive brain disorder that mainly affects movement, such as tremor, stiffness and slowness.
- Hoehn & Yahr (HY) is a rough staging scale from stage 1 (one side of the body) to stage 5 (needing a wheelchair or bed).
- Stage 3 (HY3) marks a noticeable loss of balance and independence, and is used here as a milestone.
- GP2 and PPMI are large research databases of people with Parkinson's.
- Logistic regression estimates the chance of an outcome at one point in time; Cox models estimate how quickly an event happens over time.
- Meta-analysis combines results from several studies; I-squared measures how much the studies disagree beyond chance (88.8% here is high). · level: research-level

<details><summary>Original abstract</summary>

Objective Using the Hoehn & Yahr (HY) staging scale, we sought to evaluate the longitudinal trajectory of HY staging following motor symptom onset and diagnosis and identify critical variables for robust analysis of clinical disease progression. The broader aim of this exploratory analysis is to identify reproducible approaches for motor progression modeling and provide insight into patient stratification that can facilitate participation in clinical trials. Background Motor progression in Parkinson's disease is heterogeneous, and factors influencing patient trajectories are not well characterized. Reaching HY Stage 3 (HY3) is a time-sensitive marker for PD functional status, thus making it a useful clinical outcome to monitor progression. A reproducible modeling framework for motor progression utilizing HY3 as an endpoint has not yet been established. Methods 38 cohorts with a total of 14,250 individuals with Hoehn & Yahr scores and clinical data in GP2 Release 12 were available for assessment. We validated HY3 as a clinically meaningful outcome in our models, and assessed its robustness against medication effects by measuring time-to-HY3 differences between medication ON and OFF states in PPMI data. To assess whether critical variables such as age, sex, and disease duration are associated with a higher probability of a HY3 outcome, we performed logistic regression on cross-sectional data. Cox proportional hazard models were used to determine which of these variables influence disease progression. A total of 31 cohorts and 13,727 individuals were analyzed in the cross-sectional model while 16 cohorts with 6,936 were analyzed in the longitudinal model. Final models were selected via a multivariate meta-analysis, excluding non-significant terms. Results There was no significant difference in time-to-HY3 between ON and OFF states suggesting that medication status has a limited impact on the HY3 outcome in early disease. In the logistic regression analysis, age, sex, and disease duration were significant with low heterogeneity. The squared terms for age and disease duration were also significant indicating a non-linear pattern at baseline. In Cox proportional hazard models, age and disease duration at baseline were significantly associated with time to HY3, but the effect of age showed heterogeneity across cohorts (I-squared = 88.8%), and was therefore not suitable for pooled cross-cohort analyses. Conclusion We found that for a baseline severity analysis, HY3 could be analyzed by a model with age, sex and disease duration plus squared terms of age and disease duration in a pooled single-model analysis. In contrast, for longitudinal analysis, the base model of age, sex and disease duration without a higher order term is sufficient, but should be analyzed at a cohort-level. The analytical framework established by this study using a relatively stable clinical outcome such as HY3 is designed to be transferable to multi-ancestry, multi-cohort consortia to enable reliable motor progression modeling for downstream genetic analyses.

</details>

### [LSVT BIG Combined with Repetitive Transcranial Magnetic Stimulation for Gait Function and Neuroplasticity in Parkinson's Disease: A Randomized Controlled Trial](https://www.medrxiv.org/content/10.64898/2026.12.06.26369768v1)
*Xu, X. J.; Wei, X. C.; Qi, L. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369768 v1 · relevance 0.10

- **In one sentence**: A single-centre, single-blind randomised trial (60 Parkinson's patients, per-protocol n=55) comparing LSVT BIG gait training with or without 10 Hz rTMS over motor cortex, with 3-month follow-up and behavioural, muscle and brain-imaging measures, reporting larger and more durable gait gains with the combination but without a sham rTMS control.
- **In plain words**: Walking problems are among the hardest symptoms of Parkinson's disease to treat. This study tested whether adding gentle magnetic brain stimulation (rTMS) to a standard big-movement exercise programme (LSVT BIG) helps people walk better and keep those gains. Patients who got both did better than those who got exercise alone, and the gains held up three months later, though the authors call the findings preliminary.
- **Why it matters**: Gait problems respond poorly to current treatments, so a way to make training gains last longer would matter if it holds up. The paper links walking changes to brain activity and muscle coordination, which may help explain the mechanism, but the lack of a sham stimulation control and the single hospital limit how much weight the result can bear.
- **Background needed**: - Parkinson's disease: a brain disorder affecting movement, partly from loss of dopamine-producing cells.
- Gait disturbance: slowed, shuffling or freezing walking, which often resists medication.
- LSVT BIG: an intensive exercise programme that trains large, forceful movements.
- rTMS (repetitive transcranial magnetic stimulation): a magnetic coil placed on the scalp that repeatedly stimulates a brain area; here 10 Hz over the motor cortex.
- Motor cortex and supplementary motor area: brain regions that plan and start movement.
- Surface EMG: electrodes on the skin that record muscle activity; co-contraction means opposing muscles firing together, which wastes effort.
- fNIRS: a light-based method that tracks blood oxygen changes as a proxy for brain activity.
- Per-protocol vs intention-to-treat: analysing only those who completed the study versus everyone originally randomised.
- Single-blind: participants or assessors are masked to group, but here training was unblinded. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background: Gait disturbance is among the most disabling and treatment refractory motor symptoms of Parkinson's disease (PD). Stand alone LSVT BIG improves amplitude and gait performance, yet its benefits often attenuate after training ends, and the program does not directly address the cortical circuit dysfunction that underlies disordered locomotion. Repetitive transcranial magnetic stimulation (rTMS) offers a top down means of priming the motor cortex, but whether pairing it with LSVT BIG produces genuinely synergistic, durable effects has not been tested. Objective: To evaluate the efficacy, 3 month durability, and neurophysiological correlates of LSVT BIG combined with rTMS, versus LSVT BIG alone, in PD patients with gait dysfunction, using a multimodal "behavior~muscle~brain" assessment platform. Methods: In this prospective, single blind, randomized controlled trial conducted at the rehabilitation department of a single Chinese hospital, 60 patients with idiopathic PD (Hoehn~Yahr stage 2~3) were randomized 1:1 to LSVT BIG plus rTMS (10 Hz, 100% resting motor threshold, M1 and supplementary motor area, 1,200 pulses per side per session) or LSVT BIG alone; both groups trained 5 days per week for 8 weeks and were followed for 3 months. Clinical scales, three dimensional gait analysis, surface electromyography, and functional near infrared spectroscopy were administered at baseline, post intervention, and follow up. The reported outcome statistics are based on the per protocol completer set (28 experimental, 27 control); intention to treat analysis with last observation carried forward imputation was performed for the primary outcome as a sensitivity check. Results: Both groups improved, but the combined intervention produced larger gains in motor function, balance, mobility, and freezing of gait, with large between group effect sizes for UPDRS III at post intervention and further separation at follow up . Gait speed, stride length, and hip range of motion improved more in the experimental group, together with lower muscle co contraction and higher M1 and SMA oxygenated hemoglobin during walking . Gait gains correlated moderately with both cortical activation and reduced co contraction . Experimental group benefits remained stable at 3 months, whereas control group gains attenuated significantly. Only mild, self limiting headache (n = 3) and dizziness (n = 2) occurred in the experimental group. Conclusion: Adding rTMS to LSVT BIG yielded superior and more durable gait outcomes accompanied by coherent cortical and neuromuscular changes, supporting a central~peripheral closed loop framework for PD locomotor rehabilitation. Given the single center design, the unblinded nature of training, and the absence of a sham rTMS comparator, these findings should be read as hypothesis generating pending multi center, sham controlled confirmation. Keywords: Parkinson's disease; LSVT BIG; repetitive transcranial magnetic stimulation; gait disorder; neuroplasticity; functional near infrared spectroscopy; surface electromyography; multimodal rehabilitation

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Simple linear models match automated machine learning and a tabular foundation model for detecting cognitive impairment from routine clinical data](https://www.medrxiv.org/content/10.64898/2026.12.09.26370043v1)
*Cobo-Arroniz, M.; Cole, J. H.; Wyllie, D. M. J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26370043 v1 · relevance 0.11

- **In one sentence**: On NHANES data (n=3,014 adults aged 60+), a tabular foundation model (TabPFN), an AutoML search over thousands of pipelines, and 12 default classifiers all performed about the same as simple linear models for flagging cognitive impairment (Digit Symbol Substitution Test below 44), with sociodemographic predictors dominating.
- **In plain words**: Researchers asked whether fancy automated machine learning tools beat simple statistical models at spotting possible cognitive impairment in older adults, using routine survey health data. They found that a simple linear model did as well as the advanced options, and the automated search mostly chose such simple models. The strongest signals were education, age, race and ethnicity, income relative to poverty level, and sex, not only biological markers.
- **Why it matters**: It is a useful reality check that complex models may not add accuracy on routine clinical data, which matters for cost and transparency in screening tools. The finding that social factors drive the prediction raises fairness questions, since a screening tool may partly reflect education and income rather than cognition alone.
- **Background needed**: - Cognitive impairment: reduced memory or thinking ability; here defined by a score on a timed symbol-matching test (Digit Symbol Substitution Test) below 44.
- NHANES: a large US national health survey (2011-2014) that combines questionnaires, body measurements and lab tests.
- Balanced accuracy: average of the rate of correctly caught cases and correctly cleared non-cases, useful when groups are unequal in size.
- AutoML: software that automatically tries many machine learning pipelines and picks the best.
- TabPFN: a pretrained model for spreadsheet-style (tabular) data, used here without task-specific training.
- Linear models (logistic regression, linear SVM): simple models that weight each predictor and add them up.
- Stacked ensemble: a model that combines the predictions of several other models.
- Shapley values (SHAP): a method for estimating how much each input variable contributes to a prediction.
- Corrected resampled t-test: a significance test that accounts for overlapping repeated train/test splits. · level: intermediate

<details><summary>Original abstract</summary>

Background: Automated machine learning and tabular foundation models are increasingly used for clinical prediction, but it is unclear whether they improve on simple models for detecting cognitive impairment from routine clinical data. Methods: We studied 3,014 adults aged 60 years or older from the National Health and Nutrition Examination Survey (2011-2014). Cognitive impairment was defined as a Digit Symbol Substitution Test score below 44, and 41 demographic, socioeconomic, anthropometric and laboratory variables were used as predictors. We compared AutoML-Multiverse, which searches thousands of machine learning pipelines, the tabular foundation model TabPFN, 12 default classifiers and a stacked ensemble of default classifiers across 100 resampling runs with identical train/test splits. We also examined pipeline selection, error overlap and feature importance with Shapley additive explanations. Results: Balanced accuracy was practically identical for TabPFN (0.763), logistic regression (0.761), a linear support vector machine (0.760) and AutoML-Multiverse (0.759); none of these differences was significant with a corrected resampled t-test. AutoML-Multiverse selected a linear classifier in 94% of runs and never formed an ensemble of more than one model. AutoML-Multiverse, the linear support vector machine and TabPFN shared 72% of their errors and relied on the same main predictors: education, age, race and ethnicity, poverty-to-income ratio and sex. Conclusion: Simple linear models matched a tabular foundation model, and automated machine learning selected such models without an a priori choice of algorithm. The dominance of sociodemographic predictors suggests that the outcome reflects educational and social factors as well as cognition, with implications for fair screening.

</details>

### [Measurement of performance bias in an AI based Type II Diabetes co-morbidity decision support tool](https://www.medrxiv.org/content/10.64898/2026.12.04.26369667v1)
*Ryan, P.; Ozturk, B.; Fearnley, L. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369667 v1 · relevance 0.04

- **In one sentence**: A test of an AI tool for predicting co-morbidities in Type II diabetes patients found higher false positive and false negative rates for the most deprived patient group, with the gap appearing larger when missing data was filled in by imputation.
- **In plain words**: This study asks whether an AI tool that helps doctors spot other conditions in people with Type II diabetes works equally well for patients from poorer and wealthier areas. The researchers split test patients into the most deprived and the more affluent groups, then counted how often the tool wrongly flagged or missed conditions in each. The tool made more of these errors for the most deprived patients, and the gap was bigger when the model was trained on data with missing values filled in.
- **Background needed**: - Type II diabetes: a long-term condition where the body does not use insulin well; it often comes with other conditions (co-morbidities).
- Decision support tool: software that suggests possibilities to a clinician, who still makes the decision.
- Machine learning model: a program that learns patterns from past patient records to make predictions.
- False positive: the tool flags a condition that is not there. False negative: the tool misses a condition that is there.
- Index of Multiple Deprivation (IMD): a UK measure of how deprived an area is, based on income, employment, health, and other factors.
- Data imputation: filling in missing values with estimated ones so a model can use more records.
- Algorithmic bias: when a system performs systematically worse for some groups of people. · level: intermediate

<details><summary>Original abstract</summary>

ObjectiveTo determine whether an AI-based Type II diabetes (T2D) co-morbidity decision support tool exhibited bias for patients with different socio-economic backgrounds. Methods and AnalysisTraining and test data was extracted including information on the Index of Multiple Deprivation (IMD) for T2D patients. Test sets were divided across two groups of the most deprived and more affluent patients. Two different versions of the AI model were created, one used data imputation to compensate for missing data across a large data set, the second used a much smaller number of complete records. Tests were run for both models to measure the false positive (FP) and false negative (FN) rates across both patient groups. ResultsTests indicated that the most deprived patients had a higher proportion of FP and FN predictions i.e., worse performance for those patients. The bias appeared greater when using data imputation. ConclusionsA plausible AI model with good performance can hide different error rates across different deprivation groups, leading to less accurate diagnoses hence less positive outcomes for one group of patients. Transparency about the AIs uneven performance should be provided to clinicians and patients prior to deployment. Improvements in data collection, particularly for more deprived patients, could increase training data available, thus reducing the need for imputation and, hence, the risk of bias. Key MessageO_ST_ABSWhat is already known on this topicC_ST_ABSO_LIThe performance of Artificial Intelligence (AI) and Machine Learning (ML) systems is dependent on the quality of training data used for its development. Imbalanced data can lead to bias, meaning the AI has better performance for some demographics than others. C_LI What this study addsO_LIThe study demonstrated that the AI tool had a measurably poorer performance for patients with a background of higher deprivation in testing. The use of data imputation may inflate the rate of bias. C_LI How this study might affect research, practice or policyO_LIProvides a method for quantitative assessment of bias, supporting transparency about known risks and bias to inform clinicians, patients and decision makers. Data collection practice could be improved to reduce the problems of missing data. C_LI

</details>

## Econometrics and applied economics

### [Analytical Average Treatment Effect Bounds with Outcome-Dependent Instruments](https://arxiv.org/abs/2612.17164)
*Santiago Acerenza, Ot\'avio Bartalotti, Hannah Wich et al.* · `econ.EM` · arXiv:2612.17164v1 · relevance 0.11

- **In one sentence**: The paper derives explicit, analytical bounds on the average treatment effect when the instrument is allowed to relate to potential outcomes within each treatment-resistance type, using known directional restrictions and, for discrete instruments, monotone assumptions on average potential outcomes.
- **In plain words**: Researchers often want to know how much a treatment changes outcomes, but people who are offered an instrument (such as a nudge or an encouragement) do not always follow through, which muddies the comparison. This paper studies a setting where the instrument can be linked to outcomes within groups of people who respond the same way to treatment, and it shows how to compute a range of plausible values for the average effect rather than a single point. The bounds come from simple formulas that need no assumed dependence structure between variables and no numerical optimization.
- **Why it matters**: Bounds that stay valid under weaker assumptions than standard instrumental-variable methods can be useful when the usual exclusion requirement is doubtful. The text does not show empirical applications or comparisons with other methods, so its practical reach is unclear from this description alone.
- **Background needed**: - Instrumental variable (IV): a variable that nudges people toward treatment but is meant to affect outcomes only through that nudge.
- Treatment resistance / latent type: an unobserved trait describing how a person responds to the instrument's push toward treatment.
- Potential outcomes: the result a person would have under treatment and without it; only one is ever observed.
- Average treatment effect (ATE): the average difference between those two outcomes across the population.
- Marginal treatment effect (MTE): the effect for people at a particular level of resistance.
- Partial identification / bounds: estimating a range of possible values instead of one exact number, when data cannot pin it down.
- Copula: a mathematical device for describing how two variables depend on each other; the paper avoids needing one. · level: research-level

<details><summary>Original abstract</summary>

We study instruments that are independent of latent treatment resistance but remain associated with potential outcomes within resistance type. Known directional restrictions then yield outer bounds on the average treatment effect. With continuous variation, the treated and untreated local instrumental variable components bound diagonal marginal responses and hence the marginal treatment effect from above or below. With discrete variation, average potential outcomes are additionally assumed to move in a known direction with resistance, extending local response bounds to the full population. The analytical bounds are explicit and require neither copula specification nor functional set optimization; an optional refinement imposes all observed discrete outcome levels.

</details>

### [Robust US climate migration projections from a multi-disciplinary model comparison](https://arxiv.org/abs/2612.15701)
*Tom Bearpark, Jordan Rosenthal-Kay, Nic Choquette-Levy et al.* · `econ.GN` · arXiv:2612.15701v1 · relevance 0.08

- **In one sentence**: A multi-approach ensemble comparing causal-inference, agent-based, gravity and general-equilibrium models of temperature-driven US state-to-state migration, finding broad agreement on the size of warming-driven redistribution but disagreement on which states and corridors are affected, with researcher implementation choices contributing more variance than statistical uncertainty.
- **In plain words**: The paper asks how a warming climate will shift where Americans live, moving people between states. Four different modelling traditions from economics and related fields were run side by side, using over a hundred models each. They broadly agree that roughly 2°C of warming would move between about half a million and two million people from hot states to cold ones over 25 years, but they disagree about which specific states and routes absorb those moves.
- **Why it matters**: Climate-driven migration projections are used in policy and planning, and this paper shows how much of their spread comes from analysts' modelling choices rather than from the data or the core approach. The framework is offered as a reproducible way to separate robust findings from method-specific ones, and the authors suggest it could extend to other regions and hazards. Its practical influence on planning is not something the text establishes.
- **Background needed**: - Climate migration: people moving in response to heat, drought or other climate stresses.
- Causal inference: statistical methods that try to estimate the effect of one factor (temperature) on an outcome (moves) rather than just correlation.
- Agent-based model: a simulation where many simulated individuals or households follow rules and their interactions produce aggregate patterns.
- Gravity model: a standard approach that predicts flows between two places from their sizes and the distance or costs between them.
- General equilibrium model: an economic model in which prices and markets adjust together across the whole economy.
- Model ensemble / intercomparison: running many versions of several models to see where they agree and where they diverge.
- Statistical uncertainty: the sampling noise in estimates, which studies usually report; the paper compares it with researcher choices. · level: research-level

<details><summary>Original abstract</summary>

How will climate change reshape migration patterns? Different disciplines answer this question with different modelling assumptions, and often reach divergent results. Here, we present a systematic intercomparison of four leading approaches to modelling climate migration: causal inference, agent-based, gravity, and general equilibrium. We introduce a conceptual framework that nests the four approaches as estimators of a common target, and use it to produce the first multi-approach ensemble projection of temperature-driven internal migration across U.S. states, built from over one hundred models per approach. Despite their structural differences, the approaches agree on the pattern and magnitude of warming-driven redistribution. Under roughly 2C of warming, climate change moves between half a million and two million people from hot states to cold ones over a 25-year horizon. However, the models disagree over which states and corridors carry them. Residual disagreement is dominated by researcher implementation choices: these contribute as much variance as the choice of approach and roughly twice as much as statistical uncertainty, the only source that studies conventionally report. Our framework offers a transparent, reproducible way to identify the characteristics of climate migration that are robust across modelling traditions. Like the intercomparison efforts that transformed climate and crop science, it can be extended to other regions, hazards beyond heat, and new modelling approaches.

</details>

## Economic theory

### [Social influence and collective wisdom in sequential estimation](https://arxiv.org/abs/2612.17048)
*Marina Kontalexi, Alexandros Gelastopoulos, Pantelis P. Analytis* · `cs.SI` · arXiv:2612.17048v1 · relevance 0.08

- **In one sentence**: A theoretical and experimental study showing that in sequential estimation tasks, displaying the mean of past responses leads to a unique equilibrium with no loss of collective accuracy, whereas displaying the median yields path-dependent equilibria and can degrade crowd performance when many people copy the signal, with excluding copiers from the displayed signal proposed as a fix.
- **In plain words**: This paper asks when seeing other people's answers makes a group's combined guess worse. The authors build a general model of people who update their own estimate using a shared summary of earlier answers, and they test predictions on data from a large experiment covering 399 estimation tasks. They report that when many people simply copy the displayed median, the group settles quickly on a shared answer and its accuracy drops noticeably; a simple fix is to leave out the answers of people who only copied the signal before showing the summary.
- **Why it matters**: It speaks to a practical concern about crowds that see each other's answers, such as online ratings, forecasts and polls, where a common summary can quietly erase the independent information the crowd would otherwise provide. The text does not say how far the proposed correction would work outside the experiment, so its wider applicability is unclear.
- **Background needed**: - Collective wisdom: the idea that the average of many independent guesses is often more accurate than most individual guesses.
- Social influence: people revising their answers after seeing others' answers, which can reduce the independence that makes crowds accurate.
- Sequential estimation: people answer one after another, each able to see a summary of earlier answers.
- Mean vs. median: the mean is the arithmetic average; the median is the middle value when answers are sorted. The median is less sensitive to extreme answers.
- Equilibrium: a state where further rounds of revision no longer change the group's answer.
- Path-dependent: the final result depends on the order or history of answers, not only on the underlying facts. · level: research-level

<details><summary>Original abstract</summary>

Social influence is widely believed to undermine collective wisdom in sequential decision making, yet so far we lack a theoretical account of when it does so in estimation settings. Here, we develop a general framework for studying how the aggregate signal shown to people affects the accumulation of collective wisdom in sequential estimation. We prove that social systems displaying the mean of previous responses converge to a unique equilibrium, and collective performance is no worse than if people answered independently. By contrast, social systems displaying the median are path-dependent with a continuum of possible equilibria, the size of which depends only on the proportion of people who copy the signal. We test a set of new predictions for social systems displaying the median using data from a large-scale experiment on crowd wisdom covering 399 estimation tasks. We find that in settings where many people copy the observed median, the social system converges quickly to an equilibrium response and collective performance deteriorates substantially compared with independent responses. We then propose a simple correction that preserves both the social signal and collective performance, namely excluding from the displayed signal the responses of people who simply copied the signal. Our framework allows for arbitrary continuous rules by which people combine their own belief with the social signal and can be extended to other aggregation metrics.

</details>

### [Coarse Learning in Markov Decision Problems](https://arxiv.org/abs/2612.17088)
*Aviman Satpathy* · `econ.TH` · arXiv:2612.17088v1 · relevance 0.05

- **In one sentence**: The paper studies coarse Q-learning in finite communicating Markov decision processes, where a decision maker groups state-action pairs into similarity classes, derives continuous-time learning dynamics whose steady states are smooth Markov valuation equilibria, and characterizes long-run behavior (convergence, cycles, and effects of patience and feedback).
- **In plain words**: The paper asks how a decision maker who lumps similar situations into coarse categories learns the value of her choices over time. She updates each category's value from the reward she actually gets plus her discounted estimate of what comes next, and her own choices determine which situations she sees. The authors show that the resting points of this learning process are well defined equilibria, and that under some feedback conditions learning settles down while under others it can keep cycling.
- **Why it matters**: It connects reinforcement-style learning with bounded or coarse perception in economic models, a link relevant to behavioral and learning theory. The text illustrates applications to adoption of a technology, job markets, medical home visits, and AI benchmarks, but the abstract alone does not show how broadly these results apply.
- **Background needed**: - Markov decision process: a model where an agent picks actions in states, receives rewards, and the state moves according to probabilities.
- Q-learning: a method where an agent learns the value of each state-action pair from experience.
- Coarse choice: treating several similar options as one category, so valuations are assigned per category rather than per option.
- Discounting and patience: future rewards count for less; greater patience means a higher weight on the future.
- Steady state / equilibrium: a configuration where the learning dynamics stop changing; an attracting cycle is a repeating loop that the dynamics converge to.
- Almost-sure convergence: the process settles to the stated outcome with probability one. · level: research-level

<details><summary>Original abstract</summary>

We study coarse Q-learning in finite communicating Markov decision processes. A decision maker partitions state-action pairs into similarity classes and updates the chosen class's valuation using its realized reward and the discounted continuation value she assigns to the next menu. Her stochastic choices shape both the observations she pools today and the states she learns from tomorrow. We derive continuous-time dynamics for valuations and class visit frequencies. Their steady states are precisely the smooth Markov valuation equilibria, which exist at every finite sensitivity. In equilibrium, valuations guide choices, and each valuation equals the expected dynamic payoff conditional on choosing its class under the stationary state distribution those choices induce. As exploration vanishes, a rarely chosen class is assessed where the combined rarity of reaching a state and choosing the class is lowest. This can sustain both adoption and non-adoption of a profitable technology, since infrequent trials primarily reveal what the technology pays a novice. Under self-correcting feedback, as when overtime improves the performance of subsequent regular shifts, learning converges almost surely to a unique equilibrium. In a three-state economy, learning can instead approach a cycle almost surely despite a unique equilibrium. Greater patience can lower long-run reward and, in a two-state job market, destabilize a unique equilibrium and give rise to an attracting cycle. Even when the coarse representation admits the Bellman-optimal policy, learning with a more informative diagnostic can worsen patient outcomes by concentrating home visits on patients already in a flare, and a public benchmark can become less informative about the skills LLMs bring to training as an AI lab learns to fine-tune to it.

</details>

## Game theory and algorithmic economics

### [Policy Gradient Methods for Continuous-Time Linear Quadratic Games](https://arxiv.org/abs/2612.16431)
*Felix Th\"ommes, Lucas G\"unther, Karl Handwerker et al.* · `math.OC` · arXiv:2612.16431v1 · relevance 0.09

- **In one sentence**: The paper formulates three gradient-based policy learning schemes (vanilla, natural, quasi-Newton) for continuous-time linear quadratic games, shows their stationary points are the feedback Nash equilibria, compares convergence numerically, and builds counterexamples with saddle-induced divergence and attracting limit cycles.
- **In plain words**: The paper studies how several decision-makers, each adjusting their strategy over time, can learn a stable outcome when their choices affect each other. It works in continuous time, where changes happen smoothly rather than in steps, and uses a simple class of games in which costs are quadratic and dynamics are linear. The authors report that three learning rules all settle only at the same equilibrium points, compare how fast they converge, and give examples where learning fails to settle: it either diverges or cycles endlessly.
- **Why it matters**: Learning dynamics in multi-agent settings matter for economics, robotics and AI systems where several learners interact. The claim that non-convergence is not just an artifact of discretizing time is the main point of interest, though the text alone does not show how broadly it generalizes beyond the examples given.
- **Background needed**: - Game theory: a setting where several players choose strategies and each one's payoff depends on the others' choices.
- Nash equilibrium: a set of strategies where no player gains by changing alone.
- Feedback strategy: a rule that picks an action based on the current state of the system, not a fixed plan.
- Linear quadratic control: a model where system dynamics are linear and costs are quadratic (squared deviations), which makes analysis tractable.
- Policy gradient: a learning method that adjusts a strategy by moving it in the direction that improves payoff, as in training neural networks.
- Continuous-time vs discrete-time: whether changes happen smoothly over time or in fixed steps.
- Limit cycle and saddle point: behaviours where a learning process circles forever or gets stuck on an unstable point rather than converging. · level: research-level

<details><summary>Original abstract</summary>

This paper presents the vanilla, natural, and quasi-Newton policy gradients for continuous-time linear quadratic games, providing the first formulation of gradient-based adaptation in this setting. We show that all variants share exactly the set of feedback Nash equilibria as their stationary points and complement the theory with a numerical comparison of convergence rates and computational costs. We further construct counterexamples exhibiting saddle-induced divergence and attracting limit cycles known from discrete-time games, demonstrating that such non-convergent phenomena are not artifacts of temporal discretization but inherent to multi-agent gradient-based learning itself.

</details>

### [Don't Differentiate Your Future Self: Deep Learning with Best-Response Gradients for a Markov Perfect Equilibrium](https://arxiv.org/abs/2612.15847)
*Mahdi Ebrahimi Kahou, Lilia Maliar* · `econ.GN` · arXiv:2612.15847v1 · relevance 0.07

- **In one sentence**: The paper uses neural networks trained with a "best-response gradient" (treating the future self's investment rule as fixed while optimizing the current self) to compute Markov perfect equilibria in an optimal growth model with quasi-geometric discounting and in a fish-war dynamic game.
- **In plain words**: The paper looks at a long-standing computing problem: how a society or a person who keeps changing their mind about patience (valuing the near future much more than the distant future) should save and invest over time, when today's self and future selves are effectively playing a game against each other. The authors train neural networks to satisfy the equilibrium condition, and they report that the method reproduces the exact answer where one is known. They also say the same approach works for a second game, a "fish war" in which several players share a fishery.
- **Why it matters**: Computing these equilibria has been hard for about 25 years, so a method that handles them reliably is of interest to economists and game theorists. The text does not show how widely the method will carry over beyond the two models it tests, so its general reach is an open question.
- **Background needed**: - Markov perfect equilibrium: a stable outcome in a repeated game where each player's best choice depends only on the current state, not on history.
- Quasi-geometric (hyperbolic-style) discounting: a way of modeling people who value the next period much more than later ones, so their preferences shift over time.
- Euler equation: a condition from optimal-planning math saying that the cost of saving one more unit now equals its expected payoff later.
- Best-response gradient: the idea of holding the future self's behavior fixed while adjusting the current self, as in a game where each player responds to the others.
- Spectral bias: the tendency of neural networks to learn smooth, low-frequency patterns first; the paper contrasts this with polynomials and splines, which can oscillate.
- Closed-form solution: an exact formula for the answer, used here as a check. · level: research-level

<details><summary>Original abstract</summary>

The optimal growth model with quasi-geometric discounting, as a dynamic game, has resisted reliable computation for a quarter century. We solve it with two ingredients, the best-response gradient and the spectral bias of neural networks. The equilibrium condition, a generalized Euler equation, contains the future self's marginal propensity to invest, the term that reflects the game between the selves. In minimizing the residual of this equation, the best-response gradient takes this term as given, as the current self does. It recovers the closed-form solution where one exists. Ordinary and Chebyshev polynomials and splines oscillate, while neural networks do not, due to their spectral bias. We show the same results hold in another dynamic game, the great fish war.

</details>

## Mathematical finance

### [Exact Simulation of the SABR Model: The General Case](https://arxiv.org/abs/2612.15979)
*Haodong Gao, Siyi Wang* · `q-fin.RM` · arXiv:2612.15979v1 · relevance 0.08

- **In one sentence**: The paper gives an exact Monte Carlo sampling method for the SABR stochastic volatility model under general parameters (with absorbing or reflecting zero boundary), extending earlier exact methods that covered only beta=1 or rho=0.
- **In plain words**: The SABR model is a standard formula used in banking to describe how interest rates and currency exchange rates move, including how their volatility changes. Computers estimate risk by simulating many random future paths from such models, but exact simulation for the general case had stayed unsolved for about twenty years. This paper builds an exact simulation method for the general case by deriving a transform of the needed probability distribution, and it reports that the method beats competing approaches in the cases where exact simulation was previously unavailable.
- **Why it matters**: Risk management and model calibration in interest rate and currency markets rely on simulating this model, so a method that samples it exactly, with errors that can be made as small as wanted, could matter to practitioners. The text does not show how widely it will be adopted, and its claims rest on the authors' numerical experiments.
- **Background needed**: - Monte Carlo simulation: estimating quantities by generating many random samples of a process on a computer.
- Stochastic volatility: a model where the size of random price swings itself changes randomly over time.
- SABR model: a widely used stochastic volatility model with parameters alpha (volatility level), beta (how price level affects volatility), and rho (correlation between the two random drivers).
- Exact simulation: sampling directly from the true distribution rather than from a discretized approximation.
- Absorbing vs. reflecting boundary: what happens when the process hits zero; it either stops there or bounces back.
- Fourier-Laplace transform: a mathematical tool that converts a distribution into a function that is easier to work with; an ordinary differential equation (ODE) is an equation relating a function to its rates of change. · level: research-level

<details><summary>Original abstract</summary>

The stochastic alpha-beta-rho (SABR) model is widely used in interest rate and foreign exchange markets, where practitioners rely on Monte Carlo simulation for risk management and model calibration. The exact simulation of the SABR model has remained an open problem for over two decades since its introduction by Hagan et al. (2002). Cai et al. (2017) proposed an exact simulation method when the elasticity $\beta=1$ or the correlation $\rho=0$; otherwise, their method serves as an interesting approximation. In this paper, we provide a complete solution to this problem by developing an exact simulation method under general parameter settings, with either the absorbing or the reflecting boundary condition at zero. We construct a Fourier-Laplace transform of the conditional distribution function required for sampling and derive an exact formula for the resulting transform by solving a second-order linear ordinary differential equation (ODE). We quantify various sources of error that are conventionally treated as negligible in the exact simulation literature, and theoretically show that their combined effect can be easily made arbitrarily small. The numerical experiments demonstrate that our method outperforms other competing simulation methods when the exact simulation of the SABR model has previously been unavailable.

</details>

### [Robust Stochastic Optimization in Diffusion Markets](https://arxiv.org/abs/2612.16151)
*Jaehyun Kim, Hoi Ying Wong* · `q-fin.MF` · arXiv:2612.16151v1 · relevance 0.08

- **In one sentence**: A unified framework for robust stochastic optimization over diffusion markets with nondominated model uncertainty, covering regular and singular controls, stopping, and path-dependent objectives, with a saddle-point characterization and an application to robust consumption and investment with shortfall aversion.
- **In plain words**: This paper studies how to make investment and spending decisions when you are not sure which probability model describes how prices move over time. Instead of picking one model, the author considers the worst case among a whole set of plausible models and looks for a strategy that does best against that worst case. The authors report a general method that handles several kinds of decisions (gradual adjustments, sudden jumps in control, and choosing when to stop), and they apply it to consumption and investment where falling short of a target is penalized.
- **Why it matters**: Robust decision-making under model uncertainty matters for finance and for any planning problem where the true model is unknown. The text does not show how broadly the framework applies beyond the examples given, and the set-theoretic assumptions it needs (the Continuum Hypothesis or a càdlàg volatility condition) are technical conditions whose practical importance is unclear from the summary alone.
- **Background needed**: - Diffusion market: asset prices modeled as continuous random paths, as in Brownian motion-driven models.
- Model uncertainty (nondominated): a set of candidate probability models, none of which is assumed to be the true one.
- Robust optimization: choosing a strategy that performs best under the worst model in the set.
- Saddle point: a pair (strategy, worst-case model) where neither side can improve by changing unilaterally.
- Regular vs. singular control: gradual adjustments versus instantaneous jumps or lump actions.
- Stopping decision: choosing a time to end or act.
- Shortfall aversion: penalizing outcomes that fall below a target level.
- Continuum Hypothesis: a standard but unprovable-from-the-usual-axioms statement in set theory, used here as a technical assumption. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified framework for solving a broad class of robust stochastic optimization problems in diffusion markets with nondominated model uncertainty. The framework accommodates regular and singular controls, stopping decisions, and path-dependent objectives and constraints. We characterize the robust value and identify a saddle point consisting of an optimal strategy and a worst-case law. A common strategy construction allows the method to accommodate different objectives, control structures, and pathwise admissibility requirements under suitable conditions. The required aggregation is established under either the Continuum Hypothesis or a c\`adl\`ag volatility assumption. We apply the framework to robust consumption and investment with shortfall aversion, with and without discounting.

</details>

## Financial markets

### [Asymmetric Information-Based Stock Trading Statistical Modeling and Data Analysis: An Information Transmission Approach](https://arxiv.org/abs/2612.16128)
*Yuan Zhao, Atah Abdi, Ali Abdi* · `eess.SP` · arXiv:2612.16128v1 · relevance 0.15

- **In one sentence**: The paper proposes an information transmission framework that treats daily information-event states as inputs and buy/sell order counts as outputs, defining new measures of how accurately event types can be estimated and how much they can be inferred from order flow, and applies them to 17 years of data on over 500 US stocks alongside the standard probability of informed trading (PIN).
- **In plain words**: Some traders act on private information that others do not have, which can make markets feel unfair. Existing methods estimate how often this happens, but not what kind of news was behind trading on a given day. This paper treats the daily market as a communication channel: hidden information events go in, and the counts of buy and sell orders come out, and it asks how well those counts reveal the events.
- **Why it matters**: It offers a day-by-day view of informed trading that a single probability does not, and it is tested on a long history of US stock data. The text does not show how the new measures will be used beyond this study, so its wider practical value is uncertain.
- **Background needed**: - Informed trading: trades made by people with private information the market lacks.
- Information asymmetry: unequal access to information between market participants.
- PIN (probability of informed trading): a standard estimate of the share of trades driven by private information, computed from buy and sell order counts.
- Information transmission channel: a borrowed idea from communication theory, where a hidden input (here, the type of daily news) is sent through a noisy channel and observed as an output (order counts).
- Estimation accuracy and inferred information: the paper's two new measures of how reliably event types can be guessed from order counts and how much information the counts carry about them.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Informed trading, where some participants act on private information unavailable to others, creates information asymmetries that undermine fairness in financial markets. Several models have been developed to estimate the probability of informed trading (PIN) from trading data. While PIN quantifies the fraction of trades based on private information, it does not offer detailed insights on daily information events. In this paper, we introduce an information transmission framework to model and analyze informed trading. Within this framework, the transmission channel inputs are the underlying states of information events on trading days, while its outputs are the number of buy and sell orders. We define and calculate two parameters that shed more light on informed trading: the probability of correct estimation of various information event types and the amount of information about the event types that can be inferred from the number of buy and sell orders. Using seventeen years of trading history of over five hundred US stocks, we calculate these parameters and explore their trends, as well as their possible relations with PIN. The results demonstrate that the introduced approach complements and expands the existing methods for better understanding and characterizing information asymmetry and informed trades in financial markets.

</details>

### [Portfolio Selection Forecasts Are a Belle Art, Not Economics or Finance](https://arxiv.org/abs/2612.15702)
*Victor Olkhov* · `econ.GN` · arXiv:2612.15702v1 · relevance 0.09

- **In one sentence**: The paper argues that Markowitz portfolio variance holds only if trade volumes are constant, derives a market-based variance with random trade volumes, and claims that reliable forecasts of portfolio risk need higher-moment predictions of prices, volumes and macroeconomic variables that are largely unavailable.
- **In plain words**: The paper looks at why it is hard to predict how risky a mix of investments will be, which is the basic task of choosing a portfolio. The author says the standard formula assumes that the number of shares traded in each step stays fixed, which real markets do not do. He proposes a version that lets trade sizes vary randomly, and argues that good risk forecasts would also require predictions of several higher-order statistics that are rarely available.
- **Why it matters**: Portfolio risk forecasts feed directly into how large investment funds are allocated, so questioning their foundations matters for practice. The text is only an abstract with no reported empirical tests, so its strength of argument cannot be judged from it alone; the claim that optimal selection becomes "more of an artwork" is the author's opinion.
- **Background needed**: - Portfolio variance: a standard measure of how much the combined value of a set of investments can swing, built from each asset's variance and how assets move together.
- Markowitz portfolio theory: the classic 1950s framework that picks portfolios by balancing expected return against variance.
- Statistical moments: summary properties of a distribution. The mean is the first moment, variance the second, and skewness and kurtosis the third and fourth. Higher moments describe tail risk and asymmetry.
- Trade volume: the number of shares or units exchanged in a trade; treating it as random rather than fixed changes how price variation adds up.
- Macroeconomic variables: economy-wide quantities such as growth, inflation or interest rates that influence market risk. · level: research-level

<details><summary>Original abstract</summary>

We discuss three obstacles that forbid deriving economically justified forecasts of portfolio variance and risks and thus bar optimal portfolio selection. 1. We show that Markowitz's variance describes the portfolios traded at the exchange only in the approximation of constant volumes of consecutive trades. We derive the market-based variance that accounts for random volumes of consecutive trades. 2. We show that the measure of risks that actual future returns and variances may deviate from their current forecasts depends on the predictions of up to 4th statistical moments of values and volumes of successive trades with portfolio securities. 3. We explain that the assessments of these market risks depend on corresponding forecasts of up to the 4th statistical moments of macroeconomic variables, which are almost absent. That essentially limits the econometric basis and theoretical economic rationale of the predictions of portfolio variance and market risks. Without econometrically and economically justified forecasts of market risks, optimal portfolio selection becomes more of an investment artwork of empirical anticipations and AI methods.

</details>

## Signal processing

### [Improving Noise Robustness in Frame-Potential-Based Graph Signal Sampling](https://arxiv.org/abs/2612.16814)
*Jana M. Hauer, Michael T. Schaub Vincent P. Grande* · `eess.SP` · arXiv:2612.16814v1 · relevance 0.17

- **In one sentence**: The paper proposes two noise-aware greedy node-sampling strategies (a low-energy pruning step and a noise-dependent node-weighting penalty) that balance measurement orthogonality against row energy when reconstructing bandlimited graph signals, and extends the framework to edge sampling on simplicial complexes.
- **In plain words**: When you only measure a signal at a few points on a network, such as sensors in a city or nodes in a social graph, you must choose which points to measure so the full signal can be rebuilt. This paper shows that a common selection rule favors measurements that are weak in size, which makes the rebuilt signal more vulnerable to noise. The authors propose two ways to pick points that account for both how independent the measurements are and how strong they are, and they report improved accuracy over the normalized version of that rule in low- and high-noise settings.
- **Why it matters**: Choosing where to sample under noise is a practical problem for sensor networks and similar systems, so better selection rules can matter for cost and accuracy. The text reports benchmark gains on synthetic and real data but gives no specific figures here, so the size of the improvement is not established by this summary.
- **Background needed**: - Graph signal processing: treating data attached to nodes of a network (like sensors or users) with tools from classical signal processing.
- Bandlimited signal: a signal that varies smoothly across the graph, so it is determined by a small number of its frequency components.
- Sampling and reconstruction: measuring the signal at a subset of nodes and estimating the rest.
- Frame potential: a score measuring how close to orthogonal (independent, non-redundant) a set of measurement vectors is; lower is more orthogonal.
- Row norm / energy: the size of each measurement vector; larger means the measurement is less affected by noise.
- Submodularity: a diminishing-returns property of set functions that makes greedy selection provably near-optimal.
- Simplicial complex: a generalization of graphs that includes higher-order structures such as triangles; edge sampling here concerns flows on such structures. · level: research-level

<details><summary>Original abstract</summary>

Graph signal processing (GSP) extends classical signal-processing tools to data on irregular domains. A central problem in GSP is the reconstruction of a bandlimited graph signal based on its values on a small subset of nodes. The quality of this reconstruction depends critically on which nodes are sampled, and a common strategy for selecting the nodes is to minimize the frame potential (FP) of the sampled rows of the bandlimited graph Fourier basis. This promotes near-orthogonal measurements. However, the FP also decreases with row norm, so it is biased toward low-energy measurements, which makes reconstruction more sensitive to noise. Normalizing the rows removes this bias, but it also discards row energy, which directly governs reconstruction error under noise. In this work, we start from the mean-squared reconstruction error under additive noise, and propose two noise-aware sampling strategies that balance measurement orthogonality against measurement energy. First, a pruning strategy removes low-energy nodes before greedy optimization of the normalized FP (NFP). Second, we introduce a penalty-based approach that adjusts node weightings according to the noise level. Both objectives remain submodular and can therefore be greedily optimized with approximation guarantees. Across benchmark experiments on synthetic and real-world data, we show how our methods can improve reconstruction accuracy over normalized FP in low- and high-noise regimes. In addition, we extend the framework to edge sampling for flows on simplicial complexes.

</details>

### [HumaRadar: A High-Fidelity Differentiable Millimeter-Wave Radar Simulator for Human Sensing](https://arxiv.org/abs/2612.15604)
*Runnan Si, Raied Caromi, Samuel Berweger et al.* · `eess.SP` · arXiv:2612.15604v1 · relevance 0.12

- **In one sentence**: HumaRadar is a differentiable, physics-inspired mmWave radar simulator calibrated on NIST's large-array (64 transmit, 256 receive) human-sensing datasets, using regional material parameters tuned to match heatmaps and echo energy.
- **In plain words**: Radar sensors can detect people even when cameras cannot see well or are unwelcome for privacy reasons, but collecting high-resolution radar data needs costly, complicated hardware. This paper builds a computer simulator that generates realistic radar signals for human bodies, so researchers can create data without running every experiment with real equipment. The simulator is tuned against real measurements from a NIST radar platform, and in tests on walking and gesture data it matched the real radar images and signal strength better than the strongest baselines it was compared with.
- **Why it matters**: Cheap, scalable synthetic radar data could ease a real shortage of training data for radar-based sensing, which matters for privacy-sensitive settings such as homes and healthcare. The reported gains are percentage improvements over the paper's own baselines, so how well they transfer to other hardware or people is not established by the text.
- **Background needed**: - mmWave radar: a sensor that sends millimeter-wavelength radio waves and reads their echoes to locate and image objects, including people.
- Antenna array: many small antennas working together; more receive antennas give finer spatial detail.
- Bistatic: transmitter and receiver are placed at separate locations.
- Heatmap: a 2D image of reflected signal strength over space, used to show where a person is.
- Echo energy: the total strength of the reflected signal.
- Simulator calibration: adjusting model settings (here, material properties of body regions) until simulated output matches real measurements.
- Differentiable: the simulator's math can be used with gradient-based optimization to fit its parameters automatically.
- Cross-subject evaluation: testing on people not used in tuning, to check generalization. · level: research-level

<details><summary>Original abstract</summary>

Millimeter-wave (mmWave) radar enables reliable human sensing in settings where camera use is constrained by limited visibility or privacy concerns. However, collecting high-resolution radar data requires expensive, complex hardware, making large-scale acquisition challenging. Simulation offers a scalable way to address this shortage, but its fidelity depends on accurate modeling and calibration with high-quality real measurements. The National Institute of Standards and Technology (NIST) developed a bistatic radar platform with 64 transmit and 256 receive antennas and collected two high-resolution human sensing datasets. To our knowledge, its physical receive array is the largest publicly reported for such datasets, with approximately 5.3 times the previous maximum antenna count. Using these datasets, we develop HumaRadar, a high-fidelity, physics-inspired and differentiable mmWave radar simulator that can accurately synthesize radar signals for large antenna arrays. To reproduce both the spatial structure and strength of human reflections, we introduce a calibration strategy that optimizes regional material parameters by jointly matching simulated and measured spatial heatmaps and echo energy. Cross-subject evaluation on the Walking and Gesture datasets shows that HumaRadar improves average heatmap correlation by 7.6% and 16.8%, respectively, while reducing absolute echo energy error by 8.3% and 16.8% over the strongest evaluated baselines. Demo videos and more technical details are in supplementary materials. Project repository: https://github.com/Pervasive-Intelligence-Lab/humaradar-project

</details>

## Audio and speech

### [Adapting Speech Foundation Models for Target-Speaker ASR via Prefix-Based Enrollment-Mixture Attention](https://arxiv.org/abs/2612.17066)
*Yushi Wang, Xiaobin Rong, Zeyan Song et al.* · `eess.AS` · arXiv:2612.17066v1 · relevance 0.08

- **In one sentence**: FAME adapts pretrained speech foundation models for target-speaker ASR by prepending enrollment speech frames to mixture frames so that existing self-attention layers handle cross-sequence interaction, with no new parameters, and compares HuBERT, WavLM, Whisper and AuT backbones on LibriMix-style and meeting data.
- **In plain words**: This paper is about transcribing one specific person's speech when several people talk at once. The system is given a short sample of that person's voice (the "enrollment") and tries to write down only what they said from the mixed recording. The authors found that WavLM, a speech model trained mostly on sound rather than text, did better than the other models they tried, including Whisper, and that their method reached a low word error rate on simulated mixtures.
- **Why it matters**: Picking out one voice in a crowded room is a practical problem for meeting transcription and voice assistants, so the work is relevant to that area. The text suggests that the choice of pretrained backbone matters more than elaborate conditioning add-ons, but the evidence is limited to the datasets named, and results on real meetings are described only as competitive.
- **Background needed**: - Speech foundation model: a large neural network pretrained on lots of unlabeled or transcribed audio, then reused for specific tasks.
- Target-speaker ASR: speech recognition that transcribes only a chosen speaker, using a sample of their voice as a guide.
- Enrollment: the short reference recording of the target speaker.
- Self-attention: a mechanism that lets each part of an input sequence look at every other part; here it is reused to let enrollment and mixture audio interact.
- Frozen LLM decoder: a large language model whose weights are kept fixed while it turns the audio representation into text.
- Word error rate (WER): share of words transcribed incorrectly; speaker error rate (SER) is the paper's added measure of picking the wrong speaker.
- Probing vs. adaptation: probing tests a frozen model's features directly; adaptation updates the model for the task.
- Datasets: LibriMix and LibriSpeechMix are simulated overlapping-speech corpora; AMI-SDM and NOTSOFAR-1 are real meeting recordings. · level: research-level

<details><summary>Original abstract</summary>

Target-speaker automatic speech recognition (TS-ASR) requires a model to identify a designated speaker and recognize their speech within an acoustic mixture. Adapting speech foundation models (SFMs) for TS-ASR has largely focused on designing intricate conditioning modules, while overlooking a fundamental question: what makes a pretrained SFM inherently suitable for TS-ASR? To investigate this, we propose FAME (Foundation model Adaptation for Enrollment-Mixture Encoding), a straightforward and effective framework for adapting an SFM to produce target-speaker-conditioned representations for transcription by a frozen large language model decoder. Its core mechanism, Prefix-based Enrollment-Mixture Attention (PEMA), prepends enrollment frames to mixture frames and repurposes the pretrained self-attention layers for bidirectional cross-sequence interaction, leveraging pretrained speech modeling capabilities without introducing any new parameters. We systematically compare four speech foundation models across acoustically self-supervised (HuBERT, WavLM) and text-supervised (Whisper, AuT) paradigms. Notably, WavLM consistently outperforms the other backbones--including Whisper--under different conditioning methods. Probing and adaptation experiments further show that frozen representations perform poorly, highlighting the importance of adapting pretrained speech modeling capabilities to the target task. We also introduce a transcript-based speaker error rate (SER) to complement word error rate (WER) in assessing target-speaker selection. On LibriMix and LibriSpeechMix, FAME-WavLM achieves an overall WER of 4.64% and SER of 0.45%, with the lowest WER across all six test conditions among the evaluated systems. Further evaluation on AMI-SDM and NOTSOFAR-1 demonstrates competitive performance on real-world meeting transcription.

</details>

### [MT-Sidon: Speaker-Activity-Guided Joint Target Speech Extraction and Restoration](https://arxiv.org/abs/2612.16446)
*Wataru Nakata, Yuki Saito, Hiroshi Saruwatari* · `cs.SD` · arXiv:2612.16446v1 · relevance 0.06

- **In one sentence**: MT-Sidon extends a speech restoration model with speaker-activity guidance from a diarization model and speaker kernels, so it can extract and restore one speaker's track per pass from monaural multi-speaker recordings.
- **In plain words**: Recordings of real conversations often mix several voices, are noisy or degraded, and do not say how many people are talking. Spoken dialogue systems need clean audio for each person separately, and getting that is hard. The paper proposes MT-Sidon, which uses a model that estimates when each speaker is active to pull out and clean up one speaker's voice at a time.
- **Why it matters**: Clean per-speaker audio is a practical bottleneck for training conversational voice systems, so a tool that works on messy, unknown-speaker-count recordings could be useful. The text reports competitive results on single-speaker restoration and improved results on extraction from multi-speaker conversations, but gives no detailed figures in the summary, so the size of the gain is unclear.</please>
<parameter name="background">- Speech separation: splitting a mixed recording into one track per speaker.
- Speech restoration: cleaning up degraded audio (noise, reverberation, compression) so it sounds clear.
- Diarization: a model that works out who is speaking when, without knowing identities.
- Target speech extraction: pulling out one chosen speaker's voice from a mixture.
- Monaural audio: a single-channel recording, with no separate microphones to help.
- Spoken dialogue models: AI systems that talk with people by voice.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Spoken dialogue models need clean per-speaker audio. Collecting such data from in-the-wild monaural audio is challenging. This is because not only is the speech degraded, but the number of speakers is also often unknown. To acquire per-speaker clean audio from such recordings, we need a separation and restoration model that is robust to in-the-wild recordings with an unknown number of speakers. To this end, we propose MT-Sidon. MT-Sidon extends the speech restoration model Sidon to speaker-activity-guided joint target speech extraction and restoration, with the speaker activity estimated by a diarization model. To achieve this, we use speaker kernels that condition the restoration model on the estimated activity to restore one speaker's track per forward pass. We evaluated MT-Sidon on tasks ranging from single-speaker restoration to speech extraction from multi-speaker conversations. The results show competitive performance on single-speaker restoration and improved performance on speech extraction from multi-speaker conversations.

</details>

## Control systems

### [Distributed Proximal Parameterized Optimization with Applications to Safe Distributed Control](https://arxiv.org/abs/2612.15790)
*Sze Zheng Yong, Tarun Pati* · `math.OC` · arXiv:2612.15790v1 · relevance 0.10

- **In one sentence**: A continuous-time distributed algorithm, built on contraction theory, for parameterized constraint-coupled optimization that claims constraint satisfaction, efficient communication, and exponential convergence, applied to safe distributed control and simulated on a multi-agent coordination task.
- **In plain words**: This paper looks at how a group of connected agents (such as robots or devices) can jointly pick the best action while staying within shared safety limits, even when the goal changes over time. The authors propose a method that runs continuously in time, keeps the limits satisfied, and converges quickly to near-optimal solutions. They test it on a simulated safe coordination task for multiple agents.
- **Why it matters**: Coordinating many agents while guaranteeing safety in real time is a practical problem for networked robots and power or transport systems. The text reports simulations only, so its value for real deployments is not yet shown.
- **Background needed**: - Optimization: finding the best choice under constraints, here a cost to minimize.
- Constraint-coupled: each agent's choices affect shared limits that involve other agents.
- Parameterized / time-varying: the problem's goal or limits change over time.
- Distributed algorithm: each agent computes using only local information and communication with neighbors.
- Continuous time: the method updates smoothly rather than in discrete steps.
- Contraction theory: a stability tool showing that trajectories from different starting points converge together.
- Exponential convergence: the error shrinks at a fast, steady rate.
- Proximal method: an optimization technique that takes regularized steps toward a solution. · level: research-level

<details><summary>Original abstract</summary>

This work presents a novel distributed algorithm for solving parameterized constraint-coupled optimization problems in continuous time. Our approach, based on contraction theory, guarantees constraint satisfaction with continuous solutions, maintains efficient communication, and achieves exponential convergence arbitrarily close to the optimal solution, even when parameters change rapidly. We also apply our algorithm to safe distributed control problems, ensuring both safety and optimal performance while the system states evolve continuously. Furthermore, our method can be seen as a new distributed and violation-free approach for a class of time-varying convex optimization problems in networked systems. Simulations of a safe coordination problem in a multi-agent system demonstrate the effectiveness and efficiency of our proposed approach.

</details>

### [Asymptotically Optimal Sampling Grids for Bilinear Control Systems with Application to Open Quantum Systems](https://arxiv.org/abs/2612.16753)
*Leonardo J. Colombo, Asier Ibeas, Pedro Balaguer* · `math.OC` · arXiv:2612.16753v1 · relevance 0.07

- **In one sentence**: Derives asymptotically optimal time-grid placements for piecewise-constant controls in multivariable bilinear systems, gives the sharp N^-2 excess-cost coefficient, and applies the results to Hamiltonian-controlled Lindblad (open quantum) systems with a dissipative qubit example.
- **In plain words**: The paper studies how to best place the switching points when a control signal, such as a laser or field pulse, is chopped into a limited number of constant pieces to steer a system toward a goal. It shows that near a well-behaved optimum the pieces should get shorter where the control is changing fastest, with the best spacing following a specific density rule. The authors also apply this to quantum systems that leak energy to their surroundings and check the predicted behaviour with numerical experiments on a single dissipative qubit.
- **Why it matters**: Choosing where to switch a control signal affects how accurately and cheaply it can be implemented, so a precise rule for the cost penalty of using N pieces is practically useful for quantum control. The text does not say how widely these results will be adopted, and its main evidence is a single qubit example.
- **Background needed**: - Control system: a rule (control signal) that steers a dynamical system toward a goal at minimum cost.
- Bilinear system: dynamics where the control multiplies the state, common in quantum control.
- Piecewise-constant control: the control signal is held fixed over short intervals, then changed; N is the number of intervals.
- Grid refinement and cell density: where the interval boundaries are placed and how tightly packed they are.
- Hessian (second derivative of cost): a measure of how curved the cost is near its minimum; "coercivity" means the curvature is safely positive.
- Bang-bang control: an optimal control that switches abruptly between extreme values.
- Lindblad equation: the standard model of an open quantum system losing coherence to its environment; a completely positive, trace-preserving map is a physically valid evolution of the quantum state. · level: research-level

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
| Genetics and genomics | 59 | 54 | 2 |
| Cell and molecular biology | 123 | 117 | 2 |
| Immunology and microbiology | 133 | 127 | 2 |
| Cancer biology | 44 | 38 | 2 |
| Ecology and evolution | 72 | 66 | 2 |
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
