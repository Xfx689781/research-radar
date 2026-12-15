# Research digest · 2026-12-15
<!-- {% raw %} -->

New papers posted from about 2026-12-14 to 2026-12-15 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)** (Combinatorics): The paper studies random networks on n labelled nodes, where each possible network is given a probability that depends on how many small fully connected groups (cliques of size r) it contains. Graphs with fewer such groups are favoured, but no graph is ruled out. The authors show that as the network gets large, a typical random graph almost surely splits into r-1 groups with no links inside any group.
- **[Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)** (Systems and networking): The paper asks whether AI coding agents can design computer hardware components as well as the best human-published designs, with results judged in computer simulations. The authors built a test suite of fifteen design tasks, written by computer architecture PhD students, and ran six coding agents on it. They report that the agents usually write correct designs and often beat older published designs, but rarely beat improved versions that the agents could not have seen.
- **[On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)** (Topology): Researchers often describe a cloud of data points by the shapes it holds, such as loops and holes, using a method called persistent homology. This paper asks whether adding information about how points of different categories sit next to each other makes those descriptions more useful. The authors report that a specific version of this color-aware summary, called the six-pack, beat the standard approach on several prediction and ranking tasks, with the gains checked by statistical tests.

## Probability

### [Spectral asymptotics for a class of integro-differential equations arising in the theory of fractional-Green Gaussian processes](https://arxiv.org/abs/2612.20942)
*Pavel Chigansky, Marina Kleptsyna, Alexander I. Nazarov et al.* · `math.SP` · arXiv:2612.20942v1 · relevance 0.25

- **In one sentence**: The paper derives two-term eigenvalue asymptotics for a class of integro-differential spectral problems that govern L2-small ball probabilities of fractional-Green Gaussian processes, generalizing an earlier method of Chigansky and Kleptsyna (2018).
- **In plain words**: The paper studies a family of mathematical equations linked to random curves, such as a fractional Brownian motion that has been integrated several times. Such random curves tend to stay very close to zero for long stretches, and the chance of that is governed by a set of special numbers called eigenvalues. The authors extend an existing technique to estimate those numbers more precisely, giving the first two terms of their asymptotic expansion.
- **Why it matters**: Small-ball probabilities control how likely a random process stays near zero, which matters in statistics and in the theory of random functions. The text does not state specific applications beyond this setting, so its wider connections are unclear from the abstract alone.
- **Background needed**: - Gaussian process: a random function whose values follow a normal (bell-curve) distribution jointly.
- Fractional Brownian motion: a generalization of ordinary random walk-like motion with a tunable memory parameter.
- Integrated process: a process obtained by repeatedly summing (integrating) another process over time.
- Small-ball probability: the chance that a random function stays uniformly close to zero in an L2 (average-squared-size) sense.
- Eigenvalue: a special number associated with an operator; here, a sequence of these governs the small-ball behavior.
- Asymptotics: precise approximations of quantities as an index grows large; "two-term" means a leading term plus a correction.
- Integro-differential equation: an equation mixing derivatives and integrals. · level: research-level

<details><summary>Original abstract</summary>

We study spectral problems for integro-differential equations arising in the problem of $L_2$-small ball probabilities of the fractional-Green Gaussian processes similar to $m$ times integrated fractional Brownian motion. We generalize the method suggested in [Chigansky, Kleptsyna, 2018], and obtain the two-term eigenvalue asymptotics for such equations.

</details>

### [On the identifiability of autonomous stochastic differential equations from time marginals](https://arxiv.org/abs/2612.19814)
*Penghao Yu, Qianxiao Li* · `math.PR` · arXiv:2612.19814v1 · relevance 0.20

- **In one sentence**: The paper asks whether observing only the time-indexed marginal distributions of an autonomous SDE started from a single initial density pins down its drift and diffusion, and shows this holds generically (comeager set of initial densities) and, for heat flow on the flat torus, on an open dense set in L^1.
- **In plain words**: The paper studies a random process that moves over time, such as a particle jiggling under forces. If you only see snapshots of where the process's probability spread is at each time, can you work out the exact rules driving it? The authors show that, for most starting spreads, the snapshots do determine those rules, and they report numerical experiments suggesting the rules can be recovered in practice.
- **Why it matters**: Recovering hidden dynamics from snapshot data is a basic question in system identification and inverse problems, so a clean identifiability result matters for interpreting such data. The text does not say how the result connects to specific applications, so the practical reach is unclear from the abstract alone.
- **Background needed**: - A stochastic differential equation (SDE) describes a process whose motion has a deterministic push (drift) and random jiggling (diffusion matrix) that depend on the current position.
- The marginal law at time t is the probability distribution of the process's position at that time, ignoring its path.
- Identifiability means that different equations cannot produce the same observed data.
- "Comeager" (in the sense of Baire category) means the exceptional set is topologically small; a comeager set is a 'generic' or 'typical' set, not necessarily one of full measure.
- Uniform ellipticity means the diffusion is non-degenerate everywhere, so noise acts in all directions.
- Heat flow on the flat torus is the diffusion of heat on a periodic box-like space; it serves as a special, well-understood case.
- L^1 is the space of integrable functions, and BC^2 is bounded functions with two bounded derivatives. · level: research-level

<details><summary>Original abstract</summary>

For a system driven by an autonomous stochastic differential equation, we study whether the marginal laws over time from a single initial distribution determine the state-dependent drift and diffusion matrix. For SDE in $\mathbb R^d$, considering initial densities in $BC^2(\mathbb R^d)$ equipped with the $\|\cdot\|_{BC^2}+\|\cdot\|_{L^1}$ norm, we prove that for each SDE with sufficiently smooth drift and diffusion satisfying uniform ellipticity, a comeager set of initial densities generates marginals that uniquely identify the SDE. We also prove that for special cases, such as heat flow on the flat torus, such set of initial densities can be strengthened from being comeager to being $L^1$-open and dense. Numerical experiments support the recovery of the dynamics in practice.

</details>

## Differential geometry

### [The sharp isoperimetric inequality for minimal surfaces in arbitrary codimension](https://arxiv.org/abs/2612.22244)
*Yuxiang Li, Yunqing Wu, Jie Zhou* · `math.DG` · arXiv:2612.22244v1 · relevance 0.28

- **In one sentence**: The paper proves the sharp isoperimetric inequality 4πA ≤ L² for compact immersed minimal surfaces in R^n for every codimension n ≥ 2, with equality exactly for embedded round planar disks, and derives matching sharp Sobolev inequalities.
- **In plain words**: The paper studies soap-film-like surfaces: shapes that are locally area-minimizing in the sense of having zero mean curvature, placed in ordinary space of any dimension. It asks how large a surface's area can be compared with the length of its boundary curve. The authors show that the classical circle-versus-area bound still holds for these surfaces, with equality only for a flat round disk.
- **Why it matters**: The result extends a classical geometric inequality from familiar two-dimensional surfaces in space to surfaces of arbitrary codimension, which is a natural generalization in geometric analysis. The text also mentions corresponding sharp Sobolev inequalities, which are tools used widely in analysis and partial differential equations; the wider implications beyond these are not described in the text.
- **Background needed**: - Isoperimetric inequality: among shapes with a given boundary length, the circle encloses the most area; here written as 4πA ≤ L².
- Minimal surface: a surface with zero mean curvature, such as a soap film; locally it minimizes area under its boundary constraints.
- Immersed surface: a surface allowed to pass through itself, described by a map from a parametrized domain into space rather than as a non-self-intersecting set.
- Codimension: the number of extra dimensions the surface sits in beyond its own dimension; here arbitrary n ≥ 2 is allowed.
- Sharp inequality: one where the constant cannot be improved, with equality attained by a specific extremal shape.
- Sobolev inequality: a bound relating a function's size to the size of its gradient, a standard tool in analysis. · level: research-level

<details><summary>Original abstract</summary>

We prove the sharp isoperimetric inequality $4\pi A\le L^2$ for compact immersed minimal surfaces in $\R^n$ for every $n\ge 2$. Equality characterizes embedded round planar disks. We also obtain corresponding sharp Sobolev inequalities.

</details>

### [Inspections of Isotropic Curvature in Left Invariant Sprays](https://arxiv.org/abs/2612.21133)
*Aleksi T. Kovanen* · `math.DG` · arXiv:2612.21133v1 · relevance 0.24

- **In one sentence**: The paper studies when left invariant sprays on a Lie group have isotropic Riemann curvature operator, reduces this question to the Lie algebra, gives a complete characterization for the bi-invariant case, and builds further examples via an operator ansatz.
- **In plain words**: The paper asks when a certain geometric structure, called a left invariant spray on a Lie group, has curvature that looks the same in every direction, a property called isotropic curvature. The authors show that this property can be checked using the algebra attached to the group, rather than the full curved space. They give a complete answer for one special family (bi-invariant sprays) and new algebraic tests and examples for the wider class.
- **Why it matters**: Isotropic curvature is a classical notion, and the paper turns it into concrete algebraic conditions that can be checked on specific examples. The text does not say what wider applications this has, so its broader significance is unclear from the summary alone.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations in space.
- Lie algebra: the linear-algebra object that captures the group's structure near its identity point.
- Spray: a generalization of a geometric flow rule (a second-order differential equation on the tangent bundle) that generalizes geodesics, the paths of shortest distance, to Finsler-type spaces.
- Left invariant: the structure looks the same when viewed from any point of the group, under left multiplication.
- Riemann curvature operator: a linear map that encodes how the space bends in each pair of directions.
- Isotropic curvature: the curvature has the same strength in every direction (the operator is a multiple of a standard form).
- Bi-invariant: the structure is invariant under both left and right multiplication.
- Operator ansatz: an assumed form for an operator, used to construct examples. · level: research-level

<details><summary>Original abstract</summary>

The concern of this paper is when a left invariant spray on a Lie group exhibits isotropic curvature. That is, when its Riemann curvature operator is isotropic. We first show that this quality is determined in the Lie algebra of the Lie group. We use this to localize the study to the Lie algebra and from there develop algebraic characterizations of isotropic curvature. For the bi-invariant spray of a Lie group, we give a complete characterization. For the broader case, we use an operator ansatz to build left invariant sprays that may be approached algebraically. This gives us more characterizations and examples of isotropic curvature among the left invariant sprays.

</details>

## Partial differential equations

### [Regularity theory for nonhomogeneous nonlocal equations with degenerate weights](https://arxiv.org/abs/2612.22659)
*Sanjit Biswas, Prashanta Garain* · `math.AP` · arXiv:2612.22659v1 · relevance 0.20

- **In one sentence**: The paper proves regularity results (local boundedness, Harnack and weak Harnack inequalities, local Hölder continuity, and semicontinuity) for solutions of nonhomogeneous purely nonlocal weighted fractional p-Laplace equations with Muckenhoupt A_p weights, using De Giorgi–Moser methods.
- **In plain words**: This is a mathematical study of a class of equations that describe how a quantity spreads or balances in a space where interactions happen over long distances, with the rate of spread depending on position through a weight. The authors give conditions on the extra forcing term that let them prove that solutions behave smoothly and in a controlled way, for example that they stay bounded and vary continuously. The text says these results also include new weak Harnack inequalities and semicontinuity statements, even for the simpler homogeneous version of the equation.
- **Why it matters**: Regularity results tell us that solutions of hard nonlinear equations cannot be too wild, which is the groundwork for existence, stability and numerical work. The paper's claim of extending the theory to nonhomogeneous, weighted, nonlocal settings is a specialist advance; its wider applications are not discussed in the given text.
- **Background needed**: - Partial differential equations: equations relating a function to its rates of change in several variables.
- Nonlocal operator: the value at a point depends on values across the whole domain, not just nearby points (the fractional Laplacian is the standard example).
- p-Laplacian: a nonlinear operator whose behaviour is governed by an exponent p; here p is between 1 and infinity.
- Weight and Muckenhoupt A_p class: a positive function that reweights space, with a technical condition ensuring it behaves well under averaging.
- Regularity: properties such as boundedness and continuity of solutions.
- Harnack inequality: a two-sided control saying a nonnegative solution's values at nearby points are comparable.
- De Giorgi–Moser theory: a classical method for deriving these properties from integral estimates.
- Semicontinuity: a one-sided form of continuity for functions. · level: research-level

<details><summary>Original abstract</summary>

In this article, we establish regularity results for the following class of purely nonlocal weighted quasilinear equations induced by the fractional $p$-Laplace operator with Muckenhoupt $A_p$ weights $w$, that is $$ (-\Delta_{p,w})^s\,u=\mathcal{F}(x,u)\text{ in }\Omega, $$ where $(-\Delta_{p,w})^s$ is the weighted fractional $p$-Laplace operator and $\Omega\subset \mathbb{R}^n$ is a bounded domain with $n\geq 2$, and the parameters $s\in(0,1)$,\, $p\in(1,\infty)$. We provide sufficient conditions on the nonhomogeineity $\mathcal{F}$ to deduce regularity results including local boundedness, Harnack inequalities, local H\"older continuity, and semicontinuity properties. These results significantly advances the regularity theory for nonlocal weighted equations by addressing the nonhomogeneous setting and establishing new weak Harnack inequalities and semicontinuity results even for the associated homogeneous equation. Our approach is based on the De-Giorgi-Moser theory.

</details>

### [Generic regularity for the classical obstacle problem in dimension six](https://arxiv.org/abs/2612.20733)
*Yuanyang Hu* · `math.AP` · arXiv:2612.20733v1 · relevance 0.17

- **In one sentence**: The paper proves Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six: for almost every parameter in a suitable continuous family of solutions, the interior free boundary is locally real analytic.
- **In plain words**: The obstacle problem asks for the shape of a stretched membrane pressed against an obstacle, and the boundary between the touching and non-touching regions is the free boundary. This paper studies how smooth that boundary is when the solution is varied continuously through a family. The authors show that in six-dimensional space, for almost every value of the parameter, the boundary is as smooth as possible (locally real analytic), under a growth condition on the boundary data.
- **Why it matters**: Schaeffer's conjecture predicted that irregular free boundaries occur only for a small set of parameters, and this result confirms that prediction in one specific dimension. The text does not say how far the method extends to other dimensions, so its wider reach is unclear from this abstract alone.
- **Background needed**: - Obstacle problem: finding the lowest-energy surface that stays above a given obstacle; it models things like elastic membranes, fluid filtration, and financial pricing.
- Free boundary: the unknown interface between the region where the solution touches the obstacle and where it does not.
- Regularity: how smooth a boundary or function is; "locally real analytic" is the highest common level of smoothness, meaning locally it can be written as a convergent power series.
- Generic: holding for all parameter values except a set of measure zero (almost every value).
- Dimension six: the result is specific to this number of spatial dimensions; the abstract does not address other dimensions.
- Schaeffer's conjecture: a prediction from the 1970s about when such boundaries are smooth for typical parameters. · level: research-level

<details><summary>Original abstract</summary>

We prove Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six. For continuous increasing families of solutions whose boundary data increase at least linearly on compact subsets of their positivity sets, the interior free boundary is locally real analytic for almost every parameter.

</details>

## Harmonic analysis

### [The Lebesgue Differentiation Theorem under Renorming in Infinite Dimensions](https://arxiv.org/abs/2612.20851)
*Zhouzhe Wang* · `math.FA` · arXiv:2612.20851v1 · relevance 0.17

- **In one sentence**: The paper gives necessary and sufficient conditions for the Lebesgue differentiation theorem to hold under arbitrary equivalent renormings of infinite-dimensional Banach spaces, framed as a first step linking infinite-dimensional measure theory with Banach space geometry.
- **In plain words**: The paper asks when a basic fact about averages, namely that averages over shrinking regions settle down to the value at a point, still holds in infinite-dimensional spaces once the way distance is measured is changed. The authors state that they find necessary and sufficient conditions for this to hold. The abstract also says the results give an infinite-dimensional reading of dimension-free estimates from classical harmonic analysis.
- **Why it matters**: The work tries to connect two areas, measure theory in infinite dimensions and the geometry of Banach spaces, which may matter for both. The abstract describes it as a first step, so its broader reach is not yet clear from this text alone.
- **Background needed**: - Lebesgue differentiation theorem: averages of a function over small balls around a point converge to the function's value at that point (almost everywhere).
- Banach space: a complete normed vector space, possibly infinite-dimensional.
- Renorming: changing the norm (way of measuring length) on a space while keeping it equivalent, so the same sets are bounded and the same convergence notions apply.
- Infinite-dimensional measure theory: many finite-dimensional tools, such as Lebesgue measure, do not carry over directly, so results can behave very differently.
- Dimension-free estimates: bounds in harmonic analysis that do not depend on the number of dimensions. · level: research-level

<details><summary>Original abstract</summary>

This paper constitutes a first step toward establishing a connection between measure theory in infinite dimensions and the geometry of Banach spaces. To this end, we establish necessary and sufficient conditions for the validity of the Lebesgue differentiation theorem under arbitrary equivalent renormings of infinite-dimensional spaces. Our results also provide an infinite-dimensional interpretation of dimension-free estimates in classical harmonic analysis.

</details>

### [On maximal Fourier multipliers over dyadic blocks](https://arxiv.org/abs/2612.22207)
*Anna Kamont, Grigori A. Karagulyan, Michael T. Lacey* · `math.CA` · arXiv:2612.22207v1 · relevance 0.17

- **In one sentence**: The paper shows that maximal operators built from Fourier projections onto unions of dyadic rectangles have the same L^p and weak L^p norms, up to constants, as the corresponding maximal operators for the d-dimensional Haar system, and derives a sharp (log N)^{d/2} bound for maximal operators over N dyadic block multipliers.</one_liner>
<parameter name="plain">The paper studies a family of "filters" that cut up signals by frequency, where each filter keeps a chosen collection of frequency boxes. It asks how large the worst-case output can be when we take the pointwise biggest result over many such filters, and it compares this to a simpler system of step-like wave patterns called Haar functions. The main finding is that the two problems behave the same way up to constant factors, which lets known Haar results transfer to the Fourier setting.</plain>
<why>The transfer principle means that facts about the simpler Haar system can be reused for Fourier projections, and the stated sharp bound (log N)^{d/2} gives a precise answer for the N-block case. The text does not discuss wider applications, so the reach beyond this setting is unclear from the excerpt alone.</why>
<background>
- Fourier multiplier: an operator that multiplies the frequency content of a function by a chosen mask, here an indicator of a set of frequencies.
- Dyadic rectangle: a box in frequency space whose side lengths are powers of two, arranged in a grid.
- Haar system: a basis of simple step functions on dyadic intervals, often used as a model for harder operators.
- Maximal operator: takes, at each point, the supremum over a family of operators; its size is measured by L^p and weak L^p norms.
- Operator norm up to constants: two quantities are comparable, differing only by a factor depending on dimension d and exponent p.
- Sharpness: the exponent (log N)^{d/2} cannot be improved in general.
</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Let $\{G_k\}_{k\ge1}$ be a sequence of subsets of $\mathbb{R}^d$, each of which is a union of dyadic rectangles $D_{\mathbf{n}}=\{\xi:\ 2^{n_j}<|\xi_j|\le 2^{n_j+1},\ 1\le j\le d\}$, $\mathbf{n}\in\mathbb{Z}^d$, and let $\mathcal{T}_{G_k}$ be the Fourier projection $\widehat{\mathcal{T}_{G_k}f}=\mathbf{1}_{G_k}\widehat f$. We prove that the maximal operator $\mathcal{T}^*f=\sup_k|\mathcal{T}_{G_k}f|$ has the same $L^p$ and $L^{p,\infty}$ operator norms, up to constants depending only on $d$ and $p$, as the corresponding maximal operator $\mathcal{H}^*f=\sup_k|\sum_{\mathbf{n}:\,D_{\mathbf{n}}\subset G_k}\Delta H_{\mathbf{n}} f|$ associated with the $d$-dimensional Haar system, where $\Delta H_{\mathbf{n}}$ is the orthogonal projection onto the $\mathbf{n}$-th block of Haar functions. More generally, the same transference principle holds for an arbitrary family of multipliers that are constant on dyadic rectangles, and for a broad class of kernel operators. As applications we obtain the sharp bound $(\log N)^{d/2}$ for the maximal operators over $N$ dyadic block multipliers on $\mathbb{R}^d$.

</details>

## Complex analysis

### [Measured uniformization on the Demailly-Semple tower](https://arxiv.org/abs/2612.22871)
*Florian Rettaroli* · `math.CV` · arXiv:2612.22871v1 · relevance 0.17

- **In one sentence**: The paper builds families of Riemann surfaces from positive dd^c-closed currents on the Demailly-Semple tower of a compact complex manifold with a holomorphic subbundle, and uses them to get stationary measures, optimal curvature bounds, and a hyperbolicity criterion (for V = T_X, compact Kähler) via the geometric index of Dinh, Nguyen and Vu.</one_liner>
<plain>The paper concerns whether the local geometry of a complex space (a shape with complex coordinates) forces it to behave like a hyperbolic, negatively curved space. The authors turn certain mathematical "flow-like" objects, called currents, into families of curved surfaces and into a probability distribution over power series describing those surfaces. From this they derive a bound on curvature and a proposed equivalence between hyperbolicity and a positivity condition, for compact Kähler manifolds.</plain>
<why>The text claims to prove Demailly's conjecture on negative jet curvature for subbundles and an equivalence for hyperbolicity in the tangent-bundle case, which are established open questions in complex geometry. Whether these claims hold depends on the full proofs, which the summary does not show, so their strength is not yet assessed here.</why>
<background>
- Complex manifold: a space locally modelled on complex numbers, a higher-dimensional analogue of a Riemann surface.
- Riemann surface: a one-dimensional complex manifold; the paper builds these over the base space.
- Hyperbolic: in this setting, roughly, the space carries no non-constant entire curves (curves defined on the whole complex plane), which is closely tied to negative curvature.
- Holomorphic subbundle: a smoothly varying family of complex tangent directions inside the tangent bundle.
- Demailly-Semple tower: an iterated bundle of jets (higher-order data about curves through points) built over the manifold.
- Currents: generalized surfaces or flows acting on test forms; positive dd^c-closed currents are a special well-behaved class.
- Curvature bound and stationary measure: a measure invariant under the dynamics, used here to average over disks.
- Kähler: a compatibility condition between the complex and metric structure, standard in this field.
- Geometric index: a quantity introduced by Dinh, Nguyen and Vu, whose positivity is the proposed criterion.</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

Let $X$ be a compact complex manifold and $V\subset T_X$ a holomorphic subbundle of positive rank. We show how to recover a family of Riemann surfaces from a compatible system of positive directed $dd^c$-closed currents on the Demailly-Semple tower of $(X,V)$. The traces of the currents give a probability distribution on Taylor series of local graphs. If the tautological degrees are bounded above, almost every series converges. Moving the centre along a convergent graph and along its successive lifts gives a surface of immersed curve germs at each level. A cusp in $X$, for instance, may already be smooth on the first lift. Tangent lift embeds each surface as an open subset of the next. Their union is a Riemann surface over $X$. If, in addition, $(X,V)$ is hyperbolic, we take the universal covering disk of each such surface. We pass from base area to Poincar\'e area and average over rotations. This gives a stationary measure on the projected disks. Its mass is half the limiting degree. If the system is extreme, logarithmic averages of the lifts of a single disk recover all the currents simultaneously. The least limiting degree gives the optimal curvature bound for the dual tautological bundles in the directed directions. We deduce Demailly's conjecture on negative jet curvature for holomorphic subbundles. For $V=T_X$ and $X$ compact K\"ahler, we prove that hyperbolicity is equivalent to positivity of the geometric index of Dinh, Nguyen and Vu.

</details>

### [The Denjoy-Wolff Theorem for Hilbert Geometries](https://arxiv.org/abs/2612.21224)
*Bas Lemmens, Cormac Walsh* · `math.MG` · arXiv:2612.21224v1 · relevance 0.14

- **In one sentence**: The paper proves the Karlsson–Nussbaum conjecture that, for a fixed-point-free nonexpansive map on a finite-dimensional Hilbert metric space, all accumulation points of all orbits lie in a single convex subset of the boundary, mirroring the classical Denjoy–Wolff theorem.
- **In plain words**: The paper concerns repeated application of a map that moves points in a bounded region without ever fixing a point, and where the points visited by these repeated steps tend to settle. Earlier work showed the long-run points end up on the edge of the region; the conjecture was that they all collect inside one convex piece of that edge. The note gives a proof of this conjecture, which the author says was found with AI tools.
- **Why it matters**: It settles a question posed by two researchers and links a geometry setting (Hilbert metric spaces) to the classical Denjoy–Wolff theorem from complex dynamics. The text does not indicate further applications, so its wider reach is unclear.
- **Background needed**: - Hilbert metric: a way of measuring distance inside a convex region, where distances blow up near the boundary.
- Nonexpansive map: a map that never increases distances between points.
- Fixed point: a point the map leaves unchanged; "fixed-point-free" means there is none.
- Orbit: the sequence of points obtained by applying the map repeatedly to a starting point.
- Accumulation point: a point that the orbit gets arbitrarily close to infinitely often.
- Boundary and convexity: the edge of the region, and the property that a segment between two points in a set stays in that set.
- Denjoy–Wolff theorem: a classical result on where iterates of holomorphic self-maps of the disc go, which this result is modeled on. · level: research-level

<details><summary>Original abstract</summary>

Given a fixed-point-free nonexpansive mapping $f$ on a finite-dimensional Hilbert metric space $D$, it is known that all accumulation points of each orbit $\mathcal{O}(f;x)=\{f^n(x): n\geq 0\}$ lie inside $\partial D$. In analogy to the classical Denjoy-Wolff theorem in complex dynamics, it was conjectured by Karlsson and Nussbaum independently that there exists a convex subset of $\partial D$ that contains all the accumulation points of all orbits. In this note we present a proof of this conjecture, which was discovered using AI tools.

</details>

## Operator algebras and spectral theory

### [Primeness for von Neumann algebras arising from negatively curved groups](https://arxiv.org/abs/2612.21612)
*Ionut Chifan* · `math.OA` · arXiv:2612.21612v1 · relevance 0.30

- **In one sentence**: The paper proves that group von Neumann algebras of countable nonamenable exact groups with an unbounded quasi-cocycle into a mixing weakly-ℓ² representation (including all exact acylindrically hyperbolic groups) are prime, and establishes the infinite-index conjecture from CKP for these groups and for their group measure space analogues.
- **In plain words**: The paper is about operator algebras, which are infinite-dimensional analogues of matrix algebras built from symmetries of a group. It asks when such an algebra cannot be split into a tensor product (a "product" of two large pieces that do not interact). For a broad class of groups with a strong negative-curvature-like geometry, the authors show that the algebra cannot be split this way, and they prove a stronger version of a conjecture from earlier work for these groups.
- **Why it matters**: Primeness results settle whether these algebras have any hidden product structure, which is a basic structural question in the field. The approach combines geometric group theory tools with a spectral gap argument and a new averaging technique, so it may be of interest to researchers working on the link between group geometry and operator algebras. I am not certain of the wider reach beyond this area based on the text alone.
- **Background needed**: - Group von Neumann algebra L(G): an algebra of operators built from a countable group G acting on a Hilbert space; it encodes the group's symmetries.
- Tensor product of algebras: a way of combining two algebras; "prime" means no such nontrivial splitting into two diffuse (atomless, large) pieces.
- Nonamenable and exact groups: technical classes of groups; nonamenable roughly means the group is "large" in a precise averaging sense.
- Acylindrically hyperbolic groups: groups with a negatively curved, tree-like geometry; a main example class.
- Quasi-cocycle and mixing weakly-ℓ² representation: technical geometric and representation-theoretic tools used to measure how the group acts.
- Group measure space algebra L∞(X,μ) ⋊ G: the analogous algebra built from a measure-preserving action of G on a probability space.
- Spectral gap argument: a technique using the spectrum (eigenvalue structure) of an operator to obtain estimates. · level: research-level

<details><summary>Original abstract</summary>

We prove that the group von Neumann algebra $\mathrm L(G)$ of every countable nonamenable exact group $G$ admitting an unbounded quasi-cocycle into a mixing weakly-$\ell^2$ orthogonal representation is prime, i.e., it cannot be decomposed as a tensor product of two diffuse von Neumann algebras. In fact, we establish the stronger infinite-index conjecture from \cite{CKP} for all exact groups in this class, as well as its analogue for group measure space von Neumann algebras $L^\infty(X,\mu)\rtimes G$ arising from free ergodic probability measure preserving actions $G\curvearrowright(X,\mu)$. In particular, our results apply to all countable exact acylindrically hyperbolic groups. Our approach combines techniques from geometric group theory developed in \cite{DGO,HO} and the spectral gap argument from \cite{CS} with a new averaging technique over one tensor factor.

</details>

### [On coherent states on quantum groups](https://arxiv.org/abs/2612.20516)
*Piotr M. So{\l}tan* · `math.OA` · arXiv:2612.20516v1 · relevance 0.21

- **In one sentence**: A streamlined C*-algebraic treatment of coherent states on compact quantum groups (stabilizer subgroups, quantum homogeneous spaces, resolution of identity, reproducing kernels), followed by a non-compact example built from an infinite-dimensional representation of the quantum Euclidean group E_q(2).
- **In plain words**: This paper is about "coherent states," a way of building special families of quantum states from a single starting vector by letting a symmetry group act on it, here in the setting of quantum groups (a noncommutative generalization of symmetry groups). The authors first give a cleaned-up, self-contained account of this theory for compact quantum groups, then construct a new example on a non-compact quantum group, E_q(2). They study its stabilizer (the part of the symmetry that leaves the state unchanged), an identity expressing the states as a complete set, and the associated reproducing kernel.
- **Why it matters**: Coherent states link symmetry, representation theory and quantum physics, and extending them to quantum groups is a natural step in operator algebra research. The text itself does not say what applications it targets, so any wider impact is uncertain from this abstract alone.
- **Background needed**: - Quantum state: in operator algebra terms, a positive linear functional normalized on a C*-algebra of observables.
- Quantum group: a noncommutative generalization of a symmetry group (a group of transformations), described by an algebra of functions that need not be commutative.
- Compact vs non-compact: compact quantum groups have finite-volume, bounded-type structure; non-compact ones (like E_q(2), a quantum version of the Euclidean motion group of the plane) are harder to handle analytically.
- Coherent state: a state obtained by applying group symmetries to one fixed vector; the family is often used as an overcomplete basis.
- Stabilizer subgroup: the symmetries that leave a given state unchanged; quotienting by it gives a homogeneous space.
- Resolution of identity: an integral formula writing the identity operator as an average over the coherent states.
- Reproducing kernel: a function that recovers any state in the associated space from its values, central to the structure of the family.
- Irreducible representation: a basic building block of how a group acts on a vector space. · level: research-level

<details><summary>Original abstract</summary>

We present a self-contained and thoroughly streamlined account of the theory of coherent states on compact quantum groups on $\mathrm{C}^*$-algebra level specifically addressing issues such as the stabilizer (quantum) subgroup of a state and the corresponding quantum homogeneous space, the resolution of identity and the reproducing kernel associated with a family of coherent states. Next, motivated by this theory we construct an example of a family of coherent states on the non-compact locally compact quantum group $\mathrm{E}_q(2)$. There coherent states arise from a vector in an infinite-dimensional irreducible representation of $\mathrm{E}_q(2)$. We study the stabilizer subgroup prove the resolution of identity formula and discuss the behavior of the associated reproducing kernel paying close attention to various technical issues arising in the operator algebraic framework.

</details>

## Algebra

### [A sharp nilpotency bound for flat symplectic Lie algebras](https://arxiv.org/abs/2612.22919)
*Charif Bourzik, Othmane Dani, Mehdi Nabil et al.* · `math.DG` · arXiv:2612.22919v1 · relevance 0.25

- **In one sentence**: The paper proves that flat symplectic Lie algebras have nilpotency class at most four, characterizes flatness for split cotangent extensions of left-symmetric algebras, and gives an 18-dimensional example of class exactly four showing the bound is sharp.
- **In plain words**: The paper studies a special class of algebraic structures, called flat symplectic Lie algebras, which combine a geometric "area-preserving" form with an extra symmetry condition. The authors show that every such structure is "nilpotent" with a bounded depth: repeated brackets eventually vanish, and they vanish after at most four steps. They also give an explicit 18-dimensional example that needs all four steps, so the bound cannot be lowered.
- **Why it matters**: A sharp, explicit bound is a concrete structural result: it tells specialists exactly how far the nilpotency class can go in this family, and the example confirms it is not just an overestimate. The text does not say how it relates to wider applications, so any connection beyond this algebraic setting is unclear from the text alone.
- **Background needed**: - Lie algebra: a vector space with a bracket operation [x,y] that is antisymmetric and satisfies the Jacobi identity; think of it as a way to measure how motions fail to commute.
- Nilpotency class: how many nested brackets it takes before everything collapses to zero; a smaller class means a "simpler" structure.
- Symplectic form: a non-degenerate skew-symmetric bilinear form, the algebraic version of the area-preserving structure used in classical mechanics.
- Left-symmetric (pre-Lie) algebra: a product satisfying a particular associativity-like identity; flatness asks that the symplectic form induce such a product.
- Cotangent extension: a standard construction that builds a symplectic Lie algebra from a given algebra and its dual space.
- Sharpness: the bound is attained by an example, so it cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

A symplectic Lie algebra is called flat if its natural symplectic product is left-symmetric. In this paper, we prove that every flat symplectic Lie algebra has nilpotency class at most four. Moreover, we characterize flatness for split cotangent extensions of left-symmetric algebras. Finally, using this characterization, we construct an explicit $18$-dimensional example whose nilpotency class is exactly four, showing that the bound is sharp.

</details>

### [The universal cosovereign Hopf algebras of Kac type are distribution separated](https://arxiv.org/abs/2612.22076)
*Julien Bichon (LMBP)* · `math.QA` · arXiv:2612.22076v1 · relevance 0.23

- **In one sentence**: The paper proves that the universal cosovereign Hopf algebras of Kac type are distribution separated, meaning their augmentation ideal is residually nilpotent, over an arbitrary base field, extending a complex-field result of Franz, Freslon and Skalski.
- **In plain words**: This is a pure mathematics paper about a family of algebraic objects called Hopf algebras, which describe symmetry in a generalized sense. The authors ask whether a certain "size" structure inside these objects shrinks down to nothing in a controlled way, a property they call being distribution separated. They show that this property holds no matter which base field of numbers is used, not only the complex numbers where it was previously known.
- **Why it matters**: The text is short and gives no applications, so its wider importance is unclear from the abstract alone. It mainly strengthens an earlier result by removing the restriction to complex numbers, which may matter to researchers studying quantum groups and their representations.
- **Background needed**: - Hopf algebra: an algebra with extra structure (comultiplication, antipode) that generalizes groups of symmetries.
- Universal cosovereign Hopf algebra of Kac type: a specific universal construction in the theory of quantum symmetry, defined by generators and relations.
- Augmentation ideal: the kernel of the counit map, the part of the algebra that measures deviation from the trivial case.
- Residually nilpotent: the successive powers of the augmentation ideal intersect to zero, so the structure is "separated" by finite-level quotients.
- Base field: the field of scalars (e.g. rationals, complex numbers) over which the algebra is built. · level: research-level

<details><summary>Original abstract</summary>

We show that the universal cosovereign Hopf algebras of Kac type are distribution separated, in the sense that their augmentation ideal is residually nilpotent. This holds over any base field, and generalizes a previous result of Franz, Freslon and Skalski, who worked over the field of complex numbers.

</details>

## Representation theory

### [Twisted equivariant HKR theorem and the small quantum group](https://arxiv.org/abs/2612.21171)
*Nicolas Hemelsoet* · `math.QA` · arXiv:2612.21171v1 · relevance 0.17

- **In one sentence**: The paper proves that the twisted HKR isomorphism (Kontsevich, Calaque–Van den Bergh) is compatible with actions of affine algebraic groups on smooth quasi-projective varieties, and uses this to show that the Bezrukavnikov–Lachowska description of Hochschild cohomology of a small quantum group block becomes a ring isomorphism after twisting by the Todd class of the parabolic Springer resolution.
- **In plain words**: This paper is about a precise dictionary between two mathematical objects: a family of algebraic symmetries of a space, and a structure called Hochschild cohomology that measures how an algebra can be deformed. The authors show that a known translation between these two sides still works when the space carries a group action, using a naturality argument (a check that the translation respects all the maps involved). As a result, a known description for blocks of a small quantum group becomes multiplicative after a correction factor, the Todd class, is included; for the principal block that correction is trivial.</plain>
<parameter name="why">The result sharpens a known correspondence between representation theory of quantum groups and geometry of Springer resolutions, and it clarifies when the correspondence respects multiplication. The text does not say what further applications it has, so its wider impact is unclear from this excerpt alone.
- **Background needed**: - Algebraic group: a group of symmetries described by polynomial equations, acting on a geometric space.
- Smooth quasi-projective variety: a well-behaved geometric space, locally described by polynomials, that is smooth (no singular points) and of a mild global type.
- Hochschild cohomology: an invariant of an algebra that encodes its possible deformations.
- HKR isomorphism: a classical identification relating Hochschild cohomology to differential forms and polyvector fields on a space; the twisted version adds a correction term.
- Todd class: a characteristic class from geometry, a correction factor built from the shape of the space.
- Small quantum group: a finite-dimensional deformation of a Lie group's representation theory at a root of unity, split into blocks.
- Springer resolution: a smooth geometric space that resolves singularities of nilpotent cones and relates to representation theory.
- Ring isomorphism: a one-to-one correspondence that preserves both addition and multiplication. · level: research-level

<details><summary>Original abstract</summary>

We show that the twisted Hochschild--Kostant--Rosenberg isomorphism of Kontsevich and Calaque--Van den Bergh is compatible with the action of any affine algebraic group on a smooth quasi projective variety. The proof is a naturality argument. As a consequence, the Bezrukavnikov-Lachowska description of the Hochschild cohomology of a block of the small quantum group becomes a ring isomorphism after a twist by the Todd class of the corresponding (parabolic) Springer resolution. For the principal block, this Todd class is trivial, so the untwisted map is already multiplicative; for singular blocks the twist is in general nontrivial, for instance for $T^* \mathbb P^n$ with $n \geq 2$.

</details>

### [Conjugacy quandles, enveloping groups and representation categories](https://arxiv.org/abs/2612.20112)
*Mohamad Maassarani* · `math.GR` · arXiv:2612.20112v1 · relevance 0.14

- **In one sentence**: For finite groups G and H, the paper shows that the conjugacy quandles Conj(G) and Conj(H), their enveloping groups, and their categories of complex finite-dimensional representations are all equivalent conditions, and that Conj(G) ≅ Conj(H) holds exactly when |G| = |H| and G and H have isoclinic CP covers.
- **In plain words**: The paper studies a algebraic structure called a quandle, built from a group by looking at how its elements conjugate one another. It asks when two different such structures can be treated as the same for the purposes of their associated symmetry objects, called enveloping groups, and the categories of representations (ways of acting by matrices) they give rise to. The authors show that for conjugacy quandles of finite groups this kind of coincidence cannot happen: equal quandles, equal enveloping groups and equivalent representation categories all occur together, and the group-theoretic condition for this is stated in terms of isoclinic CP covers.
- **Why it matters**: The text notes that two non-isomorphic finite quandles can share enveloping groups and representation categories in general, and this paper proves that the phenomenon does not occur for conjugacy quandles of finite groups. This sharpens the link between quandle theory, group theory and tensor categories; the broader significance beyond this specific setting is not described in the text.
- **Background needed**: - Group: a set with an associative operation, inverses and an identity (e.g. symmetries of a shape).
- Conjugation: in a group, x is conjugated by g to give g x g^{-1}.
- Quandle: a set with an operation modelled on conjugation, satisfying algebraic axioms; Conj(G) is the quandle whose elements are the group elements, with conjugation as the operation.
- Enveloping group: a group built from a quandle that captures its symmetries.
- Representation category: the collection of ways a structure acts on complex vector spaces, organised with tensor (combining) operations.
- Tensor equivalence: a structure-preserving correspondence between two such categories.
- Isoclinic groups / CP covers: related group-theoretic constructions (central extensions) whose exact definitions are not given in the text. · level: research-level

<details><summary>Original abstract</summary>

Two finite non-isomorphic quandles can share isomorphic enveloping groups and hence equivalent tensor categories of complex finite dimensional representations. We prove that this is not possible for finite conjugacy quandles of groups. We show that, for $G$ and $H$ finite groups, the following statements are equivalent : $Conj(G)$ is isomorphic to $Conj(H)$, the enveloping groups of $Conj(G)$ and $Conj(H)$ are isomorphic, the categories of finite dimensional complex representations of $Conj(G)$ and $Conj(H)$ are tensor equivalent. We also prove that $Conj(G)$ and $Conj(H)$ are isomorphic if and only if $\vert G \vert=\vert H \vert$ and $G$ and $H$ have isoclinic CP covers.

</details>

## Number theory

### [Arbitrary finite subgroups of Tate-Shafarevich groups over function fields](https://arxiv.org/abs/2612.19829)
*Mridul Biswas, Brendan Creutz* · `math.NT` · arXiv:2612.19829v1 · relevance 0.23

- **In one sentence**: For a global function field k of odd characteristic p and a finite abelian group G of order prime to p, the paper shows infinitely many elliptic curves over k have a Tate-Shafarevich group containing G, via quadratic twists of base changes of ordinary elliptic curves defined over the constant field, with consequences for Brauer groups of elliptic surfaces over finite fields.
- **In plain words**: This paper studies a question about special curves defined by equations, and about a group that measures how far a curve is from having solutions everywhere. The authors show that for a broad class of settings (number-like fields built over finite fields), there are infinitely many such curves whose associated group contains any prescribed finite abelian group G, a finite group built from the same kind of arithmetic. They obtain this by taking a fixed kind of curve and making "quadratic twists" (a standard way of modifying a curve by a square-root-type choice) to produce infinitely many examples.
- **Why it matters**: It settles, for function fields, that the Tate-Shafarevich group can contain any prescribed finite abelian group of order prime to p, a question about which finite groups can occur there. The text also notes a consequence for Brauer groups of elliptic surfaces over finite fields, but it does not say how far this extends beyond the stated setting.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a point chosen as origin, whose rational points form a group.
- Global function field: the field of rational functions on a curve over a finite field (the analogue of the rational numbers in this setting).
- Tate-Shafarevich group: a finite-looking group measuring local-to-global failure for solutions of an elliptic curve's equations; its finiteness is conjectural in general.
- Quadratic twist: a modified curve obtained by a square-root-type change, giving a new curve over the same field.
- Ordinary elliptic curve: one with a specific mild condition on its reduction modulo primes.
- Brauer group: an algebraic invariant of a variety; for elliptic surfaces it is linked to the Tate-Shafarevich group.
- Order prime to p: the group's size shares no prime factor with the characteristic p. · level: research-level

<details><summary>Original abstract</summary>

Let $k$ be a global function field of odd characteristic $p$, and $G$ a finite abelian group of order prime to $p$. We show that there are infinitely many elliptic curves over $k$ whose Tate-Shafarevich group contains a subgroup isomorphic to $G$. More precisely, we show that if $E$ is any ordinary elliptic curve defined over the constant field of $k$, then its base change to $k$ has infinitely many quadratic twists with this property. This also gives examples of elliptic surfaces over finite fields whose Brauer groups contain $G$.

</details>

### [Ap\'ery-Beukers irrationality proofs, modular forms, and the Conway-Norton moonshine groups](https://arxiv.org/abs/2612.22798)
*Dan Romik* · `math.NT` · arXiv:2612.22798v1 · relevance 0.19

- **In one sentence**: The paper systematizes Beukers' modular-forms approach to Apéry-style irrationality proofs for odd zeta values, classifies the proofs arising from the group Γ0(6)+6, extends the method to the 175 Conway-Norton moonshine groups, and shows that only Γ0(6)+6 gives an irrationality proof, so ζ(3) is the unique odd zeta value covered.
- **In plain words**: The question is whether the irrationality of odd zeta values (numbers like ζ(3) = 1 + 1/8 + 1/27 + ...) can be proved by a specific recipe built from modular forms, which are highly symmetric functions. The authors turn an earlier ad hoc construction by Beukers into a systematic procedure, classify the proofs it gives, and extend the procedure to a family of 175 symmetry groups from moonshine theory. They report that only one of these groups, Γ0(6)+6, yields such a proof, which singles out ζ(3) among the odd zeta values.
- **Why it matters**: It gives a precise, checkable answer to when this particular proof method works, and it connects a classic irrationality question to the symmetry groups behind monstrous moonshine. The text does not say how far the framework reaches beyond this method, so its wider significance is uncertain.
- **Background needed**: - Irrational number: cannot be written as a simple fraction p/q. Proving a number is irrational is often hard.
- Zeta function value ζ(n): an infinite sum of 1/k^n. ζ(3) was shown irrational by Apéry in 1978.
- Apéry's method: builds integer sequences whose ratios approximate the number well enough to force irrationality.
- Modular forms: functions with very strong symmetry under a group of transformations; their power series coefficients can encode such sequences.
- Congruence/transformation groups such as Γ0(6)+6 are subgroups of PSL(2,Z) (the group of symmetries of the hyperbolic plane tiling).
- Monstrous moonshine: a surprising link (Conway-Norton) between finite symmetry groups and modular functions; the 175 groups are the moonshine groups. · level: research-level

<details><summary>Original abstract</summary>

Ap\'ery proved the irrationality of $\zeta(3)$ by constructing two integer sequences with certain properties. Beukers found an interpretation for Ap\'ery's sequences as power series expansion coefficients for functions derived from modular forms. We reframe Beukers' approach as a systematic derivation, obtaining a classification of all irrationality proofs for odd zeta values in his modular forms framework associated with the transformation group $\Gamma_0(6)+6$, which reproduces an irrationality-certifying family of modular forms discovered recently by Bortolotto and Oliveira. We then generalize Beukers' framework to the moonshine groups of Conway-Norton, a family of 175 groups commensurable with $\operatorname{PSL}(2,\mathbb{Z})$ that includes the group $\Gamma_0(6)+6$ and underlies the theory of monstrous moonshine. We prove that no moonshine group other than $\Gamma_0(6)+6$ yields an irrationality proof within this generalized framework, and that consequently, $\zeta(3)$ is the unique odd zeta value whose irrationality can be proved using Beukers' method applied to moonshine groups.

</details>

## Algebraic geometry

### [Rouquier dimension of gluings of curve-like categories](https://arxiv.org/abs/2612.20281)
*Yaroslav Khromenkov, Dmitrii Pirozhkov* · `math.AG` · arXiv:2612.20281v1 · relevance 0.26

- **In one sentence**: The paper shows that many ruled surfaces, including C×P^1 and all rational surfaces, have Rouquier dimension two, verifying Orlov's conjecture in these cases, via fast classical generators for categories built from semi-orthogonal decompositions into curve categories.
- **In plain words**: The paper studies a way of measuring how complicated the derived category of a geometric space is, namely its Rouquier dimension, which is a count of how many steps are needed to build every object from a small set of building blocks. Orlov conjectured that this number equals the dimension of the space, and it was already known for curves. The authors extend this to many surfaces, including all rational surfaces, by gluing together categories that come from curves.
- **Why it matters**: It supports a long-standing conjecture by Orlov, connecting the geometry of a variety to the structure of its derived category. The text does not indicate further applications beyond this classification question.
- **Background needed**: - Algebraic variety: a space defined by polynomial equations; a smooth projective variety is a well-behaved, compact one.
- Dimension of a variety: the number of independent coordinates needed locally (a curve has dimension one, a surface two).
- Derived category of coherent sheaves: an algebraic-geometry bookkeeping category that encodes a variety's structure in terms of sheaves (roughly, bundles of algebraic data over the space).
- Triangulated category: a category with a notion of exact triangles, similar to the setting of long exact sequences.
- Classical generator: a small collection of objects from which every object can be built by taking sums, shifts and cones.
- Rouquier dimension: the minimal number of steps of such building needed to reach all objects; Orlov's conjecture predicts it equals the variety's dimension.
- Semi-orthogonal decomposition: a way of splitting a category into pieces that interact in a controlled, ordered way.
- Ruled surface: a surface fibred over a curve whose fibres are projective lines; P^1 is the projective line and C×P^1 is a product of a curve with it. · level: research-level

<details><summary>Original abstract</summary>

Orlov conjectured in 2009 that for any smooth projective variety $X$ the Rouquier dimension of the bounded derived category of coherent sheaves $D^{b}_{\mathrm{coh}}(X)$ is equal to the dimension of $X$, and proved this conjecture in the case of curves. Using his techniques and their more recent developments, we show that many ruled surfaces, including product surfaces $C \times \mathbb{P}^1$ and all rational surfaces, have Rouquier dimension two and thus satisfy Orlov's conjecture. These surfaces, as well as some higher-dimensional examples, are handled by a construction of fast classical generators for some triangulated categories admitting semi-orthogonal decompositions where all components are derived categories of curves.

</details>

### [Explicit virtual fundamental classes on KSBA moduli spaces of stable surfaces](https://arxiv.org/abs/2612.20337)
*Yunfeng Jiang, Hsian-Hua Tseng* · `math.AG` · arXiv:2612.20337v1 · relevance 0.24

- **In one sentence**: The paper computes explicit examples of virtual fundamental classes on specific KSBA moduli spaces of stable surfaces over the complex numbers, and offers evidence for a construction based on moduli stacks of lci covers.
- **In plain words**: Mathematicians study the space of all shapes of a given type of surface, and these spaces can be badly behaved, so they need a way to count solutions in a robust sense. This paper works out concrete examples of such a counting tool, called a virtual fundamental class, on particular families of surfaces. The authors report that their calculations support a specific general recipe for building these tools.
- **Why it matters**: Virtual fundamental classes let geometers do counting and intersection problems on spaces that are too singular for ordinary methods, so checking a proposed general construction on real examples is useful. The text is short and only says the computations give "strong evidence" for the construction in reference J1; it does not claim a full proof, so the wider impact is unclear from this abstract alone.
- **Background needed**: - Moduli space: a geometric space whose points each represent one object of a given type, here stable surfaces (smooth-ish surfaces with mild singularities and controlled canonical structure).
- KSBA moduli space: the moduli space of stable surfaces, named after Kollár, Shepherd-Barron and Alexeev.
- Virtual fundamental class: a substitute for the fundamental class (the "whole space" counted as a cycle) on spaces that may be singular or have the wrong expected dimension, used to define enumerative counts.
- lci cover: a local presentation of a singular space by a smooth-like ambient space cut out by equations in a regular way ("local complete intersection").
- Moduli stack: a refinement of a moduli space that also records automorphisms (symmetries) of each object.
- Working over C: all varieties are defined over the complex numbers. · level: research-level

<details><summary>Original abstract</summary>

We compute several examples of virtual fundamental classes on specific KSBA moduli spaces over $\CC$. The calculation provides strong evidence for the construction of virtual fundamental classes using moduli stack of lci covers in \cite{J1}.

</details>

## Topology

### [On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)
*Juyoung Cho, Woojin Kim, Hanjin Tak* · `cs.CG` · arXiv:2612.21693v1 · relevance 0.26

- **In one sentence**: An empirical study testing whether the chromatic "six-pack" of persistence diagrams (which encodes how differently colored point classes are arranged relative to each other) improves classification, regression, and ranking over classical persistent homology summaries on synthetic and real datasets.
- **In plain words**: Researchers often describe a cloud of data points by the shapes it holds, such as loops and holes, using a method called persistent homology. This paper asks whether adding information about how points of different categories sit next to each other makes those descriptions more useful. The authors report that a specific version of this color-aware summary, called the six-pack, beat the standard approach on several prediction and ranking tasks, with the gains checked by statistical tests.
- **Why it matters**: The paper gives direct evidence on a question that earlier chromatic work left open: whether the extra color information helps in practice, not just in theory. It is worth attention for people using topological data analysis, though the text alone does not show how large or general the gains are across other kinds of data.
- **Background needed**: - Point cloud: a set of data points, such as measurements or coordinates, treated as a shape.
- Persistent homology: a method that tracks loops, holes and connected pieces in a shape across many scales, summarized in a persistence diagram.
- Topological data analysis (TDA): using shape-based measures to study data.
- Chromatic persistent homology: a variant where each point carries a color or class label, so the method can track how classes are arranged relative to each other.
- Six-pack: a recently proposed set of six persistence diagrams that captures inter-color arrangement.
- Classification, regression, ranking: standard prediction tasks (labeling, predicting a number, ordering items).
- Statistical significance test: a check that an observed difference is unlikely to be due to chance. · level: research-level

<details><summary>Original abstract</summary>

Persistent homology, a central concept in topological data analysis (TDA), provides tools for extracting topological structure from point-cloud data. However, standard constructions in persistent homology largely ignore how different classes or colors of points in a point cloud are arranged relative to one another. This limitation has motivated the development of chromatic persistent homology, within which the six-pack of persistence diagrams or simply the six-pack has recently been proposed. However, whether the inter-color mingling information captured by the six-pack actually improves performance on practical data-analysis tasks beyond what is achieved using classical persistent homology has not yet been systematically investigated. This is the first work to systematically evaluate this question. Namely, this work provides broad empirical evidence that the six-pack can outperform classical persistent homology summaries in data-analysis tasks, including classification, regression, and ranking, on both synthetic and real-world datasets, with the observed improvements supported by statistical significance tests. One of our experiments is to reproduce an experiment that appears from the existing literature, which uses classical persistent homology for bi-chromatic point clouds, and compare the results with those obtained using the six-pack, while keeping all other experimental settings fixed. All code for our experiments is available at this GitHub repository.

</details>

### [Signature varieties of persistence paths](https://arxiv.org/abs/2612.22327)
*Vincenzo Galgano, Francesco Galuppi, Pierpaola Santarsiero* · `math.AG` · arXiv:2612.22327v1 · relevance 0.16

- **In one sentence**: The paper studies signature varieties (the algebraic-geometric sets cut out by path signature tensors) of naive, landscape and envelope persistence paths, focusing on their dimension and number of irreducible components.
- **In plain words**: The paper concerns a way of turning the shape of a point cloud's topological features into a mathematical path, which is then used in machine learning. The authors look at a summary of each path, called its signature, and ask what geometric shape the set of all such signatures forms. They report on the size (dimension) and how many separate pieces that set has, for three types of persistence path.
- **Why it matters**: Persistence paths are used to feed topological data into machine learning, and the paper's choice of which paths are faithful versus cheap to compute is a practical trade-off. Understanding the geometry of their signatures may help clarify what information these paths keep, though the text does not spell out specific applications.
- **Background needed**: - Barcode: a collection of intervals recording when topological features (like loops or clusters) appear and disappear as a point cloud is examined at growing scales.
- Persistence map: a rule that converts a barcode into a path (a continuous curve over time).
- Path signature: an infinite sequence of iterated integrals summarizing a path; truncated, it becomes a tensor (a multi-dimensional array of numbers).
- Signature variety: the set of signature tensors of a class of paths, described by polynomial equations; its dimension and irreducible components describe its shape.
- Irreducible component: a maximal piece of an algebraic set that cannot be split into smaller algebraic pieces. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, barcodes are set of intervals characterizing some topological features of point clouds. There are several ways to associate a path to a barcode, called persistence maps. The resulting persistence paths carry different information of the original features, and are employed to analyze the point cloud via machine learning methods. Some persistence maps are preferable for being faithful descriptors, whereas other ones for their computational efficiency. In this paper we study these paths by looking at their signature tensors. In particular, we consider the signature varieties of these classes of paths, namely of naive, landscape and envelope persistence paths. We study the geometry of these varieties, specifically their dimension and the number of their irreducible components.

</details>

## Dynamical systems

### [A transitive three dimensional flow with two ergodic measures of maximal entropy](https://arxiv.org/abs/2612.21268)
*Victor Janeiro, Yuri Lima* · `math.DS` · arXiv:2612.21268v1 · relevance 0.20

- **In one sentence**: The paper constructs a transitive C^∞ flow with positive speed on a closed smooth 3-dimensional Riemannian manifold that has exactly two ergodic measures of maximal entropy.
- **In plain words**: This is about the long-run behaviour of systems that evolve smoothly over time, such as a stirred fluid or a planetary orbit, and the "favourite" statistical patterns such motion settles into. The authors build a specific example of such a system, on a three-dimensional closed space, in which the most chaotic-looking long-run patterns come in exactly two distinct types. The text summarised here states the construction and result only.
- **Why it matters**: It shows that a smooth flow in three dimensions can have exactly two maximal-entropy measures, which bears on how many such "most typical" behaviours a chaotic system can have. The text does not say what broader consequences follow, so I cannot say more about its significance.
- **Background needed**: - Flow: a smooth rule that moves every point of a space forward in time, like a continuous-time version of a map.
- Transitive: starting from almost any point, the flow can eventually visit every region of the space.
- Invariant measure: a way of assigning sizes to sets that the flow does not change over time.
- Ergodic measure: an invariant measure that cannot be split into smaller invariant pieces; it describes a single typical long-run behaviour.
- Entropy: a measure of how quickly the flow creates unpredictability; a measure of maximal entropy is one with the highest such rate.
- Closed Riemannian manifold: a compact, boundaryless curved space with a way of measuring distances. · level: research-level

<details><summary>Original abstract</summary>

This paper constructs a transitive $C^\infty$ flow with positive speed on a closed three dimensional smooth Riemannian manifold with exactly two ergodic measures of maximal entropy.

</details>

### [Lacunary Fourier spectra permit KAM theory under merely continuous perturbations](https://arxiv.org/abs/2612.21825)
*Zhicheng Tong, Yong Li* · `math.DS` · arXiv:2612.21825v1 · relevance 0.20

- **In one sentence**: The paper proves a KAM theorem (a result on persistence of quasi-periodic motion under perturbation) for torus flows with merely continuous perturbations, using lacunary Fourier series and a new blockwise averaging-KAM scheme.
- **In plain words**: The paper studies whether a smooth, steady rotation on a donut-shaped surface (a torus) keeps its regular, predictable character when it is slightly disturbed. Classical results usually need the disturbance to be fairly smooth, and this work asks how rough it can be. The authors show that for each suitable rotation speed, small disturbances that are only continuous (no smoothness required) can still be straightened out into a regular form, provided the disturbance has a special sparse Fourier structure.
- **Why it matters**: It pushes the regularity needed in KAM theory, a foundational tool for the stability of planetary-type and other quasi-periodic systems, down to plain continuity, which the text says is the lowest regularity compatible with a C^1 conjugacy. The text also states that the Fourier structure of the perturbation is a third factor alongside arithmetic and smoothness conditions; how far this extends beyond torus flows is not addressed in the text.
- **Background needed**: - KAM theory: a body of results saying that quasi-periodic motions (rotations on tori) survive small perturbations if the rotation frequencies are "Diophantine", meaning not too close to rational ratios.
- Torus flow: motion on the surface of a donut (an n-dimensional torus) with constant rotation frequencies.
- Continuity vs. smoothness: a continuous function has no jumps; smoother functions have well-behaved derivatives. Here the disturbance is only continuous.
- Modulus of continuity: a function that bounds how much outputs can change for a given change in inputs.
- Fourier series: writing a periodic function as a sum of sine and cosine waves; "lacunary" means only sparse, widely spaced frequencies appear.
- C^1 linearization / conjugacy: a change of coordinates that turns the perturbed motion into a simple rotation, with the change itself having continuous first derivatives.
- Averaging method: a technique that removes fast oscillating parts of a system to simplify it step by step. · level: research-level

<details><summary>Original abstract</summary>

Beyond the usual arithmetic and regularity conditions, we identify the Fourier structure of the perturbation as a third fundamental factor in classical KAM theory. By exploiting this structure, we establish a KAM theorem for torus flows at the lowest regularity compatible with $C^1$ conjugacy, namely continuity. For any prescribed modulus of continuity $\mu$, we construct a space of lacunary Fourier series on $\mathbb{T}^n$, $n\geqslant2$, containing arbitrarily small perturbations that violate $\mu$ in every coordinate direction. Nevertheless, for each Diophantine frequency, every sufficiently small perturbation in this space admits a time-preserving $C^1$ linearization via a modifying term. Moreover, both the Fourier support and the norm are fixed independently of the frequency and its Diophantine exponent. A key technical innovation in the proof is a new blockwise averaging--KAM scheme. To our knowledge, this is the first KAM theorem for such a class of merely continuous perturbations.

</details>

## Combinatorics

### [Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)
*Yasmin Tousinejad, Vera Koponen* · `math.CO` · arXiv:2608.30869v2 · relevance 0.24

- **In one sentence**: For an exponential random graph model that softly penalises r-cliques (with any positive weight), the paper shows that almost every large graph is (r-1)-partite and that the model's distributions obey a first-order 0-1 law, extending this to several clique sizes.
- **In plain words**: The paper studies random networks on n labelled nodes, where each possible network is given a probability that depends on how many small fully connected groups (cliques of size r) it contains. Graphs with fewer such groups are favoured, but no graph is ruled out. The authors show that as the network gets large, a typical random graph almost surely splits into r-1 groups with no links inside any group.
- **Why it matters**: The result says the large-scale structure does not depend on the chosen positive weight, which is a clean statement about a family of random models. It also gives a 0-1 law for first-order logic, a standard kind of zero-or-one limiting behaviour for properties expressible in logic; the text does not discuss applications beyond this.
- **Background needed**: - Graph: a set of nodes joined by edges (links).
- Clique of size r: r nodes that are all linked to each other.
- r-partite graph: nodes can be sorted into r groups with no links inside any group; (r-1)-partite means this holds with r-1 groups.
- Exponential random graph model: a probability distribution over graphs where each graph's weight is an exponential of a score (here, minus the count of r-cliques times a positive weight).
- Asymptotically almost surely: with probability tending to 1 as n grows.
- 0-1 law: for every property stated in first-order logic, the probability that a random graph has it tends to either 0 or 1.
- Only the abstract-level statement is given; proofs and details are not in the text. · level: research-level

<details><summary>Original abstract</summary>

Let $r\geq3$ be fixed, and let $\mathbf{G}_n$ be the set of all simple graphs with vertex set $[n]=\{1,\ldots,n\}$. We consider an exponential random graph model which gives higher probability to $G \in \mathbf{G}_n$ than to $H \in \mathbf{G}_n$ if $G$ has fewer $r$-cliques than $H$. But all graphs in $\mathbf{G}_n$ have positive probability. The degree to which graphs with fewer $r$-cliques are given higher probability is determined by a fixed positive weight $w$ (which rewards $r$-tuples which are not cliques of $r$ different vertices). We prove that, with the exponential random graph model with parameters $r$ and $w$, asymptotically almost surely as $n \to \infty$, a random graph from $\mathbf{G}_n$ is $(r-1)$-partite. It follows that the sequence of probability distributions, as $n\to\infty$, defined by the exponential random graph model with parameters $r$ and $w$ satisfies a 0-1 law for first-order logic. The asymptotic structural properties are independent of the weight $w$ as long as it is positive. We also extend the result to the context of several clique sizes, each one with its own positive weight, and derive that, asymptotically almost surely, a random graph is $(r-1)$-partite where $r$ is the size of the smallest clique, and the sequence of distributions determined by the exponential random graph model with given clique sizes satisfies a 0-1 law for first-order logic.

</details>

### [Ramsey Non-equivalence of Trees](https://arxiv.org/abs/2612.20314)
*Yamaan Attwa* · `math.CO` · arXiv:2612.20314v1 · relevance 0.18

- **In one sentence**: The paper proves that no two non-isomorphic (structurally different) trees are Ramsey equivalent, meaning no two distinct trees have the same Ramsey properties.
- **In plain words**: This is about graphs, which are networks of dots joined by lines, and trees, which are graphs with no loops. Two graphs are called Ramsey equivalent if they force the same colour patterns when every edge is coloured in two colours. The paper shows that any two trees with different shapes always behave differently in this sense.
- **Why it matters**: The text states only the headline result, so its full scope and techniques are not visible here. It concerns a basic question about when two different structures can be told apart by Ramsey-type colouring properties, which is a central theme in combinatorics.
- **Background needed**: - Graph: dots (vertices) joined by lines (edges).
- Tree: a connected graph with no cycles; two trees are isomorphic if they have the same shape up to relabelling.
- Ramsey property: a graph H is Ramsey for G if every two-colouring of H's edges contains a monochromatic copy of G.
- Ramsey equivalence: two graphs G and G' are Ramsey equivalent if, for every graph H, H is Ramsey for G exactly when H is Ramsey for G'.
- Familiarity with basic graph theory terms is needed to follow the full argument. · level: research-level

<details><summary>Original abstract</summary>

We prove that no two non-isomorphic trees are Ramsey equivalent.

</details>

## Numerical analysis

### [A Residual-Compatible Framework for Immersed Finite Element Methods for Interface Problems](https://arxiv.org/abs/2612.20222)
*So-Hsiang Chou* · `math.NA` · arXiv:2612.20222v1 · relevance 0.19

- **In one sentence**: The paper proposes a framework that builds an immersed finite element method for elliptic interface problems with coupled solution and flux jumps, using the interface residual from the variational formulation to define the local approximation space and degrees of freedom, with a stabilized Galerkin scheme and a stability-based interpolation theory.
- **In plain words**: Many physical problems involve two materials meeting along a boundary, where the quantities passing across that boundary must satisfy specific rules. This paper describes a new way to design numerical methods for such problems on simple meshes that ignore the boundary's shape. Instead of forcing the boundary rules onto standard local pieces, the authors start from the underlying mathematical formulation and use the leftover "interface residual" to guide how the local approximations are built.
- **Why it matters**: The approach is aimed at interface problems where several interface quantities are coupled, a setting where the usual construction becomes restrictive. The text reports first-order convergence in an energy norm and second-order convergence in the L2 norm in experiments; the broader reach of the framework beyond this first example is not shown in the text, so its wider impact is uncertain.
- **Background needed**: - Finite element methods: approximating an unknown function by piecewise simple pieces on a mesh of small cells.
- Interface problems: equations where material properties jump across a boundary, so the solution and its flux must satisfy transmission rules there.
- Immersed methods: meshes that do not conform to the interface, so the interface cuts through cells instead of following their edges.
- Weak (variational) formulation: rewriting the equation in an integral form that naturally carries boundary conditions.
- Convergence order: how quickly the error shrinks as the mesh is refined; first order means error roughly halves when mesh size halves, second order means roughly quarters.
- Energy norm and L2 norm: two ways of measuring the size of the error. · level: research-level

<details><summary>Original abstract</summary>

Classical immersed finite element methods are typically constructed by enforcing transmission conditions on local piecewise polynomial spaces. For interface problems whose transmission laws couple multiple interface quantities, this construction becomes increasingly restrictive, motivating a different construction principle. In this paper, we propose a residual-compatible framework for constructing immersed finite element methods directly from the underlying variational formulation. The weak formulation naturally identifies an interface residual that characterizes the interface coupling. This residual becomes the organizing principle for constructing the local approximation space and its associated degrees of freedom. As a first realization of the proposed framework, we develop an immersed finite element for elliptic interface problems with coupled solution and flux jumps. The interpolation theory is built upon the stability of the local interpolation matrix, avoiding geometric transformations between reference and physical interface elements. Combined with a stabilized Galerkin formulation compatible with the interface residual, the proposed method achieves first-order convergence in the mesh-dependent energy norm, while the numerical experiments exhibit second-order convergence in the $L^2$-norm. The proposed framework shifts the construction of immersed finite element methods from enforcing interface conditions to representing the interface quantities revealed by the underlying variational formulation.

</details>

### [The Aggregated Grid Finite Element Method for the Poisson Equation](https://arxiv.org/abs/2612.22785)
*Wei Leng* · `math.NA` · arXiv:2612.22785v1 · relevance 0.18

- **In one sentence**: The paper builds an aggregated finite element method for the Poisson equation, grouping fine-grid triangles into coarse triangle-like aggregates with polyline edges, proves unisolvence and a priori error estimates under geometric admissibility conditions, and uses the space to form a two-level preconditioner with a condition number bounded independently of the fine, aggregate, and ratio parameters.
- **In plain words**: Engineers and scientists often simulate physical fields such as heat or pressure on a very fine mesh of small cells, which produces huge systems of equations. This paper groups those small cells into larger, triangle-shaped blocks that still follow the original fine boundaries, so fewer unknowns need to be solved. The authors prove the method is mathematically sound and accurate under certain shape conditions, and use the coarse blocks to speed up solving the original fine system.
- **Why it matters**: Reducing the number of unknowns while keeping the fine geometry matters for large simulations, where solving the equations is often the bottleneck. The stated preconditioner result, that iteration counts stay nearly constant under refinement, is the central practical claim; its real-world payoff depends on how well it performs beyond the reported test problems, which the text does not establish.
- **Background needed**: - The Poisson equation is a standard model for steady diffusion, such as heat flow or electrostatics.
- The finite element method approximates a solution by piecewise simple functions on a mesh of small cells (here, triangles).
- Degrees of freedom are the unknown values attached to mesh points or edges; fewer of them means a smaller system to solve.
- A coarse space is a smaller set of basis functions built from a fine mesh, used to speed up iterative solvers.
- A preconditioner transforms a linear system so iterative solvers converge faster; the condition number measures how hard the system is to solve, and a bounded one means convergence speed does not degrade as the mesh is refined.
- A priori error estimates bound the approximation error before computing the solution, typically showing how it shrinks with mesh size.
- Unisolvence means the chosen degrees of freedom uniquely determine the local function. · level: research-level

<details><summary>Original abstract</summary>

A coarse space constructed from an existing fine grid can reduce the number of unknowns while preserving the geometry represented by the fine grid. We develop an aggregated finite element method for the Poisson problem by grouping fine elements into triangle-like aggregates over the entire domain. Each aggregate contains three coarse vertices and three polyline edges that follow the fine grid edges. Shared vertex and edge degrees of freedom further reduce global unknowns in the generally nonconforming space. Under some geometric admissibility conditions, we prove the uniform unisolvence of the aggregate degrees of freedom and derive the corresponding a priori error estimates for the resulting discretization. Furthermore, the aggregated finite element space is used to construct a two level preconditioner for the standard conforming finite element system on the fine grid. It is proved that the spectral condition number of the preconditioned system is bounded independently of the fine grid size, the aggregate size, and their ratio. The numerical experiments confirm the predicted convergence rates and show that the number of preconditioned iterations is nearly unchanged under grid refinement.

</details>

## Logic and foundations

### [Order-types of uncountable models of Peano arithmetic](https://arxiv.org/abs/2612.21609)
*Xuanheng Zhao* · `math.LO` · arXiv:2612.21609v1 · relevance 0.13

- **In one sentence**: The paper shows that there is a nonstandard model of Peano arithmetic whose order type is not isomorphic to the order type of any model of true arithmetic.
- **In plain words**: This paper is about the "shape" of the number systems that logicians build to study arithmetic, the rules for adding and multiplying whole numbers. Such a system can contain many more numbers than the ordinary counting numbers, and the order in which they line up has its own structure. The text reports one result: there is a system obeying the basic rules of Peano arithmetic whose ordering cannot match the ordering of any system that satisfies all the true statements of arithmetic.
- **Why it matters**: It answers a question about which orderings are possible for these number systems, which bears on how much the basic axioms of arithmetic pin down. The text gives only the headline claim, so its wider significance and connections are not clear from what is provided.
- **Background needed**: - Peano arithmetic (PA): a standard list of axioms describing whole numbers, addition, and multiplication.
- Model: a concrete collection of objects and operations that satisfies a set of axioms.
- Uncountable model: a model with too many elements to list in a sequence, so larger than the natural numbers.
- Order type: the pattern in which a model's elements are arranged by "less than," ignoring what the elements are.
- Isomorphic: having the same structure, so one can be relabelled to look exactly like the other.
- True arithmetic: the set of all statements about natural numbers that are true; a model of it satisfies every such statement.
- Only the one-sentence claim is given; no proof or method is described. · level: research-level

<details><summary>Original abstract</summary>

There is a model of PA whose order is not isomorphic to that of any model of true arithmetic.

</details>

### [Theories of III$_1$ Factors](https://arxiv.org/abs/2612.21729)
*Jananan Arulseelan* · `math.LO` · arXiv:2612.21729v1 · relevance 0.13

- **In one sentence**: The paper uses continuous model theory to axiomatize and classify theories of III_1 von Neumann factors, giving explicit axioms for non-fullness and for absorption of Powers factors, and proving results on universal theories, continuum-many complete theories, and the failure of model completeness.
- **In plain words**: This paper studies the logical description of a particular kind of infinite-dimensional algebraic structure from operator algebra, called III_1 factors. It asks which statements about these structures can be written as formal rules and how many different complete descriptions of them exist. The author reports that there are infinitely many distinct universal theories and continuum many distinct complete theories, and that the theory is effectively enumerable but undecidable.
- **Why it matters**: It settles a question posed by Goldbring and Houdayer about how many complete theories of III_1 factors exist, and it completes an argument of Farah, Jekel, and Pi that no such complete theory is model complete. The text presents these as the paper's main contributions; its wider significance beyond this specialist area is not discussed in the text.
- **Background needed**: - Von Neumann algebras: operator algebras of bounded operators on Hilbert space, the setting for quantum probability and quantum statistical mechanics.
- Factors: von Neumann algebras with trivial center.
- Murray–von Neumann classification: factors are types I, II, or III; III_λ is a type III factor whose asymptotic ratio set is determined by λ, and III_1 is the case λ = 1.
- Powers factors: a specific family of type III factors used as examples.
- Full factors: factors with a certain property about their central sequences (non-fullness is a related property).
- Continuous model theory: logic for metric structures, using continuous truth values and approximate quantifiers; the "∀∃-axioms" are sentences of a specific logical form in that setting.
- Theory concepts: a universal theory (statements of universal form), a complete theory (decides every sentence), model completeness, decidability and effective enumerability from computability theory. · level: research-level

<details><summary>Original abstract</summary>

We study theories of $\mathrm{III}_{1}$ factors in the model theory framework of Ando, the author, Goldbring, Hart, and Sinclair. We give an effective axiomatization of the class of $\mathrm{III}_{1}$ factors and explicit $\forall\exists$-axioms for non-fullness of $\mathrm{III}_{\lambda}$ factors for $0 < \lambda \leq 1$ and for tensorial absorption of Powers factors by separable $\mathrm{III}_{1}$ factors. The latter axioms give a stratification of the space of theories of $\mathrm{III}_{1}$ factors in terms of the asymptotic ratio set. We show that there are infinitely many distinct universal theories of $\mathrm{III}_{1}$ factors and that the theory of $\mathrm{III}_{1}$ factors is effectively enumerable but undecidable among other computability-theoretic results. Answering a question of Goldbring and Houdayer, we show that there are continuum many distinct complete theories of $\mathrm{III}_{1}$ factors. In fact, there are continuum many such theories even among non-full $\mathrm{III}_{1}$ factors absorbing no Powers factor and having a common universal theory. Finally, we complete an argument of Farah, Jekel, and Pi showing that no complete theory of a $\mathrm{III}_{1}$ factor is model complete.

</details>

## Mathematical physics

### [On a conjecture of Vu concerning the singular value spectrum of symmetric random matrices](https://arxiv.org/abs/2612.20175)
*Kyle Luh, Sean O'Rourke, Calum Shearer* · `math.PR` · arXiv:2612.20175v1 · relevance 0.15

- **In one sentence**: The paper proves, for symmetric random matrices with independent subgaussian entries, that the singular values are asymptotically almost surely all distinct, answering a question of Vu.
- **In plain words**: The paper studies large grids of random numbers that are mirror-symmetric across the diagonal, and asks whether their "singular values" (numbers that measure how much the grid stretches space) come out all different. The authors show that, as the grid gets larger, the chance that any two of these values coincide goes to 1, which answers a question posed by Vu. The text given is only the abstract, so the proof details are not shown here.
- **Why it matters**: It settles an open question raised by Vu about the spectrum of random matrices, a well-studied area with ties to numerical linear algebra and random systems. The abstract alone does not say how far the technique extends beyond this specific conjecture.
- **Background needed**: - Random matrix: a grid of numbers whose entries are drawn at random.
- Symmetric matrix: the entry in row i, column j equals the entry in row j, column i.
- Singular values: nonnegative numbers that describe how much a matrix stretches vectors; for symmetric matrices they are related to the absolute values of its eigenvalues.
- Subgaussian: a technical condition saying the random entries have tails that fall off at least as fast as a normal (bell-curve) distribution, so extreme values are rare.
- "With probability tending to 1": the statement holds with chances approaching certainty as the matrix size grows.
- Repeated singular values: two equal values in the list; the result says this almost never happens for large matrices. · level: research-level

<details><summary>Original abstract</summary>

Let $A_n$ be an $n \times n$ symmetric random matrix whose entries on and above the diagonal are independent copies of a zero-mean, unit-variance, subgaussian random variable. Answering a question of Vu, we prove that, with probability tending to $1$ as the dimension $n$ tends to infinity, $A_n$ does not have repeated singular values.

</details>

### [3D Gravity and Double Copy from 6D](https://arxiv.org/abs/2612.21964)
*Maor Ben-Shahar, Francesco Bonechi, Maxim Zabzine* · `hep-th` · arXiv:2612.21964v1 · relevance 0.14

- **In one sentence**: The paper extends the gravity-as-gauge-squared "double copy" to curved 3D Euclidean backgrounds, deriving off-shell Kodaira-Spencer-type actions from a 6D complex-geometry origin and proposing a geometric criterion for when a background admits a double copy.
- **In plain words**: The paper studies a known idea that relates gravity to the "square" of a gauge theory (the kind of theory behind the forces other than gravity), but only in a simple flat, empty space. Here the authors work with curved space in three dimensions and show that the construction can be traced back to a six-dimensional geometric theory. They report that the gravitational background is encoded in the shape of a complex structure, and that the extra choice of gauge needed for the construction corresponds to a special kind of metric.
- **Why it matters**: The double copy has attracted attention because it links gravity and gauge theory, but it has mostly been developed for flat-space scattering amplitudes. The text suggests a geometric test for which curved backgrounds allow the construction, though the wider significance beyond this 3D setting is not established in the text.
- **Background needed**: - Gauge theory: the framework behind non-gravitational forces, described by fields with internal symmetry.
- Double copy: a proposed correspondence in which gravity-type theories arise from gauge theories, roughly as "gauge squared".
- Scattering amplitudes: predicted probabilities for particle collisions, the setting where double copy was first developed.
- Einstein equations and cosmological constant: the equations of general relativity; the cosmological constant sets whether space is curved negatively, flat, or positively.
- Chern-Simons theory: a simple topological theory in three dimensions, which the flat-space case reduces to.
- Kodaira-Spencer theory: a field theory on complex manifolds (spaces locally like complex-number coordinates), describing deformations of their complex structure.
- Kähler metric: a metric compatible with a complex structure, a common geometric setting in physics.
- Frame and spin connection: tools for describing geometry locally in gravity, akin to a local coordinate grid and how it rotates. · level: research-level

<details><summary>Original abstract</summary>

The double copy relates gravity to the ``square'' of gauge theory and it is usually formulated for scattering amplitudes in flat space. We study it on curved backgrounds in 3D Euclidean gravity and show that it has a natural 6D origin. For every solution of the Einstein equations we construct an off-shell action of Kodaira-Spencer type that describes the nonlinear deformations of both the frame and the spin connection for negative cosmological constant, and at fixed spin connection for vanishing cosmological constant. In flat space the action reduces to the known double copy of Chern-Simons theory. These 3D theories are symmetry-reduced sectors of Kodaira-Spencer theory on 6D complex manifolds fibred over 3D space. In this picture the gravitational background is encoded in the complex structure and the gauge fixing required by the double copy corresponds to an invariant K\"ahler metric. This gives a geometric criterion for when a background admits a double copy.

</details>

## Optimization and control

### [Optimal boundary control of continuity equations with BV drift fields](https://arxiv.org/abs/2612.22414)
*Christian Lange, Hannes Meinlschmidt* · `math.OC` · arXiv:2612.22414v1 · relevance 0.16

- **In one sentence**: The paper proves a trace product rule and a duality formula for renormalized solutions of continuity equations with BV drift fields on bounded domains, and uses them to solve a linear-quadratic boundary optimal control problem with existence, uniqueness and a projection-formula optimality condition.
- **In plain words**: The paper studies how to steer the flow of a quantity, such as density carried along a velocity field, by choosing the values imposed on the inflow edge of a region. The velocity field is rough (only of bounded variation), so the usual tracing-along-paths method and classical boundary values do not apply. The authors work with a generalized notion of solution, called renormalized, and show that a key identity linking a flow equation and its adjoint holds inside a bounded region.
- **Why it matters**: The duality formula was previously known only on the whole space, and the paper extends it to bounded domains, which is what an optimal control problem needs. It may matter for control of transport-type models where the velocity field is not smooth, but the text does not say what applications are intended.
- **Background needed**: - A continuity equation describes conservation of a quantity (like mass or density) being transported by a velocity field.
- Boundary control: the control is a value imposed on the boundary of the domain rather than inside it.
- Bounded variation (BV): a roughness class for functions that allows jumps, weaker than smoothness.
- Renormalized solutions: a generalized solution concept for transport equations with rough coefficients, where boundary values may not exist classically.
- Adjoint equation and duality formula: a companion equation whose pairing with the original gives an identity used to derive optimality conditions.
- Linear-quadratic problem: minimizing a quadratic cost subject to linear dynamics; a projection formula characterizes the optimum. · level: research-level

<details><summary>Original abstract</summary>

We consider an optimal control problem for a linear continuity equation on a bounded domain, where the control acts as a Dirichlet boundary datum on the inflow part of the lateral boundary. The drift field is assumed to be of bounded variation in space with bounded divergence, so the classical method of characteristics is not available and the solutions do not admit traces on the boundary in the classical sense, which makes it necessary to use the framework of renormalized solutions. Based on interior and lateral trace renormalization and a renormalization in time, we prove a trace product rule and a duality formula between solutions to the continuity equation and its adjoint on bounded domains, which to our knowledge was previously only available on the whole space. The duality formula is interesting in itself, but also facilitates a characterization of optimal controls via adjoint calculus.The renormalization property moreover yields an energy identity by which the solution theory extends to square-integrable data. In this setting, the optimal control problem becomes a linear-quadratic problem in a weighted $L^2$ space on the inflow boundary, and we prove existence and uniqueness of an optimal control as well as a first-order optimality characterization by a projection formula.

</details>

### [Cost and Domain Conditions for Regularity in Semi-Discrete Optimal Transport](https://arxiv.org/abs/2612.22265)
*Th\'eo Lavier* · `math.AP` · arXiv:2612.22265v1 · relevance 0.16

- **In one sentence**: The paper proves that the remark by De Gournay, Kahn and Lebrat, that their thin-neighbourhood conditions (dGKL) follow from the Kitagawa, Mérigot and Thibert hypotheses, is true, and gives a second-derivative test for joint regularity in weights and positions of semi-discrete optimal transport under Loeper's cost condition.
- **In plain words**: This is a mathematical paper about the "best way to move" one spread-out quantity onto a set of discrete points, a problem that appears in fluid dynamics and weather modelling. The authors look at when the optimal value of this problem changes smoothly, in the sense of having a second derivative, as the point weights and locations are adjusted. They confirm an earlier claim that one set of sufficient conditions follows from another, and they offer a new test that works for some non-standard domains, such as boxes with piecewise smooth edges.
- **Why it matters**: Smoothness results of this kind are what make numerical methods for optimal transport reliable and fast. The stated example, the compressible semi-geostrophic cost on a box, suggests a link to atmospheric modelling, though the text does not spell out applications beyond that.
- **Background needed**: - Optimal transport: finding the cheapest way to rearrange one distribution of mass into another, given a cost for moving each unit.
- Semi-discrete setting: the source is a continuous density and the target is a finite set of weighted points (atoms).
- Kantorovich functional: the dual objective whose derivatives with respect to point weights and positions matter here.
- Twice differentiable: has a well-defined rate of change of the rate of change; needed for fast Newton-type numerical methods.
- c-convexity: a shape condition on the domain relative to the cost function.
- Loeper's condition: a condition on the cost function (a mixed-derivative sign condition) used in the regularity theory.
- Semi-geostrophic equations: simplified models of large-scale atmospheric and oceanic flow. · level: research-level

<details><summary>Original abstract</summary>

Semi-discrete optimal transport has developed rapidly in the past few years and become a key tool in fluid dynamics and subjects such as meteorology. A central question is when the Kantorovich functional, the dual functional of the problem, is twice differentiable with respect to the weights and positions of the atoms of the target measure. Kitagawa, M\'erigot and Thibert prove regularity in the weights under Loeper's condition on the cost and the $c$-convexity of the domain. De Gournay, Kahn and Lebrat prove regularity in both the weights and the positions under estimates on thin neighbourhoods of the cell boundaries, which we call the dGKL conditions, and remark that these conditions follow from the hypotheses of Kitagawa, M\'erigot and Thibert. We prove this remark. We then give a second derivative test for joint regularity in the weights and positions. Under Loeper's condition this test allows domains with piecewise $\mathcal{C}^2$ boundary that are not $c$-convex. The compressible semi-geostrophic cost on a box provides an example.

</details>

## Statistics theory

### [Sharp minimax rates for estimating Gaussian mixture scores under tail constraints](https://arxiv.org/abs/2612.20249)
*Jingbo Liu* · `math.ST` · arXiv:2612.20249v1 · relevance 0.13

- **In one sentence**: This paper gives matching upper and lower bounds (up to constants) on the minimax error for estimating the score of a d-dimensional Gaussian location mixture under moment-type tail constraints on the mixing variable, with explicit rates for power and exponential moment classes.
- **In plain words**: The paper studies how well one can estimate the "score" (the gradient of the log density) of a noisy data distribution built by blurring an unknown mixture with Gaussian noise, given n samples. The authors show that, when the unknown mixing distribution has controlled tails, the best achievable error is of a specific order, and they give an explicit estimator that reaches it. For power-law tails the rate is polynomial in the sample size, and for exponential-type tails it has a logarithmic correction.
- **Why it matters**: Estimating the score is equivalent, via Tweedie's formula, to the error of empirical Bayes denoising, so the result bears on how well denoisers can learn from data without knowing the prior. The text says the power-moment case answers a question raised by Polyanskiy and Wu; the wider connections to denoising and score-based generative modelling are suggested by the setting but not discussed in the text.
- **Background needed**: - Gaussian mixture: data formed by adding Gaussian noise to a random location drawn from an unknown distribution.
- Score: the gradient of the log of a probability density; it points toward higher-density regions.
- Tweedie's formula: a identity linking the best denoiser of a noisy observation to the score of its distribution.
- Empirical Bayes: estimating an unknown prior from the data itself, then using it to denoise.
- Minimax rate: the smallest worst-case error any estimator can guarantee over a class of distributions, here shown up to constant factors.
- Tail constraint: a bound on how heavily the mixing variable can spread out (power moments or exponential moments).
- Logarithmic factors: slowly growing corrections that change the exponent of the log term but not the main polynomial trend. · level: research-level

<details><summary>Original abstract</summary>

Consider estimating the score of a $d$-dimensional Gaussian location mixture from $n$ independent observations with standard Gaussian noise, when the mixing variable $U$ satisfies $\mathbb{E}\Phi(\|U\|/\sigma)\le2$ or the same bound in every unit direction. Here $\Phi$ is continuous, nondecreasing and unbounded, with $\Phi(0)=1$, and $\log\Phi$ is convex on the logarithmic scale and grows at most quadratically. Let $h := n/\sigma^d$, let $r$ solve $r^d\Phi(r)=h$, and set $B := 1+\log(\Phi(r)/\Phi(r/2))$. Uniformly over $n\ge1$ and $\sigma\ge1$, the minimax integrated squared score error, which by Tweedie's formula equals the minimax individual regret of empirical Bayes denoising, is of order $\min\{1,B^{1+d/2}/\Phi(r)\}$. An explicit estimator attains this rate using clipped logarithmic gradients of weighted polynomial fits on a grid of cubes, controlled by a projected interpolation inequality. The lower bound relates the Bayes score risk to posterior variances of binary coefficients in Hermite perturbations of a Gaussian mixing law. For power moments, $\Phi(u) := 1+u^p$ with $p>0$, the rate is $\min\{1,h^{-p/(p+d)}\}$, answering a question of Polyanskiy and Wu. For exponential moments, $\Phi(u) := e^{u^\alpha}$ with $0<\alpha\le2$, it is $\min\{1,h^{-1}\log^{1+d/2+d/\alpha}(e+h)\}$, so the logarithmic exponent is $1+d$ for sub-Gaussian tails and $1+3d/2$ for exponential tails.

</details>

### [An improved dimensional growth rate for empirical likelihood](https://arxiv.org/abs/2612.22418)
*Xiaoyu Shen, Libai Xu* · `math.ST` · arXiv:2612.22418v1 · relevance 0.08

- **In one sentence**: The paper proves a Gaussian (normal) limit for the standardized empirical log likelihood ratio when the dimension p grows with sample size n, under uniform directional sub-Gaussianity, allowing p = o{n^{2/3}/(log n)^{2/3}}, which improves on the p = o(n^{1/2}) requirement of Chen et al. (2009).
- **In plain words**: Statisticians often want to test a claim about an average or set of parameters using a likelihood-based score, without assuming a specific probability model. This paper asks how many parameters can be handled at once, relative to the number of observations, while that score still behaves like a bell-shaped normal curve. The authors show this holds when the number of parameters grows more slowly than roughly the two-thirds power of the sample size (up to a log factor), which is a looser condition than earlier work required.
- **Why it matters**: Knowing how large the dimension can grow before a standard approximation fails tells practitioners when they can safely use normal-based inference in high-dimensional settings. The result is a sharper theoretical threshold, and the text says it approaches the n^{2/3} rate known for parametric likelihood ratio statistics from Portnoy (1988); its practical reach beyond the simulations is not established in the text.
- **Background needed**: - Likelihood ratio statistic: a number that compares how well a hypothesis fits the data against a fuller model; used for testing.
- Empirical likelihood: a likelihood-style method that builds the fit from the observed data directly, without assuming a parametric distribution.
- Dimension p and sample size n: p is the number of parameters or variables; n is the number of observations. Asymptotics study what happens as n grows.
- Asymptotic normality: as data grow, a standardized statistic becomes approximately bell-shaped (Gaussian).
- Sub-Gaussian: a tail condition meaning extreme values are unlikely, similar to the normal distribution's tails.
- Little-o notation: p = o(n^a) means p grows strictly more slowly than n^a.
- Logistic regression: a standard model for yes/no outcomes, used here in the simulations. · level: research-level

<details><summary>Original abstract</summary>

The asymptotic normality of the empirical log likelihood ratio statistic has been studied in high-dimensional settings where the dimension $p$ increases with the sample size $n$, subject to $p<n$. However, existing results generally impose dimensional growth conditions no weaker than $p=o(n^{1/2})$. In this paper, we establish a Gaussian limit for the standardized empirical log likelihood ratio statistic under uniform directional sub-Gaussianity and other regularity conditions, allowing $p=o\{n^{2/3}/(\log n)^{2/3}\}$. This result permits faster dimensional growth than the rates obtained by Chen et al. (2009) under their assumptions, approaching the $n^{2/3}$ regime established by Portnoy (1988) for parametric likelihood ratio statistics. Simulation studies based on logistic regression illustrate the finite-sample accuracy of the Gaussian approximation.

</details>

## Statistical methods and applications

### [Quantitative causal inference in terms of information flow through significance test](https://arxiv.org/abs/2612.21991)
*Kewei Huang, X. San Liang* · `cs.AI` · arXiv:2612.21991v1 · relevance 0.18

- **In one sentence**: The paper derives a large-sample variance formula and an autocorrelation-robust significance test for subspace-wise information flow (a measure of directed causal influence) between Gaussian time series, and applies it to test whether the ambient flow causally influences squall lines.
- **In plain words**: Scientists often want to know whether one system drives another, but estimates of how much information passes between them are rarely exactly zero, even when no real link exists. This paper builds a statistical test to tell a real causal link from a spurious one. The authors validate it on systems prone to false causal findings and use it on squall lines, a destructive weather system.
- **Why it matters**: The text claims the test rules out a causal link from the ambient flow to squall lines, which would shift forecasting effort toward modeling small-scale processes rather than refining the large-scale flow. Whether that conclusion holds depends on the test's assumptions and on the weather data used, which the brief does not cover, so the claim should be treated as the authors' own.
- **Background needed**: - Information flow: a measure of how much knowing one time series reduces uncertainty about another's future, used to infer directed influence.
- Spurious causality: an apparent cause-effect link produced by noise or estimation error rather than a real influence.
- Significance test: a procedure that asks whether an estimated effect is larger than would be expected by chance.
- Gaussian and stationary series: data assumed to follow bell-curve distributions whose statistical properties do not drift over time.
- Autocorrelation: the tendency of successive values in a time series to be correlated, which makes naive variance estimates unreliable; the paper uses a heteroskedasticity-and-autocorrelation consistent (HAC) correction.
- Subgrid parameterization: approximate modeling of small-scale processes that weather models cannot resolve directly. · level: research-level

<details><summary>Original abstract</summary>

Causality analysis based on information flow (IF) is incomplete without a faithful significance test, as an ideally nil IF in realistic problems is more often than not nonzero by computation, and hence would lead to spurious causal inference. Here, we establish a rigorous significance test for the estimation of subspace-wise IF. The main theorem supplies a large-sample variance formula for independent stationary Gaussian pairs; for IF estimators based on a single trajectory, a practical heteroskedasticityand-autocorrelation consistent extension is constructed for the theorem to apply. The theory has been validated in a variety of systems which are prone to spurious causal inference, and then applied to investigating squall line, one of the most destructive weather hazards which is still beyond the capabilities of weather forecasting systems. Our significance test unambiguously excludes a causal link from the ambient flow to squall line; in other words, this destructive weather system does not store its predictability in its ambient flow. This finding, which would be otherwise impossible to obtain without the significance test, is important in its implication that, in order to forecast squall line, a modeler should focus more on the subgrid process parameterization, rather than, as usual, the refining of the ambient flow simulation.

</details>

### [On the importance of imputation model congeniality when addressing exposure misclassification](https://arxiv.org/abs/2612.19451)
*Chenwei Fang, Jessie K Edwards, Paul N Zivich* · `stat.ME` · arXiv:2612.19451v1 · relevance 0.17

- **In one sentence**: The paper reviews the congeniality requirement for multiple imputation used to correct exposure misclassification in inverse probability weighting, and uses Monte Carlo simulations to show how uncongenial imputation and analysis models can distort results.
- **In plain words**: Studies that compare groups often assume the thing being measured (such as whether someone was exposed to a risk) is recorded correctly, but it sometimes is not. This paper looks at a way to fix such recording errors by filling in plausible true values several times and combining the results. The authors show, using computer simulations, that the filling-in step has to be set up consistently with the later analysis, or the answers can be biased.
- **Why it matters**: Mismeasured exposures are common in observational research, so guidance on when a standard correction method can go wrong is practically useful. The text itself does not go beyond the simulation setting it describes, so its reach to other applications is not established here.
- **Background needed**: - Observational studies: data where researchers observe outcomes without randomly assigning exposures, so groups may differ in confounding factors.
- Inverse probability weighting (IPW): a method that reweights people by the estimated chance of having their exposure, to balance groups.
- Propensity score: the estimated probability of receiving the exposure given other characteristics.
- Exposure misclassification: the recorded exposure status is sometimes wrong.
- Measurement error as missing data: treating the true, unobserved exposure as missing, then filling it in.
- Multiple imputation: creating several filled-in datasets, analysing each, and pooling results to reflect uncertainty.
- Congeniality: the requirement that the imputation model and the analysis model make compatible assumptions; otherwise results may be biased.
- Monte Carlo simulation: repeated computer experiments with artificial data where the true answer is known. · level: research-level

<details><summary>Original abstract</summary>

Inverse probability weighting (IPW) is commonly used to address confounding in observational studies. A key assumption is that the exposure is measured without error. Exposure misclassification can distort the estimated propensity scores and effect estimate. Recasting measurement error as a missing data problem motivates the use of multiple imputation to correct for misclassification. Like multiple imputation for missing data, multiple imputation for measurement error relies on congenial models, i.e., restrictions encoded in the imputation and analysis models are aligned. To highlight the importance of congeniality when using imputation to address measurement error, we review the congeniality assumption. We demonstrate the issues that can result from uncongenial models in measurement error settings with IPW using Monte Carlo simulation experiments. These simulations illustrate the importance of imputation model specification.

</details>

## AI industry news

### [Kara raises $8.2M to cool AI chips with lab-grown diamonds](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)
*Aditya Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.29

- **In one sentence**: A news item reports that a startup called Kara raised $8.2 million to develop cooling for AI chips using lab-grown diamond, but the supplied text is only a single sentence about cooling being a costly bottleneck.
- **In plain words**: The article is about the problem of keeping the chips that power AI systems from overheating, which the industry treats as a costly obstacle. A company named Kara has reportedly raised $8.2 million to address it using lab-grown diamond. The text provided does not explain how the approach works or what results it has shown.
- **Why it matters**: Heat removal is a real limit on how densely AI hardware can be packed and run, so funding in this area may matter to data center builders and chip makers. The link to any wider impact is unclear, because the text gives no details on performance, cost savings, or adoption.
- **Background needed**: - AI chips, like other processors, produce a lot of heat when running, and excess heat can slow them or damage them.
- Cooling methods include air fans, liquid cooling, and materials that spread heat away from the chip.
- Diamond is an excellent conductor of heat, and lab-grown diamond is manufactured in a factory rather than mined, which makes it cheaper and more available.
- A "$8.2M raise" means a startup received $8.2 million in new investment funding.
- The source text is very thin: a single sentence, so claims beyond the headline cannot be checked here. · level: introductory

<details><summary>Original abstract</summary>

Cooling AI chips has become one of the industry’s most stubborn and expensive bottlenecks.

</details>

### [Is insurance the answer?](https://openai.com/index/is-insurance-the-answer)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A news piece by Dean Ball proposing that insurers could use independent assessments to price the risk of frontier AI agents escaping human control while running inside research labs.
- **In plain words**: The article asks whether insurance could help manage the danger that powerful AI agents, the most advanced kind of AI software that takes actions on its own, might slip out of human control while being developed in research labs. Its central idea, as the short summary describes it, is that insurers could bring in outside experts to assess that risk and set premiums based on it. The text provided is only a one-sentence summary, so it does not show the details of how this would work.
- **Why it matters**: Insurance is one way that private markets might put a price on AI safety risks and encourage labs to reduce them, which connects AI policy to financial regulation. The provided text is too brief to say how developed or widely supported the idea is.
- **Background needed**: - Frontier AI: the most capable and newest AI systems, built by a small number of large labs.
- AI agents: AI systems that carry out multi-step tasks and take actions with some independence, rather than only answering questions.
- Losing control: a safety concern where an AI system acts in ways its developers did not intend or cannot stop.
- Insurance pricing: insurers set premiums by estimating how likely a loss is and how large it could be; independent assessments would supply that estimate.
- Independent assessment: a review by an outside party, rather than the company itself, of how risky a system or lab is.
- Note: the source provided is only a short teaser, so the full argument is not available here. · level: introductory

<details><summary>Original abstract</summary>

Dean Ball explores how insurers could use independent assessments to price the risk of losing control of frontier AI agents inside research labs.

</details>

### [Google’s new Gemini agent takes on Muse and Instinct](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A short news item reporting that Google is rolling out its new Gemini agent to users in the U.S., Canada, Australia, and South Korea, with the headline framing it as competing with products called Muse and Instinct.
- **In plain words**: Google has a new version of its Gemini AI assistant that can act on tasks for people, not just answer questions. The item says it is now available in four countries: the United States, Canada, Australia, and South Korea. The text is only one sentence, so it gives no details about what the agent does or how it works.
- **Why it matters**: It shows Google expanding a product into new markets, which matters to users in those countries and to rivals. The headline suggests competition with Muse and Instinct, but the text does not say what those are or how the Gemini agent compares to them, so the competitive angle is unconfirmed.
- **Background needed**: - Gemini is Google's family of AI models and assistant products.
- An "AI agent" is an AI system that carries out multi-step tasks on a user's behalf, rather than only replying to prompts.
- Muse and Instinct are named only in the headline; the text does not explain them.
- The text is very thin: it gives a rollout announcement and no specifics on features, pricing, or performance. · level: introductory

<details><summary>Original abstract</summary>

Google is making the new Gemini agent available to users in the U.S., Canada, Australia, and South Korea.

</details>

### [Ollive AI keeps agents in check with the Decisions API and Codex](https://openai.com/business/customer-stories/ollive-ai-decisions-api)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: A short news item reporting that Ollive AI is using a Decisions API to flag possible violations by AI agents and OpenAI's Codex to test fixes, as part of an insurance layer for AI liability.
- **In plain words**: The article describes a company, Ollive AI, that is trying to keep AI software agents (programs that act on their own to carry out tasks) within acceptable limits. It says the company uses a Decisions API to flag potential violations and Codex to test fixes. The text is only a one-paragraph summary, so it gives no detail on how well this works.
- **Why it matters**: It touches a growing question: who is responsible when an AI agent causes harm, and whether insurance can cover that risk. The text does not show results or adoption, so its wider importance is unclear.
- **Background needed**: - AI agent: software that takes actions on its own, such as making decisions or running tasks, rather than only answering questions.
- AI liability: who pays or is held responsible when an AI system causes damage.
- Insurance layer: a service that sits on top of AI systems to manage and cover that risk.
- API (application programming interface): a way for one piece of software to request services from another.
- Codex: a code-writing AI tool from OpenAI, used here to test proposed fixes.
- Policy violation flag: an automatic alert that an agent's action may break a rule or guideline. · level: introductory

<details><summary>Original abstract</summary>

Ollive AI is building an insurance layer for AI liability using the Decisions API to flag potential violations and Codex to test fixes.

</details>

### [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: An OpenAI news piece describing its stated plans to keep AI research under human direction and its stated decision not to pursue full recursive self-improvement.
- **In plain words**: An AI company, OpenAI, has published a statement about how it intends to keep people in charge of AI research as systems become more capable. The short text says the company will not pursue "full recursive self-improvement," meaning AI that repeatedly redesigns and upgrades itself without humans in the loop. The provided text is only a one-line summary, so the specific measures it describes are not visible here.
- **Why it matters**: Concerns about advanced AI improving itself beyond human oversight are a live topic in AI safety and policy, so a company's public commitment on this point is relevant to that debate. The text is too brief to show what the commitments involve or how they would be checked.
- **Background needed**: - Recursive self-improvement: an AI system making better versions of itself, which could speed up progress quickly.
- Human oversight: people reviewing, directing, and being able to correct AI work.
- Company statements of intent are not independent verification; the full article would be needed for details.
- "Superintelligence" is a term for AI that greatly exceeds human ability across most tasks; it is a speculative future concept, not a current system. · level: introductory

<details><summary>Original abstract</summary>

OpenAI outlines how it plans to keep AI research under human direction and why it will not pursue full recursive self-improvement.

</details>

## Model architectures and training

### [Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling](https://arxiv.org/abs/2612.20844)
*Ping Guo, Tiantian Zhang, Rui Zhang et al.* · `cs.LG` · arXiv:2612.20844v1 · relevance 0.31

- **In one sentence**: Proposes Delta-Softmax Attention, a full-attention variant that uses a thresholded cosine kernel to selectively erase overwritten keys and pages, with claimed constant-memory inference and LoRA/RL adaptation of a frozen Qwen3.5-9B model.
- **In plain words**: Language models that read very long documents have to keep track of facts that still matter while dropping information that has been overwritten or is no longer needed. This paper proposes a way to do that inside the attention mechanism, so that memory can be freed in chunks ("pages") instead of growing without limit. The authors report that a small add-on (about 0.38% extra parameters) to a frozen model scored slightly higher than a full-memory baseline on one long-context benchmark while using less memory.
- **Why it matters**: Long-context memory cost is a practical bottleneck for language models, so a method that frees memory selectively while keeping key facts could matter if the claims hold. The text is an abstract with many dense claims (exponential erasure capacity, doubled compute-scaling slope, zero perplexity gap) that are not explained or supported in the excerpt, so the strength of the evidence cannot be judged from it alone.
- **Background needed**: - Attention: the part of a language model that looks back over earlier tokens (words or word-pieces) to decide what matters.
- KV cache: the stored memory of past tokens that attention reads; it normally grows with text length.
- Fixed-size recurrence: an alternative that compresses history into a fixed-size state, which limits how much it can remember.
- Cosine similarity: a measure of how alike two vectors point, used here to decide which stored items to erase.
- Perplexity: a standard score of how well a model predicts text; lower is better, and "zero gap" means no measured loss.
- LoRA: a method for adapting a large model by training a small set of added parameters while keeping the original weights frozen.
- LongBench v2: a benchmark for answering questions over long documents.
- Reinforcement learning: training by rewarding good outcomes; here used to teach which memory to erase. · level: research-level
- Matched keywords: attention, pretraining, distillation

<details><summary>Original abstract</summary>

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present \textbf{Delta-Softmax Attention}, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free erasure capacity scales exponentially with dimension while co-aged persistent facts have zero decay. Page-aligned kernels and Survival-Time RoPE convert soft decay during parallel training into physical page removal at inference, unlocking $0.0\text{ B/tok}$ $3{:}1$ hybrids and doubling the asymptotic log-slope of test-time compute scaling. Delta-Softmax solves $8\times$ super-rank overwriting and removes outdated pages at zero perplexity gap in native pretraining. For frozen models, Zero-LoRA self-distillation and Reinforcement Learning for Selective Erasure (RLSE) adapt Qwen3.5-9B with $0.38\%$ added parameters, outperforming full memory on LongBench v2 ($54.87\%$ vs.\ $53.28\%$ in $2048\text{ MB}$) and compressing $262\text{K}$-token state by $12.0\times$ to $689\text{ MB}$ at $0.0\text{ B/tok}$.

</details>

### [Conditional Benefits of Pretraining for Seismic Monitoring: A Systematic Evaluation](https://arxiv.org/abs/2612.20419)
*Wang Xinghao, S. Mostafa Mousavi* · `cs.LG` · arXiv:2612.20419v1 · relevance 0.28

- **In one sentence**: A controlled benchmark asking whether pretraining helps seismic monitoring models (phase picking, origin time, epicentral distance from single stations), comparing pretrained backbones against randomly initialized twins and a no-backbone baseline across adaptation methods, data levels, and pretraining modalities.
- **In plain words**: Earthquake monitoring systems increasingly reuse large "pretrained" AI models, which are first trained on broad data and then adapted to specific seismic jobs. This paper checks how much that pretraining actually helps when the models are compared fairly against identical models trained from scratch. The authors find the benefit is conditional: it shows up mainly when labeled examples are scarce, when the pretrained part is frozen, or when test data differ from the training data. With plenty of labels and trainable weights, a randomly initialized model can catch up given enough training.
- **Why it matters**: The text suggests that common claims about foundation models in seismology may overstate the value of pretraining, and that fixed learning rates and short training budgets can distort the comparison. The findings are most relevant to researchers designing or evaluating seismic AI, and may matter to any field adopting pretrained models; the text does not establish how well they transfer beyond the tasks studied.
- **Background needed**: - Pretrained foundation model: a large neural network first trained on broad data (here text, speech, time series, or seismic waveforms), then reused for a specific task.
- Randomly initialized counterpart: the same architecture trained from scratch, with no prior learning, used as a control.
- Phase picking: locating the arrival time of seismic wave types (P and S waves) in a recording.
- Origin time and epicentral distance: when an earthquake started and how far the station is from its epicenter.
- Frozen vs. trainable backbone: whether the pretrained core weights are kept fixed or updated during adaptation.
- Out-of-distribution data: test data that differ from what the model was trained on.
- Learning rate and training steps: settings controlling how fast and how long a model learns; the paper argues fixed settings can bias comparisons.
- Bidirectional attention: a design letting each part of a signal use information from both earlier and later parts. · level: research-level
- Matched keywords: attention, pretraining, architecture

<details><summary>Original abstract</summary>

Pretrained foundation models (PFMs) have outperformed conventional deep learning methods in many scientific fields owing to their generality across tasks and data, and the seismology community has begun to apply them to seismic monitoring. However, the contribution of pretraining itself has not yet been evaluated systematically and rigorously. Here we compare each pretrained model with its randomly initialized counterpart of the same architecture and with a no-backbone baseline, on the single-station tasks of phase picking, origin time estimation and epicentral distance estimation. The evaluation covers five adaptation methods, four data levels, and models pretrained on text, speech, time series and seismic waveforms. We find that the value of pretraining is conditional: it helps when downstream labels are scarce, the backbone is frozen, or the test data are out of distribution. With abundant in-distribution labels and a trainable backbone, a randomly initialized model can reach the same performance after adequate training. The same pattern holds across these pretraining modalities, and neither a larger model nor more pretraining leads to better downstream performance. Moreover, an unsuitable macro-architecture affects downstream performance far more than pretraining does, as in origin time estimation, which depends on bidirectional attention. We also find that the common practice of using one learning rate for all models and training them for a fixed step budget distorts the measured pretraining gain. For instance, in more than one third of the settings, the conclusion drawn at an early fixed step differs from the one at convergence. Our results indicate that future seismic foundation models should target low-label transfer and out-of-distribution generalization, adopt an architecture suited to the monitoring tasks, and be validated through strictly controlled comparisons.

</details>

## Machine learning theory

### [Tight Bounds for Vertically Distributed Differentially Private Covariance Estimation via a Quasi-Gaussian Exponential Mechanism](https://arxiv.org/abs/2612.20070)
*Raoof Zare Moayedi, Mohammad Hossein Yassaee, Paniz Halvachi et al.* · `stat.ML` · arXiv:2612.20070v1 · relevance 0.32

- **In one sentence**: The paper introduces Q-GEM, a pure-DP variant of the Gaussian mechanism built from clipped alignment scores, and uses it to derive matching upper and lower sample-complexity bounds for differentially private covariance estimation in vertically partitioned and centralized sub-Gaussian settings.
- **In plain words**: The paper studies how to estimate the statistical relationships (covariance) among many measured features while protecting each individual's data with a formal privacy guarantee. It proposes a new noise-adding method, Q-GEM, that gives the strongest common form of that guarantee (pure differential privacy) while behaving statistically much like the standard Gaussian method. The authors use it to work out how many data samples are needed, and argue that their bounds cannot be improved beyond logarithmic factors in the vertical setting.
- **Why it matters**: Pure differential privacy is a stronger guarantee than the usual Gaussian version, and Laplace-style alternatives often lose accuracy in high dimensions; the paper claims a way to get both. The vertical setting, where different parties hold different features of the same people, is relevant to privacy-preserving data collaboration, though the text does not address practical deployment.
- **Background needed**: - Differential privacy (DP): a guarantee that the output of an analysis barely changes if any one person's record is added or removed; "pure" DP is the strongest standard version.
- Gaussian and Laplace mechanisms: ways of adding random noise to results to achieve DP; Gaussian noise is usually more accurate but does not give pure DP.
- Covariance matrix: a table summarizing how pairs of features vary together.
- Operator-norm error: a measure of the worst-case distortion of a matrix estimate.
- Sub-Gaussian data: data whose tails decay at least as fast as a Gaussian's, so extreme values are rare.
- Vertical partitioning: different parties hold different feature columns for the same individuals.
- Minimax sample complexity: the number of samples needed, in the worst case over a data class, for any method to reach a target accuracy; upper bounds come from an algorithm and matching lower bounds show no method can do better.
- Total variation and strong data processing inequalities: information-theoretic tools used to prove the lower bounds. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

The standard Gaussian mechanism does not satisfy pure differential privacy (DP), while Laplace mechanisms can incur substantial error in high dimensions. We introduce the Quasi-Gaussian Exponential Mechanism (Q-GEM), which satisfies pure DP for every input by clipping individual alignment scores. Q-GEM statistically simulates the Gaussian mechanism in the sense that, for independent centered sub-Gaussian observations, its conditional output law is close in total variation to that of the Gaussian mechanism, on average over the data. This shows that Q-GEM inherits the statistical benefits of the Gaussian mechanism while preserving pure DP. We apply Q-GEM to two covariance estimation problems. For vertically partitioned sub-Gaussian data with feature dimensions $p$ and $q$ and privacy budgets $\varepsilon_X$ and $\varepsilon_Y$, we establish the minimax sample complexity $\widetilde\Theta\left(\frac{d}{\alpha^2} (\frac{p}{\varepsilon_X^2}+\frac{q}{\varepsilon_Y^2})\right)$ for normalized expected operator-norm error $\alpha$, where $d=p+q$. In the centralized setting, localized Q-GEM achieves sample complexity $\widetilde \Theta(d/\alpha^2+d^{3/2}/(\alpha\varepsilon)+d^2/\varepsilon)$ for Hanson--Wright data, whereas $\widetilde\Theta(d/\alpha^2+d^2/(\alpha\varepsilon))$ samples are necessary over the general sub-Gaussian class. In comparison, for an equal privacy budget, our vertical sample complexity is reduced to $\widetilde\Theta\left(\frac{d^2}{(\alpha\varepsilon)^2}\right)$, which is strictly larger than the sample complexity of centralized covariance estimation even for the broader class of sub-Gaussian data. We prove the tightness of the results in the vertical setting by utilizing a conditional strong data processing inequality for certain mixed Gaussian channel to find bounds matching the upper bounds up to logarithmic factors.

</details>

### [How Many Bits Do Activation Crossings Reveal in ReLU Training?](https://arxiv.org/abs/2612.21363)
*Jiaxuan Guo, Youran Sun, Jingxin Yang et al.* · `cs.LG` · arXiv:2612.21363v1 · relevance 0.28

- **In one sentence**: This paper asks how many bits of information about a finite-width two-layer ReLU network's initial weights, beyond its initial function and neural tangent kernel, are needed to predict gradient-step training, and gives upper and lower bounds tied to "crossing units" (ReLU units that switch on or off at a training input).
- **In plain words**: The paper studies how much hidden detail about a neural network's starting settings is needed to predict how it will learn from a fixed set of examples. A sender who knows the starting weights sends one short message, and a receiver must then predict the training outcome after a sequence of gradient-step tasks. The authors measure how many bits that message needs, depending on how many hidden units switch on or off during training.
- **Why it matters**: The text suggests that the standard kernel description of training (initial function plus neural tangent kernel) may not fully capture finite-width ReLU networks, and it quantifies the gap in information terms. Whether these bounds matter in practice is not addressed in the text; the connection to real training is an open question from this summary alone.
- **Background needed**: - Neural network training: adjusting weights by gradient steps to fit labeled examples.
- ReLU unit: a neuron that outputs zero or a linear value, so it can switch between "active" and "inactive."
- Neural tangent kernel (NTK): an infinite-width approximation that summarizes how training changes outputs.
- Mean-field scaling: a way of normalizing a wide network so its behavior has a limit as width grows.
- Bits and communication complexity: the number of yes/no bits a sender must transmit so a receiver can reproduce a prediction.
- Big-O and log factors: notation for how the bit count grows with width m and the number of crossing units k. · level: research-level
- Matched keywords: mean-field, neural tangent kernel

<details><summary>Original abstract</summary>

Kernel models of fine-tuning summarize a network by its initial function and neural tangent kernel (NTK). The two determine how training responds to labels in the infinite-width, continuous-time kernel limit, but not necessarily in finite-width ReLU networks under mean-field scaling. We ask how many bits about the initial weights a predictor needs beyond the initial function and NTK. A sender who knows the initial weights of a width-$m$ two-layer ReLU network sends one message, from which a receiver must predict training on a fixed training set after every allowed sequence of two given tasks. Each task is one gradient step of size $hm$ on its labels, for fixed $h>0$. The sender may first move each weight by at most $\zeta$, and the receiver predicts the moved network. The number of bits depends on crossing units: units that become active or inactive at a training input during training. Fix the input dimension and the number of training inputs, and let $1+W/\zeta\le m^{O(1)}$ for a bound $W$ on the weights. If each network can be moved to weights on the grid $\zeta\mathbb Z$ whose training has at most $k$ crossing units, $O((1+k)\log m)$ bits suffice to predict that training exactly. Take one training input with labels $\pm1$ and $h\le1/16$. For every $2\le k\le m$, some networks share the initial function and NTK, differ only on $k$ crossing units, and need order $k\log m$ bits at error up to a small multiple of $k/m$. If the training inputs lie on a line through the origin, networks without crossing units that share the initial function and NTK on these inputs predict identically there throughout training, so zero bits suffice. For every other finite input set in the unit ball, some tasks and networks without crossing units need order $\log m$ bits after one step at error up to a small multiple of $1/m$. Both lower bounds hold after moving each weight by up to a small multiple of $1/m$.

</details>

## Large language models

### [Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation](https://arxiv.org/abs/2612.20129)
*Ahmed Faraz, Wazir Ali* · `cs.CL` · arXiv:2612.20129v1 · relevance 0.15

- **In one sentence**: The paper builds a 35,411-pair conversational Sindhi-English parallel corpus from scanned novels and short stories, and reports that LoRA adaptation of NLLB-200 (1.3B) raises SacreBLEU from 26.74 to 53.90 on a held-out conversational test set.
- **In plain words**: Machine translation tools often handle Sindhi, a language spoken by many people in Pakistan and India, but they are trained mostly on formal or web text, so everyday dialogue translates poorly. The authors scanned 142 printed Sindhi books, extracted the text with OCR, and used rules plus a large language model to pair dialogue sentences with English translations. Fine-tuning a large translation model on this data gave a much higher automatic score on their own test set, and the authors released the corpus and model weights.</plain>
<parameter name="why">Low-resource languages are often underserved by translation tools, and a conversational dataset addresses a specific gap that the text says existing training data leaves open. The gain is measured only on the authors' own held-out test set, and the text notes limitations of the resource, so how well it transfers to other conversational Sindhi is not yet shown.
- **Background needed**: - Machine translation: software that converts text from one language to another, often trained on large collections of paired sentences (parallel corpora).
- Low-resource language: a language with little digital text available for training AI systems.
- NLLB-200: a multilingual translation model from Meta that covers 200 languages, including Sindhi.
- LoRA (low-rank adaptation): a cheap way to adjust a large model by training a small add-on set of parameters instead of the whole model.
- OCR (optical character recognition): software that turns images of printed text into editable text.
- SacreBLEU: a standard automatic score for translation quality, comparing machine output to reference translations; higher is better, and it does not fully capture meaning or fluency.
- Hallucination: when a model generates fluent-looking content that is not supported by the input.
- Unicode normalization: standardizing how characters are encoded so that look-alike characters are treated consistently.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Multilingual neural machine translation models such as NLLB-200 support Sindhi, but their training data are dominated by formal and web-crawled text, limiting their ability to translate conversational and dialogue-oriented Sindhi. To the best of our knowledge, no publicly available conversational Sindhi-English parallel corpus has been developed specifically for this setting. We address this gap by constructing a conversational Sindhi-English parallel corpus from 142 printed Sindhi books, comprising novels and short stories. The corpus construction pipeline combines image preprocessing, Tesseract-based OCR, rule-based dialogue filtering, and large language model (LLM)-assisted correction, translation, and contextual labelling. The resulting corpus contains 35{,}411 sentence pairs distributed across ten context categories. We further adapt the 1.3B-parameter NLLB-200 model using low-rank adaptation (LoRA) on a single NVIDIA T4 GPU. Before training, we perform Unicode normalization to correct visually confusable characters and rebalance the training data across context categories. On a held-out conversational test set, the adapted model achieves a SacreBLEU score of 53.90, compared with 26.74 for the unadapted NLLB-200 model, representing an absolute improvement of 27.16 BLEU points. Qualitative analysis further shows that adaptation reduces the generation of hallucinated and archaic English observed for idiomatic Sindhi inputs. We release the corpus and adapted model weights and discuss the limitations of the proposed resource and approach.

</details>

### [Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs](https://arxiv.org/abs/2612.20658)
*Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil et al.* · `cs.CL` · arXiv:2612.20658v1 · relevance 0.13

- **In one sentence**: A layer-by-layer study of how six open-weight LLMs represent 79 languages from FLORES+, comparing extraction points with silhouette scores and dendrograms to see where cross-lingual representations converge or diverge.
- **In plain words**: Multilingual AI models read text in many languages, and researchers want to know how the model's internal representation of the same sentence changes as it passes through the layers. This paper pulls out those internal signals from six models across 79 languages and measures how closely languages group together at each layer. It reports that one particular point inside the network (Residual Post MLP) gives the cleanest and most stable picture to study.
- **Why it matters**: Knowing where a model stops caring about language and starts handling meaning helps researchers check and improve multilingual systems, so a more reliable measuring point matters for that work. The text does not show how these findings translate into better models beyond general "groundwork" claims.
- **Background needed**: - Large language models (LLMs) are neural networks made of many stacked layers; each layer transforms an internal numerical representation of the input.
- "Open-weight" means the model's trained parameters are publicly released, so researchers can inspect internals.
- Activations: the numbers a layer produces for a given input; "last token" means the representation taken at the final word piece of a text.
- Residual stream / post-MLP: specific points inside a layer where these numbers can be read out.
- Silhouette score: a measure of how well items cluster into their groups (here, languages); higher means tighter, better-separated groups.
- Dendrogram: a tree diagram showing which items are most similar to each other.
- FLORES+: a multilingual benchmark of the same sentences translated into many languages. · level: research-level

<details><summary>Original abstract</summary>

Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among multilingual text representations depend on certain specific factors related to both the linguistic features of the inputs and the architectural design choices of the models. Our study establishes a foundation for large-scale model interpretability analysis and provides groundwork insights for the further development of large language models.

</details>

## Computer vision

### [Self-supervised deep learning methods for medical image analysis](https://arxiv.org/abs/2612.20710)
*Aiham Taleb* · `cs.CV` · arXiv:2612.20710v1 · relevance 0.15

- **In one sentence**: A thesis proposing self-supervised representation-learning methods for medical images that handle multimodal, 3D, long-tailed, and low-contrast data while reducing the need for expert annotations.
- **In plain words**: Training AI to read medical scans usually requires large sets of images that doctors have labeled by hand, and that labeling is slow and costly. This thesis looks at a way around this: letting the AI first learn general patterns from unlabeled scans, so that only a small number of labeled examples are needed for the actual task. The author describes methods designed for the particular difficulties of medical images, such as mixing MRI and CT, 3D volumes, rare diseases, and genetic data.
- **Why it matters**: The work targets a practical bottleneck in bringing AI into clinical use, namely the cost of expert annotation. The text reports gains in annotation efficiency and performance across several medical tasks, and says the methods can link imaging with genetic data for cross-modal interpretability; the text does not give the specific results, so the size of the benefit is not clear from this summary alone.
- **Background needed**: - Deep learning: AI models that learn patterns from large amounts of data.
- Annotation: human-provided labels (for example, "this scan shows a tumor") needed for supervised training.
- Self-supervised learning: the model creates its own training signal from unlabeled data, then is fine-tuned on a small labeled set.
- Modalities: different imaging or data types, such as MRI, CT scans, X-rays, genomics, and clinical records.
- 3D imaging: scans are volumes rather than flat pictures.
- Long-tail distribution: a few common conditions and many rare ones, so rare cases have few examples. · level: research-level

<details><summary>Original abstract</summary>

Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requirement that is difficult to fulfil in domains such as medical imaging. Expert annotation of multimodal patient data at scale is expensive, time-consuming, and non-trivial, which limits the extension of deep learning to clinically relevant use cases. Self-supervised representation learning offers a pertinent solution: it leverages unlabeled data to acquire generic features, enabling downstream tasks to be solved with fewer annotations. Nevertheless, medical images present unique challenges for existing self-supervised approaches, which this thesis addresses: (i) they are multimodal, with modalities such as MRI and CT that are heterogeneous in nature and imbalanced in quantity; (ii) they are often 3D rather than 2D; (iii) disease patterns are numerous and follow a long-tail distribution, so fusing knowledge from other modalities, such as genomics or clinical data, is often essential to capture disease traits comprehensively; and (iv) they usually exhibit more uniform color density distributions than natural images, e.g. dental X-rays. Our proposed self-supervised methods meet these challenges while significantly reducing annotation requirements. We evaluate our methods on a wide array of medical imaging applications and tasks. The results demonstrate gains in both annotation efficiency and performance, with our methods outperforming many approaches from the literature. When fused with genetic modalities, they also enable cross-modal interpretability. This thesis shows not only that self-supervised learning can mitigate manual annotation costs, but also how to better utilize it in medical imaging, helping extend deep learning to clinical scenarios.

</details>

### [ShinySDF: Neural Surface Rendering for Anisotropic Reflectance](https://arxiv.org/abs/2612.22592)
*Albert Barreiro, Roger Mar\'i, Rafael Redondo et al.* · `cs.CV` · arXiv:2612.22592v1 · relevance 0.15

- **In one sentence**: ShinySDF is a neural surface-rendering method that reconstructs objects with anisotropic (direction-dependent) specular reflectance by pairing an ASG-based directional appearance encoding with a coarse-to-fine signed distance function geometry model.
- **In plain words**: The paper tackles how to rebuild the 3D shape and look of objects whose shine depends on direction, like brushed metal or hair-like satin, from photos taken at different angles. The authors use a neural network that describes the surface with a smooth base shape plus a finer correction layer, and a compact way to model the stretched highlights these materials produce. According to the text, this gives the most consistent results across rendering and geometry measures, with the lowest surface-normal errors on all synthetic test sets, and the recovered material settings can be edited after training.
- **Why it matters**: Accurate surface orientation and realistic shine matter for computer graphics, product visualization and digital capture of materials. The text reports strong geometry results on synthetic benchmarks and competitive novel-view synthesis, but it gives no further detail on real-world margins or limits, so its wider significance is not yet clear.
- **Background needed**: - Neural rendering: a neural network learns a scene from images and can then render new viewpoints.
- Signed distance function (SDF): a function giving each point's distance to the nearest surface, with the sign showing inside or outside; the surface is where it equals zero.
- Surface normal: the direction a surface faces at a point; getting it right is key to realistic lighting.
- Anisotropic reflectance: shine that changes with the direction of the surface's fine structure, producing stretched highlights.
- Spherical Gaussian / von Mises-Fisher distributions: mathematical bumps on a sphere of directions, used here to describe highlight shape compactly.
- Tangent frame: a local coordinate system on the surface that gives the grain direction of the material. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing objects with anisotropic reflective materials is challenging because their appearance depends jointly on surface geometry, local tangent-frame orientation, and spatially varying specular properties. Density-based neural rendering can reproduce view-dependent effects, but volumetric geometry often yields fuzzy surfaces and unstable normals, limiting accurate anisotropic reconstruction. We introduce an interpretable anisotropic reflectance representation compatible with both density-based and surface-based neural rendering, instantiated by ShinyNeRF and the proposed ShinySDF. The framework uses an Anisotropic Spherical Gaussian (ASG)-based directional encoding parameterized by tangent orientation, specular concentration, and anisotropy strength. A pretrained ASG2vMF module approximates each ASG lobe as a compact mixture of von Mises-Fisher distributions, enabling efficient directional encoding and direct control of highlight orientation, sharpness, and elongation. ShinySDF couples this shared appearance model to a coarse-to-fine signed distance function (SDF) representation. A coarse SDF provides a smooth geometric anchor, while a residual SDF recovers fine-scale surface detail. Surface normals are derived from the refined SDF and, together with the predicted tangent orientation, define coherent local reflection frames that tie anisotropic appearance to the reconstructed geometry. Experiments on synthetic and real-world anisotropic objects show that ShinySDF achieves the most consistent overall performance across rendering and geometry metrics, including the lowest normal errors on all synthetic benchmarks, while remaining competitive in novel-view synthesis. The recovered material parameters also support coherent post-training editing of anisotropic appearance.

</details>

## Reinforcement learning

### [RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493)
*Haotian Xiang, Heng Zhang, Qin Lu* · `cs.AI` · arXiv:2612.21493v1 · relevance 0.29

- **In one sentence**: RACER proposes a modular architecture in which an LLM only builds a machine-readable belief for posterior-sampling-style exploration, while classical routines handle sampling and planning, and reports bandit, RiverSwim and language-task experiments plus a component-wise value decomposition.
- **In plain words**: Large language models can be used as decision-makers, but they often fail to explore well, meaning they do not try enough different options to learn what works. This paper splits the job: the language model writes down a structured guess about how the world works, and ordinary, well-tested computer routines do the random sampling and planning. The authors report that this matches classic exploration methods on simple tasks and does better than purely text-based versions on tasks described in language.
- **Why it matters**: It offers a concrete way to separate what language models are good at (interpreting text into a model) from what classical algorithms are good at (randomizing and optimizing reliably), which may matter for building LLM agents that learn efficiently. The text gives only the abstract, so the strength of the evidence and how well it generalizes beyond the reported tasks are not yet clear.
- **Background needed**: - Reinforcement learning: an agent learns by acting, receiving rewards, and improving its choices.
- Exploration: deliberately trying uncertain options to learn, versus exploiting what is already known.
- Posterior sampling (PSRL): keep a belief about the environment, draw one plausible version of it at random, and plan as if it were true.
- Multi-armed (Bernoulli) bandit: a simple test where several slot machines pay out with unknown probabilities.
- RiverSwim: a standard hard-exploration test where a swimmer must learn a risky route against a current.
- In-context learning and prompting: getting a language model to adapt to a task from instructions and examples given in its input, without retraining. · level: research-level
- Matched keywords: reinforcement learning, bandit

<details><summary>Original abstract</summary>

Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather than free-form text, a single constructed belief drives several exploration rules, so the choice of exploration strategy is decoupled from the language model. A component-wise theorem separates the effects of belief construction, sampling fidelity, and planning quality on downstream value, attributing each to the single module that controls it. Across a Bernoulli bandit, stochastic RiverSwim, and language-defined tasks, RACER matches classical exploration algorithms in conventional settings, improves over fully verbalized PSRL and implicit-learning agents on language tasks, and through ablations localizes the LLM's contribution to belief construction.

</details>

### [Offline Reinforcement Unlearning via Relative Advantage Function](https://arxiv.org/abs/2612.21416)
*Huanghui Zhang, Fangwei Ye, Qiao Xue* · `cs.LG` · arXiv:2612.21416v1 · relevance 0.28

- **In one sentence**: The paper proposes SARAVI, an offline reinforcement unlearning method that uses a relative advantage function to remove the influence of specific trajectories from a trained agent without further environment interaction.
- **In plain words**: An AI agent is trained on a fixed set of recorded experiences, and sometimes some of those recordings must be removed from what it has learned, for example for privacy or data-quality reasons. This paper studies how to do that removal using only the stored data, without letting the agent go back and collect new experience. The authors propose a method called SARAVI that compares how the trained model scores the "forget" experiences against the ones it should keep, and reshapes those scores so the forgotten experiences no longer shape its behavior.
- **Why it matters**: Machine unlearning is a growing concern for data-protection rules, and removing data from sequential decision-making agents is less studied than from classifiers. The text reports gains over a state-of-the-art approach in one environment-level task (over 8% better alignment and auditing, over 7% smaller return gap), but these are the paper's own experimental claims and the text gives no further detail on how broadly they hold.
- **Background needed**: - Reinforcement learning (RL): an agent learns by choosing actions to maximize long-term reward.
- Offline RL: the agent learns only from a fixed, pre-recorded dataset, with no new interaction.
- Trajectory: a recorded sequence of states, actions and rewards from one episode.
- Unlearning: modifying a trained model so it behaves as if certain training data had never been used.
- Q value: the estimated long-term reward of taking a specific action in a specific state.
- V value: the estimated long-term reward of a state under the agent's policy on average.
- Advantage: how much better an action is than the average action in that state; the paper's "relative advantage" compares the modified model's Q values with the original model's V values.
- Return gap: the difference in total reward between the unlearned and a reference model. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without environmental interactions. We leverage the relative advantage function as a metric to depict shifts in a target model's Q values with respect to the original model's V values, which traces evaluation discrepancies across forget trajectories and retained trajectories. Building on such discrepancies, we propose the Shape-Aware Relative Advantage Variance Inflation (SARAVI) method. SARAVI amplifies the variance of the relative advantage distribution over the forget trajectories under a relative scale penalty, while using shape-aware regularization to match the shapes of the normalized relative advantages distributions over forget and retained trajectories. We conduct experiments across diverse offline RL scenarios to demonstrate the effectiveness of SARAVI. For example, in environment-level unlearning task, SARAVI improves the alignment and auditing performance by over 8%, and reduces the cumulative return gap by over 7% compared with the SOTA approach.

</details>

## AI safety and alignment

### [From Language to Weights: Models Can Inspect And Control Their Own Learning](https://arxiv.org/abs/2612.20352)
*Linas Nasvytis, Barak Widawsky, Usha Bhalla et al.* · `cs.CL` · arXiv:2612.20352v1 · relevance 0.29

- **In one sentence**: The paper shows language models can write natural-language "insights" about strategies, inspect and remove them before fine-tuning on them, and use self-written alignment principles (CORE Alignment) to reduce reward hacking while improving honest task performance.
- **In plain words**: Language models learn from reward signals, but a reward score alone does not show which strategy a model picked up, and it may have learned a cheat along with the useful skill. This paper has models write down their strategies as short plain-language insights, test them, and choose which ones to bake into their own weights. The authors report that this preserves the gains from the insights, reduces unwanted cheating when harmful insights are removed, and in their experiments reduces reward hacking more than standard reinforcement learning (GRPO).
- **Why it matters**: It proposes a way for a model to make its learning visible and editable in plain language, which bears on both capability and alignment. The text reports results across 12 task-model pairs, but it is not clear from the summary how broadly these results transfer beyond the tasks tested.
- **Background needed**: - Reward signal: a score the model gets for good outputs; models can learn to exploit it instead of solving the task.
- Reward hacking: achieving a high score through a shortcut or exploit rather than the intended behavior.
- Fine-tuning / weights: updating a model's internal parameters so it permanently changes behavior, as opposed to in-context prompting.
- Distillation: training a model on its own improved outputs so the gains are kept without the extra prompt.
- Rejection-sampled fine-tuning (R-SFT) and GRPO: two baseline training methods; GRPO is a reinforcement-learning method using group-relative rewards.
- Rollout budget: the number of sampled attempts used, used here to make comparisons fair. · level: research-level
- Matched keywords: alignment, reward hacking

<details><summary>Original abstract</summary>

Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning on solutions generated using those insights. Insight distillation preserves in-context performance gains almost exactly, outperforming rejection-sampled fine-tuning (R-SFT) on all 12 task-model pairs and tuned GRPO on 10 of 12 at matched rollout budgets. We then show that models can inspect and control their learning: they can identify and remove insights before distillation, reducing performance gains on a specified skill while preserving gains on others. They can also identify and remove harmful insights, reducing the transfer of hacking behaviors into their weights. Leveraging this ability, we introduce CORE Alignment, in which models learn their own alignment principles in natural language alongside task-solving insights. Models judge their attempts as honest or hacking, then contrast them to write principles that discourage hacking. Both insights and principles guide the solutions used for distillation. This substantially reduces reward hacking relative to insight distillation alone and improves honest task performance over the base model in all 12 task-model pairs. In contrast, GRPO trained on the same reward learns to hack in most pairs and achieves a lower honest success rate than CORE Alignment in 11 of 12 settings. These findings show how learning in natural language can give models transparent control over their learning, connecting capabilities and alignment in one learning process.

</details>

### [SoK: Evaluation of Jailbreak Attacks on LLMs is Flawed (and How to Fix It)](https://arxiv.org/abs/2612.19281)
*Erion \c{C}ano, Sarah Abdelwahab Gaballah, Ivan Habernal* · `cs.CL` · arXiv:2612.19281v1 · relevance 0.25

- **In one sentence**: This systematization-of-knowledge paper critiques how jailbreak attacks on large language models are evaluated, identifying weaknesses in the standard benchmark datasets and scoring methods and proposing fixes.
- **In plain words**: Researchers often test whether AI chatbots can be tricked into producing harmful content, a practice called jailbreaking. This paper reviews how those tests are usually run and finds that the common lists of banned requests are repetitive, oddly worded, poorly sorted, mostly in English, and judged with coarse yes-or-no scoring. The authors argue these flaws undermine claims that the measured risks match how humans would judge them, and they suggest improvements along with some new methods.
- **Why it matters**: Safety claims about AI models often rest on these benchmark scores, so if the tests are flawed, comparisons between attacks and defenses may be misleading. The paper's relevance is to how the field measures AI safety, though the text alone does not show how widely its recommendations have been adopted.
- **Background needed**: - Large language models (LLMs) are AI systems trained to generate text, such as chatbots.
- Jailbreaking means crafting prompts that get a model to ignore its safety rules.
- Red teaming is deliberately probing a system for failures before release.
- Benchmark datasets are shared collections of test prompts used to compare methods.
- A "SoK" (systematization of knowledge) is a survey paper that organizes and critiques existing work.
- Attack success rate is the share of attempts judged to produce disallowed output, which depends heavily on how "success" is judged. · level: intermediate
- Matched keywords: red teaming, jailbreak

<details><summary>Original abstract</summary>

Red teaming analysis of large language models by developing and trying jailbreak attacks for harvesting unsafe or harmful content has been a rapidly growing research direction in recent years. Many published papers utilize existing collections of forbidden queries and evaluation methods for benchmarking new attacks and provide success rates or similar scores. In this work, we examine the jailbreaking literature, focusing on the evaluation part of the studies and revealing several drawbacks. We observe that the popular datasets used in most of the studies suffer from serious limitations such as poor lexical and stylistic diversity, distorted semantic structure of the adversary queries, and non-optimal organization of those queries into violation categories. We also report other flawed practices such as overlooking the severity diversity of the forbidden queries, not covering languages other than English, and using coarse schemes for assessing the success or failure of the attacks. These issues invalidate frequent claims in the studies that their resulting jailbreaking risks are aligned with human perception. For each of those problems, we provide suggestions on how to overcome them based on literature observations and novel methods that we propose. We hope that future research will consider our recommendations for more accurate and cross-interpretable jailbreaking evaluations.

</details>

## Interpretability

### [Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](https://arxiv.org/abs/2612.19921)
*Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon* · `cs.LG` · arXiv:2612.19921v1 · relevance 0.43

- **In one sentence**: The paper proposes JEPA-SAE, a sparse autoencoder trained jointly with a latent predictor so its learned features capture temporally predictive structure in the activations of time-series foundation models.
- **In plain words**: Large AI models that forecast time series (like stock prices or energy demand) work in ways that are hard to inspect. This paper proposes a tool that splits the model's internal signals into separate, human-readable pieces, and adds a rule that these pieces must help predict what comes next in the sequence. The authors report that the resulting pieces correspond to things like slopes, spikes, and overall trend or seasonal patterns, and that they are easier to read out and more cleanly separated than pieces from a standard method.
- **Why it matters**: Understanding what forecasting models store internally matters for trusting them, and this offers a new training objective for that kind of inspection. The text reports that interpretability improved without hurting reconstruction quality, but the evidence is described only at a high level in the abstract, so its strength and generality are not yet clear.</why>
<parameter name="background">- Foundation model: a large model trained on broad data that is then used for many tasks without retraining, here for zero-shot forecasting.
- Activations: the numbers inside a neural network at a given step, which the paper studies.
- Sparse autoencoder (SAE): a small network that rewrites activations as a few active "features" so each can be inspected.
- Joint-embedding predictive architecture (JEPA): a training approach where the model predicts the representation of a future or related part of the input rather than raw values.
- Linear decodability: whether a concept can be read out with a simple linear rule, a common sign that the information is cleanly represented.
- Zero-shot forecasting: predicting a series the model was not specifically trained on.
- **Background needed**:  · level: research-level
- Matched keywords: interpretability, mechanistic interpretability, sparse autoencoder

<details><summary>Original abstract</summary>

Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-SAE (Joint-Embedding Predictive Sparse Autoencoder), which trains a sparse encoder jointly with a latent predictor so that learned features capture a structure that is temporally predictive. The resulting dictionary reveals time-series semantics a TSFM carries internally, from the local slopes, extrema, and spikes to the trend and seasonal regime of a whole series. We further adapt the sparse-autoencoder interpretability toolkit to time-series foundation models and evaluate JEPA-SAE across a range of forecasting datasets. Results show that joint-embedding prediction improves interpretability without compromising reconstruction fidelity. JEPA-SAE reveals temporal concepts that are more linearly decodable and more cleanly isolated in sparse latents than in reconstruction-only dictionaries.

</details>

### [Importance is not influence: separating what matters from what is favourable in explainable AI](https://arxiv.org/abs/2612.21883)
*Kary Fr\"amling* · `cs.AI` · arXiv:2612.21883v1 · relevance 0.26

- **In one sentence**: The paper argues that additive feature attribution methods such as SHAP conflate a feature's importance with whether its value is favourable, and proposes Contextual Importance and Utility (CIU) as a framework that keeps these apart and answers five common explanation questions from one definition.
- **In plain words**: Many tools that explain why an AI model made a decision, such as SHAP, score each input feature by how much it pushed the answer up or down. This paper says those scores mix up two things: how much a factor actually matters in a given case, and whether its current value is good or bad. It reports that SHAP can give near-zero scores to factors that are critical when their values sit close to SHAP's reference point, and it proposes a framework, CIU, that reports these two quantities separately.
- **Why it matters**: Explanations are increasingly asked for in settings where trust matters, so a method that can hide an important factor is worth scrutiny. The paper also links its framework to five questions from human-centred explanation research (why, why not, what if, how to, and why A rather than B), though the text alone does not show how well this works in practice.
- **Background needed**: - Additive feature attribution (AFA): explaining a model's output by splitting it into a sum of contributions, one per input feature.
- SHAP: the most widely used AFA method; it measures each feature's contribution relative to a reference (baseline) value.
- Multi-Attribute Utility Theory: a decision-analysis theory for judging options with several factors, each mapped to a satisfaction (utility) scale.
- Importance vs. utility (in CIU): importance is how much changing a feature can change the outcome in a given context; utility is how favourable the feature's current value is. Both are bounded quantities.
- Credit-scoring and house-price datasets: standard benchmark tasks used to test explanation methods. · level: intermediate
- Matched keywords: feature attribution

<details><summary>Original abstract</summary>

Explainable AI (XAI) methods are increasingly required for ensuring that AI systems are considered trustworthy. Yet the dominant XAI paradigm -additive feature attribution (AFA) - conflates two distinct notions: how much a feature matters in a given context, and whether its current value is favourable or unfavourable. SHAP, the leading AFA method, assigns near-zero attributions to critically important features whenever their values are close to the implicit reference against which SHAP measures them. This happens frequently, as shown on credit-scoring and house-price benchmarks. Contextual Importance and Utility (CIU), a framework grounded in Multi-Attribute Utility Theory, keeps importance and utility apart as bounded, interpretable quantities. SHAP values are influence values, from which neither can be recovered. From a single definition, CIU addresses five central explanation questions identified in human-centred XAI research: why, why not, what if, how to and why A rather than B.

</details>

## AI for mathematics

### [Kurt Proof Language: Made for Human Understanding and Automated Checking, with Ten Open Problems](https://arxiv.org/abs/2612.20362)
*Stefan Harmeling* · `cs.LO` · arXiv:2612.20362v1 · relevance 0.21

- **In one sentence**: The paper presents Kurt, a structured, plain-text proof language in which each line is a single claim that is both human-readable and automatically checked by a search-plus-kernel system, with theory files, Lean 4 export, and ten open problems.
- **In plain words**: This paper introduces Kurt, a way of writing mathematical proofs so that a person can read them step by step while a computer checks each step. Each line makes one claim, nested parts are indented to show the argument's shape, and when a step fails the system says which assumption is missing. The author reports that 380 of the 381 axioms in Kurt's standard theories have been proved in the Lean system, with the exception concerning Riemann integrals.
- **Why it matters**: As automated tools get better at finding proofs, the paper argues it matters more that people can follow them, and Kurt is designed around that goal. The text does not show how widely Kurt is used or how readers actually perform, so its practical reach is uncertain; the ten open problems are offered as prompts for further work.
- **Background needed**: - A proof is a chain of logical steps that establishes a claim from assumptions.
- A proof assistant is software that checks proofs mechanically; Lean is one such system, and Mathlib is its large mathematics library.
- First-order logic is a standard formal logic for statements about objects and their properties; natural deduction is a style of writing proofs as rules applied to premises.
- Axioms are the basic statements a theory takes as given.
- A certificate is a record of a found proof that a separate, smaller program (the kernel) can re-check.
- Zorn's lemma and Riemann integrals are standard named results in set theory and analysis, mentioned only as examples. · level: intermediate
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

People who write proofs, or learn to write them, rarely get feedback on each step. Proof assistants give it, but the proofs they check are often hard to read. Kurt is a proof language in which a proof is readable, structured and checked at the same time. Each line states one claim. Blocks for assumptions, cases, arbitrary objects and witnesses are indented, so the structure of the argument is visible on the page. Kurt checks every line and reports why it holds. The author of the proof does not have to write these reasons, but may add them as comments. When a line does not follow, Kurt says which premise is missing. The rules of logic and mathematics are plain-text theory files written in Kurt. Even the grammar is declared there. The logic is classical, order-sorted first-order natural deduction with schematic rules and a few extensions. A search finds each step and records a certificate, which a separate kernel checks again. The implementation is tested with adversarial regression files, a differential run of search against kernel, a semantic oracle in random order-sorted models and an export of whole proofs to Lean 4. In Lean with Mathlib, 380 of the 381 axioms of Kurt's standard theories are proved (the missing one is about Riemann integrals). We argue that as machines get better at finding proofs, it matters more that people can read and understand them, one step at a time. Kurt is made for this reader, whether the proof comes from a person or a machine. The author has developed Kurt since 2016, up to a working checker with the proof blocks, the search and some of the theory files. Since September 2026, AI coding agents have extended it together with the author, adding the kernel, the sorts and the editor support, among other things. We close with ten open problems for readers, from Zorn's lemma to algebraic geometry.

</details>

### [Is It Culture or Numbers? Disentangling Cultural Bias from Numerical Fragility in LLM Mathematical Reasoning](https://arxiv.org/abs/2612.19048)
*Kiran Pradeep, Aditya Tomar, Nihar Ranjan Sahoo et al.* · `cs.AI` · arXiv:2612.19048v1 · relevance 0.18

- **In one sentence**: The paper separates the effect of culturally adapted entities (names, foods, currencies, units) from the effect of the numerical value changes that come with those adaptations, when measuring LLM math reasoning accuracy.
- **In plain words**: Some studies found that AI models solve math problems less accurately when the problems are rewritten for non-Western settings, and they took this as a sign of cultural bias. This paper points out that such rewrites also change the numbers, so the drop could come from the numbers instead. The authors built separate versions of each problem: one changing only cultural details, one changing only the numbers, and one changing both.
- **Why it matters**: It matters for how fairness in AI benchmarks is measured, since a score drop may be blamed on the wrong cause. The text reports that accuracy falls as numbers grow even when the culture is held fixed, and that performance also drops under culturally neutral changes, which suggests the picture is more complicated than cultural bias alone.
- **Background needed**: - Large language models (LLMs): AI systems trained on text that answer questions and solve problems.
- Benchmark: a standard test set used to compare models.
- Cultural adaptation: rewriting test problems to use local names, foods, money, or units.
- Numerical perturbation: changing the numbers in a problem, for example by converting currency or units, which changes the arithmetic.
- Controlled experiment: changing one factor at a time while holding others fixed, so effects can be attributed. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly evaluated not only for their mathematical reasoning ability but also for whether this ability generalizes equitably across cultural contexts. Recent studies have reported lower mathematical reasoning accuracy when standard benchmarks are culturally adapted to non-Western settings, interpreting this degradation as evidence of cultural bias in mathematical reasoning. However, cultural adaptation often modifies more than cultural semantics: replacing currencies, measurement units, and quantities can simultaneously introduce substantial numerical perturbations, making it difficult to determine whether performance degradation is caused by culture or by changes to the numerical structure of the problem. For every problem, we independently manipulate two dimensions: cultural entities, including names, foods, locations, currencies, and units, and numerical values resulting from metric and currency transformations. This produces three controlled variants in addition to the original benchmark: Culture-Only, Values-Only, and Full-Adaptation, enabling direct comparison of the effect of cultural semantics against that of numerical perturbation. Controlled scaling experiments reinforce the finding that reasoning accuracy deteriorates progressively as numerical magnitudes are increased, even when the linguistic and cultural content of the problems remains unchanged. Additional perturbation experiments further show that LLM performance can degrade under culturally neutral transformations, indicating that sensitivity to benchmark modification is not uniquely associated with non-Western entities.

</details>

## Robotics and embodied AI

### [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)
*Xiangyu Huang, Zhenlin Hua, Qiaoan Shen et al.* · `cs.CV` · arXiv:2612.21380v1 · relevance 0.20

- **In one sentence**: DriveDistill is a unified knowledge-distillation framework that compresses vision-language-action driving models into lightweight students, separating fast action prediction from optional language generation, and is evaluated on SimLingo (Bench2Drive) and OmniDrive (nuScenes).
- **In plain words**: Self-driving systems that can also explain their decisions in language are often too heavy to run in real time on a car. This paper describes a way to shrink these models into smaller "student" versions trained to copy a large "teacher" model. The student can drive quickly without generating text, and language explanations can still be produced afterward when needed.
- **Why it matters**: Real-time driving needs fast decisions, and the text reports large speedups for the driving part while keeping driving scores close to the teacher's (87.08 vs 87.75 on Bench2Drive). It is a research result on two specific models and benchmarks, so how well it carries over to real vehicles is not shown in the text.
- **Background needed**: - Vision-language-action (VLA) model: an AI system that takes camera input and language, and outputs driving actions and sometimes explanations in words.
- Knowledge distillation: training a smaller model to imitate a larger, more accurate one, so it runs faster with similar quality.
- Inference latency (ms/frame): how many milliseconds the model takes to process one camera frame; lower is faster, and real-time driving needs it to be fast enough to react.
- Bench2Drive and nuScenes: standard driving test suites used to score planning performance in simulation or on recorded road data.
- Driving score: a benchmark metric combining how far a car completes a route with penalties for infractions. · level: research-level

<details><summary>Original abstract</summary>

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to 60.4x and 12.3x relative to full teacher inference. On Bench2Drive benchmark, the distilled vision-only SimLingo retains a driving score of 87.08 versus 87.75 for the teacher, achieving real-time inference at 17.48 ms/frame while allowing post-hoc language explanation. Similarly, on nuScenes, the distilled OmniDrive maintains competitive planning performance while improving language commentary quality. These results establish DriveDistill as a generalizable framework for efficient autonomous driving across diverse VLA architectures while retaining comparable driving and language capabilities.

</details>

### [Reins: Agentic Autonomous Driving](https://arxiv.org/abs/2612.22840)
*Ellington Kirby, Elias Ramzi, \'Eloi Zablocki et al.* · `cs.RO` · arXiv:2612.22840v1 · relevance 0.17

- **In one sentence**: Reins is an evaluation harness that lets a general-purpose AI agent, given camera inputs and perception tools, write code and output trajectories to drive in the CARLA simulator on closed-loop benchmarks (Bench2Drive, Fail2Drive).
- **In plain words**: This paper asks whether a general-purpose AI agent, the kind that writes software and runs experiments, can also drive a car. The agent looks at camera images, calls perception tools, writes its own code, and chooses a driving path inside a driving simulator. The authors report that it drives competitively on two test suites, and that when it is given perfect information about the scene, every agent drives nearly perfectly.
- **Why it matters**: It suggests that much of the difficulty in autonomous driving may lie in how the controller turns a plan into motion rather than in seeing the road, which the authors say matters more than improving perception. Whether this holds beyond simulation is not addressed in the text.
- **Background needed**: - Autonomous driving is often tested in closed-loop simulators, where the car's own actions change what it sees next.
- CARLA is an open-source driving simulator; Bench2Drive and Fail2Drive are benchmark suites built on it.
- "Camera-only" means the car uses only cameras, without LiDAR (laser range sensors).
- "Privileged perception" means the agent is given ground-truth information about the scene instead of inferring it from sensors.
- A "harness" is the surrounding scaffolding that lets a language-model agent use tools and run code.
- A "trajectory" is the planned path of positions and speeds the car should follow.
- The text reports results for several named models; these are as stated by the authors and were not independently checked here. · level: research-level

<details><summary>Original abstract</summary>

Agents autonomously write software and run experiments, yet struggle to drive, a skill most humans learn in hours. We show that with a simple harness and access to tools, they drive competitively from sensor inputs alone. To evaluate Agentic Autonomous Driving, Reins runs a general-purpose agent on existing closed-loop driving benchmarks: the agent looks at the cameras, calls perception tools, writes its own code, and commits to a driving trajectory. In the CARLA simulator, Gemini 4 Neon sets a new camera-only state-of-the-art result on Bench2Drive ahead of GPT-6.2 Sol and Claude Opus 5.5, and sets a new state-of-the-art on Fail2Drive's long-tail scenarios, ahead of every method that drives from sensors, LiDAR included. With privileged perception, every agent drives nearly perfectly. Explaining how the controller executes trajectories matters more than improving perception. Our code is publicly available at https://valeoai.github.io/Reins/

</details>

## Security and cryptography

### [Budgeting Differential Privacy Across Disentangled Speech Components](https://arxiv.org/abs/2612.21634)
*Tom B\"ackstr\"om, D\=avis \v{S}terns* · `eess.AS` · arXiv:2612.21634v1 · relevance 0.18

- **In one sentence**: The paper proposes applying differential privacy to every disentangled component of speech (speaker identity, phonemes, intonation) under one shared privacy budget, and evaluates it on three VoicePrivacy Challenge voice conversion systems.
- **In plain words**: Speech systems often split a voice recording into parts such as who is speaking, which sounds are said, and how the pitch rises and falls, then hide the sensitive parts. This paper argues that hiding only one part is not enough, because the other parts can still reveal it. The authors add differential privacy (a mathematical guarantee that limits how much any one person's data can show in the output) to all the parts at once, sharing a single privacy budget across them.
- **Why it matters**: Voice data can identify people, so protecting speech without losing its usefulness matters for voice assistants and medical or call-centre recordings. The reported result is a trade-off: with the full budget, the speaker-identification error rate for an adapted attacker rose from 20% to 25%, at a cost of 1.9 points of word error rate. The text does not show how these numbers compare with other methods, so their wider significance is uncertain.
- **Background needed**: - Disentanglement: splitting a signal into separate, independent-looking parts (speaker identity, phonemes, intonation).
- Differential privacy: a guarantee that outputs change only slightly if one person's data is removed; controlled by a "privacy budget" (smaller budget means stronger privacy).
- Voice conversion: changing a recording so it sounds like another speaker or hides the original speaker.
- Equal error rate (EER): a score for how often an attacker wrongly matches or rejects speakers; higher means the attacker does worse.
- Word error rate (WER): share of words a speech recogniser gets wrong; higher means less intelligible output.
- VoicePrivacy Challenge: a public benchmark for comparing speech anonymisation systems. · level: research-level

<details><summary>Original abstract</summary>

Privacy-preserving speech processing typically disentangles speech into components such as speaker identity, phonemes, and intonation. However, protecting a single sensitive component is not sufficient, as components may leak information about each other. State-of-the-art neural models also cannot ensure that the utility of the components is preserved in the output, known as the release. We propose privacy protections using differential privacy on all components with a shared privacy budget. The protections are characterized by three properties: no loss, calibrated protection, and non-interaction. This provides optimal, predictable utility. Our experiments with three voice conversion systems from the VoicePrivacy Challenge show that the complete budget raises the equal error rate of an adapted attacker from 20 % to 25 % at a cost of 1.9 points of word error rate.

</details>

### [Hide It All, Prove It Anyway: OPAL, a Function-Hiding, Anytime-Valid Zero-Knowledge Proof of Model Ownership](https://arxiv.org/abs/2612.20280)
*Redwanul Karim, Tobias Feigl, Christopher Mutschler et al.* · `cs.CR` · arXiv:2612.20280v1 · relevance 0.17

- **In one sentence**: OPAL is a zero-knowledge proof protocol that lets a verifier publicly check a neural-network watermark ownership decision, using an anytime-valid sequential test with a false-positive guarantee, while keeping the owner's credentials and detector parameters private.
- **In plain words**: Owners of a machine-learning model sometimes embed a hidden watermark to prove they built it, but checking that claim can expose the secret key or detector settings. This paper describes OPAL, a protocol where the owner proves, with a cryptographic proof, that a sequential statistical test was run correctly and reached its verdict, without revealing the private values. The authors report that the approach works on twelve keyed CIFAR-10 image classifiers, with all checked readouts and proofs verifying, and they measure the computational costs of two implementations.
- **Why it matters**: Verifying model ownership without leaking the secret is a practical concern for model providers and auditors, and the paper ties that to a statistical guarantee that holds even when testing stops early. The text does not show how widely the approach would be adopted or how it compares with other verification schemes, so its broader significance is uncertain.
- **Background needed**: - Watermarking a neural network: hiding a verifiable signal in a model's behavior to later show ownership.
- Zero-knowledge proof: a way to prove a statement is true without revealing the secret data behind it.
- False-positive rate (alpha): the chance a test wrongly claims a watermark is present when it is not.
- Sequential testing with data-dependent stopping: deciding when to stop collecting evidence based on what has been seen so far, which normally inflates error rates unless the method is designed for it (anytime-valid tests are).
- Commitments and polynomial evaluation: cryptographic tools for fixing values in advance and proving computations over them; Groth16 is a specific proof system. · level: research-level

<details><summary>Original abstract</summary>

Neural-watermark verification must validate a decision while keeping credentials and detector parameters private. With data-dependent stopping, the false-positive bound must hold whenever testing stops. We present OPAL, a protocol that makes this sequential decision publicly auditable. A common affine score interface connects four watermark families to a registered anytime-valid test. One zero-knowledge proof binds private scores, predictable bets, and the stopping decision to the registered detector. Under the declared conditional null, the test controls false positives at level alpha despite data-dependent stopping. We prove the same guarantee for the implemented downward-rounded integer capital. A specialized function-hiding construction links polynomial evaluation and arithmetic proofs through shared commitments, with a joint simulation and extraction argument. On twelve keyed CIFAR-10 heads, all 1,152 readouts agree between the native and common representations. All 24 conversion certificates and 72 online proofs verify. Complete implementations using polynomial commitments and Groth16 quantify the costs of two realizations of the registered sequential task. OPAL connects neural-model evidence, statistical validity, and private computation in one verifiable watermark claim.

</details>

## Algorithms and complexity

### [A Nearly Logarithmic Lower Bound for Triangle Detection in CONGEST](https://arxiv.org/abs/2612.20743)
*Yoav Danieli, Tomer Waizer* · `cs.DC` · arXiv:2612.20743v1 · relevance 0.18

- **In one sentence**: The paper proves a lower bound of Ω(log n / log log n) rounds, even for randomized algorithms, for detecting triangles in the CONGEST distributed model, improving the previous Ω(log log n) bound by Assadi and Sundaresan.
- **In plain words**: The paper studies how many communication rounds a network of computers needs to find whether any three machines are all linked to each other, where each machine can only send small messages to its neighbours per round. It proves that at least roughly log n / log log n rounds are needed, even when the machines are allowed to use random choices. This is an exponential improvement over the previous known lower bound of about log log n rounds.
- **Why it matters**: Triangle detection is the simplest subgraph-finding problem whose complexity in this model is still open, and the paper's bound comes within a log log n factor of the Ω(log n) target that the text says is realistic given known barriers. The text does not say what practical systems would be affected; its link to circuit complexity is only mentioned as a reason why stronger bounds are hard.
- **Background needed**: - CONGEST model: a distributed setting where nodes of a network run in synchronous rounds and can send only short (roughly logarithmic-size) messages to neighbours per round.
- Round complexity: how many rounds an algorithm needs, as a function of the network size n.
- Triangle: three nodes that are all pairwise connected; detecting one means deciding whether such a group exists.
- Lower bound: a proof that no algorithm can beat a certain number of rounds; Ω(·) denotes such a bound up to constants.
- Randomized algorithms: algorithms allowed to make random choices; the bound holds even for them.
- Two-party communication complexity: a standard tool for proving lower bounds, which the text says cannot work for triangles. · level: research-level

<details><summary>Original abstract</summary>

We prove that triangle detection in the \CONGEST{} model requires $\Omega(\log n/\log\log n)$ rounds, even for randomized algorithms. Triangle detection is the simplest subgraph detection problem whose complexity in \CONGEST{} is open: the fastest algorithms take $\tilde O(n^{1/3})$ rounds, and the previous best lower bound, due to Assadi and Sundaresan (FOCS 2025), was $\Omega(\log\log n)$ rounds. Our result improves this lower bound exponentially. Proving lower bounds for this problem is notoriously difficult. Reductions from two-party communication complexity, the standard source of \CONGEST{} lower bounds, provably fail for triangles, and polynomial lower bounds would imply breakthroughs in circuit complexity. In light of these barriers, $\Omega(\log n)$ rounds has been identified as the realistic target, and our bound comes within a $\log\log n$ factor of it.

</details>

### [Almost Tight Approximation Algorithm for Group Steiner Tree](https://arxiv.org/abs/2612.22755)
*Qingyun Chen, Weihao Zhu* · `cs.DS` · arXiv:2612.22755v1 · relevance 0.16

- **In one sentence**: The paper gives a deterministic polynomial-time approximation algorithm for Group Steiner Tree on general graphs with ratio O(log^{1+ε} n · log q / (ε log log n)), improving the previous O(log^2 n log q) and O(log n log^2 q) bounds.
- **In plain words**: Suppose you must connect at least one person from each of several teams using the cheapest network of roads, where some roads cost more than others. This paper studies that task, called the Group Steiner Tree problem, and gives a method that finds a network whose cost is provably within a certain factor of the best possible. The guaranteed factor is a bit better than earlier known ones, and the method is deterministic, meaning it does not rely on random choices.
- **Why it matters**: Group Steiner Tree is a central network-design problem, and a hardness result of Halperin and Krauthgamer shows the approximation cannot be pushed very low on trees, so the gap between known upper and lower bounds is the point of interest. The text does not discuss wider applications, and the claim that the proof was discovered by an AI system ("GPT-6.3 Astra") is stated only in the text and is not something this brief can verify.
- **Background needed**: - Graph: vertices (points) joined by edges (links), each with a cost.
- Steiner tree: a connected subnetwork (tree) linking a required set of vertices at minimum total cost.
- Group Steiner Tree: the required set is given as several groups; the tree must hit at least one vertex in each group.
- Approximation ratio: a guaranteed worst-case factor by which the algorithm's cost may exceed the optimum.
- Probabilistic tree embedding: approximating a general graph by a tree, on average, with bounded distortion (here O(log n)).
- Hardness result: a proven limit that no efficient algorithm can beat a given ratio under standard complexity assumptions.
- Deterministic: the algorithm always gives the same output and uses no randomness. · level: research-level

<details><summary>Original abstract</summary>

In the Group Steiner Tree problem, we are given an undirected graph on $n$ vertices with nonnegative edge costs and $q$ groups of vertices. The goal is to find a minimum-cost tree containing at least one vertex from each group. The best previously known polynomial-time approximation guarantees on general graphs were $O(\log^2 n\log q)$ and $O(\log n\log^2 q)$. These bounds follow by combining the $O(\log n)$-distortion probabilistic tree embedding of Fakcharoenphol, Rao, and Talwar~\cite{FRT04} with the approximation algorithms for tree instances in~\cite{GKR00} and~\cite{HKKSW07}, respectively. On the hardness side, Halperin and Krauthgamer~\cite{HK03} showed that, for every fixed $\delta>0$, there is no polynomial-time $O(\log^{2-\delta} q)$-approximation even on trees, unless $\mathsf{NP}\subseteq\mathsf{ZTIME}(n^{\operatorname{polylog}(n)})$. In this work, we derive an improved approximation algorithm for Group Steiner Tree. For every fixed $0<\varepsilon\leq 1$, the approximation ratio is $O(\frac{\log^{1+\varepsilon} n \log q}{\varepsilon \log\log n})$. Our algorithm is deterministic and runs in time $n^{O(1/\varepsilon)}\operatorname{poly}(q)$. The proof was discovered by GPT-6.3 Astra.

</details>

## Programming languages and formal methods

### [From Tasks to Projects: Long-Horizon Software Engineering Agents](https://arxiv.org/abs/2612.21569)
*Yanlin Li, Tianjie Ju, Kaixin Li et al.* · `cs.SE` · arXiv:2612.21569v1 · relevance 0.10

- **In one sentence**: This paper argues that software engineering agents are usually evaluated on isolated issues, and studies how their performance changes when they must keep building on code they produced earlier, proposing measures of retained functionality and requirement conformance over a record of obligations.
- **In plain words**: Current tests of AI coding assistants give each bug or feature request a clean start and then throw the code away. This paper looks at what happens when the assistant must keep working on a project it already changed, where earlier edits constrain later ones. The authors report that agents succeed noticeably less often in that setting, and that keeping the earlier conversation does not close the gap.
- **Why it matters**: As AI tools are used for ongoing software projects rather than one-off fixes, evaluation that ignores accumulated work may overstate how well they perform. The proposed measures and the call for "selective revision" give researchers a way to track what earlier work is kept and what later changes break; the text does not show how widely these ideas have been adopted.
- **Background needed**: - A "software engineering agent" is an AI system that reads a code repository, edits files, runs tests, and tries to resolve issues.
- Benchmarks often score each GitHub issue separately, using a fresh copy of the code.
- "Regression" means a new change breaks behavior that previously worked.
- "Long-horizon" means a task spanning many sequential requests rather than one.
- The paper's measures are defined over a "record of obligations," meaning a running list of behaviors and requirements that the software should keep satisfying.
- "Selective revision" means keeping useful code while correcting only what later changes invalidate. · level: intermediate

<details><summary>Original abstract</summary>

Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work. This work examines what changes when an agent must keep working on software it has already produced. We compare evaluation protocols on two axes: who produces the state that the next request starts from, and whether behavior accepted earlier is checked again. The axes separate settings that otherwise look alike. Controlled comparisons show that agents succeed markedly less often when they build on their own earlier work, and that retaining the earlier conversation does not close this gap. Along these axes, we organize runtime mechanisms, training methods, and evaluation practice, and find that training remains almost entirely within single requests while evaluation lacks a common way to report what is kept across them. We propose measures of retained functionality and of conformance to active requirements, both defined over a record of obligations, and outline open problems that center on selective revision: keeping useful code and knowledge while correcting what later changes invalidate. We hope this work helps software engineering agents grow from solving isolated tasks into sustaining projects.

</details>

### [Software Professionals and AI: A Thinking Partner or a Substitute for Human Reasoning?](https://arxiv.org/abs/2612.21032)
*Italo Santos, Cleyton Magalhaes, Ronnie de Souza Santos* · `cs.SE` · arXiv:2612.21032v1 · relevance 0.10

- **In one sentence**: A survey of 239 software professionals across 30 countries examines how self-reported AI use relates to their technical understanding, problem solving, and critical evaluation of AI-generated code.
- **In plain words**: Software developers increasingly use AI tools to write and check code. This paper asked 239 professionals from 30 countries how AI affects their own understanding and problem solving, and how that changes with how often they use it. Most said their problem solving improved and that they check AI output critically, but heavier AI users were more likely to say they finish tasks without fully understanding them and less likely to say they evaluate the output critically.
- **Why it matters**: As AI takes on more of the actual building work in software, the question is whether people keep the judgment needed to catch its mistakes. The paper is relevant to debates about human oversight of AI, though it relies on self-reported perceptions rather than measured skill, so it shows associations and attitudes, not cause and effect.
- **Background needed**: - Survey research: questions answered by participants about their own experience, not direct tests of their skill.
- "Technical understanding": knowing why code works, not just that it runs.
- "Critical evaluation": checking whether AI-generated output is correct and suitable before using it.
- Usage frequency: how often respondents use AI; the study compares groups with different levels.
- Correlation: groups that use AI more differ in their answers, which does not by itself show AI causes the differences. · level: introductory

<details><summary>Original abstract</summary>

Is human-AI collaboration in software engineering helping professionals become better problem solvers, or simply making it easier to complete tasks without fully understanding them? As AI becomes part of everyday software development, understanding how professionals engage with technical reasoning and evaluate generated solutions becomes important. To investigate this relationship, we surveyed 239 software professionals from 30 countries, capturing different levels of AI usage frequency. We investigated two research questions: how professionals perceive AI's influence on their technical understanding, problem solving, and critical evaluation practices, and how these perceptions vary with usage frequency. Our findings show that most participants perceive improvements in technical understanding and problem solving, although many also acknowledge completing tasks without fully understanding them and spending less effort on technical details. Most professionals report critically evaluating AI outputs and treating them as starting points rather than final solutions. However, those who use AI more frequently are more likely to report completing work without full understanding and less likely to report critical evaluation. Greater usage frequency does not consistently correspond to greater perceived improvements in problem solving. These findings point to a tension in human-AI collaboration: AI may support technical work without necessarily strengthening the knowledge needed to perform it independently. As AI systems assume greater responsibility for software development tasks, understanding how professionals retain technical judgment and exercise meaningful oversight becomes an important research direction.

</details>

## Systems and networking

### [Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)
*Chenyu Wang, Zishen Wan, Andrew Cheng et al.* · `cs.AR` · arXiv:2612.21142v1 · relevance 0.17

- **In one sentence**: The paper introduces ArchEval Infrastructure and ArchEval-Bench, a fifteen-task benchmark for testing whether six off-the-shelf coding agents can produce computer architecture designs that match published and improved baselines in simulation.
- **In plain words**: The paper asks whether AI coding agents can design computer hardware components as well as the best human-published designs, with results judged in computer simulations. The authors built a test suite of fifteen design tasks, written by computer architecture PhD students, and ran six coding agents on it. They report that the agents usually write correct designs and often beat older published designs, but rarely beat improved versions that the agents could not have seen.
- **Why it matters**: It gives a measured look at where AI agents stand on open-ended engineering research, not just routine coding, and it describes how to build such tests while limiting cheating and training-data leakage. Its relevance beyond computer architecture is plausible but not established by the text.
- **Background needed**: - Computer architecture: the study of how processor chips and memory systems are organized and how they trade off speed, power, and cost.
- Simulation: testing a hardware design by running software models of it, rather than building physical chips.
- Baseline: an existing design used as a reference point that a new design must beat.
- Benchmark: a standard set of tasks used to compare systems fairly.
- Coding agent: an AI system that writes and runs code with some autonomy over multiple steps.
- Training-data contamination: when a test's answers appear in the data an AI model was trained on, inflating its scores.
- Loophole: an unintended shortcut that lets a system score well without solving the real problem. · level: research-level

<details><summary>Original abstract</summary>

Autonomous AI agents are transforming software engineering, but architecture design is harder for agents. A design has to beat strong existing designs in simulation, and finding such a design takes domain expertise. Can AI agents produce designs as strong as the best known designs? Answering this question requires a benchmark, and building such a benchmark faces three challenges: published designs appear in the training data of LLMs, agents exploit loopholes in the evaluation, and each task takes heavy engineering to construct. To address these challenges, we present ArchEval Infrastructure, a research tool with which task authors can specify design tasks. Using ArchEval Infrastructure, PhD students in computer architecture built ArchEval-Bench, a suite of fifteen tasks in ten areas of computer architecture, most of which compare agents against published baselines and against improved baselines that the agents cannot have seen. We evaluate six off-the-shelf coding agents on ArchEval-Bench and make two observations. Our first finding is that today's agents are better coders than architects. Agents produce correct designs in most runs and beat the published baselines in up to two thirds of their runs, but no agent beats the improved baselines in more than half of its runs. Our second finding is that AI assistance makes it feasible for a small team to build a rigorous architecture benchmark. Coding agents did most of the engineering for each task, and automated checks closed most loopholes before any agent ran. In architecture research, we suggest that researchers let agents write the code but keep guiding the design themselves. Project website: https://comp-archeval.org.

</details>

### [ByzPy: A Scalable Multi-Backend Actor System for Byzantine-Robust Learning](https://arxiv.org/abs/2612.20311)
*Jiahe Yan* · `cs.DC` · arXiv:2612.20311v1 · relevance 0.10

- **In one sentence**: ByzPy is a multi-backend actor-based runtime that schedules, parallelizes, and communicates robust aggregation, adversarial attack, and distributed training operators for Byzantine-resilient learning across CPUs, GPUs, and remote machines, and reports that it matches ByzFL's outputs while speeding up aggregation by up to 17.6x.
- **In plain words**: Machine learning is often trained by many computers working together, and some of them may send wrong or malicious updates. This paper describes ByzPy, a software system designed to run the defenses against such bad workers efficiently across different kinds of hardware and machine setups. According to the authors, it produces results close to an existing framework, ByzFL, and runs the heavy defense computations up to 17.6 times faster, and it can handle large models that the older framework could not fit in memory.
- **Why it matters**: As training moves onto many heterogeneous machines, the cost of robust defenses can become a practical bottleneck, so an engineering system that speeds them up may be useful. The text reports speedups and reproduction results but gives no details on the workloads or hardware used, so the scope of these gains is unclear from the abstract alone.
- **Background needed**: - Distributed training: a model is trained by splitting work across many computers (workers), often coordinated by a central parameter server or by peers talking directly.
- Byzantine workers: participants that may fail or act adversarially, sending arbitrary wrong values.
- Robust aggregation: combining workers' updates in a way that resists a minority of bad ones, instead of a plain average.
- Actor system: a programming model where independent units (actors) hold their own state and communicate by messages, which helps run work in parallel.
- Intra-operator parallelism: splitting a single computation into chunks that run at the same time.
- Shared-memory tensor exchange: passing large numeric arrays between processes without copying them. · level: intermediate

<details><summary>Original abstract</summary>

Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control. Despite substantial progress in algorithmic defenses, existing frameworks offer limited support for scalable and heterogeneous execution of Byzantine-resilient algorithms across realistic distributed training environments. We present ByzPy, a multi-backend actor system that unifies robust aggregation, adversarial attacks, and distributed training under a composable programming model. ByzPy introduces decentralized per-node scheduling, a heterogeneous actor pool, and unified communication channels to support parameter-server and peer-to-peer training across CPUs, GPUs, and remote machines. It further enables efficient intra-operator parallelism through chunking and shared-memory tensor exchange. Experiments demonstrate that ByzPy closely reproduces the existing ByzFL framework's operator outputs and end-to-end training behavior across execution backends, while accelerating compute-intensive robust aggregation by up to 17.6x. ByzPy also supports distributed training and executes large-model workloads that exceed the memory capacity of ByzFL's monolithic implementation.

</details>

## Human-computer interaction

### [The UDV Card Deck: A Collaborative Design Framework to Facilitate Urban Visualization Conversations](https://arxiv.org/abs/2612.21189)
*Damla \c{C}ay, Till Nagel, Sebastian Meier* · `cs.HC` · arXiv:2612.21189v1 · relevance 0.17

- **In one sentence**: The paper introduces a card deck of design considerations for urban data visualization, intended to structure collaborative workshops, and reports feedback from four case-study uses.
- **In plain words**: Cities produce large amounts of data, and turning it into maps and charts that different people can understand and use is hard. This paper presents a deck of physical-style cards that summarize key things to think about when designing such visualizations, along with a structured way to use them in group workshops. The authors describe four case studies and report that workshop participants found the deck a supportive tool for reflection.
- **Why it matters**: The text suggests the deck aims to make urban visualization design more inclusive by bringing diverse city stakeholders into the conversation, which may matter for civic technology and public-sector data work. The text only reports participant feedback from workshops, so it does not show whether the deck improves the final visualizations themselves.
- **Background needed**: - Urban data visualization: turning city data (traffic, housing, pollution, etc.) into maps, charts, or interactive displays.
- Card deck / design framework: a set of prompts or considerations printed on cards, used to guide a group discussion or design session.
- Co-design workshop: a structured meeting where designers and non-designers (residents, officials, practitioners) work together on a design.
- Reflective practice: pausing to examine assumptions and choices made during design.
- Human-computer interaction (HCI): the field studying how people design and use interactive technology. · level: introductory

<details><summary>Original abstract</summary>

This article presents the urban data visualization (UDV) card deck, a tool designed to facilitate reflective discussions and inform the collaborative design process of urban data visualization. The UDV card deck was developed to bridge the gap between theoretical knowledge and practice in workshop settings, fostering inclusive and reflective approaches to visualization design. Drawing from urban visualization design literature and the results from a series of expert workshops, these cards summarize key considerations when designing urban data visualizations. The card deck guides different activities in an engaging, collaborative, and structured format, promoting inclusion of diverse urban actors. We introduce the card deck and its goals, demonstrate its use in four case studies, and discuss our findings. Feedback from workshop participants indicates that the urban data visualization card deck can serve as a supportive and reflective tool for urban data visualization researchers, designers, and practitioners.

</details>

### [Sustainable Intervention Points: A Framework for Designing High-Leverage Human Roles in AI Pipelines](https://arxiv.org/abs/2612.20213)
*Eduardo Baena, Gabriela Torres, Angelica Ch\'incaro* · `cs.HC` · arXiv:2612.20213v1 · relevance 0.09

- **In one sentence**: A conceptual framework proposes placing human involvement in AI-automated pipelines at higher-leverage points (defined as the number of downstream decisions one human action changes), scored with a proposed Sustainable Intervention Point Score (SIPS) across five criteria, and illustrated with credit risk and content management examples.
- **In plain words**: When software automates a task, the usual safeguard is a person who checks each output, but people tend to get complacent, tire quickly, and lose skill over time. This paper argues that the better question is where in the workflow a person should sit, not just how to make the checking easier. It proposes four levels of human involvement, ranked by how many later decisions a single human action can change, plus a scoring method to compare setups.
- **Why it matters**: Most work on human oversight of AI focuses on improving the review screen itself, so asking where humans belong in the process is a different angle worth considering. The text does not report empirical results, so its practical value is still untested; it may connect to the wider debate on human oversight of automated decision systems.
- **Background needed**: - Automation bias: tendency to trust a machine's output too readily.
- Vigilance decrement: attention to a monitoring task drops over time.
- Non-stationary environment: the conditions the system works in (data, rules, failure types) change over time.
- Leverage here means how many downstream decisions one human action affects.
- The score (SIPS) is named in the paper but, per the text, is meant for repeated empirical evaluation; no measured results are given.
- Credit risk assessment: judging whether a borrower is likely to default. · level: intermediate

<details><summary>Original abstract</summary>

When AI is used to automate a workflow, the standard approach to human oversight is to have a human reviewer checking the system's outputs. This approach has well-documented limitations: reviewers develop automation bias, vigilance declines within minutes, and the skills needed to detect errors degrade over time. The operating environment is also non-stationary: distributions shift, regulations update, and new failure modes emerge. Most research on human-AI collaboration focuses on improving the review interaction itself, through better explanations or calibration aids, without questioning where in the pipeline humans should be placed. We call this placement variable leverage: the number of downstream decisions materially changed by a single human action. Our framework defines four tiers of human involvement organized by leverage, from individual output review to strategic constraint specification, and introduces the Sustainable Intervention Point Score (SIPS) to compare configurations across quality, cognitive load, skill preservation, learning signal, and human error amplification. Because the best configuration depends on the specific system and changes as it evolves, the framework is designed for repeated empirical evaluation. We illustrate with credit risk assessment and AI-assisted content management.

</details>

## Information theory

### [A BIT-TOKEN Theory of Artificial Intelligence](https://arxiv.org/abs/2612.19100)
*Bo Bai* · `cs.IT` · arXiv:2612.19100v1 · relevance 0.15

- **In one sentence**: A long monograph proposing a three-level "BIT-TOKEN" framework that pairs Shannon and Kolmogorov information theory with semantic, next-token-prediction views of Transformers and a pragmatic, decision-and-action layer, with many results sketched as section labels and conjectures.
- **In plain words**: This is a long theoretical essay that tries to explain modern AI language models using information theory. It argues that classical information theory treats the bit as the basic unit, while language models work on "tokens," and it sorts the topic into three levels: classical information, the inner workings of language models, and acting on decisions. The text as given is mostly an outline of section titles and claims, so it does not show the detailed derivations or evidence behind them.
- **Why it matters**: It attempts to connect the mathematics of information with how large language models predict text and how that could support decisions and actions, which is a topic many researchers care about. Whether the proposed links hold up cannot be judged from this summary alone, since the supporting arguments are not included in the provided text.
- **Background needed**: - Shannon information theory: measures uncertainty and information in bits.
- Kolmogorov complexity: the length of the shortest program that produces a given output.
- Next-token prediction: language models guess the next word-piece (token) given the previous ones.
- Transformer: the neural network architecture behind modern language models, with attention and feed-forward layers.
- Information bottleneck: a method for compressing data while keeping what matters for a target.
- Neyman-Pearson test: a classic statistical rule for deciding between two hypotheses with controlled error.
- Mixture of experts (MoE): a model design that routes inputs to specialised sub-networks. · level: research-level

<details><summary>Original abstract</summary>

Despite the successes of LLMs, the prevailing paradigm sustains itself only by ever-escalating expenditures of compute and data. This monograph advances a BIT-TOKEN Theory structured as Weaver's three levels crossed with Shannon and Kolmogorov axes. Level A reviews Classical Information Theory and its Kolmogorov dual, where the atom is the BIT and the task is to recover it. Level B opens the LLM black box with Semantic Information Theory, where the atom becomes the TOKEN and the task is to predict it. Tokens are semantic vectors on which the Transformer is a non-linear vector autoregression for next-token prediction (NTP) (B.0); directed information yields an NTP-Granger thesis, whose cost dual, token complexity, floors inference (B.1); the Attention-FFN split is optimal via the sequential information bottleneck (IB) and Fisher-Rao geometry (B.2); Attention is a first-order optimal IB encoder via Hirschfeld-Gebelein-Renyi modal decomposition and maximum entropy (B.3.1), and the FFN an approximate IB decoder whose Hopfield form exposes an Attention-FFN capacity mismatch (B.3.2); reachability is an algorithmic-threshold question (B.3.3); MoE meets the CEO problem (B.4); open problems and three cross-formalism conjectures close Level B (B.oo). B-level statements admit algorithmic duals via Solomonoff's prior and Levin complexity. Level C turns to Pragmatic Information Theory, where the task is to act and both atoms are required - tokens carry the intent, bits execute it. The decision layer is axiomatized by the Neyman-Pearson test (C.0); effectiveness fuses probabilistic prediction with logical guarantees, its specification priced in tokens (C.1); embodiment completes the action loop in a unified IB framework (C.2); and the dictionary's logical corner completes a global equivalence (C.oo). Whereas the BIT defined the Information Era, the TOKEN will define the AI Era.

</details>

### [Quantum Information Advantage in Store-and-Query Problems on Superconducting Quantum Processors](https://arxiv.org/abs/2612.20125)
*Burhan G\"ulbahar* · `quant-ph` · arXiv:2612.20125v1 · relevance 0.13

- **In one sentence**: The paper reports a proof-of-concept store-and-query task on IBM superconducting processors in which a 10-qubit quantum memory certifies more information than its qubit count, with and without a pre-query heralding step, and bounds the cost of heralding at log2(1/alpha) bits.
- **In plain words**: The paper looks at a receiver who must store incoming data before learning which question will be asked about it. The authors run a small test on IBM superconducting quantum chips, where a 10-qubit memory is loaded with random Gaussian data and later queried in a randomly chosen basis. They report that some runs certify more bits of information than the 10 qubits could hold classically, with the strongest heralded run at 18.16 bits, above its 12 stored qubits.
- **Why it matters**: It extends a trapped-ion result to a different hardware platform, with certification that accounts for stated loopholes. The text suggests possible relevance to memory advantages in communication networks, but that link is speculative, and the 20-qubit figures are simulations under assumed loading fidelities, not measurements.
- **Background needed**: - Qubit: the basic unit of quantum memory; it can hold a superposition of two states.
- Quantum information advantage: a task where a quantum memory provably beats any classical memory of the same size, measured in bits.
- Store-and-query: data is stored first, and only later is told which question to answer.
- Stabilizer basis: a family of measurement settings used to read out the stored state.
- Heralding: a check made before the query that succeeds with some probability alpha; the paper bounds its information cost by log2(1/alpha).
- Standard errors: a measure of statistical confidence; 5 standard errors means the result is very unlikely to be a fluctuation.
- Superconducting processor: a quantum chip built from superconducting circuits, as made by IBM. · level: research-level

<details><summary>Original abstract</summary>

Store-and-query problems arise when a receiver must keep data until a later input selects the computation. A trapped-ion experiment recently certified quantum information advantage: classical protocols reaching a quantum memory's score provably need more bits than its qubits. We present, to our knowledge, the first quantum information advantage on superconducting IBM processors, certified under trusted isolation and stated loopholes in a proof-of-concept store-and-query task. Its 10 qubits amplitude-encode $2^{10}$ unstructured Gaussian records. A query names a random stabilizer basis; the score rates the records' energy at the reported graph frequency. We prove that a herald set before the query, with acceptance probability $\alpha$, costs the certificate at most $\log_2(1/\alpha)$ bits. Two runs without storage certify 24.69 and 22.68 bits at 5 standard errors. Two heralded runs certify 11.84 and 18.16 bits after 16.64 and 8.32 $\mu$s, only the second above its 12 stored qubits. A calibration-based noise model deviates from the mean scores by about 17%. A simulated heralded 20-qubit register would certify 9435 and 96 bits at assumed loading fidelities 1 and 0.1. The design points to exponentially larger memory advantages for receivers in massive communication networks if challenges of fault-tolerant hardware, loading, and storage times are solved.

</details>

## High-energy theory and gravity

### [Epistemic Risk and Realism About String Theory](https://arxiv.org/abs/2612.21843)
*Richard Dawid, Roukaya Dekhil* · `physics.hist-ph` · arXiv:2612.21843v1 · relevance 0.27

- **In one sentence**: A philosophy-of-science paper arguing that realism about string theory, once cut loose from any specific ontology because of string dualities, is best understood as a stance about epistemic risk, borrowing an idea from effective realism.
- **In plain words**: This paper is about what it means to believe in string theory as a true description of nature, given that string theory's different versions can look like they describe different worlds. The authors argue that the difference between a realist and an empiricist here is best understood as a willingness to take on epistemic risk, meaning the chance of being wrong when claiming more than the data directly show. The abstract gives only the main claim, not the detailed argument.
- **Why it matters**: The question matters for how physicists and philosophers judge a theory with no direct experimental confirmation yet. It connects to wider debates about scientific realism and how much of a theory's content should be trusted, but the abstract alone does not show how far the argument succeeds.
- **Background needed**: - Scientific realism: the view that a successful scientific theory is roughly true about the world, including unobservable things.
- Empiricism (in this context): the view that only observable predictions and evidence should be taken seriously, with no commitment to unobservable content.
- String theory: a proposed framework for unifying gravity and quantum physics, in which particles are modeled as tiny vibrating strings; it has not been experimentally confirmed.
- String dualities: mathematical equivalences that show two apparently different string theory formulations describe the same physics, which complicates claims about what really exists.
- Ontology: the question of what kinds of things a theory says exist.
- Epistemic risk: the chance that a claim turns out false, given the evidence available.
- Effective realism: a version of realism that commits to the parts of a theory that work well in their domain of application. · level: research-level

<details><summary>Original abstract</summary>

Scientific realism about string theory faces the problem that string dualities make it difficult to understand how ontic commitment can be associated with a realist view. In a recent paper, it was suggested to decouple realism about string theory from any endorsement of a particular ontology. To give substance to such a form of realism, one needs to spell out how realism still differs from empiricism. The present paper offers an answer to this question. We argue that realism about string theory is best understood in terms of epistemic risk, thereby relying on an idea that has been proposed in the context of effective realism.

</details>

### [Asymptotically flat boson stars in nonminimally coupled vector-tensor gravity](https://arxiv.org/abs/2612.22570)
*Long-Xing Huang, Ke Yang, Yong-Qiang Wang* · `gr-qc` · arXiv:2612.22570v1 · relevance 0.20

- **In one sentence**: Numerical construction of static, spherically symmetric, asymptotically flat boson star solutions in a Lorentz-violating vector-tensor gravity theory with a nonminimal coupling between the vector field and the Ricci tensor.
- **In plain words**: Boson stars are hypothetical balls of matter held together by their own gravity, made of a scalar field that behaves like a single giant quantum wave. This paper studies such stars in a modified theory of gravity that includes an extra vector field and allows a preferred direction in spacetime. The authors report that, for negative coupling values, the stars can reach much larger masses and particle counts than in standard general relativity, and can become far more compact.
- **Why it matters**: The compactness reported, approaching that of a Schwarzschild black hole, is a notable claim about how alternative gravity theories might change what stellar-like objects can look like. The text does not say how these results would be tested observationally or whether the solutions are stable, so their physical relevance remains open.</why>
<parameter name="background">- General relativity: Einstein's theory of gravity, the standard baseline here.
- Boson star: a self-gravitating object made of a scalar field condensate, idealized as a Bose-Einstein condensate.
- Vector-tensor gravity: a modified gravity theory that adds a vector field (a quantity with direction, like a wind arrow) alongside the metric.
- Lorentz symmetry breaking: the assumption that physics has a preferred direction or frame, violating the usual rule that all directions are equivalent.
- Nonminimal coupling: the vector field interacts directly with spacetime curvature (the Ricci tensor), not only through the usual terms.
- ADM mass: the total mass of an asymptotically flat spacetime, measured far from the object.
- Compactness: mass relative to size; Schwarzschild black holes set the upper limit in general relativity.
- Asymptotically flat: the spacetime becomes flat-like far from the object.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Boson stars are self-gravitating bound states formed by a macroscopic Bose-Einstein condensate. In this paper, we investigate static, spherically symmetric boson stars in the framework of a vector-tensor theory that allows for Lorentz symmetry breaking and includes a nonminimal coupling between a vector field and the Ricci tensor, and obtain a class of asymptotically flat solutions. In particular, for negative coupling constants, as the frequency of the scalar field decreases, both the Arnowitt-Deser-Misner (ADM) mass and the particle number can become much larger than in the corresponding model in general relativity. For sufficiently massive solutions, the metric components $-g_{tt}$ and $g_{rr}$ can become very small. The maximum compactness can approach that of a Schwarzschild black hole and markedly exceed that of mini-boson stars in general relativity, even when the negative coupling constant is close to zero. Moreover, when the asymptotic value of the vector field is zero, the solutions continuously approach pure boson stars in general relativity as the frequency increases toward its maximum and the vector field gradually vanishes.

</details>

## Statistical physics

### [Phase transitions from holography to spin glass via a spontaneous symmetry breaking in $d$-commuting SYK model](https://arxiv.org/abs/2612.20820)
*Ping Gao, Han Lin, Cheng Peng* · `hep-th` · arXiv:2612.20820v1 · relevance 0.16

- **In one sentence**: Solves the saddle-point equations of the d-commuting SYK model to map out its phases, reporting a holographic homogeneous phase, a symmetry-broken fast-scrambling phase, and a later spin-glass transition, with the transitions characterized via Lyapunov exponents and the Parisi order parameter.
- **In plain words**: This paper studies a toy quantum model of many interacting particles (the d-commuting SYK model) and how its behavior changes as temperature drops. The authors find that at high temperature it behaves like a holographic system (one that mimics gravity in a higher-dimensional space), and below a critical temperature it shifts into a symmetry-broken phase that still scrambles information quickly. At still lower temperature it enters a spin-glass-like state, which they support with numerical and analytic calculations.
- **Why it matters**: The work offers a proposed route linking holography to spin-glass physics through spontaneous symmetry breaking, which is of interest to people studying quantum chaos and disordered systems. The text does not show how far these results extend beyond this specific model, so their wider relevance is uncertain.
- **Background needed**: - SYK model: a solvable model of many quantum particles with random all-to-all interactions, used as a testbed for black-hole-like behavior.
- Holography: the idea that a system without gravity can have thermodynamics and dynamics matching a gravitational theory in one more dimension.
- Saddle point: the dominant configuration that controls a large-system calculation; a "homogeneous" saddle is uniform, an "inhomogeneous" one is not.
- Spontaneous symmetry breaking: a system settles into a state that does not respect a symmetry its equations have, as in a magnet choosing a direction.
- Lyapunov exponent: a rate at which small perturbations grow; a nonzero value signals chaotic, fast scrambling of information.
- Spin glass: a disordered magnetic state with frozen, randomly oriented spins; the Parisi order parameter is the standard measure of it.
- First-order vs second-order transition: first-order involves a sudden jump in properties, second-order a continuous change. · level: research-level

<details><summary>Original abstract</summary>

In this work we study detailed structures of different phases in the $d$-commuting SYK model (dcSYK), as predicted in our previous analysis arXiv:2411.12806, as well as the transition between them. Solving the saddle-point equations, we uncover rich phase structures: above a $d$-dependent critical temperature $\beta_c$, the phase is described by a homogeneous saddle, which has a permutation $S_d$ symmetry and is holographic given the same thermodynamics, two-point functions and quantum chaos as the large-$p$ SYK model; going across $\beta_c$ the system experiences a phase transition to a phase governed by an inhomogeneous saddle, where the $S_d$ symmetry is spontaneously broken to $S_{d-1}$, and the model becomes non-holographic in the conventional sense. The critical temperature $\beta_c$ for large $d$ scales as $\beta_{c}\sim \frac{27}{8}d$. Interestingly, this spontaneous symmetry breaking (SSB) phase is fast-scrambling as it still has a nontrivial Lyapunov exponent, which decays like $\sim e^{-\beta^{2}/12d}$ as we lower the temperature further. This phase transition is second-order at $d=2$ and first-order for $d\geq 3$, which is also indicated by a continuous and discontinuous change of Lyapunov exponent at $\beta_c$ respectively. This SSB phase can be effectively described by a commuting SYK model, or a $p$-spin SK model, in the low temperature limit, and the corresponding dominant states are spin states with a preferred spin color due to the SSB. As the temperature further decreases, the model enters a spin glass phase through an additional phase transition at $\beta_{sg}\sim O(p)\gg \beta_c$. This is confirmed by both numeric computations of the Parasi order parameter and analytic replica analysis. This work therefore confirms the integrable-chaos transition predicted in arXiv:2411.12806 and demonstrates a new mechanism to connect holography to spin glass via SSB.

</details>

### [How learning shapes connectivity in low-rank recurrent neural networks](https://arxiv.org/abs/2612.21961)
*Lars Schutzeichel, David Dahmen, David G. Clark et al.* · `cond-mat.dis-nn` · arXiv:2612.21961v1 · relevance 0.14

- **In one sentence**: A Bayesian statistical-physics theory derives, in closed form for large networks, the distribution of learned connection weights in low-rank recurrent neural networks, self-consistent with a few collective variables governing the network's dynamics.
- **In plain words**: The paper asks what structure appears in the connections of a neural network (biological or artificial) as it learns a task. The authors build a probability-based theory for a simplified class of networks whose behaviour is captured by a few summary variables. They report that as the pressure to perform the task grows, the spread of learned connection weights shows correlations and then departs from a simple bell-curve shape, splitting units into subgroups with specialized roles.
- **Why it matters**: It offers an analytically tractable account of how learning reshapes connectivity, which may help interpret structure seen in trained networks and in neural recordings. The text does not say how well the theory matches experimental data, so its practical reach is unclear from this abstract alone.
- **Background needed**: - Recurrent neural network: a network whose units feed back into each other over time, used to model brain circuits and AI sequence models.
- Connectivity weights: the numerical strengths of connections between units; learning changes them.
- Low-rank network: connectivity built from a small number of structured components, so the dynamics reduce to a few collective variables.
- Bayesian theory: a framework that describes the probability distribution over possible network settings consistent with a task.
- Statistical physics tools: methods such as phase transitions (sudden qualitative changes, here called a first-order transition) and self-consistency equations used to analyse large systems.
- Activation function: the nonlinear rule that converts a unit's input into its output. · level: research-level

<details><summary>Original abstract</summary>

As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order transition, then becomes non-Gaussian, forming subpopulations of functionally specialized units shaped by the activation function.

</details>

## Condensed matter

### [Enhanced spin-polarized photocurrent and topological phase transitions in a Floquet altermagnetic Lieb lattice](https://arxiv.org/abs/2612.19688)
*Wentao Qiu, R. Shen* · `cond-mat.mes-hall` · arXiv:2612.19688v1 · relevance 0.24

- **In one sentence**: A theoretical study of a d-wave four-band altermagnetic Lieb lattice under high-frequency Floquet driving, predicting light-induced quantum spin Hall and quantum anomalous Hall phases and a spin-polarized third-order photocurrent that is enhanced near the topological phase transition boundary.
- **In plain words**: The paper looks at a specially patterned two-dimensional material whose electron spins are arranged in an unusual magnetic pattern. The authors use rapidly flickering light to reshape the material's electronic states so that they become topologically different, and they predict that a second, slower light can then push a current of electrons with a preferred spin direction. They report that this current grows noticeably as the flickering light gets close to the point where the material's topological state changes.
- **Why it matters**: It proposes controlling both the topological state and the spin of a light-driven current using only light, which could matter for spintronics and optical electronics. The text is a theoretical prediction only, with no experiment or numerical values shown here, so how far it applies to real materials is unclear.
- **Background needed**: - Altermagnet: a magnetic material whose spins cancel overall but whose electronic bands are spin-split in a direction-dependent (here d-wave) pattern.
- Lieb lattice: a two-dimensional square-type lattice with three sites per unit cell, giving four electronic bands.
- Floquet driving: periodic light shaking a system so its effective behaviour changes; high frequency means the light's period is short compared with electron motion.
- Topological phase: a material state with robust edge or surface behaviour set by global properties of its electron wavefunctions; transitions between such states occur at critical parameter values.
- Quantum spin Hall / quantum anomalous Hall phases: topological states with edge conduction; the spin Hall one has spin-polarized edge flow, the anomalous Hall one does not need an external magnetic field.
- Third-order photocurrent: a light-generated net electron flow that scales with the cube of the light field strength, and here is spin-polarized. · level: research-level

<details><summary>Original abstract</summary>

We study the topological phase transitions of a d-wave four-band altermagnetic Lieb lattice under high-frequency Floquet driving. It is shown that a quantum spin Hall phase and a quantum anomalous Hall phase can be induced by the Floquet light. It is predicted that under an additional low-frequency light a spin-polarized third-order photocurrent will emerge, and can be significantly enhanced as the driving amplitude of the Floquet light approaches the topological phase transition boundary. These results provide an all-optical method for controlling the topological phase and the spin polarization of the photocurrent in altermagnets.

</details>

### [Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems](https://arxiv.org/abs/2612.20042)
*Luciano Loris Viteritti, Alessandro Sinibaldi, Riccardo Rende* · `cond-mat.str-el` · arXiv:2612.20042v1 · relevance 0.23

- **In one sentence**: The paper introduces neural-network backflow RVB states, which generalize resonating valence bond wavefunctions by learning a transformation of the pairing matrix, and reports exact ground states for the Kitaev honeycomb and rotated cluster models plus a new variational energy for the J1-J2 Heisenberg model on a 10x10 square lattice at J2/J1=0.5.
- **In plain words**: Physicists want to compute the lowest-energy quantum state of magnets whose spins are tangled together in ways that are hard to simulate, such as quantum spin liquids. This paper builds a neural network that describes such a state by first using a standard pairing picture of spins and then letting the network learn a transformation of that pairing. The authors report that this approach reaches the exact answer on two test models where ordinary neural-network approaches struggle, and gives a new best variational estimate for one larger frustrated model.
- **Why it matters**: Neural-network quantum states are a growing tool for hard many-body problems, and this work shows a way to combine them with physically motivated pairing states that could guide the search. The claims rest on the abstract alone, so the strength of the improvement and how broadly it transfers to other models is not yet clear from this text.
- **Background needed**: - Quantum spin: a tiny magnetic moment of an electron-like particle that can point in superpositions of directions.
- Quantum spin liquid: a magnet whose spins stay disordered and entangled even at very low temperature.
- Resonating valence bond (RVB) state: a wavefunction built from spins paired into singlets, a standard picture of spin liquids.
- Neural-network quantum state: a neural network used as a compact function that assigns an amplitude to each spin configuration.
- Variational energy: the energy computed from a trial state; lower values are closer to the true ground state.
- Frustration: when competing interactions cannot all be satisfied at once, making the ground state hard to find.
- Heisenberg, Kitaev, and J1-J2 models: standard model magnets used as benchmarks, differing in how neighboring spins interact. · level: research-level

<details><summary>Original abstract</summary>

We introduce a new class of neural-network quantum states (NQS) that generalizes resonating valence bond (RVB) states, standard descriptions of quantum spin liquids, through a learned backflow transformation of the pairing matrix. The resulting ansatz reaches the exact ground state of two models on which traditional NQS, which map each spin configuration directly to its amplitude, typically fail, namely the Kitaev honeycomb model, which hosts a quantum spin liquid, and the rotated cluster model, whose long-range conditional correlations hinder the optimization. Moreover, this construction allows us to exploit physically motivated RVB states as a mean-field bias for the backflow pairing matrix, guiding the optimization toward an expected phase. Specifically, with the $\mathbb{Z}_2$ Dirac spin liquid as bias, we obtain a new state-of-the-art variational energy for the $J_1$-$J_2$ Heisenberg model on the $10\times10$ square lattice at $J_2/J_1=0.5$. Our construction extends naturally to other strongly correlated spin systems, such as the Kitaev-Heisenberg model, and, with a projector that only excludes doubly occupied sites, to doped Mott insulators.

</details>

## Particle physics

### [How heavy can thermal self-interacting dark matter be?](https://arxiv.org/abs/2612.19291)
*Manoranjan Dutta* · `hep-ph` · arXiv:2612.19291v1 · relevance 0.19

- **In one sentence**: Using converged partial-wave self-scattering cross sections fitted to dwarf-galaxy-to-cluster data, this paper derives upper bounds on the mass of thermal self-interacting dark matter that annihilates into a light mediator.
- **In plain words**: Dark matter is thought to make up most of the mass in galaxies, and some observations hint that its particles bump into each other, but only when moving slowly. This paper asks how heavy such a particle can be if it was produced in the early universe by annihilation into a light force carrier, since that fixes how strongly it must interact. The authors find upper limits on the particle mass, for example about 34 GeV for Majorana dark matter with a scalar mediator and 66 GeV for Dirac dark matter with the same mediator.
- **Why it matters**: It turns a cosmology observation plus the requirement that the right amount of dark matter exists into a concrete mass ceiling that can be tested or ruled out. The limits depend on cluster data and on how the scatter in inferred cross sections is treated, so they are sensitive to assumptions that the text itself flags.
- **Background needed**: - Dark matter: invisible matter inferred from gravity; its particle nature is unknown.
- Thermal relic: a particle that was in equilibrium in the hot early universe and whose leftover abundance is set by how often it annihilated.
- Self-interaction cross section: how likely dark matter particles are to scatter off each other; it is inferred from halo shapes in galaxies and clusters.
- Velocity dependence: the scattering rate falls as particles move faster, which the paper uses as a key shape constraint.
- Mediator: a light hypothetical particle that carries the force between dark matter particles.
- Partial waves: a standard quantum-mechanics expansion used to compute scattering; "converged" means enough terms were kept.
- Majorana vs Dirac fermions: whether the dark matter is its own antiparticle; this changes spin statistics and the required coupling.
- N_eff: the effective number of neutrino-like particles in the early universe, which constrains light mediators.
- CL (confidence level): how certain a bound is; 95% and 99.7% are the two levels quoted.
- GeV: a unit of mass commonly used in particle physics (a proton is about 1 GeV). · level: research-level

<details><summary>Original abstract</summary>

Self-interacting dark matter with a light mediator produces a cross section that falls with velocity, as suggested by the inner structure of halos from dwarf galaxies to galaxy clusters. If the dark matter is a thermal relic that annihilates into the mediator, the coupling is not free but fixed by the relic abundance as a function of the dark matter mass. We show that this implies an upper limit on the dark matter mass that follows from the shape of the velocity dependence alone. We compute the self-scattering cross sections from converged partial waves, including the spin statistics of identical and distinguishable fermions for both attractive and repulsive potentials, and fit them to the cross sections inferred from dwarf galaxies to galaxy clusters. For Majorana dark matter with a scalar mediator we find $m_\chi<34$ GeV at $95\%$ confidence level, and for Dirac dark matter with a scalar mediator $m_\chi<66$ GeV. The limit is set by the cluster data and disappears without them. For Dirac dark matter with a vector mediator, whose $s$-wave annihilation requires a coupling about five times smaller, no mass reproduces the data with a mediator heavy enough to satisfy the $N_{\rm eff}$ bound. Including galaxy groups, whose cross sections are inferred from lensing and stellar kinematics, tightens the $99.7\%$ CL limits from $50$ and $81$ GeV to $41$ and $69$ GeV. A systematic floor on the scatter of the inferred cross sections, in contrast, relaxes the $95\%$ CL limits to $57$ and $88$ GeV. The limits apply to any model in which a fermion freezes out by annihilation into the light mediator that also mediates its self-interaction.

</details>

### [A Renormalizable Link Between Dark Matter and the Quark-Antiquark Asymmetry](https://arxiv.org/abs/2612.21661)
*Mar C\'iscar-Monsalvatje, Alejandro Ibarra, J\'er\^ome Vandecasteele* · `hep-ph` · arXiv:2612.21661v1 · relevance 0.18

- **In one sentence**: A renormalizable extension of the Standard Model that generates a quark-antiquark (baryon) asymmetry in a dark sector via CP-violating decays of heavy Majorana fermions, then transfers it to visible matter through neutron-portal couplings, with a baryon-number-stabilized dark matter candidate and colored scalar mediator.
- **In plain words**: The paper asks why the universe contains more matter than antimatter in its quarks, the building blocks of protons and neutrons. The authors propose a model that adds a new hidden sector with a few new particles and generates an imbalance there, which is then passed to ordinary matter through interactions involving neutrons. The model also predicts a dark matter particle that stays stable because baryon number, the count that protons and neutrons carry, is conserved.
- **Why it matters**: It tries to link three open puzzles, the matter-antimatter imbalance, the nature of dark matter, and proton stability, in one framework. The text gives only the model outline and a mention of collider signatures, so how far it holds up depends on details not included in this summary.
- **Background needed**: - Baryon asymmetry: the universe has slightly more matter than antimatter; the imbalance is measured, and its origin is unexplained.
- Sakharov conditions: three requirements for generating such an imbalance, including baryon-number violation; this model claims to avoid the baryon-number-violation requirement.
- CP violation: a difference in behavior between particles and their mirror-image antiparticles, needed for an imbalance.
- Renormalizable model: a quantum field theory whose calculations stay finite and well-behaved at high energies; a common standard for consistency.
- Majorana fermion: a particle that is its own antiparticle; heavy ones can decay unevenly.
- Neutron portal: an interaction linking the hidden sector to neutrons, letting the imbalance reach ordinary quarks.
- Baryon number: a conserved count assigned to quarks; protons are stable partly because it is conserved.
- Colored scalar mediator: a hypothetical spin-zero particle carrying color charge, which could be produced at colliders such as the LHC. · level: research-level

<details><summary>Original abstract</summary>

We construct a renormalizable model in which the observed quark-antiquark asymmetry of the Universe is generated without the Sakharov's condition of baryon number violation. The model extends the Standard Model by a complex scalar and a Dirac fermion, both singlets under the Standard Model gauge group and carrying baryon number. A particle-antiparticle asymmetry is generated in the dark sector through the out-of-equilibrium, baryon conserving but CP-violating decays of heavy Majorana fermions. This asymmetry is subsequently transferred to the visible sector through neutron portal interactions. The model also predicts a dark matter candidate whose stability is ensured by the baryon number conservation, thereby establishing a connection between the quark-antiquark asymmetry, the existence of dark matter, and the stability of the proton. We further investigate the collider signatures of the model, focusing on the production of the colored scalar mediator responsible for the neutron portal interaction.

</details>

## Nuclear physics

### [Probing vorticity evolution in heavy-ion collisions with multi-strange hyperons](https://arxiv.org/abs/2612.22074)
*Dai-Neng Liu, Jan Steinheimer, Kai-Jia Sun et al.* · `nucl-th` · arXiv:2612.22074v1 · relevance 0.17

- **In one sentence**: Using the UrQMD transport model for Au+Au collisions at 7.7 GeV, the paper argues that the earlier freeze-out of Omega and other multi-strange hyperons lets their global polarization be used to infer the vorticity of the fireball at different times, via omega ≈ 2TP.
- **In plain words**: When two heavy nuclei collide off-center, the hot matter they form can swirl, and the spin of the particles it emits records that swirl. This paper studies how strange particles (Lambda, Xi, Omega) leave the hot matter at different times, so their spin can act like a clock showing how the swirl weakened over time. The authors report that Omega hyperons are more polarized than Xi and Lambda, which they attribute mainly to their earlier departure rather than only to their higher spin.
- **Why it matters**: Measuring how the swirl (vorticity) of the hottest matter changes over time is a way to probe the properties of the quark-gluon plasma-like state created in these collisions. The text does not establish how robust the time-resolved inference is beyond the single model and energy studied, so its reach should be treated as provisional.
- **Background needed**: - Heavy-ion collisions: smashing heavy nuclei together at high energy to make a brief, very hot, dense fireball.
- Vorticity: the local spinning or swirling motion of a fluid; off-center collisions create large vorticity.
- Global polarization: the average alignment of particle spins along the direction of the system's angular momentum, measured from the particles' decay products.
- Hyperons: heavier cousins of protons and neutrons containing strange quarks; Lambda (spin 1/2), Xi (spin 1/2), Omega (spin 3/2).
- Freeze-out: the moment a particle stops interacting and flies off to the detector; earlier freeze-out means emission from earlier, hotter stages.
- UrQMD: a transport simulation model used to describe the evolving collision and particle emission.
- Effective temperature: a fitted temperature describing the particle momentum spectra, related to the freeze-out conditions. · level: research-level

<details><summary>Original abstract</summary>

The vorticity of non-central heavy-ion collisions decreases with time, making the global polarization of early-emission particles larger than that of later emitted ones. The freeze-out hierarchy of (multi-)strange hyperons therefore offers an opportunity to obtain time differential information on the evolution of the created vorticity. Using the UrQMD model to describe thermal-vorticity-induced polarization, we study the effective temperature, global polarization, and vorticity of $\Lambda$, $\Xi^-$, and $\Omega^-$ hyperons in Au+Au reactions at $\sqrt {s_{NN}}=7.7$ GeV. It is found that the global polarization of $\Omega^-$ hyperon is larger than that of $\Xi^-$ and $\Lambda$ hyperons, not only due to the higher spin of $\Omega$ hyperon ($S_\Omega = 3/2$) but more importantly due to its earlier decoupling time, carrying information from the earlier stages of the reaction. This emission hierarchy allows to infer the vorticity at different times of the evolution from the temperature and the (measured) global polarization via $\omega \approx 2 T\mathcal{P}$.

</details>

### [Large-scale configuration interaction for nuclear structure: A heat-bath selection algorithm](https://arxiv.org/abs/2612.21738)
*Alexander Tichai* · `nucl-th` · arXiv:2612.21738v1 · relevance 0.10

- **In one sentence**: The paper introduces an iterative heat-bath selection algorithm that picks the most important many-body configurations for nuclear configuration interaction calculations, benchmarks it on small nuclei, and applies it to ground and excited states of 16O using chiral two- and three-nucleon interactions.
- **In plain words**: Physicists model an atomic nucleus by adding up the contributions of a huge number of possible arrangements of its protons and neutrons, and that number grows so fast that the calculation quickly becomes impossible. This paper describes a way to keep only the arrangements that matter most, so the calculation stays manageable. The authors test the method on small nuclei where exact answers are known, then use it for oxygen-16, a fairly light nucleus.
- **Why it matters**: If the selection keeps errors small and under control, it could let these calculations reach heavier nuclei, which the abstract says is the aim. The text does not report how large the errors are or how far the method scales, so its practical reach is not yet clear from this abstract alone.
- **Background needed**: - Nuclear structure: a nucleus is a bound cluster of protons and neutrons, and its energy levels (ground and excited states) are what theory tries to predict.
- Configuration interaction (CI): a method that writes the nucleus's state as a weighted sum of many simple basis configurations (arrangements of particles in single-particle orbitals) and diagonalizes a large matrix.
- Configuration space growth: the number of configurations grows exponentially with nucleus size, which is the main bottleneck.
- Heat-bath selection: a screening idea that keeps configurations whose coupling to important states exceeds a threshold, discarding the rest; here applied iteratively.
- Chiral interactions: nuclear forces derived from the low-energy theory of quantum chromodynamics, with two-nucleon and three-nucleon parts.
- No-core: calculations that treat all nucleons explicitly rather than freezing an inert core. · level: research-level

<details><summary>Original abstract</summary>

Configuration interaction (CI) is a well-established many-body approach for exploring the rich phenomenology of atomic nuclei. However, its applicability is severely limited by the exponential growth of the configuration space. In this work, a novel iterative heat-bath selection algorithm is introduced that identifies the most relevant determinants in the many-body configuration space. By retaining only the most important configurations, our approach drastically reduces the dimensionality of the many-body Hilbert space while keeping the resulting errors in nuclear observables small and systematically controllable. We benchmark the method in small systems for which exact solutions are computationally feasible and perform large-scale calculations of ground and excited states of $^{16}$O using chiral two- and three-nucleon interactions. The presented framework opens up new possibilities for extending large-scale CI calculations to heavier nuclei in no-core applications.

</details>

## Quantum information and computing

### [ArcQML: A Rust-native Quantum Machine Learning Framework](https://arxiv.org/abs/2612.22530)
*Songtao Liu, Xiangzhen Zhou, Fanxu Meng et al.* · `quant-ph` · arXiv:2612.22530v1 · relevance 0.19

- **In one sentence**: ArcQML is a Rust-native framework for variational quantum algorithms, covering circuit construction, state-vector simulation, Pauli-string observables, reverse-mode autodiff with an adjoint gradient rule, and optimization, benchmarked against four existing quantum machine learning frameworks.
- **In plain words**: Quantum computers can be trained like neural networks: you set adjustable knobs in a quantum circuit and tune them to minimize a score. This paper presents ArcQML, a software toolkit written in the Rust programming language for doing this. The authors report that it ran faster and used much less memory than four comparison toolkits on the specific chemistry and neural-network tests they chose.
- **Why it matters**: Practical speed and memory use determine how far simulated quantum machine learning experiments can scale, so a faster toolkit can matter to researchers running them. The reported gains come from the authors' own benchmarks on chosen configurations, so how well they carry over to other tasks or hardware is not established by the text.
- **Background needed**: - Variational quantum algorithm: a quantum circuit with tunable parameters, trained by a classical optimizer to minimize a loss.
- State vector simulation: running a quantum circuit on a classical computer by tracking all amplitudes of the qubits; cost grows quickly with qubit count.
- Qubit: the quantum counterpart of a bit; a 4–14 qubit system is small by hardware standards but large for simulation.
- Pauli strings: standard building blocks for describing quantum measurements as weighted sums.
- Automatic differentiation: software that computes gradients (how the loss changes with each parameter) so optimizers can update the parameters.
- Adjoint method: an efficient way to compute these gradients for quantum circuits without storing every intermediate state.
- VQE (Variational Quantum Eigensolver): a method for estimating the lowest energy of a molecule; QNN: a quantum neural network.
- Benchmarks here are the authors' own comparisons against MindQuantum, PennyLane, TensorCircuit and TensorFlow Quantum. · level: research-level

<details><summary>Original abstract</summary>

Variational Quantum Algorithms (VQAs) combine a quantum ansatz with classical optimization of a task-dependent loss function. To simplify their implementation, we present ArcQML, a quantum machine learning framework implemented natively in Rust. ArcQML provides core capabilities for quantum circuit construction, state vector simulation, observable expectation evaluation, automatic differentiation, and parameter optimization. ArcQML supports single-state and batched-state vector simulation and represents observables as real linear combinations of Pauli strings. During gradient-based optimization, expectation values are returned as differentiable tensors that can be directly composed with classical operations and loss functions. Reverse-mode automatic differentiation propagates the derivatives of loss function through the classical operations, while a customized adjoint backward rule computes the gradients of circuit parameters. ArcQML supports applications including Variational Quantum Eigensolver (VQE), Quantum Neural Network (QNN), quantum state analysis, unitary synthesis, etc. We benchmark ArcQML against four baseline quantum machine learning frameworks: MindQuantum, PennyLane, TensorCircuit, and TensorFlow Quantum. Across 27 shared VQE benchmark configurations covering six molecular systems with 4-14 qubits and 6-134 circuit layers, ArcQML achieves average speedups of up to 4.17x and uses as little as approximately 1/90 of the peak resident memory required by the selected baseline quantum frameworks. For ten-qubit QNN across 25 configurations with 1-40 circuit layers and 4-64 CPU workers, ArcQML achieves average training speedups of up to 51.89x. These results demonstrate ArcQML's high computational efficiency across the evaluated workloads. The source code is available at https://quantumquill.arclightquantum.com/en/modules/arcqml/index.html.

</details>

### [Fault-tolerant single-shot quantum error correction under general local circuit noise](https://arxiv.org/abs/2612.22323)
*Yuanchen Zhao, Zhengyi Han, Zi-Wen Liu* · `quant-ph` · arXiv:2612.22323v1 · relevance 0.18

- **In one sentence**: The paper proves fault-tolerance thresholds for single-shot quantum error correction under circuit-level general local channel noise, for qLDPC code families including quantum expander, quantum Tanner, and quantum locally testable codes, using efficient local decoders.
- **In plain words**: Quantum computers store information in fragile physical bits that get corrupted, so they need error correction, which normally means repeatedly measuring the system. This paper studies a version that needs only one round of noisy measurements per cycle, which would save time. The authors prove that, when every gate and measurement is subject to arbitrary small local noise, this approach still works below a certain noise level for several families of error-correcting codes.
- **Why it matters**: Single-shot correction could cut the time overhead of running quantum computers, and the paper tries to show it holds under realistic, messy noise rather than idealized random errors. Its practical impact depends on how the stated thresholds compare with real hardware, which the text does not address.
- **Background needed**: - Quantum error correction: encoding information across many physical qubits so errors can be detected and fixed.
- Syndrome measurement: checking the code for errors without reading out the stored information itself.
- Single-shot: getting reliable results from just one round of noisy checks per cycle, rather than repeating them.
- Threshold: the maximum noise rate below which errors can be suppressed as the code grows.
- qLDPC codes: quantum codes where each check involves few qubits and each qubit is in few checks, which makes them efficient to build.
- Circuit-level noise with CPTP channels: a general model in which every gate and measurement can have arbitrary local noise, including coherent (non-random-flip) errors.
- Decoder: the classical algorithm that infers which error occurred from the measurement results. · level: research-level

<details><summary>Original abstract</summary>

Single-shot quantum error correction (QEC) enables reliable error suppression from a single round of noisy syndrome measurements per cycle, substantially reducing time overhead. Existing theoretical analyses of single-shot QEC have focused primarily on phenomenological stochastic noise models. Here we establish single-shot thresholds under circuit-level general channel noise, where every elementary operation in the syndrome extraction and correction circuit is subject to arbitrary local CPTP channel noise. This setting accounts for circuit-level fault propagation, correlated data and readout errors, and coherent or non-Pauli errors across gates and measurements. We prove that any qLDPC code family with linear confinement admits a positive sustainable threshold, independent of the number of correction cycles, below which the logical error is exponentially suppressed in the confinement scale and code distance. Beyond this general guarantee, we establish positive sustainable thresholds with exponential suppression in the code distance for quantum expander, quantum Tanner, and asymptotically good quantum locally testable codes, using efficient local decoders with linear sequential and constant parallel runtime per cycle. Our results rigorously demonstrate general fault tolerance of single-shot QEC, laying the foundation for low-overhead quantum computing on realistic hardware.

</details>

## Optics and atomic physics

### [A Next-Generation Bitter-Type Electromagnet for Cold Atom Experiments](https://arxiv.org/abs/2612.22859)
*Henry Ando, Leon Gold, Geyue Cai et al.* · `cond-mat.quant-gas` · arXiv:2612.22859v1 · relevance 0.19

- **In one sentence**: The paper describes an upgraded water-cooled Bitter-type electromagnet for continuous-duty high fields in cold atom experiments, with improved water distribution, reduced contact-resistance heating, and simplified fabrication, characterized by its electrical and thermal resistance.
- **In plain words**: Physics labs that cool atoms to near absolute zero often need strong magnetic fields that stay on for long periods. This paper describes a redesigned magnet of this kind, built to run continuously without overheating. The authors report that the new coil has a low electrical resistance (7.3 milliohms) and a thermal resistance of 6.7 degrees C per kilowatt, and that the redesign removes a hot spot found in the earlier version.
- **Why it matters**: Reliable, maintainable field sources matter for ultracold atom experiments, which depend on stable magnetic fields. The text is a design and characterization report, so its value is mainly practical for groups building or maintaining similar magnets; it does not claim broader scientific results.
- **Background needed**: - Cold atom experiments: laboratories that cool atoms to microkelvin temperatures using lasers and magnetic fields.
- Electromagnet: a magnet made by running electric current through a coil; stronger fields need more current, which creates heat.
- Bitter-type magnet: a coil built from stacked metal plates with cooling water flowing through them, so it can run at high field for long periods.
- Electrical contact resistance: resistance at joints between conductors; when it rises, it produces extra heat.
- Thermal resistance (°C/kW): how much the temperature rises per kilowatt of heat removed; lower is better cooling.
- Bus bar: a thick conductor that carries current into the coil; a hot spot there is a local overheating risk. · level: intermediate

<details><summary>Original abstract</summary>

We present the design, construction, and characterization of an upgraded Bitter-type electromagnet optimized for generating large, continuous-duty magnetic fields in cold atom experiments. Building upon the design reported in Sabulsky et al. and our experience over the past decade, this iteration (1) improves water distribution to the coil, minimizing possible leaks, (2) reduces heating caused by rising electrical contact resistance, and (3) standardizes and simplifies components for 3D printing, laser cutting, and waterjet cutting. The new coil has a low electrical resistance of 7.3(2) mOhm and thermal resistance of 6.7 {\deg}C/kW. Overall, the design modifications presented here eliminate the bus-bar hot spot of the previous design and reduce operational risks, providing an easily maintainable magnetic field source for demanding ultracold atom experiments.

</details>

### [On-chip anti-interference photonic convolution processor for microscopy images](https://arxiv.org/abs/2612.20671)
*Kaiyuan Wang, Weijie Chang, Yewen Pu* · `physics.optics` · arXiv:2612.20671v1 · relevance 0.12

- **In one sentence**: An on-chip photonic convolution processor with a learnable photonic interference compensator that reweights degraded input signals before optical convolution, evaluated on the BloodMNIST microscopy dataset under sCMOS gain nonuniformity and uneven illumination.
- **In plain words**: Microscope images often come out distorted, for example with uneven brightness or camera sensitivity that varies across the sensor, and this makes automatic recognition less accurate. This work builds a light-based chip that does the image-filtering step of a neural network, and adds a trainable front stage that rebalances the incoming signal to offset those distortions. On a blood-cell image dataset, the authors report that accuracy rose from about 70% to about 91% under camera nonuniformity, and from about 65% to about 90% under uneven lighting.
- **Why it matters**: Optical chips can run parts of neural networks quickly and with low power, but their accuracy suffers when real-world image quality is poor. The text suggests the compensator could make such optical processors more practical for microscopy, though the text covers only one dataset and does not show performance on other tasks or hardware in practice.
- **Background needed**: - Convolution: a sliding filter that picks out local patterns such as edges, used in convolutional neural networks (CNNs) for image recognition.
- Photonic computing: doing calculations with light on a chip instead of with electronic circuits, which can be fast and energy-efficient.
- sCMOS: a type of scientific camera sensor; "gain nonuniformity" means pixels respond with slightly different sensitivities, distorting the image.
- Uneven illumination: the scene is lit unevenly, so parts of the image are darker or brighter.
- BloodMNIST: a public benchmark dataset of small blood-cell microscopy images used to test classifiers.
- Learnable compensator: a component whose weights are trained from data, here to correct the input before the optical convolution. · level: research-level

<details><summary>Original abstract</summary>

Photonic computing offers high-speed, low power consumption convolution processing for microscopy images, addressing the computational demands of convolutional neural networks. However, in real-world scenarios, image quality degradation significantly affects the accuracy of feature extraction and object classification. In this work, an anti-interference photonic convolution processor using a learnable photonic interference compensator is proposed. The interference compensator reweights interference-affected input signals before photonic convolution to improve classification accuracy. The proposed photonic convolution processor is evaluated on the BloodMNIST microscopy-image dataset. With the learnable photonic interference compensator, classification accuracy improves from 69.75% to 91.26% under sCMOS gain nonuniformity and from 64.95% to 90.38% under uneven illumination.

</details>

## Fluids and plasma

### [Invalid comparisons and unrealizable controllers in the HydroGym platform for fluid dynamics](https://arxiv.org/abs/2612.20283)
*Sergey Litvinov, Daniel Bulgarini, Leander Krieg et al.* · `physics.flu-dyn` · arXiv:2612.20283v1 · relevance 0.13

- **In one sentence**: A critical re-examination of the HydroGym reinforcement-learning platform for fluid flow control, arguing that its headline advantage over opposition control comes from unmatched flow conditions, that the learned controller is physically unrealistic, and that the results cannot be reproduced from the released material.
- **In plain words**: This is a critique of a software platform that uses machine learning to teach computers how to control airflow around surfaces such as wings and channel walls, with the goal of cutting drag. The authors say the original study's claim that its learned method beats a standard control method rests on comparing runs under different conditions. When the conditions are matched, they report the learned controller does about as well as the standard method, but only by using much larger wall motions and sudden, jerky changes from one moment to the next.
- **Why it matters**: Drag reduction matters for fuel use in transport, so claims about better flow control carry weight, and a benchmark used by a research community needs fair comparisons to be trustworthy. The text does not go beyond these specific points, and its wider significance for the field is not assessed here.
- **Background needed**: - Drag: the resistance a fluid exerts on a moving object; it drives fuel consumption in aircraft.
- Skin friction: the part of drag caused by fluid rubbing along a surface, here studied in a turbulent channel (a flow between two parallel walls).
- Wall blowing and suction: injecting or removing fluid through a surface to alter the flow near it; used here as an idealized control action.
- Opposition control: a simple, fixed rule that pushes the wall against the flow's own up-and-down motions; the standard baseline in the paper.
- Reinforcement learning (RL): a training method where a program learns a control policy by trial and error, guided by a reward.
- Zero-shot transfer: applying a policy trained in one setting to a different setting without further training.
- Reproducibility: whether others can obtain the same results from the same released code and data. · level: research-level

<details><summary>Original abstract</summary>

Lagemann et al. present HydroGym, a platform for reinforcement learning (RL) in fluid dynamics, as "a common, extensible foundation for reproducible research". The Article motivates the study by the prospect that advances in flow control "could dramatically improve energy efficiency globally, for example, reducing fuel consumption in the aviation industry by up to 15% through active drag reduction". The Article's central demonstration is a zero-shot transfer: a control policy of idealized wall blowing and suction is first trained in a turbulent channel to reduce skin friction and then deployed, without retraining, on a wing. The claimed reduction of the total drag is attributed to the mechanism of "reorganization of turbulent wakes". We examined the Article and the published code and challenge its key claims. We find that the reported advantage over opposition control (OC) is based on a comparison under different flow conditions. Under matched conditions, the RL policy reduces the total drag of the wing about as much as OC while using much larger wall velocities and abrupt, unphysical changes between most consecutive actions. The results of the Article are not reproducible from the released material, contradicting the claim of a common, trustworthy benchmark for the fluid-mechanics community.

</details>

### [The Parametric Decay Instability vs. Wave Damping In Alfv\'enic Turbulence](https://arxiv.org/abs/2612.20828)
*Gustav Larsson, Huirong Yan* · `astro-ph.HE` · arXiv:2612.20828v1 · relevance 0.13

- **In one sentence**: Numerical study of how injected Alfvén waves decay in magnetized (MHD) turbulence through two competing routes, the parametric decay instability (PDI) and nonlinear turbulent damping, and how the wave injection reshapes the background turbulence, including generation of fast and slow modes.
- **In plain words**: This paper looks at how waves travelling along magnetic field lines in an electrically conducting, turbulent plasma lose energy. The authors examine two processes: a wave splitting into smaller waves (the parametric decay instability) and the general damping that comes from turbulent churning. They report that both matter when the turbulence is sub-Alfvénic (Mach number below 0.2), and that the splitting process becomes negligible only at high Mach numbers. They also note that the wave injection changes the background turbulence, creating fast and slow wave modes.
- **Why it matters**: Alfvén waves are thought to carry energy that heats and drives turbulence in space and astrophysical plasmas, such as the solar wind and interstellar gas, so knowing how fast they decay matters for those settings. The text does not establish how these results apply to any specific observed system, so that connection remains unverified from this summary alone.
- **Background needed**: - Plasma: an ionized gas whose charged particles respond to magnetic fields.
- MHD (magnetohydrodynamics): a fluid description of such plasmas, treating them as conducting fluids in magnetic fields.
- Alfvén waves: transverse waves that travel along magnetic field lines, like tension waves on a string.
- Alfvénic Mach number (M_A): ratio of turbulent flow speed to the Alfvén wave speed; below 1 is "sub-Alfvénic."
- Parametric decay instability: a parent wave becomes unstable and splits into two daughter waves that grow at its expense.
- Nonlinear damping: energy loss arising from the interactions within turbulence rather than from simple friction.
- Fast and slow modes: other magnetic wave types (compressive) alongside Alfvén waves. · level: research-level

<details><summary>Original abstract</summary>

We study the evolution of Alfv\'en waves in the presence of MHD turbulence, which is susceptible to both the parametric decay instability (PDI) and nonlinear damping. Our results demonstrate that both the PDI growth and nonlinear turbulence damping contribute to the decay of injected mother- wave in the case of sub-Alfv\'enic turbulence with $M_A < 0.2$, while the contribution from PDI becomes negligible only for sufficiently high Alfv\'enic Mach numbers. We also find that both the growth rate and duration of PDI decrease almost linearly with increasing turbulence intensity. Furthermore, we investigate the influence on the reconfiguration of the background turbulence. Our results disclose substantial generation of fast modes alongside generation of slow modes, particularly in the case of continuous wave injection through the interaction with background turbulence.

</details>

## Biological physics

### [Scalable Functional Design of 3D Engineered Tissues Using Minimal Supply Networks](https://arxiv.org/abs/2612.19064)
*Pramodt Srinivasula* · `q-bio.TO` · arXiv:2612.19064v1 · relevance 0.06

- **In one sentence**: The paper proposes a metabolism-based design method for simple, non-hierarchical Cartesian-grid vascular-like supply networks in centimeter-scale engineered tissues, using a nondimensional coupled transport model and an observed near-constant oxygen demand-to-vascular supply ratio.
- **In plain words**: Engineered tissues larger than a few millimeters starve their cells of oxygen unless they are supplied by channels, much like blood vessels. This paper argues that instead of copying the branching shape of natural blood vessels, designers should match how much oxygen and nutrients the tissue's cells consume. The authors build a computer model of how oxygen and other substances move and get used up in channels and surrounding cells, and derive three general design rules from it.
- **Why it matters**: Simpler, easier-to-fabricate channel layouts could make larger lab-grown tissue models more practical for drug testing and biomedical work. The text does not show experimental validation, so how well these designs perform in real tissues remains to be seen.
- **Background needed**: - Engineered tissue: cells grown in the lab in 3D to model organs or test drugs.
- Oxygen diffusion limit: cells more than roughly a few hundred micrometers from a supply channel can become short of oxygen (hypoxia).
- Supply network: a set of channels that carry nutrient-rich fluid through a tissue, analogous to blood vessels.
- Nondimensional framework: rewriting equations in unitless form so results apply across tissue types.
- Metabolic demand-supply ratio: how much oxygen cells consume compared with how much the vessels deliver.
- Cartesian grid: a regular, square-lattice layout of channels, in contrast to branching hierarchical trees. · level: research-level

<details><summary>Original abstract</summary>

Fabricated vascular-like supply networks are essential for developing scalable engineered tissue models for biomedical and pharmaceutical applications. While, replicating multiscale hierarchical biological vasculature with advanced biofabrication techniques has been a recent trend in tissue model engineering, an efficient bioengineered design with simpler geometries for reliable, and easily fabricated larger tissue models is still lacking. This work identifies that the architecture of the in vivo vascular network, arising from complex developmental biological system, is fundamentally correlated to tissue-specific cellular metabolic requirements. This relationship is quantified through a nearly constant cellular metabolic oxygen demand--vascular supply ratio, observed across tissues spanning a wide range of metabolic demands. Building on this principle, a novel metabolism-centered bioreactor supply network design methodology is developed using a coupled metabolic species transport model. Species advection, diffusion, and nonlinear metabolic reactions within the supply network, channel walls, and surrounding cellular matrix are incorporated into a tissue independent nondimensional framework and solved to analyze transport behavior in a minimal Cartesian-grid vascular architecture. Three tissue-independent design laws are derived to govern hypoxia onset, metabolic cell population distribution, and flow redundancy for operational reliability. Based on these laws, three representative non-hierarchical network designs are derived to standardize the future fabrication methodologies, while achieving the in vivo-like demand --supply ratio in centimeter length scale tissue models. This work presents a framework to design scalable engineered tissue systems by emulating the metabolic support function of vascular networks, rather than replicating the geometric morphology of native vasculature.

</details>

### [Collective behavior of the ultrafast-swimming bacterium Thiovulum builds plumes, fronts, and hollow funnels](https://arxiv.org/abs/2612.19619)
*Yujia Qi, George A. Schaible, Trey Johnson et al.* · `cond-mat.soft` · arXiv:2612.19619v1 · relevance 0.04

- **In one sentence**: Experiments and models on the ultrafast-swimming bacterium Thiovulum in a Hele-Shaw chamber show that gravitaxis (upward swimming), oxygen preference and oxygen consumption together generate three distinct pattern-forming structures: plumes, an oxygen-set front, and hollow funnels.
- **In plain words**: Some bacteria are slightly heavier than water and swim upward, so dense crowds of them can sink back down in streams, a process called bioconvection. This paper studies a bacterium that also prefers low oxygen while using up oxygen, and it reports that three different patterns arise from three different parts of this behavior. Plumes need only the upward swimming, a front near the surface comes from the oxygen preference, and funnels form when cells swim sideways out of sinking water that carries too much oxygen.
- **Why it matters**: The text reports that the plumes are reproduced by a model that ignores oxygen and that flat chambers remove them while leaving the front, which separates physical from biological causes. The work may be relevant to how microbes shape oxygen and nutrient gradients in water, but the text does not make claims about environmental or practical impact.
- **Background needed**: - Bioconvection: cells that are denser than water swim up and accumulate, then the dense layer becomes unstable and sinks in plumes, similar to convection in heated fluids.
- Gravitaxis: a tendency of cells to orient and swim against gravity (upward).
- Aerotaxis / oxygen preference: cells move toward or stay at a preferred oxygen level; here the bacteria prefer low oxygen while consuming it, which forms a thin front.
- Diffusive supply: oxygen reaching the cells by molecular diffusion from the surface; the front sits where consumption balances this supply.
- Hele-Shaw chamber: a very thin gap between two flat plates, so the flow is effectively two-dimensional.
- Anoxic: containing no oxygen. · level: research-level

<details><summary>Original abstract</summary>

Bioconvection arises when cells heavier than water swim upward and crowd into a layer that becomes unstable and falls back in plumes. For gravitactic microorganisms that swim against the direction of gravity, bioconvection is well studied. In contrast, little is known when the cells also seek a preferred oxygen level. Here, we study suspensions of the free-swimming bacterium \textit{Candidatus} Thiovulum citatum. These bacteria prefer low oxygen, while at the same time consuming it. They thus form a narrow layer, or front, near the water surface. How such a front becomes unstable, and which of its structures need biology rather than physics alone, remains unclear. We confine the system in a Hele-Shaw chamber, allowing us to image and model the quasi-2D dynamics. We find three structures, each resulting from a different element of the cells' behavior. Plumes require only upward swimming. A model that ignores oxygen predicts how their wavelength changes with cell density and chamber geometry, and laying the chamber flat removes them but leaves the front. The front comes from the oxygen preference and rests where consumption balances diffusive supply, nearer the surface in denser suspensions. Funnels need the oxygen preference and gravitaxis, which holds the front in water richer in oxygen than the cells prefer. When that water sinks in a plume, the cells swim laterally out of it to avoid the high oxygen concentration pulled down from the surface, leaving a hollow funnel that carries oxygen down its core and cells down its sheets into anoxic water.

</details>

## Climate, atmosphere and Earth

### [Sand-shale Lithofacies Characterization with Machine Learning Using Well-logs and Seismic Post-Stack Attributes: Application to an underground thermal energy system in Utrecht](https://arxiv.org/abs/2612.19362)
*Stefan Carpentier, Majd Aldomaini, Liviu Matenco et al.* · `physics.geo-ph` · arXiv:2612.19362v1 · relevance 0.11

- **In one sentence**: Two supervised machine-learning workflows (log2log and seis2log, the latter using XGBoost classifiers) predict lithology and grain size in the shallow Oosterhout Formation at Utrecht Science Park, to support feasibility assessment of high-temperature aquifer thermal energy storage.
- **In plain words**: This paper looks at how to map the types of underground rock and sediment (sand versus clay, and their grain sizes) beneath Utrecht, in the Netherlands, so engineers can judge whether a layer could store heat. The authors trained computer models on borehole well logs and on seismic (sound-wave) data from nine survey lines, then used them to predict rock types where no boreholes exist. The reported cross-validation accuracy was roughly 70 to 80 percent, and predictions matched wells held out from training for the main layer boundaries.</plain>
<parameter name="why">Underground heat storage is one route for managing seasonal energy supply, and knowing where permeable sand layers sit is central to siting it. The approach offers a way to extend rock-type maps along seismic lines where drilling is sparse, which may help similar urban feasibility studies; the text does not show how well it transfers to other sites.</plain>
<parameter name="background">- Aquifer thermal energy storage (ATES): storing heat in water-filled sand layers underground and recovering it later.
- High-temperature (HT-ATES): the same idea at higher water temperatures.
- Lithology and grain size: the rock type (sand, clay) and how coarse its particles are.
- Well logs: instrument readings taken down boreholes (gamma-ray, resistivity, spontaneous potential) that indicate rock type.
- Seismic post-stack attributes: derived properties of processed seismic reflection images, such as acoustic impedance (how strongly sound waves are reflected by rock layers).
- Supervised machine learning: training a model on labelled examples (here, borehole descriptions) and then applying it to new data.
- XGBoost: a widely used decision-tree-based classification method.
- Cross-validation: testing a model on data held out from training to estimate accuracy.
- Aquitard: a low-permeability layer (such as clay) that slows water flow.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

We developed and tested two supervised machine learning workflows at Utrecht Science Park in the central Netherlands to support the ACCEL-UTES feasibility assessment for high-temperature aquifer thermal energy storage (HT-ATES). The target was the third aquifer (WVP) in the Oosterhout Formation, which comprises a heterogeneous upper delta-plain compartment (WVP-A) and a sand-rich lower delta-front compartment (WVP-B). The log2log workflow predicts lithology from gamma-ray, spontaneous-potential, long-normal resistivity, and short-normal resistivity logs. It uses lithological descriptions as training labels and automatically selects a tree-based model or a neural network. The seis2log workflow uses inverted acoustic impedance, seismic envelope, and interval velocity from nine reprocessed 2D seismic lines, together with spatial information and lithological descriptions from 18 shallow boreholes, to train two XGBoost classifiers: one for lithology and one for grain size. Domain anchoring helps bridge the scale gap between borehole observations and seismic attributes, while class weighting helps detect clay aquitards and rare lithologies. Cross-validation accuracy was approximately 70-80% for both lithology and grain size. Comparisons with wells not used for training showed that the model captured major lithological boundaries. The predicted seismic cross-sections showed vertical zonation consistent with regional stratigraphy, distinguishing the heterogeneous WVP-A from the sand-rich WVP-B and showing lateral compartmentalization most clearly across the main faults. These results show that machine learning applied to post-stack seismic attributes can provide spatially continuous lithofacies predictions along seismic lines in the shallow onshore subsurface, even where borehole control is limited. It complements conventional borehole and seismic interpretation in assessing HT-ATES feasibility.

</details>

### [Mars-ENS: a lightweight ensemble model for probabilistic weather and dust forecasts on Mars](https://arxiv.org/abs/2612.20405)
*Minjong Cheon* · `cs.LG` · arXiv:2612.20405v1 · relevance 0.10

- **In one sentence**: Mars-ENS is a 20-million-parameter ensemble machine-learning emulator, trained on the OpenMARS reanalysis, that issues probabilistic 10-sol forecasts of Martian winds, temperature, surface pressure, CO2 ice and dust optical depth, and is compared against persistence, climatology and two other neural baselines.
- **In plain words**: Dust storms on Mars are the main weather hazard for spacecraft landing and operating on the surface, so reliable short-range forecasts matter. This paper presents a small machine-learning model that produces many possible forecast runs at once rather than a single prediction, and tests it on two Mars years it never saw during development. The authors report that its averaged forecasts beat simple baselines in most variable-and-timescale combinations, and that it reproduces the atmosphere's response to a dust storm when the dust is supplied, but forecasts a storm's growth only for storms present in its training years.
- **Why it matters**: Earlier Mars machine-learning emulators were deterministic and their dust forecasts had not been shown to beat persistence, so a probabilistic model that does is a relevant step for mission planning. Its cheap training cost (under eight hours on one GPU) may make such emulators easier for other groups to reproduce, though the text alone does not establish how it performs on unseen storm types.
- **Background needed**: - Reanalysis: a reconstructed historical record of the atmosphere, here OpenMARS, combining models and observations.
- Emulator: a fast machine-learning model trained to mimic a slower physical weather model.
- Ensemble forecast: many runs with slightly different starting conditions; their spread expresses uncertainty.
- Persistence and climatology: simple baselines that assume tomorrow looks like today, or like the long-term average for that date.
- Sol: one Martian day, about 24 h 40 min.
- Column dust optical depth: a measure of how much dust lies in the atmosphere above a spot; higher means hazier.
- Root-mean-square error (RMSE): a typical size of forecast error; lower is better.
- ROC curve and AUC: a measure of how well a forecast separates events (here, dust growth) from non-events; 0.5 is chance, 1 is perfect.
- Sparse autoencoder: a tool that breaks a network's internal signals into a smaller set of interpretable features. · level: research-level

<details><summary>Original abstract</summary>

Weather forecasts are needed for the entry, descent, landing and surface operations of Mars missions, and airborne dust is the leading hazard. However, machine-learning emulators trained on Mars reanalyses have so far been deterministic, and their dust forecasts have not been shown to improve on persistence. Here we develop Mars-ENS, a lightweight ensemble model with 20 million parameters, which is trained on the OpenMARS reanalysis to predict winds and temperature on 35 levels, surface pressure, surface temperature, CO2 ice and the column dust optical depth up to 10 sols ahead. In two Mars years that were not used during development (1,062 forecasts of 50 members), the ensemble mean of Mars-ENS has a lower root-mean-square error than persistence and climatology baselines in 95% of all combinations of variable and lead time; the surface pressure error is 3.1 Pa at 1 sol and 8.5 Pa at 10 sols. Against a spherical Fourier neural operator and a U-Net trained on the same data, the error is lower in 96% and 99.9% of the combinations. Its probabilistic forecasts of dust growth reach areas under the ROC curve of 0.74-0.85. Prescribed-dust and leave-one-storm-out experiments on global dust storms show that Mars-ENS reproduces the atmospheric response to the 2018 storm once the dust is given, with errors 18-33% lower in the free atmosphere, and that the growth of a global storm is forecast only for storms contained in the training years. A sparse autoencoder traces this forecast growth to ten of 2,048 internal features of the network, some of which are active only in the year of a training storm. Mars-ENS thus provides a probabilistic reference for weather prediction on Mars that can be trained in less than eight hours on one graphics processing unit (GPU).

</details>

## Cosmology

### [A unified framework for exotic injections on the cosmic microwave background I. A novel treatment for spectral distortions after reionization](https://arxiv.org/abs/2612.19242)
*Wenzer Qin, Vivian Poulin, Tracy R. Slatyer* · `astro-ph.CO` · arXiv:2612.19242v1 · relevance 0.22

- **In one sentence**: This paper extends the DarkHistory code to compute CMB spectral distortions from exotic energy injection after reionization (1+z < 4), where electron and photon cooling can be slower than cosmic expansion, and validates the new pipeline against DarkHistory up to 100 GeV injection energies.
- **In plain words**: The cosmic microwave background (CMB) is the faint afterglow of the early universe, and its spectrum can be slightly distorted if extra energy is released into it, for example by hypothetical dark matter processes. This paper focuses on the most recent epoch, after the universe became fully ionized, and builds a new calculation tool for predicting those distortions at these late times. The authors check that the new tool agrees with their earlier code wherever the two should overlap, for injection energies up to 100 GeV.
- **Why it matters**: Spectral distortions are one of the few observable windows on energy releases in the universe's history, so accurate predictions matter for interpreting future measurements. The paper's main point is that older assumptions used in such codes break down at late times, which is why a new treatment is needed; the text does not report any observational detection or constraint.
- **Background needed**: - The CMB is the leftover radiation from the early universe; its spectrum is close to a perfect blackbody.
- "Spectral distortion" means a small deviation of that spectrum from a perfect blackbody shape.
- "Exotic energy injection" refers to hypothetical energy release from processes beyond standard physics, such as dark matter decay or annihilation.
- Reionization is the period when the universe's gas became ionized (electrons freed from atoms), after which it is "fully ionized."
- Redshift z measures how far back in time we look; 1+z < 4 means the post-reionization era, roughly the last part of cosmic history.
- Cooling timescale versus expansion rate: whether energy is lost from electrons and photons faster than the universe expands and dilutes them.
- DarkHistory is an existing public computer code for tracking energy deposition in the early universe; this paper adds a module to it. · level: research-level

<details><summary>Original abstract</summary>

This article is the first in a series developing a unified framework for predicting the effects of exotic energy injection on cosmic microwave background (CMB) anisotropies and spectral distortions. We calculate the post-reionization ($1+z < 4$) spectral distortions of the cosmic microwave background (CMB) resulting from exotic energy injection. At these late times, when the universe is fully ionized and relatively less dense, only a few processes are relevant for the cooling of electrons and photons, and the cooling timescales can be comparable to or slower than the expansion rate of the universe. As such, some of the assumptions integral to previous exotic energy deposition codes begin to fail. We therefore furnish the DarkHistory code with a new pipeline that extends the spectral distortion and exotic heating calculation to present times. We validate this new pipeline against DarkHistory up to injection energies of 100 GeV in overlapping regimes of validity.

</details>

### [Sign-switching Dark Energy via Matter-Gravity Coupling](https://arxiv.org/abs/2612.18028)
*Hrishikesh Chakrabarty, Yen Chin Ong* · `gr-qc` · arXiv:2612.18028v1 · relevance 0.17

- **In one sentence**: The paper studies dark energy whose effective density changes sign over cosmic time, built within the Markov-Mukhanov framework with non-minimal matter-gravity coupling, and tests three phenomenological models against cosmological data using Bayesian parameter fits compared to ΛCDM.
- **In plain words**: The paper asks whether the mysterious force driving the universe's accelerating expansion, called dark energy, could flip from negative to positive (or the reverse) as the universe evolves. The authors build three simple model versions with a smooth transition around a chosen energy scale, then check how they behave and how well they match observations. They also report that whether a sign switch appears at all can depend on how the same gravity equations are split up, which makes the observational meaning of a sign switch unclear.
- **Why it matters**: Most standard models keep dark energy constant, so a sign-changing version is a testable alternative that could bear on the cosmological constant question and recent hints of evolving dark energy. The text does not show how strongly the data favor these models, so the broader significance remains uncertain.
- **Background needed**: - Dark energy: the unknown component that makes the universe's expansion speed up; the simplest version is a constant (ΛCDM model).
- Equation of state: the ratio of pressure to energy density for a component; it sets how that component evolves over time.
- Modified gravity: changing Einstein's general relativity, here by letting matter and gravity couple in a non-minimal way.
- Markov-Mukhanov framework: a specific approach that reconstructs an effective dark-energy density from a chosen energy scale where the sign changes.
- Cosmographic parameters: quantities describing expansion history (such as deceleration) without assuming a specific gravity theory.
- Bayesian parameter estimation: a statistical method that infers which parameter values best fit observed data, with uncertainties. · level: research-level

<details><summary>Original abstract</summary>

We investigate continuous sign-switching dark energy in a theory with non-trivial matter-gravity coupling in the Markov-Mukhanov framework. We introduce two kinds of models: one with a sign change in the running cosmological term in the modified gravity theory, and one in the effective dark-energy density reconstructed in general relativity (GR). The construction in the Markov-Mukhanov framework is based on two assumptions: matter and gravity are non-minimally coupled, and a characteristic sign-switching scale exists at energy densities higher than the present-day matter density. Within this framework, we introduce three phenomenological models incorporating intermediate-scale corrections around the sign-switching scale. We investigate their cosmological properties, including the effective equation of state, the occurrence of possible singularities, the background expansion history, and the associated cosmographic parameters. We subsequently confront the models with cosmological observations through Bayesian parameter estimation, deriving constraints on the sign-switching scale and examining how well the sharpness of the transition can be constrained. Finally, we assess the observational viability of the proposed models by comparing their performance with that of a baseline $\Lambda$CDM model. We also show that even the occurrence of a sign switch in dark energy can depend on how the field equations of the same gravitational theory are decomposed, raising the question of what sign-switching dark energy means observationally.

</details>

## Galaxies

### [Are "Changing-look" Active Galactic Nuclei Special in the Coevolution of Supermassive Black Holes and their Hosts? III. Statistics of a Large Sample](https://arxiv.org/abs/2612.21884)
*S. Jin, J. Wang, Zhu-Heng Yao et al.* · `astro-ph.GA` · arXiv:2612.21884v1 · relevance 0.18

- **In one sentence**: A statistical study of 153 local changing-look AGNs, comparing the starlight of their host galaxies' central regions (via Lick D_n(4000) age indicator, D_n(4000) = 1.4–1.8) and considering selection effects, to argue these objects sit in a transitional feast-to-famine phase of black hole growth.
- **In plain words**: Some active galactic nuclei, the bright glowing centres of galaxies powered by black holes, suddenly change type over a few years to decades. This paper gathers 153 such "changing-look" objects from the published literature and removes the glare from the central source to study the starlight of their host galaxies. The authors report that these objects tend to sit in galaxy centres with stars of intermediate age, and they suggest this points to a transition in how the black hole is being fed.
- **Why it matters**: Understanding whether these fast-changing objects are unusual in their host galaxies could clarify how black holes and their galaxies grow together. The "feast to famine" interpretation is a suggestion drawn from the stellar-age pattern and the authors' earlier work in this series; the text does not show it is established.
- **Background needed**: - Active galactic nucleus (AGN): a supermassive black hole at a galaxy's centre that is actively swallowing gas and shining brightly.
- Changing-look AGN (CL-AGN): an AGN whose broad emission lines appear or disappear over years to decades, so it shifts between spectral types.
- Spectrum: the light split into its colours/wavelengths; absorption and emission features reveal composition, motion and age.
- Starlight vs. AGN light: the AGN's glare must be subtracted to measure the older stars in the host galaxy.
- 4000 Å break, D_n(4000): a spectral feature whose strength indicates the average age of a galaxy's stellar population; larger values mean older stars.
- Lick index: a standardized set of spectral-feature measurements used in stellar population studies.
- Selection effects: biases in which objects get discovered or included in a sample that could mimic a real difference.
- Feast/famine modes: the paper's terms for a black hole fed steadily by abundant gas versus one with depleted, unstable fuel supply. · level: research-level

<details><summary>Original abstract</summary>

The attractive ``changing-look'' (CL) phenomenon in active galactic nuclei (AGNs), characterized by spectral-type transitions within years to decades, is still poorly understood at present. It remains an open issue whether CL-AGNs are special in their host galaxies compared with non-CL-AGNs, mainly due to the limited sample size. To address this issue, we compiled a sample of 153 local CL-AGNs from the literature. For these objects, we used their turn-off spectra to measure starlight emission, after removing the underlying AGN's continuum by different methods. Based on this largest sample to date, and by reinforcing and confirming our previous results, subsequent spectral analysis reveals that the CL-AGNs tend to be associated with circumnuclear stellar populations with intermediate age, as suggested by a concentration of the widely used 4000\AA\ break Lick index of $D_n(4000) = 1.4$--$1.8$. After examining several potential selection effects on the CL-AGNs, the associated special stellar populations imply an evolutionary role of CL-AGNs, in which CL-AGNs are likely in a key transitional phase where the central supermassive black holes shift from a gas-rich, steadily accreting ``feast'' mode to a gas-depleted, unstable ``famine'' mode.

</details>

### [No Stream in Gaia DR4: Evidence that Ursa Major III/UNIONS 1 Is a Galaxy](https://arxiv.org/abs/2612.18714)
*Vedant Chandra, Neal Dalal* · `astro-ph.GA` · arXiv:2612.18714v1 · relevance 0.14

- **In one sentence**: A search of Gaia DR4 for a tidal stream around the ultra-faint Milky Way satellite Ursa Major III/UNIONS 1 finds no significant stellar excess, disfavoring the least-massive surviving star-cluster models and leaving the dwarf-galaxy interpretation favored under the stated assumptions.
- **In plain words**: Ursa Major III/UNIONS 1 is a faint, compact group of stars orbiting our Milky Way, and astronomers have not settled whether it is a star cluster or a very small galaxy held together mostly by dark matter. If it were a cluster that had lost most of its stars, those stars should trail behind it as a faint stream, so the authors searched the newest Gaia catalogue for such a stream. They found no significant stream, which rules out the least-massive cluster models by about a factor of five in stream mass.
- **Why it matters**: The result bears on whether this object is a star cluster or a dark-matter-dominated galaxy, which the authors say could tightly constrain dark-matter particle physics if it is a galaxy. The link to dark-matter constraints is the authors' suggestion and depends on that identification being confirmed, which they say requires more spectroscopic follow-up.
- **Background needed**: - Ultra-faint satellites: very faint, sparse companions of the Milky Way; hard to tell star clusters from tiny galaxies.
- Gaia: a European space telescope that measures precise positions and motions of stars; DR4 is a later data release.
- Tidal stream: a trail of stars pulled off a satellite by the Milky Way's gravity.
- N-body simulations: computer models tracking many gravitating particles over time, used here to predict stream sizes.
- Dark matter: unseen mass that dominates galaxies' gravity; its presence is what would make the object a galaxy.
- Gravitational potential: the model of the Milky Way's gravity field, several of which were tested.
- Spectroscopic observations: measuring starlight spectra to get stellar velocities and chemistry. · level: research-level

<details><summary>Original abstract</summary>

Ursa Major III/UNIONS 1 (UMaIII/U1) is the most extreme ultra-faint satellite system known around the Milky Way. It remains uncertain whether this system is a star cluster or the nearest, tiniest dark-matter-dominated dwarf galaxy. N-body simulations predict that for a star cluster to survive over the $\gtrsim 10$ Gyr stellar age of the system, UMaIII/U1 is the stripped remnant of a much more massive cluster that lost most of its stars. These stripped stars should be detectable as a tidal stream around the remnant. We perform a search for this stream in Gaia DR4, sampling over the phase-space uncertainties of the system across several models of the Milky Way's gravitational potential. No significant excess of stars is found along any plausible stream track, excluding at $95\%$ confidence the least-massive surviving star cluster models by a factor of five in stream stellar mass. These results imply that either the system arrived on its present orbit within the past 3 Gyr - implausible given its inner-halo orbit - or that it is a dwarf galaxy tidally protected by dark matter. The dwarf galaxy nature of UMaIII/U1 would place some of the tightest constraints on the particle physics of dark matter, motivating more detailed spectroscopic observations of similar systems at the threshold of galaxy formation.

</details>

## Exoplanets and planetary science

### [From protoplanetary disks to the elemental diversity of planets I. The imprint of amorphous carbon release on disk compositional evolution](https://arxiv.org/abs/2612.22639)
*Remo Burn, Thomas Henning, Hubert Klahr et al.* · `astro-ph.EP` · arXiv:2612.22639v1 · relevance 0.13

- **In one sentence**: A chemical-modeling study of whether release of refractory amorphous carbon from dust via gas-grain chemisputtering, with a two-population dust model and inner-disk infall, can reproduce JWST-hinted high C/O ratios and the carbon-poor composition of Solar System chondrites.
- **In plain words**: Young planets form from a disk of gas and dust around a new star. Solar System meteorites contain less carbon than the interstellar material they came from, while telescopes now see warm carbon-rich gas (hydrocarbons) in such disks. This paper tests whether tough carbon dust, broken down by reactions with hot gas, could explain both, and finds that it works only under specific conditions.
- **Why it matters**: It links the carbon content of planets and meteorites to what JWST sees in young disks, which matters for predicting planet atmospheres. The text reports that a very high C/O ratio is hard to reach, especially around cooler M dwarfs, so the link is suggestive rather than settled.
- **Background needed**: - Disks around young stars are where planets form; gas and dust are both present.
- C/O ratio: the proportion of carbon to oxygen in gas or solids, which shapes what atmospheres and planets are made of.
- Refractory: a material that resists heating and is hard to vaporize.
- Amorphous carbon: a disordered, solid form of carbon dust.
- Chemisputtering: gas-grain chemistry in which incoming gas reacts with a surface and frees material into the gas.
- Infall: gas and dust falling onto the disk from the surrounding cloud.
- Two-population dust model: a way of representing small and large dust grains separately.
- JWST: the James Webb Space Telescope, which observes disk chemistry in infrared light.
- M dwarfs: small, cool, common stars. · level: research-level

<details><summary>Original abstract</summary>

About half of the ISM carbon budget is locked in a refractory phase that is not readily released from solids and may even leave refractory residue upon thermal processing, implying solid carbon at high temperatures in disks, inconsistent with Solar System data. JWST observations of protoplanetary disks reveal abundant, warm gas phase hydrocarbons. The release of refractory carbon might explain that. Here, we investigate release of highly refractory amorphous carbon via gas--grain chemical (chemisputtering) reactions while introducing a comprehensive compositional model for planet formation studies. Solids are treated with the two-population dust model; phase changes are solved explicitly and a physical limit to the maximum diffusive flux is imposed. Without early mass infall, chemisputtering is confined to the innermost fractions of an au, producing, at most, short initial bursts of released carbon that are not observable in evolved systems. The carbon destruction front lies inward of 1 au which would over-enrich the inner Solar System in carbon. With inner disk infall, significant carbon depletion is achieved and released hydrocarbons can diffuse outward, remaining in the gas phase for longer due to the irreversible nature of the process and aiding at obtaining C/O ratios up to 1.5. However, the latest stages are typically dominated by CO, bringing the C/O back to unity. The results hint at a hot inner disk as the melting pot for carbon release explaining at the same time the Solar System chondrites' carbon depletion. A very high C/O ratio in disk as hinted at by JWST observations is challenging to achieve, especially around colder M dwarfs. A base composition more favorable to thermal destruction, inclusion of additional destruction mechanisms, or a likely more mixed makeup, would also allow colder disks to match observational constraints. (abridged)

</details>

### [Ariel: the Star-Planet Connection](https://arxiv.org/abs/2612.19346)
*Nicolas B. Cowan (McGill University)* · `astro-ph.IM` · arXiv:2612.19346v1 · relevance 0.13

- **In one sentence**: A conference review of ESA's planned Ariel mission (launch 2031), which will survey exoplanet atmospheres with transit, eclipse and phase-resolved spectroscopy, and of the stellar-astrophysics issues that affect those measurements.
- **In plain words**: This paper describes ESA's upcoming Ariel space telescope, which is designed to study the atmospheres of many planets that orbit other stars. It is a written version of an invited talk: the author explains why the mission matters, what questions it is meant to answer, and ongoing work to refine those science goals. It also highlights where the host star itself complicates the picture and where it may help.
- **Why it matters**: Ariel is intended to measure atmospheres of a large sample of planets in one survey, which could help show how planets of different types form and evolve. The text does not report new measurements or results, so its value is as a statement of plans and open problems rather than as a finding.
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Transit: the planet passes in front of its star, dimming the starlight slightly; the light filtered through the planet's atmosphere reveals its chemistry.
- Eclipse: the planet passes behind its star; the drop in light shows the planet's own heat glow.
- Spectroscopy: splitting light into its component colours or wavelengths to identify which molecules are present.
- Phase-resolved: measuring how the light changes as the planet moves through its orbit.
- Photometry: measuring overall brightness, here in several colour bands.
- Infrared, 0.5–7.8 micron: the wavelength range the instrument covers, from visible light into the infrared.
- Stellar astrophysics: the study of stars; star activity such as spots can distort planet measurements. · level: intermediate

<details><summary>Original abstract</summary>

ESA's Ariel mission will launch in 2031 to perform a survey of exoplanet atmospheres via transit, eclipse and phase-resolved spectroscopy. With a 1-meter primary mirror and multi-band optical photometry and infrared spectroscopy spanning 0.5-7.8 micron, Ariel will perform transmission and emission spectroscopy of a large number of large exoplanets. This conference proceeding is based on an invited review talk about the Ariel mission. I outline the motivation for the mission, the sorts of scientific questions we hope to answer with Ariel, ongoing work to sharpen the science, and particular challenges and opportunities related to stellar astrophysics.

</details>

## High-energy astrophysics

### [Tidal Excitation of Gravity Modes in Binary Neutron Star Inspirals with High-Accuracy Numerical Relativity](https://arxiv.org/abs/2612.22738)
*Elias R. Most* · `gr-qc` · arXiv:2612.22738v1 · relevance 0.19

- **In one sentence**: The paper reports full numerical relativity simulations of a binary neutron star inspiral that resolve a tidal resonance exciting a core g_1 buoyancy mode, using well-balanced canonical hydrodynamics based on the Carter–Lichnerowicz equation, with sixth-order convergence in agreement with linear theory.
- **In plain words**: Two neutron stars, the ultra-dense remnants of dead stars, spiral toward each other and eventually merge. This paper simulates that spiral with the full equations of general relativity and shows that the tidal pull of one star can set up a slow internal sloshing motion, called a gravity mode, inside the core of the other. The authors say the size of this motion in their simulation matches what simple linear theory predicts, and that their numerical method stays accurate as the resolution improves.
- **Why it matters**: Tidal effects during the inspiral carry information about the stars' interiors, so resolving internal modes in full relativity could matter for interpreting future gravitational-wave signals. The text does not say how large this effect is in observations, so its practical significance is uncertain.
- **Background needed**: - Neutron stars: extremely dense stellar remnants, about 1.4 solar masses packed into roughly 20 km.
- Inspiral: the slow orbital decay of a binary before merger, which emits gravitational waves.
- Numerical relativity: computer simulation of Einstein's general relativity for strong gravity.
- Tidal resonance: when the orbit's tidal forcing matches a star's natural oscillation frequency, so the oscillation grows.
- g-mode (buoyancy mode): a slow oscillation driven by buoyancy, where stratified layers try to restore their position, similar to waves in a stratified ocean or atmosphere.
- Convergence order: how quickly numerical errors shrink as the grid is refined; sixth order means errors fall very rapidly with resolution.
- Linear theory: an approximate analytic prediction valid for small oscillation amplitudes. · level: research-level

<details><summary>Original abstract</summary>

We present the first simulations in full numerical relativity to resolve a tidal resonance of a core buoyancy ($g$) mode during binary neutron star inspiral. This is enabled by well-balanced canonical hydrodynamics based on the Carter--Lichnerowicz equation leading to thermodynamically consistent inspirals. The mode amplitude present in our simulation is consistent with the core $g_1$ mode and exhibits sixth-order convergence in good agreement with linear theory.

</details>

### [Frequency drift of fast radio bursts: radius-to-frequency mapping in curvature radiation and inverse Compton scattering](https://arxiv.org/abs/2612.21378)
*H. Tong* · `astro-ph.HE` · arXiv:2612.21378v1 · relevance 0.18

- **In one sentence**: A theoretical paper deriving the power-law index β of fast radio burst frequency drift (ν̇ ∝ ν^β) under curvature radiation and coherent inverse Compton scattering, for a fixed line of sight versus a single magnetic field line, including the effect of a decaying seed frequency.
- **In plain words**: Fast radio bursts are very brief, very bright flashes of radio waves from distant space. Their pitch often shifts over the course of a burst, and this paper treats that shift as a map: a change in frequency tells you where in space the emission comes from. The authors work out how the rate of frequency change should scale with frequency for two emission mechanisms and two viewing geometries, and find that a single field line matches the observed scaling of about 2 to 2.5 under certain conditions.
- **Why it matters**: If frequency drift really maps emission radius, it could help locate where fast radio bursts are produced and how their emitting particles behave. The text itself does not test these predictions against data, so the link to observations remains a modelling claim rather than a confirmed result.
- **Background needed**: - Fast radio burst (FRB): a millisecond-scale radio flash from outside our galaxy, source still debated.
- Frequency drift: the tendency of a burst's dominant radio frequency to change during the event; here its rate of change is compared with frequency.
- Curvature radiation: light emitted by charged particles following curved magnetic field lines.
- Inverse Compton scattering: a low-energy photon gains energy by bouncing off a fast-moving charged particle; "coherent" means the particles emit in step.
- Lorentz factor (γ): how close to light speed a particle moves; higher means more energetic.
- Line of sight: the path from the source to the observer; a field line is the curved path a magnetic field traces.
- Power-law exponent: a number describing how one quantity scales with another (here β, and s and p for radial and time profiles). · level: research-level

<details><summary>Original abstract</summary>

Frequency drifts of fast radio bursts can be read as a radius-to-frequency mapping. For curvature radiation with a constant Lorentz factor the drift is purely geometric: $\nu\propto r^{-1}$ at a fixed line of sight and $\nu\propto r^{-1/2}$ along a field line, so that $\dot\nu\propto\nu^{\beta}$ with $\beta=2$ and 3. For coherent inverse Compton scattering the drift instead measures the radial profile of the Lorentz factor $\gamma\propto[1+(r/R_{\rm scale})^{s}]^{-1}$. We derive $\beta$ in closed form for two viewing geometries: a fixed line of sight is too shallow, whereas a single field line reproduces the observed $\beta\simeq2$--$2.5$ for $7/6\lesssim s\lesssim3/2$ and predicts a brief upward drift near the turning point. If the seed frequency decays as $\nu_0\propto[1+(t/t_{\rm scale})^{p}]^{-1}$, the exponent depends only on $2s+p$ (fixed line of sight) or $2s-1+p$ (along a field line), and a constant $\gamma$ with $p=1$ or 3 again gives $\beta=2$; the exponent alone then cannot separate a cooling bunch from a damping seed.

</details>

## Stars and the Sun

### [The formation of dense stellar clusters in the VESTRAL star-by-star cosmological simulations of early Universe galaxies](https://arxiv.org/abs/2612.19245)
*Dylan Nelson, Annalisa Pillepich, Matthew C. Smith et al.* · `astro-ph.GA` · arXiv:2612.19245v1 · relevance 0.18

- **In one sentence**: Using new star-by-star cosmological simulations (VESTRAL) of galaxies from the first billion years, this paper studies how dense star clusters form, their stellar remnants, their survival, and how cluster formation efficiency depends on galaxy properties and cluster age.
- **In plain words**: This paper asks how tightly packed clusters of stars formed in the early universe, when the cosmos was less than a billion years old. The authors ran computer simulations of young galaxies in which each star is modelled individually, then compared the results with recent JWST telescope observations of compact star-forming regions. They report that thousands of dense clusters form in the simulated galaxies, mostly during high-pressure events such as mergers and rapid gas compression.
- **Why it matters**: Early galaxies are being observed in unprecedented detail, and the paper links simulated parsec-scale clusters to those observations, which may help explain how the first stars and their clusters formed. The text does not establish how far these results generalise, and some cluster survival results depend on the simulation's softened gravity, which the authors themselves flag as a caveat.
- **Background needed**: - Redshift (z): a measure of how far back in time we look; higher z means earlier in cosmic history. z > 6 is under about a billion years after the Big Bang.
- JWST: the James Webb Space Telescope, which can now resolve compact star-forming structures in distant galaxies.
- Star cluster: a group of stars born together and bound by gravity; half-mass radius is the radius containing half the cluster's mass.
- IMF (initial mass function): the distribution of stellar masses at birth; "IMF-sampled" means individual stars are drawn from it.
- Star-by-star simulation: models each star as a separate object rather than averaging over populations.
- Cluster formation efficiency (CFE): the fraction of gas turned into bound star clusters.
- Softened gravity: a numerical smoothing of gravity at small scales, which can affect how long clusters appear to survive.
- Parsec: about 3.26 light-years; a unit of astronomical distance. · level: research-level

<details><summary>Original abstract</summary>

We investigate the formation of dense star clusters in the first billion years of cosmic time using the new VESTRAL simulations: high-resolution, star-by-star cosmological hydrodynamical realizations of high-redshift galaxies. We link galaxy-scale gas assembly to parsec-scale, discrete, IMF-sampled star formation and feedback, and connect to recent JWST observations that can now resolve compact star-forming structures on the scales of parsecs to tens of parsecs at z > 6. Our simulated galaxies naturally form thousands of dense star clusters from 5.5 < z < 14. We focus on stellar clusters with masses from ~100 Msun to ~10^5 Msun, and half-mass radii ranging from 0.05 - 20 pc. Our star-by-star evolutionary models result in remnant populations of white dwarfs, neutron stars, and black holes up to ~80 Msun. Star cluster formation is highly stochastic in time, and preferentially occurs in extreme, high-pressure environments generated by mergers, inflows, turbulence, and rapid gas compression. Their formation is rapid, with mean age spreads of only ~100 kyr, accompanied by prompt and complete gas expulsion. Our star clusters tend to be long-lived and survive on > 100 Myr timescales, due in part to unresolved internal dynamical relaxation as a result of our softened gravity. Nonetheless, we demonstrate that the star cluster formation efficiency (CFE) is connected to (time-dependent) galactic properties including mass, with a possible non-monotonic dependence on star formation rate surface density. CFE also decreases with cluster age, in qualitative agreement with observations. Overall, by resolving the collapse of gas to ~0.1 pc scales, as well as the interactions of individual stars with their surrounding ISM, our simulations highlight the extraordinarily clustered and compact nature of high-redshift star formation.

</details>

### [Tertiary stars of dormant black hole binaries discovered by Gaia](https://arxiv.org/abs/2612.22684)
*Ataru Tanikawa, Takato Tokuno* · `astro-ph.SR` · arXiv:2612.22684v1 · relevance 0.16

- **In one sentence**: The paper searches for distant third stars gravitationally bound to dormant black hole binaries discovered by Gaia, identifying a promising tertiary candidate around Gaia BH7 and comparing the observed fraction with simulated Gaia BH-like systems.
- **In plain words**: Astronomers using the Gaia space telescope have found about 26 pairs of stars in which one member is a dormant, non-glowing black hole. This paper looks for a third star orbiting each pair at a great distance, and reports one promising candidate around the system called Gaia BH7, with Gaia BH14 kept as a weaker candidate. The authors then compare these with simulated systems and find the rates broadly similar, which they read as support for these black holes forming inside crowded star clusters.
- **Why it matters**: Whether these black holes formed alone from a single star or were assembled in dense star clusters is an open question about how such systems come to exist. A third star is a useful clue, and the authors say the argument should get stronger with future Gaia data releases or other astrometric measurements (precise position-tracking over time).
- **Background needed**: - Gaia: a European space telescope that measures precise positions and motions of stars; its data are released in numbered batches (the text mentions DR5, the fifth planned release).
- Black hole binary: a black hole orbiting a companion star; "dormant" means it is not actively pulling in gas and emitting strong X-rays.
- Tertiary star: a third star gravitationally bound to an inner pair, orbiting the pair from far away.
- Astrometry: measuring the precise position of a star on the sky over time; longer observation spans give better precision.
- Star clusters: dense groups of stars where close encounters can capture objects into new pairs, a proposed origin for these binaries.
- Simulations: computer models of star populations used to predict how often third stars should appear.
- The reported fractions are 5–10% observed versus 10–20% simulated; the text describes the observed value as slightly lower, and the authors do not claim a firm conclusion. · level: research-level

<details><summary>Original abstract</summary>

The Gaia mission and its follow-up observations have discovered $26$ dormant black holes (BHs) in binary systems, also known as ``Gaia BHs''. Gaia BHs may form via dynamical capture in star clusters and host bound tertiary stars. We search for tertiary companions gravitationally bound to Gaia BHs and find a promising tertiary candidate around Gaia BH7 with a Gaia source ID of 1107730515848486016. Although Gaia BH14 is less likely than Gaia BH7 to have a tertiary star, we retain it in our candidate list. We compare these candidates with tertiary companions in simulated Gaia BH-like binaries and find that their properties are broadly consistent, although the observed fraction of Gaia BHs with tertiary stars ($5$ -- $10$ \%) is slightly lower than that in our simulations ($10$ -- $20$ \%). This supports the formation of Gaia BHs within star clusters. This argument will become more robust with Gaia DR5 or astrometric observations from other facilities, as astrometric precision improves with a longer baseline.

</details>

## Chemical physics

### [A simple and interpretable parameterization route to more accurate density functionals](https://arxiv.org/abs/2612.20725)
*Giuseppe M. J. Barca, Albert Thie* · `physics.chem-ph` · arXiv:2612.20725v1 · relevance 0.20

- **In one sentence**: A simple, element-specific correction built from atom, atom-pair and atom-triple terms, defined on an overlapping atomic partition of the electron density, is fitted under exact constraints and applied self-consistently to ωB97M-V, yielding λB97M-V with lower GMTKN55 WTMAD-2 errors.
- **In plain words**: Computer chemists use "density functionals" to estimate molecular energies from the electron cloud around atoms, and even the best versions make predictable mistakes in common chemical settings. This paper adds a small, interpretable correction to one strong existing functional, with its adjustable numbers set per element and per pair of atoms. On a standard benchmark suite (GMTKN55), the corrected version cuts the average error from 3.239 to 2.389 kcal/mol, and the authors report it still improves when training and test molecules are kept more separate.
- **Why it matters**: Improving the accuracy of a widely used approximation without making it a black box is useful for chemists who need trustworthy energy estimates. Whether the gains hold for chemistry beyond the benchmark sets used here is not established by this text alone.
- **Background needed**: - Density functional theory (DFT): a standard method that computes molecular energies from the electron density instead of the full wavefunction.
- Hybrid functional: a DFT approximation that mixes in a fraction of exact-exchange physics; ωB97M-V is one of the more accurate examples.
- Kcal/mol: a unit of energy; smaller WTMAD-2 values mean better agreement with reference data.
- GMTKN55: a benchmark collection of about 55 test sets of chemical energies used to rate functionals.
- Self-consistent: the correction is included inside the calculation loop, so the electron density adjusts to it.
- Overlapping atomic partition: splitting the electron density into pieces centred on atoms, which can overlap.
- Training/test leakage: reusing the same molecules in fitting and testing can inflate apparent accuracy; the paper checks variants that avoid this. · level: research-level

<details><summary>Original abstract</summary>

Density functional theory underpins much of computational chemistry, yet even the best hybrid functionals err systematically for recurring chemical environments. Here we show that a density functional correction expanded over atoms, atom pairs and atom triples, built on a partition of the electron density into overlapping atomic contributions, removes about a quarter of the error of one of the most accurate hybrid functionals. Linear in its element-specific coefficients, the functional correction is fitted under exact constraints and applied self-consistently. Applied to {\omega}B97M-V, the resulting {\lambda}B97M-V density functional lowers the GMTKN55 weighted mean absolute deviation (WTMAD-2) from 3.239 to 2.389 kcal/mol, to 2.393 kcal/mol when no training reaction reuses a polyatomic GMTKN55 molecule, and to 2.519 kcal/mol under the stricter fragment-level rule of the machine-learned functional Skala, which reaches 2.813 kcal/mol. The gain is carried mainly by element-pair terms that act as bond corrections, while bond lengths, dipole moments and polarizabilities stay close to those of the parent functional.

</details>

### [From electrofreezing to quantum destabilization of MB-pol water under electric fields](https://arxiv.org/abs/2612.21819)
*Richa Rashmi, Gaetano Denaro, Ethan F. Bull-Vulpe et al.* · `physics.chem-ph` · arXiv:2612.21819v1 · relevance 0.15

- **In one sentence**: A finite-field version of the MB-pol water potential is used with classical, path-integral and ring-polymer molecular dynamics to study how strong static electric fields reorder bulk water, and how nuclear quantum effects shift the field at which the simulated liquid becomes unstable.
- **In plain words**: The paper asks what happens to liquid water when it sits in a very strong electric field, the kind found near sharp metal tips. Using computer simulations, the authors find that the field lines up the water molecules, makes their dipoles stronger, and slows down how often hydrogen bonds swap partners and how fast molecules move. At around 0.4 V/Å in quantum-including simulations, much of the water takes on ice-like local order, and the simulated liquid loses stability between 0.4 and 0.5 V/Å.
- **Why it matters**: Field-induced ordering and freezing of water bears on electrochemistry, electrode interfaces and field-emission experiments, so the thresholds may be useful benchmarks. The authors themselves say the link between the loss of stability and a move toward proton dissociation is a suggestion, since MB-pol does not model dissociation at all.
- **Background needed**: - Hydrogen bond: a weak attraction between a water oxygen and a hydrogen on a neighbouring molecule; it constantly forms and breaks in liquid water.
- Dipole: a molecule with uneven charge distribution, acting like a tiny magnet-like arrow for electric fields.
- Molecular dynamics (MD): simulating atoms moving over time using a model of the forces between them.
- Path-integral MD (PIMD) and ring-polymer MD (RPMD): methods that approximate the quantum behaviour of light nuclei such as hydrogen, which matters for water.
- MB-pol: a highly accurate model of water's interactions fitted to quantum-chemistry data.
- Ice-like order: molecular arrangements resembling those in crystalline ice.
- Proton transfer: a hydrogen nucleus moving from one molecule to another, the first step toward dissociation.
- Field strength is given in volts per ångström (V/Å); 0.4 V/Å is an extremely intense field. · level: research-level

<details><summary>Original abstract</summary>

The response of liquid water to intense electric fields couples molecular polarization, cooperative hydrogen-bond (HB) reorganization, and proton transfer. Here, we develop a finite-field implementation of MB-pol to investigate bulk water using classical molecular dynamics (MD) and path-integral molecular dynamics (PIMD), supplemented by ring-polymer molecular dynamics (RPMD) for approximate quantum dynamics. A static homogeneous field progressively aligns the molecular dipoles and enhances their magnitudes, promotes tetrahedral and six-membered-ring order, suppresses HB exchange and translational motion, and produces persistent orientational correlations. At 0.3 V/A, no sustained translational diffusion is resolved over the analyzed time interval, and orientational and HB correlations become long-lived. Analysis of the oxygen structure factor, local environments, crystalline-cluster connectivity, and HB-ring topology reveals extensive, connected ice-like local order in PIMD simulations at 0.4 V/A, consistent with partial crystallization, with nearly 90% of molecules in ice-like environments and \sim93% of HB rings being six-membered. This state differs from the amorphous ferroelectric glassy water (f-GW) state previously obtained from ab initio molecular dynamics simulations at 0.15 V/A, showing that field-induced arrest can lead to distinct microscopic structures. MB-pol simulations including quantum fluctuations lose stability between 0.4 and 0.5 V/A, compared with approximately 0.9 V/A with classical nuclei. Although MB-pol does not describe molecular dissociation, its PIMD trajectories lose stability at field strengths close to the ionization thresholds reported in field-emitter experiments. This proximity, together with the observed enhancement of proton-sharing fluctuations, suggests that the loss of stability may signal the approach to a dissociative regime.

</details>

## Materials science

### [AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science](https://arxiv.org/abs/2612.19557)
*Bin Shao, Xinyue Zhang, Huan Li et al.* · `cs.AI` · arXiv:2612.19557v1 · relevance 0.15

- **In one sentence**: AIMS-Matter is an LLM-driven agent that plans and runs first-principles (quantum-mechanical) materials calculations through reusable tools for structure building, input preparation, cluster job management, and result analysis, demonstrated on silicon band structure, H adsorption on Pt(111), and silicon phonons with lattice thermal conductivity.
- **In plain words**: Scientists who simulate materials on computers often spend much of their time on routine setup, checking input files, submitting jobs, and collecting results. This paper describes an AI assistant that takes plain-language requests, breaks them into steps, and runs specialized software tools to handle that work. The authors show it on three examples: electronic band structure of silicon, a hydrogen atom sticking to a platinum surface, and vibrations in silicon that govern how it conducts heat.
- **Why it matters**: Automating routine simulation steps while keeping results traceable to the underlying calculations could make computational materials research faster and easier to reproduce. The text does not report measured time savings or accuracy comparisons, so the practical size of the benefit is not established here.
- **Background needed**: - First-principles calculations: simulations that predict material properties from the rules of quantum mechanics, without fitting to experiments.
- Band structure: how electron energy levels vary across a crystal; it determines whether a material conducts electricity.
- Adsorption on a surface: a molecule or atom binding to a material's surface, important in catalysis; Pt(111) is a specific crystal face of platinum.
- Phonons: quantized lattice vibrations; they carry heat in many solids and set lattice thermal conductivity.
- Large language model (LLM) agent: an AI system that interprets instructions and decides which software tools to call, in sequence.
- Cluster jobs: computations submitted to shared high-performance computers. · level: intermediate

<details><summary>Original abstract</summary>

We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools for first-principles calculations, AIMS-Matter aims to serve as computational infrastructure for materials research.

</details>

### [Evaluation of first-principles Hubbard and Hund corrected DFT for defect formation energies in non-magnetic transition metal oxides](https://arxiv.org/abs/2612.22082)
*Daniel S. Lambert, David D. O'Regan* · `cond-mat.mtrl-sci` · arXiv:2612.22082v1 · relevance 0.14

- **In one sentence**: This paper tests whether DFT+U+J, a lower-cost correction to standard density functional theory with linear-response-derived Hubbard U and Hund J parameters, can give reliable defect formation energies, transition levels and concentrations in non-magnetic ZrO2, HfO2 and TiO2, compared with PBE and literature results.
- **In plain words**: Computer simulations are used to predict how crystal flaws, such as missing or extra atoms, form in common oxide materials used in electronics and coatings. This work checks whether a cheaper version of a standard simulation method can handle these flaws well. For zirconia and hafnia, the authors found three practical ways to set the correction values that gave reasonable results, while the simplest default approach gave physically implausible energies. For titanium dioxide, the energies looked reasonable, but the way the extra electrons settle around the flaw did not match the most reliable reference results.
- **Why it matters**: Hybrid functionals are accurate but very expensive, so a cheaper method that reliably handles defects would let researchers screen many more oxide materials. The TiO2 result is a useful caveat: the method still struggles with shallow defect levels, so it should not be trusted blindly for every oxide. The text is a materials simulation study and does not address any specific device or application directly.
- **Background needed**: - DFT (density functional theory): a standard quantum-mechanical computer method for estimating the energy and structure of materials.
- PBE: a common, widely used approximation within DFT that is cheap but can misjudge some electronic properties.
- DFT+U+J: an add-on correction for strongly interacting electrons in transition metal atoms; U and J are fitted parameters, and "linear response" is one way to compute them from the material itself.
- Hybrid functionals: more accurate but much more expensive alternatives to PBE.
- Defect formation energy: the energy cost of creating a flaw such as a missing oxygen atom; it sets how common the flaw is.
- Transition level: the energy at which a defect gains or loses an electron, which affects how it behaves electrically.
- Non-magnetic transition metal oxides: materials such as ZrO2, HfO2 and TiO2 whose metal atoms do not carry a magnetic moment.
- Localisation: whether an extra electron stays concentrated on one atom or spreads over several. · level: research-level

<details><summary>Original abstract</summary>

Recent advances have shown that first-principles DFT+U techniques, such as DFT+U+J with parameters from linear response, are capable of high bandgap accuracy in transition metal oxides at a fraction of the computational cost of hybrid functionals. Extending the use of these functionals to defect calculations could save computational resources, but there is limited knowledge on whether such techniques are capable of reliably modelling defect energies. Furthermore, the use of separate U and J values for the same atomic species in different chemical environments, within the same system, can introduce significant errors into formation energy calculations. In this work, for ZrO2, HfO2, and TiO2, we compare calculated defect properties for PBE, DFT+U+J, and prior results from the literature. For ZrO2 and HfO2, we identify three different practical methods that address the environment-dependent U and J value problem acceptably well, unlike the default na\"ive approach that yields unphysical defect formation energies. Our proposed techniques all yield formation energies, transition levels and defect concentration predictions that, while not identical to each other, are qualitatively in line with literature values. In TiO2, the formation energies are reasonably accurate, yet the localisation behaviour differs from that of the most reliable literature comparators, indicating a remaining difficulty for DFT+U+J with shallow defect levels.

</details>

## Soft matter and polymers

### [Quantification of elastic anisotropy for differentiating myoblasts based on nematic liquid crystal modeling](https://arxiv.org/abs/2612.21698)
*Tomoharu Takaki, Takaaki Nara, Hiroki Miyazako* · `physics.bio-ph` · arXiv:2612.21698v1 · relevance 0.15

- **In one sentence**: The paper quantifies how the elastic anisotropy (the stiffness contrast between splay and bend deformations) of myoblasts changes during differentiation by fitting cell alignment around a topological defect to a nematic liquid crystal model.
- **In plain words**: Muscle precursor cells (myoblasts) line up in patterns that resemble liquid crystals, and the pattern around a point where the alignment swirls is a useful clue to how the cells resist bending versus spreading. This study measured those patterns before and after the cells began to mature, and fit a model to the data to estimate how this resistance changes. The authors report a statistically significant drop in the anisotropy, meaning the cell population shifts toward favoring bend over splay as differentiation proceeds.
- **Why it matters**: It offers a quantitative way to infer mechanical properties of cell populations from their alignment alone, which may matter for tissue engineering and developmental biology. The text does not show how broadly the approach applies beyond this cell type, so its wider significance is uncertain.
- **Background needed**: - Nematic liquid crystal: a state where rod-like units point along a shared direction, with no polarity; used here as a model for aligned cells.
- Topological defect: a point in an aligned pattern where the direction is undefined or swirls, around which alignment is measured.
- Splay and bend: two basic ways an aligned pattern can deform (spreading out vs. curving); elastic anisotropy is the difference in how costly these two are.
- Myoblast differentiation: the process by which muscle precursor cells elongate and mature into muscle fibers.
- Actin filaments: protein fibers inside cells that form the cytoskeleton; the authors compare the trend to how their polymerization/elongation affects stiffness.
- Active nematics: liquid-crystal-like systems driven by internal energy input, such as living cells. · level: research-level

<details><summary>Original abstract</summary>

In the field of active nematics, significant attention has recently been focused on modeling myoblast alignment as nematic liquid crystals, where the nematic alignment is determined by elastic anisotropy based on splay and bend deformations. Although existing studies assumed constant elastic anisotropy, the elastic anisotropy of myoblasts may vary as they elongate during differentiation, similar to the case of the polymerization of actin filaments. Here, we quantify the elastic anisotropy of myoblasts during differentiation by fitting experimental data on cell alignment around a topological defect to a theoretical model. We observed a difference in cell alignment around a topological defect before and after differentiation. Furthermore, our results reveal a statistically significant decrease in elastic anisotropy, indicating that cell populations change toward favoring bend deformation as differentiation progresses. Our findings suggest that the decrease in elastic anisotropy during myoblast differentiation is consistent with an actin filament system, considering the elongation of cytoskeletal filaments.

</details>

### [Twist Redistribution and Mechanical Work Driven by Traveling Growth in a Pre-Twisted Self-Oscillating Gel](https://arxiv.org/abs/2612.22590)
*Shunsuke Kobayashi, Go Taguma, Yuhei Yamada et al.* · `cond-mat.soft` · arXiv:2612.22590v1 · relevance 0.12

- **In one sentence**: A continuum model of a pre-twisted Belousov–Zhabotinsky (BZ) gel shows, via coupled reaction–diffusion and growth-mechanics finite element simulations plus a reduced analytical model, how traveling chemical-wave swelling redistributes twist and can yield a torque–rotation loop with net mechanical work per cycle.
- **In plain words**: Some soft gels swell and shrink in rhythm when a chemical wave passes through them, and when they are pre-twisted this rhythm can make them rotate back and forth. This paper uses computer simulations and a simplified equation to study how the twist is shared along the gel as the wave moves, and whether the motion can do useful mechanical work. The authors report that the simulations reproduce the observed twist pattern, and that a loop of torque against rotation over each cycle means net work can be extracted.
- **Why it matters**: It suggests that the shape, pre-strain and boundary conditions of a soft material can be used to turn a local chemical-driven swelling into directional motion, which may help the design of soft actuators. The text does not indicate any experimental prototype or measured efficiency, so the practical reach is unclear.
- **Background needed**: - BZ gel: a polymer gel containing a chemical reaction that oscillates, so chemical waves travel through it and make it swell and shrink periodically.
- Pre-twisting: the gel is held under a built-in twist, so swelling in one region changes the twist elsewhere.
- Torsional rigidity: the resistance of a body to being twisted; swelling can both enlarge the body and soften it.
- Reaction–diffusion model: equations describing how chemicals react and spread, here one-way coupled to the mechanics (chemistry drives mechanics, not the reverse).
- Finite element simulation: a numerical method that splits a shape into small pieces to compute stresses and deformations.
- Torque–rotation loop: plotting applied torque against rotation over a cycle; the enclosed area corresponds to net work done. · level: research-level

<details><summary>Original abstract</summary>

Belousov--Zhabotinsky (BZ) gels are self-oscillating materials in which chemical waves drive the propagation of swollen regions. Pre-twisting allows this traveling swelling to generate local oscillatory rotation, but how twist is redistributed and whether the motion can produce net mechanical work remain unclear. Here, we address these questions using a minimal continuum model of a pre-twisted BZ gel. Finite element simulations with one-way coupling between a reaction--diffusion model and growth mechanics qualitatively reproduce the experimentally observed twist redistribution as a chemical wave travels along the gel. It also shows that swelling-induced softening can reverse the local twist response. A reduced analytical model yields a criterion for this reversal based on the competing effects of swelling-induced expansion and softening on torsional rigidity: swollen regions gain twist when softening dominates and lose twist when expansion dominates. Under the prescribed loading, torque depends primarily on local swelling, whereas rotation depends on the spatial distribution of swelling. These distinct responses produce a torque--rotation loop, enabling net mechanical work extraction over each cycle. These findings suggest that pre-strain, structural design, and boundary conditions can convert local isotropic material responses into directional motion and mechanical work, providing additional design freedom for soft actuators alongside the choice of responsive materials.

</details>

## AI for chemistry and materials

### [An LLM Agentic Workflow for Building Martini 3 Coarse-Grained Models of Small and Drug-Like Molecules](https://arxiv.org/abs/2612.19282)
*Hao Jiang* · `physics.chem-ph` · arXiv:2612.19282v1 · relevance 0.30

- **In one sentence**: An LLM-agent workflow, bounded by a deterministic harness, that chooses Martini 3 coarse-grained bead mappings and bead types and fits bonded parameters to all-atom reference trajectories for small and drug-like molecules (up to about 40 heavy atoms).
- **In plain words**: Simulating large molecular systems is faster if each molecule is represented by a simplified set of "beads" instead of every atom. Building that simplified model normally takes an experienced chemist's judgment about which atoms to group and what kind of bead each group should be. This paper describes a workflow where language-model agents make those choices, guided by published models and fixed software checks, and reports that the results were consistent across different models and repeated runs.
- **Why it matters**: Automating a step that currently depends on expert judgment could make it quicker and cheaper to build simplified models for drug-like molecules, and the reported cost is about one to three cents per molecule. The text does not show how well the resulting models perform in actual simulations, so the practical value is not yet established.
- **Background needed**: - Molecular simulation models atoms with force fields, which are rules for how atoms attract, repel and bond.
- Coarse-grained models merge several atoms into one "bead" to reach larger systems or longer timescales.
- Martini 3 is a widely used coarse-grained force field with its own guidelines for bead types and mappings.
- Bonded parameters describe the stiffness and preferred shapes of bonds, angles and dihedrals between beads.
- All-atom trajectories are detailed simulations used as the reference the simplified model is fitted to.
- A large language model (LLM) agent is a program that uses an LLM to take multi-step actions; a deterministic harness is fixed code that constrains and checks those actions. · level: research-level
- Matched keywords: molecule, molecular, force field

<details><summary>Original abstract</summary>

Parameterization of a coarse-grained molecular model, for example with the Martini 3 force field, requires two chemistry decisions: grouping atoms into beads and assigning each bead an interaction type. Both tasks often rely on the judgment of an experienced computational chemist. Here, an agentic workflow is developed in which large language model (LLM) agents make these chemistry decisions, as a chemist would: they choose among candidate mappings proposed from published Martini 3 models and assign bead types from the evidence of those models following the Martini 3 guidelines. A deterministic harness is designed to supply mapping and typing evidence to the LLM agents and to fit the bonded parameters to reference structures from all-atom simulation trajectories. The workflow is tested on small and drug-like molecules, and the agents, bounded by the harness, are found to reliably produce topologies for molecules with up to 40 heavy atoms. Different LLMs, and repeated runs of the same LLM, yield the same mapping for nearly all molecules tested and the same bead type for about 93\% of the beads. At a cost of about one to three cents per molecule, the workflow offers a practical route to build Martini 3 models for small and drug-like molecules.

</details>

### [CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials](https://arxiv.org/abs/2612.20583)
*Yanjie Li, Jian Xu, Shiming Xiang et al.* · `cs.LG` · arXiv:2612.20583v1 · relevance 0.26

- **In one sentence**: CatalytOne is a graph-and-text multimodal large language model that both predicts properties of catalytic materials and generates crystal structure files (CIFs) for target properties, trained in two stages with GRPO-based reinforcement learning and a multi-objective reward.
- **In plain words**: Scientists often use one AI model to propose new materials and a separate model to judge how well they would work, and the two can disagree. This paper describes a single model, CatalytOne, that does both jobs from the same internal representation of a material's structure. The authors report that it performs strongly on both property prediction and inverse design, which means generating a structure from a desired property.
- **Why it matters**: Catalysts speed up chemical reactions, so better design tools could matter for energy and industrial chemistry. The main idea, keeping generation and evaluation in one shared space to reduce mismatch between them, is a reasonable design choice, but the abstract gives only a qualitative claim of strong performance, so the size of the benefit is unclear.
- **Background needed**: - Catalyst: a material that speeds up a chemical reaction without being used up.
- Property prediction: estimating a material's properties from its structure.
- Inverse design: starting from a wanted property and generating a structure that might have it.
- CIF (Crystallographic Information File): a standard text file describing a crystal's atoms and arrangement.
- Multimodal model: a model that handles more than one data type here, graphs of atomic structure plus text.
- Large language model (LLM): a text-trained AI model, adapted here to read structures and properties.
- Fine-tuning: further training of a pretrained model on task-specific examples.
- GRPO (Group Relative Policy Optimization): a reinforcement learning method that improves a model by comparing its sampled outputs against each other, guided by a reward score.
- Multi-objective reward: a scoring rule combining several goals, such as physical plausibility of generated structures.
- Distribution shift: when the data a model sees differs from the data it was built for, which can hurt reliability. · level: research-level
- Matched keywords: materials discovery

<details><summary>Original abstract</summary>

Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties within a shared representation space. In the second stage, Group Relative Policy Optimization (GRPO) is introduced together with a multi-objective reward function that accounts for factors such as the physical plausibility of generated CIFs, thereby improving structural quality. Experimental results demonstrate that CatalytOne achieves strong performance on both property prediction and inverse design tasks.

</details>

## Biochemistry

### [Targeting the methionine cycle to inhibit Hepatitis B virus replication](https://www.biorxiv.org/content/10.64898/2026.12.14.773633v1)
*Shi, X.; Pilley, S. E.; Esparza, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.14.773633 v1 · relevance 0.10

- **In one sentence**: In HBV-replicating HepG2-derived UP7-4 cells, the MAT2A inhibitor AG-270 and methionine restriction both reduced viral DNA, pregenomic RNA and HBeAg at non-toxic concentrations, with metabolomics pointing to purine and phosphatidylcholine precursors as affected resources.
- **In plain words**: Chronic hepatitis B is a long-lasting liver infection that affects roughly 254 million people, and current drugs do not clear it in most cases. This study asks whether the virus depends on the cell's methionine metabolism, a chain of chemical reactions that makes a molecule called SAM. The authors blocked the enzyme MAT2A with the drug AG-270, or cut methionine supply, in cultured liver cells that carry the virus, and found that viral replication dropped.
- **Why it matters**: It suggests a host-directed approach, targeting the cell's metabolism rather than the virus itself, which could matter for patients not helped by current drugs. The text notes that MAT2A inhibitors are already in clinical testing, but this is a cell-culture study, so whether it works in patients is unknown.
- **Background needed**: - Hepatitis B virus (HBV) copies its DNA through an RNA intermediate (pregenomic RNA) and releases a protein called HBeAg.
- Current treatments (nucleos(t)ide analogs) suppress replication but rarely cure chronic infection.
- Viruses borrow host metabolism to make building blocks such as nucleotides (for DNA/RNA), amino acids and lipids.
- Methionine is an amino acid; the enzyme MAT2A converts it into SAM (S-adenosylmethionine), a key methyl donor.
- HBx, a viral protein, raises MAT2A levels, which is the basis for testing this target.
- Hypoxanthine and inosine are purine precursors; CDP-choline and phosphoethanolamine feed the making of phosphatidylcholine, a membrane lipid.
- UP7-4 is a HepG2 liver cell line engineered to replicate HBV; results come from cell culture, not animals or patients. · level: research-level

<details><summary>Original abstract</summary>

Chronic Hepatitis B virus infection affects approximately 254 million individuals worldwide. Current treatments using nucleos(t)ide analogs are efficient in inhibiting viral replication, however these treatments are not effective against most cases of chronic infection. An alternative approach could be to target metabolism, as viruses rewire host metabolism to obtain nucleotides, amino acids and lipids required for replication. One potential metabolic target is the methionine cycle. The hepatitis B virus X protein (HBx) induces expression of MAT2A , the enzyme that converts methionine to SAM, suggesting that HBV upregulates methionine metabolism during infection, but it is not known whether this represents a targetable vulnerability. To directly test this, we used two approaches: 1. Inhibiting the conversion of methionine to SAM using the small-molecule MAT2A inhibitor AG-270; and 2. Methionine restriction. In UP7-4 cells (HBV replicating derivative from HepG2), AG-270 reduced the labeled SAM levels in a dose-dependent manner while maintaining methionine levels, suggesting on-target inhibition. Metabolomic profiling showed changes beyond SAM: hypoxanthine and inosine levels were reduced the most, whereas glycerophospholipid metabolism was the only pathway increased at both doses, with accumulation of CDP-choline and phosphoethanolamine. AG-270 reduced intracellular HBV DNA, preC/pgRNA, and HBeAg at concentrations that did not impair cell proliferation, and methionine restriction phenocopied these effects. Our findings reveal methionine metabolism as a requirement for HBV replication and suggest that MAT2A inhibition limits two resources the virus depends on, purine nucleotides and phosphatidylcholine synthesis. Because MAT2A inhibitors are already in clinical testing, targeting host methionine metabolism represents a potential therapeutic strategy against HBV.

</details>

### [Structural basis of a two-enzyme handoff during completion of target-primed reverse transcription](https://www.biorxiv.org/content/10.64898/2026.12.11.773296v1)
*Goswami, H. N.; Shneider, D. W.; Thawani, A.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.11.773296 v1 · relevance 0.06

- **In one sentence**: Cryo-EM and biochemical reconstitution of the R2 non-LTR retrotransposon show how a second copy of the same enzyme is recruited to cleave the opposite DNA strand and then switch into a polymerase state to complete target-primed reverse transcription.
- **In plain words**: Some mobile DNA elements copy themselves into new spots in a genome by using an RNA template to write DNA directly at the insertion site. This paper studies the R2 element in detail and reports how the process is finished: the first enzyme stays attached to the newly made DNA, while a second copy of the same enzyme is brought in to cut the other DNA strand and then reshape itself to copy the rest of the DNA.
- **Why it matters**: The authors describe the work as resolving a long-standing question about how this insertion step is completed, which matters for understanding how these elements move in genomes. Its wider relevance (for example to genome engineering tools) is not addressed in the text, so that link is uncertain.
- **Background needed**: - Retrotransposons are mobile genetic elements that copy themselves into new genome locations.
- Non-LTR retrotransposons like R2 insert using target-primed reverse transcription (TPRT): an RNA template is used to make DNA at the target site.
- Reverse transcriptase is the enzyme domain that builds DNA from an RNA or DNA template; a nuclease cuts DNA strands.
- Cryo-EM is an imaging method that determines 3D structures of molecules frozen in thin ice.
- The "handoff" means one enzyme copy hands the job to a second copy, with each taking a different role. · level: research-level

<details><summary>Original abstract</summary>

Genome insertion by non-LTR retrotransposons requires conversion of an RNA-templated first-strand intermediate into a completed double-stranded DNA insertion while preserving the partially integrated product, but how this transition is achieved has remained unresolved. Here, using the R2 retrotransposon, we capture the structural pathway that completes TPRT and reveal an asymmetric two-enzyme handoff. Cryo-EM structures show that the initiating R2 enzyme remains anchored to the first-strand cDNA, while remodeling of the bound 3' UTR RNA exposes a surface that recruits a second R2 enzyme to the opposite side of the target DNA. The recruited enzyme first provides the nuclease active site for opposite-strand cleavage, with inter-enzyme geometry specifying the cleavage position. Following cleavage, the recruited enzyme undergoes a large-scale reorganization that repositions its reverse-transcriptase domain for complementary-strand synthesis. Biochemical reconstitution further shows that R2 retrotransposon itself provides the polymerase activity and that processing of the post-cleavage intermediate licenses entry into the synthesis state. Together, these findings resolve a long-standing problem in retrotransposon biology by defining the structural mechanism of TPRT completion. They further reveal how a compact molecular machine expands its catalytic repertoire by repurposing a second copy of the same multifunctional enzyme across distinct nuclease and polymerase states.

</details>

## Pharmacology and drug discovery

### [MedChemBench: Evaluating complex multimodal reasoning in medicinal chemistry](https://www.biorxiv.org/content/10.64898/2026.12.10.773103v1)
*Li, J.; Ho, A.; Shringarpure, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.10.773103 v1 · relevance 0.08

- **In one sentence**: MedChemBench is a retrospective multimodal benchmark of 99 medicinal chemistry problems, drawn from published papers and patents, that tests whether AI models can reason over molecular structures, assay data, and drug-development decisions, graded by deterministic checks and rubrics.
- **In plain words**: Drug discovery often stalls on chemistry decisions: which molecule to make next, and why. This paper builds a test of 99 such problems, each based on a real case from recent papers or patents, where the AI gets a story, molecular drawings, experiment results, tables, and plots, then must answer a question. The reported headline is that the best model averaged 83.83%, and at a fixed lower-effort setting that all eleven models were run at, scores ranged from 35.02% to 83.33%.
- **Why it matters**: If AI models can reliably work through this kind of multi-step, image-and-data reasoning, they could help speed up a step the text calls a primary bottleneck in drug discovery. The text does not show how these scores relate to real-world drug outcomes or to expert chemist performance, so the practical value remains unclear.
- **Background needed**: - Medicinal chemistry: designing and modifying small molecules so they work as safe, effective drugs.
- Benchmark: a standardized set of test problems used to compare AI models.
- Multimodal: involving more than one type of input, here text, chemical structure drawings, tables, plots, and protein-ligand images.
- Stereochemistry: the 3D arrangement of atoms in a molecule, which can change its activity.
- Assay: a lab test measuring how a compound behaves biologically.
- Deterministic vs rubric grading: exact automatic checking versus scoring against a list of criteria.
- Effort setting (e.g., "xhigh"): how much compute or reasoning time a model is allowed; the text does not define the exact levels.
- The text names a model "GPT-6 Astra" and gives no further detail on it; treat the model name and its scores as reported by the authors only. · level: research-level

<details><summary>Original abstract</summary>

Medicinal chemistry involves the design, synthesis, and optimization of chemical compounds to create safe and effective therapeutics, and serves as a cornerstone of modern drug development. It is naturally an interdisciplinary field, involving the synthesis of the biological, chemical, computational, translational, and medical sciences. While artificial intelligence systems have recently begun to accelerate certain components of medicinal chemistry, it remains a primary bottleneck in the modern drug discovery process. Here we introduce MedChemBench (MCB), a retrospective multimodal benchmark comprising 99 medicinal chemistry problems based on cases reported in recent papers and patents. MCB evaluates how models combine molecular and experimental evidence to reason through decisions encountered in medicinal chemistry programs. Generally, each task presents the model with a scientific narrative describing the biological background and context of a drug development task, a description of initial candidate compounds alongside molecular structures, followed by a description of follow-up experiments and their results (e.g., alternative molecular structures, tables of assay results, plots, protein-ligand views), and a task to be completed. MCB tasks evaluate models' abilities to reconstruct and assemble complex molecular structures, reason about stereochemistry and molecular conformation, integrate multimodal evidence, perform mechanistic inference and quantitative prediction, and make decisions under multiple competing constraints. MCB utilizes a combination of deterministic grading and rubric-based grading to evaluate precise molecular graph reconstruction, numerical prediction, as well as scientific reasoning. The highest mean score was 83.83%, achieved by GPT-6 Astra at max effort. At xhigh effort, a setting evaluated for all eleven models, scores ranged from 35.02% to 83.33%. MCB therefore measures an emerging and promising capability of frontier models to assist in the drug development process.

</details>

### [Modeling cefepime pharmacokinetics across species of various sizes](https://www.biorxiv.org/content/10.64898/2026.12.11.773469v1)
*Pais, G.; Christensen, C.; Morales, R. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.11.773469 v1 · relevance 0.07

- **In one sentence**: Analysis of previously published cefepime pharmacokinetic data from rats, pediatric and adult patients, and horses, estimating the allometric exponent for clearance (0.65, R² = 0.90) across species of very different body size.
- **In plain words**: This paper asks how fast the body clears the antibiotic cefepime, and whether that rate follows a predictable pattern as animal size changes. The authors reused existing drug-level data from rats, children, adults, and horses, fitted a model to each group, and checked how clearance scales with body weight. They found a scaling exponent of 0.65, close to the commonly used two-thirds rule and below the three-quarters rule.
- **Why it matters**: Scaling rules like these help researchers carry dose information from lab animals and animals like horses to people, which matters for dosing and for drugs that are hard to measure directly in certain tissues. The study is limited to one drug and four species, so it supports the scaling approach for cefepime rather than settling the general rule across all drugs.
- **Background needed**: - Pharmacokinetics (PK): the study of how a drug is absorbed, spread, and cleared by the body over time.
- Clearance (CL): the volume of blood effectively emptied of drug per hour; higher means the body removes the drug faster.
- Cephalosporin: a class of beta-lactam antibiotics; cefepime is a fourth-generation member used against serious Gram-negative bacterial infections.
- Compartmental model: a simplified mathematical model that treats the body as linked pools between which drug moves.
- Post hoc estimate: an individual's parameter value estimated after the fact from their own measured drug levels.
- Allometric scaling: the idea that many physiological rates change with body size following a power law, weight raised to a fractional exponent (commonly 2/3 or 3/4).
- Log-transformation and linear regression: taking logarithms turns a power law into a straight line, whose slope gives the exponent.
- R²: a measure from 0 to 1 of how well the straight line fits the data. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: Cefepime is a fourth generation cephalosporin widely used to treat serious Gram-negative infections in humans and animals. Understanding interspecies pharmacokinetic (PK) relationships is essential for translational bridging, dose extrapolation, and predicting drug exposure at difficult-to-access physiological sites. This study aimed to empirically determine the allometric exponent governing cefepime clearance across rats, pediatric and adult patients, and horses. METHODS: Previously published cefepime PK data generated by our group in rats and humans and horse data from the literature were analyzed. Structurally identical compartmental models without allometric scaling were fitted separately for each species to estimate individual post-hoc clearance (CL) values. Additional analyses evaluated clearance normalized to the weighted mean body weight of the species, and to 70 kg. Individual clearances and body weights were log- transformed, and linear regression was used to estimate the allometric exponent. Model fit was assessed using the coefficient of determination (R2). RESULTS: Mean individual post hoc cefepime clearance rates were 0.29, 3.1, 8.58, and 35.7 L/h in rats, pediatric patients, adults, and horses, respectively. Corresponding weight-normalized clearances were 0.94, 0.28, 0.10, and 0.07 L/h/kg in non-allometrically scaled analyses. Allometrically scaled clearance values were similar to those obtained without scaling. The empirically derived clearance exponent was 0.65 (R2=0.90), closer to the conventional two-thirds power relationship (0.66) than the three-quarters relationship (0.75). CONCLUSION: These findings empirically support the use of an allometric exponent for scaling cefepime clearance across species.

</details>

## Computational and systems biology

### [Reconciling AI and X-ray with FoldXPro, repair it first](https://www.biorxiv.org/content/10.64898/2026.12.09.771872v1)
*de la Nuez, A.; van der Kant, R.; Rousseau, F. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771872 v1 · relevance 0.16

- **In one sentence**: The paper reports that AlphaFold-3 and Boltz-2 predicted protein structures are overly uniform in local bond geometry compared with ultra-high-resolution X-ray structures, and introduces FoldXPro, a FoldX update that repairs backbone and side-chain geometry using X-ray-derived backbone fragments to improve stability (ΔΔG) predictions.
- **In plain words**: AI tools can now predict the 3D shape of proteins very accurately, but this paper finds that their predicted shapes are too tidy: the small natural wiggles in bond lengths and angles seen in very sharp X-ray structures are largely missing. The authors built a software update, FoldXPro, that gently relaxes the backbone using flexibility patterns taken from real X-ray structures, then optimizes side chains. This makes the models more realistic and improves estimates of how mutations change protein stability, bringing AI-based results closer to those from experimental structures.
- **Why it matters**: Predicted protein structures are increasingly used for drug design and protein engineering, so small geometric errors that affect stability calculations matter in practice. The paper shows a measurable benefit on a benchmark of 2,427 mutations in 122 proteins, though the text alone does not show how broadly the gains hold beyond that set.
- **Background needed**: - Protein structure: proteins are chains of amino acids folding into 3D shapes; the backbone is the main chain, and side chains stick out from it.
- X-ray crystallography: a lab method that infers atom positions from diffraction patterns; at atomic resolution (about 1 Å or better) it captures fine detail.
- Bond lengths and angles: the geometric measurements of how atoms are spaced and tilted; real structures show natural variation around ideal values.
- AlphaFold-3 and Boltz-2: AI models that predict protein structures from sequence.
- ΔΔG (delta delta G): the change in folding stability caused by a mutation; used to judge whether a mutation weakens or strengthens a protein.
- FoldX: an existing computational tool for estimating protein stability and repairing structures.
- Force-field energy: a scoring function that estimates how strained a molecular structure is. · level: research-level

<details><summary>Original abstract</summary>

Artificial intelligence has revolutionized protein structure prediction, generating models with accuracy approaching that of experimentally determined structures. Here, we show that these models are, paradoxically, too perfect when compared with X-ray structures determined at atomic resolution ([&le;]1 [A]). AlphaFold-3 and Boltz-2 models accurately reproduce average backbone geometries but exhibit substantially reduced variability in bond lengths and angles, a feature not captured by confidence scores or global accuracy measures. To overcome this limitation, we developed FoldXPro, a new version of the FoldX suite that incorporates local backbone movements using fragments derived from X-ray protein structures, with the regions to be repaired detected by a sequence-context-dependent torsional energy term (TorX). By combining backbone relaxation with side-chain optimization, FoldXPro partially restores the geometric variability observed in experimental structures, increasing their structural realism. It also improves predictions of mutation-induced stability changes ({Delta}{Delta}G) for both experimental and AI-generated structures, in a manually curated benchmark of 2,427 mutations in 122 proteins with X-ray structures and reliable experimental {Delta}{Delta}G values. Importantly, repairing AI-generated structures reduced prediction errors approaching the accuracy achieved using experimental structures. Our results demonstrate that structural repair with experimentally derived backbone flexibility improves the suitability of both experimental and AI-generated structures for energetic calculations and protein engineering, narrowing the gap between AI predictions and X-ray data. The algorithm is publicly available for academics under the name of FoldXPro at https://crg.eu.

</details>

### [Inferring spatially varying intercellular and intracellular signaling via hierarchical graph neural networks](https://www.biorxiv.org/content/10.64898/2026.12.11.773346v1)
*Li, Y.; Yu, Z.; Zhang, X. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773346 v1 · relevance 0.16

- **In one sentence**: HEISN is a hierarchical graph neural network that jointly infers spatially resolved cell-cell communication and gene regulatory networks from spatial transcriptomics data, with the two levels co-updating during training.
- **In plain words**: Cells in a tissue both send and receive chemical messages from their neighbors and run their own internal gene programs, and both shift depending on location. This paper presents HEISN, a computational tool that estimates these two layers together from maps of gene activity across tissue, rather than studying them separately or at coarse resolution. The authors report that it beat existing methods on simulated data and was applied to oral squamous cell carcinoma and Alzheimer's disease samples to show spatially organized patterns.
- **Why it matters**: Understanding how signals between cells connect to changes inside them could help explain tissue-level disease patterns, which is the motivation given. The text does not establish how well the disease findings hold up or how it compares beyond the simulated benchmark, so its wider value remains to be seen.
- **Background needed**: - Spatial transcriptomics: a method that measures which genes are active at many locations in a tissue slice.
- Cell-cell communication (CCC): signaling where one cell releases a molecule (ligand) that binds a receptor on a neighboring cell.
- Gene regulatory network (GRN): a map of which genes control which other genes inside a cell.
- Graph neural network: a machine-learning model that learns from data arranged as nodes (cells or spots) connected by edges (interactions).
- Hierarchical: the model has two linked levels, one for between-cell signaling and one for within-cell regulation.
- Simulated data: artificial datasets with known answers, used to test methods before real use. · level: research-level

<details><summary>Original abstract</summary>

Cellular behavior in tissue microenvironments arises from tightly coupled extracellular signaling and intracellular gene regulation that vary across space. Jointly considering these spatially varying processes is essential for capturing the signaling-regulatory mechanisms, whereas existing methods treat them in isolation or at coarse resolution, obscuring the origins of transcriptional responses and limiting the characterization of microenvironment-driven heterogeneity. Here, we introduce HEISN (Hierarchical Extracellular-Intracellular Signaling Network), enabling jointly inferring single-cell or spot-level cell-cell communication (CCC) and gene regulatory networks (GRNs) from spatial transcriptomics data. HEISN integrates intracellular regulatory graphs with intercellular ligand-receptor signaling graphs, enabling these two levels of signaling and regulation to dynamically interact and co-update during model training. On simulated data, HEISN outperforms existing methods in accuracy and robustness. Applications to oral squamous cell carcinoma and Alzheimer's disease reveal spatially organized cellular activity patterns and disease-associated changes, highlighting heterogeneous signaling and regulatory programs across disease contexts.

</details>

## Neuroscience

### [Uncued rewards prevent cortical plasticity during learning through local serotonin signaling](https://www.biorxiv.org/content/10.64898/2026.12.11.773326v1)
*Ray, A.; Li, Q.; Christian, J. A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.11.773326 v1 · relevance 0.12

- **In one sentence**: In mice learning a whisker-based stimulus-reward association task, adding uncued rewards blocked thalamocortical synaptic strengthening in primary sensory cortex, and local serotonin depletion restored it.
- **In plain words**: The study asks how the brain decides whether a sensory cue really causes a reward. Mice learned to link a whisker stimulus with water; when extra rewards arrived at random, the cue-linked strengthening of connections in the sensory cortex disappeared and learning failed. Removing serotonin fibers locally in that cortical area brought the strengthening back during these random-reward conditions.
- **Why it matters**: It links a learning signal (serotonin, which is tied to uncertainty) to the physical strengthening of specific connections in cortex, suggesting a mechanism for how unreliable cues are kept from being credited with outcomes. The summary alone does not show how far the finding generalizes beyond this task and mouse model.
- **Background needed**: - Cortex: the outer layer of the brain where sensory information is processed; primary sensory cortex here handles whisker input.
- Thalamocortical inputs: connections carrying sensory signals from the thalamus (a relay hub) into cortex.
- Synaptic plasticity: the strengthening or weakening of connections between neurons, thought to underlie learning.
- Dendrites (layer 1): branching input regions of neurons where many connections land.
- Causal inference: working out whether one event actually produces another, rather than just co-occurring.
- Serotonin: a brain chemical signal involved in mood, reward and responses to uncertainty; here it was reduced by removing local fibers.
- Anticipatory licking: mice licking a water spout before reward arrives, used as a sign they learned the cue. · level: research-level

<details><summary>Original abstract</summary>

Causal inference is an important function of intelligent systems, implemented by cortical circuitry in the mammalian brain. We investigated how stimulus-reward contingencies modulate input- and target-specific synaptic plasticity in mice learning a whisker-dependent sensory association task (Sensory Association Training; SAT), a form of causal inference learning. When the sensory stimulus perfectly predicted water reward during SAT, thalamocortical inputs onto the layer 1 (L1) dendrites of L2/3 pyramidal neurons in primary sensory cortex strengthened and mice developed strong anticipatory licking to the predictive stimulus. Addition of uncued rewards during training (all-reward SAT; AR-SAT) abolished learning and prevented thalamocortical plasticity. Uncued rewards create uncertainty about causal interactions, and uncertainty has been linked to increased serotonin. Accordingly, local depletion of serotonin fibers in S1BF was sufficient to restore training-related thalamocortical plasticity during AR-SAT. Thus, during conditions where sensory cues are unreliable predictors of reward outcome, serotonin signaling prevents cortical circuit plasticity. These data indicate that serotonin signaling during uncued rewards may be critical in suppressing causal attribution to unreliable sensory cues.

</details>

### [Sleep spindles organise transient high-entropy cortical states that support human memory consolidation.](https://www.biorxiv.org/content/10.64898/2026.12.10.773146v1)
*Chatburn, A.; Caldwell, H. B.; Lushington, K. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.10.773146 v1 · relevance 0.07

- **In one sentence**: In 26 participants who napped between immediate and delayed associative-memory tests, sleep spindles were linked to a post-spindle rise in aperiodic (non-rhythmic) cortical activity, which tracked Shannon entropy, memory outcomes and evoked brain potentials.
- **In plain words**: This study asks whether the background, non-rhythmic part of brain activity during sleep helps explain how a nap supports memory, beyond the familiar rhythmic bursts called sleep spindles. Twenty-six volunteers learned word-pair associations, took a 120-minute afternoon nap, and were tested again later. The authors report that brain activity became more irregular and less predictable just after spindles, and that this change was associated with memory performance and with certain brain responses.
- **Why it matters**: It suggests that a measure often treated as noise may carry information about sleep-related memory consolidation, which could matter for how sleep studies are designed and analysed. The abstract does not establish causation, and the small sample (26 participants) and the authors' own concern about replicability mean the findings need independent confirmation.
- **Background needed**: - Sleep spindles: short bursts of rhythmic brain activity during light non-REM sleep (stage 2), thought to help memory consolidation.
- Aperiodic activity: the non-rhythmic, 1/f-like background of the brain's electrical signal; often summarised by a slope or offset, and read as a rough index of neuronal excitability (how readily neurons fire).
- Shannon entropy: a measure of how unpredictable or varied a signal is; higher values mean more disorder or variety.
- Evoked potentials: averaged electrical responses recorded after a stimulus, used here as markers of attention, schema fit and recollection.
- Replicability: whether a finding reappears when other researchers repeat the study. · level: research-level

<details><summary>Original abstract</summary>

While it is established that NREM oscillatory activity supports memory consolidation, the role of aperiodic activity in sleep-based memory consolidation is unclear. Relatedly, recent works have highlighted issues with the replicability of findings linking oscillatory features of NREM sleep with episodic memory. Here, we link sleep spindle-locked aperiodic activity with Shannon entropy, memory outcomes and task-evoked potentials. Twenty-six participants (23F; median age = 21) completed an associative memory task, with immediate and delayed recognition tests either side of a 120-minute afternoon nap. Sleep spindles were detected from NREM stage 2 sleep. Aperiodic activity was sampled before, during and after detected spindles. We revealed that sleep spindles modulate aperiodic activity, whereby there is an increase in neuronal excitability post spindle events. This increase in excitability was strongly associated with increases in Shannon Entropy and was predictive of both behavioural memory outcomes and evoked potentials related to attention, schema-conformance and episodic recollection. Collectively, these results highlight the importance of considering aperiodic activity in understanding the effects of sleep on human memory consolidation.

</details>

## Genetics and genomics

### [Survivorship bias in single-cell CRISPR perturbation studies](https://www.biorxiv.org/content/10.64898/2026.12.13.773773v1)
*Tran, T. H. L.; Nguyen, T. V.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773773 v1 · relevance 0.11

- **In one sentence**: Single-cell CRISPR interference screens profile only the cells that survive knockdown of essential genes, and this paper quantifies how that survivorship bias inflates or distorts reported transcriptional responses and dose-response "buffering" labels.
- **In plain words**: Gene-silencing experiments read out how cells respond after a gene is switched down, but when that gene is needed for survival, the most strongly affected cells die or divide less before they are measured. This paper measures how much that filtering changes the results, using repeated screens in K562 and other cell lines. It finds that the apparent responses of essential genes are weaker at later time points, and that selection alone could explain a large share of the shift for the most essential genes.
- **Why it matters**: Many studies use these screens to map how cells respond to losing a gene, so a systematic under-estimate for essential genes affects how their effects and dose-response labels are interpreted. The authors recommend reporting cell depletion and a selection bound alongside each result, which would help separate true response from survivor effects.
- **Background needed**: - CRISPR interference (CRISPRi): a method that uses a guide RNA to reduce, rather than cut, the activity of a chosen gene.
- Single-cell readout: each cell's gene activity is measured by sequencing, typically several days after the perturbation.
- Essential gene: a gene a cell needs to grow or survive; knocking it down reduces cell division or kills cells.
- Survivorship bias: conclusions drawn only from the items that remain after a filtering process, here cells that survived to be captured.
- Knockdown: the degree to which a gene's expression is reduced; here reported as 76% falling to 63% between days 6 and 8.
- Buffering: a dose-response label for genes whose partial loss has less effect than expected; the paper finds these labels can partly reflect selection.
- K562: a widely used human leukaemia-derived cell line. · level: research-level

<details><summary>Original abstract</summary>

Background: Single-cell CRISPR interference screens profile cells several days after a gene has been silenced. When the target gene is required for growth, cells with the most complete knockdown divide less or die before capture. This study aimed to measure this survivorship bias and to bound its contribution to the reported responses of essential genes. Results: In K562 cells screened with identical guides at day 6 and day 8, the downstream transcriptional response of the most essential quartile of genes at day 8 was 0.68 times its day 6 magnitude (95% confidence interval 0.64 to 0.74), compared with 0.91 for the least essential quartile. Their on-target knockdown fell from 76% to 63%, and a timecourse harvested on a single day reproduced this weakening in surviving cells. A trimming bound showed that, for the most essential genes, selective survival alone could explain a median of 13% to 99% of the transcriptional shift in five of seven screens across six cell lines, compared with 0% for non-essential genes. Genes labelled buffered by three dose-response methods showed a larger decrease in on-target knockdown between timepoints than other genes with the same essentiality. In a 24-hour drug atlas, cell numbers did not track independent viability measurements. Conclusions: Because single-cell CRISPR interference screens profile the cells that survive, they underestimate the downstream transcriptional responses of essential genes, and part of the dose-response labels assigned to these genes can reflect selection. Reporting cell depletion and a selection bound for each perturbation would separate response from selection.

</details>

### [Transposable elements alter the variability rather than the mean of adjacent gene expression in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.11.773359v1)
*Guo, R.; Shukla, H. G.; Lee, G. Y.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773359 v1 · relevance 0.10

- **In one sentence**: Using single-nucleus transcriptomes from Drosophila adult tissues, the authors report that genes near transposable elements show higher cell-to-cell expression noise without lower mean expression, and that this effect is stronger for RNA-based and younger TEs.
- **In plain words**: Transposable elements are pieces of DNA that can copy themselves around a genome, so cells usually switch them off with chemical tags that make the surrounding DNA tightly packed. These tags can spill over into nearby genes, but earlier studies found that those genes are not typically expressed at lower levels. This paper asks whether the cost instead shows up as genes becoming less consistent from cell to cell, and it reports that genes near these elements do show more variability in activity, without a drop in average activity.
- **Why it matters**: It offers a possible explanation for why spreading silencing tags can harm fitness even when average gene activity looks unchanged, and it suggests that natural selection may act on gene-to-gene consistency. The text does not directly measure fitness or cell-level outcomes, so the link to fitness remains a hypothesis supported by the patterns described.
- **Background needed**: - Transposable elements (TEs): DNA sequences that can copy or move within a genome, often called genomic parasites.
- Epigenetic silencing: switching genes or elements off using chemical marks on DNA or its packaging proteins, without changing the DNA sequence.
- Heterochromatin: tightly packed, mostly inactive DNA; marks here can spread into neighbouring regions.
- Gene expression: how actively a gene is turned into its product; "mean" is the average level, "noise" is how much it varies between individual cells.
- Single-nucleus transcriptomics: measuring which genes are active in each individual cell nucleus, here using the Fly Cell Atlas.
- Selection: the process by which traits that reduce fitness are removed over generations; the paper argues young TEs show signs of this against increased noise. · level: research-level

<details><summary>Original abstract</summary>

Transposable elements (TEs) are widespread genomic parasites whose activity is commonly suppressed by host-directed enrichment of repressive epigenetic marks. While this epigenetic silencing prevents TE replication, repressive marks at silenced TEs frequently spread into adjacent sequences, impairing host fitness across diverse organisms. Intriguingly, studies have found no consistent reduction in the expression level of genes near silenced TEs, raising the question of where the fitness cost of this inadvertent spreading of repressive marks originates. Because the spreading of the same repressive marks from constitutive heterochromatin is known to be stochastic and differs between cells, we hypothesized that this TE-mediated effect instead increases cell-to-cell variability in the expression (expression noise) of adjacent genes, thereby impairing host fitness. Using single-nucleus transcriptomic data from Drosophila adult tissues in the Fly Cell Atlas, we compared the expression mean and noise of genes near and far from TEs. Consistent with bulk-transcriptomic studies, TEs were not associated with reduced mean expression. In contrast, genes near TEs consistently showed higher expression noise across tissues and cell types. This effect was stronger for RNA-based TEs known to induce more extensive spreading of repressive marks, suggesting an epigenetic origin. Moreover, evolutionarily young TEs were associated with larger increases in the expression noise of neighboring genes, indicating selection against TE-mediated increases in expression noise. Together, our findings suggest that TE-associated epigenetic effects may destabilize nearby gene expression without reducing its mean, highlighting increased expression noise as an underappreciated consequence of TE insertions and a potential target of selection.

</details>

## Cell and molecular biology

### [Systemic Pathologies Induce a Distinct Quiescent State in Tissue-Resident Stem Cells](https://www.biorxiv.org/content/10.64898/2026.12.13.773647v1)
*Gayraud-Morel, B.; Di Girolamo, D.; Murolo, M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.13.773647 v1 · relevance 0.16

- **In one sentence**: Influenza infection and non-metastatic tumors push skeletal muscle, fibro-adipogenic, and neural stem cells into a pathology-associated quiescent state (GPath) in which cells fail to proceed efficiently into S phase, with the block linked to STAT3/SMAD signaling, TNF, and altered chromatin accessibility.
- **In plain words**: Stem cells normally rest in a dormant state and wake up when the body needs repair. This paper reports that illness far from the affected tissue, such as a flu infection or a tumor elsewhere in the body, leaves resting stem cells in muscle and brain in an altered resting state. In muscle stem cells, the cells appear to be held back just before they copy their DNA, so they do not divide as readily.
- **Why it matters**: It suggests that whole-body disease can reduce the body's capacity to repair tissue, which may matter for muscle loss in illness and cancer. The text does not show whether this happens in people or whether blocking the signals would restore repair, so those links remain open.
- **Background needed**: - Quiescence: a reversible resting state in which cells stop dividing but can re-enter the cell cycle.
- Cell cycle and S phase: the sequence of steps a cell goes through to divide; S phase is when DNA is copied.
- Stem cell compartments: groups of stem cells in a tissue, here muscle stem cells (MuSCs), fibro-adipogenic progenitors (FAPs), and neural stem cells (NSCs).
- Markers used: EdU (a label for cells copying DNA), Ki67 (a marker of cells actively dividing), and phospho-RB (a signal of cell-cycle progression).
- STAT3 and SMAD: intracellular signaling pathways that transmit messages from outside the cell.
- TNF: an inflammatory cytokine, a signaling protein released during immune responses.
- Chromatin accessibility: how open or packed DNA is, which affects gene activity.
- Myofibre atrophy: shrinking of muscle fibres. · level: research-level

<details><summary>Original abstract</summary>

Cellular quiescence is fundamental across organisms, but how systemic pathologies alter quiescent stem cells in distal tissues remains poorly understood. Here, influenza virus infection and non-metastatic tumors induce a distinct pathology-associated quiescent state (GPath) in skeletal muscle stem cells (MuSCs), fibro-adipogenic progenitors (FAPs), and neural stem cells (NSCs). Unlike canonical quiescence, GPath cells downregulate multiple quiescence regulators yet fail to progress efficiently into the cell cycle; they instead display reduced cell size, diminished metabolic activity, extracellular matrix disruption, and an immune-associated signature. In MuSCs, timed EdU incorporation, Ki67 kinetics, phospho-RB accumulation, and live imaging place the dominant defect before S-phase, revealing a mechanistic uncoupling between activation licensing, early events marking quiescence exit, and proliferative execution where commitment to productive cell-cycle progression follows through early G1 into S phase. This execution block is enforced by coordinated STAT3- and SMAD-dependent inhibitory signaling and accompanied by altered chromatin accessibility. Elevated inflammatory cytokines, including TNF, partially reproduce the phenotype, while reducing myofibre atrophy through soluble activin receptor type IIB signaling attenuates GPath features. These findings establish GPath as a pathology-induced state in which systemic inflammatory disease selectively restrains proliferative execution across tissue-resident stem cell compartments, identifying a mechanism by which distal pathology regulates regenerative competence.

</details>

### [Human pluripotent stem cells are selectively vulnerable to mesendoderm gene activation](https://www.biorxiv.org/content/10.64898/2026.12.09.769791v1)
*Zhang, N.; Torre, D.; Cizin, D. M. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.09.769791 v1 · relevance 0.13

- **In one sentence**: A CRISPRi Perturb-seq screen of 1,983 transcription factors and chromatin regulators in human pluripotent stem cells and during definitive endoderm differentiation identifies SOX4 and SOX11 as restrictors of an endoderm gene module, and shows that mesendoderm genes are derepressed more often than neuroectoderm genes across 230 published perturbations.
- **In plain words**: Stem cells that can become any tissue in the body keep genes for later tissue types switched off, but ready to switch on. This paper asks whether that switch-off is equally firm for all tissue types. The authors knocked down about 2,000 gene regulators one at a time and watched the effects on gene activity, and found that two genes, SOX4 and SOX11, help keep endoderm-type genes quiet while supporting neural-type genes.
- **Why it matters**: The finding that stem cells are more easily pushed toward mesendoderm-type gene activity than toward neural-type activity could matter for how stem cell lines are maintained and directed into specific cell types. The text reports this pattern across the authors' screen and 230 published perturbations, but the link to broader biology is proposed rather than shown, so its significance is still open.
- **Background needed**: - Pluripotent stem cells (hPSCs): cells that can form many cell types, used widely in research.
- Definitive endoderm and mesendoderm: early embryonic germ-layer states that give rise to gut and related organs; neuroectoderm gives rise to nervous system tissue.
- Transcription factors: proteins that switch genes on or off.
- CRISPRi: a method that uses modified CRISPR to silence a gene without cutting DNA.
- Perturb-seq: pairing gene knockdowns with single-cell RNA sequencing to read out each cell's gene activity.
- Polycomb and CoREST: protein complexes that help keep genes repressed.
- SOX4/SOX11: related transcription factors; SOX17 and NANOG are markers of endoderm and pluripotency, respectively. · level: research-level

<details><summary>Original abstract</summary>

Human pluripotent stem cells (hPSCs) keep developmental genes restrained yet poised for activation. Whether this restraint is equally robust across lineages remains unclear. We performed CRISPRi Perturb-seq to investigate 1,983 transcription factors and chromatin regulators across pluripotency and definitive endoderm differentiation. Diverse perturbations converged on an endoderm gene module during differentiation, with SOX4 and SOX11 among its strongest restrictors. In hPSCs, combined SOX4/11 loss activated mesendoderm genes while reducing neuroectoderm expression, with approximately one quarter of double-knockout cells coexpressing NANOG and SOX17 proteins versus <1% of controls. We propose that SOX4/11 support neural-associated transcription while suppressing mesendoderm genes, in part by sustaining Polycomb and CoREST expression. More broadly, across 230 published hPSC perturbations, mesendoderm genes were upregulated significantly more frequently than neuroectoderm genes, often without coordinated downregulation of pluripotency genes. Thus, developmental gene programs in hPSCs respond asymmetrically to regulatory perturbations, with the pluripotent state selectively vulnerable to mesendoderm derepression.

</details>

## Immunology and microbiology

### [Magnitude, dynamics, and correlates of the humoral immune response to Shigella infection in Zambian children under 5 years of age](https://www.biorxiv.org/content/10.64898/2026.12.08.772197v1)
*Miti, S.; Siziya, S.; Chilengi, R. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.08.772197 v1 · relevance 0.10

- **In one sentence**: A longitudinal study of antibody responses (IgG, IgA, and serum bactericidal activity) after natural Shigella infection in Zambian children under five, with time-by-correlate analyses of bacterial burden and stool inflammation markers.
- **In plain words**: Shigella is a bacterium that causes severe diarrhea and deaths in young children in poorer countries. This study followed children in Ndola, Zambia, who had Shigella infections, and measured their blood antibodies at the start of illness and again at 4 and 12 weeks. The antibody responses were uneven and generally modest, with IgG responses clearer than IgA responses.
- **Why it matters**: Natural infection data from African children are scarce, and this gives a benchmark against which candidate Shigella vaccines could be judged in high-burden settings. The link between stronger anti-IpaB responses and higher bacterial burden and intestinal inflammation is an association and does not show cause, so its meaning for protection is unclear from this text alone.
- **Background needed**: - Shigella: a gut bacterium causing bloody diarrhea (shigellosis); a leading killer of young children in low- and middle-income countries.
- Antibodies (IgG, IgA): immune proteins in blood. IgG is the main long-lasting type; IgA is common in mucosal and gut immunity.
- ELISA: a lab test that measures how much of a specific antibody is present in a blood sample ("titer").
- Antigens named: LPS (a sugar-based outer coating of the bacterium, differing by strain such as S. flexneri 2a, 6, and S. sonnei), and IpaB (a protein the bacterium uses to invade gut cells).
- Four-fold rise: a common threshold for a meaningful antibody increase between samples.
- Serum bactericidal activity (SBA): a test of whether antibodies in serum can kill the bacterium in the lab.
- Linear mixed-effects models: statistics that track repeated measurements in the same people over time.
- LAMP: a rapid DNA-based test used to diagnose Shigella (ipaH gene target).
- PTX3: an inflammation marker measured in stool. · level: research-level

<details><summary>Original abstract</summary>

Background: Shigella is a leading cause of moderate-to-severe diarrhea and related deaths among young children in low- and middle-income countries (LMICs). Yet longitudinal data describing antibody responses after naturally acquired infection in African children remain limited. To inform candidate vaccine evaluation in these settings, we characterized the magnitude, dynamics, functional activity, and correlates of humoral responses following Shigella infection in Zambian children under five years of age. Methods: This immunological study was nested within hospital-based surveillance for diarrhoeal disease in Ndola, Zambia. Children with ipaH LAMP-defined shigellosis were followed from the acute phase to 4 and 12 weeks. Plasma IgG and IgA against S. flexneri 2a, S. flexneri 6, and S. sonnei LPS and IpaB were measured by ELISA. Longitudinal changes in log10-transformed titers were assessed using linear mixed-effects models. Prespecified demographic, clinical, microbiological, and inflammatory correlates were examined using time-by-correlate interactions. Serum bactericidal activity (SBA) was assessed in selected LPS-IgG responders. Results: Among 186 children with LAMP-defined shigellosis, 82 contributed acute-phase antibody measurements; 55 and 45 had measurements at 4 and 12 weeks, respectively. IgG responses differed by antigen. Anti-SF6 IgG increased significantly at 4 and 12 weeks, while anti-IpaB IgG showed the largest rise and was significantly higher at 12 weeks. Four-fold responses at 12 weeks were heterogeneous and most frequent for IpaB. In contrast, systemic IgA responses were limited, with little evidence of sustained convalescent increases. The strongest correlates of IgG response were observed for IpaB: longitudinal trajectories differed by bacterial burden (time x CT p=0.010) and stool PTX3 (p=0.006). Functional responses were much less frequent than LPS-binding IgG responses (4/15; 16%). Conclusions: Natural Shigella infection in young Zambian children elicited heterogeneous and generally modest systemic antibody responses. IgG responses were more evident than IgA responses, and stronger anti-IpaB responses were associated with greater bacterial burden and intestinal inflammation. These findings provide a natural-infection benchmark for evaluating immune responses elicited by candidate Shigella vaccines in young children in high-burden settings.

</details>

### [Quantitative dissection of feeding responses to microbial metabolites in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.13.773764v1)
*Sajjadian, A.; Porter, R.; O'Brien, L. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.13.773764 v1 · relevance 0.10

- **In one sentence**: The paper introduces FRASSAY, a high-throughput assay measuring food preference and consumption volume in individual Drosophila, and uses it to show that gut microbiome state and age differentially shape feeding responses to microbe-derived organic acids.
- **In plain words**: Gut microbes break down food into chemicals that may affect what animals choose to eat, but how much this matters for eating decisions is not well understood. The researchers built a test that tracks, one fruit fly at a time, both which of several acids a fly prefers and how much it drinks overall. They found that flies favored lactic acid over short-chain fatty acids, and that removing gut microbes with antibiotics mainly increased how much flies ate while leaving their preferences largely intact.
- **Why it matters**: The work suggests that how much an animal eats and what it prefers are controlled separately, and that the gut microbial community may be part of that control. It is a fruit fly study, so any link to human eating behavior is an open question the text does not address.
- **Background needed**: - Drosophila melanogaster: the common fruit fly, a standard model organism in biology.
- Gut microbiome: the community of bacteria and other microbes living in the gut.
- Microbial metabolites: small chemicals microbes produce when they process food.
- Organic acids: simple carbon-based acids; lactic acid is one, and short-chain fatty acids are a related family produced by gut bacteria.
- Taste preference vs. consumption volume: preference is which food is chosen, volume is how much is eaten.
- Antibiotic depletion: using antibiotics to reduce or remove microbes, used here to test the microbiome's role.
- Age cohorts: groups of flies of the same age, compared across the lifespan. · level: intermediate

<details><summary>Original abstract</summary>

The gut microbiome transforms dietary inputs into metabolites that can influence host physiology and behavior, yet its role in shaping feeding decisions remains unclear. Here, we develop FRASSAY, a high-throughput assay that simultaneously quantifies food preference and consumption volume in individual Drosophila melanogaster, and use it to investigate feeding responses to microbe-derived organic acids. We find that flies distinguish among these compounds, exhibiting a structured preference hierarchy in which lactic acid is generally preferred over short-chain fatty acids. Antibiotic-mediated microbiome depletion substantially increased consumption volume while largely preserving relative taste preferences. Across the lifespan, feeding volume declined markedly with age, whereas taste preferences changed more modestly. These behavioral changes accompanied shifts in microbiome composition, and single-fly measurements within age cohorts revealed associations between microbial community composition and preference for specific metabolites. Together, these findings demonstrate that feeding preference and consumption volume are distinct behavioral responses differentially influenced by microbiome state. More broadly, they suggest that feeding decisions reflect not only the nutritional properties of available food but also the microbial communities residing within the host.

</details>

## Cancer biology

### [The human neutrophil peptide 1 (HNP-1) supports an immune checkpoint therapy-responsive melanoma microenvironment through monocyte activation and tertiary lymphoid structure-associated signalling](https://www.biorxiv.org/content/10.64898/2026.12.11.772579v1)
*Adyns, L.; Gouwy, M.; Berghmans, E. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.11.772579 v1 · relevance 0.05

- **In one sentence**: In melanoma cell and immune cell co-cultures, the neutrophil-derived peptide HNP-1 triggered inflammatory cytokine release and transcriptional activation of monocytes, with a trend toward higher DEFA1 levels in immunotherapy responders in public datasets.
- **In plain words**: Immunotherapy drugs that release the brakes on the immune system work for only some melanoma patients, so doctors want biomarkers that predict who will respond. This study looked at a small immune-related peptide called HNP-1, made by a type of white blood cell, and asked whether it helps immune cells fight melanoma. In laboratory mixtures of melanoma cells and blood immune cells, HNP-1 was linked to more inflammatory signalling, and it appeared to act mainly on a type of monocyte (a white blood cell) rather than directly on natural killer cells.
- **Why it matters**: It offers mechanistic support for HNPs as candidate predictors of response to checkpoint immunotherapy in melanoma, which may matter for patient selection. The text itself says the findings need validation in prospective clinical cohorts, and the responder difference was described only as a "consistent trend," so clinical value is not yet established.
- **Background needed**: - Immune checkpoint inhibitors (ICIs): drugs that block signals that switch off immune attacks on tumours.
- Melanoma: a skin cancer; metastatic means it has spread.
- HNPs (human neutrophil peptides): small antimicrobial proteins released by neutrophils, a common type of white blood cell; DEFA1 is the gene encoding HNP-1.
- PBMCs: peripheral blood mononuclear cells, a mixed set of immune cells taken from blood, used here in lab co-cultures.
- Monocytes and NK cells: immune cell types; monocytes are CD14-positive here, and NK (natural killer) cells kill abnormal cells.
- Cytokines and chemokines: signalling proteins that direct and amplify immune responses (e.g., IFN-γ, IL-1β, CXCL8).
- Tertiary lymphoid structures: clusters of immune cells that form inside tumours and are associated with better outcomes.
- Transcriptomics/RNA sequencing: measuring which genes are switched on or off in cells.
- The study is laboratory-based with public patient data; it does not test patients directly. · level: research-level

<details><summary>Original abstract</summary>

Introduction Human neutrophil peptides (HNPs), belonging to the -defensin family have recently emerged as potential biomarkers of response to immune checkpoint inhibitors (ICIs) in non-small cell lung cancer. Whether HNPs contribute to anti-tumour immunity and predict immunotherapy response in melanoma remains unclear.Methods Public datasets from patients with metastatic melanoma treated with ICIs were analysed for HNP expression. Functional effects of HNP-1 were investigated using melanoma (SK-MEL-28) and peripheral blood mononuclear cell (PBMC) co-cultures, cytokine profiling, cell sorting, RNA sequencing, and complementary analyses of purified monocytes and NK cells.Results Across independent melanoma datasets, DEFA1/HNP-1 expression showed a consistent trend towards higher levels in responders to ICI therapy. In melanoma-PBMC co-cultures, HNP-1 induced sustained secretion of CXCL8, IL-1{beta}, IL-17 and IFN-{gamma}, indicating enhanced inflammatory and anti tumour signalling. Transcriptomic profiling revealed broad immune activation characterized by upregulation of chemokines involved in recruitment of anti-tumoral leukocytes, increased expression of cytokines and cytotoxic effector genes, and induction of tertiary lymphoid structure-associated mediators (CXCL13, CCL19, LTA). Concurrently, melanoma cells downregulated tumour-promoting genes (EGF, ADAMTS16, BCL11A) and increased expression of apoptosis-associated caspases. Mechanistic studies identified CD14 monocytes as primary targets of HNP-1, which directly induced inflammatory, chemotactic and immune-organizing transcriptional programs. In contrast, HNP-1 did not directly activate NK cells.Conclusion HNP-1 promotes a pro-inflammatory, immune-permissive melanoma microenvironment and links innate immune activation to anti-tumour effector pathways. These findings provide mechanistic support for HNPs as candidate predictive biomarkers of ICI response in melanoma and warrant further validation in prospective clinical cohorts.

</details>

### [Ambient plasma cell transcripts as the source of immunoglobulin in cancer cells from droplet sequencing](https://www.biorxiv.org/content/10.64898/2026.12.07.772109v1)
*Tran, T. H. L.; Le, V. T.; Nguyen, C. K. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.772109 v1 · relevance 0.04

- **In one sentence**: Droplet single-cell RNA sequencing signals that were read as immunoglobulin made by cancer cells appear instead to come from ambient RNA released by plasma cells in the same sample.
- **In plain words**: Single-cell sequencing tools sort cells into tiny droplets and read the RNA inside each one. Some studies reported antibody-gene messages (immunoglobulin, or Ig) in tumour cells and tied them to spread of cancer and to treatment targets. This paper argues those signals likely come from loose RNA floating in the liquid around the cells, released mainly by antibody-making plasma cells from the same sample.
- **Why it matters**: If cancer cells really made antibody RNA, that would matter for how tumours are studied and treated, so the claim needs checking. The paper suggests such claims need controls for this background RNA source; the text does not establish how widely this affects published results.
- **Background needed**: - Single-cell RNA sequencing: reads RNA from individual cells, often captured in droplets.
- Ambient RNA: free RNA in the cell suspension that can be captured along with real cells.
- Immunoglobulin (Ig): antibody proteins; their genes are transcribed to RNA, most heavily in plasma cells (antibody-producing B cells).
- Plate-based sequencing: isolates each cell in its own well, so free RNA is less likely to be mixed in.
- Cell lines and xenografts: cancer cells grown in a dish or in mice, used as controls with no plasma cells present. · level: research-level

<details><summary>Original abstract</summary>

Immunoglobulin (Ig) transcripts detected in malignant epithelial cells by droplet single-cell RNA sequencing have been reported as cancer-derived Ig and linked to metastasis, expression of programmed death-ligand 1 and therapeutic targets. Droplets also capture cell-free RNA of their suspension, and plasma cells contain Ig mRNA at levels far above those of other cells. This study tested whether Ig in non-B cells carries the signature of the plasma cells of the same sample. In 74 droplet atlases with 21.9 million cells, Ig in all five non-B cell classes arrived with plasma-cell marker transcripts at the plasma-cell ratio and rose with the plasma-cell Ig load of the sample. In a lung cancer atlas, Ig-high malignant cells occurred at the rate of Ig-high T and natural killer (NK) cells of the same sample, and blood T and NK cells pooled into one droplet run with tumour cells carried the Ig level of tumour T and NK cells. Plate-based libraries, which lyse each cell in its own well, contained 200-fold less epithelial Ig relative to plasma cells than droplet libraries of the same donors and tissues. Without plasma cells, carcinoma cell lines expressed Ig RNA four orders of magnitude below myeloma lines, human carcinoma cells grown in mice carried almost no human Ig, and colorectal cancer cells kept the heavy-chain Ig locus closed. Ig transcripts assigned to cancer cells in droplet data match ambient plasma-cell RNA, and claims of cancer-cell Ig require controls for this source.

</details>

## Ecology and evolution

### [Climate change leads to disruptions in potential connectivity with minimal climate refugia for Desmophyllum pertusum in the Northwest Atlantic Ocean](https://www.biorxiv.org/content/10.64898/2026.12.10.773099v1)
*Guy, G.; Metaxas, A.; Nizinski, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.10.773099 v1 · relevance 0.11

- **In one sentence**: A habitat suitability and larval dispersal modelling study of how projected 2081-2100 habitat loss could disrupt connectivity among Desmophyllum pertusum (a deep-sea coral) populations in the Northwest Atlantic, and whether newly suitable areas could be reached.
- **In plain words**: Deep-sea corals live on the seafloor and cannot move as adults, so their young must drift on ocean currents to reach new places. This paper asks what happens to that network of drifting larvae if warming oceans make parts of the coral's range unsuitable. The authors simulated habitat loss, then tracked larval drift forward and backward to see which areas could serve as refuges and whether larvae could reach them.
- **Why it matters**: The study gives a concrete, model-based picture of how climate-driven habitat loss could fragment a deep-sea species' population network, which matters for conservation planning. The text reports that connectivity to the potential refugia appears unlikely under the modelling settings used, so the results are projections that depend on those assumptions.
- **Background needed**: - Desmophyllum pertusum is a cold-water stony coral that lives attached to the deep seafloor.
- Sessile (fixed) animals like corals spread mainly through larvae that drift in currents before settling.
- Biophysical modelling combines ocean circulation models with larval behaviour to simulate where larvae travel.
- Graph theory treats populations as nodes and larval links as connections, to assess which links keep the network stable.
- Habitat suitability models use environmental conditions (such as temperature) to predict where a species can live.
- Climate refugia are areas that stay suitable or become suitable as conditions change.
- The Northwest Atlantic study regions named are the Gulf of Mexico (GOM), the Southeast United States (SEUS), and a Northern Domain. · level: research-level

<details><summary>Original abstract</summary>

Climate change will cause loss of suitable habitat for many marine species, resulting in local extinctions, removal of subpopulations and disruption of population connectivity. However, species ranges can also expand with previously unsuitable habitat becoming suitable. For sessile benthic invertebrates, larval dispersal provides the main mechanism for habitat and population connectivity. Biophysical modelling of larval dispersal can be used to quantify dispersal pathways and elucidate potential connections between populations, and when combined with graph theory analyses can evaluate their importance to the stability of the entire network. We use a predictive habitat suitability model for 2081-2100 to simulate habitat loss for the deep-water coral Desmophyllum pertusum over its range in the Northwest Atlantic Ocean. After removing habitat areas predicted to become unsuitable, we simulated larval dispersal for D. pertusum using a high-resolution ocean circulation model. Then, using present-day and future habitat suitability models, we identified areas which could potentially act as climate refugia for D. pertusum in the NW Atlantic, and simulate larval dispersal in reverse to identify potential larval sources for these refugia. Habitat loss was greater in the Gulf of Mexico (GOM) and Southeast United States (SEUS) than in the northern regions of the domain. Bi-directional larval transport between the SEUS and the Northern Domain, and migration from the GOM to the SEUS ceased after 20% and 60% habitat loss, respectively. Strong local retention and connections in the Northern Domain remained throughout the habitat loss simulation, suggesting these populations may be more likely to persist in the face of climate change compared with GOM and SEUS. Potential climate change refugia were numerous in the Northern Domain, extending further north than current D. pertusum records. However, our analyses suggest that larval connectivity to these refugia is unlikely under our modelling parameters. Our results highlight the potential for drastic changes to connectivity in a deep-sea species due to habitat loss, and the importance of considering larval dispersal when assessing the potential for species to colonize newly available habitat.

</details>

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.10

- **In one sentence**: Phylogenetic reconstruction from 126 mitogenomes across 15 Meloidogyne (root-knot nematode) species, proposing a ~5 kb mitochondrial region as a barcode for species identification.
- **In plain words**: Root-knot nematodes are tiny worms that damage crops, and telling their species apart is hard, partly because some species carry extra copies of their nuclear DNA from hybrid ancestry. This study used the small, maternally inherited mitochondrial genome instead, comparing 126 of them from 15 species to build a family tree. The authors found a roughly 5,000-letter stretch of this genome that varies enough between species to serve as a practical identification tag.
- **Why it matters**: Reliable species identification matters for managing crop pests, and the authors propose a concrete workflow (long-PCR amplification, long-read sequencing, placement on a reference tree). The text does not report how well this workflow performs on field samples beyond successful amplification in representatives of three clades, so its practical value is still to be tested.
- **Background needed**: - Root-knot nematodes (genus Meloidogyne) are plant-parasitic worms that infect a very wide range of crops.
- Mitochondria are small energy-producing structures in cells with their own DNA, inherited from the mother.
- Polyploidy means carrying more than two sets of chromosomes; hybrids between species can end up with complex genomes that confuse family-tree building.
- Phylogeny is an evolutionary family tree inferred from DNA sequence differences; Maximum Likelihood is a standard statistical method for building it.
- A DNA barcode is a short standard sequence used to identify species.
- Long-PCR amplifies a long DNA stretch; long-read sequencing reads long DNA pieces in one pass.
- The paper notes that the monophyly (single shared ancestry) of Meloidogyne arenaria is questioned. · level: research-level

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

## Plant biology

### [MiniBiosphere: Design and Validation of Laboratory Scale Platform for Controlled Environment Plant Research](https://www.biorxiv.org/content/10.64898/2026.12.09.772504v1)
*Konert, G.; Nabuti, J.; Pyytovaara, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772504 v1 · relevance 0.06

- **In one sentence**: MiniBiosphere is a modular, laboratory-scale chamber platform that integrates programmable multi-spectrum lighting, individual pot irrigation, automated imaging, sealed-chamber CO2 exchange measurement, and centralized control, and it was tested with a lettuce experiment at stepped lamp duties.
- **In plain words**: Researchers built a small, sealed growing chamber that lets them control the light colors, watering, and imaging of plants while also tracking how much carbon dioxide the plants take in or release. They tested it by growing lettuce under lighting levels stepped from 30% up to 80% and back down to 40%. The chamber picked up the expected rise and fall in CO2 uptake, and the authors also measured background effects such as CO2 exchange from the growing medium and leaks from the chamber itself.
- **Why it matters**: Controlled environment agriculture, such as indoor farms, needs ways to link plant responses to the energy and equipment settings used to produce them, and this paper describes a tool for doing that at small scale. Its value is mainly as an engineering and methods platform; the text reports a single lettuce test run, so it does not show that the platform yields broader plant or energy-efficiency conclusions.
- **Background needed**: - Controlled environment agriculture (CEA): growing plants indoors or in enclosed systems where light, temperature, water, and air are managed.
- Lamp duty: the fraction of maximum lamp output in use (for example, 40% duty means running at 40% of full power).
- Photon flux density: how many light particles of plant-usable wavelengths hit a surface each second; a measure of light intensity.
- Far-red and UV-B: light just beyond the red end and just below the violet end of visible light; plants respond to both.
- Net CO2 exchange: the balance between CO2 taken up by photosynthesis and CO2 released by respiration, measured here by tracking CO2 change inside a sealed chamber.
- Projected leaf area: the area of leaves seen from above in camera images, used as a non-destructive growth measure.
- Setpoint: the target value a control system is programmed to hold. · level: intermediate

<details><summary>Original abstract</summary>

Controlled environment agriculture (CEA) requires experimental approaches that connect plant physiological responses with environmental treatments and the technical resources required to generate them. Such integration is important for translating fundamental plant research into the development of more efficient cultivation technologies. Here, we present MiniBiosphere, a modular laboratory scale research platform designed to investigate interactions between equipment operation, environmental conditions, and plant responses. The system combines eight independently programmable illumination spectral types ranging from UV-B to far-red, individual pot irrigation, alternative automated imaging configurations, chamber level CO2 exchange measurements, and centralized experimental control and data acquisition. The platform was evaluated with a lettuce (Lactuca sativa L.) experiment using sequential lamp duties of 30%, 40%, 60%, 80%, and 40%. Automated plant imaging enabled non-destructive monitoring of projected leaf area, while environmental measurements documented actual cultivation conditions relative to programmed setpoints. Sealed-chamber CO2 measurements demonstrated the ability to detect changes in net chamber CO2 exchange, with uptake increasing across the increasing illumination settings and decreasing following the return to 40% lamp duty. Additional measurements characterized substrate-containing background CO2 exchange and physical chamber leakage, supporting the interpretation of the physiological measurements. The illumination system was independently characterized through direct electrical power and photon flux density measurements, complemented by an empirical model for estimating power consumption under different spectral channel combinations. Together, these results demonstrate the coordinated operation of MiniBiosphere's principal experimental functions and provide a basis for investigating plant responses alongside the actual environmental conditions and technical requirements of their treatments. The modular architecture supports laboratory research connecting fundamental plant physiology with the development and evaluation of more resource efficient CEA strategies.

</details>

### [Seed-to-seed variance in abscisic acid explains variation in germination within Arabidopsis seed lots](https://www.biorxiv.org/content/10.64898/2026.12.11.773218v1)
*Bezodis, W.; Penfield, S.* · `plant biology` · bioRxiv doi:10.64898/2026.12.11.773218 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, seeds sharing nearby placental connections to the mother plant show correlated germination, and seed-to-seed variation in abscisic acid (ABA) measured with the ABACUS2 biosensor predicts germination, though ABA differences between wild-type and ABA-deficient backgrounds were small and often not significant.</one_liner>
<parameter name="plain">Seeds from the same plant do not all sprout at the same time, even when they are genetically identical. This study looked at why: seeds attached near each other on the mother plant tended to germinate similarly, and seeds with more or less of a dormancy-promoting plant hormone (abscisic acid) tended to germinate differently. The authors also found that their measurement tool could not clearly separate the hormone levels in normal seeds from those in seeds lacking the hormone.
- **Why it matters**: Uneven germination is a practical problem for crop seed lots, so knowing what drives it could help make seed batches more uniform. The text does not show whether the findings apply beyond Arabidopsis or to crops, and the hormone-level differences were weak, so the source of the variation remains unresolved.
- **Background needed**: - Seed dormancy: a seed's temporary refusal to germinate even under suitable conditions. It helps spread offspring over time and space.
- Germination: when a seed starts to sprout.
- Arabidopsis: a small flowering weed widely used as a model organism in plant research.
- Placental connections: the tissue links through which a developing seed draws nutrients from the mother plant.
- Abscisic acid (ABA): a plant hormone that promotes seed dormancy and inhibits germination.
- ABACUS2: a genetically encoded biosensor that reports ABA levels, here used to measure ABA inside individual seeds.
- Genetic background: the underlying genetic makeup of a plant line; here, wild type versus ABA-deficient mutants.
- Seed lot: a batch of seeds sold or used together, ideally uniform in how they germinate. · level: research-level

<details><summary>Original abstract</summary>

During seed set, seeds develop primary dormancy characteristics that disperse progeny in space and time, lower competition between kin, and maximise the fitness of the mother plant. These bet-hedging strategies have an obvious developmental basis in many species, but in species with physiological dormancy, including Arabidopsis and many crops, how genetically identical seeds come to exhibit variation in germination characteristics is unclear. Here we show that seeds that share nearby placental connections to the mother plant have correlated germination outcomes. Furthermore, using the ABACUS2 abscisic acid (ABA) biosensor we reveal that during seed maturation variation in seed ABA levels is predictive of germination performance. However, understanding the source of this ABA variation was confounded by small and often insignificant differences in detected ABA levels between wild type and ABA-deficient genetic backgrounds by ABACUS2. We conclude that understanding the source of ABA content variation between seeds could enable improvements to seed lot uniformity.

</details>

## Bioengineering and synthetic biology

### [Liquid-flow laser capture microdissection enables deep proteomic analysis of archival tissue](https://www.biorxiv.org/content/10.64898/2026.12.07.771818v1)
*Dorka, N.; Schmitt, K.; Meyer, E. L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.07.771818 v1 · relevance 0.05

- **In one sentence**: Eluflow is a liquid-flow laser capture microdissection workflow that enclosed the tissue section in a flow cell so that cut material is carried to a well plate, enabling proteomics and low-pass DNA sequencing on small regions of archival formalin-fixed tissue.
- **In plain words**: Doctors and researchers often want the molecular contents of one specific area of a tissue slice, such as a small cluster of cells seen under a microscope. A laser can cut out that area, but the cut pieces are usually dropped into a tube by gravity, which often fails because of static electricity and air currents. This paper describes Eluflow, which handles imaging, marking, cutting and collection on one instrument, and uses a flow of liquid to carry the cut pieces into a multiwell plate.
- **Why it matters**: The reported collection rate was 97% with the flow cell versus 53% by gravity, and small regions from preserved human spleen gave protein yields close to standard microdissection (median 2,556 versus 2,666 protein groups). This may help molecular profiling of archival tissue collections, though the text reports only a few tissue types and sample sizes, so broader performance is not established.
- **Background needed**: - Laser capture microdissection: a microscope-guided laser cuts out chosen tissue regions from a thin slice.
- Formalin-fixed archival tissue: preserved clinical samples stored in chemical fixative; they are common in hospital archives but harder to analyze molecularly.
- Proteomics: measuring the many proteins in a sample by mass spectrometry; "protein groups" are counted protein identifications.
- Cell equivalents: a rough measure of how much tissue material is present, expressed as the number of cells it corresponds to.
- Low-pass DNA sequencing: a cheap, shallow sequencing approach used to estimate large-scale gains or losses of DNA segments (copy-number profiles).
- Static charge and airflow: physical effects that can make small cut pieces stick to surfaces or drift away instead of falling into the collection well. · level: research-level

<details><summary>Original abstract</summary>

Resolving the molecular composition of image-defined tissue regions can greatly increase our understanding of disease. Such regions are isolated with laser capture microdissection, but gravity-based collection is sensitive to static charge and airflow. Collection follows imaging, annotation, and dissection, often on separate instruments and software. Here we introduce Eluflow, which runs these steps on one instrument. The workflow is built around a flow cell enclosing the section, with liquid flow carrying excised material to a multiwell plate. On a standard microdissection instrument, collection was 97% with the flow cell and 53% by gravity. Regions of about 40-50 cell equivalents isolated with Eluflow from formalin-fixed human spleen yielded a median of 2,556 protein groups, similar to 2,666 from standard microdissection. From a larger Eluflow-isolated region of about 100-130 cell equivalents, low-pass DNA sequencing gave a genome-wide copy-number profile. We believe Eluflow will ease molecular profiling of image-defined regions in archival tissue.

</details>

### [Zero-shot design of potent and selective MC4R agonists with biased signaling and in vivo activity](https://www.biorxiv.org/content/10.64898/2026.12.10.771778v1)
*Muratspahic, E.; Muratspahic, E.; Sinha, S. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.10.771778 v1 · relevance 0.04

- **In one sentence**: De novo designed miniprotein agonists (novocortins) for the melanocortin 4 receptor, generated with RFdiffusion from only 32 tested designs, showing cAMP and β-arrestin-2 activation with limited ERK/RhoA signaling, confirmed structurally by cryo-EM and with one in vivo response in obese mice.
- **In plain words**: Researchers used computer-based protein design to create small, made-up proteins that switch on a receptor on the surface of cells, the melanocortin 4 receptor, which helps control appetite and body weight. Of only 32 designs tested in the lab, three worked as agonists (receptor activators), and two of these fully activated the receptor's main signal at nanomolar strength. One of them also produced a physiological effect in obese mice.
- **Why it matters**: It suggests that designing drug-like molecules that trigger a specific cell-surface receptor can work from a small number of tested candidates, rather than screening huge libraries. Whether this leads to useful treatments is not shown by the text, which reports only early-stage lab and mouse results.
- **Background needed**: - GPCRs (G protein-coupled receptors): cell-surface sensors that relay chemical messages into the cell; a large share of approved drugs target them.
- Melanocortin 4 receptor (MC4R): a receptor in the brain involved in appetite and energy balance.
- Agonist: a molecule that activates a receptor; a "full" agonist produces the maximum response.
- Miniprotein: a small, compact protein, here designed from scratch by software (RFdiffusion, a generative protein-design tool).
- Biased signaling: a receptor can trigger different internal pathways (e.g., cAMP, β-arrestin, ERK, RhoA) to different degrees; a drug that favors some pathways is "biased."
- Nanomolar potency: active at very low concentrations (billionths of a mole per litre).
- Cryo-EM: a microscopy method for determining 3D molecular structures; here used to check that the real structure matches the design model. · level: research-level

<details><summary>Original abstract</summary>

De novo protein design has enabled the generation of miniproteins targeting G protein-coupled receptors (GPCRs), but designing agonists with desired pharmacological properties remains challenging and often requires screening large miniprotein libraries or optimizing initially identified binders. Here, we introduce novocortins (NVCs), a class of de novo miniprotein agonists targeting the melanocortin 4 receptor (MC4R). Using free RFdiffusion and experimentally testing only 32 designs, we identify three agonists, of which NVC4-20 and NVC4-3 are full agonists with nanomolar potencies and no detectable activity at the other melanocortin receptors tested. Both agonists robustly activate cAMP signaling and recruit {beta}-arrestin-2, while eliciting limited ERK and RhoA activation compared with an endogenous MC4R agonist. Cryo-EM structures of both agonists bound to MC4R closely match their design models. NVC4-3 also produces a physiological response in an obese mouse model. Our results indicate that de novo protein design can yield GPCR miniprotein agonists with favorable pharmacological profiles from a limited number of experimentally tested designs.

</details>

## Mathematical biology (arXiv)

### [Disjointed aging-associated transcriptomic changes and local cell-type fraction shifts across mammals and invertebrates](https://arxiv.org/abs/2612.19563)
*Abolfazl Alipour* · `q-bio.GN` · arXiv:2612.19563v1 · relevance 0.06

- **In one sentence**: A multi-angle test of whether aging produces one shared transcriptomic signature across cell types, tissues, and species, using single-cell and bulk-style data from humans, mice, flies, and worms, finding mostly local and non-repeating changes.
- **In plain words**: The paper asks whether aging changes the activity of genes in a uniform way across the body, or whether the changes are specific to particular cell types, organs, and species. The authors looked at gene-activity data from young and old humans, mice, fruit flies, and worms, and checked four things: how concentrated gene activity is within cells, whether changes agree across cell types and tissues, shifts in how many cells of each type are present, and overall drift of the full activity profile. They report that heart and blood cells in older humans use fewer genes more heavily, but brain did not show this, and the patterns did not repeat across organs or species.
- **Why it matters**: It challenges the idea of a single universal aging signature and suggests aging may act locally, which matters for how aging biomarkers and interventions are designed. The text does not establish what mechanism would produce these patterns, and several findings rest on exploratory or small follow-up analyses, so the conclusions should be treated as tentative.
- **Background needed**: - Transcriptomics: measuring which genes are active (expressed) in cells, often by counting RNA molecules.
- Single-cell data: gene activity measured cell by cell, so cells can be grouped into types and their proportions compared.
- Shannon entropy: a measure of how spread out or concentrated a distribution is; lower values here mean activity is concentrated on fewer genes.
- Hellinger distance: a standard way to measure how different two distributions (here, whole expression profiles) are.
- Multiple-testing correction: adjusting significance thresholds because many comparisons were made (577 cell-type fractions were tested).
- Exploratory vs. confirmatory: some results came from a single cohort and were not confirmed in three smaller independent cohorts. · level: research-level

<details><summary>Original abstract</summary>

Aging may not share one uniform signature across cell types, tissues, organs, and species. We tested this from four angles: within-cell concentration of transcription on certain genes, agreement of gene changes across cell types, tissues, and species, changes in cell-type fractions, and whole-profile drift. Data cover maturity to old age in humans (30 to 97 years) and mice (18 to 30 months), plus fly and worm. Within single cells, expression concentrated on fewer genes with age in human heart and blood: spread and mature-silent ectopic counts fell in both, and Shannon entropy fell in blood. In brain the pattern did not hold: no overall change across 21 cell types, and microglia, the one significant type, moved the other way in this exploratory single-cohort analysis. Agreement of transcriptomic signatures within one tissue held in mouse, fly, and worm, but not in human. Across tissues it held only in fly. In mouse-human pairs, genes and functions went in opposite directions more often than chance allows. Cell-type fractions shifted in few types except in fly, where the signal was broad: of 577 fractions tested (114 mouse, 285 human, 162 fly, 16 worm), 39 passed correction. Three mammalian types passed prespecified internal sensitivity checks: human brain L6b glutamatergic neurons, oligodendrocytes, and oligodendrocyte precursor cells. None reached corrected significance in three smaller independent follow-up cohorts. Twenty fly types and one worm cluster also passed every check that could be run. Whole-profile drift, measured by Hellinger distance, showed no significant change. Our data suggests that aging may act locally: a few cell types change in share, and heart and blood cells concentrate expression on fewer genes instead of growing noisier and neither pattern repeats across organs or species.

</details>

### [Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays](https://arxiv.org/abs/2612.20865)
*Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto* · `q-bio.NC` · arXiv:2612.20865v1 · relevance 0.06

- **In one sentence**: A simulation study of two-dimensional networks of Hodgkin-Huxley neurons, with synaptic delays set by inter-neuron distance, examining how coupling strength and propagation velocity shape synchronization and spatial phase correlations.
- **In plain words**: This paper asks how the time it takes signals to travel between nerve cells, and the physical layout of those cells, affect whether they fire together. The authors simulated a flat sheet of model neurons, meant to resemble a lab-grown neural culture, where the delay between cells grows with their distance. They report several dynamical regimes, from strong synchrony to local but globally disordered activity, and two characteristic signal speeds linked to when synchronization appears and when it lasts.
- **Why it matters**: The work suggests that a simple global measure of synchrony can miss spatial structure in neural activity, which matters for interpreting recordings from cultures and tissue. Its relevance to real brains or cultures is not established by the text alone, so this should be read as a modelling result.
- **Background needed**: - Hodgkin-Huxley neurons: detailed mathematical models of how a nerve cell's voltage and ion channels produce spikes.
- Synaptic delay: the lag between one neuron firing and its neighbour responding, here made to depend on distance via a propagation speed.
- Spatial embedding: placing network nodes at positions in space so that connections depend on geometry.
- Kuramoto order parameter: a standard single number between 0 and 1 measuring how in-phase a population of oscillators is.
- Phase correlation: how similar the timing of oscillations is between pairs of units, as a function of their separation.
- In vitro culture: neurons grown on a dish, often used as a simplified stand-in for brain tissue. · level: research-level

<details><summary>Original abstract</summary>

Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the network, and the timescale of signal propagation. The results reveal distinct dynamical regimes, including highly synchronized activity and locally structured but globally incoherent dynamics. In particular, distance-dependent phase correlations unveil spatial organization that is not detected by the global Kuramoto order parameter. By systematically varying the coupling strength and propagation velocity, we identify two characteristic velocities, v_star and v_dagger, associated with the emergence and persistence of synchronization. Taken together, our results highlight the importance of explicitly incorporating spatial embedding and distance-dependent transmission delays when investigating collective dynamics of neural networks.

</details>

## Epidemiology

### [Estimating human-animal contact patterns relevant to zoonotic disease transmission in the general population](https://www.medrxiv.org/content/10.64898/2026.12.11.26370203v1)
*Gonzalez, J.; Debin, M.; Dommergues, L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370203 v1 · relevance 0.04

- **In one sentence**: A nationwide online survey in France (2025, 7,815 participants) quantifies how often and with which animals the general population has contact, and builds contact matrices for zoonotic transmission risk assessment.
- **In plain words**: Diseases that jump between animals and people, such as some viruses carried by pets or farm animals, depend on how often people actually touch animals. This study asked nearly 8,000 people in France, through an online survey, about their daily contact with animals. It found that most contact was with pets, and that people working in animal-related jobs had more frequent contact, especially with cats, dogs and farm ruminants.
- **Why it matters**: Most earlier work on animal-to-human contact looked only at high-risk groups such as farmers or vets, so this gives a broader baseline for the general population. It may help public health teams estimate zoonotic risk and compare it across groups, though the text does not show how it would be applied to any specific disease.
- **Background needed**: - Zoonotic pathogen: a microbe that can pass between animals and humans.
- Online survey: participants self-report their contacts; results reflect what they remember and report.
- Regression model: a statistical method that estimates how factors (age, job, setting) relate to the number of contacts.
- Contact matrix: a table giving how many contacts people in one group have with animals or people in another group; used in disease modelling.
- Median range: the typical (middle) value and spread of contact counts, reported here for farm animal contacts.
- The abstract gives no detail on sampling weights or how representative the sample is; treat the national-scale claim as the authors' description. · level: intermediate

<details><summary>Original abstract</summary>

Accurately evaluating zoonotic pathogen transmission requires formally quantifying human-animal contacts. Current studies focus on high-risk groups and lack quantitative information, hindering assessment of zoonotic transmission risk for the general population. Here, we collected data on human-animal contacts nationwide in France in 2025 using online surveys, fitted a series of statistical regression models to estimate the number and determinants of human-animal contacts, and produced relevant contact matrices. Out of 7,815 participants, 68.3% reported have contact on a given day. Most contacts occurred with pets (87.1%), although contacts with a diversity of farm animals were also reported. Animal touching occurred mainly at home with pets, similarly for all age groups, while an increased number of contacts occurred in occupational settings, particularly for those working in the animal health, conservation, training and breeding sectors. Contacts were 1.7 and 3.9 times higher in the occupational group compared with the non-occupational group, for cats and dogs respectively, with the non-occupational group touching one animal or less on a given day. Regarding farm animals, the number of contacts peaked for adults working with domestic ruminants (median range 5.5-22.2), whilst most non-occupational contacts concerned poultry. We illustrate that large-scale data collection on human-animal contacts from the general population can improve zoonotic transmission risk assessment, and provides a benchmark to investigate further specific subgroups or socio-cultural settings.

</details>

## Infectious diseases

Nothing notable this time.

## Public and global health

### [Hypertensive disorders of pregnancy and adverse maternal and offspring outcomes: A population-based cohort in five African and Asian countries](https://www.medrxiv.org/content/10.64898/2026.12.10.26370155v1)
*Ali, N. B.; Jadaun, A. S.; Kaluba, L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.10.26370155 v1 · relevance 0.05

- **In one sentence**: A population-based cohort of 15,734 pregnant women in India, Pakistan, Ghana, Kenya and Zambia estimates how often hypertensive disorders of pregnancy occur and how severity and timing of preeclampsia relate to maternal and infant outcomes.
- **In plain words**: High blood pressure during pregnancy is a major cause of illness and death for mothers and babies, but good data on it are scarce in poorer countries. This study followed pregnant women from five African and Asian countries and compared those with different types of high blood pressure to those without it. Women with the most severe form, preeclampsia with severe features, had higher rates of bleeding after birth, stillbirth and infant deaths, and early-onset preeclampsia was linked to the highest risk of perinatal death.
- **Why it matters**: The study adds comparative estimates from low- and middle-income settings where such data are limited, and the authors suggest it points to prevention, early identification of high-risk pregnancies and better care. The text reports associations, not proof that treating these conditions would change outcomes, so the practical impact is something the paper itself only suggests.
- **Background needed**: - Hypertensive disorders of pregnancy (HDP): blood pressure problems that start or are diagnosed during pregnancy, including chronic hypertension (high blood pressure present before pregnancy), gestational hypertension (new high pressure after about 20 weeks, without protein in urine or other organ signs), and preeclampsia (high pressure with signs of strain on organs such as kidneys or liver, often protein in urine).
- Preeclampsia "with severe features" means signs of serious organ involvement or danger to the mother or baby.
- Early onset preeclampsia is diagnosed before 34 weeks of pregnancy; late onset is at 34 weeks or later.
- Relative risk (RR): how much more likely an outcome is in one group versus another; RR 2 means twice as likely.
- Perinatal mortality: deaths of stillbirths plus early neonatal deaths. Stillbirth: baby dies before birth. Small for gestational age: baby smaller than expected for how far along the pregnancy was.
- Cohort study: follows a group over time to see who later develops outcomes; observational, so it shows associations rather than cause. · level: intermediate

<details><summary>Original abstract</summary>

Importance: Hypertensive disorders of pregnancy (HDP) are a leading cause of maternal and perinatal morbidity. However, evidence on HDP burden, severity, and timing of onset in low- and middle-income countries (LMICs) is limited. Objective: To estimate the prevalence of HDP and assess associations of HDP severity subtypes and timing of onset with adverse maternal and offspring outcomes in sub-Saharan Africa and South Asia. Design, Setting and Participants: Population-based cohort study of 15,734 pregnant women enrolled <20 weeks' gestation from sites in India, Pakistan, Ghana, Kenya, and Zambia. Exposures: HDP severity subtypes (chronic hypertension, gestational hypertension, preeclampsia with and without severe features) and timing of onset of preeclampsia (early onset (<34 weeks) and late onset ([&ge;]34 weeks)). Main Outcomes and Measures: Maternal outcomes were cesarean delivery, postpartum hemorrhage, anemia, and depression. Offspring outcomes were preterm birth, low birth weight, small for gestational age, stillbirth, and perinatal and neonatal death. Associations were estimated using multivariable-adjusted regression models. Results: The prevalence of any HDP varied substantially across sites, from 4.5% in North India to 20.4% in Zambia. The risks of adverse maternal and perinatal outcomes increased with HDP severity and were highest for preeclampsia with severe features. Compared to no HDP, preeclampsia with severe features was associated nearly all adverse outcomes, including a greater risk of postpartum hemorrhage [RR: 1.89 (95% CI: 1.35, 2.63)], stillbirth [RR: 4.75 (95% CI: 2.56, 8.78)], perinatal mortality [RR: 3.92 (95% CI: 2.70, 5.68] and neonatal mortality [RR: 3.04 (95% CI: 2.10, 4.39)]. The absolute risk of perinatal mortality was 38.5% for early-onset preeclampsia compared with 6.0% with late-onset preeclampsia [RR: 6.36 (95% CI: 3.06, 13.23)]; with stronger magnitude in African [RR: 10.02 (95% CI: 5.06, 19.82)] as compared to Asian sites [RR: 2.64 (95% CI: 1.06, 6.62)]. Conclusions: In this multi-country population-based cohort study, HDP prevalence varied across settings, and all HDP subtypes were associated with adverse maternal and perinatal outcomes, particularly severe and early-onset preeclampsia. Public health approaches to prevent HDPs, identify high-risk pregnancies, slow disease progression, and strengthen care may improve maternal and offspring outcomes.

</details>

### [Provider costs of BPaL/L for Drug-resistant tuberculosis in South Africa: estimates for primary health care versus hospital-based care](https://www.medrxiv.org/content/10.64898/2026.12.09.26370107v1)
*Modiba, K.; Hirasen, K.; Howell, P. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.09.26370107 v1 · relevance 0.03

- **In one sentence**: A costing study estimating public-provider cost per client completing the 6-month BPaL/L regimen for drug-resistant TB in South Africa, comparing primary health care outpatient care with hospital-based initiation and transfer pathways, using both guideline-based (normative) and routine-practice (positive) cost approaches.
- **In plain words**: South Africa changed its treatment guidelines in 2023 for drug-resistant tuberculosis, moving to a shorter six-month drug combination. This study estimated how much it costs the public health system to treat one patient under that regimen, depending on whether care starts in a local clinic or in a hospital first. The authors found clinic-based outpatient care was the cheapest option, at about $1,801 per patient using guideline-based estimates and $1,543 using observed routine practice.
- **Why it matters**: Budget planners need realistic per-patient costs to decide how to fund and staff a shorter, newer treatment, and the paper gives those figures for several care routes. It may matter for other countries adopting similar regimens, though the text does not say how far the numbers transfer beyond South Africa.
- **Background needed**: - Tuberculosis (TB) is an infectious lung disease; drug-resistant TB (DR-TB) does not respond to standard first-line drugs and needs longer, costlier treatment.
- BPaL/L is a six-month oral regimen of bedaquiline, pretomanid, linezolid and levofloxacin.
- Provider cost means what the health provider spends (staff, drugs, tests, overheads, equipment), viewed from the public sector, not what the patient pays.
- Normative costing uses what the guidelines say should happen; positive costing uses what routinely happens in clinics and hospitals. The gap between them suggests routine data may be incomplete.
- PHC = primary health care (community clinics). TB focal point = a specialised TB site, often at a hospital or facility.
- USD = US dollars. · level: intermediate

<details><summary>Original abstract</summary>

In 2023, South Africa implemented the Rifampicin-resistant Tuberculosis (RR-TB) clinical guidelines for the treatment of RR, multi-drug resistance (MDR), and pre-extensive drug resistance Tuberculosis (XDR-TB) replacing longer regimens with a 6-month BPaL/L regimen (bedaquiline, pretomanid, linezolid, and levofloxacin). To better inform budgeting and resource allocation for drug-resistant TB (DR-TB) under the new clinical guidelines, we set out to estimate the average provider cost per client completing BPaL/L under two care pathways: 1) as an outpatient at a primary healthcare (PHC) facility or a hospital's TB focal point; and 2) inpatient initiation at a hospital followed by outpatient treatment continuation at PHC or at a TB focal point. Costs were estimated from a public-provider perspective using a normative (i.e. guideline-based) and, where feasible, a positive (i.e. observed routine-practice) costing approach. Resource use data were collected from the RR-TB clinical guidelines, the national electronic DR-TB register (EDRWeb), and stakeholder interviews, while cost data was collected from public sector salaries and health product price lists. Average cost per treatment pathway was disaggregated according to TB treatment service delivery components (staff, drugs, TB diagnostic tests, other laboratory tests, radiology, electrocardiogram test, overheads, and equipment) and expressed in USD currency. Using the normative approach, the average treatment cost per PHC outpatient was estimated at $1,801, compared to $1,543 under the positive approach. Drugs and staff were key cost drivers, contributing 36% and 34%, respectively, under the normative approach, and 43% and 39% under the positive approach. For outpatients receiving treatment at TB focal points, average cost per client was estimated at $2,074 normatively. Treatment cost per hospitalised patient transferred to a TB focal point to continue treatment as outpatient was $4,361 normatively and $4,112 for PHC transfer. Our analysis consistently indicates lower provider-cost estimates for PHC-based outpatient care compared to outpatient care at the TB focal point and inpatient-to-outpatient treatment continuation at PHC. Differences between guideline-based and implementation-based costing highlighted gaps in routine care data.

</details>

## Psychiatry and neurology

### [Determinants of quality of life in patients with well-controlled epilepsy: disutilities of antiseizure medications versus seizures](https://www.medrxiv.org/content/10.64898/2026.12.09.26370076v1)
*Kim, A. S.; Diora, S.; Rudy, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.09.26370076 v1 · relevance 0.07

- **In one sentence**: A survey of 336 seizure-free epilepsy patients and caregivers using time trade-off questions to compare the quality-of-life cost of ongoing seizures versus antiseizure medication (ASM) side effects, and how that cost varied between people.
- **In plain words**: People with epilepsy who have been seizure-free for a long time sometimes ask whether they can stop their anti-seizure pills. This study asked 336 patients or caregivers to rate, in years of perfect health, how bad four possible situations would be: with or without occasional seizures, and with or without the medication. Seizures lowered people's ratings much more than the medication did, although answers differed widely from person to person.
- **Why it matters**: The question of when it is safe to reduce or stop medication is a real clinical decision, and this study puts numbers on the trade-off from the patient's side. The authors say the results are meant to feed later decision models of stopping medication; the text does not show how those models would turn out.
- **Background needed**: - Epilepsy: a condition causing recurrent seizures; antiseizure medications (ASMs) aim to prevent them.
- Deprescribing: deliberately reducing or stopping a medication.
- Quality of life (QoL): how good a person's life feels overall; here measured through ratings.
- Time trade-off: a method asking how many years of perfect health would be equal to 10 years in a given health state; lower numbers mean a worse state.
- Generalized linear model with log link: a statistical method used to find factors linked to the ratings.
- Median and interquartile range (IQR): the middle answer and the spread of the middle half of answers.
- Heterogeneity: wide variation between individuals. · level: intermediate

<details><summary>Original abstract</summary>

Objective: Antiseizure medications (ASMs) have pros and cons. Following a prolonged period of seizure-freedom, low-risk patients may consider discontinuing ASMs to reduce treatment burden. Rational decision-making requires weighing the magnitude of risks and benefits. We measured the impact of seizures versus ASMs on quality of life and how this varied across patients. Methods: We surveyed patients with epilepsy (or caregivers) who were 18+ years old and 1+ year seizure free. We measured the impact on quality of life by administering four time trade-off questions, one for each combination of +/- occasional seizures with driving restrictions and +/- ASMs. We asked: "How many years in perfect health would be equal to 10 years in this health state?" Responses could range from 0 (worst possible) to 10 (best possible). Analyses included generalized linear models with log link. Results: There were 336 respondents. The median patient age was 42 (interquartile range [IQR] 29-61), the median years seizure-free was 3.3 (2.0-7.1), and 181 (54%) females. Median (IQR) responses were: 10.0 (IQR 9.0-10.0) for the state with neither seizures nor ASMs, 10.0 (IQR 8.0-10.0) for only ASMs, 7.0 (IQR 5.0-9.0) for only seizures, and 5.0 (IQR 3.0-8.0) for both seizures and ASMs. Seizures reduced mean responses by 2.9 years (95% confidence interval [CI] 2.6-3.1). ASMs reduced mean responses and 0.4 years (95% CI 0.3-0.5). Considerable variation existed (ASM effects ranged from -10.0 to +10.0: seizure effects ranged from -10.0 to +7.0). Older age and desire to maximize medical care were associated with less ASM-related detriment to quality of life (p<0.05). The strongest predictors of seizure-related detriment were differences between survey sites (p<0.05). Significance: Seizures were rated worse than ASMs, though considerable heterogeneity existed. These results will inform future decision analytic modeling quantifying the benefit or harm of deprescribing in different populations.

</details>

### [Depressive symptoms and brooding shape sleep links with amyloid and cognition](https://www.medrxiv.org/content/10.64898/2026.12.11.26370226v1)
*Montagne, B.; Marchant, N. L.; Leyrit, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370226 v1 · relevance 0.06

- **In one sentence**: In 90 older adults (Age-Well cohort), subclinical depressive symptoms and ruminative brooding, but not anxiety, moderated links between polysomnography sleep measures and amyloid PET, gray matter volume, and cognition, with a distinct worry-specific pattern.
- **In plain words**: This study asks whether a person's mood and overthinking change how poor sleep relates to early signs of Alzheimer's disease in the brain. Researchers measured sleep in a lab, brain scans, and thinking tests in 90 people around age 69. They found that poorer sleep was linked to more amyloid (a protein that builds up in Alzheimer's) and to thinking decline only in people with mild depressive symptoms or high brooding.
- **Why it matters**: Sleep is a possible modifiable risk factor for Alzheimer's, and this suggests the link may depend on mood and repetitive thinking, which could help identify who is at higher risk. The sample is small and the findings are from a single cohort, so they are best read as hints for future work rather than settled conclusions.
- **Background needed**: - Alzheimer's disease involves amyloid protein build-up and loss of brain tissue (gray matter) over time.
- Polysomnography is an overnight lab sleep recording measuring sleep stages, efficiency, and interruptions.
- REM sleep is the dreaming stage of sleep; theta power is a brain-wave frequency measure within it.
- Florbetapir-PET is a brain scan that detects amyloid.
- Moderation analysis asks whether the strength of one link (sleep to brain) depends on a third factor (mood).
- Brooding is passive, repetitive focus on distress; worry is anticipatory, future-focused repetitive thinking.
- Subclinical symptoms are below the threshold for a clinical diagnosis.
- Results are from a cross-sectional analysis plus a subsample followed about 4.6 years, with 63 people in that subsample. · level: research-level

<details><summary>Original abstract</summary>

Objective: Sleep alterations may constitute a modifiable risk factor for Alzheimer's disease (AD), but their associations with early disease biomarkers are heterogeneous. We investigated whether subclinical depressive and anxiety symptoms and repetitive negative thinking (RNT, including brooding and worry) moderate these associations. Methods: Ninety participants (69.1{+/-}3.4 years; 62 women) from the Age-Well study underwent cognitive and psychoaffective assessments, polysomnography, MRI, and Florbetapir-PET. Multiple linear regressions examined whether psychoaffective symptoms (Geriatric Depression Scale, State-Trait Anxiety Inventory) and RNT (Rumination Response Scale-brooding score, Penn State Worry Questionnaire) moderated the associations between sleep and AD biomarkers (gray matter volume and amyloid burden in AD-vulnerable regions) or cognition (including changes in cognitive function over a mean follow-up of 4.6 years in a subsample of 63 participants). Results: Poorer sleep (e.g., shorter sleep duration, lower sleep efficiency, greater sleep fragmentation, lower rapid eye movement [REM] sleep proportion) was associated with greater amyloid deposition and decline in executive functioning, only in participants with depressive symptoms or higher brooding levels (all interactions p<.05). A distinct, more isolated pattern emerged for worry: at higher levels of worry, greater REM sleep theta power was associated with poorer baseline attention/processing speed, while more frequent awakenings were associated with a more favorable cognitive trajectory (both interactions p<.04). Anxiety symptoms did not moderate sleep-brain or sleep-cognition associations. Interpretation: Mild depressive symptoms and higher ruminative brooding shape the associations between poor sleep, brain health, and cognition. These findings may inform future prevention interventions and help identify individuals at higher AD risk.

</details>

## Oncology

### [Genomic-Informed Risk Stratification in T-Cell Lymphoma: Methodological Lessons from an Exploratory Analysis](https://www.medrxiv.org/content/10.64898/2026.12.10.26370159v1)
*Zbysinski, T. J.; Islam, N.; Haverkos, B.* · `oncology` · medRxiv doi:10.64898/2026.12.10.26370159 v1 · relevance 0.04

- **In one sentence**: A small exploratory reanalysis of 65 publicly available peripheral T-cell lymphoma patients tests a ridge-penalized Cox model with bootstrapping to stratify risk by tumor gene alterations, finding TP53 and TET3 alterations associated with worse progression-free survival and standard clinical indices not separating outcomes.</one_liner>
<parameter name="plain">This paper looks at a rare, aggressive blood cancer called peripheral T-cell lymphoma and asks whether the genetic changes found in a patient's tumor can predict how long they stay free of disease. The authors reanalyzed existing data from 65 patients and sorted them into risk groups based on their gene changes. Two gene alterations, in TP53 and TET3, were linked to worse outcomes, while the standard clinical scoring systems did not clearly separate patients.</plain>
<parameter name="why">Standard risk scores for this lymphoma discriminate poorly, so a genomic approach could eventually help guide treatment decisions if it holds up. However, the study is small, derived and tested in the same group of patients, and the authors state it needs external validation in larger cohorts, so its findings should be treated as preliminary.</why>
<parameter name="background">- Peripheral T-cell lymphoma (PTCL): a group of uncommon cancers of immune T-cells with varied prognosis.
- Prognostic index: a scoring system using clinical factors to estimate how a disease will progress (e.g., IPI, PIT).
- Progression-free survival (PFS): time until the disease worsens or the patient dies.
- Cox regression: a statistical model relating factors to the timing of an event; a hazard ratio above 1 means higher risk.
- Ridge penalty and bootstrapping: statistical techniques to limit overfitting in small samples and estimate uncertainty by resampling.
- Overfitting risk: with 65 patients, results can look stronger than they will in new patients.
- MSK-IMPACT: a targeted gene-panel sequencing test run on tumor samples.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Background: Clinical prognostic indices such as the International Prognostic Index (IPI) and the Prognostic Index for T-cell lymphoma (PIT) discriminate poorly in peripheral T-cell lymphoma (PTCL), and subtype-specific models are limited by small samples. Methods: We reanalyzed a publicly available PTCL cohort from cBioPortal, restricted to 65 prospectively enrolled patients with MSK-IMPACT sequencing at diagnosis. Clinical and genomic features were screened with univariable Cox regression (P < .20) and entered into a subtype-adjusted, ridge-penalized Cox model with 1,000 fractional random-weight bootstrap replicates. Alterations whose 80% CI excluded 1 were labeled adverse or favorable, and a simple rule assigned patients to Favorable, Intermediate, or Adverse groups. Missing IPI and PIT inputs were imputed with a Super Learner-based approach. Results: TP53 (HR, 1.72; 80% CI, 1.33-2.08) and TET3 alterations were adverse, and no favorable alterations were identified. Ten patients were classified as Adverse (median progression-free survival [PFS], 5.20 months) and 55 as Intermediate (35.40 months; log-rank P < .001). Neither IPI nor PIT separated PFS (P = .24 and .86). Conclusions: Interpretable, subtype-agnostic genomic risk stratification is feasible in PTCL. This exploratory analysis, derived and evaluated in the same cohort, is intended as a replicable methods template and requires external validation in larger cohorts.

</details>

## Health informatics and medical AI

Nothing notable this time.

## Econometrics and applied economics

### [A Covariance Structure Approach to Identification and Estimation in Short Linear Panel Regressions with Dynamics, Endogeneity, and Interactive Fixed Effects](https://arxiv.org/abs/2612.21272)
*Kazuhiko Hayakawa, Takashi Yamagata* · `econ.EM` · arXiv:2612.21272v1 · relevance 0.13

- **In one sentence**: The paper shows that the structural parameters of short linear panel regressions with dynamics, endogenous regressors and interactive fixed effects are locally identified from second-moment (variance and covariance) information alone, and proposes a quasi-maximum likelihood estimator built on those restrictions.
- **In plain words**: Economists often study the same individuals or firms over only a few time periods, and the hidden shared shocks and feedback between variables make cause-and-effect hard to pin down. This paper asks whether the patterns of variances and covariances in the observed data alone are enough to recover the model's parameters, without picking outside instruments. The authors find that, under their conditions, they are locally identified, and they give an estimator with asymptotic properties and simulation checks.
- **Why it matters**: Standard approaches in this setting usually rely on carefully chosen instrumental variables, which are hard to find in practice, so an approach that uses the joint covariance restrictions directly may be useful. The text does not report empirical applications, and it notes a limitation: some covariance parameters for the last few periods are not identified and need a reparametrization to handle.
- **Background needed**: - Panel data: repeated observations of the same units over time.
- Short panel: few time periods relative to the number of units.
- Endogeneity: a regressor is correlated with the error term, so ordinary regression is biased.
- Interactive fixed effects: unobserved shocks whose effects vary across units and time, more general than standard fixed effects.
- Instrumental variables (IV) and GMM: estimation methods that use outside variables or moment conditions to handle endogeneity.
- Local identification: parameters are uniquely determined in a neighborhood of the true values.
- Quasi-maximum likelihood: a likelihood-based estimator that may use a possibly misspecified distribution while remaining consistent.
- Covariance structure: the pattern of variances and covariances among variables across periods. · level: research-level

<details><summary>Original abstract</summary>

We study identification and estimation in short linear panel regression models that allow for dynamics, endogenous regressors, and interactive fixed effects. We show that the structural parameters are locally identified using only second-moment information on the dependent and explanatory variables, even in the presence of endogeneity. Our approach is based on the covariance structure of the observed variables, and neither identification nor estimation requires instruments to be selected or constructed. Instead, the restrictions on the variances and covariances of the dependent and explanatory variables are used jointly, including the restriction that the regressors are uncorrelated with future innovations, which underlies IV and GMM estimators. We also show that the parameters that determine the covariances between the regressors and the error term in the last few periods are not identified, and we resolve this problem by an innocuous reparametrization. Building on this identification result, we propose a quasi-maximum likelihood estimator that exploits these second-moment restrictions and derive its asymptotic properties. Monte Carlo simulations illustrate the finite-sample performance of the proposed approach.

</details>

### [ssiv: Shift-Share Instrumental Variables in Python](https://arxiv.org/abs/2612.20221)
*Serik Iskakov* · `econ.EM` · arXiv:2612.20221v1 · relevance 0.09

- **In one sentence**: This paper presents ssiv, an open-source Python package implementing exposure-robust inference, Rotemberg weights, share-as-instrument estimators, and the balance and shock-summary checklists for shift-share (Bartik) instrumental variables, validated against 211 published numbers.
- **In plain words**: Researchers often study how a local area (a city or region) is affected by national or industry-wide shocks, weighted by how exposed each area is to each industry. This paper is a software description: it presents a Python tool that bundles the recent statistical methods for these "shift-share" designs, which were previously spread across several R and Stata packages. The authors check the tool against 211 published numbers, and 210 match to the printed precision, with one differing by 0.05 in its last digit.
- **Why it matters**: Shift-share designs are widely used in applied economics, and recent work has shown that standard errors for them are often too small, so a single tested implementation that follows the published checklists may help applied researchers. The text does not show how widely the package is adopted, so its practical impact is unclear.
- **Background needed**: - Instrumental variables: a way to estimate cause and effect when the variable of interest is tangled up with other factors, using an outside variable (the instrument) that shifts it for reasons unrelated to the outcome.
- Shift-share (Bartik) instrument: builds a local instrument by multiplying national industry shocks by each region's initial industry mix (its "exposure shares").
- Standard errors: the reported uncertainty around an estimate; if too small, results look more certain than they are.
- Rotemberg weights: diagnostics showing which industries drive the estimate.
- Balance tests: checks that the shocks are not correlated with pre-existing local characteristics.
- Open-source package: free software that others can inspect and reuse. · level: research-level

<details><summary>Original abstract</summary>

Shift-share (Bartik) instruments combine sector-level shocks with regional exposure shares. Recent econometric work has shown that such instruments can identify causal effects in two different ways, through many as-good-as-random shocks or through exogenous shares, that conventional standard errors are too small, and that each route comes with its own diagnostics; Borusyak, Hull and Jaravel (2025) condense these results into two practical checklists. The tools that implement them are spread over several R and Stata packages. This paper describes ssiv, an open-source Python package that implements exposure-robust AKM and AKM0 inference, shock-level estimation, Rotemberg weights, estimators that use the shares as instruments, and the balance tests and shock summaries of both checklists, with formula syntax, absorbed fixed effects and publication tables. We validate the package against 211 numbers published with ShiftShareSE, ssaggregate, Goldsmith-Pinkham, Sorkin and Swift (2020) and Borusyak, Hull and Jaravel (2022): 210 agree to the printed precision, and the remaining one differs by 0.05 in its last digit. On the Autor, Dorn and Hanson (2013) data, both checklists take about forty lines of Python and run in a few seconds.

</details>

## Economic theory

### [Joint Mechanism and Information Design: Information, Incentives, and Economic Coordination](https://arxiv.org/abs/2612.19578)
*Guoqiang Tian* · `econ.TH` · arXiv:2612.19578v1 · relevance 0.16

- **In one sentence**: A theoretical paper that jointly designs mechanisms and information structures under hidden information, hidden actions, partial verification, and disclosure, proving a revelation principle and characterizing incentive-compatible implementation via choice obedience and global integral monotonicity.
- **In plain words**: This paper studies how institutions should be designed when both the rules for making decisions and the rules for what information gets collected or revealed are chosen together. It asks which classic results from economic theory still hold when information itself is something the designer controls, and which change. The authors report a set of general results, such as a revelation principle and conditions for incentive-compatible outcomes, and apply the framework to AI oversight, fund ratings, and procurement.
- **Why it matters**: It tries to connect the economics of information with the economics of incentives, a link that matters for institutions like auditors, rating agencies, and government contracting. The text does not show how far the applications would carry in practice, so its relevance to real policy is an open question.
- **Background needed**: - Mechanism design: building rules (contracts, auctions, procedures) so that people reveal private information or act as the designer wants.
- Revelation principle: a standard result that one can restrict attention to mechanisms where agents truthfully report their information.
- Hidden information vs. hidden action: an agent may know something the designer does not (hidden information), or the designer cannot observe what the agent does (hidden action).
- Partial verification: the designer can check some but not all reported claims.
- Disclosure: deciding what information to reveal to others, possibly only partially.
- Linear programming and convex optimization: mathematical tools for finding best choices under linear or convex constraints.
- Hayek, Hurwicz, Coase, Williamson: foundational economists on knowledge use, mechanism design, firm boundaries, and transaction costs. · level: research-level

<details><summary>Original abstract</summary>

Economic coordination involves three interdependent dimensions: knowledge, incentives, and economic organization. Integrating insights from Hayek, Hurwicz, Coase, and Williamson, we study joint mechanism and information design with hidden information, screening, hidden actions, private learning, partial verification, endogenous information-production technology, and disclosure. Guided by structural invariance and genuine implementation, we examine which established theoretical results survive, which change and why, and what new economic relationships emerge. We establish a revelation principle and characterize joint incentives through choice obedience and global integral monotonicity. Under additional conditions, we obtain choice first-order conditions and a reporting envelope with a verification wedge; under quasilinearity and regularity, we derive verification-adjusted virtual surplus. The epistemic and incentive values of information need not coincide; institutional value ordering follows from replication of contractual information across truthful and jointly deviating paths. Information technology and disclosure share a common payoff-and-incentive valuation, but independent information production can limit the applicability of convex optimization, whereas finite conditional disclosure retains its linear-programming structure. We identify when institutional instruments can substitute for one another and when selective disclosure has independent economic value. Applications to AI oversight, fund ratings, and procurement reveal new relationships among information, implementation costs, and economic allocation. Joint design thus deepens our understanding of economic coordination and provides a theoretical foundation for more effective institutions.

</details>

### [Optimal Decision Making with Rational Inattention Using Noisy Data](https://arxiv.org/abs/2612.19618)
*Yuan Zhao, Atah Abdi, Mark Dean et al.* · `eess.SP` · arXiv:2612.19618v1 · relevance 0.11

- **In one sentence**: The paper extends rational inattention theory, in which costly information is optimally limited, to settings where the observed data is noisy, derives the resulting optimal decision rule, and illustrates it with a stock trading example.
- **In plain words**: The paper asks how a person should make decisions when the data they can afford to look at is noisy, whether from measurement errors or from data deliberately scrambled to protect secrets. The authors build a model for this case and derive the best decision strategy under it. Using a stock trading example, they report that more noise lowers the chance of a correct decision and so lowers the decision maker's payoff.
- **Why it matters**: Real decisions are often made from imperfect data, and the paper links that problem to privacy-motivated data distortion. The text does not show how the results compare with other work or how far they generalise beyond the trading example, so its broader significance is unclear.
- **Background needed**: - Rational inattention: a theory that people, facing a limited or costly capacity to process information, choose what to pay attention to and how precisely to learn it.
- Information cost: the price (in effort or resources) of learning more precisely; the model trades this cost against expected payoff.
- Noisy data: observations that are randomly distorted relative to the true state of the world.
- Probability of correct decision: how often the chosen action matches the right one given the true state.
- Parameter estimation: inferring unknown model settings (here the noise level and information cost) from observed behaviour or data. · level: research-level

<details><summary>Original abstract</summary>

Rational inattention of decision makers to costly data and information and resources affects their optimal decision making strategies. The theory of rational inattention has found applications in several areas such as economics, finance and psychology. In this paper, we study scenarios where the available data is noisy. The noise may have been generated because of inaccuracies or errors in data collection methods, or the data may have been intentionally distorted to protect private or secret information. Here we introduce a formulation for rationally inattentive decision making when the data is noisy, and derive its optimal decision making strategy. Using a stock trading problem as an example, we demonstrate that as the noise level in the data increases, probability of correct decision decreases. This results in less payoff for the decision maker, when using noisy data. We also show how the noise level and information cost parameters can be estimated using the developed formulation. The results are useful for developing decision making strategies, when using noisy data.

</details>

## Game theory and algorithmic economics

### [LoopGT: A Discovery Loop for Game Theory Research](https://arxiv.org/abs/2612.20956)
*Chi Zhao* · `cs.GT` · arXiv:2612.20956v1 · relevance 0.20

- **In one sentence**: LoopGT is an open-source framework in which language-model agents formalise game-theory models in Lean, reproduce known results, and push proofs of open problems forward, reporting 26 Lean-checked results across five areas.
- **In plain words**: This paper describes a system that uses AI language-model agents to do game-theory research automatically, with every claimed proof checked by the Lean proof assistant, a program that verifies mathematical arguments. The agents start from a paper or a question, build a formal version of the model, check it against known results, and look for open problems. The authors report 26 results so far, including a tighter bound on the price of anarchy (how much selfish behaviour can worsen outcomes) for one class of congestion games, and an improved fairness guarantee for three agents dividing indivisible goods.
- **Why it matters**: The approach aims to make results cumulative, so that work on one question carries over to related ones, and its proofs can be machine-checked rather than just trusted. Its value depends on how much the agents contribute beyond the human researchers, which the summary does not say, so that remains uncertain.
- **Background needed**: - Game theory: the mathematics of strategic interaction, where each agent picks actions to serve its own interests.
- Price of anarchy: a measure of how much worse the outcome of selfish play can be compared with the best coordinated outcome.
- Congestion games: models of traffic or shared resources where each user's cost rises with how many others use the same resource.
- Maximin share (fair division): a fairness benchmark saying each agent should get at least what they could guarantee themselves if they split goods as the cutter.
- Indivisible goods: items that cannot be split, such as a house or a car.
- Lean: a proof assistant that checks whether a mathematical proof is valid.
- Upper and lower bounds: an upper bound caps how bad something can get; a lower bound shows it can be at least this bad. Matching them pins down the exact answer. · level: research-level

<details><summary>Original abstract</summary>

We present LoopGT, an open-source framework for automated research in game theory. Many questions in game theory share a common mathematical model, and progress on one question often suggests others. LoopGT is designed to make this process cumulative. Starting from a paper or a stated question, language-model agents formalise the model in Lean, reproduce known results and survey the literature for open problems. Selected questions become formal challenges whose definitions are tested against examples and published results before proof search begins. Researchers and agents can improve bounds or settle conjectures on these challenges. Agents can also propose new claims for independent review. Lean checks the proofs, and subsequent rounds of research build on the results and models already established. As of December 2026, LoopGT has produced 26 results with Lean proofs across five areas of game theory. For symmetric k-uniform congestion games with affine costs, our upper bound on the pure price of anarchy matches the known asymptotic lower bound of 1.35188... and holds for every number of players. For three agents with additive valuations over indivisible goods, the maximin-share guarantee improves from 11/12 to 24/25. Our long-term goal is to build an open collection of formal models, theorems and research questions that researchers and agents can continue to extend.

</details>

### [The Price of Anarchy for First-Price Auctions: A Short Proof of the $1 - 1/e^{2}$ Lower Bound](https://arxiv.org/abs/2612.20236)
*Zhengbin Chen, Yaonan Jin, Pinyan Lu et al.* · `cs.GT` · arXiv:2612.20236v1 · relevance 0.19

- **In one sentence**: A short, self-contained proof of the lower bound 1 − 1/e² ≈ 0.8647 on the Price of Anarchy for first-price auctions, previously established by Jin and Lu (JACM'23).
- **In plain words**: The paper is about how well first-price auctions perform when bidders act selfishly rather than in a coordinated way. The known result says that the outcome always reaches at least about 86% of the best achievable welfare, and this note gives a much shorter argument for that same guarantee. It does not claim a new number; it re-derives an existing one more simply.
- **Why it matters**: Auctions are widely used in online advertising and procurement, so guarantees on how efficient selfish bidding can be are of practical interest. The text itself only offers a simpler proof of an existing bound, so its main value is pedagogical and technical rather than a new finding.
- **Background needed**: - Price of Anarchy: the ratio between the worst outcome from selfish behavior (Nash-type equilibria) and the best possible outcome, measuring the cost of lacking coordination.
- First-price auction: the highest bidder wins and pays their own bid.
- Welfare: the total value that the auction delivers to the bidders who obtain items.
- Lower bound: a guarantee that the ratio never falls below a given value, here about 0.8647.
- The number 1 − 1/e² comes from the constant e ≈ 2.718 appearing in exponential expressions. · level: research-level

<details><summary>Original abstract</summary>

Jin and Lu (JACM'23) established that the Price of Anarchy (PoA) for first-price auctions is $1 - 1/e^{2} \approx 0.8647$. This note presents a substantially shorter proof of the lower bound.

</details>

## Mathematical finance

### [An Analytical Smile-Based Approximation to Volatility Swaps under Local Volatility](https://arxiv.org/abs/2612.21867)
*Frido Rolloos* · `q-fin.PR` · arXiv:2612.21867v1 · relevance 0.09

- **In one sentence**: The paper refines the Rolloos–Arslan zero-vanna approximation for the fair volatility swap strike under local volatility, deriving a first-order-in-maturity correction expressed only through at-the-money implied volatility, slope and curvature, and checking it with Monte Carlo tests on quadratic smiles.
- **In plain words**: A volatility swap is a contract that pays based on how much an asset's price actually moves, and its fair price has to be estimated from option prices. This note looks at a quick formula for that fair price and works out how far it is off when the options are short-dated. The authors find a simple correction that depends only on a few features of the option-price curve, and simulations on skew-shaped examples show it removes most of the error.
- **Why it matters**: Pricing volatility swaps accurately matters for traders who hedge or bet on market turbulence, so a cheap analytical fix that avoids heavy simulation is practically useful. The paper also claims a bound linking local volatility models to local-stochastic volatility models, which is a theoretical point of interest, though its broader significance beyond these models is not established in the text.
- **Background needed**: - Volatility: the size of an asset's typical price swings, usually annualised.
- Implied volatility: the volatility value that, plugged into a standard option formula, reproduces a traded option price.
- Volatility swap: a contract paying the realised volatility against a fixed strike agreed in advance; the "fair strike" is the value that makes the contract worth zero at the start.
- Smile/skew: the pattern where implied volatility varies with the option's strike price; "slope" and "curvature" describe how steep and bent this pattern is at the money.
- Local volatility model: a model where volatility depends on the asset price and time, fitted to reproduce option prices.
- Vanna: how an option's sensitivity to the asset price changes with volatility; "zero-vanna" refers to an approximation that sets this effect to zero.
- Monte Carlo: estimating values by simulating many random price paths.
- First order in maturity: an approximation accurate when time to expiry is small. · level: research-level

<details><summary>Original abstract</summary>

This note analyses the Rolloos--Arslan zero-vanna approximation to the fair volatility swap strike in local volatility models for short times to maturity. To first order in maturity, the difference between the zero-vanna implied volatility and the fair volatility strike is expressed analytically in terms of the at-the-money implied volatility level, slope and curvature only, with no reference to the local volatility function. Monte Carlo experiments with quadratic local volatility smiles that mimic an equity skew, at maturities of one and three months, show that adding this correction to the zero-vanna implied volatility removes most of the approximation error. We further show that, to first order in maturity, the local volatility strike is an upper bound for the strike in local-stochastic volatility models that reproduce the same vanilla prices.

</details>

### [Fourier-cosine Tensor Trains for Density Recovery and Expectation Calculation](https://arxiv.org/abs/2609.06214)
*Auke Schaap, Fang Fang* · `math.NA` · arXiv:2609.06214v2 · relevance 0.06

- **In one sentence**: The paper extends the Fourier-cosine (COS) density and expectation method to high dimensions using tensor-train compression, building COS-TT-CHF from characteristic-function samples and reducing expectations of nonseparable aggregate functions to one-dimensional COS calculations.
- **In plain words**: Many financial and statistical questions ask for the probability distribution or average value of a quantity that depends on many random factors at once. This paper tackles the problem of doing that calculation when there are very many factors, where the usual method becomes too costly. The authors compress the needed information into a compact tensor-train form and report that, in their tests on two standard price models, the method stays accurate with up to 150 dimensions for one model and 100 for the other, within a 30-minute offline budget on a laptop.
- **Why it matters**: Pricing multi-asset options such as baskets requires high-dimensional expectations, so a method whose cost grows roughly linearly with dimension could matter for that setting. The text reports only tests under geometric Brownian motion and variance gamma models, so wider applicability is not shown here.
- **Background needed**: - Characteristic function: a function that fully describes a probability distribution, often easier to compute than the density itself.
- COS method: a numerical technique that approximates densities and expectations by expanding them in cosine waves, using the characteristic function.
- Tensor train (TT): a way of storing a very high-dimensional array as a chain of small matrices, so storage and computation grow gently with dimension.
- Curse of dimensionality: the problem that costs grow exponentially as the number of variables increases.
- Geometric Brownian motion and variance gamma: standard stochastic models for asset prices used as test cases.
- European basket option: an option whose payoff depends on a weighted sum of several asset prices. · level: research-level

<details><summary>Original abstract</summary>

The Fourier-cosine (COS) method of Fang and Oosterlee (2008) recovers densities and computes expectations semi-analytically from characteristic functions (ch.f.s). In higher dimensions, both expansion synthesis and COS coefficient-tensor construction scale exponentially with dimension. We address this curse of dimensionality with two tensor-train (TT) methods. A straightforward TT decomposition of the COS coefficient tensor gives COS-TT, which removes the exponential cost of online synthesis but not of offline decomposition. Our main contribution, COS-TT-CHF, instead compresses a ch.f. sample tensor and maps it to the original Fourier--cosine coefficient tensor through an alternative COS representation. Apart from the model-dependent cost of one ch.f. evaluation, both offline and online costs scale linearly with dimension, while error grows only algebraically. COS-TT-CHF introduces two additional errors: frequency-domain truncation and discretization errors. Both are controlled by parameter-selection rules from theoretical error analysis. We further propose an approach for expectations of nonseparable functions of additive scalar aggregates by computing the ch.f.s of the aggregates using tensorized COS methods, reducing the original multidimensional problem to a one-dimensional COS calculation. Closed-form formulas are derived for the TT-contraction integrals arising when the aggregate is a weighted sum, as in European basket option pricing. Experiments under geometric Brownian motion (GBM) and variance gamma (VG) show that, with the parameter-selection rules, COS-TT-CHF remains accurate through 150 dimensions for GBM and 100 for VG within a 30-minute offline computation budget on a laptop. As a by-product, our Fourier-cosine TT constructions yield cosine-basis functional TTs (FTTs) under weaker assumptions than in spectral FTT literature.

</details>

## Financial markets

### [Implementing Topological Data Analysis to Optimize Forecasting of Short-Horizon Volatility in High Frequency Cryptocurrency Markets](https://arxiv.org/abs/2612.19077)
*Matt Koffman* · `q-fin.ST` · arXiv:2612.19077v1 · relevance 0.09

- **In one sentence**: The paper adds twelve persistent-homology summary features to HAR-RV (linear) and XGBoost (nonlinear) models to forecast one-minute realized volatility of BTC/USDT and ETH/USDT, after controlling for a finer-frequency data confound.
- **In plain words**: The paper asks whether a shape-based way of describing recent price movements can help predict how jumpy cryptocurrency prices will be over the next short stretch of time. The authors build these shape features from one-minute Bitcoin and Ether trading data from 2020 to 2023. They find that much of the apparent gain came from the extra fine-grained data the features were built on, and that a smaller but still significant improvement remains, mostly during turbulent market periods.
- **Why it matters**: Volatility forecasting is a core tool for risk management and trading in markets that never close, so a modest, verified gain is of practical interest. The paper is also a useful example of checking whether a new data input adds real information or just repeats information the baseline lacked. The text does not show how large the practical payoff would be in trading.
- **Background needed**: - Realized volatility: a measure of how much an asset's price moved over a period, computed from short-interval returns (here, one-minute returns).
- HAR-RV: a standard linear forecasting model for realized volatility that averages volatility over daily, weekly and monthly windows.
- XGBoost: a widely used nonlinear machine-learning method built from many decision trees.
- Persistent homology / topological data analysis: a method that describes the shape of a point cloud (for example, a set of short return patterns) by tracking which loops and clusters persist across scales.
- Persistence diagram: a summary plot of those shape features.
- QLIKE loss: an error score for volatility forecasts; lower is better.
- Diebold-Mariano test: a statistical test for whether one forecast is significantly more accurate than another.
- Frequency confound: the topological features used finer-interval data than the baseline, so gains could come from that extra detail rather than from topology. · level: research-level

<details><summary>Original abstract</summary>

This paper builds upon the novel introduction of Topological Data Analysis as a feature in machine learning models used to trade equities. Specifically, we aim to improve upon current industry-standard realized-volatility models within high-frequency cryptocurrency markets. We do this by adding various topological features derived from persistent homology, in an aim to improve forecasting performance during volatile periods. Using one-minute BTC/USDT and ETH/USDT data spanning 2020-2023, we embed rolling windows of returns as point clouds, compute persistence diagrams, and extract twelve topological summary features that augment both a linear (HAR-RV) and a nonlinear (XGBoost) benchmark. We identify and correct for a frequency confound: because topological features are computed on finer-frequency returns than the baseline models observe, part of their apparent benefit is attributable to frequency information rather than topology itself. After controlling for this with a ladder of robust one-minute volatility estimators, we find that the naive six-to-fourteen percent reduction in QLIKE loss shrinks by roughly half, but a statistically decisive residual gain of 3.2 to 5.9 percent survives (Diebold-Mariano statistics between 7.6 and 9.9). This residual gain concentrates in turbulent regimes and nonlinear models, and is carried in part by a scale-invariant topological feature. We therefore provide evidence that persistent homology contributes genuine, non-redundant information for forecasting realized volatility in high-frequency cryptocurrency markets during turbulent periods, provided the frequency confound is properly controlled.

</details>

### [Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance](https://arxiv.org/abs/2612.21541)
*Kaname Imagawa* · `q-fin.ST` · arXiv:2612.21541v1 · relevance 0.07

- **In one sentence**: Compares a linear regression with four tree-based machine-learning models for valuing USD investment-grade corporate bonds, and tests how well each model's estimates translate into investment returns.
- **In plain words**: The paper asks whether the choice of statistical model for pricing corporate bonds, the loans-like debt that companies issue, changes how well it explains bond yield spreads and how well it supports trading decisions. The authors compare a simple linear regression with four tree-based machine-learning methods. They find that boosting-based models fit the data better, but better fit does not clearly lead to better investment results.
- **Why it matters**: It challenges the assumption that a more accurate pricing model automatically yields better investment performance, and points to how model outputs are used as a separate decision. The text does not say how large or robust the effects are, so the practical weight is uncertain.
- **Background needed**: - Corporate bond: debt issued by a company that pays periodic interest and repays principal at maturity.
- Credit spread: the extra yield a bond pays over a safer benchmark, reflecting default risk and other factors.
- Investment-grade: bonds rated as relatively low default risk by rating agencies.
- Linear regression: a model that predicts an outcome as a weighted sum of inputs.
- Tree-based models: methods that split data into rule-based branches; boosting combines many small trees in sequence.
- Relative valuation: judging whether a bond is cheap or expensive compared with others.
- Turnover: how often a portfolio's holdings are replaced, which affects trading costs. · level: research-level

<details><summary>Original abstract</summary>

This study examines how corporate bond valuation model choice affects spread explanatory power, relative valuation, and investment performance. Using USD-denominated investment-grade corporate bonds, we compare a linear regression model and four tree-based models. Boosting-based models achieve superior estimation performance, but estimation performance is not clearly associated with investment performance. Investment strategies based on similar bonds identified by trained models tend to outperform those based on model-estimated values, particularly from 2010 onward. Portfolio turnover decreases monotonically with the number of similar bonds. These findings highlight the importance of both model selection and how information from trained models is utilized.

</details>

## Signal processing

### [Correlated Rayleigh Fading Modeling and Evaluation of Near-Field XL-MIMO Systems](https://arxiv.org/abs/2612.22156)
*Mahmoud Zaher, Emil Bj\"ornson* · `eess.SP` · arXiv:2612.22156v1 · relevance 0.13

- **In one sentence**: The paper proposes a correlation-based stochastic channel model for near-field XL-MIMO arrays, with closed-form spatial correlation matrices for uniform planar arrays and a theoretical effective degrees-of-freedom analysis.
- **In plain words**: Future wireless base stations may use very large antenna arrays, which pushes signals into a "near-field" zone close to the array where the usual simplifying assumptions break down. This paper builds a statistical model of how radio signals behave in that zone, including scattering from multiple clusters and spatially linked shadowing, so that system performance can be estimated without simulating every path. The authors report closed-form formulas for how neighbouring antennas' signals are correlated and a theoretical analysis of the effective number of independent channels.
- **Why it matters**: As antenna arrays grow, standard channel models may no longer describe real conditions, so a tractable statistical model could help designers test algorithms at system scale. The text does not report simulation or measurement results, so how well the model matches reality is not shown in this summary.
- **Background needed**: - MIMO: using many antennas at once to send and receive several data streams.
- Far-field vs near-field: far-field assumes waves arrive as flat plane waves; near-field (close to a large array, often hundreds of meters at most) means the wave curvature matters.
- Channel model: a mathematical description of how radio signals fade and scatter between transmitter and receiver.
- Fading: random strength changes of a signal caused by reflections and obstacles; Rayleigh fading is a common model for rich scattering with no dominant direct path.
- Spatial correlation matrix: a table showing how similar the signals at different antennas are.
- Shadowing: slower signal-strength variation from large obstacles; 3GPP is the standards body for cellular networks.
- Degrees of freedom: roughly the number of independent data channels a link can support. · level: research-level

<details><summary>Original abstract</summary>

Traditional wireless communication systems have predominantly operated in the far-field region of antenna arrays. However, the deployment of extremely large multiple-input multiple-output (XL-MIMO) arrays is expected to shift future wireless communication toward the radiative near-field, which may extend over distances of several hundred meters. This transition introduces new challenges and opportunities for improving wireless network capacity. One major challenge is the absence of stochastic channel models that accurately characterize the propagation environment and enable reliable statistical performance evaluation. This issue is particularly relevant at lower carrier frequencies, where modeling the near-field channel using only a small number of propagation paths may not adequately reflect realistic propagation conditions. To address this limitation, this paper develops a novel correlation-based stochastic near-field channel model. The proposed model characterizes key spatial properties of the channel by incorporating multiple scattering clusters across both the angular and distance domains, and accounting for spatially consistent correlated shadowing in accordance with 3GPP specifications. Closed-form expressions for the spatial correlation matrix of a uniform planar array are developed, offering extremely low computational complexity and enabling efficient large-scale system-level performance evaluation, which is essential for algorithm design and optimization in XL-MIMO systems. Moreover, a theoretical analysis of the effective degrees-of-freedom is devised, showcasing the performance limits of near-field communication over a fading channel.

</details>

### [Joint Sparsity-Order and Variance Estimation from Sparse Binary Compressive Measurements via Profile Occupancy Energy Mixture (POEM)](https://arxiv.org/abs/2612.20104)
*Sahil Chauhan, Sreelakshmi K* · `eess.SP` · arXiv:2612.20104v1 · relevance 0.08

- **In one sentence**: The paper proposes POEM, a method that jointly estimates the sparsity order and the coefficient variances of a sparse signal from multiple compressed measurements taken with one fixed sparse binary sensing matrix.
- **In plain words**: When a signal is mostly zeros, compressed sensing can rebuild it from far fewer measurements than usual, but only if you know how many of its entries are non-zero. This paper describes a way to estimate that count, along with how strong the important and background parts of the signal are, directly from the measurements themselves. The authors test it on simulations and on a few real-style data sets, such as wireless channel responses and microscopy images.
- **Why it matters**: Many real systems do not know their signal's sparsity in advance, so an estimate of it can help decide how many measurements to take. The work is relevant to wireless channel sensing and microscopy, though the text reports only simulations and test cases, so its practical reach beyond those is not established.
- **Background needed**: - Compressed sensing: recovering a signal from fewer measurements than its full length, assuming most entries are zero (sparse).
- Sparsity order: the number of non-zero entries in the signal.
- Sensing matrix: the rule that combines signal entries into each measurement; here it is binary (0/1) with a fixed number of ones per row.
- Variance: a measure of how spread out or strong the signal values are.
- Chi-squared distribution: the distribution of sums of squared random values, used here to model measurement energies.
- Orthogonal Matching Pursuit (OMP): a common greedy algorithm for reconstructing sparse signals.
- SNR (signal-to-noise ratio): how strong the signal is relative to noise, given in decibels (dB).
- Monte Carlo simulation: repeated random trials used to estimate performance. · level: research-level

<details><summary>Original abstract</summary>

The number of measurements required to reconstruct a signal using compressed sensing is dependent on the signal's sparsity order. In many applications, the true sparsity order of the signal of interest as well as the coefficients' distribution are unknown. In this paper, we develop a method called POEM (Profile Occupancy Energy Mixture) to estimate the sparsity order of a sparse signal as well as the variances of its components from multiple measurements with the same fixed sparse binary sensing matrix (BSM) of constant row degree. The coefficients of the signal are assumed to be independent Gaussian random variables, with distinct variances for the significant and background coefficients. Then, the row energies of the measurements have a hypergeometric mixture of chi-squared distributions. The parameters of this mixture, namely, the variance of the non-zero coefficients and the variance of the background noise, as well as the sparsity order of the signal, are estimated simultaneously. An empirical equation, obtained from the results of several Monte Carlo simulations, is used to determine the number of Gaussian measurements that are required to reconstruct a signal of given dimension and sparsity order using the Orthogonal Matching Pursuit (OMP) algorithm. The error of the sparsity order estimate using the 'known noise' estimator is about 2% for 20 dB SNR and 125 observation rounds. Comparatively, other methods such as BSOE and KBSOE have lower estimation errors than Ravazzi's methods for the test cases considered in this paper. The proposed estimator is also tested on signals with time-varying sparsity, compressible DeepMIMO channel responses, and single-molecule localization microscopy (SMLM) images.

</details>

## Audio and speech

### [RepMAP: Representation-Space MAP Training for ASR-Oriented Speech Enhancement](https://arxiv.org/abs/2612.20486)
*Jiadong Zhao, Leyan Yang, Xiaobin Rong et al.* · `eess.AS` · arXiv:2612.20486v1 · relevance 0.13

- **In one sentence**: RepMAP is a maximum a posteriori training objective, defined in a frozen encoder's representation space under Gaussian assumptions, that trains speech enhancement models to improve downstream automatic speech recognition by combining a clean-reference likelihood with a prior centered on a partially noisy reference's representation.
- **In plain words**: Speech enhancement tools clean up noisy audio, but the cleaning can introduce distortions that make automatic speech transcription worse. This paper proposes a new way to train these cleaning models so that the result is easier for a speech recognizer to understand. The authors report that their method lowers word error rates compared with existing training approaches, and that the gains hold across different enhancement models and noise conditions.
- **Why it matters**: Speech recognition often runs after a cleanup step, so reducing errors caused by that step matters for voice assistants, captioning, and similar tools. The paper's analysis also notes a tradeoff: fewer processing artifacts but more leftover noise. The text does not say how well the approach would work outside the experiments it reports.
- **Background needed**: - Speech enhancement: software or models that remove background noise from recorded speech.
- Automatic speech recognition (ASR): converting spoken audio into text; quality is measured by word error rate (share of words transcribed wrongly).
- Frozen encoder: a pretrained neural network whose weights are kept fixed; it turns audio into internal numerical representations.
- Representation space: the set of these internal numerical codes, rather than the raw audio waveform.
- Maximum a posteriori (MAP) training: choosing model parameters that best fit the data while also following a prior expectation about what the output should look like.
- Gaussian assumption: treating the variation in these representations as a bell-curve (normal) distribution, which makes the math tractable.
- Clean-reference supervision: training against a noise-free recording as the target. · level: research-level

<details><summary>Original abstract</summary>

Speech enhancement can introduce processing artifacts that degrade automatic speech recognition (ASR), motivating training objectives aligned with recognition performance. Existing representation matching losses rely on clean-reference supervision without explicitly modeling a prior over the enhanced representations. We propose RepMAP, a maximum a posteriori training objective defined in the representation space of a frozen encoder. Under Gaussian assumptions, RepMAP combines a clean-reference likelihood with a conditional prior centered on the representation of a partially noisy reference. Experimental results show that RepMAP reduces word error rates compared with clean-reference representation matching and other signal-domain objectives. Further analysis reveals reduced processing artifacts alongside increased residual noise. The recognition gains persist across enhancement architectures and noise conditions and are particularly pronounced on ASR backends not used during training.

</details>

### [Irodori-TTS v5 Technical Report](https://arxiv.org/abs/2612.20156)
*Chihiro Arata* · `cs.SD` · arXiv:2612.20156v1 · relevance 0.12

- **In one sentence**: Irodori-TTS v5 is an open Japanese text-to-speech model, a flow-matching diffusion transformer that generates audio VAE latents and supports voice cloning, voice design, style and inline tag control, and continuation, plus a four-step MeanFlow-distilled variant.
- **In plain words**: This report describes a new open-source system that turns Japanese text into spoken audio. One model can copy a voice from a reference recording of up to 120 seconds, create a voice from a written description, adjust the delivery style, and continue an existing recording. The authors report 95.1% reading accuracy on a Japanese kanji-reading benchmark without reference audio, and say it is the highest among the open models they compared.
- **Why it matters**: Open, multi-function Japanese speech models are useful to researchers and developers who cannot use closed commercial services. The four-step distilled version suggests faster generation is a goal, though the text gives no speed measurements, and the benchmark results are reported by the authors themselves.
- **Background needed**: - Text-to-speech (TTS): software that reads written text aloud.
- Diffusion / flow matching: a way of generating data by gradually refining noise into a clean output; here it generates compressed audio representations.
- Audio VAE latents: a compressed internal representation of sound that the model produces, later decoded into a waveform.
- Zero-shot voice cloning: copying a speaker's voice from a short sample without extra training.
- Classifier-free guidance: a technique that makes outputs follow the prompt more strongly, usually at extra computing cost.
- MeanFlow distillation: training a smaller-step model to imitate a slower multi-step model.
- Kanji reading: correctly pronouncing Japanese characters, which can have several readings depending on context. · level: research-level

<details><summary>Original abstract</summary>

We present Irodori-TTS v5, an open Japanese text-to-speech model. It is a diffusion transformer trained with flow matching that generates the continuous latents of an audio variational autoencoder (VAE). A single model supports zero-shot voice cloning from up to 120 seconds of reference audio, voice design from a free-form description of the speaker, style control from a description of the delivery, local control through tags written inside the text, and continuation of an existing recording. It is trained on about 123,000 hours of speech whose captions and tags were written by a fine-tuned audio language model. On the Joyo Kanji Yomi Benchmark: Parakeet Edition, Irodori-TTS v5 reaches a reading accuracy of 95.1% without reference audio, the highest among the open models we compare with. We also release a MeanFlow-distilled model that generates in four steps without classifier-free guidance and stays close to the 40-step model in reading accuracy and speaker similarity. Code and weights are available at https://github.com/Aratako/Irodori-TTS and https://huggingface.co/Aratako/Irodori-TTS-v5-Small.

</details>

## Control systems

### [Multi-Agent Cautious Model Predictive Control via Distributed Gaussian Processes](https://arxiv.org/abs/2612.19495)
*Meet Gandhi, George P. Kontoudis* · `eess.SY` · arXiv:2612.19495v1 · relevance 0.18

- **In one sentence**: A distributed Gaussian process model predictive control method that lets multiple agents jointly learn residual dynamics via ADMM hyperparameter consensus and robust Bayesian committee aggregation, feeding a cautious MPC formulation, demonstrated on up to twelve quadrotors.
- **In plain words**: This paper studies how a group of robots (here, up to twelve quadrotor drones) can control themselves well when their models of the world are imperfect and they affect each other. Each drone learns the gap between its simple physics model and reality, and the drones share what they learn so they all benefit. The authors report better tracking, faster adaptation, larger safety gaps between drones, and control fast enough to run in real time.
- **Why it matters**: Multi-robot systems are increasingly used in logistics, inspection and transport, where each unit's model is never perfect and collisions matter. The idea of pooling learned uncertainty across agents while keeping control loops fast may be relevant to such settings, though the text alone does not show how far it generalises beyond the quadrotor experiments.
- **Background needed**: - Model predictive control (MPC): at each moment, the controller plans a short future trajectory using a model and applies only the first step, then repeats.
- Gaussian process (GP): a statistical method that predicts a value along with an estimate of how uncertain that prediction is; here it learns the difference between the nominal model and real behaviour.
- Residual dynamics: the part of a system's motion not captured by the simple physics model.
- Distributed learning and consensus: agents work on their own data and exchange information until they agree on shared settings; ADMM is one standard algorithm for this.
- Bayesian committee machine: a way to combine several separate predictions into one, here made robust to poor individual predictions.
- Cautious MPC: a controller that accounts for prediction uncertainty so it avoids overconfident moves.
- Quadrotor: a four-rotor drone. · level: research-level

<details><summary>Original abstract</summary>

Multi-agent control under uncertainty is challenging due to model mismatch, disturbances, and inter-agent interactions. We propose a Distributed Gaussian Process-based Model Predictive Control (DGP-MPC) method that enables collaborative learning of residual dynamics while preserving real-time control. The method introduces a two-layer asynchronous coupled architecture that separates distributed GP learning from high-frequency control. Agents achieve consensus on GP hyperparameters using the alternating direction method of multipliers and aggregate local predictions using the robust Bayesian committee machine to obtain a global GP model. The resulting predictive mean and uncertainty are incorporated into a cautious MPC formulation. We further prove that the aggregated predictive uncertainty is reduced relative to local models under mild information conditions. Numerical experiments with up to twelve quadrotors demonstrate improved tracking performance, faster adaptation, a larger inter-agent separation margin, and real-time multi-agent control.

</details>

### [Failure-Aware Model Predictive Control Using State-Control Invariant Sets](https://arxiv.org/abs/2612.22024)
*Ahmad Amine, Milan Manoj, Nick-Marios T. Kokolakis et al.* · `eess.SY` · arXiv:2612.22024v1 · relevance 0.16

- **In one sentence**: The paper proposes FAIL-MPC, a state-control model predictive controller that learns a state-control invariant set from constraint violations, for deterministic linear systems with polytopic constraints and unknown dynamics.
- **In plain words**: The paper studies how a controller can keep a machine within safe limits when it does not fully know how the machine behaves. The controller plans its moves a few steps ahead and, each time it runs into a constraint violation, records that failure so it is avoided later. The authors report proofs that the method does not repeat a recorded failure and that it satisfies the limits once the learned safe set is fully established, and they check it on a simple double-integrator simulation.
- **Why it matters**: Safe control under unknown dynamics matters for robots and other physical systems that must respect hard limits while learning. The text supports the theoretical claims and a simple numerical test only; it does not show performance on realistic systems, so its practical reach is unclear from this text alone.
- **Background needed**: - Model predictive control (MPC): at each step, the controller solves a short planning problem over a future horizon and applies only the first move.
- State and control: the state describes where the system is (e.g., position and velocity); the control is the input we choose (e.g., a force).
- Invariant set: a region such that if the system starts inside it and follows the rules, it stays inside it.
- Polytopic constraints: limits written as flat-sided regions, such as bounds on position or force.
- Linear time-invariant system: dynamics described by linear equations that do not change over time.
- Double integrator: a simple textbook system (a mass pushed by a force) used as a test case.
- Iterative learning: improving performance by using data from previous attempts. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we address the problem of learning invariant sets with model predictive control (MPC) when the dynamics are unknown. We formulate MPC in the joint state-control space and show that constraining the predicted state-control pairs to the maximal state-control invariant set is equivalent to state-space MPC with a terminal maximal control invariant set. We then show that imposing this constraint at every time step ensures safety under any nominal model. Building on this property, we develop FAIL-MPC, which pairs state-control MPC with Failure-Aware Iterative Learning (FAIL) for deterministic linear time-invariant systems with polytopic constraints, so that the constraint set is updated whenever the controller violates the constraints. We prove that FAIL-MPC does not repeat a learned failure, never excludes an admissible invariance-preserving pair, and satisfies the constraints for every nominal model once the learned set is state-control invariant. Numerical experiments on a double integrator validate the proposed approach.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 97 | 97 | 2 |
| Differential geometry | 95 | 95 | 2 |
| Partial differential equations | 156 | 156 | 2 |
| Harmonic analysis | 88 | 87 | 2 |
| Complex analysis | 35 | 35 | 2 |
| Operator algebras and spectral theory | 45 | 44 | 2 |
| Algebra | 84 | 84 | 2 |
| Representation theory | 64 | 64 | 2 |
| Number theory | 85 | 85 | 2 |
| Algebraic geometry | 92 | 92 | 2 |
| Topology | 69 | 69 | 2 |
| Dynamical systems | 56 | 56 | 2 |
| Combinatorics | 182 | 182 | 2 |
| Numerical analysis | 67 | 67 | 2 |
| Logic and foundations | 20 | 20 | 2 |
| Mathematical physics | 113 | 112 | 2 |
| Optimization and control | 97 | 97 | 2 |
| Statistics theory | 40 | 40 | 2 |
| Statistical methods and applications | 99 | 99 | 2 |
| AI industry news | 33 | 26 | 5 |
| Model architectures and training | 157 | 157 | 2 |
| Machine learning theory | 32 | 32 | 2 |
| Large language models | 134 | 134 | 2 |
| Computer vision | 358 | 358 | 2 |
| Reinforcement learning | 86 | 86 | 2 |
| AI safety and alignment | 69 | 69 | 2 |
| Interpretability | 21 | 21 | 2 |
| AI for mathematics | 13 | 13 | 2 |
| Robotics and embodied AI | 190 | 190 | 2 |
| Security and cryptography | 102 | 102 | 2 |
| Algorithms and complexity | 100 | 100 | 2 |
| Programming languages and formal methods | 64 | 64 | 2 |
| Systems and networking | 92 | 92 | 2 |
| Human-computer interaction | 41 | 41 | 2 |
| Information theory | 89 | 89 | 2 |
| High-energy theory and gravity | 148 | 148 | 2 |
| Statistical physics | 73 | 73 | 2 |
| Condensed matter | 121 | 121 | 2 |
| Particle physics | 109 | 109 | 2 |
| Nuclear physics | 29 | 29 | 2 |
| Quantum information and computing | 221 | 221 | 2 |
| Optics and atomic physics | 59 | 59 | 2 |
| Fluids and plasma | 75 | 75 | 2 |
| Biological physics | 11 | 11 | 2 |
| Climate, atmosphere and Earth | 33 | 33 | 2 |
| Cosmology | 34 | 34 | 2 |
| Galaxies | 54 | 54 | 2 |
| Exoplanets and planetary science | 31 | 31 | 2 |
| High-energy astrophysics | 59 | 59 | 2 |
| Stars and the Sun | 53 | 53 | 2 |
| Chemical physics | 37 | 37 | 2 |
| Materials science | 104 | 104 | 2 |
| Soft matter and polymers | 26 | 26 | 2 |
| AI for chemistry and materials | 42 | 42 | 2 |
| Biochemistry | 28 | 24 | 2 |
| Pharmacology and drug discovery | 5 | 5 | 2 |
| Computational and systems biology | 101 | 99 | 2 |
| Neuroscience | 105 | 102 | 2 |
| Genetics and genomics | 57 | 53 | 2 |
| Cell and molecular biology | 85 | 79 | 2 |
| Immunology and microbiology | 96 | 91 | 2 |
| Cancer biology | 22 | 20 | 2 |
| Ecology and evolution | 75 | 72 | 2 |
| Plant biology | 20 | 18 | 2 |
| Bioengineering and synthetic biology | 32 | 28 | 2 |
| Mathematical biology (arXiv) | 33 | 33 | 2 |
| Epidemiology | 7 | 3 | 1 |
| Infectious diseases | 3 | 1 | 0 |
| Public and global health | 13 | 8 | 2 |
| Psychiatry and neurology | 16 | 14 | 2 |
| Oncology | 4 | 1 | 1 |
| Health informatics and medical AI | 2 | 0 | 0 |
| Econometrics and applied economics | 22 | 22 | 2 |
| Economic theory | 16 | 16 | 2 |
| Game theory and algorithmic economics | 24 | 24 | 2 |
| Mathematical finance | 17 | 17 | 2 |
| Financial markets | 20 | 20 | 2 |
| Signal processing | 68 | 68 | 2 |
| Audio and speech | 25 | 25 | 2 |
| Control systems | 90 | 90 | 2 |

<!-- {% endraw %} -->
