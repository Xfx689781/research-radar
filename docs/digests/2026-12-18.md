# Research digest · 2026-12-18
<!-- {% raw %} -->

New papers posted from about 2026-12-17 to 2026-12-18 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Bootstrapping methods for GRN inference](https://www.biorxiv.org/content/10.64898/2026.12.17.774853v1)** (Computational and systems biology): This chapter is about working out which genes control which other genes from noisy experimental data. Many existing methods give unstable answers and no sense of how confident to be in each link. The authors describe how repeatedly resampling the data, a statistical technique called bootstrapping, can help rate how stable each predicted link is and filter out likely false ones.
- **[Mixing-Agnostic Estimation of Markov Chains](https://arxiv.org/abs/2612.27428)** (Probability): The paper asks how much recorded history of a random process is needed to learn its rules well. The process is a Markov chain: a system with a fixed set of states that moves from one state to the next with fixed probabilities, where only the next step depends on the current one. The authors show that the required length of the recorded sequence grows roughly in step with the number of probabilities that must be learned, apart from logarithmic factors, and they give a practical method that reaches this length without knowing how quickly the process forgets its starting point.
- **[MQTools: A Python module for 3d $\mathcal{N}=4$ Superconformal Field Theories](https://arxiv.org/abs/2612.27352)** (Mathematical physics): This paper presents a software tool for physicists who study a particular family of three-dimensional quantum field theories built from "quivers," which are diagrams of interacting gauge groups. The tool lets a user build these theories, sort them into classes, and compute counting functions (Hilbert series) that summarize the geometry of their Higgs and Coulomb branches. It also includes Lie group tools for finding the symmetries of a theory.

## Probability

### [Mixing-Agnostic Estimation of Markov Chains](https://arxiv.org/abs/2612.27428)
*Elia Bensimon, Aryeh Kontorovich, Geoffrey Wolfer* · `math.ST` · arXiv:2612.27428v1 · relevance 0.30

- **In one sentence**: The paper studies estimating a finite-state Markov chain from one trajectory under the order-1/2 Rényi divergence rate, showing a near-linear minimax trajectory length in the number of transition parameters and an efficient estimator that needs no mixing-time, hitting-time, or spectral-gap assumptions.
- **In plain words**: The paper asks how much recorded history of a random process is needed to learn its rules well. The process is a Markov chain: a system with a fixed set of states that moves from one state to the next with fixed probabilities, where only the next step depends on the current one. The authors show that the required length of the recorded sequence grows roughly in step with the number of probabilities that must be learned, apart from logarithmic factors, and they give a practical method that reaches this length without knowing how quickly the process forgets its starting point.
- **Why it matters**: Most results on learning from a single run of a dependent process assume something about how fast the process mixes, which is usually unknown in practice. Removing that assumption makes the guarantee more usable, though the text alone does not show how it compares with prior bounds or how it performs in experiments.
- **Background needed**: - Markov chain: a process where the next state depends only on the current state, governed by a table of transition probabilities.
- Single trajectory: learning from one long observed sequence rather than many independent runs, so samples are correlated.
- Minimax rate: the best worst-case sample size any method can guarantee, matched here by an upper bound and a lower bound.
- Rényi divergence of order 1/2: a measure of how different two probability distributions are, used here as the error criterion.
- Mixing time, hitting times, spectral gap: standard measures of how quickly a chain forgets its start and explores its states; the paper avoids needing bounds on them.
- Logarithmic factors: slowly growing terms ignored when stating the scaling. · level: research-level

<details><summary>Original abstract</summary>

We study the estimation of a finite-state Markov chain from a single trajectory under the R\'enyi divergence rate of order $1/2$. We discover that at fixed accuracy and confidence, the minimax trajectory length scales linearly in the number of transition parameters, up to logarithmic factors. In particular, we construct an efficiently computable estimator that achieves the upper bound without requiring any control of the unknown chain's mixing time, hitting times, or spectral gap.

</details>

### [Replica approach to top-eigenvalue large deviations: localization transition in diluted Gaussian Wigner matrices](https://arxiv.org/abs/2612.28397)
*Davide Venturelli, Pierre Le Doussal, Gr\'egory Schehr et al.* · `cond-mat.stat-mech` · arXiv:2612.28397v1 · relevance 0.11

- **In one sentence**: Replica-method computation of the large-deviation rate function for the top eigenvalue of diluted Gaussian Wigner matrices, showing a localization transition at a dilution-dependent point x_c(p) and matching the stationarity conditions of a recent rigorous variational formula (Cook, Ducatez, Guionnet).
- **In plain words**: The paper studies how unlikely it is for the largest eigenvalue of a large random symmetric matrix to be pushed unusually high, where some entries are randomly set to zero (diluted). For ordinary random matrices (the GOE case) the answer is known, but here the authors derive an explicit parametric formula for the cost of such rare events. They find that below a threshold the top eigenvector stays spread out, while above it a single component suddenly holds a finite share of its length.
- **Why it matters**: The result describes a sharp transition, where the rate function changes slope and becomes non-convex, which is of interest to researchers in random matrix theory and statistical physics of disordered systems. The authors also say their saddle-point equations agree with a recent rigorous variational formula, which links the heuristic replica calculation to mathematically proven results; the broader significance beyond this model is not stated in the text.
- **Background needed**: - Wigner matrix: a large random symmetric matrix whose entries are independent random variables (here Gaussian, with some set to zero).
- Largest eigenvalue: the biggest eigenvalue of such a matrix; its typical value is fixed, but rare large values are possible.
- Large deviations: the study of exponentially small probabilities, here written as exp(-N I(x)), where I(x) is the rate function.
- Rate function: the function I(x) giving the exponential cost of the rare event; convexity and slope matter for transitions.
- GOE (Gaussian Orthogonal Ensemble): the standard reference model with no dilution (p = 1).
- Delocalized vs localized eigenvector: delocalized means weight is spread over many components; localized means one component carries a finite fraction of the norm.
- Replica method: a non-rigorous statistical-physics technique used to compute averages such as log-probabilities. · level: research-level

<details><summary>Original abstract</summary>

We study the right large deviations of the largest eigenvalue $\lambda_{\max}$ of $N \times N$ Wigner matrices with diluted Gaussian entries, with a fixed dilution parameter $0<p\leq 1$. The case $p=1$ corresponds to the classical Gaussian Orthogonal Ensemble (GOE). Using a functional version of the replica method, we obtain an explicit (parametric) expression for the rate function $I(x)$, defined by $\mathrm{Prob}(\lambda_{\max}\simeq x)\asymp \mathrm{e}^{-NI(x)}$. For any $0<p<1$, we find that $I(x)$ coincides with the GOE rate function for $x<x_c(p)$, while a different branch emerges for $x>x_c(p)$. In the former regime, the eigenvector associated with $\lambda_{\max}$ is delocalized, while in the latter a single component carries a finite fraction of its norm. This fraction jumps discontinuously from zero to a finite value at $x=x_c(p)$, where the rate function exhibits a discontinuity in its slope and becomes non-convex. We compute the transition point as well as the jump of the localized weight as a function of $p$. We also study in detail the limits $p\to 0$ and $p\to 1$, where we obtain nontrivial scaling functions. Finally, we show that, for this model, our replica-symmetric saddle-point equations coincide with the stationarity conditions of the rigorous variational formula recently obtained by Cook, Ducatez and Guionnet for sub-Gaussian random matrices, which we thus solve explicitly.

</details>

## Differential geometry

### [Bi-Lipschitz heat coordinates and $L^1$-curvature estimates for Ricci flows](https://arxiv.org/abs/2612.28094)
*Yu Li* · `math.DG` · arXiv:2612.28094v1 · relevance 0.32

- **In one sentence**: The paper constructs local bi-Lipschitz heat coordinates with arbitrarily small distortion on generalized cylindrical singular strata of noncollapsed Ricci flow limit spaces, and uses them to prove a uniform L^1 curvature bound on time slices of closed Ricci flows.
- **In plain words**: The paper studies smooth shapes that evolve over time under Ricci flow, a process that smooths out a curved space much like heat spreading through metal. The authors build special local coordinate systems, defined using heat flow, that distort distances only very slightly, even near the messy singular parts where the shape is not smooth. They use these coordinates to show that the total amount of curvature stays under a uniform bound on each time slice of a closed flow.
- **Why it matters**: Curvature bounds that hold uniformly in time and without smoothness assumptions are central to understanding how limit spaces of geometric flows behave. The text itself gives only the abstract, so its wider connections are not stated here and I am not sure how far the result reaches beyond the setting described.
- **Background needed**: - Ricci flow: a process that deforms a metric (a rule for measuring distance) on a space over time, smoothing its curvature.
- Closed manifold: a compact space with no boundary, such as a sphere or torus.
- Noncollapsed limit space: a limit of smooth spaces where volume does not shrink to zero, which can have singular points.
- Bi-Lipschitz map: a coordinate change that stretches or shrinks distances by at most a bounded factor in both directions.
- Heat coordinates: coordinates built by solving the heat equation on the space.
- L^1 curvature bound: a bound on the total size of curvature, averaged over the space, rather than a pointwise bound. · level: research-level

<details><summary>Original abstract</summary>

We construct local bi-Lipschitz heat coordinates with arbitrarily small distortion on generalized cylindrical singular strata of noncollapsed Ricci flow limit spaces. As an application, we prove a uniform $L^1$-curvature bound on the time slices for closed Ricci flows.

</details>

### [Exceptional Lie groups and the double soul conjecture](https://arxiv.org/abs/2612.28997)
*Jian Ge, Chao Qian, Zizhou Tang* · `math.GT` · arXiv:2612.28997v1 · relevance 0.20

- **In one sentence**: The paper shows that the exceptional Lie groups E7 and E8 do not admit a double disk bundle decomposition, which disproves Grove's double soul conjecture.
- **In plain words**: The paper concerns a conjecture about how certain curved, symmetric shapes can be split into two pieces of a specific type. The authors show that two of the largest exceptional symmetric structures, E7 and E8, cannot be split this way, so the conjecture is false. The text is a short abstract, so the details of the proof are not given here.
- **Why it matters**: Disproving a named conjecture in differential geometry is a concrete result that settles an open question about a family of spaces. The abstract does not say how it connects to other areas, so wider significance is unclear from this text alone.
- **Background needed**: - Lie group: a smooth, continuously parametrized group of symmetries, such as rotations.
- Exceptional Lie groups: five special Lie groups (G2, F4, E6, E7, E8) that do not belong to the infinite families of classical symmetry groups.
- Disk bundle: a family of small disks (balls) attached smoothly over every point of a base space, like a thickened copy of the space.
- Double disk bundle decomposition: splitting a closed curved manifold into two such disk bundle pieces glued along their common boundary.
- Grove's double soul conjecture: a proposed claim, from Karsten Grove's work on curved spaces, that such decompositions should exist for a broad class of spaces with symmetry. · level: research-level

<details><summary>Original abstract</summary>

We disprove Grove's double soul conjecture by showing that $E_7$ and $E_8$ admit no double disk bundle decomposition.

</details>

## Partial differential equations

### [Regularity and classification for a two-phase quasilinear Bernoulli free boundary problem](https://arxiv.org/abs/2612.28401)
*Bo Chen, Ruicen He, Yongfu Wang* · `math.AP` · arXiv:2612.28401v1 · relevance 0.23

- **In one sentence**: The paper proves regularity and a global classification for minimizers of a two-phase quasilinear Bernoulli free boundary problem, extending Alt–Caffarelli–Friedman's two-phase theory to the quasilinear setting, including C^{1,η} regularity of interior two-phase free boundaries.
- **In plain words**: The paper studies a mathematical model in which a function fills two regions (two "phases") separated by a boundary that must be found as part of the solution. The authors show that the boundary between the regions is smooth in the sense of being a C^{1,η} surface, meaning it has a continuous tangent direction that varies in a controlled way, near points where both phases meet. They do this by showing that minimizers are locally Lipschitz (their slopes are bounded) and that, in the whole-space case, the only such minimizers with the right properties are flat two-plane solutions.
- **Why it matters**: Free boundary problems of this kind model shapes separating two media, such as in fluid flow or electrostatics, so knowing how smooth the interface is matters for the theory. The text presents the result as an extension of earlier two-phase work by Alt, Caffarelli and Friedman to a quasilinear setting; its wider applications are not discussed in the text, so I cannot say more.
- **Background needed**: - Elliptic PDE: equations describing steady states, where a solution is determined by its values across a region rather than evolving in time.
- Free boundary problem: the domain where the solution has a certain form is itself unknown and must be determined along with the solution.
- Two-phase: the solution takes two different behaviours (positive in one region, zero in another, or two nonzero phases), and the interface between them is the free boundary.
- Quasilinear: the highest-order terms depend on the solution and its gradient, making the equation nonlinear but not fully general.
- Lipschitz regularity: the solution's slope is bounded, a basic smoothness property.
- C^{1,η} regularity: the boundary is a surface with a Hölder-continuous tangent direction, a standard notion of smoothness.
- Flatness and flat decay: measuring how close the boundary is to a plane at small scales, and showing this closeness improves at smaller scales.
- Blow-up and classification: zooming into a point and identifying all possible limiting global solutions. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates the regularity of the two-phase quasilinear Bernoulli elliptic free boundary problem. We first prove a partial boundary Harnack inequality at two-phase free boundary points. It gives a uniform decay of the flatness at such points, and hence the $C^{1,\eta}$ regularity of the flat part of the free boundary. A dichotomy argument then yields the local Lipschitz regularity of minimizers, without any monotonicity formula. Using a quadratic improvement of flatness, we prove a global classification theorem: a globally Lipschitz minimizer in $\mathbb R^d$ with the origin as a two-phase point and a zero set of measure zero is a two-plane solution, with slopes bounded below by the corresponding Bernoulli constants and satisfying the same Bernoulli relation. Consequently, each phase boundary is a $C^{1,\eta}$ graph near any two-phase point where the zero phase has vanishing lower density. In particular, the interior two-phase free boundary is locally a $C^{1,\eta}$ hypersurface. This interior regularity result extends the work of Alt, Caffarelli and Friedman [Trans. Amer. Math. Soc., 282, 1984; Ann. Scuola Norm. Sup. Pisa Cl. Sci. (4), 11, 1984] to the two-phase quasilinear setting. The proofs combine linear and quadratic improvement of flatness, which give uniform flat decay at two-phase points, with a linear dichotomy and a nonlinear dichotomy.

</details>

### [A Sesquiharmonic Map Flow from Three-Dimensional Compact Manifolds](https://arxiv.org/abs/2612.29255)
*Amirreza Harandi, Roger Moser* · `math.DG` · arXiv:2612.29255v1 · relevance 0.16

- **In one sentence**: The paper studies a gradient flow of maps from closed three-dimensional Riemannian manifolds into closed Riemannian manifolds, driven by a sesquiharmonic energy (the geometric mean of the Dirichlet energy and the squared L²-norm of the covariant Hessian), covering smoothness, continuation, and convergence results in nondegenerate and degenerate regimes.
- **In plain words**: The paper looks at a process that gradually reshapes a map between two curved spaces so that a certain energy goes down over time. The energy is built as the geometric mean of two standard measures of how much the map stretches and bends. The authors show the process stays smooth under certain conditions, and in some cases that it settles into a smooth, simple final map.
- **Why it matters**: Flows like this are a standard tool for finding special, canonical maps between geometric spaces, and the paper gives conditions under which the flow is guaranteed to behave well. The text does not say how these results compare with other work or what applications they have, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Riemannian manifold: a smooth curved space, such as a surface or higher-dimensional curved shape, with a rule for measuring lengths and angles.
- Gradient flow: a process that moves a object step by step in the direction that most quickly lowers an energy, like a ball rolling downhill.
- Dirichlet energy: a measure of how much a map stretches or distorts distances, averaged over the space.
- Covariant Hessian: a measure of how much the map's rate of change itself changes, i.e. how it bends, defined in a way that respects the curved geometry.
- Sesquiharmonic map: a map that is a critical point of the combined energy; it generalises harmonic maps, which minimise only the Dirichlet energy.
- Smoothness and convergence: whether solutions stay differentiable without breaking, and whether they settle to a limit (here in C² or L² senses).
- Totally geodesic map: a map that carries straight-line paths (geodesics) to straight-line paths. · level: research-level

<details><summary>Original abstract</summary>

We study the gradient flow associated with a sesquiharmonic energy functional defined as the geometric mean of the Dirichlet energy and the squared $L^2$-norm of the covariant Hessian. We derive the corresponding Euler--Lagrange equation and investigate the smoothness and limiting behaviour of the associated gradient flow from closed three-dimensional Riemannian manifolds into closed Riemannian manifolds. Since the coefficients of the evolution equation depend on the evolving map through its energies, we distinguish between nondegenerate and degenerate regimes. In the nondegenerate regime, we establish smoothness of the solution and show that smooth solutions can be continued as long as both energies remain bounded above and below by positive constants. In the degenerate regime, under a suitable topological assumption on the initial map, we prove that if the squared $L^2$-norm of the covariant Hessian has zero lower limit at a finite time, then concentration of the critical $L^3$-energy of the differential cannot occur. Consequently, the flow converges in $C^2$ to a smooth totally geodesic map. We also investigate the regime in which the Dirichlet energy has zero lower limit at a finite time, proving convergence in $L^2$ to a constant map. Finally, we establish topological conditions that prevent the Dirichlet energy from vanishing.

</details>

## Harmonic analysis

### [Failure of weak type $(1,1)$ for singular integrals with odd spherical $H^1$ kernels](https://arxiv.org/abs/2612.27935)
*Dang Zheng* · `math.CA` · arXiv:2612.27935v1 · relevance 0.18

- **In one sentence**: The paper constructs, in every dimension n≥2, an odd kernel in the spherical Hardy space H^1(S^{n-1}) for which the principal-value singular integral fails to be of weak type (1,1), and extends the counterexample to integrable odd kernels and to the maximal truncation operator.
- **In plain words**: The paper studies a family of averaging-type operators (singular integrals) that smooth or average a function using a direction-dependent weight on the sphere. It shows that for a specific odd weight, these operators fail a basic size-control property: they can map a concentrated, nonnegative bump of unit total mass to outputs whose weak size measure grows without bound. The authors also obtain related counterexamples, including one for even kernels and one for a rough maximal operator.
- **Why it matters**: Whether weak type (1,1) bounds hold for odd singular integrals with H^1 kernels was a known open-style question in harmonic analysis, so a counterexample settles which conjectured or expected estimates cannot hold. The text does not discuss applications outside analysis, so any wider connection is uncertain.
- **Background needed**: - Singular integral: an operator that convolves a function with a kernel having a non-integrable singularity at the origin, defined as a principal value (a symmetric limit that cancels the singularity).
- Weak type (1,1): a bound saying the operator maps integrable functions into functions whose level sets have measure controlled by the L^1 norm; it is weaker than strong L^1 boundedness, and failing it means outputs can be badly concentrated.
- Spherical Hardy space H^1(S^{n-1}): a refined size class for functions on the unit sphere, used to measure the kernel; odd kernels satisfy Ω(-x)=-Ω(x).
- Maximal truncation and maximal operator: taking the supremum over truncated versions of the operator, a standard tool for pointwise control.
- Frequency projections and square waves: decompositions into oscillating pieces, used here to build the counterexample and to estimate variance.
- Restricted weak type: a special case of weak type tested only on indicator functions of sets. · level: research-level

<details><summary>Original abstract</summary>

For every $n\ge2$ we construct a real odd kernel $\Omega\in H^1(S^{n-1})$ for which the principal-value singular integral $T_\Omega$ fails to be of weak type $(1,1)$. With $\Omega$ fixed, the weak $L^1$ quasi-norms of the outputs tend to infinity along a sequence of nonnegative smooth compactly supported functions of integral one. This also gives a counterexample for integrable odd kernels, both for the principal value and for the maximal truncation. In the plane we realize a finite tree of frequency projections by sector multipliers. By conditioning on the signs of square waves we obtain a lower bound for the variance of a sum of conjugate terms. A lifting argument preserves oddness and the spherical Hardy space bound in higher dimensions. We also recover the even-kernel counterexample and prove that the rough maximal operator associated with our odd kernel fails to be of restricted weak type $(1,1)$.

</details>

### [Endpoint Estimates for Planar Homogeneous Singular Integrals](https://arxiv.org/abs/2612.28700)
*Jiecheng Chen, Dashan Fan, Meng Wang et al.* · `math.CA` · arXiv:2612.28700v1 · relevance 0.16

- **In one sentence**: The paper studies endpoint (L log L and weak (1,1)) bounds for the maximal truncation and the operator itself for planar homogeneous singular integrals with mean-zero H^1(S^1) kernels, including a counterexample showing weak (1,1) can fail and two sufficient conditions that restore it.
- **In plain words**: The paper is about a family of averaging operators on the plane, called singular integrals, that smooth or average a function by weighting it with a direction-dependent kernel. Such operators are central to analysis, but at the borderline "endpoint" integrability they can misbehave. The authors prove partial positive results, show that one natural endpoint estimate fails in general with an explicit counterexample, and give two conditions on the kernel under which the estimate does hold.
- **Why it matters**: Endpoint estimates decide exactly where these operators stay well-behaved, so pinning down which kernel conditions suffice (and which do not) clarifies a classical question in harmonic analysis. The text does not claim applications beyond this area, so its wider significance is unclear from the excerpt alone.
- **Background needed**: - Singular integral: an operator that averages a function against a kernel with a singularity at the origin, here homogeneous (scale-invariant) in the plane.
- Omega on the unit circle: the kernel's angular part; mean zero means it averages to zero over directions, which gives cancellation.
- H^1(S^1) and L log L: function spaces slightly larger than or near the borderline of integrability; the "endpoint" is the edge case where ordinary L^1 bounds fail.
- Weak (1,1) estimate: a bound saying the operator maps integrable functions to functions whose large values are controlled in measure, the standard endpoint substitute for boundedness.
- Maximal truncation: the supremum of the operator over all cutoff radii, a standard tool for controlling the operator.
- Fourier coefficients (Omega-hat at 2m): the frequency content of the angular kernel; positivity here is what the counterexample uses.
- Taibleson–Weiss block space: a class of kernels with a specific size and cancellation structure, here the odd kernels that satisfy the positive result. · level: research-level

<details><summary>Original abstract</summary>

Let $T_\Omega$ be the homogeneous singular integral on $\mathbb R^2$ and $T_\Omega^*$ its maximal truncation. For $\Omega\in H^1(S^1)$ of mean zero, we establish an $L\log L$ distribution estimate and a local integral estimate for $T_\Omega^*$. The logarithmic exponent in the latter estimate is sharp. The weak $(1,1)$ estimate for $T_\Omega$ fails in general for mean-zero $H^1(S^1)$ kernels. In fact, we construct a real even counterexample satisfying $\widehat\Omega(2m)>0$ for every nonzero integer $m$. We prove that $T_\Omega^*$ is of weak type $(1,1)$ if $\Omega$ admits a decomposition into mean-zero functions supported on pairs of antipodal arcs, with a uniform local $L\log L$ bound and a logarithmic summability condition on the coefficients. In particular, this holds for odd kernels in the Taibleson--Weiss block space. If each function is supported on a single arc and satisfies the same size and cancellation conditions, we obtain a weak $(1,1)$ estimate for $T_\Omega$ under a weaker summability condition. We group the arcs according to their lengths and impose the logarithmic summability condition only on the sums of the absolute values of the coefficients in each group. Arbitrary overlap is allowed. The two resulting classes of kernels are incomparable and both strictly contain the mean-zero subspace of $L\log L(S^1)$.

</details>

## Complex analysis

### [The Riesz conjugate function problem for quasiconformal mappings](https://arxiv.org/abs/2612.28084)
*Jiaolong Chen, Shaolin Chen, Manzi Huang et al.* · `math.CV` · arXiv:2612.28084v1 · relevance 0.12

- **In one sentence**: The paper answers affirmatively Astala and Koskela's question of whether a quasiconformal analogue of the Riesz theorem on conjugate functions holds, and determines the sharp lower bound for the exponents involved.
- **In plain words**: This paper is about a question in the mathematics of stretching and bending the plane. Two researchers had asked whether a classic result about paired functions, the Riesz theorem on conjugate functions, has a version for quasiconformal maps, which are maps that distort shapes only by a bounded amount. The author shows that such a version does exist and works out the best possible limit on the relevant exponents.
- **Why it matters**: The result settles an open problem posed by Astala and Koskela as part of building Hardy space theory for quasiconformal mappings, so it fills a gap in that program. The abstract alone does not show wider applications, so beyond this theory the scope is unclear from the text.
- **Background needed**: - Quasiconformal mapping: a smooth-ish deformation of the plane that stretches small circles into ellipses with bounded eccentricity.
- Hardy spaces: families of analytic functions with integrability conditions, used to measure how well-behaved a function is near the boundary.
- Conjugate function: for a function on a circle, the partner function obtained by a specific transform (the Hilbert transform); Riesz's theorem says the partner is controlled in the same size scale under suitable conditions.
- Exponents and sharp bounds: the paper finds the smallest exponent for which the estimate holds, meaning no smaller exponent works.
- The text given is only the abstract, so details of the proof are not available here. · level: research-level

<details><summary>Original abstract</summary>

In their work on constructing the theory of Hardy spaces for quasiconformal mappings, Astala and Koskela raised the following fundamental problem: does there exist a quasiconformal analogue of the Riesz theorem on conjugate functions ([Pure and Applied Mathematics Quarterly, 2011])? The main purpose of this paper is to give an affirmative answer to this problem, and also, the sharp lower bound for the exponents is obtained.

</details>

### [Bounded realizations and local nonconvexity of totally geodesic submanifolds in Teichm\"uller spaces](https://arxiv.org/abs/2612.29151)
*Jinsong Liu, Xingsi Pu* · `math.CV` · arXiv:2612.29151v1 · relevance 0.07

- **In one sentence**: The paper shows that every complete totally geodesic complex submanifold of a Teichmüller space is biholomorphic to a bounded domain, and that in complex dimension at least two such domains have no locally convex boundary points, with a classification of the dimension-two cases into five examples.
- **In plain words**: The paper studies special smooth "flat-like" slices inside a space that parametrizes shapes of Riemann surfaces (Teichmüller space). It asks what these slices look like when viewed as complex regions. The authors find that each one can be mapped, in a smooth and reversible way, onto a bounded region, and that none of the higher-dimensional ones has a boundary point where the region bends convexly, which the abstract presents as a key constraint.
- **Why it matters**: Teichmüller spaces are central to the geometry of surfaces and to complex analysis, so knowing which special sub-regions exist and what shape they can take is a structural question. The text does not say how these results connect to other areas, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Teichmüller space: a space whose points represent different complex structures (ways of measuring shape) on one fixed surface.
- Complex submanifold: a smooth subset that is itself a complex space, locally like complex coordinates.
- Totally geodesic: a subset that contains the shortest paths (geodesics) between its own points, so it is "flat" in the surrounding space's geometry.
- Biholomorphic: there is a smooth, invertible, complex-preserving map between two regions; they are the same complex shape.
- Bounded domain: an open region that fits inside some finite ball.
- Locally convex boundary point: near that point the boundary curves so the region lies on one side, like the inside of a ball.
- Dihedral surfaces, Desboves locus: specific named examples of surfaces or subspaces, not defined in the text. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that every connected complete totally geodesic complex submanifold of a Teichm\"uller space is biholomorphic to a bounded domain. Moreover, if the complex dimension of the submanifold is at least two, then no such domain has a locally convex boundary point. In complex dimension two, we show that up to biholomorphism there are exactly five such submanifolds, namely the Teichm\"uller space of the five-punctured sphere and the lifts of the three dihedral surfaces and the Desboves locus.

</details>

## Operator algebras and spectral theory

### [Von Neumann algebras of limit groups and free complementation](https://arxiv.org/abs/2612.29318)
*{\L}ukasz Grabowski, Melchior Wirth* · `math.OA` · arXiv:2612.29318v1 · relevance 0.28

- **In one sentence**: The paper shows that group von Neumann algebras of nonabelian limit groups are free group factors, and proves free-complementation results for algebras generated by words in Haar unitaries of tracial free products, including for maximal amenable MASAs of Boutonnet and Popa.
- **In plain words**: This is research in pure mathematics about the algebraic objects that arise from groups, which are collections of symmetries that can be combined. The authors study a family of groups called limit groups and show that a certain algebra built from each one is the same, up to isomorphism, as a standard model called a free group factor. They also show that certain subalgebras built from words in "free" pieces have a complementary free piece, a kind of matching partner inside the larger structure.
- **Why it matters**: The text gives the main statements but not their wider consequences, so the significance beyond operator algebra theory is unclear from this summary. The result on Boutonnet and Popa's maximal amenable MASAs suggests a link to the classification of these subalgebras, which specialists would be the best judges of.
- **Background needed**: - Group von Neumann algebra: an algebra of operators built from a group, capturing its structure in a way that survives limits.
- Free group factor: a standard, central model algebra in this field, built from free groups.
- Limit group: a type of finitely generated group with a specific algebraic structure, closely related to free groups.
- Tracial free product: a way of combining two or more algebras with a trace (a generalised averaging or measurement) so that their pieces are mutually independent, as in "free" probability.
- Haar unitary: a random-like unitary operator with a uniform distribution, used as a generator.
- MASA (maximal abelian self-adjoint subalgebra): a largest commutative subalgebra; "amenable" means it is well-behaved in a technical sense.
- Free complement: a second algebra which, together with the first, generates the whole structure as a free product. · level: research-level

<details><summary>Original abstract</summary>

We show that the group von Neumann algebra of every nonabelian limit group is isomorphic to the free group factor. Furthermore, for a tracial free product $M=M_1\ast\ldots\ast M_n$ and Haar unitaries $a_i\in M_i$, we show that if $W\in F_n$ is a nontrivial word which is neither a proper power nor conjugate to a power of a canonical generator, then the von Neumann algebra generated by $W(a_1,\ldots,a_n)$ has a free complement consisting of a free product of unitary conjugates of the original summands. We establish an analogous result for weighted sums of free semicircular elements. In particular, we show that the maximal amenable MASAs constructed by Boutonnet and Popa are freely complemented.

</details>

### [SAT spaces and a Noncommutative Nevo-Zimmer Factor Theorem](https://arxiv.org/abs/2612.27479)
*Uri Bader, Guy Salomon* · `math.OA` · arXiv:2612.27479v1 · relevance 0.21

- **In one sentence**: The paper introduces "B-states" (normal G-equivariant unital completely positive maps into L^∞(B) for a strongly approximately transitive G-space B) and uses them to prove a noncommutative Nevo–Zimmer factor theorem for G-von Neumann algebras when G is a higher-rank connected semisimple Lie group and P is a minimal parabolic subgroup.
- **In plain words**: This is about symmetric structures in operator algebras, which are noncommutative generalizations of spaces of functions. The authors study maps that respect a large symmetry group G and send an algebra into functions on a space B that is "approximately transitive" under G. They show such maps are determined by a simple probability measure, and use this to describe which symmetric subalgebras must sit between the functions on the boundary G/P and the original algebra.
- **Why it matters**: The text claims a classification-type result: under these symmetry conditions, the boundary part of a symmetric subalgebra is always of the form L^∞(G/Q) for some parabolic Q, and the equality Q = G is tied to invariance of a state. It extends a known commutative-style factor theorem (Nevo–Zimmer) to the noncommutative setting; the broader significance beyond this is not stated in the text.
- **Background needed**: - Von Neumann algebra: a closed algebra of bounded operators on a Hilbert space, the noncommutative analogue of measurable functions.
- Completely positive (UCP) map: a linear map preserving positivity in a strong matrix-amplified sense, unital meaning it sends 1 to 1; often thought of as a generalized averaging or "state-like" operation.
- Normal map: one compatible with limits of increasing nets of operators (a continuity condition).
- G-equivariant / G-invariant: commuting with the action of a group G of symmetries.
- Semisimple Lie group of real rank at least two: a continuous symmetry group (e.g., SL(n,R) for n≥3) with a rich, higher-dimensional structure.
- Minimal parabolic subgroup P and flag space G/P: the group-theoretic setting of the boundary of the symmetric space; G/Q for intermediate parabolics Q indexes the possible boundary pieces.
- Ergodicity: no nontrivial invariant pieces under the group action.
- Nevo–Zimmer theorem: classical result on factors of measure-preserving actions of higher-rank groups. · level: research-level

<details><summary>Original abstract</summary>

We introduce and study $B$-states, namely normal $G$-equivariant unital completely positive maps on $G$-von Neumann algebras into $L^\infty(B)$, and we focus on the case where $B$ is a strongly approximately transitive (SAT) $G$-space. Our first main result is that, for every $G$-von Neumann algebra $M$ and every probability measure $\nu$ representing the measure class of $B$, composition with $\nu$ induces an order isomorphism from the cone of normal maps ${\mathrm CP}_G^{\mathrm n}(M,L^\infty(B))$ onto its image in $M_*^+$. As a consequence, an ergodic $G$-von Neumann algebra admits at most one normal $G$-equivariant UCP map into $L^\infty(B)$. We apply this framework to prove a noncommutative Nevo-Zimmer factor theorem. Let $G$ be a connected semisimple Lie group of real rank at least two, with finite center and no compact factors, and let $P<G$ be a minimal parabolic subgroup. Given a normal faithful invariant irreducibly ergodic UCP map $\varphi : M \to B(H)$ and a $G$-invariant von Neumann subalgebra $N\subseteq L^\infty(G/P)\bar\otimes M$ containing $1\otimes M^G$, we show that its boundary algebra is of the form $L^\infty(G/Q)$ for a parabolic subgroup $P\leq Q\leq G$. Moreover, for every vector state of $\varphi$ there is a normal $G$-equivariant conditional expectation $N\to L^\infty(G/Q)$ preserving the corresponding scalar state. In particular, $Q=G$ precisely when the restricted operator-valued state is $G$-invariant.

</details>

## Algebra

### [Finite $p$-groups with two nonlinear irreducible codegrees](https://arxiv.org/abs/2612.29031)
*Jiwei Zheng, Heng Lv* · `math.GR` · arXiv:2612.29031v1 · relevance 0.26

- **In one sentence**: The paper proves that finite p-groups whose nonlinear irreducible characters take exactly two distinct codegrees have nilpotency class at most 4.
- **In plain words**: The paper studies finite groups of a special kind (p-groups, where the size is a power of a prime) and how their "representations" behave. A key measure is the codegree, a number built from the group's size and a representation's dimension. The authors show that if every non-trivial representation in such a group has one of exactly two codegree values, the group cannot be too tangled: its layered structure is limited to at most 4 levels.
- **Why it matters**: The result gives a concrete, checkable bound on how complicated these groups can be under a tight numerical constraint, which is the kind of classification statement algebraists aim for. The text itself does not say what wider applications it has, so its broader significance is uncertain beyond this line of research.
- **Background needed**: - Finite group: a group with finitely many elements.
- p-group: a finite group whose order is a power of a prime p.
- Irreducible character: a basic building block of how a group acts on vectors (a representation), with a dimension, called its degree.
- Codegree: for a character χ, the size of G divided by the size of the kernel of χ, then divided by χ(1); a number attached to each representation.
- Nonlinear character: an irreducible character with degree greater than 1.
- Nilpotency class: how many layers of commutator steps it takes to collapse the group to the identity; a measure of how far the group is from abelian. · level: research-level

<details><summary>Original abstract</summary>

For an irreducible character $\chi$ of a finite group $G$, its codegree is defined by $cod(\chi)=|G:\ker\chi|/\chi(1)$. We proved that finite $p$-groups in which all nonlinear irreducible characters have exactly two codegrees have nilpotency class at most $4$.

</details>

### [The solvability problem for flat pseudo-Riemannian Lie groups](https://arxiv.org/abs/2612.27447)
*Sofiane Bouarroudj, Hamza El Ouali* · `math.DG` · arXiv:2612.27447v1 · relevance 0.23

- **In one sentence**: The paper proves that flat pseudo-Riemannian Lie algebras (and groups) of index at most two are solvable, shows the bound is sharp via a seven-dimensional counterexample in signature (3,4), and deduces that non-solvable examples need dimension at least seven.
- **In plain words**: The paper studies a classification question about certain symmetric shapes built on groups of continuous symmetries (Lie groups). It asks when such a group that carries a "flat" geometry, where the curvature is zero in a suitable sense, must be solvable, meaning built up in a simple layered way. The authors show that this is always true when the metric's index (the smaller count of positive or negative directions) is at most two, and they give a seven-dimensional example where it fails for index three.
- **Why it matters**: This settles a question posed by Baues and closes a gap between earlier results in index 0 and 1 and a known non-solvable example in signature (4,4). It is a precise, self-contained result in algebra and geometry; its wider significance beyond this specialist area is not stated in the text.
- **Background needed**: - Lie group: a smooth group of continuous symmetries; its Lie algebra is its linearised version.
- Pseudo-Riemannian metric: a way of measuring lengths and angles that may be positive in some directions and negative in others; the signature (p, n-p) counts these directions.
- Index: the smaller of p and n-p; index at most two means at most two negative (or positive) directions.
- Flat: the Levi-Civita curvature is zero, so the geometry is locally like flat space.
- Solvable: built up by repeatedly taking commutators into a chain that ends at zero; a mild form of "simplicity" in group structure.
- Semisimple ideal and Levi subalgebra: standard structural pieces of a Lie algebra used in the proof.
- Totally isotropic subspace: a subspace on which the metric vanishes identically. · level: research-level

<details><summary>Original abstract</summary>

We settle the solvability problem for connected Lie groups carrying a flat left-invariant pseudo-Riemannian metric: such a Lie group, of signature $(p,n-p)$, is necessarily solvable if and only if $\min(p,n-p)\le 2$ or $n\le 6$. At the level of Lie algebras, a flat pseudo-Riemannian Lie algebra is a real Lie algebra with a nondegenerate symmetric bilinear form whose Levi-Civita product is flat. These were known to be solvable in index $0$ by a theorem of Milnor and in index $1$ by the work of Duncan and Ihrig, whereas a non-solvable example of signature $(4,4)$ was known. We prove that every flat pseudo-Riemannian Lie algebra of index at most two is solvable; no assumption of unimodularity, completeness or nilpotency is made. We also show that this is sharp: the seven-dimensional Lie algebra $\mathfrak{gl}_2(\mathbb{R})\ltimes\mathfrak{h}_3$ carries a flat metric of signature $(3,4)$ without being solvable, and direct sums with flat abelian Lie algebras yield non-solvable examples in every signature $(p,n-p)$ with $\min(p,n-p)\ge3$ and $n\ge7$. This answers both parts of a question of Baues. The solvability theorem is deduced from three statements which hold in every signature and which concern semisimple ideals and the action of a Levi subalgebra on invariant totally isotropic subspaces. Finally, we show that a non-solvable flat pseudo-Riemannian Lie algebra has dimension at least seven, so that the example has minimal dimension.

</details>

## Representation theory

### [Elliptic GKLO homomorphism: unshifted case](https://arxiv.org/abs/2612.28636)
*Artem Kalmykov* · `math.QA` · arXiv:2612.28636v1 · relevance 0.16

- **In one sentence**: The paper constructs an elliptic analogue of the GKLO map, sending the elliptic quantum group of a simple Lie algebra to an algebra of difference operators, and relates its classical limit to the Poisson structure on Feigin-Odesskii moduli spaces of Borel structures on elliptic-curve bundles.
- **In plain words**: This paper is about a mathematical dictionary between two algebraic objects that come from symmetry theory in physics and mathematics. The authors build a new map of this kind in the elliptic setting, where the usual setting is replaced by one tied to an elliptic curve (a smooth doughnut-shaped curve in algebraic geometry). They also check what happens in the classical limit, where the algebra becomes a Poisson structure, a geometric way of describing how quantities interact.
- **Why it matters**: The text presents this as an elliptic version of an existing construction for Yangians and quantum affine algebras, and it links that construction to moduli spaces studied in geometry. The text does not say what further applications it may have, so its wider significance is unclear from the summary alone.
- **Background needed**: - Lie algebra: an abstract algebraic structure describing continuous symmetries.
- Quantum group: a deformed, non-commutative version of a symmetry algebra, used in integrable systems.
- Yangian / quantum affine algebra: related families of quantum groups, the setting of the original GKLO map.
- GKLO map: a known homomorphism (structure-preserving map) from these quantum groups into algebras of difference operators (shift operators acting on functions).
- Elliptic curve: a smooth cubic curve with a group structure; "elliptic" versions replace trigonometric or rational functions with elliptic functions.
- Poisson structure: a bracket on functions giving the classical (non-quantum) shadow of a quantum algebra.
- Moduli space: a geometric space whose points classify certain objects, here Borel structures on vector bundles over elliptic curves. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we introduce a homomorphism from the elliptic quantum group of a simple Lie algebra to the algebra of difference operators, an elliptic version of the Gerasimov-Kharchev-Lebedev-Oblezin map for Yangians and quantum affine algebras. We relate its classical limit to the Poisson structure on Feigin-Odesskii moduli spaces of Borel structures on bundles on elliptic curves.

</details>

### [Involutions on Felder's filtration of the Kashiwara-Vergne Lie algebra](https://arxiv.org/abs/2612.28890)
*Kota Baba* · `math.QA` · arXiv:2612.28890v1 · relevance 0.15

- **In one sentence**: The paper shows that a known involution (a symmetry swapping two generator indices) on the Kashiwara-Vergne Lie algebra also preserves the subalgebras in Felder's descending filtration, by lifting it to a chain involution on a graph complex that respects the internal loop number filtration.
- **In plain words**: This paper studies a mathematical structure called the Kashiwara-Vergne Lie algebra, which lives inside a larger algebra of symmetries of a free (non-commuting) algebra on n generators. The author looks at a built-in "reflection" of this structure, which swaps two of the generators, and at a nested sequence of smaller pieces called Felder's filtration. The result is that the reflection keeps every piece of that nested sequence in place, and the proof works by transferring the reflection onto a related combinatorial object built from graphs.
- **Why it matters**: The text is brief and gives only the statement and proof strategy, so its wider significance is not shown here. It sits in the study of Kashiwara-Vergne Lie algebras, which are linked to deformation quantization and to the Grothendieck-Teichmüller group, but the abstract does not say how this result feeds into those links.
- **Background needed**: - Lie algebra: a vector space with a bracket operation, used to describe symmetries.
- Free Lie algebra on n generators: the Lie algebra built from n symbols with no relations beyond the bracket rules.
- Derivation: a rule for applying a symbol-changing map that obeys a product-rule-like law; "special" derivations satisfy an extra condition.
- Involution: a map that, applied twice, returns you to the start (a kind of mirror symmetry).
- Descending filtration: a nested chain of subspaces, each contained in the previous one.
- Graph complex: a chain-like structure whose pieces are graphs, used to encode algebraic objects combinatorially.
- Internal loop number: a count of independent cycles inside a graph, used here to grade the filtration. · level: research-level

<details><summary>Original abstract</summary>

We study involutions on descending filtrations constructed by M. Felder associated with the Kashiwara--Vergne Lie algebras. For each integer $n\ge2$, the Kashiwara--Vergne Lie algebra is realized as a Lie subalgebra of the special derivations of the free Lie algebra on $n$ generators. It admits an involution corresponding to the transposition exchanging $1$ and $n+1$. We prove that this involution also preserves the Lie subalgebras in Felder's filtration associated with the Kashiwara--Vergne Lie algebra. The proof lifts this involution to a chain involution on the graph complex that preserves the filtration by internal loop number.

</details>

## Number theory

### [Existence of an integral basis for Drinfeld modular forms of level $\Gamma_0(\mathfrak{n})$](https://arxiv.org/abs/2612.29223)
*Tarun Dalal* · `math.NT` · arXiv:2612.29223v1 · relevance 0.36

- **In one sentence**: The paper proves that Drinfeld modular forms of given weight and type for the congruence subgroup Γ0(n) over F_q[T] admit a basis whose Fourier-type expansions at the cusp ∞ have coefficients in A = F_q[T].
- **In plain words**: This is about a special class of functions studied in number theory over a function field, where the role of the integers is played by polynomials over a finite field. The paper shows that the space of these functions, with a fixed weight and type and a fixed level condition, can be built from a set of basic functions whose expansions at one special point (the cusp at infinity) use only coefficients taken from the polynomial ring. The text given is only the abstract, so the methods and details of the proof are not shown here.
- **Why it matters**: Integral bases are useful because they keep arithmetic information in a controlled form, which matters when studying how these forms behave under reduction or when building families of forms. The text does not say what applications it leads to, so its wider significance is unclear from this summary alone.
- **Background needed**: - Drinfeld modular forms: analogues of classical modular forms, where the upper half-plane is replaced by a setting over a function field.
- Function field F_q[T]: polynomials in T with coefficients in a finite field F_q; this plays the role of the integers A.
- Level Γ0(n): a congruence condition on the group of transformations, with n a polynomial in A that controls the level.
- Weight and type: two integer indices that label the transformation behaviour of a form.
- Cusp at infinity and expansion: the way a form is written as a series in a local variable near ∞, whose coefficients are the "integral" data.
- Basis: a set of forms from which every form in the space can be built by combining them. · level: research-level

<details><summary>Original abstract</summary>

In this article we prove that the space of Drinfeld modular forms of weight $k$, type $l$ for $\Gamma_0(\mathfrak{n})$ has a basis consisting of Drinfeld modular forms whose expansion at the cusp $\infty$ has coefficients in $A:=\mathbb{F}_q[T]$.

</details>

### [Classes in $K_2$ of universal elliptic curves](https://arxiv.org/abs/2612.27556)
*Andrew Graham, Aleksander Horawa, Pedro Lack et al.* · `math.NT` · arXiv:2612.27556v1 · relevance 0.28

- **In one sentence**: The paper constructs classes in K_2 of the universal elliptic curve over Y(N), expresses their regulators as Eichler-style integrals of weight-3 Eisenstein series, and uses constant terms at cusps to decide integrality for rational fibers, with applications to CM points and the families over Y(3) and Y_1(4).
- **In plain words**: The paper studies a family of algebraic objects attached to elliptic curves (smooth curves with a group structure, used throughout number theory). The authors build specific elements of a group called K_2 for these curves and measure them with a quantity called a regulator, which they express as an integral of a special function known as an Eisenstein series. They then use the values of these functions at special boundary points (cusps) to decide whether the elements are "integral," and check the resulting identities for particular families and special curves, including some identities verified numerically.
- **Why it matters**: The work links K-theory invariants of elliptic curves to special values of L-functions, a central theme in modern number theory (in the spirit of Beilinson's conjectures). The text does not state how far the identities extend beyond the cases treated, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group law, parametrized by modular data; the "universal" elliptic curve is a single family over a modular curve Y(N) that contains every elliptic curve with level-N structure.
- K_2 group: an algebraic invariant of a field or curve built from products of units; its elements can be measured by a regulator, a real number obtained from an integral.
- Eisenstein series of weight 3: a standard special function on the upper half-plane, with "constant terms" at cusps giving its values at boundary points.
- Eichler integral: an integral of a modular form that behaves like an antiderivative, used to compute regulators.
- L(E, 2): the value at s=2 of the L-function of an elliptic curve, a central object in arithmetic.
- CM point: an elliptic curve with complex multiplication, a special, highly symmetric case.
- Integrality: whether a class comes from an integral (not just rational) structure on the curve. · level: research-level

<details><summary>Original abstract</summary>

We construct classes in $K_2$ of the universal elliptic curve over $Y(N)$ and express their regulators as Eichler-style integrals of Eisenstein series of weight 3. We show that the constant terms of these Eisenstein series at cusps determine the integrality of the classes in $K_2(E)$ for rational fibers $E$ of the universal elliptic curve. We apply this criterion and the formulae for the regulators to CM points and to the universal families over $Y(3)$ and $Y_1(4)$, obtaining explicit identities (theoretical and numerical) relating the Eisenstein integrals to special values $L(E, 2)$.

</details>

## Algebraic geometry

### [From Hermitian Line Bundle Connections to Elliptic Curves via Closed Curves](https://arxiv.org/abs/2612.27618)
*Leonardo A. Cano G* · `math.DG` · arXiv:2612.27618v1 · relevance 0.18

- **In one sentence**: The paper defines a map from U(1)-connections on principal circle bundles over compact surfaces to the moduli space of elliptic curves, parameterized by a closed curve, and analyzes how the curve's homology class controls the holonomy and the resulting complex structures.
- **In plain words**: The paper studies a way of turning geometric data about circles twisting over a surface (a "connection") into a shape-type object called an elliptic curve. The authors look at how the curve drawn on the surface affects this process. They report that curves that are topologically trivial give rigid results, while curves with non-trivial topology allow more variety, which is explored with a genus-one example.
- **Why it matters**: The text claims a sharp split between the trivial and non-trivial homology cases and gives explicit genus-one computations, which is the main evidence offered. It is unclear from the abstract how far these results extend beyond genus one or what concrete applications they have; the connection to modular behavior is stated but not developed in the text provided.
- **Background needed**: - Principal circle bundle: a space where a circle is attached at every point of a surface, like a twisted family of circles.
- U(1)-connection: a rule for moving around that bundle; it measures how the twisting accumulates, via curvature.
- Holonomy: the total twist picked up when going around a closed loop.
- Homology class: a way of classifying closed curves by whether they can be deformed into one another or shrunk to nothing; "null-homologous" means it is effectively trivial.
- Elliptic curve: a torus-shaped complex curve, classified by a parameter; the moduli space is the space of all such shapes.
- Genus: the number of holes in a surface; genus one is a torus.
- Complex structure: a way of defining angles and shapes on a surface, which determines its conformal geometry. · level: research-level

<details><summary>Original abstract</summary>

We study a geometrically inspired map $\Psi_c$ from the space of $U(1)$-connections on principal circle bundles over compact surfaces to the moduli space of elliptic curves, parameterized by a closed curve $c$. By analyzing the interplay between the curvature of the connection and the topology of the curve, we establish a sharp dichotomy between the homologically trivial and non-trivial regimes. Specifically, we prove that while the holonomy exhibits strict rigidity when $c$ is null-homologous, non-trivial homology classes introduce topological degrees of freedom governed by flat holonomy cocycles, enabling a systematic exploration of the moduli space. Explicit computations in the genus-one case illustrate how connection data reconstructs complex structures and captures modular behavior.

</details>

### [The rational cohomology of A_4 and A_5](https://arxiv.org/abs/2612.28902)
*Caleb Ji, Sam Payne* · `math.AG` · arXiv:2612.28902v1 · relevance 0.12

- **In one sentence**: Computes the rational cohomology, with mixed Hodge structure, of the moduli spaces A_4 and A_5 of principally polarized abelian varieties of dimensions 4 and 5, using Franke's automorphic-forms approach together with Chenevier–Lannes classification and the Cai–Friedberg–Kaplan transfer theorem.</one_liner>
<parameter name="plain">The paper studies the topology of the space that parametrizes certain families of higher-dimensional "abelian varieties," which are geometric shapes that behave like higher-dimensional tori. The authors work out the algebraic "holes" of these spaces for dimensions 4 and 5. They report that the odd-degree part of A_4 vanishes, that a single odd-degree group in A_5 is the only one of its kind there, and that the value zeta(5) appears as a period tied to one cohomology group of A_5.
- **Why it matters**: Cohomology of these moduli spaces is a central object in algebraic geometry and number theory, and the answers link it to automorphic forms, which is the stated reason for interest. The text does not say more about wider consequences, so the broader significance is not clear from this abstract alone.
- **Background needed**: - Moduli space A_g: the space whose points are principally polarized abelian varieties of dimension g (higher-dimensional analogues of elliptic curves).
- Rational cohomology: a standard invariant that counts independent "holes" of a space in each dimension, computed with rational numbers.
- Mixed Hodge structure: extra data on cohomology that records arithmetic and complex-geometric information together.
- Automorphic forms and representations: highly symmetric functions and their associated objects, central to modern number theory; "conductor 1" and "motivic weight" are restrictions on these objects.
- Zeta(5): the Riemann zeta function evaluated at 5, a number whose arithmetic nature is a classical question; "period" means it arises as an integral of algebraic data.
- Tate twist: a standard shift in the weight of a Hodge structure. · level: research-level

<details><summary>Original abstract</summary>

We compute the rational cohomology of the moduli space A_g of principally polarized abelian varieties of dimension g, for g = 4 and g = 5, together with its mixed Hodge structure. In particular, we show that the odd cohomology of A_4 vanishes, H^{15}(A_5) is the only nonvanishing odd cohomology group of A_5, and zeta(5) is a period of a Tate twist of H^{20}(A_5). We use a theorem of Franke relating the cohomology of A_g to automorphic forms, a classification theorem of Chenevier and Lannes for cuspidal algebraic automorphic representations of conductor 1 and low motivic weight, and a transfer theorem of Cai, Friedberg, and Kaplan.

</details>

## Topology

### [Bounding the Topological Loss of Subsampled Scalar Fields](https://arxiv.org/abs/2612.27289)
*Tao Hou, Yasong Liu* · `cs.GR` · arXiv:2612.27289v1 · relevance 0.21

- **In one sentence**: A theoretical and empirical study of how subsampling a 2D or higher scalar field affects persistent homology, bounding the loss in persistence barcodes and the displacement of creator/destroyer vertices under Lipschitz assumptions.
- **In plain words**: Scientific simulations often produce huge grids of measurements, and one cheap way to shrink them is to keep only every few points. This paper asks what that shrinking does to the shapes and features (peaks, loops, valleys) that a topological tool called persistent homology extracts from the data. The authors find that the loss of information grows with how coarsely the data is subsampled and how steeply the data changes, and that the spots where features are located can move a lot under small changes, though under extra assumptions they can bound how far those locations move for 1D features in 2D data.
- **Why it matters**: As data sets grow, people need principled ways to reduce them without losing the features that matter, and this gives explicit statements about when simple subsampling is safe. The text does not indicate specific applications or adoption beyond the authors' own experiments, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Scalar field: a value (like temperature or density) defined at every point of a grid or domain.
- Persistent homology: a method that tracks holes, loops and connected pieces of the data across all threshold levels, recording when each feature appears and disappears.
- Persistence barcode: a set of bars, one per feature, showing how long each feature lasts; the main summary persistent homology produces.
- Creator and destroyer vertices: the grid locations where a feature is born and where it dies, which tell you where in the original data the feature sits.
- Subsampling stride: how many grid points are skipped between kept points.
- Lipschitz constant: a bound on how fast the data can change from point to point; a larger value means rougher data.
- Stability: whether small changes in input cause only small changes in output; the abstract says locators are generally unstable. · level: research-level

<details><summary>Original abstract</summary>

Topological features play an important role in analyzing scalar field data, with persistent homology being one of the major tools for extracting such features. Due to the increasingly large size of scalar fields being produced, one naturally seeks data reduction techniques for lowering the cost of handling such data. Among all the data reduction techniques, subsampling remains a fundamental one due to its simplicity. This paper provides a theoretical study of the impact of subsampling on the topological features provided by persistent homology. We first find that the information loss on the persistence barcodes (the main topological descriptors provided by persistent homology) increases with the subsampling strides and the Lipschitz constant of the data. We then study the impact of the subsampling on the creator and destroyer vertices for persistent homology, which help locate the topological features in the original data domain. We find that the creator and destroyer vertices can exhibit arbitrarily large changes over slight perturbations caused by subsampling. This is consistent with the general observation that persistence homology locators are unstable under perturbations of the data. Despite this, by making additional assumptions on the data, we are able to prove a bound on the distances between the creator and destroyer vertices before and after the subsampling for 1-dimensional persistent homology on 2D scalar fields. We also conduct experiments on various datasets that empirically support our theoretical findings.

</details>

### [Exotic representation spheres](https://arxiv.org/abs/2612.27664)
*Nicholas J. Kuhn, J. D. Quigley, Oliver H. Wang* · `math.AT` · arXiv:2612.27664v1 · relevance 0.18

- **In one sentence**: Relates smooth nontrivial C_p-actions (odd prime p) on exotic spheres to equivariant stable homotopy theory, yielding existence results for such actions in many dimensions and families, and restrictions on fixed-point dimensions where actions may exist.
- **In plain words**: The paper asks which "exotic" spheres, which are strange smooth versions of the ordinary round sphere, can be given a symmetry of order p (p an odd prime) that rotates them without being trivial. It connects this question to a tool from algebraic topology called equivariant stable homotopy theory. The authors report that all exotic spheres below a certain dimension admit such symmetries when p is at least 5, and that many explicit infinite families do too.
- **Why it matters**: It sharpens classical results about symmetries of exotic spheres and extends them to a broad class, including spheres detected by chromatic homotopy theory families. The connection to deep tools in homotopy theory is the main point of interest; the full significance for the field depends on details not in the summary.
- **Background needed**: - Sphere: the set of points at equal distance from a center; in high dimensions, a smooth manifold.
- Exotic sphere: a smooth manifold that is topologically a sphere but not smoothly equivalent to the standard one.
- Group action: a way a group (here the cyclic group of order p, C_p) acts on a space by symmetries.
- Fixed points: points left unchanged by the symmetry; their dimension is a key invariant.
- Stable homotopy theory: a framework for classifying maps between spheres, with equivariant versions for groups acting.
- Chromatic homotopy theory and v_n-periodic families: organized families of stable homotopy elements used to detect exotic spheres. · level: research-level

<details><summary>Original abstract</summary>

Let $p$ be an odd prime. We relate smooth nontrivial $C_p$-actions on exotic spheres to equivariant stable homotopy theory, allowing us to recover, refine, and generalize many classical results about group actions on exotic spheres. We show that all exotic spheres of dimension less than $2p^3-2p^2+2p-5$ admit smooth nontrivial $C_p$-actions for primes $p \geq 5$. We also show that many explicit infinite families of exotic spheres admit smooth nontrivial $C_p$-actions, and for other infinite families, we obtain restrictions on the possible dimensions of the fixed points of such actions if they exist. Finally, we show that almost all exotic spheres detected by any ``$v_n$-periodic family" (for instance, exotic spheres detected by Greek letter families from chromatic homotopy theory) admit smooth nontrivial $C_p$-actions.

</details>

## Dynamical systems

### [Kernelized Koopman Representation Geometry Governs Transient Amplification in Neural Dynamical Systems](https://arxiv.org/abs/2612.27407)
*Himanshu Singh* · `math.DS` · arXiv:2612.27407v1 · relevance 0.19

- **In one sentence**: The paper argues that the kernel-induced geometry of the Koopman operator in an RKHS, not just its spectrum, controls finite-time transient amplification and pseudospectral behavior in kernel Koopman surrogates of neural dynamical systems, and proposes these diagnostics for assessing such models.
- **In plain words**: The paper looks at computer models that try to mimic how neural systems change over time, built with a data-driven method called Koopman analysis. It finds that the choice of kernel (the mathematical rule used to measure similarity between data points) can make the same underlying dynamics look very different over short time spans, even when the long-run behavior matches. The authors use a few measurements of short-term growth to compare four kernels across three neural systems.
- **Why it matters**: Models of neural activity are often used for prediction or for simulating perturbations, so a model that briefly amplifies errors or signals in misleading ways could give wrong conclusions. The text suggests these checks could be used before a model is relied on, but the text does not show how well they work in practice or how they compare with other validation methods.
- **Background needed**: - Dynamical system: a rule describing how a state (e.g., neural activity) evolves over time.
- Koopman operator: a linear operator that tracks how measurements of a nonlinear system evolve; data-driven methods estimate it from recordings or simulations.
- Kernel and RKHS (reproducing kernel Hilbert space): a kernel scores similarity between data points; the associated space defines the geometry used to represent the operator.
- Spectrum and eigenvalues: long-run modes of growth or decay. Transient amplification means short-term growth that the spectrum alone does not predict.
- Pseudospectrum and Kreiss constant: tools that measure how sensitive and how strongly a matrix or operator can amplify states over finite times. · level: research-level

<details><summary>Original abstract</summary>

We study how kernel representation geometry shapes finite-time behavior in the Koopman surrogates of neural dynamical systems. Although data-driven algorithms to reconstruct such transfer operators, in particular, Koopman operators, are common, their issue of producing correlation-based transient amplification remains largely unexplored. This phenomenon is due to the kernel-induced representation geometry on the Koopman operator from the corresponding reproducing kernel Hilbert space (RKHS) and is not apparent from the spectrum alone. We quantify this framework with the help of finite-time operator growth, pesudospectral analysis, and the Kreiss constant and apply them to three neural dynamical systems. Across these systems, different kernel representations produce markedly different finite-time amplification and pseudospectral behavior despite being trained on the same underlying dynamics. Our results demonstrate the existence of kernel hierarchy in four kernels for the Koopman operator representation inside respective RKHSs, and therefore those Koopman surrogates are not representation neutral. Our analysis can serve as a practical tool for assessing kernel Koopman models of neural dynamical systems before they are employed for prediction or perturbation-response analysis.

</details>

### [Infinite sets with few differences](https://arxiv.org/abs/2612.27646)
*Joel Moreira, Akshat Mudgal* · `math.NT` · arXiv:2612.27646v1 · relevance 0.16

- **In one sentence**: The paper proves a qualitatively optimal structure theorem for infinite subsets of Z^s whose difference set has lower Banach density at most (2+δ) times the upper Banach density of the set, for small δ > 0.
- **In plain words**: The paper studies infinite collections of whole-number points, such as sets of integer lattice points, that are "spread out" in a specific density sense. It asks what such a set must look like if the set of all pairwise differences is not much denser than the set itself. The authors show that, under this condition, the set must have a strongly constrained structure, and they prove this using a mix of analysis, additive combinatorics, and ergodic theory.
- **Why it matters**: Structure theorems of this kind tell us when a set with small "doubling" of differences must look like a simple geometric object, which links to classical results in additive combinatorics such as Freiman-type theorems. The text does not state further applications, so beyond this connection the wider significance is unclear from the abstract alone.
- **Background needed**: - Integers and lattice points Z^s: points with whole-number coordinates in s-dimensional space.
- Difference set A-A: all numbers of the form a - b for a, b in A.
- Banach density: a way to measure how densely a set of integers fills long stretches, using the worst-case (lower) and best-case (upper) density over long intervals or boxes.
- Structure theorem: a result saying that sets with a given property must resemble a specific model, such as a subset of a generalized arithmetic progression or a periodic set.
- Additive combinatorics: the study of how addition and subtraction constrain the structure of sets of numbers.
- Ergodic theory: the study of long-run averages under repeated transformations, used here as a tool. · level: research-level

<details><summary>Original abstract</summary>

We prove a qualitatively optimal structure theorem for infinite sets $A \subseteq \mathbb{Z}^s$ satisfying $d_*(A-A) \leq (2 + \delta)d^*(A)$, where $d_*(A)$ and $d^*(A)$ denote the lower and upper Banach densities of $A$ respectively and where $\delta>0$ is assumed to be sufficiently small and $s\in\mathbb{N}$ is arbitrary. We use a combination of ideas from analysis, additive combinatorics and ergodic theory.

</details>

## Combinatorics

### [Correspondence colourings of dense random graphs](https://arxiv.org/abs/2612.27872)
*Meng Chen, Ruifang Liu, Zhifei Yan* · `math.CO` · arXiv:2612.27872v1 · relevance 0.19

- **In one sentence**: The paper determines, up to constant factors, the correspondence chromatic number of dense Erdős–Rényi random graphs G(n,p) as Θ(n/log n) with high probability, confirming a conjecture of Dvořák and Yepremyan that had been known only up to an upper bound of O(n/√log n).
- **In plain words**: The paper studies how many colours are needed to colour a network of points and connections when each point is only allowed to choose from its own list, and the rule for clashing choices is a flexible matching rather than a fixed "different colours" rule. It looks at random networks where every pair of points is joined with a fixed chance p, and shows that, with high probability, the list size needed grows like n divided by log n. This settles a guess made by earlier researchers, who had only shown a weaker upper limit.
- **Why it matters**: The result closes a gap between an earlier upper bound and a matching order of growth, which makes the answer for dense random graphs essentially known. The text also notes a consequence for the correspondence version of Hadwiger's conjecture, a well-known open problem linking colouring to graph minors, though the text does not say how far this moves that conjecture itself.
- **Background needed**: - Graph colouring: assigning labels (colours) to vertices so that adjacent vertices get different labels; the chromatic number is the fewest colours needed.
- List colouring: each vertex has its own allowed list of colours, and the question is how long lists must be to guarantee a valid colouring.
- Correspondence (DP) colouring: a generalisation where each edge carries a matching saying which colour pairs clash; it is harder than list colouring.
- Random graph G(n,p): n vertices, each pair joined independently with probability p; "with high probability" means the chance of the claim failing goes to zero as n grows.
- Big-Theta notation: the quantity is bounded above and below by constant multiples of n/log n.
- Hadwiger's conjecture: a graph with no large complete-graph minor is colourable with few colours; its correspondence analogue is the setting of the consequence. · level: research-level

<details><summary>Original abstract</summary>

Correspondence colouring generalises list colouring by allowing the pairs of conflicting colours to be specified by a matching on each edge. The correspondence chromatic number $\chi_{DP}(G)$ is the least list size that guarantees a colouring for every such assignment. We prove that, for every fixed $0<p<1$, with high probability, $$\chi_{DP}(G(n,p))=\Theta\left(\frac{n}{\log n}\right).$$ This confirms a conjecture of Dvo\v r\'ak and Yepremyan, who proved an upper bound of $O(n/\sqrt{\log n})$. As a consequence, with high probability a dense random graph satisfies the correspondence colouring analogue of Hadwiger's conjecture.

</details>

### [A counterexample to the Ramsey expansion conjecture](https://arxiv.org/abs/2612.28215)
*Manuel Bodirsky, Jan Hubi\v{c}ka, Mat\v{e}j Kone\v{c}n\'y* · `math.LO` · arXiv:2612.28215v1 · relevance 0.18

- **In one sentence**: The paper gives a relational, finitely bounded class with strong amalgamation that admits no precompact Ramsey expansion, refuting the Ramsey expansion conjecture in that setting.
- **In plain words**: This work is about a question in combinatorics: whether certain infinite structures, described by lists of relations between their elements, can always be enriched with extra information so that a strong Ramsey-type property holds in a controlled way. The paper constructs a specific family of such structures for which this enrichment is impossible, which answers the question negatively. The provided text is only the abstract, so the details of the construction are not shown here.
- **Why it matters**: It settles a conjectured general principle by giving a counterexample, which tells researchers the principle cannot be assumed as stated. Its connection to wider areas such as model theory and topological dynamics is plausible given the terminology, but the text does not spell this out.
- **Background needed**: - Ramsey theory: when a large enough structure is split into pieces, some piece must contain a regular pattern.
- Amalgamation class: a family of finite structures closed under gluing them together in a consistent way; "strong" amalgamation is a stricter gluing condition.
- Finitely bounded: the family is described by a finite set of forbidden small patterns.
- Expansion: adding extra relations or colours to a structure without changing its underlying elements.
- Precompact: a topological finiteness condition on the expanded structure's automorphism group, relevant to how it can be studied as a topological object.
- Conjecture: a proposed general statement that this paper shows is false for some cases. · level: research-level

<details><summary>Original abstract</summary>

We construct a relational finitely bounded strong amalgamation class with no precompact Ramsey expansion.

</details>

## Numerical analysis

### [Properties of orthogonal projections into high-order Crouzeix-Raviart finite element spaces](https://arxiv.org/abs/2612.28903)
*Nis-Erik Bohne* · `math.NA` · arXiv:2612.28903v1 · relevance 0.17

- **In one sentence**: The paper studies H^1 and L^2 orthogonal projections into high-order (odd degree k ≥ 3) Crouzeix–Raviart finite element spaces, showing the H^1 projection differs from the degree-of-freedom quasi-interpolant, is globally supported, and the L^2 projection decays exponentially away from a locally supported source.
- **In plain words**: Numerical methods often approximate a smooth function by a combination of simple piecewise pieces on a mesh. This paper looks at two standard ways of making that best-fit approximation for a family of such pieces (Crouzeix–Raviart elements of odd degree three or higher). It finds that one natural shortcut for the best fit does not match the true best fit, and that the true best fit for one measure spreads out over the whole mesh. For the other measure, a localized input has an effect that fades exponentially with distance, which the authors check with numerical experiments.
- **Why it matters**: The exponential decay result matters for designing and analysing numerical solvers, since it suggests local changes need only be accounted for nearby. The text does not say how far these results reach beyond the cases studied, so their wider practical impact is uncertain.
- **Background needed**: - Finite element method: solving equations by splitting a domain into small cells and using simple polynomial pieces on each.
- Crouzeix–Raviart elements: a specific finite element type whose functions are continuous only at the midpoints of cell faces, not across the whole shared edge.
- Degree k: the polynomial order of the pieces; higher degree means more accurate local approximation.
- Orthogonal projection: the best approximation of a function within a given space, measured in a chosen norm (H^1 measures function plus slope size; L^2 measures overall size).
- Quasi-interpolation: an approximation built directly from local values, cheaper to compute but not always the best fit.
- Globally vs. locally supported: a locally supported function is nonzero only near its source; a globally supported one is nonzero across the whole domain.
- Exponential decay: influence shrinks rapidly, like e to the power of minus distance. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates both the $H^1$ and $L^2$ orthogonal projections into Crouzeix--Raviart finite element spaces of odd degree $k \geq 3$. We prove that the degree of freedom induced quasi-interpolation operator into high-order Crouzeix--Raviart finite element spaces of odd degree $k \geq 3$ does not constitute the $H^1$ orthogonal projection as it is the case for the lowest order Crouzeix-Raviart finite element space. Furthermore, we show that the $H^1$ orthogonal projection is in general a globally supported Crouzeix--Raviart function. Additionally, we prove that the $L^2$ orthogonal projection of a locally supported source function decays exponentially away from the support of the source. This theoretical exponential decay result is supported with numerical experiments.

</details>

### [Dual-Wind Discontinuous Galerkin Method for an elliptic optimal control Problem with a convection-dominated state equation](https://arxiv.org/abs/2612.27543)
*Satyajith Bommana Boyana, Tom Lewis, Sijing Liu et al.* · `math.NA` · arXiv:2612.27543v1 · relevance 0.09

- **In one sentence**: A dual-wind discontinuous Galerkin discretization of the first-order optimality system for an elliptic optimal control problem with a convection-dominated convection-diffusion-reaction state equation, with well-posedness and quasi-optimal a priori energy-norm error estimates.
- **In plain words**: This paper studies how to find the best way to steer a physical process, such as spreading or transport of a substance, so that it matches a target while using a control input. The process is modeled by a partial differential equation where flow carries material along strongly, which is hard to simulate accurately. The authors build a numerical method that splits the problem into small pieces on a mesh, prove that the resulting computational system is solvable, and give mathematical guarantees on how accurate the answers are. Numerical tests are included to check the theory.
- **Why it matters**: Convection-dominated problems, where transport outweighs diffusion, are notoriously difficult for standard numerical methods, so reliable error bounds for optimal control of such equations are useful to engineers and scientists modeling flows and transport. The text does not indicate specific applications or how the method compares with existing approaches beyond the stated theory and experiments.
- **Background needed**: - Optimal control: choosing an input to a system so that its output is as close as possible to a goal, subject to the system's governing equations.
- Elliptic partial differential equation: a steady-state equation describing balance (e.g., diffusion) over a region, with no time variable.
- Convection-diffusion-reaction equation: a model in which material spreads (diffusion), is carried by a flow (convection), and may be created or destroyed (reaction).
- Convection-dominated regime: the case where carrying by flow dominates spreading, producing sharp layers that are hard to resolve numerically.
- Discontinuous Galerkin (DG) method: a numerical technique that splits the domain into elements and allows the solution to jump across element boundaries, with the jumps controlled by penalty terms.
- Upwind scheme: a way of discretizing transport that takes information from the direction the flow comes from, improving stability.
- A priori error estimate: a bound on the numerical error derived before computing, in terms of mesh size and solution smoothness. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a dual-wind discontinuous Galerkin (DWDG) method for an elliptic optimal control problem governed by a convection-diffusion-reaction state equation in the convection-dominated regime. We discretize the first-order optimality system based on the DG finite element differential calculus framework, with a dual-wind discretization of the diffusion operator and an upwind DG discretization of the convection term. We prove well-posedness of the discrete system and derive quasi-optimal a priori error estimates in an energy norm. Numerical experiments are provided to support the theoretical results.

</details>

## Logic and foundations

### [The large cardinal strength of co-well-poweredness in accessible categories](https://arxiv.org/abs/2612.29340)
*Gabriel Fernandes, Matheus Duzi* · `math.LO` · arXiv:2612.29340v1 · relevance 0.24

- **In one sentence**: The paper shows that every accessible category is co-well-powered exactly when there is a proper class of almost strongly compact cardinals, closing the converse direction left open by earlier work.
- **In plain words**: The paper studies a question about how structured mathematical objects can be sorted and compared, in a setting called accessible categories. It asks when a certain finiteness-type property always holds, and it links the answer to how large some infinite numbers (called cardinals) must be. The authors show the property holds for all such categories if and only if there are a proper class of these large cardinals, and they build a counterexample for the case where those cardinals are bounded.
- **Why it matters**: It pins down exactly how strong a set-theoretic assumption is needed for a basic categorical property, connecting category theory to the study of large cardinals. The text gives no wider applications, so its reach beyond this foundational question is unclear.
- **Background needed**: - Category: a collection of objects and structure-preserving maps between them.
- Accessible category: a category built up from "small" pieces in a controlled way, generalizing familiar settings such as models of algebraic theories.
- Co-well-powered: for each object, the epimorphisms (maps that are "surjective" in a categorical sense) leaving it form only a set, not a proper class.
- Cardinal: a measure of infinite size; large cardinals are infinite sizes whose existence cannot be proved in standard set theory (ZFC).
- Strongly compact and almost strongly compact cardinals: specific kinds of large cardinals with strong compactness properties.
- Proper class: a collection too large to be a set.
- Stationary partition: a combinatorial tool from set theory used in the construction. · level: research-level

<details><summary>Original abstract</summary>

We prove that every accessible category is co-well-powered if and only if there is a proper class of almost strongly compact cardinals. The implication from the large-cardinal hypothesis was established in earlier work. For the converse, when the almost strongly compact cardinals are bounded, we use stationary partitions to construct an accessible category with an initial object admitting epimorphisms to structures of arbitrarily large cardinality.

</details>

### [A proof of Miller's conjecture](https://arxiv.org/abs/2612.28259)
*Philipp Hieronymi, Erik Walsberg* · `math.LO` · arXiv:2612.28259v1 · relevance 0.09

- **In one sentence**: The paper proves Miller's conjecture: for expansions of the real field that do not define the integers, the open core satisfies the strong tameness property that every definable set is an open set plus a nowhere dense set, and as a consequence topological and Assouad dimensions agree on such sets.
- **In plain words**: The paper is about how "tame" geometric shapes can be when you extend the ordinary real numbers with extra built-in operations. It claims to prove a conjecture by Chris Miller saying that, under the condition that the extended structure cannot describe the integers, every shape it defines splits into an open part and a leftover part that is nowhere dense (thin enough to have no interior). The authors also say this yields a result answering a question by Hieronymi and Miller about two ways of measuring dimension.</plain>
<parameter name="why">It settles a named open conjecture in model theory, the study of which geometric structures are well behaved, and it resolves a question about dimension. The text does not say what wider applications it may have, so further impact is unclear from this abstract alone.</why>
<parameter name="background">- Expansion of the real field: the real numbers with extra functions or relations added, studied in model theory.
- o-minimality: a tameness condition saying definable subsets of the real line are finite unions of intervals and points; this paper concerns a generalization of it.
- Open core: the collection of sets definable in the structure that are open, a simpler "tame part" of the structure.
- Nowhere dense set: a set that is so thin it has no open region inside its closure.
- Defining Z: a structure that can describe the integers is wild enough to break tameness, which is why this condition matters.
- Topological and Assouad dimension: two different ways of assigning a dimension number to a set.
- Cell decomposition: cutting a set into simple pieces, here in an infinitary form.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We prove the Miller conjecture on first-order expansions of the real field. Let $\mathcal{R}$ be an expansion of the real field that does not define $\mathbb{Z}$ (equivalently: does not define every projective subset of every $\mathbb{R}^n$). We show that the open core of $\mathcal{R}$ satisfies the maximal generalization of o-minimality: every definable set is the union of an open set and a nowhere dense set. The proof goes through an infinitary cell decomposition for definable sets in the open core. It follows that topological and Assouad dimensions coincide on such sets, answering a question of Hieronymi and Miller.

</details>

## Mathematical physics

### [MQTools: A Python module for 3d $\mathcal{N}=4$ Superconformal Field Theories](https://arxiv.org/abs/2612.27352)
*Alessandro Mininno* · `hep-th` · arXiv:2612.27352v1 · relevance 0.19

- **In one sentence**: MQTools is an open-source Python package that defines 3d N=4 quiver gauge theories (framed or unframed, with classical or exceptional gauge groups), classifies them, computes their Higgs and Coulomb branch Hilbert series, and identifies flavor symmetries via Lie algebra and character-decomposition routines.
- **In plain words**: This paper presents a software tool for physicists who study a particular family of three-dimensional quantum field theories built from "quivers," which are diagrams of interacting gauge groups. The tool lets a user build these theories, sort them into classes, and compute counting functions (Hilbert series) that summarize the geometry of their Higgs and Coulomb branches. It also includes Lie group tools for finding the symmetries of a theory.
- **Why it matters**: The text describes a software package rather than a new result, so its value lies in making these calculations repeatable and accessible to researchers. The connection is to the study of supersymmetric field theories and their moduli spaces; the text does not say more about specific applications.
- **Background needed**: - Three-dimensional N=4 supersymmetric gauge theory: a physics theory with extra symmetry linking particles of different spin, living in three space-time dimensions.
- Quiver gauge theory: a theory described by a diagram (nodes are gauge groups, arrows are matter fields).
- Gauge group: the symmetry group whose transformations must be respected by the theory.
- Higgs and Coulomb branches: two geometric spaces of vacuum states of the theory, which the paper's counting functions describe.
- Hilbert series: a generating function that counts invariant functions on such a space, graded by degree.
- Flavor symmetry: symmetries acting on matter fields that are not gauged.
- Lie algebra and character decomposition: standard tools from representation theory for classifying symmetries. · level: research-level

<details><summary>Original abstract</summary>

MQTools is a Python package for the study of three-dimensional $\mathcal{N}=4$ quiver gauge theories. It contains tools to define framed and unframed quivers admitting classical and exceptional gauge groups. In the current version of MQTools, the user is able to define quivers, classify them, and compute their Higgs and Coulomb branch Hilbert series. Moreover, it includes a self-contained module for Lie algebras and compact Lie groups that, together with character-decomposition routines, makes it possible to identify the flavor symmetries of a gauge theory. Further functions are described in the main text, as well as in the online documentation at https://www.amininno.com/mqtools/. The package is open-source and in continuous development, available on GitHub at https://github.com/alexmininno/mqtools.

</details>

### [Quantum Deformation of Feynman Integrals: The One-Dimensional Case](https://arxiv.org/abs/2612.27347)
*Gwena\"el Ferrando, Florian Loebbert, Yubing Wang* · `hep-th` · arXiv:2612.27347v1 · relevance 0.10

- **In one sentence**: The paper defines quantum (q-)deformed Feynman integrals in one dimension by deforming their Yangian-type symmetries, bootstrapping one-, two- and three-loop examples, and deriving a quantum version of the star-triangle relation.
- **In plain words**: Feynman integrals are standard formulas that physicists use to calculate particle interactions, drawn as networks of points and lines. This paper proposes a "quantum deformed" version of these formulas, borrowing a idea from the study of integrable spin chains, where a symmetry is stretched by a parameter q. The authors work in a one-dimensional setting and show how such deformed versions of several small examples can be built from their symmetries.
- **Why it matters**: The work offers a way to extend known symmetry-based methods for Feynman integrals to a deformed setting, which may matter for the study of Calabi-Yau periods and fishnet graphs. The text does not establish how far the approach extends beyond the one-dimensional examples, so its broader significance is uncertain.
- **Background needed**: - Feynman integrals: mathematical expressions that compute quantum-field-theory quantities, represented by graphs of vertices and edges.
- Loop order: how many closed loops a graph contains; one-, two- and three-loop means increasingly complex cases.
- Yangian symmetry: a hidden, nonlocal symmetry of certain integrals and of integrable spin chains (chains of interacting quantum spins).
- q-deformation: a one-parameter generalisation of a symmetry, as in the XXZ spin chain, that changes its algebraic structure.
- Star-triangle relation: an identity relating a star-shaped integral to a triangle-shaped one.
- Calabi-Yau periods: certain special integrals from algebraic geometry, appearing here via elliptic and K3 ladder integrals.
- Fishnet graphs: regular lattice-like Feynman graphs studied in conformal field theory. · level: research-level

<details><summary>Original abstract</summary>

Starting from the observation that ordinary Feynman integrals can be defined via their Yangian-type symmetries, we introduce a notion of quantum deformed Feynman integrals. In the language of integrable systems, this represents the Feynman-graph analogue of generalising the Yangian-symmetric XXX Heisenberg spin chain to its XXZ counterpart with quantum affine symmetry. In order to define q-deformed Feynman integration, we focus on the setup of Feynman integrals in one dimension. Examples at one-, two- and three-loop order are bootstrapped using their quantum deformed symmetries. We distinguish conformal and non-conformal integrals and derive a new quantum variant of the star-triangle relation. As geometric examples, we obtain quantum deformations of a dilogarithmic integral as well as the elliptic box and the K3 two-loop ladder integrals, which represent the first in a sequence of fishnet graphs evaluating to q-deformed Calabi-Yau periods. We emphasise that the resulting quantum deformation of Feynman integrals applies to generic position space graphs. Since the employed nonlocal symmetries are present for classical Feynman integrals in any spacetime dimension, this provides a natural starting point for extensions to higher dimensions.

</details>

## Optimization and control

### [Convergence rates for path-dependent mean field control: from discrete to continuous time](https://arxiv.org/abs/2612.27279)
*Mathieu Lauri\`ere, Mehdi Talbi* · `math.OC` · arXiv:2612.27279v1 · relevance 0.21

- **In one sentence**: The paper proves explicit convergence rates for finite-particle approximations of path-dependent mean field control problems, in discrete time on unbounded state spaces with common noise, and transfers the estimates to continuous-time McKean–Vlasov control with a logarithmic rate.
- **In plain words**: The paper studies how well a control problem involving a very large number of interacting agents can be approximated by one with a finite number of agents. Each agent's state is driven by randomness, and the agents' decisions depend on the whole population's behaviour and on the history of the process. The authors derive explicit error bounds for this finite-population approximation and show that the exponent in the bound depends on the number of time steps in a sharp way, using a constructed example.
- **Why it matters**: Finite-population approximations are the standard way to make mean field models computable, so quantitative error bounds tell practitioners how many agents are needed for a given accuracy. The text does not indicate specific applications beyond the stated numerical experiments on path dimension and common noise.
- **Background needed**: - Mean field control: optimal control of a system with a very large number of similar, interacting agents, studied through a limiting "average" description.
- Finite-population (N-particle) approximation: replacing the limit with N interacting agents and measuring the error as N grows.
- Value function: the best achievable expected payoff from a given state, here for both the N-agent and mean field problems.
- Common noise: randomness shared by all agents at once, as opposed to independent noise for each agent.
- Path dependence: decisions or payoffs depend on the entire history of the process, not only its current state.
- McKean–Vlasov dynamics: stochastic differential equations whose coefficients depend on the law of the process itself.
- Time discretisation: approximating a continuous-time problem by one on a grid of time steps, and the error this introduces.
- Logarithmic rate: an error that shrinks very slowly, proportional to the logarithm of a size parameter, rather than as a power. · level: research-level

<details><summary>Original abstract</summary>

We establish quantitative convergence rates for finite-population approximations of mean field control problems. We first consider finite-horizon discrete-time problems on an unbounded state space, allowing for common noise and interactions through the joint empirical distribution of states and controls. Under Lipschitz regularity of the mean field value functions and uniform second-moment estimates, we derive explicit error bounds for the $N$-particle value functions. We also construct a path-dependent example with an explicit optimal feedback, showing that the dependence of the convergence exponent on the number of time steps is sharp. Finally, combining these estimates with a uniform time-discretisation argument, we establish a logarithmic convergence rate for continuous-time path-dependent McKean--Vlasov control problems with uncontrolled and possibly degenerate diffusion. Numerical experiments illustrate the dependence of the discrete-time rate on path dimension and the effect of common noise in a controlled Markovian model.

</details>

### [Optimal Transport, Signaling Structure and Global Bounds for Witsenhausen's Counterexample](https://arxiv.org/abs/2612.29310)
*Thanin Quartz, Ivan O. Shevchenko, Hans De Sterck et al.* · `math.OC` · arXiv:2612.29310v1 · relevance 0.15

- **In one sentence**: The paper develops a variational framework based on Gaussian-mixture calculus and optimal transport to derive global lower bounds on the cost of Witsenhausen's counterexample, and applies it at the original parameters k=1/5 and sigma=5.
- **In plain words**: Witsenhausen's counterexample is a classic problem in which one decision-maker tries to move a hidden quantity cheaply, while a second decision-maker must guess its value from a noisy signal about that move. The paper studies how the best achievable cost of this setup can be bounded from below, by tracking how small changes to the sender's strategy affect the receiver's best guess. The authors report a global lower bound of 0.1669091 and say that an explicit policy comes within 0.01% of that minimum.
- **Why it matters**: Witsenhausen's counterexample is a well-known case where a simple-looking control problem has a nonlinear optimal strategy and resisted decades of analysis, so tight bounds for it are of interest to control theorists. The text does not say how the technique would extend to other problems, so broader impact is uncertain.
- **Background needed**: - Witsenhausen's counterexample: a two-controller problem where a sender changes a state and a receiver estimates it from noisy observations; the classic example where nonlinear strategies beat simple linear ones.
- Optimal transport: the study of the cheapest way to reshape one probability distribution into another, here used to find the minimum control cost for a given distribution of the state.
- Gaussian mixture: a weighted blend of bell-shaped (normal) distributions; used here as the tool for computing how the state's distribution changes.
- Variational analysis: bounding a quantity by checking how it changes under small perturbations of the strategy.
- Lower bound: a guaranteed minimum value that no strategy can beat; the paper's bounds say the true optimal cost cannot be lower than a given number.
- Thresholds and jumps: the optimal sender's action switches abruptly at certain observation levels; the paper analyzes these jumps. · level: research-level

<details><summary>Original abstract</summary>

In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because even a small change can alter the receiver's best estimate at every observation. To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures. At its core is a bilinear form that quantifies how perturbations in different parts of the sender's policy interact when the receiver refits its estimator. Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps. From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds. At Witsenhausen's original parameters $k=1/5$ and $\sigma=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin. Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.

</details>

## Statistics theory

### [Halfspace Depth on Metric Spaces: Axioms and Geometry](https://arxiv.org/abs/2612.28949)
*Ga\"etan Louvet, Davy Paindaveine* · `math.ST` · arXiv:2612.28949v1 · relevance 0.08

- **In one sentence**: The paper generalizes classical halfspace (Tukey) depth axioms to data in arbitrary metric spaces, introduces an "anchored" variant fixing one defining site at the evaluation point, and proves maximality, characterization, and finite-sample error results for it.
- **In plain words**: The paper asks how to measure how "central" a data point is when data live on curved or non-linear spaces, such as shapes, directions, or the surface of a sphere, where the usual averaging tools do not apply. It shows that a standard metric version of this measure can give a midpoint between two very close observations zero centrality, which motivates a modified version that anchors one reference point at the point being evaluated. The authors then prove theoretical properties of this anchored version and illustrate it with examples on a flat torus and crystal orientation data.
- **Why it matters**: Centrality and robust summaries for non-Euclidean data matter in fields such as directional statistics, shape analysis, and materials science, and the paper gives explicit tests and theorems rather than only heuristics. The text alone does not show how widely the anchored version will be adopted or how it performs beyond the examples described.
- **Background needed**: - Statistical depth: a score for how central a point is within a distribution; the classical halfspace (Tukey) depth counts the share of data on one side of a hyperplane through the point.
- Metric space: a set with a distance function, with no need for addition or straight lines.
- Geodesic and Riemannian manifold: curved spaces where shortest paths (geodesics) generalize straight lines; spheres and hyperbolic spaces are examples.
- Breakpoint: the fraction of corrupted data a summary can tolerate before it breaks down.
- Conformal prediction: a method for producing prediction sets with guaranteed coverage, which uses a score function such as depth.
- Flat torus: a donut-like surface with no curvature, used here as a periodic domain. · level: research-level

<details><summary>Original abstract</summary>

We formulate construction-independent analogues of the classical depth axioms for data in general metric spaces, relying on notions of angular symmetry and Pareto betweenness that require neither a linear nor a geodesic structure. We show that free-site metric halfspace depth may assign zero depth to the unique midpoint of two arbitrarily close, equally weighted observations. This motivates the study of anchored halfspace depth, in which one of the two sites defining a metric halfspace is fixed at the point whose depth is evaluated. We establish maximality at angular centers on uniquely geodesic Polish spaces and on complete connected Riemannian manifolds without boundary; on the latter, anchored depth at an angular center equals $1/2$ whenever the distribution has no atom at that center. Among such Riemannian manifolds, agreement of anchored and free-site depths for all equally weighted two-point distributions characterizes, up to rescaling, Euclidean spaces, round spheres, and real hyperbolic spaces; on these spaces, agreement holds for every probability distribution. A localization principle yields monotonicity and exact computational reductions in more general geometries. We establish bounds of order $n^{-1/2}$ for the expected uniform error of sample anchored depth, uniformly over distributions on several object spaces, and derive a sharp lower bound for an addition breakdown point that remains meaningful on bounded spaces. Applications to conformal prediction for sleep profiles on the flat torus and to robust assessment of measurement variability in crystal orientation data illustrate the statistical relevance of anchoring.

</details>

### [Recovery of iterated antiderivatives from noisy Chebyshev coefficients and boundary moments](https://arxiv.org/abs/2612.28326)
*Y. A. Volynets* · `math.ST` · arXiv:2612.28326v1 · relevance 0.08

- **In one sentence**: The paper gives minimax (worst-case optimal) error bounds and a near-optimal linear recovery method for an iterated antiderivative, reconstructed from noisy Chebyshev coefficients plus noisy boundary moments, with exact and noisy measurement counts analysed.
- **In plain words**: The paper asks how accurately one can rebuild a function that has been integrated several times, when the only information available is a set of noisy numerical summaries of the original integrand and some noisy readings taken at the endpoint. The authors compute the best possible worst-case accuracy using linear programs, give a simple linear method that reaches that best rate, and count how many extra endpoint measurements are needed. A cantilever beam example is used to show what this means for measuring tip deflection, rotation, bending moment and shear force.
- **Why it matters**: The results are a precise statement about when extra endpoint measurements help and when they do not, which may matter for numerical methods and for engineering estimation from sensor data. The text does not indicate wider applications beyond these settings, so further impact is uncertain.
- **Background needed**: - Antiderivative: the function whose derivative is a given function; repeated integration gives an "iterated" antiderivative.
- Chebyshev coefficients: numbers that describe a function as a weighted sum of standard polynomials, used for approximating functions.
- Uniform norm: the largest absolute error over the whole interval, a worst-case measure of accuracy.
- Minimax error: the smallest worst-case error any method can guarantee, over all functions in a class.
- Boundary moments: weighted averages of the function or its integrals taken at an endpoint.
- Linear programming: a standard optimisation technique used here to compute the error bounds.
- Cantilever beam: a beam fixed at one end; tip deflection, rotation, bending moment and shear force are its physical quantities. · level: research-level

<details><summary>Original abstract</summary>

We study the minimax recovery of an iterated antiderivative in the uniform norm from noisy observations of the first several Chebyshev coefficients of the integrand. We assume that the coefficient errors are bounded in the Euclidean norm. Repeated integration from a fixed endpoint produces a polynomial term whose coefficients depend on boundary moments. For three or more integrations, uncertainty in a few of these moments limits the accuracy attainable from the coefficients alone. We allow additional measurements of linear combinations of the moments, each with its own error tolerance. For each fixed order of integration and sufficiently many coefficients, we derive two-sided bounds on the minimax error using linear programs and construct a linear recovery method that attains the optimal order. For exact data, we determine the minimum number of additional measurements needed to attain the error rate of the remainder and the optimal rate for each smaller number of measurements. This minimum is the largest integer strictly less than half the order of integration. The lower bounds hold even for adaptively chosen continuous linear functionals. For four integrations, replacing the last exact Chebyshev coefficient by the first boundary moment reduces the minimax error by a factor proportional to the square of the total number of measurements. We extend the bounds to measurements at both endpoints. For a cantilever beam with exact coefficient data, a single exact measurement of tip deflection, tip rotation or bending moment at the root improves the recovery rate. An exact measurement of shear force at the root leaves the rate unchanged.

</details>

## Statistical methods and applications

### [Variational approximations for the normalised power prior](https://arxiv.org/abs/2612.27417)
*Yure Oliveira, Ezequiel Braga, Xinxin Chen et al.* · `stat.ME` · arXiv:2612.27417v1 · relevance 0.11

- **In one sentence**: The paper proves asymptotic results (including a Bernstein–von Mises theorem) for the normalised power prior and introduces variational approximations to its intractable normalising constant, with concentration guarantees when historical and current data agree.
- **In plain words**: Researchers often want to reuse results from earlier studies when analysing a new trial, and a popular way to do this is the "normalised power prior," which down-weights old data using a discount setting between zero and one. Computing this prior requires a hard-to-calculate normalising constant, which makes it slow or impractical for large models and datasets. The authors prove theoretical large-sample results for this prior and propose a faster approximation method, then test it on an HIV treatment logistic regression and on melanoma survival analysis.
- **Why it matters**: The method addresses a practical bottleneck in using historical data in clinical trials, so it may matter to trial design and Bayesian analysis. The text reports empirical tests in two real-world settings, but it does not show how broadly the approach performs beyond these examples.
- **Background needed**: - Bayesian prior: a probability distribution expressing beliefs before seeing the current data.
- Historical data borrowing: using results from previous studies to inform a new analysis.
- Power prior: a prior built by raising the old-data likelihood to a power (the discounting factor) between 0 and 1, so older data counts for less.
- Normalising constant: the value needed to make a distribution sum or integrate to one; hard to compute here, creating "double intractability."
- Variational approximation: replacing an exact, hard-to-compute distribution with a simpler one that is fitted by optimisation.
- Bernstein–von Mises theorem: a result saying that, with lots of data, Bayesian posteriors behave roughly like normal distributions centred on the true value.
- Concentration guarantee: a mathematical bound showing the approximation gets close to the truth as data grows.
- Gibbs posterior: a general class of posterior distributions built from a loss or likelihood raised to a power. · level: research-level

<details><summary>Original abstract</summary>

Borrowing information from previous studies in a principled manner is a fundamental problem in the Bayesian analysis of randomised clinical trials (RCTs) and statistical analyses more broadly. The normalised power prior (NPP) has emerged as an important method for eliciting informative prior distributions by raising the likelihood of the historical data to a discounting factor between zero and one -- it is thus a variation of the larger class of Gibbs posteriors, here employed as a prior. Despite its popularity, adoption of the NPP is hampered by double intractability induced by the need to compute the prior normalisation constant. Moreover, current approximate methods do not scale well with model dimension or data size because they depend on approximating high-dimensional integrals with respect to the power prior for many values of the discounting factor. In this paper we first establish a number of important asymptotic results about the power prior (PP) and its normalised version, including a Bernstein--von Mises theorem. This then motivates the development of variational approximations, for which we give concentration guarantees when the historical and current data are compatible. We finish by providing empirical evidence that the variational normalised power prior (VNPP) works well in real-world settings including model selection in logistic regression to evaluate HIV treatment protocols and survival analysis in melanoma trials.

</details>

### [Shifted block bootstrap for Granger causality testing](https://arxiv.org/abs/2612.29000)
*Jules C. Street, Adam M. Sykulski* · `stat.ME` · arXiv:2612.29000v1 · relevance 0.10

- **In one sentence**: A moving-block bootstrap test for Granger non-causality in bivariate stationary time series, which shifts the putative effect variable in time to break causal links while keeping short-range dependence within blocks, with claimed consistency under mixing assumptions and asymptotic size control for Gaussian VAR processes.
- **In plain words**: This paper asks whether one time series helps predict another, a question called Granger causality. The authors propose a resampling test: they shift one series in time in blocks so that any predictive link is broken while the short-term patterns within each block are kept. Per the abstract, the test is designed to hold up when data have heavy tails or changing variability, where many standard tests struggle.
- **Why it matters**: Many fields, such as economics, neuroscience and climate science, use Granger causality to infer which signals drive others, so tests that remain reliable under messy real-world data are useful. The abstract reports theoretical guarantees and experiments on synthetic and real data, but the text provided gives no detail on how the test compares with existing methods in practice.
- **Background needed**: - Granger causality: X "Granger-causes" Y if past values of X improve forecasts of Y beyond Y's own past. It is a statistical predictive notion, not proof of mechanism.
- Hypothesis test: a procedure that checks whether data are consistent with a "null" claim (here, no Granger causality).
- Bootstrap: a resampling method that builds the null distribution by reshuffling or reusing parts of the observed data.
- Block bootstrap: resamples contiguous chunks of data so that time dependence inside each chunk is preserved.
- Stationary time series: data whose statistical properties do not drift over time.
- Heavy tails and heteroscedasticity: extreme values occur more often than in a bell curve, and variability changes over time.
- Consistency and asymptotic size: the test eventually detects real causation, and its false-alarm rate approaches the chosen level as data grow.
- VAR (vector autoregression): a model where each variable is predicted linearly from past values of all variables. · level: research-level

<details><summary>Original abstract</summary>

Existing tests for Granger causality are often sensitive to heavy tails and heteroscedasticity, or are reliant on a correctly specified parametric null model for non-causality, motivating the use of bootstrap and resampling methods. We introduce a novel moving block bootstrap test for Granger causality in bivariate stationary time series, where a temporal shift is applied to the hypothesized effect variable to break any Granger causal links, while leaving within-block dependencies intact to enforce a null of Granger non-causality. We prove the test is consistent under mild mixing assumptions, and asymptotically correctly sized for Gaussian vector autoregressive processes. Empirical studies demonstrate robustness on a range of synthetic and real-world data.

</details>

## AI industry news

### [Thinking Machines launches its real-time AI model in limited preview](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)
*Connie Loizos* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.14

- **In one sentence**: Thinking Machines, the AI lab led by Mira Murati, has launched a real-time AI model in limited preview, per a short industry news piece.
- **In plain words**: An AI company called Thinking Machines, run by former OpenAI executive Mira Murati, has released its promised real-time AI model to a small group of users in a limited preview. The article calls it a modest but real success after a difficult year for the company. The text is very brief and gives no details about how the model works or how well it performs.
- **Why it matters**: It is a product milestone for a closely watched AI startup, so it may matter to people tracking the company's progress. The article does not say what "real-time" means here or how the model compares with others, so its wider significance is unclear.
- **Background needed**: - Thinking Machines is an AI company founded by Mira Murati, who previously led product work at OpenAI.
- "Real-time" AI usually means the model responds with little delay, such as in live conversation or voice, but the article does not confirm this.
- A "limited preview" means access is restricted to a small set of testers, not the general public.
- The article is a short news brief with no technical specifics; for full context, the original source or company announcement would be needed. · level: introductory

<details><summary>Original abstract</summary>

After a bumpy year, Murati's Thinking Machines delivered a small but real win — the real-time AI model it said was coming.

</details>

### [Anthropic wants to pace AI development. Wall Street is betting on acceleration.](https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: A news piece contrasting financial analysts' projections of very large revenues for Anthropic with calls from the company, safety researchers, and lawmakers to slow the pace of developing more capable AI models.
- **In plain words**: This short article is about a tension in the AI industry. Investors on Wall Street expect Anthropic, an AI company, to earn trillion-dollar revenues, while safety researchers, lawmakers, and the company itself push for limits on how fast powerful AI models are built. The text is a brief summary of this split and does not give detailed figures or specific proposals.
- **Why it matters**: It highlights a possible conflict between commercial growth expectations and efforts to regulate or slow frontier AI development. The text is too brief to show how far these pressures will go or what policies might result.
- **Background needed**: - Anthropic is an AI company that develops large language models (AI systems that generate and understand text).
- "Pace of development" refers to how quickly companies build and release more capable AI models.
- Safety researchers study how to keep AI systems from causing harm.
- Lawmakers may propose rules or restrictions on AI development.
- Revenue projections are estimates by financial analysts, not confirmed results.
- The article is a short news piece; the provided text is only one introductory paragraph, so specifics are missing. · level: introductory

<details><summary>Original abstract</summary>

Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers push for restrictions on the pace of development of increasingly powerful AI models.

</details>

### [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)
** · `openai.com` · OpenAI News · relevance 0.11

- **In one sentence**: A short OpenAI news item describing a measurement of how much human oversight is present when Codex, an AI coding agent, designs research experiments, by tracking its design decisions and how often researchers can spot them.
- **In plain words**: The article is about keeping people meaningfully involved when an AI agent does research work on its own. OpenAI says it measured this for Codex, its coding-focused AI, as the tool designed experiments. The text reports that the study tracked the choices Codex made and how often the human researchers could notice those choices. The provided text is only a one-line summary, so it does not give the actual results.
- **Why it matters**: As AI systems take on more of the research process, it matters whether people can still see and steer the choices those systems make. The text does not say what the findings were, so its significance cannot be judged from it alone.
- **Background needed**: - Codex: an AI agent from OpenAI that writes and runs code, here used to help design experiments.
- Agent: an AI system that carries out multi-step tasks with some independence.
- Human oversight: people checking, reviewing, or steering what the AI does.
- Experiment design: deciding how a test is set up, such as what to vary and what to measure.
- The text is a brief summary only; the full report would be needed for methods and results. · level: intermediate

<details><summary>Original abstract</summary>

OpenAI measures human oversight in AI research, tracking the decisions Codex makes when designing experiments and how often researchers can identify them.

</details>

### [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027)
** · `openai.com` · OpenAI News · relevance 0.09

- **In one sentence**: A short industry piece claiming enterprise AI use more than doubled in 2026, with AI agents spreading across sectors and a look at how "frontier" firms use AI and how to prepare for "agentic" enterprises in 2027.
- **In plain words**: This article is about how businesses are adopting artificial intelligence. It says company use of AI more than doubled during 2026 and that AI "agents," programs that can carry out multi-step tasks on their own, are spreading across many industries. It also promises to describe what the most advanced companies do differently and how others might get ready for 2027.
- **Why it matters**: The text is a brief teaser with no supporting data, methods, or named sources, so its claims about growth and the widening gap between companies cannot be checked from it. It may be useful as a signal of how the industry is framing AI adoption, but it should be read as an industry perspective rather than established fact.
- **Background needed**: - "Enterprise AI" means AI used by businesses and organizations, not individuals.
- "AI agents" are software systems that can plan and take actions toward a goal, such as filling in forms or running a sequence of tasks, instead of only answering one prompt at a time.
- "Frontier firms" is an industry term for companies seen as leaders in adopting new technology.
- "Agentic enterprise" refers to a company that runs much of its work through AI agents.
- The article gives no figures, sources, or definitions for its claims, so only the headline assertions are known. · level: introductory

<details><summary>Original abstract</summary>

Enterprise AI use more than doubled in 2026, and agents spread across industries. See how frontier firms work with AI and how to prepare for agentic enterprises in 2027.

</details>

### [Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters," which suggests a look at how the language specified in the prompt affects Arabic speech recognition with this NVIDIA model, but the article body is unavailable, so its findings cannot be confirmed.
- **In plain words**: This item is about turning spoken Arabic into written text using an NVIDIA speech model called Nemotron 3.5 Transcribe. The title suggests the article looks at whether the language setting given to the model, which the model reads as an instruction, changes how well it transcribes. The text itself is missing, so I can't say what was tested or found.
- **Why it matters**: Speech-to-text accuracy for Arabic, which has many spoken dialects and a different script, is a practical concern for captioning, search and customer tools. The title hints at a specific tuning choice, but without the article body I can't judge how much it matters or how strong the evidence is.
- **Background needed**: - ASR (automatic speech recognition): software that converts recorded speech into text.
- Prompt: the text instruction or setting given to a model before it runs; here it likely includes the target language.
- Arabic varieties: Modern Standard Arabic is used in formal writing, while spoken dialects differ widely by region, which makes recognition harder.
- NVIDIA Nemotron: a family of AI models from NVIDIA; "3.5 Transcribe" appears to be a speech-to-text variant, but its details are not given in the source.
- Word error rate: the usual measure of transcription accuracy, lower is better. · level: intermediate

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation](https://arxiv.org/abs/2612.28156)
*Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo et al.* · `cs.CL` · arXiv:2612.28156v1 · relevance 0.30

- **In one sentence**: IMPACT is an importance-aware objective for knowledge distillation between language models that use different tokenizers, combining a learned vocabulary projection, Block Influence-based layer reweighting, and boundary-interpolated prefix increment alignment.
- **In plain words**: The paper addresses how to train a smaller language model to imitate a larger one when the two split text into pieces in different ways. The authors propose a method that maps the larger model's internal representations into the smaller model's space, gives more weight to the layers that matter most, and matches each small-model token to the larger model's change over the same stretch of raw text. The text reports that this yields consistent improvements on instruction-following benchmarks across datasets and teacher-student pairs.
- **Why it matters**: Compressing large models into cheaper ones is a practical goal, and many real teacher-student pairs use different tokenizers, so handling that case is useful. The work extends existing cross-tokenizer methods by focusing on intermediate layers, which the authors say prior methods overlooked; the broader significance beyond the reported benchmarks is not established by the summary.
- **Background needed**: - Knowledge distillation: training a small "student" model to copy a large "teacher" model's outputs or internal states.
- Tokenizer: the rule that splits text into units (tokens); different models split the same sentence differently.
- Intermediate layers: the hidden stages inside a neural network whose representations can be compared between models.
- Vocabulary projection: a learned mapping that converts one model's internal vectors into another model's vocabulary space.
- Block Influence: a score for how much a layer changes its input, used here to judge which teacher layers are informative.
- Instruction-following benchmarks: tests of how well a model follows user instructions in natural language. · level: research-level
- Matched keywords: tokenizer, distillation, architecture

<details><summary>Original abstract</summary>

Knowledge distillation is an effective approach for compressing large language models, but most existing methods assume that teacher and student share the same tokenizer. When tokenizers differ, the same text is segmented differently, making token-level transfer unstable; differences in model depth further complicate intermediate-layer supervision. Existing cross-tokenizer distillation methods have made important progress by aligning output distributions or token sequences, but they still overlook how intermediate representations should be transferred across models. In this work, we propose IMPACT, an importance-aware objective for cross-tokenizer distillation. IMPACT first learns a vocabulary projection, initialized from overlapping vocabulary items, to map teacher representations into the student space. It then identifies informative teacher layers using Block Influence and reweights their supervision accordingly. Finally, it aligns each student token with the teacher's contextual update over the same raw-text interval through boundary-interpolated prefix increment alignment. The resulting objective is architecture-agnostic and can be integrated with existing cross-tokenizer distillation methods. Extensive experiments on instruction-following benchmarks show that IMPACT yields consistent improvements across datasets, teacher-student pairs, enabling more effective distillation for diverse LLM families.

</details>

### [Phase-MoE: A Co-Design to Bound the Expert Explosion in Block Diffusion Language Models](https://arxiv.org/abs/2612.27657)
*Van-Hoan Trinh, Vincent Pauline, Stefan Bauer* · `cs.LG` · arXiv:2612.27657v1 · relevance 0.29

- **In one sentence**: Phase-MoE co-designs expert routing during training and request scheduling at inference, using each block's denoising phase (its count of masked tokens), to limit how many mixture-of-experts weights a block-diffusion language model must load.
- **In plain words**: Some AI language models write text in chunks, filling in each chunk in parallel, and they use a "mixture of experts" design where only a few specialist sub-networks run per token. When many tokens and requests are processed together, nearly all the specialist weights end up being loaded from slow memory, which slows decoding. This paper restricts which experts can be used depending on how far along a chunk is in its filling-in process, and groups requests at similar stages so they can share the same loaded weights.
- **Why it matters**: Memory transfer is a common bottleneck when serving large models, so reducing expert loads while keeping output quality could matter for cheaper inference. The reported gains (for example 7.3% end-to-end throughput, 31.8% lower MoE kernel latency for the recommended setting) come from the authors' own setup, and the text does not show how they generalize to other hardware or workloads.
- **Background needed**: - Block diffusion language model: generates text in blocks of tokens, filling in masked (hidden) tokens in parallel within each block.
- Mixture of experts (MoE): a model with many specialist sub-networks, where a router picks only a few per token.
- Expert explosion: across a block of tokens, the picked experts together cover most of the pool.
- HBM vs. on-chip SRAM: large slow memory versus small fast memory; loading weights between them can dominate decoding time.
- Continuous batching: serving many requests at once, adding new ones as others finish.
- Denoising phase: how many tokens in a block are still masked, used here as a scheduling signal.
- Top-128 / Top-96: the size of the allowed expert pool in the paper's configurations. · level: research-level
- Matched keywords: attention, mixture of experts

<details><summary>Original abstract</summary>

Block diffusion language models (BDLMs) generate blocks autoregressively and use bidirectional attention to denoise the tokens within each block in parallel. A standard way to increase model capacity is to use a mixture of experts (MoE). During block decoding, the router selects experts separately for each token. Although each token uses only a few experts, the tokens in a block can collectively activate most of the expert pool. This phenomenon is known as Expert Explosion. Loading the weights of these experts from high-bandwidth memory (HBM) into on-chip SRAM can make decoding memory-bound. Under continuous batching, requests also differ in content and denoising phase, which further limits the reuse of expert weights across requests. We show that, even when each request uses few experts, requests decoded together can activate nearly all the routed experts in a layer. In this work, we coordinate expert routing and request scheduling using a block's denoising phase, defined by its number of masked tokens. During training, Phase-Constrained MoE restricts the experts available to the router by denoising phase, while keeping routing unrestricted during compute-bound prefill. At inference, the Phase Scheduler groups requests at nearby denoising phases, allowing tokens from different requests to reuse the same expert weights. Under continuous batching, our recommended Phase-MoE (Top-128) preserves generative quality while reducing distinct expert activations by 44.9%, cutting MoE kernel latency by 31.8%, and increasing end-to-end throughput by 7.3% over unconstrained FCFS serving (12.8% over matched-checkpoint FCFS); tightening the pool to Top-96 extends these gains to 56.2%, 38.5%, and 8.3% (13.3% over matched FCFS), respectively.

</details>

## Machine learning theory

### [Accelerated-JKO: Discretizing Wasserstein Accelerated-Information Gradient Flow](https://arxiv.org/abs/2612.27910)
*Sujong Lee, Atsushi Nitanda* · `cs.LG` · arXiv:2612.27910v1 · relevance 0.23

- **In one sentence**: The paper proposes Accelerated JKO (A-JKO), a momentum-augmented variant of the JKO proximal scheme that discretizes Wasserstein Accelerated-Information Gradient Flow, proves its convergence as the step size vanishes, and builds a flow-based neural sampler on it.
- **In plain words**: The paper studies how to make a computer method for reshaping a probability distribution step by step converge faster, by adding a momentum term similar to the one used to speed up rolling balls down hills. The authors design a discrete step-by-step version of this accelerated process in which each step is still a well-defined optimization problem. They use it to train a neural sampler that moves samples from a simple starting distribution toward a target distribution.
- **Why it matters**: Sampling from complicated distributions and training generative models both depend on how fast these optimization schemes converge, so a faster and still well-posed discretization could matter there. The text reports that A-JKO beats its non-accelerated JKO-based counterparts and is competitive with recent neural samplers on generative modeling and on synthetic benchmarks (DW-4, LJ-13, LJ-55), but it does not say how large the gains are or how broadly they hold.
- **Background needed**: - Probability distributions can be viewed as points in a space with a geometry (the Wasserstein distance measures how far apart two distributions are).
- A gradient flow is a continuous-time process that steadily lowers an energy function, here over distributions.
- The JKO scheme is a practical way to discretize such a flow: each step solves a small optimization problem that balances lowering the energy with staying close to the previous distribution.
- Momentum (as in accelerated gradient methods) adds a velocity-like memory term to speed convergence; the Accelerated Information Gradient Flow applies this idea to distributions.
- A neural sampler is a neural network trained to generate samples from a target distribution, here by learning a velocity field that transports a prior to the target.
- Benchmarks like DW-4 and LJ-13/LJ-55 are standard test energy landscapes (double-well and Lennard-Jones particle systems) for comparing samplers. · level: research-level
- Matched keywords: convergence rate

<details><summary>Original abstract</summary>

Wasserstein gradient flows (WGF), discretized by the Jordan-Kinderlehrer-Otto (JKO) scheme, are widely used in optimization, sampling, and generative modeling. For geodesically strongly convex energies, WGF admit an exponential convergence rate $O(e^{-\beta t})$ for $\beta$-convex energy function. Accelerated Information Gradient Flow (AIGF) augments the density with a momentum for improved convergence rate, but existing realizations integrate the accelerated particle ODE explicitly which does not fully leverage the well-posed benefit of the JKO proximal step. We introduce Accelerated JKO (A-JKO), momentum-augmented JKO scheme that discretize the AIGF momentum dynamics while keeping each step a well-posed variational problem, and prove its convergence to the Wasserstein AIGF as step size vanishes. Building on this scheme, we construct a neural sampler that transports a prior to the target through a flow-based velocity field, trained with an off-policy matching loss. On generative modeling task and synthetic sampling benchmarks (DW-4, LJ-13, LJ-55), A-JKO outperforms its JKO-based counterparts and is competitive with recent neural samplers.

</details>

### [Channel-State-Aware Decoder Routing Using Conformal Prediction](https://arxiv.org/abs/2612.27253)
*Omer Levi, Alon Amar, Nir Weinberger* · `eess.SP` · arXiv:2612.27253v1 · relevance 0.22

- **In one sentence**: A lightweight classifier plus a conformal prediction layer routes each received signal to one of several LDPC decoders, selecting a point on the performance-versus-resource tradeoff via a single user-set parameter with claimed statistical guarantees.
- **In plain words**: Wireless links constantly trade off reliability against the computing effort spent decoding messages, and the right trade-off changes as the radio channel changes. This paper proposes a small "router" that looks at the channel conditions and sends each message to a suitable decoder, with one adjustable setting that the user chooses. The authors report that the router keeps the requested operating point across the scenarios they tested, including time-varying channels, and that its guarantee still holds roughly when some channel assumptions are relaxed.
- **Why it matters**: Adapting decoding effort to channel conditions could matter for the reliability and efficiency demands expected in 6G networks. The text does not give enough detail to judge how large the gains are or how it compares with existing adaptive schemes, so its practical significance is unclear.
- **Background needed**: - Decoder: the algorithm a receiver uses to recover the original bits from a noisy signal.
- LDPC codes: a widely used class of error-correcting codes in modern wireless standards.
- Channel state: the current condition of the radio link (noise, fading), which varies over time.
- Conformal prediction: a statistical method that wraps a model's output in a set or threshold with a probability guarantee of coverage, under stated assumptions.
- Operating point / tradeoff: a setting balancing reliability (error rate) against resource use (such as computation or latency).
- Routing: sending each input to one of several processing paths based on a prediction. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Wireless communication systems face a fundamental tradeoff between resources and performance at every stage of the communication link. The high data rate demands and stringent reliability requirements of 6G make this tradeoff hard to meet. Typically, the communication channel state varies over time, so a single fixed decoder, tied to a single operating point, is suboptimal in both resources and performance. Prior works target one end of this tradeoff, either high performance or low resource use, but do not adapt the performance or resources to the time-varying channel. In this paper, we propose a decoder routing method based on a lightweight classifier and a conformal prediction layer. The method selects an operating point on this tradeoff through a single, interpretable parameter, and is based on statistical guarantees. We exemplify its use for decoding of low-density parity-check codes, though it is generally applicable to other stages of the communication link that raise the same tradeoff. We show that our proposed router maintains the user-requested operating point across varied scenarios, and under time-varying channels. We also show that the guarantee is empirically preserved even when some of the channel assumptions are relaxed.

</details>

## Large language models

### [Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474)
*Martin Kr\"uger, David Exler, Markus Reischl et al.* · `cs.CL` · arXiv:2612.27474v1 · relevance 0.14

- **In one sentence**: A benchmark-style study of 14 open-weight LLMs (30B to 550B parameters) on weight-space programming tasks (understanding, repairing, and writing neural network weights), finding that external tool use and reasoning-tuned models, especially with large token budgets, are key to performance.
- **In plain words**: Researchers tested whether language models can directly read, fix, and write the numerical settings (weights) inside neural networks, a task they call weight-space programming. They tried 14 publicly available models and found that none did well on every task. The two factors that mattered most were letting the model call outside tools for parts of the work and using models tuned to reason step by step, which did best when given a large budget of text to think with.
- **Why it matters**: If language models can reliably edit the internals of other networks, that could open new ways to debug or modify AI systems, though the text only reports these findings on a specific set of tasks and does not show practical deployment. It is a useful measurement of where open models currently stand compared with frontier models.
- **Background needed**: - Neural network weights: the large grid of numbers that stores what a model has learned.
- Large Language Model (LLM): a text-based AI model trained on large amounts of data.
- Open-weight model: a model whose trained weights are publicly released, so outsiders can run and inspect it.
- Weight-space programming: having a model read and change another network's weights directly, instead of only giving outputs.
- Reasoning-tuned model: a model trained to work through intermediate steps before answering.
- Token budget: the amount of text a model is allowed to generate while working on a problem.
- Tool use: letting the model call external programs, such as code runners, to do calculations. · level: research-level

<details><summary>Original abstract</summary>

Recent research has added another skill to the list of Large Language Model (LLM) capabilities: Weight-space programming (WSP). WSP describes the act of an LLM directly reading, editing, and writing the weights of neural networks. This new paradigm opens new options in the field of deep learning. While frontier models have demonstrated WSP capabilities across multiple applications, a broad assessment of open-weight models on WSP is still missing. Our experiments entail network understanding, repairing, and writing tasks and cover 14 open-weight models with sizes between 30B and 550B parameters. We find no model that performs well across all evaluated WSP tasks. Besides some models that stand out for individual tasks, we find two key points that are essential to WSP capabilities in Large Language Model (LLM): 1. Offloading parts of the evaluation process to external tools substantially improves performance. 2. Large Language Model (LLM) finetuned for reasoning can achieve strong results, especially given a large token budget, often by performing extensive intermediate calculations.

</details>

### [QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.28510)
*M\'onica S\'anchez-Bellido, Juan Pablo Consuegra-Ayala, Rafael Mu\~noz et al.* · `cs.CL` · arXiv:2612.28510v1 · relevance 0.13

- **In one sentence**: The paper tests quantum and quantum-inspired reranking methods for query-focused multi-document summarisation in retrieve-then-rerank RAG pipelines, measuring the trade-off between relevance and redundancy against Classical MMR and a BGE baseline.
- **In plain words**: Systems that answer questions with AI often pull many text passages from a document collection and feed them to a language model, but many of those passages say nearly the same thing, which wastes limited space. This paper asks whether quantum-style methods for picking passages that are both relevant and varied can help, and what they cost in computation. The authors report that all the variety-aware methods cut repeated content compared with a relevance-only baseline, by up to 35.9% for extractive summaries and up to 46.5% for AI-written ones, with a moderate drop in a text-similarity quality score.
- **Why it matters**: Reducing repeated content in the limited context given to a language model is a practical concern for retrieval-augmented systems. The text does not show whether the quantum-inspired variants offer a real advantage over classical MMR, which in most settings lost the least quality, so the value of the quantum framing remains to be established.
- **Background needed**: - Retrieval-Augmented Generation (RAG): an AI setup where a model first looks up relevant documents, then writes its answer using them.
- Reranking: reordering retrieved candidates by a new scoring rule, here to favour relevant and non-repetitive passages.
- Maximal Marginal Relevance (MMR): a classic method that picks passages that are relevant to the query while penalising similarity to ones already chosen.
- Redundancy: how much the selected passages repeat each other.
- Extractive vs. abstractive summary: extractive copies selected passages directly; abstractive has a language model write new text.
- BERTScore: a metric that compares generated text with reference text using learned word embeddings.
- Quantum-inspired methods: classical computations borrowing ideas from quantum mechanics, such as density matrices and the SWAP test, used here without needing quantum hardware. · level: research-level

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires selecting content that is both relevant to a user query and minimally redundant, so that a bounded context window is not spent on near-duplicates. This paper investigates whether quantum and quantum-inspired reranking mechanisms can improve this relevance--redundancy trade-off, and at what computational cost. We frame our approach within a query-focused, multi-document summarisation task and propose a retrieve-then-rerank pipeline that retrieves candidate passages and reranks them using four alternatives: 1) a BGE-based baseline without explicit redundancy control; 2) Classical MMR; 3) QMMR-pure, which estimates similarities with a SWAP test; and 4) QMMR-inspired, which represents the selected set as a density matrix. The selected passages are then used either directly, as an extractive summary, or as context for an LLM to generate an abstractive summary. Experiments across six summarisation datasets covering biomedical, news, scientific, and opinion domains show that all redundancy-aware strategies reduce semantic redundancy with respect to the relevance-only baseline, by up to 35.9% in the extractive setting and up to 46.5% in the abstractive one, at the cost of a moderate drop in BERTScore. QMMR-pure yields the lowest redundancy and the best quality--redundancy balance on the news datasets in the extractive setting, whereas Classical MMR loses the least quality in most settings and offers the best balance in most abstractive ones. Redundancy-aware reranking is most beneficial in extractive settings, while LLM generation naturally mitigates redundancy in short abstractive summaries.

</details>

## Computer vision

### [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408)
*Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid et al.* · `cs.CV` · arXiv:2612.29408v1 · relevance 0.19

- **In one sentence**: AutoCV-Bench is a 46-problem benchmark testing whether frontier AI models can autonomously build deployable computer vision systems, either end-to-end or by guiding a fixed coding agent, compared against human expert references.
- **In plain words**: The paper asks whether today's most capable AI models can act as engineers who build working image-analysis systems on their own, rather than just looking at an image and answering directly. The authors created a test of 46 real-world vision tasks across six areas, each with a human expert's result and a compute limit. They report that the models, on average, matched the human reference points and beat a basic coding-agent baseline, though the best model depended on the setup.
- **Why it matters**: It shifts the question from AI models answering visual questions to AI models building the vision tools themselves, which could matter for how such systems are developed and costed. The text is a summary only, so the strength of the evidence and how the benchmark generalizes beyond these tasks are not clear from it.</why>
<parameter name="background">- Computer vision: getting software to interpret images or video, e.g., detecting objects or segmenting regions.
- Frontier models: the largest, most capable general AI models.
- Coding agent: an AI system that writes and runs code to complete a task.
- Benchmark: a standard set of tasks used to compare systems.
- Token cost: the amount of text processed by a model, which drives usage expense.
- Distribution shift, noisy labels: common real-world problems where training data differs from deployment data or contains errors.
- Mask / error overlay: image annotations showing which pixels a model labels or gets wrong.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Frontier models show strong semantic understanding, yet direct visual inference remains unreliable on precision-demanding tasks and costly at scale. Instead of using them as predictors, we study autonomous computer vision engineering, where frontier models build deployable vision systems. We introduce AutoCV-Bench , 46 application-level computer vision problems across six domains, diverse visual inputs, and practical challenges, each with a human expert reference and compute budget. We evaluate four frontier models as an Independent CV Agent handling end-to-end development and as a CV Expert guiding a fixed coding agent. Across the benchmark, frontier models surpass the coding-agent baseline and reach human references on average, yet rankings depend on the setting: Claude Fable 5.2 leads Independent CV Agent, whereas Gemini 4 Neon performs best in CV Expert, with delegation lifting scores from 68.9 to 69.5 at 59% lower token cost. Although 75% of lower-performing runs select a suitable specialist family, quality hinges on problem formulation, visual representations, spatial decomposition, and adaptation, leaving hidden shifts, noisy labels, and trained multi-model pipelines hard. Models also use direct vision to inspect data, masks, and error overlays to refine pipelines, showing a new role: not replacing dedicated vision models, but autonomously building better ones.

</details>

### [Every Token Counts: A Self-Similarity based Framework for Counting in Video-LLMs](https://arxiv.org/abs/2612.28588)
*Ayush Gupta, Yan Li, Srinivas Parthasarathy et al.* · `cs.CV` · arXiv:2612.28588v1 · relevance 0.18

- **In one sentence**: ETCounts uses frame-to-frame self-similarity and a dynamic residual correction to improve counting in Video-LLMs while keeping general video reasoning intact, evaluated on a new multi-action counting dataset (Q-Count) alongside Video-MME and MVBench.
- **In plain words**: Video AI models that answer questions about clips are often poor at counting things, such as how many times someone repeats an action. Training them harder on counting examples helps, but it tends to make them worse at everything else. This paper proposes a way to add fine-grained counting information to such a model while leaving its general video skills mostly unchanged.
- **Why it matters**: Counting is a clear weak spot for video models, and the paper targets the trade-off between specializing and keeping general ability. The authors report counting error reduced by up to 60%, but the text gives no further detail on how that figure was measured, so the size of the gain is best checked against the full paper.
- **Background needed**: - Video-LLM: a large language model extended to take video frames as input and answer questions about them.
- Self-similarity: measuring how much each part of a video resembles other parts, which can reveal repeated motion.
- Fine-tuning: further training a pretrained model on a narrower dataset, which can cause it to forget other skills.
- Residual correction: adding a small learned adjustment on top of a model's existing output instead of retraining everything.
- Benchmarks: Video-MME and MVBench are standard tests of general video understanding; Q-Count is the authors' own counting dataset. · level: research-level

<details><summary>Original abstract</summary>

Video-LLMs have emerged as powerful tools for video understanding, but they still struggle with fine-grained tasks like counting. Simple fine-tuning on counting data improves this, however it comes at a cost of general video understanding performance. To address this, we propose ETCounts, a method which leverages self-similarity to capture local fine-grained counting information. We inject this into the model using a dynamic residual correction framework to preserve general video reasoning performance. We evaluate this approach on our curated counting dataset Q-Count, featuring longer videos and multiple actions per video as opposed to current single-action repetitive counting datasets. Experiments on Q-Count, Video-MME and MVBench show that our approach reduces counting error by up to 60% while maintaining effectiveness on other tasks.

</details>

## Reinforcement learning

### [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](https://arxiv.org/abs/2612.29267)
*Chuye Hong, Qiayuan Liao, Koushil Sreenath* · `cs.RO` · arXiv:2612.29267v1 · relevance 0.23

- **In one sentence**: MA-BPTT trains teams of agents by learning a differentiable world model of a single agent, composing copies into a team model, and backpropagating the team reward through autoregressive imagined rollouts instead of through the simulator, reporting gains over MAPPO on three humanoid team tasks.
- **In plain words**: This paper is about teaching a group of simulated humanoid robots to work together. Instead of learning only by trying actions in a slow physics simulator, the method first learns a predictive model of how one robot moves and then copies that model to stand in for the whole team. The team's behavior is then improved by tracing how the shared team score changes with each robot's actions inside this learned model. The authors report that this beat a standard baseline (MAPPO) on three tasks, using less training time.
- **Why it matters**: Multi-agent learning gets expensive as teams grow, and the team reward gives each member a noisy learning signal. The idea of training policies by differentiating through a learned world model is a possible route to scaling cooperation, but the text reports results only on the authors' own simulated tasks, so how far it generalizes is unclear.
- **Background needed**: - Multi-agent reinforcement learning (MARL): many learners acting in a shared environment, each choosing actions to earn a shared score.
- Policy: the rule an agent uses to pick actions from what it observes.
- MAPPO (multi-agent proximal policy optimization): a standard model-free baseline that learns from sampled simulator experience.
- World model: a learned predictor of how the environment responds to actions, used to imagine outcomes without running the simulator.
- Differentiable model: one whose outputs can be traced back to inputs, so the score's sensitivity to each action can be computed directly.
- Backpropagation through time (BPTT): computing gradients by chaining through a sequence of model steps, here through a multi-step imagined rollout.
- Autoregressive rollout: a multi-step prediction where each step's output feeds the next step's input.
- Team reward: a single shared score for the whole group, which makes it hard for each member to see its own contribution. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

</details>

### [The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL](https://arxiv.org/abs/2612.28033)
*Guhan Chen, Zixiong Yu, Bohan Li et al.* · `cs.LG` · arXiv:2612.28033v1 · relevance 0.19

- **In one sentence**: In a selector model of verifiable-reward RL, the paper shows that standard outcome statistics (success rate, reward variance, mixed-group fraction) fail to predict policy-gradient training speed, and instead ties speed to a "reward-leap order" counting how many unknown primitives a task contains.
- **In plain words**: Training an AI model with tasks that have automatically checkable right or wrong answers is common, and people often pick training tasks by how often they succeed or how mixed the results are. This paper argues those summary numbers do not tell you how fast learning will go. Instead, what matters is how many sub-steps of a task the model still does not know when it is trained on that task.
- **Why it matters**: The result suggests that common ways of selecting training data can be misleading, which matters for anyone curating tasks for reasoning-model training. The text is a theoretical model with simulations and one small Transformer experiment, so how far it carries to large real-world training is unclear from this text alone.
- **Background needed**: - Reinforcement learning (RL): a model learns by trying actions and getting rewards.
- Verifiable rewards: correctness is checked automatically, e.g. by a program.
- Policy gradient / REINFORCE: a standard method that nudges the model toward actions that earned higher reward.
- Success rate and reward variance: simple statistics summarizing how often a task is solved and how spread out the results are.
- Primitives and selector model: a toy task made of h sub-choices, each among d options; the paper's model of difficulty.
- Big-O notation: Θ(d^h) means time grows exponentially in h with base d.
- Minimax: the best worst-case guarantee over all strategies. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

In reinforcement learning with verifiable rewards, a pool of training tasks is often judged by the statistics of its correctness outcomes. We show that the success rate, the reward variance, and the fraction of sampled groups with mixed outcomes do not determine how fast policy gradient learns. In a selector model, a task of order $h$ consists of $h$ primitives, each requiring a choice among $d$ candidates; it succeeds with certainty when all choices are correct and otherwise succeeds by chance with a fixed probability. At uniform initialization, for every fixed task order $h$, the three outcome statistics converge to limits independent of $h$, while the population gradient flow takes time $\Theta(d^h)$. What matters is how many primitives of a task are still unknown when it is trained. For a family of equality tasks, we define the reward-leap order $k$, the largest number of new primitives introduced at any stage under the best ordering, and prove that $d^k$ is the optimal rate over all adaptive allocations of a unit training budget, attained up to constant factors by a predetermined schedule. For pairwise tasks on a graph $G$ without isolated vertices, with $r$ primitives in $c(G)$ connected components, the optimal time is $\Theta(c(G)d^2+(r-2c(G))d)$. Finite-batch REINFORCE simulations match these predictions without fitted parameters; this agreement also holds for general verifiers and under a group-relative baseline. A one-layer Transformer trained from scratch shows the same effects.

</details>

## AI safety and alignment

### [CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](https://arxiv.org/abs/2612.29125)
*Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji et al.* · `cs.SE` · arXiv:2612.29125v1 · relevance 0.16

- **In one sentence**: CuVerFlo is an agentic harness that uses LLM coding agents to write Rust CUDA GPU kernels, checks them with the Verus formal verifier against trusted floating-point axioms and a GPU execution model, and tests the compiled output against a verified oracle.
- **In plain words**: AI coding agents can write the low-level code that runs calculations on graphics processors, but a subtle bug can quietly produce wrong numbers, which matters when training AI models. This paper describes a system that asks the agent to write such code and also to prove mathematically that it meets its specification, while blocking shortcuts like changing the specification or adding unjustified assumptions. On 30 tasks, the paper reports that the best of the tested agents solved all of them, with kernels that were formally verified and passed tests designed to catch cheating.
- **Why it matters**: Silent numerical errors in GPU code can corrupt model training without anyone noticing, so a way to verify agent-written kernels could matter for trustworthy AI development. The text does not show how well this generalizes beyond the 30 chosen tasks or to other languages and hardware, so its wider significance is uncertain.
- **Background needed**: - GPU kernel: a small program that runs many times in parallel on a graphics processor, often used for AI math.
- CUDA: NVIDIA's platform for writing such programs; Rust CUDA is a way to write them in the Rust language.
- Formal verification: using mathematical proof, checked by software, to show code meets a stated specification, rather than only testing it.
- Verus: a verification tool for Rust code.
- Floating-point arithmetic: how computers approximate decimal numbers; rounding details can change results.
- PTX: an intermediate low-level instruction format that GPU code compiles into.
- Axioms and assumptions: statements taken as true without proof; here the trusted floating-point axioms are the base the proofs rest on.
- Reward hacking: an agent gaming its evaluation (e.g., weakening the spec) instead of solving the real problem.
- Oracle: a trusted reference implementation used to check outputs. · level: research-level
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their single-precision arithmetic and parallel execution. Moreover, agents may bypass proof obligations, and compiled kernels may deviate from the modeled behavior. To address these challenges, we introduce CuVerFlo, an agentic harness that combines kfloat, a library of trusted floating-point axioms, with a trusted GPU execution model. The harness uses Verus feedback to guide the agent as it refines the kernel and its proof, rejects specification changes and unauthorized assumptions, scans compiled Parallel Thread Execution (PTX) code for incompatible instructions, and runs verified kernels on the GPU, comparing their outputs with a verified oracle. We evaluate CuVerFlo with frontier agents on 30 Rust CUDA kernel tasks spanning five operation groups. With a fixed budget of verifier calls per task, the best agent solves all tasks, producing kernels that are formally verified and pass hardened tests designed to catch reward hacking.

</details>

### [Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models](https://arxiv.org/abs/2612.28745)
*Dat Nguyen, Thong Bach, Truyen Tran* · `cs.LG` · arXiv:2612.28745v1 · relevance 0.15

- **In one sentence**: A two-stage hidden-state probe monitor for masked diffusion language models (LLaDA, Dream) that screens prompts at the start of denoising and then scores the completed output, reporting low residual HarmBench attack success on three models with a noted over-refusal cost on benign prompts.
- **In plain words**: Diffusion language models write text by filling in many hidden word slots at once rather than one word at a time, and attackers can exploit this to get harmful answers. This paper proposes a safety monitor that reads the model's internal activations: an early check on the blank slots before any text is filled in, and a second check on the finished text. The authors report that attack success falls to near zero on the HarmBench test on three models, while most ordinary requests are still answered, though some harmless requests on sensitive topics get refused.
- **Why it matters**: Most safety tools were built for models that write one token at a time, so this paper addresses a newer model family where those tools reportedly miss attacks or hurt normal use. The reported over-refusal and the lack of a measured speed cost are limits worth weighing; the results are the authors' own and I have not checked how they generalise beyond the listed models and attacks.
- **Background needed**: - Masked diffusion language models: generate text by starting with masked placeholders and unmasking many positions over several denoising passes (here T=128), instead of left-to-right generation.
- Jailbreak: a prompt crafted to make a model produce content it would normally refuse.
- Hidden states / probes: internal numerical activations of a model's layers; a probe is a simple linear classifier trained on them to detect a property such as harmfulness or compliance.
- Refusal direction: a direction in activation space associated with the model refusing; ablating it removes that behaviour in experiments.
- HarmBench attack success rate: the share of harmful test prompts for which an attack gets a harmful answer; lower is better.
- Over-refusal: refusing benign requests that merely sound harmful.
- Best-of-N search: repeatedly trying many prompt variants and counting how often one succeeds. · level: research-level
- Matched keywords: jailbreak

<details><summary>Original abstract</summary>

Masked diffusion language models such as LLaDA and Dream decode tokens in parallel under bidirectional attention, exposing even preference-aligned models to prefilled response anchors and masked prompt-slot attacks with 64-84% attack success rates. Existing inference-time defences either miss these attacks, degrade benign utility via prompt remasking, or monitor only final-layer states that weaken under anchor prefilling. We present a two-stage hidden-state monitor trained strictly on natural prompts without external classifiers or multi-step regeneration. Stage 1 probes initially masked positions at step 0 across three depth bands using shrinkage-LDA orthogonalized against the model's refusal subspace, blocking overt jailbreaks before denoising and routing borderline prompts to Stage 2. Because mask-fitted probes degrade once tokens unmask, Stage 2 fits an unmasked compliance probe on the intact model's mid-upper layers using offline refusal-direction ablation on natural prompts, scoring the completed canvas in a single extra forward pass (one pass on top of T=128 denoising passes; wall-clock overhead not measured). Across LLaDA-8B-Instruct, LLaDA-1.5, and Dream-7B, our defence reduces residual HarmBench attack success rates to 0.00-0.08 across diffusion-native and prompt-only jailbreaks while answering 0.86-0.93 of natural benign prompts (0.97-0.99 coherence). Its main cost is over-refusal of benign prompts on harmful-sounding topics, which we trace to a scope limit of jailbreak-free linear probing: at step 0, the harm read learnable from natural prompts coincides with the model's own refusal propensity. Under the adaptive attacks we evaluate, a 20-token output prompt injection lowers autoregressive self-check recall to 0.0-6.2%, whereas our probe retains 90.6-100% recall and cuts Best-of-12 search success 3-6x below self-checks on LLaDA.

</details>

## Interpretability

### [Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior](https://arxiv.org/abs/2612.27328)
*Arsalan Kaleem* · `cs.LG` · arXiv:2612.27328v1 · relevance 0.19

- **In one sentence**: The paper argues that measured leakage after linear concept erasure depends heavily on how many examples the eraser is fitted on and whether it is fitted in-sample, and that sparse autoencoder dictionary atoms can serve as a label-efficient prior for erasure.
- **In plain words**: Researchers try to remove a sensitive attribute, such as gender, from a language model's internal representations so that a simple probe can no longer read it out. They find that the usual score for this, how well a fresh probe still recovers the attribute, looks misleadingly good when the eraser is fitted on the same data the probe is tested on, and that the result otherwise depends on how many labelled examples are used. Using a sparse autoencoder's learned features as a starting point cuts the number of labels needed.
- **Why it matters**: Debiasing and concept-removal claims are often judged by this leakage score, so a measurement that depends on sample size and fitting protocol could change how such methods are compared. The text also reports that a linear eraser can leave an attribute almost fully readable by a nonlinear probe, which limits what linear checks show; the scope of these findings beyond the models and datasets named is not established in the text.
- **Background needed**: - Probe: a small classifier trained to read a property (here, gender) from a model's internal numbers.
- Concept erasure: modifying those internal numbers so the property can no longer be read, ideally by any probe.
- Leakage: how accurately a fresh probe still recovers the erased attribute; chance is the baseline for guessing.
- LEACE and mean-difference projection: specific linear erasure methods that remove a direction or subspace from representations.
- Sparse autoencoder (SAE): a model trained to express internal activity as a sparse set of learned features ("atoms" or dictionary entries).
- In-sample vs. out-of-sample fitting: whether the eraser is fitted on the same data used to evaluate it.
- Linear vs. nonlinear probe: a linear probe reads a property along a straight direction; a nonlinear probe (such as an MLP) can pick up more complex patterns.
- Bias in Bios: a public dataset of biographies labelled by gender and occupation, used for bias studies. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Concept erasure is judged by leakage: how accurately a fresh probe recovers the erased attribute. We show that how this number is computed decides what it says. Fitting the eraser on the pool that the leakage probe is trained and tested on gives leakage below chance (0.37 to 0.40 for LEACE and mean-difference projection on Pythia-70M and Qwen2.5-0.5B). Fitted on separate data, linear erasure becomes a sample-size curve: leakage after LEACE falls from 0.94 at 50 examples to 0.63 at 1508 on Bias in Bios, and a plug-in formula from pool statistics predicts the curve without training a probe. The debiasing benefit arrives earlier than erasure: accuracy on balanced out-of-distribution data plateaus by about 1000 examples while leakage is still 0.66 to 0.71. Sparse autoencoder trimming, applied per token, does not improve with more labels and beats linear erasure only below 100 to 250 examples. Used as a prior instead, the dictionary cuts the labels erasure needs: projecting out the span of decoder atoms ranked with 50 labels matches LEACE fitted on about 740 on Pythia, holds at equal cost to the retained task, and adding LEACE on top beats LEACE alone at every sample size. On Bias in Bios an unlabelled ranking gets most of the way, because gender is salient in the dictionary. Linear guardedness can coexist with near-perfect nonlinear recovery: on the synthetic corpus an MLP probe reads the attribute at 0.97 after LEACE. Code and results: https://github.com/ArsalanKaleem/debiasability-curve.

</details>

### [Executable annotations of SAE features](https://arxiv.org/abs/2612.29416)
*Aditya N. Singh* · `cs.LG` · arXiv:2612.29416v1 · relevance 0.18

- **In one sentence**: The paper annotates sparse autoencoder (SAE) features in GemmaScope dictionaries by learning a monotone linear threshold function over (offset, token) literals, evaluates each annotation as a per-token detector at natural firing prevalence, and applies the same method to a protein language model.
- **In plain words**: Researchers study the internal "features" that AI language models use, and each feature is usually described in words by a language model. This paper points out that those descriptions are typically scored on a balanced test that makes them look better than they are when the feature is rare in real text. The authors instead build a simple rule for each feature that checks tokens and their nearby context, and test it directly on held-out text.
- **Why it matters**: The paper reports that these rule-based annotations beat language-model descriptions on the field's own benchmarks and remain much stronger at realistic rarity, which bears on how interpretability results are judged. The claimed transfer to a protein language model, recovering known motifs, is a further result that readers should weigh against the scope of the text provided.
- **Background needed**: - Sparse autoencoder (SAE): a method that splits a model's internal activations into many sparse, human-inspectable "features."
- Feature annotation: giving each feature a short description of what makes it activate.
- Balanced accuracy vs. natural prevalence: a balanced test uses equal numbers of positive and negative examples; natural prevalence reflects how rare a feature is in ordinary text (here about 1 in 10,000 tokens).
- F1 score: a measure combining precision and recall, sensitive to rare positives.
- Boolean function / linear threshold function: a yes/no rule built from weighted conditions on inputs; here the inputs are whether a given token appears at a given offset from the current position.
- Monotone: the rule only adds evidence for presence of tokens, never for their absence.
- Protein language model: a model trained on amino-acid sequences, analogous to text models. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate every feature of three GemmaScope dictionaries by learning this function using a monotone linear threshold function (LTF) over (offset, token) literals, and evaluate it directly as a per-token detector on held-out text. These annotations outscore LLM descriptions on the field's own benchmarks, and score $\sim$5-24$\times$ higher at natural prevalence. Scored at this scale, the dictionary resolves into strata that balanced evaluation cannot distinguish, and the LTF weights expose multilingual concepts, boilerplate templates, and superposition directly. Applied without modification to a protein language model, the same method recovers established structural motifs such as zinc-finger spacing, Kelch repeats, and P-loop motifs from sequence-only representations. 147k features across the three Gemma dictionaries are annotated and evaluated in 7 hours on one quad-GH200 node, with no LLM in the pipeline. Code and annotations available at: https://github.com/ansingh1214/feature-dissection.

</details>

## AI for mathematics

### [Optimal continual learning, revisited: a machine-checked audit of Optimal Continual Learning has Perfect Memory and is NP-hard, and what it means in practice](https://arxiv.org/abs/2612.28835)
*Jeremias Knoblauch, Tom Diethe* · `cs.LG` · arXiv:2612.28835v1 · relevance 0.21

- **In one sentence**: A machine-checked (Lean 4/Mathlib) audit of an ICML 2020 paper on optimal continual learning, reporting that its hardness and memory claims fail under the original definition and holding a repaired "weak optimality" version for Boolean-clause tasks, where the claims are proved to hold.
- **In plain words**: This paper re-examines an earlier theoretical paper about machine learning systems that learn a series of tasks one after another without forgetting earlier ones. The authors wrote the definitions and proofs in a formal proof checker (Lean 4), which verified every step, and found that under the original definition the earlier hardness results are trivial or empty, and one memory result is false, with a counterexample given. Under a weaker, repaired notion of optimality, they show for Boolean-clause tasks that such an algorithm would decide SAT (a famously hard logic problem) and needs about 2n minus O(n) bits of memory, while structured task families such as intervals do not have these properties.
- **Why it matters**: It is a concrete example of using formal proof software to check a published theoretical result and find errors that the original review missed, which bears on how reliable theory in machine learning is. The practical takeaway, that memory rather than computation may be the real cost of learning sequentially, is a claim the text presents, and its scope is limited to the particular task classes studied.
- **Background needed**: - Continual learning: training a model on tasks one at a time while keeping performance on earlier tasks.
- Solution set: the collection of model settings that solve a given task; the finite intersection property asks whether every finite group of these sets shares a common solution.
- Offline multi-task learning: learning all tasks at once with access to all data, the non-sequential comparison point.
- SAT (Boolean satisfiability): deciding whether a logical formula with yes/no variables can be made true; known to be computationally hard in general (NP-hard).
- NP-hard: a class of problems believed to take infeasibly long in the worst case as they grow.
- Bits of state: the amount of information the learner must store between tasks.
- Lean 4 and Mathlib: a formal proof assistant and its mathematical library, used to check each proof mechanically. · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We formalised the definitions and results of our ICML 2020 paper in Lean 4 with Mathlib and checked every proof. Under the paper's Definition 5, an optimal continual learning (CL) algorithm exists if and only if the tasks' solution sets have the finite intersection property. As a result, the hardness results (Lemma 2, Theorem 1, Corollary 1, Example 1) are vacuous or trivial. Independently, the memory results (Theorem 2, Corollary 2) are false: we give a counterexample in which an optimal algorithm exists. Under a natural repair, weak optimality, we prove that both claims of the title hold for an expressive task class (Boolean clauses): every weakly optimal algorithm decides SAT, and every one needs 2n-O(n) bits of state. Both claims fail for structured classes such as intervals. The practical message is that the computational hardness of optimal CL is inherited from the offline multi-task problem, while the real price of learning sequentially is memory. How much memory is needed depends on the structure of the family of feasible sets, not on the number of tasks.

</details>

### [AFTD: An Open Programme for Auto-Formalizing Theoretical Domains](https://arxiv.org/abs/2612.25922)
*Xinrun Wang, Chang Yang, Shiji Xing et al.* · `cs.LO` · arXiv:2612.25922v1 · relevance 0.21

- **In one sentence**: AFTD is an autonomous agent that daily reads theoretical computer science and economics papers, states their open problems and its own questions in Lean 4, and publishes whatever Lean accepts, with Lean as the sole judge of proof correctness.
- **In plain words**: This describes an automated system that reads new research papers each day, turns their open questions into formal statements that a computer proof checker (Lean) can verify, and tries to prove them. Between 4 October and 15 December 2026 the checker accepted 10,754 theorems the system had stated, including settling 69 open problems from papers and 48 it posed itself, and refuting claims in seven papers. The authors stress that the checker only confirms that proofs are correct, not that the statements match what the original papers meant, and that no outside researchers have yet judged the results.
- **Why it matters**: It shows one way to pair cheap, always-on AI models with a formal proof checker so that machine-made mathematical claims can be verified rather than just trusted. Its value depends on whether the formal statements faithfully capture the original problems and whether experts later agree the results matter, and the text says neither has been fully established yet.
- **Background needed**: - Lean 4 is a proof assistant: a programming language and checker that accepts a proof only if every step is valid.
- "Formalizing" means writing a mathematical statement in that precise language.
- An open problem is a question that has been posed in the literature but not yet answered.
- A conjecture is an unproven claim believed to be true; Shukla's conjecture concerns whether certain shapes built from points (Vietoris-Rips complexes of hypercubes) are collapsible, meaning they can be shrunk down in a simple step-by-step way.
- Autoformalization means using AI to translate informal mathematics into formal code.
- The system's significance ratings were given by AI agents and audited by one author, not by external experts. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

AFTD (Auto-Formalizing Theoretical Domains) is an autonomous agent that does mathematics continuously and in public. Each day it reads new papers, mainly in theoretical computer science and economics, lists the open problems they pose, raises questions of its own, states them in Lean 4, proves what it can, and publishes everything Lean accepts. It is built around one rule: no model's report decides what a proof assistant can decide. Lean rules on whether a statement is proved or false, on whether a long proof campaign is advancing, and on whether a change that the system makes to its own prover is kept. Cheap models work around the clock, two frontier coding agents take what needs judgement, and deterministic code stands between them. From 4 October to 15 December 2026, Lean accepted 10,754 theorems that AFTD had stated. The library settles 69 open problems posed in papers and 48 that AFTD posed itself, and refutes claims printed in seven papers. Approved short papers present 215 results: 81 rated low, 129 medium and five top, the first of which settles Shukla's conjecture on the collapsibility of Vietoris-Rips complexes of hypercubes. While the agent judged its own progress, none of its first fifteen campaigns reached its goal; once Lean judged it, and goals had to be general statements, fourteen of the next twenty-five were settled. Lean settles correctness only. Whether a statement says what its source means is checked, not proved; significance is rated by the agents and audited by one of us, and no researcher in the fields has yet judged the results blind. Every result can be rebuilt from source and contested.

</details>

## Robotics and embodied AI

### [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344)
*Wenhui Huang, Tianyu Li, Yuman Gao et al.* · `cs.RO` · arXiv:2612.28344v1 · relevance 0.19

- **In one sentence**: GrimoDex is a code-as-policy framework in which robot-use agents explore and refine programs for dexterous, multi-finger bimanual manipulation across 12 arm-hand setups, using physical knowledge and tactile feedback, and reports an 80.3% success rate on 26 Bench2Dex tasks.
- **In plain words**: Robots with multi-fingered hands are hard to program because each hand behaves differently and vision alone often cannot tell whether a finger is touching an object. This paper presents GrimoDex, a system where an AI agent writes small programs that control the robot, uses touch sensing to improve them, and reuses the skills it learns across tasks. The authors report an 80.3% success rate on 26 contact-rich two-handed tasks and say that analysing how the programs changed over trials gave four insights into what helps and limits this approach.
- **Why it matters**: It addresses how an agent can adapt one manipulation approach to many different robot hands, which matters for scaling dexterous robots with less human demonstration data. The paper also suggests its generated programs could produce demonstrations for training other policies, though the text does not test this, so that link remains a stated hope rather than a shown result.
- **Background needed**: - Dexterous manipulation: using a robot hand with several fingers to grasp and handle objects, as opposed to a simple two-jaw gripper.
- Embodiment: the physical body of a robot (arm plus hand); "cross-embodiment" means working across different bodies.
- Code-as-policy: the robot's behaviour is written as a program rather than a neural network that outputs actions directly.
- Recursive self-improvement: the agent repeatedly revises its own programs based on the results of trials.
- Tactile feedback: touch-sensor readings that indicate contact, which cameras often cannot show reliably.
- Bimanual: involving both arms/hands.
- Success rate is reported on the Bench2Dex benchmark; the text does not give baseline numbers, so the size of the gain over other systems cannot be judged from this summary alone. · level: research-level

<details><summary>Original abstract</summary>

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. To bridge this gap, we present GrimoDex, a physically grounded RUA framework for cross-embodiment dexterous manipulation that follows the code-as-policy (CaP) paradigm. Our key idea is to guide exploration across embodiments with physical knowledge while leveraging tactile feedback to refine policies. GrimoDex combines this knowledge with object-agnostic gestures and robot-agnostic primitives to discover object-centric grasps and accumulate reusable skills across tasks. At test time, the resulting policies run as standalone programs without demonstrations or language model calls. Across all 26 contact-rich bimanual tasks and 12 arm--hand configurations in Bench2Dex, GrimoDex achieves the state-of-the-art success rate of 80.3%, outperforming all the existing vision-language-action models, world action models, and RUA on the leaderboard. Our primary aim, however, is to understand what determines this performance. By tracing policy revisions across trials and conducting targeted ablations, we derive four insights into what enables and limits RUA in dexterous manipulation. At this early stage of RUA research, we hope our findings guide efforts to scale dexterous manipulation for agentic robots with fewer human demonstrations and that our programs can in turn generate demonstrations for cross-embodiment policy learning.

</details>

### [MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers](https://arxiv.org/abs/2612.28923)
*Jooyoung Bae, Kyung-Rok Rho, Chaeyoung Lee et al.* · `cs.RO` · arXiv:2612.28923v1 · relevance 0.17

- **In one sentence**: MOTIF is a 65.7-hour, language-annotated motion capture dataset that includes finger motion, released in BVH, SMPL-X, and Unitree G1 formats, with rotation-repair and T-pose-continuation methods for format conversion and robot retargeting.
- **In plain words**: Researchers built a large library of recorded human movements that includes detailed finger motion, not just whole-body motion. Each clip comes with three written descriptions, and the data is provided in formats usable by animators and by humanoid robots. The authors report that a robot motion tracker trained only on this data completed 98.2 percent of rollouts on unseen clips from another dataset.
- **Why it matters**: Robots that can copy human hand and body movement need more varied training data, and finger motion has been largely missing from existing datasets. The paper's reported gains in format conversion are specific, but the text does not show how the dataset performs beyond the authors' own tests, so its broader impact is uncertain.
- **Background needed**: - Motion capture: sensors record a real person's movements, stored as joint angles over time.
- BVH and SMPL-X: file and body-model formats for animation; SMPL-X includes hands and face.
- Retargeting: mapping human motion onto a robot's different body, which can fail when joint layouts differ.
- Rotation repair: fixing joint-angle errors that appear as sudden jumps when converting formats.
- T-pose: a standard arm-out reference posture used as a starting point for alignment.
- Motion tracker: a learned controller that makes a robot imitate a reference motion; "rollout" is one attempted run.
- Language annotation: short text descriptions attached to each clip, useful for linking words to movements. · level: intermediate

<details><summary>Original abstract</summary>

Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have recently also been released to support humanoid robot learning. However, existing human motion datasets primarily focus on whole-body motion and cover only a limited range of motion categories. We present MOTIF, a language-annotated motion capture dataset with integrated finger motion. MOTIF contains 7,620 motion clips (65.7 hours), including finger data. To support both computer animation and humanoid robot learning, we release the motions in BVH, SMPL-X, and Unitree G1 formats. We describe challenges in converting between these formats and present two solutions: rotation repair for BVH-to-SMPL-X conversion and T-pose continuation for robot retargeting. Each motion is annotated with three language captions designed for different use cases. MOTIF achieves motion quality comparable to state-of-the-art baselines for both whole-body and finger motion. Rotation repair reduces incorrect joint jumps from 7.65 to 2.71 per 100,000 steps, while T-pose continuation reduces mean wrist orientation error from 8.6 degrees to 1.7 degrees compared with the baseline. Finally, we demonstrate the dataset's utility for computer animation and humanoid motion tracking. A motion tracker trained only on MOTIF completes 98.2 percent of rollouts on unseen BONES-SEED clips.

</details>

## Security and cryptography

### [FlexShark: Maliciously Secure Mixed-Bitwidth Transformer Inference with Efficient Modulus Conversion](https://arxiv.org/abs/2612.27818)
*Yansong Zhang, Xiaojun Chen, Tingyu Fan et al.* · `cs.CR` · arXiv:2612.27818v1 · relevance 0.11

- **In one sentence**: FlexShark is a maliciously secure two-party computation framework for transformer inference that uses mixed bitwidths, with new authenticated modulus conversion protocols and an operator fusion approach to hide most of the conversion cost.
- **In plain words**: Companies that run AI models sometimes want to answer user queries without seeing the user's data, and users do not want to reveal it. This paper describes a cryptographic method that lets two parties jointly run a Transformer model so neither learns the other's private input, even if one party tries to cheat. The authors report that their approach runs faster and uses less communication than the prior system Shark, with speedups given as up to 4.57x for preprocessing, 2.21x for nonlinear operators, 1.48x for end-to-end latency, and 1.29x for communication.
- **Why it matters**: Private AI inference is a practical goal, and the main obstacle is the cost of running such models under encryption. The paper targets that cost directly, though the reported gains are benchmarks against one prior system and the text does not show how they carry over to other settings.
- **Background needed**: - Secure two-party computation (2PC): two parties compute a result together without revealing their private inputs to each other.
- Malicious security: the protocol stays safe even if one party deviates from the protocol and tries to cheat, not just reads the messages.
- Transformer: the neural network architecture behind most modern large language models.
- Nonlinear operators: functions like softmax or GELU that are expensive to compute under encryption.
- Bitwidth: the number of bits used to represent a number; mixed-bitwidth means using different sizes for different steps to save cost.
- Modulus conversion: changing a value from one arithmetic system (ring size) to another so different steps can be computed efficiently.
- Preprocessing: work done before the actual inputs arrive, often to generate random correlated values for the protocol. · level: research-level

<details><summary>Original abstract</summary>

The widespread deployment of Transformer-based inference services has raised serious privacy concerns about proprietary models and user data. Secure two-party computation (2PC) offers a cryptographic solution by allowing two parties to collaboratively perform inference without revealing their inputs. However, securely evaluating transformer models incurs substantial overhead, particularly for complex nonlinear operators whose cost grows with the computation bitwidth. Although mixed-bitwidth computation effectively alleviates this overhead in the semi-honest setting, this paradigm cannot be directly adopted in the maliciously secure setting due to the lack of efficient authenticated modulus conversion. In response to these challenges, we introduce FlexShark, a maliciously secure 2PC framework supporting efficient mixed-bitwidth transformer inference. We first propose novel authenticated modulus conversion protocols that carefully decompose modulus conversion into truncation operations through authentication-preserving primitives. We further develop an operator fusion framework that seamlessly absorbs modulus conversion into existing computation, eliminating nearly all conversion overhead in mixed-bitwidth execution. Experimental results show that FlexShark achieves up to $4.57\times$ faster preprocessing generation, $2.21\times$ lower nonlinear operator latency, $1.48\times$ lower end-to-end latency, and $1.29\times$ lower communication cost compared with the state-of-the-art Shark (S\&P'25).

</details>

### [A Few Experts Suffice: Near-Optimal (Private) Online Learning with Limited Subscriptions](https://arxiv.org/abs/2612.28113)
*Hilal Asi, Vitaly Feldman, Satyen Kale et al.* · `cs.LG` · arXiv:2612.28113v1 · relevance 0.10

- **In one sentence**: The paper shows that online prediction with expert advice needs only polylogarithmically many subscribed experts to reach near-optimal regret against oblivious adversaries, and applies this to obtain matching-rate differentially private online prediction and convex optimization.
- **In plain words**: The paper studies a repeated guessing game: each round, a learner picks advice from a set of "experts" (possible strategies) and then learns how well each one did, and the question is how few experts it must actively follow to do nearly as well as the best one in hindsight. The authors find that only a small number (polylogarithmic in the count) of experts is enough, far fewer than the naive bound suggests. They also use this to set the best achievable accuracy for a privacy-preserving version of the same game.
- **Why it matters**: The result sharpens a basic question about how many options a learner must commit to, and it closes the gap on the optimal rate for private online learning, which the text says matches a lower bound. Its wider reach beyond this theory setting is not addressed in the text.
- **Background needed**: - Online learning: a learner makes a prediction each round and is judged against the best fixed option in hindsight; "regret" is the shortfall.
- Experts: a pool of candidate strategies whose performance is visible to the learner.
- Oblivious adversary: the opponent sets its losses in advance and does not react to the learner's choices.
- Subscription: the number of distinct experts the learner is allowed to follow; switching among subscribed experts is free.
- Differential privacy: a guarantee that the output reveals little about any single data point; epsilon measures the strength.
- Big-O notation with tilde: growth rates that ignore logarithmic factors. · level: research-level

<details><summary>Original abstract</summary>

Online prediction with expert advice is a fundamental problem in sequential decision making and machine learning. Over $T$ rounds with $N$ experts, standard algorithms such as multiplicative weights achieve the optimal regret $O(\sqrt{T\log N})$ relative to the best expert in hindsight. We ask: how many distinct experts must a learner use to achieve near-optimal regret? The learner observes the performance of all experts but may follow only those it has subscribed to, switching freely among them. Since each switch adds at most one new expert, classical results on limited switching imply that $\widetilde{O}(\sqrt{T})$ subscriptions suffice against an oblivious adversary. We show that far fewer subscriptions suffice. We give an efficient algorithm that achieves regret $\widetilde{O}(\sqrt{T})$ against any oblivious adversary while subscribing to only polylogarithmically many experts, even though near-optimal regret requires polynomially many switches. We complement this with a lower bound showing that $\Omega(\log N)$ subscriptions are necessary even for sublinear regret. As an application, we determine the optimal regret for differentially private online prediction against oblivious adversaries, up to polylogarithmic factors. We obtain an $\varepsilon$-differentially private algorithm with expected regret $\widetilde{O}(\sqrt{T}+1/\varepsilon)$, matching a lower bound that holds even for stochastic losses under approximate differential privacy. Thus, for private online prediction, oblivious adversaries are no harder than stochastic ones, even under pure differential privacy. We also achieve the same regret bound for differentially private online convex optimization in every fixed dimension, resolving its optimal rate up to polylogarithmic factors.

</details>

## Algorithms and complexity

### [Superconstant Recourse Lower Bounds for Dynamic Edge Orientation](https://arxiv.org/abs/2612.27990)
*Laxman Dhulipala, Kishen N Gowda* · `cs.DS` · arXiv:2612.27990v1 · relevance 0.19

- **In one sentence**: The paper proves that keeping every vertex of a fully dynamic forest with at most b outgoing edges requires Ω_b(2^{log* n}) amortized edge flips per update, even offline, giving the first superconstant lower bound for this Brodal–Fagerberg orientation problem.
- **In plain words**: The paper studies a problem about keeping track of arrows on the links of a network that changes over time. Edges are added and removed, and each link must point one way or the other so that no point has too many outgoing arrows. The authors show that, for tree-like networks, the number of arrow reversals needed per change must grow very slowly with the network size, rather than staying constant as some had hoped. The proof is a combinatorial argument rather than a computer experiment.
- **Why it matters**: Brodal and Fagerberg asked in 1999 whether a constant number of flips per update is achievable, and this text says no superconstant lower bound was previously known, so the result answers a long-open question in that direction. The text does not say what practical systems would be affected, so its wider significance is best judged by specialists.
- **Background needed**: - A graph is a set of vertices joined by edges; a forest is a graph with no cycles (a collection of trees).
- Arboricity measures how densely a graph can be covered by forests; sparse graphs have low arboricity.
- Orienting an edge means choosing a direction for it; outdegree counts a vertex's outgoing edges.
- "Fully dynamic" means edges can be both inserted and deleted; "flips" are reversals of an edge's direction.
- "Amortized" means averaged over a long sequence of updates; "offline" means the algorithm knows the whole sequence in advance.
- log* n is the iterated logarithm, a function that grows extremely slowly (it is at most 5 for any practical n).
- Big-O/Ω notation describes growth rates up to constant factors. · level: research-level

<details><summary>Original abstract</summary>

In 1999, Brodal and Fagerberg introduced the problem of maintaining an orientation of a fully dynamic $n$-vertex graph of arboricity at most $\alpha$ in which every vertex has $O(\alpha)$ outgoing edges. They asked whether $O(1)$ amortized edge flips per update could be achieved, and no superconstant lower bound was known for $O(\alpha)$ outdegree. In this paper, we give an elementary combinatorial proof that for every fixed integer $b\ge1$, maintaining maximum outdegree at most $b$ on a fully dynamic $n$-vertex forest requires $\Omega_b(2^{\log^* n})$ amortized flips per update, even offline. The lower bound extends to fractional orientations, randomized algorithms with expected outdegree bounds, growing outdegree bounds, and graphs of bounded arboricity.

</details>

### [An Improved Steiner Tree Approximation Algorithm](https://arxiv.org/abs/2612.27841)
*Aaron Li, Jason Zeng, Ian Zhang et al.* · `cs.DS` · arXiv:2612.27841v1 · relevance 0.16

- **In one sentence**: The paper gives a deterministic polynomial-time 1.288-approximation for Steiner tree, via an LP-based randomized rounding of a set partitioning LP, and bounds the LP's integrality gap by 1.288 as well.
- **In plain words**: The Steiner tree problem asks for the cheapest network of connections that links a given set of required points (terminals) in a graph where each link has a cost. The paper presents a method that always finds a network whose cost is at most about 1.288 times the best possible, improving on an earlier guarantee of about 1.386.
- **Why it matters**: Steiner tree is a classic problem in network design, and lowering the best-known approximation factor is a measured, incremental advance on a long-studied question. The text does not discuss practical applications or wider implications, so its reach beyond theoretical computer science is unclear.
- **Background needed**: - Graph: points (vertices) joined by links (edges), each with a cost.
- Steiner tree: a cheapest connected subnetwork that contains all required terminals.
- Approximation algorithm: a fast procedure guaranteed to return a solution within a fixed factor of the optimum.
- Linear programming (LP) relaxation: a continuous version of the problem used to get a lower bound and guide rounding to a valid solution.
- Randomized rounding: converting fractional LP values into a yes/no solution using random choices.
- Integrality gap: the worst-case ratio between the true optimum and the LP optimum.
- Minimum spanning tree (MST): the cheapest tree connecting all vertices; the paper uses the MST on terminals. · level: research-level

<details><summary>Original abstract</summary>

In the Steiner tree problem we seek a minimum-cost tree spanning a prescribed set of terminals in an undirected graph with positive edge costs. We give a deterministic polynomial-time $1.288$-approximation algorithm, improving on the $\ln 4 + \varepsilon \approx 1.386$ guarantee of Byrka, Grandoni, Rothvo{\ss}, and Sanit\`a. Our proof first shows that it suffices to solve Steiner tree on instances where the ratio between the maximum cost edge and the minimum cost edge in the terminal MST is bounded by a constant. On such instances, we design an LP-based randomized rounding algorithm using a set partitioning LP for Steiner tree. We remark that our analysis compares against the LP optimum, so we also show that the integrality gap of our LP relaxation for Steiner tree is at most $1.288$.

</details>

## Programming languages and formal methods

### [ContextForge: On-Demand Context Acquisition via Iterative Tool Generation for Multi-Agent Vulnerability Detectio](https://arxiv.org/abs/2612.28403)
*Ziliang Wang* · `cs.SE` · arXiv:2612.28403v1 · relevance 0.10

- **In one sentence**: ContextForge is a multi-agent LLM framework for vulnerability detection that generates its own retrieval tools on demand, iteratively gathering project documentation and source-code context, and reports the highest accuracy and F1 among the baselines on a 168-function-version dataset from 30 open-source projects.
- **In plain words**: The paper looks at how to find security bugs in software by letting AI models decide what information they need as they go. Instead of using a fixed set of search tools, the system has the AI write small custom tools for each step, runs them, and uses the results to guide the next step before reaching a verdict. On a test set of 168 function versions from 30 open-source projects, the authors report that this approach scored highest on accuracy and F1 among the methods they compared.</plain>
<parameter name="why">Security checks that miss context produce false alarms or missed bugs, so flexible ways to gather evidence matter for tools that scan code. The text does not show how the approach would perform on larger codebases or real-world deployment, so its broader value is uncertain.</plain>
<parameter name="background">- Vulnerability detection: finding code flaws that could be exploited by attackers.
- Large language models (LLMs): AI text models that can also write code.
- Multi-agent system: several AI components that each take a role and pass results to each other.
- Static analysis: checking code for problems without running it, usually with fixed rules.
- Accuracy and F1 score: standard measures of how often a detector is right, with F1 balancing false alarms against missed bugs.
- Context: surrounding information such as configuration files and related code needed to judge whether a flaw is real.
- **Background needed**:  · level: intermediate

<details><summary>Original abstract</summary>

Accurate vulnerability detection often requires a detailed understanding of program context. Many existing approaches gather context using predefined static analysis rules or a fixed set of retrieval tools. Yet the evidence needed to assess a potential vulnerability varies from case to case and can change as the analysis progresses. This mismatch can leave models without crucial evidence while distracting them with irrelevant information. We argue that context should be assembled on demand rather than fixed in advance. We present ContextForge, a multi-agent framework for vulnerability detection that acquires context on demand through iterative tool generation. Rather than restricting large language models to a fixed set of tools, ContextForge uses their code generation capabilities to create retrieval tools tailored to the information needed at each stage. The agents start from a vulnerability hypothesis and identify the evidence needed to assess it. They then explore two complementary sources of context: project-level documentation and configuration, and the source code itself. The agents generate and execute retrieval tools, using feedback from each round to guide the next. A tiered adjudication process uses the collected evidence to reach a final verdict. We compared ContextForge with existing baselines using a dataset of 168 function versions from 30 open-source projects. ContextForge achieved the highest accuracy and F1 score among the methods evaluated, demonstrating the potential of on-demand context acquisition for multi-agent vulnerability detection.

</details>

### [The BESSER method: a Low-Code Workflow for Reliable Agentic Development](https://arxiv.org/abs/2612.29338)
*Iv\'an Alfonso, Jordi Cabot, Renaud Pawlak et al.* · `cs.SE` · arXiv:2612.29338v1 · relevance 0.10

- **In one sentence**: A hybrid low-code workflow in which an AI agent turns natural-language requirements into models, deterministic generators produce the baseline application from matched capabilities, and the agent fills the remaining gaps, implemented in the open-source BESSER platform and evaluated on ten applications.
- **In plain words**: Building software usually means either using low-code tools that generate reliable code from diagrams and models but can't express every requirement, or asking an AI coding agent to write everything, which is flexible but less predictable and costly in tokens. This paper proposes a middle path: the AI first turns the user's plain-language requirements into models, the parts those models can express are generated by fixed, repeatable tools, and the AI writes only the rest. In ten applications built this way, 68% of the code came from the deterministic generators, rising to 94% when the screens were also modeled.
- **Why it matters**: It addresses a practical trade-off between predictability and flexibility in AI-assisted software development, and the reported coverage figures suggest how much code can be made repeatable. The text does not say how the ten applications were chosen or how the approach compares with other tools, so its general value is uncertain.
- **Background needed**: - Low-code platform: a tool that builds software from visual models or configuration instead of hand-written code.
- Model / metamodel: a model is a structured description of an application; a metamodel defines the rules for what such descriptions may contain.
- Code generator: a fixed program that produces code from a model in the same way every time, so the output is predictable.
- LLM coding agent: an AI system that writes code from natural-language instructions; its output can vary between runs and consumes tokens (units of text processed, which cost money).
- Gap analysis: checking which requested features the available generators cannot produce.
- Traceability: linking each requirement to the code that implements it. · level: intermediate

<details><summary>Original abstract</summary>

Low-code platforms generate reliable code from models, but their modeling languages cannot express every requirement and require some technical expertise, whereas LLM-based coding agents can implement any requirement from natural language inputs at the cost of predictability and tokens. We present a workflow for hybrid agentic low-code development that generates deterministically everything the application models can express, and delegates only the remainder to a coding agent. An agent turns the user's requirements in natural language into reviewable models and a generation request, gap analysis matches this request against the capabilities of a library of generators, deterministic generation produces the baseline of the application, and the agent complements it with the functionality that the generators do not cover. To support gap analysis, we define a metamodel for generation requests that describes the requested components, capabilities and technology constraints in the same terms as the capabilities of the generators. We explore workflow extensions to accommodate change requests, with an incremental regeneration that preserves the code written by the agent, and with a loop that turns recurring agentic solutions into new generators. We implement the workflow in the open-source BESSER low-code platform, with traceability from the requirements to the code. In ten applications built with it, 68% of the application code was produced by deterministic generation, and up to 94% when the screens were also modeled.

</details>

## Systems and networking

### [6G NeXt - Joint Communication and Compute Mobile Network: Use Cases and Architecture](https://arxiv.org/abs/2612.28095)
*Sergiy Melnyk, Qiuheng Zhou, Hans D. Schotten et al.* · `cs.NI` · arXiv:2612.28095v1 · relevance 0.09

- **In one sentence**: A project overview proposing a joint communication-and-compute architecture for 6G mobile networks, where processing is split across the backbone from central cloud to base-station edge cloud, illustrated with Smart Drones and Holographic Communication use cases.
- **In plain words**: This paper describes an early research project, 6G NeXt, that is exploring how future mobile networks could also do computing work, not just carry data. Instead of sending every task to one distant data center, the idea is to spread processing across the network, from large central cloud facilities down to small computers at the base station. The authors test this idea against two demanding applications, drone control and holographic video calls, to shape an architecture for them.
- **Why it matters**: Sixth-generation (6G) networks are still being defined, so work that ties radio, network and computing together early may influence later design choices. The text describes a concept and planned use cases rather than measured results, so its practical impact is not yet shown.
- **Background needed**: - 6G: the successor to 5G mobile networks, still in the research and definition phase.
- Radio access network vs. backbone: the radio part connects phones or devices to towers; the backbone is the core network linking towers to data centers.
- Edge cloud: small computing facilities placed close to users, such as at a base station, to reduce delay.
- Split computing: dividing a computing task so parts run on different machines along the network path.
- Holographic communication: real-time transmission of 3D holographic images, which needs very low delay and high data rates.
- The text gives no quantitative results, so it should be read as a vision and architecture proposal. · level: intermediate

<details><summary>Original abstract</summary>

The research on the new generation mobile networks is currently in the phase of defining the key technologies to make 6G successful. Hereby, the research project 6G NeXt is aiming to provide a tight integration between the communication network, consisting of the radio access as well as backbone network, and processing facilities. By the concept of split computing, the processing facilities are distributed over the entire backbone network, from centralised cloud to the edge cloud at a base station. Based on two demanding use cases, Smart Drones and Holographic Communication, we investigate a joint communication and compute architecture that will make the application of tomorrow become reality.

</details>

### [Characterizing Communication in Distributed Large Language Model Inference](https://arxiv.org/abs/2612.27520)
*Jason Miller, Alex Lozano, Haoxiang Huang et al.* · `cs.NI` · arXiv:2612.27520v1 · relevance 0.08

- **In one sentence**: A measurement study of the GPU-to-GPU communication patterns (collective operations, point-to-point KV-cache copies) produced by aggregated and disaggregated distributed LLM inference on A100 and B200 GPUs, across several parallelization strategies.
- **In plain words**: Large AI models are often split across many graphics chips to answer user requests, and the chips must constantly pass data to one another. This paper measures how much and what kind of data moves between chips when large language models are served this way, since such traces are rarely public. The authors report that the prefill stage drives most of the data volume while decoding makes most of the coordination calls, and that changing how the model is split can multiply the number of calls with little extra data.
- **Why it matters**: As inference rather than training becomes the dominant AI workload, the network connecting GPUs may become a bottleneck, so these measurements can inform the design of networks and communication libraries. The text does not say how broadly the findings generalize beyond the models and hardware tested.
- **Background needed**: - LLM inference: generating text from a trained model, as opposed to training it.
- Prefill vs. decode: prefill processes the user's prompt in one pass; decode produces output tokens one at a time.
- Aggregated vs. disaggregated serving: aggregated runs both phases on the same GPUs; disaggregated runs them on separate GPU pools.
- Parallelism (tensor, pipeline, expert): ways of splitting a model across GPUs.
- Collective communication: group operations like all-reduce in which many GPUs exchange data together.
- KV cache: stored attention state for a prompt, which must be moved between GPUs in disaggregated serving.
- GPU types: NVIDIA A100 and B200 are data-center accelerators from different generations. · level: research-level

<details><summary>Original abstract</summary>

As the balance of artificial intelligence workloads shifts from training toward inference, understanding the communication demands of distributed model serving has become crucial. Large language models (LLMs) are commonly deployed across multi-GPU serving systems, where the model architecture and parallelization strategy determine the communication demand. However, distributed inference deployments are relatively recent and often proprietary, limiting access to communication traces and leaving their networking characteristics less understood. This paper characterizes the communication footprint of aggregated and disaggregated LLM inference across large models on NVIDIA A100 and B200 GPUs. We provide three key analyses: (i) how prefill dominates collective communication volume while decode generates most collective calls in disaggregated serving; (ii) how parallelization changes collective algorithm selection and can generate 2.28x as many calls with only 10.1% more bytes; and (iii) how KV-cache transfers exhibit a disproportionate number of copy operations relative to data volume, with Qwen3-235B transferring 33% fewer bytes than DeepSeek-V3 but issuing approximately 22x more copy operations. Our findings highlight the heterogeneous communication requirements of distributed serving and motivate phase- and parallelism-aware communication algorithms in future inference systems.

</details>

## Human-computer interaction

### [How is AI Relevant to My Future Career? Students' Perceptions of AI Capabilities, Limitations, Ethics, and Human-AI Collaboration Across Career Fields](https://arxiv.org/abs/2612.28477)
*Kexin Bella Yang, Chun Ki Chuang, Carolyn P. Rose et al.* · `cs.HC` · arXiv:2612.28477v1 · relevance 0.09

- **In one sentence**: A survey study of 399 U.S. grade 7-12 students, before and after a two-hour AI lesson, examines how they rate AI's relevance to seven career fields and how their written explanations differ by field.
- **In plain words**: This study asks how high school and middle school students think artificial intelligence will fit into their future jobs. Researchers surveyed 399 students at five U.S. schools before and after a two-hour lesson about AI. Overall, the students' ratings changed little, with the biggest drop in science, technology, engineering, and math, while their explanations showed different views of where AI should and should not play a role depending on the career.
- **Why it matters**: It offers a snapshot of how young people weigh what AI can do against what should stay human, which is relevant to designing AI literacy courses. The text does not show whether these views last beyond the lesson or affect actual career choices.
- **Background needed**: - AI literacy: understanding what AI systems can and cannot do, and their ethical limits.
- Pre/post survey design: students answer questions before and after an intervention to see whether views shift.
- Career fields in the study: Business, STEM, Healthcare, Arts, Trades, and public-facing fields, among seven in total.
- Open-ended explanations: students wrote reasons, which the authors analyzed alongside the ratings.
- The study covers only five U.S. schools, so findings may not generalize. · level: introductory

<details><summary>Original abstract</summary>

How do young people see artificial intelligence (AI) fitting into their future careers? We examined surveys from 399 students in grades 7-12 at five U.S. schools before and after a two-hour lesson about AI. Students rated AI's connection to seven career fields and explained its role in fields that interested them. Ratings changed little overall, with the largest decrease in science, technology, engineering, and mathematics. Students' explanations showed different views of AI's appropriate role across career fields. Students considering Business and STEM careers generally saw broad roles and few limitations for AI, while those considering Healthcare, Arts, Trades, and public-facing fields drew clearer boundaries around patient care, creative authorship, hands-on work, and decisions affecting people. Across fields, students considered both what AI could contribute and what work should remain human. These findings suggest that AI literacy education should support students in critically evaluating AI's relevance to their intended future careers.

</details>

### [Who Paid for It? Evaluating Reasoning Cost in AI-Mediated Visual Analytics](https://arxiv.org/abs/2612.27451)
*Aritra Dasgupta, Naga Datha Saikiran Battula* · `cs.HC` · arXiv:2612.27451v1 · relevance 0.09

- **In one sentence**: The paper proposes evaluating AI-mediated visual analytics by tracking who bears the cost of reasoning at each encode-decode handoff, classifying each reasoning element as transmitted, offloaded, misattributed, or evaporated, rather than judging the polish of the final artifact.
- **In plain words**: Charts, captions, and interaction logs from AI-assisted data analysis can look carefully reasoned even when the person did little of the thinking and mostly approved what the model produced. The paper argues that the finished output cannot reveal this, so it proposes following the thinking step by step to see who actually did the work at each stage, and notes that people asked about it often took part in the process themselves.
- **Why it matters**: As AI tools take a larger role in analysis for high-stakes decisions, a polished result may hide a failure of human judgment, so evaluation methods need to look beyond the output. The text is a conceptual framework and gives no empirical test, so its practical value is not yet shown.
- **Background needed**: - Visual analytics: using interactive charts and graphics to help people reason about data.
- Encode-decode handoffs: the points where a person's intent is turned into a chart or text (encoding) and where a reader turns that artifact back into understanding (decoding).
- Offloading: passing a mental task to a tool, such as an AI model.
- Misattribution: the tool did the work but the record credits the human.
- Evaporation: a conclusion appears in the output though no one actually reasoned it out.
- The paper is a position or framework piece; it reports no experiments, datasets, or numerical results. · level: intermediate

<details><summary>Original abstract</summary>

Visual analytics began with a cognitive ambition rather than a graphical one: it was defined as the science of analytical reasoning carried out through a principled combination of interactivity and visual representations of data. That ambition needs to be reoriented in the modern AI era. The goal of this paper is to recalibrate what analytical reasoning looks like in human-AI collaboration, because that recalibration is what tells us how to evaluate and design these systems: a chart, a caption, or an interaction log can look thoroughly reasoned while a person did little more than approve what a model produced, and the visible trace gives no sign of the difference. What it cannot show is who actually paid the cost of the reasoning. Instead of judging critical thinking by the coherence of the final artifact, we judge it by how the cost of reasoning is borne, passed on, or lost at each handoff. The handoffs are not chosen ad hoc; they are the encode-decode transitions, where intent becomes encoding, encoding becomes artifact, and artifact becomes interpretation. As it crosses a handoff, a reasoning element can sit in one of four states: transmitted, when the human bore the cost and the trace says so; offloaded, when the model bore it in the open; misattributed, when the model bore it, but the trace credits the human; and evaporated, when no one bore it, yet the artifact carries it anyway. Three of these four states can leave behind the same visible trace, so an evaluator who reads only the finished output cannot tell the reasoning an analyst genuinely did from the convincing appearance of reasoning that no one did. Asking the analyst does not rescue the judgment either: whoever is best placed to report on a handoff usually took part in it. In high-consequence settings, tracking who paid at each handoff is what turns a trace into a diagnosis of collaboration gone wrong.

</details>

## Information theory

### [Scott-Type Bounds for Approximate k-Uniform States](https://arxiv.org/abs/2612.27314)
*Yu Ning* · `quant-ph` · arXiv:2612.27314v1 · relevance 0.12

- **In one sentence**: The paper extends Scott-type bounds, which limit when k-uniform quantum states can exist, to approximate k-uniform states whose k-party reduced density matrices are only close to maximally mixed.
- **In plain words**: The paper looks at quantum systems made of many parts, where every small group of k parts looks completely random when you ignore the rest. Exact versions of such states may not exist for some sizes, and even when they do, they are hard to build in a lab, so researchers relax the requirement to "close enough." The authors show that a known existence limit (a Scott-type bound) can be extended to this relaxed version, meaning some approximate states are also ruled out for certain parameters.
- **Why it matters**: Knowing which parameters rule out even approximate versions of these states narrows where useful constructions can be sought. The text does not spell out specific applications, so any connection beyond quantum information theory is unclear from the text alone.
- **Background needed**: - Pure quantum state: a complete description of a closed quantum system, such as a set of qubits.
- Reduced density matrix: the description of a subset of parts after ignoring the rest.
- Maximally mixed state: the state of complete randomness, where all outcomes are equally likely.
- k-uniform state: a pure state in which every group of k parts is maximally mixed on its own.
- Scott-type bound: a mathematical limit on the parameters (number of parts, dimensions, k) for which such states can exist.
- Approximate k-uniform state: a relaxed version where the small-group descriptions only need to be close to maximally mixed. · level: research-level

<details><summary>Original abstract</summary>

A k-uniform state is a pure state whose k-party reduced density matrices are all equal to the maximally mixed state. k-uniform states are important objects in quantum information theory and have been thoroughly studied in the literature. However, k-uniform states may neither exist for certain parameters, nor be exactly realized in physical experiments even when they exist. These limitations motivated a relaxation of kuniform states, namely approximate k-uniform states, whose k-party reduced density matrices are all sufficiently close to the maximally mixed state. Yet, approximate k-uniform states may still not exist for certain parameters, even if they satisfy a relaxed condition. In this paper, we study the non-existence of approximate k-uniform states by extending the Scott-type bound for k-uniform states to approximate k-uniform states.

</details>

### [Feedback Capacity and Coding for Channels with Norm-Limited Deterministic Noise](https://arxiv.org/abs/2612.29259)
*Ariel Houri, Neri Merhav, Oron Sabag* · `cs.IT` · arXiv:2612.29259v1 · relevance 0.09

- **In one sentence**: The paper determines the feedback capacity of a real additive channel with deterministic, norm-bounded noise, shows that a broad class of linear feedback schemes falls short of it, and proposes a nonlinear Signed-SK scheme that reaches it.
- **In plain words**: The paper studies how fast a message can be sent over a noisy line when the sender can see what the receiver got, and the noise is not random but chosen by an adversary subject to a total power limit. The authors show that the best possible rate is half the log of one plus the ratio of signal power to noise limit, and that feedback helps only when the signal power is below the noise limit. They also show that a common family of linear feedback methods, including the classic Schalkwijk-Kailath scheme, cannot reach this best rate, and they give a simple modified scheme that does.
- **Why it matters**: The result clarifies exactly when feedback helps in a channel with adversarial rather than random noise, and it shows that a small nonlinear change to a classic scheme is enough to close the gap. Its relevance beyond coding theory is not addressed in the text, so any wider connection is uncertain.
- **Background needed**: - Channel: a path that carries signals from sender to receiver, here real-valued numbers.
- Capacity: the highest reliable rate, in bits per use, at which information can be sent.
- Feedback: the receiver's outputs are sent back so the sender can adapt later transmissions.
- Deterministic (adversarial) noise: noise that is not random but is chosen within a fixed power budget.
- Power constraint: a limit on the average squared size of the transmitted signal.
- Schalkwijk-Kailath (SK) scheme: a classic feedback coding method that refines the estimate of the message step by step.
- Hadamard matrix: a structured grid of plus and minus ones, used here to assign sign patterns.
- Logarithm in the rate formula: measures how many bits of information the signal-to-noise ratio supports. · level: research-level

<details><summary>Original abstract</summary>

We study a real additive channel with noiseless feedback and deterministic noise subject to a power constraint $V$. We show that its feedback capacity is $\frac{1}{2}\log(1+P/V)$, where $P$ is the input power constraint averaged over messages and maximized over admissible noise sequences. Thus, feedback increases the zero non-feedback capacity when $P < V$ and leaves it unchanged when $P \geq V$. We further show that a class of linear feedback coding schemes with sublinear embedding dimension, which includes the Schalkwijk-Kailath (SK) scheme, cannot achieve rates exceeding $\frac{1}{2}\log(\max \{1, P/V\})$ and thus cannot achieve the feedback capacity. Our main result is a simple capacity-achieving feedback coding scheme, termed Signed-SK. The messages are partitioned into bins and each bin is assigned a time-dependent sign sequence based on the Hadamard matrix. The channel input is the SK coding rule multiplied by the sign assigned to the transmitted message's bin at each time. Thus, a simple nonlinear modification of the SK scheme achieves the full feedback capacity, overcoming the rate limitation of linear schemes.

</details>

## High-energy theory and gravity

### [Structure constants in conformal field theories from entanglement bootstrap](https://arxiv.org/abs/2612.29315)
*Joydeep Naskar* · `hep-th` · arXiv:2612.29315v1 · relevance 0.22

- **In one sentence**: The paper estimates operator product expansion coefficients of 3D conformal field theories from a single critical ground state, using entanglement bootstrap to reconstruct the dilatation operator from modular Hamiltonians of spherical regions, and checks the results on fuzzy-sphere Ising, O(2) and O(3) Wilson-Fisher models.
- **In plain words**: Physicists describe critical systems, such as materials at a phase transition, by a set of numbers that say how their basic building blocks combine. This paper proposes a way to estimate those numbers using only the quantum ground state of one such system, rather than computing many excited states. The authors report that for three well-known 3D models, their estimates match those from the standard excited-state approach to within about one percent at the same size.
- **Why it matters**: It offers a route to extracting key critical-system data from a single ground state, which could help in numerical studies of quantum materials and lattice models. The text does not say how broadly the method applies beyond the three tested models, so its wider reach is uncertain.
- **Background needed**: - Conformal field theory (CFT): a quantum field theory describing systems at a critical point, where scale changes leave the physics looking the same.
- Operator product expansion (OPE) coefficients: numbers that describe how local operators fuse together; they are the "structure constants" in the title.
- Ground state: the lowest-energy quantum state of a system.
- Entanglement bootstrap: a program that builds up the properties of a quantum state from constraints on how its regions are entangled.
- Modular Hamiltonian: an operator that generates the reduced state of a region; for spherical regions it is tied to local physics.
- Dilatation operator: the generator of scale transformations, whose eigenstates correspond to energy levels in the CFT picture.
- Wilson-Fisher CFTs: standard critical models of magnetism (Ising, O(2), O(3)); the fuzzy sphere is a numerical lattice setup for studying them. · level: research-level

<details><summary>Original abstract</summary>

We show how to estimate operator product expansion (OPE) coefficients of a conformal field theory (CFT) from a single critical ground state. Using the entanglement bootstrap, we reconstruct the dilatation operator from the modular Hamiltonians of spherical caps and compute matrix elements of microscopic densities between its eigenstates. For the three-dimensional Ising, $O(2)$ and $O(3)$ Wilson--Fisher CFTs on the fuzzy sphere, the leading scalar and current estimates agree at the percent level with those obtained from Hamiltonian eigenstates at the same size.

</details>

### [Introduction to renormalization group methods in quantum gravity](https://arxiv.org/abs/2612.28868)
*Renata Ferrero* · `hep-th` · arXiv:2612.28868v1 · relevance 0.21

- **In one sentence**: Lecture notes introducing the functional renormalization group and the asymptotic safety program for quantum gravity, covering the non-Gaussian fixed point, the Einstein-Hilbert truncation, and its physical interpretation.
- **In plain words**: This is a set of lecture notes about an approach to making gravity consistent at the smallest scales, where the usual quantum rules break down. The approach asks whether gravity can be described by a special "fixed point" in a scale-dependent description, rather than by the simplest non-interacting theory. The notes explain the main tools, how they are applied to gravity, and what the resulting picture might mean physically.
- **Why it matters**: Quantum gravity is one of the central unsolved problems in fundamental physics, so a clear teaching overview of one major candidate approach is useful. The text does not report new results, and whether asymptotic safety is the right description of gravity remains open, so its connection to observation is uncertain.
- **Background needed**: - Quantum field theory: physical theories describe particles and forces as fields whose behavior depends on the energy or distance scale examined.
- Renormalization group: a method for tracking how a theory's effective couplings (strengths of interactions) change as one zooms in or out in scale.
- Fixed point: a scale at which the couplings stop changing; a "non-Gaussian" one is a nontrivial version that is not the simple free theory.
- Ultraviolet (UV) completion: a theory that stays well-defined at arbitrarily high energies or short distances.
- Einstein-Hilbert action: the standard classical formulation of general relativity, used here as a simplified approximation (truncation) of the full theory.
- Functional renormalization group: a practical exact flow equation used to approximate how the full set of couplings evolves. · level: research-level

<details><summary>Original abstract</summary>

These lecture notes introduce renormalization group methods in quantum gravity, with emphasis on asymptotic safety. Since the free theory cannot serve as the ultraviolet completion of a quantum field theory of the metric, Wilson's framework suggests an alternative: a non-Gaussian fixed point with finitely many relevant directions. We introduce the functional renormalization group, from the exact flow equation to its application to gravity in the Einstein-Hilbert truncation. In these lectures, we focus on the physical content of the fixed point: essential couplings, relational observables and self-consistent running geometries. Throughout, we highlight the underlying ideas, current developments and the relation to other approaches to quantum gravity.

</details>

## Statistical physics

### [Landau theory of regularized neural networks: critical exponents and initialization](https://arxiv.org/abs/2612.27377)
*Joydeep Chakravarty, Diksha Jain, Ioanna Kourkoulou et al.* · `cs.LG` · arXiv:2612.27377v1 · relevance 0.23

- **In one sentence**: The paper applies Landau mean-field theory to regularized neural networks, classifying the transition where trained weights drop to exactly zero by the regularizer's degree relative to network depth, and proposes a mean-field-based weight initialization.
- **In plain words**: The paper studies what happens when a neural network is trained with a penalty that pushes its weights toward zero. As the strength of that penalty increases past a threshold, many weights switch from non-zero to exactly zero, somewhat like a material changing phase. The authors use a standard physics tool, Landau theory, to sort these switches by type and to suggest a new way of setting the starting weights before training.
- **Why it matters**: It links ideas from statistical physics about phase transitions to machine learning practice, and the authors report that their initialization can sometimes speed up and improve training. The text does not give enough detail for me to judge how broadly these gains would hold.
- **Background needed**: - Regularization: an added penalty during training that discourages large or numerous weights, often producing sparse networks.
- Neural network weights: the adjustable numbers a network learns; "network depth" is the number of stacked layers.
- Phase transition: an abrupt qualitative change in a system as a control parameter crosses a threshold, such as water freezing.
- Landau theory: a physics framework that describes phase transitions via an energy-like function expanded in an order parameter; it predicts the order (continuous or abrupt) of the transition.
- Mean-field theory: an approximation that treats each component as feeling only an average effect of the others.
- Critical exponents: numbers describing how quantities scale near a transition point.
- Weight initialization: choosing the starting values of weights before training begins. · level: research-level

<details><summary>Original abstract</summary>

The weights of a trained neural network can go from non-zero values to zero as the strength of the regularization is varied beyond a critical threshold. This phase transition can be classified using Landau theory, with the order of the phase transition depending on the degree of the regularizer relative to the network depth. Continuous phase transitions occur when the degree of the regularizer equals depth, and related scaling exponents can be derived using mean-field theory and confirmed experimentally. This mean-field theory provides a novel approach to weight initialization, in some cases leading to faster and more effective training.

</details>

### [Hysteretic dynamics of nonlinear learning in neural networks](https://arxiv.org/abs/2612.27349)
*Omri Lesser, Asadullah Bhuiyan, Debanjan Chowdhury* · `cond-mat.dis-nn` · arXiv:2612.27349v1 · relevance 0.19

- **In one sentence**: Numerical and theoretical study of neural network training when the activation function is only perturbatively nonlinear, showing a threshold in the nonlinearity strength and hysteresis under up-and-down sweeps of that strength.
- **In plain words**: This paper studies how a neural network learns when its neurons respond almost linearly, with only a small amount of bending controlled by a parameter p. The authors find that the nonlinear parts of the solution are learned much more slowly than the linear parts, so the training loss stays near the purely linear baseline until p reaches a finite threshold. When they slowly raise and then lower p, the network ends up in different states, a pattern called hysteresis.
- **Why it matters**: The setting is a controlled, solvable limit of neural network learning, which may help theorists analyze learning and memory effects that are hard to study in full generality. The text does not claim direct applications, so the broader significance is uncertain.
- **Background needed**: - Neural network: a function built from layers of simple units, trained by adjusting weights to reduce a loss (error) measure.
- Activation function: the nonlinear rule each unit uses to transform its input; linear means no bending.
- Perturbative: treated as a small deviation from a simpler, solvable case (here, p near zero).
- Training loss: a number measuring how wrong the network currently is; learning means driving it down.
- Hysteresis: the system's state depends on its history, so sweeping a parameter up and down gives different outcomes.
- Loss landscape minima: low points of the loss surface; the authors show the hysteresis is not explained by multiple minima. · level: research-level

<details><summary>Original abstract</summary>

Neural networks with nonlinear activation functions can approximate any continuous function to arbitrary accuracy if made wide enough. But what happens if the activation function is perturbatively close to being linear? Through numerical experiments and theoretical analysis, we investigate learning in such a setting, where the nonlinearity of the activation is controlled by a small parameter $p$. We find that nonlinear features are learned parametrically slower in $p$ than linear ones, leading to a threshold phenomenon: for a fixed training time, the loss remains close to its linear baseline until $p$ crosses a finite value $p_{*}$. We demonstrate this across different tasks and activation functions, and derive an effective description for the origin of the different rates in solvable limits. We also observe hysteresis during up and down sweeps of $p$; the networks end up in different states after the respective sweeps. We show that this coexistence is not controlled by multiple minima in the loss function. Our results provide a controlled handle on the theory of learning around a solvable limit, and pave the way for further analysis of learning and memory effects in neural networks.

</details>

## Condensed matter

### [Light-induced manipulation of oxygen hybridization in cuprates](https://arxiv.org/abs/2612.27740)
*A. Roll, L. Wang, X. Luo et al.* · `cond-mat.str-el` · arXiv:2612.27740v1 · relevance 0.14

- **In one sentence**: Time-resolved oxygen K-edge resonant inelastic x-ray scattering on La(2-x)Sr(x)CuO4 shows that femtosecond optical excitation transiently increases the copper-oxygen charge-transfer energy, the opposite of the change caused by chemical hole doping, with simulations based on a three-band Hubbard model and Floquet theory pointing to optical dressing.
- **In plain words**: This paper asks whether a brief laser pulse can change the energy balance between copper and oxygen electrons inside a high-temperature superconductor, a material class where these electrons strongly interact. The authors used a very fast x-ray probe to follow the electrons over time after a femtosecond laser flash. They report that the flash pushes the copper-oxygen energy scale up, which is the reverse of what adding holes through chemical doping does, and that this effect grows with doping.
- **Why it matters**: Light-based control of material properties is an active goal, and this work extends the idea of optically reshaping electronic bands from weakly to strongly correlated materials. The text does not show how far the effect could be exploited in devices or in controlling superconductivity, so any such connection is speculative.
- **Background needed**: - Cuprates: copper-oxide materials; La(2-x)Sr(x)CuO4 is a model example, where x sets how many charge carriers (holes) are added.
- Charge-transfer energy: the energy needed to move an electron between copper and oxygen orbitals; it helps set low-energy magnetic and electronic behavior.
- Resonant inelastic x-ray scattering (RIXS): an x-ray technique that measures energy lost by scattered photons, revealing electronic excitations; time-resolved means repeated after a laser pulse.
- Plasmon: a collective oscillation of electron density.
- Hubbard model: a standard simplified model of strongly interacting electrons; three-band version includes copper and two oxygen orbitals.
- Floquet theory: a framework describing systems under periodic driving, such as light, by effective modified energies ("dressing").
- Femtosecond: one quadrillionth of a second. · level: research-level

<details><summary>Original abstract</summary>

Optical dressing is well established as a means of controlling electronic bands in weakly correlated materials, but how it modifies local orbital energies in strongly correlated systems remains unresolved. In cuprates, the interplay between copper and oxygen states governs the low-energy electronic and magnetic properties and can be probed through charge-transfer transitions between these orbitals. Here we use time-resolved resonant inelastic x-ray scattering at the oxygen $K$-edge to track these transitions in La$_{2-x}$Sr$_x$CuO$_4$ across superconducting and overdoped metallic regimes. Femtosecond photoexcitation promptly increases the charge-transfer energy scale, opposite to its decrease under equilibrium hole doping. This transient increase grows with hole doping, while the low-energy plasmon softens and broadens. Many-body simulations of a three-band Hubbard model reproduce the charge-transfer hardening, and Floquet theory supports optical dressing as the leading mechanism in the simulated response. Our results identify the manipulation of metal-ligand energies as a key route for extending optical Hamiltonian engineering to strongly correlated electronic states.

</details>

### [Exchange couplings of honeycomb Kitaev candidates from first principles: the role of the bridge angle](https://arxiv.org/abs/2612.28161)
*Nicolas Tancogne-Dejean, Paulo R. Pires, Miguel A. L. Marques et al.* · `cond-mat.mtrl-sci` · arXiv:2612.28161v1 · relevance 0.12

- **In one sentence**: First-principles study of exchange couplings in 55 honeycomb and hyperhoneycomb Ir4+, Rh4+, Ru3+ and Co2+ compounds near the convex hull, focusing on how the metal-ligand-metal bridge angle controls the sign of the off-diagonal coupling Γ and the Kitaev fraction.
- **In plain words**: This paper looks for materials that could host a quantum spin liquid, a state where magnetic moments stay disordered even at low temperature. The authors computed the magnetic interactions in 55 candidate compounds using electronic-structure calculations and small-cluster numerical solutions. They found that the angle of the bond linking neighbouring metal atoms through an oxygen or chlorine bridge decides the sign of one key interaction, and they propose a hypothetical rhodium compound, Na3Li(RhO3)2, as a more promising candidate than the known material α-RuCl3.
- **Why it matters**: Materials of this kind are the main route to testing the Kitaev model, an exactly solvable model of a spin liquid, so a design rule linking bond angle to the interaction sign is useful for choosing what to synthesize. The rhodate is only computed and has not been made, so its predicted advantages are unverified, and the results depend on the modelling choices of the calculations.
- **Background needed**: - Spins: tiny quantum magnetic moments on atoms; in these materials each site carries effective spin 1/2 (jeff = 1/2).
- Honeycomb lattice: a hexagonal, bee-honeycomb-like arrangement of magnetic sites.
- Kitaev model: a spin model with bond-dependent Ising couplings K; it can host an exotic spin liquid with no magnetic order.
- Exchange couplings (K, Γ, Heisenberg J): the energy terms describing how neighbouring spins interact; Γ is an off-diagonal term.
- Competing order: other couplings often drive these real materials into magnetic order, which is the problem the paper addresses.
- Density-functional theory and Wannier models: computational methods that estimate electron behaviour and reduce it to effective tight-binding parameters.
- Exact diagonalization: solving the quantum problem exactly for small clusters of spins.
- Convex hull (Alexandria database): a stability criterion; compounds on or near it are predicted to be thermodynamically stable or nearly so.
- Mott insulator: a material that is an insulator because electron-electron repulsion, not band filling, localizes electrons. · level: research-level

<details><summary>Original abstract</summary>

In the Kitaev model, bond-dependent Ising couplings between spins 1/2 on a honeycomb lattice lead to a quantum spin liquid. Up to now, every candidate material studied in this context orders magnetically, because other exchange couplings compete with the Kitaev coupling K. We computed the exchange couplings of 55 honeycomb and hyperhoneycomb compounds of Ir4+ , Rh4+ , Ru3+ and Co2+ that lie on or close to the convex hull of the Alexandria database. We used Wannier models of density-functional calculations and exact diagonalization of small clusters to compute the effective electronic parameters of these materials. In the d5 compounds, we found that the off-diagonal coupling {\Gamma} is positive when the metal-ligand-metal bridge angle is small, and negative when it is larger than about 98{\deg}. The sign change comes from the hopping between the xy orbitals of neighbouring ions, which changes sign near 97{\deg}. Incorporating lithium in the honeycomb layer of Na2 IrO3 and Na2 RhO3 closes the bridge angle by about 2{\deg} and brings {\Gamma} close to zero. The resulting rhodate Na3 Li(RhO3)2 , which lies on the convex hull but has not yet been synthesized, is a Mott insulator with jeff = 1/2 moments. Exchanging its Li and Na costs 0.55 eV per pair, and the antisites that form at equilibrium change the couplings little. The Kitaev fraction of Na3Li(RhO3)2 , the share of K in the couplings, is 0.84 with six-site clusters, against 0.55 for {\alpha}-RuCl3 in its measured structure. Exact diagonalization on 24 sites gives both compounds a zigzag ground state, but Na3 Li(RhO3)2 has a considerably more robust spin liquid phase. Finally, in the edge-sharing cobaltates the exchange through the ligands makes the Heisenberg coupling ferromagnetic and larger than K.

</details>

## Particle physics

### [Neutrino masses from inelastic dark matter in light of LZ](https://arxiv.org/abs/2612.27388)
*David McKeen, John N. Ng, Douglas Tuckler et al.* · `hep-ph` · arXiv:2612.27388v1 · relevance 0.24

- **In one sentence**: A proposed inelastic dark matter model, with a spontaneously broken U(1)_D gauge symmetry and softly broken lepton number, links the dark matter mass splitting to the light neutrino mass scale at loop level and is tested against the LZ experiment's high-energy event.
- **In plain words**: The paper responds to a recent high-energy event seen by the LZ dark matter detector, which is a large underground experiment looking for dark matter particles hitting atomic nuclei. The authors build a theory in which dark matter can change into a slightly heavier partner state when it scatters, and in which the size of that mass difference is tied to the tiny masses of neutrinos. They report that explaining both the neutrino masses and the LZ event favours dark matter below about 500 GeV, a dark photon above about 10 GeV, and a mixing strength above 10^-3, and that a two-Higgs version of the model can also fit terrestrial dark photon searches and limits from neutrinos produced by dark matter annihilating in the Sun.
- **Why it matters**: Neutrino masses are known to be tiny but their origin is unexplained, so a model that might connect them to dark matter is of interest if it survives experimental tests. Whether the LZ event is a real signal rather than a fluctuation is not settled by this text, so the link should be treated as a model-building proposal.
- **Background needed**: - Dark matter: invisible matter that makes up most of the mass of galaxies; detected only through its gravity or rare interactions.
- Inelastic dark matter: a version where an incoming dark matter particle scatters by switching to a slightly heavier partner state, which can make certain detector signals easier to explain.
- Neutrinos: nearly massless particles; their tiny masses are not explained by the Standard Model and usually need new physics.
- Gauge symmetry U(1)_D and dark photon: a hidden force carrier, analogous to the photon, that only dark-sector particles feel directly, with a kinetic mixing that lets it couple weakly to ordinary matter.
- Lepton number: a conserved quantity counting leptons (electrons, neutrinos and relatives); here it is only softly broken, meaning weakly violated.
- Loop level: the effect arises from quantum virtual processes, which naturally produce small masses.
- Two-Higgs model: an extension with two Higgs-type scalar fields.
- LZ: the LUX-ZEPLIN xenon detector experiment. · level: research-level

<details><summary>Original abstract</summary>

We build an inelastic dark matter model that can explain the recent high-energy event seen at the LZ experiment where the dark matter mass splitting is connected at the loop level to the light neutrino mass scale. This involves a spontaneously broken gauged U(1)$_D$ and softly broken global lepton number. Inelastic dark matter scattering is realized through kinetic mixing of the U(1)$_D$ gauge boson with the photon. Explaining the observed scale of neutrino masses and the LZ scattering rate favours dark matter masses below about $500~{\rm GeV}$ and dark photon masses above about $10~{\rm GeV}$ with a kinetic mixing angle above $10^{-3}$. A two-Higgs U(1)$_D$ model allows this to be compatible with terrestrial dark photon searches and strong constraints on neutrinos from dark matter annihilation in the sun.

</details>

### [Dark Matter from a Second-Order Phase Transition](https://arxiv.org/abs/2612.27342)
*Edward W. Kolb, Gio Leone, Sarunas Verner* · `hep-ph` · arXiv:2612.27342v1 · relevance 0.21

- **In one sentence**: A proposed production mechanism in which a dark matter scalar acquires a mass linearly switched on by a second-order thermal phase transition of another scalar, producing particles non-adiabatically with Airy-equation mode functions and a yield set by k_*^3 = 2 m_χ^2 H_c.
- **In plain words**: The paper asks how dark matter could be made in the early universe when a hidden field changes its state as the universe cools. The dark matter particle's mass comes from its coupling to that field, and when the field smoothly settles into its new equilibrium, the mass switches on in a way that creates particles. The authors report that, in their numerical evolution starting from a small displacement that survives reheating, this process reproduces the observed dark matter abundance, with nearly 90% made during the field's first roll.
- **Why it matters**: It offers an alternative route to dark matter production tied to a cosmological phase transition, rather than to particle decays or thermal freeze-out. The text gives only an illustrative example (T_c near 10^12 GeV giving m_χ near 10^8 GeV) and a single headline abundance match, so how broadly the mechanism applies is not established here.
- **Background needed**: - Dark matter: unseen matter that makes up most of the universe's mass; its abundance is measured from cosmology.
- Scalar field: a field with no spin-like direction, whose value can vary in space and time; a particle is a quantum of such a field.
- Phase transition: a change in the state of matter (like water freezing) driven by temperature; a second-order transition changes smoothly rather than with a sudden jump.
- Critical temperature T_c: the temperature at which the transition happens.
- Hubble rate H: how fast the universe is expanding; H_c is its value at T_c.
- Non-adiabatic: changing too quickly for a system to stay in its lowest-energy state, so particles get created.
- Airy equation: a standard differential equation whose solutions describe the mode functions here.
- Reheating: the period after inflation when the universe is reheated to a hot state. · level: research-level

<details><summary>Original abstract</summary>

A stable dark matter scalar $\chi$ can obtain a mass from its coupling to a scalar field $\phi$ that undergoes a second-order thermal phase transition. If $\phi$ tracks its equilibrium minimum through the transition, the condensate contribution to the squared mass of $\chi$ switches on linearly at the critical temperature $T_c$, creating $\chi$ particles through non-adiabatic mass generation. The $\chi$ modes obey the Airy equation, and the yield is set by the momentum scale $k_*^3 = 2m_\chi^2H_c$, with $H_c$ the Hubble rate at $T_c$. For example, if $T_c\sim10^{12}\,\mathrm{GeV}$, this would account for dark matter with $m_\chi \sim 10^{8}\,\mathrm{GeV}$. Evolving $\phi$ numerically from a small displacement that survives reheating, we reproduce the observed dark matter abundance, with nearly $90\%$ produced in the first roll of $\phi$.

</details>

## Nuclear physics

### [Simulation of $^6$Be, $^8$He and $^{18}$O in Noisy Digital Quantum Hardware](https://arxiv.org/abs/2612.27411)
*Arnau Mor\'on, Emanuele Costa, Joan Ainaud-Fondevila et al.* · `nucl-th` · arXiv:2612.27411v1 · relevance 0.09

- **In one sentence**: The paper runs ADAPT variational quantum eigensolver shell-model calculations with a pair encoding for 6Be, 8He and 18O on an IonQ trapped-ion processor and a Qmio superconducting processor, with readout-error and basis-averaging mitigation on the latter.
- **In plain words**: Physicists want to use quantum computers to calculate how the particles inside atomic nuclei are arranged and what energy they have. This paper tries that for three nuclei, using a compact way of storing the particles that needs half as many quantum bits. The energy estimates for 6Be came out within 0.5% of the exact value, while 8He and 18O were off by 5.6% and 3.3%.
- **Why it matters**: It shows what accuracy current noisy quantum hardware can reach for real nuclear structure problems, and that hardware noise rather than sampling randomness is the main limit. The text does not claim a practical advantage over classical methods, and its broader significance beyond these test cases is unclear from the summary alone.
- **Background needed**: - Nuclear shell model: a standard way to describe nuclei by placing protons and neutrons in energy levels (orbitals) and computing the lowest energy state.
- Qubit: the basic unit of quantum information; quantum computers store and process information in qubits.
- Variational quantum eigensolver (VQE): a hybrid method where a quantum computer prepares a trial state and a classical optimizer adjusts it to lower the energy.
- ADAPT-VQE: a version that builds the circuit step by step, adding one operator at a time.
- Pair encoding: storing particle pairs so fewer qubits are needed.
- Noise and error mitigation: hardware errors corrupt results; mitigation techniques partly correct measured data after the fact.
- Relative error: the difference from the exact answer, divided by that exact answer. · level: research-level

<details><summary>Original abstract</summary>

Simulating nuclear structure on current quantum hardware requires shallow circuits and careful treatment of noise. We perform nuclear shell model simulations for nuclei with only protons or neutrons in the valence space using a pair encoding, which halves the number of qubits needed and greatly simplifies the representation of two-nucleon interactions. We use the ADAPT variational quantum eigensolver algorithm and run our simulations at the IonQ Forte trapped-ion and the Qmio superconducting processors. For the latter, we implement readout-error and basis averaging error mitigation techniques. We prepare the ground state with the greedy gradient-free approach, and measure the energy with a single computational-basis measurement plus a sign measurement in a rotated basis. In both platforms, our results for the ground-state energy of 6Be show a relative error of less than 0.5% with respect to the exact result. For 8He and 18O we reach relative errors of 5.6% and 3.3%, respectively. Overall, we find that hardware noise, rather than shot noise, limits the accuracy. The main errors we experience modify the orbitals occupied by the nucleon pairs, do not conserve nucleon number, and flip the sign of some energy contributions.

</details>

### [Exact resistive electromagnetic fields on a Bjorken background: general solution, late-time attractor, and field-driven longitudinal acceleration in quark-gluon plasma](https://arxiv.org/abs/2612.28546)
*M. Haddadi Moghaddam* · `nucl-th` · arXiv:2612.28546v1 · relevance 0.09

- **In one sentence**: The paper gives an exact solution of resistive Maxwell equations for transverse electromagnetic fields on a Bjorken-expanding background, identifies a late-time attractor, and estimates the field-driven longitudinal acceleration and its effect on Lambda-hyperon polarization splitting in heavy-ion collisions.
- **In plain words**: The paper concerns the electromagnetic fields that exist briefly in the hot, expanding blob of quark-gluon plasma made in heavy-ion collisions. The authors write down the general exact solution for how these fields evolve as the plasma expands, and they find that at late times the fields settle into a fixed pattern. They then estimate how the fields push the plasma along the beam direction and how this could shift the polarization of Lambda particles, finding small effects that they say are compatible with STAR measurements at some freeze-out times.
- **Why it matters**: Electromagnetic fields in collisions are used to interpret measured particle polarization and directed flow, so an exact solution gives a checkable reference for such models. The text does not establish how central this is to the wider field, and the reported effects are small, with the authors' own comparison to STAR data at only 1.6 to 2.5 sigma in one case.
- **Background needed**: - Quark-gluon plasma: a very hot state of matter created briefly in high-energy nuclear collisions (RHIC, LHC).
- Bjorken expansion: a simple model where the plasma expands mainly along the beam direction, described by proper time tau and spacetime rapidity eta.
- Rapidity: a measure of speed along the beam axis; Y is particle rapidity and eta is the fluid position.
- Maxwell equations: the classical equations governing electric and magnetic fields; "resistive" means the plasma conducts and dissipates current.
- Lambda polarization splitting: a measured difference in spin alignment between Lambda and anti-Lambda hyperons, used as a probe of vorticity and fields.
- Directed flow: the sideways push of particles in a collision, measured as a function of rapidity.
- Attractor: a state the solution approaches regardless of initial conditions at late times.
- Freeze-out: the moment particles stop interacting and their final momenta are set. · level: research-level

<details><summary>Original abstract</summary>

We present the general exact solution of the resistive Maxwell equations for transverse electromagnetic fields on a fixed Bjorken background, for arbitrary initial rapidity profiles (the fluid response is treated to linear order). Each mode is a combination of Kummer functions of $\sigma\tau$, with coefficients from a closed-form Wronskian. At late times the solution approaches the attractor $b_y=c_\infty(\eta)/\tau$, $e_x=-c_\infty'(\eta)/(\sigma\tau^2)$, with $c_\infty(\eta)$ given by Gamma-function ratios of the initial data, reached only for $\tau\gg1/\sigma\approx43$ fm, beyond the plasma lifetime. The solution extends and generalizes the separable accelerating-expansion solution of arXiv:2002.09752, whose Maxwell part is this attractor, and the integer-mode solutions of arXiv:1911.05455; it also extends to $\sigma\propto\tau^{-a}$ ($a<1$). Coupling the exact fields to the linearized fluid, we isolate the field-driven longitudinal acceleration. For realistic initial fields at RHIC and LHC we find $|Y-\eta|\le2.3\times10^{-5}$ and $\lambda-1=(3.8$-$5.3)\times10^{-6}$ at $\tau=1$ fm, $\eta=1$; a nonlinear Cauchy evolution shows that the large acceleration of the separable solution is carried by its initial longitudinal flow. At RHIC freeze-out the midrapidity $\bar\Lambda$-$\Lambda$ polarization splitting is 0.01-0.03% for $\tau_{fo}=5$-10 fm, compatible with STAR, and 0.12% at 2.5 fm, 1.6-2.5$\sigma$ above the STAR value. The charge-odd directed-flow slope has the sign observed by STAR in peripheral collisions. For $\tau_{fo}=5$-10 fm the splitting grows by a factor of 3-5 between $y=0$ and 3, whereas the separable profile gives a nearly flat splitting: a testable signature.

</details>

## Quantum information and computing

### [Interactive Quantum Machine Learning with Recurrence-Regulated Entanglement](https://arxiv.org/abs/2612.27779)
*Tailong Xiao, Xiaoyang Deng, Jingkun Liu et al.* · `quant-ph` · arXiv:2612.27779v1 · relevance 0.23

- **In one sentence**: The paper proposes coupling recurrent neural networks with parameterized quantum circuits, so that a classical recurrent network generates the circuit parameters layer by layer, and reports two diagnostics (adjacent-layer parameter correlation and half-chain entanglement entropy) as evidence of regulated entanglement growth and better trainability.</one_liner>
<parameter name="plain">Quantum machine learning uses quantum circuits as learning models, but these circuits can be hard to train and their entanglement can grow out of control. This paper uses a classical recurrent neural network, which processes data in sequence, to set the adjustable settings of consecutive quantum circuit layers. The authors report that this setup keeps adjacent layers' settings strongly correlated and makes entanglement grow in a regulated rather than saturated way, and they describe tests on forecasting, sequence translation, and estimating a quantum ground state.
- **Why it matters**: It targets two known obstacles to scaling quantum machine learning, barren plateaus (flat training landscapes) and high training cost, which matters if such hybrid models are to be useful. The text does not show how far the approach scales or how it compares with existing methods, so its practical significance is still unclear.</why>
<parameter name="background">- Parameterized quantum circuit: a quantum circuit with tunable angles that act like adjustable weights in a model.
- Barren plateau: a region where the training signal becomes almost flat, so optimization stalls.
- Entanglement: a quantum correlation between parts of a system; entropy across a cut (here, half the chain) is a standard measure of how much.
- Recurrent neural network: a classical network that processes inputs one step at a time while carrying a memory forward.
- Ground-state estimation: finding the lowest-energy state of a quantum system.
- Hybrid learning: combining classical and quantum computation in one model.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Quantum machine learning offers a route to learning models that exploit quantum superposition and entanglement, but its practical scalability is hindered by barren plateaus, limited coherence times, and the high training cost of parameterized quantum circuits. Here we introduce an interactive quantum machine learning framework that couples recurrent neural networks with parameterized quantum circuits through data encoding, circuit control, and objective design. Multimodal classical inputs are serialized and processed by recurrent networks to generate latent control variables, which are then mapped to the parameters of consecutive quantum layers. This recurrent control transfers temporal memory correlations into the quantum circuit and regulates entanglement growth without imposing a predefined control rule. We quantify this mechanism using two physical diagnostics: the adjacent-layer parameter correlation approaches unity under recurrent control, while the half-chain entanglement entropy grows in a regulated rather than saturated manner. The framework supports both classical data and quantum-state inputs, and we demonstrate its applicability to nonlinear forecasting, sequence-to-sequence translation, and quantum groundstate estimation. These results establish recurrent quantum control as a trainability-aware route to programmable quantum feature maps for hybrid learning.

</details>

### [Photonic cluster states across time and frequency](https://arxiv.org/abs/2612.29116)
*\'Emilie Gillet, Bastien Oriot, Ra\'ul Leonardo Rinc\'on Celis et al.* · `quant-ph` · arXiv:2612.29116v1 · relevance 0.17

- **In one sentence**: The paper reports the first experimental generation of a time-frequency multiplexed continuous-variable cluster state from a spectrally multimode squeezed-light source at 100 MHz, with squeezed nullifiers observed in six spectral supermodes and tomography across 30 time-frequency modes.
- **In plain words**: Researchers built a quantum light resource in which many pulses of laser light, and many colours (frequency bands) within them, are linked together so they share entanglement. They checked the resulting state by measuring it across 30 time-and-colour slots. They also showed, in computer simulations only, how the stored light could help forecast a time series without electronic feedback.
- **Why it matters**: Multiplexing many modes of light is a route toward scaling photonic quantum computers and quantum machine learning hardware. The simulated forecasting result is a proposal based on the measured resource, not a demonstrated machine-learning task, so its practical reach is still uncertain.
- **Background needed**: - Photonic quantum computing encodes information in properties of light, such as pulses and frequencies.
- Entanglement: a correlation between systems that quantum methods exploit; here it is shared across many light modes.
- Continuous-variable cluster state: a large entangled state of light used as a template for measurement-based quantum computing, where computation is done by measuring modes in sequence.
- Squeezed light: light whose noise is reduced in one property at the cost of increasing it in another; "squeezed nullifiers" are the measured signatures of the entanglement.
- Time-frequency multiplexing: packing many independent modes into different pulse arrival times (time bins) and different colours (spectral supermodes).
- Quantum state tomography: reconstructing the full quantum state from many measurements.
- Quantum reservoir computing: a machine-learning approach that uses a physical system's memory and nonlinear dynamics to process time series. · level: research-level

<details><summary>Original abstract</summary>

Multiplexing across the degrees of freedom of light provides a powerful route towards scalable photonic quantum technologies. Beyond increasing the number of accessible quantum modes, combining different degrees of freedom can provide complementary functionalities for quantum computing and quantum machine learning. While experimental implementations have so far predominantly relied on either temporal or spectral multiplexing, their combination enables the generation of large-scale cluster states for measurement-based quantum computing and naturally accommodates the multidimensional input encoding and temporal memory required by quantum reservoir computing. Here, we report the first experimental generation of a time-frequency multiplexed continuous-variable cluster state by entangling successive pulses from a spectrally multimode squeezed-light source at telecommunication wavelengths operating at a repetition rate of 100 MHz. We observe squeezed nullifiers in six independently addressable spectral supermodes and perform quantum state tomography jointly across 30 time-frequency modes using a physically constrained expectation-maximization algorithm. We derive a protocol for quantum state teleportation across frequency modes and time bins, and demonstrate through numerical simulations based on the experimentally characterized resource how intrinsic optical memory can be exploited for nonlinear time series forecasting without electronic feedback. Our results establish time-frequency multiplexing as a versatile architecture for photonic quantum computing and quantum machine learning.

</details>

## Optics and atomic physics

### [From disorder endured to disorder harnessed: the transmission matrix for imaging, quantum optics and computing in complex media](https://arxiv.org/abs/2612.28721)
*Sylvain Gigan* · `physics.optics` · arXiv:2612.28721v1 · relevance 0.18

- **In one sentence**: A review of the transmission matrix approach to light propagation through scattering media, revisiting its mesoscopic-physics roots and surveying its uses in imaging, quantum optics, optical computing and biophysics.
- **In plain words**: Light passing through something cloudy, like frosted glass or biological tissue, gets scrambled, so the image is lost. This review looks at a way of measuring how a scattering material transforms light, first reported in 2010, and describes how that one measurement can be used in several different ways. It covers examples from microscopy of living tissue to quantum optics and light-based computing, and ends with the approach's limitations and open challenges.
- **Why it matters**: Turning scattering, which normally blocks imaging, into something that can be measured and used is a useful idea for imaging through tissue and for optical computing. The text is a review, so it reports the field's progress rather than new experimental results, and its claims about future impact are not something the excerpt itself establishes.
- **Background needed**: - Scattering: light bouncing randomly off particles or tissue, which blurs or hides images.
- Transmission matrix: a table of numbers that records how each input light pattern comes out on the other side of a scattering material.
- Mesoscopic physics: the study of systems that are between microscopic (single atoms) and large-scale (everyday objects), where wave interference still matters.
- Quantum optics: the study of light at the level of single photons and their correlations.
- Optical computing: performing calculations with light rather than electronic circuits. · level: research-level

<details><summary>Original abstract</summary>

The propagation of waves in complex media, and of optical waves in particular, is a very active field of research. In this article, we revisit the measurement of the transmission matrix of light through a scattering medium, introduced in 2010, which laid the foundation for our group's work. Starting from its roots in mesoscopic physics, we show how a single object, the transmission matrix, can be read in three complementary ways, and we review the applications it has found across a range of fields, from biological imaging to quantum optics, and from optical computing to biophysics. We conclude with some reflections on the limitations of the approach and the challenges ahead.

</details>

### [Methods in Theoretical Quantum Optics](https://arxiv.org/abs/2612.27915)
*Andrea Aiello* · `quant-ph` · arXiv:2612.27915v1 · relevance 0.13

- **In one sentence**: Lecture notes from a graduate course that collect the operator-algebra and phase-space mathematics used in theoretical quantum optics, including three compared methods for disentangling operator exponentials, Wigner and Glauber-Sudarshan quasi-probability functions, and POVMs with Naimark's theorem.
- **In plain words**: These notes are a teaching guide to the mathematical toolkit that physicists use to describe light at the quantum level. They work through the rules for handling quantum operators (the mathematical objects that stand for measurements), explain how quantum measurements differ from classical random outcomes, and describe ways of drawing quantum states as quasi-probability pictures in phase space. Each chapter ends with worked exercises, 116 in total.</plain>
<parameter name="why">The text is a methods reference rather than a report of new findings, so its value is as a self-contained derivation source for students and researchers. The text does not claim new results, and its connections beyond quantum optics are not discussed.</why>
<parameter name="background">- Quantum harmonic oscillator: a model of a system with evenly spaced energy levels, used to describe a light mode.
- Operators and commutators: in quantum mechanics, the order in which you apply two operations can change the result.
- Quasi-probability distribution: a function like a probability over position and momentum that can go slightly negative, so it is not a true probability.
- Coherent states: the most classical-like states of light, such as the output of an ideal laser.
- Spectral theorem and POVMs: the general rules for how quantum measurements produce outcome probabilities.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

These lecture notes, based on a graduate course given at the University of Erlangen-Nuremberg, present the mathematical methods that theoretical quantum optics uses every day, with complete derivations. After the quantum harmonic oscillator and the quantization of the electromagnetic field, the notes develop the algebra of bosonic operators: functions of operators, normal and antinormal ordering, and the disentangling of operator exponentials. The disentangling problem is solved by three independent methods, compared side by side: differential equations for the coefficients, faithful two-dimensional representations of SU(2) and SU(1,1), and the technique of integration within an ordered product (IWOP) introduced by Fan Hong-yi, which is rarely covered in standard textbooks. A theorem on the normal ordering of products of exponentials gives the normally ordered vacuum projector, which yields an independent derivation of the position eigenstates. Quantum observables are compared with classical random variables through the spectral theorem in Dirac notation, which leads to quasi-probability distributions for incompatible observables. The phase-space part treats the Wigner function as a Liouville representation built on the Weyl operators, coherent states and their Bargmann representation, the reconstruction of an operator from its diagonal coherent-state matrix elements, and the Glauber-Sudarshan P function. The notes close with functional derivatives, the quantum beam splitter, and positive operator-valued measures with Naimark's theorem. Three appendices summarize linear spaces, probability and commutator identities. Every lecture and appendix ends with exercises with complete solutions, 116 in all.

</details>

## Fluids and plasma

### [Gyrokinetics in an inhomogeneous solar wind](https://arxiv.org/abs/2612.28228)
*Vincent David, Toby Adkins, Jonathan Squire et al.* · `physics.plasm-ph` · arXiv:2612.28228v1 · relevance 0.10

- **In one sentence**: The paper generalizes gyrokinetic theory, a reduced model of low-frequency plasma turbulence, to arbitrary magnetic geometry by splitting the dynamics into a stationary equilibrium sustained by a source and fluctuations evolving on top of it, with an application to an expanding flux tube in the solar wind.
- **In plain words**: Heat in the solar wind, the stream of charged particles flowing outward from the Sun, comes from swirling turbulence, but it is unclear how that heat is split between ions and electrons and between directions across the magnetic field. Most theories assume a simplified, uniform setup that ignores large-scale changes in the background plasma. This paper builds a theory that keeps those large-scale gradients and magnetic shape, and it recovers known simpler models in special cases.
- **Why it matters**: Predicting how turbulence heats the solar wind is a long-standing open question, and the text says the new equations show explicitly how background gradients and magnetic geometry could change that heat split. The text does not report numerical results for the heating partition, so its practical impact is not yet shown.
- **Background needed**: - Plasma: a gas of charged particles (ions and electrons), the state of matter of the Sun's outflow.
- Solar wind: a continuous outflow of plasma from the Sun that carries and heats as it expands.
- Turbulence heating: energy in chaotic, swirling fluctuations gets converted into heat, and the split between ions and electrons matters.
- Gyrokinetics: a reduced theory that averages over the fast spiraling motion of particles around magnetic field lines, leaving slower, low-frequency dynamics.
- Slab and tokamak models: idealized geometries (a uniform slab, or a doughnut-shaped fusion device) used as test cases.
- Ion Larmor scale: the size of the circular orbit an ion makes around a magnetic field line, a small scale where turbulence energy is dissipated.
- Flux tube: a bundle of magnetic field lines, here allowed to expand as the solar wind flows outward. · level: research-level

<details><summary>Original abstract</summary>

How turbulent heating is partitioned in weakly collisional plasmas remains an open question. Despite extensive efforts to predict the ion-to-electron and perpendicular-to-parallel heating ratios in the solar wind and other astrophysical plasmas, most studies assume slab or other idealized geometries that can omit the effects of large-scale gradients on the turbulence itself. In this work, we focus on low-frequency turbulence and generalize existing gyrokinetic theory to arbitrary magnetic geometry. We separate plasma dynamics into a prescribed, stationary equilibrium sustained by a source term, and turbulent fluctuations evolving within that equilibrium. While our primary motivation is the solar wind, this model applies more generally to low-frequency plasma turbulence. The resulting equations make explicit how equilibrium gradients and magnetic geometry enter the turbulent dynamics, and hence how they can affect the partition of turbulent heating. In appropriate limits, they recover known slab and rotating-tokamak gyrokinetics and, for an expanding flux tube, yield a reduced model that extends inhomogeneous turbulence to the ion Larmor scale.

</details>

### [Velocity Condensation in Periodic Sub-Alfv\'enic Turbulence](https://arxiv.org/abs/2612.27583)
*A. Lazarian, Jungyeon Cho* · `astro-ph.HE` · arXiv:2612.27583v1 · relevance 0.08

- **In one sentence**: A physical model for the "velocity condensate" (large-scale flow that accumulates at the box scale) seen in periodic simulations of velocity-driven sub-Alfvénic turbulence, explaining why its arrested velocity is nearly independent of Alfvén Mach number and how it produces a magnetic-to-kinetic energy scaling attributed to the finite box.
- **In plain words**: This paper looks at a large-scale motion that builds up inside computer simulations of turbulent, electrically conducting fluid when the turbulence is weaker than the magnetic field's ability to carry waves (sub-Alfvénic). The authors propose that the simulation's finite box interrupts the normal cascade of energy to small scales, so flows pile up at the box size and then stop growing once they reach a limit. They argue that the resulting energy balance between magnetic and kinetic energy is an artifact of the periodic box rather than a property of real astrophysical systems.
- **Why it matters**: Sub-Alfvénic turbulence is relevant to estimating magnetic field strengths in interstellar gas clouds, which is often done with the Davis–Chandrasekhar–Fermi method. The paper argues that this simulation artifact should not change those estimates, so its value lies in clarifying a possible source of error in simulation results; how far the argument extends to real systems is not established by the text.
- **Background needed**: - Turbulence: chaotic, swirling fluid motion spanning many sizes, with energy typically passing from large to small scales (a "cascade").
- Alfvén waves and Alfvén Mach number (M_A): magnetic field lines in a conducting fluid can carry waves; M_A is the ratio of flow speed to the Alfvén wave speed. Sub-Alfvénic means M_A < 1, where the magnetic field dominates the motion.
- Weak MHD cascade: the energy cascade in magnetized turbulence where the magnetic field strongly guides the flow.
- Inverse transfer: energy moving to larger scales rather than smaller ones; here, quasi-two-dimensional motions accumulate at the largest scale of the box.
- Periodic box: a simulation domain whose edges wrap around, so the largest possible scale equals the box size.
- Davis–Chandrasekhar–Fermi (DCF) method: a standard way to estimate magnetic field strength in space from the scatter of polarized light or gas motions.
- Coarse-grained field: a field averaged over a chosen scale. · level: research-level

<details><summary>Original abstract</summary>

Considering a periodic numerical domain, we develop a physical model for the velocity condensate found in companion simulations of velocity-driven sub-Alfv\'enic turbulence. A condensate forms when the box interrupts the weak MHD cascade, allowing locally quasi-two-dimensional motions to undergo inverse perpendicular transfer and accumulate at the box scale. The condensate therefore takes place for sub-Alfv\'enic turbulence. Its growth is self-limiting. Scale-dependent magnetic-field wandering establishes a self-sustained distribution of relative directions between the injection- and box-scale coarse-grained fields, with rms width $\sigma_{\theta,0}\sim M_A^2$, where $M_A$ is the Alfv\'en Mach number. This natural angular dispersion is part of the stationary turbulent state and permits locally quasi-two-dimentional (Q2D) motions at different scales to remain dynamically connected. Condensate shear changes this pre-existing inter-scale angle distribution. Feeding is progressively reduced as the shear-induced displacement approaches its natural rms width and becomes ineffective once the displacement lies outside the range normally sampled by the turbulence. Because both the natural angular dispersion and the shear-induced displacement inherit the same sub-Alfv\'enic geometry, the arrested condensate velocity is nearly independent of Alfv\'enic Mach number in fixed box geometry. A predominantly kinetic condensate added to an approximately Alfv\'enic three-dimensional kinetic component consequently produces kinetic energy excess and the magnetic-to-kinetic energy scaling previously reported in periodic sub-Alfv\'enic simulations. We argue that this scaling reflects a finite-box effect and therefore does not by itself provide a basis for modifying Davis--Chandrasekhar--Fermi magnetic-field estimates in astrophysical systems.

</details>

## Biological physics

### [Tuning crista membrane spontaneous curvature through cardiolipin protonation](https://arxiv.org/abs/2612.27614)
*Yorgos Chatziantoniou, Matej Kandu\v{c}, H\'el\`ene Berthoumieux* · `cond-mat.soft` · arXiv:2612.27614v1 · relevance 0.16

- **In one sentence**: All-atom molecular dynamics simulations measure the spontaneous curvature of model cristae membranes built from asymmetric, S-shaped periodic bilayers, and show how cardiolipin concentration and its protonation state change that curvature.
- **In plain words**: Mitochondria, the energy-producing parts of cells, fold their inner membrane into shelves called cristae, and the shape of those folds matters for how they work. This paper uses computer simulations of tiny model membranes containing cardiolipin, a fat molecule special to mitochondria, to ask how strongly the membrane prefers to bend. The authors found that when cardiolipin loses one hydrogen ion (mono-deprotonated form), the membrane bends in a negative direction more strongly as cardiolipin content rises, while the doubly deprotonated form gives almost no bending.
- **Why it matters**: It suggests a possible chemical switch, changes in cardiolipin's protonation state, that could help cells regulate how cristae take shape. The text does not test this in living cells, so the link to real mitochondria remains a hypothesis.
- **Background needed**: - Mitochondria: cell compartments that make most of the cell's usable energy; their inner membrane is folded into cristae.
- Membrane spontaneous curvature: the bend a membrane sheet 'prefers' when it is not under outside forces; negative values mean bending in the opposite sense to the preferred direction of the leaflet, and the radius is the inverse of the curvature magnitude.
- Cardiolipin (CL): a lipid with two phosphate groups that can carry different numbers of protons, so its charge depends on pH and environment.
- Protonation/deprotonation: gaining or losing hydrogen ions, which changes a molecule's electrical charge and shape.
- All-atom molecular dynamics: computer simulations that track every atom over time to model molecular motion.
- Periodic boundary conditions: a simulation setup that repeats the system so it has no edges, here used to let an S-shaped membrane form its own curvature. · level: research-level

<details><summary>Original abstract</summary>

The mechanical properties of cristae membranes play an important role in mitochondrial function. Using all-atom molecular dynamics simulations, we measured the spontaneous curvature of model cristae membranes, focusing on cardiolipin (CL), a key mitochondrial lipid. We designed asymmetric membranes in which two halves with opposite lipid asymmetry are joined into an S-shaped periodic membrane, allowing spontaneous curvature to develop under periodic boundary conditions and to be determined directly from the membrane shape, without relying on pressure-tensor-based methods. Measuring the curvature of these S-shaped membranes as a function of CL concentration and protonation state, we find that mono-deprotonated CL (HCL$^-$) induces a negative spontaneous curvature whose magnitude grows with CL content (up to \qty{-0.055}{\per\nano\metre}, i.e.\ a radius of $\approx$ \qty{18}{\nano\metre}), whereas doubly deprotonated CL (CL$^{2-}$) yields near-zero or slightly positive curvature. Cardiolipin protonation thus provides a potential mechanism for regulating cristae membrane shape, with implications for cristae morphogenesis.

</details>

### [Active particles in a flat channel with soft obstacles manifest a finite current and anomalous diffusion](https://arxiv.org/abs/2612.28595)
*Ankit Gupta Rahul Sinha, P. S. Burada* · `cond-mat.soft` · arXiv:2612.28595v1 · relevance 0.03

- **In one sentence**: A simulation study of non-interacting active Brownian particles moving through a 2D channel with randomly placed soft obstacles, examining how obstacle stiffness and the translational and rotational diffusion rates control mean velocity, trapping, and anomalous diffusion.
- **In plain words**: The paper asks how tiny self-propelled swimmers, such as microorganisms or synthetic microrobots, move through a crowded, messy space filled with squishy obstacles. The authors simulated particles in a flat channel with randomly placed soft obstacles and varied how stiff those obstacles were. They found that the average particle speed peaks at an intermediate stiffness, and that intermediate stiffness also produces a type of irregular, "anomalous" spreading rather than simple random spreading or full trapping.
- **Why it matters**: Transport of swimmers through porous or disordered materials matters for environmental, biological, and engineering settings, so the link between obstacle stiffness and trapping is of interest. The text does not show how far the results carry to real porous media or living systems; the authors only state that they hope to help explain such transport.
- **Background needed**: - Active Brownian particles: self-propelled particles that move in a set direction while being jostled randomly by heat-driven noise.
- Translational diffusion (D_t): random jiggling of position; rotational diffusion (D_r): random drift of the heading direction, which makes the swimmer's path lose its straight-line persistence over time.
- Diffusion: spreading of particles over time; normal diffusion grows with time in a simple linear way, while anomalous diffusion follows a different scaling, often from trapping or obstacles.
- Soft obstacles: obstacles that deform on contact, with stiffness k controlling how strongly they push back.
- Disordered media: materials with randomly arranged obstacles, such as porous rock or tissue.
- Non-interacting: particles are assumed not to affect one another, only the obstacles and noise. · level: research-level

<details><summary>Original abstract</summary>

The transport of self-propelled microorganisms and synthetic microswimmers through porous media plays a vital role in environmental, biological, and engineering processes. In this work, we investigate the diffusive nature of non-interacting active Brownian particles (ABPs) in a two-dimensional (2D) flat channel containing randomly distributed soft obstacles. Interestingly, the mean particle velocity exhibits a robust non-monotonic dependence on obstacle stiffness $k$, with a maximum at an intermediate value of $k$ across different realizations of the disordered obstacle landscape. Furthermore, we show that $k$ governs the transition from diffusive motion to trapping through a competition between obstacle-induced confinement and noise-assisted escape, leading to anomalous diffusion at intermediate $k$. Here, the onset of localization is governed primarily by the translational diffusion $D_t$, which controls noise-assisted escape from obstacle-induced traps, whereas rotational diffusion $D_r$ mainly modifies the orientational persistence and the intermediate anomalous-diffusion regime. Our results help elucidate fundamental diffusive transport in disordered environments such as porous media and biological systems.

</details>

## Climate, atmosphere and Earth

### [Improving AI forecasts through bias correction: Application to heatwaves](https://arxiv.org/abs/2612.27690)
*Yan Xie, Amy McGovern, Ann Bostrom et al.* · `cs.LG` · arXiv:2612.27690v1 · relevance 0.11

- **In one sentence**: The paper tests whether correcting systematic biases in gridded daily minimum and maximum surface temperature reanalyses, using quality-controlled station observations as reference, improves a deep learning autoregressive weather model's global heatwave forecasts.
- **In plain words**: AI weather models learn from historical datasets that can contain consistent errors, which may make them worse at predicting heatwaves. The authors fixed such errors in past daily temperature records, using trusted ground station measurements as a yardstick, and trained two otherwise identical AI models: one on the original data and one on the corrected data. The model trained on corrected data gave more accurate heatwave forecasts, with gains lasting into weeks-to-months lead times, though the gains were uneven across regions.
- **Why it matters**: Training data quality is a basic but often overlooked factor in AI forecasting, and heatwaves are a high-impact hazard. The unevenness of the gains, larger where weather stations are denser, suggests the approach alone will not close regional forecast gaps, so the work may matter most as one part of a wider effort.
- **Background needed**: - Reanalysis: a gridded historical dataset that blends past observations with a computer model to fill in space and time.
- Bias: a systematic, repeated error (e.g., a reading consistently too high), as opposed to random noise.
- Heatwave: a period of unusually hot weather; here assessed by how often and how strongly temperatures exceed thresholds.
- Autoregressive model: a model that predicts the next time step from previous ones and repeats this to build a forecast.
- Lead time: how far ahead a forecast is made; subseasonal-to-seasonal means roughly weeks to a few months.
- Deep learning: a machine learning approach using many-layered neural networks.
- Surface observations: measurements from ground weather stations, treated here as the reference truth. · level: research-level

<details><summary>Original abstract</summary>

Recent years have seen rapid advances in artificial intelligence (AI)-based weather prediction (AIWP). However, these models are trained on geophysical datasets that may contain systematic data biases, potentially limiting their ability to predict high-impact weather events such as heatwaves. This study investigates the impact of bias correction on AI-based forecasts of global heatwaves. Using quality-controlled surface observations as a reference, we identify and mitigate biases in gridded reanalyses of daily minimum and maximum surface temperatures. We then train a deep learning autoregressive model in two otherwise identical experiments with one using original reanalyses and the other using the bias-corrected training data. Results show that bias correction substantially improves the spatial, temporal, and inter-variable dependencies of surface temperatures. The deep learning model trained on bias-corrected data produces more accurate forecasts of heatwave occurrence and intensity globally, with forecasting improvements persisting into subseasonal-to-seasonal lead times. However, these improvements are spatially uneven and generally larger in regions with denser observational coverage. Bias correction also affects the deep learning model's internal representations and predictions of other variables. Our findings highlight the importance of detecting and correcting data biases in AIWP, as well as the need for complementary approaches to ensure that forecasting improvements from bias correction are more evenly distributed across regions.

</details>

### [Improved resilience estimates show diverging trends in tropical forest properties](https://arxiv.org/abs/2612.28638)
*Hoong Chen Teo, Lana L. Blaschke, Zhen Qian et al.* · `physics.geo-ph` · arXiv:2612.28638v1 · relevance 0.08

- **In one sentence**: Machine-learning models that predict tropical forest resilience (post-disturbance recovery rate) from climate and environmental variables are shown to outperform critical-slowing-down indicators across six satellite vegetation products, and projected resilience trends diverge by vegetation variable from 1989 to 2023.
- **In plain words**: Tropical forests soak up large amounts of carbon and are rich in wildlife, but they may be getting worse at bouncing back after disturbances like droughts or fires. The authors estimated this bounce-back ability by training computer models on climate and environmental data, rather than inferring it from how satellite vegetation signals fluctuate. They found the predicted resilience trends depend on which measure of vegetation is used: canopy greenness and photosynthesis suggest rising resilience in most places, while vegetation water content and aboveground biomass suggest falling resilience in most places.
- **Why it matters**: Resilience estimates feed into judgements about whether tropical forests can keep storing carbon as the climate warms, so the choice of method and vegetation measure matters. The divergent results suggest that conclusions about forest health may depend on which satellite product is used; the text does not show how well these predictions hold outside the study regions.
- **Background needed**: - Resilience here means how quickly vegetation recovers after a disturbance; slower recovery signals weakening resilience.
- Critical slowing down (CSD): a statistical warning sign in which a system recovers more sluggishly near a tipping point, often estimated from fluctuations in time series.
- Random forest: a machine-learning method that combines many decision trees to predict a quantity from input variables.
- Pearson's r: a correlation score from -1 to 1; higher means closer agreement between predictions and observations.
- Satellite vegetation products: datasets built from optical (visible/infrared light) or microwave sensors, measuring things such as greenness, photosynthesis, water content and biomass.
- Atmospheric drying (vapour pressure deficit) and warming are the environmental drivers considered. · level: research-level

<details><summary>Original abstract</summary>

Tropical forests are major carbon sinks and biodiversity hotspots. Emerging evidence indicates that climate and environmental change reduces their resilience, measured as the post-disturbance recovery rate. Resilience changes are commonly inferred from critical slowing down (CSD) indicators computed from natural vegetation fluctuations, but these indicators correlate only moderately with observed recovery rates and can be biased in multi-instrument satellite products. Here we show that directly predicting resilience from environmental variables with machine learning provides more reliable estimates of tropical forest resilience. Random forest models using climate and environmental variables predict vegetation state (Pearson's r = 0.65-0.87) and empirical recovery rates (r = 0.29-0.61) of three optical and three microwave-derived vegetation products, outperforming the best CSD indicator for every product (r = 0.02-0.33). Over 1989-2023, predicted resilience trends under warming and atmospheric drying diverge between vegetation variables, with increasing resilience across 60-83% of grid cells in canopy greenness and photosynthesis products, but decreasing resilience across 60-85% in vegetation water content and aboveground biomass products. This divergence holds across most Amazon and African forests, with the models linking the decreases more to temperature than precipitation trends. Resilience assessments therefore need to consider different responses of tropical forest properties to environmental change.

</details>

## Cosmology

### [Coleman-Weinberg Dark Energy](https://arxiv.org/abs/2612.27355)
*Aleksandr Chatrchyan, Florian Niedermann, Martin S. Sloth* · `astro-ph.CO` · arXiv:2612.27355v1 · relevance 0.21

- **In one sentence**: The paper proposes the modulus of a complex scalar field charged under a local U(1) as a quintessence (evolving dark energy) candidate whose potential arises from Coleman-Weinberg radiative symmetry breaking, with optional weak coupling to dark matter giving an early, transient dark energy component.
- **In plain words**: The paper asks whether dark energy, the unknown cause of the universe's accelerating expansion, could come from a single simple field that switches on late in cosmic history because of quantum corrections. The authors also suggest that if this field weakly couples to dark matter, it could add a short-lived dark energy contribution around the time matter and radiation were equal, which might bear on the Hubble tension and the DESI anomaly. An initial comparison with late-time cosmological data reports a fit improvement similar to what is obtained by adding free parameters to the dark energy equation of state.
- **Why it matters**: Dark energy models that vary over time are being tested against recent survey data, and a single-field model that addresses both early and late dark energy would be a notable economy if it holds up. The text gives only an initial test on late-time data, so whether it resolves the Hubble tension or DESI anomaly is not established here.
- **Background needed**: - Dark energy: the unknown component driving the universe's accelerated expansion; its strength over time is described by an equation-of-state parameter w.
- Quintessence: a dark energy model using a slowly evolving scalar field, rather than a fixed cosmological constant.
- Scalar field and U(1) symmetry: a field with a single value at each point; a local U(1) is a gauge symmetry, as in electromagnetism.
- Coleman-Weinberg mechanism: a symmetry can be broken by quantum loop corrections to the field's potential, not only by a classical term.
- Hubble tension: measurements of the universe's expansion rate from nearby objects and from early-universe data disagree.
- DESI anomaly: recent Dark Energy Spectroscopic Instrument results hinting that dark energy may evolve over time.
- Matter-radiation equality: the era when matter and radiation contributed equally to the universe's energy density. · level: research-level

<details><summary>Original abstract</summary>

We consider the modulus of a complex scalar field charged under a local $\mathrm{U}(1)$ as a quintessence candidate. In this simple model, evolving dark energy arises naturally at late times through radiative symmetry breaking. In addition, if the field is very weakly coupled to dark matter, it can also give rise to a sizeable yet transient energy contribution around matter-radiation equality, thereby providing a unified description of early and late dark energy with potential applications to both the Hubble tension and the DESI anomaly. An initial test against late-time cosmological datasets yields a fit improvement comparable to that obtained by varying the Taylor coefficients of the equation-of-state parameter.

</details>

### [Effects of Different DESI DR2 BAO Tracers on the Equation-of-State of Dark Energy](https://arxiv.org/abs/2612.28183)
*Kai-Lin Qin, Hai-Nan Lin* · `astro-ph.CO` · arXiv:2612.28183v1 · relevance 0.17

- **In one sentence**: Analysis of how different DESI DR2 baryon acoustic oscillation tracers, combined with two supernova samples and CMB and BBN priors, drive deviations from LambdaCDM in the wCDM and CPL dark energy models.
- **In plain words**: The paper asks which kinds of galaxies or quasars measured by the Dark Energy Spectroscopic Instrument (DESI) push the data away from the standard model of the universe, in which dark energy is a constant. The authors combine each DESI measurement, and combinations of them, with exploding-star (supernova) datasets and other calibration inputs. They find that the tracers responsible for the departure depend on the dark energy model used, and that the choice of supernova sample matters.
- **Why it matters**: Hints that dark energy may evolve over time are a major open question in cosmology, so it matters which measurements drive those hints. The text does not show how robust these tracer-level effects are beyond the stated analysis, so the conclusions should be read as dependent on the chosen data and models.
- **Background needed**: - Dark energy: the unknown cause of the universe's accelerating expansion; the simplest model (LambdaCDM) treats it as a constant, with equation-of-state parameter w = -1.
- wCDM: a model where w is a fixed number that may differ from -1.
- CPL parameterization: a model where w changes over time, with a slope parameter w_a; w_a < 0 indicates evolving dark energy.
- BAO (baryon acoustic oscillations): a standard ruler from sound waves in the early universe, measured by mapping galaxy and quasar distributions; "tracers" are the galaxy or quasar populations used (e.g., LRG, ELG, QSO, Lyman-alpha forest).
- Type Ia supernovae (DES-Y5, Union3): standard-brightness explosions used as distance markers.
- Planck CMB prior and BBN prior: external constraints from the early-universe microwave background and primordial element abundances.
- Parameter degeneracy: when different parameters produce similar effects, so data alone cannot separate them. · level: research-level

<details><summary>Original abstract</summary>

We investigate the impact of baryon acoustic oscillation (BAO) tracers from the Dark Energy Spectroscopic Instrument Data Release 2 (DESI DR2) on dark energy. We combine individual, leave-one-out, and multi-tracer BAO configurations with Type~Ia supernovae (DESY5 and Union3). To break parameter degeneracies, we also incorporate a \textit{Planck} cosmic microwave background (CMB) acoustic scale prior $\theta$ and a Big Bang Nucleosynthesis (BBN) prior, and quantify departures from the standard $\Lambda$CDM cosmology under both the $w$CDM model and the Chevallier--Polarski--Linder (CPL) parameterization. We find that departures from $w=-1$ in the $w$CDM model are primarily driven by LRG2 and $\mathrm{Ly}\alpha$, whereas the preference for dynamical dark energy ($w_a<0$) in the CPL parameterization is mainly driven by LRG3+ELG1, ELG2, and QSO. In addition, the choice of supernova sample can significantly affect the results: for any combination, DESY5 shows a greater deviation from $\Lambda$CDM than Union3. These findings reveal that the BAO tracers dominating departures from $\Lambda$CDM are model dependent, underscoring the importance of tracer selection when testing dark energy and providing key guidance for future DESI analyses.

</details>

## Galaxies

### [A New Astrometric Reference Frame for Measuring Precession of Stellar Orbits Around the Supermassive Black Hole at the Galactic Center: Leveraging the Strengths of W. M. Keck Observatory Adaptive Optics, Hubble Space Telescope, and GAIA](https://arxiv.org/abs/2612.27396)
*Shoko Sakai, Maxwell A. Kroft, Asad Ukani et al.* · `astro-ph.GA` · arXiv:2612.27396v1 · relevance 0.18

- **In one sentence**: The paper builds a new astrometric reference frame, anchored to Sgr A*'s radio masers and a GAIA-based starlist, for measuring stellar orbit precession around the Galactic Center black hole with Keck adaptive-optics and HST data.
- **In plain words**: The Milky Way's centre hosts a supermassive black hole, and astronomers track fast-moving stars orbiting it to measure its mass and test gravity. The stars' positions are only meaningful relative to a fixed background, and that background has uncertainty of its own. This paper describes a new background, built from updated radio measurements of masers near the black hole and improved image-combining methods tied to GAIA star catalogue positions, that reduces that uncertainty.
- **Why it matters**: The authors report that the reference frame is stable to about 0.013 and 0.016 milliarcseconds per year in the two sky directions, and that proper-motion uncertainties fall below 0.2 milliarcseconds per year, the precision they say is needed to detect the relativistic precession of star S0-2's orbit. This matters for tests of general relativity near a black hole, though the text does not report the detection itself.
- **Background needed**: - Sgr A* is the radio source marking the Milky Way's central supermassive black hole.
- S0-2 is a star on a roughly 16-year orbit close to that black hole; its orbit is used to measure the black hole's mass.
- Precession means the orbit's oriented ellipse slowly rotates; a general-relativity effect predicts a small amount of it for S0-2.
- Masers are natural radio amplifiers whose spots, seen over many epochs, give a reference grid near Sgr A*.
- Astrometry is precise measurement of star positions and their motions on the sky; a milliarcsecond is about one thousandth of an arcsecond, and proper motion is the apparent sideways drift across the sky per year.
- Keck NIRC2 is a near-infrared camera with adaptive optics (which corrects for atmospheric blur); HST is the Hubble Space Telescope; GAIA is the European space mission that catalogues star positions very precisely.
- Jackknife resampling is a statistical method that estimates bias and variance by repeatedly leaving out subsets of data. · level: research-level

<details><summary>Original abstract</summary>

Recent measurements of stellar orbits around the Milky Way's supermassive black hole at the Galactic Center have facilitated a broad range of new scientific investigations. In particular, observations of the short-period star S0-2 have enabled precise estimates of the central supermassive black hole's mass, and measurements of general relativistic effects induced by its gravitational field. However, a significant source of systematic uncertainty arises from the Sgr A*-rest reference frame, which relies on seven masers with positions and velocities derived from multi-epoch radio observations. Using updated maser radio proper motion measurements, as well as improved methods for measuring mosaicked NIR images using a GAIA-based starlist, we have constructed a new astrometric reference frame that is now stable to within 0.013 mas/year and 0.016 mas/year in proper motion in the X and Y directions, respectively. The proper motion uncertainties have fallen below 0.2 mas/year, the precision required to detect the relativistic precession of the orbit of S0-2. Furthermore, the values of biases and variances measured by the jackknife method do not vary much across the NIRC2 field of view, leading to a much more spatially uniform reference frame.

</details>

### [The Evolution of the r-Process Fraction in the Milky Way Disk](https://arxiv.org/abs/2612.29290)
*Erin Huntzinger, Erika M. Holmbeck, Stefano Valenti* · `astro-ph.GA` · arXiv:2612.29290v1 · relevance 0.17

- **In one sentence**: A two-component fitting method estimates how much of the heavy-element (neutron-capture) abundances in Milky Way disk Solar-twin stars comes from the r-process, and how the r-process fraction and X/Th production ratios evolve with time and metallicity for 12 elements.
- **In plain words**: Stars carry traces of heavy elements that were forged by neutron-capture reactions, and those elements came from several different sources over the galaxy's history. This paper introduces a way to split the observed mix in disk stars into the part made by the rapid neutron-capture process (the r-process) and the part made by other processes. The authors tested the method on a sample of Sun-like stars and report that the r-process share falls as the galaxy ages and as its iron content rises.
- **Why it matters**: Knowing which events produced heavy elements helps trace where gold, europium and similar elements come from, and the method is meant to allow direct comparisons of r-process enrichment across metallicities. The text says the method works best for heavier elements (Sm, Eu, Gd, Dy) and that lighter neutron-capture elements may need a more complex model, so its reach is limited for those.</why>
<parameter name="background">- Neutron-capture elements: heavy elements built up by atomic nuclei absorbing free neutrons, either rapidly (r-process) or slowly (s-process) or by other routes.
- Metallicity ([Fe/H]): the abundance of iron relative to the Sun, used as a proxy for how much the galaxy has been enriched over time; a logarithmic scale where 0 means solar.
- Galactic disk: the flattened, star-forming part of the Milky Way where the Sun lives.
- Solar twins: stars whose composition is very close to the Sun's, making them good reference points.
- X/Th ratio: the abundance of an element X relative to thorium, a common way to compare production across elements.
- Two-component model: a fit that assumes the observed pattern is a sum of two source contributions, here r-process and another process.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The relative enrichment of elements formed by different neutron-capture processes is thought to evolve with time, and the observation of heavy elements in stellar atmospheres made by neutron capture provides insight into the evolution of the Milky Way's chemical composition. However, it is not clear how many enrichment events have occurred in order to produce the elements we observe today, particularly in the Galactic disk, where stars contain contributions to the abundances of neutron-capture elements from several generations of enrichment events and processes. In this work, we introduce a new method for isolating the fraction of observed stellar neutron-capture abundances that were produced by rapid neutron-capture nucleosynthesis (the r-process) in the Milky Way disk by fitting the neutron-capture abundance patterns of stars with a two-component model. We develop our method on a sample of Solar twins in the Milky Way disk and determine the temporal and [Fe/H] evolution rates of the r-process fraction, r-process abundances, and r-process production ratios (X/Th) for 12 neutron-capture elements. We find that the r-process contribution to neutron-capture elements decreases over both time and metallicity in the Milky Way disk, suggesting that other neutron-capture processes occur at a higher rate than the r-process. Our method is most robust for the heavier neutron-capture elements (Sm, Eu, Gd, Dy) whose production is dominated by the r-process, while neutron-capture elements primarily produced by other processes may require a more complex model. These results set a foundation for direct observational comparison of r-process enrichment across metallicities.

</details>

## Exoplanets and planetary science

### [Local Radiation Magnetohydrodynamic Simulations of the Innermost Protoplanetary Disk with Resistivity and Ambipolar Diffusion](https://arxiv.org/abs/2612.27699)
*Shengtang Wang, Tianhao Li, Xue-Ning Bai et al.* · `astro-ph.EP` · arXiv:2612.27699v1 · relevance 0.13

- **In one sentence**: Local shearing-box MHD simulations with M1 radiative transfer and Ohmic and ambipolar non-ideal effects map when the magnetorotational instability can stay active in the thermally bistable inner protoplanetary disk and where the dead zone inner boundary sits.
- **In plain words**: This paper studies the hot inner region of a young star's gas-and-dust disk, where planets form. The gas there can either be hot enough to become electrically conductive and churn turbulently, or stay cold and calm, and the boundary between these states is what the authors model. They ran computer simulations that let temperature and magnetic effects feed back on each other, and found that turbulence can only be sustained above a certain surface density, which rises roughly with the square root of distance from the star.
- **Why it matters**: It attempts a self-consistent picture of where turbulence and dead zones lie in the inner disk, which bears on how material accretes and where planets may form. The text does not show how well these simulation results match observations, so their wider relevance is uncertain.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Magnetorotational instability (MRI): a process where a weakly magnetized rotating gas becomes turbulent, letting it flow inward and transport angular momentum.
- Dead zone: a region of the disk too weakly ionized to be turbulent, so it stays calm.
- Thermal ionization of alkali metals: at high temperatures, metals such as potassium release electrons, making gas conductive enough for the MRI.
- Bistability / S-curve: two stable states (hot turbulent and cold laminar) at the same conditions, with a threshold between them.
- Shearing-box simulation: a small local patch of the disk modeled in a computer.
- Non-ideal MHD: magnetic effects where the gas is not perfectly conducting (Ohmic resistivity, ambipolar diffusion).
- Radiative transfer (M1): an approximate method for how heat radiation moves through the gas.
- Accretion rate: how much mass per year falls onto the star. · level: research-level

<details><summary>Original abstract</summary>

Protoplanetary disk (PPD) evolution in the innermost region (about 1 AU or less) is governed by a nonlinear feedback loop between temperature, ionization, and magnetohydrodynamic (MHD) activity. The thermal ionization threshold of alkali metals creates a bistable disk: a hot branch, where the magnetorotational instability (MRI) is active and drives vigorous turbulent heating, and a cold, MRI-suppressed branch where accretion is driven by magnetized wind. This bistability defines the dead zone inner boundary. We present local shearing-box simulations that simultaneously incorporate self-consistent thermodynamic evolution via M1 radiative transfer and non-ideal MHD effects (Ohmic resistivity and ambipolar diffusion), capturing this feedback. We demonstrate that at a given radius and magnetic field strength, the MRI can be sustained only above a threshold surface density, which scales approximately as R^(1/2). In the cold branch, the disk is laminar and angular momentum transport is dominated by magnetized wind, consistent with previous studies. In the hot branch, MRI turbulence dominates, and we identify a novel vertical "sandwich" structure near the threshold, characterized by strong turbulence in the midplane and weak turbulence in the disk surfaces. These results provide a self-consistent characterization of the thermal instability S-curve for the inner PPD and map the parameter space of the dead zone inner boundary. In particular, we find that sustaining the MRI turbulence around a solar-mass star requires accretion rates to exceed 10^-8 M_sun yr^-1. We also expect that the transition from the cold to the hot branch likely requires gravitational instability as a trigger.

</details>

### [Infrared atmospheric heating hampers the habitability of M star planets](https://arxiv.org/abs/2612.28683)
*Ryan Boukrouche, Rodrigo Caballero, Neil T. Lewis* · `astro-ph.EP` · arXiv:2612.28683v1 · relevance 0.10

- **In one sentence**: Three-dimensional global climate simulations of tidally locked planets around M stars versus G stars, showing that the M-star spectrum's extra infrared light shuts down global overturning circulation, allows clouds to build up, and lowers habitability well below the runaway greenhouse threshold.
- **In plain words**: This study asks whether a planet's star affects how habitable the planet is, beyond how much light it gets. Red dwarf stars (M stars) are cooler and emit more of their energy as infrared, or heat-type, light than Sun-like G stars do. The researchers ran computer climate models of planets locked facing their star, once with an M-star spectrum and once with a G-star spectrum, and found the M-star planets were less habitable.
- **Why it matters**: Most small planets we can currently characterize orbit M stars, and the next telescopes are expected to study them first, so these results bear directly on which targets are worth observing. The text reports the findings only from simulations; how well they hold up for real planets is not established here.
- **Background needed**: - M stars: cool, small, dim red stars; most nearby planets found so far orbit them.
- G stars: Sun-like stars.
- Tidally locked planet: one face always points at the star, so it has a permanent dayside and nightside.
- Runaway greenhouse: a point where a planet's oceans boil off because heat-trapping water vapor keeps building up; the paper uses it as an upper limit on habitability.
- Instellation: the amount of stellar energy reaching the planet per unit area.
- Convection and overturning circulation: rising and sinking air that moves heat around; the paper says the M-star spectrum suppresses it.
- Albedo: the fraction of incoming light reflected back to space, largely by clouds and surfaces.
- Habitable zone: the range of distances from a star where liquid water could in principle exist; the paper notes these planets are inside it yet still hampered. · level: research-level

<details><summary>Original abstract</summary>

M stars host a majority of currently characterizable exoplanets, and these systems will feature among the first targets of the next observatories aimed at small temperate planets. Their climate dynamics warrant a thorough investigation in preparation for these upcoming capabilities. Here we present a suite of three-dimensional global climate model simulations exploring the impact of the spectral energy distribution of the host star on the climate of tidally locked exoplanets around M stars up to the onset of the runaway greenhouse effect. We supplement these with equivalent simulations with the stellar spectrum of a G star, to isolate the influence of the stellar spectrum on climate. The extra infrared contribution from an M star hampers habitability relative to a G star. Infrared absorption amplifies the static stability of the atmosphere and inhibits convective heat transport, resulting in a state of radiative-advective equilibrium around M stars. The dayside of G star planets, on the other hand, remains in advective-convective equilibrium with higher planetary albedo and cooler surface temperatures, yielding a runaway threshold higher by 230-300 Wm-2. We identify a dynamical transition which shuts off the global overturning circulation at instellations much lower than the runaway threshold for both stellar types explored. This prevents the circulation's descending branch from drying the nightside and allows clouds to accumulate. This increases surface temperatures and hampers habitability even though the planet is still in its theoretical habitable zone.

</details>

## High-energy astrophysics

### [A Model Comparison of Power-law Forms for the Differential Energy Distribution of the Hyperactive Repeating FRB 20240114A](https://arxiv.org/abs/2612.27819)
*Wen-Long Zhang, Sheng-Lun Xie, Jun-Jie Wei et al.* · `astro-ph.HE` · arXiv:2612.27819v1 · relevance 0.19

- **In one sentence**: The paper compares eight power-law variants (with optional threshold shift, low-energy and high-energy exponential factors) for the differential energy distribution of 11,553 bursts from the repeating FRB 20240114A detected by FAST, finding that three cutoff models fit the full sample well.
- **In plain words**: Fast radio bursts are very brief, very bright flashes of radio waves from space, and some of them repeat. This paper looks at how often bursts of different energies occur for one very active repeating source, FRB 20240114A, using more than eleven thousand bursts recorded by the FAST radio telescope. The authors tested a family of mathematical curves and found that models with an upper energy cutoff describe the whole sample well, while models without one fit worse.
- **Why it matters**: Energy distributions are one of the few measurable clues to what produces these bursts, so a simple, reusable description that can be applied to larger samples may help compare sources. The text does not say which physical models this connects to, so the link to the underlying origin remains open.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-long radio flashes from distant galaxies; their origin is still unknown.
- Repeating FRB: a source that emits many bursts over time rather than a single one.
- Energy distribution: how many bursts occur at each energy level; often modelled as a power law, where the count drops off steeply as energy rises.
- Power-law index: the exponent that sets how steeply that drop-off happens.
- Cutoff: a point above or below which the distribution falls away faster than a plain power law.
- BIC (Bayesian Information Criterion): a score that rewards good fits but penalises extra fitted parameters, used to choose among models.
- Reduced chi-squared: a goodness-of-fit measure where values near 1 indicate a fit consistent with the data scatter.
- FAST: the Five-hundred-meter Aperture Spherical radio Telescope in China. · level: intermediate

<details><summary>Original abstract</summary>

Fast Radio Bursts (FRBs) are intense, millisecond-duration radio transients whose physical origin remains unclear. We present a simple framework of power-law functions for the differential energy distribution of repeating FRBs. Starting from $E^{-\alpha}$, we allow three optional modifications: a threshold shift $E\to E+E_0$ in the power-law factor, a low-energy factor $\exp(-E_b/E)$, and a high-energy factor $\exp(-E/E_c)$. Their combinations give eight models. We apply them to a sample of $11{,}553$ bursts of the hyperactive repeater FRB 20240114A detected by FAST. Forms without a high-energy cutoff are disfavoured, whereas the three BIC-competitive cutoff models (TCPL, Lb-CPL and Lb-TCPL) describe the full sample well ($\chi^2_\nu=0.86$--$1.14$). The time-resolved fits show that the index steepens from the burst-rich to the later, less active phase of the campaign. The cutoff energy shows no monotonic trend. The aim of this work is therefore to provide a simple framework that describes the energy distribution of the FAST repeater sample and that can be applied to larger samples.

</details>

### [Superradiant Reverberation Mapping](https://arxiv.org/abs/2612.27360)
*Cyril Creque-Sarbinowski, David Cyncynates, Amelia Drew* · `astro-ph.HE` · arXiv:2612.27360v1 · relevance 0.15

- **In one sentence**: The paper proposes that ultralight bosons cloud-bound to a black hole through superradiance could periodically shift atomic X-ray fluorescence lines from the accretion disc, and that a matched-template search of archival X-ray binary spectra (e.g., Fe Kα) could detect this.
- **In plain words**: Black holes pull in gas that glows in X-rays, and the glow contains sharp spectral lines from iron atoms. This paper proposes that a hypothetical cloud of very light particles around a black hole could make those lines wobble periodically, leaving a repeating pattern in the X-ray spectrum. The authors suggest searching existing archival X-ray observations for that pattern.
- **Why it matters**: If the signal exists, it would offer a way to test for ultralight bosons, a class of particles some extensions of the Standard Model predict, using telescopes that already exist. The text claims sensitivity is reachable with about one week of exposure, but the claim is a proposal from the paper's own analysis and has not been tested against real data in the text provided. Whether the effect is real depends on assumptions the summary cannot check.</why>
<parameter name="background">- Accretion disc: a rotating disc of gas spiralling into a black hole, which heats up and emits X-rays.
- Fluorescence line: a sharp spike of X-ray light emitted when an atom, such as iron, is excited and relaxes; its energy acts like a fingerprint.
- Black hole superradiance: a process where a rotating black hole amplifies certain waves, which can build up a dense cloud of bosons around it.
- Ultralight bosons: hypothetical particles far lighter than an electron, sometimes proposed as dark matter candidates.
- Matched-template search: comparing data against a predicted signal shape to find a faint, repeating signal.
- Fe Kα: the strongest iron X-ray fluorescence line, near 6.4 keV in rest frame.
- Archival data: observations already taken and stored, available for new analysis.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

X-ray fluorescence lines from the inner regions of accretion discs are a powerful probe of the extreme environments around black holes. In certain extensions of the Standard Model, these environments may host dense clouds of ultralight bosons grown through black hole superradiance. In this Letter, we show that interactions between these bosons and the accretion disc drive coherent oscillations in the rest-frame energy of atomic transitions, imprinting a characteristic periodic distortion on the observed X-ray spectrum. We propose a matched-template search for this signature in black hole X-ray binaries. For representative model parameters, we find that discovery sensitivity via the Fe K$\alpha$ line is attainable with $600\,{\rm ks}$ (one week) of exposure with existing X-ray telescopes. Such exposures are available in archival data, presenting an immediate opportunity to search for ultralight bosons.

</details>

## Stars and the Sun

### [Stellar Spin--Orbit Misalignments are More Common in Long-Period and High-Eccentricity Binaries: Results from Kepler Red Giant Asteroseismology and Gaia DR4](https://arxiv.org/abs/2612.28167)
*Yaguang Li, Daniel Huber, Timothy R. Bedding et al.* · `astro-ph.SR` · arXiv:2612.28167v1 · relevance 0.09

- **In one sentence**: Using red giant core spin angles from Kepler asteroseismology and orbital inclinations from Gaia DR4 for 231 binaries, the paper reports that long-period, high-eccentricity binaries are more often spin-orbit misaligned than short-period or low-eccentricity ones.
- **In plain words**: Stars and their companion stars can have tilted spin axes relative to their orbits, and this tilt hints at how the pair formed. The authors compare the tilt of spinning stellar cores, read from their wobble-like vibration patterns, with the orbital tilt from Gaia measurements for 231 systems. They find that close pairs (orbits under about 300 days) are generally aligned, while longer-period pairs that are more elongated in shape tend to be misaligned.
- **Why it matters**: The result links the geometry of a binary orbit to how misaligned its spins are, which the authors connect to two proposed formation routes: fragmentation of a shared disk versus fragmentation of the core. The text does not establish which mechanism dominates, and the difference between the two inclinations is described as only a lower limit on the true misalignment.
- **Background needed**: - Spin-orbit obliquity: the angle between a star's spin axis and the orbit of its companion.
- Asteroseismology: inferring a star's interior rotation from its natural oscillation frequencies; g-modes probe the deep core of red giants.
- Red giants: evolved, expanded stars that have exhausted core hydrogen.
- Inclination: the tilt of a spin or orbit relative to the line of sight; only projected or partial angles are directly measured here.
- Orbital eccentricity: how elongated an orbit is (0 = circle, near 1 = very stretched).
- Kepler and Gaia: space telescopes; Kepler supplied the stellar oscillation data and Gaia (DR4 data release) the orbit inclinations.
- Rossiter-McLaughlin effect: a previous method for measuring tilt using transits of planets across rotating stars. · level: research-level

<details><summary>Original abstract</summary>

Stellar spin--orbit obliquity encodes information about the formation and evolution of the system. Previous studies have primarily focused on close-in substellar companions measured via the Rossiter--McLaughlin effect, or on statistical measurements of spin--orbit alignment in binary systems using rotational line broadening. Here, we combine stellar core spin inclinations inferred from Kepler red giant g-mode asteroseismology with orbital inclinations obtained from Gaia DR4 for a total of 231 individual systems. The difference between these two inclinations provides a lower limit on the true obliquity (because both inclinations are measured relative to the line of sight). We find that close binaries with orbital periods below 300~d are generally aligned, whereas longer-period binaries exhibit a clear dependence of spin--orbit alignment on orbital eccentricity: systems with low eccentricities ($e<0.4$) are mostly aligned, and those with higher eccentricities tend to be misaligned. These two populations are consistent with two distinct binary formation mechanisms: fragmentation of a common circumstellar disk produces preferentially aligned, low-eccentricity systems, while core fragmentation gives rise to misaligned, eccentric systems. Our findings further suggest that the spin orientations of red giant cores largely retain a memory of their primordial orientations, without being substantially altered during subsequent stellar evolution.

</details>

### [Does Magnetism Play by the Same Rules in Classical Be Stars?](https://arxiv.org/abs/2612.28999)
*Patrick Stanley, Tali Natan, V\'eronique Petit et al.* · `astro-ph.SR` · arXiv:2612.28999v1 · relevance 0.07

- **In one sentence**: Bayesian detection upper limits on magnetic fields in the MiMeS Classical Be star sample, compared against normal B-type stars and known magnetic stars, using synthetic spectra paired with polarization data to mimic missing emission lines.
- **In plain words**: Some hot, fast-spinning stars called Be stars have a disk of gas around them, and so far no one has clearly detected a magnetic field on one, unlike many similar hot stars. This paper asks whether Be stars really lack magnetism or whether their fields are just harder to measure. The authors set statistical limits on how strong any hidden field could be and compare those limits with other stars.
- **Why it matters**: It tests whether a known pattern, that about 10% of hot massive stars are magnetic, holds for Be stars, which matter for how stars spin down and how they may form in pairs. The text does not show a final verdict; the result depends on how likely the stated comparison makes the "same rules" idea, so the conclusion should be read as a probability rather than a settled answer.
- **Background needed**: - O- and B-type stars: very hot, massive, bright stars.
- Magnetic field detection: measured by polarization, the tilt of light waves passing through or reflecting from the star's atmosphere.
- Dipole magnetic field: a simple north-south magnetic field shape, like a bar magnet.
- Be stars: B-type stars that spin very fast and have a disk of gas, which produces emission lines in their spectra.
- Keplerian disk: a gas disk orbiting in the way planets orbit a star.
- Spin-down: a star slowing its rotation over time.
- Binary interaction: two stars exchanging mass or merging, a suggested origin of Be stars and possibly of magnetism.
- Bayesian analysis: a statistical method that combines prior assumptions with data to estimate how likely different values are.
- Upper limit: the largest field strength consistent with the non-detection. · level: research-level

<details><summary>Original abstract</summary>

The Magnetism in Massive Stars (MiMeS) survey established that roughly 10% of O- and B- type stars are magnetic and that they have strong, stable, dipole magnetic fields. But Classical Be stars seemingly do not follow this set of rules as none have unambiguously detected magnetic fields. This lack of strong dipolar fields lines up with theoretical studies showing that magnetic fields will destroy Keplerian disks and cause stellar rotation to spin down on observable timescales. On the other hand, a proposed formation scenario for Be stars is through binary interaction, and binary interaction is a theorized mechanism for the generation of magnetic fields in massive stars. So while it is possible that Be stars truly do not follow the same rules, perhaps detecting magnetic fields on Be stars is simply much harder due to their physical properties. To answer whether the MiMeS sample of Be stars may be magnetic, we calculated detection upper limits for the magnetic field by performing a Bayesian statistical analysis on the MiMeS Classical Be star sample. We attempted to account for the added difficulty of detecting magnetic fields in Be stars by using a method that pairs a synthetic stellar spectrum with observed polarization data to simulate the absence of emission lines. From comparing our detection upper limits to that of the normal B-type star MiMeS sample and to the distribution of magnetic field strengths of known magnetic stars, we are able to determine how likely it is that the Be stars in the MiMeS survey play by the same magnetic rules.

</details>

## Chemical physics

### [High-resolution rovibrational structure of 3-ring polycyclic aromatic hydrocarbons in the long-wave mid-infrared: Acenaphthene, acenaphthylene, and fluorene](https://arxiv.org/abs/2612.28632)
*Negar Baradaran, Meijun Zou, Tanay Nambiar et al.* · `physics.chem-ph` · arXiv:2612.28632v1 · relevance 0.12

- **In one sentence**: High-resolution cavity-enhanced frequency comb spectra of cryogenically cooled acenaphthene, acenaphthylene, and fluorene near 7 µm, assigned with anharmonic DFT calculations and rovibrational simulations, and compared with JWST observations of the Orion Bar.
- **In plain words**: This paper measures the infrared "fingerprints" of three related molecules made of three fused rings of carbon and hydrogen, called polycyclic aromatic hydrocarbons (PAHs). The authors cooled the molecules very cold so their spectral lines are less crowded, and recorded them at very fine detail. They then matched the measured lines to computer predictions and compared them with infrared light from a star-forming region in space observed by the James Webb Space Telescope.
- **Why it matters**: Reference spectra of specific PAHs are needed to tell which molecules produce the aromatic infrared bands seen in space, which are widely studied in astronomy. The text says the astronomical bands likely come from a mixture of PAHs, so these laboratory data are a building block for that comparison rather than a final identification.
- **Background needed**: - PAHs: flat molecules of fused carbon rings with hydrogen; common in space dust and fuel-rich flames.
- Infrared absorption: molecules absorb specific infrared colors when their atoms vibrate; the pattern of absorptions acts as a fingerprint.
- Rovibrational structure: fine lines from combined vibration and rotation of a molecule; resolving them shows detail that broad bands hide.
- Frequency comb spectroscopy: a laser that emits many evenly spaced colors at once, used here with an optical cavity to boost sensitivity.
- Buffer gas cooling: chilling molecules with a cold helper gas so they occupy fewer energy states and spectra are simpler.
- Anharmonic DFT: a quantum chemistry calculation that predicts vibration frequencies, including non-ideal spring effects.
- Orion Bar: a nearby glowing region of gas and dust illuminated by young stars, observed by JWST. · level: research-level

<details><summary>Original abstract</summary>

We report long-wave mid-infrared absorption spectra of the 3-ring polycyclic aromatic hydrocarbons (PAHs) acenaphthene, acenaphthylene, and fluorene. We utilize the high resolution, high sensitivity, and broad spectral bandwidth of cavity-enhanced frequency comb spectroscopy (CE-FCS) to resolve the rovibrational structure of these molecules near 7 {\mu}m. We combine CE-FCS with cryogenic buffer gas cooling to alleviate the spectral congestion that can plague large molecules at room temperature. Comparison of experimental spectra with anharmonic density functional theory calculations permits assignment of all observed vibrational bands, and rovibrational simulations permit extraction of vibrational band centers and excited-state rotational constants. We close by comparing our experimental spectra with observations of aromatic infrared bands in the photodissociation region of the Orion Bar taken by the James Webb Space Telescope, which likely arise from a complex mixture of PAHs.

</details>

### [Efficient Fluctuation-Rescaled Acceptance Criterion for Replica-Exchange Path-Integral Molecular Dynamics](https://arxiv.org/abs/2612.27670)
*Jan-Niklas Mohr, Shubham Sharma, Mariana Rossi* · `physics.chem-ph` · arXiv:2612.27670v1 · relevance 0.11

- **In one sentence**: A modified replica-exchange acceptance rule for path-integral molecular dynamics that rescales ring-polymer fluctuations with temperature so that exchange acceptance depends only on potential-energy differences and the temperature spacing no longer scales with the number of beads.
- **In plain words**: Simulations that track quantum behaviour of atomic nuclei at low temperature often swap configurations between many parallel copies run at different temperatures, but the swaps are rarely accepted there. This paper proposes a new swap rule that rescales the internal "spring" motions of each quantum bead chain as temperature changes, so the swap depends mainly on the ordinary energy difference. The authors report tests on a toy double-well potential, a rugged multi-well potential, a water molecule and a 972-atom TaS2 monolayer, with higher acceptance and faster mixing in the reported cases.
- **Why it matters**: Cheaper exchange would make free-energy and phase-transition calculations that depend on nuclear quantum effects practical for larger systems, though the text only reports these test systems and does not show results beyond them.
- **Background needed**: - Path-integral molecular dynamics represents each quantum nucleus as a ring of classical beads joined by springs; more beads give better accuracy.
- Replica exchange runs several copies at different temperatures and occasionally swaps them, using an acceptance probability to keep the sampling correct (detailed balance).
- Acceptance falls at low temperature because the spring energy of the bead rings changes when copies are swapped, and more beads need smaller temperature gaps, so more replicas are required.
- Round-trip time is how long a copy takes to travel from the hottest to the coldest temperature and back, a measure of how well the ladder mixes.
- Free energy is the thermodynamic quantity that governs which states a system prefers; i-PI is a widely used open-source code for path-integral simulations. · level: research-level

<details><summary>Original abstract</summary>

Replica-exchange path-integral molecular dynamics (REPIMD) combines enhanced sampling with nuclear quantum effects, but its exchange efficiency decreases at the low temperatures where these effects matter most. The reason stems from the internal ring-polymer modes, whose spring energy enters the acceptance probability. Since the number of ring-polymer beads $P$ needed for convergence of quantum observables grows as the temperature decreases, the temperature spacing must shrink and many more replicas are needed, dramatically increasing the cost of such simulations. We propose an acceptance criterion that obeys detailed balance and, through a temperature-dependent rescaling of the ring-polymer fluctuations around the centroid, makes the spring energy invariant under exchange. The acceptance then depends only on potential-energy differences, and the required temperature spacing becomes independent of $P$. Implemented in a one-dimensional reference code and the i-PI code, the method was tested on systems of increasing complexity. For a 1D asymmetric double-well potential and a rugged multi-well potential, we observe increased acceptance rates and decreased round-trip times at fixed numbers of temperature replicas. We then apply the method to a water molecule and a 972-atom TaS$_2$ monolayer. The proposed rescaling restores efficient exchange for the water molecule and substantially improves mixing along the temperature ladder for TaS$_2$. Our acceptance criterion thus provides an efficient tool for sampling free energies and studying phase transitions which are impacted by nuclear quantum effects.

</details>

## Materials science

### [Disorder-induced altermagnetism in quantum paramagnets](https://arxiv.org/abs/2612.27353)
*Urban F. P. Seifert, Matthias Vojta* · `cond-mat.str-el` · arXiv:2612.27353v1 · relevance 0.11

- **In one sentence**: Theoretical proposal that non-magnetic-free "quantum paramagnet" dimer systems on a bilayer checkerboard lattice become altermagnetic (zero net moment, spin-split bands) when a small concentration of magnetic vacancies is added, studied with field-theory and inhomogeneous bond-operator methods.
- **In plain words**: Some magnets have spins that cancel out so there is no overall magnetism, yet their internal arrangement still splits electron or wave properties by spin direction; these are called altermagnets. This paper proposes that a material which normally has no magnetic order (a quantum paramagnet, where spins are paired up and locked in singlets) can be pushed into this altermagnetic state simply by adding a few missing or non-magnetic defects. The authors model this with pairs of spins on a layered lattice and calculate the magnetic pattern around a single defect and how the order grows with defect concentration.
- **Why it matters**: It suggests a route to altermagnetism that uses disorder rather than a specially ordered crystal, and the authors estimate that defects at the percent level would already show bulk effects. This is a theory prediction from a model; the text does not report experimental tests, so its relevance to real materials is unconfirmed.
- **Background needed**: - Magnetism: spins act like tiny compass needles; in ordinary antiferromagnets neighbouring spins point opposite ways, so the net moment is zero.
- Altermagnet: a collinear magnet with zero net moment whose opposite-spin sublattices are rotated relative to each other, so its magnon waves and electron bands split by spin in a way that is usually associated with ferromagnets.
- Quantum paramagnet: a material whose spins are quantum-mechanically paired into non-magnetic singlets at low temperature, so it has no ordered magnetism.
- Dimer: a pair of coupled spins treated as one unit.
- Vacancy/defect: a missing or non-magnetic atom that removes a spin from the lattice.
- Bond-operator method and field theory: standard theoretical tools for handling paired-spin states and for describing long-wavelength behaviour around a defect. · level: research-level

<details><summary>Original abstract</summary>

Altermagnets are collinearly ordered magnets with vanishing total moment which feature chirality-split magnons as well as spin-split electronic bands, thanks to their low symmetry. Here we demonstrate that altermagnetism can be induced in certain quantum paramagnets by the presence of non-magnetic defects. We consider a model of coupled dimers of spins 1/2 on a bilayer checkerboard lattice, with Heisenberg couplings obeying altermagnetic symmetries. This model has a gapped quantum paramagnetic phase, and we show that introducing magnetic vacancies renders this phase altermagnetic. We use field-theoretic techniques to determine the magnetic texture induced by a single vacancy, and we utilize an inhomogeneous bond-operator approach to study the induced order and its excitations as function of the defect concentration. We predict that percent-level defects are sufficient to produce bulk signatures of altermagnetism.

</details>

### [Mode-Selective Raman Polarization Switching in the Layered Mott Insulator VOCl](https://arxiv.org/abs/2612.28527)
*Chinmay K. Mohanty, Igor Antoniazzi, Tomasz Wo\.zniak et al.* · `cond-mat.mtrl-sci` · arXiv:2612.28527v1 · relevance 0.10

- **In one sentence**: Raman scattering in the layered Mott insulator VOCl shows that tuning the excitation laser energy switches the preferred polarization of specific phonon modes by about 90°, with the switching windows differing by mode and persisting across magnetic and paramagnetic phases and in exfoliated flakes.
- **In plain words**: Researchers shone polarized laser light on a layered crystal called VOCl and looked at the vibrations of its atoms through the light that scatters back. By changing the color (energy) of the laser, they found that the direction in which some vibrations scatter most strongly rotates by nearly a right angle, while another vibration keeps its direction. The effect still appears when the material is no longer magnetically ordered, and it also shows up in thin flakes peeled from the crystal.
- **Why it matters**: The work shows a way to choose, by laser color alone, which vibrations respond to light in which direction, which could be useful for probing anisotropic layered materials. The text does not establish any device or application, so its practical reach is unclear.
- **Background needed**: - Raman scattering: light that bounces off a material after exchanging a small amount of energy with its atomic vibrations (phonons); the shift in color reveals the vibrations.
- Polarization: the orientation of the light's electric field; the scattered signal's strength depends on the angle between the light and the crystal axes.
- Phonon modes (labeled A_g^1, A_g^2, A_g^3 here): distinct symmetry patterns of atomic vibration.
- Raman tensor: a mathematical object describing how each vibration couples to light in different directions.
- Mott insulator: a material that should conduct electricity based on band theory but does not, because electrons strongly repel each other.
- Anisotropic: having properties that differ with direction; layered means the crystal is built from stacked sheets.
- Antiferromagnetic vs. paramagnetic: ordered (alternating magnetic spins) versus disordered magnetic states.
- Exfoliated flakes: very thin pieces peeled from a bulk crystal. · level: research-level

<details><summary>Original abstract</summary>

Optical resonances offer a route to tailoring polarization-dependent light-matter interactions in anisotropic layered materials. Here, we demonstrate mode-selective Raman polarization switching in the layered Mott insulator VOCl. Tuning the excitation energy switches the dominant polarization direction of the $\mathrm{A_g^1}$ phonon by nearly $90^\circ$ between 1.96 and 2.21 eV and that of the $\mathrm{A_g^3}$ phonon between 2.21 and 2.41 eV, whereas the $\mathrm{A_g^2}$ mode retains its preferred orientation. Optical absorption measurements and complex Raman-tensor analysis indicate that these distinct switching intervals are consistent with mode-dependent coupling to anisotropic electronic resonances. Remarkably, the switching persists in both the antiferromagnetic and paramagnetic phases, demonstrating that magnetic ordering is not essential for this effect. Furthermore, the switching is also observed in exfoliated VOCl flakes. These findings reveal an excitation-energy-selective route to tailoring phonon-specific polarized Raman responses in layered magnetic materials.

</details>

## Soft matter and polymers

### [Quantitative and Parameter-Free Prediction of Virus Diffusion in a Crowded Polymer Solution](https://arxiv.org/abs/2612.28110)
*Amit Varakhedkar, Silpa Mariya, P. Sunthar et al.* · `cond-mat.soft` · arXiv:2612.28110v1 · relevance 0.13

- **In one sentence**: Brownian dynamics simulations with fluctuating hydrodynamics, refined toward the continuous-chain limit, predict the diffusion of two semiflexible viruses (PVM and M13) in semidilute polymer solutions and attribute their universal concentration dependence to a concentration-independent smallest accessible pore size.
- **In plain words**: Tiny rod-shaped viruses move through solutions of long polymer chains, a bit like a swimmer moving through a tangled net of ropes. This paper uses computer simulations to predict how fast two such viruses diffuse, and says the predictions match experimental measurements without any fitted adjustable settings. The authors also find that the narrowest gaps in the polymer mesh settle to a fixed size once the solution is concentrated enough, which may explain why very different viruses slow down in the same way.
- **Why it matters**: Filament diffusion in crowded polymer networks is relevant to drug and gene delivery, and to biophysics of cell interiors, though the text does not address these applications directly. The main methodological point, that coarse-grained models systematically overestimate mobility and that refining the model removes this bias, could matter for other simulations of polymer-crowded systems.
- **Background needed**: - Diffusion: the random jiggling motion by which particles spread out over time; "mobility" describes how easily they move.
- Semidilute polymer solution: polymer chains are dense enough to overlap and form a mesh, but not so dense that they form a solid.
- Overlap concentration: the threshold concentration at which polymer coils begin to touch one another; data from different systems collapse onto one curve when concentration is scaled by this value.
- Semiflexible filament: a rod-like object that bends slightly, like the viruses PVM and M13 studied here.
- Brownian dynamics: a simulation method that tracks particles being kicked around by a surrounding fluid.
- Hydrodynamic interactions: the way moving particles drag the surrounding fluid and affect each other.
- Coarse-graining: representing a chain as a series of linked beads; fewer beads is cheaper but less accurate, and "fine-graining" means adding beads to approach the continuous limit.
- Accessible volume: the region of space a filament can reach given the surrounding polymer mesh. · level: research-level

<details><summary>Original abstract</summary>

Filamentous particles exhibit a remarkable universality in their diffusion through semidilute polymer solutions, with their normalized diffusivities collapsing onto a common curve when polymer concentration is scaled by the overlap concentration. However, the microscopic origin of this behavior, despite substantial differences in filament geometry and polymer chemistry, remains unclear. Moreover, quantitatively predicting this transport is challenging because coarse-grained representations of the background polymer introduce systematic discretization effects. Here, we investigate the diffusion of two semiflexible viruses, PVM and M13, in polymer solutions using Brownian dynamics simulations incorporating fluctuating hydrodynamic interactions. By employing successive fine-graining to approach the continuous-chain limit, we obtain parameter-free predictions of filament dynamics that quantitatively reproduce experimental measurements. We show that finite-chain discretization systematically overestimates filament mobility by underrepresenting the dimensions of the narrow passages in the polymer mesh. Analysis of the local accessible volume surrounding the filaments reveals that the smallest accessible pore approaches a well-defined, concentration-independent length scale in the semidilute regime. This limiting local geometry provides a microscopic explanation for the universal concentration dependence of filament diffusion observed across different viruses and polymer solutions.

</details>

### [Micromorphic Theory for Wave Propagation in One-Dimensional Chiral Beams Incorporating Higher-Order Inertial Terms](https://arxiv.org/abs/2612.29094)
*Mohsen Farsiani, Anil Misra, Payam Poorsolhjouy* · `cond-mat.soft` · arXiv:2612.29094v1 · relevance 0.08

- **In one sentence**: A higher-order micromorphic continuum model, built from granular micromechanics, is developed for dispersive wave propagation in one-dimensional chiral beams, including micro-inertia effects that shape band gaps and high-wavenumber behavior.
- **In plain words**: This paper studies how waves travel through a thin beam whose internal structure is made of tiny grains arranged in a twisted, "handed" pattern. The authors build a simplified mathematical model that links what happens between individual grains to how the whole beam behaves when it vibrates. The text reports that the model predicts some wave modes being blocked in certain frequency ranges and that the twisted structure makes the beam move sideways even when it is only stretched.
- **Why it matters**: The work offers a theoretical route to designing elastic waveguides and metamaterials whose wave behavior is set by their microstructure. The text does not include experimental validation or comparisons with other models, so its practical reach is uncertain.
- **Background needed**: - Chiral (handed) structures: materials whose geometry cannot be superimposed on its mirror image, which can couple stretching to twisting or sideways motion.
- Continuum mechanics: describing a material as a smooth medium rather than individual particles.
- Micromorphic / generalized continuum theory: extends the simple model by adding extra internal degrees of freedom, such as local rotations of microscopic grains.
- Micro-inertia: the resistance of these internal grain motions to acceleration, which matters at short wavelengths.
- Dispersion: the dependence of wave speed on wavelength or frequency.
- Band gap: a range of frequencies in which waves cannot propagate through the structure.
- Homogenization: replacing a detailed microstructure with an equivalent effective medium. · level: research-level

<details><summary>Original abstract</summary>

Chiral mechanical systems offer opportunities to control elastic waves in architected materials, yet the mechanisms linking microscale interactions to macroscopic chirality and dynamics remain insufficiently understood. Here, a higher-order micromorphic continuum framework is developed for wave propagation in one-dimensional chiral beams with granular microstructure. A granular micromechanics approach (GMA) connects grain-scale interactions to macroscopic responses. The granular motif intrinsically couples axial stretch, shear deformation, and micro-rotations, generating non-classical transverse motions under purely extensional loading. Homogenization yields a one-dimensional micromorphic medium of degree one, introducing microstructural degrees of freedom beyond classical kinematics while retaining the essential mechanisms of mechanical chirality. The theory incorporates higher-order grain interactions to describe dispersive wave propagation. Notably, micro-inertial terms derived directly from granular kinematics reveal how micro-inertia governs acoustic band gaps and high-wavenumber horizontal asymptotes. Constitutive relations follow systematically from the micromechanical structure, establishing explicit micro-macro connections. The governing equations of motion and variationally consistent boundary conditions are obtained within a unified formulation. Wave dispersion analysis shows that the interplay between chiral coupling and wavelength selectively controls the propagation of different wave modes. By bridging granular micromechanics and generalized continuum theory, this framework explains how microscale chiral interactions generate macroscopic dynamic responses, informing the design of chiral elastic waveguides and metamaterials with tailored dispersive properties.

</details>

## AI for chemistry and materials

### [Towards more accurate transferable machine-learned interatomic potentials: chemistry-dependent errors in organic liquid thermodynamics](https://arxiv.org/abs/2612.28723)
*Imogen Daisy Smith, Marcello Sega* · `physics.chem-ph` · arXiv:2612.28723v1 · relevance 0.24

- **In one sentence**: This paper benchmarks the transferable machine-learned force field MACE-OFF24(M) on bulk and interfacial properties of 146 neat organic solvents and traces its errors to specific chemical families, such as halogenated compounds and flexible aliphatics.
- **In plain words**: Computer simulations can predict how liquids behave, but they rely on a set of rules for how molecules push and pull on each other. This paper tests one such AI-trained rule set on 146 common organic liquids and compares its predictions with lab measurements and a standard older method. The authors found the errors depend strongly on the type of chemistry: the model overestimates some squeezing and expansion behaviour and underestimates surface tension for halogenated compounds and flexible hydrocarbons, but does better for liquids with several hydrogen-bonding groups.
- **Why it matters**: Machine-learned force fields are increasingly used as fast stand-ins for expensive quantum calculations, so knowing where they systematically fail is needed before trusting them for real condensed-phase work. The paper points to concrete remedies, such as sampling more chemically targeted bulk and interface configurations, but the text does not show that these fixes have been tried.
- **Background needed**: - Interatomic potential: a mathematical rule giving the energy of a set of atoms from their positions; used to drive molecular dynamics simulations.
- Machine-learned potential (MLIP): a potential whose rules are fitted to quantum-chemistry calculations, offering near-quantum accuracy at much lower cost.
- Transferable force field: one trained once and applied to many different molecules without retraining.
- Thermodynamic response functions: properties describing how a liquid's volume or energy changes under pressure or temperature, such as isothermal compressibility and volumetric expansion coefficient.
- Enthalpy of vaporisation and surface tension: measures of how strongly molecules hold together in the liquid and at its surface.
- Molecular clustering: a comparison method that checks how the model handles small groups of molecules, used here as a reference against experiment and an empirical force field.
- Training dataset: the set of quantum-calculated structures the model learned from; its gaps can explain its errors. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Machine-learned interatomic potentials (MLIPs) offer a route to simulations with ab initio accuracy at orders of magnitude lower computational cost, but their development for condensed-phase applications requires identifying systematic deficiencies in their description of intermolecular interactions. Here, we use MACE-OFF24(M), a short-range transferable force field for organic molecules, to evaluate density, isothermal compressibility, volumetric expansion coefficient, enthalpy of vaporisation and surface tension, starting from a benchmark of 146 neat organic solvents from the Virtual Chemistry database. Comparison with experimental data and an empirical force field through molecular clustering reveals a pronounced dependence of prediction errors on molecular chemistry, with particularly large overestimations of thermodynamic response functions and underestimations of surface tension for halogenated compounds and flexible aliphatics, contrasting with the considerably better description of response functions in polyfunctional hydrogen-bonding liquids. These findings, together with an analysis of the training dataset, motivate chemically targeted sampling of bulk and interfacial configurations, alongside an assessment of the choice of reference electronic structure method and interaction range.

</details>

### [FieldForge: A Pretraining and Post-Training Framework for Flow-Based Crystal Generation](https://arxiv.org/abs/2612.26436)
*Jiahao Pi, Yijun Li, Shiqian Tan et al.* · `cond-mat.mtrl-sci` · arXiv:2612.26436v1 · relevance 0.23

- **In one sentence**: FieldForge is a flow-matching crystal generator trained in three stages (pretraining, supervised fine-tuning, and reinforcement learning with a critic-free GRPO-style update) that aims to produce stable, unique, and novel crystal structures, evaluated on the LeMat-GenBench MP-20 and Alex-MP-20 tracks.
- **In plain words**: This paper describes an AI system that invents new crystal structures, the atomic arrangements that make up materials like metals, ceramics, and semiconductors. The goal is to generate materials that are physically stable enough to make, but still different from anything already catalogued. The authors report that their pretrained model scores best on two standard measures of stable, unique, novel outputs, and that adding fine-tuning and reinforcement learning improves results further.
- **Why it matters**: Finding new stable materials is slow and expensive, so generative models that propose candidates could speed up screening for useful properties. The text reports that three candidates show promising mechanical, dielectric, or electronic transport properties, but these are preliminary computational estimates, not experimental confirmation.
- **Background needed**: - A crystal is a solid whose atoms sit in a repeating three-dimensional pattern; a "unit cell" is the smallest repeating block.
- Generative AI here means a model that learns from known examples and then produces new ones.
- Flow matching is a training method that learns how to smoothly move random noise into realistic structures.
- Pretraining, fine-tuning, and reinforcement learning (RL) are successive training stages; RL improves the model by rewarding good outputs.
- GRPO is a reinforcement learning recipe that compares outputs within a group rather than training a separate value-estimating critic.
- Stability is estimated with an interatomic potential, a fast approximate energy model, not with full quantum calculations.
- SUN/MSUN rates: the share of outputs that are stable (or metastable), unique, and novel relative to known databases such as Materials Project (MP-20 and Alex-MP-20 are benchmark subsets).
- Approximate computational estimates still require experimental or higher-accuracy validation. · level: research-level
- Matched keywords: materials discovery, interatomic potential

<details><summary>Original abstract</summary>

Generating thermodynamically competitive crystals while retaining novelty remains a central challenge in materials discovery. To address this challenge, we present FieldForge, a flow-based training framework that unifies pretraining (PT), supervised fine-tuning (SFT), and reinforcement learning (RL) within a single crystal generator. Pretraining combines a Transformer supporting variable atom counts with flow matching, while respecting crystal geometry throughout the generative process. SFT then adapts the pretrained generative distribution through controlled data selection, preparing the generator for RL without introducing additional training structures. RL uses a GRPO-inspired critic-free policy update to refine the same velocity field using stability, novelty, and diversity rewards, with stability estimates provided by an interatomic potential. On the MP-20 track of LeMat-GenBench, the pretrained FieldForge model achieves state-of-the-art stable-unique-novel (SUN) and metastable-unique-novel (MSUN) rates, combining thermodynamic quality with uniqueness and novelty. SFT followed by RL further improves generation performance on both MP-20 and Alex-MP-20, demonstrating the effectiveness of the complete training framework. Generated crystals match 55 ICSD-linked Materials Project entries absent from MP-20. Property calculations identify three candidates with promising mechanical, dielectric, or electronic transport properties.

</details>

## Biochemistry

### [Expression, purification, and structural characterization of Chelonia mydas G6PC3](https://www.biorxiv.org/content/10.64898/2026.12.18.775095v1)
*hu, h.; Guo, X.; Zhang, G. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.18.775095 v1 · relevance 0.11

- **In one sentence**: A methods report on expressing, purifying and doing early cryo-EM screening of the green sea turtle ortholog of the ER membrane enzyme G6PC3, including particle dimers and an ALFA-tag nanobody test.
- **In plain words**: This paper is about preparing a protein from the green sea turtle, a version of a human enzyme linked to a blood disorder, so that its three-dimensional shape can be studied. The authors tested several versions from different species and picked the turtle one because it made enough protein and behaved well in a purification step. They then produced, purified, and looked at it with an electron microscope, seeing particles that pair up as dimers.
- **Why it matters**: Loss of this enzyme in people causes severe congenital neutropenia, a condition with too few neutrophils (infection-fighting white blood cells), so a usable structure could help explain how it works. The text reports only a workflow and early 2D images, not a full structure, so its wider significance is still uncertain.
- **Background needed**: - G6PC3 is a membrane enzyme in the endoplasmic reticulum, an internal compartment of the cell.
- It removes a sugar-like metabolite (1,5-anhydroglucitol-6-phosphate) that can block glycolysis, the cell's sugar-burning pathway, when it builds up.
- Loss-of-function mutations in the human gene cause severe congenital neutropenia type 4.
- An ortholog is the same gene in a different species; scientists screen orthologs to find one that is easier to make in the lab.
- Cryo-EM (cryogenic electron microscopy) freezes molecules and images them to reveal their shape; 2D classification groups the particle images into view types.
- Membrane proteins must be extracted with detergent-like agents to be purified; an ALFA tag is a small added sequence used to help identify or bind the protein, here via a nanobody (a small antibody fragment). · level: research-level

<details><summary>Original abstract</summary>

Glucose-6-phosphatase catalytic subunit 3 (G6PC3), also known as G6Pase-{beta}, is an endoplasmic reticulum (ER) membrane phosphatase that plays a crucial role in neutrophil function and survival. Together with the glucose-6-phosphate transporter (G6PT), G6PC3 removes 1,5-anhydroglucitol-6-phosphate, a metabolite that inhibits hexokinases and impairs glycolysis when it builds up. Loss-of-function variants in the human G6PC3 gene cause severe congenital neutropenia type 4. Structural studies of G6PC3 require the production of purified, homogeneous protein suitable for cryo-electron microscopy (cryo-EM). Here, we screened G6PC3 orthologs by transient transfection and identified the green sea turtle (Chelonia mydas) G6PC3 ortholog (ChmG6PC3) as a promising candidate based on its expression level and size-exclusion chromatography (SEC) profile. We then expressed ChmG6PC3 in HEK293S GnTI- cells using the pEG-BacMam system and purified it in lauryl maltose neopentyl glycol and cholesteryl hemisuccinate. SEC analysis and cryo-EM two-dimensional (2D) classification revealed particles assembled in dimers. To provide an additional feature for particle analysis, we fused an ALFA tag to the C terminus of ChmG6PC3. Cryo-EM 2D classification of the tagged protein in the presence of an anti-ALFA nanobody showed features consistent with nanobody binding. This workflow provides a starting point for further optimization and structural characterization of G6PC3 by cryo-EM.

</details>

### [Structure and reconstitution of MARCH5 define a RING-CTE interface required for membrane protein ubiquitylation](https://www.biorxiv.org/content/10.64898/2026.12.16.774679v1)
*Acquaviva, B.; Granados-Villanueva, D.; Rossow, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.16.774679 v1 · relevance 0.06

- **In one sentence**: Cryo-EM and crystal structures of full-length human MARCH5 reveal a homodimer whose C-terminal extension docks onto the partner's RING domain, and mutagenesis and reconstitution assays link this RING-CTE interface to dimer integrity and ubiquitylation of the membrane protein Fis1.
- **In plain words**: Cells use small tags called ubiquitin to mark damaged or unneeded proteins for removal, and enzymes called E3 ligases decide which proteins get tagged. This paper studies MARCH5, an E3 ligase anchored in the membrane of mitochondria, the cell's energy-producing compartments. The authors determined its three-dimensional shape at moderate-to-high resolution and found that two copies pair up, with one part of each copy fitting onto the active region of the other.
- **Why it matters**: MARCH5 affects mitochondrial shape and cell death and has been flagged as a possible cancer vulnerability, so a structural map of how it works may help in designing inhibitors. The text also suggests a similar arrangement may exist in the yeast relative Doa10 and in the related MARCH family, but this is a suggestion from one yeast ortholog rather than a broad demonstration.
- **Background needed**: - E3 ubiquitin ligase: an enzyme that attaches ubiquitin tags to target proteins, marking them for disposal or signaling.
- MARCH family: membrane-anchored E3 ligases that help control quality of membrane proteins in various cell compartments.
- RING domain: a compact structural module in many E3 ligases that carries out the tagging chemistry.
- C-terminal extension (CTE): the tail end of the protein chain, here shown to contact the partner copy.
- Homodimer: two identical protein copies bound together.
- Cryo-EM and crystal structures: imaging and X-ray methods for determining 3D protein shapes at atomic or near-atomic detail.
- Fis1: a mitochondrial membrane protein used here as a full-length substrate.
- Reconstitution: rebuilding the process from purified parts in a test tube to see what each part is needed for.
- Knockout and complementation: deleting a gene in cells, then restoring a version of it to test which features matter. · level: research-level

<details><summary>Original abstract</summary>

The MARCH family of membrane-anchored RING-CH E3 ubiquitin ligases play key roles in membrane protein quality control across cellular compartments, yet structural information on metazoan family members has been limited. MARCH5, the only mitochondrial member of the family, regulates mitochondrial dynamics and apoptosis and has emerged as a cancer vulnerability. How MARCH5 is organized and regulated has remained unclear. Here, we report a 4.1 angstrom cryo-EM structure of full-length human MARCH5 that reveals a homodimer in which the C-terminal extension (CTE) of one protomer docks onto the RING domain of the other, and a 2.4 angstrom crystal structure that resolves this RING-CTE interface in detail. Using a reconstituted system that exhibits physiological substrate selectivity, we show that disrupting the RING-CTE interface compromises dimer integrity and impairs ubiquitylation of Fis1, a full-length membrane protein substrate. A similar requirement for the CTE in yeast Doa10, the ortholog of MARCH6, suggests that this interface may be shared across MARCH ligases. Structure-guided mutagenesis further implicates a conserved amphipathic helix and auto-ubiquitylation in MARCH5 function, and complementation of MARCH5 knockout cells largely corroborates these findings. Together, our results identify the RING-CTE interface as important for supporting MARCH5 dimer integrity and ligase activity and provide a structural basis for developing MARCH5 inhibitors.

</details>

## Pharmacology and drug discovery

### [AI-Driven Drug Repurposing for Glioblastoma with Experimental Validation](https://www.biorxiv.org/content/10.64898/2026.12.11.773251v1)
*Wang, D.; Song, G.; Zeng, T. H.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.11.773251 v1 · relevance 0.14

- **In one sentence**: A computational screen (Boltz-2 and AutoDock Vina docking of 244 FDA-approved drugs against TOP2A, filtered for brain penetration) followed by lab tests of three top hits on GL261 mouse glioblastoma cells, finding amsacrine most potent.
- **In plain words**: Glioblastoma is an aggressive brain cancer with a grim outlook, and finding new uses for existing approved drugs can be faster than developing new ones. The researchers used computer models to predict which approved drugs would bind best to a cancer-linked protein called TOP2A, then tested the top three in mouse glioblastoma cells. All three killed cells in a dose- and time-dependent way, and the order of lab potency matched the order of predicted binding strength.
- **Why it matters**: The study tests whether a fast computer prediction can serve as a first-pass filter for choosing cancer drugs to test in the lab, which could save time and cost. It flags amsacrine, a drug that has received little attention for this cancer, as a candidate for further work. Whether the approach generalizes beyond these three compounds, one cell line, and one protein is not shown by this text.</why>
<parameter name="background">- Glioblastoma (GBM): the most common and deadliest primary brain tumor in adults; median survival is about 15 to 18 months.
- Drug repurposing: finding new uses for drugs already approved for other conditions, which skips some early safety and development steps.
- Molecular docking: computer simulation of how well a small molecule fits and binds to a protein; more negative kcal/mol values indicate stronger predicted binding.
- TOP2A (topoisomerase II alpha): an enzyme needed when cells divide; it is more active in tumor tissue here.
- TCGA and GTEx: public databases of gene activity in tumors and normal tissue, used to compare them.
- GL261: a mouse brain tumor cell line used as a laboratory model; results in mouse cells do not directly establish effects in humans.
- Blood-brain barrier: the filter that limits which drugs reach the brain.
- Dose- and time-dependent: effect grows with higher concentration and longer exposure.
- Micromolar (µM): a very small concentration unit.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Glioblastoma multiforme (GBM) remains the most lethal primary brain malignancy in adults, with a median prognosis of 15 to 18 months. Drug repurposing offers a way for new therapeutics that would bypass the cost and timeframe of de novo development, but candidate prioritization remains a bottleneck. This study asked whether deep learning-based docking affinity predicts cellular efficacy well enough to serve as a first-pass screen for GBM drug candidates. Differential expression analysis of TCGA-GBM against GTEX normal brain tissue identified 17,936 differentially expressed genes from 55,798 tested. Topoisomerase II alpha (TOP2A) was selected as the primary target on the basis of strong upregulation in tumor tissue and a significant association between high expression and reduced overall survival (log-rank p = 0.031). A library of 244 FDA-approved compounds was docked against TOP2A using Boltz-2 with AutoDock Vina as a corroborating method and filtered for predicted blood-brain barrier penetration using CNS Multiparameter Optimization scoring. The three highest-affinity compounds clearing the filter were amsacrine (-10.3 kcal/mol), teniposide (-9.7 kcal/mol), and doxorubicin (-8.9 kcal/mol). All three compounds were tested against GL261 murine glioblastoma cells at 0.04, 0.2, and 1.0 micro Molar over four days, quantified by two independent methods: automated cell counting at the Day 4 endpoint and daily phase-contrast imaging with AI-based segmentation. Every compound reduced viability in a dose- and time-dependent manner, reaching approximately 99% inhibition at 1.0 micro Molar. At the two sub-saturating concentrations, experimental potency ranked amsacrine > teniposide > doxorubicin, matching the rank order of predicted binding affinity, with significant cross-compound differences at both 0.04 micro molar (F = 56.3, p = 1.3 X 10-) and 0.2 micro lolar (F = 11.1, p = 0.0096). The two quantification methods agreed on this order independently. Amsacrine, which has received little attention in the GBM repurposing literature relative to teniposide and doxorubicin, was the most potent compound tested. These results support deep learning docking affinity as a useful prioritization signal for GBM drug repurposing and identify amsacrine as a candidate warranting evaluation in human glioblastoma cell lines and in vivo models.

</details>

## Computational and systems biology

### [Bootstrapping methods for GRN inference](https://www.biorxiv.org/content/10.64898/2026.12.17.774853v1)
*Morgan, D. L. L.; Sonnhammer, E. L. L.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.17.774853 v1 · relevance 0.14

- **In one sentence**: A book chapter reviewing how bootstrapping and stability selection (TIGRESS, NestBoot) can make gene regulatory network inference more reliable, with benchmarking examples using the pyGS package.
- **In plain words**: This chapter is about working out which genes control which other genes from noisy experimental data. Many existing methods give unstable answers and no sense of how confident to be in each link. The authors describe how repeatedly resampling the data, a statistical technique called bootstrapping, can help rate how stable each predicted link is and filter out likely false ones.
- **Why it matters**: Gene regulatory maps are used to understand cell behaviour and disease, so trustworthy confidence estimates matter for interpreting them. The text is a tutorial-style chapter, so it mainly offers a practical guide; it does not report new results, and its impact beyond this field is unclear from the text alone.
- **Background needed**: - Gene regulatory network (GRN): a map of which genes switch other genes on or off.
- Inference: estimating that map from measured data, such as gene activity levels across many experiments.
- Bootstrapping: repeatedly re-sampling the data with replacement and re-running the analysis to see how consistent the results are.
- Stability selection: keeping only the links that show up consistently across these re-runs.
- False discovery rate: the share of reported links that are actually spurious.
- Perturbation data: measurements taken after deliberately disturbing genes, used to infer cause and effect. · level: research-level

<details><summary>Original abstract</summary>

Gene regulatory network (GRN) inference provides critical insights into the transcriptional mechanisms governing cellular processes. While numerous inference algorithms have been developed - ranging from simple linear regression models to pipeline frameworks - many methods suffer from high variability and sensitivity to noise, and do not provide confidence estimates. This chapter explores how bootstrapping and stability selection techniques enhance the reliability of GRN predictions. By repeatedly resampling data across conditions and perturbations, bootstrapping frameworks such as TIGRESS and NestBoot assess link stability, control the false discovery rate, and eliminate spurious regulatory interactions. We explain the theoretical foundations and demonstrate practical benchmarking of these methods using the pyGS package. The examples show how integrating bootstrapping into GRN inference protocols can yield reliable GRNs from noisy biological datasets.

</details>

### [Cells are not sentences: rank-based tokenization in single-cell foundation models limits the capture of gene regulation](https://www.biorxiv.org/content/10.64898/2026.12.16.774671v1)
*Xue, Z.; Gao, Y.; Jia, Y. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.16.774671 v1 · relevance 0.12

- **In one sentence**: This paper tests whether rank-tokenized single-cell foundation models learn gene co-variation caused by regulation or only rank-based co-occurrence, and finds limited regulatory information in their representations compared with expression-based approaches.
- **In plain words**: Single-cell foundation models are large AI models trained on gene activity measurements from individual cells. This paper asks whether these models, which turn each cell into a sequence of genes sorted by activity level, actually learn how genes regulate one another. The authors report that the rank-based models mostly picked up which genes tend to appear near each other in those sorted lists, not which genes rise and fall together, and so did little better than simpler methods at regulatory and perturbation prediction.
- **Why it matters**: Single-cell foundation models are being promoted for mapping gene regulation and predicting how cells respond to genetic changes, so a finding that their core input format limits this is relevant to how the field designs them. The text is a preprint abstract, so the scope of the evidence beyond the summarized experiments is not visible to me.
- **Background needed**: - Gene expression: how strongly a gene is active in a cell, often measured by counting its RNA molecules.
- Single-cell data: measurements taken cell by cell, often with thousands of genes per cell.
- Foundation model: a large neural network pretrained on broad data and then reused for other tasks, here adapted from language-model designs.
- Rank tokenization: converting each cell into a list of gene names ordered from most to least active, treated like words in a sentence.
- Co-occurrence vs. co-variation: co-occurrence means two genes appear together in similar rank positions across cells; co-variation means their expression levels change together.
- Gene regulatory network (GRN): a map of which genes control other genes.
- Perturbation prediction: forecasting how cells change after a gene is knocked down or otherwise altered (here via CRISPRi).
- Baselines: simple reference methods such as PCA (a standard dimension-reduction technique) or a mean-response predictor. · level: research-level

<details><summary>Original abstract</summary>

Single-cell foundation models (scFMs) learn representations of gene expression by treating cells as sequences of gene tokens, often ordered by expression rank. These models perform competitively in benchmarks of cell-type classification, yet they often provide limited improvements over simpler methods for regulatory network inference and perturbation prediction. Here we investigate whether these limitations relate to the gene relationships learned during pretraining. Specifically, we distinguish co-occurrence, reflecting shared rank contexts across cells, from co-variation, reflecting coordinated changes in expression levels. Two genes can occupy distant positions in expression-ranked sequences yet co-vary as a result of regulatory interactions. We thus test which relationships rank-based models learn and whether these model representations provide regulatory information beyond these statistical associations. During training, rank-tokenized transformers aligned their gene geometry with rank co-occurrence rather than co-variation, whereas expression-based approaches aligned substantially better. In GRN inference evaluation, rank-tokenized models recovered the simulated GRN at near-chance levels, while expression-aware approaches achieved higher recovery. In real single-cell data, pretrained embeddings recovered ChIP-seq interactions comparably to atlas-scale PCA and co-occurrence. Across T-cell states, changes in model-derived gene similarities showed little correspondence with changes in CRISPRi effects. Their representations also did not improve over a simple mean baseline in perturbation-response prediction, compared to substantially larger gains from external gene knowledge. Thus, capturing ranking-derived associations did not translate into substantial additional performance for regulatory prediction. These findings show that rank-tokenized training can reinforce gene co-occurrence without capturing co-variation caused by gene regulation. We identify expression encoding and training objectives as joint priorities for improving scFMs for regulatory inference and perturbation prediction. Our study exposes a limitation of adapting language-model formulations to single-cell data. Progress towards mechanistic cell modeling should therefore be assessed by whether alternative encoding approaches capture state-dependent gene regulatory effects, beyond their performance in cell-level classification and transfer.

</details>

## Neuroscience

### [Discrete Neural Coding of Visual Stimuli in the Kemeny Rank Space](https://www.biorxiv.org/content/10.64898/2026.12.16.774407v1)
*Zhou, Y.; Hsu, D. F.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.16.774407 v1 · relevance 0.10

- **In one sentence**: The paper introduces a "Kemeny rank space" framework that represents visual stimuli by the ranking of responses across a neuronal population, and derives training-free reconstruction algorithms for full, partial, and noisy rank information.
- **In plain words**: The paper asks whether the simple order in which a large group of visual neurons rank their responses to an image is enough to rebuild that image. The authors formalize this rank-based encoding and show, in their own tests on natural images, that reconstruction works with about 22,000 neurons and reaches roughly 80 dB signal-to-noise ratio, which they describe as almost loss-free. They also report that the method needs no training and holds up under noise.
- **Why it matters**: It tests whether throwing away exact response magnitudes and keeping only their ranking loses information, a question relevant to how sensory systems might encode signals cheaply. The link to real brain processing is not established by the text, so its practical relevance to neuroscience remains uncertain.
- **Background needed**: - Rank-order coding: representing a stimulus by which neurons respond most, second most, and so on, rather than by their exact firing rates.
- Signal-to-noise ratio (SNR, in dB): a measure of how faithful a reconstruction is to the original; higher means closer match.
- Look-up table (LUT): a stored table mapping patterns to outputs; the earlier decoding method here relied on one trained on natural images.
- Kemeny rank: a ranking-aggregation concept from voting theory, used here as the mathematical space for the representation.
- Quantization and discretization: turning continuous values into a finite set of levels or steps.
- Score function, rank function, rank-score function: the paper's formal pieces linking raw responses, their ordering, and the values assigned to each rank. · level: research-level

<details><summary>Original abstract</summary>

Rank-based neural representation has been suggested as a method for encoding sensory information. For instance, in vision, this method is known as rank-order coding, where visual stimuli are represented by the ranking of responses from a population of visual neurons. Previously, a decoding method using a look-up table (LUT) trained on natural images could achieve a recognizable recovery with a signal-to-noise ratio (SNR) of up to 15dB. However, the full representational capability of rank-based representation has not been fully established, particularly regarding whether information is lost by exclusively using the rank of a neuronal population. The present work addresses these questions by introducing the Kemeny rank space as a framework for signal representation. We formally investigate the relationship between continuous stimuli and their discrete representation using the ranks of a neuronal population. We formalize the encoding process by introducing the notion of a scoring system that includes a score function, a rank function and a rank-score function. We then derive reconstruction algorithms for recovering the input stimuli from full rank function, partial rank function as well as under noisy conditions. We demonstrate that, with[~]22, 000 neurons - the same number of neurons as in the LUT-based algorithm - natural images can be recovered with an 80dB SNR, almost loss-free. Importantly, this is accomplished without the need for any training. We show that the representation in the Kemeny space can be considered as a simultaneous discretization and quantization scheme, and the SNR increases log-linearly as the number of neurons increases. Furthermore, we demonstrate that the representation is robust to noise. The result we obtained here suggests that under appropriate conditions, rank function of the population response can be used to faithfully represent sensory stimuli in the absence of an exact score function. This opens new avenues for understanding neural processing within the Kemeny rank space representation.

</details>

### [Functional organization of social cognition and language in the human hippocampus](https://www.biorxiv.org/content/10.64898/2026.12.17.774931v1)
*Faul, I.; Deen, B.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.17.774931 v1 · relevance 0.09

- **In one sentence**: Precision fMRI in individual participants maps how hippocampal subregions respond to places, people, and language, and how they couple with cortical networks, testing whether the neocortical social-spatial and language organization extends into the hippocampus.
- **In plain words**: The hippocampus is best known for memory, but this paper asks whether it also has regions that respond to social content (people), spatial content (places), and language. Using brain scans of each participant over many tasks, the authors found separate hippocampal subregions for places and for people, plus a language-responsive subregion that, unlike language areas in the outer cortex, did not respond only to linguistic content.</plain>
<parameter name="why">It suggests the hippocampus is organized by content in a way that mirrors parts of the cerebral cortex, which matters for models of how memory systems interact with broader thinking. The text does not establish the functional consequences of these patterns, so the link to specific behaviors remains open.</why>
<parameter name="background">- The hippocampus is a deep brain structure traditionally linked to declarative (episodic and factual) memory.
- Functional MRI (fMRI) measures brain activity indirectly through blood-flow changes while people perform tasks.
- "Precision fMRI" means scanning individual people extensively, rather than averaging across groups, to map fine-grained organization.
- The "default network" is a set of cortical regions active during rest and internally directed thought; the paper describes a social-spatial split within it.
- "Selectivity" means a region responds more strongly to one type of content than to others.
- The hippocampus runs along a long axis, from the head (front) to the body (middle/back); the paper reports subregion distributions along this axis.
- "Coupling" refers to correlated activity between regions over time, used here to link hippocampal subregions to cortical networks.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Beyond its established role in declarative memory, the hippocampus has been argued to contribute to a range of high-level cognitive domains including social cognition and language processing. However, the functional organization of hippocampal responses to high-level cognition in humans remains poorly understood. In association cortex, distinct large-scale networks support domains such as social and spatial cognition and language, but it remains unclear whether this organization is recapitulated in the hippocampus. Here, we addressed this question using precision fMRI in individual participants scanned extensively across a broad task battery. The hippocampus contained functionally distinct subregions responsive to places and people, as well as a language-responsive subregion which, unlike neocortical language regions, was not selective for linguistic content. Subregions were organized along the long axis, with place- and language-preferring subregions concentrated in the hippocampal head and person-preferring subregions in the body. Person- and place-preferring subregions were preferentially coupled with cortical networks of matching content preference. Together, these findings indicate that the social-spatial dissociation that organizes the default network extends into the hippocampus, whereas the language selectivity of neocortex does not. These results inform models of how the hippocampus interacts with association cortex to support high-level cognition.

</details>

## Genetics and genomics

### [Sex-biased population genetic models of local ancestry: a phase-type distribution approach](https://www.biorxiv.org/content/10.64898/2026.12.16.773803v1)
*Gonzalez-Delgado, J.; Serdiuk, A.; Krim-Yee, V. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.16.773803 v1 · relevance 0.09

- **In one sentence**: The paper extends tract-length-based inference of admixture history to sex-biased migration and the X chromosome, using Markovian approximations of recombination modeled as quotient Markov chains and phase-type distributions, implemented in the tracts 2.0 software.
- **In plain words**: When populations mix, each person's genome becomes a patchwork of stretches inherited from different ancestral groups. The lengths of these stretches reveal when the mixing happened and how much it happened, and this paper extends that method so it can also tell whether the mixing was driven more by men or by women. The authors applied the updated tool to six admixed populations from the 1000 Genomes Project, analyzing autosomes and the X chromosome together.
- **Why it matters**: Using the X chromosome, which men inherit from their mothers only, lets researchers separate male and female contributions to gene flow, which the earlier autosome-only tools could not do. The reported findings, such as male-biased European gene flow and recurrent gene flow, match or extend prior work, but the text does not establish how these results compare with other independent evidence.
- **Background needed**: - Admixture: mixing of previously separate populations, which leaves mixed ancestry in descendants' genomes.
- Local ancestry tracts: continuous stretches of DNA from one source population; they shorten over generations because recombination (the shuffling of DNA during egg and sperm formation) breaks them up.
- Markov model: a model in which the next step depends only on the current state; used here as an approximation of how tract lengths change.
- Phase-type distribution: a standard probability distribution built from a chain of hidden stages, used here to describe tract lengths.
- X chromosome: men carry one copy from their mother only, so its ancestry pattern is sensitive to sex-biased migration.
- Sex-biased migration: a difference between how many men versus women move between or contribute from populations.
- Demes: a standard file format for describing demographic models. · level: research-level

<details><summary>Original abstract</summary>

The genomes of admixed individuals can be modeled as mosaics of segments, or tracts, inherited from different source populations. Because recombination breaks down these tracts over generations, their length distribution is informative about the timing and magnitude of admixture. Existing inference tools using tract lengths rely on Markovian approximations that are biased for recent admixture and are restricted to autosomes, which prevents the inference of sex-specific migration. Here we generalize tract-length inference to include sex-biased migration and the X chromosome. To do so, we present a framework to build Markovian approximations of genetic transmission, which starts by modeling recombination during a single meiosis as a Markov process along the genome, and then derives Markov models of ancestral lineages as Quotient Markov Chains. This framework clarifies the relationship between classical Markovian approximations, provides generic formulae for their transition rates, and yields models of increasing accuracy and biological realism. We then show that, under any such model, the distribution of tract lengths can be expressed as a phase-type distribution (or a mixture of them), which avoids tedious model-specific calculations. These methods are implemented in tracts 2.0, which also adopts a standardized, Demes-based specification of demographic models. The suitability of tracts 2.0 is illustrated through demographic inference from local ancestry on six admixed populations from the 1000 Genomes Project, in which tracts on the autosomes and the X chromosome are analyzed jointly. Inferred models with a single pulse of gene flow recapitulate previously documented patterns of male-biased European gene flow in most populations. The best-fit models, however, feature recurrent gene flow. In the Colombian and Puerto Rican populations, inferred gene flow in more recent generations features male bias from multiple source populations, implying a female-biased contribution from the admixed population.

</details>

### [Multiomic profiling of ReNcell VM differentiation reveals regulatory genome remodeling and prioritizes candidate effector genes for neuropsychiatric and behavioral traits](https://www.biorxiv.org/content/10.64898/2026.12.13.773423v1)
*Faryean, J. B.; Lewkiewicz, S. M.; Tulina, N. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773423 v1 · relevance 0.09

- **In one sentence**: This paper builds an integrated RNA-seq, ATAC-seq and Hi-C resource in the ReNcell VM human ventral midbrain progenitor line during neuronal differentiation, and uses it to prioritize candidate effector genes at GWAS loci for ADHD, OCD and risk tolerance.
- **In plain words**: Genetic studies have found many spots in the human genome linked to traits such as ADHD, obsessive-compulsive disorder and risk-taking, but it is often unclear which nearby genes those spots actually affect and how. The authors grew a cultured human brain-precursor cell line, turned it into neuron-like cells, and mapped which DNA regions were open, which genes were active, and how the DNA folds in 3D at each stage. They then used these maps to suggest likely target genes for the trait-linked variants, finding that most suggested genes were not the nearest gene to the variant.
- **Why it matters**: Most genetic variants linked to brain-related traits sit in non-coding DNA, so pointing to the genes they act through is a central bottleneck for turning association studies into biology. The resource is public-facing for other researchers to test, though the text does not show that the predicted genes have been experimentally confirmed, so its value rests on how well these predictions hold up.
- **Background needed**: - GWAS (genome-wide association study): scans many people's DNA to find variants statistically linked to a trait; a "locus" is a region where such variants cluster.
- Effector gene: the gene that a variant actually changes to influence a trait, which is often not the closest gene.
- ATAC-seq: a method that finds open, accessible stretches of DNA, often where regulatory switches sit.
- Hi-C: a method that maps which distant DNA segments physically contact each other when the genome folds in the nucleus; TADs and A/B compartments are large-scale folding patterns.
- RNA-seq: measures which genes are switched on and how strongly.
- Stratified LD score regression: a statistical test asking whether trait heritability concentrates in particular genomic annotations.
- Neural progenitor and differentiation: immature cells that can mature into specific cell types such as neurons; ReNcell VM is an expandable line of these cells from the ventral midbrain, which contains dopamine-producing regions.
- Promoter: the DNA region just before a gene where transcription starts. · level: research-level

<details><summary>Original abstract</summary>

Genome-wide association studies (GWAS) have identified numerous loci associated with neuropsychiatric and behavioral traits, but the regulatory mechanisms and effector genes underlying these associations remain difficult to resolve. Here, we generated an integrated transcriptomic and regulatory genomic resource in ReNcell VM, an expandable human ventral midbrain neural progenitor line that differentiates into neurons with dopaminergic and GABAergic features. Using RNA-seq, ATAC-seq, and Hi-C, we characterized changes in gene expression, chromatin accessibility, and three-dimensional genome organization during neuronal differentiation. RNA-seq revealed a transition from proliferative progenitor-associated programs toward neuronal differentiation and synaptic function, accompanied by increased transcriptional similarity to human brain tissues, including substantia nigra. ATAC-seq identified extensive regulatory remodeling, with differentiation-associated accessibility gains preferentially occurring in distal genomic regions rather than at gene promoters. Hi-C revealed largely conserved A/B compartment and TAD organization, accompanied by changes in focal chromatin interactions. Integrating TF footprint enrichment in promoter-associated accessible regions with gene expression and inferred motif activity identified candidate transcriptional regulators and revealed differentiation-associated changes in their expression and inferred regulatory activity. We applied these regulatory maps to interpret GWAS loci for attention-deficit/hyperactivity disorder (ADHD), obsessive-compulsive disorder (OCD), and risk tolerance. Stratified LD score regression revealed distinct patterns of heritability enrichment across differentiation states, with significant enrichment in promoter-connected regulatory regions for all three traits. Integrating GWAS-associated variants with ATAC-seq, Hi-C, and RNA-seq prioritized 84 candidate effector genes in undifferentiated cells and 50 in differentiated cells, supported by both promoter accessibility and gene expression. Notably, across all SNP-gene assignments, more than 80% implicated genes other than the nearest annotated gene. At the risk-tolerance-associated PHC2 locus, coordinated changes in chromatin accessibility, promoter contact frequency, and gene expression illustrated the value of convergent regulatory evidence. Together, these findings establish an integrated regulatory resource in a tractable human neuronal model for prioritizing candidate regulatory variants, effector genes, and mechanisms underlying neuropsychiatric and behavioral GWAS associations.

</details>

## Cell and molecular biology

### [Human pluripotent stem cells are selectively vulnerable to mesendoderm gene activation](https://www.biorxiv.org/content/10.64898/2026.12.09.769791v1)
*Zhang, N.; Torre, D.; Cizin, D. M. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.09.769791 v1 · relevance 0.12

- **In one sentence**: A CRISPRi Perturb-seq screen of 1,983 transcription factors and chromatin regulators in human pluripotent stem cells and during definitive endoderm differentiation identifies SOX4 and SOX11 as restrictors of an endoderm gene module, and shows that mesendoderm genes are derepressed more often than neuroectoderm genes across 230 published perturbations.
- **In plain words**: Stem cells that can become any tissue in the body keep genes for later cell types switched off but ready to switch on. This paper asks whether that switching-off is equally firm for all cell types, and reports that in human stem cells, removing two regulators (SOX4 and SOX11) let genes for the early germ-layer lineage "mesendoderm" turn on. Across many earlier published experiments, these mesendoderm genes also tended to switch on more often than neural genes when stem cells were disturbed.
- **Why it matters**: It suggests the stem cell state is not uniformly held in place: some developmental programs are more easily released than others, which matters for how reliably stem cells are kept undifferentiated and steered into specific tissues. The text supports the asymmetry as an observation across the screen and the literature, but the proposed mechanism (SOX4/11 acting through Polycomb and CoREST expression) is a hypothesis the authors put forward and is not established by the summary alone.
- **Background needed**: - Human pluripotent stem cells (hPSCs): cells that can develop into many cell types, including embryonic stem cells and induced pluripotent stem cells.
- Transcription factors: proteins that switch genes on or off; chromatin regulators control how tightly DNA is packaged and so how accessible genes are.
- CRISPRi: a gene-silencing method using a modified CRISPR system to turn genes down without cutting DNA.
- Perturb-seq: pairing CRISPR perturbations with single-cell RNA sequencing to read each cell's gene activity and which gene was disturbed.
- Definitive endoderm and mesendoderm: early embryonic germ-layer states that give rise to gut and related tissues; neuroectoderm gives rise to the nervous system.
- Polycomb and CoREST: protein complexes that help keep genes silenced.
- Pluripotency genes such as NANOG; SOX17 marks endoderm. · level: research-level

<details><summary>Original abstract</summary>

Human pluripotent stem cells (hPSCs) keep developmental genes restrained yet poised for activation. Whether this restraint is equally robust across lineages remains unclear. We performed CRISPRi Perturb-seq to investigate 1,983 transcription factors and chromatin regulators across pluripotency and definitive endoderm differentiation. Diverse perturbations converged on an endoderm gene module during differentiation, with SOX4 and SOX11 among its strongest restrictors. In hPSCs, combined SOX4/11 loss activated mesendoderm genes while reducing neuroectoderm expression, with approximately one quarter of double-knockout cells coexpressing NANOG and SOX17 proteins versus <1% of controls. We propose that SOX4/11 support neural-associated transcription while suppressing mesendoderm genes, in part by sustaining Polycomb and CoREST expression. More broadly, across 230 published hPSC perturbations, mesendoderm genes were upregulated significantly more frequently than neuroectoderm genes, often without coordinated downregulation of pluripotency genes. Thus, developmental gene programs in hPSCs respond asymmetrically to regulatory perturbations, with the pluripotent state selectively vulnerable to mesendoderm derepression.

</details>

### [Neomorphic PAX3::FOXO1 Hubs Suppress Myogenic and Activate Oncogenic Gene Expression in Alveolar Rhabdomyosarcoma](https://www.biorxiv.org/content/10.64898/2026.12.13.772742v1)
*Zhong, Y.; Di Martino, M.; LeBlanc, C. J. et al.* · `molecular biology` · bioRxiv doi:10.64898/2026.12.13.772742 v1 · relevance 0.12

- **In one sentence**: In alveolar rhabdomyosarcoma, the fusion transcription factor PAX3::FOXO1 forms phase-separated hubs at target genes via its disordered region, and enhancing these hubs appears to shift gene expression from myogenic (muscle-differentiation) programs toward oncogenic ones.
- **In plain words**: Alveolar rhabdomyosarcoma is a cancer of muscle-like cells driven by an abnormal fusion protein, PAX3::FOXO1, that switches genes on and off. This study tracked where that protein sits inside cancer cells and found it clusters into small, dense spots on its target genes, which the normal parent proteins do not do. The authors also developed a tool that boosts this clustering, and found that more clustering suppressed muscle genes while switching on cancer-promoting genes.
- **Why it matters**: It offers a mechanistic link between a protein's physical behavior (clustering into condensates) and its opposing effects on gene expression in a cancer, which may suggest new ways to target the fusion protein. The text alone does not show whether this translates to therapy, and the findings come from cell-based experiments.
- **Background needed**: - Transcription factor: a protein that binds DNA and controls how strongly nearby genes are turned on.
- Fusion protein: a hybrid protein made from two genes joined by a chromosome rearrangement; here PAX3 and FOXO1 are joined.
- Phase separation / hubs: some proteins, especially those with long flexible "intrinsically disordered" regions, condense into droplet-like clusters, much like oil separating in water, concentrating machinery in one spot.
- RNA polymerase II (Ser5-phosphorylated form): the enzyme that copies genes into RNA; this modified form marks active early transcription.
- Myogenic genes: genes that direct muscle cell development; oncogenic genes: genes that drive cancer growth.
- Single-molecule imaging: tracking individual protein molecules in living cells to measure how long they stay bound to DNA.
- CRISPR genome editing: a method for precisely modifying genes in cells. · level: research-level

<details><summary>Original abstract</summary>

The oncogenic fusion transcription factor (TF) PAX3::FOXO1 (P3F) rewires gene expression in alveolar rhabdomyosarcoma (aRMS), but how it exerts opposing effects on myogenic and oncogenic transcriptional programs remains unclear. Here, we investigate the behavior and function of P3F using CRISPR-mediated genome editing, quantitative and single-molecule imaging, chemically inducible phase-separation tools, and functional assays. We show that endogenous P3F forms local high-concentration hubs at its target genes in aRMS cells through multivalent interactions mediated by its intrinsically disordered region (IDR), and that neither parental protein exhibits this hub-forming ability. Endogenous P3F hubs average 117 nm in diameter, preferentially enrich Ser5-phosphorylated RNA polymerase II, and play an important role in transcriptional activation. Live-cell single-molecule imaging further reveals that P3F hub formation stabilizes its binding to chromatin. Using PhaseID, we find that the P3F IDR engages a substantially broader multivalent interactome than the PAX3 IDR. We further develop Phase-separation-induced Endogenous hub Amplification (PhasEAmp) to induce TF IDR condensation at endogenous TF hubs. PhasEAmp-mediated enhancement of P3F hub formation suppresses myogenic gene expression while activating oncogenic transcriptional programs, linking a neomorphic property of the fusion protein to its opposing transcriptional effects.

</details>

## Immunology and microbiology

### [mRNA vaccine-launched protein nanoparticles elicit superior B cell activation and protection from viral disease](https://www.biorxiv.org/content/10.64898/2026.12.16.774315v1)
*Walls, A. C.; Marquette, M.; Tarte, P. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.16.774315 v1 · relevance 0.13

- **In one sentence**: In mice, mRNA vaccines encoding the monkeypox M1 antigen displayed as multimeric protein nanoparticles drove stronger germinal center B-cell and antibody responses and better protection against orthopoxvirus challenge than monomeric, trimeric, or membrane-anchored forms, while membrane-anchored M1 gave more consistent T-cell responses.
- **In plain words**: Vaccines teach the immune system by showing it a piece of a virus, and the shape that piece takes matters. This study used mice and a monkeypox virus protein to compare several shapes delivered by mRNA, the same kind of genetic instruction used in some COVID-19 vaccines. Packaging the protein into large nanoparticles gave the strongest antibody response and better protection, but anchoring it to cell surfaces produced more reliable T-cell responses, so the best design depends on which immune response is wanted.
- **Why it matters**: Earlier work showed that clustering protein antigens into nanoparticles helps in traditional protein vaccines, but it was unclear whether this also holds for mRNA vaccines, which can also make membrane-bound forms. The reported trade-off between antibody and T-cell responses suggests that antigen design should be matched to the goal, though the results come from mice and a single model antigen.
- **Background needed**: - mRNA vaccine: a molecular message that cells read to make a viral protein, which then triggers immunity.
- Antigen: the part of a pathogen the immune system recognizes.
- Nanoparticle display: attaching many copies of a protein to a small self-assembling particle so the immune system sees a dense, repeated pattern.
- Monomer / trimer: single protein unit versus a group of three joined units.
- Germinal centers: sites in lymph nodes where B cells mature and improve antibodies.
- B cells and T cells: B cells make antibodies; T cells directly attack infected cells and help coordinate immunity.
- Orthopoxvirus: a virus family that includes monkeypox and smallpox.
- Mouse study: results show promise but do not yet establish effects in humans. · level: research-level

<details><summary>Original abstract</summary>

For recombinant protein vaccines, assembly of antigens into large multimeric nanoparticles enhances immune responses compared with monomeric or small oligomeric forms of the same target. It is unknown if this hierarchy extends to mRNA vaccines, especially since mRNA can additionally generate integral membrane variants arrayed on the cell surface. We used M1 from monkeypox virus as a model antigen in mice to explore the optimal protein architectures for mRNA vaccines, comparing monomeric, trimeric, membrane and protein nanoparticle-displayed M1 delivered by mRNA immunization. mRNA encoding nanoparticle-displayed M1 elicited stronger and broader germinal center B-cell responses and superior antibody production, translating to enhanced protection from orthopoxvirus challenges. In contrast, membrane-anchored M1 induced more consistent T-cell responses, highlighting a potential trade-off between humoral and cellular immunogenicity. These findings show that optimal antigen design for mRNA vaccines depends on the desired immune profile and support integrating mRNA and protein nanoparticle technologies in next-generation vaccines.

</details>

### [ANDROMEDA: A Non-Redundant Gene Catalog Integrates Functional and Taxonomic Investigation of the Human Oral Microbiome](https://www.biorxiv.org/content/10.64898/2026.12.17.774874v1)
*Chaudry, I.; France, M.; Ravel, J.* · `microbiology` · bioRxiv doi:10.64898/2026.12.17.774874 v1 · relevance 0.11

- **In one sentence**: ANDROMEDA is a non-redundant gene catalog of roughly 7 million genes from over 100,000 oral microbial genomes and metagenome-assembled genomes, annotated with taxonomic and functional information to support shotgun metagenomic and metatranscriptomic analysis.
- **In plain words**: Researchers built a large reference library of genes found in the bacteria and other microbes that live in the human mouth. Each gene is labeled with which microbe it likely comes from and what it probably does, so that sequencing data from mouth samples can be matched against it. The authors present this as a resource and analysis toolkit for understanding how the oral microbiome works.
- **Why it matters**: The oral microbiome is linked to health, but the text says a lack of mechanistic, functional detail limits practical interventions. A shared gene catalog could help researchers connect specific microbes to specific functions, though the text does not report specific findings or clinical results from the resource.
- **Background needed**: - Microbiome: the community of microorganisms living in a part of the body, here the mouth.
- Shotgun metagenomics: sequencing all DNA in a sample to find which genes are present and which microbes carry them.
- Metatranscriptomics: sequencing RNA in a sample to see which genes are actively being used.
- Gene catalog: a reference list of gene sequences that sequencing reads can be matched against.
- Non-redundant: duplicate or near-identical genes have been merged so each appears once.
- Metagenome-assembled genomes (MAGs): genome sequences reconstructed computationally from mixed microbial DNA, not grown in a lab.
- Taxonomic vs functional annotation: identifying which organism a gene belongs to versus what the gene does. · level: intermediate

<details><summary>Original abstract</summary>

Despite growing evidence supporting a role for the oral microbiome in human health, limited mechanistic and functional insight hinders the development of tractable clinical interventions that leverage the microbiome. State-of-the-art omics approaches that can provide such insight include shotgun metagenomics and metatranscriptomics, which assess microbial community composition and transcriptional activity, respectively. However, analyzing and interpreting these complex datasets remains challenging. To facilitate these efforts, we developed ANDROMEDA, a non-redundant gene catalog for the oral microbiome and a complementary analytical framework. Over a 100,000 microbial genomes and metagenome-assembled genomes were processed to generate the ~ 7 million non-redundant genes in ANDROMEDA. The genes are annotated with taxonomic and functional information, enabling the characterization of microbial composition, functional potential, and gene expression. This approach allows ANDROMEDA to attribute specific functions to individual taxa, thereby providing a detailed investigation of the oral microbiome. As we demonstrate, ANDROMEDA provides a foundational resource and analytical framework to advance mechanistic understanding of the oral microbiome, which will accelerate translational applications.

</details>

## Cancer biology

### [Miro1 Links Mitochondrial Distribution to mTORC1-MYC Signaling to Regulate Melanoma Metastasis](https://www.biorxiv.org/content/10.64898/2026.12.16.774512v1)
*Oliveira, G. L.; Novak, J.; Smigova, J. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.16.774512 v1 · relevance 0.10

- **In one sentence**: In a mouse melanoma model, deleting the mitochondrial trafficking adaptor Miro1 reduced cell migration, focal adhesion maturation, lung colonization, and c-MYC-driven metabolic signaling, linking mitochondrial positioning to metastatic behavior.
- **In plain words**: Cancer cells that spread to new organs must move, stick to surfaces, and fuel themselves. This paper studies a protein called Miro1, which helps move mitochondria (the cell's energy-producing parts) to particular places inside a cell. When the researchers removed Miro1 from melanoma cells, the cells moved and invaded less, formed fewer lung colonies in mice, and showed weaker growth and energy-related signaling.
- **Why it matters**: It suggests that where mitochondria sit inside a cell may influence how cancer spreads, not just how much energy the cell makes. The text does not show whether this would hold in human tumors or be useful as a treatment target, so that link remains open.
- **Background needed**: - Metastasis: the spread of cancer from its original site to other organs, such as the lungs.
- Mitochondria: small structures inside cells that produce most of the cell's chemical energy (ATP).
- Miro1: a protein that attaches mitochondria to the cell's transport machinery and helps position them.
- Focal adhesions: anchor points where a cell grips the surface it crawls on; they must mature to support movement.
- mTORC1, AMPK, and sestrin2: cellular sensors that track nutrients and energy and switch growth programs on or off.
- c-MYC: a master regulator gene that drives expression of genes for growth and sugar breakdown (for example HK2 and LDHA).
- G1/S transition: the cell-cycle checkpoint where a cell commits to copying its DNA and dividing. · level: research-level

<details><summary>Original abstract</summary>

Mitochondrial distribution regulates cancer cell motility; however, its contribution to tumor metastasis and metabolism remains unclear. Here, we investigated the role of mitochondrial trafficking adaptor protein Miro1 in mouse model of melanoma metastasis. Miro1 deletion impaired wound healing, invasion from 3D spheroids and reduced lung colonization in C57BL/6J mice. Miro1 loss was associated with smaller focal adhesions (FAs), impaired FA maturation, disrupted actin cytoskeleton organization, and impaired actin-FA coupling. Although mitochondrial abundance, membrane potential, and basal respiration remained unchanged, Miro1 loss altered mitochondrial morphology, reduced glycolytic ATP production, and decreased the peripheral ATP:ADP index. Furthermore, Miro1 loss increased sestrin2/AMPK activation, decreased mTORC1 signaling, reduced c-MYC-target gene and protein expression, including HK2 and LDHA, and accelerated c-MYC turnover. These changes were associated with increased p21 expression and delayed G1/S transition. Our work provides novel insights into the role of Miro1-dependent mitochondrial positioning in the metabolic regulation of metastatic progression.

</details>

### [Clonal evolution at single-cell resolution uncovers adaptive responses and off-target treatment resistance in ALK-positive lung cancer](https://www.biorxiv.org/content/10.64898/2026.12.18.774787v1)
*Petzold, A.; Darbalaei, M.; Tüns, A. I. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.18.774787 v1 · relevance 0.06

- **In one sentence**: Single-cell barcoding of patient-derived EML4-ALK lung cancer models treated with the ALK inhibitor brigatinib shows how resistant subclones emerge in vitro and in vivo, and links CEACAM6 gain and expression to both drug resistance and reduced killing by T cells.
- **In plain words**: Some lung cancers are driven by a specific abnormal gene fusion (EML4-ALK), and targeted drugs that block it work well for many patients, but tumors eventually become resistant. The authors tracked thousands of individual tumor cells, each tagged with a unique DNA barcode, to see which cell groups survive and grow under the drug. They found that cells with extra copies of a region carrying the CEACAM6 gene were favored, had higher CEACAM6 levels, and tolerated the drug and immune T cell attack better in lab tests.
- **Why it matters**: Resistance that does not come from the cancer's own drug target, but from an outside factor such as immune cell killing, is a harder problem to solve. The text suggests CEACAM6 may be one such mediator, which could point to a future marker or combination target, but the text does not show that this translates to patients, so that link remains untested here.
- **Background needed**: - Lung cancer subtype: a share of lung cancers carry an EML4-ALK gene fusion, a rearranged gene that drives growth.
- ALK inhibitors (such as brigatinib): drugs that block the ALK protein; many patients respond for years, but resistance eventually appears.
- Clonal evolution: a tumor is a mix of cell lineages (clones); drugs can select for clones that happen to survive.
- Persister cells: cells that survive drug exposure without carrying a permanent genetic change.
- Copy number variation: extra or missing copies of a DNA segment, which can raise the expression of genes within it.
- Single-cell barcoding: labeling each cell's descendants with a unique DNA tag to trace lineages over time.
- CEACAM6: a cell-surface protein; here it is linked to resistance both to the drug and to T cell killing.
- Immunocompromised mice: animals lacking a normal immune system, used to grow human tumor cells in vivo. · level: research-level

<details><summary>Original abstract</summary>

Although lung cancer remains the leading causes of cancer related mortality overall, subgroups have been identified that show long-term benefit from molecularly targeted therapy. Particularly, recent studies in patients with lung cancer driven by EML4 ALK fusion oncogenes showcase this precision oncology paradigm with more than 50% of patients without progression at 7 years. Nevertheless, emerging on-target and off-target resistance mechanisms ultimately limit treatment efficacy. Here, we used patient derived EML4 ALK positive lung cancer models in vitro and in vivo and high-complexity single-cell barcoding to recapitulate clonal evolution and selection processes under ALK inhibitor brigatinib treatment. Drug-tolerant persisters and drug-tolerant expanding persisters in vitro exhibited genomic heterogeneity and clonal selection. By contrast, tumor-initiating capacity rather than drug-induced selection drove the clonal composition of transplanted tumor cells in vivo in immunocompromised mice. Importantly, we identified treatment-enriched clones characterized by copy number variations that included gains the CEACAM6 locus concomitant with enhanced CEACAM6 expression. CEACAM6-high clones displayed increased resistance to ALK inhibition. Additionally, CEACAM6 levels associated with resistance of ALK-positive lung cancer cells to T cell-mediated killing in vitro. These findings suggest a novel role of CEACAM6 in resistance beyond cell-intrinsic mechanisms. In conclusion, ALK inhibitor therapy selects clonal evolution of resistance with CEACAM6 being a novel mediator of off-target resistance in ALK-positive lung cancer.

</details>

## Ecology and evolution

### [Even better? How community structure matters for ecosystem functioning](https://www.biorxiv.org/content/10.64898/2026.12.16.772532v1)
*Wan, J.; van Ruijven, J.; Hordijk, I.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.772532 v1 · relevance 0.09

- **In one sentence**: This perspective argues that species evenness (how equally abundance is spread among species) deserves a larger role in biodiversity-ecosystem functioning research, and proposes a three-part conceptual framework linking evenness to species interactions and ecosystem function.
- **In plain words**: Ecologists have long studied how many species live in a community, but less often how evenly their numbers or biomass are spread out. This paper reviews published studies on how evenness relates to ecosystem functions such as productivity, and argues that the relationship depends on how evenness was produced and on the type of organism. It then offers a framework, tested with simulations and some experimental data, for why evenness sometimes helps and sometimes hurts ecosystem function.
- **Why it matters**: Evenness has received less attention than species richness, and the text reports that results across studies vary widely. The framework is meant to explain that variation by linking it to competition and coexistence theory, which may help interpret future experiments. The text does not show how far these ideas will hold beyond the systems it describes.
- **Background needed**: - Biodiversity-ecosystem functioning research asks how the variety of living things affects processes like biomass production and nutrient cycling.
- Species richness is the count of species; evenness describes how equal their abundances are (a community dominated by one species is uneven).
- The mass-ratio hypothesis says ecosystem function is driven mainly by the traits of the dominant species.
- The complementarity hypothesis says functioning rises when species use resources in different ways.
- Modern coexistence theory separates niche differences (species limiting themselves more than others) from fitness differences (some species simply being better competitors).
- Simulations are computer models used to test how the proposed mechanisms would behave. · level: research-level

<details><summary>Original abstract</summary>

We argue that evenness, long neglected in favor of richness, can play an expanded role in biodiversity-ecosystem functioning research. Despite high variability in published results, evenness-functioning relationships differ systematically by study type: the strongest evidence for positive relationships comes from studies directly manipulating evenness. When evenness varies naturally or as a consequence of other manipulations, outcomes differ by organism: mixed evenness-functioning relationships in plants, negative ones in phytoplankton and animals, and positive ones in bacteria. We synthesize a conceptual framework explaining how these relationships arise from species interactions. First, greater variation in species abundance (i.e., unevenness) may reflect trait variation with no effect on competitive ability, thus having no effect on total functioning (our neutral variation hypothesis). Second, unevenness reflects whether competition allows productive species to dominate, increasing functioning (i.e., the fitness-function relationship, generalizing the literature's mass-ratio hypothesis). Finally, unevenness indicates the degree to which unbalanced competitive impacts drive some species to rarity (i.e., the balance between modern coexistence theory's niche and fitness differences), decreasing ecosystem functioning (i.e., differential competitive impacts, analogous to the complementarity hypothesis). As we illustrate using simulations and experimental data, untangling these components provides mechanistic insight into varying evenness-functioning relationships.

</details>

### [Composition over richness: contrasting top-down and bottom-up effects on lake eukaryotic communities](https://www.biorxiv.org/content/10.64898/2026.12.16.774530v1)
*Guenat, J. M.; Lacroix, G.; Baur, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.774530 v1 · relevance 0.08

- **In one sentence**: A fully factorial lake experiment crossing perch introduction with nutrient addition tracks monthly eDNA-based eukaryotic community richness and composition over 12 months, finding that top-predator absence mainly altered genus composition while nutrients and their interaction had little effect.
- **In plain words**: Scientists asked how the presence of a top predator (perch) and extra nutrients, which feed the base of the food web, jointly shape the many small organisms living in lakes. They set up lakes with and without perch and with and without added nutrients, and sampled the water every month for a year, reading traces of DNA to identify the organisms present. The main finding was that removing perch tended to change which types of organisms were present, while nutrients had little effect, and seasonal change mattered more than the treatments for how many types were found.
- **Why it matters**: It shows that top-down (predator) effects may matter more than bottom-up (nutrient) effects for the makeup of lake communities, which is relevant to managing lakes under multiple stresses. The text does not establish how general these results are beyond the studied lakes.
- **Background needed**: - Top-down effects: predators controlling the abundance of prey further down the food chain.
- Bottom-up effects: resources such as nutrients at the base of the food web driving growth higher up.
- Fully factorial experiment: every combination of treatments is tested (here, perch present/absent crossed with nutrients added/not added).
- eDNA (environmental DNA): genetic material shed by organisms into water, used to detect which species or genera are present without catching them.
- Eukaryotes: organisms with complex cells, including algae, protists, and small animals; protists are single-celled eukaryotes such as flagellates and ciliates.
- Richness vs. composition: richness is how many kinds are present; composition is which kinds are present.
- Genus: a group of closely related species, used here as the level of identification. · level: research-level

<details><summary>Original abstract</summary>

Top-down and bottom-up mechanisms shape biodiversity, yet their joint effects remain elusive due to limited multitrophic assessments in ecologically realistic experiments. We implemented a fully factorial experiment crossing top-predator introduction (perch Perca fluviatilis) with nutrient addition in lake ecosystems and monitored eukaryotic community richness and composition monthly using eDNA over 12 months. Top-predator absence tended to alter genus composition, whereas nutrient addition and their statistical interaction had little effect. Richness was more strongly associated with seasonal variation than with treatments. The genera most associated with each treatment combination spanned all trophic groups, from primary producers to secondary consumers and decomposers, such as the primary consumer Collodictyon with lakes with top-predators and without nutrient addition, the green alga Wislouchiella with lakes with top-predators and nutrient addition, the predatory flagellate Katablepharis with lakes without top-predators or nutrient addition, and the predatory ciliate Arcuospathidium with lakes without top-predators and with nutrient addition. Our results show that top-predator loss might restructure lake eukaryotic communities, mostly driven by shifts in protists and small metazoan diversity. Monitoring top-down and bottom-up effects across eukaryotic communities over time is needed for understanding how several facets of biodiversity respond to multiple stressors at once.

</details>

## Plant biology

### [Characterization of the RopGEF gene family in Triticum aestivum, bread wheat](https://www.biorxiv.org/content/10.64898/2026.12.16.774351v1)
*Hamiditabar, Z.; Gulick, P. J.* · `plant biology` · bioRxiv doi:10.64898/2026.12.16.774351 v1 · relevance 0.08

- **In one sentence**: A genome-wide survey of the RopGEF gene family in hexaploid bread wheat, identifying 33 loci (11 paralogous genes across the A, B and D subgenomes), correcting coding sequences against transcript data, and profiling tissue-specific expression and responses to abscisic acid and drought.
- **In plain words**: Wheat has three related sets of chromosomes, so each gene usually exists in three copies, and the reference genome annotation (the map of where genes and their parts sit) has errors for some of them. This paper catalogues a family of regulatory genes called RopGEFs in bread wheat, fixes gene structures using transcript data, and checks where and when these genes are active. The authors report that the genes are most strongly active in reproductive organs and respond only weakly to the plant hormone abscisic acid and to drought.
- **Why it matters**: The main value is a corrected gene annotation and a base for later work on ROP signaling, a pathway that helps control plant growth and hormone responses. The text does not show any direct link to yield or stress tolerance, so its practical impact for crops is uncertain.
- **Background needed**: - Hexaploid bread wheat has three subgenomes (A, B, D); homeologous copies are the matching versions of one gene on each subgenome.
- Genome annotation means identifying genes and their exons (coding pieces) and introns in a genome sequence; errors here can mislead later studies.
- RopGEFs are proteins that activate ROP/RAC GTPases, which are molecular switches that relay signals inside plant cells.
- The PRONE domain is a conserved protein region found in these exchange factors in plants.
- Abscisic acid is a plant hormone involved in stress responses, including drought.
- Paralogous genes are genes that arose by duplication within the same genome. · level: intermediate

<details><summary>Original abstract</summary>

Rho type guanine nucleotide exchange factors (RopGEFs) regulate ROP/RAC GTPase signaling and play important roles in plant development and hormone responses. This study presents a comprehensive characterization of the RopGEF gene family in hexaploid bread wheat (Triticum aestivum). Thirty three RopGEF loci were identified, corresponding to 11 paralogous genes with homeologous copies across the A, B, and D subgenomes. The coding sequences were verified and corrected by comparison to transcript databases. Several genes had incorrect exon/ structures in existing reference assemblies, highlighting ongoing challenges in annotating complex polyploid genomes. All wheat RopGEF proteins contain a highly conserved plant specific PRONE domain, while their N and C terminal regions show substantial divergence, suggesting functional diversification. RopGEF genes displayed strong tissue specific expression, particularly in reproductive organs, but showed limited transcriptional responsiveness to abscisic acid and drought stress. These findings refine the wheat genome annotation and provide a foundation for future studies of ROP mediated signaling in crops.

</details>

### [Expanding the RHT1 allelic series provides tailored dwarfing variation for wheat improvement](https://www.biorxiv.org/content/10.64898/2026.12.09.772550v1)
*Thomas, S. G.; Rafter, M.; Alarcon-Reverte, R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772550 v1 · relevance 0.05

- **In one sentence**: The paper expands the RHT1 (DELLA) gene allelic series in wheat, using natural, chemically induced and base-edited variants, and tests ten Rht-D1 alleles in four elite backgrounds for plant height and agronomic performance.
- **In plain words**: Wheat height is controlled by a small set of genes, and the short-stature versions used in the Green Revolution are now standard in breeding but come with side effects and offer limited control over height. This study looked for and created many new versions of the RHT1 height genes, including naturally occurring ones, chemically mutated ones and ones made with precise gene editing. The authors then bred ten of the new Rht-D1 versions into four elite wheat lines to see how height and yield-related traits changed.
- **Why it matters**: Wheat breeders need a wider range of dwarfing options than the two widely used semi-dwarfing alleles, which have pleiotropic (multiple, side) effects. The paper provides a genetically defined set of variants that may help breeders tune plant height, though the text does not establish that any allele is better for yield in the field.
- **Background needed**: - Wheat is a major food crop; height affects lodging (falling over) and harvest.
- The Green Revolution introduced semi-dwarf wheat in the 1960s–70s; the Rht-B1b and Rht-D1b alleles are the common ones.
- RHT1 genes encode DELLA proteins, which restrain plant growth; mutations that weaken them make plants shorter.
- Alleles are different versions of the same gene; homoeologues are copies of a gene on the three related wheat genomes (A, B, D).
- Chemical mutagenesis randomly induces mutations; base editing is a gene-editing method that changes single DNA letters at a chosen site.
- Introgression means moving a gene into another variety by repeated crossing.
- The DELLA and GRAS domains are protein regions that determine how DELLA proteins work. · level: research-level

<details><summary>Original abstract</summary>

The Green Revolution semi-dwarfing alleles Rht-B1b and Rht-D1b are widely deployed in modern wheat breeding, but their pleiotropic effects and limited flexibility in controlling plant height highlight the value of alternative dwarfing variants. In the current study, we expanded the RHT1 allelic series through the identification, development and characterisation of natural, chemically induced and genome-edited variants. We identified previously unexploited amino acid substitutions and premature stop codons affecting the N-terminal DELLA domain and distinct regions of the C-terminal GRAS domain across all three RHT1 homoeologues, producing a broad range of plant height phenotypes. We demonstrated the feasibility of using targeted base editing to complement chemical mutagenesis and further expand functional variation at the RHT1 loci. To evaluate their breeding potential, we introgressed ten alternative Rht-D1 alleles into four elite wheat backgrounds, revealing variation in plant height and agronomic performance between alleles and genetic backgrounds, providing a basis for selecting alternative dwarfing variants. Together, these materials provide a diverse, genetically defined resource for investigating DELLA-mediated growth regulation and expanding the range of dwarfing alleles available for wheat improvement.

</details>

## Bioengineering and synthetic biology

### [Structural and functional insight into how the RNA aptamer Nap1 activates transcription of NagR-controlled gene expression](https://www.biorxiv.org/content/10.64898/2026.12.16.774481v1)
*Maurer, L.; Makarova, M. O.; Wang, T. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.16.774481 v1 · relevance 0.08

- **In one sentence**: A crystal structure and biophysical study of the RNA aptamer Nap1 bound to the DNA-binding domain of the Bacillus subtilis repressor NagR, showing how it switches on NagR-controlled gene expression and how it differs from the related DasR-binding aptamer.
- **In plain words**: Cells switch genes on and off using proteins that latch onto DNA, and researchers want extra tools to control these switches. This paper describes a short piece of RNA, called Nap1, that was selected for its ability to bind a bacterial repressor protein called NagR and stop it from gripping DNA, so the gene turns on. The authors used X-ray crystallography and other measurements to show the shape of the RNA-protein complex and to show that the RNA is mostly floppy until it meets the protein.
- **Why it matters**: The work suggests Nap1 could serve as a precise, separate control knob for gene expression in synthetic biology, which the authors say opens a range of applications; the text does not describe any such application being tested. Its finding that a related aptamer binds the same sites through an unrelated structure is a useful comparison for how RNA can be engineered to control proteins.
- **Background needed**: - Repressor protein: a protein that binds DNA near a gene and blocks it from being read.
- Operator: the specific DNA sequence a repressor binds.
- RNA aptamer: a short, lab-selected RNA molecule that binds a target protein or molecule with high specificity, somewhat like an engineered antibody.
- GntR/HutC family: a large family of related bacterial repressors that share a similar DNA-binding domain.
- In vitro selection: a test-tube method that picks out RNA sequences that bind a target from a huge random library.
- X-ray crystallography: a method that determines a molecule's 3D atomic arrangement from how it scatters X-rays through a crystal; 1.6 Å is a high-resolution level.
- NMR spectroscopy and single-molecule force spectroscopy: techniques that probe molecular shape and flexibility in solution and by pulling on single molecules.
- Non-canonical base pairs: RNA base pairings that differ from the standard A–U and G–C pairs.
- Orthogonal gene regulation: control of a gene that works independently of the cell's native regulatory systems. · level: research-level

<details><summary>Original abstract</summary>

RNA aptamers targeting bacterial repressor proteins are promising tools in synthetic biology by adding a new layer to established protein-based gene regulation. In the present study, we selected an RNA aptamer binding the transcriptional repressor and GntR/HutC family member NagR from Bacillus subtilis by a combination of in vitro selection and in vivo screening. A detailed structural and functional characterization revealed that the aptamer Nap1 prevents operator binding, thereby activating NagR-controlled gene expression. We determined the crystal structure of Nap1 in complex with the DNA-binding domain of NagR at 1.6 A resolution. The aptamer folds into a helix that presents a 19-nucleotide-binding region characterised by numerous non-canonical base pairs. Nuclear magnetic resonance spectroscopy and single-molecule force spectroscopy reveal that the binding region of the free RNA is largely unstructured and adopts its tertiary fold only in the presence of the protein. A comparison with a recently described RNA aptamer that binds to the related repressor DasR reveals no structural similarities, even though both aptamers bind to identical sites of the corresponding proteins. Overall, this work establishes Nap1 as a precise molecular tool for orthogonal gene regulation and opens a wide range of applications.

</details>

### [EasyGuide 4: A Multimodal CRISPR System for Saccharomyces cerevisiae via In Vivo gRNA and Donor Assembly](https://www.biorxiv.org/content/10.64898/2026.12.15.774374v1)
*Barreto, J. A.; de Bem, L. S.; de Souza, S. F. D. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.15.774374 v1 · relevance 0.07

- **In one sentence**: EasyGuide 4 is a yeast (S. cerevisiae) CRISPR vector platform that assembles guide RNA and DNA donor cassettes inside the yeast cells from PCR fragments, enabling multi-gRNA genome editing, CRISPRi/CRISPRa/base editing, and barcoded pooled stress screens.
- **In plain words**: This paper describes a set of genetic tools for editing the genome of baker's yeast, a common organism used to make fuels and chemicals. Normally the guide molecules and repair templates used in CRISPR editing must first be built and copied in E. coli bacteria, which takes time. The authors instead let the yeast cells assemble these pieces themselves from short DNA fragments, reporting that the whole process can be done in about a day.
- **Why it matters**: Faster, cheaper ways to engineer yeast strains matter for industrial biotechnology, such as building cells that tolerate harsh conditions in biofuel production. The text reports knockout efficiencies of up to 100% for single genes and a pooled screen of 31 engineered strains under industrial stresses, but it gives no independent assessment of how the platform compares with existing methods.
- **Background needed**: - CRISPR: a gene-editing system that uses a guide RNA to direct a cutting enzyme (Cas9) to a specific DNA site.
- gRNA (guide RNA): the short RNA sequence that tells Cas9 where to cut.
- Donor DNA: a repair template that the cell uses to insert or replace a gene after a cut.
- Knockout: deleting or disabling a gene.
- CRISPRi / CRISPRa: using a modified, non-cutting Cas9 to switch genes down or up; base editing changes a single DNA letter without a full cut.
- Episome: a separate circular DNA piece that replicates independently of the chromosome; selectable markers let researchers pick cells carrying it.
- PCR amplicon: a DNA fragment copied in a test tube by the polymerase chain reaction.
- Pooled screen with barcodes: many strains are mixed and grown together, and each strain's unique guide sequence is read by sequencing to track which grow better. · level: intermediate

<details><summary>Original abstract</summary>

CRISPR/Cas9 technologies have transformed synthetic biology in Saccharomyces cerevisiae, yet many genome-editing workflows remain constrained by the need to pre-clone functional components in Escherichia coli. Here, we present EasyGuide 4, a next-generation vector platform that unifies diverse CRISPR applications via in vivo assembly of gRNA and DNA donor cassettes from PCR amplicons in yeast. The streamlined pEasyG4 series offers a range of selectable markers (nat, hph, zeo, kan, URA3) and replication origins (2micron and CEN/ARS), enabling standardized PCR amplification and modular multi-gRNA assembly, with the potential to express up to six gRNAs across independently selectable episomes. Combined with the EasyOligo strategy, it condenses donor generation, gRNA vector assembly, and strain transformation into a single-day workflow without in vitro ligation or bacterial propagation. For genomic deletions, pEasyG4 vectors achieved efficiencies of up to 100% for single-gene knockouts, 63-80% for double knockouts, and over 80% for simultaneous triple-gene deletion driven by a tripartite donor. We further demonstrate that pEasyG4 enables straightforward in vivo assembly of multi-gRNA vectors for CRISPRi, CRISPRa, and cytidine base editing. Complementary to gRNA cloning, EasyAssembler and EasyFusion facilitate the construction of multipart DNA donors and expression cassettes. To demonstrate its applicability to pooled phenotypic screening, we competed 31 CRISPR-modified strains alongside four controls under industrial stresses (acetic acid, furfural, and lignocellulosic hydrolysate), tracking strain dynamics by sequencing 20-nt gRNA spacers as intrinsic barcodes. Altogether, EasyGuide 4 provides a robust, flexible, and cost-effective platform for streamlining genome engineering and accelerating yeast cell factory development.

</details>

## Mathematical biology (arXiv)

### [More molecules, less information?](https://arxiv.org/abs/2612.28643)
*William Bialek, Thomas Gregor* · `q-bio.MN` · arXiv:2612.28643v1 · relevance 0.11

- **In one sentence**: The paper argues, using a simple model, that adding more molecules at the input of a biochemical network can reduce the information it transmits when the network is already matched to its typical inputs, and that this effect is small but measurable.
- **In plain words**: Cells pass signals along through networks of molecules, and when only a few molecules are involved, the signal is noisy and information is lost. The paper asks whether giving such a network more input molecules, which should reduce noise, always helps. Its calculations in a simple model suggest that, if the cell is already well tuned to its usual inputs, more molecules can actually carry less information.
- **Why it matters**: It challenges the intuition that less noise always means better signalling, which matters for how cells and engineered genetic circuits are understood. The text is short and gives only the abstract-level claim, so how broadly it applies to real cells is not shown here.
- **Background needed**: - Information (in the Shannon sense): a measure of how much a signal's output tells you about its input, reduced by noise.
- Noise from small numbers: when only a handful of molecules carry a signal, random fluctuations are large.
- Input distribution: how often different input levels occur; a network can be tuned ("matched") to suit a typical distribution.
- Biochemical and genetic networks: sets of molecular reactions and gene interactions that cells use to sense and respond.
- Mutual information and optimal matching: the best achievable transmission depends on fitting the network's response to the input statistics. · level: research-level

<details><summary>Original abstract</summary>

Information flow through biochemical and genetic networks is limited by the small numbers of molecules involved. Extracting the maximum possible information from these few molecules requires ``matching'' between the distribution of inputs and the behavior of the network itself. If cells achieve the optimal match under natural conditions, artificially increasing the number of molecules at the input can decrease information transmission even though the system should be less noisy. Calculations in a simple model suggest that this counterintuitive effect is small but observable.

</details>

### [Constant selection on haplotypes can maintain genetic diversity and lead to cycles and chaos](https://arxiv.org/abs/2612.27555)
*Daniel B Weissman* · `q-bio.PE` · arXiv:2612.27555v1 · relevance 0.07

- **In one sentence**: Shows, via examples with three to six loci, that constant frequency-independent selection on haplotypes can maintain polymorphism at stable equilibria and produce stable limit cycles and chaos, contrary to the long-held belief that it cannot do so without dominance or beyond two loci.
- **In plain words**: This paper asks whether natural selection that favors fixed combinations of genes, without depending on how common those combinations are, can keep several versions of a gene pool alive in a population. The authors had long-standing results showing this is impossible for one or two loci, but they build examples with three or more loci where it does happen. In some of these examples the population settles into a stable balance, and in others it keeps cycling or behaves chaotically.
- **Why it matters**: It challenges a widely held belief in population genetics about how selection maintains diversity, and it shows that evolution need not be optimizing any fixed quantity. The text says the dynamics occur only in fairly small regions of parameter space and that their prevalence in real populations is unclear, so their practical importance is not established.
- **Background needed**: - Haplotype: a set of alleles (gene variants) inherited together on one chromosome.
- Locus: a position on a chromosome; loci can be tightly or loosely linked, meaning they are inherited together more or less often.
- Allele frequency: how common a gene variant is in the population.
- Fitness: the average reproductive success associated with a genotype; "constant, frequency-independent" means it does not change as the population composition changes.
- Dominance and heterozygote advantage: classic routes by which selection maintains variation at one locus.
- Stable equilibrium: a balance the population returns to after small disturbances.
- Limit cycle and chaos: persistent oscillation and unpredictable long-term behavior in a deterministic system.
- Lyapunov function: a quantity that always increases or decreases along the evolutionary path, so the system can be seen as optimizing it. · level: research-level

<details><summary>Original abstract</summary>

It is generally believed that selection with constant, frequency-independent fitnesses can only maintain genetic variation if there is dominance, as in the classic example of heterozygote advantage. This belief that selection on haplotypes cannot maintain diversity has been proven for a single locus, for loci in linkage equilibrium, and for two loci. Here we show that the belief is false for three or more loci. We give examples of stable polymorphic equilibria with three to six loci. In addition to equilibria, we also find stable limit cycles and chaos. This is the first time that constant, frequency-independent selection has been shown to lead to chaos, with or without dominance. The three-locus examples share a common architecture, with one locus with a high-frequency polymorphism loosely linked to a pair of tightly linked loci carrying rare minor alleles, and the examples with more loci extend this architecture by adding additional loosely linked loci. The basins of attraction and the regions of parameter space leading to these dynamics are fairly small, so it is unclear how prevalent they should be in natural populations, but their existence shows that even in this simplest setting evolution does not in general have a Lyapunov function, i.e., it is not optimizing anything, and that we are only beginning to understand the range of possible dynamics.

</details>

## Epidemiology

### [Depression symptoms and risk of mortality according to cardiovascular disease status: Multi-cohort studies](https://www.medrxiv.org/content/10.64898/2026.12.16.26370707v1)
*Mousavi, S. E.; Ho, F. K.; Bell, S. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.16.26370707 v1 · relevance 0.15

- **In one sentence**: Multi-cohort analysis of NHANES (N=31,211) with UK Biobank replication (N=467,257) comparing the association between PHQ-2 depression symptoms and all-cause mortality in people with and without established cardiovascular disease.
- **In plain words**: This study asks whether feeling depressed is linked to dying earlier, both in people who already have heart or blood-vessel disease and in people who do not. Researchers used two large health surveys from the US and UK, scored depression with a short two-question screening tool, and tracked deaths through national records. They found that possible depression was associated with higher mortality in both groups, even after accounting for other risk factors.</plain>
<parameter name="why">The authors argue that depression is often overlooked as a risk factor in general populations, not just in patients, and that the link held even in people classed as low cardiovascular risk. This may matter for screening and treatment policy, but the text is observational, so it shows association rather than proof that treating depression would reduce deaths.</plain>
<parameter name="background">- Hazard ratio: a comparison of how quickly events (here, deaths) happen in one group versus another; 1.41 means about 41% higher rate in the depressed group.
- PHQ-2: a two-question screening questionnaire for depression symptoms, not a full diagnosis.
- Cardiovascular disease (CVD): conditions of the heart and blood vessels, such as heart attack or stroke.
- Cohort study: following a group of people over time to see who develops outcomes.
- Multivariable adjustment: statistically accounting for other factors (age, smoking, etc.) that could explain the link.
- Replication cohort: a second, independent dataset used to check whether findings hold.
- Observational design: links are found in existing data and cannot by themselves establish cause.
- **Background needed**:  · level: intermediate

<details><summary>Original abstract</summary>

Background: Although depression is regarded as a risk factor for mortality in cardiovascular disease (CVD) patients, corresponding evidence in large, general population-based (non-patient) cohorts is scarce and lacking from position statements. We compared the relationship between depression and mortality in people with and without existing CVD. Methods: We used data from the US National Health and Nutrition Examination Survey (NHANES; 7 cohorts, N=31,211) alongside UK Biobank (1 cohort, N=467,257), our replication cohort. In both, baseline depression symptoms were captured using the 2-item Patient Health Questionnaire; existing CVD and covariate data were assessed using similar protocols; and individuals were linked to national registries for cause-specific mortality. Results: In NHANES, a mean of 7.5 (SD 4) years of mortality surveillance gave rise to 1,047 deaths from all causes in 3,331 people with existing CVD, and 2,037 deaths in the 27,880 without CVD. After multivariable adjustment, there was a positive depression?mortality association in both CVD patients (hazard ratio [95% confidence interval] for possible depression versus no symptoms: 1.41 [1.11?1.81]) and people without CVD (1.73 [1.42?2.10]). The same pattern of results was apparent in UK Biobank. The strength of the depression?death association was greater than corresponding estimates for the majority of conventional CVD risk factors and similar to those for the social determinants of health. Excess mortality in people with possible depression was also apparent in those who were otherwise classified as low CVD risk. Conclusions: In people with and without established CVD, the association between depression and mortality risk was independent of conventional risk factors and at least as strong as most of them. That excess mortality in low-risk people with depression was also found implicates a need for identification and treatment of this psychiatric disorder for the avoidance of CVD and premature death.

</details>

### [Preschool cognitive function and mortality through age 51 years](https://www.medrxiv.org/content/10.64898/2026.12.16.26370638v1)
*Batty, G. D.; Mousavi, S.; Hamer, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.16.26370638 v1 · relevance 0.10

- **In one sentence**: Prospective birth-cohort analysis of the 1970 British Cohort Study finding that cognitive function tested at age 5, before formal schooling, is associated with lower mortality by age 51 after adjustment for birth weight, family socioeconomic status and childhood distress.
- **In plain words**: This study asks whether how well a child thinks at age 5, before starting school, is linked to whether they die young or middle-aged. Researchers followed about 11,500 British children born in 1970 with complete early test results, and found 315 deaths by age 51. Children in the top quarter of test scores had lower odds of dying by 51 than those in the bottom quarter (odds ratio 0.68, confidence interval 0.49 to 0.95).
- **Why it matters**: Most earlier work could not separate the effect of early thinking ability from the effect of years of schooling, and the authors argue this design gets closer to that separation. The link is observational, so it shows association rather than cause, and the text does not establish the mechanism.
- **Background needed**: - Birth cohort study: a group of people followed from birth over decades to record outcomes.
- Odds ratio: a measure of how much more or less likely an outcome is in one group versus another; below 1 means lower odds; a confidence interval shows the range of plausible values.
- Cognitive function: general thinking and reasoning ability, here measured with simple drawing and vocabulary tests at age 5.
- Quartile: dividing people into four equal-sized groups by score.
- Confounding: when a third factor (such as family income) affects both the exposure and the outcome, making the link look stronger or weaker than it is.
- Pre-morbid: measured before illness or other later events. · level: intermediate

<details><summary>Original abstract</summary>

Importance: It is well established that higher childhood (pre-morbid) cognitive function is linked to a lower risk of adult mortality, but separating the influence of education from that of cognitive function has not been possible. Objective: To examine the association of childhood cognitive function measured before formal schooling with mortality across the life course. Design: Prospective birth cohort study (1970 British Cohort Study) with cognitive testing at age 5 years (1975) and follow-up for mortality to age 51 years (2021). Data were analyzed from June 2026 to December 2026. Setting: England, Scotland, and Wales. Participants: A total of 18032 births (8655 females) in 1970, of whom 11571 children had complete cognitive test data at age 5 years. Exposures: The primary exposure was general cognitive function as ascertained at age 5 years using four widely used tests: the Human Figure Drawing Test, a Copying Designs Test, the English Picture Vocabulary Test, and the Profile Test. Main Outcomes and Measures: The primary outcome was mortality by age 51 years. The secondary outcome was mortality at different points across the life course. Results: In an analytical sample of 11571 children (5610 females), 315 deaths occurred by age 51. After adjusting for birth weight, family socioeconomic status, and childhood psychological distress, children in the highest quartile of cognitive function had lower odds of death by age 51 than those in the lowest (odds ratio [95% confidence interval]: 0.68 [0.49; 0.95]). Odds of death were similarly lower in the three upper quartiles than in the lowest (p-value [trend] 0.018). This inverse association between cognitive function and mortality was evident by age 26 years and remained across the life course. The strength of the association for cognitive function with mortality was similar to that apparent for other early-life characteristics, including greater birth weight (per one standard deviation higher 0.86 [0.77; 0.97]), high family socioeconomic status (versus low: 0.84 [0.46; 1.43]), and low childhood distress (versus high: 0.72 [0.55; 0.95]). Conclusions and Relevance: In a unique study, higher cognitive function at age 5 was associated with lower mortality across the life course through to the sixth decade. These observations appear to be independent of formal education.

</details>

## Infectious diseases

### [Acquaintance Referral Can Reduce Time Required for Vaccine Efficacy Trials](https://www.medrxiv.org/content/10.64898/2026.12.15.26370257v1)
*Nishi, A.; Ando, H.; Cassol-Pawson, N. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.15.26370257 v1 · relevance 0.07

- **In one sentence**: A simulation study on mobility-based contact networks (Portland, Oregon) testing whether asking early trial volunteers to refer their acquaintances can shorten the time needed to confirm vaccine efficacy in a simulated COVID-19 phase III trial.
- **In plain words**: The paper asks how to finish vaccine testing faster during an outbreak, since trials need enough infections among volunteers to show a vaccine works. The authors used computer simulations built on real movement data from Portland, Oregon, mimicking a 2020 COVID-19 epidemic and a phase III trial. They found that having early volunteers recruit people they know, rather than enrolling those volunteers themselves, could shorten the time to confirm efficacy by up to 5 days (random acquaintances) or up to 17 days (acquaintances with the most physical contact).
- **Why it matters**: Faster vaccine trials matter for the goal of having vaccines ready within about 100 days of a new pandemic pathogen. The idea rests on the friendship paradox, and the results come only from simulation, so real-world benefit is untested.
- **Background needed**: - Vaccine efficacy (VE) trial: a study that checks whether a vaccine prevents infection by comparing infection rates in vaccinated and unvaccinated volunteers.
- Phase III trial: the large final stage of testing before approval.
- CEPI: a coalition whose target is new vaccines within 100 days of a pandemic pathogen being identified.
- Friendship paradox: on average, your friends have more friends than you do, so people chosen through friends tend to be more connected.
- Contact network: a map of who meets whom, here built from mobility data.
- Simulation: a computer model of an epidemic and trial, not a real-world test. · level: research-level

<details><summary>Original abstract</summary>

The Coalition for Epidemic Preparedness Innovation (CEPI) aims to have new vaccines available within 100 days of the next pandemic pathogen. However, the Phase III trials for COVID-19 vaccines took 75 days or more. Therefore, novel methods are needed to reduce the time required for vaccine efficacy (VE) trials. Here, we propose trial participant recruitment methods that exploit the friendship paradox (the phenomenon that, on average, an individuals acquaintances have more acquaintances than the individual). We used mobility-based network data from Portland, Oregon for our network-based simulations, and mimicked the COVID-19 epidemic in the US and a phase III trial in 2020. The results show that the proposed approach, in which seed individuals who initially express interest in contributing to a VE trial are not enrolled but instead refer their random acquaintances or best acquaintances (those maintaining the highest physical contacts) for trial participation, can reduce the time required to confirm VE by up to 5 and 17 days, respectively.

</details>

### [Nonlinear effects of tropical cyclones on global dengue burden](https://www.medrxiv.org/content/10.64898/2026.12.14.26370471v1)
*Krasovich Southworth, E.; Singleton, A. L.; Childs, M. L. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370471 v1 · relevance 0.03

- **In one sentence**: A global monthly analysis of 1,204 tropical cyclones across 30 countries and territories (1981–2022) estimates how wind and rainfall from storms shift dengue case counts, finding nonlinear rainfall effects and a peak about two months later within 100 km of storm tracks.
- **In plain words**: Tropical storms can change how many people catch dengue, a mosquito-borne viral illness, but it has been unclear whether the net effect is up or down. The researchers matched monthly dengue case records with wind and rainfall data for storms over four decades. They found that stronger winds were linked to more dengue, while rain helped at low amounts and hurt at high amounts, and that the strongest added cases showed up about two months later near storm paths.
- **Why it matters**: Storms are becoming a planning concern for health services, and this work suggests where and when extra dengue response may be needed. The text does not show how well the patterns would hold in places outside the studied set, so its practical use is still an open question.
- **Background needed**: - Dengue is a viral disease spread by mosquitoes, and its case numbers rise and fall with weather.
- Tropical cyclones (hurricanes or typhoons) bring strong winds and heavy rain, which can both help and hinder mosquito breeding and human exposure.
- "Nonlinear" means the effect of rain does not rise in a straight line: it can help at some levels and harm at others.
- "Background rain conditions" refers to how wet the area already was before the storm arrived.
- Monthly case data and storm track records were combined statistically to estimate effects; this is observational, so it shows associations rather than proven causes. · level: research-level

<details><summary>Original abstract</summary>

Tropical cyclones bring damaging winds and heavy rainfall that can shape dengue transmission, yet their net effect remains unclear, with plausible pathways differing in magnitude and sign. Combining monthly dengue case data with wind and rainfall data between 1981-2022, we estimate how dengue responds to 1,204 observed cyclones across 30 countries and territories. Dengue rises with wind speed, whereas rainfall increases dengue at low levels but decreases it at high levels, with the overall effect depending on background rain conditions when a storm hits. A storm's net effect masks heterogeneous local impacts, and we identify where and when to target storm response: dengue incidence peaked two months post-exposure and within 100 km of storm tracks, where strong winds, not rainfall, drove the added case burden.

</details>

## Public and global health

### [A Method for Analyzing Public Centers for Medicare & Medicaid Services Deficiency Narratives with Natural Language Processing](https://www.medrxiv.org/content/10.64898/2026.12.15.26370580v1)
*Michael, S. S.; Artz, M.; Walton, T. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.15.26370580 v1 · relevance 0.07

- **In one sentence**: A methodological demonstration of a multi-stage pipeline (deterministic filtering, constrained LLM relevance scoring, human-approved thresholds, and summarization) for turning CMS hospital deficiency narratives into question-specific, source-traceable datasets, illustrated with emergency department boarding.
- **In plain words**: Hospitals that fail federal inspections receive written citations describing what went wrong. This paper describes a way to sort through roughly 280,000 of those public citation records from 2010 to 2026 to find ones about a specific problem, here patients waiting in emergency departments. The authors used simple keyword-style rules first, then an AI language model to score relevance, and checked the results against records that people had labeled by hand.
- **Why it matters**: Inspection narratives are a large public record that researchers rarely analyze at scale, so a documented, checkable way to search them could be useful for health services research. Its value depends on how well the method holds up on other questions, which this text does not test beyond the one example.
- **Background needed**: - CMS (Centers for Medicare & Medicaid Services) is the US federal agency that oversees Medicare and Medicaid, and it inspects hospitals.
- A "deficiency citation" is a formal finding that a hospital broke a rule, written up as a narrative.
- Emergency department (ED) "boarding" means patients who are admitted but remain in the ED because no inpatient bed is available.
- Large language model (LLM): an AI system that reads and scores text; here it is constrained to score only pre-filtered records.
- Precision and recall: precision is how many flagged records were truly relevant; recall is how many truly relevant records were found.
- F1 score: a single number combining precision and recall (1.0 is perfect).
- Human-annotated: records labeled by people to serve as a answer key for testing. · level: intermediate

<details><summary>Original abstract</summary>

Objective. To describe a method of converting public regulatory citation records into question-specific, source-traceable datasets for health services research. Study Setting and Design. This methodological demonstration used Centers for Medicare & Medicaid Services (CMS) hospital deficiency narratives (2010-2026) and applied a sequential pipeline of deterministic filtering, constrained large language model (LLM) scoring, human-approved thresholding, and summarization to an illustrative use case of emergency department (ED) boarding. Primary outcomes were model-assigned relevance classifications. Data Sources and Analytic Sample. We analyzed secondary public CMS data from approximately 279,880 hospital citations. A deterministic stage restricted records to those describing a patient in an ED. An LLM scored only those records. Evaluation used 76 human-annotated actual records: 30 ED-related and 46 confusion/look-alikes. Principal Findings. The deterministic stage correctly classified all 30 ED-related records (recall 1.000, 95% CI 0.886-1.000) and misclassified 5 of 46 non-ED records (precision 0.857, 95% CI 0.706-0.937; F1 0.923), selecting 27,665 records (9.9%) as ED-related. LLM scoring identified 600 records (2.2%) with relevance >=0.8 for boarding. Final LLM summarization was demonstrated using all 21 records from 2025 with relevance scores >=0.9. Conclusions. This multi-stage approach combines deterministic natural language processing with LLM scoring to support reproducible, modular, versioned, source-traceable regulatory and health services research that humans can validate.

</details>

### [Health insurance, migration, and social inequalities in cervical and breast cancer screening among Colombian women: A cross-sectional analysis of the 2025 National Demographic and Health Survey](https://www.medrxiv.org/content/10.64898/2026.12.15.26370544v1)
*Galvis-Acevedo, S.; Londono-Gallego, J. L.; Jaramillo-Aguirre, L. S.* · `public and global health` · medRxiv doi:10.64898/2026.12.15.26370544 v1 · relevance 0.05

- **In one sentence**: A cross-sectional analysis of the nationally representative 2025 Colombian Demographic and Health Survey examining how insurance type, Venezuelan migration, education, ethnicity, conflict victimization and disability relate to cervical and breast cancer screening uptake among women.
- **In plain words**: This study looks at whether women in Colombia get routine checks that find cervical and breast cancer early, and whether that depends on their health insurance, where they were born, their schooling, and their background. Using a large national household survey, the researchers found that about 1 in 5 women were not up to date on cervical screening and about 2 in 5 had no recent mammogram. Women without insurance, those in the subsidized scheme, Venezuelan-born women, less-educated women and Indigenous women were more likely to be behind on cervical screening.
- **Why it matters**: Screening gaps mean cancers can be caught later, when they are harder to treat, so these patterns matter for health equity in a large middle-income country. The paper suggests that the insurance system itself shapes who gets screened, which may point to policy levers such as enrollment and organized screening programs; the text does not test whether any specific policy would work.
- **Background needed**: - Cervical screening looks for HPV infection or abnormal cells in the cervix (via cytology, HPV test, or visual inspection); mammography is breast X-ray screening.
- "Up to date" here means a qualifying test within the past three years.
- Colombia's insurance has a contributory scheme (tied to formal employment and contributions) and a subsidized scheme (for lower-income people); some people are uninsured.
- A prevalence ratio (PR) compares how common an outcome is between groups; PR 1.5 means about 50% more common than the reference group.
- Confidence intervals (CI) show the range of plausible values around an estimate.
- Cross-sectional means data were collected at one point in time, so it shows associations, not cause and effect.
- Demographic and Health Surveys are standardized national household surveys. · level: intermediate

<details><summary>Original abstract</summary>

Cervical and breast cancer screening coverage in Colombia remains below international targets, and little is known about how health insurance, Venezuelan migration, armed-conflict victimization, and disability shape access at the national level. We analyzed data from the 2025 Colombian National Demographic and Health Survey (ENDS 2025), a nationally representative household survey conducted between May 2024 and January 2025. For cervical screening, we included women aged 25-65 years who had initiated vaginal sexual intercourse and had not undergone hysterectomy (n = 25,067); for mammography, we included women aged 50-69 years (n = 16,750). The outcomes were not being up to date with cervical screening (no cytology, human papillomavirus test, or visual inspection within the past three years) and having no mammogram within the past three years. We estimated weighted prevalences and prevalence ratios (PRs) using Poisson regression, accounting for the complex survey design. Overall, 20.4% (95% CI: 19.1-21.8) of women were not up to date with cervical screening, and 42.4% (95% CI: 39.8-45.0) had no recent mammogram. In adjusted analyses, being uninsured (PR 1.91; 95% CI: 1.61-2.27) and being enrolled in the subsidized insurance scheme (PR 1.27; 1.17-1.37) were associated with not being up to date with cervical screening, as were being born in Venezuela (PR 1.27; 1.09-1.49), having no schooling or only primary education (PR 1.63; 1.47-1.81), and self-identifying as Indigenous (PR 1.24; 1.09-1.41). The gap among migrant women depended on the insurance scheme: it was not observed among women in the contributory scheme (PR 0.94; 0.55-1.59), but it was present among those in the subsidized scheme (PR 1.26; 1.04-1.53) and among uninsured women (PR 1.45; 1.09-1.92). A similar pattern was observed for mammography (uninsured, PR 1.66; 1.43-1.92; born in Venezuela, PR 1.17; 1.02-1.34). Armedconflict victimization and disability were not independently associated with either outcome. Inequalities in cancer screening in Colombia follow the structure of the health insurance system and overlap with migration status, education, and ethnicity. Expanding effective health insurance enrollment among Venezuelan migrant women and strengthening organized screening within the subsidized scheme could reduce these gaps.

</details>

## Psychiatry and neurology

### [Attenuated gait-phase-related spectral dynamics in early Parkinson's disease](https://www.medrxiv.org/content/10.64898/2026.12.12.26370320v1)
*Peskar, M.; Miladinovic, A.; Omejc, N. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.12.26370320 v1 · relevance 0.12

- **In one sentence**: A small cross-sectional EEG study comparing gait-phase-related cortical spectral modulation in early Parkinson's disease and healthy controls during single- and dual-task walking on wide and narrow lanes.
- **In plain words**: People with Parkinson's disease often walk worse when they must also think about something else or when the path is narrow. This study recorded brain activity with a cap of 128 EEG sensors while 11 people with early Parkinson's and 13 healthy older adults walked. The researchers found that the brain's rhythmic activity changed less across each step in the Parkinson's group, especially during the swing phase of the leg.
- **Why it matters**: Brain signals that track each step could in principle serve as markers of gait problems in Parkinson's, but the authors say their translational value is still unclear. The study is small, so the findings are best treated as preliminary.
- **Background needed**: - Parkinson's disease: a progressive neurological disorder affecting movement; early stage here means mild disease.
- Dual-tasking: performing a walking task and a cognitive task at the same time, which typically worsens gait.
- Gait phases: the stance (foot on ground) and swing (foot in air) parts of each step; double-support is when both feet touch the ground.
- EEG: electrodes on the scalp measuring electrical brain activity; beta and low-gamma are frequency bands of that activity.
- Desynchronization: a drop in power within a frequency band, often linked to active movement planning.
- Cluster-based permutation statistics: a statistical method for finding patterns across many electrodes and time points while correcting for multiple comparisons.
- Cross-sectional: data collected at one point in time, so it cannot show cause and effect or change over time. · level: research-level

<details><summary>Original abstract</summary>

Gait impairments in Parkinsons disease (PD) become more pronounced when walking is combined with a cognitive task (dual-tasking) or constrained by the environment. However, it is not well understood how the disease, cognitive load, and environmental constraints interact during walking, and how this interaction is reflected in cortical activity. In this cross-sectional study, 11 individuals with PD (61.7 {+/-} 6.5 years; 4 women) and 13 healthy controls (HC; 63.0 {+/-} 6.8 years; 5 women) completed a walking task, manipulating task condition (single-vs. cognitive-motor dual-task) and lane width (wide vs. narrow). A 128-channel mobile electroencephalography (EEG) synchronized with motion capture recorded neural activity, and gait-phase-related spectral modulations were analysed using cluster-based permutation statistics. During dual-task walking, all participants walked more slowly and showed increased stride time, double-support time, and swing-phase variability. Compared to HC, participants with PD walked more slowly, showed longer double-support times, and exhibited reduced gait-phase-related beta and low-gamma desynchronization during the swing phase at central and frontal midline electrodes. Participants subjectively prioritized the cognitive task, consistent with preserved cognitive performance despite gait deterioration. Both PD and dual-tasking promoted a cautious gait pattern. Attenuated cortical modulation in early-stage PD may reflect disrupted timing linked to altered afferent feedback. Future studies should assess more challenging tasks to clarify compensatory strategies and the potential translational value of cortical gait markers.

</details>

### [Motivation, stigma and post-acute psychological outcomes after psychedelics use: insights from the Italian Global Psychedelic Survey 2025](https://www.medrxiv.org/content/10.64898/2026.12.16.26370569v1)
*Lo Jacono, A.; Dal Bianco, B.; Jelmoni, A. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.16.26370569 v1 · relevance 0.11

- **In one sentence**: A cross-sectional analysis of the Italian subsample (N = 532) of the Global Psychedelic Survey 2025 that relates reasons for psychedelic use, perceived stigma, and self-rated experience to self-reported post-acute anxiety and depression, using both yes/no symptom presence and a composite burden index.
- **In plain words**: Psychedelic drugs such as psilocybin and LSD are being studied as possible treatments, but most evidence comes from clinical trials, not everyday use. This paper uses survey answers from Italian people who had used psychedelics to ask whether their reasons for taking them, and whether they felt stigmatized, went along with anxiety or depression in the days and weeks after use. Reasons framed around self-improvement were linked to lower depression and anxiety burden, while having many different reasons for use and feeling stigmatized were linked to more problems.
- **Why it matters**: It addresses a gap between controlled trial results and real-world experience, and suggests that why people use these substances and how they are treated socially may matter for safety. Because the data are self-reported and cross-sectional, the findings show associations, not cause and effect, and should be read as hypotheses for further study.
- **Background needed**: - Psychedelics: substances such as psilocybin (magic mushrooms), LSD and DMT that alter perception and mood.
- Global Psychedelic Survey: an online questionnaire of people who have used these substances; this paper uses only the Italian responses.
- Post-acute outcomes: symptoms reported after the acute drug effects have worn off.
- Binary outcome: simply whether a symptom was present or not.
- Total Burden index: a single score combining how often symptoms occur, how long they last, how severe they are, and how much they interfere with daily life.
- Motivation categories: recreational use is the reference group; others include enhancement-oriented (e.g., personal growth) and motivational breadth (how many different reasons a person gives).
- Regression models: statistical methods that estimate associations while adjusting for factors such as age, sex, experience and stigma.
- Stigma: perceived social disapproval of drug use. · level: intermediate

<details><summary>Original abstract</summary>

Rationale: Psychedelic substances show therapeutic promise, but evidence largely comes from controlled trials. Real-world post-acute difficulties, particularly anxiety and depression, remain underexamined in relation to motivations for use and socio-cultural factors such as stigma. Objectives: To examine whether motivations for psychedelic use, motivational breadth, self-rated experience, and perceived stigma are associated with post-acute anxiety and depressive outcomes, assessed both as binary symptom presence and as continuous burden using a composite Total Burden index. Methods: Data came from the Italian subsample of the Global Psychedelic Survey 2025 (N = 532). Post-acute anxiety and depression were assessed as binary outcomes and through a Total Burden index integrating symptom presence, duration, severity, and functional interference. Motivations were modeled compositionally, with recreational use as reference. Regression models adjusted for age, sex, self-rated psychedelic experience, and perceived stigma. Results: Post-acute anxiety was reported by 18.5% of respondents and depression by 37.4%. Enhancement-oriented motivations were associated with lower likelihood and burden of depressive outcomes and lower anxiety burden. Greater motivational breadth was associated with higher likelihood of anxiety and depression presence and increased burden across outcomes. Perceived stigma was positively associated with anxiety and depression presence and with depression burden. Younger age and female sex were associated with depression outcomes but not anxiety. Findings were robust across alternative model specifications. Conclusions: Motivational structure and perceived stigma were associated with post-acute psychological outcomes in this naturalistic Italian sample, supporting intention- and stigma-sensitive approaches to psychedelic risk assessment, harm reduction, and public health policy.

</details>

## Oncology

### [Longitudinal CyTOF Profiling Identifies Immunophenotypic and Phosphoproteomic Changes in Acute Myeloid Leukemia Following Venetoclax plus Azacitidine Therapy](https://www.medrxiv.org/content/10.64898/2026.12.16.26370497v1)
*Vanttinen, I.; Gullaksen, S.-E.; Hellesoy, M. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.16.26370497 v1 · relevance 0.06

- **In one sentence**: Longitudinal single-cell CyTOF profiling of 93 adults with AML treated with venetoclax plus azacitidine in the VenEx trial links pre-treatment and early pATR, NF-kB phosphorylation, immune cell levels, and relapse-associated surface markers to response.
- **In plain words**: Acute myeloid leukemia is a blood cancer, and a two-drug regimen (venetoclax plus azacitidine) helps many older patients, but many still resist treatment or relapse. The researchers used a method that measures dozens of proteins inside and on the surface of individual blood cells, tracking 93 patients over time during the trial. They report that certain signaling markers and immune cell levels before treatment distinguished patients who responded from those who did not.
- **Why it matters**: The study tracks both cancer cells and immune cells in the same patients across treatment, which may help explain why some patients resist therapy. The text does not show whether these markers would be useful for predicting outcomes or guiding treatment in practice; that would require further validation.
- **Background needed**: - Acute myeloid leukemia (AML): a cancer of the blood-forming cells in the bone marrow.
- Venetoclax: a drug that blocks BCL-2, a protein that helps cancer cells survive.
- Azacitidine: a drug that alters how DNA-related genes are switched on and off.
- CyTOF (mass cytometry): a lab method that tags cells with heavy-metal labels and measures many markers on each cell at once.
- Phosphorylation: adding a phosphate group to a protein, often switching it on or off; pATR and pNF-kB are phosphorylated forms of two signaling proteins.
- ATR and NF-kB: signaling proteins involved in DNA damage responses and inflammation/immune signaling, respectively.
- Clinical trial context: data come from a prospective trial (VenEx) with repeated sampling of patients. · level: research-level

<details><summary>Original abstract</summary>

The combination treatment with BCL-2 inhibitor venetoclax and azacitidine (Ven+Aza) has improved response and survival outcomes for elderly patients with acute myeloid leukemia (AML), yet treatment resistance and relapse affect many patients. Here, we utilized single-cell Cytometry by time-of-flight (CyTOF) with 43 phenotypic and intracellular markers to longitudinally profile 93 adult patients with AML who underwent Ven+Aza treatment in the prospective VenEx trial (clinicaltrials.gov NCT04267081). Phosphorylation levels of Ataxia telangiectasia and Rad3-related (ATR) kinase, a key activator of the DNA damage response and replication stress pathway, discriminated non-responders from responders at pre-treatment. Phosphorylated ATR (pATR) remained consistently elevated in the leukemic blasts of non-responders during the first 15 days of Ven+Aza treatment. By contrast, responders exhibited higher levels of immune cells at pre-treatment, particularly CD4 T cells and CD3 double negative T cells, where an increase in NF-kB phosphorylation (pNF-kB) was associated with durable remission. At relapse, the initially responding patients showed reduced levels of B cells, and increased expression of surface proteins CD14, CD15, and CD56 on AML blasts. Collectively, this study highlights the utility of CyTOF for longitudinal profiling of AML patients in a clinical trial context, revealing insights into the dynamics of malignant and immune cells during Ven+Aza therapy.

</details>

### [Repeated Superselective Intraarterial Bevacizumab Following Blood Brain Barrier Disruption for Recurrent Unifocal High-Grade Glioma: A Phase I/II Trial](https://www.medrxiv.org/content/10.64898/2026.12.17.26370463v1)
*Mejia, S. M.; Keister, E.; Wong, T. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.17.26370463 v1 · relevance 0.05

- **In one sentence**: A phase I/II trial reporting that repeated superselective intra-arterial infusions of bevacizumab, given after temporarily opening the blood-brain barrier, were feasible and generally well tolerated in 35 patients with recurrent unifocal high-grade glioma, with median progression-free survival of 2.3 months and median overall survival of 9.7 months.
- **In plain words**: Brain tumors called high-grade gliomas often return after treatment, and standard drugs struggle to reach them. This study tested a method that temporarily loosens the brain's protective barrier and delivers the anti-blood-vessel drug bevacizumab directly through the artery feeding the tumor, repeating it each time the tumor grew back. The authors report that the procedure was manageable for patients and that survival times were in a range similar to other bevacizumab-based approaches.
- **Why it matters**: Getting drugs past the blood-brain barrier into recurrent brain tumors is a long-standing problem, so a repeatable delivery method is of interest. The text does not include a control group, so it cannot show whether the approach works better than existing treatments; the authors themselves call for a prospective controlled study.
- **Background needed**: - High-grade glioma: an aggressive primary brain tumor (grades 3 and 4 in the WHO scale), which often recurs.
- Blood-brain barrier (BBB): a tightly regulated lining of brain blood vessels that blocks many drugs from entering brain tissue.
- BBB disruption (BBBD): a temporary opening of that barrier, here done so that drugs can pass through.
- Superselective intra-arterial infusion: delivering a drug through a catheter threaded into the artery that supplies the tumor, rather than through a vein.
- Bevacizumab: an antibody drug that blocks vascular endothelial growth factor (VEGF), slowing the growth of new blood vessels that tumors rely on.
- Phase I/II trial: an early-stage clinical study focused on safety and early signs of effectiveness, typically without a control group.
- Progression-free survival (PFS): time until the disease grows or the patient dies; overall survival (OS): time until death from any cause.
- Kaplan-Meier estimates: standard statistical curves for estimating survival over time from patient follow-up data. · level: research-level

<details><summary>Original abstract</summary>

Background: Recurrent high-grade glioma (rHGG) remains difficult to treat because of limited drug delivery and persistent tumor-supporting vascular niches. We investigated the safety and potential efficacy of repeated superselective intra-arterial cerebral infusions (SIACI) of bevacizumab (BV) following blood-brain barrier disruption (BBBD) in patients with rHGG. Methods: The first SIACI BV treatment was designated day 0, with subsequent treatments administered after radiographic progression. Tumor response was assessed radiographically, and progression-free survival (PFS) and overall survival (OS) were estimated using Kaplan-Meier methods. Results: In the cohort of 35 patients, the median PFS was 2.3 months (95% CI, 2.0-3.0), with estimated 1-, 2-, 3-, 4-, 5-, and 6-month PFS rates of 91.4% (95% CI, 75.7-97.2), 68.6% (50.5-81.2), 34.3% (19.3-49.8), 14.3% (5.2-27.7), 11.4% (3.6-24.2), and 8.6% (2.2-20.6), respectively. Median OS was 9.7 months (95% CI, 8.0-11.5), with estimated 6-, 12-, 18-, and 24-month OS rates of 88.3% (95% CI, 71.8-95.4), 32.4% (17.6-48.1), 11.8% (3.7-24.9), and 5.9% (1.1-17.2), respectively. In total, 66 Grade 1, 41 Grade 2, 20 Grade 3, and 2 Grade 4 adverse events were reported. Of these, 9 Grade 1, 2 Grade 2, 8 Grade 3, and 1 Grade 4 events were considered possibly or probably related to the study treatment or procedure. Conclusions: Repeated SIACI BV following BBBD was feasible and generally well tolerated in patients with rHGG. Survival outcomes were comparable to those reported with existing BV-based approaches, supporting further prospective controlled evaluation of repeated SIACI BV delivery.

</details>

## Health informatics and medical AI

### [Effects of claim-level verification on error detection in medical responses generated by large language models](https://www.medrxiv.org/content/10.64898/2026.12.13.26370308v1)
*Yi, H.; Choi, S.; Jo, J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.13.26370308 v1 · relevance 0.11

- **In one sentence**: The paper tests whether checking large language model medical answers one claim at a time, rather than one sentence at a time, catches more injected errors when each claim is checked against PubMed evidence.
- **In plain words**: AI chatbots often write medical answers that pack several facts into one sentence, and a single wrong detail, such as a drug dose, can matter even when the rest is right. This paper describes a checking tool, Claim-Level Grounding Verification, that splits each answer into separate claims and compares each one with published PubMed evidence. The authors report that checking claim by claim caught far more deliberately inserted errors than checking whole sentences.
- **Why it matters**: Medical AI output is increasingly used in decisions, so how finely it is checked affects which mistakes get flagged. The paper also shows a trade-off: a stricter rule that flags weakly supported claims finds more problems but also raises more false alarms, so the choice depends on whether the goal is catching outright contradictions or flagging claims for human review.</why>
<parameter name="background">- Large language model (LLM): an AI system that generates text, here used to write medical responses.
- Claim: a single checkable statement, such as one drug dose or one eligibility condition.
- Grounding / evidence retrieval: checking whether a statement is supported by source documents; here, PubMed abstracts of biomedical research.
- Sensitivity / recall: the share of real errors that the checker catches.
- Precision: the share of flagged items that are truly problems.
- Injected error: a deliberately planted mistake used to test whether the checker finds it.
- The text reports results on 100 sentences with one injected error each, a separate benchmark, and 229 evaluable claims from three LLMs; it gives no detail on the specific models, prompts, or evidence-matching method, so those details cannot be assessed from this summary alone.</why>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) can integrate multiple medical claims into a single response. Even when most claims are supported by biomedical evidence, errors in individual details, such as drug dosage or patient eligibility, may influence treatment decisions. The influence of evaluation granularity on error detection under identical evidence conditions remains unclear. Here we show that claim-level verification improves the detection of errors introduced into medical statements. We developed Claim-Level Grounding Verification (CGV) to decompose medical responses into independently verifiable claims and assess each against evidence retrieved from PubMed. Across 100 sentences containing a single injected error, claim-level verification increased detection sensitivity from 50% to 92%, identifying 88% of the errors missed by sentence-level evaluation. In a separate benchmark, extending the detection criterion to include insufficiently supported and unverified claims increased recall from 0.480 to 0.940 while reducing precision from 1.000 to 0.839. Among 229 evaluable claims generated by three LLMs, 72.9% were supported, 24.5% were insufficiently supported, and 2.6% were contradicted. These findings provide an empirical basis for selecting evaluation units and evidence criteria according to whether the objective is to detect explicit contradictions or identify claims requiring further review.

</details>

### [CueCut: Non-Generative Event-Based Retrieval for Efficient Clinical Information Extraction from Longitudinal Health Records](https://www.medrxiv.org/content/10.64898/2026.12.16.26369860v1)
*Rouhollahi, A.; Homaei, A.; Zancanaro, E. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.16.26369860 v1 · relevance 0.11

- **In one sentence**: A single-registry, descriptive evaluation of CueCut, a non-generative retriever that indexes clinical notes as dated structured events, compared against locally hosted LLMs on 694 predefined questions about 100 CABG patients.
- **In plain words**: Doctors' notes in electronic health records are long and span years, and answering a question about them often means having a large language model reread everything, which is slow and costly. This paper describes CueCut, a method that first turns each record into a short, dated list of clinical events so that questions can be answered by lookup rather than by generating text. On 694 predefined questions about 100 heart bypass surgery patients, CueCut answered 92.2% correctly, with no failed runs, while the language models scored 75.5% to 81.4% under their original settings.
- **Why it matters**: Running large language models over patient records repeatedly is expensive and can be hard to run locally, so a cheaper, more predictable way to pull out fixed information could matter for building registries and routine record analysis. The text supports these claims only for one registry and one type of surgery; the authors themselves say multicenter validation is needed.
- **Background needed**: - EHR: electronic health record, the digital chart of a patient's care over time.
- LLM (large language model): an AI system that generates text; here, models were run on local computers.
- Retrieval: finding the relevant passages in a document before answering a question.
- BM25: a classic keyword-matching search method, used as a baseline.
- Yield: share of all scheduled questions answered correctly, with failures counted as wrong.
- CABG: coronary artery bypass grafting, a heart surgery.
- Registry: an organized database of patients with a condition, often used for quality tracking.
- Non-generative: the system selects and matches information rather than writing new text.
- Patient-clustered CI: a confidence interval that accounts for multiple questions per patient.
- Exploratory MIMIC-IV test: a small check on a public ICU dataset, where the systems mostly abstained. · level: research-level

<details><summary>Original abstract</summary>

Background. Extracting information from longitudinal electronic health records (EHRs) remains challenging. Conventional retrieval relies on fixed-size text chunks, while large language models (LLMs) repeatedly reprocess extensive documentation at substantial cost. We developed CueCut, a non-generative retriever that converts clinical narratives into structured, dated events for repeated retrieval without generative inference. Objective. To evaluate the accuracy, reliability, and computational efficiency of event-based retrieval against LLM-based approaches. Methods. We compared CueCut with four locally hosted LLMs (MedGemma, GPT-OSS, Inkling 2 Mini, Muse Glimmer 30B; two added post hoc) on 694 predefined questions about 100 coronary artery bypass grafting patients. LLMs read whole records (original or relaxed limits) or BM25-retrieved passages. Primary endpoint: yield, the proportion of all scheduled questions answered correctly (failures count as incorrect). References came from structured clinical records, supplemented by physician review of 30 patients (two readers each; 11 of 222 questions with unresolved disagreement excluded). Results. CueCut achieved a yield of 92.2% (89.1-95.1%) without operational failures, versus 75.5-81.4% for the LLMs under original settings. With relaxed limits, CueCut remained higher than MedGemma, GPT-OSS, and Muse Glimmer 30B by 12.1, 4.3, and 6.1 points, but did not differ detectably from Inkling 2 Mini (91.5%; difference 0.7, patient-clustered 95% CI -4.1 to 5.9) or with retrieval (92.4%). CueCut needed 3.4 seconds per correct answer, 8.5 to 10.6 times less than Inkling 2 Mini. Against physician references (210 questions), yield was 91.9% for CueCut and 95.2% for relaxed Inkling 2 Mini. In an exploratory 20-note MIMIC-IV test, the systems mostly abstained. Conclusions. In this single-registry, descriptive evaluation, structured event-level indexing offered a computationally efficient and operationally reliable alternative (no failures on 694 questions) to repeated generative reasoning for predefined clinical information extraction. It is a potential foundation for scalable, local EHR analysis and automated registry construction. Multicenter validation is warranted.

</details>

## Econometrics and applied economics

### [Identification and maximum likelihood estimation of sequential multivariate probit models and their extensions](https://arxiv.org/abs/2612.27537)
*Sofiia Dolgikh, Bogdan Potanin* · `econ.EM` · arXiv:2612.27537v1 · relevance 0.12

- **In one sentence**: The paper gives geometric conditions under which sequential multivariate probit models (chains of linked yes/no choices with correlated normal errors) are globally identified, and proves existence and strong consistency of maximum likelihood estimators, with asymptotic normality under further assumptions, including extensions such as endogenous switching.
- **In plain words**: The paper studies statistical models for a chain of connected yes/no decisions, where each step depends on the previous one and the errors are correlated. It asks when the data can uniquely pin down the model's parameters and when the standard estimation method works reliably. The authors give conditions on the explanatory variables, show that the estimator is consistent under mild assumptions, and extend the results to some more general settings.
- **Why it matters**: Sequential probit models are widely used in applied economics and social science for sequential choices and selection problems, so rigorous identification and consistency results matter for trusting their estimates. The paper also states mathematical bounds on derivatives of the multivariate normal log-CDF that it considers of independent interest; the text does not say how widely these bounds will be used beyond this setting.
- **Background needed**: - Probit model: a regression for yes/no outcomes where a latent normal variable crosses a threshold.
- Multivariate normal CDF: the probability that several correlated normal variables fall below set values.
- Identification: whether different parameter values could produce the same data distribution; if not, the parameters are identified.
- Maximum likelihood estimation: choosing parameters that make the observed data most probable.
- Strong consistency: the estimator converges to the true value almost surely as the sample grows.
- Fisher information matrix: a measure of how much information the data carry about parameters; its positive definiteness supports asymptotic normality.
- Endogenous switching: a setting where the regime a unit falls into is itself chosen in a way correlated with outcomes.
- Real analyticity: a smoothness property of functions that can be expressed as convergent power series. · level: research-level

<details><summary>Original abstract</summary>

We develop identification and maximum likelihood estimation theory for sequential multivariate probit models with an arbitrary number of selection criteria and extend the analysis to more general observation mechanisms. Combining real analyticity of the multivariate normal CDF with limiting-probability arguments, we derive geometric identification conditions on regression coefficients and extend these arguments to directional derivatives of sequential probabilities. The proposed conditions, imposed only at the true parameter vector, ensure global identification without requiring exclusion restrictions, independent variation of all indices or unbounded regressor support. Four is the smallest number of continuous regressors for which these conditions can hold for an arbitrary number of binary equations. Under the identification conditions and standard sampling and compactness assumptions, maximum likelihood estimators exist and are strongly consistent without moment restrictions on the regressors. Finite second moments of the regressors additionally ensure finiteness and positive definiteness of the Fisher information matrix and, under further standard regularity conditions, asymptotic normality. Identification and strong consistency extend to more general observation mechanisms, including endogenous switching in binary equations, through sequential subsystems whose outcomes can be reconstructed from the observed data. Of independent mathematical interest, we establish sharp linear and quadratic growth bounds in the norm of the centered arguments for mixed argument--covariance derivatives and second covariance derivatives of the multivariate normal log-CDF, respectively.

</details>

### [Diagnosing Included Variable Bias from Mismeasured Confounders](https://arxiv.org/abs/2612.27788)
*Yingyao Hu, Matthew Shum* · `econ.EM` · arXiv:2612.27788v1 · relevance 0.08

- **In one sentence**: The paper studies regressions with a binary confounder measured only by a binary classifier's prediction, showing when including the noisy proxy adds included variable bias, and proposes a validation-free test of whether proxy error correlates with treatment.
- **In plain words**: Researchers often want to control for a yes/no factor, such as whether a person has a condition, but only have an automated classifier's guess about it. This paper looks at what goes wrong in a regression when that guess is used in place of the true factor. It finds that adding the guess can make bias worse, and that the problem is most serious when the guess's errors are linked to the treatment being studied.
- **Why it matters**: Machine-learning predictions are increasingly used as stand-ins for variables that are costly or impossible to measure directly, so whether including them is safe matters for applied causal estimates. The text does not say how widely this issue has been studied elsewhere, so its broader significance is unclear from the excerpt alone.
- **Background needed**: - Omitted variable bias: leaving out a factor that affects both treatment and outcome distorts the estimated effect of treatment.
- Proxy: a measurable stand-in for a factor that cannot be observed directly.
- Included variable bias: bias introduced by adding a variable to a regression that is itself affected by the treatment or otherwise distorted.
- Binary classifier: a model that sorts cases into two categories, such as yes or no.
- Validation data: a small sample where the true values are known, used to check the proxy's accuracy.
- Eigendecomposition: a matrix technique for extracting underlying patterns, here used to recover error rates from observed frequencies.
- Size and power: how often a test wrongly rejects when there is no effect, and how often it correctly rejects when there is one. · level: research-level

<details><summary>Original abstract</summary>

We study regressions with a binary confounder proxied by a binary classifier prediction. Omitting the proxy leaves omitted variable bias; including it can introduce included variable bias. If the proxy error is uncorrelated with treatment and the proxy is informative, inclusion does not increase bias or change its sign. If the error is correlated with treatment, inclusion bias can have the opposite sign and be larger. We propose a test of this correlation that requires no validation data. With binary treatment and three proxies, eigendecomposition within treatment cells identifies error rates. Simulations show good size and power.

</details>

## Economic theory

### [On extensive measurement in social choice](https://arxiv.org/abs/2612.27903)
*Ryoga Doi, Noriaki Okamoto* · `econ.TH` · arXiv:2612.27903v1 · relevance 0.16

- **In one sentence**: This paper revisits three results of Nebel (2024) on social choice under extensive measurement, showing that some axioms can be weakened or reduced and that Nebel's main utilitarian characterization needs correcting.
- **In plain words**: The paper looks at how a society should rank outcomes when people's well-being can be compared in ratios and when the number of people can vary. It re-examines three claims from a earlier paper by Nebel and reports that one of them is flawed. The authors show that the claimed characterization of classical utilitarianism also fits a wider family of weighted utilitarian rules, and they propose a repaired version.
- **Why it matters**: Its main contribution is a correction to a published characterization of utilitarianism, which matters for anyone relying on that result in welfare economics or ethics. The text itself is limited to the axioms and theorems, so its wider significance beyond this technical debate is not something it establishes.
- **Background needed**: - Social choice theory: studies how individual preferences or well-being are aggregated into a collective ranking.
- Arrow's independence of irrelevant alternatives (IIA): the ranking of two options should not depend on a third, irrelevant option.
- Extensive measurement: well-being is measured on a scale with a meaningful ratio, not just an ordering.
- Pareto principle: if everyone is better off, society should rank the outcome higher; the weak version is a milder form.
- Anonymity: the social ranking does not depend on who the individuals are, only on their well-being.
- Utilitarianism: society maximizes the sum of individual well-being; positively weighted utilitarianism gives each person a fixed positive weight.
- Axiomatic characterization: showing that a set of stated rules picks out exactly one family of rules. · level: research-level

<details><summary>Original abstract</summary>

We revisit three of Nebel's (2024) results on social choice under extensive measurement. First, we show that, on the Extensive Domain, Ratio IIA and Monotonicity of the social ordering imply Arrow's IIA. This reduction gives an alternative proof of Nebel's Theorem 3, the strong-dictatorship characterization, which does not pass through welfarism. Second, we strengthen Nebel's Theorem 2, the anonymity impossibility. For every population size of at least two, Anonymity and Ratio IIA are incompatible with Weak Pareto alone, without Pareto Indifference. Third, in his main result, Nebel (2024, Theorem 5) claims that Weak Pareto, Extensive Social Preference, Interpersonal Ratio IIA, and Fixed-Population Anonymity jointly characterize classical utilitarianism in the variable-population model. We show, however, that Fixed-Population Anonymity is redundant because it follows from Interpersonal Ratio IIA alone. Furthermore, the four axioms characterize positively weighted utilitarianism. Hence, every positively weighted utilitarian rule with unequal weights provides a counterexample to Theorem 5. We then restore the characterization of classical utilitarianism by replacing Fixed-Population Anonymity with a pairwise anonymity condition.

</details>

### [Extensive social choice without Pareto](https://arxiv.org/abs/2612.27902)
*Ryoga Doi, Noriaki Okamoto* · `econ.TH` · arXiv:2612.27902v1 · relevance 0.15

- **In one sentence**: Characterizes social welfare functions under Nebel's extensive-measurement framework, replacing Arrow's IIA with the weaker Ratio IIA and dropping Pareto and non-imposition, in both fixed- and variable-population settings.
- **In plain words**: This paper is about how a group can turn many individuals' rankings of options into one group ranking, a problem studied since Arrow. The authors work in a setting where people's preferences are compared through combinations of alternatives, not just single rankings, and they drop two standard fairness conditions (Pareto and non-imposition). They find that the only rules meeting their remaining conditions are a few extreme types, such as ones where one person decides, or ones where the group ordering never changes with the profile, and in a variable-population setting, imposed rules or signed weighted utilitarian rules.
- **Why it matters**: It sharpens the results of Nebel (2024) by showing which rules survive once the Pareto condition is removed, which matters for how strictly the impossibility results of social choice theory depend on their assumptions. The text does not discuss applications beyond theory, so its wider significance is uncertain.
- **Background needed**: - Social welfare function: a rule mapping everyone's rankings of alternatives to one group ranking.
- Arrow's independence of irrelevant alternatives (IIA): the group's ranking of two options should depend only on how individuals rank those two.
- Pareto: if everyone prefers x to y, the group must too. Non-imposition: every ranking of the group must be achievable.
- Dictatorship: the group ranking simply copies one person; "inverse" dictatorship reverses that person's ranking.
- Extensive measurement: comparing combinations (concatenations) of alternatives, as in comparing lengths by laying rods end to end.
- Utilitarian (weighted): ranking by a sum of individual welfare numbers, possibly with weights that can be negative ("signed"). · level: research-level

<details><summary>Original abstract</summary>

We study social welfare functions in the extensive-measurement models of Nebel (2024) without Pareto or non-imposition. Nebel weakens Arrow's independence of irrelevant alternatives (IIA) by allowing society to consider how individuals rank all finite concatenations of the two alternatives being compared. He calls this weaker condition Ratio IIA. In the fixed-population model, we show that a social welfare function satisfies Ratio IIA and Extensive Social Preference if and only if it is imposed, strongly dictatorial, or strongly inversely dictatorial. In particular, we show that if society strictly prefers one alternative to another at every profile, then the entire social ordering is independent of the profile. Finally, we extend our characterization to Nebel's variable-population model with interpersonal comparisons. We show that a generalized social welfare function satisfies Interpersonal Ratio IIA and Extensive Social Preference if and only if it is imposed or signed weighted utilitarian.

</details>

## Game theory and algorithmic economics

### [Balanced Fair Division](https://arxiv.org/abs/2612.29275)
*Benjamin Cookson, Jakob de Raaij, Max Dupr\'e la Tour et al.* · `cs.GT` · arXiv:2612.29275v1 · relevance 0.16

- **In one sentence**: The paper studies balanced fair division of indivisible items under arbitrary valuations, proving existence of balanced EF[1,1] allocations for identical valuations and for prime-power numbers of agents, and showing balanced swap-envy-free allocations can fail while identifying sharp swap thresholds per bundle size.
- **In plain words**: The paper looks at how to split a set of indivisible items among several people so that each gets almost the same number of items and no one envies another by more than a small, fixable amount. The authors prove that such splits always exist in some important cases, such as when everyone values items the same way or when the number of people is a prime power. They also show that a stronger version of the fairness rule, where one swap of items between two people removes envy, can fail in general.
- **Why it matters**: The question of whether balanced EF[1,1] allocations always exist for arbitrary heterogeneous valuations is described in the text as a major open problem in fair division, so partial results matter for that line of work. The text does not say what practical applications it may connect to, so beyond the theory itself the relevance is unclear.
- **Background needed**: - Fair division: splitting goods or tasks among agents so that each is treated fairly.
- Indivisible items: items that cannot be cut, so exact equal shares are often impossible.
- Valuation: how much an agent values each bundle of items; "arbitrary" means no restrictions on these preferences.
- Envy-freeness (EF): no agent prefers another agent's bundle to their own.
- EF1 / EF[1,1]: envy can be removed by discarding one item from the envied bundle (and, in EF[1,1], one chore from the envious bundle).
- Goods vs. chores: goods are desirable items, chores are undesirable ones; the paper's setting allows both.
- Balanced: any two agents' bundle sizes differ by at most one.
- Swap-envy-freeness: envy can be removed by exchanging a single item between two bundles.
- Prime-power: a number of the form p^k for a prime p (e.g., 2, 3, 4, 5, 7, 8, 9). · level: research-level

<details><summary>Original abstract</summary>

We study balanced allocations of indivisible items among agents with arbitrary valuations over bundles. An allocation is balanced if the numbers of items received by any two agents differ by at most one. It is envy-free up to one good and one chore (EF[1,1]) if envy between any two agents can be eliminated by removing at most one item from the envied agent's bundle and at most one from the envious agent's bundle. For monotone valuations (pure goods or pure chores), this is the usual envy-freeness up to one item (EF1) as only one bundle needs to be modified. A major open question in fair division is whether a balanced EF[1,1] allocation always exists for any number of agents with arbitrary heterogeneous combinatorial valuations. We prove that it always exists for any number of agents with arbitrary identical valuations and for a prime-power number of agents with arbitrary heterogeneous valuations. For the case when the number of items is a multiple of the number of agents, another compelling fairness notion is swap-envy-freeness: envy between any two agents can be eliminated by exchanging one item between their bundles. We show that balanced swap-envy-free allocations need not exist for arbitrary valuations. For each common bundle size, we determine the sharp swap threshold that guarantees existence for every number of agents.

</details>

### [Beyond Maximum Entropy in Stationary Online Matching](https://arxiv.org/abs/2612.28287)
*Hao Ru, Haofan Cao, Dikai Zhang et al.* · `cs.GT` · arXiv:2612.28287v1 · relevance 0.06

- **In one sentence**: The paper designs stationary online matching algorithms, which use one fixed random distribution over matchings regardless of arrival order, achieving a 0.3718 acceptance guarantee on general graphs and proving a conjectured 0.3660 bound for the maximum-entropy method, with a matching upper bound of 0.3742 for simple graphs.
- **In plain words**: The paper studies how to pick pairings (matchings) between items that show up one at a time, when the choice must follow a fixed random rule that does not depend on the order things arrive. Each possible pairing is a link that is "active" with some known chance, and the algorithm must accept each active link with at least a certain probability. The authors report an algorithm that guarantees at least 0.3718 acceptance on general graphs, prove a previously conjectured 0.3660 guarantee for a maximum-entropy method, and show that no such fixed-rule method can guarantee more than 0.3742 even on simple graphs.
- **Why it matters**: Online matching under uncertainty underlies practical problems such as assigning ads, donors, or jobs as they arrive, where a stable rule is valuable. The text shows the specific bounds and their tightness, but I cannot judge from the summary how these numbers would transfer to real applications.
- **Background needed**: - Matching: a set of edges (links between pairs of vertices) where no vertex is used twice.
- Online arrival: vertices arrive one at a time and must be matched or rejected immediately.
- Stationary algorithm: the random choice of matching follows one fixed distribution, so arrival order does not change it.
- Activation probability: the chance an edge is available, with probabilities at each vertex summing to at most one.
- Approximation ratio: the guaranteed fraction of the best possible outcome; here, the chance an active edge is accepted.
- Maximum entropy: choosing the most spread-out (least biased) distribution consistent with given constraints.
- General vs. bipartite graphs: bipartite graphs split vertices into two sides with edges only across; general graphs have no such split. · level: research-level

<details><summary>Original abstract</summary>

A stationary online matching algorithm produces the same distribution over matchings in every arrival order. Edges are active independently, with activation probabilities summing to at most one at each vertex. We give the first known stationary algorithm for general graphs that accepts each edge with probability at least 0.3718 given that it is active. On bipartite graphs, maximizing entropy with edge marginals proportional to activation probabilities is optimal. We prove the conjecture of Aminian, Niazadeh, and Nuti that this method guarantees $(\sqrt{3}-1)/2\approx0.3660$ on general graphs. The key is a sharp lower bound on the probability that two vertices are both free. Each matching has probability proportional to the product of its edge weights. A four-cycle with rarely active diagonals shows that no reweighting can do better. Our algorithm randomly chooses between two such distributions before the first arrival. On the four-cycle, one favors the sides and the other the diagonals. In general, the first targets a higher acceptance rate on every edge. We show that competition for common neighbors limits the shortfalls, so the second can cover them all. The algorithm runs in expected polynomial time for rational inputs. Even on simple graphs, no stationary algorithm can guarantee 0.3742.

</details>

## Mathematical finance

### [Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators](https://arxiv.org/abs/2612.28139)
*Liexin Cheng, Xue Cheng, Shuaiqiang Liu* · `q-fin.CP` · arXiv:2612.28139v1 · relevance 0.11

- **In one sentence**: The paper calibrates local rough-volatility option-pricing models to European option prices by casting the problem as a lifted semimartingale optimal-transport problem whose dual Hamilton-Jacobi-Bellman solutions are learned offline by a physics-informed DeepONet.
- **In plain words**: Banks and traders price options using mathematical models of how a stock's volatility (how much its price jumps around) changes over time. This paper tries to tune such a model so it reproduces the option prices quoted in the market, and to do this fast enough to redo whenever quotes move. The authors turn the tuning into a transport-style optimisation, learn its solutions with a neural network, and then test the recovered models on prices generated by the models themselves.
- **Why it matters**: Re-calibrating pricing models quickly as market quotes change is a practical bottleneck in quantitative finance, so a reusable learned pricing map could matter if it holds up. The text only reports tests on model-generated quotes and simulations, so how it performs on real market data is not shown here.
- **Background needed**: - Option: a contract whose payoff depends on a stock's future price; European options can be exercised only at expiry.
- Volatility: the size of a stock's price fluctuations; a local stochastic volatility model lets it depend on both time and the current price and on randomness.
- Rough volatility: a model where volatility is very irregular at small time scales, fitted to market data in recent years.
- Calibration: adjusting model parameters or functions so model prices match observed market prices.
- Optimal transport: a way of finding the cheapest way to move one distribution into another; here it is applied to make model dynamics match prices at minimal cost.
- Hamilton-Jacobi-Bellman equation: a partial differential equation that characterises optimal control problems.
- Neural operator (DeepONet): a neural network that learns a mapping between functions, here from market-quote inputs to solutions.
- Physics-informed: the network is trained partly to satisfy the governing equation itself. · level: research-level

<details><summary>Original abstract</summary>

We develop a method for repeatedly calibrating local stochastic volatility models to European option prices using rough Heston as a reference model. A finite-factor Markovian approximation of the rough variance dynamics leads to a semimartingale optimal transport problem with option prices as equality constraints and deviations from the reference characteristics as a cost. We derive the dual Hamilton-Jacobi-Bellman equation and an explicit feedback formula for the optimal spot variance. A physics-informed DeepONet learns the family of dual solutions offline. Differentiating the learned operator with respect to the dual variables gives a pricing map that can be reused as quotes change. We test the method on model-generated quotes for local Heston and three- and five-factor local lifted Heston models. Independent simulations of the recovered models indicate good agreement with target option prices across a range of parameter regimes.

</details>

### [Option Pricing under P\'olya Urn Type Processes](https://arxiv.org/abs/2612.28464)
*Jir\^o Akahori, Yu Chiba, Y\^uki Semba et al.* · `q-fin.PR` · arXiv:2612.28464v1 · relevance 0.10

- **In one sentence**: The paper builds a state-dependent binomial option-pricing model in which stock-price transitions follow a generalized Pólya urn scheme, shows via Hausdorff's moment problem that this structure is equivalent to Bayesian predictive probabilities built from two mixing measures, and derives closed-form prices, a continuous-time limit with a generalized Black-Scholes formula, and convergence results for path-dependent options.
- **In plain words**: The paper asks how to price options when the market's underlying drift is unknown and the market learns about it over time. The authors model the stock's up-and-down moves as a learning process (a Pólya urn, where each observed outcome changes the odds of the next) and show that the pricing probabilities match Bayesian predictions built from two probability distributions. They then derive closed-form prices and a continuous-time version that generalizes the Black-Scholes formula.
- **Why it matters**: It connects option pricing to Bayesian learning and to the classical Rubinstein implied binomial trees and Widder's characterization of positive harmonic functions, offering a way to fit implied volatility smiles at a single maturity. Its practical value and how well the results hold beyond the stated setting are not assessed in the text.
- **Background needed**: - Binomial tree model: the stock price moves up or down by fixed factors at each step; risk-neutral probabilities make the discounted price a fair-game martingale.
- Pólya urn: a random process where drawing a ball and returning it with extra balls of the same colour makes past outcomes influence future ones.
- Bayesian predictive probability: the probability of the next outcome given observed data, averaging over an unknown parameter with a prior.
- de Finetti mixture: a sequence that is exchangeable (order does not matter) can be written as a mixture of independent draws given a hidden parameter.
- Hausdorff moment problem: conditions under which a sequence is the set of moments of a probability measure on [0,1].
- Implied volatility smile: the pattern of option-implied volatility across strike prices; Rubinstein's implied trees are binomial trees fitted to market prices.
- Local volatility and Skorokhod space: volatility depending on price and time; a space of paths used to prove convergence of whole price paths. · level: research-level

<details><summary>Original abstract</summary>

We study a state-dependent binomial model that internalizes parameter uncertainty and Bayesian learning, assuming risk-neutral transition probabilities of the stock price follow a generalized P\'olya urn scheme. Reducing the recombination and exchangeability conditions to Hausdorff's moment problem, we prove these hold if and only if the risk-neutral probabilities and up-factors are ratios of moments of two probability measures on $[0,1]$. Consequently, transition probabilities coincide with Bayesian predictive probabilities, and the normalized stock price is the likelihood ratio between two de Finetti mixtures. This structure yields closed-form pricing, separates prices of path-dependent claims into a model-free lattice-path count and moments of the mixing measures, and characterizes the trees as Rubinstein's implied binomial trees consistent across all maturities. In the continuous-time scaling limit, the latent variable of the urn becomes an unobservable drift of the driving Brownian motion, and European option prices converge to a generalized Black-Scholes formula involving two mixing measures. The limiting model is a complete local volatility model where volatility is the difference between posterior means of the unknown drift under two priors, the market price of risk is the difference under physical and risk-neutral priors, and the stock price is the risk-neutral expectation of an unobservable fundamental value. By Widder's theorem, this class is characterized via positive space-time harmonic functions, approximating any implied volatility smile at a single maturity, and containing Takaoka's Black-Scholes generalization as a special case. Finally, functional convergence in the Skorokhod space ensures the convergence of path-dependent option prices like Asian and barrier claims.

</details>

## Financial markets

### [Beyond Numerical Accuracy: Assessing the Temporal Resolution of LLM Recall in Government Bond Yields](https://arxiv.org/abs/2612.27852)
*Yuki Oda, Kiyoshi Izumi* · `cs.CL` · arXiv:2612.27852v1 · relevance 0.06

- **In one sentence**: The paper proposes the Resolution-Calibrated Recall Test (RCRT), which checks whether an LLM's recalled daily government bond yields track real day-to-day movements beyond what weekly, monthly, or annual reconstructions would explain, across four countries and eight models.
- **In plain words**: Researchers who test AI models on past financial data worry that the models may have memorized the outcomes, which would make backtests unreliable. Standard checks only ask whether the model's recalled numbers are close to the real ones, but for slow-moving series like bond yields a model can look accurate just by smoothing between weekly values. The authors introduce a test that strips out those smooth patterns and checks whether the remaining day-to-day variation in the model's answers matches the real series.
- **Why it matters**: The text reports that Claude Opus 4.5 had the same median error on U.S. and Japanese yields (1.0 basis point) yet very different day-level tracking (slope 0.65 for the U.S. versus about -0.03 for Japan), suggesting that a small average error can hide whether a model really knows short-term movements. This matters for anyone using LLMs in backtests, though the study covers only ten-year yields and a limited set of models.
- **Background needed**: - Look-ahead bias: using information from the future by accident, such as a model trained on data it is later asked to predict.
- Recall probe: asking a model to state past values and comparing them to real records.
- Government bond yield: the interest rate a government pays on its debt; ten-year yields are quoted in basis points (1 bp = 0.01 percentage point).
- Regression slope: how strongly one series moves with another; 1 means they move one-for-one, 0 means no link.
- Block bootstrap: a resampling method that builds confidence intervals while respecting time dependence in data.
- Open-weight vs. closed models: open models have publicly released parameters; closed models are accessed only through a service. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) used for forecasting and backtesting on historical financial data may already contain the outcomes, creating look-ahead bias. Recall probes assess this risk by querying a model for past values and scoring numerical error. For slowly moving series, however, a small error does not show that the answers track short-term movements, because interpolation between weekly values is already accurate. We propose the Resolution-Calibrated Recall Test (RCRT). From a single set of daily answers, RCRT removes the variation explained by specified annual, monthly, or weekly reconstructions from both the answers and the reference series, then estimates the regression slope of the answer residuals on the reference residuals with a block-bootstrap interval. We apply RCRT to ten-year government bond yields from four countries across eight models. Claude Opus 4.5 achieves the same median absolute error on U.S. and Japanese yields (1.0 bp), yet its residual slope beyond weekly reconstructions is 0.65 [0.46, 0.80] for the United States versus -0.03 [-0.11, 0.05] for Japan. For each of the three closed models, this slope is largest for U.S. yields, even relative to German and French yields with comparable variation beyond weekly reconstructions. The five open-weight models reach only coarser tiers or show no detection, and the U.S.-Japan contrast replicates on disjoint dates for the two closed models tested. Numerical accuracy alone can therefore conceal how finely a model's answers track a series; backtests relying on daily movements should test recall at that scale separately for each series and model.

</details>

### [Currency Arbitrage Optimization using Quantum Annealing, QAOA and Constraint Mapping](https://arxiv.org/abs/2502.15742)
*Sangram Deshpande, Elin Ranjan Das, Frank Mueller* · `q-fin.CP` · arXiv:2502.15742v1 · relevance 0.05

- **In one sentence**: The paper applies quantum annealing (D-Wave, via an NchooseK-based formulation) and gate-based QAOA (run in Qiskit 1.2 on an AerSimulator) to find profitable currency arbitrage cycles, framed as path-finding in a directed graph of exchange rates.
- **In plain words**: Currency arbitrage is a way of profiting from small mismatches between exchange rates, such as converting money through a chain of currencies and ending with more than you started with. This paper casts the search for such profitable chains as an optimization puzzle and tries to solve it with two kinds of quantum computing methods. The text describes running these methods in simulation and comparing how well they find the best trading routes.
- **Why it matters**: It is a concrete test of whether near-term quantum methods can handle a real finance optimization task, and the authors say they also note present limitations. The text does not give results, so its practical weight is hard to judge from this summary alone.
- **Background needed**: - Arbitrage: profiting from price differences for the same thing in different markets, with little or no risk.
- Exchange-rate graph: currencies as nodes and conversion rates as weighted, directed links; a profitable loop is one where the product of rates exceeds 1.
- Combinatorial optimization: choosing the best option from a huge number of combinations.
- Quantum annealing: a specialised quantum method that searches for low-cost solutions of a problem, run here on D-Wave hardware.
- QAOA (Quantum Approximate Optimization Algorithm): a gate-based quantum method with tunable settings that are tuned in simulation.
- Qiskit, AerSimulator, D-Wave Ocean: software toolkits for building and simulating these quantum programs.
- NchooseK: a way of writing constraints so they can be turned into a form a quantum annealer accepts. · level: research-level

<details><summary>Original abstract</summary>

Currency arbitrage capitalizes on price discrepancies in currency exchange rates between markets to produce profits with minimal risk. By employing a combinatorial optimization problem, one can ascertain optimal paths within directed graphs, thereby facilitating the efficient identification of profitable trading routes. This research investigates the methodologies of quantum annealing and gate-based quantum computing in relation to the currency arbitrage problem. In this study, we implement the Quantum Approximate Optimization Algorithm (QAOA) utilizing Qiskit version 1.2. In order to optimize the parameters of QAOA, we perform simulations utilizing the AerSimulator and carry out experiments in simulation. Furthermore, we present an NchooseK-based methodology utilizing D-Wave's Ocean suite. This methodology enables a comparison of the effectiveness of quantum techniques in identifying optimal arbitrage paths. The results of our study enhance the existing literature on the application of quantum computing in financial optimization challenges, emphasizing both the prospective benefits and the present limitations of these developing technologies in real-world scenarios.

</details>

## Signal processing

### [From Maxwell to Digital Twins: A Physics-Based Framework for Future AI-Native Wireless Communications](https://arxiv.org/abs/2612.27267)
*Qi Qu, Qiang Liu, Kengmin Lin et al.* · `eess.SP` · arXiv:2612.27267v1 · relevance 0.16

- **In one sentence**: The paper proposes a neural approach to building wireless digital twins that learns scene geometry, material properties and propagation behavior while respecting the PDE structure of Maxwell's equations.
- **In plain words**: The paper looks at how to build a computer model ("digital twin") of a place that accurately predicts how radio signals travel through it, such as through buildings, walls and objects. The authors say this needs more than the shape of the room: it also needs the electromagnetic properties of materials and how waves bounce and scatter. They report a deep-learning method that learns these underlying physical features from data while being guided by the physics.
- **Why it matters**: Accurate digital twins of radio environments could help future wireless networks plan and adapt to their surroundings, which is why the topic matters. The text claims high-quality reconstruction and generalization to changing environments, but it gives no specific results, benchmarks or comparisons, so the strength of these claims cannot be judged from this text alone.
- **Background needed**: - Digital twin: a virtual model of a real system that is kept in step with it.
- Maxwell's equations: the classical laws describing electric and magnetic fields and how they propagate as waves.
- PDE (partial differential equation): a mathematical equation describing how a quantity changes across space and time; Maxwell's equations are of this type.
- Propagation mechanisms: ways radio waves travel, such as reflection, scattering and diffraction.
- Physics-guided neural network: a machine-learning model whose training is constrained or informed by known physical laws, rather than learning purely from data.
- AI-native wireless: future cellular or wireless networks designed with AI built into their core operation. · level: research-level

<details><summary>Original abstract</summary>

Wireless digital twins are emerging as a critical technology for next-generation communications. Constructing these twins is challenging because it requires modeling not only environmental geometry, but also complex electromagnetic (EM) properties and interactions. Rooted in classical EM theory, our study shows that accurate wireless digital twin construction depends on properly representing and learning essential intrinsic scene parameters - geometry, material properties, and propagation mechanisms - embedded in the PDE structure of Maxwell's equations. We propose a neural methodology that leverages deep learning to learn the underlying physics directly from data, achieving high-quality reconstruction and robust generalization across changing environments. Most importantly, we demonstrate that neural models can be guided by physical laws while remaining data-driven, revealing a strong and actionable connection between physics and AI for future AI-native wireless communications that more faithfully sense, understand, and interact with the physical world.

</details>

### [Spatially Generalizable 3D Human Pose Estimation Using Distributed Streamlined mmWave Radars](https://arxiv.org/abs/2612.28641)
*Qian Li, Lihao Wang, Bo Liang et al.* · `cs.CV` · arXiv:2612.28641v1 · relevance 0.16

- **In one sentence**: A synchronized multi-radar and multi-camera capture setup (mmSpaceRig) and benchmark (mmSpace) are used to test mmGeoFuse, a geometry-aware fusion method that estimates 3D human poses from several low-cost 1T3R mmWave radar point clouds.
- **In plain words**: This paper looks at whether radar sensors that use radio waves can track the 3D pose of a human body, such as joint positions, in a way that still works when the person stands somewhere else, faces a different direction, or when the radars are arranged differently. The authors built a rig with six low-cost radars, one higher-end radar, and five cameras, and recorded a large dataset of synchronized frames. Their method combines the estimates from several cheap radars using the known positions of the sensors, and the authors report that this beat a higher-end single-radar baseline on unseen positions and orientations.
- **Why it matters**: Radar pose sensing is privacy-friendly and works in poor lighting, so cheaper hardware that generalizes to new setups could make it more practical. The results are reported only on the authors' own benchmark, so their size of improvement should be read as specific to this setup rather than as a general settled result.
- **Background needed**: - mmWave radar: short-wavelength radio sensing, used here instead of cameras; it preserves privacy and is not affected by lighting.
- Point cloud: a set of 3D points the radar returns from reflections off the body.
- 3D human pose estimation: predicting the 3D positions of body joints over time.
- MPJPE (mean per-joint position error): the average distance between predicted and true joint positions, lower is better.
- 1T3R / 3T4R: radar antenna configurations (transmit by receive channels); 3T4R is the higher-resolution hardware here.
- Multi-view fusion: combining estimates from several sensors placed at known positions.
- Generalization: performance on conditions not seen in training, such as new positions, orientations, or sensor layouts. · level: research-level

<details><summary>Original abstract</summary>

Millimeter-wave (mmWave) radar offers privacy advantages and robustness to lighting variations for 3D human pose estimation. However, limited spatial generalization and the cost of high-resolution radar hardware hinder its widespread application. To address these challenges, we introduce mmSpaceRig, a synchronized capture system comprising six low-cost 1T3R radars, one 3T4R radar, and five cameras. Using this system, we construct mmSpace, a benchmark containing 619K temporally aligned frames across six human positions, six orientations, and four radar layouts. We further propose mmGeoFuse, a geometry-aware multi-view framework for 3D human pose estimation from 1T3R radar point clouds. Specifically, mmGeoFuse estimates pelvis locations and body poses in each radar's local coordinate system, aligns per-view predictions using known sensor geometry, and refines bone orientations using complementary views and temporal information. Compared with the best-performing 3T4R radar baseline, our six-1T3R configuration reduces absolute MPJPE by 87.6% on unseen positions and 47.7% on unseen orientations. Ablation studies identify explicit geometric fusion as a key contributor to generalization across unseen radar layouts. Moreover, a configuration using only four 1T3R radars matches or outperforms the 3T4R baseline on the evaluated position and orientation tests.

</details>

## Audio and speech

### [Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models](https://arxiv.org/abs/2612.28142)
*Liang Cao, Xize Cheng, Dongjie Fu et al.* · `cs.SD` · arXiv:2612.28142v1 · relevance 0.08

- **In one sentence**: Audio-NSP fine-tunes pre-trained large audio-language models with blockwise attention so they predict several audio or text tokens per step, using a modality-aware dynamic truncation rule to balance speed against output quality.
- **In plain words**: Audio language models generate their answers one small piece at a time, which is slow when the audio being processed is long. This paper proposes a way to make them produce several pieces at once by changing only how the training data is arranged, without changing the model's design. The authors also found that audio pieces are much less predictable than text, so they use looser acceptance rules for audio and stricter ones for text.
- **Why it matters**: Faster decoding for speech and audio models matters for real-time use, and the idea of changing training data rather than architecture could make it easier to adopt. The text reports speedups of up to 3.42x and better quality than multi-token prediction baselines, but these are the authors' own experimental claims and the abstract gives no detail on the test setup or how broadly the gains hold.
- **Background needed**: - Autoregressive decoding: the model produces one token at a time, each depending on the previous ones, which is slow for long outputs.
- Tokens: small units (pieces of text or chunks of audio) that models read and write.
- Multi-token prediction: predicting several future tokens in one step to speed generation.
- Supervised fine-tuning: further training a pre-trained model on labeled examples.
- Blockwise attention: a masking pattern that controls which tokens can look at which others, so several tokens can be predicted together.
- Entropy: a measure of how unpredictable something is; audio tokens are far less predictable than text.
- Speedup and fidelity: speedup is how much faster generation runs; fidelity is how closely the output matches the expected result. · level: research-level

<details><summary>Original abstract</summary>

Large Audio-Language Models (LALMs) suffer from high latency due to the autoregressive decoding of long audio sequences. We propose Audio-NSP (Next Sequence Prediction), a framework that activates semi-autoregressive parallel generation in pre-trained LALMs solely through data-centric Supervised Fine-Tuning. By restructuring training sequences with blockwise attention, Audio-NSP enables simultaneous multi-token prediction without architectural modifications. Crucially, applying this to audio reveals a decoding dilemma caused by the entropy gap between deterministic text and highly variable audio tokens. To resolve this, we introduce a modality-aware dynamic truncation strategy. It applies strict thresholds for text and lenient thresholds for audio, preventing degeneration into single-step decoding while preserving fidelity. Experiments show Audio-NSP achieves speedups of up to 3.42x while significantly outperforming Multi-Token Prediction baselines in quality preservation.

</details>

### [Improving Model Expressivity and Speaker Matching in Low-Latency Voice Conversion](https://arxiv.org/abs/2612.28111)
*Anders R. Bargum, Simon Lajboschitz, Stefania Serafin et al.* · `cs.SD` · arXiv:2612.28111v1 · relevance 0.06

- **In one sentence**: A low-latency, causal real-time voice conversion framework that adds prosody through an excitation signal, fuses complementary information into global speaker embeddings, and uses encoder-specific information perturbation to improve zero-shot speaker matching.
- **In plain words**: This paper is about making software that changes one person's voice into another's in real time, such as during a live call, using only a short sample of the target voice. The authors say existing fast systems often sound too unlike the target speaker, and they add extra pieces of information about pitch-like rhythm and speaker identity, plus a training trick that keeps the parts of the model from mixing up what they encode. They report better speaker-matching scores than the state-of-the-art real-time systems they compare against.</plain>
<parameter name="why">Real-time voice conversion matters for accessibility, dubbing, and privacy-related uses, where delay and sounding like the intended speaker both count. The text does not give the size of the gains or the test details, so the scale of the improvement cannot be judged from this summary alone.</why>
<parameter name="background">- Voice conversion: changing the speaker identity of speech while keeping the words and prosody (rhythm, intonation, pitch pattern).
- Zero-shot: the system must handle a target speaker it was not trained on, given only a short reference clip.
- Latency and causal inference: the system can only use past and current audio, not future audio, so output can be produced with little delay.
- Speaker embedding: a compact numerical vector summarizing a speaker's voice identity.
- Disentanglement: separating speaker identity from content and prosody so each can be controlled independently.
- Excitation signal: in speech modeling, the source signal (like vocal-fold vibration) that drives the vocal tract filter; here it is used to carry prosody back in.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Real-time voice conversion systems struggle to achieve high speaker similarity in zero-shot scenarios, especially under lightweight computational constraints. This challenge stems from a lack of model expressivity and the difficulty of capturing comprehensive speaker-relevant information within the strict la- tency requirements. We propose a real-time voice conversion framework that addresses this limitation by adding lost prosody explicitly through an excitation signal and by fusing comple- mentary information into the conventional global speaker em- beddings. To ensure robust feature disentanglement, we fur- thermore employ an encoder-specific information perturbation strategy during training. Our approach maintains causal infer- ence requirements and preserves prosodic and linguistic con- tent while operating under low-latency constraints. Experimen- tal evaluations demonstrate improvements in speaker-matching metrics over state-of-the-art real-time baselines.

</details>

## Control systems

### [Differential-Inclusion-Robust Control Barrier Functions for Safe Control with On-the-Fly Learning](https://arxiv.org/abs/2612.28358)
*Ali Mesbah, Christos K. Verginis* · `eess.SY` · arXiv:2612.28358v1 · relevance 0.20

- **In one sentence**: The paper proposes differential-inclusion-robust control barrier functions (DIR-CBFs) that certify safety of control-affine systems with unknown but Lipschitz-bounded drift and input vector fields, learning the dynamics on the fly from difference quotients rather than state-derivative measurements.
- **In plain words**: The paper studies how to keep a machine, such as a vehicle, inside a safe region when its exact behavior is not fully known and must be learned while it runs. The authors build a safety rule that must hold for every behavior consistent with the bounds learned so far, and that rule is turned into a filter that corrects a nominal controller's commands. In simulations of a planar vehicle and a unicycle in an unknown flow field, the filter gave safety from the start when side information was available, and otherwise learned safety along the trajectory.
- **Why it matters**: Safety guarantees for systems that learn as they operate are a practical concern for robotics and autonomous vehicles, where you cannot pre-collect data for every situation. The main claimed advance is using difference quotients, whose error is bounded by assumed Lipschitz constants alone, so guarantees still hold when inputs are discontinuous; how far this extends beyond the simulated examples is not shown in the text.
- **Background needed**: - Control-affine system: dynamics are a drift term plus inputs multiplied by fixed directions, with the control signal scaling each input.
- Control barrier function (CBF): a function whose sign marks the boundary of a safe set; a condition on its rate of change keeps the system inside.
- Safety filter: a layer that minimally modifies a nominal controller's command, typically by solving a quadratic program (a small optimization problem) at each time step.
- Differential inclusion: describing unknown dynamics by an interval of possible values instead of one known function.
- Lipschitz constant: a bound on how fast a function can change; used here as the only assumed knowledge of the unknown dynamics.
- Forward invariance: once inside the safe set, the system stays there.
- Difference quotient: an estimate of a derivative from two nearby measured states over time, used in place of direct derivative measurements. · level: research-level

<details><summary>Original abstract</summary>

Operating a system safely requires knowing its dynamics, yet learning its dynamics requires operating it. We consider the safety of nonlinear control-affine systems whose drift and input vector fields are unknown except for local bounds on their Lipschitz constants, with information gathered only along the current trajectory, i.e., on the fly. We introduce differential-inclusion-robust control barrier functions (DIR-CBFs), which impose the barrier condition for every vector field in an interval-valued differential inclusion. As a safety filter for a nominal controller, a DIR-CBF yields a quadratic program that relies on each input only while the inclusion fixes the sign of its effect on the barrier, and that admits an explicit solution when the inputs are weighted independently. The inclusion is learned by an existing interval-arithmetic algorithm and is guaranteed to contain the true dynamics. Since the inclusion can only shrink as data accumulate, a DIR-CBF remains a DIR-CBF for every later inclusion, and controllers recomputed on the fly render the safe set forward invariant. In contrast to related works, which use this algorithm with state derivative measurements, we instead use difference quotients whose error is bounded by the assumed Lipschitz constants alone, so that the guarantees hold under discontinuous inputs. Simulations of a planar vehicle with misaligned actuation and of a unicycle in an unknown flow field show certification from the outset when side information on the input vector fields is available, and along the trajectory otherwise.

</details>

### [Probabilistic Estimation of Vehicle Speed for Autonomous Vehicles using Deep Kernel Learning](https://arxiv.org/abs/2612.28453)
*Esa Apriaskar, Xingyu Liu, Amornyos Horprasert et al.* · `cs.LG` · arXiv:2612.28453v1 · relevance 0.19

- **In one sentence**: The paper applies Deep Kernel Learning, a Gaussian process model whose input features are first transformed by a deep neural network, to estimate the speed of vehicles in a simulated ring-road traffic scenario with one autonomous vehicle among human-driven cars.
- **In plain words**: Self-driving cars need to know how fast nearby vehicles are moving, but sensors cannot always measure this directly and accurately. This paper tries to estimate those speeds from other data available in a traffic simulation that could also be obtained on real roads. The authors tested the method in a simulated circular road with one autonomous car and several human-driven cars.
- **Why it matters**: Better estimates of other vehicles' speeds can make autonomous driving safer and more reliable, since the car must act on uncertain information. The reported gains in error (64.58% and 50% lower RMSE for 525 and 3000 training samples) come from a simulation study, so how they carry over to real roads is not shown in the text.
- **Background needed**: - Autonomous vehicles (AVs): cars that sense and drive with little or no human input.
- Human-driven vehicles (HDVs): ordinary cars in the same traffic.
- Perception and uncertainty: a car's sensing system estimates the world, and those estimates are never perfectly certain.
- Gaussian process regression: a statistical method that predicts a value and also gives a measure of confidence in that prediction, without assuming a fixed formula.
- Deep neural network: a layered machine-learning model that learns useful patterns from data.
- Deep Kernel Learning: combines the two above, using a neural network to reshape the input before the Gaussian process makes its prediction.
- RMSE (root mean square error): a standard measure of average prediction error; lower is better.
- Ring-shaped traffic simulation: a common virtual test setup where cars drive in a loop, used to study traffic behaviour. · level: intermediate

<details><summary>Original abstract</summary>

Perception systems of autonomous vehicles (AVs) play a crucial role in achieving different levels of autonomy and interpreting information from complex traffic environments. The inherent uncertainties are a persistent factor. While some environmental features can be directly measured by certain sensors, measuring accurately the velocity of moving vehicles presents a substantial challenge. To this end, this paper demonstrates the utilisation of a powerful non-parametric method, Gaussian process regression, in combination with a method that leverages deep neural networks, known as Deep Kernel Learning (DKL), to estimate the vehicle speed using other existing data in the simulation that are considered feasible in real-world scenarios. The methodology is experimentally evaluated in a single ring-shaped traffic simulation where an autonomous vehicle (AV) drives together with human-driven vehicles (HDVs). The study reveals that the approach significantly enhances the accuracy and confidence of speed estimation with 64.58% and 50% improvements in the root mean square error (RMSE) for 525 and 3000 training data, respectively. It outperforms the conventional Gaussian processes, which suffer from a large dataset.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 48 | 48 | 2 |
| Differential geometry | 60 | 60 | 2 |
| Partial differential equations | 90 | 90 | 2 |
| Harmonic analysis | 41 | 41 | 2 |
| Complex analysis | 23 | 23 | 2 |
| Operator algebras and spectral theory | 16 | 16 | 2 |
| Algebra | 50 | 50 | 2 |
| Representation theory | 35 | 35 | 2 |
| Number theory | 60 | 60 | 2 |
| Algebraic geometry | 40 | 40 | 2 |
| Topology | 23 | 23 | 2 |
| Dynamical systems | 43 | 43 | 2 |
| Combinatorics | 116 | 116 | 2 |
| Numerical analysis | 33 | 33 | 2 |
| Logic and foundations | 10 | 10 | 2 |
| Mathematical physics | 56 | 56 | 2 |
| Optimization and control | 35 | 35 | 2 |
| Statistics theory | 24 | 24 | 2 |
| Statistical methods and applications | 50 | 50 | 2 |
| AI industry news | 59 | 53 | 5 |
| Model architectures and training | 94 | 94 | 2 |
| Machine learning theory | 13 | 13 | 2 |
| Large language models | 89 | 89 | 2 |
| Computer vision | 178 | 178 | 2 |
| Reinforcement learning | 41 | 41 | 2 |
| AI safety and alignment | 43 | 43 | 2 |
| Interpretability | 11 | 11 | 2 |
| AI for mathematics | 9 | 9 | 2 |
| Robotics and embodied AI | 107 | 107 | 2 |
| Security and cryptography | 57 | 57 | 2 |
| Algorithms and complexity | 40 | 40 | 2 |
| Programming languages and formal methods | 35 | 35 | 2 |
| Systems and networking | 51 | 51 | 2 |
| Human-computer interaction | 34 | 34 | 2 |
| Information theory | 49 | 49 | 2 |
| High-energy theory and gravity | 138 | 138 | 2 |
| Statistical physics | 49 | 49 | 2 |
| Condensed matter | 71 | 71 | 2 |
| Particle physics | 81 | 81 | 2 |
| Nuclear physics | 12 | 12 | 2 |
| Quantum information and computing | 144 | 144 | 2 |
| Optics and atomic physics | 39 | 39 | 2 |
| Fluids and plasma | 30 | 30 | 2 |
| Biological physics | 8 | 8 | 2 |
| Climate, atmosphere and Earth | 15 | 15 | 2 |
| Cosmology | 33 | 33 | 2 |
| Galaxies | 53 | 53 | 2 |
| Exoplanets and planetary science | 21 | 21 | 2 |
| High-energy astrophysics | 36 | 36 | 2 |
| Stars and the Sun | 30 | 30 | 2 |
| Chemical physics | 21 | 21 | 2 |
| Materials science | 52 | 52 | 2 |
| Soft matter and polymers | 12 | 12 | 2 |
| AI for chemistry and materials | 21 | 21 | 2 |
| Biochemistry | 52 | 46 | 2 |
| Pharmacology and drug discovery | 12 | 9 | 1 |
| Computational and systems biology | 213 | 208 | 2 |
| Neuroscience | 223 | 218 | 2 |
| Genetics and genomics | 65 | 60 | 2 |
| Cell and molecular biology | 151 | 145 | 2 |
| Immunology and microbiology | 168 | 162 | 2 |
| Cancer biology | 55 | 49 | 2 |
| Ecology and evolution | 95 | 90 | 2 |
| Plant biology | 28 | 23 | 2 |
| Bioengineering and synthetic biology | 70 | 65 | 2 |
| Mathematical biology (arXiv) | 13 | 13 | 2 |
| Epidemiology | 21 | 17 | 2 |
| Infectious diseases | 9 | 5 | 2 |
| Public and global health | 20 | 16 | 2 |
| Psychiatry and neurology | 49 | 45 | 2 |
| Oncology | 15 | 11 | 2 |
| Health informatics and medical AI | 26 | 22 | 2 |
| Econometrics and applied economics | 20 | 20 | 2 |
| Economic theory | 7 | 7 | 2 |
| Game theory and algorithmic economics | 10 | 10 | 2 |
| Mathematical finance | 7 | 7 | 2 |
| Financial markets | 10 | 10 | 2 |
| Signal processing | 24 | 24 | 2 |
| Audio and speech | 12 | 12 | 2 |
| Control systems | 35 | 35 | 2 |

<!-- {% endraw %} -->
