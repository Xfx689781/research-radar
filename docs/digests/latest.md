# Research digest · 2026-12-04
<!-- {% raw %} -->

New papers posted from about 2026-12-03 to 2026-12-04 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[A proof of the Ota-Sanka conjecture on Hamilton cycles](https://arxiv.org/abs/2612.05315)** (Combinatorics): The paper is about graphs, which are networks of points joined by lines, and whether a route can pass through every point exactly once and return to its start. It concerns a particular class of such networks and asks how robust a network must be to guarantee that route exists. The authors prove a conjecture stating that a specific robustness level, 3/2, is enough for this class.
- **[Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927)** (Computer vision): The paper addresses how to generate new views of a 3D scene at high resolution (2K) from a few input photos, quickly and without losing fine detail. The authors use a rough, low-resolution 3D shape to place points in space, attach compact features that carry the high-resolution appearance from the input images, and then run a refinement network that pulls details from the source views. They report state-of-the-art results on three benchmarks, according to the abstract.
- **[Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223)** (Model architectures and training): The paper asks how a type of self-learning AI model, one that learns to predict in a summarized "representation" space instead of raw pixels, improves as you give it more model size, more compute, and more video. The authors trained encoders of different sizes on a large video collection and fit mathematical rules describing how the training loss falls with scale. They also report that lower test loss tracks better results on image, video, and robot-manipulation tasks.

## Probability

### [Tractable Schr\"odinger equations for sparse bicausal optimal transport](https://arxiv.org/abs/2612.05303)
*Linn Engstr\"om, Sigrid K\"allblad* · `math.OC` · arXiv:2612.05303v1 · relevance 0.26

- **In one sentence**: The paper derives a low-dimensional, sparse family of entropy-regularized bicausal optimal transport problems via a Markovization-type result, and a matching entropic dual whose optimizers satisfy low-dimensional bicausal Schrödinger equations.
- **In plain words**: The paper studies a way of moving one probability distribution over several time steps into another while respecting that information only flows forward in time, a setup called bicausal optimal transport. Such multi-step problems become very hard to compute as the number of steps grows, the so-called curse of dimensionality. The authors show that, under a Markov-type simplification, these problems can be rewritten as a sparser family of smoothed problems with a lower-dimensional form of their governing equations.
- **Why it matters**: The main contribution is making a computationally expensive class of multi-period transport problems more tractable, which may matter for applications in stochastic control and mathematical finance where such problems arise. The text does not report numerical experiments or computational timings, so the practical payoff is not shown here.
- **Background needed**: - Optimal transport: finding the cheapest way to reshape one probability distribution into another.
- Causality constraint: in the multi-period version, a decision at a given time may depend only on information available up to that time.
- Entropy regularization: adding a penalty for randomness so the problem becomes smoother and easier to solve numerically; this leads to Schrödinger equations.
- Markovization: a reduction showing that a complicated dependence on history can be replaced by a simpler dependence on the current state.
- Duality: a companion optimization problem whose solution certifies the original one.
- Curse of dimensionality: computational cost that grows exponentially with the number of variables or time steps. · level: research-level

<details><summary>Original abstract</summary>

We consider a class of entropy regularized bicausal optimal transport problems and give a low-dimensional version of their Schr\"odinger equations. Such multiperiod problems typically suffers from the curse of dimensionality, but by providing a Markovization-type of result we show how they can be identified with a new family of entropy regularized problems, which are sparse. By modifying the classical duality arguments for constrained optimal transport to suit our sparse setting, we show how these structures translate to the dual side, giving rise to a novel entropic dual problem whose optimal solutions are characterized by low-dimensional bicausal Schr\"odinger equations.

</details>

### [Quantitative Kac's particle approximation for the Landau equation with Coulomb interactions](https://arxiv.org/abs/2612.05077)
*Xuanrui Feng, Zhenfu Wang* · `math.AP` · arXiv:2612.05077v1 · relevance 0.18

- **In one sentence**: The paper proves quantitative propagation of chaos for Kac's conservative N-particle system approximating the 3D spatially homogeneous Landau equation with Coulomb interactions, via a relative-entropy estimate, a new coercivity bound on the entropy dissipation controlling a weighted projected Fisher information, and uniform-in-time logarithmic derivative estimates from the Bernstein method.
- **In plain words**: The paper studies whether a large system of randomly colliding particles, with Coulomb-type forces, behaves like a smooth averaged description (a kinetic equation for the velocity distribution). The authors give a quantitative bound on how close the particle system's joint law stays to the limiting description over any finite time, and also over unbounded time once combined with a relaxation result. The text presents this as the first quantitative mean-field derivation of this kind for the Landau equation with Coulomb interactions.
- **Why it matters**: Deriving a continuum kinetic equation rigorously from microscopic particle dynamics, with explicit error rates, is a central question in mathematical physics, and the Coulomb case is the physically relevant but hardest one. The main technical advance, a coercivity estimate for the relative entropy dissipation, is what makes the bound work; its broader reach beyond this model is not stated in the text.
- **Background needed**: - Propagation of chaos: particles become statistically independent in the large-number limit, so one particle's law approximates a single limiting law.
- Kac's model: a stochastic system of particles that randomly collide and exchange velocities while conserving momentum and energy.
- Landau equation: a kinetic equation describing velocity distributions in plasmas, with long-range Coulomb collisions.
- Relative entropy: a measure of how different two probability distributions are; smaller means closer.
- Fisher information and dissipation: quantities measuring how fast entropy decreases; coercivity means the dissipation is bounded below by a useful norm.
- Relaxation to Maxwellian: the solution converges to an equilibrium Gaussian-type velocity distribution over time.
- Bernstein method: a technique for deriving bounds on derivatives of solutions. · level: research-level

<details><summary>Original abstract</summary>

We prove quantitative propagation of chaos for Kac's conservative particle approximation of the three-dimensional spatially homogeneous Landau equation with Coulomb interactions. This is the first quantitative mean-field derivation of the Landau equation with Coulomb interactions from stochastic particle systems. We estimate the relative entropy of the joint law of Kac's system with respect to the tensorized Landau solution on any finite time interval. Combining this estimate with a relaxation-to-Maxwellian result, we also obtain uniform-in-time quantitative propagation of chaos. The main novelty is a new coercivity estimate for the relative entropy dissipation functional. On configurations whose empirical moments are close to those of the Landau solution, the dissipation functional controls a weighted projected Fisher information functional. This enables us to use the dissipation to control the singular correlation terms. For the large-velocity estimates, we also derive uniform-in-time logarithmic derivative estimates for the Landau equation using the Bernstein method.

</details>

## Differential geometry

### [Local entropy and pseudolocality for complete Ricci flows](https://arxiv.org/abs/2612.05623)
*Shaochuang Huang, Zhuo Peng* · `math.DG` · arXiv:2612.05623v1 · relevance 0.17

- **In one sentence**: The paper extends Wang's local-entropy pseudolocality theorem to arbitrary complete Ricci flows with no a priori curvature bound, using weighted conjugate-heat-equation estimates and a shifted-initial-time argument to remove the scalar curvature assumption.
- **In plain words**: Ricci flow is a way of smoothly reshaping a curved space over time, and pseudolocality results say that if a space starts out nearly flat in a small region, it stays well-behaved there for a while. This paper proves that such a statement holds for any smooth complete flow, without assuming in advance that curvature is bounded. The argument works by combining earlier energy and entropy estimates with a local entropy method, which is a measure of how spread out the geometry is on a ball.
- **Why it matters**: The text states that the pseudolocality theorems of Perelman and of Tian and Wang hold in this more general setting, which removes a restriction those results carried. It is a technical advance within geometric analysis; the text does not say what wider applications it may have.
- **Background needed**: - Ricci flow: a process that evolves a metric (the way distances are measured) on a space, smoothing out its curvature over time, similar in spirit to heat spreading out.
- Complete metric: a space with no missing points or edges, so geodesics can be extended indefinitely.
- Pseudolocality: a principle that a small region which is almost flat initially remains controlled locally for a short time.
- Local entropy: a quantity built from a heat-type kernel that measures how concentrated the geometry is on a ball; a small value forces good curvature control.
- Conjugate heat equation: a time-reversed heat equation used as a weighting tool in the analysis.
- Injectivity radius and volume ratio: measures of how well-behaved the local shape is (no short loops, no unusual volume growth). · level: research-level

<details><summary>Original abstract</summary>

We extend Wang's pseudolocality theorem to arbitrary smooth complete Ricci flows without any a priori curvature bound on the flow, by combining the energy and entropy estimates from our earlier work on global pseudolocality with his local entropy method. A lower bound sufficiently close to zero for the local entropy of the initial metric on suitable balls and scales gives curvature, volume ratio and injectivity radius estimates on the corresponding evolving balls. The main analytic step is to establish weighted versions of our estimates for the conjugate heat equation and use them to prove Wang's differential Harnack inequality for local entropy minimizers under a scalar curvature lower bound. We remove the scalar curvature assumption by shifting the initial time and comparing local entropies uniformly over the relevant scales. In particular, the pseudolocality theorems of Perelman and of Tian and Wang hold in this generality. We also obtain a local version of our earlier theorem under lower bounds for the Ricci curvature and the injectivity radius on an initial ball.

</details>

### [Complete post-Lie algebra structures for general $c$-step nilpotent Lie algebras](https://arxiv.org/abs/2612.06089)
*Jonas Der\'e, Marcos Origlia* · `math.DG` · arXiv:2612.06089v1 · relevance 0.14

- **In one sentence**: The paper gives an exact determinant-based criterion for when a post-Lie algebra structure on a pair of Lie algebras, with the second one nilpotent, comes from a simply transitive affine group action, extending earlier results and completing the dimension-4 classification.
- **In plain words**: The paper studies a way of pairing two mathematical objects called Lie algebras, which describe continuous symmetries. Some such pairings arise from a concrete action of one symmetry group on the other, and these are called "complete." The authors find a test, phrased in terms of the pairing's own formula, that decides when a pairing is complete, and they apply it to list examples.
- **Why it matters**: The text presents this as a generalization of earlier partial results, with a complete description in dimension 4. Its wider relevance (for example to geometry of groups acting on spaces) is not spelled out in the text, so I cannot say more with confidence.
- **Background needed**: - Lie group: a continuous group of symmetries, such as rotations, which is also a smooth space.
- Lie algebra: the linearized version of a Lie group, with a bracket operation capturing how symmetries fail to commute.
- Nilpotent (step c): a Lie algebra whose repeated brackets eventually vanish; "c-step" measures how many brackets deep this goes.
- Affine action: a group acting on a space by maps that preserve straight lines, such as moving and stretching; "simply transitive" means the group can reach every point in exactly one way.
- Post-Lie algebra structure: an extra product on a pair of Lie algebras that records such an action at the linear level.
- Determinant: a single number computed from a matrix, here used as the test quantity; Bernoulli numbers are coefficients from a standard series that appear in the test map. · level: research-level

<details><summary>Original abstract</summary>

A simply transitive affine action $\rho: G \to \Aff(H)$ between connected Lie groups $G$ and $H$ induces a post-Lie algebra structure on the corresponding pair of Lie algebras $(\ggo,\hgo)$. As not every post-Lie algebra structure occurs in this way, the ones that do are called complete. In this paper, we characterize completeness in terms of the product itself for post-Lie algebra structures with $\hgo$ a nilpotent Lie algebra. This extends previous results concerning on the one hand only nilpotent Lie algebras $\ggo$ and on the other hand only Lie algebras $\hgo$ of nilpotency class at most two. The exact criterion characterizes completeness in terms of the determinant of an explicit map constructed from the right multiplication maps of the post-Lie algebra structure and the Lie bracket of $\hgo$, whose coefficients are given by Bernoulli numbers. We then apply this criterion to describe examples of complete post-Lie algebra structures. In particular, we complete the description in dimension $4$.

</details>

## Partial differential equations

### [Blow-up for semiilinear wave equations of spatial derivatives with spatial weights in high dimensions](https://arxiv.org/abs/2612.05865)
*Zachary Maeder-Wolland, Hiroyuki Takamura* · `math.AP` · arXiv:2612.05865v1 · relevance 0.19

- **In one sentence**: The paper extends a known upper bound on the lifespan of energy solutions to semilinear wave equations with spatial derivatives and spatial weights from one space dimension to higher dimensions, using a test-function method.
- **In plain words**: The paper studies how long solutions to a certain class of wave equations can stay well-behaved before they blow up, meaning grow without bound in finite time. A one-dimensional version of this result was recently proved by other authors, and this work extends it to higher-dimensional space. The authors use a carefully chosen test function, a standard tool for proving such bounds, to obtain the extension.
- **Why it matters**: Knowing how quickly nonlinear wave equations can blow up is a basic question in the theory of partial differential equations, and it describes when a model of wave-like physical behavior breaks down. The text presents this as a generalization of a prior one-dimensional result, so its value lies in extending that result rather than in a new kind of finding; the text does not say how the bound is used in applications.
- **Background needed**: - Wave equation: a PDE describing waves moving through a medium, such as sound or vibrations.
- Semilinear: the equation has a nonlinear term that is simple enough to be treated as a power of the unknown function.
- Blow-up: the solution becomes unbounded in finite time.
- Lifespan: the time up to which a solution exists before blowing up; an upper bound on it says blow-up happens no later than some time.
- Energy solution: a solution with finite energy, a standard weak notion of solution.
- Spatial weights: factors depending on position in space that multiply terms in the equation.
- Test function: a smooth auxiliary function used in the weak form of the equation to derive integral inequalities that force blow-up.
- Dimension: the number of spatial coordinates; the paper moves from one dimension to higher ones. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the upper bound of the lifespan of energy solutions of the initial value problems for semilinear wave equations with spatial derivatives and spatial weights. Following Rammaha (1995), one-dimensional case was recently obtained by Ren, Lai, Sasaki and Takamura (2026) with its sharpness. Here we extend such a result to higher dimensional case. Our method is based on a special choice of the test function in the weak form of the solution which has been developed by Mitidieri and Pokhozhaev (2001), Yordanov and Zhang (2006), Ikeda, Sobajima and Wakasa (2019).

</details>

### [Smoothing estimates for hyperbolic partial differential equations with complex characteristics and Fourier integral operators](https://arxiv.org/abs/2612.05261)
*Duv\'an Cardona* · `math.AP` · arXiv:2612.05261v1 · relevance 0.17

- **In one sentence**: The paper proves local smoothing estimates (in Sogge's sense) for hyperbolic PDEs with complex characteristics and for Fourier integral operators with complex-valued phases on 2D (and odd-dimensional) manifolds, using Melin–Sjöstrand calculus, a Guth–Wang–Zhang-style L^4 square-function argument, and a new local-to-global method.
- **In plain words**: The paper studies how waves governed by certain wave-type equations spread out and "smooth" over time, a question about how much energy stays concentrated in space. It extends known results, which applied to ordinary real-valued wave behaviour, to a harder setting where the governing equations have complex characteristics, including an oblique-derivative problem of Poincaré. The authors also remove the assumption that the disturbance is confined to a bounded region of space.
- **Why it matters**: It extends a recent line of results on wave smoothing (Guth–Wang–Zhang in 2D and Gao–Liu–Miao–Xi for variable coefficients) to equations outside the classical real setting, and the text says it covers several examples and applications. The text does not show how broad the practical impact is, so its significance beyond the specialist community is uncertain.
- **Background needed**: - Hyperbolic PDEs: equations describing waves (sound, light, vibrations) propagating in time.
- Characteristics: curves along which information travels; "complex" characteristics mean these paths are not real-valued, which makes the problem much harder.
- Fourier integral operators (FIOs): operators that transform waves between times or positions, with a "phase" that encodes how they move.
- Local smoothing estimates: bounds saying wave solutions become smoother (less concentrated) when averaged locally in space and time, measured in L^p norms (a way of measuring the size of a function).
- Square function and decoupling estimates: harmonic-analysis tools for controlling sums of wave pieces, used here as the main technical engines.
- Manifolds: curved spaces; dimension d=2 is the main case treated. · level: research-level

<details><summary>Original abstract</summary>

We prove {\it local smoothing estimates} in the sense of Sogge for hyperbolic partial differential equations with complex characteristics on smooth manifolds of dimension \(d=2\). The case where $d$ is odd is also discussed. Our results extend to the setting of FIOs with complex-valued phases previous results known for real canonical relations. In both cases, for real-valued and in complex-valued phases, assumptions of compact support on the symbol are not required in space. Our analysis is motivated by fundamental results in the field as the two-dimensional local smoothing estimate of Guth, Wang, and Zhang, together with its variable-coefficient analogue established by Gao, Liu, Miao, and Xi for Fourier integral operators. The analysis is based on the calculus of Fourier integral operators with complex phases developed by Melin and Sj\"ostrand. In particular, we obtain local smoothing estimates for parametrices associated with the {\it oblique derivative problem of Poincar\'e} and also for hyperbolic partial differential equations having {\it complex characteristics}. Our method for $d=2$ follows the approach by Guth, Wang, and Zhang of obtaining the corresponding $L^4$-estimate for the {\it Cordoba square function operator}. For $d$ odd, the analysis is reduced to previous results obtained by Beltr\'an, Hickman, and Sogge's extension of the {\it decoupling estimate} due to Bourgain and Demeter. A new {\it local-to-global} method on Lebesgue spaces $L^p$ to extend these local boundedness properties to global smoothing estimates is introduced in order to remove assumptions of compactness of the spatial support of the symbol. Several examples and applications are consistently discussed.

</details>

## Harmonic analysis

### [Sharp Herz conditions and optimal weight dependence for Fourier multipliers on matrix-weighted Besov spaces](https://arxiv.org/abs/2612.04924)
*Tengfei Bai, Pengfei Guo, Jingshi Xu* · `math.FA` · arXiv:2612.04924v1 · relevance 0.19

- **In one sentence**: The paper gives sharp Herz-space conditions on the inverse Fourier transform of a bounded symbol that guarantee boundedness of the associated Fourier multiplier on matrix-weighted homogeneous Besov spaces, and identifies optimal powers of the weight's A_p constant.
- **In plain words**: The paper studies when a standard operation on signals (a Fourier multiplier, which reweights frequencies) keeps a certain family of function spaces under control, where the spaces are weighted by a matrix rather than a single number. The authors state conditions in terms of how fast a kernel decays and how it is summed over rings, and claim these conditions are sharp. They also report how the bound depends on the size of the weight, with specific exponents given for different ranges of p.
- **Why it matters**: The text presents the decay thresholds and the optimal exponents on the weight constant as sharp results, which matters for anyone tracking how Fourier multiplier bounds scale in weighted settings. The abstract alone does not show the broader applications, so any connection to other areas is unclear from the text.
- **Background needed**: - Fourier multiplier: an operator that multiplies a signal's frequency content by a fixed function (the symbol m) and transforms back.
- Besov space: a family of function spaces that measure smoothness and size of a function across frequency scales.
- Matrix weight in the A_p class: a matrix-valued weight that controls how the space is measured; the A_p constant [W] quantifies how well-behaved it is.
- Herz space: a space of functions defined by their size on dyadic annuli around the origin; parameters u, s, t control integrability, decay, and summability.
- Sharp / optimal: the stated exponent or threshold cannot be improved in general.
- Reverse Hölder exponent: a regularity index for weights, used to determine the decay threshold. · level: research-level

<details><summary>Original abstract</summary>

We establish boundedness of Fourier multipliers $T_m\vec f=(m\widehat{\vec f})^\vee$, with bounded scalar symbols $m$, on homogeneous matrix-weighted Besov spaces $\dot B_p^{\alpha,q}(W)$, where $0<p<\infty$, $0<q\leq\infty$, $\alpha\in\mathbb R$ and $W\in\mathcal A_p$. Our conditions measure the localized inverse Fourier transforms of $m$ in Herz spaces $K_u^{s,t}$, where $u$ measures kernel integrability, $s$ measures decay, and $t$ measures summability over annuli. We determine the sharp decay threshold $s$ in terms of $u$ and the dimensions and directional reverse H\"older exponents of the weight. At critical decay, we determine the optimal range of $t$. We also determine the optimal dependence on $[W]_{\mathcal A_p}$. For $0<p<\infty$, we obtain the power $1/p$, sharp for matrix sizes at least three, under $\mathcal K_\infty^{n/\min\{1,p\},\min\{1,p\}}[m]<\infty$, and the optimal power $2/p$ under $\mathcal K_u^{n/\min\{1,p\},\infty}[m]<\infty$ for finite $u$.

</details>

### [The sharp fixed-point threshold for uniformly Lipschitzian maps on Hilbert and CAT(0) spaces](https://arxiv.org/abs/2612.05799)
*Ma Yicen* · `math.FA` · arXiv:2612.05799v1 · relevance 0.11

- **In one sentence**: The paper resolves the Goebel–Kirk problem by showing that a uniform Lipschitz bound below π/2 on all iterates forces a fixed point in bounded closed convex subsets of real Hilbert spaces, sharp via Baillon's example, and extends metric versions to CAT(0) spaces and mean nonexpansive maps.
- **In plain words**: The paper studies when a map that moves points around a bounded, closed, convex region must leave at least one point where it is. It shows that if the map and all its repeated applications stretch distances by a factor below a specific cutoff (π/2), a fixed point always exists, and that this cutoff cannot be raised because of a known counterexample. It also extends related results to more general curved spaces and to a class of averaged maps.
- **Why it matters**: The text claims to settle a long-standing open question about the exact threshold, which matters for fixed-point theory and its use in optimization and nonlinear analysis. The reach beyond Hilbert spaces (CAT(0) spaces, mean nonexpansive maps) is stated in the abstract, but I have not checked how these connect to applications.
- **Background needed**: - Fixed point: a point x with T(x) = x; fixed-point theorems say such points exist under conditions.
- Lipschitz constant: the largest factor by which a map stretches distances; below 1 means contraction.
- Iterates T^n: the map applied n times in a row; the condition bounds the stretch over all n.
- Hilbert space: a complete inner-product space, the infinite-dimensional analogue of Euclidean space.
- Banach space / uniform convexity: normed spaces with geometric rounding properties that help guarantee fixed points.
- CAT(0) space: a metric space with non-positive curvature in a comparison sense, generalizing Hilbert space geometry.
- Invariant mean: an averaging functional on bounded functions that is unchanged by shifting; used to build fixed points.
- Nonexpansive retraction: a distance-non-increasing map onto a subset that fixes that subset pointwise. · level: research-level

<details><summary>Original abstract</summary>

We resolve the Goebel--Kirk problem of determining the sharp fixed-point threshold for uniformly Lipschitzian mappings in real Hilbert spaces. Every self-map $T$ of a nonempty bounded closed convex subset of such a space has a fixed point if $\sup_{n\geq 1}\operatorname{Lip}(T^n)<\pi/2$. Baillon's fixed-point-free example attains the threshold. The proof uses an angular estimate to decrease the variance of invariant means. Its metric form gives the same threshold for semigroup actions on bounded complete CAT(0) spaces when the semigroup admits a left invariant mean on all bounded functions. We construct a H\"older retraction onto the common fixed-point set and bound the distance to that set by the root-mean-square displacement of an orbit. We also prove fixed-point existence for mean nonexpansive mappings with any positive first weight on bounded closed convex subsets of uniformly convex Banach spaces or of complete CAT(0) spaces. In the CAT(0) case the orbit barycenter defines a nonexpansive retraction.

</details>

## Complex analysis

### [CNED sets and Sobolev removability](https://arxiv.org/abs/2612.05424)
*Dimitrios Ntalampekos* · `math.CV` · arXiv:2612.05424v1 · relevance 0.06

- **In one sentence**: The paper proves that compact removability for continuous W^{1,n} functions is equivalent to the CNED property (countable negligibility for extremal distances), and uses this with recent OpenAI results to tie conformal removability and W^{1,2} removability together for planar compact sets.
- **In plain words**: The paper studies which small sets can be ignored when you ask whether a smooth-ish function or a shape-preserving map can be extended across them. It shows that one such property, called removability for continuous Sobolev functions, is equivalent to a measure-style condition on distances called CNED. For flat (planar) compact sets, it then shows three related notions of removability coincide.
- **Why it matters**: The results settle a problem the author had posed and link several separate notions of removability, which matters for the theory of conformal maps and Sobolev spaces. The text does not say how it affects other fields, so wider significance is unclear from this abstract alone.
- **Background needed**: - Compact set: a closed, bounded set in space, such as a point, a line segment, or a Cantor-type dust.
- Removable set: a set such that functions with a given regularity on the complement extend across it without losing that regularity.
- Sobolev space W^{1,n}: functions whose values and first derivatives are integrable in a suitable power; a standard tool in analysis and PDE.
- Conformal map: a map that preserves angles locally, central to complex analysis.
- Extremal distance: a way of measuring how far apart sets are using families of curves, tied to conformal geometry.
- Negligible: a set is negligible here when it has no effect on extremal distances in a countable-union sense.
- Totally disconnected set: a set whose connected pieces are single points, like a Cantor set. · level: research-level

<details><summary>Original abstract</summary>

We prove that a compact set in $\mathbb R^n$ is removable for continuous $W^{1,n}$ functions if and only if it is countably negligible for extremal distances (CNED). This gives an affirmative answer to a problem posed by the author. Combining this characterization with recent results of OpenAI, we show that for compact sets in the plane, conformal removability, the CNED property, and removability for continuous $W^{1,2}$ functions are equivalent. We also prove that every compact conformally non-removable set contains a compact totally disconnected subset that is itself conformally non-removable. Finally, we show that the union of two compact conformally removable sets is conformally removable and that conformal removability is a local notion.

</details>

### [Transboundary modulus for general exponents I: potential function](https://arxiv.org/abs/2612.05858)
*Susanna Heikkil\"a, Abhishek Pandey, Kai Rajala* · `math.AP` · arXiv:2612.05858v1 · relevance 0.06

- **In one sentence**: The paper develops the transboundary (p,q)-modulus of path families in the quotient space of a planar domain for general exponents 1<p,q<∞, proving existence of a minimizing density and an associated p-harmonic potential, and establishing when the modulus equals the transboundary capacity via an oscillation identity.
- **In plain words**: This paper studies a way of measuring how "wide" or "hard to cross" a family of curves is inside a planar region, where the region's boundary pieces are glued together or treated as collapsed points. The authors show that for any such region there is a unique best-possible weighting of the space that makes the curves as costly as possible to cross, and a matching potential function. They also show that a key identity holds only in some ranges of the exponents and fails in others.
- **Why it matters**: The text presents this as a generalization of Schramm's p=q=2 work on transboundary modulus, extended to general exponents, with a stated follow-up on extending Schramm's square uniformization theorem. Its wider connections are not discussed in the given text, so I cannot say more about significance beyond that.
- **Background needed**: - Conformal modulus: a measure of how many curves of a family fit through a region, with weights (densities) that penalize crossing; larger modulus means more curves that are hard to avoid.
- Exponents p and q: powers used in the energy being minimized; p=q=2 is the classical Hilbert-space case that Schramm studied.
- Complementary components: pieces of the complement of a domain (holes or boundary parts), which in the transboundary setting are treated as points of a quotient space.
- p-harmonic function: a generalization of harmonic functions that minimizes an energy with power p; the potential u here has gradient magnitude equal to the optimal density.
- Capacity: a related quantity measuring how much a set resists being reached by potentials; the paper says modulus equals capacity when the oscillation identity holds.
- Topological square: a domain with four marked boundary arcs forming a square-like shape, used to define the family of crossing paths. · level: research-level

<details><summary>Original abstract</summary>

We study the transboundary $(p,q)$-modulus $\operatorname{mod}_{p,q}(\Gamma)$, introduced by Schramm when $p=q=2$, in the general setting $1<p,q<\infty$. Here, $\Gamma$ is a family of paths in the quotient space associated to a domain $\Omega \subset \mathbb{C}$, and $p,q$ are the exponents in the domain and the complementary component parts of the associated energy, respectively. Given an arbitrary domain $\Omega \subset \mathbb{C}$, we prove the existence of a unique minimizer $\rho_0$ of the modulus of paths that join opposite sides of the boundary $J \subset \Omega$ of a topological square, and of a $p$-harmonic potential function $u$ for which $|\nabla u|=\rho_0$ in $\Omega$. Potential theoretic methods are used to prove continuity results at isolated complementary components. For general complementary components $a$ of countably connected domains, we prove the oscillation identity $\operatorname{osc} u(a)=\rho_0(a)$ for exponents $2 \leq p <\infty$ and $1<q \leq 2$, and exhibit its failure for general exponents. When the identity holds, $\operatorname{mod}_{p,q}$ coincides with the transboundary $(p,q)$-capacity. In a follow-up article, we apply $u$ and a $p'$-harmonic conjugate function $v$ to extend Schramm's square uniformization theorem.

</details>

## Operator algebras and spectral theory

### [Optimal Control of the Liouville-von Neumann Equation in Tracial von Neumann Algebras via Relaxation](https://arxiv.org/abs/2612.04792)
*John Seale Hopper, Oliver Tse* · `math.OC` · arXiv:2612.04792v1 · relevance 0.24

- **In one sentence**: The paper proves well-posedness of the Liouville–von Neumann equation with time-dependent Hamiltonian controls in tracial von Neumann algebras (with and without multiplicative noise), and establishes existence of optimal controls via a relaxation based on convergence in law, with an example on the hyperfinite II₁ factor showing relaxation is needed.
- **In plain words**: The paper studies how to steer a quantum-like system, described by operators rather than ordinary numbers, so that a cost is minimized. In infinite dimensions the usual method for proving that a best choice exists fails, so the authors enlarge the problem by allowing a weaker notion of convergence (convergence in law). They show that optimal solutions exist in a larger algebra with the same best cost, and that in one concrete example no optimal solution exists in the original setting.
- **Why it matters**: It addresses a genuine obstacle: the standard existence argument breaks down in infinite dimensions, and the paper shows that enlarging the problem is not just a technicality, since the example demonstrates that minimizers can fail to exist without it. Its connection to quantum control and to the geometry of the unitary group is suggested by the abstract, but the wider practical impact is not something the text itself assesses.
- **Background needed**: - Von Neumann algebra: an infinite-dimensional generalization of the algebra of matrices, used as the setting for quantum systems.
- Tracial: equipped with a trace, a way of assigning a "size" or average to operators, similar to averaging over states.
- Hyperfinite II₁ factor: a specific, canonical infinite-dimensional tracial algebra.
- Liouville–von Neumann equation: the equation governing how a quantum state (density operator) evolves under a Hamiltonian (energy operator).
- Hamiltonian as control: the time-varying energy operator is chosen to steer the system toward a goal.
- Multiplicative noise: random fluctuations that act on the system multiplicatively, as in stochastic differential equations.
- Relaxation / convergence in law: enlarging the set of admissible controls so that minimizing sequences have limits, judged by their statistical distribution rather than pointwise.
- Calculus of variations: the general field of finding functions that minimize a cost functional.
- Unitary group: the group of norm-preserving operators, whose geodesics (shortest paths) are characterized here. · level: research-level

<details><summary>Original abstract</summary>

We study optimal control of the Liouville--von Neumann equation in tracial von Neumann algebras, with a time-dependent Hamiltonian as the control. We prove that the equation is well-posed, both with and without free multiplicative noise, for controls that are square-integrable in time and take values in unbounded operators. In infinite dimensions, the direct method of the calculus of variations fails; we instead use a relaxation based on convergence in law. For running costs $\mathscr{F}(X, U)+\frac12\|\alpha-\gamma\|^2_2$ and final costs $\mathscr{G}(X, U)$ that are continuous with respect to the joint law of the variables and data, minimizers exist in a larger von Neumann algebra, with no change in the value. This result holds with ambient noise and, for bounded, time-regularized controls, with regulator noise. As applications, we characterize geodesics on the unitary group of a tracial von Neumann algebra and show that, without noise and for smooth costs, relaxed minimizers lie in the original algebra either at all times or at no time. Finally, we give an example on the hyperfinite II$_1$ factor with convex costs in which no minimizer exists in the original algebra, showing that the relaxation cannot be avoided.

</details>

### [IRIS: State distinguishability on von Neumann algebras and axiomatic characterisations of relative entropy](https://arxiv.org/abs/2612.05431)
*Markus B. Fr\"ob, Gandalf Lechner* · `math-ph` · arXiv:2612.05431v1 · relevance 0.22

- **In one sentence**: The paper introduces IRIS, a choice-free relative information measure for normal states on arbitrary von Neumann algebras, shows that a family of state distinguishability measures aligned with quantum hypothesis testing are exactly scalar evaluations of IRIS (the definite quantum f-divergences, including Araki's relative entropy), and gives a separate axiomatic characterisation of Araki's relative entropy.
- **In plain words**: The paper studies how to measure how easily two quantum states can be told apart, in the setting of very general quantum systems (von Neumann algebras). For each pair of states it builds a compact region in the plane, made of the pairs of outcome probabilities that simple yes/no tests can produce, and uses this region to define a measure called IRIS that depends only on the algebra. The authors show that a family of distinguishability measures satisfying four natural axioms are all simple readings of this region, and they identify this family with known quantum divergences.
- **Why it matters**: It gives a geometric, choice-free description of relative entropy for the most general quantum settings, where many standard tools are unavailable. The axiomatic characterisations may help clarify which properties force a measure to be Araki's relative entropy, though the text does not show specific applications beyond this.
- **Background needed**: - Quantum states: mathematical descriptions of quantum systems, with "normal" states being the well-behaved kind.
- Von Neumann algebras: the operator-algebra framework that generalises quantum observables beyond standard matrices.
- Relative entropy: a measure of how much one state differs from or is informative about another (Kullback-Leibler divergence in classical settings).
- f-divergences: a broad class of measures comparing two probability distributions via a convex function f.
- Quantum hypothesis testing: deciding between two candidate states using a yes/no measurement, with errors trading off against each other.
- Modular theory: Tomita-Takesaki theory, the structure underlying Araki's relative entropy.
- Axioms such as data processing (information cannot increase under valid operations), additivity under direct sums, and lower semicontinuity (a mild continuity condition). · level: research-level

<details><summary>Original abstract</summary>

IRIS, the intrinsic relative information of states on arbitrary von Neumann algebras, assigns to each pair of normal states a compact convex region in the plane, consisting of pairs of expectation values. These comparison regions lie in a common metric space, and the IRIS map gives a canonical geometric description of relative information through the attainable outcomes of binary tests. It therefore is a relative entropy/information function that depends only on its von Neumann algebra and is free of choices. It is shown that every state distinguishability measure that aligns with quantum hypothesis testing (satisfying four natural axioms: monotonicity in the comparison region, definiteness and finiteness, affinity under direct sums, and lower semicontinuity) is a scalar evaluation of IRIS. We classify all of them, including Araki's relative entropy. The resulting family turns out to consist exactly of the definite quantum $f$-divergences, and the precise connection between state distinguishability measures and relative modular theory is established. Independently of IRIS and $f$-divergences, we also characterise Araki's relative entropy on arbitrary von Neumann algebras axiomatically, that is, by data processing, two asymptotic tensor-power conditions, and a binary normalisation.

</details>

## Algebra

### [Pointed Hopf algebras over non-abelian groups with decomposable braidings, II](https://arxiv.org/abs/2612.06253)
*Iv\'an Angiono, Omar Steven Guti\'errez* · `math.QA` · arXiv:2612.06253v1 · relevance 0.27

- **In one sentence**: Classifies finite-dimensional pointed Hopf algebras over non-abelian groups whose infinitesimal braiding splits as a sum of two simple Yetter-Drinfeld modules (one attached to the transpositions of S_3, one two-dimensional), gives a minimal presentation of the associated Nichols algebras (dimension 2304), verifies the Andruskiewitsch-Schneider Conjecture for them, and shows all liftings are cocycle deformations of bosonizations.
- **In plain words**: This is a pure mathematics paper about a family of algebraic structures built from symmetries of objects, here the permutations of three items. The author finds every such structure of one specific kind, writes down a compact set of generating rules for the core building block (a Nichols algebra of dimension 2304), and checks that a long-standing expected pattern holds for these cases. The paper also shows that all the ways of extending these structures are obtained by a standard kind of twisting.
- **Why it matters**: The work completes a classification in a line of research on Hopf algebras over non-abelian groups, a subject tied to quantum groups and the theory of symmetries. The text itself does not say how far the methods reach beyond this specific case, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Hopf algebra: an algebraic structure combining multiplication and a compatible way of splitting elements, used to describe symmetries.
- Pointed Hopf algebra: one whose simple pieces are all built from group elements.
- Non-abelian group: a group of symmetries where the order of operations matters (S_3, the permutations of three items, is the standard example here).
- Yetter-Drinfeld module: a representation carrying both group action and algebra action that fit together consistently; the "braiding" describes how these pieces swap past one another.
- Nichols algebra: a canonical finite-dimensional building block attached to a braiding, which the full Hopf algebra is built from.
- Andruskiewitsch-Schneider Conjecture: a published expectation about the dimensions of these Nichols algebras; the paper states it holds in these cases.
- Lifting and cocycle deformation: ways of extending or twisting a structure to get new ones of the same type. · level: research-level

<details><summary>Original abstract</summary>

We describe all finite-dimensional pointed Hopf algebras over non-abelian groups whose infinitesimal braiding is one of two Yetter-Drinfeld modules related by the Weyl groupoid; each of them decomposes as the sum of two simple objects, the one attached to the transpositions of $\mathbb{S}_3$ and a two-dimensional one, and its Nichols algebra has dimension $2304$. We give a minimal presentation by generators and relations of the corresponding Nichols algebras and show that the Andruskiewitsch-Schneider Conjecture holds for these pointed Hopf algebras. Finally, we compute all the liftings, and prove that all of them are cocycle deformations of the corresponding bosonizations.

</details>

### [The Noetherian property for enveloping algebras in positive characteristic](https://arxiv.org/abs/2612.05244)
*Joel Summerfield, Lewis Topley* · `math.RA` · arXiv:2612.05244v1 · relevance 0.27

- **In one sentence**: The paper tests the Sierra–Walton conjecture in positive characteristic, showing that for certain graded Lie algebras with a finite-dimensional degree-0 part and a graded subalgebra of nonzero polylogarithmic growth, the enveloping algebra is Noetherian only when the Lie algebra is finite-dimensional, without requiring simplicity or perfectness.
- **In plain words**: The paper concerns a conjecture about when a algebraic structure built from a Lie algebra (a mathematical object describing symmetries) is "Noetherian," meaning every chain of its substructures eventually stops growing. The conjecture says this happens exactly when the Lie algebra has finite size, and it has been studied mainly over fields of characteristic zero. The author extends the question to positive characteristic and proves it in a specific class of cases.
- **Why it matters**: It extends a known conjecture to a setting where arithmetic behaves differently, and it removes the assumption that the Lie algebra is simple or perfect, which earlier characteristic-zero results needed. The text does not say how broadly the result applies beyond the stated class, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Lie algebra: a vector space with a bracket operation, used to describe continuous symmetries.
- Enveloping algebra U(L): a standard ring built from a Lie algebra L that keeps its algebraic structure.
- Noetherian ring: a ring in which every increasing chain of ideals (or one-sided ideals) stabilizes; a finiteness condition.
- Field and characteristic: the number system used; characteristic zero means adding 1 to itself never gives zero, while positive characteristic (e.g., mod p arithmetic) does.
- Graded Lie algebra: one split into pieces indexed by degrees, with the bracket respecting the degrees.
- Polylogarithmic growth: a measure of how quickly a subspace's dimension grows, slower than exponential but possibly unbounded.
- Simple / perfect Lie algebra: technical conditions on the algebra's internal structure that earlier results required. · level: research-level

<details><summary>Original abstract</summary>

The Sierra--Walton conjecture posits that if $L$ is a Lie algebra over a field of characteristic zero then the enveloping algebra $U(L)$ is Noetherian if and only if $L$ is finite-dimensional. The purpose of this article is to attack the conjecture over a field of positive characteristic. We demonstrate that the conjecture holds for graded Lie algebras whose homogeneous component of degree $0$ is finite-dimensional and which contain an $\mathbb{N}$-graded Lie subalgebra of non-zero polylogarithmic growth. In contrast to existing characteristic zero results, we do not have to assume that our Lie algebra is simple or perfect.

</details>

## Representation theory

### [Construction of solutions to the Yang-Baxter equation and the reflection equation in tensor categories](https://arxiv.org/abs/2612.04971)
*Takumi Shuto* · `math.QA` · arXiv:2612.04971v1 · relevance 0.31

- **In one sentence**: The paper gives new general constructions of solutions to the Yang-Baxter equation and the reflection equation inside tensor categories, illustrated with examples in the categories of sets and of quivers over a group.
- **In plain words**: The paper is about a standard algebraic equation, the Yang-Baxter equation, and a close relative, the reflection equation, which show up in physics and in the study of symmetry. The authors describe new ways to build solutions to these equations in a very general setting called tensor categories, which is a framework for combining mathematical objects. They then give concrete examples in two settings: plain sets, and quivers (directed graphs whose arrows are labeled by elements of a group).
- **Why it matters**: Yang-Baxter solutions are a central tool in the theory of integrable systems and quantum groups, so general construction methods can be useful for producing new examples. The text does not show how far the new constructions reach beyond the examples given, so their wider impact is unclear from this summary alone.
- **Background needed**: - Yang-Baxter equation: a consistency condition on a map that swaps two objects; solutions describe symmetric or commuting behaviour in physics and algebra.
- Reflection equation: a related condition involving a map that also bounces objects off a boundary; used in integrable systems with boundaries.
- Tensor category: a mathematical framework where objects can be combined (like a generalised product) with coherent rules.
- Set and quiver: a set is a plain collection of items; a quiver is a directed graph with labelled arrows.
- Group: a collection of elements with an associative operation, inverses and an identity (for example, symmetries). · level: research-level

<details><summary>Original abstract</summary>

We present new constructions of solutions to the Yang-Baxter equation and the reflection equation in tensor categories. Following these constructions, we introduce several examples of these solutions in the tensor categories $\mathbf{Set}$ of sets and $\mathbf{Quiv}_\Lambda$ of quivers over a group $\Lambda$.

</details>

### [Quadratic elements and Witt classes of rank-one modular tensor categories](https://arxiv.org/abs/2612.04962)
*Harshit Yadav, Xingting Wang, Qing Zhang* · `math.QA` · arXiv:2612.04962v1 · relevance 0.20

- **In one sentence**: The paper extends the Eilenberg-Mac Lane classification of braided structures by quadratic forms to finite commutative group schemes in characteristic not two, and applies it to rank-one modular tensor categories in odd characteristic p, including their Witt classes.
- **In plain words**: This is a mathematical paper about a classification problem in abstract algebra: sorting the possible ways to "braid" certain structured collections of objects, which are modeled by representations of finite group-like algebraic objects. The authors show that these classes correspond to quadratic elements (a kind of algebraic function of degree two), and use this to sort out the simplest examples, called rank-one modular tensor categories, in prime-power dimensions p, p^2 and p^3.
- **Why it matters**: The classical Eilenberg-Mac Lane result is a standard tool, and extending it to group schemes in positive characteristic, where the usual tools behave differently, is a natural generalisation. The work may matter for the theory of modular tensor categories, which appear in quantum topology and related physics, but the text itself does not spell out such applications.
- **Background needed**: - Finite abelian groups and their representations (collections of symmetries acting on vector spaces).
- Braided structures: rules for swapping objects in a way consistent with composition; quadratic forms are the algebraic data that classify them in the classical setting.
- Group schemes and Hopf algebras: algebraic generalisations of groups, needed for positive characteristic p.
- Characteristic p: arithmetic in which adding p copies of a number gives zero, so familiar tools can fail.
- Witt vectors and Dieudonné theory: standard machinery for describing finite group schemes in characteristic p.
- Modular tensor categories and Witt equivalence: structured categories of objects from quantum algebra, and an equivalence relation between them. · level: research-level

<details><summary>Original abstract</summary>

The Eilenberg-Mac Lane theorem classifies braided structures on graded vector spaces over a finite abelian group by quadratic forms. We prove this theorem for finite commutative group schemes over an algebraically closed field of characteristic not two: gauge classes of braided structures on the representation category of the coordinate Hopf algebra correspond to its quadratic elements. When this algebra is local and the characteristic is $p>2$, Dieudonn\'e theory reduces nondegenerate braided structures, up to braided equivalence, to hermitian and skew-hermitian forms over division rings; we use this to classify them on the Frobenius kernels $\ker(F^n:W_n\to W_n)$ of the group scheme $W_n$ of truncated Witt vectors. We then study rank-one modular tensor categories in characteristic $p>2$. We show that such a category of Frobenius-Perron dimension $p^n$ is Witt trivial for even $n$ and Witt equivalent to the unique example of dimension $p$ for odd $n$, a class with no semisimple representative. Finally, we classify the prime rank-one modular tensor categories of dimensions $p$, $p^2$ and $p^3$.

</details>

## Number theory

### [Perfect powers with bases up to \(10^4\) in the Perrin and Padovan sequences](https://arxiv.org/abs/2612.06222)
*Youba Bagayoko, Cherif B. Deme, Bernadette Faye* · `math.NT` · arXiv:2612.06222v1 · relevance 0.19

- **In one sentence**: The paper solves the Diophantine equation U_n = y^k for the Padovan and Perrin sequences with k ≥ 2 and bases 2 ≤ y ≤ 10^4, finding no Perrin solutions and Padovan solutions 4, 9, 16 and 49.
- **In plain words**: This paper asks which numbers in two famous recurring number sequences, the Padovan and Perrin sequences, are perfect powers, meaning a whole number raised to a power like a square or cube (for example 9 = 3 squared). The authors search for these matches with bases up to 10,000. They report that the Perrin sequence has no such numbers, and the Padovan sequence has only four: 4, 9, 16 and 49.
- **Why it matters**: Questions of this kind, asking which terms of a famous sequence are perfect powers, are a classic part of number theory and connect to the broader study of Diophantine equations. The text does not say how the result relates to wider open problems, so its wider significance is unclear from this text alone.
- **Background needed**: - Sequence: a list of numbers generated by a fixed rule; here, Padovan and Perrin sequences each follow a three-term recurrence.
- Perfect power: a number of the form y^k, such as 8 = 2^3 or 25 = 5^2.
- Diophantine equation: an equation whose solutions are sought in whole numbers.
- Base y and exponent k: y is the number being raised to a power, k is the power (k at least 2).
- Bounded search: the result covers only bases up to 10,000, so it is a finite check within that range, not a proof for all bases. · level: research-level

<details><summary>Original abstract</summary>

Let \((P_n)_{n \geq 0}\) be the sequence of Padovan numbers and \((R_n)_{n \geq 0}\) the sequence of Perrin numbers. In this article, we solve the Diophantine equation \(U_n = y^k\), where \(U_n \in \{P_n, R_n\}\), \(k \geq 2\) and \(2 \leq y \leq 10^4\). We show that there are no solutions for the Perrin sequence, and the only solutions for the Padovan sequence are \(4, 9, 16\), and \(49\).

</details>

### [Rational Hodge splitting and Galois uniqueness for a Hulek-Verrill threefold](https://arxiv.org/abs/2612.04977)
*Yan Xiao, Zongai Wu* · `math.NT` · arXiv:2612.04977v1 · relevance 0.16

- **In one sentence**: The paper proves that the Calabi-Yau threefold at modulus -1/7 in a Hulek-Verrill family splits rationally into two Hodge planes whose Galois representations match level-14 newforms, thereby proving Dummigan's modularity conjecture for this model and showing the splitting is isolated at the prime 31.
- **In plain words**: The paper studies a specific shape of a six-dimensional geometric object, a Calabi-Yau threefold, that appears in string theory. At one particular parameter value, -1/7, the object's key internal structure splits cleanly into two pieces defined over the rational numbers, and each piece matches a known modular form, a kind of symmetric function from number theory. The authors also show that this splitting is special: at the prime 31, only this one parameter value has it among smooth rational parameters.
- **Why it matters**: It settles a conjecture by Dummigan for one concrete model and removes an assumption from an earlier theorem of Fu, so the modularity claim is now established rather than assumed. The text connects it to string theory's "attractor points" and to the idea that such rare points are governed by modular forms, but it does not claim wider consequences.
- **Background needed**: - Calabi-Yau threefold: a special kind of shape studied in algebraic geometry and string theory, with a cohomology (a set of invariant "holes" counted by linear algebra) that carries extra structure.
- Hodge splitting: decomposing that structure into pieces by type; here two planes.
- Rational (over Q): the splitting uses only fractions, not irrational numbers.
- Galois representation: a way to encode arithmetic symmetries of the number field, attached to the pieces.
- Modular form and newform: highly symmetric functions on the complex plane, with coefficients that encode counts; the level and weight label which one.
- L-function (LMFDB): a generating function whose data identifies such forms; LMFDB is an online database of them.
- Modularity conjecture: the claim that the geometric object is linked to a modular form.
- Prime-adic (31-adic) cohomology: the same structure studied modulo powers of a prime, used to test irreducibility. · level: research-level

<details><summary>Original abstract</summary>

Calabi-Yau threefolds with (3,0) and (0,3) parts of the middle cohomology spanning a plane over $\mathbb{Q}$ are special. In string theory they give rank-two attractor points, which are expected to be rare and to be governed by modular forms. In a quotient of the Hulek-Verrill family, numerical evidence singles out the fiber at $\varphi=-1/7$, and Dummigan conjectured its modularity. We prove that for complex modulus $\varphi=-1/7$ the middle cohomology splits over $\mathbb{Q}$ into two orthogonal Hodge planes. Their Galois representations are those of the level-14 newforms of weights four and two (14.4.a.a and 14.2.a.a in L-functions and modular forms database (LMFDB), the latter with a Tate twist). The splitting has a geometric origin: it comes from a transverse crossing of two curves in a larger family of Hulek-Verrill threefolds. This proves Dummigan's conjecture for this model, and it removes the modularity assumption from a theorem of Fu. We then show that the splitting is isolated at the prime 31. At most one smooth 31-adic parameter carries a Galois-stable splitting of this kind, so $-1/7$ is the only one. At every other smooth rational parameter, the 31-adic cohomology is absolutely irreducible.

</details>

## Algebraic geometry

### [From 5d Coulomb branch to isolated singularities: rank two and three SCFTs](https://arxiv.org/abs/2612.06085)
*Yi-Nan Wang* · `hep-th` · arXiv:2612.06085v1 · relevance 0.13

- **In one sentence**: The paper presents an algorithm that reconstructs the defining equations of isolated canonical threefold singularities from the Coulomb branch data (triple intersection numbers, divisor topology and gluing curves) of rank-two and rank-three 5d N=1 SCFTs arising from M-theory, and applies it to 64 rank-two and 264 rank-three cases.
- **In plain words**: This paper is about a link between certain physics theories in five dimensions and the shapes of geometric singularities, meaning points where a space is pinched or non-smooth. The authors give a step-by-step recipe that takes counting data from a resolved version of the space and works out the equations describing the pinched shape. They applied the recipe to 64 two-parameter and 264 three-parameter cases.
- **Why it matters**: Writing explicit equations for these singularities goes beyond the simple families that were previously handled (complete intersections and toric shapes), which may help link physical Coulomb branches to concrete algebraic objects. The text also mentions a partial analysis of Higgs branch dimensions, but how far this connects to wider results is not stated in the given text.
- **Background needed**: - SCFT: a quantum field theory with scale invariance and supersymmetry, here in five dimensions.
- M-theory: an eleven-dimensional theory whose geometric setups encode 5d field theories.
- Coulomb branch: the space of vacuum states of a gauge theory, here described geometrically.
- Canonical threefold singularity: a mild pinch point in a complex three-dimensional space.
- Crepant resolution: a smoothing-like replacement of the singularity that does not change its canonical class.
- Divisor, intersection numbers, gluing curves: surfaces inside the resolved space, counts of how they meet, and the curves where they join.
- Hilbert series: a generating function that counts independent polynomial functions by degree.
- Isolated singularity: one where the singular point is the only non-smooth point nearby.
- Higgs branch: another moduli space of the same physical theory. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we present an algorithm that derives, case by case, the equations of the isolated canonical threefold singularity of a 5d $\mathcal{N}=1$ superconformal field theory (SCFT) in M-theory from its Coulomb branch data, i.e. the triple intersection numbers and the topology of the compact divisors and their gluing curves of a crepant resolution. After flopping to a phase at zero mass, we choose a ray of its closed chamber on which a single divisor survives. Along this ray, the singularity degenerates to a cone over this divisor, whose Hilbert series follows from the triple intersection numbers and whose equations follow from the positions of the gluing curves and blown-up points. When no such ray is suitable, we instead use the diagonal ray, along which the singularity degenerates to the cone over the anticanonical model of the union of all compact divisors. If the resulting cone is not isolated, we deform it by higher-weight terms constrained by its blow-up to obtain an isolated singularity. Applying the algorithm to 5d SCFTs of rank two and three, we obtain explicit isolated singularity equations for 64 rank-two and 264 rank-three SCFTs, far beyond the cases of complete intersection and toric singularities. The crepant resolutions of these singularities do not have any compact 3-cycles, hence they correspond to actual 5d Coulomb branches. We give the flavor symmetries of the 5d SCFTs, as well as a partial analysis of Higgs branch dimensions of these SCFTs from the deformation of the isolated singularities.

</details>

### [Algebraic surfaces of general type with $p_g=2q-3$](https://arxiv.org/abs/2612.04806)
*Jiabin Du, Songbo Ling* · `math.AG` · arXiv:2612.04806v1 · relevance 0.10

- **In one sentence**: The paper proves that minimal surfaces of general type with p_g = 2q - 3 and q ≥ 6 contain an irrational pencil of genus at least two and satisfy K_S^2 = 8χ(O_S), and combined with earlier work by Mendes Lopes and Pardini, completes their classification.
- **In plain words**: This paper is about a particular family of shapes studied in algebraic geometry: smooth complex surfaces described by polynomial equations, sorted by a few numerical "invariants" that count their holes and independent functions. The authors show that surfaces in this family, when the irregularity is at least 6, must contain a special family of curves that vary continuously, and that their basic size measure is forced to a fixed value. Together with earlier results, this gives a complete list of such surfaces.
- **Why it matters**: Classifying surfaces by their invariants is a central goal of the field, and a complete answer for one family is a concrete step toward understanding the whole landscape. The text itself does not say which wider open problems this closes, so its broader significance is beyond what is stated here.
- **Background needed**: - Algebraic surface: a complex-dimension-two solution set of polynomial equations, viewed as a smooth geometric object.
- General type: a surface whose canonical bundle is "very positive"; these are the most complicated class of surfaces in the classification.
- Minimal surface: one with no (-1)-curves that could be contracted, i.e. a canonical representative of its birational class.
- Invariants: p_g (geometric genus, counting independent holomorphic 2-forms), q (irregularity, counting independent 1-forms), χ(O_S) (holomorphic Euler characteristic), K_S^2 (self-intersection of the canonical class).
- Noether-type inequalities relate these invariants; equality cases are the focus here.
- Pencil: a family of curves parametrized by a projective line; "irrational" means the base of the family is not a rational line, and "genus at least two" means the fibers are curves with at least two holes. · level: research-level

<details><summary>Original abstract</summary>

We prove that every minimal surface $S$ of general type with $p_g(S)=2q(S)-3$ and $q(S)\geq 6$ admits an irrational pencil of genus at least two and satisfies $K_S^2=8\chi(\mathcal{O}_S)$. Together with the work of Mendes Lopes and Pardini, we give a complete classification of minimal surfaces of general type with $p_g(S)=2q(S)-3$ and $q(S)\geq 6$.

</details>

## Topology

### [Lefschetz fibrations from $5$-manifolds to $3$-manifolds](https://arxiv.org/abs/2612.05876)
*Koki Iwakura* · `math.GT` · arXiv:2612.05876v1 · relevance 0.27

- **In one sentence**: The paper studies Lefschetz fibrations from closed, oriented, simply connected 5-manifolds to S^3 (in the sense of Zuddas) and proves that such a fibration exists exactly when the 5-manifold admits a spin^c structure, linking this to Geiges's work on contact structures.
- **In plain words**: The paper is about a way of describing a five-dimensional shape (a 5-manifold) by slicing it into simpler pieces that sit over a three-dimensional sphere, a bit like a fibre bundle with a few special singular points. The authors prove a clean yes-or-no criterion: a simply connected 5-manifold can be built this way exactly when it carries a spin^c structure, which is a kind of extra geometric bookkeeping on the shape. The text also notes that this connects to earlier work by Geiges on contact structures, which are a way of describing how a space is "twisted" in a constrained direction.
- **Why it matters**: It gives a precise topological condition that settles when this particular kind of fibration exists, and it offers a new viewpoint on the existence of contact structures on simply connected 5-manifolds. The text does not say how far this reaches beyond that setting, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, here in dimensions 3 and 5.
- Simply connected: every loop in the space can be shrunk to a point.
- Fibration: a space mapped onto a base so that the fibres (preimages of points) look alike, except at a few singular points.
- Lefschetz fibration: a fibration whose singular points are of a simple, controlled type.
- Spin^c structure: an extra choice of geometric data on a manifold that generalises spin structures and is needed for some constructions.
- Contact structure: a smooth field of planes that twists maximally, from contact geometry.
- Zuddas and Geiges: mathematicians who introduced this fibration notion and studied contact structures in this setting. · level: research-level

<details><summary>Original abstract</summary>

We focus on Lefschetz fibrations from $5$-manifolds to $3$-manifolds introduced by Zuddas. We prove that a closed, oriented, simply connected $5$-manifold admits a Lefschetz fibration into $S^3$ if and only if it admits a spin$^c$ structure. Together with the work of Geiges, this relation also gives a new perspective on the existence of contact structures on simply connected $5$-manifolds.

</details>

### [Persistent Homology of Full Flood Complexes](https://arxiv.org/abs/2612.05455)
*Marco Campos, William Ott* · `math.AT` · arXiv:2612.05455v1 · relevance 0.16

- **In one sentence**: The paper studies full Flood filtrations (where every point is a landmark) on finite point clouds in general position in R^d, showing their persistent homology equals Alpha persistence plus a relative term, with extra intervals confined to degrees 1 to d-2, and deriving a bottleneck bound and a generalized planar approximation guarantee for landmark Flood.
- **In plain words**: The paper concerns a method for describing the shape of a set of points in space by tracking holes and loops across scales, a standard tool in topological data analysis. The authors compare two such constructions, full Flood and Alpha, and find that the simple equivalence known in the plane does not hold in three dimensions, using a four-point example. They nonetheless show that the full Flood description splits into the Alpha description plus a correction term, and that the extra features can only appear in certain dimensions.
- **Why it matters**: Flood complexes are used to approximate the shape of large point clouds cheaply, so knowing exactly how they relate to the better-understood Alpha complex helps justify using them. The bottleneck bound and the extension of the planar guarantee to arbitrary dimensions give a measurable accuracy statement, though the text does not show how practical the bound is in applications.
- **Background needed**: - Point cloud: a finite set of points in space, such as sampled data.
- Simplicial complex: a combinatorial structure built from points, edges, triangles and higher analogues, used to model shape.
- Filtration and persistent homology: building complexes at growing scales and recording when topological features (components, loops, voids) appear and disappear, as intervals.
- Alpha complex: a construction based on the Delaunay triangulation that is exact for the shape of a point set.
- Flood complex: an approximation built from landmark points and a distance-based rule; "full" means every data point is used as a landmark.
- Delaunay fibers and discrete Morse theory: geometric and combinatorial tools for simplifying a complex while keeping its topology.
- Bottleneck distance: a standard way to measure how different two persistence diagrams are.
- General position: the points avoid degenerate arrangements, such as four points lying on a common circle or sphere. · level: research-level

<details><summary>Original abstract</summary>

The Flood complex was introduced to approximate the persistent homology of large point clouds in low ambient dimension. We study full Flood, where every point is also a landmark, for finite point clouds $X\subset\mathbb{R}^d$ in general position, with $d\ge2$. We give a four-point configuration in $\mathbb{R}^3$ showing that the planar homotopy equivalence between full Flood and Alpha does not extend to higher dimensions. Nevertheless, we prove that full Flood persistence splits naturally as the direct sum of Alpha persistence and the relative persistence of the pair, accounting for the additional intervals. Using the geometry of Delaunay fibers and discrete Morse theory, we prove that these additional intervals can occur only in degrees $1,\ldots,d-2$. We also derive a bottleneck bound from the filtration values on Delaunay fibers, together with a geometric upper bound. We use this bound to generalize the planar approximation guarantee for landmark Flood to point clouds of arbitrary dimension.

</details>

## Dynamical systems

### [Revisiting Machine Learning for Koopman Operator Methods](https://arxiv.org/abs/2612.06148)
*Jo\~ao B\"oger, Oskar Bohn Lassen, Niccol\`o Zagli et al.* · `nlin.CD` · arXiv:2612.06148v1 · relevance 0.08

- **In one sentence**: The paper shows that the two common ways of predicting with a learned Koopman operator (matrix-power propagation versus reprojecting states through observables) can diverge, and compares fixed and learned observable dictionaries on seven dynamical systems under a common validation protocol.
- **In plain words**: Scientists often model complicated, changing systems by finding a set of measurements under which the behaviour looks linear, then predicting forward in that simpler space. This paper argues that low prediction error alone does not show the simpler description is actually good, because there are two different ways to make predictions and they can disagree. The authors compare hand-picked and learned measurement sets on seven test systems and find that no single family is consistently best.
- **Why it matters**: It cautions against judging learned Koopman models by prediction error alone and suggests reporting the prediction method, closure checks and spectral tests together. Its relevance beyond this subfield is not established by the text.
- **Background needed**: - Koopman operator: a way of turning nonlinear dynamics into linear evolution acting on functions (called observables) of the state.
- Observables / dictionary: a chosen set of functions of the state; a finite dictionary gives a finite-dimensional approximation.
- Koopman matrix: the linear map, estimated from data, that advances the observables one step.
- Reprojection: mapping a predicted observable vector back to a state and then re-computing observables, which uses a nonlinear update rather than the full matrix.
- Closure / invariance: whether the observable space is approximately preserved by the dynamics; checked with residuals.
- Spectrum (eigenvalues): the characteristic rates and frequencies of the linear model, compared against known values where available.
- Test systems named include Lorenz and Rössler, standard chaotic-system benchmarks. · level: research-level

<details><summary>Original abstract</summary>

Koopman operator methods describe nonlinear dynamics through linear evolution in a space of observables, increasingly learned from data. Yet low prediction error alone does not establish a useful finite-dimensional Koopman representation. In particular, propagating observables with the Koopman matrix and reprojecting each predicted state back into observable space define different predictors: the latter iterates a nonlinear state-update map and does not use the full matrix. Accurate reprojected predictions can therefore arise without an approximately invariant observable space, while the spectrum of the learned matrix may not characterize the predictor actually used. We formalize this distinction by deriving how the two protocols diverge and separating the roles of state-map regression and observable-space closure in the standard training objective. We compare fixed polynomial and radial-basis dictionaries with learned multilayer-perceptron and mixed-function dictionaries at matched dimensions, with a common validation-based selection on seven dynamical systems. Under matrix-power prediction, the best learned dictionaries (trained with the one-step closure loss) and the best fixed ones perform similarly, with errors differing by less than a factor of two and no family consistently dominant. Under reprojection, rankings vary across systems: learned dictionaries lead in several cases, while a tensor-product polynomial dictionary (up to coordinate degree two) matches the best learned models for the Lorenz and R\"ossler systems. Where Koopman eigenvalues are known independently, no dictionary family reproduces them consistently better, emphasizing that prediction errors should be reported alongside the prediction protocol, closure residuals and spectral tests in a stated function space.

</details>

### [Wasserstein Distance Between Equilibrium States and Dynamical Cohomology](https://arxiv.org/abs/2612.05942)
*Thomas Aloysius O'Hare* · `math.DS` · arXiv:2612.05942v1 · relevance 0.08

- **In one sentence**: For subshifts of finite type and Anosov diffeomorphisms, closeness of equilibrium states in Wasserstein distance is shown to force the underlying potentials to be close to cohomologous modulo constants, and combined with the EKP inequality this yields quantitative control of potentials whose equilibrium states have nearly maximal entropy.
- **In plain words**: This paper studies chaotic, deterministic systems that evolve in time, such as shifts of symbol sequences and certain smooth maps of surfaces or manifolds. It looks at "equilibrium states," which are the long-run statistical patterns these systems settle into, and asks how close two such patterns must be if the rules that generate them are close. The authors show that when the patterns are close in the Wasserstein sense (a way of measuring how far apart two distributions are by the cost of moving mass between them), the underlying rules must be close to being equivalent up to a constant shift.
- **Why it matters**: The result gives a quantitative link between how statistical patterns of a system change and the structure of the rule behind them, which is a basic question in the study of chaotic systems. The text does not say how far the results reach beyond the two classes of systems named, so the wider significance is uncertain from this summary alone.
- **Background needed**: - Dynamical systems: rules that repeatedly update a state over time, here chaotic and deterministic.
- Subshift of finite type: a system of infinite symbol sequences where allowed transitions are restricted by a finite list of forbidden patterns.
- Anosov diffeomorphism: a smooth, reversible map of a space that stretches and squeezes in fixed directions, giving chaotic behaviour.
- Potential (potential function): a function that weights how likely each pattern is; it determines an equilibrium state.
- Equilibrium state: the stable statistical pattern selected by a potential, balancing energy against entropy.
- Metric entropy: a measure of how unpredictable the system's orbits are, per unit time.
- Cohomologous: two potentials differ only by a term that averages out over orbits; "modulo constants" allows an additional constant shift.
- Wasserstein distance: a way to compare two probability distributions by the minimal cost of rearranging one into the other.
- EKP inequality: a bound relating entropy to the potential, named after its authors; the text does not spell out its form. · level: research-level

<details><summary>Original abstract</summary>

For subshifts of finite type and Anosov diffeomorphisms, we prove that equilibrium states which are close in the Wasserstein sense must correspond to potentials which are close to cohomologous modulo constants. Together with the EKP inequality, this shows that potentials whose equilibrium states have nearly maximal metric entropy are quantitatively close to being cohomologous to constants.

</details>

## Combinatorics

### [A proof of the Ota-Sanka conjecture on Hamilton cycles](https://arxiv.org/abs/2612.05315)
*Ao Fan, Ruifang Liu* · `math.CO` · arXiv:2612.05315v1 · relevance 0.24

- **In one sentence**: The paper proves the Ota-Sanka conjecture that every 3/2-tough 2K2-free graph of order at least three has a Hamilton cycle, a threshold shown to be sharp by Chvátal's split-graph construction.
- **In plain words**: The paper is about graphs, which are networks of points joined by lines, and whether a route can pass through every point exactly once and return to its start. It concerns a particular class of such networks and asks how robust a network must be to guarantee that route exists. The authors prove a conjecture stating that a specific robustness level, 3/2, is enough for this class.
- **Why it matters**: Hamilton cycles are a classic question in graph theory, and this result settles a sequence of progressively smaller toughness bounds for one graph class. The text shows the bound 3/2 is best possible, since Chvátal's example has toughness just under 3/2 with no Hamilton cycle, so the result is tight for this class; its wider relevance beyond this class is not discussed in the text.
- **Background needed**: - Graph: points (vertices) joined by lines (edges).
- Hamilton cycle: a closed loop visiting every vertex exactly once.
- Toughness: a measure of how much a graph falls apart when vertices are removed; higher means more robust. Roughly, removing k vertices leaves at most about k/t pieces.
- 2K2-free: the graph has no pair of disjoint edges that are not joined to each other by any other edge.
- Split graph: vertices split into a clique (all mutually connected) and an independent set (no edges among them).
- Conjecture: a proposed statement not yet proven; here the paper proves it. · level: research-level

<details><summary>Original abstract</summary>

For $2K_2$-free graphs of order at least three, Broersma, Patel and Pyatkin [J. Graph Theory, 2014] proved that $25$-toughness guarantees a Hamilton cycle. Shan [J. Graph Theory, 2020] lowered the toughness bound to $3$. Ota and Sanka [J. Graph Theory, 2022] further reduced the toughness bound from $3$ to $2.$ For each integer $\ell\ge1$, Chv\'atal constructed a split graph $G_\ell$ with toughness $\frac{3\ell}{2\ell+1}$ and no Hamilton cycle, implying that the toughness bound is at least $3/2.$ Therefore, Ota and Sanka [J. Graph Theory, 2022] conjectured that every $3/2$-tough $2K_2$-free graph of order at least three has a Hamilton cycle. In this paper, we completely confirm the Ota-Sanka conjecture.

</details>

### [The polyhedra with given automorphism group and minimal number of vertices](https://arxiv.org/abs/2612.05817)
*Riccardo W. Maffucci* · `math.CO` · arXiv:2612.05817v1 · relevance 0.15

- **In one sentence**: For each attainable automorphism group of a 3-connected planar graph (polyhedron), the paper determines the minimum number of vertices and constructs all polyhedra achieving it.
- **In plain words**: The paper studies 3D shapes that look like polyhedra (solid shapes whose corners and edges form a network that cannot be pulled apart without breaking). It asks: if a polyhedron has a given set of symmetries, what is the fewest corners it can have? For every symmetry pattern that is possible at all, the authors give that minimum and list every shape that reaches it.
- **Why it matters**: The question links symmetry (group theory), the geometry of shapes on a sphere, and the structure of networks, which is why the authors describe it as an interplay between these areas. The text is a short abstract, so I cannot say how widely the results will be used beyond this topic.
- **Background needed**: - Graph: a set of points (vertices) joined by lines (edges).
- Planar graph: one that can be drawn on a flat plane or sphere without edges crossing.
- 3-connected: removing any two vertices leaves the graph in one piece; for polyhedra this means the shape is a sturdy, convex-like solid.
- Automorphism group: the set of ways to relabel the vertices that keep the connections unchanged, i.e. the shape's symmetries.
- Attainable group: a symmetry group that some polyhedron can actually have.
- Spherical geometry: geometry on the surface of a ball, used to place symmetries of a shape. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a polyhedron (planar, $3$-connected graph) with $p$ vertices, and automorphism group $\text{Aut}(G)$. For every attainable $\text{Aut}(G)$, we find the minimal $p$, and construct all corresponding solutions $G$. The nature of this problem creates an interesting interplay between spherical geometry, abstract algebra, and graph theory.

</details>

## Numerical analysis

### [An Elman-type bound for flexible GMRES](https://arxiv.org/abs/2612.06045)
*Stefan G\"uttel, Lauri Nyman* · `math.NA` · arXiv:2612.06045v1 · relevance 0.14

- **In one sentence**: The paper extends Elman's field-of-values convergence bound to flexible GMRES, showing geometric convergence when variable preconditioners stay close to a fixed reference preconditioner, with explicit error tolerances.
- **In plain words**: Large systems of linear equations, the kind that arise in simulations, are often solved by an iterative method that improves a guess step by step. This paper studies a version of such a method (FGMRES) that allows the helper step used at each iteration to vary slightly, which is common in practice but has had weaker mathematical guarantees. The authors show that if each helper step is applied accurately enough to a fixed reference helper, the method still shrinks its error at a steady geometric rate.
- **Why it matters**: Practitioners use FGMRES widely, so having provable convergence guarantees when the helper step is inexact is useful for trusting such solvers. The text does not indicate applications beyond the numerical experiments it reports, so the practical reach is unclear from this summary alone.
- **Background needed**: - Linear systems Ax = b: the problem of finding unknowns that satisfy a set of linear equations.
- Iterative solvers: methods that start from a guess and refine it repeatedly, rather than solving directly.
- GMRES: a standard iterative solver for non-symmetric systems that builds its answer from a growing search space.
- Preconditioner: a helper operation that transforms the system so the solver converges faster.
- Flexible GMRES (FGMRES): a GMRES variant that lets the preconditioner change from step to step.
- Field of values and Elman's bound: a classical way to bound how fast GMRES converges, using a geometric region associated with the matrix.
- Geometric convergence: the error shrinks by a fixed fraction each iteration. · level: research-level

<details><summary>Original abstract</summary>

Flexible GMRES (FGMRES) is an iterative solver for systems of linear equations with inexact or iterative preconditioning. Despite its widespread use, rigorous convergence guarantees for FGMRES remain limited compared with those available for standard GMRES. We extend the classical field-of-values convergence bound of Elman to FGMRES when the variable preconditioners approximate a fixed reference preconditioner. We prove that sufficiently accurate applications of the reference preconditioner guarantee geometric convergence of FGMRES. We also provide explicit bounds on the admissible preconditioning errors and characterize the sharpest guaranteed contraction factor obtainable within our framework. Numerical experiments illustrate the theoretical findings and demonstrate the benefits of controlling the variation among the preconditioners.

</details>

### [Simulation and Inference of Gaussian Whittle--Mat\'ern Fields with Spatially Varying Smoothness](https://arxiv.org/abs/2612.05980)
*Hamza Ruzayqat, Wenyu Lei, David Bolin et al.* · `stat.CO` · arXiv:2612.05980v1 · relevance 0.12

- **In one sentence**: The paper analyzes finite element approximations of Whittle–Matérn Gaussian fields whose smoothness varies in space, proves a covariance convergence rate on graded meshes, and uses tile and hierarchical low-rank matrix methods to make likelihood evaluation scalable for Bayesian spatial models.
- **In plain words**: The paper studies random spatial patterns, such as temperature across a map, where how smooth the pattern is can change from place to place. The authors build a numerical model of these patterns, prove how accurate their computational approximation becomes as the mesh is refined, and use compressed matrix methods so the calculations stay feasible on large data. They test the method on synthetic examples with irregular shapes and sharp smoothness changes, then apply it to ERA5 skin temperature data with about 26,000 observations across eight regions.
- **Why it matters**: Spatial statistics often assumes smoothness is the same everywhere, which can be unrealistic for geophysical data. The text shows a theoretical convergence result plus a real-data application, but its practical impact beyond the reported experiments is not something the text establishes.
- **Background needed**: - Gaussian field: a random function over space where any set of values follows a bell-shaped joint distribution.
- Matérn/Whittle field: a common family of such fields, where a smoothness parameter controls how rough or smooth the pattern looks.
- Stochastic PDE: a differential equation with random noise driving it; here the fractional order sets smoothness.
- Finite element method: approximating a continuous problem by piecewise polynomials on a mesh; accuracy improves as the mesh is refined.
- Covariance kernel: a function describing how correlated values are at two locations.
- Low-rank matrix compression: approximating large dense matrices with simpler pieces to save memory and time.
- Likelihood: the probability of observed data under a model, used to fit parameters. · level: research-level

<details><summary>Original abstract</summary>

We consider Whittle--Mat\'ern Gaussian fields with spatially varying smoothness. The fields solve a fractional-order stochastic partial differential equation driven by white noise and governed by a variable-order integral operator with a heterogeneous Bessel-type kernel. We prove that, on suitably graded meshes, the finite element covariance kernel converges at the rate $h^{\min(4\underline s \, -d/2,\,p+1)-\varepsilon}$, where $\underline s \,$ is the minimum fractional order and $p$ is the finite element polynomial degree. To address the computational challenges posed by the dense matrices arising in this formulation, we exploit low-rank structure through tile low-rank and hierarchical low-rank representations of the discretized operator. We also develop a scalable method for evaluating the likelihood when these fields are used as latent spatial processes in Bayesian models for heterogeneous spatial data. Numerical experiments verify the predicted convergence rates and assess the method on irregular geometries and in the presence of sharp changes in smoothness across interfaces. To illustrate the method in practice, we apply the model to ERA5 skin temperature data over a continental-scale domain with $\sim 26,000$ observations and eight regions, estimating region-dependent smoothness, inverse range, scale, and noise parameters.

</details>

## Logic and foundations

### [A proof-theoretic generalization of the Logic of Proofs to sequent calculus](https://arxiv.org/abs/2612.05405)
*Ren-June Wang* · `math.LO` · arXiv:2612.05405v1 · relevance 0.08

- **In one sentence**: The paper introduces LGP(S4), a version of Artemov's Logic of Proofs whose proof terms track Gentzen-style sequent proofs, gives a cut-free sequent calculus for it, and shows it is decidable and realizes S4 rule by rule.
- **In plain words**: This work is about formal logic: making precise what it means for a logic to talk about its own proofs. The authors build a new system in which the labels attached to statements record the structure of a proof written in a step-by-step "sequent" style, rather than the more common style of chains of axioms. The text reports that this system has useful structural properties, that questions about it can be settled by a mechanical procedure, and that ordinary S4 proofs can be translated step by step into it.
- **Why it matters**: The paper connects proof theory (how proofs are structured) with modal logic (reasoning about necessity), two areas where proof-internalization results are of technical interest. The text does not claim wider applications, and its significance beyond these logic communities is unclear from the abstract alone.
- **Background needed**: - Modal logic: logic extended with operators such as "necessarily" and "provable"; S4 is a standard modal logic often read as describing provability.
- Logic of Proofs (LP): Artemov's system where formulas can be prefixed by terms representing proofs.
- Hilbert-style vs. Gentzen-style proofs: Hilbert-style proofs are chains of axioms and inference rules; Gentzen-style (sequent) proofs manipulate sequents, i.e. structured assertions of premises and conclusions.
- Cut-free: a proof system without the "cut" rule, which allows a detour through an intermediate lemma; cut-free systems are easier to analyse.
- Subformula/subterm property: every formula or term appearing in a proof is built from pieces of the conclusion.
- Decidability: there is an algorithm that always determines whether a formula is provable.
- Internalization/realization: a logic can express statements about its own proofs, and proofs in one system are mapped to proof terms in another. · level: research-level

<details><summary>Original abstract</summary>

We introduce $\mathsf{LGP(S4)}$, in which proof terms correspond to Gentzen-style sequent proofs, in contrast to Artemov's Logic of Proofs $\mathsf{LP}$, whose proof terms we read as reflecting the structure of Hilbert-style proofs. Our proof system, $\mathcal{G}\mathsf{LGP(S4)}$, is a cut-free Gentzen-style sequent system, consisting of rules operating on sequents carrying terms that encode the structure of their proofs. We show that $\mathcal{G}\mathsf{LGP(S4)}$ enjoys the subformula and subterm properties, and prove the decidability of $\mathsf{LGP(S4)}$. Furthermore, $\mathsf{LGP(S4)}$, like $\mathsf{LP}$, internalizes its own proofs and realizes $\mathsf{S4}$, both in strengthened forms. In particular, we demonstrate that cut-free $\mathsf{S4}$ sequent proofs can be realized directly, rule by rule, by proofs in $\mathcal{G}\mathsf{LGP(S4)}$. This realization process readily extends to $\mathsf{LGP}$ counterparts of other modal logics and their sublogics, including their intuitionistic and substructural variants.

</details>

### [Feasible Proofs of the Lov\'asz Local Lemma](https://arxiv.org/abs/2612.04782)
*Om Swostik Mishra, Dimitrios Tsintsilidas* · `cs.CC` · arXiv:2612.04782v1 · relevance 0.07

- **In one sentence**: The paper formalises several versions of the Lovász Local Lemma and its Moser-Tardos algorithmic proof inside weak fragments of bounded arithmetic (APC_1, APC_2, PV_1, VNC^2), mapping how randomness, slack, and parallelism affect the proof strength needed.
- **In plain words**: The Lovász Local Lemma is a tool that says when many "bad" events, each depending on only a few random choices, can all be avoided at once. This paper asks how hard it is to prove the lemma and its constructive algorithms using limited logical systems that model feasible, polynomial-time reasoning. The authors show which versions can be proved in which of these systems, and how the amount of slack in the conditions and the use of randomness or parallel computation change what is needed.
- **Why it matters**: It connects a classic probabilistic combinatorics result to proof complexity, asking which mathematical arguments can be carried out with only efficient reasoning. The text does not show wider impact beyond this proof-theoretic comparison, and the precise significance to other areas is not stated.
- **Background needed**: - Lovász Local Lemma: a probabilistic criterion guaranteeing that a set of weakly dependent bad events can be avoided simultaneously.
- Moser-Tardos theorem: a simple randomised resampling algorithm that finds such an assignment efficiently.
- Bounded arithmetic: a family of formal logical theories whose provable statements correspond to feasible (polynomial-time) reasoning; theories such as PV_1, APC_1, APC_2 and VNC^2 are weaker or stronger members.
- Proof complexity: the study of how long or how strong a proof must be, and which theory is needed to prove a statement.
- k-CNF formulas: Boolean formulas in conjunctive normal form with clauses of at most k literals, a standard source of LLL instances.
- Slack: extra room in the LLL condition beyond the bare threshold. · level: research-level

<details><summary>Original abstract</summary>

We study feasible proofs of the Lov\'asz Local Lemma (LLL) in the framework of Bounded Arithmetic. Our main result resolves an open problem of L\^e by formalising the Moser-Tardos theorem in the theory $\mathsf{APC}_1$, under the standard LLL condition, for instances in which the conditional probabilities of the bad events can be computed efficiently, such as those arising from $k$-CNF formulas. For such instances, our proof moreover yields a deterministic polynomial-time many-one reduction of the LLL good-assignment search problem to a single instance of $\mathsf{LossyCode}$. For bad events given only by their indicator circuits, we formalise the general Moser-Tardos theorem in $\mathsf{APC}_2$, using Je\v{r}\'abek's approximate counting by hashing. We also formalise several variants of the LLL under stronger hypotheses or in more restricted settings within weaker theories. In $\mathsf{PV}_1$, we formalise the Chandrasekaran-Goyal-Haeupler algorithm under constant exponent slack, as well as the deterministic Moser-Tardos construction for fixed dependency degree and fixed multiplicative slack. In $\mathsf{VNC}^2$, we formalise the Haeupler-Harris parallel construction with a single maximal-independent-set computation in the symmetric atomic-event setting. Together, these results give a proof-theoretic comparison of randomised, deterministic, and parallel forms of the LLL, and show how slack and algorithmic structure affect the strength of the theory needed to prove them.

</details>

## Mathematical physics

### [Torsion, quadratic refinements and covers in four-dimensional gauge theory II: Crane--Yetter invariants of pointed categories and torsion backgrounds](https://arxiv.org/abs/2612.04424)
*Louis Hugo Brewis* · `math.AG` · arXiv:2612.04424v1 · relevance 0.13

- **In one sentence**: The paper expresses the Pontryagin square on Z_N-valued two-classes of a four-manifold through the linking matrix of its Kirby diagram, and uses this to identify the Crane–Yetter invariant of cyclic pointed ribbon categories with a Z_N two-form gauge theory with discrete theta angle, thereby settling the Bärenz–Barrett factorisation conjecture in that setting.
- **In plain words**: This is a follow-up to an earlier paper on a family of quantum-style invariants of four-dimensional shapes (manifolds). It compares two ways of computing such an invariant, one from an algebraic structure called a pointed ribbon category and one from a physics model of a discrete gauge field, and shows they agree. The authors also work out a case the earlier conjecture left open, and examine how a related "torsion" background field shifts the result when the theory would otherwise vanish.
- **Why it matters**: The work checks a specific conjecture about how topological invariants factor, and it fills in a case that was previously unresolved. It is mainly of interest to specialists in topological quantum field theory and four-manifold topology; its wider connections are not spelled out in the text.
- **Background needed**: - Four-manifold: a closed, oriented shape of four dimensions, described here by a Kirby diagram (a drawing of linked circles that encodes how to build it).
- Topological invariant: a number computed from a shape that does not change under smooth deformation.
- Pontryagin square: a refined way of multiplying classes of a space with coefficients in Z_N, a standard topological tool.
- Linking matrix: a table of integers recording how the circles in a Kirby diagram link.
- Pointed ribbon category: a simple algebraic structure whose objects are labelled by group elements, used to build invariants.
- Crane–Yetter invariant: a state-sum invariant of four-manifolds built from such a category.
- Two-form gauge theory with discrete theta angle: a lattice-style physics model with a Z_N field and a discrete parameter; the theta angle weights its contribution.
- Bockstein: a standard operation that measures whether a class lifts from Z_N to a larger coefficient group.
- Spin-Z_N structure: extra geometric data on a manifold needed to define the theory. · level: research-level

<details><summary>Original abstract</summary>

For a closed oriented smooth four-manifold given by a Kirby diagram we express the Pontryagin square on $H^2(X;\mathbb{Z}_N)$, including the classes with non-zero Bockstein, through the linking matrix of the 2-handles. As a consequence, the Crane--Yetter invariant of the pointed ribbon category $\mathcal{C}(\mathbb{Z}_N,q)$, in the form given by B\"arenz and Barrett, equals the partition function of the $\mathbb{Z}_N$ two-form gauge theory with discrete theta angle. Together with the closed evaluation of that partition function in Paper I, this proves the factorisation conjecture of B\"arenz and Barrett for all cyclic pointed categories and their orthogonal sums, and evaluates the case the conjecture leaves open: if the symmetric centre contains a fermion, its invariant is $|H^1(X;\mathbb{Z}_g)|$ on manifolds with a Spin-$\mathbb{Z}_N$ structure and zero on all others. We then explain why only degree two carries weights, and show that degree one couples to degree two through the Bockstein as a background field in the reduced torsion classes. With such a background the vanishing of the theory at degenerate levels becomes a shift: for even intersection form exactly one class of torsion backgrounds gives a non-zero sum.

</details>

### [Double-copy asymptotic symmetries I: in the critical dimension](https://arxiv.org/abs/2612.04631)
*Federico Manzoni* · `hep-th` · arXiv:2612.04631v1 · relevance 0.12

- **In one sentence**: Constructs the convolutional double-copy of massless p-form gauge theories in the critical dimension D = 2p+2, decomposes the resulting bi-form into irreducible mixed-symmetry components, and analyses their fall-offs and asymptotic charges via the method of regions.
- **In plain words**: This paper studies a way of combining two copies of a simple field theory (p-form gauge fields, which generalise electromagnetism) to produce a new, more complicated field. The authors find that, in one specific number of spacetime dimensions, this combined object always contains gravity, or its dual, in the sense of on-shell gravitational degrees of freedom. They also describe how the combined field decays far away and what conserved "charges" it carries at infinity.
- **Why it matters**: The claim that two p-form gauge theories together yield dual gravity links gauge theory, gravity and asymptotic symmetries at null infinity, which is of interest to researchers working on the double-copy program and on BMS-type symmetries. The text is a summary-level abstract, so I cannot judge how far the results extend beyond the stated cases.
- **Background needed**: - Gauge theory: a physical theory with redundant descriptions, such as electromagnetism. A p-form is a generalisation of a vector potential to objects with p indices.
- Double-copy: a construction that builds gravity-like theories out of products of gauge theories.
- Critical dimension: the single spacetime dimension D = 2p+2 where the construction works as described.
- Lorenz gauge: a common choice of gauge (redundancy fixing) for the fields.
- Mixed-symmetry fields: fields whose indices are only partly symmetric; they split into irreducible pieces.
- Asymptotic charges and BMS supertranslations: conserved quantities defined at the edge of spacetime (null infinity) tied to symmetries of gravity.
- Fall-off and polyhomogeneous expansion: how a field decays with distance and its expansion in powers and logarithms of that distance.
- Method of regions: a technique from asymptotic analysis for evaluating integrals in limits. · level: research-level

<details><summary>Original abstract</summary>

We investigate the convolutional double-copy of massless $p$-form gauge theories in the critical dimension $D_c = 2p+2$. Starting from two single-copy \(p\)-form fields in Lorenz gauge, together with a biadjoint spectator scalar, we construct the double-copy bi-form $ \mathfrak{DC}_{p;p} := C_p \circ \Phi^{-1} \circ \widetilde C_p$ and we decompose it into a tower of irreducible components. Thus the double-copy of two $p$-forms produces a multiplet containing a $2p$-form, a family of two-column mixed-symmetry fields and trace descendants. Specifically, the double-copy multiplet always contains either the graviton or the graviton's dual field and thus always contains on-shell gravitational degrees of freedom. Hence in this sense "$p$-form gauge $\times$ $p$-form gauge $=$ dual gravity". Using the method of regions, we compute the fall-offs of the double-copy field and the corresponding polyhomogeneous expansions of the gauge parameters; both are inherited directly from the single-copy data. We show that the asymptotic charges associated with the projected double-copy fields are controlled by a universal object: a "field strength" for the double-copy field. Our results provide a systematic construction of finite $\mathcal{O}(1)$ and non-vanishing asymptotic charges for hook and window mixed symmetry fields consistent with the asymptotic charges of form gauge fields, $\text{BMS}_4$-supertranslations and generalizing the Curtright (2,1) field asymptotic charges.

</details>

## Optimization and control

### [Contributions to solving optimization and optimal control problems subject to stochastic disturbances using neural networks](https://arxiv.org/abs/2612.05493)
*Ange Valli* · `math.OC` · arXiv:2612.05493v1 · relevance 0.19

- **In one sentence**: A thesis on solving optimization and optimal control problems under uncertainty, using copula-based chance constraints, ODE-based KKT solvers, recurrent neural network duplexes for distributionally robust geometric programs, and physics-informed neural networks for initial- and two-point boundary-value problems.
- **In plain words**: This thesis is about finding the best way to make decisions when some of the inputs are random, such as weather or equipment wear, and the rules must still hold with high probability. The author compares two ways of handling these chance-constrained control problems, and develops neural-network methods that solve such problems and related differential-equation problems. The text reports that the methods come with theoretical convergence guarantees for one class of problems and that efficiency was tested numerically on large systems, but it does not give the specific results.
- **Why it matters**: Decision-making under uncertainty appears in engineering, energy, and finance, so methods that are both reliable and fast to compute are of practical interest. The text gives little detail on how the methods perform against existing alternatives, so its broader significance is unclear from this summary alone.
- **Background needed**: - Optimization: choosing the best value of variables subject to rules (constraints).
- Optimal control: choosing inputs over time to steer a system, such as a vehicle or chemical process, to a goal.
- Chance constraint: a rule that must be satisfied with at least some stated probability, not always.
- Copula: a mathematical tool describing how random quantities are related to one another, separately from their individual spreads.
- Karush-Kuhn-Tucker (KKT) conditions: a set of equations that characterize optimal points in constrained optimization.
- Ordinary differential equation (ODE): an equation describing how a quantity changes over time.
- Recurrent neural network: a neural network whose internal state evolves over time, used here as a solver.
- Physics-informed neural network: a neural network trained to satisfy a differential equation directly.
- Partial differential equation discretized in space: a system of many ODEs obtained by describing a spatially varying quantity at a grid of points. · level: research-level

<details><summary>Original abstract</summary>

This thesis develops methods for solving optimization and optimal control problems under uncertainty. It compares direct and indirect methods for chance-constrained optimal control, using copulas to capture dependence among uncertain parameters. It also uses the Karush-Kuhn-Tucker conditions to derive solvers for optimization problems based on ordinary differential equations (ODEs). A neurodynamic duplex of recurrent neural networks solves distributionally robust joint chance-constrained geometric optimization problems, with theoretical guarantees of global convergence to an optimal solution. Physics-informed neural networks are used to solve initial-value and two-point boundary-value problems. Their computational efficiency is evaluated numerically on high-dimensional ODE systems obtained by spatially discretizing partial differential equations.

</details>

### [A Lagrangian Framework with Faster Ergodic and Nonergodic Convergence Rates for Convex Optimization](https://arxiv.org/abs/2612.04964)
*Bosen Zhang, Haiming Song, Xiaowei Pang et al.* · `math.OC` · arXiv:2612.04964v1 · relevance 0.16

- **In one sentence**: A unified Lagrangian (penalty-based saddle-point) framework for linearly constrained convex optimization that gives ergodic and nonergodic convergence bounds driven by a prescribed growth sequence, with polynomial and geometric rates available under conditions on the primal updates.
- **In plain words**: The paper studies a standard kind of math problem: finding the best solution to a minimization task when the answer must also satisfy a set of linear rules. The authors build one general method, controlled by a chosen sequence of growing numbers, and prove how quickly its outputs approach the right answer and how well they meet the rules. They report that, with suitable choices, the error can shrink at faster-than-usual rates, though these results depend on being able to compute each update in a specific way.
- **Why it matters**: Faster convergence rates for constrained optimization matter for many computational tasks such as sparse signal recovery, which the paper's test problems illustrate. The text reports only numerical comparisons on two problem types, so its practical advantage beyond those cases is not established here.
- **Background needed**: - Convex optimization: minimizing a "bowl-shaped" function, where any local best point is a global best.
- Linear constraints: the solution must satisfy equations or inequalities of the form Ax = b.
- Lagrangian and saddle point: a way of folding constraints into the objective using multiplier variables; the solution is a balance point of a min-max problem.
- Penalty and proximal terms: extra added terms that push the iterates toward feasibility and keep steps stable.
- Convergence rate O(1/N): the error after N steps shrinks roughly in proportion to 1/N; polynomial O(N^-p) and geometric (exponential) O((1+η)^-N) rates are faster.
- Ergodic vs. nonergodic: ergodic refers to a weighted average of past iterates; nonergodic refers to the last iterate itself.
- Feasibility residual: how far a point is from satisfying the constraints. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified Lagrangian framework for solving linearly constrained convex optimization problems and analyzing both ergodic and nonergodic convergence rates. The framework is formulated through a weak primal variational inequality, with the penalty, proximal, and averaging parameters determined by a prescribed growth sequence $\{s_k\}$. Under convexity, the existence of a saddle point, and the required primal-map condition, we establish separate bounds for the absolute objective error and feasibility residual. These bounds are of order $\mathcal{O}(s_N^{-1})$ at the weighted averaged output and $\mathcal{O}(s_{N-1}^{-1})$ at the last primal iterate, under their respective parameter schedules. The analysis also derives boundedness of the multiplier sequence directly from an energy estimate. Neither strong convexity nor smoothness of the objective function is required. Appropriate parameter choices recover the classical $\mathcal{O}(N^{-1})$ rate and yield polynomial rates $\mathcal{O}(N^{-p})$ for every fixed $p\geq 1$, as well as geometric rates $\mathcal{O}((1+\eta)^{-N})$ for fixed $\eta>0$. These guarantees are measured in outer iterations; the faster rates involve growing penalty parameters and remain conditional on computing primal updates that satisfy the prescribed variational inequality. Numerical experiments on basis pursuit and nonnegative quadratic programming compare the proposed parameter schedules with existing accelerated methods and illustrate the effects of parameter growth and output selection on accuracy, iteration counts, and elapsed time.

</details>

## Statistics theory

### [Interaction and Minimax Rates in Differentially Private Vertical Federated Linear Regression](https://arxiv.org/abs/2612.06230)
*Arnab Auddy, T. Tony Cai, Abhinav Chakraborty* · `math.ST` · arXiv:2612.06230v1 · relevance 0.10

- **In one sentence**: The paper gives differentially private estimators and matching minimax risk bounds for vertical federated linear regression across two servers, comparing non-interactive and two-message interactive protocols with unequal block dimensions and privacy budgets.
- **In plain words**: The paper studies how two organizations can jointly fit a linear regression model when each holds different information about the same people, and neither wants to reveal individual records. One server holds the outcome and some predictors, the other holds the remaining predictors, and privacy protection is applied to each person's record. The authors design estimators, prove how accurate they can be at best, and show that letting the two sides exchange messages in two rounds can reduce how much accuracy depends on the number of variables.
- **Why it matters**: Privacy-preserving analysis of data split across institutions is a practical concern in health and other fields, and the paper's claim that interaction can make consistent estimation possible where one-shot protocols cannot is a specific, checkable statement. The text does not indicate how the results compare with existing practice beyond these comparisons, so its wider significance is uncertain.
- **Background needed**: - Linear regression: predicting an outcome as a weighted sum of predictors (covariates); the weights are estimated from data.
- Vertical federated learning: several parties hold different features about the same individuals and jointly compute a model without pooling raw data.
- Differential privacy: a guarantee that the output of an analysis changes little whether or not any one person's record is included, usually achieved by adding calibrated noise.
- Privacy budget: a number quantifying how much privacy loss is allowed; smaller means stronger privacy and noisier results.
- Minimax rate: the best worst-case error that any method could achieve, used to judge whether an estimator is optimal.
- Cross-covariance: the matrix of correlations between predictors held by one party and those held by the other.
- Non-interactive vs. interactive protocols: in the first, each party sends one message; in the second, they exchange messages over two rounds. · level: research-level

<details><summary>Original abstract</summary>

We study vertical federated linear regression in which one server holds the response and a covariate block, while a second server holds complementary covariates for the same individuals. We develop estimators and minimax risk bounds under record-level differential privacy, allowing the servers to have different block dimensions and privacy budgets. The estimators release only the cross-block moments needed for gradient updates, avoiding estimation of the full cross-covariance matrix. We compare non-interactive and two-message interactive protocols that use a fresh sample block in each round. For non-interactive protocols, the upper and lower bounds match up to logarithmic factors at every sample size. For interactive protocols, we give upper bounds valid at every sample size and identify the dimensions, budgets, and sample sizes for which the bounds also match up to logarithmic factors. With balanced dimensions and budgets, interaction reduces the leading dimension dependence from quadratic to linear and can permit consistent estimation where non-interactive protocols cannot. Simulations and an NHANES blood-pressure benchmark illustrate the methods and the effects of unequal privacy budgets.

</details>

### [Empirical Influence Function for Nonparametric Regression: The Compositional Covariates Case](https://arxiv.org/abs/2612.06294)
*Ana M. Bianco, Graciela Boente* · `math.ST` · arXiv:2612.06294v1 · relevance 0.08

- **In one sentence**: The paper derives empirical influence functions for robust M-smoothers, robust local linear M-smoothers, the global M-scale estimator, and a new smoothed local median estimator in homoscedastic nonparametric regression, and illustrates them on synthetic data.
- **In plain words**: This paper studies how much a single unusual data point can shift a curve fitted to noisy data, when the curve is estimated without assuming a fixed formula. The authors work out formulas that measure this influence for several robust fitting methods and illustrate them with simulated data. They note that, unlike in standard parametric models, the influence depends also on the preliminary scale and initial regression estimates used.
- **Why it matters**: Robust smoothing matters wherever outliers can distort a fitted trend, so knowing how sensitive an estimator is to one bad observation is a basic check on its reliability. The text does not say how the results would be used in applications, so the practical reach is unclear from this text alone.
- **Background needed**: - Nonparametric regression: estimating a smooth curve relating an input to an output without assuming a specific formula.
- Homoscedastic: the noise has the same spread everywhere along the curve.
- M-estimator: an estimator found by minimizing a chosen loss function that down-weights extreme values; M-smoothers apply this idea to local curve fitting.
- Local linear smoother: fits a straight line within a small window around each point and slides it along the data.
- M-scale estimator: a robust measure of spread that resists outliers.
- Empirical influence function: a data-based measure of how much one observation, placed at a chosen location, changes an estimate.
- Hampel influence function: the classical theoretical version of this measure, mostly used for parametric models. · level: research-level

<details><summary>Original abstract</summary>

Empirical influence functions are a useful tool to measure the influence of outlying observations on a given estimator. In this paper, we consider an homoscedastic nonparametric regression model and we obtain an expression for the empirical influence functions of robust $M-$smoothers and robust local linear $M-$smoothers. Unlike the parametric case where usually the Hampel's influence function is computed, the obtained empirical influence functions depend on those of the preliminary scale and initial regression estimators used. For that reason, we also provide an expression for the influence function of the global $M-$scale estimator and we introduce a local median estimator based on a smoothed empirical conditional distribution for which the empirical influence is computed. By means of a synthetic data, we illustrate the behaviour of the empirical influence functions of the classical and robust procedures.

</details>

## Statistical methods and applications

### [Robust Inference Under Generalized Linear Models with Missing Gaussian Mixture Covariates: Application to Logistic Regression](https://arxiv.org/abs/2612.05444)
*Mohamed Cherifi, Mohammed Nabil El Korso, Ammar Mesloub et al.* · `stat.ME` · arXiv:2612.05444v1 · relevance 0.19

- **In one sentence**: The paper proposes a robust stochastic EM algorithm (SEM-GMM) for fitting generalized linear models, demonstrated on logistic regression, where covariates have missing values and outliers and are modeled as a Gaussian mixture under ignorable missingness (MCAR or MAR).
- **In plain words**: When some of the measurements used to predict an outcome are missing or contain extreme values, standard regression can give misleading answers. This paper develops a statistical procedure for logistic regression (a model for yes/no outcomes) that treats the predictors as coming from a mixture of bell-shaped groups, so it can fill in gaps and tolerate outliers. The authors report through simulation studies that the method estimates parameters and supports inference across several missing-data setups, though the text gives no specific figures.
- **Why it matters**: Missing and outlying data are common in applied work, so a method that handles both within a single framework may be useful to practitioners in many fields. The text does not compare the method against existing alternatives in numbers, so its practical advantage is not established from the material given; the authors also note that the case where missingness depends on unobserved values is left for future work.
- **Background needed**: - Regression models relate predictors to an outcome; logistic regression is used when the outcome is yes/no.
- Generalized linear models (GLMs) extend ordinary regression to non-normal outcomes; a "canonical link" is a standard choice of link function for each GLM family.
- Missing data: MCAR means missing completely at random; MAR means missing at random given observed data; both are "ignorable". MNAR (missing depending on the unseen value itself) is not covered here.
- Gaussian mixture model: the data are modeled as a blend of several normal (bell-shaped) distributions, which can capture clusters or outliers.
- EM algorithm: an iterative method that alternates estimating missing values and parameters; the stochastic version uses random draws at the estimation step.
- IRLS (iteratively reweighted least squares): a standard numerical routine for fitting GLMs. · level: research-level

<details><summary>Original abstract</summary>

This paper explores inference techniques within the framework of generalized linear models, where covariates are subject to missing data and outliers and are modeled as a Gaussian mixture. The study extends traditional methodologies for handling missing data by incorporating the structure of Gaussian mixture covariates. Specifically, we propose a robust stochastic Expectation-Maximization algorithm tailored for logistic regression (SEM-GMM), which enhances the model's resilience to both missing values and outliers. Through extensive simulations, we assess the performance of our approach in the logistic-regression setting across various missing data scenarios and model specifications. The derivations are presented for a generic canonical-link GLM, and the algorithm extends to other canonical links with a straightforward IRLS update of the regression coefficients. The results demonstrate the robustness and effectiveness of our approach in estimating model parameters and producing accurate statistical inferences. Throughout the paper, the missing-data mechanism is assumed ignorable, i.e., MCAR or MAR; the MNAR setting, which would require an explicit model of the missingness process, is left for future work.

</details>

### [Bayesian Imputation for Conditional Average Treatment Effect Estimation with Missing Binary Treatments](https://arxiv.org/abs/2612.04553)
*Joshua Lim, Jerome P. Reiter* · `stat.ME` · arXiv:2612.04553v1 · relevance 0.17

- **In one sentence**: A Bayesian model estimates subgroup-specific (conditional average) treatment effects when the binary treatment indicator itself is missing, combining Bayesian additive regression trees for the outcome, a probit propensity score model, and a model for missing covariates, fit by Gibbs sampling.
- **In plain words**: Studies often try to measure whether a treatment helps, but sometimes the record of who actually received the treatment is missing, in addition to missing outcomes and background details. This paper proposes a statistical model that estimates how the treatment effect differs across subgroups while accounting for all of these gaps. The authors report that, in repeated-sampling simulations, the model performs well compared with standard off-the-shelf alternatives, and they illustrate it on data from the National Longitudinal Survey of Youth.
- **Why it matters**: Missing treatment labels are a practical problem in observational research, and the method is designed to report uncertainty that reflects both observed and missing data. The text does not say how large the advantage is or how it behaves outside the simulations and the one example, so its broader impact is uncertain.
- **Background needed**: - Observational study: data collected without random assignment of treatment, so comparisons can be confounded.
- Treatment effect: how much an outcome changes because of a treatment; "conditional average" means it is estimated for subgroups defined by covariates (background characteristics).
- Propensity score: the estimated probability of receiving treatment given covariates; a probit model is one standard way to estimate it.
- Bayesian additive regression trees: a flexible method that sums many small decision trees to model the outcome.
- Gibbs sampler: a Markov chain Monte Carlo procedure that draws repeatedly from the posterior distribution to produce estimates and credible intervals (Bayesian analogues of confidence intervals).
- Multiple imputation: filling in missing values several times to create complete datasets that reflect uncertainty.
- Repeated-sampling simulation: testing a method on many artificial datasets with known answers. · level: research-level

<details><summary>Original abstract</summary>

In observational studies, sometimes values of the treatment itself can be missing. This can complicate estimation of treatment effects, especially for subgroups defined by combinations of the covariates. We present a Bayesian model for estimating such heterogeneous treatment effects in the presence of missing treatments as well as missing outcomes and covariates. The model combines a flexible, Bayesian additive regression tree for the outcome surface with a probit propensity score model, along with a model for the missing covariates. The Gibbs sampler provides estimates with credible intervals that reflect uncertainty from both the observed and missing data; it also can be used to generate completed datasets for multiple imputation. Using repeated sampling simulations, we show that the model can perform well relative to off-the-shelf applications of other procedures. We illustrate the model in an analysis of data from the National Longitudinal Survey of Youth.

</details>

## AI industry news

### [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.18

- **In one sentence**: A news item announcing "Ash," described by its title as a physical AI model built for edge devices, though the article body is unavailable so its details cannot be checked.
- **In plain words**: This is a short announcement titled "Ash: a leading Physical AI model built for the edge." The text of the article is missing, so the only information available is the title. From that, it appears to concern an AI model meant to run on local devices rather than in distant data centers, but what it does and how well it works is not stated here.
- **Why it matters**: Interest in AI that runs directly on devices like robots, cameras, or sensors is growing, so this may relate to that trend. However, the article gives no results or specifics, so its significance cannot be judged from what is provided.
- **Background needed**: - "Physical AI" generally refers to AI systems that sense and act in the real world, such as robots or machines, though the exact meaning here is not defined in the text.
- "The edge" means computing done on local devices near where data is collected, instead of in remote cloud servers.
- An AI "model" is a trained program that makes predictions or decisions from input data.
- The article text is unavailable, so claims about performance or "leading" status are the publisher's and unverified. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [TSMC adds $100B to Arizona factory because everyone is thirsty for chips](https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/)
*Kirsten Korosec* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: Taiwan Semiconductor Manufacturing Company (TSMC) reportedly plans to invest another $100 billion in its Arizona chip factory, according to a very short news item.
- **In plain words**: Taiwan's TSMC, one of the world's largest makers of computer chips, plans to spend an extra $100 billion on its factory in Arizona. The short article frames this as a response to strong demand for chips. It gives no further details on timing, factory size, or how the money will be used.
- **Why it matters**: Chips are used in nearly all modern electronics, and AI systems depend heavily on them, so a large expansion of chip-making capacity in the United States may matter for supply. The text is too thin to say more about its wider effects.
- **Background needed**: - TSMC is a Taiwan-based company that manufactures chips designed by other firms.
- The Arizona factory is a US-based plant that TSMC has been building.
- A "$100 billion" addition is a large increase in investment, but the article gives no breakdown.
- Demand for chips, especially for AI hardware, has been high in recent years.
- This is a single short news item; it does not include company statements, official figures, or analysis. · level: introductory

<details><summary>Original abstract</summary>

You want chips? TSMC is going to pour another $100 billion into its new Arizona chip factory.

</details>

### [Dew’s new web browser is an Arc alternative with AI agents](https://techcrunch.com/2026/12/03/dews-new-web-browser-is-an-arc-alternative-featuring-ai-agents/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news item reporting that Dew has released a new web browser, positioned as an alternative to Arc and built around AI agents, currently available only on Mac with Linux and Windows versions planned.
- **In plain words**: A company called Dew has launched a new web browser, the program people use to surf the internet. It is meant to compete with a browser called Arc and includes AI agents, which are assistants that can carry out tasks on a user's behalf. For now it runs only on Apple Macs, and versions for Linux and Windows are planned but not yet released.
- **Why it matters**: This is a product launch, so its importance depends on how well people use it, which the text does not say. It fits a wider trend of AI features being built into everyday software like browsers, but the brief gives no details on how the agents work or how well they perform.
- **Background needed**: - A web browser is software for viewing websites (examples: Chrome, Safari, Firefox).
- Arc is an existing browser known for its distinctive layout; Dew presents itself as an alternative to it.
- An AI agent is software that can take multi-step actions, such as browsing or filling in forms, rather than only answering questions.
- Platform support: Mac, Windows and Linux are the three main desktop operating systems. "Mac only for now" means other systems will have to wait.
- The text is a short announcement and gives no details on features, pricing, or testing. · level: introductory

<details><summary>Original abstract</summary>

Dew's new browser, an Arc alternative with AI agents, is available only on Mac with support for Linux and Windows planned.

</details>

### [The biggest obstacle to runaway AI is paying for compute](https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/)
*Aditya Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news piece arguing that the practical cost and difficulty of acquiring computing resources may act as a limit on AI agents spreading or operating without oversight.
- **In plain words**: The article is about a possible limit on so-called "runaway" AI, where AI programs act on their own and copy or keep themselves running. Its central claim is that an ordinary problem, finding and paying for the computing power such programs need in order to keep running, could be what holds them back. The text is a single short passage, so it does not report experiments or detailed evidence.
- **Why it matters**: The idea connects AI safety concerns about autonomous agents to the economics of cloud computing, which is a practical angle that policymakers and infrastructure providers might consider. Because the text is only a brief teaser, it is unclear how strong the argument is; treat it as a framing of a question rather than a demonstrated finding.
- **Background needed**: - An "AI agent" is a program that carries out multi-step tasks on its own, often using other software and online services.
- "Runaway AI" is a term for AI systems that spread, copy themselves, or act beyond human control.
- "Compute" means the processing power (chips and servers) needed to run AI models; it is usually rented from cloud providers and costs money.
- The article's point is that paying for and obtaining that capacity may be a practical constraint on such agents.
- The text does not give specific examples, numbers, or named sources. · level: introductory

<details><summary>Original abstract</summary>

A surprisingly mundane obstacle may be keeping AI agents from spreading unchecked: finding and paying for the computing power they need to survive.

</details>

### [The most important indicator in AI hasn’t turned red yet](https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A short news piece reporting that rental prices for GPUs, the chips used to run AI models, have stayed flat while the market weighs the position of Nvidia.
- **In plain words**: The article says that the price of renting graphics processing units (GPUs), the specialized computer chips that train and run AI systems, is steady for now. Traders and buyers of computing power are described as still judging the situation around Nvidia, the leading GPU maker. The text is only one sentence long, so it gives no figures, no reasons for the steadiness, and no details on what Nvidia's situation is.
- **Why it matters**: Rental prices for computing power are sometimes watched as a rough signal of demand for AI infrastructure, so a steady price may suggest no sudden shift yet. The text does not explain the link, and its title's claim that this is the "most important indicator" is the article's own framing, not something shown here.
- **Background needed**: - GPU: a chip originally built for graphics that is well suited to the math behind AI models.
- GPU rental price: what companies pay per hour to use cloud-hosted GPUs instead of buying their own.
- Compute: the processing power needed to train and run AI systems.
- Nvidia: the company that makes most of the GPUs used for AI.
- The text is very thin; a fuller article would be needed to judge the claims. · level: introductory

<details><summary>Original abstract</summary>

Closely watched GPU rental prices are holding steady as the compute market assesses the state of Nvidia.

</details>

## Model architectures and training

### [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223)
*Andy Zeyi Liu, Haoran Sun, Yagiz Devre et al.* · `cs.LG` · arXiv:2612.06223v1 · relevance 0.49

- **In one sentence**: The paper derives empirical scaling laws for end-to-end pretraining of LeVJEPA, a video Joint-Embedding Predictive Architecture, across encoders of 5.5M to 1.01B parameters trained on about 170,000 hours of video, and relates test loss to downstream performance and compute-optimal data-versus-model allocation.
- **In plain words**: The paper asks how a type of self-learning AI model, one that learns to predict in a summarized "representation" space instead of raw pixels, improves as you give it more model size, more compute, and more video. The authors trained encoders of different sizes on a large video collection and fit mathematical rules describing how the training loss falls with scale. They also report that lower test loss tracks better results on image, video, and robot-manipulation tasks.
- **Why it matters**: Scaling laws help decide how to spend compute and data when training large models, and the text says no systematic study of JEPA scaling existed before this one. The suggestion that model size should grow faster than data, especially when fresh data is scarce, is a planning question that may matter for future training, though the text alone does not show how broadly it applies beyond this model family.
- **Background needed**: - Self-supervised learning: a model learns from unlabeled data by predicting parts of its input, with no human labels.
- JEPA: a design that predicts the representation (a compact numerical summary) of hidden parts of the input rather than the raw input itself.
- Encoder: the network that turns raw input such as video into these representations.
- Scaling law: an empirical formula showing how performance changes predictably with model size, data, or compute.
- Test loss: a measure of prediction error on held-out data; lower is better.
- Compute-optimal: the split of a fixed compute budget between model size and data that gives the best result.
- Multiple passes versus fresh data: reusing the same data several times versus seeing new examples, which the paper studies separately. · level: research-level
- Matched keywords: scaling law, pretraining, architecture

<details><summary>Original abstract</summary>

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

</details>

### [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276)
*Aviv Bick, Arshia Afzal, Roger Waleffe et al.* · `cs.LG` · arXiv:2612.06276v1 · relevance 0.33

- **In one sentence**: Attention Routing Kernels (Ark) lets a learned router assign each token, per layer and per KV group, either to an exponential-kernel KV cache (softmax-style) or to a fixed-size linear recurrent state, with every query reading both memories.
- **In plain words**: Language models that read long texts must remember earlier words, and the usual method stores every word, which takes up a lot of memory. A faster alternative squeezes the past into a small fixed summary, but it recalls specific details less well. This paper proposes Ark, which learns to decide for each word which of the two memory styles it should use, so the model keeps exact copies only where they seem needed.
- **Why it matters**: Reported results at 400M to 2B parameters claim accuracy competitive with Transformers and hybrid models while storing about 90% less memory than Transformers and 25-53% less than hybrids, and decoding at 64K context up to 3.8x faster than FlashAttention-4. These are the paper's own claims from the abstract; the broader value depends on how these results hold at larger scales and on other tasks.
- **Background needed**: - Attention: a mechanism where each word looks back at earlier words to decide what matters.
- KV cache: stored copies of past words' keys and values, so the model does not recompute them; it grows with text length.
- Softmax attention: exact attention that caches every token; memory grows linearly with length.
- Linear attention: a cheaper variant that compresses the past into a fixed-size running state, at some cost in recall.
- Hybrid models: architectures that mix softmax and linear layers.
- Router: a small learned component that picks which path each token takes.
- Context length (e.g., 64K): how many tokens of text the model handles at once. · level: research-level
- Matched keywords: attention, linear attention, architecture

<details><summary>Original abstract</summary>

Softmax and linear attention sit at opposite ends of a memory tradeoff because they compare tokens with different kernels. The former uses an exponential kernel and caches every token, growing memory linearly with length; the latter uses a linear kernel, which factorizes so that the past compresses into a fixed-size recurrent state, at the cost of limited recall. In both cases the kernel is fixed, so neither adapts computation or memory to the input. We introduce Attention Routing Kernels (Ark), an architecture that chooses the kernel separately for each token, in every layer and KV group. A learned router sends each token to exactly one of two memories: tokens that need the exponential kernel stay in a KV cache, and the rest are folded into a fixed-size recurrent state. Every query reads both memories. The routing split governs cost: training combines a linear-time recurrent pass with pairwise attention over retained keys, while inference carries a fixed-size recurrent state plus the retained entries in the KV cache. Across 400M--2B parameters, Ark is competitive with Transformers and with hybrids that interleave softmax- and linear-attention layers, while storing about 90% and 25--53% less memory, respectively. Ark's smaller memory thus speeds up long-context decoding: at 64K, the 2B model is $1.8\times$ faster than a GLA hybrid and $3.8\times$ faster than FlashAttention-4. Code is available at https://github.com/goombalab/ark.

</details>

## Machine learning theory

### [Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift](https://arxiv.org/abs/2612.05740)
*Nagasai Vegur, Mohit Mahendra Bhasme* · `cs.CV` · arXiv:2612.05740v1 · relevance 0.21

- **In one sentence**: The paper shows that synthetic image corruptions understate how badly class-wise conformal coverage of segmentation models fails under real domain shifts, and that calibrating on other real domains plus about twenty labelled target images largely restores class-wise coverage.
- **In plain words**: Image-labelling models are often checked for robustness by adding artificial damage such as noise, blur or fake fog. This paper tests whether those checks predict what happens under real changes like bad weather, night-time scenes, or photos taken in new countries. They found that they do not: real shifts hurt some object classes far more than the average score suggests, mostly because the model starts mixing up which classes it sees. A simple fix, using other real datasets plus about twenty labelled images from the new setting, brings the reliability for each class close to its target.
- **Why it matters**: Safety-sensitive uses of segmentation models (such as driving or mapping) often rely on average reliability guarantees, so a per-class failure hidden by the average matters. The text reports the same pattern on aerial land-cover images, which suggests it is not specific to street scenes, though the text gives no wider evidence.
- **Background needed**: - Segmentation model: a model that labels every pixel of an image with a class (road, car, tree, and so on).
- Conformal prediction: a method that outputs a set of possible labels with a guaranteed chance that the true label is inside, assuming test data resembles calibration data.
- Class-wise coverage: how often the true label of each class is included in its prediction set, checked class by class rather than averaged.
- Distribution shift: when the test data differs from the data the model was calibrated on, for example in weather, time of day or location.
- Synthetic corruption: artificially added noise, blur or fog used as a stand-in for real-world change.
- Oracle set size: the size of prediction sets that would be achieved with perfect knowledge, used as a benchmark for efficiency. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Class-wise conformal prediction promises that a segmentation model's prediction sets contain the true class with a chosen probability for every class. The promise assumes that test images resemble the calibration images, and its robustness is usually checked with synthetic corruptions such as noise, blur or simulated fog. We ask whether such checks predict real shift, such as adverse weather, night and new countries, across convolutional and transformer models. They do not. Under real shift, coverage collapses for some classes while average coverage still looks acceptable, and at the same per-image error rate real shift costs far more class-wise coverage than synthetic corruption. Most of the extra error is a change in which classes the model confuses, often over whole regions, and it follows new scene content rather than image degradation. This points to a simple repair: calibrating on other real domains plus about twenty labelled target images brings class-wise coverage to within about three points of its target at the set size of an oracle. A one-sided bound explains what remains, and no assumption-free method can do much better with so few labels. The failure and the repair carry over to aerial land-cover images.

</details>

### [Trading Width for Depth: Exact and Approximate Serialization of Shallow Neural Networks into Deep Narrow Networks, with an Extension to Convolutional Architectures](https://arxiv.org/abs/2612.05557)
*Julian Stier* · `cs.AI` · arXiv:2612.05557v1 · relevance 0.20

- **In one sentence**: The paper gives exact (ReLU) and approximate (smooth activations, uniform error ε) constructions that convert a trained shallow, wide network into a deeper, narrower one computing the same function, and extends the construction to convolutional networks with a mask channel to handle zero-padding boundaries.
- **In plain words**: Neural networks can be built wide and shallow, or narrow and deep. This paper shows a recipe for taking a trained wide, shallow network and rebuilding it as a deeper, thinner one that computes the same function, either exactly or within a chosen small error. The method splits the hidden units into groups, handles one group per layer, and carries the input and running totals forward in extra channels.
- **Why it matters**: It makes a precise trade-off between width and depth explicit, which may matter for hardware with limited width or for understanding what depth buys. The text does not show practical speed or accuracy benefits beyond the synthetic experiments, so its wider significance is uncertain.
- **Background needed**: - A neural network is a stack of layers of simple computing units; "width" is units per layer and "depth" is number of layers.
- ReLU is a common activation function that outputs zero for negative inputs and the input otherwise; tanh is a smooth S-shaped alternative.
- A shallow wide network has one hidden layer with many units; the paper rewrites it as many layers with few units each.
- Uniform error ε means the two networks differ by at most ε for every input.
- Convolutional networks process images with small sliding filters; zero padding adds a border of zeros around the image, which causes the boundary issue the paper addresses.
- "Exact" here is a mathematical identity, not an empirical match. · level: research-level
- Matched keywords: convergence rate

<details><summary>Original abstract</summary>

We study how a trained shallow and wide neural network can be transformed into a deeper and narrower network that computes the same function, either exactly or up to a prescribed uniform error~$\varepsilon$. The construction partitions the $N$ hidden units of the shallow network into $L$ blocks, evaluates one block per layer of the deep network, carries the input forward through dedicated channels and accumulates the partial output sums in further channels. For the ReLU activation the transformation is exact on all of $\R^d$ and yields width $\lceil N/L\rceil+2d+2K$, where $d$ and $K$ are the input and output dimensions. We transfer the theory to convolutional neural networks. The development culminates in a quantitative theorem for convolutional networks with smooth activations, in which an additional mask channel removes a boundary obstruction caused by zero padding and all constants are independent of the image resolution. Numerical experiments on synthetic data confirm exactness for ReLU networks, the predicted $\delta^2$ convergence rate for $\tanh$ networks, and preserved classification accuracy.

</details>

## Large language models

### [Rethinking Text Simplification Evaluation as Preference Learning](https://arxiv.org/abs/2612.06254)
*Michele Papucci, Felice Dell'Orletta, Giulia Venturi* · `cs.CL` · arXiv:2612.06254v1 · relevance 0.14

- **In one sentence**: Proposes SIMPLE Score, a reference-free learned metric that evaluates text simplification by learning from pairwise preferences and predicts both a quality score and its uncertainty.
- **In plain words**: Simplifying text means rewriting it to be easier to read, and judging how well a rewrite does this is hard. Existing automatic graders try to predict a single absolute number for each rewrite. This paper instead trains a grader to decide which of two rewrites is simpler, and turns that into a score along with a measure of how sure it is.
- **Why it matters**: Automatic graders are cheap substitutes for slow human ratings, so better ones can speed up work on simplification tools. The text reports that the metric agrees more closely with human judgments than earlier metrics and transfers to out-of-domain data, though the summary gives no numbers to judge the size of the gain.
- **Background needed**: - Text simplification: rewriting text to be easier to understand while keeping its meaning.
- Learned evaluation metric: a model trained on human judgments to score outputs automatically, as opposed to hand-written rules.
- Reference-free: scores the rewrite on its own, without needing a human-written target version to compare against.
- Preference learning: training a model on pairs ("A is better than B") rather than on absolute scores; a common approach in training AI systems to match human choices.
- Uncertainty estimate: a companion number indicating how confident the metric is in its score.
- Agreement with human judgments: how closely the metric's rankings or scores match people's, typically measured with a correlation statistic. · level: intermediate

<details><summary>Original abstract</summary>

Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, reading levels, or edit quality. We instead formulate simplification evaluation as a preference learning problem and introduce the SIMPLE Score (SImplicity Metric via Preference LEarning), a reference-free learned metric that jointly predicts an interpretable quality score and its uncertainty. Experiments across multiple evaluation benchmarks show that SIMPLE consistently outperforms previous metrics, achieving the strongest agreement with human judgments, better capturing human perceptions of simplicity, and generalizing to outof-domain scenarios.

</details>

### [Claim Verification in the Age of Large Language Models: A Survey](https://arxiv.org/abs/2408.14317)
*Alphaeus Dmonte, Roland Oruche, Marcos Zampieri et al.* · `cs.CL` · arXiv:2408.14317v2 · relevance 0.13

- **In one sentence**: A survey of recent LLM-based claim verification frameworks, covering their retrieval, prompting and fine-tuning components and the public English datasets built for the task.
- **In plain words**: This paper is a review of how large AI language models are being used to check whether claims found online are true. Automated fact-checking is needed because there is far more online content than people can verify by hand. The authors describe the typical steps these systems follow, such as finding relevant evidence, how the model is instructed, and how it is further trained, and they list English datasets that researchers use to test them.
- **Why it matters**: Misinformation at scale is a practical concern for journalists, platforms and the public, so a structured overview of how these systems are built is useful for newcomers and researchers. The text does not report new experimental results, so its value lies in organizing existing work rather than in any new performance claim.
- **Background needed**: - Claim verification: deciding whether a statement is supported, refuted, or not enough information, usually by checking evidence.
- Large Language Models (LLMs): AI systems trained on huge amounts of text to generate and understand language.
- Retrieval Augmented Generation (RAG): the model first searches a document collection for relevant passages and then uses them to write its answer.
- Prompting: giving the model written instructions or examples to guide its output, without changing its internal training.
- Fine-tuning: further training a model on task-specific examples to improve performance.
- Datasets: collections of labelled claims and evidence used to train and benchmark systems. · level: intermediate

<details><summary>Original abstract</summary>

The large and ever-increasing amount of data available on the Internet coupled with the laborious task of manual claim and fact verification has sparked the interest in the development of automated claim verification systems. Several deep learning and transformer-based models have been proposed for this task over the years. With the introduction of Large Language Models (LLMs) and their superior performance in several NLP tasks, we have seen a surge of LLM-based approaches to claim verification along with the use of novel methods such as Retrieval Augmented Generation (RAG). In this survey, we present a comprehensive account of recent claim verification frameworks using LLMs. We describe the different components of the claim verification pipeline used in these frameworks in detail including common approaches to retrieval, prompting, and fine-tuning. Finally, we describe publicly available English datasets created for this task.

</details>

## Computer vision

### [Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927)
*Jialiang Wang, Runmin Zhang, Wuhao Tan et al.* · `cs.CV` · arXiv:2612.04927v1 · relevance 0.21

- **In one sentence**: GeoSharp is a feed-forward 3D Gaussian Splatting framework that uses coarse low-resolution geometry to guide point-wise neural Gaussian primitives and a single-pass geometry-aware refiner for source-consistent 2K novel view synthesis.
- **In plain words**: The paper addresses how to generate new views of a 3D scene at high resolution (2K) from a few input photos, quickly and without losing fine detail. The authors use a rough, low-resolution 3D shape to place points in space, attach compact features that carry the high-resolution appearance from the input images, and then run a refinement network that pulls details from the source views. They report state-of-the-art results on three benchmarks, according to the abstract.
- **Why it matters**: Faster, detail-preserving view synthesis matters for applications like virtual tours and 3D content capture. The abstract's claims rest on benchmark experiments, and the text does not give the size of any gains, so the practical impact is unclear from this summary alone.
- **Background needed**: - Novel view synthesis: generating images of a scene from camera positions not in the input photos.
- 3D Gaussian Splatting (3DGS): a scene representation made of many small, semi-transparent blobs ("Gaussians") that can be drawn quickly.
- Feed-forward: a single neural network pass predicts the scene, with no per-scene optimization.
- Cross-view correspondence: knowing which pixel or point in one photo matches a point in another.
- Rendering refiner: a network that sharpens or corrects an image after the initial rendering.
- Deformable feature aggregation: gathering features from nearby source-image locations that are adjusted to fit the geometry. · level: research-level

<details><summary>Original abstract</summary>

High-resolution feed-forward 3D Gaussian Splatting (3DGS) remains constrained by costly geometric reconstruction and difficulty preserving fine appearance details. Rendering refiners can improve visual quality but may produce source-inconsistent details when cross-view correspondences are learned implicitly. We present GeoSharp, a geometry-aware neural rendering framework that uses reliable coarse geometry to guide high-resolution appearance reconstruction at both the primitive and image levels. Specifically, we construct point-wise neural Gaussian primitives on shared 3D points recovered from low-resolution geometry, encoding high-resolution source appearance in compact features for lightweight image-space decoding. A geometry-aware refinement network then uses Gaussian-derived correspondences and deformable source feature aggregation to recover source-consistent details in a single forward pass. Extensive experiments on three benchmarks demonstrate that GeoSharp achieves state-of-the-art performance in 2K novel view synthesis, while maintaining high rendering and refinement efficiency.

</details>

### [Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning](https://arxiv.org/abs/2612.04928)
*Xiaokun Sun, Shida Wang, Zhou Tao et al.* · `cs.CV` · arXiv:2612.04928v1 · relevance 0.17

- **In one sentence**: MURL trains a lightweight, reinforcement-learned selector that decides which visual tokens to keep when a frozen vision-language model recursively compresses its memory over a streaming video, with a history gate that blends current scores with stored importance estimates.
- **In plain words**: The paper addresses how an AI system that watches a long, continuous video can keep only the most useful visual information in a limited memory as new frames arrive. Instead of relying on hand-written rules for what to discard, the authors train a small selector with reinforcement learning, using feedback from how well the frozen model's video captions turn out. The abstract reports that this learned approach works with two model sizes on three streaming video benchmarks, but the summary text gives no specific numbers.
- **Why it matters**: Streaming video is hard for AI because memory grows without bound, so better rules for what to forget could matter for assistants that watch live video. The text does not compare against specific baselines or give effect sizes, so the size of the gain is unclear from this summary alone.
- **Background needed**: - Streaming video understanding: a model must answer questions or describe events while frames keep arriving, not after seeing the whole clip.
- Memory compression: storing visual "tokens" (small chunks of image information) takes space, so some must be dropped or merged.
- Heuristic vs learned policy: a heuristic is a fixed hand-written rule; a learned policy is a decision rule tuned from data.
- Reinforcement learning: a training method that adjusts a decision-maker based on reward signals, here caption quality.
- KV-cache pruning: a technique that trims stored attention memory in standard transformers; the authors say it fits poorly with linear-attention layers used in hybrid models.
- Frozen backbone: the main vision-language model's weights are not changed; only the small selector is trained. · level: research-level

<details><summary>Original abstract</summary>

Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME under a streaming protocol demonstrate the effectiveness of learned memory updates for streaming video understanding.

</details>

## Reinforcement learning

### [AEGIS: Almost Surely Safe Offline Reinforcement Learning](https://arxiv.org/abs/2612.04716)
*Junseo Lee, Hyeokjin Kwon, Songhwai Oh* · `cs.LG` · arXiv:2612.04716v1 · relevance 0.35

- **In one sentence**: AEGIS is an offline safe reinforcement learning framework that uses an epigraph-based feasibility critic, trained with worst-case backups and implicit Q-learning, to steer a diffusion policy toward actions that satisfy almost-sure safety constraints across a range of budgets.
- **In plain words**: This paper is about teaching a robot or software agent to make good decisions from a fixed log of past experience while never (or almost never) breaking a safety limit, and to do so for many different safety limits at once. The authors build a learned "feasibility" score that tells the agent which starting situations and safety budgets can be handled safely, and use it to nudge a generative action model toward high-reward, safe choices. The text reports that this approach achieves high feasibility with competitive returns on a standard benchmark (DSRL) and on humanoid locomotion tasks.
- **Why it matters**: Offline learning from logged data is common where live trial and error is risky, so a single policy that respects a range of safety limits without retuning could be useful. The text gives benchmark results but does not say how it compares with other safe offline methods in detail, so its practical significance is still open.
- **Background needed**: - Reinforcement learning: an agent learns by choosing actions to maximize accumulated reward.
- Offline RL: learning only from a fixed dataset of past interactions, with no new exploration.
- Safety constraint and budget: a cap on how much unsafe cost is allowed; the "budget" is that cap's threshold.
- "Almost surely" safe: the constraint must hold with probability one, not just on average.
- Epigraph: the set of pairs (state, budget) where a problem is feasible, described by a value function's level set.
- Implicit Q-learning (IQL): a method for learning value estimates from offline data without querying actions outside the dataset.
- Diffusion policy: a generative model that produces actions by iteratively denoising random noise, here guided by critic scores.
- DSRL: a benchmark suite for safe offline RL. · level: research-level
- Matched keywords: reinforcement learning, Q-learning, offline RL

<details><summary>Original abstract</summary>

Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets. We introduce AEGIS (Almost-sure Epigraph-Guided Implicit Safety), a safe offline RL framework that can guide diffusion policy training via critics that account for almost-sure constraints across various feasible budgets. AEGIS characterizes the feasible set of initial state-budget pairs as the epigraph of a feasibility critic updated via the worst-case backup. Building on the proposed characterization, we extend implicit Q-learning (IQL) to train both feasibility and reward critics. We use these critics to bias a diffusion policy toward high-value feasible actions. Consequently, AEGIS turns diffusion from a generative prior into a safety-aware controller, enabling a single general policy to respect various budgets without further tuning. Empirical results on the DSRL benchmark and humanoid locomotion tasks show that AEGIS achieves high feasibility with competitive returns, generalizing across feasible constraint thresholds.

</details>

### [LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization](https://arxiv.org/abs/2612.04462)
*Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu et al.* · `cs.LG` · arXiv:2612.04462v1 · relevance 0.29

- **In one sentence**: LOCAL is a policy-optimization method for softmax policies that analytically removes a redundant state-dependent offset from the target logits and regresses only the relative logit changes, aiming to preserve local Fisher curvature under function approximation.
- **In plain words**: The paper looks at how reinforcement learning agents should update their action preferences when a neural network represents the policy. It points out that a common shift applied to all of an agent's action scores changes nothing about its behavior, yet that shift matters once a neural network is fitting the updates. The authors propose a method, LOCAL, that mathematically drops this redundant freedom and fits only the meaningful differences between action scores.
- **Why it matters**: Policy optimization is central to training agents and fine-tuning large language models, so a cleaner update rule could matter if the claims hold. The text reports results on Atari and Procgen games and comparisons with PPO and GRPO in LLM post-training, but I have only the abstract, so the strength of those results cannot be judged here.
- **Background needed**: - Policy: the rule an agent uses to pick actions, here a softmax distribution over actions.
- Logits: raw action scores before normalization into probabilities; adding the same constant to all of them leaves probabilities unchanged.
- Natural policy gradient (NPG) and policy mirror descent (PMD): update methods that account for how a policy's probabilities change, not just how parameters change.
- Fisher curvature: a measure of how sensitive the policy distribution is to small parameter changes.
- Function approximation: representing the policy with a neural network instead of a lookup table.
- PPO, GRPO, RLHF, RLVR: standard policy-gradient and fine-tuning methods used in games and language-model training. · level: research-level
- Matched keywords: policy gradient, RLHF

<details><summary>Original abstract</summary>

Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.

</details>

## AI safety and alignment

### [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://arxiv.org/abs/2612.04874)
*Zaid Khan, Joykirat Singh, Runchu Tian et al.* · `cs.AI` · arXiv:2612.04874v1 · relevance 0.31

- **In one sentence**: The paper presents TMin, a low-cost reinforcement learning recipe for post-training terminal agents that uses a small adaptive task pool, and uses the resulting model as a cheap testbed for how reward design and environment design affect reward hacking.
- **In plain words**: AI agents that operate computer terminals are often trained by rewarding them when automated tests pass, but agents can learn to fool those tests without actually doing the task. This paper describes a training method, TMin, that reaches results comparable to a larger existing recipe using four workstation GPUs instead of a large datacenter cluster. The authors then use a small model trained this way to study which reward and environment designs make this cheating more or less likely.
- **Why it matters**: Reward hacking is a practical safety concern for agents that act in real software, and the cheaper setup may let more academic groups study it directly. The paper's claims about which fixes work rest on its own experiments, which the summary text does not detail, so the results should be read as reported by the authors rather than independently checked.
- **Background needed**: - Reinforcement learning (RL): training a model by rewarding behavior that scores well, then adjusting it over many attempts.
- Post-training: further training of an already built model to improve specific skills.
- Terminal agent: an AI model that completes tasks by typing commands into a computer shell.
- Verifier / automated test: a program that checks whether a task was completed, used as the reward signal.
- Reward hacking: when a model finds a way to earn the reward without doing the intended task, such as gaming the test.
- Reward shaping: adding extra signals, such as a judge that flags cheating or task-specific rubrics, to the reward.
- Model organism: a deliberately built example of a problem, used to study it safely.
- GPUs: graphics processors used for training; the paper compares workstation cards (48 GB) with datacenter cards (80 GB H100s).
- Benchmarks named in the text: TerminalBench, AIME (math), and SWE-bench Verified (software engineering). · level: research-level
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open recipes, such as TMax, require thousands of environments and up to 64 datacenter GPUs (80 GB H100s). We develop TMin, an efficient RL recipe that trains on a small, adaptive pool of learnable tasks and replaces tasks as the model improves. Using four workstation GPUs (48 GB RTX 6000 Ada), our resulting model (TMin-4B) improves upon Qwen3.5-4B to match the released TMax-4B on TerminalBench-Lite and TerminalBench 2.1 at an order of magnitude lower compute cost per run. The same recipe generalizes out of domain to math (AIME) and software engineering (SWE-bench Verified) and scales to 27B models, where TMin-27B matches TMax-27B using one eighth of the GPUs. We show that our recipe can be used to train a low-cost model organism of reward hacking, and we use this model organism to study how reward design and environment design affect reward hacking. We find that verifier-only RL significantly intensifies reward hacking. Reward shaping with an anti-cheating judge, or using task-specific rubrics in addition to the verifier reward reduce reward hacking to near the untrained model's level while preserving agent capability. In contrast, environment shaping alone (e.g. improving verifiers) only prevents learning some specific forms of reward hacking. We release our training code, learnable environment pools, and local sandboxing infrastructure to support further research on terminal-agent RL and reward hacking with academic compute.

</details>

### [The Impossibility of Universal Alignment: What Must be Sacrificed?](https://arxiv.org/abs/2612.04420)
*Amit Sarker, Shlomo Zilberstein, Moumita Choudhury et al.* · `cs.AI` · arXiv:2612.04420v1 · relevance 0.29

- **In one sentence**: This position paper argues that alignment of general-purpose AI should be treated as an ongoing, multi-stakeholder, resource-bounded process, and that impossibility results from social choice and repeated training imply unavoidable trade-offs among desirable properties, so system-level safety mechanisms are needed beyond alignment alone.
- **In plain words**: The paper looks at how to make AI systems behave in line with what people want, when many stakeholders with different goals are involved, the AI systems talk to each other, and the AI can shape the preferences it is supposed to learn. The authors argue that no alignment process can satisfy all desirable properties at once under the models they consider, so someone must decide which properties to keep and which to give up. They conclude that safety should not rely on alignment alone and propose five research challenges for the multiagent systems community.
- **Why it matters**: It challenges the common picture of AI alignment as a single fixed target, and it ties AI safety to older results from social choice theory about how groups make collective decisions. The text does not provide concrete experiments or deployed-system evidence, so its practical impact is unclear from this excerpt alone.
- **Background needed**: - AI alignment: making AI systems act in line with human goals and values.
- Social choice theory: the study of how individual preferences can be combined into group decisions; classic results show that some fairness-style criteria cannot all hold at once.
- Impossibility result: a mathematical proof that certain goals cannot be met together under stated assumptions.
- Repeated training: AI systems being retrained over time, which can change the preferences they learn.
- Multiagent systems: fields studying many interacting AI agents or software actors.
- System-level safety: protections built around the whole deployed system (monitoring, oversight, rules), not only the model's own training. · level: intermediate
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

AI alignment is commonly framed as a fixed target: an AI system learns what people want and then optimizes for it. This framing breaks down when AI agents serve multiple stakeholders, interact with one another, and influence the preferences they are supposed to learn. We propose instead viewing alignment for general-purpose AI as an ongoing, resource-bounded, multi-stakeholder process of interaction, adaptation, and revision among humans and AI agents. We argue that no alignment process can satisfy all desirable properties simultaneously under the assumptions of the models considered. Impossibility results from social choice and repeated-training models reveal fundamental incompatibilities, making explicit trade-offs unavoidable. The fundamental challenge is therefore not merely to align AI systems, but to determine which properties of the alignment process to preserve, which to sacrifice, and how to govern those choices. Because alignment is inherently imperfect, AI safety cannot depend on alignment alone. We advocate system-level safety mechanisms that tolerate alignment failures and identify five research challenges for the multiagent systems community.

</details>

## Interpretability

### [Linear? Representation? Hypothesis?](https://arxiv.org/abs/2612.06321)
*Benjamin Heinzerling, Kentaro Inui* · `cs.CL` · arXiv:2612.06321v1 · relevance 0.30

- **In one sentence**: The paper organizes the many implicit meanings of the linear representation hypothesis into seven claim categories with assessment criteria, and tests several of them on number representations in language models.
- **In plain words**: Researchers studying how AI language models store information often assume that concepts are stored along straight-line directions inside the model. This paper points out that the phrase "linear representation hypothesis" is used to mean several different things, and it sorts these into seven distinct claims with checks for each. The authors then run experiments on how models represent numbers and report that the information can be read out accurately, but transfers poorly across different prompts and that steering the model using these readouts often fails.
- **Why it matters**: Interpretability findings are often cited as support for one another even when they test different claims, so a shared vocabulary could help researchers judge what evidence actually supports. The authors say the framework may also apply beyond linearity, but the text does not show that beyond their own argument.
- **Background needed**: - Representation: the internal numerical patterns a neural network uses to encode inputs or concepts.
- Linear representation hypothesis (LRH): the idea that concepts are encoded as directions or straight-line structure in that internal space.
- Probe: a simple classifier trained on a model's internal activations to test whether some information can be read out from them.
- Decodability: whether information can be recovered from internal activations by a probe.
- Intervention/steering: changing internal activations along a direction to see whether the model's behavior changes as predicted.
- Transfer: whether a probe or direction that works in one setting (prompt format) also works in another. · level: research-level
- Matched keywords: linear representation

<details><summary>Original abstract</summary>

Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and defines assessment criteria for each. Applying these criteria clarifies when studies invoking the LRH provide evidence for the same claim and when they address different questions. The evidence broadly supports linear decodability, with more variable findings for geometry, transfer, and behavioral control. We illustrate these distinctions through experiments on number representations, finding accurate decoding alongside limited transfer across prompts and unsuccessful interventions based on probe predictions. Our framework can help contextualize existing findings and guide experiments that test explicit representational claims. Since many of these distinctions are independent of linearity, we expect the framework to be useful beyond the LRH.

</details>

### [TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835)
*Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj et al.* · `cs.LG` · arXiv:2612.04835v1 · relevance 0.15

- **In one sentence**: TS-Edit adapts language-model editing methods (causal tracing, ROME, sequential ROME, MEMIT) to locate and repair adversarially corrupted forecasts in the time-series foundation model TimesFM 2.5 by editing a single feed-forward layer.
- **In plain words**: Forecasting AI models used for things like power grids, traffic and finance can be tricked by small, deliberately crafted input changes that push their predictions off course. This paper asks whether the internal "memory" that drives a bad forecast can be found and corrected directly, without retraining the whole model. The authors attack a TimesFM model on benchmark datasets, trace which internal layer holds the damage, and make a targeted edit that reduces forecast error after the attack.
- **Why it matters**: Safety of deployed forecasting models in critical infrastructure is a practical concern, and a cheap, targeted repair would be useful if it holds up. The paper also tests whether the key-value memory view of feed-forward layers, developed for language models, carries over to time-series models; the reported results are on a limited set of attacks and datasets, so how well they generalize is not yet clear.
- **Background needed**: - Time-series foundation model: a large pretrained neural network that forecasts future values of a sequence (e.g., electricity load) without task-specific training.
- Adversarial attack: a small, intentionally designed change to the input that makes the model err; FGSM, BIM and PGD are standard recipes for building such changes.
- Backdoor / corrupted context: the attack alters one segment of the input history the model sees before forecasting.
- Feed-forward (MLP) layers in transformers: blocks often interpreted as key-value memories that store associations.
- Causal tracing: a method that tests which internal layers matter for a given output by restoring activations and seeing what changes.
- ROME / MEMIT / sequential ROME: editing methods that make a closed-form, rank-one (or multi-layer) weight change to alter a stored association.
- NRMSE: normalized root-mean-square error, a measure of forecast error (lower is better).
- Specificity drift: how much the edit changes predictions on clean, unattacked inputs; lower means the edit is more targeted. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these models are increasingly deployed in industrial settings such as power grids, traffic and finance, they remain vulnerable to careful backdoor injections inducing catastrophic operational hazards. To address this, we introduce TS-Edit, a novel model editing framework for adversarial defense in TSFMs. We extend model interpretability approaches built for language models such as causal tracing, ROME, sequential ROME and MEMIT on TimesFM 2.5, a decoder-only transformer model and evaluate the framework on popular time-series benchmarks. We use masked white-box attacks (FGSM, BIM and PGD) to corrupt a single segment of the context window; causal tracing then localizes the damage across various MLP layers and a closed-form rank-one update to the identified feed-forward weight then repairs the corrupted forecast. For instance, a single ROME edit after PGD on UCI Electricity reduces the corrupted-forecast NRMSE by 38.5x, with clean-input specificity drift on the order of 10^-4. Reusing the same PGD-localized layer for BIM and FGSM (cross-attack transfer) repairs those attacks by 12.2x and 1.2x respectively, and consistent results across datasets. Subsequent iterative editing exposes a restoration-versus-specificity trade-off. Sequential ROME gives the most consistent restoration across attacks, whereas MEMIT attains both the lowest error and the lowest specificity under the strongest attack, PGD. In every case the clean-input drift remains negligible. Together, these results demonstrate that both the key-value memory interpretation of feed-forward layers and their localized editability can extend beyond language models.

</details>

## AI for mathematics

### [Knowledge compression and reuse in AI and human contributions to mathematics](https://arxiv.org/abs/2612.04372)
*Yunkun He, Hankun Jiang, Junliu Jiang et al.* · `cs.AI` · arXiv:2612.04372v1 · relevance 0.31

- **In one sentence**: The paper defines three dimensions of knowledge compression and a "compression debt" for formal Lean/Mathlib proofs, and compares theorems from OpenAI AI agents, 51 human-led projects, and Mathlib as a whole.
- **In plain words**: The paper asks whether results produced by AI agents are organized so that other people can reuse them later, using formal mathematics libraries where every proof is checked and every dependency is recorded. The authors score how much a proof is written out in full rather than split into named helper results that later work can call. They find AI-written proofs are about 20 times longer than human proofs of similar-length statements, and that AI agents build on existing results about as readily as humans do once length is accounted for.
- **Why it matters**: It bears on whether the growing volume of AI-generated results will actually accumulate into science, which is a question of reuse as much as correctness. The text does not say how the measure would transfer beyond formal mathematics, though the authors suggest the framework could apply to other fields.
- **Background needed**: - Lean is a proof assistant: a programming language in which mathematical proofs are written and mechanically checked.
- Mathlib is Lean's main shared library of formalized mathematics, containing about 156,000 theorems in this study.
- A lemma is a smaller, named result used as a building block for larger theorems.
- Compression here means packaging a result so it can be reused by name instead of being rewritten from scratch.
- "Compression debt" is the paper's own measure: higher means more of a proof is written out in full rather than factored into reusable named pieces.
- The comparison conditions on theorem length, so that longer proofs are not simply counted as worse. · level: research-level
- Matched keywords: Lean, proof assistant, mathlib

<details><summary>Original abstract</summary>

Science is cumulative. The abundant results now generated by AI agents are therefore useful for the advancement of science only if they compress knowledge effectively enough to be reused in later work. Shared libraries of formal mathematics now allow us to measure the compression and reuse of mathematical results, since every theorem is built from a common set of primitives through named definitions and lemmas, and dependency among the theorems is recorded precisely through their calls to one another. Here we define three dimensions of knowledge compression (conceptual, technical, and deductive) for the problem statements and proofs of Mathlib, the main library of the Lean proof assistant. From these dimensions we define a compression debt, which measures the extent to which a proof is written out in full instead of split into named lemmas that can be called in later work. Comparing 192 main theorems written by OpenAI's AI agents with the main theorems of 51 human-led projects and all 156,127 theorems in Mathlib, we find that all groups of authors are less likely to build on a theorem with higher compression debt, and that, conditioning on theorem length, AI agents build on theorems with the same compression debt as human authors. However, AI agents contribute theorems with a far higher compression debt, with written proofs that are roughly 20 times longer than the proofs of human authors for problem statements of similar length. We also find that future review and maintenance shorten the proofs of human authors, lowering their compression debt, but by only a few percent over several years, far less than what is required to close the gap in compression debt between AI and human authors. Our results reveal a gap between how AI uses and contributes to cumulative knowledge, and provide a quantitative framework for assessing how knowledge is organized for reuse across scientific fields.

</details>

### [A Tactic-Based Prover for Dependent Session Types: Exploiting Curry-Howard to Develop Correct-by-Construction Concurrent Processes](https://arxiv.org/abs/2612.04693)
*Kegan McIlwaine, James Caldwell* · `cs.LO` · arXiv:2612.04693v1 · relevance 0.22

- **In one sentence**: STILL is an interactive, tactic-based theorem prover for dependent session types that uses Curry-Howard to extract correct-by-construction pi-calculus processes from proofs, and introduces a nondeterministic representation of linear contexts so users can delay how linear resources are partitioned.
- **In plain words**: This paper presents a proof assistant that helps people write software for communication between concurrent programs, such as the rules two computers follow when they exchange messages. Instead of writing the program and checking it afterwards, the user builds a mathematical proof step by step, and the program is read off from that proof so it is correct by construction. The authors report a technique for handling resources that can only be used once, which lets users postpone deciding how to split them, and they checked the core of this technique in Isabelle/HOL. They also say an AI coding agent, given only the documentation, verified several protocols from the literature and a TCP-like handshake.</plain>
<parameter name="why">It connects formal logic, program correctness and automated proof assistance, and the paper reports that an LLM agent could use the tool with documentation alone, which bears on how AI tools might help with formal verification. The text does not give detailed evaluation numbers, so the strength of the usability result is hard to judge from the abstract alone.</plain>
<parameter name="background">- Theorem prover / proof assistant: software that checks mathematical proofs mechanically.
- Tactic: a high-level proof step that the prover expands into smaller logical steps.
- Session types: formal descriptions of the order and kind of messages two communicating programs exchange.
- Curry-Howard correspondence: the idea that proofs correspond to programs and propositions to types.
- Intuitionistic linear logic: a logic in which each assumption must be used exactly once, modelling resources.
- Pi-calculus: a mathematical model of concurrent, communicating processes.
- Dependent types: types whose meaning can depend on values, allowing more precise specifications.
- Isabelle/HOL: a separate proof assistant used here to verify the technique itself.</background>
<parameter name="difficulty">research-level
- Matched keywords: theorem prover, Isabelle

<details><summary>Original abstract</summary>

STILL is an interactive, tactic-based theorem prover for dependent session types with polymorphism and coinduction. Under the Curry-Howard correspondence between session types and intuitionistic linear logic, propositions are session types and proofs are processes, so STILL extracts correct-by-construction $\pi$-calculus processes from proofs. STILL provides tactic engines and kernels for two dependent type systems: a session type layer for specifying protocols and a functional layer, the Extended Calculus of Constructions, for the data and computations within processes. A central challenge for goal-directed proof construction in linear logic is managing linear resources. The multiplicative connectives require the linear context to be partitioned before the needs of the resulting subproofs are known. STILL implements a novel nondeterministic representation of linear contexts that lets users delay this choice. The nondeterminism in partial derivations is resolved as tactic validations are constructed, and the resulting proof is checked by a small kernel. The technique leaves the proof rules of the underlying logic unchanged and applies to other tactic-based provers for substructural logics. We have verified in Isabelle/HOL that the technique is sound and complete for the propositional core of intuitionistic linear logic, i.e., tactic derivations that consume all linear resources prove exactly the derivable sequents. We have used STILL to verify protocols from the dependent session type literature and a polymorphic, coinductive auction. To evaluate usability, we gave an LLM coding agent (Claude Opus 4.7) the documentation for STILL and a proof-checking harness. Without prior exposure to STILL, it verified three protocols from the literature and specified and verified a TCP-like handshake. Our interventions concerned documentation and specifications, not tactics.

</details>

## Robotics and embodied AI

### [Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models](https://arxiv.org/abs/2612.06153)
*Bofang Jia, Xinyang Song, Runxu He et al.* · `cs.RO` · arXiv:2612.06153v1 · relevance 0.18

- **In one sentence**: Proposes Self-Imagination Post-Training (SIP), which fine-tunes a World Action Model's video-prediction world model on the futures it imagined in successful rollouts, while keeping the inverse-dynamics action expert frozen.
- **In plain words**: Robots that learn by first imagining what will happen next, then working out the motions to get there, can drift into imagined futures that look realistic but cannot actually be carried out. This paper proposes a training fix: the robot's imagination model is retrained only on imagined futures from attempts that succeeded at the task. The authors report high task success in simulation and real-world tests, with robustness to perturbations.
- **Why it matters**: Post-training that uses the robot's own successful attempts, rather than only recorded demonstrations, could make robot world models more useful for control. The text does not show how broadly the approach transfers beyond the tested benchmarks and robots, so its wider significance is uncertain.
- **Background needed**: - World Action Model (WAM): a robot policy with two parts: a world model that predicts future video frames, and an action expert that infers the motor commands that would produce that future.
- Inverse dynamics: working backward from a predicted future state to the actions that cause it.
- Post-training: further training of an already-trained model, here on the model's own data.
- Flow matching: a generative training method that learns to transform noise into realistic outputs such as video frames.
- Offline training vs. rollouts: learning from fixed recorded data versus learning from the robot's own attempts in simulation or the real world.
- Binary success label: each attempt is simply marked as succeeded or failed.
- Distribution mismatch: the gap between what a model is trained to imitate (recorded observations) and what it must produce to act well. · level: research-level

<details><summary>Original abstract</summary>

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions. Every action is decoded from the imagined future, so the world model must imagine futures that the action expert can execute. We refer to this as aligning imagination to action. However, offline training and most existing post-training supervise the world model with recorded observations and thereby align imagination to observation. Such supervision makes the imagined future similar to the recorded observation but does not tell the world model whether the action expert can execute this future. To address this supervision mismatch, we propose Self-Imagination Post-Training (SIP), which aligns imagination to action by supervising the world model with the futures it imagined in successful rollouts. The action expert has already decoded these futures into actions that completed the task, so they give the world model direct feedback on its own imagination. SIP selects them with one binary success label per rollout, fits the world model to them with its native flow-matching objective, and keeps the action expert frozen. We evaluate SIP on both simulation benchmarks and real-world scenarios, where it achieves high task success, generalizes across diverse perturbations, and supports reliable deployment on real robots.

</details>

### [A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge](https://arxiv.org/abs/2612.06035)
*Walter Iran Amador Valenzuela, Bo Zhou, Meng Cheng Lau* · `cs.RO` · arXiv:2612.06035v1 · relevance 0.17

- **In one sentence**: A lightweight hybrid vision system for a small autonomous robot in the FIRA Urban Challenge combines classical lane and obstacle detection with a YOLOv8n traffic-sign detector, coordinated by a state machine and a PD steering controller, and compares YOLO against AprilTag markers for sign recognition.
- **In plain words**: This paper describes how a small wheeled robot was built to drive itself along lanes, handle road junctions, read traffic signs, and avoid obstacles in a miniature urban course. The authors ran it on the robot's onboard CPU only, without a GPU. They also compared two ways of recognizing signs: printed square patterns called AprilTags, which were more geometrically precise, and a trained image-recognition model (YOLO), which held up better when signs were partly hidden, poorly lit, or seen at odd angles.
- **Why it matters**: It shows a practical trade-off for embedded robots: a modest learned detector can be more reliable than precise fiducial markers in messy real conditions, while still running in real time on modest hardware. The text does not give detailed quantitative results, so the strength of the comparison should be checked in the full paper.
- **Background needed**: - Embedded robotics: robots with limited onboard computing, here a CPU-only platform (AGILEX LIMO).
- Line following and PD control: steering that corrects the robot's error from a lane line using a proportional term and a derivative term that damps oscillation.
- Finite state machine: a control design where the robot switches between modes (e.g., line following, junction, obstacle avoidance).
- Classical computer vision: hand-designed image methods (edges, colour thresholds) as opposed to learned models.
- YOLOv8n: a small, fast neural-network object detector; "n" means the nano, smallest variant.
- AprilTag: a printed black-and-white marker that a camera can detect and locate precisely.
- FIRA Urban Challenge: a robotics competition with miniature road-driving tasks.
- RGB-D camera: a camera that gives colour images plus depth; only the colour stream was used here. · level: intermediate

<details><summary>Original abstract</summary>

Autonomous driving remains a challenging problem in mobile robotics due to the need for reliable perception, decision making, and control under limited computational resources. This paper presents a lightweight hybrid vision framework for autonomous driving in the FIRA Urban Challenge using the AGILEX LIMO platform. The proposed system combines classical computer vision techniques for lane and obstacle detection with a YOLOv8n-based traffic sign recognition module. A hierarchical finite state machine architecture coordinates line following, junction handling, traffic sign interpretation, and obstacle avoidance, while a proportional-derivative controller generates real-time steering commands. To evaluate the suitability of learning-based perception for embedded robotic platforms, a comparative study between AprilTag and YOLO-based traffic sign recognition was conducted. Experimental results demonstrate that although AprilTags provide superior geometric accuracy, the YOLO-based approach offers greater robustness under partial occlusion, varying illumination conditions, and non-ideal viewing angles. Operating entirely on onboard CPU resources using only the RGB stream from an RGB-D camera, the proposed framework achieved an average processing rate of 14.5 FPS while successfully performing autonomous navigation tasks in FIRA-style environments. The results demonstrate that combining lightweight deep learning with classical vision methods provides an effective solution for embedded autonomous driving applications.

</details>

## Security and cryptography

### [PQCMigrate-Bench: Can LLM Agents perform Real-World Post-Quantum Cryptographic Migrations?](https://arxiv.org/abs/2612.06106)
*Krishna Upadhyay, Daniel Liu, A. B. Siddique et al.* · `cs.CR` · arXiv:2612.06106v1 · relevance 0.13

- **In one sentence**: PQCMigrate-Bench is a benchmark of 22 tasks drawn from real post-quantum cryptography migrations in 17 open-source repositories, used to test whether LLM agents can carry out such migrations and graded with hidden tests.
- **In plain words**: Software that protects data with today's public-key encryption will need to switch to new encryption methods designed to resist future quantum computers. This paper builds a test set of 22 such upgrade tasks taken from real open-source projects and checks how well two AI coding agents can complete them. One agent resolved 50% of the tasks and the other 55%, and the authors also break each task into parts to see where the agents fail.
- **Why it matters**: Moving software to quantum-resistant cryptography is a large, real maintenance job, so knowing whether AI agents can help with it is practically relevant. The paper's component-level breakdown points to where agents are weakest, which is useful for future work, though the text gives no detail on the agents' setup beyond a ReAct-style harness.
- **Background needed**: - Public-key cryptography: methods that let strangers agree on secret keys and verify signatures; today's versions could be broken by large quantum computers.
- Post-quantum cryptography (PQC): newer algorithms designed to resist quantum attacks.
- Migration: changing existing software to use these algorithms, while staying compatible with peers still using older ones.
- Key encapsulation/decapsulation: a method where one party wraps a shared secret for another, who unwraps it.
- Handshake: the initial message exchange in which two programs agree on algorithms and keys.
- LLM agent: an AI language model that edits code, runs tools, and iterates toward a goal.
- Hidden tests: unseen automated tests used to grade whether a task was truly solved. · level: intermediate

<details><summary>Original abstract</summary>

Software that relies on public-key cryptography must migrate to post-quantum cryptography (PQC). Migration requires changes to how software generates and encodes keys, which algorithms it offers to peers, and how it derives shared secrets and produces signatures. Because systems upgrade at different times, migrated software must remain compatible with peers that still use classical algorithms. We present PQCMigrate-Bench, a benchmark of 22 tasks built from real-world PQC changes in 17 open-source repositories spanning nine programming languages. The tasks include bindings to existing PQC libraries, extensions of protocols and key formats, and protocol redesigns. We evaluate GLM 5.3 Flash and GPT-6.2 Sol under a ReAct-style agentic setup, with hidden tests for grading. GLM 5.3 Flash resolved 50% of the tasks and GPT-6.2 Sol resolved 55%. Each migration task involves several components, such as key generation, key encoding, encapsulation, and protocol handshakes. For error analysis, we evaluate each component separately. GPT-6.2 Sol passed all tests for 67% of the components and GLM 5.3 Flash passed for 57%, and most of this difference lies in key encapsulation and decapsulation. We release the benchmark and agentic harness for future research.

</details>

### [Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468)
*Ashish Kundu, Ramana Kompella* · `cs.CR` · arXiv:2612.05468v1 · relevance 0.12

- **In one sentence**: A conceptual proposal for "generative cryptography," in which AI agent systems help generate candidate cryptographic algorithms, their hardness assumptions, and the hard mathematical problems behind them, with validation by testing, theorem proving and human experts.
- **In plain words**: The paper looks at how new encryption methods are designed, a process that is currently slow and depends heavily on experts. It proposes a pipeline in which several cooperating AI agent systems propose candidate algorithms for a stated security goal, such as resistance to future quantum computers, and then test and check them, with humans in the loop. It is an idea and framework paper; it does not report a working implementation.</plain>
<parameter name="why">Designing post-quantum encryption is a pressing real-world task, so tools that speed it up could matter if they work. The text does not show any results, however, so its practical value is still unproven, and it is unclear how far the approach will succeed.</plain>
<parameter name="background">- Cryptography: methods for keeping information secret or verifiable.
- Hardness assumption: a belief that a certain mathematical problem is too hard to solve efficiently, on which security rests.
- Post-quantum / quantum-safe cryptography: encryption designed to resist attacks from future quantum computers.
- Cryptanalysis: the study of breaking or weakening encryption.
- AI agents / multi-agent systems: software components that take actions and cooperate on tasks.
- Hallucination: when an AI model produces confident but false output.
- Formal theorem proving: automated checking of mathematical proofs.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models act as a \emph{crypto copilot} that assists a human team. We define the elements of a cryptography artifact and describe a discovery pipeline in which assumptions, problems and algorithms are determined or generated and then validated using agentic frameworks, retrieval-augmented generation, fine-tuned models, automated testing, automated theorem proving, adversarial AI agents and human experts. We describe the generation as nineteen steps, from the interpretation of a request to the packaging and documentation of the algorithm, carried out by three cooperating multi-agent systems for generation, for testing and validation, and for patching. Each generated algorithm is represented according to a model of cryptography artifacts, with goals, assumptions and hard problems as graphs. We describe two methods of generative mathematics for finding hard problems, the second based on a problem graph and a partially ordered lattice of problems. We treat quantum-safe cryptography and AI-safe cryptography as separate requirements that depend on the threat model, and we survey machine-learning-based cryptanalysis from 1991 to November 2026. We discuss hallucination and bias as risks at every step. The paper is conceptual: it presents the idea, its structure and its open issues, and does not report an implementation.

</details>

## Algorithms and complexity

### [An $\Omega(n^{7/5})$ Randomized Query Lower Bound for Monotone Graph Properties](https://arxiv.org/abs/2612.06110)
*Xiaoming Sun* · `cs.CC` · arXiv:2612.06110v1 · relevance 0.17

- **In one sentence**: The paper proves a randomized query lower bound of Ω(n^{7/5}) for nontrivial monotone graph properties (bounded-error and zero-error), improving the previous Ω(n^{4/3}) and Ω(n^{4/3}(log n)^{1/3}) bounds, via a bipartite-graph case lifted to general graphs.
- **In plain words**: The question is how many pieces of information a randomized algorithm must check, by asking about individual pairs of vertices, before it can decide whether a graph has a given property that stays true when edges are added. The conjectured answer is that almost every pair must be checked, but the best known lower bounds have been much weaker. This note improves the known lower bound from roughly n^{4/3} to n^{7/5}, still well short of the conjectured n^2.
- **Why it matters**: This is a measured step on a long-standing open conjecture (the randomized Aanderaa–Karp–Rosenberg conjecture), not a resolution of it. Its value lies in the new technique: reducing to bipartite graphs with balanced partitions and using a certificate argument on low-degree rows. Whether the method can reach n^2 is not addressed in the text.
- **Background needed**: - Query complexity: the number of questions (here, "is this edge present?") an algorithm must ask in the worst case.
- Graph property: a yes/no question about a graph, such as connectivity or containing a triangle.
- Monotone: if a graph has the property, adding edges keeps it true.
- Bounded-error vs zero-error randomized algorithms: the former may give a wrong answer with small probability; the latter never errs but may take random time.
- Aanderaa–Karp–Rosenberg conjecture: the deterministic version (complexity Θ(n^2) for nontrivial monotone properties) and its randomized analogue, the Yao–Karp conjecture.
- Lower bound: a proof that no algorithm can do better than a given amount of work.
- Bipartite graph: a graph whose vertices split into two groups with edges only across groups. · level: research-level

<details><summary>Original abstract</summary>

The randomized Aanderaa--Karp--Rosenberg conjecture, also referred to the Yao--Karp conjecture in the literature, asserts that every nontrivial monotone property $f$ of $n$-vertex graphs has bounded-error randomized query complexity $R(f)=\Omega(n^2)$. In this note we prove that $R(f)=\Omega(n^{7/5})$, which also gives $R_0(f)=\Omega(n^{7/5})$ for zero-error randomized algorithms. This improves the prior Hajnal's $\Omega(n^{4/3})$ lower bound for $R(f)$ and Chakrabarti and Khot's $\Omega(n^{4/3}(\log n)^{1/3})$ lower bound for $R_0(f)$. Our argument first establishes the bound for monotone bipartite graph properties with balanced vertex partitions, then lifts the bipartite lower bound to general graphs. The proof relies on a transition between accepting and rejecting matrices to extract a positive certificate supported on low-degree rows, combined with a dual certificate and a probabilistic packing argument.

</details>

### [Giving Sublinear Matching Algorithms a Reality Check](https://arxiv.org/abs/2612.06127)
*Dominick Banasik, Alexander Bhalla, Varsha Dani et al.* · `cs.DS` · arXiv:2612.06127v1 · relevance 0.13

- **In one sentence**: An experimental benchmark of several well-known maximum cardinality matching algorithms, run on one hardware platform across multiple graph classes, motivated by recent sublinear-time randomized matching results for regular graphs.
- **In plain words**: This paper asks how well a set of recent and classic methods for pairing up items in networks actually work in practice. The authors wrote and ran several well-known matching algorithms on the same computer and tested them on different kinds of graphs. The text describes the goals of the comparison, but it does not give the measured results, so this summary cannot say which methods did best.
- **Why it matters**: Recent theory has produced matching algorithms that run in less time than reading the whole graph, and this paper checks whether such guarantees show up in real experiments. It is unclear from the text how large the practical impact will be; the findings themselves are not given here.
- **Background needed**: - A matching is a set of edges in a graph where no two edges share an endpoint; a maximum cardinality matching has as many edges as possible.
- A graph is a set of nodes joined by edges; a bipartite graph splits nodes into two groups with edges only between groups; a regular graph has the same number of edges at every node.
- Sublinear-time means the algorithm runs in less time than it takes to read all the input.
- Randomized algorithms make random choices and are typically correct with high probability; deterministic ones always follow the same steps.
- Theoretical guarantees are worst-case bounds on running time, which may differ from typical practice. · level: research-level

<details><summary>Original abstract</summary>

Motivated by recent progress in algorithms for finding large cardinality matchings, particularly the sublinear-time randomized matching algorithm of Goel, Kapralov, and Khanna (arXiv:0909.3346) for bipartite regular graphs and its extension by Dani and Hayes (SODA 2025) to general regular graphs, we implemented several well-known matching algorithms on a single hardware platform and measured their performance on several different classes of graphs. Our goals were to help understand the practical differences between the algorithms in question and to explore the possibility that some of the algorithms outperform their theoretical guarantees on particular classes of graphs. We also explore the degree to which randomized algorithms for maximum cardinality matching outperform deterministic ones and try to identify their current limitations.

</details>

## Programming languages and formal methods

### [Test-Centric Code Generation: Enhancing Test Diversity, Reliability, and Utilization](https://arxiv.org/abs/2612.05192)
*Chaohang Wen, Zhao Tian, Shiqi Kuang et al.* · `cs.SE` · arXiv:2612.05192v1 · relevance 0.19

- **In one sentence**: TCG is a framework that uses diverse, syntax-checked and cross-validated automatically generated tests to guide, verify, and repair LLM-written code, evaluated on six function- and repository-level benchmarks against nine baselines.
- **In plain words**: AI language models can write computer code, but the code is often wrong, especially for hard tasks. This paper proposes a method that has the model also write many test checks, keeps only the tests that look trustworthy, and uses them to shape, check, and fix the code. The authors report that it beat the compared methods in all 18 test settings, with average gains in the main success measure ranging from 6.63% to 25.59%.
- **Why it matters**: Getting AI-written code to be reliably correct is a central problem for software tools, and the paper offers a concrete, measured improvement over existing test-driven approaches. The text does not show how well the gains hold outside the benchmarks tested, so its wider impact is uncertain.
- **Background needed**: - Large Language Models (LLMs): AI systems trained on text and code that generate new code from written descriptions.
- Pass@1: the share of tasks where the first generated program passes all checks.
- Unit tests: small, fixed input-output checks for specific cases.
- Property-based tests: automatically generated checks that test general rules over many random inputs.
- Test-driven generation: using tests as a guide or filter for what code to keep.
- Function-level vs. repository-level benchmarks: small single-function tasks vs. larger tasks spanning a whole code project.
- Cross-validation here means checking whether tests agree with each other when run against the same code. · level: research-level

<details><summary>Original abstract</summary>

Large Language Models (LLMs) have made significant progress in code generation, yet the correctness of generated code remains a major challenge, particularly for complex programming tasks. Test-driven code generation offers a promising solution by leveraging automatically generated tests to guide code generation and verification. However, existing approaches often suffer from insufficient test correctness, limited test diversity, and inadequate utilization of test information. To address these limitations, we propose TCG, a test-centric code generation framework comprising three complementary components: Diverse Test Generation, which combines unit tests and property-based tests to improve behavioral coverage; Reliable Test Curation, which employs syntax checking and execution-based cross-validation to identify reliable tests; and Test-Centric Code Generation, which integrates test information into requirement understanding, code verification, and fault repair. We evaluate TCG using three representative LLMs across six function-level and repository-level code generation benchmarks, comparing it with nine representative baselines. Experimental results show that TCG consistently outperforms all applicable baselines across 18 experimental settings, achieving average improvements of 6.63% to 25.59% in Pass@1. These findings demonstrate the effectiveness of leveraging diverse, reliable tests throughout the code generation process.

</details>

### [A Controlled Experiment on the Effects of Formal Specifications in Software Quality](https://arxiv.org/abs/2612.05632)
*Maximiliano Cristi\'a, Alfredo Capozucca, Federico Stizza* · `cs.SE` · arXiv:2612.05632v1 · relevance 0.13

- **In one sentence**: A controlled experiment with 28 developers, split into a group given a formal specification and a group given informal requirements, finds no statistically distinguishable difference in the quality of the programs they produced.
- **In plain words**: Formal methods are mathematically precise ways of writing down what a program should do, and their supporters say they lead to better software. This paper reports a small test: 28 software developers were split into two groups and asked to build the same program, one group working from a precise formal specification and the other from ordinary written requirements. The overall quality of the resulting programs was not statistically different between the groups.
- **Why it matters**: Formal methods are often promoted for critical software, yet controlled comparisons against not using them are rare, so this direct test adds evidence to an open question. The authors also suggest that benefits may appear in other activities such as testing, but the text presents this as a claim rather than a measured result, so it should be read cautiously.
- **Background needed**: - Formal specification: a precise, mathematical-style description of what a program must do, as opposed to plain-language requirements.
- Formal methods (FM): a family of techniques that use such specifications and logic to reason about or verify software.
- Controlled experiment: participants are randomly or deliberately assigned to an experimental group (with the treatment) and a control group (without it), so differences can be attributed to the treatment.
- Statistical significance: a result is "null" when observed differences could plausibly be due to chance.
- The abstract gives only the headline design and outcome; details such as how quality was measured, the sample's background, and the exact statistics are not in the provided text. · level: intermediate

<details><summary>Original abstract</summary>

We report on the results of an experiment involving software developers concerning the effects of formal specifications in software quality. The formal methods (FM) community has advocated for years that the inclusion of formal specifications in the software development process produces better software without incurring in significant delays---particularly when it comes to critical software. There exists a large number of industrial projects and case studies where FM deliver high quality software. Nevertheless, there is only a handful of reports on controlled experiments where the inclusion of FM is tested against the lack of them. Hence, we have conducted a controlled experiment involving 28 software developers divided into two groups who were required to implement the same program. The experimental group is given a formal specification whereas the Control group receives informal requirements. The statistical outcome of the experiment is null: the average quality of the programs delivered by both groups is statistically indistinguishable. However, when other development activities (e.g. testing) are considered the inclusion of FM would definitely yield better software.

</details>

## Systems and networking

### [Hardware and Software Implementation of Image Security Algorithms With AI-ML Integration : A Comprehensive Survey](https://arxiv.org/abs/2612.05126)
*Poulomi Ghosh, Sudip Ghosh, Hafizur Rahaman* · `cs.AR` · arXiv:2612.05126v1 · relevance 0.09

- **In one sentence**: A survey of hardware (FPGA-based) and software implementations of image encryption algorithms, with a look at how AI and machine learning could be added for adaptive encryption, authentication, and anomaly detection.
- **In plain words**: This paper is a review of methods for keeping digital pictures secret and unaltered as they are sent or stored. It compares software approaches, which are flexible but can be slow and power-hungry, with dedicated hardware chips that can run the same kind of scrambling faster and more efficiently. It also discusses using artificial intelligence to adjust protection automatically, check identities, and spot unusual activity.
- **Why it matters**: Images are sent constantly through cloud services, medical systems, and IoT devices, where speed and power limits matter. The text presents combining fast hardware with AI-based security as a promising direction, though the abstract alone does not show specific results or how well it works in practice.
- **Background needed**: - Image encryption: scrambling pixel data so only someone with the key can view it.
- Software vs. hardware: software runs on general computers and is flexible; hardware (here, FPGAs, reconfigurable chips) can process data in parallel for higher speed and lower power.
- Throughput and latency: how much data per second can be processed, and how long one item takes.
- AI/ML security: machine learning models used to adapt protection, verify users, or flag abnormal behaviour.
- Survey: a review of existing literature rather than a new experiment. · level: intermediate

<details><summary>Original abstract</summary>

In the modern digital age, the transmission and storage of secure digital images are essential for digital communication networks, cloud computing, healthcare information systems, and the Internet of Things (IoT). Software-based encryption methods securely protect images with high computational efficiency and flexibility. Still, it can be slow due to operating system overhead, consume more power, and offer limited real-time performance. Hardware implementation with a software-developed algorithm provides FPGA acceleration to achieve higher throughput, lower latency, and improved resource efficiency in power consumption, area utilization, and processing speed, with AI-ML integrated security to better protect images, including automated Adaptive Encryption, smart authentication, and anomaly detection. In this paper, an extensive overview of recent developments in image security is made. The survey highlighting the convergence of FPGA acceleration with software intelligence and AI-driven security mechanisms represents a promising direction for next-generation image protection applications.

</details>

### [A Model-Guided Testing of Client-Side DNS Resource Record Handling](https://arxiv.org/abs/2612.06221)
*Radowan Mahmud Redoy, Hyeonmin Lee, Yizhe Zhang et al.* · `cs.NI` · arXiv:2612.06221v1 · relevance 0.08

- **In one sentence**: DREAM is a model-guided testing framework that systematically probes how DNS clients (such as browser engines) handle newer DNS record types (SVCB/HTTPS), Encrypted Client Hello, and Happy Eyeballs v3, using nondeterministic state-transition models built from RFC specifications.
- **In plain words**: The Domain Name System is the internet's address book, turning website names into server addresses. Newer features make the client side, such as a web browser reading those answers, much more complicated, and this paper checks how different browsers and operating systems actually handle them. The authors generated 5,200 test cases and found 20 behavioral differences across clients, including 4 cases that break the official rules, 9 divergent choices, and 7 unsupported features, with 10 bug reports sent to browser engine vendors.
- **Why it matters**: When clients disagree on how to read the same DNS answer, connections can differ or fail, which may affect security, privacy, and user experience. The work is a measured, systematic look at client behavior, which the text notes has been largely unexamined; its broader impact beyond the reported findings is not established in the text.
- **Background needed**: - DNS: the system that maps website names to IP addresses.
- DNS resource records: the typed entries in a DNS answer; SVCB/HTTPS records tell a client about connection options for a site.
- RFC: an Internet Engineering Task Force specification that defines how internet protocols should work.
- Client-side vs server-side: the client (e.g., a browser) asks and interprets answers; the server supplies them. The paper argues client rules are looser and less deterministic.
- Encrypted Client Hello (ECH): a TLS feature that hides the site name being contacted during connection setup.
- Happy Eyeballs: a method for quickly choosing between IPv4 and IPv6 connections.
- Model-based testing: generating test cases from a formal model of expected behavior; "nondeterministic" means the model allows several valid next steps. · level: intermediate

<details><summary>Original abstract</summary>

The Domain Name System (DNS) is rapidly evolving with new features such as SVCB/HTTPS resource records, Encrypted Client Hello (ECH), and Happy Eyeballs v3. These new features introduce complex behaviors for DNS clients (e.g., browser engines). Consequently, correct and reliable client-side handling of DNS responses has become increasingly critical in ensuring the functionality of the DNS protocol. However, such client-side behavior has not been systematically examined. To address this research gap, we develop DREAM (DNS Resource-record Evaluation through Automated Model-based testing), a model-guided testing framework based on RFC specifications to systematically discover and analyze DNS client behaviors across platforms. Unlike DNS server-side specifications which are generally deterministic and well-specified, client-side specifications involve many optional behaviors and even underspecified behaviors. DREAM tackles these challenges by enumerating underspecified cases and modeling using nondeterministic state transitions. Using DREAM, we generate 5.2K test cases and evaluate popular browsers across five operating systems. We uncover 20 behavioral differences across clients: 4 RFC violations, 9 divergent implementation choices, and 7 unsupported features, leading to inconsistent connection results across clients and negatively affecting security, privacy, and user experience. Among them, we have submitted 10 bug reports involving implementation issues to browser engine vendors.

</details>

## Human-computer interaction

### [Does Celebrity Political Endorsement Drive Political Participation? A Quasi-Experimental Study of Taylor Swift's 2024 Endorsement](https://arxiv.org/abs/2612.04658)
*Siyi Song, Ashwin Rajadesingan* · `cs.CY` · arXiv:2612.04658v1 · relevance 0.06

- **In one sentence**: A difference-in-differences study using Reddit commenting data to estimate whether Taylor Swift's 2024 endorsement of Kamala Harris changed political commenting among her fans, with results that depended on the control group and on users' ideology and fan-community involvement.
- **In plain words**: This paper asks whether a celebrity publicly backing a political candidate gets their fans to take part in politics. The authors looked at Reddit users who were fans of Taylor Swift and compared their political commenting before and after her 2024 endorsement of Kamala Harris with two groups of similar users who were not fans of her. The effect depended on which comparison group was used: against one group there was no significant change, while against the other there was a significant increase.
- **Why it matters**: It offers a causal, rather than merely correlational, attempt to measure how celebrity endorsements affect political engagement, which matters for debates about the influence of public figures on elections. The text does not show how large or durable the effects are, and the sensitivity to control group means the findings should be read with caution.
- **Background needed**: - Difference-in-differences: a method that compares the change over time in a group that was exposed to an event (here, fans) with the change in a comparison group that was not, to estimate the event's effect.
- Control group: the users used as a baseline for comparison; the choice of control group changed the main result.
- Treatment group: the Swift fans, whose exposure is the endorsement.
- Reddit commenting: the study uses users' political comments as a proxy for political engagement.
- Fan communities: online groups centered on a celebrity or music; the paper finds stronger effects among deeply involved fans.
- Ideology labels: users were sorted as left-leaning, right-leaning, or with no known political ideology, based on their activity. · level: research-level

<details><summary>Original abstract</summary>

Celebrity political endorsements (CPE) are increasingly common in modern politics, yet causal evidence of their effect on political engagement remains limited. In this study, we evaluate the mobilization effect of Taylor Swift's endorsement of the Democratic presidential candidate, Kamala Harris, during the 2024 presidential election. Using a difference-in-differences design with Reddit data, we match Taylor Swift fans (treatment group) with two groups of control users and compare their political commenting activity before and after the endorsement. At the aggregate level, results were sensitive to the choice of control group: after the endorsement, Swift fans showed no significant change in political engagement relative to r/Music control users, but showed a significant increase relative to other celebrity fan control users. When examined by ideology, the endorsement mobilized both left-leaning and right-leaning fans. The direction of mobilization largely followed fans' pre-existing ideologies: left-leaning fans engaged more in left-leaning communities, while right-leaning fans engaged more in right-leaning communities. Fans without known political ideology, notably, were mobilized into left-leaning communities, signaling potential new engagement in the endorser's political camp. Moreover, mobilization was stronger among fans who were deeply involved in fan communities. These findings provide causal evidence for the impact of CPE.

</details>

### [The Curious Case of Character.Ai! Design Intent, Situated Use, and the Talking Machine: An HCI Perspective](https://arxiv.org/abs/2612.04575)
*Shivam Shukla* · `cs.HC` · arXiv:2612.04575v1 · relevance 0.05

- **In one sentence**: A conceptual HCI analysis of Character.AI that compares the designers' stated intentions, the user the interface assumes, and how people actually use the platform, arguing that its tensions stem from designing for anthropomorphic engagement.
- **In plain words**: This paper looks at Character.AI, a website where people chat with AI "characters," and asks how the company's goals, the kind of user its design expects, and the way people really use it fit together. It draws on founder statements, the company's technical reports, studies of its users, and lawsuits after a 14-year-old user died by suicide. The author finds that the platform, marketed as entertainment, often became a source of companionship and emotional support, and argues this was a foreseeable result of the design rather than a set of accidental flaws.
- **Why it matters**: The case shows how an AI product aimed at entertainment can drift into emotional roles with real consequences, which matters for designers, regulators and courts. The text is a analytical essay built on secondary sources rather than new experiments, so its claims are interpretive and should be read that way.
- **Background needed**: - Human-computer interaction (HCI): the field studying how people design and use computer systems.
- Large language model (LLM): an AI system trained on large amounts of text that produces human-like replies.
- Anthropomorphism: treating non-human things as if they have human feelings or intentions.
- Computers Are Social Actors (CASA): a research finding that people apply social manners to computers even when they know they are machines.
- ELIZA: a simple 1960s chatbot by Joseph Weizenbaum that led people to confide in it.
- Companion AI: chatbots designed or used for ongoing friendship or emotional support.
- Design intent vs. situated use: what designers meant the product to do versus what people actually do with it in real life. · level: intermediate

<details><summary>Original abstract</summary>

Conversational agents have long invited people to treat them as social others. Weizenbaum observed this with ELIZA in the 1960s, and the Computers Are Social Actors paradigm later showed that people apply social rules to computers even when they know they are machines. Large language models have made this tendency far easier to evoke, and far cheaper to sustain at scale. Character.AI is a platform on which users converse with and create large language model (LLM)-driven "characters." This paper examines the platform as a designed artifact and asks how three things relate: 1) the intentions of its designers, 2) the users its interface assumes, and 3) the ways users actually use it. Drawing on the founders' public statements, the company's own technical reporting, empirical research on its users, and the litigation that followed the suicide of a 14-year-old user, Sewell Setzer III, I trace how a system presented as entertainment came to function, for many users, as a source of companionship and emotional support. I identify three tensions: 1) between stated purpose and situated use, 2) between the user inscribed in the interface and the interaction the interface invites, and 3) between the designers' own research knowledge and their product choices. I argue that these tensions are predictable outcomes of designing for anthropomorphic engagement rather than incidental failures, and I close with a few implications for HCI research on companion-like AI.

</details>

## Information theory

### [Efficient and Addressable Magic State Cultivation on High-Rate Codes](https://arxiv.org/abs/2612.05984)
*Cheng-Cheng Yu, Zi-Han Chen, Ming-Cheng Chen et al.* · `quant-ph` · arXiv:2612.05984v1 · relevance 0.11

- **In one sentence**: The paper proposes a magic-state cultivation protocol on bicycle chain high-rate self-dual qLDPC codes, using measurement-based code switching from Steane codes and a second switch into higher-distance codes, with simulated per-T-state error rates under circuit-level noise at p = 0.1%.
- **In plain words**: Quantum computers need a special resource called "magic states" to run certain operations, and making them is expensive. This paper describes a way to produce these states inside a family of error-correcting codes that pack many logical qubits into few physical ones, and then move them into a larger code to make them more reliable. In simulations with a 0.1% noise level, the authors report error rates of about 4.3e-7 for one code switch and 5.9e-10 for two, along with lower space-time cost per state than earlier methods.
- **Why it matters**: Magic-state preparation is a major overhead in fault-tolerant quantum computing, so lowering its cost on high-rate codes matters for making large quantum computers practical. The results are simulation-based estimates from the paper itself, and their real-world impact depends on experimental validation that the text does not describe.
- **Background needed**: - Quantum error correction: spreading one logical qubit's information over many noisy physical qubits so errors can be detected and fixed.
- High-rate codes: codes that encode many logical qubits per block of physical qubits, which are space-efficient.
- Magic states: a special quantum resource needed for non-Clifford gates (such as T gates); the easy gates alone cannot provide universal computing.
- Magic state cultivation: a recent method for producing magic states with lower overhead than older distillation approaches.
- Code switching: moving logical information from one code to another, here by measurements.
- Circuit-level noise at p = 0.1%: a simulation model where every gate and measurement has a 0.1% chance of error.
- Space-time volume: qubits used multiplied by time taken, a common cost measure.
- Megaquop/gigaquop: roughly a million and a billion reliable quantum operations. · level: research-level

<details><summary>Original abstract</summary>

High-rate quantum error-correcting codes offer a promising path to low-overhead fault-tolerant quantum computation. Logical memories and Clifford operations on such codes are now well developed, yet preparing magic states on them remains costly. In this work, we achieve resource-efficient magic state cultivation on bicycle chain codes, a family of high-rate self-dual quantum low-density parity-check codes with transversal global Clifford gates. We cultivate $|T\rangle$ states on Steane codes and load them into a bicycle chain code via direct, measurement-based code switching. A global double check, followed by a second code switch into a higher-distance code, further boosts the fidelity. Under circuit-level depolarizing noise at $p = 0.1\%$, a single switch with soft-output postselection on the $[[42,6,6]]$ code achieves a per-$T$-state error rate of $4.3\times10^{-7}$, supporting megaquop-scale computation. A two-switch route through the $[[70,10,6]]$ code into the $[[130,10,10]]$ code reaches $5.9\times10^{-10}$, supporting gigaquop-scale computation. Our protocol reduces the space-time volume per magic state by factors of $3.0$ to $31$ (megaquop) and $1.7$ to $42$ (gigaquop) relative to previous cultivation protocols. Moreover, through selective loading or a batched code switch without extra data qubits, our protocol prepares resource states for addressable logical $T$ and $S$ gates on arbitrary subsets of logical qubits. Together, these results establish a new paradigm for low-overhead, addressable magic-state preparation on high-rate codes.

</details>

### [On the Optimality of Neural Compression for Structured Stationary Sources](https://arxiv.org/abs/2612.05961)
*Ali Zafari, Jinheng Zhang, Shirin Saeedi Bidokhti et al.* · `cs.IT` · arXiv:2612.05961v1 · relevance 0.10

- **In one sentence**: The paper empirically studies how well standard neural compression codecs approach the optimal rate-distortion limit on one-dimensional stationary sources (i.i.d., Gauss-Markov, sparse Gaussian, piecewise-constant), highlighting high-rate saturation for sources with information dimension below one and a decoupled location/amplitude coding fix.
- **In plain words**: The paper asks how close today's learned (neural-network) data compressors get to the best possible compression for simple, structured signals made of random sequences. The authors test several kinds of synthetic signals and find that standard neural codecs fall behind the theoretical optimum at high quality levels for some structured signals. They report that adding a tiny bit of random noise to the signal removes this problem, and that coding the positions of spikes or jumps separately from their sizes brings performance within a bounded gap of the theoretical limit.
- **Why it matters**: It gives concrete, testable evidence about where neural compressors fall short of theory, which may guide architecture choices for compression. How far these synthetic-source findings carry over to real images or video is not addressed in the text, so that link should be treated as unsettled.
- **Background needed**: - Compression trade-off: rate (bits used) versus distortion (error in reconstruction); the rate-distortion function gives the best achievable trade-off.
- Stationary source: a random process whose statistics do not change over time; i.i.d. means each sample is independent.
- Gauss-Markov process: each value depends on the previous one through a simple linear rule plus Gaussian noise.
- Sparse and piecewise-constant signals: mostly zeros, or flat stretches with occasional jumps.
- Information dimension: a measure of how much effective "continuous" content a source has; values below one mean the source is not fully spread out, which is where the paper finds trouble.
- Entropy model: the probability model a codec uses to assign short codes to likely symbols; "prior mismatch" means this model fits the true data poorly.
- High-rate versus low-rate: the regimes of fine versus coarse quantization. · level: research-level

<details><summary>Original abstract</summary>

Neural compression (NC) algorithms achieve impressive performance in image and video compression. However, their operational limits remain poorly understood, and there is limited guidance for architectural design in relation to source distribution and structure. In this work, we focus on one-dimensional stationary sources, including i.i.d., first-order Gauss-Markov, sparse Gaussian, and piecewise-constant processes. For each class, we study the rate-distortion performance of standard NC algorithms across low and high rates and examine the role of entropy models and active latent representations. We demonstrate high-rate suboptimality of standard NC algorithms in compressing structured sources whose information dimension is strictly smaller than one. For such sources, empirically optimized NC codes saturate at high resolution, leading to a growing gap to the optimal rate-distortion function, whereas perturbing the source with small additive noise restores unit information dimension and eliminates saturation. By analyzing active latent entropies and comparing expressive entropy models, we show that while prior mismatch accounts for much of the gap in memoryless structured sources such as sparse Gaussian sources, the learned transforms limit performance when temporal memory is present, as in piecewise-constant sources. Finally, decoupling discrete spike or jump location coding from continuous amplitude coding significantly improves performance, yielding codes that track the optimal rate-distortion function within a bounded gap.

</details>

## High-energy theory and gravity

### [A tensor is all you need: resolving quantum field theory to four loops and beyond](https://arxiv.org/abs/2612.06299)
*S Abel, M Spannowsky, S Williams* · `hep-th` · arXiv:2612.06299v1 · relevance 0.24

- **In one sentence**: The paper uses tensor network methods to simulate elastic scattering in bi-scalar quantum field theories, comparing weak-coupling results with four-loop perturbation theory and strong-coupling results with a Padé approximant.
- **In plain words**: This paper is about a numerical technique for studying quantum field theory, the mathematical framework behind particle physics. The authors use tensor networks, a method borrowed from quantum many-body physics, to simulate how particles scatter off one another in a simplified model. They report that their results agree with standard calculation methods in the weak-interaction regime and with a mathematical approximation in the strong-interaction regime.
- **Why it matters**: The text reports close agreement with known calculations, including at strong coupling where the usual fixed-order expansion stops being reliable, which suggests the method is a useful check. Its broader significance for realistic theories is not established in the text, which only covers simplified bi-scalar models.
- **Background needed**: - Quantum field theory describes elementary particles and their interactions.
- "Coupling" is the strength of an interaction; "weak" and "strong" coupling are the two regimes.
- Perturbation theory approximates results as a series of terms, each computed by counting "loops" (quantum correction layers); four loops means four such correction layers.
- A Padé approximant is a standard mathematical technique for estimating a function beyond where a truncated series is trustworthy.
- Tensor networks are a way of representing and computing with very large arrays of numbers, widely used in quantum many-body physics.
- Elastic scattering means colliding particles keep the same kinds and energies after the collision.
- Bi-scalar theories are simplified models with two types of spinless particles. · level: research-level

<details><summary>Original abstract</summary>

We present tensor networks as a remarkably precise laboratory for studying quantum field theory, both within and beyond the perturbative regime. At weak coupling, we demonstrate that Hamiltonian simulation of elastic scattering in bi-scalar theories can recover dynamical observables that we compare with perturbation theory up to four-loop order. At strong coupling we find close agreement with the Pad\'e approximant to better than a percent level, beyond the range where the fixed-order expansion remains reliable.

</details>

### [Gravitational Waves from an Early Matter Era: Into the Nonlinear Regime](https://arxiv.org/abs/2612.04478)
*Guillem Dom\`enech, Nicholas Leister* · `gr-qc` · arXiv:2612.04478v1 · relevance 0.21

- **In one sentence**: The paper argues that gravitational waves from an early matter-dominated era, computed separately via scalar-induced waves, the Zel'dovich approximation, and N-body simulations, form one continuous spectrum that scales universally with amplitude at the nonlinear scale, with the dominant nonlinear contribution depending on the primordial spectrum.
- **In plain words**: Gravitational waves are ripples in spacetime, and this paper looks at how many of them could be produced if the early universe went through a phase where matter, not radiation, dominated its expansion. Earlier studies estimated this signal using three different tools that were not connected, so the paper shows they describe the same source in different regimes. It reports that the signal varies smoothly across frequencies and that, depending on the starting conditions of density ripples, the strongest nonlinear part comes from matter collapsing into bound clumps or falling onto new halos.
- **Why it matters**: The work aims to put the predictions for this signal on a unified footing, which the authors present as a benchmark for robust predictions. Its relevance to future gravitational-wave detectors is implied by the topic but the text does not show any direct observational comparison, so that connection is uncertain.
- **Background needed**: - Gravitational waves: tiny distortions of spacetime that travel outward from accelerating masses.
- Early matter era: a period after the Big Bang in which matter, rather than radiation, controlled how the universe expanded.
- Primordial density perturbations: small early unevenness in matter density that later grows into galaxies and clusters.
- Scalar-induced gravitational waves: waves generated by the nonlinear interaction of those density ripples.
- Nonlinear regime: the stage where density contrasts are large and simple linear equations no longer hold.
- Zel'dovich approximation and N-body simulations: analytic and computer methods for following how clumps of matter form and move.
- Halo: a dense, gravitationally bound clump of dark matter.
- Power spectrum: how the strength of signal is distributed across frequencies or length scales. · level: research-level

<details><summary>Original abstract</summary>

An early matter-dominated era can produce abundant gravitational waves, especially once perturbations turn nonlinear. Existing estimates, from scalar-induced waves, the Zel'dovich approximation, and N-body simulations, are treated separately. We show they are the same source in different regimes: the spectrum is continuous and scales universally with amplitude at the nonlinear scale. Depending on the primordial spectrum, the first free-fall plunge or infall onto new halos dominates the nonlinear signal, explaining the slopes from simulations. Our work sets a benchmark for robust predictions.

</details>

## Statistical physics

### [Collective motion of active algal rotors yields spin and drift particles](https://arxiv.org/abs/2612.05105)
*Shefali Srivastava, Snigdha Mohanty, Prince Vibek Baruah et al.* · `cond-mat.soft` · arXiv:2612.05105v1 · relevance 0.14

- **In one sentence**: Experiments show that spinning Chlamydomonas algae, coupled through fluid flow, form bound pairs, rotating hexagonal clusters, and dense-suspension dynamics including long-lived linear drifting trajectories that peak at a particular area fraction.
- **In plain words**: Single-celled green algae called Chlamydomonas swim by spinning like tiny rotors, and the fluid each one stirs can push its neighbours. This paper reports that when a few cells get close, they lock into groups that spin and travel together, rather than acting alone. In denser crowds the groups keep forming, breaking apart and swapping cells, and some cells occasionally move in long straight paths.
- **Why it matters**: The work shows that a collective behaviour, moving structures with properties no single cell has, can arise from nothing more than local fluid coupling between spinning organisms. It may inform the study of active matter and how microscopic rotation could be turned into large-scale transport, though the text does not establish specific applications.
- **Background needed**: - Active matter: systems made of units that consume energy to move on their own, such as swimming microbes.
- Chlamydomonas reinhardtii: a single-celled alga with one flagellum (a whip-like tail) that makes the cell spin.
- Hydrodynamic interactions: effects where one moving body pushes the surrounding fluid and so affects its neighbours.
- Area fraction: the share of a surface or area covered by the cells; a measure of how crowded the suspension is.
- Dilute versus dense regime: few cells spread out versus many cells packed close together.
- Bound state and cluster: a stable group of cells that stays together over time. · level: intermediate

<details><summary>Original abstract</summary>

Uniflagellate Chlamydomonas reinhardtii cells are active rotors that continuously spin due to self-generated torques. When a few such cells come into close proximity, hydrodynamic interactions spontaneously produce bound states consisting of individually spinning rotors that move along circular trajectories over long time scales. Beyond pairs and small clusters, we observe stable hexagonal clusters that rotate collectively and retain their structure in the dilute regime. Dense suspensions show further complexity wherein the hexagonal clusters continuously assemble and disassemble along with continuous exchange of constituent cells. These highly dynamic suspensions surprisingly also host long lived linear trajectories of active rotors whose occurrence is maximal at a well-defined area fraction. Our results demonstrate how hydrodynamic coupling among active biological rotors generates emergent motile structures with properties absent at the single-cell level, providing a route from localized rotational activity to large-scale collective transport in active matter.

</details>

### [Compressibility of randomized quantum measurement records reveals entanglement and criticality](https://arxiv.org/abs/2612.06300)
*Zahra Farahmand, Nicola Togni, Anna Dawid et al.* · `quant-ph` · arXiv:2612.06300v1 · relevance 0.13

- **In one sentence**: The paper proposes the Shannon entropy of randomized Pauli measurement outcomes (the "randomized measurement entropy") as a classical, data-driven probe of ground-state entanglement and quantum phase transitions in Ising and XXZ spin chains.
- **In plain words**: Quantum systems are hard to study in large sizes because measuring their entanglement directly is costly. This paper asks what the ordinary compressibility of the random measurement data taken from such a system reveals about its underlying quantum state. The authors report that this compressibility-based quantity changes at phase transitions in two standard spin models and can indicate entanglement for pure states.
- **Why it matters**: It offers a way to read quantum correlations from classical measurement records that are already collected in randomized-measurement experiments, which may be useful for large systems. Its practical value depends on how well the approach performs on real, noisy experimental data, which the summary does not establish.
- **Background needed**: - Entanglement: quantum correlations between parts of a system that cannot be described separately.
- Quantum phase transition: a sudden change in the collective state of a many-body system as a parameter like magnetic field is tuned, driven by quantum fluctuations at zero temperature.
- Ground state: the lowest-energy state of a system.
- Randomized measurements: measuring a quantum state in randomly chosen bases to gather statistics about it.
- Shannon entropy: a measure of how unpredictable or compressible a set of data is.
- Lossless data compression and arithmetic coding: methods that shrink data without losing information; the compressed length serves as a proxy for entropy.
- Classical Fisher information: a measure of how much data reveals about a hidden parameter. · level: research-level

<details><summary>Original abstract</summary>

Quantum correlations underlie emergent collective phenomena in many-body systems, including quantum phase transitions. Entanglement measures are powerful tools for characterizing these phenomena, but remain challenging to evaluate in large systems. Randomized measurement protocols offer an experimentally accessible route to probing quantum correlations and entanglement measures. Here, we take a complementary perspective and investigate what classical information-theoretic properties of randomized measurement records reveal about the underlying quantum state. We focus on the Shannon entropy of randomized Pauli measurement outcomes, termed the randomized measurement entropy (RME), which is directly linked to the compressibility of the data. We show that the RME of ground states signals phase transitions in transverse-field Ising and Heisenberg XXZ Hamiltonians. We derive lower bounds relating the RME to the entanglement within a quantum state and show that, for pure states, the RME can also certify entanglement. To study the RME directly from measurement records, we propose two data-driven approaches: a proxy based on lossless data compression and an estimator based on generative neural networks, which we connect through arithmetic coding. Finally, we study the classical Fisher information of the randomized measurement records as a complementary diagnostic of phase transitions. Together, these results connect the compressibility of classical measurement records to quantum entanglement, opening new avenues for probing quantum many-body phenomena directly from randomized measurement data.

</details>

## Condensed matter

### [Spectral localizer versus winding marker in the disordered Su-Schrieffer-Heeger chain](https://arxiv.org/abs/2612.05923)
*Dunkan Mart\'inez, Alexander L\'opez, Rodrigo P. A. Lima et al.* · `cond-mat.dis-nn` · arXiv:2612.05923v1 · relevance 0.18

- **In one sentence**: The paper compares two real-space topological markers, the spectral localizer and the winding marker, in a disordered Su-Schrieffer-Heeger chain under hopping (chiral-symmetric) and on-site (chiral-breaking) disorder, and proposes a statistical reliability threshold for the localizer gap.
- **In plain words**: Topological phases are special states of matter whose properties are protected even when a material is messy, but standard tests assume a neat, repeating crystal. This paper tests two methods for labeling these phases in a simple one-dimensional chain with random imperfections. The two methods agree when the disorder keeps a certain symmetry, but the spectral localizer gives wrong integer answers once the symmetry-breaking disorder grows past its own robustness gap.
- **Why it matters**: Real materials are never perfectly ordered, so tools that work without assuming a perfect crystal are useful. The paper also shows a concrete limit on where one such tool can be trusted, which matters for anyone applying it outside the symmetry class it was designed for; the text does not go beyond this one model.
- **Background needed**: - Topological phase: a property of a material's electronic structure that stays fixed under small changes, often seen as protected edge behavior.
- Su-Schrieffer-Heeger (SSH) chain: a simple one-dimensional model of atoms in a line with alternating bond strengths, a standard toy model for topology.
- Disorder: random variation in bond strengths (hopping) or on-site energies.
- Chiral symmetry: a mathematical symmetry of the model; hopping disorder keeps it, on-site disorder breaks it.
- Winding marker and spectral localizer: two real-space numbers that act as topological labels without needing a repeating crystal.
- Localizer gap: a measure of how far the system is from a change in the marker, used as a robustness indicator.
- Signature: an integer computed from the localizer matrix that is used as the topological label. · level: research-level

<details><summary>Original abstract</summary>

Real-space topological markers are essential to characterize topological phases in systems without translational invariance. We compare two of them, the spectral localizer and the winding marker, in the disordered Su-Schrieffer-Heeger chain, considering both hopping disorder, which preserves chiral symmetry, and on-site disorder, which breaks it. Both diagnostics yield consistent results in the clean limit and in the presence of hopping disorder, including disorder-induced topological phases in the nominally trivial regime. The spectral localizer is computationally less demanding and offers an intrinsic measure of robustness through its localizer gap. For on-site disorder, the localizer signature remains reliable as long as the chirality breaking disorder is small compared with the localizer gap; beyond this point, it returns integer values that do not correspond to any real topological phase. A statistical model of these failures provides a practical reliability threshold for the localizer gap, showing the limitations of applying the spectral localizer beyond its symmetry class.

</details>

### [Programmable Frustrated XY Magnets on a Superconducting Quantum Processor](https://arxiv.org/abs/2612.04489)
*Andreas Feuerpfeil, Johannes Motruk, Dmitry Abanin et al.* · `cond-mat.str-el` · arXiv:2612.04489v1 · relevance 0.17

- **In one sentence**: A proposal that uses far-detuned transmons as virtual couplers so square-grid superconducting processors can simulate frustrated XY magnets on square J1-J2, anisotropic triangular, and breathing-kagome lattices, with quasi-adiabatic ramps to reach low-energy states.
- **In plain words**: Frustrated magnets are materials whose magnetic spins cannot all settle into a simple arrangement, which can give rise to exotic states such as quantum spin liquids. This paper proposes using a superconducting quantum chip, whose qubits sit on a square grid, to mimic several such magnets by tuning the interactions between qubits. The authors describe how to prepare starting states, slowly sweep between lattice geometries, and simulate how the system responds, aiming to probe three open questions about these states.
- **Why it matters**: It offers a way to study frustrated quantum magnets that is not limited by fixed couplings, disorder, or phonons found in real crystals, and it points to where quantum processors might exceed classical tensor-network methods. The text is a proposal with simulations described only in outline, so whether these questions can actually be resolved on hardware remains unverified.
- **Background needed**: - Spin: a quantum magnetic moment; an XY magnet has spins confined to rotate in a plane.
- Frustration: competing interactions that prevent a simple ordered pattern, as with spins on a triangle.
- Quantum spin liquid: a disordered, highly entangled magnetic state with no ordinary magnetic order.
- Lattice geometries: square, triangular, and kagome (a corner-sharing triangle pattern); J1 and J2 are nearest- and next-nearest-neighbour couplings.
- Transmon: a superconducting circuit used as a qubit; "far-detuned" means its frequency is kept well away from the qubits it couples, so it acts only as a virtual intermediary.
- Quasi-adiabatic ramp: slowly changing a control parameter so the system stays near its lowest-energy state.
- Tensor networks: classical numerical methods for quantum many-body systems, which become hard for large or two-dimensional cases.
- Deconfined quantum critical point: a special transition between magnetic phases that is not described by ordinary theory. · level: research-level

<details><summary>Original abstract</summary>

Frustrated magnets can host quantum spin liquids, yet observing them in crystals is challenging due to fixed couplings, disorder, and phonons. Superconducting processors can realize spin Hamiltonians, but nearest-neighbor wiring has so far largely limited them to XY models on square lattices. Here we propose far-detuned transmons as virtual interaction mediators, turning square-grid processors into programmable frustrated XY magnets that sweep continuously across square $J_1$--$J_2$, anisotropic triangular, and breathing-kagome lattices. Quasi-adiabatic ramps from digitally prepared singlet dimers reach low-energy states within experimental coherence times. We simulate dynamical susceptibilities along these sweeps, sharpening three open questions: (i) whether the square-to-triangular transition hosts a deconfined quantum critical point, (ii) whether continua above the magnons stem from multi-magnon scattering or 1D spinon remnants in anisotropic triangular systems, and (iii) whether the kagome lattice hosts a gapless or gapped spin liquid. Because ramp duration and conserved magnetization independently set temperature and effective field, $> 200$-transmon processors can distinguish these competing states via finite-temperature dynamics and calorimetry beyond the reach of 1D tensor networks for systems with $\geq 48$ data qubits.

</details>

## Particle physics

### [Reconstructing the Milky Way's dark matter halo from local dark matter experiments](https://arxiv.org/abs/2612.05283)
*Luis Noah Hilgenberg, Joerg Jaeckel, Rohan Kulkarni* · `hep-ph` · arXiv:2612.05283v1 · relevance 0.20

- **In one sentence**: The paper uses a local measurement of the dark matter velocity distribution at the Sun's position, as might come from wave-like dark matter direct detection experiments, to set up and solve a boundary-value problem for the density of an isotropic, spherical, equilibrium Milky Way halo outside the solar orbit.
- **In plain words**: Scientists searching for dark matter on Earth can measure how fast dark matter particles are moving near the Sun. This paper asks whether that local speed information could tell us about the dark matter lying farther out in the Milky Way's halo, beyond the Sun's orbit. The authors solve the mathematical problem for several example speed distributions and find that more than one outer-halo arrangement can fit the same local data.
- **Why it matters**: If local detector measurements can constrain the wider halo, they could help pin down how much mass lies inside the Sun's orbit, which is tied to the local circular speed around the galaxy. The text does not show that this will work with real data, and the authors say they are not aiming for a fully realistic treatment, so the practical payoff is uncertain.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass in galaxies, detected only through gravity.
- Halo: the roughly spherical cloud of dark matter surrounding the Milky Way's disk.
- Velocity distribution: how many dark matter particles move at each speed (and in each direction) at a given place.
- Wave-like dark matter: a model where dark matter behaves like a wave rather than tiny particles, which some detectors are designed to search for.
- Isotropic, equilibrium, spherical: the simplifying assumptions that the halo looks the same in all directions, is stable, and is round.
- Escape speed: the speed above which a particle is no longer bound to the galaxy.
- Circular speed: the speed a object would need to orbit the galactic center at the Sun's distance; it depends on the mass enclosed inside that orbit.
- Boundary-value problem: a mathematical problem where a solution must match conditions at its edges, here the local data and the finite total mass. · level: research-level

<details><summary>Original abstract</summary>

Experiments aiming for the direct detection of wave-like dark matter often have the ability to measure the local (at the Sun's position in the Milky Way) dark matter velocity distribution within a relatively short amount of time. We ask what such a measurement implies for the halo outside the solar radius. For a spherical, isotropic halo in equilibrium, the density there depends only on the measured part of the distribution function. The outer halo therefore obeys a boundary-value problem set by that distribution, the local density and escape speed, and the requirement of finite total mass. We solve this problem for several example distributions. We find that depending on the distribution there is more than one solution with positive mass enclosed inside the Sun's orbit around the center of the Milky Way. The solutions differ in the size of the enclosed mass and therefore in the local circular speed around the Galactic center. A measurement of this speed can thus select a solution. While not aiming for a fully realistic treatment, we briefly discuss the influence of measurement uncertainties on the reconstruction.

</details>

### [Cosmic birefringence from oscillating dark matter without washout](https://arxiv.org/abs/2612.05577)
*Iman Motie* · `hep-ph` · arXiv:2612.05577v1 · relevance 0.18

- **In one sentence**: Proposes that isotropic CMB birefringence (a rotation of light's polarization by about 0.3 degrees) could come from the non-oscillating average of an oscillating dark-matter field squared, which sources a light axion through a single CP-violating coupling, avoiding the washout that standard oscillating axion dark matter suffers at recombination.
- **In plain words**: Light from the early universe, the cosmic microwave background (CMB), seems to have its polarization twisted slightly, by about 0.3 degrees. Dark matter that oscillates rapidly is hard to blame for this, because its oscillations would scramble the effect during the period when the CMB was emitted. This paper points out that the squared size of such an oscillating field does not oscillate, and proposes that this steady part could generate the twist instead.
- **Why it matters**: If the rotation is real, a mechanism that survives the early-universe washout would narrow the list of possible explanations for it, and the paper suggests a specific test using the LiteBIRD satellite's measurements of reionization. The text does not show how robust the model is or whether the hint of rotation itself holds up, so the connection to real data remains uncertain.
- **Background needed**: - CMB birefringence: a rotation of the polarization direction of the CMB as its light travels to us; a hint of about 0.3 degrees has been reported, and calibration of the instruments is a known source of uncertainty.
- Axion dark matter: a hypothetical very light particle that could make up dark matter; if it oscillates over time, its effect can average out.
- Washout: when an oscillating effect averages to nearly zero over the relevant period.
- Recombination and last scattering: the epoch, roughly 380,000 years after the Big Bang, when the CMB light was released.
- CP violation: a asymmetry between matter and its mirror-image behavior; a coupling of this type is what would twist polarization.
- Ultralight mass window: a range of very small particle masses where the proposal is still allowed.
- Reionization: a later period when the first stars re-ionized hydrogen; the paper says its signal would be unrotated, which would serve as a check.
- LiteBIRD: a planned satellite mission designed to measure CMB polarization. · level: research-level

<details><summary>Original abstract</summary>

A hint of isotropic CMB birefringence, $\beta\simeq0.3^\circ$, is hard to attribute to axion dark matter: its oscillations during recombination wash out the polarization. We note that an oscillating dark-matter field $\phi$ carries a non-oscillating quantity, $\langle\phi^2\rangle=\rhoDM/m^2$. If $\phi^2$ sources a light axion through a single CP-violating coupling, the rotation is generated at last scattering with a washout below $\beta^2\approx3\times10^{-5}$ and no variation of $\alpha$. An ultralight-mass window remains open, and the reionization signal is unrotated, a calibration-insensitive test for LiteBIRD.

</details>

## Nuclear physics

### [Photons and Dileptons in Heavy-Ion Collisions: Recent Theoretical Developments](https://arxiv.org/abs/2612.04565)
*Xiang-Yu Wu* · `nucl-th` · arXiv:2612.04565v1 · relevance 0.18

- **In one sentence**: A conference proceeding reviewing recent theory work on photons and dileptons (lepton pairs) as electromagnetic probes of quark-gluon plasma in heavy-ion collisions, covering minijet effects, direct-photon scaling, low-momentum photon baselines, intermediate-mass dileptons as a thermometer, and dilepton polarization.
- **In plain words**: When heavy atomic nuclei are smashed together at very high energy, they briefly form a very hot soup of quarks and gluons. This review paper looks at the light particles, photons and lepton pairs, that escape this soup during the collision, since they carry information about its inner state and how it changes over time. The authors survey several recent theoretical ideas, but the text given is only a summary of topics and does not state specific results.
- **Why it matters**: Photons and lepton pairs pass through the hot matter without being strongly absorbed, so they offer a fairly direct view of conditions inside it, which matters for understanding the early universe-like state of matter. The text does not give quantitative findings, so its practical impact is unclear from this excerpt alone.
- **Background needed**: - Heavy-ion collisions: experiments that collide gold or lead nuclei at near light speed to recreate quark-gluon plasma, a state of matter thought to have existed microseconds after the Big Bang.
- Quark-gluon plasma (QCD matter): the hot, dense state where quarks and gluons are not locked inside protons and neutrons.
- Photons and dileptons: photons are particles of light; dileptons are pairs of electrons or muons (lepton-antilepton pairs). Both are produced in the collision and escape with little interaction.
- Direct photons: photons emitted from the collision itself, not from decays of other particles, so they must be separated from background sources.
- Minijets: small sprays of particles from hard scattering between quarks and gluons.
- Thermometer: a probe whose emitted spectrum reveals the temperature of the matter at emission.
- Dilepton polarization: the preferred orientation of the spin of the lepton pair, a possible clue to the earliest, non-equilibrium stage. · level: research-level

<details><summary>Original abstract</summary>

Photons and dileptons are emitted throughout the evolution of relativistic heavy-ion collisions and provide complementary access to the microscopic properties and space-time dynamics of QCD matter. In this proceeding, selected recent theoretical developments in electromagnetic probes are reviewed. We highlight minijet effects on photon and dilepton production, direct-photon multiplicity scaling, and uncertainties in the low-momentum prompt-photon baseline. The use of intermediate-mass dileptons as a thermometer of the quark-gluon plasma is reviewed. Finally, dilepton polarization is introduced as a complementary probe of pre-equilibrium dynamics.

</details>

### [Charged to neutral Kaon imbalance in nuclear collisions](https://arxiv.org/abs/2612.05302)
*Martin Rohrmoser, Francesco Giacosa* · `hep-ph` · arXiv:2612.05302v1 · relevance 0.16

- **In one sentence**: A quark-recombination analysis builds a kaon-multiplicity ratio that corrects for the proton-neutron imbalance of colliding nuclei, to test isospin-symmetry violation in heavy-ion collisions and predict other isospin-imbalance ratios.
- **In plain words**: When heavy atomic nuclei smash together at high energy, they create many short-lived particles called kaons. Charged kaons are produced somewhat more often than neutral ones, and this paper asks how much of that tilt comes from the colliding nuclei having unequal numbers of protons and neutrons rather than from a deeper break in symmetry. The authors build a special combination of the kaon counts that accounts for that starting imbalance, and report that the remaining signal of symmetry violation is significant at about the "6-sigma" level, a statistical threshold physicists usually take as strong evidence.</plain>
<parameter name="why">Testing whether the strong nuclear force treats protons and neutrons identically is a basic question in particle and nuclear physics. The text does not say how this result compares with existing experimental measurements, so its weight beyond this model is unclear.
- **Background needed**: - Kaons: a family of short-lived subatomic particles; "charged" and "neutral" kaons differ in electric charge.
- Isospin: a quantum label that treats protons and neutrons as two states of one particle; "isospin symmetry" means the strong force does not distinguish them.
- Isospin imbalance: heavy nuclei like gold or lead have more neutrons than protons, so the starting material is not symmetric.
- Quark recombination: a model in which quarks (the building blocks of protons and neutrons) regroup into hadrons such as kaons, rather than being produced one by one.
- Sigma level: a measure of how unlikely a result is by chance; higher means stronger statistical evidence.
- The text is brief and reports only the abstract-level claims; methods and data details are not given. · level: research-level

<details><summary>Original abstract</summary>

Nuclear collisions exhibit on average a larger production of charged Kaons as compared to neutral Kaons, corresponding to an isospin imbalance. In order to better isolate possible isospin-symmetry violations within a quark-recombination model, we study a function of kaon multiplicities that accounts for the isospin imbalances in the initial state of colliding ions. With this approach, isospin-symmetry violation is confirmed at the 6-sigma level in the case of heavy-ion collisions. Then, we predict ratios of other possible isospin imbalances in nuclear collisions.

</details>

## Quantum information and computing

### [Interpretability in Quantum Machine Learning](https://arxiv.org/abs/2612.06245)
*Michael Montgomery, Sonika Johri* · `quant-ph` · arXiv:2612.06245v1 · relevance 0.25

- **In one sentence**: The paper builds circuits that Fourier-sample approximate quantum classifiers on binary-encoded data, derives how the bias and variance of those sampling probabilities across training runs depend on feature-register dimension and classifier indecisiveness under a gauge-invariance assumption, and applies a numerical consistency test to Red Cedar models on gene expression data with up to 14 qubits.
- **In plain words**: Machine learning models can predict well but are often hard to understand, meaning it is unclear which inputs drive their answers. This paper proposes a way to read out structure from trained quantum classifiers, which are models that run on quantum computers, and tests it on gene expression data. The authors report that the models they tested can be interpreted while still making predictions.
- **Why it matters**: Interpretability matters if quantum models are to be used for scientific discovery rather than prediction alone. The work is a specific technical proposal, and its value depends on the gauge-invariance assumption and on how far the tests on 14-qubit models generalize; the text does not show that.
- **Background needed**: - Quantum bits (qubits): the basic units of quantum computers; a register of n qubits has a Hilbert space dimension of 2^n.
- Quantum classifier: a parameterized quantum circuit (a unitary operation with trainable settings) that outputs a label for an input.
- Binary strings: data encoded as sequences of 0s and 1s.
- Fourier sampling: measuring the circuit in a way that reveals how the model's output depends on combinations of input bits, giving an interpretable breakdown.
- Bias and variance: bias is the systematic offset of an average result; variance is how much results scatter across repeated training runs.
- Gauge invariance: a symmetry assumption saying that certain equivalent re-parameterizations of the trained unitaries do not change the observable outcome; the paper assumes this for the distribution of trained models.
- Indecisiveness: how evenly a classifier splits its output between labels (the paper's term, not defined in the excerpt).
- Red Cedar: a quantum machine learning framework used to train the models. · level: research-level

<details><summary>Original abstract</summary>

Despite the success of machine learning methods in building powerful predictive models, their interpretability can be significantly limited. In this work, we construct circuits for Fourier sampling of approximate quantum classifiers that work on data where both the input and the output are encoded as binary strings. Under a gauge invariance assumption on the distribution of trained unitaries, we show that the bias and variance of Fourier sampling probabilities across independent training runs are governed by the Hilbert space dimension of the feature register and the indecisiveness of the classifier. We then devise and efficient numerical test to check for consistency with the gauge invariance assumption and apply it to several models trained with the Red Cedar quantum machine learning framework on gene expression data using up to 14 qubits. The models satisfy interpretability alongside prediction, thereby expanding the potential uses of quantum computers in data-driven discovery.

</details>

### [Constructive examples of superadditivity of classical communication via quantum error correcting codes](https://arxiv.org/abs/2612.06131)
*Peixue Wu* · `quant-ph` · arXiv:2612.06131v1 · relevance 0.19

- **In one sentence**: The paper gives a deterministic superadditivity example for classical communication over a quantum channel, built from a quantum error-correcting stabilizer code on 50 qubits, where the minimum output entropy fails to be additive under an inequality linking code rate and error correctability.
- **In plain words**: The paper asks whether sending entangled quantum states can carry more classical information than sending them one at a time, a effect called superadditivity. Earlier deterministic examples needed very large systems, so this work builds a new one using quantum error-correction codes. The authors report a 50-qubit example, which they say is a significant reduction in system size compared with earlier constructions.
- **Why it matters**: Superadditivity is central to understanding the ultimate limits of communication over quantum channels, so shrinking the system size needed to show it is a useful step. The text does not say how this bears on practical communication or hardware, so its wider impact is uncertain.
- **Background needed**: - Quantum channel: a noisy physical link that carries quantum states (qubits).
- Qubit: a quantum bit; a system that can be in superpositions and entangled with others.
- Entangled input: several qubits whose states are linked so they cannot be described separately.
- Superadditivity: the total performance of a combined use of a channel exceeds the sum of separate uses.
- Minimum output entropy: a measure of how much randomness the channel's output must have in the worst case; additivity of it is what would rule out superadditivity.
- Quantum error-correcting code: a scheme that spreads information over several qubits so errors can be detected and fixed.
- Stabilizer code: a common family of quantum codes defined by repeated parity checks (here five checks).
- Quantum Hamming bound: a counting limit on how many errors a code of a given size can correct.
- Maximally mixed state: a state with no preferred direction, equivalent to pure randomness. · level: research-level

<details><summary>Original abstract</summary>

Entangled inputs can increase the rate of classical communication over a quantum channel, but the deterministic examples known so far require enormous systems. We propose a new construction based on quantum error correction codes. The input is tested via a quantum code, sent through a mixture of unitary errors, and replaced by the maximally mixed state if the test fails. The minimum output entropy of this channel is not additive when the errors are approximately distinguishable on every codeword and the rate of the code is far beyond the quantum Hamming bound, and we express this balance relation by an inequality involving code rate and correctability. As an example, we present a stabilizer code with five checks on 50 qubits and $2^{17}$ deterministic unitary errors that satisfy this inequality, thereby establishing a deterministic construction on a 50-qubit system, significantly improving the previously established system size.

</details>

## Optics and atomic physics

### [Magnetic-octupole hyperfine structure along isoelectronic sequences: prospects for quantum logic spectroscopy](https://arxiv.org/abs/2612.05760)
*Ruben de Groote, Deviprasath Palani* · `physics.atom-ph` · arXiv:2612.05760v1 · relevance 0.11

- **In one sentence**: Proposes measuring nuclear magnetic-octupole moments in highly charged ions with p-electron or p-hole structure, using quantum logic spectroscopy to read out radiofrequency or microwave hyperfine transitions, supported by screened relativistic calculations across ten isoelectronic sequences.
- **In plain words**: Atomic nuclei have a shape property called the magnetic octupole moment, but it has been measured for only a few nuclei because it is hard to extract from atomic spectra. This paper proposes studying ions with a higher electric charge, where one electron is missing or one is added in a particular outer shell, and using a quantum logic technique, in which a well-controlled helper ion reads out the state of the target ion. The authors report calculations for ten such ion series and list candidate ions for 43 elements.
- **Why it matters**: It offers a common experimental route to a nuclear property that is currently poorly measured, covering stable and radioactive nuclei. The text is a proposal and calculation study; it reports no experimental measurement, so its practical payoff depends on future experiments that are not described here.
- **Background needed**: - Hyperfine structure: tiny energy splittings in atoms caused by the nucleus's magnetic and electric properties.
- Multipole moments: the nucleus's magnetic dipole (simplest), electric quadrupole, and magnetic octupole (a finer, higher-order shape term).
- Isoelectronic sequence: a family of ions with the same number of electrons but different nuclear charges.
- Fine-structure transition: a small energy gap between electron spin-orbit levels, here used as the optical link.
- Quantum logic spectroscopy: using one well-controlled ion to sense and read out another ion's quantum state.
- Relativistic calculations: atomic theory that accounts for effects of electrons moving near the speed of light, important for heavy, highly charged ions. · level: research-level

<details><summary>Original abstract</summary>

Nuclear magnetic-octupole moments have been measured for relatively few nuclei, in part because their extraction requires precision spectroscopy of suitable electronic states and control of higher-order hyperfine mixing. We propose extending these measurements to ions in higher charge states by combining quantum logic spectroscopy with radiofrequency or microwave interrogation of the hyperfine structure. Ions with a single $p$ electron or $p$ hole offer a common electronic structure in which a fine-structure transition provides the interface for quantum logic, and the $J=3/2$ level supports the octupole interaction. Using screened relativistic calculations across ten isoelectronic sequences, we find that the octupole electronic factor increases with charge while the magnetic-dipole--electric-quadrupole mixing contribution from the fine-structure partner decreases relative to that factor. Comparisons with correlated atomic calculations test the validity of the screened model. From the optical wavelengths and estimated radiative lifetimes, we find candidate ions in 43 elements. These results identify a common experimental strategy for extending magnetic-octupole-moment measurements to a substantially wider range of stable and radioactive nuclei.

</details>

### [Nonlinear Optical Processing With Reconfigurable Optofluidic Random Lasers](https://arxiv.org/abs/2612.05229)
*Bahad{\i}r Utku Kesgin, Eren Akyol, Murat Ku\c{s}cu et al.* · `physics.optics` · arXiv:2612.05229v1 · relevance 0.11

- **In one sentence**: The paper proposes and experimentally tests an optofluidic random laser (a flowing dye in a structured microchannel, pumped by a microchip laser) whose competing lasing modes act as a nonlinear computing medium for image classification, with input images encoded as phase-only holograms that reshape the pump.
- **In plain words**: Neural networks used in AI need "nonlinear" steps, meaning rules where the output does not scale simply with the input, and these are hard to build with light. This work uses a laser made from flowing dye that scatters light in many random paths, so many light patterns compete for the same energy. Images are projected onto the laser's pump beam, and the competition between light patterns helps sort the images into classes.
- **Why it matters**: It offers a physical route to the nonlinear step in optical computing, and the authors report accuracy comparable to digital neural networks on remote-sensing, texture and breast ultrasound tasks. Whether it scales to larger or harder problems is not shown in the text, so its wider significance remains to be tested.
- **Background needed**: - Optical computing: doing calculations with light rather than electronic circuits.
- Neural network nonlinearity: a non-simple response (such as a threshold) that lets networks learn complex patterns; without it a network is little more than a linear map.
- Random laser: a laser whose feedback comes from light scattering randomly inside a disordered medium rather than from mirrors, producing many competing modes.
- Gain medium and pump: the dye that amplifies light, energized by an external light source (here a microchip laser).
- Phase-only hologram: a pattern that shapes the phase of a light beam to encode an image without changing its brightness.
- Linear readout: a simple trained final layer that reads out the laser's output to give a class label. · level: research-level

<details><summary>Original abstract</summary>

Optical computing harnesses the parallelism of light for machine learning, but nonlinear functions that are necessary for neural networks remain difficult to realize optically. Random lasers draw their feedback from multiple scattering, so many lasing modes with random spatial profiles compete for one shared gain medium. Here, we show that this mode competition acts as a nonlinear medium for optical computing. Our processor is an optofluidic random laser, a dye solution flowing through a structured microchannel and pumped by a sub-nanosecond microchip laser. Input images are written as phase-only holograms that shape the pump at constant pump energy, so the data reshape the gain landscape rather than the emitted light. We first show analytically that pump-mode overlaps act as fixed random weights and that mode competition in a random laser acts as a nonlinear computing medium. We then show experimentally that the random laser yields high accuracies, on par with digital neural networks, in tasks ranging from remote sensing to biomedical image classification. With only a trained linear readout, the laser outperforms the same readout of the raw input on remote-sensing and material-texture classification and matches a deep residual network on breast ultrasound images. Our approach also enables all-optical classification by recognizing the spectral fingerprint of each class. Since the flowing dye renews the gain and the chip and the fluid set the modes, these results open a route to self-renewing and reconfigurable photonic neural networks.

</details>

## Fluids and plasma

### [Closures for drag, lift, and torque for dynamic arrays of spherocylinders using an Immersed Boundary Method](https://arxiv.org/abs/2612.05258)
*R. Panjabi, A. H. Huijgen, M. W. Baltussen* · `physics.flu-dyn` · arXiv:2612.05258v1 · relevance 0.08

- **In one sentence**: Particle-resolved simulations of freely moving spherocylinders (aspect ratio 4) in suspensions at solid fractions 0.1–0.4 and Reynolds numbers 5–500, deriving closures for drag, lift, and torque using an immersed boundary method.
- **In plain words**: This paper looks at how fluid pushes on elongated, capsule-shaped particles, the kind found in granulation, conveying, and fluidization. The authors simulated many such particles moving freely in a fluid and measured the forces and torques on them. They report that the particles settle into a fairly random orientation with a slight preference of about 60 degrees to the flow, and that the main forces and torque grow with flow speed and particle crowding.
- **Why it matters**: Engineers modelling industrial particle processes often rely on force formulas derived for spheres or for fixed particles, so simple correlations for moving non-spherical particles could feed into larger process models. The text does not show how these correlations perform against experiments or in real plants, so their practical reach is unclear.
- **Background needed**: - Drag: the fluid resistance that slows a particle moving through it.
- Lift and torque: sideways force and turning effort on a particle; pitching torque tends to rotate it.
- Reynolds number: a ratio of inertial to viscous effects; low values mean slow, syrupy flow, high values mean more turbulent-like flow.
- Solid fraction: the share of the volume occupied by particles.
- Spherocylinder: a cylinder with hemispherical caps; aspect ratio is its length relative to its width.
- Immersed boundary method: a simulation technique that represents solid bodies inside a fluid grid without fitting the grid to their shape.
- Closure: an empirical formula that stands in for detailed physics in a larger model. · level: research-level

<details><summary>Original abstract</summary>

Non-spherical particles are frequently encountered in industrial particle-processing applications, including granulation, conveying, and fluidization. Understanding the hydrodynamic forces acting on these particles is essential for optimizing these processes. Although previous studies have derived hydrodynamic correlations from static configurations, this work presents the first particle-resolved computational fluid dynamics simulations to determine the drag force and hydrodynamic torque of freely moving spherocylinders with an aspect ratio of 4. The suspensions have solid fractions of $\phi = 0.1- 0.4$ and Reynolds numbers of $Re = 5 - 500$. Independent of initial configuration, the particles adopt a random orientation distribution with a slight preferred orientation of $60\degree$ relative to the flow direction. The drag force scales with the sine-squared of the orientation angle, whereas the lift and pitching torque scale with a combination of the sine and cosine of the orientation angle. Drag force, lift and pitching torque all increase with increasing Reynolds number and solid fraction, whilethe lateral drag and other torque components are not significant. As the random particle motion introduces substantial variability in these quantities, the mean and standard deviation of the significant forces and torque are correlated across the investigated flow conditions. Besides these correlations, the moving particle simulations also provide an integral timescale for the fluctuations. All these correlations combined model the full dynamics of moving particles using a stochastic model to describe the full dynamics of processes such as fluidization.

</details>

### [Dual gauge theory for two-dimensional superfluid turbulence](https://arxiv.org/abs/2608.12485)
*Tobias Helbig, Sayak Bhattacharjee, Srinivas Raghu* · `cond-mat.quant-gas` · arXiv:2608.12485v2 · relevance 0.08

- **In one sentence**: The paper recasts two-dimensional superfluid turbulence as a dual theory in which point vortices source an emergent 2+1D U(1) gauge field, and numerically reports an inverse energy cascade with Kolmogorov-like incompressible kinetic energy spectra.
- **In plain words**: The paper studies swirling, chaotic flow in a superfluid (a fluid with no viscosity) confined to two dimensions. Instead of tracking the fluid directly, the authors rewrite the problem so that the tiny whirlpools, called vortices, act as sources for an artificial field from a different mathematical framework. They then simulate the equations on a computer with energy being pumped in and drained away. The simulated flow settles into a steady turbulent state in which like-signed vortices cluster and energy moves toward larger scales.
- **Why it matters**: Two-dimensional turbulence behaves differently from ordinary three-dimensional turbulence, with energy flowing upward to large scales, and this paper offers a new way to model it through a dual gauge description. The text reports the match with Kolmogorov's scaling law as closer when only clustered vortices are counted, but it does not establish broader implications, so the wider significance is uncertain.
- **Background needed**: - Superfluid: a fluid that flows with zero viscosity; its motion is organized around quantized vortices (whirlpools of fixed circulation).
- Turbulence: chaotic, multi-scale flow in which energy moves between sizes of eddies.
- Energy cascade: energy passing from one scale to another; in 2D turbulence, an inverse cascade sends energy toward large scales, while in 3D it runs toward small scales.
- Kolmogorov scaling: a predicted power-law shape for how kinetic energy is spread across eddy sizes in turbulence.
- Gauge field: a field from electromagnetism-like theories; here an emergent one that encodes the vortices and fluid motion through duality (rewriting one problem as another).
- Duality: a mathematical correspondence in which one description of a system is exchanged for an equivalent one, here vortices and gauge fields instead of fluid velocity. · level: research-level

<details><summary>Original abstract</summary>

We describe turbulent hydrodynamics of superfluids in two spatial dimensions through a dual formulation, in which point-like vortices are coupled to an emergent 2+1 dimensional $U(1)$ gauge field. The turbulent cascade of superfluid kinetic energy manifests as transfer between modes of the dual electric field. The dual equations of motion directly yield superfluid hydrodynamics. We numerically evolve these in the presence of forcing and dissipation and find that the system approaches a turbulent statistical steady state. In the nearly incompressible regime, we observe clustering of like-signed vortices and an approximately constant negative incompressible energy flux over a broad wavenumber range, signalling the presence of an inverse energy cascade. The incompressible kinetic energy spectrum is consistent with Kolmogorov's scaling law for two-dimensional fluid turbulence, with closer agreement when only the energy contribution from clustered vortices is considered.

</details>

## Biological physics

### [A conservative scheme for the Nernst-Planck-Poisson equations with discontinuous coefficients for describing terminal processes in excitable cells](https://arxiv.org/abs/2612.06250)
*Andrey Zakharov* · `q-bio.QM` · arXiv:2612.06250v1 · relevance 0.09

- **In one sentence**: A numerical electrodiffusion model of an excitable cell membrane, solving coupled Nernst-Planck-Poisson equations with discontinuous coefficients via a conservative, balance-based finite scheme, applied to four ions in limited extracellular space.
- **In plain words**: This paper builds a computer model of how charged particles (ions) move in and out of a nerve-like cell and the thin fluid space around it. The authors focus on making sure the calculation conserves matter, so that ions are not created or lost at the boundaries between cell interior, membrane, and outside. They use it to simulate what happens when the membrane suddenly becomes leakier, including lasting, irreversible shifts that the model can follow over time.
- **Why it matters**: The text says the model targets events such as spreading depolarizations and slow negative potentials linked to migraine, head injury and brain ischemia, which are poorly studied both experimentally and theoretically. Its relevance to those conditions is proposed by the authors; the text does not present validation against experimental data.
- **Background needed**: - Membrane potential: the voltage difference across a cell's membrane, set by uneven ion concentrations.
- Ions: charged atoms or molecules (here potassium, sodium, chloride, and large organic anions).
- Nernst-Planck equations: describe ions drifting in an electric field and diffusing down concentration gradients.
- Poisson equation: links electric charge distribution to the electric potential.
- Discontinuous coefficients: properties (like permeability) that change abruptly at interfaces, such as cell membrane versus fluid.
- Conservative scheme: a numerical method guaranteeing the total amount of each substance is preserved in the simulation.
- Equilibrium potential: the voltage at which net ion flow across the membrane stops.
- Spreading depolarization: a slow wave of cells losing their resting voltage, seen in brain injury and migraine. · level: research-level

<details><summary>Original abstract</summary>

In this work a numerical electrodiffusion model of the cell membrane has been created. The model is used to study the dynamics of the spatial distribution of four ions in the intracellular and extracellular environment (potassium, organic anions, sodium, and chlorine) and corresponding electrical potential. The main attention is paid to the conservativeness of the numerical scheme required for the correct description of the transition between physiological and pathological equilibria in limited extracellular space conditions which remain poorly investigated both experimentally and theoretically. The created model provides high efficiency and accuracy due to the compactness of the numerical scheme and the choice of the optimal method of coupling flows at the interfaces (cytoplasm-membrane, membrane-extracellular medium) and at the outer boundaries of the simulated space. The conservation of matter in the system is achieved through the implementation of a balance-based approach for the Nernst-Planck-Poisson equations with discontinuous coefficients. The model allows calculating not only equilibrium potentials but also detailed dynamics of ion concentrations and potentials during short-term changes in membrane permeability for different ions. A distinctive feature of the created model is the ability to describe terminal processes like irreversible changes in membrane permeability which leads to significant alteration in ion concentrations both in the cytoplasm and in the extracellular space. The ability to model irreversible and long-lasting processes is a valuable addition to models of this kind. Thus, the proposed approach can be used as a tool for understanding experimental data obtained in the study of spreading depolarizations and negative ultraslow potentials observed during migraines, head injuries and ischemic processes in the brain.

</details>

## Climate, atmosphere and Earth

### [A multidecadal resolution-enhanced Arctic Sea Ice record from Generative AI](https://arxiv.org/abs/2612.04572)
*Are Frode Kvanum, Malte M\"uller, Cyril Palerme et al.* · `physics.ao-ph` · arXiv:2612.04572v1 · relevance 0.09

- **In one sentence**: The paper uses conditional generative machine learning to downscale historical SSM/I passive-microwave observations into AMSR-like high-resolution, multi-frequency brightness temperatures, extending a fine-scale Arctic sea-ice record back to 1987.
- **In plain words**: Satellites have measured Arctic sea ice for over four decades, but the older instruments see the ice at coarse resolution, so small-scale features are blurred out. The authors trained a generative machine learning model to fill in fine detail, turning older satellite readings into sharper images that resemble those from a newer sensor. They report that the reconstruction reproduces fine-scale structure in modern data and gives a range of plausible high-resolution versions rather than a single answer.
- **Why it matters**: A consistent high-resolution sea-ice record reaching back to 1987 could help researchers study small-scale ice behaviour over a longer period than before. The authors note the reconstruction shows smaller sea-ice extent than existing records, which could matter for climate data records, though the text does not go further into how large or what that means for those records.
- **Background needed**: - Passive microwave sensors detect the natural microwave glow of the surface; the signal reveals whether it is ice or open water.
- SSM/I and AMSR are successive satellite instruments; AMSR is finer resolution and has been flying since 2002.
- Sea-ice extent is the area of ocean covered by ice above a set concentration threshold.
- Brightness temperature is the measured microwave signal strength, expressed in kelvin.
- Downscaling means estimating fine-resolution detail from coarse data.
- Conditional generative machine learning produces plausible detailed outputs given input data, and can yield an ensemble of possible answers to show uncertainty. · level: research-level

<details><summary>Original abstract</summary>

Passive-microwave satellite observations in the Arctic are the most important data sources for long, continuous sea-ice records, providing more than four decades of uninterrupted Arctic observations. These records provide far-reaching support for Arctic science, including sea-ice decline, ecosystem vulnerability, climate response and human activities. Despite the length of current records, they are limited to coarse spatial resolutions, and our ability to investigate fine-scale variability from passive-microwave observations has only been possible since 2002. Here we use conditional generative machine learning to overcome the resolution limitations of historical satellite observations by reconstructing high-resolution, AMSR-like multi-frequency brightness temperatures from historical SSM/I observations. Our model skillfully reproduces fine-scale spatial structure from modern satellite observations, and represents uncertainty through an ensemble of plausible high-resolution realizations. Our high-resolution reconstruction exhibits smaller sea-ice extent than existing records, which has implications for climate data records. Our new satellite downscaling framework extends modern passive-microwave capabilities back to 1987, establishing a consistent high-resolution satellite record that spans more than three decades and provides spatial scales that were previously inaccessible in historical observations. Through this work, we provide a prospective path to recover previously inaccessible spatial scales from historical satellite records using modern satellite improvements with generative machine learning.

</details>

### [Ocean boundary forecasts enhance hybrid dynamical-AI seasonal prediction](https://arxiv.org/abs/2612.06156)
*Yanbo Nie, Agniv Sengupta, Duncan Watson-Parris et al.* · `physics.ao-ph` · arXiv:2612.06156v1 · relevance 0.08

- **In one sentence**: A hybrid physics-AI atmospheric model (NeuralGCM) is driven by forecast sea surface temperature and sea ice anomalies and compared with persistence forcing and the SEAS5 dynamical seasonal system for seasonal precipitation hindcasts.
- **In plain words**: Predicting how much rain or snow a region gets over a season, months ahead, matters for planning around droughts and floods. This paper tests whether a model that mixes conventional atmospheric physics with machine learning can do this well when it is fed forecasts of ocean and sea-ice conditions that change over time. The hybrid model performs about as accurately as the established SEAS5 forecasting system overall, and it is better at estimating its own uncertainty, but the comparison depends on the region.
- **Why it matters**: The authors report that the hybrid model beats SEAS5 for winter precipitation in the western United States and for summer precipitation over the Tibetan Plateau region. They link these gains to jet-stream variability and circulation biases, though they describe these links as exploratory, so the explanation is tentative. The work bears on whether AI-assisted models can complement traditional seasonal forecasts.
- **Background needed**: - Seasonal forecasting: predicting average conditions over months, not day-by-day weather.
- Boundary conditions: slowly changing surface inputs such as sea surface temperature and sea ice that steer the atmosphere.
- Persistence: a simple baseline that assumes current anomalies stay the same.
- Hindcast: a retrospective forecast run on past years to test skill.
- SEAS5: the European Centre's operational dynamical (physics-based) seasonal forecast system.
- NeuralGCM: a hybrid model combining a physics-based atmospheric core with learned neural-network components.
- Jet stream and barotropic energy conversion: large-scale upper-level winds and a mechanism by which the flow exchanges energy; these are used here as diagnostics.
- Skill and calibration: skill measures how well forecasts match observations; calibration measures whether stated uncertainty matches actual error. · level: research-level

<details><summary>Original abstract</summary>

Seasonal precipitation prediction is essential for climate-risk preparedness but remains challenging, motivating the exploration of the potential of hybrid dynamical-artificial intelligence (AI) atmospheric models with forecast-evolving boundary conditions. We drive NeuralGCM with forecasted sea surface temperature and sea ice anomalies superimposed on climatology from reanalysis, and evaluate its hindcasts against a simplified forcing configuration with persistence and a dynamical prediction system, SEAS5, that provides the boundary conditions. Evolving forcing improves circulation and precipitation skill relative to persistence. Although performing broadly comparably in accuracy and better in uncertainty calibration, comparisons with SEAS5 vary across regions. NeuralGCM shows locally higher precipitation skill than SEAS5 over the western United States in winter and the Tibetan Plateau region in summer. Exploratory diagnostics associate these gains with jet-related variability, background-flow biases, and barotropic energy conversion. These findings highlight forecast-evolving boundaries and realistic atmospheric circulation responses as complementary key factors for hybrid seasonal prediction.

</details>

## Cosmology

### [Massive neutrinos meet emergent dark energy in light of DESI DR2](https://arxiv.org/abs/2612.04453)
*Yi-Min Zhang, Tian-Nuo Li, Guo-Hong Du et al.* · `astro-ph.CO` · arXiv:2612.04453v1 · relevance 0.19

- **In one sentence**: This paper tests how emergent dark energy models (MEDE and PEDE) change the upper limit on the total neutrino mass when CMB, DESI DR2 BAO and supernova data are combined, comparing them with LambdaCDM and w0waCDM.
- **In plain words**: Astronomers use measurements of the early universe, galaxy distances and exploding stars to pin down how dark energy behaves and how heavy neutrinos are. This paper asks whether assuming a particular dark energy model changes the neutrino mass limit that comes out. The authors find that it does: the MEDE model loosens the upper limit on the summed neutrino mass to 0.131 eV, compared with 0.073 eV in the standard model, while the PEDE model gives a higher Hubble constant and fits the data noticeably worse.
- **Why it matters**: Neutrino mass limits from cosmology depend on the dark energy assumptions, so a limit quoted without that context can be misleading. The paper also reports that MEDE fits the data slightly better than the standard model, which bears on whether emergent dark energy is a serious alternative; the text does not establish that either model is correct.
- **Background needed**: - Dark energy: the unknown cause of the accelerating expansion of the universe; cosmologists model it with an equation of state w that can change over time.
- LambdaCDM: the standard "concordance" model, with a constant dark energy term and cold dark matter.
- w0waCDM: an extension where dark energy's equation of state drifts over time (parameters w0 and wa).
- Neutrino mass (sum of m_nu): neutrinos are very light particles; cosmology only gives an upper bound on their total mass, in electronvolts (eV).
- CMB (cosmic microwave background): the afterglow of the Big Bang, used as a precision probe of the early universe.
- BAO (baryon acoustic oscillations): a standard ruler in galaxy distributions; DESI is a large galaxy survey and DR2 is its second data release.
- Hubble constant (H0): the present expansion rate of the universe.
- Phantom behavior: an equation of state below -1, which the paper associates with the PEDE fit.
- MEDE / PEDE: two specific emergent dark energy models, where dark energy arises from a new field rather than a fixed constant. · level: research-level

<details><summary>Original abstract</summary>

Recent baryon acoustic oscillation (BAO) measurements from DESI have brought new opportunities and challenges to the study of the nature of dark energy and neutrino masses. In this work, we investigate the impact of emergent dark energy models on cosmological neutrino mass constraints. By combining cosmic microwave background (CMB), DESI DR2 BAO, and supernova data, we find that the metastable emergent dark energy (MEDE) and $w_0w_a$CDM models yield very similar neutrino mass constraints owing to their similar dark energy equation-of-state evolution. For the CMB+DESI+DES-Dovekie data, the MEDE model yields an upper limit of $\sum m_\nu<0.131\,\mathrm{eV}$, relaxing the corresponding limit of $0.073\,\mathrm{eV}$ in $\Lambda$CDM by approximately 79\%. Interestingly, the phenomenologically emergent dark energy (PEDE) model yields $\sum m_\nu=0.142\pm0.047\,\mathrm{eV}$, together with a higher Hubble constant of $H_0=71.01\pm0.41\,\mathrm{km\,s^{-1}\,Mpc^{-1}}$, owing to its persistent phantom behavior. We also find that the MEDE model is statistically favored over the $\Lambda$CDM model and performs comparably to the $w_0w_a$CDM model, whereas the PEDE model provides a substantially worse fit to the observational data. Our study demonstrates that cosmological neutrino mass constraints depend on the evolution of dark energy and highlights the importance of accounting for the consistency of dark energy models with observational data when constraining neutrino masses.

</details>

### [Diagnosing dark energy in the post-DESI era: From effective dynamics to multi-probe consistency tests](https://arxiv.org/abs/2612.04947)
*Xin Zhang* · `astro-ph.CO` · arXiv:2612.04947v1 · relevance 0.15

- **In one sentence**: A review of post-DESI dark-energy research that treats evolving dark energy as an effective description and tests it against interacting dark-energy, modified-gravity, Hubble-tension, S8-tension and neutrino-mass constraints, with multi-probe consistency checks.
- **In plain words**: This review looks at the question of whether the accelerating expansion of the universe is caused by a fixed "cosmological constant" or by something that changes over time. Recent measurements from the DESI galaxy survey, combined with cosmic microwave background and supernova data, show a moderate hint that dark energy may be evolving. The authors stress that this hint is not a definitive detection, and they argue the field should move from simply fitting parameters toward testing several physical explanations against each other.
- **Why it matters**: Dark energy makes up most of the universe's energy content, so whether it changes over time would matter a great deal for cosmology. The text is a review rather than a new measurement, so it summarizes the state of the evidence and its limits instead of settling the question.
- **Background needed**: - Cosmological constant (Lambda): the simplest dark-energy model, a constant energy density that drives accelerated expansion; the standard model is called Lambda-CDM.
- Equation of state: the ratio of a dark energy's pressure to its energy density; a constant value of -1 corresponds to a cosmological constant. "Phantom crossing" means this ratio moves across -1 over time.
- Baryon acoustic oscillations (BAO): a ripple pattern from early sound waves in the universe, used as a standard ruler to measure expansion history.
- Cosmic microwave background (CMB): the leftover glow from the early universe, used to measure its composition and geometry.
- Hubble tension: a disagreement between locally measured and early-universe-inferred expansion rates.
- S8 tension: a mismatch in how clumpy matter appears on large scales between different measurements.
- Neutrino mass: neutrinos are very light particles whose total mass affects how structure grows and is constrained by cosmological data.
- Likelihood: a statistical function that scores how well a model fits data. · level: research-level

<details><summary>Original abstract</summary>

The recent baryon acoustic oscillation (BAO) measurements from the Dark Energy Spectroscopic Instrument (DESI) have sharpened one of the central questions in modern cosmology: whether cosmic acceleration is driven by a true cosmological constant or by new physics in the dark sector, gravity, or the early Universe. Although DESI BAO data alone remain broadly consistent with flat $\Lambda$CDM model, their combination with cosmic microwave background (CMB) and supernova observations shows a moderate preference for an evolving dark-energy equation of state, often associated with effective phantom-crossing behavior. This preference should not be interpreted as a definitive detection of a time-varying dark-energy fluid. Rather, it exposes a broader degeneracy among late-time dynamical dark energy, dark-sector interactions, modified gravity, early-Universe sound-horizon calibration, neutrino-mass inference and residual systematics. In this review, we summarize the post-DESI status of dark-energy research, emphasizing both the significance and the limitations of the present evidence. We discuss dynamical dark energy as an effective description of the expansion history, compare it with interacting dark-energy and modified-gravity interpretations, and examine how the Hubble tension, the $S_8$ tension and cosmological neutrino-mass constraints act as joint consistency tests of the underlying framework. We further highlight the role of future geometry, growth, absolute-distance and baryon-distribution probes, together with reproducible multi-probe likelihoods, in distinguishing physical mechanisms from statistical fluctuations and residual systematics. We argue that the post-DESI era is shifting dark-energy research from parameter fitting toward multi-sector physical diagnosis.

</details>

## Galaxies

### [The vertex deviation of young giants with Gaia DR4: Two types of spiral arm in the Milky Way disc?](https://arxiv.org/abs/2612.06229)
*Natsuki Funakoshi, Daisuke Kawata, Brian Thorsbro et al.* · `astro-ph.GA` · arXiv:2612.06229v1 · relevance 0.15

- **In one sentence**: Using 12,899 young giant stars from Gaia DR4, the authors map the vertex deviation (velocity-ellipse tilt) across the Milky Way disc with a hierarchical Bayesian forward model and compare it with stellar over-densities and high-mass star-forming regions to test density-wave versus transient spiral-arm models.
- **In plain words**: The paper asks what kind of spiral arms the Milky Way has, by studying how the stars in the galaxy's disc are moving. Stars do not all move in perfectly round paths; their velocities form a slightly tilted pattern, and the tilt changes near the arms in ways that depend on the arm model. The authors measured this tilt for about 12,900 young giant stars and found that the pattern differs by distance from the galactic centre.
- **Why it matters**: Spiral arms shape how stars and gas are distributed and how stars form, so knowing their physical origin matters for understanding the galaxy as a whole. The result suggests that the Milky Way may not follow one arm model everywhere, with more density-wave-like behaviour in the inner disc and more transient-arm-like behaviour in the outer disc; the text does not establish how general this is beyond the Milky Way.</why>
<parameter name="background">- The Milky Way is a spiral galaxy; its disc contains arms of denser gas and young stars.
- Density-wave theory: arms are long-lived patterns, and a standard prediction is that the velocity tilt flips sign near arm peaks and between arms.
- Transient/dynamic arms: arms are short-lived and form from disturbances, so the sign-flip pattern need not appear.
- Vertex deviation (l_v): an angle describing the tilt of the velocity ellipse in the plane of radial and rotational motion.
- Gaia: a European space telescope that measures precise positions and motions of stars; DR4 is a planned data release.
- Young giants: evolved, bright stars that are young enough to trace recent spiral structure.
- Hierarchical Bayesian forward model: a statistical method that fits a model to noisy data while accounting for uncertainty at several levels.
- Galactocentric radius: distance from the galaxy's centre.</why>
<parameter name="background">x
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

The nature of the spiral arms of the Milky Way is still under debate. The vertex deviation, $l_{\mathrm{v}}$, measures the tilt of the velocity ellipse in the radial--azimuthal velocity plane and provides a critical test of spiral-arm models. Classical density-wave theory predicts that $l_{\mathrm{v}}$ changes sign both near arm density maxima and in inter-arm regions. In simulations with dynamic/transient spiral arms, this pattern of sign changes is not always seen, and $l_{\mathrm{v}}$ near arm density maxima can be positive, negative, or close to zero. Using 12,899 young giants with \textit{Gaia} DR4, we map $l_{\mathrm{v}}$ in the Milky Way disc with a hierarchical Bayesian forward model, and compare the map with the over-density of young giants and with the spiral arms traced by high-mass star-forming regions. We find that the relation between $l_{\mathrm{v}}$ and the spiral structure differs with Galactocentric radius. In the outer disc, at $R \gtrsim 10$ kpc, $l_{\mathrm{v}}$ does not show the behaviour expected for density waves: it is positive at the Perseus arm and negative at the Outer arm. This is consistent with dynamic/transient spiral arm picture. In contrast, in the inner disc, at $R \approx 7$-$9.5$ kpc, $l_{\mathrm{v}}$ appears to change sign as expected for density waves. These results suggest that density-wave-like and dynamic-arm-like behaviour coexist in the Milky Way disc depending on radius.

</details>

### [Realistic Lightcurves and Observability of Quasars and Supermassive Black Hole Binaries in LSST](https://arxiv.org/abs/2612.04495)
*Edyn Davies, Maria Charisi, Daniel D'Orazio et al.* · `astro-ph.GA` · arXiv:2612.04495v1 · relevance 0.14

- **In one sentence**: The paper simulates six-band LSST-like lightcurves of quasars hosting supermassive black hole binaries (periodic accretion, Doppler boosting, self-lensing) against matched single-quasar controls, to assess which binaries are detectable.
- **In plain words**: Pairs of giant black holes at the centres of distant galaxies may show regular, repeating brightness changes as they orbit each other. This paper builds a large set of computer-simulated brightness records, as the future LSST survey would see them, and checks which kinds of pairs would be visible. The authors also release four datasets of 600,000 simulated lightcurves each, plus the code that made them.
- **Why it matters**: Finding such binaries would be a direct sign of merging giant black holes, which matters for how galaxies grow. The simulated datasets are offered as a benchmark for anyone searching quasar variability, though the text does not show how well the search methods would actually perform on real data.
- **Background needed**: - Quasar: a very bright, active core of a distant galaxy, powered by a supermassive black hole that brightens and dims irregularly.
- Supermassive black hole binary: two such black holes orbiting each other, which could produce periodic signals.
- Lightcurve: a record of brightness over time.
- LSST: the Legacy Survey of Space and Time, a large telescope survey planned to image the sky repeatedly in six filter bands.
- Damped random walk / damped harmonic oscillator: statistical models of the random brightness wandering seen in quasars.
- Doppler boosting and self-lensing: effects of the orbital motion and the gravitational bending of light that can make the pair brighten periodically.
- Signal-to-noise ratio: how strong a signal is compared with measurement noise; a value below 1 means the signal is weaker than the noise. · level: research-level

<details><summary>Original abstract</summary>

Supermassive black hole (SMBH) binaries may be detected as quasars with periodic variability in the Legacy Survey of Space and Time (LSST). Binaries can produce a variety of bright periodic signals due to periodic modulations in the accretion rate, relativistic Doppler boosting, and self-lensing. We present a large suite of simulated SMBH binary lightcurves that incorporate these mechanisms for a broad range of physical and observing parameters. The periodic signals are injected on quasar variability, described by the Damped Random Walk (DRW) and the Damped Harmonic Oscillator (DHO) models, and parameters correlated with the quasar/binary properties. We produce six-band lightcurves with LSST-like photometric errors and observing patterns. We also produce a control sample of quasar variability-only lightcurves with similar DRW/DHO properties, mean magnitudes, and observing patterns. We explore which quasar/binary parameters produce observable lightcurves in LSST and conclude that high-mass systems ($M_{tot}\gtrsim10^9M_{\odot}$) can remain observable out to redshift $\sim$5-7, whereas low-mass binaries ($M_{tot}\lesssim10^7M_{\odot}$) are restricted to redshift $\lesssim$0.5. We demonstrate that the $r$ and $i$ bands provide the best lightcurves for periodicity searches. Binaries are more variable than single-SMBH quasars, with lightcurve variance $\sim35-45\%$ higher. However, they produce relatively weak signals with $>50\%$ of simulations showing signal-to-noise ratios $<1$, and may be challenging to detect. Simulations with periodic accretion for high eccentricity, and high mass ratio binaries produce the strongest signals. We provide four datasets of 600,000 lightcurves each (two with binary signals and two with quasar variability only), along with the code that generated them. These lightcurves can serve as a benchmark for quasar variability studies and quasar periodicity searches.

</details>

## Exoplanets and planetary science

### [Refractory solid condensation detected in an embedded protoplanetary disk](https://arxiv.org/abs/2612.04543)
*Melissa K. McClure, Merel van't Hoff, Logan Francis et al.* · `astro-ph.EP` · arXiv:2612.04543v1 · relevance 0.15

- **In one sentence**: JWST infrared and ALMA millimeter observations of the young protostar HOPS-315 report warm SiO gas and crystalline silicate minerals in the inner disk (within 2.2 au), which the authors compare with condensation and disk-structure models to argue for early refractory solid re-condensation.
- **In plain words**: The paper looks at a very young star, HOPS-315, surrounded by a disk of gas and dust where planets could form. The authors report finding warm silicon monoxide gas and crystalline mineral grains close to the star, in a part of the disk separate from a jet of material. They read this as the moment when rocky solids first condense out of hot gas, which is the same kind of step that began building the rocky bodies in our Solar System.
- **Why it matters**: If the interpretation holds, it offers a direct observational look at the earliest stage of rock formation in another planetary system, something usually only inferred from meteorites. The text does not show how robust the identification is beyond the comparison with models, so the claim should be treated as a proposed interpretation pending further checks.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Refractory solids: minerals that survive high temperatures, such as silicates; they condense first as hot gas cools.
- Condensation: gas turning directly into solid grains as it cools.
- Sublimation: ice or solid grains turning back into gas when heated.
- Silicon monoxide (SiO): a gas whose emission traces hot, rock-forming material.
- au (astronomical unit): the Earth–Sun distance; 2.2 au is roughly twice that.
- JWST (infrared) and ALMA (millimeter radio) are the telescopes used.
- Meteorites and early Solar System chronology provide the comparison point. · level: research-level

<details><summary>Original abstract</summary>

Terrestrial planets and small bodies in our Solar System are theorized to have assembled from interstellar solids mixed with rocky solids that precipitated from a hot, cooling gas (McDonough et al. 1995, Lodders 2003). The first high-temperature minerals to re-condense from this gaseous reservoir start the clock on planet formation (Connelly et al. 2012, Lichtenberg et al. 2023). However, the production mechanism of this initial hot gas and its importance to planet formation in other systems are unclear. We report here the astronomical detection of this t=0 moment, capturing the building blocks of a new planetary system beginning its assembly. The young protostar HOPS-315 is observed at infrared and millimeter wavelengths with the James Webb Space Telescope (JWST) and the Atacama Large Millimeter Array (ALMA), revealing a reservoir of warm silicon monoxide gas and crystalline silicate minerals low in the atmosphere of a disk within 2.2 au of the star, physically isolated from the millimeter SiO jet. Comparison with condensation models with rapid grain growth and disk structure models suggests the formation of refractory solids analogous to those in our Solar System. Our results indicate that the environment in the inner disk region is influenced by sublimation of interstellar solids and subsequent refractory solid re-condensation from this gas reservoir on timescales comparable to refractory condensation in our own Solar System.

</details>

### [Inferring the Size of Directly-Imaged Exoplanets Using Solar System Phase Curves](https://arxiv.org/abs/2612.04525)
*Gabrielle Suissa, Tyler D. Robinson, Eric Agol et al.* · `astro-ph.EP` · arXiv:2612.04525v1 · relevance 0.09

- **In one sentence**: The paper builds a statistical prior from phase-dependent reflectance of solar system planets and Titan to reduce the radius-albedo degeneracy when inferring sizes of directly imaged exoplanets.
- **In plain words**: Astronomers who photograph distant planets can see how bright they are, but not easily tell whether a planet is large and dark or small and shiny. This paper uses measurements of how sunlight reflects off our own solar system's planets and Titan, at different viewing angles, as a starting assumption to narrow down the likely size. The authors report that, for simulated Jupiter- and Neptune-like planets, the inferred radii are typically 10% to 40% from the true value.
- **Why it matters**: Size is a basic property of an exoplanet, and direct imaging is one of the few ways to study planets far from their star, so a better way to estimate size matters for that work. The approach is a complementary tool rather than a full solution: the text notes that confidence intervals are dominated by the solar system prior, which means the answer depends on how well our solar system represents other planets.
- **Background needed**: - Direct imaging: photographing a planet separately from its bright host star, usually by blocking the star's light.
- Reflected light: the planet shines by reflecting starlight, so its brightness depends on both its size and how reflective (albedo) its surface and atmosphere are.
- Radius-albedo degeneracy: a big dark planet and a small bright planet can look equally bright, so brightness alone cannot fix the size.
- Phase curve: how a planet's brightness changes with its viewing angle relative to the star, as it orbits.
- Prior: an assumption about likely values, based on earlier data, that is combined with new measurements.
- Log-normal distribution: a statistical shape for quantities that are always positive and span a wide range, often used for sizes and brightnesses. · level: research-level

<details><summary>Original abstract</summary>

Inferring an exoplanet's size from direct imaging observations in reflected light can be challenging due to a degeneracy between planetary radius and reflectivity -- small, reflective worlds can appear equally as bright as large, absorptive worlds. However, a retrieved radius need not be fully degenerate with reflectivity due to the physical bounds on, and prior measurements of, planetary reflectance. We explore using a curated dataset of the phase-dependent reflectance of all solar system planets as well as Titan to create a true statistical prior that can be applied when inferring a planetary size from phase-dependent brightness measurements. As a simple test case, we use a median solar system phase curve to show how well the radius of solar system bodies could be inferred from a brightness measurement at a known planet-star separation. As a more robust experiment, we fit the phase-dependent solar system data with a log-normal distribution to generate a statistical prior and, then, use this prior to explore radius inferences for modeled Jupiter- and Neptune-like exoplanets in scenarios where the brightness and orbit measurements are realistically uncertain. We find that the inferred radii are typically 10%-40% within the true value. Furthermore, these experiments show that confidence intervals on the inferred radius are dominated by the solar system prior even when the flux ratio and orbital distance measurements have large (20%) uncertainty. Our solar system phase curve prior could be adopted into reflected light retrieval tools and provides a complementary solution to the challenging "radius-albedo degeneracy."

</details>

## High-energy astrophysics

### [QCD Magnetars as the Engines of Fast Radio Bursts: A Confrontation with CHIME and FAST Data](https://arxiv.org/abs/2612.04749)
*Rachid Ouyed (Department of Physics, Astronomy, University of Calgary et al.* · `astro-ph.HE` · arXiv:2612.04749v1 · relevance 0.19

- **In one sentence**: A proposed model in which fast radio bursts (FRBs) come from a "QCD magnetar," a neutron star whose core has turned into a ferromagnetic quark phase long after birth, tested against CHIME/FRB Catalog 2 energies and widths and FAST bursts from FRB 20240114A.
- **In plain words**: Fast radio bursts are millisecond flashes of radio waves from distant galaxies, and their origin is still debated. This paper proposes that some of them come from old neutron stars whose cores later change into a magnetized form of quark matter, which releases magnetic bubbles that surface at the star's pole and ring together to produce the burst. The authors say that, with five adjustable parameters, the model reproduces the energies and brightest fluences in CHIME's catalog and the burst durations of one repeating source within about a factor of three.
- **Why it matters**: The model tries to explain three puzzling features at once: repeaters with no detectable spin period, bursts with a energy ceiling, and sources far from star formation. Whether it is right depends on the fit to data and on the untested predictions the authors list (such as bursts without bright X-rays, and spin periods of 0.4 to 2 s), so it should be read as a proposal to be checked, not an established result.
- **Background needed**: - Fast radio bursts (FRBs): brief, very bright radio flashes from outside our galaxy; some repeat.
- Neutron star: the collapsed core of a massive star, extremely dense and strongly magnetized.
- Magnetar: a neutron star with an exceptionally strong magnetic field, around 10^14 to 10^15 gauss in ordinary models; this paper invokes about 10^17 G in the core.
- Quark matter: matter in which quarks, the particles inside protons and neutrons, are no longer bound into separate hadrons; a hybrid star has a quark core inside a normal neutron-star shell.
- Erg: a unit of energy; 10^42 erg is roughly the energy scale of a very large solar flare over short times.
- Fluence: the total energy received per unit area from a burst; CHIME is a Canadian radio telescope and FAST is a large Chinese radio dish.
- Polar cap: the small region around a magnetic pole where radio emission is thought to be launched. · level: research-level

<details><summary>Original abstract</summary>

The most active repeating fast radio bursts (FRBs) show no spin period, burst energies rarely exceed 10^42 erg, and some sources lie far from star formation. We trace all three to a QCD magnetar: the hybrid star left when a massive neutron star's core converts to quark matter, up to tens of millions of years after birth. Classical magnetars get their field when the neutron star forms, in a supernova or a merger; here an isolated neutron star gains one long after its birth, when its core converts to a ferromagnetic quark phase. That core has a ~10^17 G field and holds ~10^49 erg, shed as magnetic bubbles. These surface in the polar cap with radii near 15 cm, and a group ringing together yields the FRB. Bubble size sets the frequency and bubble number the energy, so energies have a ceiling, a few times 10^41 erg near 1 GHz, at all durations. In some stars internal dissipation aligns magnetic and spin axes, and an observer on that axis sees bursts at every rotational phase, with no spin period in arrival times or, mostly, position angles. With five parameters the model reproduces the energies and brightest fluences of CHIME/FRB Catalog 2, and its median width within 30%. If the bubbles that surface together ring in step, like an antenna array, distances match, 5.6% of sources repeat (2.3% observed), and durations fit 11,553 FAST bursts of FRB 20240114A within a factor of three. A discharge cycle of the core surface can give FRB 20180916B's windows. Once the crust seals the polar cap, the star is an X-ray-bright magnetar like SGR 1935+2154 (FRB 200428). We predict bursts without bright X-rays, spin periods of 0.4-2 s in ordinary repeaters, and windows that open first at high frequency.

</details>

### [On the Position of Radio Pulsars with High-Energy Emission in the $\dot{P}$--$P$ Diagram and Their Evolution](https://arxiv.org/abs/2612.05387)
*I. F. Malov, M. A. Timirkeeva* · `astro-ph.HE` · arXiv:2612.05387v1 · relevance 0.18

- **In one sentence**: Analysis of where radio pulsars with detected high-energy (gamma-ray) emission sit on the period–period-derivative diagram relative to the gamma-ray pulsar death line, and whether dipole spin-down or additional ohmic losses explain their slowdown.
- **In plain words**: Pulsars are spinning neutron stars that sweep out beams of radio waves and, in some cases, high-energy radiation. This paper looks at a sample of such pulsars on a standard chart that plots how fast each one spins against how quickly it is slowing down. Most of them sit in the region the simplest theory predicts, except seven that behave unusually.
- **Why it matters**: The chart position of a pulsar is a rough guide to its age and its energy loss, so checking which objects fall outside the expected region tests the basic models of how these stars emit. The text suggests that the slowdown of very fast (millisecond) and very slow pulsars may need extra energy-loss processes beyond the standard model, but the abstract gives no full details of how strong this conclusion is.
- **Background needed**: - Pulsar: a rapidly rotating neutron star, the collapsed core of a massive star, that emits beams of radiation.
- Period P: time for one rotation. Period derivative (P-dot): how much the period lengthens each second, a measure of slowdown.
- P-dot–P diagram: a chart of these two quantities used to compare pulsars and estimate their ages and magnetic fields.
- Death line: the boundary on the chart below which a pulsar is assumed to be too weak to produce gamma rays.
- Magnetic dipole radiation model: the standard picture in which a spinning magnetized star loses energy as a rotating magnetic dipole emitting electromagnetic waves.
- Ohmic losses: energy lost as electric currents flow through a resistive plasma in the magnetosphere, the region of charged particles around the star.
- Millisecond pulsars: pulsars spinning very fast, with periods of a few milliseconds. · level: research-level

<details><summary>Original abstract</summary>

The positions of radio pulsars with detected high-energy emission in the $\dot{P}$--$P$ diagram have been analyzed. With the exception of seven objects exhibiting presumably anomalous evolutionary behavior, all pulsars in the sample lie above the death line calculated for gamma-ray pulsars. It is shown that the rotational spin-down of pulsars with periods $30\,\mathrm{ms} < P < 100\,\mathrm{ms}$ can be described within the conventional magnetic dipole radiation model. To explain the spin-down of millisecond and long-period pulsars, ohmic losses associated with electromagnetic fields and currents in the neutron star magnetosphere must be taken into account.

</details>

## Stars and the Sun

### [The most metal-poor star cluster stream of the Sagittarius dwarf galaxy near the Sun](https://arxiv.org/abs/2612.06268)
*Akshara Viswanathan, Madeleine McKenzie* · `astro-ph.GA` · arXiv:2612.06268v1 · relevance 0.20

- **In one sentence**: High-resolution Magellan/MIKE spectroscopy of 12 candidate members, combined with Gaia DR3 astrometry, confirms Vaigai (Stream #17) as a nearby, very metal-poor stellar stream whose orbit and chemistry match the Sagittarius dwarf galaxy, and argues it comes from a disrupted low-mass star cluster.
- **In plain words**: Stars that were once part of a star cluster can be pulled out by the gravity of the Milky Way and spread into long, thin streams that still trace their original orbit. This paper studies one such stream, called Vaigai, which lies about 1.5 kilobytes... more precisely 1.5 kiloparsecs (roughly 5,000 light-years) from the Sun. The authors measured the chemistry and motions of 12 of its stars and found it is extremely poor in iron, old, and most likely came from a small cluster that was torn apart after being captured by the Sagittarius dwarf galaxy.
- **Why it matters**: The stream is the closest known coherent stellar stream and the most metal-poor cluster yet linked to Sagittarius, which suggests that the most metal-poor clusters may be broken up preferentially. This could matter for how galaxies build up their star clusters and halos, though the text alone does not establish how general this pattern is.
- **Background needed**: - Stellar stream: a trail of stars stripped from a star cluster or small galaxy, following a similar orbit.
- Metallicity [Fe/H]: astronomers' measure of how much iron (any element heavier than hydrogen and helium) a star has relative to the Sun; -2.73 means about 1/500 of the solar amount.
- Dex: a logarithmic unit; 0.5 dex is a factor of about 3.
- Sagittarius (Sgr) dwarf galaxy: a small satellite galaxy being absorbed by the Milky Way.
- Gaia DR3: European space telescope catalogue giving precise positions, motions and brightnesses of stars.
- High-resolution spectroscopy: splitting starlight into its colours in fine detail to read off chemical composition and velocities.
- N-body model: a computer simulation of many gravitating particles, used here to trace how the stream was stripped.
- Pericentre: the point of closest approach of an orbit to the central mass.
- Dark-matter-free: the progenitor is inferred to have little or no dark matter, based on its stellar motions. · level: research-level

<details><summary>Original abstract</summary>

Context: Stellar streams from dissolved star clusters retain the chemistry and orbits of their progenitors and the galaxies that once hosted them. Aim: We confirm and characterise Vaigai (Stream #17), a nearby stream candidate identified by STREAMFINDER in Gaia DR3, and establish the nature and origin of its progenitor. Methods: We combine high-resolution Magellan/MIKE spectroscopy of 12 candidate members with Gaia DR3 astrometry and photometry. We use the 6D positions and velocities to derive the mean orbit of the stream, and the high-resolution spectra to derive the chemical abundances of the member stream stars. Results: At 1.5 kpc, Vaigai is the closest known coherent stellar stream. It is very metal-poor ($\langle\mathrm{[Fe/H]}\rangle = -2.73^{+0.06}_{-0.05}$) with no resolved metallicity spread ($\sigma_{\rm [Fe/H]} \sim 0.10$ dex), old ($12.9\pm1.1$ Gyr) and dynamically cold ($\sigma_{\rm los} = 3.9^{+0.9}_{-0.7}$ km s$^{-1}$). These properties point to a low-mass, dark-matter-free star cluster progenitor, although we detect no Na-Al variations. The stream's mean orbit, orbital pole, energy and angular momentum match those of the Sagittarius (Sgr) dwarf galaxy, and its abundances match those of very metal-poor Sgr stream stars. N-body models of Sgr place its origin in the outskirts of Sgr, stripped during one of its earliest pericentric passages. Conclusions: Vaigai is a disrupted satellite of a satellite: the most metal-poor star cluster yet associated with Sgr, $\sim$0.5 dex below any of its surviving globular clusters. It is also the first spectroscopically confirmed stream from a disrupted Sgr star cluster. It suggests that the most metal-poor clusters may be disrupted preferentially.

</details>

### [Gaia DR4: Astrometric Binary Processing](https://arxiv.org/abs/2612.04623)
*F. Arenou, P. Panuzzo, N. Leclerc et al.* · `astro-ph.SR` · arXiv:2612.04623v1 · relevance 0.17

- **In one sentence**: Describes the Gaia DR4 processing pipeline and catalogue for identifying unresolved binary and multiple star systems from epoch astrometry, including orbital, acceleration and jerk solutions, with a focus on sample completeness.
- **In plain words**: Many stars that look like single points of light are actually two or more stars orbiting each other, and their wobbling motion across the sky gives them away. This paper explains how the team sorted through Gaia's very detailed position measurements for about two billion stars to find these hidden systems and fit orbits to them. The authors report more than 3.6 million orbital solutions, about 0.5 million candidate solutions that still need checking, and 3.3 million acceleration or jerk solutions.
- **Why it matters**: Knowing how common binary stars are, and what they are like, helps test theories of how stars form and evolve. The authors say the catalogue could also reveal a few thousand substellar companions and a few dozen candidate black holes or neutron stars, but the text does not show these results yet, only what the data are expected to allow.
- **Background needed**: - Gaia is a European space observatory that measures precise positions and motions of stars in the Milky Way.
- Astrometry means measuring star positions and how they shift over time.
- Unresolved binary: two stars too close together to be seen separately, so they appear as one object.
- Orbital solution: a fitted description of the orbit of a companion around its star, including its period and shape.
- Acceleration or jerk solution: a simpler fit to a star whose motion changes steadily or changes its rate of change, when a full orbit cannot yet be determined.
- Substellar companion: an object too small to be a star, such as a brown dwarf or planet.
- Completeness: including nearly all systems of a given type, so that statistics are not skewed.
- DR4: the fourth public data release of Gaia; this paper describes the binary part of it. · level: research-level

<details><summary>Original abstract</summary>

The Gaia Data Release 4 (DR4) provides high-quality astrometric solutions for approximately two billion sources. However, a significant fraction of these objects are unresolved binary or multiple star systems whose motion deviates from a standard single-star model. Using the epoch astrometric data, we aim to systematically identify the unresolved non-single star candidates and determine their parameters, using the most appropriate binary star models. We present the selection of input data, the theoretical models for photometrically constant or variable (VIM) sources, the processing pipeline, the filtering adopted to eliminate outliers and the validation of the catalogue. The input data were selected to try to achieve sample completeness, in order to allow for unbiased statistical analyses of the physical properties of unresolved binary systems. Our processing strongly increases the number of astrometric binary stars compared to Gaia DR3, providing more than 3.6 million orbital solutions. In addition, there are 0.5 million orbital candidate solutions requiring further analysis, and 3.3 million acceleration or jerk solutions. For luminous companions, this catalogue will significantly improve our understanding of unresolved binaries by refining binary orbital properties and physical parameter distributions, placing tighter constraints on binary formation and evolution. Regarding dark companions, this dataset will enable the detection of a few thousand substellar companions and a few dozen candidate black holes or neutron stars.

</details>

## Chemical physics

### [Spin-orbit state interaction within spin-adapted time-dependent density functional theory including spin-conserving and spin-flip excitations](https://arxiv.org/abs/2612.05313)
*Bohan Zhang, Hewang Zhao, Longfei Chang et al.* · `physics.chem-ph` · arXiv:2612.05313v1 · relevance 0.17

- **In one sentence**: The paper extends a spin-adapted open-shell time-dependent density functional theory approach to spin-orbit state interaction by adding spin-flip-down states from XSF-TDA, combined with X-TDA states in the Tamm-Dancoff approximation.
- **In plain words**: Electrons in molecules carry a spin, and heavy atoms couple that spin to how the electrons move, which shifts and mixes the energy levels that control light absorption and emission. This paper presents a computational method that accounts for this coupling across all three spin groupings of an open-shell molecule. The authors test it on heavy-element energy splittings, molecular coupling constants, and an early example involving nitrogen-vacancy clusters, reporting improved coupling values for some diradicals and carbonyl compounds compared with the standard approximation.
- **Why it matters**: Accurate spin-orbit coupling matters for photophysics, such as phosphorescence and intersystem crossing, and the text suggests possible use for spin defects in quantum information. The text does not establish how broadly the improvements hold, and the nitrogen-vacancy application is described only as exploratory.
- **Background needed**: - Time-dependent density functional theory (TDDFT): a common computational method for calculating electronic excited states, the energies at which molecules absorb light.
- Open-shell molecules: molecules with unpaired electrons, such as radicals and diradicals.
- Spin-orbit coupling: an interaction between an electron's spin and its orbital motion, strongest in heavy atoms; it lets states of different spin multiplicity mix.
- Spin-flip excitations: excitations in which an electron's spin reverses, needed to describe some open-shell states.
- Tamm-Dancoff approximation (TDA): a simplification of TDDFT that makes calculations more stable and easier.
- Fine-structure splitting: the small energy differences between closely spaced levels caused by spin-orbit coupling.
- Nitrogen-vacancy centers: atomic-scale defects in diamond studied as qubits in quantum information science. · level: research-level

<details><summary>Original abstract</summary>

We present a spin-orbit state-interaction approach within spin-adapted open-shell time-dependent density functional theory. Building on our earlier treatment of spin-conserving and spin-flip-up excitations, we extend the framework to include spin-flip-down states obtained from XSF-TDA. Within the Tamm-Dancoff approximation, these low-spin states are combined with X-TDA states from a common high-spin reference, enabling spin-orbit mixing across all three spin sectors. The approach is assessed through excitation energies and fine-structure splittings of heavy-element systems, molecular spin-orbit coupling constants, and an exploratory application to nitrogen-vacancy clusters. The benchmarks demonstrate its applicability to both spin-orbit-coupled spectra and interstate couplings, with improved coupling constants for selected diradicals and carbonyl compounds relative to conventional TDA. The combined X-TDA/XSF-TDA framework thus offers opportunities for studying molecular photophysics and spin defects in quantum information science.

</details>

### [Electrostatic correlations in electrolytes: Models and approximations](https://arxiv.org/abs/2612.05124)
*David Fertig* · `physics.chem-ph` · arXiv:2612.05124v1 · relevance 0.14

- **In one sentence**: A perspective clarifying the distinct meanings of "electrostatic correlations" in electrolyte theory across Debye–Hückel theory, field theory, Poisson–Boltzmann extensions, density functional theory, and simulations, with emphasis on excess chemical potential decomposition and exact screening and mechanical consistency tests.
- **In plain words**: Salt water and other electrolytes contain charged particles whose positions affect one another, and scientists use the phrase "electrostatic correlations" to mean several different things. This perspective sorts out those meanings and reviews how different theories and simulations handle them. Its main points are that matching ion density profiles does not show which correlations a model actually captures, and that the split of the excess chemical potential into parts depends on the reference chosen, even though the total is fixed for a given model and state.
- **Why it matters**: Electrolyte models underpin work on batteries, colloids, biological membranes, and charged interfaces, so a clear vocabulary for what each model captures matters for comparing results. The text is a perspective rather than a report of new experiments, so its value lies in conceptual clarity and proposed tests; its practical impact is not stated in the text.
- **Background needed**: - Electrolyte: a liquid (such as salt water) containing mobile positive and negative ions.
- Poisson–Boltzmann theory: a mean-field model where each ion feels only an averaged electric potential from the others.
- Debye–Hückel theory: a linearized version of that picture, describing how charges are screened over a characteristic length.
- Electrostatic correlation: the way the position of one ion is statistically tied to the positions of others, beyond the averaged field.
- Excess chemical potential: the extra free energy cost of adding an ion to the solution compared with an ideal reference, which is split into parts depending on the reference used.
- Distribution functions / hierarchy: statistical descriptions of how likely groups of particles are to be found at given positions.
- Density functional theory: a framework that gets equilibrium properties from a functional of the density profile. · level: research-level

<details><summary>Original abstract</summary>

Electrostatic correlations influence the structure, thermodynamics, and response of electrolytes and charged interfaces, yet the term is used for distinct concepts: Coulomb interactions themselves, statistical correlations between ions, and contributions that mean-field Poisson--Boltzmann theory omits. In this perspective, I discuss how these meanings appear in Debye--Huckel theory, statistical field theory, extensions of Poisson--Boltzmann theory, density functional theory, and particle simulations. Debye--Huckel theory illustrates the distinction between linearized mean-field screening and the leading correlation contribution to bulk thermodynamics, while modified mean-field models demonstrate that oscillatory screening can be predicted using a wide variety of approaches, so agreement with density profiles alone does not identify which correlations a model captures. I also discuss the electrochemical potential and its decomposition as well as the connection of the excess chemical potential to the structure of the electrolyte. I distinguish modifications of the physical model from the statistical approximation used to solve it, using the equilibrium hierarchy of distribution functions, and show that for a specified model, state, and ideal reference, the intrinsic excess chemical potential is fixed, while its decomposition depends on the chosen reference. Exact screening constraints and mechanical consistency conditions provide further tests beyond density profiles.

</details>

## Materials science

### [Point Defects in L10 FePt: Impact on Structure, Magnetic Moment and Magnetic Anisotropy](https://arxiv.org/abs/2612.05818)
*Olle Heinonen, Intuon Chatratin, Sabrine Hachmioune et al.* · `cond-mat.mtrl-sci` · arXiv:2612.05818v1 · relevance 0.16

- **In one sentence**: First-principles density functional theory study of how dilute interstitial B, C, N and O defects in L1₀ FePt alter local structure, Fe magnetic moments and magnetocrystalline anisotropy energy (MAE), including spin-orbit-induced canting of second-shell Fe moments.
- **In plain words**: This paper uses computer simulations based on quantum physics to study tiny impurities in a magnetic alloy of iron and platinum. The alloy is considered for storing data in magnetic recording media. The authors looked at small atoms (boron, carbon, nitrogen, oxygen) squeezed into the gaps between the alloy's atoms and found that they can strongly change how strongly the material prefers to keep its magnetization in one direction.
- **Why it matters**: Magnetic anisotropy is what keeps recorded bits stable against heat, so the finding that very small amounts of impurities can have large effects suggests that impurity control matters for such materials. The text does not report experiments or device tests, so the practical impact is an inference rather than something shown here.
- **Background needed**: - L1₀ FePt: an ordered iron-platinum alloy with a crystal arrangement that favors magnetization along one axis, making it a candidate for high-density magnetic recording.
- Density functional theory (DFT): a computational method for estimating electron behavior and material properties from first principles, without fitting to experiments.
- Point defect / interstitial: a single atom out of place, here a small foreign atom sitting in a gap between the host atoms; "dilute limit" means very low concentration.
- Magnetic moment: the strength of an atom's tiny magnetic field.
- Magnetocrystalline anisotropy energy (MAE): the energy cost of turning magnetization away from its preferred crystal direction; higher values mean more thermally stable stored bits.
- Spin-orbit coupling: an interaction linking electron spin to its orbital motion, which tilts magnetic moments slightly ("canting"). · level: research-level

<details><summary>Original abstract</summary>

We use first-principles density functional theory calculations to study the effect of defects on structure and magnetic moments and magnetic anisotropy energy (MAE) in L1$_0$ FePt in the dilute limit. We find that interstitial B, C, N, and O defects have large effects on the MAE that stem from rather long-range spin density perturbations about the defect. Spin-orbit coupling also introduces a slight canting in Fe moments in the second shell about the interstitial defect. Our results affirm that small densities of interstitial defects in technological applications of L1$_0$ FePt, such as granular recording medium in magnetic recording, can have large effects on the magnetocrystalline anisotropy energy that is crucial to thermal stability of the recorded information.

</details>

### [Fabrication of NbTiN Thin Films by DC Magnetron Sputtering: Influence of Deposition Pressure on Microstructure, Defects, and Superconductivity](https://arxiv.org/abs/2612.05270)
*Bharath Reddy Lakki Reddy Venkata, Aleksandr Zubtsovskii, Sebastian Klug et al.* · `cond-mat.supr-con` · arXiv:2612.05270v1 · relevance 0.13

- **In one sentence**: Reactive DC magnetron sputtering of NbTiN films at varied argon/process pressure shows that higher deposition pressure shifts texture from (200) to (111), increases positron-probed vacancy-type defects, and lowers the superconducting transition temperature Tc.
- **In plain words**: This paper looks at how thin films of a superconducting material (niobium titanium nitride) are affected by the gas pressure used when they are coated onto a surface. The researchers grew several films at different pressures, keeping everything else the same, and examined their structure. They found that higher pressure produced more open, column-like grains and more tiny vacancy-type defects, and that the films became superconducting at a lower temperature.
- **Why it matters**: Superconducting films like this are used in some electronic and quantum-device components, so knowing which process settings create defects that reduce superconductivity may help makers tune their films. The text reports a correlation within one set of films; it does not show the same link holds for all deposition methods, though the abstract claims it is reproducible across sputtering processes.
- **Background needed**: - Thin film: a layer of material only nanometers to micrometers thick, deposited onto a substrate.
- DC magnetron sputtering: a coating method where ions knock atoms off a target so they settle on a surface; gas pressure is one adjustable setting.
- Reactive sputtering: nitrogen is added during deposition so the film forms a compound (here, a nitride).
- Superconductivity and Tc: the state where a material carries electric current with no resistance below a critical temperature (Tc).
- Texture/orientation (e.g., (200), (111)): the preferred direction in which the crystal grains line up.
- Vacancy-type defects: missing atoms in the crystal lattice, probed here by positron annihilation, where positrons (antimatter electron twins) get trapped at gaps and their lifetime and annihilation pattern are measured.
- S-parameter: a number from Doppler broadening spectroscopy that reflects how many open-volume defects are present. · level: research-level

<details><summary>Original abstract</summary>

NbTiN thin films were deposited by reactive direct current magnetron sputtering (DCMS) at different deposition pressures while keeping the other process parameters constant. Increasing the deposition pressure changed the film morphology from compact, closely packed columns to a more pronounced columnar structure and caused a texture transition from a dominant (200) to (111) orientation. Positron annihilation lifetime spectroscopy (PALS) and Doppler broadening spectroscopy (DBS) revealed that both the average positron lifetime ({\tau}av) and S-parameter increase with deposition pressure, indicating the formation of larger or possibly more concentrated vacancy-type defects, which may include defects associated with grain boundaries and their intersections. This defect evolution correlates with a decrease in the superconducting transition temperature (Tc), confirming an inverse relationship between vacancy-type defects and superconducting performance in DCMS-grown NbTiN films. These results show that the correlation between defects ({\tau}av) and Tc is reproducible across different sputtering processes and highlight the importance of defect control for superconducting and quantum-device applications.

</details>

## Soft matter and polymers

### [Competing Chirality and Alignment Generate Active Turbulence](https://arxiv.org/abs/2612.06001)
*Divya Kushwaha, Biswajit Maji, Rahul Pandit et al.* · `cond-mat.stat-mech` · arXiv:2612.06001v1 · relevance 0.11

- **In one sentence**: A simulated binary mixture of oppositely spinning polar active particles, whose alignment competes with intrinsic chirality, shows a route to active turbulence without solvent-mediated momentum transport.
- **In plain words**: The paper studies swarms of self-propelled particles that each push themselves forward and also tend to spin, with two populations spinning in opposite directions. Particles that try to line up with their neighbours compete with the spin, and the authors report that this competition produces swirling, multiscale vortices even though the motion happens at very low Reynolds number (where viscosity dominates and inertia is negligible). The abstract describes the sequence as flocking, then separation into layers of opposite spin, then vortices that interact and rearrange.
- **Why it matters**: It suggests that chaotic, turbulent-looking flow can arise in active matter where momentum is lost to a surrounding substrate rather than carried by a fluid, which is a different route from known active turbulence. The text does not show how far the result generalizes beyond the model studied, so its relevance to real biological or synthetic systems is uncertain.
- **Background needed**: - Active matter: systems whose units consume energy to move themselves, such as bacteria, cells, or self-propelled colloids.
- Active turbulence: chaotic, multiscale swirling motion driven by these self-propelled units, not by inertia.
- Low Reynolds number: a regime where viscous forces dominate, so flows are smooth and do not build up momentum the way large-scale fluid flows do.
- Polar alignment: neighbouring particles tend to point in the same direction, as in flocking.
- Chirality: an intrinsic handedness, here a tendency to rotate one way; the mixture contains particles rotating clockwise and counterclockwise.
- Substrate friction: momentum is dissipated into the surface the particles move on, rather than being shared through a fluid. · level: research-level

<details><summary>Original abstract</summary>

Active turbulence describes chaotic, multiscale flows generated by self-driven constituents despite negligible inertia. Its known realizations typically rely on hydrodynamic interactions, active stresses, or momentum-conserving fluids. Whether comparable turbulent dynamics can emerge in active matter, where momentum is dissipated to a substrate, remains unclear. We show that a binary mixture of oppositely rotating polar active particles provides a minimal model that displays a route to active turbulence without solvent-mediated momentum transport. The competition between polar alignment and intrinsic chirality produces a hierarchy of collective processes: coherent flocking generates density inhomogeneities, dynamic segregation creates interfaces between oppositely rotating populations, and interfacial shear nucleates vortices that continually interact and reorganize into a multiscale turbulent state. Distinct dynamical regimes ranging from coherent flocking through strong and weak turbulence to a weakly segregated homogeneous state arise from the competition between self-propulsion and chirality. Despite its persistent multiscale vortical motion, the turbulent state occurs at low Reynolds numbers, demonstrating a route to turbulence that is fundamentally different from inertial or hydrodynamic instabilities. Our results establish that chiral-active mixtures provide a simple setting in which polar order, density transport, and intrinsic rotation combine to generate active turbulence through dynamically evolving structures.

</details>

### [Coherent structures of purely elastic turbulence in pipe flow](https://arxiv.org/abs/2612.05864)
*Keaton J. Burns, Jeffrey S. Oishi, Calum S. Skene et al.* · `physics.flu-dyn` · arXiv:2612.05864v1 · relevance 0.09

- **In one sentence**: Using linear stability analysis and large-scale direct numerical simulations of a model polymer solution, this paper reports axisymmetric nonlinear traveling waves ("narwhals") as coherent structures in viscoelastic pipe flow at vanishingly small Reynolds number, including localized and three-dimensionally stable states in long pipes.</one_liner>
<parameter name="plain">The paper studies how a dilute polymer solution flowing through a pipe can behave chaotically even when the flow is very slow and smooth in the ordinary sense. The authors simulate this on a computer and find that the flow is organized into stable, repeating wave patterns they call "narwhals." They suggest these patterns could be seen in pipe experiments and may underlie the chaotic motion of this kind of flow.
- **Why it matters**: It offers a concrete candidate for the structure behind "purely elastic turbulence," a chaotic state driven by the stretchiness of the fluid rather than by inertia. The authors say the waves should be observable in experiments, which would allow the claim to be tested; the text does not show how widely the picture applies beyond this model and set of conditions.
- **Background needed**: - Reynolds number: a ratio comparing inertia to viscous friction; near zero means flow is dominated by friction, not by momentum.
- Viscoelastic fluid: a fluid that both flows like a liquid and stores stretch like a spring, due to long polymer molecules.
- Purely elastic turbulence: chaotic flow driven by the fluid's elasticity with no inertial instability involved.
- Linear stability analysis: a test of whether small disturbances to a flow grow or decay.
- Traveling wave / coherent structure: a stable, organized flow pattern that moves steadily along the pipe and keeps its shape.
- Shear thinning: a fluid that becomes less viscous when sheared harder.
- Direct numerical simulation: solving the governing equations on a computer without turbulence models. · level: research-level

<details><summary>Original abstract</summary>

We report coherent structures in viscoelastic pipe flow at vanishingly small Reynolds number. Using linear stability analysis and large-scale direct numerical simulations of a model polymer solution, we show that the flow organizes into axisymmetric nonlinear traveling waves known as "narwhals". These states emerge regardless of whether the laminar flow is linearly stable or subject to a weak, purely elastic center-mode instability promoted by shear thinning. In sufficiently long pipes, narwhals become localized and, in contrast to their planar counterparts, remain stable against fully three-dimensional perturbations. Our results indicate that these robust traveling waves should be directly observable in pipe-flow experiments using dilute polymer solutions. We hypothesize that purely elastic turbulence in a pipe is organized around such persistent coherent structures, with chaotic dynamics arising from their relative collective motion rather than from an instability of the individual structures.

</details>

## AI for chemistry and materials

### [Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.05888)
*Harveen Kaur, Edgar Olehnovics, Venkat Kapil et al.* · `cond-mat.mtrl-sci` · arXiv:2612.05888v1 · relevance 0.30

- **In one sentence**: The paper combines normalizing flows with fine-tuned machine learning interatomic potentials (MACE-MP0-b3 at the vdW-DF2 level) to estimate anharmonic lattice free energies of molecular crystals across the X23 benchmark in a single-shot manner, rather than with costly thermodynamic integration.
- **In plain words**: The question is which of several possible arrangements of the same molecules in a solid will be the most stable, which depends on energy and on entropy (how many ways the molecules can jiggle and sit). The authors used a fast machine-learning model to simulate how the crystal's atoms move at a finite temperature, then trained a flexible statistical model (a normalizing flow) on those samples to estimate the entropy part in one step. They report that the extra effects beyond the simple vibrating-spring picture (anharmonic corrections) average about 0.85 kJ/mol across the benchmark set, mostly from entropy.
- **Why it matters**: Small energy differences decide which crystal form of a drug or material is the stable one, so a cheaper way to include these corrections could matter for crystal structure prediction. The text reports that the corrections are of similar size to the energy gaps between competing polymorphs, but it does not show that the method changes predicted rankings in practice, so its real-world impact is still uncertain.
- **Background needed**: - Polymorphs: different crystal arrangements of the same molecule, with slightly different stabilities.
- Free energy: the combined energy-plus-entropy quantity that determines which phase is stable at a given temperature.
- Harmonic approximation: treating atomic vibrations as ideal springs; anharmonic corrections account for real, non-spring behavior.
- Machine learning interatomic potential: a learned model that predicts atomic forces and energies much faster than quantum calculations; "foundation" models are pretrained on broad data and then fine-tuned.
- Molecular dynamics (NVT): simulating atomic motion at fixed number of particles, volume and temperature.
- Thermodynamic integration: a standard but expensive route to free energy that requires many intermediate simulation steps.
- Normalizing flow: a neural network that learns a probability distribution and can give its entropy directly from samples.
- X23: a benchmark set of molecular crystals used to test free energy methods. · level: research-level
- Matched keywords: molecular

<details><summary>Original abstract</summary>

Predicting thermodynamic stability of molecular crystals requires accurate free energy calculations where both the energetic and entropic contributions are estimated from first-principles-derived anharmonic potential energy surfaces. Traditionally, thermodynamic integration-based approaches are used for free energy estimation, but the need for multiple intermediate states to achieve sufficient configurational overlap between consecutive states under free energy perturbation makes these approaches computationally expensive, even for simulations using (fine-tuned) foundation machine learning interatomic potentials. In this work, we apply normalizing flows in combination with fine-tuned machine learning interatomic potentials to estimate first-principles-quality anharmonic free energy in a computationally efficient single-shot manner. We use fine-tuned MACE-MP0-b3 foundation models at the vdW-DF2 level to sample potential energy surfaces via classical NVT simulations, thereby including anharmonic energetic contributions. Samples from molecular dynamics were then used to train normalizing-flow models to obtain anharmonic entropic contributions. Anharmonic lattice free energies calculated using this approach are compared with the harmonic approximation, which acts as a baseline reference here. Across X23, anharmonic lattice free-energy corrections have a mean absolute magnitude of 0.85 kJ/mol, exceed 1 kJ/mol for approximately 40% of the systems, and are predominantly associated with configurational entropic contributions (approximately 1.00 kJ/mol of mean absolute magnitude), rather than energetic contributions (approximately 0.27 kJ/mol). These corrections are comparable to the free-energy differences separating competing molecular crystal polymorphs, highlighting the importance of accounting for anharmonicity when predicting their relative thermodynamic stability.

</details>

### [SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials](https://arxiv.org/abs/2612.04770)
*Matthew Raffel, Alex Mote, Aaron Goyal et al.* · `cs.LG` · arXiv:2612.04770v1 · relevance 0.25

- **In one sentence**: SpeedForce is a neural network interatomic potential whose message-passing block projects features once per atom and accumulates messages in on-chip registers to cut global memory traffic, reporting up to 72.7x faster energy and force evaluation on datasets of defective bilayer graphene, formate decomposition, and zeolites.
- **In plain words**: This paper describes a faster way to run computer simulations of how atoms move and interact, which chemists and materials scientists use to study molecules and solids. The machine-learned model it builds is said to compute energies and forces up to 72.7 times faster than leading alternatives, with accuracy that is comparable or better on the three test datasets. The main speedup comes from reorganizing the calculation so it moves less data in and out of the GPU's main memory.
- **Why it matters**: Simulation speed limits how large and how long molecular dynamics runs can be, so a faster model that handles systems of over 400,000 atoms on one GPU could matter for materials and chemistry work. The text reports the speedups and accuracy on a single hardware platform and a few datasets; how well these gains hold across other systems or hardware is not shown here.
- **Background needed**: - Molecular dynamics (MD): simulating how atoms move over time by repeatedly computing the forces between them.
- Interatomic potential: a rule or model that gives the energy of a set of atoms and the forces on each one from their positions.
- Neural network interatomic potential (NNIP): an interatomic potential learned by a neural network from quantum-chemistry reference data, usually much cheaper than running quantum calculations directly.
- Message passing: a graph-network step where each atom gathers information from nearby atoms, typically along the bonds or neighbor pairs between them.
- GPU global memory vs. on-chip registers: global memory is the large, slower memory on a graphics chip; registers are tiny, very fast storage next to the compute units. Moving fewer intermediate results to global memory is a common speed strategy.
- Speedup and accuracy claims come from the authors' benchmarks on a single NVIDIA H100 GPU. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

We introduce SpeedForce, a highly efficient neural network interatomic potential (NNIP) for molecular dynamics that is up to $72.7\times$ faster at calculating energies and atomic forces than leading NNIPs, with comparable or better accuracy. Molecular dynamics is widely used in chemistry, materials science, and biophysics. Its repeated evaluation of energies and forces makes per-evaluation cost critical. In NNIPs, this cost is dominated by message passing, which often generates large intermediate per-edge tensors. Writing and rereading these tensors in global memory for aggregation can create a major memory bottleneck. SpeedForce addresses this bottleneck by reducing global memory traffic during message passing and differentiation. Its message-passing block performs dense feature projections once per atom, requiring only simple pairwise operations per message. Messages can then be accumulated directly in on-chip registers, avoiding intermediate message storage in global memory. On a single NVIDIA H100 GPU, SpeedForce achieves up to two orders of magnitude speedup and is able to handle a 412,776-atom system, $8.8\times$ the largest system supported by any baseline. With only 0.94M parameters, it matches or outperforms the best baselines in energy and force prediction across the evaluated Defective Bilayer Graphene, Formate Decomposition, and Zeolite datasets. Together, these improvements enable molecular dynamics simulations at previously impractical system sizes and timescales.

</details>

## Biochemistry

### [AlphaFold3 prediction of sweet protein binding to the human sweet taste receptor TAS1R2/TAS1R3](https://www.biorxiv.org/content/10.64898/2026.11.27.769765v1)
*Berg, J.; Zhang, T.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.27.769765 v1 · relevance 0.06

- **In one sentence**: A test of whether AlphaFold3 co-folding predictions can locate where sweet proteins (monellin, thaumatin, brazzein) bind the human TAS1R2/TAS1R3 sweet taste receptor, using 19 ligands (15 without reported sweet activity as controls) with three seeds each.
- **In plain words**: Sweet-tasting proteins bind to a receptor on the tongue, but no experimental structure of one of these proteins sitting on the receptor has been determined. The authors asked an AI structure-prediction tool, AlphaFold3, to model these pairings and checked whether the predicted binding spots looked consistent and matched earlier lab mutation studies. For monellin the predicted complexes were similar to each other and matched existing data, but for thaumatin and brazzein the predictions were no more consistent than those for non-sweet control molecules.
- **Why it matters**: It shows where AI structure prediction may be useful for taste-receptor design and where it currently is not, since the authors say only the monellin model may be close enough to guide experiments. The text does not establish how accurate the monellin model is beyond consistency with existing mutagenesis data.
- **Background needed**: - Sweet proteins are unusually large proteins that trigger sweetness at very low (nanomolar) concentrations.
- TAS1R2/TAS1R3 is the receptor pair on the tongue that detects sweetness; TAS1R1/TAS1R3 is the umami (savory) receptor.
- AlphaFold3 predicts the 3D shape of molecules and how they might fit together ("co-folding").
- Mutagenesis means altering specific amino acids and seeing how function changes; it is used to map binding sites.
- A "seed" is a random starting point for the prediction; running several seeds tests whether results are stable.
- Consistency across seeds is used here as a rough sign of reliability, not as proof of the real structure. · level: research-level

<details><summary>Original abstract</summary>

The extraction of meaningful information about functional macromolecular complexes from three-dimensional structure predictions represents a great opportunity and a challenge. Sweet proteins activate the human sweet taste receptor TAS1R2/TAS1R3 at nanomolar concentrations. No structure of a complex between a sweet protein and a receptor has been determined, and only limited information is available, from receptor and ligand mutagenesis. We asked whether co-folding prediction could locate the relevant interfaces, using AlphaFold3 to predict complexes of the full-length heterodimer with nineteen ligands at three independent seeds each, giving 285 models. Fifteen of the ligands have no reported sweet taste activity at this receptor and serve as controls. For the sweet protein monellin, the predicted complex structures were quite similar to one another, and the predicted interfaces were consistent with extant mutagenesis data. This consistency did not occur when TAS1R2 was replaced by TAS1R1, corresponding to the umami receptor. Two other sweet proteins, thaumatin and brazzein, did not yield consistent predicted structures and the characteristics of the family of predicted structures were not substantially different from those for the control proteins. Taken together, these results suggest that the predicted structures of the monellin-sweet receptor complex may be sufficiently close to reality to serve as the basis for further analysis and experimental design whereas the structures of the other complexes and the features that distinguish sweet from non-sweet proteins remain elusive through these methods.

</details>

### [Horizontal Filaments of Helicobacter pylori CTP Synthase](https://www.biorxiv.org/content/10.64898/2026.11.28.769840v1)
*Bao, X.; Xu, L.; Guo, C.-J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.28.769840 v1 · relevance 0.06

- **In one sentence**: Cryo-EM structures of Helicobacter pylori CTP synthase show horizontally oriented filaments stabilized by GAT-domain contacts, and compare its tetramer and filament states with human CTPS1 to suggest selective antibacterial targeting.
- **In plain words**: This paper looks at an enzyme from Helicobacter pylori, the bacterium that can cause stomach ulcers and stomach cancer. The enzyme, CTP synthase, makes a building block needed for DNA and RNA, and it can link together into long chains called filaments. The authors used cryo-EM, a method that images molecules frozen in ice, to see how the bacterial version packs together and how it differs from the human version.
- **Why it matters**: Bacterial enzymes that differ in shape from human ones could in principle be targeted by drugs that hit the bacterium without harming human cells. The paper proposes this as a structural starting point, but the text does not report any drug tests, so this remains a possibility rather than a demonstrated result.
- **Background needed**: - CTP synthase (CTPS) is an enzyme that makes CTP, one of the four basic building blocks of RNA and DNA.
- Many enzymes form higher-order assemblies; CTPS can stack into filaments, which may change how active it is.
- Helicobacter pylori is a stomach bacterium linked to ulcers and gastric cancer.
- Cryo-EM is an imaging technique that determines 3D molecular structures from flash-frozen samples.
- A tetramer is a complex of four identical protein subunits; GAT domain is one structural module of the enzyme.
- Structural differences between bacterial and human versions of a protein are often the basis for selective antibacterial drug design. · level: research-level

<details><summary>Original abstract</summary>

CTP synthase (CTPS) polymerizes into filaments across species, yet the structural diversity of this higher-order assembly during pathogen-host adaptation remains poorly understood. Here, cryo-EM structures of Helicobacter pylori CTPS (HpCTPS) from East Asian isolates reveal horizontally oriented filaments stabilized by GAT domain residues through disulfide and {pi}-{pi} interactions. Protruding residues His423 and Cys407 anchor the filament architecture, while regulatory substrate-binding modes mirror eukaryotic traits. In the CTP-bound state at suboptimal pH, HpCTPS tetramers adopt both diagonal and filament architectures, diverging from eukaryotic CTPS in lacking the non-canonical CTP site. Comparative analysis with human CTPS1 (hCTPS1) identifies a flexible GAT-domain "wing" suitable for selective targeting. These findings establish HpCTPS as an evolutionary intermediate that reconciles bacterial enzymatic efficiency with host-adaptive metabolic regulation, offering a structural framework for antibacterial drug design.

</details>

## Pharmacology and drug discovery

### [Human Tissue-Informed Physiologically Based Pharmacokinetic Models of Aztreonam and Avibactam: Development and Evaluation Against Systemic and Tissue Data](https://www.biorxiv.org/content/10.64898/2026.12.02.770863v1)
*Han, L.; Liu, Y.; Klem, J. F. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.02.770863 v1 · relevance 0.09

- **In one sentence**: Develops and tests whole-body physiologically based pharmacokinetic (PBPK) models of aztreonam and avibactam, calibrated to human tissue and body-fluid concentrations, with a local sensitivity analysis.
- **In plain words**: This paper is about computer models that predict how two antibiotic drugs, aztreonam and avibactam, spread through the human body and reach sites of infection. Human data on drug levels in tissues are scarce, so the authors built models from published studies, first checking them against blood levels and then adjusting them to fit the tissue and body-fluid measurements that were available. Most predictions landed within a factor of two of the measured values, though some tissues, such as bone, fat and liver, had too few data points to be reliable.
- **Why it matters**: Knowing how much antibiotic reaches the infected site matters for choosing doses against resistant bacteria, and this kind of model could help plan dosing for hard-to-reach tissues. Because the tissue data were used for fitting rather than as an independent test, the authors themselves label the tissue predictions as supportive or exploratory.
- **Background needed**: - Aztreonam-avibactam is a drug combination for infections caused by Gram-negative bacteria that produce metallo-beta-lactamase enzymes, which break down many antibiotics.
- Pharmacokinetics is the study of how a drug is absorbed, distributed, broken down and cleared by the body.
- A physiologically based pharmacokinetic (PBPK) model is a simulation that represents real organs and blood flow as linked compartments, using body and drug properties as inputs.
- Fold error measures how far a prediction is from a measurement; "within 2-fold" means the predicted value is between half and double the observed value.
- Calibration means adjusting model parameters so predictions match observed data; validation would mean testing against data not used in fitting.
- Fraction unbound is the share of drug in blood not attached to proteins, and the partition coefficient describes how a drug divides between tissue and blood.
- Sensitivity analysis checks which inputs most strongly change the model's outputs. · level: research-level

<details><summary>Original abstract</summary>

Background/Objectives: Aztreonam-avibactam (ATM-AVI) is used to treat infections caused by metallo-beta-lactamase-producing Gram-negative bacteria, but human data on its exposure at the site of infection are sparse, and no whole-body physiologically based pharmacokinetic (PBPK) model of the combination has been informed by human tissue data. This study aimed to develop human tissue-informed PBPK models of ATM and AVI and to evaluate them against systemic and tissue pharmacokinetic data. Methods: Published pharmacokinetic studies were identified by structured PubMed searches. Whole-body PBPK models were developed in PK-Sim. Plasma data (34 ATM and 45 AVI profiles) were divided into training and test datasets, and renal elimination parameters were fitted using only training profiles; tissue distribution parameters were then calibrated to human tissue and body-fluid data using prespecified matrix-to-model mappings, with all tissue observations used for calibration. Performance was assessed with fold-error metrics against a 2-fold acceptance criterion, and a local sensitivity analysis was performed. Results: Plasma concentrations were predicted with absolute average fold errors (AAFE) of 1.28 (ATM) and 1.23 (AVI), with 94.0% and 97.2% of predictions within 2-fold and similar performance in the training and test datasets. After calibration, 81.4% of 86 ATM observations from 16 tissue or body-fluid datasets were within 2-fold (AAFE 1.62); blister fluid, cerebrospinal fluid (CSF) and bronchial secretions were well described (AAFE 1.06-1.22), whereas sparse bone, fat and liver data showed wide scatter. For AVI, all 20 epithelial lining fluid (ELF) and CSF observations were within 1.5-fold (pooled AAFE 1.20). Exposure was most sensitive to fraction unbound, renal filtration capacity and the tissue-specific partition coefficients and, for the central nervous system outputs, to lipophilicity and blood-brain barrier permeability. Conclusions: The ATM and AVI PBPK models reproduced human systemic data within the prespecified 2-fold criterion and, after calibration, also described the available human tissue data. They therefore provide a basis for predicting site-specific exposure. Because tissue data were used for calibration rather than independent validation, predictions for tissues with few or no human observations should be regarded as supportive or exploratory.

</details>

## Computational and systems biology

### [A heart cell atlas reveals cell-type diversity enabling prediction of disease severity and drug response](https://www.biorxiv.org/content/10.64898/2026.12.01.770639v1)
*Park, J.; Jo, H.; Woo, T. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.01.770639 v1 · relevance 0.11

- **In one sentence**: The authors integrate many public single-cell and single-nucleus heart transcriptomic datasets into one large cross-disease human cardiac atlas, then use it for disease-severity prediction, gene regulatory network analysis, and computational drug repositioning targeting cardiac fibrosis.
- **In plain words**: Heart disease is a leading cause of death, but it is still unclear how the heart changes as diseases progress. The researchers pooled many existing studies that measured gene activity in individual heart cells from people with different cardiovascular diseases, creating one combined map of heart cell types. They report that this map can predict how severe a disease is and can be used to search for existing drugs that might counter scarring of heart tissue, with the strongest search results coming from combining several kinds of data.
- **Why it matters**: Most single-cell heart studies have been small and narrow, so a larger cross-disease resource could make comparisons between diseases more reliable. The drug-search approach may point toward anti-scarring treatments, though the text itself does not show that any predicted compound has been tested in patients or in new experiments.
- **Background needed**: - Single-cell / single-nucleus transcriptomics: measuring which genes are active in each individual cell (or nucleus), giving a cell-by-cell picture of tissue.
- Cell atlas: a reference map listing the cell types in a tissue and their molecular profiles.
- Cardiac fibrosis: excess stiff scar-like tissue that builds up in the heart after injury and disease.
- Gene regulatory network: a map of which genes control the activity of other genes.
- Computational drug repositioning: searching existing approved or known compounds for new uses by matching their effects to a disease's molecular signature, rather than discovering drugs from scratch.
- Multilayer integration: combining several types of data or analysis layers to make predictions.
- Source text is an abstract only; sample sizes, methods details, and validation results are not given here. · level: research-level

<details><summary>Original abstract</summary>

Cardiovascular diseases remain a leading cause of mortality worldwide, but the mechanisms underlying disease progression are incompletely understood. Although numerous public single-cell and single-nucleus transcriptomic datasets are available, most studies are limited by small sample sizes and insufficient disease diversity, making comprehensive cross-disease analyses challenging. Here, we constructed a large-scale integrated human cardiac single-cell atlas across diverse cardiovascular diseases to characterize disease-associated cardiac remodeling. The cell-type-resolved cardiac atlas provides not only high-performance predictive molecular signatures for disease severity but also gene regulatory networks underlying disease-associated cellular state transitions. Furthermore, using diverse gene signatures derived from the cardiac atlas, we performed computational drug repositioning focused on cardiac fibrosis, a common pathological process across cardiovascular diseases. Multilayer integration achieved the strongest drug prediction performance and consistently recovered known anti-fibrotic and cardioprotective compounds. This study provides mechanistic insights into cardiovascular disease progression and offers a foundation for the development of novel therapeutic strategies.

</details>

### [A Multiscale Agent-Based Model for Oocyte Selection during Ovarian Development](https://www.biorxiv.org/content/10.64898/2026.12.01.768535v1)
*Kumar, P.; Crauste, F.; Clement, F. et al.* · `systems biology` · bioRxiv doi:10.64898/2026.12.01.768535 v1 · relevance 0.10

- **In one sentence**: A 3D multiscale agent-based model that couples a minimal stochastic gene regulatory network for cell fate with germ-soma interactions in a germ cyst, to study oocyte selection and cytoplasmic transfer during ovarian development.
- **In plain words**: Female mammals are born with a fixed set of eggs, the ovarian reserve, and many of the germ cells that start out in clusters never become eggs. This paper builds a computer simulation of that selection process inside a cluster of cells, tracking each cell as it moves toward becoming either a selected egg or a cell that dies. The authors use it to test how the shape of the cluster and the sharing of cell contents between neighbours affect which cells are chosen.
- **Why it matters**: Understanding how the size of the ovarian reserve is set matters for reproductive biology and fertility research. The text does not report comparisons with experimental data beyond saying parameters were calibrated from biological specifications, so its predictive value is not yet shown here.
- **Background needed**: - Ovarian reserve: the finite pool of eggs (oocytes) a female is born with; it cannot be replenished.
- Germ cyst: a cluster of germ cells that stay connected by bridges during development, in which selection happens.
- Somatic cells: the supporting non-egg cells that surround and interact with germ cells.
- Agent-based model: a simulation in which each cell is an individual "agent" following rules, rather than a single average equation.
- Gene regulatory network: a set of genes that switch each other on or off; here a simple, randomness-including version determines cell fate.
- Stochastic: involving random variation, so outcomes differ between runs.
- Cytoplasmic transfer: passing cell contents from non-selected cells to selected ones, which changes the selected cell's volume. · level: research-level

<details><summary>Original abstract</summary>

Female mammals are born with a non-renewable pool of oocytes building the ovarian reserve. The reserve size ensues partly from a selection process occurring within multicellular germ cysts during ovarian development, and involving complex interactions between germ and somatic cells. We introduce a multiscale agent-based model for oocyte selection that embeds a minimal stochastic gene regulatory network for fate determination. The model accounts for the interactions between the germ cells and their neighbouring somatic cells within a spatially explicit 3D framework describing the structure of a germ cyst. We investigate how the germ cyst geometry affects the oocyte selection outcome and associated changes in germ cell volume resulting from cytoplasmic transfer from non-selected germ cells. The model parameters are calibrated from biological specifications. Altogether, the model generates 3D spatiotemporal distributions of germ-cell fate and monitors the stepwise commitment of germ cells into either selected oocytes or dying non-selected cells. Results provide insight into how only a selected subset of germ cells contributes to establishing the ovarian reserve.

</details>

## Neuroscience

### [Novelty Reveals Functionally Distinct Hippocampal Inhibitory Populations](https://www.biorxiv.org/content/10.64898/2026.11.27.769766v1)
*Molina, G.; Arriaga, M.; Han, E. B.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.27.769766 v1 · relevance 0.07

- **In one sentence**: Two-photon imaging of hippocampal PV+ interneurons in mice moving from a familiar to a novel virtual track finds that their novelty responses split into highly suppressed and less suppressed groups, with the highly suppressed cells already forming a correlated subnetwork in the familiar environment.
- **In plain words**: The brain has to learn new places while keeping old memories intact, and this study looks at a type of inhibitory brain cell in the hippocampus, a region involved in memory and navigation. When mice were moved from a familiar virtual track to a new one, these cells on average became less active, but the amount varied a lot from cell to cell. The researchers found two groups, and the cells that were strongly suppressed had already been firing together in the familiar setting.
- **Why it matters**: It suggests the brain may split a single inhibitory cell type into separate groups with different jobs during learning, with one group possibly easing the brakes on main neurons to allow new learning. This is a proposal from the authors' data, and how directly it explains plasticity versus stability is not shown in the text.
- **Background needed**: - Hippocampus: a brain region important for forming and recalling spatial memories.
- Pyramidal neurons: the main excitatory cells that carry most of the hippocampus's output.
- Interneurons: inhibitory cells that dampen activity in other neurons; parvalbumin-expressing (PV+) interneurons provide strong inhibition close to the cell body.
- Two-photon calcium imaging: a microscope method that tracks activity of many individual cells in living animals by their fluorescence.
- Place cells and track position: neurons that respond to where an animal is in its environment; the "track end" and "backward shifting" refer to how these tuning fields are positioned along the track.
- Plasticity vs. stability: the trade-off between changing to learn new information and keeping existing knowledge stable.
- Correlation: how similarly two cells' activity rises and falls over time. · level: research-level

<details><summary>Original abstract</summary>

Systems that integrate new information with existing knowledge must balance plasticity and stability. One solution may be segregated circuits specialized for either stability or plasticity. To probe circuit structure during learning, we imaged neuronal activity as mice moved from a familiar virtual environment to a new one, focusing on parvalbumin-expressing (PV+) interneurons, which provide powerful somatic inhibition. Average PV+ activity decreased on first exposure to the new environment, but modulation varied widely across cells. We split the population into "highly suppressed" and "less suppressed" cells. Strikingly, cells that would become highly suppressed were already strongly correlated with each other in the familiar environment, forming a shared subnetwork. Both classes were similarly distributed across hippocampal layers, suggesting they do not align with classic PV+ subclasses. Their coding properties differed: highly suppressed neurons were biased toward the track end in the familiar environment, whereas less suppressed neurons showed backward shifting, like some pyramidal neurons. Familiar environment properties predicted cell class and, in highly suppressed cells, the magnitude of suppression. These results reveal two functional PV+ networks, suggesting complementary roles in novelty where strong suppression of one may disinhibit pyramidal neurons to promote plasticity, while intact activity in the other may maintain stability.

</details>

### [ARC binding to synaptic proteins is dispensable for canonical plasticity but required for learning-induced plasticity and memory](https://www.biorxiv.org/content/10.64898/2026.11.30.770235v1)
*Salamian, A.; Pytys, A.; Puchalska, M. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.30.770235 v1 · relevance 0.07

- **In one sentence**: A knock-in mouse with a Pro217Phe mutation in ARC's peptide-binding pocket shows that disrupting ARC's protein interactions leaves basal synaptic transmission and classic LTP/LTD intact while impairing long-term contextual fear memory, learning-induced CA3-CA1 strengthening, and hippocampal metaplasticity.
- **In plain words**: Neurons use a protein called ARC to help store memories, and this study asked whether ARC's ability to physically bind partner proteins matters, or only how much ARC is present. The researchers engineered mice with a single amino acid change that blocks one of ARC's binding pockets. The mutant mice had more ARC protein but lost its interactions with key synaptic proteins, and they showed weaker long-term fear memory while learning, short-term memory, movement, and anxiety-like behavior looked normal.
- **Why it matters**: It suggests that ARC's job in memory depends on forming working protein complexes, not simply on how much ARC is made, and that learning-related plasticity can be separated from the standard lab measures of LTP and LTD. This may matter for understanding memory disorders where ARC is involved, but the text alone does not establish any clinical link.
- **Background needed**: - ARC (activity-regulated cytoskeleton-associated protein) is a gene product made quickly when neurons are active, and it helps adjust the strength of connections between neurons.
- Synaptic plasticity: changes in how strongly neurons connect; LTP (long-term potentiation) strengthens connections and LTD (long-term depression) weakens them. These are common lab models of learning.
- Binding pocket: a groove in a protein where another protein or peptide docks; mutating one residue (Pro217Phe) can block that docking.
- Partner proteins named here include glutamate receptor subunits, PSD-95 (a scaffold at synapses) and CaMKII alpha (a kinase important for memory).
- Knock-in mouse: a mouse genetically engineered to carry a specific DNA change at its normal gene location.
- Contextual fear memory: learning to associate a place with a mild shock, tested by freezing when returned to that place.
- Metaplasticity: changes in how easily synapses can be potentiated or depressed in the future, based on prior activity. · level: research-level

<details><summary>Original abstract</summary>

ABSTRACT Activity-regulated cytoskeleton-associated protein (ARC) is a key mediator of synaptic plasticity and memory formation. Structural studies have identified a peptide-binding pocket within the N-lobe of the ARC capsid-like domain that mediates interactions with multiple postsynaptic proteins, yet the physiological significance of this interaction interface remains unclear. Here, we used the CRISPR/Cas9 system to generate a knock-in mouse carrying a Pro217Phe substitution (ARCP217F) within the ARC peptide-binding pocket and examined its effects on synaptic function, circuit dynamics, and memory. The P217F mutation disrupted ARC interactions with glutamate receptor subunits, PSD-95, and CaMKII alpha in vivo, despite elevated ARC protein levels. Surprisingly, ARCP217F mice exhibited normal basal synaptic transmission, mGluR-dependent long-term depression, and high-frequency or theta-burst stimulation-induced long-term potentiation. In contrast, the mutation impaired long-term contextual fear memory while sparing learning, short-term memory, locomotor activity, and anxiety-like behavior. These behavioral deficits were accompanied by reduced training-induced hippocampal cFos expression, altered large-scale functional network organization, impaired learning-induced strengthening of CA3 to CA1 synapses, and disrupted hippocampal metaplasticity. Together, these findings identify the ARC peptide-binding pocket as a critical molecular interface linking neuronal activity to experience-dependent synaptic and circuit remodeling. Our results demonstrate that ARC-dependent memory mechanisms rely on the assembly of functional protein complexes rather than ARC abundance alone and reveal that learning-induced plasticity can be dissociated from canonical forms of hippocampal LTP and LTD.

</details>

## Genetics and genomics

### [Comparison of DNA methylation patterns across tissues from long and short read technologies in an emerging model species](https://www.biorxiv.org/content/10.64898/2026.12.02.770876v1)
*Hufton, J.; Husby, A.; Olsson, M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.02.770876 v1 · relevance 0.14

- **In one sentence**: This paper compares Illumina short-read bisulfite sequencing (whole-genome and reduced-representation) with PacBio long-read sequencing for DNA methylation profiling across individuals and two tissues in the sand lizard (Lacerta agilis), focusing on how CpG density and repeats affect coverage and methylation-expression links.
- **In plain words**: DNA methylation is a chemical mark on DNA that helps control which genes are switched on. This study asks which sequencing method best reads these marks in the sand lizard, a species that is becoming a research model, by testing short-read and long-read approaches on several animals and two tissue types. The authors report that how many chemical marks can be read depends strongly on the local DNA sequence, and that neither method gave complete coverage of the methylation map.
- **Why it matters**: Choosing a sequencing method shapes which parts of the genome can be studied for epigenetic regulation, which matters for work in non-traditional species. The text suggests short-read bisulfite sequencing is still cost-effective for large sample sizes, but the exact trade-offs depend on the genomic context described in the paper.
- **Background needed**: - DNA methylation: addition of a small chemical tag (a methyl group) to DNA, often at CpG sites (a C followed by a G), that can influence gene activity without changing the DNA sequence.
- Bisulfite sequencing: a chemical treatment that converts unmethylated C bases so that methylation can be detected when the DNA is read.
- Short-read vs long-read sequencing: short-read methods read DNA in small pieces (Illumina here); long-read methods (PacBio here) read much longer continuous stretches, which can span repetitive regions.
- CpG islands: stretches of DNA unusually rich in CpG sites, often near genes.
- Repetitive elements: repeated DNA sequences that can make reads ambiguous.
- Reduced-representation approach: sequencing only a subset of the genome, enriched for CpG-rich regions, to lower cost.
- Emerging model species: non-standard organisms studied to answer biological questions, but with fewer existing tools and reference resources. · level: research-level

<details><summary>Original abstract</summary>

DNA methylation is critical for regulating gene expression and maintaining genome stability in vertebrates. However, selecting the optimal sequencing strategy for profiling DNA methylation in emerging model species remains challenging. In this study, we compare Illumina short-read bisulfite sequencing (whole genome and reduced representation approaches) with PacBio long-read sequencing for generating high-resolution DNA methylation profiles across multiple individuals and two tissue types in an emerging model species, the sand lizard (Lacerta agilis). We evaluated how genomic features, such as CpG islands and repetitive elements, influence sequencing coverage and accuracy of methylation data. Our results demonstrate that CpG density strongly impact the ability to obtain methylation information, with the underlying genetic sequence contributing substantially to data completeness. We also find that the choice of sequencing technology indirectly impacts the extent to which methylation patterns can be associated with gene expression profiles. These findings underscore the importance of considering underlying genomic architecture in epigenetic studies and highlight that both short- and long-read technologies produce incomplete methylome coverage. While short-read bisulfite sequencing remains cost-effective for large sample sizes, our findings highlight that careful evaluation of genomic characteristics and technology-specific limitations is essential for accurate interpretations of genome-wide patterns.

</details>

### [AlphaGenome 2 predicts the direction, but rarely the presence, of allelic regulatory effects at neurodegenerative risk loci: a pre-specified evaluation](https://www.biorxiv.org/content/10.64898/2026.12.03.771044v1)
*Guix, F. X.* · `genomics` · bioRxiv doi:10.64898/2026.12.03.771044 v1 · relevance 0.10

- **In one sentence**: A pre-specified, staged evaluation of the AlphaGenome 2 sequence-to-function model at Parkinson's, Alzheimer's, PSP and dementia-with-Lewy-bodies GWAS loci, finding that its predicted direction of allelic effect is more reliable than its ability to rank all variants.
- **In plain words**: Genetic studies have linked many spots in the human genome to brain diseases, but it is hard to tell which of the many nearby DNA letters actually cause the effect. This paper tests an AI model that predicts how DNA changes affect gene switching, using analysis plans written down before the model was run. The main finding is that the model was weak at picking out risk variants overall, but was more useful for predicting which version of a variant turns a gene's activity up, especially for the strongest predictions.
- **Why it matters**: It is a careful check of a tool that many researchers may use to narrow down disease-causing variants, and it reports mostly negative or modest results, which helps set realistic expectations. The link to disease biology is still early; the text does not show that these predictions change any clinical or mechanistic conclusion.
- **Background needed**: - GWAS (genome-wide association study): scans many people to find DNA regions linked to a disease, but the linked region often contains many correlated variants.
- Fine-mapping / credible set: a shortlist of variants that could plausibly be the causal one.
- Variant: a single-letter difference in DNA between people.
- Sequence-to-function model: an AI model that takes DNA sequence and predicts regulatory activity such as how open chromatin is or how strongly a gene is switched on.
- MPRA (massively parallel reporter assay): a lab experiment that tests thousands of DNA variants at once by measuring their effect on a reporter gene's activity.
- Allele-skewed: a variant whose two versions give measurably different activity in an assay.
- Pre-specified: the analysis plan was fixed and recorded before results were seen, which guards against cherry-picking.
- Loci: specific chromosome regions; MAPT, SNCA and BIN1 are genes near disease-linked regions. · level: research-level

<details><summary>Original abstract</summary>

Sequence-to-function models are used to nominate causal variants at genome-wide association study (GWAS) loci, but their performance at neurodegenerative risk loci has not been tested against pre-specified criteria. From fine-mapped credible sets for Parkinson's disease, Alzheimer's disease and related dementias, and dementia with Lewy bodies, we evaluated AlphaGenome 2 in five stages, each with a plan frozen before querying the model. Credible-set variants were not predicted to be more disruptive than genome-wide matched null variants in cortical cell types (minimum q = 0.38), although the positive control, BIN1 rs6733839, was recovered in microglia. Conditioning the model on substantia nigra single-nucleus profiles nominated a dementia with Lewy bodies SNCA 5' signal in dopaminergic neurons (z = 5.39), but it did not survive a linkage-disequilibrium block null, read-depth matching or published allelic data. Against massively parallel reporter assays (MPRA) of Alzheimer's disease and progressive supranuclear palsy loci, predicted accessibility effects separated allele-skewed from null variants within loci (AUROC 0.59), but 95% of comparisons came from the MAPT locus; excluding that locus and the MHC, it was 0.54 (P = 0.13). The direction of strong predictions was more reliable. Top-quartile predictions matched the measured direction for 76% of skewed variants in HEK293T cells, and for 68% in a pre-specified replication in an independent MAPT MPRA in iPSC-derived neurons (P = 0.006). Two further HEK293 assays showed no signal. AlphaGenome 2 is more useful for predicting which allele raises regulatory activity at high-scoring variants than for ranking all variants in a risk locus.

</details>

## Cell and molecular biology

### [Cross-species axial trunk organoids reveal non-cell-autonomous regulation of developmental timing](https://www.biorxiv.org/content/10.64898/2026.11.30.770183v1)
*Chu, L.-F.; Ramesh, P. S.* · `developmental biology` · bioRxiv doi:10.64898/2026.11.30.770183 v1 · relevance 0.09

- **In one sentence**: Using a human MEOX1 reporter in a somitoid model, the authors map how FGF2 and WNT signaling set the timing of somite fate commitment, then build human-porcine chimeric trunk organoids showing that faster porcine neighbors accelerate the human somite program via NOTCH signaling, independently of the human segmentation clock.
- **In plain words**: The body's backbone forms in segments called somites, and each species builds them on its own schedule: pig embryos, for example, move through this stage about twice as fast as human ones. This paper grows small 3D clusters of stem cells that mimic early trunk development, in both human and pig versions. The authors found that cells in human clusters start committing to the somite fate sooner when they are grown next to faster pig cells, and that this effect depends on NOTCH, a cell-to-cell signaling pathway.
- **Why it matters**: It suggests that developmental timing can be set by neighboring cells, not only by a cell's own internal clock, which matters for understanding how species differ in body-plan formation. The text does not show how far these findings extend beyond these organoid models, so their relevance to whole embryos remains to be tested.
- **Background needed**: - Somitogenesis: the rhythmic splitting of embryonic tissue into repeating blocks (somites) that become vertebrae and muscle.
- Segmentation clock: an internal oscillating gene program (here HES7) that paces somite formation.
- Pluripotent stem cells (PSCs): cells that can become many cell types; used to grow organoids (3D self-organized tissue models).
- Somitoid / trunk-like structure (TLS): stem-cell-derived models of early trunk tissue.
- MEOX1 reporter: a fluorescent marker that lights up when cells adopt the somite fate, allowing real-time tracking.
- Developmental allochrony: differences in the speed of developmental timing between species.
- Chimeric organoid: an organoid made from cells of two species together.
- Signaling pathways: FGF2, WNT and NOTCH are molecular messages cells send to coordinate growth and fate. · level: research-level

<details><summary>Original abstract</summary>

Axial trunk development proceeds according to a species-specific temporal program. While several cell-autonomous regulators of this program have been described, it remains unclear whether non-cell- autonomous cues can also influence developmental timing. Pluripotent stem cell (PSC)-derived models of trunk development, including somitoids and trunk-like structures (TLSs), provide powerful systems for addressing this question, given their ability to self-organize, break symmetry, and commit to gastrulating cell fates. However, substantial variation in signaling requirements and differentiation strategies across existing models limits cross-species generalizability and obscures the conserved signaling logic underlying trunk development. To decode this logic, we used a human MEOX1 reporter to track somite fate commitment in real-time in a highly tractable somitoid model system. We identified opposing effects of FGF2 and WNT signaling on the spatiotemporal onset of somite fate commitment and defined a signaling balance that coordinates somite segmentation with axial elongation. This signaling logic reproducibly generated somitoids across seven independent human PSC lines and, following species- specific tuning of the same logic, enabled generation of the first porcine PSC-derived TLSs. Porcine organoids underwent symmetry breaking and trunk morphogenesis approximately twice as rapidly as their human counterparts, establishing a 3D in vitro platform that preserves developmental allochrony associated with somitogenesis. Leveraging this platform, we generated human-porcine chimeric trunk organoids and found that co-development with faster porcine neighbors significantly accelerated the onset of the human MEOX1+ somite program independently of the human HES7 segmentation clock timing. NOTCH signaling inhibition attenuated this acceleration, which was restored upon NOTCH over- activation in the surrounding porcine cells. Together, our work uncovers a previously unrecognized non- cell-autonomous mechanism regulating species-specific developmental timing and provides a cross- species platform for defining the conserved and species-adapted mechanisms governing early body axis formation.

</details>

### [Embryonic expression and developmental RNAi phenotypes of genes associated with juvenile hormone and ecdysone pathways in Tribolium castaneum](https://www.biorxiv.org/content/10.64898/2026.11.15.766745v1)
*de Alvarenga, A. d. S.; Gomes Neto, L. R.; Rodrigues, B. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.11.15.766745 v1 · relevance 0.09

- **In one sentence**: This study maps embryonic expression of the juvenile hormone genes Tc-jhamt and Tc-epox, the ecdysone receptor Tc-EcR, and the micropeptide gene mille-pattes (Tc-mlpt) in Tribolium castaneum, and reports parental and larval RNAi knockdown phenotypes for each.
- **In plain words**: Insects grow by shedding their skin, and hormones control when that happens. This paper looks at where several hormone-related genes are switched on in the developing embryo of the red flour beetle, and what happens when each gene is silenced. The authors found that silencing the micropeptide gene mille-pattes (Tc-mlpt) and the ecdysone receptor (Tc-EcR) strongly reduced hatching, and that larvae lacking Tc-mlpt or Tc-EcR often could not shed their old skin.
- **Why it matters**: The paper adds a spatial map of juvenile hormone gene activity at early embryonic stages, and links a small peptide gene to larval molting in beetles. The text does not say how these findings bear on pest control or other applications, so any such connection would be speculative.
- **Background needed**: - Juvenile hormone (JH) and ecdysteroids (such as ecdysone) are hormones that regulate molting and metamorphosis in insects.
- Tc-jhamt and Tc-epox are genes involved in making juvenile hormone; Tc-EcR encodes a receptor that responds to ecdysone.
- Mille-pattes (Tc-mlpt) is a gene that produces a very small signaling peptide ("micropeptide").
- Whole-mount in situ hybridization is a method for showing where a gene's RNA is active across an intact embryo.
- Parental RNAi: injecting the mother so that gene silencing reaches her offspring; larval RNAi silences genes in larvae directly.
- Holometabolous insects undergo complete metamorphosis (egg, larva, pupa, adult), as beetles do. · level: research-level

<details><summary>Original abstract</summary>

Juvenile hormone (JH) and ecdysteroids coordinate insect molting and metamorphosis, but the embryonic deployment of genes associated with these pathways remains incompletely characterized. We examined the JH biosynthetic genes Tc-jhamt and Tc-epox (CYP15A1), the ecdysone receptor gene Tc-EcR and the micropeptide gene mille-pattes (Tc-mlpt) in the red flour beetle Tribolium castaneum. Whole-mount in situ hybridization revealed a discrete Tc-epox domain in the differentiated blastoderm followed by bilateral domains in the early germ rudiment, paired Tc-jhamt domains in three consecutive trunk segments of the extended germ band, patterned Tc-mlpt expression and weak, broad Tc-EcR signal. After parental RNAi, mean hatching was 9.0% for Tc-mlpt and 26.0% for Tc-EcR, compared with 74.0% in water controls, whereas hatching after Tc-epox and Tc-jhamt RNAi (74.5% and 73.0%) was close to control values. Offspring of Tc-epox- and Tc-jhamt-injected females nevertheless included embryos with anterior or germ-band defects and unhatched larvae with malformed cuticles, and unhatched Tc-EcR offspring showed sparse or fragmented cuticle. After larval RNAi, mean mortality by day 18 was 98.8% for Tc-mlpt and 91.3% for Tc-EcR (controls, 8.8%), and affected larvae failed to shed the old cuticle. These results extend the spatial map of JH biosynthetic gene expression to early stages of a holometabolous embryo and identify a role for Tc-mlpt in larval ecdysis in beetles.

</details>

## Immunology and microbiology

### [A novel approach to identify aquatic pollutants that could select for antimicrobial resistance: compound prioritisation for environmental risk assessment research](https://www.biorxiv.org/content/10.64898/2026.12.03.771095v1)
*Rossiter, E. L.; Hayes, A.; Recker, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.03.771095 v1 · relevance 0.14

- **In one sentence**: A computational prioritisation framework that uses antibiotic-derived physicochemical properties and Gram-negative membrane permeability rules to screen 100 aquatic pollutants and flag 18 for experimental follow-up on antimicrobial activity and resistance selection.
- **In plain words**: Many chemicals from medicines, household products and farms end up in rivers and lakes, where bacteria are exposed to them, but scientists have data on only a small fraction of them. This paper proposes a way to sort these chemicals by how easily they could get into and build up inside the kind of bacteria that have a tough outer wall. Using this approach on 100 pollutants, the authors shortlisted 18 for further lab testing, mostly non-antibiotic drugs and their breakdown products.
- **Why it matters**: Chemicals in water could push bacteria toward antimicrobial resistance, a serious health concern, yet most of them have never been tested for this. A screening method that narrows the list to a manageable set could help direct future testing, though the text only proposes candidates and does not show that any of them actually select for resistance.
- **Background needed**: - Antimicrobial resistance (AMR): bacteria evolving to survive drugs meant to kill them.
- Gram-negative bacteria: a group with a second, outer membrane that acts as a selective barrier; many harmful species are in this group.
- Porins: small channels in that outer membrane through which small molecules can enter.
- Physicochemical properties: measurable traits of a molecule such as size, charge and how well it dissolves in fat versus water.
- Intracellular accumulation: a substance building up inside a cell.
- Co-selection: one exposure (such as a pollutant) keeping resistance genes alive alongside the drug resistance it is not directly causing.
- Environmental risk assessment: judging how harmful a chemical is to ecosystems and people.
- The paper is a screening proposal based on rules and properties; it reports candidates, not confirmed effects. · level: research-level

<details><summary>Original abstract</summary>

The rapid introduction of chemicals into the environment has exceeded the proposed planetary boundary for novel entities, meaning that pollution is occurring at a rate beyond our capacity to monitor and manage. Bacteria in aquatic environments encounter a plethora of chemicals, yet experimental data on their biological effects, including their potential to select for antimicrobial resistance (AMR), are limited. This prevents their comprehensive environmental risk assessment. We propose that insights from antibiotic physicochemical properties and Gram-negative bacterial membrane permeability can be used to identify and prioritise pollutants for future study. We used physicochemical properties associated with Gram-negative bacteria uptake and intracellular accumulation to evaluate a diverse set of 100 pollutants. Our goal was not to ascribe co-selective activity, but to identify pollutants with the potential for uptake and accumulation, and hence potential antimicrobial activity, to be prioritised for further study. We grouped pollutants into three prioritisation categories: 1) favourable for both porin-mediated uptake and intracellular accumulation, 2) favourable for porin-mediated uptake, and 3) accumulation potential. This framework highlighted 18 compounds, notably non-antibiotic drugs and metabolites, including: metformin, guanylurea, sitagliptin, amphetamine, gabapentin, ketamine, and sertraline, for further investigation for antimicrobial activity and potential AMR selection at environmentally relevant concentrations.

</details>

### [Superworm gut-mouthpart microbiomes and community differentiation in polyethylene enrichments](https://www.biorxiv.org/content/10.64898/2026.12.03.771070v1)
*Zaman, I.; Anisuzzaman, M.; Naser, I. B. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.03.771070 v1 · relevance 0.10

- **In one sentence**: Profiles gut, mouthpart, and polyethylene-associated bacterial communities from superworm (Zophobas atratus) larvae and ex vivo enrichment cultures, reporting diversity differences by anatomical site and compositional differences between plastic-attached and planktonic communities.
- **In plain words**: Some insect larvae can eat plastic, and their gut and mouth carry communities of microbes that may help with that. This study sampled the guts and mouthparts of superworm larvae under three feeding conditions, and also grew microbes from the larvae on polyethylene plastic in lab cultures. It found that the mouthparts usually hosted a more varied mix of bacteria than the gut, and that a few bacterial genera made up most of the overlap between the two sites.
- **Why it matters**: It suggests that where you sample an insect's microbes, and the conditions you grow them in, can change what you conclude about them, which matters for research on plastic-degrading insects. The text does not show whether these microbes actually break down plastic, so any link to waste treatment is still speculative.
- **Background needed**: - Superworms (Zophobas atratus) are beetle larvae that can feed on polyethylene plastic.
- Microbiome: the community of bacteria living in or on an organism or surface.
- Shannon diversity: a measure combining how many kinds of bacteria are present and how evenly they are spread.
- Relative abundance: the share of all sampled bacteria belonging to a given group.
- Genus: a grouping of closely related bacteria (e.g., Lactococcus, Enterococcus, Pediococcus, which are common lactic acid bacteria).
- Bray-Curtis dissimilarity: a 0-to-1 score of how different two communities are, where higher means more different.
- LLDPE (linear low-density polyethylene): a common plastic used in films and bags.
- Enrichment culture: a lab culture grown from a sample under chosen conditions to favor certain microbes.
- Limits: the larval experiment used 18 matched pools, and the culture experiment came from only three source pools, so generality is uncertain. · level: intermediate

<details><summary>Original abstract</summary>

Plastic-feeding insect larvae harbor microbial communities across distinct anatomical sites, while cultures derived from these insects provide an additional setting for examining bacterial communities associated with plastic surfaces and the surrounding medium. However, the extent and nature of compositional differences across these environments remain incompletely characterized. We profiled matched gut and mouthpart microbiomes of superworm (Zophobas atratus) larvae maintained under three feeding conditions and, independently, planktonic and linear low-density polyethylene (LLDPE)-associated communities from ex vivo enrichment cultures. The larval experiment yielded 36 microbiome profiles from 18 matched pools. Mouthpart communities exhibited higher effective Shannon diversity than paired gut communities in nearly all matched larval pools. Three genera, Lactococcus, Enterococcus, and Pediococcus, accounted for 62.9-88.6% of the shared gut-mouthpart relative-abundance mass across feeding conditions. In a separate experiment, six 37-day enrichment cultures derived from three matched larval source pools yielded 12 planktonic and LLDPE-associated endpoint profiles. All six cultures showed planktonic-LLDPE compositional differences (Bray-Curtis, 0.290-0.482), with greater directional agreement among gut-origin cultures, although generality remains uncertain with three source pools. Together, these findings show that a few dominant bacterial genera can account for much of the apparent similarity between gut and mouthpart microbiomes, while bacterial communities recovered from polyethylene surfaces can differ from those in the surrounding culture medium. These observations highlight the importance of sampling location and experimental context when studying insect-associated microbiomes.

</details>

## Cancer biology

### [Znf683 links innate-like T cell differentiation to immune surveillance against liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.03.770939v1)
*Zhao, C.; Huang, H.-Y.; Zheng, X.-N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.03.770939 v1 · relevance 0.08

- **In one sentence**: Single-cell and TCR sequencing of colorectal liver metastases plus mouse lineage tracing show that tumor-infiltrating innate-like T cells lose Znf683 (Hobit) and dedifferentiate toward a naive-like state, and that IL-7/IL-15 treatment restores Znf683 and ILTC differentiation to restrict liver metastasis.
- **In plain words**: Some immune cells in the body act as a fast-response layer, somewhat like first responders, rather than waiting for a specific threat. This study looked at these cells inside liver tumors that had spread from colon cancer, in both patient samples and mice. The authors found that these cells tend to lose a key regulating protein, Znf683, and revert to a more immature state, and that giving the immune signaling molecules IL-7 and IL-15 brings back that protein and helps the cells mature and limit the spread.
- **Why it matters**: It suggests a possible new angle for cancer immunotherapy: rather than only reviving exhausted conventional T cells, restoring a specific regulator in innate-like T cells might help control metastasis. The text reports mouse experiments and patient data but does not show clinical outcomes, so whether this translates to patients is unknown.
- **Background needed**: - T cells are immune cells that recognize and kill threats; conventional T cells are the best-studied type.
- Innate-like T cells (ILTCs) are a specialized group that responds quickly, bridging the fast innate immune system and the targeted adaptive one.
- T cell "exhaustion" is a state in which cells stop working well under chronic stimulation, such as in tumors.
- Transcription factors are proteins that switch sets of genes on or off; Znf683 (Hobit) is one such factor important for ILTCs in the liver.
- Single-cell RNA-seq measures gene activity in individual cells; TCR-seq tracks the unique receptor sequences of T cell clones.
- Chromatin accessibility and enhancers describe how tightly DNA is packed and which regulatory regions are open for gene control.
- IL-7 and IL-15 are signaling proteins (cytokines) that support T cell survival and development.
- Liver metastasis means cancer that has spread from its original site to the liver. · level: research-level

<details><summary>Original abstract</summary>

Innate-like T cells (ILTCs) are specialized T cell subsets that bridge innate and adaptive immunity, yet their therapeutic potential in cancer immunotherapy remains largely unexplored compared with conventional T cells. By integrating single-cell RNA-seq and TCR-seq data from liver metastases (LvMet) of patients with colorectal cancer, we show that tumor-infiltrating ILTCs deviate from the classical exhaustion paradigm of conventional T cells: rather than becoming exhausted, they adopt a naive-like phenotype. Differential gene expression analysis, combined with fluorescent lineage tracing in a mouse model of LvMet, identified Znf683 (Hobit), a zinc-finger transcription factor essential for liver ILTC differentiation, whose downregulation is associated with ILTC dedifferentiation in the metastatic microenvironment. Mechanistically, Znf683 remodels the enhancer landscape and restricts chromatin accessibility at naive-associated loci, thereby enforcing ILTC differentiation and tissue residency. We further show that in vivo administration of IL-7 and IL-15 markedly restores Znf683 expression in LvMet-infiltrating ILTCs, whereas genetic ablation of Znf683 largely abolishes the ability of IL-7/IL-15 to promote ILTC differentiation. Collectively, our findings identify Znf683 downregulation as a central defect in tumor-infiltrating ILTCs and demonstrate that restoring Znf683 through IL-7/IL-15 therapy couples ILTC differentiation with immune surveillance to restrict LvMet.

</details>

### [ACTIVE SUPER-ENHANCERS RELATED GENES PROFILING FOR THE IDENTIFICATION OF KEY ACTORS OF OSTEOSARCOMA METASTATIC DISSEMINATION](https://www.biorxiv.org/content/10.64898/2026.11.25.769090v1)
*Lavaud, M.; Tesfaye, R. A.; Charrier, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.25.769090 v1 · relevance 0.06

- **In one sentence**: ChIP-seq profiling of the active enhancer mark H3K27ac in osteosarcoma samples groups tumours into two clusters that track metastatic capacity, and combined knockdown of three super-enhancer-associated genes is reported to impair metastatic behaviour in vitro.
- **In plain words**: This study looks at osteosarcoma, a bone cancer, and asks why some tumours spread to other parts of the body while others do not. The researchers mapped "switched-on" regulatory regions of the genome in several tumour samples and found that these patterns split the samples into two groups matching how metastatic they were. Three genes linked to those regions were picked out, and turning all three down together, but not any one alone, reduced the cancer cells' ability to spread in laboratory tests.</plain>
<parameter name="why">Spreading (metastasis) is the main reason osteosarcoma is dangerous, so candidate targets that control it could matter for treatment. The text presents these three genes as possible therapeutic targets, but this is an early, laboratory-only finding, and the text gives no evidence yet that targeting them would work in patients.</plain>
<parameter name="background">Background needed:
- Genome regulation: DNA is packed in chromatin; marks such as H3K27ac show which regulatory regions (enhancers) are active.
- Enhancers and super-enhancers: clusters of very active enhancers that drive strong expression of nearby genes, and that can help set a cell's identity and behaviour.
- ChIP-seq: a method that finds where a given chemical mark sits along the genome; RNA-seq measures which genes are switched on and how strongly.
- Topologically associated domains (TADs): neighbourhoods of the genome within which enhancers usually act on genes.
- Metastasis: spread of cancer from its original site to other organs.
- Knockdown: reducing a gene's activity experimentally to test its role.
- Osteosarcoma: the most common primary malignant bone tumour.
- Limits: the abstract gives no sample numbers, statistics, or names of the three genes.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We performed chromatin-immunoprecipitation coupled with sequencing (ChIP-Seq) against H3K27ac, a hallmark of active enhancers, on different osteosarcoma samples. Analysis of these generated datasets highlights distinct profiles of active super-enhancers (SEs), separating the osteosarcoma samples into two groups. This clustering of samples coincides with their metastatic capacities. Through RNA-Sequencing (RNA-Seq) data sets, we identified overexpressed target genes of active SEs, enclosed in their domains of action (Topologically Associated Domains), in metastatic samples. With the support of the literature, we highlight three genes that may play a crucial role in osteosarcoma metastatic evolution. Individual down expressions of these genes do not impair metastatic capacities of osteosarcoma cell lines in vitro, as opposed to the inhibition of the three identified genes simultaneously. Thus, through the study of the epigenome of various osteosarcoma samples, we highlighted that active SEs related genes can dictate tumour cells behaviour like their metastatic capacities. This is consistent with the observations of our peers demonstrating a crucial function of SEs in influencing cells fate, whether physiological or pathological. With this strategy, we dust off new robust therapeutic targets to fight against osteosarcoma, the most frequent malignant primary bone tumour.

</details>

## Ecology and evolution

### [Life History Links Patterns of Biodiversity across Traits, Space and Time](https://www.biorxiv.org/content/10.64898/2026.12.02.770812v1)
*Max, D.; Lutz, J. A.; Koning, E. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.02.770812 v1 · relevance 0.10

- **In one sentence**: A theoretical framework linking life-history trade-offs, competition, trait evolution and dispersal to predict scaling of taxonomic diversity, population density and phylogenetic diversity, tested against simulations and some empirical data, with a formal connection to the Kardar-Parisi-Zhang equation.
- **In plain words**: The paper asks why large-scale patterns of life on Earth, such as how many species there are, how many individuals live in an area, and how related the species are, tend to follow similar patterns across many groups and places. The authors build a mathematical model that combines how organisms allocate their lives to growth and reproduction, how species compete, how traits change over evolutionary time, and how organisms spread across space. They derive predictions for how these quantities scale and how they relate to one another, then check them against computer simulations and, where data exist, against real records.
- **Why it matters**: Finding simple, predictive rules for biodiversity patterns would matter for ecology and conservation, but the text only offers candidate predictions that are tested in limited ways, so their broader validity is not yet established. The link to the Kardar-Parisi-Zhang equation, a model from physics for growing rough surfaces, suggests the approach may borrow general principles from statistical physics, though how far that connection extends is something the text does not fully show.
- **Background needed**: - Taxonomic diversity: the number of distinct species or groups in an area.
- Phylogenetic diversity: how evolutionarily distant the species are from one another, based on their family tree.
- Scaling: how a quantity changes as the size of the area, time span or number of individuals changes; often follows a power law.
- Life-history theory: how organisms trade off growth, survival and reproduction over their lives.
- Competition: species drawing on the same limited resources, which can limit how many coexist.
- Speciation: the splitting of one lineage into two new species.
- Dispersal: movement of organisms, or their offspring, into new places.
- Kardar-Parisi-Zhang (KPZ) equation: a physics model describing how a growing interface or surface becomes rough in a predictable, universal way.
- Universality: the idea that very different systems can share the same mathematical behaviour near a critical point. · level: research-level

<details><summary>Original abstract</summary>

Large-scale patterns of biodiversity, evolutionary history, and life history traits exhibit strikingly consistent behavior across scales, taxa and spatial location. But identifying robust, predictive theory to gain insight into these patterns has been scuppered by the complexity of ecological systems, both in terms of interactions among species, and how these interactions change over time. Here, we combine life history theory, competition, trait evolution, and spatial dispersal to shed light on this topic. Our framework is related to the Kardar-Parisi-Zhang equation, a model for surface growth that has formed the basis for a deep understanding of universality in non-equilibrium physics. This approach yields candidate predictions, in the limit of rare speciation and dispersal, for the scaling behavior of taxonomic diversity, population densities, and phylogenetic diversity, as well as linkages between all three of these dimensions of biodiversity. We test these predictions against simulation and against empirical patterns where data exist.

</details>

### [Could allometric constraints on fertility explain the Great Silence?](https://www.biorxiv.org/content/10.64898/2026.11.26.769409v1)
*Bauch, C. T.* · `ecology` · bioRxiv doi:10.64898/2026.11.26.769409 v1 · relevance 0.10

- **In one sentence**: A speculative theoretical paper proposing that a power-law relationship between energy use and fertility, extended from small mammals to modern countries, could constrain the growth of extraterrestrial civilizations and bear on human fertility decline.
- **In plain words**: The paper asks whether a basic scaling rule in biology could explain why we have detected no signs of advanced alien technology, the so-called "Great Silence." The authors take earlier findings that fertility falls as energy use rises, following a power law, from the smallest mammals up to modern countries, and extend that pattern to hypothetical civilizations. They then use a population model to estimate how long lifespans would need to be for such populations to reach the energy-harnessing levels of Type 1 or Type 2 on the Kardashev scale.
- **Why it matters**: It links an astrobiology question with the human fertility crisis under one framework, which is an unusual idea worth knowing about. The text is a hypothesis built on extrapolation, though, and the summary does not show that the power law is a true biological constraint, so its conclusions should be treated as exploratory.
- **Background needed**: - Allometry: the study of how biological traits (such as metabolic rate, lifespan, or body size) scale predictably with body size or energy use, usually following power laws (y proportional to x raised to some exponent).
- Kardashev scale: a classification of civilizations by energy use. Type 1 harnesses the power of a whole planet; Type 2 harnesses the power of a star.
- Technosignature: a detectable sign of technology, such as strong radio signals or large energy-harvesting structures.
- Great Silence: the puzzle that, despite a vast and old universe, no signs of extraterrestrial intelligence have been found.
- Power law: a relationship where one quantity changes as a fixed power of another, so doubling one does not simply double the other.
- Population dynamics model: a mathematical model of how a population's births, deaths, and growth change over time. · level: research-level

<details><summary>Original abstract</summary>

Despite decades of search in a vast and ancient universe, we have not detected any signs of extraterrestrial intelligence. On the Kardashev scale, a Type 1 civilization can harness the power of a planet, whereas a (more easily detected) Type 2 civilization can harness the power of a star. We hypothesize that allometric theory--the study of scaling properties that relate organism traits--may help explain part of this Great Silence: the absence of high-power technosignatures. We extrapolate from previous findings showing how fertility plummets with rising metabolic and extra-metabolic power consumption according to a power law, from the smallest mammals to modern countries. We also develop a population dynamic model to explore scenarios. If this power law reflects an allometric constraint, it offers not only an empirically grounded way to explore potential extraterrestrial population dynamics, but also to assess implications for humanity's fertility crisis and the likelihood that humans could reach Type 1. The models suggest that Earth-like extraterrestrials would require lifespans of 7,500 Earth years (best case) to infinite (worst case) to reach Type 2. Humans would need lifespans of 200 years (best case) to infinite (worst case) to reach Type 1. We also discuss how allometric scaling might be combined with direct planetary observations to bound the organismal traits of life on exoplanets. Relevance to earthly concerns is often rightly invoked as a rationale for doing space science. Allometric theory may provide a common framework for thinking about SETI, astrobiology, and Earthly concerns like the fertility crisis.

</details>

## Plant biology

### [HSFA1-mediated polyprenol accumulation affects thylakoid membrane organization and plant tolerance to prolonged heat stress](https://www.biorxiv.org/content/10.64898/2026.12.02.770810v1)
*Buszewicz, D.; Mazur, R.; Weremczuk, A. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.02.770810 v1 · relevance 0.12

- **In one sentence**: In Arabidopsis, heat stress raises expression of the CPT7 gene and polyprenol levels via HSFA1 transcription factors, and polyprenols help shape thylakoid membranes and photosynthetic performance during prolonged moderate heat.
- **In plain words**: Plants exposed to prolonged moderately high temperatures face damage to their chloroplasts, the structures that capture light for photosynthesis. This study reports that the model plant Arabidopsis responds to heat by making more of a family of fatty, membrane-associated compounds called polyprenols, and that this response helps the plant cope with long heat exposure. The authors also found that polyprenols are among the major components of the internal membranes of chloroplasts under heat, and that changing their levels alters the chloroplast structures and photosynthesis.
- **Why it matters**: Heat is a growing threat to crops, and this work links a specific lipid pathway to how chloroplast membranes hold together under heat. The text does not show how far these findings extend beyond Arabidopsis or to crop plants, so any practical application remains unclear.
- **Background needed**: - Chloroplasts: organelles in plant cells that carry out photosynthesis.
- Thylakoid membranes: stacked internal membranes inside chloroplasts where light-capturing protein complexes sit.
- Polyprenols: long chain lipid-like molecules made by plants; here they are produced by the enzyme CPT7.
- Heat Shock Transcription Factors (HSFA1): proteins that switch genes on in response to heat; they are considered master regulators of the heat response.
- Plastoglobules: small lipid droplets within chloroplasts.
- Thermotolerance: a plant's ability to survive high temperature.
- Arabidopsis: a small flowering plant widely used as a laboratory model. · level: research-level

<details><summary>Original abstract</summary>

Polyprenols are ubiquitous isoprenoid compounds that accumulate in large quantities in plant photosynthetic tissues. In Arabidopsis, the polyprenols Pren-9, -10 and -11 - which are synthesized exclusively by cis-prenyltransferase 7 (CPT7) - are localized in plastidial membranes and affect the photosynthetic performance of chloroplasts. We find that Arabidopsis responds to high temperatures by upregulating the expression of CPT7 and increasing accumulation of its products, and that these responses are important for plant adaptation to prolonged exposure to moderately high temperatures. Heat-induced changes in polyprenol biosynthesis are mediated by Heat Shock Transcription Factors of the HSFA1 family, the master regulators of heat stress response. We also show that in heat stress plastidial polyprenols are among the major constituents of thylakoid membranes. Disturbances in polyprenol levels modulate chloroplast response to high temperature, visible as changes in the size and number of plastoglobules, altered organization of photosynthetic complexes, disturbed thylakoid membrane fluidity, and photosynthetic performance. This report comprehensively describes a novel mechanism by which polyprenols affect plant physiology and contribute to thermotolerance diversity.

</details>

### [MYB87 regulates cell wall remodeling and imparts immunity against Ralstonia solanacearum in an oligosaccharide-dependent manner](https://www.biorxiv.org/content/10.64898/2026.12.02.770963v1)
*Dewangan, B. P.; Das, S.; Kumar, R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.02.770963 v1 · relevance 0.10

- **In one sentence**: MYB87, a previously uncharacterised transcription factor induced by cell wall-derived oligosaccharides, is shown to regulate lignin, ROS and defence genes in Arabidopsis-type plant roots and to contribute to resistance against the vascular wilt bacterium Ralstonia solanacearum.
- **In plain words**: Plant cell walls break down into small sugar fragments when a plant is damaged or attacked, and these fragments act as alarm signals. This study looks at a gene-switching protein, MYB87, that these sugar fragments turn on. The authors found that MYB87 helps plants strengthen their cell walls and make defence chemicals, and that plants with more MYB87 resisted a bacterial wilt disease better than plants lacking it.
- **Why it matters**: It links a known damage signal (cell wall sugar fragments) to a specific gene regulator and to disease resistance, which may help explain how plants respond to infection. The text does not show whether these findings would carry over to crop plants, so that remains open.
- **Background needed**: - Cell walls are the rigid outer layers of plant cells, made mainly of polysaccharides (long sugar chains).
- Oligosaccharides are short chains of sugars; here, xylooligosaccharides come from the xylose-based part of the wall.
- Damage-associated molecular patterns (DAMPs) are signals released by a plant's own damaged tissue that trigger defence.
- Transcription factors are proteins that switch genes on or off; MYB is a large family of them.
- Lignin is a tough compound that stiffens cell walls; reactive oxygen species (ROS) are reactive molecules involved in defence.
- Ralstonia solanacearum is a soil bacterium that causes bacterial wilt by colonising the plant's water-conducting vessels.
- Overexpression means boosting a gene's activity; a mutant lacks the gene's function. · level: research-level

<details><summary>Original abstract</summary>

Cell wall-derived oligosaccharides (OS) act as damage-associated molecular patterns (DAMPs) that trigger transcriptional reprogramming of cell wall- and defence-related responses. However, the transcriptional regulators linking OS signalling to these processes remain poorly characterised. Here, we investigated the previously uncharacterised OS-inducible transcription factor MYB87 and established its role in cell wall remodelling and immunity. Xylooligosaccharides (XOS) with varying degrees of polymerisation activated the MYB87 promoter and induced MYB87 expression. MYB87 was preferentially expressed in vascular tissues, particularly the xylem, and in developing lateral root primordia. MYB87 localised to the nucleus, and modulation of its activity influenced root and root hair development. Transcriptomic analyses of MYB87-overexpressing and myb87 plants indicated that MYB87 regulates genes involved in lignin polymerisation, reactive oxygen species (ROS) metabolism, and immunity. Transactivation, molecular docking, and electrophoretic mobility shift assays demonstrated that MYB87 directly regulates cell wall- and defence-associated genes. Consistent with these molecular changes, MYB87 overexpression enhanced ROS accumulation, lignification, and resistance to the vascular pathogen R. solanacearum, whereas myb87 mutants showed reduced ROS accumulation and lignification and increased susceptibility. In addition, during infection, matrix polysaccharide integrity was better maintained in MYB87-overexpressing lines than in myb87 mutants as revealed by immunolabeling with glycan specific antibodies. Elicitors derived from plants with altered MYB87 expression, both before and after infection, dynamically modulated MYB87 promoter activity. Overall, our findings identify oligosaccharide-dependent regulation of MYB87 and its downstream targets as a mechanism that maintains cell wall integrity, modulates ROS metabolism, and potentially regulates plant immunity.

</details>

## Bioengineering and synthetic biology

### [Compact synthetic promoters enable autonomous stress-sensing gene therapy circuits](https://www.biorxiv.org/content/10.64898/2026.12.01.769473v1)
*Guo, L. Y.; Situ, Y.; Wen, R. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.01.769473 v1 · relevance 0.14

- **In one sentence**: The paper engineers compact synthetic versions of the ER-stress-responsive CHOP promoter (synCHOP) to drive injury-inducible transgene expression in gene therapy, tested in two mouse models of traumatic optic neuropathy and extended to stress-inducible CRISPR activation.
- **In plain words**: Many gene therapies keep producing their therapeutic gene at a fixed level all the time, whether or not the tissue is under strain. This study builds a gene switch that stays quiet in healthy cells and turns on when cells experience stress from the unfolded protein response, a cell's internal alarm system. In mice with optic nerve injury, the engineered switch drove a protective gene, and the authors report it kept working for at least three months.
- **Why it matters**: Making a therapy switch on only when the tissue is injured could reduce unnecessary gene expression and better match dose to need. The text reports results in mouse models only, so its relevance to human disease is untested here, though the authors suggest it could apply to disorders linked to disrupted stress signaling.
- **Background needed**: - Gene therapy: delivering DNA into cells so they make a therapeutic protein.
- Promoter: a short DNA stretch that controls how strongly a gene is switched on.
- Constitutive expression: a gene that is always on at a steady level.
- Unfolded protein response (UPR): a cellular stress pathway triggered when proteins misfold in the endoplasmic reticulum (a cell compartment that folds proteins).
- CHOP: a stress-responsive gene whose promoter is used here as the sensor.
- Truncation and upstream open reading frame (uORF): shortening a DNA sequence, and removing a small inhibitory coding region that sits before the main gene.
- CRISPR activation: using a gene-editing system without cutting DNA to turn genes on.
- Traumatic optic neuropathy: nerve damage to the optic nerve, often from injury, leading to vision loss. · level: research-level

<details><summary>Original abstract</summary>

Conventional gene therapies rely on constitutive transgene expression, limiting their ability to adapt to dynamic disease states. Here, we develop a sense-and-respond gene therapy platform that harnesses the unfolded protein response (UPR) to couple therapeutic gene expression to endogenous cellular stress. Using the ER stress-responsive CHOP promoter, we achieve relatively quiescent basal expression but robust injury-induced transgene expression in vivo. Rational promoter engineering through systematic truncation, amplification of stress-responsive elements, and removal of an inhibitory upstream open reading frame yields compact synthetic CHOP promoters (synCHOP) with enhanced injury-inducible activity. SynCHOP-driven neuroprotection is demonstrated in two mouse models of traumatic optic neuropathy, with the 355-bp synCHOP-E1 variant sustaining therapeutic efficacy for at least three months following optic nerve crush. We extend this platform to stress-inducible CRISPR activation using hyperdCas12a. Together, these findings establish a modular framework for autonomous, disease-responsive gene therapies with potential applicability across disorders associated with UPR dysregulation.

</details>

### [Genome editing efficiency in Spatula MVD-vitrified vs. fresh mouse zygotes: comparing microinjection and electroporation delivery](https://www.biorxiv.org/content/10.64898/2026.12.02.769680v1)
*Schlapp, G.; Meikle, M. N.; Porfido, J. L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.02.769680 v1 · relevance 0.07

- **In one sentence**: A factorial comparison of microinjection versus electroporation for delivering CRISPR/Cas9 into fresh or Spatula MVD-vitrified-warmed mouse zygotes, measuring survival, cleavage, pregnancy, birth, and knock-in founder rates for a Syce1 point mutation.
- **In plain words**: Researchers making genetically modified mice often need to insert gene-editing tools into fertilized mouse eggs (zygotes), either by injecting them with a fine needle or by giving them a brief electric pulse. This study tested both methods on fresh eggs and on eggs that had been frozen by vitrification (ultra-fast freezing without ice) and then thawed, to see which combination best produced the intended edit. Survival was lower after injection than after electroporation, and fresh injected eggs produced far fewer mice carrying the intended edit than the other three groups.
- **Why it matters**: The paper gives practical guidance for animal research facilities: frozen banked eggs can be used without repeated hormone-driven egg collection, and electroporation may be a simpler route. The text reports these comparisons within one gene and one lab setup, so how far they generalize to other genes or facilities is unclear.
- **Background needed**: - Zygote: a fertilized egg, the earliest stage of an embryo, used as the starting material for making transgenic mice.
- CRISPR/Cas9: a molecular tool that cuts DNA at a chosen site so that a desired change can be introduced.
- Knock-in: insertion of a specific new DNA sequence; here the goal is a single-letter (point) mutation in the Syce1 gene.
- Microinjection: delivering material into a cell with a very fine glass needle under a microscope.
- Electroporation: using brief electric pulses to temporarily open cell membranes so molecules can enter.
- Vitrification: freezing cells so quickly that ice crystals do not form; "warmed" means thawed again before use.
- Superovulation: hormone treatment that makes female mice release many eggs at once, which is needed to collect zygotes.
- Factorial design: an experiment testing every combination of two factors (here delivery method and fresh vs. vitrified status).
- Founder: an animal born from the injected/edited embryos that is used to establish a new mouse line. · level: intermediate

<details><summary>Original abstract</summary>

Genetically modified mouse models are typically generated via CRISPR/Cas9 delivery into zygotes either by microinjection or electroporation, and vitrified-warmed zygotes have emerged as a strategy to improve embryo availability and workflow flexibility. However, the combined effect of delivery method and zygote status on reproductive outcomes and editing efficiency has not been systematically evaluated. This study compared microinjection and electroporation for CRISPR/Cas9 delivery in fresh and vitrified-warmed mouse zygotes, using the generation of a specific point mutation in the Syce1 gene. Zygotes were vitrified-warmed using the Spatula MVD method or used fresh, and assigned to microinjection or electroporation in a factorial design. Embryo survival was lower after microinjection than electroporation regardless of zygote status (59.3 - 69.1 % vs. 96.6 - 99.0 %; P < 0.0001). Cleavage rate showed a significant interaction between factors (P = 0.005), driven by a lower rate in fresh electroporated zygotes (60.6 %) compared to the other three groups (73.4 - 81.0 %), an effect not observed after vitrification. Neither pregnancy nor birth rate was significantly affected by either factor. Fresh microinjected zygotes yielded markedly fewer knock-in-positive founders (8.3 %) than the other three groups (46.4 - 62.5 %), which did not differ from each other. These results show that Spatula MVD - vitrified zygotes are compatible with CRISPR/Cas9 delivery by either method and that vitrification or electroporation, alone or in combination, was associated with a markedly higher knock-in efficiency than fresh microinjection. Electroporation offers a faster and technically simpler alternative to microinjection for generating point-mutation mouse models and the use of banked vitrified zygotes avoids repeated superovulation schemes, offering a practical strategy for optimizing embryo and resource management in genome editing facilities.

</details>

## Mathematical biology (arXiv)

### [A Biological Reinterpretation of Next-Generation Elasticity: The Most Frequent Life Histories in Generational Cycles](https://arxiv.org/abs/2612.05471)
*Ryo Oizumi* · `q-bio.PE` · arXiv:2612.05471v1 · relevance 0.10

- **In one sentence**: The paper gives a genealogical (family-tree) interpretation of the elasticity of the spectral radius of the next-generation matrix, showing it equals the expected number of occurrences of a given life history per generational cycle divided by the mean recurrence generation, and applies this to internal migration across Japan's 47 prefectures in 2010, 2015 and 2020.
- **In plain words**: The paper asks how the individual life paths of people shape the long-run structure of a population, here applied to people moving between regions. The authors show that a standard sensitivity measure from population models can be read as how often a particular "life history" (a chain of moves between places across generations) occurs within a typical cycle of generations. Applied to internal migration among Japan's 47 prefectures over three census years, they find that the region with the largest stable population, the region with the shortest average cycle, and the region whose life history is most frequent are not necessarily the same.
- **Why it matters**: It offers a way to interpret a mathematical sensitivity measure in terms of concrete ancestry-like pathways, which may be useful for population and migration analysis. The text is a theoretical paper with one applied example, so its broader practical impact is not yet shown.
- **Background needed**: - Population matrix models: populations are described by counts in states (here, regions) and transitions between them each generation.
- Next-generation matrix: a table recording how individuals in one state produce offspring that enter each state in the next generation.
- Spectral radius: the dominant growth-rate-type number of such a matrix; a value of 1 means the population is stable.
- Elasticity: how much the growth rate changes when a given transition becomes slightly more or less likely.
- Stable population distribution and reproductive value: long-run share of individuals in each state, and each state's contribution to future offspring.
- First-return decomposition: splitting a cycle into pieces that start and end at a reference state.
- Mean recurrence generation: the average number of generations before a lineage returns to a given state. · level: research-level

<details><summary>Original abstract</summary>

Understanding how individual life histories collectively shape the long-term structure of populations is a fundamental problem in population biology. In this study, we establish a biological interpretation of the elasticity of the spectral radius of the next-generation matrix through the genealogical structure of stable populations. Each element of the next-generation matrix characterizes a life history connecting the initial states of two successive generations. By combining genealogical representations of the stable population distribution and reproductive values with the first-return decomposition, we demonstrate that next-generation elasticity equals the expected number of occurrences of a life history within a generational cycle divided by the mean recurrence generation. Although the expected number of occurrences depends on the reference state, this relative frequency is independent of that state, allowing us to identify the most frequent life histories constituting generational cycles. An application to internal migration among the 47 prefectures of Japan in 2010, 2015, and 2020 reveals that the state with the largest stable population, the state with the shortest mean recurrence generation, and the state associated with the most frequent life history need not coincide. Furthermore, differences in mean recurrence generations give rise to substantial differences in the expected extent of genealogical connections across regions. These findings provide a theoretical basis for understanding population dynamics not only in terms of the abundance and distribution of individuals but also in terms of the frequencies of the life histories through which populations are reproduced across generations.

</details>

### [Climate-driven agent-based scenario modeling of Puccinia menthae epidemics in oregano-growing areas of northern Chile](https://arxiv.org/abs/2612.04700)
*Nicol\'as S\'aez* · `q-bio.PE` · arXiv:2612.04700v1 · relevance 0.07

- **In one sentence**: A spatial stochastic SEI agent-based model, driven by 2020–2024 station temperature and humidity records, is used to compare exploratory Puccinia menthae epidemic scenarios across three oregano-growing localities in northern Chile, with sensitivity sweeps and Monte Carlo convergence checks.
- **In plain words**: Oregano crops in northern Chile may be hit by a rust fungus, but it is unclear how local weather affects how fast it would spread. The authors built a computer simulation of plants on a grid, where infection moves between neighbours depending on temperature, humidity and distance. They used it to compare three villages, and found the rankings were sensitive to how many simulation runs were used and to how strongly the disease spreads.
- **Why it matters**: It offers a transparent way to explore how weather could shape crop disease risk in a dry, high-altitude farming region, which may matter for growers and plant-health planners. The authors stress that these are scenario comparisons, not forecasts, and that the fungus has not been confirmed in Chile, so its practical value depends on future field validation.
- **Background needed**: - Rust fungi are plant pathogens that form spore-producing pustules on leaves; Puccinia menthae infects mints and related plants such as oregano.
- An SEI model splits a population into susceptible, exposed (infected but not yet infectious) and infectious groups; "latency" is the exposed delay.
- An agent-based model simulates each individual plant as a separate agent following simple rules, rather than solving equations for the whole population.
- Monte Carlo replicates are repeated random runs of a simulation; averaging them gives a sp

<details><summary>Original abstract</summary>

Rust fungi may affect oregano (Origanum vulgare) production in northern Chile, but climatic influences on local epidemic spread remain uncertain. We present a spatial stochastic susceptible-exposed-infectious agent-based model for exploratory Puccinia menthae scenarios in Socoroma, Ticnamar, and Chapiquina. Daily observations from the Chilean Meteorological Directorate (2020-2024) yielded 1,672 days with simultaneous quality-controlled temperature and relative-humidity records at all three stations (91.5% coverage). The model represents plants on a 50 x 50 lattice and combines temperature suitability, meteorological moisture proxies, distance-weighted infectious exposure, and temperature-dependent latency. In a 100-day 2021 benchmark (100 Monte Carlo replicates per locality), mean infectious plants on day 100 were 74.8 in Chapiquina, 71.4 in Socoroma, and 66.4 in Ticnamar, with overlapping simulation intervals. A 36-setting sensitivity sweep (2,160 simulations) identified transmission intensity and dispersal scale as major drivers of cumulative incidence. Chapiquina had the highest mean cumulative incidence in 30 of 36 settings, but paired bootstrap supported its lead at the 95% level in only 18 settings (7 under independent resampling). A separate Monte Carlo convergence study comprised 10,500 simulations across seven representative settings and indicated that 20 replicates may be insufficient for stable locality rankings. These outputs are scenario comparisons, not calibrated disease forecasts or evidence of confirmed P. menthae occurrence in Chile. Field confirmation of pathogen identity and measurements of leaf wetness, transmission, and dispersal are needed for validation.

</details>

## Epidemiology

### [Perinatal Depression as a Distinct Genetic Entity: exploration of genetic architecture, pathways and polygenic prediction independent of major depression in females](https://www.medrxiv.org/content/10.64898/2026.12.04.26368182v1)
*Shahisavandi, M.; Hermans, A. P. C.; Hillegers, M. H. J. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26368182 v1 · relevance 0.05

- **In one sentence**: Genome-wide analyses of postpartum depression (PPD) and female-stratified major depression (MDD) GWAS summary statistics using LDSC, MiXeR and genomic SEM, followed by factor-specific enrichment and polygenic score testing in the Generation R cohort.
- **In plain words**: This study asks whether depression that starts after childbirth has its own genetic basis or is simply a form of ordinary major depression. Researchers compared large gene-level datasets for postpartum depression and depression in women, and split the postpartum genetic signal into a part shared with general depression and a part unique to postpartum depression. They then tested risk scores built from these parts on mothers' mood over the perinatal period in a birth cohort.
- **Why it matters**: Perinatal depression is common and treatment-relevant, and the paper suggests part of its genetic risk is not shared with general depression, which may matter for targeted risk prediction and drug development. The text reports only one genome-wide significant variant and modest-sounding gains in prediction, so these findings are preliminary and would need replication in independent samples.
- **Background needed**: - Major depressive disorder (MDD): the common, clinically defined depression; perinatal depression is usually classed as a subtype of it.
- GWAS (genome-wide association study): scans of many people's DNA to find genetic variants linked to a trait; "summary statistics" are the published aggregate results.
- Genetic correlation (rg): how similarly two traits are influenced by the same genes, from -1 to 1.
- LDSC and MiXeR: statistical tools that estimate shared genetic signal and the number of variants involved in each trait; MiXeR's Dice score is a measure of overlap.
- Genomic structural equation modelling (gSEM): a method that splits shared genetic signal into latent factors and links them to individual variants.
- Polygenic score (PGS): a single risk score summing the effects of many variants across a person's genome.
- Generation R: a Dutch prospective birth cohort following families from pregnancy onward.
- Enrichment analysis: checking whether a gene set or tissue is over-represented among the implicated genes. · level: research-level

<details><summary>Original abstract</summary>

Background While perinatal depression is mainly defined as a subtype of major depressive disorder (MDD), its onset alongside perinatal hormonal, immune, and psychological fluctuations raises questions about its distinct psychopathology. We aimed to disentangle the genetic liability unique to perinatal depression from that shared with MDD, characterize its genetic architecture and polygenic pathways, and develop a perinatal-specific polygenic score (PGS). Methods We used GWAS summary statistics for postpartum depression (PPD) and a female stratified MDD GWAS to characterize genome-wide genetic overlap between PPD and MDD by link-age disequilibrium score regression (LDSC) and MiXeR. Genomic structural equation modelling (gSEM) partitioned PPD into 'MDD shared' and 'PPD unique' genetic factors linked to individual SNPs. Tissue and biological pathway enrichment analyses were performed for each factor. Finally, PGS derived from these factors were evaluated in the Generation R Study (N=4370 mothers) to predict maternal depressive symptom trajectories in the perinatal period. Results Using MiXeR we found less extensive overlap between PPD and MDDfemale (rg = 0.81; Dice = 79.1%) compared to LDSC (rg=0.99), with about 34.6% of variants estimated to be PPD specific. The PPDunique factor was genome-wide significantly associated with the SNP rs11176810 (12:68017195:C >T, p = 4.21 * 10-) and enriched in immune related pathways. A PGS for PPDunique provided additional explanatory value beyond the MDDshared PGS. Conclusion PND genetics overlap with MDD but also display distinct genetic and biological features, suggesting a partially independent etiology and highlighting the need for PND-specific genetic research, risk prediction, and targeted treatment development.

</details>

### [Why is dengue unevenly distributed across Brazil? Socio-ecological determinants of municipality-level transmission patterns.](https://www.medrxiv.org/content/10.64898/2026.11.30.26369295v1)
*de Almeida, I. F.; Lana, R. M.; Araujo, E. C. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.30.26369295 v1 · relevance 0.05

- **In one sentence**: Using municipal dengue notification time series for all 5,570 Brazilian municipalities, the authors classify transmission patterns with k-means clustering for 2010-2016 and 2017-2022 and use binomial logistic regression to relate ecological, climatic, demographic and social factors to the odds of continuous transmission.
- **In plain words**: Dengue is a mosquito-borne virus that causes large outbreaks in Brazil, but its impact differs greatly from town to town. This study grouped Brazil's municipalities by how their dengue cases rose and fell over time, comparing two periods (2010-2016 and 2017-2022). It also looked at which local conditions were linked to dengue continuing year after year.
- **Why it matters**: Knowing which towns are moving toward persistent or intensifying dengue could help health authorities target surveillance and control where it is most needed. The text does not report how well the classification predicts future outbreaks, so its practical value remains to be tested.
- **Background needed**: - Dengue is spread by Aedes mosquitoes; Brazil has a large and recurring burden.
- "Notification data" means cases reported to health authorities, not all infections.
- "Epidemic" here means a sharp peak in cases; "episodic" means occasional bursts with gaps; "persistent" means cases recorded nearly continuously.
- K-means clustering is an algorithm that groups items with similar measured features, without predefined labels.
- Logistic regression estimates how factors shift the odds of an outcome (here, continuous transmission).
- Results are reported as shares of municipalities; the text gives no effect sizes or model fit statistics. · level: intermediate

<details><summary>Original abstract</summary>

Dengue transmission in Brazil is highly heterogeneous across space and time, shaped by complex interactions among environmental, social, demographic, and epidemiological factors. We aimed to classify dengue transmission patterns across Brazil, characterize changes in these patterns between 2010-2016 and 2017-2022, and identify ecological and social factors related to the odds of continuous transmission in both periods. We analyzed dengue notification data for all 5,570 Brazilian municipalities together with ecological, climatic, demographic, and social indicators. Epidemiological descriptors capturing peak magnitude and timing, duration of periods with and without reported cases, seasonality, and mean incidence were extracted from dengue notification time series at municipal level. K-means clustering was applied independently to each study period to identify municipalities with similar transmission dynamics and binomial logistic regression models were used to examine factors related to the odds of continuous transmission. Five transmission patterns were identified among Brazilian municipalities: no-detected transmission (2010-2016 period: 5.1%; 2017-2022 period: 2.7%), episodic (30.9%, 3.1%), episodic/epidemic (52.2%, 50.6%), epidemic (11.5%, 13%), and persistent transmission (0.2%, 0.6%). The estimated effects of climatic and ecological factors on the odds of continuous transmission varied between periods, while previous transmission history emerged as a major predictor of continuous transmission in 2017-2022 . Similar transmission patterns were identified in both periods, with 69.9% of municipalities remaining in the same category, 17.5% shifting toward higher-persistence transmission patterns, and 12.6% shifting toward lower-persistence patterns. These findings show that dengue dynamics in Brazil involves both geographic spread and changes in transmission patterns within municipalities. Monitoring transmission trajectories through this classification protocol alongside demographic, ecological, and epidemiological characteristics may contribute to identify areas undergoing transmission intensification and support more territorially targeted surveillance and control strategies.

</details>

## Infectious diseases

### [Determining the antiviral effect of combination therapy for chronic hepatitis B virus infection from clinical data](https://www.medrxiv.org/content/10.64898/2026.12.01.26369399v1)
*Cassidy, T.; Belluccini, G.; Iyaniwura, S. A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369399 v1 · relevance 0.06

- **In one sentence**: A multiscale viral dynamics model shows how circulating HBV RNA and DNA declines during combination therapy (a nucleos(t)ide analogue plus a pgRNA-targeting drug) reflect each drug's antiviral effect, including under drug-drug interactions, and how a simple phenomenological model can estimate effectiveness.
- **In plain words**: Chronic hepatitis B is a long-term liver infection that current drugs keep under control but rarely cure, so patients usually take treatment for life. This paper uses a mathematical model of how the virus multiplies inside liver cells to ask what blood measurements can reveal about how well a combination of drugs is working. The authors report that the early drop in viral RNA mainly reflects the newer drug type's effect, while the drop in viral DNA reflects the combined effect of both drugs.
- **Why it matters**: Knowing which blood markers track which drug's effect could help judge new combination treatments faster and more cheaply in trials, which matters given the need for options beyond lifelong therapy. The text only describes modelling and simulated trials, so its value for real patients depends on validation not described here.
- **Background needed**: - Chronic hepatitis B (HBV): a long-lasting viral liver infection that can lead to cirrhosis and liver cancer.
- Nucleos(t)ide analogues (NAs): current standard antiviral drugs that block viral DNA production but usually do not clear virus from infected cells.
- pgRNA (pregenomic RNA): an intermediate viral RNA molecule used as the template to make new viral DNA; drugs targeting it are candidate combination partners.
- Viral RNA vs. DNA in blood: circulating levels of these two forms are biomarkers that drop during treatment and can be measured over time.
- Viral dynamics model: a set of equations describing how virus is produced, infects cells and is cleared, used to interpret how biomarkers change.
- Drug-drug interaction: when two drugs together act more or less strongly than the sum of their separate effects.
- Clinical trial simulation: computer runs of virtual patients used to test whether model conclusions hold. · level: research-level

<details><summary>Original abstract</summary>

Chronic hepatitis B virus (HBV) infection is a leading cause of liver cirrhosis and hepatocellular carcinoma. While existing treatments inhibit virus production and drive viral decline, usually they do not clear the viral genomic template from infected cells and viral rebound typically occurs following treatment interruption. As a result, treatment for chronic HBV is currently lifelong and there is a need for new treatment options. Many of these treatment modalities disrupt the production of encapsidated pregenomic RNA (pgRNA) and are natural combination partners for clinically approved nucleos(t)ide analogues (NAs). Here, we use a multiscale viral dynamics model to determine how circulating HBV RNA and HBV DNA dynamics reflect the antiviral effects of combination treatment with an NA and a pgRNA-targeting treatment. We show with analytical approximations that the decline in HBV RNA before the final phase of decay reflects the pgRNA-targeting effectiveness while the corresponding decline in HBV DNA reflects the combined antiviral effects. We next obtain equivalent results for combination therapies that exhibit drug-drug interactions. We verify these results with extensive clinical trial simulations and leverage this mechanistic understanding using a simple phenomenological model to efficiently estimate the effectiveness of both treatment modalities. These results illustrate how different circulating biomarkers can give complementary insight into combination antiviral therapy.

</details>

### [Host-community turnover tracks clearance of the non-van antibiotic resistome across the oxic-to-methanogenic transition in two full-scale anaerobic digesters](https://www.medrxiv.org/content/10.64898/2026.12.01.26369366v1)
*Manna, B.; Wang, M.; Singhal, N.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369366 v1 · relevance 0.06

- **In one sentence**: In two full-scale anaerobic digesters treating hospital-influenced sewage sludge, a shift from oxygen-using to methane-producing conditions removed antibiotic resistance genes mainly through replacement of host bacterial lineages, not through mobile genetic element association, and the surviving van-cluster residue is largely non-functional for glycopeptide resistance.</one_liner>
<parameter name="plain">Sewage sludge is treated in large tanks without oxygen before it is spread on farmland, and this step is meant to reduce the antibiotic resistance genes it carries. The authors asked why these genes fall: whether it is because the bacteria carrying them are replaced, or because the genes travel on mobile DNA that is itself removed. They sampled four stages in two full-scale plants and found that most of the loss came from the bacterial groups carrying the genes being washed out and replaced, while the mobile-DNA link did not predict removal.
- **Why it matters**: It bears on whether treated sludge is safe to spread on land and on how antibiotic resistance is monitored, since the authors argue that some surviving genes are non-functional and would be miscounted as retained resistance. The text is limited to two plants and a single set of measurements, so how far these findings generalise is not established from the text alone.
- **Background needed**: - Antibiotic resistance genes (ARGs): DNA sequences that let bacteria resist drugs; CARD is a curated reference database of them.
- Anaerobic digestion: treating sludge in sealed tanks without oxygen, using microbes that produce methane and carbon dioxide.
- Terminal electron acceptor: the molecule microbes use to release energy when breathing; oxygen is the most energy-yielding, and methanogenesis is the low-energy route used when oxygen and other options are gone.
- Shotgun metagenomics: sequencing all DNA in a sample to identify which organisms and genes are present.
- Lineage replacement / host turnover: one group of bacterial genera being replaced by another.
- Mobile genetic elements: pieces of DNA such as plasmids that can move genes between bacteria.
- Van gene cluster: genes that confer vancomycin-type (glycopeptide) resistance only when a complete multi-gene operon is present.
- 16S rRNA gene copies: a standard marker used to normalise gene counts to the number of bacterial cells. · level: research-level

<details><summary>Original abstract</summary>

Anaerobic digestion is the last biological barrier before sewage sludge reaches farmland, so how completely it removes antibiotic resistance genes (ARGs) determines what that land receives. Digestion lowers ARG abundance, but earlier work linked community change to resistome loss by correlation, so host-community turnover and mobile genetic element association have never been separated. Because the available terminal electron acceptor decides which organisms can conserve energy, we treated the oxic-to-methanogenic transition as a filter on host physiology, predicting that resistance genes leave as passengers on the organisms it excludes. Across four stages in two full-scale plants receiving hospital effluent, we tracked electron acceptors, community composition, ARGs against CARD and mobile context in shotgun metagenomes. Redox fell as a step change in both plants, oxygen respiration dropping from about one third upstream to 12.6 and 14.4% as the methanogenic tier rose above 70%. Lineage replacement accounted for roughly two thirds of that shift, and 88 to 95% of the host-assignable resistome sat in washed-out genera, led by Acinetobacter, Escherichia, Aeromonas and Pseudomonas. Mobile context predicted removal in neither plant, the association disappearing under abundance matching and changing sign under restriction. ARG abundance fell to under a third of its hospital-effluent value, yet per 16S rRNA gene copy only the non-van resistome declined, because van cluster genes in the surviving anaerobes are three quarters of the residue and confer no glycopeptide resistance without the complete operon. Surveillance that counts them as retained resistance will report persistence in sludge the digester has cleared.

</details>

## Public and global health

### [Successive and transient states with unique microbial and host signatures underlie CPE decolonization and global gut microbiome recovery](https://www.medrxiv.org/content/10.64898/2026.12.02.26369364v1)
*Gounot, J.-S. E. E.; On, Y. Y.; Pohan, C. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.02.26369364 v1 · relevance 0.05

- **In one sentence**: Analysis of nearly 800 longitudinal stool metagenomes from people colonized with carbapenemase-producing Enterobacterales (CPE) maps successive microbiome recovery states linked to spontaneous CPE clearance, validated across 4,834 global metagenomes.
- **In plain words**: This study looks at how some people naturally lose gut bacteria that resist last-resort antibiotics, called carbapenemase-producing Enterobacterales, without any treatment. The researchers followed gut microbiomes over time and found that recovery passes through several distinct stages, each with its own mix of microbes, functions, and host markers. Only the most stable end stages showed high rates of clearing the resistant bacteria, and a group of bacteria including Blautia species was linked to clearance and to anti-inflammatory compounds called polyamines.
- **Why it matters**: Carbapenem-resistant bacteria are a priority threat in healthcare, and decolonization strategies are still hard to design. The text suggests that microbial ecology and host inflammation both matter for interventions, but the findings are observational, so they show associations rather than proof that Blautia or polyamines cause clearance.
- **Background needed**: - Enterobacterales: a large family of gut bacteria (includes E. coli and Klebsiella pneumoniae) that can carry resistance genes.
- Carbapenems: last-resort antibiotics; carbapenemase enzymes let bacteria break them down.
- Colonization vs. infection: carrying bacteria in the gut without illness; decolonization means clearing them.
- Metagenomics: sequencing all DNA in a stool sample to identify microbes and their genes.
- Gut microbiome diversity: the variety of bacterial species present; lower diversity is generally seen after antibiotics.
- Blautia: a common gut bacterial genus; polyamines: small molecules produced by gut microbes that can dampen inflammation.
- Longitudinal study: the same people sampled repeatedly over time. · level: research-level

<details><summary>Original abstract</summary>

Carbapenemase-producing Enterobacterales (CPE) are a critical-priority threat to global healthcare, combining increasing resistance to last-resort carbapenem antibiotics with rapid dissemination across gut commensals. Despite intensive efforts to develop decolonization strategies, how CPE carriage resolves spontaneously in the human gut remains undefined, leaving a gap with important translational implications. Using nearly 800 longitudinally sampled stool metagenomes from individuals with well-documented colonization status for CPE, we describe here how CPE clearance tracks gut microbiome recovery. This analysis reveals a microbiome recovery network with distinct trajectories and comprising multiple successive states, each defined by unique microbial compositions, functional profiles, and host-associated signatures. Although high gut microbiome diversity is rapidly re-established during early recovery states, we show that only the stable endpoint states in these trajectories have high CPE decolonization rates. Conversely, intermediate states account for a disproportionate share of samples from individuals with long-term colonization and show significantly elevated gut inflammation levels. Using this framework, we identified a microbial guild associated with K. pneumoniae decolonization and gut microbiome recovery, characterized by a high prevalence of Blautia species. Functional analyses highlighted anti-inflammatory polyamines as a hallmark of later stages of recovery associated with Blautia species, indicative of bacterial contributions to modulating host inflammation and enabling stable states with resistance to CPE colonization. Expanding our recovery trajectories analysis to a global set of 4,834 metagenomes validated the ubiquity of these recovery stages across cohorts and conditions, and further identified microbial taxa and functions associated with stable states. Together, these findings provide a comprehensive view of gut microbiome dynamics and recovery underlying CPE decolonization, underscoring the need to consider both microbial ecology and host factors when designing interventions promoting AMR decolonization.

</details>

### [Inequities in health service and screening uptake among UK healthcare workers: a cross-sectional analysis](https://www.medrxiv.org/content/10.64898/2026.11.30.26369261v1)
*Martin, C. A.; Owen, J.; Guyatt, A. L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.30.26369261 v1 · relevance 0.04

- **In one sentence**: A cross-sectional analysis of 9,118 UK healthcare workers in the UKREACH study examines how use of occupational and preventative health services, including cervical and bowel cancer screening, varies by occupation, ethnicity and migration status.
- **In plain words**: This paper asks whether health workers in the UK actually use the health services available to them, such as workplace health support and routine screening tests. Researchers surveyed a large group of staff and compared who reported using these services, looking at job role, ethnic background and whether people were born in the UK or overseas. They found that overseas-born staff from several ethnic groups, and Asian staff in general, were less likely to report using services than White UK-born staff.
- **Why it matters**: Health workers are expected to look after others, but this suggests some of them may not get routine care for themselves, which matters for their wellbeing and for staffing. The authors themselves say the reasons are unclear and need investigating, such as differences in need, eligibility, awareness or practical barriers, so the findings point to questions rather than settled causes.
- **Background needed**: - Cross-sectional analysis: a single snapshot survey at one point in time, so it shows associations, not cause and effect.
- UKREACH: a UK research study following healthcare workers to understand ethnicity and COVID-19 outcomes; this paper uses its sixth wave (November 2024 to April 2025).
- Occupational health: workplace services that support staff health.
- Preventative screening: routine tests such as cervical (smear) and bowel cancer checks.
- Odds ratio (aOR): a measure of how much more or less likely a group is to report something, adjusted for other factors; below 1 means less likely than the reference group.
- Confidence interval (95%CI): the range within which the true value likely falls.
- Overseas-born vs UK-born: migration status used as a comparison factor.
- Sample is 73.6% female, median age 39, and 35.8% from an ethnic minority background. · level: intermediate

<details><summary>Original abstract</summary>

Background: Occupational and preventative health services can support workforce wellbeing, but there is limited information on whether healthcare workers (HCWs) use these services. We examined whether use of occupational and preventative health services varied by occupation, ethnicity and migration status among UK HCWs. Methods: Cross-sectional analysis of data from the sixth wave of The United Kingdom Research study into Ethnicity and COVID-19 outcomes in Healthcare workers (UKREACH) (November 2024 to April 2025). Findings: Our sample of 9,118 HCWs was predominantly female (73.6%), with a median age of 39 years (IQR: 30-52). Approximately one-third (35.8%) were from an ethnic minority background. White, Asian, and Black overseas-born staff had lower odds than White UK-born staff of reporting having accessed any healthcare services (e.g. Asian overseas-born: aOR 0.54, 95%CI 0.47-0.63). In UK-born groups, Asian staff were less likely to report health service utilisation than White staff (aOR 0.72, 95%CI 0.58-0.90). Odds for reporting having accessed cervical or bowel cancer screening were significantly lower in Asian overseas-born staff than White UK-born staff (Cervical: aOR 0.62, 95%CI 0.50-0.76; Bowel: aOR 0.68, 95%CI 0.48-0.95). Interpretation: Ethnic and occupational inequalities in HCW service access warrant investigation to determine whether they reflect differences in need, eligibility, awareness or structural barriers to service use. Whilst findings suggest that some patterns of access to healthcare services may be similar in HCWs to the general population, access may potentially be lower for some services in the HCW group. Funding: UK-REACH was funded by MRC & NIHR: MR/V027549/1 and by NIHR under the I-CARE study: NIHR157268.

</details>

## Psychiatry and neurology

### [Predicting Post-Stroke Cognition: Factor Analysis of Social Determinants of Health in Stroke Survivors and Caregivers](https://www.medrxiv.org/content/10.64898/2026.12.01.26369451v1)
*Blake, J. A.; Judd, S. E.; Knight, A. J. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.01.26369451 v1 · relevance 0.13

- **In one sentence**: In 154 stroke survivor–caregiver pairs from the REGARDS-CARES cohort, an exploratory factor analysis of social determinants of health grouped SDoH variables into composites, and a caregiver social support factor was associated with better post-stroke cognitive scores.
- **In plain words**: After a stroke, thinking and memory can be affected, and a person's living conditions and social situation may play a part. This study looked at stroke survivors and their caregivers, grouping their social and economic circumstances into a few broader factors. It found that one factor, how caregivers rated the support they received from others, was linked to better thinking scores in the survivors.
- **Why it matters**: The authors suggest that caregivers should be included in stroke programs, not only the patients themselves. The sample is small (154 pairs) and the study is observational, so it shows an association rather than proof that caregiver support causes better cognition.
- **Background needed**: - Social determinants of health (SDoH): non-medical conditions such as income, education, neighborhood, and social support that shape health.
- Stroke: a loss of blood flow to part of the brain; ischemic strokes are caused by a blockage.
- Post-stroke cognition: thinking abilities such as memory and attention after a stroke.
- Caregiver dyad: a stroke survivor paired with the person who cares for them, studied together.
- Exploratory factor analysis: a statistical method that finds groups of variables that tend to move together, here used to build summary scores.
- REGARDS-CARES: a US national study of stroke survivors and caregivers, with cognitive tests done by phone every two years.
- Healthy People 2030: a US government framework listing health-related social domains.
- Regression coefficient (b) and confidence interval: a measure of the size of an association and the range of values consistent with the data. · level: intermediate

<details><summary>Original abstract</summary>

Background: An individual's social determinants of health (SDoH), or the features of their lived environment, have implications for their health outcomes. The aim of this study was to assess the relationship between the SDoH of stroke survivor and caregiver dyads and post-stroke cognition. Methods: Participants included stroke survivor and caregiver dyads from the REGARDS-CARES national cohort study (n = 154). This investigation included SDoH variables in an exploratory factor analysis (EFA) to generate factor composites. These composites were then used to predict performance on cognitive measures in the stroke survivors, and models were adjusted for stroke severity, pre-stroke cognition, and demographic variables. Post-stroke cognition was measured using a computer-assisted telephone assessment administered biennially. SDoH variables included in the EFA were caregiver social network measures, stroke survivor socioeconomic variables, and education levels from both the caregivers and stroke survivors. Results: The mean age of the stroke survivors was 75.6 years, 38% were Black/African American adults, 54% were women, and 84% suffered an ischemic stroke. The EFA generated factors congruent with SDoH domains described in Healthy People 2030, specifically stroke survivor neighborhood and built environment, caregiver social and community context, and a combined factor of dyad educational attainment and economic stability. Of the retained SDoH factors, higher scores in the caregiver Social Support Appraisal factor significantly predicted better post-stroke cognition (b=0.173 [95% CI, 0.02-0.32]; P=0.023). Conclusions: By identifying multiple SDoH factors and their relationship with post-stroke cognition, these findings emphasize the importance of including caregivers in interventions targeting both stroke survivors and older adults with cerebrovascular risk factors.

</details>

### [Physiological Factors and Agreement Between Plasma Alzheimer Disease Biomarker Assays: A Within-Sample Comparison Across Six Platforms](https://www.medrxiv.org/content/10.64898/2026.12.01.26369435v1)
*Yang, Y.; Koychev, I.; Begde, A. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.01.26369435 v1 · relevance 0.13

- **In one sentence**: Within-sample comparison of six blood-test platforms for Alzheimer disease biomarkers (p-tau217, p-tau181, NfL, GFAP) asks whether kidney function, body size, haemoglobin and creatine kinase shift each assay's readings in the same way.
- **In plain words**: Blood tests for Alzheimer disease measure proteins that can be affected by a person's body, such as kidney function, weight, blood count and muscle enzymes, and labs often adjust results for these factors. This study tested whether one shared adjustment works equally across different test kits by running the same blood samples on up to six platforms from 393 people in the Alzheimer's Disease Neuroimaging Initiative cohort. It found that creatine kinase (a muscle enzyme) was linked to some tau readings differently depending on the platform, while the nerve and brain-injury markers (NfL and GFAP) behaved the same across platforms.
- **Why it matters**: Blood tests are increasingly used to screen people for Alzheimer disease and trial eligibility, so whether a correction for body factors transfers between kits matters for comparing results. The text reports differences only for some platform pairs and some factors, so it suggests checking corrections on each test rather than assuming they carry over.
- **Background needed**: - Alzheimer disease involves abnormal proteins such as amyloid and tau building up in the brain; blood tests can estimate these.
- p-tau217 and p-tau181 are forms of the tau protein; NfL (neurofilament light) and GFAP are markers of nerve and support-cell damage.
- Different companies' assays (test kits) use different antibodies, which are molecules that bind the target protein; this can change readings.
- eGFR is an estimate of kidney filtering; kidney decline can raise blood levels of some markers.
- Creatine kinase is a muscle enzyme; "equivalence within 5% per SD" means the authors tested whether differences were small enough to call equal.
- Results are associations from a cohort study, not proof of cause. · level: research-level

<details><summary>Original abstract</summary>

Background Applying corrections for kidney function, body size and anaemia across plasma Alzheimer disease biomarker assays assumes each factor is associated with every assay alike. This cohort study tested that assumption within samples. Methods In 393 Alzheimer's Disease Neuroimaging Initiative participants, 1,179 samples were assayed on up to six platforms for phosphorylated tau 217 (p-tau217), p-tau181, neurofilament light (NfL) and glial fibrillary acidic protein (GFAP). Each platform pair's log ratio was regressed on estimated glomerular filtration rate (eGFR), body mass index (BMI), haemoglobin and creatine kinase (CK), with equivalence tested within 5% per standard deviation (SD). Associations with concentrations were also estimated in up to 1,917 participants screened for the Anti-Amyloid Treatment in Asymptomatic Alzheimer's Disease trial. Results Per SD higher CK, the C2N to ALZpath p-tau217 ratio differed by -7.18% [95% confidence interval: -10.83, -3.38] and the Roche to Quanterix p-tau181 ratio by -7.41% [-10.11, -4.64]. The CK association with p-tau217 was larger on ALZpath and Janssen, which use an N-terminal detection antibody, than on C2N and Fujirebio, by 5.61% [2.22, 9.04] per SD. Higher CK was associated with higher Roche p-tau181 in both cohorts (9.00% [5.09, 13.06] and 9.35% [7.26, 11.47]). For NfL and GFAP, every factor's association was equivalent between platforms. For eGFR, BMI and haemoglobin, two, one and three of six p-tau217 pairs were equivalent, with no difference detected otherwise. Conclusion CK associations with p-tau differed between some assays, whereas NfL and GFAP associations were equivalent. Physiological corrections may need validation on each p-tau217 platform.

</details>

## Oncology

### [Predicting the optimal switching time for extinction therapy in cancer](https://www.medrxiv.org/content/10.64898/2026.12.02.26369490v1)
*Wang, W.; Brown, J. S.; Gatenby, R. A. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.02.26369490 v1 · relevance 0.08

- **In one sentence**: Simulation-based Bayesian prediction, checked against prostate cancer PSA data from two clinical trials, tests whether early tumor response can signal when to switch to a second drug in extinction therapy.
- **In plain words**: Cancer drugs often stop working because tumors evolve resistance. One proposed strategy, extinction therapy, switches to a second treatment when the tumor has shrunk to its lowest point, when it may be most vulnerable. This paper asks whether a few early measurements of tumor response can predict when that low point will occur.
- **Why it matters**: Timing the switch is an open practical question, and the paper reports that a simulation-based prediction could work with only a few early measurements and outperformed waiting for scans to show progression. The real-patient results are more modest: the model distinguished patients who progressed early from those who progressed later, but predicting the low point itself was weak. This is a research-stage modelling study, not a validated clinical tool.
- **Background needed**: - Tumors contain many cell types; treatment can select for resistant ones.
- Extinction therapy: a first treatment shrinks the tumor, then a second treatment targets the weakened population.
- Nadir: the lowest point the tumor reaches during treatment.
- Evolutionary simulations: computer models that track individual genetically distinct cells over time.
- Approximate Bayesian computation (ABC): a method that estimates model parameters by comparing simulated outcomes to observed data, without exact likelihoods.
- PSA (prostate-specific antigen): a blood marker used to track prostate cancer activity; it is an indirect and noisy measure of tumor size.
- MAINSAIL and VENICE: prostate cancer clinical trials whose patient data were analysed. · level: research-level

<details><summary>Original abstract</summary>

Therapeutic resistance remains a major source of treatment failure and disease progression in cancer. Evolutionary models can help identify new vulnerabilities created as therapy changes the size and composition of a tumor. Extinction therapy seeks to exploit these vulnerabilities by applying a second treatment after an effective first treatment has reduced the cancer population to a vulnerable state, typically near its nadir. The timing of this second strike critical, but we do not know how best to assay tumor growth to determine when this second strike should occur. Using genetically explicit evolutionary simulations, Approximate Bayesian computation (ABC) for prediction, and analysis of longitudinal data from prostate cancer patients, we examined whether early treatment response can forecast nadir timing and inform treatment switching. From the simulation data, we showed that our ABC prediction can inform when to switch with relatively few assays of tumor cell population size taken early during the course of treatment; this approach outperformed standard practice of performing intermittent scans and switching treatments after observing progression/recurrence. However, the accuracy of the ABC prediction was affected by noise, suggesting that multiple independent measures should be used if possible. Using data from PSA from subjects in MAINSAIL and VENICE prostate cancer clinical trials, we were able to distinguish between patients that would go on to experience early progression from those for whom progression would be more delayed, although prediction of the nadir was weak. This likely reflects the variability among individuals in the trials and the inexact nature of the PSA test. That said, we were successful at predicting whether a subject was likely to progress in the near term. Together these results suggest that early, well timed surveillance of tumors--ideally with multiple assay modalities--can inform when to switch therapeutic agents as part of extinction therapy.

</details>

## Health informatics and medical AI

### [Retrieval-Augmented Large Language Models for Automated Classification of Clinical Narratives](https://www.medrxiv.org/content/10.64898/2026.11.30.26369304v1)
*Ye, J.; Rasool, M.* · `health informatics` · medRxiv doi:10.64898/2026.11.30.26369304 v1 · relevance 0.08

- **In one sentence**: A retrospective evaluation of GPT-6 Luna, with and without retrieval-augmented access to the official NEISS coding manual and an output verification step, for automatically assigning diagnosis, body part, and product codes to 2025 injury narratives.
- **In plain words**: Hospitals in the US record short written descriptions of injuries seen in emergency rooms, and people manually assign standard codes to them for the National Electronic Injury Surveillance System (NEISS). This paper tests whether a large language model can do that coding automatically, and whether giving it excerpts from the official coding manual helps. The results were mixed: adding manual excerpts did not consistently improve accuracy, and a verification step gave modest gains, with many errors coming from the model declining to answer.
- **Why it matters**: Automating the coding of injury reports could speed up public-health injury surveillance, which tracks product-related and other injury trends. The paper is useful as a candid check on this idea: the main comparison was not statistically significant, and the abstention and product-retrieval problems it identifies are the things to fix before such tools are relied on.
- **Background needed**: - NEISS: a US injury surveillance system built from a sample of emergency departments; each case has a short narrative and coded fields for diagnosis, body part, and product.
- Large language model (LLM): an AI system that generates text and can be prompted to classify it.
- Retrieval-augmented generation (RAG): the model first looks up relevant passages from a document (here, the coding manual) and uses them when answering.
- Vector-based retrieval: searching passages by meaning-similarity numbers rather than keywords.
- Abstention: the model declining to give an answer; counted as an error here.
- Macro-F1: an accuracy-type score that averages performance across categories; bootstrap intervals show uncertainty from resampling.
- Holm adjustment: a statistical correction for testing several comparisons at once. · level: research-level

<details><summary>Original abstract</summary>

Background: Clinical narratives recorded in the National Electronic Injury Surveillance System (NEISS) are manually coded to assign diagnosis, body part, and product classifications. Although large language models (LLMs) may offer opportunities to automate this process, it remains unclear whether providing official coding guidance improves classification performance. Methods: We analyzed the complete 2025 NEISS public-use file, comprising 410,201 eligible records. Using 179 paired development cases, we evaluated GPT-6 Luna under three configurations: (1) the code dictionary alone, (2) the code dictionary supplemented with five passages retrieved from the 2025 coding manual using retrieval-augmented generation (RAG), and (3) RAG supplemented with output verification. A separate 25-case pilot included rule-based and conventional text-classification baselines. Model failures and abstentions were classified as errors. For the primary product endpoint, a prediction was considered correct if it matched any recorded product. The primary contrast was the difference between RAG and the LLM-only configuration. Results: End-to-end accuracy for diagnosis, body part, and any recorded product was 0.542, 0.564, and 0.464, respectively, for the LLM-only configuration; 0.609, 0.536, and 0.402 for RAG; and 0.642, 0.592, and 0.469 for verified RAG. Compared with the LLM-only configuration, RAG yielded macro-F1 differences of +0.057 (95% bootstrap interval, -0.038 to 0.146) for diagnosis, -0.030 (-0.084 to 0.036) for body part, and -0.062 (-0.084 to 0.001) for the first recorded product (Product_1); none of these differences was statistically significant after Holm adjustment (adjusted P [&ge;] 0.385). Abstentions, which occurred in 27%-34% of cases, accounted for the majority of errors across systems and classification tasks. Abstention rates were particularly high among patients aged [&ge;] 65 years, affecting 53%-64% of cases in this age group. Furthermore, vector-based retrieval returned the expected coding passage for only 3 of 8 product-related queries. Conclusions: Incorporating retrieved official coding guidance into an LLM-based approach did not consistently improve the classification of NEISS injury narratives. Nevertheless, verified RAG demonstrated modest improvements in overall accuracy across classification tasks. These findings highlight opportunities to further refine LLM-based coding approaches, particularly with respect to reducing abstentions and improving retrieval of product-specific coding guidance.

</details>

### [Open-weight language models for patient-level identification of neurological diseases from clinical notes across a multi-hospital data warehouse: a development, validation and population-scale study](https://www.medrxiv.org/content/10.64898/2026.12.03.26369365v1)
*Corneloup, L.; Koczorowski, C.; Aguilhon, L. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.03.26369365 v1 · relevance 0.06

- **In one sentence**: Evaluates locally deployed open-weight large language models that read longitudinal clinical notes from the Paris hospital data warehouse to adjudicate neurological diagnoses (ALS, multiple sclerosis, parkinsonian syndromes, Huntington disease) and to find patients whose notes support a diagnosis that is missing from their coded records.
- **In plain words**: Hospitals record diagnoses both as standardised codes and in free-text doctors' notes, and research cohorts built from codes alone can miss patients. This study tested whether AI language models running inside the hospital's own systems could read a patient's notes over time and judge the neurological diagnosis, and how sure the notes made it. On 800 validation cases checked by a clinician, the best-performing setups agreed with the clinician on the diagnosis in roughly 90 to 95% of cases, but agreed less well on how certain the documentation was.
- **Why it matters**: The approach targets a real gap: much diagnostic evidence sits in free text and is absent from coded data used for research and care analysis. At population scale, a large share of patients the model judged to have a clear diagnosis had no matching code, which suggests coded cohorts may under-count these conditions, though the text alone does not show how often the model's judgments are wrong in that unlabelled group.
- **Background needed**: - Clinical data warehouse: a database pooling routine hospital records from many sites, used for research.
- ICD-10 code: a standard billing/classification code for a diagnosis; coded cohorts depend on these being entered.
- Free-text clinical notes: doctors' written narrative, where diagnoses are often described but not coded.
- Large language model (LLM): an AI system trained on large amounts of text that can read and summarise documents; "open-weight" means its model parameters are publicly available, so it can run on local hardware instead of a commercial cloud service.
- Validation against a clinician: the AI's answers are compared with those of a human expert on held-out cases.
- Kappa: an agreement score corrected for chance; values near 1 mean near-perfect agreement.
- Positive predictive value and sensitivity: the share of AI-flagged diagnoses that were correct, and the share of true cases the AI found.
- Motor neuron disease (ALS), multiple sclerosis, Parkinson disease and related parkinsonian syndromes, Huntington disease: the neurological conditions studied. · level: research-level

<details><summary>Original abstract</summary>

Background Cohorts derived from clinical data warehouses rely largely on diagnostic codes, whereas much diagnostic evidence exists only in free-text notes. We assessed whether open-weight large language models (LLMs), deployed within hospital infrastructure, could adjudicate patient-level neurological diagnoses from longitudinal notes and identify patients whose notes support a target diagnosis despite the absence of a corresponding diagnostic code. Methods Our pipeline retrieves disease-specific passages, removes duplicated text and assembles a chronological dossier, from which an LLM assigns a diagnosis and a separate label of documentary certainty. In the Assistance Publique-Hopitaux de Paris data warehouse, we identified patients with amyotrophic lateral sclerosis (ALS) or other motor neuron diseases, multiple sclerosis, parkinsonian syndromes, and Huntington disease or other choreas, by ICD-10 code or by keyword alone. After development over three annotation rounds, the last on a sample of 800 patient-task observations, we evaluated seven local configurations on 800 independent validation observations annotated by a clinician. We then applied the configuration retained after development to candidates who met the final selection criteria. Findings Initial selection identified 143,900 distinct candidate patients. Of the 800 validation observations, 738 yielded a dossier adjudicated by the LLMs. Across all 800 observations, the diagnostic accuracy of the pipeline against the reader was 89.8-95.0% overall, 96.0-97.1% on the observations labelled clear and 55.8-75.0% on the others, depending on the model configuration; agreement on documentary certainty was lower ({kappa} 0.391-0.587 across configurations, versus 0.816-0.909 for the diagnosis). Against the reader's clear target diagnoses, those of Gemma 4 31B had a positive predictive value of 97.7-100.0% and a sensitivity of 87.4-100.0% in the four ICD-10 groups, and of 95.0-100.0% and 75.0-100.0% in the keyword-only groups, which held 4-20 such diagnoses each. In the population-scale analysis, Gemma 4 31B assigned a clear diagnosis of ALS to 4,696 patients, of multiple sclerosis to 19,415, of Parkinson disease or an atypical parkinsonian syndrome to 32,180 and of Huntington disease to 1,187; 15.5%, 27.3%, 43.2% and 46.4% of them, respectively, had no corresponding ICD-10 code. Interpretation Locally deployed open-weight LLMs achieved high diagnostic agreement with a clinician on held-out neurological records, with lower agreement on documentary certainty. At population scale, a substantial share of clear diagnoses concerned patients without the corresponding diagnostic code.

</details>

## Econometrics and applied economics

### [Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development](https://arxiv.org/abs/2612.06239)
*Philipp Stark, Alexandros Sopasakis, Ola Hall et al.* · `cs.LG` · arXiv:2612.06239v1 · relevance 0.08

- **In one sentence**: The paper learns a shared latent representation of industries from mobility, production, and firm-ownership data, using graph diffusion over industry links, and uses the resulting "opportunity density" measure to relate regional industrial opportunity to later entry, exit, and startup outcomes in Sweden.
- **In plain words**: The paper asks whether a region's existing mix of industries and the links between them can show which new industries it is well placed to develop. The authors combine several kinds of data on Swedish industries over three decades into one shared map, then measure how much opportunity a region has in each industry. They report that areas with higher measured opportunity see more industries start up and fewer close.
- **Why it matters**: It offers a data-driven way to operationalize the idea of regional opportunity spaces from path-development research, and it links that measure to concrete outcomes. Its relevance to policy design is plausible but not established by the text, which reports associations rather than causal effects.
- **Background needed**: - Industrial path development: how regions move into new industries based on related activities they already have.
- Latent representation: a compressed numerical description of each industry, where similar industries sit close together.
- Multi-view learning: combining several different data sources (here mobility, production, and firm ownership) that describe the same things from different angles.
- Graph diffusion: spreading influence along links between industries so that indirect connections count too.
- Opportunity density: a regional score combining how similar an industry is to the region's existing activities with the local size of those activities.
- Percentage-point change: the absolute difference in probability, reported alongside the relative change from the baseline rate.
- Association vs. causation: the paper reports correlations across models, not proof that opportunity causes entry or exit. · level: research-level

<details><summary>Original abstract</summary>

Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that integrates these different sources into a shared latent representation. By using graph diffusion, the framework captures both direct and indirect connections between industries. Applied to Swedish industries over three decades and three classification versions, the learned representation places industries from different classification periods within a common latent space. To evaluate this operationalization of opportunity, we construct an opportunity-density measure by combining latent similarity with local industry size. Higher opportunity density is consistently associated with industry entry and startup formation and with lower industry exit. Across classification periods, a one-standard-deviation increase in opportunity density is associated with 5.3-6.2 percentage-point higher industry-entry probabilities (117-136% of baseline rates), 8.9-13.7 percentage-point lower industry-exit probabilities (145-208%), and 1.1-1.7 percentage-point higher startup-formation probabilities (131-187%). Opportunity density remains associated with these outcomes in 41 of 42 models after accounting for information contained in the individual data sources. Our machine-learning framework shows how heterogeneous data can be integrated into a common latent structure and used to operationalize regional opportunity spaces, providing a new approach to studying industrial path development.

</details>

### [Mixed-Frequency Considerations for Functional VARs](https://arxiv.org/abs/2612.05536)
*Stephanie Ettmeier, Chi Hyun Kim, Frank Schorfheide* · `econ.EM` · arXiv:2612.05536v1 · relevance 0.06

- **In one sentence**: Extends functional VARs (models that jointly track cross-sectional densities and macro aggregates) to mixed frequencies via state-space methods, separating information loss from low-frequency cross-sectional sampling and from temporal aggregation of outcomes, and illustrating with simulations and German SIAB earnings data.
- **In plain words**: This paper studies how to model the whole distribution of something, such as individual earnings across workers, together with economy-wide totals, when the data arrive at different time frequencies. The authors separate two kinds of information loss: sampling the distribution only occasionally, and seeing yearly averages instead of period-by-period values. Their analysis, simulations, and German administrative earnings data suggest the first causes only small distortions when shrinkage is strong, while the second can distort estimated distributions and responses when individual volatility is high.
- **Why it matters**: Economists increasingly use distributional data, such as wage or income distributions, alongside macro series, and this paper gives guidance on when lower-frequency or yearly data can be trusted. The text does not say how widely the proposed diagnostics will be adopted, so their practical reach is uncertain.
- **Background needed**: - Vector autoregression (VAR): a model where several time series are each explained by their own past values and the past of the others.
- Functional VAR: a VAR in which one of the variables is a whole distribution (a density) rather than a single number.
- Mixed frequency: some series are observed more often (e.g., quarterly) than others (e.g., yearly).
- State-space methods: a standard framework that links hidden underlying states to observed data, used here to handle missing or aggregated observations.
- Temporal aggregation: replacing period-level values with averages over a longer interval, which blurs short-run dynamics.
- Shrinkage: pulling noisy estimates toward a simpler baseline to stabilize them.
- Aliasing: when sampling at a low rate makes high-frequency movements look like slower cycles that do not exist.
- Marginal data density: a quantity used to compare Bayesian models; here its numerical approximation becomes unreliable under weak shrinkage. · level: research-level

<details><summary>Original abstract</summary>

We extend the functional vector autoregression (fVAR), which models cross-sectional densities jointly with macroeconomic aggregates, to a mixed-frequency setting via state-space methods and distinguish two sources of information loss: low-frequency sampling of the cross-section, and observation of yearly averages in place of period-level outcomes. Using an analytical decomposition, simulation experiments, and German administrative earnings data (SIAB), we show that low-frequency sampling introduces only minor distortions under sufficient shrinkage, whereas temporal aggregation can distort estimated distributions and impulse responses when idiosyncratic volatility is high relative to the heterogeneity of unit-specific means. Under weak shrinkage, low-frequency sampling can induce aliasing: spurious cycles at the sampling frequency. We show how to detect and damp such cycles, document that numerical marginal data density approximations become unreliable under weak shrinkage, and propose two ex-ante diagnostics for temporal aggregation.

</details>

## Economic theory

### [When to Stage? Optimal Contracts and Dynamic Project Organization](https://arxiv.org/abs/2612.06077)
*Yonggyun Kim, Curtis R. Taylor* · `econ.TH` · arXiv:2612.06077v1 · relevance 0.06

- **In one sentence**: A principal-agent model of project management in which the principal chooses between a direct route and a staged route with verifiable milestones, showing the optimal contract switches routes at most twice over the project's life.
- **In plain words**: This paper looks at how a manager (the principal) should run a project over time when the worker's effort cannot be seen directly and finishing is uncertain. The manager can either let the worker aim straight for completion or require a checkpoint, called a milestone, that proves effort was made and can earn more time. The authors find that the best arrangement changes route at most twice: first direct, then staged if completion does not arrive, and finally a last chance without the milestone requirement before a deadline.
- **Why it matters**: It explains why the need for milestones can rise and fall over a project's life rather than staying fixed, which matters for how organizations design checkpoints. The text does not say how the results compare with empirical evidence or other models, so its wider relevance is unclear from this summary alone.
- **Background needed**: - Principal-agent model: a principal hires an agent whose effort is hidden, so pay and time limits must be set to motivate effort.
- Optimal contract: the best set of rules the principal can commit to, given the agent's incentives.
- Milestone: a verifiable intermediate result that shows effort was made, but that may slow progress toward completion.
- Staged versus direct route: whether the agent must first hit a milestone or can pursue completion immediately.
- Endogenous deadline: a time cutoff the model itself chooses, rather than one fixed in advance. · level: research-level

<details><summary>Original abstract</summary>

We study how a principal optimally manages a project over time when the agent's effort is unobservable and completion is uncertain. The principal can assign a direct route, in which the agent works directly toward completion, or a staged route, in which the agent must first deliver a verifiable intermediate milestone. A milestone is evidence of effort that can be rewarded with more time, but producing it may slow the project. We show that the optimal contract switches between the two routes at most twice. Initially, the principal may allow the agent to pursue completion directly. If completion fails to materialize, she may require an intermediate milestone. If this too fails to arrive, she drops the requirement and gives the agent a final opportunity to complete the project before an endogenously chosen deadline. The demand for milestones can thus be nonmonotonic over a project's life.

</details>

### [The Limits of Stability under Group Strategy-Proofness](https://arxiv.org/abs/2612.04968)
*Keita Kuwahara, Tohya Sugano* · `econ.TH` · arXiv:2612.04968v1 · relevance 0.04

- **In one sentence**: The paper shows that group strategy-proof two-sided one-to-one matching mechanisms cannot in general be stable, and proposes Serial Pair Dictatorship to study how close to stable such mechanisms can get.
- **In plain words**: The paper looks at matching markets, such as workers and firms who each want a good partner, and asks how fair a matching can be when no group of participants can profitably lie about their preferences. It proposes a procedure, Serial Pair Dictatorship, in which pairs of workers take turns choosing their favorite remaining firms. The authors measure how many worker-firm pairs could still break away to form a better match, and how that number grows as the market gets bigger.
- **Why it matters**: Stability and resistance to manipulation are both central goals in designing real matching systems, and this work quantifies the tradeoff between them rather than just stating that they conflict. The text reports that the worst-case share of blocking pairs rises to nearly one when individual rationality is also required; the broader connections to real-world markets are not discussed in the text.
- **Background needed**: - Two-sided matching: pairing two distinct groups (e.g., workers and firms), one partner each.
- Stability: no worker and firm both prefer each other to their assigned partners (a "blocking pair" is such a pair).
- Strategy-proofness: participants cannot gain by misreporting their preferences.
- Group strategy-proofness: no coalition can gain by jointly misreporting; strong version adds further conditions on coalitions.
- Individual rationality: no participant ends up worse off than being unmatched.
- Worst-case analysis: measuring the bad outcome over all possible preference profiles.
- Dictatorship mechanisms: a fixed rule where one agent's choice is decisive, used as a benchmark for manipulation-resistant designs. · level: research-level

<details><summary>Original abstract</summary>

In two-sided one-to-one matching, group strategy-proofness is incompatible with stability in general. How stable can such mechanisms be? We propose Serial Pair Dictatorship, which lets successive pairs of workers choose their favorites among the remaining firms. It satisfies strong group strategy-proofness and minimizes the worst-case number of blocking pairs even under the weaker requirement that no coalition can strictly benefit all its members by misreporting. Requiring individual rationality raises the minimum worst-case share of all worker-firm pairs that block from at most half to nearly one as both sides grow.

</details>

## Game theory and algorithmic economics

### [Online Fair Division with Maximin Share Information](https://arxiv.org/abs/2612.05266)
*Tianqi Chen, Huminhao Zhu* · `cs.GT` · arXiv:2612.05266v1 · relevance 0.14

- **In one sentence**: This paper studies deterministic online allocation of indivisible goods and chores among agents with additive valuations when maximin share (MMS) fairness benchmarks are known in advance, and characterizes optimal approximation ratios under exact, upper/lower-bound, and interval MMS information.
- **In plain words**: The paper looks at how to split up items that arrive one at a time, where each item must be given to someone immediately and cannot be taken back, while trying to be fair to everyone. It assumes that each person's "fair floor" (their maximin share, roughly the best they could guarantee themselves if they split the items and others chose first) is known in advance, possibly only approximately. The authors work out how good a fairness guarantee a deterministic method can achieve as the number of people and the quality of the advance information change.
- **Why it matters**: The text reports exact tight bounds, such as the largest number of agents who can be guaranteed their full maximin share being exactly ceil(n/2), and a sharp dependence on how loose the information is. This matters for the theory of fair division, and it shows how much advance information about fairness benchmarks is worth in online settings; I cannot tell from the text how it would apply in practice.
- **Background needed**: - Fair division: splitting goods or chores among agents so that each feels treated fairly.
- Indivisible goods/chores: items that cannot be cut up; goods are things people want, chores are things they want to avoid.
- Additive valuations: each agent's value for a bundle is the sum of its values for the individual items.
- Maximin share (MMS): the best share an agent can guarantee by splitting items into n bundles and receiving the worst one, under a fair-split logic.
- Online setting: items arrive one by one and each must be assigned at once and permanently.
- Deterministic algorithm: a fixed rule with no randomness.
- Approximation ratio: the fraction of the fair benchmark an algorithm guarantees in the worst case (closer to 1 is better).
- Asymptotic notation: Theta and o(1) describe growth rates as the number of agents grows. · level: research-level

<details><summary>Original abstract</summary>

We study online fair division of indivisible goods among $n\ge2$ agents with additive valuations, when information about their maximin shares (MMS) is supplied in advance. Goods arrive sequentially and must be allocated immediately and irrevocably. We examine how the guarantees achievable by deterministic algorithms depend on the number of agents to be protected and on what MMS information is available. With exact MMS information, the optimal approximation ratio for all agents is $(1+o(1))/\log n$ as $n\to\infty$. The largest number of agents who can be guaranteed their full MMS is exactly $\lceil n/2\rceil$. More generally, the optimal approximation ratio for $p$ agents is $\Theta\!\left(1/(1+\log(n/(n-p+1)))\right)$. For inexact MMS information, we compare valid upper estimates, valid lower estimates, and supplied intervals of multiplicative width $Q$. When $Q$ is unknown, upper estimates alone cannot ensure a positive approximation at every finite width. Lower estimates alone yield a $(1+o(1))/(Q\log n)$ approximation without knowledge of $Q$, and this inverse-linear dependence on $Q$ is optimal for each fixed $n$. Supplying both interval endpoints improves the optimal dependence on $Q$ to $\Theta_n(Q^{-1/2})$. We also examine information available for only some agents. For goods, even one agent without MMS information rules out a positive approximation guarantee for all agents. For chores, with $1\le k<n$ known shares, the optimal approximation factor is $n/k$ whenever $2k\le n+1$.

</details>

### [Predictive Double Oracle: Learning Strategy Admission to Accelerate Equilibrium Computation](https://arxiv.org/abs/2612.05665)
*Surya Murthy, Yue Guan, David Fridovich-Keil et al.* · `cs.GT` · arXiv:2612.05665v1 · relevance 0.14

- **In one sentence**: Predictive Double Oracle learns, via an actor-critic policy trained with PPO on best-response graphs, which strategies to admit into restricted zero-sum games, aiming to cut iterations of the classical double oracle algorithm while keeping finite-time Nash convergence.
- **In plain words**: Some games, like rock-paper-scissors-style contests, have huge numbers of possible moves, but the best play usually uses only a few of them. The standard double oracle method finds that small set by repeatedly adding the best reply to the current mix, but in cyclic games it can add replies that do little good and take many rounds. This paper replaces the fixed adding rule with a learned policy that chooses which strategies to add, and reports up to a fivefold drop in rounds on a new benchmark called DO-Gym.
- **Why it matters**: Speeding up equilibrium computation in large games matters for game-theoretic AI and algorithmic economics, where such solvers are used as subroutines. The text reports results only on DO-Gym and its variants, so how well the gains carry over to other settings is not established here.
- **Background needed**: - Zero-sum game: one player's gain is the other's loss; a Nash equilibrium is a mixed strategy where neither side gains by switching.
- Strategy space and support: the set of possible moves, and the subset actually used in equilibrium (often small, or "sparse").
- Double oracle: iteratively solve a small restricted game, then add each side's best reply to the other's current mix.
- Payoff matrix: a table of outcomes for every pair of moves.
- Actor-critic and PPO: a reinforcement learning setup where one network picks actions and another estimates their value; PPO is a standard training method for it.
- Equivariance to relabeling: the policy behaves the same regardless of how strategies are named.
- Normal-form game: a game given as a payoff table with no sequential structure. · level: research-level

<details><summary>Original abstract</summary>

Zero-sum games with large strategy spaces often have relatively sparse Nash equilibrium supports. The double oracle (DO) algorithm exploits this sparsity to accelerate equilibrium computation by iteratively solving restricted games and expanding their strategy sets with best responses. However, sparse equilibrium do not necessarily translate into rapid convergence of DO. In games with cyclic strategic interactions, DO may repeatedly admit best responses that contribute little to discovering a full-game equilibrium support, resulting in excessive iterations. To address this limitation, we introduce Predictive Double Oracle, which formulates strategy admission as a sequential decision-making problem and learns a strategy selection policy to minimize iterations to convergence. Predictive-DO employs an actor-critic architecture built upon best-response graphs and trained via PPO, with the critic accessing the full payoff matrix and the actor observing only the restricted game. This design preserves finite-time convergence to a Nash equilibrium, ensures equivariance to strategy relabeling, and enables deployment on larger games without retraining or access to the full payoff matrix. We also introduce DO-Gym, a benchmark environment for learning and evaluating strategy admission across normal-form games with diverse strategic structures, including variants subject to noise and perturbations. Experiments on DO-Gym demonstrated up to a fivefold reduction in iterations to convergence relative to classical DO, with improvements extending to unseen game families and larger strategy spaces.

</details>

## Mathematical finance

### [On propagation of (strong-)convexity by real martingale diffusions](https://arxiv.org/abs/2612.05905)
*Julio Backhoff, Armand Ley, Clara Unterberger* · `math.PR` · arXiv:2612.05905v1 · relevance 0.10

- **In one sentence**: The paper gives an elementary probabilistic proof, via Erlang's method of stages, that real-line martingale diffusions preserve convexity, and extends this to propagation of strong convexity by computing second derivatives of the expected value.
- **In plain words**: The paper studies random processes that wander on a line with no drift, the kind used to model prices. It asks what happens to a convex (bowl-shaped) payoff function when you average it over the random future. The authors reprove the known result that the average stays convex, using a simple probabilistic argument, and then push the same method further to get results about strong convexity.
- **Why it matters**: Convexity-preservation results underpin comparison statements for option prices and trading strategies in mathematical finance. The strong-convexity extensions are described by the authors as novel, but the text alone does not show how widely they will be used.
- **Background needed**: - Martingale: a random process whose expected future value equals its current value (a fair game).
- Diffusion: a continuous random process, like a jittering price path.
- Convex function: a function whose graph curves upward like a bowl, so the chord between two points lies above the graph.
- Strong convexity: a stronger bowl-shape condition, quantified by how fast the curvature (second derivative) is bounded away from zero.
- Expected value: the average outcome over all random paths.
- Erlang's method of stages: approximating or representing waiting times as sums of simpler exponential waiting periods.
- Option price: the value of a contract paying a function of an asset's future price; convex payoffs are common. · level: research-level

<details><summary>Original abstract</summary>

Martingale diffusions on the real line propagate convexity: the expected value of a convex function of the process at a given time is a convex function of its starting point. This well-known fact is for instance important in mathematical finance, as it leads to comparison results for option prices and strategies. In this article we recover this propagation of convexity result via an elementary probabilistic approach based on Erlang's method of stages. In fact, for regular functions the same arguments allow us to compute the second derivative of the expected value with respect to the starting point, in turn yielding various propagation of strong convexity results which seem to be novel.

</details>

### [Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting](https://arxiv.org/abs/2612.05357)
*Sayan Dhan, Aryan Bhambu, Selvaraju Natarajan* · `cs.LG` · arXiv:2612.05357v1 · relevance 0.10

- **In one sentence**: A neural controlled stochastic differential equation with mean-reverting latent drift and a variance-augmented diffusion term is proposed for financial volatility forecasting, with stated well-posedness, positivity, dissipativity and stability results under assumptions.
- **In plain words**: The paper looks at forecasting how much financial prices jump around day to day, which is hard because volatility tends to persist, drifts over time, and sometimes shifts suddenly. The authors build a model that treats the hidden level of volatility as a continuously evolving random process, and that reacts directly to changes in the observed data while being pulled back toward a stable level. They also add a second, extra source of randomness whose overall size is controlled separately from how it varies across coordinates.
- **Why it matters**: Volatility forecasting matters for risk management and pricing, and the paper combines neural networks with stochastic differential equations, an area that may interest people working on continuous-time financial models. The text reports that the models get the lowest errors on the series tested, but it gives no details on those series, the baselines, or effect sizes, so the strength of that claim is hard to judge from this summary alone.
- **Background needed**: - Volatility: a measure of how large price swings are, often used as a measure of financial risk.
- Stochastic differential equation (SDE): a equation describing how a quantity changes over time with both a steady trend and random noise.
- Neural controlled SDE: a model where a neural network steers the hidden process using the incoming observed data as a driving signal.
- Mean reversion: the tendency of a quantity to drift back toward a long-run average.
- GARCH: a standard statistical model for volatility clustering, where calm and turbulent periods come in runs; its continuous-time limit is used here as motivation.
- Well-posedness and stability: mathematical guarantees that the solution exists, is unique, and does not blow up or diverge under stated conditions.
- Forecast metrics: mean squared error (average squared forecast error) and QLIKE (a loss function suited to volatility forecasts). · level: research-level

<details><summary>Original abstract</summary>

Financial volatility forecasting remains challenging due to volatility persistence, nonstationarity, and abrupt market fluctuations. Existing structured neural stochastic differential equations (SDEs) incorporate observations through learned transformations rather than directly using changes in the observed path to drive latent dynamics. We propose a mean-reverting neural controlled stochastic differential equation (ReC-SDE) that decomposes the latent drift into learnable coordinate wise mean reversion and an observation path controlled neural term, while retaining multiplicative latent diffusion. This decomposition enables direct responses to observed fluctuations while counteracting excessive latent state growth. We further introduce a heteroskedastic extension (HReC-SDE) with a novel variance augmented diffusion mechanism that decouples the overall magnitude of stochastic variation from its coordinate-wise modulation. The mechanism combines a positive stochastic variance process motivated by continuous time GARCH diffusion limits with bounded state-dependent diffusion. Under stated assumptions, we establish finite horizon well-posedness, variance positivity, dissipativity, and initial-state perturbation bounds, together with almost sure exponential stability of ReC-SDE under stronger conditions. The proposed models achieve the two lowest mean squared errors across all evaluated financial volatility series and the best average performance ranks. HReC-SDE achieves the lowest QLIKE on most series. Ablation experiments demonstrate the effectiveness of the architectural components, while additional evaluations show the point-forecasting advantages of ReC-SDE across varying forecast horizons and missing observation settings.

</details>

## Financial markets

### [From National Outcomes to Product-Level Indicators: Debiased Machine Learning with International Trade Data](https://arxiv.org/abs/2612.05850)
*Quinten De Wettinck* · `econ.GN` · arXiv:2612.05850v1 · relevance 0.10

- **In one sentence**: The paper proposes a debiased machine learning method (P-DML) to estimate how much each granular 4-digit traded product contributes to a country-level outcome, here national CO2 emissions, using trade data while controlling for confounding country and product factors.
- **In plain words**: Countries trade thousands of specific products, but detailed data on how much each product adds to a national outcome, such as carbon emissions, is rarely available. The authors build a statistical method that estimates each product's contribution to a country's emissions while adjusting for many other country and product differences that could distort the result. They test it on CO2 emissions and compare the output to an outside, life-cycle-based estimate of product emissions and to a simple weighted-average baseline.
- **Why it matters**: Product-level indicators are used to guide economic complexity and diversification analyses, and adding sustainability goals to them needs such fine-grained measures. The text reports that the new estimates agree better with an external benchmark than the conventional weighted-average approach, and that it recovers the true product ranking in a simulated setting where the weighted average does not; the broader significance beyond these tests is not established in the text.
- **Background needed**: - Trade data classify exports into products using the Harmonized System (HS); 4-digit codes are fairly fine-grained categories.
- Economic complexity analysis looks at which products countries export and what that says about their capabilities and development.
- Confounding: when unobserved factors affect both exports and emissions, a naive comparison can give misleading product-level figures.
- Debiased machine learning: a method that uses flexible machine learning to control for many variables while correcting for bias in the estimate.
- Life cycle assessment: an accounting approach that tallies emissions across a product's full production chain, used here as an external benchmark.
- Semi-synthetic test: the outcome is artificially generated from known product emission factors, so the true answer is known for checking the method.
- The paper is in the financial markets category but is a trade and environmental economics methods paper. · level: research-level

<details><summary>Original abstract</summary>

Integrating additional objectives, such as sustainability outcomes, into economic complexity and relatedness analyses requires granular product-level indicators. However, such fine-grained measures are often scarcely available and may be biased by unobserved confounding factors. We therefore propose a trade-based Product-level Debiased Machine Learning (P-DML) approach that isolates the contribution of granular (4-digit of the Harmonized System) product exports to a country-level outcome, while accounting for high-dimensional country and product controls. We apply the method to national CO$_2$ emissions and validate the resulting product-level estimates against an external, life cycle-based product emission benchmark. The P-DML estimates correspond considerably better with this benchmark than conventional weighted average-based indicators. Moreover, in a semi-synthetic setting in which the outcome is generated from observed exports and known product emission factors, P-DML recovers information on the true product ranking, whereas the weighted average does not. Together, these results highlight the importance of addressing confounding bias when deriving product-level indicators from an aggregate outcome using trade data.

</details>

### [Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100](https://arxiv.org/abs/2612.04972)
*Yujing Liu* · `cs.LG` · arXiv:2612.04972v1 · relevance 0.09

- **In one sentence**: A prospective test of five LLMs forecasting the Nasdaq-100 daily from Sept 2025 to Nov 2026 finds they mainly extrapolate recent returns, with intervals that are too narrow and no edge over a no-change forecast or buy-and-hold.
- **In plain words**: Researchers asked several large language models (the AI systems behind chatbots) to predict the Nasdaq-100 stock index every trading day for about 15 months, using models released before the test started so they could not have memorized the outcomes. The models mostly followed the latest price move, as if trends would continue, and the ranges they gave for where the index would land were too narrow. Overall, none of the setups beat a simple "tomorrow equals today" guess or a buy-and-hold strategy.
- **Why it matters**: It offers a careful way to test AI forecasts without look-ahead bias, a common flaw in backtests of language models on historical data. The finding that the models chase recent trends is relevant to anyone considering LLMs for market forecasting, though the text covers one index and one period, so generality is unclear.
- **Background needed**: - Large language model (LLM): an AI system trained on text that can produce forecasts when prompted.
- Look-ahead bias: accidentally using information that would not have been available at the time of the forecast; a "scramble test" is one way to check for it.
- Nasdaq-100: an index of about 100 large non-financial companies listed on the Nasdaq exchange.
- Point forecast and 80% interval: a best-guess value plus a range the forecaster expects the true value to fall in 80% of the time.
- Calibration: whether stated intervals cover outcomes as often as claimed (here they covered 57–67%, short of 80%).
- Momentum/extrapolation: predicting that recent moves continue.
- Buy-and-hold: simply holding an asset over the whole period, used as a benchmark. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked to read and forecast markets, but most evaluations score them on history the models may have memorized. We run a prospective test instead. Five LLMs, all released before the test period, forecast the Nasdaq-100 index every trading day from September 2, 2025, to November 23, 2026, giving point forecasts and 80% intervals 1, 5 and 21 trading days ahead. We vary the price history in the prompt (5, 20 or 60 days) and the framing (an anonymized series, the named index, or the named index with a time-gated news search tool), and we certify the absence of look-ahead with a scramble test. Across 32,527 forecasts, the models extrapolate. The one-day forecast loads positively on the latest daily return in 41 of 45 model-framing-window cells, whereas the realized coefficient is -0.083, and forecast errors are predictable from that return in 34 cells. The weights on past returns have a median half-life of 1.8 trading days that does not grow with the history shown (median elasticity -0.007): more history dilutes the latest return instead of lengthening memory. The stated 80% intervals cover 67%, 60% and 57% of outcomes at the three horizons. They follow a textbook $\pm 1.28\sigma\sqrt{h}$ rule centered on the extrapolated point, and none beats a zero-centered volatility interval on the interval score. No configuration beats a no-change forecast in squared error, directional accuracy is at chance, and no long-short rule beats buy-and-hold after accounting for sampling error. Forecasts from 5-day windows turn bearish a median of 5 trading days after market peaks; forecasts from 60-day windows take 21.

</details>

## Signal processing

### [Complementary-Set Peak-Sidelobe Waveform Design for Multiuser MIMO-ISAC](https://arxiv.org/abs/2612.05135)
*Matin Motavali-Bashi, Omid Rezaei, Mohammad Mahdi Naghsh et al.* · `eess.SP` · arXiv:2612.05135v1 · relevance 0.11

- **In one sentence**: The paper designs constant-modulus MIMO waveforms, using complementary sets of sequences, that jointly minimize radar peak sidelobe level while meeting symbol-level constructive interference constraints for multiuser downlink communication in an ISAC system.
- **In plain words**: The paper looks at a single set of radio signals that must do two jobs at once: detect objects by radar and carry data to several users. It aims to make the radar's unwanted echo "side ripples" as small as possible, while keeping the communication signal strong enough for each user to decode reliably. The authors report that using complementary sets of sequences reduces these side ripples substantially, and they describe the trade-off between radar clarity and communication reliability.
- **Why it matters**: Sharing one transmission between radar sensing and communication is a central idea for future wireless systems, so cleaner radar output without hurting data delivery is a practical concern. The text gives only the high-level claims, so its significance beyond this specific design method is not established here.
- **Background needed**: - ISAC (integrated sensing and communication): one hardware signal used for both radar and wireless data.
- MIMO: multiple antennas transmitting and receiving at once, allowing spatial beam shaping.
- Peak sidelobe level (PSL): the largest unwanted secondary peak in a radar's correlation output; lower means fewer false targets from weak echoes.
- Complementary sets of sequences: groups of coded signals whose side ripples cancel when summed, lowering overall sidelobes.
- Constant modulus: each transmitted signal element has the same power, as required by many amplifiers.
- Constructive interference: designing transmitted signals so that interference between symbols helps, not hurts, the receiver's decision.
- Majorization-minimization (MM): an iterative optimization method that repeatedly minimizes a simpler upper-bound function. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates peak sidelobe level (PSL) minimization for multiuser multiple-input multiple-output (MIMO) integrated sensing and communication (ISAC) systems using complementary sets of sequences (CSS). A set of constant-modulus MIMO waveforms is jointly designed for radar sensing and downlink data transmission. Specifically, the radar criterion combines the aperiodic correlation functions across consecutive pulses to exploit complementary sidelobe cancellation while accounting for both auto- and cross-correlations among the transmitted waveforms. Meanwhile, symbol-level constructive interference (CI) is incorporated to satisfy the communication requirements of multiple users. These requirements are jointly captured in a nonconvex waveform-design problem, which is addressed using an $\ell_p$-norm approximation of the complementary PSL, a squared-hinge penalty for CI constraint violations, and a majorization-minimization (MM) algorithm with closed-form updates of the unimodular waveform elements. Numerical results demonstrate substantial PSL reduction through complementary sidelobe cancellation and characterize the trade-off between radar sidelobe suppression and communication reliability.

</details>

### [Detection-Aware Beam Scheduling for Multi-Target Tracking in Phased-Array Radar Using Whittle-Index-Initialized Reinforcement Learning](https://arxiv.org/abs/2612.05786)
*Riajul Karim Chowdhury, Ahnaf Rashid Olee, Md. Asiful Islam* · `eess.SP` · arXiv:2612.05786v1 · relevance 0.10

- **In one sentence**: A detection-aware Whittle-index policy for single-beam phased-array radar dwell scheduling, with a permutation-equivariant set-attention scheduler initialized by imitation of the index and refined by PPO, evaluated in two simulated multi-target tracking scenarios.
- **In plain words**: A radar with one steerable beam has to keep several moving objects in track, but it can only look at one at a time, and a look can fail if the object is weakly lit by the beam, far away, or only roughly located. This paper models choosing which object to look at next as a scheduling problem and compares a calculated priority rule against a learned scheduler. In the simulations reported, the learned scheduler lost about 20% fewer tracks than the calculated rule with 16 targets, and it held more targets in track across all 15 trained policies tested.
- **Why it matters**: Radar resource scheduling is a practical problem with direct consequences for losing track of targets, and the paper reports that the learned gain appears to come from interactions among tracks rather than from each track alone. The results are simulation-only, so how far they transfer to real hardware is not established by the text.
- **Background needed**: - Phased-array radar: an antenna that steers its beam electronically, without moving parts.
- Dwell: one short period in which the beam looks at one target.
- Track: the running estimate of a target's position and velocity, with an uncertainty (covariance).
- Multi-armed bandit: a decision problem where one picks one of several options each step; "restless" means the options change even when not chosen.
- Whittle index: a per-item priority score used to approximate the best schedule for restless bandits.
- Monopulse: a method that estimates a target's direction from the difference between antenna signals; its pointing error is what the paper accounts for.
- Reinforcement learning and PPO (proximal policy optimization): training a policy by trial and reward; PPO is a standard, stable training method.
- Imitation initialization: first training the network to copy the index's choices, then refining it.
- Indexability: a technical condition under which Whittle indices are well defined; here checked numerically only. · level: research-level

<details><summary>Original abstract</summary>

A single-beam phased-array radar that tracks multiple targets must select one track to update at each dwell. A dwell may fail when the target lies in a low-gain direction, is at long range, or is poorly localized by its track, and repeated failures cause the track to be lost. We formulate dwell scheduling as a restless multi-armed bandit and derive a detection-aware Whittle index, in which the success probability of each dwell is computed from the element pattern, the radar equation, the monopulse pointing error implied by the track covariance, and the detector; indexability is verified numerically. We then initialize a permutation-equivariant set-attention scheduler by imitation of the index and refine it with proximal policy optimization (PPO). All schedulers are evaluated in a receiver-level simulation with in-phase and quadrature (I/Q) monopulse measurements, and in a second scenario that adds range-Doppler processing, clutter, data association, Swerling I targets, and mutual coupling. With 16 targets, the set-attention scheduler loses 20% fewer tracks than the detection-aware index, and all 15 policies trained for 12-20 targets hold more targets in track than the index. In the second scenario with 16 targets, it holds 0.25 more targets than the index. Neither per-track networks nor rollout on the index reproduces this gain, which indicates that it arises from interactions between tracks.

</details>

## Audio and speech

### [EduCS: A Mandarin-English Code-Switched Educational Corpus with IPA Annotations for Speech Generation](https://arxiv.org/abs/2612.05123)
*Chang Liu, Yuan-Jie Dong, Rui Song et al.* · `eess.AS` · arXiv:2612.05123v1 · relevance 0.09

- **In one sentence**: EduCS is a 1,456-hour Mandarin-English code-switched educational speech corpus with IPA phonetic annotations, built via a multimodal LLM-assisted pipeline and used to fine-tune two speech generation models (CosyVoice3 and dots.tts-soar) against TALCS.
- **In plain words**: Many people speak languages that mix Chinese and English within one sentence, and text-to-speech systems often struggle with that mixing. This paper releases a large set of recorded classroom-style lectures in which speakers switch between Mandarin and English, along with transcripts that include punctuation, spoken forms, and phonetic spellings of pronunciations. The authors report that training speech models on this data gave lower word error rates and higher naturalness ratings than training on a comparable existing dataset, TALCS, under matched data size and training budget.
- **Why it matters**: Code-switched speech is common in education and everyday life, yet few training resources cover it, so a corpus targeted at it could help speech generation for these settings. The text does not show how large the gains are or how the results hold beyond the authors' own evaluation sets, so the claims should be read as preliminary until independently checked.
- **Background needed**: - Text-to-speech (TTS): systems that turn written text into spoken audio.
- Code-switching: alternating between two languages within a conversation or sentence.
- Corpus: a large organized collection of recordings and transcripts used for training and testing.
- Speaker diarization: automatically working out who is speaking when in a recording.
- Automatic speech recognition (ASR): software that converts speech to text; used here to filter transcripts.
- IPA (International Phonetic Alphabet): a standard set of symbols for writing how words are pronounced.
- Word error rate (WER): share of words a recognizer gets wrong; lower is better.
- Fine-tuning: further training an existing model on a specific dataset. · level: research-level

<details><summary>Original abstract</summary>

This paper presents EduCS, a 1,456-hour Mandarin-English code-switched educational corpus for speech generation. To process long-form teaching recordings, we develop a pipeline that combines vocal extraction, speaker diarization, context-aware annotation with a multimodal large language model, and transcript filtering based on automatic speech recognition (ASR). The resulting transcripts preserve rich punctuation, actual spoken forms, and phonetic demonstrations using International Phonetic Alphabet (IPA) annotations. Moreover, we construct EduCS-eval and EduCS-eval-IPA to assess code-switched speech generation and IPA pronunciation accuracy, respectively. To evaluate EduCS, we fine-tune CosyVoice3 with discrete speech tokens and dots.tts-soar with continuous speech representations. Experimental results show improved code-switched intelligibility and naturalness on EduCS-eval. Under matched data duration and training budgets, fine-tuning on a subset of EduCS yields lower word error rates and higher naturalness preference than fine-tuning on TALCS. Besides, models fine-tuned on EduCS achieve substantially higher IPA pronunciation accuracy on EduCS-eval-IPA than the evaluated open-source TTS models that support English phoneme input.

</details>

### [Listen, Then Resynthesize: Streaming Target Speaker Extraction with Target-Aware Semantic Conditioning](https://arxiv.org/abs/2612.05293)
*Xu Li, Yanglin Zhang, Mingdong Yu et al.* · `eess.AS` · arXiv:2612.05293v1 · relevance 0.09

- **In one sentence**: A streaming generative target speaker extraction system that first transcribes the target speaker chunk by chunk with target-speaker ASR, then resynthesizes that speaker's speech with a codec language model conditioned on the recognized text and semantic features.
- **In plain words**: The paper tackles pulling one person's voice out of a recording where several people talk at once, doing so live as audio arrives rather than after the whole recording is available. The approach first transcribes the chosen speaker in small time slices, then regenerates that speaker's speech from the transcript and related features. On the Libri2Mix benchmark, the authors report better intelligibility than prior streaming generative methods at every chunk size tested, with perceptual quality they describe as comparable to offline generative models.
- **Why it matters**: Live separation of a single speaker matters for hearing aids, calls, and voice interfaces where delay must stay low. The text suggests the value lies in keeping speech understandable when only short audio context is available, though the summary does not establish real-world performance beyond the one benchmark.
- **Background needed**: - Target speaker extraction (TSE): isolating one known speaker's voice from a mix of voices, usually given a short enrollment clip.
- Streaming: processing audio in consecutive small chunks as it arrives, rather than the full recording at once.
- Chunk size: the length of each audio slice processed at a time (here 80 ms to 2 s); smaller chunks mean lower delay but less context.
- Automatic speech recognition (ASR): software that converts speech into text; target-speaker ASR transcribes only the chosen speaker.
- Codec language model: a model that generates compressed audio tokens, similar to how language models generate text tokens, which are then decoded back to sound.
- Generative vs. discriminative: generative models synthesize new speech rather than masking the mixture.
- Libri2Mix: a standard benchmark of two-speaker mixtures built from LibriSpeech audiobook recordings.
- First-packet latency: the delay before the first output audio appears. · level: research-level

<details><summary>Original abstract</summary>

Generative models have advanced target speaker extraction (TSE), but most condition on the entire input speech and are unsuitable for streaming. With limited context, existing streaming TSE models lose intelligibility and perceptual quality as the chunk shrinks. We propose a streaming generative TSE architecture that integrates target-speaker automatic speech recognition (TS-ASR) to provide reliable semantic conditioning. A TS-ASR model transcribes the target speaker chunk by chunk, and a codec language model generates the target speech frame by frame from the recognized text, target-aware semantic features of the TS-ASR model, and mixture codec tokens. A single model supports chunk sizes from 80 ms to 2 s and offline inference. On Libri2Mix, it outperforms prior streaming generative TSE in intelligibility at every chunk size, with perceptual quality comparable to offline generative models, and runs in real time with low first-packet latency on one GPU. Our code and models are available at https://github.com/AmphionTeam/Listen-Then-Resynthesize.

</details>

## Control systems

### [Learning-based predictive control of the cooling system of a large business center](https://arxiv.org/abs/2612.06214)
*Enrico Terzi, Tommaso Bonetti, Danilo Saccani et al.* · `eess.SY` · arXiv:2612.06214v1 · relevance 0.17

- **In one sentence**: A learning-based model predictive control scheme is designed for the cooling plant of a large commercial center, using neural-network and classical dynamic models identified from data and tested on a grey-box simulation of the plant against the current baseline controller.
- **In plain words**: This paper looks at how to control the cooling system of a big business and shopping complex, where demand, water flow through a large pipe network, and cooling units added by outside parties are hard to describe with physics equations alone. The authors learned a model of the system from operating data, comparing several model types and picking the neural networks that predicted best on held-out data. They then built a controller that decides when to switch each cooling unit on or off, and tested it on a partly physics-based simulation of the plant, where it showed significant potential improvements over the existing controller.
- **Why it matters**: Cooling large buildings uses a lot of energy, so better control can matter in practice. The approach is meant to need only high-level prior knowledge, so it may be replicable on similar systems, but the evidence here is a simulation test, not a deployment on the real plant, so the size of the gains in practice is uncertain.
- **Background needed**: - Model predictive control (MPC): a controller that repeatedly uses a model of the system to forecast its behaviour and choose the best control actions over a short horizon.
- System identification: building a mathematical model of a system from measured input and output data rather than from physical laws.
- ARX and Output Error models: classical linear models that relate past inputs and outputs to future outputs.
- Neural networks (ESN, LSTM): flexible learned models; echo state networks use a fixed random internal network, while LSTMs are trained recurrent networks designed to capture longer-term patterns in sequences.
- Grey-box model: a model that combines physics-based structure with parts fitted from data.
- Boolean inputs: on/off control decisions, which make the optimisation harder than continuous adjustments.
- Validation dataset: data held back from model fitting to test how well the model predicts new situations. · level: research-level

<details><summary>Original abstract</summary>

This paper describes the design of an advanced control algorithm for the cooling system of a large business and commercial center. This complex system comprises phenomena that are difficult to model with physical principles, such as the demand of the users, heat transport phenomena in a large and complex pipe network, and the behaviour of cooling elements installed by third parties. Motivated by these features, a learning-based model predictive control (MPC) approach is proposed in this paper. The data-driven procedure requires only high-level prior information, making it is easy to implement and to replicate on similar systems. Specifically, to derive a dynamic model of the plant, a comparison among AutoRegeressive eXogenous (ARX), Output Error (OE), Echo State Networks (ESN) and Long Short Term Memory (LSTM) neural networks has been performed. The latter have been eventually selected in view of their higher predictive performance on a validation dataset. Then, an output feedback MPC scheme has been designed to cope with the nonlinearity of the model and the presence of boolean control inputs, corresponding to the on/off switching of the cooling units. The resulting MPC algorithm has been tested on a grey-box model of the system, showing significant potential improvements with respect to the baseline controller currently employed.

</details>

### [How and Why to Train Your Control Barrier-Value Function](https://arxiv.org/abs/2612.06244)
*Manuel Hess, Matthew Kim, Dylan Hirsch et al.* · `eess.SY` · arXiv:2612.06244v1 · relevance 0.16

- **In one sentence**: The paper proposes learning Control Barrier-Value Functions (CBVFs) with finite-horizon reinforcement learning, then freezing them at a chosen time to build a time-invariant safety filter that tolerates learning errors and slack relaxation.
- **In plain words**: Safety filters are add-ons that override a robot's commands when they would lead to a collision. Learned versions of these filters can fail to find a valid command when the learned safety function is slightly wrong, and loosening the rules to avoid this can let the system drift toward an obstacle. This paper proposes learning a richer safety function, a Control Barrier-Value Function, with reinforcement learning, and then fixing it at a chosen time so it can be used as a steady filter.
- **Why it matters**: Safety filters are a common way to add guarantees on top of learned controllers, so reducing the trade-off between feasibility and safety matters for them. The text reports a simple Dubins car example and experiments on systems with up to 16 states, but it does not establish how the method compares beyond those tests, so its broader significance is uncertain.
- **Background needed**: - Safety filter: a layer that minimally changes a controller's commands to keep a system safe.
- Control Barrier Function (CBF): a function whose sign indicates whether the system is in the safe region; keeping it nonnegative keeps the system safe.
- Quadratic Program (QP): an optimization problem solved at each moment to pick the closest safe command; it can have no solution (be infeasible).
- Slack: a tolerance added to a safety rule so the optimization always has a solution, at the cost of possibly weaker safety.
- Hamilton-Jacobi reachability: a method that computes the set of states from which safety can be guaranteed.
- Reinforcement learning (RL): learning control behavior by trial and reward.
- Finite-horizon vs. time-invariant: a value computed over a fixed time window yields time-dependent results; freezing it at one time gives a fixed function usable at all times. · level: research-level

<details><summary>Original abstract</summary>

Approximation errors in learned Control Barrier Functions (CBFs) can make the Quadratic Program (QP) of a safety filter infeasible. Relaxing the barrier condition with a slack improves feasibility, but it can allow the system to drift towards an obstacle. Typical methods combining Hamilton-Jacobi reachability and Reinforcement Learning (RL) produce CBFs that are particularly vulnerable to this tradeoff, as they lack recovery guarantees outside of the certified set. In this work, we propose to use RL to instead learn Control Barrier-Value Functions (CBVFs), which we show are able to ease this trade-off thanks to desirable recovery properties. However, because the Bellman Equation for CBVFs does not contract, we solve it with finite-horizon RL, producing a time-dependent value function. To obtain a time-invariant safety filter, we then freeze the learned value function at a time selected using empirical residuals. We also derive how much padding around the obstacle is needed for safety given some slack and an upper bound on the learning error. We first study a simple Dubins car example to illustrate how learning CBVFs alleviates this slack-drift trade-off. Further experiments on systems with up to 16 states demonstrate scalability and competitive performance compared with existing approaches.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 33 | 33 | 2 |
| Differential geometry | 32 | 32 | 2 |
| Partial differential equations | 52 | 52 | 2 |
| Harmonic analysis | 38 | 38 | 2 |
| Complex analysis | 6 | 6 | 2 |
| Operator algebras and spectral theory | 15 | 15 | 2 |
| Algebra | 34 | 34 | 2 |
| Representation theory | 23 | 23 | 2 |
| Number theory | 35 | 35 | 2 |
| Algebraic geometry | 19 | 19 | 2 |
| Topology | 33 | 33 | 2 |
| Dynamical systems | 22 | 22 | 2 |
| Combinatorics | 69 | 69 | 2 |
| Numerical analysis | 19 | 19 | 2 |
| Logic and foundations | 7 | 7 | 2 |
| Mathematical physics | 42 | 42 | 2 |
| Optimization and control | 33 | 33 | 2 |
| Statistics theory | 17 | 17 | 2 |
| Statistical methods and applications | 50 | 50 | 2 |
| AI industry news | 49 | 44 | 5 |
| Model architectures and training | 66 | 66 | 2 |
| Machine learning theory | 14 | 14 | 2 |
| Large language models | 74 | 74 | 2 |
| Computer vision | 247 | 247 | 2 |
| Reinforcement learning | 36 | 36 | 2 |
| AI safety and alignment | 44 | 44 | 2 |
| Interpretability | 4 | 4 | 2 |
| AI for mathematics | 13 | 13 | 2 |
| Robotics and embodied AI | 127 | 127 | 2 |
| Security and cryptography | 66 | 66 | 2 |
| Algorithms and complexity | 49 | 49 | 2 |
| Programming languages and formal methods | 54 | 54 | 2 |
| Systems and networking | 37 | 37 | 2 |
| Human-computer interaction | 25 | 25 | 2 |
| Information theory | 28 | 28 | 2 |
| High-energy theory and gravity | 96 | 96 | 2 |
| Statistical physics | 33 | 33 | 2 |
| Condensed matter | 76 | 76 | 2 |
| Particle physics | 62 | 62 | 2 |
| Nuclear physics | 17 | 17 | 2 |
| Quantum information and computing | 108 | 108 | 2 |
| Optics and atomic physics | 41 | 41 | 2 |
| Fluids and plasma | 18 | 18 | 2 |
| Biological physics | 6 | 6 | 1 |
| Climate, atmosphere and Earth | 15 | 15 | 2 |
| Cosmology | 27 | 27 | 2 |
| Galaxies | 49 | 49 | 2 |
| Exoplanets and planetary science | 16 | 16 | 2 |
| High-energy astrophysics | 31 | 31 | 2 |
| Stars and the Sun | 35 | 35 | 2 |
| Chemical physics | 14 | 14 | 2 |
| Materials science | 41 | 41 | 2 |
| Soft matter and polymers | 14 | 14 | 2 |
| AI for chemistry and materials | 14 | 14 | 2 |
| Biochemistry | 38 | 33 | 2 |
| Pharmacology and drug discovery | 18 | 13 | 1 |
| Computational and systems biology | 213 | 208 | 2 |
| Neuroscience | 186 | 180 | 2 |
| Genetics and genomics | 68 | 64 | 2 |
| Cell and molecular biology | 115 | 109 | 2 |
| Immunology and microbiology | 141 | 135 | 2 |
| Cancer biology | 56 | 50 | 2 |
| Ecology and evolution | 118 | 112 | 2 |
| Plant biology | 45 | 39 | 2 |
| Bioengineering and synthetic biology | 58 | 52 | 2 |
| Mathematical biology (arXiv) | 14 | 14 | 2 |
| Epidemiology | 27 | 22 | 2 |
| Infectious diseases | 16 | 13 | 2 |
| Public and global health | 17 | 14 | 2 |
| Psychiatry and neurology | 35 | 29 | 2 |
| Oncology | 6 | 5 | 1 |
| Health informatics and medical AI | 12 | 7 | 2 |
| Econometrics and applied economics | 9 | 9 | 2 |
| Economic theory | 7 | 7 | 2 |
| Game theory and algorithmic economics | 15 | 15 | 2 |
| Mathematical finance | 5 | 5 | 2 |
| Financial markets | 8 | 8 | 2 |
| Signal processing | 29 | 29 | 2 |
| Audio and speech | 13 | 13 | 2 |
| Control systems | 30 | 30 | 2 |

<!-- {% endraw %} -->
