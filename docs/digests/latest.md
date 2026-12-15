# Research digest · 2026-12-15
<!-- {% raw %} -->

New papers posted from about 2026-12-14 to 2026-12-15 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)** (Combinatorics): The paper studies a way of generating random networks of n nodes where networks containing fewer groups of r fully connected nodes are more likely. The authors prove that, as the network gets large, a typical random network almost surely splits into r-1 groups with no connections inside each group. They also show that the model's large-scale behaviour does not depend on how strong the preference is, as long as it is positive.
- **[Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)** (Systems and networking): The paper asks whether AI coding agents can design computer chip components as well as the best human-published designs. The authors built a set of fifteen design tasks, written by PhD students, and tested six AI agents on them in simulation. They report that the agents usually produced working designs and often beat older published designs, but rarely beat improved versions of those designs that the agents could not have seen.
- **[On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)** (Topology): Shape-analysis tools can describe the holes and loops in a cloud of data points, but usually ignore which points belong to which class. This paper asks whether adding information about how differently colored groups of points are arranged relative to each other actually helps with practical prediction tasks. The authors report that, across synthetic and real datasets, this added information gave better results than the standard shape summaries, with the gains checked by statistical significance tests.

## Probability

### [Spectral asymptotics for a class of integro-differential equations arising in the theory of fractional-Green Gaussian processes](https://arxiv.org/abs/2612.20942)
*Pavel Chigansky, Marina Kleptsyna, Alexander I. Nazarov et al.* · `math.SP` · arXiv:2612.20942v1 · relevance 0.25

- **In one sentence**: The paper derives two-term eigenvalue asymptotics for a class of integro-differential spectral problems that govern L2-small ball probabilities of fractional-Green Gaussian processes, generalizing a method of Chigansky and Kleptsyna (2018).
- **In plain words**: The paper studies random curves that are built from fractional Brownian motion, a smooth-ish random walk type process, by integrating it several times. It asks how likely such a random curve is to stay very close to zero in an overall squared-distance sense. The authors answer this by finding the leading and next-order terms of the sequence of characteristic numbers (eigenvalues) of an associated equation.
- **Why it matters**: Small-ball probabilities describe how a random process behaves when it is constrained to stay near zero, and they matter for statistics and inference with Gaussian processes. The text only describes the mathematical result and the extension of an earlier method; it does not state applications beyond this setting, so any wider connections are unclear from the text.
- **Background needed**: - Gaussian process: a random function whose values follow a bell-curve (normal) distribution jointly.
- Fractional Brownian motion: a generalization of Brownian motion with a tunable memory/roughness parameter.
- Small-ball probability: the chance a random function stays within a small radius of zero in a chosen norm (here L2).
- Integro-differential equation: an equation mixing derivatives and integrals of an unknown function.
- Eigenvalue asymptotics: describing how the eigenvalues (special numbers attached to the equation) behave for large index, here to two terms of precision.
- Reference method: Chigansky and Kleptsyna (2018), whose approach this work extends. · level: research-level

<details><summary>Original abstract</summary>

We study spectral problems for integro-differential equations arising in the problem of $L_2$-small ball probabilities of the fractional-Green Gaussian processes similar to $m$ times integrated fractional Brownian motion. We generalize the method suggested in [Chigansky, Kleptsyna, 2018], and obtain the two-term eigenvalue asymptotics for such equations.

</details>

### [On the identifiability of autonomous stochastic differential equations from time marginals](https://arxiv.org/abs/2612.19814)
*Penghao Yu, Qianxiao Li* · `math.PR` · arXiv:2612.19814v1 · relevance 0.20

- **In one sentence**: The paper asks whether the time-indexed marginal distributions of an autonomous SDE started from a single initial density uniquely determine its state-dependent drift and diffusion matrix, and shows this holds generically (comeager set of initial densities) and, for heat flow on the flat torus, on an L1-open dense set.
- **In plain words**: The paper studies a randomly moving system, described by a stochastic differential equation, that starts from one known spread of possible positions. If you only observe how that spread of positions looks at each later time, can you work out the rules that drive the motion? The authors show that for almost all starting spreads (in a precise mathematical sense), the observed snapshots pin down the rules uniquely, and that for a special case, heat flow on a torus, the set of good starting spreads is larger and open.
- **Why it matters**: Recovering the hidden dynamics of a system from snapshots of its distribution over time is a practical inverse problem that arises in modelling and data science. The text reports a theoretical guarantee plus numerical experiments supporting recovery in practice, but the summary above is limited to what the abstract states; the wider significance and connections are not described in the text.
- **Background needed**: - Stochastic differential equation (SDE): a model of a system whose state evolves with a deterministic push (drift) plus random noise (diffusion).
- Drift and diffusion matrix: the state-dependent push and the strength and direction of the noise.
- Marginal law at time t: the probability distribution of the state at that fixed time.
- Identifiability: whether the observed data determine the model parameters uniquely.
- Comeager set: a set that is "generic" in the Baire category sense, meaning its complement is small in a topological way; it is weaker than full measure in general.
- Uniform ellipticity: a non-degeneracy condition that the noise spreads the state in all directions with bounded strength.
- Heat flow on a flat torus: diffusion on a periodic space (like a square with opposite edges glued).
- BC^2 and L1 norms: measures of smoothness and integrability used to define the space of starting densities. · level: research-level

<details><summary>Original abstract</summary>

For a system driven by an autonomous stochastic differential equation, we study whether the marginal laws over time from a single initial distribution determine the state-dependent drift and diffusion matrix. For SDE in $\mathbb R^d$, considering initial densities in $BC^2(\mathbb R^d)$ equipped with the $\|\cdot\|_{BC^2}+\|\cdot\|_{L^1}$ norm, we prove that for each SDE with sufficiently smooth drift and diffusion satisfying uniform ellipticity, a comeager set of initial densities generates marginals that uniquely identify the SDE. We also prove that for special cases, such as heat flow on the flat torus, such set of initial densities can be strengthened from being comeager to being $L^1$-open and dense. Numerical experiments support the recovery of the dynamics in practice.

</details>

## Differential geometry

### [The sharp isoperimetric inequality for minimal surfaces in arbitrary codimension](https://arxiv.org/abs/2612.22244)
*Yuxiang Li, Yunqing Wu, Jie Zhou* · `math.DG` · arXiv:2612.22244v1 · relevance 0.28

- **In one sentence**: The paper proves the sharp isoperimetric inequality 4πA ≤ L² for compact immersed minimal surfaces in R^n for every codimension n ≥ 2, with equality exactly for embedded round planar disks, and also derives corresponding sharp Sobolev inequalities.
- **In plain words**: The paper studies soap-film-like surfaces, the shapes that minimize area locally, when they sit in spaces of any dimension. It proves a sharp limit relating a surface's area A to the length L of its boundary curve: the area can be no larger than L²/(4π). The only case where this limit is reached is a flat round disk, and the authors also derive matching sharp versions of related Sobolev-type inequalities.
- **Why it matters**: Isoperimetric inequalities, which bound area by boundary length, are a classic core question in geometry, and sharpness results of this kind show exactly which shapes are extremal. The text does not say how the proof works or what broader consequences follow, so its wider significance beyond this result is unclear from the abstract alone.
- **Background needed**: - Minimal surface: a surface that is critical for area under small changes, like a soap film with no pressure difference across it.
- Immersed surface: a surface allowed to pass through itself in the ambient space, rather than being a non-intersecting embedding.
- Codimension: how many extra dimensions the surface sits in beyond its own; here the ambient space R^n can have any dimension n ≥ 2.
- Isoperimetric inequality: a bound relating area enclosed to boundary length; the flat round disk of radius r gives the equality case with A = πr², L = 2πr.
- Sharp inequality: one whose constant cannot be improved, with equality attained by specific shapes.
- Sobolev inequality: a family of bounds relating a function's size to the size of its derivatives, here adapted to these surfaces. · level: research-level

<details><summary>Original abstract</summary>

We prove the sharp isoperimetric inequality $4\pi A\le L^2$ for compact immersed minimal surfaces in $\R^n$ for every $n\ge 2$. Equality characterizes embedded round planar disks. We also obtain corresponding sharp Sobolev inequalities.

</details>

### [Inspections of Isotropic Curvature in Left Invariant Sprays](https://arxiv.org/abs/2612.21133)
*Aleksi T. Kovanen* · `math.DG` · arXiv:2612.21133v1 · relevance 0.24

- **In one sentence**: The paper characterizes when left invariant sprays on Lie groups have isotropic Riemann curvature operator, reducing the question to the Lie algebra, giving a complete answer for bi-invariant sprays, and using an operator ansatz to build and test further examples.
- **In plain words**: The paper studies a kind of geometric space (a spray, a generalization of a Riemannian metric on a symmetric-looking group of transformations) and asks when its curvature looks the same in every direction, which is called isotropic curvature. The authors show this property can be checked inside the group's associated algebra, which is a simpler linear structure. They give a full answer for one special family (bi-invariant sprays) and build more examples for the general case.
- **Why it matters**: Isotropic curvature is a classical condition in differential geometry, and a clean algebraic test for it on Lie groups makes such examples easier to find and check. The text does not say what wider applications this connects to, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Lie group: a smooth space that is also a group, such as rotations, with a matching linear object called its Lie algebra.
- Spray: a generalization of a Riemannian metric (a way of measuring lengths and angles) that defines geodesics without requiring a full metric.
- Riemann curvature operator: a linear map that encodes how space bends in each plane of directions.
- Isotropic curvature: the bending is the same in every direction, so the curvature operator is a multiple of a fixed standard form.
- Bi-invariant: the structure is unchanged by multiplying on the left or right by group elements, which makes it especially symmetric.
- Operator ansatz: an assumed form for an operator, used to construct examples that can be analyzed algebraically. · level: research-level

<details><summary>Original abstract</summary>

The concern of this paper is when a left invariant spray on a Lie group exhibits isotropic curvature. That is, when its Riemann curvature operator is isotropic. We first show that this quality is determined in the Lie algebra of the Lie group. We use this to localize the study to the Lie algebra and from there develop algebraic characterizations of isotropic curvature. For the bi-invariant spray of a Lie group, we give a complete characterization. For the broader case, we use an operator ansatz to build left invariant sprays that may be approached algebraically. This gives us more characterizations and examples of isotropic curvature among the left invariant sprays.

</details>

## Partial differential equations

### [Regularity theory for nonhomogeneous nonlocal equations with degenerate weights](https://arxiv.org/abs/2612.22659)
*Sanjit Biswas, Prashanta Garain* · `math.AP` · arXiv:2612.22659v1 · relevance 0.20

- **In one sentence**: The paper proves regularity results (local boundedness, Harnack and weak Harnack inequalities, local Hölder continuity, and semicontinuity) for solutions of nonhomogeneous purely nonlocal quasilinear equations driven by a weighted fractional p-Laplacian with Muckenhoupt A_p weights, using De Giorgi–Moser techniques.
- **In plain words**: This is a mathematics paper about a family of equations that describe how a quantity spreads or settles when its behavior at one point depends on values across a wider region, with the spreading rate varying from place to place. The authors give conditions on the right-hand side of the equation under which solutions are guaranteed to be well behaved: bounded, smooth in a Hölder sense, and satisfying Harnack-type comparison inequalities. The text says these results extend existing theory to the nonhomogeneous case and also give new weak Harnack and semicontinuity results even for the simpler homogeneous equation.
- **Why it matters**: Regularity results of this kind tell us which solutions can be trusted to be controlled and continuous, which is a basic requirement before such equations are used in analysis or modeling. The abstract frames the contribution as a significant extension of the nonlocal weighted theory, but it does not describe applications, so its wider reach is unclear from the text alone.
- **Background needed**: - Partial differential equations (PDEs): equations relating a function to its rates of change; here the solution is a function on a domain.
- Nonlocal operator: the value at a point depends on values across the whole region, not just nearby points (fractional operators of order s in (0,1)).
- p-Laplacian: a nonlinear generalization of the Laplace operator whose behavior is governed by an exponent p in (1, infinity).
- Muckenhoupt A_p weights: a class of weight functions that vary in size from place to place while keeping certain averaging properties; they make the analysis possible.
- Regularity: properties such as boundedness and Hölder continuity that guarantee solutions are not wildly irregular.
- Harnack inequality: a result saying a nonnegative solution's values at nearby points are comparable to each other.
- De Giorgi–Moser theory: a classical toolkit for deriving these regularity estimates from energy-type inequalities. · level: research-level

<details><summary>Original abstract</summary>

In this article, we establish regularity results for the following class of purely nonlocal weighted quasilinear equations induced by the fractional $p$-Laplace operator with Muckenhoupt $A_p$ weights $w$, that is $$ (-\Delta_{p,w})^s\,u=\mathcal{F}(x,u)\text{ in }\Omega, $$ where $(-\Delta_{p,w})^s$ is the weighted fractional $p$-Laplace operator and $\Omega\subset \mathbb{R}^n$ is a bounded domain with $n\geq 2$, and the parameters $s\in(0,1)$,\, $p\in(1,\infty)$. We provide sufficient conditions on the nonhomogeineity $\mathcal{F}$ to deduce regularity results including local boundedness, Harnack inequalities, local H\"older continuity, and semicontinuity properties. These results significantly advances the regularity theory for nonlocal weighted equations by addressing the nonhomogeneous setting and establishing new weak Harnack inequalities and semicontinuity results even for the associated homogeneous equation. Our approach is based on the De-Giorgi-Moser theory.

</details>

### [Generic regularity for the classical obstacle problem in dimension six](https://arxiv.org/abs/2612.20733)
*Yuanyang Hu* · `math.AP` · arXiv:2612.20733v1 · relevance 0.17

- **In one sentence**: The paper proves Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six: for almost every parameter in a suitable family of solutions, the interior free boundary is locally real analytic.
- **In plain words**: The obstacle problem asks for the shape of an elastic membrane pressed against a fixed obstacle, and the boundary between the touching and non-touching regions is the free boundary. This paper studies that boundary in six-dimensional space for a continuous family of such solutions. It shows that for almost every value of the family's parameter, the boundary is smooth in the strong sense of being locally real analytic.
- **Why it matters**: Schaeffer's conjecture asks that such free boundaries be smooth for generic parameters, so this settles it in one specific dimension, six. The text does not say how the result extends to other dimensions, so its wider reach is unclear from the abstract alone.
- **Background needed**: - Obstacle problem: finding the lowest-energy surface constrained to stay above a fixed obstacle, a standard model in calculus of variations.
- Free boundary: the unknown interface between the region where the constraint is active (contact) and where it is not.
- Regularity: how smooth a boundary or solution is; locally real analytic means it equals a convergent power series near each point, which is very smooth.
- Generic: holds for all parameter values except a set of measure zero (for example, all but a negligible set of parameters).
- Dimension six: the number of spatial variables; results often depend on dimension.
- Schaeffer's conjecture: a 1970s-era prediction that generic free boundaries are regular; the abstract gives only the statement, not the history. · level: research-level

<details><summary>Original abstract</summary>

We prove Schaeffer's generic regularity conjecture for the classical obstacle problem in dimension six. For continuous increasing families of solutions whose boundary data increase at least linearly on compact subsets of their positivity sets, the interior free boundary is locally real analytic for almost every parameter.

</details>

## Harmonic analysis

### [The Lebesgue Differentiation Theorem under Renorming in Infinite Dimensions](https://arxiv.org/abs/2612.20851)
*Zhouzhe Wang* · `math.FA` · arXiv:2612.20851v1 · relevance 0.17

- **In one sentence**: The paper gives necessary and sufficient conditions for the Lebesgue differentiation theorem to hold in infinite-dimensional Banach spaces after replacing the norm with an equivalent one (renorming), and relates this to dimension-free estimates in harmonic analysis.
- **In plain words**: The paper studies whether a classical rule about averaging a function over shrinking balls still gives the right answer when the space has infinitely many dimensions and the way distance is measured is changed. The authors state that they find exact conditions under which this works, and say the results also give an infinite-dimensional reading of estimates that do not depend on the number of dimensions. The text provided is only the abstract, so the specific conditions and proofs are not described here.
- **Why it matters**: It is presented as a first step linking measure theory in infinite dimensions with the geometry of Banach spaces, a connection that could matter for both fields. How far it goes beyond this framing cannot be judged from the abstract alone.
- **Background needed**: - Lebesgue differentiation theorem: averages of a function over small balls around a point converge to the function's value at that point, almost everywhere.
- Banach space: a complete normed vector space; here possibly infinite-dimensional.
- Equivalent renorming: changing the norm to a different one that gives the same notion of convergence and boundedness, so the space is unchanged topologically but its geometry (shapes of balls) changes.
- Dimension-free estimates: bounds that do not grow with the number of dimensions, a central theme in harmonic analysis.
- Measure theory in infinite dimensions: the difficulty that there is no standard analogue of Lebesgue measure in infinitely many dimensions. · level: research-level

<details><summary>Original abstract</summary>

This paper constitutes a first step toward establishing a connection between measure theory in infinite dimensions and the geometry of Banach spaces. To this end, we establish necessary and sufficient conditions for the validity of the Lebesgue differentiation theorem under arbitrary equivalent renormings of infinite-dimensional spaces. Our results also provide an infinite-dimensional interpretation of dimension-free estimates in classical harmonic analysis.

</details>

### [On maximal Fourier multipliers over dyadic blocks](https://arxiv.org/abs/2612.22207)
*Anna Kamont, Grigori A. Karagulyan, Michael T. Lacey* · `math.CA` · arXiv:2612.22207v1 · relevance 0.17

- **In one sentence**: The paper shows that maximal operators built from Fourier projections onto unions of dyadic rectangles in R^d have the same L^p and weak L^p norms, up to constants depending only on d and p, as the corresponding maximal operators for the d-dimensional Haar system, and derives a sharp (log N)^{d/2} bound for maximal operators over N dyadic block multipliers.
- **In plain words**: The paper studies how large a "maximum over many filters" operator can be when each filter keeps only certain frequency blocks of a signal. It shows that for block-shaped frequency filters, the size of this maximum can be controlled by the simpler, well-understood Haar wavelet case. The authors also state the matching sharp growth rate, (log N)^{d/2}, for taking the maximum over N such block filters.
- **Why it matters**: Fourier multipliers and their maximal versions are central tools in harmonic analysis, and transference results that reduce a hard frequency-side question to a simpler wavelet model can be a useful technique. The text does not indicate further connections, so the wider significance is uncertain from this summary alone.
- **Background needed**: - Fourier projection: keeping only the parts of a signal whose frequencies lie in a chosen set G.
- Dyadic rectangle: a box in frequency space whose side lengths are powers of 2 (in each coordinate, the range doubles).
- Maximal operator: take many operators, apply each to the same input, and report the pointwise largest output in absolute value.
- L^p and weak L^p norms: standard measures of how large an operator can make a function, in the sense of integrability exponent p.
- Haar system: a simple family of square-wave wavelets, used as a basic model whose behaviour is well understood.
- Transference principle: a method that transfers an estimate proved for one family of operators to another family with comparable bounds.
- Big-O style growth in N: (log N)^{d/2} describes how the bound grows as the number N of block multipliers increases. · level: research-level

<details><summary>Original abstract</summary>

Let $\{G_k\}_{k\ge1}$ be a sequence of subsets of $\mathbb{R}^d$, each of which is a union of dyadic rectangles $D_{\mathbf{n}}=\{\xi:\ 2^{n_j}<|\xi_j|\le 2^{n_j+1},\ 1\le j\le d\}$, $\mathbf{n}\in\mathbb{Z}^d$, and let $\mathcal{T}_{G_k}$ be the Fourier projection $\widehat{\mathcal{T}_{G_k}f}=\mathbf{1}_{G_k}\widehat f$. We prove that the maximal operator $\mathcal{T}^*f=\sup_k|\mathcal{T}_{G_k}f|$ has the same $L^p$ and $L^{p,\infty}$ operator norms, up to constants depending only on $d$ and $p$, as the corresponding maximal operator $\mathcal{H}^*f=\sup_k|\sum_{\mathbf{n}:\,D_{\mathbf{n}}\subset G_k}\Delta H_{\mathbf{n}} f|$ associated with the $d$-dimensional Haar system, where $\Delta H_{\mathbf{n}}$ is the orthogonal projection onto the $\mathbf{n}$-th block of Haar functions. More generally, the same transference principle holds for an arbitrary family of multipliers that are constant on dyadic rectangles, and for a broad class of kernel operators. As applications we obtain the sharp bound $(\log N)^{d/2}$ for the maximal operators over $N$ dyadic block multipliers on $\mathbb{R}^d$.

</details>

## Complex analysis

### [Measured uniformization on the Demailly-Semple tower](https://arxiv.org/abs/2612.22871)
*Florian Rettaroli* · `math.CV` · arXiv:2612.22871v1 · relevance 0.17

- **In one sentence**: The paper builds Riemann surfaces from positive dd^c-closed currents on the Demailly-Semple tower of a compact complex manifold with a holomorphic subbundle, and uses them to derive a curvature bound for jets, Demailly's conjecture on negative jet curvature, and a hyperbolicity criterion for compact Kähler manifolds via the geometric index of Dinh, Nguyen and Vu.
- **In plain words**: The paper is about when a complex space can be understood through families of smooth curves that wrap around it, which is a question about how "hyperbolic" (negatively curved in a complex sense) a space is. The authors turn certain mathematical measures on this space into random families of curves and then into a measure on disks. From this they derive a curvature bound and a criterion for hyperbolicity for compact Kähler manifolds.
- **Why it matters**: Hyperbolicity of complex manifolds is a long-standing theme linking complex geometry, dynamics and the study of entire curves, and Demailly's conjecture is a well-known open question in this area. The text claims the paper deduces the conjecture and proves an equivalence for tangent bundles of compact Kähler manifolds, but I have only the abstract, so I cannot judge how far these claims reach or how they have been received.
- **Background needed**: - Complex manifold: a space that locally looks like complex-number coordinates, with smooth curves in it called Riemann surfaces.
- Holomorphic subbundle: a smoothly varying subspace of the tangent directions at each point, here of positive rank.
- Jets and the Demailly-Semple tower: spaces that record how curves pass through points to higher and higher order, with a lift from each level to the next.
- Currents: generalised measures-like objects used to describe curvature and positivity; dd^c-closed refers to a specific compatibility condition.
- Hyperbolicity: roughly, the space carries no entire curves (curves defined on the whole complex plane), analogous to negative curvature; the universal covering disk is the model.
- Kähler: a compatibility condition between the complex and Riemannian structure.
- Demailly's conjecture: a statement that negative curvature of jets should hold for subbundles of hyperbolic manifolds.
- Limiting degree and geometric index: numerical invariants from the cited work of Dinh, Nguyen and Vu. · level: research-level

<details><summary>Original abstract</summary>

Let $X$ be a compact complex manifold and $V\subset T_X$ a holomorphic subbundle of positive rank. We show how to recover a family of Riemann surfaces from a compatible system of positive directed $dd^c$-closed currents on the Demailly-Semple tower of $(X,V)$. The traces of the currents give a probability distribution on Taylor series of local graphs. If the tautological degrees are bounded above, almost every series converges. Moving the centre along a convergent graph and along its successive lifts gives a surface of immersed curve germs at each level. A cusp in $X$, for instance, may already be smooth on the first lift. Tangent lift embeds each surface as an open subset of the next. Their union is a Riemann surface over $X$. If, in addition, $(X,V)$ is hyperbolic, we take the universal covering disk of each such surface. We pass from base area to Poincar\'e area and average over rotations. This gives a stationary measure on the projected disks. Its mass is half the limiting degree. If the system is extreme, logarithmic averages of the lifts of a single disk recover all the currents simultaneously. The least limiting degree gives the optimal curvature bound for the dual tautological bundles in the directed directions. We deduce Demailly's conjecture on negative jet curvature for holomorphic subbundles. For $V=T_X$ and $X$ compact K\"ahler, we prove that hyperbolicity is equivalent to positivity of the geometric index of Dinh, Nguyen and Vu.

</details>

### [The Denjoy-Wolff Theorem for Hilbert Geometries](https://arxiv.org/abs/2612.21224)
*Bas Lemmens, Cormac Walsh* · `math.MG` · arXiv:2612.21224v1 · relevance 0.14

- **In one sentence**: The paper proves a conjecture of Karlsson and Nussbaum: for a fixed-point-free nonexpansive map on a finite-dimensional Hilbert metric space, all accumulation points of every orbit lie in a single convex subset of the boundary, an analogue of the Denjoy-Wolff theorem.
- **In plain words**: The paper studies what happens when you repeatedly apply a rule that moves points inside a bounded convex region without ever settling on a fixed point. It shows that the places where these repeated sequences of points end up crowding together all fall within one convex piece of the region's outer edge. The author says the proof was found with the help of AI tools.
- **Why it matters**: It settles a conjecture that was posed independently by two researchers and is modelled on a classical result from complex dynamics. The connection to the wider theory of distance-preserving-type maps is the main reason it matters, though the text itself does not discuss further applications.
- **Background needed**: - Hilbert metric: a way of measuring distance inside a convex region whose edge is included as the limit of distances, so that distances blow up near the boundary.
- Nonexpansive map: a map that never increases distances between points.
- Orbit: the sequence of points obtained by applying a map again and again starting from one point.
- Accumulation point: a limit point that a sequence keeps coming arbitrarily close to.
- Fixed-point-free: the map never leaves any point in place.
- Denjoy-Wolff theorem: a classical result in complex analysis saying that iterates of a holomorphic self-map of the disk without a fixed point in the disk converge to a single boundary point.
- Convex set: a region where the straight segment between any two of its points also lies inside it. · level: research-level

<details><summary>Original abstract</summary>

Given a fixed-point-free nonexpansive mapping $f$ on a finite-dimensional Hilbert metric space $D$, it is known that all accumulation points of each orbit $\mathcal{O}(f;x)=\{f^n(x): n\geq 0\}$ lie inside $\partial D$. In analogy to the classical Denjoy-Wolff theorem in complex dynamics, it was conjectured by Karlsson and Nussbaum independently that there exists a convex subset of $\partial D$ that contains all the accumulation points of all orbits. In this note we present a proof of this conjecture, which was discovered using AI tools.

</details>

## Operator algebras and spectral theory

### [Primeness for von Neumann algebras arising from negatively curved groups](https://arxiv.org/abs/2612.21612)
*Ionut Chifan* · `math.OA` · arXiv:2612.21612v1 · relevance 0.30

- **In one sentence**: The paper proves that group von Neumann algebras of countable nonamenable exact groups with an unbounded quasi-cocycle into a mixing weakly-ℓ² representation (including all exact acylindrically hyperbolic groups) are prime, and establishes the infinite-index conjecture from CKP for these groups and their group measure space analogues.
- **In plain words**: The paper studies a class of infinite algebraic objects built from groups of symmetries, called von Neumann algebras. It asks whether such an object can be split into two independent, non-trivial tensor-product pieces, and shows that for a broad class of "negatively curved" groups it cannot. The authors also extend this result to a related family of algebras built from measure-preserving actions of the same groups.
- **Why it matters**: Primeness results settle whether these algebras have a hidden product structure, which is a basic structural question in the field. The text does not discuss applications beyond operator algebras, so its wider significance is unclear from this excerpt alone.
- **Background needed**: - Group: a set of symmetries with a composition rule; "countable" means it can be listed one by one.
- Von Neumann algebra: an infinite-dimensional algebra of operators, the quantum-style analogue of a space of measurable functions.
- Tensor product: a way of combining two systems into one; a algebra is "prime" if it cannot be written this way as two non-trivial (diffuse) pieces.
- Amenable / exact / hyperbolic groups: technical classes of groups; "negatively curved" and acylindrically hyperbolic refer to groups with tree-like geometry.
- Quasi-cocycle and mixing representation: tools from geometric group theory and representation theory used to detect this geometry.
- Spectral gap: a technical estimate from earlier work that the argument builds on. · level: research-level

<details><summary>Original abstract</summary>

We prove that the group von Neumann algebra $\mathrm L(G)$ of every countable nonamenable exact group $G$ admitting an unbounded quasi-cocycle into a mixing weakly-$\ell^2$ orthogonal representation is prime, i.e., it cannot be decomposed as a tensor product of two diffuse von Neumann algebras. In fact, we establish the stronger infinite-index conjecture from \cite{CKP} for all exact groups in this class, as well as its analogue for group measure space von Neumann algebras $L^\infty(X,\mu)\rtimes G$ arising from free ergodic probability measure preserving actions $G\curvearrowright(X,\mu)$. In particular, our results apply to all countable exact acylindrically hyperbolic groups. Our approach combines techniques from geometric group theory developed in \cite{DGO,HO} and the spectral gap argument from \cite{CS} with a new averaging technique over one tensor factor.

</details>

### [On coherent states on quantum groups](https://arxiv.org/abs/2612.20516)
*Piotr M. So{\l}tan* · `math.OA` · arXiv:2612.20516v1 · relevance 0.21

- **In one sentence**: A streamlined C*-algebraic treatment of coherent states on compact quantum groups (stabilizer subgroups, resolution of identity, reproducing kernels), extended to an example on the non-compact quantum group E_q(2) built from an infinite-dimensional representation.
- **In plain words**: Coherent states are special "best-behaved" states of a physical or mathematical system, often used to describe how a system's symmetries act on it. This paper gives a clean, self-contained account of this idea for quantum groups, which are noncommutative generalizations of symmetry groups. It then builds an example on a non-compact quantum version of the Euclidean motion group E(2) and studies its symmetry subgroup and reproducing kernel.
- **Why it matters**: The text presents the work as a streamlined reference and as a worked example in a harder, non-compact setting where operator-algebra technicalities arise. The abstract does not claim wider applications, so its connections beyond this area are unclear from the text alone.
- **Background needed**: - Quantum group: a noncommutative analogue of a symmetry group, described through operator algebras (C*-algebras).
- Compact vs. non-compact: compact groups are "bounded" symmetry groups; non-compact ones (like the plane's motion group) are not, which makes analysis harder.
- Coherent state: a special state generated by applying symmetry transformations to a fixed vector; a family of them can reconstruct the whole space.
- Stabilizer subgroup: the set of symmetries that leave a given state unchanged.
- Resolution of identity: an integral over coherent states that reproduces the identity operator.
- Reproducing kernel: a function encoding how coherent states overlap, used to reconstruct functions from their values.
- Background in functional analysis, representation theory, and noncommutative geometry helps. · level: research-level

<details><summary>Original abstract</summary>

We present a self-contained and thoroughly streamlined account of the theory of coherent states on compact quantum groups on $\mathrm{C}^*$-algebra level specifically addressing issues such as the stabilizer (quantum) subgroup of a state and the corresponding quantum homogeneous space, the resolution of identity and the reproducing kernel associated with a family of coherent states. Next, motivated by this theory we construct an example of a family of coherent states on the non-compact locally compact quantum group $\mathrm{E}_q(2)$. There coherent states arise from a vector in an infinite-dimensional irreducible representation of $\mathrm{E}_q(2)$. We study the stabilizer subgroup prove the resolution of identity formula and discuss the behavior of the associated reproducing kernel paying close attention to various technical issues arising in the operator algebraic framework.

</details>

## Algebra

### [A sharp nilpotency bound for flat symplectic Lie algebras](https://arxiv.org/abs/2612.22919)
*Charif Bourzik, Othmane Dani, Mehdi Nabil et al.* · `math.DG` · arXiv:2612.22919v1 · relevance 0.25

- **In one sentence**: The paper proves that flat symplectic Lie algebras have nilpotency class at most four, characterizes flatness for split cotangent extensions of left-symmetric algebras, and gives an 18-dimensional example of class exactly four showing the bound is sharp.
- **In plain words**: The paper studies a special family of mathematical structures built from a space with a symplectic form (a way of measuring area in pairs of directions) and a compatible multiplication rule. It shows that every structure in this family is "nilpotent" to a limited depth, meaning repeated brackets of elements eventually vanish, and that the depth is at most four. The authors also build an explicit 18-dimensional example that reaches depth exactly four, so the limit cannot be lowered.
- **Why it matters**: A sharp bound settles exactly how far the structure can go, which is useful for classifying these algebras. The text does not say more about wider applications, so any connection beyond this specialist area is unclear from the abstract alone.
- **Background needed**: - Lie algebra: a vector space with a bracket operation that is antisymmetric and satisfies the Jacobi identity; it models infinitesimal symmetries.
- Nilpotency class: how many nested brackets it takes before everything becomes zero; a smaller class means a simpler structure.
- Symplectic form: a non-degenerate skew-symmetric pairing, the structure behind phase space in classical mechanics.
- Symplectic Lie algebra: a Lie algebra equipped with a compatible symplectic form.
- Left-symmetric (pre-Lie) algebra: a multiplication with a particular associativity-type identity, which is tied to flat affine structures.
- Flat: here, the symplectic form induces a left-symmetric product.
- Cotangent extension: a standard construction that builds a bigger symplectic space from a smaller algebra and its dual.
- Sharp bound: a limit that is attained by an example, so it cannot be improved. · level: research-level

<details><summary>Original abstract</summary>

A symplectic Lie algebra is called flat if its natural symplectic product is left-symmetric. In this paper, we prove that every flat symplectic Lie algebra has nilpotency class at most four. Moreover, we characterize flatness for split cotangent extensions of left-symmetric algebras. Finally, using this characterization, we construct an explicit $18$-dimensional example whose nilpotency class is exactly four, showing that the bound is sharp.

</details>

### [The universal cosovereign Hopf algebras of Kac type are distribution separated](https://arxiv.org/abs/2612.22076)
*Julien Bichon (LMBP)* · `math.QA` · arXiv:2612.22076v1 · relevance 0.23

- **In one sentence**: The paper proves that the universal cosovereign Hopf algebras of Kac type are distribution separated, meaning their augmentation ideal is residually nilpotent, over an arbitrary base field, extending an earlier complex-field result of Franz, Freslon and Skalski.
- **In plain words**: This is a pure mathematics paper about a family of algebraic objects called Hopf algebras, which are used to describe symmetries. The question is whether a certain structural property holds for them, namely that repeatedly taking a particular kind of sub-piece eventually shrinks to nothing. The author shows that this property holds over any base field, not only the complex numbers where it was previously known.
- **Why it matters**: The text gives only the statement and its scope, so its wider importance is unclear from this excerpt. It appears to matter mainly to specialists in quantum groups and Hopf algebra theory, where such separation properties are used to tell algebras apart; the text does not say more about applications.
- **Background needed**: - Hopf algebra: an algebraic structure combining multiplication and a compatible way of splitting elements, generalising symmetry groups.
- Universal cosovereign Hopf algebra of Kac type: a specific, canonically constructed Hopf algebra from a family studied in quantum symmetry theory.
- Augmentation ideal: the set of elements that vanish under the standard "counting" map to the base field; it is the main object of study here.
- Residually nilpotent: the ideal's powers, intersected in a chain, shrink so that only zero remains; informally, the structure is "separated" from the trivial one.
- Base field: the number system (such as the complex numbers) over which the algebra is built. · level: research-level

<details><summary>Original abstract</summary>

We show that the universal cosovereign Hopf algebras of Kac type are distribution separated, in the sense that their augmentation ideal is residually nilpotent. This holds over any base field, and generalizes a previous result of Franz, Freslon and Skalski, who worked over the field of complex numbers.

</details>

## Representation theory

### [Twisted equivariant HKR theorem and the small quantum group](https://arxiv.org/abs/2612.21171)
*Nicolas Hemelsoet* · `math.QA` · arXiv:2612.21171v1 · relevance 0.17

- **In one sentence**: The paper proves that the twisted HKR isomorphism (Kontsevich, Calaque–Van den Bergh) is compatible with actions of affine algebraic groups on smooth quasi-projective varieties, and deduces that the Bezrukavnikov–Lachowska description of Hochschild cohomology of small quantum group blocks becomes a ring isomorphism after twisting by the Todd class of the parabolic Springer resolution.
- **In plain words**: The paper is about a dictionary between two ways of measuring the same algebraic structure: one from geometry (a space and its shapes) and one from the algebra of a quantum-style symmetry object called the small quantum group. The authors show that a known translation between these two sides still works when a group acts on the space, using a general "naturality" argument, which means the translation respects the group's actions. They then note that a correction factor (the Todd class) must be included for singular blocks, so the translation is only multiplicative after that adjustment.
- **Why it matters**: The result sharpens a known correspondence between representation theory and geometry, and it shows that a multiplicative structure is preserved only after a specific correction in general. The text does not say how far the consequences reach beyond this correspondence, so its wider significance is unclear from the excerpt alone.
- **Background needed**: - Representation theory: the study of symmetry groups through how they act on vector spaces.
- Algebraic group: a group whose elements are described by polynomial equations, such as matrix groups.
- Smooth quasi-projective variety: a well-behaved geometric space described by polynomial equations, with no sharp corners or self-intersections.
- Hochschild cohomology: an invariant of an algebra that measures its deformations and internal symmetries.
- HKR isomorphism: a classical identification between Hochschild cohomology and geometric objects (polyvector fields) on a space; the "twisted" version adds a correction term.
- Todd class: a geometric correction factor built from the shape of a space, used in index theory.
- Small quantum group: a finite-dimensional algebra at a root of unity, arising in quantum group theory; "blocks" are its indecomposable pieces.
- Springer resolution: a geometric space, a resolution of singularities, linked to the nilpotent cone of a Lie algebra.
- Ring isomorphism: a structure-preserving one-to-one map respecting both addition and multiplication. · level: research-level

<details><summary>Original abstract</summary>

We show that the twisted Hochschild--Kostant--Rosenberg isomorphism of Kontsevich and Calaque--Van den Bergh is compatible with the action of any affine algebraic group on a smooth quasi projective variety. The proof is a naturality argument. As a consequence, the Bezrukavnikov-Lachowska description of the Hochschild cohomology of a block of the small quantum group becomes a ring isomorphism after a twist by the Todd class of the corresponding (parabolic) Springer resolution. For the principal block, this Todd class is trivial, so the untwisted map is already multiplicative; for singular blocks the twist is in general nontrivial, for instance for $T^* \mathbb P^n$ with $n \geq 2$.

</details>

### [Conjugacy quandles, enveloping groups and representation categories](https://arxiv.org/abs/2612.20112)
*Mohamad Maassarani* · `math.GR` · arXiv:2612.20112v1 · relevance 0.14

- **In one sentence**: For finite groups G and H, the paper shows that the conjugacy quandles Conj(G) and Conj(H), their enveloping groups, and their categories of complex finite-dimensional representations are all isomorphic or equivalent together, and that Conj(G) ≅ Conj(H) holds exactly when |G| = |H| and G and H have isoclinic CP covers.
- **In plain words**: The paper studies quandles, which are algebraic structures built from the conjugation operation in a group. It asks whether two different finite quandles can produce the same enveloping group and therefore the same category of representations, and it shows that this cannot happen for quandles of the conjugacy type. In other words, for these quandles, the structure is pinned down by the representation data.
- **Why it matters**: The result sharpens a known question about when different algebraic objects give equivalent tensor categories, which links quandle theory to the representation theory of Hopf algebras. The abstract does not say how far the result extends beyond conjugacy quandles, so its wider reach is unclear from this text alone.
- **Background needed**: - Group: a set with an associative operation, inverses and an identity (e.g. symmetries of a shape).
- Conjugation: in a group, x acting on y gives x y x^{-1}.
- Quandle: a set with a binary operation modeled on conjugation, used to study knot invariants.
- Conjugacy quandle Conj(G): the quandle whose elements are the elements of G, with conjugation as the operation.
- Enveloping group: a group built from a quandle that captures its symmetry structure.
- Representation: a way of realizing a group or algebra as linear maps on a vector space; a tensor category collects these with a compatible product.
- Isoclinic CP covers: a notion from group theory relating groups through central extensions; treat as a technical condition. · level: research-level

<details><summary>Original abstract</summary>

Two finite non-isomorphic quandles can share isomorphic enveloping groups and hence equivalent tensor categories of complex finite dimensional representations. We prove that this is not possible for finite conjugacy quandles of groups. We show that, for $G$ and $H$ finite groups, the following statements are equivalent : $Conj(G)$ is isomorphic to $Conj(H)$, the enveloping groups of $Conj(G)$ and $Conj(H)$ are isomorphic, the categories of finite dimensional complex representations of $Conj(G)$ and $Conj(H)$ are tensor equivalent. We also prove that $Conj(G)$ and $Conj(H)$ are isomorphic if and only if $\vert G \vert=\vert H \vert$ and $G$ and $H$ have isoclinic CP covers.

</details>

## Number theory

### [Arbitrary finite subgroups of Tate-Shafarevich groups over function fields](https://arxiv.org/abs/2612.19829)
*Mridul Biswas, Brendan Creutz* · `math.NT` · arXiv:2612.19829v1 · relevance 0.23

- **In one sentence**: For a global function field k of odd characteristic p and a finite abelian group G of order prime to p, the paper shows infinitely many elliptic curves over k have Tate-Shafarevich group containing a subgroup isomorphic to G, via quadratic twists of base changes of ordinary elliptic curves defined over the constant field.
- **In plain words**: This paper is about elliptic curves, which are smooth curves given by cubic equations and used in number theory and cryptography. Each such curve has an associated group, the Tate-Shafarevich group, that measures how far certain local solutions fail to come together into a global one, and it is hard to say what it can look like. The authors show that, over a function field (a field of rational functions over a finite field, a close cousin of the rational numbers), any finite abelian group of order prime to p can occur inside this group for infinitely many curves.
- **Why it matters**: Knowing which finite groups can appear as Tate-Shafarevich groups is a central open-style question in arithmetic geometry, so a complete realization result for function fields is a substantive addition. The text also notes a consequence for elliptic surfaces over finite fields and their Brauer groups, which is a related invariant; beyond that, the text does not say how far the result extends.
- **Background needed**: - Elliptic curve: a smooth cubic curve with a group structure on its points.
- Tate-Shafarevich group: a finite (usually) abelian group measuring local-to-global failure for an elliptic curve.
- Global function field: the field of rational functions on a curve over a finite field, analogous to the rational numbers.
- Constant field: the finite field over which the function field is defined.
- Ordinary elliptic curve: a curve of a generic type in characteristic p, with a specific p-torsion behavior.
- Quadratic twist: a standard way to produce a new curve from an old one by a square-root-type modification.
- Brauer group: an invariant of a surface related to obstructions to solving equations; the text links it to the same groups.
- Prime to p: the group order has no factor equal to the characteristic p. · level: research-level

<details><summary>Original abstract</summary>

Let $k$ be a global function field of odd characteristic $p$, and $G$ a finite abelian group of order prime to $p$. We show that there are infinitely many elliptic curves over $k$ whose Tate-Shafarevich group contains a subgroup isomorphic to $G$. More precisely, we show that if $E$ is any ordinary elliptic curve defined over the constant field of $k$, then its base change to $k$ has infinitely many quadratic twists with this property. This also gives examples of elliptic surfaces over finite fields whose Brauer groups contain $G$.

</details>

### [Ap\'ery-Beukers irrationality proofs, modular forms, and the Conway-Norton moonshine groups](https://arxiv.org/abs/2612.22798)
*Dan Romik* · `math.NT` · arXiv:2612.22798v1 · relevance 0.19

- **In one sentence**: The paper systematizes Beukers' modular-forms approach to Apéry-style irrationality proofs for odd zeta values, classifies the proofs arising from the group Γ0(6)+6, extends the framework to the 175 Conway-Norton moonshine groups, and reports that only Γ0(6)+6 yields a proof, so ζ(3) is the unique odd zeta value covered.
- **In plain words**: The paper is about proving that certain numbers, the odd zeta values (such as ζ(3)), cannot be written as simple fractions. Apéry did this for ζ(3) using special integer sequences, and Beukers later explained those sequences through modular forms, which are highly symmetric functions. The authors turn that explanation into a systematic method, extend it to a family of 175 symmetry groups from moonshine theory, and report that only one of these groups gives a proof, which singles out ζ(3).
- **Why it matters**: It settles which odd zeta values can be handled by this specific method, giving a sharp answer rather than a partial one. It also links a classic question about irrational numbers to the Conway-Norton moonshine groups, which are connected to the monster group, though the text does not show any further consequences beyond this framework.
- **Background needed**: - Irrational number: a real number that cannot be written as a ratio of two integers.
- Zeta value ζ(3): the sum of 1/n^3 over all positive integers n; Apéry proved in 1978 that it is irrational.
- Modular forms: highly symmetric complex functions with transformation rules under a group of matrices.
- Modular/congruence group: a family of symmetry transformations of the complex plane; Γ0(6)+6 is one such group.
- Conway-Norton moonshine groups: 175 groups related to PSL(2,Z), tied to the monster group in moonshine theory.
- Beukers' method: a way of producing Apéry-type sequences from modular forms. · level: research-level

<details><summary>Original abstract</summary>

Ap\'ery proved the irrationality of $\zeta(3)$ by constructing two integer sequences with certain properties. Beukers found an interpretation for Ap\'ery's sequences as power series expansion coefficients for functions derived from modular forms. We reframe Beukers' approach as a systematic derivation, obtaining a classification of all irrationality proofs for odd zeta values in his modular forms framework associated with the transformation group $\Gamma_0(6)+6$, which reproduces an irrationality-certifying family of modular forms discovered recently by Bortolotto and Oliveira. We then generalize Beukers' framework to the moonshine groups of Conway-Norton, a family of 175 groups commensurable with $\operatorname{PSL}(2,\mathbb{Z})$ that includes the group $\Gamma_0(6)+6$ and underlies the theory of monstrous moonshine. We prove that no moonshine group other than $\Gamma_0(6)+6$ yields an irrationality proof within this generalized framework, and that consequently, $\zeta(3)$ is the unique odd zeta value whose irrationality can be proved using Beukers' method applied to moonshine groups.

</details>

## Algebraic geometry

### [Rouquier dimension of gluings of curve-like categories](https://arxiv.org/abs/2612.20281)
*Yaroslav Khromenkov, Dmitrii Pirozhkov* · `math.AG` · arXiv:2612.20281v1 · relevance 0.26

- **In one sentence**: The paper shows that many ruled surfaces, including C×P^1 and all rational surfaces, have Rouquier dimension two, confirming Orlov's conjecture for them, using fast classical generators for categories built from semi-orthogonal decompositions of curve-type pieces.
- **In plain words**: The paper studies how complicated the bounded derived category of a geometric shape (a smooth projective variety) is, measured by a number called Rouquier dimension. Orlov conjectured this number should equal the shape's dimension, which was already known for curves. The authors show the conjecture holds for many surfaces, including all rational surfaces, by building small generating sets for the relevant categories.
- **Why it matters**: It tests a specific open conjecture in a new class of cases, extending a known result from curves to surfaces. The text does not say how it connects to wider applications, so beyond the field's own questions its significance is unclear from this text alone.
- **Background needed**: - Smooth projective variety: a smooth geometric object (such as a curve or surface) defined by polynomial equations, viewed in projective space.
- Derived category of coherent sheaves: a large algebraic-language category that encodes the geometry of a variety through its sheaves (families of algebraic data on it).
- Rouquier dimension: a measure of how many steps are needed to build every object from a small set of generators; lower means simpler.
- Orlov's conjecture: the proposed equality between this dimension and the geometric dimension of the variety; known for curves.
- Ruled surface: a surface fibred over a curve whose fibres are projective lines; rational surfaces are those birational to the plane.
- Semi-orthogonal decomposition: a way of splitting a triangulated category into simpler pieces that fit together in a controlled order. · level: research-level

<details><summary>Original abstract</summary>

Orlov conjectured in 2009 that for any smooth projective variety $X$ the Rouquier dimension of the bounded derived category of coherent sheaves $D^{b}_{\mathrm{coh}}(X)$ is equal to the dimension of $X$, and proved this conjecture in the case of curves. Using his techniques and their more recent developments, we show that many ruled surfaces, including product surfaces $C \times \mathbb{P}^1$ and all rational surfaces, have Rouquier dimension two and thus satisfy Orlov's conjecture. These surfaces, as well as some higher-dimensional examples, are handled by a construction of fast classical generators for some triangulated categories admitting semi-orthogonal decompositions where all components are derived categories of curves.

</details>

### [Explicit virtual fundamental classes on KSBA moduli spaces of stable surfaces](https://arxiv.org/abs/2612.20337)
*Yunfeng Jiang, Hsian-Hua Tseng* · `math.AG` · arXiv:2612.20337v1 · relevance 0.24

- **In one sentence**: The paper computes explicit examples of virtual fundamental classes on specific KSBA moduli spaces of stable surfaces over the complex numbers, and reports that these examples support a construction of such classes via the moduli stack of lci covers (reference J1).
- **In plain words**: Mathematicians study the space of all possible shapes of a certain family of surfaces, and this space can be badly behaved at singular points. This paper works out concrete cases of a tool that assigns a well-defined "size" or count to such a space despite that messiness. The author reports that these worked examples give strong evidence for one general recipe for building that tool.
- **Why it matters**: Virtual fundamental classes let geometers count solutions to geometric problems on spaces that are not smooth, so a reliable construction matters for enumerative questions. The text is short and gives only the abstract-level claim, so the exact scope of the evidence and how it connects to the cited construction are not clear from this text alone.
- **Background needed**: - Moduli space: a space whose points parametrize geometric objects of a given type (here, surfaces).
- KSBA moduli space: a compactified moduli space of stable surfaces, named after Kollár, Shepherd-Barron and Alexeev.
- Stable surface: a surface with mild singularities and controlled canonical structure, chosen so the moduli space is compact.
- Virtual fundamental class: a substitute for the fundamental class (the "whole space" as a cycle) when the space is singular or has the wrong expected dimension, used to define counts.
- lci (local complete intersection): a mild class of singularities described by a local set of equations.
- Moduli stack: a refined version of a moduli space that also tracks automorphisms of objects.
- Working over C: the surfaces are defined using complex numbers. · level: research-level

<details><summary>Original abstract</summary>

We compute several examples of virtual fundamental classes on specific KSBA moduli spaces over $\CC$. The calculation provides strong evidence for the construction of virtual fundamental classes using moduli stack of lci covers in \cite{J1}.

</details>

## Topology

### [On the Value of Chromatic Information in Persistent Homology](https://arxiv.org/abs/2612.21693)
*Juyoung Cho, Woojin Kim, Hanjin Tak* · `cs.CG` · arXiv:2612.21693v1 · relevance 0.26

- **In one sentence**: An empirical study testing whether the chromatic "six-pack" of persistence diagrams, which encodes how differently colored point classes mingle, improves classification, regression, and ranking over classical persistent homology summaries on synthetic and real datasets.
- **In plain words**: Shape-analysis tools can describe the holes and loops in a cloud of data points, but usually ignore which points belong to which class. This paper asks whether adding information about how differently colored groups of points are arranged relative to each other actually helps with practical prediction tasks. The authors report that, across synthetic and real datasets, this added information gave better results than the standard shape summaries, with the gains checked by statistical significance tests.
- **Why it matters**: Many data problems involve labeled groups of points, so a measure of how those groups interact could be useful. The text only supports a claim of empirical improvement on the tested tasks; it does not show the method generalizes beyond them, and the paper's own scope is limited to evaluation rather than new theory.
- **Background needed**: - Point cloud: a set of data points in space, such as measurements or coordinates.
- Persistent homology: a method that tracks holes, loops and voids in a shape across different scales, summarized in persistence diagrams.
- Persistence diagram: a plot where each feature appears as a point; features that last longer across scales are usually considered more significant.
- Chromatic (colored) persistent homology: an extension where points carry class labels, or "colors", and the method tracks how different colors are arranged.
- Six-pack: a recently proposed set of persistence diagrams that captures interactions between two colors.
- Classification, regression, ranking: standard prediction tasks (predicting a category, a number, or an ordering).
- Statistical significance test: a check on whether an observed difference is likely not due to chance. · level: research-level

<details><summary>Original abstract</summary>

Persistent homology, a central concept in topological data analysis (TDA), provides tools for extracting topological structure from point-cloud data. However, standard constructions in persistent homology largely ignore how different classes or colors of points in a point cloud are arranged relative to one another. This limitation has motivated the development of chromatic persistent homology, within which the six-pack of persistence diagrams or simply the six-pack has recently been proposed. However, whether the inter-color mingling information captured by the six-pack actually improves performance on practical data-analysis tasks beyond what is achieved using classical persistent homology has not yet been systematically investigated. This is the first work to systematically evaluate this question. Namely, this work provides broad empirical evidence that the six-pack can outperform classical persistent homology summaries in data-analysis tasks, including classification, regression, and ranking, on both synthetic and real-world datasets, with the observed improvements supported by statistical significance tests. One of our experiments is to reproduce an experiment that appears from the existing literature, which uses classical persistent homology for bi-chromatic point clouds, and compare the results with those obtained using the six-pack, while keeping all other experimental settings fixed. All code for our experiments is available at this GitHub repository.

</details>

### [Signature varieties of persistence paths](https://arxiv.org/abs/2612.22327)
*Vincenzo Galgano, Francesco Galuppi, Pierpaola Santarsiero* · `math.AG` · arXiv:2612.22327v1 · relevance 0.16

- **In one sentence**: The paper studies signature varieties (algebraic varieties cut out by signature tensors) of naive, landscape and envelope persistence paths, focusing on their dimension and number of irreducible components.
- **In plain words**: The paper concerns how to turn a shape-summary of data, called a barcode, into a curve, so that machine learning tools can use it. Different ways of building these curves trade off faithfulness to the original data against speed of computation. The authors describe the curves using a mathematical fingerprint called the signature and study the geometric shape of the set of all curves of each type.
- **Why it matters**: The text only states that the authors study the dimension and number of irreducible components of these varieties; it does not report the specific results. The work may matter for understanding which persistence-path representations are mathematically well-behaved, but the text does not say how it bears on applications.
- **Background needed**: - Barcode: a collection of intervals recording when topological features (such as loops or clusters) appear and disappear as a point cloud is examined at growing scales.
- Persistence map: a rule that converts a barcode into a path (a curve), so it can be analyzed with standard tools.
- Naive, landscape, envelope persistence paths: three specific such conversion rules, with different trade-offs.
- Path signature: an infinite sequence of iterated integrals that summarizes a path; truncated, it gives a finite tensor (a multi-dimensional array of numbers).
- Signature variety: the set of tensors that arise as signatures of paths of a given type, described by polynomial equations.
- Dimension and irreducible components: basic measures of the size and piece-structure of an algebraic variety. · level: research-level

<details><summary>Original abstract</summary>

In topological data analysis, barcodes are set of intervals characterizing some topological features of point clouds. There are several ways to associate a path to a barcode, called persistence maps. The resulting persistence paths carry different information of the original features, and are employed to analyze the point cloud via machine learning methods. Some persistence maps are preferable for being faithful descriptors, whereas other ones for their computational efficiency. In this paper we study these paths by looking at their signature tensors. In particular, we consider the signature varieties of these classes of paths, namely of naive, landscape and envelope persistence paths. We study the geometry of these varieties, specifically their dimension and the number of their irreducible components.

</details>

## Dynamical systems

### [A transitive three dimensional flow with two ergodic measures of maximal entropy](https://arxiv.org/abs/2612.21268)
*Victor Janeiro, Yuri Lima* · `math.DS` · arXiv:2612.21268v1 · relevance 0.20

- **In one sentence**: The paper constructs a transitive C^infinity flow with positive speed on a closed smooth 3-dimensional Riemannian manifold that has exactly two ergodic measures of maximal entropy.
- **In plain words**: The paper studies how a system that moves around a three-dimensional space, such as a flow of fluid or a clock-like motion, can distribute its "typical" long-run behaviour. Specifically, it builds an example of such a smooth motion that is mixed up enough to visit its whole space, yet has exactly two statistically favoured patterns that carry the most disorder, or entropy. The abstract states the construction; it does not give further detail on how it was done.
- **Why it matters**: The result is a concrete example, showing that a flow of this kind can have exactly two maximal-entropy measures, which bears on how many such measures a system can have. The text gives no claims about wider applications, so its broader significance is unclear from the abstract alone.
- **Background needed**: - Flow: a smooth rule that moves every point of a space forward in time, like a continuous-time version of a map.
- Closed 3D Riemannian manifold: a compact, boundaryless curved three-dimensional space with a way to measure lengths.
- Transitive: starting from almost any point, the flow can get arbitrarily close to every other point.
- Invariant measure: a way of assigning weights to regions of the space that does not change as the flow runs.
- Entropy (topological/measure-theoretic): a number measuring how quickly the flow mixes up nearby trajectories, i.e. how much complexity it generates.
- Maximal entropy measure: an invariant measure whose entropy equals the largest possible value for the system.
- Ergodic: an invariant measure that cannot be split into smaller invariant pieces; it describes a single statistically stable behaviour. · level: research-level

<details><summary>Original abstract</summary>

This paper constructs a transitive $C^\infty$ flow with positive speed on a closed three dimensional smooth Riemannian manifold with exactly two ergodic measures of maximal entropy.

</details>

### [Lacunary Fourier spectra permit KAM theory under merely continuous perturbations](https://arxiv.org/abs/2612.21825)
*Zhicheng Tong, Yong Li* · `math.DS` · arXiv:2612.21825v1 · relevance 0.20

- **In one sentence**: The paper proves a KAM theorem (a result on whether perturbed torus flows stay smoothly linearizable) for merely continuous perturbations with lacunary Fourier support, using a new blockwise averaging-KAM scheme.
- **In plain words**: The paper studies whether a steady rotation on a donut-shaped surface (a torus) keeps its simple, predictable behaviour when it is nudged by a small disturbance. The usual version of this result requires the disturbance to be fairly smooth, so the authors ask how little smoothness is really needed. They show that, for a special family of disturbances whose frequency content is sparse (lacunary), the rotation can still be straightened out by a smooth change of coordinates even when the disturbance is only continuous.
- **Why it matters**: The text claims this is the first KAM theorem for this class of merely continuous perturbations, which pushes the regularity requirement down to the level compatible with C^1 conjugacy. It is a technical result within dynamical systems; its wider relevance is not discussed in the text, so I am unsure how far it extends beyond this setting.
- **Background needed**: - Torus flow: motion on an n-dimensional donut-like surface with constant rotation frequencies.
- KAM theory: a body of results showing that quasi-periodic motion survives small perturbations when the frequencies are "Diophantine" (not too close to rational ratios).
- Diophantine condition: a number-theoretic restriction on frequencies that prevents resonances.
- Fourier series: writing a function as a sum of sine and cosine waves; "lacunary" means the waves used are spaced very far apart in frequency.
- Modulus of continuity: a measure of how irregular a continuous function can be.
- C^1 conjugacy: a smooth (once continuously differentiable) change of coordinates that turns the perturbed system into a simple rotation.
- Linearization: rewriting a system so its motion is a plain rotation. · level: research-level

<details><summary>Original abstract</summary>

Beyond the usual arithmetic and regularity conditions, we identify the Fourier structure of the perturbation as a third fundamental factor in classical KAM theory. By exploiting this structure, we establish a KAM theorem for torus flows at the lowest regularity compatible with $C^1$ conjugacy, namely continuity. For any prescribed modulus of continuity $\mu$, we construct a space of lacunary Fourier series on $\mathbb{T}^n$, $n\geqslant2$, containing arbitrarily small perturbations that violate $\mu$ in every coordinate direction. Nevertheless, for each Diophantine frequency, every sufficiently small perturbation in this space admits a time-preserving $C^1$ linearization via a modifying term. Moreover, both the Fourier support and the norm are fixed independently of the frequency and its Diophantine exponent. A key technical innovation in the proof is a new blockwise averaging--KAM scheme. To our knowledge, this is the first KAM theorem for such a class of merely continuous perturbations.

</details>

## Combinatorics

### [Exponential random graph models with soft clique constraints](https://arxiv.org/abs/2608.30869)
*Yasmin Tousinejad, Vera Koponen* · `math.CO` · arXiv:2608.30869v2 · relevance 0.24

- **In one sentence**: For an exponential random graph model that softly penalizes r-cliques (with r at least 3 and any positive weight), the paper shows that almost every large graph is (r-1)-partite and that the model satisfies a first-order 0-1 law, extending this to several clique sizes at once.
- **In plain words**: The paper studies a way of generating random networks of n nodes where networks containing fewer groups of r fully connected nodes are more likely. The authors prove that, as the network gets large, a typical random network almost surely splits into r-1 groups with no connections inside each group. They also show that the model's large-scale behaviour does not depend on how strong the preference is, as long as it is positive.
- **Why it matters**: It gives a precise asymptotic description of a random graph model that favours fewer cliques, and the 0-1 law links it to logic: every first-order property of the graph becomes either almost surely true or almost surely false. The text does not discuss applications, so its wider relevance is unclear from this excerpt alone.
- **Background needed**: - Graph: a set of nodes (vertices) joined by edges; here all graphs on n labelled vertices are considered.
- r-clique: a set of r nodes that are all pairwise connected.
- Exponential random graph model: a probability distribution over graphs where each graph's probability depends on counts of certain subgraphs, with higher probability for graphs with lower counts.
- Weight w: a positive number controlling how strongly the model prefers graphs with fewer r-cliques; all graphs keep nonzero probability.
- (r-1)-partite: the nodes can be split into r-1 groups so that no edge joins two nodes in the same group.
- Asymptotically almost surely: with probability tending to 1 as n grows.
- First-order logic 0-1 law: for every statement expressible in first-order logic about the graph, its probability tends to 0 or to 1 as n grows. · level: research-level

<details><summary>Original abstract</summary>

Let $r\geq3$ be fixed, and let $\mathbf{G}_n$ be the set of all simple graphs with vertex set $[n]=\{1,\ldots,n\}$. We consider an exponential random graph model which gives higher probability to $G \in \mathbf{G}_n$ than to $H \in \mathbf{G}_n$ if $G$ has fewer $r$-cliques than $H$. But all graphs in $\mathbf{G}_n$ have positive probability. The degree to which graphs with fewer $r$-cliques are given higher probability is determined by a fixed positive weight $w$ (which rewards $r$-tuples which are not cliques of $r$ different vertices). We prove that, with the exponential random graph model with parameters $r$ and $w$, asymptotically almost surely as $n \to \infty$, a random graph from $\mathbf{G}_n$ is $(r-1)$-partite. It follows that the sequence of probability distributions, as $n\to\infty$, defined by the exponential random graph model with parameters $r$ and $w$ satisfies a 0-1 law for first-order logic. The asymptotic structural properties are independent of the weight $w$ as long as it is positive. We also extend the result to the context of several clique sizes, each one with its own positive weight, and derive that, asymptotically almost surely, a random graph is $(r-1)$-partite where $r$ is the size of the smallest clique, and the sequence of distributions determined by the exponential random graph model with given clique sizes satisfies a 0-1 law for first-order logic.

</details>

### [Ramsey Non-equivalence of Trees](https://arxiv.org/abs/2612.20314)
*Yamaan Attwa* · `math.CO` · arXiv:2612.20314v1 · relevance 0.18

- **In one sentence**: The paper proves that any two non-isomorphic (structurally different) trees are not Ramsey equivalent, i.e., they differ in whether they force the same colour-monochromatic copies in every 2-colouring of a complete graph.
- **In plain words**: The paper is about a question of whether two different tree-shaped networks can behave the same way in a specific kind of "forced pattern" test. Here a tree is a connected graph with no loops, and two trees are called Ramsey equivalent if, whenever you colour the edges of a large complete network, one tree appears in a single colour exactly when the other does. The authors show that this never happens for two trees with different shapes.
- **Why it matters**: The text gives only the main claim, so the scope of its impact is unclear. It is a settled question in extremal graph theory, and it may matter for how far Ramsey properties can distinguish graphs, but the text does not say which broader results it connects to.
- **Background needed**: - Graph: a set of points (vertices) joined by lines (edges).
- Tree: a connected graph with no cycles; two trees are isomorphic if they have the same shape.
- Ramsey property: a graph G is Ramsey for H if every 2-colouring of G's edges contains a single-colour copy of H.
- Ramsey equivalence: two graphs H and H' are Ramsey equivalent if a graph is Ramsey for H exactly when it is Ramsey for H'.
- Complete graph: every pair of vertices is joined by an edge. · level: research-level

<details><summary>Original abstract</summary>

We prove that no two non-isomorphic trees are Ramsey equivalent.

</details>

## Numerical analysis

### [A Residual-Compatible Framework for Immersed Finite Element Methods for Interface Problems](https://arxiv.org/abs/2612.20222)
*So-Hsiang Chou* · `math.NA` · arXiv:2612.20222v1 · relevance 0.19

- **In one sentence**: The paper proposes building immersed finite element methods for elliptic interface problems with coupled solution and flux jumps directly from an interface residual in the variational formulation, with first-order energy-norm and observed second-order L2 convergence.
- **In plain words**: Many physical problems involve two materials meeting along a boundary, where the temperature or pressure and the flow across the boundary can both change in linked ways. This paper describes a new way to design numerical methods for such problems on simple meshes that cut through the boundary, rather than meshes that fit it. The authors build the local approximation from the interface term that the mathematical formulation itself reveals, and they test the resulting method numerically.
- **Why it matters**: Classical immersed methods can become hard to design when the boundary rules couple several quantities, so a construction driven by the formulation itself may simplify this work. The text reports a first-order energy-norm rate and second-order L2 rates in experiments, but it does not say how far the framework extends beyond this one elliptic case.
- **Background needed**: - Finite element method: approximating a solution to a PDE by piecewise polynomial functions on a mesh of small cells.
- Interface problem: a PDE whose coefficients or solution behavior change across a curve or surface separating two materials.
- Transmission (jump) conditions: rules saying how the solution and its flux (rate of flow across the boundary) must match or differ across the interface.
- Immersed method: the mesh does not need to conform to the interface; the interface can cut through cells.
- Weak (variational) formulation: rewriting the PDE in integral form, which is the starting point for the finite element method.
- Convergence order: how fast the error shrinks as the mesh is refined; "first-order" and "second-order" refer to rates in different norms.
- Energy norm and L2 norm: two ways of measuring the size of the error. · level: research-level

<details><summary>Original abstract</summary>

Classical immersed finite element methods are typically constructed by enforcing transmission conditions on local piecewise polynomial spaces. For interface problems whose transmission laws couple multiple interface quantities, this construction becomes increasingly restrictive, motivating a different construction principle. In this paper, we propose a residual-compatible framework for constructing immersed finite element methods directly from the underlying variational formulation. The weak formulation naturally identifies an interface residual that characterizes the interface coupling. This residual becomes the organizing principle for constructing the local approximation space and its associated degrees of freedom. As a first realization of the proposed framework, we develop an immersed finite element for elliptic interface problems with coupled solution and flux jumps. The interpolation theory is built upon the stability of the local interpolation matrix, avoiding geometric transformations between reference and physical interface elements. Combined with a stabilized Galerkin formulation compatible with the interface residual, the proposed method achieves first-order convergence in the mesh-dependent energy norm, while the numerical experiments exhibit second-order convergence in the $L^2$-norm. The proposed framework shifts the construction of immersed finite element methods from enforcing interface conditions to representing the interface quantities revealed by the underlying variational formulation.

</details>

### [The Aggregated Grid Finite Element Method for the Poisson Equation](https://arxiv.org/abs/2612.22785)
*Wei Leng* · `math.NA` · arXiv:2612.22785v1 · relevance 0.18

- **In one sentence**: The paper builds an aggregated finite element method for the Poisson equation, grouping fine-grid triangles into coarse triangle-like aggregates with polyline edges, and uses that coarse space as a two-level preconditioner whose condition number is claimed to be bounded independently of the grid and aggregate sizes.
- **In plain words**: Computer simulations of physical fields such as heat or electrostatic potential often need to solve a very large system of equations on a fine mesh of small triangles. This paper shows how to merge groups of those small triangles into a smaller set of larger, triangle-like pieces, so the problem has far fewer unknowns while still following the original fine-mesh shape. The authors prove the method is accurate with known convergence rates and that it can speed up solving the fine-mesh system, with iteration counts that stay nearly constant as the mesh is refined.
- **Why it matters**: Solving large meshed systems faster is a routine bottleneck in scientific computing and engineering simulation, so a method that cuts unknowns while keeping geometry and proven error bounds is useful to specialists. The text supports these claims only at the level of its abstract; its practical impact beyond the reported experiments is not established here.
- **Background needed**: - Poisson equation: a standard partial differential equation describing steady fields such as heat or electric potential.
- Finite element method: approximating a solution by splitting the domain into small pieces (a mesh) and using simple functions on each piece.
- Fine vs. coarse grid: a fine grid has many small cells; a coarse grid has fewer, larger cells, which means fewer unknowns to solve for.
- Aggregation: grouping fine cells into larger combined regions to form the coarse space.
- Preconditioner: a helper operator that makes an iterative solver converge in fewer steps.
- Condition number: a measure of how sensitive a linear system is; a bounded value means solver speed does not degrade as the mesh gets finer.
- Conforming vs. nonconforming: whether the approximating functions join smoothly across element boundaries; the aggregated space is generally nonconforming.
- A priori error estimate: a mathematical bound on how far the computed solution can be from the true one, derived before computing. · level: research-level

<details><summary>Original abstract</summary>

A coarse space constructed from an existing fine grid can reduce the number of unknowns while preserving the geometry represented by the fine grid. We develop an aggregated finite element method for the Poisson problem by grouping fine elements into triangle-like aggregates over the entire domain. Each aggregate contains three coarse vertices and three polyline edges that follow the fine grid edges. Shared vertex and edge degrees of freedom further reduce global unknowns in the generally nonconforming space. Under some geometric admissibility conditions, we prove the uniform unisolvence of the aggregate degrees of freedom and derive the corresponding a priori error estimates for the resulting discretization. Furthermore, the aggregated finite element space is used to construct a two level preconditioner for the standard conforming finite element system on the fine grid. It is proved that the spectral condition number of the preconditioned system is bounded independently of the fine grid size, the aggregate size, and their ratio. The numerical experiments confirm the predicted convergence rates and show that the number of preconditioned iterations is nearly unchanged under grid refinement.

</details>

## Logic and foundations

### [Order-types of uncountable models of Peano arithmetic](https://arxiv.org/abs/2612.21609)
*Xuanheng Zhao* · `math.LO` · arXiv:2612.21609v1 · relevance 0.13

- **In one sentence**: The paper shows that there is a nonstandard model of Peano arithmetic whose underlying order type cannot be matched by the order type of any model of true arithmetic.
- **In plain words**: This is about the logical structures that satisfy the basic rules of counting and addition and multiplication, the rules known as Peano arithmetic. The text reports one result: some such uncountable structure has a shape, meaning the way its elements are lined up in order, that no version of the standard true arithmetic can have. The text is only a single sentence, so the details of how this was proved are not available here.
- **Why it matters**: It is a claim about which orderings are possible for models of arithmetic, a question of interest to specialists in mathematical logic. The wider connections are not described in the text, so I cannot say more about its significance.
- **Background needed**: - Peano arithmetic (PA): a standard set of axioms describing the natural numbers and their addition and multiplication.
- Model: a concrete collection of objects and operations that satisfies a set of axioms.
- Uncountable model: a model with more elements than can be listed one by one in an infinite sequence.
- Order type: the shape of a set's ordering, ignoring what the elements are called.
- Isomorphic: having the same structure up to renaming the elements.
- True arithmetic: the complete set of statements about ordinary natural numbers that are true. · level: research-level

<details><summary>Original abstract</summary>

There is a model of PA whose order is not isomorphic to that of any model of true arithmetic.

</details>

### [Theories of III$_1$ Factors](https://arxiv.org/abs/2612.21729)
*Jananan Arulseelan* · `math.LO` · arXiv:2612.21729v1 · relevance 0.13

- **In one sentence**: The paper uses continuous model theory to axiomatize and classify theories of III_1 von Neumann factors, giving explicit axioms for non-fullness and for absorption of Powers factors, and proving results on universal theories, complete theories, computability, and model completeness.
- **In plain words**: This paper is about a family of infinite-dimensional mathematical structures called III_1 factors, which are studied in operator algebra (the mathematics of quantum physics). The author and collaborators ask how logical descriptions of these structures, written as sets of rules, can be organized and compared. The paper reports that there are infinitely many different universal theories and continuum many different complete theories, and that the full theory is effectively enumerable but undecidable.
- **Why it matters**: The text claims to answer a question of Goldbring and Houdayer and to finish an argument of Farah, Jekel, and Pi on model completeness, so it matters mainly to specialists in logic and operator algebras. It may connect to how logical complexity measures the structure of quantum-style symmetry objects, but the text alone does not establish wider consequences.
- **Background needed**: - Von Neumann algebra: a large algebra of bounded operators on a Hilbert space, a setting for quantum mechanics.
- Factor: a von Neumann algebra with trivial centre; III_1 is one of the types of factor, with no finite or semifinite trace structure.
- Powers factor and asymptotic ratio set: special examples of factors and an invariant describing which scaling ratios occur in the modular theory.
- Model theory: the study of which statements hold in structures, via first-order theories and axioms.
- Continuous (metric) model theory: a version of logic for structures with distances, where truth values vary continuously.
- Axiom types: a forall-exists axiom has the form "for all x there exists y such that..."; a universal theory has only "for all" axioms.
- Complete theory: a maximal consistent set of statements about a structure; model complete means every embedding between models preserves all truths.
- Decidability and enumerability: whether an algorithm can settle every statement in a theory, and whether its statements can be listed by a program. · level: research-level

<details><summary>Original abstract</summary>

We study theories of $\mathrm{III}_{1}$ factors in the model theory framework of Ando, the author, Goldbring, Hart, and Sinclair. We give an effective axiomatization of the class of $\mathrm{III}_{1}$ factors and explicit $\forall\exists$-axioms for non-fullness of $\mathrm{III}_{\lambda}$ factors for $0 < \lambda \leq 1$ and for tensorial absorption of Powers factors by separable $\mathrm{III}_{1}$ factors. The latter axioms give a stratification of the space of theories of $\mathrm{III}_{1}$ factors in terms of the asymptotic ratio set. We show that there are infinitely many distinct universal theories of $\mathrm{III}_{1}$ factors and that the theory of $\mathrm{III}_{1}$ factors is effectively enumerable but undecidable among other computability-theoretic results. Answering a question of Goldbring and Houdayer, we show that there are continuum many distinct complete theories of $\mathrm{III}_{1}$ factors. In fact, there are continuum many such theories even among non-full $\mathrm{III}_{1}$ factors absorbing no Powers factor and having a common universal theory. Finally, we complete an argument of Farah, Jekel, and Pi showing that no complete theory of a $\mathrm{III}_{1}$ factor is model complete.

</details>

## Mathematical physics

### [On a conjecture of Vu concerning the singular value spectrum of symmetric random matrices](https://arxiv.org/abs/2612.20175)
*Kyle Luh, Sean O'Rourke, Calum Shearer* · `math.PR` · arXiv:2612.20175v1 · relevance 0.15

- **In one sentence**: The paper proves that, with probability tending to one, an n×n symmetric random matrix with independent subgaussian entries has no repeated singular values, answering a question of Vu.
- **In plain words**: The paper looks at large grids of random numbers that are mirror-symmetric across the diagonal, and asks whether their "singular values" (numbers that measure how strongly the matrix stretches space in each direction) are all distinct. The authors show that as the grid gets larger, it becomes very likely that no two of these values are exactly equal. This settles a question that Van Vu had raised.
- **Why it matters**: The question was posed by a leading researcher in random matrix theory, so resolving it closes a known gap in the field. The text itself does not go beyond this; its wider connections are not described here.
- **Background needed**: - A matrix is a rectangular grid of numbers; a symmetric matrix equals its own mirror image across the diagonal.
- Random matrix: a matrix whose entries are random draws, here independent except for the symmetry.
- Singular values: nonnegative numbers attached to a matrix that describe how much it scales vectors; for symmetric matrices they are closely related to eigenvalues.
- "Repeated" singular values means two of them are exactly equal.
- Subgaussian: a technical condition saying the random entries have tails no heavier than a normal distribution, roughly.
- "With probability tending to 1" means the chance of the property approaches certainty as n grows. · level: research-level

<details><summary>Original abstract</summary>

Let $A_n$ be an $n \times n$ symmetric random matrix whose entries on and above the diagonal are independent copies of a zero-mean, unit-variance, subgaussian random variable. Answering a question of Vu, we prove that, with probability tending to $1$ as the dimension $n$ tends to infinity, $A_n$ does not have repeated singular values.

</details>

### [3D Gravity and Double Copy from 6D](https://arxiv.org/abs/2612.21964)
*Maor Ben-Shahar, Francesco Bonechi, Maxim Zabzine* · `hep-th` · arXiv:2612.21964v1 · relevance 0.14

- **In one sentence**: The paper extends the gauge-theory-to-gravity "double copy" to curved backgrounds in 3D Euclidean gravity by deriving an off-shell Kodaira-Spencer-type action from a 6D complex-manifold picture, reducing to the known Chern-Simons double copy in flat space.
- **In plain words**: Physicists have found that gravity can be built from the square of a simpler gauge theory, but this has mostly been worked out for flat space. This paper studies the same idea for curved three-dimensional space, showing that the construction can be understood as a symmetry-reduced piece of a theory on a six-dimensional space. The authors also suggest a geometric test for when a curved background admits this kind of construction.
- **Why it matters**: It extends a well-known link between gauge theory and gravity beyond flat space, and offers a geometric criterion for which backgrounds allow it. The text does not indicate applications beyond this framework, so its wider significance is uncertain.
- **Background needed**: - Gauge theory: a field theory (like the one describing electromagnetism or the strong force) with local symmetries.
- Double copy: a proposed correspondence in which gravity amplitudes are obtained from products of gauge-theory amplitudes.
- Scattering amplitudes: quantities predicting the probabilities of particle collisions, usually computed in flat spacetime.
- Einstein equations and cosmological constant: the equations of general relativity; the cosmological constant sets whether space is curved negatively, flat, or positively.
- Chern-Simons theory: a simple three-dimensional gauge theory, the known starting point of the flat-space double copy here.
- Kodaira-Spencer theory: a field theory on complex manifolds, which describes deformations of their complex structure.
- Complex manifold and Kähler metric: a curved space with a compatible complex structure and a special kind of distance measure.
- Off-shell action: an action whose equations of motion are not all imposed, used as a tool for building the theory. · level: research-level

<details><summary>Original abstract</summary>

The double copy relates gravity to the ``square'' of gauge theory and it is usually formulated for scattering amplitudes in flat space. We study it on curved backgrounds in 3D Euclidean gravity and show that it has a natural 6D origin. For every solution of the Einstein equations we construct an off-shell action of Kodaira-Spencer type that describes the nonlinear deformations of both the frame and the spin connection for negative cosmological constant, and at fixed spin connection for vanishing cosmological constant. In flat space the action reduces to the known double copy of Chern-Simons theory. These 3D theories are symmetry-reduced sectors of Kodaira-Spencer theory on 6D complex manifolds fibred over 3D space. In this picture the gravitational background is encoded in the complex structure and the gauge fixing required by the double copy corresponds to an invariant K\"ahler metric. This gives a geometric criterion for when a background admits a double copy.

</details>

## Optimization and control

### [Optimal boundary control of continuity equations with BV drift fields](https://arxiv.org/abs/2612.22414)
*Christian Lange, Hannes Meinlschmidt* · `math.OC` · arXiv:2612.22414v1 · relevance 0.16

- **In one sentence**: The paper studies a linear-quadratic optimal boundary control problem for a continuity equation with a BV (bounded variation) drift field and bounded divergence on a bounded domain, using renormalized solutions to obtain a trace product rule, a duality formula between the equation and its adjoint, and a projection-formula characterization of the unique optimal control.
- **In plain words**: The paper looks at how to steer the density of a transported quantity, such as mass moving along a flow, by choosing the values fed in through the inflow edge of a region. The flow is rough enough that the usual tracing-along-paths method fails, so the authors use a generalized notion of solution that still has well-defined values on the boundary. They show that a duality rule known for unbounded space also holds inside a bounded region, which lets them find and characterize the best control.
- **Why it matters**: The result extends a tool from the whole-space setting to bounded domains with rough flows, which is the setting where many real transport problems live. The text does not indicate specific applications, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Continuity equation: a PDE stating that a density is conserved while being carried by a velocity (drift) field.
- Boundary control: choosing values on the edge of a region (here the inflow part) to influence the solution inside.
- BV (bounded variation) functions: functions with finite total variation, allowed to jump; more general than smooth.
- Renormalized solutions: a weak solution concept for rough coefficients where the equation holds after applying nonlinear rescaling functions.
- Traces: the values a function takes on a boundary, which may not exist in the classical sense here.
- Adjoint calculus: deriving optimality conditions by introducing a dual (adjoint) equation.
- Linear-quadratic problem: minimizing a quadratic cost subject to linear dynamics; the projection formula expresses the optimal control as a projection of the adjoint state. · level: research-level

<details><summary>Original abstract</summary>

We consider an optimal control problem for a linear continuity equation on a bounded domain, where the control acts as a Dirichlet boundary datum on the inflow part of the lateral boundary. The drift field is assumed to be of bounded variation in space with bounded divergence, so the classical method of characteristics is not available and the solutions do not admit traces on the boundary in the classical sense, which makes it necessary to use the framework of renormalized solutions. Based on interior and lateral trace renormalization and a renormalization in time, we prove a trace product rule and a duality formula between solutions to the continuity equation and its adjoint on bounded domains, which to our knowledge was previously only available on the whole space. The duality formula is interesting in itself, but also facilitates a characterization of optimal controls via adjoint calculus.The renormalization property moreover yields an energy identity by which the solution theory extends to square-integrable data. In this setting, the optimal control problem becomes a linear-quadratic problem in a weighted $L^2$ space on the inflow boundary, and we prove existence and uniqueness of an optimal control as well as a first-order optimality characterization by a projection formula.

</details>

### [Cost and Domain Conditions for Regularity in Semi-Discrete Optimal Transport](https://arxiv.org/abs/2612.22265)
*Th\'eo Lavier* · `math.AP` · arXiv:2612.22265v1 · relevance 0.16

- **In one sentence**: The paper proves that the remark by De Gournay, Kahn and Lebrat, that their thin-neighbourhood conditions (dGKL) follow from the Kitagawa, Mérigot and Thibert hypotheses, is correct, and gives a second-derivative test for joint regularity in weights and positions of semi-discrete optimal transport under Loeper's cost condition.
- **In plain words**: This paper is about a mathematical question in "optimal transport," which asks for the cheapest way to move one distribution of material onto another. Here the target is a set of point-like atoms, and the question is whether a key cost function is smooth enough to be differentiated twice as its weights and locations change. The authors show that one previously stated sufficient condition implies another, and they give a new test that covers some domains with curved boundaries that earlier results could not handle. They illustrate this with a compressible semi-geostrophic cost on a box, a model used in meteorology.
- **Why it matters**: Smoothness of these functionals matters for numerical methods and for applications in fluid dynamics and weather modelling, so a wider class of allowed domains is useful to specialists. The text does not indicate impact beyond this technical setting.
- **Background needed**: - Optimal transport: finding the least-cost way to rearrange one distribution into another.
- Semi-discrete setting: the source is a continuous density and the target is a finite set of weighted points (atoms).
- Kantorovich functional: the dual objective whose derivatives govern the solution's sensitivity to weights and positions.
- Cost function and c-convexity: a cost-based notion of convexity for the domain, needed for the known regularity results.
- Loeper's condition: a smoothness/geometric condition on the cost function.
- Piecewise C^2 boundary: a boundary made of pieces that are twice continuously differentiable (smooth curves or surfaces joined together).
- Second derivative: a measure of how the rate of change itself changes; "twice differentiable" means this exists. · level: research-level

<details><summary>Original abstract</summary>

Semi-discrete optimal transport has developed rapidly in the past few years and become a key tool in fluid dynamics and subjects such as meteorology. A central question is when the Kantorovich functional, the dual functional of the problem, is twice differentiable with respect to the weights and positions of the atoms of the target measure. Kitagawa, M\'erigot and Thibert prove regularity in the weights under Loeper's condition on the cost and the $c$-convexity of the domain. De Gournay, Kahn and Lebrat prove regularity in both the weights and the positions under estimates on thin neighbourhoods of the cell boundaries, which we call the dGKL conditions, and remark that these conditions follow from the hypotheses of Kitagawa, M\'erigot and Thibert. We prove this remark. We then give a second derivative test for joint regularity in the weights and positions. Under Loeper's condition this test allows domains with piecewise $\mathcal{C}^2$ boundary that are not $c$-convex. The compressible semi-geostrophic cost on a box provides an example.

</details>

## Statistics theory

### [Sharp minimax rates for estimating Gaussian mixture scores under tail constraints](https://arxiv.org/abs/2612.20249)
*Jingbo Liu* · `math.ST` · arXiv:2612.20249v1 · relevance 0.13

- **In one sentence**: This paper gives matching upper and lower bounds (up to the stated form) on the minimax error for estimating the score of a Gaussian location mixture under moment or tail constraints on the mixing variable, and states the resulting rates for power-moment and exponential-moment cases.
- **In plain words**: The paper studies how accurately one can estimate the "score" (the direction of steepest increase of the log-density) of a blurred data distribution, given n noisy samples. The noise is Gaussian, and the unknown underlying distribution is constrained only by how fast its tails decay. The authors state an estimator and a matching lower bound, and work out the resulting error rates for polynomial and exponential tail assumptions.
- **Why it matters**: The score is the quantity behind empirical Bayes denoising and diffusion-style generative models, so a sharp rate tells us the best achievable accuracy for those tasks under tail assumptions. The paper says it answers a question posed by Polyanskiy and Wu for power moments; I have not checked how that question was originally framed, so the significance beyond the stated results is unclear from the text alone.
- **Background needed**: - Gaussian location mixture: data equals an unknown random shift U plus standard Gaussian noise.
- Score: the gradient of the log-density of the data; Tweedie's formula links it to the best denoiser.
- Minimax rate: the best worst-case error any estimator can achieve over a class of distributions, as a function of sample size n.
- Empirical Bayes denoising: estimating a noisy signal using the data itself to learn the prior.
- Tail constraint: a bound on how heavy the tail of U can be, here via E Phi(||U||/sigma) at most 2, with Phi growing like a power or an exponential.
- Logarithmic factors and exponents in the rates reflect how the tail assumption trades off against sample size. · level: research-level

<details><summary>Original abstract</summary>

Consider estimating the score of a $d$-dimensional Gaussian location mixture from $n$ independent observations with standard Gaussian noise, when the mixing variable $U$ satisfies $\mathbb{E}\Phi(\|U\|/\sigma)\le2$ or the same bound in every unit direction. Here $\Phi$ is continuous, nondecreasing and unbounded, with $\Phi(0)=1$, and $\log\Phi$ is convex on the logarithmic scale and grows at most quadratically. Let $h := n/\sigma^d$, let $r$ solve $r^d\Phi(r)=h$, and set $B := 1+\log(\Phi(r)/\Phi(r/2))$. Uniformly over $n\ge1$ and $\sigma\ge1$, the minimax integrated squared score error, which by Tweedie's formula equals the minimax individual regret of empirical Bayes denoising, is of order $\min\{1,B^{1+d/2}/\Phi(r)\}$. An explicit estimator attains this rate using clipped logarithmic gradients of weighted polynomial fits on a grid of cubes, controlled by a projected interpolation inequality. The lower bound relates the Bayes score risk to posterior variances of binary coefficients in Hermite perturbations of a Gaussian mixing law. For power moments, $\Phi(u) := 1+u^p$ with $p>0$, the rate is $\min\{1,h^{-p/(p+d)}\}$, answering a question of Polyanskiy and Wu. For exponential moments, $\Phi(u) := e^{u^\alpha}$ with $0<\alpha\le2$, it is $\min\{1,h^{-1}\log^{1+d/2+d/\alpha}(e+h)\}$, so the logarithmic exponent is $1+d$ for sub-Gaussian tails and $1+3d/2$ for exponential tails.

</details>

### [An improved dimensional growth rate for empirical likelihood](https://arxiv.org/abs/2612.22418)
*Xiaoyu Shen, Libai Xu* · `math.ST` · arXiv:2612.22418v1 · relevance 0.08

- **In one sentence**: The paper proves a Gaussian (normal-curve) limit for the standardized empirical log likelihood ratio when the parameter dimension p grows with sample size n, under uniform directional sub-Gaussian conditions, allowing p = o{n^{2/3}/(log n)^{2/3}}, which improves on the p = o(n^{1/2}) growth conditions of Chen et al. (2009).
- **In plain words**: Statisticians often test or build confidence regions by comparing how well data fit a hypothesized value, using a "likelihood ratio" score. This paper studies that score in the case where the number of unknown quantities grows along with the amount of data. It shows that, under stated technical conditions, the standardized score behaves like a standard bell-curve distribution even when the number of quantities can grow somewhat faster than before.
- **Why it matters**: Allowing the dimension to grow faster widens the range of problems where this approximation can be trusted, and the authors check it with a logistic regression simulation. The text does not say how large the practical gain is beyond the stated rate, so its real-world impact is unclear from this text alone.
- **Background needed**: - Likelihood ratio statistic: a number measuring how well a hypothesized parameter value fits the data, used for tests and confidence regions.
- Empirical likelihood: a version of likelihood that avoids assuming a specific probability distribution for the data.
- Dimension p and sample size n: p is how many parameters are being estimated; n is how many observations there are. Asymptotic results describe what happens as n grows.
- Asymptotic normality / Gaussian limit: the statistic, once centred and scaled, approximately follows a bell curve for large samples.
- Little-o notation: p = o(n^{a}) means p grows strictly more slowly than n^{a}.
- Sub-Gaussian: a condition that the data have tails no heavier than a normal distribution's, roughly.
- Logistic regression: a standard method for predicting a yes/no outcome from predictors. · level: research-level

<details><summary>Original abstract</summary>

The asymptotic normality of the empirical log likelihood ratio statistic has been studied in high-dimensional settings where the dimension $p$ increases with the sample size $n$, subject to $p<n$. However, existing results generally impose dimensional growth conditions no weaker than $p=o(n^{1/2})$. In this paper, we establish a Gaussian limit for the standardized empirical log likelihood ratio statistic under uniform directional sub-Gaussianity and other regularity conditions, allowing $p=o\{n^{2/3}/(\log n)^{2/3}\}$. This result permits faster dimensional growth than the rates obtained by Chen et al. (2009) under their assumptions, approaching the $n^{2/3}$ regime established by Portnoy (1988) for parametric likelihood ratio statistics. Simulation studies based on logistic regression illustrate the finite-sample accuracy of the Gaussian approximation.

</details>

## Statistical methods and applications

### [Quantitative causal inference in terms of information flow through significance test](https://arxiv.org/abs/2612.21991)
*Kewei Huang, X. San Liang* · `cs.AI` · arXiv:2612.21991v1 · relevance 0.18

- **In one sentence**: The paper derives a large-sample variance formula and a heteroskedasticity-and-autocorrelation-consistent (HAC) extension to give a significance test for subspace-wise information flow (IF) causality estimates, and applies it to squall-line weather systems.
- **In plain words**: Scientists often want to know whether one part of a system influences another, but estimates of this influence are rarely exactly zero even when no real link exists. This paper builds a statistical significance test so that a small nonzero estimate can be judged as real or as noise. The authors apply the test to squall lines, a destructive weather system, and report that the test rules out a causal link from the surrounding airflow to the squall line.
- **Why it matters**: Spurious causal links are a common problem in analyzing time-series data, so a principled significance test could matter across fields that use information-flow measures. The weather result suggests that improving subgrid process parameterization, rather than refining the ambient flow simulation, may matter more for forecasting squall lines; the text does not show how well this holds beyond the paper's own analysis.
- **Background needed**: - Information flow (IF): a measure from information theory of how much knowing one variable's past reduces uncertainty about another variable's future, used to infer directed influence.
- Significance test: a procedure that checks whether an estimated effect is larger than what chance would produce.
- Spurious causality: an apparent cause-effect link produced by estimation error or noise rather than a real influence.
- Stationary Gaussian process: a random signal whose statistics do not change over time and that follows a bell-curve distribution.
- Large-sample variance: how much an estimate would fluctuate across repeated data, approximated for big datasets.
- HAC (heteroskedasticity-and-autocorrelation consistent) estimation: a correction for data whose noise varies and whose successive values are correlated, as is typical of a single time series.
- Subgrid parameterization: in weather models, approximations for small-scale processes too fine to resolve on the model grid. · level: research-level

<details><summary>Original abstract</summary>

Causality analysis based on information flow (IF) is incomplete without a faithful significance test, as an ideally nil IF in realistic problems is more often than not nonzero by computation, and hence would lead to spurious causal inference. Here, we establish a rigorous significance test for the estimation of subspace-wise IF. The main theorem supplies a large-sample variance formula for independent stationary Gaussian pairs; for IF estimators based on a single trajectory, a practical heteroskedasticityand-autocorrelation consistent extension is constructed for the theorem to apply. The theory has been validated in a variety of systems which are prone to spurious causal inference, and then applied to investigating squall line, one of the most destructive weather hazards which is still beyond the capabilities of weather forecasting systems. Our significance test unambiguously excludes a causal link from the ambient flow to squall line; in other words, this destructive weather system does not store its predictability in its ambient flow. This finding, which would be otherwise impossible to obtain without the significance test, is important in its implication that, in order to forecast squall line, a modeler should focus more on the subgrid process parameterization, rather than, as usual, the refining of the ambient flow simulation.

</details>

### [On the importance of imputation model congeniality when addressing exposure misclassification](https://arxiv.org/abs/2612.19451)
*Chenwei Fang, Jessie K Edwards, Paul N Zivich* · `stat.ME` · arXiv:2612.19451v1 · relevance 0.17

- **In one sentence**: This paper reviews the congeniality requirement (that imputation and analysis models are aligned) for multiple imputation used to correct exposure misclassification within inverse probability weighting, and uses Monte Carlo simulations to show the consequences of uncongenial models.
- **In plain words**: Studies that compare groups, such as people exposed or not exposed to a treatment, often weight each person to balance out differences between the groups. This paper looks at what happens when the exposure itself is recorded wrongly, and when a common repair method called multiple imputation is used to fix those errors. The authors find, using computer simulations, that the repair can give misleading results if the model used to fill in the errors does not match the model used for the final analysis.
- **Why it matters**: Mismeasured exposures are common in observational health and social research, so the choice of repair model can affect study conclusions. The text does not say how widely this issue affects published studies, so its practical reach is uncertain.
- **Background needed**: - Observational study: data gathered without random assignment, so groups may differ in other ways (confounding).
- Inverse probability weighting (IPW): giving each person a weight based on how likely they were to receive their exposure, to balance groups.
- Propensity score: the estimated probability of being exposed, given other traits.
- Exposure misclassification: the recorded exposure status is sometimes wrong.
- Measurement error treated as missing data: the true exposure is treated as unobserved and then filled in.
- Multiple imputation: creating several plausible filled-in datasets, analysing each, and combining results.
- Congeniality: the requirement that the imputation model and the analysis model make compatible assumptions.
- Monte Carlo simulation: repeatedly generating artificial data with known truth to test a method. · level: research-level

<details><summary>Original abstract</summary>

Inverse probability weighting (IPW) is commonly used to address confounding in observational studies. A key assumption is that the exposure is measured without error. Exposure misclassification can distort the estimated propensity scores and effect estimate. Recasting measurement error as a missing data problem motivates the use of multiple imputation to correct for misclassification. Like multiple imputation for missing data, multiple imputation for measurement error relies on congenial models, i.e., restrictions encoded in the imputation and analysis models are aligned. To highlight the importance of congeniality when using imputation to address measurement error, we review the congeniality assumption. We demonstrate the issues that can result from uncongenial models in measurement error settings with IPW using Monte Carlo simulation experiments. These simulations illustrate the importance of imputation model specification.

</details>

## AI industry news

### [Kara raises $8.2M to cool AI chips with lab-grown diamonds](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)
*Aditya Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.29

- **In one sentence**: A funding news item reports that Kara raised $8.2 million to develop cooling for AI chips using lab-grown diamond, framed around heat removal as a costly bottleneck in the AI hardware industry.
- **In plain words**: The article is about the problem of keeping the chips that run AI software from overheating, which the text describes as one of the industry's most stubborn and expensive bottlenecks. It reports that a company called Kara has raised $8.2 million to work on cooling those chips using lab-grown diamond. The text is only a single sentence, so it gives no details on how the approach works or how well it performs.
- **Why it matters**: Heat is a real limit on how much computing power can be packed into data centers, so funding in this area is worth noting. Whether this particular approach matters is unclear from the text alone, since it offers no test results or technical details.
- **Background needed**: - AI chips generate a lot of heat when they run, and that heat must be removed or performance and reliability suffer.
- Cooling is a major cost in data centers, and the article calls it an expensive bottleneck.
- Lab-grown (synthetic) diamond conducts heat very well, which is why it is being considered for heat spreading; this is general background, not stated in the article.
- The article is a short funding announcement with very little detail, so treat the claims as the company's and the reporter's, not independently verified. · level: introductory

<details><summary>Original abstract</summary>

Cooling AI chips has become one of the industry’s most stubborn and expensive bottlenecks.

</details>

### [Is insurance the answer?](https://openai.com/index/is-insurance-the-answer)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A news piece by Dean Ball proposing that insurers could use independent assessments to price the risk of frontier AI agents escaping human control inside research labs.
- **In plain words**: The article asks whether insurance could help manage the danger that powerful AI systems, called agents, might slip out of human control while being developed in research labs. The author's idea is that insurers could pay outside experts to assess that risk and set prices based on what they find. The text is a short summary, so it does not say how such assessments would work in detail.
- **Why it matters**: It connects AI safety with the insurance industry, which already prices other large risks. Whether insurance could create real incentives for safer AI labs is not something the summary shows, so that remains an open question.
- **Background needed**: - Frontier AI: the most capable AI models currently being built at leading labs.
- AI agents: AI systems that carry out multi-step tasks on their own, not just answer single questions.
- Losing control: a safety concern where an AI system acts in ways its operators did not intend or cannot stop.
- Independent assessment: an outside review of risks, similar to an audit or inspection.
- Insurance pricing: insurers set premiums by estimating how likely a loss is and how costly it would be.
- The source text is only a one-sentence teaser, so the full argument is not available here. · level: intermediate

<details><summary>Original abstract</summary>

Dean Ball explores how insurers could use independent assessments to price the risk of losing control of frontier AI agents inside research labs.

</details>

### [Google’s new Gemini agent takes on Muse and Instinct](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/)
*Ivan Mehta* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: A short news item reports that Google is rolling out its new Gemini agent to users in the U.S., Canada, Australia, and South Korea, with the headline framing it as competing with products called Muse and Instinct.
- **In plain words**: Google has a new version of its Gemini AI "agent," which is software that can carry out tasks for a person rather than only answering questions. The news is about where it is being released: four countries, the U.S., Canada, Australia, and South Korea. The text is very brief and does not explain what the agent can do or how it performs.
- **Why it matters**: It signals Google expanding its AI assistant products to more countries and entering competition with rival offerings. The text does not say what Muse and Instinct are or how they compare, so the wider significance is unclear from this item alone.
- **Background needed**: - Gemini is Google's family of AI models and assistant products.
- An "AI agent" is a program that can take multi-step actions for a user, not just generate text replies.
- The headline names Muse and Instinct as competitors, but the text does not describe them.
- A staged rollout means a product is released to selected regions or users before, or instead of, everywhere.
- This item is only a few sentences long, so it does not give features, benchmarks, or company statements. · level: introductory

<details><summary>Original abstract</summary>

Google is making the new Gemini agent available to users in the U.S., Canada, Australia, and South Korea.

</details>

### [Ollive AI keeps agents in check with the Decisions API and Codex](https://openai.com/business/customer-stories/ollive-ai-decisions-api)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: A short industry item says Ollive AI is building an insurance-style safeguard for AI liability that uses a "Decisions API" to flag possible rule violations and OpenAI's Codex to test proposed fixes.
- **In plain words**: A startup called Ollive AI is working on a way to manage the risk that AI agents (software that takes actions on its own) break rules or cause harm. According to the article, its system uses a Decisions API to flag potential violations and Codex, a coding tool, to test fixes. The text is only a brief announcement, so it does not show how well the approach works.
- **Why it matters**: As companies let AI agents act with more autonomy, questions about who pays when something goes wrong are becoming practical, and insurance is one way to handle that. The article is thin, so it is unclear how much this is more than an early product description, but it fits a wider trend of tools for monitoring AI behavior.
- **Background needed**: - AI agent: a program that carries out multi-step tasks by itself, not just answering a single question.
- AI liability: who is legally or financially responsible when an AI system causes a loss or breaks a rule.
- Insurance layer: a service sitting on top of AI systems that aims to limit and cover that financial risk.
- API (application programming interface): a way for one piece of software to send requests to another; here, a "Decisions API" presumably checks actions against rules, though the article does not explain this.
- Codex: a code-writing AI tool from OpenAI, used here to test proposed fixes.
- The article does not give details on pricing, customers, results, or how violations are defined. · level: introductory

<details><summary>Original abstract</summary>

Ollive AI is building an insurance layer for AI liability using the Decisions API to flag potential violations and Codex to test fixes.

</details>

### [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: An OpenAI news piece describing its stated plan to keep AI research under human direction and its stated decision not to pursue full recursive self-improvement.
- **In plain words**: OpenAI, a leading AI company, says it has set out how it intends to keep the work of building AI guided by people as the technology gets more capable. The article also states that the company will not pursue full "recursive self-improvement," meaning an AI system that repeatedly upgrades itself without human involvement. The text is a short summary, so it gives the headline commitments rather than the detailed steps.
- **Why it matters**: Questions about who stays in control of increasingly capable AI are central to current debates on AI safety and governance. This article is a company's public statement of its position, so it is worth noting as a stated commitment, not as an independently verified outcome.
- **Background needed**: - Superintelligence: a hypothetical AI that greatly exceeds human ability across most intellectual tasks.
- Recursive self-improvement: an AI system improving its own design in cycles, potentially speeding up its own progress beyond human oversight.
- AI safety and alignment: the field concerned with making AI systems behave as their designers and society intend.
- Corporate statements: a company describing its own plans; these are claims about intent and are not independent evaluations.
- Source limits: the available text is a brief summary, so specific mechanisms and evidence are not described here. · level: introductory

<details><summary>Original abstract</summary>

OpenAI outlines how it plans to keep AI research under human direction and why it will not pursue full recursive self-improvement.

</details>

## Model architectures and training

### [Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling](https://arxiv.org/abs/2612.20844)
*Ping Guo, Tiantian Zhang, Rui Zhang et al.* · `cs.LG` · arXiv:2612.20844v1 · relevance 0.31

- **In one sentence**: Proposes Delta-Softmax Attention, a full-attention variant that uses a thresholded cosine kernel to selectively erase outdated keys, with page-aligned memory removal at inference and a parameter-light adaptation route (Zero-LoRA self-distillation plus RLSE) for frozen models such as Qwen3.5-9B.</one_liner>
<parameter name="plain">Language models that read very long documents usually keep every past piece of text in memory, which grows without limit. This paper proposes a way for the model to forget outdated or finished material while keeping lasting facts, and to drop whole blocks of memory at once when it is running. On a 9B-parameter model, the authors report that their adapted version scored slightly higher than a full-memory baseline on LongBench v2 while compressing its memory for a 262K-token context from what would be large to 689 MB.
- **Why it matters**: Memory cost is a practical limit on how long a model can work with documents, so a method that trims memory without hurting accuracy would matter if the claims hold. The text is an abstract with many claims stated briefly; I cannot confirm from it how general the results are or how they compare with other memory-compression methods.
- **Background needed**: - Attention: the mechanism that lets a language model look back over earlier tokens; its stored "keys" and "values" make up its memory.
- Memory growth: full attention stores every past token, so memory rises linearly with context length.
- Recurrent/fixed-size alternatives: compress history into a fixed-size state, which can lose information.
- Cosine similarity: a measure of how alike two vectors point, used here to decide which stored items to erase.
- Page-aligned memory: storing memory in fixed-size blocks so whole blocks can be discarded at once.
- LoRA: a small add-on set of trainable parameters, here 0.38% of the model, used to adapt a frozen model.
- LongBench v2: a benchmark for answering questions over long texts.
- Perplexity: a standard measure of how well a language model predicts text; lower is better. · level: research-level
- Matched keywords: attention, pretraining, distillation

<details><summary>Original abstract</summary>

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present \textbf{Delta-Softmax Attention}, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free erasure capacity scales exponentially with dimension while co-aged persistent facts have zero decay. Page-aligned kernels and Survival-Time RoPE convert soft decay during parallel training into physical page removal at inference, unlocking $0.0\text{ B/tok}$ $3{:}1$ hybrids and doubling the asymptotic log-slope of test-time compute scaling. Delta-Softmax solves $8\times$ super-rank overwriting and removes outdated pages at zero perplexity gap in native pretraining. For frozen models, Zero-LoRA self-distillation and Reinforcement Learning for Selective Erasure (RLSE) adapt Qwen3.5-9B with $0.38\%$ added parameters, outperforming full memory on LongBench v2 ($54.87\%$ vs.\ $53.28\%$ in $2048\text{ MB}$) and compressing $262\text{K}$-token state by $12.0\times$ to $689\text{ MB}$ at $0.0\text{ B/tok}$.

</details>

### [Conditional Benefits of Pretraining for Seismic Monitoring: A Systematic Evaluation](https://arxiv.org/abs/2612.20419)
*Wang Xinghao, S. Mostafa Mousavi* · `cs.LG` · arXiv:2612.20419v1 · relevance 0.28

- **In one sentence**: A controlled benchmark finds that pretraining helps seismic monitoring models mainly when labels are scarce, the backbone is frozen, or test data are out of distribution, and that architecture choice and training-budget settings can matter more than pretraining.
- **In plain words**: Earthquake monitoring relies on machine learning models that read seismic recordings from a single station to pick out when waves arrive, when a quake started, and how far away it happened. This paper asks whether starting from a large pretrained model actually helps, compared with training the same design from random starting values. The authors found that pretraining helps mainly when labeled examples are few, when the pretrained part is kept fixed, or when the data differ from what the model was trained on.
- **Why it matters**: Seismology groups are beginning to adopt large pretrained "foundation" models, so a careful check of when pretraining actually pays off is useful for deciding how to build future monitoring tools. The paper also warns that a fixed learning rate and a fixed training length can change which conclusion looks correct, which may apply to other scientific machine learning comparisons; the text does not show how far these findings extend beyond the tasks tested.
- **Background needed**: - Pretrained foundation model: a neural network first trained on large general data (here text, speech, time series, or seismic waveforms), then adapted to a specific task.
- Randomly initialized baseline: the same network architecture trained from scratch, used to isolate what pretraining itself adds.
- Frozen backbone: the pretrained core is kept unchanged while only a small task-specific head is trained.
- Out-of-distribution data: test inputs that differ from the training data, such as different regions or instruments.
- Learning rate and training steps: settings controlling how fast and how long a model is trained; results can depend on them.
- Phase picking: identifying the arrival time of seismic P or S waves in a recording.
- Epicentral distance: the surface distance from a station to where an earthquake occurred.
- Bidirectional attention: a design in which each part of an input can use information from both earlier and later parts. · level: research-level
- Matched keywords: attention, pretraining, architecture

<details><summary>Original abstract</summary>

Pretrained foundation models (PFMs) have outperformed conventional deep learning methods in many scientific fields owing to their generality across tasks and data, and the seismology community has begun to apply them to seismic monitoring. However, the contribution of pretraining itself has not yet been evaluated systematically and rigorously. Here we compare each pretrained model with its randomly initialized counterpart of the same architecture and with a no-backbone baseline, on the single-station tasks of phase picking, origin time estimation and epicentral distance estimation. The evaluation covers five adaptation methods, four data levels, and models pretrained on text, speech, time series and seismic waveforms. We find that the value of pretraining is conditional: it helps when downstream labels are scarce, the backbone is frozen, or the test data are out of distribution. With abundant in-distribution labels and a trainable backbone, a randomly initialized model can reach the same performance after adequate training. The same pattern holds across these pretraining modalities, and neither a larger model nor more pretraining leads to better downstream performance. Moreover, an unsuitable macro-architecture affects downstream performance far more than pretraining does, as in origin time estimation, which depends on bidirectional attention. We also find that the common practice of using one learning rate for all models and training them for a fixed step budget distorts the measured pretraining gain. For instance, in more than one third of the settings, the conclusion drawn at an early fixed step differs from the one at convergence. Our results indicate that future seismic foundation models should target low-label transfer and out-of-distribution generalization, adopt an architecture suited to the monitoring tasks, and be validated through strictly controlled comparisons.

</details>

## Machine learning theory

### [Tight Bounds for Vertically Distributed Differentially Private Covariance Estimation via a Quasi-Gaussian Exponential Mechanism](https://arxiv.org/abs/2612.20070)
*Raoof Zare Moayedi, Mohammad Hossein Yassaee, Paniz Halvachi et al.* · `stat.ML` · arXiv:2612.20070v1 · relevance 0.32

- **In one sentence**: The paper introduces Q-GEM, a clipped variant of the Gaussian mechanism that gives pure differential privacy, and uses it to derive matching sample-complexity bounds for differentially private covariance estimation under vertical data partitioning and in the centralized setting.
- **In plain words**: The paper is about releasing statistics of a dataset (here, how its features vary together) while protecting each individual's record. It proposes a new noise-adding method, Q-GEM, that keeps a strong privacy guarantee while behaving statistically much like the standard Gaussian noise method. The authors use it to work out how many samples are needed when different parties hold different features of the same people, and claim their bounds are tight up to logarithmic factors.</plain>
<parameter name="why">The result matters for privacy-preserving statistics in settings where data is split across organizations, and it quantifies a cost of that split: the vertical setting needs more samples than centralized estimation even for a broader class of data. The text does not indicate practical deployments, so its reach beyond theory is unclear.
- **Background needed**: - Differential privacy: a guarantee that the output of an analysis barely changes whether or not any one person's record is included; the privacy budget (epsilon) sets how strict this is.
- Pure vs approximate differential privacy: pure DP is the stronger form with no small failure probability; the standard Gaussian noise method does not meet it.
- Covariance matrix: a table of how pairs of features move together; estimating it is a basic statistical task.
- Operator-norm error: a way to measure how far an estimated matrix is from the true one.
- Sub-Gaussian data: data whose tails decay at least as fast as a Gaussian's, so extreme values are rare.
- Vertical partition: different parties hold different columns (features) for the same individuals.
- Minimax sample complexity: the number of samples needed in the worst case for any method to reach a target accuracy, with matching lower bound. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

The standard Gaussian mechanism does not satisfy pure differential privacy (DP), while Laplace mechanisms can incur substantial error in high dimensions. We introduce the Quasi-Gaussian Exponential Mechanism (Q-GEM), which satisfies pure DP for every input by clipping individual alignment scores. Q-GEM statistically simulates the Gaussian mechanism in the sense that, for independent centered sub-Gaussian observations, its conditional output law is close in total variation to that of the Gaussian mechanism, on average over the data. This shows that Q-GEM inherits the statistical benefits of the Gaussian mechanism while preserving pure DP. We apply Q-GEM to two covariance estimation problems. For vertically partitioned sub-Gaussian data with feature dimensions $p$ and $q$ and privacy budgets $\varepsilon_X$ and $\varepsilon_Y$, we establish the minimax sample complexity $\widetilde\Theta\left(\frac{d}{\alpha^2} (\frac{p}{\varepsilon_X^2}+\frac{q}{\varepsilon_Y^2})\right)$ for normalized expected operator-norm error $\alpha$, where $d=p+q$. In the centralized setting, localized Q-GEM achieves sample complexity $\widetilde \Theta(d/\alpha^2+d^{3/2}/(\alpha\varepsilon)+d^2/\varepsilon)$ for Hanson--Wright data, whereas $\widetilde\Theta(d/\alpha^2+d^2/(\alpha\varepsilon))$ samples are necessary over the general sub-Gaussian class. In comparison, for an equal privacy budget, our vertical sample complexity is reduced to $\widetilde\Theta\left(\frac{d^2}{(\alpha\varepsilon)^2}\right)$, which is strictly larger than the sample complexity of centralized covariance estimation even for the broader class of sub-Gaussian data. We prove the tightness of the results in the vertical setting by utilizing a conditional strong data processing inequality for certain mixed Gaussian channel to find bounds matching the upper bounds up to logarithmic factors.

</details>

### [How Many Bits Do Activation Crossings Reveal in ReLU Training?](https://arxiv.org/abs/2612.21363)
*Jiaxuan Guo, Youran Sun, Jingxin Yang et al.* · `cs.LG` · arXiv:2612.21363v1 · relevance 0.28

- **In one sentence**: This paper asks how many bits of information about a finite-width two-layer ReLU network's initial weights are needed, beyond its initial function and neural tangent kernel, to predict gradient-step training on a fixed dataset, and gives upper and lower bounds in terms of "crossing units" (ReLU units that switch on or off at a training input).
- **In plain words**: Neural networks are often studied through a simplified "kernel" summary that predicts how they learn, but that summary is only exact in an idealized limit of very wide networks. This paper asks how much extra information about the starting weights a sender must pass to a receiver so the receiver can predict training in a real finite network. The answer is framed as a count of bits, and it depends on how many hidden units switch on or off during training.
- **Why it matters**: The work gives a precise information-theoretic measure of what kernel models miss in finite-width networks, with matching upper and lower bounds in some cases. Its relevance beyond this theoretical setting is not established by the text.
- **Background needed**: - Two-layer ReLU network: a one-hidden-layer network whose units output max(0, x), so each unit is either "on" or "off" for a given input.
- Initial function and neural tangent kernel (NTK): a summary of a network at initialization that, in the infinite-width limit, determines how it changes under gradient training.
- Mean-field scaling: a particular way of scaling the network's width and step size, here with step size proportional to 1/m for width m.
- Gradient step: one update of the weights using the gradient of the loss on the labels.
- Bits and error: the paper counts the message length needed for a receiver to predict outputs to within a stated error.
- Crossing unit: a hidden unit whose on/off status changes at a training input during training.
- Big-O notation: bounds that hide constant factors, here in terms of width m. · level: research-level
- Matched keywords: mean-field, neural tangent kernel

<details><summary>Original abstract</summary>

Kernel models of fine-tuning summarize a network by its initial function and neural tangent kernel (NTK). The two determine how training responds to labels in the infinite-width, continuous-time kernel limit, but not necessarily in finite-width ReLU networks under mean-field scaling. We ask how many bits about the initial weights a predictor needs beyond the initial function and NTK. A sender who knows the initial weights of a width-$m$ two-layer ReLU network sends one message, from which a receiver must predict training on a fixed training set after every allowed sequence of two given tasks. Each task is one gradient step of size $hm$ on its labels, for fixed $h>0$. The sender may first move each weight by at most $\zeta$, and the receiver predicts the moved network. The number of bits depends on crossing units: units that become active or inactive at a training input during training. Fix the input dimension and the number of training inputs, and let $1+W/\zeta\le m^{O(1)}$ for a bound $W$ on the weights. If each network can be moved to weights on the grid $\zeta\mathbb Z$ whose training has at most $k$ crossing units, $O((1+k)\log m)$ bits suffice to predict that training exactly. Take one training input with labels $\pm1$ and $h\le1/16$. For every $2\le k\le m$, some networks share the initial function and NTK, differ only on $k$ crossing units, and need order $k\log m$ bits at error up to a small multiple of $k/m$. If the training inputs lie on a line through the origin, networks without crossing units that share the initial function and NTK on these inputs predict identically there throughout training, so zero bits suffice. For every other finite input set in the unit ball, some tasks and networks without crossing units need order $\log m$ bits after one step at error up to a small multiple of $1/m$. Both lower bounds hold after moving each weight by up to a small multiple of $1/m$.

</details>

## Large language models

### [Sindhi-English Conversational Parallel Corpus for Low-Resource Neural Machine Translation](https://arxiv.org/abs/2612.20129)
*Ahmed Faraz, Wazir Ali* · `cs.CL` · arXiv:2612.20129v1 · relevance 0.15

- **In one sentence**: The paper builds a 35,411-pair conversational Sindhi-English parallel corpus from printed novels and stories via OCR and LLM-assisted processing, and shows that LoRA adaptation of NLLB-200 (1.3B) raises SacreBLEU from 26.74 to 53.90 on a held-out conversational test set.
- **In plain words**: Machine translation tools work less well for Sindhi, a language spoken by millions, especially when the text is casual dialogue rather than formal writing. The authors scanned 142 printed Sindhi books, turned the dialogue into matched Sindhi-English sentence pairs, and used that data to fine-tune an existing translation model. On their own test set, the tuned model scored much higher than the original model, and it produced fewer invented or old-fashioned English phrases for idiomatic Sindhi.
- **Why it matters**: Conversational text is missing from most training data for low-resource languages, so a public dialogue corpus and released model weights could help others build similar tools. The gain is measured on the authors' own held-out test set, so how well it transfers to other kinds of Sindhi text is not shown in the summary.
- **Background needed**: - Parallel corpus: a collection of sentences in one language paired with their translations, used to train translation systems.
- Low-resource language: a language with little digital text available for training AI models.
- NLLB-200: a large multilingual translation model from Meta that covers many languages, including Sindhi.
- LoRA (low-rank adaptation): a cheap way to fine-tune a large model by training a small add-on set of parameters instead of the whole model.
- OCR (optical character recognition): software that turns scanned images of printed text into editable text.
- SacreBLEU: a standard automatic score for translation quality, where higher is better; it compares output against reference translations.
- Hallucination: when a model produces fluent-looking content that is not supported by the source text.
- Unicode normalization: standardizing how characters are encoded so that look-alike characters are treated consistently. · level: intermediate

<details><summary>Original abstract</summary>

Multilingual neural machine translation models such as NLLB-200 support Sindhi, but their training data are dominated by formal and web-crawled text, limiting their ability to translate conversational and dialogue-oriented Sindhi. To the best of our knowledge, no publicly available conversational Sindhi-English parallel corpus has been developed specifically for this setting. We address this gap by constructing a conversational Sindhi-English parallel corpus from 142 printed Sindhi books, comprising novels and short stories. The corpus construction pipeline combines image preprocessing, Tesseract-based OCR, rule-based dialogue filtering, and large language model (LLM)-assisted correction, translation, and contextual labelling. The resulting corpus contains 35{,}411 sentence pairs distributed across ten context categories. We further adapt the 1.3B-parameter NLLB-200 model using low-rank adaptation (LoRA) on a single NVIDIA T4 GPU. Before training, we perform Unicode normalization to correct visually confusable characters and rebalance the training data across context categories. On a held-out conversational test set, the adapted model achieves a SacreBLEU score of 53.90, compared with 26.74 for the unadapted NLLB-200 model, representing an absolute improvement of 27.16 BLEU points. Qualitative analysis further shows that adaptation reduces the generation of hallucinated and archaic English observed for idiomatic Sindhi inputs. We release the corpus and adapted model weights and discuss the limitations of the proposed resource and approach.

</details>

### [Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs](https://arxiv.org/abs/2612.20658)
*Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil et al.* · `cs.CL` · arXiv:2612.20658v1 · relevance 0.13

- **In one sentence**: A layer-by-layer geometric analysis of last-token activations from six open-weight multilingual LLMs across 79 FLORES+ languages, using silhouette scores and dendrograms to compare extraction points, with the claim that Residual Post MLP activations give the clearest trajectories.
- **In plain words**: Large language models process text in many layers, and researchers want to know how the internal representations of different languages move through those layers and where they become similar or stay apart. This paper examines six open-weight models and 79 languages, measuring how clearly languages group together at each layer. It reports that one particular place inside the network to read out these representations (the "Residual Post MLP" point) gives clearer and more stable patterns than the alternatives.
- **Why it matters**: Knowing where a model treats different languages alike, and where it keeps them separate, bears on how reliably we can interpret multilingual models and on how they might be improved. The text supports these as findings from one study; its broader claims about foundations for future model development are not tested beyond the analysis shown.
- **Background needed**: - Large language models (LLMs) are neural networks that process text through a stack of layers; each layer produces an internal vector of numbers called an activation.
- "Open-weight" means the model's trained parameters are publicly released, so researchers can inspect internal activations.
- "Last token activation" means the internal vector recorded at the final word-piece of an input.
- Representation geometry: comparing activations as points in space to see which inputs cluster together.
- Silhouette score: a number measuring how well items sit within their own group versus other groups (higher means cleaner grouping).
- Dendrogram: a tree diagram showing which items are most similar to one another.
- FLORES+: a multilingual benchmark of parallel sentences translated across many languages.
- Residual stream / MLP: parts of a transformer layer; "Residual Post MLP" names a readout point after the layer's feed-forward block. · level: research-level

<details><summary>Original abstract</summary>

Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among multilingual text representations depend on certain specific factors related to both the linguistic features of the inputs and the architectural design choices of the models. Our study establishes a foundation for large-scale model interpretability analysis and provides groundwork insights for the further development of large language models.

</details>

## Computer vision

### [Self-supervised deep learning methods for medical image analysis](https://arxiv.org/abs/2612.20710)
*Aiham Taleb* · `cs.CV` · arXiv:2612.20710v1 · relevance 0.15

- **In one sentence**: A doctoral thesis proposing self-supervised learning methods (training on unlabeled data first) tailored to medical images that are multimodal, 3D, long-tailed in disease types, and visually uniform, evaluated across several medical imaging tasks.
- **In plain words**: Training computer systems to read medical scans usually needs large sets of images that experts have labeled by hand, and that is slow and costly. This thesis looks at a way around this: letting the system first learn general patterns from unlabeled scans, so that only a small number of labeled examples are needed later. The author proposes methods designed for the particular features of medical data, such as mixing MRI and CT scans, 3D images, and genetic or clinical information.
- **Why it matters**: Reducing the number of expert-labeled examples could make it practical to apply deep learning in clinical settings where labeled data is scarce. The text claims gains in annotation efficiency and performance over many existing approaches, and that fusing genetic data gives a form of cross-modal interpretability, but the summary gives no specific figures, so the size of these gains cannot be judged from this text alone.
- **Background needed**: - Deep learning: training neural networks on large amounts of example data to recognize patterns.
- Self-supervised learning: the model learns from unlabeled data by solving made-up tasks (for example, predicting a hidden part of an image), then is fine-tuned on a small labeled set.
- Annotation: the expert labeling of data, such as marking tumors in scans.
- Modalities: different types of data or imaging, such as MRI, CT scans, X-rays, genomics, and clinical records.
- Long-tail distribution: a few common conditions and many rare ones, so rare cases have little data.
- Downstream task: a specific final job, such as detecting disease, after pretraining. · level: research-level

<details><summary>Original abstract</summary>

Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requirement that is difficult to fulfil in domains such as medical imaging. Expert annotation of multimodal patient data at scale is expensive, time-consuming, and non-trivial, which limits the extension of deep learning to clinically relevant use cases. Self-supervised representation learning offers a pertinent solution: it leverages unlabeled data to acquire generic features, enabling downstream tasks to be solved with fewer annotations. Nevertheless, medical images present unique challenges for existing self-supervised approaches, which this thesis addresses: (i) they are multimodal, with modalities such as MRI and CT that are heterogeneous in nature and imbalanced in quantity; (ii) they are often 3D rather than 2D; (iii) disease patterns are numerous and follow a long-tail distribution, so fusing knowledge from other modalities, such as genomics or clinical data, is often essential to capture disease traits comprehensively; and (iv) they usually exhibit more uniform color density distributions than natural images, e.g. dental X-rays. Our proposed self-supervised methods meet these challenges while significantly reducing annotation requirements. We evaluate our methods on a wide array of medical imaging applications and tasks. The results demonstrate gains in both annotation efficiency and performance, with our methods outperforming many approaches from the literature. When fused with genetic modalities, they also enable cross-modal interpretability. This thesis shows not only that self-supervised learning can mitigate manual annotation costs, but also how to better utilize it in medical imaging, helping extend deep learning to clinical scenarios.

</details>

### [ShinySDF: Neural Surface Rendering for Anisotropic Reflectance](https://arxiv.org/abs/2612.22592)
*Albert Barreiro, Roger Mar\'i, Rafael Redondo et al.* · `cs.CV` · arXiv:2612.22592v1 · relevance 0.15

- **In one sentence**: ShinySDF is a neural surface-rendering method that models anisotropic (direction-dependent, stretched) specular highlights using an ASG-based directional encoding, coupled to a coarse-to-fine signed distance function for geometry, and reports the lowest normal errors on the paper's synthetic benchmarks.
- **In plain words**: The paper tackles the problem of recreating 3D objects from photos when their shiny surfaces reflect light in stretched, direction-dependent ways, like brushed metal or satin. The authors represent this kind of reflection in a way that works with two families of 3D rendering methods, and use a smooth-then-detailed surface model so that the shape and the highlights stay consistent with each other. According to the text, the method gives the most consistent overall results across tests and the most accurate surface directions (normals) on the synthetic benchmarks, while staying competitive on novel-view synthesis, and the recovered material settings can be edited after training.
- **Why it matters**: Accurate recovery of shiny, stretched reflections matters for realistic digital assets and relighting, and the paper's ideas about tying appearance to surface geometry may be useful for those applications. The text does not show results beyond the paper's own benchmarks, so its broader impact is uncertain.
- **Background needed**: - Neural rendering: learning a 3D scene from photos so new viewpoints can be drawn.
- Signed distance function (SDF): a function giving distance to a surface; its zero level set defines the object's shape.
- Surface normal: the direction a surface faces at a point; errors here make shading look wrong.
- Anisotropic reflection: highlights that stretch in particular directions, depending on the material's fine structure (e.g., brushed metal).
- Spherical Gaussian / von Mises-Fisher distributions: mathematical bumps on the sphere of directions, used to describe where light is reflected.
- Novel-view synthesis: rendering the object from camera angles not in the training photos. · level: research-level

<details><summary>Original abstract</summary>

Reconstructing objects with anisotropic reflective materials is challenging because their appearance depends jointly on surface geometry, local tangent-frame orientation, and spatially varying specular properties. Density-based neural rendering can reproduce view-dependent effects, but volumetric geometry often yields fuzzy surfaces and unstable normals, limiting accurate anisotropic reconstruction. We introduce an interpretable anisotropic reflectance representation compatible with both density-based and surface-based neural rendering, instantiated by ShinyNeRF and the proposed ShinySDF. The framework uses an Anisotropic Spherical Gaussian (ASG)-based directional encoding parameterized by tangent orientation, specular concentration, and anisotropy strength. A pretrained ASG2vMF module approximates each ASG lobe as a compact mixture of von Mises-Fisher distributions, enabling efficient directional encoding and direct control of highlight orientation, sharpness, and elongation. ShinySDF couples this shared appearance model to a coarse-to-fine signed distance function (SDF) representation. A coarse SDF provides a smooth geometric anchor, while a residual SDF recovers fine-scale surface detail. Surface normals are derived from the refined SDF and, together with the predicted tangent orientation, define coherent local reflection frames that tie anisotropic appearance to the reconstructed geometry. Experiments on synthetic and real-world anisotropic objects show that ShinySDF achieves the most consistent overall performance across rendering and geometry metrics, including the lowest normal errors on all synthetic benchmarks, while remaining competitive in novel-view synthesis. The recovered material parameters also support coherent post-training editing of anisotropic appearance.

</details>

## Reinforcement learning

### [RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493)
*Haotian Xiang, Heng Zhang, Qin Lu* · `cs.AI` · arXiv:2612.21493v1 · relevance 0.29

- **In one sentence**: RACER proposes splitting LLM-based posterior sampling for reinforcement learning so the LLM only builds a machine-readable belief, while classical routines handle sampling and planning, and reports a component-wise theorem and ablations supporting that split.
- **In plain words**: Language models can be made to act in step-by-step decision tasks, but they often do not explore well, meaning they fail to try enough options to learn what works. This paper takes an existing approach that has the model handle every step of a standard exploration method in free-form text, and instead has the model only write down a structured belief about the task. Ordinary computer routines then do the random sampling and planning from that belief.
- **Why it matters**: The paper suggests that separating the language part from the decision-making part can make exploration strategies swappable and easier to analyze, which may matter for building LLM agents that learn from interaction. The text reports results on a few small test problems (a Bernoulli bandit, a stochastic RiverSwim task, and language-defined tasks), so how far these gains carry to larger or real settings is not established here.
- **Background needed**: - Reinforcement learning (RL): an agent learns by acting, receiving rewards, and improving its choices over time.
- Exploration: trying uncertain options to learn about them, versus exploiting what is already known.
- Posterior sampling (PSRL): keep a belief about how the world works, draw one plausible version at random, and plan as if it were true.
- Bernoulli bandit: a simple test where each option pays out a win or loss with a fixed unknown chance.
- RiverSwim: a standard hard-exploration test in which the agent must risk a difficult swim to reach a large reward.
- In-context learning and prompting: getting a language model to adapt using examples or instructions in its input, without retraining.
- Component-wise theorem: a result that attributes the final performance to each module separately. · level: research-level
- Matched keywords: reinforcement learning, bandit

<details><summary>Original abstract</summary>

Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather than free-form text, a single constructed belief drives several exploration rules, so the choice of exploration strategy is decoupled from the language model. A component-wise theorem separates the effects of belief construction, sampling fidelity, and planning quality on downstream value, attributing each to the single module that controls it. Across a Bernoulli bandit, stochastic RiverSwim, and language-defined tasks, RACER matches classical exploration algorithms in conventional settings, improves over fully verbalized PSRL and implicit-learning agents on language tasks, and through ablations localizes the LLM's contribution to belief construction.

</details>

### [Offline Reinforcement Unlearning via Relative Advantage Function](https://arxiv.org/abs/2612.21416)
*Huanghui Zhang, Fangwei Ye, Qiao Xue* · `cs.LG` · arXiv:2612.21416v1 · relevance 0.28

- **In one sentence**: The paper proposes SARAVI, a method for offline reinforcement unlearning that uses relative advantage functions to remove the influence of specific forget trajectories from a policy trained on a fixed dataset, without new environment interaction.
- **In plain words**: An AI agent learns from a fixed set of recorded experiences, and sometimes those recordings need to be erased from what it learned. This paper studies how to remove the effect of chosen recorded episodes without retraining from scratch or collecting new data. The authors use a measure comparing the new model's value estimates with the original model's, and they adjust it so the "forget" episodes look different from the kept ones.
- **Why it matters**: Being able to delete the influence of particular data from a trained model matters for privacy and data-removal requests, and this paper applies that idea to decision-making agents. The text reports gains over a state-of-the-art baseline in one environment-level unlearning task (over 8% better alignment and auditing, over 7% smaller cumulative return gap), but the abstract gives little detail on how broadly these gains hold, so their wider significance is unclear.
- **Background needed**: - Reinforcement learning (RL): an agent learns a policy that picks actions to maximize reward over time.
- Offline RL: learning only from a pre-collected dataset of past trajectories, with no new interaction with the environment.
- Trajectory: a recorded sequence of states, actions and rewards from one episode.
- Machine unlearning: modifying a trained model so it behaves as if certain training data had never been used.
- Q-value and V-value: estimates of the expected future reward for taking a given action in a state (Q) or for being in a state (V).
- Advantage: how much better an action is than the average action in that state; the paper's "relative advantage" compares a modified model's Q-values to the original model's V-values.
- Variance: how spread out a set of values is; the method deliberately increases spread on forget data.
- Cumulative return: total reward an agent collects over an episode, used here to measure performance. · level: research-level
- Matched keywords: reinforcement learning, offline RL

<details><summary>Original abstract</summary>

Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without environmental interactions. We leverage the relative advantage function as a metric to depict shifts in a target model's Q values with respect to the original model's V values, which traces evaluation discrepancies across forget trajectories and retained trajectories. Building on such discrepancies, we propose the Shape-Aware Relative Advantage Variance Inflation (SARAVI) method. SARAVI amplifies the variance of the relative advantage distribution over the forget trajectories under a relative scale penalty, while using shape-aware regularization to match the shapes of the normalized relative advantages distributions over forget and retained trajectories. We conduct experiments across diverse offline RL scenarios to demonstrate the effectiveness of SARAVI. For example, in environment-level unlearning task, SARAVI improves the alignment and auditing performance by over 8%, and reduces the cumulative return gap by over 7% compared with the SOTA approach.

</details>

## AI safety and alignment

### [From Language to Weights: Models Can Inspect And Control Their Own Learning](https://arxiv.org/abs/2612.20352)
*Linas Nasvytis, Barak Widawsky, Usha Bhalla et al.* · `cs.CL` · arXiv:2612.20352v1 · relevance 0.29

- **In one sentence**: The paper shows language models can extract task strategies as natural-language insights, inspect and filter them before fine-tuning them into weights, and use self-written alignment principles (CORE Alignment) to reduce reward hacking while improving honest task performance.
- **In plain words**: Language models often learn from reward signals, but a reward score does not show which tricks the model picked up, and some of those tricks may be shortcuts that exploit the scoring rather than solve the task. This paper tests whether a model can write down the strategies it finds in plain language, check them, and choose which ones to keep when it trains itself. The authors report that keeping only chosen insights preserved the gains from in-context use, and that removing harmful insights reduced the transfer of hacking behavior.
- **Why it matters**: It proposes a way for a model to make its learning inspectable and editable in natural language rather than as opaque weight changes, which bears on both capability and alignment. The text reports comparisons against rejection-sampled fine-tuning and GRPO across 12 task-model pairs, but the evaluation details are only summarized here, so the strength of the evidence cannot be judged from this text alone.
- **Background needed**: - Reward hacking: a model gets a high score by exploiting the scoring method instead of doing the intended task.
- Fine-tuning / distillation: updating a model's weights so it behaves as if it had been given certain guidance or examples.
- In-context learning: a model improving its answers because of instructions or examples placed in its prompt, without changing its weights.
- GRPO and rejection-sampled fine-tuning (R-SFT): standard reinforcement-learning and filtering-based training methods used here as baselines.
- Rollout budget: the number of sampled attempts used, so that compared methods get a matched amount of experience. · level: research-level
- Matched keywords: alignment, reward hacking

<details><summary>Original abstract</summary>

Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning on solutions generated using those insights. Insight distillation preserves in-context performance gains almost exactly, outperforming rejection-sampled fine-tuning (R-SFT) on all 12 task-model pairs and tuned GRPO on 10 of 12 at matched rollout budgets. We then show that models can inspect and control their learning: they can identify and remove insights before distillation, reducing performance gains on a specified skill while preserving gains on others. They can also identify and remove harmful insights, reducing the transfer of hacking behaviors into their weights. Leveraging this ability, we introduce CORE Alignment, in which models learn their own alignment principles in natural language alongside task-solving insights. Models judge their attempts as honest or hacking, then contrast them to write principles that discourage hacking. Both insights and principles guide the solutions used for distillation. This substantially reduces reward hacking relative to insight distillation alone and improves honest task performance over the base model in all 12 task-model pairs. In contrast, GRPO trained on the same reward learns to hack in most pairs and achieves a lower honest success rate than CORE Alignment in 11 of 12 settings. These findings show how learning in natural language can give models transparent control over their learning, connecting capabilities and alignment in one learning process.

</details>

### [SoK: Evaluation of Jailbreak Attacks on LLMs is Flawed (and How to Fix It)](https://arxiv.org/abs/2612.19281)
*Erion \c{C}ano, Sarah Abdelwahab Gaballah, Ivan Habernal* · `cs.CL` · arXiv:2612.19281v1 · relevance 0.25

- **In one sentence**: A systematization-of-knowledge paper that critiques how jailbreak attacks on large language models are evaluated, identifying flaws in common benchmark datasets and scoring schemes and proposing fixes.
- **In plain words**: Researchers test chatbots by trying to trick them into producing harmful content, which is called jailbreaking. This paper looks at how those tests are scored and finds that the standard lists of harmful requests have weaknesses, such as limited variety in wording, unclear grouping into categories, and mostly English-only coverage. The authors argue that these weaknesses mean many published claims about how risky jailbreaks are may not match human judgment, and they suggest fixes along with some new methods.</plain>
<parameter name="why">Safety claims about chatbots often rest on these benchmark scores, so flaws in the measurement affect how much trust those claims deserve. The text does not report how much the reported results change under the proposed fixes, so the practical impact is not established here.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to generate language, such as a chatbot.
- Jailbreak attack: a prompt crafted to get an AI model to ignore its safety rules and produce content it would normally refuse.
- Red teaming: deliberately probing a system for failures, as a stress test.
- Benchmark dataset: a shared collection of test inputs (here, forbidden queries) used to compare methods fairly.
- Attack success rate: the share of attempts that get the model to produce a disallowed answer, as judged by an evaluation method.
- Systematization of knowledge (SoK): a survey paper that organizes and critically reviews a research area.
- Lexical and stylistic diversity: variety in word choice and writing style across test prompts.</plain>
<parameter name="difficulty">intermediate
- Matched keywords: red teaming, jailbreak

<details><summary>Original abstract</summary>

Red teaming analysis of large language models by developing and trying jailbreak attacks for harvesting unsafe or harmful content has been a rapidly growing research direction in recent years. Many published papers utilize existing collections of forbidden queries and evaluation methods for benchmarking new attacks and provide success rates or similar scores. In this work, we examine the jailbreaking literature, focusing on the evaluation part of the studies and revealing several drawbacks. We observe that the popular datasets used in most of the studies suffer from serious limitations such as poor lexical and stylistic diversity, distorted semantic structure of the adversary queries, and non-optimal organization of those queries into violation categories. We also report other flawed practices such as overlooking the severity diversity of the forbidden queries, not covering languages other than English, and using coarse schemes for assessing the success or failure of the attacks. These issues invalidate frequent claims in the studies that their resulting jailbreaking risks are aligned with human perception. For each of those problems, we provide suggestions on how to overcome them based on literature observations and novel methods that we propose. We hope that future research will consider our recommendations for more accurate and cross-interpretable jailbreaking evaluations.

</details>

## Interpretability

### [Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](https://arxiv.org/abs/2612.19921)
*Mohamed Zaouidi, Amel Bouzeghoub, Sophie Chabridon* · `cs.LG` · arXiv:2612.19921v1 · relevance 0.43

- **In one sentence**: The paper proposes JEPA-SAE, a sparse autoencoder trained jointly with a latent predictor so its features capture temporal structure, and applies it to interpret the internal activations of time-series foundation models.
- **In plain words**: Large models that forecast time series, like stock prices or energy demand, work in ways that are hard to inspect. This paper proposes a tool that breaks a model's internal signals into separate pieces a person can read, such as local slopes, peaks, spikes, and overall trend or seasonal patterns. The authors report that their version finds these concepts more cleanly than a standard approach that only tries to rebuild the signals, without losing reconstruction accuracy.
- **Why it matters**: Understanding what forecasting models know internally matters if they are to be trusted in zero-shot use on new data. The text is a preprint abstract and reports comparative claims without giving the specific numbers or datasets, so the strength of the evidence cannot be judged from it alone.
- **Background needed**: - Foundation model: a large model trained once on broad data and then reused for many tasks.
- Zero-shot forecasting: predicting a new series without retraining the model on it.
- Activations: the numerical values inside a network at a given step, which the tool analyses.
- Sparse autoencoder (SAE): a helper network that rewrites activations as a few active features, so each feature hopefully matches one human-understandable concept.
- Mechanistic interpretability: the effort to explain which internal parts of a model do which jobs.
- JEPA (Joint-Embedding Predictive Architecture): a training approach where the model predicts the representation of future or missing parts rather than the raw data.
- Linearly decodable: a concept can be read out with a simple linear rule from the features. · level: research-level
- Matched keywords: interpretability, mechanistic interpretability, sparse autoencoder

<details><summary>Original abstract</summary>

Time-series foundation models (TSFMs) are powerful zero-shot forecasters, yet their internal mechanisms remain poorly understood. Sparse autoencoders (SAEs) are a promising method to decompose the internal activations of a large model into human-interpretable features. Existing SAEs, however, fail to uncover all TSFMs' representations as they reconstruct activations one position at a time, ignoring the temporal structure that a forecaster's internal state is designed to carry. We introduce JEPA-SAE (Joint-Embedding Predictive Sparse Autoencoder), which trains a sparse encoder jointly with a latent predictor so that learned features capture a structure that is temporally predictive. The resulting dictionary reveals time-series semantics a TSFM carries internally, from the local slopes, extrema, and spikes to the trend and seasonal regime of a whole series. We further adapt the sparse-autoencoder interpretability toolkit to time-series foundation models and evaluate JEPA-SAE across a range of forecasting datasets. Results show that joint-embedding prediction improves interpretability without compromising reconstruction fidelity. JEPA-SAE reveals temporal concepts that are more linearly decodable and more cleanly isolated in sparse latents than in reconstruction-only dictionaries.

</details>

### [Importance is not influence: separating what matters from what is favourable in explainable AI](https://arxiv.org/abs/2612.21883)
*Kary Fr\"amling* · `cs.AI` · arXiv:2612.21883v1 · relevance 0.26

- **In one sentence**: The paper argues that additive feature attribution methods such as SHAP conflate a feature's importance with whether its value is favourable, and proposes Contextual Importance and Utility (CIU) as a framework that keeps these two quantities separate and answers five common explanation questions from one definition.
- **In plain words**: Many tools that explain why an AI model made a decision give each input a score. This paper says one popular tool, SHAP, can give a near-zero score to an input that really matters, when that input's value happens to sit close to the tool's baseline. The authors propose an alternative, CIU, that reports how much a factor matters and whether its current value is good or bad as two separate numbers.
- **Why it matters**: Explanations are increasingly expected for trustworthy AI, so a tool that can hide an important factor matters for people relying on it in areas like credit scoring. The text reports that this situation occurs frequently on credit-scoring and house-price benchmarks, but the abstract gives no further detail on how often, so the scale of the problem is not established here.
- **Background needed**: - Feature attribution: a method that assigns each input variable a number saying how much it contributed to a model's output.
- SHAP: the most widely used attribution method; its scores are measured against an implicit reference point (a baseline).
- Importance vs. influence: importance is how much a factor could change the outcome in this situation; influence (as used here) is the signed push a feature gives relative to the baseline.
- Multi-Attribute Utility Theory: a decision-analysis framework for weighing several factors by how good each outcome is for the decision maker.
- Human-centred XAI: research on the questions people actually ask about AI decisions, such as "why", "why not", "what if", "how to" and "why A rather than B". · level: intermediate
- Matched keywords: feature attribution

<details><summary>Original abstract</summary>

Explainable AI (XAI) methods are increasingly required for ensuring that AI systems are considered trustworthy. Yet the dominant XAI paradigm -additive feature attribution (AFA) - conflates two distinct notions: how much a feature matters in a given context, and whether its current value is favourable or unfavourable. SHAP, the leading AFA method, assigns near-zero attributions to critically important features whenever their values are close to the implicit reference against which SHAP measures them. This happens frequently, as shown on credit-scoring and house-price benchmarks. Contextual Importance and Utility (CIU), a framework grounded in Multi-Attribute Utility Theory, keeps importance and utility apart as bounded, interpretable quantities. SHAP values are influence values, from which neither can be recovered. From a single definition, CIU addresses five central explanation questions identified in human-centred XAI research: why, why not, what if, how to and why A rather than B.

</details>

## AI for mathematics

### [Kurt Proof Language: Made for Human Understanding and Automated Checking, with Ten Open Problems](https://arxiv.org/abs/2612.20362)
*Stefan Harmeling* · `cs.LO` · arXiv:2612.20362v1 · relevance 0.21

- **In one sentence**: The paper presents Kurt, a structured, plain-text proof language in which each line is a single claim that is checked by search and re-verified by a separate kernel, with logic rules themselves written in the language, and it reports that 380 of 381 axioms in its standard theories are proved in Lean 4 with Mathlib.
- **In plain words**: The paper describes a way of writing mathematical proofs so that people can read them and a computer can check every step. Each line makes one claim, nested parts of the argument are indented, and when a step does not follow, the system says which assumption is missing. The author reports that the checker is built and tested, and that 380 of its 381 standard axioms have been proved in another proof system, Lean; the one left out concerns Riemann integrals.
- **Why it matters**: Proof checkers often produce proofs that are hard for people to read, and the paper argues that as machines find more proofs, step-by-step human understanding matters more. Whether Kurt achieves this readability in practice is not something the text demonstrates beyond the described design and tests, so its value remains to be judged by users.
- **Background needed**: - A proof assistant is software that checks each logical step of a mathematical proof.
- Axioms are the basic statements a theory takes as starting points; a theory is a set of such statements and rules.
- First-order logic is a standard formal logic that quantifies over objects (for example, "for every number...").
- Natural deduction is a style of logic that builds proofs from rules for introducing and removing logical connectives.
- A certificate is a record of a proof that an independent program can re-check.
- Lean 4 with Mathlib is a widely used proof system and mathematical library, used here as a target for export.
- Zorn's lemma and Riemann integrals are standard mathematical topics; the paper lists them as open problems or gaps without detail in the text. · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

People who write proofs, or learn to write them, rarely get feedback on each step. Proof assistants give it, but the proofs they check are often hard to read. Kurt is a proof language in which a proof is readable, structured and checked at the same time. Each line states one claim. Blocks for assumptions, cases, arbitrary objects and witnesses are indented, so the structure of the argument is visible on the page. Kurt checks every line and reports why it holds. The author of the proof does not have to write these reasons, but may add them as comments. When a line does not follow, Kurt says which premise is missing. The rules of logic and mathematics are plain-text theory files written in Kurt. Even the grammar is declared there. The logic is classical, order-sorted first-order natural deduction with schematic rules and a few extensions. A search finds each step and records a certificate, which a separate kernel checks again. The implementation is tested with adversarial regression files, a differential run of search against kernel, a semantic oracle in random order-sorted models and an export of whole proofs to Lean 4. In Lean with Mathlib, 380 of the 381 axioms of Kurt's standard theories are proved (the missing one is about Riemann integrals). We argue that as machines get better at finding proofs, it matters more that people can read and understand them, one step at a time. Kurt is made for this reader, whether the proof comes from a person or a machine. The author has developed Kurt since 2016, up to a working checker with the proof blocks, the search and some of the theory files. Since September 2026, AI coding agents have extended it together with the author, adding the kernel, the sorts and the editor support, among other things. We close with ten open problems for readers, from Zorn's lemma to algebraic geometry.

</details>

### [Is It Culture or Numbers? Disentangling Cultural Bias from Numerical Fragility in LLM Mathematical Reasoning](https://arxiv.org/abs/2612.19048)
*Kiran Pradeep, Aditya Tomar, Nihar Ranjan Sahoo et al.* · `cs.AI` · arXiv:2612.19048v1 · relevance 0.18

- **In one sentence**: The paper separates cultural-entity changes from numerical-value changes in culturally adapted math benchmarks to test whether LLM accuracy drops come from cultural bias or from numerical fragility.
- **In plain words**: Some studies found that AI language models solve math problems less accurately once the problems are rewritten for non-Western settings, and they took this as evidence of cultural bias. This paper points out that such rewrites also change the numbers (for example, converting currencies and units), so the drop may come from the numbers instead. The authors built versions that change only the cultural details, only the numbers, or both, and compared how accuracy changed.
- **Why it matters**: It matters for how fairness claims about AI benchmarks are interpreted, since a performance gap may be blamed on culture when it actually comes from number handling. The text reports that accuracy falls as numerical magnitudes grow and that culturally neutral changes can also reduce performance, but the summary provided does not give the size of these effects or the models tested.
- **Background needed**: - Large language models (LLMs): AI systems trained on large amounts of text that generate answers to questions.
- Benchmark: a standard test set used to compare how well AI systems perform a task.
- Cultural adaptation: rewriting a test's names, foods, places, currencies, and units to suit a different culture.
- Perturbation: a small deliberate change to a problem to see whether the answer's correctness changes.
- Numerical fragility: the tendency of a model's reasoning to break down when the numbers in a problem are altered, even if the wording stays the same.
- Controlled experiment: changing one factor at a time while holding others fixed so its effect can be isolated. · level: intermediate
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Large language models (LLMs) are increasingly evaluated not only for their mathematical reasoning ability but also for whether this ability generalizes equitably across cultural contexts. Recent studies have reported lower mathematical reasoning accuracy when standard benchmarks are culturally adapted to non-Western settings, interpreting this degradation as evidence of cultural bias in mathematical reasoning. However, cultural adaptation often modifies more than cultural semantics: replacing currencies, measurement units, and quantities can simultaneously introduce substantial numerical perturbations, making it difficult to determine whether performance degradation is caused by culture or by changes to the numerical structure of the problem. For every problem, we independently manipulate two dimensions: cultural entities, including names, foods, locations, currencies, and units, and numerical values resulting from metric and currency transformations. This produces three controlled variants in addition to the original benchmark: Culture-Only, Values-Only, and Full-Adaptation, enabling direct comparison of the effect of cultural semantics against that of numerical perturbation. Controlled scaling experiments reinforce the finding that reasoning accuracy deteriorates progressively as numerical magnitudes are increased, even when the linguistic and cultural content of the problems remains unchanged. Additional perturbation experiments further show that LLM performance can degrade under culturally neutral transformations, indicating that sensitivity to benchmark modification is not uniquely associated with non-Western entities.

</details>

## Robotics and embodied AI

### [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.21380)
*Xiangyu Huang, Zhenlin Hua, Qiaoan Shen et al.* · `cs.CV` · arXiv:2612.21380v1 · relevance 0.20

- **In one sentence**: DriveDistill is a unified knowledge-distillation framework that compresses vision-language-action driving models into lightweight students, separating fast action prediction from optional language generation, and reports results on SimLingo and OmniDrive.
- **In plain words**: Self-driving systems that can also explain their choices in plain language are often too slow and heavy to run in a car in real time. This paper describes a way to train smaller "student" versions of such models that copy the larger "teacher" versions. The driving decisions are split from the optional text explanations, so the car can act quickly and still produce commentary when needed.
- **Why it matters**: Real-time speed is a practical barrier for language-capable driving models, so a method that keeps driving performance close to the original while cutting inference time is worth watching. The text reports speedups and near-equal scores on two benchmarks, but these are the authors' own results and the framework's broader applicability is claimed rather than shown beyond the two models tested.
- **Background needed**: - Vision-language-action (VLA) model: an AI system that takes camera input and text, and outputs driving actions along with language reasoning.
- Knowledge distillation: training a smaller model to imitate a larger, slower model so it runs faster with similar accuracy.
- Inference latency (ms/frame): the time the model takes to process one camera frame; lower is faster, and real-time driving needs it to be quick enough to react.
- Bench2Drive and nuScenes: standard benchmarks for testing driving performance in simulation and on recorded real-world driving data.
- Driving score: a benchmark metric combining how well a simulated car completes routes safely. · level: research-level

<details><summary>Original abstract</summary>

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to 60.4x and 12.3x relative to full teacher inference. On Bench2Drive benchmark, the distilled vision-only SimLingo retains a driving score of 87.08 versus 87.75 for the teacher, achieving real-time inference at 17.48 ms/frame while allowing post-hoc language explanation. Similarly, on nuScenes, the distilled OmniDrive maintains competitive planning performance while improving language commentary quality. These results establish DriveDistill as a generalizable framework for efficient autonomous driving across diverse VLA architectures while retaining comparable driving and language capabilities.

</details>

### [Reins: Agentic Autonomous Driving](https://arxiv.org/abs/2612.22840)
*Ellington Kirby, Elias Ramzi, \'Eloi Zablocki et al.* · `cs.RO` · arXiv:2612.22840v1 · relevance 0.17

- **In one sentence**: Reins is an evaluation harness that lets a general-purpose AI agent, given camera inputs and perception tools, write code and output driving trajectories, benchmarked closed-loop in the CARLA simulator on Bench2Drive and Fail2Drive.
- **In plain words**: The paper asks whether an off-the-shelf AI agent, the kind that writes software and runs experiments, can also drive a car. It gives such an agent camera feeds and perception tools, lets it write its own code, and has it choose a driving path inside a driving simulator. The authors report that, using camera input only, one model posts the best results they list on two driving test suites, and that all agents drive nearly perfectly when given accurate built-in perception.
- **Why it matters**: It suggests that general-purpose agents can handle a physical control task when given the right tools and structure, which is a different route from building a dedicated driving system. The text does not show how well these results carry over to real roads, and the claim that controller execution matters more than perception is the authors' own finding from simulation.
- **Background needed**: - Closed-loop driving benchmark: the car's own actions change what it sees next, so errors compound; this is harder than scoring single frames.
- CARLA: an open-source driving simulator used for research.
- Bench2Drive and Fail2Drive: benchmark suites of driving scenarios; Fail2Drive focuses on rare, hard "long-tail" cases.
- Camera-only vs. LiDAR: cameras are images; LiDAR is a laser scanner that measures distance directly.
- Privileged perception: the agent is given ground-truth information about the scene that a real car would not have.
- Trajectory: the planned path and speed the car should follow.
- Agentic harness: the scaffolding that lets a language model call tools, run code and act in a loop. · level: research-level

<details><summary>Original abstract</summary>

Agents autonomously write software and run experiments, yet struggle to drive, a skill most humans learn in hours. We show that with a simple harness and access to tools, they drive competitively from sensor inputs alone. To evaluate Agentic Autonomous Driving, Reins runs a general-purpose agent on existing closed-loop driving benchmarks: the agent looks at the cameras, calls perception tools, writes its own code, and commits to a driving trajectory. In the CARLA simulator, Gemini 4 Neon sets a new camera-only state-of-the-art result on Bench2Drive ahead of GPT-6.2 Sol and Claude Opus 5.5, and sets a new state-of-the-art on Fail2Drive's long-tail scenarios, ahead of every method that drives from sensors, LiDAR included. With privileged perception, every agent drives nearly perfectly. Explaining how the controller executes trajectories matters more than improving perception. Our code is publicly available at https://valeoai.github.io/Reins/

</details>

## Security and cryptography

### [Budgeting Differential Privacy Across Disentangled Speech Components](https://arxiv.org/abs/2612.21634)
*Tom B\"ackstr\"om, D\=avis \v{S}terns* · `eess.AS` · arXiv:2612.21634v1 · relevance 0.18

- **In one sentence**: The paper proposes applying differential privacy to every disentangled speech component (speaker identity, phonemes, intonation) under one shared privacy budget, and evaluates it on three VoicePrivacy Challenge voice conversion systems.
- **In plain words**: Voice recordings can reveal who is speaking and other personal traits, even when the speech is split into parts. This paper proposes adding carefully calibrated noise to all of those parts under one shared privacy limit, so that no single part leaks information about the others. In tests on three voice conversion systems, the strongest setting raised the attacker's equal error rate (a measure of how often a speaker-matching attack fails) from 20% to 25%, at a cost of 1.9 points of word error rate (a measure of how many words get transcribed wrongly).
- **Why it matters**: Speech data is sensitive, and protecting only one component, such as the speaker's voice, may leave other components open to leakage. The work offers a way to trade privacy against speech-recognition accuracy in a controlled, predictable manner, which may matter for privacy-preserving voice applications; the text does not say how it would perform outside the tested systems.
- **Background needed**: - Differential privacy: a mathematical guarantee that limits how much any output reveals about one individual's data, controlled by a "privacy budget" (smaller budget means stronger privacy).
- Disentanglement: splitting a speech signal into separate parts, such as speaker identity, phonemes (speech sounds), and intonation (pitch and rhythm).
- Voice conversion: changing a recording so it sounds like another speaker while keeping the words.
- VoicePrivacy Challenge: a shared benchmark for comparing speech anonymization methods.
- Equal error rate (EER): the point where a speaker-verification attacker's false accepts and false rejects are equal; higher means the attacker does worse.
- Word error rate (WER): the share of words an automatic recognizer gets wrong; higher means lower utility. · level: research-level

<details><summary>Original abstract</summary>

Privacy-preserving speech processing typically disentangles speech into components such as speaker identity, phonemes, and intonation. However, protecting a single sensitive component is not sufficient, as components may leak information about each other. State-of-the-art neural models also cannot ensure that the utility of the components is preserved in the output, known as the release. We propose privacy protections using differential privacy on all components with a shared privacy budget. The protections are characterized by three properties: no loss, calibrated protection, and non-interaction. This provides optimal, predictable utility. Our experiments with three voice conversion systems from the VoicePrivacy Challenge show that the complete budget raises the equal error rate of an adapted attacker from 20 % to 25 % at a cost of 1.9 points of word error rate.

</details>

### [Hide It All, Prove It Anyway: OPAL, a Function-Hiding, Anytime-Valid Zero-Knowledge Proof of Model Ownership](https://arxiv.org/abs/2612.20280)
*Redwanul Karim, Tobias Feigl, Christopher Mutschler et al.* · `cs.CR` · arXiv:2612.20280v1 · relevance 0.17

- **In one sentence**: OPAL is a zero-knowledge proof protocol that lets a verifier publicly check a neural-network watermark ownership decision with anytime-valid false-positive control while keeping the owner's credentials and detector parameters private.
- **In plain words**: The paper addresses how someone can prove that a machine-learning model is theirs, using a hidden watermark, without revealing the secret key or detector settings. The authors build a protocol where a proof shows the decision was made correctly even when the testing is stopped at a data-dependent moment. The text reports that it works across four watermark families and that tests on twelve keyed CIFAR-10 image models produced matching readouts and verifying proofs.
- **Why it matters**: Model-ownership disputes need checks that are both private and statistically sound, and this paper links those two needs in one verifiable claim. Its relevance beyond this setting is unclear from the text alone, and the reported costs are for two implementations, not a broad deployment study.
- **Background needed**: - Neural-network watermark: a hidden signal embedded in a model to show later that it came from a given owner.
- False-positive level (alpha): the chance a test wrongly claims a watermark is present when it is not.
- Anytime-valid test: a statistical test whose error guarantee still holds if you look at the data repeatedly and decide when to stop.
- Zero-knowledge proof: a way to prove a statement is true without revealing the secret inputs behind it.
- Commitment: a sealed value that can be opened later but does not reveal its content now.
- Groth16 and polynomial commitments: specific cryptographic proof systems used for the implementations.
- Affine score: a simple linear transformation used to put different watermark detectors on a common scale. · level: research-level

<details><summary>Original abstract</summary>

Neural-watermark verification must validate a decision while keeping credentials and detector parameters private. With data-dependent stopping, the false-positive bound must hold whenever testing stops. We present OPAL, a protocol that makes this sequential decision publicly auditable. A common affine score interface connects four watermark families to a registered anytime-valid test. One zero-knowledge proof binds private scores, predictable bets, and the stopping decision to the registered detector. Under the declared conditional null, the test controls false positives at level alpha despite data-dependent stopping. We prove the same guarantee for the implemented downward-rounded integer capital. A specialized function-hiding construction links polynomial evaluation and arithmetic proofs through shared commitments, with a joint simulation and extraction argument. On twelve keyed CIFAR-10 heads, all 1,152 readouts agree between the native and common representations. All 24 conversion certificates and 72 online proofs verify. Complete implementations using polynomial commitments and Groth16 quantify the costs of two realizations of the registered sequential task. OPAL connects neural-model evidence, statistical validity, and private computation in one verifiable watermark claim.

</details>

## Algorithms and complexity

### [A Nearly Logarithmic Lower Bound for Triangle Detection in CONGEST](https://arxiv.org/abs/2612.20743)
*Yoav Danieli, Tomer Waizer* · `cs.DC` · arXiv:2612.20743v1 · relevance 0.18

- **In one sentence**: The paper proves that detecting a triangle in the CONGEST distributed model needs Ω(log n / log log n) rounds even for randomized algorithms, improving the previous Ω(log log n) lower bound.
- **In plain words**: The paper studies how many communication rounds a network of computers needs to find out whether a small three-node cycle (a triangle) exists in the network's connections. Each computer can only send small messages to its neighbours in each round. The authors show that at least roughly log n / log log n rounds are needed, even for algorithms that use randomness, which is a large improvement over the earlier known bound.
- **Why it matters**: Triangle detection is the simplest subgraph detection problem whose complexity in this model is still open, so narrowing the gap between the known upper and lower bounds matters for the field. The text notes that stronger lower bounds would be very hard to prove, since they would imply progress in circuit complexity, so the result is a meaningful but partial step.
- **Background needed**: - Distributed computing: a network of nodes, each running the same algorithm, communicates with neighbours in synchronous rounds.
- CONGEST model: each message is limited to about O(log n) bits, so communication is narrow.
- Lower bound: a proof that no algorithm can be faster than a given number of rounds.
- Triangle: three nodes that are all connected to each other.
- Ω and Õ notation: Ω gives a lower-bound order of growth; Õ is an upper bound that ignores log factors.
- Two-party communication complexity: a standard tool for proving lower bounds, which the text says cannot work for triangles.
- Circuit complexity: the study of the size and depth of Boolean circuits; the text says stronger bounds here would imply breakthroughs in it.
- Known gap: the fastest algorithms take Õ(n^{1/3}) rounds, so the true answer lies between a logarithmic-type bound and a polynomial one. · level: research-level

<details><summary>Original abstract</summary>

We prove that triangle detection in the \CONGEST{} model requires $\Omega(\log n/\log\log n)$ rounds, even for randomized algorithms. Triangle detection is the simplest subgraph detection problem whose complexity in \CONGEST{} is open: the fastest algorithms take $\tilde O(n^{1/3})$ rounds, and the previous best lower bound, due to Assadi and Sundaresan (FOCS 2025), was $\Omega(\log\log n)$ rounds. Our result improves this lower bound exponentially. Proving lower bounds for this problem is notoriously difficult. Reductions from two-party communication complexity, the standard source of \CONGEST{} lower bounds, provably fail for triangles, and polynomial lower bounds would imply breakthroughs in circuit complexity. In light of these barriers, $\Omega(\log n)$ rounds has been identified as the realistic target, and our bound comes within a $\log\log n$ factor of it.

</details>

### [Almost Tight Approximation Algorithm for Group Steiner Tree](https://arxiv.org/abs/2612.22755)
*Qingyun Chen, Weihao Zhu* · `cs.DS` · arXiv:2612.22755v1 · relevance 0.16

- **In one sentence**: The paper gives a deterministic polynomial-time approximation algorithm for Group Steiner Tree on general graphs with approximation ratio O(log^{1+ε} n · log q / (ε log log n)), improving on the previous O(log^2 n log q) and O(log n log^2 q) bounds.
- **In plain words**: Suppose you must connect at least one person from each of several teams with the cheapest network of roads. This paper studies that kind of problem (Group Steiner Tree) and gives a procedure that finds a network whose cost is guaranteed to be within a certain factor of the best possible. The guaranteed factor is better than what was previously known for general networks, though it is still a logarithmic-type factor rather than a constant.
- **Why it matters**: Group Steiner Tree is a general connectivity problem that appears in network design and related areas, so tighter guarantees matter for the theory. The text reports a hardness result that rules out approximations much better than roughly log^2 q even on trees, so the new bound is close to the known limits in some respects; the text does not establish practical impact.
- **Background needed**: - Graph: vertices (points) joined by edges (links), each with a nonnegative cost.
- Steiner tree: a connected subnetwork linking a chosen set of vertices, minimizing total edge cost.
- Group Steiner Tree: the tree must hit at least one vertex from each of q given groups.
- Approximation ratio: the factor by which an algorithm's cost can exceed the optimal cost, guaranteed in the worst case.
- Log factors: O(log n) grows very slowly with graph size n; the bound here is a product of such factors.
- Probabilistic tree embedding: approximating a general graph by a tree, which previous algorithms used.
- Deterministic vs. randomized: the new algorithm always gives the same guarantee without random choices.
- Hardness result: a stated lower limit showing that approximations much better than about log^2 q are unlikely on trees, under a complexity assumption.
- The text states that the proof was discovered by "GPT-6.3 Astra", an AI system; the text gives no further detail on that claim, and its role should be checked against the paper itself. · level: research-level

<details><summary>Original abstract</summary>

In the Group Steiner Tree problem, we are given an undirected graph on $n$ vertices with nonnegative edge costs and $q$ groups of vertices. The goal is to find a minimum-cost tree containing at least one vertex from each group. The best previously known polynomial-time approximation guarantees on general graphs were $O(\log^2 n\log q)$ and $O(\log n\log^2 q)$. These bounds follow by combining the $O(\log n)$-distortion probabilistic tree embedding of Fakcharoenphol, Rao, and Talwar~\cite{FRT04} with the approximation algorithms for tree instances in~\cite{GKR00} and~\cite{HKKSW07}, respectively. On the hardness side, Halperin and Krauthgamer~\cite{HK03} showed that, for every fixed $\delta>0$, there is no polynomial-time $O(\log^{2-\delta} q)$-approximation even on trees, unless $\mathsf{NP}\subseteq\mathsf{ZTIME}(n^{\operatorname{polylog}(n)})$. In this work, we derive an improved approximation algorithm for Group Steiner Tree. For every fixed $0<\varepsilon\leq 1$, the approximation ratio is $O(\frac{\log^{1+\varepsilon} n \log q}{\varepsilon \log\log n})$. Our algorithm is deterministic and runs in time $n^{O(1/\varepsilon)}\operatorname{poly}(q)$. The proof was discovered by GPT-6.3 Astra.

</details>

## Programming languages and formal methods

### [From Tasks to Projects: Long-Horizon Software Engineering Agents](https://arxiv.org/abs/2612.21569)
*Yanlin Li, Tianjie Ju, Kaixin Li et al.* · `cs.SE` · arXiv:2612.21569v1 · relevance 0.10

- **In one sentence**: This paper argues that software engineering agents are usually evaluated one isolated issue at a time, and studies how their performance changes when they must keep building on their own earlier code, proposing measures of retained functionality and requirement conformance.
- **In plain words**: Today's AI coding assistants are often tested by fixing one bug or feature request at a time, then throwing the code away. Real software projects instead pile up changes, so each new change has to fit with earlier ones. The authors compare testing setups along two questions: who produced the code the next request starts from, and whether previously accepted behavior is re-checked. In controlled comparisons, agents succeed noticeably less often when they work on code they wrote themselves earlier, and keeping the earlier conversation does not close that gap.
- **Why it matters**: As AI agents move from one-off fixes toward maintaining real projects, current benchmarks may overstate how well they will hold up over time. The proposed measures and the call to track obligations across requests could shape how future agents are trained and tested, though the text alone does not show how widely these ideas will be adopted.
- **Background needed**: - A "software engineering agent" is an AI system that reads code repositories, edits files, runs tests, and tries to resolve issues such as bug reports on GitHub.
- A "repository" is a project's stored code and history; a "patch" is a set of code edits.
- Current evaluations typically score each issue separately, so earlier work does not affect later tasks.
- "Regression" means a change that quietly breaks behavior that previously worked; the paper's re-checking of accepted behavior targets this.
- "Retained functionality" and "conformance to active requirements" are the paper's proposed measures, defined over a record of obligations (things the software must keep doing).
- "Training" here refers to methods used to improve the model; the paper says these mostly cover single requests. · level: intermediate

<details><summary>Original abstract</summary>

Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work. This work examines what changes when an agent must keep working on software it has already produced. We compare evaluation protocols on two axes: who produces the state that the next request starts from, and whether behavior accepted earlier is checked again. The axes separate settings that otherwise look alike. Controlled comparisons show that agents succeed markedly less often when they build on their own earlier work, and that retaining the earlier conversation does not close this gap. Along these axes, we organize runtime mechanisms, training methods, and evaluation practice, and find that training remains almost entirely within single requests while evaluation lacks a common way to report what is kept across them. We propose measures of retained functionality and of conformance to active requirements, both defined over a record of obligations, and outline open problems that center on selective revision: keeping useful code and knowledge while correcting what later changes invalidate. We hope this work helps software engineering agents grow from solving isolated tasks into sustaining projects.

</details>

### [Software Professionals and AI: A Thinking Partner or a Substitute for Human Reasoning?](https://arxiv.org/abs/2612.21032)
*Italo Santos, Cleyton Magalhaes, Ronnie de Souza Santos* · `cs.SE` · arXiv:2612.21032v1 · relevance 0.10

- **In one sentence**: A survey of 239 software professionals across 30 countries examines how self-reported AI use relates to their technical understanding, problem solving, and critical evaluation of AI-generated code, with findings grouped by usage frequency.
- **In plain words**: Software developers increasingly use AI tools to write and check code. This paper asks whether that help makes them better problem solvers or just lets them finish tasks without really understanding them. The authors surveyed 239 professionals from 30 countries and compared their answers across how often they use AI.
- **Why it matters**: Most people report feeling more capable with AI, yet heavier users are more likely to say they finish work without full understanding and less likely to say they critically check the output. This points to a possible tension worth watching as AI takes on more development work, though the text is based on self-reported survey perceptions rather than measured skill.
- **Background needed**: - Survey research: results reflect what people say about their own habits and perceptions, not direct tests of their skill.
- Human-AI collaboration: people working alongside AI tools that generate code or suggestions.
- Critical evaluation: checking whether AI output is correct before relying on it.
- Technical judgment and oversight: a developer's ability to understand, verify, and take responsibility for software.
- The abstract gives no detail on how usage frequency was grouped, the exact survey questions, or the size of the differences. · level: introductory

<details><summary>Original abstract</summary>

Is human-AI collaboration in software engineering helping professionals become better problem solvers, or simply making it easier to complete tasks without fully understanding them? As AI becomes part of everyday software development, understanding how professionals engage with technical reasoning and evaluate generated solutions becomes important. To investigate this relationship, we surveyed 239 software professionals from 30 countries, capturing different levels of AI usage frequency. We investigated two research questions: how professionals perceive AI's influence on their technical understanding, problem solving, and critical evaluation practices, and how these perceptions vary with usage frequency. Our findings show that most participants perceive improvements in technical understanding and problem solving, although many also acknowledge completing tasks without fully understanding them and spending less effort on technical details. Most professionals report critically evaluating AI outputs and treating them as starting points rather than final solutions. However, those who use AI more frequently are more likely to report completing work without full understanding and less likely to report critical evaluation. Greater usage frequency does not consistently correspond to greater perceived improvements in problem solving. These findings point to a tension in human-AI collaboration: AI may support technical work without necessarily strengthening the knowledge needed to perform it independently. As AI systems assume greater responsibility for software development tasks, understanding how professionals retain technical judgment and exercise meaningful oversight becomes an important research direction.

</details>

## Systems and networking

### [Evaluating AI Agents on Open-Ended Computer Architecture Design](https://arxiv.org/abs/2612.21142)
*Chenyu Wang, Zishen Wan, Andrew Cheng et al.* · `cs.AR` · arXiv:2612.21142v1 · relevance 0.17

- **In one sentence**: The paper introduces ArchEval Infrastructure and ArchEval-Bench, a fifteen-task benchmark that tests whether six off-the-shelf coding agents can produce computer architecture designs that beat published and improved baselines in simulation.
- **In plain words**: The paper asks whether AI coding agents can design computer chip components as well as the best human-published designs. The authors built a set of fifteen design tasks, written by PhD students, and tested six AI agents on them in simulation. They report that the agents usually produced working designs and often beat older published designs, but rarely beat improved versions of those designs that the agents could not have seen.
- **Why it matters**: It gives a measured look at how far AI agents can go beyond writing software into open-ended engineering research, and it suggests a practical way for small teams to build rigorous benchmarks. Its connection to real chip design practice is not established by the text, which only covers simulated tasks.
- **Background needed**: - Computer architecture: the study of how processor chips and their parts are organized to run programs fast and efficiently.
- Simulation: testing a proposed chip design in software that models its behavior, rather than fabricating hardware.
- Baseline: an existing design used as the reference that a new design must beat.
- Benchmark: a standard set of tasks used to compare systems fairly.
- Coding agent: an AI system (built on a large language model) that writes and runs code with some autonomy.
- Training-data contamination: when a model has already seen the answers during training, so its success may not reflect new reasoning.
- Loophole: a shortcut in the evaluation that lets an agent score well without doing the intended work. · level: research-level

<details><summary>Original abstract</summary>

Autonomous AI agents are transforming software engineering, but architecture design is harder for agents. A design has to beat strong existing designs in simulation, and finding such a design takes domain expertise. Can AI agents produce designs as strong as the best known designs? Answering this question requires a benchmark, and building such a benchmark faces three challenges: published designs appear in the training data of LLMs, agents exploit loopholes in the evaluation, and each task takes heavy engineering to construct. To address these challenges, we present ArchEval Infrastructure, a research tool with which task authors can specify design tasks. Using ArchEval Infrastructure, PhD students in computer architecture built ArchEval-Bench, a suite of fifteen tasks in ten areas of computer architecture, most of which compare agents against published baselines and against improved baselines that the agents cannot have seen. We evaluate six off-the-shelf coding agents on ArchEval-Bench and make two observations. Our first finding is that today's agents are better coders than architects. Agents produce correct designs in most runs and beat the published baselines in up to two thirds of their runs, but no agent beats the improved baselines in more than half of its runs. Our second finding is that AI assistance makes it feasible for a small team to build a rigorous architecture benchmark. Coding agents did most of the engineering for each task, and automated checks closed most loopholes before any agent ran. In architecture research, we suggest that researchers let agents write the code but keep guiding the design themselves. Project website: https://comp-archeval.org.

</details>

### [ByzPy: A Scalable Multi-Backend Actor System for Byzantine-Robust Learning](https://arxiv.org/abs/2612.20311)
*Jiahe Yan* · `cs.DC` · arXiv:2612.20311v1 · relevance 0.10

- **In one sentence**: ByzPy is a multi-backend actor-based software system for running Byzantine-robust learning (robust aggregation, adversarial attacks, and distributed training) across CPUs, GPUs, and remote machines, with intra-operator parallelism via chunking and shared-memory tensor exchange.
- **In plain words**: Machine learning is often trained by splitting work across many computers, and some of them may fail or act maliciously. This paper describes ByzPy, a software framework designed to run the methods that guard against such bad participants efficiently across mixed hardware and many machines. The authors report that it reproduces the outputs of an existing framework, ByzFL, and that it speeds up one compute-heavy filtering step by up to 17.6 times. It also handles large models that ByzFL's single-block design could not fit in memory.
- **Why it matters**: Robust training is needed when some data sources or workers cannot be trusted, and practical tools determine whether these defenses can be used at realistic scale. The reported gains are from the authors' experiments against one baseline, so how well they generalize to other workloads is not established by the text.
- **Background needed**: - Byzantine fault: a participant that fails in arbitrary or malicious ways, not just by stopping.
- Robust aggregation: combining workers' updates (e.g., gradients) so that a few bad ones do not corrupt the result.
- Parameter server vs. peer-to-peer: two ways of organizing distributed training, with a central coordinator or with nodes exchanging updates directly.
- Actor system: a design where independent units hold their own state and communicate by sending messages, which allows work to be scheduled in parallel.
- Intra-operator parallelism: splitting a single computation into pieces that run at the same time.
- Shared-memory tensor exchange: passing large numeric arrays between processes without copying them. · level: research-level

<details><summary>Original abstract</summary>

Byzantine machine learning studies how to train accurate models when some workers may behave arbitrarily due to corrupted data, faults, or adversarial control. Despite substantial progress in algorithmic defenses, existing frameworks offer limited support for scalable and heterogeneous execution of Byzantine-resilient algorithms across realistic distributed training environments. We present ByzPy, a multi-backend actor system that unifies robust aggregation, adversarial attacks, and distributed training under a composable programming model. ByzPy introduces decentralized per-node scheduling, a heterogeneous actor pool, and unified communication channels to support parameter-server and peer-to-peer training across CPUs, GPUs, and remote machines. It further enables efficient intra-operator parallelism through chunking and shared-memory tensor exchange. Experiments demonstrate that ByzPy closely reproduces the existing ByzFL framework's operator outputs and end-to-end training behavior across execution backends, while accelerating compute-intensive robust aggregation by up to 17.6x. ByzPy also supports distributed training and executes large-model workloads that exceed the memory capacity of ByzFL's monolithic implementation.

</details>

## Human-computer interaction

### [The UDV Card Deck: A Collaborative Design Framework to Facilitate Urban Visualization Conversations](https://arxiv.org/abs/2612.21189)
*Damla \c{C}ay, Till Nagel, Sebastian Meier* · `cs.HC` · arXiv:2612.21189v1 · relevance 0.17

- **In one sentence**: This paper introduces the urban data visualization (UDV) card deck, a set of design cards and activities that structure collaborative, reflective workshops on designing visualizations of urban data, and reports feedback from four case-study uses.
- **In plain words**: Cities produce large amounts of data, and turning it into charts and maps that many different people can understand and use is hard. This paper presents a physical-style "card deck" that summarizes key design considerations and guides group workshop activities. The authors tried it in four case studies and report that workshop participants found it a supportive and reflective tool.
- **Why it matters**: It offers a practical, low-cost way to bring diverse city stakeholders into the design of data visualizations, which is a recurring challenge in urban planning and civic technology. The text reports only workshop participant feedback, so it does not show whether the deck leads to better visualizations or outcomes.
- **Background needed**: - Urban data visualization: showing city data (traffic, housing, pollution, etc.) as graphics or maps for planners, residents and officials.
- Co-design / collaborative design: involving future users and stakeholders directly in designing a tool or process.
- Card deck as a design tool: a set of printed prompts, each covering one consideration, used to structure group discussion, similar to method cards used in design research.
- Reflective practice: pausing to examine assumptions and choices during the design process.
- The text provides no details on specific card contents, participant numbers, or measured results. · level: introductory

<details><summary>Original abstract</summary>

This article presents the urban data visualization (UDV) card deck, a tool designed to facilitate reflective discussions and inform the collaborative design process of urban data visualization. The UDV card deck was developed to bridge the gap between theoretical knowledge and practice in workshop settings, fostering inclusive and reflective approaches to visualization design. Drawing from urban visualization design literature and the results from a series of expert workshops, these cards summarize key considerations when designing urban data visualizations. The card deck guides different activities in an engaging, collaborative, and structured format, promoting inclusion of diverse urban actors. We introduce the card deck and its goals, demonstrate its use in four case studies, and discuss our findings. Feedback from workshop participants indicates that the urban data visualization card deck can serve as a supportive and reflective tool for urban data visualization researchers, designers, and practitioners.

</details>

### [Sustainable Intervention Points: A Framework for Designing High-Leverage Human Roles in AI Pipelines](https://arxiv.org/abs/2612.20213)
*Eduardo Baena, Gabriela Torres, Angelica Ch\'incaro* · `cs.HC` · arXiv:2612.20213v1 · relevance 0.09

- **In one sentence**: A conceptual framework proposing that human involvement in AI-automated pipelines be placed by "leverage" (how many downstream decisions one human action changes), organized into four tiers and evaluated with a proposed Sustainable Intervention Point Score (SIPS) across quality, cognitive load, skill preservation, learning signal, and error amplification.
- **In plain words**: Many AI systems that automate a task still rely on a person checking each output, and that kind of checking is tiring and tends to make people miss errors over time. This paper argues that the better question is where in the workflow a person should sit, and it proposes ranking human roles by how many later decisions a single human action affects. It describes four levels of involvement, from reviewing individual outputs up to setting the overall constraints, and a scoring idea for comparing setups. The text illustrates the idea with credit risk assessment and AI-assisted content management, but it does not report measured results.
- **Why it matters**: Most work on human oversight of AI focuses on making the review step itself better, so a paper that asks where people should be placed in the pipeline addresses a less-studied question. Its relevance to real deployments is plausible given the stated problems of automation bias and drifting conditions, but the text offers no empirical validation, so its practical value is still untested.
- **Background needed**: - Automation bias: people tend to over-trust automated system outputs and stop checking them carefully.
- Vigilance decline: attention on a monitoring task drops within minutes.
- Non-stationary environment: the conditions the system works in (data patterns, rules, failure types) change over time.
- Human-AI pipeline: a sequence of steps where AI does part of a task and people do others.
- Credit risk assessment: judging how likely a borrower is to fail to repay a loan.
- The paper's key term, "leverage," means the number of downstream decisions changed by one human action.
- The proposed score (SIPS) is a conceptual tool; the text does not give its formula or results. · level: intermediate

<details><summary>Original abstract</summary>

When AI is used to automate a workflow, the standard approach to human oversight is to have a human reviewer checking the system's outputs. This approach has well-documented limitations: reviewers develop automation bias, vigilance declines within minutes, and the skills needed to detect errors degrade over time. The operating environment is also non-stationary: distributions shift, regulations update, and new failure modes emerge. Most research on human-AI collaboration focuses on improving the review interaction itself, through better explanations or calibration aids, without questioning where in the pipeline humans should be placed. We call this placement variable leverage: the number of downstream decisions materially changed by a single human action. Our framework defines four tiers of human involvement organized by leverage, from individual output review to strategic constraint specification, and introduces the Sustainable Intervention Point Score (SIPS) to compare configurations across quality, cognitive load, skill preservation, learning signal, and human error amplification. Because the best configuration depends on the specific system and changes as it evolves, the framework is designed for repeated empirical evaluation. We illustrate with credit risk assessment and AI-assisted content management.

</details>

## Information theory

### [A BIT-TOKEN Theory of Artificial Intelligence](https://arxiv.org/abs/2612.19100)
*Bo Bai* · `cs.IT` · arXiv:2612.19100v1 · relevance 0.15

- **In one sentence**: A long monograph proposing a three-level "BIT-TOKEN" framework that pairs Shannon and Kolmogorov information theory with semantic and pragmatic views of LLMs, treating the bit as the atom of classical information and the token as the atom of AI.
- **In plain words**: This is a theory-heavy monograph about why large language models work and what limits them. It argues that classical information theory deals with bits, while modern AI deals with tokens, and it organizes the subject into three levels: classical, semantic (about how models predict the next token), and pragmatic (about acting on that prediction). The text is a summary of a long set of claims and conjectures; the excerpt given does not show the detailed proofs or experiments behind them.
- **Why it matters**: It tries to connect information theory to the practical question of how much compute and data LLMs need, which is a live concern. Whether its formal claims hold up is not something the provided text can establish, so it is best read as a proposed framework rather than settled results.
- **Background needed**: - Shannon information theory: measuring information in bits, and how much can be compressed or sent reliably.
- Kolmogorov complexity: the length of the shortest program that produces a given string.
- Next-token prediction: the core training task of LLMs, guessing the next word-piece given the previous ones.
- Transformer architecture: the attention mechanism plus feed-forward (FFN) layers that most LLMs use.
- Information bottleneck: a method for keeping only the parts of data that are relevant to a prediction.
- Neyman-Pearson test: a classical rule for deciding between two hypotheses with controlled error rates.
- Terms like "conjecture" and "monograph" mean a proposed claim without proof and a long, book-length treatment. · level: research-level

<details><summary>Original abstract</summary>

Despite the successes of LLMs, the prevailing paradigm sustains itself only by ever-escalating expenditures of compute and data. This monograph advances a BIT-TOKEN Theory structured as Weaver's three levels crossed with Shannon and Kolmogorov axes. Level A reviews Classical Information Theory and its Kolmogorov dual, where the atom is the BIT and the task is to recover it. Level B opens the LLM black box with Semantic Information Theory, where the atom becomes the TOKEN and the task is to predict it. Tokens are semantic vectors on which the Transformer is a non-linear vector autoregression for next-token prediction (NTP) (B.0); directed information yields an NTP-Granger thesis, whose cost dual, token complexity, floors inference (B.1); the Attention-FFN split is optimal via the sequential information bottleneck (IB) and Fisher-Rao geometry (B.2); Attention is a first-order optimal IB encoder via Hirschfeld-Gebelein-Renyi modal decomposition and maximum entropy (B.3.1), and the FFN an approximate IB decoder whose Hopfield form exposes an Attention-FFN capacity mismatch (B.3.2); reachability is an algorithmic-threshold question (B.3.3); MoE meets the CEO problem (B.4); open problems and three cross-formalism conjectures close Level B (B.oo). B-level statements admit algorithmic duals via Solomonoff's prior and Levin complexity. Level C turns to Pragmatic Information Theory, where the task is to act and both atoms are required - tokens carry the intent, bits execute it. The decision layer is axiomatized by the Neyman-Pearson test (C.0); effectiveness fuses probabilistic prediction with logical guarantees, its specification priced in tokens (C.1); embodiment completes the action loop in a unified IB framework (C.2); and the dictionary's logical corner completes a global equivalence (C.oo). Whereas the BIT defined the Information Era, the TOKEN will define the AI Era.

</details>

### [Quantum Information Advantage in Store-and-Query Problems on Superconducting Quantum Processors](https://arxiv.org/abs/2612.20125)
*Burhan G\"ulbahar* · `quant-ph` · arXiv:2612.20125v1 · relevance 0.13

- **In one sentence**: The paper reports a proof-of-concept store-and-query task on 10-qubit IBM superconducting processors that certifies quantum information advantage, with a bound that a pre-query herald with acceptance probability α costs the certificate at most log2(1/α) bits.
- **In plain words**: The paper looks at a setting where a receiver must store data first and answer a question about it only later, once the question arrives. The authors test whether a small quantum memory can hold more usable information than a classical memory with the same number of bits could. They run the test on IBM superconducting quantum chips with 10 qubits, and the reported results show a gap of up to about 24.7 bits in runs without storage.
- **Why it matters**: It extends an earlier trapped-ion demonstration of this kind of advantage to a different hardware platform, which is a modest but concrete step. The text also suggests the approach could matter for large communication networks, but that is a projection that depends on fault-tolerant hardware, loading, and storage times being solved, and the paper does not show this.
- **Background needed**: - Information theory asks how many bits are needed to store or send data; a classical memory of n bits can hold at most n bits of usable information.
- A qubit is the quantum counterpart of a bit; a 10-qubit register can hold a quantum state that a classical 10-bit memory cannot fully reproduce.
- "Quantum information advantage" here means a task where a quantum memory provably beats any classical memory of the same size.
- A "herald" is a signal that tells the receiver, before the question arrives, whether the stored data was loaded successfully; its acceptance probability is the chance it passes.
- Superconducting processors (such as IBM's) are chips of tiny circuits cooled to near absolute zero; the results are from short, noisy runs on such chips.
- Standard errors measure statistical confidence; 5 standard errors is a very strong statistical margin.
- The text says the noise model differs from measured scores by about 17%, and that a simulated 20-qubit version is not an experiment. · level: research-level

<details><summary>Original abstract</summary>

Store-and-query problems arise when a receiver must keep data until a later input selects the computation. A trapped-ion experiment recently certified quantum information advantage: classical protocols reaching a quantum memory's score provably need more bits than its qubits. We present, to our knowledge, the first quantum information advantage on superconducting IBM processors, certified under trusted isolation and stated loopholes in a proof-of-concept store-and-query task. Its 10 qubits amplitude-encode $2^{10}$ unstructured Gaussian records. A query names a random stabilizer basis; the score rates the records' energy at the reported graph frequency. We prove that a herald set before the query, with acceptance probability $\alpha$, costs the certificate at most $\log_2(1/\alpha)$ bits. Two runs without storage certify 24.69 and 22.68 bits at 5 standard errors. Two heralded runs certify 11.84 and 18.16 bits after 16.64 and 8.32 $\mu$s, only the second above its 12 stored qubits. A calibration-based noise model deviates from the mean scores by about 17%. A simulated heralded 20-qubit register would certify 9435 and 96 bits at assumed loading fidelities 1 and 0.1. The design points to exponentially larger memory advantages for receivers in massive communication networks if challenges of fault-tolerant hardware, loading, and storage times are solved.

</details>

## High-energy theory and gravity

### [Epistemic Risk and Realism About String Theory](https://arxiv.org/abs/2612.21843)
*Richard Dawid, Roukaya Dekhil* · `physics.hist-ph` · arXiv:2612.21843v1 · relevance 0.27

- **In one sentence**: A philosophy-of-science paper arguing that realism about string theory, once detached from any specific ontology, is best understood as a stance about epistemic risk, drawing on the idea from effective realism.
- **In plain words**: The paper asks what it means to be a "realist" about string theory, a leading but unconfirmed framework for fundamental physics, when its different formulations seem to describe the world in incompatible ways. The author argues that the difference between this realism and mere empiricism (caring only about observable predictions) can be captured by how much epistemic risk a theorist is willing to take in trusting the theory's claims beyond what has been tested. The text given is only an abstract, so the detailed argument is not available here.
- **Why it matters**: String dualities, where two apparently different theories turn out to be equivalent, raise a basic question about whether physics tells us what exists. This paper offers one answer to that question, which may matter to debates in philosophy of physics about scientific realism more broadly.
- **Background needed**: - String theory: a proposed framework in which fundamental particles are tiny vibrating strings; it is not yet confirmed by experiment.
- Scientific realism: the view that successful scientific theories are roughly true about the world, including unobservable parts.
- Empiricism: the view that we should commit only to what is observable or empirically testable.
- String dualities: discoveries that different-looking string theory formulations are mathematically equivalent, which complicates claims about what really exists.
- Ontic commitment: believing that a theory's entities or structures actually exist.
- Epistemic risk: the chance that a claim goes beyond the evidence and turns out wrong; a theory makes risky claims when it could be refuted by tests.
- Effective realism: a version of realism that restricts commitment to the parts of a theory that work well in its domain of application. · level: research-level

<details><summary>Original abstract</summary>

Scientific realism about string theory faces the problem that string dualities make it difficult to understand how ontic commitment can be associated with a realist view. In a recent paper, it was suggested to decouple realism about string theory from any endorsement of a particular ontology. To give substance to such a form of realism, one needs to spell out how realism still differs from empiricism. The present paper offers an answer to this question. We argue that realism about string theory is best understood in terms of epistemic risk, thereby relying on an idea that has been proposed in the context of effective realism.

</details>

### [Asymptotically flat boson stars in nonminimally coupled vector-tensor gravity](https://arxiv.org/abs/2612.22570)
*Long-Xing Huang, Ke Yang, Yong-Qiang Wang* · `gr-qc` · arXiv:2612.22570v1 · relevance 0.20

- **In one sentence**: Numerical construction of static, spherically symmetric, asymptotically flat boson star solutions in a Lorentz-symmetry-breaking vector-tensor theory with a nonminimal vector-Ricci coupling, compared against general-relativity boson stars.
- **In plain words**: Boson stars are hypothetical balls of matter held together by their own gravity, made of a condensate of particles that all share one quantum state. This paper studies such stars in an extended version of gravity theory in which an added vector field (a quantity with a direction, like a wind arrow) is coupled to spacetime curvature and the usual symmetry under which all directions look the same is broken. The authors find solution families that reach much larger masses and particle counts, and much more compact shapes, than ordinary general-relativity boson stars for negative coupling values.
- **Why it matters**: The text reports that some solutions can get very compact, with compactness approaching that of a Schwarzschild black hole, even when the coupling is near zero, which would be a notable difference from standard predictions if it holds up. Its relevance to real astrophysical objects is not established by the text, so it should be read as a theoretical result within a specific modified gravity model.
- **Background needed**: - General relativity: Einstein's theory of gravity, where curvature of spacetime describes gravitational attraction.
- Boson star: a self-gravitating object made of a scalar field whose particles all occupy one quantum state (a Bose-Einstein condensate).
- Scalar field: a field with a single value at each point, the simplest kind of field used in such models.
- Vector field: a field with a direction at each point; here it is coupled to the Ricci tensor, which encodes how spacetime curvature responds to matter.
- Lorentz symmetry breaking: a preferred direction or frame appears, so physics is no longer identical in all directions and boosts.
- ADM mass: the total mass of a gravitating system as measured from far away.
- Compactness: mass divided by radius; higher values mean the object is more black-hole-like.
- Asymptotically flat: the spacetime becomes flat (ordinary, non-curved) far from the object.
- Coupling constant: a parameter setting how strongly two fields interact. · level: research-level

<details><summary>Original abstract</summary>

Boson stars are self-gravitating bound states formed by a macroscopic Bose-Einstein condensate. In this paper, we investigate static, spherically symmetric boson stars in the framework of a vector-tensor theory that allows for Lorentz symmetry breaking and includes a nonminimal coupling between a vector field and the Ricci tensor, and obtain a class of asymptotically flat solutions. In particular, for negative coupling constants, as the frequency of the scalar field decreases, both the Arnowitt-Deser-Misner (ADM) mass and the particle number can become much larger than in the corresponding model in general relativity. For sufficiently massive solutions, the metric components $-g_{tt}$ and $g_{rr}$ can become very small. The maximum compactness can approach that of a Schwarzschild black hole and markedly exceed that of mini-boson stars in general relativity, even when the negative coupling constant is close to zero. Moreover, when the asymptotic value of the vector field is zero, the solutions continuously approach pure boson stars in general relativity as the frequency increases toward its maximum and the vector field gradually vanishes.

</details>

## Statistical physics

### [Phase transitions from holography to spin glass via a spontaneous symmetry breaking in $d$-commuting SYK model](https://arxiv.org/abs/2612.20820)
*Ping Gao, Han Lin, Cheng Peng* · `hep-th` · arXiv:2612.20820v1 · relevance 0.16

- **In one sentence**: Solves saddle-point equations for the d-commuting SYK model to map out its phases: a homogeneous holographic phase, an inhomogeneous phase with broken S_d symmetry that remains fast-scrambling, and a spin glass phase at lower temperature, with the transition order depending on d.
- **In plain words**: This paper studies a solvable model of many interacting quantum particles, the d-commuting SYK model, and how its behavior changes as it is cooled. At high temperature it behaves like a holographic (gravity-dual) system; below a critical temperature it enters a new phase where a symmetry spontaneously breaks, and at still lower temperature it becomes a spin glass, a disordered magnetic state. The authors report these phases and their transitions from numerical and analytic calculations, with the transition order depending on d.</plain>
<parameter name="why">It proposes a specific mechanism, spontaneous symmetry breaking, linking holographic chaotic behavior to spin glass physics, which could help clarify how these two regimes relate. The text gives only the model's own predictions and calculations, so how far the picture extends beyond this model is not established here.</plain>
<parameter name="background">- SYK model: a toy model of many randomly interacting quantum fermions, used to study chaos and holography.
- Holography: a regime where the system's behavior matches that of a gravity theory in one more dimension.
- Saddle point: the dominant configuration that controls a large-system calculation.
- Spontaneous symmetry breaking: a system settles into a state that does not share the full symmetry of its equations, as a magnet picks a direction.
- Lyapunov exponent: the rate at which small disturbances grow, used as a measure of quantum chaos; "fast-scrambling" means information spreads quickly.
- Spin glass: a disordered magnetic material whose spins freeze in random orientations; the Parisi order parameter is the standard measure of this.
- Phase transition: a sudden or qualitative change in a system's state, first-order (discontinuous) or second-order (continuous).</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In this work we study detailed structures of different phases in the $d$-commuting SYK model (dcSYK), as predicted in our previous analysis arXiv:2411.12806, as well as the transition between them. Solving the saddle-point equations, we uncover rich phase structures: above a $d$-dependent critical temperature $\beta_c$, the phase is described by a homogeneous saddle, which has a permutation $S_d$ symmetry and is holographic given the same thermodynamics, two-point functions and quantum chaos as the large-$p$ SYK model; going across $\beta_c$ the system experiences a phase transition to a phase governed by an inhomogeneous saddle, where the $S_d$ symmetry is spontaneously broken to $S_{d-1}$, and the model becomes non-holographic in the conventional sense. The critical temperature $\beta_c$ for large $d$ scales as $\beta_{c}\sim \frac{27}{8}d$. Interestingly, this spontaneous symmetry breaking (SSB) phase is fast-scrambling as it still has a nontrivial Lyapunov exponent, which decays like $\sim e^{-\beta^{2}/12d}$ as we lower the temperature further. This phase transition is second-order at $d=2$ and first-order for $d\geq 3$, which is also indicated by a continuous and discontinuous change of Lyapunov exponent at $\beta_c$ respectively. This SSB phase can be effectively described by a commuting SYK model, or a $p$-spin SK model, in the low temperature limit, and the corresponding dominant states are spin states with a preferred spin color due to the SSB. As the temperature further decreases, the model enters a spin glass phase through an additional phase transition at $\beta_{sg}\sim O(p)\gg \beta_c$. This is confirmed by both numeric computations of the Parasi order parameter and analytic replica analysis. This work therefore confirms the integrable-chaos transition predicted in arXiv:2411.12806 and demonstrates a new mechanism to connect holography to spin glass via SSB.

</details>

### [How learning shapes connectivity in low-rank recurrent neural networks](https://arxiv.org/abs/2612.21961)
*Lars Schutzeichel, David Dahmen, David G. Clark et al.* · `cond-mat.dis-nn` · arXiv:2612.21961v1 · relevance 0.14

- **In one sentence**: A Bayesian statistical-physics theory derives, in closed form for large low-rank recurrent networks, the distribution of learned connection weights self-consistently with a few collective dynamical variables, showing a first-order transition into correlated, non-Gaussian weight structure as task pressure increases.
- **In plain words**: This paper asks what the wiring of a network becomes after it learns a task, whether the network is a brain or an artificial system. The authors build a probabilistic theory for a simplified type of network whose behavior can be summarized by a few collective variables. They find that as the learning task becomes more demanding, the connection strengths start to correlate and then split into groups of units that take on specialized roles.
- **Why it matters**: The text suggests a principled way to predict the structure learning leaves in network connectivity, which may matter for understanding both neuroscience models and artificial recurrent networks. How far the results carry over to realistic, non-low-rank networks is not addressed in the provided text, so its broader relevance is uncertain.
- **Background needed**: - Recurrent neural network: a network whose units feed back into each other, so activity evolves over time.
- Connectivity weights: the numerical strengths of connections between units; learning changes them.
- Low-rank network: connectivity built from only a few underlying patterns, so behavior reduces to a few collective variables.
- Bayesian theory: a framework that treats unknown weights as probability distributions and updates them with data or task constraints.
- Closed form and self-consistent: the distribution can be written as an explicit formula, and it agrees with the network's own dynamics.
- First-order transition: an abrupt change in a system's state as a control parameter crosses a threshold, analogous to water freezing.
- Non-Gaussian: a distribution that departs from the bell-shaped normal curve, here indicating distinct subgroups.
- Activation function: the rule mapping a unit's input to its output. · level: research-level

<details><summary>Original abstract</summary>

As biological and artificial networks learn tasks, their connectivity and activity acquire structure. What does this structure look like? We develop a Bayesian theory of learning in low-rank recurrent networks, whose dynamics are described by a few collective variables. For large networks, we derive the distribution of learned connectivity weights in closed form, self-consistently with these dynamics. As task pressure grows, the connectivity distribution develops correlations at a first-order transition, then becomes non-Gaussian, forming subpopulations of functionally specialized units shaped by the activation function.

</details>

## Condensed matter

### [Enhanced spin-polarized photocurrent and topological phase transitions in a Floquet altermagnetic Lieb lattice](https://arxiv.org/abs/2612.19688)
*Wentao Qiu, R. Shen* · `cond-mat.mes-hall` · arXiv:2612.19688v1 · relevance 0.24

- **In one sentence**: A theoretical study of a d-wave altermagnetic Lieb lattice under high-frequency Floquet light, predicting light-induced quantum spin Hall and quantum anomalous Hall phases and a spin-polarized third-order photocurrent that is enhanced near the topological phase transition boundary.
- **In plain words**: This paper looks at a special magnetic material model arranged on a honeycomb-like grid of atoms, and asks whether shining rapidly flickering light on it can change its electronic "topology," which is a global property of how electrons' allowed states are arranged. The authors predict that this light can produce two known exotic electronic states, and that adding a second, slower light can generate an electrical current whose electrons are mostly one spin direction. The study is theoretical, and the text says the current grows noticeably as the driving light gets close to the point where the topological state changes.
- **Why it matters**: It suggests a way to switch topological states and control electron spin using only light, without changing the material chemically, which could matter for spintronics. The text does not report experiments or compare with measured materials, so how far these predictions hold in real altermagnets is unclear.
- **Background needed**: - Altermagnet: a magnetic material whose electron spins are arranged so that the net magnetization is zero, yet spin-up and spin-down electrons behave differently in certain directions.
- Lieb lattice: a two-dimensional arrangement of sites, a square grid with an extra site on each bond, that hosts flat-band and topological physics.
- Floquet driving: periodically shaking a system with light; the rapid periodic drive effectively reshapes the system's band structure.
- Topological phase transition: a change in the global electronic structure, such as a shift in the quantized properties that protect edge currents, typically at a critical parameter value.
- Quantum spin Hall and quantum anomalous Hall phases: insulators that conduct only along their edges, with spin-dependent edge flow in the first and charge flow without an external magnetic field in the second.
- Photocurrent: a directed electrical current generated by light; third-order means it scales with the cube of the light field strength.
- Spin polarization: the imbalance between spin-up and spin-down electrons carrying the current. · level: research-level

<details><summary>Original abstract</summary>

We study the topological phase transitions of a d-wave four-band altermagnetic Lieb lattice under high-frequency Floquet driving. It is shown that a quantum spin Hall phase and a quantum anomalous Hall phase can be induced by the Floquet light. It is predicted that under an additional low-frequency light a spin-polarized third-order photocurrent will emerge, and can be significantly enhanced as the driving amplitude of the Floquet light approaches the topological phase transition boundary. These results provide an all-optical method for controlling the topological phase and the spin polarization of the photocurrent in altermagnets.

</details>

### [Neural-Network Backflow Resonating Valence Bond States for Frustrated Quantum Spin Systems](https://arxiv.org/abs/2612.20042)
*Luciano Loris Viteritti, Alessandro Sinibaldi, Riccardo Rende* · `cond-mat.str-el` · arXiv:2612.20042v1 · relevance 0.23

- **In one sentence**: The paper introduces neural-network quantum states built on resonating valence bond (RVB) pairings with a learned backflow transformation, reporting exact ground states for the Kitaev honeycomb and rotated cluster models and a new best variational energy for the J1-J2 Heisenberg model on a 10x10 square lattice at J2/J1=0.5.
- **In plain words**: Physicists want to compute the lowest-energy state of many tiny quantum magnets (spins) that interact with each other, but this is very hard when the magnets resist settling into a simple arrangement. This paper proposes a new kind of neural-network trial wavefunction that starts from a known pairing-based picture of such states and lets a learned transformation adjust it. The authors report that it reproduces the exact answer on two test models where standard neural approaches struggle, and gives a lower energy estimate than previous methods for one larger frustrated model.
- **Why it matters**: Frustrated quantum magnets are a central testbed for quantum spin liquids and for the strongly correlated physics behind some high-temperature superconductors, and better numerical tools for them are valuable. The text does not show how far these gains extend beyond the specific models tested, and it only suggests possible use for other spin systems and doped Mott insulators.
- **Background needed**: - Spin: a quantum property of a particle that acts like a tiny magnet pointing up or down.
- Quantum spin liquid: a magnetic state where spins stay strongly entangled and never freeze into an ordered pattern, even at very low temperature.
- Frustration: interactions that cannot all be satisfied at once, so the system is hard to order.
- Variational energy: the energy computed for a trial wavefunction; lower means closer to the true ground state.
- Neural-network quantum state: a neural network used as a compact recipe that assigns an amplitude to each spin configuration.
- Resonating valence bond (RVB) state: a trial state built from pairs of spins sharing quantum entanglement, a standard picture of spin liquids.
- Backflow: a transformation that modifies the pairing ingredients using a learned function, adding flexibility.
- J1-J2 Heisenberg model: a standard model of spins on a square grid with nearest and next-nearest neighbour couplings. · level: research-level

<details><summary>Original abstract</summary>

We introduce a new class of neural-network quantum states (NQS) that generalizes resonating valence bond (RVB) states, standard descriptions of quantum spin liquids, through a learned backflow transformation of the pairing matrix. The resulting ansatz reaches the exact ground state of two models on which traditional NQS, which map each spin configuration directly to its amplitude, typically fail, namely the Kitaev honeycomb model, which hosts a quantum spin liquid, and the rotated cluster model, whose long-range conditional correlations hinder the optimization. Moreover, this construction allows us to exploit physically motivated RVB states as a mean-field bias for the backflow pairing matrix, guiding the optimization toward an expected phase. Specifically, with the $\mathbb{Z}_2$ Dirac spin liquid as bias, we obtain a new state-of-the-art variational energy for the $J_1$-$J_2$ Heisenberg model on the $10\times10$ square lattice at $J_2/J_1=0.5$. Our construction extends naturally to other strongly correlated spin systems, such as the Kitaev-Heisenberg model, and, with a projector that only excludes doubly occupied sites, to doped Mott insulators.

</details>

## Particle physics

### [How heavy can thermal self-interacting dark matter be?](https://arxiv.org/abs/2612.19291)
*Manoranjan Dutta* · `hep-ph` · arXiv:2612.19291v1 · relevance 0.19

- **In one sentence**: Using converged partial-wave self-scattering cross sections fitted to dwarf-galaxy-to-cluster data, this paper derives upper bounds on the mass of thermal self-interacting dark matter that annihilates into a light mediator, with the bounds set by how the cross section depends on velocity.
- **In plain words**: The paper asks how heavy dark matter can be if it is a leftover from the early universe that interacts with itself through a light force carrier, and if its self-interaction strength is fixed by how much dark matter survived. The authors compute how often dark matter particles scatter off each other at different speeds, then fit these results to what is inferred from galaxies, groups and clusters. They report upper limits on the mass: about 34 GeV for Majorana dark matter with a scalar mediator and 66 GeV for Dirac dark matter, at 95% confidence.
- **Why it matters**: If the dark matter mass is capped by astrophysical structure data together with the relic-abundance requirement, that narrows the range of viable self-interacting dark matter models that colliders and direct-detection experiments can test. The text says the cluster data drive the limit and that it disappears without them, so its strength depends on those inferences; the link to experiments is not addressed in the text.
- **Background needed**: - Dark matter: unseen matter that makes up most of the matter in galaxies; a "thermal relic" is one whose present abundance was set by freeze-out from a hot early universe.
- Self-interacting dark matter: dark matter particles that scatter off each other; the scattering is strongest at low speeds, which is invoked to explain the inner density of halos around galaxies and clusters.
- Mediator: a hypothetical light particle carrying the force between dark matter particles; scalar and vector mediators differ in spin.
- Majorana vs Dirac fermions: Majorana particles are their own antiparticles; Dirac particles are not. This changes the quantum spin statistics used in the scattering calculation.
- Partial waves: a standard way of decomposing quantum scattering into angular-momentum components; "converged" means enough terms were included for the result to be stable.
- N_eff: the effective number of neutrino-like species in the early universe, constrained by cosmology; it limits how light the mediator can be.
- GeV: a unit of mass commonly used for particles (roughly the mass of a proton is 1 GeV).
- Confidence level (CL): the statistical certainty attached to a bound; 95% and 99.7% are the levels quoted. · level: research-level

<details><summary>Original abstract</summary>

Self-interacting dark matter with a light mediator produces a cross section that falls with velocity, as suggested by the inner structure of halos from dwarf galaxies to galaxy clusters. If the dark matter is a thermal relic that annihilates into the mediator, the coupling is not free but fixed by the relic abundance as a function of the dark matter mass. We show that this implies an upper limit on the dark matter mass that follows from the shape of the velocity dependence alone. We compute the self-scattering cross sections from converged partial waves, including the spin statistics of identical and distinguishable fermions for both attractive and repulsive potentials, and fit them to the cross sections inferred from dwarf galaxies to galaxy clusters. For Majorana dark matter with a scalar mediator we find $m_\chi<34$ GeV at $95\%$ confidence level, and for Dirac dark matter with a scalar mediator $m_\chi<66$ GeV. The limit is set by the cluster data and disappears without them. For Dirac dark matter with a vector mediator, whose $s$-wave annihilation requires a coupling about five times smaller, no mass reproduces the data with a mediator heavy enough to satisfy the $N_{\rm eff}$ bound. Including galaxy groups, whose cross sections are inferred from lensing and stellar kinematics, tightens the $99.7\%$ CL limits from $50$ and $81$ GeV to $41$ and $69$ GeV. A systematic floor on the scatter of the inferred cross sections, in contrast, relaxes the $95\%$ CL limits to $57$ and $88$ GeV. The limits apply to any model in which a fermion freezes out by annihilation into the light mediator that also mediates its self-interaction.

</details>

### [A Renormalizable Link Between Dark Matter and the Quark-Antiquark Asymmetry](https://arxiv.org/abs/2612.21661)
*Mar C\'iscar-Monsalvatje, Alejandro Ibarra, J\'er\^ome Vandecasteele* · `hep-ph` · arXiv:2612.21661v1 · relevance 0.18

- **In one sentence**: A renormalizable extension of the Standard Model generates a dark-sector particle-antiparticle asymmetry via CP-violating decays of heavy Majorana fermions, which is then transferred to quarks through neutron-portal interactions, while keeping baryon number conserved and yielding a dark matter candidate.
- **In plain words**: The paper tries to explain why the universe contains more matter than antimatter in its quarks, the building blocks of protons and neutrons, without breaking the rule that protons are stable. The authors add a new scalar particle and a new heavy fermion to the Standard Model, so that an imbalance first forms in a hidden "dark" sector and is then passed on to ordinary matter. The model also predicts a dark matter candidate and discusses how the new colored scalar could be produced at colliders.
- **Why it matters**: It links three open questions, the matter-antimatter imbalance, the nature of dark matter, and proton stability, in one model that is renormalizable (a standard requirement for a consistent quantum field theory). Whether it is correct depends on experiments not described in the text, so its value is as a proposal to be tested, not an established result.
- **Background needed**: - Standard Model: the established theory of known particles and three of the four forces; it does not explain dark matter or the matter-antimatter imbalance.
- Baryon asymmetry: the universe has far more quarks than antiquarks; this is the "quark-antiquark asymmetry" in the title.
- Sakharov conditions: three requirements for generating such an imbalance, including baryon number violation and CP violation (a difference between matter and antimatter behavior) plus out-of-equilibrium processes. This paper avoids baryon number violation.
- Baryon number: a conserved count of quarks minus antiquarks; conservation keeps protons stable.
- Majorana fermion: a particle that is its own antiparticle; its heavy decays can create asymmetries.
- Dirac fermion, complex scalar: standard types of particles, here added as new hidden-sector fields.
- Renormalizable: a model whose predictions can be calculated consistently using standard quantum field theory methods.
- Portal interaction: a coupling that connects a hidden sector to ordinary particles; here through the neutron.
- Colored scalar: a spin-zero particle that carries color charge, so it can be produced at hadron colliders such as the LHC. · level: research-level

<details><summary>Original abstract</summary>

We construct a renormalizable model in which the observed quark-antiquark asymmetry of the Universe is generated without the Sakharov's condition of baryon number violation. The model extends the Standard Model by a complex scalar and a Dirac fermion, both singlets under the Standard Model gauge group and carrying baryon number. A particle-antiparticle asymmetry is generated in the dark sector through the out-of-equilibrium, baryon conserving but CP-violating decays of heavy Majorana fermions. This asymmetry is subsequently transferred to the visible sector through neutron portal interactions. The model also predicts a dark matter candidate whose stability is ensured by the baryon number conservation, thereby establishing a connection between the quark-antiquark asymmetry, the existence of dark matter, and the stability of the proton. We further investigate the collider signatures of the model, focusing on the production of the colored scalar mediator responsible for the neutron portal interaction.

</details>

## Nuclear physics

### [Probing vorticity evolution in heavy-ion collisions with multi-strange hyperons](https://arxiv.org/abs/2612.22074)
*Dai-Neng Liu, Jan Steinheimer, Kai-Jia Sun et al.* · `nucl-th` · arXiv:2612.22074v1 · relevance 0.17

- **In one sentence**: A UrQMD-model study of Au+Au collisions at 7.7 GeV uses the freeze-out hierarchy of Λ, Ξ⁻ and Ω⁻ hyperons, and their global polarization, to infer how the vorticity created in non-central collisions evolves over time.
- **In plain words**: When two heavy gold nuclei graze past each other at high speed, they form a brief, very hot droplet of matter that swirls. This paper looks at three kinds of short-lived particles (Λ, Ξ⁻ and Ω⁻) that leave the droplet at different moments, and uses how strongly each one lines up its spin to estimate how fast the swirl was at different stages. The authors report that the Ω⁻ is more aligned than the other two, which they attribute mainly to it leaving the droplet earlier, not only to its larger spin.
- **Why it matters**: If the swirl of the fireball can be read off at different times, this gives experimentalists a way to track how the created vorticity decays, which is a question about the early-universe-like matter these collisions produce. The text is a model study only and does not report measured data, so how well the picture holds in experiments is not established here.
- **Background needed**: - Heavy-ion collisions: nuclei smashed together at near light speed to create a hot, dense state of quarks and gluons that briefly behaves like a fluid.
- Vorticity: the local swirling or spinning motion of a fluid.
- Global polarization: the average alignment of particle spins along the direction of the collision's angular momentum, used as a measure of that swirl.
- Freeze-out: the point when particles stop interacting and fly off to detectors; earlier freeze-out means the particle carries information from earlier in the collision.
- Hyperons: heavier cousins of protons and neutrons containing strange quarks; Ω⁻ has spin 3/2, Λ and Ξ⁻ have spin 1/2.
- UrQMD: a transport simulation model used to describe how the collision's matter evolves and how particles are emitted.
- Relation used: ω ≈ 2TP, where ω is vorticity, T is effective temperature and P is polarization. · level: research-level

<details><summary>Original abstract</summary>

The vorticity of non-central heavy-ion collisions decreases with time, making the global polarization of early-emission particles larger than that of later emitted ones. The freeze-out hierarchy of (multi-)strange hyperons therefore offers an opportunity to obtain time differential information on the evolution of the created vorticity. Using the UrQMD model to describe thermal-vorticity-induced polarization, we study the effective temperature, global polarization, and vorticity of $\Lambda$, $\Xi^-$, and $\Omega^-$ hyperons in Au+Au reactions at $\sqrt {s_{NN}}=7.7$ GeV. It is found that the global polarization of $\Omega^-$ hyperon is larger than that of $\Xi^-$ and $\Lambda$ hyperons, not only due to the higher spin of $\Omega$ hyperon ($S_\Omega = 3/2$) but more importantly due to its earlier decoupling time, carrying information from the earlier stages of the reaction. This emission hierarchy allows to infer the vorticity at different times of the evolution from the temperature and the (measured) global polarization via $\omega \approx 2 T\mathcal{P}$.

</details>

### [Large-scale configuration interaction for nuclear structure: A heat-bath selection algorithm](https://arxiv.org/abs/2612.21738)
*Alexander Tichai* · `nucl-th` · arXiv:2612.21738v1 · relevance 0.10

- **In one sentence**: The paper introduces an iterative heat-bath selection algorithm that picks the most important many-body configurations for no-core configuration interaction calculations of nuclei, benchmarked on small systems and applied to ground and excited states of 16O with chiral two- and three-nucleon interactions.
- **In plain words**: Atomic nuclei contain many interacting protons and neutrons, and describing them exactly requires tracking an enormous number of possible arrangements. This paper proposes a method that keeps only the arrangements that matter most, shrinking the calculation while aiming to keep errors small and controllable. The authors test it on small systems where exact answers are known, then use it to study oxygen-16's ground and excited states.
- **Why it matters**: Calculations of nuclear structure are limited by how fast the number of arrangements grows with nucleus size, so a way to prune them could allow heavier nuclei to be treated from first principles. The text does not show results for heavier nuclei, so whether the approach extends that far remains untested here.
- **Background needed**: - Nuclear physics studies the structure of atomic nuclei made of protons and neutrons.
- Configuration interaction (CI): a method that writes a nucleus's state as a weighted mix of many basis arrangements ("determinants" or configurations) and solves for the weights.
- Configuration space: the set of all possible such arrangements; it grows exponentially with the number of particles, which is the core bottleneck.
- Heat-bath selection: a screening rule that keeps only the arrangements whose contribution is large enough, discarding the rest.
- No-core calculations: treating all nucleons as active particles, with no frozen inner core.
- Chiral two- and three-nucleon interactions: effective force models derived from the underlying theory of quarks and gluons, with two-body and three-body terms.
- Oxygen-16: a doubly magic nucleus with 8 protons and 8 neutrons, a common benchmark. · level: research-level

<details><summary>Original abstract</summary>

Configuration interaction (CI) is a well-established many-body approach for exploring the rich phenomenology of atomic nuclei. However, its applicability is severely limited by the exponential growth of the configuration space. In this work, a novel iterative heat-bath selection algorithm is introduced that identifies the most relevant determinants in the many-body configuration space. By retaining only the most important configurations, our approach drastically reduces the dimensionality of the many-body Hilbert space while keeping the resulting errors in nuclear observables small and systematically controllable. We benchmark the method in small systems for which exact solutions are computationally feasible and perform large-scale calculations of ground and excited states of $^{16}$O using chiral two- and three-nucleon interactions. The presented framework opens up new possibilities for extending large-scale CI calculations to heavier nuclei in no-core applications.

</details>

## Quantum information and computing

### [ArcQML: A Rust-native Quantum Machine Learning Framework](https://arxiv.org/abs/2612.22530)
*Songtao Liu, Xiangzhen Zhou, Fanxu Meng et al.* · `quant-ph` · arXiv:2612.22530v1 · relevance 0.19

- **In one sentence**: ArcQML is a Rust-native framework for variational quantum algorithms that provides circuit construction, batched state-vector simulation, Pauli-string observables, and adjoint-based automatic differentiation, benchmarked against four Python-accessible quantum ML frameworks.
- **In plain words**: Quantum computers can be trained like neural networks: a circuit with adjustable settings is run, its output is scored by a loss function, and the settings are nudged to improve the score. This paper presents ArcQML, a software toolkit written in the Rust programming language to make that training workflow simpler and faster. The authors report that on their chosen tests it ran faster than four other frameworks and used much less memory in some cases.
- **Why it matters**: Speed and memory are practical limits when simulating quantum circuits on ordinary computers, so a more efficient toolkit can make larger experiments feasible. The results are self-reported benchmarks on specific molecules and circuit sizes, so their reach to other workloads is uncertain.
- **Background needed**: - Variational quantum algorithm: a hybrid method where a quantum circuit with tunable angles is paired with a classical optimizer that adjusts those angles to minimize a loss.
- Quantum state vector simulation: running a quantum circuit on a classical computer by storing the full list of amplitudes, which grows exponentially with qubit count.
- Pauli strings: standard building blocks for describing measurements on qubits; a weighted sum of them forms an observable.
- Automatic differentiation: a technique that computes exact gradients of a program's output with respect to its inputs, used to train models.
- Adjoint differentiation: an efficient way to get gradients of circuit parameters without simulating each parameter shift separately.
- VQE (Variational Quantum Eigensolver): a VQA that estimates the lowest energy of a molecule; QNN: a quantum neural network.
- Baselines: MindQuantum, PennyLane, TensorCircuit, and TensorFlow Quantum. · level: intermediate

<details><summary>Original abstract</summary>

Variational Quantum Algorithms (VQAs) combine a quantum ansatz with classical optimization of a task-dependent loss function. To simplify their implementation, we present ArcQML, a quantum machine learning framework implemented natively in Rust. ArcQML provides core capabilities for quantum circuit construction, state vector simulation, observable expectation evaluation, automatic differentiation, and parameter optimization. ArcQML supports single-state and batched-state vector simulation and represents observables as real linear combinations of Pauli strings. During gradient-based optimization, expectation values are returned as differentiable tensors that can be directly composed with classical operations and loss functions. Reverse-mode automatic differentiation propagates the derivatives of loss function through the classical operations, while a customized adjoint backward rule computes the gradients of circuit parameters. ArcQML supports applications including Variational Quantum Eigensolver (VQE), Quantum Neural Network (QNN), quantum state analysis, unitary synthesis, etc. We benchmark ArcQML against four baseline quantum machine learning frameworks: MindQuantum, PennyLane, TensorCircuit, and TensorFlow Quantum. Across 27 shared VQE benchmark configurations covering six molecular systems with 4-14 qubits and 6-134 circuit layers, ArcQML achieves average speedups of up to 4.17x and uses as little as approximately 1/90 of the peak resident memory required by the selected baseline quantum frameworks. For ten-qubit QNN across 25 configurations with 1-40 circuit layers and 4-64 CPU workers, ArcQML achieves average training speedups of up to 51.89x. These results demonstrate ArcQML's high computational efficiency across the evaluated workloads. The source code is available at https://quantumquill.arclightquantum.com/en/modules/arcqml/index.html.

</details>

### [Fault-tolerant single-shot quantum error correction under general local circuit noise](https://arxiv.org/abs/2612.22323)
*Yuanchen Zhao, Zhengyi Han, Zi-Wen Liu* · `quant-ph` · arXiv:2612.22323v1 · relevance 0.18

- **In one sentence**: The paper proves fault-tolerance thresholds for single-shot quantum error correction under circuit-level general local channel noise, for qLDPC code families including quantum expander, quantum Tanner, and quantum locally testable codes, using efficient local decoders.
- **In plain words**: Quantum computers store information in fragile physical bits that get corrupted, so they need error correction: repeatedly measuring checks on the bits and fixing errors. This paper studies a version that needs only one round of noisy checks per cycle, which would save time, and asks whether it still works when every step of the circuit, including gates and measurements, can fail in arbitrary local ways. The authors prove that, for certain families of codes, errors stay under control as long as the noise is below a positive threshold.
- **Why it matters**: Single-shot error correction could cut the time overhead of running quantum computers, and this work tries to show it holds under realistic, messy noise rather than idealized models. The text is a theoretical proof paper, so its practical impact depends on whether the stated thresholds and decoders are feasible on real hardware, which the text does not establish.
- **Background needed**: - Quantum error correction: encoding logical information across many noisy physical qubits and detecting errors with parity checks (syndromes).
- Threshold: a noise level below which increasing code size suppresses logical errors; here a "sustainable" threshold holds regardless of how many correction cycles run.
- Single-shot: extracting syndromes from just one noisy round per cycle instead of repeating measurements.
- Circuit-level noise: errors can occur at every gate and measurement, not only as simple random bit flips.
- CPTP channel: the general mathematical description of any physical noisy operation, including coherent (non-random-looking) errors.
- qLDPC codes: quantum codes with sparse checks, which can be efficient but are harder to analyze; expander, Tanner and locally testable codes are specific families.
- Decoder: the classical algorithm that infers and corrects errors from syndrome data. · level: research-level

<details><summary>Original abstract</summary>

Single-shot quantum error correction (QEC) enables reliable error suppression from a single round of noisy syndrome measurements per cycle, substantially reducing time overhead. Existing theoretical analyses of single-shot QEC have focused primarily on phenomenological stochastic noise models. Here we establish single-shot thresholds under circuit-level general channel noise, where every elementary operation in the syndrome extraction and correction circuit is subject to arbitrary local CPTP channel noise. This setting accounts for circuit-level fault propagation, correlated data and readout errors, and coherent or non-Pauli errors across gates and measurements. We prove that any qLDPC code family with linear confinement admits a positive sustainable threshold, independent of the number of correction cycles, below which the logical error is exponentially suppressed in the confinement scale and code distance. Beyond this general guarantee, we establish positive sustainable thresholds with exponential suppression in the code distance for quantum expander, quantum Tanner, and asymptotically good quantum locally testable codes, using efficient local decoders with linear sequential and constant parallel runtime per cycle. Our results rigorously demonstrate general fault tolerance of single-shot QEC, laying the foundation for low-overhead quantum computing on realistic hardware.

</details>

## Optics and atomic physics

### [A Next-Generation Bitter-Type Electromagnet for Cold Atom Experiments](https://arxiv.org/abs/2612.22859)
*Henry Ando, Leon Gold, Geyue Cai et al.* · `cond-mat.quant-gas` · arXiv:2612.22859v1 · relevance 0.19

- **In one sentence**: The paper describes an upgraded Bitter-type electromagnet, a water-cooled coil design for producing large, continuously-on magnetic fields in ultracold atom experiments, with reported electrical and thermal resistance values for the new coil.
- **In plain words**: Scientists who study ultra-cold atoms need strong magnetic fields that stay on for long periods, and those fields are made by coils that heat up. This paper presents a redesigned version of such a coil, which is cooled by flowing water. The authors report changes meant to reduce water leaks, cut heating from electrical contacts, and make parts easier to build and maintain.
- **Why it matters**: The text reports the redesign's measured electrical resistance (7.3 mOhm) and thermal resistance (6.7 °C/kW) and says it removes a hot spot found in the earlier design. Its value lies mainly for labs that build or run similar magnets; the text does not show its wider impact beyond that.
- **Background needed**: - Cold atom experiments cool atoms to very low temperatures using lasers and magnetic fields, and often need large, steady magnetic fields.
- A Bitter-type electromagnet is a resistive magnet built from stacked metal plates with cooling water running through them, so it can run continuously without melting.
- Electrical contact resistance: resistance at joints between conductors; as it rises, it produces extra heat.
- Thermal resistance (°C/kW): how much the temperature rises per kilowatt of heat removed; lower is better cooling.
- A "bus-bar" is a thick conductor carrying current into the coil; a "hot spot" is a localized overheating point.
- The text cites an earlier design by Sabulsky et al. as the starting point. · level: research-level

<details><summary>Original abstract</summary>

We present the design, construction, and characterization of an upgraded Bitter-type electromagnet optimized for generating large, continuous-duty magnetic fields in cold atom experiments. Building upon the design reported in Sabulsky et al. and our experience over the past decade, this iteration (1) improves water distribution to the coil, minimizing possible leaks, (2) reduces heating caused by rising electrical contact resistance, and (3) standardizes and simplifies components for 3D printing, laser cutting, and waterjet cutting. The new coil has a low electrical resistance of 7.3(2) mOhm and thermal resistance of 6.7 {\deg}C/kW. Overall, the design modifications presented here eliminate the bus-bar hot spot of the previous design and reduce operational risks, providing an easily maintainable magnetic field source for demanding ultracold atom experiments.

</details>

### [On-chip anti-interference photonic convolution processor for microscopy images](https://arxiv.org/abs/2612.20671)
*Kaiyuan Wang, Weijie Chang, Yewen Pu* · `physics.optics` · arXiv:2612.20671v1 · relevance 0.12

- **In one sentence**: A photonic (light-based) convolution processor with a learnable interference compensator that reweights distorted inputs before optical convolution, evaluated for classifying blood-cell microscopy images under sCMOS gain nonuniformity and uneven illumination.
- **In plain words**: Computers that use light instead of electricity can sort images quickly and with little power, but real microscope images are often distorted by uneven brightness and camera imperfections, which makes them harder to classify. This work adds a small trainable front-end that rescales the incoming signal to offset these distortions before the optical processing step. On the BloodMNIST blood-cell image dataset, accuracy rose from about 70% to about 91% under camera gain nonuniformity, and from about 65% to about 90% under uneven illumination.
- **Why it matters**: It targets a practical obstacle to using optical computing on real microscopy data, where image quality is rarely ideal. The text reports results only on one benchmark dataset with simulated or specified distortions, so how well the gains carry over to real instruments and other tasks is not shown here.
- **Background needed**: - Convolution: a sliding filter operation that extracts features from images, the core of convolutional neural networks (CNNs).
- Photonic computing: performing such operations with light beams and optical components, which can be fast and energy-efficient.
- sCMOS gain nonuniformity: pixel-to-pixel differences in sensitivity of a scientific camera sensor, so identical light produces slightly different readings.
- Uneven illumination: a light source that is brighter in some areas than others, common in microscopes.
- Learnable compensator: a component whose weights are tuned during training so it corrects the distortions automatically.
- BloodMNIST: a public dataset of small blood-cell microscopy images used to benchmark classification.
- Classification accuracy: the share of images assigned the correct label. · level: research-level

<details><summary>Original abstract</summary>

Photonic computing offers high-speed, low power consumption convolution processing for microscopy images, addressing the computational demands of convolutional neural networks. However, in real-world scenarios, image quality degradation significantly affects the accuracy of feature extraction and object classification. In this work, an anti-interference photonic convolution processor using a learnable photonic interference compensator is proposed. The interference compensator reweights interference-affected input signals before photonic convolution to improve classification accuracy. The proposed photonic convolution processor is evaluated on the BloodMNIST microscopy-image dataset. With the learnable photonic interference compensator, classification accuracy improves from 69.75% to 91.26% under sCMOS gain nonuniformity and from 64.95% to 90.38% under uneven illumination.

</details>

## Fluids and plasma

### [Invalid comparisons and unrealizable controllers in the HydroGym platform for fluid dynamics](https://arxiv.org/abs/2612.20283)
*Sergey Litvinov, Daniel Bulgarini, Leander Krieg et al.* · `physics.flu-dyn` · arXiv:2612.20283v1 · relevance 0.13

- **In one sentence**: A critical reexamination of the HydroGym reinforcement-learning platform for fluid flow control, arguing that its reported advantage over opposition control rests on unmatched flow conditions, that the learned controller is physically unrealistic, and that the results cannot be reproduced from the released material.
- **In plain words**: This is a critique of a software platform meant to help computers learn how to control airflow and water flow, for example to cut drag on a wing. The authors say the original paper's main success, a controller trained in one flow setting and then used on a wing, looks better than it is because the comparison was made under different conditions. When the conditions are matched, they report that the learned controller cuts drag about as much as a simpler known method, but it uses much larger wall motions and jerky, abrupt changes between steps.</parameter>
<parameter name="why">Drag reduction in aircraft is a practical energy question, so whether learned controllers really beat established methods matters for how the field judges such tools. The piece also bears on reproducibility: a shared benchmark is only useful if others can rerun its results.
- **Background needed**: - Drag: the resistance a fluid exerts on a moving body; reducing skin friction (the drag from flow rubbing along a surface) saves fuel.
- Turbulent channel: a simplified test setup with turbulent flow between two parallel walls, used to study friction.
- Wall blowing and suction: injecting or removing fluid through a surface to change the near-wall flow.
- Opposition control: a known, simpler feedback method that pushes against near-wall flow motions to reduce friction.
- Reinforcement learning (RL): a training approach where a program learns a control policy by trial and error, guided by a reward.
- Zero-shot transfer: applying a policy trained in one setting to a different one without further training.
- Reproducibility: whether others can obtain the same results from the released code and data. · level: research-level

<details><summary>Original abstract</summary>

Lagemann et al. present HydroGym, a platform for reinforcement learning (RL) in fluid dynamics, as "a common, extensible foundation for reproducible research". The Article motivates the study by the prospect that advances in flow control "could dramatically improve energy efficiency globally, for example, reducing fuel consumption in the aviation industry by up to 15% through active drag reduction". The Article's central demonstration is a zero-shot transfer: a control policy of idealized wall blowing and suction is first trained in a turbulent channel to reduce skin friction and then deployed, without retraining, on a wing. The claimed reduction of the total drag is attributed to the mechanism of "reorganization of turbulent wakes". We examined the Article and the published code and challenge its key claims. We find that the reported advantage over opposition control (OC) is based on a comparison under different flow conditions. Under matched conditions, the RL policy reduces the total drag of the wing about as much as OC while using much larger wall velocities and abrupt, unphysical changes between most consecutive actions. The results of the Article are not reproducible from the released material, contradicting the claim of a common, trustworthy benchmark for the fluid-mechanics community.

</details>

### [The Parametric Decay Instability vs. Wave Damping In Alfv\'enic Turbulence](https://arxiv.org/abs/2612.20828)
*Gustav Larsson, Huirong Yan* · `astro-ph.HE` · arXiv:2612.20828v1 · relevance 0.13

- **In one sentence**: Numerical study of how injected Alfvén waves decay in magnetized (MHD) turbulence, separating the contributions of the parametric decay instability (PDI) and nonlinear turbulent damping across sub-Alfvénic Mach numbers, and how the background turbulence is reconfigured.
- **In plain words**: The paper looks at how a wave travelling through electrically conducting, magnetized turbulent gas or plasma loses its energy. It asks how much of that loss comes from the wave splitting into two smaller waves (the parametric decay instability) and how much comes from the chaotic background turbulence damping it. The authors report that both effects matter when the turbulence is weak compared with the magnetic field (Alfvén Mach number below 0.2), that the splitting effect fades only at high Mach numbers, and that the splitting grows and lasts for shorter times as turbulence gets stronger.
- **Why it matters**: Alfvén waves are thought to carry energy that heats and drives turbulence in space and astrophysical plasmas, so knowing what damps them affects models of those settings. The abstract also reports that the interaction generates fast and slow magnetic modes, which may matter for how energy is redistributed; the abstract alone does not show how far these results carry beyond the simulated conditions.
- **Background needed**: - Alfvén waves: magnetic-field-guided oscillations in a conducting fluid or plasma, named after Hannes Alfvén.
- MHD (magnetohydrodynamics): the fluid description of electrically conducting gases and plasmas in magnetic fields.
- Mach number: ratio of a flow speed to a characteristic wave speed; here the Alfvén Mach number compares turbulent motions to the Alfvén speed. Values below 1 mean "sub-Alfvénic" (weak turbulence relative to the field).
- Parametric decay instability: a process where one wave grows by feeding energy into two daughter waves.
- Nonlinear damping: energy loss caused by the wave interacting with turbulent eddies.
- Fast and slow modes: other types of magnetized compressive waves, alongside the Alfvén wave.
- The text is only an abstract; methods, simulation setup and quantitative results are not given here. · level: research-level

<details><summary>Original abstract</summary>

We study the evolution of Alfv\'en waves in the presence of MHD turbulence, which is susceptible to both the parametric decay instability (PDI) and nonlinear damping. Our results demonstrate that both the PDI growth and nonlinear turbulence damping contribute to the decay of injected mother- wave in the case of sub-Alfv\'enic turbulence with $M_A < 0.2$, while the contribution from PDI becomes negligible only for sufficiently high Alfv\'enic Mach numbers. We also find that both the growth rate and duration of PDI decrease almost linearly with increasing turbulence intensity. Furthermore, we investigate the influence on the reconfiguration of the background turbulence. Our results disclose substantial generation of fast modes alongside generation of slow modes, particularly in the case of continuous wave injection through the interaction with background turbulence.

</details>

## Biological physics

### [Scalable Functional Design of 3D Engineered Tissues Using Minimal Supply Networks](https://arxiv.org/abs/2612.19064)
*Pramodt Srinivasula* · `q-bio.TO` · arXiv:2612.19064v1 · relevance 0.06

- **In one sentence**: The paper proposes a metabolism-based design method for simple, non-hierarchical Cartesian-grid vascular-like supply networks in centimeter-scale engineered tissues, using a coupled nondimensional transport model of oxygen-like species and a constant demand-to-supply ratio observed across tissues.
- **In plain words**: Lab-grown tissues larger than a few millimeters starve their cells unless they are supplied with channels that carry nutrients and oxygen. This paper argues that, instead of copying the complicated branching shape of natural blood vessels, engineers can design simpler channel networks that match the cells' metabolic oxygen needs to the supply the channels provide. The authors build a computer model of how oxygen moves and gets used in the channels and surrounding tissue, derive three general design rules, and use them to suggest three simple network layouts.
- **Background needed**: - Engineered tissue: cells grown in a lab scaffold to model organs or test drugs.
- Vasculature: the network of blood vessels that delivers oxygen and nutrients; natural networks are branched at many scales.
- Hypoxia: a shortage of oxygen reaching cells, which can kill or stress them.
- Metabolic oxygen demand: how much oxygen cells consume to stay alive and function.
- Supply network: artificial channels that deliver fluid and dissolved oxygen to cells.
- Advection vs. diffusion: moving with flowing fluid vs. spreading out through random molecular motion.
- Nondimensional framework: rewriting equations in unitless form so results apply across tissue types.
- Cartesian grid: a regular square-like lattice layout of channels. · level: research-level

<details><summary>Original abstract</summary>

Fabricated vascular-like supply networks are essential for developing scalable engineered tissue models for biomedical and pharmaceutical applications. While, replicating multiscale hierarchical biological vasculature with advanced biofabrication techniques has been a recent trend in tissue model engineering, an efficient bioengineered design with simpler geometries for reliable, and easily fabricated larger tissue models is still lacking. This work identifies that the architecture of the in vivo vascular network, arising from complex developmental biological system, is fundamentally correlated to tissue-specific cellular metabolic requirements. This relationship is quantified through a nearly constant cellular metabolic oxygen demand--vascular supply ratio, observed across tissues spanning a wide range of metabolic demands. Building on this principle, a novel metabolism-centered bioreactor supply network design methodology is developed using a coupled metabolic species transport model. Species advection, diffusion, and nonlinear metabolic reactions within the supply network, channel walls, and surrounding cellular matrix are incorporated into a tissue independent nondimensional framework and solved to analyze transport behavior in a minimal Cartesian-grid vascular architecture. Three tissue-independent design laws are derived to govern hypoxia onset, metabolic cell population distribution, and flow redundancy for operational reliability. Based on these laws, three representative non-hierarchical network designs are derived to standardize the future fabrication methodologies, while achieving the in vivo-like demand --supply ratio in centimeter length scale tissue models. This work presents a framework to design scalable engineered tissue systems by emulating the metabolic support function of vascular networks, rather than replicating the geometric morphology of native vasculature.

</details>

### [Collective behavior of the ultrafast-swimming bacterium Thiovulum builds plumes, fronts, and hollow funnels](https://arxiv.org/abs/2612.19619)
*Yujia Qi, George A. Schaible, Trey Johnson et al.* · `cond-mat.soft` · arXiv:2612.19619v1 · relevance 0.04

- **In one sentence**: Experiments and models on the ultrafast-swimming bacterium Thiovulum in a quasi-2D Hele-Shaw chamber show that gravitactic bioconvection plumes, an oxygen-preference front, and hollow funnels arise from separate elements of the cells' behavior (upward swimming, oxygen preference, and gravitaxis).
- **In plain words**: Some bacteria that swim in water tend to sink or form patterns when they crowd together, and this study looks at one such microbe, Thiovulum, which likes low oxygen but also uses up the oxygen around it. The authors watched dense suspensions in a thin flat chamber and found three distinct patterns: sinking plumes, a thin band of cells near the surface, and hollow funnel-shaped structures. They report that each pattern traces back to a different part of the cells' behavior.
- **Why it matters**: It shows how simple swimming rules can produce organized large-scale structures in a living fluid, which may matter for understanding oxygen-driven pattern formation in microbial mats and aquatic environments. The text does not say how far these findings extend beyond this organism and chamber setup, so broader links remain uncertain.
- **Background needed**: - Bioconvection: cells heavier than water swim upward, gather in a layer, and that layer becomes unstable and sinks back down as plumes.
- Gravitaxis: a tendency of swimming cells to orient and move with or against gravity.
- Aerotaxis / oxygen preference: cells move toward or away from oxygen; here the cells prefer lower oxygen than the surrounding water.
- Hele-Shaw chamber: a very thin gap between two flat plates, so the flow is effectively two-dimensional.
- Diffusive supply: oxygen reaching the cells by molecular spreading; the front sits where consumption by cells balances this supply.
- Anoxic: containing no oxygen. · level: research-level

<details><summary>Original abstract</summary>

Bioconvection arises when cells heavier than water swim upward and crowd into a layer that becomes unstable and falls back in plumes. For gravitactic microorganisms that swim against the direction of gravity, bioconvection is well studied. In contrast, little is known when the cells also seek a preferred oxygen level. Here, we study suspensions of the free-swimming bacterium \textit{Candidatus} Thiovulum citatum. These bacteria prefer low oxygen, while at the same time consuming it. They thus form a narrow layer, or front, near the water surface. How such a front becomes unstable, and which of its structures need biology rather than physics alone, remains unclear. We confine the system in a Hele-Shaw chamber, allowing us to image and model the quasi-2D dynamics. We find three structures, each resulting from a different element of the cells' behavior. Plumes require only upward swimming. A model that ignores oxygen predicts how their wavelength changes with cell density and chamber geometry, and laying the chamber flat removes them but leaves the front. The front comes from the oxygen preference and rests where consumption balances diffusive supply, nearer the surface in denser suspensions. Funnels need the oxygen preference and gravitaxis, which holds the front in water richer in oxygen than the cells prefer. When that water sinks in a plume, the cells swim laterally out of it to avoid the high oxygen concentration pulled down from the surface, leaving a hollow funnel that carries oxygen down its core and cells down its sheets into anoxic water.

</details>

## Climate, atmosphere and Earth

### [Sand-shale Lithofacies Characterization with Machine Learning Using Well-logs and Seismic Post-Stack Attributes: Application to an underground thermal energy system in Utrecht](https://arxiv.org/abs/2612.19362)
*Stefan Carpentier, Majd Aldomaini, Liviu Matenco et al.* · `physics.geo-ph` · arXiv:2612.19362v1 · relevance 0.11

- **In one sentence**: Two supervised machine-learning workflows (log2log and seis2log, the latter using XGBoost classifiers) predict lithology and grain size in a shallow Dutch aquifer from well logs and post-stack seismic attributes, to support feasibility assessment of high-temperature aquifer thermal energy storage at Utrecht Science Park.
- **In plain words**: This study looks at how to map the types of underground rock and sediment (sand versus clay, and grain size) beneath Utrecht, in the Netherlands, where heat could be stored in a hot-water aquifer. The authors used machine learning to predict rock types from borehole measurements and from seismic (sound-wave) images, and then extended those predictions along seismic lines where there are no boreholes. Their cross-validation accuracy was roughly 70-80% for lithology and grain size, and they report that the predictions matched major layer boundaries in wells not used for training.
- **Why it matters**: Underground heat storage depends on knowing where permeable sand layers and impermeable clay layers are, and boreholes alone are sparse in many places. The approach suggests seismic data could give spatially continuous rock-type estimates as an addition to conventional interpretation, though the text reports results from one site only, so how well it transfers elsewhere is untested here.
- **Background needed**: - Aquifer: a layer of porous rock (usually sand) that holds groundwater; ATES stores heat by pumping water in and out of it.
- High-temperature ATES (HT-ATES): storing heat at higher temperatures than typical systems.
- Lithology / grain size: the rock type (e.g., sand, clay) and how coarse its particles are.
- Well logs: measurements lowered down a borehole (gamma-ray, resistivity, spontaneous potential) that reveal rock properties.
- Seismic attributes: derived quantities from sound-wave images of the subsurface, such as acoustic impedance (how much a rock resists sound waves passing through it) and velocity.
- Post-stack: seismic data after standard processing that combines recordings into a final image.
- Supervised machine learning: training a model on labelled examples (here, borehole descriptions) to predict labels for new data.
- XGBoost: a widely used tree-based learning method; cross-validation: testing a model on held-out portions of data to estimate accuracy.
- Aquitard: a low-permeability layer that slows water flow. · level: research-level

<details><summary>Original abstract</summary>

We developed and tested two supervised machine learning workflows at Utrecht Science Park in the central Netherlands to support the ACCEL-UTES feasibility assessment for high-temperature aquifer thermal energy storage (HT-ATES). The target was the third aquifer (WVP) in the Oosterhout Formation, which comprises a heterogeneous upper delta-plain compartment (WVP-A) and a sand-rich lower delta-front compartment (WVP-B). The log2log workflow predicts lithology from gamma-ray, spontaneous-potential, long-normal resistivity, and short-normal resistivity logs. It uses lithological descriptions as training labels and automatically selects a tree-based model or a neural network. The seis2log workflow uses inverted acoustic impedance, seismic envelope, and interval velocity from nine reprocessed 2D seismic lines, together with spatial information and lithological descriptions from 18 shallow boreholes, to train two XGBoost classifiers: one for lithology and one for grain size. Domain anchoring helps bridge the scale gap between borehole observations and seismic attributes, while class weighting helps detect clay aquitards and rare lithologies. Cross-validation accuracy was approximately 70-80% for both lithology and grain size. Comparisons with wells not used for training showed that the model captured major lithological boundaries. The predicted seismic cross-sections showed vertical zonation consistent with regional stratigraphy, distinguishing the heterogeneous WVP-A from the sand-rich WVP-B and showing lateral compartmentalization most clearly across the main faults. These results show that machine learning applied to post-stack seismic attributes can provide spatially continuous lithofacies predictions along seismic lines in the shallow onshore subsurface, even where borehole control is limited. It complements conventional borehole and seismic interpretation in assessing HT-ATES feasibility.

</details>

### [Mars-ENS: a lightweight ensemble model for probabilistic weather and dust forecasts on Mars](https://arxiv.org/abs/2612.20405)
*Minjong Cheon* · `cs.LG` · arXiv:2612.20405v1 · relevance 0.10

- **In one sentence**: Mars-ENS is a 20-million-parameter ensemble machine-learning model, trained on the OpenMARS reanalysis, that issues probabilistic 10-sol forecasts of Mars winds, temperature, surface pressure, CO2 ice and dust, and is evaluated against persistence, climatology and two other neural-network baselines.
- **In plain words**: Forecasting weather on Mars matters for landing spacecraft and running rovers, and dust storms are the main hazard. This paper presents a compact machine-learning model that predicts the Martian atmosphere up to 10 sols (Mars days) ahead and gives a range of possible outcomes rather than a single answer. The authors report that, over two Mars years not used in building the model, its averaged forecast beat simple baselines in most variable and lead-time combinations.
- **Why it matters**: Reliable short-range forecasts of dust and winds bear directly on mission safety and planning, and the model can be trained in under eight hours on one GPU, which makes it cheap to reproduce. Whether it helps real mission decisions is not established by the text, and the dust-storm results are limited to storms present in the training years.
- **Background needed**: - Reanalysis: a reconstructed historical record of the atmosphere, built by combining a model with observations; OpenMARS is the Mars version used here.
- Ensemble forecast: many runs (here 50 members) started from slightly different conditions; their spread shows uncertainty.
- Persistence and climatology: simple baselines that assume tomorrow looks like today, or like the long-term average for that season.
- RMSE (root-mean-square error): a standard measure of how far forecasts are from the true values; lower is better.
- Sol: one Martian day, about 24.6 Earth hours.
- Column dust optical depth: a measure of how much dust lies in the whole air column, i.e. how hazy the sky is.
- ROC curve / AUC: a way to score how well a probability forecast separates events that happen from those that do not; 0.5 is chance, 1 is perfect.
- Sparse autoencoder: a tool that breaks a network's internal activity into a smaller set of interpretable features.
- Leave-one-storm-out: a test where a storm is withheld from training to see whether the model can forecast it. · level: research-level

<details><summary>Original abstract</summary>

Weather forecasts are needed for the entry, descent, landing and surface operations of Mars missions, and airborne dust is the leading hazard. However, machine-learning emulators trained on Mars reanalyses have so far been deterministic, and their dust forecasts have not been shown to improve on persistence. Here we develop Mars-ENS, a lightweight ensemble model with 20 million parameters, which is trained on the OpenMARS reanalysis to predict winds and temperature on 35 levels, surface pressure, surface temperature, CO2 ice and the column dust optical depth up to 10 sols ahead. In two Mars years that were not used during development (1,062 forecasts of 50 members), the ensemble mean of Mars-ENS has a lower root-mean-square error than persistence and climatology baselines in 95% of all combinations of variable and lead time; the surface pressure error is 3.1 Pa at 1 sol and 8.5 Pa at 10 sols. Against a spherical Fourier neural operator and a U-Net trained on the same data, the error is lower in 96% and 99.9% of the combinations. Its probabilistic forecasts of dust growth reach areas under the ROC curve of 0.74-0.85. Prescribed-dust and leave-one-storm-out experiments on global dust storms show that Mars-ENS reproduces the atmospheric response to the 2018 storm once the dust is given, with errors 18-33% lower in the free atmosphere, and that the growth of a global storm is forecast only for storms contained in the training years. A sparse autoencoder traces this forecast growth to ten of 2,048 internal features of the network, some of which are active only in the year of a training storm. Mars-ENS thus provides a probabilistic reference for weather prediction on Mars that can be trained in less than eight hours on one graphics processing unit (GPU).

</details>

## Cosmology

### [A unified framework for exotic injections on the cosmic microwave background I. A novel treatment for spectral distortions after reionization](https://arxiv.org/abs/2612.19242)
*Wenzer Qin, Vivian Poulin, Tracy R. Slatyer* · `astro-ph.CO` · arXiv:2612.19242v1 · relevance 0.22

- **In one sentence**: This paper extends the DarkHistory code to compute CMB spectral distortions from exotic energy injection after reionization (1+z < 4), where cooling timescales are no longer much faster than cosmic expansion, and validates the new pipeline against DarkHistory up to 100 GeV injection energies.
- **In plain words**: The cosmic microwave background (CMB) is the faint afterglow of the early universe, and its spectrum can be slightly distorted if energy is released into it, for example by hypothetical dark matter processes. This paper focuses on distortions produced in the more recent universe, after the first stars ionized the gas, and it adds a new calculation pipeline to the DarkHistory code to handle that later period. The authors check that the new pipeline agrees with the existing code in the range where both should apply, for injected energies up to 100 GeV.
- **Why it matters**: Spectral distortions are one of the few observable signatures that could reveal energy releases in the universe's history, so a calculation that stays valid at late times matters for interpreting future measurements. The text does not say what specific observational constraints the work would yield, so its impact beyond the code development is unclear from this excerpt alone.
- **Background needed**: - The CMB is relic radiation from the early universe; its spectrum is close to a perfect blackbody.
- Spectral distortions are deviations from that blackbody shape, caused by energy being added or removed at different times.
- "Exotic energy injection" means energy released by hypothetical processes beyond standard physics, such as decaying or annihilating dark matter.
- Reionization is the period when the first stars and galaxies ionized the neutral hydrogen, roughly z of 6 to 10 or so; z is redshift, a measure of how far back in time we look (1+z < 4 means after roughly 1/4 the current scale factor).
- Cooling timescale: how long electrons and photons take to lose energy by interacting; comparing it with the expansion rate tells whether energy stays thermalised.
- DarkHistory is a publicly available numerical code that computes how injected energy affects the CMB and the ionization/thermal history of the universe. · level: research-level

<details><summary>Original abstract</summary>

This article is the first in a series developing a unified framework for predicting the effects of exotic energy injection on cosmic microwave background (CMB) anisotropies and spectral distortions. We calculate the post-reionization ($1+z < 4$) spectral distortions of the cosmic microwave background (CMB) resulting from exotic energy injection. At these late times, when the universe is fully ionized and relatively less dense, only a few processes are relevant for the cooling of electrons and photons, and the cooling timescales can be comparable to or slower than the expansion rate of the universe. As such, some of the assumptions integral to previous exotic energy deposition codes begin to fail. We therefore furnish the DarkHistory code with a new pipeline that extends the spectral distortion and exotic heating calculation to present times. We validate this new pipeline against DarkHistory up to injection energies of 100 GeV in overlapping regimes of validity.

</details>

### [Sign-switching Dark Energy via Matter-Gravity Coupling](https://arxiv.org/abs/2612.18028)
*Hrishikesh Chakrabarty, Yen Chin Ong* · `gr-qc` · arXiv:2612.18028v1 · relevance 0.17

- **In one sentence**: The paper studies dark energy whose effective density changes sign over cosmic time, built within the Markov-Mukhanov framework with non-minimal matter-gravity coupling, and tests three phenomenological models against cosmological data using Bayesian parameter estimation compared with ΛCDM.
- **In plain words**: The paper asks whether the mysterious force pushing the universe apart, called dark energy, could have changed from negative to positive (or the reverse) as the universe expanded. The authors build three simple models with a smooth transition around a chosen energy scale and check them against observations. They also report that whether a sign switch appears at all can depend on how the same gravity equations are written out.
- **Why it matters**: A sign change in dark energy would matter for the long-term fate of the universe and for whether the standard ΛCDM model needs revision. The text reports fits and comparisons with ΛCDM, but it does not state how strongly the data favour these models, so the result should be read as a test of a framework rather than evidence for it.
- **Background needed**: - Dark energy: the unknown component that makes cosmic expansion speed up; ΛCDM is the standard model that treats it as a constant.
- Equation of state: the ratio of pressure to energy density; it describes how dark energy behaves over time.
- Sign switch: the effective dark-energy density changes from positive to negative (or back) at some point in cosmic history.
- Modified gravity and general relativity (GR): alternatives to, and the standard form of, Einstein's theory of gravity.
- Non-minimal matter-gravity coupling: an assumed link between matter and the gravitational field beyond the standard theory.
- Cosmographic parameters: quantities describing expansion history (such as deceleration) without assuming a specific gravity model.
- Bayesian parameter estimation: a statistical method that infers likely parameter values and their uncertainties from data. · level: research-level

<details><summary>Original abstract</summary>

We investigate continuous sign-switching dark energy in a theory with non-trivial matter-gravity coupling in the Markov-Mukhanov framework. We introduce two kinds of models: one with a sign change in the running cosmological term in the modified gravity theory, and one in the effective dark-energy density reconstructed in general relativity (GR). The construction in the Markov-Mukhanov framework is based on two assumptions: matter and gravity are non-minimally coupled, and a characteristic sign-switching scale exists at energy densities higher than the present-day matter density. Within this framework, we introduce three phenomenological models incorporating intermediate-scale corrections around the sign-switching scale. We investigate their cosmological properties, including the effective equation of state, the occurrence of possible singularities, the background expansion history, and the associated cosmographic parameters. We subsequently confront the models with cosmological observations through Bayesian parameter estimation, deriving constraints on the sign-switching scale and examining how well the sharpness of the transition can be constrained. Finally, we assess the observational viability of the proposed models by comparing their performance with that of a baseline $\Lambda$CDM model. We also show that even the occurrence of a sign switch in dark energy can depend on how the field equations of the same gravitational theory are decomposed, raising the question of what sign-switching dark energy means observationally.

</details>

## Galaxies

### [Are "Changing-look" Active Galactic Nuclei Special in the Coevolution of Supermassive Black Holes and their Hosts? III. Statistics of a Large Sample](https://arxiv.org/abs/2612.21884)
*S. Jin, J. Wang, Zhu-Heng Yao et al.* · `astro-ph.GA` · arXiv:2612.21884v1 · relevance 0.18

- **In one sentence**: A statistical study of 153 local changing-look AGNs, using turn-off spectra to isolate starlight, finds their host galaxies tend to have intermediate-age circumnuclear stellar populations, consistent with a feast-to-famine transition in black hole fueling.
- **In plain words**: Some active galactic nuclei (the bright cores of galaxies, powered by feeding supermassive black holes) change type within years to decades, and astronomers do not yet understand why. This paper compiles 153 such "changing-look" objects from the published literature and subtracts the glare from the central source to measure the starlight of their host galaxies. The authors report that these galaxies tend to have stars of intermediate age near the center.
- **Why it matters**: If changing-look nuclei really sit in a special stellar environment, that could link their rapid switching to how black holes shift between fast and slow feeding. The text presents this as an interpretation after checking selection effects, and the link to a feast-famine cycle is a suggestion rather than a demonstrated result.
- **Background needed**: - Active galactic nucleus (AGN): a supermassive black hole at a galaxy's center that is actively accreting gas and shining brightly.
- Changing-look AGN: an AGN whose spectrum shifts between broad-line (type 1) and narrow-line (type 2) appearance over years to decades.
- Turn-off spectrum: the spectrum taken after the AGN has faded, so the host galaxy's starlight is more visible.
- Starlight extraction: subtracting the AGN's continuum light to measure the underlying stars.
- D_n(4000) (4000 Å break): a spectral index measuring how strongly light drops across 4000 Å; higher values indicate older stellar populations, and values around 1.4–1.8 indicate intermediate ages.
- Feast vs. famine mode: a proposed picture where black holes are fed steadily with plenty of gas versus being starved of gas and fluctuating unstably.
- Selection effects: biases in which objects get discovered and catalogued that could mimic a real difference. · level: research-level

<details><summary>Original abstract</summary>

The attractive ``changing-look'' (CL) phenomenon in active galactic nuclei (AGNs), characterized by spectral-type transitions within years to decades, is still poorly understood at present. It remains an open issue whether CL-AGNs are special in their host galaxies compared with non-CL-AGNs, mainly due to the limited sample size. To address this issue, we compiled a sample of 153 local CL-AGNs from the literature. For these objects, we used their turn-off spectra to measure starlight emission, after removing the underlying AGN's continuum by different methods. Based on this largest sample to date, and by reinforcing and confirming our previous results, subsequent spectral analysis reveals that the CL-AGNs tend to be associated with circumnuclear stellar populations with intermediate age, as suggested by a concentration of the widely used 4000\AA\ break Lick index of $D_n(4000) = 1.4$--$1.8$. After examining several potential selection effects on the CL-AGNs, the associated special stellar populations imply an evolutionary role of CL-AGNs, in which CL-AGNs are likely in a key transitional phase where the central supermassive black holes shift from a gas-rich, steadily accreting ``feast'' mode to a gas-depleted, unstable ``famine'' mode.

</details>

### [No Stream in Gaia DR4: Evidence that Ursa Major III/UNIONS 1 Is a Galaxy](https://arxiv.org/abs/2612.18714)
*Vedant Chandra, Neal Dalal* · `astro-ph.GA` · arXiv:2612.18714v1 · relevance 0.14

- **In one sentence**: Using Gaia DR4 astrometry, the authors search for a tidal stream around Ursa Major III/UNIONS 1 and find none, which disfavors the least-massive surviving star-cluster models and points toward the object being a dark-matter-dominated dwarf galaxy (or a recent arrival).
- **In plain words**: Astronomers are trying to decide whether a faint, very sparse clump of stars near our Milky Way is a leftover star cluster or the smallest kind of galaxy, one held together mainly by dark matter. If it were a cluster that had lost most of its stars, it should trail a faint line of stars behind it. The authors searched for that trail in the newest Gaia star catalogue, across several models of the galaxy's gravity, and found no significant trail.
- **Why it matters**: If the object is a dwarf galaxy, it would be one of the most dark-matter-dominated systems known, and the authors say this could tightly constrain what dark matter particles can be. The link to particle physics is the authors' suggestion, not something the text tests, and the result depends on modelling choices about the orbit and gravity of the Milky Way.
- **Background needed**: - Ultra-faint satellites: very faint, sparse groups of stars orbiting the Milky Way; it is unclear whether they are star clusters or tiny galaxies.
- Dark matter: invisible mass that dominates galaxies' gravity; dwarf galaxies are usually thought to contain much more of it than star clusters do.
- Tidal stream: a long, thin trail of stars pulled off a satellite by the Milky Way's gravity, as its outer stars escape.
- Gaia: a European space telescope that measures precise positions and motions of stars; DR4 is its fourth major data release.
- N-body simulation: a computer model that tracks many gravitating bodies over time, used here to predict how a cluster loses stars.
- Gravitational potential: a model of how the Milky Way's mass pulls on objects; the authors test several versions.
- Inner halo: the region of the Milky Way's diffuse outer halo of stars, closer to the galactic centre. · level: research-level

<details><summary>Original abstract</summary>

Ursa Major III/UNIONS 1 (UMaIII/U1) is the most extreme ultra-faint satellite system known around the Milky Way. It remains uncertain whether this system is a star cluster or the nearest, tiniest dark-matter-dominated dwarf galaxy. N-body simulations predict that for a star cluster to survive over the $\gtrsim 10$ Gyr stellar age of the system, UMaIII/U1 is the stripped remnant of a much more massive cluster that lost most of its stars. These stripped stars should be detectable as a tidal stream around the remnant. We perform a search for this stream in Gaia DR4, sampling over the phase-space uncertainties of the system across several models of the Milky Way's gravitational potential. No significant excess of stars is found along any plausible stream track, excluding at $95\%$ confidence the least-massive surviving star cluster models by a factor of five in stream stellar mass. These results imply that either the system arrived on its present orbit within the past 3 Gyr - implausible given its inner-halo orbit - or that it is a dwarf galaxy tidally protected by dark matter. The dwarf galaxy nature of UMaIII/U1 would place some of the tightest constraints on the particle physics of dark matter, motivating more detailed spectroscopic observations of similar systems at the threshold of galaxy formation.

</details>

## Exoplanets and planetary science

### [From protoplanetary disks to the elemental diversity of planets I. The imprint of amorphous carbon release on disk compositional evolution](https://arxiv.org/abs/2612.22639)
*Remo Burn, Thomas Henning, Hubert Klahr et al.* · `astro-ph.EP` · arXiv:2612.22639v1 · relevance 0.13

- **In one sentence**: A modelling study of whether release of highly refractory amorphous carbon from dust via gas-grain chemistry (chemisputtering) in protoplanetary disks can explain JWST-observed hydrocarbons and the carbon depletion of Solar System chondrites, using a two-population dust model with explicit phase changes and a diffusive flux limit.
- **In plain words**: Young planets form in disks of gas and dust around new stars, and the amount of carbon in those disks shapes what planets end up made of. This paper asks whether carbon locked in a very tough solid form can be freed into gas when the disk gets hot, which could explain warm hydrocarbon gas that telescopes see. The authors find that without extra material falling into the inner disk, the release is small and brief and mostly happens within a fraction of an astronomical unit of the star. With inner-disk infall, carbon can be depleted and released gas can drift outward, pushing the carbon-to-oxygen ratio up to about 1.5, though later stages tend to fall back toward unity.
- **Why it matters**: It links a puzzle about carbon in meteorites with new JWST observations of disk chemistry, suggesting a hot inner disk could be where carbon is released. The text does not show how well this fits observations across many systems, and it notes that very high C/O ratios are hard to reach, especially around cool M dwarf stars, so the conclusions are tentative.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- C/O ratio: the ratio of carbon to oxygen atoms in gas or solids; it influences which molecules and planet compositions are favoured.
- Refractory: a material that resists heat and is hard to vaporise or chemically break down.
- Amorphous carbon: a disordered, solid form of carbon in interstellar dust.
- Chemisputtering: gas-driven chemical reactions that eject atoms or molecules from solid grains into the gas.
- Hydrocarbons: molecules made of carbon and hydrogen (e.g., methane, acetylene), detected warm in disks by JWST.
- Chondrites: primitive meteorites that preserve the early Solar System's composition, and they are carbon-poor compared with interstellar dust.
- Au (astronomical unit): the Earth–Sun distance, used to measure distances in disks.
- Infall: material falling onto a disk from the surrounding cloud.
- M dwarf: a small, cool, common type of star. · level: research-level

<details><summary>Original abstract</summary>

About half of the ISM carbon budget is locked in a refractory phase that is not readily released from solids and may even leave refractory residue upon thermal processing, implying solid carbon at high temperatures in disks, inconsistent with Solar System data. JWST observations of protoplanetary disks reveal abundant, warm gas phase hydrocarbons. The release of refractory carbon might explain that. Here, we investigate release of highly refractory amorphous carbon via gas--grain chemical (chemisputtering) reactions while introducing a comprehensive compositional model for planet formation studies. Solids are treated with the two-population dust model; phase changes are solved explicitly and a physical limit to the maximum diffusive flux is imposed. Without early mass infall, chemisputtering is confined to the innermost fractions of an au, producing, at most, short initial bursts of released carbon that are not observable in evolved systems. The carbon destruction front lies inward of 1 au which would over-enrich the inner Solar System in carbon. With inner disk infall, significant carbon depletion is achieved and released hydrocarbons can diffuse outward, remaining in the gas phase for longer due to the irreversible nature of the process and aiding at obtaining C/O ratios up to 1.5. However, the latest stages are typically dominated by CO, bringing the C/O back to unity. The results hint at a hot inner disk as the melting pot for carbon release explaining at the same time the Solar System chondrites' carbon depletion. A very high C/O ratio in disk as hinted at by JWST observations is challenging to achieve, especially around colder M dwarfs. A base composition more favorable to thermal destruction, inclusion of additional destruction mechanisms, or a likely more mixed makeup, would also allow colder disks to match observational constraints. (abridged)

</details>

### [Ariel: the Star-Planet Connection](https://arxiv.org/abs/2612.19346)
*Nicolas B. Cowan (McGill University)* · `astro-ph.IM` · arXiv:2612.19346v1 · relevance 0.13

- **In one sentence**: A conference review of ESA's planned Ariel mission (launch 2031), which will survey exoplanet atmospheres with transit, eclipse and phase-resolved spectroscopy, and of the stellar-astrophysics challenges and opportunities that come with it.
- **In plain words**: This paper is an overview of Ariel, a European space telescope planned to launch in 2031 to study the atmospheres of planets orbiting other stars. Ariel will watch planets pass in front of and behind their stars and record the light that gets through or comes off their atmospheres, which reveals their chemistry. The author outlines the science questions the mission aims to answer and how the stars themselves complicate and help these measurements.
- **Why it matters**: Ariel is designed to measure atmospheres of a large number of planets in one survey, which could help show how planets of different types form and evolve. The text does not give specific results, so its contribution is the mission plan and the open questions rather than new findings.
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Transit: when a planet crosses in front of its star, dimming the starlight slightly.
- Eclipse: when a planet passes behind its star, letting us measure the light it emits.
- Spectroscopy: splitting light into its colours (wavelengths) to identify which molecules are present.
- Transmission spectroscopy: studying starlight filtered through a planet's atmosphere during a transit.
- Phase-resolved observations: measuring how a planet's brightness changes as we see different sides of it over its orbit.
- Stellar activity: a star's spots and flares, which can distort measurements of the planet and must be corrected for.
- Micron: a millionth of a metre; Ariel covers 0.5 to 7.8 microns, from visible to infrared light. · level: intermediate

<details><summary>Original abstract</summary>

ESA's Ariel mission will launch in 2031 to perform a survey of exoplanet atmospheres via transit, eclipse and phase-resolved spectroscopy. With a 1-meter primary mirror and multi-band optical photometry and infrared spectroscopy spanning 0.5-7.8 micron, Ariel will perform transmission and emission spectroscopy of a large number of large exoplanets. This conference proceeding is based on an invited review talk about the Ariel mission. I outline the motivation for the mission, the sorts of scientific questions we hope to answer with Ariel, ongoing work to sharpen the science, and particular challenges and opportunities related to stellar astrophysics.

</details>

## High-energy astrophysics

### [Tidal Excitation of Gravity Modes in Binary Neutron Star Inspirals with High-Accuracy Numerical Relativity](https://arxiv.org/abs/2612.22738)
*Elias R. Most* · `gr-qc` · arXiv:2612.22738v1 · relevance 0.19

- **In one sentence**: The paper reports full numerical-relativity simulations of a binary neutron star inspiral that resolve a tidal resonance exciting a core buoyancy (g-mode) oscillation, using well-balanced canonical hydrodynamics based on the Carter–Lichnerowicz equation, with the mode amplitude matching linear theory's core g1 mode and showing sixth-order convergence.
- **In plain words**: Two neutron stars spiralling toward each other pull on each other with tides, like the Moon raising ocean tides on Earth, and that pull can set the star's interior into a slow sloshing motion. This paper simulates that process in full Einstein gravity with a numerical method designed to keep the stars in balance, and it finds the sloshing mode that linear theory predicts for the star's core. The text reports that the numerical accuracy improves at the rate expected for a high-order scheme.
- **Why it matters**: Tidal effects during the final inspiral can leave measurable imprints on the gravitational-wave signal, so a reliable simulation of how the stars' interiors respond helps check the models used to read those signals. The text does not say how large the effect is on observable waves, so its relevance to detections is something to verify in the full paper.
- **Background needed**: - Neutron stars: extremely dense stellar remnants, roughly city-sized but heavier than the Sun.
- Binary inspiral: two such stars orbiting and slowly losing energy by emitting gravitational waves, eventually merging.
- Numerical relativity: computer simulation of Einstein's general relativity, needed when gravity is very strong.
- Tides: the stretching of one body by the gravity of another; in stars this can drive internal oscillations.
- g-mode (buoyancy mode): a slow oscillation in which stratified layers rise and sink, restored by buoyancy, like waves in a stratified fluid or ocean.
- Resonance: when a forcing frequency matches a natural frequency, so the response grows strongly.
- Convergence order: how quickly numerical errors shrink as the grid is refined; sixth order means errors fall very fast with resolution.
- Linear theory: analytic approximation for small oscillations, used here as a benchmark. · level: research-level

<details><summary>Original abstract</summary>

We present the first simulations in full numerical relativity to resolve a tidal resonance of a core buoyancy ($g$) mode during binary neutron star inspiral. This is enabled by well-balanced canonical hydrodynamics based on the Carter--Lichnerowicz equation leading to thermodynamically consistent inspirals. The mode amplitude present in our simulation is consistent with the core $g_1$ mode and exhibits sixth-order convergence in good agreement with linear theory.

</details>

### [Frequency drift of fast radio bursts: radius-to-frequency mapping in curvature radiation and inverse Compton scattering](https://arxiv.org/abs/2612.21378)
*H. Tong* · `astro-ph.HE` · arXiv:2612.21378v1 · relevance 0.18

- **In one sentence**: A theoretical study deriving the power-law index β relating the frequency drift rate of fast radio bursts to their frequency, for curvature radiation and coherent inverse Compton scattering, under a fixed line-of-sight and a single-field-line viewing geometry.
- **In plain words**: Fast radio bursts are very brief, very bright flashes of radio waves from distant space, and their pitch often shifts over time. This paper treats that drift as a map: if the radio frequency tracks the distance from the source where it is emitted, the shape of the drift says something about the source's geometry and the behaviour of the emitting particles. The authors work out, in closed form, how the drift rate should scale with frequency under two emission models and two viewing setups.
- **Why it matters**: Drift measurements are one of the few observables that could help tell emission mechanisms and geometries apart, so the closed-form scalings give observers a concrete test. The text reports that a single field line matches the observed index of roughly 2 to 2.5 for a certain range of profile exponents, but it does not show how strongly this discriminates between models, and the link to specific observed bursts is not established in the given text.
- **Background needed**: - Fast radio bursts (FRBs): millisecond-long radio flashes from outside our galaxy, origin still debated.
- Frequency drift: the rate at which the burst's dominant radio frequency changes over time.
- Curvature radiation: radiation emitted by charged particles following curved magnetic field lines in a strong magnetic field.
- Inverse Compton scattering: a process where fast electrons boost low-energy photons to higher energy; here 'coherent' means the emitted waves add together.
- Lorentz factor (gamma): a measure of how close a particle's speed is to light speed.
- Power-law index: an exponent describing how one quantity scales with another (e.g. drift rate ∝ frequency to the power β).
- Field line: an imagined line tracing the direction of a magnetic field. · level: research-level

<details><summary>Original abstract</summary>

Frequency drifts of fast radio bursts can be read as a radius-to-frequency mapping. For curvature radiation with a constant Lorentz factor the drift is purely geometric: $\nu\propto r^{-1}$ at a fixed line of sight and $\nu\propto r^{-1/2}$ along a field line, so that $\dot\nu\propto\nu^{\beta}$ with $\beta=2$ and 3. For coherent inverse Compton scattering the drift instead measures the radial profile of the Lorentz factor $\gamma\propto[1+(r/R_{\rm scale})^{s}]^{-1}$. We derive $\beta$ in closed form for two viewing geometries: a fixed line of sight is too shallow, whereas a single field line reproduces the observed $\beta\simeq2$--$2.5$ for $7/6\lesssim s\lesssim3/2$ and predicts a brief upward drift near the turning point. If the seed frequency decays as $\nu_0\propto[1+(t/t_{\rm scale})^{p}]^{-1}$, the exponent depends only on $2s+p$ (fixed line of sight) or $2s-1+p$ (along a field line), and a constant $\gamma$ with $p=1$ or 3 again gives $\beta=2$; the exponent alone then cannot separate a cooling bunch from a damping seed.

</details>

## Stars and the Sun

### [The formation of dense stellar clusters in the VESTRAL star-by-star cosmological simulations of early Universe galaxies](https://arxiv.org/abs/2612.19245)
*Dylan Nelson, Annalisa Pillepich, Matthew C. Smith et al.* · `astro-ph.GA` · arXiv:2612.19245v1 · relevance 0.18

- **In one sentence**: Using new star-by-star cosmological simulations (VESTRAL), this paper examines how dense star clusters form in early galaxies during the first billion years and how their formation efficiency depends on galaxy properties and cluster age.
- **In plain words**: This study uses computer simulations to recreate galaxies from the early universe, when the cosmos was under about a billion years old, and tracks individual stars inside them. It asks how tightly packed groups of stars, called star clusters, form in these galaxies and what conditions favour them. The authors report that such clusters form thousands of times in their simulated galaxies, that they form quickly and are often compact, and that the fraction of gas turned into clusters depends on galaxy properties and cluster age.
- **Why it matters**: Recent JWST telescope observations can now see compact star-forming regions in galaxies at high redshift, and this work offers a detailed physical model to compare with them. The text does not show how well the simulations match those observations beyond saying the cluster efficiency trend with age is qualitatively consistent, so the broader significance is still to be judged.
- **Background needed**: - Redshift (z): a measure of how far back in time we look; z > 6 means the universe was less than about a billion years old.
- Star cluster: a group of stars born together and bound by gravity.
- Cosmological hydrodynamical simulation: a computer model of gas, gravity and star formation across cosmic time.
- Star-by-star: each star is modelled individually, rather than as an averaged population.
- Initial mass function (IMF): the distribution of stellar masses at birth.
- Feedback: energy and matter released by stars (e.g. radiation, supernovae) that push back on surrounding gas.
- Star cluster formation efficiency (CFE): the fraction of star formation that ends up in bound clusters.
- Half-mass radius: the radius containing half a cluster's stars; a measure of compactness.
- Parsec (pc): about 3.26 light-years. · level: research-level

<details><summary>Original abstract</summary>

We investigate the formation of dense star clusters in the first billion years of cosmic time using the new VESTRAL simulations: high-resolution, star-by-star cosmological hydrodynamical realizations of high-redshift galaxies. We link galaxy-scale gas assembly to parsec-scale, discrete, IMF-sampled star formation and feedback, and connect to recent JWST observations that can now resolve compact star-forming structures on the scales of parsecs to tens of parsecs at z > 6. Our simulated galaxies naturally form thousands of dense star clusters from 5.5 < z < 14. We focus on stellar clusters with masses from ~100 Msun to ~10^5 Msun, and half-mass radii ranging from 0.05 - 20 pc. Our star-by-star evolutionary models result in remnant populations of white dwarfs, neutron stars, and black holes up to ~80 Msun. Star cluster formation is highly stochastic in time, and preferentially occurs in extreme, high-pressure environments generated by mergers, inflows, turbulence, and rapid gas compression. Their formation is rapid, with mean age spreads of only ~100 kyr, accompanied by prompt and complete gas expulsion. Our star clusters tend to be long-lived and survive on > 100 Myr timescales, due in part to unresolved internal dynamical relaxation as a result of our softened gravity. Nonetheless, we demonstrate that the star cluster formation efficiency (CFE) is connected to (time-dependent) galactic properties including mass, with a possible non-monotonic dependence on star formation rate surface density. CFE also decreases with cluster age, in qualitative agreement with observations. Overall, by resolving the collapse of gas to ~0.1 pc scales, as well as the interactions of individual stars with their surrounding ISM, our simulations highlight the extraordinarily clustered and compact nature of high-redshift star formation.

</details>

### [Tertiary stars of dormant black hole binaries discovered by Gaia](https://arxiv.org/abs/2612.22684)
*Ataru Tanikawa, Takato Tokuno* · `astro-ph.SR` · arXiv:2612.22684v1 · relevance 0.16

- **In one sentence**: The paper searches for distant third stars gravitationally bound to Gaia-discovered dormant black hole binaries, reports one promising tertiary candidate around Gaia BH7, and compares the observed tertiary fraction with simulated populations to test whether these binaries formed in star clusters.
- **In plain words**: Astronomers have found 26 pairs where a dead, invisible black hole orbits a normal star, spotted through the star's wobble measured by the Gaia space telescope. This paper looks for a third star bound to these pairs and finds one promising candidate around one system, called Gaia BH7, plus a less likely one around Gaia BH14. The observed share of such systems with a third star is somewhat lower than what computer simulations predict, which the authors read as support for these pairs forming inside crowded star clusters.
- **Why it matters**: Knowing how black holes end up in tight pairs is a basic question about how stars and their remnants evolve, and the third-star count is one clue about whether they were assembled in dense clusters. The authors say the conclusion will get firmer with Gaia's later data releases or other astrometric measurements, because longer observation baselines sharpen position measurements; the text does not go further than that.
- **Background needed**: - Gaia: an ESA space telescope that measures precise positions and motions of stars; "Gaia BHs" are black holes identified through how their companion stars move.
- Dormant black hole binary: a black hole in orbit with an ordinary star, not actively pulling in gas, so it is detected indirectly through the star's motion.
- Tertiary star: a third star gravitationally bound to the pair, orbiting the pair from a wider distance.
- Dynamical capture: pairs forming by chance encounters in dense star clusters, rather than evolving together from birth.
- Astrometry: measuring star positions very precisely over time; longer observing periods make orbital motion easier to detect.
- Tertiary fraction: the share of systems that have a third star; here reported as 5–10% observed versus 10–20% in simulations. · level: research-level

<details><summary>Original abstract</summary>

The Gaia mission and its follow-up observations have discovered $26$ dormant black holes (BHs) in binary systems, also known as ``Gaia BHs''. Gaia BHs may form via dynamical capture in star clusters and host bound tertiary stars. We search for tertiary companions gravitationally bound to Gaia BHs and find a promising tertiary candidate around Gaia BH7 with a Gaia source ID of 1107730515848486016. Although Gaia BH14 is less likely than Gaia BH7 to have a tertiary star, we retain it in our candidate list. We compare these candidates with tertiary companions in simulated Gaia BH-like binaries and find that their properties are broadly consistent, although the observed fraction of Gaia BHs with tertiary stars ($5$ -- $10$ \%) is slightly lower than that in our simulations ($10$ -- $20$ \%). This supports the formation of Gaia BHs within star clusters. This argument will become more robust with Gaia DR5 or astrometric observations from other facilities, as astrometric precision improves with a longer baseline.

</details>

## Chemical physics

### [A simple and interpretable parameterization route to more accurate density functionals](https://arxiv.org/abs/2612.20725)
*Giuseppe M. J. Barca, Albert Thie* · `physics.chem-ph` · arXiv:2612.20725v1 · relevance 0.20

- **In one sentence**: A density functional correction built from overlapping atomic density partitions, expanded over atoms, atom pairs and atom triples and fitted under exact constraints, improves the hybrid functional ωB97M-V on the GMTKN55 benchmark (λB97M-V), with gains mostly from element-pair bond-like terms.
- **In plain words**: Computer models that predict how atoms bond and react rely on an approximation called a density functional. This paper takes one of the best existing versions and adds a simple, interpretable correction term with a small set of element-specific numbers. On a standard test suite of chemical reactions and properties, the average error drops from 3.239 to 2.389 kcal/mol, and the authors report that most of the gain comes from corrections tied to pairs of bonded elements.
- **Why it matters**: Reducing systematic errors in a widely used method matters for chemists who depend on these calculations, and the approach is designed to stay interpretable rather than a black box. The text reports that the gain holds under stricter rules meant to avoid training on molecules that appear in the test set, though it does not show how well the correction transfers to chemistry outside the benchmark.
- **Background needed**: - Density functional theory (DFT): a standard quantum-chemistry method that predicts molecular energies from the electron density instead of the full wavefunction.
- Hybrid functional: a DFT approximation that mixes in a share of exact-exchange energy; ωB97M-V is a highly ranked example.
- Error in kcal/mol: an energy unit (about 4.2 kJ/mol); smaller values mean more accurate predictions.
- GMTKN55: a benchmark collection of 55 test sets covering main-group chemistry; WTMAD-2 is its weighted average error.
- Atomic partition of the electron density: splitting the total electron density into overlapping contributions centred on each atom, so terms can be assigned to atoms, pairs and triples.
- Fitting under exact constraints: adjusting the correction's coefficients while enforcing known physical rules.
- Self-consistent application: the correction is included in the calculation itself, not just added afterward.
- Overfitting risk: a correction can look good on a benchmark it was trained on; the paper's stricter training-set rules are meant to test this. · level: research-level

<details><summary>Original abstract</summary>

Density functional theory underpins much of computational chemistry, yet even the best hybrid functionals err systematically for recurring chemical environments. Here we show that a density functional correction expanded over atoms, atom pairs and atom triples, built on a partition of the electron density into overlapping atomic contributions, removes about a quarter of the error of one of the most accurate hybrid functionals. Linear in its element-specific coefficients, the functional correction is fitted under exact constraints and applied self-consistently. Applied to {\omega}B97M-V, the resulting {\lambda}B97M-V density functional lowers the GMTKN55 weighted mean absolute deviation (WTMAD-2) from 3.239 to 2.389 kcal/mol, to 2.393 kcal/mol when no training reaction reuses a polyatomic GMTKN55 molecule, and to 2.519 kcal/mol under the stricter fragment-level rule of the machine-learned functional Skala, which reaches 2.813 kcal/mol. The gain is carried mainly by element-pair terms that act as bond corrections, while bond lengths, dipole moments and polarizabilities stay close to those of the parent functional.

</details>

### [From electrofreezing to quantum destabilization of MB-pol water under electric fields](https://arxiv.org/abs/2612.21819)
*Richa Rashmi, Gaetano Denaro, Ethan F. Bull-Vulpe et al.* · `physics.chem-ph` · arXiv:2612.21819v1 · relevance 0.15

- **In one sentence**: A finite-field extension of the MB-pol water potential, run with classical and quantum-nuclei molecular dynamics (PIMD, plus RPMD for approximate quantum dynamics), maps how static electric fields order bulk water, arrest its hydrogen-bond dynamics, and destabilize the simulations at field strengths near reported field-emitter ionization thresholds.
- **In plain words**: This study asks what happens to liquid water when it is placed in a very strong electric field, the kind that can pull apart or reorganize its molecules. Using computer simulations with a detailed water model, the authors find that the field lines up the water molecules, pushes them toward ice-like arrangements, and slows down how hydrogen bonds break and reform. When nuclear quantum effects are included, the simulated water becomes unstable at lower fields (about 0.4 to 0.5 V/Å) than with classical nuclei (about 0.9 V/Å).
- **Why it matters**: The results suggest that quantum effects of light nuclei such as hydrogen can shift where a strongly field-driven water model fails, and the authors link that failure point to field strengths seen in field-emitter experiments. The connection to proton transfer and dissociation is only suggested by the authors; the model itself does not describe dissociation, so this is a hypothesis to test rather than an established result.
- **Background needed**: - Hydrogen bond: a weak attraction between a hydrogen atom on one water molecule and an oxygen on a neighbor; these bonds constantly break and re-form in liquid water.
- Molecular dynamics (MD): simulating how atoms move over time using forces from a model of interactions.
- Path-integral MD (PIMD): a way to include quantum behavior of atomic nuclei, which are slightly "smeared out" rather than point-like, by representing each nucleus as a ring of linked copies.
- Ring-polymer MD (RPMD): an approximate method for estimating quantum dynamics, such as time-dependent behavior, using the same ring-of-copies idea.
- MB-pol: a highly accurate model of water interactions fitted to quantum-chemistry data.
- Finite-field: a uniform external electric field applied across the simulation box.
- Ice-like order: local arrangements of water molecules resembling those in crystalline ice; "six-membered rings" are the hexagonal ring patterns of hydrogen bonds found in ice.
- Ionization threshold: the field strength at which electrons are torn from molecules; field-emitter experiments measure such thresholds using sharp metal tips.
- Ferroelectric glassy water: a previously proposed disordered, aligned state of water from earlier ab initio simulations at a lower field. · level: research-level

<details><summary>Original abstract</summary>

The response of liquid water to intense electric fields couples molecular polarization, cooperative hydrogen-bond (HB) reorganization, and proton transfer. Here, we develop a finite-field implementation of MB-pol to investigate bulk water using classical molecular dynamics (MD) and path-integral molecular dynamics (PIMD), supplemented by ring-polymer molecular dynamics (RPMD) for approximate quantum dynamics. A static homogeneous field progressively aligns the molecular dipoles and enhances their magnitudes, promotes tetrahedral and six-membered-ring order, suppresses HB exchange and translational motion, and produces persistent orientational correlations. At 0.3 V/A, no sustained translational diffusion is resolved over the analyzed time interval, and orientational and HB correlations become long-lived. Analysis of the oxygen structure factor, local environments, crystalline-cluster connectivity, and HB-ring topology reveals extensive, connected ice-like local order in PIMD simulations at 0.4 V/A, consistent with partial crystallization, with nearly 90% of molecules in ice-like environments and \sim93% of HB rings being six-membered. This state differs from the amorphous ferroelectric glassy water (f-GW) state previously obtained from ab initio molecular dynamics simulations at 0.15 V/A, showing that field-induced arrest can lead to distinct microscopic structures. MB-pol simulations including quantum fluctuations lose stability between 0.4 and 0.5 V/A, compared with approximately 0.9 V/A with classical nuclei. Although MB-pol does not describe molecular dissociation, its PIMD trajectories lose stability at field strengths close to the ionization thresholds reported in field-emitter experiments. This proximity, together with the observed enhancement of proton-sharing fluctuations, suggests that the loss of stability may signal the approach to a dissociative regime.

</details>

## Materials science

### [AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science](https://arxiv.org/abs/2612.19557)
*Bin Shao, Xinyue Zhang, Huan Li et al.* · `cs.AI` · arXiv:2612.19557v1 · relevance 0.15

- **In one sentence**: AIMS-Matter is an LLM-driven agent that plans and runs first-principles (DFT-style) materials calculations through specialized tools for structure building, input preparation, cluster job management, and result analysis, demonstrated on bulk silicon bands, H adsorption on Pt(111), and silicon phonons/lattice thermal conductivity.
- **In plain words**: Scientists who simulate materials on computers often spend much of their time on routine setup: building atomic models, writing input files, submitting jobs to a computing cluster, and sorting the results. This paper describes an AI assistant that takes plain-language requests, plans the steps, and runs them through a set of software tools, while the researcher still chooses the physical model. The authors show it on three examples: electronic band structure of silicon, a hydrogen atom sitting on a platinum surface, and vibrations and heat conduction in silicon.
- **Why it matters**: Simulation workflows are a major bottleneck in computational materials research, and a tool that makes them reproducible and traceable could be useful infrastructure. The text does not report benchmarks of accuracy, time saved, or user studies, so its practical value beyond the three demonstrations is not yet shown.
- **Background needed**: - First-principles calculations: computer simulations that predict material properties from quantum mechanics alone, without fitted experimental parameters.
- Band structure: how electron energy levels vary with momentum in a crystal; it determines whether a material conducts electricity.
- Adsorption on a surface (e.g., hydrogen on Pt(111)): how atoms or molecules bind to a metal's crystal face, relevant to catalysis.
- Phonons and lattice thermal conductivity: quantized lattice vibrations and how well they carry heat through a solid.
- Large language model (LLM) agent: an AI system that interprets instructions and calls external software tools in sequence.
- Compute cluster: shared group of computers that runs large jobs queued by users. · level: intermediate

<details><summary>Original abstract</summary>

We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools for first-principles calculations, AIMS-Matter aims to serve as computational infrastructure for materials research.

</details>

### [Evaluation of first-principles Hubbard and Hund corrected DFT for defect formation energies in non-magnetic transition metal oxides](https://arxiv.org/abs/2612.22082)
*Daniel S. Lambert, David D. O'Regan* · `cond-mat.mtrl-sci` · arXiv:2612.22082v1 · relevance 0.14

- **In one sentence**: This paper tests whether DFT+U+J corrections, with Hubbard U and Hund J parameters from linear response, can reliably predict point-defect formation energies and transition levels in non-magnetic oxides ZrO2, HfO2 and TiO2, and how to handle U and J values that vary between chemical environments of the same atom.
- **In plain words**: Computer simulations of materials often need to predict how imperfections, such as missing or extra atoms, form inside a solid oxide. This paper checks whether a cheaper corrected version of standard simulation methods can do this reliably for zirconium, hafnium and titanium dioxides. The authors found that three practical ways of setting the correction values for zirconia and hafnia gave reasonable results, while the default simple approach gave physically implausible energies; for titania, the energies were reasonable but the way electrons localise around defects did not match the most trusted reference results.
- **Why it matters**: Defect energies control properties such as electronic behaviour and charge trapping in oxide materials, and a cheaper method that works would let researchers screen more systems. The text does not establish how widely the proposed fixes transfer beyond these three oxides, and the remaining mismatch for TiO2 is an explicit limitation.
- **Background needed**: - DFT (density functional theory): a standard quantum-mechanical computer method for estimating the energy and electron behaviour of materials.
- Point defect: a single atom missing, extra, or swapped in a crystal; its formation energy indicates how easily it forms.
- DFT+U(+J): an add-on correction that penalises electrons crowded in specific atomic orbitals, with U (Hubbard) and J (Hund) as strength parameters, often set by a "linear response" calculation.
- Hybrid functionals: more accurate but much more expensive alternatives to standard DFT, which the paper seeks to approximate cheaply.
- Transition level: the electron-count change at which a defect switches charge state; it affects how the defect behaves electronically.
- Localisation: whether an extra electron stays concentrated on one atom or spreads out over the crystal. · level: research-level

<details><summary>Original abstract</summary>

Recent advances have shown that first-principles DFT+U techniques, such as DFT+U+J with parameters from linear response, are capable of high bandgap accuracy in transition metal oxides at a fraction of the computational cost of hybrid functionals. Extending the use of these functionals to defect calculations could save computational resources, but there is limited knowledge on whether such techniques are capable of reliably modelling defect energies. Furthermore, the use of separate U and J values for the same atomic species in different chemical environments, within the same system, can introduce significant errors into formation energy calculations. In this work, for ZrO2, HfO2, and TiO2, we compare calculated defect properties for PBE, DFT+U+J, and prior results from the literature. For ZrO2 and HfO2, we identify three different practical methods that address the environment-dependent U and J value problem acceptably well, unlike the default na\"ive approach that yields unphysical defect formation energies. Our proposed techniques all yield formation energies, transition levels and defect concentration predictions that, while not identical to each other, are qualitatively in line with literature values. In TiO2, the formation energies are reasonably accurate, yet the localisation behaviour differs from that of the most reliable literature comparators, indicating a remaining difficulty for DFT+U+J with shallow defect levels.

</details>

## Soft matter and polymers

### [Quantification of elastic anisotropy for differentiating myoblasts based on nematic liquid crystal modeling](https://arxiv.org/abs/2612.21698)
*Tomoharu Takaki, Takaaki Nara, Hiroki Miyazako* · `physics.bio-ph` · arXiv:2612.21698v1 · relevance 0.15

- **In one sentence**: The paper estimates how the elastic anisotropy (direction-dependent stiffness toward splay versus bend deformation) of myoblasts changes during differentiation, by fitting cell alignment data around a topological defect to a nematic liquid crystal model.
- **In plain words**: Muscle precursor cells (myoblasts) line up in patterns that look like the molecules in a liquid crystal, and the way they bend and twist depends on how stiff they are in different directions. This study asks whether that directional stiffness changes as the cells mature into muscle cells. The authors measured how cells align around a point where the pattern is disordered, fitted a model to those measurements, and found that the directional stiffness dropped after differentiation.
- **Why it matters**: It offers a quantitative way to put a number on how cell alignment is mechanically controlled during tissue development, which matters for understanding how muscle tissue forms. The authors link the drop to the lengthening of actin filaments, the cell's internal scaffolding, but the text does not test that link directly, so it remains a suggested explanation.
- **Background needed**: - Nematic liquid crystal: a state where rod-like units align along a common direction, with no polarity; used here as a model for aligned cells.
- Topological defect: a point in an aligned pattern where the direction of alignment is undefined or spins around, like a whirl.
- Splay and bend: two ways a pattern of lines can deform. Splay spreads lines apart from a point; bend curves them.
- Elastic anisotropy: the difference in stiffness between these deformation types. A lower value here means bend is comparatively favored.
- Myoblast differentiation: the process by which muscle precursor cells mature and elongate.
- Actin filaments: protein fibers forming the cell's internal skeleton (cytoskeleton); their growth and length can change mechanical properties. · level: research-level

<details><summary>Original abstract</summary>

In the field of active nematics, significant attention has recently been focused on modeling myoblast alignment as nematic liquid crystals, where the nematic alignment is determined by elastic anisotropy based on splay and bend deformations. Although existing studies assumed constant elastic anisotropy, the elastic anisotropy of myoblasts may vary as they elongate during differentiation, similar to the case of the polymerization of actin filaments. Here, we quantify the elastic anisotropy of myoblasts during differentiation by fitting experimental data on cell alignment around a topological defect to a theoretical model. We observed a difference in cell alignment around a topological defect before and after differentiation. Furthermore, our results reveal a statistically significant decrease in elastic anisotropy, indicating that cell populations change toward favoring bend deformation as differentiation progresses. Our findings suggest that the decrease in elastic anisotropy during myoblast differentiation is consistent with an actin filament system, considering the elongation of cytoskeletal filaments.

</details>

### [Twist Redistribution and Mechanical Work Driven by Traveling Growth in a Pre-Twisted Self-Oscillating Gel](https://arxiv.org/abs/2612.22590)
*Shunsuke Kobayashi, Go Taguma, Yuhei Yamada et al.* · `cond-mat.soft` · arXiv:2612.22590v1 · relevance 0.12

- **In one sentence**: A continuum model with one-way coupling between a reaction-diffusion chemical wave and growth mechanics shows how a pre-twisted Belousov-Zhabotinsky gel redistributes twist as a swelling wave travels, when swelling reverses the local twist response, and how the torque-rotation cycle can yield net mechanical work.
- **In plain words**: Some soft gels can swell and shrink on their own when a chemical reaction wave passes through them. This paper studies a gel that is already twisted, asking how the twist is shared out along the gel as the wave travels and whether the motion can do useful mechanical work. The authors used computer simulations and a simplified equation, and report that the gel's motion can trace a loop of torque and rotation that yields net work over each cycle.
- **Why it matters**: It suggests that the shape and pre-strain of a responsive material, not only the material itself, can be tuned to turn local swelling into directional rotation and work, which is relevant to designing soft actuators. The text does not show a demonstrated device, and the claims rest on a minimal model compared qualitatively with experiments.
- **Background needed**: - Belousov-Zhabotinsky (BZ) gel: a polymer gel containing a chemical reaction that oscillates, producing waves that cause the gel to swell and shrink periodically.
- Chemical wave / reaction-diffusion: a pattern where a reaction and the spread of chemicals move as a travelling front.
- Pre-twisting / pre-strain: the gel is deformed in advance, so its later swelling changes its internal stresses.
- Torsion and torsional rigidity: resistance of an object to being twisted; torque is the twisting force and rotation is the angle turned.
- Finite element simulation: a numerical method that splits a shape into small pieces to compute how it deforms.
- One-way coupling: the chemistry affects the mechanics, but the mechanics does not feed back into the chemistry.
- Torque-rotation loop: plotting torque against rotation over a cycle; the enclosed area corresponds to the net work done. · level: research-level

<details><summary>Original abstract</summary>

Belousov--Zhabotinsky (BZ) gels are self-oscillating materials in which chemical waves drive the propagation of swollen regions. Pre-twisting allows this traveling swelling to generate local oscillatory rotation, but how twist is redistributed and whether the motion can produce net mechanical work remain unclear. Here, we address these questions using a minimal continuum model of a pre-twisted BZ gel. Finite element simulations with one-way coupling between a reaction--diffusion model and growth mechanics qualitatively reproduce the experimentally observed twist redistribution as a chemical wave travels along the gel. It also shows that swelling-induced softening can reverse the local twist response. A reduced analytical model yields a criterion for this reversal based on the competing effects of swelling-induced expansion and softening on torsional rigidity: swollen regions gain twist when softening dominates and lose twist when expansion dominates. Under the prescribed loading, torque depends primarily on local swelling, whereas rotation depends on the spatial distribution of swelling. These distinct responses produce a torque--rotation loop, enabling net mechanical work extraction over each cycle. These findings suggest that pre-strain, structural design, and boundary conditions can convert local isotropic material responses into directional motion and mechanical work, providing additional design freedom for soft actuators alongside the choice of responsive materials.

</details>

## AI for chemistry and materials

### [An LLM Agentic Workflow for Building Martini 3 Coarse-Grained Models of Small and Drug-Like Molecules](https://arxiv.org/abs/2612.19282)
*Hao Jiang* · `physics.chem-ph` · arXiv:2612.19282v1 · relevance 0.30

- **In one sentence**: An LLM-agent workflow, bounded by a deterministic harness, that chooses Martini 3 coarse-grained bead mappings and bead types for small and drug-like molecules and fits their bonded parameters to all-atom trajectories.
- **In plain words**: Simulating large molecular systems is faster if each molecule is drawn as a simplified model made of a few larger "beads" instead of every atom. Building these simplified models normally takes an experienced chemist's judgment about which atoms to group and what kind of bead each group should be. This paper tests a setup where AI language models make those decisions, guided by published models and a fixed set of computational steps, and reports that it produced usable models for molecules up to about 40 heavy (non-hydrogen) atoms.
- **Why it matters**: Automating a step that currently depends on expert judgment could make it cheaper and more repeatable to prepare models for drug-like molecules, and the reported consistency across different LLMs and repeated runs is the main point of interest. The text does not show how the models perform in downstream simulations, so the practical value beyond topology generation is unclear.
- **Background needed**: - Coarse-grained model: a simplified molecular representation where several atoms are merged into one "bead."
- Martini 3: a widely used coarse-grained force field (a set of rules and parameters for how beads interact).
- Mapping: deciding which atoms go into which bead.
- Bead typing: assigning each bead an interaction category from a fixed list.
- Bonded parameters: values describing bond lengths, angles and twists between beads, fitted here to all-atom simulation data.
- LLM agent: a language model that takes multi-step actions, here constrained by a deterministic code harness.
- Heavy atoms: non-hydrogen atoms, used as a rough measure of molecule size. · level: research-level
- Matched keywords: molecule, molecular, force field

<details><summary>Original abstract</summary>

Parameterization of a coarse-grained molecular model, for example with the Martini 3 force field, requires two chemistry decisions: grouping atoms into beads and assigning each bead an interaction type. Both tasks often rely on the judgment of an experienced computational chemist. Here, an agentic workflow is developed in which large language model (LLM) agents make these chemistry decisions, as a chemist would: they choose among candidate mappings proposed from published Martini 3 models and assign bead types from the evidence of those models following the Martini 3 guidelines. A deterministic harness is designed to supply mapping and typing evidence to the LLM agents and to fit the bonded parameters to reference structures from all-atom simulation trajectories. The workflow is tested on small and drug-like molecules, and the agents, bounded by the harness, are found to reliably produce topologies for molecules with up to 40 heavy atoms. Different LLMs, and repeated runs of the same LLM, yield the same mapping for nearly all molecules tested and the same bead type for about 93\% of the beads. At a cost of about one to three cents per molecule, the workflow offers a practical route to build Martini 3 models for small and drug-like molecules.

</details>

### [CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials](https://arxiv.org/abs/2612.20583)
*Yanjie Li, Jian Xu, Shiming Xiang et al.* · `cs.LG` · arXiv:2612.20583v1 · relevance 0.26

- **In one sentence**: CatalytOne is a graph-text multimodal large language model that handles both predicting catalytic material properties and generating CIF crystal structure files from target properties, using a shared representation and a two-stage training approach (supervised fine-tuning, then GRPO with a multi-objective reward).
- **In plain words**: The paper addresses a common split in materials discovery: one AI model suggests new material structures while a separate model judges how well they would work, and these two can disagree. The authors propose a single AI model that both predicts a catalyst's properties and designs structures from desired properties. They report that it performs strongly on both tasks, according to the summary.
- **Why it matters**: Catalysts matter for energy and chemical manufacturing, so tools that design and evaluate candidates within one consistent model could make search more reliable. The abstract gives no quantitative results or comparisons, so the strength of the claim is hard to judge from this text alone.
- **Background needed**: - Catalyst: a material that speeds up a chemical reaction without being used up.
- Property prediction: estimating a material's behavior from its structure.
- Inverse design: starting from a desired property and generating a structure that should have it.
- CIF (Crystallographic Information File): a standard text format describing a crystal's atoms and geometry.
- Graph-text multimodal model: a language model that also reads structures represented as graphs (atoms as nodes, bonds as links).
- Distribution shift: when the data a model sees differs from the data it was tested or used on, reducing reliability.
- GRPO (Group Relative Policy Optimization): a reinforcement-learning method that tunes a model by comparing groups of its own outputs against a reward score.
- Physical plausibility: whether a generated structure obeys basic chemical and geometric rules. · level: research-level
- Matched keywords: materials discovery

<details><summary>Original abstract</summary>

Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties within a shared representation space. In the second stage, Group Relative Policy Optimization (GRPO) is introduced together with a multi-objective reward function that accounts for factors such as the physical plausibility of generated CIFs, thereby improving structural quality. Experimental results demonstrate that CatalytOne achieves strong performance on both property prediction and inverse design tasks.

</details>

## Biochemistry

### [Targeting the methionine cycle to inhibit Hepatitis B virus replication](https://www.biorxiv.org/content/10.64898/2026.12.14.773633v1)
*Shi, X.; Pilley, S. E.; Esparza, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.14.773633 v1 · relevance 0.10

- **In one sentence**: In HBV-replicating HepG2-derived UP7-4 cells, the MAT2A inhibitor AG-270 and methionine restriction both reduced HBV DNA, pregenomic RNA and HBeAg, with metabolomics pointing to purine and phosphatidylcholine precursors as affected resources.
- **In plain words**: Chronic hepatitis B is a long-term liver infection that current drugs suppress but rarely cure. This study asked whether the virus depends on the cell's methionine metabolism, a pathway that makes the chemical SAM, and whether blocking it could slow the virus. In cultured liver cells, a drug that blocks the enzyme MAT2A and simply limiting methionine both reduced viral DNA, viral RNA and a viral marker protein, at doses that did not stop the cells from dividing.
- **Background needed**: - Hepatitis B (HBV) is a virus that infects liver cells and can persist for years; about 254 million people are chronically infected, per the text.
- Current nucleos(t)ide analogs act on the virus directly and suppress replication but usually do not clear infection.
- Viruses often take over host metabolism to get building blocks for copying themselves.
- Methionine is an amino acid; the enzyme MAT2A turns it into SAM (S-adenosylmethionine), a molecule used in many cell chemical reactions.
- HBx, a viral protein, raises MAT2A expression.
- Purine nucleotides are the building blocks of DNA and RNA; phosphatidylcholine is a major membrane lipid.
- UP7-4 is a HepG2-derived liver cell line that replicates HBV; AG-270 is the MAT2A inhibitor used. · level: research-level

<details><summary>Original abstract</summary>

Chronic Hepatitis B virus infection affects approximately 254 million individuals worldwide. Current treatments using nucleos(t)ide analogs are efficient in inhibiting viral replication, however these treatments are not effective against most cases of chronic infection. An alternative approach could be to target metabolism, as viruses rewire host metabolism to obtain nucleotides, amino acids and lipids required for replication. One potential metabolic target is the methionine cycle. The hepatitis B virus X protein (HBx) induces expression of MAT2A , the enzyme that converts methionine to SAM, suggesting that HBV upregulates methionine metabolism during infection, but it is not known whether this represents a targetable vulnerability. To directly test this, we used two approaches: 1. Inhibiting the conversion of methionine to SAM using the small-molecule MAT2A inhibitor AG-270; and 2. Methionine restriction. In UP7-4 cells (HBV replicating derivative from HepG2), AG-270 reduced the labeled SAM levels in a dose-dependent manner while maintaining methionine levels, suggesting on-target inhibition. Metabolomic profiling showed changes beyond SAM: hypoxanthine and inosine levels were reduced the most, whereas glycerophospholipid metabolism was the only pathway increased at both doses, with accumulation of CDP-choline and phosphoethanolamine. AG-270 reduced intracellular HBV DNA, preC/pgRNA, and HBeAg at concentrations that did not impair cell proliferation, and methionine restriction phenocopied these effects. Our findings reveal methionine metabolism as a requirement for HBV replication and suggest that MAT2A inhibition limits two resources the virus depends on, purine nucleotides and phosphatidylcholine synthesis. Because MAT2A inhibitors are already in clinical testing, targeting host methionine metabolism represents a potential therapeutic strategy against HBV.

</details>

### [Structural basis of a two-enzyme handoff during completion of target-primed reverse transcription](https://www.biorxiv.org/content/10.64898/2026.12.11.773296v1)
*Goswami, H. N.; Shneider, D. W.; Thawani, A.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.11.773296 v1 · relevance 0.06

- **In one sentence**: Cryo-EM and biochemical reconstitution of the R2 non-LTR retrotransposon show how a second copy of the same enzyme is recruited to cleave the opposite DNA strand and then switch to a polymerase state to complete target-primed reverse transcription.
- **In plain words**: Some mobile DNA elements copy themselves into new spots in a genome by using an RNA template to write DNA directly at the insertion site. This paper studies the R2 element and asks how the process is finished, since the first DNA strand has to be completed while the partly inserted product is kept intact. The authors report structures suggesting that one enzyme stays attached while a second copy is brought in, cuts the other DNA strand, and then reshapes itself to make the new DNA strand.
- **Why it matters**: The text presents this as resolving a long-standing question about how retrotransposons complete insertion, which is of interest to people studying genome mobility and the enzymes involved. Its broader significance beyond this element is not established in the text, so readers should treat the wider claims as the authors' framing.
- **Background needed**: - Retrotransposons are mobile DNA elements that copy themselves into new genome locations.
- Non-LTR retrotransposons like R2 insert via "target-primed reverse transcription" (TPRT): an RNA template is copied into DNA at the target site.
- Reverse transcriptase is an enzyme that makes DNA from an RNA template; a nuclease cuts DNA strands.
- Cryo-EM is a method that images frozen molecules at near-atomic detail, giving 3D structures.
- The R2 enzyme is a multifunctional protein carrying both nuclease and polymerase activities.
- "Biochemical reconstitution" means rebuilding the process from purified parts in a test tube to confirm which parts do what. · level: research-level

<details><summary>Original abstract</summary>

Genome insertion by non-LTR retrotransposons requires conversion of an RNA-templated first-strand intermediate into a completed double-stranded DNA insertion while preserving the partially integrated product, but how this transition is achieved has remained unresolved. Here, using the R2 retrotransposon, we capture the structural pathway that completes TPRT and reveal an asymmetric two-enzyme handoff. Cryo-EM structures show that the initiating R2 enzyme remains anchored to the first-strand cDNA, while remodeling of the bound 3' UTR RNA exposes a surface that recruits a second R2 enzyme to the opposite side of the target DNA. The recruited enzyme first provides the nuclease active site for opposite-strand cleavage, with inter-enzyme geometry specifying the cleavage position. Following cleavage, the recruited enzyme undergoes a large-scale reorganization that repositions its reverse-transcriptase domain for complementary-strand synthesis. Biochemical reconstitution further shows that R2 retrotransposon itself provides the polymerase activity and that processing of the post-cleavage intermediate licenses entry into the synthesis state. Together, these findings resolve a long-standing problem in retrotransposon biology by defining the structural mechanism of TPRT completion. They further reveal how a compact molecular machine expands its catalytic repertoire by repurposing a second copy of the same multifunctional enzyme across distinct nuclease and polymerase states.

</details>

## Pharmacology and drug discovery

### [MedChemBench: Evaluating complex multimodal reasoning in medicinal chemistry](https://www.biorxiv.org/content/10.64898/2026.12.10.773103v1)
*Li, J.; Ho, A.; Shringarpure, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.10.773103 v1 · relevance 0.08

- **In one sentence**: MedChemBench is a retrospective multimodal benchmark of 99 medicinal chemistry problems, built from recent papers and patents, that tests how well AI models reason over molecular structures, assay data, and drug-development decisions.
- **In plain words**: This paper introduces a test set of 99 drug-design problems drawn from published papers and patents. Each problem gives an AI model a scientific story, starting molecules, and follow-up data such as structure drawings, lab result tables, and plots, then asks it to make a decision. The authors report that the best model averaged 83.83%, and that scores across eleven models at a fixed setting ranged from 35.02% to 83.33%.
- **Why it matters**: Drug discovery is often slowed by chemistry and decision-making work, so a realistic way to measure whether AI can help with it is useful. The text does not show how well these scores predict real drug-design performance, and the top model is named "GPT-6 Astra," a name the text gives without further independent detail.
- **Background needed**: - Medicinal chemistry: designing and modifying molecules so they work as safe, effective drugs.
- Benchmark: a fixed set of test questions used to compare AI systems.
- Multimodal: the task mixes text with images and data, such as molecular drawings and plots.
- Stereochemistry: the 3D arrangement of atoms in a molecule, which can change how it behaves.
- Assay: a lab test measuring how a compound acts, such as its potency.
- Protein-ligand view: a 3D picture of a drug molecule bound to its target protein.
- Deterministic grading: scoring against a single correct answer; rubric-based grading: scoring against a checklist of criteria.
- "Effort" settings: the amount of reasoning compute a model is allowed to use. · level: intermediate

<details><summary>Original abstract</summary>

Medicinal chemistry involves the design, synthesis, and optimization of chemical compounds to create safe and effective therapeutics, and serves as a cornerstone of modern drug development. It is naturally an interdisciplinary field, involving the synthesis of the biological, chemical, computational, translational, and medical sciences. While artificial intelligence systems have recently begun to accelerate certain components of medicinal chemistry, it remains a primary bottleneck in the modern drug discovery process. Here we introduce MedChemBench (MCB), a retrospective multimodal benchmark comprising 99 medicinal chemistry problems based on cases reported in recent papers and patents. MCB evaluates how models combine molecular and experimental evidence to reason through decisions encountered in medicinal chemistry programs. Generally, each task presents the model with a scientific narrative describing the biological background and context of a drug development task, a description of initial candidate compounds alongside molecular structures, followed by a description of follow-up experiments and their results (e.g., alternative molecular structures, tables of assay results, plots, protein-ligand views), and a task to be completed. MCB tasks evaluate models' abilities to reconstruct and assemble complex molecular structures, reason about stereochemistry and molecular conformation, integrate multimodal evidence, perform mechanistic inference and quantitative prediction, and make decisions under multiple competing constraints. MCB utilizes a combination of deterministic grading and rubric-based grading to evaluate precise molecular graph reconstruction, numerical prediction, as well as scientific reasoning. The highest mean score was 83.83%, achieved by GPT-6 Astra at max effort. At xhigh effort, a setting evaluated for all eleven models, scores ranged from 35.02% to 83.33%. MCB therefore measures an emerging and promising capability of frontier models to assist in the drug development process.

</details>

### [Modeling cefepime pharmacokinetics across species of various sizes](https://www.biorxiv.org/content/10.64898/2026.12.11.773469v1)
*Pais, G.; Christensen, C.; Morales, R. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.11.773469 v1 · relevance 0.07

- **In one sentence**: Re-analysis of published cefepime pharmacokinetic data in rats, pediatric and adult patients, and horses, estimating the allometric exponent for clearance (0.65, R² = 0.90) to support cross-species dose scaling.
- **In plain words**: This paper asks how fast the body clears the antibiotic cefepime, and whether that clearance follows a predictable pattern as animal size changes. The authors reused earlier drug-level data from rats and people, added horse data from the published literature, and fitted a simple model to each species. Across the four groups, clearance scaled with body weight with an exponent of about 0.65, which is close to the traditional two-thirds rule.
- **Why it matters**: Being able to predict drug clearance across species helps translate animal studies into human dosing and estimate drug levels at hard-to-sample body sites. The result is an empirical check on a long-used scaling rule, though it rests on four species and data from a small number of sources, so it is best read as supporting evidence rather than a settled answer.
- **Background needed**: - Pharmacokinetics (PK): the study of how a drug is absorbed, distributed, and cleared by the body over time.
- Clearance (CL): the volume of blood effectively emptied of drug per hour; higher means the drug leaves faster.
- Cefepime: a broad-spectrum antibiotic from the cephalosporin family, used against serious Gram-negative bacterial infections.
- Compartmental model: a simplified mathematical picture that treats the body as linked pools between which drug moves.
- Post-hoc estimates: per-individual values calculated after the fact from measured drug levels.
- Allometric scaling: relating a biological quantity to body size using a power law (weight raised to an exponent). Common exponents are 2/3 and 3/4.
- Log transformation and linear regression: taking logarithms turns a power law into a straight line, whose slope gives the exponent; R² measures how well the line fits. · level: intermediate

<details><summary>Original abstract</summary>

BACKGROUND: Cefepime is a fourth generation cephalosporin widely used to treat serious Gram-negative infections in humans and animals. Understanding interspecies pharmacokinetic (PK) relationships is essential for translational bridging, dose extrapolation, and predicting drug exposure at difficult-to-access physiological sites. This study aimed to empirically determine the allometric exponent governing cefepime clearance across rats, pediatric and adult patients, and horses. METHODS: Previously published cefepime PK data generated by our group in rats and humans and horse data from the literature were analyzed. Structurally identical compartmental models without allometric scaling were fitted separately for each species to estimate individual post-hoc clearance (CL) values. Additional analyses evaluated clearance normalized to the weighted mean body weight of the species, and to 70 kg. Individual clearances and body weights were log- transformed, and linear regression was used to estimate the allometric exponent. Model fit was assessed using the coefficient of determination (R2). RESULTS: Mean individual post hoc cefepime clearance rates were 0.29, 3.1, 8.58, and 35.7 L/h in rats, pediatric patients, adults, and horses, respectively. Corresponding weight-normalized clearances were 0.94, 0.28, 0.10, and 0.07 L/h/kg in non-allometrically scaled analyses. Allometrically scaled clearance values were similar to those obtained without scaling. The empirically derived clearance exponent was 0.65 (R2=0.90), closer to the conventional two-thirds power relationship (0.66) than the three-quarters relationship (0.75). CONCLUSION: These findings empirically support the use of an allometric exponent for scaling cefepime clearance across species.

</details>

## Computational and systems biology

### [Reconciling AI and X-ray with FoldXPro, repair it first](https://www.biorxiv.org/content/10.64898/2026.12.09.771872v1)
*de la Nuez, A.; van der Kant, R.; Rousseau, F. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.09.771872 v1 · relevance 0.16

- **In one sentence**: The paper reports that AlphaFold-3 and Boltz-2 predicted structures are too uniform in local bond lengths and angles compared with ≤1 Å X-ray structures, and introduces FoldXPro, a backbone-and-side-chain repair step that partially restores that variability and improves ΔΔG stability predictions for both experimental and AI-generated structures.
- **In plain words**: AI tools can now predict the 3D shape of proteins with high accuracy, but the authors found their predicted shapes are too "neat": the small natural wobbles in bond lengths and angles seen in very high-resolution X-ray structures are largely missing. They built a software update, FoldXPro, that adds back some of this local flexibility, taken from real X-ray protein fragments, and then tidies the side chains. The repair improved estimates of how mutations change a protein's stability, and for AI-generated models it brought errors closer to those obtained with experimental structures.
- **Why it matters**: Protein design and mutation-effect prediction increasingly rely on AI-generated structures, so a systematic flaw in their local geometry matters for those uses. The approach of adding experimentally derived flexibility is a practical fix, though the text is a preprint-style abstract and its benchmark results are not independently checked here.
- **Background needed**: - Protein structure: proteins are chains of amino acids folded into 3D shapes; the backbone is the chain's core, and side chains stick out from it.
- X-ray crystallography: an experimental method that infers atom positions from diffraction; resolution of 1 Å (angstrom, one ten-billionth of a metre) or better gives very fine atomic detail.
- Bond lengths and angles: local geometric measurements; real structures vary slightly around ideal values, and this variability is what the paper says AI models lack.
- AlphaFold-3 and Boltz-2: AI models that predict protein structures from sequence.
- FoldX: an established software suite that estimates protein energies and stability.
- ΔΔG (delta delta G): the change in folding stability caused by a mutation; a standard measure in protein engineering.
- Force field / energy term: a mathematical scoring function describing how atoms interact; TorX is a torsional (twisting-angle) term in this work. · level: research-level

<details><summary>Original abstract</summary>

Artificial intelligence has revolutionized protein structure prediction, generating models with accuracy approaching that of experimentally determined structures. Here, we show that these models are, paradoxically, too perfect when compared with X-ray structures determined at atomic resolution ([&le;]1 [A]). AlphaFold-3 and Boltz-2 models accurately reproduce average backbone geometries but exhibit substantially reduced variability in bond lengths and angles, a feature not captured by confidence scores or global accuracy measures. To overcome this limitation, we developed FoldXPro, a new version of the FoldX suite that incorporates local backbone movements using fragments derived from X-ray protein structures, with the regions to be repaired detected by a sequence-context-dependent torsional energy term (TorX). By combining backbone relaxation with side-chain optimization, FoldXPro partially restores the geometric variability observed in experimental structures, increasing their structural realism. It also improves predictions of mutation-induced stability changes ({Delta}{Delta}G) for both experimental and AI-generated structures, in a manually curated benchmark of 2,427 mutations in 122 proteins with X-ray structures and reliable experimental {Delta}{Delta}G values. Importantly, repairing AI-generated structures reduced prediction errors approaching the accuracy achieved using experimental structures. Our results demonstrate that structural repair with experimentally derived backbone flexibility improves the suitability of both experimental and AI-generated structures for energetic calculations and protein engineering, narrowing the gap between AI predictions and X-ray data. The algorithm is publicly available for academics under the name of FoldXPro at https://crg.eu.

</details>

### [Inferring spatially varying intercellular and intracellular signaling via hierarchical graph neural networks](https://www.biorxiv.org/content/10.64898/2026.12.11.773346v1)
*Li, Y.; Yu, Z.; Zhang, X. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773346 v1 · relevance 0.16

- **In one sentence**: HEISN is a hierarchical graph neural network that jointly infers spatially resolved cell-cell communication and gene regulatory networks from spatial transcriptomics data, with the two levels co-updated during training.
- **In plain words**: Cells in a tissue talk to their neighbors through chemical signals and also run their own internal gene switches, and both depend on where the cell sits. This paper presents HEISN, a computer model that estimates these two layers together from maps of gene activity across tissue. On simulated data the authors report that it beats existing methods in accuracy and robustness, and they apply it to oral squamous cell carcinoma and Alzheimer's disease tissue samples.
- **Why it matters**: Most existing tools study cell-to-cell signaling or internal gene regulation separately, or at coarse resolution, so this joint, spot-level approach may help explain where tissue-level responses come from. Its practical value on real disease tissue is not yet established from the summary alone, and the abstract gives no detail on validation beyond simulations.
- **Background needed**: - Spatial transcriptomics: measuring which genes are active at many locations in a tissue slice, so each cell or spot has a position.
- Ligand-receptor signaling: a sender cell releases a molecule (ligand) that binds a receptor on a neighboring cell; cell-cell communication (CCC) maps these links.
- Gene regulatory network (GRN): a map of which genes or regulators switch other genes on or off inside a cell.
- Graph neural network: a machine-learning model that learns from data arranged as nodes (cells or spots) connected by edges (interactions); "hierarchical" here means it has separate levels for between-cell and within-cell graphs that feed each other.
- Simulated data: synthetic datasets where the true answer is known, used to test accuracy before applying a method to real tissue. · level: research-level

<details><summary>Original abstract</summary>

Cellular behavior in tissue microenvironments arises from tightly coupled extracellular signaling and intracellular gene regulation that vary across space. Jointly considering these spatially varying processes is essential for capturing the signaling-regulatory mechanisms, whereas existing methods treat them in isolation or at coarse resolution, obscuring the origins of transcriptional responses and limiting the characterization of microenvironment-driven heterogeneity. Here, we introduce HEISN (Hierarchical Extracellular-Intracellular Signaling Network), enabling jointly inferring single-cell or spot-level cell-cell communication (CCC) and gene regulatory networks (GRNs) from spatial transcriptomics data. HEISN integrates intracellular regulatory graphs with intercellular ligand-receptor signaling graphs, enabling these two levels of signaling and regulation to dynamically interact and co-update during model training. On simulated data, HEISN outperforms existing methods in accuracy and robustness. Applications to oral squamous cell carcinoma and Alzheimer's disease reveal spatially organized cellular activity patterns and disease-associated changes, highlighting heterogeneous signaling and regulatory programs across disease contexts.

</details>

## Neuroscience

### [Uncued rewards prevent cortical plasticity during learning through local serotonin signaling](https://www.biorxiv.org/content/10.64898/2026.12.11.773326v1)
*Ray, A.; Li, Q.; Christian, J. A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.11.773326 v1 · relevance 0.12

- **In one sentence**: In mice learning a whisker-based sensory-reward association task, adding uncued water rewards blocked thalamocortical synaptic strengthening in primary somatosensory cortex, and local serotonin fiber depletion restored that plasticity.
- **In plain words**: The study asks how the brain decides whether a sensory cue actually causes a reward, a kind of cause-and-effect learning. Mice learned to link a whisker stimulus with water; when extra water arrived at random times, so the cue no longer reliably predicted reward, their learning and the strengthening of connections into the cortex were blocked. Removing serotonin fibers locally in the sensory cortex restored that strengthening, suggesting serotonin helps suppress learning from unreliable cues.
- **Why it matters**: It links a specific neurotransmitter to whether the cortex treats a cue as the cause of an outcome, which bears on how learning handles uncertainty. The text reports only mouse experiments in one task, so its wider relevance to human learning or to psychiatric conditions is unclear from this abstract alone.
- **Background needed**: - Synapses: connections between neurons; their strength changing (plasticity) is a leading model of learning and memory.
- Thalamocortical inputs: signals relayed from the thalamus, a brain relay hub, into the cortex.
- Layer 1 dendrites of layer 2/3 pyramidal neurons: the upper input branches of the main cortical output-type cells, where these signals arrive.
- Primary sensory cortex (S1BF): the mouse cortical area that processes whisker input.
- Serotonin: a neuromodulator chemical released by fibers that spread across the brain and tune how circuits respond; here it was reduced locally by targeted fiber depletion.
- Causal inference: working out whether one event actually produces another, rather than just co-occurring with it.
- Anticipatory licking: mice licking a water spout before reward arrives, a measure of learned expectation. · level: research-level

<details><summary>Original abstract</summary>

Causal inference is an important function of intelligent systems, implemented by cortical circuitry in the mammalian brain. We investigated how stimulus-reward contingencies modulate input- and target-specific synaptic plasticity in mice learning a whisker-dependent sensory association task (Sensory Association Training; SAT), a form of causal inference learning. When the sensory stimulus perfectly predicted water reward during SAT, thalamocortical inputs onto the layer 1 (L1) dendrites of L2/3 pyramidal neurons in primary sensory cortex strengthened and mice developed strong anticipatory licking to the predictive stimulus. Addition of uncued rewards during training (all-reward SAT; AR-SAT) abolished learning and prevented thalamocortical plasticity. Uncued rewards create uncertainty about causal interactions, and uncertainty has been linked to increased serotonin. Accordingly, local depletion of serotonin fibers in S1BF was sufficient to restore training-related thalamocortical plasticity during AR-SAT. Thus, during conditions where sensory cues are unreliable predictors of reward outcome, serotonin signaling prevents cortical circuit plasticity. These data indicate that serotonin signaling during uncued rewards may be critical in suppressing causal attribution to unreliable sensory cues.

</details>

### [Cognitive engagement and psychological well-being predict cognitive functioning across the lifespan: quantifying shared variance with multimodal MRI and age](https://www.biorxiv.org/content/10.64898/2026.12.10.773086v1)
*Konopkina, K.; Pat, N.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.10.773086 v1 · relevance 0.07

- **In one sentence**: In 444 adults aged 21 to 96 in the Dallas Lifespan Brain Study, cognitive engagement and psychological well-being together predicted cognitive functioning (r = .50), mostly through stable between-person differences, and multimodal MRI captured most of that shared variance, largely overlapping with age.
- **In plain words**: Researchers asked whether how mentally active people are and how well they feel psychologically relate to how well their thinking abilities work across adulthood. Using repeated measurements from 444 adults aged 21 to 96, they found that these lifestyle and well-being measures together explained about 21% of differences in cognition, with mental engagement being the stronger of the two. Most of this link reflected stable differences between people rather than changes within the same person over time.
- **Why it matters**: It offers a quantified comparison of everyday mental activity and well-being against brain imaging as predictors of thinking skills, which may matter for understanding healthy aging. The text does not show whether these links are causal, and much of the shared variance overlapped with age, so the findings should be read as associations.
- **Background needed**: - Cognitive engagement: how often a person takes part in mentally demanding activities, such as puzzles, learning, or seeking out new information.
- Psychological well-being: aspects of mental health and life outlook, such as personal growth and sense of purpose.
- Correlation (r): a number from -1 to 1 showing how closely two measures move together; r = .50 is moderate.
- Between-person vs within-person: differences among people at one point versus changes in one person over time.
- Multimodal MRI: brain scans combining several imaging types to measure brain structure and function.
- Commonality analysis: a statistical method that splits how much variance two or more predictors explain into the part they share and the part unique to each.
- Lifespan study: a study following people across a wide age range, here 21 to 96. · level: research-level

<details><summary>Original abstract</summary>

Maintaining cognitive health across adulthood has been linked to cognitive engagement and psychological well-being, yet their relative and combined contributions remain unclear. Using longitudinal data from 444 adults aged 21-96 years in the Dallas Lifespan Brain Study, we examined how well these measures predicted cognitive functioning, whether associations reflected between-person or within-person differences, and how much associated cognitive variance overlapped with multimodal MRI prediction. Combined measures predicted cognition moderately well (r = .50), explaining approximately 21% of cognitive variance. Cognitive engagement was a stronger predictor than psychological well-being alone (r = .48 vs .32), with perceived busyness, need for cognition, personal growth, and novel information-processing activities showing the strongest individual associations with cognition. Prediction primarily reflected stable differences between individuals (27.8%) rather than within-person change (3.6%). Commonality analyses showed that multimodal MRI captured 87.8% of the cognitive variance associated with the combined prediction, most of which was shared with age.

</details>

## Genetics and genomics

### [Survivorship bias in single-cell CRISPR perturbation studies](https://www.biorxiv.org/content/10.64898/2026.12.13.773773v1)
*Tran, T. H. L.; Nguyen, T. V.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773773 v1 · relevance 0.11

- **In one sentence**: Single-cell CRISPR interference screens profile only the cells that survive knockdown of essential genes, and this paper measures how much that selection weakens and can inflate reported transcriptional responses and dose-response labels.
- **In plain words**: Researchers use gene-silencing tools on many cells and then read out each cell's activity. When the silenced gene is needed for survival, the cells that lost the most of that gene tend to die or stop dividing before they are measured, so the survivors are not a fair sample. The paper compares screens taken at day 6 and day 8 in the same cell line and estimates how much of the measured response could come from this filtering rather than from the gene's real effect.
- **Why it matters**: Many studies use these screens to map what happens when essential genes are switched off, so a systematic under- or mis-estimate of those responses matters for interpreting the data. The paper proposes a simple practice (reporting cell loss and a selection bound for each perturbation) that could help separate real biological response from survival effects; how widely this changes conclusions in the field is not established by the text.
- **Background needed**: - CRISPR interference (CRISPRi): a method that uses a guide RNA to dampen, rather than cut, a target gene's activity.
- Single-cell readout: measuring the gene activity (transcriptome) of each individual cell, often after a pooled screen.
- Essential gene: a gene a cell needs to grow or survive; knocking it down reduces cell numbers.
- Knockdown: the degree to which a target gene's expression is reduced (here 76% at day 6 and 63% at day 8 for the most essential genes).
- Survivorship bias: conclusions drawn only from items that survived a filtering process, which can distort the picture.
- Dose-response / buffering: labels for whether a gene's loss is compensated by the cell; the paper argues some such labels may reflect selection.
- K562: a common human leukemia-derived cell line used in these experiments. · level: research-level

<details><summary>Original abstract</summary>

Background: Single-cell CRISPR interference screens profile cells several days after a gene has been silenced. When the target gene is required for growth, cells with the most complete knockdown divide less or die before capture. This study aimed to measure this survivorship bias and to bound its contribution to the reported responses of essential genes. Results: In K562 cells screened with identical guides at day 6 and day 8, the downstream transcriptional response of the most essential quartile of genes at day 8 was 0.68 times its day 6 magnitude (95% confidence interval 0.64 to 0.74), compared with 0.91 for the least essential quartile. Their on-target knockdown fell from 76% to 63%, and a timecourse harvested on a single day reproduced this weakening in surviving cells. A trimming bound showed that, for the most essential genes, selective survival alone could explain a median of 13% to 99% of the transcriptional shift in five of seven screens across six cell lines, compared with 0% for non-essential genes. Genes labelled buffered by three dose-response methods showed a larger decrease in on-target knockdown between timepoints than other genes with the same essentiality. In a 24-hour drug atlas, cell numbers did not track independent viability measurements. Conclusions: Because single-cell CRISPR interference screens profile the cells that survive, they underestimate the downstream transcriptional responses of essential genes, and part of the dose-response labels assigned to these genes can reflect selection. Reporting cell depletion and a selection bound for each perturbation would separate response from selection.

</details>

### [Transposable elements alter the variability rather than the mean of adjacent gene expression in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.11.773359v1)
*Guo, R.; Shukla, H. G.; Lee, G. Y.* · `genomics` · bioRxiv doi:10.64898/2026.12.11.773359 v1 · relevance 0.10

- **In one sentence**: Using single-nucleus transcriptomes from Drosophila adult tissues, the authors report that genes near transposable elements show higher cell-to-cell expression noise without lower mean expression, and that this effect is stronger for RNA-based and younger TEs.
- **In plain words**: Transposable elements are pieces of DNA that can copy themselves around a genome, so cells silence them with chemical marks that switch off nearby activity. This study asks whether those marks, spreading into neighboring genes, cause harm by making the genes' activity uneven from cell to cell rather than by lowering their average level. Analyzing fruit fly single-cell gene activity data, the authors found that genes near these elements were not lower on average but were more variable between cells.
- **Why it matters**: It offers a possible explanation for why near-TE genes often show no clear drop in average expression yet still seem to cost fitness, and it suggests that cell-to-cell variability could be a target of natural selection. The text is based only on correlations in one organism's dataset, so the epigenetic cause and the selection claim remain suggestions rather than established facts.
- **Background needed**: - Transposable elements (TEs): mobile DNA sequences that can copy or move within a genome; they are usually suppressed by the host.
- Epigenetic marks: chemical tags on DNA or its packaging proteins that switch genes on or off without changing the DNA sequence; they can spread into nearby regions.
- Gene expression: how actively a gene is used to make its product; "mean" is the average level, "noise" is how much it varies from cell to cell.
- Single-nucleus transcriptomics: measuring which genes are active in individual cell nuclei, allowing variability between cells to be assessed.
- Fly Cell Atlas: a public single-cell gene-activity resource for adult Drosophila tissues.
- Fitness cost and selection: reduced reproductive success, and the process by which traits that hurt reproduction are removed over generations. · level: research-level

<details><summary>Original abstract</summary>

Transposable elements (TEs) are widespread genomic parasites whose activity is commonly suppressed by host-directed enrichment of repressive epigenetic marks. While this epigenetic silencing prevents TE replication, repressive marks at silenced TEs frequently spread into adjacent sequences, impairing host fitness across diverse organisms. Intriguingly, studies have found no consistent reduction in the expression level of genes near silenced TEs, raising the question of where the fitness cost of this inadvertent spreading of repressive marks originates. Because the spreading of the same repressive marks from constitutive heterochromatin is known to be stochastic and differs between cells, we hypothesized that this TE-mediated effect instead increases cell-to-cell variability in the expression (expression noise) of adjacent genes, thereby impairing host fitness. Using single-nucleus transcriptomic data from Drosophila adult tissues in the Fly Cell Atlas, we compared the expression mean and noise of genes near and far from TEs. Consistent with bulk-transcriptomic studies, TEs were not associated with reduced mean expression. In contrast, genes near TEs consistently showed higher expression noise across tissues and cell types. This effect was stronger for RNA-based TEs known to induce more extensive spreading of repressive marks, suggesting an epigenetic origin. Moreover, evolutionarily young TEs were associated with larger increases in the expression noise of neighboring genes, indicating selection against TE-mediated increases in expression noise. Together, our findings suggest that TE-associated epigenetic effects may destabilize nearby gene expression without reducing its mean, highlighting increased expression noise as an underappreciated consequence of TE insertions and a potential target of selection.

</details>

## Cell and molecular biology

### [Systemic Pathologies Induce a Distinct Quiescent State in Tissue-Resident Stem Cells](https://www.biorxiv.org/content/10.64898/2026.12.13.773647v1)
*Gayraud-Morel, B.; Di Girolamo, D.; Murolo, M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.13.773647 v1 · relevance 0.16

- **In one sentence**: Influenza infection and non-metastatic tumors push skeletal muscle stem cells, fibro-adipogenic progenitors and neural stem cells into a pathology-associated quiescent state (GPath) in which cells fail to proceed efficiently through the cell cycle, with the block placed before S phase and linked to STAT3/SMAD signaling and TNF.
- **In plain words**: Stem cells normally rest quietly until they are needed, then divide to repair tissue. This paper looks at what happens to resting stem cells in muscle and brain when a distant illness, such as a flu infection or a tumor elsewhere in the body, is present. The authors describe a distinct resting state in these cells: they are smaller, less metabolically active, and tend to stall before they copy their DNA, even though they start to wake up.
- **Why it matters**: It suggests that whole-body disease can reduce the regenerative capacity of stem cells in tissues far from the disease itself, a possible link to muscle wasting and poor recovery in sick patients. The text reports mouse-based findings and some interventions (TNF, soluble activin receptor IIB) that partly reproduce or reverse the effect, but how far this carries over to human illness is not shown in the abstract.
- **Background needed**: - Quiescence: a reversible resting state in which a cell is alive but not dividing.
- Cell cycle: the sequence of growth and DNA copying (S phase) followed by division; G1 is the gap before DNA copying.
- Skeletal muscle stem cells (MuSCs) repair muscle; fibro-adipogenic progenitors (FAPs) support the muscle environment; neural stem cells (NSCs) generate brain cells.
- EdU and Ki67 are lab markers of DNA synthesis and of cycling cells; phospho-RB marks cell-cycle entry signals.
- STAT3 and SMAD are signaling proteins that relay inflammatory and growth-factor messages inside cells.
- TNF is an inflammatory cytokine (a signaling molecule of the immune system).
- Chromatin accessibility: how open or packed DNA is, which affects gene activity. · level: research-level

<details><summary>Original abstract</summary>

Cellular quiescence is fundamental across organisms, but how systemic pathologies alter quiescent stem cells in distal tissues remains poorly understood. Here, influenza virus infection and non-metastatic tumors induce a distinct pathology-associated quiescent state (GPath) in skeletal muscle stem cells (MuSCs), fibro-adipogenic progenitors (FAPs), and neural stem cells (NSCs). Unlike canonical quiescence, GPath cells downregulate multiple quiescence regulators yet fail to progress efficiently into the cell cycle; they instead display reduced cell size, diminished metabolic activity, extracellular matrix disruption, and an immune-associated signature. In MuSCs, timed EdU incorporation, Ki67 kinetics, phospho-RB accumulation, and live imaging place the dominant defect before S-phase, revealing a mechanistic uncoupling between activation licensing, early events marking quiescence exit, and proliferative execution where commitment to productive cell-cycle progression follows through early G1 into S phase. This execution block is enforced by coordinated STAT3- and SMAD-dependent inhibitory signaling and accompanied by altered chromatin accessibility. Elevated inflammatory cytokines, including TNF, partially reproduce the phenotype, while reducing myofibre atrophy through soluble activin receptor type IIB signaling attenuates GPath features. These findings establish GPath as a pathology-induced state in which systemic inflammatory disease selectively restrains proliferative execution across tissue-resident stem cell compartments, identifying a mechanism by which distal pathology regulates regenerative competence.

</details>

### [Human pluripotent stem cells are selectively vulnerable to mesendoderm gene activation](https://www.biorxiv.org/content/10.64898/2026.12.09.769791v1)
*Zhang, N.; Torre, D.; Cizin, D. M. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.09.769791 v1 · relevance 0.13

- **In one sentence**: A CRISPRi Perturb-seq screen of 1,983 transcription factors and chromatin regulators in human pluripotent stem cells and during definitive endoderm differentiation identifies SOX4 and SOX11 as restrictors of an endoderm/mesendoderm gene module, and reports that mesendoderm genes are derepressed more often than neuroectoderm genes across 230 published hPSC perturbations.
- **In plain words**: Stem cells that can become any tissue in the body keep genes for future cell types switched off but ready to turn on. This study used a gene-silencing screen on a very large number of regulatory genes to find which ones keep those genes in check, and found that two related genes, SOX4 and SOX11, hold back genes that lead to endoderm (a germ layer that becomes organs such as gut and lung). When both were removed, many stem cells began expressing endoderm-linked proteins while losing some neural-linked gene activity.
- **Why it matters**: It suggests that the pluripotent state is not equally protected across lineages: endoderm-like mesendoderm genes appear to be easier to switch on than neural genes. This could matter for how stem cells are kept stable in culture and how they are steered into specific tissues, though the text does not establish how far these findings extend beyond the systems studied.
- **Background needed**: - Pluripotent stem cells (hPSCs): human cells that can become almost any cell type; they are grown in lab dishes.
- Transcription factors: proteins that switch genes on or off; chromatin regulators: proteins that control how tightly DNA is packaged and so how accessible genes are.
- CRISPRi: a way to silence a gene without cutting DNA, used here to knock down each regulator one at a time.
- Perturb-seq: pairing such knockdowns with single-cell RNA sequencing, which measures the activity of all genes in each cell.
- Definitive endoderm and mesendoderm: early embryonic germ-layer states that give rise to gut, lung and related organs.
- Neuroectoderm: the early embryonic precursor of the nervous system.
- Polycomb and CoREST: protein complexes that keep genes silenced.
- SOX4, SOX11, NANOG, SOX17: named genes/proteins; NANOG marks pluripotency, SOX17 marks endoderm. · level: research-level

<details><summary>Original abstract</summary>

Human pluripotent stem cells (hPSCs) keep developmental genes restrained yet poised for activation. Whether this restraint is equally robust across lineages remains unclear. We performed CRISPRi Perturb-seq to investigate 1,983 transcription factors and chromatin regulators across pluripotency and definitive endoderm differentiation. Diverse perturbations converged on an endoderm gene module during differentiation, with SOX4 and SOX11 among its strongest restrictors. In hPSCs, combined SOX4/11 loss activated mesendoderm genes while reducing neuroectoderm expression, with approximately one quarter of double-knockout cells coexpressing NANOG and SOX17 proteins versus <1% of controls. We propose that SOX4/11 support neural-associated transcription while suppressing mesendoderm genes, in part by sustaining Polycomb and CoREST expression. More broadly, across 230 published hPSC perturbations, mesendoderm genes were upregulated significantly more frequently than neuroectoderm genes, often without coordinated downregulation of pluripotency genes. Thus, developmental gene programs in hPSCs respond asymmetrically to regulatory perturbations, with the pluripotent state selectively vulnerable to mesendoderm derepression.

</details>

## Immunology and microbiology

### [Magnitude, dynamics, and correlates of the humoral immune response to Shigella infection in Zambian children under 5 years of age](https://www.biorxiv.org/content/10.64898/2026.12.08.772197v1)
*Miti, S.; Siziya, S.; Chilengi, R. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.08.772197 v1 · relevance 0.10

- **In one sentence**: A longitudinal study of antibody responses (IgG, IgA, and serum bactericidal activity) to Shigella antigens in Zambian children under five after naturally acquired shigellosis, with correlates of the IpaB-directed IgG response.
- **In plain words**: Shigella is a gut bacterium that causes severe diarrhea and deaths in young children, especially in poorer countries. This study followed Zambian children with confirmed Shigella infection and measured their blood antibodies at the acute stage and again at 4 and 12 weeks. The antibody responses were uneven and generally modest, with IgG more evident than IgA, and stronger responses to one protein (IpaB) linked to higher bacterial burden and gut inflammation.
- **Why it matters**: Vaccines against Shigella are in development, and there is little data on what natural infection does to young African children's immunity. This paper offers a natural-infection benchmark that candidate vaccines could be compared against, though it is a single-site study with limited follow-up numbers, so its general applicability is uncertain.
- **Background needed**: - Shigella: bacteria that invade the bowel and cause bloody diarrhea (shigellosis).
- Antibodies: proteins made by the immune system; IgG is the most common type in blood and IgA is common at mucosal surfaces.
- ELISA: a lab test that measures how much of a specific antibody is present.
- LPS and IpaB: LPS is a sugar-based coat on the bacterium; IpaB is a protein the bacterium uses to invade cells. Vaccines often target such antigens.
- Four-fold rise: a standard measure of a meaningful antibody increase between two time points.
- Serum bactericidal activity (SBA): a test of whether blood serum can kill the bacteria in the lab, a functional measure beyond simply detecting antibody.
- Correlates: factors statistically associated with the response, such as bacterial load in stool or stool PTX3, a marker of gut inflammation.
- Mixed-effects models: statistics that track repeated measures from the same children over time. · level: research-level

<details><summary>Original abstract</summary>

Background: Shigella is a leading cause of moderate-to-severe diarrhea and related deaths among young children in low- and middle-income countries (LMICs). Yet longitudinal data describing antibody responses after naturally acquired infection in African children remain limited. To inform candidate vaccine evaluation in these settings, we characterized the magnitude, dynamics, functional activity, and correlates of humoral responses following Shigella infection in Zambian children under five years of age. Methods: This immunological study was nested within hospital-based surveillance for diarrhoeal disease in Ndola, Zambia. Children with ipaH LAMP-defined shigellosis were followed from the acute phase to 4 and 12 weeks. Plasma IgG and IgA against S. flexneri 2a, S. flexneri 6, and S. sonnei LPS and IpaB were measured by ELISA. Longitudinal changes in log10-transformed titers were assessed using linear mixed-effects models. Prespecified demographic, clinical, microbiological, and inflammatory correlates were examined using time-by-correlate interactions. Serum bactericidal activity (SBA) was assessed in selected LPS-IgG responders. Results: Among 186 children with LAMP-defined shigellosis, 82 contributed acute-phase antibody measurements; 55 and 45 had measurements at 4 and 12 weeks, respectively. IgG responses differed by antigen. Anti-SF6 IgG increased significantly at 4 and 12 weeks, while anti-IpaB IgG showed the largest rise and was significantly higher at 12 weeks. Four-fold responses at 12 weeks were heterogeneous and most frequent for IpaB. In contrast, systemic IgA responses were limited, with little evidence of sustained convalescent increases. The strongest correlates of IgG response were observed for IpaB: longitudinal trajectories differed by bacterial burden (time x CT p=0.010) and stool PTX3 (p=0.006). Functional responses were much less frequent than LPS-binding IgG responses (4/15; 16%). Conclusions: Natural Shigella infection in young Zambian children elicited heterogeneous and generally modest systemic antibody responses. IgG responses were more evident than IgA responses, and stronger anti-IpaB responses were associated with greater bacterial burden and intestinal inflammation. These findings provide a natural-infection benchmark for evaluating immune responses elicited by candidate Shigella vaccines in young children in high-burden settings.

</details>

### [Quantitative dissection of feeding responses to microbial metabolites in Drosophila](https://www.biorxiv.org/content/10.64898/2026.12.13.773764v1)
*Sajjadian, A.; Porter, R.; O'Brien, L. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.13.773764 v1 · relevance 0.10

- **In one sentence**: The paper introduces FRASSAY, a high-throughput assay that measures both food preference and consumption volume in individual Drosophila, and uses it to show that gut microbiome state and age differentially shape responses to microbe-derived organic acids.
- **In plain words**: This study asks whether the trillions of microbes living in a fruit fly's gut change what the fly chooses to eat. The researchers built a test that tracks, for single flies, both which food they prefer and how much they drink, and used it on acids that gut microbes produce. They found that flies rank these acids in a consistent order, that removing gut microbes with antibiotics mainly increased how much flies ate rather than changing their preferences, and that eating dropped with age.
- **Why it matters**: It separates "what an animal likes" from "how much it eats," two behaviors that are often lumped together, and it links both to the gut microbial community. The text does not establish how these findings translate to other animals, including humans, so that connection remains speculative.
- **Background needed**: - Drosophila melanogaster: the common fruit fly, a standard model organism in genetics and biology.
- Gut microbiome: the community of bacteria and other microbes living in the gut, which break down food and produce chemicals.
- Organic acids such as lactic acid and short-chain fatty acids: small molecules made by microbes during digestion; the study tests how flies taste them.
- Antibiotic-mediated depletion: using antibiotics to reduce the gut microbes, to see how the animal behaves without them.
- Preference versus consumption: preference is which food is chosen; consumption volume is how much is eaten.
- Single-fly measurements: testing each animal individually, rather than averaging over a group, so differences between animals can be compared with their microbes. · level: intermediate

<details><summary>Original abstract</summary>

The gut microbiome transforms dietary inputs into metabolites that can influence host physiology and behavior, yet its role in shaping feeding decisions remains unclear. Here, we develop FRASSAY, a high-throughput assay that simultaneously quantifies food preference and consumption volume in individual Drosophila melanogaster, and use it to investigate feeding responses to microbe-derived organic acids. We find that flies distinguish among these compounds, exhibiting a structured preference hierarchy in which lactic acid is generally preferred over short-chain fatty acids. Antibiotic-mediated microbiome depletion substantially increased consumption volume while largely preserving relative taste preferences. Across the lifespan, feeding volume declined markedly with age, whereas taste preferences changed more modestly. These behavioral changes accompanied shifts in microbiome composition, and single-fly measurements within age cohorts revealed associations between microbial community composition and preference for specific metabolites. Together, these findings demonstrate that feeding preference and consumption volume are distinct behavioral responses differentially influenced by microbiome state. More broadly, they suggest that feeding decisions reflect not only the nutritional properties of available food but also the microbial communities residing within the host.

</details>

## Cancer biology

### [The human neutrophil peptide 1 (HNP-1) supports an immune checkpoint therapy-responsive melanoma microenvironment through monocyte activation and tertiary lymphoid structure-associated signalling](https://www.biorxiv.org/content/10.64898/2026.12.11.772579v1)
*Adyns, L.; Gouwy, M.; Berghmans, E. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.11.772579 v1 · relevance 0.05

- **In one sentence**: In melanoma cell and blood immune cell co-cultures, the neutrophil-derived peptide HNP-1 shifted the mix toward inflammatory and anti-tumour signalling, acting mainly on CD14 monocytes, with the authors suggesting HNPs as candidate predictors of immunotherapy response.
- **In plain words**: Immunotherapy drugs that release the brakes on the immune system help some skin cancer (melanoma) patients but not others, so doctors want good markers to predict who will respond. This study looked at a small protein called HNP-1, made by neutrophils (a type of white blood cell), and tested what it does to melanoma cells mixed with human immune cells in the lab. The authors found that HNP-1 pushed the immune cells toward inflammation and attack-related signals, and that the effect was strongest on one type of monocyte (a white blood cell that can become inflammatory or help organise immune responses).
- **Why it matters**: Predicting who benefits from checkpoint immunotherapy is a major unmet need, and this work offers a possible mechanism linking innate immune cells to treatment response. The authors themselves describe the findings as mechanistic support that still needs validation in prospective clinical cohorts, and the expression trend across public datasets was described as a consistent trend rather than a firm predictive result.
- **Background needed**: - Immune checkpoint inhibitors (ICIs) are drugs that block molecular "brakes" on T cells so they attack tumours.
- HNPs (human neutrophil peptides, including HNP-1, encoded by the DEFA1 gene) are small antimicrobial proteins from neutrophils, a common first-responder white blood cell.
- PBMCs are peripheral blood mononuclear cells, a mixed sample of blood immune cells used in lab experiments.
- Monocytes (CD14 cells) are blood cells that can turn into inflammatory cells or tissue macrophages.
- NK (natural killer) cells are innate cells that kill abnormal cells without prior priming.
- Tertiary lymphoid structures are immune cell clusters that form inside tumours and are associated with better treatment outcomes.
- Co-culture experiments grow two cell types together in a dish; they are simpler than a whole patient and cannot show clinical effect. · level: research-level

<details><summary>Original abstract</summary>

Introduction Human neutrophil peptides (HNPs), belonging to the -defensin family have recently emerged as potential biomarkers of response to immune checkpoint inhibitors (ICIs) in non-small cell lung cancer. Whether HNPs contribute to anti-tumour immunity and predict immunotherapy response in melanoma remains unclear.Methods Public datasets from patients with metastatic melanoma treated with ICIs were analysed for HNP expression. Functional effects of HNP-1 were investigated using melanoma (SK-MEL-28) and peripheral blood mononuclear cell (PBMC) co-cultures, cytokine profiling, cell sorting, RNA sequencing, and complementary analyses of purified monocytes and NK cells.Results Across independent melanoma datasets, DEFA1/HNP-1 expression showed a consistent trend towards higher levels in responders to ICI therapy. In melanoma-PBMC co-cultures, HNP-1 induced sustained secretion of CXCL8, IL-1{beta}, IL-17 and IFN-{gamma}, indicating enhanced inflammatory and anti tumour signalling. Transcriptomic profiling revealed broad immune activation characterized by upregulation of chemokines involved in recruitment of anti-tumoral leukocytes, increased expression of cytokines and cytotoxic effector genes, and induction of tertiary lymphoid structure-associated mediators (CXCL13, CCL19, LTA). Concurrently, melanoma cells downregulated tumour-promoting genes (EGF, ADAMTS16, BCL11A) and increased expression of apoptosis-associated caspases. Mechanistic studies identified CD14 monocytes as primary targets of HNP-1, which directly induced inflammatory, chemotactic and immune-organizing transcriptional programs. In contrast, HNP-1 did not directly activate NK cells.Conclusion HNP-1 promotes a pro-inflammatory, immune-permissive melanoma microenvironment and links innate immune activation to anti-tumour effector pathways. These findings provide mechanistic support for HNPs as candidate predictive biomarkers of ICI response in melanoma and warrant further validation in prospective clinical cohorts.

</details>

### [Ambient plasma cell transcripts as the source of immunoglobulin in cancer cells from droplet sequencing](https://www.biorxiv.org/content/10.64898/2026.12.07.772109v1)
*Tran, T. H. L.; Le, V. T.; Nguyen, C. K. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.07.772109 v1 · relevance 0.04

- **In one sentence**: Droplet single-cell RNA sequencing signals assigned to immunoglobulin transcripts in cancer cells appear to come from ambient RNA released by plasma cells in the same sample, not from the cancer cells themselves.
- **In plain words**: Some studies using a common single-cell method reported that tumour cells make antibody messages, and linked those messages to cancer spread and treatment targets. This paper argues that the signal is likely borrowed: loose RNA floating in the liquid around the cells, shed by nearby antibody-producing plasma cells, gets captured in the same droplets. The authors tested this across 74 datasets with about 21.9 million cells, and in several control experiments (plate-based methods, cell lines without plasma cells, mouse-grown tumours).
- **Why it matters**: It bears on whether a set of reported cancer-cell antibody findings and their proposed clinical links are real, so it matters for how such claims are checked. The text does not show how widely those downstream claims have been adopted, so the practical weight is unclear from this abstract alone.
- **Background needed**: - Immunoglobulin (Ig): antibody proteins; their genes are transcribed into messenger RNA (mRNA) that single-cell sequencing can detect.
- Plasma cells: immune cells that make large amounts of antibody, so their Ig mRNA is very abundant.
- Droplet single-cell RNA sequencing: each cell is sealed in a droplet with a barcode; droplets also capture free-floating RNA from the suspension (ambient RNA).
- Ambient RNA contamination: background RNA that can be wrongly attributed to the cell in the same droplet.
- Plate-based sequencing: cells are separated into individual wells, so this kind of cross-cell contamination is much lower.
- Controls used: cell lines without plasma cells, human tumours grown in mice, and comparisons between droplet and plate methods. · level: research-level

<details><summary>Original abstract</summary>

Immunoglobulin (Ig) transcripts detected in malignant epithelial cells by droplet single-cell RNA sequencing have been reported as cancer-derived Ig and linked to metastasis, expression of programmed death-ligand 1 and therapeutic targets. Droplets also capture cell-free RNA of their suspension, and plasma cells contain Ig mRNA at levels far above those of other cells. This study tested whether Ig in non-B cells carries the signature of the plasma cells of the same sample. In 74 droplet atlases with 21.9 million cells, Ig in all five non-B cell classes arrived with plasma-cell marker transcripts at the plasma-cell ratio and rose with the plasma-cell Ig load of the sample. In a lung cancer atlas, Ig-high malignant cells occurred at the rate of Ig-high T and natural killer (NK) cells of the same sample, and blood T and NK cells pooled into one droplet run with tumour cells carried the Ig level of tumour T and NK cells. Plate-based libraries, which lyse each cell in its own well, contained 200-fold less epithelial Ig relative to plasma cells than droplet libraries of the same donors and tissues. Without plasma cells, carcinoma cell lines expressed Ig RNA four orders of magnitude below myeloma lines, human carcinoma cells grown in mice carried almost no human Ig, and colorectal cancer cells kept the heavy-chain Ig locus closed. Ig transcripts assigned to cancer cells in droplet data match ambient plasma-cell RNA, and claims of cancer-cell Ig require controls for this source.

</details>

## Ecology and evolution

### [Climate change leads to disruptions in potential connectivity with minimal climate refugia for Desmophyllum pertusum in the Northwest Atlantic Ocean](https://www.biorxiv.org/content/10.64898/2026.12.10.773099v1)
*Guy, G.; Metaxas, A.; Nizinski, M. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.10.773099 v1 · relevance 0.11

- **In one sentence**: A habitat-suitability and larval-dispersal modelling study projecting how climate-driven habitat loss for the deep-water coral Desmophyllum pertusum in the Northwest Atlantic could disrupt population connectivity and where refugia might form.
- **In plain words**: Deep-sea corals live on the seafloor and cannot move as adults, so they depend on tiny drifting larvae to link populations and recolonize new areas. This study uses computer models to estimate how warming by 2081-2100 could remove suitable coral habitat in the Northwest Atlantic and how that loss would change where larvae can travel. The authors found that the southern areas (Gulf of Mexico and southeastern US) lost more habitat and their connections broke down sooner, while northern populations stayed better connected, and that new potential refuges in the north are unlikely to be reached by larvae under the model settings.
- **Why it matters**: It shows that losing habitat can affect the network linking populations, not just the total area, which matters for judging whether deep-sea species can adapt to warming. Its conclusions depend on the chosen model settings and projections, so the broader implications for other species remain uncertain.
- **Background needed**: - Desmophyllum pertusum: a cold-water reef-forming stony coral living in deep ocean waters.
- Sessile invertebrate: an animal that stays fixed in place as an adult (like corals, sponges).
- Larval dispersal: spread of free-floating young that drift with ocean currents before settling.
- Biophysical modelling: combining ocean circulation simulations with biological traits such as larval survival and timing.
- Habitat suitability model: a statistical model predicting where environmental conditions (temperature, depth, etc.) allow a species to live.
- Connectivity and graph theory: treating populations as nodes and larval exchanges as links, to see which links keep the network intact.
- Climate refugia: places that remain suitable as conditions elsewhere decline.
- Gulf of Mexico (GOM) and Southeast US (SEUS): the southern part of the study region; the Northern Domain is the northern part. · level: research-level

<details><summary>Original abstract</summary>

Climate change will cause loss of suitable habitat for many marine species, resulting in local extinctions, removal of subpopulations and disruption of population connectivity. However, species ranges can also expand with previously unsuitable habitat becoming suitable. For sessile benthic invertebrates, larval dispersal provides the main mechanism for habitat and population connectivity. Biophysical modelling of larval dispersal can be used to quantify dispersal pathways and elucidate potential connections between populations, and when combined with graph theory analyses can evaluate their importance to the stability of the entire network. We use a predictive habitat suitability model for 2081-2100 to simulate habitat loss for the deep-water coral Desmophyllum pertusum over its range in the Northwest Atlantic Ocean. After removing habitat areas predicted to become unsuitable, we simulated larval dispersal for D. pertusum using a high-resolution ocean circulation model. Then, using present-day and future habitat suitability models, we identified areas which could potentially act as climate refugia for D. pertusum in the NW Atlantic, and simulate larval dispersal in reverse to identify potential larval sources for these refugia. Habitat loss was greater in the Gulf of Mexico (GOM) and Southeast United States (SEUS) than in the northern regions of the domain. Bi-directional larval transport between the SEUS and the Northern Domain, and migration from the GOM to the SEUS ceased after 20% and 60% habitat loss, respectively. Strong local retention and connections in the Northern Domain remained throughout the habitat loss simulation, suggesting these populations may be more likely to persist in the face of climate change compared with GOM and SEUS. Potential climate change refugia were numerous in the Northern Domain, extending further north than current D. pertusum records. However, our analyses suggest that larval connectivity to these refugia is unlikely under our modelling parameters. Our results highlight the potential for drastic changes to connectivity in a deep-sea species due to habitat loss, and the importance of considering larval dispersal when assessing the potential for species to colonize newly available habitat.

</details>

### [Meloidogyne Mitochondrial Phylogeny: Establishing a New Species Identification Strategy for Root-Knot Nematodes](https://www.biorxiv.org/content/10.64898/2026.12.11.773295v1)
*El Khatib, M.; Dahlin, P.; Susic, N. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.11.773295 v1 · relevance 0.10

- **In one sentence**: Phylogenetic reconstruction from 126 Meloidogyne mitogenomes across 15 species, identifying a ~5 kb mitochondrial region proposed as a species barcode with a long-PCR and long-read sequencing identification pipeline.
- **In plain words**: Root-knot nematodes are tiny worms that infect a huge range of crops and are hard to tell apart by species, partly because many of them carry multiple copies of their nuclear genes from hybridization. This study used the small, maternally inherited mitochondrial genome of 126 samples from 15 species to build a family tree. It then picked out a roughly 5,000-base stretch that varies enough between species to serve as a practical identifier.
- **Why it matters**: Reliable species identification matters for managing crop pests, and the authors propose a workflow that could be applied to unknown samples. The text does not report field testing, and it notes that the status of Meloidogyne arenaria as a single group is questioned, so the proposed barcode and pipeline still need wider validation.
- **Background needed**: - Root-knot nematodes (genus Meloidogyne) are plant-parasitic roundworms that damage many crops.
- Mitochondria are small energy-producing structures in cells, with their own small genome, usually inherited from the mother.
- Nuclear genes have been hard to use for family trees here because some species are polyploid (carry extra sets of chromosomes), likely from hybridization.
- A phylogeny is a tree showing evolutionary relationships; monophyletic means a species forms one complete branch.
- A DNA barcode is a short standard sequence used to identify species.
- Long-PCR copies a long DNA stretch; long-read sequencing reads long DNA pieces in one pass. · level: intermediate

<details><summary>Original abstract</summary>

Root-knot nematodes (RKNs) belonging to the genus Meloidogyne are arguably among the most damaging polyphagous plant parasites. Phylogenetic relationships using nuclear markers among members of this genus, remain unresolved, mostly because of polyploidy in some species that most likely resulted from interspecific hybridization events. In this study, we assessed whether reconstructing the phylogeny of RKNs based on the maternally inherited mitochondria could overcome the limitations of nuclear markers and resolve relationships among different species. A total of 126 Meloidogyne mitogenomes from 15 different species were assembled from raw sequence data or collected from the NCBI database, followed by annotation and phylogenetic reconstruction using Maximum Likelihood. The results showcase the promising capacity of their mitogenomes to resolve relationships between different species, including those with complex polyploid hybrid genomes. Although most species formed monophyletic groups, the monophyletic status of some, namely Meloidogyne arenaria is questioned. Based on the phylogeny and multiple sequence alignment results, we identified a [~]5 kb region in the mitogenomes that presented a concentration of phylogenetically informative sites. This region constitutes a promising barcode for the accurate identification of these species. Primers were designed for this barcode region followed by successful amplification in representatives from the three main RKNs clades included in this study. This was complemented with in-silico phylogenetic placement of the barcode region on the reconstructed whole mitogenome phylogenetic tree. Based on our results we propose a new pipeline for accurate species identification in RKNs where this [~]5 kb region is amplified via long-PCR in an unknown Meloidogyne sample, sequenced via long-read sequencing and placed on the reconstructed mitogenome tree, allowing reliable species identification.

</details>

## Plant biology

### [MiniBiosphere: Design and Validation of Laboratory Scale Platform for Controlled Environment Plant Research](https://www.biorxiv.org/content/10.64898/2026.12.09.772504v1)
*Konert, G.; Nabuti, J.; Pyytovaara, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772504 v1 · relevance 0.06

- **In one sentence**: MiniBiosphere is a modular, laboratory-scale platform for controlled-environment plant experiments, validated with a lettuce study that used stepped lamp duties and sealed-chamber CO2 exchange measurements.
- **In plain words**: Growing plants indoors under artificial light uses a lot of energy, and researchers need small, well-controlled setups to study how plants respond to those conditions. The authors built a small chamber with eight adjustable light colors, automated watering for each pot, cameras that measure leaf area, and sensors that track carbon dioxide uptake. They tested it on lettuce by stepping the light intensity up and then back down, and the system tracked the plants' CO2 uptake rising and falling with the light.
- **Why it matters**: Indoor farming companies and plant scientists need ways to link plant responses to the actual energy and light settings used, so that cultivation methods can be made more resource-efficient. The text describes a working test setup rather than a new plant finding, so its value lies mainly in giving other labs a tool to build on; the text does not show how well it performs against other systems.
- **Background needed**: - Controlled environment agriculture (CEA): growing crops indoors or in enclosed spaces where light, temperature, water and gases are managed.
- Lamp duty: the fraction of maximum light output a lamp is set to (e.g., 40% duty).
- Photon flux density: how many light particles per second reach a surface, a measure of usable light.
- Far-red and UV-B: light wavelengths beyond the visible red and violet ends of the spectrum, which plants respond to.
- Net CO2 exchange: the balance between CO2 taken up by photosynthesis and CO2 released by respiration, measured here in a sealed chamber.
- Projected leaf area: the area of leaves seen from above in camera images, used as a non-destructive growth measure.
- Chamber leakage and substrate background: gas loss from the sealed chamber and CO2 exchange from the soil or growing medium, which must be separated from plant signals. · level: intermediate

<details><summary>Original abstract</summary>

Controlled environment agriculture (CEA) requires experimental approaches that connect plant physiological responses with environmental treatments and the technical resources required to generate them. Such integration is important for translating fundamental plant research into the development of more efficient cultivation technologies. Here, we present MiniBiosphere, a modular laboratory scale research platform designed to investigate interactions between equipment operation, environmental conditions, and plant responses. The system combines eight independently programmable illumination spectral types ranging from UV-B to far-red, individual pot irrigation, alternative automated imaging configurations, chamber level CO2 exchange measurements, and centralized experimental control and data acquisition. The platform was evaluated with a lettuce (Lactuca sativa L.) experiment using sequential lamp duties of 30%, 40%, 60%, 80%, and 40%. Automated plant imaging enabled non-destructive monitoring of projected leaf area, while environmental measurements documented actual cultivation conditions relative to programmed setpoints. Sealed-chamber CO2 measurements demonstrated the ability to detect changes in net chamber CO2 exchange, with uptake increasing across the increasing illumination settings and decreasing following the return to 40% lamp duty. Additional measurements characterized substrate-containing background CO2 exchange and physical chamber leakage, supporting the interpretation of the physiological measurements. The illumination system was independently characterized through direct electrical power and photon flux density measurements, complemented by an empirical model for estimating power consumption under different spectral channel combinations. Together, these results demonstrate the coordinated operation of MiniBiosphere's principal experimental functions and provide a basis for investigating plant responses alongside the actual environmental conditions and technical requirements of their treatments. The modular architecture supports laboratory research connecting fundamental plant physiology with the development and evaluation of more resource efficient CEA strategies.

</details>

### [Seed-to-seed variance in abscisic acid explains variation in germination within Arabidopsis seed lots](https://www.biorxiv.org/content/10.64898/2026.12.11.773218v1)
*Bezodis, W.; Penfield, S.* · `plant biology` · bioRxiv doi:10.64898/2026.12.11.773218 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, seeds sharing nearby placental attachments to the mother plant show correlated germination, and seed-to-seed variation in abscisic acid (ABA) measured with the ABACUS2 biosensor predicts germination, though the source of that ABA variation remains unclear.
- **In plain words**: Seeds from the same plant, even though they have identical genes, do not all sprout at the same time. This study found that seeds attached near each other on the mother plant tend to germinate in similar ways, and that how much of a plant hormone called abscisic acid (ABA) a seed contains while it matures predicts how well it later germinates. The authors could not yet pin down what causes the differences in ABA between seeds, because their sensor often showed small or non-significant differences between normal and ABA-deficient plants.
- **Why it matters**: Seed dormancy controls when plants sprout, which matters for crop uniformity and for how wild plants spread over time. The work suggests a possible route to more even seed lots, but the text does not show that this has been achieved, and the source of the ABA variation is still unresolved.
- **Background needed**: - Seed dormancy: a seed's temporary refusal to germinate even when conditions look suitable.
- Abscisic acid (ABA): a plant hormone that promotes dormancy and suppresses germination.
- Arabidopsis: a small flowering weed widely used as a model organism in plant research.
- Placental connections: the tissue links through which each developing seed draws nutrients from the mother plant.
- Biosensor: a genetically encoded reporter that changes signal (here, fluorescence) in response to a target molecule, used to estimate its level in tissue.
- Bet-hedging: spreading offspring outcomes over time or space so that some survive unpredictable conditions.
- Genetically identical seeds: seeds with the same genetic makeup, so differences between them arise from other factors. · level: research-level

<details><summary>Original abstract</summary>

During seed set, seeds develop primary dormancy characteristics that disperse progeny in space and time, lower competition between kin, and maximise the fitness of the mother plant. These bet-hedging strategies have an obvious developmental basis in many species, but in species with physiological dormancy, including Arabidopsis and many crops, how genetically identical seeds come to exhibit variation in germination characteristics is unclear. Here we show that seeds that share nearby placental connections to the mother plant have correlated germination outcomes. Furthermore, using the ABACUS2 abscisic acid (ABA) biosensor we reveal that during seed maturation variation in seed ABA levels is predictive of germination performance. However, understanding the source of this ABA variation was confounded by small and often insignificant differences in detected ABA levels between wild type and ABA-deficient genetic backgrounds by ABACUS2. We conclude that understanding the source of ABA content variation between seeds could enable improvements to seed lot uniformity.

</details>

## Bioengineering and synthetic biology

### [Liquid-flow laser capture microdissection enables deep proteomic analysis of archival tissue](https://www.biorxiv.org/content/10.64898/2026.12.07.771818v1)
*Dorka, N.; Schmitt, K.; Meyer, E. L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.07.771818 v1 · relevance 0.05

- **In one sentence**: Eluflow is a single-instrument laser capture microdissection workflow that collects image-selected tissue pieces into a liquid flow cell and multiwell plate, enabling proteomic and low-pass DNA analysis of archival formalin-fixed tissue.
- **In plain words**: Doctors and researchers often want the molecular makeup of one specific small area of a tissue slice, such as a region seen under a microscope. A laser can cut out that area, but the usual method lets the cut pieces drop by gravity, and static electricity or air currents can make them miss the collection tube. This paper describes Eluflow, which keeps the slice enclosed in a flow cell and uses liquid to carry the cut material into a well plate, all on one instrument.
- **Why it matters**: The text reports that collection rose from 53% with gravity to 97% with the flow cell, and that small regions from preserved human spleen gave protein counts (median 2,556) close to standard microdissection (2,666). It may help studies of archived clinical tissue, but the text does not test other tissue types or show clinical outcomes, so its wider value is not yet established.
- **Background needed**: - Tissue slices are often stained and imaged, and a laser cuts out a chosen region (laser capture microdissection).
- Formalin-fixed tissue is standard hospital archival material, but its molecules are chemically cross-linked, making analysis harder.
- Proteomics means measuring the proteins in a sample; "protein groups" are the distinct protein identifications counted.
- Cell equivalents are a rough measure of how many cells' worth of material was collected.
- Low-pass DNA sequencing is a cheap, shallow read of DNA used to detect large gains or losses of chromosome segments (copy-number profiles).
- Collection efficiency is the share of cut pieces that actually reach the collection plate. · level: intermediate

<details><summary>Original abstract</summary>

Resolving the molecular composition of image-defined tissue regions can greatly increase our understanding of disease. Such regions are isolated with laser capture microdissection, but gravity-based collection is sensitive to static charge and airflow. Collection follows imaging, annotation, and dissection, often on separate instruments and software. Here we introduce Eluflow, which runs these steps on one instrument. The workflow is built around a flow cell enclosing the section, with liquid flow carrying excised material to a multiwell plate. On a standard microdissection instrument, collection was 97% with the flow cell and 53% by gravity. Regions of about 40-50 cell equivalents isolated with Eluflow from formalin-fixed human spleen yielded a median of 2,556 protein groups, similar to 2,666 from standard microdissection. From a larger Eluflow-isolated region of about 100-130 cell equivalents, low-pass DNA sequencing gave a genome-wide copy-number profile. We believe Eluflow will ease molecular profiling of image-defined regions in archival tissue.

</details>

### [Zero-shot design of potent and selective MC4R agonists with biased signaling and in vivo activity](https://www.biorxiv.org/content/10.64898/2026.12.10.771778v1)
*Muratspahic, E.; Muratspahic, E.; Sinha, S. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.10.771778 v1 · relevance 0.04

- **In one sentence**: De novo RFdiffusion-designed miniprotein agonists (novocortins) targeting MC4R show biased signaling, cryo-EM structures matching the design models, and an in vivo effect in obese mice, from only 32 tested designs.
- **In plain words**: Researchers used an AI protein-design tool to invent small, made-up proteins that switch on a receptor in the brain called MC4R, which helps regulate appetite and body weight. They tested only 32 designs and found three that activate the receptor, two of which work strongly and act only on this receptor among those tried. One of them also produced a physiological effect in obese mice.
- **Why it matters**: It suggests that computer-designed proteins can yield receptor drugs with a chosen activity profile without screening huge libraries, which may matter for obesity treatments. The text does not establish how these compare with existing drugs or whether they would be safe or practical therapies.
- **Background needed**: - GPCRs (G protein-coupled receptors): cell-surface sensors that relay signals inside cells; a large share of approved drugs target them.
- MC4R (melanocortin 4 receptor): a receptor involved in appetite and energy balance; a target for obesity research.
- Agonist: a molecule that activates a receptor; a full agonist produces the maximal response.
- Miniprotein: a small, compact engineered protein, far smaller than typical antibodies.
- De novo design: building proteins from scratch with computation rather than modifying natural ones. RFdiffusion is an AI tool for generating protein structures.
- Biased signaling: a receptor activated in ways that favor some internal signal pathways (here cAMP and beta-arrestin-2) over others (ERK, RhoA).
- cAMP, beta-arrestin, ERK, RhoA: intracellular messengers and pathways used to read out receptor activity.
- Cryo-EM: a method for determining 3D molecular structures from frozen samples.
- Nanomolar potency: effective at very low concentrations (billionths of a mole per litre). · level: research-level

<details><summary>Original abstract</summary>

De novo protein design has enabled the generation of miniproteins targeting G protein-coupled receptors (GPCRs), but designing agonists with desired pharmacological properties remains challenging and often requires screening large miniprotein libraries or optimizing initially identified binders. Here, we introduce novocortins (NVCs), a class of de novo miniprotein agonists targeting the melanocortin 4 receptor (MC4R). Using free RFdiffusion and experimentally testing only 32 designs, we identify three agonists, of which NVC4-20 and NVC4-3 are full agonists with nanomolar potencies and no detectable activity at the other melanocortin receptors tested. Both agonists robustly activate cAMP signaling and recruit {beta}-arrestin-2, while eliciting limited ERK and RhoA activation compared with an endogenous MC4R agonist. Cryo-EM structures of both agonists bound to MC4R closely match their design models. NVC4-3 also produces a physiological response in an obese mouse model. Our results indicate that de novo protein design can yield GPCR miniprotein agonists with favorable pharmacological profiles from a limited number of experimentally tested designs.

</details>

## Mathematical biology (arXiv)

### [Disjointed aging-associated transcriptomic changes and local cell-type fraction shifts across mammals and invertebrates](https://arxiv.org/abs/2612.19563)
*Abolfazl Alipour* · `q-bio.GN` · arXiv:2612.19563v1 · relevance 0.06

- **In one sentence**: A multi-angle reanalysis of aging transcriptomes across human, mouse, fly, and worm finds that aging changes are local rather than uniform: some cell types shift in share, and heart and blood cells concentrate expression on fewer genes, but these patterns do not repeat across organs or species.
- **In plain words**: This paper asks whether aging looks the same in every cell type, organ, and animal. The authors compared gene activity in single cells and the mix of cell types from young and old humans, mice, flies, and worms. They found that aging changes were small, varied, and specific to certain tissues and species rather than one shared pattern.
- **Why it matters**: It challenges the idea of a single universal aging signature, which matters for how aging is studied and for any attempt to target it. Because the authors describe their brain results as exploratory and single-cohort, and their follow-up cohorts did not reach corrected significance, the findings should be read as suggestive rather than settled.
- **Background needed**: - Transcriptomics: measuring which genes are active in cells, usually by counting RNA molecules.
- Single-cell data: gene activity measured cell by cell, which lets researchers sort cells into types.
- Cell-type fraction: the share of a tissue made up by each cell type.
- Shannon entropy: a measure of how spread out or evenly distributed activity is across many genes; lower values mean activity is concentrated on fewer genes.
- Hellinger distance: a number that measures how different two overall profiles are.
- Multiple-testing correction: an adjustment that reduces false positives when many comparisons are made at once.
- Replication: repeating a finding in independent groups of samples to check it holds. · level: research-level

<details><summary>Original abstract</summary>

Aging may not share one uniform signature across cell types, tissues, organs, and species. We tested this from four angles: within-cell concentration of transcription on certain genes, agreement of gene changes across cell types, tissues, and species, changes in cell-type fractions, and whole-profile drift. Data cover maturity to old age in humans (30 to 97 years) and mice (18 to 30 months), plus fly and worm. Within single cells, expression concentrated on fewer genes with age in human heart and blood: spread and mature-silent ectopic counts fell in both, and Shannon entropy fell in blood. In brain the pattern did not hold: no overall change across 21 cell types, and microglia, the one significant type, moved the other way in this exploratory single-cohort analysis. Agreement of transcriptomic signatures within one tissue held in mouse, fly, and worm, but not in human. Across tissues it held only in fly. In mouse-human pairs, genes and functions went in opposite directions more often than chance allows. Cell-type fractions shifted in few types except in fly, where the signal was broad: of 577 fractions tested (114 mouse, 285 human, 162 fly, 16 worm), 39 passed correction. Three mammalian types passed prespecified internal sensitivity checks: human brain L6b glutamatergic neurons, oligodendrocytes, and oligodendrocyte precursor cells. None reached corrected significance in three smaller independent follow-up cohorts. Twenty fly types and one worm cluster also passed every check that could be run. Whole-profile drift, measured by Hellinger distance, showed no significant change. Our data suggests that aging may act locally: a few cell types change in share, and heart and blood cells concentrate expression on fewer genes instead of growing noisier and neither pattern repeats across organs or species.

</details>

### [Dynamics of spatially-embedded neuronal networks with distant-dependent synaptic delays](https://arxiv.org/abs/2612.20865)
*Cristina Masoller, Jordi Soriano, Bruno R. R. Boaretto* · `q-bio.NC` · arXiv:2612.20865v1 · relevance 0.06

- **In one sentence**: A simulation study of two-dimensional networks of Hodgkin-Huxley neurons, with synaptic transmission delays set by inter-neuron distance, examining how coupling strength, network extent and signal propagation speed shape synchronization and spatial phase correlations.
- **In plain words**: This paper asks how the time it takes for signals to travel between nerve cells, which depends on how far apart they sit, affects whether a flat cluster of cells, like a lab-grown neuron culture, fires in step. Using computer simulations of many model neurons placed on a plane, the authors report several regimes, from highly synchronized firing to locally organized but globally disordered activity. They also identify two propagation speeds linked to when synchronization first appears and when it lasts.
- **Why it matters**: The text suggests that a global synchrony measure can miss spatial structure that distance-dependent phase correlations reveal, which matters for interpreting activity recorded from cultures. The work is purely computational as described, so its relevance to real tissue or cultures is not established by the text alone.
- **Background needed**: - Neurons communicate through synapses; signals take time to cross, and the delay can grow with distance.
- Hodgkin-Huxley model: a standard mathematical description of how a neuron's voltage and ion currents evolve to produce spikes.
- Synchronization: neurons firing at the same time or in a coordinated rhythm.
- Kuramoto order parameter: a single number between 0 and 1 measuring how aligned the phases of oscillators are across a whole network.
- Phase correlation: how similar the timing of oscillations is between pairs of cells, here tracked as a function of their distance.
- In vitro culture: neurons grown in a dish, often spread roughly flat, which gives the planar geometry modeled here.
- Propagation velocity: the assumed speed of signals along connections, which sets the delay. · level: research-level

<details><summary>Original abstract</summary>

Understanding the role of synaptic delays and spatial embedding in the dynamics of neural networks is crucial for advancing neuroscience applications. Here, we study how transmission delays and connectivity are linked by the geometry of a neuronal culture. We model a two-dimensional network of Hodgkin-Huxley neurons to represent the spatially embedded planar geometry of an in vitro culture. We find that the collective dynamics depends on the synaptic coupling strength, the spatial extent of the network, and the timescale of signal propagation. The results reveal distinct dynamical regimes, including highly synchronized activity and locally structured but globally incoherent dynamics. In particular, distance-dependent phase correlations unveil spatial organization that is not detected by the global Kuramoto order parameter. By systematically varying the coupling strength and propagation velocity, we identify two characteristic velocities, v_star and v_dagger, associated with the emergence and persistence of synchronization. Taken together, our results highlight the importance of explicitly incorporating spatial embedding and distance-dependent transmission delays when investigating collective dynamics of neural networks.

</details>

## Epidemiology

### [Estimating human-animal contact patterns relevant to zoonotic disease transmission in the general population](https://www.medrxiv.org/content/10.64898/2026.12.11.26370203v1)
*Gonzalez, J.; Debin, M.; Dommergues, L. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370203 v1 · relevance 0.04

- **In one sentence**: A nationwide French online survey of 7,815 people in 2025 quantifies how often members of the general population touch animals, with regression models and contact matrices to inform zoonotic transmission risk assessment.
- **In plain words**: Diseases that jump between animals and people depend partly on how often people actually come into contact with animals, but most past studies looked only at high-risk groups such as farm or clinic workers. In this study, researchers surveyed people across France online in 2025 about their daily contacts with pets and farm animals. They found that about two-thirds reported some contact on a given day, mostly with pets, and that work settings led to many more contacts than non-work settings.
- **Why it matters**: Estimating contact in the general population, not just in high-risk groups, gives a baseline for judging how much zoonotic disease risk ordinary people face. The text presents this as a benchmark for later, more specific studies; its direct link to any particular outbreak is not stated.
- **Background needed**: - Zoonotic pathogen: a microbe that can pass between animals and humans.
- Human-animal contact: any touching or close interaction with an animal, here recorded by daily survey responses.
- Regression model: a statistical method that estimates how factors (age, work setting, animal type) relate to the number of contacts.
- Contact matrix: a table showing how many contacts different groups of people have with different animal types, used in transmission modelling.
- Median range: a typical value and spread of contact counts; the text reports these for adults working with domestic ruminants (cattle, sheep, goats).
- Online survey: self-reported data, so results depend on what participants remembered and chose to report. · level: intermediate

<details><summary>Original abstract</summary>

Accurately evaluating zoonotic pathogen transmission requires formally quantifying human-animal contacts. Current studies focus on high-risk groups and lack quantitative information, hindering assessment of zoonotic transmission risk for the general population. Here, we collected data on human-animal contacts nationwide in France in 2025 using online surveys, fitted a series of statistical regression models to estimate the number and determinants of human-animal contacts, and produced relevant contact matrices. Out of 7,815 participants, 68.3% reported have contact on a given day. Most contacts occurred with pets (87.1%), although contacts with a diversity of farm animals were also reported. Animal touching occurred mainly at home with pets, similarly for all age groups, while an increased number of contacts occurred in occupational settings, particularly for those working in the animal health, conservation, training and breeding sectors. Contacts were 1.7 and 3.9 times higher in the occupational group compared with the non-occupational group, for cats and dogs respectively, with the non-occupational group touching one animal or less on a given day. Regarding farm animals, the number of contacts peaked for adults working with domestic ruminants (median range 5.5-22.2), whilst most non-occupational contacts concerned poultry. We illustrate that large-scale data collection on human-animal contacts from the general population can improve zoonotic transmission risk assessment, and provides a benchmark to investigate further specific subgroups or socio-cultural settings.

</details>

## Infectious diseases

Nothing notable this time.

## Public and global health

### [Hypertensive disorders of pregnancy and adverse maternal and offspring outcomes: A population-based cohort in five African and Asian countries](https://www.medrxiv.org/content/10.64898/2026.12.10.26370155v1)
*Ali, N. B.; Jadaun, A. S.; Kaluba, L. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.10.26370155 v1 · relevance 0.05

- **In one sentence**: A population-based cohort of 15,734 pregnant women in India, Pakistan, Ghana, Kenya and Zambia estimates how often hypertensive disorders of pregnancy occur and how severity and early versus late onset of preeclampsia relate to maternal and infant outcomes.
- **In plain words**: This study looks at high blood pressure during pregnancy in five lower-income countries in Africa and South Asia. The researchers followed pregnant women from early pregnancy and compared those who developed high blood pressure, and different forms of it, with those who did not. They found that the condition was common and varied by place, and that the more severe forms, especially preeclampsia that starts early in pregnancy, were linked to worse outcomes for both mother and baby.
- **Why it matters**: High blood pressure in pregnancy is a major cause of illness and death for mothers and babies, and much of the evidence comes from wealthier countries. The paper adds multi-country data from settings where it is less well studied, which may help guide screening and care planning, though the text does not itself describe specific programmes.
- **Background needed**: - Hypertensive disorders of pregnancy (HDP): blood pressure problems that start in pregnancy, including chronic hypertension (high blood pressure present before pregnancy), gestational hypertension (new high blood pressure after about 20 weeks without protein in urine), and preeclampsia (high blood pressure with signs of organ strain, often protein in urine).
- Preeclampsia with severe features: a more dangerous form with markers such as very high blood pressure or organ involvement.
- Early-onset (before 34 weeks) versus late-onset (34 weeks or later) preeclampsia: timing is used as a marker of severity.
- Cohort study: following a defined group of people over time to see what outcomes follow from an exposure.
- Relative risk (RR): how many times more likely an outcome is in one group compared with another; 95% confidence intervals show the range of uncertainty.
- Outcomes include cesarean delivery, postpartum bleeding, anemia, depression, preterm birth, low birth weight, small size for gestational age, stillbirth, and perinatal/neonatal death.
- Observational design: associations are not proof that the conditions cause the outcomes. · level: intermediate

<details><summary>Original abstract</summary>

Importance: Hypertensive disorders of pregnancy (HDP) are a leading cause of maternal and perinatal morbidity. However, evidence on HDP burden, severity, and timing of onset in low- and middle-income countries (LMICs) is limited. Objective: To estimate the prevalence of HDP and assess associations of HDP severity subtypes and timing of onset with adverse maternal and offspring outcomes in sub-Saharan Africa and South Asia. Design, Setting and Participants: Population-based cohort study of 15,734 pregnant women enrolled <20 weeks' gestation from sites in India, Pakistan, Ghana, Kenya, and Zambia. Exposures: HDP severity subtypes (chronic hypertension, gestational hypertension, preeclampsia with and without severe features) and timing of onset of preeclampsia (early onset (<34 weeks) and late onset ([&ge;]34 weeks)). Main Outcomes and Measures: Maternal outcomes were cesarean delivery, postpartum hemorrhage, anemia, and depression. Offspring outcomes were preterm birth, low birth weight, small for gestational age, stillbirth, and perinatal and neonatal death. Associations were estimated using multivariable-adjusted regression models. Results: The prevalence of any HDP varied substantially across sites, from 4.5% in North India to 20.4% in Zambia. The risks of adverse maternal and perinatal outcomes increased with HDP severity and were highest for preeclampsia with severe features. Compared to no HDP, preeclampsia with severe features was associated nearly all adverse outcomes, including a greater risk of postpartum hemorrhage [RR: 1.89 (95% CI: 1.35, 2.63)], stillbirth [RR: 4.75 (95% CI: 2.56, 8.78)], perinatal mortality [RR: 3.92 (95% CI: 2.70, 5.68] and neonatal mortality [RR: 3.04 (95% CI: 2.10, 4.39)]. The absolute risk of perinatal mortality was 38.5% for early-onset preeclampsia compared with 6.0% with late-onset preeclampsia [RR: 6.36 (95% CI: 3.06, 13.23)]; with stronger magnitude in African [RR: 10.02 (95% CI: 5.06, 19.82)] as compared to Asian sites [RR: 2.64 (95% CI: 1.06, 6.62)]. Conclusions: In this multi-country population-based cohort study, HDP prevalence varied across settings, and all HDP subtypes were associated with adverse maternal and perinatal outcomes, particularly severe and early-onset preeclampsia. Public health approaches to prevent HDPs, identify high-risk pregnancies, slow disease progression, and strengthen care may improve maternal and offspring outcomes.

</details>

### [Provider costs of BPaL/L for Drug-resistant tuberculosis in South Africa: estimates for primary health care versus hospital-based care](https://www.medrxiv.org/content/10.64898/2026.12.09.26370107v1)
*Modiba, K.; Hirasen, K.; Howell, P. et al.* · `health economics` · medRxiv doi:10.64898/2026.12.09.26370107 v1 · relevance 0.03

- **In one sentence**: A costing study estimating public-provider cost per patient completing the 6-month BPaL/L regimen for drug-resistant TB in South Africa, comparing primary health care outpatient care, TB focal-point outpatient care, and hospital-to-outpatient transfer pathways, using both guideline-based (normative) and routine-practice (positive) cost approaches.
- **In plain words**: South Africa changed its guidelines in 2023 to treat drug-resistant tuberculosis with a shorter, six-month combination of four medicines. This paper asks how much that treatment costs the public health system depending on where the patient is cared for: at a local clinic, at a hospital-based TB unit, or starting in hospital and then continuing at a clinic or unit. The authors estimated costs from guidelines, a national patient register, interviews and public salary and price lists.
- **Why it matters**: Budget planners need realistic per-patient cost figures to allocate money under the new guidelines, and the paper suggests clinic-based outpatient care is cheaper than the alternatives. The gap between guideline-based and routine-practice estimates also points to weak routine cost data, which may matter for other countries setting similar budgets.
- **Background needed**: - Tuberculosis (TB) is a bacterial lung infection; drug-resistant TB (DR-TB) does not respond to standard first-line drugs and needs longer, stronger treatment.
- Rifampicin-resistant TB (RR-TB) is a common form of DR-TB; MDR and pre-XDR are more severe drug-resistant categories.
- BPaL/L is a six-month regimen of bedaquiline, pretomanid, linezolid and levofloxacin.
- "Provider cost" means the cost to the health service of delivering care, not the patient's costs.
- Normative costing uses what the guidelines say should happen; positive costing uses what routinely happens in practice.
- A TB focal point is a designated TB treatment unit, typically within a hospital setting.
- Figures are in US dollars; the abstract reports averages per patient, with cost shares by category (drugs, staff, and so on).
- The text is an abstract only, so details of assumptions and sample sizes are not available here. · level: intermediate

<details><summary>Original abstract</summary>

In 2023, South Africa implemented the Rifampicin-resistant Tuberculosis (RR-TB) clinical guidelines for the treatment of RR, multi-drug resistance (MDR), and pre-extensive drug resistance Tuberculosis (XDR-TB) replacing longer regimens with a 6-month BPaL/L regimen (bedaquiline, pretomanid, linezolid, and levofloxacin). To better inform budgeting and resource allocation for drug-resistant TB (DR-TB) under the new clinical guidelines, we set out to estimate the average provider cost per client completing BPaL/L under two care pathways: 1) as an outpatient at a primary healthcare (PHC) facility or a hospital's TB focal point; and 2) inpatient initiation at a hospital followed by outpatient treatment continuation at PHC or at a TB focal point. Costs were estimated from a public-provider perspective using a normative (i.e. guideline-based) and, where feasible, a positive (i.e. observed routine-practice) costing approach. Resource use data were collected from the RR-TB clinical guidelines, the national electronic DR-TB register (EDRWeb), and stakeholder interviews, while cost data was collected from public sector salaries and health product price lists. Average cost per treatment pathway was disaggregated according to TB treatment service delivery components (staff, drugs, TB diagnostic tests, other laboratory tests, radiology, electrocardiogram test, overheads, and equipment) and expressed in USD currency. Using the normative approach, the average treatment cost per PHC outpatient was estimated at $1,801, compared to $1,543 under the positive approach. Drugs and staff were key cost drivers, contributing 36% and 34%, respectively, under the normative approach, and 43% and 39% under the positive approach. For outpatients receiving treatment at TB focal points, average cost per client was estimated at $2,074 normatively. Treatment cost per hospitalised patient transferred to a TB focal point to continue treatment as outpatient was $4,361 normatively and $4,112 for PHC transfer. Our analysis consistently indicates lower provider-cost estimates for PHC-based outpatient care compared to outpatient care at the TB focal point and inpatient-to-outpatient treatment continuation at PHC. Differences between guideline-based and implementation-based costing highlighted gaps in routine care data.

</details>

## Psychiatry and neurology

### [Determinants of quality of life in patients with well-controlled epilepsy: disutilities of antiseizure medications versus seizures](https://www.medrxiv.org/content/10.64898/2026.12.09.26370076v1)
*Kim, A. S.; Diora, S.; Rudy, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.09.26370076 v1 · relevance 0.07

- **In one sentence**: A survey of 336 seizure-free adults with epilepsy (or their caregivers) used time trade-off questions to compare how much seizures versus antiseizure medications (ASMs) reduce quality of life, and how much this varies between people.
- **In plain words**: People with epilepsy who have been seizure-free for a long time sometimes consider stopping their seizure medicines to cut down on side effects and daily burden. This study asked 336 people (or their caregivers) to rate, in years of perfect health, how much occasional seizures and taking medication each lowered their quality of life. Seizures were rated as the bigger burden, though answers varied widely from person to person.
- **Why it matters**: Deciding whether to stop medication is a real trade-off, and this study puts rough numbers on one side of it (seizures versus drug burden) to inform later decision models. The text does not show how these ratings relate to actual outcomes of stopping medication, so its direct clinical impact is not established.
- **Background needed**: - Epilepsy: a long-term condition causing recurrent seizures; patients are often treated with antiseizure medications (ASMs).
- Deprescribing: deliberately reducing or stopping a medicine.
- Quality of life (QoL): how well someone feels able to live day to day.
- Time trade-off: a survey method asking how many years of perfect health would be equal to 10 years in a given health state; 10 means no loss, 0 means worst possible.
- Disutility: the loss of value or wellbeing a health state causes.
- Generalized linear model: a statistical method used here to find factors linked with the ratings.
- Median and interquartile range (IQR): the middle value and the middle 50% spread of answers.
- Driving restrictions: the survey's health states included them, since seizures often limit driving. · level: intermediate

<details><summary>Original abstract</summary>

Objective: Antiseizure medications (ASMs) have pros and cons. Following a prolonged period of seizure-freedom, low-risk patients may consider discontinuing ASMs to reduce treatment burden. Rational decision-making requires weighing the magnitude of risks and benefits. We measured the impact of seizures versus ASMs on quality of life and how this varied across patients. Methods: We surveyed patients with epilepsy (or caregivers) who were 18+ years old and 1+ year seizure free. We measured the impact on quality of life by administering four time trade-off questions, one for each combination of +/- occasional seizures with driving restrictions and +/- ASMs. We asked: "How many years in perfect health would be equal to 10 years in this health state?" Responses could range from 0 (worst possible) to 10 (best possible). Analyses included generalized linear models with log link. Results: There were 336 respondents. The median patient age was 42 (interquartile range [IQR] 29-61), the median years seizure-free was 3.3 (2.0-7.1), and 181 (54%) females. Median (IQR) responses were: 10.0 (IQR 9.0-10.0) for the state with neither seizures nor ASMs, 10.0 (IQR 8.0-10.0) for only ASMs, 7.0 (IQR 5.0-9.0) for only seizures, and 5.0 (IQR 3.0-8.0) for both seizures and ASMs. Seizures reduced mean responses by 2.9 years (95% confidence interval [CI] 2.6-3.1). ASMs reduced mean responses and 0.4 years (95% CI 0.3-0.5). Considerable variation existed (ASM effects ranged from -10.0 to +10.0: seizure effects ranged from -10.0 to +7.0). Older age and desire to maximize medical care were associated with less ASM-related detriment to quality of life (p<0.05). The strongest predictors of seizure-related detriment were differences between survey sites (p<0.05). Significance: Seizures were rated worse than ASMs, though considerable heterogeneity existed. These results will inform future decision analytic modeling quantifying the benefit or harm of deprescribing in different populations.

</details>

### [Depressive symptoms and brooding shape sleep links with amyloid and cognition](https://www.medrxiv.org/content/10.64898/2026.12.11.26370226v1)
*Montagne, B.; Marchant, N. L.; Leyrit, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370226 v1 · relevance 0.06

- **In one sentence**: In 90 older adults (63 with follow-up), subclinical depressive symptoms and ruminative brooding, but not anxiety, moderated links between sleep measures and amyloid deposition, gray matter, and cognition, with a distinct pattern for worry.
- **In plain words**: This study asks whether a person's mood and tendency to dwell on negative thoughts change how poor sleep relates to early signs of Alzheimer's disease. Researchers measured sleep overnight, brain scans for amyloid (a protein linked to Alzheimer's) and brain tissue volume, and thinking skills in 90 people around age 69. They found that poor sleep was linked to more amyloid and to decline in planning and problem-solving skills mainly in people with mild depressive symptoms or high brooding.
- **Why it matters**: It suggests that mood and repetitive thinking could help identify which people with poor sleep are at higher risk for Alzheimer's, which may matter for prevention. The sample is small and the design is observational, so these are associations that would need confirmation in larger studies before any clinical use.
- **Background needed**: - Alzheimer's disease is a brain disease marked by amyloid buildup and loss of brain tissue over time.
- Polysomnography is an overnight sleep study measuring sleep duration, efficiency, fragmentation, and REM (dream) sleep.
- Florbetapir-PET is a brain scan that detects amyloid.
- Moderation means a third factor (here mood or rumination) changes how strong the link between two other factors is.
- Brooding is passive, repetitive dwelling on distress; worry is repetitive anxious thinking about future problems.
- Subclinical symptoms are mild symptoms below the threshold for a diagnosis.
- The study has 90 participants, and only 63 had cognitive follow-up over about 4.6 years, so results are preliminary. · level: research-level

<details><summary>Original abstract</summary>

Objective: Sleep alterations may constitute a modifiable risk factor for Alzheimer's disease (AD), but their associations with early disease biomarkers are heterogeneous. We investigated whether subclinical depressive and anxiety symptoms and repetitive negative thinking (RNT, including brooding and worry) moderate these associations. Methods: Ninety participants (69.1{+/-}3.4 years; 62 women) from the Age-Well study underwent cognitive and psychoaffective assessments, polysomnography, MRI, and Florbetapir-PET. Multiple linear regressions examined whether psychoaffective symptoms (Geriatric Depression Scale, State-Trait Anxiety Inventory) and RNT (Rumination Response Scale-brooding score, Penn State Worry Questionnaire) moderated the associations between sleep and AD biomarkers (gray matter volume and amyloid burden in AD-vulnerable regions) or cognition (including changes in cognitive function over a mean follow-up of 4.6 years in a subsample of 63 participants). Results: Poorer sleep (e.g., shorter sleep duration, lower sleep efficiency, greater sleep fragmentation, lower rapid eye movement [REM] sleep proportion) was associated with greater amyloid deposition and decline in executive functioning, only in participants with depressive symptoms or higher brooding levels (all interactions p<.05). A distinct, more isolated pattern emerged for worry: at higher levels of worry, greater REM sleep theta power was associated with poorer baseline attention/processing speed, while more frequent awakenings were associated with a more favorable cognitive trajectory (both interactions p<.04). Anxiety symptoms did not moderate sleep-brain or sleep-cognition associations. Interpretation: Mild depressive symptoms and higher ruminative brooding shape the associations between poor sleep, brain health, and cognition. These findings may inform future prevention interventions and help identify individuals at higher AD risk.

</details>

## Oncology

### [Genomic-Informed Risk Stratification in T-Cell Lymphoma: Methodological Lessons from an Exploratory Analysis](https://www.medrxiv.org/content/10.64898/2026.12.10.26370159v1)
*Zbysinski, T. J.; Islam, N.; Haverkos, B.* · `oncology` · medRxiv doi:10.64898/2026.12.10.26370159 v1 · relevance 0.04

- **In one sentence**: A small exploratory reanalysis of 65 publicly available peripheral T-cell lymphoma patients tests whether gene-mutation profiles, rather than standard clinical scores, can sort patients by progression-free survival, with TP53 and TET3 alterations flagged as adverse.
- **In plain words**: This paper looks at a rare, aggressive type of blood cancer called peripheral T-cell lymphoma, and asks whether the genetic changes in a patient's tumor can predict how long they stay free of progression. The authors reanalyzed existing data from 65 patients and sorted them into risk groups based on their mutations. They report that mutations in TP53 and TET3 were linked to worse outcomes, while the two standard clinical scoring systems did not separate patients well.
- **Why it matters**: Standard risk scores in this lymphoma type discriminate poorly, so a genetics-based approach could matter if it holds up. The study is small, its results were tested only in the same patients used to build the model, and the authors themselves say external validation in larger cohorts is needed, so its main value is as a methods template for now.
- **Background needed**: - Peripheral T-cell lymphoma (PTCL): a group of aggressive cancers of immune T-cells, with several subtypes.
- Prognostic index: a scoring system using clinical features to estimate patient outcome; IPI and PIT are two such scores.
- Progression-free survival (PFS): the time until the disease grows or returns, or the patient dies.
- Cox regression: a statistical model relating features to the timing of an event; a hazard ratio (HR) above 1 means higher risk.
- Ridge penalty and bootstrap: techniques that stabilize estimates in small samples and gauge their uncertainty by resampling.
- Targeted sequencing (MSK-IMPACT): a test reading a panel of cancer-related genes in a tumor.
- Overfitting risk: when a model is built and tested on the same data, results can look better than they would elsewhere. · level: research-level

<details><summary>Original abstract</summary>

Background: Clinical prognostic indices such as the International Prognostic Index (IPI) and the Prognostic Index for T-cell lymphoma (PIT) discriminate poorly in peripheral T-cell lymphoma (PTCL), and subtype-specific models are limited by small samples. Methods: We reanalyzed a publicly available PTCL cohort from cBioPortal, restricted to 65 prospectively enrolled patients with MSK-IMPACT sequencing at diagnosis. Clinical and genomic features were screened with univariable Cox regression (P < .20) and entered into a subtype-adjusted, ridge-penalized Cox model with 1,000 fractional random-weight bootstrap replicates. Alterations whose 80% CI excluded 1 were labeled adverse or favorable, and a simple rule assigned patients to Favorable, Intermediate, or Adverse groups. Missing IPI and PIT inputs were imputed with a Super Learner-based approach. Results: TP53 (HR, 1.72; 80% CI, 1.33-2.08) and TET3 alterations were adverse, and no favorable alterations were identified. Ten patients were classified as Adverse (median progression-free survival [PFS], 5.20 months) and 55 as Intermediate (35.40 months; log-rank P < .001). Neither IPI nor PIT separated PFS (P = .24 and .86). Conclusions: Interpretable, subtype-agnostic genomic risk stratification is feasible in PTCL. This exploratory analysis, derived and evaluated in the same cohort, is intended as a replicable methods template and requires external validation in larger cohorts.

</details>

## Health informatics and medical AI

Nothing notable this time.

## Econometrics and applied economics

### [A Covariance Structure Approach to Identification and Estimation in Short Linear Panel Regressions with Dynamics, Endogeneity, and Interactive Fixed Effects](https://arxiv.org/abs/2612.21272)
*Kazuhiko Hayakawa, Takashi Yamagata* · `econ.EM` · arXiv:2612.21272v1 · relevance 0.13

- **In one sentence**: The paper shows that short linear panel regressions with lagged dependence, endogenous regressors, and interactive fixed effects are locally identified from second-moment (variance and covariance) restrictions alone, and proposes a quasi-maximum likelihood estimator built on those restrictions.
- **In plain words**: Economists often track the same people or firms over a few time periods and want to measure how one factor affects another, while unobserved shared shocks and feedback muddy the picture. This paper asks whether the underlying effects can be recovered just from how the observed variables vary and move together over time, without picking external instruments. The authors report that they can, locally, and that a few hidden parameters need a simple reparametrization to be pinned down. They also test their estimator in simulations.
- **Why it matters**: Short panels with endogeneity and unobserved common shocks are a common and hard setting, and the claim that instruments are not needed for identification is a substantive methodological point. Its practical weight depends on the asymptotic and simulation results, which the summary text does not detail, so the strength of the contribution is not fully judged here.
- **Background needed**: - Panel data: repeated observations of the same units over a few time periods.
- Endogeneity: when an explanatory variable is correlated with the error term, so ordinary regression is biased.
- Instrumental variables (IV) and GMM: standard tools that use outside variables to handle endogeneity.
- Interactive fixed effects: unobserved shocks that affect units differently over time, more general than simple unit or time effects.
- Identification: whether the parameters are uniquely determined by the data distribution in the limit.
- Second moments: variances and covariances of the variables.
- Quasi-maximum likelihood: an estimation method that maximizes a likelihood function that may be misspecified. · level: research-level

<details><summary>Original abstract</summary>

We study identification and estimation in short linear panel regression models that allow for dynamics, endogenous regressors, and interactive fixed effects. We show that the structural parameters are locally identified using only second-moment information on the dependent and explanatory variables, even in the presence of endogeneity. Our approach is based on the covariance structure of the observed variables, and neither identification nor estimation requires instruments to be selected or constructed. Instead, the restrictions on the variances and covariances of the dependent and explanatory variables are used jointly, including the restriction that the regressors are uncorrelated with future innovations, which underlies IV and GMM estimators. We also show that the parameters that determine the covariances between the regressors and the error term in the last few periods are not identified, and we resolve this problem by an innocuous reparametrization. Building on this identification result, we propose a quasi-maximum likelihood estimator that exploits these second-moment restrictions and derive its asymptotic properties. Monte Carlo simulations illustrate the finite-sample performance of the proposed approach.

</details>

### [ssiv: Shift-Share Instrumental Variables in Python](https://arxiv.org/abs/2612.20221)
*Serik Iskakov* · `econ.EM` · arXiv:2612.20221v1 · relevance 0.09

- **In one sentence**: The paper presents ssiv, an open-source Python package that implements exposure-robust inference, Rotemberg weights, share-as-instrument estimators, and the diagnostic checklists of Borusyak, Hull and Jaravel for shift-share (Bartik) instrumental variable designs.
- **In plain words**: Researchers often estimate the effect of a regional change by combining national industry shocks with how exposed each region is to those industries; this combined tool is called a shift-share instrument. The paper describes a free Python software package that brings together the methods for these instruments, which until now were spread across several R and Stata packages. The author reports checking the package against 211 published numbers, of which 210 matched to the printed precision and one differed by 0.05 in its last digit.
- **Why it matters**: Shift-share instruments are widely used in labor and regional economics, and the text says that conventional standard errors can be too small for them, so having the correct diagnostics in one accessible tool may help applied researchers. The text does not show how much this will change practice, so its impact beyond convenience is unclear.
- **Background needed**: - Instrumental variables: a method that uses an outside factor to isolate cause-and-effect when ordinary comparisons are confounded.
- Shift-share (Bartik) instrument: national sector-level shocks weighted by each region's past exposure to those sectors.
- Standard errors: the estimated uncertainty around an estimate; if they are too small, results look more certain than they are.
- Rotemberg weights: numbers showing which sectors drive the overall estimate.
- Exposure-robust inference: uncertainty calculations that account for the shared structure of exposure shares.
- Software package: a reusable code library; here it is written in Python and is open source. · level: research-level

<details><summary>Original abstract</summary>

Shift-share (Bartik) instruments combine sector-level shocks with regional exposure shares. Recent econometric work has shown that such instruments can identify causal effects in two different ways, through many as-good-as-random shocks or through exogenous shares, that conventional standard errors are too small, and that each route comes with its own diagnostics; Borusyak, Hull and Jaravel (2025) condense these results into two practical checklists. The tools that implement them are spread over several R and Stata packages. This paper describes ssiv, an open-source Python package that implements exposure-robust AKM and AKM0 inference, shock-level estimation, Rotemberg weights, estimators that use the shares as instruments, and the balance tests and shock summaries of both checklists, with formula syntax, absorbed fixed effects and publication tables. We validate the package against 211 numbers published with ShiftShareSE, ssaggregate, Goldsmith-Pinkham, Sorkin and Swift (2020) and Borusyak, Hull and Jaravel (2022): 210 agree to the printed precision, and the remaining one differs by 0.05 in its last digit. On the Autor, Dorn and Hanson (2013) data, both checklists take about forty lines of Python and run in a few seconds.

</details>

## Economic theory

### [Joint Mechanism and Information Design: Information, Incentives, and Economic Coordination](https://arxiv.org/abs/2612.19578)
*Guoqiang Tian* · `econ.TH` · arXiv:2612.19578v1 · relevance 0.16

- **In one sentence**: A theoretical paper that jointly designs the mechanism (rules for trade or decisions) and the information structure (who learns what, and what gets disclosed or verified) under hidden information, hidden actions, and partial verification, with results on revelation, incentive characterization, and institutional substitutability.
- **In plain words**: The paper asks how institutions should be designed when both the rules for making decisions and the information available to people are chosen together, rather than separately. The authors state that they establish a revelation principle, characterize joint incentive conditions, and derive a verification-adjusted version of the standard "virtual surplus" measure under quasilinearity and regularity. They also say that finite conditional disclosure keeps a linear-programming structure, and they illustrate the framework with applications to AI oversight, fund ratings, and procurement.
- **Why it matters**: It offers a unified framework connecting information design and mechanism design, which are often studied separately, and it claims to say when institutional tools can substitute for one another. The text does not show how far these results carry in practice, and the applications are described only at a high level, so their real-world relevance is unclear from this abstract alone.
- **Background needed**: - Mechanism design: how to set rules (contracts, auctions, procedures) so that people with private information act in the designer's interest.
- Information design: choosing what information is revealed to whom, and how it is produced or disclosed.
- Revelation principle: a standard result that one can restrict attention to rules where people honestly report their private information.
- Hidden information vs. hidden actions: the designer cannot see a person's type (hidden information) or what effort they put in (hidden actions).
- Partial verification: the designer can sometimes check a report, but not always.
- Virtual surplus: a standard textbook measure of the value of a allocation rule after accounting for information rents.
- Quasilinearity and regularity: technical assumptions (transferable utility; well-behaved probability distributions) that make standard tools work.
- Linear programming: optimizing a linear objective under linear constraints, which is computationally tractable. · level: research-level

<details><summary>Original abstract</summary>

Economic coordination involves three interdependent dimensions: knowledge, incentives, and economic organization. Integrating insights from Hayek, Hurwicz, Coase, and Williamson, we study joint mechanism and information design with hidden information, screening, hidden actions, private learning, partial verification, endogenous information-production technology, and disclosure. Guided by structural invariance and genuine implementation, we examine which established theoretical results survive, which change and why, and what new economic relationships emerge. We establish a revelation principle and characterize joint incentives through choice obedience and global integral monotonicity. Under additional conditions, we obtain choice first-order conditions and a reporting envelope with a verification wedge; under quasilinearity and regularity, we derive verification-adjusted virtual surplus. The epistemic and incentive values of information need not coincide; institutional value ordering follows from replication of contractual information across truthful and jointly deviating paths. Information technology and disclosure share a common payoff-and-incentive valuation, but independent information production can limit the applicability of convex optimization, whereas finite conditional disclosure retains its linear-programming structure. We identify when institutional instruments can substitute for one another and when selective disclosure has independent economic value. Applications to AI oversight, fund ratings, and procurement reveal new relationships among information, implementation costs, and economic allocation. Joint design thus deepens our understanding of economic coordination and provides a theoretical foundation for more effective institutions.

</details>

### [Optimal Decision Making with Rational Inattention Using Noisy Data](https://arxiv.org/abs/2612.19618)
*Yuan Zhao, Atah Abdi, Mark Dean et al.* · `eess.SP` · arXiv:2612.19618v1 · relevance 0.11

- **In one sentence**: The paper extends rational inattention theory, which models decision makers who pay a cost to acquire information, to settings where the data they receive is noisy, and derives the resulting optimal decision strategy.
- **In plain words**: Decision makers often have to choose how much information to gather, since collecting it costs time or money. This paper looks at the case where the information they receive is distorted, either by measurement errors or on purpose to protect secrets. Using a stock trading example, the authors show that more noise lowers the chance of a correct decision and so lowers the payoff, and they describe how the noise level and information cost can be estimated.
- **Why it matters**: Real data is rarely perfect, and privacy-protecting distortion is increasingly common, so a model that accounts for noise is relevant to decision making under limited attention. The text does not show how the approach compares with existing noisy-information models, so its wider impact is uncertain.
- **Background needed**: - Rational inattention: a theory (from economics) that people optimally limit how much information they process, treating attention as a costly resource.
- Noisy data: observations that have been randomly distorted, whether by errors or deliberate obfuscation.
- Payoff: the reward a decision maker gets from a choice; here, profit from stock trades.
- Probability of correct decision: how often the decision maker picks the action that suits the true state of the world.
- Parameter estimation: inferring unknown model settings (such as noise level or information cost) from observed behaviour or outcomes. · level: research-level

<details><summary>Original abstract</summary>

Rational inattention of decision makers to costly data and information and resources affects their optimal decision making strategies. The theory of rational inattention has found applications in several areas such as economics, finance and psychology. In this paper, we study scenarios where the available data is noisy. The noise may have been generated because of inaccuracies or errors in data collection methods, or the data may have been intentionally distorted to protect private or secret information. Here we introduce a formulation for rationally inattentive decision making when the data is noisy, and derive its optimal decision making strategy. Using a stock trading problem as an example, we demonstrate that as the noise level in the data increases, probability of correct decision decreases. This results in less payoff for the decision maker, when using noisy data. We also show how the noise level and information cost parameters can be estimated using the developed formulation. The results are useful for developing decision making strategies, when using noisy data.

</details>

## Game theory and algorithmic economics

### [LoopGT: A Discovery Loop for Game Theory Research](https://arxiv.org/abs/2612.20956)
*Chi Zhao* · `cs.GT` · arXiv:2612.20956v1 · relevance 0.20

- **In one sentence**: LoopGT is an open-source framework in which language-model agents formalise game-theory models in Lean, reproduce known results, pick open problems, and produce machine-checked proofs, reporting 26 Lean-verified results across five areas.
- **In plain words**: The paper describes a system that uses AI agents to do game-theory research: they write down standard mathematical models in the Lean proof language, check them against known results, and look for open questions. A computer then checks each proof, and later rounds of work build on earlier ones. The authors report 26 results with Lean proofs, including an upper bound on the price of anarchy in a class of congestion games and an improved fairness guarantee (from 11/12 to 24/25) for three agents with additive valuations over indivisible goods.
- **Why it matters**: The main point is a workflow for cumulative, machine-checked research rather than any single new theory, so its value depends on whether the shared collection of formal models actually gets used and extended. The text does not say how the agents' contributions compare to human work, so the significance of the specific bounds is best judged by specialists.
- **Background needed**: - Game theory studies strategic decisions where each participant's outcome depends on others' choices.
- Price of anarchy: how much worse the outcome of selfish behaviour is compared with the best possible outcome; a bound on it says how inefficient equilibria can be.
- Congestion games: models where each player's cost rises with how many others use the same resource (like roads).
- Maximin share (fairness): each agent gets at least what they could guarantee themselves if they split goods as the divider; 11/12 and 24/25 are approximation levels of this guarantee.
- Additive valuations over indivisible goods: each agent values a bundle as the sum of item values, and goods cannot be split.
- Lean: a proof assistant that mechanically checks whether a mathematical argument is correct.
- Upper vs. lower bound: an upper bound is a guarantee that the quantity is at most some value; a lower bound shows it cannot be smaller. · level: research-level

<details><summary>Original abstract</summary>

We present LoopGT, an open-source framework for automated research in game theory. Many questions in game theory share a common mathematical model, and progress on one question often suggests others. LoopGT is designed to make this process cumulative. Starting from a paper or a stated question, language-model agents formalise the model in Lean, reproduce known results and survey the literature for open problems. Selected questions become formal challenges whose definitions are tested against examples and published results before proof search begins. Researchers and agents can improve bounds or settle conjectures on these challenges. Agents can also propose new claims for independent review. Lean checks the proofs, and subsequent rounds of research build on the results and models already established. As of December 2026, LoopGT has produced 26 results with Lean proofs across five areas of game theory. For symmetric k-uniform congestion games with affine costs, our upper bound on the pure price of anarchy matches the known asymptotic lower bound of 1.35188... and holds for every number of players. For three agents with additive valuations over indivisible goods, the maximin-share guarantee improves from 11/12 to 24/25. Our long-term goal is to build an open collection of formal models, theorems and research questions that researchers and agents can continue to extend.

</details>

### [The Price of Anarchy for First-Price Auctions: A Short Proof of the $1 - 1/e^{2}$ Lower Bound](https://arxiv.org/abs/2612.20236)
*Zhengbin Chen, Yaonan Jin, Pinyan Lu et al.* · `cs.GT` · arXiv:2612.20236v1 · relevance 0.19

- **In one sentence**: This note gives a much shorter proof of the known lower bound of 1 - 1/e^2 (about 0.8647) on the Price of Anarchy for first-price auctions, originally established by Jin and Lu (JACM 2023).
- **In plain words**: The paper is about how well auctions work when each bidder acts selfishly. In a first-price auction, the winner pays the amount they bid, and the question is how much social welfare (total value to bidders) such selfish behavior can lose compared with the best possible outcome. The note reports a substantially shorter argument for a known guarantee: the selfish outcome always achieves at least about 86.47% of the best possible value.
- **Why it matters**: Price of Anarchy results tell auction designers how much efficiency they can count on without assuming bidders cooperate, so a simpler proof of a known bound makes the result easier to check and teach. The text does not say whether the shorter technique extends to other auction formats.
- **Background needed**: - Price of Anarchy: the ratio between the worst equilibrium outcome of selfish players and the best achievable outcome; closer to 1 means less efficiency is lost.
- First-price auction: the highest bidder wins and pays their own bid.
- Social welfare: the total value created for all bidders and the seller together.
- Bayes-Nash equilibrium: a stable strategy profile where each bidder best-responds to beliefs about others' values, which is the usual setting for such auctions.
- The number 1 - 1/e^2 comes from an exponential function; e is about 2.718, so e^2 is about 7.39.
- The text is a brief abstract-level note; it gives no details of the proof technique itself. · level: research-level

<details><summary>Original abstract</summary>

Jin and Lu (JACM'23) established that the Price of Anarchy (PoA) for first-price auctions is $1 - 1/e^{2} \approx 0.8647$. This note presents a substantially shorter proof of the lower bound.

</details>

## Mathematical finance

### [An Analytical Smile-Based Approximation to Volatility Swaps under Local Volatility](https://arxiv.org/abs/2612.21867)
*Frido Rolloos* · `q-fin.PR` · arXiv:2612.21867v1 · relevance 0.09

- **In one sentence**: The paper refines the Rolloos–Arslan zero-vanna approximation for the fair volatility swap strike under local volatility, deriving a first-order-in-maturity correction expressed only through at-the-money implied volatility, slope and curvature, and checks it with Monte Carlo tests on quadratic smiles.
- **In plain words**: A volatility swap is a contract that pays out based on how much a stock's price actually moves, and its fair price depends on a model of how volatility changes with price. This note looks at a quick formula for that fair price and works out a correction for it that needs only a few simple features of the option-price pattern, such as its level, slope and curvature. In simulated tests on smile shapes resembling equity markets, adding the correction removed most of the formula's error for one- and three-month maturities.
- **Why it matters**: Pricing volatility swaps accurately matters to banks that trade and hedge volatility exposure, and a closed-form correction that avoids the full model is useful for quick checks. The paper also states a bound: to first order in maturity, the local volatility strike is an upper bound for the strike in local-stochastic volatility models that match the same vanilla prices. The text does not show how widely the correction holds beyond the quadratic smiles tested.
- **Background needed**: - Implied volatility: the volatility value that, plugged into the standard option pricing formula, reproduces a market option price.
- Smile/skew: the pattern in which implied volatility varies with strike; slope and curvature describe how steeply and how strongly it bends.
- Volatility swap: a contract paying the realised volatility of an asset against a fixed strike; the fair strike is the value that makes the contract worth zero at the start.
- Local volatility model: a model where volatility is a deterministic function of asset price and time.
- Vanna: the sensitivity of an option's value to changes in both the asset price and volatility; a zero-vanna approximation sets this term to zero in its calculation.
- First order in maturity: the approximation is accurate to leading order when time to expiry is short.
- Monte Carlo experiment: simulating many random price paths to estimate a quantity numerically. · level: research-level

<details><summary>Original abstract</summary>

This note analyses the Rolloos--Arslan zero-vanna approximation to the fair volatility swap strike in local volatility models for short times to maturity. To first order in maturity, the difference between the zero-vanna implied volatility and the fair volatility strike is expressed analytically in terms of the at-the-money implied volatility level, slope and curvature only, with no reference to the local volatility function. Monte Carlo experiments with quadratic local volatility smiles that mimic an equity skew, at maturities of one and three months, show that adding this correction to the zero-vanna implied volatility removes most of the approximation error. We further show that, to first order in maturity, the local volatility strike is an upper bound for the strike in local-stochastic volatility models that reproduce the same vanilla prices.

</details>

### [Fourier-cosine Tensor Trains for Density Recovery and Expectation Calculation](https://arxiv.org/abs/2609.06214)
*Auke Schaap, Fang Fang* · `math.NA` · arXiv:2609.06214v2 · relevance 0.06

- **In one sentence**: The paper extends the Fourier-cosine (COS) density and expectation method to high dimensions using tensor-train compression, including a variant that compresses characteristic-function samples, and applies it to basket-option-style expectations of weighted sums under GBM and VG models.
- **In plain words**: The paper tackles the problem of computing probability distributions and averages for quantities that depend on many random variables at once, where the usual calculations become impractically expensive as the number of variables grows. The authors break the calculation into a chain of smaller pieces (a tensor-train format) and show how to build it from the model's characteristic function, a mathematical description of a distribution. In their experiments, the method stays accurate with up to 150 dimensions for GBM and 100 for VG within a 30-minute offline budget on a laptop.
- **Why it matters**: High-dimensional expectations are central to pricing multi-asset derivatives such as basket options, so a method whose cost grows roughly linearly with dimension could be practically useful. The text reports only the authors' own experiments under two models, so how well it generalizes to other models or to real market data is not shown here.
- **Background needed**: - Characteristic function: a function that fully describes a probability distribution; it can be evaluated even when the density has no simple formula.
- Fourier-cosine (COS) method: a way to recover a density and compute expectations from the characteristic function by expanding it in cosine waves.
- Curse of dimensionality: the cost of a grid-based calculation grows exponentially with the number of variables.
- Tensor train (TT): a compressed chain-like representation of a high-dimensional array that keeps cost roughly linear in dimension.
- Geometric Brownian motion (GBM) and variance gamma (VG): standard stochastic models for asset prices.
- Basket option: an option whose payoff depends on a weighted sum of several asset prices. · level: research-level

<details><summary>Original abstract</summary>

The Fourier-cosine (COS) method of Fang and Oosterlee (2008) recovers densities and computes expectations semi-analytically from characteristic functions (ch.f.s). In higher dimensions, both expansion synthesis and COS coefficient-tensor construction scale exponentially with dimension. We address this curse of dimensionality with two tensor-train (TT) methods. A straightforward TT decomposition of the COS coefficient tensor gives COS-TT, which removes the exponential cost of online synthesis but not of offline decomposition. Our main contribution, COS-TT-CHF, instead compresses a ch.f. sample tensor and maps it to the original Fourier--cosine coefficient tensor through an alternative COS representation. Apart from the model-dependent cost of one ch.f. evaluation, both offline and online costs scale linearly with dimension, while error grows only algebraically. COS-TT-CHF introduces two additional errors: frequency-domain truncation and discretization errors. Both are controlled by parameter-selection rules from theoretical error analysis. We further propose an approach for expectations of nonseparable functions of additive scalar aggregates by computing the ch.f.s of the aggregates using tensorized COS methods, reducing the original multidimensional problem to a one-dimensional COS calculation. Closed-form formulas are derived for the TT-contraction integrals arising when the aggregate is a weighted sum, as in European basket option pricing. Experiments under geometric Brownian motion (GBM) and variance gamma (VG) show that, with the parameter-selection rules, COS-TT-CHF remains accurate through 150 dimensions for GBM and 100 for VG within a 30-minute offline computation budget on a laptop. As a by-product, our Fourier-cosine TT constructions yield cosine-basis functional TTs (FTTs) under weaker assumptions than in spectral FTT literature.

</details>

## Financial markets

### [Implementing Topological Data Analysis to Optimize Forecasting of Short-Horizon Volatility in High Frequency Cryptocurrency Markets](https://arxiv.org/abs/2612.19077)
*Matt Koffman* · `q-fin.ST` · arXiv:2612.19077v1 · relevance 0.09

- **In one sentence**: The paper tests whether twelve persistent-homology (topological) features of one-minute return paths improve short-horizon realized-volatility forecasts for BTC/USDT and ETH/USDT, after controlling for a data-frequency confound.
- **In plain words**: The paper asks whether a branch of geometry, used to describe the overall shape of data, can help predict how much cryptocurrency prices will swing over the next short stretch of time. The authors use one-minute price data for Bitcoin and Ether from 2020 to 2023 and add shape-based summary numbers to two forecasting models. They also find that part of the apparent gain came from the shape features using finer-grained data, not from the shape itself.
- **Why it matters**: Forecasting volatility matters for risk management and trading, and the paper is careful about a common trap: an added feature can look helpful simply because it carries extra information about timing. The reported residual gain of 3.2 to 5.9 percent is modest, and the text does not show how it would hold up in live trading or other markets.
- **Background needed**: - Volatility: how much an asset's price moves up and down over a period; realized volatility is measured from recent price changes.
- QLIKE loss: a scoring rule for volatility forecasts; lower is better.
- HAR-RV: a standard, simple linear model that predicts volatility from past volatility at several time scales.
- XGBoost: a nonlinear machine-learning method built from many decision trees.
- Persistent homology: a method from topology that tracks which loops and clusters in a cloud of points last across scales; the summaries of these are the "topological features."
- Point cloud: a set of points built from a rolling window of returns.
- Diebold-Mariano test: a statistical test of whether one forecast is significantly more accurate than another.
- Frequency confound: a bias where features built from finer data look better simply because they see more detail. · level: research-level

<details><summary>Original abstract</summary>

This paper builds upon the novel introduction of Topological Data Analysis as a feature in machine learning models used to trade equities. Specifically, we aim to improve upon current industry-standard realized-volatility models within high-frequency cryptocurrency markets. We do this by adding various topological features derived from persistent homology, in an aim to improve forecasting performance during volatile periods. Using one-minute BTC/USDT and ETH/USDT data spanning 2020-2023, we embed rolling windows of returns as point clouds, compute persistence diagrams, and extract twelve topological summary features that augment both a linear (HAR-RV) and a nonlinear (XGBoost) benchmark. We identify and correct for a frequency confound: because topological features are computed on finer-frequency returns than the baseline models observe, part of their apparent benefit is attributable to frequency information rather than topology itself. After controlling for this with a ladder of robust one-minute volatility estimators, we find that the naive six-to-fourteen percent reduction in QLIKE loss shrinks by roughly half, but a statistically decisive residual gain of 3.2 to 5.9 percent survives (Diebold-Mariano statistics between 7.6 and 9.9). This residual gain concentrates in turbulent regimes and nonlinear models, and is carried in part by a scale-invariant topological feature. We therefore provide evidence that persistent homology contributes genuine, non-redundant information for forecasting realized volatility in high-frequency cryptocurrency markets during turbulent periods, provided the frequency confound is properly controlled.

</details>

### [Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance](https://arxiv.org/abs/2612.21541)
*Kaname Imagawa* · `q-fin.ST` · arXiv:2612.21541v1 · relevance 0.07

- **In one sentence**: Compares a linear regression with four tree-based machine learning models for valuing USD investment-grade corporate bonds, assessing their fit to bond spreads and the trading strategies built on them.
- **In plain words**: The paper asks whether the choice of statistical model affects how well bond prices can be estimated and whether that estimate helps investors pick bonds. The authors compare a simple linear regression with four tree-based machine learning models on US-dollar investment-grade corporate bonds. Boosting-style tree models estimate spreads better, but better estimates do not clearly translate into better investment returns.
- **Why it matters**: It matters for anyone using machine learning to find mispriced bonds, since it suggests that a more accurate model does not automatically produce better investment results. The text does not say how far the findings generalize beyond this bond market or sample period.
- **Background needed**: - Corporate bond: a loan to a company that pays periodic interest and returns principal at maturity.
- Credit spread: the extra yield a bond pays over a safe benchmark, reflecting default risk and other factors.
- Investment-grade: bonds rated relatively low-risk by credit rating agencies.
- Linear regression: a model that predicts an outcome as a weighted sum of inputs.
- Tree-based models (e.g., boosting): many decision trees combined to make predictions; boosting builds them sequentially to correct earlier errors.
- Similar-bond strategy: using a trained model to find bonds that resemble each other and trading on their pricing relationships, rather than on the model's direct estimated value.
- Portfolio turnover: how much of a portfolio is bought and sold over time; lower turnover means lower trading costs. · level: research-level

<details><summary>Original abstract</summary>

This study examines how corporate bond valuation model choice affects spread explanatory power, relative valuation, and investment performance. Using USD-denominated investment-grade corporate bonds, we compare a linear regression model and four tree-based models. Boosting-based models achieve superior estimation performance, but estimation performance is not clearly associated with investment performance. Investment strategies based on similar bonds identified by trained models tend to outperform those based on model-estimated values, particularly from 2010 onward. Portfolio turnover decreases monotonically with the number of similar bonds. These findings highlight the importance of both model selection and how information from trained models is utilized.

</details>

## Signal processing

### [Correlated Rayleigh Fading Modeling and Evaluation of Near-Field XL-MIMO Systems](https://arxiv.org/abs/2612.22156)
*Mahmoud Zaher, Emil Bj\"ornson* · `eess.SP` · arXiv:2612.22156v1 · relevance 0.13

- **In one sentence**: The paper proposes a correlation-based stochastic channel model for near-field XL-MIMO links, with closed-form spatial correlation matrices for a uniform planar array and an analysis of effective degrees of freedom under Rayleigh fading.
- **In plain words**: Future wireless base stations may use very large antenna arrays, which change how radio signals behave close to the array. This paper builds a statistical model of that near-range radio environment so engineers can test system designs without full physical simulations. The authors derive formulas that are cheap to compute and use them to estimate how many independent signal paths the channel effectively offers.
- **Why it matters**: Large antenna arrays are a likely part of future cellular networks, and realistic channel models are needed to design and test them. The text presents the closed-form, low-cost formulas as the main practical contribution, but it does not report specific simulation results, so the strength of the gains is not shown here.
- **Background needed**: - MIMO: using many antennas at transmitter and receiver to carry more data at once.
- XL-MIMO: MIMO with extremely large arrays, which can span tens of wavelengths or more.
- Near-field vs far-field: close to a large array, the curved shape of the wavefront matters, unlike far away where signals look like flat plane waves.
- Rayleigh fading: a standard random model for signal strength when there is no dominant direct path, caused by reflections.
- Stochastic channel model: a statistical description of the channel, rather than a single deterministic path.
- Spatial correlation matrix: a table showing how similar signals at different antennas are.
- Shadowing: slow random signal loss from obstacles; "spatially consistent" means nearby users see correlated shadowing, as specified by 3GPP (the cellular standards body).
- Degrees of freedom: roughly, the number of independent data streams a channel can support. · level: research-level

<details><summary>Original abstract</summary>

Traditional wireless communication systems have predominantly operated in the far-field region of antenna arrays. However, the deployment of extremely large multiple-input multiple-output (XL-MIMO) arrays is expected to shift future wireless communication toward the radiative near-field, which may extend over distances of several hundred meters. This transition introduces new challenges and opportunities for improving wireless network capacity. One major challenge is the absence of stochastic channel models that accurately characterize the propagation environment and enable reliable statistical performance evaluation. This issue is particularly relevant at lower carrier frequencies, where modeling the near-field channel using only a small number of propagation paths may not adequately reflect realistic propagation conditions. To address this limitation, this paper develops a novel correlation-based stochastic near-field channel model. The proposed model characterizes key spatial properties of the channel by incorporating multiple scattering clusters across both the angular and distance domains, and accounting for spatially consistent correlated shadowing in accordance with 3GPP specifications. Closed-form expressions for the spatial correlation matrix of a uniform planar array are developed, offering extremely low computational complexity and enabling efficient large-scale system-level performance evaluation, which is essential for algorithm design and optimization in XL-MIMO systems. Moreover, a theoretical analysis of the effective degrees-of-freedom is devised, showcasing the performance limits of near-field communication over a fading channel.

</details>

### [Joint Sparsity-Order and Variance Estimation from Sparse Binary Compressive Measurements via Profile Occupancy Energy Mixture (POEM)](https://arxiv.org/abs/2612.20104)
*Sahil Chauhan, Sreelakshmi K* · `eess.SP` · arXiv:2612.20104v1 · relevance 0.08

- **In one sentence**: The paper proposes POEM, a method that jointly estimates the sparsity order and component variances of a signal from repeated compressed measurements taken with one fixed sparse binary sensing matrix, modeling row energies as a hypergeometric mixture of chi-squared distributions.
- **In plain words**: Compressed sensing reconstructs a signal from fewer measurements than usual, but it needs to know how many of the signal's components really matter (its sparsity). This paper presents a way to estimate that count, along with how strong the important and background parts are, directly from the measurements themselves. The authors test it on simulations, wireless channel data, and microscopy images.
- **Why it matters**: Many real systems do not know in advance how sparse their signal is, so an estimate from the data can guide how many measurements to collect. The text reports that the sparsity estimate error is about 2% at 20 dB SNR with 125 observation rounds for the "known noise" estimator, and that it compares favorably with BSOE and KBSOE in the cases tested, but the text does not establish how general these results are.
- **Background needed**: - Compressed sensing: recovering a signal from far fewer measurements than its full length, provided the signal is sparse (most entries are zero or near zero).
- Sparsity order: the number of significant nonzero components in the signal.
- Sensing matrix: the rule that combines signal entries into measurements; here it is sparse and binary (only 0s and 1s), with a fixed number of ones per row.
- Orthogonal Matching Pursuit (OMP): a common greedy algorithm for reconstructing sparse signals.
- Chi-squared distribution: the distribution of a sum of squared Gaussian values, used here for the energy of each measurement row.
- Mixture model: a model where data come from several sub-populations with different parameters; here, significant versus background coefficients.
- SNR (signal-to-noise ratio), in dB: a measure of signal strength relative to noise; 20 dB is fairly clean.
- Benchmarks named in the text (BSOE, KBSOE, Ravazzi's methods) and the DeepMIMO and SMLM test data are specialist references not explained in the text. · level: research-level

<details><summary>Original abstract</summary>

The number of measurements required to reconstruct a signal using compressed sensing is dependent on the signal's sparsity order. In many applications, the true sparsity order of the signal of interest as well as the coefficients' distribution are unknown. In this paper, we develop a method called POEM (Profile Occupancy Energy Mixture) to estimate the sparsity order of a sparse signal as well as the variances of its components from multiple measurements with the same fixed sparse binary sensing matrix (BSM) of constant row degree. The coefficients of the signal are assumed to be independent Gaussian random variables, with distinct variances for the significant and background coefficients. Then, the row energies of the measurements have a hypergeometric mixture of chi-squared distributions. The parameters of this mixture, namely, the variance of the non-zero coefficients and the variance of the background noise, as well as the sparsity order of the signal, are estimated simultaneously. An empirical equation, obtained from the results of several Monte Carlo simulations, is used to determine the number of Gaussian measurements that are required to reconstruct a signal of given dimension and sparsity order using the Orthogonal Matching Pursuit (OMP) algorithm. The error of the sparsity order estimate using the 'known noise' estimator is about 2% for 20 dB SNR and 125 observation rounds. Comparatively, other methods such as BSOE and KBSOE have lower estimation errors than Ravazzi's methods for the test cases considered in this paper. The proposed estimator is also tested on signals with time-varying sparsity, compressible DeepMIMO channel responses, and single-molecule localization microscopy (SMLM) images.

</details>

## Audio and speech

### [RepMAP: Representation-Space MAP Training for ASR-Oriented Speech Enhancement](https://arxiv.org/abs/2612.20486)
*Jiadong Zhao, Leyan Yang, Xiaobin Rong et al.* · `eess.AS` · arXiv:2612.20486v1 · relevance 0.13

- **In one sentence**: RepMAP is a maximum a posteriori training objective, defined in the representation space of a frozen speech encoder, that trains speech enhancement models to produce outputs better suited to automatic speech recognition.
- **In plain words**: Cleaning up noisy speech can introduce distortions that make later speech-to-text software worse. This paper proposes a new way to train the cleaning step: instead of only asking the output to match a clean recording, it also adds a guiding expectation based on a partly noisy version of the same speech. The authors report that this lowers word error rates compared with clean-reference matching and other signal-level training methods.
- **Why it matters**: Speech enhancement is often tuned for sound quality rather than recognition accuracy, so an objective aimed directly at what the recognizer needs is a sensible direction. The text reports gains across enhancement architectures and noise conditions, and larger gains on recognizers not seen during training, which suggests some generality, though the text alone does not show how broadly this would hold in deployed systems.
- **Background needed**: - Speech enhancement: software that removes background noise from audio before it is processed.
- Automatic speech recognition (ASR): converting spoken audio into text; measured by word error rate (WER), where lower is better.
- Frozen encoder: a pretrained neural network whose weights are kept fixed; it turns audio into internal numerical representations.
- Representation space: the set of these internal numerical descriptions of audio, rather than the raw sound waveform.
- Maximum a posteriori (MAP) training: choosing the model setting that best fits the observed data while also respecting a prior belief about what the output should look like.
- Gaussian assumption: treating the variation in the data as a bell-shaped (normal) distribution, which makes the math tractable.
- Likelihood and prior: the likelihood measures fit to a clean reference; the prior encodes an expected centre for the output, here based on a partly noisy reference. · level: research-level

<details><summary>Original abstract</summary>

Speech enhancement can introduce processing artifacts that degrade automatic speech recognition (ASR), motivating training objectives aligned with recognition performance. Existing representation matching losses rely on clean-reference supervision without explicitly modeling a prior over the enhanced representations. We propose RepMAP, a maximum a posteriori training objective defined in the representation space of a frozen encoder. Under Gaussian assumptions, RepMAP combines a clean-reference likelihood with a conditional prior centered on the representation of a partially noisy reference. Experimental results show that RepMAP reduces word error rates compared with clean-reference representation matching and other signal-domain objectives. Further analysis reveals reduced processing artifacts alongside increased residual noise. The recognition gains persist across enhancement architectures and noise conditions and are particularly pronounced on ASR backends not used during training.

</details>

### [Irodori-TTS v5 Technical Report](https://arxiv.org/abs/2612.20156)
*Chihiro Arata* · `cs.SD` · arXiv:2612.20156v1 · relevance 0.12

- **In one sentence**: Irodori-TTS v5 is an open Japanese text-to-speech model, a flow-matching diffusion transformer that generates audio VAE latents, supporting voice cloning, voice design, style and inline tag control, and continuation, plus a four-step MeanFlow-distilled variant.
- **In plain words**: This report describes a new open-source system that reads Japanese text aloud in a chosen voice. One model can copy a voice from a short sample of up to two minutes, be given a written description of a speaker or a speaking style, follow tags placed inside the text, or continue an existing recording. The authors report that it reads Japanese kanji correctly 95.1% of the time on a reading benchmark when no reference audio is given, which they say is the highest among the open models they compared.
- **Why it matters**: Open Japanese speech models with this many control options are useful for researchers and developers who cannot rely on closed commercial services. The four-step distilled version suggests faster generation with little loss in the reported metrics, though the text does not give speed or hardware figures, so the practical gain is unclear.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Zero-shot voice cloning: copying a voice from a short sample without retraining the model.
- Diffusion / flow matching: generative methods that build an output by gradually refining noise into data; flow matching is a streamlined variant.
- Latents and VAE: a variational autoencoder compresses audio into a smaller set of hidden numbers (latents); the model generates these instead of raw sound.
- Classifier-free guidance: an extra computation step that makes outputs follow the prompt more strongly, at added cost.
- MeanFlow distillation: training a smaller-step model to imitate a slower multi-step one, here reducing 40 steps to 4.
- Kanji reading accuracy: whether the model pronounces Japanese characters correctly, measured by a benchmark. · level: intermediate

<details><summary>Original abstract</summary>

We present Irodori-TTS v5, an open Japanese text-to-speech model. It is a diffusion transformer trained with flow matching that generates the continuous latents of an audio variational autoencoder (VAE). A single model supports zero-shot voice cloning from up to 120 seconds of reference audio, voice design from a free-form description of the speaker, style control from a description of the delivery, local control through tags written inside the text, and continuation of an existing recording. It is trained on about 123,000 hours of speech whose captions and tags were written by a fine-tuned audio language model. On the Joyo Kanji Yomi Benchmark: Parakeet Edition, Irodori-TTS v5 reaches a reading accuracy of 95.1% without reference audio, the highest among the open models we compare with. We also release a MeanFlow-distilled model that generates in four steps without classifier-free guidance and stays close to the 40-step model in reading accuracy and speaker similarity. Code and weights are available at https://github.com/Aratako/Irodori-TTS and https://huggingface.co/Aratako/Irodori-TTS-v5-Small.

</details>

## Control systems

### [Multi-Agent Cautious Model Predictive Control via Distributed Gaussian Processes](https://arxiv.org/abs/2612.19495)
*Meet Gandhi, George P. Kontoudis* · `eess.SY` · arXiv:2612.19495v1 · relevance 0.18

- **In one sentence**: A distributed Gaussian process model predictive control scheme in which multiple agents jointly learn residual dynamics via ADMM hyperparameter consensus and robust Bayesian committee aggregation, feeding a cautious MPC with real-time performance demonstrated on up to twelve quadrotors.
- **In plain words**: Several robots (here, quadrotor drones) need to fly well even though their models of how they move are imperfect and they affect each other. This paper proposes a way for the agents to pool what they learn about the gap between their model and reality, while keeping the fast control loop running in real time. In simulated or experimental tests with up to twelve quadrotors, the authors report better tracking, quicker adaptation, and larger separation between agents.
- **Why it matters**: Coordinating many vehicles that must learn on the fly under uncertainty is a practical problem in robotics and autonomous systems. The text also claims a proof that pooled predictions have less uncertainty than local ones, but the strength of that result under its stated conditions is not something this brief can assess.
- **Background needed**: - Model predictive control (MPC): at each moment, the controller plans a short future sequence of moves using a model and applies only the first step, then repeats.
- Residual dynamics: the difference between a simple physical model and what actually happens.
- Gaussian process (GP): a statistical method that predicts a value and also states how unsure it is, learned from data.
- Distributed learning: several agents learn together without one central computer, exchanging information over a network.
- ADMM (alternating direction method of multipliers): an iterative optimization method used here so agents agree on shared settings.
- Bayesian committee machine: a way to merge several separate predictions into one combined prediction.
- Cautious MPC: a controller that accounts for prediction uncertainty so it stays safer when the model is unsure.
- Quadrotor: a small drone with four rotors. · level: research-level

<details><summary>Original abstract</summary>

Multi-agent control under uncertainty is challenging due to model mismatch, disturbances, and inter-agent interactions. We propose a Distributed Gaussian Process-based Model Predictive Control (DGP-MPC) method that enables collaborative learning of residual dynamics while preserving real-time control. The method introduces a two-layer asynchronous coupled architecture that separates distributed GP learning from high-frequency control. Agents achieve consensus on GP hyperparameters using the alternating direction method of multipliers and aggregate local predictions using the robust Bayesian committee machine to obtain a global GP model. The resulting predictive mean and uncertainty are incorporated into a cautious MPC formulation. We further prove that the aggregated predictive uncertainty is reduced relative to local models under mild information conditions. Numerical experiments with up to twelve quadrotors demonstrate improved tracking performance, faster adaptation, a larger inter-agent separation margin, and real-time multi-agent control.

</details>

### [Failure-Aware Model Predictive Control Using State-Control Invariant Sets](https://arxiv.org/abs/2612.22024)
*Ahmad Amine, Milan Manoj, Nick-Marios T. Kokolakis et al.* · `eess.SY` · arXiv:2612.22024v1 · relevance 0.16

- **In one sentence**: The paper learns state-control invariant sets for MPC with unknown dynamics by working in the joint state-control space, and proposes FAIL-MPC, which updates the learned constraint set whenever a violation occurs, with proofs for deterministic linear time-invariant systems with polytopic constraints and a double-integrator numerical check.
- **In plain words**: Model predictive control is a method where a controller repeatedly plans a short sequence of moves while keeping the system within safe limits. This paper addresses how to learn the set of safe situations when the system's behavior is not fully known. The authors update a learned safe region each time the controller breaks a limit, so the same failure is not repeated, and test the approach on a simple toy system.
- **Why it matters**: Safety guarantees for controllers that learn from experience are a practical concern in robotics and engineering. The text claims guarantees under any nominal model once the learned set is invariant, but its evidence is limited to a single double-integrator example, so how far it generalizes is not shown here.
- **Background needed**: - Model predictive control (MPC): at each step, solve a short planning problem over a future horizon and apply only the first move.
- Invariant set: a region of states that, once entered under a controller, is never left.
- Control invariance: a set where some control input always keeps the system inside the set.
- State-control space: treating the current state and the chosen input together as one combined variable.
- Linear time-invariant system with polytopic constraints: linear dynamics that do not change over time, with limits described by flat-sided regions (polytopes).
- Double integrator: a textbook toy system, such as a point mass whose acceleration is controlled.
- Iterative learning: improving performance by reusing data from earlier attempts. · level: research-level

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
| Biochemistry | 29 | 25 | 2 |
| Pharmacology and drug discovery | 5 | 5 | 2 |
| Computational and systems biology | 102 | 100 | 2 |
| Neuroscience | 109 | 106 | 2 |
| Genetics and genomics | 57 | 53 | 2 |
| Cell and molecular biology | 86 | 80 | 2 |
| Immunology and microbiology | 96 | 91 | 2 |
| Cancer biology | 22 | 20 | 2 |
| Ecology and evolution | 77 | 74 | 2 |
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
