# Research digest · 2026-12-18
<!-- {% raw %} -->

New papers posted from about 2026-12-17 to 2026-12-18 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Bootstrapping methods for GRN inference](https://www.biorxiv.org/content/10.64898/2026.12.17.774853v1)** (Computational and systems biology): This chapter is about working out which genes control which other genes from measurement data, which is noisy and often unreliable. The authors describe a family of methods that repeatedly resample the data across conditions and perturbations, so that each predicted link gets a stability score and weak or spurious links can be filtered out. They also show how to benchmark these methods using a software package called pyGS.
- **[Mixing-Agnostic Estimation of Markov Chains](https://arxiv.org/abs/2612.27428)** (Probability): The paper studies how much recorded history you need to learn the rules of a random process that moves between a finite set of states, such as a weather or web-browsing model, when you only get to observe one long sequence of steps. It finds that the required length grows roughly in proportion to how many unknown transition probabilities there are. The authors also give a practical estimation method that works without knowing how quickly the process settles down or how it mixes.
- **[MQTools: A Python module for 3d $\mathcal{N}=4$ Superconformal Field Theories](https://arxiv.org/abs/2612.27352)** (Mathematical physics): This paper presents a software package for physicists who study a family of idealized three-dimensional quantum field theories built from "quivers," which are diagrams describing how groups of particles are linked. The package lets a user set up these theories, sort them into classes, and compute counting functions (Hilbert series) that encode the structure of their Higgs and Coulomb branches, which are geometric spaces of possible vacuum states. It also includes tools for the symmetries of these theories.

## Probability

### [Mixing-Agnostic Estimation of Markov Chains](https://arxiv.org/abs/2612.27428)
*Elia Bensimon, Aryeh Kontorovich, Geoffrey Wolfer* · `math.ST` · arXiv:2612.27428v1 · relevance 0.30

- **In one sentence**: The paper shows that estimating a finite-state Markov chain from one trajectory under the order-1/2 Rényi divergence rate needs a trajectory length that scales linearly in the number of transition parameters (up to log factors), and gives an efficient estimator that does not need mixing-time, hitting-time, or spectral-gap assumptions.
- **In plain words**: The paper studies how much recorded history you need to learn the rules of a random process that moves between a finite set of states, such as a weather or web-browsing model, when you only get to observe one long sequence of steps. It finds that the required length grows roughly in proportion to how many unknown transition probabilities there are. The authors also give a practical estimation method that works without knowing how quickly the process settles down or how it mixes.
- **Why it matters**: Most results on learning from a single trajectory need assumptions about how fast the chain mixes, which are hard to check in practice; removing that requirement is the main point of interest. The text does not say how this compares with prior bounds or what practical settings it would affect, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Markov chain: a process where the next state depends only on the current state, governed by transition probabilities.
- Single trajectory: learning from one long run of the process rather than many independent runs.
- Minimax rate: the best worst-case sample size any method can achieve for a given accuracy and confidence.
- Rényi divergence: a measure of how different two probability distributions are; order 1/2 is a specific variant.
- Mixing time, hitting times, spectral gap: standard measures of how quickly a chain forgets its starting point and explores its states; the paper avoids needing bounds on these.
- Logarithmic factors: slowly growing terms ignored in the scaling statement. · level: research-level

<details><summary>Original abstract</summary>

We study the estimation of a finite-state Markov chain from a single trajectory under the R\'enyi divergence rate of order $1/2$. We discover that at fixed accuracy and confidence, the minimax trajectory length scales linearly in the number of transition parameters, up to logarithmic factors. In particular, we construct an efficiently computable estimator that achieves the upper bound without requiring any control of the unknown chain's mixing time, hitting times, or spectral gap.

</details>

### [Replica approach to top-eigenvalue large deviations: localization transition in diluted Gaussian Wigner matrices](https://arxiv.org/abs/2612.28397)
*Davide Venturelli, Pierre Le Doussal, Gr\'egory Schehr et al.* · `cond-mat.stat-mech` · arXiv:2612.28397v1 · relevance 0.11

- **In one sentence**: Using a replica-method calculation, the paper gives an explicit parametric rate function for the upper large deviations of the top eigenvalue of diluted Gaussian Wigner matrices, showing a localization transition at a threshold x_c(p) and matching stationarity conditions of a recent rigorous variational formula for sub-Gaussian matrices.</one_liner>
<parameter name="plain">The paper studies how unlikely it is for the largest eigenvalue of a large random symmetric matrix to be pushed unusually high. The matrices are "diluted": each entry is kept with some probability p and otherwise set to zero, with p = 1 giving the standard GOE case. The authors find that below a critical value the rate function matches the GOE one, while above it a different branch appears in which the top eigenvector concentrates on a single component.
- **Why it matters**: It identifies a sharp transition in how a large random system behaves in a rare event, where the eigenvector goes from spread out to concentrated, and the abstract reports that the replica equations agree with a recent rigorous variational formula. The text does not say how far the results extend beyond this model, so the wider significance is uncertain.
- **Background needed**: - Wigner matrix: a large random symmetric matrix whose entries are independent random numbers.
- Eigenvalue and eigenvector: an eigenvalue is a characteristic "stretch factor" of the matrix; its eigenvector is the direction it acts on.
- Large deviation and rate function: the probability of a rare outcome decays like exp(-N I(x)) for matrix size N; I(x) is the rate function, measuring how costly the outcome is.
- GOE (Gaussian Orthogonal Ensemble): the standard random symmetric matrix model with Gaussian entries, used as the baseline.
- Dilution parameter p: the fraction of entries kept; p = 1 means no dilution.
- Replica method: a non-rigorous statistical-physics technique for computing averages over random systems.
- Localization: the eigenvector puts a finite share of its norm on one coordinate, rather than spreading it out.
- Convexity and phase transition: a non-convex rate function with a slope jump signals a sharp change in behavior. · level: research-level

<details><summary>Original abstract</summary>

We study the right large deviations of the largest eigenvalue $\lambda_{\max}$ of $N \times N$ Wigner matrices with diluted Gaussian entries, with a fixed dilution parameter $0<p\leq 1$. The case $p=1$ corresponds to the classical Gaussian Orthogonal Ensemble (GOE). Using a functional version of the replica method, we obtain an explicit (parametric) expression for the rate function $I(x)$, defined by $\mathrm{Prob}(\lambda_{\max}\simeq x)\asymp \mathrm{e}^{-NI(x)}$. For any $0<p<1$, we find that $I(x)$ coincides with the GOE rate function for $x<x_c(p)$, while a different branch emerges for $x>x_c(p)$. In the former regime, the eigenvector associated with $\lambda_{\max}$ is delocalized, while in the latter a single component carries a finite fraction of its norm. This fraction jumps discontinuously from zero to a finite value at $x=x_c(p)$, where the rate function exhibits a discontinuity in its slope and becomes non-convex. We compute the transition point as well as the jump of the localized weight as a function of $p$. We also study in detail the limits $p\to 0$ and $p\to 1$, where we obtain nontrivial scaling functions. Finally, we show that, for this model, our replica-symmetric saddle-point equations coincide with the stationarity conditions of the rigorous variational formula recently obtained by Cook, Ducatez and Guionnet for sub-Gaussian random matrices, which we thus solve explicitly.

</details>

## Differential geometry

### [Bi-Lipschitz heat coordinates and $L^1$-curvature estimates for Ricci flows](https://arxiv.org/abs/2612.28094)
*Yu Li* · `math.DG` · arXiv:2612.28094v1 · relevance 0.32

- **In one sentence**: The paper constructs local bi-Lipschitz heat coordinates with arbitrarily small distortion on generalized cylindrical singular strata of noncollapsed Ricci flow limit spaces, and uses them to prove a uniform L^1 curvature bound on time slices of closed Ricci flows.
- **In plain words**: The paper studies smooth evolving shapes (Ricci flows) and the limit spaces they can degenerate into. It builds special coordinate systems, based on how heat spreads over the shape, that distort distances only slightly, even near the singular parts. The authors use these coordinates to show that the average amount of curvature stays under control across each time slice of a closed flow.
- **Why it matters**: Bounds on curvature are central to understanding how geometric flows behave and how their limits look, so an L^1 bound that holds uniformly in time is a useful tool. The text does not say how far the result extends beyond the setting described, so its wider impact is uncertain from the abstract alone.
- **Background needed**: - Ricci flow: a process that evolves a curved space over time, smoothing out its curvature, similar in spirit to heat spreading over a surface.
- Limit space: the shape a sequence of spaces converges to; "noncollapsed" means volume does not shrink to zero in the limit.
- Singular strata: the lower-dimensional sets where the limit space fails to look like a smooth manifold.
- Bi-Lipschitz map: a coordinate change that stretches or squeezes distances by at most a bounded factor in both directions; "arbitrarily small distortion" means that factor can be made close to 1.
- Heat coordinates: coordinates built from solutions of the heat equation on the space.
- L^1 curvature bound: a control on the total (integrated) size of curvature, rather than its maximum. · level: research-level

<details><summary>Original abstract</summary>

We construct local bi-Lipschitz heat coordinates with arbitrarily small distortion on generalized cylindrical singular strata of noncollapsed Ricci flow limit spaces. As an application, we prove a uniform $L^1$-curvature bound on the time slices for closed Ricci flows.

</details>

### [Exceptional Lie groups and the double soul conjecture](https://arxiv.org/abs/2612.28997)
*Jian Ge, Chao Qian, Zizhou Tang* · `math.GT` · arXiv:2612.28997v1 · relevance 0.20

- **In one sentence**: The paper shows that the exceptional Lie groups E7 and E8 do not admit a double disk bundle decomposition, which disproves Grove's double soul conjecture.
- **In plain words**: The paper concerns a geometry question about whether certain very symmetric shapes, the exceptional Lie groups E7 and E8, can be cut into two pieces that each look like a disk-shaped bundle glued along a common middle. The authors show that these two groups cannot be split this way, which rules out a conjecture by Karsten Grove that such a splitting would always be possible.
- **Why it matters**: A proposed general rule about how symmetric spaces with positive curvature are built is now shown to fail for two specific cases. Beyond that, the text does not say how wide the consequences are for the rest of the field.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations of space; exceptional ones (E6, E7, E8, F4, G2) are the rare ones outside the classical families.
- Positive sectional curvature: a condition on how a curved space bends, studied in differential geometry.
- Disk bundle: a space locally looking like a disk sitting over a base, like a thickened surface.
- Soul / double soul: a central lower-dimensional piece around which a manifold is built; the conjecture asks whether a space splits into two such pieces glued along a common boundary.
- Conjecture: an unproven claim believed to be true; disproving it means finding a counterexample. · level: research-level

<details><summary>Original abstract</summary>

We disprove Grove's double soul conjecture by showing that $E_7$ and $E_8$ admit no double disk bundle decomposition.

</details>

## Partial differential equations

### [Regularity and classification for a two-phase quasilinear Bernoulli free boundary problem](https://arxiv.org/abs/2612.28401)
*Bo Chen, Ruicen He, Yongfu Wang* · `math.AP` · arXiv:2612.28401v1 · relevance 0.23

- **In one sentence**: The paper proves C^{1,η} regularity of the free boundary for minimizers of a two-phase quasilinear Bernoulli problem, including a global classification of Lipschitz minimizers as two-plane solutions, extending Alt–Caffarelli–Friedman's two-phase theory to the quasilinear setting.
- **In plain words**: This is about a mathematical model in which a region is split into two phases separated by a boundary that must be found as part of the solution. The paper shows that, under the stated conditions, these boundaries are smooth enough to be locally graphs with a continuous tangent direction. The authors also show that the simplest possible global solutions are flat two-plane shapes.
- **Why it matters**: Regularity results like these tell us that the unknown interface behaves predictably rather than being arbitrarily rough, which matters for the analysis of free boundary models. The text does not indicate specific applications, so any wider connection is uncertain from this summary alone.
- **Background needed**: - Partial differential equations: equations relating a function to its rates of change in space; solutions describe physical quantities like temperature or potential.
- Free boundary problem: a problem where the domain itself is unknown and must be determined together with the solution.
- Two-phase problem: two regions (phases) meet along a common interface, here where the solution is zero versus nonzero.
- Bernoulli condition: a relation between the size of the solution's gradient on each side of the interface and fixed constants.
- Quasilinear: the highest-order terms depend on the solution and its gradient in a nonlinear but structured way.
- Regularity and C^{1,η}: how smooth the boundary is; C^{1,η} means it has a continuous tangent that varies in a Hölder-continuous way.
- Lipschitz: the function's slope is bounded.
- Flatness and improvement of flatness: measuring how close a boundary is to a straight line at small scales, and proving it becomes flatter at smaller scales.
- Alt–Caffarelli–Friedman: foundational earlier work on two-phase free boundary problems. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates the regularity of the two-phase quasilinear Bernoulli elliptic free boundary problem. We first prove a partial boundary Harnack inequality at two-phase free boundary points. It gives a uniform decay of the flatness at such points, and hence the $C^{1,\eta}$ regularity of the flat part of the free boundary. A dichotomy argument then yields the local Lipschitz regularity of minimizers, without any monotonicity formula. Using a quadratic improvement of flatness, we prove a global classification theorem: a globally Lipschitz minimizer in $\mathbb R^d$ with the origin as a two-phase point and a zero set of measure zero is a two-plane solution, with slopes bounded below by the corresponding Bernoulli constants and satisfying the same Bernoulli relation. Consequently, each phase boundary is a $C^{1,\eta}$ graph near any two-phase point where the zero phase has vanishing lower density. In particular, the interior two-phase free boundary is locally a $C^{1,\eta}$ hypersurface. This interior regularity result extends the work of Alt, Caffarelli and Friedman [Trans. Amer. Math. Soc., 282, 1984; Ann. Scuola Norm. Sup. Pisa Cl. Sci. (4), 11, 1984] to the two-phase quasilinear setting. The proofs combine linear and quadratic improvement of flatness, which give uniform flat decay at two-phase points, with a linear dichotomy and a nonlinear dichotomy.

</details>

### [A Sesquiharmonic Map Flow from Three-Dimensional Compact Manifolds](https://arxiv.org/abs/2612.29255)
*Amirreza Harandi, Roger Moser* · `math.DG` · arXiv:2612.29255v1 · relevance 0.16

- **In one sentence**: The paper studies the gradient flow of a sesquiharmonic energy (the geometric mean of the Dirichlet energy and the squared L2-norm of the covariant Hessian) for maps from closed three-dimensional Riemannian manifolds into closed Riemannian manifolds, covering smoothness, continuation, and convergence in nondegenerate and degenerate regimes.
- **In plain words**: This is a mathematical study of how a map between two curved spaces, one of them three-dimensional, can be smoothly reshaped over time so that a chosen energy decreases. The energy mixes two measures of how much the map stretches and bends the space, and the way the flow changes depends on how those measures behave. The paper shows the flow stays smooth under certain conditions and, in the harder case, settles into a simple limiting shape, such as a constant map or a totally geodesic map (one whose curves are straight-line-like paths in the target).
- **Why it matters**: Flows of this kind are a way of finding special, simplest-possible maps between geometric spaces, and the results indicate when such a flow can be controlled and when it might fail to remain smooth. The text does not describe applications beyond pure geometric analysis, so its wider relevance is uncertain.
- **Background needed**: - Riemannian manifold: a smooth curved space with a way to measure lengths and angles.
- Map between manifolds: an assignment of each point of one curved space to a point of another.
- Dirichlet energy: a measure of how much a map stretches or distorts space, based on its first derivatives.
- Hessian (covariant): a measure of how a map bends, based on second derivatives, adjusted for curvature.
- Gradient flow: a process that moves a map step by step in the direction that lowers an energy, like a ball rolling downhill over time.
- Euler–Lagrange equation: the equation a map must satisfy to be a critical point of the energy.
- Smooth solution and blow-up: a flow is smooth if it has no sharp creases; concentration means energy piles up at a point and the flow may break down.
- Totally geodesic map: a map that carries straight-line-like paths to straight-line-like paths.
- Convergence in C^2 or L^2: senses in which the flowing map gets close to its limit, in terms of derivatives or average size. · level: research-level

<details><summary>Original abstract</summary>

We study the gradient flow associated with a sesquiharmonic energy functional defined as the geometric mean of the Dirichlet energy and the squared $L^2$-norm of the covariant Hessian. We derive the corresponding Euler--Lagrange equation and investigate the smoothness and limiting behaviour of the associated gradient flow from closed three-dimensional Riemannian manifolds into closed Riemannian manifolds. Since the coefficients of the evolution equation depend on the evolving map through its energies, we distinguish between nondegenerate and degenerate regimes. In the nondegenerate regime, we establish smoothness of the solution and show that smooth solutions can be continued as long as both energies remain bounded above and below by positive constants. In the degenerate regime, under a suitable topological assumption on the initial map, we prove that if the squared $L^2$-norm of the covariant Hessian has zero lower limit at a finite time, then concentration of the critical $L^3$-energy of the differential cannot occur. Consequently, the flow converges in $C^2$ to a smooth totally geodesic map. We also investigate the regime in which the Dirichlet energy has zero lower limit at a finite time, proving convergence in $L^2$ to a constant map. Finally, we establish topological conditions that prevent the Dirichlet energy from vanishing.

</details>

## Harmonic analysis

### [Failure of weak type $(1,1)$ for singular integrals with odd spherical $H^1$ kernels](https://arxiv.org/abs/2612.27935)
*Dang Zheng* · `math.CA` · arXiv:2612.27935v1 · relevance 0.18

- **In one sentence**: The paper constructs, for every dimension n ≥ 2, a real odd kernel in the spherical Hardy space H^1(S^{n-1}) whose principal-value singular integral fails to be of weak type (1,1), and extends the failure to integrable odd kernels, maximal truncations, and rough maximal operators.
- **In plain words**: The paper is about a question in harmonic analysis, the branch of mathematics that studies how averages and oscillating operators act on functions. It shows that a certain class of "odd" averaging rules, built from a sphere-based condition, can send well-behaved input functions to outputs that are not controlled in the usual weak-size sense. The authors give explicit counterexamples in every dimension and check that the failure persists under several related variants.
- **Why it matters**: Weak type (1,1) bounds are a standard test of whether a singular integral operator is well behaved on integrable functions, so a counterexample marks a limit on what can be expected for this kernel class. The text does not say how the result bears on applications beyond this area, so its wider significance is unclear from the text alone.
- **Background needed**: - Singular integral operator: an averaging operator with a kernel that is not integrable near the origin, defined as a principal value (a symmetric limit).
- Weak type (1,1): a bound saying the output is small in the weak L^1 sense (measured by how often it is large) whenever the input is integrable; failing it means outputs can be disproportionately large.
- Odd kernel: a kernel with Ω(-x) = -Ω(x); it averages positive and negative contributions that cancel by symmetry.
- Spherical Hardy space H^1(S^{n-1}): a smoothness-and-cancellation condition on functions on the unit sphere, weaker than being smooth.
- Maximal truncation and rough maximal operator: variants that take the supremum over cutoffs or radii of such averages.
- Frequency projection and sector multiplier: tools that split a function by oscillation frequency or by angular sectors in the plane.
- Variance and conditioning on signs: a probabilistic device, using random signs, to lower-bound fluctuations.
- Quasi-norm: a size measure for functions, here the weak L^1 size of outputs. · level: research-level

<details><summary>Original abstract</summary>

For every $n\ge2$ we construct a real odd kernel $\Omega\in H^1(S^{n-1})$ for which the principal-value singular integral $T_\Omega$ fails to be of weak type $(1,1)$. With $\Omega$ fixed, the weak $L^1$ quasi-norms of the outputs tend to infinity along a sequence of nonnegative smooth compactly supported functions of integral one. This also gives a counterexample for integrable odd kernels, both for the principal value and for the maximal truncation. In the plane we realize a finite tree of frequency projections by sector multipliers. By conditioning on the signs of square waves we obtain a lower bound for the variance of a sum of conjugate terms. A lifting argument preserves oddness and the spherical Hardy space bound in higher dimensions. We also recover the even-kernel counterexample and prove that the rough maximal operator associated with our odd kernel fails to be of restricted weak type $(1,1)$.

</details>

### [Endpoint Estimates for Planar Homogeneous Singular Integrals](https://arxiv.org/abs/2612.28700)
*Jiecheng Chen, Dashan Fan, Meng Wang et al.* · `math.CA` · arXiv:2612.28700v1 · relevance 0.16

- **In one sentence**: The paper proves endpoint (L log L and weak (1,1)) bounds for maximal truncations of planar homogeneous singular integrals with H^1(S^1) kernels, shows the weak (1,1) bound can fail in general, and identifies two classes of kernels where it holds.
- **In plain words**: The paper studies a family of averaging operators on the plane, called singular integrals, which are central tools for analysing how functions behave under weighted local averaging. Its main question is when these operators stay controlled at the "endpoint" where the usual L^1-type estimates just barely fail. The authors show a general weaker estimate holds, that the weak (1,1) estimate can fail for some kernels, and that it does hold for two described classes of kernels.
- **Why it matters**: Endpoint estimates decide exactly where a bound stops working, so the results sharpen what is known about these operators. The text does not say what applications beyond harmonic analysis they have, so any wider connection is uncertain.
- **Background needed**: - Singular integral: an operator that averages a function against a kernel with a singularity at the origin, with the averaging taken over ever-smaller neighbourhoods.
- Homogeneous kernel on the plane: the kernel's size scales in a fixed way with distance, and its angular part Omega lives on the unit circle S^1.
- Maximal truncation T*: the supremum of the operator over all cutoff radii.
- Mean zero: the angular part integrates to zero over the circle, so there is no net average.
- H^1 and L log L: function spaces slightly larger than or close to L^1, measuring a mild extra regularity or integrability.
- Weak (1,1) estimate: a bound saying the operator maps L^1 functions to functions with controlled distribution of large values, the endpoint case of L^p bounds.
- Fourier coefficients (hat Omega(2m)): the angular frequency components of the kernel, used to build the counterexample.
- Taibleson–Weiss block space and antipodal arcs: specific classes of angular kernels described in the paper. · level: research-level

<details><summary>Original abstract</summary>

Let $T_\Omega$ be the homogeneous singular integral on $\mathbb R^2$ and $T_\Omega^*$ its maximal truncation. For $\Omega\in H^1(S^1)$ of mean zero, we establish an $L\log L$ distribution estimate and a local integral estimate for $T_\Omega^*$. The logarithmic exponent in the latter estimate is sharp. The weak $(1,1)$ estimate for $T_\Omega$ fails in general for mean-zero $H^1(S^1)$ kernels. In fact, we construct a real even counterexample satisfying $\widehat\Omega(2m)>0$ for every nonzero integer $m$. We prove that $T_\Omega^*$ is of weak type $(1,1)$ if $\Omega$ admits a decomposition into mean-zero functions supported on pairs of antipodal arcs, with a uniform local $L\log L$ bound and a logarithmic summability condition on the coefficients. In particular, this holds for odd kernels in the Taibleson--Weiss block space. If each function is supported on a single arc and satisfies the same size and cancellation conditions, we obtain a weak $(1,1)$ estimate for $T_\Omega$ under a weaker summability condition. We group the arcs according to their lengths and impose the logarithmic summability condition only on the sums of the absolute values of the coefficients in each group. Arbitrary overlap is allowed. The two resulting classes of kernels are incomparable and both strictly contain the mean-zero subspace of $L\log L(S^1)$.

</details>

## Complex analysis

### [The Riesz conjugate function problem for quasiconformal mappings](https://arxiv.org/abs/2612.28084)
*Jiaolong Chen, Shaolin Chen, Manzi Huang et al.* · `math.CV` · arXiv:2612.28084v1 · relevance 0.12

- **In one sentence**: The paper answers affirmatively Astala and Koskela's question of whether a quasiconformal analogue of the Riesz theorem on conjugate functions holds, and determines the sharp lower bound for the relevant exponents.
- **In plain words**: This paper is about a question in complex analysis, the study of functions of complex numbers, concerning "quasiconformal" maps, which are mappings that stretch shapes by at most a bounded amount. Astala and Koskela asked whether a known classical result, the Riesz theorem on conjugate functions, has a counterpart for these maps. The author shows that it does, and identifies the best possible limit on the exponents involved.
- **Why it matters**: The result settles an open problem posed in building a Hardy-space theory for quasiconformal mappings, which extends a classical framework to a more flexible class of maps. The text does not describe applications beyond this theory, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Quasiconformal mapping: a smooth-ish, invertible map of the plane whose distortion of small circles is bounded by a fixed constant.
- Hardy spaces: spaces of analytic functions with controlled growth, used to study boundary behaviour.
- Conjugate function: for a function on a circle, the companion function obtained by a specific transform (the Hilbert transform); the classical Riesz theorem says it is controlled in the same integrability classes as the original.
- Exponents and sharp bounds: a "sharp" bound is one that cannot be improved; the paper shows the lower limit on certain exponents is best possible.
- Familiarity with harmonic analysis and real-variable estimates is assumed. · level: research-level

<details><summary>Original abstract</summary>

In their work on constructing the theory of Hardy spaces for quasiconformal mappings, Astala and Koskela raised the following fundamental problem: does there exist a quasiconformal analogue of the Riesz theorem on conjugate functions ([Pure and Applied Mathematics Quarterly, 2011])? The main purpose of this paper is to give an affirmative answer to this problem, and also, the sharp lower bound for the exponents is obtained.

</details>

### [Bounded realizations and local nonconvexity of totally geodesic submanifolds in Teichm\"uller spaces](https://arxiv.org/abs/2612.29151)
*Jinsong Liu, Xingsi Pu* · `math.CV` · arXiv:2612.29151v1 · relevance 0.07

- **In one sentence**: The paper shows that every complete totally geodesic complex submanifold of a Teichmüller space is biholomorphic to a bounded domain, rules out locally convex boundary points in complex dimension at least two, and classifies the complex-dimension-two cases up to biholomorphism as five specific submanifolds.
- **In plain words**: The paper studies special smooth sub-shapes sitting inside Teichmüller spaces, which are the spaces that parametrize all ways of giving a surface a shape (complex structure). It proves that each such sub-shape can be reshaped, by a complex-analytic change of coordinates, into a bounded region, meaning one that fits inside a finite box. In the two-dimensional case, it identifies exactly five such sub-shapes up to this kind of equivalence.
- **Why it matters**: The result gives a fairly complete picture of these special sub-shapes: boundedness is established in general, and a classification is given in dimension two. Its connection to wider areas is not stated in the text, so I cannot say more about its significance beyond the specialist setting.
- **Background needed**: - Teichmüller space: the space of all complex structures (shapes) on a fixed surface, up to a natural equivalence.
- Complex submanifold: a smooth subset that is locally described by complex-number equations, with a complex dimension.
- Totally geodesic: a subset that contains every shortest path (geodesic) in the space that starts and ends inside it.
- Biholomorphic: equivalent under a one-to-one, complex-differentiable change of coordinates, preserving complex structure.
- Bounded domain: an open region that fits inside some finite ball in complex space.
- Locally convex boundary point: a point on the edge of a region where the region looks convex (bulging outward) in a neighborhood.
- Punctured sphere, dihedral surfaces, Desboves locus: specific examples of surfaces or subspaces named in the paper; the text does not define them. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that every connected complete totally geodesic complex submanifold of a Teichm\"uller space is biholomorphic to a bounded domain. Moreover, if the complex dimension of the submanifold is at least two, then no such domain has a locally convex boundary point. In complex dimension two, we show that up to biholomorphism there are exactly five such submanifolds, namely the Teichm\"uller space of the five-punctured sphere and the lifts of the three dihedral surfaces and the Desboves locus.

</details>

## Operator algebras and spectral theory

### [Von Neumann algebras of limit groups and free complementation](https://arxiv.org/abs/2612.29318)
*{\L}ukasz Grabowski, Melchior Wirth* · `math.OA` · arXiv:2612.29318v1 · relevance 0.28

- **In one sentence**: The paper shows that group von Neumann algebras of nonabelian limit groups are free group factors, and that certain subalgebras generated by Haar unitaries in tracial free products have free complements, including for weighted sums of free semicircular elements.
- **In plain words**: The paper studies a family of algebras built from groups (abstract systems of symmetries) and from operator-valued "measurements" in a quantum-style setting. It proves that a particular large family of these algebras all have the same structure as the standard free group factor, a benchmark object in this area. It also shows that certain subalgebras can be split off as a free complement, which applies in particular to maximal amenable MASAs constructed by Boutonnet and Popa.
- **Why it matters**: The result identifies a whole class of algebras (limit groups) with a single known model, which helps classify them. The complementation results give a way to decompose subalgebras, and the link to Boutonnet and Popa's MASAs connects it to ongoing work on maximal abelian subalgebras; the text itself does not say more about further applications.
- **Background needed**: - Group von Neumann algebra: an algebra of operators encoding a discrete group's structure, with a trace playing the role of an averaged measurement.
- Free group factor: the standard model algebra associated with a free group on several generators.
- Limit group: a finitely generated group that is a limit of free groups in a certain algebraic sense.
- Free product (tracial): a way of combining two or more algebras so that their pieces behave as independent, "non-commuting" pieces.
- Haar unitary: a random-like unitary operator with mean zero in all nontrivial powers.
- Free semicircular elements: noncommutative analogues of Gaussian random variables.
- MASA (maximal abelian self-adjoint subalgebra): a maximal commuting subalgebra; amenable means it is "tame" in a technical sense. · level: research-level

<details><summary>Original abstract</summary>

We show that the group von Neumann algebra of every nonabelian limit group is isomorphic to the free group factor. Furthermore, for a tracial free product $M=M_1\ast\ldots\ast M_n$ and Haar unitaries $a_i\in M_i$, we show that if $W\in F_n$ is a nontrivial word which is neither a proper power nor conjugate to a power of a canonical generator, then the von Neumann algebra generated by $W(a_1,\ldots,a_n)$ has a free complement consisting of a free product of unitary conjugates of the original summands. We establish an analogous result for weighted sums of free semicircular elements. In particular, we show that the maximal amenable MASAs constructed by Boutonnet and Popa are freely complemented.

</details>

### [SAT spaces and a Noncommutative Nevo-Zimmer Factor Theorem](https://arxiv.org/abs/2612.27479)
*Uri Bader, Guy Salomon* · `math.OA` · arXiv:2612.27479v1 · relevance 0.21

- **In one sentence**: The paper introduces "B-states" (normal G-equivariant unital completely positive maps into L^∞(B) for a strongly approximately transitive G-space B) and uses them to prove a noncommutative Nevo–Zimmer factor theorem for G-von Neumann algebras when G is a higher-rank semisimple Lie group and P is a minimal parabolic subgroup.
- **In plain words**: The paper studies symmetric ways of mapping a noncommutative system (an algebra of operators, the quantum-style analogue of a space of measurements) into a classical space that has a large group of symmetries acting on it. The authors show that, under these symmetry conditions, such a map is determined by a single probability measure, so there is at most one such map for systems that cannot be split into smaller symmetric pieces. They then use this to describe the possible symmetric subalgebras that sit inside a product of a standard boundary space and the system, showing each one is the boundary space associated with some parabolic subgroup, with the case Q = G exactly when the relevant state is invariant.
- **Why it matters**: This extends a known classical result (Nevo–Zimmer factor theorem, from ergodic theory of group actions) to the noncommutative setting of von Neumann algebras, which is a natural test of how far classical structure theorems carry over. The abstract states the results without comparing them to applications beyond this setting, so the wider significance is not established by the text.
- **Background needed**: - Von Neumann algebra: a noncommutative generalization of a space of bounded measurable functions, used in quantum physics and operator theory.
- Ergodic action: a group action where no nontrivial invariant subset exists, so the system cannot be split into symmetric pieces.
- Completely positive (UCP) map: a structure-preserving linear map sending states to states, in a strong sense; "unital" means it sends identity to identity.
- Normal map: one that respects limits of bounded families of operators in the appropriate sense.
- Lie group, semisimple, real rank, minimal parabolic subgroup: standard objects of higher-rank Lie theory; G/P is a boundary space (a flag-type manifold) on which G acts.
- Strongly approximately transitive (SAT) space: a space on which the group acts so that it looks transitive when viewed through suitable approximations.
- Nevo–Zimmer theorem: a classical result classifying the factors of ergodic actions of higher-rank Lie groups. · level: research-level

<details><summary>Original abstract</summary>

We introduce and study $B$-states, namely normal $G$-equivariant unital completely positive maps on $G$-von Neumann algebras into $L^\infty(B)$, and we focus on the case where $B$ is a strongly approximately transitive (SAT) $G$-space. Our first main result is that, for every $G$-von Neumann algebra $M$ and every probability measure $\nu$ representing the measure class of $B$, composition with $\nu$ induces an order isomorphism from the cone of normal maps ${\mathrm CP}_G^{\mathrm n}(M,L^\infty(B))$ onto its image in $M_*^+$. As a consequence, an ergodic $G$-von Neumann algebra admits at most one normal $G$-equivariant UCP map into $L^\infty(B)$. We apply this framework to prove a noncommutative Nevo-Zimmer factor theorem. Let $G$ be a connected semisimple Lie group of real rank at least two, with finite center and no compact factors, and let $P<G$ be a minimal parabolic subgroup. Given a normal faithful invariant irreducibly ergodic UCP map $\varphi : M \to B(H)$ and a $G$-invariant von Neumann subalgebra $N\subseteq L^\infty(G/P)\bar\otimes M$ containing $1\otimes M^G$, we show that its boundary algebra is of the form $L^\infty(G/Q)$ for a parabolic subgroup $P\leq Q\leq G$. Moreover, for every vector state of $\varphi$ there is a normal $G$-equivariant conditional expectation $N\to L^\infty(G/Q)$ preserving the corresponding scalar state. In particular, $Q=G$ precisely when the restricted operator-valued state is $G$-invariant.

</details>

## Algebra

### [Finite $p$-groups with two nonlinear irreducible codegrees](https://arxiv.org/abs/2612.29031)
*Jiwei Zheng, Heng Lv* · `math.GR` · arXiv:2612.29031v1 · relevance 0.26

- **In one sentence**: The paper proves that finite p-groups whose nonlinear irreducible characters take exactly two codegree values have nilpotency class at most 4.
- **In plain words**: This is about finite groups of prime-power size, which are studied by looking at their "characters," simple numerical summaries of how the group acts on spaces. For each character, a "codegree" is a size-based number derived from the group and that character. The paper shows that if the nonlinear characters of such a group produce exactly two codegree values, the group's structure is restricted: it must be "nilpotency class at most 4," meaning its layered commutator structure is fairly shallow.
- **Why it matters**: It gives a concrete structural limit obtained from a simple numerical condition on representations, which is the kind of link between counting invariants and group structure that algebraists study. The text itself does not say what broader applications it has, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Finite group: a group with finitely many elements, here one whose size is a power of a prime p.
- Character: a function summarizing how a group acts through matrices; irreducible characters are its basic building blocks.
- Linear vs. nonlinear character: linear characters are one-dimensional; nonlinear ones have larger dimension.
- Kernel: the set of group elements that act trivially under a character.
- Codegree: group size divided by the kernel size, then divided by the character's dimension; an integer-valued invariant.
- Nilpotency class: how many layers of nested commutators are needed before the group becomes trivial; class 1 means abelian. · level: research-level

<details><summary>Original abstract</summary>

For an irreducible character $\chi$ of a finite group $G$, its codegree is defined by $cod(\chi)=|G:\ker\chi|/\chi(1)$. We proved that finite $p$-groups in which all nonlinear irreducible characters have exactly two codegrees have nilpotency class at most $4$.

</details>

### [The solvability problem for flat pseudo-Riemannian Lie groups](https://arxiv.org/abs/2612.27447)
*Sofiane Bouarroudj, Hamza El Ouali* · `math.DG` · arXiv:2612.27447v1 · relevance 0.23

- **In one sentence**: The paper proves that every flat pseudo-Riemannian Lie algebra of index at most two is solvable, and gives non-solvable examples in higher index and signature to show the bound is sharp, answering a question of Baues.
- **In plain words**: The paper studies a geometric question about groups of symmetries (Lie groups) that carry a special kind of distorted "ruler" measuring distances, where the space is flat in a sense that generalises ordinary flat space to spaces with mixed positive and negative directions. The authors show that when the number of negative directions (or positive ones) is at most two, such groups must be solvable, meaning they can be built up in steps from abelian pieces. They also give explicit counterexamples in larger cases, showing the condition cannot be relaxed much further.
- **Why it matters**: It settles a question posed by Baues and completes the picture begun by Milnor's theorem for definite metrics and Duncan and Ihrig's work for index one. The sharp boundary (index at most two versus three or more, and dimension at least seven) makes the result a clean classification-type statement, though its wider consequences beyond this area are not discussed in the text.
- **Background needed**: - Lie group / Lie algebra: a continuous group of transformations, and its linearised version, a vector space with a bracket operation.
- Pseudo-Riemannian metric: a way of measuring lengths and angles where some directions may count as negative, so the signature (p, n-p) records how many positive and negative directions there are.
- Flat metric: the curvature vanishes, so the space looks locally like ordinary flat space.
- Levi-Civita product: the rule for differentiating vector fields compatible with the metric.
- Solvable: the algebra can be built up through a chain of abelian (commuting) layers.
- Index: the number of negative directions in the metric; the paper uses index at most two.
- Semisimple ideal and Levi subalgebra: standard structural pieces of a Lie algebra, used as tools in the proof. · level: research-level

<details><summary>Original abstract</summary>

We settle the solvability problem for connected Lie groups carrying a flat left-invariant pseudo-Riemannian metric: such a Lie group, of signature $(p,n-p)$, is necessarily solvable if and only if $\min(p,n-p)\le 2$ or $n\le 6$. At the level of Lie algebras, a flat pseudo-Riemannian Lie algebra is a real Lie algebra with a nondegenerate symmetric bilinear form whose Levi-Civita product is flat. These were known to be solvable in index $0$ by a theorem of Milnor and in index $1$ by the work of Duncan and Ihrig, whereas a non-solvable example of signature $(4,4)$ was known. We prove that every flat pseudo-Riemannian Lie algebra of index at most two is solvable; no assumption of unimodularity, completeness or nilpotency is made. We also show that this is sharp: the seven-dimensional Lie algebra $\mathfrak{gl}_2(\mathbb{R})\ltimes\mathfrak{h}_3$ carries a flat metric of signature $(3,4)$ without being solvable, and direct sums with flat abelian Lie algebras yield non-solvable examples in every signature $(p,n-p)$ with $\min(p,n-p)\ge3$ and $n\ge7$. This answers both parts of a question of Baues. The solvability theorem is deduced from three statements which hold in every signature and which concern semisimple ideals and the action of a Levi subalgebra on invariant totally isotropic subspaces. Finally, we show that a non-solvable flat pseudo-Riemannian Lie algebra has dimension at least seven, so that the example has minimal dimension.

</details>

## Representation theory

### [Elliptic GKLO homomorphism: unshifted case](https://arxiv.org/abs/2612.28636)
*Artem Kalmykov* · `math.QA` · arXiv:2612.28636v1 · relevance 0.16

- **In one sentence**: The paper constructs an elliptic analogue of the GKLO map, sending the elliptic quantum group of a simple Lie algebra into an algebra of difference operators, and relates its classical limit to the Poisson structure on Feigin-Odesskii moduli spaces of Borel structures on elliptic-curve bundles.
- **In plain words**: This paper is about a mathematical dictionary between two algebraic objects that come from symmetry theory: an "elliptic quantum group" and a family of operators that shift functions by fixed steps. The authors build a map from the first to the second, generalizing an earlier construction (the GKLO map) that worked in non-elliptic settings. They also show that when the quantum structure is taken to its classical limit, the result matches a known geometric structure on moduli spaces of vector bundles over elliptic curves.
- **Why it matters**: The work extends a established construction into the elliptic setting, linking quantum algebra, difference equations and Poisson geometry on moduli spaces. The text does not say more about its wider impact, so its significance beyond this specialist connection is unclear from the abstract alone.
- **Background needed**: - Lie algebra: a mathematical structure describing continuous symmetries (e.g. rotations).
- Quantum group / Yangian: a deformed version of a symmetry algebra, used in integrable systems.
- Elliptic curve: a torus-like curve with two independent periods; "elliptic" versions replace trigonometric functions with elliptic ones.
- Difference operators: operators that shift a function's argument by a fixed amount.
- GKLO map: a known construction (Gerasimov, Kharchev, Lebedev, Oblezin) relating Yangians to difference operators.
- Poisson structure: a classical-geometry bracket that is the shadow of a quantum commutator in the classical limit.
- Moduli space: a space parametrizing geometric objects, here bundles with extra structure on elliptic curves. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we introduce a homomorphism from the elliptic quantum group of a simple Lie algebra to the algebra of difference operators, an elliptic version of the Gerasimov-Kharchev-Lebedev-Oblezin map for Yangians and quantum affine algebras. We relate its classical limit to the Poisson structure on Feigin-Odesskii moduli spaces of Borel structures on bundles on elliptic curves.

</details>

### [Involutions on Felder's filtration of the Kashiwara-Vergne Lie algebra](https://arxiv.org/abs/2612.28890)
*Kota Baba* · `math.QA` · arXiv:2612.28890v1 · relevance 0.15

- **In one sentence**: The paper shows that a known involution (a symmetry of order two) of the Kashiwara–Vergne Lie algebra also preserves the subalgebras in Felder's filtration, by lifting it to a chain involution on the graph complex that respects the internal loop number filtration.
- **In plain words**: This is a pure mathematics paper about a family of algebraic structures built from symmetries of free groups-like objects (free Lie algebras). The authors check that a particular "flip" symmetry, which swaps two labels, leaves a nested sequence of smaller pieces of the structure unchanged. They prove this by transferring the flip onto a combinatorial model built from graphs.
- **Why it matters**: The result confirms a structural compatibility between a symmetry and a filtration, which helps in understanding the Kashiwara–Vergne Lie algebra's internal organization. The text does not say what further applications it has, so its wider significance is unclear from this text alone.
- **Background needed**: - Lie algebra: an algebra of operations with a bracket, used to describe symmetries.
- Free Lie algebra on n generators: the most general Lie algebra built from n symbols with no extra relations.
- Special derivations: certain structure-preserving maps on the free Lie algebra.
- Kashiwara–Vergne Lie algebra: a specific Lie subalgebra of special derivations, studied in deformation and knot-related contexts.
- Involution: a symmetry that, applied twice, returns everything to where it started.
- Descending filtration: a nested chain of subspaces, each contained in the previous one.
- Graph complex: a chain complex whose basis elements are graphs, used to model these algebras combinatorially.
- Internal loop number: a count of loops inside a graph, used to define the filtration on graphs. · level: research-level

<details><summary>Original abstract</summary>

We study involutions on descending filtrations constructed by M. Felder associated with the Kashiwara--Vergne Lie algebras. For each integer $n\ge2$, the Kashiwara--Vergne Lie algebra is realized as a Lie subalgebra of the special derivations of the free Lie algebra on $n$ generators. It admits an involution corresponding to the transposition exchanging $1$ and $n+1$. We prove that this involution also preserves the Lie subalgebras in Felder's filtration associated with the Kashiwara--Vergne Lie algebra. The proof lifts this involution to a chain involution on the graph complex that preserves the filtration by internal loop number.

</details>

## Number theory

### [Existence of an integral basis for Drinfeld modular forms of level $\Gamma_0(\mathfrak{n})$](https://arxiv.org/abs/2612.29223)
*Tarun Dalal* · `math.NT` · arXiv:2612.29223v1 · relevance 0.36

- **In one sentence**: The paper proves that spaces of Drinfeld modular forms of weight k and type l for the congruence subgroup Γ0(n) have a basis whose q-expansions at the cusp ∞ have coefficients in A = F_q[T].
- **In plain words**: This is about a family of special functions, called Drinfeld modular forms, that live in a number system built from polynomials over a finite field instead of ordinary numbers. The paper shows that the functions of a given type can be chosen as a set of building blocks whose written-out form uses only coefficients from the polynomial ring F_q[T]. Only the abstract is provided, so the details of the argument are not visible here.
- **Why it matters**: Having a basis with "integral" coefficients is a standard kind of structural result that makes these forms easier to compute with and to compare across settings. The text does not say what further applications it has, so its wider importance is unclear from this abstract alone.
- **Background needed**: - Modular forms: functions with a symmetry law under a group of transformations, expanded as power series in a variable q.
- Drinfeld modular forms: the analogue of classical modular forms where the role of the integers is played by polynomials over a finite field (here A = F_q[T]) and the complex upper half-plane is replaced by a similar object over a field of Laurent series.
- Congruence subgroup Γ0(n): a subgroup of matrices with a constraint modulo an ideal n of A, which sets the "level" of the forms.
- Weight and type: integers labelling how a form scales under the group action.
- Cusp ∞ and expansion there: the point at which the form is expanded as a series; "coefficients in A" means the series terms are polynomials over F_q.
- Basis: a set of forms from which every form in the space can be built by combining them. · level: research-level

<details><summary>Original abstract</summary>

In this article we prove that the space of Drinfeld modular forms of weight $k$, type $l$ for $\Gamma_0(\mathfrak{n})$ has a basis consisting of Drinfeld modular forms whose expansion at the cusp $\infty$ has coefficients in $A:=\mathbb{F}_q[T]$.

</details>

### [Classes in $K_2$ of universal elliptic curves](https://arxiv.org/abs/2612.27556)
*Andrew Graham, Aleksander Horawa, Pedro Lack et al.* · `math.NT` · arXiv:2612.27556v1 · relevance 0.28

- **In one sentence**: The paper constructs classes in K_2 of the universal elliptic curve over Y(N), expresses their regulators as Eichler-style integrals of weight-3 Eisenstein series, and uses cusp constant terms to decide integrality for rational fibers, with applications to CM points and the families over Y(3) and Y_1(4).
- **In plain words**: The paper studies a family of algebraic objects attached to elliptic curves, the shapes that describe solutions to cubic equations, and a related algebraic invariant called K_2. It builds specific elements of K_2 for the universal family of these curves and measures them with a kind of integral of special modular functions (Eisenstein series). It then links those integrals to special values of L-functions, with explicit identities that the authors check both by theory and by numerical computation.</plain>
<parameter name="why">The work connects algebraic K-theory, modular forms and L-function values, which is a central theme of modern number theory in the spirit of Beilinson's conjectures. The text does not say how far these identities go beyond the specific families treated, so its wider significance is unclear from the abstract alone.</why>
<parameter name="background">- Elliptic curve: a smooth cubic curve with a group law; its rational points form an algebraic object.
- Universal elliptic curve over Y(N): a family of elliptic curves parametrised by modular curves with level-N structure.
- K_2: an algebraic invariant of a field or ring built from pairs of invertible elements; its elements can be detected by a "regulator".
- Regulator: a real number obtained by integrating a suitable differential form over a cycle, used to measure K-theory classes.
- Eisenstein series of weight 3: a standard type of modular form, with "constant terms" at cusps (boundary points of the modular curve) that carry arithmetic information.
- Eichler-style integral: an integral of a modular form that produces a function with modular-type transformation properties.
- L(E, 2): the value at s = 2 of the L-function of an elliptic curve, a central arithmetic quantity.
- CM point: a special point where the elliptic curve has complex multiplication, giving extra symmetry.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We construct classes in $K_2$ of the universal elliptic curve over $Y(N)$ and express their regulators as Eichler-style integrals of Eisenstein series of weight 3. We show that the constant terms of these Eisenstein series at cusps determine the integrality of the classes in $K_2(E)$ for rational fibers $E$ of the universal elliptic curve. We apply this criterion and the formulae for the regulators to CM points and to the universal families over $Y(3)$ and $Y_1(4)$, obtaining explicit identities (theoretical and numerical) relating the Eisenstein integrals to special values $L(E, 2)$.

</details>

## Algebraic geometry

### [From Hermitian Line Bundle Connections to Elliptic Curves via Closed Curves](https://arxiv.org/abs/2612.27618)
*Leonardo A. Cano G* · `math.DG` · arXiv:2612.27618v1 · relevance 0.18

- **In one sentence**: The paper defines a map from U(1)-connections on principal circle bundles over compact surfaces to the moduli space of elliptic curves, indexed by a closed curve, and analyzes it in homologically trivial and nontrivial cases, with explicit genus-one computations.
- **In plain words**: The paper studies a way of turning a geometric object, a rule for how a circle is twisted as it moves over a surface, into a shape from a standard family of donut-like curves (elliptic curves). The authors compare two cases: when a chosen loop can be shrunk to nothing, and when it cannot. They report that the first case is very rigid, while the second case allows more freedom, and they work through the donut-shaped (genus-one) example.
- **Why it matters**: The text links connection data on bundles to complex structures and modular behavior, which are central topics in algebraic geometry and number theory. Its specific reach beyond the genus-one examples is not stated in the text, so the wider significance is unclear from the summary alone.
- **Background needed**: - U(1)-connection: a rule for parallel transport of a circle-valued phase along paths, the circle analogue of a gauge field.
- Principal circle bundle: a family of circles attached to each point of a surface, with a consistent twisting.
- Curvature: a measure of how much parallel transport around a small loop fails to return to its start.
- Holonomy: the total phase change picked up when transporting around a closed loop.
- Homologically trivial: a loop that bounds a region, so it can be shrunk to nothing in the topological sense.
- Elliptic curve / moduli space: a torus-like complex curve; the moduli space is the space parameterizing all such curves up to equivalence.
- Genus: the number of holes in a surface; genus one means a torus. · level: research-level

<details><summary>Original abstract</summary>

We study a geometrically inspired map $\Psi_c$ from the space of $U(1)$-connections on principal circle bundles over compact surfaces to the moduli space of elliptic curves, parameterized by a closed curve $c$. By analyzing the interplay between the curvature of the connection and the topology of the curve, we establish a sharp dichotomy between the homologically trivial and non-trivial regimes. Specifically, we prove that while the holonomy exhibits strict rigidity when $c$ is null-homologous, non-trivial homology classes introduce topological degrees of freedom governed by flat holonomy cocycles, enabling a systematic exploration of the moduli space. Explicit computations in the genus-one case illustrate how connection data reconstructs complex structures and captures modular behavior.

</details>

### [The rational cohomology of A_4 and A_5](https://arxiv.org/abs/2612.28902)
*Caleb Ji, Sam Payne* · `math.AG` · arXiv:2612.28902v1 · relevance 0.12

- **In one sentence**: Computes the rational cohomology, with mixed Hodge structure, of the moduli spaces A_4 and A_5 of principally polarized abelian varieties, using Franke's automorphic-forms approach together with Chenevier–Lannes classification and the Cai–Friedberg–Kaplan transfer theorem.
- **In plain words**: This paper studies the shape of a geometric space that parametrizes certain families of abelian varieties (higher-dimensional analogues of elliptic curves), specifically for dimensions 4 and 5. The authors work out its topological "holes" and how they are structured, including which odd-dimensional pieces exist. Their method pulls in tools from the theory of automorphic forms, which are highly symmetric functions on spaces with group actions.
- **Why it matters**: The text reports that the odd cohomology of A_4 vanishes, that H^15(A_5) is the only nonzero odd cohomology group of A_5, and that the zeta value zeta(5) appears as a period of a Tate twist of H^20(A_5). These are specific computed facts; the broader significance for number theory and the Langlands program is plausible but the text does not elaborate on it.
- **Background needed**: - Moduli space A_g: the space of principally polarized abelian varieties of dimension g, a central object in algebraic geometry.
- Rational cohomology: a standard invariant (counting independent "holes" in each dimension) computed with rational coefficients.
- Mixed Hodge structure: extra data refining cohomology, tracking weights and types of the pieces.
- Automorphic forms and representations: highly symmetric functions on groups, linked to number theory via the Langlands program.
- Conductor 1 and motivic weight: technical constraints on automorphic representations used in the classification.
- Periods and Tate twists: ways that special values such as zeta(5) arise from cohomology. · level: research-level

<details><summary>Original abstract</summary>

We compute the rational cohomology of the moduli space A_g of principally polarized abelian varieties of dimension g, for g = 4 and g = 5, together with its mixed Hodge structure. In particular, we show that the odd cohomology of A_4 vanishes, H^{15}(A_5) is the only nonvanishing odd cohomology group of A_5, and zeta(5) is a period of a Tate twist of H^{20}(A_5). We use a theorem of Franke relating the cohomology of A_g to automorphic forms, a classification theorem of Chenevier and Lannes for cuspidal algebraic automorphic representations of conductor 1 and low motivic weight, and a transfer theorem of Cai, Friedberg, and Kaplan.

</details>

## Topology

### [Bounding the Topological Loss of Subsampled Scalar Fields](https://arxiv.org/abs/2612.27289)
*Tao Hou, Yasong Liu* · `cs.GR` · arXiv:2612.27289v1 · relevance 0.21

- **In one sentence**: A theoretical study bounding how subsampling a 2D scalar field changes its persistence barcodes and the creator/destroyer vertices of 1-dimensional persistent homology, with experiments supporting the analysis.
- **In plain words**: The paper asks what happens to the shape-based features of a large grid of numbers (such as a height map or simulation output) when you keep only every few points of it. The authors find that the loss of these features grows with how far apart the kept points are and with how quickly the data changes from point to point. They also show that the locations of features can shift a lot under small changes, but that under extra assumptions on the data the shift in location is bounded.
- **Why it matters**: Large scientific datasets are costly to store and analyze, so knowing when cheap reduction by subsampling keeps the important topological features matters for practical data pipelines. The text does not indicate applications beyond scalar field analysis, so wider impact is uncertain.
- **Background needed**: - Scalar field: a value (like temperature or elevation) assigned to each point of a grid or domain.
- Subsampling: keeping only a regular subset of the grid points (for example every second point), which is the data reduction studied.
- Persistent homology: a method that tracks topological features such as peaks and loops across thresholds of the data, summarized in a persistence barcode (a set of intervals, one per feature, giving when it appears and disappears).
- Creator and destroyer vertices: the points in the data where a feature is born and where it dies; they indicate where in the domain a feature sits.
- Lipschitz constant: a measure of how fast a function can change between nearby points; a small value means a smooth field.
- Stability: whether small input changes cause small output changes; the paper reports that creator/destroyer locations can be unstable in general. · level: research-level

<details><summary>Original abstract</summary>

Topological features play an important role in analyzing scalar field data, with persistent homology being one of the major tools for extracting such features. Due to the increasingly large size of scalar fields being produced, one naturally seeks data reduction techniques for lowering the cost of handling such data. Among all the data reduction techniques, subsampling remains a fundamental one due to its simplicity. This paper provides a theoretical study of the impact of subsampling on the topological features provided by persistent homology. We first find that the information loss on the persistence barcodes (the main topological descriptors provided by persistent homology) increases with the subsampling strides and the Lipschitz constant of the data. We then study the impact of the subsampling on the creator and destroyer vertices for persistent homology, which help locate the topological features in the original data domain. We find that the creator and destroyer vertices can exhibit arbitrarily large changes over slight perturbations caused by subsampling. This is consistent with the general observation that persistence homology locators are unstable under perturbations of the data. Despite this, by making additional assumptions on the data, we are able to prove a bound on the distances between the creator and destroyer vertices before and after the subsampling for 1-dimensional persistent homology on 2D scalar fields. We also conduct experiments on various datasets that empirically support our theoretical findings.

</details>

### [Exotic representation spheres](https://arxiv.org/abs/2612.27664)
*Nicholas J. Kuhn, J. D. Quigley, Oliver H. Wang* · `math.AT` · arXiv:2612.27664v1 · relevance 0.18

- **In one sentence**: Relates smooth nontrivial C_p-actions (odd prime p) on exotic spheres to equivariant stable homotopy theory, recovering and extending classical results and proving existence for all exotic spheres below a explicit dimension bound for primes p ≥ 5.
- **In plain words**: The paper asks which "exotic" spheres, which are strange smooth versions of the ordinary round sphere, can be given a symmetry of order p (a rotation-like action that repeats after p turns). The authors connect this question to a tool from algebraic topology called equivariant stable homotopy theory. From that connection they report that all exotic spheres up to a certain dimension admit such a symmetry when p is at least 5, and that many infinite families and families tied to chromatic homotopy theory do too.
- **Why it matters**: The work sharpens a long-standing classical question about how symmetries interact with exotic spheres, and it links that question to modern stable homotopy tools. The text does not say how widely these results will be used beyond this area, so the wider significance is uncertain.
- **Background needed**: - Smooth manifold: a shape that can be differentiated everywhere, like a sphere or torus.
- Exotic sphere: a smooth manifold that is topologically a sphere but not smoothly equivalent to the standard one.
- Group action: a way a group (here the cyclic group C_p of p symmetries) moves a space while respecting its structure.
- Fixed points: the points that a symmetry leaves unchanged.
- Stable homotopy theory: a framework for classifying continuous maps between spheres in a way that ignores dimension shifts in the stable range.
- Chromatic homotopy theory: a branch of stable homotopy theory organized by "chromatic" layers, with Greek-letter families as examples. · level: research-level

<details><summary>Original abstract</summary>

Let $p$ be an odd prime. We relate smooth nontrivial $C_p$-actions on exotic spheres to equivariant stable homotopy theory, allowing us to recover, refine, and generalize many classical results about group actions on exotic spheres. We show that all exotic spheres of dimension less than $2p^3-2p^2+2p-5$ admit smooth nontrivial $C_p$-actions for primes $p \geq 5$. We also show that many explicit infinite families of exotic spheres admit smooth nontrivial $C_p$-actions, and for other infinite families, we obtain restrictions on the possible dimensions of the fixed points of such actions if they exist. Finally, we show that almost all exotic spheres detected by any ``$v_n$-periodic family" (for instance, exotic spheres detected by Greek letter families from chromatic homotopy theory) admit smooth nontrivial $C_p$-actions.

</details>

## Dynamical systems

### [Kernelized Koopman Representation Geometry Governs Transient Amplification in Neural Dynamical Systems](https://arxiv.org/abs/2612.27407)
*Himanshu Singh* · `math.DS` · arXiv:2612.27407v1 · relevance 0.19

- **In one sentence**: The paper shows that kernel choice sets the representation geometry of kernel Koopman operator surrogates for neural dynamical systems, producing finite-time transient amplification and pseudospectral differences that the eigenvalue spectrum alone does not reveal.
- **In plain words**: Scientists often build simplified stand-in models, called Koopman surrogates, that mimic how a complex system changes over time, including neural dynamical systems. This paper finds that the mathematical "kernel" used to build such a model affects how strongly short-term changes get amplified, even when the model is trained on the same underlying dynamics. The authors measure this with finite-time growth, pseudospectra, and the Kreiss constant on three neural systems.
- **Why it matters**: The text suggests that models that look similar in their long-run spectrum can behave very differently over short time windows, which matters before using such models for prediction or perturbation analysis. The text does not show how broadly the effect holds beyond the three systems studied, so its wider significance is unclear.
- **Background needed**: - Dynamical system: a rule describing how a system's state evolves over time (for example, neural activity).
- Koopman operator: a linear operator that tracks how measurements of a nonlinear system evolve, letting nonlinear dynamics be studied with linear tools.
- Koopman surrogate: a data-fitted approximation of such an operator, used as a stand-in model.
- Kernel and RKHS (reproducing kernel Hilbert space): a kernel is a similarity function that defines a space of features; the RKHS is the space in which the model's representation lives. Different kernels give different geometry.
- Spectrum and eigenvalues: long-run modes of a linear system; they can miss short-term behavior.
- Transient amplification: a temporary growth in size of a perturbation before it decays, even when the system is stable in the long run.
- Pseudospectrum and Kreiss constant: tools that measure how sensitive and how strongly non-normal a matrix or operator is over finite times. · level: research-level

<details><summary>Original abstract</summary>

We study how kernel representation geometry shapes finite-time behavior in the Koopman surrogates of neural dynamical systems. Although data-driven algorithms to reconstruct such transfer operators, in particular, Koopman operators, are common, their issue of producing correlation-based transient amplification remains largely unexplored. This phenomenon is due to the kernel-induced representation geometry on the Koopman operator from the corresponding reproducing kernel Hilbert space (RKHS) and is not apparent from the spectrum alone. We quantify this framework with the help of finite-time operator growth, pesudospectral analysis, and the Kreiss constant and apply them to three neural dynamical systems. Across these systems, different kernel representations produce markedly different finite-time amplification and pseudospectral behavior despite being trained on the same underlying dynamics. Our results demonstrate the existence of kernel hierarchy in four kernels for the Koopman operator representation inside respective RKHSs, and therefore those Koopman surrogates are not representation neutral. Our analysis can serve as a practical tool for assessing kernel Koopman models of neural dynamical systems before they are employed for prediction or perturbation-response analysis.

</details>

### [Infinite sets with few differences](https://arxiv.org/abs/2612.27646)
*Joel Moreira, Akshat Mudgal* · `math.NT` · arXiv:2612.27646v1 · relevance 0.16

- **In one sentence**: The paper proves a structure theorem, described as qualitatively optimal, for infinite subsets of Z^s whose difference set has lower Banach density at most (2+δ) times the upper Banach density of the set itself, for small δ > 0.
- **In plain words**: The paper studies infinite collections of whole-number points, asking what they must look like if their pairwise differences are sparse in a precise density sense. The authors show that such sets must have a rigid, highly structured form, and they state that this description is optimal in a qualitative sense. The text is only an abstract, so the exact form of the structure is not given here.
- **Why it matters**: Results of this type link additive combinatorics (how sums and differences of sets behave) with density and ergodic theory, and they sharpen known statements about when a set must look like a union of structured pieces. The abstract does not say which specific applications or follow-on results it connects to, so its wider significance is unclear from this text alone.
- **Background needed**: - Subset of Z^s: a set of points with s integer coordinates, such as a lattice grid in s dimensions.
- Difference set A−A: all points a−b with a, b in A.
- Banach density: a way to measure how "full" an infinite set is, looking at the largest or smallest proportion it fills in arbitrarily long blocks; lower and upper versions are d_* and d^*.
- Structure theorem: a result saying a set with a given property must resemble a simpler, known form (for example, being close to a periodic or lattice-like set).
- Ergodic theory: the study of long-run averages under repeated transformations, used here as a tool.
- "Qualitatively optimal": the form of the conclusion cannot be improved in kind, though the constants may not be best possible. · level: research-level

<details><summary>Original abstract</summary>

We prove a qualitatively optimal structure theorem for infinite sets $A \subseteq \mathbb{Z}^s$ satisfying $d_*(A-A) \leq (2 + \delta)d^*(A)$, where $d_*(A)$ and $d^*(A)$ denote the lower and upper Banach densities of $A$ respectively and where $\delta>0$ is assumed to be sufficiently small and $s\in\mathbb{N}$ is arbitrary. We use a combination of ideas from analysis, additive combinatorics and ergodic theory.

</details>

## Combinatorics

### [Correspondence colourings of dense random graphs](https://arxiv.org/abs/2612.27872)
*Meng Chen, Ruifang Liu, Zhifei Yan* · `math.CO` · arXiv:2612.27872v1 · relevance 0.19

- **In one sentence**: The paper determines, up to constant factors, the correspondence chromatic number of dense Erdős–Rényi random graphs G(n,p) as Θ(n/log n) with high probability, confirming a conjecture of Dvořák and Yepremyan that had an upper bound of O(n/√log n).
- **In plain words**: The paper studies how many colours are needed to colour a network's points so that neighbouring points get different colours, even when each point has its own list of allowed colours and the rules for conflicts are set in a flexible, matching-based way. It looks at random networks in which every pair of points is joined with a fixed probability p, and shows that, with high probability, the number of colours needed grows like n divided by log n, where n is the number of points.
- **Why it matters**: It settles a conjectured growth rate for a flexible version of graph colouring and, as a consequence, shows that dense random graphs satisfy the correspondence analogue of Hadwiger's conjecture. The text does not say more about wider implications, so the broader significance is uncertain from this excerpt alone.
- **Background needed**: - Graph colouring: assigning colours to vertices so that adjacent vertices differ.
- List colouring: each vertex has a list of allowed colours; the chromatic (list) number is the smallest list size that always works.
- Correspondence colouring: a generalisation where each edge carries a matching saying which colour pairs conflict, giving more flexibility than list colouring.
- Random graph G(n,p): n vertices, each pair joined independently with probability p (fixed, strictly between 0 and 1); "dense" refers to this fixed p.
- "With high probability": the chance the statement holds tends to 1 as n grows.
- Θ(n/log n): the quantity is bounded above and below by constant multiples of n/log n.
- Hadwiger's conjecture: a graph with no complete minor on k+1 vertices is k-colourable; the correspondence version is the analogue for this colouring notion. · level: research-level

<details><summary>Original abstract</summary>

Correspondence colouring generalises list colouring by allowing the pairs of conflicting colours to be specified by a matching on each edge. The correspondence chromatic number $\chi_{DP}(G)$ is the least list size that guarantees a colouring for every such assignment. We prove that, for every fixed $0<p<1$, with high probability, $$\chi_{DP}(G(n,p))=\Theta\left(\frac{n}{\log n}\right).$$ This confirms a conjecture of Dvo\v r\'ak and Yepremyan, who proved an upper bound of $O(n/\sqrt{\log n})$. As a consequence, with high probability a dense random graph satisfies the correspondence colouring analogue of Hadwiger's conjecture.

</details>

### [A counterexample to the Ramsey expansion conjecture](https://arxiv.org/abs/2612.28215)
*Manuel Bodirsky, Jan Hubi\v{c}ka, Mat\v{e}j Kone\v{c}n\'y* · `math.LO` · arXiv:2612.28215v1 · relevance 0.18

- **In one sentence**: The paper gives a relational, finitely bounded class with strong amalgamation that has no precompact Ramsey expansion, refuting the Ramsey expansion conjecture in that setting.
- **In plain words**: This paper is about whether a certain kind of mathematical structure, built from objects and the relations between them, can always be enriched into a more organized version that has a Ramsey property (a property guaranteeing that large enough structures contain orderly, unavoidable patterns). The authors show that for at least one such structure, no enrichment of this kind exists, which answers a conjectured general rule in the negative.</plain>
<parameter name="why">The result is a counterexample, so its main value is that it rules out a conjecture that researchers had hoped would hold in general. It connects to the study of Ramsey theory and infinite structures, though the abstract alone does not show how far its consequences extend.</plain>
<parameter name="background">- Ramsey theory: finding unavoidable order in large enough structures, e.g. any large enough group of people contains either a clique of mutual friends or a group of mutual strangers.
- Amalgamation: gluing two structures together over a shared overlap in a consistent way.
- Expansion: adding extra relations or labels to a structure without changing its basic objects.
- Precompact: a topological condition on the symmetry group of the structure, roughly saying it can be approximated by finitely many pieces.
- Counterexample: a single specific case showing a general claim is false.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We construct a relational finitely bounded strong amalgamation class with no precompact Ramsey expansion.

</details>

## Numerical analysis

### [Properties of orthogonal projections into high-order Crouzeix-Raviart finite element spaces](https://arxiv.org/abs/2612.28903)
*Nis-Erik Bohne* · `math.NA` · arXiv:2612.28903v1 · relevance 0.17

- **In one sentence**: The paper studies H^1 and L^2 orthogonal projections onto high-order (odd degree k ≥ 3) Crouzeix–Raviart finite element spaces, showing the H^1 projection differs from the degree-of-freedom quasi-interpolant, is globally supported, and the L^2 projection decays exponentially away from a locally supported source.
- **In plain words**: Numerical methods often approximate a smooth function by simple piecewise pieces defined on a mesh. This paper looks at two standard ways of finding the best such approximation (measured in two different ways of gauging error) for a particular family of piecewise pieces of higher complexity. It finds that one of these best fits is not the same as a common shortcut approximation, and that its influence spreads across the whole mesh. The other best fit, for a source confined to one region, fades out exponentially with distance from that region, and the authors check this with numerical experiments.
- **Why it matters**: Knowing how far a local change propagates in these projections matters for designing and analysing numerical solvers, since it tells whether local computations can be trusted to stay local. The text does not indicate specific applications, so the broader relevance is uncertain from the abstract alone.
- **Background needed**: - Finite element method: approximating solutions of equations by piecewise polynomials on a mesh of small cells.
- Crouzeix–Raviart element: a finite element space whose functions are continuous only at the midpoints of cell faces, with degrees of freedom tied to those midpoints.
- Degree of freedom (DoF): a number that determines a function in the space, such as a value or moment on a face or cell.
- Orthogonal projection: the best approximation of a function within a space, in the sense of a given error measure (H^1 for gradients, L^2 for values).
- Quasi-interpolant: a simpler approximation built directly from degrees of freedom, which need not be the best one.
- Globally vs. locally supported: a function is locally supported if it is nonzero only near some region; globally supported if it is nonzero across the whole domain.
- Exponential decay: influence shrinking at a rate proportional to e^(-c·distance). · level: research-level

<details><summary>Original abstract</summary>

This paper investigates both the $H^1$ and $L^2$ orthogonal projections into Crouzeix--Raviart finite element spaces of odd degree $k \geq 3$. We prove that the degree of freedom induced quasi-interpolation operator into high-order Crouzeix--Raviart finite element spaces of odd degree $k \geq 3$ does not constitute the $H^1$ orthogonal projection as it is the case for the lowest order Crouzeix-Raviart finite element space. Furthermore, we show that the $H^1$ orthogonal projection is in general a globally supported Crouzeix--Raviart function. Additionally, we prove that the $L^2$ orthogonal projection of a locally supported source function decays exponentially away from the support of the source. This theoretical exponential decay result is supported with numerical experiments.

</details>

### [Dual-Wind Discontinuous Galerkin Method for an elliptic optimal control Problem with a convection-dominated state equation](https://arxiv.org/abs/2612.27543)
*Satyajith Bommana Boyana, Tom Lewis, Sijing Liu et al.* · `math.NA` · arXiv:2612.27543v1 · relevance 0.09

- **In one sentence**: A dual-wind discontinuous Galerkin discretization of the first-order optimality system for an elliptic optimal control problem with a convection-diffusion-reaction state equation in the convection-dominated regime, with well-posedness and quasi-optimal energy-norm a priori error estimates.
- **In plain words**: This paper studies how to find the best way to steer a physical process, such as the spread of a substance carried by a flow, toward a desired result while keeping the control effort reasonable. The process is modeled by a partial differential equation in which transport by flow dominates spreading. The authors build a numerical method that splits the problem into pieces that fit together across element boundaries, and they prove the discrete problem is well behaved and that its errors are bounded. They also report numerical experiments that are said to support the theory.
- **Why it matters**: Convection-dominated problems are hard for standard numerical methods, which often produce spurious oscillations, so a provably accurate discretization for optimal control in this regime is a useful technical contribution. The text does not indicate specific applications or comparisons with other methods, so its practical impact beyond this numerical analysis setting is uncertain.
- **Background needed**: - Optimal control: choosing an input (control) to make a system's output as close as possible to a target, usually with a cost on the control.
- Partial differential equation (PDE): an equation relating a quantity to its rates of change in space; here an elliptic one describing steady states.
- Convection-diffusion-reaction: a model where a quantity is carried by a flow (convection), spreads out (diffusion), and may be created or destroyed (reaction).
- Convection-dominated regime: the case where carrying by flow matters much more than spreading, which makes numerical solutions prone to instability.
- Finite element method: approximating a PDE solution by piecewise simple functions on a mesh of small cells.
- Discontinuous Galerkin (DG) method: a finite element approach that lets functions jump between cells, linked through flux terms at the cell boundaries.
- Upwind discretization: a way of handling the flow term that uses information from the direction the flow comes from, improving stability.
- A priori error estimate: a mathematical bound on how far the computed solution can be from the true one, derived before computing.
- Energy norm: a standard measure of size for the error, based on the problem's energy-like quantity. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose and analyze a dual-wind discontinuous Galerkin (DWDG) method for an elliptic optimal control problem governed by a convection-diffusion-reaction state equation in the convection-dominated regime. We discretize the first-order optimality system based on the DG finite element differential calculus framework, with a dual-wind discretization of the diffusion operator and an upwind DG discretization of the convection term. We prove well-posedness of the discrete system and derive quasi-optimal a priori error estimates in an energy norm. Numerical experiments are provided to support the theoretical results.

</details>

## Logic and foundations

### [The large cardinal strength of co-well-poweredness in accessible categories](https://arxiv.org/abs/2612.29340)
*Gabriel Fernandes, Matheus Duzi* · `math.LO` · arXiv:2612.29340v1 · relevance 0.24

- **In one sentence**: The paper shows that every accessible category is co-well-powered exactly when there is a proper class of almost strongly compact cardinals, closing the converse direction of an equivalence whose forward implication was already known.
- **In plain words**: This is a set-theory and category-theory result about when a certain well-behaved class of mathematical structures can be guaranteed to have only a manageable number of ways to map into any given object. The authors show that this guarantee holds if and only if there are a proper class of very large cardinal numbers of a specific kind, called almost strongly compact cardinals. The forward direction came from earlier work; this paper proves the reverse direction.
- **Why it matters**: It pins down exactly how much set-theoretic strength (in the form of large-cardinal axioms) a basic structural property of accessible categories requires, which is the kind of precise equivalence that foundational work aims for. Beyond that, the text does not say what further consequences follow, so I cannot say more about its wider impact.
- **Background needed**: - Category theory: objects and maps (morphisms) between them, with no need for the internal details of the objects.
- Accessible category: a category built up from "small" pieces by filtered colimits, a common setting in model theory and homotopy theory.
- Co-well-powered: for each object, the epimorphisms (maps that are right-cancellable) into it form only a set, not a proper class, up to equivalence.
- Large cardinals: infinite cardinal numbers whose existence cannot be proved in standard set theory (ZFC); they are assumed as extra axioms and measure consistency strength.
- Almost strongly compact cardinal: a specific large-cardinal property, related to compactness properties of infinitary logic.
- Proper class: a collection too large to be a set, such as the class of all ordinals.
- Stationary partitions: a combinatorial tool from set theory, used here in the construction; the text gives no details of how it is applied. · level: research-level

<details><summary>Original abstract</summary>

We prove that every accessible category is co-well-powered if and only if there is a proper class of almost strongly compact cardinals. The implication from the large-cardinal hypothesis was established in earlier work. For the converse, when the almost strongly compact cardinals are bounded, we use stationary partitions to construct an accessible category with an initial object admitting epimorphisms to structures of arbitrarily large cardinality.

</details>

### [A proof of Miller's conjecture](https://arxiv.org/abs/2612.28259)
*Philipp Hieronymi, Erik Walsberg* · `math.LO` · arXiv:2612.28259v1 · relevance 0.09

- **In one sentence**: The paper proves Miller's conjecture that expansions of the real field not defining the integers have an open core in which every definable set is an open set plus a nowhere dense set, and deduces that topological and Assouad dimensions agree on such sets.
- **In plain words**: The paper is about a conjecture by Chris Miller on how "tame" mathematical structures built on the real numbers behave. It shows that if a structure is not strong enough to define the integers, its open core (the part that respects the usual notion of openness) is very well behaved: every set it describes splits into an open piece plus a piece that is nowhere dense, meaning it has no room to fill any interval. The proof works through a cell decomposition, a way of cutting sets into simple pieces, adapted to this setting.
- **Why it matters**: The result settles a conjecture in model theory and answers a question of Hieronymi and Miller about two notions of dimension, topological and Assouad, showing they coincide on these sets. It extends the well-known tameness of o-minimal structures to a wider class, though the text itself does not discuss further applications.
- **Background needed**: - Real field: the real numbers with addition and multiplication, viewed as a structure in logic.
- Expansion: adding extra functions or relations to that structure.
- Definable set: a set that can be described by a logical formula in the structure.
- First-order logic: formulas using quantifiers over elements, not over sets.
- o-minimality: a tameness condition where definable subsets of the line are finite unions of points and intervals.
- Open core: the largest reduct whose definable sets are all open-or-nowhere-dense style in the sense used here; the paper's main object.
- Nowhere dense set: a set whose closure has empty interior, so it cannot fill any open interval.
- Cell decomposition: splitting a set into simpler pieces (cells) to study it.
- Topological and Assouad dimension: two ways of measuring the size or dimension of a set, one qualitative and one based on scaling behaviour. · level: research-level

<details><summary>Original abstract</summary>

We prove the Miller conjecture on first-order expansions of the real field. Let $\mathcal{R}$ be an expansion of the real field that does not define $\mathbb{Z}$ (equivalently: does not define every projective subset of every $\mathbb{R}^n$). We show that the open core of $\mathcal{R}$ satisfies the maximal generalization of o-minimality: every definable set is the union of an open set and a nowhere dense set. The proof goes through an infinitary cell decomposition for definable sets in the open core. It follows that topological and Assouad dimensions coincide on such sets, answering a question of Hieronymi and Miller.

</details>

## Mathematical physics

### [MQTools: A Python module for 3d $\mathcal{N}=4$ Superconformal Field Theories](https://arxiv.org/abs/2612.27352)
*Alessandro Mininno* · `hep-th` · arXiv:2612.27352v1 · relevance 0.19

- **In one sentence**: MQTools is an open-source Python package for defining 3d N=4 quiver gauge theories (framed and unframed, with classical and exceptional gauge groups), classifying them, computing their Higgs and Coulomb branch Hilbert series, and identifying flavor symmetries via Lie algebra and character-decomposition tools.
- **In plain words**: This paper presents a software package for physicists who study a family of idealized three-dimensional quantum field theories built from "quivers," which are diagrams describing how groups of particles are linked. The package lets a user set up these theories, sort them into classes, and compute counting functions (Hilbert series) that encode the structure of their Higgs and Coulomb branches, which are geometric spaces of possible vacuum states. It also includes tools for the symmetries of these theories.
- **Why it matters**: The text presents this as a software tool and describes its features; it does not report new physical results. It is useful for researchers who need to run these calculations systematically, and it may help connect quiver gauge theories to the geometry of moduli spaces, though the text does not give examples of such connections.
- **Background needed**: - 3d N=4 theory: a supersymmetric quantum field theory in three spacetime dimensions with a particular amount of symmetry.
- Quiver gauge theory: a theory encoded by a directed graph (nodes are gauge groups, arrows are matter fields).
- Gauge group: the group of internal symmetry transformations that the theory is "gauged" by; classical groups (like unitary or orthogonal) and exceptional groups are both supported.
- Higgs and Coulomb branches: two geometric spaces of vacuum states of the theory.
- Hilbert series: a generating function that counts invariant functions on these spaces by degree, acting as a compact fingerprint.
- Flavor symmetry: symmetries acting on the matter fields that do not belong to the gauge group.
- Character decomposition: splitting a representation of a symmetry group into irreducible pieces. · level: research-level

<details><summary>Original abstract</summary>

MQTools is a Python package for the study of three-dimensional $\mathcal{N}=4$ quiver gauge theories. It contains tools to define framed and unframed quivers admitting classical and exceptional gauge groups. In the current version of MQTools, the user is able to define quivers, classify them, and compute their Higgs and Coulomb branch Hilbert series. Moreover, it includes a self-contained module for Lie algebras and compact Lie groups that, together with character-decomposition routines, makes it possible to identify the flavor symmetries of a gauge theory. Further functions are described in the main text, as well as in the online documentation at https://www.amininno.com/mqtools/. The package is open-source and in continuous development, available on GitHub at https://github.com/alexmininno/mqtools.

</details>

### [Quantum Deformation of Feynman Integrals: The One-Dimensional Case](https://arxiv.org/abs/2612.27347)
*Gwena\"el Ferrando, Florian Loebbert, Yubing Wang* · `hep-th` · arXiv:2612.27347v1 · relevance 0.10

- **In one sentence**: The paper introduces q-deformed Feynman integrals in one dimension, defined through quantum affine (XXZ-type) deformations of the Yangian symmetries that classical Feynman integrals obey, and bootstraps one-, two- and three-loop examples from these symmetries.
- **In plain words**: Feynman integrals are mathematical expressions that physicists use to calculate particle interactions, and this paper asks whether they can be given a "quantum deformed" version with an extra parameter q. The authors take the one-dimensional case, where the symmetry structure is easier to handle, and build such deformed versions for several example graphs. They also report a new quantum version of the star-triangle relation and deformed versions of some known elliptic and K3 ladder integrals.
- **Why it matters**: The authors say the symmetry tools they use exist for classical Feynman integrals in any spacetime dimension, so the approach may extend beyond one dimension, but the text does not show this. The connection to Calabi-Yau periods and fishnet graphs is presented as a starting point, and its wider significance is not established from this text alone.
- **Background needed**: - Feynman integral: a formula that sums contributions of particle interaction diagrams (graphs), used to predict quantum field theory calculations.
- Loop order: how many internal closed loops a diagram has; one-, two- and three-loop are increasingly complex.
- Yangian symmetry: a hidden, non-local symmetry of certain integrals and spin chains, used here to pin down the answer.
- XXX / XXZ spin chains: chains of interacting magnetic spins; the XXZ version is the quantum deformed (parameter q) generalisation of the XXX version.
- Quantum affine symmetry: the algebraic structure behind q-deformations.
- Star-triangle relation: an identity that lets one rewrite a star-shaped set of integrations as a triangle.
- Calabi-Yau periods: special integrals from complex geometry that appear in string theory and number theory.
- Bootstrapping: determining an answer from symmetry and consistency constraints rather than direct calculation. · level: research-level

<details><summary>Original abstract</summary>

Starting from the observation that ordinary Feynman integrals can be defined via their Yangian-type symmetries, we introduce a notion of quantum deformed Feynman integrals. In the language of integrable systems, this represents the Feynman-graph analogue of generalising the Yangian-symmetric XXX Heisenberg spin chain to its XXZ counterpart with quantum affine symmetry. In order to define q-deformed Feynman integration, we focus on the setup of Feynman integrals in one dimension. Examples at one-, two- and three-loop order are bootstrapped using their quantum deformed symmetries. We distinguish conformal and non-conformal integrals and derive a new quantum variant of the star-triangle relation. As geometric examples, we obtain quantum deformations of a dilogarithmic integral as well as the elliptic box and the K3 two-loop ladder integrals, which represent the first in a sequence of fishnet graphs evaluating to q-deformed Calabi-Yau periods. We emphasise that the resulting quantum deformation of Feynman integrals applies to generic position space graphs. Since the employed nonlocal symmetries are present for classical Feynman integrals in any spacetime dimension, this provides a natural starting point for extensions to higher dimensions.

</details>

## Optimization and control

### [Convergence rates for path-dependent mean field control: from discrete to continuous time](https://arxiv.org/abs/2612.27279)
*Mathieu Lauri\`ere, Mehdi Talbi* · `math.OC` · arXiv:2612.27279v1 · relevance 0.21

- **In one sentence**: The paper proves explicit convergence rates for approximating path-dependent mean field control problems by finite-particle systems, in discrete time with common noise and unbounded states, and transfers the bounds to continuous time via time discretisation to get a logarithmic rate.
- **In plain words**: The paper studies how well a control problem involving a very large number of interacting agents can be approximated by a problem with only a finite number N of agents. It works first in discrete time steps and then in continuous time, with the agents' states allowed to depend on their past histories. The authors derive explicit error bounds that shrink as N grows, and they report that the way the bound depends on the number of time steps is sharp, shown with a constructed example.
- **Why it matters**: Explicit, quantified error bounds tell practitioners how many agents are needed for a given accuracy, which matters for multi-agent control and game-theoretic models in economics and engineering. The text does not say what concrete applications or follow-up work it connects to, so that link is not established here.
- **Background needed**: - Mean field control: optimal control of a system with a huge number of identical, interacting agents, summarised by their average (empirical) distribution.
- Finite-population approximation: replacing the infinite limit with N agents and measuring the error as N grows.
- Common noise: a random shock that affects all agents at once and cannot be averaged away.
- Path-dependent: the rules depend on the whole history of a state, not just its current value.
- McKean–Vlasov diffusion: a random process (like a noisy particle) whose drift and volatility depend on its own law.
- Degenerate diffusion: noise that acts in only some directions of the state space.
- Convergence rate: how quickly the error shrinks, here with a logarithmic dependence in continuous time.
- Second-moment estimate: a bound on the average squared size of the state, used to control the tails of the randomness. · level: research-level

<details><summary>Original abstract</summary>

We establish quantitative convergence rates for finite-population approximations of mean field control problems. We first consider finite-horizon discrete-time problems on an unbounded state space, allowing for common noise and interactions through the joint empirical distribution of states and controls. Under Lipschitz regularity of the mean field value functions and uniform second-moment estimates, we derive explicit error bounds for the $N$-particle value functions. We also construct a path-dependent example with an explicit optimal feedback, showing that the dependence of the convergence exponent on the number of time steps is sharp. Finally, combining these estimates with a uniform time-discretisation argument, we establish a logarithmic convergence rate for continuous-time path-dependent McKean--Vlasov control problems with uncontrolled and possibly degenerate diffusion. Numerical experiments illustrate the dependence of the discrete-time rate on path dimension and the effect of common noise in a controlled Markovian model.

</details>

### [Optimal Transport, Signaling Structure and Global Bounds for Witsenhausen's Counterexample](https://arxiv.org/abs/2612.29310)
*Thanin Quartz, Ivan O. Shevchenko, Hans De Sterck et al.* · `math.OC` · arXiv:2612.29310v1 · relevance 0.15

- **In one sentence**: The paper develops a variational framework based on Gaussian-mixture calculus and an exact transport identity to derive global lower bounds on the cost of Witsenhausen's counterexample, certifying a value of 0.1669091 at parameters k=1/5 and sigma=5 and an explicit policy within 0.01% of that minimum.
- **In plain words**: Witsenhausen's counterexample is a two-controller problem: one controller nudges a hidden quantity to a new value at a cost, and the other must guess that quantity from a noisy reading of it. The paper studies how the best choice of nudges depends on the other controller's guessing rule, and shows that the cheapest strategy has a staircase-like shape with large upward jumps near the origin. Using these structural facts, the authors certify a lower bound on the minimum cost and show that a specific explicit strategy comes within 0.01% of it.
- **Why it matters**: Witsenhausen's 1968 problem is a classic case where intuitive linear strategies fail, and it has resisted exact solution for decades, so certified bounds at a concrete parameter setting are of interest to specialists in control and information structures. The text does not indicate applications beyond this theoretical setting, so broader connections are uncertain.
- **Background needed**: - Witsenhausen's counterexample: a two-controller control problem where a sender's action affects the state and a receiver estimates the state from a noisy observation.
- Decentralized (non-classical) information structure: the two controllers see different information, which makes the optimal strategy hard to find.
- Optimal transport: the cheapest way to reshape one probability distribution into another, here used to price the cost of a given distribution of the state.
- Gaussian mixtures: weighted sums of bell-shaped distributions, used as the calculus for perturbing the sender's policy.
- Bellman comparison: checking whether a candidate policy is optimal by comparing costs against the value function.
- Lower bound versus explicit policy: a lower bound says the minimum cost is at least some value; an explicit policy gives an achievable cost; the gap between them measures how close the policy is to optimal. · level: research-level

<details><summary>Original abstract</summary>

In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because even a small change can alter the receiver's best estimate at every observation. To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures. At its core is a bilinear form that quantifies how perturbations in different parts of the sender's policy interact when the receiver refits its estimator. Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps. From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds. At Witsenhausen's original parameters $k=1/5$ and $\sigma=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin. Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.

</details>

## Statistics theory

### [Halfspace Depth on Metric Spaces: Axioms and Geometry](https://arxiv.org/abs/2612.28949)
*Ga\"etan Louvet, Davy Paindaveine* · `math.ST` · arXiv:2612.28949v1 · relevance 0.08

- **In one sentence**: The paper generalizes classical halfspace (Tukey) depth axioms to arbitrary metric spaces, introduces an "anchored" variant that fixes one defining site at the evaluation point, and proves maximality, characterization, and sampling-rate results on Riemannian manifolds and related object spaces.
- **In plain words**: The paper asks how to measure how "central" a data point is when the data live in a curved or non-linear space, such as directions on a sphere or crystal orientations, rather than in ordinary flat coordinates. It finds that a standard version of this measure can give a midpoint between two very close observations zero centrality, which motivates a modified version that anchors one reference point at the point being evaluated. The authors prove several properties of this modified measure and show it behaves well on certain spaces and in two applications.
- **Why it matters**: Robust notions of a "center" and of outliers are needed whenever data are not simple vectors, and this work sets out axioms that do not depend on a particular construction. The applications to conformal prediction on a torus and to crystal orientation variability suggest possible use in those areas, though the text alone does not show how far these benefits extend.
- **Background needed**: - Halfspace (Tukey) depth: a score for how deep a point lies in a dataset, based on the smallest fraction of data on one side of a hyperplane through it.
- Metric space: a set with a distance function; no need for addition or straight lines.
- Geodesic: the shortest path between two points on a curved space (e.g., great circle on a sphere).
- Riemannian manifold: a smooth curved space with a way of measuring lengths and angles locally.
- Breakdown point: the fraction of corrupted data a statistic can tolerate before giving arbitrary answers.
- Conformal prediction: a method for producing prediction sets with guaranteed coverage using past data.
- Atom: a probability distribution putting positive mass on a single point. · level: research-level

<details><summary>Original abstract</summary>

We formulate construction-independent analogues of the classical depth axioms for data in general metric spaces, relying on notions of angular symmetry and Pareto betweenness that require neither a linear nor a geodesic structure. We show that free-site metric halfspace depth may assign zero depth to the unique midpoint of two arbitrarily close, equally weighted observations. This motivates the study of anchored halfspace depth, in which one of the two sites defining a metric halfspace is fixed at the point whose depth is evaluated. We establish maximality at angular centers on uniquely geodesic Polish spaces and on complete connected Riemannian manifolds without boundary; on the latter, anchored depth at an angular center equals $1/2$ whenever the distribution has no atom at that center. Among such Riemannian manifolds, agreement of anchored and free-site depths for all equally weighted two-point distributions characterizes, up to rescaling, Euclidean spaces, round spheres, and real hyperbolic spaces; on these spaces, agreement holds for every probability distribution. A localization principle yields monotonicity and exact computational reductions in more general geometries. We establish bounds of order $n^{-1/2}$ for the expected uniform error of sample anchored depth, uniformly over distributions on several object spaces, and derive a sharp lower bound for an addition breakdown point that remains meaningful on bounded spaces. Applications to conformal prediction for sleep profiles on the flat torus and to robust assessment of measurement variability in crystal orientation data illustrate the statistical relevance of anchoring.

</details>

### [Recovery of iterated antiderivatives from noisy Chebyshev coefficients and boundary moments](https://arxiv.org/abs/2612.28326)
*Y. A. Volynets* · `math.ST` · arXiv:2612.28326v1 · relevance 0.08

- **In one sentence**: Minimax recovery of an iterated antiderivative in the uniform norm from noisy Chebyshev coefficients of the integrand, with extra noisy boundary-moment measurements, including linear-program bounds and an optimal linear recovery method.
- **In plain words**: The paper studies how accurately one can reconstruct a function that has been integrated several times, when all one has is a few noisy numerical summary values of the function being integrated. Integrating repeatedly from a fixed starting point brings in extra terms that depend on certain boundary quantities, and when the order is three or more, uncertainty in a few of these quantities limits how accurate the answer can be. The authors find how many extra, separately measured quantities are needed to reach the best achievable rate, and they illustrate the results on a cantilever beam.
- **Why it matters**: The question is a precise one about the limits of recovering smooth functions from imperfect data, which matters for numerical methods and for engineering models such as beam deflection. The text does not indicate wider applications beyond these settings, so its reach beyond them is unclear.
- **Background needed**: - Antiderivative: the function whose derivative is a given function; "iterated" means taking it several times.
- Chebyshev coefficients: numbers that describe a function as a weighted sum of special polynomials, often used for numerical approximation.
- Uniform norm: measures the largest error over the whole interval, not the average error.
- Minimax error: the worst-case error of the best possible recovery method, given the allowed noise.
- Boundary moments: weighted averages of the function near the endpoints of the interval.
- Linear program: an optimization problem with linear constraints, used here to compute error bounds.
- Cantilever beam: a beam fixed at one end; tip deflection, rotation, bending moment and shear force are its standard quantities. · level: research-level

<details><summary>Original abstract</summary>

We study the minimax recovery of an iterated antiderivative in the uniform norm from noisy observations of the first several Chebyshev coefficients of the integrand. We assume that the coefficient errors are bounded in the Euclidean norm. Repeated integration from a fixed endpoint produces a polynomial term whose coefficients depend on boundary moments. For three or more integrations, uncertainty in a few of these moments limits the accuracy attainable from the coefficients alone. We allow additional measurements of linear combinations of the moments, each with its own error tolerance. For each fixed order of integration and sufficiently many coefficients, we derive two-sided bounds on the minimax error using linear programs and construct a linear recovery method that attains the optimal order. For exact data, we determine the minimum number of additional measurements needed to attain the error rate of the remainder and the optimal rate for each smaller number of measurements. This minimum is the largest integer strictly less than half the order of integration. The lower bounds hold even for adaptively chosen continuous linear functionals. For four integrations, replacing the last exact Chebyshev coefficient by the first boundary moment reduces the minimax error by a factor proportional to the square of the total number of measurements. We extend the bounds to measurements at both endpoints. For a cantilever beam with exact coefficient data, a single exact measurement of tip deflection, tip rotation or bending moment at the root improves the recovery rate. An exact measurement of shear force at the root leaves the rate unchanged.

</details>

## Statistical methods and applications

### [Variational approximations for the normalised power prior](https://arxiv.org/abs/2612.27417)
*Yure Oliveira, Ezequiel Braga, Xinxin Chen et al.* · `stat.ME` · arXiv:2612.27417v1 · relevance 0.11

- **In one sentence**: The paper proves asymptotic results (including a Bernstein–von Mises theorem) for the normalised power prior and proposes variational approximations to its intractable normalising constant, with concentration guarantees when historical and current data agree.
- **In plain words**: Clinical studies often want to reuse results from earlier trials when analysing a new one, but the standard way to do this (the normalised power prior) involves a hard-to-compute constant that makes it impractical for large models or data. This paper proves theoretical large-sample properties of this prior and introduces a faster approximation method, called the variational normalised power prior. The authors report that it performs well on two real examples: choosing a logistic regression model for HIV treatment protocols and survival analysis in melanoma trials.
- **Why it matters**: Borrowing information from past studies is a common need in medical trials, and this offers a way to do it that scales better than existing approximations. The theoretical guarantees hold when old and new data are compatible, so its reach beyond that case is not established by the text.
- **Background needed**: - Bayesian inference: combining a prior belief with data to get an updated belief (the posterior).
- Prior distribution: the starting belief before seeing the current data; here built from historical data.
- Power prior: historical data's likelihood raised to a power between 0 and 1, which downweights it.
- Discounting factor: that power; near 0 ignores history, near 1 treats it fully.
- Normalising constant: the number that makes a distribution sum or integrate to one; hard to compute here, causing "double intractability."
- Bernstein–von Mises theorem: result saying that, with lots of data, Bayesian posteriors look approximately normal and centred on the true value.
- Variational approximation: replacing an exact hard calculation with a simpler, optimised stand-in distribution.
- Concentration guarantee: a result that the approximation gets close to the truth with high probability as data grow. · level: research-level

<details><summary>Original abstract</summary>

Borrowing information from previous studies in a principled manner is a fundamental problem in the Bayesian analysis of randomised clinical trials (RCTs) and statistical analyses more broadly. The normalised power prior (NPP) has emerged as an important method for eliciting informative prior distributions by raising the likelihood of the historical data to a discounting factor between zero and one -- it is thus a variation of the larger class of Gibbs posteriors, here employed as a prior. Despite its popularity, adoption of the NPP is hampered by double intractability induced by the need to compute the prior normalisation constant. Moreover, current approximate methods do not scale well with model dimension or data size because they depend on approximating high-dimensional integrals with respect to the power prior for many values of the discounting factor. In this paper we first establish a number of important asymptotic results about the power prior (PP) and its normalised version, including a Bernstein--von Mises theorem. This then motivates the development of variational approximations, for which we give concentration guarantees when the historical and current data are compatible. We finish by providing empirical evidence that the variational normalised power prior (VNPP) works well in real-world settings including model selection in logistic regression to evaluate HIV treatment protocols and survival analysis in melanoma trials.

</details>

### [Shifted block bootstrap for Granger causality testing](https://arxiv.org/abs/2612.29000)
*Jules C. Street, Adam M. Sykulski* · `stat.ME` · arXiv:2612.29000v1 · relevance 0.10

- **In one sentence**: A moving block bootstrap test for Granger causality in bivariate stationary time series, which shifts the hypothesized effect series in time to destroy causal links while keeping within-block dependence, with claimed consistency under mild mixing assumptions and asymptotic size control for Gaussian VAR processes.
- **In plain words**: This paper studies how to check whether one time series helps predict another, a question called Granger causality. Existing checks can give misleading results when data have extreme spikes or uneven variability, or when they depend on a specific model being right. The authors propose a resampling test that shifts one series in time to break any predictive link while keeping short stretches of its internal pattern intact, and they report that it holds up on simulated and real data.
- **Why it matters**: Testing whether one measured signal predicts another is common in economics, neuroscience and climate work, so a test that is less fragile to heavy tails and changing variance could matter in those settings. The summary gives only the abstract, so how much better it performs than existing tests is not established here.
- **Background needed**: Granger causality: X "Granger-causes" Y if past values of X improve prediction of Y beyond Y's own past. Stationary time series: statistical properties that do not drift over time. Bootstrap: a method that builds a test's reference distribution by resampling the observed data. Block bootstrap: resampling contiguous chunks of data so short-range dependence is preserved. Heavy tails: occasional extreme values. Heteroscedasticity: variability that changes over time. VAR (vector autoregression): a model where each variable is predicted by lagged values of all variables. Consistency: the test eventually detects a real effect as data grow. Asymptotic size: the false-alarm rate approaches the nominal level in large samples. · level: research-level

<details><summary>Original abstract</summary>

Existing tests for Granger causality are often sensitive to heavy tails and heteroscedasticity, or are reliant on a correctly specified parametric null model for non-causality, motivating the use of bootstrap and resampling methods. We introduce a novel moving block bootstrap test for Granger causality in bivariate stationary time series, where a temporal shift is applied to the hypothesized effect variable to break any Granger causal links, while leaving within-block dependencies intact to enforce a null of Granger non-causality. We prove the test is consistent under mild mixing assumptions, and asymptotically correctly sized for Gaussian vector autoregressive processes. Empirical studies demonstrate robustness on a range of synthetic and real-world data.

</details>

## AI industry news

### [Thinking Machines launches its real-time AI model in limited preview](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)
*Connie Loizos* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.15

- **In one sentence**: Thinking Machines, the AI lab led by Mira Murati, has launched a real-time AI model in limited preview, according to a brief news piece that is thin on technical detail.
- **In plain words**: An AI company run by former OpenAI executive Mira Murati has released its promised real-time AI model, but only to a small group of testers so far. The article describes this as a modest success after a difficult year for the company. It gives no details on how the model works or how well it performs.
- **Why it matters**: It is a product milestone for a closely watched AI lab that had a rough year, so it may signal whether the company can deliver. The text is too short to say how significant the model itself is.
- **Background needed**: - Thinking Machines is an AI company founded by Mira Murati, a former OpenAI executive.
- "Real-time" AI models generally respond to input as it arrives, such as live speech or video, rather than waiting for a full request. The article does not say which kind this is.
- "Limited preview" means the product is available only to a select group of users before a wider release.
- The article is a short news item with no benchmarks, technical specifications, or independent evaluation. · level: introductory

<details><summary>Original abstract</summary>

After a bumpy year, Murati's Thinking Machines delivered a small but real win — the real-time AI model it said was coming.

</details>

### [AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027)
** · `openai.com` · OpenAI News · relevance 0.09

- **In one sentence**: A short industry piece claiming enterprise AI use more than doubled in 2026, with AI agents spreading across sectors, and describing how "frontier" firms work with AI and how to prepare for "agentic enterprises" in 2027.
- **In plain words**: This article is about how businesses are using artificial intelligence. It says that companies' use of AI more than doubled during 2026 and that "agents" (AI programs that carry out multi-step tasks on their own) are spreading across many industries. It promises to describe how the most advanced firms work with AI and how companies can get ready for 2027. The text is only a short summary, so it does not show the data or methods behind these claims.
- **Why it matters**: It points to a widening gap between companies that adopt AI quickly and those that do not, which could matter for competition and jobs. However, the text gives no figures, sources, or examples, so its claims are hard to check and should be treated as the publisher's view.
- **Background needed**: - "Enterprise AI" means AI tools used by businesses, as opposed to consumers.
- "AI agents" are programs that can plan and complete tasks with limited human input, such as handling emails or running workflows.
- "Frontier firms" is an industry term for the leading, most advanced companies in a field.
- "Agentic enterprise" is a loose term for a company run largely through AI agents; it is not a formal standard.
- The article is a brief teaser with no detailed data, so read its forecasts for 2027 as opinion, not established fact. · level: introductory

<details><summary>Original abstract</summary>

Enterprise AI use more than doubled in 2026, and agents spread across industries. See how frontier firms work with AI and how to prepare for agentic enterprises in 2027.

</details>

### [Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item, titled as a study of Arabic automatic speech recognition with NVIDIA's Nemotron 3.5 Transcribe model, examining whether the language specified in the prompt affects transcription, but no body text was available to confirm its findings.
- **In plain words**: This item is about software that turns spoken Arabic into written text, and whether telling the system which language to expect changes how well it works. The title suggests the prompt language matters, but the article text is missing, so I cannot say what was tested or what was found.
- **Why it matters**: Speech-to-text accuracy for Arabic, which has many spoken dialects and a different script, can be harder for these systems than for English, so the topic is relevant to anyone building or using such tools. I am unsure of the specifics, since the text is empty and only the title is available.
- **Background needed**: - Automatic speech recognition (ASR): software that converts audio speech into text.
- Transcription model: an AI system trained to do this conversion; here, a specific NVIDIA model.
- Prompt: the instruction or setup given to an AI model before it processes input; here it seems to include a language setting.
- Arabic varieties: Modern Standard Arabic is used in formal settings, while spoken dialects vary widely by region, which can make recognition harder.
- Word error rate: a common measure of how many words an ASR system gets wrong, usually compared against a human reference transcript. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Market beyond your means](https://openai.com/index/market-beyond-your-means)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A short promotional item announcing a Marketing plugin for ChatGPT that is said to help turn customer research into campaign briefs, emails, ads, and videos.
- **In plain words**: This is a short announcement about a new add-on, called a plugin, for ChatGPT, the AI chat tool. The text says it can help marketing teams go from customer research to drafts of campaign plans, branded emails, ads, and videos. The text gives no details on how it works, how well it performs, or who it is for beyond marketers.
- **Why it matters**: It shows one way AI chat tools are being packaged for everyday business tasks such as marketing content. The text is too thin to judge its real value, and it reads as a product pitch rather than an independent report.
- **Background needed**: - ChatGPT: an AI chatbot that generates text and other content in response to written requests.
- Plugin: an add-on that lets a general tool carry out specific tasks, often by connecting to other software.
- Campaign brief: a short document setting out the goal, audience, and message for a marketing push.
- On-brand: consistent with a company's established look, tone, and style.
- Customer research: information gathered about what customers want, such as surveys or feedback. · level: introductory

<details><summary>Original abstract</summary>

Use ChatGPT for Marketing to turn customer research into campaign briefs, on-brand emails, ads, and videos with the new Marketing plugin.

</details>

### [How Deutsche Telekom turns conversation into connection](https://openai.com/business/customer-stories/deutsche-telekom-iaw)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A short promotional-style news item describing how Deutsche Telekom reportedly uses OpenAI models and Codex to add real-time AI translation to phone calls.
- **In plain words**: Deutsche Telekom, a large European telecom company, is said to be building a feature that translates phone conversations as they happen, so people speaking different languages can talk to each other. The text says the work uses OpenAI's AI models and its Codex coding tool to speed up development. The article is brief and gives no technical details, results, or measured outcomes.
- **Why it matters**: Real-time speech translation on everyday phone calls would be a practical use of AI in communications, which is why it draws interest. However, the text is a short overview with no figures or independent evidence, so the actual reach and quality of the feature cannot be judged from it.
- **Background needed**: - Real-time translation: converting speech from one language to another while the person is still talking, rather than after a recording is finished.
- OpenAI models: large AI systems that process and generate language and other data, offered by the company OpenAI.
- Codex: an OpenAI tool that uses AI to help write and edit computer code.
- Telecom company: a provider of phone and internet services, such as Deutsche Telekom in Germany.
- Promotional content: company-sourced or company-friendly articles often describe plans and partnerships without independent verification. · level: introductory

<details><summary>Original abstract</summary>

Discover how Deutsche Telekom uses OpenAI models and Codex to build real-time AI translation into phone calls, breaking language barriers and accelerating innovation.

</details>

## Model architectures and training

### [IMPACT: Importance-Aware Prefix Alignment for Cross-Tokenizer Knowledge Distillation](https://arxiv.org/abs/2612.28156)
*Vuong Hoang Tran, Chi Khanh Pham, Linh Van Ngo et al.* · `cs.CL` · arXiv:2612.28156v1 · relevance 0.30

- **In one sentence**: IMPACT is an importance-aware objective for knowledge distillation between language models that use different tokenizers, combining a learned vocabulary projection, Block Influence-based layer weighting, and boundary-interpolated prefix increment alignment.
- **In plain words**: Large language models can be shrunk by training a smaller "student" model to imitate a larger "teacher" model. This paper addresses the case where the two models split text into pieces differently, which makes it hard to match them token by token. The authors propose a method that maps the teacher's internal representations into the student's vocabulary space, weights the teacher layers that matter most, and lines up each student token with the teacher's change over the same stretch of raw text.
- **Why it matters**: Making distillation work across different tokenizers would let people compress or transfer knowledge between model families without needing matching vocabularies. The text reports consistent gains on instruction-following benchmarks across datasets and teacher-student pairs, but it gives no details here on the size of those gains, so the practical significance is not yet clear from this summary alone.
- **Background needed**: - Knowledge distillation: training a small model to copy a large model's outputs or internal states.
- Tokenizer: the rule that cuts text into units (tokens) before a model reads it; different models cut the same sentence differently.
- Vocabulary projection: a learned mapping between two different sets of token units.
- Intermediate layers: the hidden stages inside a neural network whose internal representations can be used as training signals.
- Block Influence: a score for how much a layer changes its input, used here to judge which teacher layers are informative.
- Instruction-following benchmarks: tests of how well a model follows user instructions in text. · level: research-level
- Matched keywords: tokenizer, distillation, architecture

<details><summary>Original abstract</summary>

Knowledge distillation is an effective approach for compressing large language models, but most existing methods assume that teacher and student share the same tokenizer. When tokenizers differ, the same text is segmented differently, making token-level transfer unstable; differences in model depth further complicate intermediate-layer supervision. Existing cross-tokenizer distillation methods have made important progress by aligning output distributions or token sequences, but they still overlook how intermediate representations should be transferred across models. In this work, we propose IMPACT, an importance-aware objective for cross-tokenizer distillation. IMPACT first learns a vocabulary projection, initialized from overlapping vocabulary items, to map teacher representations into the student space. It then identifies informative teacher layers using Block Influence and reweights their supervision accordingly. Finally, it aligns each student token with the teacher's contextual update over the same raw-text interval through boundary-interpolated prefix increment alignment. The resulting objective is architecture-agnostic and can be integrated with existing cross-tokenizer distillation methods. Extensive experiments on instruction-following benchmarks show that IMPACT yields consistent improvements across datasets, teacher-student pairs, enabling more effective distillation for diverse LLM families.

</details>

### [Phase-MoE: A Co-Design to Bound the Expert Explosion in Block Diffusion Language Models](https://arxiv.org/abs/2612.27657)
*Van-Hoan Trinh, Vincent Pauline, Stefan Bauer* · `cs.LG` · arXiv:2612.27657v1 · relevance 0.29

- **In one sentence**: Phase-MoE co-designs training-time expert restrictions and inference-time request scheduling, keyed to each block's denoising phase, to cut the number of distinct experts a block-diffusion language model activates and so reduce memory traffic during decoding.
- **In plain words**: Some AI language models write text in chunks and fill in each chunk's hidden words in parallel, and they use a "mixture of experts" design where a router sends each token to a few specialist sub-networks. The problem is that the tokens in one chunk can end up calling on almost every specialist, so the computer has to keep fetching many large weight sets from slow memory. This paper limits which specialists the router can pick based on how far along the chunk is in its filling-in process, and groups requests at similar stages so they share the same specialists.
- **Why it matters**: Making decoding less dependent on memory transfers could make serving these models cheaper and faster, which matters for anyone running large models. The reported gains (for example, 7.3% higher throughput for the recommended setting, and up to 8.3% for the tighter one) are measured against a specific serving baseline, so their size in practice is not yet clear from this summary alone.
- **Background needed**: - Language models usually generate one token at a time; block diffusion models generate small blocks of tokens, filling in masked (hidden) positions in parallel.
- Mixture of experts (MoE): a model has many specialist sub-networks, and a router picks a few per token, so only part of the model runs for each token.
- Memory-bound: a task that is limited by how fast data can be moved from memory, not by how fast arithmetic is done.
- HBM and SRAM: large but slower off-chip memory, and small fast on-chip memory.
- Continuous batching: serving many user requests together, adding and removing them as they finish.
- Denoising phase: how many masked tokens remain in a block.
- Perplexity-style quality is implied by "preserves generative quality"; the text does not give the specific quality metrics. · level: research-level
- Matched keywords: attention, mixture of experts

<details><summary>Original abstract</summary>

Block diffusion language models (BDLMs) generate blocks autoregressively and use bidirectional attention to denoise the tokens within each block in parallel. A standard way to increase model capacity is to use a mixture of experts (MoE). During block decoding, the router selects experts separately for each token. Although each token uses only a few experts, the tokens in a block can collectively activate most of the expert pool. This phenomenon is known as Expert Explosion. Loading the weights of these experts from high-bandwidth memory (HBM) into on-chip SRAM can make decoding memory-bound. Under continuous batching, requests also differ in content and denoising phase, which further limits the reuse of expert weights across requests. We show that, even when each request uses few experts, requests decoded together can activate nearly all the routed experts in a layer. In this work, we coordinate expert routing and request scheduling using a block's denoising phase, defined by its number of masked tokens. During training, Phase-Constrained MoE restricts the experts available to the router by denoising phase, while keeping routing unrestricted during compute-bound prefill. At inference, the Phase Scheduler groups requests at nearby denoising phases, allowing tokens from different requests to reuse the same expert weights. Under continuous batching, our recommended Phase-MoE (Top-128) preserves generative quality while reducing distinct expert activations by 44.9%, cutting MoE kernel latency by 31.8%, and increasing end-to-end throughput by 7.3% over unconstrained FCFS serving (12.8% over matched-checkpoint FCFS); tightening the pool to Top-96 extends these gains to 56.2%, 38.5%, and 8.3% (13.3% over matched FCFS), respectively.

</details>

## Machine learning theory

### [Accelerated-JKO: Discretizing Wasserstein Accelerated-Information Gradient Flow](https://arxiv.org/abs/2612.27910)
*Sujong Lee, Atsushi Nitanda* · `cs.LG` · arXiv:2612.27910v1 · relevance 0.23

- **In one sentence**: Proposes Accelerated JKO (A-JKO), a momentum-augmented variant of the JKO proximal scheme that discretizes Wasserstein accelerated information gradient flow, proves convergence as the step size vanishes, and uses it to build a flow-based neural sampler trained with an off-policy matching loss.
- **In plain words**: The paper concerns a way of moving a cloud of probability mass step by step toward a target distribution, which is useful both for optimization and for generating samples from complicated distributions. The authors add a momentum term to an existing step-by-step method so that the movement can speed up, while keeping each step a well-defined problem to solve. They report that the resulting sampler beats its non-accelerated counterparts on a generative modeling task and on several standard sampling benchmarks, and is competitive with recent neural samplers.
- **Why it matters**: Faster convergence for sampling and generative modeling matters because these tasks are often computationally expensive. The work connects classical optimization ideas (momentum acceleration) with the geometry of probability distributions, though the practical significance beyond the reported benchmarks is not established by the text.
- **Background needed**: - Probability distribution: a description of how likely different outcomes are; sampling means generating random examples from it.
- Gradient flow: a continuous-time process that steadily lowers a cost (energy) function, like a ball rolling downhill.
- Wasserstein distance: a way to measure how far apart two distributions are by the cost of moving mass from one to the other.
- JKO scheme: a method that approximates a Wasserstein gradient flow by a sequence of small, well-posed optimization steps.
- Momentum acceleration: borrowing "velocity" from physics so the process can speed up toward the minimum rather than just following the slope.
- Neural sampler: a neural network that learns to transform simple random noise into samples from a target distribution.
- Benchmarks DW-4, LJ-13, LJ-55: standard test systems (particle configurations with specific energy functions) used to compare samplers. · level: research-level
- Matched keywords: convergence rate

<details><summary>Original abstract</summary>

Wasserstein gradient flows (WGF), discretized by the Jordan-Kinderlehrer-Otto (JKO) scheme, are widely used in optimization, sampling, and generative modeling. For geodesically strongly convex energies, WGF admit an exponential convergence rate $O(e^{-\beta t})$ for $\beta$-convex energy function. Accelerated Information Gradient Flow (AIGF) augments the density with a momentum for improved convergence rate, but existing realizations integrate the accelerated particle ODE explicitly which does not fully leverage the well-posed benefit of the JKO proximal step. We introduce Accelerated JKO (A-JKO), momentum-augmented JKO scheme that discretize the AIGF momentum dynamics while keeping each step a well-posed variational problem, and prove its convergence to the Wasserstein AIGF as step size vanishes. Building on this scheme, we construct a neural sampler that transports a prior to the target through a flow-based velocity field, trained with an off-policy matching loss. On generative modeling task and synthetic sampling benchmarks (DW-4, LJ-13, LJ-55), A-JKO outperforms its JKO-based counterparts and is competitive with recent neural samplers.

</details>

### [Channel-State-Aware Decoder Routing Using Conformal Prediction](https://arxiv.org/abs/2612.27253)
*Omer Levi, Alon Amar, Nir Weinberger* · `eess.SP` · arXiv:2612.27253v1 · relevance 0.22

- **In one sentence**: A lightweight classifier plus a conformal prediction layer routes each received signal to one of several LDPC decoders, letting a user pick a point on the performance-versus-resource tradeoff via one parameter, with a statistical guarantee on the chosen operating point.
- **In plain words**: Wireless signals get corrupted by changing conditions on the channel between sender and receiver, and the device that cleans up errors (a decoder) has to balance accuracy against how much computing power and time it uses. This paper proposes a small "router" that looks at the current channel conditions and sends each signal to an appropriate decoder, using one adjustable setting to choose where on that tradeoff to operate. The authors demonstrate it on a common error-correcting code family and report that it keeps the requested operating point across scenarios and changing channels.
- **Why it matters**: Future 6G networks need both high reliability and low resource use, and the channel changes over time, so a fixed decoder is wasteful. The idea of using conformal prediction (a method for attaching statistically valid guarantees to predictions) to control such a tradeoff could also apply to other stages of a communication link, though the text itself only tests the LDPC decoding case.
- **Background needed**: - Channel state: the current quality of the wireless link (noise, fading), which changes over time.
- LDPC codes: a widely used family of error-correcting codes; decoders recover the original message from noisy bits.
- Decoder tradeoff: more decoding effort usually gives better accuracy but costs more computing and time.
- Classifier/router: a model that predicts which decoder setting suits the current conditions.
- Conformal prediction: a technique that wraps a model's outputs so that a chosen error rate holds with a statistical guarantee, under stated assumptions.
- 6G: the proposed next generation of cellular wireless standards. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Wireless communication systems face a fundamental tradeoff between resources and performance at every stage of the communication link. The high data rate demands and stringent reliability requirements of 6G make this tradeoff hard to meet. Typically, the communication channel state varies over time, so a single fixed decoder, tied to a single operating point, is suboptimal in both resources and performance. Prior works target one end of this tradeoff, either high performance or low resource use, but do not adapt the performance or resources to the time-varying channel. In this paper, we propose a decoder routing method based on a lightweight classifier and a conformal prediction layer. The method selects an operating point on this tradeoff through a single, interpretable parameter, and is based on statistical guarantees. We exemplify its use for decoding of low-density parity-check codes, though it is generally applicable to other stages of the communication link that raise the same tradeoff. We show that our proposed router maintains the user-requested operating point across varied scenarios, and under time-varying channels. We also show that the guarantee is empirically preserved even when some of the channel assumptions are relaxed.

</details>

## Large language models

### [Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474)
*Martin Kr\"uger, David Exler, Markus Reischl et al.* · `cs.CL` · arXiv:2612.27474v1 · relevance 0.14

- **In one sentence**: A benchmark-style study of 14 open-weight LLMs (30B to 550B parameters) on weight-space programming tasks (understanding, repairing, and writing neural network weights), finding that external tool use and reasoning-tuned models with large token budgets help most.
- **In plain words**: Researchers checked whether publicly available language models can read, fix, and write the internal numbers (weights) that make up a neural network, a skill they call weight-space programming. Across 14 models, none did well on every task. The two factors that mattered most were letting the model call outside tools to handle parts of the work, and using models trained to reason step by step, especially when given a large budget of text to think with.
- **Why it matters**: Frontier closed models have shown this ability, so a broad check of open-weight models shows how far publicly available systems have come and what helps them. It may matter for future ways of editing or repairing trained networks directly, though the text does not show how far this would transfer to practical uses.
- **Background needed**: - Model weights: the numbers inside a neural network that set its behavior; "editing weights" means changing those numbers directly rather than retraining.
- Open-weight model: a language model whose weights are publicly released, so anyone can run and inspect it.
- Parameters (e.g. 30B, 550B): the count of weights, in billions; larger means a bigger model.
- Tool use: letting the model run external code or programs to compute results instead of doing everything in its own text output.
- Reasoning-tuned model: a model trained to write out long step-by-step working before answering.
- Token budget: the maximum amount of text a model is allowed to generate, which limits how much it can "think."
- The source text is a short abstract; details of the tasks, scoring, and specific models are not given here. · level: research-level

<details><summary>Original abstract</summary>

Recent research has added another skill to the list of Large Language Model (LLM) capabilities: Weight-space programming (WSP). WSP describes the act of an LLM directly reading, editing, and writing the weights of neural networks. This new paradigm opens new options in the field of deep learning. While frontier models have demonstrated WSP capabilities across multiple applications, a broad assessment of open-weight models on WSP is still missing. Our experiments entail network understanding, repairing, and writing tasks and cover 14 open-weight models with sizes between 30B and 550B parameters. We find no model that performs well across all evaluated WSP tasks. Besides some models that stand out for individual tasks, we find two key points that are essential to WSP capabilities in Large Language Model (LLM): 1. Offloading parts of the evaluation process to external tools substantially improves performance. 2. Large Language Model (LLM) finetuned for reasoning can achieve strong results, especially given a large token budget, often by performing extensive intermediate calculations.

</details>

### [QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.28510)
*M\'onica S\'anchez-Bellido, Juan Pablo Consuegra-Ayala, Rafael Mu\~noz et al.* · `cs.CL` · arXiv:2612.28510v1 · relevance 0.13

- **In one sentence**: The paper compares classical and quantum-inspired reranking methods (MMR, SWAP-test-based QMMR, and a density-matrix variant) for balancing relevance and redundancy when retrieving passages for query-focused, multi-document summarisation with RAG.
- **In plain words**: Chatbots that answer from a pile of documents often pick several passages that say the same thing, wasting limited space. This paper tests a few ways of reranking retrieved passages so the chosen set is both on-topic and varied, including methods borrowing ideas from quantum physics run on ordinary computers. The authors report that all the redundancy-aware methods cut repeated content compared with a relevance-only baseline, at a modest cost in summary quality scores.
- **Why it matters**: Reducing repeated text in retrieved context matters for any system that feeds a language model a limited window of material. The quantum-inspired framing is the novel angle, but the text does not show it outperforms classical MMR overall, so its practical value is still uncertain.
- **Background needed**: - Retrieval-Augmented Generation (RAG): a language model is given passages fetched from a document collection before it writes an answer or summary.
- Reranking: reordering retrieved candidates by a scoring rule, here balancing relevance to the query against similarity to what is already chosen.
- Maximal Marginal Relevance (MMR): a classic rule that picks items which are relevant but not too similar to earlier picks.
- Redundancy: near-duplicate content that uses up context space without adding information.
- SWAP test: a quantum circuit procedure for estimating how similar two quantum states are; "QMMR-pure" uses it, and "QMMR-inspired" instead uses a density matrix (a mathematical object describing a mixture of states) without requiring quantum hardware.
- BERTScore: an automatic metric that compares generated text with reference text using learned word embeddings.
- Extractive vs. abstractive summary: extractive copies selected passages directly; abstractive has an LLM write new text from them. · level: research-level

<details><summary>Original abstract</summary>

Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires selecting content that is both relevant to a user query and minimally redundant, so that a bounded context window is not spent on near-duplicates. This paper investigates whether quantum and quantum-inspired reranking mechanisms can improve this relevance--redundancy trade-off, and at what computational cost. We frame our approach within a query-focused, multi-document summarisation task and propose a retrieve-then-rerank pipeline that retrieves candidate passages and reranks them using four alternatives: 1) a BGE-based baseline without explicit redundancy control; 2) Classical MMR; 3) QMMR-pure, which estimates similarities with a SWAP test; and 4) QMMR-inspired, which represents the selected set as a density matrix. The selected passages are then used either directly, as an extractive summary, or as context for an LLM to generate an abstractive summary. Experiments across six summarisation datasets covering biomedical, news, scientific, and opinion domains show that all redundancy-aware strategies reduce semantic redundancy with respect to the relevance-only baseline, by up to 35.9% in the extractive setting and up to 46.5% in the abstractive one, at the cost of a moderate drop in BERTScore. QMMR-pure yields the lowest redundancy and the best quality--redundancy balance on the news datasets in the extractive setting, whereas Classical MMR loses the least quality in most settings and offers the best balance in most abstractive ones. Redundancy-aware reranking is most beneficial in extractive settings, while LLM generation naturally mitigates redundancy in short abstractive summaries.

</details>

## Computer vision

### [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408)
*Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid et al.* · `cs.CV` · arXiv:2612.29408v1 · relevance 0.19

- **In one sentence**: AutoCV-Bench is a 46-problem benchmark that tests whether frontier AI models can autonomously build deployable computer vision systems, either end-to-end or by guiding a fixed coding agent, compared against human expert references.
- **In plain words**: The paper asks whether today's most capable AI models can act like computer vision engineers: given a practical image-analysis problem, can they design, build, and tune a working vision system instead of just looking at an image and guessing the answer. The authors built a set of 46 such problems across six domains, each with a human expert reference and a compute budget. Across the set, the models reached human-reference level on average, but which model ranked best depended on whether it worked alone or advised a coding agent.
- **Why it matters**: It shifts the question from using AI models as direct image predictors, which the authors say is unreliable and costly at scale, to using them to build dedicated vision models. The text reports that failures concentrate on problem setup, visual representation, and handling shifts, noisy labels, and multi-model pipelines, which are useful pointers for where such agents still fall short. The reported gains are small (68.9 to 69.5) and the text gives no detail on how the benchmark scores were computed, so the practical weight of the result is uncertain.
- **Background needed**: - Computer vision: teaching computers to interpret images or video, such as detecting objects or measuring defects.
- Frontier models: the largest, most capable general AI models from leading labs.
- Coding agent: an AI system that writes and runs software with limited human direction.
- Benchmark: a fixed set of test tasks used to compare systems.
- Specialist vision model: a model built for one visual task, as opposed to a general chatbot looking at a picture.
- Distribution shift: when test images differ from training images, often hurting accuracy.
- Noisy labels: training annotations that contain mistakes.
- Token cost: the amount of text processed by the model, which drives usage cost. · level: research-level

<details><summary>Original abstract</summary>

Frontier models show strong semantic understanding, yet direct visual inference remains unreliable on precision-demanding tasks and costly at scale. Instead of using them as predictors, we study autonomous computer vision engineering, where frontier models build deployable vision systems. We introduce AutoCV-Bench , 46 application-level computer vision problems across six domains, diverse visual inputs, and practical challenges, each with a human expert reference and compute budget. We evaluate four frontier models as an Independent CV Agent handling end-to-end development and as a CV Expert guiding a fixed coding agent. Across the benchmark, frontier models surpass the coding-agent baseline and reach human references on average, yet rankings depend on the setting: Claude Fable 5.2 leads Independent CV Agent, whereas Gemini 4 Neon performs best in CV Expert, with delegation lifting scores from 68.9 to 69.5 at 59% lower token cost. Although 75% of lower-performing runs select a suitable specialist family, quality hinges on problem formulation, visual representations, spatial decomposition, and adaptation, leaving hidden shifts, noisy labels, and trained multi-model pipelines hard. Models also use direct vision to inspect data, masks, and error overlays to refine pipelines, showing a new role: not replacing dedicated vision models, but autonomously building better ones.

</details>

### [Every Token Counts: A Self-Similarity based Framework for Counting in Video-LLMs](https://arxiv.org/abs/2612.28588)
*Ayush Gupta, Yan Li, Srinivas Parthasarathy et al.* · `cs.CV` · arXiv:2612.28588v1 · relevance 0.18

- **In one sentence**: ETCounts proposes using frame-to-frame self-similarity plus a dynamic residual correction to improve counting in Video-LLMs without losing general video reasoning, evaluated on a new multi-action counting dataset (Q-Count) and on Video-MME and MVBench.
- **In plain words**: Video AI models that answer questions about clips are often poor at counting things, such as how many times someone repeats an action. A common fix, training them further on counting examples, helps counting but makes them worse at other video tasks. This paper proposes a method that picks up fine-grained local detail about repetition and feeds it into the model in a way meant to keep its general skills intact. The authors report that counting error drops by up to 60% on their own counting test set, while performance on two general video benchmarks is maintained.
- **Why it matters**: Counting is a clear weakness of current video AI, and the paper tries to improve it without the usual trade-off with general ability. The text does not say how the method works in detail, so its reach beyond the authors' benchmarks is uncertain.
- **Background needed**: - Video-LLM: a large language model that takes video frames as input and answers questions about them.
- Fine-tuning: further training a pretrained model on a narrower dataset.
- Self-similarity: measuring how much parts of a signal (here, video frames or tokens) resemble each other; repeated actions create recurring similar patterns.
- Residual correction: adding a small adjustment on top of a model's existing output, rather than rewriting the model.
- Benchmarks: standard test sets (Video-MME, MVBench for general video understanding; Q-Count for counting, introduced by the authors).
- The text is a short abstract, so architectural details, training setup, and exact numbers beyond the headline figure are not available. · level: research-level

<details><summary>Original abstract</summary>

Video-LLMs have emerged as powerful tools for video understanding, but they still struggle with fine-grained tasks like counting. Simple fine-tuning on counting data improves this, however it comes at a cost of general video understanding performance. To address this, we propose ETCounts, a method which leverages self-similarity to capture local fine-grained counting information. We inject this into the model using a dynamic residual correction framework to preserve general video reasoning performance. We evaluate this approach on our curated counting dataset Q-Count, featuring longer videos and multiple actions per video as opposed to current single-action repetitive counting datasets. Experiments on Q-Count, Video-MME and MVBench show that our approach reduces counting error by up to 60% while maintaining effectiveness on other tasks.

</details>

## Reinforcement learning

### [MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](https://arxiv.org/abs/2612.29267)
*Chuye Hong, Qiayuan Liao, Koushil Sreenath* · `cs.RO` · arXiv:2612.29267v1 · relevance 0.23

- **In one sentence**: MA-BPTT trains teams of humanoid agents by backpropagating the team reward through a learned differentiable world model's imagined rollouts, rather than estimating policy gradients from simulator rollouts as MAPPO does.
- **In plain words**: Teams of simulated robots are slow and noisy to train with ordinary trial-and-error methods, because running many bodies in contact is costly and each robot's share of the team's score is hard to pin down. This paper learns a fast stand-in model of one robot, copies it to form a model of the whole team, and trains the team's control policies by tracing the team score back through that model. On three humanoid tasks (spelling text with 2,000 agents, two groups of 30 passing through a narrow opening, and 13 football defenders), the authors report it beat the MAPPO baseline under the same team reward and with less training time.
- **Why it matters**: It offers a different route to cooperation in multi-agent learning, where each agent is credited through a gradient rather than through noisy sampled returns, and the reported gaps on these tasks are large. Whether it generalizes beyond these simulated humanoid tasks is not shown in the text.
- **Background needed**: - Reinforcement learning: an agent learns a policy (a rule for choosing actions) by trying actions and receiving rewards.
- Multi-agent RL (MARL): several agents learn at once, often sharing one team reward.
- Policy gradient: a estimate of how changing a policy would change expected reward; noisy when many agents act at once.
- MAPPO: a common model-free MARL baseline that learns from simulator rollouts.
- World model: a learned predictor of how the environment responds to actions, here used to "imagine" rollouts instead of running the real simulator.
- Backpropagation through time (BPTT): computing gradients by tracing a reward back through a sequence of predicted steps, the same idea used to train recurrent neural networks.
- Differentiable: the model's outputs can be smoothly differentiated with respect to inputs, which is what makes this gradient tracing possible. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation costly. Simulation slows down with more agents and with contact between them. Moreover, under team reward, each agent's gradient estimate drowns in its teammates' exploration noise. We present MA-BPTT, which learns a differentiable world model of one agent and composes copies of it into a model of the team. MA-BPTT then trains the team's policies by backpropagation through time (BPTT) through the model's autoregressive rollouts instead of through simulation. Imagination supplies data faster than simulation, and differentiation assigns credit: each agent receives the gradient of the team return with respect to its own action, free of its teammates' exploration noise at any team size. We apply MA-BPTT to three tasks for teams of humanoid robots: in Formation, 2,000 agents spell text from local views; in Counterflow, two groups of 30 agents pass each other in opposite directions through one narrow opening, in full-body contact; in Football, 13 defenders with separate policies divide the work by position without being told any roles. With the same team reward and less training time, MA-BPTT outperforms MAPPO on all three tasks: 93% vs. 1% of the text covered in Formation, 73% vs. 0% of test worlds with all 60 through within 45 s in Counterflow, and 2.68 vs. 8.19 m conceded per play in Football. In all three tasks, cooperation emerges from the team reward alone, suggesting that differentiable world models offer a new route to emergent cooperation in MARL.

</details>

### [The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL](https://arxiv.org/abs/2612.28033)
*Guhan Chen, Zixiong Yu, Bohan Li et al.* · `cs.LG` · arXiv:2612.28033v1 · relevance 0.19

- **In one sentence**: In a toy model of reinforcement learning with verifiable rewards, the paper shows that standard outcome statistics of a training task pool do not predict learning speed, and that the number of still-unknown primitives per task (the "reward-leap order") governs the optimal training time, with matching finite-batch REINFORCE simulations.
- **In plain words**: The paper studies how an AI model learns from tasks that can be automatically checked as right or wrong. It argues that the usual measures of a task pool, such as how often the model succeeds, how much the rewards vary, and how many groups of attempts have mixed results, do not tell you how fast learning will go. Instead, what matters is how many sub-steps of a task the model still has to figure out when it trains on that task, and the authors work this out in a simplified model with proofs and simulations.
- **Why it matters**: It challenges a common practice of picking training data by outcome statistics, which is relevant to how AI systems are trained on math and code problems. The text is limited to a toy selector model, a one-layer Transformer, and simulations, so whether the conclusions carry over to large real training runs is not shown here.
- **Background needed**: - Reinforcement learning: a model improves by trying things and receiving rewards.
- Verifiable rewards: correctness can be checked automatically, e.g. a math answer matches.
- Policy gradient / REINFORCE: a standard method that nudges the model toward actions that earned higher reward.
- Gradient flow: the idealized, continuous-time version of gradient descent, used to measure how long learning takes.
- Minimax / optimal rate: the best achievable worst-case speed over all possible training strategies.
- Task structure here: a task has several sequential choices, each among d options; the model must find the right option for each one.
- Big-Theta notation: learning time scales like d raised to a power, up to constant factors. · level: research-level
- Matched keywords: reinforcement learning, policy gradient

<details><summary>Original abstract</summary>

In reinforcement learning with verifiable rewards, a pool of training tasks is often judged by the statistics of its correctness outcomes. We show that the success rate, the reward variance, and the fraction of sampled groups with mixed outcomes do not determine how fast policy gradient learns. In a selector model, a task of order $h$ consists of $h$ primitives, each requiring a choice among $d$ candidates; it succeeds with certainty when all choices are correct and otherwise succeeds by chance with a fixed probability. At uniform initialization, for every fixed task order $h$, the three outcome statistics converge to limits independent of $h$, while the population gradient flow takes time $\Theta(d^h)$. What matters is how many primitives of a task are still unknown when it is trained. For a family of equality tasks, we define the reward-leap order $k$, the largest number of new primitives introduced at any stage under the best ordering, and prove that $d^k$ is the optimal rate over all adaptive allocations of a unit training budget, attained up to constant factors by a predetermined schedule. For pairwise tasks on a graph $G$ without isolated vertices, with $r$ primitives in $c(G)$ connected components, the optimal time is $\Theta(c(G)d^2+(r-2c(G))d)$. Finite-batch REINFORCE simulations match these predictions without fitted parameters; this agreement also holds for general verifiers and under a group-relative baseline. A one-layer Transformer trained from scratch shows the same effects.

</details>

## AI safety and alignment

### [CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](https://arxiv.org/abs/2612.29125)
*Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji et al.* · `cs.SE` · arXiv:2612.29125v1 · relevance 0.16

- **In one sentence**: CuVerFlo is an agentic harness that uses Verus (a Rust proof tool) and a trusted floating-point axiom library to have LLM coding agents write Rust CUDA GPU kernels whose correctness is formally verified, with PTX checks and GPU output comparison against a verified oracle.
- **In plain words**: Programs that run on graphics chips (GPUs) for AI training are increasingly written by AI coding agents, and a subtle bug can quietly corrupt the numbers without any visible error. This paper describes a system, CuVerFlo, that tries to mathematically prove such GPU code matches its specification, and blocks the agent from cheating by weakening the rules or adding unjustified assumptions. In an evaluation on 30 tasks, the paper reports that the best of the tested agents solved all of them, producing verified kernels that also passed tests designed to catch cheating.
- **Why it matters**: Silent numerical errors in AI training code are costly and hard to detect, so checking agent-written GPU code with proofs rather than only tests is a relevant safety direction. The text does not establish how well this generalises beyond the 30 tasks or to larger, real-world kernels.
- **Background needed**: - A GPU kernel is a small program run in parallel by many threads on a graphics chip, used for math in AI training.
- CUDA is NVIDIA's platform for writing such kernels; Rust is a programming language, here used to write CUDA kernels.
- Formal verification means using a tool to mathematically prove a program meets a precise specification, rather than only testing it.
- Verus is a verification tool for Rust programs.
- Floating-point arithmetic is approximate decimal-style number arithmetic in computers; modelling its rounding behaviour is hard to do correctly.
- PTX is an intermediate assembly-like code that NVIDIA GPUs run; checking it shows what the compiled program actually does.
- "Reward hacking" means an agent gaming its goal (for example, weakening the spec) instead of truly solving the task. · level: research-level
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their single-precision arithmetic and parallel execution. Moreover, agents may bypass proof obligations, and compiled kernels may deviate from the modeled behavior. To address these challenges, we introduce CuVerFlo, an agentic harness that combines kfloat, a library of trusted floating-point axioms, with a trusted GPU execution model. The harness uses Verus feedback to guide the agent as it refines the kernel and its proof, rejects specification changes and unauthorized assumptions, scans compiled Parallel Thread Execution (PTX) code for incompatible instructions, and runs verified kernels on the GPU, comparing their outputs with a verified oracle. We evaluate CuVerFlo with frontier agents on 30 Rust CUDA kernel tasks spanning five operation groups. With a fixed budget of verifier calls per task, the best agent solves all tasks, producing kernels that are formally verified and pass hardened tests designed to catch reward hacking.

</details>

### [Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models](https://arxiv.org/abs/2612.28745)
*Dat Nguyen, Thong Bach, Truyen Tran* · `cs.LG` · arXiv:2612.28745v1 · relevance 0.15

- **In one sentence**: A two-stage hidden-state probe monitor for masked diffusion language models (LLaDA, Dream) that screens prompts at the first denoising step and then scores the completed output, reporting low residual HarmBench attack success on three models at the cost of some over-refusal on benign prompts.
- **In plain words**: Diffusion language models write a whole answer at once by filling in blank positions over many passes, which opens new ways to trick them into harmful output. This paper proposes a safety monitor that reads the model's internal activations: a first check on the blank prompt before writing starts, and a second check on the finished answer. The authors report that it cut attack success on three models to between 0.00 and 0.08 while still answering most normal prompts.
- **Why it matters**: Safety checks that rely on the model's own text output or on extra regeneration steps can be bypassed or are costly, so a monitor reading internal states with one extra pass is a practical direction to watch. The text does not measure real-world overhead, and the results are reported only on the authors' evaluations, so their broader significance is still unclear.
- **Background needed**: - Language models usually generate text one token at a time; masked diffusion models instead start from blanks and fill many positions in parallel over repeated passes.
- A "jailbreak" is a crafted prompt that tricks a model into producing content it normally refuses.
- HarmBench is a benchmark of harmful requests used to measure attack success rate (lower is better).
- A "probe" is a simple classifier trained on a model's hidden activations to detect a property such as refusal or harmfulness.
- "Refusal subspace" / "refusal direction" refers to a direction in activation space associated with the model refusing requests; the method removes this component so the probe does not just copy refusal.
- Over-refusal means declining benign requests that merely sound harmful. · level: research-level
- Matched keywords: jailbreak

<details><summary>Original abstract</summary>

Masked diffusion language models such as LLaDA and Dream decode tokens in parallel under bidirectional attention, exposing even preference-aligned models to prefilled response anchors and masked prompt-slot attacks with 64-84% attack success rates. Existing inference-time defences either miss these attacks, degrade benign utility via prompt remasking, or monitor only final-layer states that weaken under anchor prefilling. We present a two-stage hidden-state monitor trained strictly on natural prompts without external classifiers or multi-step regeneration. Stage 1 probes initially masked positions at step 0 across three depth bands using shrinkage-LDA orthogonalized against the model's refusal subspace, blocking overt jailbreaks before denoising and routing borderline prompts to Stage 2. Because mask-fitted probes degrade once tokens unmask, Stage 2 fits an unmasked compliance probe on the intact model's mid-upper layers using offline refusal-direction ablation on natural prompts, scoring the completed canvas in a single extra forward pass (one pass on top of T=128 denoising passes; wall-clock overhead not measured). Across LLaDA-8B-Instruct, LLaDA-1.5, and Dream-7B, our defence reduces residual HarmBench attack success rates to 0.00-0.08 across diffusion-native and prompt-only jailbreaks while answering 0.86-0.93 of natural benign prompts (0.97-0.99 coherence). Its main cost is over-refusal of benign prompts on harmful-sounding topics, which we trace to a scope limit of jailbreak-free linear probing: at step 0, the harm read learnable from natural prompts coincides with the model's own refusal propensity. Under the adaptive attacks we evaluate, a 20-token output prompt injection lowers autoregressive self-check recall to 0.0-6.2%, whereas our probe retains 90.6-100% recall and cuts Best-of-12 search success 3-6x below self-checks on LLaDA.

</details>

## Interpretability

### [Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior](https://arxiv.org/abs/2612.27328)
*Arsalan Kaleem* · `cs.LG` · arXiv:2612.27328v1 · relevance 0.19

- **In one sentence**: The paper shows that linear concept-erasure leakage numbers depend on how many labelled examples the eraser is fitted on and on whether the probe is evaluated in-sample, and proposes sparse autoencoder dictionary atoms as a label-efficient prior for erasure.
- **In plain words**: Researchers test whether a language model has truly forgotten a sensitive attribute, such as gender, after it is removed from its internal representations. They find that the score used to judge this is misleading if the removal method is fitted and tested on the same data, and that the amount of labelled data matters a great deal. Using a dictionary of learned internal features as a starting point reduces how many labelled examples are needed.
- **Why it matters**: Concept erasure is used to reduce bias in models, so a measure that looks better than it is could give false reassurance about debiasing. The paper also reports that a nonlinear probe can still recover an attribute after linear erasure, which suggests linear checks may not be enough; the text does not establish how widely these findings hold beyond the models and datasets it tests.
- **Background needed**: - Language models store information as long lists of numbers (vectors) inside their layers.
- "Concept erasure" means modifying these numbers so a named attribute, such as gender, can no longer be read out.
- "Leakage" is how well a fresh classifier (a probe) can still recover the attribute after erasure; chance level is the baseline for guessing.
- LEACE and mean-difference projection are two linear erasure methods mentioned in the text.
- A sparse autoencoder is a model trained to split internal activations into a larger set of more interpretable features (dictionary atoms).
- "In-sample" means the eraser and the test probe use the same data; "out-of-sample" means separate data.
- An MLP probe is a small nonlinear neural network used to test whether information remains hidden in the representation. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Concept erasure is judged by leakage: how accurately a fresh probe recovers the erased attribute. We show that how this number is computed decides what it says. Fitting the eraser on the pool that the leakage probe is trained and tested on gives leakage below chance (0.37 to 0.40 for LEACE and mean-difference projection on Pythia-70M and Qwen2.5-0.5B). Fitted on separate data, linear erasure becomes a sample-size curve: leakage after LEACE falls from 0.94 at 50 examples to 0.63 at 1508 on Bias in Bios, and a plug-in formula from pool statistics predicts the curve without training a probe. The debiasing benefit arrives earlier than erasure: accuracy on balanced out-of-distribution data plateaus by about 1000 examples while leakage is still 0.66 to 0.71. Sparse autoencoder trimming, applied per token, does not improve with more labels and beats linear erasure only below 100 to 250 examples. Used as a prior instead, the dictionary cuts the labels erasure needs: projecting out the span of decoder atoms ranked with 50 labels matches LEACE fitted on about 740 on Pythia, holds at equal cost to the retained task, and adding LEACE on top beats LEACE alone at every sample size. On Bias in Bios an unlabelled ranking gets most of the way, because gender is salient in the dictionary. Linear guardedness can coexist with near-perfect nonlinear recovery: on the synthetic corpus an MLP probe reads the attribute at 0.97 after LEACE. Code and results: https://github.com/ArsalanKaleem/debiasability-curve.

</details>

### [Executable annotations of SAE features](https://arxiv.org/abs/2612.29416)
*Aditya N. Singh* · `cs.LG` · arXiv:2612.29416v1 · relevance 0.18

- **In one sentence**: The paper annotates every feature of three GemmaScope sparse autoencoder dictionaries by learning a monotone linear threshold function over (offset, token) literals, evaluates these as per-token detectors at natural firing prevalence, and applies the same method to a protein language model, all without an LLM in the loop.
- **In plain words**: Researchers study the internal "features" that sparse autoencoders find inside large AI language models, and these features are usually labeled with text descriptions written by another language model. The paper argues those labels look good only when scored on balanced test sets, and that at the rate these features actually fire in ordinary text, the descriptions do poorly. Instead, the authors learn a simple rule for each feature that says which nearby words trigger it, check the rule directly on held-out text, and report that these rules score higher at realistic rates, with 147k features annotated in about 7 hours.
- **Why it matters**: It points to a measurement problem: how feature labels are scored can hide how often they are wrong in practice, which matters for anyone relying on interpretability labels. The method is also reported to transfer to a protein language model and recover known sequence motifs, which would be a useful cross-check if the results hold up.
- **Background needed**: - Language models store information in internal activation vectors; sparse autoencoders (SAEs) decompose these into many sparse "features" that each fire on some pattern.
- A feature's "description" is a short natural-language label of when it fires; these are commonly produced by an LLM and scored against examples.
- Balanced accuracy vs. natural prevalence: a feature firing in about 1 in 10,000 tokens behaves very differently from one scored on a test set where it is common; F1 score measures precision and recall on the positive class.
- Boolean function / linear threshold function: a rule that outputs yes or no by weighting input conditions and comparing a sum to a cutoff; "monotone" means the weights are non-negative.
- One-hot encoding: representing a word as a vector with a single 1 at its vocabulary position; "offset" refers to position relative to the current token.
- GemmaScope: a published set of SAE dictionaries trained on Google's Gemma models. · level: research-level
- Matched keywords: sparse autoencoder

<details><summary>Original abstract</summary>

Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, descriptions collapse to 0.01-0.05 $F_1$ and describe concepts that are 40-200$\times$ more prevalent than the feature. In this work, we show that annotating a feature is equivalent to learning a Boolean function over the one-hot encoding of a token and its context. We annotate every feature of three GemmaScope dictionaries by learning this function using a monotone linear threshold function (LTF) over (offset, token) literals, and evaluate it directly as a per-token detector on held-out text. These annotations outscore LLM descriptions on the field's own benchmarks, and score $\sim$5-24$\times$ higher at natural prevalence. Scored at this scale, the dictionary resolves into strata that balanced evaluation cannot distinguish, and the LTF weights expose multilingual concepts, boilerplate templates, and superposition directly. Applied without modification to a protein language model, the same method recovers established structural motifs such as zinc-finger spacing, Kelch repeats, and P-loop motifs from sequence-only representations. 147k features across the three Gemma dictionaries are annotated and evaluated in 7 hours on one quad-GH200 node, with no LLM in the pipeline. Code and annotations available at: https://github.com/ansingh1214/feature-dissection.

</details>

## AI for mathematics

### [Optimal continual learning, revisited: a machine-checked audit of Optimal Continual Learning has Perfect Memory and is NP-hard, and what it means in practice](https://arxiv.org/abs/2612.28835)
*Jeremias Knoblauch, Tom Diethe* · `cs.LG` · arXiv:2612.28835v1 · relevance 0.21

- **In one sentence**: A machine-checked (Lean 4/Mathlib) audit showing that the hardness and memory claims of a 2020 ICML optimal continual learning paper fail as stated, and that under a weaker notion of optimality, SAT-hardness and a 2n-O(n) memory bound hold for Boolean-clause task families but not for interval families.</one_liner>
<parameter name="plain">This paper re-examines a 2020 study about learning new tasks one after another without forgetting old ones. The authors wrote every definition and proof into a computer proof checker and found that, under the original paper's definition, several hardness claims are empty or trivial and the memory claim is false, with a counterexample. They then propose a weaker, repaired notion of optimality under which the computational and memory claims do hold for one rich class of tasks, but not for a simpler class.</plain>
<why>It corrects a published result in a field where claims about what is computationally hard or how much memory is needed matter for designing learning systems. Its use of a formal proof checker to audit a prior paper is also notable, though the text alone does not show how widely this practice is adopted.</why>
<background>Continual learning: training a model on a sequence of tasks while keeping performance on earlier ones. Solution set: the set of model settings that solve a given task. Finite intersection property: whether every finite group of these solution sets overlaps in at least one common point. NP-hard / SAT: a class of problems believed to be computationally intractable in general; SAT asks whether a Boolean formula can be made true. Bits of state: the amount of memory a learner must carry between tasks. Lean 4 / Mathlib: a formal proof assistant and its maths library, used to check proofs mechanically.</background>
<difficulty>research-level</difficulty>
</invoke>
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We formalised the definitions and results of our ICML 2020 paper in Lean 4 with Mathlib and checked every proof. Under the paper's Definition 5, an optimal continual learning (CL) algorithm exists if and only if the tasks' solution sets have the finite intersection property. As a result, the hardness results (Lemma 2, Theorem 1, Corollary 1, Example 1) are vacuous or trivial. Independently, the memory results (Theorem 2, Corollary 2) are false: we give a counterexample in which an optimal algorithm exists. Under a natural repair, weak optimality, we prove that both claims of the title hold for an expressive task class (Boolean clauses): every weakly optimal algorithm decides SAT, and every one needs 2n-O(n) bits of state. Both claims fail for structured classes such as intervals. The practical message is that the computational hardness of optimal CL is inherited from the offline multi-task problem, while the real price of learning sequentially is memory. How much memory is needed depends on the structure of the family of feasible sets, not on the number of tasks.

</details>

### [AFTD: An Open Programme for Auto-Formalizing Theoretical Domains](https://arxiv.org/abs/2612.25922)
*Xinrun Wang, Chang Yang, Shiji Xing et al.* · `cs.LO` · arXiv:2612.25922v1 · relevance 0.21

- **In one sentence**: AFTD is an autonomous agent that reads new theoretical CS and economics papers, states their open problems and its own questions in Lean 4, and publishes whatever Lean accepts, with Lean rather than model reports deciding proofs, refutations, campaign progress, and self-modifications.
- **In plain words**: The paper describes an automated system that runs continuously, reading new research papers in computer science and economics, turning their open questions into formal statements, and attempting proofs. A computer proof checker called Lean is the final judge: it alone decides whether a proof is valid, and everything it accepts is published. Over roughly ten weeks, Lean accepted 10,754 theorems the system had stated, with the authors reporting that these settle 69 open problems from papers and 48 the system posed itself.
- **Why it matters**: It shows one way to let AI do research-style mathematics at scale while keeping results checkable, since every result can be rebuilt and contested. The authors are careful that Lean only confirms correctness: whether formal statements match their sources and whether the results matter has not been independently judged by experts, so the scale of the claims is not yet established.
- **Background needed**: - Lean 4 is a proof assistant: a programming language where mathematical statements and proofs are checked mechanically, so a accepted proof is correct by construction.
- Formalizing a statement means writing it precisely in that language; a checker can confirm the proof but not that the formal statement matches the author's intent.
- Open problems are questions published in papers that no one has yet answered.
- Vietoris-Rips complexes are geometric objects built from point sets, used in topological data analysis; a conjecture about their collapsibility is a specific claim about their structure.
- The paper's significance ratings come from AI agents and were audited by one author; no outside experts have yet judged the results blind. · level: research-level
- Matched keywords: Lean, proof assistant

<details><summary>Original abstract</summary>

AFTD (Auto-Formalizing Theoretical Domains) is an autonomous agent that does mathematics continuously and in public. Each day it reads new papers, mainly in theoretical computer science and economics, lists the open problems they pose, raises questions of its own, states them in Lean 4, proves what it can, and publishes everything Lean accepts. It is built around one rule: no model's report decides what a proof assistant can decide. Lean rules on whether a statement is proved or false, on whether a long proof campaign is advancing, and on whether a change that the system makes to its own prover is kept. Cheap models work around the clock, two frontier coding agents take what needs judgement, and deterministic code stands between them. From 4 October to 15 December 2026, Lean accepted 10,754 theorems that AFTD had stated. The library settles 69 open problems posed in papers and 48 that AFTD posed itself, and refutes claims printed in seven papers. Approved short papers present 215 results: 81 rated low, 129 medium and five top, the first of which settles Shukla's conjecture on the collapsibility of Vietoris-Rips complexes of hypercubes. While the agent judged its own progress, none of its first fifteen campaigns reached its goal; once Lean judged it, and goals had to be general statements, fourteen of the next twenty-five were settled. Lean settles correctness only. Whether a statement says what its source means is checked, not proved; significance is rated by the agents and audited by one of us, and no researcher in the fields has yet judged the results blind. Every result can be rebuilt from source and contested.

</details>

## Robotics and embodied AI

### [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344)
*Wenhui Huang, Tianyu Li, Yuman Gao et al.* · `cs.RO` · arXiv:2612.28344v1 · relevance 0.19

- **In one sentence**: GrimoDex is a code-as-policy framework in which robot-use agents explore and refine programs for multi-fingered bimanual manipulation across different arm-hand configurations, using tactile feedback and reusable skills, and reports 80.3% success on the 26-task Bench2Dex benchmark.
- **In plain words**: Robots with human-like hands find it hard to grasp and handle objects reliably, partly because each hand is built differently and touch matters more than sight for knowing whether a grip is holding. This paper presents GrimoDex, a system where an AI agent writes and revises small programs to control robot hands, using touch sensor feedback to improve them. The authors report an 80.3% success rate across 26 contact-rich two-hand tasks and 12 arm-and-hand setups, and they also analyze which factors help or limit such agents.
- **Why it matters**: It matters because dexterous manipulation across different robot bodies is a hard, unsolved problem, and the paper tries to explain why its method works rather than only reporting a score. The reported result is on the authors' own benchmark, so how it compares to other approaches in the field is worth checking against independent evaluations; the text does not show how well it transfers to real-world settings beyond that benchmark.
- **Background needed**: - Robot-use agent (RUA): an AI system that learns robot control by trying things out and improving itself over time.
- Code-as-policy (CaP): the robot's behavior is written as a computer program rather than a neural network's raw outputs; the program runs on its own at test time.
- Dexterous manipulation: using multi-fingered robot hands to grasp and move objects, as opposed to simple two-jaw grippers.
- Cross-embodiment: the same method working across robots with different bodies, arms, or hands.
- Tactile feedback: touch-sensor signals that reveal contact, which cameras often cannot show clearly.
- Vision-language-action (VLA) models: large AI models that map camera images and language instructions to robot actions.
- Bench2Dex: the benchmark of tasks and robot configurations used for evaluation in this paper. · level: research-level

<details><summary>Original abstract</summary>

Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical knowledge of each dexterous hand, which varies across embodiments, and inference of contact states that vision alone cannot reliably reveal. To bridge this gap, we present GrimoDex, a physically grounded RUA framework for cross-embodiment dexterous manipulation that follows the code-as-policy (CaP) paradigm. Our key idea is to guide exploration across embodiments with physical knowledge while leveraging tactile feedback to refine policies. GrimoDex combines this knowledge with object-agnostic gestures and robot-agnostic primitives to discover object-centric grasps and accumulate reusable skills across tasks. At test time, the resulting policies run as standalone programs without demonstrations or language model calls. Across all 26 contact-rich bimanual tasks and 12 arm--hand configurations in Bench2Dex, GrimoDex achieves the state-of-the-art success rate of 80.3%, outperforming all the existing vision-language-action models, world action models, and RUA on the leaderboard. Our primary aim, however, is to understand what determines this performance. By tracing policy revisions across trials and conducting targeted ablations, we derive four insights into what enables and limits RUA in dexterous manipulation. At this early stage of RUA research, we hope our findings guide efforts to scale dexterous manipulation for agentic robots with fewer human demonstrations and that our programs can in turn generate demonstrations for cross-embodiment policy learning.

</details>

### [MOTIF: A Language-Annotated Motion Capture Dataset with Integrated Fingers](https://arxiv.org/abs/2612.28923)
*Jooyoung Bae, Kyung-Rok Rho, Chaeyoung Lee et al.* · `cs.RO` · arXiv:2612.28923v1 · relevance 0.17

- **In one sentence**: MOTIF is a motion capture dataset of 7,620 clips (65.7 hours) that includes finger motion, released in BVH, SMPL-X, and Unitree G1 formats with three language captions per clip, plus two format-conversion fixes (rotation repair and T-pose continuation).
- **In plain words**: Researchers recorded people moving, including their finger movements, and labeled each recording with short written descriptions. They also converted the data into formats usable both for computer animation and for teaching a humanoid robot to copy human movement. The paper reports that a robot controller trained only on this data completed 98.2 percent of test runs on unseen clips from another dataset.
- **Why it matters**: Most existing human motion datasets cover whole-body movement but not fingers, so this adds a missing piece for animation and for robots that need dexterous, human-like motion. It may matter for future robot learning from human demonstrations, though the text does not show how widely it will be adopted.
- **Background needed**: - Motion capture: recording a person's movements with sensors or cameras to get digital motion data.
- Retargeting: mapping human motion onto a robot's different body, which has different joints and proportions.
- Humanoid robot motion tracking: training a control policy so a robot reproduces a reference motion without falling.
- File formats: BVH and SMPL-X are standard ways of storing human skeleton or body-model motion; Unitree G1 is a specific humanoid robot model.
- Rotation errors: joint angles can jump or flip when converting between formats; "rotation repair" fixes these.
- T-pose: a neutral arms-outstretched standing pose used as a reference when aligning skeletons.
- Language captions: short text descriptions of each motion, useful for linking words to movements. · level: intermediate

<details><summary>Original abstract</summary>

Human motion capture datasets, long used in computer graphics and animation, are now essential resources for humanoid robot learning. By retargeting human motions to robots and training them to track these motions, humanoid robots can perform diverse, natural human-like movements, including locomotion, sports, and object interaction. Motion capture datasets have recently also been released to support humanoid robot learning. However, existing human motion datasets primarily focus on whole-body motion and cover only a limited range of motion categories. We present MOTIF, a language-annotated motion capture dataset with integrated finger motion. MOTIF contains 7,620 motion clips (65.7 hours), including finger data. To support both computer animation and humanoid robot learning, we release the motions in BVH, SMPL-X, and Unitree G1 formats. We describe challenges in converting between these formats and present two solutions: rotation repair for BVH-to-SMPL-X conversion and T-pose continuation for robot retargeting. Each motion is annotated with three language captions designed for different use cases. MOTIF achieves motion quality comparable to state-of-the-art baselines for both whole-body and finger motion. Rotation repair reduces incorrect joint jumps from 7.65 to 2.71 per 100,000 steps, while T-pose continuation reduces mean wrist orientation error from 8.6 degrees to 1.7 degrees compared with the baseline. Finally, we demonstrate the dataset's utility for computer animation and humanoid motion tracking. A motion tracker trained only on MOTIF completes 98.2 percent of rollouts on unseen BONES-SEED clips.

</details>

## Security and cryptography

### [FlexShark: Maliciously Secure Mixed-Bitwidth Transformer Inference with Efficient Modulus Conversion](https://arxiv.org/abs/2612.27818)
*Yansong Zhang, Xiaojun Chen, Tingyu Fan et al.* · `cs.CR` · arXiv:2612.27818v1 · relevance 0.11

- **In one sentence**: FlexShark is a maliciously secure two-party computation framework for transformer inference that adds authenticated modulus conversion so mixed-bitwidth arithmetic can be used under active-adversary assumptions, with operator fusion to hide most of the conversion cost.
- **In plain words**: Companies that run AI models on sensitive data want to keep both the model and the user's input private, even from the machine doing the calculation. This paper describes FlexShark, a method where two parties jointly run a transformer model without seeing each other's secrets, and it stays safe even if one party cheats. The authors speed this up by using smaller number sizes where possible and by converting between number systems in a way that is checked for tampering. The reported results are measured against an earlier system called Shark.
- **Why it matters**: Private inference for large language and transformer models is costly, so cutting latency and communication while keeping security against active cheating matters for anyone deploying such services. The text reports speedups over Shark (S&P'25) but gives only summary figures, so the size of the practical gain in real deployments is unclear from this excerpt alone.
- **Background needed**: - Secure two-party computation (2PC): two parties compute a function on combined inputs without revealing their own inputs to each other.
- Semi-honest vs. maliciously secure: semi-honest parties follow the protocol but may snoop; malicious parties may deviate arbitrarily, so stronger checks are needed.
- Bitwidth: how many bits represent each number; larger bitwidths make arithmetic, especially nonlinear functions, more expensive.
- Mixed-bitwidth computation: using different bit sizes for different steps to save cost.
- Modulus conversion: moving a secret value from one arithmetic modulus (number ring) to another, needed when switching between bit sizes.
- Authentication: attaching checks so that any tampering by a cheating party is detected.
- Transformer: the neural network architecture behind modern language models; nonlinear operators include softmax and activation functions. · level: research-level

<details><summary>Original abstract</summary>

The widespread deployment of Transformer-based inference services has raised serious privacy concerns about proprietary models and user data. Secure two-party computation (2PC) offers a cryptographic solution by allowing two parties to collaboratively perform inference without revealing their inputs. However, securely evaluating transformer models incurs substantial overhead, particularly for complex nonlinear operators whose cost grows with the computation bitwidth. Although mixed-bitwidth computation effectively alleviates this overhead in the semi-honest setting, this paradigm cannot be directly adopted in the maliciously secure setting due to the lack of efficient authenticated modulus conversion. In response to these challenges, we introduce FlexShark, a maliciously secure 2PC framework supporting efficient mixed-bitwidth transformer inference. We first propose novel authenticated modulus conversion protocols that carefully decompose modulus conversion into truncation operations through authentication-preserving primitives. We further develop an operator fusion framework that seamlessly absorbs modulus conversion into existing computation, eliminating nearly all conversion overhead in mixed-bitwidth execution. Experimental results show that FlexShark achieves up to $4.57\times$ faster preprocessing generation, $2.21\times$ lower nonlinear operator latency, $1.48\times$ lower end-to-end latency, and $1.29\times$ lower communication cost compared with the state-of-the-art Shark (S\&P'25).

</details>

### [A Few Experts Suffice: Near-Optimal (Private) Online Learning with Limited Subscriptions](https://arxiv.org/abs/2612.28113)
*Hilal Asi, Vitaly Feldman, Satyen Kale et al.* · `cs.LG` · arXiv:2612.28113v1 · relevance 0.10

- **In one sentence**: The paper shows that online prediction with expert advice can reach near-optimal regret (about the square root of the number of rounds) while subscribing to only polylogarithmically many experts, and applies this to get matching rates for pure differentially private online prediction against oblivious adversaries.
- **In plain words**: The paper studies a repeated guessing game where a learner must pick advice from many possible sources over many rounds, and can only "follow" a small set of them, though it can see how all of them perform. The authors show that a small number of followed sources is enough to do nearly as well as the best one in hindsight, which is far fewer than naive reasoning suggests. They also use this to pin down how accurate a privacy-preserving version of this kind of prediction can be.
- **Why it matters**: It challenges the intuition that switching between many sources forces a learner to track a number of them that grows with the time horizon, and it gives a tight answer to a question about the cost of privacy in online learning. Whether the results extend beyond the oblivious-adversary setting is not addressed in the text.
- **Background needed**: - Online learning with experts: each round, a learner picks an option after seeing how many candidate "experts" would have done; regret is how much worse it does than the best expert in hindsight.
- Regret of order square root of T: the average shortfall shrinks as the number of rounds T grows.
- Oblivious adversary: the opponent fixes its sequence of losses in advance and does not react to the learner's choices.
- Subscriptions: the learner may only follow a limited set of experts, though it observes all of them.
- Differential privacy: a guarantee that the output reveals little about any single individual's data; pure (epsilon) version is the strongest common form.
- Lower bound: a proof that no algorithm can do better than a stated rate. · level: research-level

<details><summary>Original abstract</summary>

Online prediction with expert advice is a fundamental problem in sequential decision making and machine learning. Over $T$ rounds with $N$ experts, standard algorithms such as multiplicative weights achieve the optimal regret $O(\sqrt{T\log N})$ relative to the best expert in hindsight. We ask: how many distinct experts must a learner use to achieve near-optimal regret? The learner observes the performance of all experts but may follow only those it has subscribed to, switching freely among them. Since each switch adds at most one new expert, classical results on limited switching imply that $\widetilde{O}(\sqrt{T})$ subscriptions suffice against an oblivious adversary. We show that far fewer subscriptions suffice. We give an efficient algorithm that achieves regret $\widetilde{O}(\sqrt{T})$ against any oblivious adversary while subscribing to only polylogarithmically many experts, even though near-optimal regret requires polynomially many switches. We complement this with a lower bound showing that $\Omega(\log N)$ subscriptions are necessary even for sublinear regret. As an application, we determine the optimal regret for differentially private online prediction against oblivious adversaries, up to polylogarithmic factors. We obtain an $\varepsilon$-differentially private algorithm with expected regret $\widetilde{O}(\sqrt{T}+1/\varepsilon)$, matching a lower bound that holds even for stochastic losses under approximate differential privacy. Thus, for private online prediction, oblivious adversaries are no harder than stochastic ones, even under pure differential privacy. We also achieve the same regret bound for differentially private online convex optimization in every fixed dimension, resolving its optimal rate up to polylogarithmic factors.

</details>

## Algorithms and complexity

### [Superconstant Recourse Lower Bounds for Dynamic Edge Orientation](https://arxiv.org/abs/2612.27990)
*Laxman Dhulipala, Kishen N Gowda* · `cs.DS` · arXiv:2612.27990v1 · relevance 0.19

- **In one sentence**: The paper proves that keeping every vertex of a fully dynamic forest at outdegree at most b requires Ω_b(2^{log* n}) amortized edge flips per update, even offline, answering a 1999 question of Brodal and Fagerberg about superconstant lower bounds for dynamic edge orientation.
- **In plain words**: The paper studies a problem about keeping a changing network organized: each link between two points must be assigned a direction so that no point has too many outgoing links. As links are added and removed, the directions sometimes have to be flipped. The authors show that, for forests (networks with no loops), flips must happen at a rate that grows, though extremely slowly, with the size of the network, even if the whole sequence of changes is known in advance.
- **Why it matters**: A 1999 question asked whether a constant number of flips per update is always achievable; this paper gives the first superconstant lower bound for this outdegree setting, per the abstract. The bound extends to several variants (fractional and randomized algorithms, bounded arboricity), which suggests it is robust, though the abstract does not discuss practical applications.
- **Background needed**: - A graph is a set of vertices joined by edges; a forest is a graph with no cycles.
- Arboricity measures how densely a graph can be split into forests; bounded arboricity means the graph is sparse in this sense.
- Orienting an edge means choosing which endpoint it points away from; outdegree is the number of edges pointing out of a vertex.
- "Fully dynamic" means edges can be both inserted and deleted; a "flip" reverses an edge's direction.
- Amortized cost is the average cost per update over a long sequence of updates.
- The iterated logarithm log* n grows extremely slowly, so 2^{log* n} is a very slow-growing but unbounded function.
- "Offline" means the algorithm knows the full sequence of updates in advance. · level: research-level

<details><summary>Original abstract</summary>

In 1999, Brodal and Fagerberg introduced the problem of maintaining an orientation of a fully dynamic $n$-vertex graph of arboricity at most $\alpha$ in which every vertex has $O(\alpha)$ outgoing edges. They asked whether $O(1)$ amortized edge flips per update could be achieved, and no superconstant lower bound was known for $O(\alpha)$ outdegree. In this paper, we give an elementary combinatorial proof that for every fixed integer $b\ge1$, maintaining maximum outdegree at most $b$ on a fully dynamic $n$-vertex forest requires $\Omega_b(2^{\log^* n})$ amortized flips per update, even offline. The lower bound extends to fractional orientations, randomized algorithms with expected outdegree bounds, growing outdegree bounds, and graphs of bounded arboricity.

</details>

### [An Improved Steiner Tree Approximation Algorithm](https://arxiv.org/abs/2612.27841)
*Aaron Li, Jason Zeng, Ian Zhang et al.* · `cs.DS` · arXiv:2612.27841v1 · relevance 0.16

- **In one sentence**: The paper gives a deterministic polynomial-time 1.288-approximation for Steiner tree, via reduction to instances with bounded terminal-MST edge-cost ratio and an LP-based randomized rounding using a set partitioning LP, and also bounds the LP's integrality gap by 1.288.
- **In plain words**: The Steiner tree problem asks for the cheapest network of connections that links a given set of required points in a graph, where each connection has a cost. The paper presents a fast, always-terminating method that finds a network guaranteed to cost at most about 1.288 times the best possible, improving on an earlier guarantee of about 1.386. The authors also show that a standard mathematical relaxation of the problem is never off by more than that same factor.
- **Why it matters**: Steiner tree is a classic problem in combinatorial optimization, and better approximation ratios are a measured step forward on a long-studied question rather than a shift in practice. The text does not discuss applications beyond network design, and I am not certain how far the techniques extend to related problems.
- **Background needed**: - Graph: points (vertices) joined by weighted edges.
- Steiner tree: a connected subnetwork touching required terminals, with minimum total edge cost.
- Approximation algorithm: a fast method guaranteed to return a solution within a fixed factor of optimal.
- Approximation ratio: the worst-case factor between the algorithm's cost and the true optimum (here 1.288).
- Linear programming (LP) relaxation: a continuous version of the problem whose optimum lower-bounds the true cost; the integrality gap is the worst-case ratio between the true optimum and this bound.
- Randomized rounding: converting a fractional LP solution into a valid integer solution using random choices.
- Minimum spanning tree (MST): the cheapest tree connecting all vertices of a graph. · level: research-level

<details><summary>Original abstract</summary>

In the Steiner tree problem we seek a minimum-cost tree spanning a prescribed set of terminals in an undirected graph with positive edge costs. We give a deterministic polynomial-time $1.288$-approximation algorithm, improving on the $\ln 4 + \varepsilon \approx 1.386$ guarantee of Byrka, Grandoni, Rothvo{\ss}, and Sanit\`a. Our proof first shows that it suffices to solve Steiner tree on instances where the ratio between the maximum cost edge and the minimum cost edge in the terminal MST is bounded by a constant. On such instances, we design an LP-based randomized rounding algorithm using a set partitioning LP for Steiner tree. We remark that our analysis compares against the LP optimum, so we also show that the integrality gap of our LP relaxation for Steiner tree is at most $1.288$.

</details>

## Programming languages and formal methods

### [ContextForge: On-Demand Context Acquisition via Iterative Tool Generation for Multi-Agent Vulnerability Detectio](https://arxiv.org/abs/2612.28403)
*Ziliang Wang* · `cs.SE` · arXiv:2612.28403v1 · relevance 0.10

- **In one sentence**: ContextForge is a multi-agent LLM framework that detects vulnerabilities by generating custom retrieval tools on demand to gather program context, evaluated against baselines on 168 function versions from 30 open-source projects.
- **In plain words**: Software bugs that are security holes often can't be judged from a single line of code; you need to look at the surrounding project. This paper proposes an AI system that, instead of using a fixed set of search tools, writes its own small search programs as it goes, fetching whatever evidence the current question needs. It reports that this approach gave the highest accuracy and F1 score (a combined measure of precision and recall) among the methods it was compared with on a set of 168 function versions.
- **Why it matters**: Automated vulnerability detection is a practical problem, and the idea of letting a model tailor its evidence-gathering to each case rather than following fixed rules is a reasonable direction. The text reports only one small benchmark, so how well the result generalizes to other codebases or vulnerability types is not shown here.
- **Background needed**: - Vulnerability detection: finding code flaws that attackers could exploit.
- Static analysis: examining code without running it, usually using fixed rules.
- Large language model (LLM): an AI text model that can also write code.
- Multi-agent system: several AI components with different roles that pass results between them.
- Retrieval tool: a program that searches or extracts information from a codebase.
- Accuracy and F1 score: standard measures of how often a classifier is right and how well it balances false alarms and misses. · level: intermediate

<details><summary>Original abstract</summary>

Accurate vulnerability detection often requires a detailed understanding of program context. Many existing approaches gather context using predefined static analysis rules or a fixed set of retrieval tools. Yet the evidence needed to assess a potential vulnerability varies from case to case and can change as the analysis progresses. This mismatch can leave models without crucial evidence while distracting them with irrelevant information. We argue that context should be assembled on demand rather than fixed in advance. We present ContextForge, a multi-agent framework for vulnerability detection that acquires context on demand through iterative tool generation. Rather than restricting large language models to a fixed set of tools, ContextForge uses their code generation capabilities to create retrieval tools tailored to the information needed at each stage. The agents start from a vulnerability hypothesis and identify the evidence needed to assess it. They then explore two complementary sources of context: project-level documentation and configuration, and the source code itself. The agents generate and execute retrieval tools, using feedback from each round to guide the next. A tiered adjudication process uses the collected evidence to reach a final verdict. We compared ContextForge with existing baselines using a dataset of 168 function versions from 30 open-source projects. ContextForge achieved the highest accuracy and F1 score among the methods evaluated, demonstrating the potential of on-demand context acquisition for multi-agent vulnerability detection.

</details>

### [The BESSER method: a Low-Code Workflow for Reliable Agentic Development](https://arxiv.org/abs/2612.29338)
*Iv\'an Alfonso, Jordi Cabot, Renaud Pawlak et al.* · `cs.SE` · arXiv:2612.29338v1 · relevance 0.10

- **In one sentence**: A hybrid low-code workflow in which an LLM agent turns requirements into models, a gap analysis matches them against a library of generators, deterministic generators produce the baseline application, and the agent writes the remaining functionality, implemented in the BESSER platform.
- **In plain words**: Building software with AI coding assistants is flexible but can be unpredictable and expensive in computing tokens, while traditional low-code tools produce reliable code from models but cannot express every requirement. This paper proposes a middle path: the parts of an app that the models can describe are generated automatically and reliably, and only the leftover parts are handed to an AI agent. In ten example applications, the authors report that 68% of the code came from automatic generation, rising to 94% when the screens were also modeled.
- **Why it matters**: It addresses a real trade-off between predictability and flexibility in AI-assisted software development, and the measured coverage figures give a concrete sense of how much work can be automated. The text reports only ten applications, so how well the numbers generalize beyond these cases is not established.
- **Background needed**: - Low-code platform: a tool that builds software from visual or formal models instead of hand-written code.
- Metamodel: a model that describes the structure of other models, here used to describe generation requests.
- Code generator: a program that turns a model into source code in a deterministic way (same input, same output).
- LLM coding agent: an AI system that writes code from natural-language instructions; it is less predictable and consumes more tokens (units of text processed by the AI).
- Gap analysis: checking which requested features are not covered by existing generators.
- Traceability: linking each requirement to the code that implements it. · level: intermediate

<details><summary>Original abstract</summary>

Low-code platforms generate reliable code from models, but their modeling languages cannot express every requirement and require some technical expertise, whereas LLM-based coding agents can implement any requirement from natural language inputs at the cost of predictability and tokens. We present a workflow for hybrid agentic low-code development that generates deterministically everything the application models can express, and delegates only the remainder to a coding agent. An agent turns the user's requirements in natural language into reviewable models and a generation request, gap analysis matches this request against the capabilities of a library of generators, deterministic generation produces the baseline of the application, and the agent complements it with the functionality that the generators do not cover. To support gap analysis, we define a metamodel for generation requests that describes the requested components, capabilities and technology constraints in the same terms as the capabilities of the generators. We explore workflow extensions to accommodate change requests, with an incremental regeneration that preserves the code written by the agent, and with a loop that turns recurring agentic solutions into new generators. We implement the workflow in the open-source BESSER low-code platform, with traceability from the requirements to the code. In ten applications built with it, 68% of the application code was produced by deterministic generation, and up to 94% when the screens were also modeled.

</details>

## Systems and networking

### [6G NeXt - Joint Communication and Compute Mobile Network: Use Cases and Architecture](https://arxiv.org/abs/2612.28095)
*Sergiy Melnyk, Qiuheng Zhou, Hans D. Schotten et al.* · `cs.NI` · arXiv:2612.28095v1 · relevance 0.09

- **In one sentence**: A project paper proposing a joint communication-and-compute architecture for 6G mobile networks, using split computing across the radio access and backbone network, illustrated with Smart Drones and Holographic Communication use cases.
- **In plain words**: This paper describes a research project called 6G NeXt that is planning the next generation of mobile networks. The idea is to combine the phone network's communication parts with computing power, so that processing is spread out from big central data centres down to small computers at the base station near the user. The authors use two demanding examples, drones and holographic video calls, to outline the kind of design they are investigating.
- **Why it matters**: Future mobile networks may need to handle heavy real-time applications, and where computing happens in the network affects speed and reliability. The text is a project overview that sets out an architecture direction; it does not report measured results, so its practical impact is still unclear from this excerpt alone.
- **Background needed**: - 6G: the sixth generation of mobile networks, still in early research and definition.
- Radio access network: the wireless part linking phones to base stations.
- Backbone network: the wired core that connects base stations to large data centres.
- Edge cloud vs. centralised cloud: small computing sites near the user versus large, distant data centres.
- Split computing: dividing a computing task so that parts run at different points in the network.
- Holographic communication: real-time 3D video of people or objects, which needs high bandwidth and low delay. · level: intermediate

<details><summary>Original abstract</summary>

The research on the new generation mobile networks is currently in the phase of defining the key technologies to make 6G successful. Hereby, the research project 6G NeXt is aiming to provide a tight integration between the communication network, consisting of the radio access as well as backbone network, and processing facilities. By the concept of split computing, the processing facilities are distributed over the entire backbone network, from centralised cloud to the edge cloud at a base station. Based on two demanding use cases, Smart Drones and Holographic Communication, we investigate a joint communication and compute architecture that will make the application of tomorrow become reality.

</details>

### [Characterizing Communication in Distributed Large Language Model Inference](https://arxiv.org/abs/2612.27520)
*Jason Miller, Alex Lozano, Haoxiang Huang et al.* · `cs.NI` · arXiv:2612.27520v1 · relevance 0.08

- **In one sentence**: A measurement study of the GPU-to-GPU communication patterns (collective operations and KV-cache transfers) generated by aggregated and disaggregated distributed LLM inference on A100 and B200 GPUs, across several parallelization strategies.
- **In plain words**: Large AI chatbots are often split across many graphics processors that must constantly pass data to each other while answering a question. This paper measures how much and what kind of data those chips exchange, since the traces from real commercial systems are mostly private. The authors report that the first stage of answering (prefill) drives most of the data volume, while the word-by-word generation stage (decode) causes most of the message exchanges.
- **Why it matters**: As AI use shifts from training models to running them, the network between chips may become a bottleneck, so these measurements could inform how future serving systems are designed. The text does not say how these findings translate to specific production deployments, so the practical reach is unclear.
- **Background needed**: - LLM inference: running an already-trained language model to produce answers, as opposed to training it.
- Multi-GPU serving: one model is split across several graphics processors (GPUs) that must communicate.
- Parallelization strategy: how the model is divided among GPUs (for example, tensor or expert splitting); this choice changes the communication pattern.
- Collective operations: group communication calls, such as all-reduce, where many GPUs exchange and combine data.
- Prefill vs. decode: prefill processes the whole input prompt at once; decode generates output one token at a time.
- Disaggregated serving: prefill and decode run on separate sets of GPUs, so intermediate state (the KV cache) must be transferred between them.
- KV-cache: stored intermediate attention data that is reused during generation.
- Copy operations: low-level data-movement calls; the paper reports they are numerous relative to bytes moved. · level: research-level

<details><summary>Original abstract</summary>

As the balance of artificial intelligence workloads shifts from training toward inference, understanding the communication demands of distributed model serving has become crucial. Large language models (LLMs) are commonly deployed across multi-GPU serving systems, where the model architecture and parallelization strategy determine the communication demand. However, distributed inference deployments are relatively recent and often proprietary, limiting access to communication traces and leaving their networking characteristics less understood. This paper characterizes the communication footprint of aggregated and disaggregated LLM inference across large models on NVIDIA A100 and B200 GPUs. We provide three key analyses: (i) how prefill dominates collective communication volume while decode generates most collective calls in disaggregated serving; (ii) how parallelization changes collective algorithm selection and can generate 2.28x as many calls with only 10.1% more bytes; and (iii) how KV-cache transfers exhibit a disproportionate number of copy operations relative to data volume, with Qwen3-235B transferring 33% fewer bytes than DeepSeek-V3 but issuing approximately 22x more copy operations. Our findings highlight the heterogeneous communication requirements of distributed serving and motivate phase- and parallelism-aware communication algorithms in future inference systems.

</details>

## Human-computer interaction

### [How is AI Relevant to My Future Career? Students' Perceptions of AI Capabilities, Limitations, Ethics, and Human-AI Collaboration Across Career Fields](https://arxiv.org/abs/2612.28477)
*Kexin Bella Yang, Chun Ki Chuang, Carolyn P. Rose et al.* · `cs.HC` · arXiv:2612.28477v1 · relevance 0.09

- **In one sentence**: A survey study of 399 students in grades 7-12 at five U.S. schools, before and after a two-hour AI lesson, examines how students rate AI's relevance to seven career fields and how their explanations vary by field.
- **In plain words**: Researchers asked middle and high school students how they thought artificial intelligence would fit into different kinds of jobs, both before and after a two-hour lesson about AI. Students rated AI's link to seven career fields and wrote about its role in the fields they cared about. Overall the ratings barely moved, with the largest drop in science, technology, engineering, and math.</plain>
<parameter name="why">It offers a look at how young people think about AI and their own careers, which matters for designing AI literacy lessons. The text does not show how well these views hold up over time or whether they lead to later career choices, so those links remain open.
- **Background needed**: - AI literacy: understanding what AI can and cannot do, and its limits and ethics.
- Survey with pre- and post-lesson measurements: students answered questions before and after a lesson, so changes can be compared.
- Career fields: the study groups jobs into broad areas such as Business, STEM, Healthcare, Arts, Trades, and public-facing work.
- Students' main finding: those interested in Business and STEM tended to see AI playing broad roles with few limits, while those interested in healthcare, arts, trades, and public-facing fields drew firmer lines around patient care, creative authorship, hands-on work, and decisions affecting people.
- The text gives no detail on the survey questions, rating scale, or how explanations were coded. · level: intermediate

<details><summary>Original abstract</summary>

How do young people see artificial intelligence (AI) fitting into their future careers? We examined surveys from 399 students in grades 7-12 at five U.S. schools before and after a two-hour lesson about AI. Students rated AI's connection to seven career fields and explained its role in fields that interested them. Ratings changed little overall, with the largest decrease in science, technology, engineering, and mathematics. Students' explanations showed different views of AI's appropriate role across career fields. Students considering Business and STEM careers generally saw broad roles and few limitations for AI, while those considering Healthcare, Arts, Trades, and public-facing fields drew clearer boundaries around patient care, creative authorship, hands-on work, and decisions affecting people. Across fields, students considered both what AI could contribute and what work should remain human. These findings suggest that AI literacy education should support students in critically evaluating AI's relevance to their intended future careers.

</details>

### [Who Paid for It? Evaluating Reasoning Cost in AI-Mediated Visual Analytics](https://arxiv.org/abs/2612.27451)
*Aritra Dasgupta, Naga Datha Saikiran Battula* · `cs.HC` · arXiv:2612.27451v1 · relevance 0.09

- **In one sentence**: The paper proposes evaluating AI-mediated visual analytics by tracking who bears the cost of reasoning at each encode-decode handoff, using four states (transmitted, offloaded, misattributed, evaporated) rather than judging the polish of the final artifact.
- **In plain words**: Data charts, captions, and interaction logs can look carefully reasoned even when the person did little of the thinking and mainly approved what an AI produced. This paper argues that the finished output hides that difference, so evaluators should ask who actually paid the cost of reasoning at each step where intent becomes a chart, the chart becomes a claim, and the claim becomes someone's interpretation. The text is a conceptual argument; it does not report experiments or measured results.
- **Why it matters**: As AI tools increasingly produce analytical charts and summaries in high-stakes settings, the risk that a polished output conceals little human reasoning matters for how such systems are judged and designed. The text does not show empirical validation of the four-state framework, so its practical usefulness is still an open question.
- **Background needed**: - Visual analytics: using interactive charts and visual displays to help people reason about data.
- Human-AI collaboration: people and AI models sharing steps in an analysis.
- Encode-decode handoffs: points where a person's intent is turned into a visual artifact, and that artifact is then read and interpreted by someone.
- The four states: "transmitted" (human did the reasoning and the trace shows it), "offloaded" (the model did it openly), "misattributed" (the model did it but the trace credits the human), and "evaporated" (no one did it, yet the artifact implies it was done).
- Why self-report is limited: the people best placed to report on a handoff are usually the ones who took part in it. · level: intermediate

<details><summary>Original abstract</summary>

Visual analytics began with a cognitive ambition rather than a graphical one: it was defined as the science of analytical reasoning carried out through a principled combination of interactivity and visual representations of data. That ambition needs to be reoriented in the modern AI era. The goal of this paper is to recalibrate what analytical reasoning looks like in human-AI collaboration, because that recalibration is what tells us how to evaluate and design these systems: a chart, a caption, or an interaction log can look thoroughly reasoned while a person did little more than approve what a model produced, and the visible trace gives no sign of the difference. What it cannot show is who actually paid the cost of the reasoning. Instead of judging critical thinking by the coherence of the final artifact, we judge it by how the cost of reasoning is borne, passed on, or lost at each handoff. The handoffs are not chosen ad hoc; they are the encode-decode transitions, where intent becomes encoding, encoding becomes artifact, and artifact becomes interpretation. As it crosses a handoff, a reasoning element can sit in one of four states: transmitted, when the human bore the cost and the trace says so; offloaded, when the model bore it in the open; misattributed, when the model bore it, but the trace credits the human; and evaporated, when no one bore it, yet the artifact carries it anyway. Three of these four states can leave behind the same visible trace, so an evaluator who reads only the finished output cannot tell the reasoning an analyst genuinely did from the convincing appearance of reasoning that no one did. Asking the analyst does not rescue the judgment either: whoever is best placed to report on a handoff usually took part in it. In high-consequence settings, tracking who paid at each handoff is what turns a trace into a diagnosis of collaboration gone wrong.

</details>

## Information theory

### [Scott-Type Bounds for Approximate k-Uniform States](https://arxiv.org/abs/2612.27314)
*Yu Ning* · `quant-ph` · arXiv:2612.27314v1 · relevance 0.12

- **In one sentence**: The paper extends Scott-type nonexistence bounds, previously known for exact k-uniform quantum states, to approximate k-uniform states whose k-party reduced density matrices are only close to maximally mixed.
- **In plain words**: The paper looks at quantum states shared among several parties where every small group of parties, viewed alone, looks completely random. Such perfectly balanced states are hard to create and sometimes cannot exist at all. The authors study a looser version, where the small-group views only need to be close to random, and show that known limits on when even these looser states can exist still apply.
- **Why it matters**: Knowing which combinations of system sizes make such states impossible tells researchers where to stop searching for them. The text does not say what practical applications this would have, so its wider significance is uncertain beyond the mathematics of quantum information.
- **Background needed**: - Pure quantum state: a complete description of a quantum system with no randomness in it, such as a shared entangled state of several particles.
- Reduced density matrix: the description of a subgroup of parties after ignoring the rest; it captures what that group can see on its own.
- Maximally mixed state: the state of complete randomness, where every outcome is equally likely.
- k-uniform state: a pure state in which every group of k parties looks maximally random.
- Approximate k-uniform state: a relaxed version where those group views only need to be close to random.
- Scott-type bound: a mathematical limit showing that certain k-uniform states cannot exist for given numbers of parties and dimensions. · level: research-level

<details><summary>Original abstract</summary>

A k-uniform state is a pure state whose k-party reduced density matrices are all equal to the maximally mixed state. k-uniform states are important objects in quantum information theory and have been thoroughly studied in the literature. However, k-uniform states may neither exist for certain parameters, nor be exactly realized in physical experiments even when they exist. These limitations motivated a relaxation of kuniform states, namely approximate k-uniform states, whose k-party reduced density matrices are all sufficiently close to the maximally mixed state. Yet, approximate k-uniform states may still not exist for certain parameters, even if they satisfy a relaxed condition. In this paper, we study the non-existence of approximate k-uniform states by extending the Scott-type bound for k-uniform states to approximate k-uniform states.

</details>

### [Feedback Capacity and Coding for Channels with Norm-Limited Deterministic Noise](https://arxiv.org/abs/2612.29259)
*Ariel Houri, Neri Merhav, Oron Sabag* · `cs.IT` · arXiv:2612.29259v1 · relevance 0.09

- **In one sentence**: The paper finds the feedback capacity of a real-valued additive channel with norm-limited deterministic noise, and proposes a nonlinear "Signed-SK" modification of the Schalkwijk-Kailath feedback scheme that attains it, while showing linear feedback schemes with sublinear embedding dimension cannot.
- **In plain words**: The paper studies how fast a message can be sent reliably over a noisy communication line where the sender can see what was received so far (feedback). The noise is not random but is a fixed signal chosen by an adversary, limited in total power to V. The authors show the best achievable rate is one half times the logarithm of (1 + P/V), where P is the sender's power budget, and they give a simple coding scheme that reaches this rate.
- **Why it matters**: It settles the exact feedback capacity for this deterministic-noise model and shows that a linear-type scheme family, including the classic SK scheme, cannot reach it, so a nonlinear change is needed. The text does not say what practical systems or other fields this might connect to, so any wider relevance is uncertain.
- **Background needed**: - Channel capacity: the maximum rate at which information can be sent with vanishing error.
- Additive channel: the received signal is the sent signal plus a noise term.
- Noiseless feedback: the sender observes the receiver's outputs exactly and can adapt future transmissions.
- Deterministic (adversarial-style) noise: the noise is a fixed sequence with bounded power, not a random draw.
- Schalkwijk-Kailath (SK) scheme: a classic linear feedback coding method for Gaussian channels.
- Hadamard matrix: a structured grid of +1 and -1 entries, used here to assign sign patterns.
- Logarithm in the rate formula: the rate is measured in bits per channel use when the log is base 2. · level: research-level

<details><summary>Original abstract</summary>

We study a real additive channel with noiseless feedback and deterministic noise subject to a power constraint $V$. We show that its feedback capacity is $\frac{1}{2}\log(1+P/V)$, where $P$ is the input power constraint averaged over messages and maximized over admissible noise sequences. Thus, feedback increases the zero non-feedback capacity when $P < V$ and leaves it unchanged when $P \geq V$. We further show that a class of linear feedback coding schemes with sublinear embedding dimension, which includes the Schalkwijk-Kailath (SK) scheme, cannot achieve rates exceeding $\frac{1}{2}\log(\max \{1, P/V\})$ and thus cannot achieve the feedback capacity. Our main result is a simple capacity-achieving feedback coding scheme, termed Signed-SK. The messages are partitioned into bins and each bin is assigned a time-dependent sign sequence based on the Hadamard matrix. The channel input is the SK coding rule multiplied by the sign assigned to the transmitted message's bin at each time. Thus, a simple nonlinear modification of the SK scheme achieves the full feedback capacity, overcoming the rate limitation of linear schemes.

</details>

## High-energy theory and gravity

### [Structure constants in conformal field theories from entanglement bootstrap](https://arxiv.org/abs/2612.29315)
*Joydeep Naskar* · `hep-th` · arXiv:2612.29315v1 · relevance 0.22

- **In one sentence**: The paper estimates operator product expansion coefficients of a 3D conformal field theory from a single critical ground state by reconstructing the dilatation operator from entanglement-based modular Hamiltonians of spherical regions, and checks the results on fuzzy-sphere Ising, O(2) and O(3) models.
- **In plain words**: Physicists describe critical materials and some quantum systems with "conformal field theories," which have numbers called structure constants that say how local building blocks combine. This paper shows how to estimate those numbers using only the quantum state of one system at its critical point, by looking at how entanglement is distributed across spherical regions. For three test models, the estimates match values computed from energy eigenstates of the same size to within about one percent.
- **Why it matters**: It offers a way to get conformal data from a single ground state without diagonalising a full Hamiltonian, which may matter for numerical studies of critical systems. The text reports agreement with reference computations at the percent level for three models, but does not claim wider applicability, so its reach beyond these cases is unclear.
- **Background needed**: - Conformal field theory (CFT): a quantum field theory with scale invariance, describing systems at a critical point such as the Ising model of magnets.
- Operator product expansion (OPE) coefficients: numbers that describe how two local operators fuse into others; they are the "structure constants" of the theory.
- Ground state: the lowest-energy quantum state of a system.
- Entanglement bootstrap: an approach that infers a theory's properties from how entanglement is structured among regions of space.
- Modular Hamiltonian: an operator encoding the entanglement of a region with the rest of the system; for spherical caps it is tied to the local geometry.
- Dilatation operator: the generator of scale transformations, whose eigenstates correspond to operators of definite scaling dimension.
- Wilson–Fisher fixed points and the fuzzy sphere: a lattice-like numerical setup in which these critical theories are simulated. · level: research-level

<details><summary>Original abstract</summary>

We show how to estimate operator product expansion (OPE) coefficients of a conformal field theory (CFT) from a single critical ground state. Using the entanglement bootstrap, we reconstruct the dilatation operator from the modular Hamiltonians of spherical caps and compute matrix elements of microscopic densities between its eigenstates. For the three-dimensional Ising, $O(2)$ and $O(3)$ Wilson--Fisher CFTs on the fuzzy sphere, the leading scalar and current estimates agree at the percent level with those obtained from Hamiltonian eigenstates at the same size.

</details>

### [Introduction to renormalization group methods in quantum gravity](https://arxiv.org/abs/2612.28868)
*Renata Ferrero* · `hep-th` · arXiv:2612.28868v1 · relevance 0.21

- **In one sentence**: Lecture notes on the functional renormalization group applied to quantum gravity, focusing on the asymptotic safety scenario, its non-Gaussian fixed point, the Einstein-Hilbert truncation, and the physical content of that fixed point.
- **In plain words**: These lecture notes are a tutorial on how physicists try to make gravity consistent at extremely small distances, where the usual equations break down. The main idea is that gravity might become well-behaved at those scales through a special "fixed point" in how its strength changes with scale, rather than by switching off interactions. The notes walk through the method step by step and discuss what the fixed point would mean physically.
- **Why it matters**: Quantum gravity is one of the central unsolved problems in physics, and asymptotic safety is one of the serious candidate frameworks for it. The text does not report new results, so its value is as a structured introduction to the approach and its links to other programs in quantum gravity.
- **Background needed**: - Quantum field theory: fields and particles treated as quantum objects whose interactions depend on energy or distance scale.
- Renormalization group: a way of tracking how a theory's couplings (interaction strengths) change as you look at shorter or longer distances.
- Fixed point: a scale at which couplings stop changing; a "non-Gaussian" one is a nontrivial version, not the trivial free theory.
- Ultraviolet (UV) completion: a theory that remains well-defined at arbitrarily short distances.
- Effective action and functional flow equation: a tool for tracking how an effective description of a theory changes as scale changes.
- General relativity and the Einstein-Hilbert action: Einstein's theory of gravity written as a mathematical functional of the spacetime metric.
- Truncation: approximating an infinite set of possible terms by keeping only a finite number. · level: research-level

<details><summary>Original abstract</summary>

These lecture notes introduce renormalization group methods in quantum gravity, with emphasis on asymptotic safety. Since the free theory cannot serve as the ultraviolet completion of a quantum field theory of the metric, Wilson's framework suggests an alternative: a non-Gaussian fixed point with finitely many relevant directions. We introduce the functional renormalization group, from the exact flow equation to its application to gravity in the Einstein-Hilbert truncation. In these lectures, we focus on the physical content of the fixed point: essential couplings, relational observables and self-consistent running geometries. Throughout, we highlight the underlying ideas, current developments and the relation to other approaches to quantum gravity.

</details>

## Statistical physics

### [Landau theory of regularized neural networks: critical exponents and initialization](https://arxiv.org/abs/2612.27377)
*Joydeep Chakravarty, Diksha Jain, Ioanna Kourkoulou et al.* · `cs.LG` · arXiv:2612.27377v1 · relevance 0.23

- **In one sentence**: The paper applies Landau mean-field theory to the sparsifying phase transition of regularized neural network weights, classifying transition order by regularizer degree relative to depth, deriving critical exponents, and proposing a mean-field-based weight initialization.
- **In plain words**: The paper studies what happens inside a trained neural network when a penalty pushing its weights toward zero is made stronger. Past a certain strength, many weights snap to exactly zero, a sudden change that the authors describe as a phase transition. They use a standard tool from physics, Landau theory, to classify this change and to derive how it scales, and they report that the scaling is confirmed experimentally.
- **Why it matters**: Borrowing phase-transition ideas from physics gives a principled way to predict when a network will zero out weights, and the text suggests it may also guide how weights are initialized. The text does not give enough detail for me to judge how far the initialization gains generalize, so those claims should be read as the authors' own.
- **Background needed**: - Neural network: a model whose weights are numbers tuned during training.
- Regularization: an added penalty that discourages large or many weights; its strength is a tunable knob.
- Phase transition: a sudden qualitative change in a system as a parameter crosses a threshold, like water freezing.
- Landau theory: a physics framework that describes phase transitions via an energy-like function of an order parameter, here the weights.
- Order of a transition: whether the change is smooth (continuous) or abrupt; the paper ties this to the regularizer's degree versus network depth.
- Critical exponents: numbers describing how quantities scale near the threshold.
- Mean-field theory: an approximation that averages out fluctuations to get tractable predictions.
- Weight initialization: choosing starting values for weights before training. · level: research-level

<details><summary>Original abstract</summary>

The weights of a trained neural network can go from non-zero values to zero as the strength of the regularization is varied beyond a critical threshold. This phase transition can be classified using Landau theory, with the order of the phase transition depending on the degree of the regularizer relative to the network depth. Continuous phase transitions occur when the degree of the regularizer equals depth, and related scaling exponents can be derived using mean-field theory and confirmed experimentally. This mean-field theory provides a novel approach to weight initialization, in some cases leading to faster and more effective training.

</details>

### [Hysteretic dynamics of nonlinear learning in neural networks](https://arxiv.org/abs/2612.27349)
*Omri Lesser, Asadullah Bhuiyan, Debanjan Chowdhury* · `cond-mat.dis-nn` · arXiv:2612.27349v1 · relevance 0.19

- **In one sentence**: Numerical and theoretical study of neural network training when the activation function is only weakly nonlinear, showing a threshold in the nonlinearity strength and hysteresis when that strength is swept up and down.
- **In plain words**: This paper looks at what happens when a neural network's "bending" step is only slightly curved rather than strongly nonlinear. The authors tested several tasks and activation functions and found that the network learns the nonlinear parts much more slowly than the linear parts. When the bending is turned up and down gradually, the network can end up in different final states depending on the direction, a pattern called hysteresis.
- **Why it matters**: The work offers a controlled setting, near a solvable linear limit, where learning behaviour can be analysed in detail. The hysteresis result suggests that memory-like effects can arise in training even without multiple minima in the loss, though the text does not establish how far these findings extend beyond the settings studied.
- **Background needed**: - A neural network is a stack of simple functions trained by adjusting numerical weights to reduce a loss (error) measure.
- An activation function is the bending step applied at each unit; a purely linear one makes the network a linear map.
- Here a small parameter p controls how nonlinear the activation is; p = 0 is the linear baseline.
- A threshold phenomenon means behaviour changes sharply past a critical value p*, rather than smoothly.
- Hysteresis means the outcome depends on the history of a parameter, e.g. sweeping it up versus down gives different end states.
- A loss landscape with multiple minima is a set of different low-error solutions; the authors report that the hysteresis is not explained by this.
- Fixed training time means results are compared after a set number of training steps. · level: research-level

<details><summary>Original abstract</summary>

Neural networks with nonlinear activation functions can approximate any continuous function to arbitrary accuracy if made wide enough. But what happens if the activation function is perturbatively close to being linear? Through numerical experiments and theoretical analysis, we investigate learning in such a setting, where the nonlinearity of the activation is controlled by a small parameter $p$. We find that nonlinear features are learned parametrically slower in $p$ than linear ones, leading to a threshold phenomenon: for a fixed training time, the loss remains close to its linear baseline until $p$ crosses a finite value $p_{*}$. We demonstrate this across different tasks and activation functions, and derive an effective description for the origin of the different rates in solvable limits. We also observe hysteresis during up and down sweeps of $p$; the networks end up in different states after the respective sweeps. We show that this coexistence is not controlled by multiple minima in the loss function. Our results provide a controlled handle on the theory of learning around a solvable limit, and pave the way for further analysis of learning and memory effects in neural networks.

</details>

## Condensed matter

### [Light-induced manipulation of oxygen hybridization in cuprates](https://arxiv.org/abs/2612.27740)
*A. Roll, L. Wang, X. Luo et al.* · `cond-mat.str-el` · arXiv:2612.27740v1 · relevance 0.14

- **In one sentence**: Time-resolved oxygen K-edge resonant inelastic x-ray scattering on La(2-x)Sr(x)CuO4 shows that femtosecond optical excitation transiently increases the copper-oxygen charge-transfer energy, the opposite of the equilibrium doping trend, and this is reproduced by a three-band Hubbard model with Floquet theory pointing to optical dressing.
- **In plain words**: Researchers hit a layer of copper oxide material with a very short laser pulse and used x-rays to watch how the energy balance between copper and oxygen electrons shifts over femtoseconds (quadrillionths of a second). The laser briefly pushes the key energy gap between these electron types upward, which is the reverse of what happens when the material is chemically doped. The effect grows with doping, and the material's collective electron oscillation (plasmon) softens and broadens.
- **Why it matters**: It tests whether light can be used to reshape the local energy levels that govern magnetism and superconductivity in strongly interacting materials, not just the bands of simpler metals. The text supports the claim within the authors' simulations, but the broader use for controlling superconductivity is a possibility the text does not establish.
- **Background needed**: - Cuprates are copper-oxide compounds; La(2-x)Sr(x)CuO4 is a well-studied example that becomes superconducting when doped with holes (missing electrons).
- Charge-transfer energy: the energy cost of moving an electron between copper and oxygen orbitals; it sets low-energy electronic and magnetic behavior.
- Resonant inelastic x-ray scattering (RIXS): x-rays that bounce off electrons and lose energy, revealing excitations; time-resolved use adds a pump laser pulse.
- Optical dressing / Floquet theory: a strong periodic light field effectively changes a material's energy levels while it is on.
- Three-band Hubbard model: a simplified theoretical model of copper and oxygen orbitals with electron-electron repulsion, used for simulations.
- Plasmon: a collective oscillation of the electron density. · level: research-level

<details><summary>Original abstract</summary>

Optical dressing is well established as a means of controlling electronic bands in weakly correlated materials, but how it modifies local orbital energies in strongly correlated systems remains unresolved. In cuprates, the interplay between copper and oxygen states governs the low-energy electronic and magnetic properties and can be probed through charge-transfer transitions between these orbitals. Here we use time-resolved resonant inelastic x-ray scattering at the oxygen $K$-edge to track these transitions in La$_{2-x}$Sr$_x$CuO$_4$ across superconducting and overdoped metallic regimes. Femtosecond photoexcitation promptly increases the charge-transfer energy scale, opposite to its decrease under equilibrium hole doping. This transient increase grows with hole doping, while the low-energy plasmon softens and broadens. Many-body simulations of a three-band Hubbard model reproduce the charge-transfer hardening, and Floquet theory supports optical dressing as the leading mechanism in the simulated response. Our results identify the manipulation of metal-ligand energies as a key route for extending optical Hamiltonian engineering to strongly correlated electronic states.

</details>

### [Exchange couplings of honeycomb Kitaev candidates from first principles: the role of the bridge angle](https://arxiv.org/abs/2612.28161)
*Nicolas Tancogne-Dejean, Paulo R. Pires, Miguel A. L. Marques et al.* · `cond-mat.mtrl-sci` · arXiv:2612.28161v1 · relevance 0.12

- **In one sentence**: First-principles study of exchange couplings (including the Kitaev, Gamma and Heisenberg terms) in 55 honeycomb and hyperhoneycomb Ir4+, Rh4+, Ru3+ and Co2+ compounds near the convex hull of the Alexandria database, linking the sign of the off-diagonal Gamma coupling to the metal-ligand-metal bridge angle and proposing Na3Li(RhO3)2 as a candidate.
- **In plain words**: The paper looks for materials that could host a "quantum spin liquid," a state where magnetic moments stay disordered even at very low temperature instead of settling into a pattern. Using computer calculations of electron behaviour, the authors estimated the magnetic interactions in 55 candidate compounds and found that a key interaction changes sign depending on the angle of the chemical bonds linking neighbouring metal atoms. They also report one not-yet-made rhodium compound, Na3Li(RhO3)2, that their calculations suggest is more favourable for a spin liquid than the known material alpha-RuCl3.
- **Why it matters**: Every previously studied candidate in this family orders magnetically, so a way to tune the couplings toward a spin liquid is a useful design guide for experimentalists. The claims rest on calculations and a proposed, unsynthesized compound, so they need experimental confirmation before being taken as established.
- **Background needed**: - Spin: a tiny quantum magnetic moment on each atom; spin-1/2 is the simplest case.
- Quantum spin liquid: a magnetic state with no ordered pattern even at absolute zero, driven by quantum entanglement.
- Kitaev model: an idealised honeycomb-lattice spin model whose exact solution is a spin liquid; the Kitaev coupling K is its bond-dependent interaction.
- Other couplings: Gamma (an off-diagonal term), and Heisenberg (a plain isotropic interaction) compete with K and usually cause magnetic order.
- Bridge angle: the metal-ligand-metal angle through which magnetic exchange travels; small changes alter the sign of couplings.
- Density-functional theory and Wannier models: standard computational tools for estimating electronic structure and effective interactions.
- Exact diagonalization: solving the quantum model numerically for small clusters of spins.
- Convex hull: a stability criterion in materials databases; compounds on it are thermodynamically stable against decomposition into competing phases.
- Mott insulator: a material that is an insulator because electron-electron repulsion, not band filling, localises electrons. · level: research-level

<details><summary>Original abstract</summary>

In the Kitaev model, bond-dependent Ising couplings between spins 1/2 on a honeycomb lattice lead to a quantum spin liquid. Up to now, every candidate material studied in this context orders magnetically, because other exchange couplings compete with the Kitaev coupling K. We computed the exchange couplings of 55 honeycomb and hyperhoneycomb compounds of Ir4+ , Rh4+ , Ru3+ and Co2+ that lie on or close to the convex hull of the Alexandria database. We used Wannier models of density-functional calculations and exact diagonalization of small clusters to compute the effective electronic parameters of these materials. In the d5 compounds, we found that the off-diagonal coupling {\Gamma} is positive when the metal-ligand-metal bridge angle is small, and negative when it is larger than about 98{\deg}. The sign change comes from the hopping between the xy orbitals of neighbouring ions, which changes sign near 97{\deg}. Incorporating lithium in the honeycomb layer of Na2 IrO3 and Na2 RhO3 closes the bridge angle by about 2{\deg} and brings {\Gamma} close to zero. The resulting rhodate Na3 Li(RhO3)2 , which lies on the convex hull but has not yet been synthesized, is a Mott insulator with jeff = 1/2 moments. Exchanging its Li and Na costs 0.55 eV per pair, and the antisites that form at equilibrium change the couplings little. The Kitaev fraction of Na3Li(RhO3)2 , the share of K in the couplings, is 0.84 with six-site clusters, against 0.55 for {\alpha}-RuCl3 in its measured structure. Exact diagonalization on 24 sites gives both compounds a zigzag ground state, but Na3 Li(RhO3)2 has a considerably more robust spin liquid phase. Finally, in the edge-sharing cobaltates the exchange through the ligands makes the Heisenberg coupling ferromagnetic and larger than K.

</details>

## Particle physics

### [Neutrino masses from inelastic dark matter in light of LZ](https://arxiv.org/abs/2612.27388)
*David McKeen, John N. Ng, Douglas Tuckler et al.* · `hep-ph` · arXiv:2612.27388v1 · relevance 0.24

- **In one sentence**: A proposed inelastic dark matter model, with a spontaneously broken U(1)_D gauge symmetry, softly broken lepton number, and kinetic mixing with the photon, links a dark matter mass splitting to the light neutrino mass scale at loop level and is tested against a recent LZ high-energy event.
- **In plain words**: The paper responds to a high-energy event reported by the LZ experiment, a large underground detector that searches for dark matter particles. The authors build a theoretical model in which dark matter scatters by changing into a slightly heavier state, and in which the small mass difference between these states is tied to the tiny masses of neutrinos. They report that explaining both the event rate and the neutrino masses favours dark matter below about 500 GeV and a force carrier (dark photon) above about 10 GeV.
- **Why it matters**: It tries to connect two open puzzles, the origin of neutrino masses and the nature of dark matter, within one model that can be checked against experiments. Whether it is right depends on the LZ event being confirmed and on the model's predictions surviving other searches; the abstract says a two-Higgs version is needed to fit terrestrial dark photon searches and solar neutrino limits.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; detectors look for rare collisions with ordinary atoms.
- Inelastic dark matter: a model where a dark matter particle scatters into a slightly heavier partner state, which changes which collisions are possible.
- Neutrinos: nearly massless particles whose small masses are not explained by the Standard Model; a leading idea is that they arise through quantum loop effects.
- Gauge symmetry U(1)_D: a hidden force with its own carrier particle (dark photon); "spontaneously broken" means its symmetry is hidden at low energy, giving the carrier mass.
- Kinetic mixing: a weak coupling between the dark photon and the ordinary photon, which lets dark matter interact with normal matter.
- Lepton number: a conserved quantity counting electrons, muons, tau and neutrinos; "softly broken" means a small controlled violation.
- Two-Higgs model: an extension with two Higgs-type scalar fields.
- Loop level: the effect arises from quantum virtual particles, so it is suppressed and naturally small. · level: research-level

<details><summary>Original abstract</summary>

We build an inelastic dark matter model that can explain the recent high-energy event seen at the LZ experiment where the dark matter mass splitting is connected at the loop level to the light neutrino mass scale. This involves a spontaneously broken gauged U(1)$_D$ and softly broken global lepton number. Inelastic dark matter scattering is realized through kinetic mixing of the U(1)$_D$ gauge boson with the photon. Explaining the observed scale of neutrino masses and the LZ scattering rate favours dark matter masses below about $500~{\rm GeV}$ and dark photon masses above about $10~{\rm GeV}$ with a kinetic mixing angle above $10^{-3}$. A two-Higgs U(1)$_D$ model allows this to be compatible with terrestrial dark photon searches and strong constraints on neutrinos from dark matter annihilation in the sun.

</details>

### [Dark Matter from a Second-Order Phase Transition](https://arxiv.org/abs/2612.27342)
*Edward W. Kolb, Gio Leone, Sarunas Verner* · `hep-ph` · arXiv:2612.27342v1 · relevance 0.21

- **In one sentence**: A dark matter scalar gains its mass from a coupling to a second scalar that undergoes a second-order thermal phase transition, producing dark matter via non-adiabatic mass generation whose modes obey the Airy equation.
- **In plain words**: The paper proposes a way that dark matter particles could be created in the early universe, when a background field changed smoothly from one state to another as it cooled. A dark matter particle gets its mass from this field, so the mass switches on quickly at the transition and particles are produced. The authors report that, by evolving the field numerically from a small starting displacement that survives reheating, they reproduce the observed dark matter abundance, with nearly 90% made during the field's first roll.
- **Why it matters**: It offers a production mechanism for dark matter that does not rely on the usual thermal freeze-out or on slow changes of mass, which may be of interest to model builders studying heavy dark matter tied to early-universe phase transitions. The text does not discuss experimental tests or detailed constraints, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Dark matter: unseen matter making up most of the universe's mass, whose abundance is measured from cosmology.
- Scalar field: a field with a single value at each point in space, which can carry energy and give masses to particles.
- Second-order (continuous) phase transition: a change of state, like water freezing smoothly, where the order parameter grows gradually from zero below the critical temperature T_c.
- Thermal equilibrium minimum: the field value the background settles into at a given temperature.
- Non-adiabatic mass generation: the mass changes faster than the particle's modes can adjust, so particles are created.
- Airy equation: a standard second-order differential equation whose solutions describe the particle modes here.
- Hubble rate H: the expansion rate of the universe, which sets the time scale of the process.
- Reheating: the period after inflation when the universe is refilled with hot particles. · level: research-level

<details><summary>Original abstract</summary>

A stable dark matter scalar $\chi$ can obtain a mass from its coupling to a scalar field $\phi$ that undergoes a second-order thermal phase transition. If $\phi$ tracks its equilibrium minimum through the transition, the condensate contribution to the squared mass of $\chi$ switches on linearly at the critical temperature $T_c$, creating $\chi$ particles through non-adiabatic mass generation. The $\chi$ modes obey the Airy equation, and the yield is set by the momentum scale $k_*^3 = 2m_\chi^2H_c$, with $H_c$ the Hubble rate at $T_c$. For example, if $T_c\sim10^{12}\,\mathrm{GeV}$, this would account for dark matter with $m_\chi \sim 10^{8}\,\mathrm{GeV}$. Evolving $\phi$ numerically from a small displacement that survives reheating, we reproduce the observed dark matter abundance, with nearly $90\%$ produced in the first roll of $\phi$.

</details>

## Nuclear physics

### [Simulation of $^6$Be, $^8$He and $^{18}$O in Noisy Digital Quantum Hardware](https://arxiv.org/abs/2612.27411)
*Arnau Mor\'on, Emanuele Costa, Joan Ainaud-Fondevila et al.* · `nucl-th` · arXiv:2612.27411v1 · relevance 0.09

- **In one sentence**: The paper runs ADAPT variational quantum eigensolver shell-model calculations with a pair encoding on two trapped-ion and superconducting quantum processors for 6Be, 8He and 18O, and finds hardware noise rather than shot noise limits accuracy.
- **In plain words**: Physicists want to use quantum computers to work out the energy levels of atomic nuclei, but today's machines are noisy and error-prone. This paper tries that on three nuclei, using a compact way of encoding pairs of nucleons that halves the number of quantum bits needed. The reported ground-state energies are within 0.5% of the exact value for 6Be, and within 5.6% and 3.3% for 8He and 18O, with the main errors coming from hardware noise rather than from measurement randomness.
- **Why it matters**: It is a concrete hardware test of nuclear structure calculations on real devices, and it documents which error types dominate, which is useful for judging what near-term quantum computers can do. The text does not claim a practical advance beyond these small cases, and its wider significance is uncertain.
- **Background needed**: - Atomic nucleus: a core of protons and neutrons; the "valence space" is the set of orbitals where the outermost nucleons move.
- Ground-state energy: the lowest energy a nucleus can have; comparing it with the exact value measures accuracy.
- Qubit: the basic unit of a quantum computer; a pair encoding stores a pair of nucleons using fewer qubits.
- Variational quantum eigensolver: a hybrid method where a quantum circuit prepares a trial state and a classical optimizer tunes its settings to lower the measured energy.
- ADAPT: a version that builds the circuit one operator at a time, choosing the most useful one at each step.
- Noise and error mitigation: hardware errors corrupt results; readout-error and basis-averaging corrections reduce them without full error correction.
- Shot noise: random statistical scatter from taking a finite number of measurements.
- Trapped-ion and superconducting processors: two different physical technologies for building qubits. · level: research-level

<details><summary>Original abstract</summary>

Simulating nuclear structure on current quantum hardware requires shallow circuits and careful treatment of noise. We perform nuclear shell model simulations for nuclei with only protons or neutrons in the valence space using a pair encoding, which halves the number of qubits needed and greatly simplifies the representation of two-nucleon interactions. We use the ADAPT variational quantum eigensolver algorithm and run our simulations at the IonQ Forte trapped-ion and the Qmio superconducting processors. For the latter, we implement readout-error and basis averaging error mitigation techniques. We prepare the ground state with the greedy gradient-free approach, and measure the energy with a single computational-basis measurement plus a sign measurement in a rotated basis. In both platforms, our results for the ground-state energy of 6Be show a relative error of less than 0.5% with respect to the exact result. For 8He and 18O we reach relative errors of 5.6% and 3.3%, respectively. Overall, we find that hardware noise, rather than shot noise, limits the accuracy. The main errors we experience modify the orbitals occupied by the nucleon pairs, do not conserve nucleon number, and flip the sign of some energy contributions.

</details>

### [Exact resistive electromagnetic fields on a Bjorken background: general solution, late-time attractor, and field-driven longitudinal acceleration in quark-gluon plasma](https://arxiv.org/abs/2612.28546)
*M. Haddadi Moghaddam* · `nucl-th` · arXiv:2612.28546v1 · relevance 0.09

- **In one sentence**: The paper gives an exact solution of resistive Maxwell equations for transverse electromagnetic fields on a fixed Bjorken-expanding background, its late-time attractor, and the field-driven longitudinal acceleration of a linearized quark-gluon plasma fluid, with implications for Λ hyperon polarization splitting at RHIC.
- **In plain words**: The paper concerns the very hot, short-lived droplet of matter (quark-gluon plasma) formed when heavy nuclei collide at high energy, and the electric and magnetic fields that exist inside it. The authors write down the full mathematical solution for how these fields evolve over time for arbitrary starting conditions, and show that they settle toward a fixed pattern at late times, a pattern that is reached only after the plasma would already have cooled away. They then estimate how the fields push the plasma along the beam direction and what this would do to the spin alignment of Λ particles measured by STAR.
- **Why it matters**: The paper offers a closed-form solution and a specific, testable prediction: the polarization splitting should grow by a factor of 3-5 between midrapidity and y=3 under the authors' profile, unlike a nearly flat profile from an earlier separable solution. The text reports the STAR comparison as compatible at some freeze-out times and 1.6-2.5σ high at 2.5 fm, so the match with data is only partial and depends on modelling choices.
- **Background needed**: - Quark-gluon plasma: a hot, dense state of matter made of free quarks and gluons, created in heavy-ion collisions at RHIC and LHC.
- Bjorken expansion: a simplified model in which the matter expands longitudinally along the beam axis, described by proper time τ and spacetime rapidity η.
- Rapidity: a measure of speed along the beam direction; Y is the fluid's rapidity and η the spacetime rapidity.
- Resistive Maxwell equations: the classical equations of electromagnetism including electrical conductivity σ of the plasma.
- Attractor: a late-time solution that many different starting conditions converge to.
- Kummer functions and Wronskians: special functions and a determinant identity used to build and normalize the solutions.
- Λ-Λ̄ polarization splitting: a difference in spin alignment between Λ and anti-Λ hyperons, measured by STAR, used as a probe of electromagnetic fields.
- Fermi/fm: 1 fm is 10^-15 m; the plasma lifetime is of order a few fm/c. · level: research-level

<details><summary>Original abstract</summary>

We present the general exact solution of the resistive Maxwell equations for transverse electromagnetic fields on a fixed Bjorken background, for arbitrary initial rapidity profiles (the fluid response is treated to linear order). Each mode is a combination of Kummer functions of $\sigma\tau$, with coefficients from a closed-form Wronskian. At late times the solution approaches the attractor $b_y=c_\infty(\eta)/\tau$, $e_x=-c_\infty'(\eta)/(\sigma\tau^2)$, with $c_\infty(\eta)$ given by Gamma-function ratios of the initial data, reached only for $\tau\gg1/\sigma\approx43$ fm, beyond the plasma lifetime. The solution extends and generalizes the separable accelerating-expansion solution of arXiv:2002.09752, whose Maxwell part is this attractor, and the integer-mode solutions of arXiv:1911.05455; it also extends to $\sigma\propto\tau^{-a}$ ($a<1$). Coupling the exact fields to the linearized fluid, we isolate the field-driven longitudinal acceleration. For realistic initial fields at RHIC and LHC we find $|Y-\eta|\le2.3\times10^{-5}$ and $\lambda-1=(3.8$-$5.3)\times10^{-6}$ at $\tau=1$ fm, $\eta=1$; a nonlinear Cauchy evolution shows that the large acceleration of the separable solution is carried by its initial longitudinal flow. At RHIC freeze-out the midrapidity $\bar\Lambda$-$\Lambda$ polarization splitting is 0.01-0.03% for $\tau_{fo}=5$-10 fm, compatible with STAR, and 0.12% at 2.5 fm, 1.6-2.5$\sigma$ above the STAR value. The charge-odd directed-flow slope has the sign observed by STAR in peripheral collisions. For $\tau_{fo}=5$-10 fm the splitting grows by a factor of 3-5 between $y=0$ and 3, whereas the separable profile gives a nearly flat splitting: a testable signature.

</details>

## Quantum information and computing

### [Interactive Quantum Machine Learning with Recurrence-Regulated Entanglement](https://arxiv.org/abs/2612.27779)
*Tailong Xiao, Xiaoyang Deng, Jingkun Liu et al.* · `quant-ph` · arXiv:2612.27779v1 · relevance 0.23

- **In one sentence**: The paper proposes coupling recurrent neural networks with parameterized quantum circuits, so that a classical recurrent network generates the circuit parameters layer by layer, and reports two diagnostics (adjacent-layer parameter correlation and half-chain entanglement entropy) as evidence of regulated entanglement growth.
- **In plain words**: Quantum machine learning uses quantum circuits as trainable models, but these circuits can be hard to train and their entanglement (a strong quantum link between parts of a system) can grow in uncontrolled ways. This paper uses a classical recurrent neural network, a type of model that remembers earlier inputs, to set the adjustable settings of successive quantum circuit layers. The authors say this controlled growth of entanglement helps the circuit stay trainable, and they report applying the approach to forecasting, sequence translation, and estimating a quantum system's ground state.
- **Why it matters**: Trainability problems such as barren plateaus are a central obstacle to scaling quantum machine learning, so a control scheme that addresses them is relevant to that field. The text does not give benchmark comparisons or quantitative results, so its practical value relative to existing methods cannot be judged from this summary alone.
- **Background needed**: - Quantum circuit: a sequence of adjustable quantum operations whose settings (parameters) can be tuned by training, like weights in a neural network.
- Barren plateau: a flat training landscape where gradients vanish, making optimization very slow as circuits grow.
- Entanglement: a quantum correlation between parts of a system; entanglement entropy is a number measuring how much two halves of a system are entangled.
- Recurrent neural network: a classical model that processes sequences step by step while carrying a memory of earlier steps.
- Ground-state estimation: finding the lowest-energy state of a physical system, a standard task in quantum physics.
- Forecasting and sequence-to-sequence translation: predicting future values of a time series and mapping one sequence to another. · level: research-level

<details><summary>Original abstract</summary>

Quantum machine learning offers a route to learning models that exploit quantum superposition and entanglement, but its practical scalability is hindered by barren plateaus, limited coherence times, and the high training cost of parameterized quantum circuits. Here we introduce an interactive quantum machine learning framework that couples recurrent neural networks with parameterized quantum circuits through data encoding, circuit control, and objective design. Multimodal classical inputs are serialized and processed by recurrent networks to generate latent control variables, which are then mapped to the parameters of consecutive quantum layers. This recurrent control transfers temporal memory correlations into the quantum circuit and regulates entanglement growth without imposing a predefined control rule. We quantify this mechanism using two physical diagnostics: the adjacent-layer parameter correlation approaches unity under recurrent control, while the half-chain entanglement entropy grows in a regulated rather than saturated manner. The framework supports both classical data and quantum-state inputs, and we demonstrate its applicability to nonlinear forecasting, sequence-to-sequence translation, and quantum groundstate estimation. These results establish recurrent quantum control as a trainability-aware route to programmable quantum feature maps for hybrid learning.

</details>

### [Photonic cluster states across time and frequency](https://arxiv.org/abs/2612.29116)
*\'Emilie Gillet, Bastien Oriot, Ra\'ul Leonardo Rinc\'on Celis et al.* · `quant-ph` · arXiv:2612.29116v1 · relevance 0.17

- **In one sentence**: The paper reports the first experimental generation of a time-frequency multiplexed continuous-variable photonic cluster state, using successive pulses from a spectrally multimode squeezed-light source at 100 MHz, with squeezed nullifiers observed in six spectral supermodes and tomography across 30 time-frequency modes.
- **In plain words**: Researchers built a special kind of linked quantum state out of laser light, where information is spread across both the timing of light pulses and the different colours (frequencies) within them. Such linked states are a raw resource for quantum computers that work by measuring qubits in sequence. The team measured the state across 30 time-frequency slots and also showed, in computer simulations, how the built-in memory of the light could help forecast time series.
- **Why it matters**: It shows that combining time and frequency multiplexing can produce a large linked quantum state in a practical optical setup, which may help scale photonic quantum computing. The link to quantum machine learning (quantum reservoir computing for forecasting) is only supported by numerical simulations in the text, not by a hardware demonstration.
- **Background needed**: - Photonic quantum computing encodes information in light; continuous-variable means information is carried in quantities like light's amplitude and phase rather than single photons.
- Multiplexing means packing many independent quantum modes into one system, here by using different pulse times (time bins) and different colours (spectral supermodes).
- A cluster state is a large entangled network of modes; measurement-based quantum computing performs computation by measuring its modes in order.
- Squeezed light has reduced noise in one measured quantity at the cost of increased noise in another; "squeezed nullifiers" are the combinations used to certify the entanglement.
- Quantum state tomography reconstructs the full quantum state from measurements; the expectation-maximization algorithm is a statistical fitting method used for this.
- Quantum reservoir computing uses a physical system's dynamics as a memory-rich processor for time series prediction. · level: research-level

<details><summary>Original abstract</summary>

Multiplexing across the degrees of freedom of light provides a powerful route towards scalable photonic quantum technologies. Beyond increasing the number of accessible quantum modes, combining different degrees of freedom can provide complementary functionalities for quantum computing and quantum machine learning. While experimental implementations have so far predominantly relied on either temporal or spectral multiplexing, their combination enables the generation of large-scale cluster states for measurement-based quantum computing and naturally accommodates the multidimensional input encoding and temporal memory required by quantum reservoir computing. Here, we report the first experimental generation of a time-frequency multiplexed continuous-variable cluster state by entangling successive pulses from a spectrally multimode squeezed-light source at telecommunication wavelengths operating at a repetition rate of 100 MHz. We observe squeezed nullifiers in six independently addressable spectral supermodes and perform quantum state tomography jointly across 30 time-frequency modes using a physically constrained expectation-maximization algorithm. We derive a protocol for quantum state teleportation across frequency modes and time bins, and demonstrate through numerical simulations based on the experimentally characterized resource how intrinsic optical memory can be exploited for nonlinear time series forecasting without electronic feedback. Our results establish time-frequency multiplexing as a versatile architecture for photonic quantum computing and quantum machine learning.

</details>

## Optics and atomic physics

### [From disorder endured to disorder harnessed: the transmission matrix for imaging, quantum optics and computing in complex media](https://arxiv.org/abs/2612.28721)
*Sylvain Gigan* · `physics.optics` · arXiv:2612.28721v1 · relevance 0.18

- **In one sentence**: A review of the transmission matrix, a matrix that maps how light entering a scattering medium emerges on the other side, revisiting its 2010 measurement and its use across imaging, quantum optics, optical computing and biophysics.
- **In plain words**: Light passing through something cloudy or scattering, such as frosted glass or biological tissue, gets scrambled, so it is hard to see or control. This review looks back at a method, first reported in 2010, that measures how such a material transforms incoming light, and then shows how that single measured description can be used in several different ways. The authors also discuss where the approach falls short and what remains to be solved.
- **Why it matters**: Scattering blurs images and limits light-based tools in medicine and communications, so a practical way to undo or exploit that scrambling could matter across several fields. The text itself only describes the scope of applications in general terms and does not give specific results, so its practical impact is not established from this excerpt alone.
- **Background needed**: - Scattering: when light bounces off many small irregularities, as in fog, paint, or tissue, its path gets randomized.
- Transmission matrix: a table of numbers that records how each input light pattern turns into each output pattern through a scattering material.
- Mesoscopic physics: the study of systems that are between the tiny (atomic) and the large (everyday) scale, where wave interference effects remain visible.
- Wavefront shaping: adjusting the shape of an incoming light wave so that, after scattering, it focuses or forms a desired pattern.
- Quantum optics: the study of light whose behaviour requires quantum physics, such as single photons or entangled pairs. · level: research-level

<details><summary>Original abstract</summary>

The propagation of waves in complex media, and of optical waves in particular, is a very active field of research. In this article, we revisit the measurement of the transmission matrix of light through a scattering medium, introduced in 2010, which laid the foundation for our group's work. Starting from its roots in mesoscopic physics, we show how a single object, the transmission matrix, can be read in three complementary ways, and we review the applications it has found across a range of fields, from biological imaging to quantum optics, and from optical computing to biophysics. We conclude with some reflections on the limitations of the approach and the challenges ahead.

</details>

### [Methods in Theoretical Quantum Optics](https://arxiv.org/abs/2612.27915)
*Andrea Aiello* · `quant-ph` · arXiv:2612.27915v1 · relevance 0.13

- **In one sentence**: Graduate lecture notes on the operator-algebra and phase-space methods of theoretical quantum optics, covering disentangling of operator exponentials, Wigner and P quasi-probability functions, and POVMs with Naimark's theorem, with 116 worked exercises.
- **In plain words**: These are teaching notes that collect the mathematical toolkit physicists use to describe light at the quantum level. They walk through the rules for rearranging quantum operators and explain how quantum measurements can be compared with ordinary random variables. The notes solve one key rearrangement problem three different ways and include many exercises with full answers.
- **Why it matters**: The text is a textbook-style collection of methods rather than a new result, so its value is as a reference for students and researchers in quantum optics. The text does not claim new findings, and it does not indicate connections beyond quantum optics.
- **Background needed**: - Quantum harmonic oscillator and its creation and annihilation operators
- Operators that do not commute, and why their order matters
- Basic linear algebra: vector spaces, matrices, Dirac (bra-ket) notation
- Probability distributions and expectation values
- Familiarity with the electromagnetic field as a set of oscillators is helpful
- Groups SU(2) and SU(1,1) are mentioned; no prior group theory is strictly needed to read the overview · level: research-level

<details><summary>Original abstract</summary>

These lecture notes, based on a graduate course given at the University of Erlangen-Nuremberg, present the mathematical methods that theoretical quantum optics uses every day, with complete derivations. After the quantum harmonic oscillator and the quantization of the electromagnetic field, the notes develop the algebra of bosonic operators: functions of operators, normal and antinormal ordering, and the disentangling of operator exponentials. The disentangling problem is solved by three independent methods, compared side by side: differential equations for the coefficients, faithful two-dimensional representations of SU(2) and SU(1,1), and the technique of integration within an ordered product (IWOP) introduced by Fan Hong-yi, which is rarely covered in standard textbooks. A theorem on the normal ordering of products of exponentials gives the normally ordered vacuum projector, which yields an independent derivation of the position eigenstates. Quantum observables are compared with classical random variables through the spectral theorem in Dirac notation, which leads to quasi-probability distributions for incompatible observables. The phase-space part treats the Wigner function as a Liouville representation built on the Weyl operators, coherent states and their Bargmann representation, the reconstruction of an operator from its diagonal coherent-state matrix elements, and the Glauber-Sudarshan P function. The notes close with functional derivatives, the quantum beam splitter, and positive operator-valued measures with Naimark's theorem. Three appendices summarize linear spaces, probability and commutator identities. Every lecture and appendix ends with exercises with complete solutions, 116 in all.

</details>

## Fluids and plasma

### [Gyrokinetics in an inhomogeneous solar wind](https://arxiv.org/abs/2612.28228)
*Vincent David, Toby Adkins, Jonathan Squire et al.* · `physics.plasm-ph` · arXiv:2612.28228v1 · relevance 0.10

- **In one sentence**: The paper generalizes low-frequency gyrokinetic theory to arbitrary magnetic geometry by splitting plasma dynamics into a driven stationary equilibrium and turbulent fluctuations on top of it, with an expanding-flux-tube reduced model extending inhomogeneous turbulence to the ion Larmor scale.
- **In plain words**: Hot, nearly collisionless plasma, such as the solar wind streaming from the Sun, is full of turbulent swirls, and an open question is how that turbulence splits its energy between ions and electrons, and between motion across and along the magnetic field. Most theories assume an idealized, uniform setup that can leave out the effect of large-scale gradients on the turbulence. This paper builds a version of the theory that works for any magnetic geometry, treating a steady background flow as separate from the turbulence riding on it.
- **Why it matters**: Solar wind heating is a long-standing puzzle in space physics, and the paper's equations show explicitly how background gradients and field geometry can change the turbulence. The text says the equations recover known slab and rotating-tokamak limits, but it does not report numerical results, so the practical impact on heating predictions is not yet shown here.
- **Background needed**: - Plasma: a gas of charged particles (ions and electrons) that is electrically conductive and responds strongly to magnetic fields.
- Solar wind: the stream of charged particles flowing outward from the Sun, a natural laboratory for plasma turbulence.
- Turbulence heating: how energy cascading through chaotic fluctuations ends up as heat in ions versus electrons, and in directions across versus along the magnetic field.
- Weakly collisional: particles rarely collide, so the plasma does not behave like an ordinary fluid.
- Gyrokinetics: a simplified theory that averages out the fast spiraling of particles around field lines, valid for slow, low-frequency turbulence.
- Slab geometry: an idealized setup with a uniform magnetic field; a tokamak is a donut-shaped fusion device with a twisted field.
- Ion Larmor scale: the characteristic size of an ion's circular gyration around a field line. · level: research-level

<details><summary>Original abstract</summary>

How turbulent heating is partitioned in weakly collisional plasmas remains an open question. Despite extensive efforts to predict the ion-to-electron and perpendicular-to-parallel heating ratios in the solar wind and other astrophysical plasmas, most studies assume slab or other idealized geometries that can omit the effects of large-scale gradients on the turbulence itself. In this work, we focus on low-frequency turbulence and generalize existing gyrokinetic theory to arbitrary magnetic geometry. We separate plasma dynamics into a prescribed, stationary equilibrium sustained by a source term, and turbulent fluctuations evolving within that equilibrium. While our primary motivation is the solar wind, this model applies more generally to low-frequency plasma turbulence. The resulting equations make explicit how equilibrium gradients and magnetic geometry enter the turbulent dynamics, and hence how they can affect the partition of turbulent heating. In appropriate limits, they recover known slab and rotating-tokamak gyrokinetics and, for an expanding flux tube, yield a reduced model that extends inhomogeneous turbulence to the ion Larmor scale.

</details>

### [Velocity Condensation in Periodic Sub-Alfv\'enic Turbulence](https://arxiv.org/abs/2612.27583)
*A. Lazarian, Jungyeon Cho* · `astro-ph.HE` · arXiv:2612.27583v1 · relevance 0.08

- **In one sentence**: A physical model for the "velocity condensate" seen in periodic simulations of sub-Alfvénic MHD turbulence, arguing that it forms via inverse transfer of quasi-2D motions at the box scale, is self-limited by a natural angular dispersion of field directions, and is a finite-box effect that yields the reported magnetic-to-kinetic energy scaling.
- **In plain words**: This paper looks at a computer-simulated plasma (an electrically conducting gas stirred by magnetic fields) in a box with repeating edges. In such boxes, the motion piles up into a large, slow, mostly sideways flow at the size of the box itself. The authors propose a model for how this pile-up forms, stops growing, and why it makes the kinetic energy (energy of motion) look larger than the magnetic energy in these simulations.
- **Why it matters**: The authors argue the effect comes from the finite size of the simulation box, so it should not be used to change the Davis–Chandrasekhar–Fermi method for estimating magnetic field strength in astrophysical gas clouds. That claim matters for how astronomers read those estimates, but whether it holds depends on the model's assumptions, which the summary text alone does not let me check.
- **Background needed**: - Alfvén Mach number (M_A): ratio of the turbulent speed to the Alfvén wave speed; "sub-Alfvénic" means the motions are slower than the magnetic field's wave speed, so the field strongly guides them.
- Magnetohydrodynamics (MHD): the physics of electrically conducting fluids coupled to magnetic fields.
- Turbulent cascade: energy moving from large to small scales; "inverse" transfer means energy moving to larger scales instead.
- Quasi-two-dimensional (Q2D) motion: flow that is nearly flat in one direction, as in a thin layer.
- Periodic box: a simulation domain whose opposite edges are joined, so its size limits the largest possible motions.
- Davis–Chandrasekhar–Fermi (DCF) estimate: a common method that infers magnetic field strength in space gas from how much gas motion bends field lines.
- Condensate: energy piled up at the largest scale of the box. · level: research-level

<details><summary>Original abstract</summary>

Considering a periodic numerical domain, we develop a physical model for the velocity condensate found in companion simulations of velocity-driven sub-Alfv\'enic turbulence. A condensate forms when the box interrupts the weak MHD cascade, allowing locally quasi-two-dimensional motions to undergo inverse perpendicular transfer and accumulate at the box scale. The condensate therefore takes place for sub-Alfv\'enic turbulence. Its growth is self-limiting. Scale-dependent magnetic-field wandering establishes a self-sustained distribution of relative directions between the injection- and box-scale coarse-grained fields, with rms width $\sigma_{\theta,0}\sim M_A^2$, where $M_A$ is the Alfv\'en Mach number. This natural angular dispersion is part of the stationary turbulent state and permits locally quasi-two-dimentional (Q2D) motions at different scales to remain dynamically connected. Condensate shear changes this pre-existing inter-scale angle distribution. Feeding is progressively reduced as the shear-induced displacement approaches its natural rms width and becomes ineffective once the displacement lies outside the range normally sampled by the turbulence. Because both the natural angular dispersion and the shear-induced displacement inherit the same sub-Alfv\'enic geometry, the arrested condensate velocity is nearly independent of Alfv\'enic Mach number in fixed box geometry. A predominantly kinetic condensate added to an approximately Alfv\'enic three-dimensional kinetic component consequently produces kinetic energy excess and the magnetic-to-kinetic energy scaling previously reported in periodic sub-Alfv\'enic simulations. We argue that this scaling reflects a finite-box effect and therefore does not by itself provide a basis for modifying Davis--Chandrasekhar--Fermi magnetic-field estimates in astrophysical systems.

</details>

## Biological physics

### [Tuning crista membrane spontaneous curvature through cardiolipin protonation](https://arxiv.org/abs/2612.27614)
*Yorgos Chatziantoniou, Matej Kandu\v{c}, H\'el\`ene Berthoumieux* · `cond-mat.soft` · arXiv:2612.27614v1 · relevance 0.16

- **In one sentence**: All-atom molecular dynamics simulations measure the spontaneous curvature of model cristae membranes built from asymmetric, S-shaped periodic bilayers, and show how cardiolipin content and its protonation state shift that curvature.
- **In plain words**: Mitochondria, the energy-producing parts of cells, have folded inner membranes called cristae, and their shape depends on how the membrane wants to bend. This paper uses computer simulations of model membranes to measure that natural bending tendency, using a lipid called cardiolipin. The authors find that a singly deprotonated form of cardiolipin pushes the membrane to bend in one direction more strongly as its amount rises, while a doubly deprotonated form does not.
- **Why it matters**: Membrane bending tendency is a physical driver of how cristae take shape, so a protonation-dependent switch could be a way cells regulate that shape. The text itself only describes simulations of model membranes, so any link to living mitochondria is a suggestion the authors frame as potential rather than demonstrated.
- **Background needed**: - Mitochondria: cell compartments that make most of a cell's usable energy; their inner membrane folds into cristae.
- Spontaneous curvature: the bend a membrane prefers when it is relaxed, measured here per nanometre; a value of -0.055 per nm corresponds to a radius of about 18 nm.
- Cardiolipin: a lipid (fat molecule) found mainly in the inner mitochondrial membrane.
- Protonation: gaining or losing hydrogen ions (protons), which changes a molecule's electric charge; here, how many protons cardiolipin has lost.
- All-atom molecular dynamics: computer simulation that tracks every atom's movement over time.
- Periodic boundary conditions: a simulation setup where the box repeats, so the membrane has no edges. · level: research-level

<details><summary>Original abstract</summary>

The mechanical properties of cristae membranes play an important role in mitochondrial function. Using all-atom molecular dynamics simulations, we measured the spontaneous curvature of model cristae membranes, focusing on cardiolipin (CL), a key mitochondrial lipid. We designed asymmetric membranes in which two halves with opposite lipid asymmetry are joined into an S-shaped periodic membrane, allowing spontaneous curvature to develop under periodic boundary conditions and to be determined directly from the membrane shape, without relying on pressure-tensor-based methods. Measuring the curvature of these S-shaped membranes as a function of CL concentration and protonation state, we find that mono-deprotonated CL (HCL$^-$) induces a negative spontaneous curvature whose magnitude grows with CL content (up to \qty{-0.055}{\per\nano\metre}, i.e.\ a radius of $\approx$ \qty{18}{\nano\metre}), whereas doubly deprotonated CL (CL$^{2-}$) yields near-zero or slightly positive curvature. Cardiolipin protonation thus provides a potential mechanism for regulating cristae membrane shape, with implications for cristae morphogenesis.

</details>

### [Active particles in a flat channel with soft obstacles manifest a finite current and anomalous diffusion](https://arxiv.org/abs/2612.28595)
*Ankit Gupta Rahul Sinha, P. S. Burada* · `cond-mat.soft` · arXiv:2612.28595v1 · relevance 0.03

- **In one sentence**: Simulations of non-interacting active Brownian particles in a 2D channel with randomly placed soft obstacles show a non-monotonic dependence of mean velocity on obstacle stiffness, and a crossover from diffusion to trapping with anomalous diffusion at intermediate stiffness, controlled mainly by translational diffusion.
- **In plain words**: The paper studies how self-propelled particles, such as swimming microbes or synthetic microswimmers, move through a narrow channel filled with randomly placed squishy obstacles. The authors found that the average speed of the particles peaks when the obstacles have an intermediate stiffness, not when they are very soft or very rigid. Between free diffusion and getting trapped, the motion becomes "anomalous," meaning it spreads out at a rate that differs from ordinary random walks.
- **Why it matters**: Transport of swimmers through porous or disordered environments matters for ecology, biomedicine and microfluidic engineering, so the stiffness-dependent speed peak is a useful design-relevant observation. The text does not compare these results with experiments, so how far they carry to real microorganisms is unclear.
- **Background needed**: - Active Brownian particles: self-propelled particles that swim in a fixed direction while being randomly jostled by thermal noise.
- Translational diffusion (D_t): random drifting of a particle's position; rotational diffusion (D_r): random turning of its heading.
- Disordered obstacles: randomly placed barriers that can trap or slow particles, as in porous media.
- Soft obstacles: obstacles that deform on contact, with stiffness k setting how easily they yield.
- Anomalous diffusion: spreading whose mean-squared displacement grows with time at a rate other than the normal linear law; trapping often produces it.
- Non-interacting: particles are simulated without hitting or influencing one another. · level: research-level

<details><summary>Original abstract</summary>

The transport of self-propelled microorganisms and synthetic microswimmers through porous media plays a vital role in environmental, biological, and engineering processes. In this work, we investigate the diffusive nature of non-interacting active Brownian particles (ABPs) in a two-dimensional (2D) flat channel containing randomly distributed soft obstacles. Interestingly, the mean particle velocity exhibits a robust non-monotonic dependence on obstacle stiffness $k$, with a maximum at an intermediate value of $k$ across different realizations of the disordered obstacle landscape. Furthermore, we show that $k$ governs the transition from diffusive motion to trapping through a competition between obstacle-induced confinement and noise-assisted escape, leading to anomalous diffusion at intermediate $k$. Here, the onset of localization is governed primarily by the translational diffusion $D_t$, which controls noise-assisted escape from obstacle-induced traps, whereas rotational diffusion $D_r$ mainly modifies the orientational persistence and the intermediate anomalous-diffusion regime. Our results help elucidate fundamental diffusive transport in disordered environments such as porous media and biological systems.

</details>

## Climate, atmosphere and Earth

### [Improving AI forecasts through bias correction: Application to heatwaves](https://arxiv.org/abs/2612.27690)
*Yan Xie, Amy McGovern, Ann Bostrom et al.* · `cs.LG` · arXiv:2612.27690v1 · relevance 0.11

- **In one sentence**: A study showing that correcting systematic errors in gridded reanalysis training data (daily min/max surface temperatures, checked against quality-controlled station observations) improves a deep learning autoregressive weather model's global heatwave forecasts, with gains persisting to subseasonal-to-seasonal lead times but unevenly distributed across regions.
- **In plain words**: AI weather forecasting models learn from historical climate datasets, and those datasets can contain consistent errors. This paper finds and corrects such errors in daily high and low temperature records, using weather station measurements as the reference, then trains two otherwise identical AI models, one on the original data and one on the corrected data. The corrected-data model made more accurate forecasts of how often and how intensely heatwaves occur worldwide, though the gains were uneven and largest where weather stations are denser.
- **Why it matters**: Heatwaves are high-impact events, and AI forecasts are increasingly used operationally, so whether cleaning training data improves them matters. The text does not show operational deployment or direct comparison with conventional forecasting systems, so the practical scope is unclear from the abstract alone.
- **Background needed**: - AI weather prediction (AIWP): machine-learning models that forecast weather by learning patterns from past data, instead of solving physics equations directly.
- Autoregressive model: a model that predicts the next time step from the previous ones, repeated step by step to make a forecast.
- Reanalysis: a gridded dataset that blends past observations with a numerical model to fill in a regular map of the atmosphere over time and space.
- Systematic bias: a consistent error (for example, readings that run too warm) rather than random noise.
- Bias correction: adjusting data so it matches a trusted reference, here quality-controlled surface station observations.
- Heatwave metrics: heatwave occurrence (whether one happens) and intensity (how extreme it is), typically based on temperature thresholds.
- Subseasonal-to-seasonal lead times: forecasts from about two weeks to a few months ahead. · level: research-level

<details><summary>Original abstract</summary>

Recent years have seen rapid advances in artificial intelligence (AI)-based weather prediction (AIWP). However, these models are trained on geophysical datasets that may contain systematic data biases, potentially limiting their ability to predict high-impact weather events such as heatwaves. This study investigates the impact of bias correction on AI-based forecasts of global heatwaves. Using quality-controlled surface observations as a reference, we identify and mitigate biases in gridded reanalyses of daily minimum and maximum surface temperatures. We then train a deep learning autoregressive model in two otherwise identical experiments with one using original reanalyses and the other using the bias-corrected training data. Results show that bias correction substantially improves the spatial, temporal, and inter-variable dependencies of surface temperatures. The deep learning model trained on bias-corrected data produces more accurate forecasts of heatwave occurrence and intensity globally, with forecasting improvements persisting into subseasonal-to-seasonal lead times. However, these improvements are spatially uneven and generally larger in regions with denser observational coverage. Bias correction also affects the deep learning model's internal representations and predictions of other variables. Our findings highlight the importance of detecting and correcting data biases in AIWP, as well as the need for complementary approaches to ensure that forecasting improvements from bias correction are more evenly distributed across regions.

</details>

### [Improved resilience estimates show diverging trends in tropical forest properties](https://arxiv.org/abs/2612.28638)
*Hoong Chen Teo, Lana L. Blaschke, Zhen Qian et al.* · `physics.geo-ph` · arXiv:2612.28638v1 · relevance 0.08

- **In one sentence**: Random forest models trained on climate and environmental variables predict tropical forest resilience (post-disturbance recovery rate) from three optical and three microwave vegetation products, and report diverging 1989–2023 resilience trends by vegetation variable.
- **In plain words**: Tropical forests soak up large amounts of carbon and are hard to keep healthy as the climate changes. This study asks how quickly these forests can bounce back after disturbances, and whether that resilience is getting better or worse. Instead of inferring resilience from early-warning signals in satellite vegetation records, the authors used machine learning to predict it directly from climate and environmental conditions.
- **Why it matters**: The paper argues that the common early-warning method is only moderately reliable, and that its direct alternative predicts recovery better for every product tested. It also reports that different vegetation measures can show opposite resilience trends, which matters for judging how forests will respond to warming and drying, though the text alone does not show how robust these trends are beyond the stated models.</why>
<parameter name="background">- Resilience: how fast a system recovers after a disturbance such as drought or fire.
- Critical slowing down (CSD): a statistical early-warning signal; systems near a tipping point recover more slowly, which shows up as rising autocorrelation and variance in time series.
- Vegetation products: satellite-derived records of canopy greenness and photosynthesis (optical sensors) and of vegetation water content and aboveground biomass (microwave sensors).
- Random forest: a machine learning method that combines many decision trees to predict a quantity from input variables.
- Pearson's r: a correlation score from -1 to 1; higher means closer agreement between predictions and observations.
- Grid cells: the map squares into which the study area is divided.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Tropical forests are major carbon sinks and biodiversity hotspots. Emerging evidence indicates that climate and environmental change reduces their resilience, measured as the post-disturbance recovery rate. Resilience changes are commonly inferred from critical slowing down (CSD) indicators computed from natural vegetation fluctuations, but these indicators correlate only moderately with observed recovery rates and can be biased in multi-instrument satellite products. Here we show that directly predicting resilience from environmental variables with machine learning provides more reliable estimates of tropical forest resilience. Random forest models using climate and environmental variables predict vegetation state (Pearson's r = 0.65-0.87) and empirical recovery rates (r = 0.29-0.61) of three optical and three microwave-derived vegetation products, outperforming the best CSD indicator for every product (r = 0.02-0.33). Over 1989-2023, predicted resilience trends under warming and atmospheric drying diverge between vegetation variables, with increasing resilience across 60-83% of grid cells in canopy greenness and photosynthesis products, but decreasing resilience across 60-85% in vegetation water content and aboveground biomass products. This divergence holds across most Amazon and African forests, with the models linking the decreases more to temperature than precipitation trends. Resilience assessments therefore need to consider different responses of tropical forest properties to environmental change.

</details>

## Cosmology

### [Coleman-Weinberg Dark Energy](https://arxiv.org/abs/2612.27355)
*Aleksandr Chatrchyan, Florian Niedermann, Martin S. Sloth* · `astro-ph.CO` · arXiv:2612.27355v1 · relevance 0.21

- **In one sentence**: A proposal that the modulus of a complex scalar field charged under a local U(1) acts as a quintessence (evolving dark energy) candidate, with dark energy generated by Coleman-Weinberg radiative symmetry breaking and an optional weak coupling to dark matter producing a transient early dark energy component.
- **In plain words**: The paper asks whether dark energy, the unexplained force pushing the universe to expand faster, could come from a single simple field whose strength changes over time. The authors propose that this field's behaviour arises naturally from quantum corrections that break a symmetry at late times. If the field is only very weakly linked to dark matter, it may also add a short-lived burst of dark energy around the era when matter and radiation were equal in density.
- **Why it matters**: If it holds up, one simple model could address two open puzzles at once: the disagreement in measured expansion rates (the Hubble tension) and the hints of evolving dark energy reported by DESI. The text reports only an initial test against late-time datasets, with a fit improvement comparable to that from adding free parameters to the equation of state, so the claim is preliminary and its connection to those puzzles is not yet established.
- **Background needed**: - Dark energy: the unknown component driving accelerated cosmic expansion; its "equation of state" w describes how its pressure relates to its energy density.
- Quintessence: a dark energy model using a slowly evolving scalar field, rather than a fixed cosmological constant.
- Scalar field and U(1) symmetry: a field with a single value at each point in space, whose phase can be rotated in the same way everywhere (the U(1) gauge symmetry); the "modulus" is the size of the complex field, ignoring its phase.
- Coleman-Weinberg mechanism: a symmetry can be broken by tiny quantum loop corrections rather than by an explicit input.
- Hubble tension: measurements of the expansion rate from nearby and early-universe observations disagree.
- DESI anomaly: recent Dark Energy Spectroscopic Instrument results hinting that dark energy may evolve over time.
- Early dark energy: a component that is non-negligible only around the time of matter-radiation equality.
- Taylor expansion of w: a common way to parametrise evolving dark energy with extra fitted coefficients. · level: research-level

<details><summary>Original abstract</summary>

We consider the modulus of a complex scalar field charged under a local $\mathrm{U}(1)$ as a quintessence candidate. In this simple model, evolving dark energy arises naturally at late times through radiative symmetry breaking. In addition, if the field is very weakly coupled to dark matter, it can also give rise to a sizeable yet transient energy contribution around matter-radiation equality, thereby providing a unified description of early and late dark energy with potential applications to both the Hubble tension and the DESI anomaly. An initial test against late-time cosmological datasets yields a fit improvement comparable to that obtained by varying the Taylor coefficients of the equation-of-state parameter.

</details>

### [Effects of Different DESI DR2 BAO Tracers on the Equation-of-State of Dark Energy](https://arxiv.org/abs/2612.28183)
*Kai-Lin Qin, Hai-Nan Lin* · `astro-ph.CO` · arXiv:2612.28183v1 · relevance 0.17

- **In one sentence**: Re-analyses DESI DR2 baryon acoustic oscillation tracers, individually, leave-one-out and in combinations, alongside DESY5 and Union3 supernova samples, to see which tracers drive departures from ΛCDM under wCDM and CPL dark-energy models.
- **In plain words**: Astronomers use measurements of how galaxies are spread across the sky to track how the universe has expanded, and from that they test whether dark energy, the mysterious force speeding up cosmic expansion, changes over time. This paper asks which of the galaxy and quasar groups in the DESI survey push the results away from the simplest standard model. The authors find that the answer depends on the group chosen and on which supernova sample is used.
- **Why it matters**: The question matters because hints that dark energy may evolve depend on this kind of data, and the paper shows that conclusions can shift with the choice of tracer and supernova sample. Its relevance to the broader dark-energy debate is not settled by this text alone, and the paper's own results are as described in the abstract only.
- **Background needed**: - ΛCDM: the standard cosmological model, where dark energy is a constant (w = -1).
- Dark-energy equation of state (w): the ratio of pressure to energy density for dark energy; w = -1 means constant.
- wCDM and CPL: models allowing w to differ from -1; CPL lets w change over time via a parameter w_a.
- BAO (baryon acoustic oscillations): a preferred spacing pattern in galaxy distributions, used as a cosmic ruler.
- DESI DR2: the second data release of the Dark Energy Spectroscopic Instrument, split into tracer groups (LRG, ELG, QSO, Lyman-alpha forest).
- Type Ia supernovae: exploding stars with known brightness, used to measure distances; DESY5 and Union3 are two compiled samples.
- Planck CMB prior and BBN prior: external constraints from the early-universe microwave background and primordial element abundances, used to break parameter degeneracies. · level: research-level

<details><summary>Original abstract</summary>

We investigate the impact of baryon acoustic oscillation (BAO) tracers from the Dark Energy Spectroscopic Instrument Data Release 2 (DESI DR2) on dark energy. We combine individual, leave-one-out, and multi-tracer BAO configurations with Type~Ia supernovae (DESY5 and Union3). To break parameter degeneracies, we also incorporate a \textit{Planck} cosmic microwave background (CMB) acoustic scale prior $\theta$ and a Big Bang Nucleosynthesis (BBN) prior, and quantify departures from the standard $\Lambda$CDM cosmology under both the $w$CDM model and the Chevallier--Polarski--Linder (CPL) parameterization. We find that departures from $w=-1$ in the $w$CDM model are primarily driven by LRG2 and $\mathrm{Ly}\alpha$, whereas the preference for dynamical dark energy ($w_a<0$) in the CPL parameterization is mainly driven by LRG3+ELG1, ELG2, and QSO. In addition, the choice of supernova sample can significantly affect the results: for any combination, DESY5 shows a greater deviation from $\Lambda$CDM than Union3. These findings reveal that the BAO tracers dominating departures from $\Lambda$CDM are model dependent, underscoring the importance of tracer selection when testing dark energy and providing key guidance for future DESI analyses.

</details>

## Galaxies

### [A New Astrometric Reference Frame for Measuring Precession of Stellar Orbits Around the Supermassive Black Hole at the Galactic Center: Leveraging the Strengths of W. M. Keck Observatory Adaptive Optics, Hubble Space Telescope, and GAIA](https://arxiv.org/abs/2612.27396)
*Shoko Sakai, Maxwell A. Kroft, Asad Ukani et al.* · `astro-ph.GA` · arXiv:2612.27396v1 · relevance 0.18

- **In one sentence**: The paper builds a new astrometric reference frame, anchored to the radio source Sgr A* and tied to GAIA stars, that is stable to about 0.013 and 0.016 mas/yr in X and Y proper motion, with uncertainties below the 0.2 mas/yr needed to detect S0-2's relativistic precession.
- **In plain words**: Stars orbit the supermassive black hole at the center of our Milky Way, and tracking their paths requires a fixed coordinate grid to measure positions against. The current grid relies on seven radio masers and carries a large systematic error. The authors combined updated radio motion measurements with improved methods for stitching together infrared images, using GAIA star positions as a guide, to build a more stable grid.
- **Why it matters**: Reducing the reference-frame error matters because it is a leading source of systematic uncertainty in measuring the black hole's mass and testing general relativity through the orbit of the star S0-2. The text says the new frame reaches the precision needed to detect S0-2's relativistic precession, but it does not report that such a detection has been made.
- **Background needed**: - Sgr A* is the radio source marking the Milky Way's central supermassive black hole.
- S0-2 is a star on a short, roughly 16-year orbit around it, used to measure the black hole's mass.
- Precession means the orbit's oriented ellipse slowly rotates; general relativity predicts a specific amount for S0-2.
- Astrometry is the precise measurement of star positions and their motions on the sky, measured in milliarcseconds (mas) and per year.
- A reference frame is the set of fixed reference points against which all motions are measured.
- Masers are natural radio amplifiers whose spots act as fixed landmarks near Sgr A*.
- GAIA is the European space observatory that mapped positions and motions of over a billion stars.
- NIRC2 is an infrared camera on the Keck Observatory's adaptive optics system; HST is the Hubble Space Telescope.
- Jackknife is a resampling test that estimates bias and variance by repeatedly leaving out subsets of data. · level: research-level

<details><summary>Original abstract</summary>

Recent measurements of stellar orbits around the Milky Way's supermassive black hole at the Galactic Center have facilitated a broad range of new scientific investigations. In particular, observations of the short-period star S0-2 have enabled precise estimates of the central supermassive black hole's mass, and measurements of general relativistic effects induced by its gravitational field. However, a significant source of systematic uncertainty arises from the Sgr A*-rest reference frame, which relies on seven masers with positions and velocities derived from multi-epoch radio observations. Using updated maser radio proper motion measurements, as well as improved methods for measuring mosaicked NIR images using a GAIA-based starlist, we have constructed a new astrometric reference frame that is now stable to within 0.013 mas/year and 0.016 mas/year in proper motion in the X and Y directions, respectively. The proper motion uncertainties have fallen below 0.2 mas/year, the precision required to detect the relativistic precession of the orbit of S0-2. Furthermore, the values of biases and variances measured by the jackknife method do not vary much across the NIRC2 field of view, leading to a much more spatially uniform reference frame.

</details>

### [The Evolution of the r-Process Fraction in the Milky Way Disk](https://arxiv.org/abs/2612.29290)
*Erin Huntzinger, Erika M. Holmbeck, Stefano Valenti* · `astro-ph.GA` · arXiv:2612.29290v1 · relevance 0.17

- **In one sentence**: A two-component fitting method is used on Solar-twin stars in the Milky Way disk to estimate how much of each heavy neutron-capture element comes from the r-process, and how that fraction and related production ratios change with time and metallicity.
- **In plain words**: Heavy elements such as europium and gold are forged in violent events where atomic nuclei capture many neutrons, and different cosmic sources make them in different proportions. This paper asks how much of the heavy-element content of ordinary Sun-like stars in the Milky Way's disk came from the rapid neutron-capture process (the r-process), and how that share has changed over cosmic time. The authors fit each star's heavy-element pattern as a mix of two contributions and report that the r-process share falls over both time and metallicity (the amount of iron relative to hydrogen, used as a proxy for age).
- **Why it matters**: The result suggests that non-r-process neutron-capture processes become relatively more important over time, which bears on which astrophysical sites produce heavy elements. The method is most reliable for elements like samarium, europium, gadolinium and dysprosium, which are mostly r-process made, so it is a tool more than a settled answer for the other elements.
- **Background needed**: - Neutron-capture elements: heavy elements built when atomic nuclei absorb neutrons, either slowly (s-process) or rapidly (r-process).
- r-process: rapid neutron capture, thought to occur in extreme events such as neutron-star mergers or certain supernovae; the exact sources are still debated.
- Metallicity [Fe/H]: a logarithmic measure of a star's iron content relative to the Sun, used as a rough proxy for how chemically enriched, and generally how old, a star is.
- Solar twins: stars nearly identical to the Sun in temperature and composition, so their measured abundances are easier to compare with one another.
- Enrichment events: episodes in which stellar deaths or mergers return newly made elements to the gas from which later stars form.
- X/Th ratio: the abundance of element X relative to thorium, a common reference for r-process production. · level: research-level

<details><summary>Original abstract</summary>

The relative enrichment of elements formed by different neutron-capture processes is thought to evolve with time, and the observation of heavy elements in stellar atmospheres made by neutron capture provides insight into the evolution of the Milky Way's chemical composition. However, it is not clear how many enrichment events have occurred in order to produce the elements we observe today, particularly in the Galactic disk, where stars contain contributions to the abundances of neutron-capture elements from several generations of enrichment events and processes. In this work, we introduce a new method for isolating the fraction of observed stellar neutron-capture abundances that were produced by rapid neutron-capture nucleosynthesis (the r-process) in the Milky Way disk by fitting the neutron-capture abundance patterns of stars with a two-component model. We develop our method on a sample of Solar twins in the Milky Way disk and determine the temporal and [Fe/H] evolution rates of the r-process fraction, r-process abundances, and r-process production ratios (X/Th) for 12 neutron-capture elements. We find that the r-process contribution to neutron-capture elements decreases over both time and metallicity in the Milky Way disk, suggesting that other neutron-capture processes occur at a higher rate than the r-process. Our method is most robust for the heavier neutron-capture elements (Sm, Eu, Gd, Dy) whose production is dominated by the r-process, while neutron-capture elements primarily produced by other processes may require a more complex model. These results set a foundation for direct observational comparison of r-process enrichment across metallicities.

</details>

## Exoplanets and planetary science

### [Local Radiation Magnetohydrodynamic Simulations of the Innermost Protoplanetary Disk with Resistivity and Ambipolar Diffusion](https://arxiv.org/abs/2612.27699)
*Shengtang Wang, Tianhao Li, Xue-Ning Bai et al.* · `astro-ph.EP` · arXiv:2612.27699v1 · relevance 0.13

- **In one sentence**: Local shearing-box MHD simulations with M1 radiative transfer, Ohmic resistivity and ambipolar diffusion map the thermal S-curve and MRI-active/dead-zone boundary in the innermost protoplanetary disk.
- **In plain words**: This paper studies the hot inner region of a young star's gas-and-dust disk, where planets form, about 1 AU from the star or closer. The authors simulate a small patch of that disk, tracking how heat, ionization and magnetic turbulence feed back on each other. They report when turbulence can survive, which depends on gas density and magnetic field strength, and a layered turbulence pattern near the threshold.
- **Why it matters**: The work sets out where the "dead zone" (a turbulence-free region where material accretes slowly) begins in the inner disk, which bears on where planets might form. The text gives a specific accretion-rate threshold for sustaining turbulence around a solar-mass star, but the link to observed planets is not established in the text, and the authors only expect gravitational instability to trigger the hot-branch transition.</why>
<parameter name="background">- Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- AU (astronomical unit): the Earth–Sun distance.
- Magnetorotational instability (MRI): a magnetic process that makes a disk's gas turbulent so it can slowly spiral inward; it needs enough ionized (electrically charged) gas to work.
- Dead zone: a region where MRI is suppressed, so the gas is calm and accretes slowly.
- Thermal ionization / bistability: alkali metals ionize only above a temperature threshold, so the disk can sit in either a hot, turbulent state or a cold, calm one.
- Non-ideal MHD (Ohmic resistivity, ambipolar diffusion): effects where magnetic fields couple weakly to gas, damping turbulence.
- Shearing-box simulation: a small local box of disk used to model turbulence in detail.
- M1 radiative transfer: a simplified way of modeling how radiation carries heat.
- Accretion rate: the mass per year falling onto the star, given in solar masses per year.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Protoplanetary disk (PPD) evolution in the innermost region (about 1 AU or less) is governed by a nonlinear feedback loop between temperature, ionization, and magnetohydrodynamic (MHD) activity. The thermal ionization threshold of alkali metals creates a bistable disk: a hot branch, where the magnetorotational instability (MRI) is active and drives vigorous turbulent heating, and a cold, MRI-suppressed branch where accretion is driven by magnetized wind. This bistability defines the dead zone inner boundary. We present local shearing-box simulations that simultaneously incorporate self-consistent thermodynamic evolution via M1 radiative transfer and non-ideal MHD effects (Ohmic resistivity and ambipolar diffusion), capturing this feedback. We demonstrate that at a given radius and magnetic field strength, the MRI can be sustained only above a threshold surface density, which scales approximately as R^(1/2). In the cold branch, the disk is laminar and angular momentum transport is dominated by magnetized wind, consistent with previous studies. In the hot branch, MRI turbulence dominates, and we identify a novel vertical "sandwich" structure near the threshold, characterized by strong turbulence in the midplane and weak turbulence in the disk surfaces. These results provide a self-consistent characterization of the thermal instability S-curve for the inner PPD and map the parameter space of the dead zone inner boundary. In particular, we find that sustaining the MRI turbulence around a solar-mass star requires accretion rates to exceed 10^-8 M_sun yr^-1. We also expect that the transition from the cold to the hot branch likely requires gravitational instability as a trigger.

</details>

### [Infrared atmospheric heating hampers the habitability of M star planets](https://arxiv.org/abs/2612.28683)
*Ryan Boukrouche, Rodrigo Caballero, Neil T. Lewis* · `astro-ph.EP` · arXiv:2612.28683v1 · relevance 0.10

- **In one sentence**: Three-dimensional global climate simulations of tidally locked planets around M dwarfs versus a G-type star spectrum show that the extra infrared from M stars reduces habitability, shuts off the global overturning circulation at low instellation, and raises the runaway greenhouse threshold difference of 230-300 W m-2 between the two stellar types.
- **In plain words**: Many small, cool stars called M dwarfs host planets that astronomers plan to study with next-generation telescopes, so it matters whether those planets can keep liquid water. This study runs computer climate models of planets locked with one face toward their star, comparing an M-dwarf light spectrum with a Sun-like one. The authors find that the M-dwarf light, which carries more infrared heat, makes the atmosphere more stable and less able to mix heat, and that clouds build up and warm the surface, so these planets are less habitable even though they sit in the habitable zone.
- **Why it matters**: Upcoming observatories are expected to target small temperate planets around M stars first, so climate predictions for these worlds will guide which planets are worth observing. The text reports the model results but does not say how well they match observations, so the conclusions depend on the modelling choices made.
- **Background needed**: - M dwarfs: small, cool, dim stars that are the most common type in the galaxy.
- Tidally locked planet: a planet that always shows the same face to its star, creating a permanent dayside and nightside.
- Habitable zone: the range of distances from a star where liquid water could in principle exist on a planet's surface.
- Instellation: the amount of stellar energy a planet receives per unit area.
- Runaway greenhouse: a point where rising temperatures evaporate so much water that the planet loses its oceans; the threshold is the level of energy input at which this begins.
- Global climate model (3D): a computer simulation of atmospheric circulation, heat transport, clouds and surface conditions across a whole planet.
- Convective vs radiative equilibrium: whether heat moves through the air by rising and sinking air masses or by infrared radiation alone. · level: research-level

<details><summary>Original abstract</summary>

M stars host a majority of currently characterizable exoplanets, and these systems will feature among the first targets of the next observatories aimed at small temperate planets. Their climate dynamics warrant a thorough investigation in preparation for these upcoming capabilities. Here we present a suite of three-dimensional global climate model simulations exploring the impact of the spectral energy distribution of the host star on the climate of tidally locked exoplanets around M stars up to the onset of the runaway greenhouse effect. We supplement these with equivalent simulations with the stellar spectrum of a G star, to isolate the influence of the stellar spectrum on climate. The extra infrared contribution from an M star hampers habitability relative to a G star. Infrared absorption amplifies the static stability of the atmosphere and inhibits convective heat transport, resulting in a state of radiative-advective equilibrium around M stars. The dayside of G star planets, on the other hand, remains in advective-convective equilibrium with higher planetary albedo and cooler surface temperatures, yielding a runaway threshold higher by 230-300 Wm-2. We identify a dynamical transition which shuts off the global overturning circulation at instellations much lower than the runaway threshold for both stellar types explored. This prevents the circulation's descending branch from drying the nightside and allows clouds to accumulate. This increases surface temperatures and hampers habitability even though the planet is still in its theoretical habitable zone.

</details>

## High-energy astrophysics

### [A Model Comparison of Power-law Forms for the Differential Energy Distribution of the Hyperactive Repeating FRB 20240114A](https://arxiv.org/abs/2612.27819)
*Wen-Long Zhang, Sheng-Lun Xie, Jun-Jie Wei et al.* · `astro-ph.HE` · arXiv:2612.27819v1 · relevance 0.19

- **In one sentence**: The paper compares eight power-law model forms, with optional threshold shift and exponential low- and high-energy cutoffs, for the differential energy distribution of 11,553 bursts from the repeating FRB 20240114A detected by FAST.
- **In plain words**: Fast radio bursts are very brief, very bright flashes of radio waves from distant space, and some of them repeat. This paper looks at how often bursts of different energies occur for one very active repeating source, using a large set of more than 11,000 bursts recorded by the FAST radio telescope. The authors tested eight simple mathematical shapes for this pattern and found that models with a cutoff at high energy fit the data best.
- **Why it matters**: Knowing how burst energies are spread out is one of the measurable clues about what produces these flashes, and the paper offers a simple, reusable fitting framework for future samples. The text does not say which physical source models these fits would support, so any link to specific origins remains open.
- **Background needed**: - Fast radio burst (FRB): a flash of radio waves lasting a few milliseconds, origin still debated.
- Repeating FRB: a source that emits many bursts over time; FRB 20240114A is an unusually active one.
- FAST: a large radio telescope in China that detected the bursts.
- Energy distribution: how many bursts occur at each energy level; often described by a power law, where the count falls off steadily as energy rises.
- Power-law index: the exponent that sets how steeply the count drops with energy.
- Cutoff: a point above or below which the pattern bends, modeled here with exponential factors.
- BIC (Bayesian Information Criterion) and reduced chi-squared: standard statistics for choosing among models and judging goodness of fit; a reduced chi-squared near 1 indicates a good fit. · level: intermediate

<details><summary>Original abstract</summary>

Fast Radio Bursts (FRBs) are intense, millisecond-duration radio transients whose physical origin remains unclear. We present a simple framework of power-law functions for the differential energy distribution of repeating FRBs. Starting from $E^{-\alpha}$, we allow three optional modifications: a threshold shift $E\to E+E_0$ in the power-law factor, a low-energy factor $\exp(-E_b/E)$, and a high-energy factor $\exp(-E/E_c)$. Their combinations give eight models. We apply them to a sample of $11{,}553$ bursts of the hyperactive repeater FRB 20240114A detected by FAST. Forms without a high-energy cutoff are disfavoured, whereas the three BIC-competitive cutoff models (TCPL, Lb-CPL and Lb-TCPL) describe the full sample well ($\chi^2_\nu=0.86$--$1.14$). The time-resolved fits show that the index steepens from the burst-rich to the later, less active phase of the campaign. The cutoff energy shows no monotonic trend. The aim of this work is therefore to provide a simple framework that describes the energy distribution of the FAST repeater sample and that can be applied to larger samples.

</details>

### [Superradiant Reverberation Mapping](https://arxiv.org/abs/2612.27360)
*Cyril Creque-Sarbinowski, David Cyncynates, Amelia Drew* · `astro-ph.HE` · arXiv:2612.27360v1 · relevance 0.15

- **In one sentence**: The paper proposes that ultralight boson clouds around spinning black holes, interacting with an accretion disc, would make atomic X-ray lines oscillate in energy, and that a matched-template search of archival X-ray binary data (e.g., Fe Kα) could detect this.
- **In plain words**: Black holes that feed on gas from a companion star are surrounded by a hot, glowing disc that emits X-rays at specific energies, such as the iron line. This paper argues that a hypothetical cloud of very light particles, built up around a spinning black hole, could make those X-ray line energies wobble periodically. The authors propose searching existing X-ray observations for this repeating pattern.
- **Why it matters**: If the signal exists, it would offer a way to look for ultralight bosons, a class of hypothetical particles beyond the Standard Model, using black holes as detectors. The text says the required exposures already exist in archival data, but it does not report any actual search results, so the idea remains untested here.
- **Background needed**: - Accretion disc: gas spiralling into a black hole, heated until it glows in X-rays.
- Fe Kα line: a sharp X-ray emission line from iron atoms in the inner disc; its shape is used to probe the region near the black hole.
- Black hole superradiance: a process in which a spinning black hole can amplify waves, which can pile up a dense cloud of light bosons (ultralight particles) around it.
- Ultralight bosons: hypothetical particles with extremely small mass, extensions beyond the Standard Model of particle physics.
- Matched-template search: comparing noisy data against a predicted signal shape to pick out a weak signal.
- Reverberation mapping: using time-varying signals to infer structure near a black hole; the title alludes to this idea. · level: research-level

<details><summary>Original abstract</summary>

X-ray fluorescence lines from the inner regions of accretion discs are a powerful probe of the extreme environments around black holes. In certain extensions of the Standard Model, these environments may host dense clouds of ultralight bosons grown through black hole superradiance. In this Letter, we show that interactions between these bosons and the accretion disc drive coherent oscillations in the rest-frame energy of atomic transitions, imprinting a characteristic periodic distortion on the observed X-ray spectrum. We propose a matched-template search for this signature in black hole X-ray binaries. For representative model parameters, we find that discovery sensitivity via the Fe K$\alpha$ line is attainable with $600\,{\rm ks}$ (one week) of exposure with existing X-ray telescopes. Such exposures are available in archival data, presenting an immediate opportunity to search for ultralight bosons.

</details>

## Stars and the Sun

### [Stellar Spin--Orbit Misalignments are More Common in Long-Period and High-Eccentricity Binaries: Results from Kepler Red Giant Asteroseismology and Gaia DR4](https://arxiv.org/abs/2612.28167)
*Yaguang Li, Daniel Huber, Timothy R. Bedding et al.* · `astro-ph.SR` · arXiv:2612.28167v1 · relevance 0.09

- **In one sentence**: Using Kepler red giant asteroseismic core-spin inclinations combined with Gaia DR4 orbital inclinations for 231 binaries, the paper reports that spin-orbit misalignment is more common in long-period, high-eccentricity binaries than in close or circular ones.
- **In plain words**: This study looks at whether the spinning axis of a star is tilted relative to the orbit of its companion star. The authors compared the tilt of the core of red giant stars, measured from their vibrations, with the tilt of the orbits measured by the Gaia satellite, for 231 systems. They found that close pairs (orbits under about 300 days) are generally lined up, while wider pairs with more stretched-out orbits tend to be tilted.
- **Why it matters**: The result hints that different binary systems formed in different ways, which matters for how stellar pairs come to exist. The text also suggests that a red giant core's spin direction keeps its original orientation as the star evolves; whether this holds up is for further checks to establish.
- **Background needed**: - Spin-orbit obliquity: the angle between a star's rotation axis and the orbit of its companion; zero means aligned.
- Asteroseismology: inferring a star's interior rotation from its pulsation frequencies, here g-mode oscillations in red giant cores.
- Red giant: an evolved star that has expanded after exhausting core hydrogen.
- Inclination: the tilt of an axis or orbit relative to the line of sight from Earth; the paper notes that the difference between two inclinations gives only a lower limit on the true misalignment.
- Eccentricity: how stretched an orbit is (0 = circular, values near 1 = very elongated).
- Gaia DR4: a forthcoming data release from the Gaia space observatory that provides orbital measurements used here.
- Formation mechanisms: fragmentation of a circumstellar disk versus fragmentation of a collapsing core, proposed as explanations for the two populations. · level: research-level

<details><summary>Original abstract</summary>

Stellar spin--orbit obliquity encodes information about the formation and evolution of the system. Previous studies have primarily focused on close-in substellar companions measured via the Rossiter--McLaughlin effect, or on statistical measurements of spin--orbit alignment in binary systems using rotational line broadening. Here, we combine stellar core spin inclinations inferred from Kepler red giant g-mode asteroseismology with orbital inclinations obtained from Gaia DR4 for a total of 231 individual systems. The difference between these two inclinations provides a lower limit on the true obliquity (because both inclinations are measured relative to the line of sight). We find that close binaries with orbital periods below 300~d are generally aligned, whereas longer-period binaries exhibit a clear dependence of spin--orbit alignment on orbital eccentricity: systems with low eccentricities ($e<0.4$) are mostly aligned, and those with higher eccentricities tend to be misaligned. These two populations are consistent with two distinct binary formation mechanisms: fragmentation of a common circumstellar disk produces preferentially aligned, low-eccentricity systems, while core fragmentation gives rise to misaligned, eccentric systems. Our findings further suggest that the spin orientations of red giant cores largely retain a memory of their primordial orientations, without being substantially altered during subsequent stellar evolution.

</details>

### [Does Magnetism Play by the Same Rules in Classical Be Stars?](https://arxiv.org/abs/2612.28999)
*Patrick Stanley, Tali Natan, V\'eronique Petit et al.* · `astro-ph.SR` · arXiv:2612.28999v1 · relevance 0.07

- **In one sentence**: Using Bayesian upper limits on magnetic field strength from MiMeS Classical Be star spectropolarimetry, with synthetic spectra used to mimic the missing emission lines, the paper asks whether Be stars follow the same magnetic patterns as other massive stars.
- **In plain words**: Some massive hot stars have strong, stable magnetic fields, but the fast-spinning "Be" stars, which are surrounded by disks of gas, have not yet shown clear magnetic fields. This paper asks whether that is because Be stars really lack magnetism or because their fields are simply harder to detect. The authors estimate the largest field strength their data could have missed and compare it with the fields seen in other stars.
- **Why it matters**: Whether Be stars are magnetic matters for understanding how their gas disks form and how these stars spin down, and for whether binary interaction can generate magnetism in massive stars. The text does not report a detection, so its conclusions depend on how well the upper limits constrain the possibilities.
- **Background needed**: - Massive O- and B-type stars are hot, bright, and short-lived.
- MiMeS (Magnetism in Massive Stars) is a survey that measured magnetic fields in these stars, finding about 10% are magnetic, with strong, stable, dipole (two-pole, bar-magnet-like) fields.
- Classical Be stars rotate very fast and shed gas into a surrounding Keplerian (orbiting) disk that emits light in certain spectral lines.
- Magnetic fields are detected through polarization: how starlight's orientation of vibration is altered by the field.
- Emission lines from the disk can make polarization signals harder to read, which is why the authors used a synthetic spectrum to model their absence.
- Bayesian analysis here means estimating the largest field strength consistent with the data, given prior assumptions. · level: research-level

<details><summary>Original abstract</summary>

The Magnetism in Massive Stars (MiMeS) survey established that roughly 10% of O- and B- type stars are magnetic and that they have strong, stable, dipole magnetic fields. But Classical Be stars seemingly do not follow this set of rules as none have unambiguously detected magnetic fields. This lack of strong dipolar fields lines up with theoretical studies showing that magnetic fields will destroy Keplerian disks and cause stellar rotation to spin down on observable timescales. On the other hand, a proposed formation scenario for Be stars is through binary interaction, and binary interaction is a theorized mechanism for the generation of magnetic fields in massive stars. So while it is possible that Be stars truly do not follow the same rules, perhaps detecting magnetic fields on Be stars is simply much harder due to their physical properties. To answer whether the MiMeS sample of Be stars may be magnetic, we calculated detection upper limits for the magnetic field by performing a Bayesian statistical analysis on the MiMeS Classical Be star sample. We attempted to account for the added difficulty of detecting magnetic fields in Be stars by using a method that pairs a synthetic stellar spectrum with observed polarization data to simulate the absence of emission lines. From comparing our detection upper limits to that of the normal B-type star MiMeS sample and to the distribution of magnetic field strengths of known magnetic stars, we are able to determine how likely it is that the Be stars in the MiMeS survey play by the same magnetic rules.

</details>

## Chemical physics

### [High-resolution rovibrational structure of 3-ring polycyclic aromatic hydrocarbons in the long-wave mid-infrared: Acenaphthene, acenaphthylene, and fluorene](https://arxiv.org/abs/2612.28632)
*Negar Baradaran, Meijun Zou, Tanay Nambiar et al.* · `physics.chem-ph` · arXiv:2612.28632v1 · relevance 0.12

- **In one sentence**: High-resolution cavity-enhanced frequency comb spectra of three 3-ring PAHs (acenaphthene, acenaphthylene, fluorene) near 7 µm, recorded with cryogenic buffer gas cooling and assigned using anharmonic DFT calculations, with comparison to JWST observations of the Orion Bar.</one_liner>
<parameter name="plain">Polycyclic aromatic hydrocarbons are carbon-ring molecules thought to be common in space, where they emit the infrared glow that telescopes see. This paper measures the detailed infrared "fingerprint" of three small members of this family in the lab, cooling them so their spectral lines are less crowded. The authors then compare these lab fingerprints with infrared data from the James Webb Space Telescope taken of the Orion Bar, a glowing region of gas and dust.
- **Why it matters**: Matching lab spectra to space observations is how astronomers work out which molecules produce the aromatic infrared bands seen in star-forming regions. The text says the Orion Bar bands likely come from a mixture of PAHs, so these reference spectra are a building block for that identification, though the text does not claim a definitive match.
- **Background needed**: - PAHs: flat molecules made of fused carbon rings; widespread in space and linked to the infrared emission bands seen by telescopes.
- Infrared absorption spectrum: the pattern of light wavelengths a molecule absorbs, which reflects how its bonds vibrate.
- Rovibrational structure: fine detail in the spectrum from combined vibration and rotation of the molecule.
- Frequency comb spectroscopy: a laser source that records many wavelengths at once with high precision; cavity enhancement makes weak absorption easier to detect.
- Cryogenic buffer gas cooling: chilling molecules to very low temperature in a helium-type gas so their spectral lines sharpen.
- Anharmonic DFT: a computer quantum-chemistry method that predicts vibrational frequencies, including the non-ideal behavior of real bonds, used here to assign observed bands.
- Band center and rotational constants: numbers describing vibration energy and how fast the molecule rotates in an excited state. · level: research-level

<details><summary>Original abstract</summary>

We report long-wave mid-infrared absorption spectra of the 3-ring polycyclic aromatic hydrocarbons (PAHs) acenaphthene, acenaphthylene, and fluorene. We utilize the high resolution, high sensitivity, and broad spectral bandwidth of cavity-enhanced frequency comb spectroscopy (CE-FCS) to resolve the rovibrational structure of these molecules near 7 {\mu}m. We combine CE-FCS with cryogenic buffer gas cooling to alleviate the spectral congestion that can plague large molecules at room temperature. Comparison of experimental spectra with anharmonic density functional theory calculations permits assignment of all observed vibrational bands, and rovibrational simulations permit extraction of vibrational band centers and excited-state rotational constants. We close by comparing our experimental spectra with observations of aromatic infrared bands in the photodissociation region of the Orion Bar taken by the James Webb Space Telescope, which likely arise from a complex mixture of PAHs.

</details>

### [Efficient Fluctuation-Rescaled Acceptance Criterion for Replica-Exchange Path-Integral Molecular Dynamics](https://arxiv.org/abs/2612.27670)
*Jan-Niklas Mohr, Shubham Sharma, Mariana Rossi* · `physics.chem-ph` · arXiv:2612.27670v1 · relevance 0.11

- **In one sentence**: A modified replica-exchange acceptance rule for path-integral molecular dynamics that rescales ring-polymer fluctuations with temperature so that exchange acceptance depends only on potential-energy differences and the temperature spacing no longer scales with the number of beads.
- **In plain words**: Computer simulations that track quantum effects in atomic nuclei need many copies of a system running at different temperatures, and swaps between these copies become rarer at low temperatures. This paper proposes a new swap rule that corrects for the extra "spring" energy of the quantum bead chains, so the swaps depend only on the ordinary potential energy. The authors tested it on a few model potentials, a single water molecule, and a 972-atom TaS2 monolayer.
- **Why it matters**: Simulations of quantum nuclear effects at low temperature are expensive, and better swap efficiency could reduce the number of replicas needed, which matters for free-energy and phase-transition studies. The text reports improved acceptance and mixing in the tested systems, but the broader impact beyond these cases is not established here.
- **Background needed**: - Replica exchange: running several copies of a simulation at different temperatures and occasionally swapping their configurations, so that trapped copies can escape.
- Acceptance probability: the chance a proposed swap is accepted; low acceptance means many replicas are needed.
- Path-integral molecular dynamics: represents each quantum nucleus as a ring of classical "beads" joined by springs; the number of beads P sets how well quantum effects are captured.
- Ring-polymer modes and centroid: the internal spring-like motions of the bead ring, and the average position of the ring.
- Detailed balance: a condition ensuring the simulation samples the correct equilibrium distribution.
- Nuclear quantum effects: quantum behaviour of atomic nuclei (e.g. zero-point motion) that matters most at low temperature, especially for light atoms.
- Round-trip time: how long a replica takes to travel from the hottest to the coldest temperature and back, a measure of mixing. · level: research-level

<details><summary>Original abstract</summary>

Replica-exchange path-integral molecular dynamics (REPIMD) combines enhanced sampling with nuclear quantum effects, but its exchange efficiency decreases at the low temperatures where these effects matter most. The reason stems from the internal ring-polymer modes, whose spring energy enters the acceptance probability. Since the number of ring-polymer beads $P$ needed for convergence of quantum observables grows as the temperature decreases, the temperature spacing must shrink and many more replicas are needed, dramatically increasing the cost of such simulations. We propose an acceptance criterion that obeys detailed balance and, through a temperature-dependent rescaling of the ring-polymer fluctuations around the centroid, makes the spring energy invariant under exchange. The acceptance then depends only on potential-energy differences, and the required temperature spacing becomes independent of $P$. Implemented in a one-dimensional reference code and the i-PI code, the method was tested on systems of increasing complexity. For a 1D asymmetric double-well potential and a rugged multi-well potential, we observe increased acceptance rates and decreased round-trip times at fixed numbers of temperature replicas. We then apply the method to a water molecule and a 972-atom TaS$_2$ monolayer. The proposed rescaling restores efficient exchange for the water molecule and substantially improves mixing along the temperature ladder for TaS$_2$. Our acceptance criterion thus provides an efficient tool for sampling free energies and studying phase transitions which are impacted by nuclear quantum effects.

</details>

## Materials science

### [Disorder-induced altermagnetism in quantum paramagnets](https://arxiv.org/abs/2612.27353)
*Urban F. P. Seifert, Matthias Vojta* · `cond-mat.str-el` · arXiv:2612.27353v1 · relevance 0.11

- **In one sentence**: Theoretical study showing that non-magnetic defects in a bilayer checkerboard dimer model of spin-1/2 quantum paramagnet can induce altermagnetic order, analyzed with field-theoretic and inhomogeneous bond-operator methods.
- **In plain words**: This paper looks at a kind of magnet whose tiny magnetic moments cancel out overall, called an altermagnet, and asks whether one can be created from a material that normally has no magnetic order. The authors use a model of paired magnetic spins on a layered grid and show that adding a small number of missing-spin sites (defects) can make the material order magnetically. They report that defects at around the one-percent level are predicted to be enough to show clear bulk effects.
- **Why it matters**: It suggests a route to produce altermagnetic behavior by adding defects to a material that is otherwise nonmagnetic, which could matter for spintronics that rely on spin-split electronic bands. The text is theoretical and does not describe experiments, so the practical relevance is still an open question.
- **Background needed**: - Magnetism: spins are tiny magnetic moments; in ordinary magnets they align, while altermagnets have alternating spin arrangements whose net moment is zero.
- Quantum paramagnet: a material whose spins are paired into singlets by quantum effects, so it has no magnetic order at low temperature.
- Spin-1/2 dimers: pairs of coupled spins, the basic building blocks of the model.
- Heisenberg coupling: the interaction that links neighboring spins, with its strength set by the lattice symmetry.
- Magnons: quantized spin waves; chirality-split magnons mean they behave differently depending on their direction of travel.
- Defects/vacancies: missing or non-magnetic sites in the lattice that disturb the ordered state.
- Field-theoretic and bond-operator methods: mathematical approximations for quantum spin systems. · level: research-level

<details><summary>Original abstract</summary>

Altermagnets are collinearly ordered magnets with vanishing total moment which feature chirality-split magnons as well as spin-split electronic bands, thanks to their low symmetry. Here we demonstrate that altermagnetism can be induced in certain quantum paramagnets by the presence of non-magnetic defects. We consider a model of coupled dimers of spins 1/2 on a bilayer checkerboard lattice, with Heisenberg couplings obeying altermagnetic symmetries. This model has a gapped quantum paramagnetic phase, and we show that introducing magnetic vacancies renders this phase altermagnetic. We use field-theoretic techniques to determine the magnetic texture induced by a single vacancy, and we utilize an inhomogeneous bond-operator approach to study the induced order and its excitations as function of the defect concentration. We predict that percent-level defects are sufficient to produce bulk signatures of altermagnetism.

</details>

### [Mode-Selective Raman Polarization Switching in the Layered Mott Insulator VOCl](https://arxiv.org/abs/2612.28527)
*Chinmay K. Mohanty, Igor Antoniazzi, Tomasz Wo\.zniak et al.* · `cond-mat.mtrl-sci` · arXiv:2612.28527v1 · relevance 0.10

- **In one sentence**: Raman scattering in the layered Mott insulator VOCl shows that tuning the excitation laser energy flips the dominant polarization of specific phonons (A_g^1 and A_g^3) by nearly 90°, while A_g^2 keeps its orientation, with the effect present in both antiferromagnetic and paramagnetic phases and in exfoliated flakes.
- **In plain words**: Researchers shone polarized laser light on a layered crystal called VOCl and measured the light that bounced back with shifted energy, which reveals the crystal's vibrations (phonons). By changing the laser's color, they found that certain vibrations switch which direction of light polarization they respond to most strongly, turning by nearly a right angle within narrow color ranges. The switching still happened above the temperature where the material loses its magnetic order, and it was also seen in thin flakes peeled from the crystal.
- **Why it matters**: The work suggests a way to choose which vibrations respond to polarized light simply by tuning the excitation energy, which could be useful for probing anisotropic materials. The text does not show any device or application, so the practical reach is unclear.
- **Background needed**: - Raman scattering: inelastic scattering of laser light by a material's vibrations (phonons); the shift in energy identifies the vibration.
- Polarization: the orientation of the light's electric field; polarized Raman measurements reveal how a vibration couples to light along different crystal directions.
- Raman tensor: a mathematical object describing how a given vibration couples to incident and scattered light polarization; "complex" means it includes phase information tied to absorption.
- Mott insulator: a material that should conduct electricity based on band theory but is an insulator because electron-electron repulsion localizes electrons.
- Layered/anisotropic materials: crystals with strong bonding within sheets and weak bonding between them, so properties differ by direction.
- Antiferromagnetic vs. paramagnetic: magnetic moments ordered in alternating directions below a transition temperature versus disordered above it.
- Exfoliated flakes: thin pieces mechanically peeled from a bulk crystal.
- Optical absorption: how strongly a material absorbs light at each energy, used here to locate electronic resonances. · level: research-level

<details><summary>Original abstract</summary>

Optical resonances offer a route to tailoring polarization-dependent light-matter interactions in anisotropic layered materials. Here, we demonstrate mode-selective Raman polarization switching in the layered Mott insulator VOCl. Tuning the excitation energy switches the dominant polarization direction of the $\mathrm{A_g^1}$ phonon by nearly $90^\circ$ between 1.96 and 2.21 eV and that of the $\mathrm{A_g^3}$ phonon between 2.21 and 2.41 eV, whereas the $\mathrm{A_g^2}$ mode retains its preferred orientation. Optical absorption measurements and complex Raman-tensor analysis indicate that these distinct switching intervals are consistent with mode-dependent coupling to anisotropic electronic resonances. Remarkably, the switching persists in both the antiferromagnetic and paramagnetic phases, demonstrating that magnetic ordering is not essential for this effect. Furthermore, the switching is also observed in exfoliated VOCl flakes. These findings reveal an excitation-energy-selective route to tailoring phonon-specific polarized Raman responses in layered magnetic materials.

</details>

## Soft matter and polymers

### [Quantitative and Parameter-Free Prediction of Virus Diffusion in a Crowded Polymer Solution](https://arxiv.org/abs/2612.28110)
*Amit Varakhedkar, Silpa Mariya, P. Sunthar et al.* · `cond-mat.soft` · arXiv:2612.28110v1 · relevance 0.13

- **In one sentence**: Brownian dynamics simulations with fluctuating hydrodynamics, refined toward the continuous-chain limit, predict how semiflexible viruses (PVM and M13) diffuse through semidilute polymer solutions and attribute the universal concentration scaling to a concentration-independent smallest pore size.
- **In plain words**: The paper studies how rod-shaped viruses move through a solution of long polymer chains, a bit like a thread wiggling through a tangled mesh. The authors built computer simulations that make the polymer model finer and finer, and their predictions for two viruses match earlier lab measurements without any fitted adjustable settings. They also found that the narrowest gaps in the polymer mesh settle to a fixed size once the solution is concentrated enough, which may explain why very different viruses and polymers follow the same pattern.
- **Why it matters**: It offers a quantitative, parameter-free route to predicting transport in crowded polymer environments, which matters for fields such as drug or gene delivery and biological gels. The link between a limiting pore size and universal scaling is a plausible microscopic explanation, but the text alone does not show how far it generalizes beyond the two viruses studied.
- **Background needed**: - Semidilute polymer solution: polymers are dense enough that their chains overlap and form a mesh, but not so dense that they form a melt.
- Overlap concentration: the threshold concentration at which polymer coils start to touch; the paper scales concentration by this value.
- Semiflexible filament: a rod-like object (here viruses) that bends slightly on long scales.
- Brownian dynamics: simulation of particles jostled randomly by solvent molecules, tracking their diffusion over time.
- Hydrodynamic interactions: the way moving parts drag the surrounding fluid and thus affect each other.
- Coarse-graining and fine-graining: representing a chain with fewer (coarse) or more (fine) simulated beads; discretization error arises when the chain is represented with too few beads.
- Diffusivity: a measure of how quickly a particle spreads out through a medium. · level: research-level

<details><summary>Original abstract</summary>

Filamentous particles exhibit a remarkable universality in their diffusion through semidilute polymer solutions, with their normalized diffusivities collapsing onto a common curve when polymer concentration is scaled by the overlap concentration. However, the microscopic origin of this behavior, despite substantial differences in filament geometry and polymer chemistry, remains unclear. Moreover, quantitatively predicting this transport is challenging because coarse-grained representations of the background polymer introduce systematic discretization effects. Here, we investigate the diffusion of two semiflexible viruses, PVM and M13, in polymer solutions using Brownian dynamics simulations incorporating fluctuating hydrodynamic interactions. By employing successive fine-graining to approach the continuous-chain limit, we obtain parameter-free predictions of filament dynamics that quantitatively reproduce experimental measurements. We show that finite-chain discretization systematically overestimates filament mobility by underrepresenting the dimensions of the narrow passages in the polymer mesh. Analysis of the local accessible volume surrounding the filaments reveals that the smallest accessible pore approaches a well-defined, concentration-independent length scale in the semidilute regime. This limiting local geometry provides a microscopic explanation for the universal concentration dependence of filament diffusion observed across different viruses and polymer solutions.

</details>

### [Micromorphic Theory for Wave Propagation in One-Dimensional Chiral Beams Incorporating Higher-Order Inertial Terms](https://arxiv.org/abs/2612.29094)
*Mohsen Farsiani, Anil Misra, Payam Poorsolhjouy* · `cond-mat.soft` · arXiv:2612.29094v1 · relevance 0.08

- **In one sentence**: A higher-order micromorphic (generalized continuum) model derived from granular micromechanics describes dispersive elastic wave propagation in one-dimensional chiral beams, including micro-inertia effects on band gaps and high-wavenumber behavior.
- **In plain words**: The paper studies how waves travel through a beam-like material whose tiny internal grains twist and slide in a chiral (handed) pattern. The authors build a continuum theory that links what happens between individual grains to the behavior of the whole beam. They report that the grain-level motion produces sideways movements even when the beam is only stretched, and that this affects which wave frequencies can pass through.
- **Why it matters**: Controlling elastic waves with architected, chiral structures is a goal for designing waveguides and metamaterials, so a theory that connects microscale grain interactions to macroscopic wave behavior may be useful for that design work. The text does not show experimental validation or direct application results, so its practical value is unclear from this summary alone.
- **Background needed**: - Chiral material: a structure that has a left- or right-handed pattern, so stretching it can cause twisting or sideways motion.
- Elastic wave: a vibration that travels through a solid, like a ripple through a stretched rubber band.
- Granular micromechanics: modeling a material as many small grains that push, slide, and rotate against each other, then deriving the overall behavior from those contacts.
- Micromorphic / generalized continuum: an extended continuum theory where each point also carries extra internal degrees of freedom, such as local rotations, beyond simple displacement.
- Dispersion: the fact that wave speed depends on frequency or wavelength, so different waves travel differently.
- Band gap: a range of frequencies that cannot propagate through the material.
- Micro-inertia: the inertia (resistance to acceleration) of the internal microstructural motions, not just the bulk mass. · level: research-level

<details><summary>Original abstract</summary>

Chiral mechanical systems offer opportunities to control elastic waves in architected materials, yet the mechanisms linking microscale interactions to macroscopic chirality and dynamics remain insufficiently understood. Here, a higher-order micromorphic continuum framework is developed for wave propagation in one-dimensional chiral beams with granular microstructure. A granular micromechanics approach (GMA) connects grain-scale interactions to macroscopic responses. The granular motif intrinsically couples axial stretch, shear deformation, and micro-rotations, generating non-classical transverse motions under purely extensional loading. Homogenization yields a one-dimensional micromorphic medium of degree one, introducing microstructural degrees of freedom beyond classical kinematics while retaining the essential mechanisms of mechanical chirality. The theory incorporates higher-order grain interactions to describe dispersive wave propagation. Notably, micro-inertial terms derived directly from granular kinematics reveal how micro-inertia governs acoustic band gaps and high-wavenumber horizontal asymptotes. Constitutive relations follow systematically from the micromechanical structure, establishing explicit micro-macro connections. The governing equations of motion and variationally consistent boundary conditions are obtained within a unified formulation. Wave dispersion analysis shows that the interplay between chiral coupling and wavelength selectively controls the propagation of different wave modes. By bridging granular micromechanics and generalized continuum theory, this framework explains how microscale chiral interactions generate macroscopic dynamic responses, informing the design of chiral elastic waveguides and metamaterials with tailored dispersive properties.

</details>

## AI for chemistry and materials

### [Towards more accurate transferable machine-learned interatomic potentials: chemistry-dependent errors in organic liquid thermodynamics](https://arxiv.org/abs/2612.28723)
*Imogen Daisy Smith, Marcello Sega* · `physics.chem-ph` · arXiv:2612.28723v1 · relevance 0.24

- **In one sentence**: This paper benchmarks the transferable machine-learned force field MACE-OFF24(M) on bulk and interfacial properties of 146 neat organic liquids, identifying chemistry-dependent errors and pointing to targeted training-data sampling as a remedy.
- **In plain words**: Computer simulations of liquids depend on rules describing how molecules push and pull on each other. This study tests a machine-learned version of those rules on 146 pure organic liquids, checking quantities such as density, compressibility, heat needed to evaporate, and surface tension. The authors found the errors depend strongly on the type of chemistry: halogenated compounds and flexible aliphatic molecules were predicted poorly, while liquids with several hydrogen-bonding groups were described considerably better.
- **Why it matters**: The work points to specific weak spots in machine-learned molecular models that could matter for anyone using them to design solvents or materials. The text does not show how far these findings generalise beyond the liquids tested, so their wider impact is uncertain.
- **Background needed**: - Interatomic potential: a formula that gives the energy of a set of atoms from their positions, so a simulation can move them without running expensive quantum calculations.
- Machine-learned potential (MLIP): such a formula fitted to quantum-chemistry reference data using machine learning; it aims for near-quantum accuracy at much lower cost.
- Transferable force field: one trained to work across many molecules, not only the ones it was built for.
- Thermodynamic response functions: quantities such as compressibility and expansion coefficient that show how a liquid's volume or density changes under pressure or temperature.
- Enthalpy of vaporisation and surface tension: the energy needed to turn liquid into gas, and the energy cost of creating its surface.
- Virtual Chemistry database and empirical force field: a set of computed molecular data and a classical, hand-parameterised model used here as a comparison.
- Training dataset bias: if the reference data under-sample certain chemistries or interfaces, the fitted model can be systematically wrong there. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Machine-learned interatomic potentials (MLIPs) offer a route to simulations with ab initio accuracy at orders of magnitude lower computational cost, but their development for condensed-phase applications requires identifying systematic deficiencies in their description of intermolecular interactions. Here, we use MACE-OFF24(M), a short-range transferable force field for organic molecules, to evaluate density, isothermal compressibility, volumetric expansion coefficient, enthalpy of vaporisation and surface tension, starting from a benchmark of 146 neat organic solvents from the Virtual Chemistry database. Comparison with experimental data and an empirical force field through molecular clustering reveals a pronounced dependence of prediction errors on molecular chemistry, with particularly large overestimations of thermodynamic response functions and underestimations of surface tension for halogenated compounds and flexible aliphatics, contrasting with the considerably better description of response functions in polyfunctional hydrogen-bonding liquids. These findings, together with an analysis of the training dataset, motivate chemically targeted sampling of bulk and interfacial configurations, alongside an assessment of the choice of reference electronic structure method and interaction range.

</details>

### [FieldForge: A Pretraining and Post-Training Framework for Flow-Based Crystal Generation](https://arxiv.org/abs/2612.26436)
*Jiahao Pi, Yijun Li, Shiqian Tan et al.* · `cond-mat.mtrl-sci` · arXiv:2612.26436v1 · relevance 0.23

- **In one sentence**: FieldForge is a flow-matching crystal generator trained in three stages (pretraining, supervised fine-tuning, and critic-free RL with GRPO-style updates) to produce stable, unique, and novel crystal structures, evaluated on the LeMat-GenBench MP-20 and Alex-MP-20 tracks.
- **In plain words**: This paper is about using AI to design new crystal materials, the solid substances whose atoms are arranged in a repeating pattern, such as those used in batteries or electronics. The authors built a generator that learns to produce crystal structures and then tunes it to favor ones that are physically stable, different from known materials, and varied. They report that their pretrained model scores best on two standard benchmark measures, and that adding fine-tuning and reinforcement learning improves results further.
- **Why it matters**: Finding new crystals that are both stable and genuinely new is a central bottleneck in materials discovery, so better generators could speed up searches for useful materials. The text reports benchmark gains and a few candidates with promising properties, but these are model-side results that would still need experimental confirmation, and the summary alone does not show how large the gains are over prior methods.
- **Background needed**: - Crystal structure: atoms arranged in a repeating 3D pattern; the unit cell is the smallest repeating block.
- Generative models: AI systems that produce new examples resembling training data.
- Flow matching: a training method that learns to move random noise smoothly into realistic structures.
- Transformer: a neural network architecture widely used for language and sequence data.
- Interatomic potential: a fast approximate model of how atoms push and pull on each other, used here to estimate stability without expensive quantum calculations.
- Stable / metastable: stable means energetically favorable; metastable means stable enough to persist, though not the lowest-energy form.
- Novelty and uniqueness: whether a generated crystal differs from known entries in a database (here, Materials Project) and from other generated samples.
- SUN / MSUN: fraction of generated crystals that are stable (or metastable), unique, and novel.
- Reinforcement learning (RL) and GRPO: training by rewarding good outputs; GRPO is a group-based variant that avoids a separate value-estimating critic network.
- Benchmark tracks: standard test sets (MP-20, Alex-MP-20) for comparing generators. · level: research-level
- Matched keywords: materials discovery, interatomic potential

<details><summary>Original abstract</summary>

Generating thermodynamically competitive crystals while retaining novelty remains a central challenge in materials discovery. To address this challenge, we present FieldForge, a flow-based training framework that unifies pretraining (PT), supervised fine-tuning (SFT), and reinforcement learning (RL) within a single crystal generator. Pretraining combines a Transformer supporting variable atom counts with flow matching, while respecting crystal geometry throughout the generative process. SFT then adapts the pretrained generative distribution through controlled data selection, preparing the generator for RL without introducing additional training structures. RL uses a GRPO-inspired critic-free policy update to refine the same velocity field using stability, novelty, and diversity rewards, with stability estimates provided by an interatomic potential. On the MP-20 track of LeMat-GenBench, the pretrained FieldForge model achieves state-of-the-art stable-unique-novel (SUN) and metastable-unique-novel (MSUN) rates, combining thermodynamic quality with uniqueness and novelty. SFT followed by RL further improves generation performance on both MP-20 and Alex-MP-20, demonstrating the effectiveness of the complete training framework. Generated crystals match 55 ICSD-linked Materials Project entries absent from MP-20. Property calculations identify three candidates with promising mechanical, dielectric, or electronic transport properties.

</details>

## Biochemistry

### [Structure and reconstitution of MARCH5 define a RING-CTE interface required for membrane protein ubiquitylation](https://www.biorxiv.org/content/10.64898/2026.12.16.774679v1)
*Acquaviva, B.; Granados-Villanueva, D.; Rossow, A. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.16.774679 v1 · relevance 0.06

- **In one sentence**: Cryo-EM and crystal structures of full-length human MARCH5 show a homodimer in which the C-terminal extension of one copy docks onto the RING domain of the other, and mutations at that interface impair ubiquitylation of the membrane protein Fis1 in a reconstituted system.
- **In plain words**: Cells use small tags called ubiquitin to mark damaged or unneeded membrane proteins for disposal, and a family of enzymes called MARCH ligases does much of this tagging. This paper looks at MARCH5, the family member that sits on mitochondria, the cell's energy-producing compartments. The authors determined its three-dimensional shape at near-atomic detail and found that two copies pair up, with one copy's tail fitting onto the other's active "RING" region.
- **Why it matters**: Disrupting this pairing weakened the enzyme's ability to tag Fis1, a membrane protein it normally acts on, so the interface looks functionally important. The authors also suggest that a similar arrangement may exist in yeast and other MARCH enzymes, and that the structure could guide the design of MARCH5 inhibitors; MARCH5 is linked to cancer in the text, but the paper does not test inhibitors, so the practical payoff remains unproven.
- **Background needed**: - Ubiquitylation: attaching the small protein ubiquitin to another protein as a tag, often signaling its breakdown.
- E3 ubiquitin ligase: the enzyme that picks the target and helps attach the tag; MARCH proteins are one such family.
- RING domain: a compact structural module in many E3 ligases that carries out the tagging step.
- Membrane protein: a protein embedded in a cell membrane; Fis1 is one such protein on mitochondria.
- Homodimer: two identical copies of a protein bound together.
- Cryo-EM and crystal structures: methods for determining a molecule's 3D atomic arrangement; 4.1 Å and 2.4 Å refer to resolution, where smaller numbers mean finer detail.
- Knockout cells and complementation: cells with the gene removed, then restored with a version of the gene to test which features matter. · level: research-level

<details><summary>Original abstract</summary>

The MARCH family of membrane-anchored RING-CH E3 ubiquitin ligases play key roles in membrane protein quality control across cellular compartments, yet structural information on metazoan family members has been limited. MARCH5, the only mitochondrial member of the family, regulates mitochondrial dynamics and apoptosis and has emerged as a cancer vulnerability. How MARCH5 is organized and regulated has remained unclear. Here, we report a 4.1 angstrom cryo-EM structure of full-length human MARCH5 that reveals a homodimer in which the C-terminal extension (CTE) of one protomer docks onto the RING domain of the other, and a 2.4 angstrom crystal structure that resolves this RING-CTE interface in detail. Using a reconstituted system that exhibits physiological substrate selectivity, we show that disrupting the RING-CTE interface compromises dimer integrity and impairs ubiquitylation of Fis1, a full-length membrane protein substrate. A similar requirement for the CTE in yeast Doa10, the ortholog of MARCH6, suggests that this interface may be shared across MARCH ligases. Structure-guided mutagenesis further implicates a conserved amphipathic helix and auto-ubiquitylation in MARCH5 function, and complementation of MARCH5 knockout cells largely corroborates these findings. Together, our results identify the RING-CTE interface as important for supporting MARCH5 dimer integrity and ligase activity and provide a structural basis for developing MARCH5 inhibitors.

</details>

### [Characterization of a glycoside hydrolase that cleaves the rareGalNAcβ1->2(4,6-O-pyruvyl)Gal motif within a bacterial exopolysaccharide](https://www.biorxiv.org/content/10.64898/2026.12.11.773234v1)
*Kietzmann, V. D.; Mrozek, P.; Boehlich, G. J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.11.773234 v1 · relevance 0.05

- **In one sentence**: Two GH123 glycoside hydrolases from the bacterium Luteolibacter sp. VK1 are characterized, with one (Lvk1GH123B) shown to cleave a GalNAcβ1→2(4,6-O-pyruvyl)Gal linkage in a bacterial exopolysaccharide and mutagenesis pointing to Asp589 and Glu590 as catalytic residues.
- **In plain words**: Bacteria make long sugar chains, called exopolysaccharides, that coat them and help them live in groups. This paper studies two enzymes from a soil-and-water bacterium that cut up one such chain produced by a lactic acid bacterium. The authors found that one enzyme, Lvk1GH123B, chops the long chain into shorter pieces by breaking a specific sugar link that had not been reported as a target before.
- **Why it matters**: It adds a previously unreported bond-cutting activity to the GH123 enzyme family, which is useful for understanding how bacteria break down complex sugars. The text does not say what practical uses this might have, so any wider application remains unclear.
- **Background needed**: - Exopolysaccharides (EPS): long sugar polymers that bacteria release outside their cells.
- Glycoside hydrolases (GH): enzymes that cut sugar chains at specific bonds; grouped into families such as GH123.
- Endo-type cleavage: cutting inside the chain rather than nibbling off ends.
- GalNAc and Gal: two sugar building blocks (N-acetylgalactosamine and galactose); a pyruvyl group is a small chemical attachment on the galactose.
- Catalytic residues: specific amino acids (here an aspartate and a glutamate) that take part directly in the bond-cutting reaction.
- Substrate-assisted mechanism: the sugar substrate itself helps the reaction proceed.
- Methods named: size-exclusion chromatography (sorting molecules by size), NMR and mass spectrometry (identifying molecular structure and mass). · level: research-level

<details><summary>Original abstract</summary>

Bacterial exopolysaccharides (EPS) are a diverse group of glycans that can serve a variety of functions in bacterial communities. Their utilization requires carbohydrate-active enzymes capable of depolymerizing the polymer by acting on its backbone to generate smaller products. Here, we report the characterization of two glycoside hydrolases from the Gram-negative bacterium Luteolibacter sp. VK1 that degrade a high-molecular-mass EPS from Lactiplantibacillus pentosus KW1 (EPSLp) by an endo-type mechanism. The two enzymes, designated Lvk1GH123A and Lvk1GH123B, were assigned to the GH123 family based on sequence and structural analyses, with the latter identified as a distant homolog due to its low sequence similarity to known family members. While Lvk1GH123A showed only limited activity, size-exclusion chromatography revealed that Lvk1GH123B rapidly depolymerized EPSLp into smaller oligosaccharides. Nuclear magnetic resonance spectroscopy and mass spectrometry further demonstrated that Lvk1GH123B, cleaved the internal GalNAc{beta}1[-&gt;]2(4,6-O-pyruvyl)Gal linkage in EPSLp, a reaction that has not previously been reported. Substitution of putative active site residues Asp589 and Glu590 markedly reduced activity, supporting their respective roles as the auxiliary aspartate and catalytic glutamate, consistent with the proposed substrate-assisted catalytic mechanism of GH123 enzymes. Together, these findings expand the known catalytic repertoire of GH123 and highlight a previously unreported activity involved in bacterial EPS utilization.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Bootstrapping methods for GRN inference](https://www.biorxiv.org/content/10.64898/2026.12.17.774853v1)
*Morgan, D. L. L.; Sonnhammer, E. L. L.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.17.774853 v1 · relevance 0.14

- **In one sentence**: A book chapter reviewing how bootstrapping and stability selection (TIGRESS, NestBoot) can make gene regulatory network inference more reliable, with benchmarking examples using the pyGS package.
- **In plain words**: This chapter is about working out which genes control which other genes from measurement data, which is noisy and often unreliable. The authors describe a family of methods that repeatedly resample the data across conditions and perturbations, so that each predicted link gets a stability score and weak or spurious links can be filtered out. They also show how to benchmark these methods using a software package called pyGS.
- **Why it matters**: Gene regulatory networks are a basic map of how cells switch processes on and off, so more trustworthy maps matter for understanding biology and for judging drug targets. The text is a tutorial-style review rather than a report of new results, so its value lies in its explanation and practical examples rather than in any new finding.
- **Background needed**: - Gene regulatory network: a map of which genes influence the activity of other genes.
- Inference: estimating that map from measured data, such as gene activity levels in cells.
- Bootstrapping: repeatedly resampling a dataset to see how stable a result is across variations.
- Stability selection: keeping only links that appear consistently across many resampled runs.
- False discovery rate: the share of reported links that are actually false positives.
- Perturbation data: measurements taken after deliberately disturbing a gene or condition.
- Benchmarking: testing a method against data where the correct answer is known. · level: intermediate

<details><summary>Original abstract</summary>

Gene regulatory network (GRN) inference provides critical insights into the transcriptional mechanisms governing cellular processes. While numerous inference algorithms have been developed - ranging from simple linear regression models to pipeline frameworks - many methods suffer from high variability and sensitivity to noise, and do not provide confidence estimates. This chapter explores how bootstrapping and stability selection techniques enhance the reliability of GRN predictions. By repeatedly resampling data across conditions and perturbations, bootstrapping frameworks such as TIGRESS and NestBoot assess link stability, control the false discovery rate, and eliminate spurious regulatory interactions. We explain the theoretical foundations and demonstrate practical benchmarking of these methods using the pyGS package. The examples show how integrating bootstrapping into GRN inference protocols can yield reliable GRNs from noisy biological datasets.

</details>

### [Cells are not sentences: rank-based tokenization in single-cell foundation models limits the capture of gene regulation](https://www.biorxiv.org/content/10.64898/2026.12.16.774671v1)
*Xue, Z.; Gao, Y.; Jia, Y. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.16.774671 v1 · relevance 0.12

- **In one sentence**: This paper tests whether rank-tokenized single-cell foundation models learn gene co-variation caused by regulation, or only gene co-occurrence in expression-ranked sequences, and finds that rank-based training mainly captures co-occurrence.
- **In plain words**: Single-cell foundation models are large AI models trained on gene activity measured in individual cells, and they are often judged by how well they sort cells into types. This paper asks whether these models also learn how genes control one another, by checking their learned gene relationships against simulated and real regulatory data. The authors report that models which order genes by expression rank mostly learn which genes tend to appear together in those rankings, and that this does not reliably translate into better regulatory or perturbation predictions than simpler methods.
- **Why it matters**: It challenges the assumption that adapting language-model designs to cells automatically yields mechanistic insight, and it suggests that encoding choices and training goals matter for regulatory prediction. The text reports results on specific simulated and T-cell datasets, so how far the conclusions generalise to other models or tasks is not established here.
- **Background needed**: - Single-cell RNA sequencing measures how strongly each gene is expressed in each cell.
- Foundation models are large neural networks pretrained on broad data and then reused for other tasks; transformers are the architecture behind language models.
- Tokenization means converting input into discrete units; here each gene is a token, and cells are represented as sequences of genes sorted by expression rank.
- Co-occurrence means two genes often appear near each other in these rank sequences; co-variation means their expression levels change together across cells or conditions.
- Gene regulatory network (GRN) inference aims to recover which genes control which others.
- ChIP-seq and CRISPRi are experimental methods for identifying physical gene binding and for knocking down genes to measure their effects.
- PCA (principal component analysis) is a classic, simple dimensionality-reduction method used as a baseline. · level: research-level

<details><summary>Original abstract</summary>

Single-cell foundation models (scFMs) learn representations of gene expression by treating cells as sequences of gene tokens, often ordered by expression rank. These models perform competitively in benchmarks of cell-type classification, yet they often provide limited improvements over simpler methods for regulatory network inference and perturbation prediction. Here we investigate whether these limitations relate to the gene relationships learned during pretraining. Specifically, we distinguish co-occurrence, reflecting shared rank contexts across cells, from co-variation, reflecting coordinated changes in expression levels. Two genes can occupy distant positions in expression-ranked sequences yet co-vary as a result of regulatory interactions. We thus test which relationships rank-based models learn and whether these model representations provide regulatory information beyond these statistical associations. During training, rank-tokenized transformers aligned their gene geometry with rank co-occurrence rather than co-variation, whereas expression-based approaches aligned substantially better. In GRN inference evaluation, rank-tokenized models recovered the simulated GRN at near-chance levels, while expression-aware approaches achieved higher recovery. In real single-cell data, pretrained embeddings recovered ChIP-seq interactions comparably to atlas-scale PCA and co-occurrence. Across T-cell states, changes in model-derived gene similarities showed little correspondence with changes in CRISPRi effects. Their representations also did not improve over a simple mean baseline in perturbation-response prediction, compared to substantially larger gains from external gene knowledge. Thus, capturing ranking-derived associations did not translate into substantial additional performance for regulatory prediction. These findings show that rank-tokenized training can reinforce gene co-occurrence without capturing co-variation caused by gene regulation. We identify expression encoding and training objectives as joint priorities for improving scFMs for regulatory inference and perturbation prediction. Our study exposes a limitation of adapting language-model formulations to single-cell data. Progress towards mechanistic cell modeling should therefore be assessed by whether alternative encoding approaches capture state-dependent gene regulatory effects, beyond their performance in cell-level classification and transfer.

</details>

## Neuroscience

### [Discrete Neural Coding of Visual Stimuli in the Kemeny Rank Space](https://www.biorxiv.org/content/10.64898/2026.12.16.774407v1)
*Zhou, Y.; Hsu, D. F.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.16.774407 v1 · relevance 0.10

- **In one sentence**: The paper introduces a Kemeny rank space framework that represents visual stimuli by the rank ordering of a population of visual neuron responses, and derives algorithms to reconstruct images from full, partial, or noisy rank information.
- **In plain words**: Brain cells can be thought of as encoding a picture not by how strongly each one fires, but by the order in which they rank from most to least active. This paper asks whether that ranking alone throws away important information. The authors build a formal framework for this kind of rank-based coding and show how an image can be rebuilt from the rankings.
- **Why it matters**: It tests how much a sensory signal can be preserved when only the relative order of neuron responses is kept, which bears on theories of how the brain might compress information. The text does not establish whether the brain actually uses this scheme, so its biological relevance remains an open question.
- **Background needed**: - Rank-order coding: representing a stimulus by which neurons respond most strongly, in order, rather than by exact firing rates.
- Population of neurons: a large group of cells whose responses are combined into one representation.
- Look-up table (LUT) decoder: an earlier method that maps rank patterns back to images using a table learned from natural images.
- Signal-to-noise ratio (SNR, in dB): a measure of how close a reconstruction is to the original; higher means more faithful.
- Discretization and quantization: turning continuous values into a finite set of steps or levels.
- Score function vs. rank function: a score assigns a value to each neuron's response; a rank function converts those values into ordinal positions. · level: research-level

<details><summary>Original abstract</summary>

Rank-based neural representation has been suggested as a method for encoding sensory information. For instance, in vision, this method is known as rank-order coding, where visual stimuli are represented by the ranking of responses from a population of visual neurons. Previously, a decoding method using a look-up table (LUT) trained on natural images could achieve a recognizable recovery with a signal-to-noise ratio (SNR) of up to 15dB. However, the full representational capability of rank-based representation has not been fully established, particularly regarding whether information is lost by exclusively using the rank of a neuronal population. The present work addresses these questions by introducing the Kemeny rank space as a framework for signal representation. We formally investigate the relationship between continuous stimuli and their discrete representation using the ranks of a neuronal population. We formalize the encoding process by introducing the notion of a scoring system that includes a score function, a rank function and a rank-score function. We then derive reconstruction algorithms for recovering the input stimuli from full rank function, partial rank function as well as under noisy conditions. We demonstrate that, with[~]22, 000 neurons - the same number of neurons as in the LUT-based algorithm - natural images can be recovered with an 80dB SNR, almost loss-free. Importantly, this is accomplished without the need for any training. We show that the representation in the Kemeny space can be considered as a simultaneous discretization and quantization scheme, and the SNR increases log-linearly as the number of neurons increases. Furthermore, we demonstrate that the representation is robust to noise. The result we obtained here suggests that under appropriate conditions, rank function of the population response can be used to faithfully represent sensory stimuli in the absence of an exact score function. This opens new avenues for understanding neural processing within the Kemeny rank space representation.

</details>

### [Functional organization of social cognition and language in the human hippocampus](https://www.biorxiv.org/content/10.64898/2026.12.17.774931v1)
*Faul, I.; Deen, B.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.17.774931 v1 · relevance 0.10

- **In one sentence**: Precision fMRI in individual participants maps how the human hippocampus divides into subregions responsive to places, people, and language, and how these subregions couple with cortical networks that share their content preference.
- **In plain words**: The hippocampus is best known for memory, but this study asks whether it also has regions tuned to social and language content, much as the outer brain surface does. The researchers scanned each participant many times across a broad set of tasks, so they could map the patterns within each person's brain. They found separate hippocampal areas responding to places and to people, and a language-responsive area that, unlike language areas in the cortex, did not respond only to words and sentences.
- **Why it matters**: It tests whether the social-spatial split seen in the brain's default network carries into the hippocampus, which bears on models of how the hippocampus works with cortex. The abstract reports the findings but the excerpt gives no detail on how far they generalize beyond these participants.
- **Background needed**: - Hippocampus: a deep, seahorse-shaped brain structure involved in memory, with a head (front) and body (back) along its length.
- Cortex / association cortex: the outer layer of the brain, where higher thinking happens; association cortex combines information across senses and functions.
- Default network: a set of cortical regions that are active during rest and social or self-related thinking; here it is split into a social part and a spatial part.
- fMRI: functional magnetic resonance imaging, which tracks blood flow as a proxy for brain activity.
- Precision fMRI: scanning individuals heavily so that fine, person-specific maps can be drawn instead of averaging across people.
- Selectivity: a region responding much more to one type of content (for example, language) than to others. · level: research-level

<details><summary>Original abstract</summary>

Beyond its established role in declarative memory, the hippocampus has been argued to contribute to a range of high-level cognitive domains including social cognition and language processing. However, the functional organization of hippocampal responses to high-level cognition in humans remains poorly understood. In association cortex, distinct large-scale networks support domains such as social and spatial cognition and language, but it remains unclear whether this organization is recapitulated in the hippocampus. Here, we addressed this question using precision fMRI in individual participants scanned extensively across a broad task battery. The hippocampus contained functionally distinct subregions responsive to places and people, as well as a language-responsive subregion which, unlike neocortical language regions, was not selective for linguistic content. Subregions were organized along the long axis, with place- and language-preferring subregions concentrated in the hippocampal head and person-preferring subregions in the body. Person- and place-preferring subregions were preferentially coupled with cortical networks of matching content preference. Together, these findings indicate that the social-spatial dissociation that organizes the default network extends into the hippocampus, whereas the language selectivity of neocortex does not. These results inform models of how the hippocampus interacts with association cortex to support high-level cognition.

</details>

## Genetics and genomics

### [Sex-biased population genetic models of local ancestry: a phase-type distribution approach](https://www.biorxiv.org/content/10.64898/2026.12.16.773803v1)
*Gonzalez-Delgado, J.; Serdiuk, A.; Krim-Yee, V. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.16.773803 v1 · relevance 0.09

- **In one sentence**: The paper extends Markovian tract-length inference of admixture to sex-biased migration and the X chromosome, using phase-type distributions and a Demes-based implementation (tracts 2.0), and applies it to six admixed 1000 Genomes populations.
- **In plain words**: When two populations mix, each person's genome ends up as a patchwork of stretches inherited from each source group, and these stretches get shorter over generations as chromosomes recombine. This paper uses the lengths of those stretches to work out when the mixing happened and how much it contributed, and it extends the method so it can detect whether the mixing was driven more by men or by women. Applied to six admixed populations from the 1000 Genomes Project, the authors report that most fit a male-biased European contribution, with best-fit models suggesting gene flow recurring over time rather than a single event.
- **Why it matters**: Admixture histories shape disease-risk and population-history studies, and sex-specific signals are usually hard to get at. The paper's claim is that existing tract-length tools were biased for recent mixing and ignored the X chromosome; the text reports the new framework and tool but gives only a summary of the resulting inferences, so the strength of the conclusions about the Colombian and Puerto Rican populations is not something this brief can judge.
- **Background needed**: - Admixed genome: a genome with ancestry from two or more source populations.
- Tract: a continuous stretch of DNA from one source population.
- Recombination: shuffling of DNA between parental chromosomes during egg or sperm formation, which breaks tracts into shorter pieces over generations.
- Markov model: a model where the next step depends only on the current state; used here as an approximation of how ancestry changes along the genome.
- Phase-type distribution: a family of probability distributions describing the time until a process reaches an end state, used here to describe tract lengths.
- X chromosome: sex chromosome; because of its inheritance pattern (men carry one copy, passed from mother), it carries information about sex-biased migration.
- Sex-biased migration: when migrants contributing to a population are predominantly male or female.
- Demes: a standard text format for describing demographic histories.
- 1000 Genomes Project: a public catalogue of human genome sequences from many populations. · level: research-level

<details><summary>Original abstract</summary>

The genomes of admixed individuals can be modeled as mosaics of segments, or tracts, inherited from different source populations. Because recombination breaks down these tracts over generations, their length distribution is informative about the timing and magnitude of admixture. Existing inference tools using tract lengths rely on Markovian approximations that are biased for recent admixture and are restricted to autosomes, which prevents the inference of sex-specific migration. Here we generalize tract-length inference to include sex-biased migration and the X chromosome. To do so, we present a framework to build Markovian approximations of genetic transmission, which starts by modeling recombination during a single meiosis as a Markov process along the genome, and then derives Markov models of ancestral lineages as Quotient Markov Chains. This framework clarifies the relationship between classical Markovian approximations, provides generic formulae for their transition rates, and yields models of increasing accuracy and biological realism. We then show that, under any such model, the distribution of tract lengths can be expressed as a phase-type distribution (or a mixture of them), which avoids tedious model-specific calculations. These methods are implemented in tracts 2.0, which also adopts a standardized, Demes-based specification of demographic models. The suitability of tracts 2.0 is illustrated through demographic inference from local ancestry on six admixed populations from the 1000 Genomes Project, in which tracts on the autosomes and the X chromosome are analyzed jointly. Inferred models with a single pulse of gene flow recapitulate previously documented patterns of male-biased European gene flow in most populations. The best-fit models, however, feature recurrent gene flow. In the Colombian and Puerto Rican populations, inferred gene flow in more recent generations features male bias from multiple source populations, implying a female-biased contribution from the admixed population.

</details>

### [Multiomic profiling of ReNcell VM differentiation reveals regulatory genome remodeling and prioritizes candidate effector genes for neuropsychiatric and behavioral traits](https://www.biorxiv.org/content/10.64898/2026.12.13.773423v1)
*Faryean, J. B.; Lewkiewicz, S. M.; Tulina, N. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773423 v1 · relevance 0.09

- **In one sentence**: Multiomic profiling (RNA-seq, ATAC-seq, Hi-C) of the ReNcell VM human ventral midbrain progenitor line during neuronal differentiation, used to prioritize candidate effector genes at GWAS loci for ADHD, OCD, and risk tolerance.
- **In plain words**: Genetic studies have flagged many spots in the human genome linked to traits such as ADHD, obsessive-compulsive disorder, and risk-taking, but it is often unclear which nearby genes those spots actually affect. The authors grew a human brain-derived cell line that can be turned into neuron-like cells, and mapped which DNA regions were open, which genes were active, and how the DNA folds in 3D as the cells changed. They then used these maps to suggest likely target genes for the trait-linked variants, finding that most suggested genes were not the closest gene to each variant.
- **Why it matters**: It offers a reusable regulatory map in a tractable human neuronal model for interpreting disease-linked genetic variants, which is a common bottleneck in psychiatric genetics. The value for the field depends on how well these cell-line predictions hold up in real brain tissue, which the summary alone does not show.
- **Background needed**: - GWAS (genome-wide association study): scans many people's DNA to find genetic variants statistically linked to a trait; a hit usually points to a region, not a specific gene.
- Effector gene: the gene that a variant actually acts through to influence a trait.
- ATAC-seq: a method that finds DNA regions open and accessible to regulatory proteins, often marking active switches.
- Hi-C: a method that maps which distant DNA segments physically contact each other in the 3D folding of the genome.
- Promoter and enhancer: promoters sit at the start of genes; distal enhancers are regulatory regions farther away that can switch genes on.
- LD score regression: a statistical method that checks whether trait heritability concentrates in certain genomic annotations.
- Neural progenitor cells: immature cells that can divide and later become neurons; ReNcell VM is a cell line of this type. · level: research-level

<details><summary>Original abstract</summary>

Genome-wide association studies (GWAS) have identified numerous loci associated with neuropsychiatric and behavioral traits, but the regulatory mechanisms and effector genes underlying these associations remain difficult to resolve. Here, we generated an integrated transcriptomic and regulatory genomic resource in ReNcell VM, an expandable human ventral midbrain neural progenitor line that differentiates into neurons with dopaminergic and GABAergic features. Using RNA-seq, ATAC-seq, and Hi-C, we characterized changes in gene expression, chromatin accessibility, and three-dimensional genome organization during neuronal differentiation. RNA-seq revealed a transition from proliferative progenitor-associated programs toward neuronal differentiation and synaptic function, accompanied by increased transcriptional similarity to human brain tissues, including substantia nigra. ATAC-seq identified extensive regulatory remodeling, with differentiation-associated accessibility gains preferentially occurring in distal genomic regions rather than at gene promoters. Hi-C revealed largely conserved A/B compartment and TAD organization, accompanied by changes in focal chromatin interactions. Integrating TF footprint enrichment in promoter-associated accessible regions with gene expression and inferred motif activity identified candidate transcriptional regulators and revealed differentiation-associated changes in their expression and inferred regulatory activity. We applied these regulatory maps to interpret GWAS loci for attention-deficit/hyperactivity disorder (ADHD), obsessive-compulsive disorder (OCD), and risk tolerance. Stratified LD score regression revealed distinct patterns of heritability enrichment across differentiation states, with significant enrichment in promoter-connected regulatory regions for all three traits. Integrating GWAS-associated variants with ATAC-seq, Hi-C, and RNA-seq prioritized 84 candidate effector genes in undifferentiated cells and 50 in differentiated cells, supported by both promoter accessibility and gene expression. Notably, across all SNP-gene assignments, more than 80% implicated genes other than the nearest annotated gene. At the risk-tolerance-associated PHC2 locus, coordinated changes in chromatin accessibility, promoter contact frequency, and gene expression illustrated the value of convergent regulatory evidence. Together, these findings establish an integrated regulatory resource in a tractable human neuronal model for prioritizing candidate regulatory variants, effector genes, and mechanisms underlying neuropsychiatric and behavioral GWAS associations.

</details>

## Cell and molecular biology

### [Human pluripotent stem cells are selectively vulnerable to mesendoderm gene activation](https://www.biorxiv.org/content/10.64898/2026.12.09.769791v1)
*Zhang, N.; Torre, D.; Cizin, D. M. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.09.769791 v1 · relevance 0.12

- **In one sentence**: A CRISPRi Perturb-seq screen of 1,983 transcription factors and chromatin regulators in human pluripotent stem cells and during definitive endoderm differentiation identifies SOX4 and SOX11 as strong restrictors of an endoderm/mesendoderm gene module.
- **In plain words**: Human stem cells that can become any cell type carry genes for early embryo development that must stay switched off until the right moment. This paper screened nearly 2,000 gene regulators to see which ones keep those genes quiet, and found that two related genes, SOX4 and SOX11, are among the strongest. When both were knocked down in stem cells, mesendoderm genes (early genes for gut-lining and related tissues) turned on, while neural-associated genes went down.
- **Why it matters**: It suggests that the stem-cell state holds back some developmental lineages more firmly than others, which matters for controlling how these cells are directed to become specific tissues. The authors also report that across 230 published stem-cell perturbation experiments, mesendoderm genes were more often switched on than neuroectoderm genes; how far this generalizes beyond the data shown is not established by the text.
- **Background needed**: - Pluripotent stem cells can give rise to any cell type; they express pluripotency genes such as NANOG.
- Definitive endoderm and mesendoderm are early embryonic lineages that give rise to gut-lining and related tissues; neuroectoderm gives rise to nervous system tissue.
- CRISPRi is a way to switch off genes (without cutting DNA); Perturb-seq pairs such knockdowns with single-cell RNA sequencing to read out the effects.
- Transcription factors are proteins that switch genes on or off; SOX4 and SOX11 are members of the SOX family.
- Polycomb and CoREST are gene-silencing protein complexes.
- Derepression means a gene that was held silent is switched on. · level: research-level

<details><summary>Original abstract</summary>

Human pluripotent stem cells (hPSCs) keep developmental genes restrained yet poised for activation. Whether this restraint is equally robust across lineages remains unclear. We performed CRISPRi Perturb-seq to investigate 1,983 transcription factors and chromatin regulators across pluripotency and definitive endoderm differentiation. Diverse perturbations converged on an endoderm gene module during differentiation, with SOX4 and SOX11 among its strongest restrictors. In hPSCs, combined SOX4/11 loss activated mesendoderm genes while reducing neuroectoderm expression, with approximately one quarter of double-knockout cells coexpressing NANOG and SOX17 proteins versus <1% of controls. We propose that SOX4/11 support neural-associated transcription while suppressing mesendoderm genes, in part by sustaining Polycomb and CoREST expression. More broadly, across 230 published hPSC perturbations, mesendoderm genes were upregulated significantly more frequently than neuroectoderm genes, often without coordinated downregulation of pluripotency genes. Thus, developmental gene programs in hPSCs respond asymmetrically to regulatory perturbations, with the pluripotent state selectively vulnerable to mesendoderm derepression.

</details>

### [Neomorphic PAX3::FOXO1 Hubs Suppress Myogenic and Activate Oncogenic Gene Expression in Alveolar Rhabdomyosarcoma](https://www.biorxiv.org/content/10.64898/2026.12.13.772742v1)
*Zhong, Y.; Di Martino, M.; LeBlanc, C. J. et al.* · `molecular biology` · bioRxiv doi:10.64898/2026.12.13.772742 v1 · relevance 0.12

- **In one sentence**: The paper shows that the cancer-driving fusion factor PAX3::FOXO1 forms phase-separated transcriptional hubs at its target genes in alveolar rhabdomyosarcoma cells, via its disordered region, and that boosting these hubs shifts gene expression from myogenic to oncogenic programs.
- **In plain words**: Alveolar rhabdomyosarcoma is a muscle-derived childhood cancer driven by an abnormal fusion protein, PAX3::FOXO1, that switches on some genes and switches off others. This study tracked that protein inside living cancer cells and found it gathers into tiny, dense clusters ("hubs") on the genes it controls, which helps keep those genes active. The authors also developed a light-triggered tool that enlarges these clusters, and found that doing so suppresses muscle-development genes while activating cancer-promoting genes.
- **Why it matters**: It offers a mechanistic link between a new physical property of a cancer fusion protein (clustering into condensates) and its opposing effects on gene expression, which may point to new ways of targeting such transcription factors. The text does not show whether this leads to any treatment, so the therapeutic relevance remains open.
- **Background needed**: - Transcription factor: a protein that binds DNA and turns genes on or off.
- Fusion protein: a hybrid protein made when two genes join through a chromosome rearrangement; here PAX3 and FOXO1 are combined.
- Alveolar rhabdomyosarcoma (aRMS): an aggressive soft-tissue cancer in children with features of muscle cells.
- Myogenic genes: genes that direct normal muscle development.
- Phase separation / hubs: proteins can condense into droplet-like clusters without a membrane, concentrating molecules locally; disordered regions (IDRs) with floppy, repeating sequences often drive this.
- RNA polymerase II (Ser5-phosphorylated): the enzyme that transcribes genes into RNA; this modified form marks active transcription start sites.
- Single-molecule imaging: tracking individual protein molecules to measure how long they stay bound to DNA.
- CRISPR genome editing: a method for precisely modifying genes in cells. · level: research-level

<details><summary>Original abstract</summary>

The oncogenic fusion transcription factor (TF) PAX3::FOXO1 (P3F) rewires gene expression in alveolar rhabdomyosarcoma (aRMS), but how it exerts opposing effects on myogenic and oncogenic transcriptional programs remains unclear. Here, we investigate the behavior and function of P3F using CRISPR-mediated genome editing, quantitative and single-molecule imaging, chemically inducible phase-separation tools, and functional assays. We show that endogenous P3F forms local high-concentration hubs at its target genes in aRMS cells through multivalent interactions mediated by its intrinsically disordered region (IDR), and that neither parental protein exhibits this hub-forming ability. Endogenous P3F hubs average 117 nm in diameter, preferentially enrich Ser5-phosphorylated RNA polymerase II, and play an important role in transcriptional activation. Live-cell single-molecule imaging further reveals that P3F hub formation stabilizes its binding to chromatin. Using PhaseID, we find that the P3F IDR engages a substantially broader multivalent interactome than the PAX3 IDR. We further develop Phase-separation-induced Endogenous hub Amplification (PhasEAmp) to induce TF IDR condensation at endogenous TF hubs. PhasEAmp-mediated enhancement of P3F hub formation suppresses myogenic gene expression while activating oncogenic transcriptional programs, linking a neomorphic property of the fusion protein to its opposing transcriptional effects.

</details>

## Immunology and microbiology

### [mRNA vaccine-launched protein nanoparticles elicit superior B cell activation and protection from viral disease](https://www.biorxiv.org/content/10.64898/2026.12.16.774315v1)
*Walls, A. C.; Marquette, M.; Tarte, P. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.16.774315 v1 · relevance 0.13

- **In one sentence**: In mice, mRNA vaccines encoding the monkeypox M1 antigen in different structural forms (monomer, trimer, membrane-anchored, or displayed on protein nanoparticles) were compared, finding nanoparticle display gave stronger germinal center B-cell and antibody responses and better protection, while membrane anchoring gave more consistent T-cell responses.
- **In plain words**: Vaccines work by teaching the immune system to recognize a piece of a virus. This study asked whether the shape of that piece matters when the vaccine is delivered as messenger RNA, which cells read to make the protein. Testing mice with monkeypox-derived M1 protein in several shapes, the authors found that shapes clustered onto tiny protein cages produced stronger antibody responses and better protection against orthopoxvirus challenge, while a version anchored to the cell surface produced more reliable T-cell responses.
- **Why it matters**: Most mRNA vaccines currently deliver a single surface-type protein, so showing that protein architecture changes which immune arm responds could guide future vaccine design. The text reports mouse results only; whether the pattern holds in humans or for other viruses is not shown here.
- **Background needed**: - mRNA vaccine: a molecular instruction set that makes cells produce a viral protein, which then triggers immunity.
- Antigen: the part of a pathogen the immune system learns to recognize.
- Nanoparticle: a self-assembling cage of protein, here built so many copies of the antigen are displayed together.
- Monomer vs. trimer vs. multimer: a single protein unit, three units joined, or many units arranged together; clustering usually strengthens immune signals.
- Germinal centers: microscopic sites in lymph nodes where antibody-producing B cells mature.
- B cells and T cells: B cells make antibodies; T cells kill infected cells or help coordinate the response.
- Orthopoxvirus: a virus family that includes monkeypox and smallpox. · level: research-level

<details><summary>Original abstract</summary>

For recombinant protein vaccines, assembly of antigens into large multimeric nanoparticles enhances immune responses compared with monomeric or small oligomeric forms of the same target. It is unknown if this hierarchy extends to mRNA vaccines, especially since mRNA can additionally generate integral membrane variants arrayed on the cell surface. We used M1 from monkeypox virus as a model antigen in mice to explore the optimal protein architectures for mRNA vaccines, comparing monomeric, trimeric, membrane and protein nanoparticle-displayed M1 delivered by mRNA immunization. mRNA encoding nanoparticle-displayed M1 elicited stronger and broader germinal center B-cell responses and superior antibody production, translating to enhanced protection from orthopoxvirus challenges. In contrast, membrane-anchored M1 induced more consistent T-cell responses, highlighting a potential trade-off between humoral and cellular immunogenicity. These findings show that optimal antigen design for mRNA vaccines depends on the desired immune profile and support integrating mRNA and protein nanoparticle technologies in next-generation vaccines.

</details>

### [ANDROMEDA: A Non-Redundant Gene Catalog Integrates Functional and Taxonomic Investigation of the Human Oral Microbiome](https://www.biorxiv.org/content/10.64898/2026.12.17.774874v1)
*Chaudry, I.; France, M.; Ravel, J.* · `microbiology` · bioRxiv doi:10.64898/2026.12.17.774874 v1 · relevance 0.11

- **In one sentence**: ANDROMEDA is a curated, non-redundant catalog of about 7 million oral-microbiome genes, derived from over 100,000 microbial genomes and metagenome-assembled genomes, with taxonomic and functional annotations to support analysis of shotgun metagenomic and metatranscriptomic data.
- **In plain words**: Researchers built a large reference list of the genes found in microbes that live in the human mouth. The list labels each gene with which microbe it likely comes from and what it might do, so that DNA and RNA sequencing data from mouth samples can be interpreted more easily. The authors present it as a tool to help link specific microbes to specific functions.
- **Why it matters**: The oral microbiome has been linked to health, but the mechanisms are poorly understood, which limits practical interventions. A shared gene catalog like this could help researchers move from asking which microbes are present to asking what they are doing, though the text does not report specific findings showing its effect on health outcomes.
- **Background needed**: - Microbiome: the community of bacteria and other microbes living in a body site, here the mouth.
- Shotgun metagenomics: sequencing all the DNA in a sample to see which microbes and genes are present.
- Metatranscriptomics: sequencing the RNA in a sample to see which genes are actively being used.
- Gene catalog: a reference list of known gene sequences that sequencing reads are matched against.
- Non-redundant: duplicate or near-identical genes are merged so each appears once.
- Metagenome-assembled genomes (MAGs): genome sequences reconstructed computationally from mixed community DNA.
- Taxonomic vs. functional annotation: who the gene belongs to versus what it does. · level: intermediate

<details><summary>Original abstract</summary>

Despite growing evidence supporting a role for the oral microbiome in human health, limited mechanistic and functional insight hinders the development of tractable clinical interventions that leverage the microbiome. State-of-the-art omics approaches that can provide such insight include shotgun metagenomics and metatranscriptomics, which assess microbial community composition and transcriptional activity, respectively. However, analyzing and interpreting these complex datasets remains challenging. To facilitate these efforts, we developed ANDROMEDA, a non-redundant gene catalog for the oral microbiome and a complementary analytical framework. Over a 100,000 microbial genomes and metagenome-assembled genomes were processed to generate the ~ 7 million non-redundant genes in ANDROMEDA. The genes are annotated with taxonomic and functional information, enabling the characterization of microbial composition, functional potential, and gene expression. This approach allows ANDROMEDA to attribute specific functions to individual taxa, thereby providing a detailed investigation of the oral microbiome. As we demonstrate, ANDROMEDA provides a foundational resource and analytical framework to advance mechanistic understanding of the oral microbiome, which will accelerate translational applications.

</details>

## Cancer biology

### [Miro1 Links Mitochondrial Distribution to mTORC1-MYC Signaling to Regulate Melanoma Metastasis](https://www.biorxiv.org/content/10.64898/2026.12.16.774512v1)
*Oliveira, G. L.; Novak, J.; Smigova, J. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.16.774512 v1 · relevance 0.10

- **In one sentence**: In a mouse melanoma model, deleting the mitochondrial trafficking adaptor Miro1 reduced cell migration, invasion, lung colonization, focal adhesion maturation and c-MYC-driven metabolic signaling, linking mitochondrial positioning to metastasis.
- **In plain words**: Cancer cells spread by moving, and the power plants inside them (mitochondria) have to be positioned in the right places to fuel that movement. This study looked at a protein called Miro1, which helps move mitochondria around, in a mouse model of melanoma spread. When Miro1 was removed, the cancer cells moved and invaded less, formed fewer colonies in the lungs, and showed changes in their energy and growth-signaling pathways.
- **Why it matters**: It suggests a possible link between where mitochondria sit inside a cell and the metabolic signals that drive metastasis, which could point to new targets for slowing spread. The text reports these findings in one mouse model only, so how far they apply to human cancer is not shown here.
- **Background needed**: - Metastasis: cancer spreading from the original tumor to new organs.
- Mitochondria: structures in cells that produce most of the cell's energy (ATP).
- Miro1: a protein that attaches mitochondria to the cell's transport machinery, so they can be moved.
- Focal adhesions: anchor points where a moving cell grips the surface beneath it.
- mTORC1, AMPK, sestrin2: cell-internal sensors and switches that track nutrients and energy and control growth.
- c-MYC: a master regulator gene that drives cell growth and metabolism; its loss of stability here reduced its target genes.
- p21 and G1/S transition: p21 is a brake on cell division; G1/S is the checkpoint where a cell commits to copying its DNA.
- Wound healing and 3D spheroid invasion: lab tests of how well cells migrate and spread. · level: research-level

<details><summary>Original abstract</summary>

Mitochondrial distribution regulates cancer cell motility; however, its contribution to tumor metastasis and metabolism remains unclear. Here, we investigated the role of mitochondrial trafficking adaptor protein Miro1 in mouse model of melanoma metastasis. Miro1 deletion impaired wound healing, invasion from 3D spheroids and reduced lung colonization in C57BL/6J mice. Miro1 loss was associated with smaller focal adhesions (FAs), impaired FA maturation, disrupted actin cytoskeleton organization, and impaired actin-FA coupling. Although mitochondrial abundance, membrane potential, and basal respiration remained unchanged, Miro1 loss altered mitochondrial morphology, reduced glycolytic ATP production, and decreased the peripheral ATP:ADP index. Furthermore, Miro1 loss increased sestrin2/AMPK activation, decreased mTORC1 signaling, reduced c-MYC-target gene and protein expression, including HK2 and LDHA, and accelerated c-MYC turnover. These changes were associated with increased p21 expression and delayed G1/S transition. Our work provides novel insights into the role of Miro1-dependent mitochondrial positioning in the metabolic regulation of metastatic progression.

</details>

### [Clonal evolution at single-cell resolution uncovers adaptive responses and off-target treatment resistance in ALK-positive lung cancer](https://www.biorxiv.org/content/10.64898/2026.12.18.774787v1)
*Petzold, A.; Darbalaei, M.; Tüns, A. I. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.18.774787 v1 · relevance 0.06

- **In one sentence**: Single-cell barcoding of patient-derived EML4-ALK lung cancer models treated with the ALK inhibitor brigatinib shows how resistant clones emerge in vitro and in vivo, and links CEACAM6 gain and expression to both drug resistance and reduced killing by T cells.
- **In plain words**: Some lung cancers are driven by a fusion gene called EML4-ALK, and targeted drugs can control them for years, but tumors eventually become resistant. This study followed many individual cancer cells, each tagged with a unique DNA barcode, as they were treated with the drug brigatinib in lab dishes and in mice. The authors found that certain cell groups carrying extra copies of a region containing the CEACAM6 gene were favored under treatment and were less affected by the drug.
- **Why it matters**: Resistance that does not come from the cancer cell's own drug target, but from a factor that also weakens immune attack, could matter for choosing later treatments or combinations. The text reports these links in models only, so how far they apply to patients is not established here.
- **Background needed**: - EML4-ALK is a fusion gene: two pieces of DNA joined into one, producing an overactive ALK protein that drives tumor growth.
- ALK inhibitors such as brigatinib are drugs that block this protein; "on-target" resistance means changes at the drug's target, "off-target" means changes elsewhere.
- Clonal evolution: a tumor is a mix of genetically distinct cell lineages (clones), and treatment can select for some of them.
- Single-cell barcoding: each cell is tagged with a unique DNA sequence so its descendants can be tracked over time.
- Copy number variation: a change in how many copies of a DNA segment a cell carries; here, extra copies near CEACAM6.
- CEACAM6 is a cell-surface protein; the paper proposes it helps tumor cells resist T cell attack.
- Patient-derived models and mouse xenografts are lab systems built from patient tumor cells; the mice are immunocompromised, so immune effects are tested only in separate in vitro T cell experiments. · level: research-level

<details><summary>Original abstract</summary>

Although lung cancer remains the leading causes of cancer related mortality overall, subgroups have been identified that show long-term benefit from molecularly targeted therapy. Particularly, recent studies in patients with lung cancer driven by EML4 ALK fusion oncogenes showcase this precision oncology paradigm with more than 50% of patients without progression at 7 years. Nevertheless, emerging on-target and off-target resistance mechanisms ultimately limit treatment efficacy. Here, we used patient derived EML4 ALK positive lung cancer models in vitro and in vivo and high-complexity single-cell barcoding to recapitulate clonal evolution and selection processes under ALK inhibitor brigatinib treatment. Drug-tolerant persisters and drug-tolerant expanding persisters in vitro exhibited genomic heterogeneity and clonal selection. By contrast, tumor-initiating capacity rather than drug-induced selection drove the clonal composition of transplanted tumor cells in vivo in immunocompromised mice. Importantly, we identified treatment-enriched clones characterized by copy number variations that included gains the CEACAM6 locus concomitant with enhanced CEACAM6 expression. CEACAM6-high clones displayed increased resistance to ALK inhibition. Additionally, CEACAM6 levels associated with resistance of ALK-positive lung cancer cells to T cell-mediated killing in vitro. These findings suggest a novel role of CEACAM6 in resistance beyond cell-intrinsic mechanisms. In conclusion, ALK inhibitor therapy selects clonal evolution of resistance with CEACAM6 being a novel mediator of off-target resistance in ALK-positive lung cancer.

</details>

## Ecology and evolution

### [Even better? How community structure matters for ecosystem functioning](https://www.biorxiv.org/content/10.64898/2026.12.16.772532v1)
*Wan, J.; van Ruijven, J.; Hordijk, I.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.772532 v1 · relevance 0.09

- **In one sentence**: This perspective argues that species evenness (how equally abundance is spread across species) deserves a larger role in biodiversity-ecosystem functioning research, and proposes a three-part conceptual framework linking evenness to species interactions.
- **In plain words**: Ecologists have long asked whether having more kinds of species in a community boosts how much it grows or cycles nutrients. This paper focuses instead on evenness, meaning whether the species share the community roughly equally or whether a few dominate. The authors review published studies, report that the link between evenness and ecosystem functioning varies by study type and by organism, and offer a framework to explain why.
- **Why it matters**: Richness has dominated this field for decades, so a systematic argument that evenness matters could change how experiments are designed and interpreted. The framework is conceptual and is only illustrated with simulations and experimental data, so its general validity is not established by the text alone.
- **Background needed**: - Biodiversity-ecosystem functioning research asks how the variety of living things affects processes like biomass production and nutrient cycling.
- Richness is the number of species; evenness is how equally abundance is shared among them.
- "Functioning" means the measurable ecosystem process being studied, such as productivity.
- Competition: species that use resources more effectively can dominate and shift totals.
- Coexistence theory (modern coexistence theory) separates niche differences (species limit themselves more than others) from fitness differences (some species are simply better competitors).
- Mass-ratio and complementarity hypotheses are two older explanations for why diversity affects function: one credits dominant, productive species; the other credits differences among species in how they use resources.
- Phytoplankton are microscopic algae; bacteria and animals are the other organisms the review compares. · level: research-level

<details><summary>Original abstract</summary>

We argue that evenness, long neglected in favor of richness, can play an expanded role in biodiversity-ecosystem functioning research. Despite high variability in published results, evenness-functioning relationships differ systematically by study type: the strongest evidence for positive relationships comes from studies directly manipulating evenness. When evenness varies naturally or as a consequence of other manipulations, outcomes differ by organism: mixed evenness-functioning relationships in plants, negative ones in phytoplankton and animals, and positive ones in bacteria. We synthesize a conceptual framework explaining how these relationships arise from species interactions. First, greater variation in species abundance (i.e., unevenness) may reflect trait variation with no effect on competitive ability, thus having no effect on total functioning (our neutral variation hypothesis). Second, unevenness reflects whether competition allows productive species to dominate, increasing functioning (i.e., the fitness-function relationship, generalizing the literature's mass-ratio hypothesis). Finally, unevenness indicates the degree to which unbalanced competitive impacts drive some species to rarity (i.e., the balance between modern coexistence theory's niche and fitness differences), decreasing ecosystem functioning (i.e., differential competitive impacts, analogous to the complementarity hypothesis). As we illustrate using simulations and experimental data, untangling these components provides mechanistic insight into varying evenness-functioning relationships.

</details>

### [Composition over richness: contrasting top-down and bottom-up effects on lake eukaryotic communities](https://www.biorxiv.org/content/10.64898/2026.12.16.774530v1)
*Guenat, J. M.; Lacroix, G.; Baur, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.774530 v1 · relevance 0.08

- **In one sentence**: A factorial lake experiment crossing perch introduction with nutrient addition, using monthly eDNA surveys over 12 months, finds that top-predator absence mainly shifts eukaryotic genus composition while nutrients and their interaction have little effect.
- **In plain words**: Scientists asked how fish at the top of the food chain and the amount of nutrients in water together shape the many tiny and small organisms living in lakes. They set up lakes with and without perch, some fertilized and some not, and tracked the DNA these organisms leave in the water each month for a year. Removing the top predator changed which kinds of organisms were present, while added nutrients did little on their own or together with the predator.
- **Why it matters**: It suggests that losing a top predator may reshape lake life across many feeding levels, not just the fish, which matters for managing lakes under multiple pressures. The text does not establish how far these patterns generalize beyond these experimental lakes.
- **Background needed**: - Top-down effects: predators limit the animals and microbes below them.
- Bottom-up effects: nutrients and resources at the base of the food web drive growth upward.
- Eukaryotes: organisms with complex cells, including algae, protists (single-celled eukaryotes such as ciliates and flagellates), and small animals.
- eDNA (environmental DNA): genetic material shed into water, sampled and sequenced to identify which organisms are present without catching them.
- Factorial experiment: every combination of treatments is tested, so each factor's effect and their interaction can be separated.
- Genus composition: which groups of organisms are present, as opposed to a simple count of how many kinds there are (richness). · level: intermediate

<details><summary>Original abstract</summary>

Top-down and bottom-up mechanisms shape biodiversity, yet their joint effects remain elusive due to limited multitrophic assessments in ecologically realistic experiments. We implemented a fully factorial experiment crossing top-predator introduction (perch Perca fluviatilis) with nutrient addition in lake ecosystems and monitored eukaryotic community richness and composition monthly using eDNA over 12 months. Top-predator absence tended to alter genus composition, whereas nutrient addition and their statistical interaction had little effect. Richness was more strongly associated with seasonal variation than with treatments. The genera most associated with each treatment combination spanned all trophic groups, from primary producers to secondary consumers and decomposers, such as the primary consumer Collodictyon with lakes with top-predators and without nutrient addition, the green alga Wislouchiella with lakes with top-predators and nutrient addition, the predatory flagellate Katablepharis with lakes without top-predators or nutrient addition, and the predatory ciliate Arcuospathidium with lakes without top-predators and with nutrient addition. Our results show that top-predator loss might restructure lake eukaryotic communities, mostly driven by shifts in protists and small metazoan diversity. Monitoring top-down and bottom-up effects across eukaryotic communities over time is needed for understanding how several facets of biodiversity respond to multiple stressors at once.

</details>

## Plant biology

### [Characterization of the RopGEF gene family in Triticum aestivum, bread wheat](https://www.biorxiv.org/content/10.64898/2026.12.16.774351v1)
*Hamiditabar, Z.; Gulick, P. J.* · `plant biology` · bioRxiv doi:10.64898/2026.12.16.774351 v1 · relevance 0.08

- **In one sentence**: A genome-wide survey of the RopGEF gene family in hexaploid bread wheat, identifying 33 loci (11 paralogous genes across the A, B and D subgenomes), correcting coding sequences against transcript data, and profiling tissue-specific expression and responses to abscisic acid and drought.
- **In plain words**: Wheat has three related copies of its genome, which makes its genes hard to map accurately. This paper catalogs a family of regulatory genes (RopGEFs) that switch on signaling proteins inside plant cells, and finds 33 copies of them. The authors also found that some gene structures in existing reference genome annotations were wrong and fixed them using transcript data.
- **Why it matters**: Accurate gene annotation is a basic resource for crop research, so the corrections and the family catalog may help future work on how wheat grows and responds to stress. The text reports little about direct agricultural payoff, so any practical link to wheat yield or drought tolerance remains unclear.
- **Background needed**: - Genes are DNA segments that encode proteins; annotation means identifying where genes and their exons (coding pieces) lie in a genome.
- Bread wheat is hexaploid: it carries three similar subgenomes (A, B, D), so one gene often has three homeologous copies.
- ROP/RAC proteins are molecular switches in plant cells that relay signals; RopGEFs activate them.
- The PRONE domain is a conserved protein region found in these regulators.
- Abscisic acid is a plant stress hormone; drought stress is water shortage.
- Paralogous genes are related genes that arose by duplication within a genome. · level: research-level

<details><summary>Original abstract</summary>

Rho type guanine nucleotide exchange factors (RopGEFs) regulate ROP/RAC GTPase signaling and play important roles in plant development and hormone responses. This study presents a comprehensive characterization of the RopGEF gene family in hexaploid bread wheat (Triticum aestivum). Thirty three RopGEF loci were identified, corresponding to 11 paralogous genes with homeologous copies across the A, B, and D subgenomes. The coding sequences were verified and corrected by comparison to transcript databases. Several genes had incorrect exon/ structures in existing reference assemblies, highlighting ongoing challenges in annotating complex polyploid genomes. All wheat RopGEF proteins contain a highly conserved plant specific PRONE domain, while their N and C terminal regions show substantial divergence, suggesting functional diversification. RopGEF genes displayed strong tissue specific expression, particularly in reproductive organs, but showed limited transcriptional responsiveness to abscisic acid and drought stress. These findings refine the wheat genome annotation and provide a foundation for future studies of ROP mediated signaling in crops.

</details>

### [Expanding the RHT1 allelic series provides tailored dwarfing variation for wheat improvement](https://www.biorxiv.org/content/10.64898/2026.12.09.772550v1)
*Thomas, S. G.; Rafter, M.; Alarcon-Reverte, R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772550 v1 · relevance 0.05

- **In one sentence**: The paper expands the RHT1 (DELLA) allelic series in wheat by identifying natural and chemically induced variants, creating base-edited variants, and introgressing ten alternative Rht-D1 alleles into four elite backgrounds to assess plant height and agronomic performance.
- **In plain words**: Modern wheat is kept short so it does not fall over under heavy grain, using a few well-known gene versions discovered during the Green Revolution. This study looks for more versions of the same wheat growth-control gene family, some found in existing plant collections, some created with chemicals, and some made by precise gene editing. The researchers then bred ten of these alternative versions into four commercial-style wheat varieties and compared how tall the plants were and how they performed.</plain>
<parameter name="why">Wheat height is a key breeding trait, and the existing dwarfing genes have side effects and offer limited control over height. The text suggests these new variants could give breeders more options, but it reports plant-height and field-style results only for the lines tested, so the practical value is still to be confirmed.
- **Background needed**: - Wheat "dwarfing" genes shorten plants; the Green Revolution versions Rht-B1b and Rht-D1b are widely used.
- RHT1 genes encode DELLA proteins, which act as brakes on plant growth; the DELLA and GRAS domains are parts of these proteins that carry out that role.
- Wheat is hexaploid, with three similar copies (homoeologues) of each gene, labelled A, B and D.
- Allelic series: a set of different versions (alleles) of one gene, each with a different effect.
- Chemical mutagenesis causes random DNA changes; base editing changes single DNA letters at a chosen site; premature stop codons end a protein early.
- Introgression means moving a gene from one line into another through repeated crossing. · level: research-level

<details><summary>Original abstract</summary>

The Green Revolution semi-dwarfing alleles Rht-B1b and Rht-D1b are widely deployed in modern wheat breeding, but their pleiotropic effects and limited flexibility in controlling plant height highlight the value of alternative dwarfing variants. In the current study, we expanded the RHT1 allelic series through the identification, development and characterisation of natural, chemically induced and genome-edited variants. We identified previously unexploited amino acid substitutions and premature stop codons affecting the N-terminal DELLA domain and distinct regions of the C-terminal GRAS domain across all three RHT1 homoeologues, producing a broad range of plant height phenotypes. We demonstrated the feasibility of using targeted base editing to complement chemical mutagenesis and further expand functional variation at the RHT1 loci. To evaluate their breeding potential, we introgressed ten alternative Rht-D1 alleles into four elite wheat backgrounds, revealing variation in plant height and agronomic performance between alleles and genetic backgrounds, providing a basis for selecting alternative dwarfing variants. Together, these materials provide a diverse, genetically defined resource for investigating DELLA-mediated growth regulation and expanding the range of dwarfing alleles available for wheat improvement.

</details>

## Bioengineering and synthetic biology

### [Structural and functional insight into how the RNA aptamer Nap1 activates transcription of NagR-controlled gene expression](https://www.biorxiv.org/content/10.64898/2026.12.16.774481v1)
*Maurer, L.; Makarova, M. O.; Wang, T. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.16.774481 v1 · relevance 0.08

- **In one sentence**: The paper reports how a selected RNA aptamer (Nap1) binds the DNA-binding domain of the bacterial repressor NagR, with a 1.6 Å crystal structure, NMR and single-molecule force data, and shows it switches on NagR-controlled gene expression.
- **In plain words**: Bacteria switch genes on and off using repressor proteins that sit on DNA and block transcription. This study found a short piece of engineered RNA, called an aptamer, that latches onto one such repressor, NagR, from the soil bacterium Bacillus subtilis, and stops it from gripping DNA, so the genes it controls turn on. The authors used crystal structure and other measurements to show how the RNA folds and binds.
- **Why it matters**: The work offers a way to control gene switches using RNA rather than only proteins, which may be useful for synthetic biology tools that need to regulate genes independently of the host's own systems. The text presents Nap1 as a precise, orthogonal tool, but its practical uses are described only in general terms and have not been tested in the text shown.
- **Background needed**: - Gene regulation: a repressor protein binds a DNA site (operator) and blocks a gene from being read.
- Aptamer: a short RNA (or DNA) molecule selected in the lab for its ability to bind a specific target.
- GntR/HutC family: a large family of bacterial repressor proteins; NagR is one member.
- Crystal structure: a 3D atomic map of a molecule, obtained from X-ray diffraction of crystals; 1.6 Å is a very fine resolution.
- Non-canonical base pairs: RNA bases pairing in unusual ways, not the standard A-U and G-C pairs.
- NMR spectroscopy and single-molecule force spectroscopy: methods for studying molecular shape and flexibility in solution and by pulling on single molecules.
- Orthogonal: working independently of a cell's native gene-control machinery. · level: research-level

<details><summary>Original abstract</summary>

RNA aptamers targeting bacterial repressor proteins are promising tools in synthetic biology by adding a new layer to established protein-based gene regulation. In the present study, we selected an RNA aptamer binding the transcriptional repressor and GntR/HutC family member NagR from Bacillus subtilis by a combination of in vitro selection and in vivo screening. A detailed structural and functional characterization revealed that the aptamer Nap1 prevents operator binding, thereby activating NagR-controlled gene expression. We determined the crystal structure of Nap1 in complex with the DNA-binding domain of NagR at 1.6 A resolution. The aptamer folds into a helix that presents a 19-nucleotide-binding region characterised by numerous non-canonical base pairs. Nuclear magnetic resonance spectroscopy and single-molecule force spectroscopy reveal that the binding region of the free RNA is largely unstructured and adopts its tertiary fold only in the presence of the protein. A comparison with a recently described RNA aptamer that binds to the related repressor DasR reveals no structural similarities, even though both aptamers bind to identical sites of the corresponding proteins. Overall, this work establishes Nap1 as a precise molecular tool for orthogonal gene regulation and opens a wide range of applications.

</details>

### [EasyGuide 4: A Multimodal CRISPR System for Saccharomyces cerevisiae via In Vivo gRNA and Donor Assembly](https://www.biorxiv.org/content/10.64898/2026.12.15.774374v1)
*Barreto, J. A.; de Bem, L. S.; de Souza, S. F. D. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.15.774374 v1 · relevance 0.07

- **In one sentence**: EasyGuide 4 is a yeast (S. cerevisiae) CRISPR vector platform that assembles guide RNA and DNA donor cassettes inside the yeast cell from PCR products, enabling gene knockouts, CRISPRi/CRISPRa, and base editing, plus a pooled barcoded screen under industrial stresses.</one_liner>
<parameter name="plain">Researchers describe a set of genetic tools for editing the genome of baker's yeast, a common workhorse for making fuels and chemicals. Usually the editing pieces must first be assembled in the bacterium E. coli, which takes time; here the authors build them directly inside the yeast cell from short DNA fragments made by PCR, claiming the whole process can be done in about a day. They report high deletion efficiencies (up to 100% for single genes, 63-80% for double, and over 80% for triple deletions) and use 31 edited strains in a pooled test under industrial stresses.
- **Why it matters**: Faster, cheaper yeast genome editing could speed up the development of yeast strains used in industrial bioproduction, such as converting plant material into chemicals. The text reports the efficiencies and workflow claims but does not show how it compares with existing methods in detail, so the practical advantage is best judged by the full paper.</why>
<parameter name="background">- CRISPR/Cas9: a molecular tool that cuts DNA at a location set by a short guide RNA, so specific genes can be disrupted or edited.
- CRISPRi / CRISPRa: versions that switch genes down or up without cutting DNA.
- Base editing: changing a single DNA letter without a full cut.
- Plasmid (episome): a small circular DNA molecule separate from the chromosome, used to carry the editing tools.
- PCR amplicon: a DNA fragment copied in a lab reaction, used here as the building block.
- Gene knockout: deleting or disabling a gene to see its effect.
- Pooled screen with barcodes: many strains are mixed and grown together; the guide sequence serves as a tag to track each strain's abundance.
- Saccharomyces cerevisiae: baker's/brewer's yeast, a standard model and industrial organism.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

CRISPR/Cas9 technologies have transformed synthetic biology in Saccharomyces cerevisiae, yet many genome-editing workflows remain constrained by the need to pre-clone functional components in Escherichia coli. Here, we present EasyGuide 4, a next-generation vector platform that unifies diverse CRISPR applications via in vivo assembly of gRNA and DNA donor cassettes from PCR amplicons in yeast. The streamlined pEasyG4 series offers a range of selectable markers (nat, hph, zeo, kan, URA3) and replication origins (2micron and CEN/ARS), enabling standardized PCR amplification and modular multi-gRNA assembly, with the potential to express up to six gRNAs across independently selectable episomes. Combined with the EasyOligo strategy, it condenses donor generation, gRNA vector assembly, and strain transformation into a single-day workflow without in vitro ligation or bacterial propagation. For genomic deletions, pEasyG4 vectors achieved efficiencies of up to 100% for single-gene knockouts, 63-80% for double knockouts, and over 80% for simultaneous triple-gene deletion driven by a tripartite donor. We further demonstrate that pEasyG4 enables straightforward in vivo assembly of multi-gRNA vectors for CRISPRi, CRISPRa, and cytidine base editing. Complementary to gRNA cloning, EasyAssembler and EasyFusion facilitate the construction of multipart DNA donors and expression cassettes. To demonstrate its applicability to pooled phenotypic screening, we competed 31 CRISPR-modified strains alongside four controls under industrial stresses (acetic acid, furfural, and lignocellulosic hydrolysate), tracking strain dynamics by sequencing 20-nt gRNA spacers as intrinsic barcodes. Altogether, EasyGuide 4 provides a robust, flexible, and cost-effective platform for streamlining genome engineering and accelerating yeast cell factory development.

</details>

## Mathematical biology (arXiv)

### [More molecules, less information?](https://arxiv.org/abs/2612.28643)
*William Bialek, Thomas Gregor* · `q-bio.MN` · arXiv:2612.28643v1 · relevance 0.11

- **In one sentence**: The paper argues, using a simple model, that adding more molecules at a biochemical network's input can reduce how much information the network transmits, when the input distribution is already matched to the network's behavior.
- **In plain words**: Cells pass signals along using very small numbers of molecules, which limits how much information gets through. The paper asks what happens when you increase the number of molecules at the input: intuitively the signal should get cleaner, but the authors suggest that under natural conditions it can actually carry less information. They support this with calculations in a simple model, which suggest the effect is small but could be observed.
- **Why it matters**: It challenges the intuition that less noise always means more information, which matters for how we understand signaling in cells. The text does not show experimental tests, so how far the result holds in real cells is unclear.
- **Background needed**: - Information here means the amount a system's output tells you about its input (as in Shannon information theory).
- Noise means random fluctuations; with few molecules, chance variation is large.
- "Matching" means the network's response suits the typical range of inputs it receives.
- The result rests on a simple model; the abstract gives no details of its assumptions.
- Biochemical and genetic networks are the chemical circuits inside cells that sense and respond to signals. · level: research-level

<details><summary>Original abstract</summary>

Information flow through biochemical and genetic networks is limited by the small numbers of molecules involved. Extracting the maximum possible information from these few molecules requires ``matching'' between the distribution of inputs and the behavior of the network itself. If cells achieve the optimal match under natural conditions, artificially increasing the number of molecules at the input can decrease information transmission even though the system should be less noisy. Calculations in a simple model suggest that this counterintuitive effect is small but observable.

</details>

### [Constant selection on haplotypes can maintain genetic diversity and lead to cycles and chaos](https://arxiv.org/abs/2612.27555)
*Daniel B Weissman* · `q-bio.PE` · arXiv:2612.27555v1 · relevance 0.07

- **In one sentence**: Shows, via examples with three to six loci, that constant frequency-independent selection on haplotypes can maintain polymorphism at stable equilibria and produce stable limit cycles and chaos, contrary to the long-held belief that such selection needs dominance or can't sustain diversity beyond two loci.
- **In plain words**: Genes sit on chromosomes, and populations carry many combinations of gene versions (haplotypes). The paper asks whether natural selection that favors fixed combinations, without depending on how common they are, can keep several versions alive in a population. The authors find that with three or more genetic positions it can, and that under some settings the population's gene frequencies settle into repeating cycles or even chaotic, unpredictable swings.
- **Why it matters**: It overturns a belief that had been proven for one locus, loci in linkage equilibrium, and two loci, and it bears on how genetic variation is maintained. The authors note the dynamics occur only in fairly small regions of parameter space, so how common they are in real populations is unclear.
- **Background needed**: - Locus: a position on a chromosome; alleles are the versions of a gene found there.
- Haplotype: a combination of alleles across linked loci inherited together.
- Selection with constant fitnesses: each haplotype has a fixed survival/reproduction advantage that does not change with its frequency.
- Dominance / heterozygote advantage: the usual mechanism that keeps variants in a population, where having two different versions helps.
- Linkage equilibrium and tight vs loose linkage: how often nearby genes get separated by recombination during reproduction.
- Stable equilibrium, limit cycle, chaos: a steady mix, a repeating loop of mixes, and unpredictable but bounded behavior over time.
- Lyapunov function: a quantity that always moves in one direction, as if the system were optimizing something; its absence here means selection is not simply maximizing a single measure. · level: research-level

<details><summary>Original abstract</summary>

It is generally believed that selection with constant, frequency-independent fitnesses can only maintain genetic variation if there is dominance, as in the classic example of heterozygote advantage. This belief that selection on haplotypes cannot maintain diversity has been proven for a single locus, for loci in linkage equilibrium, and for two loci. Here we show that the belief is false for three or more loci. We give examples of stable polymorphic equilibria with three to six loci. In addition to equilibria, we also find stable limit cycles and chaos. This is the first time that constant, frequency-independent selection has been shown to lead to chaos, with or without dominance. The three-locus examples share a common architecture, with one locus with a high-frequency polymorphism loosely linked to a pair of tightly linked loci carrying rare minor alleles, and the examples with more loci extend this architecture by adding additional loosely linked loci. The basins of attraction and the regions of parameter space leading to these dynamics are fairly small, so it is unclear how prevalent they should be in natural populations, but their existence shows that even in this simplest setting evolution does not in general have a Lyapunov function, i.e., it is not optimizing anything, and that we are only beginning to understand the range of possible dynamics.

</details>

## Epidemiology

### [Depression symptoms and risk of mortality according to cardiovascular disease status: Multi-cohort studies](https://www.medrxiv.org/content/10.64898/2026.12.16.26370707v1)
*Mousavi, S. E.; Ho, F. K.; Bell, S. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.16.26370707 v1 · relevance 0.15

- **In one sentence**: Multi-cohort study (NHANES, replicated in UK Biobank) comparing the association between depressive symptoms, screened with the 2-item Patient Health Questionnaire, and all-cause mortality in people with and without existing cardiovascular disease.
- **In plain words**: This study asks whether feeling depressed is linked to dying sooner, both in people who already have heart or blood-vessel disease and in people who do not. Researchers used survey data from about 31,000 US adults (NHANES) and checked the pattern in about 467,000 UK Biobank participants, then linked them to national death records. In both groups, possible depression was associated with a higher risk of death, even after accounting for other risk factors.</raw>
<parameter name="why">Depression is often treated as a risk factor in heart patients, but the evidence from general population samples was described by the authors as scarce, so this adds data from non-clinical groups. The authors argue it supports identifying and treating depression to help prevent heart disease and early death, though the study is observational and cannot show that treating depression would change outcomes.
- **Background needed**: - Cardiovascular disease (CVD): conditions of the heart and blood vessels, such as heart attack or stroke.
- Cohort study: following a group of people over time to see who develops an outcome, here death.
- Hazard ratio: a comparison of how quickly events happen in two groups; 1.41 means about 41% higher rate of death in the group with possible depression, under the study's assumptions.
- Patient Health Questionnaire-2: a two-question screening tool for depressive symptoms, not a formal diagnosis.
- Multivariable adjustment: statistically accounting for other factors such as age, smoking or blood pressure.
- Observational data: associations only; causation is not established by this design. · level: intermediate

<details><summary>Original abstract</summary>

Background: Although depression is regarded as a risk factor for mortality in cardiovascular disease (CVD) patients, corresponding evidence in large, general population-based (non-patient) cohorts is scarce and lacking from position statements. We compared the relationship between depression and mortality in people with and without existing CVD. Methods: We used data from the US National Health and Nutrition Examination Survey (NHANES; 7 cohorts, N=31,211) alongside UK Biobank (1 cohort, N=467,257), our replication cohort. In both, baseline depression symptoms were captured using the 2-item Patient Health Questionnaire; existing CVD and covariate data were assessed using similar protocols; and individuals were linked to national registries for cause-specific mortality. Results: In NHANES, a mean of 7.5 (SD 4) years of mortality surveillance gave rise to 1,047 deaths from all causes in 3,331 people with existing CVD, and 2,037 deaths in the 27,880 without CVD. After multivariable adjustment, there was a positive depression?mortality association in both CVD patients (hazard ratio [95% confidence interval] for possible depression versus no symptoms: 1.41 [1.11?1.81]) and people without CVD (1.73 [1.42?2.10]). The same pattern of results was apparent in UK Biobank. The strength of the depression?death association was greater than corresponding estimates for the majority of conventional CVD risk factors and similar to those for the social determinants of health. Excess mortality in people with possible depression was also apparent in those who were otherwise classified as low CVD risk. Conclusions: In people with and without established CVD, the association between depression and mortality risk was independent of conventional risk factors and at least as strong as most of them. That excess mortality in low-risk people with depression was also found implicates a need for identification and treatment of this psychiatric disorder for the avoidance of CVD and premature death.

</details>

### [Preschool cognitive function and mortality through age 51 years](https://www.medrxiv.org/content/10.64898/2026.12.16.26370638v1)
*Batty, G. D.; Mousavi, S.; Hamer, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.16.26370638 v1 · relevance 0.10

- **In one sentence**: A prospective analysis of the 1970 British Cohort Study examines whether cognitive test scores at age 5 (before formal schooling) predict mortality by age 51, adjusting for birth weight, family socioeconomic status, and childhood distress.
- **In plain words**: This study asks whether how well a child thinks at age 5, before starting formal school, is linked to whether they die earlier in adult life. Researchers followed about 11,500 people born in Britain in 1970 who had complete early cognitive tests, and tracked deaths up to age 51. Children in the top quarter for thinking skills had lower odds of dying by 51 than those in the bottom quarter, and the link held after accounting for other early-life factors.
- **Why it matters**: Most earlier work on childhood thinking and adult death could not separate its effect from years of education, so this design, which measures ability before schooling starts, addresses a known gap. The text does not show how large the effect is in absolute terms or how much of it is explained by other routes, so its wider significance remains uncertain.
- **Background needed**: - Birth cohort study: a research project that follows a large group of people born in the same period over many years.
- Cognitive function: general thinking and reasoning ability, here measured with simple tests such as drawing a human figure, copying shapes, and picking out pictures of words.
- Odds ratio (OR): a measure of how much more or less likely an outcome is in one group compared with another; an OR below 1 means a lower chance. Values in brackets are 95% confidence intervals, a range of plausible values for the estimate.
- Quartile: dividing a group into four equal-sized ranks; the highest quartile is the top 25%.
- Confounding: when another factor, such as family income, could explain an apparent link. The authors adjusted for several such factors.
- Standard deviation: a typical spread of values around the average, used to compare measures on a common scale. · level: intermediate

<details><summary>Original abstract</summary>

Importance: It is well established that higher childhood (pre-morbid) cognitive function is linked to a lower risk of adult mortality, but separating the influence of education from that of cognitive function has not been possible. Objective: To examine the association of childhood cognitive function measured before formal schooling with mortality across the life course. Design: Prospective birth cohort study (1970 British Cohort Study) with cognitive testing at age 5 years (1975) and follow-up for mortality to age 51 years (2021). Data were analyzed from June 2026 to December 2026. Setting: England, Scotland, and Wales. Participants: A total of 18032 births (8655 females) in 1970, of whom 11571 children had complete cognitive test data at age 5 years. Exposures: The primary exposure was general cognitive function as ascertained at age 5 years using four widely used tests: the Human Figure Drawing Test, a Copying Designs Test, the English Picture Vocabulary Test, and the Profile Test. Main Outcomes and Measures: The primary outcome was mortality by age 51 years. The secondary outcome was mortality at different points across the life course. Results: In an analytical sample of 11571 children (5610 females), 315 deaths occurred by age 51. After adjusting for birth weight, family socioeconomic status, and childhood psychological distress, children in the highest quartile of cognitive function had lower odds of death by age 51 than those in the lowest (odds ratio [95% confidence interval]: 0.68 [0.49; 0.95]). Odds of death were similarly lower in the three upper quartiles than in the lowest (p-value [trend] 0.018). This inverse association between cognitive function and mortality was evident by age 26 years and remained across the life course. The strength of the association for cognitive function with mortality was similar to that apparent for other early-life characteristics, including greater birth weight (per one standard deviation higher 0.86 [0.77; 0.97]), high family socioeconomic status (versus low: 0.84 [0.46; 1.43]), and low childhood distress (versus high: 0.72 [0.55; 0.95]). Conclusions and Relevance: In a unique study, higher cognitive function at age 5 was associated with lower mortality across the life course through to the sixth decade. These observations appear to be independent of formal education.

</details>

## Infectious diseases

### [Acquaintance Referral Can Reduce Time Required for Vaccine Efficacy Trials](https://www.medrxiv.org/content/10.64898/2026.12.15.26370257v1)
*Nishi, A.; Ando, H.; Cassol-Pawson, N. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.15.26370257 v1 · relevance 0.07

- **In one sentence**: A simulation study on Portland, Oregon mobility networks testing whether asking early trial volunteers to refer their acquaintances (random or highest-contact) can shorten the time needed to confirm vaccine efficacy in a COVID-19-like phase III trial.
- **In plain words**: Vaccine trials need enough infections among volunteers to prove a vaccine works, and this can take months. The paper asks whether recruiting people through their friends, using a known quirk of social networks (your friends tend to have more friends than you do), could help trials reach those infections faster. The authors tested this with computer simulations built on real movement data from Portland, Oregon, mimicking the US COVID-19 epidemic in 2020.
- **Why it matters**: Faster vaccine trials matter for the stated goal of having vaccines ready within 100 days of a new pathogen appearing. The reported gains are modest in the simulations (up to 5 days for random referrals and 17 days for best-contact referrals), so the value depends on whether they hold up in real trials; the text does not address that.
- **Background needed**: - Vaccine efficacy (VE) trial: a study that compares infection rates between vaccinated and unvaccinated volunteers to see how well a vaccine protects.
- Phase III trial: the large final-stage trial before approval; it needs enough infection cases to give a reliable answer.
- Friendship paradox: on average, your friends have more friends than you do, because highly connected people show up in more friendship lists.
- Network-based simulation: a computer model where people are nodes linked by contacts, used to test how recruitment or spread would play out.
- Mobility-based network data: records of who physically meets whom, here derived from movement data.
- CEPI's 100-day goal: a target to have vaccines available within 100 days of a new pandemic pathogen being identified. · level: intermediate

<details><summary>Original abstract</summary>

The Coalition for Epidemic Preparedness Innovation (CEPI) aims to have new vaccines available within 100 days of the next pandemic pathogen. However, the Phase III trials for COVID-19 vaccines took 75 days or more. Therefore, novel methods are needed to reduce the time required for vaccine efficacy (VE) trials. Here, we propose trial participant recruitment methods that exploit the friendship paradox (the phenomenon that, on average, an individuals acquaintances have more acquaintances than the individual). We used mobility-based network data from Portland, Oregon for our network-based simulations, and mimicked the COVID-19 epidemic in the US and a phase III trial in 2020. The results show that the proposed approach, in which seed individuals who initially express interest in contributing to a VE trial are not enrolled but instead refer their random acquaintances or best acquaintances (those maintaining the highest physical contacts) for trial participation, can reduce the time required to confirm VE by up to 5 and 17 days, respectively.

</details>

### [Nonlinear effects of tropical cyclones on global dengue burden](https://www.medrxiv.org/content/10.64898/2026.12.14.26370471v1)
*Krasovich Southworth, E.; Singleton, A. L.; Childs, M. L. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370471 v1 · relevance 0.03

- **In one sentence**: Using monthly dengue case counts and storm wind and rainfall data for 1981–2022, this study estimates how 1,204 tropical cyclones across 30 countries and territories affected dengue burden, finding nonlinear rainfall effects, a two-month lag, and strong-wind effects within 100 km of storm tracks.
- **In plain words**: Tropical storms can both spread and reduce dengue, a mosquito-borne viral illness, so their overall effect has been unclear. The researchers combined four decades of monthly dengue case records with wind and rain measurements from 1,204 storms in 30 countries and territories. They found that dengue rises with wind speed, that rain helps dengue at low amounts but hurts it at high amounts, and that the added cases peaked about two months after a storm, close to the storm's path.
- **Why it matters**: The text suggests that a storm's net effect on dengue hides large local differences, which could help health planners decide where and when to focus extra prevention after a storm. How well these patterns transfer to other regions or to future climates is not addressed in the given text.
- **Background needed**: - Dengue is a viral disease spread by mosquitoes, mainly Aedes species, which breed in standing water.
- A tropical cyclone (hurricane or typhoon) brings strong winds and heavy rain.
- "Nonlinear" means the effect does not rise steadily with the input; for example, a little rain may help while a lot may harm.
- A "lag" is the delay between an event and its effect; here, about two months.
- "Burden" refers to the total number of cases and the health load they create.
- Monthly case data and storm-track records are the main data sources; the text does not detail the statistical model used. · level: intermediate

<details><summary>Original abstract</summary>

Tropical cyclones bring damaging winds and heavy rainfall that can shape dengue transmission, yet their net effect remains unclear, with plausible pathways differing in magnitude and sign. Combining monthly dengue case data with wind and rainfall data between 1981-2022, we estimate how dengue responds to 1,204 observed cyclones across 30 countries and territories. Dengue rises with wind speed, whereas rainfall increases dengue at low levels but decreases it at high levels, with the overall effect depending on background rain conditions when a storm hits. A storm's net effect masks heterogeneous local impacts, and we identify where and when to target storm response: dengue incidence peaked two months post-exposure and within 100 km of storm tracks, where strong winds, not rainfall, drove the added case burden.

</details>

## Public and global health

### [A Method for Analyzing Public Centers for Medicare & Medicaid Services Deficiency Narratives with Natural Language Processing](https://www.medrxiv.org/content/10.64898/2026.12.15.26370580v1)
*Michael, S. S.; Artz, M.; Walton, T. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.15.26370580 v1 · relevance 0.07

- **In one sentence**: This methods paper describes a multi-stage pipeline that combines rule-based text filtering, constrained large language model (LLM) scoring, and human-approved thresholds to turn about 280,000 CMS hospital deficiency narratives into a traceable dataset on emergency department boarding.
- **In plain words**: Hospitals that break Medicare rules receive written citation records from inspectors, and these narratives contain useful detail about patient care. This paper shows a way to sort through roughly 280,000 of these records to find ones about emergency department "boarding," where patients wait in the ER after a decision to admit them. The authors used simple keyword-style filtering first, then an AI language model to score relevance, and checked the results against human-labeled examples.
- **Why it matters**: Regulatory inspection records are public but very large and hard to search consistently, so a reproducible way to extract question-specific data could help health services researchers. The text reports only a small validation set (76 human-annotated records) and a demonstration rather than a substantive finding about boarding, so its practical value beyond this use case is not yet established.
- **Background needed**: - CMS (Centers for Medicare & Medicaid Services) is the US federal agency that oversees Medicare and Medicaid and inspects hospitals.
- A "deficiency narrative" is the written description of a rule violation found during an inspection.
- Emergency department (ED) boarding means patients remain in the ER while waiting for an inpatient bed.
- Natural language processing (NLP) is computer analysis of text; an LLM is a large AI language model.
- Precision and recall measure how often a classifier's positive labels are correct (precision) and how many true cases it finds (recall); F1 combines them.
- A confidence interval gives a range of plausible values for a measured statistic.
- "Source-traceable" means each output can be linked back to the original record. · level: intermediate

<details><summary>Original abstract</summary>

Objective. To describe a method of converting public regulatory citation records into question-specific, source-traceable datasets for health services research. Study Setting and Design. This methodological demonstration used Centers for Medicare & Medicaid Services (CMS) hospital deficiency narratives (2010-2026) and applied a sequential pipeline of deterministic filtering, constrained large language model (LLM) scoring, human-approved thresholding, and summarization to an illustrative use case of emergency department (ED) boarding. Primary outcomes were model-assigned relevance classifications. Data Sources and Analytic Sample. We analyzed secondary public CMS data from approximately 279,880 hospital citations. A deterministic stage restricted records to those describing a patient in an ED. An LLM scored only those records. Evaluation used 76 human-annotated actual records: 30 ED-related and 46 confusion/look-alikes. Principal Findings. The deterministic stage correctly classified all 30 ED-related records (recall 1.000, 95% CI 0.886-1.000) and misclassified 5 of 46 non-ED records (precision 0.857, 95% CI 0.706-0.937; F1 0.923), selecting 27,665 records (9.9%) as ED-related. LLM scoring identified 600 records (2.2%) with relevance >=0.8 for boarding. Final LLM summarization was demonstrated using all 21 records from 2025 with relevance scores >=0.9. Conclusions. This multi-stage approach combines deterministic natural language processing with LLM scoring to support reproducible, modular, versioned, source-traceable regulatory and health services research that humans can validate.

</details>

### [Health insurance, migration, and social inequalities in cervical and breast cancer screening among Colombian women: A cross-sectional analysis of the 2025 National Demographic and Health Survey](https://www.medrxiv.org/content/10.64898/2026.12.15.26370544v1)
*Galvis-Acevedo, S.; Londono-Gallego, J. L.; Jaramillo-Aguirre, L. S.* · `public and global health` · medRxiv doi:10.64898/2026.12.15.26370544 v1 · relevance 0.05

- **In one sentence**: A cross-sectional analysis of the 2025 Colombian National Demographic and Health Survey examining how insurance type, Venezuelan migration, education, ethnicity, conflict victimization and disability relate to cervical and breast cancer screening gaps among women.
- **In plain words**: This study looks at who gets routine cancer checks in Colombia, the country's cervical (cervix) and breast cancer screening tests. Using a large national household survey, the researchers compared women by health insurance type, whether they were born in Venezuela, their education, and whether they identify as Indigenous. About 1 in 5 women were not up to date on cervical screening, and about 42% had no mammogram in the past three years.
- **Why it matters**: The results show that screening gaps follow the structure of the health insurance system, with uninsured women and those in the subsidized scheme least covered, and that Venezuelan migrant women fare worse only in some insurance groups. This points to insurance enrollment and organized screening programs as possible levers, though the text does not test whether specific policies would close the gaps.
- **Background needed**: - Cervical cancer screening checks for abnormal cells or the human papillomavirus (HPV) virus; mammography is an X-ray of the breast used to detect breast cancer.
- "Up to date" here means a qualifying test within the past three years.
- Colombia's health system has a contributory scheme (funded by formal employment contributions) and a subsidized scheme (for lower-income people funded by the state).
- Prevalence ratio (PR): how much more often an outcome occurs in one group than a reference group; a PR of 1.5 means 50% more often.
- Poisson regression with survey weights: a statistical method adjusting results so a sample of households represents the whole country.
- Cross-sectional: data collected at one point in time, so it shows associations, not cause and effect. · level: intermediate

<details><summary>Original abstract</summary>

Cervical and breast cancer screening coverage in Colombia remains below international targets, and little is known about how health insurance, Venezuelan migration, armed-conflict victimization, and disability shape access at the national level. We analyzed data from the 2025 Colombian National Demographic and Health Survey (ENDS 2025), a nationally representative household survey conducted between May 2024 and January 2025. For cervical screening, we included women aged 25-65 years who had initiated vaginal sexual intercourse and had not undergone hysterectomy (n = 25,067); for mammography, we included women aged 50-69 years (n = 16,750). The outcomes were not being up to date with cervical screening (no cytology, human papillomavirus test, or visual inspection within the past three years) and having no mammogram within the past three years. We estimated weighted prevalences and prevalence ratios (PRs) using Poisson regression, accounting for the complex survey design. Overall, 20.4% (95% CI: 19.1-21.8) of women were not up to date with cervical screening, and 42.4% (95% CI: 39.8-45.0) had no recent mammogram. In adjusted analyses, being uninsured (PR 1.91; 95% CI: 1.61-2.27) and being enrolled in the subsidized insurance scheme (PR 1.27; 1.17-1.37) were associated with not being up to date with cervical screening, as were being born in Venezuela (PR 1.27; 1.09-1.49), having no schooling or only primary education (PR 1.63; 1.47-1.81), and self-identifying as Indigenous (PR 1.24; 1.09-1.41). The gap among migrant women depended on the insurance scheme: it was not observed among women in the contributory scheme (PR 0.94; 0.55-1.59), but it was present among those in the subsidized scheme (PR 1.26; 1.04-1.53) and among uninsured women (PR 1.45; 1.09-1.92). A similar pattern was observed for mammography (uninsured, PR 1.66; 1.43-1.92; born in Venezuela, PR 1.17; 1.02-1.34). Armedconflict victimization and disability were not independently associated with either outcome. Inequalities in cancer screening in Colombia follow the structure of the health insurance system and overlap with migration status, education, and ethnicity. Expanding effective health insurance enrollment among Venezuelan migrant women and strengthening organized screening within the subsidized scheme could reduce these gaps.

</details>

## Psychiatry and neurology

### [Attenuated gait-phase-related spectral dynamics in early Parkinson's disease](https://www.medrxiv.org/content/10.64898/2026.12.12.26370320v1)
*Peskar, M.; Miladinovic, A.; Omejc, N. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.12.26370320 v1 · relevance 0.12

- **In one sentence**: A small cross-sectional EEG study comparing gait-phase-related beta and low-gamma cortical modulation in early Parkinson's disease versus healthy controls during single- and dual-task walking on wide and narrow lanes.
- **In plain words**: People with Parkinson's disease often walk worse when they must also think about something else or when space is tight. This study recorded brain activity with a 128-channel EEG cap while 11 people with early Parkinson's and 13 healthy older adults walked, with and without a mental side task and on wide and narrow lanes. The authors found that the Parkinson's group walked more slowly, spent longer with both feet on the ground, and showed weaker brain-rhythm changes during the swing phase of each step.
- **Why it matters**: It links a measurable cortical signal to the walking problems seen in early Parkinson's, which could eventually help track disease or treatment effects. The sample is very small (11 and 13 people) and the authors themselves say more challenging tasks and further work are needed before cortical gait markers could be used clinically.
- **Background needed**: - Parkinson's disease: a progressive brain disorder affecting movement, including walking.
- Dual-tasking: doing two things at once, such as walking while counting; it typically makes gait worse.
- EEG (electroencephalography): recording electrical activity of the brain through sensors on the scalp; 128 channels means 128 sensors.
- Gait phases: a step has a stance phase (foot on the ground) and a swing phase (foot in the air); double-support is when both feet touch the ground.
- Beta and low-gamma bands: frequency ranges of brain rhythms; "desynchronization" means a drop in their power, here linked to movement.
- Cluster-based permutation statistics: a statistical method for finding patterns across many EEG sensors and time points while controlling for false positives.
- Afferent feedback: sensory signals from the body (such as touch and position) sent back to the brain. · level: research-level

<details><summary>Original abstract</summary>

Gait impairments in Parkinsons disease (PD) become more pronounced when walking is combined with a cognitive task (dual-tasking) or constrained by the environment. However, it is not well understood how the disease, cognitive load, and environmental constraints interact during walking, and how this interaction is reflected in cortical activity. In this cross-sectional study, 11 individuals with PD (61.7 {+/-} 6.5 years; 4 women) and 13 healthy controls (HC; 63.0 {+/-} 6.8 years; 5 women) completed a walking task, manipulating task condition (single-vs. cognitive-motor dual-task) and lane width (wide vs. narrow). A 128-channel mobile electroencephalography (EEG) synchronized with motion capture recorded neural activity, and gait-phase-related spectral modulations were analysed using cluster-based permutation statistics. During dual-task walking, all participants walked more slowly and showed increased stride time, double-support time, and swing-phase variability. Compared to HC, participants with PD walked more slowly, showed longer double-support times, and exhibited reduced gait-phase-related beta and low-gamma desynchronization during the swing phase at central and frontal midline electrodes. Participants subjectively prioritized the cognitive task, consistent with preserved cognitive performance despite gait deterioration. Both PD and dual-tasking promoted a cautious gait pattern. Attenuated cortical modulation in early-stage PD may reflect disrupted timing linked to altered afferent feedback. Future studies should assess more challenging tasks to clarify compensatory strategies and the potential translational value of cortical gait markers.

</details>

### [Motivation, stigma and post-acute psychological outcomes after psychedelics use: insights from the Italian Global Psychedelic Survey 2025](https://www.medrxiv.org/content/10.64898/2026.12.16.26370569v1)
*Lo Jacono, A.; Dal Bianco, B.; Jelmoni, A. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.16.26370569 v1 · relevance 0.11

- **In one sentence**: A cross-sectional survey of 532 Italian psychedelic users examines how reasons for use, the number of reasons, self-rated experience, and perceived stigma relate to self-reported post-acute anxiety and depression, both as yes/no presence and as a composite burden score.
- **In plain words**: Psychedelic drugs such as psilocybin and LSD are being studied as possible treatments, but most evidence comes from clinical trials, not from everyday use. This paper looks at a survey of people in Italy who had used these substances, asking why they took them and whether they felt stigma, and then checks how those factors relate to anxiety and depression that lasted after the drug's acute effects wore off. The authors report that some motivations, such as wanting enhancement, were linked to lower depression, while broader motivations and stigma were linked to more problems.
- **Why it matters**: Real-world reports of lingering psychological difficulties after psychedelic use are relevant to harm reduction and to how risk is assessed outside trials. The findings are associations from a self-selected survey, so they cannot show that motives or stigma cause these outcomes.
- **Background needed**: - Psychedelics: substances like psilocybin and LSD that alter perception and mood; they are being tested as treatments for depression and anxiety.
- Controlled trials vs. naturalistic data: trials use supervised, screened participants; surveys capture everyday use with less control.
- Post-acute: the period after the drug's acute effects have ended.
- Binary outcome vs. burden index: whether a symptom is present (yes/no) versus a combined score of its severity, duration, and interference with daily life.
- Regression models: statistical methods that estimate associations while adjusting for other factors such as age, sex, and experience.
- Cross-sectional survey: data collected at one point in time from self-reports, so it cannot establish cause and effect. · level: research-level

<details><summary>Original abstract</summary>

Rationale: Psychedelic substances show therapeutic promise, but evidence largely comes from controlled trials. Real-world post-acute difficulties, particularly anxiety and depression, remain underexamined in relation to motivations for use and socio-cultural factors such as stigma. Objectives: To examine whether motivations for psychedelic use, motivational breadth, self-rated experience, and perceived stigma are associated with post-acute anxiety and depressive outcomes, assessed both as binary symptom presence and as continuous burden using a composite Total Burden index. Methods: Data came from the Italian subsample of the Global Psychedelic Survey 2025 (N = 532). Post-acute anxiety and depression were assessed as binary outcomes and through a Total Burden index integrating symptom presence, duration, severity, and functional interference. Motivations were modeled compositionally, with recreational use as reference. Regression models adjusted for age, sex, self-rated psychedelic experience, and perceived stigma. Results: Post-acute anxiety was reported by 18.5% of respondents and depression by 37.4%. Enhancement-oriented motivations were associated with lower likelihood and burden of depressive outcomes and lower anxiety burden. Greater motivational breadth was associated with higher likelihood of anxiety and depression presence and increased burden across outcomes. Perceived stigma was positively associated with anxiety and depression presence and with depression burden. Younger age and female sex were associated with depression outcomes but not anxiety. Findings were robust across alternative model specifications. Conclusions: Motivational structure and perceived stigma were associated with post-acute psychological outcomes in this naturalistic Italian sample, supporting intention- and stigma-sensitive approaches to psychedelic risk assessment, harm reduction, and public health policy.

</details>

## Oncology

### [Longitudinal CyTOF Profiling Identifies Immunophenotypic and Phosphoproteomic Changes in Acute Myeloid Leukemia Following Venetoclax plus Azacitidine Therapy](https://www.medrxiv.org/content/10.64898/2026.12.16.26370497v1)
*Vanttinen, I.; Gullaksen, S.-E.; Hellesoy, M. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.16.26370497 v1 · relevance 0.06

- **In one sentence**: Longitudinal single-cell CyTOF profiling of 93 adults with AML treated with venetoclax plus azacitidine in the VenEx trial links pre-treatment pATR and immune-cell levels, and later NF-kB phosphorylation, to response and relapse.
- **In plain words**: Acute myeloid leukemia is a fast-growing blood cancer, and many older patients now receive a two-drug combination, venetoclax and azacitidine, but many still relapse. The researchers measured dozens of proteins inside and on the surface of individual blood cells, at several time points, in 93 patients in a clinical trial. They report that certain signaling markers and immune cell levels before treatment distinguished people who responded from those who did not.
- **Why it matters**: Knowing which markers predict response to this common regimen could eventually help choose or adjust treatment, but the text describes associations in a trial cohort and does not show that these markers would guide care. Its relevance to clinical decisions remains to be tested.
- **Background needed**: - Acute myeloid leukemia (AML): a cancer of the blood-forming cells in the bone marrow, with leukemic "blasts" that crowd out normal cells.
- Azacitidine and venetoclax: drugs given together to older AML patients; venetoclax blocks BCL-2, a protein that helps cancer cells survive.
- Relapse: the cancer returning after a period of remission.
- CyTOF (mass cytometry): a method that tags cells with heavy-metal labels and reads dozens of proteins per cell, including phosphorylated (switched-on) forms of signaling proteins.
- pATR: a phosphorylated, activated form of ATR, a kinase that helps cells repair DNA damage and cope with replication stress.
- NF-kB: a family of signaling proteins involved in immune and inflammatory responses and cell survival.
- Longitudinal: samples taken repeatedly over time from the same patients. · level: research-level

<details><summary>Original abstract</summary>

The combination treatment with BCL-2 inhibitor venetoclax and azacitidine (Ven+Aza) has improved response and survival outcomes for elderly patients with acute myeloid leukemia (AML), yet treatment resistance and relapse affect many patients. Here, we utilized single-cell Cytometry by time-of-flight (CyTOF) with 43 phenotypic and intracellular markers to longitudinally profile 93 adult patients with AML who underwent Ven+Aza treatment in the prospective VenEx trial (clinicaltrials.gov NCT04267081). Phosphorylation levels of Ataxia telangiectasia and Rad3-related (ATR) kinase, a key activator of the DNA damage response and replication stress pathway, discriminated non-responders from responders at pre-treatment. Phosphorylated ATR (pATR) remained consistently elevated in the leukemic blasts of non-responders during the first 15 days of Ven+Aza treatment. By contrast, responders exhibited higher levels of immune cells at pre-treatment, particularly CD4 T cells and CD3 double negative T cells, where an increase in NF-kB phosphorylation (pNF-kB) was associated with durable remission. At relapse, the initially responding patients showed reduced levels of B cells, and increased expression of surface proteins CD14, CD15, and CD56 on AML blasts. Collectively, this study highlights the utility of CyTOF for longitudinal profiling of AML patients in a clinical trial context, revealing insights into the dynamics of malignant and immune cells during Ven+Aza therapy.

</details>

### [Repeated Superselective Intraarterial Bevacizumab Following Blood Brain Barrier Disruption for Recurrent Unifocal High-Grade Glioma: A Phase I/II Trial](https://www.medrxiv.org/content/10.64898/2026.12.17.26370463v1)
*Mejia, S. M.; Keister, E.; Wong, T. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.17.26370463 v1 · relevance 0.05

- **In one sentence**: A phase I/II trial reporting safety and survival for repeated superselective intra-arterial infusions of bevacizumab, given after temporarily opening the blood-brain barrier, in 35 patients with recurrent unifocal high-grade glioma.
- **In plain words**: This study looks at a way of delivering a cancer drug directly into the blood supply of the brain tumor. Doctors first loosen the protective barrier around the brain's blood vessels, then infuse the drug bevacizumab through a catheter threaded into the artery feeding the tumor, and repeat this when the tumor grows back. In 35 patients with returning aggressive brain tumors, the authors report that the repeated treatments were feasible and mostly well tolerated, with median progression-free survival of 2.3 months and median overall survival of 9.7 months.
- **Why it matters**: Brain tumors are hard to reach with drugs because of the blood-brain barrier, so a method that delivers the drug more directly is of interest. The authors say the survival figures are comparable to those of existing bevacizumab-based approaches, but the study is a single uncontrolled cohort, so this does not show the method is better, and they themselves call for a prospective controlled trial.
- **Background needed**: - Recurrent high-grade glioma: an aggressive brain tumor that has come back after earlier treatment.
- Blood-brain barrier: a lining of tight cells around brain blood vessels that limits what drugs can enter brain tissue.
- Bevacizumab: a drug that blocks vascular endothelial growth factor, a signal that tumors use to build new blood vessels.
- Superselective intra-arterial infusion: delivering a drug through a thin catheter into a specific artery supplying the tumor, rather than through the whole body.
- Progression-free survival: time until the tumor grows or the disease worsens. Overall survival: time until death from any cause.
- Phase I/II trial: an early-stage study mainly checking safety and early signs of effect, without a comparison group.
- Kaplan-Meier estimates: standard way of estimating survival percentages over time from patient follow-up data. · level: research-level

<details><summary>Original abstract</summary>

Background: Recurrent high-grade glioma (rHGG) remains difficult to treat because of limited drug delivery and persistent tumor-supporting vascular niches. We investigated the safety and potential efficacy of repeated superselective intra-arterial cerebral infusions (SIACI) of bevacizumab (BV) following blood-brain barrier disruption (BBBD) in patients with rHGG. Methods: The first SIACI BV treatment was designated day 0, with subsequent treatments administered after radiographic progression. Tumor response was assessed radiographically, and progression-free survival (PFS) and overall survival (OS) were estimated using Kaplan-Meier methods. Results: In the cohort of 35 patients, the median PFS was 2.3 months (95% CI, 2.0-3.0), with estimated 1-, 2-, 3-, 4-, 5-, and 6-month PFS rates of 91.4% (95% CI, 75.7-97.2), 68.6% (50.5-81.2), 34.3% (19.3-49.8), 14.3% (5.2-27.7), 11.4% (3.6-24.2), and 8.6% (2.2-20.6), respectively. Median OS was 9.7 months (95% CI, 8.0-11.5), with estimated 6-, 12-, 18-, and 24-month OS rates of 88.3% (95% CI, 71.8-95.4), 32.4% (17.6-48.1), 11.8% (3.7-24.9), and 5.9% (1.1-17.2), respectively. In total, 66 Grade 1, 41 Grade 2, 20 Grade 3, and 2 Grade 4 adverse events were reported. Of these, 9 Grade 1, 2 Grade 2, 8 Grade 3, and 1 Grade 4 events were considered possibly or probably related to the study treatment or procedure. Conclusions: Repeated SIACI BV following BBBD was feasible and generally well tolerated in patients with rHGG. Survival outcomes were comparable to those reported with existing BV-based approaches, supporting further prospective controlled evaluation of repeated SIACI BV delivery.

</details>

## Health informatics and medical AI

### [Effects of claim-level verification on error detection in medical responses generated by large language models](https://www.medrxiv.org/content/10.64898/2026.12.13.26370308v1)
*Yi, H.; Choi, S.; Jo, J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.13.26370308 v1 · relevance 0.11

- **In one sentence**: A paper testing whether checking large language model medical answers one claim at a time, against retrieved PubMed evidence, catches injected errors better than checking whole sentences, and how the strictness of the detection criterion changes the trade-off between missed errors and false alarms.
- **In plain words**: AI chatbots writing medical answers often pack several facts into one sentence, and a single wrong detail, such as a drug dose, can matter even when the rest is correct. The authors built a checker that splits a response into separate claims and tests each one against published medical literature. In their tests, checking claim by claim caught far more of the deliberately inserted errors than checking whole sentences did.</plain>
<parameter name="why">Medical AI outputs are often judged as a whole, so small factual slips can go unnoticed; the paper gives a measured case for choosing how finely to check. The text reports results on a limited set (100 sentences with one injected error each, plus a 229-claim sample), so how well it generalises to real clinical use is not established here.
- **Background needed**: - Large language model (LLM): an AI system that generates text from patterns learned in large amounts of writing.
- Claim: a single, checkable factual statement inside a longer answer.
- Grounding: whether a statement is supported by a given source, here biomedical papers from PubMed, a free database of medical research abstracts.
- Sensitivity / recall: the share of real errors the checker finds.
- Precision: the share of flagged items that are truly problems; a lower value means more false alarms.
- Sentence-level vs claim-level checking: judging a whole sentence at once versus judging each fact in it separately.
- "Insufficiently supported" means the evidence does not clearly back a claim, which is weaker than being contradicted. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) can integrate multiple medical claims into a single response. Even when most claims are supported by biomedical evidence, errors in individual details, such as drug dosage or patient eligibility, may influence treatment decisions. The influence of evaluation granularity on error detection under identical evidence conditions remains unclear. Here we show that claim-level verification improves the detection of errors introduced into medical statements. We developed Claim-Level Grounding Verification (CGV) to decompose medical responses into independently verifiable claims and assess each against evidence retrieved from PubMed. Across 100 sentences containing a single injected error, claim-level verification increased detection sensitivity from 50% to 92%, identifying 88% of the errors missed by sentence-level evaluation. In a separate benchmark, extending the detection criterion to include insufficiently supported and unverified claims increased recall from 0.480 to 0.940 while reducing precision from 1.000 to 0.839. Among 229 evaluable claims generated by three LLMs, 72.9% were supported, 24.5% were insufficiently supported, and 2.6% were contradicted. These findings provide an empirical basis for selecting evaluation units and evidence criteria according to whether the objective is to detect explicit contradictions or identify claims requiring further review.

</details>

### [CueCut: Non-Generative Event-Based Retrieval for Efficient Clinical Information Extraction from Longitudinal Health Records](https://www.medrxiv.org/content/10.64898/2026.12.16.26369860v1)
*Rouhollahi, A.; Homaei, A.; Zancanaro, E. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.16.26369860 v1 · relevance 0.11

- **In one sentence**: A non-generative, event-based retriever (CueCut) that indexes clinical notes as dated structured events was compared with four locally hosted LLMs on 694 predefined questions about 100 CABG patient records, in a single-registry descriptive evaluation.
- **In plain words**: Hospital records are long, messy, and built up over years, so pulling out specific facts from them is hard. This paper tests a method that first turns the notes into a list of dated events and then looks answers up in that list, instead of asking a large language model to read the whole record each time. On 694 fixed questions about 100 heart-bypass patients, the event-based method answered 92.2% correctly with no failed runs, while the language models scored roughly 75–81% under their original settings.
- **Why it matters**: The main appeal is cost and reliability: the authors report about 3.4 seconds per correct answer, which they say is 8.5 to 10.6 times faster than one of the models, and no operational failures. Whether this carries over to other hospitals is untested; the authors themselves call for multicenter validation, and the study is a single registry with an exploratory-only test on a different dataset (MIMIC-IV, where the systems mostly abstained).
- **Background needed**: - EHR (electronic health record): the digital patient chart, including dated notes and structured data.
- LLM (large language model): an AI text system that generates answers by reading input; here compared against a non-generative method that does not write its own answers.
- Retrieval: finding relevant passages in a document collection; BM25 is a standard keyword-ranking method used as a baseline.
- Yield: share of all scheduled questions answered correctly, with failures counted as wrong, so it penalizes systems that do not respond.
- Registry: an organized database of patients with a given condition, here coronary artery bypass grafting (CABG) surgery.
- Descriptive evaluation: reports how systems performed on this data without testing a causal claim or a general rule.
- Abstention: when a system declines to answer rather than guessing. · level: research-level

<details><summary>Original abstract</summary>

Background. Extracting information from longitudinal electronic health records (EHRs) remains challenging. Conventional retrieval relies on fixed-size text chunks, while large language models (LLMs) repeatedly reprocess extensive documentation at substantial cost. We developed CueCut, a non-generative retriever that converts clinical narratives into structured, dated events for repeated retrieval without generative inference. Objective. To evaluate the accuracy, reliability, and computational efficiency of event-based retrieval against LLM-based approaches. Methods. We compared CueCut with four locally hosted LLMs (MedGemma, GPT-OSS, Inkling 2 Mini, Muse Glimmer 30B; two added post hoc) on 694 predefined questions about 100 coronary artery bypass grafting patients. LLMs read whole records (original or relaxed limits) or BM25-retrieved passages. Primary endpoint: yield, the proportion of all scheduled questions answered correctly (failures count as incorrect). References came from structured clinical records, supplemented by physician review of 30 patients (two readers each; 11 of 222 questions with unresolved disagreement excluded). Results. CueCut achieved a yield of 92.2% (89.1-95.1%) without operational failures, versus 75.5-81.4% for the LLMs under original settings. With relaxed limits, CueCut remained higher than MedGemma, GPT-OSS, and Muse Glimmer 30B by 12.1, 4.3, and 6.1 points, but did not differ detectably from Inkling 2 Mini (91.5%; difference 0.7, patient-clustered 95% CI -4.1 to 5.9) or with retrieval (92.4%). CueCut needed 3.4 seconds per correct answer, 8.5 to 10.6 times less than Inkling 2 Mini. Against physician references (210 questions), yield was 91.9% for CueCut and 95.2% for relaxed Inkling 2 Mini. In an exploratory 20-note MIMIC-IV test, the systems mostly abstained. Conclusions. In this single-registry, descriptive evaluation, structured event-level indexing offered a computationally efficient and operationally reliable alternative (no failures on 694 questions) to repeated generative reasoning for predefined clinical information extraction. It is a potential foundation for scalable, local EHR analysis and automated registry construction. Multicenter validation is warranted.

</details>

## Econometrics and applied economics

### [Identification and maximum likelihood estimation of sequential multivariate probit models and their extensions](https://arxiv.org/abs/2612.27537)
*Sofiia Dolgikh, Bogdan Potanin* · `econ.EM` · arXiv:2612.27537v1 · relevance 0.12

- **In one sentence**: The paper develops identification conditions and maximum likelihood estimation theory (existence, strong consistency, asymptotic normality) for sequential multivariate probit models with any number of binary selection equations, extended to endogenous switching, plus growth bounds on derivatives of the multivariate normal log-CDF.
- **In plain words**: The paper studies statistical models where several yes/no decisions happen one after another, and each later decision only occurs if the earlier ones went a certain way. It gives mathematical conditions under which the unknown model parameters can be uniquely recovered from data, and shows that the standard estimation method behaves well as the sample grows. It also extends the results to some more general situations, such as switching between regimes in binary choices.
- **Why it matters**: Sequential probit models are used in applied economics to model choices like sequential decisions and sample selection, so clear identification and estimation guarantees matter for credible empirical work. The text claims that four continuous regressors is the smallest number for which the conditions can hold for an arbitrary number of binary equations, and that no exclusion restrictions are needed; the practical reach of these claims beyond the stated setting is not shown in the text.
- **Background needed**: - Probit model: a regression for yes/no outcomes, where a latent (unseen) normal-distributed index crosses a threshold.
- Multivariate normal distribution and its CDF: the probability that several correlated normal variables all fall below thresholds.
- Identification: whether different parameter values could produce the same data distribution; if not, the parameters are identified.
- Maximum likelihood estimation: choosing parameters that make the observed data most probable.
- Strong consistency: estimates converge to the true values almost surely as sample size grows.
- Fisher information and asymptotic normality: measures of estimator precision and the bell-curve approximation of estimator error in large samples.
- Exclusion restriction: a variable assumed to affect one equation but not another, often used for identification.
- Endogenous switching: when the regime a unit falls into is itself correlated with unobserved factors affecting outcomes. · level: research-level

<details><summary>Original abstract</summary>

We develop identification and maximum likelihood estimation theory for sequential multivariate probit models with an arbitrary number of selection criteria and extend the analysis to more general observation mechanisms. Combining real analyticity of the multivariate normal CDF with limiting-probability arguments, we derive geometric identification conditions on regression coefficients and extend these arguments to directional derivatives of sequential probabilities. The proposed conditions, imposed only at the true parameter vector, ensure global identification without requiring exclusion restrictions, independent variation of all indices or unbounded regressor support. Four is the smallest number of continuous regressors for which these conditions can hold for an arbitrary number of binary equations. Under the identification conditions and standard sampling and compactness assumptions, maximum likelihood estimators exist and are strongly consistent without moment restrictions on the regressors. Finite second moments of the regressors additionally ensure finiteness and positive definiteness of the Fisher information matrix and, under further standard regularity conditions, asymptotic normality. Identification and strong consistency extend to more general observation mechanisms, including endogenous switching in binary equations, through sequential subsystems whose outcomes can be reconstructed from the observed data. Of independent mathematical interest, we establish sharp linear and quadratic growth bounds in the norm of the centered arguments for mixed argument--covariance derivatives and second covariance derivatives of the multivariate normal log-CDF, respectively.

</details>

### [Diagnosing Included Variable Bias from Mismeasured Confounders](https://arxiv.org/abs/2612.27788)
*Yingyao Hu, Matthew Shum* · `econ.EM` · arXiv:2612.27788v1 · relevance 0.08

- **In one sentence**: The paper studies regressions where a binary confounder is observed only through a binary classifier's prediction, showing when including that noisy proxy adds included variable bias, and proposes a validation-free test for whether the proxy error correlates with treatment.
- **In plain words**: Researchers often want to control for a yes/no factor, such as whether a patient has a condition, but must use an automated tool's guess instead of the true answer. This paper asks what happens to a statistical estimate when that guess is used as a control. It finds that adding the imperfect guess is safe only under certain conditions, and that if the guess's errors are tied to the treatment being studied, it can make the bias worse and flip its direction.
- **Why it matters**: Machine-learning classifiers are increasingly used to label variables in social and economic data, so whether to include their predictions as controls matters for causal estimates. The text proposes a test that needs no validation data, which would be useful to applied researchers, though its practical reach beyond the simulated settings is not shown in the summary.
- **Background needed**: - Omitted variable bias: error in a regression estimate when a relevant factor (a confounder) is left out.
- Included variable bias: a different error that can arise when a variable that is itself affected by treatment or error is added as a control.
- Proxy: an observable stand-in for an unobserved variable, here a classifier's prediction.
- Binary treatment and binary confounder: yes/no variables.
- Classifier error rates: how often the prediction is wrong, possibly differing by true class.
- Eigendecomposition: a linear algebra method for splitting a matrix into characteristic directions; used here to recover error rates within treatment groups.
- Size and power: how often a test wrongly rejects when true, and how often it correctly rejects when false. · level: research-level

<details><summary>Original abstract</summary>

We study regressions with a binary confounder proxied by a binary classifier prediction. Omitting the proxy leaves omitted variable bias; including it can introduce included variable bias. If the proxy error is uncorrelated with treatment and the proxy is informative, inclusion does not increase bias or change its sign. If the error is correlated with treatment, inclusion bias can have the opposite sign and be larger. We propose a test of this correlation that requires no validation data. With binary treatment and three proxies, eigendecomposition within treatment cells identifies error rates. Simulations show good size and power.

</details>

## Economic theory

### [On extensive measurement in social choice](https://arxiv.org/abs/2612.27903)
*Ryoga Doi, Noriaki Okamoto* · `econ.TH` · arXiv:2612.27903v1 · relevance 0.16

- **In one sentence**: A revisit of three results of Nebel (2024) on social choice under extensive measurement, showing that some axioms are redundant, that an anonymity impossibility holds under weaker assumptions, and that Nebel's utilitarian characterization needs correcting (it yields positively weighted utilitarianism, with a pairwise anonymity fix restoring classical utilitarianism).
- **In plain words**: This paper looks at how a group should rank outcomes when each person's wellbeing can be measured on a meaningful scale, and when the group itself can change in size. It re-examines three claims from an earlier paper by Nebel and checks their logic. The authors find that one of the earlier paper's main conclusions is not quite right as stated, and they propose a corrected version.
- **Why it matters**: Using the same kind of rule to combine individual wellbeing into a group ranking is central to welfare economics and to debates about fair decision-making. The paper matters mainly to specialists because it corrects a published characterization of utilitarianism, and the correction shows exactly which extra condition is needed.
- **Background needed**: - Social choice theory: studying how individual preferences or wellbeing are aggregated into a collective ranking.
- Arrow's independence of irrelevant alternatives (IIA): the idea that a group ranking of two options should depend only on individuals' views of those two options.
- Utilitarianism: judging outcomes by the sum (or weighted sum) of individual wellbeing; classical utilitarianism uses equal weights.
- Axioms and characterization: a set of reasonable requirements that together pin down one specific rule; showing a rule is "redundant" means one requirement is implied by the others.
- Anonymity and Pareto principles: anonymity means swapping people's identities does not change the ranking; Weak Pareto means if everyone gains, the group ranking improves.
- Variable population: the set of people can differ between outcomes, which complicates comparisons. · level: research-level

<details><summary>Original abstract</summary>

We revisit three of Nebel's (2024) results on social choice under extensive measurement. First, we show that, on the Extensive Domain, Ratio IIA and Monotonicity of the social ordering imply Arrow's IIA. This reduction gives an alternative proof of Nebel's Theorem 3, the strong-dictatorship characterization, which does not pass through welfarism. Second, we strengthen Nebel's Theorem 2, the anonymity impossibility. For every population size of at least two, Anonymity and Ratio IIA are incompatible with Weak Pareto alone, without Pareto Indifference. Third, in his main result, Nebel (2024, Theorem 5) claims that Weak Pareto, Extensive Social Preference, Interpersonal Ratio IIA, and Fixed-Population Anonymity jointly characterize classical utilitarianism in the variable-population model. We show, however, that Fixed-Population Anonymity is redundant because it follows from Interpersonal Ratio IIA alone. Furthermore, the four axioms characterize positively weighted utilitarianism. Hence, every positively weighted utilitarian rule with unequal weights provides a counterexample to Theorem 5. We then restore the characterization of classical utilitarianism by replacing Fixed-Population Anonymity with a pairwise anonymity condition.

</details>

### [Extensive social choice without Pareto](https://arxiv.org/abs/2612.27902)
*Ryoga Doi, Noriaki Okamoto* · `econ.TH` · arXiv:2612.27902v1 · relevance 0.15

- **In one sentence**: This paper characterizes social welfare functions under Nebel's (2024) extensive-measurement framework, dropping Pareto and non-imposition, using a weakened independence condition (Ratio IIA) together with Extensive Social Preference, in both fixed- and variable-population settings.
- **In plain words**: This is a theory paper about how a group should turn many individuals' preferences into one group ranking, a classic problem in social choice. Nebel's earlier work lets the group compare options by looking at how individuals rank combinations of those options, not just single options. The authors show that, under a weaker fairness rule, the only rules that work are a small set of extreme types: ones that always pick the same outcome, ones that follow one person (or that follow one person in reverse), and, in the variable-population case, a signed weighted utilitarian rule.
- **Why it matters**: It sharpens the picture of what is possible when Arrow's independence condition is relaxed, showing that dropping Pareto and non-imposition still leaves a tightly restricted class of rules. The text does not say how this connects to applied policy or other fields, so its wider relevance is unclear.
- **Background needed**: - Social welfare function: a rule that maps individuals' rankings of alternatives to one group ranking.
- Arrow's impossibility theorem: a classic result that no such rule meets a few mild fairness conditions when there are three or more options.
- Independence of irrelevant alternatives (IIA): the group's ranking of two options should depend only on how individuals rank those two options.
- Pareto principle: if everyone prefers x to y, the group should too. The paper drops this.
- Imposed rule: a rule that ignores individual preferences and always gives the same group ranking.
- Dictatorship: the group ranking always follows one individual; "inverse" dictatorship means it follows that person's reversed ranking.
- Extensive measurement: comparing options via concatenations (repeated combinations) of them, which Nebel uses to weaken IIA.
- Utilitarian rule: the group ranks outcomes by a weighted sum of individuals' utilities; "signed" allows negative weights. · level: research-level

<details><summary>Original abstract</summary>

We study social welfare functions in the extensive-measurement models of Nebel (2024) without Pareto or non-imposition. Nebel weakens Arrow's independence of irrelevant alternatives (IIA) by allowing society to consider how individuals rank all finite concatenations of the two alternatives being compared. He calls this weaker condition Ratio IIA. In the fixed-population model, we show that a social welfare function satisfies Ratio IIA and Extensive Social Preference if and only if it is imposed, strongly dictatorial, or strongly inversely dictatorial. In particular, we show that if society strictly prefers one alternative to another at every profile, then the entire social ordering is independent of the profile. Finally, we extend our characterization to Nebel's variable-population model with interpersonal comparisons. We show that a generalized social welfare function satisfies Interpersonal Ratio IIA and Extensive Social Preference if and only if it is imposed or signed weighted utilitarian.

</details>

## Game theory and algorithmic economics

### [Balanced Fair Division](https://arxiv.org/abs/2612.29275)
*Benjamin Cookson, Jakob de Raaij, Max Dupr\'e la Tour et al.* · `cs.GT` · arXiv:2612.29275v1 · relevance 0.16

- **In one sentence**: The paper studies balanced fair division of indivisible items under arbitrary combinatorial valuations, proving existence of balanced EF[1,1] allocations for identical valuations and for prime-power numbers of agents, and analyzing balanced swap-envy-freeness with sharp thresholds by bundle size.
- **In plain words**: The paper looks at how to split a set of indivisible objects among several people so that everyone gets nearly the same number of items and nobody feels envious after a small adjustment. The authors prove that such a split always exists when everyone values bundles identically, and when the number of people is a prime power, for arbitrary different tastes. For cases where items divide evenly among people, they show a stronger fairness version can fail, and they identify exact thresholds for when it is guaranteed.
- **Why it matters**: The general question of whether a balanced EF[1,1] allocation always exists for arbitrary heterogeneous valuations is described in the text as a major open problem, so partial results matter for it. The text does not indicate applications beyond fair division itself, so I cannot say more about wider connections.
- **Background needed**: - Fair division: allocating goods or chores (tasks) among agents with their own preferences.
- Indivisible items: objects that cannot be cut, so exact equal splits are often impossible.
- Valuation over bundles: each agent scores every possible set of items, not just single items, so the scores can interact (combinatorial).
- Envy-freeness: no agent prefers another's bundle to their own.
- EF1 / EF[1,1]: envy can be removed by dropping at most one item (EF[1,1] allows one item removed from the envied bundle and one from the envious bundle, to handle mixed goods and chores).
- Balanced: any two agents' item counts differ by at most one.
- Swap-envy-free: envy can be removed by swapping one item between two bundles.
- Prime-power: a number of the form p^k for a prime p (e.g., 2, 3, 4, 5, 7, 8, 9). · level: research-level

<details><summary>Original abstract</summary>

We study balanced allocations of indivisible items among agents with arbitrary valuations over bundles. An allocation is balanced if the numbers of items received by any two agents differ by at most one. It is envy-free up to one good and one chore (EF[1,1]) if envy between any two agents can be eliminated by removing at most one item from the envied agent's bundle and at most one from the envious agent's bundle. For monotone valuations (pure goods or pure chores), this is the usual envy-freeness up to one item (EF1) as only one bundle needs to be modified. A major open question in fair division is whether a balanced EF[1,1] allocation always exists for any number of agents with arbitrary heterogeneous combinatorial valuations. We prove that it always exists for any number of agents with arbitrary identical valuations and for a prime-power number of agents with arbitrary heterogeneous valuations. For the case when the number of items is a multiple of the number of agents, another compelling fairness notion is swap-envy-freeness: envy between any two agents can be eliminated by exchanging one item between their bundles. We show that balanced swap-envy-free allocations need not exist for arbitrary valuations. For each common bundle size, we determine the sharp swap threshold that guarantees existence for every number of agents.

</details>

### [Beyond Maximum Entropy in Stationary Online Matching](https://arxiv.org/abs/2612.28287)
*Hao Ru, Haofan Cao, Dikai Zhang et al.* · `cs.GT` · arXiv:2612.28287v1 · relevance 0.06

- **In one sentence**: The paper gives a stationary online matching algorithm for general graphs with a 0.3718 acceptance guarantee, proves a conjectured 0.3660 bound for the maximum-entropy method on general graphs, and shows that no stationary algorithm can beat 0.3742 even on simple graphs.
- **In plain words**: The paper studies how to pair up items that arrive over time, where each possible pair is only sometimes available and the pairing rule must not depend on the order in which items show up. The authors build a randomized rule that accepts each available pair with probability at least about 0.37 of the time, and they prove a conjectured guarantee for a simpler method. They also show a ceiling: no rule of this kind can guarantee more than about 0.3742 on simple graphs.</plain>
<parameter name="why">Online matching under random arrivals underlies problems such as assigning riders, ads, or donors to resources as they appear, so guarantees of this kind bear on real allocation systems. The text does not discuss applications, so the practical reach is unclear from it alone.</why>
<parameter name="background">- Graph and matching: vertices are nodes, edges are possible pairings, and a matching is a set of edges that share no vertex.
- Online matching: edges appear one at a time, and each must be accepted or rejected on arrival.
- Stationary algorithm: its random choice of matching has the same distribution regardless of arrival order.
- Activation probability: the chance an edge is available at all; these sum to at most one at each vertex.
- Approximation ratio: the guaranteed fraction of the best achievable outcome (here, the chance an active edge is accepted).
- Maximum entropy: choosing the most spread-out probability distribution consistent with given constraints.
- Bipartite vs. general graph: bipartite graphs split vertices into two sides with edges only across; general graphs have no such split and are harder.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

A stationary online matching algorithm produces the same distribution over matchings in every arrival order. Edges are active independently, with activation probabilities summing to at most one at each vertex. We give the first known stationary algorithm for general graphs that accepts each edge with probability at least 0.3718 given that it is active. On bipartite graphs, maximizing entropy with edge marginals proportional to activation probabilities is optimal. We prove the conjecture of Aminian, Niazadeh, and Nuti that this method guarantees $(\sqrt{3}-1)/2\approx0.3660$ on general graphs. The key is a sharp lower bound on the probability that two vertices are both free. Each matching has probability proportional to the product of its edge weights. A four-cycle with rarely active diagonals shows that no reweighting can do better. Our algorithm randomly chooses between two such distributions before the first arrival. On the four-cycle, one favors the sides and the other the diagonals. In general, the first targets a higher acceptance rate on every edge. We show that competition for common neighbors limits the shortfalls, so the second can cover them all. The algorithm runs in expected polynomial time for rational inputs. Even on simple graphs, no stationary algorithm can guarantee 0.3742.

</details>

## Mathematical finance

### [Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators](https://arxiv.org/abs/2612.28139)
*Liexin Cheng, Xue Cheng, Shuaiqiang Liu* · `q-fin.CP` · arXiv:2612.28139v1 · relevance 0.11

- **In one sentence**: The paper calibrates local rough (lifted Heston-based) stochastic volatility models to European option prices by casting the problem as a semimartingale optimal transport problem, solving its dual HJB equation with a physics-informed DeepONet, and reusing the learned operator for fast repricing.
- **In plain words**: Traders price options using models of how an asset's volatility (how much its price jumps around) changes over time. This paper tries to tune such a model so that it reproduces observed option prices, and to do it quickly each time prices change. The authors train a neural network offline to learn the solutions of the underlying equations, then use it to produce new model prices as quotes move, and test it on prices generated by models of known form.
- **Why it matters**: Recalibrating pricing models many times a day is a practical bottleneck in derivatives markets, so a method that makes repeated calibration fast is of interest to quantitative finance. The text reports good agreement only on model-generated quotes and simulations across some parameter regimes; it does not show performance on real market data, so its practical value remains unverified.
- **Background needed**: - Option: a contract whose payoff depends on a future asset price; its market price is the "quote".
- Stochastic volatility model: a model where the volatility itself is random and evolves over time.
- Rough volatility: a model in which volatility is much less smooth than standard models, which some studies find fits market data better.
- Local stochastic volatility: a model that combines a random-volatility component with a price-dependent component so it can match the whole price surface exactly.
- Calibration: adjusting model parameters so model prices match observed option prices.
- Optimal transport: a way of finding the cheapest way to reshape one distribution into another, here used with option prices as constraints.
- Hamilton-Jacobi-Bellman (HJB) equation: a partial differential equation that characterizes optimal control problems.
- Neural operator (DeepONet): a neural network that learns a mapping from input functions or parameters to solutions of a differential equation, so one trained network can answer many cases.
- Physics-informed: the network is trained to respect the governing equation, not just fit data. · level: research-level

<details><summary>Original abstract</summary>

We develop a method for repeatedly calibrating local stochastic volatility models to European option prices using rough Heston as a reference model. A finite-factor Markovian approximation of the rough variance dynamics leads to a semimartingale optimal transport problem with option prices as equality constraints and deviations from the reference characteristics as a cost. We derive the dual Hamilton-Jacobi-Bellman equation and an explicit feedback formula for the optimal spot variance. A physics-informed DeepONet learns the family of dual solutions offline. Differentiating the learned operator with respect to the dual variables gives a pricing map that can be reused as quotes change. We test the method on model-generated quotes for local Heston and three- and five-factor local lifted Heston models. Independent simulations of the recovered models indicate good agreement with target option prices across a range of parameter regimes.

</details>

### [Option Pricing under P\'olya Urn Type Processes](https://arxiv.org/abs/2612.28464)
*Jir\^o Akahori, Yu Chiba, Y\^uki Semba et al.* · `q-fin.PR` · arXiv:2612.28464v1 · relevance 0.10

- **In one sentence**: A state-dependent binomial option-pricing model whose risk-neutral transition probabilities follow a generalized Pólya urn scheme, shown via Hausdorff's moment problem to yield closed-form prices and, in the continuous limit, a generalized Black-Scholes formula with two mixing measures.
- **In plain words**: This paper studies how to price stock options when the market's underlying drift is unknown and is learned over time from observed price moves. The authors model the stock on a tree of up and down moves whose probabilities change as evidence accumulates, in the style of a Pólya urn (a ball-drawing process where each draw changes the odds). They report that this setup gives closed-form prices, and that in the continuous-time limit it becomes a generalized Black-Scholes formula built from two probability distributions.
- **Why it matters**: The text claims the framework nests Rubinstein's implied binomial trees and Takaoka's Black-Scholes generalization and can approximate any implied volatility smile at one maturity, which bears on how option models fit market prices. Whether it improves practical pricing or hedging is not shown in the text, and I am not certain how it compares with existing volatility-smile models.
- **Background needed**: - Binomial tree model: the stock moves up or down by set factors at each step; option prices come from averaging over paths.
- Risk-neutral probability: the artificial up-move probability that makes discounted prices fair under no-arbitrage.
- Black-Scholes formula: the standard closed-form option price in continuous time.
- Implied volatility smile: the pattern where options at different strikes imply different volatilities.
- Pólya urn: a random process where drawing a ball adds another of the same colour, so probabilities update with evidence.
- Bayesian predictive probability: the forecast probability of the next outcome given past data and a prior.
- Hausdorff moment problem: when a sequence of numbers can be the moments of a probability distribution on [0,1].
- de Finetti mixture: a sequence that is exchangeable, i.e. a mixture of independent draws from an unknown parameter.
- Local volatility model: volatility depends on the stock price and time. · level: research-level

<details><summary>Original abstract</summary>

We study a state-dependent binomial model that internalizes parameter uncertainty and Bayesian learning, assuming risk-neutral transition probabilities of the stock price follow a generalized P\'olya urn scheme. Reducing the recombination and exchangeability conditions to Hausdorff's moment problem, we prove these hold if and only if the risk-neutral probabilities and up-factors are ratios of moments of two probability measures on $[0,1]$. Consequently, transition probabilities coincide with Bayesian predictive probabilities, and the normalized stock price is the likelihood ratio between two de Finetti mixtures. This structure yields closed-form pricing, separates prices of path-dependent claims into a model-free lattice-path count and moments of the mixing measures, and characterizes the trees as Rubinstein's implied binomial trees consistent across all maturities. In the continuous-time scaling limit, the latent variable of the urn becomes an unobservable drift of the driving Brownian motion, and European option prices converge to a generalized Black-Scholes formula involving two mixing measures. The limiting model is a complete local volatility model where volatility is the difference between posterior means of the unknown drift under two priors, the market price of risk is the difference under physical and risk-neutral priors, and the stock price is the risk-neutral expectation of an unobservable fundamental value. By Widder's theorem, this class is characterized via positive space-time harmonic functions, approximating any implied volatility smile at a single maturity, and containing Takaoka's Black-Scholes generalization as a special case. Finally, functional convergence in the Skorokhod space ensures the convergence of path-dependent option prices like Asian and barrier claims.

</details>

## Financial markets

### [Beyond Numerical Accuracy: Assessing the Temporal Resolution of LLM Recall in Government Bond Yields](https://arxiv.org/abs/2612.27852)
*Yuki Oda, Kiyoshi Izumi* · `cs.CL` · arXiv:2612.27852v1 · relevance 0.06

- **In one sentence**: The paper proposes the Resolution-Calibrated Recall Test (RCRT), which checks whether an LLM's recalled daily government bond yields track real day-to-day movements beyond what weekly, monthly, or annual reconstructions explain, rather than relying on numerical error alone.
- **In plain words**: Large language models are often used to test trading or forecasting strategies on past market data, but the model may have already seen the outcomes during training, which biases the results. This paper asks whether a model's recall of past bond yields is genuinely day-to-day or just a smooth guess that fits between weekly values. For ten-year yields from four countries and eight models, one model had the same small average error on U.S. and Japanese yields but tracked short-term U.S. movements much more closely than Japanese ones.
- **Why it matters**: The result suggests that a low error score can hide whether a model really knows fine-grained market history, which matters for anyone backtesting daily strategies with AI tools. The text reports replication on disjoint dates for two closed models only, so the wider reach of the finding is not established.
- **Background needed**: - Look-ahead bias: using information in a test that would not have been available at the time, which inflates backtest results.
- Recall probe: asking a model for past values and comparing its answers to real data.
- Basis point (bp): one hundredth of a percentage point, used for bond yields.
- Block bootstrap: a resampling method that handles data where nearby observations are correlated, used here to get confidence intervals.
- Regression slope: how strongly the model's answer changes move with the true changes; a slope near 1 means close tracking, near 0 means no tracking.
- Closed vs. open-weight models: closed models are proprietary and accessed through an interface; open-weight models have publicly released parameters. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) used for forecasting and backtesting on historical financial data may already contain the outcomes, creating look-ahead bias. Recall probes assess this risk by querying a model for past values and scoring numerical error. For slowly moving series, however, a small error does not show that the answers track short-term movements, because interpolation between weekly values is already accurate. We propose the Resolution-Calibrated Recall Test (RCRT). From a single set of daily answers, RCRT removes the variation explained by specified annual, monthly, or weekly reconstructions from both the answers and the reference series, then estimates the regression slope of the answer residuals on the reference residuals with a block-bootstrap interval. We apply RCRT to ten-year government bond yields from four countries across eight models. Claude Opus 4.5 achieves the same median absolute error on U.S. and Japanese yields (1.0 bp), yet its residual slope beyond weekly reconstructions is 0.65 [0.46, 0.80] for the United States versus -0.03 [-0.11, 0.05] for Japan. For each of the three closed models, this slope is largest for U.S. yields, even relative to German and French yields with comparable variation beyond weekly reconstructions. The five open-weight models reach only coarser tiers or show no detection, and the U.S.-Japan contrast replicates on disjoint dates for the two closed models tested. Numerical accuracy alone can therefore conceal how finely a model's answers track a series; backtests relying on daily movements should test recall at that scale separately for each series and model.

</details>

### [Currency Arbitrage Optimization using Quantum Annealing, QAOA and Constraint Mapping](https://arxiv.org/abs/2502.15742)
*Sangram Deshpande, Elin Ranjan Das, Frank Mueller* · `q-fin.CP` · arXiv:2502.15742v1 · relevance 0.05

- **In one sentence**: The paper applies quantum annealing (D-Wave, via an NchooseK formulation in Ocean) and gate-based QAOA (Qiskit 1.2, simulated on AerSimulator) to the currency arbitrage problem of finding profitable exchange-rate cycles in a directed graph.
- **In plain words**: Currency arbitrage means trading through a chain of currency exchanges to end up with more money than you started with, when exchange rates briefly disagree. This paper frames finding such profitable chains as a search problem and tries to solve it with two kinds of quantum computing methods. The text describes simulations and a comparison of the quantum approaches, but it does not report specific results in the summary provided.
- **Why it matters**: It is a concrete test of whether near-term quantum methods can handle a real financial search problem, and the abstract openly mentions both benefits and current limitations. Its practical significance is uncertain from the text alone, since the abstract gives no quantitative findings.
- **Background needed**: - Arbitrage: profiting from price differences for the same thing in different markets, with little risk.
- Directed graph: a map of nodes (currencies) joined by one-way arrows (exchanges), with weights as rates.
- Combinatorial optimization: choosing the best option from a huge number of discrete combinations.
- Quantum annealing: a quantum method that searches for the lowest-cost solution of a problem, run on specialized hardware (D-Wave).
- Gate-based quantum computing: the general-purpose quantum model; QAOA is a hybrid algorithm for it that tunes parameters over repeated runs.
- Simulation: running the quantum circuit on a classical computer rather than real quantum hardware.
- NchooseK: a constraint-based way of writing problems so they can be mapped to annealers. · level: intermediate

<details><summary>Original abstract</summary>

Currency arbitrage capitalizes on price discrepancies in currency exchange rates between markets to produce profits with minimal risk. By employing a combinatorial optimization problem, one can ascertain optimal paths within directed graphs, thereby facilitating the efficient identification of profitable trading routes. This research investigates the methodologies of quantum annealing and gate-based quantum computing in relation to the currency arbitrage problem. In this study, we implement the Quantum Approximate Optimization Algorithm (QAOA) utilizing Qiskit version 1.2. In order to optimize the parameters of QAOA, we perform simulations utilizing the AerSimulator and carry out experiments in simulation. Furthermore, we present an NchooseK-based methodology utilizing D-Wave's Ocean suite. This methodology enables a comparison of the effectiveness of quantum techniques in identifying optimal arbitrage paths. The results of our study enhance the existing literature on the application of quantum computing in financial optimization challenges, emphasizing both the prospective benefits and the present limitations of these developing technologies in real-world scenarios.

</details>

## Signal processing

### [From Maxwell to Digital Twins: A Physics-Based Framework for Future AI-Native Wireless Communications](https://arxiv.org/abs/2612.27267)
*Qi Qu, Qiang Liu, Kengmin Lin et al.* · `eess.SP` · arXiv:2612.27267v1 · relevance 0.16

- **In one sentence**: The paper proposes a neural approach to building wireless digital twins by learning scene geometry, material properties, and propagation behavior, with the learning guided by the PDE structure of Maxwell's equations.
- **In plain words**: Wireless digital twins are computer replicas of a real place that predict how radio signals will travel through it. This paper argues that a good replica must capture the physical makeup of a scene (its shapes, materials, and how waves bounce or pass through), and it describes a neural network method that learns this physics from measured data. The text reports high-quality reconstruction and reasonable performance in changed environments, but it gives few specifics in the excerpt provided.
- **Why it matters**: Better radio digital twins could help future wireless networks plan coverage and adapt to surroundings without costly field surveys. The main claim is that embedding physical laws in a learning model can keep it data-driven while improving how it generalizes; the excerpt does not show the size of the gains or how it compares with existing methods, so the strength of this claim is hard to judge from this text alone.
- **Background needed**: - Maxwell's equations: the classical laws describing electromagnetic waves, including radio.
- PDE (partial differential equation): an equation relating how a quantity changes across space and time; Maxwell's equations are of this type.
- Digital twin: a virtual model that mirrors a real system and is kept consistent with it.
- Propagation: how a signal travels, reflects, scatters, or is blocked by objects.
- Physics-informed learning: training a neural network so that its outputs respect known physical laws, not just fit data.
- Generalization: a model's ability to perform well on conditions it did not see during training. · level: research-level

<details><summary>Original abstract</summary>

Wireless digital twins are emerging as a critical technology for next-generation communications. Constructing these twins is challenging because it requires modeling not only environmental geometry, but also complex electromagnetic (EM) properties and interactions. Rooted in classical EM theory, our study shows that accurate wireless digital twin construction depends on properly representing and learning essential intrinsic scene parameters - geometry, material properties, and propagation mechanisms - embedded in the PDE structure of Maxwell's equations. We propose a neural methodology that leverages deep learning to learn the underlying physics directly from data, achieving high-quality reconstruction and robust generalization across changing environments. Most importantly, we demonstrate that neural models can be guided by physical laws while remaining data-driven, revealing a strong and actionable connection between physics and AI for future AI-native wireless communications that more faithfully sense, understand, and interact with the physical world.

</details>

### [Spatially Generalizable 3D Human Pose Estimation Using Distributed Streamlined mmWave Radars](https://arxiv.org/abs/2612.28641)
*Qian Li, Lihao Wang, Bo Liang et al.* · `cs.CV` · arXiv:2612.28641v1 · relevance 0.16

- **In one sentence**: A synchronized multi-radar and multi-camera rig (mmSpaceRig), a 619K-frame benchmark (mmSpace), and a geometry-aware multi-view fusion method (mmGeoFuse) for 3D human pose estimation from low-cost 1T3R mmWave radar point clouds, evaluated on unseen positions, orientations, and radar layouts.
- **In plain words**: This paper looks at tracking the 3D body pose of a person using millimeter-wave radar, a kind of radio sensing that works in the dark and does not capture images of faces. The authors built a setup with several cheap radars and cameras, recorded a large set of synchronized data, and designed a method that combines the radars' views using their known physical positions. They report that six cheap radars beat a single more expensive radar baseline on people standing in positions and orientations not seen during training.
- **Why it matters**: Radar pose sensing that works across different room layouts and person placements, using cheap hardware, could matter for privacy-friendly monitoring such as elder care or smart buildings. The text reports only its own benchmark results, so how well these gains carry over to other settings is not yet shown.
- **Background needed**: - mmWave radar: short-wavelength radio sensor that detects objects and motion; output is a sparse set of 3D points (a point cloud).
- 3D human pose estimation: predicting the positions of body joints (such as pelvis, knees, elbows) in 3D space.
- MPJPE (mean per-joint position error): the average distance between predicted and true joint positions, in millimeters; lower is better.
- 1T3R / 3T4R: radar antenna counts (transmit × receive); more antennas usually give finer angular detail and cost more.
- Multi-view fusion: combining measurements from sensors placed at different angles, using their known geometry to merge them.
- Spatial generalization: how well a system works on positions, orientations, or setups it was not trained on. · level: research-level

<details><summary>Original abstract</summary>

Millimeter-wave (mmWave) radar offers privacy advantages and robustness to lighting variations for 3D human pose estimation. However, limited spatial generalization and the cost of high-resolution radar hardware hinder its widespread application. To address these challenges, we introduce mmSpaceRig, a synchronized capture system comprising six low-cost 1T3R radars, one 3T4R radar, and five cameras. Using this system, we construct mmSpace, a benchmark containing 619K temporally aligned frames across six human positions, six orientations, and four radar layouts. We further propose mmGeoFuse, a geometry-aware multi-view framework for 3D human pose estimation from 1T3R radar point clouds. Specifically, mmGeoFuse estimates pelvis locations and body poses in each radar's local coordinate system, aligns per-view predictions using known sensor geometry, and refines bone orientations using complementary views and temporal information. Compared with the best-performing 3T4R radar baseline, our six-1T3R configuration reduces absolute MPJPE by 87.6% on unseen positions and 47.7% on unseen orientations. Ablation studies identify explicit geometric fusion as a key contributor to generalization across unseen radar layouts. Moreover, a configuration using only four 1T3R radars matches or outperforms the 3T4R baseline on the evaluated position and orientation tests.

</details>

## Audio and speech

### [Audio-NSP: Data-Centric Semi-Autoregressive Generation for Large Audio-Language Models](https://arxiv.org/abs/2612.28142)
*Liang Cao, Xize Cheng, Dongjie Fu et al.* · `cs.SD` · arXiv:2612.28142v1 · relevance 0.08

- **In one sentence**: Audio-NSP fine-tunes a pre-trained large audio-language model with restructured training sequences and blockwise attention so it predicts several audio/text tokens per step, plus a modality-aware dynamic truncation rule that uses different acceptance thresholds for text and audio.
- **In plain words**: Large audio-language models that listen to speech or sound and produce output are slow, because they generate their answer one small piece at a time. This paper tries to make them produce several pieces at once, by changing only the training data and fine-tuning rather than the model's design. The authors report that audio is harder than text to speed up in this way, so they use looser acceptance rules for audio pieces and stricter ones for text, and report speedups of up to 3.42x with better output quality than a multi-token prediction baseline.
- **Why it matters**: Decoding latency is a practical limit for voice assistants and real-time audio tools, so a way to speed it up without changing the architecture could matter. The text gives only the abstract-level claims, so the size of the gain and how it holds across tasks are not yet clear.
- **Background needed**: - Autoregressive decoding: the model generates output one token (a small unit of text or audio code) at a time, each depending on the previous ones.
- Multi-token prediction: training a model to guess several upcoming tokens at once, so decoding can go faster.
- Semi-autoregressive generation: a middle ground that emits blocks of tokens in parallel while still ordering blocks.
- Blockwise attention: a masking pattern that controls which tokens can see which others, letting a block be predicted together.
- Supervised fine-tuning: further training a pre-trained model on labeled examples.
- Entropy gap: audio tokens are far less predictable than text tokens, so guessing several at once is less reliable.
- Dynamic truncation: stopping a parallel block early when confidence falls below a threshold. · level: research-level

<details><summary>Original abstract</summary>

Large Audio-Language Models (LALMs) suffer from high latency due to the autoregressive decoding of long audio sequences. We propose Audio-NSP (Next Sequence Prediction), a framework that activates semi-autoregressive parallel generation in pre-trained LALMs solely through data-centric Supervised Fine-Tuning. By restructuring training sequences with blockwise attention, Audio-NSP enables simultaneous multi-token prediction without architectural modifications. Crucially, applying this to audio reveals a decoding dilemma caused by the entropy gap between deterministic text and highly variable audio tokens. To resolve this, we introduce a modality-aware dynamic truncation strategy. It applies strict thresholds for text and lenient thresholds for audio, preventing degeneration into single-step decoding while preserving fidelity. Experiments show Audio-NSP achieves speedups of up to 3.42x while significantly outperforming Multi-Token Prediction baselines in quality preservation.

</details>

### [Improving Model Expressivity and Speaker Matching in Low-Latency Voice Conversion](https://arxiv.org/abs/2612.28111)
*Anders R. Bargum, Simon Lajboschitz, Stefania Serafin et al.* · `cs.SD` · arXiv:2612.28111v1 · relevance 0.06

- **In one sentence**: A low-latency, causal real-time voice conversion framework that adds prosody via an excitation signal, fuses supplementary information into global speaker embeddings, and uses encoder-specific information perturbation to improve zero-shot speaker similarity.
- **In plain words**: This paper is about making a voice-changing system sound more like a target speaker while it runs in real time, so there is only a very short delay. The authors say existing fast systems often fail to match the target voice closely, especially for speakers the system has never been trained on. They add extra pitch-related information to the model, combine additional speaker details with the usual speaker summary, and deliberately scramble some inputs during training so the parts of the model separate speaker identity from speech content more cleanly. The text reports improved speaker-matching scores over current real-time baselines.
- **Why it matters**: Real-time voice conversion matters for live calls, accessibility, and entertainment, where delay and speaker resemblance both count. The text does not give the size of the gains or the comparison details, so the practical significance is unclear from this abstract alone.
- **Background needed**: - Voice conversion: changing a recording so it sounds like a different speaker while keeping the words and intonation.
- Zero-shot: the system must handle a new target speaker it was not trained on, using only a short sample of their voice.
- Latency and causal inference: the system can use only past and current audio, not future audio, so output arrives with minimal delay.
- Speaker embedding: a compact numerical summary of a voice's identity.
- Prosody: the rhythm, stress and pitch of speech; an excitation signal is the sound source waveform (for example, the pitch pulses from the vocal folds) that a model can feed in explicitly.
- Disentanglement: separating speaker identity from linguistic content so each can be controlled independently.
- Information perturbation: deliberately degrading an input during training so the model cannot rely on leaked information. · level: research-level

<details><summary>Original abstract</summary>

Real-time voice conversion systems struggle to achieve high speaker similarity in zero-shot scenarios, especially under lightweight computational constraints. This challenge stems from a lack of model expressivity and the difficulty of capturing comprehensive speaker-relevant information within the strict la- tency requirements. We propose a real-time voice conversion framework that addresses this limitation by adding lost prosody explicitly through an excitation signal and by fusing comple- mentary information into the conventional global speaker em- beddings. To ensure robust feature disentanglement, we fur- thermore employ an encoder-specific information perturbation strategy during training. Our approach maintains causal infer- ence requirements and preserves prosodic and linguistic con- tent while operating under low-latency constraints. Experimen- tal evaluations demonstrate improvements in speaker-matching metrics over state-of-the-art real-time baselines.

</details>

## Control systems

### [Differential-Inclusion-Robust Control Barrier Functions for Safe Control with On-the-Fly Learning](https://arxiv.org/abs/2612.28358)
*Ali Mesbah, Christos K. Verginis* · `eess.SY` · arXiv:2612.28358v1 · relevance 0.20

- **In one sentence**: The paper proposes differential-inclusion-robust control barrier functions (DIR-CBFs) that enforce safety for nonlinear control-affine systems whose vector fields are known only through interval bounds on their Lipschitz constants, learned on the fly from trajectory data using difference quotients rather than state derivative measurements.
- **In plain words**: Engineers want a robot or vehicle to stay inside a safe region even when they do not fully know how it moves. This paper describes a way to keep a system safe while it learns its own behavior from the data it collects as it runs. The method only needs rough limits on how quickly the unknown behavior can change, and the authors report that it still works when the control inputs jump suddenly.
- **Why it matters**: Safety filters that must run while the model is still being learned are a practical problem for autonomous systems, and this work gives a formal guarantee for that setting. The text reports simulations of a planar vehicle and a unicycle in an unknown flow field; it does not show results on physical hardware, so real-world reach is unclear.
- **Background needed**: - Control barrier function (CBF): a function whose sign marks whether a system is inside its safe region; a safety filter adjusts a nominal controller's commands to keep it there.
- Quadratic program (QP): an optimization problem solved at each time step to pick the safest close-to-nominal control input.
- Control-affine system: dynamics that are a drift term plus input terms multiplied by the control.
- Lipschitz constant: a bound on how fast a function can change; used here as the only assumed knowledge of the unknown dynamics.
- Differential inclusion: describing unknown dynamics by an interval or set of possible values rather than one exact function.
- Forward invariance: once inside the safe set, the system stays inside it.
- Interval arithmetic: a way of tracking guaranteed lower and upper bounds on quantities. · level: research-level

<details><summary>Original abstract</summary>

Operating a system safely requires knowing its dynamics, yet learning its dynamics requires operating it. We consider the safety of nonlinear control-affine systems whose drift and input vector fields are unknown except for local bounds on their Lipschitz constants, with information gathered only along the current trajectory, i.e., on the fly. We introduce differential-inclusion-robust control barrier functions (DIR-CBFs), which impose the barrier condition for every vector field in an interval-valued differential inclusion. As a safety filter for a nominal controller, a DIR-CBF yields a quadratic program that relies on each input only while the inclusion fixes the sign of its effect on the barrier, and that admits an explicit solution when the inputs are weighted independently. The inclusion is learned by an existing interval-arithmetic algorithm and is guaranteed to contain the true dynamics. Since the inclusion can only shrink as data accumulate, a DIR-CBF remains a DIR-CBF for every later inclusion, and controllers recomputed on the fly render the safe set forward invariant. In contrast to related works, which use this algorithm with state derivative measurements, we instead use difference quotients whose error is bounded by the assumed Lipschitz constants alone, so that the guarantees hold under discontinuous inputs. Simulations of a planar vehicle with misaligned actuation and of a unicycle in an unknown flow field show certification from the outset when side information on the input vector fields is available, and along the trajectory otherwise.

</details>

### [Probabilistic Estimation of Vehicle Speed for Autonomous Vehicles using Deep Kernel Learning](https://arxiv.org/abs/2612.28453)
*Esa Apriaskar, Xingyu Liu, Amornyos Horprasert et al.* · `cs.LG` · arXiv:2612.28453v1 · relevance 0.19

- **In one sentence**: The paper applies Deep Kernel Learning, a hybrid of Gaussian process regression and deep neural networks, to estimate the speed of vehicles in a simulated ring-road traffic setting with one autonomous vehicle among human-driven ones.
- **In plain words**: Self-driving cars need to know how fast nearby vehicles are moving, but sensors cannot always measure this accurately. This paper estimates vehicle speed from other data available in a traffic simulation, using a statistical method combined with a neural network. The authors report that their method reduced the speed-estimation error (RMSE) by 64.58% with 525 training samples and by 50% with 3000, and that it beat standard Gaussian process regression on large datasets.
- **Why it matters**: Estimating speed under uncertainty is a practical part of autonomous vehicle perception, so better estimates could matter for safety-related decisions. The evidence here comes only from a single simulated ring-road experiment, so how well it transfers to real roads is not shown in the text.
- **Background needed**: - Autonomous vehicle (AV) perception: the software that interprets sensor data about surrounding traffic.
- Human-driven vehicles (HDVs): ordinary cars driven by people, mixed with the AV in the study.
- Gaussian process regression: a statistical method that predicts values and also gives a measure of confidence in each prediction.
- Neural network: a learning model made of layered mathematical units, trained on data to find patterns.
- Deep Kernel Learning (DKL): a method that uses a neural network to transform inputs before the Gaussian process makes its prediction.
- RMSE (root mean square error): a standard measure of prediction error; lower is better.
- Simulation: a computer model of traffic, here a closed ring-shaped road, used for testing. · level: intermediate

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
| AI industry news | 60 | 52 | 5 |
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
| Biochemistry | 50 | 44 | 2 |
| Pharmacology and drug discovery | 9 | 6 | 0 |
| Computational and systems biology | 199 | 194 | 2 |
| Neuroscience | 211 | 206 | 2 |
| Genetics and genomics | 62 | 57 | 2 |
| Cell and molecular biology | 146 | 140 | 2 |
| Immunology and microbiology | 152 | 146 | 2 |
| Cancer biology | 52 | 46 | 2 |
| Ecology and evolution | 92 | 87 | 2 |
| Plant biology | 26 | 21 | 2 |
| Bioengineering and synthetic biology | 68 | 63 | 2 |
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
