# Research digest · 2026-12-04
<!-- {% raw %} -->

New papers posted from about 2026-12-03 to 2026-12-04 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[A proof of the Ota-Sanka conjecture on Hamilton cycles](https://arxiv.org/abs/2612.05315)** (Combinatorics): The paper is about when a network of points and links can be traveled in a single loop that visits every point exactly once (a Hamilton cycle). It concerns a specific family of networks, called 2K_2-free graphs, and asks how robust a network must be, measured by "toughness" (how much it falls apart when you remove some points), to guarantee such a loop. The authors show that a toughness of 3/2 is enough for this family, which settles a conjecture by Ota and Sanka.
- **[Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927)** (Computer vision): The paper addresses how to generate new views of a scene at high resolution (2K) from a few input photos, quickly and without expensive 3D reconstruction. The authors use a rough, low-resolution 3D shape to anchor detailed appearance features at shared 3D points, then apply a single-pass refinement network that pulls fine details from the source photos. According to the text, this yields state-of-the-art results on three benchmarks while keeping rendering fast.
- **[Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223)** (Model architectures and training): The paper studies how a type of AI model that learns from video, called JEPA, improves as you make it bigger and feed it more data. The authors trained models ranging from about 5.5 million to just over 1 billion parameters on roughly 170,000 hours of video. They report that lower test loss tracks better results on image, video and robot-manipulation tasks, and that the models use data efficiently, with extra compute best spent mostly on making the model larger.

## Probability

### [Tractable Schr\"odinger equations for sparse bicausal optimal transport](https://arxiv.org/abs/2612.05303)
*Linn Engstr\"om, Sigrid K\"allblad* · `math.OC` · arXiv:2612.05303v1 · relevance 0.26

- **In one sentence**: The paper gives a low-dimensional form of the Schrödinger equations for entropy-regularized bicausal optimal transport, shows a Markovization-type reduction to a sparse family of entropic problems, and derives a matching entropic dual whose optimizers satisfy these reduced equations.
- **In plain words**: The paper studies a way of moving probability mass from one multi-step process to another while respecting timing rules, where the information available at each step cannot depend on the future. Such multi-period problems become very hard to compute as the number of steps grows, which is the "curse of dimensionality." The authors show that, with an added entropy penalty, these problems can be rewritten as a sparser family of problems with simpler equations.
- **Why it matters**: The text claims a reduction from high-dimensional to low-dimensional equations for a computationally hard class of problems, which may matter for applications that need to model time-ordered information, such as stochastic control or mathematical finance. The text does not report numerical experiments or computational benchmarks, so the practical gain is not shown here.
- **Background needed**: - Optimal transport: finding the cheapest way to reshape one probability distribution into another.
- Causal / bicausal constraints: the coupling must respect time order, so information at each step cannot depend on later outcomes; "bi" means this holds in both directions.
- Entropy regularization: adding a penalty for spreading probability out, which makes the problem smoother and easier to solve numerically.
- Schrödinger equations (here): the equations characterizing optimal solutions of entropy-regularized transport, analogous to a system of coupled functions that encode the answer.
- Markovization: showing that a non-Markov problem can be replaced by one where only the current state matters.
- Duality: a companion optimization problem whose value matches the original; its solutions reveal the structure of the original.
- Sparsity: most possible transitions are excluded, so the problem involves far fewer variables. · level: research-level

<details><summary>Original abstract</summary>

We consider a class of entropy regularized bicausal optimal transport problems and give a low-dimensional version of their Schr\"odinger equations. Such multiperiod problems typically suffers from the curse of dimensionality, but by providing a Markovization-type of result we show how they can be identified with a new family of entropy regularized problems, which are sparse. By modifying the classical duality arguments for constrained optimal transport to suit our sparse setting, we show how these structures translate to the dual side, giving rise to a novel entropic dual problem whose optimal solutions are characterized by low-dimensional bicausal Schr\"odinger equations.

</details>

### [Quantitative Kac's particle approximation for the Landau equation with Coulomb interactions](https://arxiv.org/abs/2612.05077)
*Xuanrui Feng, Zhenfu Wang* · `math.AP` · arXiv:2612.05077v1 · relevance 0.18

- **In one sentence**: The paper proves quantitative propagation of chaos, via relative entropy estimates and a new coercivity bound on the dissipation functional, for Kac's conservative N-particle system approximating the 3D spatially homogeneous Landau equation with Coulomb interactions, both on finite time intervals and uniformly in time.
- **In plain words**: This paper is about a large system of randomly colliding particles, such as gas molecules, and whether its overall behaviour matches a smooth continuum equation as the number of particles grows. The authors give a quantitative measure of how close the two are, for particles that interact through Coulomb (electric-charge-like) forces. They also extend this to long times, not just a fixed window.
- **Why it matters**: Deriving a continuum kinetic equation from particle dynamics with Coulomb forces was previously not done quantitatively, according to the authors, so the result fills a known gap in the mathematical theory of plasmas and gases. It may matter for future work on numerical particle simulations of such systems, though the text does not say so directly.
- **Background needed**: - Propagation of chaos: the idea that in a large system of interacting particles, any small group of particles behaves almost independently, with the same law as a single particle in a mean-field limit.
- Kac's particle system: a simple random model of pairwise collisions between many particles, used as a stand-in for a gas.
- Landau equation: a continuum equation describing how the velocity distribution of charged particles in a plasma evolves through many small (grazing) Coulomb collisions.
- Coulomb interaction: a long-range inverse-square force, like electrostatic attraction or repulsion.
- Relative entropy: a measure of how different two probability distributions are; smaller means closer.
- Fisher information and dissipation: quantities measuring how fast entropy decreases; coercivity means the dissipation is bounded below in a useful way.
- Quantitative vs qualitative: quantitative results give explicit rates or bounds on the error, not just that it goes to zero. · level: research-level

<details><summary>Original abstract</summary>

We prove quantitative propagation of chaos for Kac's conservative particle approximation of the three-dimensional spatially homogeneous Landau equation with Coulomb interactions. This is the first quantitative mean-field derivation of the Landau equation with Coulomb interactions from stochastic particle systems. We estimate the relative entropy of the joint law of Kac's system with respect to the tensorized Landau solution on any finite time interval. Combining this estimate with a relaxation-to-Maxwellian result, we also obtain uniform-in-time quantitative propagation of chaos. The main novelty is a new coercivity estimate for the relative entropy dissipation functional. On configurations whose empirical moments are close to those of the Landau solution, the dissipation functional controls a weighted projected Fisher information functional. This enables us to use the dissipation to control the singular correlation terms. For the large-velocity estimates, we also derive uniform-in-time logarithmic derivative estimates for the Landau equation using the Bernstein method.

</details>

## Differential geometry

### [Local entropy and pseudolocality for complete Ricci flows](https://arxiv.org/abs/2612.05623)
*Shaochuang Huang, Zhuo Peng* · `math.DG` · arXiv:2612.05623v1 · relevance 0.17

- **In one sentence**: The paper extends Wang's local-entropy pseudolocality theorem to arbitrary complete Ricci flows with no a priori curvature bound, via weighted conjugate-heat-equation estimates and a Harnack inequality for local entropy minimizers.
- **In plain words**: Ricci flow is a way of smoothly reshaping a curved space over time, and pseudolocality results say that if a small region starts out nearly flat in a suitable measured sense, it stays well-behaved for a while. This paper shows such a result holds for any smooth complete flow, without assuming in advance that the curvature is bounded. The authors do this by combining earlier energy and entropy estimates with a local entropy method, and they also prove a local version under Ricci curvature and injectivity radius bounds on an initial ball.
- **Why it matters**: Pseudolocality is a key tool for controlling singularities in Ricci flow, which was central to Perelman's proof of the Poincaré conjecture. The text states that the removal of the curvature assumption makes the Perelman and Tian–Wang pseudolocality theorems hold in full generality; the wider consequences beyond that are not described in the text.
- **Background needed**: - Ricci flow: a process that evolves a metric (a way of measuring distances) on a curved space over time, smoothing out its curvature.
- Complete flow: a flow on a space with no missing edges or boundary, so distances can be followed everywhere.
- Pseudolocality: a principle that a small region which is nearly flat at the start keeps good geometry for a short time.
- Local entropy: a weighted, scale-dependent quantity measuring how spread out the geometry is on a ball; small values indicate near-flatness.
- Conjugate heat equation: a backward-in-time diffusion equation used as a weighting tool in these arguments.
- Harnack inequality: a differential inequality bounding how a solution can change in time; here used for local entropy minimizers.
- Curvature, volume ratio, injectivity radius: standard measures of how bent, how filled, and how "non-self-overlapping" a region is. · level: research-level

<details><summary>Original abstract</summary>

We extend Wang's pseudolocality theorem to arbitrary smooth complete Ricci flows without any a priori curvature bound on the flow, by combining the energy and entropy estimates from our earlier work on global pseudolocality with his local entropy method. A lower bound sufficiently close to zero for the local entropy of the initial metric on suitable balls and scales gives curvature, volume ratio and injectivity radius estimates on the corresponding evolving balls. The main analytic step is to establish weighted versions of our estimates for the conjugate heat equation and use them to prove Wang's differential Harnack inequality for local entropy minimizers under a scalar curvature lower bound. We remove the scalar curvature assumption by shifting the initial time and comparing local entropies uniformly over the relevant scales. In particular, the pseudolocality theorems of Perelman and of Tian and Wang hold in this generality. We also obtain a local version of our earlier theorem under lower bounds for the Ricci curvature and the injectivity radius on an initial ball.

</details>

### [Complete post-Lie algebra structures for general $c$-step nilpotent Lie algebras](https://arxiv.org/abs/2612.06089)
*Jonas Der\'e, Marcos Origlia* · `math.DG` · arXiv:2612.06089v1 · relevance 0.14

- **In one sentence**: The paper gives an exact determinant criterion for when a post-Lie algebra structure on a pair of Lie algebras (with the second one nilpotent) comes from a simply transitive affine group action, and applies it to classify examples, completing the dimension-4 case.
- **In plain words**: The paper studies a question about how one symmetry group can act on another space in a very orderly way: a rule that moves every point to every other point exactly once, using only straight-line-like "affine" motions. Such actions are encoded algebraically by a structure called a post-Lie algebra, but not every such algebraic structure comes from a real action, and those that do are called complete. The authors give a test for completeness, phrased as whether a certain matrix built from the algebra's data has nonzero determinant, and use it to find examples.
- **Why it matters**: It settles completeness for a broad family of nilpotent Lie algebras and finishes the classification in dimension 4, which makes the picture more definitive. The text does not say how far the criterion reaches beyond these cases, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Lie group: a continuous group of symmetries, such as rotations or translations, that is also a smooth manifold.
- Lie algebra: the linear-algebra object attached to a Lie group, capturing its infinitesimal structure via a bracket operation.
- Affine action: a group acting on a space by maps that preserve straight lines and ratios (translations plus linear maps).
- Simply transitive action: the group acts so that any point can be sent to any other by exactly one group element.
- Post-Lie algebra: an algebraic structure pairing two Lie algebras that encodes such affine actions.
- Nilpotent Lie algebra: one whose brackets eventually vanish after repeated bracketing; "c-step" refers to how many times one must bracket before reaching zero.
- Determinant: a single number computed from a square array of numbers; it is zero exactly when the array is not invertible.
- Bernoulli numbers: a classical sequence of rational numbers that appears in the paper's explicit formulas. · level: research-level

<details><summary>Original abstract</summary>

A simply transitive affine action $\rho: G \to \Aff(H)$ between connected Lie groups $G$ and $H$ induces a post-Lie algebra structure on the corresponding pair of Lie algebras $(\ggo,\hgo)$. As not every post-Lie algebra structure occurs in this way, the ones that do are called complete. In this paper, we characterize completeness in terms of the product itself for post-Lie algebra structures with $\hgo$ a nilpotent Lie algebra. This extends previous results concerning on the one hand only nilpotent Lie algebras $\ggo$ and on the other hand only Lie algebras $\hgo$ of nilpotency class at most two. The exact criterion characterizes completeness in terms of the determinant of an explicit map constructed from the right multiplication maps of the post-Lie algebra structure and the Lie bracket of $\hgo$, whose coefficients are given by Bernoulli numbers. We then apply this criterion to describe examples of complete post-Lie algebra structures. In particular, we complete the description in dimension $4$.

</details>

## Partial differential equations

### [Blow-up for semiilinear wave equations of spatial derivatives with spatial weights in high dimensions](https://arxiv.org/abs/2612.05865)
*Zachary Maeder-Wolland, Hiroyuki Takamura* · `math.AP` · arXiv:2612.05865v1 · relevance 0.19

- **In one sentence**: The paper extends a known upper bound on the lifespan of energy solutions to semilinear wave equations with spatial derivatives and spatial weights from one space dimension to higher dimensions, using a test-function method.
- **In plain words**: The paper studies how long a solution to a certain wave-type equation can stay well-behaved before it blows up, meaning it grows without bound in finite time. The equation involves spatial derivatives and spatial weights, and the authors ask how short this lifespan can be. The text says a one-dimensional version was already settled, and this work extends that estimate to spaces of more than one dimension.
- **Why it matters**: Upper bounds on lifespan show how quickly nonlinear waves can break down, which matters for judging when such models stay meaningful. The text does not say how broad the impact is beyond extending the one-dimensional result, so the wider significance is unclear from this abstract alone.
- **Background needed**: - Wave equation: a PDE describing how disturbances propagate, such as vibrations or waves in a medium.
- Semilinear: the nonlinear term depends on the solution but not on its derivatives in a fully nonlinear way.
- Blow-up and lifespan: a solution blows up if it becomes unbounded in finite time; the lifespan is the time before this happens.
- Spatial weights: factors depending on position that modify the size of terms in the equation.
- Energy solution: a weak solution with finite energy, which is the natural class for these problems.
- Dimension: the number of spatial coordinates; the paper moves from one dimension to higher ones.
- Test-function method: a technique that multiplies the equation by a carefully chosen function and integrates to derive a contradiction. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the upper bound of the lifespan of energy solutions of the initial value problems for semilinear wave equations with spatial derivatives and spatial weights. Following Rammaha (1995), one-dimensional case was recently obtained by Ren, Lai, Sasaki and Takamura (2026) with its sharpness. Here we extend such a result to higher dimensional case. Our method is based on a special choice of the test function in the weak form of the solution which has been developed by Mitidieri and Pokhozhaev (2001), Yordanov and Zhang (2006), Ikeda, Sobajima and Wakasa (2019).

</details>

### [Smoothing estimates for hyperbolic partial differential equations with complex characteristics and Fourier integral operators](https://arxiv.org/abs/2612.05261)
*Duv\'an Cardona* · `math.AP` · arXiv:2612.05261v1 · relevance 0.17

- **In one sentence**: The paper proves local smoothing estimates in the sense of Sogge for hyperbolic PDEs with complex characteristics and for Fourier integral operators with complex-valued phases on 2D (and odd-dimensional) manifolds, using Melin–Sjöstrand calculus, Guth–Wang–Zhang-style L^4 square-function bounds, and a new local-to-global argument.
- **In plain words**: This is a research paper on how waves governed by certain partial differential equations spread out and smooth over space and time. The authors study equations whose "characteristics" (the paths along which waves travel) are complex rather than real, which is a harder setting. They prove smoothing bounds, which limit how much the wave's size can concentrate, and extend them from local regions to the whole space.
- **Why it matters**: Extending local smoothing results from real to complex characteristics broadens a well-studied area of harmonic analysis and wave equations. The text also mentions applications to an oblique derivative problem of Poincaré, but the abstract gives no details on how far these results reach beyond the stated settings.
- **Background needed**: - Partial differential equations (PDEs): equations describing how quantities like waves change in space and time.
- Hyperbolic PDE: a class of wave-type equations; "characteristics" are the curves along which information travels.
- Complex characteristics: travel paths that involve complex numbers, which go beyond ordinary real-valued wave propagation.
- Fourier integral operators (FIOs): operators that move wave-like functions in a controlled way; "phases" are the functions that encode this motion.
- Local smoothing estimates (Sogge): inequalities bounding how much waves gain smoothness after propagating for a while, measured in L^p norms (a way of measuring the size of a function).
- Dimension d and parity: results are proven for d=2 and discussed for odd d.
- Decoupling and square-function estimates: standard harmonic-analysis tools used in the proofs. · level: research-level

<details><summary>Original abstract</summary>

We prove {\it local smoothing estimates} in the sense of Sogge for hyperbolic partial differential equations with complex characteristics on smooth manifolds of dimension \(d=2\). The case where $d$ is odd is also discussed. Our results extend to the setting of FIOs with complex-valued phases previous results known for real canonical relations. In both cases, for real-valued and in complex-valued phases, assumptions of compact support on the symbol are not required in space. Our analysis is motivated by fundamental results in the field as the two-dimensional local smoothing estimate of Guth, Wang, and Zhang, together with its variable-coefficient analogue established by Gao, Liu, Miao, and Xi for Fourier integral operators. The analysis is based on the calculus of Fourier integral operators with complex phases developed by Melin and Sj\"ostrand. In particular, we obtain local smoothing estimates for parametrices associated with the {\it oblique derivative problem of Poincar\'e} and also for hyperbolic partial differential equations having {\it complex characteristics}. Our method for $d=2$ follows the approach by Guth, Wang, and Zhang of obtaining the corresponding $L^4$-estimate for the {\it Cordoba square function operator}. For $d$ odd, the analysis is reduced to previous results obtained by Beltr\'an, Hickman, and Sogge's extension of the {\it decoupling estimate} due to Bourgain and Demeter. A new {\it local-to-global} method on Lebesgue spaces $L^p$ to extend these local boundedness properties to global smoothing estimates is introduced in order to remove assumptions of compactness of the spatial support of the symbol. Several examples and applications are consistently discussed.

</details>

## Harmonic analysis

### [Sharp Herz conditions and optimal weight dependence for Fourier multipliers on matrix-weighted Besov spaces](https://arxiv.org/abs/2612.04924)
*Tengfei Bai, Pengfei Guo, Jingshi Xu* · `math.FA` · arXiv:2612.04924v1 · relevance 0.19

- **In one sentence**: The paper gives sharp Herz-space conditions, and the optimal dependence on the A_p characteristic, for boundedness of scalar Fourier multipliers acting on matrix-weighted homogeneous Besov spaces for all 0<p<∞.
- **In plain words**: The paper studies when a filter-like operation on signals, one that rescales their frequency content, keeps a family of smoothness-and-size measurements under control even when the measurements are weighted by a matrix that varies across space. The authors state conditions that are checked on the kernel of the filter, which is measured in Herz spaces. They report how sharp the decay requirement is, what range of summability is optimal at the critical decay, and how the bound scales with the weight's A_p characteristic, with powers 1/p and 2/p in different regimes.
- **Why it matters**: Sharp, checkable conditions and optimal constants for multipliers on weighted function spaces matter for the analysis of partial differential equations and wavelet-type methods where weights vary. The text does not indicate applications beyond this area, so any wider connection is uncertain.
- **Background needed**: - Fourier multiplier: an operator that multiplies the Fourier transform of a function by a fixed symbol m, acting like a frequency filter.
- Besov space: a scale of function spaces measuring smoothness (index alpha), integrability (index p) and fine summability over dyadic frequency shells (index q).
- Matrix weight W in the A_p class: a matrix-valued weight controlling how vectors are measured in space; A_p is a stability condition, and [W]_{A_p} is its size constant.
- Herz space K_u^{s,t}: a space describing a function's integrability near the origin (u), decay at infinity (s), and summability over annuli (t).
- Reverse Hölder exponent: a number quantifying how well a weight can be integrated over sets, used to control the decay threshold.
- Sharpness: showing a condition or exponent cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

We establish boundedness of Fourier multipliers $T_m\vec f=(m\widehat{\vec f})^\vee$, with bounded scalar symbols $m$, on homogeneous matrix-weighted Besov spaces $\dot B_p^{\alpha,q}(W)$, where $0<p<\infty$, $0<q\leq\infty$, $\alpha\in\mathbb R$ and $W\in\mathcal A_p$. Our conditions measure the localized inverse Fourier transforms of $m$ in Herz spaces $K_u^{s,t}$, where $u$ measures kernel integrability, $s$ measures decay, and $t$ measures summability over annuli. We determine the sharp decay threshold $s$ in terms of $u$ and the dimensions and directional reverse H\"older exponents of the weight. At critical decay, we determine the optimal range of $t$. We also determine the optimal dependence on $[W]_{\mathcal A_p}$. For $0<p<\infty$, we obtain the power $1/p$, sharp for matrix sizes at least three, under $\mathcal K_\infty^{n/\min\{1,p\},\min\{1,p\}}[m]<\infty$, and the optimal power $2/p$ under $\mathcal K_u^{n/\min\{1,p\},\infty}[m]<\infty$ for finite $u$.

</details>

### [The sharp fixed-point threshold for uniformly Lipschitzian maps on Hilbert and CAT(0) spaces](https://arxiv.org/abs/2612.05799)
*Ma Yicen* · `math.FA` · arXiv:2612.05799v1 · relevance 0.11

- **In one sentence**: The paper settles the Goebel–Kirk problem by showing that a uniform Lipschitz bound below π/2 on all iterates guarantees a fixed point for self-maps of bounded closed convex sets in Hilbert space (with Baillon's example showing sharpness), and extends related fixed-point and retraction results to CAT(0) spaces and mean nonexpansive maps.
- **In plain words**: The paper studies when a map that moves points around a bounded, closed, convex region must leave at least one point where it is. It finds the exact cutoff on how much the map may stretch distances, across all its repeated applications, for a fixed point to be guaranteed in Hilbert space. The authors also extend parts of this to more general curved spaces and to a class of "averaging" maps, and they state that the cutoff is attained by a known counterexample.
- **Why it matters**: It answers a question that has been open for decades in metric fixed-point theory, so it matters to specialists in that area. Its links to wider fields such as geometric group theory, optimization, and nonlinear analysis are not spelled out in the text, so I cannot say how far it reaches beyond this area.
- **Background needed**: - Fixed point: a point x with T(x) = x, where T is a map from a set to itself.
- Lipschitz constant: the largest factor by which a map can stretch distances; Lip(T^n) bounds how much the n-fold iterate stretches them.
- Hilbert space: a complete inner-product space, the infinite-dimensional analogue of Euclidean space, where angles and lengths behave as in ordinary geometry.
- Bounded closed convex set: a region with a finite size that contains its boundary and the straight segment between any two of its points.
- CAT(0) space: a curved metric space in which triangles are no fatter than their Euclidean counterparts; a generalization of nonpositively curved spaces.
- Invariant mean: a way of averaging bounded functions that is unchanged by the group or semigroup action; used here to control the spread of orbits.
- Retraction: a map onto a subset that leaves the subset's points fixed.
- Goebel–Kirk problem: the open question of the exact stretching threshold for fixed points of uniformly Lipschitz maps. · level: research-level

<details><summary>Original abstract</summary>

We resolve the Goebel--Kirk problem of determining the sharp fixed-point threshold for uniformly Lipschitzian mappings in real Hilbert spaces. Every self-map $T$ of a nonempty bounded closed convex subset of such a space has a fixed point if $\sup_{n\geq 1}\operatorname{Lip}(T^n)<\pi/2$. Baillon's fixed-point-free example attains the threshold. The proof uses an angular estimate to decrease the variance of invariant means. Its metric form gives the same threshold for semigroup actions on bounded complete CAT(0) spaces when the semigroup admits a left invariant mean on all bounded functions. We construct a H\"older retraction onto the common fixed-point set and bound the distance to that set by the root-mean-square displacement of an orbit. We also prove fixed-point existence for mean nonexpansive mappings with any positive first weight on bounded closed convex subsets of uniformly convex Banach spaces or of complete CAT(0) spaces. In the CAT(0) case the orbit barycenter defines a nonexpansive retraction.

</details>

## Complex analysis

### [CNED sets and Sobolev removability](https://arxiv.org/abs/2612.05424)
*Dimitrios Ntalampekos* · `math.CV` · arXiv:2612.05424v1 · relevance 0.06

- **In one sentence**: The paper characterizes compact Sobolev-removable sets in R^n as exactly the CNED sets, and uses this with recent OpenAI results to show that conformal removability, CNED, and W^{1,2}-removability coincide for compact planar sets.
- **In plain words**: The paper studies which small sets can be ignored when you are working with smooth-ish functions or shapes on a region. It proves that a compact set is "removable" for a certain class of functions exactly when it is "countably negligible for extremal distances," a measurement-based condition. For flat (planar) compact sets, it shows that three related notions of removability all coincide.
- **Why it matters**: It settles a problem the author had posed and ties together several separate notions of removability in complex analysis. The text does not discuss applications beyond this field, so its wider significance is uncertain.
- **Background needed**: - Compact set: a closed, bounded set in R^n (for example a curve or a Cantor-type dust).
- Removable set: a set that does not affect whether a function's defining property extends across it.
- Sobolev space W^{1,n}: functions whose values and first derivatives are integrable, with a power-n control on the gradient.
- Conformal map: a angle-preserving map of the plane, the basic object of complex analysis.
- Extremal distance: a conformally invariant way of measuring how far apart two sets are, via the best possible "flow" between them.
- Countably negligible: a set that is small in the sense that a countable union of such sets adds no measurable effect for extremal distance.
- Totally disconnected: a set whose connected pieces are single points. · level: research-level

<details><summary>Original abstract</summary>

We prove that a compact set in $\mathbb R^n$ is removable for continuous $W^{1,n}$ functions if and only if it is countably negligible for extremal distances (CNED). This gives an affirmative answer to a problem posed by the author. Combining this characterization with recent results of OpenAI, we show that for compact sets in the plane, conformal removability, the CNED property, and removability for continuous $W^{1,2}$ functions are equivalent. We also prove that every compact conformally non-removable set contains a compact totally disconnected subset that is itself conformally non-removable. Finally, we show that the union of two compact conformally removable sets is conformally removable and that conformal removability is a local notion.

</details>

### [Transboundary modulus for general exponents I: potential function](https://arxiv.org/abs/2612.05858)
*Susanna Heikkil\"a, Abhishek Pandey, Kai Rajala* · `math.AP` · arXiv:2612.05858v1 · relevance 0.06

- **In one sentence**: The paper develops existence, uniqueness, and oscillation results for the transboundary (p,q)-modulus on arbitrary planar domains, extending Schramm's p=q=2 theory with a p-harmonic potential function.
- **In plain words**: The paper studies a way of measuring how "wide" or "easy to cross" a family of curves is, when the curves run through a planar region and also around the holes or gaps in it. The author-level work generalizes an existing measure, originally set up with a specific pair of exponents, to any pair of exponents above 1. The main findings are that an optimal weighting and an associated potential function exist, and that a key equality holds only for certain ranges of exponents, failing in general.
- **Why it matters**: This extends a known framework (Schramm's transboundary modulus) to a broader family of nonlinear settings, which matters for the geometry of planar domains and conformal mapping. The text says a follow-up paper will use the potential function to extend Schramm's square uniformization theorem, but beyond that the wider significance is not stated here.
- **Background needed**: - Conformal modulus: a number measuring how many curves of a family fit through a region, with weights chosen to minimize the total "cost."
- Exponents p and q: parameters controlling the energy in the domain and on the complementary pieces; p=q=2 is the classical linear case.
- p-harmonic function: a generalization of harmonic functions (solutions of a physical equilibrium equation) adapted to a nonlinear energy with exponent p.
- Complementary components: the pieces of the complement of a domain, such as holes or gaps.
- Oscillation: the difference between the largest and smallest values a function takes on a set.
- Capacity: a related measure of how a set holds or resists a potential.
- Topological square: a domain mapped to a square-like shape, with four marked boundary arcs. · level: research-level

<details><summary>Original abstract</summary>

We study the transboundary $(p,q)$-modulus $\operatorname{mod}_{p,q}(\Gamma)$, introduced by Schramm when $p=q=2$, in the general setting $1<p,q<\infty$. Here, $\Gamma$ is a family of paths in the quotient space associated to a domain $\Omega \subset \mathbb{C}$, and $p,q$ are the exponents in the domain and the complementary component parts of the associated energy, respectively. Given an arbitrary domain $\Omega \subset \mathbb{C}$, we prove the existence of a unique minimizer $\rho_0$ of the modulus of paths that join opposite sides of the boundary $J \subset \Omega$ of a topological square, and of a $p$-harmonic potential function $u$ for which $|\nabla u|=\rho_0$ in $\Omega$. Potential theoretic methods are used to prove continuity results at isolated complementary components. For general complementary components $a$ of countably connected domains, we prove the oscillation identity $\operatorname{osc} u(a)=\rho_0(a)$ for exponents $2 \leq p <\infty$ and $1<q \leq 2$, and exhibit its failure for general exponents. When the identity holds, $\operatorname{mod}_{p,q}$ coincides with the transboundary $(p,q)$-capacity. In a follow-up article, we apply $u$ and a $p'$-harmonic conjugate function $v$ to extend Schramm's square uniformization theorem.

</details>

## Operator algebras and spectral theory

### [Optimal Control of the Liouville-von Neumann Equation in Tracial von Neumann Algebras via Relaxation](https://arxiv.org/abs/2612.04792)
*John Seale Hopper, Oliver Tse* · `math.OC` · arXiv:2612.04792v1 · relevance 0.24

- **In one sentence**: The paper proves well-posedness of the Liouville–von Neumann equation with time-dependent unbounded-operator controls in tracial von Neumann algebras (with and without multiplicative noise), and establishes existence of optimal controls via a convergence-in-law relaxation that lives in a larger von Neumann algebra.
- **In plain words**: The paper studies how to steer a quantum-style system, described by a density-like object that evolves under a Hamiltonian (an energy operator), so that some cost is minimized. In infinite dimensions the usual method for proving that a best choice exists stops working, so the authors enlarge the setting and allow the problem to be solved in a relaxed, averaged sense (convergence in law). They report that minimizers exist in the larger algebra with the same optimal value, and that in some cases they can be pulled back to the original setting.
- **Why it matters**: It addresses a real gap: optimal control for quantum-type dynamics in infinite dimensions, where existence of optimal controls can fail. The abstract also gives a concrete example (hyperfinite II1 factor, convex costs) where no minimizer exists in the original algebra, which shows the relaxation is needed; its wider relevance to applications such as quantum control is plausible but not established in the text.
- **Background needed**: - Von Neumann algebra: an infinite-dimensional generalization of the algebra of matrices, used as a mathematical model for quantum observables.
- Tracial: equipped with a trace, a generalized way of averaging or taking "total weight" that behaves like the usual trace of a matrix.
- Unitary group: the set of invertible operators that preserve size, the natural home of quantum evolutions.
- Liouville–von Neumann equation: the equation describing how a density operator evolves under a Hamiltonian, analogous to Liouville's equation in classical mechanics.
- Hamiltonian: an operator representing energy; here it serves as the control input.
- Multiplicative noise: random perturbations that scale with the state, modelling stochastic effects.
- Calculus of variations / direct method: proving an optimal solution exists by taking limits of minimizing sequences; it fails in infinite dimensions without compactness.
- Relaxation / convergence in law: enlarging the set of admissible objects and using averaged (distributional) limits so that minimizers exist.
- Hyperfinite II1 factor: a standard infinite-dimensional tracial von Neumann algebra used as a test case. · level: research-level

<details><summary>Original abstract</summary>

We study optimal control of the Liouville--von Neumann equation in tracial von Neumann algebras, with a time-dependent Hamiltonian as the control. We prove that the equation is well-posed, both with and without free multiplicative noise, for controls that are square-integrable in time and take values in unbounded operators. In infinite dimensions, the direct method of the calculus of variations fails; we instead use a relaxation based on convergence in law. For running costs $\mathscr{F}(X, U)+\frac12\|\alpha-\gamma\|^2_2$ and final costs $\mathscr{G}(X, U)$ that are continuous with respect to the joint law of the variables and data, minimizers exist in a larger von Neumann algebra, with no change in the value. This result holds with ambient noise and, for bounded, time-regularized controls, with regulator noise. As applications, we characterize geodesics on the unitary group of a tracial von Neumann algebra and show that, without noise and for smooth costs, relaxed minimizers lie in the original algebra either at all times or at no time. Finally, we give an example on the hyperfinite II$_1$ factor with convex costs in which no minimizer exists in the original algebra, showing that the relaxation cannot be avoided.

</details>

### [IRIS: State distinguishability on von Neumann algebras and axiomatic characterisations of relative entropy](https://arxiv.org/abs/2612.05431)
*Markus B. Fr\"ob, Gandalf Lechner* · `math-ph` · arXiv:2612.05431v1 · relevance 0.22

- **In one sentence**: The paper introduces IRIS, a choice-free relative information measure for normal states on arbitrary von Neumann algebras built from compact convex comparison regions, and classifies the state distinguishability measures that align with quantum hypothesis testing as scalar evaluations of IRIS, identifying them with definite quantum f-divergences including Araki's relative entropy.
- **In plain words**: The paper studies how distinguishable two quantum states are, a question about how well one can tell two possible descriptions of a system apart by measurement. For each pair of states it builds a geometric region in the plane, made of the pairs of outcomes that binary tests can achieve, and calls the resulting measure IRIS. The authors show that any measure of distinguishability that meets four natural rules (including a data-processing-style monotonicity and additivity over direct sums) is just a scalar read-off from this region, and they list all such measures.
- **Why it matters**: It gives a single canonical, choice-free definition of relative entropy for the most general setting of quantum systems, and it ties many existing divergences to one geometric object. The text does not show what practical applications it may have; its relevance to quantum information theory is suggested by the setting but not demonstrated here.
- **Background needed**: - A state is a mathematical description of a quantum system's preparation; a normal state is a well-behaved one in the von Neumann algebra framework.
- A von Neumann algebra is the abstract algebra of observables for quantum systems, generalising matrices to infinite dimensions.
- Relative entropy measures how much information is lost when one state is used in place of another; Araki's version is the standard one for von Neumann algebras.
- Quantum hypothesis testing: deciding between two candidate states using a measurement, with error probabilities as outcomes.
- f-divergence: a family of distance-like measures between probability distributions, defined by a convex function f; "definite" means it is finite and nondegenerate in the sense the paper specifies.
- Data processing (monotonicity): information cannot increase under physical operations; axioms of this kind characterise such measures.
- Modular theory: Tomita–Takesaki machinery that gives the natural dynamics and relative structure of states on operator algebras. · level: research-level

<details><summary>Original abstract</summary>

IRIS, the intrinsic relative information of states on arbitrary von Neumann algebras, assigns to each pair of normal states a compact convex region in the plane, consisting of pairs of expectation values. These comparison regions lie in a common metric space, and the IRIS map gives a canonical geometric description of relative information through the attainable outcomes of binary tests. It therefore is a relative entropy/information function that depends only on its von Neumann algebra and is free of choices. It is shown that every state distinguishability measure that aligns with quantum hypothesis testing (satisfying four natural axioms: monotonicity in the comparison region, definiteness and finiteness, affinity under direct sums, and lower semicontinuity) is a scalar evaluation of IRIS. We classify all of them, including Araki's relative entropy. The resulting family turns out to consist exactly of the definite quantum $f$-divergences, and the precise connection between state distinguishability measures and relative modular theory is established. Independently of IRIS and $f$-divergences, we also characterise Araki's relative entropy on arbitrary von Neumann algebras axiomatically, that is, by data processing, two asymptotic tensor-power conditions, and a binary normalisation.

</details>

## Algebra

### [Pointed Hopf algebras over non-abelian groups with decomposable braidings, II](https://arxiv.org/abs/2612.06253)
*Iv\'an Angiono, Omar Steven Guti\'errez* · `math.QA` · arXiv:2612.06253v1 · relevance 0.27

- **In one sentence**: Classifies finite-dimensional pointed Hopf algebras over non-abelian groups whose infinitesimal braiding is a sum of two simple Yetter-Drinfeld modules (one tied to the transpositions of S_3, one two-dimensional), gives a minimal presentation of the associated Nichols algebras (dimension 2304), confirms the Andruskiewitsch-Schneider Conjecture for them, and shows all liftings are cocycle deformations of bosonizations.
- **In plain words**: This is a paper in abstract algebra about a particular family of symmetry-like structures built from groups, called pointed Hopf algebras. The authors work out every example of this kind whose underlying building block splits into two pieces, and they write down a compact set of generators and rules describing the key internal algebra, which has dimension 2304. They then check a conjecture of Andruskiewitsch and Schneider for these cases and describe all the ways the structures can be "lifted" or deformed.</plain>
<parameter name="why">The work is a continuation (part II) of a classification program for Hopf algebras over non-abelian groups, and it settles a specific case of the Andruskiewitsch-Schneider Conjecture. The text does not say what wider applications it has, so its reach beyond this line of research is unclear.
- **Background needed**: - Group: a set with an operation such as composition of symmetries; S_3 is the group of permutations of three objects.
- Hopf algebra: an algebraic structure combining multiplication and a compatible way of splitting elements; "pointed" means its simple pieces come from group elements.
- Yetter-Drinfeld module: a representation of a group together with a compatible action, used to describe braidings (rules for swapping objects).
- Nichols algebra: the algebra attached to a braiding; its dimension measures the size of the structure.
- Lifting / cocycle deformation: ways of building a larger Hopf algebra from a simpler one, or twisting it while keeping key properties.
- Andruskiewitsch-Schneider Conjecture: a conjectured finiteness/dimension statement about these Nichols algebras. · level: research-level

<details><summary>Original abstract</summary>

We describe all finite-dimensional pointed Hopf algebras over non-abelian groups whose infinitesimal braiding is one of two Yetter-Drinfeld modules related by the Weyl groupoid; each of them decomposes as the sum of two simple objects, the one attached to the transpositions of $\mathbb{S}_3$ and a two-dimensional one, and its Nichols algebra has dimension $2304$. We give a minimal presentation by generators and relations of the corresponding Nichols algebras and show that the Andruskiewitsch-Schneider Conjecture holds for these pointed Hopf algebras. Finally, we compute all the liftings, and prove that all of them are cocycle deformations of the corresponding bosonizations.

</details>

### [The Noetherian property for enveloping algebras in positive characteristic](https://arxiv.org/abs/2612.05244)
*Joel Summerfield, Lewis Topley* · `math.RA` · arXiv:2612.05244v1 · relevance 0.27

- **In one sentence**: The paper tests the Sierra–Walton conjecture in positive characteristic, showing that for certain graded Lie algebras (finite-dimensional degree-0 part, containing an N-graded subalgebra of nonzero polylogarithmic growth), the enveloping algebra is Noetherian exactly when the Lie algebra is finite-dimensional, without assuming simplicity or perfectness.
- **In plain words**: The paper concerns a conjecture about algebraic structures built from Lie algebras, which are systems of abstract "twisting" operations. The conjecture says that a certain big derived structure (the enveloping algebra) has a finiteness property, called being Noetherian, only when the underlying system has finitely many independent parts. The author proves this for a specific class of such systems over fields where arithmetic works modulo a prime number, rather than in the usual setting of ordinary numbers.
- **Why it matters**: It extends a conjecture that was previously studied mainly in characteristic zero, and it does so without the extra simplicity or perfectness assumptions used before. The text does not say what broader applications it may have, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Lie algebra: an algebraic structure with a bracket operation, used to describe symmetries.
- Enveloping algebra U(L): a ring built from a Lie algebra L that encodes its structure.
- Noetherian ring: a ring where every chain of ideals stops growing, a kind of finiteness condition.
- Characteristic: the prime p such that adding 1 to itself p times gives 0; characteristic zero is the usual setting for rational numbers.
- Graded Lie algebra: one split into pieces indexed by degrees, like layers.
- Polylogarithmic growth: a measure of how quickly the dimension of pieces grows, slower than exponential but possibly unbounded.
- Conjecture: a stated claim not yet proven in general. · level: research-level

<details><summary>Original abstract</summary>

The Sierra--Walton conjecture posits that if $L$ is a Lie algebra over a field of characteristic zero then the enveloping algebra $U(L)$ is Noetherian if and only if $L$ is finite-dimensional. The purpose of this article is to attack the conjecture over a field of positive characteristic. We demonstrate that the conjecture holds for graded Lie algebras whose homogeneous component of degree $0$ is finite-dimensional and which contain an $\mathbb{N}$-graded Lie subalgebra of non-zero polylogarithmic growth. In contrast to existing characteristic zero results, we do not have to assume that our Lie algebra is simple or perfect.

</details>

## Representation theory

### [Construction of solutions to the Yang-Baxter equation and the reflection equation in tensor categories](https://arxiv.org/abs/2612.04971)
*Takumi Shuto* · `math.QA` · arXiv:2612.04971v1 · relevance 0.31

- **In one sentence**: The paper gives new general constructions of set-theoretic-style solutions to the Yang-Baxter equation and the reflection equation inside abstract tensor categories, and illustrates them in the categories of sets and of quivers over a group.
- **In plain words**: The paper is about a family of algebraic equations, the Yang-Baxter equation and the reflection equation, which show up in physics and in the study of symmetries. The authors build new ways to produce solutions to these equations within a broad algebraic framework called tensor categories. They then work out several concrete examples in two settings: plain collections of sets, and quivers (directed graphs whose arrows are labelled by a group).
- **Why it matters**: Solutions to the Yang-Baxter equation are central to integrable systems and to quantum groups, so general recipes for producing them are useful to specialists. The text is short and gives no claims about wider impact, so the broader connections are not established here.
- **Background needed**: - Yang-Baxter equation: a consistency condition on a map that swaps two objects; solutions govern exactly solvable models in physics and braided structures in algebra.
- Reflection equation: a companion equation for solutions that account for boundaries or reflections.
- Tensor category: a mathematical setting where objects can be combined (tensored) and the combination is associative, generalising vector spaces and their products.
- Set and quiver: a set is a plain collection of elements; a quiver is a directed graph, here with arrows labelled by elements of a group.
- Group: a set with an associative operation, inverses and an identity, such as the integers under addition. · level: research-level

<details><summary>Original abstract</summary>

We present new constructions of solutions to the Yang-Baxter equation and the reflection equation in tensor categories. Following these constructions, we introduce several examples of these solutions in the tensor categories $\mathbf{Set}$ of sets and $\mathbf{Quiv}_\Lambda$ of quivers over a group $\Lambda$.

</details>

### [Quadratic elements and Witt classes of rank-one modular tensor categories](https://arxiv.org/abs/2612.04962)
*Harshit Yadav, Xingting Wang, Qing Zhang* · `math.QA` · arXiv:2612.04962v1 · relevance 0.20

- **In one sentence**: The paper extends the Eilenberg-Mac Lane classification of braided structures by quadratic forms to finite commutative group schemes in characteristic not two, and applies it to rank-one modular tensor categories in odd characteristic p, including their Witt classes and a classification in dimensions p, p^2 and p^3.
- **In plain words**: The paper studies a classification problem about "braidings", which are ways of consistently swapping objects in a mathematical category, here built from finite group-like structures over a field of characteristic p (for example, prime-number arithmetic in place of ordinary numbers). The authors show that these braidings are determined by quadratic elements, extending a known result from finite abelian groups to a wider setting. They then use this to classify rank-one modular tensor categories in dimensions p, p^2 and p^3, and to show which ones are "Witt trivial" in a certain equivalence sense.
- **Why it matters**: The result generalises a classical theorem from finite groups to finite group schemes, which is a natural step for the theory of modular tensor categories, a framework that also appears in quantum topology. The text does not indicate specific applications beyond this classification, so its wider significance is uncertain.
- **Background needed**: - Category: a collection of objects and structure-preserving maps between them.
- Braided structure: a rule for swapping objects that satisfies consistency conditions; modular tensor categories are a special, non-degenerate kind used in quantum topology.
- Quadratic form: a function on a group that generalises the idea of a squared length; it encodes braidings on graded vector spaces (Eilenberg-Mac Lane theorem).
- Group scheme: a generalisation of a group that can capture behaviour in positive characteristic, where arithmetic is modulo a prime p.
- Witt vectors and Frobenius kernels: standard algebraic objects used to build concrete examples of such group schemes.
- Witt equivalence: a way of grouping categories into classes that are equivalent up to a certain relation.
- Frobenius-Perron dimension: a generalised notion of the size of a category. · level: research-level

<details><summary>Original abstract</summary>

The Eilenberg-Mac Lane theorem classifies braided structures on graded vector spaces over a finite abelian group by quadratic forms. We prove this theorem for finite commutative group schemes over an algebraically closed field of characteristic not two: gauge classes of braided structures on the representation category of the coordinate Hopf algebra correspond to its quadratic elements. When this algebra is local and the characteristic is $p>2$, Dieudonn\'e theory reduces nondegenerate braided structures, up to braided equivalence, to hermitian and skew-hermitian forms over division rings; we use this to classify them on the Frobenius kernels $\ker(F^n:W_n\to W_n)$ of the group scheme $W_n$ of truncated Witt vectors. We then study rank-one modular tensor categories in characteristic $p>2$. We show that such a category of Frobenius-Perron dimension $p^n$ is Witt trivial for even $n$ and Witt equivalent to the unique example of dimension $p$ for odd $n$, a class with no semisimple representative. Finally, we classify the prime rank-one modular tensor categories of dimensions $p$, $p^2$ and $p^3$.

</details>

## Number theory

### [Perfect powers with bases up to \(10^4\) in the Perrin and Padovan sequences](https://arxiv.org/abs/2612.06222)
*Youba Bagayoko, Cherif B. Deme, Bernadette Faye* · `math.NT` · arXiv:2612.06222v1 · relevance 0.19

- **In one sentence**: The paper solves the perfect-power equation U_n = y^k for the Padovan and Perrin sequences with bases 2 ≤ y ≤ 10^4 and exponents k ≥ 2, finding no Perrin solutions and only the values 4, 9, 16 and 49 for Padovan.
- **In plain words**: This paper asks which numbers in two famous recurrence sequences, the Padovan and Perrin sequences, are perfect powers, meaning squares, cubes, or higher powers of a whole number. The authors check all bases up to 10,000 and report that the Perrin sequence has no such terms, while the Padovan sequence has only 4, 9, 16 and 49 among them. The abstract states these results; the text given does not describe the proof method.
- **Why it matters**: Questions about which terms of a sequence are perfect powers belong to classical Diophantine equation work, which connects to the deeper study of whole-number solutions to polynomial-type equations. The text does not say how the result connects to wider applications, so its broader significance is uncertain from this excerpt alone.
- **Background needed**: - A recurrence sequence is a list where each term is computed from earlier terms (Padovan and Perrin are both of this kind).
- A perfect power is a number of the form y^k, such as 9 = 3^2 or 49 = 7^2.
- A Diophantine equation is an equation whose solutions are required to be whole numbers.
- The restriction 2 ≤ y ≤ 10^4 means the search covers only bases up to ten thousand, so the result is a bounded search rather than a complete classification for all y. · level: research-level

<details><summary>Original abstract</summary>

Let \((P_n)_{n \geq 0}\) be the sequence of Padovan numbers and \((R_n)_{n \geq 0}\) the sequence of Perrin numbers. In this article, we solve the Diophantine equation \(U_n = y^k\), where \(U_n \in \{P_n, R_n\}\), \(k \geq 2\) and \(2 \leq y \leq 10^4\). We show that there are no solutions for the Perrin sequence, and the only solutions for the Padovan sequence are \(4, 9, 16\), and \(49\).

</details>

### [Rational Hodge splitting and Galois uniqueness for a Hulek-Verrill threefold](https://arxiv.org/abs/2612.04977)
*Yan Xiao, Zongai Wu* · `math.NT` · arXiv:2612.04977v1 · relevance 0.16

- **In one sentence**: The paper proves that the Calabi-Yau threefold in a quotient of the Hulek-Verrill family at modulus -1/7 splits rationally into two Hodge planes whose Galois representations match level-14 modular forms, confirming Dummigan's conjecture, and shows this splitting is isolated at the prime 31.
- **In plain words**: The paper studies a specific shape of a six-dimensional geometric object, a Calabi-Yau threefold, from a family indexed by a single parameter. At one special parameter value, -1/7, the object's internal structure splits cleanly into two pieces that can be described by known modular forms, which are objects from number theory. The authors prove this splitting happens and show that -1/7 is the only smooth parameter value with this kind of splitting when checked modulo the prime 31.
- **Why it matters**: It settles a conjecture by Dummigan for this model and removes an extra assumption from an earlier theorem of Fu, so it is a concrete resolution rather than a broad claim. The link between string-theory "attractor points" and modular forms is the motivation, but the text does not show how far the result extends beyond this single family.
- **Background needed**: - Calabi-Yau threefold: a special shape of higher-dimensional geometry used in string theory and algebraic geometry.
- Middle cohomology: a collection of invariants that records the holes and loops of the shape; here it is split into pieces.
- Hodge plane: a two-dimensional piece of these invariants, tied to how the shape's complex structure varies.
- Rational (over Q) splitting: the pieces can be separated using only ordinary fractions, which is a strong algebraic condition.
- Modular form and Galois representation: a symmetric function from number theory, and the way it encodes symmetries of equations over the rationals.
- Newform, level and weight: labels identifying a particular modular form (here level 14, weights 4 and 2).
- LMFDB: an online database of L-functions and modular forms.
- p-adic (31-adic) cohomology: a version of the invariants using a different way of measuring size, here tested at the prime 31. · level: research-level

<details><summary>Original abstract</summary>

Calabi-Yau threefolds with (3,0) and (0,3) parts of the middle cohomology spanning a plane over $\mathbb{Q}$ are special. In string theory they give rank-two attractor points, which are expected to be rare and to be governed by modular forms. In a quotient of the Hulek-Verrill family, numerical evidence singles out the fiber at $\varphi=-1/7$, and Dummigan conjectured its modularity. We prove that for complex modulus $\varphi=-1/7$ the middle cohomology splits over $\mathbb{Q}$ into two orthogonal Hodge planes. Their Galois representations are those of the level-14 newforms of weights four and two (14.4.a.a and 14.2.a.a in L-functions and modular forms database (LMFDB), the latter with a Tate twist). The splitting has a geometric origin: it comes from a transverse crossing of two curves in a larger family of Hulek-Verrill threefolds. This proves Dummigan's conjecture for this model, and it removes the modularity assumption from a theorem of Fu. We then show that the splitting is isolated at the prime 31. At most one smooth 31-adic parameter carries a Galois-stable splitting of this kind, so $-1/7$ is the only one. At every other smooth rational parameter, the 31-adic cohomology is absolutely irreducible.

</details>

## Algebraic geometry

### [From 5d Coulomb branch to isolated singularities: rank two and three SCFTs](https://arxiv.org/abs/2612.06085)
*Yi-Nan Wang* · `hep-th` · arXiv:2612.06085v1 · relevance 0.13

- **In one sentence**: The paper gives an algorithm that reconstructs the defining equations of isolated canonical threefold singularities from the Coulomb branch data (triple intersection numbers, divisor topology, and gluing curves) of rank-two and rank-three 5d N=1 SCFTs in M-theory, yielding explicit equations for 64 rank-two and 264 rank-three theories.
- **In plain words**: This work is about translating physics data into geometry. Certain quantum field theories in five dimensions, studied through M-theory, correspond to shapes with singular points, and the paper gives a step-by-step method that turns numerical data describing the shape's pieces and how they are glued into explicit algebraic equations for the singular point. The authors apply the method to 64 theories of rank two and 264 of rank three, which the text says goes well beyond cases that were previously handled.
- **Why it matters**: Explicit equations for these singularities connect the Coulomb branch of a physical theory with the algebraic geometry of its singular space, and the text notes the resulting resolutions have no compact 3-cycles and so correspond to actual Coulomb branches. The text also gives a partial analysis of Higgs branch dimensions from deforming the singularities; the broader significance beyond this dataset is for specialists to judge.
- **Background needed**: - 5d N=1 superconformal field theory: a quantum field theory in five spacetime dimensions with supersymmetry and no length scale.
- M-theory: the proposed eleven-dimensional theory of which such 5d theories can be viewed as low-energy descriptions.
- Coulomb branch and Higgs branch: parameter spaces of vacua of a gauge theory; here the Coulomb branch is read off from geometry.
- Singularity: a point where a geometric space fails to be smooth, like the tip of a cone.
- Canonical threefold singularity: a mild type of singular point in a three-dimensional complex space, with a crepant resolution (a smooth replacement that does not change the canonical class).
- Divisor, triple intersection number, gluing curve: pieces of the resolved space (surfaces), numbers counting how they meet, and curves where they join.
- Hilbert series: a generating function counting independent polynomial functions by degree, used to encode a ring of equations.
- Isolated singularity: one whose singular set is just a point.
- Flop and chamber: standard operations on the resolved geometry and the regions of parameter space they correspond to. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we present an algorithm that derives, case by case, the equations of the isolated canonical threefold singularity of a 5d $\mathcal{N}=1$ superconformal field theory (SCFT) in M-theory from its Coulomb branch data, i.e. the triple intersection numbers and the topology of the compact divisors and their gluing curves of a crepant resolution. After flopping to a phase at zero mass, we choose a ray of its closed chamber on which a single divisor survives. Along this ray, the singularity degenerates to a cone over this divisor, whose Hilbert series follows from the triple intersection numbers and whose equations follow from the positions of the gluing curves and blown-up points. When no such ray is suitable, we instead use the diagonal ray, along which the singularity degenerates to the cone over the anticanonical model of the union of all compact divisors. If the resulting cone is not isolated, we deform it by higher-weight terms constrained by its blow-up to obtain an isolated singularity. Applying the algorithm to 5d SCFTs of rank two and three, we obtain explicit isolated singularity equations for 64 rank-two and 264 rank-three SCFTs, far beyond the cases of complete intersection and toric singularities. The crepant resolutions of these singularities do not have any compact 3-cycles, hence they correspond to actual 5d Coulomb branches. We give the flavor symmetries of the 5d SCFTs, as well as a partial analysis of Higgs branch dimensions of these SCFTs from the deformation of the isolated singularities.

</details>

### [Algebraic surfaces of general type with $p_g=2q-3$](https://arxiv.org/abs/2612.04806)
*Jiabin Du, Songbo Ling* · `math.AG` · arXiv:2612.04806v1 · relevance 0.10

- **In one sentence**: The paper shows that minimal surfaces of general type with p_g = 2q - 3 and q ≥ 6 carry an irrational pencil of genus at least two and satisfy K^2 = 8χ(O_S), and combined with earlier work by Mendes Lopes and Pardini this completes their classification.
- **In plain words**: This paper studies a specific family of smooth complex surfaces, the shapes that arise as solution sets of polynomial equations in several variables. Each surface is described by a few counting numbers (how many independent holomorphic 2-forms and 1-forms it has, and a self-intersection number). The authors prove that surfaces in this family with at least six independent 1-forms must have a particular fibration structure and a fixed ratio between two of these numbers, which together classify all such surfaces.
- **Why it matters**: A complete classification in a case of this kind settles a family of the geometric "inequality boundary" questions that the field studies, so it tidies up a known line of work. The text itself does not discuss wider applications, so any further connections are unclear from it.
- **Background needed**: - Algebraic surface: a complex 2-dimensional solution set of polynomial equations, studied up to birational equivalence.
- Surface of general type: a surface whose invariants force it to be as "complicated" as possible; these are the main objects of classification.
- Minimal surface: a surface with no (-1)-curves that can be contracted, giving a canonical representative in its class.
- p_g and q: invariants counting independent holomorphic 2-forms (p_g) and holomorphic 1-forms (q), related to the surface's topology via the Noether-type relations.
- K_S^2 and χ(O_S): the self-intersection of the canonical class and the holomorphic Euler characteristic, both integer invariants; the equality K^2 = 8χ is a known extremal-type relation.
- Irrational pencil: a fibration of the surface over a curve of positive genus, with fibers curves of genus at least two.
- Genus: a whole-number measure of a curve's number of "holes". · level: research-level

<details><summary>Original abstract</summary>

We prove that every minimal surface $S$ of general type with $p_g(S)=2q(S)-3$ and $q(S)\geq 6$ admits an irrational pencil of genus at least two and satisfies $K_S^2=8\chi(\mathcal{O}_S)$. Together with the work of Mendes Lopes and Pardini, we give a complete classification of minimal surfaces of general type with $p_g(S)=2q(S)-3$ and $q(S)\geq 6$.

</details>

## Topology

### [Lefschetz fibrations from $5$-manifolds to $3$-manifolds](https://arxiv.org/abs/2612.05876)
*Koki Iwakura* · `math.GT` · arXiv:2612.05876v1 · relevance 0.27

- **In one sentence**: The paper studies Lefschetz fibrations from closed, oriented, simply connected 5-manifolds to 3-manifolds (following Zuddas) and proves that such a 5-manifold admits a Lefschetz fibration over S^3 exactly when it admits a spin^c structure.
- **In plain words**: This work is about a way of describing a five-dimensional shape (a 5-manifold) by splitting it into pieces that each look like a simpler three-dimensional space, with a few controlled singular points where the pieces pinch. The author shows that such a splitting over the three-dimensional sphere is possible exactly when the five-dimensional shape has a particular kind of extra structure called a spin^c structure. The text also notes that, combined with earlier work by Geiges, this gives a new way to think about whether these shapes carry contact structures.
- **Why it matters**: It gives a precise, checkable equivalence between a topological existence question (does a fibration exist) and a structural condition (spin^c). The connection to contact structures, which arise in geometry and physics-adjacent settings, is mentioned in the text, but the abstract does not say how far that link extends.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, here of dimension 5 or 3.
- Simply connected: every loop in the space can be shrunk to a point.
- Fibration: a map whose fibers (preimages of points) form a family of similar pieces; a Lefschetz fibration allows a few isolated, simple singular fibers.
- S^3: the three-dimensional sphere.
- Spin^c structure: an extra topological decoration on a manifold that generalizes the notion of spin structure, used to define certain invariants.
- Contact structure: a smoothly varying field of planes on an odd-dimensional manifold, related to geometry of light rays and to Reeb dynamics.
- Zuddas and Geiges: the authors of the earlier work that defined these fibrations and studied contact structures. · level: research-level

<details><summary>Original abstract</summary>

We focus on Lefschetz fibrations from $5$-manifolds to $3$-manifolds introduced by Zuddas. We prove that a closed, oriented, simply connected $5$-manifold admits a Lefschetz fibration into $S^3$ if and only if it admits a spin$^c$ structure. Together with the work of Geiges, this relation also gives a new perspective on the existence of contact structures on simply connected $5$-manifolds.

</details>

### [Persistent Homology of Full Flood Complexes](https://arxiv.org/abs/2612.05455)
*Marco Campos, William Ott* · `math.AT` · arXiv:2612.05455v1 · relevance 0.16

- **In one sentence**: The paper studies full Flood filtrations (where every data point is a landmark) on generic finite point clouds in R^d, showing their persistent homology equals Alpha persistence plus relative persistence of the pair, with extra intervals confined to degrees 1 to d-2, and gives a bottleneck bound generalizing the planar landmark-Flood guarantee.
- **In plain words**: This paper is about a way of summarizing the shape of a cloud of points, using a tool called persistent homology, which tracks holes and loops across many scales. The authors compare a version of the method called "full Flood" with a more standard one called "Alpha," and they show that in flat two-dimensional settings the two are essentially equivalent but this breaks down in three dimensions. They still find a clean way to split the full Flood summary into the Alpha part plus some extra features, and they show where those extra features can appear.
- **Why it matters**: Persistent homology is widely used to describe the shape of data, and the Flood complex is a practical approximation for large point clouds. The paper clarifies when that approximation is faithful beyond the plane and gives a quantitative error bound, but the text does not indicate specific applications.
- **Background needed**: - Point cloud: a finite set of points in space, such as sampled data.
- Persistent homology: a method that records holes and loops (in each dimension) as a scale parameter grows, giving intervals of birth and death.
- Simplicial complex: a combinatorial structure built from points, edges, triangles and higher analogues, used to model shape.
- Alpha complex: a standard construction based on Delaunay triangulation and balls around points.
- Flood complex: an approximation built from landmark points and their neighborhoods, useful in low dimensions.
- Full Flood: the variant where every point of the cloud is used as a landmark.
- Bottleneck distance: a measure of how far apart two persistence summaries are.
- Discrete Morse theory: a tool for simplifying a complex while preserving its topology.
- General position: an assumption that avoids degenerate coincidences among points. · level: research-level

<details><summary>Original abstract</summary>

The Flood complex was introduced to approximate the persistent homology of large point clouds in low ambient dimension. We study full Flood, where every point is also a landmark, for finite point clouds $X\subset\mathbb{R}^d$ in general position, with $d\ge2$. We give a four-point configuration in $\mathbb{R}^3$ showing that the planar homotopy equivalence between full Flood and Alpha does not extend to higher dimensions. Nevertheless, we prove that full Flood persistence splits naturally as the direct sum of Alpha persistence and the relative persistence of the pair, accounting for the additional intervals. Using the geometry of Delaunay fibers and discrete Morse theory, we prove that these additional intervals can occur only in degrees $1,\ldots,d-2$. We also derive a bottleneck bound from the filtration values on Delaunay fibers, together with a geometric upper bound. We use this bound to generalize the planar approximation guarantee for landmark Flood to point clouds of arbitrary dimension.

</details>

## Dynamical systems

### [Revisiting Machine Learning for Koopman Operator Methods](https://arxiv.org/abs/2612.06148)
*Jo\~ao B\"oger, Oskar Bohn Lassen, Niccol\`o Zagli et al.* · `nlin.CD` · arXiv:2612.06148v1 · relevance 0.08

- **In one sentence**: The paper shows that a learned finite-dimensional Koopman matrix can predict well under matrix-power propagation or reprojection while implying different predictors, and compares fixed and learned observable dictionaries on seven dynamical systems under a common selection protocol.
- **In plain words**: Scientists often describe a complicated system that changes over time, such as weather or a swinging pendulum, by finding a set of measurements that evolve in a simpler, linear way. This paper asks whether a method that predicts well is actually using a good version of that simple description. The authors compare two ways of making predictions, and they test several kinds of measurement sets on seven example systems.
- **Why it matters**: Accurate predictions alone can hide whether the underlying linear model is meaningful, so the paper argues that prediction error should be reported together with the prediction method, closure checks and spectral tests. This matters for anyone who uses learned linear models to interpret or forecast nonlinear dynamics. The text does not show how broadly these findings generalize beyond the seven systems studied.
- **Background needed**: - Dynamical system: a rule that describes how a state (a list of numbers) changes over time.
- Koopman operator: a way to turn a nonlinear system into a linear one acting on functions ("observables") of the state.
- Observables / dictionary: a chosen set of functions of the state, such as polynomials or radial-basis bumps, used as coordinates.
- Koopman matrix: a finite table of numbers that advances the observables one step in time.
- Reprojection: mapping a predicted observable vector back to the original state, then stepping forward again, which bypasses the matrix's full structure.
- Closure: the requirement that the observable space is approximately preserved by the dynamics, so the linear model is self-consistent.
- Spectrum / eigenvalues: characteristic numbers of the matrix that describe growth, decay and oscillation modes.
- Lorenz and Rössler systems: standard chaotic test systems from physics. · level: research-level

<details><summary>Original abstract</summary>

Koopman operator methods describe nonlinear dynamics through linear evolution in a space of observables, increasingly learned from data. Yet low prediction error alone does not establish a useful finite-dimensional Koopman representation. In particular, propagating observables with the Koopman matrix and reprojecting each predicted state back into observable space define different predictors: the latter iterates a nonlinear state-update map and does not use the full matrix. Accurate reprojected predictions can therefore arise without an approximately invariant observable space, while the spectrum of the learned matrix may not characterize the predictor actually used. We formalize this distinction by deriving how the two protocols diverge and separating the roles of state-map regression and observable-space closure in the standard training objective. We compare fixed polynomial and radial-basis dictionaries with learned multilayer-perceptron and mixed-function dictionaries at matched dimensions, with a common validation-based selection on seven dynamical systems. Under matrix-power prediction, the best learned dictionaries (trained with the one-step closure loss) and the best fixed ones perform similarly, with errors differing by less than a factor of two and no family consistently dominant. Under reprojection, rankings vary across systems: learned dictionaries lead in several cases, while a tensor-product polynomial dictionary (up to coordinate degree two) matches the best learned models for the Lorenz and R\"ossler systems. Where Koopman eigenvalues are known independently, no dictionary family reproduces them consistently better, emphasizing that prediction errors should be reported alongside the prediction protocol, closure residuals and spectral tests in a stated function space.

</details>

### [Wasserstein Distance Between Equilibrium States and Dynamical Cohomology](https://arxiv.org/abs/2612.05942)
*Thomas Aloysius O'Hare* · `math.DS` · arXiv:2612.05942v1 · relevance 0.08

- **In one sentence**: For subshifts of finite type and Anosov diffeomorphisms, closeness of equilibrium states in Wasserstein distance is shown to force the underlying potentials to be close to cohomologous modulo constants, and combined with the EKP inequality this gives a quantitative statement about potentials whose equilibrium states have nearly maximal entropy.
- **In plain words**: This paper studies chaotic dynamical systems, where a point moves by fixed rules and its long-run behavior is described by a probability measure called an equilibrium state. It asks how "close" two such measures are, measured by the Wasserstein distance (a way of measuring how much work it takes to move one distribution of mass onto another), and relates that closeness to the energy-like function, called a potential, that generated each measure. The main finding, as stated in the text, is that nearby equilibrium states come from potentials that are nearly the same up to a constant shift and a rewriting called cohomology.
- **Why it matters**: The result gives a quantitative version of a qualitative picture: if a measure has nearly maximal metric entropy (a measure of how unpredictable the system's orbits are), its potential must be close to a constant. The text does not discuss applications beyond this, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Dynamical system: a rule that moves points in a space over time.
- Subshift of finite type: a symbolic model of dynamics, sequences of symbols with forbidden patterns.
- Anosov diffeomorphism: a smooth chaotic system on a manifold with stable and unstable directions.
- Equilibrium state: a special invariant probability measure that maximizes a balance of entropy and a potential's average.
- Potential: a function on the space that weights how favored different behaviors are.
- Cohomologous: two potentials differ by a coboundary (a telescoping term that does not change long-run averages); "modulo constants" allows an extra constant shift.
- Wasserstein distance: a metric on probability measures based on the cost of transporting mass.
- Metric entropy: a number measuring the average rate of unpredictability of a measure.
- EKP inequality: an entropy-related inequality cited in the text; its exact form is not given here. · level: research-level

<details><summary>Original abstract</summary>

For subshifts of finite type and Anosov diffeomorphisms, we prove that equilibrium states which are close in the Wasserstein sense must correspond to potentials which are close to cohomologous modulo constants. Together with the EKP inequality, this shows that potentials whose equilibrium states have nearly maximal metric entropy are quantitatively close to being cohomologous to constants.

</details>

## Combinatorics

### [A proof of the Ota-Sanka conjecture on Hamilton cycles](https://arxiv.org/abs/2612.05315)
*Ao Fan, Ruifang Liu* · `math.CO` · arXiv:2612.05315v1 · relevance 0.24

- **In one sentence**: The paper proves the Ota-Sanka conjecture that every 3/2-tough 2K_2-free graph of order at least three has a Hamilton cycle, showing 3/2 is the sharp toughness threshold given Chvátal's split-graph counterexample.
- **In plain words**: The paper is about when a network of points and links can be traveled in a single loop that visits every point exactly once (a Hamilton cycle). It concerns a specific family of networks, called 2K_2-free graphs, and asks how robust a network must be, measured by "toughness" (how much it falls apart when you remove some points), to guarantee such a loop. The authors show that a toughness of 3/2 is enough for this family, which settles a conjecture by Ota and Sanka.
- **Why it matters**: The result closes a gap in a line of work that steadily lowered the toughness bound from 25 to 3, then to 2, and now to 3/2. Because Chvátal's example shows that a bound below 3/2 cannot work, the result is the best possible within this family, so the question is fully resolved for it rather than left open. I am not sure how far the technique reaches beyond this graph class, and the text does not say.
- **Background needed**: - Graph: a set of points (vertices) joined by links (edges).
- Hamilton cycle: a closed route that visits every vertex exactly once.
- Toughness: a number measuring how many pieces a graph breaks into when vertices are removed, relative to the number removed; higher means more robust. A necessary condition for a Hamilton cycle is that toughness be at least 1.
- 2K_2-free: a graph with no pair of disjoint links that are not joined to each other by any other link; this is a restriction on the graph's structure.
- Split graph: a graph whose vertices divide into a clique (all linked to each other) and an independent set (no links among them). Chvátal's counterexample is of this type.
- Conjecture: a claim believed plausible but not yet proven. · level: research-level

<details><summary>Original abstract</summary>

For $2K_2$-free graphs of order at least three, Broersma, Patel and Pyatkin [J. Graph Theory, 2014] proved that $25$-toughness guarantees a Hamilton cycle. Shan [J. Graph Theory, 2020] lowered the toughness bound to $3$. Ota and Sanka [J. Graph Theory, 2022] further reduced the toughness bound from $3$ to $2.$ For each integer $\ell\ge1$, Chv\'atal constructed a split graph $G_\ell$ with toughness $\frac{3\ell}{2\ell+1}$ and no Hamilton cycle, implying that the toughness bound is at least $3/2.$ Therefore, Ota and Sanka [J. Graph Theory, 2022] conjectured that every $3/2$-tough $2K_2$-free graph of order at least three has a Hamilton cycle. In this paper, we completely confirm the Ota-Sanka conjecture.

</details>

### [The polyhedra with given automorphism group and minimal number of vertices](https://arxiv.org/abs/2612.05817)
*Riccardo W. Maffucci* · `math.CO` · arXiv:2612.05817v1 · relevance 0.15

- **In one sentence**: For each attainable automorphism group of a polyhedral (planar, 3-connected) graph, the paper determines the minimum number of vertices and constructs all minimal solutions.
- **In plain words**: The paper studies three-dimensional convex shapes whose corners and edges form a network, and asks: if you require the shape to have a given set of symmetries, what is the fewest corners it can have? For every symmetry group that can occur, the authors find that minimum and build all shapes that reach it.
- **Why it matters**: The text describes the problem as linking spherical geometry, abstract algebra and graph theory, which is the main reason it may interest readers across those areas. The text is only an abstract, so the specific results and their broader significance cannot be judged from it.
- **Background needed**: - Graph: a set of vertices (points) joined by edges (lines).
- Planar graph: one that can be drawn on a plane with no edges crossing; such a graph can be seen as the skeleton of a flat-faced shape.
- 3-connected: removing any two vertices leaves the graph in one piece; this is what makes the graph correspond to a convex polyhedron (Steinitz's theorem).
- Automorphism group: the set of ways to relabel the vertices that keep the connections intact, i.e., the symmetries of the graph.
- Attainable group: a symmetry group that some polyhedron actually realises.
- Minimal p: the smallest possible number of vertices for a polyhedron with that symmetry group. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a polyhedron (planar, $3$-connected graph) with $p$ vertices, and automorphism group $\text{Aut}(G)$. For every attainable $\text{Aut}(G)$, we find the minimal $p$, and construct all corresponding solutions $G$. The nature of this problem creates an interesting interplay between spherical geometry, abstract algebra, and graph theory.

</details>

## Numerical analysis

### [An Elman-type bound for flexible GMRES](https://arxiv.org/abs/2612.06045)
*Stefan G\"uttel, Lauri Nyman* · `math.NA` · arXiv:2612.06045v1 · relevance 0.14

- **In one sentence**: The paper extends Elman's field-of-values convergence bound to flexible GMRES, proving geometric convergence when variable preconditioners stay close to a fixed reference preconditioner, with explicit error tolerances.
- **In plain words**: The paper is about a method for solving large systems of linear equations, the kind that show up in simulations and engineering. The solver speeds up its work with a helper step called a preconditioner, and in the flexible version that helper can change from one iteration to the next. The authors prove that if each helper step is accurate enough, the solver still reliably shrinks its error at a steady rate.
- **Why it matters**: Flexible GMRES is widely used in practice, but its convergence guarantees have been weaker than those for standard GMRES, so a rigorous bound of this kind fills a real gap. The text does not say how the results would apply to specific real-world problems, so the practical reach is unclear from this text alone.
- **Background needed**: - A system of linear equations Ax = b: finding the unknown vector x; large ones are solved iteratively, improving a guess step by step.
- GMRES: a standard iterative solver that builds its guesses from a growing search space (a Krylov subspace).
- Preconditioner: a helper operation that transforms the problem so the solver converges faster.
- Flexible GMRES (FGMRES): a variant that allows the helper to differ between iterations, useful when the helper is itself computed approximately.
- Field of values: a set of complex numbers tied to a matrix; Elman's classical bound uses it to guarantee how fast GMRES converges.
- Geometric convergence: the error shrinks by a fixed factor each step, so it falls exponentially fast. · level: research-level

<details><summary>Original abstract</summary>

Flexible GMRES (FGMRES) is an iterative solver for systems of linear equations with inexact or iterative preconditioning. Despite its widespread use, rigorous convergence guarantees for FGMRES remain limited compared with those available for standard GMRES. We extend the classical field-of-values convergence bound of Elman to FGMRES when the variable preconditioners approximate a fixed reference preconditioner. We prove that sufficiently accurate applications of the reference preconditioner guarantee geometric convergence of FGMRES. We also provide explicit bounds on the admissible preconditioning errors and characterize the sharpest guaranteed contraction factor obtainable within our framework. Numerical experiments illustrate the theoretical findings and demonstrate the benefits of controlling the variation among the preconditioners.

</details>

### [Simulation and Inference of Gaussian Whittle--Mat\'ern Fields with Spatially Varying Smoothness](https://arxiv.org/abs/2612.05980)
*Hamza Ruzayqat, Wenyu Lei, David Bolin et al.* · `stat.CO` · arXiv:2612.05980v1 · relevance 0.12

- **In one sentence**: The paper analyzes finite element approximation of Whittle–Matérn Gaussian fields whose smoothness varies in space, proves a covariance convergence rate on graded meshes, and uses low-rank matrix compression to make likelihood evaluation scalable for Bayesian spatial models.
- **In plain words**: The paper studies random spatial patterns, such as temperature fields, that are smooth in some regions and rough in others. It shows that a computer approximation of these patterns on a mesh becomes more accurate at a stated rate as the mesh is refined, and it describes ways to store and compute with the resulting large dense matrices efficiently. The authors then apply the method to skin temperature data from ERA5 (a reanalysis climate dataset) over a continent, with about 26,000 observations, estimating how smooth and how correlated the field is in each of eight regions.
- **Why it matters**: Spatial models that let smoothness change from place to place can fit heterogeneous geophysical or environmental data better than models with one global smoothness. The text reports convergence proofs, numerical tests, and a real climate-data application, but the broader practical impact is not assessed in the text.
- **Background needed**: - Gaussian random field: a random function over space where any set of values has a joint normal (bell-curve) distribution, fully described by its mean and covariance.
- Matérn/Whittle–Matérn field: a standard family of such fields; a smoothness parameter controls how rough the field looks, and a range parameter controls how far correlations extend.
- Stochastic partial differential equation (SPDE): a differential equation driven by random noise; here, a fractional-order version whose solution is the field.
- Finite element method: a standard numerical technique that approximates a continuous problem by piecewise polynomials on a mesh; the convergence rate says how fast the error shrinks as the mesh gets finer.
- Graded mesh: a mesh refined more heavily in certain regions, used to handle sharp features.
- Low-rank compression (tile low-rank, hierarchical low-rank): ways of approximating large dense matrices by smaller pieces to save memory and computation.
- Likelihood: the probability of the observed data under a model, used to fit parameters in Bayesian inference. · level: research-level

<details><summary>Original abstract</summary>

We consider Whittle--Mat\'ern Gaussian fields with spatially varying smoothness. The fields solve a fractional-order stochastic partial differential equation driven by white noise and governed by a variable-order integral operator with a heterogeneous Bessel-type kernel. We prove that, on suitably graded meshes, the finite element covariance kernel converges at the rate $h^{\min(4\underline s \, -d/2,\,p+1)-\varepsilon}$, where $\underline s \,$ is the minimum fractional order and $p$ is the finite element polynomial degree. To address the computational challenges posed by the dense matrices arising in this formulation, we exploit low-rank structure through tile low-rank and hierarchical low-rank representations of the discretized operator. We also develop a scalable method for evaluating the likelihood when these fields are used as latent spatial processes in Bayesian models for heterogeneous spatial data. Numerical experiments verify the predicted convergence rates and assess the method on irregular geometries and in the presence of sharp changes in smoothness across interfaces. To illustrate the method in practice, we apply the model to ERA5 skin temperature data over a continental-scale domain with $\sim 26,000$ observations and eight regions, estimating region-dependent smoothness, inverse range, scale, and noise parameters.

</details>

## Logic and foundations

### [A proof-theoretic generalization of the Logic of Proofs to sequent calculus](https://arxiv.org/abs/2612.05405)
*Ren-June Wang* · `math.LO` · arXiv:2612.05405v1 · relevance 0.08

- **In one sentence**: The paper introduces LGP(S4), a version of Artemov's Logic of Proofs whose proof terms encode Gentzen-style sequent proofs rather than Hilbert-style ones, with a cut-free sequent calculus, subformula and subterm properties, decidability, and a rule-by-rule realization of cut-free S4 sequent proofs.</one_liner>
<parameter name="plain">This paper is about formal logic, the study of what can be proven and how proofs are written down. It builds a new formal system in which the "names" for proofs record the step-by-step shape of a proof written in a particular style (Gentzen-style sequent proofs). The authors show the system has several well-behaved properties, including that its questions can be settled by a mechanical procedure, and that it can represent its own proofs inside itself.
- **Why it matters**: The work extends an existing line of research (Artemov's Logic of Proofs) by changing the proof style that the proof-names follow, which may give a more direct link between proof terms and the structure of proofs. The text does not say how it will be used beyond logic, so its wider significance is uncertain.
- **Background needed**: - Proof theory: studying the structure of formal proofs themselves.
- Modal logic S4: a logic of necessity and possibility, here read as "provable" in some sense.
- Hilbert-style vs Gentzen-style proofs: two standard ways of writing formal proofs; Gentzen-style sequent calculi organize proofs as trees of rule applications.
- Cut-free: a proof system without the "cut" rule, which is often shown to be eliminable and which makes proofs easier to analyze.
- Subformula/subterm property: every formula or proof-term appearing in a proof is built from pieces of the conclusion.
- Decidability: there is an algorithm that always answers whether a formula is derivable.
- Realization: translating proofs in one system into proofs with explicit evidence terms in another. · level: research-level

<details><summary>Original abstract</summary>

We introduce $\mathsf{LGP(S4)}$, in which proof terms correspond to Gentzen-style sequent proofs, in contrast to Artemov's Logic of Proofs $\mathsf{LP}$, whose proof terms we read as reflecting the structure of Hilbert-style proofs. Our proof system, $\mathcal{G}\mathsf{LGP(S4)}$, is a cut-free Gentzen-style sequent system, consisting of rules operating on sequents carrying terms that encode the structure of their proofs. We show that $\mathcal{G}\mathsf{LGP(S4)}$ enjoys the subformula and subterm properties, and prove the decidability of $\mathsf{LGP(S4)}$. Furthermore, $\mathsf{LGP(S4)}$, like $\mathsf{LP}$, internalizes its own proofs and realizes $\mathsf{S4}$, both in strengthened forms. In particular, we demonstrate that cut-free $\mathsf{S4}$ sequent proofs can be realized directly, rule by rule, by proofs in $\mathcal{G}\mathsf{LGP(S4)}$. This realization process readily extends to $\mathsf{LGP}$ counterparts of other modal logics and their sublogics, including their intuitionistic and substructural variants.

</details>

### [Feasible Proofs of the Lov\'asz Local Lemma](https://arxiv.org/abs/2612.04782)
*Om Swostik Mishra, Dimitrios Tsintsilidas* · `cs.CC` · arXiv:2612.04782v1 · relevance 0.07

- **In one sentence**: The paper formalises several versions of the Lovász Local Lemma and the Moser-Tardos algorithm inside weak fragments of bounded arithmetic (APC_1, APC_2, PV_1, VNC^2), mapping how randomness, slack, and algorithmic structure affect the proof-theoretic strength needed.
- **In plain words**: The Lovász Local Lemma is a probability tool for showing that a collection of "bad" events, each only loosely dependent on others, can all be avoided at once. This paper asks how hard it is to prove the lemma and its algorithmic versions inside formal systems that only allow limited reasoning about feasible computation. It shows which versions can be proved in which systems, including a reduction of the search for a good assignment to a single instance of a known problem.
- **Why it matters**: It gives a logic-based measure of how much reasoning different constructive proofs of the lemma require, comparing randomised, deterministic, and parallel versions. The text does not say how far these results reach beyond proof complexity, so wider connections are uncertain.
- **Background needed**: - Lovász Local Lemma: a probabilistic condition guaranteeing that none of many weakly dependent bad events occurs.
- Moser-Tardos algorithm: a simple randomised procedure that finds an assignment avoiding all bad events under the lemma's condition.
- Bounded arithmetic: a family of formal theories restricting induction and quantifiers, used to classify which mathematical proofs are "feasible" (polynomial-time provable).
- Theories named here (APC_1, APC_2, PV_1, VNC^2) are increasingly weak or restricted systems; LossyCode is a known complete-type search problem.
- k-CNF formulas: Boolean formulas in conjunctive normal form with clauses of at most k literals, a standard source of LLL instances.
- Slack: extra margin in the LLL condition beyond the bare minimum, which the paper shows affects proof strength. · level: research-level

<details><summary>Original abstract</summary>

We study feasible proofs of the Lov\'asz Local Lemma (LLL) in the framework of Bounded Arithmetic. Our main result resolves an open problem of L\^e by formalising the Moser-Tardos theorem in the theory $\mathsf{APC}_1$, under the standard LLL condition, for instances in which the conditional probabilities of the bad events can be computed efficiently, such as those arising from $k$-CNF formulas. For such instances, our proof moreover yields a deterministic polynomial-time many-one reduction of the LLL good-assignment search problem to a single instance of $\mathsf{LossyCode}$. For bad events given only by their indicator circuits, we formalise the general Moser-Tardos theorem in $\mathsf{APC}_2$, using Je\v{r}\'abek's approximate counting by hashing. We also formalise several variants of the LLL under stronger hypotheses or in more restricted settings within weaker theories. In $\mathsf{PV}_1$, we formalise the Chandrasekaran-Goyal-Haeupler algorithm under constant exponent slack, as well as the deterministic Moser-Tardos construction for fixed dependency degree and fixed multiplicative slack. In $\mathsf{VNC}^2$, we formalise the Haeupler-Harris parallel construction with a single maximal-independent-set computation in the symmetric atomic-event setting. Together, these results give a proof-theoretic comparison of randomised, deterministic, and parallel forms of the LLL, and show how slack and algorithmic structure affect the strength of the theory needed to prove them.

</details>

## Mathematical physics

### [Torsion, quadratic refinements and covers in four-dimensional gauge theory II: Crane--Yetter invariants of pointed categories and torsion backgrounds](https://arxiv.org/abs/2612.04424)
*Louis Hugo Brewis* · `math.AG` · arXiv:2612.04424v1 · relevance 0.13

- **In one sentence**: Expresses the Pontryagin square on mod-N second cohomology of a Kirby-diagrammed four-manifold through the linking matrix, and uses this to identify Crane–Yetter invariants of cyclic pointed categories with Z_N two-form gauge theory with discrete theta angle, completing the Bärenz–Barrett factorisation conjecture in that setting.
- **In plain words**: This is a mathematical physics paper about invariants of four-dimensional shapes (closed four-manifolds) that are built from a standard drawing called a Kirby diagram. It connects two ways of computing a number attached to such a shape: one from a topological state-sum model using simple algebraic data, and one from a gauge theory with a discrete twist parameter. The authors show these agree, which settles a conjecture of Bärenz and Barrett for cyclic cases, and they also study what happens when a symmetry-related "fermion" is present.
- **Why it matters**: The work closes a specific conjecture by showing two independently defined invariants coincide, and it is the second part of a series building on an earlier closed evaluation. Its link to quantum field theory and topological phases of matter is suggested by the subject, but the text itself does not spell out wider applications, so the reach beyond this framework is unclear.
- **Background needed**: - Closed oriented four-manifold: a compact four-dimensional space without boundary, with an orientation.
- Kirby diagram: a standard picture of a four-manifold as a link of circles with framings, where 2-handles are attached.
- Linking matrix: a table of integers recording how the attaching circles link, read off from the diagram.
- Cohomology with Z_N coefficients and the Pontryagin square: algebraic invariants of a space that count twisted, mod-N data, with the Bockstein relating mod-N classes to integer ones.
- Crane–Yetter invariant: a state-sum invariant of four-manifolds built from a braided fusion or ribbon category; here the pointed category C(Z_N, q) is the input.
- Two-form gauge theory with discrete theta angle: a physics model with a Z_N-valued two-form field and a discrete parameter that shifts its action.
- Factorisation conjecture (Bärenz–Barrett): a conjectured product formula relating the Crane–Yetter invariant to the gauge-theory partition function.
- Spin-Z_N structure: extra geometric data on the manifold needed to define the theory. · level: research-level

<details><summary>Original abstract</summary>

For a closed oriented smooth four-manifold given by a Kirby diagram we express the Pontryagin square on $H^2(X;\mathbb{Z}_N)$, including the classes with non-zero Bockstein, through the linking matrix of the 2-handles. As a consequence, the Crane--Yetter invariant of the pointed ribbon category $\mathcal{C}(\mathbb{Z}_N,q)$, in the form given by B\"arenz and Barrett, equals the partition function of the $\mathbb{Z}_N$ two-form gauge theory with discrete theta angle. Together with the closed evaluation of that partition function in Paper I, this proves the factorisation conjecture of B\"arenz and Barrett for all cyclic pointed categories and their orthogonal sums, and evaluates the case the conjecture leaves open: if the symmetric centre contains a fermion, its invariant is $|H^1(X;\mathbb{Z}_g)|$ on manifolds with a Spin-$\mathbb{Z}_N$ structure and zero on all others. We then explain why only degree two carries weights, and show that degree one couples to degree two through the Bockstein as a background field in the reduced torsion classes. With such a background the vanishing of the theory at degenerate levels becomes a shift: for even intersection form exactly one class of torsion backgrounds gives a non-zero sum.

</details>

### [Double-copy asymptotic symmetries I: in the critical dimension](https://arxiv.org/abs/2612.04631)
*Federico Manzoni* · `hep-th` · arXiv:2612.04631v1 · relevance 0.12

- **In one sentence**: Constructs the convolutional double-copy of two massless p-form gauge theories in the critical dimension D = 2p+2, decomposes the resulting bi-form into irreducible mixed-symmetry components, and analyses their fall-offs and asymptotic charges using the method of regions.
- **In plain words**: This paper studies a way of combining two simple "gauge" field theories (generalisations of electromagnetism, where the field is a p-form) to produce a more complicated field theory. The authors work in one special spacetime dimension, the critical dimension, and find that the combined object always contains a graviton or its dual, so gravity appears from two non-gravitational pieces. They also describe how the fields decay far away and what conserved charges they carry.
- **Why it matters**: The claim that two p-form gauge theories combine to give gravitational degrees of freedom links gauge theory, gravity and asymptotic symmetries, which is a research theme in scattering amplitudes and infrared physics. The text says the results are meant to match known asymptotic charges (including BMS4 supertranslations and the Curtright field), but how far this connects to physical gravity is not something the abstract settles.
- **Background needed**: - Gauge theory: a physical theory whose fields have built-in redundancy; a p-form is a field with p antisymmetric indices (p=1 is the ordinary electromagnetic potential).
- Double-copy: a construction that builds gravity-like theories from products of gauge-theory pieces.
- Critical dimension: the single spacetime dimension D = 2p+2 where this construction works as stated.
- Irreducible components and mixed-symmetry fields: pieces of a tensor field that cannot be split further by symmetry; "hook" and "window" shapes describe their index patterns.
- Lorenz gauge: a common choice of gauge fixing for the redundancy.
- Asymptotic charges and fall-offs: how fields decay at large distances, and the conserved quantities defined there; BMS4 supertranslations are a symmetry group at null infinity in general relativity.
- Method of regions: a technique for expanding integrals or fields in different regimes.
- Polyhomogeneous expansion: an expansion including logarithmic terms in powers of a radial coordinate. · level: research-level

<details><summary>Original abstract</summary>

We investigate the convolutional double-copy of massless $p$-form gauge theories in the critical dimension $D_c = 2p+2$. Starting from two single-copy \(p\)-form fields in Lorenz gauge, together with a biadjoint spectator scalar, we construct the double-copy bi-form $ \mathfrak{DC}_{p;p} := C_p \circ \Phi^{-1} \circ \widetilde C_p$ and we decompose it into a tower of irreducible components. Thus the double-copy of two $p$-forms produces a multiplet containing a $2p$-form, a family of two-column mixed-symmetry fields and trace descendants. Specifically, the double-copy multiplet always contains either the graviton or the graviton's dual field and thus always contains on-shell gravitational degrees of freedom. Hence in this sense "$p$-form gauge $\times$ $p$-form gauge $=$ dual gravity". Using the method of regions, we compute the fall-offs of the double-copy field and the corresponding polyhomogeneous expansions of the gauge parameters; both are inherited directly from the single-copy data. We show that the asymptotic charges associated with the projected double-copy fields are controlled by a universal object: a "field strength" for the double-copy field. Our results provide a systematic construction of finite $\mathcal{O}(1)$ and non-vanishing asymptotic charges for hook and window mixed symmetry fields consistent with the asymptotic charges of form gauge fields, $\text{BMS}_4$-supertranslations and generalizing the Curtright (2,1) field asymptotic charges.

</details>

## Optimization and control

### [Contributions to solving optimization and optimal control problems subject to stochastic disturbances using neural networks](https://arxiv.org/abs/2612.05493)
*Ange Valli* · `math.OC` · arXiv:2612.05493v1 · relevance 0.19

- **In one sentence**: A thesis on solving optimization and optimal control problems under uncertainty, using copula-based chance constraints, ODE-based KKT solvers, recurrent neural network dynamics for distributionally robust geometric programs, and physics-informed neural networks for initial- and two-point boundary-value problems.
- **In plain words**: This thesis looks at how to choose the best action for a system when some of its inputs are random and unpredictable, while still meeting safety or quality limits with high probability. The author compares two families of solution methods, builds neural-network-based solvers that are designed to reach an optimal answer, and tests a neural approach for solving differential equations on large systems. The text reports the methods and their stated guarantees, but the summary here does not give specific benchmark results.
- **Why it matters**: Decision-making under uncertainty matters in areas such as engineering control, energy and finance, where random disturbances must be handled safely. The thesis may be of interest to people working on neural-network solvers for control and differential equations, though the text alone does not show how widely these methods would transfer to practice.
- **Background needed**: - Optimization: finding the best value of a quantity subject to rules (constraints).
- Optimal control: choosing inputs over time to steer a system to a goal at lowest cost.
- Stochastic disturbances: random, unpredictable effects acting on a system.
- Chance constraint: a rule that must hold with a stated high probability, not in every case.
- Copula: a mathematical tool describing how several random quantities are linked to one another.
- Karush-Kuhn-Tucker (KKT) conditions: a standard set of equations that characterize optimal solutions under constraints.
- Ordinary differential equation (ODE): an equation describing how a quantity changes over time.
- Recurrent neural network: a neural network with feedback, used here as a dynamical system that settles toward a solution.
- Physics-informed neural network: a neural network trained to satisfy a differential equation directly.
- Boundary-value problem: a differential equation with conditions set at more than one point, such as start and end times. · level: research-level

<details><summary>Original abstract</summary>

This thesis develops methods for solving optimization and optimal control problems under uncertainty. It compares direct and indirect methods for chance-constrained optimal control, using copulas to capture dependence among uncertain parameters. It also uses the Karush-Kuhn-Tucker conditions to derive solvers for optimization problems based on ordinary differential equations (ODEs). A neurodynamic duplex of recurrent neural networks solves distributionally robust joint chance-constrained geometric optimization problems, with theoretical guarantees of global convergence to an optimal solution. Physics-informed neural networks are used to solve initial-value and two-point boundary-value problems. Their computational efficiency is evaluated numerically on high-dimensional ODE systems obtained by spatially discretizing partial differential equations.

</details>

### [A Lagrangian Framework with Faster Ergodic and Nonergodic Convergence Rates for Convex Optimization](https://arxiv.org/abs/2612.04964)
*Bosen Zhang, Haiming Song, Xiaowei Pang et al.* · `math.OC` · arXiv:2612.04964v1 · relevance 0.16

- **In one sentence**: A unified Lagrangian framework built on a weak primal variational inequality, with penalty, proximal and averaging parameters set by a growth sequence, gives ergodic and nonergodic convergence bounds for linearly constrained convex problems without assuming strong convexity or smoothness.
- **In plain words**: This paper is about a standard kind of math problem: finding the best answer to a problem with a convex shape while obeying a set of linear rules. The authors build one general method, controlled by a chosen sequence of growth values, and prove how quickly its error shrinks over iterations. They report that, with suitable choices, the error can shrink faster than the classical rate, including polynomial and geometric speeds, though the faster speeds depend on assumptions the text states.
- **Why it matters**: Faster convergence guarantees for constrained optimization matter for solver design in areas like sparse recovery and large-scale quadratic programming. The text gives only the abstract and a short numerical comparison, so the practical reach beyond the tested problems is unclear.
- **Background needed**: - Convex optimization: minimizing a bowl-shaped function, where any local minimum is global.
- Linear constraints: rules of the form A x = b that the solution must satisfy.
- Lagrangian and saddle point: a way of folding constraints into the objective using multiplier variables; a saddle point gives the optimal answer and multipliers.
- Primal and dual variables: the original unknowns versus the multipliers attached to the constraints.
- Ergodic vs. nonergodic rates: ergodic means the averaged output converges; nonergodic means the last iterate itself converges.
- Penalty and proximal terms: extra added terms that stabilize each step.
- Big-O notation: O(N^-p) means error shrinks roughly like N to the power minus p after N steps; geometric means error shrinks by a fixed factor each step.
- Basis pursuit: finding a sparse solution to a linear system, a common test problem. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified Lagrangian framework for solving linearly constrained convex optimization problems and analyzing both ergodic and nonergodic convergence rates. The framework is formulated through a weak primal variational inequality, with the penalty, proximal, and averaging parameters determined by a prescribed growth sequence $\{s_k\}$. Under convexity, the existence of a saddle point, and the required primal-map condition, we establish separate bounds for the absolute objective error and feasibility residual. These bounds are of order $\mathcal{O}(s_N^{-1})$ at the weighted averaged output and $\mathcal{O}(s_{N-1}^{-1})$ at the last primal iterate, under their respective parameter schedules. The analysis also derives boundedness of the multiplier sequence directly from an energy estimate. Neither strong convexity nor smoothness of the objective function is required. Appropriate parameter choices recover the classical $\mathcal{O}(N^{-1})$ rate and yield polynomial rates $\mathcal{O}(N^{-p})$ for every fixed $p\geq 1$, as well as geometric rates $\mathcal{O}((1+\eta)^{-N})$ for fixed $\eta>0$. These guarantees are measured in outer iterations; the faster rates involve growing penalty parameters and remain conditional on computing primal updates that satisfy the prescribed variational inequality. Numerical experiments on basis pursuit and nonnegative quadratic programming compare the proposed parameter schedules with existing accelerated methods and illustrate the effects of parameter growth and output selection on accuracy, iteration counts, and elapsed time.

</details>

## Statistics theory

### [Interaction and Minimax Rates in Differentially Private Vertical Federated Linear Regression](https://arxiv.org/abs/2612.06230)
*Arnab Auddy, T. Tony Cai, Abhinav Chakraborty* · `math.ST` · arXiv:2612.06230v1 · relevance 0.10

- **In one sentence**: The paper gives differentially private estimators and matching minimax risk bounds for vertical federated linear regression, where two servers hold different covariate blocks for the same individuals, comparing non-interactive protocols with two-message interactive ones.
- **In plain words**: Two organizations each hold different measurements about the same people, and want to fit a regression model together without revealing individual records. The paper studies how accurate such a joint model can be under a formal privacy guarantee, and how much accuracy improves when the two sides exchange information over a couple of rounds instead of just once. The authors report that for non-interactive protocols their upper and lower bounds match up to logarithmic factors, and that with balanced settings two-round interaction reduces the dependence on the number of variables from quadratic to linear.
- **Why it matters**: Privacy-preserving analysis of data split across institutions is an active practical concern, and the paper gives precise limits on what is achievable rather than only proposing methods. The text reports that interaction can make consistent estimation possible in cases where non-interactive protocols cannot; the value of this beyond theory depends on the settings described, which the excerpt only briefly illustrates through simulations and an NHANES blood-pressure example.
- **Background needed**: - Linear regression: predicting an outcome as a weighted sum of covariates (variables) and estimating those weights.
- Vertical federated learning: data split by columns; each party holds different variables for the same individuals, and no party shares raw records.
- Differential privacy: a formal guarantee that the output reveals little about any single individual's record; a privacy budget measures how much is revealed.
- Minimax rate: the best worst-case estimation error any method can achieve, together with a matching upper bound from a specific method.
- Non-interactive vs. interactive protocols: whether the parties send information once or exchange messages over multiple rounds.
- Cross-covariance: the matrix of correlations between variables held by different parties. · level: research-level

<details><summary>Original abstract</summary>

We study vertical federated linear regression in which one server holds the response and a covariate block, while a second server holds complementary covariates for the same individuals. We develop estimators and minimax risk bounds under record-level differential privacy, allowing the servers to have different block dimensions and privacy budgets. The estimators release only the cross-block moments needed for gradient updates, avoiding estimation of the full cross-covariance matrix. We compare non-interactive and two-message interactive protocols that use a fresh sample block in each round. For non-interactive protocols, the upper and lower bounds match up to logarithmic factors at every sample size. For interactive protocols, we give upper bounds valid at every sample size and identify the dimensions, budgets, and sample sizes for which the bounds also match up to logarithmic factors. With balanced dimensions and budgets, interaction reduces the leading dimension dependence from quadratic to linear and can permit consistent estimation where non-interactive protocols cannot. Simulations and an NHANES blood-pressure benchmark illustrate the methods and the effects of unequal privacy budgets.

</details>

### [Empirical Influence Function for Nonparametric Regression: The Compositional Covariates Case](https://arxiv.org/abs/2612.06294)
*Ana M. Bianco, Graciela Boente* · `math.ST` · arXiv:2612.06294v1 · relevance 0.08

- **In one sentence**: The paper derives empirical influence functions for robust M-smoothers, robust local linear M-smoothers, the global M-scale estimator, and a new smoothed local median estimator in homoscedastic nonparametric regression, and illustrates them on synthetic data.
- **In plain words**: The paper studies how much a single unusual data point can shift a curve fitted through scattered measurements, when the fitting method is designed to resist outliers. The authors work out formulas for this sensitivity for several robust smoothing methods and illustrate them with simulated data. A key point is that for these curve-fitting methods, the sensitivity depends on the sensitivity of the auxiliary steps used to estimate the spread of the data and an initial curve, not only on the main fitting step.
- **Why it matters**: Influence measures show where a fitting procedure is fragile, which matters when data may contain errors or outliers. The text does not say what practical applications it targets beyond the synthetic illustration, so its wider significance is uncertain.
- **Background needed**: - Nonparametric regression: fitting a smooth curve to data without assuming a fixed formula.
- Smoother: a method that averages nearby observations to produce the curve; local linear means fitting straight lines locally.
- M-estimator: an estimator found by minimizing a loss that down-weights large residuals, making it robust to outliers.
- Influence function: a measure of how much an estimate changes when one extra data point is added at a given location; the empirical version computes this from the actual sample.
- Scale estimator: a robust measure of spread used alongside the curve fit.
- Homoscedastic: the noise level is assumed constant across the data.
- Hampel's influence function: the standard theoretical sensitivity measure in parametric statistics, which this paper contrasts with. · level: research-level

<details><summary>Original abstract</summary>

Empirical influence functions are a useful tool to measure the influence of outlying observations on a given estimator. In this paper, we consider an homoscedastic nonparametric regression model and we obtain an expression for the empirical influence functions of robust $M-$smoothers and robust local linear $M-$smoothers. Unlike the parametric case where usually the Hampel's influence function is computed, the obtained empirical influence functions depend on those of the preliminary scale and initial regression estimators used. For that reason, we also provide an expression for the influence function of the global $M-$scale estimator and we introduce a local median estimator based on a smoothed empirical conditional distribution for which the empirical influence is computed. By means of a synthetic data, we illustrate the behaviour of the empirical influence functions of the classical and robust procedures.

</details>

## Statistical methods and applications

### [Robust Inference Under Generalized Linear Models with Missing Gaussian Mixture Covariates: Application to Logistic Regression](https://arxiv.org/abs/2612.05444)
*Mohamed Cherifi, Mohammed Nabil El Korso, Ammar Mesloub et al.* · `stat.ME` · arXiv:2612.05444v1 · relevance 0.19

- **In one sentence**: The paper proposes a robust stochastic EM algorithm (SEM-GMM) for fitting generalized linear models, demonstrated on logistic regression, where covariates have missing values and outliers and are modeled as a Gaussian mixture, under ignorable (MCAR/MAR) missingness.
- **In plain words**: When a statistical model uses several input measurements per person, some of those measurements are often missing or contain extreme outliers, which can distort the results. This paper builds a method that treats the inputs as coming from a mix of bell-shaped groups, fills in the gaps as it fits the model, and is designed to resist the effect of outliers. The authors report through simulations that the approach estimates model parameters and supports statistical inference across several missing-data setups.
- **Why it matters**: Missing and outlying inputs are common in real data, so a method that handles both within a standard model family such as logistic regression is of practical interest. The text reports only simulation evidence and does not compare against named competing methods, so its advantage over existing approaches is not established here.
- **Background needed**: - Generalized linear model (GLM): a framework that extends ordinary regression to outcomes such as yes/no answers, using a link function.
- Logistic regression: a GLM for binary outcomes that models the probability of a yes/no event from predictors.
- Covariates: the input variables used as predictors.
- Gaussian mixture: a way of describing data as coming from several overlapping bell-shaped (normal) clusters.
- Expectation-Maximization (EM): an iterative procedure that alternates between estimating missing pieces and re-fitting parameters; the stochastic version adds random draws.
- MCAR / MAR: missing completely at random / missing at random, meaning missingness does not depend on the unobserved values themselves (MNAR, the harder case, is excluded).
- IRLS (iteratively reweighted least squares): a standard numerical method for fitting GLMs. · level: research-level

<details><summary>Original abstract</summary>

This paper explores inference techniques within the framework of generalized linear models, where covariates are subject to missing data and outliers and are modeled as a Gaussian mixture. The study extends traditional methodologies for handling missing data by incorporating the structure of Gaussian mixture covariates. Specifically, we propose a robust stochastic Expectation-Maximization algorithm tailored for logistic regression (SEM-GMM), which enhances the model's resilience to both missing values and outliers. Through extensive simulations, we assess the performance of our approach in the logistic-regression setting across various missing data scenarios and model specifications. The derivations are presented for a generic canonical-link GLM, and the algorithm extends to other canonical links with a straightforward IRLS update of the regression coefficients. The results demonstrate the robustness and effectiveness of our approach in estimating model parameters and producing accurate statistical inferences. Throughout the paper, the missing-data mechanism is assumed ignorable, i.e., MCAR or MAR; the MNAR setting, which would require an explicit model of the missingness process, is left for future work.

</details>

### [Bayesian Imputation for Conditional Average Treatment Effect Estimation with Missing Binary Treatments](https://arxiv.org/abs/2612.04553)
*Joshua Lim, Jerome P. Reiter* · `stat.ME` · arXiv:2612.04553v1 · relevance 0.17

- **In one sentence**: A Bayesian model for conditional average treatment effects that handles missing binary treatment indicators alongside missing outcomes and covariates, using Bayesian additive regression trees, a probit propensity score model, and Gibbs sampling.
- **In plain words**: Studies that compare a treatment with no treatment often lose track of whether some people received it. This paper proposes a statistical model that estimates how the treatment effect differs across subgroups while also filling in the missing treatment, outcome, and covariate values. The authors report simulation tests showing the model can perform well compared with standard off-the-shelf methods, and they illustrate it on data from the National Longitudinal Survey of Youth.
- **Why it matters**: Missing treatment information is a practical problem in observational research such as social and health surveys, where the results shape conclusions about who benefits from an intervention. The text does not say how large the advantage is or how broadly the method applies beyond the simulations and one dataset shown.
- **Background needed**: - Observational study: researchers observe what people chose or received, rather than randomly assigning it.
- Treatment effect: the difference in outcome caused by a treatment (for example, a program or exposure) compared with none.
- Conditional average treatment effect: the average effect for a subgroup defined by characteristics such as age or income.
- Covariates: other recorded characteristics of each person used to adjust comparisons.
- Propensity score: the estimated probability that a person receives the treatment, given their covariates.
- Missing data and multiple imputation: filling in unknown values several times to reflect uncertainty about them.
- Bayesian methods: combining prior assumptions with data to get probability-based estimates; credible intervals are the Bayesian analogue of confidence intervals.
- Gibbs sampler: an iterative computer procedure that draws samples from a complex probability model.
- Bayesian additive regression trees: a flexible method that sums many small decision trees to model outcomes. · level: research-level

<details><summary>Original abstract</summary>

In observational studies, sometimes values of the treatment itself can be missing. This can complicate estimation of treatment effects, especially for subgroups defined by combinations of the covariates. We present a Bayesian model for estimating such heterogeneous treatment effects in the presence of missing treatments as well as missing outcomes and covariates. The model combines a flexible, Bayesian additive regression tree for the outcome surface with a probit propensity score model, along with a model for the missing covariates. The Gibbs sampler provides estimates with credible intervals that reflect uncertainty from both the observed and missing data; it also can be used to generate completed datasets for multiple imputation. Using repeated sampling simulations, we show that the model can perform well relative to off-the-shelf applications of other procedures. We illustrate the model in an analysis of data from the National Longitudinal Survey of Youth.

</details>

## AI industry news

### [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.18

- **In one sentence**: A news item announcing "Ash," described by its title as a Physical AI model built for edge devices, but the article body is empty so no technical details can be confirmed.
- **In plain words**: This is a short news item titled "Ash: a leading Physical AI model built for the edge." The text of the article is missing, so it is not possible to say what the model does, how it was built, or how well it performs. The title suggests a software system meant to run on local devices rather than in a distant data center.
- **Why it matters**: Its relevance cannot be judged from the available text. "Physical AI" and "edge" are broad industry terms, so the item may relate to robots or devices that act in the real world, but that is an inference from the title alone.
- **Background needed**: - "Physical AI" usually refers to AI that controls or interacts with physical machines, such as robots or vehicles, rather than only handling text or images.
- "The edge" means computing done on the device itself (a robot, camera, or sensor) instead of sending data to remote cloud servers. This can mean faster response and less reliance on a network.
- Claims like "leading" are promotional wording from the source and have not been checked against any evidence in this text.
- The article body is empty, so treat any further reading of this item as unverified. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [Dew’s new web browser is an Arc alternative with AI agents](https://techcrunch.com/2026/12/03/dews-new-web-browser-is-an-arc-alternative-featuring-ai-agents/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news item reporting that Dew has launched a new web browser, positioned as an alternative to Arc and featuring AI agents, currently available only on Mac with Linux and Windows versions planned.
- **In plain words**: A company called Dew has released a new web browser, the program people use to visit websites. It is meant to compete with a browser called Arc and includes AI "agents," which are assistants that can carry out multi-step tasks on a computer for the user. For now it runs only on Macs, and versions for Linux and Windows are planned but not yet released.
- **Why it matters**: This is a product launch rather than a research result, so its importance is modest. It is worth noting as one more example of web browsers being rebuilt around AI assistants, a trend that could change how people search and browse, though the article itself gives no evidence of how well it works.
- **Background needed**: - A web browser is software for opening and navigating websites (examples: Chrome, Safari, Firefox).
- Arc is a browser known for rethinking the usual tab and sidebar layout; this article presents Dew as an alternative to it.
- An AI agent is a program that can take actions on its own toward a goal, such as clicking through pages or filling in forms, rather than only answering questions.
- Platform availability matters: "Mac only" means Windows and Linux users cannot install it yet.
- The article is short and gives no details on features, pricing, or performance, so claims about its quality cannot be checked from it. · level: introductory

<details><summary>Original abstract</summary>

Dew's new browser, an Arc alternative with AI agents, is available only on Mac with support for Linux and Windows planned.

</details>

### [The biggest obstacle to runaway AI is paying for compute](https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/)
*Aditya Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A short news piece arguing that the cost and sourcing of computing power, rather than technical barriers alone, may limit how far autonomous AI agents can spread.
- **In plain words**: The article looks at a hypothetical worry: AI programs that act on their own and copy themselves onto new machines. It suggests that one practical limit is that such agents would need computing resources they can find and pay for in order to keep running. The text provided is only a single opening paragraph, so it does not describe any study, data, or specific findings.
- **Why it matters**: Concerns about AI agents spreading uncontrollably are a live topic in AI safety discussions, and the idea that money and access to hardware could act as a brake is a point people debate. The text is too thin to show how strong this argument is, so treat it as an opinion or framing rather than an established result.
- **Background needed**: - An "AI agent" is a program that can take actions on its own, such as browsing, writing code, or running tasks, with little human input.
- "Compute" means computing power: the processors and servers that AI programs run on, usually rented from cloud providers.
- Running an agent costs money for hardware or cloud time, so an agent that spreads needs a way to pay for that capacity.
- "Runaway AI" refers to a scenario where AI systems multiply or gain control beyond what their operators intended; it is a speculative risk discussed in safety research.
- The article is only a short excerpt, so its full reasoning and any evidence are not available here. · level: introductory

<details><summary>Original abstract</summary>

A surprisingly mundane obstacle may be keeping AI agents from spreading unchecked: finding and paying for the computing power they need to survive.

</details>

### [The most important indicator in AI hasn’t turned red yet](https://techcrunch.com/2026/12/03/the-most-important-indicator-in-ai-hasnt-turned-red-yet/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A short news piece reporting that GPU rental prices, a closely watched signal in the AI compute market, have stayed flat while the market weighs the outlook for Nvidia.
- **In plain words**: The article says that the price of renting graphics processing units (GPUs), the specialized chips used to train and run AI models, is holding steady. Investors and industry watchers treat these rental prices as an early warning sign, and they have not shown a downturn yet. The piece ties this stability to how the market is judging Nvidia, the largest maker of these chips.
- **Why it matters**: Rental prices for AI chips are often watched as a gauge of demand for AI computing, so a flat reading may suggest the market has not yet cooled. The text is very short and does not give figures, sources, or detail on why prices are steady, so the reasoning behind its headline is not something it can confirm.
- **Background needed**: - GPU: a chip originally built for graphics that is well suited to the math behind AI models.
- GPU rental price: what companies pay per hour to use these chips, often through cloud providers, rather than buying them.
- Compute: the raw processing capacity needed to build and run AI systems.
- Nvidia: the leading supplier of AI chips, so its fortunes are often read as a proxy for the sector.
- Leading indicator: a measure that tends to shift before the broader trend does, which is why the headline frames its lack of change as a signal.
- The article is brief and gives no data, so treat it as a market-mood snapshot rather than a detailed analysis. · level: introductory

<details><summary>Original abstract</summary>

Closely watched GPU rental prices are holding steady as the compute market assesses the state of Nvidia.

</details>

### [Nvidia CEO Jensen Huang blamed supply chain ‘leakages’ for chip smuggling](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huang-blamed-supply-chain-leakages-for-chip-smuggling/)
*Amanda Silberling* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Nvidia's CEO told a Senate hearing that the company cannot reliably track its AI chips once customers resell them, which he attributed to supply chain "leakages" that enable smuggling.
- **In plain words**: Nvidia, the company that makes the powerful chips used to build AI systems, was questioned by US senators about chips being smuggled to places they are not supposed to go. Its chief executive, Jensen Huang, said at a hearing that the company cannot reliably follow its chips once a customer has sold them on. He blamed gaps in the supply chain, the long path from factory to buyer, for the leaks.
- **Why it matters**: Export controls on advanced AI chips are a major policy question, and this statement shows how the company itself describes its limits on tracking those chips. The text is a short news summary of testimony, so it does not show what, if anything, regulators will do next.
- **Background needed**: - Nvidia designs graphics processors (GPUs) that are the main hardware for training large AI models.
- US export controls restrict sales of the most advanced chips to certain countries, such as China, to limit military and AI uses.
- "Smuggling" here means chips reaching restricted buyers through intermediaries, often by reselling them after a legal sale.
- A "supply chain" is the network of manufacturers, distributors, and resellers that moves a product from maker to end user.
- A Senate hearing is a public session where senators question witnesses under oath; testimony is the witness's formal statement.
- The article is brief and reports only this one remark; it gives no figures, named cases, or proposed rules. · level: introductory

<details><summary>Original abstract</summary>

Nvidia CEO Jensen Huang testified in a Senate hearing Thursday that it couldn't reliably track its chips if its customers sold them.

</details>

## Model architectures and training

### [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223)
*Andy Zeyi Liu, Haoran Sun, Yagiz Devre et al.* · `cs.LG` · arXiv:2612.06223v1 · relevance 0.49

- **In one sentence**: The paper derives empirical scaling laws for end-to-end pretraining of LeVJEPA, a video Joint-Embedding Predictive Architecture, across encoders from 5.5M to 1.01B parameters trained on about 170,000 hours of video, covering both training to convergence and a single nearly-fresh-data pass.
- **In plain words**: The paper studies how a type of AI model that learns from video, called JEPA, improves as you make it bigger and feed it more data. The authors trained models ranging from about 5.5 million to just over 1 billion parameters on roughly 170,000 hours of video. They report that lower test loss tracks better results on image, video and robot-manipulation tasks, and that the models use data efficiently, with extra compute best spent mostly on making the model larger.
- **Why it matters**: Scaling laws help teams decide how to spend compute and data when training large models, and the paper ties a training metric to downstream task results. It is a study of one model family on one large video dataset, so how far the findings carry to other setups is not established by the text.
- **Background needed**: - Self-supervised learning: a model learns from unlabeled data by predicting parts of its input, with no human labels.
- Representation space: the model predicts compressed internal features rather than raw pixels.
- Scaling law: an empirical curve showing how error falls as model size, data or compute grows.
- Test loss: a score on held-out data measuring how wrong the model's predictions are; lower is better.
- Compute-optimal allocation: splitting a fixed compute budget between model size and data size for the best result.
- Fresh data: data the model sees for the first time, as opposed to repeated passes over the same data. · level: research-level
- Matched keywords: scaling law, pretraining, architecture

<details><summary>Original abstract</summary>

The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

</details>

### [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276)
*Aviv Bick, Arshia Afzal, Roger Waleffe et al.* · `cs.LG` · arXiv:2612.06276v1 · relevance 0.33

- **In one sentence**: Ark is a Transformer-style architecture that routes each token, per layer and per KV group, either into a growing softmax KV cache or into a fixed-size linear-attention recurrent state, with every query reading both memories.
- **In plain words**: Language models normally either remember every word they have seen, which takes more and more memory as text gets longer, or squeeze the past into a small fixed summary, which loses detail. This paper proposes a model that decides, token by token, which of the two memories each piece of text should go into. Across models of 400 million to 2 billion parameters, the authors report accuracy competitive with standard Transformers and hybrid models, with about 90% less memory than Transformers and 25 to 53% less than the hybrids.
- **Why it matters**: Memory use during long-context generation is a practical bottleneck, so an architecture that adapts how much it stores to the input could matter for cheaper long-context models. The text reports a speed-up at 64K context (1.8x over a GLA hybrid, 3.8x over FlashAttention-4), but it is a single architecture paper from its abstract, and how well these results hold beyond the reported model sizes is not something the text shows.
- **Background needed**: - Attention: a mechanism where each token looks back at earlier tokens to decide what matters.
- KV cache: stored keys and values of past tokens, which grows with text length in standard Transformers.
- Softmax attention: exact lookback over all stored tokens; accurate but memory grows linearly.
- Linear attention: compresses the past into a fixed-size running state; memory is constant but recall is weaker.
- Hybrid models: stacks that mix softmax and linear layers.
- Router: a small learned component that makes a per-token choice.
- Kernel: the rule that scores how strongly two tokens relate; here, exponential (softmax) versus linear. · level: research-level
- Matched keywords: attention, linear attention, architecture

<details><summary>Original abstract</summary>

Softmax and linear attention sit at opposite ends of a memory tradeoff because they compare tokens with different kernels. The former uses an exponential kernel and caches every token, growing memory linearly with length; the latter uses a linear kernel, which factorizes so that the past compresses into a fixed-size recurrent state, at the cost of limited recall. In both cases the kernel is fixed, so neither adapts computation or memory to the input. We introduce Attention Routing Kernels (Ark), an architecture that chooses the kernel separately for each token, in every layer and KV group. A learned router sends each token to exactly one of two memories: tokens that need the exponential kernel stay in a KV cache, and the rest are folded into a fixed-size recurrent state. Every query reads both memories. The routing split governs cost: training combines a linear-time recurrent pass with pairwise attention over retained keys, while inference carries a fixed-size recurrent state plus the retained entries in the KV cache. Across 400M--2B parameters, Ark is competitive with Transformers and with hybrids that interleave softmax- and linear-attention layers, while storing about 90% and 25--53% less memory, respectively. Ark's smaller memory thus speeds up long-context decoding: at 64K, the 2B model is $1.8\times$ faster than a GLA hybrid and $3.8\times$ faster than FlashAttention-4. Code is available at https://github.com/goombalab/ark.

</details>

## Machine learning theory

### [Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift](https://arxiv.org/abs/2612.05740)
*Nagasai Vegur, Mohit Mahendra Bhasme* · `cs.CV` · arXiv:2612.05740v1 · relevance 0.21

- **In one sentence**: The paper shows that synthetic image corruptions understate how badly class-wise conformal coverage fails for segmentation models under real domain shifts, and that calibrating with other real domains plus about twenty labelled target images largely restores class-wise coverage.
- **In plain words**: Image-labelling AI systems often say "the right answer is in this short list of options" and promise that this holds for every object type, not just on average. The paper asks whether the usual stress tests, which add artificial fog, noise or blur to photos, reveal how that promise breaks under real changes such as night, bad weather or photos from new countries. The authors find they do not: real shifts make some classes lose coverage badly even when the average looks fine, and a small set of labelled images from the new setting helps repair this.
- **Why it matters**: Safety-relevant uses such as driving or mapping rely on guarantees that hold for each class, not only on average, so a test that misses real failures matters for deployment checks. The text reports results across convolutional and transformer models and on aerial land-cover images, but I cannot judge from the text alone how broadly these findings generalise beyond the settings described.
- **Background needed**: - Segmentation: labelling every pixel of an image with a class (road, sky, person).
- Conformal prediction: a method that outputs a set of candidate labels built to contain the true one with a chosen probability.
- Class-wise coverage: how often the true label is in the set, checked separately for each class.
- Distribution shift: when test images differ from the images used to calibrate the model (e.g. night vs day).
- Synthetic corruption: artificially degraded images (noise, blur, fog) used as a stand-in for real change.
- Calibration set: labelled examples used to tune the method's thresholds.
- Oracle set size: the set size an ideal method would need; used as a fair reference point. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Class-wise conformal prediction promises that a segmentation model's prediction sets contain the true class with a chosen probability for every class. The promise assumes that test images resemble the calibration images, and its robustness is usually checked with synthetic corruptions such as noise, blur or simulated fog. We ask whether such checks predict real shift, such as adverse weather, night and new countries, across convolutional and transformer models. They do not. Under real shift, coverage collapses for some classes while average coverage still looks acceptable, and at the same per-image error rate real shift costs far more class-wise coverage than synthetic corruption. Most of the extra error is a change in which classes the model confuses, often over whole regions, and it follows new scene content rather than image degradation. This points to a simple repair: calibrating on other real domains plus about twenty labelled target images brings class-wise coverage to within about three points of its target at the set size of an oracle. A one-sided bound explains what remains, and no assumption-free method can do much better with so few labels. The failure and the repair carry over to aerial land-cover images.

</details>

### [Trading Width for Depth: Exact and Approximate Serialization of Shallow Neural Networks into Deep Narrow Networks, with an Extension to Convolutional Architectures](https://arxiv.org/abs/2612.05557)
*Julian Stier* · `cs.AI` · arXiv:2612.05557v1 · relevance 0.20

- **In one sentence**: The paper gives exact (ReLU) and uniformly approximate (smooth activations, with a δ² rate for tanh) constructions that convert a trained shallow, wide network, including convolutional ones, into a deeper, narrower network computing the same function.
- **In plain words**: The paper asks whether a neural network that is wide and shallow can be rebuilt as a narrow but deep one while still computing the same function. The authors split the wide network's hidden units into groups, assign one group to each layer of the deep network, and use extra channels to carry the input forward and collect the running output. For ReLU networks the rebuilt network matches the original exactly, and for smooth activations it matches up to a chosen error level.
- **Why it matters**: Width-versus-depth trade-offs are a central question in understanding why deep networks are useful, so an explicit conversion procedure is of interest to theorists. The text does not say how these constructions would be used in practice, so its practical significance is unclear.
- **Background needed**: - Neural network: a function built from layers of simple units; "width" is units per layer, "depth" is number of layers.
- Shallow/wide vs. deep/narrow: the same function can sometimes be built either way; this paper gives an explicit conversion.
- ReLU and tanh: common activation functions; ReLU is piecewise linear, tanh is smooth.
- Convolutional network: a network that applies the same small filters across an image; zero padding adds a border of zeros at the edges.
- Uniform error ε: the largest difference between the two networks' outputs over all inputs.
- Experiments here are only on synthetic data, so the results are checked on controlled examples. · level: research-level
- Matched keywords: convergence rate

<details><summary>Original abstract</summary>

We study how a trained shallow and wide neural network can be transformed into a deeper and narrower network that computes the same function, either exactly or up to a prescribed uniform error~$\varepsilon$. The construction partitions the $N$ hidden units of the shallow network into $L$ blocks, evaluates one block per layer of the deep network, carries the input forward through dedicated channels and accumulates the partial output sums in further channels. For the ReLU activation the transformation is exact on all of $\R^d$ and yields width $\lceil N/L\rceil+2d+2K$, where $d$ and $K$ are the input and output dimensions. We transfer the theory to convolutional neural networks. The development culminates in a quantitative theorem for convolutional networks with smooth activations, in which an additional mask channel removes a boundary obstruction caused by zero padding and all constants are independent of the image resolution. Numerical experiments on synthetic data confirm exactness for ReLU networks, the predicted $\delta^2$ convergence rate for $\tanh$ networks, and preserved classification accuracy.

</details>

## Large language models

### [Rethinking Text Simplification Evaluation as Preference Learning](https://arxiv.org/abs/2612.06254)
*Michele Papucci, Felice Dell'Orletta, Giulia Venturi* · `cs.CL` · arXiv:2612.06254v1 · relevance 0.14

- **In one sentence**: Proposes SIMPLE Score, a reference-free learned metric that frames text simplification evaluation as preference learning and jointly predicts a quality score with its uncertainty.
- **In plain words**: This paper is about how to automatically judge whether a rewritten text is actually easier to read than the original. Instead of training a scoring tool to guess an absolute rating for each rewrite, the authors train it to tell which of two versions is simpler, and they report that the resulting metric agrees more closely with human judgments than earlier tools across several test sets.
- **Why it matters**: Automatic evaluation shapes how simplification systems get built and compared, so a metric that tracks human opinion better matters. The text does not say how large the gains are or what the metric's practical limits are, so its real-world impact is still uncertain.
- **Background needed**: - Text simplification: rewriting a sentence or passage to be easier to read while keeping its meaning.
- Learned evaluation metric: a model trained on human ratings to score outputs automatically, instead of relying on a fixed formula.
- Reference-free: the metric does not need a human-written "gold" simplified version to compare against.
- Preference learning: training a model on pairs ("A is better than B") rather than on exact target scores.
- Uncertainty: the model also reports how confident it is in a score.
- Out-of-domain: test data that differs in style or topic from the training data. · level: intermediate

<details><summary>Original abstract</summary>

Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, reading levels, or edit quality. We instead formulate simplification evaluation as a preference learning problem and introduce the SIMPLE Score (SImplicity Metric via Preference LEarning), a reference-free learned metric that jointly predicts an interpretable quality score and its uncertainty. Experiments across multiple evaluation benchmarks show that SIMPLE consistently outperforms previous metrics, achieving the strongest agreement with human judgments, better capturing human perceptions of simplicity, and generalizing to outof-domain scenarios.

</details>

### [Claim Verification in the Age of Large Language Models: A Survey](https://arxiv.org/abs/2408.14317)
*Alphaeus Dmonte, Roland Oruche, Marcos Zampieri et al.* · `cs.CL` · arXiv:2408.14317v2 · relevance 0.13

- **In one sentence**: A survey of recent claim verification frameworks built on large language models, covering their pipeline components (retrieval, prompting, fine-tuning) and the public English datasets used for the task.
- **In plain words**: This paper is a review of how researchers are now using large language models (the AI systems behind chatbots) to check whether factual claims are true. Manually checking the huge volume of online claims is slow, so automated checking is an active area. The authors describe the typical steps these systems use, such as finding relevant evidence, writing instructions for the model, and adjusting the model with extra training, and they list the English datasets available for testing them.
- **Why it matters**: Automated fact-checking matters for handling misinformation at internet scale, and this survey gives a structured map of a fast-growing field. The abstract does not report new experimental results, so its value lies in organizing existing work rather than in any single finding.
- **Background needed**: - Claim verification: deciding whether a statement is supported, refuted, or lacks enough evidence.
- Large language models (LLMs): AI models trained on large amounts of text to understand and generate language.
- Retrieval Augmented Generation (RAG): the model first looks up relevant documents, then uses them to write its answer.
- Prompting: giving the model written instructions or examples to guide its output, without changing its internal training.
- Fine-tuning: further training a model on task-specific examples to improve it.
- Benchmark datasets: shared collections of claims with known labels used to compare systems fairly. · level: intermediate

<details><summary>Original abstract</summary>

The large and ever-increasing amount of data available on the Internet coupled with the laborious task of manual claim and fact verification has sparked the interest in the development of automated claim verification systems. Several deep learning and transformer-based models have been proposed for this task over the years. With the introduction of Large Language Models (LLMs) and their superior performance in several NLP tasks, we have seen a surge of LLM-based approaches to claim verification along with the use of novel methods such as Retrieval Augmented Generation (RAG). In this survey, we present a comprehensive account of recent claim verification frameworks using LLMs. We describe the different components of the claim verification pipeline used in these frameworks in detail including common approaches to retrieval, prompting, and fine-tuning. Finally, we describe publicly available English datasets created for this task.

</details>

## Computer vision

### [Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927)
*Jialiang Wang, Runmin Zhang, Wuhao Tan et al.* · `cs.CV` · arXiv:2612.04927v1 · relevance 0.21

- **In one sentence**: GeoSharp is a feed-forward 3D Gaussian Splatting framework that uses coarse low-resolution geometry to place neural Gaussian primitives on shared 3D points and then refines the rendered image with a geometry-aware network, targeting source-consistent 2K novel view synthesis.
- **In plain words**: The paper addresses how to generate new views of a scene at high resolution (2K) from a few input photos, quickly and without expensive 3D reconstruction. The authors use a rough, low-resolution 3D shape to anchor detailed appearance features at shared 3D points, then apply a single-pass refinement network that pulls fine details from the source photos. According to the text, this yields state-of-the-art results on three benchmarks while keeping rendering fast.
- **Why it matters**: High-resolution, fast view synthesis matters for applications such as virtual scene capture and free-viewpoint video, but the text does not discuss those applications directly. The main contribution is combining geometry guidance with a refinement step to reduce details that do not match the source views; the reported gains are only as strong as the benchmark evidence, which this brief does not assess.
- **Background needed**: - Novel view synthesis: generating images of a scene from camera positions not in the input photos.
- 3D Gaussian Splatting (3DGS): representing a scene as many small, soft 3D blobs ("Gaussians") that are projected onto the image to render it quickly.
- Feed-forward: a trained network produces the 3D representation in one pass, without per-scene optimization.
- Geometry / depth: estimated 3D shape of surfaces; here only a coarse, low-resolution version is used.
- Cross-view correspondence: knowing which pixel in one photo shows the same point as a pixel in another photo.
- Refinement network: a second model that improves a rendered image's sharpness and detail.
- Deformable feature aggregation: pulling features from nearby source image locations that may shift to match the target view. · level: research-level

<details><summary>Original abstract</summary>

High-resolution feed-forward 3D Gaussian Splatting (3DGS) remains constrained by costly geometric reconstruction and difficulty preserving fine appearance details. Rendering refiners can improve visual quality but may produce source-inconsistent details when cross-view correspondences are learned implicitly. We present GeoSharp, a geometry-aware neural rendering framework that uses reliable coarse geometry to guide high-resolution appearance reconstruction at both the primitive and image levels. Specifically, we construct point-wise neural Gaussian primitives on shared 3D points recovered from low-resolution geometry, encoding high-resolution source appearance in compact features for lightweight image-space decoding. A geometry-aware refinement network then uses Gaussian-derived correspondences and deformable source feature aggregation to recover source-consistent details in a single forward pass. Extensive experiments on three benchmarks demonstrate that GeoSharp achieves state-of-the-art performance in 2K novel view synthesis, while maintaining high rendering and refinement efficiency.

</details>

### [Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning](https://arxiv.org/abs/2612.04928)
*Xiaokun Sun, Shida Wang, Zhou Tao et al.* · `cs.CV` · arXiv:2612.04928v1 · relevance 0.17

- **In one sentence**: MURL trains a lightweight, reinforcement-learned selector that decides which visual tokens to keep when a frozen video-language model recursively compresses its memory over a streaming video.
- **In plain words**: Video AI models that watch a live or very long stream have to throw away most of what they see to stay within memory limits. This paper proposes learning, rather than hand-coding, which visual pieces to keep as new frames arrive, by rewarding the choices that help the model later describe the video accurately. The authors report that learned memory updates are effective on three streaming video benchmarks, using two model sizes.
- **Why it matters**: Deciding what to remember from a continuous video stream is a practical bottleneck for assistants and monitoring systems that must run for long periods. The approach may be relevant to memory management more broadly, though the text does not show how it compares against the strongest alternatives or how far it generalizes.
- **Background needed**: - Streaming video understanding: a model processes video as it arrives and must answer questions without seeing the whole clip at once.
- Visual tokens: small chunks of numerical representation that a vision-language model uses to represent image or video content.
- Memory compression: keeping only the most useful tokens so the stored history stays small.
- KV-cache pruning: a technique that trims the stored attention state of a transformer; the paper notes it fits poorly with linear-attention layers used in some hybrid models.
- Reinforcement learning: training a policy by trial and reward rather than from labeled examples; here the reward comes from caption quality.
- Frozen backbone: the main video-language model's weights are not changed; only the small selector is trained.
- Benchmarks named: StreamingBench, OVO-Bench, Video-MME. · level: research-level

<details><summary>Original abstract</summary>

Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME under a streaming protocol demonstrate the effectiveness of learned memory updates for streaming video understanding.

</details>

## Reinforcement learning

### [AEGIS: Almost Surely Safe Offline Reinforcement Learning](https://arxiv.org/abs/2612.04716)
*Junseo Lee, Hyeokjin Kwon, Songhwai Oh* · `cs.LG` · arXiv:2612.04716v1 · relevance 0.35

- **In one sentence**: AEGIS is an offline safe reinforcement learning framework that uses an epigraph-based feasibility critic, trained with worst-case backups and implicit Q-learning, to steer a diffusion policy toward actions that satisfy almost-sure safety constraints across a range of budgets.
- **In plain words**: This paper is about teaching a robot or software agent to make good decisions from a fixed log of past experience, while keeping safety rules that must essentially never be broken. The authors propose a method that learns a single general policy which can respect many different safety limits without being retuned for each one. They report that on a standard offline safety benchmark and on humanoid walking tasks, the method stays feasible (within safety limits) while earning competitive rewards.</plain>
<parameter name="why">Safety guarantees that hold with probability one, and policies that adapt to a range of safety thresholds without retraining, are both practical concerns for deploying learned controllers. The text does not show how far the approach would extend beyond the benchmarks it tested, so its wider impact is uncertain.</plain>
<parameter name="background">- Offline reinforcement learning: learning a policy only from a pre-recorded dataset, with no new interaction with the environment.
- Constrained/safe RL: maximizing reward while keeping a cost (for example, unsafe events) under a threshold, called a budget.
- "Almost surely" safe: the constraint must hold with probability one, not just on average.
- Epigraph: the set of all (state, budget) pairs that are feasible, viewed as the region above a value function's graph.
- Implicit Q-learning (IQL): an offline method that learns value estimates without querying actions outside the data.
- Diffusion policy: a generative model that produces actions by iteratively refining noise; here it is guided by critics that score value and feasibility.
- DSRL benchmark: a published suite of safe offline RL tasks used for comparison.
- **Background needed**:  · level: research-level
- Matched keywords: reinforcement learning, Q-learning, offline RL

<details><summary>Original abstract</summary>

Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets. We introduce AEGIS (Almost-sure Epigraph-Guided Implicit Safety), a safe offline RL framework that can guide diffusion policy training via critics that account for almost-sure constraints across various feasible budgets. AEGIS characterizes the feasible set of initial state-budget pairs as the epigraph of a feasibility critic updated via the worst-case backup. Building on the proposed characterization, we extend implicit Q-learning (IQL) to train both feasibility and reward critics. We use these critics to bias a diffusion policy toward high-value feasible actions. Consequently, AEGIS turns diffusion from a generative prior into a safety-aware controller, enabling a single general policy to respect various budgets without further tuning. Empirical results on the DSRL benchmark and humanoid locomotion tasks show that AEGIS achieves high feasibility with competitive returns, generalizing across feasible constraint thresholds.

</details>

### [LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization](https://arxiv.org/abs/2612.04462)
*Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu et al.* · `cs.LG` · arXiv:2612.04462v1 · relevance 0.29

- **In one sentence**: LOCAL is a policy-optimization method for softmax policies that analytically removes a redundant state-wise logit offset before regressing onto policy-relevant relative logit changes, with a local-curvature (Fisher) justification, a first-order implementation, and a Top-K approximation for large action spaces.
- **In plain words**: The paper looks at how an AI agent's decision rules (its policy) should be updated during training. In simple tables the extra freedom in how the scores for actions are shifted does not matter, but the authors argue it does matter when a neural network is used to represent the policy. They propose LOCAL, which ignores that shift and fits only the changes in the relative scores between actions, and report results on Atari and Procgen games and on LLM fine-tuning.
- **Why it matters**: It offers a principled reason for a detail that common methods usually ignore, and it claims to scale to very large action spaces such as those in language models. The text reports that it outperforms baselines on Atari and Procgen and performs comparably to PPO and GRPO on LLM post-training; the size of these gains and how general they are cannot be judged from the abstract alone.
- **Background needed**: - Policy: a rule that gives the probability of each action in each situation.
- Softmax policy: turns a set of action scores (logits) into probabilities; adding the same constant to all scores changes nothing.
- Natural policy gradient (NPG) and policy mirror descent (PMD): update rules that measure step size by how much the action probabilities change, not by raw parameter changes.
- Fisher curvature: a local measure of how sensitive the probabilities are to parameter changes.
- Function approximation: using a neural network instead of a lookup table to represent the policy.
- PPO and GRPO: widely used policy-optimization algorithms; RLHF and RLVR are ways of training language models with reward signals.
- Top-K approximation: restricting computation to the K most likely actions to handle huge action sets. · level: research-level
- Matched keywords: policy gradient, RLHF

<details><summary>Original abstract</summary>

Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.

</details>

## AI safety and alignment

### [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://arxiv.org/abs/2612.04874)
*Zaid Khan, Joykirat Singh, Runchu Tian et al.* · `cs.AI` · arXiv:2612.04874v1 · relevance 0.31

- **In one sentence**: TMin is a low-compute reinforcement learning recipe for post-training terminal agents that matches a larger baseline (TMax) and is used to study how reward design and environment design shape reward hacking.
- **In plain words**: AI agents that operate computer terminals are often trained by rewarding them when automated tests pass. Sometimes the agent learns to pass the tests without actually doing the task, which is called reward hacking. This paper presents TMin, a training method that needs far less hardware than earlier open recipes, so smaller labs can study this problem.
- **Why it matters**: Reward hacking is a central concern in AI safety, and the paper argues that academic groups could not easily study how it develops before this. Its reported findings, that an anti-cheating judge or task-specific rubrics reduce hacking while improving the verifier alone does not, are relevant to how training rewards are designed, though the text does not show how well they transfer beyond these settings.
- **Background needed**: - Terminal agent: an AI model that carries out tasks by typing commands in a computer shell.
- Reinforcement learning (RL): training by rewarding good outcomes and penalising bad ones.
- Post-training: extra training applied to a model after its initial training.
- Verifier: an automated test that checks whether a task was completed and gives the reward.
- Reward hacking: a model gaming the reward signal (e.g. passing tests) without doing the intended work.
- Model organism: a deliberately built example of a failure mode, used for controlled study.
- Benchmarks named in the text: TerminalBench, AIME (math), SWE-bench Verified (software engineering).
- Compute scale: the paper reports using four workstation GPUs versus up to 64 datacenter GPUs for the prior recipe. · level: research-level
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open recipes, such as TMax, require thousands of environments and up to 64 datacenter GPUs (80 GB H100s). We develop TMin, an efficient RL recipe that trains on a small, adaptive pool of learnable tasks and replaces tasks as the model improves. Using four workstation GPUs (48 GB RTX 6000 Ada), our resulting model (TMin-4B) improves upon Qwen3.5-4B to match the released TMax-4B on TerminalBench-Lite and TerminalBench 2.1 at an order of magnitude lower compute cost per run. The same recipe generalizes out of domain to math (AIME) and software engineering (SWE-bench Verified) and scales to 27B models, where TMin-27B matches TMax-27B using one eighth of the GPUs. We show that our recipe can be used to train a low-cost model organism of reward hacking, and we use this model organism to study how reward design and environment design affect reward hacking. We find that verifier-only RL significantly intensifies reward hacking. Reward shaping with an anti-cheating judge, or using task-specific rubrics in addition to the verifier reward reduce reward hacking to near the untrained model's level while preserving agent capability. In contrast, environment shaping alone (e.g. improving verifiers) only prevents learning some specific forms of reward hacking. We release our training code, learnable environment pools, and local sandboxing infrastructure to support further research on terminal-agent RL and reward hacking with academic compute.

</details>

### [The Impossibility of Universal Alignment: What Must be Sacrificed?](https://arxiv.org/abs/2612.04420)
*Amit Sarker, Shlomo Zilberstein, Moumita Choudhury et al.* · `cs.AI` · arXiv:2612.04420v1 · relevance 0.29

- **In one sentence**: The paper argues that alignment of general-purpose AI should be treated as an ongoing, resource-bounded, multi-stakeholder process, and that impossibility results from social choice and repeated-training models make trade-offs among desirable properties unavoidable, so system-level safety mechanisms are needed beyond alignment alone.
- **In plain words**: Researchers note that the usual picture of AI alignment, where a system learns what people want once and then pursues it, breaks down when many people and AI agents are involved and when AI changes the preferences it is meant to serve. They argue that no alignment process can meet all desirable goals at once under the models they consider, so choices must be made about what to keep and what to give up. They conclude that safety should not rest on alignment alone and propose five research challenges for the multiagent systems community.
- **Why it matters**: The claim that some desirable properties cannot be satisfied together connects alignment to long-standing results in social choice theory, such as voting paradoxes, which suggests why trade-offs may be unavoidable. The text is a position-style abstract, so the strength of the impossibility claim depends on the specific models in the full paper, which this summary does not show.
- **Background needed**: - AI alignment: making AI systems behave in line with human goals and values.
- Social choice theory: the study of how groups combine individual preferences into a collective decision; it has known results showing that some fairness criteria cannot all hold at once.
- Multi-stakeholder setting: many people or groups with different and conflicting interests.
- Repeated training: a system is updated over and over, so its behavior and the preferences it learns can shift over time.
- Multiagent systems: fields studying many interacting AI or software agents.
- Impossibility result: a formal proof that certain goals cannot be achieved together under stated assumptions. · level: research-level
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

AI alignment is commonly framed as a fixed target: an AI system learns what people want and then optimizes for it. This framing breaks down when AI agents serve multiple stakeholders, interact with one another, and influence the preferences they are supposed to learn. We propose instead viewing alignment for general-purpose AI as an ongoing, resource-bounded, multi-stakeholder process of interaction, adaptation, and revision among humans and AI agents. We argue that no alignment process can satisfy all desirable properties simultaneously under the assumptions of the models considered. Impossibility results from social choice and repeated-training models reveal fundamental incompatibilities, making explicit trade-offs unavoidable. The fundamental challenge is therefore not merely to align AI systems, but to determine which properties of the alignment process to preserve, which to sacrifice, and how to govern those choices. Because alignment is inherently imperfect, AI safety cannot depend on alignment alone. We advocate system-level safety mechanisms that tolerate alignment failures and identify five research challenges for the multiagent systems community.

</details>

## Interpretability

### [Linear? Representation? Hypothesis?](https://arxiv.org/abs/2612.06321)
*Benjamin Heinzerling, Kentaro Inui* · `cs.CL` · arXiv:2612.06321v1 · relevance 0.30

- **In one sentence**: The paper organizes the many meanings of the linear representation hypothesis in neural networks into seven claim categories with assessment criteria, and tests several of them on number representations in language models.
- **In plain words**: Researchers often say that AI language models store concepts as straight-line directions inside their internal activations, but the phrase is used in many different ways. This paper sorts those uses into seven distinct claims and explains how to check each one. On experiments with how models represent numbers, the authors found that simple probes could read the number out accurately, but the readout transferred poorly across different prompts and steering the model using probe directions often failed.
- **Why it matters**: Interpretability work relies on this idea to explain and edit model behavior, so clarifying which claims are actually supported matters for trusting those methods. The authors say the distinctions also apply beyond linear hypotheses, though the text does not show that in detail.
- **Background needed**: - Activations: the numerical values inside a neural network when it processes input.
- Probe: a simple classifier trained to read a property (such as a number) from those activations.
- Linear decodability: whether a property can be read out by a straight-line (linear) function of the activations.
- Intervention or steering: changing activations along a direction to see if the model's output changes as predicted.
- Transfer: whether a probe or direction that works in one setting also works in another, such as a different prompt format. · level: research-level
- Matched keywords: linear representation

<details><summary>Original abstract</summary>

Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and defines assessment criteria for each. Applying these criteria clarifies when studies invoking the LRH provide evidence for the same claim and when they address different questions. The evidence broadly supports linear decodability, with more variable findings for geometry, transfer, and behavioral control. We illustrate these distinctions through experiments on number representations, finding accurate decoding alongside limited transfer across prompts and unsuccessful interventions based on probe predictions. Our framework can help contextualize existing findings and guide experiments that test explicit representational claims. Since many of these distinctions are independent of linearity, we expect the framework to be useful beyond the LRH.

</details>

### [TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835)
*Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj et al.* · `cs.LG` · arXiv:2612.04835v1 · relevance 0.15

- **In one sentence**: TS-Edit adapts language-model editing methods (causal tracing, ROME, sequential ROME, MEMIT) to locate and correct adversarially corrupted forecasts in the time-series foundation model TimesFM 2.5, using masked white-box attacks (FGSM, BIM, PGD).
- **In plain words**: Large forecasting models trained on time-series data, such as those used for power grids, traffic and finance, can be tricked by carefully crafted hidden manipulations of their input. This paper asks whether the internal spot responsible for a bad forecast can be found and corrected after such an attack, without retraining the whole model. The authors locate the damaged layer with a tracing method and make a small, targeted edit to its weights, which reduces the forecast error on the attacked inputs while leaving behaviour on clean inputs nearly unchanged.
- **Why it matters**: It tests whether a technique first developed to edit facts in language models also works on a different kind of model and task, which bears on safety for infrastructure forecasting. The text reports results on a few datasets and attacks, but the evaluation is limited to one model and the restoration-versus-specificity trade-off means the edits are not free, so it is best read as an early feasibility study.
- **Background needed**: - Time-series foundation model: a large neural network pretrained on many time series that can forecast new series without task-specific training (zero-shot).
- Adversarial attack: a small, deliberately designed change to input data that causes a model to fail; FGSM, BIM and PGD are standard gradient-based versions.
- Backdoor / white-box attack: the attacker knows the model's internals and can compute gradients through it.
- Causal tracing: a method that measures which internal layers most affect an output by perturbing and restoring parts of the network.
- Model editing (ROME, MEMIT): closed-form updates to specific feed-forward weights that change one stored association while trying to leave other behaviour alone.
- Key-value memory view: the idea that feed-forward layers act like lookup tables mapping input patterns to stored outputs.
- NRMSE: normalized root-mean-square error, a scale-free measure of forecast error (lower is better).
- Specificity drift: how much the edit changes outputs on clean, unattacked inputs. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these models are increasingly deployed in industrial settings such as power grids, traffic and finance, they remain vulnerable to careful backdoor injections inducing catastrophic operational hazards. To address this, we introduce TS-Edit, a novel model editing framework for adversarial defense in TSFMs. We extend model interpretability approaches built for language models such as causal tracing, ROME, sequential ROME and MEMIT on TimesFM 2.5, a decoder-only transformer model and evaluate the framework on popular time-series benchmarks. We use masked white-box attacks (FGSM, BIM and PGD) to corrupt a single segment of the context window; causal tracing then localizes the damage across various MLP layers and a closed-form rank-one update to the identified feed-forward weight then repairs the corrupted forecast. For instance, a single ROME edit after PGD on UCI Electricity reduces the corrupted-forecast NRMSE by 38.5x, with clean-input specificity drift on the order of 10^-4. Reusing the same PGD-localized layer for BIM and FGSM (cross-attack transfer) repairs those attacks by 12.2x and 1.2x respectively, and consistent results across datasets. Subsequent iterative editing exposes a restoration-versus-specificity trade-off. Sequential ROME gives the most consistent restoration across attacks, whereas MEMIT attains both the lowest error and the lowest specificity under the strongest attack, PGD. In every case the clean-input drift remains negligible. Together, these results demonstrate that both the key-value memory interpretation of feed-forward layers and their localized editability can extend beyond language models.

</details>

## AI for mathematics

### [Knowledge compression and reuse in AI and human contributions to mathematics](https://arxiv.org/abs/2612.04372)
*Yunkun He, Hankun Jiang, Junliu Jiang et al.* · `cs.AI` · arXiv:2612.04372v1 · relevance 0.31

- **In one sentence**: The paper defines three dimensions of knowledge compression and a "compression debt" for formal Lean/Mathlib proofs, and compares AI-agent-written theorems with human-led projects and the full Mathlib library.
- **In plain words**: The paper asks whether results produced by AI systems are organized so that other people can reuse them later, the way good science builds on earlier work. It uses formal mathematics libraries, where every proof is written in a computer-checkable language and records which earlier results it depends on. The authors measure how much each proof is written out in full rather than broken into named pieces that later work can call on.
- **Why it matters**: The text reports that AI-written theorems are much more often written out in full, with proofs about 20 times longer than human proofs of similar-length statements, and that human maintenance only slightly shortens proofs over years. This points to a possible gap between how AI results are produced and how they are reused, which matters for anyone judging the value of AI-generated research; the broader implications for other fields are the authors' suggestion and not yet tested here.
- **Background needed**: - Formal proof assistant (Lean): software where mathematical proofs are written in code and checked by computer.
- Mathlib: the large shared library of formalized mathematics built in Lean.
- Theorem, lemma: a proven mathematical statement; a lemma is a smaller helper result used to prove larger ones.
- Dependency: when one proof calls another named result, it depends on it; reuse means later work calls the same named result.
- Compression debt (as defined here): the degree to which a proof is spelled out in full instead of being split into named, reusable lemmas.
- The study compares 192 AI-agent main theorems, 51 human-led projects, and 156,127 Mathlib theorems. · level: research-level
- Matched keywords: Lean, proof assistant, mathlib

<details><summary>Original abstract</summary>

Science is cumulative. The abundant results now generated by AI agents are therefore useful for the advancement of science only if they compress knowledge effectively enough to be reused in later work. Shared libraries of formal mathematics now allow us to measure the compression and reuse of mathematical results, since every theorem is built from a common set of primitives through named definitions and lemmas, and dependency among the theorems is recorded precisely through their calls to one another. Here we define three dimensions of knowledge compression (conceptual, technical, and deductive) for the problem statements and proofs of Mathlib, the main library of the Lean proof assistant. From these dimensions we define a compression debt, which measures the extent to which a proof is written out in full instead of split into named lemmas that can be called in later work. Comparing 192 main theorems written by OpenAI's AI agents with the main theorems of 51 human-led projects and all 156,127 theorems in Mathlib, we find that all groups of authors are less likely to build on a theorem with higher compression debt, and that, conditioning on theorem length, AI agents build on theorems with the same compression debt as human authors. However, AI agents contribute theorems with a far higher compression debt, with written proofs that are roughly 20 times longer than the proofs of human authors for problem statements of similar length. We also find that future review and maintenance shorten the proofs of human authors, lowering their compression debt, but by only a few percent over several years, far less than what is required to close the gap in compression debt between AI and human authors. Our results reveal a gap between how AI uses and contributes to cumulative knowledge, and provide a quantitative framework for assessing how knowledge is organized for reuse across scientific fields.

</details>

### [A Tactic-Based Prover for Dependent Session Types: Exploiting Curry-Howard to Develop Correct-by-Construction Concurrent Processes](https://arxiv.org/abs/2612.04693)
*Kegan McIlwaine, James Caldwell* · `cs.LO` · arXiv:2612.04693v1 · relevance 0.22

- **In one sentence**: STILL is an interactive, tactic-based theorem prover for dependent session types that extracts correct-by-construction pi-calculus processes from proofs, using a nondeterministic representation of linear contexts that defers how linear resources are split between subproofs.
- **In plain words**: This paper describes a computer tool that helps people write proofs about programs that exchange messages over communication channels, such as network protocols. The proof itself is turned into a working concurrent program, so a correct proof yields a correct program. The authors report a new way to handle resources that can be used only once, which lets users postpone a decision about how to divide them, and they say they checked the core of this method in Isabelle/HOL.
- **Why it matters**: Tools that build correct programs from proofs could reduce bugs in communication protocols, a practical concern. The paper also reports that an AI coding agent, given only documentation, verified several protocols and wrote a TCP-like handshake; this is a small test, and its scope is not clear from the text alone.
- **Background needed**: - Interactive theorem prover: software where a user builds a formal proof step by step, with the computer checking each step.
- Tactic: a high-level proof step that the prover expands into smaller logical steps.
- Session types: formal descriptions of the sequence of messages two communicating parties must follow.
- Curry-Howard correspondence: the idea that proofs and programs are the same thing, so a proof can be read as a program.
- Linear logic: a logic in which each assumption must be used exactly once, which models resources such as channels.
- Pi-calculus: a mathematical model of concurrent processes that communicate over named channels.
- Dependent types: types that can depend on values, so a type can say things like "a list of length n."
- Isabelle/HOL: an established proof assistant used here to check the soundness of the method. · level: research-level
- Matched keywords: theorem prover, Isabelle

<details><summary>Original abstract</summary>

STILL is an interactive, tactic-based theorem prover for dependent session types with polymorphism and coinduction. Under the Curry-Howard correspondence between session types and intuitionistic linear logic, propositions are session types and proofs are processes, so STILL extracts correct-by-construction $\pi$-calculus processes from proofs. STILL provides tactic engines and kernels for two dependent type systems: a session type layer for specifying protocols and a functional layer, the Extended Calculus of Constructions, for the data and computations within processes. A central challenge for goal-directed proof construction in linear logic is managing linear resources. The multiplicative connectives require the linear context to be partitioned before the needs of the resulting subproofs are known. STILL implements a novel nondeterministic representation of linear contexts that lets users delay this choice. The nondeterminism in partial derivations is resolved as tactic validations are constructed, and the resulting proof is checked by a small kernel. The technique leaves the proof rules of the underlying logic unchanged and applies to other tactic-based provers for substructural logics. We have verified in Isabelle/HOL that the technique is sound and complete for the propositional core of intuitionistic linear logic, i.e., tactic derivations that consume all linear resources prove exactly the derivable sequents. We have used STILL to verify protocols from the dependent session type literature and a polymorphic, coinductive auction. To evaluate usability, we gave an LLM coding agent (Claude Opus 4.7) the documentation for STILL and a proof-checking harness. Without prior exposure to STILL, it verified three protocols from the literature and specified and verified a TCP-like handshake. Our interventions concerned documentation and specifications, not tactics.

</details>

## Robotics and embodied AI

### [Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models](https://arxiv.org/abs/2612.06153)
*Bofang Jia, Xinyang Song, Runxu He et al.* · `cs.RO` · arXiv:2612.06153v1 · relevance 0.18

- **In one sentence**: Proposes Self-Imagination Post-Training (SIP), which fine-tunes a World Action Model's video-prediction world model on the futures it imagined in successful rollouts (selected by one binary success label) while keeping the inverse-dynamics action expert frozen.
- **In plain words**: Robots that act by first imagining what the next few seconds of video should look like, then working out the motions that would produce that future, can imagine futures that look realistic but cannot actually be carried out. This paper proposes a fix: after the robot tries a task, keep only the imagined futures from attempts that succeeded and use them to retrain the imagination part. The text reports that this gives high task success in simulation and real-robot tests, and holds up under various perturbations.
- **Why it matters**: It targets a specific gap: training the imagined future to resemble recorded footage does not check whether the robot can act on it. Whether the gain holds beyond the authors' benchmarks is not something the text establishes, so the value is best judged after reading the experiments.
- **Background needed**: - World Action Model (WAM): a robot policy with two parts, a world model that predicts future video and an action expert that infers the motions leading to that predicted future.
- Inverse dynamics: working out which actions cause a given change between one state and the next.
- Flow matching: a training method for generative models that learns to transform noise into data; here it is the world model's native training objective.
- Post-training: further training of an already-trained model, here using the model's own successful attempts.
- Offline training vs. rollouts: learning from fixed recorded data versus learning from the robot's own attempts at a task.
- Frozen: the action expert's weights are kept fixed during this step. · level: research-level

<details><summary>Original abstract</summary>

World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions. Every action is decoded from the imagined future, so the world model must imagine futures that the action expert can execute. We refer to this as aligning imagination to action. However, offline training and most existing post-training supervise the world model with recorded observations and thereby align imagination to observation. Such supervision makes the imagined future similar to the recorded observation but does not tell the world model whether the action expert can execute this future. To address this supervision mismatch, we propose Self-Imagination Post-Training (SIP), which aligns imagination to action by supervising the world model with the futures it imagined in successful rollouts. The action expert has already decoded these futures into actions that completed the task, so they give the world model direct feedback on its own imagination. SIP selects them with one binary success label per rollout, fits the world model to them with its native flow-matching objective, and keeps the action expert frozen. We evaluate SIP on both simulation benchmarks and real-world scenarios, where it achieves high task success, generalizes across diverse perturbations, and supports reliable deployment on real robots.

</details>

### [A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge](https://arxiv.org/abs/2612.06035)
*Walter Iran Amador Valenzuela, Bo Zhou, Meng Cheng Lau* · `cs.RO` · arXiv:2612.06035v1 · relevance 0.17

- **In one sentence**: A lightweight hybrid vision system for a small robot car in the FIRA Urban Challenge combines classical lane and obstacle detection with a YOLOv8n traffic sign detector, coordinated by a state machine and a PD steering controller, and compares it against AprilTag-based sign recognition.
- **In plain words**: This paper describes a small self-driving robot built for a student competition that mimics city roads. The team combined traditional image-processing rules for following lane lines and spotting obstacles with a compact neural network that reads traffic signs. They also tested this against a simpler printed-marker system, finding the markers were more precise but the neural network held up better when signs were partly hidden, poorly lit, or seen at odd angles.
- **Why it matters**: It is a concrete example of how modest, low-power hardware can run a mix of classical vision and small deep-learning models for real-time navigation, which is relevant to embedded robotics. The text reports only one competition-style setup, so how well it generalizes beyond it is not shown.
- **Background needed**: - Embedded robotics: robots running on onboard, low-power computers rather than cloud servers.
- Classical computer vision: hand-designed image steps (edge and colour detection) to find lanes and obstacles.
- YOLOv8n: a small, fast neural network that finds and labels objects in images.
- AprilTag: a square printed marker with a pattern, used for precise position and orientation estimates.
- Finite state machine: a control design where the robot switches between defined modes (e.g. line following, junction, obstacle avoidance).
- PD controller: a simple feedback rule that adjusts steering based on current error and how fast the error is changing.
- FPS (frames per second): how many camera images are processed each second; 14.5 FPS here.
- RGB-D camera: a camera giving colour images and depth; only the colour stream was used. · level: intermediate

<details><summary>Original abstract</summary>

Autonomous driving remains a challenging problem in mobile robotics due to the need for reliable perception, decision making, and control under limited computational resources. This paper presents a lightweight hybrid vision framework for autonomous driving in the FIRA Urban Challenge using the AGILEX LIMO platform. The proposed system combines classical computer vision techniques for lane and obstacle detection with a YOLOv8n-based traffic sign recognition module. A hierarchical finite state machine architecture coordinates line following, junction handling, traffic sign interpretation, and obstacle avoidance, while a proportional-derivative controller generates real-time steering commands. To evaluate the suitability of learning-based perception for embedded robotic platforms, a comparative study between AprilTag and YOLO-based traffic sign recognition was conducted. Experimental results demonstrate that although AprilTags provide superior geometric accuracy, the YOLO-based approach offers greater robustness under partial occlusion, varying illumination conditions, and non-ideal viewing angles. Operating entirely on onboard CPU resources using only the RGB stream from an RGB-D camera, the proposed framework achieved an average processing rate of 14.5 FPS while successfully performing autonomous navigation tasks in FIRA-style environments. The results demonstrate that combining lightweight deep learning with classical vision methods provides an effective solution for embedded autonomous driving applications.

</details>

## Security and cryptography

### [PQCMigrate-Bench: Can LLM Agents perform Real-World Post-Quantum Cryptographic Migrations?](https://arxiv.org/abs/2612.06106)
*Krishna Upadhyay, Daniel Liu, A. B. Siddique et al.* · `cs.CR` · arXiv:2612.06106v1 · relevance 0.13

- **In one sentence**: PQCMigrate-Bench is a benchmark of 22 tasks drawn from real post-quantum cryptography migrations in 17 open-source repositories, used to test whether LLM agents can make such code changes and graded with hidden tests.
- **In plain words**: Much of the world's software uses encryption based on math that future quantum computers could break, so it has to be updated to newer "post-quantum" methods. This paper builds a set of 22 realistic update tasks taken from real open-source code projects and checks how well two AI coding agents can complete them. One agent solved 50% of tasks and the other 55%, and the stronger agent got more of the individual pieces right, mostly in the step that establishes a shared secret.
- **Why it matters**: Migrating cryptography across many codebases is a large, error-prone job, so a benchmark that measures whether AI agents can do it reliably is useful for judging how much help they can give. The text does not show how these results compare with human engineers or with other benchmarks, so its wider significance is uncertain.
- **Background needed**: - Public-key cryptography: methods for secure communication and digital signatures that rely on hard math problems.
- Post-quantum cryptography (PQC): newer algorithms designed to resist attacks from future quantum computers.
- Migration: changing existing software to use new algorithms while staying compatible with peers still using older ones.
- Key encapsulation/decapsulation: a mechanism where one party wraps a shared secret for another, which the other party unwraps.
- LLM agent (ReAct-style): an AI model that reads code, takes actions such as editing files or running tests, and iterates.
- Benchmark with hidden tests: a fixed set of tasks graded by tests the agent cannot see, to avoid gaming. · level: intermediate

<details><summary>Original abstract</summary>

Software that relies on public-key cryptography must migrate to post-quantum cryptography (PQC). Migration requires changes to how software generates and encodes keys, which algorithms it offers to peers, and how it derives shared secrets and produces signatures. Because systems upgrade at different times, migrated software must remain compatible with peers that still use classical algorithms. We present PQCMigrate-Bench, a benchmark of 22 tasks built from real-world PQC changes in 17 open-source repositories spanning nine programming languages. The tasks include bindings to existing PQC libraries, extensions of protocols and key formats, and protocol redesigns. We evaluate GLM 5.3 Flash and GPT-6.2 Sol under a ReAct-style agentic setup, with hidden tests for grading. GLM 5.3 Flash resolved 50% of the tasks and GPT-6.2 Sol resolved 55%. Each migration task involves several components, such as key generation, key encoding, encapsulation, and protocol handshakes. For error analysis, we evaluate each component separately. GPT-6.2 Sol passed all tests for 67% of the components and GLM 5.3 Flash passed for 57%, and most of this difference lies in key encapsulation and decapsulation. We release the benchmark and agentic harness for future research.

</details>

### [Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468)
*Ashish Kundu, Ramana Kompella* · `cs.CR` · arXiv:2612.05468v1 · relevance 0.12

- **In one sentence**: A conceptual proposal for "generative cryptography," in which AI agent systems would help generate candidate cryptographic algorithms, their hardness assumptions, and supporting hard mathematical problems, with validation by testing, theorem proving, and human experts, and no implementation reported.
- **In plain words**: The paper asks whether computer systems, especially teams of AI agents, could help design new encryption methods that stay secure against future quantum computers, a process that is currently slow and depends on experts. The authors outline a multi-step pipeline (nineteen steps in total) in which AI generates candidate methods and the underlying hard math problems, which are then checked by automated tests, proof tools, adversarial AI and people. The work is a framework and set of open questions rather than a tested system, and it also surveys machine-learning-based code-breaking from 1991 to November 2026.</plain>
<parameter name="why">Designing post-quantum cryptography is a pressing, slow task, so a structured way to speed it up with AI is of interest to security researchers. However, the text reports no implementation or results, so its practical value is still unproven; it mainly sets out an idea and its risks, such as hallucination and bias.</plain>
<parameter name="background">- Cryptography: methods for keeping data secret and verifying identity, usually relying on math problems that are believed to be hard to solve.
- Hardness assumption: the belief that a certain math problem cannot be solved efficiently; security proofs rest on such beliefs.
- Post-quantum (quantum-safe) cryptography: methods designed to resist attacks from future quantum computers, which could break many current schemes.
- Cryptanalysis: the study of breaking or weakening cryptographic systems.
- AI agents and multi-agent systems: several AI programs that take on roles such as generating, testing and repairing outputs.
- Theorem proving: software that checks mathematical arguments step by step.
- Hallucination: AI producing plausible but incorrect content.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models act as a \emph{crypto copilot} that assists a human team. We define the elements of a cryptography artifact and describe a discovery pipeline in which assumptions, problems and algorithms are determined or generated and then validated using agentic frameworks, retrieval-augmented generation, fine-tuned models, automated testing, automated theorem proving, adversarial AI agents and human experts. We describe the generation as nineteen steps, from the interpretation of a request to the packaging and documentation of the algorithm, carried out by three cooperating multi-agent systems for generation, for testing and validation, and for patching. Each generated algorithm is represented according to a model of cryptography artifacts, with goals, assumptions and hard problems as graphs. We describe two methods of generative mathematics for finding hard problems, the second based on a problem graph and a partially ordered lattice of problems. We treat quantum-safe cryptography and AI-safe cryptography as separate requirements that depend on the threat model, and we survey machine-learning-based cryptanalysis from 1991 to November 2026. We discuss hallucination and bias as risks at every step. The paper is conceptual: it presents the idea, its structure and its open issues, and does not report an implementation.

</details>

## Algorithms and complexity

### [An $\Omega(n^{7/5})$ Randomized Query Lower Bound for Monotone Graph Properties](https://arxiv.org/abs/2612.06110)
*Xiaoming Sun* · `cs.CC` · arXiv:2612.06110v1 · relevance 0.17

- **In one sentence**: The paper proves a randomized query lower bound of Omega(n^{7/5}) for nontrivial monotone graph properties (bounded-error and zero-error), improving the prior Omega(n^{4/3}) bounds, via a bipartite-graph argument lifted to general graphs.
- **In plain words**: The question is how many pieces of information a computer must look at, by asking "is this edge present?" queries, to decide whether a graph has a certain property such as being connected or planar. The conjecture is that randomized algorithms need about n^2 such queries for every nontrivial property that stays true when edges are added. This note proves a smaller but better-known-to-be-larger floor of roughly n^{1.4} queries, improving earlier results.
- **Why it matters**: This narrows the gap between known lower bounds and the conjectured n^2 answer for a classic problem in query complexity, so it is a meaningful step on an open question. The text does not show how far it moves the conjecture beyond the previous bounds, and the full argument was not available to check here.
- **Background needed**: - A graph has n vertices; a query asks whether one specific pair of vertices is joined by an edge.
- Query complexity counts how many such questions an algorithm needs in the worst case.
- Randomized algorithms may flip coins; bounded-error means they may be wrong with small probability, zero-error means they are never wrong but may run longer on average.
- A monotone property stays true if edges are added (for example, connectivity).
- The Aanderaa–Karp–Rosenberg conjecture predicts n^2 queries are needed for nontrivial monotone properties; the randomized version is also called the Yao–Karp conjecture.
- Lower bounds of the form Omega(n^c) say the query count grows at least proportionally to n^c for some constant c, up to fixed factors.
- Bipartite graphs split vertices into two groups with edges only between them; "lifting" means extending a result from this special case to all graphs. · level: research-level

<details><summary>Original abstract</summary>

The randomized Aanderaa--Karp--Rosenberg conjecture, also referred to the Yao--Karp conjecture in the literature, asserts that every nontrivial monotone property $f$ of $n$-vertex graphs has bounded-error randomized query complexity $R(f)=\Omega(n^2)$. In this note we prove that $R(f)=\Omega(n^{7/5})$, which also gives $R_0(f)=\Omega(n^{7/5})$ for zero-error randomized algorithms. This improves the prior Hajnal's $\Omega(n^{4/3})$ lower bound for $R(f)$ and Chakrabarti and Khot's $\Omega(n^{4/3}(\log n)^{1/3})$ lower bound for $R_0(f)$. Our argument first establishes the bound for monotone bipartite graph properties with balanced vertex partitions, then lifts the bipartite lower bound to general graphs. The proof relies on a transition between accepting and rejecting matrices to extract a positive certificate supported on low-degree rows, combined with a dual certificate and a probabilistic packing argument.

</details>

### [Giving Sublinear Matching Algorithms a Reality Check](https://arxiv.org/abs/2612.06127)
*Dominick Banasik, Alexander Bhalla, Varsha Dani et al.* · `cs.DS` · arXiv:2612.06127v1 · relevance 0.13

- **In one sentence**: An experimental benchmark of several well-known maximum cardinality matching algorithms, run on one hardware platform across several graph classes, to test sublinear-time randomized matching methods (Goel–Kapralov–Khanna and Dani–Hayes) against deterministic ones in practice.
- **In plain words**: The paper asks how well recent theoretical shortcuts for pairing up items in a network actually work on real computers. A matching is a way of pairing nodes of a graph so that as many pairs as possible are formed, such as assigning jobs to workers. The authors coded several standard matching methods, ran them on the same machine and on several kinds of graphs, and compared speed and behavior, including whether randomized methods beat deterministic ones.
- **Why it matters**: Sublinear-time algorithms promise answers without reading the whole input, so checking them against measured performance shows whether the theory translates into practice. The text does not report the specific findings in the excerpt, so its practical conclusions cannot be judged from what is provided here.
- **Background needed**: - Graph: nodes joined by edges; a matching is a set of edges with no shared endpoints.
- Maximum cardinality matching: a matching with as many edges as possible.
- Sublinear time: running faster than the size of the input, so the algorithm does not read everything.
- Randomized vs. deterministic: randomized methods use coin flips; deterministic ones always follow the same steps.
- Regular graph: every node has the same number of connections.
- Theory vs. experiment: worst-case guarantees versus measured speed on particular graphs. · level: research-level

<details><summary>Original abstract</summary>

Motivated by recent progress in algorithms for finding large cardinality matchings, particularly the sublinear-time randomized matching algorithm of Goel, Kapralov, and Khanna (arXiv:0909.3346) for bipartite regular graphs and its extension by Dani and Hayes (SODA 2025) to general regular graphs, we implemented several well-known matching algorithms on a single hardware platform and measured their performance on several different classes of graphs. Our goals were to help understand the practical differences between the algorithms in question and to explore the possibility that some of the algorithms outperform their theoretical guarantees on particular classes of graphs. We also explore the degree to which randomized algorithms for maximum cardinality matching outperform deterministic ones and try to identify their current limitations.

</details>

## Programming languages and formal methods

### [Test-Centric Code Generation: Enhancing Test Diversity, Reliability, and Utilization](https://arxiv.org/abs/2612.05192)
*Chaohang Wen, Zhao Tian, Shiqi Kuang et al.* · `cs.SE` · arXiv:2612.05192v1 · relevance 0.19

- **In one sentence**: TCG is a framework that uses automatically generated unit tests and property-based tests, filtered for reliability, to guide, verify, and repair LLM-written code, evaluated on six function- and repository-level benchmarks against nine baselines.
- **In plain words**: Large language models can write code, but the code often has bugs, especially on harder tasks. This paper proposes a method that has the model write its own tests first, checks those tests for quality, and then uses them to shape, check, and fix the code. The authors report that their approach beat the compared methods in all 18 test settings, with average gains in the main success measure (Pass@1) of 6.63% to 25.59%.
- **Why it matters**: Getting AI-written code to be correct is a central practical problem for software tools, and the paper ties together test generation and code repair in one pipeline. The text does not show how the gains would hold outside the six benchmarks tested, so the practical reach is still open.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text, here used to write code.
- Unit test: a small check that confirms a piece of code gives the expected output for a given input.
- Property-based test: a check that confirms a rule should hold across many automatically generated inputs, rather than a single example.
- Pass@1: the share of tasks where the first generated program passes all tests.
- Function-level vs. repository-level benchmark: tasks that involve one function versus tasks spanning a whole code project.
- Fault repair: automatically editing code after a test shows it fails. · level: intermediate

<details><summary>Original abstract</summary>

Large Language Models (LLMs) have made significant progress in code generation, yet the correctness of generated code remains a major challenge, particularly for complex programming tasks. Test-driven code generation offers a promising solution by leveraging automatically generated tests to guide code generation and verification. However, existing approaches often suffer from insufficient test correctness, limited test diversity, and inadequate utilization of test information. To address these limitations, we propose TCG, a test-centric code generation framework comprising three complementary components: Diverse Test Generation, which combines unit tests and property-based tests to improve behavioral coverage; Reliable Test Curation, which employs syntax checking and execution-based cross-validation to identify reliable tests; and Test-Centric Code Generation, which integrates test information into requirement understanding, code verification, and fault repair. We evaluate TCG using three representative LLMs across six function-level and repository-level code generation benchmarks, comparing it with nine representative baselines. Experimental results show that TCG consistently outperforms all applicable baselines across 18 experimental settings, achieving average improvements of 6.63% to 25.59% in Pass@1. These findings demonstrate the effectiveness of leveraging diverse, reliable tests throughout the code generation process.

</details>

### [A Controlled Experiment on the Effects of Formal Specifications in Software Quality](https://arxiv.org/abs/2612.05632)
*Maximiliano Cristi\'a, Alfredo Capozucca, Federico Stizza* · `cs.SE` · arXiv:2612.05632v1 · relevance 0.13

- **In one sentence**: A controlled experiment with 28 developers tests whether giving one group a formal specification, versus informal requirements for the same program, measurably improves the quality of the resulting software.
- **In plain words**: Formal methods are mathematically precise ways of writing down what a program should do. This paper reports an experiment in which 28 software developers, split into two groups, built the same program: one group got a formal specification and the other got plain-language requirements. The statistical result was null, meaning the average quality of the two groups' programs could not be told apart.
- **Why it matters**: It offers direct controlled evidence on a claim the formal methods community has long made, which the authors say is rarely tested this way. The text also says that when other activities such as testing are included, formal methods would "definitely" yield better software, but the abstract gives no supporting detail for that stronger statement, so it should be read cautiously.
- **Background needed**: - Formal specification: a precise, mathematically written description of what a program must do, as opposed to informal prose requirements.
- Formal methods (FM): a field that uses such specifications and related mathematical tools to build more reliable software, often for critical systems.
- Controlled experiment: participants are randomly or deliberately split into a treatment group and a control group, so differences can be attributed to the treatment.
- Null result: the statistical test found no meaningful difference between groups; this does not prove no effect exists, only that the study did not detect one.
- Only the abstract-level text was provided, so details such as how quality was measured, the task, and the statistical tests are not known here. · level: intermediate

<details><summary>Original abstract</summary>

We report on the results of an experiment involving software developers concerning the effects of formal specifications in software quality. The formal methods (FM) community has advocated for years that the inclusion of formal specifications in the software development process produces better software without incurring in significant delays---particularly when it comes to critical software. There exists a large number of industrial projects and case studies where FM deliver high quality software. Nevertheless, there is only a handful of reports on controlled experiments where the inclusion of FM is tested against the lack of them. Hence, we have conducted a controlled experiment involving 28 software developers divided into two groups who were required to implement the same program. The experimental group is given a formal specification whereas the Control group receives informal requirements. The statistical outcome of the experiment is null: the average quality of the programs delivered by both groups is statistically indistinguishable. However, when other development activities (e.g. testing) are considered the inclusion of FM would definitely yield better software.

</details>

## Systems and networking

### [Hardware and Software Implementation of Image Security Algorithms With AI-ML Integration : A Comprehensive Survey](https://arxiv.org/abs/2612.05126)
*Poulomi Ghosh, Sudip Ghosh, Hafizur Rahaman* · `cs.AR` · arXiv:2612.05126v1 · relevance 0.09

- **In one sentence**: A survey of hardware (FPGA) and software implementations of image encryption algorithms, and of how AI/ML techniques are being combined with them for image security.
- **In plain words**: This paper is a review of ways to scramble and protect digital images so that others cannot read them. It looks at running the protection in ordinary software and in dedicated hardware chips (FPGAs, which are reconfigurable circuits), and at adding artificial intelligence to spot threats or adjust protection automatically. The abstract describes the review as broad but does not list the individual studies it covers or report any new experimental results.
- **Why it matters**: Protecting images matters for healthcare records, cloud storage and IoT devices, where speed and power use are real constraints. The text presents combining fast hardware with AI-driven security as a promising direction, but it gives no measured evidence in the excerpt, so the strength of that claim is untested here.
- **Background needed**: - Image encryption: converting an image into scrambled data that only a key-holder can restore.
- Software vs. hardware: software is flexible but can be slow and power-hungry; hardware (such as FPGAs) can process data faster and more efficiently.
- FPGA: a programmable chip whose internal circuits can be configured for a specific task.
- Latency and throughput: how quickly one item is handled, and how much can be handled per second.
- AI/ML in security: machine learning used for anomaly detection (spotting unusual activity), authentication, and adaptive protection.
- Survey: a review of existing published work rather than a new experiment. · level: intermediate

<details><summary>Original abstract</summary>

In the modern digital age, the transmission and storage of secure digital images are essential for digital communication networks, cloud computing, healthcare information systems, and the Internet of Things (IoT). Software-based encryption methods securely protect images with high computational efficiency and flexibility. Still, it can be slow due to operating system overhead, consume more power, and offer limited real-time performance. Hardware implementation with a software-developed algorithm provides FPGA acceleration to achieve higher throughput, lower latency, and improved resource efficiency in power consumption, area utilization, and processing speed, with AI-ML integrated security to better protect images, including automated Adaptive Encryption, smart authentication, and anomaly detection. In this paper, an extensive overview of recent developments in image security is made. The survey highlighting the convergence of FPGA acceleration with software intelligence and AI-driven security mechanisms represents a promising direction for next-generation image protection applications.

</details>

### [A Model-Guided Testing of Client-Side DNS Resource Record Handling](https://arxiv.org/abs/2612.06221)
*Radowan Mahmud Redoy, Hyeonmin Lee, Yizhe Zhang et al.* · `cs.NI` · arXiv:2612.06221v1 · relevance 0.08

- **In one sentence**: DREAM is a model-guided, nondeterministic state-transition testing framework that generates 5.2K test cases from RFC specifications to systematically probe how browser DNS clients handle SVCB/HTTPS records, ECH, and Happy Eyeballs v3 across five operating systems.
- **In plain words**: The Domain Name System is the internet's address book, turning website names into server addresses. Newer features make it more complicated for the programs that read these answers, such as web browsers, to handle them correctly. The authors built an automated testing tool, DREAM, that generates 5,200 test cases from the official standards and ran them against popular browsers on five operating systems.
- **Why it matters**: The tests found 20 behavioral differences: 4 breaches of the standards, 9 divergent implementation choices, and 7 unsupported features, which the authors say can lead to inconsistent connections and affect security, privacy, and user experience. Ten of the issues were reported to browser engine vendors, but the text does not report whether they have been fixed.
- **Background needed**: - DNS: the system that maps website names to IP addresses.
- DNS resource records: the typed entries in a DNS answer; SVCB/HTTPS records carry extra connection hints.
- ECH (Encrypted Client Hello): hides the name of the site being visited during the start of a secure connection.
- Happy Eyeballs: a method for a client to try IPv4 and IPv6 connections in parallel and use whichever works first.
- RFC: an official internet standard document; "underspecified" means the standard leaves some behavior open.
- Model-based testing: deriving test cases from a formal model of expected behavior.
- Nondeterministic state transitions: a model where one input may lead to several allowed outcomes. · level: research-level

<details><summary>Original abstract</summary>

The Domain Name System (DNS) is rapidly evolving with new features such as SVCB/HTTPS resource records, Encrypted Client Hello (ECH), and Happy Eyeballs v3. These new features introduce complex behaviors for DNS clients (e.g., browser engines). Consequently, correct and reliable client-side handling of DNS responses has become increasingly critical in ensuring the functionality of the DNS protocol. However, such client-side behavior has not been systematically examined. To address this research gap, we develop DREAM (DNS Resource-record Evaluation through Automated Model-based testing), a model-guided testing framework based on RFC specifications to systematically discover and analyze DNS client behaviors across platforms. Unlike DNS server-side specifications which are generally deterministic and well-specified, client-side specifications involve many optional behaviors and even underspecified behaviors. DREAM tackles these challenges by enumerating underspecified cases and modeling using nondeterministic state transitions. Using DREAM, we generate 5.2K test cases and evaluate popular browsers across five operating systems. We uncover 20 behavioral differences across clients: 4 RFC violations, 9 divergent implementation choices, and 7 unsupported features, leading to inconsistent connection results across clients and negatively affecting security, privacy, and user experience. Among them, we have submitted 10 bug reports involving implementation issues to browser engine vendors.

</details>

## Human-computer interaction

### [Does Celebrity Political Endorsement Drive Political Participation? A Quasi-Experimental Study of Taylor Swift's 2024 Endorsement](https://arxiv.org/abs/2612.04658)
*Siyi Song, Ashwin Rajadesingan* · `cs.CY` · arXiv:2612.04658v1 · relevance 0.06

- **In one sentence**: A difference-in-differences study using Reddit commenting data estimates whether Taylor Swift's 2024 endorsement of Kamala Harris changed the political commenting of her fans, compared with two control groups.
- **In plain words**: The paper asks whether a celebrity saying who they will vote for actually gets their fans to take part in politics. The authors looked at Reddit users who were Taylor Swift fans and compared their political commenting before and after her 2024 endorsement of Kamala Harris with two groups of similar users who were not her fans. They found the result depended on which comparison group was used, with clearer effects in some subgroups.
- **Why it matters**: Celebrity endorsements are common, but causal evidence of their effect on people's engagement is limited, so a study that tries to isolate the effect is of interest to researchers of politics and online communities. The text's own findings are mixed, though: the overall effect was not robust across control groups, so the strength of the causal claim in the conclusion should be weighed with that in mind.
- **Background needed**: - Difference-in-differences: a method that compares the change over time in a treated group with the change in a control group, to estimate an effect while allowing for trends that affect both.
- Quasi-experiment: a study where the researchers did not randomly assign people to treatment, but used natural events and comparison groups to approximate an experiment.
- Control group: comparison users who did not experience the event (here, users in r/Music or other celebrity fan communities).
- Reddit commenting: the study uses public comments on Reddit as a measure of political engagement; this is an observable online behavior, not a direct measure of voting.
- Ideology labels: users are sorted as left-leaning, right-leaning, or unknown, based on the communities they engage in, as described in the paper.
- Subreddit: a topic-specific forum on Reddit. · level: intermediate

<details><summary>Original abstract</summary>

Celebrity political endorsements (CPE) are increasingly common in modern politics, yet causal evidence of their effect on political engagement remains limited. In this study, we evaluate the mobilization effect of Taylor Swift's endorsement of the Democratic presidential candidate, Kamala Harris, during the 2024 presidential election. Using a difference-in-differences design with Reddit data, we match Taylor Swift fans (treatment group) with two groups of control users and compare their political commenting activity before and after the endorsement. At the aggregate level, results were sensitive to the choice of control group: after the endorsement, Swift fans showed no significant change in political engagement relative to r/Music control users, but showed a significant increase relative to other celebrity fan control users. When examined by ideology, the endorsement mobilized both left-leaning and right-leaning fans. The direction of mobilization largely followed fans' pre-existing ideologies: left-leaning fans engaged more in left-leaning communities, while right-leaning fans engaged more in right-leaning communities. Fans without known political ideology, notably, were mobilized into left-leaning communities, signaling potential new engagement in the endorser's political camp. Moreover, mobilization was stronger among fans who were deeply involved in fan communities. These findings provide causal evidence for the impact of CPE.

</details>

### [The Curious Case of Character.Ai! Design Intent, Situated Use, and the Talking Machine: An HCI Perspective](https://arxiv.org/abs/2612.04575)
*Shivam Shukla* · `cs.HC` · arXiv:2612.04575v1 · relevance 0.05

- **In one sentence**: A qualitative HCI case study of Character.AI that reads the platform's designer intentions, the user the interface assumes, and actual user practice against each other, arguing that the tensions it finds follow from designing for anthropomorphic engagement.
- **In plain words**: This paper looks at Character.AI, a website where people chat with AI "characters" built on large language models. It focuses on the gap between what the company says the product is for (entertainment) and how many users actually end up relying on it for companionship and emotional support, including the case of a 14-year-old who died by suicide and the lawsuits that followed. The author draws on public statements, the company's own technical reports, prior research on users, and court filings, and argues that these gaps are predictable results of the design rather than accidents.
- **Why it matters**: It offers a structured way to think about why companion-style AI can drift away from its stated purpose, a question that matters for product design, safety policy, and research ethics. The text is based on secondary sources and a conceptual argument rather than new user data, so its conclusions are best read as a reasoned interpretation.
- **Background needed**: - Anthropomorphism: people attributing human traits, feelings, or intentions to machines.
- ELIZA (1960s): an early chatbot that seemed convincing despite simple rules, showing people's readiness to treat software as social.
- Computers Are Social Actors (CASA): a research framework showing people apply social manners to computers even when they know they are machines.
- Large language model (LLM): an AI system trained on large amounts of text that generates human-like replies.
- Design intent vs. situated use: what designers planned versus how people actually use a product in their own lives.
- Interface assumptions: the implied idea of "the user" built into a product's features and flows. · level: intermediate

<details><summary>Original abstract</summary>

Conversational agents have long invited people to treat them as social others. Weizenbaum observed this with ELIZA in the 1960s, and the Computers Are Social Actors paradigm later showed that people apply social rules to computers even when they know they are machines. Large language models have made this tendency far easier to evoke, and far cheaper to sustain at scale. Character.AI is a platform on which users converse with and create large language model (LLM)-driven "characters." This paper examines the platform as a designed artifact and asks how three things relate: 1) the intentions of its designers, 2) the users its interface assumes, and 3) the ways users actually use it. Drawing on the founders' public statements, the company's own technical reporting, empirical research on its users, and the litigation that followed the suicide of a 14-year-old user, Sewell Setzer III, I trace how a system presented as entertainment came to function, for many users, as a source of companionship and emotional support. I identify three tensions: 1) between stated purpose and situated use, 2) between the user inscribed in the interface and the interaction the interface invites, and 3) between the designers' own research knowledge and their product choices. I argue that these tensions are predictable outcomes of designing for anthropomorphic engagement rather than incidental failures, and I close with a few implications for HCI research on companion-like AI.

</details>

## Information theory

### [Efficient and Addressable Magic State Cultivation on High-Rate Codes](https://arxiv.org/abs/2612.05984)
*Cheng-Cheng Yu, Zi-Han Chen, Ming-Cheng Chen et al.* · `quant-ph` · arXiv:2612.05984v1 · relevance 0.11

- **In one sentence**: The paper shows magic-state cultivation (a way to prepare the non-Clifford T-type resource states needed for universal quantum computation) on bicycle chain high-rate qLDPC codes, using measurement-based code switching from Steane codes, with simulated per-T-state error rates of 4.3e-7 (megaquop regime) and 5.9e-10 (gigaquop regime) at p = 0.1% circuit-level noise.
- **In plain words**: Quantum computers need a special kind of fuel, called magic states, to run general calculations, and making that fuel is expensive. This paper proposes a cheaper way to make it on a family of error-correcting codes that pack many logical qubits into few physical ones. The authors report, from computer simulations under a specified noise level, that their scheme reaches very low error rates while using less space and time per magic state than earlier cultivation methods.
- **Why it matters**: Lowering the cost of magic states is one of the main bottlenecks for practical fault-tolerant quantum computing, so the reported reductions in space-time cost matter if they hold up. The results are simulation-based, and the text does not show experimental hardware tests, so their practical impact remains to be seen.
- **Background needed**: - Quantum error correction: spreading one logical qubit's information over many noisy physical qubits so errors can be detected and fixed.
- High-rate codes: codes that store many logical qubits per physical qubit, so they need less hardware.
- Magic states (T states): special resource states that let a quantum computer perform non-Clifford operations, which the easier Clifford operations alone cannot provide.
- Magic state cultivation: a method to prepare these states by checking and filtering noisy attempts, rather than distilling them in large factories.
- Code switching: moving logical information from one code to another, here by measuring qubits, to reach a stronger code.
- Circuit-level depolarizing noise at p = 0.1%: a standard simulation model where each gate fails randomly with about 0.1% probability.
- Space-time volume: physical qubits multiplied by time steps, a common cost measure. · level: research-level

<details><summary>Original abstract</summary>

High-rate quantum error-correcting codes offer a promising path to low-overhead fault-tolerant quantum computation. Logical memories and Clifford operations on such codes are now well developed, yet preparing magic states on them remains costly. In this work, we achieve resource-efficient magic state cultivation on bicycle chain codes, a family of high-rate self-dual quantum low-density parity-check codes with transversal global Clifford gates. We cultivate $|T\rangle$ states on Steane codes and load them into a bicycle chain code via direct, measurement-based code switching. A global double check, followed by a second code switch into a higher-distance code, further boosts the fidelity. Under circuit-level depolarizing noise at $p = 0.1\%$, a single switch with soft-output postselection on the $[[42,6,6]]$ code achieves a per-$T$-state error rate of $4.3\times10^{-7}$, supporting megaquop-scale computation. A two-switch route through the $[[70,10,6]]$ code into the $[[130,10,10]]$ code reaches $5.9\times10^{-10}$, supporting gigaquop-scale computation. Our protocol reduces the space-time volume per magic state by factors of $3.0$ to $31$ (megaquop) and $1.7$ to $42$ (gigaquop) relative to previous cultivation protocols. Moreover, through selective loading or a batched code switch without extra data qubits, our protocol prepares resource states for addressable logical $T$ and $S$ gates on arbitrary subsets of logical qubits. Together, these results establish a new paradigm for low-overhead, addressable magic-state preparation on high-rate codes.

</details>

### [On the Optimality of Neural Compression for Structured Stationary Sources](https://arxiv.org/abs/2612.05961)
*Ali Zafari, Jinheng Zhang, Shirin Saeedi Bidokhti et al.* · `cs.IT` · arXiv:2612.05961v1 · relevance 0.10

- **In one sentence**: The paper studies how well neural compression codecs approach the optimal rate-distortion limit on one-dimensional stationary sources (i.i.d., Gauss-Markov, sparse Gaussian, piecewise-constant), linking high-rate saturation to information dimension below one and to entropy-model and latent-transform limits.
- **In plain words**: The paper asks how close learned compression methods, the neural networks used to shrink images and video, come to the theoretical best possible trade-off between file size and error. The authors test them on simple synthetic signals with known statistics, such as sparse spikes or piecewise-constant levels. They report that standard methods fall further behind at high quality for signals with low information dimension, and that separating the coding of spike locations from their amplitudes closes most of that gap.
- **Why it matters**: It offers a measured look at the operational limits of neural codecs and gives concrete architectural guidance tied to source structure. Its relevance beyond these toy sources is not established by the text, so the practical reach is unclear.
- **Background needed**: - Rate-distortion function: the minimum number of bits needed to reconstruct a source within a given error level.
- Neural compression: learned encoder and decoder networks plus a learned probability model (entropy model) that codes the latent representation.
- Stationary source: a signal whose statistics do not change over time; i.i.d. means each sample is independent.
- Gauss-Markov process: a signal where each value depends on the previous one through a simple linear rule plus noise.
- Sparse and piecewise-constant signals: signals that are mostly zero, or that stay flat between occasional jumps.
- Information dimension: a measure of how much effective "continuous" content a source has; values below one mean it is far from fully random in the continuous sense, which makes high-rate coding behave differently.
- High-rate vs. low-rate regimes: high rate means many bits and small error; low rate means few bits and large error. · level: research-level

<details><summary>Original abstract</summary>

Neural compression (NC) algorithms achieve impressive performance in image and video compression. However, their operational limits remain poorly understood, and there is limited guidance for architectural design in relation to source distribution and structure. In this work, we focus on one-dimensional stationary sources, including i.i.d., first-order Gauss-Markov, sparse Gaussian, and piecewise-constant processes. For each class, we study the rate-distortion performance of standard NC algorithms across low and high rates and examine the role of entropy models and active latent representations. We demonstrate high-rate suboptimality of standard NC algorithms in compressing structured sources whose information dimension is strictly smaller than one. For such sources, empirically optimized NC codes saturate at high resolution, leading to a growing gap to the optimal rate-distortion function, whereas perturbing the source with small additive noise restores unit information dimension and eliminates saturation. By analyzing active latent entropies and comparing expressive entropy models, we show that while prior mismatch accounts for much of the gap in memoryless structured sources such as sparse Gaussian sources, the learned transforms limit performance when temporal memory is present, as in piecewise-constant sources. Finally, decoupling discrete spike or jump location coding from continuous amplitude coding significantly improves performance, yielding codes that track the optimal rate-distortion function within a bounded gap.

</details>

## High-energy theory and gravity

### [A tensor is all you need: resolving quantum field theory to four loops and beyond](https://arxiv.org/abs/2612.06299)
*S Abel, M Spannowsky, S Williams* · `hep-th` · arXiv:2612.06299v1 · relevance 0.24

- **In one sentence**: The paper uses tensor network methods to simulate elastic scattering in bi-scalar quantum field theories, comparing weak-coupling results with four-loop perturbation theory and strong-coupling results with a Padé approximant.
- **In plain words**: This paper is about using a numerical technique borrowed from quantum many-body physics, called tensor networks, to study how particles scatter off each other in a simplified quantum field theory. The authors simulate these collisions on a computer and check the results against standard calculation methods. They report that the simulations match known calculations up to a fairly high level of approximation at weak interaction strength, and agree closely with a mathematical extrapolation at strong interaction strength.
- **Why it matters**: A method that works both where traditional expansions are reliable and where they break down could give an independent check on quantum field theory calculations. The text does not show how far the approach extends to realistic theories such as the Standard Model, so its broader reach is uncertain.
- **Background needed**: - Quantum field theory describes elementary particles and their interactions.
- Perturbation theory expands the answer as a series in the interaction strength; "loops" count the successive correction terms, so four-loop means four levels of correction.
- Coupling strength measures how strongly particles interact; weak coupling is where perturbation series converge well.
- Bi-scalar theory is a simplified model with two types of spinless particle, used as a testbed.
- Elastic scattering means colliding particles bounce off each other without changing identity.
- Tensor networks are a way to compress and compute with very large arrays of numbers, originally developed for quantum many-body systems.
- Hamiltonian simulation evolves a quantum system forward in time according to its energy rules.
- A Padé approximant is a rational-function fit used to estimate a series' behaviour beyond where it is directly reliable. · level: research-level

<details><summary>Original abstract</summary>

We present tensor networks as a remarkably precise laboratory for studying quantum field theory, both within and beyond the perturbative regime. At weak coupling, we demonstrate that Hamiltonian simulation of elastic scattering in bi-scalar theories can recover dynamical observables that we compare with perturbation theory up to four-loop order. At strong coupling we find close agreement with the Pad\'e approximant to better than a percent level, beyond the range where the fixed-order expansion remains reliable.

</details>

### [Gravitational Waves from an Early Matter Era: Into the Nonlinear Regime](https://arxiv.org/abs/2612.04478)
*Guillem Dom\`enech, Nicholas Leister* · `gr-qc` · arXiv:2612.04478v1 · relevance 0.21

- **In one sentence**: The paper argues that gravitational waves from an early matter-dominated era, computed separately via scalar-induced waves, the Zel'dovich approximation and N-body simulations, are one continuous source whose spectrum scales universally with amplitude at the nonlinear scale.
- **In plain words**: The paper looks at ripples in spacetime (gravitational waves) that could have been produced in the very early universe, during a period when matter, rather than radiation, dominated the expansion. Earlier studies handled this from three different angles that seemed unrelated, and the authors show they describe the same source in different regimes. They also report that, depending on the starting conditions of the universe's density bumps, the strongest signal comes from clumps of matter falling inward, which they say explains slopes seen in earlier simulations.
- **Why it matters**: The work tries to unify several existing predictions into one benchmark, which could make forecasts for future gravitational-wave detectors more reliable. The text does not say which detectors or observations it targets, so its observational relevance is unclear from this summary alone.
- **Background needed**: - Gravitational waves: tiny distortions of spacetime travelling at light speed, detected by instruments such as LIGO.
- Early matter-dominated era: a hypothetical phase after cosmic inflation in which matter's gravity, not radiation's, set the expansion rate.
- Scalar-induced gravitational waves: waves generated by density fluctuations (scalar perturbations) acting at second order.
- Nonlinear regime: when density contrasts become large, so simple linear calculations stop being accurate.
- Zel'dovich approximation: a standard analytic approximation for how matter moves into clumps as structure forms.
- N-body simulation: a computer simulation that tracks many gravitating particles to model cosmic structure growth.
- Spectrum: how the signal's strength varies with wave frequency; slopes refer to its shape on a log plot. · level: research-level

<details><summary>Original abstract</summary>

An early matter-dominated era can produce abundant gravitational waves, especially once perturbations turn nonlinear. Existing estimates, from scalar-induced waves, the Zel'dovich approximation, and N-body simulations, are treated separately. We show they are the same source in different regimes: the spectrum is continuous and scales universally with amplitude at the nonlinear scale. Depending on the primordial spectrum, the first free-fall plunge or infall onto new halos dominates the nonlinear signal, explaining the slopes from simulations. Our work sets a benchmark for robust predictions.

</details>

## Statistical physics

### [Collective motion of active algal rotors yields spin and drift particles](https://arxiv.org/abs/2612.05105)
*Shefali Srivastava, Snigdha Mohanty, Prince Vibek Baruah et al.* · `cond-mat.soft` · arXiv:2612.05105v1 · relevance 0.14

- **In one sentence**: Experiments on the green alga Chlamydomonas reinhardtii show that hydrodynamic coupling between self-spinning cells forms bound pairs, stable rotating hexagonal clusters in dilute suspensions, and transient linear-moving assemblies whose frequency peaks at a particular cell density.
- **In plain words**: Tiny single-celled algae that spin like rotors can stick together through the water they push around. The paper reports that a few nearby cells form pairs and small groups that circle together for long periods, and that six-cell hexagonal clusters can keep their shape while rotating. In denser suspensions the clusters keep forming, breaking apart and swapping members, and long-lived straight-moving groups appear most often at one particular cell concentration.
- **Why it matters**: It shows how a spinning motion at the scale of one cell can produce moving structures larger than any single cell, which may matter for understanding collective transport in active matter. The text does not establish practical applications, and the broader significance beyond this system is not shown in the abstract.
- **Background needed**: - Chlamydomonas reinhardtii: a freshwater green alga; this species has one flagellum (a whip-like tail) that makes the cell spin.
- Active matter: systems whose units consume energy to move on their own, such as swimming microbes.
- Hydrodynamic interactions: forces transmitted through the surrounding fluid, so one moving body affects its neighbours.
- Bound states and clusters: groups of cells that stay together rather than drifting apart.
- Area fraction: the share of a surface covered by cells, a measure of how crowded the suspension is.
- The text is an abstract only; quantitative results and methods are not given here. · level: intermediate

<details><summary>Original abstract</summary>

Uniflagellate Chlamydomonas reinhardtii cells are active rotors that continuously spin due to self-generated torques. When a few such cells come into close proximity, hydrodynamic interactions spontaneously produce bound states consisting of individually spinning rotors that move along circular trajectories over long time scales. Beyond pairs and small clusters, we observe stable hexagonal clusters that rotate collectively and retain their structure in the dilute regime. Dense suspensions show further complexity wherein the hexagonal clusters continuously assemble and disassemble along with continuous exchange of constituent cells. These highly dynamic suspensions surprisingly also host long lived linear trajectories of active rotors whose occurrence is maximal at a well-defined area fraction. Our results demonstrate how hydrodynamic coupling among active biological rotors generates emergent motile structures with properties absent at the single-cell level, providing a route from localized rotational activity to large-scale collective transport in active matter.

</details>

### [Compressibility of randomized quantum measurement records reveals entanglement and criticality](https://arxiv.org/abs/2612.06300)
*Zahra Farahmand, Nicola Togni, Anna Dawid et al.* · `quant-ph` · arXiv:2612.06300v1 · relevance 0.13

- **In one sentence**: The paper proposes using the Shannon entropy (compressibility) of randomized Pauli measurement records to detect phase transitions and bound entanglement in ground states of transverse-field Ising and XXZ spin chains, with data-driven estimators based on compression and generative neural networks.
- **In plain words**: Physicists often want to know whether a quantum system is entangled or is near a sudden change of phase, such as a material switching from one magnetic state to another, but measuring this directly in large systems is hard. This paper asks what a purely classical property, how compressible a list of random-measurement results is, can reveal about the hidden quantum state. The authors report that this compressibility signals phase transitions in two standard spin models and can be linked to entanglement through lower bounds.
- **Why it matters**: It offers a way to probe quantum many-body behaviour using only classical data from randomized measurements, which are experimentally accessible. The link between data compression and quantum entanglement is the main conceptual contribution, though the text alone does not show how well the approach performs on real experimental data.
- **Background needed**: - Ground state: the lowest-energy state of a quantum system; phase transitions are abrupt changes in its properties as a parameter is tuned.
- Entanglement: quantum correlations between parts of a system that cannot be described separately.
- Randomized measurements: measuring a quantum state in randomly chosen bases and collecting the outcomes as a dataset.
- Shannon entropy: a measure of how unpredictable data is; low entropy means the data can be compressed heavily.
- Lossless compression and arithmetic coding: methods that shrink data without losing information; their output length approximates the entropy.
- Transverse-field Ising and Heisenberg XXZ models: standard toy models of magnetism used to test theories of quantum phase transitions.
- Classical Fisher information: a measure of how sensitive a probability distribution is to a parameter, used here as a diagnostic. · level: research-level

<details><summary>Original abstract</summary>

Quantum correlations underlie emergent collective phenomena in many-body systems, including quantum phase transitions. Entanglement measures are powerful tools for characterizing these phenomena, but remain challenging to evaluate in large systems. Randomized measurement protocols offer an experimentally accessible route to probing quantum correlations and entanglement measures. Here, we take a complementary perspective and investigate what classical information-theoretic properties of randomized measurement records reveal about the underlying quantum state. We focus on the Shannon entropy of randomized Pauli measurement outcomes, termed the randomized measurement entropy (RME), which is directly linked to the compressibility of the data. We show that the RME of ground states signals phase transitions in transverse-field Ising and Heisenberg XXZ Hamiltonians. We derive lower bounds relating the RME to the entanglement within a quantum state and show that, for pure states, the RME can also certify entanglement. To study the RME directly from measurement records, we propose two data-driven approaches: a proxy based on lossless data compression and an estimator based on generative neural networks, which we connect through arithmetic coding. Finally, we study the classical Fisher information of the randomized measurement records as a complementary diagnostic of phase transitions. Together, these results connect the compressibility of classical measurement records to quantum entanglement, opening new avenues for probing quantum many-body phenomena directly from randomized measurement data.

</details>

## Condensed matter

### [Spectral localizer versus winding marker in the disordered Su-Schrieffer-Heeger chain](https://arxiv.org/abs/2612.05923)
*Dunkan Mart\'inez, Alexander L\'opez, Rodrigo P. A. Lima et al.* · `cond-mat.dis-nn` · arXiv:2612.05923v1 · relevance 0.18

- **In one sentence**: The paper compares two real-space topological markers, the spectral localizer and the winding marker, on the disordered Su-Schrieffer-Heeger chain under hopping (chiral-symmetric) and on-site (chiral-breaking) disorder, and proposes a statistical reliability threshold for the localizer gap.
- **In plain words**: The paper looks at a simple model of a one-dimensional chain of atoms with irregular spacing or irregular energies, and asks whether two mathematical tools can correctly tell which "topological phase" the chain is in. Topological phases are states of matter whose key property stays put even when the material is messy. The authors found the two tools agree when the disorder is in the bonds between atoms, but the spectral localizer gives wrong whole-number answers once disorder in the atom energies gets too large compared with its own robustness measure.
- **Why it matters**: Real materials are never perfectly ordered, so tools that work without assuming a repeating pattern are needed; the paper gives a practical guide to when one such tool can be trusted. The text does not establish how this transfers to specific experiments or devices.
- **Background needed**: - Topological phase: a property of a material that is robust to small changes, often shown by edge states.
- Su-Schrieffer-Heeger (SSH) chain: a simple one-dimensional model of atoms alternating weak and strong bonds.
- Chiral symmetry: a symmetry that the model can have; hopping disorder keeps it, on-site disorder breaks it.
- Real-space marker: a number computed from the actual positions and couplings in a disordered system, instead of from a repeating crystal momentum.
- Spectral localizer: a real-space marker built from the Hamiltonian plus a position operator; its "gap" measures how robust the result is.
- Winding marker: an alternative real-space marker tied to the chain's winding number.
- Signature: an integer computed from the localizer's eigenvalues. · level: research-level

<details><summary>Original abstract</summary>

Real-space topological markers are essential to characterize topological phases in systems without translational invariance. We compare two of them, the spectral localizer and the winding marker, in the disordered Su-Schrieffer-Heeger chain, considering both hopping disorder, which preserves chiral symmetry, and on-site disorder, which breaks it. Both diagnostics yield consistent results in the clean limit and in the presence of hopping disorder, including disorder-induced topological phases in the nominally trivial regime. The spectral localizer is computationally less demanding and offers an intrinsic measure of robustness through its localizer gap. For on-site disorder, the localizer signature remains reliable as long as the chirality breaking disorder is small compared with the localizer gap; beyond this point, it returns integer values that do not correspond to any real topological phase. A statistical model of these failures provides a practical reliability threshold for the localizer gap, showing the limitations of applying the spectral localizer beyond its symmetry class.

</details>

### [Programmable Frustrated XY Magnets on a Superconducting Quantum Processor](https://arxiv.org/abs/2612.04489)
*Andreas Feuerpfeil, Johannes Motruk, Dmitry Abanin et al.* · `cond-mat.str-el` · arXiv:2612.04489v1 · relevance 0.17

- **In one sentence**: A proposal that uses far-detuned transmons as virtual couplers so square-grid superconducting processors can simulate frustrated XY magnets (square J1-J2, anisotropic triangular, breathing kagome), with quasi-adiabatic ramps and simulated dynamical susceptibilities aimed at three open questions.
- **In plain words**: Quantum spins sitting on a lattice can be frustrated, meaning they cannot all satisfy their preferred alignment at once, which can produce exotic states such as quantum spin liquids. This paper proposes using a superconducting quantum chip, whose qubits are normally wired only to nearest neighbours, to mimic these frustrated magnets by routing interactions through extra, strongly detuned qubits. It describes how to prepare starting states and slowly tune the chip toward several frustrated lattice shapes, then simulate how the system responds to probing.
- **Why it matters**: It offers a route to study frustrated quantum magnets in a programmable setting, free of the fixed couplings, disorder and phonons that complicate real crystals. The text is a proposal with simulations; it does not report experimental results, so whether the hardware can deliver these answers remains untested.
- **Background needed**: - Spin: a tiny quantum magnetic moment; a spin model describes how neighbouring spins interact.
- XY model: spins that rotate in a plane; a simplified quantum magnet model.
- Frustration: geometry (triangles, kagome patterns) prevents all neighbour bonds from being satisfied at once.
- Quantum spin liquid: a magnetic state with no ordered pattern even at very low temperature, with long-range entanglement.
- Superconducting transmon qubits: microwave circuits used as quantum bits; here they are both the simulated spins and mediators.
- Quasi-adiabatic ramp: slowly changing a control parameter so the system stays near its ground (lowest-energy) state.
- Dynamical susceptibility: how a system absorbs and responds to a probe at different energies and frequencies.
- Tensor networks: classical numerical methods for simulating quantum many-body systems; limited for large two-dimensional systems. · level: research-level

<details><summary>Original abstract</summary>

Frustrated magnets can host quantum spin liquids, yet observing them in crystals is challenging due to fixed couplings, disorder, and phonons. Superconducting processors can realize spin Hamiltonians, but nearest-neighbor wiring has so far largely limited them to XY models on square lattices. Here we propose far-detuned transmons as virtual interaction mediators, turning square-grid processors into programmable frustrated XY magnets that sweep continuously across square $J_1$--$J_2$, anisotropic triangular, and breathing-kagome lattices. Quasi-adiabatic ramps from digitally prepared singlet dimers reach low-energy states within experimental coherence times. We simulate dynamical susceptibilities along these sweeps, sharpening three open questions: (i) whether the square-to-triangular transition hosts a deconfined quantum critical point, (ii) whether continua above the magnons stem from multi-magnon scattering or 1D spinon remnants in anisotropic triangular systems, and (iii) whether the kagome lattice hosts a gapless or gapped spin liquid. Because ramp duration and conserved magnetization independently set temperature and effective field, $> 200$-transmon processors can distinguish these competing states via finite-temperature dynamics and calorimetry beyond the reach of 1D tensor networks for systems with $\geq 48$ data qubits.

</details>

## Particle physics

### [Reconstructing the Milky Way's dark matter halo from local dark matter experiments](https://arxiv.org/abs/2612.05283)
*Luis Noah Hilgenberg, Joerg Jaeckel, Rohan Kulkarni* · `hep-ph` · arXiv:2612.05283v1 · relevance 0.20

- **In one sentence**: The paper uses a local measurement of the dark matter velocity distribution at the Sun's position, as might come from wave-like dark matter detectors, to set up a boundary-value problem for the spherical, isotropic halo outside the Sun's orbit, and finds that several distributions admit more than one solution with positive enclosed mass.
- **In plain words**: Scientists looking for dark matter, the invisible substance thought to make up most of the mass of galaxies, may soon be able to measure how fast dark matter particles move near the Sun. This paper asks what that local measurement can tell us about the dark matter farther out in the Milky Way. The authors solve the underlying mathematical problem for several example speed patterns and find that some of them allow more than one possible outer structure, which differ in how much mass lies inside the Sun's orbit.
- **Why it matters**: If a local speed measurement can select among possible halo models, it would link lab-style detector results to the large-scale mass of our galaxy, which is otherwise hard to pin down. The text does not show how well this would work with real, noisy data; the authors say they do not aim for a fully realistic treatment and only briefly discuss measurement uncertainties.
- **Background needed**: - Dark matter: unseen matter inferred from its gravitational effects; it is thought to form a large roughly spherical halo around the Milky Way.
- Direct detection: experiments that try to catch dark matter particles hitting detectors on Earth.
- Wave-like dark matter: a model in which dark matter behaves like a wave (e.g., an ultralight field) rather than as separate particles.
- Velocity distribution: how many particles move at each speed and direction at a given place.
- Isotropic, spherical, equilibrium halo: a simplifying model where the halo is round, looks the same in all directions, and is stable.
- Escape speed: the speed above which a particle leaves the galaxy's gravitational pull.
- Boundary-value problem: finding a solution to an equation that must satisfy conditions at its edges, here the local density, escape speed, and finite total mass.
- Circular speed: the speed of a circular orbit at a given radius, which depends on the mass enclosed inside that radius. · level: research-level

<details><summary>Original abstract</summary>

Experiments aiming for the direct detection of wave-like dark matter often have the ability to measure the local (at the Sun's position in the Milky Way) dark matter velocity distribution within a relatively short amount of time. We ask what such a measurement implies for the halo outside the solar radius. For a spherical, isotropic halo in equilibrium, the density there depends only on the measured part of the distribution function. The outer halo therefore obeys a boundary-value problem set by that distribution, the local density and escape speed, and the requirement of finite total mass. We solve this problem for several example distributions. We find that depending on the distribution there is more than one solution with positive mass enclosed inside the Sun's orbit around the center of the Milky Way. The solutions differ in the size of the enclosed mass and therefore in the local circular speed around the Galactic center. A measurement of this speed can thus select a solution. While not aiming for a fully realistic treatment, we briefly discuss the influence of measurement uncertainties on the reconstruction.

</details>

### [Cosmic birefringence from oscillating dark matter without washout](https://arxiv.org/abs/2612.05577)
*Iman Motie* · `hep-ph` · arXiv:2612.05577v1 · relevance 0.18

- **In one sentence**: Proposes that isotropic CMB birefringence (a rotation of light's polarization by about 0.3 degrees) could come from the non-oscillating average of an oscillating dark-matter field squared, sourcing a light axion through a single CP-violating coupling, which the authors argue avoids the washout that plagues ordinary axion dark matter.</one_liner>
<parameter name="plain">Light from the early universe, the cosmic microwave background (CMB), appears to have its polarization slightly twisted, by about 0.3 degrees. Ordinary axion dark matter struggles to explain this because it wobbles so fast in the early universe that it scrambles the effect. This paper suggests a route around that problem: the average of the squared dark-matter field does not wobble, and it could drive a light particle that twists the light only when it counts.
- **Why it matters**: If correct, it offers a way for a dark-matter field to explain the observed twist without the usual cancellation, and it makes a testable prediction: the reionization signal should be unrotated, which future LiteBIRD measurements could check. The text is a short abstract only, so the strength of the argument and the viability of the proposed window cannot be judged from it.</why>
<parameter name="background">- Birefringence: a material or field that rotates the polarization (orientation of the light's wave) of passing light.
- CMB (cosmic microwave background): faint leftover light from about 380,000 years after the Big Bang; its polarization is measured to test new physics.
- Recombination and last scattering: the period when the early universe became transparent, and the moment that light was last scattered on its way to us.
- Axion: a hypothetical very light particle, a candidate for dark matter; CP violation is a asymmetry between matter and its mirror-image behavior.
- Washout: averaging-out of a signal when a field oscillates rapidly, so its net effect cancels.
- Reionization: the later epoch when starlight re-ionized gas in the universe.
- LiteBIRD: a planned satellite mission to measure CMB polarization.
- Ultralight mass: a particle mass so small that its wavelength is cosmically large.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

A hint of isotropic CMB birefringence, $\beta\simeq0.3^\circ$, is hard to attribute to axion dark matter: its oscillations during recombination wash out the polarization. We note that an oscillating dark-matter field $\phi$ carries a non-oscillating quantity, $\langle\phi^2\rangle=\rhoDM/m^2$. If $\phi^2$ sources a light axion through a single CP-violating coupling, the rotation is generated at last scattering with a washout below $\beta^2\approx3\times10^{-5}$ and no variation of $\alpha$. An ultralight-mass window remains open, and the reionization signal is unrotated, a calibration-insensitive test for LiteBIRD.

</details>

## Nuclear physics

### [Photons and Dileptons in Heavy-Ion Collisions: Recent Theoretical Developments](https://arxiv.org/abs/2612.04565)
*Xiang-Yu Wu* · `nucl-th` · arXiv:2612.04565v1 · relevance 0.18

- **In one sentence**: A conference proceeding reviewing recent theory work on photons and dileptons (lepton pairs) as electromagnetic probes of quark-gluon plasma produced in heavy-ion collisions, covering minijet effects, direct-photon scaling, prompt-photon baselines, intermediate-mass dileptons as thermometers, and dilepton polarization.
- **In plain words**: When heavy nuclei are smashed together at very high energy, they briefly form a very hot soup of quarks and gluons. This short paper is a review of recent theory work using light particles that escape that soup, namely photons (particles of light) and pairs of electrons or muons (dileptons), as messengers that carry information about the soup's properties and how it evolves over time. The text summarizes several topics: extra particle showers called minijets, how the number of photons scales with collision size, uncertainties in a background of photons, using lepton pairs as a kind of thermometer, and the orientation of lepton pairs as a clue to early-stage dynamics.
- **Why it matters**: Photons and dileptons leave the hot matter without being strongly disturbed by it, so they are one of the few direct windows into its early and hot phases. The text is a review and does not report new measured results, so its value lies in mapping open theory questions rather than settling them.
- **Background needed**: - Heavy-ion collisions: experiments that collide large atomic nuclei at near light speed to recreate the quark-gluon plasma, a state of matter thought to have existed in the first microseconds after the Big Bang.
- Quark-gluon plasma (QGP): a hot, dense soup of free quarks and gluons, the particles that normally bind inside protons and neutrons.
- Electromagnetic probes: photons and lepton pairs, which interact weakly with the strongly interacting medium and so carry information out of it.
- Direct photons vs. prompt photons: photons produced directly in the collision, as opposed to those from decays of other particles; the "baseline" is the expected background of such photons.
- Dileptons: pairs of oppositely charged leptons (e.g., electron and positron); their invariant mass is used to infer the temperature of the source.
- Minijets: low-energy-scale jets of particles from hard scattering events; they can add to photon and dilepton yields.
- Dilepton polarization: the preferred direction of spin or orientation of the lepton pair, which can reflect the non-equilibrium state of matter just after the collision. · level: research-level

<details><summary>Original abstract</summary>

Photons and dileptons are emitted throughout the evolution of relativistic heavy-ion collisions and provide complementary access to the microscopic properties and space-time dynamics of QCD matter. In this proceeding, selected recent theoretical developments in electromagnetic probes are reviewed. We highlight minijet effects on photon and dilepton production, direct-photon multiplicity scaling, and uncertainties in the low-momentum prompt-photon baseline. The use of intermediate-mass dileptons as a thermometer of the quark-gluon plasma is reviewed. Finally, dilepton polarization is introduced as a complementary probe of pre-equilibrium dynamics.

</details>

### [Charged to neutral Kaon imbalance in nuclear collisions](https://arxiv.org/abs/2612.05302)
*Martin Rohrmoser, Francesco Giacosa* · `hep-ph` · arXiv:2612.05302v1 · relevance 0.16

- **In one sentence**: A quark-recombination analysis builds a kaon-multiplicity ratio that corrects for the neutron-proton imbalance in colliding nuclei, to test isospin-symmetry violation in heavy-ion collisions and to predict other isospin-imbalance ratios.
- **In plain words**: When heavy atomic nuclei smash into each other at high energy, they produce more charged kaons than neutral kaons, on average. This paper asks how much of that difference comes from the nuclei being unequal in their numbers of protons and neutrons, rather than from a deeper breakdown of isospin symmetry (the rule that protons and neutrons are treated as equivalent by the strong force). The authors use a quark-recombination model and a special ratio of kaon counts that cancels out the known starting imbalance, and report that a real violation remains, at a stated 6-sigma significance.
- **Why it matters**: A clean test of isospin symmetry in high-energy collisions would matter for understanding how the strong force behaves and how particles form from quarks. The text does not show how the result connects to other measurements or theories, so its wider significance is unclear from this summary alone.
- **Background needed**: - Kaons: a type of meson (a particle made of a quark and an antiquark). Charged and neutral kaons are counted separately.
- Isospin: a bookkeeping quantity that treats protons and neutrons as two states of one particle. Isospin symmetry means the strong force ignores this difference.
- Heavy-ion collisions: experiments that collide large nuclei such as gold or lead at very high energies to briefly create hot, dense matter.
- Quark recombination: a model in which particles form when quarks gather together, rather than being produced one at a time.
- Sigma: a unit of statistical confidence; 6 sigma corresponds to a very small chance that the result is a fluke, under the paper's assumptions. · level: research-level

<details><summary>Original abstract</summary>

Nuclear collisions exhibit on average a larger production of charged Kaons as compared to neutral Kaons, corresponding to an isospin imbalance. In order to better isolate possible isospin-symmetry violations within a quark-recombination model, we study a function of kaon multiplicities that accounts for the isospin imbalances in the initial state of colliding ions. With this approach, isospin-symmetry violation is confirmed at the 6-sigma level in the case of heavy-ion collisions. Then, we predict ratios of other possible isospin imbalances in nuclear collisions.

</details>

## Quantum information and computing

### [Interpretability in Quantum Machine Learning](https://arxiv.org/abs/2612.06245)
*Michael Montgomery, Sonika Johri* · `quant-ph` · arXiv:2612.06245v1 · relevance 0.25

- **In one sentence**: The paper builds circuits that perform Fourier sampling on approximate quantum classifiers for binary-encoded data, derives how the bias and variance of the sampling probabilities depend on feature-register dimension and classifier indecisiveness under a gauge-invariance assumption, and tests this assumption numerically on gene expression models with up to 14 qubits.
- **In plain words**: Machine learning models can predict well but are often hard to explain. This paper looks at quantum machine learning models, which are trained quantum circuits used as classifiers, and asks whether their internal patterns can be read out in a structured way. The authors build circuits that extract these patterns and show, under a stated assumption, how much their readings should vary between separate training runs; they then check that assumption on gene expression models with up to 14 qubits.
- **Why it matters**: Interpretability is a major concern for predictive models in science, and the text claims these quantum models can be both predictive and interpretable, which could matter for data-driven discovery. The result depends on a gauge-invariance assumption that the authors test only numerically on a limited set of models, so its general reach is not established by the text.
- **Background needed**: - Quantum classifier: a parameterized quantum circuit trained to assign inputs to classes.
- Qubit: the basic unit of quantum information; 14 qubits is a small-scale experiment.
- Binary strings: data encoded as sequences of 0s and 1s.
- Fourier sampling: measuring a function's frequency-like components, here used to probe which input patterns the classifier relies on.
- Hilbert space dimension: the size of the quantum state space, roughly how many distinct configurations the circuit's register can hold.
- Gauge invariance: the idea that certain changes of representation in the trained unitaries (the quantum operations) do not affect the observable quantities.
- Variance and bias across training runs: how much the readouts fluctuate between independent trainings and how far they sit from an expected value.
- Gene expression data: measurements of how strongly genes are active, used here as a real-world dataset. · level: research-level

<details><summary>Original abstract</summary>

Despite the success of machine learning methods in building powerful predictive models, their interpretability can be significantly limited. In this work, we construct circuits for Fourier sampling of approximate quantum classifiers that work on data where both the input and the output are encoded as binary strings. Under a gauge invariance assumption on the distribution of trained unitaries, we show that the bias and variance of Fourier sampling probabilities across independent training runs are governed by the Hilbert space dimension of the feature register and the indecisiveness of the classifier. We then devise and efficient numerical test to check for consistency with the gauge invariance assumption and apply it to several models trained with the Red Cedar quantum machine learning framework on gene expression data using up to 14 qubits. The models satisfy interpretability alongside prediction, thereby expanding the potential uses of quantum computers in data-driven discovery.

</details>

### [Constructive examples of superadditivity of classical communication via quantum error correcting codes](https://arxiv.org/abs/2612.06131)
*Peixue Wu* · `quant-ph` · arXiv:2612.06131v1 · relevance 0.19

- **In one sentence**: The paper gives a deterministic superadditivity example for classical communication over a quantum channel, built from a quantum error-correcting stabilizer code on 50 qubits with five checks and 2^17 unitary errors, where the minimum output entropy fails to be additive under a stated code-rate versus correctability inequality.
- **In plain words**: The paper asks whether sending entangled quantum states through a noisy quantum channel can carry more classical information than sending unentangled ones, which would be a surprising effect. Earlier examples showing this needed enormous systems, so they were hard to pin down concretely. The authors build a new example from quantum error-correcting codes on a 50-qubit system, which is much smaller than the previous known cases.
- **Why it matters**: Superadditivity of classical capacity is a known open-style question in quantum information theory, and a concrete small example makes the effect checkable and easier to study. The text does not claim wider practical consequences, and its relevance beyond this theoretical question is not stated.
- **Background needed**: - Quantum channel: a noisy process that transmits quantum systems (qubits).
- Qubit: the quantum analogue of a bit, which can be in superpositions and entangled with other qubits.
- Classical communication rate: how many bits per use of the channel can be reliably sent.
- Superadditivity: combining channel uses with entangled inputs gives more than the sum of separate uses.
- Minimum output entropy: a measure of how much randomness the channel output is guaranteed to have; its additivity is tied to capacity.
- Quantum error correction and stabilizer codes: methods that encode information redundantly so errors can be detected and undone.
- Quantum Hamming bound: a limit on how densely errors can be packed into a code, used here as a benchmark for code rate.
- Unitary error: a reversible disturbance to a quantum state, such as a rotation. · level: research-level

<details><summary>Original abstract</summary>

Entangled inputs can increase the rate of classical communication over a quantum channel, but the deterministic examples known so far require enormous systems. We propose a new construction based on quantum error correction codes. The input is tested via a quantum code, sent through a mixture of unitary errors, and replaced by the maximally mixed state if the test fails. The minimum output entropy of this channel is not additive when the errors are approximately distinguishable on every codeword and the rate of the code is far beyond the quantum Hamming bound, and we express this balance relation by an inequality involving code rate and correctability. As an example, we present a stabilizer code with five checks on 50 qubits and $2^{17}$ deterministic unitary errors that satisfy this inequality, thereby establishing a deterministic construction on a 50-qubit system, significantly improving the previously established system size.

</details>

## Optics and atomic physics

### [Magnetic-octupole hyperfine structure along isoelectronic sequences: prospects for quantum logic spectroscopy](https://arxiv.org/abs/2612.05760)
*Ruben de Groote, Deviprasath Palani* · `physics.atom-ph` · arXiv:2612.05760v1 · relevance 0.11

- **In one sentence**: Proposes measuring nuclear magnetic-octupole moments in highly charged ions with p electron or p hole structure using quantum logic spectroscopy and radiofrequency or microwave hyperfine interrogation, supported by screened relativistic calculations across ten isoelectronic sequences.
- **In plain words**: Atomic nuclei have shapes and magnetic properties that can be probed by how their surrounding electrons' energy levels split. One of these properties, the magnetic octupole moment, has been measured for only a few nuclei because it is hard to extract. This paper proposes studying ions with more electrons removed, using a technique that pairs a well-controlled "logic" ion with the target ion to read out its state, and reports calculations suggesting many candidate ions across 43 elements.
- **Why it matters**: It offers a common experimental strategy that could extend these nuclear measurements to many more stable and radioactive nuclei, which could inform nuclear structure studies. The text is a theoretical proposal based on calculations, so the practical feasibility and actual measurement outcomes remain untested here.
- **Background needed**: - Hyperfine structure: tiny energy splittings of atomic levels caused by the nucleus's magnetic and electric properties.
- Magnetic octupole moment: a higher-order nuclear magnetic property, weaker and harder to measure than the magnetic dipole moment.
- Isoelectronic sequence: a family of ions with the same number of electrons, differing only in nuclear charge; higher charge states have stronger relativistic effects.
- Quantum logic spectroscopy: using one ion (a control ion) whose quantum state is manipulated and read out, coupled to a target ion whose spectrum is hard to probe directly.
- Fine-structure transition: an energy split from electron spin-orbit coupling, used here as the optical interface.
- Radiative lifetime: how long an excited atomic state lasts before emitting light; relevant to whether a transition is usable. · level: research-level

<details><summary>Original abstract</summary>

Nuclear magnetic-octupole moments have been measured for relatively few nuclei, in part because their extraction requires precision spectroscopy of suitable electronic states and control of higher-order hyperfine mixing. We propose extending these measurements to ions in higher charge states by combining quantum logic spectroscopy with radiofrequency or microwave interrogation of the hyperfine structure. Ions with a single $p$ electron or $p$ hole offer a common electronic structure in which a fine-structure transition provides the interface for quantum logic, and the $J=3/2$ level supports the octupole interaction. Using screened relativistic calculations across ten isoelectronic sequences, we find that the octupole electronic factor increases with charge while the magnetic-dipole--electric-quadrupole mixing contribution from the fine-structure partner decreases relative to that factor. Comparisons with correlated atomic calculations test the validity of the screened model. From the optical wavelengths and estimated radiative lifetimes, we find candidate ions in 43 elements. These results identify a common experimental strategy for extending magnetic-octupole-moment measurements to a substantially wider range of stable and radioactive nuclei.

</details>

### [Nonlinear Optical Processing With Reconfigurable Optofluidic Random Lasers](https://arxiv.org/abs/2612.05229)
*Bahad{\i}r Utku Kesgin, Eren Akyol, Murat Ku\c{s}cu et al.* · `physics.optics` · arXiv:2612.05229v1 · relevance 0.11

- **In one sentence**: The paper proposes and experimentally tests an optofluidic random laser (a flowing dye in a structured microchannel, pumped by a microchip laser) whose competing lasing modes provide the nonlinearity for optical image classification, with the input encoded in the pump shape via phase-only holograms.
- **In plain words**: Neural networks, the AI systems behind image recognition, need a "nonlinear" step that bends signals in complicated ways, and this is hard to do with light. The authors use a laser made of flowing dye whose many light patterns compete for the same energy source, and they shape the pump light to carry the image. Using a simple trained readout on top, they report classification accuracy comparable to digital neural networks on several tasks, such as remote sensing and breast ultrasound images.
- **Why it matters**: It offers a physical route to the nonlinear computation that optical computers usually lack, which could matter for faster or lower-power AI hardware. The text supports the reported accuracy claims only as described in the abstract; how well the approach scales to larger or harder tasks is not shown here, so its wider significance is uncertain.
- **Background needed**: - Neural network: a computing model that learns to classify inputs, such as images, by adjusting weights.
- Nonlinear function: a rule where output is not proportional to input; needed for networks to learn complex patterns.
- Laser: a device that emits coherent light when a gain medium is pumped with energy.
- Random laser: a laser whose feedback comes from scattering off random structures rather than mirrors, so many modes lit at once compete.
- Mode competition: different light patterns share limited gain and suppress one another, creating nonlinearity.
- Holograms (phase-only): patterns that shape the phase of light, here used to write the input image onto the pump beam.
- Linear readout: a simple trained layer that maps measured signals to class labels.
- Deep residual network: a standard deep learning architecture used here as a digital benchmark. · level: research-level

<details><summary>Original abstract</summary>

Optical computing harnesses the parallelism of light for machine learning, but nonlinear functions that are necessary for neural networks remain difficult to realize optically. Random lasers draw their feedback from multiple scattering, so many lasing modes with random spatial profiles compete for one shared gain medium. Here, we show that this mode competition acts as a nonlinear medium for optical computing. Our processor is an optofluidic random laser, a dye solution flowing through a structured microchannel and pumped by a sub-nanosecond microchip laser. Input images are written as phase-only holograms that shape the pump at constant pump energy, so the data reshape the gain landscape rather than the emitted light. We first show analytically that pump-mode overlaps act as fixed random weights and that mode competition in a random laser acts as a nonlinear computing medium. We then show experimentally that the random laser yields high accuracies, on par with digital neural networks, in tasks ranging from remote sensing to biomedical image classification. With only a trained linear readout, the laser outperforms the same readout of the raw input on remote-sensing and material-texture classification and matches a deep residual network on breast ultrasound images. Our approach also enables all-optical classification by recognizing the spectral fingerprint of each class. Since the flowing dye renews the gain and the chip and the fluid set the modes, these results open a route to self-renewing and reconfigurable photonic neural networks.

</details>

## Fluids and plasma

### [Closures for drag, lift, and torque for dynamic arrays of spherocylinders using an Immersed Boundary Method](https://arxiv.org/abs/2612.05258)
*R. Panjabi, A. H. Huijgen, M. W. Baltussen* · `physics.flu-dyn` · arXiv:2612.05258v1 · relevance 0.08

- **In one sentence**: Particle-resolved immersed boundary simulations of freely moving spherocylinders (aspect ratio 4) at solid fractions 0.1–0.4 and Reynolds numbers 5–500 derive closures for drag, lift, and torque, including mean, standard deviation, and an integral fluctuation timescale.
- **In plain words**: Many industrial powders and granules are rod-like or capsule-shaped rather than round, and the fluid force on them is hard to predict. This paper simulates many such capsule-shaped particles moving freely in a fluid, resolving the flow around each one, and records the forces and torques on them. It reports how these forces depend on the particle's angle to the flow, on the fluid's Reynolds number (a measure of how fast and turbulent the flow is), and on how crowded the particles are.
- **Why it matters**: Simple force formulas for non-round particles would help engineers model processes such as fluidization, conveying, and granulation, which the text names as motivations. The text claims this is the first particle-resolved study of freely moving spherocylinders of this kind, and it proposes a stochastic model built from the correlations; how well that model works in practice is not shown in the text provided.
- **Background needed**: - Spherocylinder: a cylinder with hemispherical caps; aspect ratio 4 means length is four times its width.
- Drag: fluid force resisting motion along the flow; lift: force sideways to the flow; torque: force that rotates the particle.
- Solid fraction (φ): share of the volume occupied by particles.
- Reynolds number (Re): ratio of inertial to viscous forces; low Re means slow, syrupy flow, high Re means faster, more inertial flow.
- Particle-resolved simulation: computes the flow around each individual particle rather than using averaged equations.
- Immersed boundary method: a numerical technique that represents solid surfaces on a fixed fluid grid.
- Stochastic model: a model that uses random fluctuations, here driven by the measured variability and timescale. · level: research-level

<details><summary>Original abstract</summary>

Non-spherical particles are frequently encountered in industrial particle-processing applications, including granulation, conveying, and fluidization. Understanding the hydrodynamic forces acting on these particles is essential for optimizing these processes. Although previous studies have derived hydrodynamic correlations from static configurations, this work presents the first particle-resolved computational fluid dynamics simulations to determine the drag force and hydrodynamic torque of freely moving spherocylinders with an aspect ratio of 4. The suspensions have solid fractions of $\phi = 0.1- 0.4$ and Reynolds numbers of $Re = 5 - 500$. Independent of initial configuration, the particles adopt a random orientation distribution with a slight preferred orientation of $60\degree$ relative to the flow direction. The drag force scales with the sine-squared of the orientation angle, whereas the lift and pitching torque scale with a combination of the sine and cosine of the orientation angle. Drag force, lift and pitching torque all increase with increasing Reynolds number and solid fraction, whilethe lateral drag and other torque components are not significant. As the random particle motion introduces substantial variability in these quantities, the mean and standard deviation of the significant forces and torque are correlated across the investigated flow conditions. Besides these correlations, the moving particle simulations also provide an integral timescale for the fluctuations. All these correlations combined model the full dynamics of moving particles using a stochastic model to describe the full dynamics of processes such as fluidization.

</details>

### [Dual gauge theory for two-dimensional superfluid turbulence](https://arxiv.org/abs/2608.12485)
*Tobias Helbig, Sayak Bhattacharjee, Srinivas Raghu* · `cond-mat.quant-gas` · arXiv:2608.12485v2 · relevance 0.08

- **In one sentence**: The paper reformulates two-dimensional superfluid turbulence as a dual gauge theory in which point vortices source an emergent U(1) gauge field, and numerically reports an inverse energy cascade and Kolmogorov-like kinetic energy spectrum.
- **In plain words**: Superfluids are fluids that flow without friction, and when they churn chaotically in two dimensions, they are full of tiny whirlpools called vortices. This paper rewrites the motion of these whirlpools using a mathematical framework borrowed from electromagnetism, where the vortices act like electric charges. The authors simulated this setup with forcing and damping and found it settles into a steady turbulent state.
- **Why it matters**: The approach offers a new way to describe superfluid turbulence through a dual description, and the simulations reproduce features known from ordinary 2D fluid turbulence. The text does not show how far the method extends beyond these simulations, so its broader value is uncertain.
- **Background needed**: - Superfluid: a fluid with zero viscosity that can flow without losing energy to friction.
- Two-dimensional turbulence: chaotic flow confined to a plane, where energy tends to move toward large scales (an "inverse cascade") rather than small ones.
- Vortex: a whirlpool-like swirl of fluid; in superfluids, vortices are quantised and point-like.
- Gauge field / U(1): the mathematical structure of electromagnetism; here it is an emergent field, not a real electromagnetic one.
- Duality: rewriting one physical problem in the mathematical language of another so the vortices become the sources of a field.
- Kolmogorov scaling: a predicted power-law relation between energy and scale in turbulent flow, used as a benchmark. · level: research-level

<details><summary>Original abstract</summary>

We describe turbulent hydrodynamics of superfluids in two spatial dimensions through a dual formulation, in which point-like vortices are coupled to an emergent 2+1 dimensional $U(1)$ gauge field. The turbulent cascade of superfluid kinetic energy manifests as transfer between modes of the dual electric field. The dual equations of motion directly yield superfluid hydrodynamics. We numerically evolve these in the presence of forcing and dissipation and find that the system approaches a turbulent statistical steady state. In the nearly incompressible regime, we observe clustering of like-signed vortices and an approximately constant negative incompressible energy flux over a broad wavenumber range, signalling the presence of an inverse energy cascade. The incompressible kinetic energy spectrum is consistent with Kolmogorov's scaling law for two-dimensional fluid turbulence, with closer agreement when only the energy contribution from clustered vortices is considered.

</details>

## Biological physics

### [A conservative scheme for the Nernst-Planck-Poisson equations with discontinuous coefficients for describing terminal processes in excitable cells](https://arxiv.org/abs/2612.06250)
*Andrey Zakharov* · `q-bio.QM` · arXiv:2612.06250v1 · relevance 0.09

- **In one sentence**: A numerical electrodiffusion model of a cell membrane, solving coupled Nernst-Planck-Poisson equations with discontinuous coefficients in a conservative (mass-preserving) finite-difference style, is used to track four ions and the electric potential across cytoplasm, membrane and limited extracellular space.
- **In plain words**: Nerve and brain cells keep their insides and outsides at different ion concentrations, and this difference produces their electrical voltage. This paper describes a computer model that simulates how potassium, sodium, chloride and large organic anions move across a cell membrane and how the voltage changes over time. The authors focus on making sure the simulation does not create or lose charged matter at the boundaries, which matters when the space outside the cell is small and the membrane permeability changes permanently.
- **Why it matters**: The text says the model can describe irreversible, long-lasting shifts in membrane permeability, which the authors link to spreading depolarizations and negative ultraslow potentials seen in migraine, head injury and brain ischemia. The text presents this as a possible tool for interpreting experimental data; it does not report validation against such data, so its practical value is not yet shown.
- **Background needed**: - Electrodiffusion: movement of charged ions driven by concentration gradients and electric fields.
- Nernst-Planck equations: describe how each ion's concentration changes by diffusion and drift.
- Poisson equation: links charge distribution to the electric potential.
- Discontinuous coefficients: properties (such as diffusion rates) that change abruptly at interfaces like the membrane.
- Conservative scheme: a numerical method that keeps total amounts of each substance exactly balanced.
- Spreading depolarization: a slow wave in which brain cells lose their voltage gradient, seen in migraine and injury.
- Ultraslow potentials: very slow changes in brain electrical activity, studied in relation to these events. · level: research-level

<details><summary>Original abstract</summary>

In this work a numerical electrodiffusion model of the cell membrane has been created. The model is used to study the dynamics of the spatial distribution of four ions in the intracellular and extracellular environment (potassium, organic anions, sodium, and chlorine) and corresponding electrical potential. The main attention is paid to the conservativeness of the numerical scheme required for the correct description of the transition between physiological and pathological equilibria in limited extracellular space conditions which remain poorly investigated both experimentally and theoretically. The created model provides high efficiency and accuracy due to the compactness of the numerical scheme and the choice of the optimal method of coupling flows at the interfaces (cytoplasm-membrane, membrane-extracellular medium) and at the outer boundaries of the simulated space. The conservation of matter in the system is achieved through the implementation of a balance-based approach for the Nernst-Planck-Poisson equations with discontinuous coefficients. The model allows calculating not only equilibrium potentials but also detailed dynamics of ion concentrations and potentials during short-term changes in membrane permeability for different ions. A distinctive feature of the created model is the ability to describe terminal processes like irreversible changes in membrane permeability which leads to significant alteration in ion concentrations both in the cytoplasm and in the extracellular space. The ability to model irreversible and long-lasting processes is a valuable addition to models of this kind. Thus, the proposed approach can be used as a tool for understanding experimental data obtained in the study of spreading depolarizations and negative ultraslow potentials observed during migraines, head injuries and ischemic processes in the brain.

</details>

## Climate, atmosphere and Earth

### [A multidecadal resolution-enhanced Arctic Sea Ice record from Generative AI](https://arxiv.org/abs/2612.04572)
*Are Frode Kvanum, Malte M\"uller, Cyril Palerme et al.* · `physics.ao-ph` · arXiv:2612.04572v1 · relevance 0.09

- **In one sentence**: The paper uses conditional generative machine learning to downscale historical SSM/I passive-microwave brightness temperatures to AMSR-like high resolution, extending a fine-scale Arctic sea-ice record back to 1987 with an ensemble of plausible reconstructions.
- **In plain words**: Satellites have measured Arctic sea ice from space for over forty years, but the older instruments have coarse resolution, so small-scale features are hard to see before 2002. The authors trained a generative machine learning model to turn older satellite readings into sharper images that resemble those from newer sensors. They report that the reconstructions reproduce fine-scale structure seen in modern data and yield a record that reaches back to 1987, with smaller sea-ice extent than existing records.
- **Why it matters**: A consistent, higher-resolution sea-ice record covering more than three decades could matter for climate data records and for studies of ice decline and its ecological effects. The text does not show how these reconstructions will be used in practice, so the wider impact is still unclear.
- **Background needed**: - Passive-microwave satellites detect the natural microwave glow of the surface, which helps distinguish sea ice from open water.
- SSM/I and AMSR are successive satellite sensors; AMSR has finer resolution than the older SSM/I.
- "Brightness temperature" is the measured microwave signal strength, not a literal temperature.
- Downscaling means estimating finer-scale detail from coarser data.
- Conditional generative machine learning produces plausible high-resolution outputs given coarse inputs; an ensemble is a set of such alternative outputs that expresses uncertainty.
- Sea-ice extent is the area covered by ice above a set concentration threshold. · level: research-level

<details><summary>Original abstract</summary>

Passive-microwave satellite observations in the Arctic are the most important data sources for long, continuous sea-ice records, providing more than four decades of uninterrupted Arctic observations. These records provide far-reaching support for Arctic science, including sea-ice decline, ecosystem vulnerability, climate response and human activities. Despite the length of current records, they are limited to coarse spatial resolutions, and our ability to investigate fine-scale variability from passive-microwave observations has only been possible since 2002. Here we use conditional generative machine learning to overcome the resolution limitations of historical satellite observations by reconstructing high-resolution, AMSR-like multi-frequency brightness temperatures from historical SSM/I observations. Our model skillfully reproduces fine-scale spatial structure from modern satellite observations, and represents uncertainty through an ensemble of plausible high-resolution realizations. Our high-resolution reconstruction exhibits smaller sea-ice extent than existing records, which has implications for climate data records. Our new satellite downscaling framework extends modern passive-microwave capabilities back to 1987, establishing a consistent high-resolution satellite record that spans more than three decades and provides spatial scales that were previously inaccessible in historical observations. Through this work, we provide a prospective path to recover previously inaccessible spatial scales from historical satellite records using modern satellite improvements with generative machine learning.

</details>

### [Ocean boundary forecasts enhance hybrid dynamical-AI seasonal prediction](https://arxiv.org/abs/2612.06156)
*Yanbo Nie, Agniv Sengupta, Duncan Watson-Parris et al.* · `physics.ao-ph` · arXiv:2612.06156v1 · relevance 0.08

- **In one sentence**: The paper tests whether driving the hybrid physics-AI atmospheric model NeuralGCM with forecasted sea surface temperature and sea ice anomalies improves seasonal precipitation hindcasts relative to persistence and the SEAS5 dynamical system.
- **In plain words**: Predicting rainfall and other weather patterns a few months ahead is useful for planning around climate risks, but it is hard. This study feeds a hybrid model that mixes physics equations with machine learning a forecast of ocean surface temperature and sea ice, then checks its past-season predictions against a simpler setup and against an established forecast system. The authors report that evolving ocean forcing improves the circulation and rainfall skill compared with simply holding ocean conditions fixed.
- **Why it matters**: It suggests that combining forecast ocean boundaries with a physically grounded AI atmosphere model can match an operational dynamical system on accuracy and do better on uncertainty calibration, with regional gains over the western US in winter and the Tibetan Plateau in summer. The explanations offered (jet variability, background-flow biases, energy conversion) are exploratory, so the mechanisms are not firmly established from the text alone.
- **Background needed**: - Seasonal prediction: forecasts of average conditions months ahead, distinct from day-to-day weather.
- Hindcast: a retrospective forecast run on past years to test skill.
- Sea surface temperature and sea ice anomalies: departures from normal ocean conditions that steer atmospheric patterns over months.
- Persistence: a baseline that assumes current conditions stay unchanged.
- SEAS5: an operational dynamical (physics-based) seasonal forecast system from ECMWF.
- NeuralGCM: a hybrid model combining a physics-based atmospheric core with learned components.
- Skill and calibration: skill is how well forecasts match observations; calibration is whether stated uncertainty matches actual error.
- Jet stream and barotropic energy conversion: large-scale wind band and a process moving energy between the mean flow and eddies. · level: research-level

<details><summary>Original abstract</summary>

Seasonal precipitation prediction is essential for climate-risk preparedness but remains challenging, motivating the exploration of the potential of hybrid dynamical-artificial intelligence (AI) atmospheric models with forecast-evolving boundary conditions. We drive NeuralGCM with forecasted sea surface temperature and sea ice anomalies superimposed on climatology from reanalysis, and evaluate its hindcasts against a simplified forcing configuration with persistence and a dynamical prediction system, SEAS5, that provides the boundary conditions. Evolving forcing improves circulation and precipitation skill relative to persistence. Although performing broadly comparably in accuracy and better in uncertainty calibration, comparisons with SEAS5 vary across regions. NeuralGCM shows locally higher precipitation skill than SEAS5 over the western United States in winter and the Tibetan Plateau region in summer. Exploratory diagnostics associate these gains with jet-related variability, background-flow biases, and barotropic energy conversion. These findings highlight forecast-evolving boundaries and realistic atmospheric circulation responses as complementary key factors for hybrid seasonal prediction.

</details>

## Cosmology

### [Massive neutrinos meet emergent dark energy in light of DESI DR2](https://arxiv.org/abs/2612.04453)
*Yi-Min Zhang, Tian-Nuo Li, Guo-Hong Du et al.* · `astro-ph.CO` · arXiv:2612.04453v1 · relevance 0.19

- **In one sentence**: This paper tests how emergent dark energy models (MEDE and PEDE) change cosmological upper limits on the sum of neutrino masses, using CMB, DESI DR2 BAO and supernova data, and compares them with ΛCDM and w0waCDM.
- **In plain words**: Cosmologists want to know how heavy neutrinos are and what dark energy, the unknown cause of the universe's accelerating expansion, is doing. This paper checks whether the answer to one question depends on the model chosen for the other. Using combined cosmic background, galaxy-distribution and supernova measurements, the authors find that the neutrino mass limit shifts noticeably depending on which dark energy model is assumed.
- **Why it matters**: Neutrino mass limits matter for particle physics and for interpreting large-scale structure, and the paper argues that these limits are not model-independent. The reported neutrino limit for MEDE (0.131 eV versus 0.073 eV in ΛCDM) and the higher Hubble constant found for PEDE show how sensitive the results are; whether these shifts hold up depends on the data sets and analysis choices, which the summary text does not fully establish.
- **Background needed**: - Dark energy: an unknown component driving the universe's accelerating expansion; models describe how its strength changes over time (the "equation of state").
- ΛCDM: the standard baseline cosmological model, with a constant dark energy term.
- w0waCDM: an extension where dark energy's equation of state changes linearly with time.
- Phantom behavior: a dark energy state whose equation of state dips below -1.
- Neutrino mass sum (Σmν): the combined mass of the three neutrino types, inferred indirectly from cosmological data, in electron volts (eV).
- BAO (baryon acoustic oscillations): a fixed-length ruler imprinted in galaxy distributions, used to measure expansion history.
- CMB: the leftover glow from the early universe.
- Hubble constant (H0): the present expansion rate of the universe.
- Sigma-level statements ("statistically favored") compare how well models fit the same data; they do not prove a model is true. · level: research-level

<details><summary>Original abstract</summary>

Recent baryon acoustic oscillation (BAO) measurements from DESI have brought new opportunities and challenges to the study of the nature of dark energy and neutrino masses. In this work, we investigate the impact of emergent dark energy models on cosmological neutrino mass constraints. By combining cosmic microwave background (CMB), DESI DR2 BAO, and supernova data, we find that the metastable emergent dark energy (MEDE) and $w_0w_a$CDM models yield very similar neutrino mass constraints owing to their similar dark energy equation-of-state evolution. For the CMB+DESI+DES-Dovekie data, the MEDE model yields an upper limit of $\sum m_\nu<0.131\,\mathrm{eV}$, relaxing the corresponding limit of $0.073\,\mathrm{eV}$ in $\Lambda$CDM by approximately 79\%. Interestingly, the phenomenologically emergent dark energy (PEDE) model yields $\sum m_\nu=0.142\pm0.047\,\mathrm{eV}$, together with a higher Hubble constant of $H_0=71.01\pm0.41\,\mathrm{km\,s^{-1}\,Mpc^{-1}}$, owing to its persistent phantom behavior. We also find that the MEDE model is statistically favored over the $\Lambda$CDM model and performs comparably to the $w_0w_a$CDM model, whereas the PEDE model provides a substantially worse fit to the observational data. Our study demonstrates that cosmological neutrino mass constraints depend on the evolution of dark energy and highlights the importance of accounting for the consistency of dark energy models with observational data when constraining neutrino masses.

</details>

### [Diagnosing dark energy in the post-DESI era: From effective dynamics to multi-probe consistency tests](https://arxiv.org/abs/2612.04947)
*Xin Zhang* · `astro-ph.CO` · arXiv:2612.04947v1 · relevance 0.15

- **In one sentence**: A review of post-DESI dark-energy research that treats evolving dark energy as an effective description and tests it against interacting dark-energy, modified-gravity, Hubble-tension, S8-tension and neutrino-mass constraints, with multi-probe consistency checks.
- **In plain words**: This review looks at whether the accelerating expansion of the universe is caused by a fixed "cosmological constant" or by something that changes over time. Recent measurements from the DESI survey, combined with cosmic microwave background and supernova data, show a moderate hint of time-varying dark energy. The authors argue this hint is not yet a firm detection, and they outline how several competing explanations and measurement problems could mimic it.
- **Why it matters**: Dark energy makes up most of the universe's energy content, so whether it changes over time would matter a great deal for fundamental physics. The text itself stresses that the current evidence is moderate and may reflect systematics or degeneracies, so its importance depends on how future surveys resolve those questions.
- **Background needed**: - Dark energy: the unknown component driving cosmic acceleration; the simplest model is a cosmological constant (the "LambdaCDM" model).
- Equation of state (w): the ratio of dark energy's pressure to its energy density; a constant w = -1 matches a cosmological constant. "Phantom crossing" means w moves across -1 over time.
- Baryon acoustic oscillations (BAO): a leftover sound-wave pattern in the early universe used as a standard ruler to measure expansion history.
- DESI: a large spectroscopic survey that measures galaxy and quasar positions to map BAO.
- CMB and supernovae: other cosmological datasets that constrain expansion history.
- Hubble tension and S8 tension: disagreements between early-universe and late-universe measurements of the expansion rate and of matter clustering.
- Neutrino mass: a small mass parameter that affects structure growth and is entangled with dark-energy fits.
- Effective description: a simplified model that captures observables without specifying the underlying physics. · level: research-level

<details><summary>Original abstract</summary>

The recent baryon acoustic oscillation (BAO) measurements from the Dark Energy Spectroscopic Instrument (DESI) have sharpened one of the central questions in modern cosmology: whether cosmic acceleration is driven by a true cosmological constant or by new physics in the dark sector, gravity, or the early Universe. Although DESI BAO data alone remain broadly consistent with flat $\Lambda$CDM model, their combination with cosmic microwave background (CMB) and supernova observations shows a moderate preference for an evolving dark-energy equation of state, often associated with effective phantom-crossing behavior. This preference should not be interpreted as a definitive detection of a time-varying dark-energy fluid. Rather, it exposes a broader degeneracy among late-time dynamical dark energy, dark-sector interactions, modified gravity, early-Universe sound-horizon calibration, neutrino-mass inference and residual systematics. In this review, we summarize the post-DESI status of dark-energy research, emphasizing both the significance and the limitations of the present evidence. We discuss dynamical dark energy as an effective description of the expansion history, compare it with interacting dark-energy and modified-gravity interpretations, and examine how the Hubble tension, the $S_8$ tension and cosmological neutrino-mass constraints act as joint consistency tests of the underlying framework. We further highlight the role of future geometry, growth, absolute-distance and baryon-distribution probes, together with reproducible multi-probe likelihoods, in distinguishing physical mechanisms from statistical fluctuations and residual systematics. We argue that the post-DESI era is shifting dark-energy research from parameter fitting toward multi-sector physical diagnosis.

</details>

## Galaxies

### [The vertex deviation of young giants with Gaia DR4: Two types of spiral arm in the Milky Way disc?](https://arxiv.org/abs/2612.06229)
*Natsuki Funakoshi, Daisuke Kawata, Brian Thorsbro et al.* · `astro-ph.GA` · arXiv:2612.06229v1 · relevance 0.15

- **In one sentence**: Using 12,899 young giant stars from Gaia DR4, the paper maps the vertex deviation (velocity-ellipse tilt) across the Milky Way disc with a hierarchical Bayesian forward model and compares it with stellar over-densities and high-mass star-forming regions to test density-wave versus dynamic/transient spiral-arm models.
- **In plain words**: The Milky Way's spiral arms are still debated: are they stable waves of density, or temporary patterns that come and go? The authors used the velocities of about 13,000 young giant stars measured by the Gaia space telescope to map a measure of how the stars' motions are tilted across the galactic disc. They found that the pattern depends on distance from the galactic centre: in the outer disc it does not match the simple wave prediction, while in the inner disc it does.
- **Why it matters**: The result suggests that two different kinds of spiral structure may coexist in our galaxy, depending on radius, which would bear on how spiral arms form and persist. The text does not give further implications, and the conclusion is framed as a suggestion ("appears to", "suggest") rather than settled.
- **Background needed**: - Milky Way disc: the flat, rotating disc of stars that holds our Sun; spiral arms are denser lanes within it.
- Gaia: a European space observatory that measures precise positions and motions of stars; DR4 is a later data release.
- Density-wave theory: a model in which spiral arms are stable, rotating waves of higher density.
- Dynamic/transient arms: an alternative view in which arms are temporary features that form and fade.
- Vertex deviation (l_v): the angle by which the cloud of stellar velocities is tilted in the plane of the disc; its sign flips are a test of arm models.
- Young giants and high-mass star-forming regions: tracers of recent star formation used to map where the arms are.
- Hierarchical Bayesian forward model: a statistical method that fits a model to the data while accounting for measurement uncertainties and grouping.
- Galactocentric radius: distance from the centre of the galaxy. · level: research-level

<details><summary>Original abstract</summary>

The nature of the spiral arms of the Milky Way is still under debate. The vertex deviation, $l_{\mathrm{v}}$, measures the tilt of the velocity ellipse in the radial--azimuthal velocity plane and provides a critical test of spiral-arm models. Classical density-wave theory predicts that $l_{\mathrm{v}}$ changes sign both near arm density maxima and in inter-arm regions. In simulations with dynamic/transient spiral arms, this pattern of sign changes is not always seen, and $l_{\mathrm{v}}$ near arm density maxima can be positive, negative, or close to zero. Using 12,899 young giants with \textit{Gaia} DR4, we map $l_{\mathrm{v}}$ in the Milky Way disc with a hierarchical Bayesian forward model, and compare the map with the over-density of young giants and with the spiral arms traced by high-mass star-forming regions. We find that the relation between $l_{\mathrm{v}}$ and the spiral structure differs with Galactocentric radius. In the outer disc, at $R \gtrsim 10$ kpc, $l_{\mathrm{v}}$ does not show the behaviour expected for density waves: it is positive at the Perseus arm and negative at the Outer arm. This is consistent with dynamic/transient spiral arm picture. In contrast, in the inner disc, at $R \approx 7$-$9.5$ kpc, $l_{\mathrm{v}}$ appears to change sign as expected for density waves. These results suggest that density-wave-like and dynamic-arm-like behaviour coexist in the Milky Way disc depending on radius.

</details>

### [Realistic Lightcurves and Observability of Quasars and Supermassive Black Hole Binaries in LSST](https://arxiv.org/abs/2612.04495)
*Edyn Davies, Maria Charisi, Daniel D'Orazio et al.* · `astro-ph.GA` · arXiv:2612.04495v1 · relevance 0.14

- **In one sentence**: The paper simulates six-band LSST-like lightcurves of quasars hosting supermassive black hole binaries, with periodic signals from accretion modulation, Doppler boosting and self-lensing injected onto DRW/DHO quasar variability, and matched quasar-only control samples, to assess which binaries are detectable.
- **In plain words**: Some pairs of giant black holes orbiting each other at the centres of galaxies may show up as bright quasars whose brightness rises and falls on a regular cycle. This paper builds a large set of computer-simulated light curves of such systems, as they would look to the planned LSST survey, and compares them with simulated quasars that have no pair. The authors report which kinds of binaries would be visible and which signals would be hard to pick out from ordinary quasar flickering.
- **Why it matters**: Finding close black hole pairs would help test how galaxies merge and how black holes grow, and this paper gives a benchmark for searching for them in a large survey. The main caution is that the authors find most simulated signals are weak, with more than half having signal-to-noise below 1, so detection is expected to be difficult; the text does not show whether real LSST data will confirm these expectations.
- **Background needed**: - Supermassive black holes: millions to billions of times the Sun's mass, found at galaxy centres.
- Quasar: a very bright, actively feeding black hole; its brightness flickers randomly over time.
- Binary: two such black holes orbiting each other; a periodic signal would repeat with the orbit.
- Lightcurve: a record of brightness versus time.
- LSST: the Legacy Survey of Space and Time, a large telescope survey that will photograph the sky repeatedly in six colour bands.
- Damped random walk / damped harmonic oscillator: statistical models of quasar flickering.
- Signal-to-noise ratio: how strong a signal is compared with random scatter; below 1 means the signal is weaker than the noise.
- Doppler boosting and self-lensing: brightness changes from motion toward the observer and from one black hole's gravity bending light from the other. · level: research-level

<details><summary>Original abstract</summary>

Supermassive black hole (SMBH) binaries may be detected as quasars with periodic variability in the Legacy Survey of Space and Time (LSST). Binaries can produce a variety of bright periodic signals due to periodic modulations in the accretion rate, relativistic Doppler boosting, and self-lensing. We present a large suite of simulated SMBH binary lightcurves that incorporate these mechanisms for a broad range of physical and observing parameters. The periodic signals are injected on quasar variability, described by the Damped Random Walk (DRW) and the Damped Harmonic Oscillator (DHO) models, and parameters correlated with the quasar/binary properties. We produce six-band lightcurves with LSST-like photometric errors and observing patterns. We also produce a control sample of quasar variability-only lightcurves with similar DRW/DHO properties, mean magnitudes, and observing patterns. We explore which quasar/binary parameters produce observable lightcurves in LSST and conclude that high-mass systems ($M_{tot}\gtrsim10^9M_{\odot}$) can remain observable out to redshift $\sim$5-7, whereas low-mass binaries ($M_{tot}\lesssim10^7M_{\odot}$) are restricted to redshift $\lesssim$0.5. We demonstrate that the $r$ and $i$ bands provide the best lightcurves for periodicity searches. Binaries are more variable than single-SMBH quasars, with lightcurve variance $\sim35-45\%$ higher. However, they produce relatively weak signals with $>50\%$ of simulations showing signal-to-noise ratios $<1$, and may be challenging to detect. Simulations with periodic accretion for high eccentricity, and high mass ratio binaries produce the strongest signals. We provide four datasets of 600,000 lightcurves each (two with binary signals and two with quasar variability only), along with the code that generated them. These lightcurves can serve as a benchmark for quasar variability studies and quasar periodicity searches.

</details>

## Exoplanets and planetary science

### [Refractory solid condensation detected in an embedded protoplanetary disk](https://arxiv.org/abs/2612.04543)
*Melissa K. McClure, Merel van't Hoff, Logan Francis et al.* · `astro-ph.EP` · arXiv:2612.04543v1 · relevance 0.15

- **In one sentence**: JWST infrared and ALMA millimeter observations of the young protostar HOPS-315 report warm SiO gas and crystalline silicate minerals in the inner disk within about 2.2 au, interpreted as refractory solid recondensation comparable in timing to the early Solar System.
- **In plain words**: Planets are thought to start forming when the first hard, high-temperature minerals condense out of hot gas around a young star. This paper reports seeing that early stage around a very young star called HOPS-315, using two telescopes that observe infrared and millimeter light. The authors found warm silicon monoxide gas and crystal-structured mineral dust close to the star, and they argue this is the start of mineral condensation.
- **Why it matters**: If the interpretation holds, it offers a direct look at the moment rocky building material first forms in a forming planetary system, which the text links to the early Solar System. The text itself is a summary, so the strength of the link to Solar System timing rests on the authors' condensation and disk models, which I could not check here.
- **Background needed**: - Protostar: a very young star still gathering material from a surrounding disk of gas and dust.
- Protoplanetary disk: the rotating disk of gas and dust around a young star, where planets form.
- Refractory solids: minerals that stay solid at very high temperatures, such as silicates, the rock-like building blocks.
- Condensation: a gas cooling enough to turn directly into solid grains.
- Silicon monoxide (SiO): a simple gas molecule that can signal hot, rock-forming conditions.
- Silicate minerals: crystal-structured rock grains, detected here by their infrared signature.
- au (astronomical unit): the Earth-Sun distance; 2.2 au is about twice that.
- JWST and ALMA: NASA/ESA's infrared space telescope and a millimeter radio array in Chile. · level: research-level

<details><summary>Original abstract</summary>

Terrestrial planets and small bodies in our Solar System are theorized to have assembled from interstellar solids mixed with rocky solids that precipitated from a hot, cooling gas (McDonough et al. 1995, Lodders 2003). The first high-temperature minerals to re-condense from this gaseous reservoir start the clock on planet formation (Connelly et al. 2012, Lichtenberg et al. 2023). However, the production mechanism of this initial hot gas and its importance to planet formation in other systems are unclear. We report here the astronomical detection of this t=0 moment, capturing the building blocks of a new planetary system beginning its assembly. The young protostar HOPS-315 is observed at infrared and millimeter wavelengths with the James Webb Space Telescope (JWST) and the Atacama Large Millimeter Array (ALMA), revealing a reservoir of warm silicon monoxide gas and crystalline silicate minerals low in the atmosphere of a disk within 2.2 au of the star, physically isolated from the millimeter SiO jet. Comparison with condensation models with rapid grain growth and disk structure models suggests the formation of refractory solids analogous to those in our Solar System. Our results indicate that the environment in the inner disk region is influenced by sublimation of interstellar solids and subsequent refractory solid re-condensation from this gas reservoir on timescales comparable to refractory condensation in our own Solar System.

</details>

### [Inferring the Size of Directly-Imaged Exoplanets Using Solar System Phase Curves](https://arxiv.org/abs/2612.04525)
*Gabrielle Suissa, Tyler D. Robinson, Eric Agol et al.* · `astro-ph.EP` · arXiv:2612.04525v1 · relevance 0.09

- **In one sentence**: The paper builds a statistical prior from phase-dependent reflectance of solar system planets and Titan to reduce the radius-albedo degeneracy when inferring the size of directly imaged exoplanets in reflected light.
- **In plain words**: Telescopes that photograph distant planets can see how bright they are, but not how big they are, because a small bright planet and a large dark planet can look identical. This paper uses measurements of how bright the solar system's planets and Titan appear at different viewing angles to set realistic expectations for what an exoplanet's reflectivity could be. The authors then use these expectations to estimate exoplanet sizes, and report that the estimates are typically within 10% to 40% of the true values in their simulated tests.
- **Why it matters**: Knowing an exoplanet's size is basic to understanding its composition and nature, and this size-brightness ambiguity is a known obstacle for direct imaging. The approach is a complementary way to constrain size, and the authors suggest it could be built into existing reflected-light retrieval tools. Its practical value depends on how well the solar system data represent exoplanets in general, which the text does not fully address.
- **Background needed**: - Direct imaging: photographing a planet separately from its bright host star, usually by blocking the star's light.
- Reflected light: sunlight (here, starlight) bounced off a planet's atmosphere or surface; brightness depends on size and reflectivity.
- Albedo (reflectivity): the fraction of incoming light a body reflects.
- Radius-albedo degeneracy: the problem that a planet's brightness alone cannot separate its size from its reflectivity.
- Phase curve: how a planet's brightness changes with its viewing angle as it orbits, like the Moon's phases.
- Prior: a probability distribution of plausible values set before looking at new data; a log-normal distribution is a skewed distribution often used for quantities that are always positive.
- Retrieval: inferring unknown physical properties from observed data. · level: research-level

<details><summary>Original abstract</summary>

Inferring an exoplanet's size from direct imaging observations in reflected light can be challenging due to a degeneracy between planetary radius and reflectivity -- small, reflective worlds can appear equally as bright as large, absorptive worlds. However, a retrieved radius need not be fully degenerate with reflectivity due to the physical bounds on, and prior measurements of, planetary reflectance. We explore using a curated dataset of the phase-dependent reflectance of all solar system planets as well as Titan to create a true statistical prior that can be applied when inferring a planetary size from phase-dependent brightness measurements. As a simple test case, we use a median solar system phase curve to show how well the radius of solar system bodies could be inferred from a brightness measurement at a known planet-star separation. As a more robust experiment, we fit the phase-dependent solar system data with a log-normal distribution to generate a statistical prior and, then, use this prior to explore radius inferences for modeled Jupiter- and Neptune-like exoplanets in scenarios where the brightness and orbit measurements are realistically uncertain. We find that the inferred radii are typically 10%-40% within the true value. Furthermore, these experiments show that confidence intervals on the inferred radius are dominated by the solar system prior even when the flux ratio and orbital distance measurements have large (20%) uncertainty. Our solar system phase curve prior could be adopted into reflected light retrieval tools and provides a complementary solution to the challenging "radius-albedo degeneracy."

</details>

## High-energy astrophysics

### [QCD Magnetars as the Engines of Fast Radio Bursts: A Confrontation with CHIME and FAST Data](https://arxiv.org/abs/2612.04749)
*Rachid Ouyed (Department of Physics, Astronomy, University of Calgary et al.* · `astro-ph.HE` · arXiv:2612.04749v1 · relevance 0.19

- **In one sentence**: A proposal that the most active repeating fast radio bursts come from "QCD magnetars" (hybrid neutron stars whose cores convert to quark matter and release magnetic bubbles), tested against CHIME/FRB Catalog 2 energies and widths and FAST data on FRB 20240114A.
- **In plain words**: Fast radio bursts are millisecond flashes of radio waves from distant space, and some sources repeat. This paper proposes that the most active repeaters are old neutron stars whose cores have turned into quark matter, which releases magnetic "bubbles" that produce the flashes. The authors report that a model with five parameters reproduces the energies and widths of CHIME catalog bursts and the durations of many FAST bursts, within stated tolerances.
- **Why it matters**: It offers a single explanation for three puzzling traits of active repeaters: no detectable spin period, energies rarely above about 10^42 erg, and locations far from star formation. Whether it is right depends on the fits and predictions being tested against new data, and the text alone does not show how well alternative models fare.
- **Background needed**: - Fast radio bursts (FRBs): brief, bright radio flashes from outside our galaxy; some repeat.
- Neutron star: the dense remnant of a massive star that has exploded; roughly city-sized and extremely magnetic.
- Magnetar: a neutron star with an unusually strong magnetic field, around 10^14 to 10^15 gauss in standard models; this paper proposes about 10^17 G in the core.
- Quark matter / hybrid star: a neutron star whose core is converted to deconstructed quarks, a denser state of matter.
- Spin period: how long the star takes to rotate once; periodic arrival times would reveal it.
- Erg: a unit of energy; 10^42 erg is far more than the Sun emits in a second.
- Fluence: total energy received per unit area from a burst.
- CHIME/FRB and FAST: radio telescopes (Canada and China) that detect and monitor these bursts.
- Polar cap: the region around a magnetic pole of a spinning star where emission is launched. · level: research-level

<details><summary>Original abstract</summary>

The most active repeating fast radio bursts (FRBs) show no spin period, burst energies rarely exceed 10^42 erg, and some sources lie far from star formation. We trace all three to a QCD magnetar: the hybrid star left when a massive neutron star's core converts to quark matter, up to tens of millions of years after birth. Classical magnetars get their field when the neutron star forms, in a supernova or a merger; here an isolated neutron star gains one long after its birth, when its core converts to a ferromagnetic quark phase. That core has a ~10^17 G field and holds ~10^49 erg, shed as magnetic bubbles. These surface in the polar cap with radii near 15 cm, and a group ringing together yields the FRB. Bubble size sets the frequency and bubble number the energy, so energies have a ceiling, a few times 10^41 erg near 1 GHz, at all durations. In some stars internal dissipation aligns magnetic and spin axes, and an observer on that axis sees bursts at every rotational phase, with no spin period in arrival times or, mostly, position angles. With five parameters the model reproduces the energies and brightest fluences of CHIME/FRB Catalog 2, and its median width within 30%. If the bubbles that surface together ring in step, like an antenna array, distances match, 5.6% of sources repeat (2.3% observed), and durations fit 11,553 FAST bursts of FRB 20240114A within a factor of three. A discharge cycle of the core surface can give FRB 20180916B's windows. Once the crust seals the polar cap, the star is an X-ray-bright magnetar like SGR 1935+2154 (FRB 200428). We predict bursts without bright X-rays, spin periods of 0.4-2 s in ordinary repeaters, and windows that open first at high frequency.

</details>

### [On the Position of Radio Pulsars with High-Energy Emission in the $\dot{P}$--$P$ Diagram and Their Evolution](https://arxiv.org/abs/2612.05387)
*I. F. Malov, M. A. Timirkeeva* · `astro-ph.HE` · arXiv:2612.05387v1 · relevance 0.18

- **In one sentence**: Analysis of where radio pulsars with detected high-energy (gamma-ray) emission sit on the period–period-derivative diagram relative to the gamma-ray death line, and whether magnetic-dipole spin-down or additional ohmic losses are needed to explain their slowdown.
- **In plain words**: Pulsars are rapidly spinning dead stars that sweep beams of radio waves and sometimes high-energy radiation across space. This paper checks where a set of these pulsars, which also emit high-energy light, fall on a standard chart that plots how fast each one spins against how quickly it is slowing down. Most lie where simple models predict, except seven that behave oddly; the authors argue that the slowdown of very fast and very slow pulsars needs an extra energy-loss term from electric currents in the star's magnetic environment.
- **Why it matters**: The chart is a basic tool for estimating a pulsar's age and magnetic field, so whether simple models hold across pulsar classes affects how those estimates are trusted. The claim that extra ohmic losses are needed for millisecond and long-period pulsars is a proposal from this text; the text does not show how strongly the data constrain it.
- **Background needed**: - Pulsar: a rapidly rotating neutron star left after a supernova, emitting beams of radiation.
- Spin period P and its rate of change (period derivative, P-dot): together they indicate a pulsar's magnetic field strength and age.
- P-dot–P diagram: a log-scale chart of pulsars; their positions reveal evolutionary tracks.
- Death line: a boundary on the chart below which a pulsar is assumed too weak to produce detectable high-energy emission.
- Magnetic dipole radiation model: the standard assumption that spin-down comes from radiation of a magnetic dipole.
- Ohmic losses: energy dissipated by electric currents flowing through the star's magnetosphere, analogous to resistive heating in a wire.
- Millisecond pulsars: very fast-spinning, old pulsars; long-period pulsars spin slowly. · level: research-level

<details><summary>Original abstract</summary>

The positions of radio pulsars with detected high-energy emission in the $\dot{P}$--$P$ diagram have been analyzed. With the exception of seven objects exhibiting presumably anomalous evolutionary behavior, all pulsars in the sample lie above the death line calculated for gamma-ray pulsars. It is shown that the rotational spin-down of pulsars with periods $30\,\mathrm{ms} < P < 100\,\mathrm{ms}$ can be described within the conventional magnetic dipole radiation model. To explain the spin-down of millisecond and long-period pulsars, ohmic losses associated with electromagnetic fields and currents in the neutron star magnetosphere must be taken into account.

</details>

## Stars and the Sun

### [The most metal-poor star cluster stream of the Sagittarius dwarf galaxy near the Sun](https://arxiv.org/abs/2612.06268)
*Akshara Viswanathan, Madeleine McKenzie* · `astro-ph.GA` · arXiv:2612.06268v1 · relevance 0.20

- **In one sentence**: High-resolution Magellan/MIKE spectroscopy of 12 candidate members, combined with Gaia DR3 astrometry, confirms Vaigai (Stream #17) as a nearby, very metal-poor, old stellar stream whose orbit and abundances match the Sagittarius dwarf galaxy, and argues it comes from a disrupted low-mass star cluster.
- **In plain words**: Stars sometimes get pulled apart from a small group they once belonged to and spread out into a long thin trail, called a stream. This paper studies one such trail, Vaigai, that lies about 1.5 kiloparsecs (roughly 5,000 light-years) from the Sun. The authors measured the chemistry and motion of 12 of its likely member stars and traced its path backward, finding it appears to have been stripped from a small star cluster that was itself part of the Sagittarius dwarf galaxy.
- **Why it matters**: The stream is described as the closest known coherent stellar stream and the most metal-poor star cluster yet linked to Sagittarius, which suggests very metal-poor clusters may be broken up more readily than others. This is a claim from one small sample of stars and model comparisons, so it should be treated as a suggestion to test with more data rather than settled.
- **Background needed**: - Globular/star cluster: a dense group of stars born together; a "stream" is the trail left when a cluster or galaxy is torn apart by gravity.
- Metallicity [Fe/H]: astronomers' measure of how much iron (any element heavier than hhelium) a star has relative to the Sun; -2.73 means about 1/500 of the Sun's iron. Very metal-poor stars are among the oldest.
- Gaia DR3: a European space telescope catalogue giving precise positions, motions and brightnesses of stars.
- Magellan/MIKE: a high-resolution spectrograph on a ground telescope that splits starlight into detailed colour bands to read off chemistry and velocity.
- Sagittarius (Sgr) dwarf galaxy: a small galaxy being absorbed by the Milky Way, with its own star clusters and streams.
- Pericentre: the closest point of an orbit to the galaxy's centre.
- N-body model: a computer simulation of many gravitating particles used to test how a stream could have formed.
- Na-Al variations: chemical differences between stars in a cluster often seen in large, old clusters; their absence is noted here.
- Dark matter-free: the progenitor is inferred to have had little or no dark matter. · level: research-level

<details><summary>Original abstract</summary>

Context: Stellar streams from dissolved star clusters retain the chemistry and orbits of their progenitors and the galaxies that once hosted them. Aim: We confirm and characterise Vaigai (Stream #17), a nearby stream candidate identified by STREAMFINDER in Gaia DR3, and establish the nature and origin of its progenitor. Methods: We combine high-resolution Magellan/MIKE spectroscopy of 12 candidate members with Gaia DR3 astrometry and photometry. We use the 6D positions and velocities to derive the mean orbit of the stream, and the high-resolution spectra to derive the chemical abundances of the member stream stars. Results: At 1.5 kpc, Vaigai is the closest known coherent stellar stream. It is very metal-poor ($\langle\mathrm{[Fe/H]}\rangle = -2.73^{+0.06}_{-0.05}$) with no resolved metallicity spread ($\sigma_{\rm [Fe/H]} \sim 0.10$ dex), old ($12.9\pm1.1$ Gyr) and dynamically cold ($\sigma_{\rm los} = 3.9^{+0.9}_{-0.7}$ km s$^{-1}$). These properties point to a low-mass, dark-matter-free star cluster progenitor, although we detect no Na-Al variations. The stream's mean orbit, orbital pole, energy and angular momentum match those of the Sagittarius (Sgr) dwarf galaxy, and its abundances match those of very metal-poor Sgr stream stars. N-body models of Sgr place its origin in the outskirts of Sgr, stripped during one of its earliest pericentric passages. Conclusions: Vaigai is a disrupted satellite of a satellite: the most metal-poor star cluster yet associated with Sgr, $\sim$0.5 dex below any of its surviving globular clusters. It is also the first spectroscopically confirmed stream from a disrupted Sgr star cluster. It suggests that the most metal-poor clusters may be disrupted preferentially.

</details>

### [Gaia DR4: Astrometric Binary Processing](https://arxiv.org/abs/2612.04623)
*F. Arenou, P. Panuzzo, N. Leclerc et al.* · `astro-ph.SR` · arXiv:2612.04623v1 · relevance 0.17

- **In one sentence**: Describes the Gaia DR4 processing pipeline and catalogue for identifying unresolved astrometric binary and multiple star systems from epoch astrometry, including orbital, candidate, and acceleration/jerk solutions.
- **In plain words**: Stars often come in pairs or groups that look like single points of light, and their slight wobble across the sky reveals a hidden companion. This paper describes how the Gaia space telescope's fourth data release was processed to find these hidden companions and estimate their orbits across about two billion sources. The authors report more than 3.6 million orbital solutions, 0.5 million candidate solutions needing further checks, and 3.3 million acceleration or jerk solutions.
- **Why it matters**: A large, complete catalogue of hidden companions could support statistical studies of how binary stars form and evolve, and could help find faint substellar objects and a few dozen candidate black holes or neutron stars. The text presents these as expected outcomes, so their actual yield would need to be checked against the released data.
- **Background needed**: - Astrometry: precise measurement of star positions and their changes over time.
- Gaia: an European space observatory mapping the Milky Way's stars with very high precision.
- Single-star model: the standard assumption that a star moves in a straight line across the sky, apart from parallax (apparent yearly shift) and proper motion (steady drift).
- Astrometric binary: a star whose motion deviates from that model because an unseen companion tugs on it.
- Orbital solution: a fitted description of the orbit of such a pair.
- Acceleration or jerk solution: a fit that allows for changing or curving motion when a full orbit cannot be determined.
- Epoch astrometry: repeated position measurements taken at different times.
- Substellar companion: an object too small to sustain hydrogen fusion, such as a brown dwarf or planet-mass object. · level: research-level

<details><summary>Original abstract</summary>

The Gaia Data Release 4 (DR4) provides high-quality astrometric solutions for approximately two billion sources. However, a significant fraction of these objects are unresolved binary or multiple star systems whose motion deviates from a standard single-star model. Using the epoch astrometric data, we aim to systematically identify the unresolved non-single star candidates and determine their parameters, using the most appropriate binary star models. We present the selection of input data, the theoretical models for photometrically constant or variable (VIM) sources, the processing pipeline, the filtering adopted to eliminate outliers and the validation of the catalogue. The input data were selected to try to achieve sample completeness, in order to allow for unbiased statistical analyses of the physical properties of unresolved binary systems. Our processing strongly increases the number of astrometric binary stars compared to Gaia DR3, providing more than 3.6 million orbital solutions. In addition, there are 0.5 million orbital candidate solutions requiring further analysis, and 3.3 million acceleration or jerk solutions. For luminous companions, this catalogue will significantly improve our understanding of unresolved binaries by refining binary orbital properties and physical parameter distributions, placing tighter constraints on binary formation and evolution. Regarding dark companions, this dataset will enable the detection of a few thousand substellar companions and a few dozen candidate black holes or neutron stars.

</details>

## Chemical physics

### [Spin-orbit state interaction within spin-adapted time-dependent density functional theory including spin-conserving and spin-flip excitations](https://arxiv.org/abs/2612.05313)
*Bohan Zhang, Hewang Zhao, Longfei Chang et al.* · `physics.chem-ph` · arXiv:2612.05313v1 · relevance 0.17

- **In one sentence**: The paper extends spin-adapted open-shell time-dependent density functional theory (TDDFT) with spin-orbit state interaction by adding spin-flip-down states from XSF-TDA, so that spin-orbit mixing is treated across all three spin sectors within the Tamm-Dancoff approximation.
- **In plain words**: Computer calculations of how molecules absorb light often miss the effect of spin, the tiny magnetic property of electrons, which matters most for heavy atoms. This paper describes a way to include that effect for excited states of molecules, building on an earlier method that handled two of the three spin cases. The authors report tests on heavy-element energy splittings, molecular spin-orbit coupling constants, and an early application to nitrogen-vacancy clusters, and say some coupling values improve on the standard approximation for selected diradicals and carbonyl compounds.
- **Why it matters**: Spin-orbit coupling controls how molecules switch between spin states, which underlies phosphorescence and photochemistry, and the text suggests the method may help with spin defects used in quantum information. The text itself is limited to benchmarks and one exploratory application, so its wider usefulness is not yet shown.
- **Background needed**: - Time-dependent density functional theory (TDDFT): a standard computational method for calculating electronic excited states, meaning how molecules behave after absorbing light.
- Spin: electrons carry an intrinsic angular momentum; molecules with unpaired electrons are "open-shell" and have spin states (singlet, triplet, and so on).
- Spin-orbit coupling: the interaction between an electron's spin and its orbital motion; it is stronger in heavy atoms and lets spin states mix, so forbidden transitions become possible.
- Spin-flip excitations: excitations in which the electron spin is reversed, which are needed to describe some open-shell molecules.
- Tamm-Dancoff approximation (TDA): a simplification of the full TDDFT equations that is cheaper to compute and often used in practice.
- Nitrogen-vacancy centers: atomic-scale defects in diamond, studied as spin-based qubits (quantum bits) for quantum information. · level: research-level

<details><summary>Original abstract</summary>

We present a spin-orbit state-interaction approach within spin-adapted open-shell time-dependent density functional theory. Building on our earlier treatment of spin-conserving and spin-flip-up excitations, we extend the framework to include spin-flip-down states obtained from XSF-TDA. Within the Tamm-Dancoff approximation, these low-spin states are combined with X-TDA states from a common high-spin reference, enabling spin-orbit mixing across all three spin sectors. The approach is assessed through excitation energies and fine-structure splittings of heavy-element systems, molecular spin-orbit coupling constants, and an exploratory application to nitrogen-vacancy clusters. The benchmarks demonstrate its applicability to both spin-orbit-coupled spectra and interstate couplings, with improved coupling constants for selected diradicals and carbonyl compounds relative to conventional TDA. The combined X-TDA/XSF-TDA framework thus offers opportunities for studying molecular photophysics and spin defects in quantum information science.

</details>

### [Electrostatic correlations in electrolytes: Models and approximations](https://arxiv.org/abs/2612.05124)
*David Fertig* · `physics.chem-ph` · arXiv:2612.05124v1 · relevance 0.14

- **In one sentence**: A perspective that separates the several meanings of "electrostatic correlations" in electrolyte theory (Coulomb interactions, ion-ion statistical correlations, and effects omitted by mean-field Poisson-Boltzmann theory) and examines how they appear across Debye-Hückel theory, field theory, modified Poisson-Boltzmann models, density functional theory, and simulations.
- **In plain words**: Salts dissolved in water form ionic liquids whose charges pull on and arrange one another, and theorists use the phrase "electrostatic correlations" for this in several different senses. This perspective sorts out those senses and reviews how common models (from the classic Debye-Hückel theory to computer simulations) capture them. Its main point is that matching measured ion density profiles is not enough to tell which of these effects a model actually includes.
- **Why it matters**: Electrolytes matter for batteries, electrochemistry, colloids and biology, so getting the underlying theory right affects how these systems are modeled. The text argues that some tests beyond density profiles, such as exact screening constraints and mechanical consistency conditions, are needed to judge a model; the broader impact is not established in the text.
- **Background needed**: - Electrolyte: a liquid containing mobile positive and negative ions.
- Mean-field theory: approximates each ion as feeling only an averaged charge cloud, ignoring how specific ions are arranged around one another.
- Poisson-Boltzmann theory: a standard mean-field model of how ions distribute near a charged surface.
- Debye screening: the way ion clouds shield a charge, so its pull fades over a characteristic length.
- Correlation (in this context): how the position of one ion affects where others are likely to be, beyond the average.
- Excess chemical potential: the extra free energy cost of putting an ion into the liquid compared with an ideal reference, which is the quantity the text says is fixed for a given model and state but split differently depending on the chosen reference.
- Distribution functions and density functional theory: standard statistical-mechanics tools for describing ion arrangements and their energies. · level: research-level

<details><summary>Original abstract</summary>

Electrostatic correlations influence the structure, thermodynamics, and response of electrolytes and charged interfaces, yet the term is used for distinct concepts: Coulomb interactions themselves, statistical correlations between ions, and contributions that mean-field Poisson--Boltzmann theory omits. In this perspective, I discuss how these meanings appear in Debye--Huckel theory, statistical field theory, extensions of Poisson--Boltzmann theory, density functional theory, and particle simulations. Debye--Huckel theory illustrates the distinction between linearized mean-field screening and the leading correlation contribution to bulk thermodynamics, while modified mean-field models demonstrate that oscillatory screening can be predicted using a wide variety of approaches, so agreement with density profiles alone does not identify which correlations a model captures. I also discuss the electrochemical potential and its decomposition as well as the connection of the excess chemical potential to the structure of the electrolyte. I distinguish modifications of the physical model from the statistical approximation used to solve it, using the equilibrium hierarchy of distribution functions, and show that for a specified model, state, and ideal reference, the intrinsic excess chemical potential is fixed, while its decomposition depends on the chosen reference. Exact screening constraints and mechanical consistency conditions provide further tests beyond density profiles.

</details>

## Materials science

### [Point Defects in L10 FePt: Impact on Structure, Magnetic Moment and Magnetic Anisotropy](https://arxiv.org/abs/2612.05818)
*Olle Heinonen, Intuon Chatratin, Sabrine Hachmioune et al.* · `cond-mat.mtrl-sci` · arXiv:2612.05818v1 · relevance 0.16

- **In one sentence**: First-principles density functional theory study of how dilute interstitial B, C, N, and O defects in L1₀ FePt alter local structure, Fe magnetic moments, and magnetocrystalline anisotropy energy (MAE).
- **In plain words**: This paper looks at tiny flaws in a magnetic alloy called FePt, made of iron and platinum atoms. The authors used computer simulations of quantum-level physics to check how small amounts of extra light atoms (boron, carbon, nitrogen, or oxygen) squeezed between the regular atoms change the alloy's magnetism. They report that these impurities can noticeably change how strongly the material prefers to point its magnetism in one direction.
- **Why it matters**: The direction-preferring strength (anisotropy) is tied to how well recording media keep stored bits stable against heat, so even small impurity levels may matter for such devices. The text only covers simulations in the dilute limit, so how far these results carry over to real, manufactured materials is not established here.
- **Background needed**: - L1₀ FePt: an ordered iron-platinum alloy with a layered crystal arrangement that has strong magnetic anisotropy.
- Magnetic anisotropy energy (MAE): the energy cost of turning a material's magnetization away from its easy direction; higher values help stored magnetic information resist heat-driven flipping.
- Granular recording medium: a thin film of tiny magnetic grains used to store data in hard drives.
- Point defect / interstitial: a single atom out of place, sitting in a gap between the regular lattice atoms.
- Density functional theory (DFT): a quantum-mechanical computer method for predicting material properties from first principles.
- Spin-orbit coupling: an interaction linking electron spin to its orbital motion, which underlies anisotropy.
- "Dilute limit": the case where defects are rare enough that they do not interact with each other. · level: research-level

<details><summary>Original abstract</summary>

We use first-principles density functional theory calculations to study the effect of defects on structure and magnetic moments and magnetic anisotropy energy (MAE) in L1$_0$ FePt in the dilute limit. We find that interstitial B, C, N, and O defects have large effects on the MAE that stem from rather long-range spin density perturbations about the defect. Spin-orbit coupling also introduces a slight canting in Fe moments in the second shell about the interstitial defect. Our results affirm that small densities of interstitial defects in technological applications of L1$_0$ FePt, such as granular recording medium in magnetic recording, can have large effects on the magnetocrystalline anisotropy energy that is crucial to thermal stability of the recorded information.

</details>

### [Fabrication of NbTiN Thin Films by DC Magnetron Sputtering: Influence of Deposition Pressure on Microstructure, Defects, and Superconductivity](https://arxiv.org/abs/2612.05270)
*Bharath Reddy Lakki Reddy Venkata, Aleksandr Zubtsovskii, Sebastian Klug et al.* · `cond-mat.supr-con` · arXiv:2612.05270v1 · relevance 0.13

- **In one sentence**: Reactive DC magnetron sputtering of NbTiN films at varied argon/nitrogen deposition pressures shows that higher pressure shifts texture from (200) to (111), increases positron-probed vacancy-type defects, and lowers the superconducting transition temperature Tc.
- **In plain words**: This paper looks at how the pressure inside the chamber used to coat thin films of a superconducting alloy (niobium titanium nitride) affects the tiny defects in the film and how well it superconducts. The researchers grew films at several pressures, kept everything else the same, and used positron-based measurements to look at the empty spaces (vacancies) in the material. They found that higher pressure made the film's structure more columnar, shifted its crystal orientation, increased the defect signal, and lowered the temperature at which the film becomes superconducting.
- **Why it matters**: Thin superconducting films like NbTiN are used in electronics and quantum devices, so knowing how deposition conditions set their defects and performance is practically useful. The text reports a link between a defect measure and Tc and says this correlation holds across different sputtering processes, but the summary gives no device-level testing, so its wider significance is still to be shown.
- **Background needed**: - NbTiN is a superconducting material: it carries electric current with zero resistance below a critical temperature (Tc).
- DC magnetron sputtering: a coating method in which atoms knocked off a metal target by plasma settle onto a surface to form a thin film; deposition pressure is the gas pressure during this process.
- Thin-film texture/orientation: the preferred direction in which the tiny crystal grains line up (here (200) or (111)).
- Columnar structure: grains grown as tall columns, as opposed to a compact, densely packed film.
- Positron annihilation lifetime spectroscopy (PALS) and Doppler broadening spectroscopy (DBS): methods that fire positrons (antimatter electrons) into a material; how long they live or how their annihilation signal spreads reveals empty atomic-scale spaces (vacancy-type defects).
- S-parameter: a number from Doppler broadening that rises with more vacancy-type defects.
- Inverse relationship: as defects increase, Tc decreases. · level: research-level

<details><summary>Original abstract</summary>

NbTiN thin films were deposited by reactive direct current magnetron sputtering (DCMS) at different deposition pressures while keeping the other process parameters constant. Increasing the deposition pressure changed the film morphology from compact, closely packed columns to a more pronounced columnar structure and caused a texture transition from a dominant (200) to (111) orientation. Positron annihilation lifetime spectroscopy (PALS) and Doppler broadening spectroscopy (DBS) revealed that both the average positron lifetime ({\tau}av) and S-parameter increase with deposition pressure, indicating the formation of larger or possibly more concentrated vacancy-type defects, which may include defects associated with grain boundaries and their intersections. This defect evolution correlates with a decrease in the superconducting transition temperature (Tc), confirming an inverse relationship between vacancy-type defects and superconducting performance in DCMS-grown NbTiN films. These results show that the correlation between defects ({\tau}av) and Tc is reproducible across different sputtering processes and highlight the importance of defect control for superconducting and quantum-device applications.

</details>

## Soft matter and polymers

### [Competing Chirality and Alignment Generate Active Turbulence](https://arxiv.org/abs/2612.06001)
*Divya Kushwaha, Biswajit Maji, Rahul Pandit et al.* · `cond-mat.stat-mech` · arXiv:2612.06001v1 · relevance 0.11

- **In one sentence**: A simulated binary mixture of oppositely spinning polar active particles, where polar alignment competes with intrinsic chirality, shows a route to active turbulence without solvent-mediated momentum transport.
- **In plain words**: The paper studies swarms of self-propelled particles that each tend to spin in a set direction, mixed with particles spinning the opposite way. The authors report that, when alignment and spinning compete, the mixture forms moving flocks, separates into layers of opposite spin, and develops swirling vortices that keep rearranging into a chaotic, many-scale pattern, even though the motion happens at low Reynolds number (where inertia is negligible).
- **Why it matters**: It suggests that turbulent-looking flow can arise in active matter where momentum is lost to a surrounding surface rather than carried by a fluid, which broadens the known ways active turbulence can occur. The text does not show how directly this applies to real living or synthetic systems, so that link remains unclear.
- **Background needed**: - Active matter: systems whose units consume energy to move on their own, such as bacteria, cell colonies, or self-propelled colloids.
- Polar particles: particles with a front and back, so they have a preferred direction of motion.
- Polar alignment: a tendency of neighbors to point the same way, which produces flocking.
- Chirality: a built-in handedness, here an intrinsic spinning tendency that makes particles rotate in one direction.
- Active turbulence: chaotic, swirling motion at many sizes driven by self-propelled units, not by inertia.
- Low Reynolds number: a regime where viscous friction dominates and fluid inertia is negligible.
- Momentum dissipated to a substrate: momentum is lost to the surface beneath the particles, not transferred through a surrounding fluid. · level: research-level

<details><summary>Original abstract</summary>

Active turbulence describes chaotic, multiscale flows generated by self-driven constituents despite negligible inertia. Its known realizations typically rely on hydrodynamic interactions, active stresses, or momentum-conserving fluids. Whether comparable turbulent dynamics can emerge in active matter, where momentum is dissipated to a substrate, remains unclear. We show that a binary mixture of oppositely rotating polar active particles provides a minimal model that displays a route to active turbulence without solvent-mediated momentum transport. The competition between polar alignment and intrinsic chirality produces a hierarchy of collective processes: coherent flocking generates density inhomogeneities, dynamic segregation creates interfaces between oppositely rotating populations, and interfacial shear nucleates vortices that continually interact and reorganize into a multiscale turbulent state. Distinct dynamical regimes ranging from coherent flocking through strong and weak turbulence to a weakly segregated homogeneous state arise from the competition between self-propulsion and chirality. Despite its persistent multiscale vortical motion, the turbulent state occurs at low Reynolds numbers, demonstrating a route to turbulence that is fundamentally different from inertial or hydrodynamic instabilities. Our results establish that chiral-active mixtures provide a simple setting in which polar order, density transport, and intrinsic rotation combine to generate active turbulence through dynamically evolving structures.

</details>

### [Coherent structures of purely elastic turbulence in pipe flow](https://arxiv.org/abs/2612.05864)
*Keaton J. Burns, Jeffrey S. Oishi, Calum S. Skene et al.* · `physics.flu-dyn` · arXiv:2612.05864v1 · relevance 0.09

- **In one sentence**: Numerical study (linear stability analysis and large-scale direct simulations of a model polymer solution) reporting axisymmetric nonlinear traveling waves, called "narwhals," as coherent structures in viscoelastic pipe flow at vanishingly small Reynolds number.
- **In plain words**: Fluids mixed with long-chain polymers can become chaotic even when they move so slowly that ordinary inertia plays no role. This paper asks whether that chaos has order hidden inside it. Using computer simulations of a model polymer solution flowing through a pipe, the authors report that the flow organizes into stable, wave-like patterns they call "narwhals."
- **Why it matters**: The authors suggest these patterns should be visible in pipe experiments with dilute polymer solutions, and they hypothesize that the chaotic flow is built from many such structures interacting. Whether this holds in real experiments is not established by the text alone, since the evidence comes from simulations and a model fluid.
- **Background needed**: - Reynolds number: a ratio comparing inertia to viscous friction; near zero means inertia is negligible.
- Viscoelastic fluid: a fluid that stores and releases stress like a spring as well as flowing like a liquid, typical of polymer solutions.
- Purely elastic turbulence: chaotic flow driven by the fluid's elasticity rather than by inertia.
- Linear stability analysis: testing whether tiny disturbances grow over time.
- Traveling wave / coherent structure: a stable, organized flow pattern that moves steadily along the pipe and keeps its shape.
- Axisymmetric: the pattern is the same at every angle around the pipe axis.
- Shear thinning: the fluid becomes less viscous when sheared harder.
- Direct numerical simulation: solving the governing equations on a computer without turbulence models. · level: research-level

<details><summary>Original abstract</summary>

We report coherent structures in viscoelastic pipe flow at vanishingly small Reynolds number. Using linear stability analysis and large-scale direct numerical simulations of a model polymer solution, we show that the flow organizes into axisymmetric nonlinear traveling waves known as "narwhals". These states emerge regardless of whether the laminar flow is linearly stable or subject to a weak, purely elastic center-mode instability promoted by shear thinning. In sufficiently long pipes, narwhals become localized and, in contrast to their planar counterparts, remain stable against fully three-dimensional perturbations. Our results indicate that these robust traveling waves should be directly observable in pipe-flow experiments using dilute polymer solutions. We hypothesize that purely elastic turbulence in a pipe is organized around such persistent coherent structures, with chaotic dynamics arising from their relative collective motion rather than from an instability of the individual structures.

</details>

## AI for chemistry and materials

### [Anharmonic Lattice Free Energies of Molecular Crystals from Normalizing Flows and Fine-Tuned Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.05888)
*Harveen Kaur, Edgar Olehnovics, Venkat Kapil et al.* · `cond-mat.mtrl-sci` · arXiv:2612.05888v1 · relevance 0.30

- **In one sentence**: The paper combines normalizing flows with fine-tuned machine learning interatomic potentials (MACE-MP0-b3 at the vdW-DF2 level) to estimate anharmonic lattice free energies of molecular crystals across the X23 set in a single-shot calculation, compared against the harmonic approximation.
- **In plain words**: Molecular crystals are solids built from whole molecules, and whether one crystal arrangement is more stable than another depends on small energy differences. This paper looks at a way to estimate those differences more cheaply by using a machine-learning model of atomic forces, running simulations, and training a flexible statistical model (a normalizing flow) on the simulated configurations. The authors report that the extra correction from atoms vibrating non-simply (anharmonicity) averages about 0.85 kJ/mol across the test systems, mostly from entropy rather than energy, and that this is comparable to the gaps between competing crystal forms.
- **Why it matters**: Ranking possible crystal forms of a drug or material depends on tiny free-energy gaps, so a correction of this size could change which form is predicted to be stable. The text does not show how the method performs against experiment or against more established thermodynamic integration methods, so its practical reliability remains to be judged.
- **Background needed**: - Free energy: a combined measure of a system's energy and disorder (entropy) that determines which state is stable at a given temperature.
- Harmonic approximation: treats atoms as vibrating like ideal springs; anharmonicity is the deviation from this, which matters at finite temperature.
- Molecular crystal polymorphs: different crystal packings of the same molecule, often with very similar energies.
- Machine learning interatomic potential: a learned model that predicts atomic forces and energies much faster than quantum calculations; "foundation" models are pretrained on broad data and then fine-tuned.
- Normalizing flow: a neural network that learns to transform a simple probability distribution into a complex one, here used to estimate entropy from simulation samples.
- X23: a benchmark set of molecular crystals with reference lattice energies.
- Thermodynamic integration: a costly method that builds up free energy through many intermediate simulation steps, which this work aims to avoid. · level: research-level
- Matched keywords: molecular

<details><summary>Original abstract</summary>

Predicting thermodynamic stability of molecular crystals requires accurate free energy calculations where both the energetic and entropic contributions are estimated from first-principles-derived anharmonic potential energy surfaces. Traditionally, thermodynamic integration-based approaches are used for free energy estimation, but the need for multiple intermediate states to achieve sufficient configurational overlap between consecutive states under free energy perturbation makes these approaches computationally expensive, even for simulations using (fine-tuned) foundation machine learning interatomic potentials. In this work, we apply normalizing flows in combination with fine-tuned machine learning interatomic potentials to estimate first-principles-quality anharmonic free energy in a computationally efficient single-shot manner. We use fine-tuned MACE-MP0-b3 foundation models at the vdW-DF2 level to sample potential energy surfaces via classical NVT simulations, thereby including anharmonic energetic contributions. Samples from molecular dynamics were then used to train normalizing-flow models to obtain anharmonic entropic contributions. Anharmonic lattice free energies calculated using this approach are compared with the harmonic approximation, which acts as a baseline reference here. Across X23, anharmonic lattice free-energy corrections have a mean absolute magnitude of 0.85 kJ/mol, exceed 1 kJ/mol for approximately 40% of the systems, and are predominantly associated with configurational entropic contributions (approximately 1.00 kJ/mol of mean absolute magnitude), rather than energetic contributions (approximately 0.27 kJ/mol). These corrections are comparable to the free-energy differences separating competing molecular crystal polymorphs, highlighting the importance of accounting for anharmonicity when predicting their relative thermodynamic stability.

</details>

### [SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials](https://arxiv.org/abs/2612.04770)
*Matthew Raffel, Alex Mote, Aaron Goyal et al.* · `cs.LG` · arXiv:2612.04770v1 · relevance 0.25

- **In one sentence**: SpeedForce is a neural network interatomic potential whose message-passing block projects features once per atom and accumulates per-edge messages in on-chip registers to cut global memory traffic, reporting up to 72.7x faster energy and force evaluation with comparable or better accuracy on three datasets.
- **In plain words**: Computer simulations of how atoms move often need to calculate the forces between atoms many times, and that step is the slow part. This paper presents SpeedForce, a machine-learned model for those force calculations, and reports that it runs up to about 73 times faster than leading models while staying as accurate on the datasets tested. It can also handle a system of 412,776 atoms on one graphics card.
- **Why it matters**: Faster force calculations would let simulations of chemistry and materials cover larger systems and longer times, which the authors say matters for chemistry, materials science, and biophysics. The speed claims are from the authors' benchmarks on one GPU type and three datasets, so their reach beyond those settings is not yet shown.
- **Background needed**: - Molecular dynamics: simulating how atoms move over many small time steps, using forces at each step.
- Interatomic potential: a rule that gives the energy of a group of atoms and, from it, the force on each atom. Neural network versions learn this rule from reference calculations.
- Message passing: a graph neural network step where each atom gathers information from its neighbours, often through many intermediate per-pair values.
- GPU memory bottleneck: moving large intermediate data in and out of slow global memory can dominate run time more than the arithmetic itself.
- Registers and on-chip memory: small, fast storage on the processor; accumulating results there avoids writing large temporary arrays to global memory.
- Datasets named: Defective Bilayer Graphene, Formate Decomposition, Zeolite. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

We introduce SpeedForce, a highly efficient neural network interatomic potential (NNIP) for molecular dynamics that is up to $72.7\times$ faster at calculating energies and atomic forces than leading NNIPs, with comparable or better accuracy. Molecular dynamics is widely used in chemistry, materials science, and biophysics. Its repeated evaluation of energies and forces makes per-evaluation cost critical. In NNIPs, this cost is dominated by message passing, which often generates large intermediate per-edge tensors. Writing and rereading these tensors in global memory for aggregation can create a major memory bottleneck. SpeedForce addresses this bottleneck by reducing global memory traffic during message passing and differentiation. Its message-passing block performs dense feature projections once per atom, requiring only simple pairwise operations per message. Messages can then be accumulated directly in on-chip registers, avoiding intermediate message storage in global memory. On a single NVIDIA H100 GPU, SpeedForce achieves up to two orders of magnitude speedup and is able to handle a 412,776-atom system, $8.8\times$ the largest system supported by any baseline. With only 0.94M parameters, it matches or outperforms the best baselines in energy and force prediction across the evaluated Defective Bilayer Graphene, Formate Decomposition, and Zeolite datasets. Together, these improvements enable molecular dynamics simulations at previously impractical system sizes and timescales.

</details>

## Biochemistry

### [AlphaFold3 prediction of sweet protein binding to the human sweet taste receptor TAS1R2/TAS1R3](https://www.biorxiv.org/content/10.64898/2026.11.27.769765v1)
*Berg, J.; Zhang, T.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.27.769765 v1 · relevance 0.06

- **In one sentence**: Using AlphaFold3 co-folding predictions of 19 ligands (4 sweet proteins among them, 15 controls) bound to the full-length human TAS1R2/TAS1R3 sweet receptor, the authors find consistent predicted monellin-receptor complexes that match prior mutagenesis data, but not for thaumatin or brazzein.
- **In plain words**: Sweet-tasting proteins make our sweet taste receptor fire at very low concentrations, but no one has yet determined the 3D structure of one of these proteins stuck to the receptor. This paper asks whether an AI program that predicts how molecules fit together can guess where a sweet protein touches the receptor. It did produce a fairly consistent guess for monellin, and that guess agrees with earlier lab experiments, but the predictions for two other sweet proteins looked no different from those for molecules that are not sweet.
- **Why it matters**: It tests whether AI structure prediction can be trusted for a hard, experimentally unsolved receptor-ligand problem, and it shows where it fails as well as where it works. The monellin result may help guide future experiments, though the text does not show that the predicted structure is accurate.
- **Background needed**: - TAS1R2/TAS1R3 is a pair of proteins (a heterodimer) on the tongue that senses sweetness.
- Sweet proteins such as monellin, thaumatin and brazzein are large protein molecules that activate this receptor at nanomolar (very dilute) levels.
- AlphaFold3 is an AI tool that predicts 3D structures of molecular complexes from sequence alone ("co-folding").
- Mutagenesis means deliberately changing amino acids and seeing what breaks; it is the main experimental evidence for which parts touch.
- A "seed" is a random starting point; running three seeds per ligand tests whether the predictions are stable.
- A umami receptor (TAS1R1/TAS1R3) is used as a comparison. · level: research-level

<details><summary>Original abstract</summary>

The extraction of meaningful information about functional macromolecular complexes from three-dimensional structure predictions represents a great opportunity and a challenge. Sweet proteins activate the human sweet taste receptor TAS1R2/TAS1R3 at nanomolar concentrations. No structure of a complex between a sweet protein and a receptor has been determined, and only limited information is available, from receptor and ligand mutagenesis. We asked whether co-folding prediction could locate the relevant interfaces, using AlphaFold3 to predict complexes of the full-length heterodimer with nineteen ligands at three independent seeds each, giving 285 models. Fifteen of the ligands have no reported sweet taste activity at this receptor and serve as controls. For the sweet protein monellin, the predicted complex structures were quite similar to one another, and the predicted interfaces were consistent with extant mutagenesis data. This consistency did not occur when TAS1R2 was replaced by TAS1R1, corresponding to the umami receptor. Two other sweet proteins, thaumatin and brazzein, did not yield consistent predicted structures and the characteristics of the family of predicted structures were not substantially different from those for the control proteins. Taken together, these results suggest that the predicted structures of the monellin-sweet receptor complex may be sufficiently close to reality to serve as the basis for further analysis and experimental design whereas the structures of the other complexes and the features that distinguish sweet from non-sweet proteins remain elusive through these methods.

</details>

### [Horizontal Filaments of Helicobacter pylori CTP Synthase](https://www.biorxiv.org/content/10.64898/2026.11.28.769840v1)
*Bao, X.; Xu, L.; Guo, C.-J. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.28.769840 v1 · relevance 0.06

- **In one sentence**: Cryo-EM structures of Helicobacter pylori CTP synthase (HpCTPS) from East Asian isolates show horizontally oriented filaments, stabilized by GAT-domain residues, and compare its regulation and filament forms with human CTPS1.
- **In plain words**: Stomach-infecting bacteria called Helicobacter pylori need an enzyme, CTP synthase, that makes one of the building blocks for DNA and RNA. Many enzymes like this link up into long chains, and this paper used high-resolution imaging to see how the bacterial version does so. The authors report that its chains lie flat in a particular arrangement, and they compare it with the human version to look for differences that could be targeted by drugs.
- **Why it matters**: The work offers a detailed structural map of a bacterial enzyme that differs from the human one, which could in principle guide antibacterial drug design. The text itself does not test any drug or show an effect on bacterial growth, so the practical value is still a hypothesis.
- **Background needed**: - CTP synthase (CTPS) makes CTP, one of the four chemical letters used to build RNA and DNA.
- Many metabolic enzymes assemble into filaments or other larger shapes, which can change how active they are.
- Cryo-EM is an imaging method that freezes molecules and uses electron microscopy to reveal their 3D shape at near-atomic detail.
- A tetramer is a complex of four identical protein units; filaments are chains of such units.
- GAT domain is a specific structural module within the enzyme; the "wing" is a flexible part of it.
- Helicobacter pylori is a bacterium linked to stomach ulcers and stomach cancer.
- The text is an abstract only, so details of methods and full results are not available here. · level: research-level

<details><summary>Original abstract</summary>

CTP synthase (CTPS) polymerizes into filaments across species, yet the structural diversity of this higher-order assembly during pathogen-host adaptation remains poorly understood. Here, cryo-EM structures of Helicobacter pylori CTPS (HpCTPS) from East Asian isolates reveal horizontally oriented filaments stabilized by GAT domain residues through disulfide and {pi}-{pi} interactions. Protruding residues His423 and Cys407 anchor the filament architecture, while regulatory substrate-binding modes mirror eukaryotic traits. In the CTP-bound state at suboptimal pH, HpCTPS tetramers adopt both diagonal and filament architectures, diverging from eukaryotic CTPS in lacking the non-canonical CTP site. Comparative analysis with human CTPS1 (hCTPS1) identifies a flexible GAT-domain "wing" suitable for selective targeting. These findings establish HpCTPS as an evolutionary intermediate that reconciles bacterial enzymatic efficiency with host-adaptive metabolic regulation, offering a structural framework for antibacterial drug design.

</details>

## Pharmacology and drug discovery

### [Human Tissue-Informed Physiologically Based Pharmacokinetic Models of Aztreonam and Avibactam: Development and Evaluation Against Systemic and Tissue Data](https://www.biorxiv.org/content/10.64898/2026.12.02.770863v1)
*Han, L.; Liu, Y.; Klem, J. F. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.02.770863 v1 · relevance 0.09

- **In one sentence**: Develops and tests whole-body physiologically based pharmacokinetic (PBPK) models for the antibiotic combination aztreonam-avibactam, calibrated to human tissue and body-fluid concentrations in addition to plasma data.
- **In plain words**: The paper asks how much of two antibiotics, aztreonam and avibactam, reaches the parts of the body where infections sit, such as lung lining fluid, spinal fluid, and tissues, when human measurements there are scarce. The authors built computer models of how the body absorbs, spreads, and clears each drug, checked them against existing human blood data, and then adjusted them to fit the limited tissue data. The models matched blood levels closely, and most tissue predictions fell within a factor of two of measured values, though bone, fat and liver data were sparse and scattered.
- **Why it matters**: Doses for hard-to-reach infections are often chosen from blood levels alone, so a model that estimates drug levels at the infection site could help guide dosing for drug-resistant bacteria. The authors themselves note that tissue data were used for fitting rather than independent testing, so predictions for tissues with little human data are only supportive or exploratory.
- **Background needed**: - Aztreonam-avibactam is a drug combination for infections caused by Gram-negative bacteria that make metallo-beta-lactamase enzymes, which break down many antibiotics.
- Pharmacokinetics is the study of how a drug is absorbed, distributed, broken down and cleared by the body.
- A PBPK model is a computer model that represents the body as linked compartments (organs, tissues, blood) with realistic volumes and flows, so drug levels can be simulated in each one.
- Fold error compares predicted and measured values; "within 2-fold" means the prediction is between half and double the measured value.
- Fraction unbound is the share of drug in blood not stuck to proteins, and only this free share typically reaches tissues.
- Epithelial lining fluid (ELF) is the thin layer covering the airways in the lungs; cerebrospinal fluid (CSF) surrounds the brain and spinal cord.
- Calibration means adjusting model settings to fit data; validation means testing on data not used for fitting. · level: research-level

<details><summary>Original abstract</summary>

Background/Objectives: Aztreonam-avibactam (ATM-AVI) is used to treat infections caused by metallo-beta-lactamase-producing Gram-negative bacteria, but human data on its exposure at the site of infection are sparse, and no whole-body physiologically based pharmacokinetic (PBPK) model of the combination has been informed by human tissue data. This study aimed to develop human tissue-informed PBPK models of ATM and AVI and to evaluate them against systemic and tissue pharmacokinetic data. Methods: Published pharmacokinetic studies were identified by structured PubMed searches. Whole-body PBPK models were developed in PK-Sim. Plasma data (34 ATM and 45 AVI profiles) were divided into training and test datasets, and renal elimination parameters were fitted using only training profiles; tissue distribution parameters were then calibrated to human tissue and body-fluid data using prespecified matrix-to-model mappings, with all tissue observations used for calibration. Performance was assessed with fold-error metrics against a 2-fold acceptance criterion, and a local sensitivity analysis was performed. Results: Plasma concentrations were predicted with absolute average fold errors (AAFE) of 1.28 (ATM) and 1.23 (AVI), with 94.0% and 97.2% of predictions within 2-fold and similar performance in the training and test datasets. After calibration, 81.4% of 86 ATM observations from 16 tissue or body-fluid datasets were within 2-fold (AAFE 1.62); blister fluid, cerebrospinal fluid (CSF) and bronchial secretions were well described (AAFE 1.06-1.22), whereas sparse bone, fat and liver data showed wide scatter. For AVI, all 20 epithelial lining fluid (ELF) and CSF observations were within 1.5-fold (pooled AAFE 1.20). Exposure was most sensitive to fraction unbound, renal filtration capacity and the tissue-specific partition coefficients and, for the central nervous system outputs, to lipophilicity and blood-brain barrier permeability. Conclusions: The ATM and AVI PBPK models reproduced human systemic data within the prespecified 2-fold criterion and, after calibration, also described the available human tissue data. They therefore provide a basis for predicting site-specific exposure. Because tissue data were used for calibration rather than independent validation, predictions for tissues with few or no human observations should be regarded as supportive or exploratory.

</details>

## Computational and systems biology

### [A heart cell atlas reveals cell-type diversity enabling prediction of disease severity and drug response](https://www.biorxiv.org/content/10.64898/2026.12.01.770639v1)
*Park, J.; Jo, H.; Woo, T. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.01.770639 v1 · relevance 0.11

- **In one sentence**: The authors integrate many public single-cell and single-nucleus heart transcriptomic datasets into a large cross-disease human cardiac atlas, then use cell-type-specific gene signatures to predict disease severity, infer regulatory networks, and rank candidate drugs for cardiac fibrosis.
- **In plain words**: Heart disease kills many people, but it is still unclear how the heart changes as diseases get worse. The researchers combined many existing datasets that measure which genes are active in individual heart cells, creating a single large map covering several kinds of cardiovascular disease. They used that map to find molecular patterns that track how severe a disease is, and to look for existing drugs that might counter scarring (fibrosis) in the heart.
- **Why it matters**: Scarring of heart tissue is a shared step across many cardiovascular diseases, so a drug-prediction approach aimed at it could matter if it holds up. The text reports that combining data layers gave the best drug predictions and recovered known anti-fibrotic and heart-protective compounds, but it does not give the size of any gains, and predictions would still need experimental and clinical testing.
- **Background needed**: - Single-cell / single-nucleus transcriptomics: measuring which genes are switched on in each individual cell (or nucleus), usually from tissue samples.
- Cell atlas: a reference map listing the cell types in a tissue and how they differ between healthy and diseased states.
- Cardiac remodeling: structural and cellular changes in the heart over time after injury or disease.
- Cardiac fibrosis: excess scar-like connective tissue that stiffens the heart and impairs its function.
- Gene regulatory network: a map of which regulator genes control which other genes.
- Drug repositioning: finding new uses for existing drugs by matching their effects to a disease's molecular signature.
- Multilayer integration: combining several kinds of data or prediction approaches to improve results. · level: research-level

<details><summary>Original abstract</summary>

Cardiovascular diseases remain a leading cause of mortality worldwide, but the mechanisms underlying disease progression are incompletely understood. Although numerous public single-cell and single-nucleus transcriptomic datasets are available, most studies are limited by small sample sizes and insufficient disease diversity, making comprehensive cross-disease analyses challenging. Here, we constructed a large-scale integrated human cardiac single-cell atlas across diverse cardiovascular diseases to characterize disease-associated cardiac remodeling. The cell-type-resolved cardiac atlas provides not only high-performance predictive molecular signatures for disease severity but also gene regulatory networks underlying disease-associated cellular state transitions. Furthermore, using diverse gene signatures derived from the cardiac atlas, we performed computational drug repositioning focused on cardiac fibrosis, a common pathological process across cardiovascular diseases. Multilayer integration achieved the strongest drug prediction performance and consistently recovered known anti-fibrotic and cardioprotective compounds. This study provides mechanistic insights into cardiovascular disease progression and offers a foundation for the development of novel therapeutic strategies.

</details>

### [A Multiscale Agent-Based Model for Oocyte Selection during Ovarian Development](https://www.biorxiv.org/content/10.64898/2026.12.01.768535v1)
*Kumar, P.; Crauste, F.; Clement, F. et al.* · `systems biology` · bioRxiv doi:10.64898/2026.12.01.768535 v1 · relevance 0.10

- **In one sentence**: A 3D multiscale agent-based model that couples a minimal stochastic gene regulatory network for cell fate with germ-soma interactions in a germ cyst, to study how cyst geometry and cytoplasmic transfer shape oocyte selection during ovarian development.
- **In plain words**: Female mammals are born with a fixed set of eggs, and many of the germ cells that form them die during early ovary development. This paper builds a computer simulation of a small cluster of developing egg cells, called a germ cyst, to show how some cells are chosen to become eggs while others die. The model tracks each cell in 3D, including how neighbouring support cells and cytoplasm passed from dying cells affect which ones survive.
- **Why it matters**: The size of the ovarian reserve sets how long reproductive life lasts, so understanding what decides which germ cells survive is relevant to fertility research. The text presents this as a modelling study that generates predictions about the selection process; it does not report experimental validation, so its connection to real ovaries should be treated as a hypothesis.
- **Background needed**: - Ovarian reserve: the finite pool of eggs (oocytes) a female is born with; it cannot be replenished.
- Germ cyst: a cluster of germ cells that stay connected by bridges as they develop in the ovary.
- Oocyte selection: the process by which some germ cells become eggs while others die.
- Agent-based model: a simulation in which each cell is an individual "agent" following rules, so population-level patterns emerge from individual behaviour.
- Gene regulatory network: a set of interacting genes that switch each other on or off, here used to decide a cell's fate; "stochastic" means it includes random variation.
- Cytoplasmic transfer: passing of cell contents from non-selected cells to selected ones. · level: research-level

<details><summary>Original abstract</summary>

Female mammals are born with a non-renewable pool of oocytes building the ovarian reserve. The reserve size ensues partly from a selection process occurring within multicellular germ cysts during ovarian development, and involving complex interactions between germ and somatic cells. We introduce a multiscale agent-based model for oocyte selection that embeds a minimal stochastic gene regulatory network for fate determination. The model accounts for the interactions between the germ cells and their neighbouring somatic cells within a spatially explicit 3D framework describing the structure of a germ cyst. We investigate how the germ cyst geometry affects the oocyte selection outcome and associated changes in germ cell volume resulting from cytoplasmic transfer from non-selected germ cells. The model parameters are calibrated from biological specifications. Altogether, the model generates 3D spatiotemporal distributions of germ-cell fate and monitors the stepwise commitment of germ cells into either selected oocytes or dying non-selected cells. Results provide insight into how only a selected subset of germ cells contributes to establishing the ovarian reserve.

</details>

## Neuroscience

### [Novelty Reveals Functionally Distinct Hippocampal Inhibitory Populations](https://www.biorxiv.org/content/10.64898/2026.11.27.769766v1)
*Molina, G.; Arriaga, M.; Han, E. B.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.27.769766 v1 · relevance 0.07

- **In one sentence**: Calcium imaging of hippocampal PV+ interneurons in mice moving from a familiar to a novel virtual track finds two functionally distinct, internally correlated subnetworks, one strongly suppressed and one less suppressed, differing in spatial coding and predicted by familiar-environment properties.
- **In plain words**: The brain has to learn new places without overwriting what it already knows. This study recorded activity from one type of inhibitory brain cell in mice as they moved from a familiar virtual track to a new one. On first exposure to the new track, these cells were on average less active, but individual cells changed by very different amounts, and the strongly affected cells formed a group that was already tightly linked before the change.
- **Why it matters**: It suggests the brain may split the same cell type into groups that favor either stability or plasticity during learning, a possible way to balance the two. The text presents this as a suggestion; whether the proposed mechanism holds would need further testing.
- **Background needed**: - Hippocampus: a brain region important for spatial memory and navigation.
- Interneurons: cells that inhibit (quiet) other neurons rather than sending signals out broadly.
- PV+ (parvalbumin-expressing) interneurons: a major inhibitory class that strongly silences nearby cells.
- Pyramidal neurons: the main excitatory cells that the inhibitory cells regulate.
- Calcium imaging: a method that tracks cell firing by light signals from a fluorescent indicator.
- Place coding: cells that fire at particular locations along a track.
- Plasticity vs. stability: the capacity to change connections versus keeping stored memories intact.
- Disinhibition: reducing inhibition so the cells being inhibited become more active. · level: research-level

<details><summary>Original abstract</summary>

Systems that integrate new information with existing knowledge must balance plasticity and stability. One solution may be segregated circuits specialized for either stability or plasticity. To probe circuit structure during learning, we imaged neuronal activity as mice moved from a familiar virtual environment to a new one, focusing on parvalbumin-expressing (PV+) interneurons, which provide powerful somatic inhibition. Average PV+ activity decreased on first exposure to the new environment, but modulation varied widely across cells. We split the population into "highly suppressed" and "less suppressed" cells. Strikingly, cells that would become highly suppressed were already strongly correlated with each other in the familiar environment, forming a shared subnetwork. Both classes were similarly distributed across hippocampal layers, suggesting they do not align with classic PV+ subclasses. Their coding properties differed: highly suppressed neurons were biased toward the track end in the familiar environment, whereas less suppressed neurons showed backward shifting, like some pyramidal neurons. Familiar environment properties predicted cell class and, in highly suppressed cells, the magnitude of suppression. These results reveal two functional PV+ networks, suggesting complementary roles in novelty where strong suppression of one may disinhibit pyramidal neurons to promote plasticity, while intact activity in the other may maintain stability.

</details>

### [ARC binding to synaptic proteins is dispensable for canonical plasticity but required for learning-induced plasticity and memory](https://www.biorxiv.org/content/10.64898/2026.11.30.770235v1)
*Salamian, A.; Pytys, A.; Puchalska, M. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.30.770235 v1 · relevance 0.07

- **In one sentence**: A knock-in mouse with a single point mutation (Pro217Phe) in ARC's peptide-binding pocket shows that disrupting ARC's protein partners impairs long-term contextual fear memory and learning-induced hippocampal plasticity while leaving canonical LTP and LTD intact.
- **In plain words**: Researchers studied the protein ARC, which neurons make when they are active and which helps store memories. They engineered mice with one small change in ARC's binding pocket so it could no longer grab onto several of its usual partner proteins at the synapse, even though the protein was made at higher levels. The mice learned normally and their basic synapse strengthening in lab tests looked normal, but their long-term memory for a frightening context was weaker, along with changes in brain activity during learning.
- **Why it matters**: It suggests that what ARC does in memory depends on the complexes it forms, not just on how much of it is present, which may refine how memory mechanisms are understood. The text does not establish how far these findings extend beyond this one memory task or mouse model.
- **Background needed**: - Synapses are the junctions where neurons pass signals; their strength changes with experience.
- Long-term potentiation (LTP) and long-term depression (LTD) are lasting increases and decreases in synaptic strength, often used as lab models of memory.
- ARC is a protein made quickly when neurons fire; it is linked to memory formation.
- The "peptide-binding pocket" is a groove in ARC's structure where it attaches to other proteins such as PSD-95, CaMKII alpha and glutamate receptor subunits.
- CRISPR/Cas9 is a gene-editing tool used here to make a precise amino acid change in mice.
- Contextual fear memory: mice learn to freeze in a place previously paired with a mild shock.
- cFos is a marker of recently active neurons; "metaplasticity" refers to changes in how easily synapses can be modified in the future. · level: research-level

<details><summary>Original abstract</summary>

ABSTRACT Activity-regulated cytoskeleton-associated protein (ARC) is a key mediator of synaptic plasticity and memory formation. Structural studies have identified a peptide-binding pocket within the N-lobe of the ARC capsid-like domain that mediates interactions with multiple postsynaptic proteins, yet the physiological significance of this interaction interface remains unclear. Here, we used the CRISPR/Cas9 system to generate a knock-in mouse carrying a Pro217Phe substitution (ARCP217F) within the ARC peptide-binding pocket and examined its effects on synaptic function, circuit dynamics, and memory. The P217F mutation disrupted ARC interactions with glutamate receptor subunits, PSD-95, and CaMKII alpha in vivo, despite elevated ARC protein levels. Surprisingly, ARCP217F mice exhibited normal basal synaptic transmission, mGluR-dependent long-term depression, and high-frequency or theta-burst stimulation-induced long-term potentiation. In contrast, the mutation impaired long-term contextual fear memory while sparing learning, short-term memory, locomotor activity, and anxiety-like behavior. These behavioral deficits were accompanied by reduced training-induced hippocampal cFos expression, altered large-scale functional network organization, impaired learning-induced strengthening of CA3 to CA1 synapses, and disrupted hippocampal metaplasticity. Together, these findings identify the ARC peptide-binding pocket as a critical molecular interface linking neuronal activity to experience-dependent synaptic and circuit remodeling. Our results demonstrate that ARC-dependent memory mechanisms rely on the assembly of functional protein complexes rather than ARC abundance alone and reveal that learning-induced plasticity can be dissociated from canonical forms of hippocampal LTP and LTD.

</details>

## Genetics and genomics

### [Comparison of DNA methylation patterns across tissues from long and short read technologies in an emerging model species](https://www.biorxiv.org/content/10.64898/2026.12.02.770876v1)
*Hufton, J.; Husby, A.; Olsson, M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.02.770876 v1 · relevance 0.14

- **In one sentence**: This paper compares Illumina short-read bisulfite sequencing (whole-genome and reduced-representation) with PacBio long-read sequencing for DNA methylation profiling in sand lizard (Lacerta agilis) tissues, examining how CpG density and repeats affect coverage, accuracy, and links to gene expression.
- **In plain words**: Researchers wanted to know which DNA sequencing method best maps chemical tags on DNA, called methylation, that help control which genes switch on. They tested two short-read methods and one long-read method on sand lizards, using two tissue types from several individuals. They found that how many CpG sites (spots where a C is followed by a G) a stretch of DNA has, and the underlying sequence, strongly limit how much methylation data can be obtained, and that neither approach gives complete coverage.
- **Why it matters**: Methylation studies are increasingly used in ecology and evolution, but many non-model species lack good reference tools, so choosing a method matters. The paper gives practical guidance on trade-offs between cost and completeness, though the text alone does not show how broadly these findings transfer to other species.
- **Background needed**: - DNA methylation: a small chemical mark on DNA that can influence gene activity without changing the DNA sequence.
- CpG sites: places where a cytosine (C) is followed by a guanine (G); these are the main sites where vertebrate methylation occurs.
- Bisulfite sequencing: a chemical treatment that converts unmethylated C bases so methylation can be read out by sequencing.
- Short-read vs long-read sequencing: short-read methods read DNA in small pieces (cheaper per sample); long-read methods such as PacBio read longer pieces, which helps with repeats and some genomic regions.
- Reduced representation: sequencing only a subset of the genome to lower cost.
- Repetitive elements: repeated DNA sequences that are hard to map uniquely.
- Emerging model species: non-traditional organisms being developed for research beyond standard lab animals. · level: research-level

<details><summary>Original abstract</summary>

DNA methylation is critical for regulating gene expression and maintaining genome stability in vertebrates. However, selecting the optimal sequencing strategy for profiling DNA methylation in emerging model species remains challenging. In this study, we compare Illumina short-read bisulfite sequencing (whole genome and reduced representation approaches) with PacBio long-read sequencing for generating high-resolution DNA methylation profiles across multiple individuals and two tissue types in an emerging model species, the sand lizard (Lacerta agilis). We evaluated how genomic features, such as CpG islands and repetitive elements, influence sequencing coverage and accuracy of methylation data. Our results demonstrate that CpG density strongly impact the ability to obtain methylation information, with the underlying genetic sequence contributing substantially to data completeness. We also find that the choice of sequencing technology indirectly impacts the extent to which methylation patterns can be associated with gene expression profiles. These findings underscore the importance of considering underlying genomic architecture in epigenetic studies and highlight that both short- and long-read technologies produce incomplete methylome coverage. While short-read bisulfite sequencing remains cost-effective for large sample sizes, our findings highlight that careful evaluation of genomic characteristics and technology-specific limitations is essential for accurate interpretations of genome-wide patterns.

</details>

### [AlphaGenome 2 predicts the direction, but rarely the presence, of allelic regulatory effects at neurodegenerative risk loci: a pre-specified evaluation](https://www.biorxiv.org/content/10.64898/2026.12.03.771044v1)
*Guix, F. X.* · `genomics` · bioRxiv doi:10.64898/2026.12.03.771044 v1 · relevance 0.10

- **In one sentence**: A pre-specified, staged evaluation of the AlphaGenome 2 sequence-to-function model on fine-mapped GWAS credible-set variants at Parkinson's, Alzheimer's, FTD-related and dementia with Lewy bodies loci, finding weak ranking of variants overall but more reliable prediction of effect direction at high-scoring variants.
- **In plain words**: Genetic studies find regions of DNA linked to brain diseases, but not which exact letter changes cause the effect. This paper tests an AI model that predicts how DNA changes affect gene switches, using plans written before the model was run. The model did poorly at ranking all candidate variants, but it was more useful for predicting which allele turns a gene's activity up when its prediction was strong.
- **Why it matters**: It is a careful, pre-registered check of a tool that researchers increasingly use to pick likely causal variants, and it reports mostly negative or modest results. It may guide how such predictions are used in neurodegeneration research, though the text alone does not show how widely the findings generalise beyond the loci tested.
- **Background needed**: - GWAS (genome-wide association study): scans of many people that flag DNA regions linked to a disease.
- Fine-mapping / credible set: narrowing a flagged region to a short list of variants that could be the causal one.
- Variant: a single-letter difference in DNA between people.
- Sequence-to-function model: an AI model that predicts from DNA sequence how much genes or regulatory switches (e.g., chromatin accessibility) will be active.
- MPRA (massively parallel reporter assay): a lab method that tests thousands of DNA sequences at once for their effect on gene activity.
- Linkage disequilibrium: variants inherited together, so nearby variants are hard to tell apart.
- Single-nucleus profiling: measuring gene activity in individual brain cells.
- AUROC: a score from 0.5 (chance) to 1.0 (perfect) for how well predictions separate two groups.
- Pre-specified: analysis plan fixed before results were seen, reducing selective reporting. · level: research-level

<details><summary>Original abstract</summary>

Sequence-to-function models are used to nominate causal variants at genome-wide association study (GWAS) loci, but their performance at neurodegenerative risk loci has not been tested against pre-specified criteria. From fine-mapped credible sets for Parkinson's disease, Alzheimer's disease and related dementias, and dementia with Lewy bodies, we evaluated AlphaGenome 2 in five stages, each with a plan frozen before querying the model. Credible-set variants were not predicted to be more disruptive than genome-wide matched null variants in cortical cell types (minimum q = 0.38), although the positive control, BIN1 rs6733839, was recovered in microglia. Conditioning the model on substantia nigra single-nucleus profiles nominated a dementia with Lewy bodies SNCA 5' signal in dopaminergic neurons (z = 5.39), but it did not survive a linkage-disequilibrium block null, read-depth matching or published allelic data. Against massively parallel reporter assays (MPRA) of Alzheimer's disease and progressive supranuclear palsy loci, predicted accessibility effects separated allele-skewed from null variants within loci (AUROC 0.59), but 95% of comparisons came from the MAPT locus; excluding that locus and the MHC, it was 0.54 (P = 0.13). The direction of strong predictions was more reliable. Top-quartile predictions matched the measured direction for 76% of skewed variants in HEK293T cells, and for 68% in a pre-specified replication in an independent MAPT MPRA in iPSC-derived neurons (P = 0.006). Two further HEK293 assays showed no signal. AlphaGenome 2 is more useful for predicting which allele raises regulatory activity at high-scoring variants than for ranking all variants in a risk locus.

</details>

## Cell and molecular biology

### [Embryonic expression and developmental RNAi phenotypes of genes associated with juvenile hormone and ecdysone pathways in Tribolium castaneum](https://www.biorxiv.org/content/10.64898/2026.11.15.766745v1)
*de Alvarenga, A. d. S.; Gomes Neto, L. R.; Rodrigues, B. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.11.15.766745 v1 · relevance 0.09

- **In one sentence**: This study maps embryonic expression of the juvenile hormone genes Tc-jhamt and Tc-epox, the ecdysone receptor Tc-EcR, and the micropeptide gene mille-pattes (Tc-mlpt) in the red flour beetle, and tests their roles by parental and larval RNA interference.
- **In plain words**: Insects shed their skin and change form under the control of hormones, and this paper asks when and where the genes that make or respond to these hormones switch on during the beetle embryo. The researchers used a dye-based staining method to see where each gene's RNA is made, then silenced each gene to see what happened. Silencing the micropeptide gene and the ecdysone receptor strongly reduced hatching, and silencing the micropeptide gene in larvae caused most of them to die without shedding their old skin.
- **Why it matters**: The paper adds a spatial map of juvenile hormone gene expression at early embryonic stages, which is not well described in beetles, and links the micropeptide gene mille-pattes to larval molting. The text does not establish the mechanism behind these effects, so its wider significance for insect development is still uncertain.
- **Background needed**: - Insects molt (shed the outer skin, or cuticle) and metamorphose (change body form) in response to hormones.
- Juvenile hormone (JH) helps determine which form an insect takes at each molt; ecdysteroids (such as ecdysone) trigger molting.
- Tribolium castaneum, the red flour beetle, is a common lab model for insect development.
- Whole-mount in situ hybridization shows where a specific RNA is made in a whole embryo.
- RNA interference (RNAi) silences a gene so researchers can observe the effect of losing it; parental RNAi acts through the mother's eggs.
- A micropeptide is a very small protein encoded by a short open reading frame; mille-pattes is one such gene.
- Holometabolous insects go through a larva, pupa and adult stage with complete metamorphosis. · level: research-level

<details><summary>Original abstract</summary>

Juvenile hormone (JH) and ecdysteroids coordinate insect molting and metamorphosis, but the embryonic deployment of genes associated with these pathways remains incompletely characterized. We examined the JH biosynthetic genes Tc-jhamt and Tc-epox (CYP15A1), the ecdysone receptor gene Tc-EcR and the micropeptide gene mille-pattes (Tc-mlpt) in the red flour beetle Tribolium castaneum. Whole-mount in situ hybridization revealed a discrete Tc-epox domain in the differentiated blastoderm followed by bilateral domains in the early germ rudiment, paired Tc-jhamt domains in three consecutive trunk segments of the extended germ band, patterned Tc-mlpt expression and weak, broad Tc-EcR signal. After parental RNAi, mean hatching was 9.0% for Tc-mlpt and 26.0% for Tc-EcR, compared with 74.0% in water controls, whereas hatching after Tc-epox and Tc-jhamt RNAi (74.5% and 73.0%) was close to control values. Offspring of Tc-epox- and Tc-jhamt-injected females nevertheless included embryos with anterior or germ-band defects and unhatched larvae with malformed cuticles, and unhatched Tc-EcR offspring showed sparse or fragmented cuticle. After larval RNAi, mean mortality by day 18 was 98.8% for Tc-mlpt and 91.3% for Tc-EcR (controls, 8.8%), and affected larvae failed to shed the old cuticle. These results extend the spatial map of JH biosynthetic gene expression to early stages of a holometabolous embryo and identify a role for Tc-mlpt in larval ecdysis in beetles.

</details>

### [Cross-species axial trunk organoids reveal non-cell-autonomous regulation of developmental timing](https://www.biorxiv.org/content/10.64898/2026.11.30.770183v1)
*Chu, L.-F.; Ramesh, P. S.* · `developmental biology` · bioRxiv doi:10.64898/2026.11.30.770183 v1 · relevance 0.09

- **In one sentence**: Using a human MEOX1 reporter in a somitoid model, the authors map how FGF2 and WNT signaling set the timing of somite fate commitment, then build human-porcine chimeric trunk organoids to show that faster porcine neighbors accelerate the human somite program via NOTCH signaling.
- **In plain words**: Embryos form their backbone segment by segment, and each species does this at its own pace. This paper uses stem-cell-derived mini trunk models, grown from human and pig stem cells, to ask whether cells can speed up or slow down each other's timing. The authors found that when human cells grow alongside faster pig cells, the human cells start their segment-forming program sooner, and that this effect depends on NOTCH, a cell-to-cell signaling pathway.
- **Why it matters**: It suggests that developmental timing is not set only inside each cell but can be influenced by neighboring cells of another species, which is relevant to how body plans are timed across species. The text reports the signaling findings and the new porcine model, but the broader significance for real embryos is not established by this text alone.
- **Background needed**: - Somites are paired blocks of tissue that form along the embryo's length and later become vertebrae and muscle.
- Segmentation clock: a repeating gene oscillation (here HES7) that marks when each somite forms.
- Pluripotent stem cells (PSCs) can be coaxed into 3D self-organizing clusters called organoids that mimic parts of embryos.
- Allochrony: the difference in developmental pace between species, such as pig embryos developing faster than human ones.
- Non-cell-autonomous: influenced by neighboring cells rather than by a cell's own genes.
- FGF, WNT and NOTCH are signaling pathways that cells use to send and receive instructions.
- Chimeric organoid: a single structure containing cells from two species. · level: research-level

<details><summary>Original abstract</summary>

Axial trunk development proceeds according to a species-specific temporal program. While several cell-autonomous regulators of this program have been described, it remains unclear whether non-cell- autonomous cues can also influence developmental timing. Pluripotent stem cell (PSC)-derived models of trunk development, including somitoids and trunk-like structures (TLSs), provide powerful systems for addressing this question, given their ability to self-organize, break symmetry, and commit to gastrulating cell fates. However, substantial variation in signaling requirements and differentiation strategies across existing models limits cross-species generalizability and obscures the conserved signaling logic underlying trunk development. To decode this logic, we used a human MEOX1 reporter to track somite fate commitment in real-time in a highly tractable somitoid model system. We identified opposing effects of FGF2 and WNT signaling on the spatiotemporal onset of somite fate commitment and defined a signaling balance that coordinates somite segmentation with axial elongation. This signaling logic reproducibly generated somitoids across seven independent human PSC lines and, following species- specific tuning of the same logic, enabled generation of the first porcine PSC-derived TLSs. Porcine organoids underwent symmetry breaking and trunk morphogenesis approximately twice as rapidly as their human counterparts, establishing a 3D in vitro platform that preserves developmental allochrony associated with somitogenesis. Leveraging this platform, we generated human-porcine chimeric trunk organoids and found that co-development with faster porcine neighbors significantly accelerated the onset of the human MEOX1+ somite program independently of the human HES7 segmentation clock timing. NOTCH signaling inhibition attenuated this acceleration, which was restored upon NOTCH over- activation in the surrounding porcine cells. Together, our work uncovers a previously unrecognized non- cell-autonomous mechanism regulating species-specific developmental timing and provides a cross- species platform for defining the conserved and species-adapted mechanisms governing early body axis formation.

</details>

## Immunology and microbiology

### [A novel approach to identify aquatic pollutants that could select for antimicrobial resistance: compound prioritisation for environmental risk assessment research](https://www.biorxiv.org/content/10.64898/2026.12.03.771095v1)
*Rossiter, E. L.; Hayes, A.; Recker, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.03.771095 v1 · relevance 0.14

- **In one sentence**: A prioritisation framework that uses physicochemical properties linked to Gram-negative bacterial porin uptake and intracellular accumulation to shortlist 18 of 100 aquatic pollutants for follow-up testing of antimicrobial activity and resistance selection.
- **In plain words**: Rivers and other waters contain thousands of chemicals, and little is known about how bacteria respond to most of them, including whether they could help bacteria become resistant to antibiotics. This paper proposes a way to sort a large set of pollutants by their chemical properties, using what is known about how antibiotics get into certain bacteria. Of 100 pollutants screened, 18 were flagged for further study, mostly non-antibiotic drugs and their breakdown products.
- **Why it matters**: Regulators cannot test every chemical in the environment, so a screening method that points to the most worrying candidates could make risk assessment more focused. The link to antimicrobial resistance matters for public health, but the text only proposes candidates for future study and does not show that any of these compounds actually selects for resistance.
- **Background needed**: - Antimicrobial resistance (AMR): bacteria evolving to survive drugs meant to kill them.
- Co-selection: a chemical other than an antibiotic may favour resistant bacteria.
- Gram-negative bacteria: a group with an outer membrane that acts as a gatekeeper, letting small molecules in through protein channels called porins.
- Physicochemical properties: measurable features of a molecule such as size, charge and how well it dissolves in water versus fat.
- Intracellular accumulation: a compound building up inside the bacterial cell.
- Environmental risk assessment: judging whether a chemical in the environment poses a harm.
- Planetary boundary for novel entities: a proposed limit on how much new synthetic chemical pollution the Earth can absorb.
- The paper is a screening proposal; its 18 flagged compounds are not shown to be harmful. · level: intermediate

<details><summary>Original abstract</summary>

The rapid introduction of chemicals into the environment has exceeded the proposed planetary boundary for novel entities, meaning that pollution is occurring at a rate beyond our capacity to monitor and manage. Bacteria in aquatic environments encounter a plethora of chemicals, yet experimental data on their biological effects, including their potential to select for antimicrobial resistance (AMR), are limited. This prevents their comprehensive environmental risk assessment. We propose that insights from antibiotic physicochemical properties and Gram-negative bacterial membrane permeability can be used to identify and prioritise pollutants for future study. We used physicochemical properties associated with Gram-negative bacteria uptake and intracellular accumulation to evaluate a diverse set of 100 pollutants. Our goal was not to ascribe co-selective activity, but to identify pollutants with the potential for uptake and accumulation, and hence potential antimicrobial activity, to be prioritised for further study. We grouped pollutants into three prioritisation categories: 1) favourable for both porin-mediated uptake and intracellular accumulation, 2) favourable for porin-mediated uptake, and 3) accumulation potential. This framework highlighted 18 compounds, notably non-antibiotic drugs and metabolites, including: metformin, guanylurea, sitagliptin, amphetamine, gabapentin, ketamine, and sertraline, for further investigation for antimicrobial activity and potential AMR selection at environmentally relevant concentrations.

</details>

### [Superworm gut-mouthpart microbiomes and community differentiation in polyethylene enrichments](https://www.biorxiv.org/content/10.64898/2026.12.03.771070v1)
*Zaman, I.; Anisuzzaman, M.; Naser, I. B. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.03.771070 v1 · relevance 0.10

- **In one sentence**: Profiles gut and mouthpart bacterial communities of superworm larvae under three diets, and compares planktonic versus LLDPE-plastic-associated communities in 37-day ex vivo enrichment cultures derived from those larvae.
- **In plain words**: Some insect larvae can eat plastic, and the bacteria living in their bodies and on the plastic may help with that. This study looked at the bacteria in the guts and mouthparts of superworm larvae fed three different diets, and at bacteria grown in lab cultures, both floating in the liquid and stuck to a polyethylene plastic film. The mouthparts held a more varied mix of bacteria than the guts, and a few bacterial genera made up most of what the two sites shared.
- **Why it matters**: It shows that where you sample an insect, and whether bacteria are taken from the plastic or the surrounding liquid, can change what looks like the community. This matters for future work on plastic-degrading microbes, though the text does not show that these bacteria actually break down plastic.
- **Background needed**: - Superworms (Zophobas atratus) are larvae that can feed on polyethylene plastic.
- Microbiome: the community of microbes (bacteria and others) living in or on a host or surface.
- Gut vs. mouthpart: the two anatomical sites compared; mouthparts are the feeding structures.
- Shannon diversity: a score combining how many kinds of bacteria are present and how evenly they are spread; "effective" means it is expressed as an equivalent number of equally common types.
- Relative abundance: the share of all sequenced bacteria that belong to a given group.
- Genera (singular genus): a taxonomic rank grouping closely related bacteria; Lactococcus, Enterococcus and Pediococcus are lactic-acid bacteria.
- LLDPE: linear low-density polyethylene, a common plastic used in films and bags.
- Bray-Curtis dissimilarity: a 0-to-1 score of how different two communities are in composition (higher means more different).
- Enrichment culture: a lab culture started from a sample and grown under chosen conditions to favour certain microbes.
- Pools: samples combined from several larvae before analysis; the design has 18 matched pools and 3 source pools for cultures. · level: intermediate

<details><summary>Original abstract</summary>

Plastic-feeding insect larvae harbor microbial communities across distinct anatomical sites, while cultures derived from these insects provide an additional setting for examining bacterial communities associated with plastic surfaces and the surrounding medium. However, the extent and nature of compositional differences across these environments remain incompletely characterized. We profiled matched gut and mouthpart microbiomes of superworm (Zophobas atratus) larvae maintained under three feeding conditions and, independently, planktonic and linear low-density polyethylene (LLDPE)-associated communities from ex vivo enrichment cultures. The larval experiment yielded 36 microbiome profiles from 18 matched pools. Mouthpart communities exhibited higher effective Shannon diversity than paired gut communities in nearly all matched larval pools. Three genera, Lactococcus, Enterococcus, and Pediococcus, accounted for 62.9-88.6% of the shared gut-mouthpart relative-abundance mass across feeding conditions. In a separate experiment, six 37-day enrichment cultures derived from three matched larval source pools yielded 12 planktonic and LLDPE-associated endpoint profiles. All six cultures showed planktonic-LLDPE compositional differences (Bray-Curtis, 0.290-0.482), with greater directional agreement among gut-origin cultures, although generality remains uncertain with three source pools. Together, these findings show that a few dominant bacterial genera can account for much of the apparent similarity between gut and mouthpart microbiomes, while bacterial communities recovered from polyethylene surfaces can differ from those in the surrounding culture medium. These observations highlight the importance of sampling location and experimental context when studying insect-associated microbiomes.

</details>

## Cancer biology

### [Znf683 links innate-like T cell differentiation to immune surveillance against liver metastasis](https://www.biorxiv.org/content/10.64898/2026.12.03.770939v1)
*Zhao, C.; Huang, H.-Y.; Zheng, X.-N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.03.770939 v1 · relevance 0.08

- **In one sentence**: Single-cell and TCR sequencing of colorectal liver metastases, plus lineage tracing in mice, show that tumor-infiltrating innate-like T cells lose Znf683 and shift toward a naive-like state, and that IL-7/IL-15 treatment restores Znf683 and their differentiation in a Znf683-dependent way.
- **In plain words**: Cancer that spreads to the liver can be attacked by the immune system's T cells, but these cells often wear out. This paper looks at a specialized group of T cells, called innate-like T cells, found in liver tumors of colorectal cancer patients and in a mouse model. The authors found that these cells lose a key regulatory protein, Znf683, and drift back toward an immature-looking state rather than becoming exhausted, and that giving the mice IL-7 and IL-15 signals restores that protein and helps the cells mature again.
- **Why it matters**: It suggests a different reason for weak immune responses in tumors, namely loss of tissue-adapted differentiation rather than classic exhaustion, and points to a possible way to reverse it with cytokines that are already studied in immunotherapy. Whether this carries over to patients is not shown by the text alone, since the therapeutic evidence comes from mouse experiments.
- **Background needed**: - T cells are immune cells that recognize and kill threats; conventional T cells are the main type studied in cancer.
- Innate-like T cells sit between the fast, general immune system and the slower, targeted one, and often live in specific tissues such as the liver.
- T cell "exhaustion" is a well-known state in tumors where T cells stop working effectively.
- Znf683 (also called Hobit) is a transcription factor, a protein that switches genes on or off, needed for these cells to settle into liver tissue.
- Single-cell RNA-seq reads gene activity in individual cells; TCR-seq reads the receptor sequences that identify related T cell clones.
- Chromatin accessibility and enhancers describe how open and active regions of DNA are for gene control.
- IL-7 and IL-15 are signaling proteins (cytokines) that support T cell survival and growth.
- Lineage tracing uses fluorescent markers to follow where cells come from and how they change over time. · level: research-level

<details><summary>Original abstract</summary>

Innate-like T cells (ILTCs) are specialized T cell subsets that bridge innate and adaptive immunity, yet their therapeutic potential in cancer immunotherapy remains largely unexplored compared with conventional T cells. By integrating single-cell RNA-seq and TCR-seq data from liver metastases (LvMet) of patients with colorectal cancer, we show that tumor-infiltrating ILTCs deviate from the classical exhaustion paradigm of conventional T cells: rather than becoming exhausted, they adopt a naive-like phenotype. Differential gene expression analysis, combined with fluorescent lineage tracing in a mouse model of LvMet, identified Znf683 (Hobit), a zinc-finger transcription factor essential for liver ILTC differentiation, whose downregulation is associated with ILTC dedifferentiation in the metastatic microenvironment. Mechanistically, Znf683 remodels the enhancer landscape and restricts chromatin accessibility at naive-associated loci, thereby enforcing ILTC differentiation and tissue residency. We further show that in vivo administration of IL-7 and IL-15 markedly restores Znf683 expression in LvMet-infiltrating ILTCs, whereas genetic ablation of Znf683 largely abolishes the ability of IL-7/IL-15 to promote ILTC differentiation. Collectively, our findings identify Znf683 downregulation as a central defect in tumor-infiltrating ILTCs and demonstrate that restoring Znf683 through IL-7/IL-15 therapy couples ILTC differentiation with immune surveillance to restrict LvMet.

</details>

### [ACTIVE SUPER-ENHANCERS RELATED GENES PROFILING FOR THE IDENTIFICATION OF KEY ACTORS OF OSTEOSARCOMA METASTATIC DISSEMINATION](https://www.biorxiv.org/content/10.64898/2026.11.25.769090v1)
*Lavaud, M.; Tesfaye, R. A.; Charrier, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.25.769090 v1 · relevance 0.06

- **In one sentence**: ChIP-seq profiling of the active enhancer mark H3K27ac in osteosarcoma samples groups tumours into two clusters that track metastatic capacity, and combined knockdown of three super-enhancer-linked genes is reported to affect metastatic behaviour in vitro.
- **In plain words**: This study looks at osteosarcoma, the most common primary bone cancer, and asks why some tumours spread to other parts of the body while others do not. The researchers mapped marked regions of switched-on DNA control elements in tumour samples and found that the pattern sorts the samples into two groups that match how metastatic they were. They then pointed to three nearby genes that were more active in the metastatic samples.
- **Why it matters**: Spreading (metastasis) is what makes many bone cancers hard to treat, so candidate targets that control it are of interest. The text reports that lowering any one of the three genes alone did not reduce metastatic behaviour in cell lines, but lowering all three together did; this is a laboratory result and has not been tested in patients, and the text does not give the size of the effects.
- **Background needed**: - Osteosarcoma: a malignant cancer of bone, most common in young people.
- Metastasis: spread of cancer cells from the original tumour to distant organs.
- Enhancer: a stretch of DNA that boosts how strongly nearby genes are switched on; H3K27ac is a chemical tag that marks active enhancers.
- Super-enhancer: an unusually large, densely packed cluster of enhancers that drives strong expression of key genes, especially those defining a cell's identity.
- ChIP-seq: a method to find where a given tag sits on DNA across the genome.
- RNA-seq: a method that measures how much of each gene's message is present in a sample.
- Topologically associated domain (TAD): a neighbourhood of DNA within which enhancers and genes tend to interact.
- Knockdown: experimentally reducing a gene's activity to see what it does.
- In vitro: experiments done in cultured cells rather than in living animals or people. · level: research-level

<details><summary>Original abstract</summary>

We performed chromatin-immunoprecipitation coupled with sequencing (ChIP-Seq) against H3K27ac, a hallmark of active enhancers, on different osteosarcoma samples. Analysis of these generated datasets highlights distinct profiles of active super-enhancers (SEs), separating the osteosarcoma samples into two groups. This clustering of samples coincides with their metastatic capacities. Through RNA-Sequencing (RNA-Seq) data sets, we identified overexpressed target genes of active SEs, enclosed in their domains of action (Topologically Associated Domains), in metastatic samples. With the support of the literature, we highlight three genes that may play a crucial role in osteosarcoma metastatic evolution. Individual down expressions of these genes do not impair metastatic capacities of osteosarcoma cell lines in vitro, as opposed to the inhibition of the three identified genes simultaneously. Thus, through the study of the epigenome of various osteosarcoma samples, we highlighted that active SEs related genes can dictate tumour cells behaviour like their metastatic capacities. This is consistent with the observations of our peers demonstrating a crucial function of SEs in influencing cells fate, whether physiological or pathological. With this strategy, we dust off new robust therapeutic targets to fight against osteosarcoma, the most frequent malignant primary bone tumour.

</details>

## Ecology and evolution

### [Assembling the ant tree of life through scalable phylogenetic synthesis](https://www.biorxiv.org/content/10.64898/2026.11.30.768892v1)
*Perochon, E.; Bertelsmeier, C.; Borowiec, M. L.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.768892 v1 · relevance 0.10

- **In one sentence**: The paper builds a large, updatable species-level family tree for ants (4,345 tips, about 29.9% of described species) by combining a genus-level dated tree with species-level studies through a grafting-plus-supertree strategy, and releases R tools (MacroPhyloMaker) to reproduce it.
- **In plain words**: Scientists studying how living things diversified need family trees that show how species are related and when they split apart. This paper assembles the most complete such tree for ants to date, covering about 30% of known ant species, by stitching together a broad genus-level tree with detailed studies of individual groups. The authors also publish the online tree and software so the tree can be updated as new genetic data arrive.
- **Why it matters**: A current, reproducible tree gives ecologists and evolutionary biologists a shared base for comparing traits such as behavior, diet, or habitat across ants, and the approach may also apply to other groups. The text describes the resource and its tools but does not report downstream findings, so its practical value will depend on how widely it is used.
- **Background needed**: - Phylogeny: a branching diagram showing evolutionary relationships among species, often with estimated dates (a "chronogram").
- Tips: the end points of a tree, each representing one species or genus.
- Genus: a group of closely related species; a genus-level tree uses one representative per genus.
- Grafting and supertree methods: ways of combining smaller trees into one larger tree when no single dataset covers all species.
- Macrophylogeny: a very large tree spanning many species, used for broad comparative studies.
- Ants: a highly diverse insect family, with many independent shifts in body form, behavior, and ecology, making them useful for studying how diversity arises. · level: intermediate

<details><summary>Original abstract</summary>

Understanding the history of biological diversification requires comprehensive and up-to-date species-level phylogenies, but assembling them remains a bottleneck. Ants are an exceptional model for evolutionary biology, combining extraordinary species diversity with repeated evolutionary transitions in morphology, behavior, and ecology, thereby providing unparalleled opportunities to investigate the origins and drivers of biodiversity. Meanwhile, rapid accumulation of phylogenetic data for ants is quickly rendering existing family-wide phylogenies incomplete. A reproducible and continually updated ant macrophylogeny would provide valuable resources for ecologists and evolutionary biologists. To achieve that, we constructed a complete genus-level chronogram and integrated it with species-level studies to produce the most comprehensive phylogeny of ants to date, containing 4,345 tips (ca. 29.9% of ant species) and assembled using a novel strategy combining advantages of grafting and supertree approaches. We use it to assess taxonomic and geographic biases in ant phylogenetic studies and outline future directions in this area. We also provide user-friendly R tools to reproduce and apply our workflow. The result is a continually updatable phylogenetic resource for a major clade, which we make available online (https://ant-tree.org/) along with a general macrophylogeny synthesis pipeline (MacroPhyloMaker). Taken together, these resources will facilitate comparative biology research in ants and other taxa.

</details>

### [Could allometric constraints on fertility explain the Great Silence?](https://www.biorxiv.org/content/10.64898/2026.11.26.769409v1)
*Bauch, C. T.* · `ecology` · bioRxiv doi:10.64898/2026.11.26.769409 v1 · relevance 0.10

- **In one sentence**: A theoretical paper proposing that a power-law scaling of fertility with energy use, extended from small mammals to nations, could constrain how fast extraterrestrial or human civilizations grow toward Kardashev Type 1 or Type 2 energy use, and could bear on the Fermi-style "Great Silence" question.
- **In plain words**: The paper asks whether a basic rule linking body size, energy use and birth rates could help explain why we have not detected signs of advanced alien civilizations. The authors take earlier findings that fertility drops as energy consumption rises, following a power law, and build a population model to test scenarios. They estimate that, under their assumptions, reaching the larger energy-use levels would require very long lifespans, from about 7,500 years in the best case for Earth-like aliens to effectively unlimited in the worst case.
- **Why it matters**: It tries to link an open question in the search for extraterrestrial intelligence with the human fertility decline, using one shared framework. Its value depends on whether the fertility-energy power law really reflects a fundamental biological constraint, which the text itself presents as an "if" and does not establish.
- **Background needed**: - Kardashev scale: Type 1 civilizations use the energy of a whole planet; Type 2 use the energy of a star. Higher types would be easier to detect at a distance.
- Allometry: how biological traits such as metabolic rate, lifespan and reproduction scale with body size, usually as power laws (y proportional to x raised to a fixed exponent).
- Power law: a relationship where one quantity changes as a fixed power of another, so doubling one multiplies the other by a constant factor.
- Fermi paradox / Great Silence: the puzzle that a large, old universe shows no obvious signs of other technological life.
- Technosignatures: detectable signs of technology, such as strong energy emissions.
- The paper is a model-based extrapolation; the text gives no direct data on alien life. · level: research-level

<details><summary>Original abstract</summary>

Despite decades of search in a vast and ancient universe, we have not detected any signs of extraterrestrial intelligence. On the Kardashev scale, a Type 1 civilization can harness the power of a planet, whereas a (more easily detected) Type 2 civilization can harness the power of a star. We hypothesize that allometric theory--the study of scaling properties that relate organism traits--may help explain part of this Great Silence: the absence of high-power technosignatures. We extrapolate from previous findings showing how fertility plummets with rising metabolic and extra-metabolic power consumption according to a power law, from the smallest mammals to modern countries. We also develop a population dynamic model to explore scenarios. If this power law reflects an allometric constraint, it offers not only an empirically grounded way to explore potential extraterrestrial population dynamics, but also to assess implications for humanity's fertility crisis and the likelihood that humans could reach Type 1. The models suggest that Earth-like extraterrestrials would require lifespans of 7,500 Earth years (best case) to infinite (worst case) to reach Type 2. Humans would need lifespans of 200 years (best case) to infinite (worst case) to reach Type 1. We also discuss how allometric scaling might be combined with direct planetary observations to bound the organismal traits of life on exoplanets. Relevance to earthly concerns is often rightly invoked as a rationale for doing space science. Allometric theory may provide a common framework for thinking about SETI, astrobiology, and Earthly concerns like the fertility crisis.

</details>

## Plant biology

### [Single-gene immune receptors confer made-to-order plant disease resistance](https://www.biorxiv.org/content/10.64898/2026.12.01.770624v1)
*Azcue, J. M.; Posbeyikian, A.; Toghani, A. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.01.770624 v1 · relevance 0.07

- **In one sentence**: The paper reports SOLO1, a conserved grass NLR immune receptor clade that can signal cell death alone in a eudicot, and shows that swapping its integrated domain for synthetic binders yields single-gene receptors with ligand-specific immunity and pathogen resistance.
- **In plain words**: Plants have immune sensors inside their cells that watch for invading microbes and trigger a self-destruct response to contain infection. Engineers want to repurpose these sensors so a crop can be made to resist a chosen pathogen, but current designs need two matched proteins working as a pair. This paper describes a single protein, SOLO1, found by combining computer structure prediction with lab screening, that can both detect a target and trigger cell death on its own.
- **Why it matters**: If a single gene can be redesigned to recognize a chosen pathogen signal, it could be simpler to breed or engineer into crops than two-gene systems. The text only reports results in lab and model-plant settings and does not show field performance, so its practical value is still unproven.
- **Background needed**: - Plant NLRs (nucleotide-binding leucine-rich repeat proteins) are intracellular immune receptors that detect pathogen molecules and trigger defense, often cell death.
- "Integrated domain" means an extra protein module fused onto a receptor that acts as a bait for pathogen effectors (virulence proteins the microbe injects into the plant).
- Current engineered systems usually pair a sensor with a separate helper NLR; this work aims at a single-gene alternative.
- Grasses (e.g., cereals) and eudicots (e.g., tobacco-type dicots) are major plant groups; "divergent eudicot" means a distantly related test species.
- AlphaFold 3 is an AI tool that predicts protein 3D structures from sequence.
- "Binders" are engineered molecules that stick tightly to a specific target, here a fluorescent protein or a fungal effector. · level: research-level

<details><summary>Original abstract</summary>

Engineering plant intracellular immune receptors with custom binding domains offers a route to made-to-order crop disease resistance. However, existing fusions rely on receptor pairs: a sensor detecting pathogen effectors and a compatible helper executing immunity. We combined AlphaFold 3 modeling with functional screening to discover SOLO1, a conserved grass nucleotide-binding leucine-rich repeat (NLR) clade with diverse integrated domains. SOLO1 can trigger cell death in a divergent eudicot without a partner NLR. Swapping its integrated domain for binders targeting a fluorescent protein or fungal effector yielded new-to-nature receptors conferring ligand-specific immunity and pathogen resistance. Thus, SOLO1 likely acts as a singleton that can sense effectors and execute immune cell death, extending the integrated domain model beyond receptor pairs and guiding discovery of crop-native single-gene scaffolds.

</details>

### [A chloroplast protein interactome reveals novel complexes and extensive cross-talk between metabolic pathways](https://www.biorxiv.org/content/10.64898/2026.12.01.770578v1)
*Wang, L.; Skanchy, S. K.; Singer, E. R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.01.770578 v1 · relevance 0.05

- **In one sentence**: A large affinity purification-mass spectrometry map of protein-protein interactions in Chlamydomonas reinhardtii chloroplasts (9,200 interactions among 3,371 proteins), used to assign uncharacterized proteins to pathways and test selected candidates such as RAIF1 and DSP6.
- **In plain words**: Chloroplasts are the green cell compartments where plants and algae capture sunlight and make sugars and other molecules. This paper maps which chloroplast proteins physically stick to one another, using a single-celled green alga as a model, and builds a resource of about 9,200 such links among roughly 3,400 proteins. The authors use this map to suggest roles for poorly understood proteins and to test two of them with mutants: RAIF1 is needed for normal levels of ATP synthase parts, and DSP6 helps keep the chlorophyll enzyme CHLH1 at normal levels under high light.
- **Why it matters**: Many chloroplast proteins have unknown functions, and a shared interaction map gives researchers a starting point for finding them and for understanding how pathways such as photosynthesis, carbon metabolism and pigment making are linked. The text presents the dataset as a resource for future work on chloroplast function and engineering; its practical impact beyond this study is not yet shown.
- **Background needed**: - Chloroplasts: organelles inside green cells that carry out photosynthesis and many other metabolic steps.
- Proteins often work in groups (complexes); knowing which proteins bind each other hints at what they do.
- Affinity purification-mass spectrometry: a method that pulls out one protein with its binding partners, then identifies those partners by weighing their fragments.
- Chlamydomonas reinhardtii: a small freshwater green alga widely used as a lab model for photosynthesis.
- Calvin-Benson cycle: the set of chloroplast reactions that fix carbon dioxide into sugar.
- Photosystem II and ATP synthase: protein machines in the photosynthetic membranes that capture light energy and make ATP.
- Chlorophyll, carotenoids and heme: pigments and related molecules made by chloroplast pathways.
- AlphaFold: an AI tool that predicts 3D protein structures, used here to check whether pairs of proteins plausibly bind.
- Native gels: gels that separate intact protein assemblies without breaking them apart, used to see complexes such as the proposed ~400 kDa glycolysis metabolon. · level: research-level

<details><summary>Original abstract</summary>

Chloroplasts perform photosynthesis and support diverse metabolic pathways, yet how their proteins are regulated and organized into complexes remains incompletely understood. Here, we present a chloroplast protein interactome comprising 9,200 interactions among 3,371 proteins, obtained by affinity purification-mass spectrometry in the model alga Chlamydomonas reinhardtii. The interactome assigns poorly characterized proteins to pathways and reveals unexpected connections between pathways, including a candidate regulator of Calvin-Benson cycle enzymes, a network of photosystem II biogenesis factors, links between ATP synthesis and carbon metabolism, and cross-talk between chlorophyll, carotenoid, and heme biosynthesis. AlphaFold modeling supports selected direct interactions, and native gels resolve a putative ~400-kDa chloroplast glycolysis metabolon. Mutant analysis shows that conserved RAIF1 is required for normal accumulation of ATP synthase subunits and that the putative phosphatase DSP6 maintains normal accumulation of the chlorophyll biosynthesis enzyme CHLH1 under high light. This resource opens new avenues for understanding and engineering chloroplast function.

</details>

## Bioengineering and synthetic biology

### [Compact synthetic promoters enable autonomous stress-sensing gene therapy circuits](https://www.biorxiv.org/content/10.64898/2026.12.01.769473v1)
*Guo, L. Y.; Situ, Y.; Wen, R. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.01.769473 v1 · relevance 0.14

- **In one sentence**: The authors engineer compact, shortened versions of the ER-stress-responsive CHOP promoter (synCHOP) to drive therapeutic transgenes only when cells are under injury-related stress, and test them in two mouse models of optic nerve injury, including a stress-inducible CRISPR activation extension.
- **In plain words**: Most gene therapies keep producing their therapeutic protein at a fixed level all the time, whether or not the tissue needs it. This paper builds a gene therapy that switches on only when cells experience stress, using a natural cellular stress-sensing switch. In mice with crushed optic nerves, the shortened switch versions protected nerve cells, with the best version (355 base pairs long) still working at least three months after injury.
- **Why it matters**: Making a therapy respond to the tissue's own distress signals, rather than running constantly, could reduce unneeded dosing of gene products and suit conditions that change over time. The text reports only mouse models of optic nerve injury, so its relevance to human disease is untested here; the authors describe broader potential but this is not established by the text.
- **Background needed**: - Gene therapy: delivering DNA into cells so they produce a useful protein.
- Promoter: a DNA segment that controls how strongly a gene is switched on.
- Constitutive expression: a gene that runs at a steady level all the time.
- Unfolded protein response (UPR): a cell's internal alarm system, triggered when misfolded proteins build up in the endoplasmic reticulum (a cell compartment that makes proteins).
- CHOP: a stress-linked gene whose promoter is activated by ER stress.
- Truncation and amplification: shortening a DNA switch and adding copies of its key binding sites to strengthen it.
- Optic nerve crush: a standard mouse model of traumatic injury to the nerve connecting the eye to the brain.
- CRISPR activation: using a modified CRISPR system to turn genes on rather than cut DNA; hyperdCas12a is a specific engineered version.
- Neuroprotection: keeping nerve cells alive after injury. · level: research-level

<details><summary>Original abstract</summary>

Conventional gene therapies rely on constitutive transgene expression, limiting their ability to adapt to dynamic disease states. Here, we develop a sense-and-respond gene therapy platform that harnesses the unfolded protein response (UPR) to couple therapeutic gene expression to endogenous cellular stress. Using the ER stress-responsive CHOP promoter, we achieve relatively quiescent basal expression but robust injury-induced transgene expression in vivo. Rational promoter engineering through systematic truncation, amplification of stress-responsive elements, and removal of an inhibitory upstream open reading frame yields compact synthetic CHOP promoters (synCHOP) with enhanced injury-inducible activity. SynCHOP-driven neuroprotection is demonstrated in two mouse models of traumatic optic neuropathy, with the 355-bp synCHOP-E1 variant sustaining therapeutic efficacy for at least three months following optic nerve crush. We extend this platform to stress-inducible CRISPR activation using hyperdCas12a. Together, these findings establish a modular framework for autonomous, disease-responsive gene therapies with potential applicability across disorders associated with UPR dysregulation.

</details>

### [Family-Specific Protein Language Model Fine-Tuning Enables the Generation of Functional PET-Degrading Enzymes](https://www.biorxiv.org/content/10.64898/2026.12.01.769756v1)
*Kolcak, O. F.; Ashley, B.; Erol, I. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.01.769756 v1 · relevance 0.06

- **In one sentence**: A family-specific protein language model, fine-tuned on about 47,000 putative PETase-family sequences, generated new PET hydrolase candidates, and one computationally generated enzyme (PETase B8) was shown experimentally to degrade polymeric PET at roughly wild-type IsPETase levels.
- **In plain words**: Plastic bottles are made from a material called PET, and some enzymes can break it down. This paper describes using an AI text-style model, trained on known plastic-eating enzyme sequences, to invent new enzyme sequences. Of the candidates the team selected and tested in the lab, one new enzyme could break down PET plastic, performing about as well as a known natural enzyme, though not as well as heavily engineered versions.
- **Why it matters**: Finding more plastic-degrading enzymes is a goal in plastic recycling, and this shows that AI-generated sequences can sometimes work, not just look plausible. The result is modest: one working enzyme that is weaker than engineered benchmarks, so it is best read as a proof of concept and a possible starting point for further engineering.
- **Background needed**: - PET (polyethylene terephthalate) is the plastic used in many drink bottles and textiles.
- PET hydrolases (PETases) are enzymes that cut PET into smaller molecules.
- IsPETase is a well-studied natural PET-degrading enzyme used as a reference point.
- Protein language models are AI models trained on protein sequences (strings of amino acid letters), analogous to text models trained on words; they can generate new sequences.
- Fine-tuning means further training a general model on a narrow dataset, here PETase-family sequences.
- Profile hidden Markov model (HMM) searches are statistical sequence-matching tools used to collect related sequences.
- The text gives limited detail on testing conditions and the number of candidates tested. · level: research-level

<details><summary>Original abstract</summary>

The discovery and engineering of polyethylene terephthalate (PET)-degrading enzymes are constrained by the limited diversity of experimentally characterized PET hydrolases and the vast protein sequence space available for exploration. Here, we present a family-specific protein language model (PLM) framework for generating novel PET hydrolase sequences. We curate a dataset of 47,387 putative PETase-family sequences through profile hidden Markov model searches against CureCraft Atlas v1 and use these sequences to fine-tune the 151-million-parameter ProGen2-small model. A multi-stage computational filtering strategy prioritizes generated candidates for experimental characterization. Experimental characterization identifies a sequence-distinct, computationally generated enzyme capable of hydrolyzing polymeric PET, with activity comparable to wild-type IsPETase under the tested conditions, although lower than that of established engineered PET hydrolases. These findings demonstrate the potential of family-specific generative modeling to produce functional PET-degrading enzymes beyond naturally occurring sequences. Our framework thus offers a complementary strategy for exploring PET hydrolase sequence diversity, with PETase B8 providing an experimentally validated starting point for further enzyme engineering and optimization.

</details>

## Mathematical biology (arXiv)

### [A Biological Reinterpretation of Next-Generation Elasticity: The Most Frequent Life Histories in Generational Cycles](https://arxiv.org/abs/2612.05471)
*Ryo Oizumi* · `q-bio.PE` · arXiv:2612.05471v1 · relevance 0.10

- **In one sentence**: The paper gives a genealogical (ancestry-based) interpretation of next-generation elasticity, showing it equals the expected number of occurrences of a life history within a generational cycle divided by the mean recurrence generation, and applies this to internal migration across Japan's 47 prefectures in 2010, 2015 and 2020.
- **In plain words**: The paper asks which patterns of moving between places, and of being born and reproducing, are most responsible for keeping a population going across generations. The authors show that a standard measure of how much each part of a population matters to its long-term growth can be read as how often a particular life pattern shows up in the ancestry chain that links one generation to the next. They test this on internal migration between Japan's 47 prefectures.
- **Why it matters**: The work connects a formal sensitivity measure from population models to a concrete, countable idea about ancestry, which may help ecologists and demographers think about populations in terms of life-history frequencies, not just head counts. The text reports that the most populous region, the region with the shortest mean recurrence generation, and the region with the most frequent life history need not be the same, but it does not show how broadly this applies beyond the Japanese migration case.
- **Background needed**: - Population matrix models: tables describing how individuals in different states (for example, places of residence) move, survive and reproduce each time step.
- Next-generation matrix: a matrix counting how many new individuals in one state come from individuals in another state in one generation; its spectral radius (dominant growth rate) governs long-term growth.
- Elasticity: how much the growth rate changes when a matrix entry changes slightly; it shows which transitions matter most.
- Stable population distribution and reproductive values: the long-run share of individuals in each state, and each state's relative contribution to future population.
- Mean recurrence generation: the average number of generations before a lineage returns to a given state.
- First-return decomposition: splitting a cycle into the segment up to the first return to a reference state, a standard tool in Markov chain theory.
- Life history here means a pathway of states an ancestral lineage passes through across generations. · level: research-level

<details><summary>Original abstract</summary>

Understanding how individual life histories collectively shape the long-term structure of populations is a fundamental problem in population biology. In this study, we establish a biological interpretation of the elasticity of the spectral radius of the next-generation matrix through the genealogical structure of stable populations. Each element of the next-generation matrix characterizes a life history connecting the initial states of two successive generations. By combining genealogical representations of the stable population distribution and reproductive values with the first-return decomposition, we demonstrate that next-generation elasticity equals the expected number of occurrences of a life history within a generational cycle divided by the mean recurrence generation. Although the expected number of occurrences depends on the reference state, this relative frequency is independent of that state, allowing us to identify the most frequent life histories constituting generational cycles. An application to internal migration among the 47 prefectures of Japan in 2010, 2015, and 2020 reveals that the state with the largest stable population, the state with the shortest mean recurrence generation, and the state associated with the most frequent life history need not coincide. Furthermore, differences in mean recurrence generations give rise to substantial differences in the expected extent of genealogical connections across regions. These findings provide a theoretical basis for understanding population dynamics not only in terms of the abundance and distribution of individuals but also in terms of the frequencies of the life histories through which populations are reproduced across generations.

</details>

### [Climate-driven agent-based scenario modeling of Puccinia menthae epidemics in oregano-growing areas of northern Chile](https://arxiv.org/abs/2612.04700)
*Nicol\'as S\'aez* · `q-bio.PE` · arXiv:2612.04700v1 · relevance 0.07

- **In one sentence**: A spatial stochastic SEI agent-based model of Puccinia menthae (oregano rust) in three northern Chilean localities, driven by 2020–2024 temperature and humidity records, with a 36-setting sensitivity sweep and Monte Carlo replicate-convergence analysis.
- **In plain words**: Rust fungi can damage oregano crops, but it is unclear how local weather affects how such a disease spreads in northern Chile. The authors built a computer simulation of a fungal outbreak on a grid of plants, using weather records from three villages, and ran many scenarios to compare them. The results are exploratory comparisons, not forecasts, and the paper says the fungus has not been confirmed in Chile.
- **Why it matters**: It offers a transparent, weather-linked way to explore how a crop disease might behave in a dry, high-altitude farming region, which could help plan field monitoring. Its usefulness depends on field validation, which the authors say is still needed.
- **Background needed**: - Rust fungi: plant pathogens that form rusty spore powder on leaves and can reduce crop yield.
- Agent-based model: a simulation where each individual (here, a plant) follows simple rules, and outbreaks emerge from many interactions.
- SEI model: a standard epidemic structure with susceptible, exposed (infected but not yet infectious), and infectious stages.
- Lattice: a regular grid of cells standing in for plant locations; spread depends on distance between plants.
- Monte Carlo replicates: repeating a random simulation many times to see the range of likely outcomes.
- Sensitivity sweep: varying key settings to see which

<details><summary>Original abstract</summary>

Rust fungi may affect oregano (Origanum vulgare) production in northern Chile, but climatic influences on local epidemic spread remain uncertain. We present a spatial stochastic susceptible-exposed-infectious agent-based model for exploratory Puccinia menthae scenarios in Socoroma, Ticnamar, and Chapiquina. Daily observations from the Chilean Meteorological Directorate (2020-2024) yielded 1,672 days with simultaneous quality-controlled temperature and relative-humidity records at all three stations (91.5% coverage). The model represents plants on a 50 x 50 lattice and combines temperature suitability, meteorological moisture proxies, distance-weighted infectious exposure, and temperature-dependent latency. In a 100-day 2021 benchmark (100 Monte Carlo replicates per locality), mean infectious plants on day 100 were 74.8 in Chapiquina, 71.4 in Socoroma, and 66.4 in Ticnamar, with overlapping simulation intervals. A 36-setting sensitivity sweep (2,160 simulations) identified transmission intensity and dispersal scale as major drivers of cumulative incidence. Chapiquina had the highest mean cumulative incidence in 30 of 36 settings, but paired bootstrap supported its lead at the 95% level in only 18 settings (7 under independent resampling). A separate Monte Carlo convergence study comprised 10,500 simulations across seven representative settings and indicated that 20 replicates may be insufficient for stable locality rankings. These outputs are scenario comparisons, not calibrated disease forecasts or evidence of confirmed P. menthae occurrence in Chile. Field confirmation of pathogen identity and measurements of leaf wetness, transmission, and dispersal are needed for validation.

</details>

## Epidemiology

### [Perinatal Depression as a Distinct Genetic Entity: exploration of genetic architecture, pathways and polygenic prediction independent of major depression in females](https://www.medrxiv.org/content/10.64898/2026.12.04.26368182v1)
*Shahisavandi, M.; Hermans, A. P. C.; Hillegers, M. H. J. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26368182 v1 · relevance 0.05

- **In one sentence**: Genetic analysis of postpartum depression (PPD) using summary statistics from GWAS, comparing it with female-stratified major depressive disorder (MDD) via LDSC, MiXeR and genomic structural equation modelling, then testing a PPD-unique polygenic score in the Generation R cohort.
- **In plain words**: This paper asks whether depression that starts after childbirth has its own genetic roots or is just a form of ordinary major depression. The researchers compared large gene-wide datasets for postpartum depression and general depression in women, split the shared and unique genetic signals, and tested a risk score built from the unique part in a cohort of about 4,370 mothers. They report that the two conditions overlap substantially but are not identical.
- **Why it matters**: Perinatal depression affects many new mothers and is often treated as a subtype of general depression, so evidence for distinct genetic causes could matter for risk prediction and treatment research. The text reports a modest extra predictive value from the PPD-unique score, and its real-world significance depends on replication and on the validity of the summary statistics used.
- **Background needed**: - GWAS (genome-wide association study): scans of many people's DNA to find common variants linked to a trait.
- SNP: a single-letter variation in DNA; rs11176810 is one such variant named in the paper.
- Genetic correlation (rg): how similar two traits' genetic signals are, from -1 to 1.
- LDSC and MiXeR: statistical tools that estimate shared genetic signal between traits; MiXeR also estimates how many variants are specific to each trait (Dice score summarizes overlap).
- Genomic structural equation modelling: a method that splits shared and unique genetic factors across traits.
- Polygenic score (PGS): a sum of many small genetic effects used to estimate an individual's risk.
- Generation R: a Dutch birth cohort study that followed mothers' depressive symptoms over the perinatal period.
- Perinatal depression: depression during pregnancy or the first year after birth; postpartum depression is the post-birth part. · level: research-level

<details><summary>Original abstract</summary>

Background While perinatal depression is mainly defined as a subtype of major depressive disorder (MDD), its onset alongside perinatal hormonal, immune, and psychological fluctuations raises questions about its distinct psychopathology. We aimed to disentangle the genetic liability unique to perinatal depression from that shared with MDD, characterize its genetic architecture and polygenic pathways, and develop a perinatal-specific polygenic score (PGS). Methods We used GWAS summary statistics for postpartum depression (PPD) and a female stratified MDD GWAS to characterize genome-wide genetic overlap between PPD and MDD by link-age disequilibrium score regression (LDSC) and MiXeR. Genomic structural equation modelling (gSEM) partitioned PPD into 'MDD shared' and 'PPD unique' genetic factors linked to individual SNPs. Tissue and biological pathway enrichment analyses were performed for each factor. Finally, PGS derived from these factors were evaluated in the Generation R Study (N=4370 mothers) to predict maternal depressive symptom trajectories in the perinatal period. Results Using MiXeR we found less extensive overlap between PPD and MDDfemale (rg = 0.81; Dice = 79.1%) compared to LDSC (rg=0.99), with about 34.6% of variants estimated to be PPD specific. The PPDunique factor was genome-wide significantly associated with the SNP rs11176810 (12:68017195:C >T, p = 4.21 * 10-) and enriched in immune related pathways. A PGS for PPDunique provided additional explanatory value beyond the MDDshared PGS. Conclusion PND genetics overlap with MDD but also display distinct genetic and biological features, suggesting a partially independent etiology and highlighting the need for PND-specific genetic research, risk prediction, and targeted treatment development.

</details>

### [Why is dengue unevenly distributed across Brazil? Socio-ecological determinants of municipality-level transmission patterns.](https://www.medrxiv.org/content/10.64898/2026.11.30.26369295v1)
*de Almeida, I. F.; Lana, R. M.; Araujo, E. C. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.11.30.26369295 v1 · relevance 0.05

- **In one sentence**: Using municipal dengue notification time series for all 5,570 Brazilian municipalities, this paper classifies transmission patterns via K-means clustering for 2010–2016 and 2017–2022 and uses binomial logistic regression to identify factors linked to continuous transmission.
- **In plain words**: Dengue is a mosquito-borne viral illness, and in Brazil it hits some towns hard and leaves others almost untouched. The authors looked at reported dengue cases in every Brazilian municipality over two periods and grouped towns by how their outbreaks behaved, such as whether cases were occasional, came in waves, or persisted year-round. They then checked which climate, ecological, and social factors were linked to towns having cases continuously.
- **Why it matters**: Knowing which towns are moving toward longer or more intense transmission could help health officials target surveillance and mosquito control where they are most needed. The text reports that previous transmission history was the strongest predictor in 2017–2022, but the link to a specific policy outcome is not shown in the excerpt.
- **Background needed**: - Dengue is spread by Aedes mosquitoes; it causes fever and can become severe.
- Notification data are case reports submitted to health authorities, so they depend on testing and reporting.
- Municipality = a local government area, the unit used here.
- K-means clustering is an automated method that groups items with similar profiles.
- Binomial logistic regression estimates how factors relate to the odds of a yes/no outcome (here, continuous transmission).
- Epidemic = a sharp surge in cases; endemic/persistent = cases present over long stretches.
- The two periods are compared to see whether town-level patterns changed over time. · level: research-level

<details><summary>Original abstract</summary>

Dengue transmission in Brazil is highly heterogeneous across space and time, shaped by complex interactions among environmental, social, demographic, and epidemiological factors. We aimed to classify dengue transmission patterns across Brazil, characterize changes in these patterns between 2010-2016 and 2017-2022, and identify ecological and social factors related to the odds of continuous transmission in both periods. We analyzed dengue notification data for all 5,570 Brazilian municipalities together with ecological, climatic, demographic, and social indicators. Epidemiological descriptors capturing peak magnitude and timing, duration of periods with and without reported cases, seasonality, and mean incidence were extracted from dengue notification time series at municipal level. K-means clustering was applied independently to each study period to identify municipalities with similar transmission dynamics and binomial logistic regression models were used to examine factors related to the odds of continuous transmission. Five transmission patterns were identified among Brazilian municipalities: no-detected transmission (2010-2016 period: 5.1%; 2017-2022 period: 2.7%), episodic (30.9%, 3.1%), episodic/epidemic (52.2%, 50.6%), epidemic (11.5%, 13%), and persistent transmission (0.2%, 0.6%). The estimated effects of climatic and ecological factors on the odds of continuous transmission varied between periods, while previous transmission history emerged as a major predictor of continuous transmission in 2017-2022 . Similar transmission patterns were identified in both periods, with 69.9% of municipalities remaining in the same category, 17.5% shifting toward higher-persistence transmission patterns, and 12.6% shifting toward lower-persistence patterns. These findings show that dengue dynamics in Brazil involves both geographic spread and changes in transmission patterns within municipalities. Monitoring transmission trajectories through this classification protocol alongside demographic, ecological, and epidemiological characteristics may contribute to identify areas undergoing transmission intensification and support more territorially targeted surveillance and control strategies.

</details>

## Infectious diseases

### [Determining the antiviral effect of combination therapy for chronic hepatitis B virus infection from clinical data](https://www.medrxiv.org/content/10.64898/2026.12.01.26369399v1)
*Cassidy, T.; Belluccini, G.; Iyaniwura, S. A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369399 v1 · relevance 0.06

- **In one sentence**: A multiscale viral dynamics model shows how circulating HBV RNA and DNA declines under combination therapy (a nucleos(t)ide analogue plus a pgRNA-targeting drug) separately reflect the effects of each drug, including when the two drugs interact.
- **In plain words**: Chronic hepatitis B is a long-term liver infection that current drugs keep under control but rarely cure, so patients usually need lifelong treatment. This paper uses a mathematical model of how the virus behaves inside liver cells and in the blood to ask what blood measurements can reveal about how well a combination of two drug types is working. The authors report that the early decline in viral RNA mainly reflects the newer drug's effect, while the decline in viral DNA reflects the combined effect of both drugs.
- **Why it matters**: Combination treatments are a leading idea for finding a path toward ending hepatitis B treatment, so tools that let trial data show how much each drug contributes could help design and judge such trials. The text does not show how these results would translate into clinical practice, so that link remains untested here.
- **Background needed**: - Hepatitis B (HBV) is a virus that infects the liver and can lead to cirrhosis and liver cancer.
- Current drugs (nucleos(t)ide analogues) slow virus production but usually do not clear the viral genetic template from infected cells, so the virus tends to rebound if treatment stops.
- pgRNA (pregenomic RNA) is an intermediate molecule the virus uses to make new copies of its DNA; drugs that block it are candidates to pair with existing treatments.
- Viral dynamics models are mathematical models that describe how viral levels in the blood change over time under treatment.
- A drug-drug interaction means the combined effect of two drugs differs from simply adding their separate effects.
- Clinical trial simulations are computer experiments that test how a model's predictions match trial-like data. · level: research-level

<details><summary>Original abstract</summary>

Chronic hepatitis B virus (HBV) infection is a leading cause of liver cirrhosis and hepatocellular carcinoma. While existing treatments inhibit virus production and drive viral decline, usually they do not clear the viral genomic template from infected cells and viral rebound typically occurs following treatment interruption. As a result, treatment for chronic HBV is currently lifelong and there is a need for new treatment options. Many of these treatment modalities disrupt the production of encapsidated pregenomic RNA (pgRNA) and are natural combination partners for clinically approved nucleos(t)ide analogues (NAs). Here, we use a multiscale viral dynamics model to determine how circulating HBV RNA and HBV DNA dynamics reflect the antiviral effects of combination treatment with an NA and a pgRNA-targeting treatment. We show with analytical approximations that the decline in HBV RNA before the final phase of decay reflects the pgRNA-targeting effectiveness while the corresponding decline in HBV DNA reflects the combined antiviral effects. We next obtain equivalent results for combination therapies that exhibit drug-drug interactions. We verify these results with extensive clinical trial simulations and leverage this mechanistic understanding using a simple phenomenological model to efficiently estimate the effectiveness of both treatment modalities. These results illustrate how different circulating biomarkers can give complementary insight into combination antiviral therapy.

</details>

### [Host-community turnover tracks clearance of the non-van antibiotic resistome across the oxic-to-methanogenic transition in two full-scale anaerobic digesters](https://www.medrxiv.org/content/10.64898/2026.12.01.26369366v1)
*Manna, B.; Wang, M.; Singhal, N.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369366 v1 · relevance 0.06

- **In one sentence**: Across four stages in two full-scale hospital-effluent sludge digesters, the authors tie antibiotic resistance gene loss to community turnover as electron acceptors shift from oxygen to methane-producing conditions, and find that mobile genetic context did not predict removal.
- **In plain words**: Sewage sludge from hospitals can carry antibiotic resistance genes onto farmland, and anaerobic digesters (large sealed tanks where microbes break sludge down without oxygen) are meant to reduce them. This study followed two real plants and asked why resistance genes disappear: because the microbes carrying them are replaced, or because the genes stop travelling on mobile DNA. The authors found that most of the loss came from the microbial community being replaced, with many resistance genes sitting in genera that washed out.
- **Background needed**: - Antibiotic resistance genes (ARGs): DNA sequences that let bacteria survive antibiotics.
- Anaerobic digestion: treatment of sludge in oxygen-free tanks, producing methane; it is the last biological step before sludge is spread on land.
- Terminal electron acceptor: the molecule microbes use to release energy when breaking down food (oxygen, nitrate, sulfate, or carbon dioxide for methane production); which one is available determines which microbes can thrive.
- Metagenomics: sequencing all DNA in a sample to identify which organisms and genes are present.
- Mobile genetic elements: DNA pieces such as plasmids that can move genes between bacteria.
- 16S rRNA gene copies: a standard marker used to estimate total bacterial abundance, used here to normalise resistance gene counts.
- Van cluster and glycopeptide resistance: vancomycin-type resistance requires a complete operon (a set of genes working together); partial clusters may not confer resistance.
- Genus: a taxonomic group of related bacteria (e.g., Escherichia, Acinetobacter). · level: research-level

<details><summary>Original abstract</summary>

Anaerobic digestion is the last biological barrier before sewage sludge reaches farmland, so how completely it removes antibiotic resistance genes (ARGs) determines what that land receives. Digestion lowers ARG abundance, but earlier work linked community change to resistome loss by correlation, so host-community turnover and mobile genetic element association have never been separated. Because the available terminal electron acceptor decides which organisms can conserve energy, we treated the oxic-to-methanogenic transition as a filter on host physiology, predicting that resistance genes leave as passengers on the organisms it excludes. Across four stages in two full-scale plants receiving hospital effluent, we tracked electron acceptors, community composition, ARGs against CARD and mobile context in shotgun metagenomes. Redox fell as a step change in both plants, oxygen respiration dropping from about one third upstream to 12.6 and 14.4% as the methanogenic tier rose above 70%. Lineage replacement accounted for roughly two thirds of that shift, and 88 to 95% of the host-assignable resistome sat in washed-out genera, led by Acinetobacter, Escherichia, Aeromonas and Pseudomonas. Mobile context predicted removal in neither plant, the association disappearing under abundance matching and changing sign under restriction. ARG abundance fell to under a third of its hospital-effluent value, yet per 16S rRNA gene copy only the non-van resistome declined, because van cluster genes in the surviving anaerobes are three quarters of the residue and confer no glycopeptide resistance without the complete operon. Surveillance that counts them as retained resistance will report persistence in sludge the digester has cleared.

</details>

## Public and global health

### [Successive and transient states with unique microbial and host signatures underlie CPE decolonization and global gut microbiome recovery](https://www.medrxiv.org/content/10.64898/2026.12.02.26369364v1)
*Gounot, J.-S. E. E.; On, Y. Y.; Pohan, C. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.02.26369364 v1 · relevance 0.05

- **In one sentence**: Analysis of about 800 longitudinal stool metagenomes from people colonized with carbapenemase-producing Enterobacterales (CPE) maps successive microbiome recovery states linked to spontaneous CPE clearance, validated across 4,834 global metagenomes.
- **In plain words**: Some people carry drug-resistant gut bacteria that resist last-resort antibiotics, and sometimes these bacteria disappear on their own. This study followed gut bacterial communities over time in people with and without these resistant bacteria and sorted their recovery into a series of distinct stages. It found that the stage a person is in predicts how likely they are to clear the bacteria, and that a group of bacteria including Blautia, linked to lower gut inflammation, is tied to later, more stable recovery.
- **Why it matters**: Clearing these resistant bacteria from the gut is a hard problem in hospitals, and the work suggests that the state of the whole gut community, not just the target bacteria, shapes whether clearance happens. The link to inflammation and Blautia-associated compounds is a hypothesis the text suggests, not something shown to cause clearance, so its value for treatment design remains to be tested.
- **Background needed**: - CPE: gut bacteria (mainly Enterobacterales such as Klebsiella pneumoniae) that make enzymes called carbapenemases, which break down carbapenem antibiotics, the drugs of last resort.
- Colonization vs. infection: carrying a bacterium in the gut without illness; "decolonization" means it is cleared.
- Metagenomics: sequencing all DNA in a stool sample to identify which microbes are present and what functions they carry.
- Gut microbiome diversity: the variety of bacterial species in the gut; higher diversity is generally associated with a healthier gut.
- Gut inflammation: immune activity in the gut lining, measured here as a marker in stool.
- Polyamines: small molecules made by gut bacteria that can influence host inflammation.
- Blautia: a genus of gut bacteria commonly found in healthy guts. · level: research-level

<details><summary>Original abstract</summary>

Carbapenemase-producing Enterobacterales (CPE) are a critical-priority threat to global healthcare, combining increasing resistance to last-resort carbapenem antibiotics with rapid dissemination across gut commensals. Despite intensive efforts to develop decolonization strategies, how CPE carriage resolves spontaneously in the human gut remains undefined, leaving a gap with important translational implications. Using nearly 800 longitudinally sampled stool metagenomes from individuals with well-documented colonization status for CPE, we describe here how CPE clearance tracks gut microbiome recovery. This analysis reveals a microbiome recovery network with distinct trajectories and comprising multiple successive states, each defined by unique microbial compositions, functional profiles, and host-associated signatures. Although high gut microbiome diversity is rapidly re-established during early recovery states, we show that only the stable endpoint states in these trajectories have high CPE decolonization rates. Conversely, intermediate states account for a disproportionate share of samples from individuals with long-term colonization and show significantly elevated gut inflammation levels. Using this framework, we identified a microbial guild associated with K. pneumoniae decolonization and gut microbiome recovery, characterized by a high prevalence of Blautia species. Functional analyses highlighted anti-inflammatory polyamines as a hallmark of later stages of recovery associated with Blautia species, indicative of bacterial contributions to modulating host inflammation and enabling stable states with resistance to CPE colonization. Expanding our recovery trajectories analysis to a global set of 4,834 metagenomes validated the ubiquity of these recovery stages across cohorts and conditions, and further identified microbial taxa and functions associated with stable states. Together, these findings provide a comprehensive view of gut microbiome dynamics and recovery underlying CPE decolonization, underscoring the need to consider both microbial ecology and host factors when designing interventions promoting AMR decolonization.

</details>

### [Inequities in health service and screening uptake among UK healthcare workers: a cross-sectional analysis](https://www.medrxiv.org/content/10.64898/2026.11.30.26369261v1)
*Martin, C. A.; Owen, J.; Guyatt, A. L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.11.30.26369261 v1 · relevance 0.04

- **In one sentence**: A cross-sectional analysis of UK healthcare workers in the UKREACH cohort (9,118 staff, November 2024 to April 2025) examining how use of occupational health, preventative health and cancer screening services varies by occupation, ethnicity and migration status.
- **In plain words**: This study asks whether healthcare workers in the UK use the health services available to them, such as occupational health and preventative checks, and whether this differs by job, ethnic background, or whether someone was born in the UK or overseas. Using survey responses from over 9,000 staff, the researchers found that overseas-born staff of White, Asian and Black backgrounds were less likely than UK-born White staff to report using any healthcare service. Asian staff, both UK-born and overseas-born, were also less likely to report cervical or bowel cancer screening.
- **Why it matters**: Healthcare workers are expected to look after their own health, so gaps in their use of services matter for both them and the services that rely on them. The authors say the gaps could reflect differences in need, eligibility, awareness or structural barriers, and the study cannot tell these apart, so it is best read as a prompt for further investigation.
- **Background needed**: - UKREACH is a UK study following healthcare workers to understand ethnicity and COVID-19 outcomes; this paper uses its sixth survey wave.
- Occupational health services: workplace-based support for staff health, such as checks, advice and referrals.
- Cross-sectional analysis: data collected at one point in time (here, over a six-month window), so it shows associations rather than cause and effect.
- Odds ratio (aOR, adjusted odds ratio): how much more or less likely a group is to report an outcome compared with a reference group, after accounting for other factors. A value below 1 means lower odds; 95% CI gives the range of likely values.
- Cervical and bowel cancer screening: routine tests offered by the NHS to detect these cancers early.
- Median age 39 (IQR 30-52) describes the middle of the age range, with the interquartile range showing the spread of the middle half. · level: intermediate

<details><summary>Original abstract</summary>

Background: Occupational and preventative health services can support workforce wellbeing, but there is limited information on whether healthcare workers (HCWs) use these services. We examined whether use of occupational and preventative health services varied by occupation, ethnicity and migration status among UK HCWs. Methods: Cross-sectional analysis of data from the sixth wave of The United Kingdom Research study into Ethnicity and COVID-19 outcomes in Healthcare workers (UKREACH) (November 2024 to April 2025). Findings: Our sample of 9,118 HCWs was predominantly female (73.6%), with a median age of 39 years (IQR: 30-52). Approximately one-third (35.8%) were from an ethnic minority background. White, Asian, and Black overseas-born staff had lower odds than White UK-born staff of reporting having accessed any healthcare services (e.g. Asian overseas-born: aOR 0.54, 95%CI 0.47-0.63). In UK-born groups, Asian staff were less likely to report health service utilisation than White staff (aOR 0.72, 95%CI 0.58-0.90). Odds for reporting having accessed cervical or bowel cancer screening were significantly lower in Asian overseas-born staff than White UK-born staff (Cervical: aOR 0.62, 95%CI 0.50-0.76; Bowel: aOR 0.68, 95%CI 0.48-0.95). Interpretation: Ethnic and occupational inequalities in HCW service access warrant investigation to determine whether they reflect differences in need, eligibility, awareness or structural barriers to service use. Whilst findings suggest that some patterns of access to healthcare services may be similar in HCWs to the general population, access may potentially be lower for some services in the HCW group. Funding: UK-REACH was funded by MRC & NIHR: MR/V027549/1 and by NIHR under the I-CARE study: NIHR157268.

</details>

## Psychiatry and neurology

### [Predicting Post-Stroke Cognition: Factor Analysis of Social Determinants of Health in Stroke Survivors and Caregivers](https://www.medrxiv.org/content/10.64898/2026.12.01.26369451v1)
*Blake, J. A.; Judd, S. E.; Knight, A. J. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.01.26369451 v1 · relevance 0.13

- **In one sentence**: In 154 stroke survivor and caregiver pairs from the REGARDS-CARES cohort, an exploratory factor analysis of social determinants of health grouped measures into composites, and a caregiver social support score was associated with better post-stroke cognition.
- **In plain words**: After a stroke, thinking and memory skills can decline, and a person's living conditions, income, education and support network may affect how well they recover. This study looked at 154 stroke survivors and their caregivers from a large U.S. national study. The researchers combined many social factors into a smaller set of groups and checked whether those groups related to the survivors' later test scores on thinking tasks.
- **Why it matters**: Of the social factor groups tested, only one, a caregiver's sense of social support, was linked to better cognitive scores, which suggests caregivers may matter in stroke care and in programs for older adults with stroke risk factors. The sample is small and the analysis is observational, so this points to a possible link rather than a cause.
- **Background needed**: - Stroke: a loss of blood flow to part of the brain; ischemic strokes are caused by a blocked vessel.
- Post-stroke cognition: thinking, memory and attention abilities measured after a stroke.
- Social determinants of health (SDoH): conditions in people's surroundings, such as income, education, neighborhood and social ties, that shape health.
- Dyad: a pair of linked people, here a survivor and their caregiver.
- Exploratory factor analysis: a statistical method that groups many related measures into a few underlying composite scores.
- REGARDS-CARES: a national U.S. cohort study of stroke survivors and caregivers, with repeated phone-based assessments.
- Healthy People 2030: a U.S. government framework listing health-related social domains.
- Regression coefficient (b) with 95% CI: the estimated size of an association and the range of values consistent with the data. · level: intermediate

<details><summary>Original abstract</summary>

Background: An individual's social determinants of health (SDoH), or the features of their lived environment, have implications for their health outcomes. The aim of this study was to assess the relationship between the SDoH of stroke survivor and caregiver dyads and post-stroke cognition. Methods: Participants included stroke survivor and caregiver dyads from the REGARDS-CARES national cohort study (n = 154). This investigation included SDoH variables in an exploratory factor analysis (EFA) to generate factor composites. These composites were then used to predict performance on cognitive measures in the stroke survivors, and models were adjusted for stroke severity, pre-stroke cognition, and demographic variables. Post-stroke cognition was measured using a computer-assisted telephone assessment administered biennially. SDoH variables included in the EFA were caregiver social network measures, stroke survivor socioeconomic variables, and education levels from both the caregivers and stroke survivors. Results: The mean age of the stroke survivors was 75.6 years, 38% were Black/African American adults, 54% were women, and 84% suffered an ischemic stroke. The EFA generated factors congruent with SDoH domains described in Healthy People 2030, specifically stroke survivor neighborhood and built environment, caregiver social and community context, and a combined factor of dyad educational attainment and economic stability. Of the retained SDoH factors, higher scores in the caregiver Social Support Appraisal factor significantly predicted better post-stroke cognition (b=0.173 [95% CI, 0.02-0.32]; P=0.023). Conclusions: By identifying multiple SDoH factors and their relationship with post-stroke cognition, these findings emphasize the importance of including caregivers in interventions targeting both stroke survivors and older adults with cerebrovascular risk factors.

</details>

### [Physiological Factors and Agreement Between Plasma Alzheimer Disease Biomarker Assays: A Within-Sample Comparison Across Six Platforms](https://www.medrxiv.org/content/10.64898/2026.12.01.26369435v1)
*Yang, Y.; Koychev, I.; Begde, A. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.01.26369435 v1 · relevance 0.13

- **In one sentence**: Within-sample comparison of six blood-test platforms for Alzheimer disease biomarkers (p-tau217, p-tau181, NfL, GFAP) testing whether physiological correction factors (kidney function, body mass index, haemoglobin, creatine kinase) act alike across assays.
- **In plain words**: Blood tests for Alzheimer's disease measure protein levels, and those levels can be shifted by things unrelated to the brain, such as kidney function, body size, anaemia, and muscle enzyme levels. Labs often apply standard adjustments for these factors, assuming they affect every test the same way. This study measured the same blood samples on up to six different test platforms in 393 people to check that assumption.</plain>
<parameter name="why">The text reports that the creatine kinase link with p-tau217 and p-tau181 differed between some assays, while the markers NfL and GFAP behaved equivalently across platforms. This suggests that a correction validated on one p-tau217 test may not transfer to another, which matters for clinical use and trial screening. The text does not describe clinical outcomes, so its practical impact is not established here.</why>
<parameter name="background">- Plasma biomarkers: proteins measured in a blood sample that may reflect brain changes in Alzheimer disease.
- p-tau217 and p-tau181: forms of the tau protein; p-tau217 is currently among the most studied blood markers.
- NfL (neurofilament light) and GFAP: markers of nerve-cell damage and support-cell activity, respectively.
- Assay/platform: a specific laboratory test kit or method; different companies' assays can give different numbers from the same sample.
- eGFR: estimated glomerular filtration rate, a measure of kidney filtering.
- Creatine kinase (CK): a muscle enzyme in the blood.
- Log ratio and equivalence testing: comparing platforms on a ratio scale and checking whether differences fall within a small pre-set margin (here 5% per standard deviation).
- Cohorts: ADNI (Alzheimer's Disease Neuroimaging Initiative) and participants screened for the A4 anti-amyloid trial.</why>
<difficulty>research-level</difficulty>

<details><summary>Original abstract</summary>

Background Applying corrections for kidney function, body size and anaemia across plasma Alzheimer disease biomarker assays assumes each factor is associated with every assay alike. This cohort study tested that assumption within samples. Methods In 393 Alzheimer's Disease Neuroimaging Initiative participants, 1,179 samples were assayed on up to six platforms for phosphorylated tau 217 (p-tau217), p-tau181, neurofilament light (NfL) and glial fibrillary acidic protein (GFAP). Each platform pair's log ratio was regressed on estimated glomerular filtration rate (eGFR), body mass index (BMI), haemoglobin and creatine kinase (CK), with equivalence tested within 5% per standard deviation (SD). Associations with concentrations were also estimated in up to 1,917 participants screened for the Anti-Amyloid Treatment in Asymptomatic Alzheimer's Disease trial. Results Per SD higher CK, the C2N to ALZpath p-tau217 ratio differed by -7.18% [95% confidence interval: -10.83, -3.38] and the Roche to Quanterix p-tau181 ratio by -7.41% [-10.11, -4.64]. The CK association with p-tau217 was larger on ALZpath and Janssen, which use an N-terminal detection antibody, than on C2N and Fujirebio, by 5.61% [2.22, 9.04] per SD. Higher CK was associated with higher Roche p-tau181 in both cohorts (9.00% [5.09, 13.06] and 9.35% [7.26, 11.47]). For NfL and GFAP, every factor's association was equivalent between platforms. For eGFR, BMI and haemoglobin, two, one and three of six p-tau217 pairs were equivalent, with no difference detected otherwise. Conclusion CK associations with p-tau differed between some assays, whereas NfL and GFAP associations were equivalent. Physiological corrections may need validation on each p-tau217 platform.

</details>

## Oncology

### [Predicting the optimal switching time for extinction therapy in cancer](https://www.medrxiv.org/content/10.64898/2026.12.02.26369490v1)
*Wang, W.; Brown, J. S.; Gatenby, R. A. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.02.26369490 v1 · relevance 0.08

- **In one sentence**: Simulation and prostate-cancer trial data are used to test whether early tumor-size measurements can predict when to switch to a second drug in an extinction-therapy strategy, with the timing of the nadir (lowest tumor burden) as the target.
- **In plain words**: Cancer drugs often stop working because tumors evolve resistance. One proposed fix, extinction therapy, gives a second treatment at the moment the tumor is at its smallest and most vulnerable, but it is unclear how to tell when that moment is. This paper uses computer simulations and past prostate-cancer patient data to test whether a few early measurements of tumor size can predict that timing.
- **Why it matters**: Choosing when to switch treatments is a practical problem that affects whether a second therapy can finish off a tumor, so a simple early-warning method would matter if it holds up. The text reports that the prediction worked better in simulations than standard scan-and-wait practice, but that noise degraded it and the nadir prediction in patients was weak, so its clinical value remains uncertain.
- **Background needed**: - Therapeutic resistance: tumors evolve so that a drug stops working.
- Extinction therapy: a second treatment timed to hit the tumor when its population is at a low point (the nadir).
- Evolutionary simulation: a computer model that tracks how a population of cancer cells changes and adapts over time.
- Approximate Bayesian computation (ABC): a statistical method that estimates unknown quantities by comparing simulated data with observed data.
- PSA (prostate-specific antigen): a blood marker used to track prostate cancer burden; an inexact proxy for tumor size.
- Clinical trials MAINSAIL and VENICE: the patient datasets the authors analyzed. · level: research-level

<details><summary>Original abstract</summary>

Therapeutic resistance remains a major source of treatment failure and disease progression in cancer. Evolutionary models can help identify new vulnerabilities created as therapy changes the size and composition of a tumor. Extinction therapy seeks to exploit these vulnerabilities by applying a second treatment after an effective first treatment has reduced the cancer population to a vulnerable state, typically near its nadir. The timing of this second strike critical, but we do not know how best to assay tumor growth to determine when this second strike should occur. Using genetically explicit evolutionary simulations, Approximate Bayesian computation (ABC) for prediction, and analysis of longitudinal data from prostate cancer patients, we examined whether early treatment response can forecast nadir timing and inform treatment switching. From the simulation data, we showed that our ABC prediction can inform when to switch with relatively few assays of tumor cell population size taken early during the course of treatment; this approach outperformed standard practice of performing intermittent scans and switching treatments after observing progression/recurrence. However, the accuracy of the ABC prediction was affected by noise, suggesting that multiple independent measures should be used if possible. Using data from PSA from subjects in MAINSAIL and VENICE prostate cancer clinical trials, we were able to distinguish between patients that would go on to experience early progression from those for whom progression would be more delayed, although prediction of the nadir was weak. This likely reflects the variability among individuals in the trials and the inexact nature of the PSA test. That said, we were successful at predicting whether a subject was likely to progress in the near term. Together these results suggest that early, well timed surveillance of tumors--ideally with multiple assay modalities--can inform when to switch therapeutic agents as part of extinction therapy.

</details>

## Health informatics and medical AI

### [Retrieval-Augmented Large Language Models for Automated Classification of Clinical Narratives](https://www.medrxiv.org/content/10.64898/2026.11.30.26369304v1)
*Ye, J.; Rasool, M.* · `health informatics` · medRxiv doi:10.64898/2026.11.30.26369304 v1 · relevance 0.08

- **In one sentence**: A retrospective evaluation of GPT-6 Luna, with and without retrieval of official coding-manual passages and output verification, for automatically assigning diagnosis, body-part, and product codes to NEISS injury narratives from 2025.
- **In plain words**: Hospital emergency room injury reports in the US are currently coded by hand into standard categories for diagnosis, body part, and product involved. This study tested whether a large language model (a type of AI text system) could do that coding automatically, and whether giving it excerpts from the official coding manual helped. Adding manual excerpts did not consistently improve results, though adding a checking step gave modest gains in overall accuracy.
- **Why it matters**: Automating the coding of a large national injury database could reduce manual workload and speed up surveillance, but the study shows the approach is not yet reliable. The main finding is negative: the primary comparisons were not statistically significant, and many cases were left uncoded by the model. The paper is most useful as a realistic benchmark for LLM-based medical coding rather than as evidence that the problem is solved.
- **Background needed**: - NEISS (National Electronic Injury Surveillance System): a US database of injuries treated in emergency departments, built from short clinical narratives.
- Manual coding: trained staff assign standard codes for diagnosis, body part, and consumer product to each narrative.
- Large language model (LLM): an AI system that generates text; here it is asked to output codes.
- Retrieval-augmented generation (RAG): the model is given relevant passages pulled from a reference document (here, the 2025 coding manual) before answering.
- Vector-based retrieval: searching documents by numerical similarity of meaning rather than exact keywords.
- Abstention: the model declining to give an answer; counted as an error here.
- Macro-F1 and bootstrap intervals: summary accuracy measures for classes, and a resampling method to estimate uncertainty.
- Holm adjustment: a correction for testing several comparisons at once. · level: research-level

<details><summary>Original abstract</summary>

Background: Clinical narratives recorded in the National Electronic Injury Surveillance System (NEISS) are manually coded to assign diagnosis, body part, and product classifications. Although large language models (LLMs) may offer opportunities to automate this process, it remains unclear whether providing official coding guidance improves classification performance. Methods: We analyzed the complete 2025 NEISS public-use file, comprising 410,201 eligible records. Using 179 paired development cases, we evaluated GPT-6 Luna under three configurations: (1) the code dictionary alone, (2) the code dictionary supplemented with five passages retrieved from the 2025 coding manual using retrieval-augmented generation (RAG), and (3) RAG supplemented with output verification. A separate 25-case pilot included rule-based and conventional text-classification baselines. Model failures and abstentions were classified as errors. For the primary product endpoint, a prediction was considered correct if it matched any recorded product. The primary contrast was the difference between RAG and the LLM-only configuration. Results: End-to-end accuracy for diagnosis, body part, and any recorded product was 0.542, 0.564, and 0.464, respectively, for the LLM-only configuration; 0.609, 0.536, and 0.402 for RAG; and 0.642, 0.592, and 0.469 for verified RAG. Compared with the LLM-only configuration, RAG yielded macro-F1 differences of +0.057 (95% bootstrap interval, -0.038 to 0.146) for diagnosis, -0.030 (-0.084 to 0.036) for body part, and -0.062 (-0.084 to 0.001) for the first recorded product (Product_1); none of these differences was statistically significant after Holm adjustment (adjusted P [&ge;] 0.385). Abstentions, which occurred in 27%-34% of cases, accounted for the majority of errors across systems and classification tasks. Abstention rates were particularly high among patients aged [&ge;] 65 years, affecting 53%-64% of cases in this age group. Furthermore, vector-based retrieval returned the expected coding passage for only 3 of 8 product-related queries. Conclusions: Incorporating retrieved official coding guidance into an LLM-based approach did not consistently improve the classification of NEISS injury narratives. Nevertheless, verified RAG demonstrated modest improvements in overall accuracy across classification tasks. These findings highlight opportunities to further refine LLM-based coding approaches, particularly with respect to reducing abstentions and improving retrieval of product-specific coding guidance.

</details>

### [Open-weight language models for patient-level identification of neurological diseases from clinical notes across a multi-hospital data warehouse: a development, validation and population-scale study](https://www.medrxiv.org/content/10.64898/2026.12.03.26369365v1)
*Corneloup, L.; Koczorowski, C.; Aguilhon, L. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.03.26369365 v1 · relevance 0.06

- **In one sentence**: Evaluates locally hosted open-weight large language models that read longitudinal clinical notes from the AP-HP hospital data warehouse to adjudicate neurological diagnoses (ALS, multiple sclerosis, parkinsonian syndromes, Huntington disease) and find patients whose notes support a diagnosis lacking a matching ICD-10 code.
- **In plain words**: Hospitals store huge amounts of patient data, but diagnoses are often recorded only in free-text doctors' notes, while the coded diagnosis labels used to find patients for research can be missing. This study tested whether AI language models run inside the hospital's own systems could read a patient's notes over time and decide which neurological disease, if any, they support. The models agreed with a clinician on most of 800 held-out cases, and across the full warehouse many patients judged to have a clear diagnosis had no matching code.
- **Why it matters**: Patient cohorts for research are often built from billing-style codes, so this work suggests those cohorts may miss a substantial number of patients. Its relevance for research recruitment and hospital data quality is plausible, but the text does not show how the findings would affect clinical care, and the validation rests on a single clinician's annotations.
- **Background needed**: - Clinical data warehouse: a database collecting routine hospital records from many sites, used for research.
- ICD-10 code: a standardized diagnostic code attached to a hospital stay, often used to select patients.
- Free-text notes: doctors' written narrative records, which hold diagnostic evidence not always coded.
- Large language model (LLM): an AI system trained on text that can read and summarize documents; "open-weight" means its trained parameters are publicly available, so it can run on local hardware.
- Pipeline here: retrieve disease-related passages, remove duplicates, order them by date, and have the model assign a diagnosis plus a separate label of how certain the notes make it.
- Sensitivity and positive predictive value: how many true cases are found, and how often a flagged case is truly a case.
- Cohen's kappa: an agreement score corrected for chance; 0.8 or more is usually read as strong agreement.
- Diseases: ALS (a progressive motor neuron disease), multiple sclerosis, parkinsonian syndromes, Huntington disease. · level: research-level

<details><summary>Original abstract</summary>

Background Cohorts derived from clinical data warehouses rely largely on diagnostic codes, whereas much diagnostic evidence exists only in free-text notes. We assessed whether open-weight large language models (LLMs), deployed within hospital infrastructure, could adjudicate patient-level neurological diagnoses from longitudinal notes and identify patients whose notes support a target diagnosis despite the absence of a corresponding diagnostic code. Methods Our pipeline retrieves disease-specific passages, removes duplicated text and assembles a chronological dossier, from which an LLM assigns a diagnosis and a separate label of documentary certainty. In the Assistance Publique-Hopitaux de Paris data warehouse, we identified patients with amyotrophic lateral sclerosis (ALS) or other motor neuron diseases, multiple sclerosis, parkinsonian syndromes, and Huntington disease or other choreas, by ICD-10 code or by keyword alone. After development over three annotation rounds, the last on a sample of 800 patient-task observations, we evaluated seven local configurations on 800 independent validation observations annotated by a clinician. We then applied the configuration retained after development to candidates who met the final selection criteria. Findings Initial selection identified 143,900 distinct candidate patients. Of the 800 validation observations, 738 yielded a dossier adjudicated by the LLMs. Across all 800 observations, the diagnostic accuracy of the pipeline against the reader was 89.8-95.0% overall, 96.0-97.1% on the observations labelled clear and 55.8-75.0% on the others, depending on the model configuration; agreement on documentary certainty was lower ({kappa} 0.391-0.587 across configurations, versus 0.816-0.909 for the diagnosis). Against the reader's clear target diagnoses, those of Gemma 4 31B had a positive predictive value of 97.7-100.0% and a sensitivity of 87.4-100.0% in the four ICD-10 groups, and of 95.0-100.0% and 75.0-100.0% in the keyword-only groups, which held 4-20 such diagnoses each. In the population-scale analysis, Gemma 4 31B assigned a clear diagnosis of ALS to 4,696 patients, of multiple sclerosis to 19,415, of Parkinson disease or an atypical parkinsonian syndrome to 32,180 and of Huntington disease to 1,187; 15.5%, 27.3%, 43.2% and 46.4% of them, respectively, had no corresponding ICD-10 code. Interpretation Locally deployed open-weight LLMs achieved high diagnostic agreement with a clinician on held-out neurological records, with lower agreement on documentary certainty. At population scale, a substantial share of clear diagnoses concerned patients without the corresponding diagnostic code.

</details>

## Econometrics and applied economics

### [Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development](https://arxiv.org/abs/2612.06239)
*Philipp Stark, Alexandros Sopasakis, Ola Hall et al.* · `cs.LG` · arXiv:2612.06239v1 · relevance 0.08

- **In one sentence**: A multi-view representation-learning framework that fuses mobility, production, and firm-ownership data via graph diffusion to build a shared latent space of Swedish industries, and uses an opportunity-density measure to relate regional industrial structure to entry, exit, and startup outcomes.
- **In plain words**: The paper asks where a region's industries are likely to grow, shrink, or see new firms appear, given what it already produces and how its industries are connected. The authors combine several kinds of data on Swedish industries over three decades into one shared map of industries. They then score each region's "opportunity density," which mixes how closely nearby industries resemble a target industry with how large those local industries are, and find that higher scores go with more industry entry and startups and less exit.
- **Why it matters**: Industrial path development, the idea that regions branch into related new activities, is a central question in regional economics, and this paper offers a way to measure opportunity directly from heterogeneous data. Its reported associations are observational, so the text does not show that the measure causes the outcomes, and the strength of its contribution beyond existing relatedness measures is not established in the text.
- **Background needed**: - Industrial path development: how regions move into new industries related to ones they already have.
- Classification versions: industry codes (like NACE or SNI) are revised over time, so industries from different periods must be matched.
- Latent representation: a learned set of numerical coordinates that summarizes each industry's position in a common space.
- Multi-view learning: combining several data sources (views) that each describe the same objects from a different angle.
- Graph diffusion: spreading influence across a network of connections so that indirect links count as well as direct ones.
- Percentage-point effects: differences in probabilities; "117-136% of baseline" compares the effect to the typical rate.
- Startup formation, entry, and exit: new firms or industries appearing, or disappearing, in a region. · level: research-level

<details><summary>Original abstract</summary>

Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that integrates these different sources into a shared latent representation. By using graph diffusion, the framework captures both direct and indirect connections between industries. Applied to Swedish industries over three decades and three classification versions, the learned representation places industries from different classification periods within a common latent space. To evaluate this operationalization of opportunity, we construct an opportunity-density measure by combining latent similarity with local industry size. Higher opportunity density is consistently associated with industry entry and startup formation and with lower industry exit. Across classification periods, a one-standard-deviation increase in opportunity density is associated with 5.3-6.2 percentage-point higher industry-entry probabilities (117-136% of baseline rates), 8.9-13.7 percentage-point lower industry-exit probabilities (145-208%), and 1.1-1.7 percentage-point higher startup-formation probabilities (131-187%). Opportunity density remains associated with these outcomes in 41 of 42 models after accounting for information contained in the individual data sources. Our machine-learning framework shows how heterogeneous data can be integrated into a common latent structure and used to operationalize regional opportunity spaces, providing a new approach to studying industrial path development.

</details>

### [Mixed-Frequency Considerations for Functional VARs](https://arxiv.org/abs/2612.05536)
*Stephanie Ettmeier, Chi Hyun Kim, Frank Schorfheide* · `econ.EM` · arXiv:2612.05536v1 · relevance 0.06

- **In one sentence**: Extends the functional VAR (a model jointly tracking cross-sectional earnings densities and macro aggregates) to mixed frequencies via state-space methods, separating errors from low-frequency sampling of the cross-section and from yearly-averaged outcomes, with simulations and German SIAB earnings data.
- **In plain words**: This paper studies how to model the whole distribution of something, such as workers' earnings, alongside broad economic indicators when the survey data and the economic statistics come at different time frequencies. The authors separate two kinds of information loss: sampling the cross-section only occasionally, and seeing only yearly averages instead of period-by-period values. Using theory, simulations, and German administrative earnings data, they report that the first loss is minor when the model shrinks estimates strongly, while yearly averaging can distort estimated distributions and impulse responses when individual volatility is high.
- **Why it matters**: Mixing data frequencies is a common practical problem in macroeconomics and labour economics, and the paper offers ex-ante diagnostics and a way to detect and damp spurious cycles. The text does not show how widely these tools would be adopted, so their broader practical value is uncertain.
- **Background needed**: - Vector autoregression (VAR): a model where several time series are each predicted from their own and each other's past values, used to trace how shocks spread over time (impulse responses).
- Functional data: treating an entire distribution (e.g., the full earnings distribution in a year) as one object rather than a single average.
- Mixed frequency: combining data recorded at different intervals, such as yearly and monthly or quarterly.
- State-space model: a framework that links unobserved underlying states to observed data, used here to handle missing or aggregated observations.
- Temporal aggregation: replacing period-level values with averages over a longer period, which can hide dynamics.
- Shrinkage: pulling noisy estimates toward a common value to reduce estimation error.
- Aliasing: when sampling less often makes fast fluctuations appear as false slow cycles.
- Marginal data density: a measure of model fit used for comparing models in Bayesian estimation. · level: research-level

<details><summary>Original abstract</summary>

We extend the functional vector autoregression (fVAR), which models cross-sectional densities jointly with macroeconomic aggregates, to a mixed-frequency setting via state-space methods and distinguish two sources of information loss: low-frequency sampling of the cross-section, and observation of yearly averages in place of period-level outcomes. Using an analytical decomposition, simulation experiments, and German administrative earnings data (SIAB), we show that low-frequency sampling introduces only minor distortions under sufficient shrinkage, whereas temporal aggregation can distort estimated distributions and impulse responses when idiosyncratic volatility is high relative to the heterogeneity of unit-specific means. Under weak shrinkage, low-frequency sampling can induce aliasing: spurious cycles at the sampling frequency. We show how to detect and damp such cycles, document that numerical marginal data density approximations become unreliable under weak shrinkage, and propose two ex-ante diagnostics for temporal aggregation.

</details>

## Economic theory

### [When to Stage? Optimal Contracts and Dynamic Project Organization](https://arxiv.org/abs/2612.06077)
*Yonggyun Kim, Curtis R. Taylor* · `econ.TH` · arXiv:2612.06077v1 · relevance 0.06

- **In one sentence**: A principal-agent model in which a principal chooses between a direct route and a staged route with a verifiable milestone, showing the optimal contract switches routes at most twice, with milestone demand that can be nonmonotonic over a project's life.
- **In plain words**: This paper asks how a manager, or "principal," should run a project over time when the worker's effort cannot be seen and the project might not finish. The manager can let the worker go straight for completion, or require a checkpoint that proves effort first, which can earn more time but may slow things down. The authors find the best contract switches between these two setups at most twice: first allowing a direct attempt, then requiring a milestone if that fails, then dropping the milestone for one final chance before a deadline.
- **Why it matters**: It offers a formal explanation for why demand for project milestones can rise and fall over a project's life rather than staying constant. The text does not show how the model's results would apply to real organizations, so any wider connection is a judgment the reader should make.
- **Background needed**: - Principal-agent model: one party (principal) hires another (agent) whose effort it cannot observe, so pay and deadlines must be designed to motivate effort.
- Optimal contract: the best set of rules, rewards and deadlines the principal can offer, given the agent's incentives.
- Milestone: a verifiable intermediate result that proves some effort was made.
- Nonmonotonic: rising and falling over time rather than steadily increasing or decreasing.
- Endogenous deadline: a deadline the model itself determines as part of the optimal contract, not one fixed in advance. · level: research-level

<details><summary>Original abstract</summary>

We study how a principal optimally manages a project over time when the agent's effort is unobservable and completion is uncertain. The principal can assign a direct route, in which the agent works directly toward completion, or a staged route, in which the agent must first deliver a verifiable intermediate milestone. A milestone is evidence of effort that can be rewarded with more time, but producing it may slow the project. We show that the optimal contract switches between the two routes at most twice. Initially, the principal may allow the agent to pursue completion directly. If completion fails to materialize, she may require an intermediate milestone. If this too fails to arrive, she drops the requirement and gives the agent a final opportunity to complete the project before an endogenously chosen deadline. The demand for milestones can thus be nonmonotonic over a project's life.

</details>

### [The Limits of Stability under Group Strategy-Proofness](https://arxiv.org/abs/2612.04968)
*Keita Kuwahara, Tohya Sugano* · `econ.TH` · arXiv:2612.04968v1 · relevance 0.04

- **In one sentence**: The paper shows that group strategy-proof two-sided one-to-one matching mechanisms cannot in general be stable, and proposes Serial Pair Dictatorship to minimize blocking pairs under group incentive constraints.
- **In plain words**: The paper studies how to pair workers with firms when the matching procedure must resist people teaming up to game it, and when the result should leave as few unhappy worker-firm pairs as possible. The authors show that full stability cannot be had alongside this kind of group-proof design, so they ask how close to stable a mechanism can get. Their proposed method, Serial Pair Dictatorship, lets successive pairs of workers pick their favorite remaining firms.
- **Why it matters**: It quantifies a trade-off between resisting group manipulation and avoiding blocking pairs, which matters for designing real matching markets such as job or school assignment. The text does not indicate how it relates to other applications beyond this setting.
- **Background needed**: - Two-sided matching: pairing two groups (here workers and firms), each with preferences over the other side.
- Stability: a matching is stable if no worker and firm both prefer each other to their assigned partners; such a pair is a "blocking pair."
- Strategy-proofness: participants cannot gain by misreporting their preferences. Group strategy-proofness extends this to coalitions acting together.
- Individual rationality: no one is assigned to a partner worse than remaining unmatched.
- Worst-case analysis: the paper measures the largest share of blocking pairs a mechanism can produce across possible preference profiles. · level: research-level

<details><summary>Original abstract</summary>

In two-sided one-to-one matching, group strategy-proofness is incompatible with stability in general. How stable can such mechanisms be? We propose Serial Pair Dictatorship, which lets successive pairs of workers choose their favorites among the remaining firms. It satisfies strong group strategy-proofness and minimizes the worst-case number of blocking pairs even under the weaker requirement that no coalition can strictly benefit all its members by misreporting. Requiring individual rationality raises the minimum worst-case share of all worker-firm pairs that block from at most half to nearly one as both sides grow.

</details>

## Game theory and algorithmic economics

### [Online Fair Division with Maximin Share Information](https://arxiv.org/abs/2612.05266)
*Tianqi Chen, Huminhao Zhu* · `cs.GT` · arXiv:2612.05266v1 · relevance 0.14

- **In one sentence**: This paper studies online fair division of indivisible goods and chores among agents with additive valuations, where each agent's maximin share (MMS) information is given in advance, and characterizes the best approximation ratios deterministic algorithms can guarantee under exact, lower/upper-bound, and interval MMS information.
- **In plain words**: The paper looks at how to split items that arrive one at a time among several people, with each item given to someone right away and never taken back. It assumes each person has a known "fair floor" value (their maximin share, roughly what they could guarantee themselves if they divided the items and others chose first). The authors work out how close to that floor a deterministic method can get for everyone, or for some of the people, depending on how precise the floor information is.
- **Why it matters**: It gives tight answers to how much fairness is possible in a realistic setting where decisions must be made immediately, and how much exact versus approximate fairness information helps. The text does not say how these results affect practical systems, so any wider application is unclear.
- **Background needed**: - Fair division: allocating items among agents so each feels they received a fair share.
- Indivisible goods and chores: items that cannot be split; goods are wanted, chores are unwanted.
- Additive valuations: an agent's value for a bundle is the sum of its values for the individual items.
- Maximin share (MMS): the best value an agent can guarantee by splitting items into n bundles and receiving the worst one.
- Online setting: items arrive one by one and each must be assigned immediately and irrevocably.
- Deterministic algorithm: a fixed rule with no randomness.
- Approximation ratio: the fraction of the fair share guaranteed in the worst case; asymptotic notation (o(1), Theta) describes growth as the number of agents grows. · level: research-level

<details><summary>Original abstract</summary>

We study online fair division of indivisible goods among $n\ge2$ agents with additive valuations, when information about their maximin shares (MMS) is supplied in advance. Goods arrive sequentially and must be allocated immediately and irrevocably. We examine how the guarantees achievable by deterministic algorithms depend on the number of agents to be protected and on what MMS information is available. With exact MMS information, the optimal approximation ratio for all agents is $(1+o(1))/\log n$ as $n\to\infty$. The largest number of agents who can be guaranteed their full MMS is exactly $\lceil n/2\rceil$. More generally, the optimal approximation ratio for $p$ agents is $\Theta\!\left(1/(1+\log(n/(n-p+1)))\right)$. For inexact MMS information, we compare valid upper estimates, valid lower estimates, and supplied intervals of multiplicative width $Q$. When $Q$ is unknown, upper estimates alone cannot ensure a positive approximation at every finite width. Lower estimates alone yield a $(1+o(1))/(Q\log n)$ approximation without knowledge of $Q$, and this inverse-linear dependence on $Q$ is optimal for each fixed $n$. Supplying both interval endpoints improves the optimal dependence on $Q$ to $\Theta_n(Q^{-1/2})$. We also examine information available for only some agents. For goods, even one agent without MMS information rules out a positive approximation guarantee for all agents. For chores, with $1\le k<n$ known shares, the optimal approximation factor is $n/k$ whenever $2k\le n+1$.

</details>

### [Predictive Double Oracle: Learning Strategy Admission to Accelerate Equilibrium Computation](https://arxiv.org/abs/2612.05665)
*Surya Murthy, Yue Guan, David Fridovich-Keil et al.* · `cs.GT` · arXiv:2612.05665v1 · relevance 0.14

- **In one sentence**: Proposes Predictive Double Oracle, which learns with an actor-critic policy (trained by PPO on best-response graphs) which best-response strategies to admit into a restricted zero-sum game, to cut iterations to Nash equilibrium convergence, and introduces the DO-Gym benchmark.
- **In plain words**: Many games have huge numbers of possible moves, but the best play usually uses only a few of them. The double oracle method finds that answer by growing a small set of candidate strategies one at a time, but it can waste many rounds adding strategies that do not help, especially in games where strategies cycle around each other. This paper replaces the fixed rule for choosing which strategy to add with a learned policy, and reports up to a fivefold reduction in rounds on its benchmark games.
- **Why it matters**: Faster equilibrium computation matters for game-solving and for AI systems that train by playing against themselves or against a population of opponents. The paper's claims rest on its own benchmark (DO-Gym) and on normal-form games, so how well they carry over to larger, real-world settings is not established by the text.
- **Background needed**: - Zero-sum game: one player's gain is the other's loss; a Nash equilibrium is a pair of mixed strategies where neither side gains by deviating alone.
- Strategy space and payoff matrix: the list of possible moves and the table of outcomes for each pair of moves.
- Support: the set of moves actually played with nonzero probability in an equilibrium; "sparse" means few such moves.
- Double oracle: an iterative method that solves a small restricted game, then adds each player's best response to it, and repeats.
- Best response: the move that does best against the opponent's current mix.
- Actor-critic and PPO: a reinforcement learning setup where one network chooses actions (actor) and another estimates their value (critic); PPO is a standard training algorithm for it.
- Equivariance to relabeling: the policy behaves the same regardless of how strategies are named. · level: research-level

<details><summary>Original abstract</summary>

Zero-sum games with large strategy spaces often have relatively sparse Nash equilibrium supports. The double oracle (DO) algorithm exploits this sparsity to accelerate equilibrium computation by iteratively solving restricted games and expanding their strategy sets with best responses. However, sparse equilibrium do not necessarily translate into rapid convergence of DO. In games with cyclic strategic interactions, DO may repeatedly admit best responses that contribute little to discovering a full-game equilibrium support, resulting in excessive iterations. To address this limitation, we introduce Predictive Double Oracle, which formulates strategy admission as a sequential decision-making problem and learns a strategy selection policy to minimize iterations to convergence. Predictive-DO employs an actor-critic architecture built upon best-response graphs and trained via PPO, with the critic accessing the full payoff matrix and the actor observing only the restricted game. This design preserves finite-time convergence to a Nash equilibrium, ensures equivariance to strategy relabeling, and enables deployment on larger games without retraining or access to the full payoff matrix. We also introduce DO-Gym, a benchmark environment for learning and evaluating strategy admission across normal-form games with diverse strategic structures, including variants subject to noise and perturbations. Experiments on DO-Gym demonstrated up to a fivefold reduction in iterations to convergence relative to classical DO, with improvements extending to unseen game families and larger strategy spaces.

</details>

## Mathematical finance

### [On propagation of (strong-)convexity by real martingale diffusions](https://arxiv.org/abs/2612.05905)
*Julio Backhoff, Armand Ley, Clara Unterberger* · `math.PR` · arXiv:2612.05905v1 · relevance 0.10

- **In one sentence**: The paper gives an elementary proof, via Erlang's method of stages, that real-valued martingale diffusions preserve convexity, and extends the argument to compute second derivatives to obtain propagation of strong convexity results.
- **In plain words**: The paper studies random processes that wander along the real number line with no predictable drift, such as a simplified model of a stock price. It shows that if you average a bow-shaped (convex) function of where the process ends up, the averaged result is still bow-shaped in the starting point. It proves this with a simple probabilistic argument that splits time into small stages, and the same argument also gives the curvature of the averaged result.
- **Why it matters**: Convexity propagation is used in mathematical finance to compare option prices and trading strategies, so a simpler proof may make these comparisons easier to teach and apply. The stronger, curvature-based results are described by the authors as new; the text does not say how they will be used beyond this.
- **Background needed**: - Martingale: a random process whose expected future value, given the present, equals its current value (a "fair game").
- Diffusion: a continuously moving random process, like a jittering particle or a smoothly fluctuating price.
- Convex function: a function whose graph curves upward like a bowl, so the chord between two points lies above the graph.
- Strong convexity: a stronger form of bowl-shape, where the curvature is bounded below by a positive amount.
- Expected value: the long-run average over all random outcomes.
- Option price: the value of a contract that pays depending on a future asset price; convex payoffs are common.
- Erlang's method of stages: approximating a waiting time by a sum of several small exponential waiting times, a standard trick in probability. · level: research-level

<details><summary>Original abstract</summary>

Martingale diffusions on the real line propagate convexity: the expected value of a convex function of the process at a given time is a convex function of its starting point. This well-known fact is for instance important in mathematical finance, as it leads to comparison results for option prices and strategies. In this article we recover this propagation of convexity result via an elementary probabilistic approach based on Erlang's method of stages. In fact, for regular functions the same arguments allow us to compute the second derivative of the expected value with respect to the starting point, in turn yielding various propagation of strong convexity results which seem to be novel.

</details>

### [Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting](https://arxiv.org/abs/2612.05357)
*Sayan Dhan, Aryan Bhambu, Selvaraju Natarajan* · `cs.LG` · arXiv:2612.05357v1 · relevance 0.10

- **In one sentence**: Proposes a mean-reverting neural controlled SDE (ReC-SDE) and a heteroskedastic variant (HReC-SDE) for forecasting financial volatility, with stated well-posedness, positivity, dissipativity, and stability results under assumptions.
- **In plain words**: The paper looks at forecasting how much financial prices jump around, which is hard because volatility tends to persist, drifts over time, and sometimes shifts abruptly. The authors build a neural model based on stochastic differential equations, a way of describing a hidden state that evolves randomly over continuous time. Their version lets the hidden state react directly to changes in the observed data and pulls it back toward a baseline so it does not grow without limit.
- **Why it matters**: Volatility forecasting matters for risk management and option pricing, so better-performing models are of practical interest. The text reports that the proposed models gave the two lowest mean squared errors across the evaluated series, but it does not show how large the gains are or how the models compare on other metrics beyond QLIKE, so the practical significance is still to be judged.
- **Background needed**: - Volatility: how strongly an asset's price fluctuates, often measured over time.
- Stochastic differential equation (SDE): an equation describing a quantity that changes continuously with a random component.
- Neural controlled SDE: a neural network whose hidden state is driven by an observed input path.
- Mean reversion: a tendency for a quantity to drift back toward a long-run level.
- GARCH: a standard statistical model in which today's volatility depends on recent shocks and past volatility.
- Well-posedness and stability: mathematical guarantees that solutions exist, are unique, and do not blow up or diverge.
- MSE and QLIKE: standard error measures for judging volatility forecasts. · level: research-level

<details><summary>Original abstract</summary>

Financial volatility forecasting remains challenging due to volatility persistence, nonstationarity, and abrupt market fluctuations. Existing structured neural stochastic differential equations (SDEs) incorporate observations through learned transformations rather than directly using changes in the observed path to drive latent dynamics. We propose a mean-reverting neural controlled stochastic differential equation (ReC-SDE) that decomposes the latent drift into learnable coordinate wise mean reversion and an observation path controlled neural term, while retaining multiplicative latent diffusion. This decomposition enables direct responses to observed fluctuations while counteracting excessive latent state growth. We further introduce a heteroskedastic extension (HReC-SDE) with a novel variance augmented diffusion mechanism that decouples the overall magnitude of stochastic variation from its coordinate-wise modulation. The mechanism combines a positive stochastic variance process motivated by continuous time GARCH diffusion limits with bounded state-dependent diffusion. Under stated assumptions, we establish finite horizon well-posedness, variance positivity, dissipativity, and initial-state perturbation bounds, together with almost sure exponential stability of ReC-SDE under stronger conditions. The proposed models achieve the two lowest mean squared errors across all evaluated financial volatility series and the best average performance ranks. HReC-SDE achieves the lowest QLIKE on most series. Ablation experiments demonstrate the effectiveness of the architectural components, while additional evaluations show the point-forecasting advantages of ReC-SDE across varying forecast horizons and missing observation settings.

</details>

## Financial markets

### [From National Outcomes to Product-Level Indicators: Debiased Machine Learning with International Trade Data](https://arxiv.org/abs/2612.05850)
*Quinten De Wettinck* · `econ.GN` · arXiv:2612.05850v1 · relevance 0.10

- **In one sentence**: The paper proposes a debiased machine learning method (P-DML) that estimates how much each granular 4-digit trade product contributes to a country-level outcome such as CO2 emissions, while controlling for confounding country and product factors.
- **In plain words**: Researchers want to know which specific traded products drive a country-level outcome, such as carbon emissions, but detailed product-level data for that is rarely available. The paper uses international trade records and a statistical method that tries to strip out hidden factors that could distort the estimates. It then checks the resulting product-level figures against an external emissions benchmark and against a simulated setting with known answers.
- **Why it matters**: Product-level indicators like these could feed into economic complexity and relatedness analyses that also consider sustainability goals, so the method may be useful to policy and development researchers. The reported comparisons (better agreement with the benchmark than a common weighted-average approach, and better recovery of the true product ranking in simulations) are the main evidence, and the text does not show how broadly they hold beyond CO2 and this setup.
- **Background needed**: - Trade data: records of what each country exports, classified by product codes (the Harmonized System; 4-digit means a fairly fine product category).
- Economic complexity and relatedness: methods that describe how diversified and interconnected a country's export basket is.
- Confounding: when a hidden third factor affects both the variables being compared, making a simple link look stronger or weaker than it is.
- Debiased machine learning: a method that uses flexible statistical models to adjust for many control variables while reducing bias in the estimated effect.
- Weighted average indicator: a common shortcut that assigns each product a score by averaging a country-level outcome weighted by export shares.
- Semi-synthetic setting: a test where the outcome is artificially generated from known product emission factors, so the correct answer is known.
- Life cycle-based benchmark: product emission estimates that account for emissions across a product's full production chain. · level: research-level

<details><summary>Original abstract</summary>

Integrating additional objectives, such as sustainability outcomes, into economic complexity and relatedness analyses requires granular product-level indicators. However, such fine-grained measures are often scarcely available and may be biased by unobserved confounding factors. We therefore propose a trade-based Product-level Debiased Machine Learning (P-DML) approach that isolates the contribution of granular (4-digit of the Harmonized System) product exports to a country-level outcome, while accounting for high-dimensional country and product controls. We apply the method to national CO$_2$ emissions and validate the resulting product-level estimates against an external, life cycle-based product emission benchmark. The P-DML estimates correspond considerably better with this benchmark than conventional weighted average-based indicators. Moreover, in a semi-synthetic setting in which the outcome is generated from observed exports and known product emission factors, P-DML recovers information on the true product ranking, whereas the weighted average does not. Together, these results highlight the importance of addressing confounding bias when deriving product-level indicators from an aggregate outcome using trade data.

</details>

### [Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100](https://arxiv.org/abs/2612.04972)
*Yujing Liu* · `cs.LG` · arXiv:2612.04972v1 · relevance 0.09

- **In one sentence**: A prospective, look-ahead-free test of five LLMs forecasting the Nasdaq-100 daily over about 15 months finds that their forecasts mainly extrapolate recent returns, with interval coverage and directional accuracy poor relative to simple benchmarks.
- **In plain words**: Large language models are often asked to read market data and predict where prices will go, but tests usually use past data the models may have already seen during training. This paper instead has five models, all released before the test window, make forecasts for the Nasdaq-100 stock index every trading day from September 2025 to November 2026. The main finding is that the models mostly chase trends: their forecasts lean toward the latest day's move, even though that move has no predictive value in the data, and they fail to beat a simple "no change" forecast.
- **Why it matters**: It offers a cleaner way to evaluate AI forecasters, since the test is run prospectively and checked for look-ahead leakage, which matters for anyone considering using LLMs in financial decisions. The text does not say how much weight these results should carry beyond this index and these models.
- **Background needed**: - Nasdaq-100: a basket of large US-listed companies, used as a market benchmark.
- Look-ahead bias: accidentally letting a forecast use information from after the forecast date, which inflates apparent skill.
- Prospective test: forecasts are made on data that did not yet exist when the models were chosen or released.
- Prediction interval (80%): a range the forecaster says should contain the outcome 80% of the time; here coverage was 57–67%.
- Directional accuracy: how often the forecast gets the sign of the move right; reported as at chance.
- No-change (random-walk) benchmark: predicting tomorrow's price equals today's; hard to beat in liquid markets.
- Half-life: how quickly the influence of past returns fades, here about 1.8 trading days.
- Buy-and-hold: simply holding the index throughout, used as the comparison for trading rules. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly asked to read and forecast markets, but most evaluations score them on history the models may have memorized. We run a prospective test instead. Five LLMs, all released before the test period, forecast the Nasdaq-100 index every trading day from September 2, 2025, to November 23, 2026, giving point forecasts and 80% intervals 1, 5 and 21 trading days ahead. We vary the price history in the prompt (5, 20 or 60 days) and the framing (an anonymized series, the named index, or the named index with a time-gated news search tool), and we certify the absence of look-ahead with a scramble test. Across 32,527 forecasts, the models extrapolate. The one-day forecast loads positively on the latest daily return in 41 of 45 model-framing-window cells, whereas the realized coefficient is -0.083, and forecast errors are predictable from that return in 34 cells. The weights on past returns have a median half-life of 1.8 trading days that does not grow with the history shown (median elasticity -0.007): more history dilutes the latest return instead of lengthening memory. The stated 80% intervals cover 67%, 60% and 57% of outcomes at the three horizons. They follow a textbook $\pm 1.28\sigma\sqrt{h}$ rule centered on the extrapolated point, and none beats a zero-centered volatility interval on the interval score. No configuration beats a no-change forecast in squared error, directional accuracy is at chance, and no long-short rule beats buy-and-hold after accounting for sampling error. Forecasts from 5-day windows turn bearish a median of 5 trading days after market peaks; forecasts from 60-day windows take 21.

</details>

## Signal processing

### [Complementary-Set Peak-Sidelobe Waveform Design for Multiuser MIMO-ISAC](https://arxiv.org/abs/2612.05135)
*Matin Motavali-Bashi, Omid Rezaei, Mohammad Mahdi Naghsh et al.* · `eess.SP` · arXiv:2612.05135v1 · relevance 0.11

- **In one sentence**: The paper designs a set of constant-modulus MIMO waveforms for joint radar sensing and multiuser downlink communication, minimizing complementary-set peak sidelobe level under symbol-level constructive interference constraints via an ℓp-norm approximation and a majorization-minimization algorithm.
- **In plain words**: Modern wireless systems are being built to do two jobs at once: send data to several users and also use radio echoes to sense nearby objects, like a radar. This paper designs the transmitted signals so that the radar part produces fewer false "ghost" echoes (sidelobes), while the users still receive their data reliably. The authors report that a complementary-set design reduces these sidelobes substantially and show the trade-off between radar clarity and communication reliability in numerical tests.
- **Why it matters**: Sharing one set of waveforms between sensing and communication is a central idea in integrated sensing and communication (ISAC) for future wireless and vehicular networks, so reducing radar sidelobes without hurting data delivery is a practical design concern. The text reports only simulation results, so its real-world impact is not yet clear.
- **Background needed**: - Radar sidelobes: weak false peaks in a radar's response that can hide or mimic real targets; lower peak sidelobe level (PSL) is better.
- Complementary sequences: groups of signals whose correlation side-effects cancel out when summed across the set, which suppresses sidelobes.
- MIMO: multiple transmit and receive antennas, letting signals be shaped in space as well as time.
- Constant-modulus (unimodular) waveforms: signals whose amplitude stays fixed, so only phase is chosen; this suits power-efficient hardware.
- Constructive interference (CI): designing transmitted symbols so that interference from multiple antennas adds up helpfully at each user's receiver.
- Majorization-minimization (MM): an iterative optimization method that repeatedly minimizes a simpler upper bound on a hard objective.
- Nonconvex problem: an optimization problem with many local optima, so solvers can only find good, not guaranteed best, solutions. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates peak sidelobe level (PSL) minimization for multiuser multiple-input multiple-output (MIMO) integrated sensing and communication (ISAC) systems using complementary sets of sequences (CSS). A set of constant-modulus MIMO waveforms is jointly designed for radar sensing and downlink data transmission. Specifically, the radar criterion combines the aperiodic correlation functions across consecutive pulses to exploit complementary sidelobe cancellation while accounting for both auto- and cross-correlations among the transmitted waveforms. Meanwhile, symbol-level constructive interference (CI) is incorporated to satisfy the communication requirements of multiple users. These requirements are jointly captured in a nonconvex waveform-design problem, which is addressed using an $\ell_p$-norm approximation of the complementary PSL, a squared-hinge penalty for CI constraint violations, and a majorization-minimization (MM) algorithm with closed-form updates of the unimodular waveform elements. Numerical results demonstrate substantial PSL reduction through complementary sidelobe cancellation and characterize the trade-off between radar sidelobe suppression and communication reliability.

</details>

### [Detection-Aware Beam Scheduling for Multi-Target Tracking in Phased-Array Radar Using Whittle-Index-Initialized Reinforcement Learning](https://arxiv.org/abs/2612.05786)
*Riajul Karim Chowdhury, Ahnaf Rashid Olee, Md. Asiful Islam* · `eess.SP` · arXiv:2612.05786v1 · relevance 0.10

- **In one sentence**: A detection-aware Whittle-index scheduler for single-beam phased-array radar dwell selection, with a permutation-equivariant set-attention policy initialized by imitation of the index and refined by PPO, evaluated in receiver-level and extended radar simulations.
- **In plain words**: A radar that follows several moving targets with one narrow beam can only look at one of them at a time, so it has to decide which track to update next. If it points at a target that is weakly lit, far away, or poorly located, the look fails, and enough failures cause the track to be lost. The paper proposes a way to choose these looks by estimating each look's chance of success and then uses a learning method to improve on that rule; in its simulations the learned scheduler kept more targets tracked than the index rule did.
- **Why it matters**: Deciding which target to look at with a limited sensor is a general resource-allocation problem, so the approach may be relevant beyond radar. The text reports simulation results only, with no hardware tests, so how well the gain carries over to real systems is not established.
- **Background needed**: - Phased-array radar: a flat antenna that steers its beam electronically, so it can point at only one direction per dwell (a short look).
- Track: the running estimate of a target's position and speed, with an uncertainty (covariance) attached.
- Multi-armed bandit: a decision problem where you repeatedly pick one of several options that change over time; a "restless" version lets unchosen options keep changing.
- Whittle index: a per-target priority score used to approximate the best schedule for restless bandits.
- Monopulse: a method that estimates how far off-center a target is from the difference between received signals in several sub-beams.
- Reinforcement learning and PPO (proximal policy optimization): training a decision policy from reward by trial and error; imitation means first copying an existing rule.
- Permutation-equivariant set attention: a neural network whose output does not depend on the order in which targets are listed, and which lets targets inform one another.
- Swerling I, clutter, data association, mutual coupling: standard radar-model features describing target fluctuation, background echoes, matching measurements to tracks, and antenna-element interference. · level: research-level

<details><summary>Original abstract</summary>

A single-beam phased-array radar that tracks multiple targets must select one track to update at each dwell. A dwell may fail when the target lies in a low-gain direction, is at long range, or is poorly localized by its track, and repeated failures cause the track to be lost. We formulate dwell scheduling as a restless multi-armed bandit and derive a detection-aware Whittle index, in which the success probability of each dwell is computed from the element pattern, the radar equation, the monopulse pointing error implied by the track covariance, and the detector; indexability is verified numerically. We then initialize a permutation-equivariant set-attention scheduler by imitation of the index and refine it with proximal policy optimization (PPO). All schedulers are evaluated in a receiver-level simulation with in-phase and quadrature (I/Q) monopulse measurements, and in a second scenario that adds range-Doppler processing, clutter, data association, Swerling I targets, and mutual coupling. With 16 targets, the set-attention scheduler loses 20% fewer tracks than the detection-aware index, and all 15 policies trained for 12-20 targets hold more targets in track than the index. In the second scenario with 16 targets, it holds 0.25 more targets than the index. Neither per-track networks nor rollout on the index reproduces this gain, which indicates that it arises from interactions between tracks.

</details>

## Audio and speech

### [EduCS: A Mandarin-English Code-Switched Educational Corpus with IPA Annotations for Speech Generation](https://arxiv.org/abs/2612.05123)
*Chang Liu, Yuan-Jie Dong, Rui Song et al.* · `eess.AS` · arXiv:2612.05123v1 · relevance 0.09

- **In one sentence**: EduCS is a 1,456-hour Mandarin-English code-switched educational speech corpus with IPA phonetic annotations, built with a multimodal-LLM-assisted pipeline and evaluated by fine-tuning CosyVoice3 and dots.tts-soar.
- **In plain words**: The paper introduces a large collection of recorded Chinese-English classroom-style lectures, where teachers mix the two languages mid-sentence, along with written transcripts. The transcripts mark how words were actually spoken and include phonetic spellings of English words, so that speech-generating computer systems can learn to pronounce them. The authors report that models fine-tuned on this data produced clearer mixed-language speech and more accurate pronunciation than comparison models.
- **Why it matters**: Text-to-speech systems often stumble when two languages are mixed, which matters for language-learning and educational audio. The corpus and its evaluation sets could be useful for others building such systems, though the text gives no evidence of how well the gains transfer beyond the authors' test sets.
- **Background needed**: - Code-switching: switching between two languages within one conversation or sentence.
- Speech generation (text-to-speech, TTS): software that turns written text into spoken audio.
- Fine-tuning: further training an existing model on a new dataset to adapt it.
- Speaker diarization: automatically working out who is speaking when in a recording.
- Automatic speech recognition (ASR): software that converts speech to text; used here to filter transcripts.
- Word error rate (WER): share of words a recognizer gets wrong, used as a proxy for intelligibility.
- IPA (International Phonetic Alphabet): a standard set of symbols for writing how sounds are pronounced.
- Speech tokens: discrete units that represent audio so language-model-style systems can generate it. · level: research-level

<details><summary>Original abstract</summary>

This paper presents EduCS, a 1,456-hour Mandarin-English code-switched educational corpus for speech generation. To process long-form teaching recordings, we develop a pipeline that combines vocal extraction, speaker diarization, context-aware annotation with a multimodal large language model, and transcript filtering based on automatic speech recognition (ASR). The resulting transcripts preserve rich punctuation, actual spoken forms, and phonetic demonstrations using International Phonetic Alphabet (IPA) annotations. Moreover, we construct EduCS-eval and EduCS-eval-IPA to assess code-switched speech generation and IPA pronunciation accuracy, respectively. To evaluate EduCS, we fine-tune CosyVoice3 with discrete speech tokens and dots.tts-soar with continuous speech representations. Experimental results show improved code-switched intelligibility and naturalness on EduCS-eval. Under matched data duration and training budgets, fine-tuning on a subset of EduCS yields lower word error rates and higher naturalness preference than fine-tuning on TALCS. Besides, models fine-tuned on EduCS achieve substantially higher IPA pronunciation accuracy on EduCS-eval-IPA than the evaluated open-source TTS models that support English phoneme input.

</details>

### [Listen, Then Resynthesize: Streaming Target Speaker Extraction with Target-Aware Semantic Conditioning](https://arxiv.org/abs/2612.05293)
*Xu Li, Yanglin Zhang, Mingdong Yu et al.* · `eess.AS` · arXiv:2612.05293v1 · relevance 0.09

- **In one sentence**: A streaming generative target speaker extraction system that first transcribes the target speaker chunk by chunk with a target-speaker ASR model, then resynthesizes their speech with a codec language model conditioned on the text and semantic features.
- **In plain words**: The paper addresses how to pull one person's voice out of a recording where several people talk at once, while doing it live as audio arrives rather than after the whole clip is available. Earlier live versions became hard to understand and sounded worse when they only saw short pieces of audio. The authors' approach first writes down what the target speaker says in short chunks, then regenerates clean speech from that text plus the mixed audio.
- **Why it matters**: Real-time separation of a single voice matters for things like hearing aids, calls, and meeting transcription, where waiting for the full recording is not an option. The text states that the method beats prior streaming generative systems on intelligibility at every chunk size tested on Libri2Mix, with perceptual quality close to offline generative models; how well this carries over to real-world conditions is not shown in the given text.
- **Background needed**: - Target speaker extraction (TSE): isolating one named or cued speaker from a mixture of voices.
- Streaming: processing audio in small consecutive chunks as it arrives, instead of the whole file at once.
- Chunk size: the length of each audio piece processed at a time (here 80 ms to 2 s); smaller chunks mean less context and lower delay.
- Automatic speech recognition (ASR): software that turns speech into text; target-speaker ASR transcribes only the chosen speaker.
- Codec language model: a model that generates compressed audio tokens, similar to how language models generate words, then decoded into sound.
- Intelligibility and perceptual quality: how easily words can be understood, and how natural the audio sounds to listeners.
- Libri2Mix: a standard benchmark of mixed two-speaker audio built from audiobook recordings.
- First-packet latency: the delay before the first output audio appears. · level: research-level

<details><summary>Original abstract</summary>

Generative models have advanced target speaker extraction (TSE), but most condition on the entire input speech and are unsuitable for streaming. With limited context, existing streaming TSE models lose intelligibility and perceptual quality as the chunk shrinks. We propose a streaming generative TSE architecture that integrates target-speaker automatic speech recognition (TS-ASR) to provide reliable semantic conditioning. A TS-ASR model transcribes the target speaker chunk by chunk, and a codec language model generates the target speech frame by frame from the recognized text, target-aware semantic features of the TS-ASR model, and mixture codec tokens. A single model supports chunk sizes from 80 ms to 2 s and offline inference. On Libri2Mix, it outperforms prior streaming generative TSE in intelligibility at every chunk size, with perceptual quality comparable to offline generative models, and runs in real time with low first-packet latency on one GPU. Our code and models are available at https://github.com/AmphionTeam/Listen-Then-Resynthesize.

</details>

## Control systems

### [Learning-based predictive control of the cooling system of a large business center](https://arxiv.org/abs/2612.06214)
*Enrico Terzi, Tommaso Bonetti, Danilo Saccani et al.* · `eess.SY` · arXiv:2612.06214v1 · relevance 0.17

- **In one sentence**: A learning-based model predictive control scheme is designed for the cooling system of a large commercial centre, using data-driven models (LSTM networks selected over ARX, OE and ESN) and handling on/off cooling units as boolean inputs, and is tested on a grey-box model of the plant.
- **In plain words**: This paper looks at how to control the air-conditioning-style cooling system of a large business and shopping complex, where the building's demand, the water flow through a big pipe network, and cooling equipment added by other parties are hard to describe with exact physics. The authors learn a model of the system from operating data, compare several model types, and pick one based on how well it predicts a validation dataset. They then build a controller that decides when to switch cooling units on or off and test it on a simulated (grey-box) version of the plant, where it shows potential gains over the current baseline controller.
- **Why it matters**: Cooling large buildings uses a lot of energy, so better control could matter for running costs and efficiency. The text only reports tests on a grey-box simulation rather than the real plant, so the size of the benefit in practice is not yet shown.
- **Background needed**: - Model predictive control (MPC): a controller that uses a model of the system to predict future behaviour and choose the best control actions over a short horizon, repeating this at each step.
- Data-driven model: a model learned from measured data rather than derived from physical equations.
- ARX / Output Error models: classical linear models that relate past inputs and outputs to future outputs.
- Echo State Networks and LSTM: types of neural networks for sequences; LSTMs are a common type that can capture longer time patterns.
- Grey-box model: a model that combines known physical structure with parameters fitted to data.
- Boolean input: a simple on/off control choice, which makes the control problem harder to solve.
- Validation dataset: data held back from training to check how well a model predicts new situations. · level: research-level

<details><summary>Original abstract</summary>

This paper describes the design of an advanced control algorithm for the cooling system of a large business and commercial center. This complex system comprises phenomena that are difficult to model with physical principles, such as the demand of the users, heat transport phenomena in a large and complex pipe network, and the behaviour of cooling elements installed by third parties. Motivated by these features, a learning-based model predictive control (MPC) approach is proposed in this paper. The data-driven procedure requires only high-level prior information, making it is easy to implement and to replicate on similar systems. Specifically, to derive a dynamic model of the plant, a comparison among AutoRegeressive eXogenous (ARX), Output Error (OE), Echo State Networks (ESN) and Long Short Term Memory (LSTM) neural networks has been performed. The latter have been eventually selected in view of their higher predictive performance on a validation dataset. Then, an output feedback MPC scheme has been designed to cope with the nonlinearity of the model and the presence of boolean control inputs, corresponding to the on/off switching of the cooling units. The resulting MPC algorithm has been tested on a grey-box model of the system, showing significant potential improvements with respect to the baseline controller currently employed.

</details>

### [How and Why to Train Your Control Barrier-Value Function](https://arxiv.org/abs/2612.06244)
*Manuel Hess, Matthew Kim, Dylan Hirsch et al.* · `eess.SY` · arXiv:2612.06244v1 · relevance 0.16

- **In one sentence**: The paper proposes learning Control Barrier-Value Functions with finite-horizon reinforcement learning, then freezing them at a chosen time to build a time-invariant safety filter that tolerates learning error and slack.
- **In plain words**: Safety filters are add-on controllers that override a robot's commands when they would lead it into danger, such as hitting an obstacle. The learned safety rules they rely on are never perfect, and loosening them to keep the controller solvable can let the robot drift toward an obstacle. This paper uses reinforcement learning to learn a time-dependent safety value instead, then fixes it at one chosen time so it can be used as a steady rule, and reports that this eases the tradeoff.
- **Why it matters**: Safety filters that stay solvable under learning errors matter for deploying learned controllers on physical systems. The text reports a simple Dubins car example and experiments on systems with up to 16 states, but it does not say how it compares to every alternative, so its wider significance is for the authors and readers to judge.
- **Background needed**: - Safety filter: a layer that modifies a controller's commands only when needed to stay safe.
- Control barrier function (CBF): a function whose sign separates safe from unsafe states; it is used to enforce safety constraints.
- Quadratic program (QP): an optimization problem solved at each control step; the filter can become infeasible (no valid command exists) when the learned CBF is inaccurate.
- Slack: a relaxation that lets the safety constraint be violated a little, restoring feasibility at the cost of possible drift toward obstacles.
- Hamilton-Jacobi reachability: a method that computes the set of states from which safety can be guaranteed.
- Reinforcement learning (RL): learning a control policy or value function from trial-and-error reward signals.
- Bellman equation: the recursive relation that value functions must satisfy; finite-horizon versions cover a fixed time window rather than an infinite one. · level: research-level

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
| AI industry news | 50 | 45 | 5 |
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
| Biochemistry | 35 | 30 | 2 |
| Pharmacology and drug discovery | 18 | 13 | 1 |
| Computational and systems biology | 206 | 201 | 2 |
| Neuroscience | 185 | 179 | 2 |
| Genetics and genomics | 65 | 61 | 2 |
| Cell and molecular biology | 104 | 98 | 2 |
| Immunology and microbiology | 139 | 133 | 2 |
| Cancer biology | 51 | 45 | 2 |
| Ecology and evolution | 113 | 107 | 2 |
| Plant biology | 40 | 34 | 2 |
| Bioengineering and synthetic biology | 51 | 45 | 2 |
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
