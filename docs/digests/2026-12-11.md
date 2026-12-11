# Research digest · 2026-12-11
<!-- {% raw %} -->

New papers posted from about 2026-12-10 to 2026-12-11 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)** (Computational and systems biology): Scientists often describe how a biological system changes over time using hand-picked equations based on their assumptions. This paper asks whether a computer search for equations that fit the data, called symbolic regression, can recover the right equations from messy, sparse, noisy measurements. The authors tested it on several known biological models and found that how frequently the system is measured mattered most. In a blood clotting example, the method produced several candidate models that fit the data but work differently from an earlier published model.
- **[TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)** (Computational and systems biology): Cells control which genes are switched on through networks in which regulatory proteins (transcription factors) turn other genes up or down. This paper proposes a computer method, TopGAE, that tries to work out these directed control links from single-cell gene activity measurements, which are noisy and sparse, while also using an incomplete prior map of likely links. The authors report that it performed best among eight methods on curated datasets and held up under subsampling, and on human embryonic stem cell perturbation experiments it scored better than using the prior map alone.
- **[Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)** (Combinatorics): The paper is about a family of highly symmetric networks, built from arithmetic over finite fields, whose key property is how short their shortest cycles can be (their "girth"). A conjecture from 1995 predicted the exact girth for these networks, and it was still open in general. The authors show the prediction holds in the special case where the underlying arithmetic is done in characteristic 2.

## Probability

### [Convergence of Particle Systems to the Porous Medium Equation in the Full Moderate Interaction Regime](https://arxiv.org/abs/2612.15945)
*Inwon Kim, Sangmin Park* · `math.AP` · arXiv:2612.15945v1 · relevance 0.22

- **In one sentence**: The paper proves convergence of interacting particle systems with short-range anti-crowding interactions to the porous medium equation (and related free-boundary problems) in the full moderate interaction regime, claiming optimal dependence on the particle number N and interaction length ε, via a generalized modulated free energy and its dissipation along the particle flow.
- **In plain words**: The paper studies systems of many particles that push away from close neighbours, so they spread out. When there are very many particles and the interaction range shrinks, the crowd's density should follow a smooth spreading equation, the porous medium equation, which describes things like fluid seeping through soil. The authors show this limit holds across the full range of how N and ε may scale together, which the text describes as optimal.
- **Why it matters**: Earlier results in this line of work, going back to Oelschläger in 1985, established the limit only under narrower scaling conditions, so extending it to the full range is the claimed advance. The text does not report the exact scaling conditions or quantitative rates, so the scope of the improvement cannot be judged from this abstract alone.
- **Background needed**: - Interacting particle system: many random particles whose motion depends on their neighbours.
- Mean-field / hydrodynamic limit: letting the particle count go to infinity to get a deterministic density equation.
- Porous medium equation: a nonlinear diffusion equation where density spreads with a degenerate, non-linear speed; it can produce sharp free boundaries.
- Relative entropy and free energy: measures of how far one probability distribution is from another; used here as a Lyapunov-type quantity that should decrease over time.
- Modulated free energy: a version of that quantity adjusted by a reference profile, following Serfaty and Bresch–Jabin–Wang.
- Gradient flow: dynamics that descend an energy landscape, which gives the dissipation estimate its structure.
- Moderate interaction regime: a scaling where interaction range ε shrinks slowly relative to the particle number N. · level: research-level

<details><summary>Original abstract</summary>

In this paper we study interacting particle systems that exhibit anti-crowding effects by pressure from nearby neighbors. The particle distribution then converges to degenerate diffusion and free-boundary problems in the macroscopic limit, where the number of particles $N$ goes to infinity and interaction length $\varepsilon$ tends to zero. Our results establish the optimal version of convergence results in terms of $N$ and $\varepsilon$, which have been actively pursued since the pioneering work of Oelschl\"{a}ger [Z. Wahrsch. Verw. Gebiete 69 (1985), 279--322]. Our approach builds on the notion of generalized modulated free energy, which approximates the relative entropy between the particle distribution and a modulated Gibbs measure. The core of our argument is then a dissipation estimate of this energy along the particle flow, taking advantage of its gradient flow structure. Our approach is inspired by the work of Oelschl\"{a}ger as well as the modulated (free) energy method of Serfaty and Bresch--Jabin--Wang.

</details>

### [Propagation of chaos for normalized Gaussian attention: noncompact laws and joint limits](https://arxiv.org/abs/2612.16942)
*Soumya Ganguly, Anirvan M. Sengupta* · `math.PR` · arXiv:2612.16942v1 · relevance 0.20

- **In one sentence**: Establishes well-posedness, Wasserstein stability, and propagation-of-chaos bounds (including joint limits in particle number, inverse temperature and time) for a normalized Gaussian attention particle system on R^d, with dimension- and law-dependent conditions, plus empirical Bayes reconstruction bounds for Gaussian priors.
- **In plain words**: The paper studies a system of many interacting particles, where each particle moves toward a softmax-weighted average of the others, a model loosely related to attention in transformers. It asks when the behaviour of a large finite system matches a simpler limiting description as the number of particles grows. The text reports results across many starting distributions, including time-uniform convergence for some cases and conditions under which the match fails.
- **Why it matters**: Attention-style interacting-particle models connect mathematical analysis of transformers with statistical estimation, so the results may matter to both areas. The abstract is dense, and I cannot judge from it how the results compare with prior work or how far they extend beyond the stated settings.
- **Background needed**: - Propagation of chaos: the property that, for many interacting particles, any few of them behave like independent copies of a single limiting process as the number of particles grows.
- Normalized Gaussian attention: each particle's update is a weighted average of the others, with weights from a Gaussian kernel divided by their total (a softmax-like normalization).
- Inverse temperature: a parameter controlling how sharply the weights favour nearby particles; larger values mean sharper weighting.
- Bandwidth: the width of the Gaussian kernel.
- Wasserstein distance: a way of measuring how far apart two probability distributions are, based on the cost of moving mass.
- Well-posedness: existence and uniqueness of solutions that depend stably on the starting data.
- Empirical Bayes: estimating a prior distribution from data and then using it to compute posterior estimates.
- Posterior mean and excess risk: the average-value estimate under the posterior, and how much worse an estimator performs than the best possible one. · level: research-level

<details><summary>Original abstract</summary>

We study propagation of chaos for normalized Gaussian attention on R^d in discrete and continuous time. For initial laws with finite first moment, we prove global well-posedness, quantitative Wasserstein stability, and fixed-bandwidth propagation of chaos. We give sharp empirical approximation bounds in truncated Wasserstein distances for laws with bounded first moment. We obtain quantitative propagation of chaos in joint limits where particle number, inverse temperature, and time may grow. Admissible inverse-temperature ranges depend on the initial law and improve for compactly supported and Gaussian laws, certain orthogonal products, and Gaussian mixtures. Results include uniform-in-time convergence for compactly supported laws at fixed bandwidth and for products of uniform laws on positive-dimensional spheres at logarithmic inverse temperatures. For Gaussian laws, we obtain convergence on polynomially growing time intervals and uniform-in-time convergence of the maximum coupled trajectory error under explicit conditions. For atomic, mixed, and singular continuous initial laws, propagation of chaos holds on bounded rescaled time intervals for arbitrary vanishing bandwidths. Conversely, for every such initial law, the maximum particle displacement vanishes in mean and almost surely when inverse temperature grows sufficiently rapidly relative to particle number. We give dimension-dependent conditions for failure of chaos for Gaussian and spherical laws. For empirical Bayes estimation, we prove quantitative reconstruction and posterior-mean bounds for Gaussian priors with arbitrary covariance. We construct data-dependent stopping rules and determine optimal orders of reconstruction error and excess squared risk among common scalar stopping rules for positive-definite anisotropic and intermediate-rank priors, including dependence on the admissible stopping horizon.

</details>

## Differential geometry

### [Minimal surfaces associated with stable harmonic convex mappings](https://arxiv.org/abs/2612.16103)
*B. Bhowmik, S. Majee* · `math.DG` · arXiv:2612.16103v1 · relevance 0.26

- **In one sentence**: The paper shows that minimal surfaces built as graphs over the range of stable harmonic convex mappings, and the minimal surfaces obtained from them by a convolution operation, are graphs over convex domains and hence globally area-minimizing, and it gives examples.
- **In plain words**: The paper studies "soap-film" shapes: surfaces that take up the least area for their boundary, described as graphs (height over a flat region). It asks what happens when you transform such a surface with a specific averaging-type operation called convolution. The authors report that, under the stated conditions, the resulting surfaces are still graphs over convex regions and therefore minimize area globally, and they give explicit examples.
- **Why it matters**: Showing that a family of minimal surfaces is globally area-minimizing is a precise, checkable statement about when a soap-film-like surface is truly the least-area option. The text does not indicate wider applications, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Minimal surface: a surface with zero mean curvature, locally the least-area shape for its boundary (like a soap film).
- Graph: a surface written as height z = f(x, y) over a flat planar domain.
- Harmonic mapping: a map between planes whose coordinate functions satisfy Laplace's equation; a "harmonic convex" map has a convex image region.
- Stable: a mapping that cannot be locally perturbed to reduce the relevant energy; a technical condition used here.
- Convolution operation: a way of combining two functions by a weighted average, here used to produce new surfaces from old ones.
- Globally area-minimizing: no other surface with the same boundary has less area, not just locally. · level: research-level

<details><summary>Original abstract</summary>

We prove that if a minimal surface $X$ is represented as a graph over the range of a stable harmonic convex mapping, then the minimal surfaces generated from $X$ by means of a certain convolution operation are graphs over convex domains, and therefore, are globally area-minimizing. We also derive that all associated minimal surfaces of a minimal graph over the range of stable harmonic convex mappings are globally area-minimizing. Furthermore, we generate examples of stable harmonic convex mappings and associated globally area-minimizing surfaces.

</details>

### [A class of compact complex manifolds covered by Lie groups](https://arxiv.org/abs/2612.16757)
*Kexiang Cao, Fangyang Zheng* · `math.DG` · arXiv:2612.16757v1 · relevance 0.18

- **In one sentence**: The paper gives necessary and sufficient conditions for simply-connected solvable Lie groups with an abelian codimension-two ideal and non-abelian quotient, equipped with a complex structure, to admit cocompact lattices, across the generic, half-generic, degenerate, and J-invariant cases.
- **In plain words**: The paper studies a particular family of smooth shapes with a built-in complex structure, which is a way of making each direction behave like a complex number. It asks when such a shape can be cut down to a compact quotient by a discrete symmetry group, much like a torus is obtained from a plane. For each of the known types of complex structure on these shapes, the authors state an exact condition for when this is possible.
- **Why it matters**: The text only gives the problem statement and the form of the results, so the specific conditions and their consequences are not visible here. It sits within the study of compact complex solvmanifolds, a niche area of complex geometry, and its wider impact is unclear from this excerpt alone.
- **Background needed**: - Lie group: a smooth group whose elements vary continuously, such as rotations.
- Lie algebra: the linear-algebra object that encodes the infinitesimal structure of a Lie group.
- Complex structure: a rule that turns each tangent direction into a 'rotation by 90 degrees', making the space locally look like complex space.
- Lattice (cocompact): a discrete subgroup whose quotient is compact, analogous to how integer translations cut the plane into a torus.
- Solvable, nilpotent, step: ways of measuring how far a group is from being abelian (commuting); step 2 or 3 means a bounded number of layers of non-commutativity.
- Codimension two ideal: a commuting subspace missing two dimensions, forming a normal subgroup. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a simply-connected Lie group of real dimension $2n$, whose Lie algebra $\g$ contains an abelian ideal $\aaa$ of codimension two and admits a complex structure $J$. We study the existence of cocompact lattices in $G$ when $\g/\aaa$ is non-abelian, in this case $\g$ is not nilpotent but is solvable of step at most $3$. Cao and Zheng studied the complex structures $J$ on such $\g$ and divided them into three cases when $J\aaa \neq \aaa$: the generic, the half-generic, and the degenerate cases. When $J\aaa = \aaa$, the situation is simpler and was studied by Guo and Zheng earlier. For each type of $J$, we give in this paper the necessary and sufficient condition for $G$ to admit a cocompact lattice. We will discuss the biholomorpism type of $(G,J)$ and the topology of the compact quotients, and will also give a number of explicit examples. They form a special class of complex solvmanifolds of step $2$ or $3$.

</details>

## Partial differential equations

### [Global Well-Posedness for the Quintic Neumann Wave Equation in the 3D Friedlander Model](https://arxiv.org/abs/2612.15869)
*Len Meas* · `math.AP` · arXiv:2612.15869v1 · relevance 0.17

- **In one sentence**: The paper proves global-in-time well-posedness in the energy space for the defocusing energy-critical quintic wave equation with homogeneous Neumann boundary conditions on the three-dimensional Friedlander cylindrical model domain with metric Δ = ∂x² + (1+x)∂y² + ∂z².
- **In plain words**: This paper studies how a wave, such as a ripple or sound pulse, moves inside a region with a curved-edged boundary where the wave is not allowed to leak out or pass through. The authors show that, for a specific nonlinear wave equation in this setting, solutions exist and stay well-behaved for all time, starting from energy-bounded initial data. The text describes the proof as combining several known estimate tools rather than introducing a new physical result.
- **Why it matters**: Global well-posedness for nonlinear waves at the energy-critical level is a hard, technical question, so a result for a boundary-value problem of this type is of interest to specialists in dispersive PDEs. The text does not discuss applications, and it is unclear from the excerpt how far the method extends beyond this model geometry.
- **Background needed**: - Wave equation: describes vibrations and propagating disturbances; here the solution u evolves in time.
- Nonlinear term: the quintic power of u makes the equation interact with itself; "defocusing" means the nonlinearity tends to spread energy out rather than concentrate it.
- Energy-critical: the scaling matches the energy norm exactly, which makes global control delicate.
- Neumann boundary condition: the normal derivative of the solution vanishes on the boundary, i.e., no flux through the edge.
- Friedlander model: a cylindrical-type domain with a curved boundary, used as a standard test geometry.
- Well-posedness: solutions exist, are unique, and depend continuously on the starting data.
- Strichartz and dispersive estimates: bounds on how waves spread and decay over space and time, used to control solutions.
- Morawetz multiplier: an integral identity used to show that energy cannot concentrate, a standard tool in wave theory.
- Burq, Lebeau, Planchon and related works: prior papers on wave equations in domains with boundaries, whose trace estimates the authors adapt. · level: research-level

<details><summary>Original abstract</summary>

We establish global-in-time well-posedness in the energy space $\mathcal{H}^1_N(\Omega) \times L^2(\Omega)$ for the defocusing energy-critical quintic nonlinear wave equation with homogeneous Neumann boundary conditions in the three-dimensional Friedlander cylindrical model $\Omega = \big\{ \mathbf{x} = (x, y, z) \in \mathbb{R}^3 : x \geq 0, \; (y, z) \in \mathbb{R}^2 \big\}$ equipped with $\Delta = \partial_x^2 + (1+x)\partial_y^2 + \partial_z^2$, which serves as the canonical normal form for cylindrical convex boundaries. The proof combines sharp dispersive and Strichartz estimates without loss of derivatives \cite{Meas2026Neumann}, $L^p$ Neumann elliptic regularity, localized Morawetz multiplier arguments, and boundary trace estimates adapted from Burq, Lebeau, and Planchon \cite{BLP2008} and Burq and Planchon \cite{BP2009}.

</details>

### [Direct proofs of Harnack inequalities for elliptic and parabolic equations in double divergence form](https://arxiv.org/abs/2612.16117)
*Hongjie Dong, Seick Kim, Sungjin Lee* · `math.AP` · arXiv:2612.16117v1 · relevance 0.15

- **In one sentence**: The paper gives direct, compactness-free proofs of Harnack inequalities and Gaussian bounds for nonnegative solutions of elliptic and parabolic equations in double divergence form, under Dini mean oscillation coefficient conditions, and shows the L^1 version of that condition is strictly weaker than the L^p version.
- **In plain words**: This paper is about equations that describe how quantities such as heat or density spread out, where the rules of spreading are written in a particular nested-derivative form. The authors prove a Harnack inequality, which says a positive solution cannot vary too wildly from one nearby point to another, and they do so with direct arguments rather than the indirect ones used before. They also give new proofs of bounds on how the spreading kernel decays, and build an example showing one smoothness condition is genuinely weaker than a closely related one.
- **Why it matters**: Harnack inequalities are a central tool in the theory of partial differential equations, so simpler proofs can make the theory easier to extend to new settings such as systems of equations. The text does not say how far the new methods reach beyond the cases stated, so the wider impact is uncertain.
- **Background needed**: - Partial differential equation (PDE): an equation relating a function to its rates of change in several variables, e.g. heat flow.
- Elliptic vs. parabolic: elliptic equations describe steady states; parabolic ones describe evolution over time (like heat diffusing).
- Double divergence form: a way of writing the operator with derivatives nested twice, which fixes how the coefficients enter.
- Harnack inequality: for nonnegative solutions, values at nearby points are comparable up to a constant.
- Coefficients with Dini mean oscillation: a mild regularity condition on the coefficients, a little weaker than continuity; L^1 vs. L^p refers to how the oscillation is measured.
- Fundamental solution and Gaussian bounds: the response to a point source, and an estimate that it decays like a bell curve.
- Compactness argument: a proof technique that extracts convergent subsequences; the paper avoids it. · level: research-level

<details><summary>Original abstract</summary>

We give direct proofs of the Harnack inequalities for nonnegative solutions of elliptic and parabolic equations in double divergence form without relying on the theory of normalized adjoint solutions or compactness arguments. The coefficients are assumed to have Dini mean oscillation, only in the spatial variables in the parabolic case. We also give alternative proofs of Gaussian bounds for the fundamental solution. The proof of the upper bound uses only an exponential decay estimate and the semigroup property and applies equally to systems. We also construct a counterexample showing that the $L^1$ Dini mean oscillation condition is strictly weaker than its $L^p$ counterpart for every $p>1$.

</details>

## Harmonic analysis

### [A Bridging Identity Between the Group Fourier Transform and the Strichartz Fourier Transform on the Heisenberg Group](https://arxiv.org/abs/2612.17219)
*R. Lakshmi Lavanya* · `math.CA` · arXiv:2612.17219v1 · relevance 0.13

- **In one sentence**: The paper proves a pointwise identity linking the classical Weyl transform and the Strichartz Weyl transform, and uses it to transfer results on the Heisenberg group between the group Fourier transform (GFT) and the Strichartz Fourier transform (SFT) in both directions.
- **In plain words**: This is pure mathematics about a way of breaking functions on a particular curved-space-like group (the Heisenberg group) into frequency pieces. The authors find an exact pointwise identity connecting two such transforms, which earlier work had only related at the level of squared norms. Because the identity runs both ways, results proved for one transform can be carried over to the other.
- **Why it matters**: The identity is a structural link between two existing frameworks, so it may simplify proofs and let known inequalities and multiplier results move between them. The text does not give wider applications beyond this specialist setting, so its reach outside harmonic analysis is unclear.
- **Background needed**: - Heisenberg group: a standard non-commutative group from quantum mechanics and analysis on curved spaces.
- Group Fourier transform (GFT): a generalisation of the Fourier transform to non-commutative groups, whose outputs are operators rather than numbers.
- Strichartz Fourier transform (SFT): a different transform on the same group, which the paper relates to the GFT.
- Weyl transform: an intermediate object linking functions on the group to operators on a Hilbert space.
- Weighted norm inequalities (Pitt, Paley, Heisenberg–Pauli–Weyl): classical bounds that control how a transform's size depends on weights; the paper transfers these.
- Bochner–Riesz threshold: a sharp exponent range where certain frequency-cutoff operators stay bounded.
- Interpolation: a standard technique for proving boundedness between two known endpoints; the paper says it cannot reach the sharp threshold alone. · level: research-level

<details><summary>Original abstract</summary>

We record a pointwise identity relating the classical Weyl transform and the Strichartz Weyl transform, and show that it specialises to an analogous identity relating the classical, operator-valued group Fourier transform(GFT) on the Heisenberg group to the Strichartz Fourier transform(SFT). This sharpens the previously known relation between these two transforms, which held only at the level of squared norms. This bridging identity transports results in both directions. From the GFT-side, it yields simplified, unified proofs of existing SFT results, including Hardy's and Ingham's theorems. It also yields a kernel-free proof that Strichartz Fourier multiplier operators coincide with classical joint spectral multipliers, recovering the $L^p$-boundedness and translation-invariance results of Dasgupta and Gulia without the explicit convolution-kernel computation. The same mechanism yields a positivity transfer and a weighted Plancherel identity linking the SFT to Sobolev norms. Conversely, the same identity transports a family of weighted norm inequalities for the SFT, including Pitt's inequality, a Heisenberg-Pauli-Weyl uncertainty principle, and Paley's inequality, into corresponding statements for the GFT, previously unavailable outside the case $p=q=2$. We carry both the classical and the recent sharp Bochner-Riesz boundedness thresholds for the sublaplacian to the SFT-side, where this result was previously obtained via the Strichartz Weyl transform. We show that interpolation, the natural argument available on the SFT- side alone, cannot reproduce the sharp threshold. We do not reprove the existing theorems on either side. Our contribution is the bridging identity itself, and the two-directional transport of results between the group Fourier transform and the Strichartz Fourier transform.

</details>

### [Strong comparison principles for the homogeneous fractional $p$-Laplace equation and applications](https://arxiv.org/abs/2612.16154)
*Jiang Li, Zhuang Wang* · `math.AP` · arXiv:2612.16154v1 · relevance 0.11

- **In one sentence**: The paper proves a strong comparison principle for fractional p-harmonic functions (solutions of a nonlocal, nonlinear generalization of the Laplace equation) and uses it for three applications: maxima, gradient maximum principle, and affine rigidity of Lipschitz solutions.
- **In plain words**: The paper studies smooth-like "balanced" functions that solve a nonlocal version of the equation governing steady states such as heat or elastic equilibrium, where a point's value depends on values far away as well as nearby. If one such function lies below another and they touch at a single point inside a region, the authors show they must coincide everywhere. They then use this rule to answer three questions about when maxima, gradients, and linear-type behavior of such functions can be controlled.
- **Why it matters**: A strong comparison principle is a basic rigidity tool in nonlinear PDE theory, so it matters for understanding the structure of these solutions. The text does not indicate applications beyond the three stated in the paper, so wider impact is unclear.</why>
<parameter name="background">- Laplace equation: the basic equation whose solutions are "harmonic" functions; the p-Laplacian is a nonlinear generalization.
- Fractional operators: these describe interactions over long distances, unlike the local Laplacian.
- Sobolev-type spaces W^{s,p}: function classes measuring smoothness and integrability of order s and exponent p.
- Comparison principle: if one solution lies below another and they agree at one point, they must be identical.
- Lipschitz function: a function whose slope is bounded.
- Affine rigidity: the conclusion that a function must be a straight (linear plus constant) function.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish a strong comparison principle for fractional $p$-harmonic functions. More precisely, for $n\ge1$, $0<s<1$, $1<p<\infty$ and a nonempty open set $\Omega\subset\mathbb R^n$, let \[ u,v\in W^{s,p}_{\mathrm{loc}}(\Omega) \cap L_{sp}^{p-1}(\mathbb R^n), \qquad u\le v\quad\text{a.e. in }\mathbb R^n, \] be fractional $p$-harmonic functions in $\Omega$. We prove that if $u(x_0)=v(x_0)$ at some $x_0\in\Omega$, then $u=v$ almost everywhere in $\mathbb R^n$ and pointwise in $\Omega$. {Furthermore, we present three applications of our comparison principles. First, we give a necessary and sufficient condition for finite maxima of fractional \(p\)-harmonic functions to remain fractional \(p\)-harmonic. Second, we establish a maximum principle for the gradients of fractional $p$-harmonic functions. Third, we establish an affine rigidity result for Lipschitz fractional \(p\)-harmonic functions attaining their Lipschitz constant at two distinct points, with at least one of the points lying in \(\Omega\).

</details>

## Complex analysis

### [Rouch\'e's theorem for meromorphic functions: two proofs and a pointwise caveat](https://arxiv.org/abs/2612.15893)
*Marco C. Mandap (Bulacan State University)* · `math.CV` · arXiv:2612.15893v1 · relevance 0.11

- **In one sentence**: The paper gives two proofs of a meromorphic version of Rouché's theorem (allowing poles inside the disk, with the zero-count conclusion stated on positive parts of divisors), reduces the case to the holomorphic one by clearing poles with a polynomial, and points out that a naive pointwise formulation fails without a normal-form hypothesis.
- **In plain words**: The paper is about a classic counting tool in complex analysis: Rouché's theorem says that if one function is small compared with another on the edge of a disk, the two have the same number of zeros inside. It extends this to functions that may blow up at some points (poles) inside the disk, and it gives two proofs of that extension. It also shows, with a simple example, that a naive version of the boundary condition stated pointwise can give the wrong answer unless an extra normalization assumption holds.
- **Why it matters**: The result is a careful, self-contained treatment of a standard theorem and a caveat about how its hypotheses are phrased, which may be useful to teachers and to anyone applying the theorem. The text does not indicate any wider impact or connection beyond this area, so its significance beyond clarification is unclear.
- **Background needed**: - Holomorphic function: a function of a complex variable that is smooth (differentiable) everywhere in a region.
- Meromorphic function: like holomorphic, but allowed to have isolated poles, points where it blows up.
- Zero and pole: points where a function equals zero, or grows without bound; counted with multiplicity.
- Divisor: a bookkeeping list recording zeros (positive) and poles (negative) with their multiplicities.
- Argument principle: a result relating the number of zeros minus poles inside a contour to how the function winds around zero along that contour.
- Contour integral: adding up values of a function along a closed path in the complex plane.
- Germ: the behavior of a function near a single point, as opposed to its values on a whole set. · level: intermediate

<details><summary>Original abstract</summary>

Rouch\'e's theorem is usually stated for holomorphic functions: if $|g| < |f|$ on the boundary of a disk, then $f$ and $f+g$ have the same number of zeros inside. We give two complete proofs of the meromorphic zero-count form, in which $f$ may have poles inside the disk and $g$ is analytic, and in which the conclusion is the equality of the positive parts of the divisors. The first proof uses a homotopy of contour integrals and a contour-divisor bridge; the second uses a principal logarithm and the argument principle. Both reduce the meromorphic case to the analytic one by clearing the poles with an explicit polynomial. We then explain a pointwise caveat: the boundary inequality is a statement about values, while the divisor is germ-determined, and the naive pointwise formulation is false without a normal-form hypothesis. An elementary counterexample isolates the mechanism. We close with a survey of the argument principle and related Rouch\'e-type theorems.

</details>

### [Holomorphic retracts of Cartan domains of type IV](https://arxiv.org/abs/2612.15783)
*Gargi Ghosh, W{\l}odzimierz Zwonek* · `math.CV` · arXiv:2612.15783v1 · relevance 0.10

- **In one sentence**: The paper classifies, up to automorphism, all holomorphic retracts of the Lie ball L_n (a Cartan domain of type IV) and gives the associated holomorphic retractions, showing each such retract is biholomorphic to a smaller Lie ball L_k or to a complex unit ball B_k with k at most n/2.
- **In plain words**: This paper studies a specific shape in complex space, the Lie ball, which is a higher-dimensional relative of the round ball. It asks which smaller pieces sit inside this shape in a way that can be reached by a smooth, structure-preserving "squashing" map that leaves those pieces fixed. The author lists all such pieces, up to symmetry-preserving reshaping, and gives the squashing maps explicitly.
- **Why it matters**: A complete list of these sub-pieces and their retraction maps describes the internal structure of these domains, which matters for the broader study of holomorphic maps on bounded domains. The text itself does not state wider applications, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Complex analysis: functions of complex variables that are holomorphic (complex-differentiable).
- Bounded domain: an open region of complex space with finite size, here the Lie ball.
- Cartan domains: a standard family of symmetric bounded domains; type IV is the Lie ball.
- Holomorphic retract: a subset S of a domain D with a holomorphic map from D onto S that fixes every point of S.
- Biholomorphic: two domains are biholomorphic if a holomorphic one-to-one map with holomorphic inverse links them.
- Unit ball B_k: the set of complex k-vectors with Euclidean length less than 1. · level: research-level

<details><summary>Original abstract</summary>

Let $L_n$ denote the Cartan domain of type IV or Lie ball of dimension $n.$ In this article, we explicitly describe all holomorphic retracts (up to an automorphism) of $L_n$ and determine the associated holomorphic retractions. Any holomorphic retract $L_n$ is biholomorphic either to the lower dimensional Lie ball $L_k$ for $1\leq k \leq n$ or to the open unit ball $\mb B_k$ (with respect to the Euclidean norm) in $\mb C^k$ for $1\leq k \le \frac{n}{2}.$

</details>

## Operator algebras and spectral theory

### [The 2-local derivations of C$^{\ast}$-algebras and group algebras](https://arxiv.org/abs/2612.15620)
*Wenbo Huang, Jiankui Li, Shan Li* · `math.FA` · arXiv:2612.15620v1 · relevance 0.23

- **In one sentence**: The paper proves that every 2-local derivation on a C*-algebra or a group algebra is a derivation.
- **In plain words**: The paper studies a kind of "rule of change" for mathematical objects called algebras, which are systems of numbers or operators that can be added and multiplied. A 2-local derivation is a map that obeys the product rule from calculus whenever you look at only two elements at a time. The authors show that for two broad families of these algebras, any such map that works this way is already a true derivation that obeys the rule for all elements.
- **Why it matters**: The result settles a question about when local behaviour forces global behaviour in these algebras, which is a recognised theme in operator algebra research. The abstract gives no wider applications, so its reach beyond this area is unclear.
- **Background needed**: - Algebra: a set of objects that can be added and multiplied.
- Derivation: a map D that satisfies the product rule D(xy) = D(x)y + xD(y), as in calculus.
- Local property: a condition checked on small groups of elements (here, pairs) rather than on all elements at once.
- C*-algebra: a complete algebra of bounded operators closed under taking adjoints, a central object in functional analysis and quantum physics.
- Group algebra: an algebra built from a group, linking abstract group theory with analysis.
- The abstract is very short, so the full proof method and any caveats cannot be judged from this text alone. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that every 2-local derivation on any C$^{\ast}$-algebra or group algebra is a derivation.

</details>

### [Ulam stability characterizes nuclearity for $C^*$-algebras](https://arxiv.org/abs/2612.17058)
*Jean Roydor* · `math.OA` · arXiv:2612.17058v1 · relevance 0.17

- **In one sentence**: The paper proves that a C*-algebra is Ulam stable with respect to von Neumann algebras exactly when it is nuclear, mirroring the known characterization of amenable discrete groups by strong Ulam stability.
- **In plain words**: The paper studies whether "almost" structure-preserving maps between operator algebras (mathematical systems of linear operators on spaces) must be close to genuine structure-preserving maps. It shows that for a whole class of algebras, called nuclear, this always holds, and for the others it fails. For nonnuclear algebras, the authors build examples of approximate maps that cannot be fixed up to become exact ones.
- **Why it matters**: It gives a clean dividing line: nuclearity is characterized by a stability property, parallel to a known result for groups. The text does not indicate further applications beyond this analogy and the link to the local lifting property.
- **Background needed**: - C*-algebra: an algebra of bounded operators on a Hilbert space, closed under adjoint and norm limits.
- von Neumann algebra: a C*-algebra closed in the weak operator topology; the paper's target class.
- Ulam stability: whether a map that approximately satisfies an equation is close to an exact solution.
- *-homomorphism: a structure-preserving map between *-algebras.
- Nuclearity: a tameness condition on C*-algebras, equivalent in many settings to amenability of groups.
- Amenability: a group-theoretic property allowing invariant averaging; the free group on two generators is a standard non-amenable example.
- Free group factor, A**: the bidual (double dual) of A, a von Neumann algebra; used here as a target for embeddings.
- Semifinite factor, complete contraction, local lifting property: specialist notions from operator algebra theory. · level: research-level

<details><summary>Original abstract</summary>

We prove that a $C^*$-algebra is Ulam stable with respect to von Neumann algebras if and only if it is nuclear. This is the $C^*$-algebraic analogue of the characterization of amenability by strong Ulam stability for countable discrete groups. For nuclear $C^*$-algebras, we show that approximate $*$-homomorphisms almost preserve convex combinations in order to approximate them by linear maps. For each nonnuclear $C^*$-algebra $A$, we obtain a measure equivalence embedding of the free group factor $L(\mathbb F_\infty)$ into $A^{**}$. Using this embedding and the failure of the local lifting property for $C^*(\mathbb F_2\times\mathbb F_2)$, we construct almost multiplicative complete contractions from $A$ into a semifinite factor that witness instability.

</details>

## Algebra

### [Every finite-dimensional Lie algebra is a deformation of the abelian Lie algebra](https://arxiv.org/abs/2612.16475)
*A. L. Agore* · `math.RA` · arXiv:2612.16475v1 · relevance 0.22

- **In one sentence**: The paper shows that every n-dimensional Lie algebra arises as a complement of the subalgebra of formal vector fields vanishing at the origin in W_n, describes these as deformations of the abelian algebra of constant vector fields, and relates the linear case to right-symmetric algebras and relative Rota–Baxter operators.
- **In plain words**: The paper studies a classification-style question in algebra: how can all small Lie algebras (a standard kind of algebraic structure describing infinitesimal symmetries) be built from one fixed big algebra of formal vector fields. The authors show that every n-dimensional Lie algebra appears this way, and that the structure of each one can be read off as a controlled twist, or deformation, of the simplest case where all the constant vector fields commute. They also report parallel results for universal enveloping algebras, and a negative result for finite-dimensional Hopf algebras.
- **Why it matters**: The result gives a single geometric model that covers all finite-dimensional Lie algebras, which may help in studying them through vector fields and coordinate changes. The links to pre-Lie and right-symmetric structures and to Rota–Baxter operators suggest connections to other areas of algebra, though the text does not show how far these connections extend.
- **Background needed**: - Lie algebra: a vector space with an antisymmetric bracket operation satisfying the Jacobi identity; it encodes infinitesimal symmetries.
- Formal vector fields: power-series versions of vector fields on n-dimensional space, forming the Lie algebra W_n.
- Complement / factorization: a subalgebra that, together with another subalgebra, spans the whole algebra in a unique way.
- Abelian Lie algebra: one where all brackets are zero; here, constant vector fields.
- Deformation map: a generalization of Chevalley–Eilenberg 1-cocycles, which measure how a structure can be twisted.
- Hopf algebra: an algebra with extra compatible structure, used in quantum groups and related symmetry theory.
- Pre-Lie / right-symmetric algebra: a non-associative product satisfying an identity that is weaker than associativity.
- Rota–Baxter operator: a linear map satisfying a product-type identity, appearing in integrable systems and renormalization.
- Characteristic zero field: a number field setting (such as the rationals or reals) where division by integers is always allowed. · level: research-level

<details><summary>Original abstract</summary>

Let $W_n$ denote the Lie algebra of formal vector fields in $n$ variables over a field $\kk$ of characteristic zero and $L_0$ its subalgebra of vector fields vanishing at the origin. We show that the complements of $L_0$ in $W_n$ are, up to isomorphism, precisely the $n$-dimensional Lie algebras. The Lie bracket of any $n$-dimensional Lie algebra is thereby described as a deformation of the abelian Lie algebra of constant vector fields using deformation maps, a notion that generalizes the Chevalley--Eilenberg $1$-cocycles. Moreover, isomorphic complements are conjugate by a formal change of coordinates, and every isomorphism between them is induced by a unique formal change of coordinates. Similar results hold for universal enveloping algebras, but not for finite-dimensional Hopf algebras: in general, no factorization of a Hopf algebra has all $n$-dimensional Hopf algebras as complements. Finally, we show that the deformation maps with values in the linear vector fields correspond bijectively to the right-symmetric algebra structures on $\kk^n$ and to the relative Rota--Baxter operators of weight zero on $\mathfrak{gl}_n(\kk)$ with respect to its natural module $\kk^n$. The Lie algebras they realize are exactly those admitting a left-symmetric (pre-Lie) structure.

</details>

### [Double Poisson pseudoalgebras over cocommutative Hopf algebras](https://arxiv.org/abs/2612.16816)
*Youjun Tan, Yong Zheng* · `math.RA` · arXiv:2612.16816v1 · relevance 0.16

- **In one sentence**: The paper defines double Poisson H-pseudoalgebras over a cocommutative Hopf algebra H, builds a noncommutative Schouten–Nijenhuis bracket on double H-pseudoderivations, and uses the resulting calculus to recast the double Jacobi identity and to construct Hamiltonian equations and integrable hierarchies.
- **In plain words**: This is abstract algebra work that generalizes a structure called a Poisson algebra, a set of rules for combining quantities that appear in classical and quantum mechanics, to a noncommutative and more general setting. The authors show how these structures arise from the representations of the algebra and how they can be used to write down equations of motion and families of integrable systems, which are systems that can be solved exactly. The text is a dense formal treatment and does not report numerical experiments.
- **Why it matters**: It extends the theory of Poisson structures to noncommutative settings, which may matter for noncommutative geometry and for integrable systems in mathematical physics. The text does not show how far these constructions reach beyond the framework it sets up, so the practical significance is uncertain.
- **Background needed**: - Algebra: a vector space with a multiplication; "noncommutative" means order of multiplication matters.
- Poisson algebra: an algebra with an extra bracket that satisfies the Jacobi identity, the consistency rule for brackets; it underlies Hamiltonian mechanics.
- Hopf algebra: an algebraic structure that generalizes symmetry groups; cocommutative means a symmetry condition holds on it.
- Derivation: a rule that differentiates products, generalizing the ordinary derivative.
- Vertex algebra / pseudoalgebra: a framework from conformal field theory that encodes differential structure.
- Integrable hierarchy: a family of compatible evolution equations that admit exact solutions. · level: research-level

<details><summary>Original abstract</summary>

We introduce double Poisson $H$-pseudoalgebras over a cocommutative Hopf algebra $H$, generalizing double Poisson algebras, double Poisson vertex algebras and double multiplicative Poisson vertex algebras, and prove that their representation algebras carry Poisson $H$-pseudoalgebra structures. To relate double Poisson $H$-pseudoalgebra structures to noncommutative bivectors, we construct a double Schouten--Nijenhuis $H$-pseudobracket on the tensor algebra of double $H$-pseudoderivations for finitely generated $H$-differential algebras and relate this tensor algebra to multi-fold $H$-pseudobrackets. The associated noncommutative differential calculus shows that the double Jacobi identity is equivalent both to closure of the graph under the Dorfman $H$-pseudobracket and to compatibility of the double Koszul and Schouten--Nijenhuis $H$-pseudobrackets. As an application, we use the Lie algebra of local functionals induced by a double Poisson $H$-pseudobracket and its action on the underlying algebra to formulate Hamiltonian equations associated to double Poisson $H$-pseudoalgebras and construct integrable hierarchies from operators in a smash product.

</details>

## Representation theory

### [Quantum and $\imath$quantum dualities for metaplectic Gelfand--Graev spaces](https://arxiv.org/abs/2612.16767)
*Valentin Buciumas* · `math.RT` · arXiv:2612.16767v1 · relevance 0.16

- **In one sentence**: The paper builds actions of the affine quantum group U_q(sl_m-hat) (for metaplectic GL_r) and an affine iquantum group of type AIII (for metaplectic Sp_2r) on Iwahori and spherical components of Gelfand-Graev spaces, compatible with the Hecke algebra action, and uses these to identify endomorphism algebras, Fock spaces, and Whittaker model dimensions.
- **In plain words**: This work is about the symmetry structure behind certain mathematical objects that arise in the study of "metaplectic" groups, which are twisted versions of familiar symmetry groups over p-adic number fields (number systems used in number theory). The author and collaborators show that these objects carry actions of quantum groups, which are deformed versions of classical symmetry groups from algebra and physics. Using this, they link certain p-adic operators to known matrices from quantum algebra, and they connect the dimensions of Whittaker models (a way of encoding representations through special functions) to dimensions of representations of these quantum groups.
- **Why it matters**: It links three areas, p-adic representation theory, quantum groups, and combinatorics of Fock spaces, and gives a route to computing dimensions in type A using existing results by Frenkel-Mukhin and Nakajima. The text does not claim wider consequences, and the new proofs of results from Gao-Gurevich-Karasiewicz are presented as a secondary contribution.
- **Background needed**: - Representation theory: studying groups through the linear actions (representations) they have on vector spaces.
- p-adic fields: number systems completing the rationals with respect to a prime-based size measure; the setting for the groups here.
- Metaplectic cover: a non-trivial twisted extension of a classical group (here GL_r and Sp_2r), a central object of study.
- Gelfand-Graev space / Whittaker model: a space of functions encoding a representation through a special character; its dimension is the key invariant.
- Iwahori and spherical components: two standard pieces of a representation, tied to special (Iwahori or maximal compact) subgroups.
- Hecke algebra: an algebra of operators acting on these pieces, the structure the actions must commute with.
- Quantum groups and iquantum groups: deformations (with a parameter q) of Lie algebra symmetries; iquantum groups are a twisted variant tied to symmetric pairs.
- R-matrices and K-matrices: solutions of algebraic equations from quantum integrability that encode symmetry-compatible maps.
- Fock spaces and quantum affine Schur algebras: combinatorial models from representation theory of quantum groups. · level: research-level

<details><summary>Original abstract</summary>

We study the Iwahori and spherical components of the Gelfand-Graev space associated to Savin's metaplectic $n$-cover of $\operatorname{GL}_r$ and the metaplectic $n$ cover of $\operatorname{Sp}_{2r}$ over a local non-archimedean field. The structure of these spaces as modules over the corresponding Hecke algebras has been described by the work of Gao-Gurevich-Karasiewicz and the author and Patnaik. Using affine Schur-Weyl dualities, we endow these spaces with actions of quantum group $U_q(\widehat{\mathfrak{sl}}_{m})$ in the case of $\operatorname{GL}_r$ and of an affine $\imath$quantum group $U_q^{\mathfrak{c}}(\widehat{\mathfrak{sl}}_{m})$ of type AIII in the case of $\operatorname{Sp}_{2r}$; the actions commute with the action of the corresponding Hecke algebra. Under these identifications, $p$-adic intertwining operators can be connected to R-matrices and K-matrices. As applications, we identify the endomorphism algebras of the Iwahori Gelfand-Graev space over the Iwahori Hecke algebra in terms of quantum affine Schur algebras of type A or C, and we identify the spherical Gelfand-Graev module with the finite Fock space of Kashiwara-Miwa-Stern or with a new type C analogue. We show that dimensions of Whittaker models for Iwahori-spherical representations of the two metaplectic groups can be identified with dimensions of certain representations of affine ($\imath$)quantum groups. In type A, these dimensions are computable by the work of Frenkel-Mukhin and Nakajima. Some of the results in type A are proved by Gao-Gurevich-Karasiewicz, for which we give new proofs.

</details>

### [Regularity of vertex operator algebras and their fixed-point subalgebras](https://arxiv.org/abs/2612.16197)
*Jiancai Sun, Ruochen Yang* · `math.QA` · arXiv:2612.16197v1 · relevance 0.16

- **In one sentence**: For a simple vertex operator algebra of CFT type with a finite group G of automorphisms, the paper proves (without assuming self-contragredience) that V is regular if and only if the fixed-point subalgebra V^G is regular.
- **In plain words**: This paper is about a family of algebraic structures that mathematicians use to model symmetries in two-dimensional quantum field theory. It asks when such a structure is "regular," a strong niceness property, and whether that property survives when you keep only the part of the structure left unchanged by a finite group of symmetries. The authors show that the original structure is regular exactly when this symmetric part is regular.
- **Why it matters**: The result connects the structure of a algebra to that of its subalgebra of symmetric elements, which is a standard tool in building new algebras from old ones. The text does not say how widely the result will be used, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Vertex operator algebra: an algebraic object encoding the chiral part of a two-dimensional conformal field theory (a model of physics on a line or surface).
- CFT type: a grading condition where the lowest-degree piece is one-dimensional and the rest is non-negative.
- Automorphism: a structure-preserving relabelling of the algebra; a finite group G acts by such relabellings.
- Fixed-point subalgebra V^G: the elements left unchanged by every symmetry in G.
- Regular: a strong finiteness and completeness property of the representation theory; it implies every module is a direct sum of simple ones.
- Self-contragredient: a condition relating the algebra to its dual representation; the paper drops this assumption. · level: research-level

<details><summary>Original abstract</summary>

Let $(V,Y,\mathbf{1},\omega)$ be a simple vertex operator algebra of CFT type, and let $G$ be a finite subgroup of $\mathrm{Aut}(V,\omega)$. We prove, without assuming that $V$ is self-contragredient, that $V$ is regular if and only if the fixed-point subalgebra $V^G$ is regular. In particular, the fixed-point subalgebra of a regular vertex operator algebra of CFT type under any finite group of automorphisms is regular.

</details>

## Number theory

### [Trilinear Rankin--Cohen Brackets via Representation Theory](https://arxiv.org/abs/2612.16919)
*Andrei Mandelshtam, Shaul Zemel* · `math.NT` · arXiv:2612.16919v1 · relevance 0.38

- **In one sentence**: The paper constructs minimal trilinear Rankin–Cohen-type operators on modular forms using vector-valued modular forms, and defines maps to be used in a follow-up paper on multilinear operators.
- **In plain words**: Modular forms are highly structured functions that appear throughout number theory. This paper builds new ways of combining three such functions at once to produce another modular form, using a tool from representation theory (a way of studying symmetry through linear algebra) that packages the functions into vector-valued ones. The authors describe the combinations they construct as minimal, and they set up maps that a companion paper will use to handle more than three functions.
- **Why it matters**: Operators that combine modular forms are a central tool for studying them, so extending the classical two-function constructions to three functions is a natural step. The text is short and does not state specific results or applications, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Modular forms: special complex functions with strong symmetry under a group of transformations, central to number theory.
- Rankin–Cohen brackets: known operators that combine two modular forms into a new one.
- Trilinear / multilinear: operations that take three (or more) inputs and are linear in each input.
- Vector-valued modular forms: modular forms whose outputs are vectors, used here to organize the constructions.
- Representation theory: the study of symmetry groups through their actions on vector spaces. · level: research-level

<details><summary>Original abstract</summary>

We construct minimal trilinear operators on modular forms using vector-valued modular forms, and define maps that will be used in a sequel paper for considering multilinear operators of more modular forms.

</details>

### [Integral of meromorphic modular forms via a two-variable kernel](https://arxiv.org/abs/2612.17278)
*Kam Cheong Au* · `math.NT` · arXiv:2612.17278v1 · relevance 0.24

- **In one sentence**: The paper evaluates real parts of integrals of meromorphic modular forms with poles at CM points, expressing them via real-analytic Eisenstein series and, for small class groups, via Dirichlet L-functions, using a two-variable kernel and a creative-telescoping identity.
- **In plain words**: The paper studies a specific kind of integral over special symmetric functions on the complex plane (modular forms that are allowed to blow up at certain points). The authors find closed-form values for the real parts of these integrals under a stated condition, namely that a certain space of cusp forms is trivial. When the blow-up points are at special "CM" points and the class group is small, the values can be written using Dirichlet L-functions, and the text says some of these examples are new to the literature.
- **Why it matters**: Explicit evaluations linking integrals of modular forms to L-values are a long-standing theme in number theory, so exact formulas of this kind are useful reference points. The abstract also mentions links to magnetic modular forms, non-critical L-values, Shintani L-functions and polylogarithms, but the text does not show how deep these connections go, so their significance is unclear from the abstract alone.
- **Background needed**: - Modular forms: highly symmetric complex functions on the upper half-plane, with a transformation rule under a group of matrices.
- Meromorphic: allowed to have poles (points where the function blows up).
- CM points: special points tied to imaginary quadratic fields, where the function has extra algebraic structure.
- Class group: a finite group measuring how far a number field is from having unique factorization; "small" means it has few elements.
- Cusp forms and Eisenstein series: two families of modular forms; cusp forms vanish at the boundary, Eisenstein series do not.
- Dirichlet L-functions: infinite series attached to number-theoretic characters, central to analytic number theory.
- Creative telescoping: a technique for proving identities by finding a simpler expression whose differences telescope to the target. · level: research-level

<details><summary>Original abstract</summary>

We evaluate the real parts of a class of integrals of meromorphic modular forms in terms of real-analytic Eisenstein series, provided the corresponding cusp space is trivial. When the poles lie at CM points and the class group is small, we obtain explicit evaluations in terms of Dirichlet $L$-functions, including examples that have not yet been recorded in the literature. Our method uses a two-variable integration kernel and a creative-telescoping style identity. We also discuss connections to magnetic modular forms, non-critical $L$-values of CM forms, Shintani $L$-functions, and the algebraic theory of polylogarithms.

</details>

## Algebraic geometry

### [A $(-2)$-shifted symplectic structure for the $PU(r)$ monopole equations](https://arxiv.org/abs/2612.15810)
*Martijn Kool, Jan Manschot, Richard P. Thomas* · `math.AG` · arXiv:2612.15810v1 · relevance 0.16

- **In one sentence**: The paper builds a new enumerative invariant on complex algebraic surfaces from nonabelian Seiberg-Witten equations and a (-2)-shifted symplectic structure, using a C* action to reduce instanton invariants to Hilbert scheme integrals.
- **In plain words**: This work is about counting special geometric objects on surfaces, the kind of counting that mathematicians use to build invariants (numbers that describe a surface's shape). The authors use equations borrowed from physics, the nonabelian Seiberg-Witten equations, to set up a new counting framework. They report that it reduces these counts to integrals over Hilbert schemes (spaces that parametrise collections of points), and that it recovers and extends several known results.
- **Why it matters**: The text claims a simpler proof of Mochizuki's formula, two generalisations, and links to Donaldson and Seiberg-Witten invariants, which are central to the study of four-dimensional spaces. It also proposes that the invariants give a mathematical definition of a physics partition function for a supersymmetric gauge theory with matter, a connection whose strength the abstract does not establish.
- **Background needed**: - Algebraic surfaces: two-dimensional complex geometric spaces.
- Moduli space: a space whose points are classified families of geometric objects, here sheaves (generalised bundles).
- Invariants (Donaldson, Seiberg-Witten, Vafa-Witten): numbers attached to a surface that are unchanged under deformation, used to distinguish surfaces.
- Seiberg-Witten equations: equations from physics whose solutions give invariants of four-dimensional spaces.
- Shifted symplectic structure: an advanced derived-geometry notion generalising the symplectic form that makes moduli spaces behave like objects with a built-in duality.
- C* action: a rescaling symmetry of a space whose fixed points simplify calculations (localisation).
- Partition function: a quantity from physics encoding the total contribution of all configurations of a theory.
- Hilbert scheme: a space parametrising subschemes (finite point configurations) of a given space. · level: research-level

<details><summary>Original abstract</summary>

We define a new enumerative sheaf theory on algebraic surfaces using nonabelian Seiberg-Witten equations and $(-2)$-shifted symplectic structures. The compact moduli space admits a $\mathbb C^*$ action with two fixed loci: the instanton locus (the moduli space of stable sheaves) and the monopole locus parametrising lower rank objects. This ultimately reduces all instanton invariants to known integrals over Hilbert schemes. It gives a much simpler proof of Mochizuki's formula and proves two generalisations. It has applications to the universality of Segre invariants, the equivalence of Donaldson and Seiberg-Witten invariants, and it extends known Vafa-Witten calculations. We argue the invariants provide a mathematical definition of the partition function of topologically twisted $\mathcal N=2$ supersymmetric Yang-Mills theory with gauge group $SU(r)$ and a hypermultiplet in the fundamental representation (SQCD), formulated on an algebraic surface.

</details>

### [Cuspic representation of class-three curves and the attainment problem for numerical ranges](https://arxiv.org/abs/2612.16531)
*Petr Blaschke* · `math.FA` · arXiv:2612.16531v1 · relevance 0.10

- **In one sentence**: The paper completely solves the attainment problem for 3×3 matrices by using a new "cuspic" representation of class-three Kippenhahn curves to give geometric conditions for which convex-type planar sets arise as numerical ranges, and constructs explicit attaining matrices.
- **In plain words**: The paper asks which closed, bounded regions of the complex plane can be produced as the "numerical range" of a small grid of numbers (a 3 by 3 matrix). A numerical range is the set of values you get by taking a matrix, averaging it against a unit vector in a specific way, and recording the complex results. The authors claim a full answer for 3 by 3 matrices, using a new way of describing the boundary curves involved.
- **Why it matters**: Numerical ranges link matrix theory, operator theory and quantum mechanics, so a complete answer for the 3 by 3 case is a clean, concrete result. The text does not say how far the method extends to larger matrices, so its wider reach is uncertain.
- **Background needed**: - Matrix: a rectangular array of numbers that represents a linear map.
- Complex plane: the plane of numbers a + bi, with a real and b imaginary part.
- Numerical range: the set of complex numbers <x, Ax> over unit vectors x, for a matrix A; it is always convex (a single filled, bounded shape).
- Kippenhahn curve: an algebraic curve (defined by a polynomial equation) that bounds the numerical range of a matrix.
- Algebraic curve and "class": a curve given by a polynomial; its class is the number of tangent lines through a generic point, a measure of its complexity here.
- Attainment problem: deciding which shapes can be realized exactly as numerical ranges. · level: research-level

<details><summary>Original abstract</summary>

The attainment problem asks which closed and bounded subsets of the complex plane can be realized as numerical ranges of finite matrices. In this paper, we provide a complete solution to this problem for $3\times3$ matrices. Our approach is based on the study of algebraic curves of class three arising as Kippenhahn curves. We introduce a new representation of these curves, called the cuspic representation, which allows us to formulate necessary and sufficient conditions for attainability in simple geometric terms. Moreover, we explicitly construct a matrix attaining any admissible curve and provide a geometric characterization of the flat portions of its numerical range.

</details>

## Topology

### [Chern-Simons invariants of statistical 3-manifolds](https://arxiv.org/abs/2612.16806)
*Taiju Suzuki* · `math.DG` · arXiv:2612.16806v1 · relevance 0.13

- **In one sentence**: The paper defines an R/Z-valued Chern-Simons invariant for closed oriented statistical 3-manifolds using their torsion-free connection, shows it is unchanged under conformal-projective changes, and proves its critical points are exactly the conformally-projectively flat statistical structures.
- **In plain words**: The paper studies a geometric "shape score" for a three-dimensional space that carries extra structure called a statistical structure, which is a way of describing how directions are compared and how things are transported across the space. The author defines a Chern-Simons invariant, a number taken modulo 1 (so it wraps around like a clock), built from this structure. The main findings are that the score does not change under certain allowed reshapings, and that the configurations where it is stationary are exactly the especially regular, "flat" ones.
- **Why it matters**: It extends a known result by Chern and Simons, who characterized locally conformally flat metrics through this kind of invariant, to the broader setting of statistical manifolds. This may matter for understanding how Chern-Simons theory generalizes beyond ordinary Riemannian geometry, but the text does not show further applications, so the wider significance is uncertain.</否why>
<parameter name="background">- Manifold: a space that locally looks like ordinary Euclidean space; here a closed (compact, without boundary) oriented 3-dimensional one.
- Connection: a rule for comparing vectors at nearby points, which tells you how to move directions across the space.
- Torsion-free connection: a connection without a certain twisting term; it is the kind associated with a statistical structure.
- Statistical structure: a pair of a metric and a torsion-free connection satisfying a compatibility condition, studied in information geometry and affine geometry.
- Conformal-projective change: a reshaping that rescales distances and/or changes the connection in a controlled way while keeping its essential geometry.
- Chern-Simons invariant: a quantity computed from a connection on a 3-manifold, classically used to detect geometric structure; defined modulo 1 here.
- Critical point: a configuration where a functional's first variation vanishes, analogous to a flat spot or peak of a landscape.
- Conformally-projectively flat: the most symmetric local model, analogous to flat space up to these allowed reshapings.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

In this paper, we define an $\mathbb{R}/\mathbb{Z}$-valued Chern-Simons invariant of a closed oriented statistical 3-manifold from the associated torsion-free connection. We first show that this invariant is preserved under conformal-projective changes. Next, viewing this invariant as a functional on the space of all statistical structures on a closed oriented 3-manifold, we prove that its critical points are precisely the conformally-projectively flat statistical structures. This extends the characterization of locally conformally flat metrics by Chern and Simons to statistical manifolds.

</details>

### [Counterexamples to Rognes' connectivity conjecture](https://arxiv.org/abs/2612.16744)
*Benjamin Br\"uck, Jeremy Miller, Kevin Ivan Piterman* · `math.AT` · arXiv:2612.16744v1 · relevance 0.06

- **In one sentence**: The paper disproves Rognes' conjecture that the common basis complex is highly connected for all Euclidean domains and local rings, by exhibiting 15 counterexample rings of integers of quadratic number fields, and finds nonzero high-dimensional rational cohomology of special linear groups for those rings.
- **In plain words**: This paper is about a conjecture in algebraic topology, which studies shapes and their holes, and about algebraic K-theory, which assigns invariants to rings of numbers. The conjecture said that a certain shape built from bases of a ring is very highly connected, meaning it has no holes in low dimensions, for a broad class of rings. The authors show that the conjecture fails for 15 specific rings and also find nonzero classes in certain high-dimensional algebraic invariants of matrix groups for these rings.
- **Why it matters**: The result shows that a conjecture made in the 1990s by Rognes does not hold in the generality stated, which matters for anyone relying on it to compute K-theory. It also answers a question of Brück, Santos Rego and Sroka negatively, linking the topic to the cohomology of special linear groups; the wider implications beyond these cases are not described in the text.
- **Background needed**: - Algebraic K-theory: a family of invariants built from a ring that encode information about its projective modules and matrix groups.
- Rank filtration: a way of splitting K-theory into pieces indexed by rank, whose graded pieces are described by a topological object.
- Common basis complex: a simplicial complex (a shape built from simplices, or triangles and their higher analogues) whose simplices correspond to sets of bases.
- Connectivity: how many dimensions of the shape are free of holes; highly connected means no holes up to a high dimension.
- Euclidean domain: a ring where a division-with-remainder algorithm exists, such as the integers.
- General and special linear groups: groups of invertible matrices (all determinants allowed, or determinant one only).
- Rational cohomology: an algebraic invariant of a group or space computed with rational-number coefficients. · level: research-level

<details><summary>Original abstract</summary>

In the 1990s, Rognes proved that the associated graded of the rank filtration of the algebraic $K$-theory spectrum of a ring is given by the homotopy orbits of the general linear group acting on the suspension of the suspension spectrum of a simplicial complex called the common basis complex. He conjectured that this complex is highly connected for all Euclidean domains and local rings. We disprove this conjecture for 15 Euclidean rings of integers of quadratic number fields. For the same rings, we find nonzero classes in the high-dimensional rational cohomology of special linear groups, which gives a negative answer to a question of Br\"uck--Santos Rego--Sroka.

</details>

## Dynamical systems

### [Second-Type Carleman Linearization of equivariant Dynamical Systems with Permutation Symmetry](https://arxiv.org/abs/2612.15962)
*Panpan Chen, Nader Motee, Qiyu Sun* · `math.DS` · arXiv:2612.15962v1 · relevance 0.19

- **In one sentence**: The paper introduces a symmetry-aware second-type Carleman linearization for analytic nonlinear dynamical systems with permutation symmetry, proving exponential convergence of its finite-section approximation over a finite time interval when the initial state is not too far from the linearization point, and testing it on the Lorenz-96 system.
- **In plain words**: Many nonlinear systems, such as weather-like models, are hard to analyze directly. Carleman linearization replaces them with a larger but linear system by adding extra variables, and this paper shows how to use a system's built-in symmetry to need fewer of those extra variables. The authors study the version built around the starting state rather than an equilibrium point, and report numerical tests on the Lorenz-96 model comparing it with the standard approach.
- **Why it matters**: Reducing the number of auxiliary variables could make linear-style analysis and simulation of symmetric nonlinear systems cheaper, which matters for larger models. The text does not establish how large the practical gain is beyond the Lorenz-96 experiments, so its wider impact is unclear.
- **Background needed**: - Dynamical system: a rule describing how a state (a list of numbers) changes over time.
- Equivariant / symmetry: the rule behaves the same way when the variables are permuted or transformed by a symmetry group, so solutions organize into special subspaces.
- Carleman linearization: turns a nonlinear system into an infinite linear one by stacking powers of the state, then truncates it to a finite size.
- Finite-section approximation: keeping only a finite number of those stacked terms; exponential convergence means the error shrinks quickly as more terms are kept.
- Linearization point: the state (or equilibrium) around which the approximation is built; the "second type" is centered at the initial state.
- Lorenz-96: a standard test model of chaotic atmosphere-like dynamics with cyclic symmetry. · level: research-level

<details><summary>Original abstract</summary>

Equivariant dynamical systems, whose dynamics are equivariant under the action of a symmetry group, arise naturally in numerous applications and exhibit rich structures in which symmetries reduce the effective dimensionality, organize solutions into invariant subspaces, and constrain the possible bifurcation behaviors. In this paper, we propose a symmetry-aware Carleman linearization that incorporates the symmetry structure of the dynamical system to reduce the number of auxiliary variables introduced during linearization, while retaining the exponential convergence of its finite-section approximation. Carleman linearization is commonly classified into two types: one performed around an equilibrium point and the other around the initial state of the dynamical system. In this paper, we introduce a novel Carleman linearization of the second type for nonlinear dynamical systems whose governing vector field is analytic in a neighborhood of the linearization point, and prove that its finite-section approximation converges exponentially over a finite time interval whenever the initial state lies not too far away from the linearization point. Numerical experiments on the Lorenz-96 system are performed to demonstrate the effectiveness of the proposed Carleman linearization and to compare its performance with that of the conventional Carleman linearization.

</details>

### [Computing freezing potentials from prescribed ergodic measures](https://arxiv.org/abs/2612.15809)
*C. Evans Hedges* · `math.DS` · arXiv:2612.15809v1 · relevance 0.12

- **In one sentence**: For a continuous action of a countably infinite discrete amenable group on a compact metric space with bounded upper semicontinuous entropy, the paper constructs a continuous potential, computable from the pair (measure, entropy), for which a prescribed ergodic measure is the unique equilibrium state at every inverse temperature β ≥ 1.
- **In plain words**: The paper is about a question in statistical mechanics applied to dynamical systems: given a particular long-run statistical behaviour (an ergodic measure) of a system that evolves under repeated rules, can one design an energy-like function, called a potential, so that this behaviour is the only stable state once the system is cold enough. The text reports that such a potential can be built and that it depends continuously and computably on the measure and its entropy. The abstract gives only the setting and the general approach, so the details of the construction are not available here.
- **Why it matters**: Ergodic measures and equilibrium states are central to how physicists and mathematicians describe long-run behaviour of chaotic systems, so a way to build a potential that picks out a given behaviour is of interest. The link to computability suggests a question about how far such constructions can be done algorithmically; the abstract does not say what applications it may have beyond this.
- **Background needed**: - Dynamical system: a rule applied repeatedly to points of a space, such as a shuffle or flow.
- Group action: the repeated rule is indexed by a group (here, countably infinite and amenable, meaning it has a suitable averaging property).
- Ergodic measure: a probability distribution on the space that is invariant under the rule and cannot be split into smaller invariant pieces; it describes typical long-run behaviour.
- Entropy: a measure of how much the system mixes or generates new information/disorder.
- Potential and equilibrium state: a potential is an energy-like function; at inverse temperature β, the equilibrium state maximises entropy plus β times the potential's average. Lower temperature (larger β) favours low-energy states.
- Pressure: the optimal value of entropy plus energy term, which the paper assumes can be approximated from above.
- Uniform norm: the largest absolute value of a function, used to measure how close two potentials are.
- Upper semicontinuity: a mild regularity property of the entropy map. · level: research-level

<details><summary>Original abstract</summary>

Given an ergodic measure $\mu$ and its entropy, we compute a continuous potential for which the measure is the unique equilibrium state at every inverse temperature $\beta\geq1$. We can choose this potential as a computable continuous function of the pair $(\mu,h(\mu))$, where the space of potentials carries the uniform norm. We consider continuous actions of countably infinite discrete amenable groups on compact metric spaces with bounded upper semicontinuous entropy. We assume that, given a basic potential, we can compute its norm and approximate its pressure from above. Overt choice gives a freezing potential by a search through open balls.

</details>

## Combinatorics

### [Proof of the girth conjecture for $D(k,q)$ in characteristic 2](https://arxiv.org/abs/2612.15984)
*Chen Zhang, Lingchao Meng, Xiaoyan Cheng et al.* · `math.CO` · arXiv:2612.15984v1 · relevance 0.21

- **In one sentence**: The paper proves the Füredi et al. girth conjecture for the Lazebnik-Ustimenko graphs D(k,q) in the case of characteristic 2 (fields of order a power of two).
- **In plain words**: The paper is about a family of highly symmetric networks, built from arithmetic over finite fields, whose key property is how short their shortest cycles can be (their "girth"). A conjecture from 1995 predicted the exact girth for these networks, and it was still open in general. The authors show the prediction holds in the special case where the underlying arithmetic is done in characteristic 2.
- **Why it matters**: Graphs with large girth and high symmetry matter in coding theory and extremal graph theory, so an exact answer for a known family is useful to those fields. The text does not say how far the result extends beyond characteristic 2, so its wider impact is uncertain.
- **Background needed**: - Graph: dots (vertices) joined by lines (edges).
- Girth: the length of the shortest cycle in a graph; larger girth means fewer short loops.
- Bipartite graph: vertices split into two sides, with edges only between the sides.
- Finite field F_q: a number system with a finite number of elements, q (a prime power).
- Characteristic 2: a finite field where 1+1=0, arising when q is a power of two.
- Lazebnik-Ustimenko graphs D(k,q): a family of bipartite graphs defined by polynomial equations over F_q, parameterized by k.
- Füredi et al. conjecture (1995): a predicted formula for the exact girth of D(k,q).
- Coding theory: studies how to send data reliably; graphs of large girth are used in constructing codes. · level: research-level

<details><summary>Original abstract</summary>

Lazebnik-Ustimenko graphs $D(k,q)$ are a well-known family of bipartite graphs with high symmetry and large girth, widely studied in algebraic graph theory and coding theory. In 1995 F\"{u}redi et al. put forward a celebrated conjecture concerning the exact girth of $D(k,q)$, which is still unresolved in full generality. In this paper we settle the conjecture in characteristic 2.

</details>

### [Two-distance embeddings in $\mathbb{R}^d$ with fixed clique covering number](https://arxiv.org/abs/2612.17329)
*Roman Pervutinskiy, Oleg R. Musin* · `math.CO` · arXiv:2612.17329v1 · relevance 0.18

- **In one sentence**: The paper defines dim_2({n_1,...,n_c}), the minimum dimension in which a graph with prescribed clique sizes and clique covering number admits a two-distance embedding, and gives bounds and constructions linking it to combinatorial designs.
- **In plain words**: This paper studies how to place the points of a certain kind of network in space so that only two different distances appear between connected and unconnected points. The question is: given how the network is built from overlapping groups of mutually linked points, what is the smallest number of dimensions needed for such a placement? The authors define a function that answers this, prove several bounds on it, and note connections to known problems about arranging objects in balanced patterns.
- **Why it matters**: Two-distance sets are a classic topic in discrete geometry, and the paper ties the geometric question to combinatorial designs, a well-studied area. The text given is only the abstract, so the strength of the bounds and the scope of the connections cannot be judged from it.
- **Background needed**: - Graph: points joined by edges to show which pairs are linked.
- Clique: a set of points that are all linked to each other; a clique covering number is the fewest such groups needed to cover every link.
- Embedding in R^d: placing points in d-dimensional space, with d the number of coordinates.
- Two-distance embedding: a placement where every pair of points is at one of only two distances.
- Combinatorial designs: arrangements of objects into blocks with balance properties, such as block designs. · level: research-level

<details><summary>Original abstract</summary>

We introduce the function $\dim_2(\{n_1, \dots, n_c\})$ that gives the minimum dimension of a two-distance embedding of a graph with prescribed clique sizes and clique covering number. We give several bounds on this function and observations on the corresponding constructions and relate it to known problems in combinatorial designs.

</details>

## Numerical analysis

### [Efficient computation of uncertainty for statistical finite elements using domain decomposition](https://arxiv.org/abs/2612.15562)
*Brandon John O'Connell, Keith Worden, Timothy James Rogers* · `math.NA` · arXiv:2612.15562v1 · relevance 0.20

- **In one sentence**: The paper proposes restricting stochastic modelling of structural uncertainty to chosen non-overlapping subdomains within statistical finite element models (statFEM), and reports reduced computational cost for static elasticity problems.
- **In plain words**: Engineering simulations of structures such as bridges or machine parts are only as reliable as their assumed material properties and inputs, and fully accounting for that doubt is expensive. This paper proposes treating uncertainty as present only in the parts of a model where engineers are least sure, while the rest is treated as well known. The authors report that this saves substantial computation on static elasticity problems while keeping prediction accuracy, according to their numerical studies.
- **Why it matters**: Making uncertainty quantification cheaper could make probabilistic modelling practical for large engineering systems. The text does not show how broadly the approach generalises beyond the static elasticity tests, so its wider value remains to be seen.
- **Background needed**: - Finite element method: splitting a structure into small pieces (a mesh) and solving equations for how each piece deforms under load.
- Statistical / stochastic finite element method: a version where material properties or inputs are random, so the output is a probability distribution rather than one answer.
- Statistical finite element method (statFEM): a framework that combines the physics-based model with noisy measurements to estimate the uncertainty in the predicted field.
- Subdomain / domain decomposition: dividing the whole model into regions and treating each region separately.
- Dimensionality: the number of random variables; fewer random variables generally means cheaper computation.
- Static elasticity: calculating how a solid deforms under steady loads. · level: research-level

<details><summary>Original abstract</summary>

Finite element methods underpin modern computational mechanics, however their predictive capabilities are fundamentally limited by modelling uncertainties arising from idealised assumptions, variability, and incomplete knowledge. Consequently, statistical and stochastic finite element methods have been developed as principled tools for appropriately considering and incorporating uncertainty into models. Whilst these methods provide a principled means to quantify uncertainty, their required computational cost can often render them impractical for large-scale or complex systems. However, practical engineering judgement suggests that confidence in model fidelity is often spatially localised to specific materials, components, or subregions of a model; whilst the rest of a domain can be considered well-characterised. This observation motivates a subdomain-based approach to modelling uncertainty, one in which stochasticity is confined to specific regions, where the resulting uncertainty is then propagated to the rest of the solution field. This paper proposes a new approach for modelling structural uncertainty through a subdomain-based approach for stochastic and statistical finite element models. By only considering uncertainty in specific (non-overlapping) subdomains, identified using engineering insight, the proposed method can substantially reduce the dimensionality of the stochastic problem whilst preserving a global estimate of the uncertainty. In this work, the proposed approach is demonstrated for the statistical finite element method (statFEM) and applied to static elasticity problems. Numerical studies show significant computational savings compared to conventional approaches, whilst maintaining prediction accuracy. This framework provides a scalable pathway towards practical stochastic finite element modelling for complex engineering systems with domain knowledge of uncertainty.

</details>

### [Finite element method with fractional left-rectangular and L1 temporal discretizations on a uniform temporal mesh for nonlinear constant-delay subdiffusion equations](https://arxiv.org/abs/2612.16522)
*Kaile Qiu, Weiping Bu* · `math.NA` · arXiv:2612.16522v1 · relevance 0.19

- **In one sentence**: A fully discrete finite element scheme, using the fractional left-rectangular and L1 time discretizations on a uniform mesh, is analysed for nonlinear Riemann–Liouville subdiffusion equations whose source term depends on the solution at a constant time delay, with local truncation error, stability and local-in-time convergence results.
- **In plain words**: The paper studies a class of equations that model slow, "sub-diffusive" spreading (such as heat or material moving through a porous or irregular medium), where the rate of change depends on the whole past history and the driving term also depends on the state at an earlier fixed time lag. The authors build a computer method that discretizes time with two standard fractional-derivative schemes and space with the finite element method. They prove that the method's errors are controlled and that it converges over a limited time interval, and they check these results with numerical tests.
- **Why it matters**: Delay-type fractional equations are used to model memory effects in materials and biological systems, and the main technical point is a new matrix decomposition that handles the delayed nonlinear term without relying on growing Mittag-Leffler functions. The text does not show how widely this will be adopted, so its practical reach is uncertain.
- **Background needed**: - Subdiffusion: spreading slower than ordinary diffusion, with memory of the past.
- Riemann–Liouville fractional derivative: an operator that weights the whole history of a function, generalizing ordinary derivatives to non-integer orders.
- Constant time delay: the source term depends on the solution at a fixed earlier time, t minus a fixed lag.
- Finite element method: a standard way to approximate solutions of PDEs on a mesh in space.
- Uniform temporal mesh: time is split into equal steps.
- L1 formula and fractional left-rectangular rule: standard numerical approximations of fractional derivatives/integrals in time.
- Local truncation error, stability, convergence: measures of how well the scheme approximates the exact solution step by step, stays bounded, and approaches the true answer as the mesh is refined.
- Mittag-Leffler functions: special functions that appear in exact solutions of fractional equations; "growing" ones make error bounds weaker over long times. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a numerical method for nonlinear subdiffusion equations with a Riemann--Liouville fractional derivative and a nonlinear source term that depends on both the current value of the unknown function and its value at a constant time delay. By employing the fractional left rectangular rule and the L1 formula for time discretization on a uniform temporal mesh and the finite element method for spatial discretization, a fully discrete finite element scheme is proposed for the considered problems. Under broader time regularity assumptions and a Lipschitz condition, the local truncation error estimates are established for the above two temporal fractional discretizations, thereby extending the classical results. Since the discretization of the fractional integral of the nonlinear term involves both the unknown function and the delay term, existing methods cannot be directly applied to derive the stability and convergence of the numerical scheme. To overcome this difficulty, we introduce a novel matrix decomposition for the matrix form of the numerical scheme, which enables us to establish stability and local-in-time convergence results for the numerical scheme that do not involve growing Mittag-Leffler functions. Finally, these established theoretical results are validated by some numerical tests.

</details>

## Logic and foundations

### [When is the Rezk completion of a polynomial closed under $\Sigma$ and $\Pi$?](https://arxiv.org/abs/2612.16604)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16604v1 · relevance 0.19

- **In one sentence**: The paper gives conditions under which the Rezk completion (a univalent replacement) of a non-univalent polynomial functor remains closed under Σ and Π type formers, with a sufficient projectivity condition and counterexamples showing the condition cannot be dropped.
- **In plain words**: This paper is about a question in the foundations of mathematics: when can you "tidy up" a structure used to model dependent types, so that it still supports the usual ways of building new types? The authors give a precise answer: the tidied-up version keeps those building operations exactly when the original's image in the universe does. They also show a sufficient condition involving a choice principle, and give examples showing that the condition cannot simply be removed.
- **Why it matters**: Dependent type theory underlies proof assistants and programming languages, and polynomial universes are a way of modelling it, so clarifying when the univalent replacement preserves its structure matters for that line of work. The text does not say what concrete applications follow, so the wider significance is uncertain.
- **Background needed**: - Dependent type theory: a logic in which types can depend on values, used in proof assistants.
- Σ (sigma) and Π (pi) types: the dependent analogues of pairs and function types, built as "sum" and "product" over a family of types.
- Homotopy type theory: a version of type theory where types are treated like spaces, and equal things can be equal in more than one way.
- Univalence: the principle that equivalent types can be identified; a polynomial is univalent when its fibres behave this way.
- Polynomial functors: a way of describing a container-like structure by a set of positions and, at each position, a set of directions.
- Rezk completion: a universal way to turn a structure into a univalent one, by quotienting out sameness.
- Projectivity (choice principle): a form of the axiom of choice, which lets one pick elements from families of sets in a uniform way.
- Circle: the basic higher-dimensional space used in the counterexamples. · level: research-level

<details><summary>Original abstract</summary>

Aberl\'e and Spivak axiomatise models of dependent type theory as polynomial universes: univalent polynomials in homotopy type theory equipped with cartesian lenses expressing closure under type formers. Every polynomial has a universal univalent quotient, its Rezk completion, and they leave open which conditions on a non-univalent polynomial guarantee that its completion is again closed under $\Sigma$ or $\Pi$. We answer this as follows. (1) The completion of $u$ is closed under a dependent type former $F$ exactly when the image of $u$ in the universe is closed under $F$. (2) A sufficient condition is that $u$ is merely closed under $F$ and that the fibres of $u$ are projective with respect to the unit of the completion, a choice principle that holds automatically for univalent polynomials and for polynomials with finite fibres. (3) The condition cannot be dropped: we exhibit a polynomial with $\Sigma$- and $\Pi$-structures whose completion has no $\Pi$-structure, and a polynomial with a $\Sigma$-structure whose completion has no $\Sigma$-structure. Both counterexamples are theorems of plain homotopy type theory with a circle; no choice-violating model is required. Projectivity is not necessary.

</details>

### [A universe operator and a successor for polynomial universes](https://arxiv.org/abs/2612.16606)
*Eric Makoto Schmid Jr* · `math.CT` · arXiv:2612.16606v1 · relevance 0.11

- **In one sentence**: In homotopy type theory, the paper defines a univalent closure of Palmgren's universe operator for polynomial universes, proves it is the initial univalent Martin-Löf-style polynomial with unit, Σ and Π, and uses it to construct a successor operation, while leaving open whether a univalent superuniverse exists.
- **In plain words**: The paper is about building "universes", which are collections of types (kinds of data or sets) that a formal logic system can talk about from within. Awodey's version of such a system lacked a way to form the "next" universe, called a successor, and this paper studies what such an operation can look like. The authors build a closed-up version of a standard universe construction, show it is the smallest such structure with the expected features, and derive a successor from it, while stating that one open question remains.
- **Why it matters**: It addresses a stated gap in Awodey's Martin-Löf algebras, which are meant to match the algebraic approach to set theory, so it bears on how foundations of mathematics can be organised. The text does not claim wider impact, and the existence of a univalent superuniverse is explicitly left unresolved.
- **Background needed**: - Type theory: a formal system where types play the role of sets or propositions, used as a foundation for mathematics.
- Homotopy type theory: a version where types behave like spaces and equal things can be identified in a structured way (univalence).
- Universe: a type whose elements are other types, letting a theory reason about families of types.
- Successor: an operation producing the next universe from a given one.
- Polynomial functor / polynomial universe: a way of describing data shapes by positions and directions, used here to index universes.
- Inductive-recursive definition: defining a set and a function on it simultaneously.
- Initial object: the unique structure that maps uniquely into every other structure of the same kind; here used to say the closure is the smallest one.
- Lens: a paired get-and-update structure, used here as an abstract way to specify the superuniverse data. · level: research-level

<details><summary>Original abstract</summary>

Awodey's Martin-L\"of algebras are a type-theoretic counterpart of the Zermelo-Fraenkel algebras of algebraic set theory, with one acknowledged gap: they have no successor operation. Working with the polynomial universes of Aberl\'e and Spivak in homotopy type theory, we study what a successor can be. For a polynomial $p$ we consider Palmgren's universe operator, the inductive-recursive universe $\mathcal{U}(p)$ generated by $p$ under $\mathbf{1}$, $\Sigma$ and $\Pi$, and we introduce its univalent closure $\overline{\mathcal{U}}(p)$, defined by a proposition-valued inductive predicate on the universe. We prove that $\overline{\mathcal{U}}(p)$ is the initial univalent polynomial with unit, $\Sigma$- and $\Pi$-structures under $p$, so that $\overline{\mathcal{U}}$ is a closure operator; that the Rezk completion of $\mathcal{U}(p)$ embeds in $\overline{\mathcal{U}}(p)$, with equality exactly when that completion is closed under $\Sigma$ and $\Pi$; that equality holds for finitary $p$ and fails for the polynomial of pointed types. The successor of a polynomial $u$ is $\mathrm{succ}(u)=\overline{\mathcal{U}}(u^{+})$, where $u^{+}$ adjoins a name for the type of positions of $u$; it is the least univalent Martin-L\"of polynomial containing $u$ as an internal family, and it is closed under the polynomial functor of $u$. Finally we formulate a superuniverse structure on a polynomial universe as a single cartesian lens, on a par with the lenses for $\Sigma$ and $\Pi$, and derive from it a universe operator and a successor on positions. Whether a univalent superuniverse can be constructed is left open.

</details>

## Mathematical physics

### [Supersymmetric transfer operators, functional saddle points and sparse random matrices](https://arxiv.org/abs/2612.14776)
*Oleg Evnin* · `cond-mat.dis-nn` · arXiv:2612.14776v1 · relevance 0.14

- **In one sentence**: A review-style talk on applying supersymmetric integral methods, in the Bray–Rodgers and Fyodorov–Mirlin formulation, to compute averaged matrix resolvents for large sparse random matrices, with links to disordered tight-binding chains and random trees.
- **In plain words**: The text is about large networks where each element connects to only a few others, such as social networks or ecosystems, and how to describe the spectrum of the matrices that encode those connections. The author reviews a mathematical-physics technique that handles these sparse, random cases where classical random-matrix and free-probability tools fail. The text is an abstract-style description of a talk, so it does not report specific results or numbers.
- **Why it matters**: Sparse random matrices model many real systems, and the method is presented as a route where standard tools do not apply. The text does not show concrete new findings, so its practical reach is unclear from this passage alone.
- **Background needed**: - A matrix here is a grid of numbers encoding pairwise links between many units; its eigenvalues describe collective behaviour such as stability.
- "Sparse" means most entries are zero: each unit has only a finite average number of links, even as the system grows.
- A "resolvent" is a matrix-valued function whose averages reveal the eigenvalue distribution.
- Random-matrix theory (Wigner, Dyson) and free probability are standard tools for dense or certain structured random matrices, but are said not to work for this sparse regime.
- Statistical field theory and supersymmetric integrals are techniques that replace averages over randomness with tractable integrals.
- Tight-binding chains (electrons hopping along a line with random site energies) and random trees are related disordered models. · level: research-level

<details><summary>Original abstract</summary>

Sparse matrices appear naturally in our description of the real world as they encode interactions between multiple agents/degrees-of-freedom/subsystems/nodes where the number of agents N becomes large while the average number of links per agent c remains finite. This limitation may emerge from the inherent properties of the nodes that enable them to interact with only a limited number of other nodes, as in social networks, or the well-known propensity of large systems with all-to-all interactions to form instabilities, originally outlined by May, which forces such systems to settle on more sparse, or modular, interaction patterns. Conventional random matrix methods going back to Wigner and Dyson cannot be applied to such large, sparse random matrices, and nor are they accessible to the free probability methods that gained currency in recent years. A viable approach is to rely instead on statistical field theory technology for the ensemble averaging of matrix resolvents, as pioneered by Bray and Rodgers and recast in the attractive format of supersymmetric integrals by Fyodorov and Mirlin. I will review the latter formulation and its practical uses, as well as displaying connections with the literature on disorder in tight-binding chains and random trees.

</details>

### [Absence of Phase Transitions in the Repulsive Blume--Emery--Griffiths Model on the Square and Honeycomb Lattices](https://arxiv.org/abs/2612.15911)
*Paulo C. Lima* · `math-ph` · arXiv:2612.15911v1 · relevance 0.09

- **In one sentence**: The paper proves uniqueness of the Gibbs measure, exponential strong spatial mixing, and joint real analyticity of the pressure for the spin-one Blume-Emery-Griffiths model with repulsive parameters on the square and honeycomb lattices, in the region x≤0, y≤−1, using a connective-constant correlation-decay method adapted from the hard-core model.</one_liner>
<parameter name="plain">This is a mathematical study of a simple model of magnetic materials in which each site can be in one of three states (up, down, or empty), on a two-dimensional grid. The question is whether the model can undergo a phase transition, a sudden change in its collective behaviour, in a certain range of settings. The authors prove that, in the stated parameter region, no such transition occurs at any positive temperature, and that the model's behaviour varies smoothly with temperature and the interaction strengths.
- **Why it matters**: Earlier mean-field (approximate) theory predicted phase transitions in this model in two dimensions, and this paper rigorously shows that those predicted transitions do not occur in the covered region, on both the square and honeycomb lattices. The method, which controls how correlations decay with distance, may be useful for other multi-state lattice models, though the text does not claim wider applications.
- **Background needed**: - Spin model: a lattice where each site carries a variable (here one of three values, −1, 0, +1), and neighbouring sites have an energy that depends on their values.
- Gibbs measure: the probability distribution over configurations at a given temperature; "uniqueness" means there is only one such distribution in the limit of an infinite lattice, so no competing phases.
- Phase transition: a sudden qualitative change in behaviour (e.g., spontaneous magnetization) as temperature or parameters vary.
- Mean-field theory: an approximate method that ignores fine local fluctuations; it can predict transitions that a rigorous analysis may not confirm.
- Strong spatial mixing: the influence of boundary conditions on a site decays exponentially with distance.
- Pressure: the free energy per site, whose analyticity indicates smooth behaviour.
- Connective constant: a lattice-dependent growth rate for self-avoiding paths, used to bound correlation decay. · level: research-level

<details><summary>Original abstract</summary>

We consider the spin-one Blume-Emery-Griffiths model on the square lattice with nearest-neighbor pair energy $-[\sigma_i\sigma_j+y\sigma_i^2\sigma_j^2+x(\sigma_i^2+\sigma_j^2)]$. Throughout the region $x\leq0$, $y\leq-1$ we prove that, at every positive temperature, the Gibbs measure is unique, it satisfies exponential strong spatial mixing with constants uniform over the region, and the pressure is jointly real analytic in the inverse temperature and both interaction parameters; uniqueness also holds for the limiting zero-temperature specification. The region contains the whole antiquadrupolar-disordered (AD) line, where previous results gave absence of magnetization under additional restrictions and uniqueness and analyticity only at sufficiently high temperature, and the ferromagnetic-antiquadrupolar-disordered (FAD) triple point, where we recover uniqueness and add analyticity of the pressure. In the disordered region it covers the whole sector $x<0$, $y\leq-1$, substantially extending earlier criteria. Consequently, in two dimensions none of the phase transitions predicted by the mean-field theory of Hoston and Berker at FAD and on AD, nor the reentrant ordering it predicts in the disordered region, occur. The same results hold on the honeycomb lattice. The proof adapts the correlation-decay method based on the connective constant of self-avoiding walks, developed for the hard-core model, to this three-state system. It combines an exact multicomponent ratio recursion, a quadratic contraction estimate in nonlinear potential coordinates and an extension of the recursion to complex parameters; a finite algebraic positivity certificate supplies the key quantitative inequality.

</details>

## Optimization and control

### [A Fully Adaptive Method for the Optimal Control of Semilinear Elliptic PDEs Under Uncertainty Using Low-Rank Tensors](https://arxiv.org/abs/2612.16997)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16997v1 · relevance 0.19

- **In one sentence**: The paper develops an adaptive, inexact trust-region optimal control algorithm for semilinear elliptic PDEs with uncertain coefficients, using low-rank tensor representations to balance discretization and solver errors in physical and stochastic space.
- **In plain words**: The paper studies how to steer a system described by a partial differential equation (a rule for how a quantity such as temperature spreads through space) when some of the inputs to that rule are uncertain. The authors prove a solution exists, derive the gradient needed for optimization, and build a computational method that adjusts its own accuracy as it runs. Their numerical examples are meant to show how the method behaves.
- **Why it matters**: Optimal control under uncertainty is a hard computational problem, and the paper's main contribution is an error-controlled algorithm that decides how precise each part of the computation needs to be. The text does not show how it compares with other methods or how large the gains are, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Optimal control: choosing inputs to a system so that a stated objective is as good as possible.
- Elliptic PDE: a steady-state equation describing equilibrium quantities such as temperature or pressure over a region.
- Semilinear: the equation is linear in the unknown's highest derivatives but may contain nonlinear terms in the unknown itself.
- Uncertain coefficients: some parameters of the equation are random, so the solution is a random field over both space and the random inputs.
- Reduced gradient and adjoint: a way to compute how the objective changes with the controls using an auxiliary "adjoint" equation, avoiding many separate solves.
- Trust-region method: an optimization scheme that takes steps only within a region where a simple model is trusted; "inexact" means the function values and gradients are only computed to a set accuracy.
- Low-rank tensors: compressed representations of high-dimensional arrays, used here to handle the many dimensions introduced by randomness. · level: research-level

<details><summary>Original abstract</summary>

In this paper, an adaptive algorithm for the numerical solution of optimal control problems under uncertainty is presented. A class of semilinear elliptic partial differential equations (PDEs) with uncertain coefficients is analyzed. It governs an optimal control problem, for which the existence of a solution is shown and an adjoint-based expression of the reduced gradient is derived. Error estimates for a deterministic problem are generalized to the stochastic setting to apply an inexact trust-region algorithm to the problem. This method requires the evaluation of the objective function of the optimal control problem and its gradient up to a certain accuracy. These error bounds are transferred to bounds on the solution of the state and adjoint equation. An adaptive solution technique with low-rank tensors for the arising PDEs is presented. It balances the error contributions stemming from the discretization of the physical and stochastic spaces as well as from the inexact solution of the discrete system. Numerical results illustrate the operation and the properties of the algorithm.

</details>

### [An Inexact Trust-Region Algorithm for Constrained Problems in Hilbert Space and Its Application to the Adaptive Solution of Optimal Control Problems with PDEs](https://arxiv.org/abs/2612.16978)
*Sebastian Garreis, Michael Ulbrich* · `math.OC` · arXiv:2612.16978v1 · relevance 0.18

- **In one sentence**: An adaptive inexact trust-region method for minimizing a differentiable function over a closed convex set in Hilbert space, with global convergence proved and applied to a PDE-constrained optimal control problem using a posteriori error estimators to steer mesh refinement.
- **In plain words**: This paper studies how to find the best setting for a system described by a partial differential equation (a rule about how quantities like heat or temperature spread out) while staying within limits. The authors design a step-by-step search method that tolerates approximate calculations, and they use error estimates to decide how finely to discretize the problem as the search proceeds. Numerical experiments are reported to show how the method adapts its accuracy over time.
- **Why it matters**: Solving optimal control problems with PDEs is expensive, so letting the solver use cheaper approximate computations while still guaranteeing convergence is a practical concern. The text says the analysis is set up so it could be extended to settings such as optimal control under uncertainty, but it does not show such extensions here.
- **Background needed**: - Optimization: minimizing a function, possibly subject to constraints (here, a closed convex feasible set).
- Trust-region method: an iterative method that takes steps only within a region where a simple model of the function is trusted, enlarging or shrinking that region based on progress.
- Hilbert space: an infinite-dimensional space of functions that generalizes ordinary geometry, used to state the problem abstractly.
- Optimal control with PDEs: choosing inputs to a physical system governed by a partial differential equation so that an outcome is optimized.
- Discretization: approximating a continuous problem on a finite mesh; adaptive discretization refines the mesh where errors are largest.
- A posteriori error estimator: a computable quantity, calculated from an approximate solution, that bounds or indicates its error.
- Global convergence: the guarantee that the method reaches a solution from almost any starting point, not just nearby ones. · level: research-level

<details><summary>Original abstract</summary>

This paper investigates an adaptive, inexact trust-region algorithm for minimizing a continuously differentiable function on a closed convex set in a Hilbert space. It allows for inexact objective function and gradient evaluations as well as an inexactly computed projection onto the feasible set. The global convergence of the method is proved and the implementation of the algorithm is discussed. The method is applied to the reduced formulation of an optimal control problem governed by a semilinear elliptic partial differential equation. A posteriori error estimators for the state and the adjoint state are developed and it is shown how they can be used to control the adaptive discretization such that all error bounds required by the algorithm are satisfied. The investigations of this paper are carried out in a way that makes them extendible to other settings, such as optimal control problems under uncertainty. Numerical experiments illustrate the adaptive behavior of the method.

</details>

## Statistics theory

### [Interaction in Private Estimation for Gaussian Time Series: More Pain, No Gain](https://arxiv.org/abs/2612.16890)
*Yann Issartel, Timoth\'ee Ly, Fran\c{c}ois Roueff* · `math.ST` · arXiv:2612.16890v1 · relevance 0.10

- **In one sentence**: Minimax rates for spectral density and fixed-lag autocovariance estimation of Gaussian stationary time series under local differential privacy, showing that sequentially interactive mechanisms do not improve the effective sample size beyond the non-interactive N·α^4 rate.
- **In plain words**: This paper asks how accurately one can learn the pattern of correlations in a time-ordered signal (such as a stock price or sensor series) when each data point must be protected by privacy noise before anyone sees it. An earlier study suggested that letting the data collector talk back and forth with each person's data could recover much of the accuracy lost to privacy. The authors show that this does not hold here: the simpler one-pass methods already achieve the best possible accuracy.
- **Why it matters**: It settles a question about whether a more complicated design (interactive privacy mechanisms) is worth its cost, and the answer is no for these two estimation problems. It matters for anyone designing privacy-preserving analysis of time-series data, though the text does not indicate applications beyond these settings.
- **Background needed**: - Local differential privacy (LDP): each individual adds random noise to their own data before sharing it, so the collector never sees raw values. The parameter α measures privacy strength; smaller α means more noise and stronger privacy.
- Effective sample size: the number of samples that would be worth the same accuracy if observations were noise-free and independent. Here it is N·α^4 under non-interactive privacy, versus N·α^2 for independent observations.
- Non-interactive vs. sequentially interactive mechanisms: in the first, each person's report is fixed independently; in the second, later reports can depend on earlier responses from the collector.
- Stationary Gaussian process: a random time series whose statistical properties do not shift over time and whose values follow a normal distribution.
- Spectral density and autocovariance: the frequency-domain and time-domain descriptions of how a series' values relate to their own past.
- Minimax rate: the best worst-case accuracy any estimator can achieve; lower bounds prove no method can do better.
- KL divergence: a measure of how distinguishable two probability distributions are, used to prove lower bounds. · level: research-level

<details><summary>Original abstract</summary>

We study two estimation problems for centered stationary Gaussian processes under local differential privacy (LDP): spectral density estimation and fixed-lag autocovariance estimation. When restricted to non-interactive LDP mechanisms, the minimax rates for both problems are known to involve an effective sample size $N\alpha^4$. For small $\alpha$, this is much smaller than the usual $N\alpha^2$ for independent observations. Interestingly, previous work reports that allowing sequentially interactive mechanisms restores the larger effective sample size $N\alpha^2$. Our main result, however, shows that no such improvement is possible: for both problems, the effective sample size remains $N\alpha^4$. Thus, the extra effort of designing sequentially interactive estimators brings no gain: simple non-interactive estimators are already minimax optimal. Our lower bounds rely on a new control of the KL divergence between privatized Gaussian laws, valid uniformly over all sequentially interactive LDP mechanisms.

</details>

### [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](https://arxiv.org/abs/2612.17155)
*Thomas Anato, Mana Sakai, Masaaki Imaizumi* · `stat.ML` · arXiv:2612.17155v1 · relevance 0.10

- **In one sentence**: The paper proves that softmax Transformers can learn in-context nonparametric regression over Besov function classes, adapting to input-dependent smoothness and reaching a minimax rate up to a log factor, via a multiscale bandwidth-selection procedure approximated by attention.
- **In plain words**: The paper asks whether a Transformer, the kind of neural network behind large language models, can learn an unknown curve from example input-output pairs given in its prompt. It focuses on curves whose smoothness changes from place to place, rather than being uniformly smooth. The authors show that softmax attention lets the Transformer imitate a method that picks, locally, how much to smooth, and that this achieves near-best possible accuracy.
- **Why it matters**: Most theory on in-context learning assumes the target function is equally smooth everywhere, so this extends the theory to more realistic, uneven cases. It is a theoretical result, and the text does not show how it relates to practical model behavior.
- **Background needed**: - Nonparametric regression: estimating an unknown function from noisy samples without assuming a fixed formula.
- In-context learning: a trained model learns from examples placed in its input, with no weight updates.
- Smoothness and Besov classes: a way of measuring how smooth or rough a function is, including functions that are smooth in some regions and rough in others.
- Minimax rate: the best accuracy any method can guarantee in the worst case; "up to a log factor" means off by only a logarithmic term.
- Softmax attention: the weighting step in Transformers that mixes information from different input positions.
- Kernel and bandwidth: a local averaging method; bandwidth sets the size of the neighborhood averaged over. · level: research-level

<details><summary>Original abstract</summary>

We investigate the generalization performance of Transformers in an in-context nonparametric regression setting. While Transformers have been shown to learn general classes of smooth functions in-context, it remains unclear whether Transformers can learn functions whose smoothness varies across the input domain. In this study, we show that softmax Transformers can adapt to spatially heterogeneous smoothness in in-context nonparametric regression over Besov classes, including those with a small integrability index. Specifically, we prove that Transformers can achieve a minimax optimal rate up to a logarithmic factor by adapting to local variations in smoothness across the input domain. A key aspect of our proof is that softmax attention enables Transformers to approximate a multiscale estimation procedure that selects among bandwidths of a fixed-order kernel.

</details>

## Statistical methods and applications

### [Conditional Gaussian Graphical Models for Replicated Multivariate Time Series](https://arxiv.org/abs/2612.16878)
*Zeda Li, Qi Xia* · `stat.ME` · arXiv:2612.16878v1 · relevance 0.20

- **In one sentence**: A frequency-domain conditional graphical model for replicated multivariate time series that estimates covariate-dependent spectral precision matrices by jointly smoothing across frequencies and covariates, with double-asymptotic convergence rates and an EEG application.
- **In plain words**: The paper studies how the web of links between several signals recorded over time (such as brain-activity channels) changes depending on a person's characteristics, like age or clinical status. Existing methods handle only one long recording at a time and cannot account for differences between people. The authors propose a method that analyses many recordings together, sharing information between people with similar covariate values, and they test it on simulations and on resting-state EEG data from patients with first-episode psychosis.
- **Why it matters**: Many fields want to know how relationships between measured signals shift from person to person, and this offers a way to do that while borrowing strength across subjects. The text reports simulation results compared with existing alternatives and an EEG link to cognitive performance, but it does not show how far the approach generalises beyond these settings.
- **Background needed**: - Multivariate time series: several signals recorded over time at once (e.g., EEG channels).
- Graphical model: a network where nodes are signals and edges mark direct, conditional links between them.
- Spectral precision matrix: a frequency-by-frequency version of the conditional-link network; it shows which signals are linked after accounting for the others, at each frequency band.
- Covariates: person-level variables (e.g., age, symptoms) that may change the network.
- Replicated series: one time series per subject, so many subjects are analysed together.
- Smoothing: estimates are averaged over nearby frequencies and nearby covariate values to reduce noise.
- Double-asymptotic regime: theory where both the series length and the number of subjects grow. · level: research-level

<details><summary>Original abstract</summary>

Understanding how conditional dependence structures in multivariate time series vary with covariates is essential in many scientific fields, including neuroscience, public health, and economics. Existing frequency-domain approaches based on the spectral precision (inverse spectral) matrix are effective for graphical modeling but are typically limited to a {\it single multivariate time series} and cannot accommodate subject-level heterogeneity. We introduce a frequency-domain conditional graphical model for {\it replicated multivariate time series} that allows estimation of covariate-dependent conditional networks. The proposed method facilitates not only the estimation of covariate-dependent spectral precision matrices but also inference on summary measures such as frequency-band-specific connectivity. Model estimates are obtained by jointly smoothing spectral matrices across both frequencies and covariates, efficiently borrowing information across neighboring subjects. We establish convergence rates under a double-asymptotic regime, demonstrating the efficiency gains from joint estimation across subjects. Simulation studies confirm the accuracy and efficiency of the proposed method compared with existing alternatives. An application to resting-state EEG data from patients with first-episode psychosis reveals clinically meaningful associations between brain connectivity and cognitive performance.

</details>

### [Discrete HAR models for persistent count time series](https://arxiv.org/abs/2612.17081)
*Keerthi Venkatesh, Luiza Piancastelli, Wagner Barreto-Souza* · `stat.ME` · arXiv:2612.17081v1 · relevance 0.16

- **In one sentence**: The paper proposes discrete HAR (dHAR) observation-driven models for count time series, establishes stationarity and ergodicity, and estimates parameters by conditional maximum likelihood with Monte Carlo and bootstrap standard-error checks.
- **In plain words**: Many things we track are counts, such as deaths per day or trades per day, and these often stay high or low for long stretches. This paper adapts a model originally built for continuous measures of volatility so it works on whole-number counts. The authors test it by simulation and then apply it to daily New York City COVID-19 deaths and to daily trading counts for Boeing stock.
- **Why it matters**: Count data with long memory show up in health, finance and other fields, so a simple model that captures persistence over several time scales could be useful to practitioners. The text reports only simulations and two applications, so its wider usefulness is not yet established.
- **Background needed**: - Count time series: a sequence of whole-number observations recorded over time (e.g., daily deaths).
- Observation-driven model: the expected value for today is computed directly from past observed values, rather than from a hidden state.
- Conditional mean and distribution: the average expected count given the past, and the spread of possible counts around it.
- HAR (Heterogeneous AutoRegressive) model: a model that averages recent past values over daily, weekly and monthly windows to capture persistence at several horizons.
- Stationarity and ergodicity: conditions meaning the process's statistical behaviour is stable over time, so long-run averages can be learned from data.
- Conditional maximum likelihood: choosing model parameters that make the observed sequence most probable, given the past.
- Monte Carlo simulation and bootstrap: computer experiments that generate artificial data to test estimators and estimate uncertainty. · level: research-level

<details><summary>Original abstract</summary>

This paper introduces discrete Heterogeneous AutoRegressive (dHAR) models designed to capture persistent dependencies in count time series inspired by the continuous HAR models by Corsi (2009). The proposed observation-driven framework assumes a discrete conditional distribution given the past observations and incorporates short-term (daily), medium-term (weekly) and long-term (monthly) dependencies into the conditional mean using lag averages of past observations and conditional means. Stationarity and ergodicity of the dHAR models are established. Model parameters are estimated via conditional maximum likelihood, with finite-sample properties evaluated through Monte Carlo simulations alongside a comparison of Hessian-based and parametric bootstrap standard errors. Empirical applications to daily New York City COVID-19 mortality counts (public health) and Boeing trading intensity counts (finance) demonstrate that the dHAR model effectively captures multi-horizon temporal persistence across distinct fields.

</details>

## AI industry news

### [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.15

- **In one sentence**: A news item titled "Phonon TTS now speaks 15 languages," which reports an expansion of a text-to-speech system to 15 languages, but the article body is empty so the details cannot be verified.
- **In plain words**: The item says a text-to-speech tool, which turns written words into spoken audio, can now produce speech in 15 languages. The article text is missing, so it is not clear how this was done, how well it works, or who made it. Only the headline and the claim of 15 languages can be reported.
- **Why it matters**: Language coverage is a practical measure of how useful a speech tool is to people beyond English speakers. Because the text is empty, its significance, quality, and any link to larger trends cannot be judged from this source alone.
- **Background needed**: - Text-to-speech (TTS): software that reads written text aloud in a synthetic voice.
- Languages supported: a count of languages a system can handle; it does not show how natural or accurate the speech sounds in each one.
- Missing source material: this item has no body text, so claims about the system's design, performance, or availability are unconfirmed.
- Verifying further requires the original article or the developer's own documentation. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.12

- **In one sentence**: A news item titled "The Open Data Behind Nemotron Models" that, judging by its title alone, concerns the datasets released alongside NVIDIA's Nemotron family of AI models, but the article body is unavailable.
- **In plain words**: This is a short news item about the training data used to build a set of AI language models called Nemotron. The title suggests the data behind these models was made openly available to others, but the text itself is missing, so I cannot say what was released, how much, or what was found. Treat this as a headline only.
- **Why it matters**: Open training data matters to researchers and companies who want to check, reuse, or rebuild AI models, and to people concerned about where AI training material comes from. Beyond the title, I cannot confirm the scope or significance of the release, so the worth of this item is unverified.
- **Background needed**: - Nemotron: a family of AI models; the title implies they are associated with NVIDIA, but the text does not confirm this.
- Training data: the large collection of text or other material an AI model learns from.
- Open data: material that is publicly released so others can inspect or reuse it, usually under stated licence terms.
- Why it matters: openness lets outsiders verify claims about how a model was built and what it may contain.
- Limitation: the article body is empty, so details must come from the original source. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AI agent Instinct rolls out its own app ahead of WhatsApp removal](https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.12

- **In one sentence**: A short news item reporting that the AI agent Instinct is launching its own standalone app after being removed from WhatsApp, and that other startups such as Twin are also being pushed off the messaging platform.
- **In plain words**: AI "agents" are programs that carry out tasks for a user, such as answering messages or booking things. This article says that WhatsApp, the large messaging app, is removing some of these agents, and that the startup Instinct is responding by releasing its own app. The text says other startups, including Twin, are also being pushed off WhatsApp. It gives no details on why the removals happened or how users will be affected.
- **Why it matters**: It shows a practical problem for AI agent companies that depend on a large platform they do not control, and may connect to wider questions about who decides which AI tools can reach users through big messaging apps. The text is too brief to say how widespread this is or what WhatsApp's reasons are.
- **Background needed**: - An AI agent is software that acts on a user's behalf, rather than only answering questions in a chat.
- WhatsApp is a messaging app owned by Meta, and third-party tools can reach users through it only under its rules.
- Instinct and Twin are named in the text as startups; the article does not describe what either product does in detail.
- The article is only a short excerpt, so the reasons for the removals are not stated. · level: introductory

<details><summary>Original abstract</summary>

Instinct isn't the only AI agent being pushed off WhatsApp; startups such as Twin are, too.

</details>

### [Accelerating Color’s beta development with open models](https://huggingface.co/blog/color-speech)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Accelerating Color's beta development with open models," but the body text is missing, so only the title can be assessed.
- **In plain words**: The title suggests a company called Color used open AI models to speed up the testing stage of one of its products before wider release. The text itself is empty, so I cannot say what the product is, which models were used, or what results were reported.
- **Why it matters**: Companies sharing how they use open-source AI models in development can be of interest to people tracking AI adoption, but this item is too thin to judge its significance or any claims it makes.
- **Background needed**: - "Beta" means a pre-release version of a product that is tested by a limited group of users.
- "Open models" are AI models whose underlying code or weights are publicly available, so others can use and modify them.
- The article body is missing, so details should be checked at the original source. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [Instinct brings its AI agent to Google Messages with RCS support](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Instinct's AI assistant is now reachable through Google Messages via RCS, using a Google partnership and requiring no separate app install.
- **In plain words**: An AI assistant called Instinct can now be reached inside Google Messages, the standard texting app on many Android phones. Users chat with it over RCS, the newer upgrade to regular text messaging, so they don't have to download a new app. The article covers this partnership-based expansion; it gives few other details.
- **Why it matters**: It shows one way AI assistants may reach people, by appearing inside apps they already use rather than through separate downloads. The article does not say how many people use it or how well it works, so its wider significance is unclear.
- **Background needed**: - AI agent: a software assistant that can carry out tasks for a user, not just answer questions.
- RCS (Rich Communication Services): an upgrade to SMS texting that supports features like read receipts and richer media, delivered through the phone's messaging app.
- Google Messages: Google's default texting app on many Android phones.
- Partnership: an agreement between Instinct and Google that makes this integration possible; the article does not give its terms. · level: introductory

<details><summary>Original abstract</summary>

The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download.

</details>

## Model architectures and training

### [LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine](https://arxiv.org/abs/2612.15928)
*Guanxiong Luo, Qianjun Zheng, Tianchi Yu et al.* · `cs.LG` · arXiv:2612.15928v1 · relevance 0.28

- **In one sentence**: LoopBit converts a dense language model checkpoint into a low-bit (ternary) looped model via distillation, adds 16-bit per-pass low-rank corrections seeded from quantization error, and applies loop-only reinforcement learning with LoopCD decoding, reporting gains on Qwen3.5-4B reasoning benchmarks.
- **In plain words**: Very compressed language models, which store each weight in under two bits, keep most of their general knowledge but lose much of their ability to reason through long problems. This paper reuses one small compressed block of layers several times in a loop, and adds a small higher-precision correction at each pass so that later passes refine the answer instead of repeating it. On a 4-billion-parameter Qwen model, the authors report that this 1.42 GB looped version beats a 1.30 GB unlooped compressed model trained on the same data, and that training only the loop with reinforcement learning improves benchmark scores further.
- **Why it matters**: It targets a practical trade-off between model size and reasoning ability, which matters for running capable models on small devices. The results are reported only for one model family and size in this text, so how far they generalize is unclear.
- **Background needed**: - Quantization: storing model weights with fewer bits (here ternary, about 1.6 bits per weight) to shrink file size.
- Distillation: training a smaller or compressed model to imitate a larger original model's outputs.
- Looped model: a network that runs the same block of layers repeatedly, adding computation without adding stored parameters.
- Low-rank correction: a small extra set of parameters that adjusts a larger matrix cheaply.
- Reinforcement learning (RL): training a model by rewarding good final answers from its own attempts.
- Benchmarks: "core" average across standard tests, AIME (a hard math competition), and agentic/reasoning tasks; "thinking mode" means the model writes out extended reasoning before answering.
- bf16: a standard 16-bit floating-point format used as the uncompressed reference. · level: research-level
- Matched keywords: pretraining, distillation, quantization

<details><summary>Original abstract</summary>

Below two bits per weight, distilled language models keep most of their knowledge but lose long-chain reasoning: a $1.30$ GB ternary Qwen3.5-4B retains $86\%$ of the bf16 core score but only $29\%$ of its AIME score. Looping layers adds computation without adding bits, yet strong looped models are pretrained as loops from scratch. We present LoopBit, which converts a dense checkpoint into a low-bit looped model by distillation, with no looped pretraining. Every pass reuses one shared ternary core, and each refinement pass adds its own 16-bit low-rank correction, initialized from the quantization error the previous pass leaves, so the loop learns to refine rather than repeat. Because all pass-specific parameters are 16-bit, reinforcement learning can then train the loop alone, leaving the ternary core, the one-pass model and the file size unchanged; we train it on rollouts decoded with LoopCD, which extrapolates the change a loop makes to the hidden state at no extra compute. On Qwen3.5-4B, the $1.42$ GB LoopBit model ($5.9\times$ smaller than bf16) beats a $1.30$ GB unlooped ternary model trained on the same data by $1.9$ points on the thinking-mode core average and $3.8$ on AIME. Loop-only RL with LoopCD decoding then raises every benchmark average (core $+2.1$, AIME 2025/26 $+6.5$, agentic & reasoning $+7.0$, non-thinking core $+3.1$) with no significant loss on any benchmark, and widens the looped model's lead over its own single pass, which RL leaves unchanged, from $3.4$ to $4.8$ core and from $7.1$ to $11.5$ AIME points.

</details>

### [Darija Transformer: A From-Scratch Transformer Encoder for Algerian Dialect Sentiment Classification](https://arxiv.org/abs/2612.15576)
*Lotfi Djebbar* · `cs.CL` · arXiv:2612.15576v1 · relevance 0.27

- **In one sentence**: A from-scratch Transformer encoder for binary sentiment classification of Algerian Darija social-media comments, benchmarked against a character n-gram TF-IDF SVM and a fine-tuned DziriBERT on an identical split, with a manual audit of test errors that finds many to be label noise.
- **In plain words**: This paper looks at teaching a computer to tell whether Algerian Arabic comments from social media are positive or negative. The language is hard to work with because it has no standard spelling and mixes Arabic script, French, and a Latin-letter style with numbers. The authors built a small neural network from scratch, compared it with a simpler word-counting method and with a pretrained model, and then checked the test mistakes by hand.
- **Why it matters**: The paper reports that the from-scratch model trails both a simpler lexical method and a pretrained model, and it suggests that much of the apparent error may come from wrong labels in the dataset rather than from the models. That matters for low-resource language work, where benchmark scores depend heavily on data quality; the text does not say how far the label-noise finding generalises beyond this corpus.
- **Background needed**: - Sentiment classification: sorting text into positive or negative.
- Transformer encoder: a neural network design that uses self-attention to weigh relations between words; "from scratch" means it was trained without any prior pretraining on large text.
- Pretraining and fine-tuning: first learning general language patterns from large text, then adapting to a task. DziriBERT is a model pretrained on Algerian dialect text.
- TF-IDF with a linear SVM: a classic method that counts weighted words or character fragments and draws a dividing line between classes.
- Low-resource language: a language with little digital text and few tools.
- Macro-F1 and accuracy: standard scores for classification quality; statistical significance means differences are unlikely to be chance.
- Label noise: errors in the human-assigned answers the model is trained and tested against. · level: intermediate
- Matched keywords: transformer, attention, pretraining

<details><summary>Original abstract</summary>

Algerian Darija is a low-resource language for NLP: it has no standardized orthography and is written with a constant mix of Arabic script, French, and arabizi (Latin-script Arabic with digits standing in for letters), often within a single message. We implement a Transformer encoder entirely from scratch in PyTorch and train it, without any pretraining, for binary sentiment classification of Algerian social-media comments, then place it between two controlled reference points evaluated on the identical split: a TF-IDF linear SVM and a fine-tuned DziriBERT. Before training, we audit candidate corpora quantitatively and reject two commonly used "Algerian dialect" datasets, one of which contains no Latin-script text at all. On the retained corpus (11,658 comments), the 4.65M-parameter from-scratch model reaches 79.4% test accuracy (macro-F1 0.794). This is well above the neural baselines published with the corpus, but below a character n-gram TF-IDF SVM trained on the same split (84.5%) and below DziriBERT (87.4%, 124M parameters); all pairwise differences are statistically significant. With roughly 9,000 labelled examples, self-attention trained from scratch therefore does not match sparse lexical features, and pretraining is what moves beyond them. Finally, a manual re-annotation of a stratified sample of test errors indicates that about a quarter of all apparent errors, and a majority of the errors shared by both neural models, are corpus labelling mistakes rather than model mistakes.

</details>

## Machine learning theory

### [Affine invariant convergence of Fisher--Rao gradient flows and their discretizations for Gaussian variational inference](https://arxiv.org/abs/2612.16109)
*Zheyuan Lai, Yifan Chen* · `math.ST` · arXiv:2612.16109v1 · relevance 0.32

- **In one sentence**: Proves global convergence and affine invariance of the Fisher–Rao (natural-gradient) flow for Gaussian variational inference on strongly log-concave targets, derives two affine-invariant discretizations, and gives sharp near-optimum rates across dimension and condition-number scaling regimes.
- **In plain words**: This paper studies a way of approximating a complicated probability distribution with a simple bell-shaped (Gaussian) one by smoothly adjusting the approximation over time. The authors show that this adjustment process gives the same result no matter how you rescale or shift the underlying problem, which is not true for some competing methods. They also prove that the process reaches the answer, and they analyse how fast it does so, including a logarithmic rather than linear dependence on how stretched the problem is near the solution.
- **Why it matters**: Affine invariance means the method does not depend on arbitrary choices of units or coordinates, which is a desirable property for practical sampling and inference tools. The text reports experiments on synthetic targets and Bayesian logistic regression showing practical advantages, but the wider significance beyond these settings is not established in the summary.
- **Background needed**: - Variational inference: approximating a hard-to-compute probability distribution (a posterior) by a simpler family, here Gaussians.
- Gradient flow: a continuous-time version of gradient descent that moves parameters downhill on an objective.
- Fisher–Rao / natural gradient: a descent direction that accounts for the geometry of the space of probability distributions.
- Affine invariance: results unchanged (in a transformed way) under invertible linear stretching and shifting of the problem.
- Strongly log-concave target: a well-behaved, single-peaked distribution with a bounded-curvature shape.
- Condition number: a measure of how stretched or uneven the problem is across directions; larger means harder.
- Discretization: turning the continuous flow into finite steps a computer can run. · level: research-level
- Matched keywords: optimal transport, convergence rate

<details><summary>Original abstract</summary>

Gradient flows provide a common geometric approach to sampling and variational inference. We study the Fisher--Rao gradient flow, also known as the natural-gradient flow, for Gaussian variational inference. In addition to the often-quoted invariance under reparameterization of the variational family, the flow is \emph{affine invariant}: applying an invertible affine map to the target and the initial Gaussian transforms the whole trajectory accordingly, unlike standard Wasserstein gradient flows in optimal transport geometry. For smooth, strongly log-concave targets, we first prove global convergence of the flow at a rate that depends only on the condition number in the best linear coordinates. We derive two natural affine-invariant discretizations using Riemannian gradient descent and Bregman proximal methods. Both have global convergence guarantees with exact or sampled Gaussian expectations, and variance reduction improves the sampling bounds. Near the optimum, the convergence rate of the flow exhibits \textit{logarithmic} rather than linear dependence on the condition number in fixed dimension, and we also provide sharp rates when the dimension and condition number grow together in different scaling regimes. Experiments on synthetic targets and Bayesian logistic regression illustrate the theory and show practical advantages of the Fisher--Rao methods.

</details>

### [Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective](https://arxiv.org/abs/2612.16121)
*Anran Xu, Lindsey J. Heagy, Kamran Karimi et al.* · `cs.LG` · arXiv:2612.16121v1 · relevance 0.30

- **In one sentence**: This paper studies how the learning rate and optimizer dynamics, rather than only the network architecture, shape the implicit regularization of neural-network reparameterization used in geophysical inversion, tested on synthetic muon tomography, DC resistivity, and seismic tomography examples.
- **In plain words**: Scientists sometimes recover an underground picture, such as rock density or electrical resistance, by fitting a small neural network to indirect measurements. This paper asks why that works, and finds that the step size used during fitting matters as well as the network's built-in design. In tests on simulated surveys, a larger step size led to flatter solutions with sharper edges around recovered targets.
- **Why it matters**: The work shows that a tunable training setting can control the shape and sharpness of recovered images, which matters for anyone using these methods to interpret subsurface data. It draws on known ideas from supervised deep learning, so it may connect to broader questions about implicit bias in training, though the text does not establish how far the findings carry beyond the simulated cases.
- **Background needed**: - Inversion: estimating hidden model parameters (e.g., subsurface properties) from indirect measurements.
- Reparameterization / test-time learning: the unknown model is written as the output of a neural network, which is fitted to the data during the inversion itself.
- Implicit regularization: a preference built into the method (by the network design or the optimizer) for certain solutions, without an explicit penalty term.
- Learning rate: the step size of each update when fitting; larger steps change the fit more aggressively.
- Loss landscape, sharpness, and flat minima: the error surface being optimized; sharpness measures how curved it is at a solution, and flatter minima are generally less sensitive to small changes.
- Catapult effect and two-phase learning: the error first rises after large early steps, then falls and settles, as seen in training of standard neural networks.
- Positional encoding: a transformation of input coordinates that helps networks represent fine detail.
- Muon tomography, DC resistivity, seismic tomography: geophysical imaging methods using cosmic-ray muons, electrical current, and seismic waves respectively. · level: research-level
- Matched keywords: implicit bias, convergence rate

<details><summary>Original abstract</summary>

Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversion. These methods provide implicit regularization effects, that can complement explicit regularization. Previous studies have focused on effective neural network architectures, but how these methods learn during an inversion has received little attention. Drawing on studies of implicit regularization in supervised learning, we show that the benefits of TTL come not only from the inductive bias of the network but also from the implicit bias of the optimizer. We find that the learning rate can be tuned to control smoothness of boundaries and compactness of target in inverted geophysical models. We compare sharpness values (curvature of the loss landscape at a limit) and show the catapult effect (loss increases at beginning of learning, before decreasing and converging). We find that a larger learning rate tends to cause the optimization to land in a flatter minimum and that flatter minima are associated with sharper boundaries of the recovered target. We argue that the effect of a large learning rate is associated with two-phase learning, which is a process that allows the optimization to escape a sharp region, which is observed and explained in supervised learning methods. We also find that positional encoding introduces an inductive bias that affects the convergence rate and the features recovered. We test our hypotheses using synthetic examples in three-dimensional muon tomography surveys, two-dimensional direct current resistivity surveys, and two-dimensional seismic tomography surveys.

</details>

## Large language models

### [BAE: Machine Translation Evaluation Beyond Semantic Adequacy](https://arxiv.org/abs/2612.15964)
*Ching Wing Kwok, Yichen Lu, Yuxuan Wang et al.* · `cs.CL` · arXiv:2612.15964v1 · relevance 0.22

- **In one sentence**: BAE proposes a reference-free, rubric-grounded method for evaluating machine translation beyond semantic adequacy, with a new benchmark (BAE-Bench) and a family of 4B–9B evaluator models (BAE-Series) that produce multidimensional, explainable scores.
- **In plain words**: Automatic tools that grade machine translations often only check whether the meaning is kept, and they give little explanation for their scores. This paper introduces a graded rubric for translation quality, a benchmark built by deliberately modifying good translations to create ranked examples, and a set of evaluator models that give scores along several dimensions with written reasons. The authors report that their models beat the baselines they tested on their own benchmark, with gains of about 28% and 24% in two correlation measures against the strongest learned metrics.
- **Why it matters**: Better, explainable quality checks matter for anyone relying on machine translation, since they show where a translation falls short and not just whether it is correct. The reported gains are on the authors' own benchmark, so how well they carry over to other settings is not yet established, though the paper also reports state-of-the-art results on T-index (Human) and zero-shot results on MQM24.
- **Background needed**: - Machine translation (MT): software that automatically translates text between languages.
- Evaluation metrics: automatic scores that estimate how good a translation is, often compared against human judgments.
- COMET: a widely used learned metric for translation quality that mainly measures meaning preservation.
- LLM-based evaluators: large language models used as graders of text quality.
- Reference-free: scoring a translation without needing a human-written reference translation.
- Rubric: a structured set of criteria for judging quality.
- Spearman and Pearson correlation: statistics measuring how closely a metric's scores track human scores or rankings.
- Zero-shot generalization: performing on new languages or datasets without training on them. · level: research-level

<details><summary>Original abstract</summary>

Machine translation metrics and LLM-based evaluators have made substantial progress in translation evaluation. However, existing methods such as COMET primarily focus on translation correctness and offer limited interpretability. Evaluating overall translation quality beyond semantic adequacy remains challenging. We present BeyondAdeEval (BAE), a reference-free and interpretable method for evaluating translation quality from semantic adequacy to finer-grained quality beyond semantic adequacy. We design BAE-Rubric, a principled, human-aligned hierarchical rubric that formalizes translation quality, guides data construction, and enables our model to learn structured, rubric-grounded rationales. Building on this rubric, we introduce (i) BAE-Bench, a preference-graded translation benchmark constructed through controlled modification of high-quality translations, with 6,960 training samples and a human-annotated test set supporting pointwise scoring and pairwise ranking; and (ii) BAE-Series, a family of evaluation models from 4B to 9B parameters that produces human-aligned, multidimensional, and explainable translation evaluations. On BAE-Bench, our models outperform all evaluated baselines, achieving relative improvements of 28% and 24% in Spearman and Pearson correlation over the strongest learned metrics. We also achieve state-of-the-art performance on T-index (Human) and demonstrate zero-shot cross-lingual generalization on MQM24. Our code and data are available at https://github.com/SeleiXi/BAE

</details>

### [Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models](https://arxiv.org/abs/2612.17084)
*Curtis Siemens* · `cs.CL` · arXiv:2612.17084v1 · relevance 0.14

- **In one sentence**: A training-free method (Semantic Gravity Fields) replaces a transformer's growing key-value cache with a fixed-size memory field plus an on-disk "orbital" store for exact details, evaluated on an unmodified Gemma 4 E2B model up to 4M tokens on RULER and long conversations.
- **In plain words**: Language models normally need more and more memory the longer a conversation or document gets, so very long inputs are expensive or need retraining. This paper proposes a way to keep the model's working memory at a fixed small size, saving exact details to disk and pulling them back in when needed. On a small 2-billion-parameter model, the authors report scores on long-context benchmark tasks that stay roughly steady from 128K up to 4M tokens, while the same-size streaming baseline drops sharply.
- **Why it matters**: If the reported results hold, a fixed-memory approach to very long context could cut the cost of long conversations without retraining the model. The text is a single preprint's self-reported evaluation, so its scale-up claims and comparisons to published results should be checked by others before much weight is placed on them.
- **Background needed**: - Key-value (KV) cache: the memory a transformer stores for every token it has read; it grows with input length.
- Context window: the maximum amount of text a model can attend to at once; here the trained limit is 128K tokens.
- RULER: a benchmark of long-context tasks such as finding and reasoning over facts buried in long text.
- Streaming cache: a baseline that keeps only a sliding window of recent tokens.
- Training-free: the method changes how the model runs at inference time, without updating its weights.
- Retrieval pipeline: an external search step that fetches relevant text for the model, which this method partly resembles via its disk store. · level: research-level

<details><summary>Original abstract</summary>

A transformer's key-value (KV) cache grows with every token it reads, so long context is usually paid for with memory, with retraining, or with a retrieval pipeline outside the model. We evaluate Semantic Gravity Fields (SGF), a training-free replacement for the KV cache of an unmodified model. SGF keeps a fixed-size field that represents the whole history the model has read, not a window of recent tokens. Beside the field it writes the exact details it may need later to an orbital memory on disk, and brings them back into the model's context when a later turn needs them (orbital recall). On Gemma 4 E2B, a model of about 2B effective parameters trained to 128K tokens, SGF's resident state, what it holds in RAM and GPU memory, is about 19 MB at every length from 4K to 4M tokens. On the 13 RULER tasks SGF matches or beats full KV at five of six lengths up to the trained context, finishing at 87.1 against 72.5 at 128K, and keeps going: 86.3 at 1M, 80.7 at 2M and 82.4 at 4M, where a full-KV cache would need 25.8 GB. The decline from 128K to 4M is not distinguishable from zero. A streaming cache of the same size falls to 10.6 by 128K. At 2M the curve is within a point of the strongest published result, from a 9B model retrained on about 2T tokens. These are the highest scores we found at 1M and 2M for a method that does not train the model. At 4M it is the only full RULER result we found for a method that does not train the model. Two 20,000-turn conversations (8.4M and 9.2M tokens, two model families) run with flat memory, speed and hand-checked failure rate. In a four-year, 2M-token conversation with 424 questions about facts mentioned in passing, E2B answers 71% correctly with thinking on. Most of the remaining misses come from how the model uses what orbital recall gives it, so these scores should rise with larger models.

</details>

## Computer vision

### [Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models](https://arxiv.org/abs/2612.15965)
*Zhengqing Wang, Samuel Li, Pujith Kachana et al.* · `cs.CV` · arXiv:2612.15965v1 · relevance 0.14

- **In one sentence**: A self-supervised method that learns geometry- and motion-focused video representations by encoding cross-frame attention maps as spatiotemporal latent tokens, with asymmetric latent spaces and appearance-free attention to keep appearance information out.
- **In plain words**: This paper is about teaching a computer vision model to understand how the scene in a video moves and what its shape is, without relying on labeled examples and without picking up on colors or textures. The authors build on latent action models, which learn motion from video, and extend them to track dense correspondences between frames. They report that under their controlled test settings, the method beats other self-supervised approaches on most geometry and motion benchmarks.
- **Why it matters**: Learning geometry and motion from unlabeled video could reduce how much labeled data these systems need, which matters for robotics and 3D reconstruction. The text reports strong comparisons (for example, competitive optical flow with 444x fewer labeled pairs on Sintel Final, and better camera pose estimation on out-of-distribution hand-held videos), but these are the authors' own controlled comparisons, and the paper's claim to be a new paradigm is not yet established by this text alone.
- **Background needed**: - Self-supervised learning: training on data without human labels, using the data's own structure as the training signal.
- Optical flow: estimating how each pixel moves between two video frames.
- Camera pose estimation: working out where the camera is and how it is oriented.
- Latent action models: models that infer hidden "actions" (motion) from pairs of frames.
- Attention maps: grids showing which parts of one image relate to which parts of another; these approximate dense correspondences (matching points across frames).
- Disentanglement: separating structure/motion from appearance so one does not leak into the other.
- Benchmarks such as Sintel Final (a standard optical flow test set) and out-of-distribution data (inputs unlike the training data).
- Abstract only: the summary relies on the abstract; full methods and numbers are not available here. · level: research-level

<details><summary>Original abstract</summary>

We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all existing state-of-the-art methods, including VGGT-Omega, on out-of-distribution hand-mounted camera videos. Our results position Latent Attention Models as a potential new paradigm for self-supervised representation learning focused on geometry and motion.

</details>

### [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)
*Jiaxing Yu, Dongyang Ren, Yishuo Xu et al.* · `cs.CV` · arXiv:2612.16990v1 · relevance 0.13

- **In one sentence**: PersistentMem adds a continually updated RGB-D (color plus depth) 3D memory, aligned geometrically, to a video world model so that generated long rollouts stay spatially consistent, especially when revisiting earlier scenes.
- **In plain words**: This paper is about video "world models," which are AI systems that generate video of what would happen next in a scene, given what has come before and user controls. Over long videos these generators tend to drift, so a room seen earlier may no longer look or fit together the same way when the camera returns to it. The authors propose storing a 3D memory of the scene, built from color and depth information, and keeping it updated as the video goes on, plus a training method for using that memory in long generation.
- **Why it matters**: Keeping a scene coherent over long, interactive generation matters for simulation, robotics testing and virtual environments, though the text does not show how these results would transfer to those uses. The paper reports that its method keeps spatial consistency more stable than existing methods over extended rollouts, but the provided text gives no quantitative figures or comparison details to judge the size of that gain.</why>
<parameter name="background">- Video world model: a generative AI that predicts future video frames from past frames and actions.
- Spatial consistency: whether the generated scene keeps the same layout and appearance when revisited.
- RGB-D: images with a color channel plus a depth channel (distance from camera to each point).
- Geometric alignment: lining up successive views or depth maps in a common 3D coordinate frame.
- Rollout: generating a video autoregressively, one step or chunk after another, over an extended horizon.
- Memory mechanism: an auxiliary store of past scene information that the generator can read from.</README>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Video world models predict future states through video generation conditioned on scene history and interactive controls.Maintaining spatial consistency remains challenging over long-horizons, particularly when revisiting previously established scenes. Recent advances in memory mechanisms have improved generation consistency, yet their effectiveness degrades as generation extends. We present PersistentMem, a continual 3D memory mechanism for long-horizon video world models. Our method maintains a persistent RGB-D memory through geometric alignment and constructs 3D geometry for subsequent video generation. We further introduce a training strategy to effectively integrate this memory into long-term video generation. Extensive experiments demonstrate that PersistentMem maintains more stable spatial consistency than existing methods over extended rollouts.

</details>

## Reinforcement learning

### [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560)
*Ruiqi Shi, Sinno Jialin Pan* · `cs.AI` · arXiv:2612.16560v1 · relevance 0.17

- **In one sentence**: CaIR adds an intrinsic reward, computed from how large each cluster of similar LLM rollouts is (with an auxiliary LLM doing the clustering), to counter premature convergence in RL training of LLMs across math, coding, and professional QA.
- **In plain words**: Training language models with reinforcement learning often makes them settle on a small set of similar answers too early, instead of trying a wider range of approaches. This paper proposes a method, Context-aware Intrinsic Reward (CaIR), that gives the model a bonus for producing answers that fall into less common groups. The authors report that it reduces this early settling across math, coding, and professional question-answering tasks, and that it raised Pass@16 on Codeforces by 15.0%.
- **Why it matters**: Limited exploration is a recognized obstacle to getting further gains from RL-trained language models, so a method that targets it is relevant to that line of work. The text does not give the baselines, the size of the overall effect, or how robust the result is, so its significance beyond these experiments is uncertain.
- **Background needed**: - Reinforcement learning (RL): training a model by rewarding outputs that score well, rather than showing it correct answers directly.
- Rollout: one complete attempt or generated response by the model during training.
- Premature convergence: the model locks onto a narrow set of answers before exploring alternatives.
- Intrinsic reward: an extra bonus signal added to encourage behavior (here, novelty), on top of the task reward.
- Auxiliary LLM: a second language model used as a helper, here to group rollouts by pattern.
- Pass@k: the chance that at least one of k sampled attempts solves a problem; Pass@16 uses 16 attempts.
- Codeforces: a competitive programming platform whose problems are used as a coding benchmark. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

</details>

### [Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076)
*Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin et al.* · `cs.CV` · arXiv:2612.16076v1 · relevance 0.17

- **In one sentence**: Video-CER trains video question-answering models with reinforcement learning, using only question-answer labels, to cite the time segments that support their answers, rewarding segments that are sufficient and necessary for the answer as judged by a frozen evidence scorer.
- **In plain words**: Video AI models can often answer questions about a clip correctly without showing which moment in the video the answer comes from, which makes their answers hard to check. This paper trains such a model to point to the relevant time segments alongside its answer, without needing humans to mark those moments by hand. The authors report gains in how accurately the models localize evidence on several benchmarks, including a 7.6-point improvement on NExT-GQA and 7.2 points on ReXTime.
- **Why it matters**: Being able to see where an answer comes from makes video AI easier to verify, and avoiding expensive hand-made time labels could make that practical at scale. The text does not show how these gains compare with other grounding methods beyond the reported improvements over the base model, so its wider significance is uncertain.
- **Background needed**: - Video question answering (VideoQA): a model reads a question about a video and produces an answer.
- Temporal grounding: identifying the specific time window in a video that supports an answer.
- Reinforcement learning (RL): a model improves by receiving reward signals for its outputs, rather than learning from labeled correct answers alone.
- GRPO (Group Relative Policy Optimization): an RL training method that compares several sampled answers to the same question against each other to decide which to reinforce.
- Counterfactual reward: a score based on what happens when evidence is kept or removed, here testing whether a segment alone supports the answer (sufficiency) and whether removing it weakens the answer (necessity).
- Frozen evidence scorer: a fixed, non-trained model that judges how well the cited segments support the answer.
- Annotation: human-provided labels; here the method avoids needing time-stamped labels. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that learns grounding from question-answer labels alone. During Group Relative Policy Optimization (GRPO) training, the policy cites temporal segments alongside its answer, and a frozen evidence scorer evaluates them with two counterfactual rewards. The sufficiency reward favors segments that alone support the answer, and the necessity reward favors segments whose removal weakens support for the answer. Across grounded VideoQA, temporal grounding, and general VideoQA benchmarks, Video-CER improves localization without any temporal supervision: over the base model, grounded answer accuracy improves by 7.6 points on NExT-GQA and 7.2 points on ReXTime.

</details>

## AI safety and alignment

### [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)
*Tao Han, Haiyan Yin, Jie-Jing Shao* · `cs.CR` · arXiv:2612.16507v1 · relevance 0.33

- **In one sentence**: The paper shows that adversarial image perturbations crafted on a public "sibling" model adapted from the same pretrained checkpoint transfer well to private decision models, and that fusing a bank of public models improves this transfer, with adversarial training helping mainly within the training domain.
- **In plain words**: Companies often build specialized decision-making AI, such as tools that assess financial risk, by quickly adapting a few shared public base models. This paper asks whether that shortcut makes the resulting private systems easier to fool with subtly altered images. The authors report that attacks built on a public relative of the target model succeed far more often than attacks on the shared original, and that combining several public models makes the attacks stronger.
- **Why it matters**: If many private decision systems share a few public ancestors, one publicly available model could be used to attack many of them without access to their internals, which matters for safety in sensitive settings. The text reports results on two commercial APIs, but the abstract gives few details on those tests, so how far the findings generalize beyond these benchmarks is unclear.
- **Background needed**: - Adversarial perturbation: a small, often invisible change to an input (here an image) that causes an AI model to give a wrong answer.
- Transfer attack: an attack crafted on one model that also works on a different model, without access to the second one.
- White-box attack: an attack that uses the target model's own internals, the strongest and usually most effective setting.
- Backbone checkpoint: a pretrained base model that others fine-tune for specific tasks.
- Attack success rate (ASR): the share of attacks that change the model's decision.
- Adversarial training: retraining a model on attacked examples to make it more robust.
- Benchmarks named in the text: Hateful Memes (meme classification), FinMME (financial multimodal tasks), KIE (key information extraction from documents), and DecisionRobust. · level: research-level
- Matched keywords: alignment, AI safety, red teaming

<details><summary>Original abstract</summary>

Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations flip 55.9\% of initially correct decisions, compared with 15.4\% for the shared ancestor and 62.5\% for white-box attacks on the same targets. Layer-depth and gradient analyses reveal that this sibling advantage crystallizes at the final decision readout and siblings retain shared spatial sensitivities and aligned perturbation directions. We then propose alignment-based fusion rules on a bank of public models to improve transfer across scales. Across six held-out targets and three seeds, fusion raises the mean ASR over a single D3-9B source from 12.9\% to 27.3\% on Hateful Memes, 20.1\% to 48.7\% on FinMME, 13.6\% to 39.6\% on KIE, and 21.0\% to 52.1\% on DecisionRobust. We also evaluate the model-bank attack on two commercial APIs, including Jev. Adversarial training mitigates model-bank attacks within the training domain, whereas its effects on other domains are smaller and less consistent, underscoring the need for lineage-aware defenses for private decision models. Keywords: AI Safety, Jev, System One Models, Adversarial Attacks, Red Teaming

</details>

### [Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts](https://arxiv.org/abs/2612.17306)
*Augusto Camargo* · `cs.AI` · arXiv:2612.17306v1 · relevance 0.29

- **In one sentence**: A conceptual perspective that uses seven analogies (tobacco, urban planning, oncology, and others) to propose a Dual Alignment Framework that pairs scrutiny of AI system behavior with scrutiny of who sets and can revise AI objectives and what evidence supports trust.
- **In plain words**: This paper argues that making AI systems behave as intended is only part of "AI alignment." The other part is deciding whose goals and values the systems should follow, and whether the organizations making those choices are accountable. The author works through the question by borrowing lessons from other fields, such as the tobacco industry, city planning, and cancer medicine, and proposes an analytical framework rather than a tested solution.
- **Why it matters**: It addresses a gap between technical safety work and questions of legitimacy and institutional oversight in AI governance. The text itself says the analogies do not establish that the industries are equivalent or that the proposed interventions work, so it is best read as a framing tool for discussion.
- **Background needed**: - AI alignment: research on getting AI systems to pursue the objectives their designers and users intend.
- Normative vs. technical alignment: whether the goals are the right ones (values, legitimacy) versus whether the system reliably does what it is told.
- Tobacco precedent: the history of industry claiming good intentions while independent evidence of harm was lacking, used here to separate declared benevolence from independently supported assurance.
- Urban planning analogy: separating how a system operates safely from the contested question of what social purpose it serves.
- Oncology analogy: differentiated risk assessment and adjusting interventions over time, as in tailored cancer treatment.
- Epistemic dispossession: losing control over what one can know or judge, a term drawn from a published talk abstract by philosopher Shannon Vallor.
- The paper is a conceptual essay, not an empirical study; it reports no experiments or measured results. · level: intermediate
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them. This perspective examines alignment through seven representational shifts drawing on sociology, industrial history, urban planning, oncology, and philosophy of technology. The tobacco precedent distinguishes declared benevolence from independently supported assurance; urban planning separates operational safety from contested social purposes; oncology motivates differentiated risk assessment and adaptive intervention. A dialogue with Shannon Vallor's AI mirror raises questions about human agency and, drawing on her published talk abstract, epistemic dispossession. Demis Hassabis's call for research outside technology companies connects technical safeguards with independent scrutiny. Each shift makes its assumptions, questions, and limits explicit. Building on work on normative and technical alignment, the article develops a definition-matching distinction, five conceptual propositions, and a Dual Alignment Framework. The framework examines system behavior alongside institutional accountability: who can authorize, contest, and revise objectives, and what evidence supports confidence in the resulting behavior? Reliable behavior and legitimate objective-setting require distinct but interacting forms of scrutiny. The contribution is an analytical instrument for AI safety and governance, not an empirically validated solution. Its analogies establish neither equivalence between industries nor the effectiveness of proposed interventions.

</details>

## Interpretability

### [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837)
*Niki van Stein* · `cs.AI` · arXiv:2612.16837v1 · relevance 0.29

- **In one sentence**: The paper applies mechanistic interpretability (reading and editing a language model's internal activations) to an LLM used as the variation operator in LLM-driven automated design of metaheuristics, probing what it encodes, what its prompt inputs it relies on, and whether steering it can control exploration versus exploitation.
- **In plain words**: Researchers now use large language models to write optimization algorithms automatically, but the model acts as a sealed box whose inputs and controls are unclear. This paper looks inside that box: it reads the model's internal signals while it writes code, and nudges those signals to make the generated algorithms more exploratory or more focused. The authors report that the signals can predict whether a generated algorithm will crash, and that the model mostly follows the parent code and error message in its prompt rather than the parent's score.
- **Why it matters**: It offers a new handle on how automated algorithm design works, giving a continuous control knob beyond the prompt and temperature setting. The reported results are mixed: steering toward exploitation lowered performance on the MA-BBOB benchmark by 0.19 AOCC, and the best steering depends on the problem, so practical value is still uncertain.
- **Background needed**: - Metaheuristics: general-purpose search methods (like evolutionary algorithms) for hard optimization problems.
- Automated algorithm design: using a program to propose and test new algorithms, here with an LLM generating the code.
- Variation operator: the step that creates new candidate solutions from existing ones, here done by the LLM.
- Mechanistic interpretability: studying a neural network's internal activations to find what information it uses and how to change its behavior.
- Activations and steering: internal numerical states of the model; steering adds a direction to them to shift output, e.g. toward exploring more.
- Exploration vs. exploitation: searching broadly for new options versus refining known good ones.
- AUROC: a 0 to 1 score for how well a signal separates two outcomes (0.5 is chance, 1 is perfect); 0.85 means fairly good.
- AOCC: a benchmark performance score (area over the convergence curve); higher is better, and MA-BBOB is a benchmark suite of optimization problems. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design space and lowers performance on MA-BBOB (-0.19 AOCC), while exploring after an unsteered start improves it. Which steering strength and direction help depends on the problem. Steering gives us a continuous parameter to control next to the prompt and the temperature.

</details>

### [Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives](https://arxiv.org/abs/2612.16160)
*Philine L. Bommer, Marlene Kretschmer, Anna Hedstr\"om et al.* · `cs.LG` · arXiv:2612.16160v1 · relevance 0.25

- **In one sentence**: The paper applies linear probing and mechanistic steering (vanilla, multi-layer, MERA) plus probe-initialized LoRA to the deep learning weather model Aurora, testing ENSO response and tropical cyclone wind bias correction, and releases the MISTIC toolkit.
- **In plain words**: Deep learning weather models can forecast well, but it is hard to see what they have learned inside. This paper borrows tools from research on language AI: it looks for internal "concepts" in the Aurora weather model, then nudges those internal signals to see how the forecast changes. In the tests described, nudging the El Niño/La Niña signal made the model's predicted phases stronger and reversed them, and a targeted adjustment reduced wind-speed errors for tropical cyclones.
- **Why it matters**: The work tries to check whether a weather model has learned real physics and to correct its forecasts without retraining or extra post-processing. It may matter for trust in AI forecasts, but the text reports results only for one model and a limited set of cases, so its wider value is still open.
- **Background needed**: - Deep learning weather prediction (DLWP): neural networks that forecast weather from past atmospheric data, as an alternative to physics-based numerical models.
- Interpretability: methods for understanding what a model computes internally, rather than only its inputs and outputs.
- Linear probe: a simple readout trained to detect whether a concept (e.g., a climate phase) is encoded in a model's internal activations.
- Steering / intervention: adding a direction to internal activations to push the model's output in a chosen direction.
- LoRA (low-rank adaptation): a cheap way to adjust a trained model by learning a small set of extra weights.
- ENSO: El Niño–Southern Oscillation, a recurring warm/cool pattern in the tropical Pacific that affects weather worldwide.
- Tropical cyclone maximum sustained winds: the peak wind speed of a storm, a key forecast quantity. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial gradients without revealing internal concepts or enabling internal model adaptation. In contrast, mechanistic interpretability research on large language models uses linear probes to read out internal concepts and mechanistic interventions to steer predictions directly. In DLWP, such methods could validate whether the model learned physical dynamics and enable targeted forecast corrections without retraining or post-processing, but their application remains largely unexplored. Here, we apply linear probing to the DLWP model Aurora, followed by four mechanistic interventions: vanilla steering, multi-layer steering, and MERA steering, alongside probe-initialized low-rank adaptation (Probe-LoRA). We study two cases: (A) assessing the dynamical response to interventions in the El~Ni\~no-Southern Oscillation (ENSO) activations, and (B) correcting forecast biases in tropical cyclone (TC) maximum sustained winds. For ENSO, vanilla additive steering both intensifies and reverses predicted El~Ni\~no and La~Ni\~na phases across all studied events, eliciting canonical teleconnection patterns that validate Aurora's learned dynamics. For TC maximum sustained winds, Probe-LoRA reduces mean wind speed error by $24\%$ pooled and up to $35\%$ in individual basins. Statistical post-processing yields lower scalar wind errors, but unlike mechanistic interventions, it does not maintain physical consistency across forecast variables. To support broader use and further research, we release all methods in the open-source Mechanistic Interpretability and Steering Toolkit for Intelligent Climate (MISTIC).

</details>

## AI for mathematics

### [LeanNTBench: A Lean 4 Benchmark of Textbook and Monograph Number Theory](https://arxiv.org/abs/2612.16713)
*Dakai Guo, Ruichen Qiu, Yunfei Li et al.* · `cs.CL` · arXiv:2612.16713v1 · relevance 0.32

- **In one sentence**: LeanNTBench is a Lean 4 benchmark of 474 source-attributed number theory problems (707 public proof obligations) drawn from 12 textbooks and monographs, used to measure how four automated proof-generating systems cover different subareas of number theory.
- **In plain words**: This paper introduces a test set of 474 number theory problems, taken from 12 textbooks and advanced reference books, written in Lean, a computer language that checks mathematical proofs automatically. The authors ran four automated proof-writing systems on these problems with a two-hour limit per problem. Those systems fully solved between 54.9% and 92.4% of the problems, and the hardest leftover problems were mostly in algebraic number theory and arithmetic geometry.
- **Why it matters**: A benchmark that breaks one field into specific, sourced problems gives a clearer picture of where automated provers are strong or weak than a single overall score would. It may help guide future work on AI-assisted mathematics, though the results only apply to the specific systems and supplied contexts tested.
- **Background needed**: - Formal proof: a proof written in a language (here Lean 4) that a computer can check step by step.
- Benchmark: a standard set of problems used to compare systems fairly.
- Autoformalization: translating an informal, human-written statement or proof into formal code.
- Proof obligation: a single claim that must be proved to complete a problem; a problem may contain several.
- Number theory subareas: elementary (integers, divisibility, congruences), algebraic (number fields), analytic, and arithmetic geometry (elliptic curves and related objects, including Iwasawa theory and p-adic Hodge theory, which are advanced specialist topics).
- Coverage: the share of problems a system fully solves; here, all public parts must be completed. · level: research-level
- Matched keywords: Lean, autoformalization, formal proof, mathematical reasoning

<details><summary>Original abstract</summary>

Evaluating mathematical reasoning within a single subject requires problems that span different mathematical objects, prerequisites, and proof methods. We introduce \bench{}, a Lean~4 benchmark of 474 source-attributed problems with 707 public proof obligations from 12 textbooks and monographs. The collection covers elementary and analytic number theory, algebraic and local number theory, elliptic curves, Iwasawa theory, and $p$-adic Hodge theory, together with supporting commutative algebra. Every problem includes paired informal and formal statements and reference proofs, supporting statement autoformalization, informal and formal proof generation, and proof autoformalization on the same mathematical content. Our experiments evaluate formal proof generation in a fixed supplied context, with reference proofs withheld and success requiring completion of every public obligation of a problem, including constructions and instances. Four proof-generating systems achieve whole-problem coverage of 54.9--92.4\% under a two-hour per-problem solving budget. All four solve all 46 divisibility, congruence, and residue problems, whereas 33 of the 36 problems left unsolved by all four belong to algebraic number theory or arithmetic geometry. The strongest system solves every problem solved by any of the other three. These results identify differences and remaining gaps in coverage within number theory under the evaluated system configurations and supplied contexts. The accompanying materials provide source attribution, formal targets, reference proofs, and problem-level solver outcomes and checkpoint evidence.

</details>

### [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067)
*Matteo Fischetti* · `cs.AI` · arXiv:2612.17067v1 · relevance 0.28

- **In one sentence**: A black-box multi-agent prompting protocol (CG-Lateral) that combines verification-gated orchestration with de Bono-style "provocation" prompts, applied to open math conjectures and checked with Lean 4 formalization, with open-weight ablations comparing it against consensus and majority-vote baselines.
- **In plain words**: The paper describes a way of coordinating several AI language models so they are less likely to keep returning to the same line of thinking when working on hard math problems. The authors report running it on open conjectures and producing 28 preprints, with each one checked by the Lean 4 proof assistant, though the checks cover different levels of completeness. Their controlled tests on smaller open-weight models found that, under matched compute limits, the accuracy gains over the simpler baselines were not statistically significant; the main measured benefit was lower solver latency from running four solvers in parallel.
- **Why it matters**: It is a concrete attempt to make AI-assisted math more systematic and auditable, and its negative ablation result is useful for judging how much such prompting scaffolds actually help. The text alone does not establish how the 28 results will hold up under expert review, so the claims about discovery should be read as the authors' own.
- **Background needed**: - LLM (large language model): an AI system that generates text, here used to attempt proofs.
- Multi-agent protocol: several model instances work in parallel and their outputs are combined under fixed rules.
- Majority vote (Maj@8): taking the most common answer among 8 samples; a standard baseline.
- Lean 4: a proof assistant that mechanically checks whether a proof is valid.
- Conjecture: a mathematical statement believed true but not yet proved.
- Ablation: a test that removes or varies parts of a method to see which parts matter.
- Statistical significance: whether an observed difference is likely more than chance.
- de Bono provocation: a lateral-thinking technique of deliberately stating an unrelated or absurd prompt to break out of habitual thinking. · level: research-level
- Matched keywords: Lean, mathlib, mathematical reasoning

<details><summary>Original abstract</summary>

Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual auditing; and (ii) stall-gated de Bono Provocation Operations (PO). Deployed on publicly available frontier Google Gemini, Anthropic Claude, and OpenAI GPT models (as of Dec. 6, 2026) across instances from AlphaEvolve, FrontierMath, geometric covering catalogues, and classical conjectures, the open-research protocol yielded a curated existence case series of 28 Zenodo preprints (13 closed, 15 proved subcases; median active wall-clock 3.8 h; author-logged PO attribution on 10/28). Every archive carries a Lean 4 kernel check (27 zero-dependency Pure Lean 4.36.0; 7 pure + 1 Mathlib/native_decide full statements, 18 finite/algebraic certificate cores, 2 axiomatic interfaces with external DRAT checkers). Five end-to-end journeys trace verbatim cues, audit catches, and Lean 4 formalization alongside non-PO contrast cases. Controlled open-weight ablations (Qwen3.5-9B, Qwen3-32B-FP8; 2,560 matched-cap plus 280 nominal-budget evaluations per method) show that under matched caps accuracy differences vs. Adaptive-Consistency, Wave44-Simple, and Maj@8 are non-significant (not replicating the nominal Block 1 lead over Maj@8), static automated PO templates remain indistinguishable from zero, and 4-wide wave parallelism cuts solver latency by 1.5-2.1x vs. sequential Adaptive-Consistency (while remaining slower than Maj@8 and Wave44-Simple).

</details>

## Robotics and embodied AI

### [ContactFlow: A video action conditioning that transfers across embodiments](https://arxiv.org/abs/2607.26579)
*Sami Azirar, Enrico Pallotta, Jan Nogga et al.* · `cs.RO` · arXiv:2607.26579v2 · relevance 0.18

- **In one sentence**: ContactFlow proposes an embodiment-agnostic action representation, the spatiotemporal trajectories of 3D contact points, for conditioning video world models, and reports zero-shot transfer to unseen robots from human and simulated data.
- **In plain words**: Robots and video-prediction models usually learn from the specific body or controls that performed an action, which makes the learned behavior hard to reuse on other machines. This paper describes ContactFlow, a way to describe a manipulation by tracking where contact happens between the acting body and objects over time, so the same description can apply to different bodies. The authors report that a video model conditioned on this description, trained with human and simulated data, predicts scene changes for unseen robots better than models conditioned on robot-specific actions trained with real-robot data.
- **Why it matters**: If a shared action description really works across bodies, it could let robot learning draw on cheap human video and simulation rather than costly real-robot data. The text is a summary only, so the size of the gains, the benchmark details and the limits of the approach cannot be judged from it.
- **Background needed**: - World model: a learned model that predicts how a scene will look in the future, often as video, given an initial image and some action.
- Embodiment: the physical form doing the action (e.g., a particular robot arm or a human hand).
- Conditioning: feeding extra information (here, the planned action description) into a model so its predictions depend on it.
- Contact point: the 3D location where the acting body touches an object or surface.
- Zero-shot: working on a new situation without any additional training on it.
- Sim-to-real: moving a policy or model trained in simulation to the physical world.
- Kinematics: the geometry of joint positions and motion, without considering forces. · level: research-level

<details><summary>Original abstract</summary>

We propose ContactFlow, an embodiment-agnostic action representation for video world models that encodes manipulation through the spatiotemporal trajectories of 3D contact points between an actor and the environment. We introduce the ContactFlow-335K dataset and a cross-embodiment benchmark, where a ContactFlow-conditioned video world model outperforms published world models zero-shot. Existing approaches condition on embodiment-specific actions, poses, or kinematics, tying the learned dynamics to a particular actor or control space. ContactFlow captures where contact occurs and how it moves over time, which determines how actions affect the environment, providing a common interface across different embodiments. We condition a video world model on ContactFlow to predict future scene evolution from an initial observation. Leveraging human and simulated data alone, the model transfers to unseen robots better than actor-centric conditioning trained with real-robot data. ContactFlow can also be obtained at inference time, which we validate for sim-to-real transfer and action selection.

</details>

### [DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)
*Zirui Li, Zhiqi Mao, Dongming Wu et al.* · `cs.RO` · arXiv:2612.16385v1 · relevance 0.16

- **In one sentence**: DriveSurgeon uses an LLM agent to repair a frozen end-to-end driving policy by directly editing a small number of its weights (weight-space programming), without backpropagation or expert actions in the failing situation, and reports results in CARLA and MetaDrive.
- **In plain words**: Self-driving car software sometimes fails in a specific situation, such as another car cutting in and needing a hard brake. This paper describes a way to fix that failure by having a language-model agent change a few of the software's internal numbers directly, rather than retraining it on expert examples. In simulation, the reported success rate on the failing cut-in-and-brake routes rose from 25.0% to 83.3% on unseen towns, and the fix was checked against ordinary driving.
- **Why it matters**: It offers a repair route that needs no expert demonstrations of the failing moment and is meant to avoid breaking behaviour that already worked, which is a known risk of fine-tuning. The results are simulator-only and come from the authors' own tests, so how well this carries over to real vehicles is not shown in the text.
- **Background needed**: - End-to-end driving policy: a neural network that maps sensor input directly to driving actions.
- Weights (parameters): the adjustable numbers inside a neural network that set its behaviour.
- Fine-tuning: retraining a model on new examples, usually needing labelled correct actions.
- Weight-space programming: writing or editing specific weight values by hand or by rule, instead of training.
- Closed-loop rollout: testing the car in a simulator that reacts to its own actions over time.
- CARLA and MetaDrive: driving simulators used for research.
- Retention checks: tests confirming that ordinary driving is not made worse by the change.
- Cut-in: a car moving abruptly into the lane ahead of the ego vehicle. · level: research-level

<details><summary>Original abstract</summary>

A driving policy that fails in a specific situation is usually repaired by fine-tuning on demonstrations, which needs expert actions where it fails and can erode behaviour that worked before. We present DriveSurgeon, to our knowledge the first application of weight-space programming (WSP) to end-to-end autonomous driving: a large language model (LLM) agent repairs a frozen driving policy by editing a few of its weights directly. The agent reads weights and recorded features, writes new values in closed form, tests them in budgeted closed-loop rollouts, and may submit only a candidate that passes retention checks on ordinary driving; it uses no backpropagation and no expert actions in the failing situation. In CARLA, the agent edits 265 of the 69 million parameters of a TransFuser v6 policy, turning a never-active neuron into a detector of a car cutting in and wiring it to the brake. On cut-in-and-brake routes in two towns the agent never drove, strict success rises from 25.0 % to 83.3 %, and to 75.0 % in a repeat pass, with no route broken, and on 141 ordinary routes it completes 93.6 % in a single pass with no reproducible regression and unchanged route times; an agent that practised only on the failing scenario instead stalled the car on 27.7 % of them. In MetaDrive, all 18 sessions significantly improve a policy under localization drift; with retention checks, drifted success doubles from 21.0 % to 42.9 % while clean success stays at 98.8 %.

</details>

## Security and cryptography

### [Post-quantum cryptography readiness in higher education: Institutional governance, barriers and external prompts](https://arxiv.org/abs/2612.16781)
*Andrew Holmes, Hsia-Ching Chang, Brady D. Lund et al.* · `cs.CY` · arXiv:2612.16781v1 · relevance 0.17

- **In one sentence**: A qualitative interview study of 13 U.S. college and university IT and cybersecurity leaders, analyzed through the technology-organization-environment framework and collective action and assemblage perspectives, examines institutional readiness for post-quantum cryptography migration.
- **In plain words**: Quantum computers may eventually break the encryption that protects today's data, so organizations need to switch to new "quantum-resistant" locks. This paper looks at how U.S. colleges and universities are preparing, which is mostly not driven by government rules. Based on interviews with 13 campus IT and security leaders, the authors found that about half had no plans for this switch, funding and staff knowledge were the main obstacles, and progress depended on outside pushes such as federal mandates, dedicated money, and vendor products.
- **Why it matters**: Universities hold sensitive student, health and research records that must stay private for decades, so the gap between readiness and risk matters. The paper's point that readiness depends on links to agencies, vendors and sector bodies may apply to other sectors without direct mandates, though the sample of 13 institutions limits how far the findings generalize.
- **Background needed**: - Encryption: scrambling data so only key-holders can read it.
- Post-quantum cryptography (PQC): new encryption methods designed to resist attacks from future quantum computers.
- Migration: replacing old encryption across systems, which is slow and costly.
- Legacy systems and IoT devices: older or connected hardware that is hard to update.
- Technology-organization-environment (TOE) framework: a common social-science model for why organizations adopt technology, looking at the tech itself, the organization, and its outside environment.
- Collective action: the problem of getting many independent groups to act together when no one is forced to.
- Qualitative interview study: findings come from detailed conversations, not large measured datasets. · level: intermediate

<details><summary>Original abstract</summary>

Post-quantum cryptography (PQC) migration is usually framed as a technical problem, but for organizations outside direct government mandates it is largely a governance problem. Universities hold student, health and research data that stay sensitive for decades, yet U.S. federal PQC mandates do not name them. We interviewed 13 IT and cybersecurity leaders at U.S. colleges and universities in summer 2026 and analyzed the data with the technology-organization-environment framework, collective action and assemblage perspectives. Vulnerability stemmed from legacy systems, IoT devices and older encrypted records; resilience rested on general security controls. Decentralization hindered visibility. About half of participants reported no PQC plans, and only one described concrete goals. Funding, knowledge and capacity were the main barriers, and progress was tied to federal mandates, dedicated funding and vendor adoption. Where mandates do not apply directly, readiness depends as much on connection to agencies, vendors and sector bodies as on internal capacity.

</details>

### [$f$-Differential Privacy Auditing without Distributional Assumptions](https://arxiv.org/abs/2612.15603)
*Antti Koskela* · `cs.LG` · arXiv:2612.15603v1 · relevance 0.14

- **In one sentence**: The paper proposes a high-confidence method for empirically auditing f-differential privacy trade-off curves that avoids assumptions of monotone likelihood ratios, smoothness, or a parametric curve family, and reports tighter bounds than threshold-based audits on toy problems and black-box DP-SGD auditing.
- **In plain words**: Privacy audits test whether a training method really protects individual data, by checking how well an attacker can guess whether a given record was used. Common audit methods squeeze the attacker's evidence into one score and try many cutoffs, which can give overly cautious results or, when the fitted curve is wrong, false claims of privacy loss. The authors propose an auditing approach that makes no such shape assumptions and comes with statistical confidence guarantees.
- **Why it matters**: Auditing is how claimed privacy guarantees for systems like DP-SGD (private neural network training) are checked in practice, so bounds that are both tighter and valid matter for trusting those claims. The text reports gains only on toy problems and black-box DP-SGD audits, so its broader impact is not established here.
- **Background needed**: - Differential privacy (DP): a formal guarantee that a computation's output barely changes whether or not any one person's data is included.
- Trade-off function (f-DP): a curve describing how well an attacker can simultaneously make false positives and false negatives when deciding if a record was used.
- Empirical auditing: estimating privacy loss by running attacks on a mechanism, rather than only from its proof.
- Score and threshold sweep: reducing outcomes to one number and trying every cutoff to classify members versus non-members.
- Monotone likelihood ratio: a shape property of the score distributions that makes a threshold sweep recover the full curve; the paper's point is that this depends on the chosen score.
- High-confidence bound: a lower bound on privacy loss that holds with a stated probability, accounting for sampling noise.
- DP-SGD: differentially private stochastic gradient descent, a standard way to train neural networks with DP. · level: research-level

<details><summary>Original abstract</summary>

Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.

</details>

## Algorithms and complexity

### [Improved Approximation Algorithms for Two Spanning Tree Problems](https://arxiv.org/abs/2612.16418)
*Zhenrui Zhang, An Zhang* · `cs.DS` · arXiv:2612.16418v1 · relevance 0.22

- **In one sentence**: Deterministic approximation algorithms that improve the previous 1/2-approximation for Maximum Weight Internal Spanning Tree (to 7/10) and Maximum Leaf Spanning Tree (to 2/3+ε), using concave-function optimization, maximum-entropy rounding, and derandomized cycle repair.
- **In plain words**: This paper looks at two ways of picking a tree inside a network so that the tree is as good as possible under a scoring rule: one rewards vertices that are not at the ends of branches (internal vertices), and the other rewards having many branch endpoints (leaves). Finding the best such tree is hard, so the authors design procedures that are guaranteed to get reasonably close to the best value. Their method first solves a smoothed, relaxed version of the problem and then turns that answer into an actual tree, with the random steps replaced by fixed rules.
- **Why it matters**: The text reports guaranteed quality improvements over the earlier 1/2 bound for both problems, which is the main contribution. How much this matters beyond the theory community is not stated in the text, so its wider significance is unclear.
- **Background needed**: - Spanning tree: a set of network connections that links every node with no loops.
- Approximation algorithm: a fast procedure that guarantees a solution within a known fraction of the best possible value (e.g., 7/10 means at least 70% of optimal, in the worst case).
- Internal vertex / leaf: a node with two or more connections in the tree / a node with only one connection.
- Fractional relaxation: solving a version where choices can be partial fractions, then rounding back to whole choices.
- Derandomization (conditional expectations): replacing random choices with deterministic ones that do at least as well on average.
- Maximum-entropy rounding: a way of spreading choices as evenly as possible while keeping the required totals. · level: research-level

<details><summary>Original abstract</summary>

We present deterministic approximation algorithms for two spanning tree problems on connected undirected graphs, improving upon the previous $1/2$-approximation for both. For Maximum Weight Internal Spanning Tree with nonnegative vertex weights, we obtain a $7/10$-approximation algorithm. For Maximum Leaf Spanning Tree, we obtain a $(2/3+\epsilon)$-approximation algorithm. For the first problem, we optimize a concave function of the fractional degrees and use a maximum-entropy rounding scheme on a sparse support with the same degrees. For the second, we round a fractional cover by small rooted trees via a random ordering of the trees followed by cycle repair. To exceed the local $2/3$ bound, we compare additional trees obtained from high-degree vertices, short cycles, and a large-girth leaf bound. Both rounding schemes are derandomized by the method of conditional expectations.

</details>

### [Optimal Bounds for Differentially Private All-Pairs Shortest Paths](https://arxiv.org/abs/2612.16669)
*Anders Aamand, Rasmus Pagh, Lukas Retschmeier* · `cs.DS` · arXiv:2612.16669v1 · relevance 0.13

- **In one sentence**: The paper gives a differentially private algorithm that releases a noisy copy of a weighted graph whose shortest-path distances are accurate to within O(n/ε) additive error with high probability, matching a known lower bound up to constant factors.
- **In plain words**: The paper is about publishing a version of a road-like network (a graph of places joined by weighted links, such as travel times) so that people can compute shortest routes from it without revealing exactly how much any single link weighs. The authors show a simple method works: add random Laplace noise to each link's weight, then floor each result at 1/ε. They report that the resulting shortest-path distances are off by at most on the order of n/ε, which matches an earlier lower bound showing that no private method can do much better.</plain>
<parameter name="why">The result closes a gap between a previously known upper bound (with an extra log n factor) and a lower bound, so the error is now known to be tight up to constant factors. It is a theory result, and the text does not discuss practical deployments or other applications.
- **Background needed**: - Graph: a set of vertices (points) joined by edges (links), each with a non-negative weight (such as a length or cost).
- Shortest path: the route between two vertices with the smallest total weight.
- Differential privacy: a guarantee that the output of an algorithm barely changes if one person's data is added or removed; ε (epsilon) measures the strength of this guarantee, with smaller ε meaning stronger privacy and more noise.
- Laplace noise: random values drawn from a bell-like distribution with heavier tails, used to hide true values.
- Additive error: the amount by which a computed answer can differ from the true answer, measured as a fixed offset.
- Big-O notation: describes how an error grows with problem size n, ignoring constant factors.
- ℓ1 neighboring: two weight vectors count as neighbors if their total absolute difference is small; this defines what privacy protects. · level: research-level

<details><summary>Original abstract</summary>

For an $n$-vertex graph $G=(V,E,w)$, we consider the problem of privately releasing a synthetic graph $\tilde G=(V,E,\tilde w)$ under the $\ell_1$ neighboring relationship on the vector $w$ of non-negative weights, such that the shortest paths in $\tilde G$ are approximate shortest paths in $G$ within some additive error. This problem was introduced by Sealfon [PODS 2016] who showed that there exists an $\varepsilon$-differentially private algorithm for the problem with error $O(n\log(n)/\varepsilon)$ and provided a worst-case lower bound which, after a simple rescaling, implies $\Omega(n/\varepsilon)$ expected maximum error for any $\varepsilon$-differentially private algorithm. We show that the private algorithm which draws independent $Z_e\sim \operatorname{Lap}(1/\varepsilon)$ for each $e\in E$ and defines \[\tilde w(e)=\max(1/\varepsilon,w(e)+Z_e),\] yields a synthetic graph that, with probability $1-\exp(-\Omega(n))$, has maximum error $O(n/\varepsilon)$, thus matching Sealfon's lower bound within constant factors.

</details>

## Programming languages and formal methods

### [How AI Agents Refactor, and How We Perceive It](https://arxiv.org/abs/2612.17282)
*Eman Abdullah AlOmar, Vaansh Virral Sanghrajka, Xing Qian et al.* · `cs.SE` · arXiv:2612.17282v1 · relevance 0.12

- **In one sentence**: An empirical study of refactoring-related pull requests from human developers and five AI coding agents (OpenAI Codex, Devin, GitHub Copilot, Cursor, Claude Code), drawn from 11,345 PRs in the AIDev dataset, examining what is documented, why, how, and with what review effort.
- **In plain words**: Software teams increasingly ask AI coding agents to tidy up existing code, a task called refactoring, which means restructuring code without changing what it does. This paper looks at how people request such changes in GitHub pull requests (proposed code changes sent for review), how the AI agents respond, and how much work reviewers have to do. The authors mined 11,345 refactoring-related pull requests from human developers and five AI agents, but the summary text does not report specific findings.</plain>
<parameter name="why">As AI tools take on more routine maintenance work, understanding how they refactor and how reviewers react matters for code quality and team workflows. The text gives only the study's aims and method, so its conclusions and their strength cannot be judged from this summary alone.
- **Background needed**: - Refactoring: changing the internal structure of code while keeping its behavior the same, such as renaming, splitting, or simplifying functions.
- Pull request (PR): a proposed set of code changes posted on GitHub so teammates can review it before it is merged.
- AI coding agent: a tool that can write and submit code changes with little human direction, here including OpenAI Codex, Devin, GitHub Copilot, Cursor, and Claude Code.
- AIDev dataset: a collection of PRs made by AI agents and humans, used here as the source of the study's data.
- Text mining: using automated keyword and pattern searches to find relevant items in large amounts of written material.
- Review effort: how much time and back-and-forth human reviewers spend before accepting a change. · level: intermediate

<details><summary>Original abstract</summary>

Artificial intelligence (AI) coding agents are rapidly gaining traction and are increasingly employed across a wide range of software engineering tasks. As AI-assisted refactoring tools become more integrated into development workflows, there remains a limited understanding of how devel- opers articulate their refactoring needs when interacting with these agents in GitHub pull requests (PRs), as well as how AI agents process and respond to such refactoring-related PRs. Aims. To address this gap, our objective is to understand the practice of refactoring in human and AI agent PRs, from what (documentation), why (intent), how (refactoring operation), and finally impact (review effort). Method. This paper investigates PRs created by human developers and five widely-used AI agents, includ- ing OpenAI Codex, Devin, GitHub Copilot, Cursor, and Claude Code, analyzing 11,345 refactoring-related PRs derived from the AIDev dataset. Our method involves text mining GitHub PRs for refactoring-related changes and examining developers' and agents' refactoring practices.

</details>

### [Does One Question Suffice? Single-Turn Clarification for Underspecified Code Generation](https://arxiv.org/abs/2612.17115)
*Md Zahidul Haque, Saima Afrin, Antonio Mastropaolo* · `cs.SE` · arXiv:2612.17115v1 · relevance 0.08

- **In one sentence**: The paper studies how a code-generation model should use a single clarifying question for underspecified prompts, comparing an option-choice question (InfoGain) with a read-back question that describes the draft's behavior and invites correction, evaluated with turn-discounted success on HumanEval-style tasks in the ICSE 2027 Clarification Challenge.
- **In plain words**: Programmers often write vague requests, and an AI coding assistant may guess wrong about what the program should do. This paper asks what single question an assistant should ask to pin that down. The authors' first system asked the user to pick between possible behaviors, but answers could still leave a wrong assumption in the code; a later version instead described the draft's behavior and asked the user to correct it, which scored better in their comparisons.
- **Why it matters**: The work is a competition entry reporting incremental design changes and scores, so its importance is modest and specific to this benchmark. It may matter for how interactive coding tools decide when and how to ask users for clarification, but the text does not show how the approach transfers beyond these tasks.
- **Background needed**: - Underspecified prompt: a task description that leaves some program behavior open to interpretation.
- HumanEval-style tasks: small programming problems, each checked by hidden test cases.
- Function signature: the function's name and parameters, which the prompt may or may not provide.
- Turn-discounted success (TDS): a score that rewards passing solutions but penalizes each clarifying question asked.
- Read-back: the assistant restates what its draft code does and invites the user to correct it.
- GPT-4.1-mini: the language model used in the paired comparisons. · level: research-level

<details><summary>Original abstract</summary>

A natural-language prompt can leave the behavior of a program open to interpretation. If a code model can ask the user one question to clarify that behavior, what should it ask? In the Clarification Challenge at the 2027 International Conference on Software Engineering (ICSE), our initial system, InfoGain, asked a simulated user to choose between plausible behaviors. Failed tests and clarification exchanges showed that answering the question could leave a mistaken assumption in the code. Drawing on two other entries, we tried read-back, describing the draft's behavior and inviting a correction. On HumanEval-style validation tasks, one version combined revised coding instructions with read-back when the prompt supplied a function signature (name and parameters). In two paired comparisons with GPT-4.1-mini, it outscored the initial system by 11.25 and 8.51 points in turn-discounted success (TDS), which discounts passing solutions for each question asked. The final system also used read-back without signatures and adapted calls to generated functions. It scored 78.07% TDS on validation and 75.43% on the organizers' hidden test, sixth among 17 ranked entries. It solved 44 of 121 validation tasks whose prompts omitted at least three requirements.

</details>

## Systems and networking

### [Beyond the Homogeneity Wall: A System-Level Perspective on Emerging Accelerators for Heterogeneous Agent Serving Clusters](https://arxiv.org/abs/2612.15798)
*Haoran Wu, Can Xiao, Hanzhang Shen et al.* · `cs.DC` · arXiv:2612.15798v1 · relevance 0.10

- **In one sentence**: The paper introduces QuettaSim, a simulator that extrapolates from kernel-level measurements to estimate latency, throughput, power, and cost of cluster-scale LLM serving across existing and emerging AI accelerators, and reports a "homogeneity wall" that heterogeneous device mixes may overcome.
- **In plain words**: AI chatbots and similar tools run on large clusters of specialized chips, and hundreds of new chip designs have been proposed, but few studies test how these chips behave together in a full working system. This paper builds a simulator, QuettaSim, that predicts speed, power use, and cost for realistic multi-turn workloads from a small set of chip-level measurements. The authors check it against thousands of profiling runs and a 96-GPU cluster, then simulate over 100 chip types. They report that clusters built from one hardware type hit a performance ceiling, which they call the homogeneity wall, and that mixing different chips for different stages of the work can get past it.
- **Why it matters**: Choosing hardware for AI serving is a large cost and energy decision, and this text suggests that mixing chip types, not just buying faster identical ones, may help. Its practical value depends on how accurate the simulator is for chips it was not measured on, which the summary alone does not establish.
- **Background needed**: - AI inference: running a trained model to produce outputs, as opposed to training it.
- Accelerator: a specialized chip (such as a GPU) that speeds up AI computation.
- Serving cluster: many connected machines that handle user requests together.
- KV cache: stored intermediate results from earlier text, reused to avoid recomputation; "hierarchical" means spread across fast and slow memory tiers.
- Prefill/decode (PD) disaggregation: running the two phases of text generation on separate hardware; AF and PDAF refer to related splits of the work.
- Speculative decoding: a small model proposes tokens that a larger model checks, to speed up generation.
- Latency and throughput: time per response versus total responses per unit time.
- Simulation and extrapolation: predicting system behavior with a model rather than building every configuration. · level: research-level

<details><summary>Original abstract</summary>

Over the past three years, academic researchers have proposed more than 150 accelerator designs for AI inference, and 48 hardware vendors and startups have announced approximately 500 accelerators. Few studies, however, examine how these accelerators perform in large, interconnected serving systems. We present QuettaSim, a composable framework for cluster-scale LLM serving simulation that enables system-level evaluation of existing and emerging accelerators. QuettaSim extrapolates from a small set of kernel-level measurements to predict end-to-end latency, throughput, power, and cost for realistic multi-turn workloads. It explores parallelization strategies, hierarchical KV caching, PD/AF/PDAF disaggregation, and speculative decoding. We validate QuettaSim using more than 10,000 profiling runs covering 16 device types from five vendors, measurements from a production-scale 96-GPU cluster, and real human-agent traces spanning six task types and multiple modalities, including language, image, video, and speech generation. We then use published specifications to simulate more than 100 types of commercially available and emerging accelerators. Our simulations identify a performance limit for clusters built from a single hardware type today, which we call the homogeneity wall. Heterogeneous deployments can surpass this limit by assigning different devices to the serving stages they execute most efficiently.

</details>

### [HELIOS: An HBM-Based Architecture for End-to-End Hyperdimensional Computing](https://arxiv.org/abs/2612.15743)
*Ahmed Mamdouh, Sabrina Hassan Moon, John Taylor Maurer et al.* · `cs.AR` · arXiv:2612.15743v1 · relevance 0.09

- **In one sentence**: HELIOS is a processing-in-memory system built inside High-Bandwidth Memory (HBM) that runs the full hyperdimensional computing pipeline (encoding, training, and inference) near the memory cells to speed up classification.
- **In plain words**: Computers spend much of their time and energy shuttling data back and forth between the processor and memory. This paper proposes HELIOS, which places the core computation inside a stacked memory chip so the data does not have to travel far. The authors report speedups over a CPU and a GPU on four standard datasets (MNIST, ISOLET, UCIHAR, LANG), with much larger gains for inference than for training.
- **Why it matters**: Data movement is a major cost in modern AI and data-processing hardware, so designs that compute inside memory are an active research direction. The reported numbers are the authors' own simulation or prototype results as summarized here, and the text does not show how they hold up on other workloads or real hardware.
- **Background needed**: - Hyperdimensional computing (HDC): represents data as very long vectors (thousands of numbers) and classifies by simple operations on them; it is compact and tolerant of errors.
- Processing-in-memory (PIM): doing computation inside or next to memory chips instead of moving data to a separate processor.
- High-Bandwidth Memory (HBM): memory chips stacked vertically in layers, giving very high data throughput and many independent banks that can work in parallel.
- Training vs. inference: training adjusts the model using labeled examples; inference uses the trained model to classify new inputs.
- Speedup claims here are relative to a CPU and a GPU baseline; the abstract does not describe the exact hardware setup or the energy measurement method. · level: research-level

<details><summary>Original abstract</summary>

Hyperdimensional computing (HDC) represents information in a high-dimensional space, offering advantages over deep neural networks (DNNs) such as compact models, robustness to soft errors, and the ability to perform one/few-shot learning without significant accuracy loss. Despite its potential, encoding data into hyperdimensional representations is bottlenecked by data movement between processors and memory in conventional systems. Processing-in-memory (PIM) mitigates this by embedding computation near or within memory, reducing latency and energy consumption. High-Bandwidth Memory (HBM) is a 3D-stacked DRAM technology that provides high internal bandwidth and bank-level parallelism, making it well suited for data-intensive workloads. In this work, we present HELIOS, the first hyperdimensional in-HBM system for fast and energy-efficient classification. By performing encoding, training, and inference near memory, HELIOS eliminates off-chip data movement and fully exploits bank-level parallelism, achieving up to 39.5x training speedup over a CPU and up to 3.2x over a GPU. For inference, near-memory parallelism delivers even larger gains, reaching up to 1247.6x over the CPU and up to 100.0x over the GPU. These performance improvements come with energy reductions of over three orders of magnitude, while maintaining minimal impact on memory capacity, demonstrating HELIOS's hardware and energy-efficient performance on datasets such as MNIST, ISOLET, UCIHAR, and LANG.

</details>

## Human-computer interaction

### [Heads-Up Agentic Interactions: Opportunities and Challenges](https://arxiv.org/abs/2612.16150)
*Shengdong Zhao, Hai-Ning Liang, Haiming Liu et al.* · `cs.HC` · arXiv:2612.16150v1 · relevance 0.10

- **In one sentence**: A position paper proposing the Specify-Monitor-Evaluate cycle as a model of how users delegate work to AI agents, and arguing that optical see-through smart glasses could support that cycle while users stay engaged with physical activity, with three named research challenges.
- **In plain words**: AI systems are shifting from answering single questions to carrying out longer tasks on their own, such as planning steps and using tools. This paper describes the recurring things a person does while handing off such work: stating the goal, checking on progress, and judging the result. It argues that smart glasses, which show information over the real world, could help people do these steps without pulling them away from what they are physically doing.
- **Why it matters**: As AI agents take on longer jobs, how people hand off work and keep track of it becomes a design question, not only a technical one. The paper is a framing and agenda rather than a study, so its value lies in the questions it poses; it does not show that smart glasses work for this.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text that generates responses.
- AI agent: a system that plans steps, uses tools such as search or software, and works on a task over time with limited supervision.
- Human-AI alignment: making sure an AI system's behavior matches what the person actually wants; the paper builds on a prior split into specification, process, and evaluation alignment.
- Optical see-through smart glasses: wearable displays that overlay digital content on the view of the real world, so the wearer can still see their surroundings.
- Glanceable display: information designed to be understood in a brief look.
- Position paper: an argument and research agenda, typically without new experiments. · level: intermediate

<details><summary>Original abstract</summary>

Large language models are moving from question-answering systems toward agents that plan, call tools, and execute tasks over extended periods. Building on recent work that decomposes human-AI collaboration into specification, process, and evaluation alignment, we describe three recurring human actions in delegated work: specifying a goal, monitoring progress, and evaluating output. We refer to this pattern as the Specify-Monitor-Evaluate (S-M-E) cycle. When users coordinate multiple concurrent agents, the cycle creates an intermittent rhythm of attention, with high involvement at the beginning and end of a task and lighter monitoring during autonomous execution. The interaction problem is therefore not only how to control an agent, but how to support repeated specification, monitoring, and evaluation without drawing users away from ongoing physical activity. We argue that optical see-through smart glasses are a promising platform for this problem because they combine persistent availability with situated presentation in the physical world. We identify three research challenges for heads-up agentic interaction: low-friction specification, glanceable but information-rich monitoring, and precise correction.

</details>

### [Is it Explanation or Control? An Experimental Study of Counterfactual Explanations and User Control in News Recommender Systems](https://arxiv.org/abs/2612.17106)
*Fehmican Aydemir, Jasmin Kareem, Martijn C. Willemsen* · `cs.HC` · arXiv:2612.17106v1 · relevance 0.08

- **In one sentence**: A 2x2 between-subjects study (pilot N=70, main N=258 on Prolific) of counterfactual explanations and reading-history control in a custom news recommender interface, modeling how perceived agency, transparency, trust, and satisfaction relate.
- **In plain words**: News apps pick which stories you see using rules you usually cannot inspect or change. This paper tests a prototype news app that offers two possible aids: "what-if" explanations showing how a different reading history would change the recommendations, and a way to edit that reading history. Participants were randomly assigned to versions with or without each feature, and the researchers measured trust, satisfaction and how they engaged.
- **Why it matters**: It addresses a practical question for designers of news recommenders: whether explaining the system or giving users control over it does more for trust. The reported finding that explanations, rather than control, were linked to trust and transparency is a relevant design signal, though the text does not show how well it would hold outside this study setting.
- **Background needed**: - Recommender system: software that ranks or selects items (here, news articles) for each user based on their past behavior.
- Counterfactual explanation: an explanation of the form "if your input had been different, the output would have been different."
- User control: letting people edit the data or settings the system uses to personalize.
- Between-subjects design: each participant experiences only one condition, so groups are compared with each other.
- 2x2 design: two factors (explanation yes/no, control yes/no), giving four combinations.
- Perceived transparency and agency: how much users feel they understand the system and can influence it.
- Prolific: an online platform where researchers recruit paid participants.
- Pilot study: a small preliminary test used to refine the design before the main study. · level: intermediate

<details><summary>Original abstract</summary>

Personalized news recommender systems shape what information users encounter online, yet they often operate according to criteria that users cannot easily understand or control. Prior work has studied transparency and control mechanisms in recommender systems, but it remains unclear which of the two drives better user outcomes, and whether counterfactual explanations in particular support user agency. We investigate this through NewsFlow, a custom news recommender interface supporting counterfactual explanations and reading-history control. In a $2 \times 2$ between-subjects design, we vary explanation and control features to evaluate their individual and joint effects on user satisfaction and engagement. We report a pilot study (N=70) that informed our design, followed by a main study (N=258) on Prolific. Combining self-report measures with behavioral interaction data, we model the relationships between perceived transparency, agency, personalization, trust, and satisfaction. Across both studies, we find converging evidence for the role of counterfactual explanations and control in shaping trust and transparency. Explanations increased users' sense of agency, which in turn drove perceived transparency, and transparency positively predicted both trust and satisfaction. Control showed the opposite pattern, reducing rather than enhancing transparency. Combining explanations with control further reduced satisfaction in the main study, but not in the pilot, possibly due to recommendation quality. These results suggest that explanations, more than control, should be prioritized to build trust in news recommender systems, and motivate future work on the role of recommendation quality and longer-term user behavior in explanation and control mechanisms.

</details>

## Information theory

### [Connections between Information Theory and Estimation Theory in Noisy Coded Networks: Precoding on Network Level](https://arxiv.org/abs/2612.15913)
*Samah A. M. Ghanem, Muriel Medard* · `cs.IT` · arXiv:2612.15913v1 · relevance 0.20

- **In one sentence**: The paper proposes a precoding scheme for noisy linear network-coded flows that piggy-backs stronger source inputs onto weaker ones, building on information-estimation relations, and reports that this achieves the cut-set upper bound at high and high/low mixed SNR regimes.
- **In plain words**: This paper looks at how to send several data streams through a shared network where messages get mixed together and corrupted by noise. The authors use a known mathematical link between how much information can be carried and how well the receivers can estimate the original signals. Based on that link, they design a way to combine the streams in advance, so the stronger signal carries the weaker one along with it.
- **Why it matters**: The text claims the scheme is necessary and sufficient to reach the cut-set upper bound (a theoretical ceiling on network throughput) in the stated SNR regimes, and that the order in which sink nodes estimate signals determines which input to piggy-back. Its wider significance beyond these regimes is not shown in the excerpt, so it is best read as a targeted theoretical result.
- **Background needed**: - Information theory: the study of the maximum rate at which data can be reliably sent over a noisy channel.
- Estimation theory: the study of how accurately a receiver can recover a signal from noisy observations.
- Network coding: letting intermediate nodes mix messages instead of only forwarding them.
- Precoding: transforming signals before transmission so they suit the channel or network.
- Cut-set upper bound: a limit on how much data can flow across a network, set by its bottleneck cuts.
- SNR (signal-to-noise ratio): how strong the signal is relative to noise; "high" and "mixed" regimes refer to particular SNR ranges.
- Piggy-backing: here, sending a weaker source's information together with a stronger one's. · level: research-level

<details><summary>Original abstract</summary>

In this paper, a new class of problems are high- lighted capitalizing on recent proofs of fundamental relations between information theory and estimation theory in noisy linear network-coded flows. Capitalizing on such relations, we provide precoding designs that are adapted to the equivalent network level. In particular, the scheme proposes piggy-backing strong source inputs the weaker ones, a precoding scheme necessary and sufficient to achieve the cut-set upper bound at the high- and high/low mixed-snr regimes. We show that the order of estimation at the sink nodes is fundamental to the selection of which input to piggyback the other.

</details>

### [Quantum Channel Simulation With Unreliable Resources](https://arxiv.org/abs/2612.15748)
*Husein Natur, Uzi Pereg* · `quant-ph` · arXiv:2612.15748v1 · relevance 0.14

- **In one sentence**: The paper studies quantum channel simulation (the quantum reverse Shannon problem) where the shared entanglement and quantum communication may be unavailable, with the receiver but not the transmitter knowing whether they are present, and gives one-shot achievability bounds plus regularized inner and outer bounds on the asymptotic rate region using sequential decoding built from blind source compression and state redistribution.
- **In plain words**: Quantum communication often assumes two resources: a clean quantum link and pre-shared entanglement, which is fragile and hard to keep. This paper asks how a sender can simulate a target quantum channel when those resources may or may not be there, and the sender does not know which case holds while the receiver does. The authors give a single encoding scheme that meets a guaranteed output when the resources are missing and a larger output when they are present.
- **Why it matters**: Entanglement that is generated by heralded processes may succeed or fail, so a protocol that adapts to unknown availability is relevant to near-term quantum networks. The text presents this as a theoretical framework and does not report experiments or practical performance, so its practical impact is uncertain.
- **Background needed**: - Quantum channel: a way of sending quantum information (qubits) through a noisy or ideal medium.
- Quantum entanglement: a correlation between particles shared by two parties, used as a resource for communication tasks.
- Quantum reverse Shannon problem: asks how many bits of communication and how much entanglement are needed to simulate a quantum channel.
- Heralded entanglement: entanglement generation that signals (heralds) to the parties whether it succeeded.
- Sequential decoding: the receiver recovers information in stages, with later stages using earlier results.
- Quantum state redistribution and source compression: standard quantum information tasks for moving and compressing quantum states using side information.
- One-shot vs asymptotic: single use of a protocol versus behavior over many repeated uses. · level: research-level

<details><summary>Original abstract</summary>

We study the quantum reverse Shannon problem with unreliable resources. In the conventional setting, quantum channel simulation relies on noiseless quantum communication and pre-shared entanglement. However, these resources may not always be available, particularly since entanglement is fragile and difficult to generate and maintain. We consider a model in which the transmitter does not know whether the unreliable resources are available, whereas the receiver knows their status. This asymmetry is motivated by heralded entanglement generation. When the unreliable resources are unavailable, the receiver is required to reconstruct a guaranteed output of the target channel. When the resources are available, the receiver reconstructs an extended output. The challenge is to satisfy both reconstruction requirements using a common encoding scheme that is independent of resource availability. We derive one-shot achievability bounds for a fixed input state and establish regularized inner and outer bounds on the asymptotic quantum communication rate region. Our coding scheme employs sequential decoding. In the first stage, blind quantum source compression enables the receiver to reconstruct the guaranteed output along with auxiliary quantum information. In the second stage, quantum state redistribution enables the reconstruction of the extended output when the unreliable resources are available, using the systems reconstructed in the first stage and the receiver's share of the entanglement resource as side information. As a tool of independent interest, we determine the optimal rate for the universal transfer of a quantum system to a receiver whose quantum side information is generated from the input by a given isometry.

</details>

## High-energy theory and gravity

### [2D Yang-Mills, topological string theory and the AdS/CFT correspondence](https://arxiv.org/abs/2612.15662)
*Matthias R. Gaberdiel, Bob Knighton, Kiarash Naderi* · `hep-th` · arXiv:2612.15662v1 · relevance 0.25

- **In one sentence**: The paper builds a topological string theory whose genus expansion reproduces the 1/N expansion of free chiral 2D Yang-Mills theory via a deformed symmetric product orbifold, and interprets it as a zero-tension sigma model on AdS3.
- **In plain words**: The paper studies a simplified quantum gauge theory in two dimensions (a toy version of the forces in particle physics) and asks how it relates to string theory. The authors construct a version of string theory that reproduces the expansion of this gauge theory in powers of 1/N, where N is the size of the gauge group. They then show that this string theory can be described as a worldsheet model living on a curved space called AdS3, in the limit where the string's tension goes to zero.
- **Why it matters**: It offers a concrete holographic link between a gauge theory and a string worldsheet description, which is the kind of correspondence the AdS/CFT framework is about. The text does not say how far the construction extends beyond the free chiral case it treats, so its wider reach is uncertain.
- **Background needed**: - Gauge theory: a physics framework (like the one behind the Standard Model) in which forces come from symmetry groups; here SU(N) is the symmetry group.
- Large-N limit: studying the theory as the group size N becomes very large, where expansions in 1/N organise the results.
- Two-dimensional Yang-Mills: a simplified version of gauge theory with one space and one time dimension, which is mathematically tractable.
- Topological string theory: a simplified string theory whose quantities depend only on global shape data rather than local geometry; here, counts of branched covering maps.
- Genus expansion: an expansion of string quantities by the topology (number of holes) of the surface.
- Symmetric product orbifold: a construction taking copies of a space and identifying them under permutations, used as a string background.
- AdS/CFT correspondence: a duality proposing that a gravity theory in anti-de Sitter space is equivalent to a quantum field theory on its boundary.
- Worldsheet and string tension: the two-dimensional surface a string sweeps out, and the energy per unit length of the string. · level: research-level

<details><summary>Original abstract</summary>

The large-$N$ limit of two-dimensional Yang-Mills (YM) theory with gauge group $\text{SU}(N)$ has long been known to be closely related to perturbative string theory. 2D YM theory admits a $1/N$ expansion whose coefficients can be organised into topological data of branched covering maps. We construct a topological string theory whose genus expansion recovers the $1/N$ expansion of free chiral 2D YM theory by relating the latter to a deformation of a symmetric product orbifold. We further show how this topological string theory can be understood in terms of a worldsheet sigma model on $\text{AdS}_3$ in the limit of zero string tension, providing a holographic realisation of the worldsheet dual of 2D YM theory.

</details>

### [Instantons in Two-dimensional Yang-Mills from D1-Branes in Dual String Theory](https://arxiv.org/abs/2612.17330)
*Pronobesh Maity* · `hep-th` · arXiv:2612.17330v1 · relevance 0.22

- **In one sentence**: The paper proposes that Euclidean D1-branes wrapping the target torus in a bosonic string dual to chiral 2D Yang-Mills at large N and finite 't Hooft coupling describe its instanton sectors, and reports disc partition function and one-point function checks supporting this non-perturbative extension of the duality.
- **In plain words**: The paper is about a proposed link between a simplified gauge theory (a model of particle-like forces confined to a two-dimensional space) and a string theory. Gauge theories have special solutions called instantons, which are tunneling-like configurations that a simple perturbative calculation misses. The authors suggest that certain flux-carrying objects in the string theory, called D1-branes, correspond to these instanton configurations, and they check this against two calculations.
- **Why it matters**: Finding a string-side description of non-perturbative effects in a solvable gauge theory would test how far the proposed duality extends beyond the simple perturbative regime. The text only reports checks of an instanton action and a holonomy phase, so it is best read as supporting evidence for a conjecture rather than a settled result.
- **Background needed**: - Gauge theory: a physics framework for forces (like the strong force), here in two space-time dimensions.
- Yang-Mills at large N_c: a version of the gauge theory with a large number of colours N_c, where calculations simplify.
- 't Hooft coupling: a combined measure of interaction strength in the large-N limit.
- Instanton: a non-perturbative solution of a gauge theory, invisible to ordinary term-by-term expansions; it has an action (a cost) and can carry a phase.
- Holonomy: a phase acquired by a particle or field going around a closed loop, here around a torus.
- String theory duality: a conjectured exact equivalence between a gauge theory and a string theory.
- D1-brane: an extended object in string theory on which open strings can end; Euclidean means it lives in imaginary time, as used for tunneling calculations.
- Disc partition function and one-point function: quantities computed in string theory for open strings ending on a brane.
- Born-Infeld correction: a non-linear correction to the brane action from its own field strength.
- Non-critical string theory: a string theory not formulated in the usual critical dimension. · level: research-level

<details><summary>Original abstract</summary>

Recently, a bosonic string dual to chiral two-dimensional Yang-Mills at large $N_c$ and finite 't Hooft coupling has been put forward as a non-critical generalization of non-relativistic string theory. We propose that the flux-carrying Euclidean D1-branes that wrap the target torus in this string theory describe the instanton sectors of two-dimensional Yang-Mills. Using a target space regularization, the renormalized disc partition function reproduces the quadratic flux dependence of the instanton action with no Born-Infeld correction, while the disc one-point function exhibits the expected holonomy phase. These results provide evidence for a non-perturbative extension of the duality.

</details>

## Statistical physics

### [Diffusion in systems with quenched random rates: exponential-like tails and log-normal fluctuations](https://arxiv.org/abs/2612.16730)
*Lucianno Defaveri, Eli Barkai* · `cond-mat.stat-mech` · arXiv:2612.16730v1 · relevance 0.13

- **In one sentence**: Analytical study of diffusion with quenched (frozen-in) random hopping rates in thermal and athermal trap models, showing that the disorder-averaged propagator has universal large-distance tails, that sample-to-sample fluctuations are log-normal, and that backtracking paths produce slowly decaying corrections.
- **In plain words**: The paper studies how particles spread out through a messy, disordered medium where the ease of moving between locations is randomly fixed in place. Many experiments and simulations of such spreading show a bell-like shape with exponential tails, the kind of pattern once described by Laplace's first law of errors. The authors trace where this pattern comes from and find that the average spreading and the variation between different samples follow different statistical rules.
- **Why it matters**: Exponential-like spreading shows up across many disordered systems, so a common statistical explanation would be useful to people working on transport in such materials. The text does not state specific applications or validation against particular experiments, so its reach beyond the models studied is uncertain.
- **Background needed**: - Diffusion: random spreading of particles over time, measured by the propagator P(x,t), the probability of finding a particle at position x at time t.
- Quenched disorder: random properties (here, hopping rates) that are fixed in each sample and do not change over time.
- Trap models: particles hop between sites, and each site's depth or rate is random; thermal models tie rates to energies, athermal models set rates directly.
- Log-normal distribution: a quantity whose logarithm is normally distributed; its logarithm behaves like a bell curve.
- Disorder average vs. sample-to-sample fluctuation: averaging over all random environments versus how much a single environment deviates from that average.
- Anomalous diffusion: spreading that scales differently from the usual square-root-of-time law.
- Path expansion: summing contributions from all possible particle trajectories, including ones that step back. · level: research-level

<details><summary>Original abstract</summary>

Across experiments and simulations, particle spreading in a wide range of disordered systems often exhibits exponential statistics reminiscent of Laplace's first law of errors. We investigate the microscopic origin of this behavior for diffusion in systems with quenched random rates, using thermal and athermal trap models, and uncover two distinct forms of universality. The disorder-averaged propagator exhibits universal large-distance statistics governed by the hopping rates and their moments. At the same time, the sample-to-sample fluctuations become log-normal. For thermal models we find a direct relation between fluctuations of $\ln P(x,t)$ and those of the underlying energy landscape, linking fluctuations of the spreading packet to fluctuations of the disordered medium. Athermal models have no energies, and the logarithm of the rates plays the role of the energy. A path expansion further reveals that backtracking trajectories generate correlations between the spreading dynamics and the quenched environment, producing slowly decaying corrections that remain significant over broad spatial ranges. Together, these results connect the mean and fluctuations of the propagator to distinct statistical properties of the disordered landscape and show why Laplace-like statistics arise broadly, irrespective of whether the long-time dynamics is normal or anomalous and of whether the rates are of thermal origin.

</details>

### [Ising theory of topological transitions in planar dimer-loop models](https://arxiv.org/abs/2612.16539)
*Jay Pandey, Kedar Damle* · `cond-mat.stat-mech` · arXiv:2612.16539v1 · relevance 0.12

- **In one sentence**: An effective field theory built on local and dual Ising variables explains the critical behavior of transitions between two topologically distinct liquid phases in fully-packed dimer-loop models of frustrated S=1 magnets, in both nonbipartite and bipartite lattice cases.
- **In plain words**: This paper studies a type of phase change between two different "liquid" states of a magnetic material in two dimensions, where the magnetic spins are modeled as coverings of a lattice by dimers (pairs of neighbouring sites) joined into loops. The authors build a simplified theory using Ising variables, the standard two-state model of magnetism, and show that it matches the observed behaviour at these transitions. The text presents this as a complete description of the observed critical properties and of the two phases, though the summary here cannot confirm how thoroughly this was tested.
- **Why it matters**: It offers a concrete theoretical account of an unusual transition between topologically distinct phases, linking a known universal model (the 2D Ising transition) to a dimer-loop description. Its wider relevance beyond this class of magnets is not stated in the text, so I cannot say more.
- **Background needed**: - Ising model: a simple model of spins that point up or down; its 2D ferromagnetic transition is a well-studied universal case.
- Critical behavior: how correlations and fluctuations behave at a phase transition, often scale-free and shared across different systems.
- Dimer covering: placing dimers (pairs of adjacent lattice sites) so every site is used; "fully-packed loops" are the closed paths formed by overlaying them.
- Bipartite vs nonbipartite lattice: whether sites can be split into two sublattices such that every bond joins the two; this changes the allowed patterns.
- Height field: a coarse-grained surface description of the loop or dimer configurations, used to derive large-scale behavior.
- Frustration and spin S=1: competing interactions that prevent a simple ordered arrangement, with spins that can take three values. · level: research-level

<details><summary>Original abstract</summary>

We develop an effective theory for the Ising character of recently identified phase transitions between two topologically-distinct liquid phases in a class of two-dimensional frustrated spin $S=1$ magnets with competing anisotropies, whose low-temperature physics admits a description in terms of fully-packed dimer-loop models on planar lattices. The key ingredient of this theory is our identification of local Ising variables $\zeta$ and the corresponding dual Ising variables $\tau$, both of which admit a precise operational definition in terms of the original dimer-loop model and its observables. In nonbipartite dimer-loop models, we demonstrate that $\sigma(\vec{r})$, the local uniform magnetization density of $\zeta$, has critical behavior characteristic of the ferromagnetic Ising transition in two dimensions, while the test defect correlators of the dimer-loop model are correctly described by correlators of the dual Ising spin $\tau$. In the bipartite case, we argue that long-distance correlations of the Ising variables $\zeta$ have two components. One of these is controlled by the correlations of $\sigma(\vec{r})$, while the other is an oscillatory component with interesting critical behavior. We parametrize the strength of the corresponding oscillatory part of $\zeta$ by a coarse-grained field $\psi_{I}(\vec{r})$, and relate $\psi_{I}(\vec{r})$ to the height field $h(\vec{r})$ of the usual coarse-grained height theory for such fully-packed models. This provides a complete description of all observed critical properties, as well as properties of the two phases.

</details>

## Condensed matter

### [Quantum metrology with time-reversed interactions in Rydberg atom arrays](https://arxiv.org/abs/2612.16934)
*Qian Liang, Chenxi Huang, Mingsheng Tian et al.* · `cond-mat.quant-gas` · arXiv:2612.16934v1 · relevance 0.20

- **In one sentence**: Experimental demonstration that switching the sign of dipolar spin-exchange interactions in a Rydberg atom array can time-reverse many-body dynamics, and that doing so before readout improves metrological sensitivity by exposing signal information held in spin correlations.
- **In plain words**: This paper is about running a quantum system's evolution backward, so that its hidden correlations become measurable. The researchers used a programmable array of laser-controlled atoms, switching between two ways of encoding spin so that the atoms' mutual interactions effectively reverse. They report that this reversal before measurement gives access to extra signal information and better sensitivity to the quantity being measured, with less sensitivity to experimental flaws.
- **Why it matters**: Measuring a weak signal more precisely is the core goal of quantum sensing, and the text suggests reversing dynamics is one route to that. Whether the gain holds up outside these specific atom arrays and how large it is in practice is not clear from the summary alone.
- **Background needed**: - Spin: a quantum property of atoms that behaves like a tiny magnet, here used as a two-level bit.
- Entanglement: strong quantum links between many particles, a resource for sensing and computing.
- Rydberg atoms: atoms excited to very high energy levels, which interact strongly over relatively long distances.
- Dipolar interaction: an attraction or repulsion between the spins, similar to magnets influencing each other.
- Time reversal: undoing a dynamical evolution by reversing the sign of its interactions, so the system returns toward its start.
- Metrology: the science of making precise measurements; sensitivity means how small a change can be detected. · level: research-level

<details><summary>Original abstract</summary>

Many-body dynamics can generate quantum entanglement, yet the resulting complex correlations make this resource challenging to harness efficiently for quantum technologies. Here, we realize time reversal of many-body dynamics in programmable arrays of dipolar-interacting Rydberg atoms by coherently switching between two spin encodings with opposite exchange interactions. As a metrological application, we show that reversing the dynamics prior to measurement enables access to additional signal information encoded in spin correlations. By characterizing both the signal response and its fluctuations, we demonstrate enhanced metrological sensitivity with reduced susceptibility to experimental imperfections. Our work establishes reversible control of dipolar interactions as a tool for exploring quantum correlations and many-body dynamics in neutral atom arrays.

</details>

### [Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves](https://arxiv.org/abs/2612.16299)
*Naoki Itsui, Masafumi Udagawa, Takashi Oka* · `cond-mat.mes-hall` · arXiv:2612.16299v1 · relevance 0.16

- **In one sentence**: A theoretical proposal that noninteracting fermions on a honeycomb lattice, with hoppings modulated by a surface acoustic wave, form a topological space-time crystal with an anomalous Floquet phase and possible Majorana gap engineering in α-RuCl3.
- **In plain words**: This paper proposes a way to shake a honeycomb-shaped electron system, like graphene, using a sound wave traveling across a surface. The wave stretches the material periodically in space and time, which the authors analyze with a theory of "space-time crystals" to see how the electronic energy levels and edge behavior change. They report that depending on the wave's polarization and frequency, the energy gaps open or stay closed, and that a special phase can appear where edge currents flow through both kinds of gaps while the bulk has zero Chern number (a topological invariant).
- **Why it matters**: It suggests a way to control topological quantum phases with acoustic waves rather than static fields, and it proposes a link to Majorana gap opening in Kitaev spin liquid candidates such as α-RuCl3. Whether this is realizable in practice is not established by the text alone, since it is a theoretical proposal without experimental results described.
- **Background needed**: - Floquet theory: periodically driven systems have quasienergies (energies defined modulo the drive frequency), and gaps can appear at zero and at π.
- Space-time crystal: a drive that is periodic in both space and time in a combined way, e.g. a traveling wave, which breaks spatial and temporal translation separately.
- Dirac points: points where energy bands touch linearly, as in graphene.
- Chern number: an integer topological invariant; zero Chern number bands can still host edge modes in driven systems.
- Anomalous Floquet phase: a driven phase where edge modes exist even though bulk bands are topologically trivial.
- Van Vleck expansion: a high-frequency approximation giving an effective static Hamiltonian.
- Haldane model: honeycomb model with next-nearest-neighbor hopping that opens a topological gap.
- Kitaev spin liquid and Majorana fermions: exotic magnetic states and their emergent particles; α-RuCl3 is a candidate material. · level: research-level

<details><summary>Original abstract</summary>

Periodic driving is a powerful tool for controlling quantum matter and realizing phases without equilibrium counterparts. Most studies consider spatially uniform drives; a propagating wave instead breaks spatial and temporal translations separately while preserving a combined space-time translation, thereby realizing a space-time crystal. Here we study noninteracting fermions on the honeycomb lattice whose nearest-neighbor hoppings are modulated by the strain field of a surface acoustic wave (SAW), a setting motivated by graphene and Kitaev quantum spin liquids. Using the generalized Floquet--Bloch theory of space-time crystals, we compute the bulk and edge quasienergy spectra as functions of the SAW polarization, wave vector, amplitude, and frequency. Circularly polarized SAWs gap out the Dirac points, whereas linearly polarized SAWs leave them gapless. When the SAW frequency is comparable to the bandwidth, the system enters an anomalous Floquet phase, in which chiral edge modes traverse both the zero- and $\pi$-quasienergy gaps while all bulk Floquet bands have zero Chern number. A van Vleck expansion traces the gap to an effective Haldane-type next-nearest-neighbor hopping and relates its magnitude to the strain amplitude, wave vector, and frequency. Finally, we discuss applications to graphene and Kitaev quantum spin liquids and show that a SAW-induced Majorana gap in $\alpha$-RuCl$_3$ can be opened.

</details>

## Particle physics

### [Delayed soliton formation in fuzzy dark matter](https://arxiv.org/abs/2612.17281)
*Wei-Ming Qin, Chen Sun* · `hep-ph` · arXiv:2612.17281v1 · relevance 0.20

- **In one sentence**: Simulations and galaxy rotation-curve fits show that inter-species dynamical friction (speeds up soliton formation) and diffusion (delays it) compete in multicomponent ultralight dark matter, so constraints can differ from those for ultralight dark matter mixed with heavy cold dark matter.
- **In plain words**: This paper studies a proposed form of dark matter made of several very light particle types that behave like waves rather than tiny balls. Such waves can clump into a dense, smooth central blob called a soliton, and the paper asks how mixing several types changes when and how that clump forms. The authors report that two effects pull in opposite directions, and they checked both with computer simulations before using galaxy rotation-curve data to set limits.
- **Why it matters**: Whether dark matter is ultralight and wave-like could be tested through how galaxies spin, so the way mixtures change those limits matters for interpreting such tests. The text does not say how strong the effect is beyond "can differ substantially", and it is a single abstract, so the wider significance is uncertain.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies, detected only through gravity.
- Ultralight dark matter (ULDM): hypothetical particles so light that their quantum wave nature is visible on galactic scales.
- Soliton: a stable, smooth lump of wave-like matter that forms at the centre of a galaxy's halo.
- Multicomponent: the dark matter is a mixture of more than one particle type.
- Dynamical friction: a gravitational drag that makes heavier objects sink toward the centre and slow down over time.
- Diffusion: random jostling that spreads matter out and works against clumping.
- Rotation curve: how fast stars orbit at different distances from a galaxy's centre; used to test dark matter models.
- Heavy cold dark matter: conventional, massive, slow-moving dark matter. · level: research-level

<details><summary>Original abstract</summary>

We study how the wave nature of multicomponent ultralight dark matter (ULDM) affects gravitational observables through soliton formation. Inter-species dynamical friction and diffusion have competing effects: friction accelerates soliton formation, while diffusion delays it. We verify both effects with numerical simulations. Using galaxy rotation-curve data, we show that the resulting constraints on multicomponent ULDM can differ substantially from those for a mixture of ULDM and heavy cold dark matter.

</details>

### [Swallowed by the Sun: Neutrino Signals from Dark Matter Absorption](https://arxiv.org/abs/2612.15658)
*Sulagna Bhattacharya (Tata Inst., Mumbai), Anupam Ray (Queen's University et al.* · `hep-ph` · arXiv:2612.15658v1 · relevance 0.19

- **In one sentence**: Proposes that galactic dark matter particles absorbed by solar electrons (χ + e → ν + e) would yield a mono-energetic neutrino line from the Sun, and searches Super-Kamiokande and IceCube data for it, with cold neutron stars as a complementary future target.
- **In plain words**: Dark matter is an invisible substance thought to make up most of the matter in the galaxy, and it has never been directly detected. This paper proposes that dark matter passing through the Sun's interior could be swallowed by electrons there, releasing a neutrino (a nearly massless, hard-to-detect particle) with a single fixed energy. The authors looked for that sharp energy signal from the Sun in existing data from two neutrino detectors and found no statistically significant excess, which lets them set limits on how likely this absorption is.
- **Why it matters**: It offers a new way to look for dark matter that does not depend on the dark matter annihilating, and it targets light dark matter that conventional solar searches miss. The text is an abstract only, so the strength of the limits and the robustness of the assumptions cannot be judged from it; the claim about future neutron star observations is a projection rather than a result.
- **Background needed**: - Dark matter: hypothetical invisible matter that gives extra gravity to galaxies but has not been seen directly.
- Neutrinos: tiny, electrically neutral particles that pass through matter easily and are detected by huge underground or ice-based detectors.
- Solar capture-annihilation searches: the usual approach, where dark matter gets trapped in the Sun and annihilates, producing neutrinos. This needs dark matter heavier than about 4 GeV (a few times the mass of a proton) to stay bound.
- Absorption cross section: a measure of how likely a particle is to be captured in a collision; here it is the quantity being constrained.
- Mono-energetic line: a signal at one specific energy, which makes it stand out from background noise.
- Super-Kamiokande and IceCube: large neutrino observatories in Japan (water) and Antarctica (ice). · level: research-level

<details><summary>Original abstract</summary>

We introduce dark matter absorption on celestial bodies as a novel probe for dark matter detection. Dark matter particles from the Galactic halo, while transiting through the solar interior, can be absorbed by solar electrons via $\chi + e \to \nu + e$, producing a mono-energetic neutrino with energy set by the dark matter mass - a sharp spectral signature pointing directly at the Sun and detectable at terrestrial neutrino observatories. We search for this neutrino line with Super-Kamiokande and IceCube data and find no statistically significant excess from the solar direction, placing significant constraints on the dark matter absorption cross section across the MeV - GeV mass range. This absorption mechanism is notably distinct from the canonical solar capture-annihilation paradigm in two key respects: it produces a signal even for non-annihilating dark matter, and remains efficient well below the $\sim 4$ GeV evaporation threshold that renders conventional solar searches insensitive to sub-GeV candidates. We further demonstrate that future observations of cold neutron stars with next-generation telescopes provide strong and complementary sensitivity to this absorption mechanism, probing parameter space inaccessible to solar searches. Taken together, our results establish stellar absorption as a powerful new window to hunt for dark matter.

</details>

## Nuclear physics

### [Experimental Reevaluation of the 68.75 keV $\gamma$-Ray Energy in $^{73}$Ge and Recommended Nuclear Data Value](https://arxiv.org/abs/2612.16131)
*Ethan Todd, Valentin Fondement, Alexander Kavner et al.* · `nucl-ex` · arXiv:2612.16131v1 · relevance 0.11

- **In one sentence**: The paper remeasures the energy of the 68.75 keV gamma ray emitted by the 7/2+ to 9/2+ transition in germanium-73 using a CdZnTe detector, and recommends an updated nuclear data value.
- **In plain words**: Detectors made of germanium are used to look for rare particle interactions, but interpreting their signals depends on a decades-old measured energy for one gamma ray from germanium-73. The authors re-measured that gamma-ray energy with a modern detector made of cadmium zinc telluride, to avoid possible systematic errors in older measurements. They report a measured value of 68.7523 ± 0.0144 keV and recommend 68.7544 ± 0.0037 keV for future reference data.
- **Why it matters**: Recent germanium results at very low recoil energies suggested unexpectedly high ionization signals, and those results rely on this number, so a more precise value matters for neutrino and dark matter experiments. The text says the result suggests the high sensitivity may be genuine, but it does not establish that conclusion on its own.
- **Background needed**: - Nuclear recoil: a germanium nucleus knocked backward by a particle collision; the energy deposited is very small (here about 255 eV).
- Ionization yield: the fraction of a recoil's energy that appears as detectable electrical charge in the detector.
- Gamma ray: a high-energy photon emitted when an atomic nucleus drops from an excited state to a lower one; its energy is a fixed property of the transition.
- Germanium-73 transition 7/2+ to 9/2+: a specific energy-level drop in the germanium-73 nucleus, emitting the 68.75 keV gamma ray.
- CdZnTe detector: a semiconductor radiation detector, used here as an independent modern instrument.
- Nuclear data evaluation: the compiled, recommended reference values for nuclear properties used across physics.
- Coherent elastic neutrino-nucleus scattering and WIMP dark matter direct detection: the rare-interaction searches that depend on detector response at low energy. · level: research-level

<details><summary>Original abstract</summary>

Understanding the response of radiation detectors to nuclear recoils is crucial for coherent elastic neutrino-nucleus scattering measurements and dark matter direct detection experiments. Recent measurements of the response of high-purity germanium to 255 eV$_\mathrm{nr}$ nuclear recoils suggest a substantially higher-than-expected ionization yield in this low-energy regime. However, these results are directly dependent on a decades-old nuclear data value for the $\gamma$ ray corresponding to the $^{73}$Ge $7/2^+ \rightarrow 9/2^+$ transition. We remeasure the $\sim$68.75 keV $\gamma$ ray with a modern CdZnTe detector to avoid systematic effects that may have affected past reported measurements. We find a value of $68.7523 \pm 0.0144$ keV and ultimately recommend a value of $68.7544 \pm 0.0037$ keV for future nuclear data evaluations. The result suggests that the higher-than-expected sensitivity of germanium to low-energy recoils may be genuine and motivates future systematic studies of detector sensitivity to neutrinos and WIMP dark matter.

</details>

### [Sampling correlated nucleons in $^{16}$O with flow matching generative model](https://arxiv.org/abs/2612.16201)
*Jia-Nan Lu, Yu-Jing Huang, Long-Gang Pang et al.* · `nucl-th` · arXiv:2612.16201v1 · relevance 0.10

- **In one sentence**: The paper benchmarks normalizing flows, diffusion models, and Transformer-based flow matching for generating realistic correlated nucleon positions in oxygen-16, using a Monte Carlo sampler built from ab initio (VMC) configurations as training data.
- **In plain words**: Heavy-ion collisions produce fireballs whose shape depends on where the protons and neutrons sat inside each nucleus, and those positions are tangled together by strong short-range interactions. This paper asks whether modern machine-learning generators can produce realistic sets of nucleon positions for the oxygen-16 nucleus. The authors find that standard generators struggle to reproduce close-range pairings between nucleons, while a Transformer-based flow-matching model captures them well and samples about 32 times faster.
- **Why it matters**: Faster, more faithful sampling of nuclear shapes could make Monte Carlo simulations of collision geometry and the Bayesian analyses built on them cheaper to run. The text does not show how much this changes final physics results, so the practical payoff remains to be tested.
- **Background needed**: - Atomic nuclei are made of protons and neutrons (nucleons) that are strongly correlated: their positions depend on one another, especially at short distances.
- Ab initio / VMC (variational Monte Carlo) calculations compute nuclear structure from the basic interactions; they supply the reference configurations here.
- Monte Carlo sampling means drawing many random configurations to estimate averages; generative models (normalizing flows, diffusion models, flow matching) learn to produce such samples quickly.
- Transformers use an attention mechanism that lets every particle "look at" every other particle, which suits pairwise and three-body correlations.
- Two- and three-body correlations describe how pairs and triples of nucleons are arranged relative to each other.
- Heavy-ion collision geometry and Bayesian analysis are the downstream uses that motivate the work. · level: research-level

<details><summary>Original abstract</summary>

Correlated nucleon configurations are needed to describe the fluctuating geometry of nuclear collisions. Generative models have demonstrated potential in accelerating Monte Carlo sampling for physical simulations, yet their capability to handle strongly correlated point cloud data, such as atomic nuclei structures, remains unclear, which directly affects their reliability in nuclear physics simulations. Taking the oxygen-16 nucleus as an example, this paper systematically evaluates the performance of generative models-including normalizing flows, diffusion models, and flow matching(FM)-in learning nuclear structures. To construct suitable training data, we developed a Monte Carlo sampler that extracts and reproduces the two- and three-body correlation structures of VMC-based ab initio configurations. By analyzing the single-nucleon distributions, two-nucleon relative-distance densities, and three-nucleon midpoint densities, we find that conventional models face difficulties in precisely reproducing short-range correlations among nucleons. In contrast, Transformer-based flow-matching models are able to effectively capture the underlying patterns of nucleon correlations. The study indicates that the choice of neural network architecture is crucial: the attention mechanism in Transformers provides a key pathway for modeling two-body and three-body correlations. Using the optimized generative model, we achieved a sampling speed improvement of approximately 32 times for nucleon positions. This offers a more efficient solution for Monte Carlo simulations of high-energy nuclear collisions and holds promise for advancing subsequent Bayesian analysis and refined quantitative estimation.

</details>

## Quantum information and computing

### [Optimizing Quantum Error Correction Codes for Biased Noise with Spatial Non-Uniformity and Correlations](https://arxiv.org/abs/2612.16200)
*Remmy Zen, Giacomo Pantaleoni, Omprakash Chandra et al.* · `quant-ph` · arXiv:2612.16200v1 · relevance 0.14

- **In one sentence**: The paper presents a framework that tailors quantum error-correcting codes (surface, color, and bivariate bicycle codes) to biased, spatially non-uniform, and correlated noise, using patch Clifford deformation, global Clifford deformation, and direct code search, in both code-capacity and circuit-level settings.
- **In plain words**: Quantum computers store information in fragile physical bits that make errors, and error-correcting codes are the recipes used to protect that information. Usually these codes are designed assuming errors are random and even across the chip, but real hardware tends to produce one type of error more often and unevenly. This paper adjusts the codes to match the errors measured on a specific device, and reports that a cheap, small-scale adjustment already gives a large improvement.
- **Why it matters**: Quantum error correction is a major bottleneck for useful quantum computers, so ways to improve codes without new hardware are of practical interest. The text reports a 30 to 90 times improvement in logical performance for the largest codes under strong bias, but these are the authors' results on the codes and noise models they chose, and their transfer to real experiments is not shown in the text.
- **Background needed**: - Qubits: quantum bits, the basic units of a quantum computer, which are easily disturbed by noise.
- Quantum error correction (QEC): spreading one logical bit of information across many physical qubits so errors can be detected and fixed.
- Code capacity vs. circuit-level noise: code capacity assumes idealized errors on data qubits only; circuit-level noise includes errors from the gates and measurements used to run the code, which is closer to real hardware.
- Pauli errors: the basic error types (bit flip X, phase flip Z, and their combination Y). Biased noise means one type dominates.
- Clifford deformation: modifying a code's structure with a class of quantum operations that preserve its basic properties, so it can be tuned to the noise.
- Surface, color, and bivariate bicycle codes: specific families of QEC codes.
- Logical performance: how often the protected information is still correct after running the code. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction (QEC) codes are often designed and evaluated using independent and identically distributed noise. In physical devices, however, the noise is often biased toward one Pauli error, varies across the device, and can be correlated between qubits. We introduce a framework that tailors QEC codes to such noise in both the code-capacity and circuit-level settings. It combines three approaches of increasing cost: patch Clifford deformation, which optimizes a small repeating unit of qubits; global Clifford deformation; and direct code search. We test our framework on the surface, color, and bivariate bicycle codes. First, we find that the optimization needs an accurate model of the target noise. Deformations optimized in the code-capacity setting transfer poorly to the circuit-level setting, the code size matters, and the bias strength need not be known exactly but should not be underestimated. Second, the more costly approaches can give larger gains, but the cheapest one still gives a large gain. Direct code search often finds the best small codes, while patch deformation comes close to global deformation with a search space that does not grow with the code size. The patch improves the logical performance of the largest codes we study by 30-90$\times$ under strong bias. These results suggest that tailoring codes to a characterized device, at least with a patch, is a low-cost way to improve QEC experiments.

</details>

### [A simple route to Heisenberg-limited sensing beyond weak static signals](https://arxiv.org/abs/2612.16230)
*Anjun Chu, Martin Koppenh\"{o}fer, Aashish A. Clerk* · `quant-ph` · arXiv:2612.16230v1 · relevance 0.14

- **In one sentence**: A proposal for continuous quantum sensing in which cavity-based dissipative spin squeezing and signal acquisition happen simultaneously, with information read out by homodyne monitoring of emitted light, targeting quasi-static parameters and broadband weak waveforms.
- **In plain words**: The paper asks how to use quantum-enhanced measurement not only for very small, unchanging signals but also for signals that span a wide range of strengths or that change over time. Instead of first preparing a special quantum state and then measuring a signal, the authors propose doing both at once: the signal is picked up while the spins are continuously being squeezed by losses from a cavity, and the emitted light is watched continuously. The text reports theoretical results for this scheme, not experiments.
- **Why it matters**: Spin squeezing is a known way to beat standard measurement limits, and this work suggests it can also be used for wider dynamic ranges and time-varying signals, which are harder cases. Its significance depends on whether the claimed sensitivity holds up under realistic noise, which the text alone does not establish.
- **Background needed**: - Spin squeezing: arranging many atomic spins so that uncertainty in one measured quantity is reduced below the usual standard limit, at the cost of more uncertainty elsewhere.
- Heisenberg limit: the best precision allowed by quantum mechanics, which improves in proportion to the number of particles or time, faster than the usual square-root scaling.
- Dissipative squeezing: using controlled loss (photons leaking from a cavity) to drive the spins into a squeezed state, rather than using coherent pulses.
- Homodyne measurement: mixing emitted light with a reference beam to continuously read out one property of the light, and thus of the spins.
- Steady state: the long-run stable state a system settles into under constant conditions.
- The "pi-corrected" Heisenberg limit is a specific constant-factor refinement of the ideal bound; the text does not define it further. · level: research-level

<details><summary>Original abstract</summary>

Spin squeezing is a powerful resource for quantum-enhanced metrology, but its high sensitivity to small, static signals is usually viewed as incompatible with more general sensing tasks involving a large dynamic range, or truly broadband, time-dependent signals. Here we propose a continuous sensing protocol that extends cavity-based dissipative spin squeezing to address these more challenging regimes. Rather than the usual approach of separating squeezed-state preparation from signal interrogation, we combine these steps: signal acquisition and dissipative squeezing occur simultaneously. Information is extracted through continuous monitoring of the emitted light via a simple homodyne measurement. For quasi-static signals, our scheme produces a family of parameter-dependent spin-squeezed steady states, enabling quantum-enhanced estimation over an extended dynamic range with sensitivity near the $\pi$-corrected Heisenberg limit. For weak time-dependent signals, the same sensing framework provides broadband quantum-enhanced sensitivity for waveform estimation with Heisenberg scaling. Our results establish dissipative spin squeezing as a dynamical sensing resource rather than solely a state-preparation tool, providing a unified approach to continuous quantum sensing beyond local estimation of static parameters.

</details>

## Optics and atomic physics

### [Tunable Optical Forces in Anisotropic ENZ Pore Metamaterials](https://arxiv.org/abs/2612.15744)
*Atefeh Habibpourmoghadam, Bharan Jac Benny, Thomas Herzog et al.* · `physics.optics` · arXiv:2612.15744v1 · relevance 0.13

- **In one sentence**: A theoretical study (Maxwell stress tensor calculations) of how porous indium-tin-oxide metamaterials, operating near and away from their epsilon-near-zero regime, with and without a tungsten underlayer, can tune optical forces that trap or repel dielectric nanoparticles.
- **In plain words**: Light can push or pull tiny particles, and this paper looks at a porous material made of a transparent conducting oxide (ITO) that can be used to control those pushes and pulls at the nanoscale. The authors report that the pores support light patterns that change how strongly and in which direction particles are pushed, and that the angle, colour and polarization of the light can shift where particles are held. Adding a tungsten layer underneath changes the trade-off between confining light and losing it as heat, which affects how firmly particles are held.
- **Why it matters**: Light-driven sorting and trapping of nanoparticles and molecules matters for nanoscale manufacturing, sensing and biology, and a tunable, structured surface offers a new way to control it. The text is a computational design study, so its practical value depends on experimental confirmation, which is not described here.
- **Background needed**: - Optical force: light carries momentum, so it can exert small pushes or pulls on particles.
- Metamaterial: an engineered material whose structure, not just its chemistry, gives it unusual optical properties.
- Epsilon-near-zero (ENZ): a condition where a material's response to light's electric field is almost zero, which strongly concentrates light at the surface.
- ITO (indium tin oxide): a transparent conductor that can behave as an ENZ material in the near-infrared.
- Plasmon: a collective oscillation of electrons at a metal-like surface, used to squeeze light into small spaces.
- Trap stiffness: how strongly a trap holds a particle in place.
- Maxwell stress tensor: a standard calculation for finding the total force from electromagnetic fields on an object. · level: research-level

<details><summary>Original abstract</summary>

Porous epsilon near zero (ENZ) metamaterials can act as light-driven sieves by trapping or repelling nanoparticles and selective molecules at the nanoscale range. Here, we present novel platforms to actively control optical forces acting on dielectric nanoparticles founded on ITO pore-based metamaterials operating in and out of their ENZ regime. In contrast to flat ENZ substrates, where optical levitation is primarily governed by optical field confinement between a nanoparticle and substrate, the porous nanostructures support formation of plasmon-modulated cavity modes as a function of incident beam properties. These modes strongly modify the optical force landscape inside and above the pores and enable tunable transitions between attractive and repulsive force regimes, while illumination wavelength, polarization, and incidence angle tune the location and stability of optical traps. Using Maxwell stress tensor calculations, we analyze the influence of the structural composition and anisotropy of the introduced metamaterial on the electrodynamic behaviour of dielectric nanoparticles. Introducing a tungsten underlayer in the substrate further modifies the balance between field confinement and optical loss, leading to modulation of trap stiffness, stability, and spectral conditions for effective force switching and tuning in the near-IR. These results establish a new design principle for optically controlled metamaterials capable of effectively reshaping the force landscape both inside and above pore structures.

</details>

### [Low-noise erbium-doped NALM fiber laser with dispersion wedges for precision applications](https://arxiv.org/abs/2612.16615)
*N. A. Koliada (Institute of Laser Physics SB RAS, Novosibirsk, Russia et al.* · `physics.optics` · arXiv:2612.16615v1 · relevance 0.12

- **In one sentence**: A figure-9 erbium-doped fiber laser mode-locked by a nonlinear amplifying loop mirror is studied across three net cavity dispersion settings, with intracavity dispersion wedges used to tune pulse duration and spectral width.
- **In plain words**: This paper describes a compact fiber laser that emits a steady train of very short light pulses, one of the tools used for precise timing and measurement. The authors changed how the light's speed varies with color inside the laser cavity and measured how the output behaved. At near-zero dispersion they report a beat-note signal-to-noise ratio of about 90 dB, which the text describes as indicating very low intrinsic noise.
- **Why it matters**: A quieter, tunable pulse source could matter for precision metrology and microwave photonics, but the text only lists these as possible uses and does not test them. The claimed "record" values are the authors' own comparisons and are not independently checked here.
- **Background needed**: - Mode-locked laser: a laser that locks its many internal light modes together so it emits a regular train of very short pulses.
- Erbium-doped fiber: a glass optical fiber doped with erbium ions that amplifies light near 1550 nm, a standard telecom wavelength.
- Nonlinear amplifying loop mirror (NALM): a fiber loop whose intensity-dependent behavior acts as a switch that favors short pulses.
- Net cavity dispersion (NCD): the total amount by which the laser's round-trip path spreads light of different colors in time; units ps^2 describe this spreading.
- Normal dispersion: the regime where longer-wavelength light travels slower in the fiber, here the operating regime studied.
- Dispersion wedges: optical elements that add a controllable amount of color-dependent delay, used here to adjust the net dispersion.
- Beat-note SNR: the ratio of the signal peak to background noise in the radio-frequency spectrum of the pulse train; higher means cleaner timing.
- Repetition rate: how many pulses per second the laser emits (here above 50 MHz). · level: research-level

<details><summary>Original abstract</summary>

In this work, we propose and experimentally investigate a low-noise figure-9 erbium-doped fiber laser mode-locked via a nonlinear amplifying loop mirror (NALM). We studied the effect of the net cavity dispersion (NCD) on the laser output characteristics. Cavity configurations with NCD values near zero, 0.18 ps^2, and 1.9 ps^2 were realized. At near-zero NCD, a record intermode beat-note signal-to-noise ratio (SNR) of approximately 90 dB was achieved at a 10 kHz resolution bandwidth (RBW), indicating an extremely low level of intrinsic laser noise. To the best of our knowledge, this is the first study of an erbium-doped NALM fiber laser operating at a pulse repetition rate exceeding 50 MHz with a normal NCD greater than 0.18 ps^2, as well as the first demonstration of such a laser with a record-high normal NCD of 1.9 ps^2. In all cases, stable self-starting mode-locking was observed upon increasing the pump laser diode power. Furthermore, intracavity dispersion wedges (DW) were applied for the first time to control the NCD in such lasers, compressing the pulse duration from 200 fs to 110 fs and broadening the optical spectrum from 25 nm to 40 nm while maintaining the pulse repetition rate and average output power. Thus, the laser parameters can be flexibly tailored to specific applications without compromising self-starting mode-locking or output quality. Owing to these capabilities, the developed laser can advance precision optical metrology, microwave photonics, high-resolution spectroscopy, optical remote sensing, and precision navigation and communication systems.

</details>

## Fluids and plasma

### [Influence of polymers on coherent vortices in 2d turbulence](https://arxiv.org/abs/2612.16643)
*G. A. Costanzo, I. V. Kolokolov, V. V. Lebedev* · `physics.flu-dyn` · arXiv:2612.16643v1 · relevance 0.11

- **In one sentence**: A theoretical study of how dilute long-chain polymers add extra damping to a coherent vortex produced by the inverse energy cascade in 2D turbulence, using the first-order polymer stress contribution below the coil-stretch transition.
- **In plain words**: This paper looks at what happens when long polymer molecules are dissolved in a thin layer of swirling fluid that forms one large, organized whirlpool. The authors calculate, using pen-and-paper analysis rather than experiments, how the polymers push back on the whirlpool. They find that this drag is strongest near the center, which weakens the spin there.
- **Why it matters**: Polymers are known to change turbulence, and this work offers a specific mechanism for how they can flatten the core of a large vortex. The text does not say how it compares with experiments, so its practical reach is uncertain.
- **Background needed**: - 2D turbulence: chaotic flow confined to a plane, where energy tends to move toward large scales (the "inverse cascade").
- Coherent vortex: a large, long-lived, organized whirlpool that forms out of that chaotic flow.
- Polymers in flow: long chain molecules added in small amounts that stretch and store energy, altering the flow.
- Polymer stress tensor: the mathematical quantity describing the extra internal stress the stretched polymers exert on the fluid.
- Coil-stretch transition: the threshold at which a coiled polymer suddenly stretches out under flow; this paper works below it.
- Damping: loss of motion energy; bottom friction and viscosity are two ways the vortex loses energy. · level: research-level

<details><summary>Original abstract</summary>

We investigate theoretically the influence of polymers on the profile of a coherent vortex generated by the inverse cascade in two-dimensional turbulence. Using analytical calculations, we determine the first contribution to the polymer stress tensor below the coil-stretch transition within the coherent vortex. This contribution leads to an additional damping of the coherent vortex. We demonstrate that for two different cases of domination, either bottom friction or viscosity, the damping grows towards the center of the vortex, suppressing the coherent velocity in the central part of the vortex.

</details>

### [Benchmarking of Quantum Linear System Algorithms for Computational Fluid Dynamics in Aerospace Engineering](https://arxiv.org/abs/2612.16714)
*Mohammad Alhawwary, Andrew Gallo, Ishan Gore et al.* · `quant-ph` · arXiv:2612.16714v1 · relevance 0.11

- **In one sentence**: This paper benchmarks two quantum linear system algorithms, HHL and the optimized LuGo variant, inside a hybrid quantum-classical Newton solver for the implicit Euler equations applied to 1D supersonic nozzle flow, on ideal statevector and finite-shot simulators.
- **In plain words**: Engineers simulate airflow by repeatedly solving very large systems of equations, which is slow for turbulent flows. This paper asks whether quantum computers could speed up one key step of that work, and tests two quantum methods on a simple one-dimensional supersonic nozzle flow, using simulators rather than real quantum hardware.
- **Why it matters**: Quantum methods for fluid simulation are often promised large speed-ups, so a careful, reproducible benchmark on a concrete aerospace-style case helps show what is realistic. The text reports that the faster variant's circuits are still too deep for current hardware, so the near-term practical value is limited.
- **Background needed**: - CFD (computational fluid dynamics): computer simulation of how fluids such as air flow.
- Euler equations: a standard simplified set of equations for compressible, inviscid (frictionless) flow, with shocks allowed.
- Implicit discretization and Newton loop: the equations are turned into a large linear system that is solved repeatedly until the answer converges.
- Linear system solver: a method for finding x in Ax = b; classical solvers scale polynomially with system size.
- Quantum linear system algorithms (QLSAs): quantum methods for this task, with a projected but conditional exponential speed-up.
- HHL: the original (Harrow–Hassidim–Lloyd) quantum linear solver, which relies on quantum phase estimation (QPE).
- Condition number: a measure of how sensitive a system is to errors; larger values make it harder to solve accurately.
- CFL number: a stability parameter tied to the time-step size in the simulation.
- Shots: repeated quantum measurements; more shots give more precise estimates.
- NISQ: noisy intermediate-scale quantum, the current era of small, error-prone quantum computers. · level: research-level

<details><summary>Original abstract</summary>

Quantum computing for computational fluid dynamics (CFD) has become an active research topic due to its potential to accelerate CFD simulations, especially of high-Reynolds-number (Re) turbulent flows that remain intractable classically. In particular, quantum linear system algorithms (QLSAs) have been projected to offer an exponential speed-up in comparison to linear or polynomial scaling for classical solvers. In this work, we benchmark QLSAs within a hybrid quantum classical CFD workflow in which the linear system arising from the implicit discretization of the Euler equations is solved at every iteration of a nonlinear (Newton) loop, with the goal of establishing a credible and reproducible benchmark of industrial utility. Two algorithms are considered: the canonical Harrow Hassidim Lloyd (HHL) algorithm and LuGo, an optimized quantum phase estimation (QPE) implementation that reduces the cost of constructing the QPE block of HHL. The benchmark is the supersonic flow in a 1D divergent nozzle, solved on ideal statevector and finite-shot simulators. HHL reproduces the classical solution, but about 100k shots are needed to reach 2% relative error, and the matrix condition number, which grows with the CFL number, governs circuit cost, accuracy, and trial-to-trial variability. LuGo delivers 28-56x end-to-end speed-ups over baseline HHL with no loss of accuracy or fidelity, and a structured rewrite of its QPE circuit reduces the depth by about another order of magnitude, yet the resulting circuits remain too deep for current quantum hardware. We also discuss how the evolving quantum software stack affects benchmark reproducibility and identify key improvements required before QLSAs can accelerate industrial CFD in the noisy intermediate-scale quantum (NISQ) era.

</details>

## Biological physics

### [Active thermofluidic transport driven by living microswimmers](https://arxiv.org/abs/2612.17251)
*Nilanjan Mondal, Soumitree Mishra, Anupam Sengupta* · `physics.bio-ph` · arXiv:2612.17251v1 · relevance 0.10

- **In one sentence**: A numerical study using a finite volume model with a first-moment closure of the Fokker-Planck equation shows that collective swimming of microorganisms (bioconvection) can enhance heat transfer in thermally driven flows, by up to 31% spatially averaged and up to 60% locally in upwelling regions.
- **In plain words**: Some microorganisms swim together in a way that stirs the fluid around them, a effect called bioconvection. This paper uses computer simulations, built on experimental data, to ask whether that stirring can help move heat through a liquid. The authors report that, across the conditions they tested, the swimming microbes increased heat transfer, by as much as 31% on average and 60% in rising-flow regions.
- **Why it matters**: Engineers look for passive or low-energy ways to manage heat and mix fluids, so a biological source of flow is a possible new idea. The work is simulation-based, though, so its relevance to real devices or sustainability applications is still speculative and would need experimental testing.
- **Background needed**: - Bioconvection: swimming microorganisms gather or align and their collective motion drives fluid currents, which can look like convection cells.
- Thermal convection: warm fluid rises and cool fluid sinks, carrying heat with it. The Rayleigh number measures how strongly buoyancy drives this flow compared with friction.
- Nusselt number: a ratio comparing total heat transfer with what conduction alone would give; higher means more effective transfer.
- Fokker-Planck equation: a statistical equation describing how the orientations of many swimmers spread and drift; a first-moment closure simplifies it by tracking only average orientation.
- Finite volume model: a standard numerical method that divides a fluid region into small cells and solves flow and heat equations on them. · level: research-level

<details><summary>Original abstract</summary>

Self-propelled particles are increasingly being explored for mixing and thermal management, yet the potential of living microswimmers to enhance heat transfer through collective motion remains largely unexplored. Bioconvection, a phenomenon in which swimming microorganisms collectively generate fluid flows, offers an interesting route to explore active thermal transport. Here, using numerical modelling based on experimental data, we investigate how bioconvection develops and influences heat transfer under different thermal conditions. We develop a finite volume model that accounts for microbial reorientation dynamics through a first-moment closure of the Fokker-Planck equation. We identify the swimming conditions that favour stable bioconvective flows and investigate how their interaction with thermally driven flows influences fluid mixing and temperature redistribution across different temperature gradients and confinement. Over a range of thermal and bioconvective Rayleigh numbers, bioconvection enhances spatially averaged heat transfer by up to 31%, while local Nusselt numbers increase by up to 60% within upwelling regions compared with bioconvection-free systems. Our findings reveal how collective microbial swimming can enhance thermal transport, demonstrating a promising avenue in exploring living microswimmers as active thermofluidic agents for sustainable thermal management applications.

</details>

### [Massively Parallel Simulation of Peptide Interactions](https://arxiv.org/abs/2612.17267)
*Charlie B. Tan, Sebastian Pujalte Ojeda, Alex Abrudan et al.* · `q-bio.BM` · arXiv:2612.17267v1 · relevance 0.04

- **In one sentence**: The paper presents Replix, a GPU-based replica exchange molecular dynamics code that runs many distinct peptide systems concurrently, and ReplixDB, a dataset of about 278,000 all-atom implicit-solvent simulations of peptide chains and dimers, with a two-force-field comparison on a subset.
- **In plain words**: Researchers wanted a large library of computer simulations showing how short protein-like chains (peptides) fold and stick to one another, depending on their amino acid sequence. Existing simulations were expensive, so they built a faster simulation tool that runs many different molecules at once on graphics cards. Using it, they produced a dataset of roughly 278,000 simulations covering single chains of 1 to 20 residues and pairs of chains, and they report that the cost was estimated to be about 93% lower than an equivalent setup in OpenMM.
- **Why it matters**: A large, openly available set of peptide simulations could serve as training and testing material for machine-learning models that predict shape and binding from sequence alone. The text reports that the two force fields used on about 19% of systems gave substantially different predicted compaction and association, which suggests the simulation results depend on modeling choices; the text does not establish how well the predictions match experiment.
- **Background needed**: - Peptides: short chains of amino acids, the building blocks of proteins; here 1 to 20 residues long.
- Molecular dynamics: computer simulation of how atoms move over time according to physics-based force rules.
- Force field: the set of mathematical rules and parameters that define how atoms attract and repel each other.
- All-atom: every atom is modeled explicitly, rather than grouping atoms into coarse beads.
- Implicit solvent: water is approximated as a continuous background instead of simulating individual water molecules, which is cheaper.
- Replica exchange: many copies of a system run at different temperatures and swap states, helping sample possible shapes more thoroughly.
- GPU: graphics processing unit, hardware that performs many calculations in parallel and is used here to speed up simulation.
- Dimer: two chains simulated together to study whether they associate.
- Point mutant: a version of a sequence with a single amino acid changed. · level: research-level

<details><summary>Original abstract</summary>

Large-scale simulation datasets offer insight into the relationship between peptide sequence, conformation, and interaction. However, computational cost has largely limited existing all-atom peptide datasets to short, isolated chains. Here we introduce Replix, an implementation of replica exchange molecular dynamics that enables concurrent simulation of many distinct molecular systems on graphics processing units. Using Replix, we generate ReplixDB, a dataset of 277,886 all-atom implicit-solvent simulations of 233,179 systems, including 127,340 dimers, at an estimated 93% lower cost than equivalent simulations with OpenMM / OpenMMTools. Chains range from 1 to 20 residues in length, with dimers covering all length pairings. The dataset spans naturally occurring sequences and sparsely populated regions of sequence space, and includes 28,344 point mutants. To probe sensitivity to the choice of force field, we simulate 19% of the systems with two force fields, finding substantial differences in predicted chain compaction and intermolecular association. Replix and ReplixDB are openly available and provide a basis for developing physics-based and machine-learning methods to predict peptide conformations and interactions from sequence.

</details>

## Climate, atmosphere and Earth

### [Ensemble Mean vs. Multiple Climates in Earth System Models: A Proof of Concept Based on the El Ni\~no-Southern Oscillation](https://arxiv.org/abs/2612.16966)
*Dmitry Mukhin, Semyon Safonov* · `physics.ao-ph` · arXiv:2612.16966v1 · relevance 0.14

- **In one sentence**: A proof-of-concept study that replaces the multi-model mean of Earth System Model ensembles with a network-clustering approach that groups ENSO simulations into distinct "multiple climates" based on a variance-weighted geometric similarity between their dominant dynamical modes.
- **In plain words**: Climate models are run many times, and their results are usually averaged together to predict future El Niño and La Niña behavior. This paper argues that averaging can blur together simulations that actually behave in quite different ways. The authors group the simulations into clusters based on how their dominant patterns of variability look, and report that the clusters differ in their oscillation periods (about 3.5 years versus 5 years) and in skewness.
- **Why it matters**: Future ENSO projections matter for rainfall, droughts and floods across many regions, so how models are combined changes what they predict. The idea that model runs fall into distinct regimes rather than a single average is interesting, but the text presents only a proof of concept on one phenomenon, so its broader value for projections is not yet shown.
- **Background needed**: - Earth System Models (ESMs): computer simulations of the climate, ocean, and land, often run by several research groups.
- Ensemble: a set of simulations of the same system, run with different starting conditions or models.
- Multi-model mean: the average over models, commonly used to project future climate.
- ENSO (El Niño–Southern Oscillation): a recurring warming and cooling of the tropical Pacific that shifts weather worldwide, with a cycle of a few years.
- Power spectrum: a chart showing how strongly a signal repeats at each time period, used to find dominant cycles.
- Skewness: a measure of whether a distribution leans toward extreme warm or cool values.
- Network modularity: a score for how well a network splits into tightly linked groups; maximizing it (Newman's method) finds clusters.
- Reanalysis: a dataset that blends historical observations with a model to reconstruct past climate. · level: research-level

<details><summary>Original abstract</summary>

Traditional analysis of Earth System Model (ESM) ensembles relies on a linear decomposition of dynamics into forced and internal components, often using the multi-model mean to project future climate changes. However, this approach overlooks the fundamentally nonlinear nature of the climate system and the hypothesis that models can generate heterogeneous metastable regimes (``multiple climates''). Focusing solely on the ensemble mean obscures the underlying physics and underestimates the amplitude of observed climate changes. In this paper, we propose a nonlinear paradigm for ESM ensemble analysis. We introduce a variance-weighted geometric similarity measure between individual climate realizations, based on intersecting phase subspaces of dominant dynamical modes. Using this metric alongside Newman's spectral modularity maximization, we represent the multi-model ensemble as a network graph and partition it into clusters corresponding to distinct climates. As a proof of concept, we apply this method to the El Ni\~no-Southern Oscillation (ENSO) using MMLEA2 experiments. We demonstrate that the identified clusters transcend individual model boundaries and exhibit unique dynamical properties, revealing significant differences in power spectra (e.g., shifts in dominant periodicities from $\sim$3.5 to 5 years) and statistical skewness. Classifying historical reanalysis observations by evaluating their specific contribution to network modularity allows us to match the real world with a specific generated climate without disrupting the network topology. This approach avoids the physical distortions inherent to linear averaging and may significantly reduce the uncertainty of future ENSO projections.

</details>

### [Spatial Bayesian Quantile Regression for Post-Processing Decadal Climate Forecasts of Extremes](https://arxiv.org/abs/2612.16631)
*Philipp Ertz, Petra Friederichs* · `physics.ao-ph` · arXiv:2612.16631v1 · relevance 0.14

- **In one sentence**: A spatially adaptive Bayesian hierarchical quantile regression model that post-processes decadal climate hindcasts of daily maximum temperature, pooling coefficients across grid cells as 2D Gaussian random fields to calibrate extremes up to the 99th percentile.
- **In plain words**: Climate models that forecast conditions several years ahead tend to drift toward their own average climate, so their predictions carry systematic errors. This paper describes a statistical correction method, applied to daily maximum temperature forecasts from the German Weather Service, that adjusts the whole range of outcomes, including the rare hot extremes. The authors report that the approach, which shares information between neighbouring locations, significantly improves forecast reliability up to the 99th percentile.
- **Why it matters**: Decision-makers in farming and forestry have asked for reliable forecasts of extreme events, and the text suggests that correcting only the average drift is not enough for tails. The spatial sharing idea may be useful to other post-processing problems where extreme events are rare at individual sites, though the text does not show how it compares with other methods beyond independent per-cell calibration.
- **Background needed**: - Decadal climate prediction: forecasts of the climate averaged over about a decade ahead, initialised from observed conditions.
- Model drift: the tendency of a forecast model to slide toward its own typical climate, creating bias.
- Post-processing / calibration: statistically correcting raw model output using past forecasts and observations.
- Hindcasts: retrospective forecasts made for past periods, used to learn the correction.
- Quantile regression: modelling specific percentiles (e.g. the 99th, the hottest 1% of days) rather than only the average.
- Hierarchical Bayesian model: a model where parameters are themselves linked by a shared probability structure, so information is pooled while estimates stay stable.
- Gaussian random field: a smoothly varying spatial pattern used here to make neighbouring grid cells' corrections similar.
- ERA5: a widely used reanalysis dataset that combines past observations with a model to give a gridded historical climate record. · level: research-level

<details><summary>Original abstract</summary>

Decadal climate prediction is a key source of near-term information for climate sensitive sectors such as agriculture and forestry. But numerical climate models drift to their own model climate. This drift introduces biases that need to be corrected with statistical post-processing to provide reliable forecasts products. Decision-makers expressed a particular demand for forecasts of climate variability and extreme events. Since the model drift for extremes may differ from the mean drift, flexible post-processing models for the full distribution of a variable, including tail properties, are necessary. We propose a spatially adaptive Bayesian hierarchical quantile regression model for the calibration of extreme events and non-Gaussian variables. To be able to calibrate extreme quantiles, we pool data in space by modeling the coefficients as 2-dimensional Gaussian random fields. This hierarchical approach enables information sharing across grid cells and makes better use of the information from the prediction system while avoiding overfitting. Compared to independent calibration at each grid cell, the model estimation and spatial consistency are improved. This research is conduct within the German Government (BMFTR) funded project Coming Decade. We train the model on daily maximum temperature hindcasts from the operational decadal prediction system at the German Weather Service (DWD) against ERA5 reanalysis data. The spatial post-processing approach significantly improves the reliability of decadal forecast products, including extremes up to the 99th percentile. This contributes to better decision making for climate-sensitive stakeholders.

</details>

## Cosmology

### [Can peculiar flows drive apparent phantom dark energy?](https://arxiv.org/abs/2612.15859)
*Orlando Luongo, Marco Muccino* · `astro-ph.CO` · arXiv:2612.15859v1 · relevance 0.15

- **In one sentence**: The paper tests whether peculiar (local, non-Hubble) motions of galaxies, reconstructed jointly with the matter density contrast via Gaussian process and Bézier fits to DESI, cosmic chronometer, SH0ES, Cosmicflows-4 and K-band data, can mimic the Hubble tension and an apparent phantom dark energy equation of state.
- **In plain words**: Astronomers measure the expansion rate of the universe in two ways that disagree, and the universe's expansion history also seems to deviate slightly from the standard model. This paper asks whether the nearby galaxies' own motions through space could explain these deviations, rather than new physics. Using several existing datasets, the authors reconstruct a residual bump in expansion near redshift 0.1 (a nearby distance) and broader deviations at intermediate distances, and they report that these motions mainly change the local "jerk" (rate of change of acceleration) to about 0.72 while leaving the deceleration almost unchanged.
- **Why it matters**: If local motions can account for part of the Hubble tension and the apparent phantom-like dark energy behaviour, that would change how these anomalies are interpreted. The paper itself says the proposed energy-conversion model does not independently resolve the Hubble tension, so its claims are suggestive rather than settled.
- **Background needed**: - Hubble constant (H0): the present expansion rate of the universe; local measurements (SH0ES) and early-universe-based fits disagree, the "Hubble tension".
- Peculiar velocity: a galaxy's motion relative to the smooth cosmic expansion, caused by nearby mass concentrations.
- Lambda CDM: the standard model of cosmology, with a constant dark energy term.
- Dark energy equation of state (w): the ratio of dark energy pressure to density; w below -1 is "phantom", and crossing that line is unusual.
- Deceleration and jerk: the first and third time-derivatives of the scale factor, describing how the expansion speed changes.
- Gaussian process regression and Bézier interpolation: statistical curve-fitting tools for reconstructing a function from noisy data.
- Linear perturbation theory: approximation for small departures from a smooth universe. · level: research-level

<details><summary>Original abstract</summary>

We investigate whether the Hubble tension and the departures from the $\Lambda$CDM expansion history can be interpreted in terms of peculiar motions. Within linear perturbation theory, we relate the apparent variation in the Hubble constant $H_0$ to the matter density contrast and the radial peculiar velocity monopole and jointly reconstruct them by means of Gaussian process regression and B\'ezier interpolation, combining DESI baryonic acoustic oscillations, cosmic chronometers, the SH0ES local determination of $H_0$, Cosmicflows-4 radial velocities and K-band luminosity density measurements. Both reconstructions exhibit a narrow peak in the expansion residual at $z\simeq0.1$ and broader departures at intermediate redshifts. We derive the corresponding cosmographic corrections, finding that peculiar motions leave the present deceleration parameter almost unaltered while reducing the local jerk to $\simeq0.72$. Interpreting the reconstructed expansion within a homogeneous cosmological picture, we obtain an apparent dark energy equation of state that crosses the phantom divide several times. Thus, we explore a finite episode of energy conversion between a vacuum component and a relativistic dark fluid, showing that apparent phantom regimes can coexist with a physically nonphantom dark sector. We further discuss the thermodynamic interpretation of this process in terms of latent heat, entropy production and specific heat. Although the proposed conversion does not independently alleviate the Hubble tension, our results suggest that peculiar motions may contribute to the inferred departures from the standard cosmological model.

</details>

### [Total neutrino mass bounds and evidence for dynamical dark energy: dependence on parametrization and supernova sample](https://arxiv.org/abs/2612.16569)
*Sonej Alam, Md. Wali Hossain* · `astro-ph.CO` · arXiv:2612.16569v1 · relevance 0.14

- **In one sentence**: Using Planck CMB, DESI DR2 BAO and three supernova compilations, the paper shows that bounds on the total neutrino mass shift with the chosen dynamical dark energy equation-of-state parametrization (CPL, PL, MPL), and that better best-fit chi-square values do not translate into Bayesian evidence for dynamical dark energy.
- **In plain words**: Cosmologists try to measure how heavy neutrinos are, using the large-scale pattern of the early universe and how the universe's expansion has sped up or slowed over time. This paper checks how much those neutrino-mass limits depend on the mathematical form chosen to describe dark energy, the unknown cause of cosmic acceleration. The authors find the limits do change with that choice, and that models with changing dark energy fit the data slightly better without being clearly preferred once model complexity is accounted for.
- **Why it matters**: Neutrino mass limits feed into particle physics and the case for changing dark energy, so a result that the limits depend on modelling assumptions matters for how far those claims can be trusted. The text does not show how these results compare with other analyses, so the broader significance is uncertain.
- **Background needed**: - Neutrinos: nearly massless subatomic particles; their total mass is a open question that cosmology constrains.
- Dark energy: the unknown component driving the universe's accelerating expansion; its equation of state w describes how its pressure relates to its density, and a constant w = -1 is the standard Lambda (cosmological constant) case.
- Parametrizations (CPL, PL, MPL): simple formulas that let w change over time using two parameters each.
- CMB (Planck 2018): the afterglow light of the early universe; BAO (DESI DR2): measured patterns in galaxy distributions as a cosmic ruler; Type Ia supernovae (Pantheon+, DESY5, Union3): standard-brightness explosions used to measure distances.
- Chi-square (chi^2): a goodness-of-fit score where lower means a better fit. Bayesian evidence (ln Z): a score that also penalizes unnecessary complexity; differences near zero are inconclusive. · level: research-level

<details><summary>Original abstract</summary>

We investigate how cosmological constraints on the total neutrino mass, $\sum m_\nu$, depend on the parametrization of dynamical dark energy. Alongside $\Lambda$CDM, we consider three two-parameter equation of state parametrizations: Chevallier-Polarski-Linder (CPL), Power-Law (PL), and Modified Power-Law (MPL), comparing the more flexible PL and MPL forms with CPL at fixed parameter dimensionality. CPL and MPL asymptote to a constant equation of state at high redshift, whereas PL evolves monotonically unless its evolution is frozen at early times. We constrain the models using Planck 2018 CMB, DESI DR2 BAO, and three Type Ia supernova compilations: Pantheon+, DESY5, and Union3. For Pantheon+, the $95\%$ CL upper limits on $\sum m_\nu$ are $0.061$, $0.090$, $0.071$, and $0.095$ eV for $\Lambda$CDM, CPL, PL, and MPL, respectively, with PL giving the tightest bound among the dynamical models. For DESY5 and Union3, CPL allows the largest neutrino mass, while PL again yields the tightest bound. These results demonstrate the sensitivity of neutrino mass constraints to the assumed dark energy parametrization. All three dynamical models improve the minimum $\chi^2$ relative to $\Lambda$CDM, but the Bayesian evidence does not consistently favour them. For Pantheon+, $\Delta\ln\mathcal{Z}=-2.75$, $-2.66$, and $-2.80$ for CPL, PL, and MPL, respectively, favouring $\Lambda$CDM. For DESY5, the values ($0.57$, $0.40$, and $0.38$) indicate inconclusive evidence, with a very small numerical preference for dynamical dark energy. For Union3, the values ($-0.544$, $-1.694$, and $-0.684$) favour $\Lambda$CDM, with inconclusive evidence for CPL and MPL and weak evidence for PL. These results demonstrate that neutrino mass constraints depend on the assumed dark energy parametrization and that improved bestfit $\chi^2$ values do not necessarily translate into Bayesian evidence favouring dynamical dark energy.

</details>

## Galaxies

### [Dual AGNs from Supermassive Black Hole Pairs in Horizon Run 5](https://arxiv.org/abs/2612.15611)
*Juhan Kim, Jihye Shin, Jaehyun Lee et al.* · `astro-ph.GA` · arXiv:2612.15611v1 · relevance 0.16

- **In one sentence**: Using the Horizon Run 5 cosmological hydrodynamic simulation, the authors measure the demographics of supermassive black hole pairs and dual active galactic nuclei, including number densities, a peak redshift, merger-timescale fractions, and a non-robust excess of later binary captures for dual-AGN candidates.
- **In plain words**: This paper studies pairs of giant black holes at the centres of galaxies that are both actively feeding, which astronomers call dual AGN. It uses a large computer simulation of the early universe to count how many such pairs exist and how their numbers change over cosmic time. The authors report densities and a peak in abundance near redshift 3, and they find that the apparent extra "capture" activity for these pairs depends on how the comparison sample is matched and is not robust.
- **Why it matters**: Dual AGN are one way to learn how galaxies merge and how their central black holes eventually pair up, which matters for predicting gravitational-wave sources. The text does not establish a physical link, and the authors explicitly say the primary-assignment method does not identify true partners, so the excess should be read as a descriptive result only.
- **Background needed**: - Supermassive black hole (SMBH): a black hole of millions to billions of solar masses at a galaxy's centre.
- Active galactic nucleus (AGN): a SMBH actively pulling in gas and shining brightly.
- Dual AGN: two AGN in the same galaxy system, at separations of a few kiloparsecs to tens of kiloparsecs (1 kpc is about 3,300 light-years).
- Cosmological hydrodynamic simulation: a computer model of gas, stars and black holes evolving in an expanding universe.
- Sink particle: a simulation stand-in for a black hole, which absorbs gas and can be merged into another.
- Redshift (z): a measure of how far back in time we look; higher z means an earlier universe. z=3 is about 11.5 billion years ago.
- Number density: count of objects per unit volume (cMpc is a comoving megaparsec, a volume unit that ignores cosmic expansion).
- Binary capture: here, an event where a black hole disappears into a neighbour in the simulation; not a confirmed merger.
- Control sample: a comparison group of single-AGN systems matched on chosen properties. · level: research-level

<details><summary>Original abstract</summary>

We present the demographics of supermassive black hole (SMBH) pairs and dual active galactic nuclei (AGNs) in Horizon Run 5 (HR5), a cosmological hydrodynamic simulation with a gigaparsec-scale volume and kiloparsec resolution. During the run, HR5 removes 789,115 SMBH sink particles from close pairs. The recovered sink-particle histories resolve 73 percent of the removals between consecutive outputs. For each resolved removal we assign a primary, the surviving SMBH most likely to have swallowed the removed SMBH, and call the resulting event a possible binary capture. The histories identify neither the actual partner nor any subsequent physical coalescence. Most removed SMBHs remain near the seed mass and dominate the measured rate of possible binary captures. Across the 17 outputs with AGN catalogues, we select 12,620 active pairs with three-dimensional separations from 0.5 to 30 pkpc inside the uncontaminated high-resolution region. Among them, 11,617 reside in two distinct galaxies. At $z=2.848$ the distinct-host pairs have a number density of $(1.45 \pm 0.12) \times 10^{-4}$ cMpc$^{-3}$. A Madau-Dickinson double power law fitted to the measured densities peaks at $z=2.97^{+0.23}_{-0.88}$. Using the control sample of single-AGN systems, we find that the fraction of dual-AGN systems whose two host galaxies merge within 0.5 Gyr agrees with the single-AGN fraction at $z=3.394$ and $z=1.499$. When the matching uses only the SMBH properties, dual AGN candidates undergo later binary captures more frequently than single-AGN pairs. The excess is not robust: it survives the FABLE mass selection and the matching of host properties separately but disappears when both are applied. The assigned primary is not a directly identified partner. We therefore treat the excess as a descriptive difference rather than as evidence for orbital decay accelerated by simultaneous activity.

</details>

### [Stellar streams as a way to classify the tiniest satellites of the Milky Way](https://arxiv.org/abs/2612.17222)
*Ze'ev Vladimir, Andrey Kravtsov, Neal Dalal* · `astro-ph.GA` · arXiv:2612.17222v1 · relevance 0.15

- **In one sentence**: N-body simulations test whether the faint Milky Way satellite UNIONS1/Ursa Major III could be a star cluster that has survived to the present, and what initial mass, stream mass and observable stream stars such a cluster would require under different stellar and orbital model choices.
- **In plain words**: Astronomers have struggled to decide whether a very faint, tiny object near our galaxy, called UNIONS1/Ursa Major III, is a star cluster or a small dwarf galaxy. This paper simulates it as a star cluster on its orbit and works out how massive it must have been at birth to survive until today. The authors find that it would have needed roughly 2,600 to 34,000 times the Sun's mass, most of which now lies in a stream of stars trailing along its path.
- **Why it matters**: If a cluster origin is right, the stream should be detectable, which offers a way to tell cluster and galaxy interpretations apart for this and similar tiny satellites. The text does not show whether the stream has actually been found, so the test remains a prediction.
- **Background needed**: - Satellites of the Milky Way: small stellar systems orbiting our galaxy; some are star clusters, others are tiny dwarf galaxies dominated by dark matter.
- N-body simulation: a computer model that tracks the gravitational pull between many individual stars over time.
- Stellar stream: a long, thin trail of stars pulled off a cluster as it loses members along its orbit.
- Initial mass and mass loss: clusters lose stars over time; massive stellar remnants (such as neutron stars and black holes) speed this loss.
- Binary fraction: the share of stars that come in close pairs, which affects how long a cluster survives.
- Large Magellanic Cloud: a satellite galaxy of the Milky Way whose gravity can disturb other objects. · level: research-level

<details><summary>Original abstract</summary>

Compelling classification of the tiniest satellites of the Milky Way, such as the UNIONS1/Ursa Major III (U1/UMaIII) system, has proved to be elusive so far. We present $N$-body simulations of the U1/UMaIII as a star cluster, exploring the impact of stellar and orbit model choices on its required initial mass and evolution. We find that to survive until the present, the cluster must have started with the mass of $\approx 2.6\times10^3-3.4\times10^4\,M_\odot$, nearly all of which now resides in a stellar stream along its orbit. The required initial mass is higher in models that retain a larger fraction of massive remnants due to their well-known role in accelerating mass loss. The initial size and binary fraction are also important factors: clusters of smaller size ($r_{\rm h,0}\lesssim 1\,\rm pc$) and higher binary fraction require smaller initial mass due to a smaller number of massive remnants. Evolution of the MW potential and inclusion of the Large Magellanic Cloud reduce the required initial mass by another $\approx 30\%$. Even in the most conservative models, the total stream mass should be $\gtrsim 2600\, M_\odot$ and there should be $\gtrsim 80$ observable stream stars within $\pm 3^\circ$ of the remnant. Detecting the stream of the predicted prominence and mass should provide a way to distinguish between cluster and galaxy interpretations of U1/UMaIII and other tiny stellar satellites orbiting near the Milky Way.

</details>

## Exoplanets and planetary science

### [How Pressure Bump Morphology Dictates Planet Formation Efficiency in Protoplanetary Disks](https://arxiv.org/abs/2612.17332)
*Ramadilen Moodelly, Ralph E. Pudritz, Tommy Chi Ho Lau et al.* · `astro-ph.EP` · arXiv:2612.17332v1 · relevance 0.16

- **In one sentence**: Using DustPy dust-and-gas simulations coupled to the SyMBAp N-body code, this paper varies the amplitude and width of a Gaussian pressure bump at 10 au across a 7x7 grid and two fragmentation Stokes numbers, finding that the bump amplitude mainly sets the largest planet mass and total first-generation planet mass.
- **In plain words**: Planets form from dust grains that clump in the rings of gas-and-dust disks around young stars. This study asks how the shape of such a ring, specifically how strong and how wide it is, changes the number and size of the planetesimals and planets that result. The authors ran many simulations across a grid of ring shapes and two disk settings.
- **Why it matters**: Dust rings seen by ALMA are often proposed as the birthplaces of planets, so knowing which ring properties control how much planet material forms is useful for interpreting those observations. The text reports that a disk property, the fragmentation Stokes number, decides whether planets form in one round or several, but it does not say how well these simulations match real disks.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Pressure bump: a local ridge in gas pressure that traps dust grains, as in the rings seen by ALMA (a radio telescope array).
- Planetesimal: a kilometre-scale solid body, the building block that grows into planets.
- Stokes number: a measure of how strongly a grain is coupled to the gas; the fragmentation version sets the speed at which grains break apart on collision.
- N-body integrator: software that tracks gravitational interactions among many bodies over time.
- Gaussian gap: a bell-curve-shaped density dip or bump; amplitude sets its height and width sets its spread.
- Logarithmic pressure gradient: how fast pressure changes with distance, relative to the pressure itself; a steeper gradient traps dust more effectively. · level: research-level

<details><summary>Original abstract</summary>

Pressure bumps in protoplanetary disks are commonly proposed as the locations where ALMA-observed dust rings originate and where the first planetesimals form. We present a planet formation model in which the pressure bump's initial morphology is dictated by a Gaussian gap with amplitude (\(A\)) and width parameter (\(w\)). We explore how these gap parameters affect the resulting distribution of planetesimals and planets formed in the bump. Our simulation framework uses DustPy, a dust and gas evolution code, coupled with SyMBAp, an \(N\)-body integrator, with the initial Gaussian gap centred at 10~au. Our simulations span a $7\times7$ parameter grid ($A$, $w$) under two disk configurations characterised by two values of the fragmentation Stokes number ($\mathrm{St}_{\mathrm{frag}} \propto v_{\mathrm{frag}}^2/\alpha$) that result in planetesimal formation within 1 Myr. Independent of gap geometry, the disk's $\mathrm{St}_{\mathrm{frag}}$ determines whether planet formation proceeds in one generation or several: the higher-\(\mathrm{St}_{\mathrm{frag}}\) configuration imposes a minimum amplitude threshold below which no planet forms at all, and once massive first-generation planets form they consume so much material that a second generation emerges in only 7.7\% of runs. On the other hand, the lower-\(\mathrm{St}_{\mathrm{frag}}\) configuration more readily permits sequential formation across two generations (32.7\% of runs). Within both configurations, we find that \(A\) is the primary factor governing both the mass of the single largest planet and the total planetary mass assembled within the first generation, and that the maximum logarithmic pressure gradient \(G_{\mathrm{max}}\), which combines \(A\) and \(w\), performs comparably well. On the other hand, \(w\) alone plays a secondary role, postponing the onset of planetesimal formation.

</details>

### [Gaia Data Release 4: The Exoplanet Candidate Catalogue](https://arxiv.org/abs/2612.15775)
*Gaia Collaboration, A. Sozzetti, M. Pinamonti et al.* · `astro-ph.EP` · arXiv:2612.15775v1 · relevance 0.11

- **In one sentence**: This paper presents the Gaia DR4 exoplanet candidate catalogue, built from 66 months of Gaia data, with about 8,200 astrometric candidates, around 1,000 transit candidates, and a few newly confirmed planets (Gaia-7b to Gaia-14b).
- **In plain words**: The Gaia space telescope measures the precise sideways wobble of stars in the sky, which can reveal planets orbiting them. This paper releases a large list of possible planets found this way, along with some spectroscopy and brightness-dip (transit) detections. The authors checked the list's quality, compared it with other catalogues, and confirmed a small number of new planets.
- **Why it matters**: A catalogue this size could help measure how common giant planets are around different kinds of stars, which is a core question in planet demographics. Its value will depend on how many candidates prove to be real, and the text does not give independent confirmation rates beyond the few confirmed planets it names.
- **Background needed**: - Exoplanets: planets orbiting stars other than the Sun.
- Astrometry: measuring a star's tiny apparent position shifts caused by an orbiting companion.
- Spectroscopy: measuring starlight spectra, here used to detect the star's back-and-forth motion (radial velocity).
- Transit: a planet passing in front of its star, dimming the light slightly.
- Jupiter mass (M_J): the unit used for planet masses; 13 M_J is roughly the usual dividing line between planets and brown dwarfs.
- Exoplanet probability: the catalogue's statistical estimate that a companion is a planet rather than a more massive object.
- Data Release 4 (DR4): a public release of Gaia's processed observations. · level: research-level

<details><summary>Original abstract</summary>

Exoplanetary science has long been awaiting for key contributions to exoplanet demographics from high-precision astrometry with the Gaia mission. Leveraging 66 months of Gaia data utilized to produce the Data Release 4 (DR4) archive, we present a large catalogue of candidate exoplanets and illustrate some aspects of its impact in the field based on investigations of its information content, quality, and limitations aimed at demonstrating the planet discovery potential achieved by Gaia within the DR4 boundaries. We selected candidates detected by Gaia astrometry, spectroscopy and photometry using a combination of criteria, which include mass thresholds ($< 30$ $M_J$), statistical measures of the confidence of a companion being in the planetary regime, period searches, and visual inspection. The catalogue of astrometric candidates contains $\sim8\,200$ entries, including $\sim500$ in multiple systems and $\sim100$ known exoplanets. Of these, $\sim3\,600$ have mass $< 13$ $M_J$, and $\sim2\,800$ candidates are classified as high-confidence detections (exoplanet probability $>50\%$). About 40 new short-period spectroscopic candidates are selected. The sample of transit candidates amounts to $\sim1\,000$, approximately one third of which are new detections. We discuss the basic statistical properties of the candidates, including benchmark statements on planetary parameters distributions and correlations with stellar properties. We further demonstrate Gaia performance by comparison with external data and catalogues, producing a small sample of new confirmed exoplanets (Gaia-7b through Gaia-14b). Finally, we provide examples of the future scientific exploitation of the catalogue, with a special focus on candidates around the nearest stars, young stars, binaries, white dwarfs, ultra-cool dwarfs, as well as a representative exercise of giant planet occurrence rate calculation within 100 pc.

</details>

## High-energy astrophysics

### [Off by a mile? Identifying lensed gravitational waves from binary black holes in supermassive black hole disks by redshift mismatch](https://arxiv.org/abs/2612.16611)
*Laura Uronen, Justin Janquart, Otto Hannuksela* · `astro-ph.HE` · arXiv:2612.16611v1 · relevance 0.21

- **In one sentence**: Proposes that lensed gravitational-wave events from binary black holes localised to galactic centres can be tested for formation in supermassive black hole accretion disks by comparing the luminosity-distance-derived redshift against the redshift expected from the host.
- **In plain words**: Gravitational waves are ripples in space produced when black holes merge, and sometimes a massive galaxy in the foreground bends their path so the signal arrives from more than one direction. This paper asks whether, when such a merger can be traced to the very centre of its host galaxy, one can tell if the two black holes formed in the disk of gas around the galaxy's central supermassive black hole. The authors argue that the distance information carried by the signal can reveal this, because gas near a huge black hole shifts light to different redshifts.
- **Why it matters**: If correct, it offers a way to tell apart competing formation routes for merging black holes using direct localisation rather than relying on population models. The text claims this works for binaries in migration traps out to roughly 100 Schwarzschild radii and says next-generation detectors would enable it, but the abstract alone does not show how robust this is or how realistic those detector requirements are.
- **Background needed**: - Gravitational waves: signals from merging black holes, measured by detectors such as LIGO, Virgo and KAGRA.
- Gravitational lensing: a massive foreground object bends and can duplicate or delay a signal, much as a lens bends light.
- Redshift: stretching of light or waves to longer wavelengths, caused by motion, by expansion of the universe, or by strong gravity near a massive object.
- Luminosity distance: the distance inferred from how strong a signal appears; it is compared with redshift to test consistency.
- Supermassive black hole disk: a flattened cloud of gas orbiting a galaxy's central black hole, where black holes may merge and grow.
- Migration trap: a location in such a disk where orbiting objects tend to gather and can pair up.
- Schwarzschild radius (R_S): a length scale set by a black hole's mass, used to measure distances close to it.
- Population synthesis: computer models predicting how black hole binaries form across the universe. · level: research-level

<details><summary>Original abstract</summary>

Localisation of lensed gravitational waves with multi-messenger lens reconstruction can identify binary black holes formed at the centres of their host galaxies. We show that for a gravitational wave event localised to the centre of their host galaxies, we can identify binaries formed in supermassive black hole disks using the relativistic and gravitational redshift caused by proximity to the central black hole. Thus for lensed binary black holes localised to galactic centres, the luminosity distance information of a gravitational-wave event can determine the formation channel of binaries formed in migration traps up to $r \sim O(100)R_S$ independently of population synthesis models. Next-generation detectors will allow us to identify lensed binary black hole mergers close to central supermassive black holes, and thus disentangle formation channels through direct localisation.

</details>

### [Gravitational-Wave Signatures of Cosmic Strings Falling into Black Holes](https://arxiv.org/abs/2612.16390)
*Ishan Swamy, Deobrat Singh* · `hep-th` · arXiv:2612.16390v1 · relevance 0.19

- **In one sentence**: The paper models a cosmic string falling into a non-rotating black hole as a perturbation of the black hole spacetime and estimates the gravitational-wave signal it would produce, reporting signal-to-noise ratios above 8 for some representative stellar-mass black holes and polarization features for equatorial motion.
- **In plain words**: Cosmic strings are hypothetical, extremely thin threads of energy that might have formed in the early universe, and nobody has seen one yet. This paper proposes looking for them through the ripples in spacetime (gravitational waves) produced when a string falls into a black hole, and works out what such a signal could look like.
- **Why it matters**: If cosmic strings exist, a black hole capturing one could give a detectable gravitational-wave signature, which would be a new way to search for them alongside particle, lensing and gravitational-wave methods. The text reports that signals could be within current detector sensitivity for some cases, but it is a modelling study and does not show that such an event has been observed.
- **Background needed**: - Cosmic strings: hypothetical one-dimensional defects (like cracks in a material) left over from the early universe; not yet observed.
- Black hole spacetime: the curved geometry of space and time around a black hole, here assumed non-rotating.
- Gravitational waves: ripples in spacetime, detected by instruments such as LIGO and Virgo.
- Perturbation: a small disturbance added to a background system, here a string added to the black hole's geometry.
- Signal-to-noise ratio (SNR): how strong a signal is relative to detector background noise; a value above 8 is a common rough threshold for a detection.
- Polarization: the two independent orientations ("plus" and "cross") in which a gravitational wave stretches and squeezes space.
- Equatorial plane: the flat slice through the black hole's middle, used here to simplify the motion.
- Tension: the string's energy per unit length, which sets how strongly it pulls. · level: research-level

<details><summary>Original abstract</summary>

Cosmic strings --- hypothetical one-dimensional topological defects formed in the early universe --- are yet to be observed, with multiple detection methods such as particle radiation, gravitational waves and lensing being proposed. Here we present a novel framework to search for cosmic strings by modelling them as perturbations within non-rotating black hole spacetime, focusing on their imprint on the resulting gravitational wave emission. We demonstrate that strings falling into stellar mass black holes can produce signals within the sensitivity range of current detectors, with signal-to-noise ratio exceeding 8 for certain representative black holes. For motion confined to the equatorial plane, we find that the cross polarization vanishes, while the plus polarization carries a characteristic dependence on the string tension and the black hole mass and distance. Our results establish black hole-cosmic string interactions as a potential new channel for probing cosmic strings through gravitational-wave observations.

</details>

## Stars and the Sun

### [Three-dimensional hydrodynamical simulations of an eccentric main-sequence star merger: implications for blue straggler formation](https://arxiv.org/abs/2612.17161)
*Jing-Qi Chen, Chen Wang, Taeho Ryu et al.* · `astro-ph.SR` · arXiv:2612.17161v1 · relevance 0.11

- **In one sentence**: Smoothed particle hydrodynamics simulations (Gadget-4) of a 2 + 1 solar-mass main-sequence binary on an eccentric orbit (e = 0.75) that coalesces at first periastron, characterizing the remnant's mass loss, rotation and structure as a possible blue straggler progenitor.
- **In plain words**: Blue stragglers are stars that look younger and hotter than the other stars in their star cluster, and one suggested origin is two ordinary stars colliding and merging. This paper uses a computer simulation of two stars, weighing 2 and 1 times the Sun, that spiral together on a very stretched-out orbit and merge on their first close pass. The authors track how much material is lost, how the leftover star spins, and what shape it takes.
- **Why it matters**: Blue stragglers are abundant in some intermediate-age open clusters, so a merger pathway that can be checked against their observed properties is useful. The text reports that the merged remnant is strongly flattened and spins fast but stays below the speed where it would fly apart, and that little mass is lost directly; whether this route actually explains observed blue stragglers is not settled by the abstract alone.
- **Background needed**: - Blue straggler star: a star that appears bluer and more luminous than the main-sequence turnoff of its cluster, so it seems to be "too young" for its age.
- Main sequence: the stable, hydrogen-burning phase in which most stars spend their lives; the turnoff is where the brightest, most massive stars in a cluster are starting to leave it.
- Open cluster: a loose group of stars born together in the galactic disc; Gaia is the European space telescope that measured their motions and brightnesses precisely.
- Eccentric orbit: an elongated orbit (e = 0 is circular, e near 1 is very stretched); at periastron the two stars are closest.
- Smoothed particle hydrodynamics (SPH): a simulation method that represents gas as many moving particles.
- Keplerian velocity: the speed a object would need to orbit at the given radius; spinning below it means the material is not flung off by rotation.
- Angular momentum: the rotational "spin content" of a body, which is conserved unless transported away. · level: research-level

<details><summary>Original abstract</summary>

Blue straggler stars (BSSs) are found above the main-sequence turnoff (MSTO) of star clusters and are thought to form through mass transfer, stellar mergers, or collisions. Recent Gaia surveys show BSSs are abundant in intermediate-age open clusters with MSTO masses of 1.7 to 2.2 M_sun. Mergers of MS stars on eccentric orbits offer a possible pathway to BSSs formation, but the associated mass loss, angular-momentum redistribution, and remnant structure remain poorly understood. We carry out three dimensional (3D) smoothed particle hydrodynamics (SPH) simulations with the Gadget-4 code of the dynamical coalescence of a 2 M_sun and a 1 M_sun MS binary. The binary is initialized on a bound eccentric orbit (e = 0.75), leading to deep contact and coalescence during the first periastron passage. The merger remnant is strongly oblate and differentially rotating. It contains \sim 72% of its angular momentum contained within a cylindrical radius of 3 R_sun, and its angular velocity remains below about 60% of the local Keplerian value. The dynamical mass loss is modest (\sim 0.037 M_sun, or 1.2% of the initial binary mass). If the full rotational energy adopted in our spin down estimate goes into unbinding material, the total mass loss could reach \sim 8.4%. Our results explore a possible pathway to BSS formation through the dynamical coalescence of an eccentric MS binary and the immediate structural and rotational properties of a potential BSS progenitor.

</details>

### [How Low Can You Go? Gaia Black Hole Companions Constrain the Binary Mass Ratio Distribution for Extremely Low Values of q](https://arxiv.org/abs/2612.16140)
*D. M. Rowan, Serat M. Saad, K. Z. Stanek et al.* · `astro-ph.GA` · arXiv:2612.16140v1 · relevance 0.10

- **In one sentence**: Using 21 black hole + companion binaries from Gaia DR4, the paper infers the initial mass ratio distribution of massive binaries at very low companion-to-progenitor mass ratios (q about 0.01 to 0.1), and tests how it depends on assumed star formation history.
- **In plain words**: Many massive stars live in pairs, and how the masses of the two partners are distributed tells us how such pairs form and evolve. This paper uses black holes found in Gaia's fourth data release that have ordinary star companions, and works backward to estimate the original mass ratio of each pair, which falls in a range that is hard to observe directly. The authors find that a flat distribution, where every mass ratio is equally likely, predicts too many companions heavier than the Sun, while a steeper one fits better if the population is young.
- **Why it matters**: It probes a low mass-ratio regime that earlier observations of O-type stars did not reach, which matters for models of how massive binaries form and survive. The authors also say a future count of black hole plus white dwarf binaries could separate the two competing explanations; whether that works in practice is not shown in the text.
- **Background needed**: - Binary star: two stars orbiting each other; the mass ratio q is the companion's mass divided by the original mass of the star that became the black hole.
- Black hole progenitor: the massive star that collapsed; the paper assumes the observed black hole mass reflects the helium core left at the end of its life.
- Gaia: a European space telescope measuring star positions and motions precisely; a selection function describes which systems its survey can detect, and mock catalogs simulate this.
- Power-law distribution: a rule where the chance of a value scales as a power of that value; the exponent gamma sets whether low or high values dominate. Gamma = 0 means flat.
- Star formation history: how the rate of new star birth changed over time; the paper compares a constant rate with an older, exponentially declining population.
- White dwarf: the dense leftover core of a Sun-like star. · level: research-level

<details><summary>Original abstract</summary>

The black holes (BHs) discovered in Gaia DR4 allow us to constrain the mass ratio distribution of massive binaries in a regime that was previously inaccessible to observations. Assuming that observed BH masses are set by the helium core masses of their progenitors, we construct the initial mass ratios $q$, the companion mass divided by the initial mass of the BH progenitor, for 21 of the Gaia BH binaries. These mass ratios lie between $q \approx 0.01$ and $0.1$, below the range where the distribution has been measured for O-stars. We fit a power-law distribution, $p(q) \propto q^{\gamma}$, after modeling the Gaia selection function with mock astrometric catalogs of analogs of each system. For a constant star formation rate, we find that a flat distribution ($\gamma = 0$) predicts too many companions more massive than the Sun, and the sample favors $\gamma=-1.46^{+0.42}_{-0.40}$. In this case, reconciling a flat initial mass ratio distribution with the observations would require a binary evolution mechanism where binaries with low-mass companions preferentially survive as star+BH binaries in au-scale orbits. If we instead jointly fit an exponential star formation history and $\gamma$, we find the Gaia BH sample prefers a population that is mostly older than $\sim8$ Gyr with a slope of $\gamma=+0.9^{+1.2}_{-1.1}$, consistent with a flat distribution. The number of BHs with white dwarf (WD) companions can distinguish these two cases: an old population with a flat mass ratio distribution predicts about four times more WD+BH binaries for each star+BH binary than the fit with a constant star formation rate.

</details>

## Chemical physics

### [When the Code Writes Itself: AI Agents Are Reshaping the Development of Complex Software in Quantum Chemistry](https://arxiv.org/abs/2612.15591)
*Kalman Szenes, Markus Reiher* · `physics.chem-ph` · arXiv:2612.15591v1 · relevance 0.15

- **In one sentence**: The paper describes VibeMaquis, a spin-adapted, GPU-accelerated density matrix renormalization group (DMRG) quantum chemistry program that the authors say was written entirely by AI agents under domain-expert guidance, and reports benchmark speed comparisons against other open-source multi-GPU DMRG codes and a 1024-core CPU code.
- **In plain words**: Researchers built a specialized program for simulating the electrons in molecules, and the code was written mostly by AI agents rather than by a team of human programmers over years. The authors say a domain expert guided the work with relatively little effort, and the package came together in a few months. They report that on standard test systems, running on one computer node with four GPUs, it ran several times faster than other open-source multi-GPU programs of its kind and much faster than a CPU version on 1024 cores.
- **Why it matters**: It is a concrete case of AI agents producing complex scientific software, which bears on how such tools may change scientific programming and how domain experts are trained. The text gives only the authors' own benchmark claims, so the speed results and the broader implications should be read as their assessment rather than independently verified.
- **Background needed**: - Quantum chemistry: computing how electrons behave in molecules, which is used to predict chemical properties.
- DMRG (density matrix renormalization group): a numerical method for approximating electron behavior in strongly correlated molecules, where simpler methods struggle.
- Spin-adapted: the code is built to respect electron spin symmetry, which can make calculations more efficient.
- GPU (graphics processing unit): a chip designed for parallel computation, often much faster than a CPU for suitable workloads.
- AI agent: an AI system that carries out multi-step programming tasks with limited human direction.
- Benchmark: a standard test problem used to compare software performance. · level: research-level

<details><summary>Original abstract</summary>

Autonomous artificial intelligence (AI) agents are rapidly changing how scientific research and software are produced. We present VibeMaquis, an open-source, spin-adapted, and GPU-accelerated density matrix renormalization group (DMRG) program for quantum chemistry written entirely by AI agents. Guided by domain expertise with comparatively little effort, the agents built the package from scratch in a few months, a task that has traditionally required years of dedicated development. In our measurements on standard benchmark systems, executed on a single node with four GH200 GPUs, VibeMaquis is several times faster than other open-source multi-GPU DMRG programs and more than an order of magnitude faster than the a CPU alternative executed on 1024 cores. Finally, we discuss what this new mode of software development, prompted by a domain expert and facilitated by AI agents, implies for the future quantum chemical software development and the training of domain experts.

</details>

### [Learning Transition States and Reaction Barriers Efficiently through Uncertainty-Driven Dynamics with Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.15586)
*Moin Uddin Maruf, Sungmin Kim, Zeeshan Ahmad* · `physics.chem-ph` · arXiv:2612.15586v1 · relevance 0.14

- **In one sentence**: The paper introduces uncertainty-driven dynamics with active learning (UDD-AL) to generate training data for machine learning interatomic potentials so they reproduce transition states and reaction barriers, tested on Li+ migration in Li3OCl and benzotriazole deprotonation on Cu(111).
- **In plain words**: Machine-learned models that stand in for expensive quantum calculations of how atoms move often underestimate the energy of the awkward, stretched-out arrangements that atoms pass through during a chemical reaction. This paper proposes a way to find those arrangements by steering simulations toward configurations where a group of models disagrees with itself. In the two test systems, the authors report that this gives a more accurate barrier for lithium-ion hopping in a solid electrolyte, and, for a surface reaction, a barrier within 0.05 eV of the reference once the simulations are started from interpolated reactant-to-product images.
- **Why it matters**: Reaction barriers set how fast chemical processes run, so cheaper and more reliable barrier predictions matter for battery materials and surface catalysis. The text reports data efficiency gains, but these are shown on two systems only, so how well the approach generalises is not established by this text alone.
- **Background needed**: - Potential energy surface (PES): the energy landscape of a set of atoms as a function of their positions; reactions proceed over its ridges.
- Transition state: the highest-energy point on the lowest path between reactant and product; the barrier is the energy needed to reach it.
- Machine learning interatomic potential (MLIP): a trained model that predicts atomic energies and forces much faster than quantum calculations.
- Ab initio molecular dynamics (AIMD): simulations of atomic motion where forces come from quantum-mechanical calculations (density functional theory, DFT); accurate but costly.
- Active learning: iteratively choosing which new configurations to compute and add to the training set, based on where the model is uncertain.
- Ensemble disagreement: training several models and treating their spread in predictions as a signal of uncertainty.
- Farthest point sampling: a selection method that picks structures that are spread out from one another to avoid redundancy. · level: research-level

<details><summary>Original abstract</summary>

Transition states and reaction barriers govern the rates of chemical transformations, yet they remain among the most difficult features of the potential energy surface (PES) for machine learning interatomic potentials (MLIPs) to reproduce. Trained mostly on near-equilibrium configurations, MLIPs tend to underestimate the energies of the distorted, bond-breaking and bond-forming structures that control reactivity. Here, we show that uncertainty-driven dynamics with active learning (UDD-AL), which biases molecular dynamics toward configurations on which an ensemble of MLIPs disagrees, efficiently generates the data needed to describe transition states. For Li$^+$ migration in the solid electrolyte Li$_3$OCl, MLIPs trained on ab initio molecular dynamics (AIMD) data underestimate the migration barrier unless trained at 700 K, whereas UDD-AL samples the relevant configurations even at 300 K, reducing the barrier error relative to density functional theory from 53.8% to 2.6% and improving the transition-state geometry. Selecting uncertain structures that are also diverse, through farthest point sampling, further reduces the number of active learning iterations required. For the deprotonation of benzotriazole (BTAH) on Cu(111), which couples proton transfer with Cu-N bond formation and molecular reorientation, the uncertainty bias alone is insufficient, but seeding the biased dynamics from images interpolated between reactant and product reproduces the barrier to within 0.05 eV with fewer training structures and iterations. The improved PES also yields MD trajectories that track AIMD more closely. These results show that UDD-AL mitigates the systematic softening of MLIPs and offers a data-efficient route to modeling reaction pathways and the PES away from equilibrium.

</details>

## Materials science

### [Alloy Engineering of Chiral-Anomaly Transport Signatures into a Group-IV Semiconductor](https://arxiv.org/abs/2612.16474)
*Michael D. Randle, Omar Concepci\'on, Patrick Zellekens et al.* · `cond-mat.mes-hall` · arXiv:2612.16474v1 · relevance 0.11

- **In one sentence**: Dilute carbon alloying of GeSn films produces negative longitudinal magnetoresistance and a planar Hall effect whose field, angular, temperature and composition dependence match chiral-anomaly transport reported in topological materials, though the paper does not establish the material's global topological band structure.
- **In plain words**: Researchers added a small amount of carbon to germanium-tin, a semiconductor that is compatible with standard computer-chip manufacturing. When they applied magnetic fields and measured how electricity flowed, the films showed electrical behavior that matches a special effect (the "chiral anomaly") previously seen mainly in exotic, hard-to-make crystals. The authors say this happens without a full theory to explain it yet.
- **Why it matters**: If confirmed, it would suggest a route to chiral-anomaly effects in materials already used in chip fabrication, which could matter for future electronics. The text is an abstract-level description, so the strength of the claim depends on data and controls not shown here, and the authors themselves call for a microscopic theory.
- **Background needed**: - Chiral anomaly: in certain materials, electrons with opposite "handedness" (chirality) can shift between groups when parallel electric and magnetic fields are applied, lowering electrical resistance. This is often seen as negative magnetoresistance.
- Magnetoresistance: how a material's electrical resistance changes in a magnetic field.
- Planar Hall effect: a sideways voltage that depends on the angle between current and an in-plane magnetic field; here used as a signature of the same effect.
- Topological materials: solids whose electronic states have protected properties tied to their global band structure; these are where the chiral anomaly is usually studied.
- GeSn/CGeSn: germanium-tin alloys (carbon-added in this case) that are CMOS-compatible, meaning compatible with standard chip processes.
- Dilute alloying: adding a small fraction of a different element to change a material's properties. · level: research-level

<details><summary>Original abstract</summary>

Integration of chiral transport phenomena into the CMOS platform underlying modern computation has the potential to transform information processing. However, transport signatures associated with the chiral-anomaly have remained confined largely to low-symmetry, difficult to process materials and have been essentially unexplored in conventional CMOS-compatible semiconductors. Here we show that dilute carbon alloying drives the group-IV semiconductor germanium-tin (GeSn) into a distinct magnetotransport regime. Carbon-alloyed GeSn (CGeSn) films exhibit pronounced negative longitudinal magnetoresistance together with a robust planar Hall effect. The magnetic field, angular, temperature, and composition dependence of these responses follow the transport phenomenology of the chiral-anomaly and closely mirror that reported for established topological materials. Remarkably, these signatures emerge in a material whose global topological electronic structure is as of yet unexplored, revealing an unexpected transport regime beyond current theoretical descriptions of GeSn based alloys. The systematic evolution of this behavior with carbon incorporation demonstrates that material design approaches focused on dilute alloy engineering provide a powerful route to realizing chiral-anomaly transport signatures in conventional semiconductors. These results establish CGeSn as a CMOS-compatible platform for exploring emergent chiral transport phenomena and motivate the development of a microscopic theory capable of explaining their origin.

</details>

### [Large electrostrain ~ 1% in thin polycrystalline BaTiO3 piezoceramic without defect dipoles](https://arxiv.org/abs/2612.16008)
*Getaw Abebe Tina, Gobinda Das Adhikary, Rajeev Ranjan* · `cond-mat.mtrl-sci` · arXiv:2612.16008v1 · relevance 0.10

- **In one sentence**: Shows that thin polycrystalline BaTiO3 ceramics can reach about 1% electrostrain without defect dipoles, with thickness reduction limiting intergranular clamping and oxygen vacancies modulating the response.
- **In plain words**: Some lead-free piezoelectric ceramics, which change shape when an electric field is applied, have been reported to reach about 1% strain when specific chemical additions create "defect dipoles." This paper uses plain barium titanate as a test case and argues that the same large strain can occur without those additions, if the ceramic layer is made thin enough. The authors also report that oxygen vacancies, which form during high-temperature processing, affect this behaviour in thin films.
- **Why it matters**: Lead-free actuators are of interest for compact, energy-efficient precision devices, so a simpler route to large strain could matter for that design. The text does not give the scale of the effect in other materials or devices, so its broader practical impact is uncertain.
- **Background needed**: - Piezoelectric/ferroelectric ceramic: a material that changes shape under an electric field and is used in actuators and sensors.
- Electrostrain: the fractional change in size produced by an applied electric field (1% is a notable value for these materials).
- Lead-free: avoids lead, which is toxic; barium titanate (BaTiO3) is a classic lead-free example.
- Domains and domain switching: regions of aligned electric polarization that reorient under a field, producing strain.
- Grains and intergranular clamping: a polycrystal is made of many small crystal grains; neighbouring grains restrict each other's movement, reducing strain.
- Defect dipoles: pairs of charged defects in the crystal that can pin domains; the paper argues they are not needed here.
- Oxygen vacancies: missing oxygen atoms in the crystal, formed during high-temperature synthesis. · level: research-level

<details><summary>Original abstract</summary>

Ferroelectric materials exhibit electric field driven electric field driven phase change and/or reorientation of the ferroelectric-ferroelastic domains. The strain developed in this process makes them useful in the design of compact and energy efficient precision actuators. Recently claims have been made that certain types of chemical modifications which create defect dipoles in Pb-free oxide ferroelectrics can enable them exhibit very large electrostrain ~1% or higher. Using the classical Pb-free BaTiO3 as a model example, we demonstrate here that such large electrostrain can be achieved even without defect dipoles. We show that large electrostrain of ~1% or higher is rather enabled when the thickness is reduced to such an extent that a large fraction of the grains becomes less triaxially constrained and increase their domain switching capability. We also show that the often-ignored oxygen vacancies, formed inevitably during high temperature synthesis of such oxides, play a deterministic role in influencing the electrodeformation behaviour in such a thickness regime. Our results confirm that large electrostrain in Pb-free polycrystalline piezoceramics is primarily caused by the decrease in the intergranular clamping in small thickness regime and is not driven by defect dipoles (created deliberately through chemical modifications or formed unintentionally due to escape of lattice oxygen during the synthesis process). The understanding developed here regarding the control of the electrodeformation behaviour of Pb-free piezoceramics through the control of the thickness and oxygen vacancies can be used for the design and development of miniaturized monolithic multiaxial sensors/actuators

</details>

## Soft matter and polymers

### [Polymer Dynamics in Low-$cis$ Polybutadiene Probed by Diamagnetic Muon Spin Relaxation: Molecular Weight Dependence](https://arxiv.org/abs/2612.16162)
*S. Takeshita, H. Okabe, M. Hiraishi et al.* · `cond-mat.soft` · arXiv:2612.16162v1 · relevance 0.11

- **In one sentence**: Uses muon spin relaxation, a probe in which positive muons implanted in the material report on nearby magnetic nuclei, to track how molecular weight changes local packing and segmental dynamics (elemental and Johari-Goldstein relaxation modes) in amorphous low-cis polybutadiene across the entanglement threshold.
- **In plain words**: Polymers are long chains of repeated molecular units, and how long those chains are affects how they pack together and how their parts wiggle at the molecular scale. This paper uses a probe based on tiny positively charged particles called muons, which act as local sensors inside the material, to study a rubbery polybutadiene across a range of chain lengths. The authors report that shorter chains show a stronger local signal, which they link to denser packing, and that the temperature where molecular motion becomes visible shifts upward as chains get shorter.
- **Why it matters**: The text claims muon relaxation can resolve both spatial packing and timing of molecular motion in polymers, which is useful for understanding why glass transition behavior depends on chain length. The link to the glass transition and to the Johari-Goldstein process is the authors' interpretation, and the abstract alone does not show how far it generalizes beyond this one polymer.
- **Background needed**: - Polybutadiene: a synthetic rubber made of long hydrocarbon chains; "low-cis" means it is mostly amorphous (not crystalline).
- Molecular weight (Mn): the average mass of a chain; the entanglement threshold is the length above which chains tangle and behave differently.
- Glass transition temperature (Tg): the temperature where a material changes from a rigid glassy state to a soft rubbery one.
- Muon spin relaxation: positive muons are implanted in a sample; the rate at which their spin orientation fades reveals the magnetic environment and motion of nearby nuclei.
- Linewidth and fluctuation frequency: measures of how strongly and how quickly the local magnetic environment changes.
- Johari-Goldstein (JG) process: a secondary, slower-scale relaxation motion found in glass-forming materials, distinct from the main segmental motion.
- Cooperative motion: many molecular parts moving together rather than independently. · level: research-level

<details><summary>Original abstract</summary>

The molecular weight ($M_{\rm n}$) dependence of local polymer dynamics and molecular packing in low-$cis$ (amorphous) polybutadiene across the entanglement threshold ($M_{\rm n} = 0.45$k--3.3M Da) was systematically investigated via spin relaxation of diamagnetic muons bonded to the polymer chains. The observed effective linewidth $\Lambda_{\rm eff}(T)$ at the low-temperature limit exhibits a remarkable increase with decreasing $M_{\rm n}$, providing direct microscopic evidence for an increased spatial density of surrounding proton nuclear moments due to the enhanced local packing density in shorter chain systems. With increasing $T$, $\Lambda_{\rm eff}(T)$ exhibits a sharp decrease above $T^*$ due to the molecular motion, where $T^*$ shifts upward from $\approx$100 K to 150 K with decreasing $M_{\rm n}$ (opposite to the glass transition temperature $T_{\rm g}$). Furthermore, the effective fluctuation frequency $\nu_{\rm eff}(T)$ reveals a distinct dichotomy in relaxation modes: while a broad fluctuation mode attributed to the elemental (E) process featuring a distribution of activation energies persists across all molecular weights, highly cooperative multiple modes attributed to the Johari-Goldstein (JG) process emerges predominantly in the shorter-chain regime. These findings demonstrate the unique capability of muon spin relaxation to unravel spatial and temporal correlation of relaxation dynamics in polymers.

</details>

### [SOFIA: An AI agent for dynamical particle simulations, from scientific objective to validated complex materials](https://arxiv.org/abs/2612.16800)
*Narges Mirdamadi, Paniz Haghighi, Achuth Chandrasekhar et al.* · `cond-mat.soft` · arXiv:2612.16800v1 · relevance 0.07

- **In one sentence**: SOFIA is an LLM-agent framework that turns natural-language simulation goals into validated Brownian and dissipative particle dynamics workflows in HOOMD-blue, with physics-based checks and trajectory diagnostics, tested on colloidal gel and solvent calibration tasks.
- **In plain words**: This paper describes an AI assistant that takes a research question written in plain language and sets up a computer simulation of tiny particles suspended in a fluid, such as the particles that make up gels or paints. The authors tested it on several tasks, including calibrating a simple fluid model against measured diffusion data, building colloidal gels, rejecting bad requests, and spotting faulty simulation runs from their output. They report that the biggest sources of error came from choices about how and how long to run a simulation rather than from the code the agent wrote.
- **Why it matters**: Simulations of soft materials often take expert judgment to set up and to know when results can be trusted, so tools that automate and check this could make such work more reproducible. The paper's main lesson, that physical validation matters more than code generation, may also apply to other simulation-driven fields, though the text only covers this one framework and a limited set of tasks.
- **Background needed**: - Particle simulations: computer models that track many small particles moving under forces, used to study materials.
- Brownian dynamics: a method where particles jostle randomly in a fluid, as pollen grains do in water.
- Dissipative particle dynamics: a coarse-grained method that represents a fluid with soft, interacting particle groups.
- Colloidal gel: a jelly-like network formed by tiny particles sticking together in a liquid.
- Coordination number: the average count of neighbours each particle touches, a measure of how connected a network is.
- Percolation: the point at which particles form a connected path spanning the whole sample.
- Large language model (LLM) agent: an AI system that writes and runs code and tools in response to instructions.
- Model Context Protocol server: a standard interface that gives the AI agent access to templates, checks and computing resources.
- HOOMD-blue: an open-source software package for running particle simulations on graphics processors or clusters. · level: research-level

<details><summary>Original abstract</summary>

Particle-based simulations connect microscopic interactions to the macroscopic behavior of soft materials; however, setting up a physically meaningful simulation and deciding when its results can be trusted still rely heavily on human expertise. Here, we develop SOFIA (SOFt-matter Intelligent Agent), an agentic framework in which a large language model (LLM) agent translates a scientific objective stated in natural language into Brownian dynamics (BD) and dissipative particle dynamics (DPD) workflows in HOOMD-blue, through a Model Context Protocol server that provides validated templates, pre-flight parameter checks, fixed analysis routines, and access to a high-performance computing cluster. We evaluate SOFIA on tasks of increasing complexity: calibrating a DPD solvent against experimental self-diffusion coefficients, forming colloidal gels in implicit and explicit solvent, handling invalid requests, and diagnosing faulty simulations from their trajectories alone. With four commercial LLMs, SOFIA reproduces the coordination number of a converged reference gel within its seed-to-seed variation once a physical stopping criterion replaces a fixed run length, whereas percolation and dynamical observables remain sensitive to run length and system size. In a blind test, SOFIA detected all ten faulted trajectories and identified the exact cause in six; given invalid requests, it caught all seven confidently wrong automated verdicts and never accepted a wrong result. Our results show that the dominant sources of error lie in protocol choices, such as stopping criteria, run length, and system size, rather than in agent-written code, and that physically grounded validation is the key ingredient for autonomous particle-based simulation.

</details>

## AI for chemistry and materials

### [Glutathione Reactivity of Covalent Warheads: Laying the Groundwork for Fault-Tolerant Quantum Computing in Drug Discovery](https://arxiv.org/abs/2612.16840)
*Borna Zandkarimi, Christopher Malbon, Abhishek Mitra et al.* · `physics.chem-ph` · arXiv:2612.16840v1 · relevance 0.29

- **In one sentence**: A quantum-classical workflow benchmarks computed glutathione-reaction barriers for 50 covalent drug warheads against experiment, compares DFT and coupled-cluster accuracy, and estimates the logical-qubit needs of fault-tolerant quantum computing for the hardest cases.
- **In plain words**: Covalent drugs work by bonding to a protein, and a common side reaction is their bonding to glutathione, a small molecule in the body. This paper computes the energy barriers of these reactions for 50 compounds and checks them against lab measurements. It finds that a more accurate classical method (coupled-cluster) is much closer to experiment than a cheaper one (DFT), and asks how many quantum computer qubits would be needed to go further.
- **Why it matters**: Drug chemists need reliable predictions of how reactive a covalent drug is, and this paper proposes a concrete, experimentally checked test case for future quantum chemistry hardware. Whether the qubit estimates are realistic depends on hardware that does not yet exist, so the practical payoff is uncertain.
- **Background needed**: - Covalent warhead: a reactive chemical group in a drug that forms a permanent bond with its target.
- Glutathione (GSH): a natural sulfur-containing molecule that can react with such groups, affecting drug safety and lifetime.
- Activation free energy: the energy hurdle a reaction must cross; lower hurdles mean faster reactions.
- DFT (density functional theory): a fast, approximate classical method for computing molecular energies.
- Coupled-cluster (CCSD/CBS): a more accurate but expensive classical method; "CBS" refers to extrapolating to a complete basis set.
- DMRG: a classical technique for approximating complex electron correlation in a chosen set of orbitals.
- Fault-tolerant quantum computing: future error-corrected quantum computers; "logical qubits" are error-corrected qubits.
- Mean absolute error (MAE) and Spearman correlation: measures of average error and of how well the ranking of compounds matches experiment. · level: research-level
- Matched keywords: molecular, drug discovery

<details><summary>Original abstract</summary>

Fault-tolerant quantum computing (FTQC) could improve molecular electronic-structure predictions, but its near-term value for drug discovery requires experimentally grounded targets. We develop a quantum-classical workflow for predicting glutathione (GSH) reactivity of covalent warheads and benchmark activation free energies against measurements for 50 compounds. Density functional theory (DFT) gives a mean absolute error (MAE) of 6.0 kcal/mol and systematically underestimates reaction barriers. Coupled-cluster singles and doubles with complete-basis-set correction (CCSD/CBS) lowers the MAE to 1.9 kcal/mol and gives a Spearman rank correlation of 0.70. For four diverse warheads, density matrix renormalization group (DMRG) calculations extrapolated to infinite bond dimension reveal coupled-cluster correlation-energy errors of up to 7 kcal/mol. Nevertheless, reactant and transition-state errors largely cancel, keeping barrier errors at or below 0.6 kcal/mol across these cases. Thus, accurate barriers alone do not establish that coupled-cluster correlation energies are accurate, and the extent of cancellation cannot be known in advance. We use these results to define an Additive-Subtractive Composite Reaction-Energy (A-SCORE) workflow that combines full-system coupled-cluster energies, complete-basis-set corrections, active-space corrections, and DFT thermal and entropic contributions. The active-space correction maps to quantum phase estimation. Resource estimates for four transition states span 247-1224 logical qubits, depending on the space-time tradeoff; even the largest active space (84 electrons in 59 orbitals) requires 426 logical qubits at maximum batching, suggesting that all targets may fall within the logical-qubit budgets projected for near-term FTQC hardware. These results establish GSH reactivity as an experimentally validated benchmark for FTQC in drug discovery.

</details>

### [Force-Field-Aligned Equivariant Path Complex Neural Networks for Learning Interatomic Potentials](https://arxiv.org/abs/2612.16752)
*Long Nguyen, Cuong Pham, Kelin Xia et al.* · `cs.LG` · arXiv:2612.16752v1 · relevance 0.28

- **In one sentence**: EPiC is an E(3)-equivariant path complex neural network that encodes typed higher-order interactions (pairs, angles, torsions, and selected five-body and cross-rank terms) to learn interatomic potentials and predict molecular forces and future positions.
- **In plain words**: The paper describes a neural network for predicting how molecules behave: their energy, the forces pushing on each atom, and where atoms will move next. Standard graph-based models mainly track pairs of atoms, so this work instead groups atoms into larger chains of pairs, angles, and twists, and labels each type of link explicitly. The authors report that this design gives competitive results on standard molecular benchmarks, though the text does not present it as a clear advance over existing methods.
- **Why it matters**: Accurate, fast force predictions matter for molecular simulation and drug or materials design, so a model that makes many-body structure explicit is of interest to that community. The text reports only "competitive" performance, so its practical value relative to established models is not established here.
- **Background needed**: - Interatomic potential: a function giving a molecule's energy from atom positions; forces are its negative gradient.
- E(3) equivariance: predictions rotate, shift, and mirror consistently with the molecule's geometry.
- Graph neural network: a model that passes messages between atoms connected by bonds or distances.
- Topological deep learning: models that use higher-order structures (such as chains of several atoms) beyond simple pairs.
- Path complex: a structure whose ranks are atoms, pairs, angle paths, and torsion (dihedral) paths.
- Torsion: the twist angle around a bond between four atoms.
- MD17 / rMD17: standard benchmark datasets of molecular dynamics trajectories. · level: research-level
- Matched keywords: molecular, force field

<details><summary>Original abstract</summary>

Graph neural networks naturally model pairwise interactions but do not explicitly represent the hierarchy of many-body configurations underlying molecular force fields. Topological deep learning provides higher-order computational domains, but molecular path complex models mainly target invariant prediction, while general equivariant frameworks lack force-field-specific path relations. We introduce EPiC, a force-field-aligned E(3)-equivariant path complex architecture for molecular energy, force, and future position prediction. EPiC lifts a molecular configuration into rank-0 atoms, rank-1 local pairs, rank-2 angle paths, and rank-3 torsion paths, and equips them with typed relations that explicitly encode pairwise, angular, proper-torsion, improper-torsion, selected five-body, and cross-rank interactions. Relation-specific invariant geometry is integrated with path complex message passing, while equivariant coordinate updates preserve translation, rotation, and reflection symmetries. The resulting backbone supports invariant energy prediction with conservative forces and direct equivariant position prediction. We establish the permutation and E(3) symmetry properties of EPiC and characterize the primitive interaction orders induced by its typed path relations. Experiments on MD17, rMD17, chemically diverse force field benchmarks, and molecular future position prediction demonstrate competitive performance, highlighting the benefit of making interaction order, atom roles, and geometric context explicit within a unified higher-order representation.

</details>

## Biochemistry

### [PIP3-mediated relief of autoinhibition licenses PDK1 autoactivation](https://www.biorxiv.org/content/10.64898/2026.12.07.771854v1)
*Piëch, L.; Antonioli, S.; De Guzman, L. I. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.07.771854 v1 · relevance 0.08

- **In one sentence**: This paper proposes a structural model in which the PH domain of PDK1 autoinhibits its kinase domain, and shows that PIP3 lipid binding relieves this inhibition via the PH-kinase linker, enabling dimerization, membrane engagement and autophosphorylation.
- **In plain words**: Cells use a signaling enzyme called PDK1 to pass messages that control growth and division, yet how PDK1 itself is switched on has been debated. The authors propose that PDK1 is normally folded so that one of its parts blocks its active site, and that a fat-like signaling molecule (PIP3) on the cell membrane releases this block. They report that single point mutations can disrupt the blocking contact, and that the active form binds membranes and switches itself on only when PIP3 is present.
- **Why it matters**: PDK1 is a central hub in the PI3K growth-signaling pathway, which is often altered in cancer, so a clearer picture of its switch could inform drug design. The text suggests the work may support more selective allosteric inhibitors, but this is a stated aim rather than a demonstrated result.
- **Background needed**: - PDK1 is a protein kinase: an enzyme that adds phosphate groups to other proteins, switching them on or off.
- PI3K pathway: a chain of signals inside cells that controls growth, survival and division; PIP3 is a lipid messenger produced in this pathway.
- Autoinhibition: a protein blocking its own active site through a part of its own structure until a signal removes the block.
- PH domain: a protein module that often binds lipids such as PIP3, anchoring proteins to membranes.
- Autophosphorylation: a kinase adding phosphate to itself, a common step in activation.
- Dimerization: two copies of a protein pairing up; the linker is the flexible segment joining the PH and kinase domains.
- Nanodiscs: small lipid-bilayer disks used to study membrane proteins in a test tube. · level: research-level

<details><summary>Original abstract</summary>

3-phosphoinositide-dependent kinase 1 (PDK1) is a key signal transducer in the PI3K pathway, which regulates cellular growth and proliferation. Despite its designation as a master kinase that regulates several downstream effector kinases, it remains controversial how PDK1 activity itself is regulated. In this study, we elucidate how phosphatidylinositol-3,4,5-trisphosphate (PIP3) drives kinase activation by relieving PDK1 autoinhibition. We present a structural model of the autoinhibited conformation in which the Pleckstrin homology (PH) domain inhibits the kinase domain and demonstrate that single point mutations are sufficient to disrupt the inhibitory interface. We establish a direct mechanistic link between relief of autoinhibition and activation of PDK1 via dual, but mutually exclusive roles of the PH-kinase interdomain linker. Relief of autoinhibition liberates the linker from its autoinhibitory conformation, thereby promoting dimerization and activation of PDK1. We demonstrate that the autoinhibited conformation is sterically incompatible with membrane engagement, establishing a direct link between PIP3 binding and PDK1 activation. In vitro reconstitution of PDK1 activation on lipid nanodiscs demonstrates that autophosphorylation is strictly dependent on PIP3. In cells, we show that autoinhibited PDK1 is primarily cytoplasmic, while a constitutively active point mutant is localized to the plasma membrane. Our findings establish a mechanistic framework for the activation of PDK1 by PIP3 and provide a structural foundation for the development of more specific allosteric inhibitors with both chemical biology and therapeutic potential.

</details>

### [Local Destabilization Yields Substrate-Specific Alterations in Disease Variants of Human Glutamine Synthetase](https://www.biorxiv.org/content/10.64898/2026.12.06.771785v1)
*Mejia, E.; Tecson, M. C. B.; Martinez, K. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771785 v1 · relevance 0.08

- **In one sentence**: Cryo-EM structures of apo, turnover and transition-state complexes (2.2–2.8 Å) plus kinetics and thermal stability show that four disease-linked variants at R324 and R341 of human glutamine synthetase raise substrate K_M through local, state-specific disorder rather than global destabilization.
- **In plain words**: Some inherited mutations in glutamine synthetase, an enzyme that helps the body make glutamine and clear ammonia, cause severe and often fatal disease. This study examined four such mutations and found that the enzyme still works at nearly normal speed once it is running, but it binds one of its target molecules less tightly. The damage appears to be confined to specific flexible parts of the enzyme that act at particular steps of its reaction, not to the whole protein falling apart.
- **Why it matters**: It offers a concrete, structure-based explanation for why a disease-linked enzyme loses function in a substrate-specific way, which may matter for understanding these disorders. The text does not describe treatments, so any link to therapy is speculative.
- **Background needed**: - Enzymes are protein catalysts; K_M measures how tightly an enzyme grabs its substrate (higher means weaker binding), and k_cat measures how fast it converts substrate once bound.
- Glutamine synthetase builds glutamine from glutamate and ammonia, and forms a ring-shaped decamer (ten subunits).
- Cryo-electron microscopy (cryo-EM) freezes molecules and images them to reconstruct their 3D shape at near-atomic detail.
- Transition state: the brief, high-energy intermediate step of a reaction.
- Differential scanning fluorimetry measures how heat affects protein stability.
- Pathogenic variants: gene changes (here, single amino acid substitutions) that cause disease. · level: research-level

<details><summary>Original abstract</summary>

Disease-associated variants of essential enzymes diminish, but do not eliminate, activity, making them natural probes of how sequence shapes the conformational landscape that governs catalysis. Human glutamine synthetase (GS), the sole enzyme of de novo glutamine synthesis and a major route of ammonia detoxification, carries pathogenic variants that cause severe, often fatal, disease. Here, we combined steady-state kinetics, differential scanning fluorimetry, and matched cryo-electron microscopy (cryo-EM) structures of apo, turnover, and transition-state complexes between 2.2 - 2.8 [A] resolution to define how four variants at R324 and R341 impair GS. All variants assembled into decameric complexes with kcat values within 3.3-fold of wild-type and displayed only modest changes in thermal stability;yet, each mutation raised the KM for a specific substrate by up to 36-fold. The R341C variant led to disorder in Helix8, the substrate-gating E-flap, and adjacent regions, which form the glutamate binding site, in the apo and turnover states, but, adopted a wild-type-like transition state, accounting for its 28-fold increase in KM,Glu with unimpaired kcat. R324C instead largely preserved wild-type-like apo ground state but induced heterogeneity in the {beta}-grasp loop covering the ammonia binding site specifically in the transition state, consistent with its 36-fold increase in KM,NH4+. Additionally, R324C partially dissociated the decamer into constituent pentamers. These results show that these pathogenic GS variants act through local, state-specific structural disorder rather than global destabilization, and they illustrate how matched, multi-state cryo-EM datasets can resolve the local conformational changes that underlie disease in large enzymes.

</details>

## Pharmacology and drug discovery

### [Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase identifies chemical starting points with antiparasitic activity against filarial parasites](https://www.biorxiv.org/content/10.64898/2026.12.08.772196v1)
*Sulyman, A. O.; Ruiz Perez, M.; Partridge, F. A. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.08.772196 v1 · relevance 0.04

- **In one sentence**: Biochemical characterization of Wuchereria bancrofti vaccinia-related kinase (Wb-VRK), with three small-molecule inhibitors that block the enzyme and kill Brugia malayi microfilariae in a phenotypic assay.
- **In plain words**: Filarial worms cause lymphatic filariasis, a neglected tropical disease, and current drugs do not reliably kill the adult worms. This study looked at an enzyme from one of these worms, a kinase (a protein that switches other proteins on or off by adding phosphate groups) called VRK. The authors found that three test compounds slowed this enzyme in the lab, and all three also reduced the activity and survival of a related worm in a dish test.
- **Why it matters**: Finding a worm enzyme that can be blocked by small molecules, and compounds that act on it in living parasites, is an early step toward new drugs that might kill adult worms. The text reports only early-stage lab results, so it does not show these compounds would work in people or animals.
- **Background needed**: - Filarial nematodes (roundworms such as Wuchereria bancrofti and Brugia malayi) cause lymphatic filariasis; Brugia malayi is used as a lab model.
- Macrofilaricide: a drug that kills the adult worms, not just the young larvae (microfilariae).
- Kinase: an enzyme that adds phosphate groups to other proteins; many drugs target kinases.
- ATP-competitive inhibitor: a compound that blocks the enzyme by competing with ATP, the cell's energy molecule, for the binding site.
- IC50: the concentration needed to cut enzyme activity by half; lower means more potent.
- Differential scanning fluorimetry: a method that detects binding by how much a compound raises a protein's melting temperature.
- MTT assay: a colour-based test of metabolic activity, used as a proxy for whether cells are alive.
- Molecular docking: a computer prediction of how a small molecule fits into a protein. · level: research-level

<details><summary>Original abstract</summary>

Filarial nematodes are responsible for debilitating neglected tropical diseases, including lymphatic filariasis, and there is a need for new therapeutic targets and macrofilaricidal agents. Vaccinia-related kinase (VRK) is a serine/threonine protein kinase with essential roles in nematode development, reproduction and survival, but its potential as a therapeutic target in filarial parasites has not been explored. Here, we biochemically characterized VRK from Wuchereria bancrofti (Wb-VRK), and identified small-molecule inhibitors that inhibit Wb-VRK and have activity against the closely related human filarial pathogen, Brugia malayi, in a phenotypic assay. Recombinant Wb-VRK was expressed, purified and demonstrated ATP-dependent kinase activity, with an apparent ATP Km of 84 {micro}M. Screening of the opnMe kinase compound collection using differential scanning fluorimetry identified Wb-VRK binders, three of which produced thermal shifts greater than 2.5 {degrees}C. Subsequent biochemical analysis identified BI-605906, BI-4732 and BI-8128 as concentration-dependent inhibitors of Wb-VRK, with IC50 values of 4.0, 1.8 and 1.6 {micro}M, respectively. BI-605906 preferentially inhibited Wb-VRK over human VRK1, whereas BI-4732 and BI-8128 inhibited both kinases. ATP competition experiments supported an ATP-competitive mechanism of inhibition. All three compounds with Wb-VRK inhibitory activity in biochemical assays were also active against B. malayi microfilariae, in both a motility and 3-(4,5-dimethylthiazol-2-yl)-2,5-diphenyltetrazolium bromide (MTT) assay, a measure of metabolic activity, which is a proxy for viability. The potency in the phenotypic assay tracked biochemical activity suggesting an on-target effect via VRK. Molecular docking predicted binding within the ATP-binding cleft and identified differences in the predicted interactions of BI-605906 with the parasite and human kinase that may contribute to its selectivity. These findings establish Wb-VRK as a tractable biochemical target and identify chemical starting points with preliminary antiparasitic activity, providing a basis for further investigation and development of filarial kinase inhibitors.

</details>

### [Variations in the Inhibition of Human, Mushroom, and Bacterial Isozymes of Tyrosinase](https://www.biorxiv.org/content/10.64898/2026.12.05.771629v1)
*Jin, W.; Yuan, Y.; Ziora, Z. M. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.05.771629 v1 · relevance 0.04

- **In one sentence**: The paper compares how a set of reported tyrosinase inhibitors and resorcinol derivatives behave against human, mushroom, and bacterial forms of the enzyme, after expressing human and bacterial tyrosinase in the lab.
- **In plain words**: Tyrosinase is an enzyme that helps make melanin, the pigment behind skin color, and drugs that block it are sought for skin darkening and possibly other conditions. Most labs screen candidate drugs against the cheap, widely available mushroom version of this enzyme instead of the human one, which is hard to get. The authors produced human and bacterial versions of the enzyme and tested the same set of inhibitors on all three, finding that their activity patterns differed widely.
- **Why it matters**: If mushroom tyrosinase is a poor stand-in for the human enzyme, many published inhibitor leads may not work in people, which matters for treating hyperpigmentation and for the other conditions mentioned in the text. The text does not show clinical consequences, so the practical impact remains to be tested.
- **Background needed**: - Tyrosinase: a copper-containing enzyme that makes melanin (skin, hair and eye pigment).\n- Inhibitor: a molecule that slows or blocks an enzyme's activity; a candidate drug in this context.\n- Isozyme/isoform: a variant of the same enzyme from a different species or source.\n- Mushroom tyrosinase (mTYR) is the common lab stand-in; human (hTYR) and bacterial (bTYR) versions are compared here.\n- Resorcinol derivatives: a family of small chemical compounds, a common structural class for tyrosinase inhibitors.\n- Structure-activity relationship: how changes in a molecule's structure change how strongly it works. · level: intermediate

<details><summary>Original abstract</summary>

Tyrosinase is a copper-containing enzyme found in animals, plants and microorganisms which controls the synthesis of melanin, via hydroxylation of monophenols to o-diphenols and oxidation of o-diphenols to their corresponding o-quinones. Human tyrosinase is a key biological target to treat hyperpigmentation, with inhibitors also attracting attention for potential as therapeutics for melanoma and Parkinson's disease. However, screening for new tyrosinase inhibitors widely uses mushroom tyrosinase (mTYR) as a substitute for the human isoform due to the limited accessibility of hTYR and widespread commercial availability of mTYR. The approach is based on the rationale that the highly conserved nature of the copper-containing active pocket would provide consistent structure-activity relationships across tyrosinase isoforms, regardless of the intended therapeutic target. However, a number of inhibitors developed through this strategy have shown poor activity when tested against human tyrosinase (hTYR), raising concerns about the applicability of mTYR as a reliable model to develop hTYR inhibitors. In this work, we successfully expressed both hTYR and a bacterial tyrosinase (bTYR), then compared the inhibitory activity of a set of reported tyrosinase inhibitors, as well as a set of resorcinol derivatives, against mTYR, hTYR and bTYR. The results show large variations in activity patterns across the different tyrosinases, demonstrating that the use of mTYR as a model for the routine screening of inhibitors (as seen in almost all published literature) is not a promising avenue for obtaining genuine human tyrosinase inhibitors.

</details>

## Computational and systems biology

### [Assessing the performance of symbolic regression on the recovery of mechanistic mathematical models of biological systems](https://www.biorxiv.org/content/10.64898/2026.12.08.772326v1)
*Sordo Vieira, L.; Sauro, H.; Sego, T. J.* · `systems biology` · bioRxiv doi:10.64898/2026.12.08.772326 v1 · relevance 0.19

- **In one sentence**: This paper benchmarks symbolic regression, a data-driven method for discovering interpretable equations, on known biological dynamical models under varying noise, time-resolution and sampling sparsity, and applies it to a blood coagulation case study.
- **In plain words**: Scientists often describe how a biological system changes over time using hand-picked equations based on their assumptions. This paper asks whether a computer search for equations that fit the data, called symbolic regression, can recover the right equations from messy, sparse, noisy measurements. The authors tested it on several known biological models and found that how frequently the system is measured mattered most. In a blood clotting example, the method produced several candidate models that fit the data but work differently from an earlier published model.
- **Why it matters**: Biological data is often limited and noisy, so knowing when a data-driven equation search can be trusted matters for building models of disease and treatment. The clotting case shows that data alone may support more than one plausible mechanism, which is a useful caution for modelers; the text does not report how these candidate models were checked beyond fitting the data.
- **Background needed**: - Dynamical model: a set of equations describing how quantities (e.g., protein levels) change over time.
- Ordinary differential equations (ODEs): the standard equation type for such change over time.
- Symbolic regression: a search over possible mathematical expressions to find one that fits observed data, favoring simple, readable forms.
- Time resolution: how often measurements are taken; sparsity: how few data points exist.
- Blood coagulation: the biological process by which blood forms clots, studied here with in vitro (lab dish) experiments.
- Recovery: whether the method finds the original equations that generated the data. · level: intermediate

<details><summary>Original abstract</summary>

Mechanistic mathematical modeling of biological dynamical systems is a commonly used approach to formalize assumptions of the underlying biological system and to make predictions on how to manipulate such system. Such models are often made by rational assumptions of how the system works, with such assumptions often being made under opaque and underinformed conditions due to limited knowledge. Ordinary differential equations offer a commonly used framework to formalize dynamical models in systems biology. Symbolic regression offers a complementary, data-driven approach: search for mathematical expressions that explain observed dynamics while retaining an interpretable form, rather than choosing equations in advance, thus limiting a priori hypotheses of how the system works. However, symbolic regression in the field of system biology is challenged by sparse, noisy, and low-resolution data. To assess the robustness of symbolic regression in systems biology, we tested the performance of symbolic regression against a slate of mechanistic models from a variety of disciplines within systems biology, with increasing constraints related to observation noise, time-resolution, and sampling sparsity. We found that time resolution had the most critical effect on recovery of equations. In a case study using data from in vitro experiments in human blood coagulation and a prior model developed from that data, we found that symbolic regression can generate multiple empirically supported mechanistic models that explain clot formation through mechanisms that are distinct from the prior model.

</details>

### [TopGAE: A topology-informed regulatory influence-weighted graph autoencoder for gene regulatory network reconstruction from single-cell transcriptomics](https://www.biorxiv.org/content/10.64898/2026.12.07.771964v1)
*Priyadarshi, S.; Natarajan, K.* · `systems biology` · bioRxiv doi:10.64898/2026.12.07.771964 v1 · relevance 0.19

- **In one sentence**: TopGAE is a graph autoencoder that scores directed transcription factor-to-gene edges in gene regulatory networks inferred from single-cell RNA-seq data, using constrained allocation and bound-factor terms plus a joint link-prediction and masked-expression decoder.
- **In plain words**: Cells control which genes are switched on through networks in which regulatory proteins (transcription factors) turn other genes up or down. This paper proposes a computer method, TopGAE, that tries to work out these directed control links from single-cell gene activity measurements, which are noisy and sparse, while also using an incomplete prior map of likely links. The authors report that it performed best among eight methods on curated datasets and held up under subsampling, and on human embryonic stem cell perturbation experiments it scored better than using the prior map alone.
- **Why it matters**: Mapping which regulators control which genes is central to understanding cell identity and disease, and better inference from noisy single-cell data could help prioritise experiments. The reported gains are benchmark results from the text; how well they transfer to new biological systems is not shown here.
- **Background needed**: - Gene regulatory network (GRN): a map of which regulatory proteins (transcription factors, TFs) influence which genes, with direction.
- Single-cell RNA sequencing (scRNA-seq): measures gene activity in individual cells; data are sparse, with many zeros from technical dropout.
- Graph neural network / graph autoencoder: a machine-learning model that learns representations of nodes and edges in a network by passing information between connected nodes, then reconstructs the network to check what it learned.
- Link prediction: guessing which missing or unobserved connections exist in a network.
- AUROC / AUPRC: standard scores for how well predicted links rank true links above false ones.
- ChIP-seq prior: experimental evidence of TF binding to DNA, used here as an incomplete starting map of likely regulatory links.
- Knockdown / overexpression: experiments that reduce or increase a TF's level, to see which genes change. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing directed gene regulatory networks (GRNs) from single-cell RNA sequencing (scRNA-seq) data is difficult due to technical dropout, high sparsity and cellular heterogeneity. While supervised graph neural networks and autoencoder can leverage incomplete prior networks for representation learning, they aggregate neighbour embeddings, mask individual TF-influence on target genes and overfit these sparse priors over expression variation. Here, we present a topology-informed graph autoencoder (TopGAE) for directed GRN inference from single-cell transcriptomics. TopGAE scores each observed TF-gene edge using two constrained quantities derived from their joint representations (i) an allocation coefficient, normalised over the TFs of each target and (ii) positive, bound factor that independently modulates interaction strength. By keeping TF and gene embedding separate, TopGAE preserves regulatory asymmetry where target genes can pass messages back to their TFs. Furthermore, TopGAE includes a link-prediction-decoder that is optimised together with a feature decoder to reconstruct masked expression profiles, such that latent space retains both network topology and transcriptional state. Using simulated data, TopGAE recovered held-out interactions across six trajectory topologies and three network densities. Applying TopGAE to curated scRNA-seq data in 42 configurations, it provided highest performance (AUROC, AUPRC) among eight different methods, and under cell- and GRN-edge subsampling. Across hESC perturbations (13 TF-knockdown, 36 TF-overexpression), TopGAE scored higher perturbation-induced differential expression performance than with ChIP-seq prior alone. TopGAE offers a practical approach for integrating incomplete chromatin-priors with noisy single-cell expression profiles to infer context-specific regulatory interactions.

</details>

## Neuroscience

### [Understanding to what extent machine learning models for motor imagery decoding base their predictions on trustworthy neurophysiological markers](https://www.biorxiv.org/content/10.64898/2026.12.08.770144v1)
*Zorzet, B. J.; Peterson, V.; Milone, D. H. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.770144 v1 · relevance 0.09

- **In one sentence**: Audits whether deep-learning and classical decoders for left-versus-right motor imagery EEG brain-computer interfaces actually use canonical sensorimotor rhythms and central motor-cortex electrodes, or instead exploit out-of-band or non-motor signal components, across three public datasets.
- **In plain words**: Brain-computer interfaces read brain signals from the scalp, for example when a person imagines moving their left or right hand, so that a computer can respond. This paper asks whether the computer programs that do this reading are really picking up the expected motor-related brain rhythms, or whether they rely on other signal features that can come from how an experiment is run. The authors tested six decoders on data from 166 people across three public recordings and found that the answer depended mostly on the dataset rather than on the type of model.
- **Why it matters**: High accuracy alone may not show that a decoder is using the brain activity it is meant to use, which matters if such devices are to be used in neurorehabilitation. The paper's main message is a call to audit what features decoders rely on and to design experiments that avoid shortcuts; the text does not show that this changes any clinical practice.
- **Background needed**: - EEG (electroencephalography): recording of electrical brain activity through electrodes on the scalp.
- Motor imagery: a person mentally rehearses a movement without actually moving.
- Brain-computer interface (BCI): a system that turns brain signals into commands.
- Sensorimotor rhythms: oscillations in roughly 8–30 Hz over the motor cortex (mu, 8–13 Hz; beta, 13–30 Hz) that change with movement or imagined movement.
- Decoder/model: a program, here deep neural networks (EEGNet, CTNet, ATCNet, SincNet) or classical common spatial pattern pipelines, that classifies signals.
- Shortcut learning: a model succeeds using unintended cues, such as cue-related or non-motor signal features, rather than the intended brain signal.
- Ablation vs. isolation: removing a frequency band or electrodes at test time versus keeping only them, then retraining. · level: research-level

<details><summary>Original abstract</summary>

Objective: To quantify the extent to which machine learning decoders for motor imagery (MI) brain-computer interfaces (BCIs) rely on canonical sensorimotor rhythms, namely (8--13 Hz) and {beta} (13--30 Hz), and on activity over the sensorimotor cortex, instead of non-sensorimotor signal components that may undermine their utility in neurorehabilitation. Approach: We evaluated four deep learning architectures (EEGNet, CTNet, ATCNet, and SincNet) alongside two classical common spatial pattern pipelines for within-subject left- versus right-hand MI decoding across three public electroencephalography (EEG) datasets (166 participants) differing in cue modality, cue persistence, and feedback. To disentangle feature reliance from intrinsic decoding capacity, we ablated or isolated +{beta} bands (8--30 Hz) and five central sensorimotor electrodes at test time in unconstrained models. Models were retrained on these isolated bands and electrodes. Main results: Reliance on +{beta} rhythms depended primarily on the dataset rather than on the model class. In the cohort with word cues and no feedback, removing +{beta} had minimal impact on nearly all models, whereas restricting inputs to +{beta} caused severe performance drops that persisted after retraining, indicating heavy reliance on out-of-band signals. In contrast, in both cohorts using arrow cues, both manipulations reduced accuracy across most models, with deep networks losing more under +{beta} isolation than ablation, showing that they combine sensorimotor rhythms with complementary out-of-band information. Spatially, restricting inputs to the five central electrodes lowered the accuracy of every model at test time, yet deep networks retrained on these electrodes largely recovered their baseline performance. Significance: High accuracy does not guarantee that motor imagery decoders rely on sensorimotor rhythms, as experimental protocols may introduce shortcuts that models exploit. It is hence critical for decoders intended for neurorehabilitation to be audited in terms of the features they rely upon, and for experimental protocols to be designed to avoid spurious correlations.

</details>

### [Information-guided neuronal sampling for efficient prediction of brain hemodynamics](https://www.biorxiv.org/content/10.64898/2026.12.08.772120v1)
*Singh, S.; Sendi, M. S.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.08.772120 v1 · relevance 0.09

- **In one sentence**: A study that uses active learning to choose which individual neurons to record from in awake mice, testing how well small, strategically chosen subsets predict brain-wide hemodynamic (blood-oxygen) signals from fMRI.
- **In plain words**: Modern methods can record from thousands of brain cells at once, but it is unclear which cells matter most for a given goal. The authors built a method that picks cells step by step, favoring the ones that best help predict blood-flow signals in the brain, and tested it in awake mice. In one test, 20 well-chosen neurons recovered about 97% of the prediction accuracy of the full group, versus about 63% for randomly chosen ones.
- **Why it matters**: The idea that a small, well-selected set of measurements can stand in for a large recording is useful for designing cheaper, adaptive experiments in neuroscience. The reported gains depended on the test design and varied across animals, so the result is promising but preliminary.
- **Background needed**: - Calcium imaging: a way to watch the activity of individual neurons through light emitted by a fluorescent marker that brightens when cells fire.
- fMRI / BOLD signal: functional MRI measures changes in blood oxygenation, an indirect proxy for neural activity in a region.
- Active learning: a machine-learning approach where the algorithm chooses which data points to collect next, aiming for the most informative ones.
- Model-driven vs diversity-driven selection: picking neurons because they most improve the prediction, versus picking them to cover varied activity patterns.
- Held-out validation: testing predictions on data the model did not see during training; random time-point splits are easier than splitting by whole trials or animals. · level: research-level

<details><summary>Original abstract</summary>

Advances in neural recording technologies have substantially increased measurement capacity, yet how to identify the most informative neurons for a specific biological objective remains unresolved. Here, we introduce an information-guided neuronal sampling framework integrating active learning with simultaneous single-cell calcium imaging and brain-wide functional magnetic resonance imaging in awake mice. Under random time-point-based validation, strategically selected subsets of 20 neurons recovered approximately 97% of full-population predictive performance for local blood-oxygen-level-dependent fluctuations, compared with 63% for random selection. Model-driven strategies outperformed diversity-driven approaches, highlighting the value of prioritizing target-specific predictive information over neuronal diversity alone. Under more stringent held-out-trial validation, these advantages were animal-dependent. Exploratory analyses in two of five mice showed that expected model change recovered 90% of full-population predictive performance using 12 and 14 neurons, compared with 27 and 28 neurons under random sampling, respectively. Our findings establish a computational foundation for information-efficient neural recording and motivate adaptive experimental systems that prioritize the predictive utility, rather than simply the quantity, of neuronal measurements.

</details>

## Genetics and genomics

### [Genome-wide CRISPR Screens Link β-glucocerebrosidase Regulators to the Genetic Architecture of Parkinson's Disease](https://www.biorxiv.org/content/10.64898/2026.12.10.773003v1)
*Roberts, M. A.; Andrews, S.; Puri, N. M. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.10.773003 v1 · relevance 0.13

- **In one sentence**: Parallel genome-wide CRISPR knockout screens in wild-type and GBA1 E326K cells identify regulators of β-glucocerebrosidase (GCase) activity, which are then linked to Parkinson's disease GWAS loci and to rare-variant burden in whole-genome sequencing cohorts.
- **In plain words**: Carrying a faulty copy of the GBA1 gene raises the risk of Parkinson's disease, but most carriers never get the disease, so other genetic factors must matter. This study searched the whole genome, gene by gene, for cellular factors that speed up or slow down the GBA1 enzyme (GCase) in normal cells and in cells carrying a disease-linked version of it. It then checked whether people with Parkinson's carry more or fewer rare harmful variants in the genes found.
- **Why it matters**: The work connects a known genetic risk factor for Parkinson's to the regulation of one enzyme, and suggests that genetic variation that boosts that enzyme's activity may protect against the disease. The text reports this as the first evidence of such a protective effect; its strength depends on the screen and cohort analyses, which a reader should check in the full paper.
- **Background needed**: - Parkinson's disease (PD) is a progressive brain disorder involving loss of nerve cells that make dopamine.
- GBA1 encodes the enzyme β-glucocerebrosidase (GCase), which works inside lysosomes, the cell's recycling compartments, to break down fats.
- Heterozygous means a person carries one altered copy of a gene; GBA1 variants are the most common known genetic risk factor for PD.
- Incomplete penetrance means a risk variant often does not lead to disease.
- CRISPR knockout screens switch off genes one at a time across the genome to see which ones change a measured trait.
- GWAS (genome-wide association studies) find common DNA variants linked to disease across populations.
- Rare damaging variants are uncommon changes to genes that disrupt their function; "burden" compares how many such variants people with and without disease carry. · level: research-level

<details><summary>Original abstract</summary>

Heterozygous GBA1 variants are the most common genetic risk factor for Parkinson's disease (PD), yet only a minority of GBA1 variant carriers develop disease. This incomplete penetrance suggests that additional factors, including genetic modifiers, ultimately determine individual disease risk. One contributing factor may be endolysosomal GCase activity itself, whose regulation remains poorly understood. To identify positive and negative regulators of GCase activity, we performed parallel genome-wide CRISPR knockout screens in wild type cells and cells expressing a PD-linked GBA1 variant (E326K) that has reduced GCase activity, revealing shared and divergent genetic modifiers, including some that rescue variant activity. Screen hits define regions enriched for PD GWAS heritability and nominate potential causal genes at PD loci. Across several whole-genome sequencing cohorts, PD cases exhibit evidence of increased burden of rare, damaging variants in GCase enhancer genes and decreased burden of these variants in E326K-specific suppressor genes. Taken together, our results implicate GCase activity in PD through both common and rare genetic drivers, providing the first evidence that genetic variation boosting GCase activity is protective against PD.

</details>

### [LD score regression estimates are biased when indirect genetic effects contribute to trait variation](https://www.biorxiv.org/content/10.64898/2026.12.08.772432v1)
*Hatton, A.; EVANS, D. M.* · `genetics` · bioRxiv doi:10.64898/2026.12.08.772432 v1 · relevance 0.12

- **In one sentence**: The paper shows that LD score regression, which estimates SNP heritability and genetic correlation from GWAS summary statistics, is biased when indirect genetic effects (e.g., from relatives' genotypes) contribute to trait variation, and proposes genomic structural equation modelling to obtain unbiased variance component estimates.
- **In plain words**: Researchers use a statistical tool called LD score regression to estimate how much of a trait's variation comes from genes, using only summary results from large genetic association studies. This paper argues that the tool assumes only a person's own genes matter, so it gives skewed answers when effects from relatives' genes also play a role. The authors say the bias can be predicted, and that a different modelling approach can correct it, including estimates of how much variation comes from direct versus indirect genetic effects.
- **Why it matters**: Many heritability estimates from GWAS summary data rely on this method, so a systematic bias would affect how much genetic contribution is reported for traits. The text does not say how large the bias is in practice or which published results are affected, so the practical impact is unclear from this abstract alone.
- **Background needed**: - GWAS (genome-wide association study): scans many people's DNA to find genetic variants linked to a trait.
- SNP heritability: the share of trait variation explained by common single-letter DNA differences (SNPs) across the genome.
- Linkage disequilibrium (LD): nearby genetic variants tend to be inherited together; LD score measures how many others a variant is correlated with.
- Genetic correlation: how much two traits share genetic influences.
- Direct vs indirect genetic effects: direct effects are from an individual's own alleles; indirect effects come via relatives' genotypes (for example, parental genes shaping a child's environment), often arising in cryptic relatedness.
- Structural equation modelling: a framework for fitting networks of relationships between latent variables; genomic SEM applies it to genetic data.
- Summary statistics: aggregated per-variant results, not individual-level data. · level: research-level

<details><summary>Original abstract</summary>

Linkage disequilibrium (LD) score regression is a method to estimate SNP heritability and genetic correlation between traits using summary results genome-wide association study (GWAS) data. However, the LD score estimator was derived under the assumption that only direct genetic effects contribute to heritable trait variation. In this manuscript we show that LD score estimators are biased by predictable amounts in the presence of indirect genetic effects. We demonstrate how genomic structural equation modelling can be used to obtain unbiased estimates of the variance components and their standard errors even in the presence of cryptic relatedness. The corollary is that unbiased estimates of the proportion of trait variance due to direct and indirect genetics effects and their covariances can be obtained from marginal summary results GWAS data.

</details>

## Cell and molecular biology

### [Temporal adaptations of neural stem cells drive brain sparing during fetal growth restriction](https://www.biorxiv.org/content/10.64898/2026.12.07.771965v1)
*Zhang, Y.; Serpente, P.; Mau, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.07.771965 v1 · relevance 0.16

- **In one sentence**: In mouse-style maternal malnutrition and hypoxia models of fetal growth restriction, slowed embryonic neurogenesis preserves radial glial neural stem cells, and an Atf4-Ddr2 pathway in these cells is reported to underlie brain sparing and later catch-up neurogenesis.
- **In plain words**: Some babies grow more slowly in the womb, and their brains often still get priority for nutrients and oxygen over the rest of the body. This paper studies that protective shift, called brain sparing, using two experimental models of slowed fetal growth. The authors report that the brain's stem-like cells slow the pace at which they produce new neurons, which keeps more of them in reserve, and that a specific gene chain (Atf4 switching on Ddr2) helps them keep dividing.
- **Why it matters**: Fetal growth restriction affects about one in seven pregnancies, and the text describes brain sparing as a critical adaptive response whose mechanism was unclear. The findings may point to how the developing brain protects itself under stress, though the text does not say whether these results carry over to humans.
- **Background needed**: - Fetal growth restriction: a fetus that grows smaller than expected in the womb.
- Brain sparing: the body redirecting resources so the brain grows relatively well while other organs lag.
- Neurogenesis: the production of new nerve cells during development.
- Radial glia: stem-like cells in the developing brain that both divide to make new cells and guide newborn neurons.
- Atf4: a protein that switches on genes in response to metabolic stress such as low nutrients or low oxygen.
- Ddr2: a cell-surface receptor that the paper reports Atf4 turns on, needed for radial glia to keep proliferating.
- Models: the study used animal experiments (maternal malnutrition and hypoxia), not human patients. · level: research-level

<details><summary>Original abstract</summary>

Fetal growth restriction affects one in seven pregnancies. It is often accompanied by brain sparing - a compensatory redistribution of growth that prioritizes the brain over peripheral organs. This is a critical adaptive response but its underlying mechanisms remain unclear. Here, we examine brain sparing in maternal malnutrition and hypoxia models of fetal growth restriction. In both models, we find that the embryonic tempo of neurogenesis is slowed. This strategy conserves proliferative neural stem cells (radial glia), enabling late-born progeny neurons and glia to catch up during subsequent development. Mechanistically, brain sparing requires induction of Activating Transcription Factor 4 (Atf4) in radial glia. In turn, Atf4 upregulates Discoidin Domain Receptor Tyrosine Kinase 2 (Ddr2), which is critical for sustaining radial glial proliferation and catch-up neurogenesis. These findings identify a molecular mechanism for brain sparing, revealing how neural stem cells temporally adapt to metabolic stress to safeguard the developing brain.

</details>

### [Cryo-EM and cryo-ET reveal organelle-scale spiral filaments of a malaria parasite dynamin-related protein for membrane fission](https://www.biorxiv.org/content/10.64898/2026.12.08.766550v1)
*Riccio, A. A.; Rahman, A.; Bouvette, J. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.08.766550 v1 · relevance 0.14

- **In one sentence**: Structural study showing that the malaria parasite dynamin-related protein PfDyn2 assembles into large spiral filaments, with cryo-EM revealing oligomerization interfaces and cryo-ET showing a rung-offset spiral organization whose diameter matches target organelles, and that it is sufficient for membrane fission.
- **In plain words**: Cells use protein rings and spirals to pinch membranes apart, for example when a compartment splits in two. This paper looks at a protein from the malaria parasite, PfDyn2, and reports that it forms large spiral filaments capable of cutting membranes. The authors used electron microscopy imaging, including 3D images of whole structures inside the cell, to see how the spirals are built and how their width relates to the size of the organelle they act on.
- **Why it matters**: It explains how one family of membrane-splitting proteins can build spirals of different diameters to handle membranes of different sizes, which is a question of basic cell biology. The text does not establish any medical application, so any link to malaria treatment would be speculative.
- **Background needed**: - Membrane fission: splitting one membrane into two, as when a vesicle buds off or an organelle divides.
- Dynamin-related proteins (Drps): a family of proteins that wrap around membrane necks and constrict them, often by assembling into spirals.
- Oligomerization: proteins linking together into larger repeating assemblies.
- Cryo-electron microscopy (cryo-EM): imaging frozen samples with electrons to determine protein atomic structures.
- Cryo-electron tomography (cryo-ET): building 3D images of structures inside frozen cells or samples from tilted 2D views.
- Organelle: a membrane-bound compartment inside a cell, such as a mitochondrion or apicoplast.
- Alpha-helices: spiral-shaped segments of protein chains; the paper reports they reposition as the filament diameter grows. · level: research-level

<details><summary>Original abstract</summary>

Dynamin-related proteins (Drps) catalyze membrane fission in key processes including endocytosis and organelle division, acting at sites ranging from narrow necks of endocytic vesicles to large multi-membrane organelles. However, the structural principles governing how Drps assemble large-diameter filaments for organelle fission remain unknown. Here, we show the malaria parasite Drp, PfDyn2, forms large spiral filaments and is sufficient for fission. A cryo-electron microscopy structure identifies oligomerization interfaces, and comparative analysis suggests that repositioning of -helices is associated with increased diameter. Cryo-electron tomography reveals spiral filaments in a rung-offset organization with diameters comparable to target organelles, with implications for membrane constriction and fission. Together, these findings provide structural insight into how Drps assemble spiral filaments of distinct diameters for fission across membrane substrates of different scales.

</details>

## Immunology and microbiology

### [DHX36 binds abasic sites and prevents cGAS-mediated immune detection](https://www.biorxiv.org/content/10.64898/2026.12.07.771726v1)
*Pandya, P.; Zhang, Y.; Newcomb, E. S. P. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.771726 v1 · relevance 0.11

- **In one sentence**: The paper reports that DNA containing 2'-deoxyuridine (dU) fails to activate cGAS, that the repair enzyme SMUG1 excises dU to create abasic sites, and that the helicase DHX36 recognizes these sites, unwinds the DNA and dampens cGAS-driven interferon signalling.
- **In plain words**: Cells constantly check for stray DNA in the wrong place, because that can signal infection or cancer and trigger an immune alarm. This paper looks at a rare "odd" DNA building block, 2'-deoxyuridine (dU), which can build up in tumour DNA after certain chemotherapy drugs or through normal enzyme activity. The authors found that dU-containing DNA does not set off the alarm, and that a helper protein, DHX36, is involved in keeping it quiet.
- **Why it matters**: If DHX36 is what keeps dU-containing DNA from triggering immunity, blocking it could make some chemotherapy or immunotherapy work better, which is the authors' suggestion. The text only shows these findings and the proposed link; any therapeutic effect would need separate testing that this abstract does not report.
- **Background needed**: - DNA sits in the nucleus normally; DNA found in the cell's cytoplasm is a danger signal.
- cGAS is a sensor protein that detects cytoplasmic DNA and switches on interferon-beta, an antiviral and anti-tumour signal.
- 2'-deoxyuridine (dU) is a "wrong" version of a DNA letter; it can be incorporated during some antimetabolic chemotherapy and by cytidine deaminase enzymes.
- SMUG1 is a repair enzyme that removes dU, leaving an "abasic site" (a gap with no base).
- DHX36 is a helicase, an enzyme that unwinds double-stranded DNA or RNA.
- The paper is laboratory work; the abstract does not describe animal or patient results. · level: research-level

<details><summary>Original abstract</summary>

Cytosolic DNA activates cGAS-dependent innate immune responses, including interferon-{beta} (IFN-{beta}) production, essential for controlling infection and tumor growth. The noncanonical base 2'-deoxyuridine (dU) is prevalent in the cancer genome due to incorporation during antimetabolic chemotherapy and cytidine deaminase activity, yet its impact on immune activation remains unexplored. We show that dU-containing DNA fails to activate cGAS. Instead, dU is excised by SMUG1, generating abasic sites that are recognized by the DHX36 helicase, which unwinds the DNA and antagonizes cGAS activation. Disruption of DHX36 restores immune activation by dU-containing DNA. These findings identify DHX36 as a suppressor of DNA sensing and a potential target to enhance immunotherapy, particularly in the context of dU-inducing chemotherapeutics.

</details>

### [Local and systemic immune responses following challenge with human vaginal bacteria in gnotobiotic and germ-free mice](https://www.biorxiv.org/content/10.64898/2026.12.07.772057v1)
*Mejia, M. E.; Ogilvie, L.; Branthoover, H. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.07.772057 v1 · relevance 0.10

- **In one sentence**: Germ-free and humanized-microbiota mice were challenged with L. crispatus, group B Streptococcus, or Prevotella bivia to compare local vaginal/uterine and systemic splenic immune responses, and to test how well murine models mimic the human vaginal microbiota.
- **In plain words**: The vagina normally hosts bacteria, and a community dominated by Lactobacillus is linked to health, while other mixes can be linked to infection and symptoms. This study asked how the bacteria already living in the vagina shape local and whole-body immune defenses, and how they respond when harmful microbes arrive. The researchers gave mice that had no microbes, or a pre-colonized mouse line, a health-linked Lactobacillus or one of two potentially harmful bacteria, then tracked bacteria and immune cells over time.</plain>
<parameter name="why">It addresses how the vaginal microbiome might influence immunity beyond the vagina itself, including the spleen, which may matter for understanding infection risk. The text reports that the transplanted human communities did not persist in mice, so the work is also a caution about how far these mouse models can stand in for human biology.</parameter>
<parameter name="background">- Germ-free (GF) mice are raised without any microbes, so they show what immunity looks like with no microbial input.
- Humanized mice are germ-free mice given human microbes, used to study how microbes affect the immune system.
- Lactobacillus is a bacterial group usually dominant in a healthy human vagina.
- Group B Streptococcus (GBS) and Prevotella bivia are bacteria that can be pathogens or pathobionts (normally present but capable of causing problems).
- Neutrophils, Siglec-F+ myeloid cells, and splenic B cell subsets are types of immune cells measured in the tissues.
- The abstract is brief, so specific numbers, methods details, and effect sizes are not available here.</parameter>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In the absence of health-associated Lactobacillus, the human vaginal microbiota may comprise diverse communities, often accompanied by pathobiont colonization and symptoms. Yet, how endogenous vaginal microbes shape mucosal immunity at baseline and following pathobiont exposure remains poorly understood. To investigate this, we generated humanized vaginal microbiota mice by colonizing germ-free (GF) mice with pooled human vaginal communities (HVM) or primarily human vaginal Lactobacillus isolates (HVML). Neither model established persistent communities resembling the human vaginal microbiota. We therefore examined how transient microbial exposure influences mucosal and systemic immunity by administering health-associated L. crispatus or the pathobionts group B Streptococcus (GBS) or Prevotella bivia to GF mice or an established humanized microbiota (HMb) mouse line. Bacterial burdens and immune cell populations in vaginal, uterine, and splenic tissues were assessed over time. Following microbial challenge, GF mice exhibited altered vaginal neutrophil dynamics and reduced uterine Siglec-F+ myeloid frequencies compared with HMb mice. Despite transient colonization, vaginal microbial exposure resolved differences in splenic B cell subsets between GF and HMb mice, supporting that mucosal microbial interactions can influence systemic immunity. These findings highlight the limitations of murine models in recapitulating the human vaginal microbiota while also demonstrating their utility for investigating microbiota-driven immune responses.

</details>

## Cancer biology

### [CD40 agonism and epigenetic reprogramming enhance immunotherapy response in high-risk neuroblastoma](https://www.biorxiv.org/content/10.64898/2026.12.07.772100v1)
*Gao, A.; Reinthaler, S. N.; Feils, A. S. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.772100 v1 · relevance 0.05

- **In one sentence**: In mouse models of high-risk neuroblastoma, adding CD40 agonism and two epigenetic drugs (guadecitabine and entinostat) to anti-GD2 immunotherapy improved tumor control and survival, with single-cell and imaging data describing tumor, stromal, and immune remodeling.
- **In plain words**: Neuroblastoma is a childhood cancer that is hard to treat, and some tumors hide from the immune system. This study tested whether a immune-stimulating drug (a CD40 agonist) plus two drugs that reset how genes are switched on and off could help the immune system attack these tumors alongside an existing antibody treatment. In mice, the combination improved tumor control and survival, and the tumors showed more immune-visible markers and a shifted surrounding environment.</plain>
<parameter name="why">Neuroblastoma survival remains poor even with anti-GD2 antibody therapy, so ways to make tumors more visible to the immune system are of clinical interest. The work is preclinical, so it is unclear whether these results will carry over to children; the text does not report human trial data.
- **Background needed**: - Neuroblastoma: a cancer of immature nerve cells that mainly affects young children; high-risk cases often return despite treatment.
- Immunotherapy: treatments that harness the body's immune system; anti-GD2 is an antibody that targets a sugar molecule on neuroblastoma cells.
- CD40 agonist: a drug that activates immune cells (such as antigen-presenting cells) to help them alert T-cells.
- Epigenetics: chemical marks on DNA and its packaging that control gene activity without changing the DNA sequence. DNA methyltransferase and histone deacetylase inhibitors are drugs that remove some of these marks.
- MHC-I: molecules on cell surfaces that display fragments of proteins so T-cells can recognize and kill cells.
- Syngeneic models: mice with immune systems matched to the implanted tumor, allowing study of immune responses.
- Single-cell transcriptomics: measuring gene activity in individual cells to map cell types and states. · level: research-level

<details><summary>Original abstract</summary>

High-risk neuroblastoma remains a leading cause of pediatric cancer mortality despite anti-GD2 immunotherapy, owing in part to poor immunogenicity, defective antigen presentation, and an immunosuppressive tumor microenvironment. Here, we investigated whether CD40 agonism and epigenetic reprogramming could overcome mechanisms of immune resistance in high-risk neuroblastoma. In syngeneic flank and orthotopic high-risk neuroblastoma models, CD40 agonism augmented the antitumor activity of anti-GD2 therapy, while the addition of the DNA methyltransferase inhibitor guadecitabine and the histone deacetylase inhibitor entinostat further improved tumor control and survival. These epigenetic modifier inhibitors restored tumor expression of antigen-processing machinery and MHC-I in murine and human neuroblastoma models, consistent with reversal of immune-evasion programs. Single-cell transcriptomics, ex vivo live-tissue metabolic imaging, and flow cytometric analyses revealed extensive remodeling of tumor, stromal, and immune compartments, including shifts in tumor-cell states, fibroblast composition, extracellular matrix organization, and myeloid-cell activation programs. These changes were accompanied by broad metabolic reprogramming and preceded the delayed accumulation activated, cytotoxic CD8+ T-cells required for therapeutic efficacy. Collectively, these findings identify epigenetic reprogramming as a strategy that restores tumor immunogenicity and promotes coordinated remodeling of the tumor microenvironment, thereby enabling effective anti-GD2/CD40-based immunotherapy in high-risk neuroblastoma.

</details>

### [Patient-derived neuroendocrine tumour organoids reveal apoptotic vulnerabilities targeted by Cabozantinib and Pelcitoclax](https://www.biorxiv.org/content/10.64898/2026.12.08.769866v1)
*Wang, Z. Z.; Kale, J.; Kulathunga, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.08.769866 v1 · relevance 0.05

- **In one sentence**: Patient-derived organoids from gastroenteropancreatic neuroendocrine tumours show intact apoptosis (programmed cell death) and respond to the BH3-mimetic Pelcitoclax, which works synergistically with Cabozantinib, with Cabozantinib shown to lower the apoptotic threshold via MAPK/ERK suppression and BIM upregulation.
- **In plain words**: Slow-growing hormone-producing tumours in the gut and pancreas are hard to shrink with current drugs, partly because there are few realistic laboratory models of them. The researchers grew small 3D tissue cultures ("organoids") from patient tumours and screened many drugs on them. They found the tumour cells can still be pushed into self-destruct mode, and that combining Cabozantinib with Pelcitoclax triggered strong cell death in these cultures.
- **Why it matters**: Low-grade neuroendocrine tumours are slow and often resist shrinking, so a new drug combination that exploits a cell-death weakness could matter if it holds up in patients. The paper itself frames the results as grounds for future clinical studies; it reports laboratory findings only, so clinical benefit is not yet shown.
- **Background needed**: - Neuroendocrine tumours (NETs): slow-growing tumours arising from hormone-producing cells, here in the gut, pancreas and related sites.
- Organoids: small 3D clusters of cells grown in the lab from a patient's own tumour, used as stand-ins for testing drugs.
- Apoptosis: programmed self-destruction of a cell; cancers often evade it.
- BH3-mimetics: drugs that block proteins that protect cells from apoptosis, nudging cancer cells to die.
- BIM: a pro-apoptotic protein that promotes cell death.
- MAPK/ERK: a growth-signalling pathway inside cells that, when active, tends to promote survival and proliferation.
- Cabozantinib: an approved multi-target cancer drug; Pelcitoclax: a BH3-mimetic described as clinically well tolerated.
- Synergy: the two drugs together work better than either alone. · level: research-level

<details><summary>Original abstract</summary>

Regression of low-grade, well-differentiated gastroenteropancreatic neuroendocrine tumours (GEP-NETs) remains challenging with current therapies, and therapeutic advancements have been hindered by a lack of robust preclinical models. Here, we established a large-scale, reproducible platform for generating GEP-NET patient-derived organoids (PDOs) that faithfully retain neuroendocrine marker expression and low proliferation rate. Functional drug screening revealed that GEP-NET PDOs are apoptosis-competent and sensitive to BH3-mimetics. Pelcitoclax, a clinically well-tolerated BH3-mimetic, synergised with the standard-of-care agent Cabozantinib to induce robust apoptosis in GEP-NET PDOs. Mechanistically, we show that Cabozantinib lowers the apoptotic threshold of NETs by suppression of MAPK/ERK signalling and upregulation of the BH3-only, pro-apoptotic protein BIM. Together, our findings highlight a novel therapeutic vulnerability of low-grade, well-differentiated GEP-NETs, prompting future clinical studies of combination regimens involving BH3-mimetics.

</details>

## Ecology and evolution

### [Contingency, parallelism, and polygenic adaptation underlie insecticide resistance in laboratory Drosophila populations](https://www.biorxiv.org/content/10.64898/2026.12.08.772266v1)
*Darwin, L. J.; Brown, C. P.; Lemieux, F. A. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772266 v1 · relevance 0.11

- **In one sentence**: Experimental evolution in replicate Drosophila population pairs under insecticide or control conditions, tracked by whole-genome sequencing and expression, to test how population history shapes polygenic adaptation.
- **In plain words**: Researchers wanted to know whether fruit fly populations that start from the same place but split apart and diverge will adapt to the same poison in the same genetic ways. They kept 12 pairs of large fly populations under either insecticide pressure or no pressure for 60 generations, and sequenced their genomes at intermediate points. They found that most adaptation came from partial selective sweeps (where a beneficial version of a gene rises in frequency but does not take over completely), that many of these depended on each population's history, and that several related detoxification genes showed changed activity.
- **Why it matters**: The work speaks to a central question in evolution: how much a population's past determines its future adaptive path, even when the selective pressure is the same. The text does not say how far the findings extend beyond these laboratory flies, so its wider relevance to pest resistance in the field is unclear from this abstract alone.
- **Background needed**: - Experimental evolution: populations are kept in the lab under a chosen pressure and watched over many generations.
- Selective sweep: a beneficial genetic variant spreads through a population, pulling nearby DNA along with it. A partial sweep means it has not yet reached fixation.
- Polygenic adaptation: a trait changes through many genes, each with a small effect, rather than one gene.
- Historical contingency: outcomes depend on the particular sequence of past events, not only on the current conditions.
- Parallel evolution: independent populations arrive at the same genetic changes.
- Paralogous genes: genes that arose by duplication within the same genome and may share related functions, such as detoxification.
- Standing variation: genetic differences already present in a population before selection begins. · level: research-level

<details><summary>Original abstract</summary>

Adaptive evolution fundamentally depends on the genetic architecture of the trait under selection and the genetic variation available within a population. Accordingly, our understanding of the genetic basis of adaptation now spans a wide spectrum, from selective sweeps at a few independent loci to coordinated polygenic shifts across many. How this process unfolds across recently diverged populations is complicated by their unique demographic histories that form the genetic landscape from which evolution proceeds. Here, we use experimental evolution of increasingly divergent replicate populations of Drosophila to characterize the role of historical contingency in polygenic adaptation. Twelve pairs of large experimental populations, which shared a defined history of population splitting, were exposed to either control or insecticide selection and whole-genome sequenced at intermediate time points over 60 generations of evolution. We show that partial selective sweeps were the dominant mode of evolution and were contingent on a population's history, though many additional sweeps were parallel across diverged populations. Additionally, associated changes in gene expression implicated several paralogous detoxification genes in the evolution of insecticide resistance. Our results highlight how functional redundancy among genes and differences in standing variation create opportunity for historical contingency. This work more broadly contributes to our understanding of the genetic response to directional selection across closely related, but divergent populations and the factors that contribute to differences in their adaptive outcome.

</details>

### [Detecting constraints on mammalian gene order with a neutral model of genome evolution](https://www.biorxiv.org/content/10.64898/2026.12.08.772239v1)
*Moffett, A. S.; Di Pierro, M.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.08.772239 v1 · relevance 0.10

- **In one sentence**: The paper introduces SASQUATCH, a method that uses a branch-dependent correlated breakage neutral model of gene order evolution, fit to microsynteny block sizes, to flag gene blocks that may be constrained in therian (placental and marsupial) mammal genomes, using human and possum comparisons.
- **In plain words**: Genes sit in an order along chromosomes, and over millions of years that order gets shuffled by rearrangements. This paper asks which stretches of genes have been kept in order more than chance alone would predict, which would suggest natural selection is preserving them. The authors built a statistical model of how gene order should change if it were not under selection, then looked for blocks in human and possum genomes that deviate from it.
- **Why it matters**: The authors report that most gene order change in mammals looks neutral, while a set of candidate blocks may be under purifying selection, which would point to parts of the ancestral mammal genome worth studying. The text also says the constrained blocks have shorter gaps between genes, more conserved genes, and more co-expression, but it does not show how strong these links are or how the candidates were validated, so the significance remains to be judged.
- **Background needed**: - Synteny: genes that lie in the same order on chromosomes in two species.
- Microsynteny block: a short run of such conserved-order genes.
- Gene order evolution: changes in gene arrangement caused by chromosome breaks and rearrangements.
- Neutral model: a baseline prediction of change assuming natural selection plays no role.
- Purifying selection: natural selection that removes changes harmful to function, keeping a feature conserved.
- Therian mammals: placental and marsupial mammals (possum is a marsupial, human a placental).
- Gene co-expression: genes switched on together in similar tissues or conditions.
- Phylogenetics: reconstructing evolutionary relationships among species. · level: research-level

<details><summary>Original abstract</summary>

We present a method, called SASQUATCH, which detects potential evolutionary constraints on gene order from comparative analyses of genomes. SASQUATCH relies on an analytical neutral model of gene order evolution, the branch-dependent correlated breakage model (CBM), which we develop here, fit to microsynteny block size distributions. SASQUATCH then detects deviations from the expected behavior under the neutral CBM to identify evolutionary constraints on gene order. Among microsynteny blocks between human and possum, we identify candidate blocks of genes that may be under evolutionary constraint throughout all therian mammals. As compared with unconstrained gene blocks, constrained gene blocks have shorter inter-gene distances, a higher degree of gene conservation, and a higher degree of gene co-expression. Our results are consistent with previous reports that gene order evolution in mammals is mostly neutral, while predicting regions of the ancestral mammalian genome that may be under purifying selection for their gene order. The branch-dependent CBM and SASQUATCH provide powerful tools to study many other aspects of genome evolution and gene-order based phylogenetics.

</details>

## Plant biology

### [Genotype-dependent differential chromatin accessibility and gene expression under salinity stress in chickpea](https://www.biorxiv.org/content/10.64898/2026.12.08.772170v1)
*Singh, S.; Garg, R.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772170 v1 · relevance 0.16

- **In one sentence**: ATAC-seq mapping of open chromatin, combined with gene expression and activating histone marks, compares salt-sensitive and salt-tolerant chickpea genotypes under control and salinity conditions.
- **In plain words**: Salt in soil harms crops, and some varieties of the same plant cope with it better than others. This study compared a salt-sensitive and a salt-tolerant chickpea variety, looking at which parts of their DNA are "open" (easy for the cell's machinery to read) with and without salt stress. The authors linked those open regions to which genes were switched on, and found a few candidate genes tied to root growth, transport, cell wall changes and detoxification.
- **Why it matters**: Chickpea is an important food crop, and salinity is one of the main limits on its yield, so knowing why some varieties tolerate salt better could inform breeding. The text names candidate genes but does not show that they cause tolerance, so these are leads rather than established mechanisms.
- **Background needed**: - Chromatin: DNA wrapped around proteins; how tightly it is packed affects whether genes can be read.
- Chromatin accessibility: how open a region is; ATAC-seq is a sequencing method that maps open regions genome-wide.
- Histone marks: chemical tags on the proteins DNA wraps around; "activating" marks are generally linked to active genes.
- Gene expression: how much a gene's RNA is produced, used here to see which genes respond to salt.
- Genotype: the specific genetic variety of a plant; comparing genotypes shows which differences matter.
- Abiotic stress: non-living stress such as salt, drought or heat. · level: research-level

<details><summary>Original abstract</summary>

Upon exposure to abiotic stresses plants induce stress responses which in turn confers tolerance and better chances of survival. Within the same species, these responses can vary among different genotypes making them either susceptible or resilient to the stress conditions. Chickpea is one of the major crop plant whose growth and yield is impacted by various biotic or abiotic stresses with salinity being one of the major contributors. In this study, we selected salt-sensitive and salt-tolerant genotypes to understand the molecular mechanisms underlying salinity stress responses and the difference between the two genotypes that might contribute towards the differential response to salinity stress. We performed ATAC-seq to identify genome-wide accessible regions in both genotypes under control as well as salt-stressed conditions followed by integration with gene expression data to observe the role of regulatory elements in gene expression. We have also associated activating histone marks to investigate their association with accessible chromatin regions in the two genotypes under control and salt-stress conditions. The analyses identified few candidate genes associated with root growth, transporter activity, cell wall remodelling and detoxification processes that highlight the genotype-dependent stress responses in chickpea.

</details>

### [Thermal acclimation sustains photosynthesis in cotton through increased carboxylation capacity per unit Rubisco under low water availability](https://www.biorxiv.org/content/10.64898/2026.12.08.772465v1)
*Devkota, P.; Smith, N.; van Gestel, N.* · `plant biology` · bioRxiv doi:10.64898/2026.12.08.772465 v1 · relevance 0.08

- **In one sentence**: In two cotton species grown at two temperatures and two water levels, high growth temperature raised the thermal optimum of photosynthesis and increased Rubisco carboxylation capacity per unit of Rubisco without adding Rubisco, while low water altered the temperature response of Vcmax and shifted RCA isoform expression in Upland cotton only.
- **In plain words**: Heat and drought often arrive together, and this study asks how cotton plants adjust their leaf chemistry to keep making sugar from sunlight when it is hot. The researchers grew two cotton species (Pima and Upland) under warm and hot conditions and with well-watered or dry soil, then measured how fast their leaves photosynthesize at different temperatures. Plants grown hot kept photosynthesis at a steady level by making their existing main carbon-fixing enzyme work harder, rather than by making more of it.
- **Why it matters**: Photosynthesis is a major limit on crop yield under heat and drought, so understanding how plants acclimate at the enzyme level is useful for crop breeding. The text reports that the acclimation depends on the enzyme's efficiency rather than its amount, and that the two species differed in how they regulated the RCA helper protein under water limitation. Whether these findings hold in field crops or other species is not addressed in the text.
- **Background needed**: - Photosynthesis: the process by which plants turn light, water and carbon dioxide into sugar.
- Rubisco: the main enzyme that captures carbon dioxide in photosynthesis; it is often the most abundant protein in leaves.
- Vcmax and Jmax: measures of how fast Rubisco can fix carbon and how fast the light-driven electron transport can supply energy, both standardized to 25 °C.
- Thermal optimum: the temperature at which a process runs fastest; thermal acclimation is the shift of this optimum after growing at a different temperature.
- Rubisco activase (RCA): a helper protein that keeps Rubisco active; the text names two isoforms, RCA-alpha and RCA-beta.
- Field capacity: the amount of water soil holds after drainage; 40% means drier soil than 80%.
- Pima and Upland: two cultivated cotton species (Gossypium barbadense and G. hirsutum). · level: research-level

<details><summary>Original abstract</summary>

High temperature and low water availability frequently co-occur, yet how they jointly shape the biochemical basis of photosynthetic thermal acclimation is poorly studied. We grew Pima (Gossypium barbadense) and Upland (G. hirsutum) cotton at two growth temperatures (32/24 and 40/32 {degrees}C, day/night) and two water levels (80% and 40% field capacity), and measured temperature responses of light-saturated photosynthesis (Asat), maximum Rubisco carboxylation (Vcmax) and electron transport (Jmax) rates, together with Rubisco content and Rubisco activase (RCA) isoform expression. High growth temperature raised the thermal optimum of Asat by 1.3 {degrees}C and maintained Asat at growth temperature. Vcmax25 and Jmax25 increased by 49% and 40% without any change in Rubisco content, so apparent carboxylation capacity per unit Rubisco increased, while RCA- expression decreased 2.7-fold. Low water availability did not reduce Vcmax25 or Jmax25, but it constrained the upward shift in the thermal optimum of Vcmax and reduced Rubisco content only in plants grown at low temperature. Under low water availability, Upland shifted RCA expression from RCA- towards RCA-{beta}, whereas Pima did not. Thermal acclimation in cotton therefore relies on greater carboxylation capacity per unit Rubisco rather than greater Rubisco investment, with species-specific RCA regulation under water limitation.

</details>

## Bioengineering and synthetic biology

### [Inert decoy lipid nanoparticles for safer RNA therapies](https://www.biorxiv.org/content/10.64898/2026.12.08.772329v1)
*Patel, S. K.; Kim, D. M.; Chakraborty, K. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.08.772329 v1 · relevance 0.15

- **In one sentence**: The paper proposes DIVERT, which co-administers empty ("cargo-free") lipid nanoparticles with mRNA-loaded LNPs to divert the mRNA particles from liver Kupffer cells toward hepatocytes, reporting higher protein production and gene editing without added liver toxicity in mouse-scale models described in the text.
- **In plain words**: Tiny fat-based particles that carry messenger RNA (the instructions cells use to make proteins) are a leading way to deliver gene therapies, but at effective doses they can strain the liver. This paper tests adding empty decoy particles alongside the loaded ones, so that liver immune cells called Kupffer cells take up the decoys instead of the active particles, which then reach the liver cells that actually make the protein. The authors report that this shift raised protein output and gene editing efficiency without extra liver damage.
- **Why it matters**: Liver side effects are a known limit on RNA-particle therapies, so a way to raise effectiveness without raising toxicity could matter if it holds up. The text reports only the authors' own findings; how well it works in other animals, people, or other organs is not addressed in the excerpt.
- **Background needed**: - Lipid nanoparticles (LNPs): tiny oily spheres that package RNA and carry it into cells.
- mRNA: a temporary genetic message that tells cells to build a specific protein.
- Hepatocytes: the main functional cells of the liver, the intended target.
- Kupffer cells: liver-resident immune cells that engulf foreign particles; their uptake reduces delivery and can trigger inflammation.
- Transaminases: liver enzymes whose blood levels rise when liver cells are injured; used as a marker of liver toxicity.
- Ionizable lipid: a fat component that helps the particle release its cargo inside cells; excess is linked to cell toxicity.
- Protein corona: proteins that coat a particle in the bloodstream and influence where it goes.
- Cas9: a gene-editing enzyme used to cut DNA at a targeted site. · level: research-level

<details><summary>Original abstract</summary>

Given the central role the liver plays in several biological processes, gene therapies targeting the liver have emerged over the past decade as a promising modality to treat conditions ranging from cardiovascular disease to metabolic disorders. Several nanomedicine approaches have been developed to deliver these gene therapies to the liver parenchyma, hepatocytes, in vivo. Amongst those approaches, mRNA-loaded lipid nanoparticles (mRNA-LNPs) have seen the most clinical adoption in recent years. However, mRNA-LNPs are not without toxicity concerns. In several early-stage clinical studies, doses that achieve therapeutic efficacy are often associated with elevations in hepatic transaminases, sometimes resulting in dose-limiting toxicities and limiting clinical translation. This hepatotoxicity is caused, in part, by the rapid sequestration of mRNA-LNPs by Kupffer cells, liver-resident phagocytes that produce inflammatory responses and reduce the delivery of gene therapies to hepatocytes. While some approaches have been proposed to enable the evasion of these phagocytes and thereby improve on-target efficacy, they require high doses, act systemically, or produce modest improvements in hepatocyte delivery. Therefore, there exists a need for more effective strategies to shift mRNA-LNPs away from Kupffer cells and towards hepatocytes without eliciting additional toxicity. Here, we present Decoy Inert Vehicles for Enhanced RNA Translation (DIVERT), a strategy involving the co-administration of cargo-free lipid nanoparticles alongside mRNA-loaded LNPs to improve the efficacy of hepatocyte-directed gene therapies without additional toxicity. First, we identify an optimized decoy nanoparticle formulation (DIVERT-NP) with a reduced amount of ionizable lipid as compared to its mRNA-loaded counterpart. DIVERT-NP is designed to effectively compete with mRNA-LNPs for cellular uptake in vivo without driving endosomal escape, a precursor of LNP-associated cytotoxicity. Next, we demonstrate that co-administration of DIVERT-NP rapidly shifts mRNA-LNP from Kupffer cells to hepatocyte populations and improves hepatic protein production through near-quantitative competition for uptake. We further demonstrate that effective redistribution of mRNA-LNP by DIVERT correlates with the maintenance of a protein corona profile, specifically the presence of opsonins and apolipoproteins, comparable to its mRNA-LNP counterpart. Finally, we demonstrate that this approach can double the production of secreted protein in a model of protein replacement therapy and can increase the gene editing efficiency of a Cas9-based therapy by more than double without additional hepatotoxicity. We present DIVERT-NP co-administration as a safe and generalizable approach to improve the efficacy of mRNA-LNP for gene therapies without additional hepatotoxicity, thereby decoupling toxicity and efficacy of mRNA-LNPs.

</details>

### [Engineering a generalist biosensor for medium-chain oleochemicals](https://www.biorxiv.org/content/10.64898/2026.12.07.771908v1)
*Talla, P.; Zhao, N. N.; Stoler, E. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.07.771908 v1 · relevance 0.10

- **In one sentence**: The paper engineers a machine-learning-guided variant of the Neisseria gonorrhoeae repressor MtrR into a genetically encoded biosensor (MtrR-FAT) that responds to a broad range of C7–C12 medium-chain fatty alcohols, C8–C11 diols, C8–C12 fatty acids, and several acyclic monoterpene alcohols in E. coli.
- **In plain words**: Industrially useful chemicals such as lubricants, fuels and cosmetic ingredients are often made by microbes, but it is hard to tell quickly which microbes produce the right chain length of molecule, because measuring each product is slow. The authors took a bacterial protein that normally switches genes on or off in response to certain drugs and tuned it, with machine-learning guidance, so that it reacts to these medium-chain molecules inside E. coli. The reported result is a sensor that gives a measurable signal to nonanoic acid at around 10 micromolar and responds to many related molecules.
- **Why it matters**: A cheap, fast, cell-based readout could let researchers screen many microbial strains for oleochemical production instead of relying on slow chromatography, which may speed up sustainable bio-based manufacturing. The text does not report how this performs in production strains or at industrial scale, so practical impact remains to be shown.
- **Background needed**: - Oleochemicals: chemicals derived from fats and oils or made from similar building blocks, used in lubricants, fuels, and cosmetics.
- Medium-chain: molecules with a carbon backbone of roughly 6 to 12 carbons; chain length affects how a molecule behaves.
- Fatty acids, fatty alcohols, diols: families of carbon chains with a acid group, an alcohol group, or two alcohol groups, respectively.
- Biosensor: a genetically engineered cell component that produces a readable signal (often light or fluorescence) when it detects a target molecule.
- Transcriptional repressor: a protein that blocks gene expression until it binds a specific molecule, which then releases the block.
- Dynamic range and limit of detection: how strongly the signal changes across concentrations, and the lowest concentration reliably detected.
- Chromatography: a standard lab method for separating and measuring chemicals, accurate but slow.
- Machine learning-guided design: using computational models trained on experimental data to choose which protein variants to build and test. · level: research-level

<details><summary>Original abstract</summary>

Medium-chain oleochemicals compose a multibillion-dollar industry of lubricants, fuels, and cosmetics among others, but their sustainable biosynthesis is limited by poor chain-length selectivity and the slow chromatographic measurements needed to quantify products. Genetically-encoded biosensors could relieve this bottleneck, yet none have been reported for medium-chain fatty alcohols or diols. Here, we identify that the multidrug repressor MtrR from Neisseria gonorrhoeae is responsive to medium-chain fatty acids in Escherichia coli. Using machine learning-guided design, we engineer a variant (MtrR-FAT) with a dynamic range over 40-fold and a limit of detection of ~10 uM for nonanoic acid. A systematic analysis of chemical selectivity reveals that MtrR-FAT is broadly responsive to C7-C12 fatty alcohols, C8-C11 diols, and C8-C12 fatty acids, as well as the acyclic monoterpene alcohols geraniol, citronellol, and nerol. MtrR represents a versatile scaffold for genetically-encoded measurement of diverse medium-chain oleochemicals.

</details>

## Mathematical biology (arXiv)

### [Beyond homogeneous mixing: saturation and shielding in epidemic models](https://arxiv.org/abs/2612.16652)
*Juan C. Negro, Guillermo Abramson* · `q-bio.PE` · arXiv:2612.16652v1 · relevance 0.16

- **In one sentence**: The paper proposes two nonlinear modifications of the standard bilinear incidence term in low-dimensional epidemic models (saturation of accessible susceptibles and shielding within an expanding infected domain), analysing them in an SI model with logistic growth and then in an SEIF model with environmental transmission.
- **In plain words**: Standard disease models assume that everyone mixes with everyone equally, which is often unrealistic. This paper tries to capture some effects of uneven contact, such as an infected person only being able to reach a limited number of susceptible people, without adding maps or networks to the model. The authors compare three versions of the model and report that the saturation version can produce sustained oscillations where the other two settle into a steady endemic level.
- **Why it matters**: Simple models that stay low-dimensional are easy to analyse and fit, so modifications that mimic spatial or network effects could be useful. The text reports only analytical comparisons of thresholds, stability and oscillations, with no data or real-world validation shown, so its practical relevance is unclear from this text alone.
- **Background needed**: - Epidemic models often split a population into compartments such as susceptible (S), infected (I), exposed (E) and so on.
- The "incidence term" is the rate at which new infections occur; the classic "bilinear" form is proportional to the product of susceptible and infected numbers, which assumes homogeneous mixing.
- "Invasion threshold" (basic reproduction number) is the level of transmission needed for an outbreak to grow.
- An "endemic equilibrium" is a steady state where the disease persists at a constant level.
- A Hopf bifurcation is a point where a steady state gives way to sustained oscillations as a parameter changes.
- Logistic growth means population growth slows as it approaches a carrying capacity. · level: research-level

<details><summary>Original abstract</summary>

We investigate how departures from the homogeneous-mixing assumption can be incorporated into low-dimensional epidemic models without introducing explicit spatial or network structure. We propose two modifications of the classical bilinear contagion term that represent complementary mechanisms limiting disease transmission: saturation of the susceptible population effectively accessible to each infected individual, and shielding of infected individuals within an expanding infected domain. Both mechanisms recover the standard incidence term for small populations while departing from it at larger population sizes. We first analyse these extensions in a simple SI model with logistic population growth. The three models share a common locus of endemic equilibria, but differ in their invasion thresholds, equilibrium stability, and dependence of prevalence on the transmission parameter. In particular, the saturation model exhibits a Hopf bifurcation and sustained oscillations in a parameter regime where the well-mixed and shielding models approach stable endemic equilibria. We then apply the same ideas to a more detailed SEIF model that includes environmental transmission. These results illustrate how phenomenological nonlinear incidence functions can alter epidemic dynamics while retaining a low-dimensional mean-field description.

</details>

### [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
*Jingfeng Pan, Manuel Sch\"urch, Guoye Guan* · `q-bio.QM` · arXiv:2612.15808v1 · relevance 0.10

- **In one sentence**: Frozen embeddings from a pretrained multimodal LLM (Gemma 3 4B), fed text-serialized cell size, age and reporter gene expression (plus optional cell images), are used with lightweight predictors to forecast fate, division timing and future measurements in C. elegans embryo cells, benchmarked against conventional baselines.
- **In plain words**: This paper asks whether a general-purpose AI language model, which normally reads text and images, can predict what individual cells will do as a worm embryo develops. The researchers turned each cell's recent history (its size, age and gene activity signal) into a text description, optionally added a picture of the cell, and trained small predictors on top of the model's internal representations. The model did about as well as the best standard methods, with fate accuracy of 73.9% against 73.0% for the baseline, and adding an image raised fate accuracy to 79.3%.
- **Why it matters**: It is a modest, measured result: the model roughly matches conventional baselines rather than clearly beating them, and it rests on one wild-type embryo and five data splits. It may matter as a benchmark for whether language models can be used for cell-level developmental prediction with text and images through one interface, but the text does not show broader value beyond this setting.
- **Background needed**: - C. elegans is a tiny roundworm widely used in developmental biology; its embryo has a well-mapped, reproducible cell lineage.
- Time-lapse microscopy records individual cells over time, including size, age, division timing and fluorescent "reporter" signals that show gene expression.
- A cell's "fate" is the type of cell it will become; here it is treated as one of seven classes.
- A multimodal large language model accepts both text and images; "frozen embeddings" means the model's weights are not retrained, and its internal numerical summaries are fed to simple predictors.
- Baselines are conventional, non-language-model prediction methods used for comparison.
- Mean absolute error measures the average size of prediction misses, here in time points. · level: intermediate

<details><summary>Original abstract</summary>

Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using cell-resolved time-lapse data from one wild-type embryo and five cell-level train-test splits, we evaluated prediction of terminal fate, time to division and future measurements. Given the same measurements, CellDev-LLM performed comparably to the best conventional baselines: averaged over the five splits, its seven-class fate accuracy was 73.9% (baseline, 73.0%) and its mean absolute error for time to division was 5.50 time points (baseline, 5.55). Adding a segmented image raised fate accuracy to 79.3%. For both tasks, adding cell size and age to gene expression and lengthening the input window improved performance. Together, these tasks and matched baselines provide a benchmark for cell-level developmental prediction with multimodal large language models, in which text and images enter through a single input interface.

</details>

## Epidemiology

### [Recombinant zoster vaccine and the risk of epilepsy in older adults](https://www.medrxiv.org/content/10.64898/2026.12.09.26369918v1)
*Schmick, A.; Schubert, K.-M.; Stattmann, M. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.09.26369918 v1 · relevance 0.16

- **In one sentence**: A US electronic health record cohort study comparing seven-year epilepsy incidence in adults aged 60 and older who received the recombinant versus the live zoster vaccine, using the 2017 vaccine transition as a natural experiment.
- **In plain words**: Shingles vaccines changed in the US in 2017, when a newer non-live version replaced the older live one. This study looked at medical records of older adults to see whether people who got the newer shot were less likely to later be diagnosed with epilepsy, a condition of recurring seizures. They found about a 12% lower chance of a new epilepsy diagnosis over seven years.
- **Why it matters**: If confirmed, an association between a common vaccine and lower epilepsy risk would be a notable public-health question, since late-onset epilepsy is common in older people. The authors themselves say the result needs confirmation in prospective studies, and the text notes that part of the difference may come from the comparison year rather than the vaccine itself.
- **Background needed**: - Shingles (herpes zoster) is a painful rash caused by the chickenpox virus; vaccines prevent it.
- The older zoster vaccine was live (contains weakened virus); the recombinant one is non-live and was introduced in the US in 2017.
- Epilepsy is a tendency to have repeated seizures; late-onset epilepsy begins in older adults and is linked to dementia and cardiovascular disease.
- "Hazard" here means the rate at which new diagnoses occur over time; a 12% lower hazard means fewer new diagnoses among recipients.
- Observational electronic health record studies can show associations but cannot prove that the vaccine causes the difference.
- Sensitivity analyses test whether results hold under different assumptions; here some results weakened. · level: research-level

<details><summary>Original abstract</summary>

The United States replaced the live zoster vaccine with the recombinant vaccine in 2017. Natural experiments of this transition have associated the recombinant vaccine with less dementia and cardiovascular disease, both risk factors for late-onset epilepsy. Using US electronic health records, we compare seven-year epilepsy incidence between adults aged [&ge;]60 years vaccinated with the recombinant vaccine in its first season and matched adults vaccinated with the live vaccine a year earlier. Recipients of the recombinant vaccine had a 12% lower hazard of a new epilepsy diagnosis. Sensitivity analyses addressing vaccine coding, calendar trends and early-vaccinee selection pointed in the same direction, although the association attenuated in some. Two live-vaccine seasons also differed by a similar margin, so part of this difference may reflect the reference season. These findings suggest that the recombinant vaccine may protect against epilepsy, by reducing risk factors or modulating epileptogenesis, which needs confirmation in prospective studies.

</details>

### [Modelling RSV transmission dynamics and impact of immunisation in the tropical north of Western Australia](https://www.medrxiv.org/content/10.64898/2026.12.07.26369904v1)
*Giannini, F.; Hogan, A. B.; Taye, B. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.07.26369904 v1 · relevance 0.06

- **In one sentence**: An age-structured transmission model calibrated to linked hospitalisation data estimates how maternal RSVpreF vaccination plus nirsevimab would reduce RSV hospitalisations in young children in tropical northern Western Australia under different seasonal scenarios.
- **In plain words**: Respiratory syncytial virus (RSV) is a common virus that sends many young children to hospital each year. This study uses a computer simulation, fitted to hospital records from northern Western Australia, to estimate how well Australia's new infant protection program (a vaccine given to pregnant mothers and an antibody injection, nirsevimab, given to babies) would work when the timing and size of local outbreaks vary.
- **Why it matters**: Tropical regions do not follow the winter RSV pattern seen in temperate areas, so national-style planning may not fit them. The paper gives region-specific estimates and a framework that could guide future evaluations in similar settings; its conclusions depend on modelling assumptions and scenarios rather than observed program outcomes.
- **Background needed**: - RSV is a common respiratory virus that is a leading cause of hospital admission in infants.
- Maternal RSVpreF vaccine: a vaccine given in pregnancy so the baby receives protective antibodies.
- Nirsevimab: a long-acting antibody injected into infants to protect them during RSV season.
- Transmission model: a computer simulation of how an infection spreads through age groups over time, calibrated (adjusted) so its output matches past data.
- Scenario analysis: testing the model under different assumptions, such as low, average or high seasonal activity.
- Tropical northern WA has less predictable RSV timing than temperate southern regions, where epidemics usually peak in winter. · level: research-level

<details><summary>Original abstract</summary>

Introduction Respiratory syncytial virus (RSV) activity in tropical northern Western Australia (WA) exhibits less predictable seasonality than in temperate regions where epidemics typically coincide with winter. Variability in epidemic timing and magnitude presents challenges for the design and evaluation of RSV prevention programs. Since 2025, Australia has implemented a hybrid RSV infant immunisation program comprising maternal RSVpreF vaccination and nirsevimab. In WA, nirsevimab is available year-round in the Kimberley and Pilbara to align with local RSV epidemiology. Methods We developed an age-structured dynamic transmission model calibrated to RSV-hospitalisation time series derived from linked administrative data for children under 5 years in northern WA. The model was stratified to account for the higher disease burden experienced by Aboriginal and/or Torres Strait Islander children. Using observed 2025/2026 coverage of RSVpreF and nirsevimab, we evaluated program impact under alternative assumptions regarding the timing and magnitude of seasonal RSV activity. Results Although annual epidemics occur in tropical northern WA, there is substantial variability in timing and magnitude. Under an average seasonal assumption, the model predicted a 45-49% reduction in RSV-hospitalisations in infants <3 months, and an approximately 25% reduction in 3-to-6-month olds. The predicted reduction in hospitalisations of infants aged <3 months decreased to 35-39% under the assumption of low-seasonality, and increased to 62-65% when high-seasonality was assumed. Slight seasonality in nirsevimab uptake resulted in greater reductions in hospitalisations when epidemic peaks occurred later in the year. Conclusion Scenario analysis supports the use of a year-round infant RSV immunisation program in northern WA. However, program benefits are likely to vary yearly depending on the timing and intensity of epidemics, and some older infants may be unprotected when first exposed to peak RSV activity. This study provides region-specific evidence to inform RSV prevention planning and a framework for future evaluations in similar settings.

</details>

## Infectious diseases

### [Effectiveness of typhoid conjugate vaccine among children after national introduction in Malawi: a test-negative design study](https://www.medrxiv.org/content/10.64898/2026.12.09.26370017v1)
*Patel, P. D.; Driscoll, A. J.; Liang, Y. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370017 v1 · relevance 0.09

- **In one sentence**: A test-negative case-control study estimating single-dose typhoid conjugate vaccine effectiveness against blood-culture-confirmed typhoid in children after national rollout in Blantyre, Malawi (2023–2025).
- **In plain words**: Typhoid is a serious fever caused by the bacterium Salmonella Typhi, and a newer vaccine has been rolled out in Malawi. This study asked whether children who had one dose were protected in real-world conditions, by comparing children with confirmed typhoid to children with fever who did not have it. One dose was linked to about 59% lower odds of typhoid in the main analysis.
- **Why it matters**: Most earlier vaccine evidence came from controlled trials, so real-world estimates from sub-Saharan Africa, where typhoid burden is high, help show whether the vaccine works once it is delivered through routine and campaign programmes. The estimate is wide (roughly 15% to 80%) and based on only 37 confirmed cases, so it should be read as useful but imprecise.
- **Background needed**: - Typhoid: a bacterial infection spread through contaminated food and water; diagnosed by growing the bacteria from blood culture.
- Typhoid conjugate vaccine (TCV): a vaccine that teaches the immune system to recognise the typhoid bacterium; a single dose is used here.
- Vaccine effectiveness (VE): the percentage reduction in disease among vaccinated people in routine use, usually differing from trial efficacy.
- Test-negative design: compares vaccination among people who test positive for a disease with those who have similar symptoms but test negative, which limits bias from people who seek care.
- Odds ratio: a comparison of the chance of an outcome; VE is calculated as (1 minus the odds ratio) times 100.
- Confidence interval (CI): the range of values consistent with the data. · level: intermediate

<details><summary>Original abstract</summary>

Background While randomised trials demonstrate high typhoid conjugate vaccine (TCV) efficacy, post introduction effectiveness estimates remain limited, particularly in sub Saharan Africa. Malawi introduced TYPHIBEV TCV nationally in May 2023 through catch up and routine immunisation. We estimated the effectiveness of a single dose against blood culture confirmed typhoid. Methods We conducted a test negative case control study nested within a prospective facility based surveillance in Blantyre. Children aged 9 months to <15 years at campaign start who presented with fever between 22 June 2023 and 29 May 2025 were included. Cases were blood culture positive for Salmonella Typhi; controls were culture negative for S. Typhi. Vaccine effectiveness (VE) was estimated as (1- odds ratio) x100% using two participant-based samples (TND A and TND B) and one specimen-based sample (TND C). Primary analyses combined documented and caregiver reported vaccination; sensitivity analyses required documentation of vaccination. Findings Overall, 2998 children contributed 3067 specimens; 37 (1{middle dot}2%) were S{middle dot} Typhi positive. Vaccination coverage was lower among cases than controls (27{middle dot}0% vs 47{middle dot}3%). In the primary specimen based analysis, VE was 58{middle dot}8% (95% CI 14{middle dot}5-80{middle dot}1) and remained similar after adjustment (59{middle dot}3%, 95% CI 15{middle dot}5-80{middle dot}4). Estimates were consistent across primary participant based analyses (58{middle dot}5%, 95% CI 13{middle dot}9 - 80{middle dot}0 for TND A; 58{middle dot}5%, 95% CI 14{middle dot}0 - 80{middle dot} 0 for TND B). In sensitivity analyses restricted to documented vaccination, VE was 79{middle dot}5% (95% CI 32{middle dot}2 - 93{middle dot}8). TCV was not associated with bacteraemia caused by pathogens other than S{middle dot} Typhi. Interpretation A single TCV dose protected against culture confirmed typhoid under programmatic conditions, supporting continued TCV introduction and routine post introduction monitoring in high burden settings.

</details>

### [malariafwd: a genetically explicit forward simulator of Plasmodium vivax transmission with known parasite genealogies](https://www.medrxiv.org/content/10.64898/2026.12.09.26370038v1)
*Ruybal-Pesantez, S.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.09.26370038 v1 · relevance 0.08

- **In one sentence**: malariafwd is an R package that runs forward simulations of Plasmodium vivax transmission, tracking meiotic recombination in mosquitoes and the accumulation and reactivation of hypnozoite lineages in humans, while recording each parasite's origin and genealogy.
- **In plain words**: This paper describes a computer program that simulates how the malaria parasite Plasmodium vivax spreads between people and mosquitoes over time. Because the program keeps a record of where every parasite came from, researchers can trace family trees of parasites and see how dormant liver stages shape infections. The text presents the tool itself; it does not report real-world findings.
- **Why it matters**: Simulators with known answers let researchers test whether genomic surveillance methods (analyzing parasite DNA to track transmission) work before applying them to field data. The provided text does not say how well the tool performs or how it has been validated, so its practical value is still to be judged from the full paper.
- **Background needed**: - Plasmodium vivax is a malaria parasite that can hide in the liver as dormant stages called hypnozoites, which can reactivate weeks or months later and cause new infections.
- Forward simulation means building a virtual population and running it forward in time under set rules, so the true history is known.
- Meiotic recombination is the shuffling of parental DNA that occurs when parasites reproduce in mosquitoes.
- Parasite genealogy is the family tree linking parasites by descent; comparing these trees with DNA markers helps reveal transmission patterns.
- Genomic surveillance uses parasite genetic data to monitor disease spread and control efforts. · level: research-level

<details><summary>Original abstract</summary>

malariafwd is an R package for forward simulation of Plasmodium vivax transmission and genome-wide parasite ancestry, linking meiotic recombination in mosquitoes with the accumulation and reactivation of genetically explicit hypnozoite lineages in humans. By recording the origin and genealogy of each parasite, malariafwd enables users to examine infection histories, trace parasite genealogies and generate marker genotypes to investigate how dormancy and transmission shape infection burden and parasite relatedness, or to evaluate genomic surveillance methods under known simulated conditions.

</details>

## Public and global health

### [Evaluating Screening and DoxyPEP Interventions for Syphilis-HIV Co-infection in Men Who Have Sex with Men in Los Angeles County](https://www.medrxiv.org/content/10.64898/2026.12.08.26369935v1)
*Liang, C.; Miyashita Ochoa, A.; Avendano, A. C. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.08.26369935 v1 · relevance 0.07

- **In one sentence**: A calibrated individual-level simulation of Los Angeles County men who have sex with men compares expanded syphilis screening, doxycycline post-exposure prophylaxis (DoxyPEP), their combinations, and care-engagement-targeted strategies on early syphilis cases, HIV infections, and health-care costs from 2027 to 2035.
- **In plain words**: Syphilis, a sexually transmitted infection, is still common among men who have sex with men in the United States, and Los Angeles County has the largest such population of any U.S. county. The authors built a computer model of how HIV and syphilis spread through this group and then tested different plans: testing more people, giving an antibiotic (doxycycline) after sex to prevent infection, combining the two, and aiming these efforts at people who are or are not in regular care. They report how many cases each plan would avert and what each would cost.
- **Why it matters**: Choosing between broader testing and preventive antibiotics is a real budget decision for health departments, and the paper puts numbers on the trade-off between cutting syphilis and cutting HIV. Its findings are model projections for one county, so they depend on the model's assumptions and would need local recalibration before being applied elsewhere.
- **Background needed**: - Syphilis is a bacterial infection spread through sexual contact; it is treated with antibiotics, and early cases are the infectious stage.
- HIV and syphilis share transmission networks and care pathways, so an intervention for one can affect the other.
- DoxyPEP (doxycycline post-exposure prophylaxis) means taking the antibiotic doxycycline after sex to lower the chance of bacterial STIs; it is a newer practice.
- Simulation models: computer models that track individual people over time, calibrated (adjusted) to match surveillance data from real case reports.
- Incremental cost: extra spending compared with the status quo; cost per case averted divides that extra spending by the cases prevented.
- Uncertainty interval (UI): a range reflecting how much the results could vary given uncertain inputs. · level: research-level

<details><summary>Original abstract</summary>

Background Syphilis incidence remains high among men who have sex with men (MSM) in the United States, and Los Angeles County (LAC) has the largest MSM population of any U.S. county, making it a priority setting for syphilis control. As doxycycline post-exposure prophylaxis (DoxyPEP) enters sexually transmitted infection (STI) prevention practice, expanding syphilis screening and DoxyPEP is a timely policy question with uncertain health and economic effects. Because syphilis and HIV share transmission networks and care pathways, we evaluated alternative syphilis prevention strategies using an integrated HIV-syphilis modeling framework. Methods and Findings We used an individual-level dynamic simulation model that captured HIV and syphilis prevention, transmission, disease progression, screening, diagnosis, treatment, and care engagement among MSM in LAC, and was calibrated to local surveillance data. We evaluated outreach screening expansion, DoxyPEP expansion, their combinations, and strategies targeted by care engagement status from 2027 through 2035. Outcomes included cumulative early syphilis cases and HIV infections averted and incremental costs from the health care sector perspective in 2024 US dollars. Under the status quo, the model projected 20,340 (95% uncertainty interval [UI]: 19,894 to 20,776) early syphilis cases and 9,009 (95% UI: 8,989 to 9,029) HIV infections from 2027 through 2035. Outreach screening of 4,000 to 12,000 additional MSM per month averted 7,093 to 13,951 early syphilis cases and 243 to 474 HIV infections, at incremental costs of $107.1 million to $260.6 million. DoxyPEP expansion (6- to 18-fold increases in initiation probability) averted 5,107 to 11,282 early syphilis cases and 60 to 173 HIV infections, at incremental costs of $37.1 million to $116.0 million ($7,264 to $10,286 per early syphilis case averted). Combined strategies averted the most, up to 16,149 (79%) early syphilis cases, at an incremental cost of $357.8 million. Additional HIV treatment accounted for 43% to 55% of the incremental cost of screening expansion. Targeting interventions to individuals engaged in care yielded the lowest costs per early syphilis case averted among main interventions ($5,396 for 12-fold DoxyPEP expansion and $5,975 for outreach screening of 8,000 MSM per month). However, at equal screening volumes, targeting individuals not engaged in care averted more early syphilis cases (11,731 versus 8,652) and HIV infections (424 versus 62). Main limitations include LAC-specific calibration and uncertainty in future transmission intensity and outreach costs. Conclusions In this model-based evaluation, expanding syphilis screening and DoxyPEP reduced projected early syphilis cases and HIV infections, but their economic performance differed by prevention objective and target population. DoxyPEP expansion had lower costs per early syphilis case averted than untargeted screening, whereas screening generally had lower costs per HIV infection averted. Combined strategies achieved the greatest reductions at higher costs. These allocation decisions recur across high-burden settings, so the modeling framework and the trade-offs identified here may inform prevention prioritization in other jurisdictions after local recalibration, helping decision-makers act under care delivery and budget constraints.

</details>

### [The hidden cost of free care: catastrophic out-of-pocket expenditure for outpatient care at a public tertiary hospital in Pakistan](https://www.medrxiv.org/content/10.64898/2026.12.07.26369826v1)
*Awan, P.; Ara, H.; Awan, S. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.07.26369826 v1 · relevance 0.06

- **In one sentence**: A cross-sectional study of 234 outpatients at a public tertiary hospital in Islamabad quantifies catastrophic, regressive out-of-pocket costs per visit and near-universal unawareness of the hospital's financial-aid programme.
- **In plain words**: Public hospitals in Pakistan are supposed to be free, but patients still pay a lot out of their own pockets. Researchers surveyed 234 outpatients at a major public hospital in Islamabad about what each visit cost them, how long it took, and their household income, and also interviewed some of them in depth. They found that a typical visit cost about a fifth of a month's household income, mostly for medicines and tests, and that poorer patients were hit hardest in proportion to their income.
- **Why it matters**: It puts numbers on a gap between "free" public care and what patients actually pay, which bears directly on universal health coverage goals. The text is a single-site study, so the findings describe this hospital and sample rather than Pakistan as a whole.
- **Background needed**: - Out-of-pocket (OOP) cost: money paid directly by patients at the point of care, not covered by insurance or the state.
- Catastrophic expenditure: a common threshold where a health cost takes 10% or 25% or more of household income; here the paper uses both.
- Regressive payment: a cost that takes a larger share of income from poorer people than from richer people.
- Concentration, Gini and Kakwani indices: standard inequality measures; a negative Kakwani index means the payment is regressive.
- Universal health coverage (UHC): the goal that everyone can use needed health services without financial hardship.
- Tertiary hospital: a large specialist referral hospital.
- Gamma GLM and quantile regression: statistical models used to explain cost differences while handling skewed data. · level: intermediate

<details><summary>Original abstract</summary>

Public hospitals in Pakistan are nominally free, yet patients routinely pay out of pocket for care. We quantified the out-of-pocket (OOP) cost of a single outpatient visit at a major public tertiary hospital. We assessed how the burden is distributed across household income and examined awareness of the facility's financial-aid programme. In a cross-sectional study at the outpatient department of the Pakistan Institute of Medical Sciences (PIMS), Islamabad, 234 attendees were surveyed on itemized visit costs (medicines, diagnostics, other), total time at the facility, household income and experience, plus in-depth interviews. Income-related inequality was measured with concentration, Gini and Kakwani indices. The share of visits exceeding catastrophic-expenditure thresholds (10% and 25% of monthly income) was computed; and OOP cost was modelled with a gamma (log-link) generalized linear model and median quantile regression, with sensitivity analyses on outliers and time valuation. The median OOP cost of one visit was PKR 8,300 (IQR 4,525-14,300), equivalent to 19% of median monthly household income, and was dominated by medicines (median PKR 5,000) and diagnostic tests (PKR 3,000). A single visit exceeded 10% of monthly household income for 75% of patients and 25% for 36%. Payments were regressive: roughly flat in absolute terms (concentration index +0.08, 95% CI-0.01 to +0.17) but regressive against unequal incomes (Kakwani index-0.105, 95% CI-0.20 to-0.01), with the poorest spending a median 23% of monthly income per visit versus 10% for the richest. Administrative friction was large in time (median 5.5 hours) but minor in money (about PKR 800). Strikingly, 99.6% were unaware PIMS operates a financialaid programme, and none had applied. A nominally free public hospital visit imposes catastrophic, regressive OOP costs its own financial-protection mechanism fails to reach. Publicizing financial aid and closing medicine and diagnostic supply gaps should be central to the universal-health-coverage agenda.

</details>

## Psychiatry and neurology

### [A Multi-Cohort Modeling Framework for Parkinson's Disease Motor Progression Using Hoehn & Yahr Staging](https://www.medrxiv.org/content/10.64898/2026.12.06.26369716v1)
*Jones, L.; Kuznetsov, N.; Markopolou, K. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369716 v1 · relevance 0.10

- **In one sentence**: An exploratory multi-cohort study uses logistic regression and Cox proportional hazards models, pooled by meta-analysis across 38 Parkinson's disease cohorts (GP2 Release 12), to model time to Hoehn & Yahr stage 3 and identify age, sex, and disease duration as key variables.
- **In plain words**: Parkinson's disease gets worse at different speeds in different people, and doctors track this with the Hoehn & Yahr scale, which runs from stage 1 (mild, one side of the body) to stage 5 (wheelchair or bed-bound). This study pooled data from 38 groups of patients, about 14,000 people in total, to see how fast people reach stage 3 and which factors, such as age, sex, and years since diagnosis, go along with that. It also checked whether taking Parkinson's medication at the time of testing changed when people reached stage 3, and found no significant difference.
- **Why it matters**: Stage 3 is a practical marker of when someone's daily functioning starts to decline, so a reliable way to model it could help choose patients for clinical trials and support later genetic studies. The authors describe the work as exploratory, and the text does not show that the framework has been tested beyond these datasets.
- **Background needed**: - Parkinson's disease is a progressive brain disorder affecting movement, with tremor, stiffness, and slowness.
- Hoehn & Yahr (HY) staging is a simple 1 to 5 clinical scale of motor disability; stage 3 means balance is impaired but the person is still independent.
- Logistic regression estimates the odds of an outcome (here, reaching stage 3) from factors measured at one point in time.
- Cox proportional hazards models estimate how factors affect the timing of an event, such as time to stage 3, while following people over time.
- Meta-analysis combines results from separate cohorts; I-squared measures how much the cohorts disagree beyond chance (88.8% for age in the Cox models is high).
- GP2 and PPMI are research databases of Parkinson's patients. · level: research-level

<details><summary>Original abstract</summary>

Objective Using the Hoehn & Yahr (HY) staging scale, we sought to evaluate the longitudinal trajectory of HY staging following motor symptom onset and diagnosis and identify critical variables for robust analysis of clinical disease progression. The broader aim of this exploratory analysis is to identify reproducible approaches for motor progression modeling and provide insight into patient stratification that can facilitate participation in clinical trials. Background Motor progression in Parkinson's disease is heterogeneous, and factors influencing patient trajectories are not well characterized. Reaching HY Stage 3 (HY3) is a time-sensitive marker for PD functional status, thus making it a useful clinical outcome to monitor progression. A reproducible modeling framework for motor progression utilizing HY3 as an endpoint has not yet been established. Methods 38 cohorts with a total of 14,250 individuals with Hoehn & Yahr scores and clinical data in GP2 Release 12 were available for assessment. We validated HY3 as a clinically meaningful outcome in our models, and assessed its robustness against medication effects by measuring time-to-HY3 differences between medication ON and OFF states in PPMI data. To assess whether critical variables such as age, sex, and disease duration are associated with a higher probability of a HY3 outcome, we performed logistic regression on cross-sectional data. Cox proportional hazard models were used to determine which of these variables influence disease progression. A total of 31 cohorts and 13,727 individuals were analyzed in the cross-sectional model while 16 cohorts with 6,936 were analyzed in the longitudinal model. Final models were selected via a multivariate meta-analysis, excluding non-significant terms. Results There was no significant difference in time-to-HY3 between ON and OFF states suggesting that medication status has a limited impact on the HY3 outcome in early disease. In the logistic regression analysis, age, sex, and disease duration were significant with low heterogeneity. The squared terms for age and disease duration were also significant indicating a non-linear pattern at baseline. In Cox proportional hazard models, age and disease duration at baseline were significantly associated with time to HY3, but the effect of age showed heterogeneity across cohorts (I-squared = 88.8%), and was therefore not suitable for pooled cross-cohort analyses. Conclusion We found that for a baseline severity analysis, HY3 could be analyzed by a model with age, sex and disease duration plus squared terms of age and disease duration in a pooled single-model analysis. In contrast, for longitudinal analysis, the base model of age, sex and disease duration without a higher order term is sufficient, but should be analyzed at a cohort-level. The analytical framework established by this study using a relatively stable clinical outcome such as HY3 is designed to be transferable to multi-ancestry, multi-cohort consortia to enable reliable motor progression modeling for downstream genetic analyses.

</details>

### [LSVT BIG Combined with Repetitive Transcranial Magnetic Stimulation for Gait Function and Neuroplasticity in Parkinson's Disease: A Randomized Controlled Trial](https://www.medrxiv.org/content/10.64898/2026.12.06.26369768v1)
*Xu, X. J.; Wei, X. C.; Qi, L. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.06.26369768 v1 · relevance 0.10

- **In one sentence**: A single-centre, single-blind randomised trial (60 Parkinson's patients, per-protocol n=55) comparing LSVT BIG gait training with or without 10 Hz rTMS over motor cortex, with 3-month follow-up and behavioural, muscle and brain-imaging measures, reporting gains that the authors themselves call hypothesis-generating.
- **In plain words**: Walking problems are among the hardest symptoms of Parkinson's disease to treat. This trial tested whether adding a gentle magnetic brain stimulation (rTMS) to an intensive, exercise-based walking programme (LSVT BIG) helps more than the programme alone. Patients who got both showed bigger walking and movement gains that were still present three months later, along with changes in muscle activity and brain blood flow during walking.
- **Why it matters**: Gait improvements that fade after therapy ends are a common and practical problem, so a combination that holds up at follow-up would matter if confirmed. The study is small, single-centre and unblinded for training, and has no sham stimulation group, so the brain and muscle links are suggestive rather than proof that rTMS caused the difference.
- **Background needed**: - Parkinson's disease: a progressive brain disorder affecting movement; gait (walking) disturbance is a major disability.
- LSVT BIG: an intensive, large-amplitude movement exercise programme for Parkinson's patients.
- rTMS (repetitive transcranial magnetic stimulation): a non-invasive method that uses a magnetic coil on the scalp to make nearby brain areas more or less active; 10 Hz is a faster pulse pattern often used to excite motor cortex.
- Motor cortex (M1) and supplementary motor area (SMA): brain regions that plan and drive movement.
- Surface EMG: electrodes on the skin that record muscle activity; co-contraction means opposing muscles firing together, which can make movement less efficient.
- fNIRS: a light-based method that tracks oxygenated blood in the outer brain surface during activity.
- Per-protocol vs intention-to-treat: analysing only those who completed the study versus everyone originally assigned.
- Sham control: a fake treatment used to separate real effects from expectation; this study lacked one. · level: intermediate

<details><summary>Original abstract</summary>

Abstract Background: Gait disturbance is among the most disabling and treatment refractory motor symptoms of Parkinson's disease (PD). Stand alone LSVT BIG improves amplitude and gait performance, yet its benefits often attenuate after training ends, and the program does not directly address the cortical circuit dysfunction that underlies disordered locomotion. Repetitive transcranial magnetic stimulation (rTMS) offers a top down means of priming the motor cortex, but whether pairing it with LSVT BIG produces genuinely synergistic, durable effects has not been tested. Objective: To evaluate the efficacy, 3 month durability, and neurophysiological correlates of LSVT BIG combined with rTMS, versus LSVT BIG alone, in PD patients with gait dysfunction, using a multimodal "behavior~muscle~brain" assessment platform. Methods: In this prospective, single blind, randomized controlled trial conducted at the rehabilitation department of a single Chinese hospital, 60 patients with idiopathic PD (Hoehn~Yahr stage 2~3) were randomized 1:1 to LSVT BIG plus rTMS (10 Hz, 100% resting motor threshold, M1 and supplementary motor area, 1,200 pulses per side per session) or LSVT BIG alone; both groups trained 5 days per week for 8 weeks and were followed for 3 months. Clinical scales, three dimensional gait analysis, surface electromyography, and functional near infrared spectroscopy were administered at baseline, post intervention, and follow up. The reported outcome statistics are based on the per protocol completer set (28 experimental, 27 control); intention to treat analysis with last observation carried forward imputation was performed for the primary outcome as a sensitivity check. Results: Both groups improved, but the combined intervention produced larger gains in motor function, balance, mobility, and freezing of gait, with large between group effect sizes for UPDRS III at post intervention and further separation at follow up . Gait speed, stride length, and hip range of motion improved more in the experimental group, together with lower muscle co contraction and higher M1 and SMA oxygenated hemoglobin during walking . Gait gains correlated moderately with both cortical activation and reduced co contraction . Experimental group benefits remained stable at 3 months, whereas control group gains attenuated significantly. Only mild, self limiting headache (n = 3) and dizziness (n = 2) occurred in the experimental group. Conclusion: Adding rTMS to LSVT BIG yielded superior and more durable gait outcomes accompanied by coherent cortical and neuromuscular changes, supporting a central~peripheral closed loop framework for PD locomotor rehabilitation. Given the single center design, the unblinded nature of training, and the absence of a sham rTMS comparator, these findings should be read as hypothesis generating pending multi center, sham controlled confirmation. Keywords: Parkinson's disease; LSVT BIG; repetitive transcranial magnetic stimulation; gait disorder; neuroplasticity; functional near infrared spectroscopy; surface electromyography; multimodal rehabilitation

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Simple linear models match automated machine learning and a tabular foundation model for detecting cognitive impairment from routine clinical data](https://www.medrxiv.org/content/10.64898/2026.12.09.26370043v1)
*Cobo-Arroniz, M.; Cole, J. H.; Wyllie, D. M. J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26370043 v1 · relevance 0.11

- **In one sentence**: On NHANES data (n=3,014 adults aged 60+), AutoML-Multiverse, the TabPFN tabular foundation model, 12 default classifiers and a stacked ensemble all reached similar balanced accuracy (about 0.76) for flagging cognitive impairment, with simple linear models chosen most often and sociodemographic variables dominating the predictions.
- **In plain words**: Researchers asked whether fancy automated machine-learning tools and a newer AI model beat simple statistical methods at spotting possible cognitive impairment (memory and thinking decline) using routine health survey data. They tested these methods on about 3,000 older U.S. adults over 100 repeated splits of the data. The simple linear models performed about as well as everything else, and the strongest signals were education, age, race and ethnicity, income relative to poverty level, and sex.
- **Why it matters**: It is a useful reality check on the assumption that more complex AI automatically improves clinical prediction, and it raises fairness concerns because the predictions lean heavily on social factors rather than cognition alone. The text reports only one dataset and one outcome measure, so its reach beyond this setting is uncertain.
- **Background needed**: - Cognitive impairment: reduced memory or thinking ability; here defined by a score below 44 on the Digit Symbol Substitution Test, a timed symbol-matching task.
- NHANES: a large, nationally representative U.S. health survey run by the government (2011-2014 cycle used here).
- AutoML: software that automatically tries many machine-learning pipelines and picks the best one.
- TabPFN: a pretrained AI model designed for spreadsheet-style (tabular) data, used without task-specific training.
- Linear models (e.g., logistic regression, linear SVM): simple methods that weigh each input and add them up.
- Balanced accuracy: the average of how well the model catches true cases and correctly clears non-cases; 0.5 is chance.
- Resampled t-test: a significance test adjusted for repeated random splits of the data.
- Shapley values (SHAP): a way of estimating how much each input contributed to a prediction. · level: intermediate

<details><summary>Original abstract</summary>

Background: Automated machine learning and tabular foundation models are increasingly used for clinical prediction, but it is unclear whether they improve on simple models for detecting cognitive impairment from routine clinical data. Methods: We studied 3,014 adults aged 60 years or older from the National Health and Nutrition Examination Survey (2011-2014). Cognitive impairment was defined as a Digit Symbol Substitution Test score below 44, and 41 demographic, socioeconomic, anthropometric and laboratory variables were used as predictors. We compared AutoML-Multiverse, which searches thousands of machine learning pipelines, the tabular foundation model TabPFN, 12 default classifiers and a stacked ensemble of default classifiers across 100 resampling runs with identical train/test splits. We also examined pipeline selection, error overlap and feature importance with Shapley additive explanations. Results: Balanced accuracy was practically identical for TabPFN (0.763), logistic regression (0.761), a linear support vector machine (0.760) and AutoML-Multiverse (0.759); none of these differences was significant with a corrected resampled t-test. AutoML-Multiverse selected a linear classifier in 94% of runs and never formed an ensemble of more than one model. AutoML-Multiverse, the linear support vector machine and TabPFN shared 72% of their errors and relied on the same main predictors: education, age, race and ethnicity, poverty-to-income ratio and sex. Conclusion: Simple linear models matched a tabular foundation model, and automated machine learning selected such models without an a priori choice of algorithm. The dominance of sociodemographic predictors suggests that the outcome reflects educational and social factors as well as cognition, with implications for fair screening.

</details>

### [Measurement of performance bias in an AI based Type II Diabetes co-morbidity decision support tool](https://www.medrxiv.org/content/10.64898/2026.12.04.26369667v1)
*Ryan, P.; Ozturk, B.; Fearnley, L. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.04.26369667 v1 · relevance 0.04

- **In one sentence**: A study measuring whether an AI tool for co-morbidities in Type II diabetes gives less accurate predictions for more socio-economically deprived patients, and whether data imputation (filling in missing values) worsens this gap.
- **In plain words**: This paper looks at an AI tool that helps doctors spot other health conditions in people with Type 2 diabetes. The researchers checked whether the tool made more mistakes for patients from poorer areas than for patients from wealthier ones. They found that the tool was less accurate for the most deprived group, and that filling in missing patient records made this unfairness larger.
- **Why it matters**: Unequal error rates in medical AI can quietly lead to worse care for already disadvantaged patients, so this is a concrete example of how a tool that looks good overall can still fail some groups. The text does not say how widely this pattern holds in other tools or settings.
- **Background needed**: - Type II diabetes: a long-term condition where the body does not use insulin well; it often comes with other conditions (co-morbidities).
- Machine learning model: a program that learns patterns from past patient records to make predictions.
- False positive: the tool flags a condition that is not there. False negative: the tool misses a condition that is there.
- Index of Multiple Deprivation (IMD): a UK measure of how deprived a local area is, based on income, employment, health, and similar factors.
- Data imputation: estimating and filling in missing values in a dataset, rather than discarding incomplete records.
- Training data vs. test data: the first is used to build the model, the second to check how it performs on new cases.
- Algorithmic bias: systematically different performance for different groups of people. · level: intermediate

<details><summary>Original abstract</summary>

ObjectiveTo determine whether an AI-based Type II diabetes (T2D) co-morbidity decision support tool exhibited bias for patients with different socio-economic backgrounds. Methods and AnalysisTraining and test data was extracted including information on the Index of Multiple Deprivation (IMD) for T2D patients. Test sets were divided across two groups of the most deprived and more affluent patients. Two different versions of the AI model were created, one used data imputation to compensate for missing data across a large data set, the second used a much smaller number of complete records. Tests were run for both models to measure the false positive (FP) and false negative (FN) rates across both patient groups. ResultsTests indicated that the most deprived patients had a higher proportion of FP and FN predictions i.e., worse performance for those patients. The bias appeared greater when using data imputation. ConclusionsA plausible AI model with good performance can hide different error rates across different deprivation groups, leading to less accurate diagnoses hence less positive outcomes for one group of patients. Transparency about the AIs uneven performance should be provided to clinicians and patients prior to deployment. Improvements in data collection, particularly for more deprived patients, could increase training data available, thus reducing the need for imputation and, hence, the risk of bias. Key MessageO_ST_ABSWhat is already known on this topicC_ST_ABSO_LIThe performance of Artificial Intelligence (AI) and Machine Learning (ML) systems is dependent on the quality of training data used for its development. Imbalanced data can lead to bias, meaning the AI has better performance for some demographics than others. C_LI What this study addsO_LIThe study demonstrated that the AI tool had a measurably poorer performance for patients with a background of higher deprivation in testing. The use of data imputation may inflate the rate of bias. C_LI How this study might affect research, practice or policyO_LIProvides a method for quantitative assessment of bias, supporting transparency about known risks and bias to inform clinicians, patients and decision makers. Data collection practice could be improved to reduce the problems of missing data. C_LI

</details>

## Econometrics and applied economics

### [Analytical Average Treatment Effect Bounds with Outcome-Dependent Instruments](https://arxiv.org/abs/2612.17164)
*Santiago Acerenza, Ot\'avio Bartalotti, Hannah Wich et al.* · `econ.EM` · arXiv:2612.17164v1 · relevance 0.11

- **In one sentence**: The paper derives explicit analytical bounds on the average treatment effect using instruments that are independent of latent treatment resistance but still linked to potential outcomes within resistance types, under known directional restrictions.
- **In plain words**: The paper asks how much we can learn about the effect of a treatment when a helpful "nudge" (an instrument) is available but the people who would resist treatment may differ in other hidden ways. Instead of pinning down one exact answer, it gives a range of possible values for the average effect, built from known directions in which outcomes should move. The bounds are computed in closed form, without needing extra assumptions about how variables are linked or heavy numerical optimization.
- **Why it matters**: Bounds like these matter when a study cannot confirm a single effect, since they show what conclusions remain defensible under explicit assumptions. The text does not discuss specific applications or empirical results, so its practical reach is unclear from the abstract alone.
- **Background needed**: - Average treatment effect: the average difference in outcomes between being treated and not treated across a population.
- Instrumental variable: a factor that affects who gets treated but has no direct effect on the outcome except through treatment.
- Potential outcomes: the outcome each person would have under treatment and without it; only one is observed for each person.
- Latent treatment resistance: an unobserved tendency of people to take or refuse treatment, which can be related to outcomes.
- Partial identification / bounds: when data cannot pin down a single value, bounds give the range of values consistent with the assumptions.
- Marginal treatment effect: the effect for people who are on the margin of being persuaded into treatment.
- Copula: a statistical tool for describing how two variables are jointly related; the paper avoids needing to specify one. · level: research-level

<details><summary>Original abstract</summary>

We study instruments that are independent of latent treatment resistance but remain associated with potential outcomes within resistance type. Known directional restrictions then yield outer bounds on the average treatment effect. With continuous variation, the treated and untreated local instrumental variable components bound diagonal marginal responses and hence the marginal treatment effect from above or below. With discrete variation, average potential outcomes are additionally assumed to move in a known direction with resistance, extending local response bounds to the full population. The analytical bounds are explicit and require neither copula specification nor functional set optimization; an optional refinement imposes all observed discrete outcome levels.

</details>

### [Robust US climate migration projections from a multi-disciplinary model comparison](https://arxiv.org/abs/2612.15701)
*Tom Bearpark, Jordan Rosenthal-Kay, Nic Choquette-Levy et al.* · `econ.GN` · arXiv:2612.15701v1 · relevance 0.08

- **In one sentence**: A multi-approach intercomparison of causal-inference, agent-based, gravity, and general-equilibrium models projecting temperature-driven US internal migration, with a framework treating each approach as an estimator of a shared target and decomposing disagreement into approach, implementation, and statistical components.
- **In plain words**: This paper asks how climate change could shift where Americans live, moving people between states. The authors ran four different kinds of migration models, each built from many variants, and compared their projections. They report that the models agree that warming moves roughly half a million to two million people from hot states to cold ones over 25 years, though they disagree about which states and routes see the largest moves.
- **Why it matters**: Projections of climate-driven migration feed into planning and policy, so knowing which results hold up across modelling traditions matters. The finding that researchers' implementation choices contribute about as much disagreement as the choice of model type, and about twice as much as statistical error, suggests that reported uncertainty is often too narrow. The text does not show how these projections have been used by others, so their practical impact is unclear.
- **Background needed**: - Internal migration: people moving between regions within one country.
- Causal inference models: statistical methods that try to isolate the effect of one factor, here temperature, on moves.
- Agent-based models: simulations of many individual people following behavioural rules.
- Gravity models: predict flows between places from their size and distance, adjusted for factors like climate.
- General equilibrium models: economy-wide models in which prices and jobs adjust together.
- Model intercomparison: running several models on the same question to see where they agree and differ, as climate and crop science have done.
- Ensemble projection: many model runs combined to give a range of outcomes rather than one forecast.
- Statistical uncertainty: the spread due to limited data, which studies usually report. · level: research-level

<details><summary>Original abstract</summary>

How will climate change reshape migration patterns? Different disciplines answer this question with different modelling assumptions, and often reach divergent results. Here, we present a systematic intercomparison of four leading approaches to modelling climate migration: causal inference, agent-based, gravity, and general equilibrium. We introduce a conceptual framework that nests the four approaches as estimators of a common target, and use it to produce the first multi-approach ensemble projection of temperature-driven internal migration across U.S. states, built from over one hundred models per approach. Despite their structural differences, the approaches agree on the pattern and magnitude of warming-driven redistribution. Under roughly 2C of warming, climate change moves between half a million and two million people from hot states to cold ones over a 25-year horizon. However, the models disagree over which states and corridors carry them. Residual disagreement is dominated by researcher implementation choices: these contribute as much variance as the choice of approach and roughly twice as much as statistical uncertainty, the only source that studies conventionally report. Our framework offers a transparent, reproducible way to identify the characteristics of climate migration that are robust across modelling traditions. Like the intercomparison efforts that transformed climate and crop science, it can be extended to other regions, hazards beyond heat, and new modelling approaches.

</details>

## Economic theory

### [Social influence and collective wisdom in sequential estimation](https://arxiv.org/abs/2612.17048)
*Marina Kontalexi, Alexandros Gelastopoulos, Pantelis P. Analytis* · `cs.SI` · arXiv:2612.17048v1 · relevance 0.08

- **In one sentence**: A theoretical and experimental study showing that when people in sequential estimation tasks see the group mean versus the group median of earlier answers, the crowd's collective accuracy either converges to a unique outcome no worse than independent guessing or becomes path-dependent and can deteriorate, with a proposed fix of excluding pure copiers from the displayed signal.
- **In plain words**: The paper asks when seeing other people's answers helps or hurts a crowd's estimate when people guess one after another. The authors build a general model of this and prove that if people are shown the average of earlier answers, the group settles on one answer and does no worse than people guessing alone. If people are shown the median instead, the outcome depends on the path taken, and in a large experiment with 399 estimation tasks, many people copying the median made the crowd's accuracy drop substantially; removing copiers' answers from the displayed signal kept both the signal and the accuracy.
- **Why it matters**: Social influence is often blamed for weakening the "wisdom of crowds," and this work gives a formal account of when that happens and a simple design change to avoid it. It may matter for platforms and institutions that show live aggregate opinions, though the text does not address real-world applications beyond the experiment.
- **Background needed**: - Wisdom of crowds: averaging many independent guesses often beats individual guesses.
- Sequential estimation: people give answers one after another and can see earlier answers.
- Mean vs. median: the mean is the arithmetic average; the median is the middle value when answers are sorted.
- Equilibrium: a state where the group's answers stop changing from round to round.
- Path-dependence: the final outcome depends on the order or history of events, not just on the starting conditions.
- Copying: some participants simply repeat the displayed signal instead of combining it with their own belief. · level: research-level

<details><summary>Original abstract</summary>

Social influence is widely believed to undermine collective wisdom in sequential decision making, yet so far we lack a theoretical account of when it does so in estimation settings. Here, we develop a general framework for studying how the aggregate signal shown to people affects the accumulation of collective wisdom in sequential estimation. We prove that social systems displaying the mean of previous responses converge to a unique equilibrium, and collective performance is no worse than if people answered independently. By contrast, social systems displaying the median are path-dependent with a continuum of possible equilibria, the size of which depends only on the proportion of people who copy the signal. We test a set of new predictions for social systems displaying the median using data from a large-scale experiment on crowd wisdom covering 399 estimation tasks. We find that in settings where many people copy the observed median, the social system converges quickly to an equilibrium response and collective performance deteriorates substantially compared with independent responses. We then propose a simple correction that preserves both the social signal and collective performance, namely excluding from the displayed signal the responses of people who simply copied the signal. Our framework allows for arbitrary continuous rules by which people combine their own belief with the social signal and can be extended to other aggregation metrics.

</details>

### [Coarse Learning in Markov Decision Problems](https://arxiv.org/abs/2612.17088)
*Aviman Satpathy* · `econ.TH` · arXiv:2612.17088v1 · relevance 0.05

- **In one sentence**: The paper studies coarse Q-learning in finite communicating Markov decision processes, where a decision maker groups state-action pairs into similarity classes and learns class valuations, deriving continuous-time dynamics whose steady states are smooth Markov valuation equilibria.
- **In plain words**: The paper looks at how a decision maker learns the value of options when she lumps similar situations together and updates a shared estimate for each group, as in repeated choices over time such as a job, a medical treatment, or adopting a technology. It shows that the learning process settles into equilibria where each group's valuation matches the average long-run payoff of choosing that group, and it works out when learning converges, cycles, or depends on patience and feedback. Several examples are given, including a three-state economy, a two-state job market, patients with flare-ups, and an AI lab fine-tuning to a public benchmark.
- **Why it matters**: It connects bounded or coarse reasoning with reinforcement-style learning in dynamic economic settings, and suggests that learning can get stuck in persistent non-adoption or cycles even when a unique equilibrium exists. The text's applied examples are suggestive, but the paper's broader policy relevance is not established by the summary alone.
- **Background needed**: - Markov decision process: a model where an agent picks actions in states, receives rewards, and the state changes over time.
- Q-learning: a method where an agent estimates the value of each state-action pair from experience.
- Coarse classes: grouping similar state-action pairs so that one shared valuation is used for all in a group.
- Discounting and patience: future payoffs count less; higher patience means future payoffs weigh more.
- Steady state / equilibrium: a point where the learning dynamics no longer change; a cycle is a repeating pattern instead of a fixed point.
- Almost sure convergence: learning reaches the claimed limit with probability one. · level: research-level

<details><summary>Original abstract</summary>

We study coarse Q-learning in finite communicating Markov decision processes. A decision maker partitions state-action pairs into similarity classes and updates the chosen class's valuation using its realized reward and the discounted continuation value she assigns to the next menu. Her stochastic choices shape both the observations she pools today and the states she learns from tomorrow. We derive continuous-time dynamics for valuations and class visit frequencies. Their steady states are precisely the smooth Markov valuation equilibria, which exist at every finite sensitivity. In equilibrium, valuations guide choices, and each valuation equals the expected dynamic payoff conditional on choosing its class under the stationary state distribution those choices induce. As exploration vanishes, a rarely chosen class is assessed where the combined rarity of reaching a state and choosing the class is lowest. This can sustain both adoption and non-adoption of a profitable technology, since infrequent trials primarily reveal what the technology pays a novice. Under self-correcting feedback, as when overtime improves the performance of subsequent regular shifts, learning converges almost surely to a unique equilibrium. In a three-state economy, learning can instead approach a cycle almost surely despite a unique equilibrium. Greater patience can lower long-run reward and, in a two-state job market, destabilize a unique equilibrium and give rise to an attracting cycle. Even when the coarse representation admits the Bellman-optimal policy, learning with a more informative diagnostic can worsen patient outcomes by concentrating home visits on patients already in a flare, and a public benchmark can become less informative about the skills LLMs bring to training as an AI lab learns to fine-tune to it.

</details>

## Game theory and algorithmic economics

### [Policy Gradient Methods for Continuous-Time Linear Quadratic Games](https://arxiv.org/abs/2612.16431)
*Felix Th\"ommes, Lucas G\"unther, Karl Handwerker et al.* · `math.OC` · arXiv:2612.16431v1 · relevance 0.09

- **In one sentence**: The paper derives vanilla, natural, and quasi-Newton policy gradient methods for continuous-time linear quadratic games, shows their stationary points coincide with feedback Nash equilibria, compares convergence and cost numerically, and builds counterexamples with saddle-induced divergence and attracting limit cycles.
- **In plain words**: The paper looks at several players who each adjust their own strategy over time while their payoffs depend on what the others do, in a setting where time flows continuously rather than in steps. The authors adapt three standard "step uphill" learning rules to this setting and show that all three settle only at the stable balance points (feedback Nash equilibria) where no player wants to change. They also give examples where such learning fails to settle, circling or diverging, and argue this is not just an artifact of splitting time into steps.
- **Why it matters**: Learning dynamics in games matter for economics, multi-agent AI and control, and the text claims this is the first gradient-based formulation for continuous-time linear quadratic games. Its main contribution is a theoretical and numerical treatment; the text does not report real-world applications, so its wider impact is uncertain.
- **Background needed**: - Game theory: several decision-makers whose outcomes depend on each other's choices.
- Nash equilibrium: a state where no player gains by changing only their own strategy.
- Feedback strategy: a rule that picks actions based on the current state, not a fixed sequence.
- Linear quadratic game: a model where dynamics are linear and costs are quadratic (squared deviations), which is tractable for analysis.
- Policy gradient: a learning method that nudges each player's parameters in the direction that improves its own payoff.
- Continuous time: changes are described by differential equations rather than discrete steps.
- Stationary point, saddle point, limit cycle: states where updates stop, states that are stable in some directions and unstable in others, and endless repeating loops. · level: research-level

<details><summary>Original abstract</summary>

This paper presents the vanilla, natural, and quasi-Newton policy gradients for continuous-time linear quadratic games, providing the first formulation of gradient-based adaptation in this setting. We show that all variants share exactly the set of feedback Nash equilibria as their stationary points and complement the theory with a numerical comparison of convergence rates and computational costs. We further construct counterexamples exhibiting saddle-induced divergence and attracting limit cycles known from discrete-time games, demonstrating that such non-convergent phenomena are not artifacts of temporal discretization but inherent to multi-agent gradient-based learning itself.

</details>

### [Don't Differentiate Your Future Self: Deep Learning with Best-Response Gradients for a Markov Perfect Equilibrium](https://arxiv.org/abs/2612.15847)
*Mahdi Ebrahimi Kahou, Lilia Maliar* · `econ.GN` · arXiv:2612.15847v1 · relevance 0.07

- **In one sentence**: The paper uses neural networks trained with a "best-response gradient" to compute Markov perfect equilibria of an optimal growth model with quasi-geometric discounting, and reports that the method matches closed-form solutions where they exist and avoids the oscillations of polynomial and spline methods.
- **In plain words**: The paper looks at a saving-and-investing problem where a person's future selves may want different things, so each self's choices depend on what the later selves will do. This kind of game has been hard to solve reliably for about 25 years. The authors train neural networks to satisfy the equilibrium condition, treating the future self's investment behaviour as fixed while the current self optimizes, and report that this recovers known exact solutions and gives smooth results where standard polynomial and spline methods oscillate.
- **Why it matters**: The method offers a way to compute equilibria in dynamic games with present-biased agents, a setting that matters in economics and policy. The text does not show how broadly the approach generalizes beyond the two models it tests, so its wider significance is still an open question.
- **Background needed**: - Markov perfect equilibrium: a stable outcome in a repeated game where each player's strategy depends only on the current state, not on history.
- Quasi-geometric (hyperbolic-style) discounting: a model where people value the near future much more than the distant future, so a current self and a future self can disagree.
- Euler equation: a first-order condition that balances the gain from saving today against the value of saving for tomorrow; here it is generalized to include the game between selves.
- Best-response gradient: a training trick that treats the other players' strategies as fixed while updating one player's strategy.
- Spectral bias: the tendency of neural networks to learn smooth, low-frequency patterns first, which helps avoid wild oscillations.
- Chebyshev polynomials and splines: standard function-approximation tools used in numerical economics.
- Fish war: a classic dynamic game of common-resource harvesting, used here as a second test case. · level: research-level

<details><summary>Original abstract</summary>

The optimal growth model with quasi-geometric discounting, as a dynamic game, has resisted reliable computation for a quarter century. We solve it with two ingredients, the best-response gradient and the spectral bias of neural networks. The equilibrium condition, a generalized Euler equation, contains the future self's marginal propensity to invest, the term that reflects the game between the selves. In minimizing the residual of this equation, the best-response gradient takes this term as given, as the current self does. It recovers the closed-form solution where one exists. Ordinary and Chebyshev polynomials and splines oscillate, while neural networks do not, due to their spectral bias. We show the same results hold in another dynamic game, the great fish war.

</details>

## Mathematical finance

### [Exact Simulation of the SABR Model: The General Case](https://arxiv.org/abs/2612.15979)
*Haodong Gao, Siyi Wang* · `q-fin.RM` · arXiv:2612.15979v1 · relevance 0.08

- **In one sentence**: The paper gives an exact Monte Carlo simulation scheme for the SABR stochastic volatility model under general parameters and either boundary condition at zero, via a Fourier-Laplace transform solved through a second-order linear ODE.
- **In plain words**: The SABR model is a standard formula for how interest rates and currency exchange rates move randomly, and banks use computer simulations of it to measure risk. Until now, there was no way to generate simulated paths that match the model exactly for most parameter settings; earlier methods were exact only in special cases and approximate otherwise. This paper develops an exact simulation method that works for general parameters.
- **Why it matters**: Practitioners who run Monte Carlo risk and calibration work on SABR would gain a method without the approximation bias that earlier schemes carried. The authors also quantify the small error sources usually ignored in exact-simulation work and argue they can be made arbitrarily small, though the text does not show how large these errors are in practice beyond the reported experiments.
- **Background needed**: - SABR: a model in which an asset's price and its volatility (level of randomness) both evolve as random processes, with parameters alpha, beta, rho controlling volatility level, shape, and correlation between the two.
- Monte Carlo simulation: generating many random sample paths of a model to estimate prices or risks.
- Exact simulation: sampling directly from the true distribution of the model at each time step, rather than using a discretized approximation.
- Boundary condition at zero: the rule for what happens when the process hits zero; absorbing means it stays there, reflecting means it bounces back.
- Fourier-Laplace transform: a mathematical tool that converts a distribution into another function that is easier to work with; used here to sample from the distribution.
- Second-order linear ODE: an ordinary differential equation involving second derivatives, whose solution gives the transform in closed form. · level: research-level

<details><summary>Original abstract</summary>

The stochastic alpha-beta-rho (SABR) model is widely used in interest rate and foreign exchange markets, where practitioners rely on Monte Carlo simulation for risk management and model calibration. The exact simulation of the SABR model has remained an open problem for over two decades since its introduction by Hagan et al. (2002). Cai et al. (2017) proposed an exact simulation method when the elasticity $\beta=1$ or the correlation $\rho=0$; otherwise, their method serves as an interesting approximation. In this paper, we provide a complete solution to this problem by developing an exact simulation method under general parameter settings, with either the absorbing or the reflecting boundary condition at zero. We construct a Fourier-Laplace transform of the conditional distribution function required for sampling and derive an exact formula for the resulting transform by solving a second-order linear ordinary differential equation (ODE). We quantify various sources of error that are conventionally treated as negligible in the exact simulation literature, and theoretically show that their combined effect can be easily made arbitrarily small. The numerical experiments demonstrate that our method outperforms other competing simulation methods when the exact simulation of the SABR model has previously been unavailable.

</details>

### [Robust Stochastic Optimization in Diffusion Markets](https://arxiv.org/abs/2612.16151)
*Jaehyun Kim, Hoi Ying Wong* · `q-fin.MF` · arXiv:2612.16151v1 · relevance 0.08

- **In one sentence**: A unified framework for robust stochastic optimization in diffusion markets under nondominated model uncertainty, covering regular and singular controls, stopping, and path-dependent objectives, with a saddle-point characterization and a robust consumption-investment application with shortfall aversion.
- **In plain words**: This paper studies how to make the best investment and spending decisions when you are not sure which model of market price movements is correct. Instead of assuming one model, it considers a whole set of possible models and asks for a strategy that does well against the worst of them. The authors show how to find such a strategy together with the worst-case model, and they apply the method to a consumption and investment problem where falling short of a target is penalized.
- **Why it matters**: Decision-making under model uncertainty matters for risk management and portfolio design, where any single price model may be wrong. The text does not show how the results compare with existing robust methods or what practical impact they have, so the wider significance is unclear from this summary alone.
- **Background needed**: - Diffusion market: a model where asset prices move continuously and randomly, like a jittering path over time.
- Model uncertainty: not knowing which probability model describes the randomness; here a whole family of models is considered.
- Nondominated model set: a family of probability models that cannot all be captured by one reference model, making the analysis harder.
- Saddle point: an equilibrium where the investor's best strategy and the adversarial worst-case model are mutually optimal.
- Regular vs singular controls: gradual adjustments versus sudden, jump-like interventions (e.g., instant transfers of money).
- Stopping decision: choosing when to stop and take an action.
- Shortfall aversion: disliking outcomes that fall below a target level.
- Continuum Hypothesis: a standard but independent axiom of set theory, used here as one of two technical conditions enabling a key aggregation step. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified framework for solving a broad class of robust stochastic optimization problems in diffusion markets with nondominated model uncertainty. The framework accommodates regular and singular controls, stopping decisions, and path-dependent objectives and constraints. We characterize the robust value and identify a saddle point consisting of an optimal strategy and a worst-case law. A common strategy construction allows the method to accommodate different objectives, control structures, and pathwise admissibility requirements under suitable conditions. The required aggregation is established under either the Continuum Hypothesis or a c\`adl\`ag volatility assumption. We apply the framework to robust consumption and investment with shortfall aversion, with and without discounting.

</details>

## Financial markets

### [Asymmetric Information-Based Stock Trading Statistical Modeling and Data Analysis: An Information Transmission Approach](https://arxiv.org/abs/2612.16128)
*Yuan Zhao, Atah Abdi, Ali Abdi* · `eess.SP` · arXiv:2612.16128v1 · relevance 0.15

- **In one sentence**: The paper proposes an information transmission framework that treats daily information-event states as inputs and buy/sell order counts as outputs, defining new parameters for correct event-type estimation and inferred information content, and compares them with the standard probability of informed trading (PIN) across 500+ US stocks over seventeen years.
- **In plain words**: Some traders act on private information that others don't have, which can make markets less fair. Existing measures estimate how often such trades happen, but not what kind of news was behind each day's trading. This paper models each trading day as a signal passing through a channel: the hidden type of information event goes in, and the counts of buy and sell orders come out.
- **Why it matters**: The approach aims to add day-level detail to a widely used measure of information asymmetry, which may help regulators and researchers understand market fairness. The text does not show how far the new parameters will prove useful beyond this dataset, so their practical value is still open.
- **Background needed**: - Informed trading: buying or selling based on information others lack.
- PIN (probability of informed trading): a standard estimate, from trade counts, of the share of trades driven by private information.
- Information asymmetry: uneven access to information between market participants.
- Information transmission framework: borrowed from communication theory, it measures how much an output reveals about a hidden input, here the type of daily news event.
- Buy and sell order counts are the only observed data used as outputs. · level: research-level

<details><summary>Original abstract</summary>

Informed trading, where some participants act on private information unavailable to others, creates information asymmetries that undermine fairness in financial markets. Several models have been developed to estimate the probability of informed trading (PIN) from trading data. While PIN quantifies the fraction of trades based on private information, it does not offer detailed insights on daily information events. In this paper, we introduce an information transmission framework to model and analyze informed trading. Within this framework, the transmission channel inputs are the underlying states of information events on trading days, while its outputs are the number of buy and sell orders. We define and calculate two parameters that shed more light on informed trading: the probability of correct estimation of various information event types and the amount of information about the event types that can be inferred from the number of buy and sell orders. Using seventeen years of trading history of over five hundred US stocks, we calculate these parameters and explore their trends, as well as their possible relations with PIN. The results demonstrate that the introduced approach complements and expands the existing methods for better understanding and characterizing information asymmetry and informed trades in financial markets.

</details>

### [Portfolio Selection Forecasts Are a Belle Art, Not Economics or Finance](https://arxiv.org/abs/2612.15702)
*Victor Olkhov* · `econ.GN` · arXiv:2612.15702v1 · relevance 0.09

- **In one sentence**: The paper argues that Markowitz portfolio variance holds only under a constant-trade-volume approximation, derives a market-based variance with random trade volumes, and claims that forecasting portfolio risk needs moments up to the fourth order of trade values, volumes and macroeconomic variables, which are largely unavailable.
- **In plain words**: The paper looks at why it is hard to predict how risky an investment portfolio will be. It says the standard formula for portfolio risk assumes trade sizes stay constant, which real markets do not, and that a more accurate version has to account for random trade volumes. The author concludes that reliable risk forecasts would need predictions of several statistical properties of prices, volumes and the economy that are mostly not available, so portfolio choice ends up relying heavily on guesswork and AI tools.
- **Why it matters**: Portfolio risk formulas underpin a large part of how investment funds are managed, so a claim that they rest on unrealistic assumptions is relevant to finance practitioners. The text is only an abstract, though, so the strength of the derivations and the force of the conclusion cannot be judged from it alone.
- **Background needed**: - Portfolio variance: a number measuring how much the value of a set of investments can swing; Harry Markowitz's 1952 mean-variance framework uses it to pick portfolios.
- Statistical moments: summary properties of a distribution. The mean is the first moment, variance the second, skewness the third, and kurtosis the fourth. Higher moments describe how fat-tailed and lopsided the outcomes are.
- Trade volume: the number of shares traded in a period. Market risk here means the risk from overall market movements.
- Macroeconomic variables: economy-wide measures such as inflation, interest rates or GDP growth.
- Only the abstract is provided; the full derivations and empirical tests are not in the text. · level: research-level

<details><summary>Original abstract</summary>

We discuss three obstacles that forbid deriving economically justified forecasts of portfolio variance and risks and thus bar optimal portfolio selection. 1. We show that Markowitz's variance describes the portfolios traded at the exchange only in the approximation of constant volumes of consecutive trades. We derive the market-based variance that accounts for random volumes of consecutive trades. 2. We show that the measure of risks that actual future returns and variances may deviate from their current forecasts depends on the predictions of up to 4th statistical moments of values and volumes of successive trades with portfolio securities. 3. We explain that the assessments of these market risks depend on corresponding forecasts of up to the 4th statistical moments of macroeconomic variables, which are almost absent. That essentially limits the econometric basis and theoretical economic rationale of the predictions of portfolio variance and market risks. Without econometrically and economically justified forecasts of market risks, optimal portfolio selection becomes more of an investment artwork of empirical anticipations and AI methods.

</details>

## Signal processing

### [Improving Noise Robustness in Frame-Potential-Based Graph Signal Sampling](https://arxiv.org/abs/2612.16814)
*Jana M. Hauer, Michael T. Schaub Vincent P. Grande* · `eess.SP` · arXiv:2612.16814v1 · relevance 0.17

- **In one sentence**: The paper proposes two noise-aware node-sampling strategies, pruning low-energy nodes and a noise-dependent penalty, that improve on normalized frame-potential sampling for reconstructing bandlimited graph signals under additive noise, and extends the approach to edge sampling on simplicial complexes.
- **In plain words**: The paper studies how to pick a small set of points (nodes) on a network so that a smooth signal living on that network can be rebuilt from measurements at those points. Standard selection methods favor measurements that are mutually independent but can pick weak, low-energy measurements that are easily corrupted by noise. The authors propose two ways to balance independence against measurement strength, and report better reconstruction accuracy than the normalized method in low- and high-noise settings, according to the text.
- **Why it matters**: Choosing where to measure on a network matters for sensor placement and data collection on irregular domains, and noise is a practical concern there. The text reports gains on benchmark synthetic and real-world data, but the summary provides no details on size of improvement, so its practical significance is not established here.
- **Background needed**: - Graph signal: values attached to nodes of a network (e.g., sensors or road junctions).
- Bandlimited signal: a signal that varies smoothly, described by only a few low-frequency components of the graph.
- Graph Fourier basis: the set of graph-based "frequency" patterns used to describe such signals.
- Sampling: choosing which nodes to measure so the full signal can be recovered.
- Frame potential: a score measuring how close to mutually independent (orthogonal) a set of measurements is; lower is better.
- Row norm / energy: how strong a measurement is; weak measurements are more vulnerable to noise.
- Submodularity: a diminishing-returns property that makes greedy selection provably near-optimal.
- Simplicial complex: a generalization of graphs that also includes edges, triangles, etc.; edge sampling applies to flows on such structures. · level: research-level

<details><summary>Original abstract</summary>

Graph signal processing (GSP) extends classical signal-processing tools to data on irregular domains. A central problem in GSP is the reconstruction of a bandlimited graph signal based on its values on a small subset of nodes. The quality of this reconstruction depends critically on which nodes are sampled, and a common strategy for selecting the nodes is to minimize the frame potential (FP) of the sampled rows of the bandlimited graph Fourier basis. This promotes near-orthogonal measurements. However, the FP also decreases with row norm, so it is biased toward low-energy measurements, which makes reconstruction more sensitive to noise. Normalizing the rows removes this bias, but it also discards row energy, which directly governs reconstruction error under noise. In this work, we start from the mean-squared reconstruction error under additive noise, and propose two noise-aware sampling strategies that balance measurement orthogonality against measurement energy. First, a pruning strategy removes low-energy nodes before greedy optimization of the normalized FP (NFP). Second, we introduce a penalty-based approach that adjusts node weightings according to the noise level. Both objectives remain submodular and can therefore be greedily optimized with approximation guarantees. Across benchmark experiments on synthetic and real-world data, we show how our methods can improve reconstruction accuracy over normalized FP in low- and high-noise regimes. In addition, we extend the framework to edge sampling for flows on simplicial complexes.

</details>

### [HumaRadar: A High-Fidelity Differentiable Millimeter-Wave Radar Simulator for Human Sensing](https://arxiv.org/abs/2612.15604)
*Runnan Si, Raied Caromi, Samuel Berweger et al.* · `eess.SP` · arXiv:2612.15604v1 · relevance 0.12

- **In one sentence**: HumaRadar is a differentiable, physics-inspired mmWave radar simulator calibrated against NIST's large-array (64 transmit, 256 receive) human-sensing measurements, with a regional material-parameter calibration that matches spatial heatmaps and echo energy.
- **In plain words**: Radar can sense people when cameras cannot, but collecting detailed radar data needs costly, complicated hardware. This paper builds a computer simulator that generates realistic radar signals of people, and tunes it using real measurements from a large radar array built at NIST. The authors report that the simulator matches real data better across different people on two test sets (walking and gestures) than the strongest baselines they compared against.
- **Why it matters**: Simulated data could reduce the need for expensive real data collection in radar-based human sensing, which may matter for privacy-sensitive or low-visibility settings. The reported gains are modest-to-moderate percentages on two datasets, and the text does not show how well the approach transfers to other hardware or environments.
- **Background needed**: - Millimeter-wave (mmWave) radar: short-wavelength radio waves that bounce off objects, used to detect motion and shape without a camera.
- Antenna array: many small antennas working together; more receive antennas give finer spatial detail.
- Bistatic radar: transmitter and receiver placed at separate locations.
- Heatmap: a 2D image of where reflected radar energy comes from.
- Echo energy: how much signal strength returns from a target.
- Simulation calibration: adjusting model settings (here, material parameters for body regions) so simulated output matches real measurements.
- Differentiable simulator: one whose outputs can be adjusted automatically by gradient-based optimization, which makes calibration easier.
- Cross-subject evaluation: testing on people not seen during tuning, to check generalization. · level: research-level

<details><summary>Original abstract</summary>

Millimeter-wave (mmWave) radar enables reliable human sensing in settings where camera use is constrained by limited visibility or privacy concerns. However, collecting high-resolution radar data requires expensive, complex hardware, making large-scale acquisition challenging. Simulation offers a scalable way to address this shortage, but its fidelity depends on accurate modeling and calibration with high-quality real measurements. The National Institute of Standards and Technology (NIST) developed a bistatic radar platform with 64 transmit and 256 receive antennas and collected two high-resolution human sensing datasets. To our knowledge, its physical receive array is the largest publicly reported for such datasets, with approximately 5.3 times the previous maximum antenna count. Using these datasets, we develop HumaRadar, a high-fidelity, physics-inspired and differentiable mmWave radar simulator that can accurately synthesize radar signals for large antenna arrays. To reproduce both the spatial structure and strength of human reflections, we introduce a calibration strategy that optimizes regional material parameters by jointly matching simulated and measured spatial heatmaps and echo energy. Cross-subject evaluation on the Walking and Gesture datasets shows that HumaRadar improves average heatmap correlation by 7.6% and 16.8%, respectively, while reducing absolute echo energy error by 8.3% and 16.8% over the strongest evaluated baselines. Demo videos and more technical details are in supplementary materials. Project repository: https://github.com/Pervasive-Intelligence-Lab/humaradar-project

</details>

## Audio and speech

### [Adapting Speech Foundation Models for Target-Speaker ASR via Prefix-Based Enrollment-Mixture Attention](https://arxiv.org/abs/2612.17066)
*Yushi Wang, Xiaobin Rong, Zeyan Song et al.* · `eess.AS` · arXiv:2612.17066v1 · relevance 0.08

- **In one sentence**: FAME adapts pretrained speech foundation models for target-speaker ASR by prepending enrollment speech frames to mixture frames and reusing the existing self-attention layers, reporting WavLM as the strongest backbone on LibriMix-style benchmarks.
- **In plain words**: This paper looks at how to make a speech-recognition system pay attention to just one person in a recording where several people talk at once. The user supplies a short sample of that person's voice, and the system transcribes only that speaker. The authors feed the sample and the mixed recording together through a pretrained speech model, letting it compare them without adding new components, and report which pretrained models adapt best.
- **Why it matters**: Picking out one voice from overlapping speakers is a practical problem for meeting transcription and voice assistants. The text reports that WavLM beat Whisper under the conditioning methods tested, which is a useful comparison, but the evidence comes from the paper's own benchmarks (LibriMix, LibriSpeechMix, AMI-SDM, NOTSOFAR-1), so how well it carries over to other settings is unclear.
- **Background needed**: - Speech foundation model: a large model pretrained on lots of unlabeled or transcribed audio, then adapted to specific tasks.
- Target-speaker ASR: speech recognition that transcribes only a chosen speaker, given an enrollment clip of their voice.
- Acoustic mixture: a recording where multiple people talk simultaneously.
- Self-attention: a mechanism that lets each part of an input look at the other parts to weigh their relevance.
- Word error rate (WER): share of words transcribed incorrectly; lower is better. Speaker error rate (SER) here measures how often the wrong speaker is selected, per the text's transcript-based definition.
- Frozen LLM decoder: a large language model whose weights are kept fixed while it turns the speech representations into text.
- Probing: testing what information a frozen model's representations already contain, without further training. · level: research-level

<details><summary>Original abstract</summary>

Target-speaker automatic speech recognition (TS-ASR) requires a model to identify a designated speaker and recognize their speech within an acoustic mixture. Adapting speech foundation models (SFMs) for TS-ASR has largely focused on designing intricate conditioning modules, while overlooking a fundamental question: what makes a pretrained SFM inherently suitable for TS-ASR? To investigate this, we propose FAME (Foundation model Adaptation for Enrollment-Mixture Encoding), a straightforward and effective framework for adapting an SFM to produce target-speaker-conditioned representations for transcription by a frozen large language model decoder. Its core mechanism, Prefix-based Enrollment-Mixture Attention (PEMA), prepends enrollment frames to mixture frames and repurposes the pretrained self-attention layers for bidirectional cross-sequence interaction, leveraging pretrained speech modeling capabilities without introducing any new parameters. We systematically compare four speech foundation models across acoustically self-supervised (HuBERT, WavLM) and text-supervised (Whisper, AuT) paradigms. Notably, WavLM consistently outperforms the other backbones--including Whisper--under different conditioning methods. Probing and adaptation experiments further show that frozen representations perform poorly, highlighting the importance of adapting pretrained speech modeling capabilities to the target task. We also introduce a transcript-based speaker error rate (SER) to complement word error rate (WER) in assessing target-speaker selection. On LibriMix and LibriSpeechMix, FAME-WavLM achieves an overall WER of 4.64% and SER of 0.45%, with the lowest WER across all six test conditions among the evaluated systems. Further evaluation on AMI-SDM and NOTSOFAR-1 demonstrates competitive performance on real-world meeting transcription.

</details>

### [MT-Sidon: Speaker-Activity-Guided Joint Target Speech Extraction and Restoration](https://arxiv.org/abs/2612.16446)
*Wataru Nakata, Yuki Saito, Hiroshi Saruwatari* · `cs.SD` · arXiv:2612.16446v1 · relevance 0.06

- **In one sentence**: MT-Sidon extends the Sidon speech restoration model with speaker-activity guidance from a diarization model and speaker kernels, so it can extract and clean one speaker's track per pass from multi-speaker, in-the-wild monaural recordings.
- **In plain words**: Recordings of real conversations, such as online videos or phone calls, often mix several voices and are degraded by noise and distortion, and the number of speakers is usually not known. This paper describes a system that separates out each person's voice and cleans it up, using information about when each speaker is talking. The authors report that it performs competitively on cleaning single-speaker audio and performs better at pulling out one speaker from multi-speaker conversations.
- **Why it matters**: Clean per-speaker audio is a practical bottleneck for training spoken dialogue models, so a tool that produces it from ordinary recordings could be useful. The text does not give enough detail to judge how large the gain is or how it compares with other systems.
- **Background needed**: - Speech separation: splitting a mixed recording into one track per speaker.
- Speech restoration: removing noise, reverberation and other degradation so speech sounds clean.
- Diarization: a model that estimates who is speaking when in a recording.
- Target speech extraction: pulling out one chosen speaker's voice from a mixture.
- Monaural audio: a single-channel recording, with no separate microphone per speaker.
- Speaker kernels: learned conditioning signals that tell the model which speaker to restore.
- Spoken dialogue models: AI systems that converse using speech, which need clean training audio. · level: research-level

<details><summary>Original abstract</summary>

Spoken dialogue models need clean per-speaker audio. Collecting such data from in-the-wild monaural audio is challenging. This is because not only is the speech degraded, but the number of speakers is also often unknown. To acquire per-speaker clean audio from such recordings, we need a separation and restoration model that is robust to in-the-wild recordings with an unknown number of speakers. To this end, we propose MT-Sidon. MT-Sidon extends the speech restoration model Sidon to speaker-activity-guided joint target speech extraction and restoration, with the speaker activity estimated by a diarization model. To achieve this, we use speaker kernels that condition the restoration model on the estimated activity to restore one speaker's track per forward pass. We evaluated MT-Sidon on tasks ranging from single-speaker restoration to speech extraction from multi-speaker conversations. The results show competitive performance on single-speaker restoration and improved performance on speech extraction from multi-speaker conversations.

</details>

## Control systems

### [Distributed Proximal Parameterized Optimization with Applications to Safe Distributed Control](https://arxiv.org/abs/2612.15790)
*Sze Zheng Yong, Tarun Pati* · `math.OC` · arXiv:2612.15790v1 · relevance 0.10

- **In one sentence**: A continuous-time distributed algorithm, built on contraction theory, for parameterized constraint-coupled convex optimization, applied to safe distributed control of multi-agent systems.
- **In plain words**: The paper looks at how several connected agents, such as robots or vehicles, can jointly choose the best action while keeping shared safety limits, even when the problem's settings change over time. The authors propose a distributed method that runs continuously in time, keeps constraints satisfied, and needs only limited communication between agents. The abstract reports exponential convergence near the optimum and a simulated safe coordination task as the test case.
- **Why it matters**: Safe coordination of many networked agents under changing conditions is a practical concern in robotics and power or transport networks. The text does not say how it compares with existing methods, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Optimization: finding the best choice of decision variables under constraints.
- Constraint-coupled problem: each agent's choices affect shared limits that all agents must respect.
- Parameterized / time-varying problem: the problem's inputs change over time, so the solution must keep tracking them.
- Distributed algorithm: agents compute locally and exchange information with neighbors instead of using a central controller.
- Continuous time: the algorithm is described as an ongoing flow rather than discrete update steps.
- Contraction theory: a method for proving that all trajectories of a system converge toward each other, which here underpins the convergence guarantee.
- Exponential convergence: the error shrinks at a rate proportional to how far it currently is, so it decays quickly. · level: research-level

<details><summary>Original abstract</summary>

This work presents a novel distributed algorithm for solving parameterized constraint-coupled optimization problems in continuous time. Our approach, based on contraction theory, guarantees constraint satisfaction with continuous solutions, maintains efficient communication, and achieves exponential convergence arbitrarily close to the optimal solution, even when parameters change rapidly. We also apply our algorithm to safe distributed control problems, ensuring both safety and optimal performance while the system states evolve continuously. Furthermore, our method can be seen as a new distributed and violation-free approach for a class of time-varying convex optimization problems in networked systems. Simulations of a safe coordination problem in a multi-agent system demonstrate the effectiveness and efficiency of our proposed approach.

</details>

### [Asymptotically Optimal Sampling Grids for Bilinear Control Systems with Application to Open Quantum Systems](https://arxiv.org/abs/2612.16753)
*Leonardo J. Colombo, Asier Ibeas, Pedro Balaguer* · `math.OC` · arXiv:2612.16753v1 · relevance 0.07

- **In one sentence**: The paper studies how to place time-grid points optimally for piecewise-constant control of multivariable bilinear systems, derives the leading-order excess cost of N intervals (N^-2) and its sharp coefficient, extends results to free terminal time and bang-bang optima, and applies the framework to Hamiltonian-controlled Lindblad (open quantum) systems with numerical checks on a dissipative qubit.
- **In plain words**: The question is how best to chop a control signal (such as a laser pulse or steering input) into a limited number of time pieces, each held at a constant setting, so that the system reaches its goal as cheaply as possible. The authors show that near a smooth best solution, the good time grids automatically cluster their cuts more tightly where the control changes fastest, with the spacing following a specific density rule. They also give the exact leading constant for how the extra cost shrinks as more pieces are used. Numerical tests on a simple two-level quantum system are reported as consistent with this predicted behaviour.
- **Why it matters**: Choosing where to place switching times is a practical design question for quantum control and other pulse-based engineering, so a sharp asymptotic law can guide discretisation choices. The text does not show how widely the assumptions apply beyond the stated settings, and the numerical evidence is limited to one dissipative qubit.
- **Background needed**: - Bilinear control system: a system whose dynamics are linear in the state but multiplied by a control input, common in quantum and spin systems.
- Piecewise-constant control: the control signal is held fixed over each of a limited number of time intervals.
- Sampling grid: the set of time points that split the total time into those intervals.
- Asymptotic optimality: describes how the cost gap to the best possible behaviour shrinks as the number of intervals N grows; here the gap goes like N^-2.
- Hessian and coercivity: the second-derivative matrix of the cost; coercivity means the cost curves up strongly enough near the best solution to guarantee a unique, stable optimum.
- Bang-bang control: optimal control that switches abruptly between extreme values.
- Lindblad equation: the standard model of an open quantum system (one exchanging energy or information with its environment); a completely positive, trace-preserving map is a valid physical evolution of the system's state. · level: research-level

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
| Computational and systems biology | 159 | 154 | 2 |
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
