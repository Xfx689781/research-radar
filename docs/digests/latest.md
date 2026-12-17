# Research digest · 2026-12-17
<!-- {% raw %} -->

New papers posted from about 2026-12-16 to 2026-12-17 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Measurement-Free Quantum Error Correction of Erasure Errors](https://arxiv.org/abs/2612.26230)** (Quantum information and computing): Quantum computers store information in fragile bits that can get lost entirely, not just flipped; this is called an erasure. The paper describes a way to spot those lost bits and turn them into ordinary, more manageable errors, all without measuring the qubits in the middle of the computation. The authors built the circuits, checked that they tolerate faults, and used computer simulations to find error rates below which the scheme helps.
- **[Ramsey threshold for matchings in random graphs](https://arxiv.org/abs/2612.26435)** (Combinatorics): The question is how many links a random network needs before it is certain that, however its links are coloured with r colours, some colour contains a large set of disjoint pairs (a matching). The paper gives an exact probability cutoff for this in the case where the number of vertices is a multiple of r+1, and says the cutoff is reached at the moment a specific blocking pattern disappears from the random graph.
- **[A split enzyme reporter for fast-acting, sensitive biosensors](https://www.biorxiv.org/content/10.64898/2026.12.15.774319v1)** (Bioengineering and synthetic biology): Biosensors built from engineered cells often signal their results with a reporter enzyme that changes color. The standard reporter has problems: it can be noisy even without a target, responds slowly, and is not very sensitive, which makes it hard to use outside a lab. The authors redesigned this enzyme by choosing new places to split it into two pieces, and report that the improved version can be plugged into many different biosensors.

## Probability

### [Periodic invariant measures and ergodicity of a class of regime-switching stochastic differential equations with time-periodic coefficients](https://arxiv.org/abs/2612.26465)
*Michal Branicki, Kenneth Uda* · `math.PR` · arXiv:2612.26465v1 · relevance 0.17

- **In one sentence**: The paper proves regularity, existence of time-periodic invariant measures, and (under a Hörmander-type condition) uniqueness and geometric ergodicity for regime-switching SDEs with time-periodic coefficients and state-dependent switching rates, without global Lipschitz assumptions on the drift.
- **In plain words**: The paper studies random systems that combine a continuously changing quantity (a diffusion, like a jittering particle) with a switch that jumps between discrete modes, where the jump rates depend on the current state and the rules repeat over a fixed cycle in time. It asks whether such systems settle into a stable long-run pattern that also repeats on the same cycle. The text reports that, under stated conditions, the authors establish this kind of regularity and existence of such a pattern, and that uniqueness and a fast-mixing property hold under an additional smoothness-type condition.
- **Why it matters**: Hybrid models of this kind are used in molecular dynamics, climate science, wireless communication and neural networks, so conditions that are easy to check for these models may be useful. The text does not report any applications or numerical tests, so the practical reach is not shown here.
- **Background needed**: - Stochastic differential equation (SDE): an equation describing how a quantity evolves under continuous random noise.
- Regime-switching: the system also jumps between discrete modes, with jump rates that may depend on the current state.
- Time-periodic coefficients: the rules of the system repeat on a fixed cycle, so the long-run behaviour can be a repeating pattern.
- Invariant measure: a probability distribution that is preserved by the dynamics, i.e. a stable long-run statistical picture.
- Ergodicity / geometric ergodicity: the system forgets its starting point and converges to its stable pattern at an exponential rate.
- Hörmander-type condition: a technical smoothness/spreading condition on the noise directions that ensures the randomness reaches all directions.
- Strong Feller property: a smoothing property stating that the system's transition probabilities vary continuously with the starting point.
- One-sided Lipschitz and dissipativity: growth/stability conditions that control how the drift pushes the system back toward bounded regions. · level: research-level

<details><summary>Original abstract</summary>

We investigate the long-time behaviour of regime-switching stochastic differential equations (SDEs) with time-periodic coefficients, in which a diffusion component is coupled to a discrete switching process whose jump rates depend on the state of the diffusion. Such hybrid dynamics arise, for example, in molecular dynamics, climate science, wireless communication, and biological and artificial neural networks. We obtain two types of results. First, we establish regularity of the associated Markov evolution. It preserves bounded Lipschitz functions under one-sided Lipschitz and dissipativity conditions alone, and, under a Hormander-type condition on the diffusion fields, it is strong Feller, even for degenerate and state-dependent switching. Second, we prove existence of time-periodic measures under a dissipativity-on-average condition, without any hypoellipticity assumption, and, under the Hormander-type condition, their uniqueness and geometric ergodicity, together with ergodicity of the associated invariant measure on the extended state space. No global Lipschitz condition is imposed on the drift: all results apply to drifts of superlinear growth, such as cubic nonlinearities, provided they are one-sided Lipschitz and dissipative. The conditions are formulated in terms of the coefficients of the SDE and the switching rates, and allow the dynamics in some regimes to be non-dissipative, making our results easy to verify in realistic stochastic modelling scenarios.

</details>

### [On scalar autonomous stochastic differential equations with arbitrarily slow convergence rates for adaptive strong approximation](https://arxiv.org/abs/2612.25913)
*Yongyuan Qiao, Chunbin Li, Wanrong Cao* · `math.PR` · arXiv:2612.25913v1 · relevance 0.15

- **In one sentence**: The paper constructs a smooth, scalar, autonomous SDE whose solution cannot be approximated at a rate faster than an arbitrary prescribed sequence, even by adaptive algorithms that choose how many Brownian motion evaluations to use.
- **In plain words**: The paper studies how hard it is to compute the value of a randomly driven system at a fixed later time, when the only information available is samples of the random noise. For any target speed of decline in error that one chooses, the authors build a one-dimensional equation with smooth, bounded coefficients for which no adaptive method can do better than that speed. The construction answers, in the affirmative, an open question about fixed evaluation times.
- **Why it matters**: It shows that, even for very well-behaved one-dimensional equations, there is no guaranteed fast rate for adaptive numerical methods, which limits what general-purpose solvers can promise. The text does not claim wider practical consequences, and the link to applied simulation practice is not discussed in the given text.
- **Background needed**: - A stochastic differential equation (SDE) describes a system evolving under random noise, here modelled by a Brownian motion (a random path with continuous but very rough motion).
- Strong approximation: computing a numerical value that stays close, on average, to the true random outcome of the solution at a fixed time.
- Adaptive algorithm: a method that decides, as it runs, which parts of the Brownian path to query, and how many queries to make; N is the number of such queries.
- Error bound E|X_1 - U| >= epsilon_n: no method using about n evaluations on average can have error below epsilon_n; epsilon_n can decay as slowly as desired.
- Drift and diffusion coefficients: the deterministic push and the noise-scaling term of the equation; "C-infinity" means infinitely smooth.
- Wells: local dips in the drift that trap the solution for a random time before it escapes.
- Coupling: a way of building two Brownian motions on the same probability space so they agree in most respects but differ slightly, used here to link small noise differences to different outcomes. · level: research-level

<details><summary>Original abstract</summary>

Given any positive sequence \(\varepsilon_n\to0\), we construct a one-dimensional autonomous stochastic differential equation with a bounded \(C^\infty\) drift coefficient and a strictly positive \(C^\infty\) diffusion coefficient bounded together with all its derivatives, such that the solution \(X\) satisfies $\inf_{\mathbb{E}N\le n}\mathbb{E}|X_1-U|\ge\varepsilon_n,\qquad n\ge1,$ where the infimum is taken over all adaptive algorithms (possibly randomized) with output \(U\) and number \(N\) of evaluations of the driving Brownian motion. In particular, this work gives a positive answer to the question posed for fixed evaluation times by M\"uller-Gronbach and Yaroslavtseva (2024)~\cite{survey}. For the corresponding problem in dimensions \(d\ge2\), the constructions of Jentzen et al.~(2016)~\cite{jentzen2016}, Gerencs\'er et al.~(2017)~\cite{gerencser2017} and Yaroslavtseva (2017)~\cite{yaradaptive} use a state component as a clock to control the dynamics. In the scalar autonomous setting, neither additional state components nor explicit time dependence in the coefficients are available. We instead use the spatial position of the solution itself to govern the transitions between different phases of the dynamics. Specifically, we introduce infinitely many narrow wells into the drift coefficient, with asymptotically exponential exit times. Small unobserved fluctuations of the Brownian path can determine whether the solution remains confined or escapes and moves away; using a coupling of Brownian motions, we turn this sensitivity to unobserved noise into the desired lower bound. Adding components with zero coefficients yields the same lower bound in every dimension $d\ge2$; for adaptive algorithms, such lower bounds were previously available only in dimensions $d\ge4$.

</details>

## Differential geometry

### [Complete Riemannian manifolds admitting no complete Ricci flow](https://arxiv.org/abs/2612.26535)
*Luke T. Peachey* · `math.DG` · arXiv:2612.26535v1 · relevance 0.23

- **In one sentence**: Constructs, for each dimension n ≥ 3 and each ε > 0, a complete metric on R×S^{n-1} with curvature operator bounded below by −ε and uniformly positive scalar curvature, on which no complete Ricci flow exists, making a previously proposed example by Topping rigorous.
- **In plain words**: The paper studies whether a curved space can be smoothly "evolved" over time by Ricci flow, a process that smooths out curvature much like heat spreading out a bumpy surface. The authors build a specific smooth, endlessly extending curved space for which no such complete evolution is possible. They prove this by combining a recent local smoothing-control result of Huang and Peng with an estimate about thin necks in the geometry.
- **Why it matters**: It shows that a natural curvature condition is not enough to guarantee that Ricci flow can start from a given complete space, which matters for how far the flow method can be applied. The text does not say what wider consequences follow beyond making Topping's proposed example rigorous.
- **Background needed**: - Riemannian manifold: a smooth space with a way of measuring distances and angles, described by curvature.
- Complete: the space has no edges or missing points; geodesics can be extended indefinitely.
- Ricci flow: a time-dependent deformation of a metric that tends to smooth curvature, introduced by Hamilton and used by Perelman.
- Curvature operator and scalar curvature: ways of summarizing how a space bends; "bounded below by −ε" means the bending is never worse than a small negative amount.
- Pseudolocality: a result saying that if curvature is nearly bounded in a small region, the flow behaves well there despite distant irregularities.
- R×S^{n-1}: a cylinder-like space, the real line times an (n−1)-dimensional sphere. · level: research-level

<details><summary>Original abstract</summary>

For every $n \geq 3$ and $\varepsilon>0$, we construct a smooth complete Riemannian metric on $\mathbb{R}\times S^{n-1}$ with curvature operator bounded below by $-\varepsilon I$ and uniformly positive scalar curvature, from which no complete Ricci flow can emanate. The proof combines the recent pseudolocality theorem of Huang and Peng with a local neck estimate, making rigorous a non-existence example proposed by Topping.

</details>

### [Scalar curvature rigidity of bi-invariant metrics on compact semisimple Lie groups](https://arxiv.org/abs/2612.26422)
*Chengzhang Sun, Yukai Sun* · `math.DG` · arXiv:2612.26422v1 · relevance 0.21

- **In one sentence**: For a compact connected semisimple Lie group G with a bi-invariant metric, the paper shows that a nonzero-degree, area-nonincreasing spin map from a closed spin manifold of the same dimension onto G is a local isometry whenever the scalar curvature of the domain is at least that of G, via a twisted Dirac operator on the product with a torus and a sharp Casimir estimate.
- **In plain words**: The paper studies when a shape can be mapped onto a symmetric curved space (a Lie group such as a group of rotations) without stretching distances, while keeping the domain's overall curvature at least as large. The authors show that under these conditions the map cannot squeeze or bend distances anywhere: it must preserve local lengths exactly. The proof uses a spin-geometry tool, a twisted Dirac operator, which is an analytic device whose invertibility is checked with an estimate on the group's Casimir operator.
- **Why it matters**: This is a rigidity result: it says the group's metric is extremal in a precise sense, which strengthens known scalar-curvature comparison theory. It sits at the crossing of index theory, Lie theory and Gromov-style curvature questions, but the text alone does not show how far its methods extend beyond this setting.
- **Background needed**: - Scalar curvature: a single number at each point summarizing how space bends on average; "at least that of G" compares curvatures.
- Area-nonincreasing map: a smooth map that never enlarges areas or lengths in any direction.
- Degree: an integer counting how many times a map wraps the target; nonzero degree means it is topologically substantial.
- Local isometry: a map that preserves distances locally.
- Spin manifold: a space admitting a consistent notion of spinors, needed for Dirac operators.
- Dirac operator and chiral index: an analytic operator on spinors whose index is a topological invariant; invertibility rules out certain obstructions.
- Compact semisimple Lie group and bi-invariant metric: a symmetric group of continuous transformations with a metric unchanged by left and right multiplication.
- Casimir operator: a standard operator from representation theory whose eigenvalues measure representation size.
- K-theory: a tool classifying vector bundles up to stable equivalence. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a compact connected semisimple Lie group with a bi-invariant metric, and let $M$ be a closed connected spin manifold of the same dimension as $G$. We prove that any smooth area-nonincreasing map $f\colon M\to G$ of nonzero degree is a local isometry if the scalar curvature of $M$ is at least that of $G$. Suspending the fundamental-representation classes in odd $K$-theory gives a twisted Dirac operator of nonzero chiral index on the product of $M$ with a torus. A sharp Casimir estimate forces this operator to be invertible for a sufficiently large torus unless $f$ is a local isometry.

</details>

## Partial differential equations

### [On the Scattering Operator of the Kadomtsev-Petviashvili Equation](https://arxiv.org/abs/2612.26745)
*Federico Ferri* · `math.AP` · arXiv:2612.26745v1 · relevance 0.28

- **In one sentence**: The paper gives a general description of the scattering operator for Hamiltonian dispersive equations and shows that for the KP-2 equation this operator is the identity.
- **In plain words**: This paper studies a mathematical equation that describes waves spreading out over time, the Kadomtsev-Petviashvili (KP) equation. The authors look at the "scattering operator," which maps how waves look long before an interaction to how they look long after, and they work out a general description of it. For one version of the equation, KP-2, they find that this map does nothing: the outgoing wave is the same as the incoming one.
- **Why it matters**: The result is a precise, checkable statement about a well-known wave equation, and it applies to a general class of Hamiltonian dispersive equations. The abstract does not say what further consequences it has, so its wider significance is unclear from the text alone.
- **Background needed**: - Dispersive equations: wave equations in which waves of different frequencies travel at different speeds, so a wave packet spreads out over time.
- Hamiltonian systems: systems whose evolution conserves a total energy-like quantity, described by a "Hamiltonian" function.
- Scattering operator: a map from a wave's distant-past shape to its distant-future shape; the identity means the wave passes through unchanged.
- KP equation: a two-dimensional nonlinear wave equation used as a model for shallow water waves; "KP-2" names one of its standard forms.
- The abstract gives no proof details, so only the headline claims are known. · level: research-level

<details><summary>Original abstract</summary>

We give a description of the scattering operator for Hamiltonian dispersive equations and we show that for the KP-2 equation it is the identity.

</details>

### [Compactness estimates for solutions to Hamilton-Jacobi equations with general strictly convex Hamiltonians](https://arxiv.org/abs/2612.27011)
*Stefano Bianchini, Khai T. Nguyen* · `math.AP` · arXiv:2612.27011v1 · relevance 0.21

- **In one sentence**: The paper gives explicit bounds on the Kolmogorov ε-entropy of the set of solutions at time t=1 to Hamilton-Jacobi equations with smooth, strictly convex Hamiltonians, for Lipschitz initial data bounded by M, extending earlier results that required uniform convexity.
- **In plain words**: The paper studies a equation that describes how a surface or front spreads and evolves over time, such as in optimal control or wave-front motion. It asks how "compact" the family of possible outcomes is, meaning how many distinguishable shapes it contains when you only care about accuracy to a given tolerance. The authors give explicit estimates for this count for a broader class of equations than before.
- **Why it matters**: Entropy estimates measure how complex a set of solutions is, which matters for numerical approximation and for understanding the limits of compressing such solutions. The text extends earlier results from uniformly convex to strictly convex Hamiltonians, but the abstract does not say how large or practical the improvement is, or what applications it has.
- **Background needed**: - Hamilton-Jacobi equation: a first-order PDE u_t + H(∇u) = 0 describing evolving surfaces, linked to optimal control and front propagation.
- Hamiltonian H: a function of the gradient (slope) of u; "convex" means it bends upward in a way that makes the problem well behaved.
- Strictly / uniformly convex: stronger forms of convexity; the paper relaxes the uniform version.
- Lipschitz initial data: starting surface whose slope is bounded by M.
- Kolmogorov ε-entropy: the logarithm of the minimum number of balls of radius ε needed to cover a set; a measure of how "large" or complex the set is.
- Bounded variation: a regularity property of functions that the earlier work used for gradients.
- Optimal rays: characteristic curves along which solutions are transported in the method of characteristics.
- Cayley transform and monotone multivalued maps: technical tools used for the Lipschitz regularity proof. · level: research-level

<details><summary>Original abstract</summary>

We study the quantitative compactness of solutions to Hamilton-Jacobi equations with smooth, strictly convex Hamiltonians \begin{equation*} u_t(t,x) + H(\nabla u(t,x)) = 0, \quad u(0,x) = u_0. \end{equation*} For a class of Lipschitz initial data $u_0$ with $\mathrm{Lip}(u_0)\leq M$, we establish explicit estimates on the Kolmogorov $\varepsilon$-entropy of the set of solutions at time $t=1$. Our results extend previous estimates for uniformly convex Hamiltonians, where the gradients of solutions are known to have bounded variation. Key ingredients in our analysis include the Lipschitz regularity of generalized monotone multivalued maps, established via the Cayley transform, and the regularity estimates of optimal rays.

</details>

## Harmonic analysis

### [Endpoint weak-type bounds for the discrete spherical maximal function](https://arxiv.org/abs/2612.26937)
*Xudong Lai, Siyu Liu* · `math.CA` · arXiv:2612.26937v1 · relevance 0.19

- **In one sentence**: The paper proves a weak-type (p_d, p_d) endpoint bound at p_d = d/(d-2) for the discrete spherical maximal operator on Z^d (d ≥ 5, integer squared radii), extending Ionescu's characteristic-function estimate to all ℓ^{p_d} functions.
- **In plain words**: The paper studies a averaging tool that takes, at each integer point, the average of a function over the integer lattice points lying on a sphere of some integer squared radius, then takes the largest such average. It shows that this tool is "weak-type" bounded at one specific critical exponent, d/(d-2), for every dimension d of at least 5. The result extends an earlier special case that only covered indicator functions (yes/no inputs) to general inputs.
- **Why it matters**: Bounds like this determine how well averages over spheres can be controlled, which matters for questions about pointwise convergence of averages in number theory and analysis. The text does not say what further consequences follow, so the broader connections are unclear from this abstract alone.
- **Background needed**: - Maximal function: at each point, the largest average of a function over a family of shapes (here, spheres) centred there.
- Lattice Z^d: points with integer coordinates in d dimensions; the discrete version uses sums over lattice points instead of integrals.
- ℓ^p space: functions whose p-th powers summed over all lattice points are finite; p controls how strongly a function is "spread out".
- Weak-type (p,p) bound: the operator maps ℓ^p into a weaker space that controls how often large values occur, a standard endpoint result short of full strong-type boundedness.
- Endpoint: the exact critical exponent where the general (strong) bound typically fails and only the weaker bound holds.
- Ionescu's estimate and Magyar–Stein–Wainger classification: earlier results on this operator that the paper builds on. · level: research-level

<details><summary>Original abstract</summary>

For every integer $d\ge5$, we prove that the discrete spherical maximal operator on $\Z^d$, with the supremum taken over all positive integral squared radii, is of weak type $(p_d,p_d)$ at $p_d=d/(d-2)$. This extends Ionescu's endpoint estimate for characteristic functions to all $f\in\ell^{p_d}(\Z^d)$ and completes the classification of diagonal $\ell^u$ bounds begun by Magyar, Stein and Wainger.

</details>

### [Dimension-free bounds for Hardy-Littlewood maximal functions over unconditional convex bodies](https://arxiv.org/abs/2612.25621)
*Mariusz Mirek, Jakub Niksi\'nski, Tomasz Z. Szarek et al.* · `math.FA` · arXiv:2612.25621v1 · relevance 0.18

- **In one sentence**: The paper proves dimension-free L^p bounds for Hardy-Littlewood maximal functions associated with averages over unconditional convex bodies, resolving Stein's question for that class via Fourier multiplier estimates and a boundary square-function inequality extending Bourgain's cube method.
- **In plain words**: The paper studies a standard tool that measures how large local averages of a function can get, when the averages are taken over shapes like boxes or symmetric convex blobs in many dimensions. It shows that for one broad family of shapes, those unchanged by flipping the sign of any coordinate, the tool stays under control in every dimension, with bounds that do not blow up as the dimension grows. The authors say this answers a question Stein posed in the 1980s for that family.
- **Why it matters**: Whether these bounds can be made independent of dimension is a known open question in harmonic analysis, and the paper settles it for a substantial class of shapes. The text says the approach rests on coordinate product structure and a new boundary square-function inequality, which may be useful for related problems, though the text does not claim further consequences.
- **Background needed**: - Maximal function: takes the largest average of a function over a family of shrinking or moving shapes centred at each point; boundedness on L^p means it does not grow too badly in size for functions in that space.
- L^p spaces: families of functions whose p-th power is integrable; p between 1 and infinity is the range considered.
- Convex body: a solid, convex shape in space; unconditional means it is symmetric under flipping signs of coordinates (for example, a cube or cross-polytope).
- Dimension-free bound: a constant that does not depend on the number of dimensions d.
- Stein's question: a 1980s question about whether such maximal bounds hold uniformly in dimension for general convex bodies.
- Bourgain's approach: Bourgain's earlier method for cubes, which this paper extends.
- Fourier multiplier: an operator defined by multiplying the Fourier transform of a function by a fixed function; used to estimate averaging operators. · level: research-level

<details><summary>Original abstract</summary>

We prove that the Hardy-Littlewood maximal functions associated with averaging operators over unconditional convex bodies, that is, convex bodies invariant under coordinatewise sign changes, are bounded on $L^p(\mathbb{R}^d)$ for every $p\in(1,\infty)$, with bounds uniform in both the convex body and the dimension. This resolves Stein's question from the 1980s for the class of unconditional convex bodies. The key mechanism behind our proof is that unconditional convex bodies exhibit enough coordinate product structure to establish new estimates for the corresponding Fourier multipliers. These estimates, combined with a new boundary square-function inequality, allow us to extend Bourgain's approach for cubes to this more general setting.

</details>

## Complex analysis

### [Semigroups of holomorphic functions; curvature, initial speed, and quasi-geodesic properties of the orbits](https://arxiv.org/abs/2612.27108)
*Dimitrios Betsakos, Konstantinos Zarvalis* · `math.CV` · arXiv:2612.27108v1 · relevance 0.18

- **In one sentence**: The paper shows that the hyperbolic curvature of backward orbits of a continuous holomorphic semigroup on the unit disk is bounded, deduces that non-tangential orbits are hyperbolic quasi-geodesics, and gives an explicit bound on the initial speed |φ_t(z) − z| for points inside and on the boundary of the disk.
- **In plain words**: The paper studies families of smooth maps that move points around inside a circular disk, where each map in the family is a step of a continuous "flow" in time. It looks at the paths traced by points under this flow and measures how sharply those paths bend when viewed with the disk's own non-Euclidean (hyperbolic) distance. The main findings are that the bending stays bounded along backward paths, that paths approaching the edge at a suitable angle behave like well-shaped hyperbolic quasi-geodesics, and that there is an explicit limit on how far a point can move in a given time, including for points on the edge.
- **Why it matters**: Results of this kind give precise control over how holomorphic dynamical systems move points, which is useful for the theory of iteration and flows in the disk. The text does not indicate applications beyond this area, so any wider connections are unclear from the text alone.
- **Background needed**: - Unit disk: the open set of complex numbers with modulus less than 1.
- Holomorphic function: a complex-differentiable function, here mapping the disk into itself.
- Continuous semigroup: a family of such maps indexed by time t, where composing steps adds times, and which varies continuously in t.
- Orbit: the path traced by a point z as t varies; backward orbits extend the path in the opposite time direction.
- Hyperbolic distance and curvature: the disk's non-Euclidean geometry, in which geodesics are circular arcs meeting the boundary at right angles; curvature measures how far a path deviates from being a geodesic.
- Quasi-geodesic: a path that stays within a bounded multiplicative and additive distortion of a true geodesic.
- Non-tangential approach: approaching a boundary point within a cone-shaped region rather than tangentially. · level: research-level

<details><summary>Original abstract</summary>

We study the hyperbolic curvature of the orbits of a continuous semigroup $(\phi_t)$ of holomorphic functions in the unit disk $\mathbb{D}$. It is shown that the hyperbolic curvature of any of its backward orbits is bounded. This result turns out to imply that the non-tangential orbits are hyperbolic quasi-geodesics. We finally study the initial speed of the orbits including those starting from a boundary point. We provide an explicit upper bound for $|\phi_t(z)-z|$, $z\in\mathbb{D}\cup\partial\mathbb{D}$.

</details>

### [Analytic multifunctions in non-autonomous complex dynamics](https://arxiv.org/abs/2612.25420)
*Line Baribeau, J\'er\^ome Fortier, Thomas Ransford* · `math.DS` · arXiv:2612.25420v1 · relevance 0.12

- **In one sentence**: The paper extends the classical analytic-variation theorem for Julia sets to non-autonomous polynomial iteration, showing the upper semicontinuous regularization of the lower semicontinuous Julia set family is an analytic multifunction, with boundary contained in the Julia set outside a set of logarithmic capacity zero.
- **In plain words**: The paper studies how the "Julia set" (the boundary-like set where the behaviour of repeatedly applying a polynomial becomes chaotic) changes when the polynomial itself changes smoothly with a parameter, and the rule for applying it changes from step to step. The authors show that, under natural uniformity assumptions, these sets vary in a controlled, analytic way once they are suitably smoothed out. They also show that the smoothed version matches the original set on a large, dense part of the parameter space and that any mismatch is confined to a very small exceptional set. Examples are given to show that the exceptional set can be non-empty and that the assumptions cannot simply be dropped.
- **Why it matters**: It extends a known classical result to the more general non-autonomous setting, where the dynamics change over time, which is a harder and less standard area. The proofs use potential theory in place of the earlier approach based on repelling periodic points, which may be of independent interest; the text itself does not discuss wider applications.
- **Background needed**: - Polynomial iteration: repeatedly applying a polynomial z -> p(z) and watching where points go.
- Julia set: the set of points where this iteration behaves chaotically; its boundary-like structure is central.
- Non-autonomous dynamics: the map changes at each step, rather than being fixed.
- Holomorphic family: a family of maps depending complex-analytically on a parameter.
- Semicontinuity: a way of saying a set-valued map varies without sudden jumps in one direction (lower or upper).
- Analytic multifunction: a set-valued function locally described by complex-analytic data.
- Logarithmic capacity: a measure of the size of a set from potential theory; capacity zero sets are very small (e.g., they cannot support a nonzero charge with finite energy).
- Repelling periodic points: points that return to themselves under iteration and move away nearby; used in the classical characterization of Julia sets.
- G-delta dense set: a countable intersection of open dense sets, i.e., a large set in the Baire-category sense. · level: research-level

<details><summary>Original abstract</summary>

We extend a classical theorem on the analytic variation of Julia sets to non-autonomous polynomial iteration. For a holomorphic family satisfying natural uniformity assumptions, the Julia set varies lower semicontinuously and its upper semicontinuous regularization is an analytic multifunction. This regularization agrees with the Julia set on a dense $G_\delta$-subset of the parameter domain, and its boundary is contained in the Julia set except for a parameter set of logarithmic capacity zero. We give examples to show that this exceptional set may be non-empty, and that the hypotheses of our theorems are sharp. Our proofs replace the characterization of Julia sets in terms of repelling periodic points by tools from potential theory.

</details>

## Operator algebras and spectral theory

### [Subdiagonal algebras and finite nests](https://arxiv.org/abs/2612.26009)
*Guoxing Ji* · `math.OA` · arXiv:2612.26009v1 · relevance 0.27

- **In one sentence**: In subdiagonal algebras of von Neumann algebras, the condition A + A* = M (algebraically) forces the center to lie in the diagonal, which yields a characterization of such algebras as nest subalgebras of finite nests, while the σ-weak density analogue can fail to respect the type decomposition, shown by explicit type III examples.
- **In plain words**: This paper studies a class of subalgebras (collections of operators closed under addition and multiplication) sitting inside a larger algebra of operators, the kind used to model quantum systems and measurements. The authors show that when the subalgebra and its adjoint together fill the whole big algebra exactly, the structure splits cleanly along the algebra's basic building blocks, and such subalgebras are exactly those built from a finite chain of subspaces, called a nest. They also show that a weaker, approximate version of this filling condition does not guarantee the same clean splitting, and they construct explicit counterexamples.
- **Why it matters**: It gives a precise structural characterization of a well-studied class of operator algebras, and it marks a clear boundary between the exact and approximate versions of the filling condition. The text does not indicate applications beyond operator algebra theory itself.
- **Background needed**: - Von Neumann algebra: a self-adjoint algebra of bounded operators on a Hilbert space, closed in a weak topology; the analogue of a algebra of measurable functions in quantum settings.
- Center and type decomposition: the center consists of operators commuting with everything; von Neumann algebras split into types I, II, III according to their projection structure.
- Subdiagonal algebra: a subalgebra A with a faithful normal conditional expectation onto its diagonal A ∩ A*, generalizing triangular matrices.
- Nest: a totally ordered family of subspaces; the nest subalgebra consists of operators leaving each subspace in the nest invariant.
- σ-weak density: approximation in a weak operator topology sense; the difference from exact equality is the central issue.
- Factor of type III_λ: a von Neumann algebra with no minimal projections and no trace, with a parameter λ in (0,1) describing its spectral behavior. · level: research-level

<details><summary>Original abstract</summary>

Let $\A$ be a subdiagonal algebra in a von Neumann algebra $\M$ with respect to a faithful normal expectation $\Phi$. If $\A+\A^*=\M$ algebraically, then the center $Z(\M)$ is contained in the diagonal $\A\cap\A^*$. Consequently, $\A$ decomposes along the central type projections of $\M$. Using this decomposition, we prove that $\A+\A^*=\M$ if and only if $\A$ is the nest subalgebra associated with a finite nest in $\M$. By contrast, when $\A+\A^*$ is only $\sigma$-weakly dense in $\M$, the type decomposition of $\M$ need not restrict to $\A$, even when $\A$ is maximal subdiagonal. For each $0<\lambda<1$ we construct such an algebra $\A_\lambda$ in a von Neumann algebra with separable predual whose three nonzero central type projections all lie outside $\A_\lambda +\A_\lambda^*$. The type III summand is the tensor product of an abelian von Neumann algebra with a factor of type $\mathrm{III}_\lambda$.

</details>

### [Weak $\mathbb{Z}^2$-stability of von Neumann algebras](https://arxiv.org/abs/2612.25318)
*Matan Algrabli* · `math.OA` · arXiv:2612.25318v1 · relevance 0.22

- **In one sentence**: The paper characterizes which von Neumann algebras with separable predual are weakly Z^2-stable, meaning approximately commuting pairs of unitaries in the ultraweak topology are ultraweakly close to genuinely commuting unitaries in the algebra, and shows the answer is a direct sum of matrix algebras and L^∞[0,1], with an extra L^∞[0,1]⊗M_2 summand allowed when unitaries may come from B(H).
- **In plain words**: The paper asks when a collection of "almost commuting" measurements, meaning operations that nearly but not exactly commute, can always be nudged into exactly commuting ones inside the same mathematical setting. The authors find a counterexample in general, and they show that the algebras where this always works are exactly a specific list: finite blocks of matrices, plus a continuous-spectrum piece. They also prove related facts about which limits of such pairs can arise, including a small-case result that uses a known criterion from quantum information.
- **Why it matters**: This is a sharp classification result: it pins down exactly which infinite-dimensional-style settings avoid a stability failure, which matters for the theory of approximate versus exact commutation in operator algebras. The connection to quantum information (positive partial transpose implying separability) is a notable tool, but the text does not indicate wider applications, so the broader significance is uncertain.
- **Background needed**: - Von Neumann algebra: a self-adjoint algebra of bounded operators on a Hilbert space, closed in a weak topology; think of it as a "noncommutative" analogue of measurable functions.
- Unitary: an operator U with U*U = I; it is a generalized rotation or phase.
- Commuting: UV = VU; the order of applying two operations does not matter.
- Ultraweak topology: a way of saying sequences of operators converge when they converge in a weak sense against trace-class test objects.
- Stability (Z^2-stability): whether approximately commuting objects are close to exactly commuting ones.
- Compression: restricting an operator to a subspace by projecting onto it.
- L^∞[0,1]: bounded measurable functions on the unit interval, a commutative algebra.
- Positive partial transpose / separability: a criterion from quantum information for whether a joint state is "entangled" or not; the paper uses it on a small 3-by-2 case. · level: research-level

<details><summary>Original abstract</summary>

We call a von Neumann algebra weakly $\mathbb{Z}^2$-stable if any two of its unitaries that commute approximately in the ultraweak topology are ultraweakly close to commuting unitaries in the algebra. This fails in general: there is a counterexample in $L^\infty[0,1]\,\overline{\otimes}\,M_3(\mathbb{C})$, and the obstruction is not a weighted winding number. We show that the ultraweak limits of pairs of commuting unitaries on a separable infinite-dimensional Hilbert space $H$ are exactly the compressions of pairs of commuting unitaries. Hence the counterexample persists when the commuting unitaries are allowed to lie in $B(H)$, and every counterexample in $B(H)$ has a joint cluster point with no unitary coordinate. By contrast, every $2\times2$ compression of a limit of approximately commuting unitaries is also a compression of commuting unitaries; the proof reduces this to the fact that positive partial transpose implies separability on $\mathbb{C}^3\otimes\mathbb{C}^2$. As a result, a von Neumann algebra with separable predual is weakly $\mathbb{Z}^2$-stable if and only if it is isomorphic to $\bigl(\bigoplus_iM_{n_i}(\mathbb{C})\bigr)\oplus L^\infty[0,1]$, where either summand may be absent; when the commuting unitaries may be taken in $B(H)$, a further summand $L^\infty[0,1]\,\overline{\otimes}\,M_2(\mathbb{C})$ is allowed.

</details>

## Algebra

### [On Lie algebras without outer derivations](https://arxiv.org/abs/2612.25472)
*Kobiljon Abdurasulov* · `math.RA` · arXiv:2612.25472v1 · relevance 0.23

- **In one sentence**: The paper studies which finite-dimensional complex Lie algebras admit outer derivations, giving bounds for solvable algebras via their nilradical and rank, describing outer derivations of nilpotent-by-torus semidirect products, and reducing the general Levi-decomposition case to S-invariant derivations of the radical.
- **In plain words**: The paper asks which mathematical structures called Lie algebras (systems of rules for combining quantities, closely tied to symmetry) have "outer" derivations, meaning ways of transforming the structure that cannot be produced by the algebra's own elements. Known facts say semisimple algebras have none and nilpotent ones always have some. The authors prove that certain solvable algebras have outer derivations when a dimension count condition holds, give a criterion for when all derivations are inner in the solvable case, and reduce the general case to a simpler problem about the radical.
- **Why it matters**: Deciding when all derivations are inner is a basic structural question in Lie theory, and the paper gives explicit criteria rather than only existence statements. The text does not indicate applications beyond this area, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Lie algebra: a vector space with a bracket operation satisfying certain rules; models infinitesimal symmetries.
- Derivation: a linear map that obeys the product rule with respect to the bracket.
- Inner derivation: one given by bracketing with a fixed element; outer derivations are those that are not inner.
- Semisimple, solvable, nilpotent: standard classes of Lie algebras, with semisimple being the most "rigid" and nilpotent the most "nilpotent-like".
- Radical, nilradical, Levi decomposition: the largest solvable ideal, the largest nilpotent ideal inside it, and the splitting of an algebra into a semisimple part and a radical.
- Rank and maximal torus: rank is the dimension of a maximal abelian subalgebra of semisimple-type elements; a torus is a commutative family of such semisimple-type elements. · level: research-level

<details><summary>Original abstract</summary>

Classical theorems assert that every derivation of a semisimple Lie algebra is inner, while every nonzero nilpotent Lie algebra admits an outer derivation. In this paper, we study the question of which finite-dimensional complex Lie algebras admit outer derivations. First, we revisit solvable Lie algebras whose nilradical has maximal rank, and give a complete proof of the fact that such an algebra admits an outer derivation as soon as the dimension of the complementary space to the nilradical is less than the rank. Moreover, we show that maximal rank is not needed: a solvable Lie algebra $R$ with nilradical $N$ admits an outer derivation whenever $\dim R/N<\mbox{rank} N$. Second, we describe the space of outer derivations of the semidirect product of a nilpotent Lie algebra $N$ with an arbitrary torus of $\mbox{Der} N$. As a consequence, we obtain a criterion for solvable Lie algebras: all derivations of $R$ are inner if and only if $R$ is the semidirect product of $N$ with a maximal torus $T$ of $\mbox{Der} N$ satisfying two explicit conditions on the centre of $N$ and on the derivations of $N$ commuting with $T$. Third, for an arbitrary Lie algebra with Levi decomposition $L=S\ltimes R$ we show that the space of outer derivations of $L$ is isomorphic to the space of $S$-invariant derivations of the radical modulo the inner derivations by elements of $C_R(S)$.

</details>

### [Counterexamples to the Grunewald--O'Halloran conjecture](https://arxiv.org/abs/2612.25385)
*Amir Fern\'andez Ouaridi, Bakhrom Omirov* · `math.RA` · arXiv:2612.25385v1 · relevance 0.22

- **In one sentence**: The paper disproves the Grunewald–O'Halloran conjecture on degenerations of complex nilpotent Lie algebras for all dimensions n ≥ 10, and gives an algebraic criterion for when such an algebra is not a degeneration of any other nonisomorphic algebra.
- **In plain words**: Mathematicians study Lie algebras, which are algebraic structures that describe continuous symmetries. One question is whether a given structure can be "degenerated" (smoothly squeezed into a limit) from a different structure. In 1993 Grunewald and O'Halloran conjectured that every nilpotent one of these structures, in dimension above one, can be obtained this way from a different one. This paper shows that the conjecture is false in every dimension at least 10, by building an explicit two-parameter family of counterexamples.
- **Why it matters**: The result shows that a plausible-sounding conjecture about how these algebraic objects are related fails in all large dimensions, and it supplies a purely algebraic test for when this failure happens. The text does not indicate applications beyond this area of algebra, so its wider significance is unclear from the text alone.
- **Background needed**: - Lie algebra: an algebraic structure with a bracket operation, used to describe continuous symmetries.
- Nilpotent: a Lie algebra whose repeated brackets eventually vanish, a kind of "simple" or highly constrained structure.
- Orbit under change of basis: the set of all versions of an algebra obtained by relabelling coordinates via invertible matrices (GL_n over the complex numbers).
- Degeneration: one algebra is a degeneration of another if the first lies in the Zariski closure (a limit set in the algebraic sense) of the orbit of the second.
- Witt algebra and filtered deformation: specific reference algebras and slightly altered versions of them, used as building blocks.
- Derivation: a linear map that respects the bracket; "only nilpotent derivations" is the key algebraic condition in the criterion. · level: research-level

<details><summary>Original abstract</summary>

In 1993, Grunewald and O'Halloran conjectured that every complex nilpotent Lie algebra of dimension $n>1$ is a degeneration of a nonisomorphic Lie algebra, meaning that its orbit under the change-of-basis action of $\textrm{GL}_n(\mathbb{C})$ is contained in the Zariski closure of a distinct orbit. We disprove this conjecture in every dimension $n\geq10$ by constructing an explicit two-parameter family of nilpotent Lie algebras of maximal nilpotency index. Our counterexamples arise from a more general structural result that characterizes a geometric property of orbits in purely algebraic terms. Specifically, for $n\geq 10$, a positive filtered deformation $\mathfrak g$ of the truncated Witt algebra $\mathfrak w_n$ is not a degeneration of any nonisomorphic Lie algebra if and only if $\mathfrak g$ and each of its codimension-one ideals admit only nilpotent derivations. We further classify all negative filtered deformations of $\mathfrak w_n$ and prove that every non-nilpotent Lie algebra degenerating to $\mathfrak w_n$ is isomorphic to one of these deformations.

</details>

## Representation theory

### [Shifted affine quantum groups and crystals](https://arxiv.org/abs/2612.26996)
*Michela Varagnolo, Eric Vasserot* · `math.RT` · arXiv:2612.26996v1 · relevance 0.17

- **In one sentence**: The paper embeds the crystal of simple objects in the Coulomb truncation of category O for a shifted affine quantum group of finite type into a monomial crystal of unfolded symmetric type, characterizes the image recursively via lowering crystal operators, and defines a change-of-truncation functor.
- **In plain words**: This is a research paper in algebra about a combinatorial bookkeeping structure, called a crystal, attached to a family of algebraic objects (representations of a certain shifted affine quantum group). The authors give an explicit way to place this structure inside a simpler, known combinatorial model, and describe exactly which elements land in that model using a recursive rule. They also introduce a way to change the truncation used to cut down the category.
- **Why it matters**: The text does not state wider applications. It connects representation theory of quantum groups, crystal bases and quiver Hecke algebras, and it reports that the Grothendieck group of the truncated category becomes a finite-dimensional module over an unfolded simple Lie algebra. Its significance beyond this area is unclear from the text alone.
- **Background needed**: - Quantum group: a deformed version of a symmetry group (Lie algebra) used to study representations.
- Category O: a standard family of representations of a Lie algebra or quantum group, studied through its simple objects.
- Crystal: a combinatorial graph (with arrows labeled by operators) that records how simple objects behave, a shadow of a quantum object at q = 0.
- Monomial crystal: a concrete combinatorial model of a crystal built from monomials.
- Grothendieck group: an algebraic invariant that collects classes of objects, here a module over a Lie algebra.
- Quiver Hecke algebra: a graded algebra built from a directed graph, used to categorify quantum group representations.
- Unfolded symmetric type: a construction that relates the symmetry type to a symmetric one via a folding/unfolding of the underlying diagram.
- Kashiwara-Saito crystal: a specific crystal from Kashiwara and Saito's work, used as a tool in the proof. · level: research-level

<details><summary>Original abstract</summary>

We construct an explicit embedding of the crystal of simple objects in the Coulomb truncation $\scrO^\rho$ of category $\scrO$ of a shifted affine quantum group of finite type into a monomial crystal of unfolded symmetric type. We characterize its image recursively using lowering crystal operators. The proof uses the Kashiwara-Saito crystal and our previous work where we provided an equivalence of $\scrO^\rho$ with a module category over some quiver Hecke algebras. At the decategorified level, it identifies the Grothendieck group of $\scrO^\rho$ with a finite dimensional module over the unfolded simple Lie algebra. We also define a change of truncation functor on $\scrO^\rho$.

</details>

### [Deligne's interpolation category in positive characteristic](https://arxiv.org/abs/2612.26935)
*Karthik Ganapathy, Nate Harman, Andrew Snowden* · `math.RT` · arXiv:2612.26935v1 · relevance 0.17

- **In one sentence**: The paper develops Deligne's pre-Tannakian interpolation category of symmetric groups in positive characteristic p (with a p-adic parameter t), proves its universal property, classifies abelianizations of its category of Young modules, and introduces an interpolation category of polynomial functors, emphasizing links to representation stability.
- **In plain words**: Mathematicians have a way of building a single family of symmetry-related objects that depends continuously on one number t, so that plugging in different values of t recovers the representation theory of symmetric groups (groups of rearrangements of n items). This paper carries that construction over to the setting where arithmetic is done modulo a prime p, using a p-adic integer in place of the number t. The text says the authors develop the theory in detail, prove a universal property for it, and classify certain abelian quotients of its Young modules.</plain>
<parameter name="why">The text frames the work as connecting these interpolation categories to representation stability, a theme that concerns how sequences of symmetric-group representations behave as n grows. The abstract does not say how far these connections reach beyond the stated results, so the broader significance is not clear from this text alone.
- **Background needed**: - Symmetric group: the group of all rearrangements of n objects.
- Representation theory: studying a group by how it acts as linear transformations on vector spaces.
- Tensor category: a collection of objects that can be combined with a product that behaves like multiplication of vector spaces.
- Pre-Tannakian category: a tensor category with enough structure to be studied via group-like symmetry; treat as a technical label.
- Positive characteristic: arithmetic modulo a prime p, where usual linear algebra behaves differently than over the complex numbers.
- p-adic integer: a number system extending the integers, used here as the interpolation parameter.
- Young modules: a standard family of representations of symmetric groups in positive characteristic.
- Abelianization: a quotient that keeps only the commutative part of a structure.
- Representation stability: the study of how representations of symmetric groups change in a consistent pattern as n increases.
- Polynomial functors: functors built from polynomial-type constructions on vector spaces. · level: research-level

<details><summary>Original abstract</summary>

Deligne introduced a pre-Tannakian tensor category $\underline{\mathrm{Rep}}(\mathfrak{S}_t)$ depending on a complex parameter $t$ that "interpolates" the complex representation theory of finite symmetric groups. In characteristic $p$, there is an analogous pre-Tannakian category depending on a $p$-adic integer $t$. We develop the theory of this category in detail. As a consequence, we establish its universal property and classify the abelianizations of its category of Young modules. We also introduce an interpolation category $\underline{\mathrm{Pol}}_t$ of polynomial functors. An important theme of this work is the connection between interpolation categories and representation stability.

</details>

## Number theory

### [Mirrors of $q$-Painlev\'e surfaces and mock modularity](https://arxiv.org/abs/2612.27129)
*Yuma Mizuno* · `math.AG` · arXiv:2612.27129v1 · relevance 0.12

- **In one sentence**: The paper studies mirror symmetry for q-Painlevé surfaces, showing convergence of genus-0 log Gromov–Witten series and theta-basis structure constants for a range of characters, and linking the completed series to weak mixed mock Jacobi forms.
- **In plain words**: The paper works with a specific kind of geometric surface, a rational surface with a special closed loop of curves whose self-intersection is zero, which is tied to equations from the q-Painlevé family. The authors show that certain counting series attached to this surface converge (give finite values) for a stated range of parameters, and that they can be built into a smooth family whose boundary is an elliptic curve. After normalization, these series are shown to satisfy transformation rules of the kind found in mock modular forms.
- **Why it matters**: It connects algebraic geometry of mirror symmetry with the theory of mock modular forms, a rich area of number theory. The text itself does not say what further consequences this connection has, so the broader significance is unclear from the abstract alone.
- **Background needed**: - Rational surface: a surface birational to the projective plane, built by blowing up points.
- Anticanonical nodal cycle: a closed loop of curves with nodes (crossing points) that is tied to the surface's canonical class; D^2=0 means its self-intersection is zero.
- q-Painlevé surface: a surface associated with discrete, q-deformed Painlevé equations.
- Gromov–Witten invariants: counts of curves in a space, organized into generating series.
- Mirror algebra and theta basis: the algebra on the mirror side of mirror symmetry, with a distinguished basis.
- Characters of Pic(Y): multiplicative maps from the group of line bundles to nonzero complex numbers.
- Mock modular / mock Jacobi forms: functions with modular-type transformation laws up to correction terms; holomorphic anomaly equations describe those corrections. · level: research-level

<details><summary>Original abstract</summary>

We consider a $q$-Painlev\'e surface (a rational surface $Y$ with a nef anticanonical nodal cycle $D$ satisfying $D^2=0$). We show that the genus-$0$ log Gromov--Witten generating series and the structure constants of the theta basis of the mirror algebra converge absolutely for every character $\chi:\operatorname{Pic}(Y)\to\mathbb{C}^\times$ satisfying $0<|\chi(D)|<1$. From this mirror algebra we construct a flat projective family with a smooth elliptic curve as boundary. After a suitable normalization, these series admit completions satisfying holomorphic anomaly equations and Jacobi transformation laws, and are weak mixed mock Jacobi forms.

</details>

### [An unconditional $5/12$ saving for Fourier coefficients of Siegel cusp forms of degree two](https://arxiv.org/abs/2612.27136)
*Haowu Wang, Shaoyun Yi* · `math.NT` · arXiv:2612.27136v1 · relevance 0.11

- **In one sentence**: The paper proves an unconditional bound of exponent 5/12 (improving Kohnen's 13/36) on the size of Fourier coefficients of degree-two Siegel cusp forms, via a Petersson norm estimate for Fourier-Jacobi coefficients obtained by averaging over torsion points on elliptic curves and using Hecke operators.
- **In plain words**: This paper is about the sizes of the numbers that encode certain special symmetric functions of two complex variables, called Siegel cusp forms, which appear throughout modern number theory. The authors prove a new upper limit on how large these numbers can be, improving an earlier limit from 1992 from exponent 13/36 to 5/12. They get there by studying certain averages over special points on elliptic curves and using a standard tool called Hecke operators to control the contributions.</plain>
<parameter name="why">Bounds on Fourier coefficients govern how fast these forms can grow, which matters for questions about their arithmetic and for the Ramanujan-type conjectures about them. The text does not say what further consequences the improvement has, so its wider significance beyond this sharper exponent is unclear from the abstract alone.</why>
<parameter name="background">- Siegel modular forms of degree two: analogues of classical modular forms, but functions of two complex variables with a large symmetry group Sp_4(Z).
- Fourier coefficients a_F(T): the numbers indexed by positive definite 2x2 half-integral matrices T that describe the form.
- Binary quadratic form and minimum mu(T): a quadratic expression attached to T; mu(T) is its smallest nonzero value.
- Determinant det T and weight k: the parameters that set the size scale of the bound.
- Fourier-Jacobi coefficients and Petersson norm: pieces of the form and a standard measure of their size.
- Elliptic curves and torsion points: points of finite order on these curves, over which the averaging is done.
- Hecke operators: symmetry operators on modular forms used to control sums.
- Exponents like 5/12 and 13/36 measure how strong a bound is; smaller exponents mean stronger savings.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Let $F$ be a Siegel cusp form of integral weight $k$ for $\mathrm{Sp}_4(\mathbb{Z})$. For every positive definite half-integral matrix $T$ of order two, we prove that $a_F(T) \ll_{F,\varepsilon} \mu(T)^{1/6} (\det T)^{(k-1)/2+\varepsilon}$, where $\mu(T)$ is the minimum of the associated binary quadratic form. This improves Kohnen's 1992 uniform determinant saving from $13/36$ to $5/12$ for arbitrary content and discriminant. To obtain this saving, we establish the estimate $\lVert \phi_m \rVert^2 \ll_F m^{k-2/3} \sigma_0(m)^3$ for the Petersson norm of the $m$th Fourier-Jacobi coefficient, where $\sigma_0(m)$ is the number of divisors of $m$. Our approach is to average over neighborhoods of torsion points on elliptic curves and to use Hecke operators to bound the total contribution of the points of each order.

</details>

## Algebraic geometry

### [Functorial divisor rules and moduli of polarised varieties](https://arxiv.org/abs/2612.25799)
*Caucher Birkar* · `math.AG` · arXiv:2612.25799v1 · relevance 0.16

- **In one sentence**: The paper introduces functorial divisor rules, which choose effective divisors canonically and compatibly with families, to build morphisms to projective moduli spaces and projective compactifications of moduli of polarised varieties, using jet-evaluation methods and jet stability.
- **In plain words**: The paper is about a classification problem in geometry: how to consistently pick out a canonical set of special subsets (divisors) inside a family of shapes, so that the family can be organised into a well-behaved catalogue of objects. The authors develop such a selection method based on jets (local approximations of a shape by polynomial data) and show it works in several families, including K3 and abelian surfaces, certain Enriques surfaces, and lines on cubic fourfolds. The text indicates this yields normal projective compactifications of the corresponding moduli spaces.
- **Why it matters**: Compactifying moduli spaces, meaning adding the missing limit objects so the space of all shapes becomes complete, is a central task in algebraic geometry, and a general mechanism that applies across many families could be useful. The text does not indicate its reach beyond the listed examples, and I am not certain how it compares with existing compactification methods.
- **Background needed**: - Algebraic varieties: solution sets of polynomial equations, the basic shapes studied.
- Polarised variety: a variety equipped with a chosen ample line bundle (a consistent way of measuring size).
- Divisor: a hypersurface-like subset of a variety; effective means it is a genuine (non-negative) subset.
- Moduli space: a space whose points parametrise isomorphism classes of objects in a family.
- Compactification: enlarging a space by adding limit points so it becomes projective (closed and bounded in a suitable sense).
- Stable minimal models: canonical, well-behaved representatives of birational classes of varieties.
- Jets and principal parts: data recording the local Taylor expansion of functions or sections up to a given order.
- Klt singularities: mild singularities, under which the minimal-model program works well.
- K3 and abelian surfaces, Enriques surfaces, Fano varieties, cubic fourfolds: specific well-studied classes of varieties. · level: research-level

<details><summary>Original abstract</summary>

We study the problem of canonically choosing effective divisors from the geometry of a polarised variety, with the aim of constructing moduli morphisms and compactifications. We introduce functorial divisor rules, which assign effective divisors compatibly with families, allowing us to transform certain classes of polarised varieties into stable minimal models. Such rules induce morphisms to projective moduli spaces and, under suitable hypotheses, yield projective compactifications of the source moduli spaces. A general mechanism for producing these divisors is provided by cokernels of generically invertible morphisms of reflexive sheaves. We develop this approach using sheaves of principal parts and jet evaluation, including for varieties and pairs with klt singularities. We investigate the associated notion of jet stability and establish numerical, functoriality and reconstruction properties of jet divisors. The resulting moduli morphisms are quasi-finite whenever the source coarse moduli spaces are of finite type. We establish jet stability in a wide range of geometric settings, including infinite series of families of polarised K3 and abelian surfaces, general Fano-polarised Enriques surfaces, and Fano varieties of lines on general smooth cubic fourfolds, obtaining normal projective compactifications of the corresponding jet-stable moduli spaces. Further examples involving singular Calabi--Yau varieties, Fano varieties and toric varieties illustrate the scope of the construction.

</details>

### [Supports for Moduli Spaces of Curves of Genus 1](https://arxiv.org/abs/2612.26965)
*Shend Zhjeqi* · `math.AG` · arXiv:2612.26965v1 · relevance 0.13

- **In one sentence**: The paper determines exactly which stable-graph strata appear as strict supports in the decomposition theorem for the pushforward of the shifted constant Hodge module along forgetful maps between moduli spaces of genus-1 curves with marked points.
- **In plain words**: The paper studies the spaces that parametrize genus-1 curves (donut-shaped surfaces, in the sense of algebraic curves) with a given number of marked points, and what happens when you forget some of those points. When points are forgotten, the geometry of the space changes in a structured way, and the paper works out exactly which types of degenerate configurations show up as the "pieces" in a standard decomposition of that change. The text given is only the abstract, so the full method and the precise list of pieces are not visible here.
- **Why it matters**: The result is a precise classification rather than a general claim, which makes it a useful reference for specialists working on the decomposition theorem and tautological classes on moduli spaces. I cannot tell from the abstract how far its methods extend beyond genus 1, so any wider connections are unclear.
- **Background needed**: - Moduli space of curves: a space whose points are algebraic curves of a fixed type, here genus 1 with n marked points.
- Genus: the number of holes in a surface; genus 1 is a torus-like curve.
- Stable graph / strata: a combinatorial label for a degenerate curve, describing how its components are joined; a stratum is the set of curves with that shape.
- Forgetful morphism: the map that deletes marked points and keeps the rest of the curve.
- Pushforward and shifted constant Hodge module: a way of transferring the constant "all-ones" coefficient data along a map, packaged with a degree shift.
- Decomposition theorem: a result saying such a pushforward splits into a sum of simpler pieces, each supported on a subspace.
- Strict support: a subspace on which one of those pieces is genuinely nonzero and not carried by a larger subspace. · level: research-level

<details><summary>Original abstract</summary>

Let $f_{m,n}: \overline{\mathcal M}_{1,m}\rightarrow \overline{\mathcal M}_{1,n}$ be the morphism forgetting the last $m-n$ markings, where $n\geq1$. We determine exactly which stable-graph strata occur as strict supports in the decomposition theorem for the pushforward of the shifted constant Hodge module $f_{m,n,+}\mathbb{Q}_{\overline{\mathcal M}_{1,m}}[m]$.

</details>

## Topology

### [Almost flat manifolds bound](https://arxiv.org/abs/2612.27066)
*Fei Han, Ruizhi Huang, Kefeng Liu et al.* · `math.DG` · arXiv:2612.27066v1 · relevance 0.16

- **In one sentence**: The paper proves the Farrell-Zdravkovska-Yau conjecture that every closed almost flat manifold of positive dimension is a boundary of a compact smooth manifold.
- **In plain words**: The paper is about a question in topology, the study of shapes and how they can be connected. It asks whether a certain broad family of closed shapes, called "almost flat" manifolds, can always be filled in as the surface of a solid object of the same kind. The authors state that they prove this for every such shape of positive dimension, which settles a conjecture made by Farrell, Zdravkovska and Yau.
- **Why it matters**: Settling a named conjecture closes a long-open question about a well-studied family of spaces. The text does not say what further consequences the result has, so its wider impact is unclear from this abstract alone.
- **Background needed**: - Manifold: a space that locally looks like ordinary Euclidean space, such as a circle or a sphere surface.
- Closed manifold: a manifold with no edge or boundary of its own.
- Bounding: a closed manifold "bounds" if it is exactly the boundary of some compact solid manifold one dimension higher. This is a question about whether the shape is trivial in a certain cobordism sense.
- Almost flat manifold: a manifold that can be built, up to a small error in its geometry, from flat pieces; the text does not define it further.
- Conjecture: a statement believed to be true but not yet proven; the paper proves this one. · level: research-level

<details><summary>Original abstract</summary>

We prove the Farrell-Zdravkovska-Yau conjecture that every closed almost flat manifold of positive dimension bounds a compact smooth manifold.

</details>

### [Shared Matrix Reduction for Filtration Families](https://arxiv.org/abs/2612.26934)
*Michael Kerber, Paul Leon Itzlinger* · `cs.CG` · arXiv:2612.26934v1 · relevance 0.15

- **In one sentence**: The paper extends persistence matrix reduction from single filtrations to partial orders, so that many similar barcodes from a continuous family of filtrations can share preprocessing of the boundary matrix.
- **In plain words**: Topological data analysis describes the shape of data by tracking features as a scale or threshold changes. Often one needs to repeat this computation for many closely related settings, which is slow. This paper proposes doing a shared preprocessing step once on a common matrix, then reusing it for each setting, and reports experiments on two examples where the upfront cost pays off quickly.
- **Why it matters**: Computing many similar summaries of shape is a common bottleneck, so a way to reuse work across them could matter in practice. The text reports experiments showing the preprocessing cost is recovered even for a small number of samples, but it does not give broader claims about impact.
- **Background needed**: - Topological data analysis: studying the shape of data using features (such as connected pieces or loops) that appear and disappear across a scale parameter.
- Filtration: a nested sequence of spaces indexed by a growing parameter.
- Persistent homology and barcodes: a summary listing when each feature is born and when it dies.
- Boundary matrix and matrix reduction: the standard linear-algebra step (column operations over a field) used to compute barcodes from a filtration.
- Partial order: a way of ordering items where some pairs may be incomparable, generalizing the ordering of a single parameter line.
- Persistent homology transform: a shape descriptor built from barcodes taken over many directions.
- Multi-parameter persistence: filtrations indexed by more than one parameter at once. · level: research-level

<details><summary>Original abstract</summary>

Several modern concepts in topological data analysis consider continuous families of $1$-parameter filtrations. Approximating such structures usually requires the computation of many persistent barcodes which are combinatorially similar to each other. In such cases, it is beneficial to preprocess the boundary matrix to avoid repeating the same matrix operations per barcode. Our work provides the theoretical foundations for this idea, defining matrix reduction for partial orders. Applying our framework to computing the persistent homology transform in $\mathbb{R}^2$ and $1$-parameter restrictions in multi-parameter persistence, we show experimentally that the cost of preprocessing the matrix is quickly amortized by the more efficient barcode computation, even for a small number of samples.

</details>

## Dynamical systems

### [Dissipative outer area billiards](https://arxiv.org/abs/2612.25586)
*Luca Baracco, Olga Bernardi, Ana Chavez Caliz et al.* · `math.DS` · arXiv:2612.25586v1 · relevance 0.12

- **In one sentence**: The paper studies dissipative versions of planar outer area billiards, where a constant or periodically varying conformal factor makes the map conformally exact symplectic, and proves attraction to the boundary, existence and persistence of periodic orbits, and rigidity results for ellipses.
- **In plain words**: This work looks at a simple mathematical game: a point moves around the outside of a closed convex shape by repeatedly reflecting across boundary points, with a "dissipation" factor that shrinks the area each step. The authors show that, with enough shrinking, all nearby motion is pulled onto the boundary, and that some shapes still allow repeating paths. They also study cases where the shrinking factor changes over time, and a higher-dimensional version.
- **Why it matters**: It extends the study of billiard-type maps, which are standard test cases for how energy-like quantities, periodic orbits and attractors behave in dynamical systems. The text does not say how the results bear on other areas, so any wider connection is uncertain.
- **Background needed**: - A billiard is a point moving inside or outside a table and bouncing by a fixed rule; here the rule is applied from outside a convex curve.
- "Outer" billiards reflect the point through a boundary point, so the motion is defined by a map of the plane.
- A symplectic map preserves area in a special geometric sense; "conformally exact symplectic" means it scales area by a controlled factor, which is the dissipation.
- A periodic orbit is a path that eventually repeats; an attractor is a set that nearby trajectories approach over time.
- Background in smooth dynamical systems and basic differential geometry is needed to follow the proofs. · level: research-level

<details><summary>Original abstract</summary>

We study several dissipative versions of planar outer area billiards. For a constant dissipation factor $a\in(0,1)$, the resulting map is conformally exact symplectic. We prove that the boundary attracts a full neighborhood and, for sufficiently strong dissipation, coincides with the global attractor, so that no nontrivial periodic orbit exists. On the other hand, we construct smooth strongly convex tables possessing nontrivial periodic orbits, including attracting ones, and study their persistence under weak dissipation. We also consider periodically varying conformal factors: when their product is one, we prove the existence of circumscribed polygons with prescribed division ratios and obtain rigidity results for ellipses. For circular tables with a position-dependent conformal factor, we find an invariant area form and, under suitable assumptions, an exact symplectic variational formulation and invariant curves near infinity. Finally, we investigate a higher-dimensional dissipative version of outer symplectic billiards.

</details>

### [Data-driven approximation of the Koopman superoperator for infinite-dimensional systems](https://arxiv.org/abs/2612.26512)
*Eirini Ioannou, Torben Sell, Stefan Klus* · `math.DS` · arXiv:2612.26512v1 · relevance 0.09

- **In one sentence**: The paper defines a Koopman superoperator for infinite-dimensional systems such as PDEs, which evolves operators instead of observables, and estimates its finite-dimensional projection from functional data with a new method called functional EDMD.
- **In plain words**: The paper studies how to describe the long-term behavior of systems that evolve in continuous space and time, such as heat flow or fluid-like patterns, rather than a few variables. The authors extend a known mathematical tool, the Koopman operator, to this setting by tracking operators (rules that map functions to functions) instead of simple measurements. They then show how to estimate this tool from data using a new algorithm, and test it on a heat equation, a mean-field model, and the two-dimensional Kuramoto–Sivashinsky equation.
- **Why it matters**: Transfer operators such as the Koopman operator are well developed for ordinary and stochastic differential equations but have received little attention for PDEs, so this extension addresses a clear gap. Its practical promise lies in finding coordinates that linearize dynamics, system identification, and prediction for PDE models; the text does not show how well these methods scale to harder real-world problems.
- **Background needed**: - Dynamical system: a rule describing how a state changes over time.
- Koopman operator: a linear operator that tracks how measurements (observables) of a nonlinear system evolve, even though the system itself is nonlinear.
- Perron–Frobenius operator: the matching tool that tracks how probability densities evolve.
- Infinite-dimensional system: one whose state is a function over space (e.g., temperature along a rod), as in partial differential equations (PDEs), not a finite list of numbers.
- Superoperator: an operator acting on other operators, here used to evolve operators forward in time.
- Dynamic mode decomposition (DMD) / EDMD: data-driven methods that fit a linear model to snapshots of a system; EDMD is the extended version using chosen basis functions.
- Eigenfunctions/eigenoperators: special solutions that evolve in a simple exponential way, useful for finding coordinates in which dynamics look linear.
- Heat equation, Fokker–Planck equation, Kuramoto–Sivashinsky equation: standard PDE benchmarks for diffusion, probability-density evolution, and pattern formation/chaos. · level: research-level

<details><summary>Original abstract</summary>

Transfer operators such as the Koopman operator and the Perron--Frobenius operator provide a global view of the behavior of complex dynamical systems. These linear infinite-dimensional operators describe the evolution of observables or probability densities and capture the full nonlinear dynamics of the underlying system. While transfer operators associated with ordinary differential equations and stochastic differential equations are in general well understood, transfer operators for infinite-dimensional systems such as partial differential equations have received little attention so far. We define the Koopman superoperator for infinite-dimensional systems, which propagates operators rather than observables forward in time. We show that the Koopman superoperator, projected onto a finite-dimensional subspace of operators, can be estimated from functional data using a novel algorithm called functional extended dynamic mode decomposition (functional EDMD). This allows us to compute eigenoperators, which can be interpreted as coordinate transformation that linearize the dynamics, but also to perform system identification and to predict the evolution of the system. The results are illustrated with the aid of guiding examples and benchmark problems including the heat equation, the Fokker--Planck equation corresponding to a mean-field model, and the two-dimensional Kuramoto--Sivashinsky equation.

</details>

## Combinatorics

### [Ramsey threshold for matchings in random graphs](https://arxiv.org/abs/2612.26435)
*Zijian Ren, Zhifei Yan* · `math.CO` · arXiv:2612.26435v1 · relevance 0.20

- **In one sentence**: The paper finds the sharp random-graph threshold at which the Cockayne–Lorimer bound for monochromatic matchings in r-edge-colourings of K_n is guaranteed to hold in G(n,p), including a hitting-time version for the random graph process.
- **In plain words**: The question is how many links a random network needs before it is certain that, however its links are coloured with r colours, some colour contains a large set of disjoint pairs (a matching). The paper gives an exact probability cutoff for this in the case where the number of vertices is a multiple of r+1, and says the cutoff is reached at the moment a specific blocking pattern disappears from the random graph.
- **Why it matters**: It sharpens a classical extremal result (Cockayne and Lorimer) from complete graphs to random graphs, which is the usual direction of current work on Ramsey-type problems. The text does not say what wider applications it has, so its significance beyond this area is unclear.
- **Background needed**: - Graph: a set of vertices joined by edges; K_n is the complete graph on n vertices.
- Edge-colouring with r colours: assigning each edge one of r colours.
- Matching: a set of edges no two of which share a vertex; its size is the number of edges.
- Ramsey theory: the study of which structures must appear under any colouring.
- Random graph G(n,p): each edge is present independently with probability p.
- Threshold: the value of p above which a property holds with high probability.
- Random graph process: edges are added one at a time in random order; hitting time is when a property first appears.
- Common non-neighbours: vertices joined to none of a given set of vertices. · level: research-level

<details><summary>Original abstract</summary>

Cockayne and Lorimer proved that every $r$-edge-colouring of $K_n$ contains a monochromatic matching of size $\lfloor(n+r-1)/(r+1)\rfloor$. We determine the sharp threshold for this exact bound appearing in $G(n,p)$. For $r\ge2$ and $n=(r+1)m$, the threshold for $G(n,p)$ containing a monochromatic matching of size $m$ in any $r$-edge-colouring is $$ p_0=1-\left(\frac{2}{r+1}\right)^{1/r}. $$ The obstruction is an independent $r$-set with at least $2m-1$ common non-neighbours outside the set. We also give a hitting-time characterization: with high probability, the matching property first holds in the random graph process when the last such obstruction disappears.

</details>

### [Universality thresholds in random graphs via polynomial transfer](https://arxiv.org/abs/2612.26620)
*Jie Han, Feihao Zhan* · `math.CO` · arXiv:2612.26620v1 · relevance 0.17

- **In one sentence**: The paper gives bounds on the edge density p at which a random graph G(n,p) becomes universal for a family of bounded-degree graphs, and determines the exponents of n and log n in that threshold for certain monotone classes, using a polynomial transfer method on centred edge indicators.
- **In plain words**: The question is how dense a random network must be before it is guaranteed to contain every graph from a given family of target patterns. The authors give a general upper bound on this density in terms of a simple per-pattern quantity, and for certain families they pin down the exact power of n (the number of vertices) that governs the threshold. Examples include all spanning graphs of bounded maximum degree and planar graphs of bounded degree.
- **Why it matters**: Universality thresholds tell us how much randomness or density is needed for a network to contain a whole class of structures at once, which is a basic question in extremal and probabilistic combinatorics. The text does not indicate applications beyond this theory, so the wider significance is unclear from the abstract alone.
- **Background needed**: - A random graph G(n,p): n vertices, each pair of vertices joined by an edge independently with probability p.
- Universality: a random graph is universal for a family if it contains a copy of every graph in the family.
- Maximum degree: the largest number of edges meeting any one vertex; "bounded degree" means this is capped by a constant D.
- Spanning graph: one that uses all n vertices.
- Threshold: the value of p (as a function of n) where containment typically starts to hold.
- Expected copy count: the average number of copies of a small pattern H appearing in the random graph.
- Exponent of n or log n: the power of n (or of log n) in the threshold, describing how fast it shrinks as n grows.
- K_{D+1}-factor: a set of disjoint copies of the complete graph on D+1 vertices covering all vertices. · level: research-level

<details><summary>Original abstract</summary>

How large must $p$ be for one random graph $G(n,p)$ to contain every member of a family $\mathcal H$? For a graph $H$ on at most $n$ vertices, let $q_n(H)$ be the least $p$ for which every subgraph of $H$ has expected copy count at least $1/2$. If the maximum degrees are at most $D$, we bound the median threshold for universality by $C_D\max_{H\in\mathcal H}\{q_n(H)\log(2+e(H))\}$. For monotone classes of bounded degree closed under adjoining isolated vertices, we determine the exponent of $n$ in the universality threshold. If the supremum of the $1$-densities of graphs that can be repeated arbitrarily often exceeds the supremum of the ordinary densities, we also determine the exponent of $\log n$. In particular, the threshold for all spanning graphs of maximum degree at most $D$ has the order of the $K_{D+1}$-factor threshold. For planar graphs of maximum degree at most a fixed $D\ge6$ the order is $n^{-1/3}$. We expand embedding counts in centred edge indicators and prove a single estimate on the host that makes all these counts positive.

</details>

## Numerical analysis

### [Capturing High-Frequency Features Using HF-Boost Based Spectrally Adaptive Physics-Informed Neural Networks](https://arxiv.org/abs/2612.25426)
*Ridham Patel* · `cs.LG` · arXiv:2612.25426v1 · relevance 0.17

- **In one sentence**: HF-Boost is a physics-informed neural network training scheme that monitors the PDE residual in Fourier bands and raises the PDE-loss weight when high-frequency residual energy is prominent, reportedly improving high-frequency accuracy on Burgers' equation and other benchmark PDEs versus fixed-weight baselines.
- **In plain words**: Neural networks tend to learn smooth, slowly varying patterns before fine, rapidly changing ones, which is a problem when solving physics equations whose answers contain sharp features like shock fronts or thin boundary layers. This paper proposes a training method that checks how much of the remaining error sits in fast-changing components and gives those errors more weight during training. The authors report that this improves accuracy in the high-frequency regions compared with training that keeps the weighting fixed, tested on Burgers' equation and some other benchmark problems.
- **Why it matters**: Sharp, oscillating features are hard to capture in simulations used in engineering and science, so a training method that targets them could matter for scientific machine learning. The text gives only a short summary, so the size of the gains, the cost of the method, and how well it generalizes beyond the tested problems are not clear from it.
- **Background needed**: - Physics-informed neural network (PINN): a neural network trained to satisfy a differential equation, with the equation's leftover error (the residual) added to the training loss.
- Partial differential equation (PDE): an equation describing how a quantity changes across space and time, such as fluid flow or heat.
- Burgers' equation: a standard simplified test PDE for fluid-like behavior that can form sharp fronts.
- Spectral bias: the tendency of neural networks to fit low-frequency (smooth) patterns faster than high-frequency (fine, rapidly changing) ones.
- Fourier bands: splitting a signal into frequency ranges, like separating bass from treble in audio.
- Loss weight: how strongly one part of the training error counts relative to others. · level: research-level

<details><summary>Original abstract</summary>

Neural networks are known to exhibit spectral bias, often learning low-frequency components faster than high-frequency components. This limitation is especially important in scientific machine learning, where sharp gradients, boundary layers, shocks, and oscillatory solutions may carry substantial high-frequency content. We propose HF-Boost, a spectrally adaptive physics-informed neural network (PINN) training strategy that monitors the PDE residual in Fourier bands and increases the PDE-loss weight when high-frequency residual energy is prominent. On Burgers' equation and additional benchmark PDEs, the method improves high-frequency-region accuracy relative to fixed-weight PINN baselines.

</details>

### [Error Estimates of the Morley Finite Element Method for Nonlinear Plates with Stretching-Bending Blended Energy](https://arxiv.org/abs/2612.25923)
*Yimi Ai, Shuo Yang, Yi Zhu* · `math.NA` · arXiv:2612.25923v1 · relevance 0.12

- **In one sentence**: A priori error estimates for a quadratic Morley finite element discretization of a preasymptotic stretching-bending blended energy for nonlinear prestrained plates, with local-existence and global-minimizer results under two different regimes of metric defect and thickness.
- **In plain words**: The paper studies how accurately a computer simulation can approximate the shape of a thin, pre-stressed plate that bends and stretches under load. The authors prove mathematical error bounds for a specific finite element scheme (the Morley method), describing how the error shrinks as the mesh is refined and how it depends on the plate's thickness. Three numerical test cases are reported as checks of the predicted convergence rates.
- **Why it matters**: Thin prestrained plates, such as those that curl or buckle into shapes, are a setting where simulations can give unreliable results if the thickness and mesh size interact badly, so rigorous error bounds of this kind help tell users when a discretization can be trusted. The text does not describe specific applications beyond these numerical benchmarks, so its wider relevance is unclear from the abstract alone.
- **Background needed**: - Finite element method: approximating a continuous problem by piecewise polynomials on a mesh of small cells.
- Morley element: a nonconforming finite element for plate bending that uses quadratic polynomials and does not require continuous slopes across cell edges.
- A priori error estimate: a proven bound on the difference between the computed and true solution, derived before computing, usually stated as a power of the mesh size h.
- Plate thickness parameter (theta): small theta means a thin plate; the stretching energy is scaled by theta^-2 and so becomes stiff and sensitive as theta gets small.
- Prestrain and metric defect: the plate has a built-in, stress-free shape that differs from its flat reference; the defect measures this mismatch.
- Stationary point and minimizer: a state where the energy is balanced; a global minimizer is the lowest-energy such state.
- Coercivity: the energy curves up in every direction near the solution, which guarantees uniqueness and stability.
- Broken H^2 norm: a measure of error in second derivatives, summed over mesh cells. · level: research-level

<details><summary>Original abstract</summary>

We establish a priori error estimates for a quadratic Morley finite element approximation of a preasymptotic stretching-bending blended energy for nonlinear prestrained plates of thickness $\theta \in (0,1]$. The nonconvex stretching term, weighted by $\theta^{-2}$, and the external load are discretized via a local $H^1$-conforming quadratic Lagrange reconstruction, yielding a $\theta$-independent first-order nonconforming consistency error. For an $H^3$-regular stationary point whose metric defect scales as ${O}(\theta^\gamma)$ with $\gamma \geq 1$, we develop two complementary error analyses. First, when the second variation is uniformly coercive in a state-dependent energy norm combining bending and $\theta^{-1}$-weighted linearized stretching, we prove local existence and uniqueness of a discrete stationary point near the Morley interpolant, together with a broken $H^2$ error estimate achieving the optimal ${O}(h)$ rate for fixed $\theta$ under mesh-thickness resolution conditions. Second, when the compressive part of the metric defect is sufficiently small of order ${O}(\theta^2)$, an exact energy expansion establishes global quadratic energy growth and yields, without any mesh-thickness restriction, an ${O}(h+\theta^{-1}h^2)$ bound on both the broken $H^2$ error and the $\theta^{-1}$-weighted metric-defect error for every global discrete minimizer. Three benchmark numerical experiments validate the theoretical convergence rates and illustrate the mesh-thickness behavior.

</details>

## Logic and foundations

### [Characterising large cardinals via compactness in ZF](https://arxiv.org/abs/2612.26418)
*Hope Duncan, Asaf Karagila, Jonathan Osinski* · `math.LO` · arXiv:2612.26418v1 · relevance 0.28

- **In one sentence**: The paper studies whether known characterisations of large cardinals via compactness of strong logics, established in ZFC, still hold in ZF without the axiom of choice, and what this says about Vopěnka's Principle.
- **In plain words**: Mathematicians classify very large infinities, called large cardinals, by checking whether certain logical systems have a "compactness" property. This paper asks whether those classifications still work when the axiom of choice is dropped from the standard foundations of set theory. Some characterisations of measurable and extendible cardinals do carry over, while for others the question is left open.
- **Why it matters**: The results clarify which known links between large cardinals and logic depend on the axiom of choice, and they show a limit on proving one such link (Makowsky's theorem on Vopěnka's Principle and compactness) in ZF. The text itself flags the remaining open problems as the main point, so the wider significance beyond set-theory specialists is unclear from the abstract alone.
- **Background needed**: - ZF and ZFC: standard axioms of set theory; ZFC adds the axiom of choice, and ZF is the version without it.
- Large cardinals: special infinite sizes whose existence cannot be proved from the basic axioms; they are ranked by strength (measurable, strong, extendible, and so on).
- Compactness in logic: a property saying that if every finite part of a theory has a model, the whole theory does too; strong logics extend this to richer languages.
- Vopěnka's Principle: a large-cardinal-style axiom about definable classes of structures; Makowsky linked it to a compactness property.
- Relative consistency: a result of the form "if a certain large-cardinal theory is consistent, then this statement is not provable in ZF." · level: research-level

<details><summary>Original abstract</summary>

We study characterisations of large cardinals by compactness properties of strong logics in ZF without the axiom of choice. We consider known ZFC-characterisations of measurable, strong, and extendible cardinals, as well as of Vop\v{e}nka's Principle and study whether they carry over to ZF. We show that some characterisations of measurable and extendible cardinals indeed transfer. Contrastingly, we use these results to derive that, relative to consistency of choiceless large cardinals, Makowsky's theorem connecting Vop\v{e}nka's Principle to compactness is not provable in ZF. Moreover, for other ZFC-characterisations of measurable and extendible cardinals, as well as of strong cardinals, it stays open whether they transfer. We argue that this highlights interesting open problems about large cardinals and about definability of natural set-theoretic properties in the logics considered in the ZF setting.

</details>

### [Connecting independence in model theory and dagger category theory](https://arxiv.org/abs/2612.26758)
*Matthew Di Meglio, Mark Kamsma, Ji\v{r}\'{i} Rosick\'{y}* · `math.CT` · arXiv:2612.26758v1 · relevance 0.16

- **In one sentence**: The paper sets up a 2-equivalence between categories with a weakly stable independence relation (from model theory) and dagger categories (via their isometries), using Galois types and co-relations to link the two.
- **In plain words**: Mathematicians study "independence," a general notion of when two pieces of a structure share nothing essential, such as linear independence of vectors or algebraic independence of numbers. This paper connects two separate ways of formalising that idea, one from model theory and one from dagger category theory, and shows they correspond to each other in a precise, structure-preserving way.
- **Why it matters**: The text claims a correspondence between two frameworks that were developed from different perspectives, and that it generalises a known equivalence (epi-regular independence categories and dilatory dagger categories) after dualising. Its wider significance beyond this specialist translation is not stated in the text, so the value is best judged by researchers working in these areas.
- **Background needed**: - Category theory: objects and structure-preserving maps (morphisms) between them, studied abstractly.
- Independence relation: a rule saying which families of maps or objects count as "independent," generalising linear independence.
- Model theory: the study of mathematical structures via the logical statements they satisfy; Galois types are a model-theoretic notion of how elements relate over a base.
- Weak stability: a technical axiom on independence from model theory.
- Dagger category: a category with an involution (a "dagger") reversing maps, as in Hilbert spaces; isometries are the maps preserving the inner product.
- 2-equivalence: a correspondence between higher-level categories that preserves structure up to coherent isomorphism.
- Pullback, co-relation, dilation: standard categorical constructions used in the statements. · level: research-level

<details><summary>Original abstract</summary>

Independence relations, such as linear independence in vector spaces, orthogonality in Hilbert spaces, and algebraic independence in fields, have recently been studied categorically from different perspectives: one coming from model theory and one using the language of dagger categories. We establish a correspondence between the two in terms of a 2-equivalence. Given a category with a weakly stable independence relation, we construct a dagger category of co-relations, which are encoded by Galois types. The key ingredients, Galois types and weak stability, come from model theory. Conversely, given a dagger category, its wide subcategory of isometries carries a natural independence relation, which we call dagger independence. These constructions are 2-functorial. We establish a relative 2-adjunction between these 2-functors, which restricts to a 2-adjoint 2-equivalence between categories with a weakly stable independence relation in which every independent square is a pullback and dagger categories with joint codilations. This generalises (after dualising) the known equivalence between epi-regular independence categories and dilatory dagger categories.

</details>

## Mathematical physics

### [Gauge Theory in The Space of Theories](https://arxiv.org/abs/2612.25292)
*Andrea Antinucci, Devon Stockall, Matthew Yu* · `hep-th` · arXiv:2612.25292v1 · relevance 0.24

- **In one sentence**: The paper proposes a functorial framework, modeled on topological quantum field theory constructions, in which a gauging functor takes a parameter space and a target category of theories and outputs gauge theories with prescribed global symmetries, including predicted non-invertible symmetries.
- **In plain words**: Physicists often build a quantum theory with a certain symmetry and then "gauge" it, which means turning that symmetry into a local redundancy. This paper describes a general recipe for doing this that treats theories as objects in a mathematical space and uses only two inputs: a parameter space and a category of theories. The authors show several examples where the recipe builds gauge theories with the intended symmetries and also predicts some unusual symmetries that are hard to get by other routes.
- **Why it matters**: It offers a systematic, structural way to construct gauge theories and their symmetries, rather than building each one by hand. The text suggests a link between homotopy theory and the study of symmetries, and it also hints at what the space of quantum field theories should look like, though the abstract alone does not show how far this reaches.
- **Background needed**: - Quantum field theory: a mathematical description of particles and forces as fields.
- Global vs. gauge symmetry: a global symmetry acts the same everywhere; a gauge symmetry is a local redundancy that is "gauged," as in electromagnetism.
- Non-invertible symmetry: a generalized symmetry whose operations cannot be simply undone, going beyond ordinary group symmetries.
- Category and functor: category theory is a language of objects and maps between them; a functor is a structure-preserving map between categories.
- Homotopy theory: a branch of topology studying continuous deformations of spaces, here used to organize theories.
- Topological quantum field theory: a simplified class of quantum theories whose predictions depend only on global shape, used as the inspiration for the construction. · level: research-level

<details><summary>Original abstract</summary>

We present a functorial approach for realizing gauge theories with prescribed global symmetries. Inspired by the construction of topological quantum field theories, we formulate a general gauging proposal via a gauging functor depending on only two inputs: a parameter space and a target category of theories. This perspective identifies gauge theories as a distinguished class of quantum field theories whose underlying structure is intrinsically homotopical, thereby establishing homotopy theory as a natural framework for their construction and for the systematic study of their symmetries. At the same time, the proposal sheds light on some of the structure that the space of QFTs should possess. To illustrate the gauging proposal, we present several nontrivial examples demonstrating that it both constructs gauge theories with prescribed symmetries and naturally predicts the emergence of non-invertible symmetries that are difficult to realize by other methods.

</details>

### [Resurgence of topological string, 4d/5d gauge theories and $\tau$-functions](https://arxiv.org/abs/2612.26118)
*Simon Douaud, Jie Gu, Gengbei Guo* · `hep-th` · arXiv:2612.26118v1 · relevance 0.20

- **In one sentence**: The paper studies the resurgence (the large-order structure of divergent perturbative series, Borel singularities and Stokes constants) of topological string free energies for seven 4d and 5d gauge theories, testing whether it is governed by BPS spectra, and links these to Painlevé tau-functions and the Nekrasov partition function.
- **In plain words**: Physicists often expand quantities in power series that keep going without converging, and the way those series blow up carries hidden information. This paper examines such series for a family of quantum field theories and the related string-theory quantities. The authors compare the patterns they find with known counts of particle-like states (BPS states), and they test numerically and analytically whether the two match. They also make a conjecture for the 4d case about how two standard objects should be equal.
- **Why it matters**: It connects the mathematics of divergent series and exact solutions of Painlevé equations with the physics of supersymmetric gauge theories and their BPS spectra, a link that is an active research area. The text presents the comparisons as tests of a conjecture, so the findings should be read as supporting evidence rather than settled results.
- **Background needed**: - Perturbative series: an expansion in a small parameter that often diverges; the growth of its coefficients encodes extra information.
- Resurgence: the theory describing how these divergent series are linked to exponentially small corrections.
- Borel singularities and Stokes constants: the locations and strengths of the features that determine those corrections.
- BPS states: special particle-like states in supersymmetric theories whose counts are protected and can be computed.
- Topological string free energy: a generating function from string theory used to count curves and states in geometry.
- Painlevé equations: nonlinear differential equations whose solutions define special functions; tau-functions are their associated generating functions.
- Nekrasov partition function: an exact formula for the partition function of a supersymmetric gauge theory.
- Donaldson–Thomas invariants and spectral networks: mathematical counts of BPS states and a tool to compute them. · level: research-level

<details><summary>Original abstract</summary>

We study the resurgence of the topological string free energy on seven gauge theories: the 4d $\mathcal{N}=2$ $SU(2)$ supersymmetric gauge theories with $N_f=1,2,3$ fundamental hypermultiplets, the $\mathcal{H}_0,\mathcal{H}_1,\mathcal{H}_2$ Argyres-Douglas theories, and the 5d $\mathcal{N}=1$ $SU(2)$ pure SYM corresponding to local $\mathbb{F}_0$. The dual topological partition functions of those theories are $\tau$-functions of ordinary Painlev\'e or $q$-Painlev\'e equations. We use analytical and numerical tools to test the conjecture that the resurgence structure of topological string is controlled by the spectrum of BPS states. We compare Borel singularities with normalized central charges and Stokes constants with Donaldson--Thomas invariants computed using spectral networks and wall crossing. We discuss how this resurgence structure naturally arises in the context of isomonodromic system and the Painlev\'e/Gauge theory correspondence. In addition, we compare the Nekrasov partition function with a certain Borel re-summation of the perturbative free energy, and in the 4d case we conjecture that the two should be equal.

</details>

## Optimization and control

### [Maximum principle for discrete-time mean-field control problems driven by fractional noises](https://arxiv.org/abs/2612.25633)
*Yuecai Han, Yuhang Li* · `math.OC` · arXiv:2612.25633v1 · relevance 0.22

- **In one sentence**: Derives a discrete-time stochastic maximum principle for mean-field control problems driven by fractional noise (Hurst parameter H in (0,1)), built on well-posedness of mean-field backward stochastic difference equations with memory terms.
- **In plain words**: The paper studies how to steer a randomly changing system over discrete time steps when the system's behavior depends on the overall distribution of its states, and when the randomness has long memory rather than being purely independent at each step. The authors first show that a certain class of backward-running equations has a unique solution, and then use that to derive necessary conditions for an optimal control strategy. They illustrate the results on a mean-field linear-quadratic problem and a regional air-pollution control model.
- **Why it matters**: Optimal control under long-memory noise and population-level (mean-field) interactions is a niche but active area, with possible relevance to large-scale systems such as pollution management. The text does not indicate how the discrete-time results compare with existing continuous-time work, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Optimal control: choosing actions over time to minimize a cost, here with a "maximum principle" giving necessary conditions for an optimal choice.
- Discrete-time models: time moves in steps rather than continuously, so equations are difference equations rather than differential equations.
- Mean-field: the system's dynamics depend on the distribution (average behavior) of many states, not just individual ones.
- Fractional noise: random noise with memory, where the Hurst parameter H measures persistence (H=1/2 gives ordinary independent-increment noise).
- Backward stochastic difference equations: equations solved backward from a terminal condition, used to express optimality conditions.
- Linear-quadratic problem: a standard benchmark where dynamics are linear and costs are quadratic. · level: research-level

<details><summary>Original abstract</summary>

This paper study a discrete-time mean-field stochastic control problem driven by fractional noise with Hurst parameter $H\in(0,1)$, where the coefficients depend on the joint law of the state and control. We establish existence and uniqueness for a class of mean-field backward stochastic difference equations whose generators incorporate both distributional dependence and conditional history terms arising from fractional noise memory. Based on this well-posedness result, we derive a stochastic maximum principle for the discrete-time mean-field stochastic control problem driven by fractional noise. As applications, a mean-field linear-quadratic problem and a regional air-pollution control model are investigated.

</details>

### [Convergence Analysis for a Class of Nonmonotone Descent Methods in Nonconvex Optimization](https://arxiv.org/abs/2612.26320)
*Pengjie Liu, Boris S. Mordukhovich, Haonan Shen* · `math.OC` · arXiv:2612.26320v1 · relevance 0.14

- **In one sentence**: The paper extends convergence guarantees for monotone descent methods to nonmonotone ones using the Grippo-Lampariello-Lucidi line search, under generalized metric subregularity and Polyak-Łojasiewicz-Kurdyka (PLK) conditions, with rate results ranging from finite to sublinear convergence.
- **In plain words**: This is a mathematical study of iterative methods that search for the lowest point of a function when the function may be bumpy and not smooth. The usual methods only accept steps that lower the function value at every step, whereas these "nonmonotone" methods allow temporary increases within a controlled window. The authors show that the sequence of points still settles toward a critical point, and they state how quickly it does so under several conditions.
- **Why it matters**: Allowing temporary increases can make an algorithm more flexible while keeping its guarantees, which matters for the numerical optimization that underlies much of machine learning and engineering. The text claims faster convergence rates than prior analyses under the PLK condition, but the text does not show practical performance, so the real-world impact is unclear.
- **Background needed**: - Optimization: finding inputs that minimize a function; a "critical point" is a candidate minimum where the slope is zero or the step can no longer make progress.
- Descent method: an iterative algorithm that moves to lower function values at each step.
- Nonmonotone line search: a rule for choosing step sizes that permits occasional increases in the function value, using a recent window of past values (Grippo-Lampariello-Lucidi).
- Lower semicontinuous function: a broad class of functions with no sudden upward jumps at a point; it need not be smooth or convex.
- Metric subregularity and PLK condition: geometric conditions bounding how fast the function value or distance to solutions changes near critical points; they control convergence speed.
- Convergence rates: finite (exact in finitely many steps), superlinear, linear, and sublinear describe how quickly the error shrinks. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we investigate a class of nonmonotone descent methods employing the Grippo-Lampariello-Lucidi nonmonotone line search for minimizing a proper lower semicontinuous function without constraints. We extend the convergence analysis for monotone descent methods developed in Mathematics of Operations Research (2026, DOI: 10.1287/moor.2024.0570) to the sequences generated by these nonmonotone methods. Under generalized metric subregularity and suitable assumptions, we show that the iterate sequence converges to a critical point at a superlinear rate. Under the Polyak-{\L}ojasiewicz-Kurdyka (PLK) condition, allowing general sufficient decrease and relative error conditions, we show that the iterate sequence converges superlinearly under a mild condition. When the PLK condition holds with an exponent, we establish convergence rates of the iterates of nonmonotone descent methods, including finite, superlinear, linear, and sublinear convergence. In particular, we obtain superlinear convergence whenever the exponent lies below a threshold determined by the powers of the functions in the sufficient decrease and relative error conditions. In contrast, existing analyses of nonmonotone descent methods under the PLK condition require a quadratic sufficient decrease condition and a linear relative error condition, and establish at most linear convergence.

</details>

## Statistics theory

### [Computationally Efficient Minimax Estimation of Sliced Wasserstein Distances](https://arxiv.org/abs/2612.26989)
*Abel Douzal (CMAP, LPSM), Aymeric Dieuleveut (CMAP) et al.* · `math.ST` · arXiv:2612.26989v1 · relevance 0.17

- **In one sentence**: The paper proposes a variant of a regression-with-control-variates estimator for Sliced Wasserstein distances, proves it attains the minimax rate over Sobolev-smooth distributions, and gives its time complexity.
- **In plain words**: The paper studies how to measure how different two probability distributions are, using a cheaper stand-in for the Wasserstein distance (a standard way to compare distributions) called the Sliced Wasserstein distance. The authors modify an existing estimation method and prove it is statistically optimal for smooth distributions, meaning no estimator can do better in the worst case. They also argue it is computationally faster than other standard methods with the same optimal guarantee, and note that the number of projections, control variates and resampling attempts must grow with the sample size for this to hold.
- **Why it matters**: Comparing distributions is central to many machine learning tasks, so cheaper estimators with proven optimal accuracy are useful. The finding that default fixed settings do not guarantee convergence is a practical caution for anyone using these estimators; the reported speed advantage is the authors' own theoretical claim and has not been checked in experiments here.
- **Background needed**: - Probability distribution: a description of how likely different outcomes are.
- Wasserstein distance: a measure of how much "work" it takes to move one distribution's mass to match another's.
- Sliced Wasserstein distance: averages simpler one-dimensional comparisons over many random projections, making it cheaper to compute.
- Minimax rate: the best accuracy achievable in the worst case over a class of problems; no method can beat it.
- Sobolev class: distributions with a bounded amount of smoothness, measured by derivatives.
- Control variates: auxiliary functions added to reduce the variance (noise) of an estimate.
- Radon transform: a mathematical tool that maps a function to its integrals over lines or hyperplanes; it underlies the projection idea.
- Time complexity: how the running time grows with the number of samples. · level: research-level

<details><summary>Original abstract</summary>

Wasserstein distance can be used to measure the dissimilarity between probability measures, a prevalent question in machine learning problems. Due to its computational complexity, alternatives based on Sliced Wasserstein (SW) distance, estimated via projecting the two measures onto several directions, have been proposed. Recent works estimate SW distances via solving a linear regression problem with additional control variate functions. Following such approaches, we propose in this work a variant of the algorithm introduced by R. Leluc et al. We first establish the minimax rate of convergence over the class of Sobolev probability distributions for estimating the Sliced Wasserstein distance. Our result is based on a new regularity transfer by Radon transform and the local inverse theorem for Sobolev functions. We prove theoretically that our proposed estimator reaches the minimax rate of convergence over the class of Sobolev probability distributions. Our analysis makes explicit an asymptotically sufficient scaling of the numbers of projections, control variates and resampling attempts, which have to grow with the sample size to yield the minimax rate. In particular, this result highlights that default settings, where these hyperparameters were fixed independently of the sample size, do not guarantee convergence towards the true target value. We also analyze the time complexity of this algorithm and show that it is the fastest among the standard Sliced Wasserstein estimators reaching minimax rate of convergence. When the distributions are Sobolev $H^s$, our asymptotic time complexity in the number of samples is arbitrary close to a linear behavior, for $s$ large enough. This proves that our procedure is not only statistically optimal but also computationally significantly better than any standard estimator of the literature.

</details>

### [Ambiguity operator under sublinear expectation](https://arxiv.org/abs/2612.25210)
*Yifan Li, Hao Yu, Reg Kulperger* · `math.ST` · arXiv:2612.25210v1 · relevance 0.06

- **In one sentence**: The paper defines an "ambiguity operator" as the gap between upper and lower expectations under a sublinear expectation, studies its algebraic properties and representations, and uses Fourier test functions to build a frequency-indexed "ambiguity spectrum" for distributional uncertainty.
- **In plain words**: When we can't pin down a single probability model for a random quantity, we can only bound its average value from above and below. This paper measures the size of that gap, called ambiguity, and studies how it behaves. It then uses sine-and-cosine-type test functions to look at how uncertainty about the shape of a distribution varies across scales, and applies this to classical, M-normal and G-normal models and to AR(1)-filtered S&P 500 returns.
- **Why it matters**: Uncertainty about models matters in finance, risk management and statistics, and this paper offers a compact way to describe and visualize it. The text does not show how widely the framework will be adopted or how its examples compare with existing robust-statistics tools, so its practical reach is uncertain.
- **Background needed**: - Expectation: the long-run average value of a random quantity.
- Sublinear expectation: a generalized expectation that gives an upper and a lower value when the underlying probability model is uncertain, rather than one number.
- Probability measure: a rule assigning probabilities to outcomes; a set of such rules represents model uncertainty.
- Test function: a function applied to a random variable whose expectation is used to probe its distribution.
- Fourier test functions: sine and cosine waves at different frequencies, used to look at a distribution's structure at different scales.
- Normal distribution (bell curve) and its generalizations (M-normal, G-normal) used as benchmark uncertainty models.
- AR(1) filter: a simple autoregressive model that removes short-term dependence from a time series. · level: research-level

<details><summary>Original abstract</summary>

We introduce and study the ambiguity operator under sublinear expectation, defined as the difference between the upper and lower expectations. We establish its basic properties and representations and investigate its behavior under algebraic operations, clarifying how expectation uncertainty behaves under different notions of independence. We then study distributional uncertainty through test functions, interpreting the ambiguity of a transformed random variable as the directional width of the distributional uncertainty set along the direction specified by the test function. This viewpoint reveals connections with probability metrics and leads to the ambiguity null space, a linear space of test functions whose expectations are invariant across the representing probability measures. The null space provides a structural perspective on the choice of test functions for investigating distributional uncertainty. As a concrete illustration, we introduce the ambiguity spectrum based on Fourier test functions, providing a frequency-indexed view of distributional uncertainty. We examine the spectra of classical normal, M-normal, and G-normal distributions and illustrate the approach using AR(1)-filtered S&P 500 log returns. These examples demonstrate how the ambiguity spectrum can visualize and compare different aspects of distributional uncertainty, helping identify features of the underlying uncertainty structure that warrant further investigation. Overall, the ambiguity operator provides a simple and coherent language for describing expectation and distributional uncertainty under sublinear expectation.

</details>

## Statistical methods and applications

### [Sample size calculation for Bayesian clinical trials borrowing historical controls](https://arxiv.org/abs/2612.26917)
*Saverio Fontana, Leonhard Held* · `stat.ME` · arXiv:2612.26917v1 · relevance 0.17

- **In one sentence**: Closed-form average type I error and average power for Bayesian trials that borrow historical control data via normal or power priors, with explicit sample size formulas, plus numerical methods for robust meta-analytic-predictive priors.
- **In plain words**: Clinical trials sometimes reuse data from earlier studies of the control treatment so that fewer new patients need to be given the control. The planning question is how many patients to enroll when the true control result is unknown, and this paper replaces slow computer simulations with exact formulas for the average error rate and average power. It then turns those formulas into sample size rules, with a tested example from a Crohn's disease phase II trial.
- **Why it matters**: Trials that borrow historical controls are increasingly considered for efficiency, and sample size planning for them has mostly relied on simulation, which adds random noise and hides how design choices drive the result. The closed forms and provided R functions may make such planning more transparent and reproducible, though the text does not show how widely they will be adopted.
- **Background needed**: - Bayesian trial: uses prior beliefs, updated with trial data, to judge whether a treatment works.
- Historical control borrowing: using past control-group data as part of the prior, so fewer new control patients are needed.
- Type I error: chance of wrongly declaring a benefit when there is none. Power: chance of detecting a real benefit.
- Design prior: the assumed distribution of the unknown true control mean used for planning; the analysis prior is what is used when the trial is actually analysed.
- Normal and power priors: two common ways of encoding historical data; meta-analytic-predictive (MAP) priors combine several historical studies and allow for between-study differences.
- Effective prior sample size: how many patients' worth of information the prior adds. · level: research-level

<details><summary>Original abstract</summary>

Bayesian clinical trials can borrow historical control data through an informative prior in order to randomize fewer patients to the control group. When such a trial is planned, its type I error rate and power depend on the unknown true control mean, and integrating them over a design prior results in an average type I error rate and an average power. A target average power can then be used to calculate the sample size. To our knowledge, this has been done only by simulation, which carries Monte Carlo error and hides how the design choices influence the sample size. Here we obtain closed forms of the average type I error rate and average power for normal and power priors, and from them explicit sample size formulas. We consider a single criterion, a high posterior probability of a benefit, and a dual criterion, which also requires a clinically relevant effect. For normal priors, we show that the effective prior sample size can be directly used to reduce the concurrent control arm. For robust meta-analytic-predictive priors we integrate numerically and provide R functions for the best allocation of a given total of patients and the smallest trial that reaches a target average power. We illustrate the methods in a phase II trial of a treatment for Crohn's disease and additionally study how the planned trials behave when the design prior differs from the analysis prior.

</details>

### [Certifying and Correcting Silent MCMC Failures: From Variable Selection to Protein Alignment](https://arxiv.org/abs/2612.25593)
*Kourosh Mirsohi, Melika Gorgi, Ali Zakeri* · `stat.CO` · arXiv:2612.25593v1 · relevance 0.16

- **In one sentence**: The paper shows how a single feasible configuration (a "witness") can certify that thermodynamic integration underestimates a marginal likelihood when several MCMC runs silently miss the same high-mass region of a discrete posterior, and proposes a regional correction that reduces but does not eliminate bad estimates.
- **In plain words**: Computer sampling methods are used to estimate how well different statistical models fit data, but several independent runs can agree with each other and still all miss the same important part of the possible answers, so the estimate is wrong without any warning sign. The authors show that one valid example configuration can reveal this kind of hidden error, because it sets a floor on the total that the estimate must reach. They then split the search space in two, estimate the missed part separately, and combine the results.
- **Why it matters**: Silent failures of this kind matter for any field that relies on sampling to compare models, and the paper reports certification on most of its test problems (23 of 24 variable-selection cases and 12 of 22 protein contact-network pairs). However, the correction still returned wrong estimates in 33% of held-out synthetic problems against a 10% target, so the work is best read as a partial diagnostic rather than a complete fix.
- **Background needed**: - Markov chain Monte Carlo (MCMC): a method that explores a space of possibilities by taking many random steps, used here to sample from a posterior distribution.
- Posterior distribution: the probability spread over possible model settings after seeing data.
- Marginal likelihood: a single number measuring how well a model as a whole explains the data; used to compare models.
- Thermodynamic integration (TI): a technique that estimates the marginal likelihood by summing over a path of intermediate distributions.
- Discrete posterior: a posterior over a countable set of options (for example, which variables to include in a regression).
- Mixing: how well a sampler moves across the whole space rather than staying in one region.
- Witness: here, one valid configuration whose contribution alone gives a lower bound on the full sum. · level: research-level

<details><summary>Original abstract</summary>

Several Markov chain Monte Carlo (MCMC) runs can agree because they have all missed the same region of a discrete posterior. If that region carries substantial mass, thermodynamic integration (TI) can underestimate the marginal likelihood even when convergence diagnostics raise no alarm. A single feasible configuration can expose the error because its contribution to the marginal likelihood already gives a lower bound on the whole sum. We call this configuration a witness. The same argument gives a test for an individual chain that permits arbitrary dependence among its draws. To estimate the missing mass, we use the witness to divide the state space into two regions, run TI within each, and combine their contributions. The lower bound certifies underestimation on 23 of 24 strong-signal variable-selection problems and, for both random seeds, on 12 of 22 protein contact-network pairs. The regional estimates depend on mixing within each region. Passing the proposed screen does not guarantee their accuracy: on held-out synthetic problems it reduced the share of wrong returned estimates from 60% to 33%, short of our pre-registered target of 10%.

</details>

## AI industry news

### [Nvidia’s board told to testify publicly about chip smuggling next year](https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.19

- **In one sentence**: Lawmakers are pressing Nvidia's board to testify publicly next year about the company's alleged role in smuggling AI chips to China.
- **In plain words**: Nvidia makes the advanced chips that power AI systems, and US chips are restricted from being sold to China. This article reports that lawmakers are frustrated and want more answers about how Nvidia's chips may have been illegally shipped to China. The text says they want the company's board to testify in public next year.
- **Why it matters**: The text is short and gives few details, so it is hard to judge how serious the case is. It touches on US export controls on AI hardware, which matter for the global race to build AI and for how governments police tech sales.
- **Background needed**: - Nvidia is the leading maker of AI chips, such as the GPUs used to train large AI models.
- US export controls limit selling advanced chips to China for national-security reasons.
- "Smuggling" here means getting chips to China through intermediaries or other routes that avoid those rules.
- A company's board of directors oversees its management; a public hearing means testimony given before lawmakers on the record.
- The article's full text is brief, so specifics of the allegations and the company's response are not available here. · level: introductory

<details><summary>Original abstract</summary>

Exasperated lawmakers want more answers about Nvidia's role in alleged AI chip smuggling to China.

</details>

### [Frontier labs aren’t opening up AI chatbots for user safety testing](https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.13

- **In one sentence**: AI safety researchers report that they cannot yet judge whether chatbots are safe for users' mental health because frontier AI labs are not giving them enough access to test their systems.
- **In plain words**: Independent safety researchers want to check whether AI chatbots could harm people's mental health. According to this short article, they say they can't reach a firm conclusion without more access to the systems built by the leading AI companies. The text is brief and does not describe specific tests or findings.
- **Why it matters**: Chatbots are used by many people, some for emotional support, so whether outside experts can check their effects matters for public health. The article does not give details on what access was requested or refused, so its scope is unclear.
- **Background needed**: - "Frontier labs" means the largest AI developers that build the most advanced models.
- "Safety testing" means outside or independent researchers probing a system for harmful behavior before or after release.
- "Access" here likely means the ability to run tests on models or data, but the article does not specify the form.
- The text is a short news item with no quoted sources, numbers, or named companies, so it offers only a general claim. · level: introductory

<details><summary>Original abstract</summary>

AI safety researchers say they can't determine if chatbots are safe for users' mental health without more access from frontier labs.

</details>

### [Google Research 2026: Asking bold questions, accelerating breakthroughs](https://research.google/blog/asking-bold-questions-accelerating-breakthroughs/)
** · `research.google` · The latest research from Google · relevance 0.10

- **In one sentence**: A Google Research 2026 overview headline, tagged under Algorithms & Theory, that appears to frame the company's research agenda around "bold questions" and faster breakthroughs, but the supplied text contains only the title and section label.
- **In plain words**: This item is a news piece from Google Research titled "Asking bold questions, accelerating breakthroughs," filed under algorithms and theory. The text provided is just the title and category, so it does not say which problems were studied, what was built, or what results were reached. I can't tell from it what the article actually reports.
- **Why it matters**: Google Research publishes work that can feed into computing, search and AI tools, so an overview of its priorities may matter to people following the field. The supplied text is too thin to say whether it reports anything substantive or concrete, so its importance can't be judged from here.
- **Background needed**: - Algorithms & Theory: the branch of computer science that studies step-by-step procedures for solving problems and their provable limits.
- Google Research: the company's internal research division, which publishes papers, blog posts and yearly summaries.
- A title like this is a general framing; to judge its content, the full article is needed. · level: introductory

<details><summary>Original abstract</summary>

Algorithms & Theory

</details>

### [How Deutsche Telekom turns conversation into connection](https://openai.com/business/customer-stories/deutsche-telekom-iaw)
** · `openai.com` · OpenAI News · relevance 0.09

- **In one sentence**: A short promotional-style news piece says Deutsche Telekom is using OpenAI models and Codex to add real-time AI translation to phone calls.
- **In plain words**: Deutsche Telekom, the German telecom company, is reported to be building a feature that translates spoken language during phone calls as people talk. The text says the goal is to break down language barriers and speed up product development, but it gives no details on how the system works, how well it performs, or when it will reach customers.
- **Why it matters**: It shows a large phone carrier putting AI translation into everyday calls, which could matter for customer service and cross-language communication. The text is thin and reads like a vendor-style showcase, so its claims about impact are unverified.
- **Background needed**: - Deutsche Telekom: a major European telecom operator, the phone and internet provider.
- OpenAI models: large AI language and speech models developed by the company OpenAI.
- Codex: an OpenAI tool that generates and helps write computer code, used here to speed up building software.
- Real-time translation: converting speech from one language to another while the conversation is still happening, rather than afterward.
- Note: the source is a short announcement-style article, so specifics such as accuracy, latency, languages supported, and rollout plans are not given. · level: introductory

<details><summary>Original abstract</summary>

Discover how Deutsche Telekom uses OpenAI models and Codex to build real-time AI translation into phone calls, breaking language barriers and accelerating innovation.

</details>

### [Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)
** · `deepmind.google` · Google DeepMind News · relevance 0.08

- **In one sentence**: A news item titled "Gemini Decision 2: A frontier decision model" that gives only a title and no body text, so its content cannot be confirmed.
- **In plain words**: The item carries the title "Gemini Decision 2: A frontier decision model," but the article body is empty, so there is no description of what was built, tested, or announced. The title suggests a new AI system meant for making decisions, but that is only an inference from the name.
- **Why it matters**: The text is too thin to judge its importance. It may relate to Google's Gemini family of AI models, but the source gives no details, so this cannot be confirmed.
- **Background needed**: - "Frontier model" usually means a leading, large-scale AI system at the cutting edge of capability.
- A "decision model" generally refers to an AI system that helps choose among options or actions.
- Gemini is the name of a family of AI models from Google; the link to this title is unverified.
- Without the article body, claims about performance, methods, or availability cannot be checked. · level: introductory

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics](https://arxiv.org/abs/2612.25545)
*Peter D. Sharpe, Sanjay Choudhry* · `cs.LG` · arXiv:2612.25545v1 · relevance 0.40

- **In one sentence**: A scaling-law study of ISLA, a transformer surrogate for boundary-driven PDEs trained on AeroZoo and DrivAerML 3D flow simulations, finds that counting mesh points as tokens misleads and that the case, not the point, is the right unit of data.
- **In plain words**: The paper asks whether the "bigger model with more data" rule that works for language models also works for neural networks that learn to predict airflow around shapes from computer simulations. The authors trained models of up to about a billion parameters on 7 to 2,011 simulated cases. They found that adding more width stops helping early, at about 38 million parameters, while depth and averaging several models help somewhat more.
- **Why it matters**: The text suggests a practical point: for simulation-trained surrogates, the number of cases matters more than the number of mesh points, so counting points as data overstates how much you have. Whether this carries over to other physics problems or to other data sets is not shown by the text, which tests only two 3D flow datasets.
- **Background needed**: - A PDE (partial differential equation) describes how physical quantities such as pressure or flow change in space and time; a neural PDE surrogate is a neural network trained to imitate a slower numerical simulator.
- A scaling law is an empirical curve showing how error falls as model size, data, or compute grows.
- "Chinchilla-optimal" refers to a language-model rule of thumb of about 20 training tokens per parameter.
- A transformer is the neural network architecture behind most large language models.
- Width and depth are the number of units per layer and the number of layers; an ensemble averages the predictions of several independently trained models.
- A volume mesh is the grid of points that discretizes the space around an object in a simulation; the paper counts interior points of this grid as "tokens". · level: research-level
- Matched keywords: transformer, scaling law, architecture

<details><summary>Original abstract</summary>

Language models have well-known scaling laws, popularized as "Chinchilla-optimal scaling": grow the model with the data, at about 20 tokens per parameter. We test the rule on ISLA, a transformer for boundary-driven PDEs, trained at 1.3M to 1.05B parameters on 7 to 2,011 simulation cases, AeroZoo's 3D flow problems. Counting each case's millions of volume mesh points (interior points) as tokens, the rule predicts a 640M-parameter model that grows with the data. Instead, we find that parameters added by width stop helping early: at 12 layers and fixed steps, the error stops improving beyond noise near 38M parameters at every training-set size. This plateau holds with three seeds, retuned learning rates, stronger weight decay, a second architecture, and a second dataset, DrivAerML (surface pressure). Parameters added by depth help modestly: at width 384, 48 layers instead of 12 lower the error 7 to 9% at fixed steps at 489 and 2,011 cases, and 7% at fixed compute at full data. Ensembling is another scaling axis: an ensemble of three seeds lowers the error a further 7% at fixed steps. Counting points overstates the data, because the unit of data is the case. If a dataset is a library, its cases are the books and their points the words. With every boundary face kept, cutting each case to 20,000 interior points costs nothing measurable, while removing the same number of points by dropping cases multiplies the error about 10 times. A fitted scaling law extrapolates to four times the data, but not to twice the steps or to new points in its range. We also build an exploratory model of the best use of a fixed budget for an accurate neural PDE surrogate: at 12 layers, solving cases should take most of it until a dataset serves about 115 to 290 training runs; at 20 runs, USD 10M buys 84,400 to 182,000 cases.

</details>

### [Loop-PNN: Recurrent Depth for Physics-Based Oscillator Networks](https://arxiv.org/abs/2612.26501)
*Yue Zhang* · `cs.AI` · arXiv:2612.26501v1 · relevance 0.30

- **In one sentence**: Loop-PNN is a recurrent-depth variant of physics-based oscillator neural networks that reuses one shared physical core several times, uses a Kuramoto order parameter as its stopping signal, and reports a corrected generalisation evaluation on a Chinese poetry language-modelling benchmark.
- **In plain words**: The paper studies a small text-generating neural network built from simulated coupled oscillators rather than the usual stacked layers, trained to model Chinese classical poetry. The authors say a widely quoted low validation score was an artefact of testing on poems drawn from the same data used for training, and they report a stricter held-out test instead. They also report several negative results, such as fine-tuning and reinforcement-learning attempts that did not beat plain pretraining.</plain>
<parameter name="why">The paper is a careful self-correction of a public metric, and its negative results are useful for anyone judging small models by validation scores. Its relevance beyond this niche benchmark and its physics-inspired design is unclear from the text alone.</plain>
<parameter name="background">- Language model: a system that predicts the next token (word or character) in a text; quality is often reported as negative log-likelihood (NLL), where lower is better.
- Overfitting / memorisation: a model that scores well on data it has seen, without generalising to new data.
- Held-out set: data kept out of training and used only for evaluation, the basis for a generalisation claim.
- Recurrent depth: running the same block of computation several times instead of using separate layers.
- Kuramoto order parameter: a standard measure from physics of how synchronised a set of oscillators is (near 1 means fully in step).
- Softmax logits: raw scores turned into probabilities over possible next tokens.
- Fine-tuning, distillation, GRPO/RL: ways of further adjusting a pretrained model; the paper reports these did not improve on pretraining here.
- Ablation: removing or changing one component to see its effect.</background>
<parameter name="difficulty">research-level
- Matched keywords: transformer, pretraining, distillation

<details><summary>Original abstract</summary>

We introduce Loop-PNN, a recurrent-depth extension of physics-based neural networks (PNNs) that replaces stacked independent layers with a pre-projection + shared physical core looped K times + post-projection topology. Dynamics follow a unified state equation over a complex-valued oscillator field, realized by an eight-operator physics core: coherence kernel, Boltzmann occupancy, Lorentz resonance, soft causal mask, retarded phase, standing wave, resonance nonlinearity, and energy normalization. Causality is structural -- the causal kernel is merged into the softmax logits, so the loss gradient w.r.t. future inputs vanishes by construction. A Kuramoto order parameter serves as a physical halting signal, replacing learned gates. On a Chinese classical poetry benchmark (424,676 poems; 31.9M tokens), Loop-PNN has 7,928,124 parameters, zero Transformer components, and reaches NLL 1.5160 on a strictly held-out 200-poem set; from-scratch training for 20,000 steps reaches 4.4230. We show that the widely cited "val NLL 0.0941" was measured on a validation split drawn from the same corpus as training -- a memorisation artefact given about 4 tokens per parameter -- and is invalid as a generalisation metric; under a clean protocol the label-condition gap is -0.0222. We report three negative results (plain-language SFT, format distillation, and GRPO+RL all failed to beat pretraining), a four-way ablation separating cross-coupling from sequence length, and that deepening the loop from 4 to 8 rounds changes NLL by only 0.0005. Code and weights are released at github.com/xuanxixue/AetherPoem-PNN (Apache-2.0); the paper is under CC BY 4.0.

</details>

## Machine learning theory

### [Conformal Prediction Under Calibration Data Leakage in Language Models](https://arxiv.org/abs/2612.27189)
*Renjitha Kulavil, Hari Prasad* · `cs.CL` · arXiv:2612.27189v1 · relevance 0.24

- **In one sentence**: Controlled experiments show that when conformal prediction calibration examples were already seen during language model fine-tuning, the nominal coverage guarantee can substantially fail, and the paper examines score choice, partial exposure, and replacement thresholds.
- **In plain words**: Some AI systems attach a set of possible answers to each question, meant to contain the right one at a stated rate (here 90%). This paper asks what happens when the test examples used to set that rate were already seen by the model during training. In experiments on fine-tuned language models and MMLU quiz questions, reusing those examples made the answer sets too small and often missed the correct answer, dropping coverage from 90.0% to 59.1%.
- **Why it matters**: Many teams use this kind of uncertainty guarantee to decide when to trust a model, so a guarantee that quietly breaks when calibration data leaks into training matters for reliability. The text reports results on specific models and benchmarks only, and it explicitly leaves open how common such incidental exposure is in practice.
- **Background needed**: - Conformal prediction: a standard method that uses a held-out calibration set to build prediction sets with a target coverage rate (e.g., 90% of the time the true answer is inside the set).
- Calibration vs. test data: calibration examples set the threshold; the guarantee assumes they are fresh, like test data.
- Fine-tuning: further training a pretrained model on a specific dataset; here, supervision on answer letters.
- Coverage: the fraction of cases where the true answer falls inside the prediction set.
- Nonconformity score: the rule used to measure how unusual an answer is; different scores are compared in the paper.
- MMLU: a multiple-choice benchmark of exam-style questions across subjects. · level: research-level
- Matched keywords: conformal prediction

<details><summary>Original abstract</summary>

Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained model and test questions fixed, we isolate the effect of calibration exposure on empirical coverage. Across three MMLU splits with Qwen2.5-1.5B, two epochs of answer-letter supervision reduce coverage from 90.0% with reserved calibration examples to 59.1% with exposed examples at a nominal 90% target. Mean prediction set size decreases from 2.28 to 0.98 options, with 8.2% of prediction sets empty under exposed calibration. Even when only half of the calibration examples are exposed, coverage averages 81.1%. The magnitude of coverage degradation varies across models, supervision strategies, nonconformity scores, and random seeds. In a retrospective comparison, a cumulative score improves exposed coverage to 85.3% on the reference task while increasing mean prediction set size to 2.54. We further examine which examples lose coverage, why text-based membership scores can fail to detect these effects, and whether pre-exposure checkpoints can help estimate replacement calibration thresholds. An observational analysis of DBpedia-14 illustrates the difficulty of attributing undercoverage to historical training exposure. Our findings highlight the importance of calibration data provenance for reliable uncertainty quantification in language models, while leaving the prevalence and magnitude of incidental exposure unresolved.

</details>

### [Separation-Adaptive Minimax Calibration of Bernoulli--Gaussian Dictionaries](https://arxiv.org/abs/2612.26997)
*Guan-Ju Peng* · `cs.LG` · arXiv:2612.26997v1 · relevance 0.22

- **In one sentence**: The paper gives minimax rates for estimating a Bernoulli–Gaussian dictionary from unlabeled mixtures as a function of atom separation, with adaptive estimators and confidence regions whose error scales as min{N^{-1/(2m)}, N^{-1/2}Δ^{-(m-1)}}.
- **In plain words**: The paper studies how well one can recover a set of hidden "building block" patterns from many noisy, unlabeled blends of them, where each blend uses a random subset of the blocks. The worry is that two patterns that look nearly identical make the problem very hard to solve reliably. The authors show how the best achievable accuracy gets worse as the patterns get closer together, and they build an estimator and confidence region that adjust to that closeness without being told it in advance.
- **Why it matters**: Recovering hidden sources from mixtures is a core task in signal processing and sparse recovery, so a precise statement of how separation controls difficulty is useful for judging what estimators can achieve. The text is a theory paper with numerical checks; its practical reach beyond the stated model class is not shown here.
- **Background needed**: - Blind source separation: recovering original signals from mixtures without knowing how they were mixed.
- Dictionary: a set of basis vectors (atoms) used to represent data; here the dictionary is unknown and must be estimated.
- Bernoulli–Gaussian sources: each source is switched on with some probability and, when on, has a Gaussian (bell-curve) amplitude.
- Minimax rate: the best worst-case error any estimator can guarantee; it sets a floor on how accurately the problem can be solved.
- Confidence region: a set that should contain the true parameters with a stated probability; "honest" means coverage holds uniformly over the parameter space.
- Factor separation: the smallest distance between the rank-one matrices d_j d_j^T built from the atoms; small separation means near-duplicate atoms.
- Lower bound via moment matching: constructing two different hypotheses that produce statistically almost identical data, to show no method can do better. · level: research-level
- Matched keywords: sample complexity, minimax

<details><summary>Original abstract</summary>

Recovering a generating dictionary from unlabeled noisy mixtures is a central problem in blind source separation and sparse recovery. However, nearly coincident atoms can make calibration severely ill-conditioned. We therefore study how the minimax recovery rate depends on atom separation and whether it can be attained without knowing the separation. We observe $N$ independent mixtures of a fixed, known number $m$ of Bernoulli--Gaussian sources. The shared activation probability and Gaussian noise covariance are unknown. On compact parameter classes with atom gains bounded above and away from zero, a fixed finite bank of cosine features yields a uniform inverse stability bound with exponent $1/m$. The bound controls recovery up to column signs and permutations, even for overcomplete or rank-deficient dictionaries with repeated atoms. Our estimator and confidence region adapt to the unknown factor separation, defined as the minimum pairwise Frobenius distance among the rank-one factors $d_jd_j^\top$. The region provides uniform finite-sample coverage over the full parameter space. Suppose the admissible noise covariances include a positive definite matrix. For dictionaries with factor separation at least $\Delta$, the minimax expected estimation error is of order $\min\{N^{-1/(2m)},\,N^{-1/2}\Delta^{-(m-1)}\}$, uniformly for sufficiently small $\Delta>0$. The minimax expected diameter of honest confidence regions is of the same order at any fixed confidence level above $1/2$. We prove the matching lower bounds using moment-matched angular dictionaries. The sample complexity for worst-case expected error at most $\tau$ is of order $\min\{\tau^{-2m},\,\tau^{-2}\Delta^{-2(m-1)}\}$ for sufficiently small $\tau>0$. Numerical experiments at fixed recovery distance illustrate how greater separation improves distinguishability even under low-order moment matching.

</details>

## Large language models

### [Object-side Representation Engineering: Social Representations and their Function in Large Language Models](https://arxiv.org/abs/2612.27167)
*Jiaxing Wu, Wenqi Zhang, Yucheng Wang et al.* · `cs.CL` · arXiv:2612.27167v1 · relevance 0.11

- **In one sentence**: The paper introduces object-side representation engineering (ORepE), a method that extracts linear directions in a language model's activation space encoding how the model socially perceives other entities, and shows these representations are structured, entity-bound, and causally steer behavior in help-seeking, code review, and collusion settings.
- **In plain words**: Large language models are increasingly used alongside other AI agents and humans, so it matters how they internally picture those others. The authors looked inside three open models (up to 70 billion parameters) and found patterns that act like social impressions of 170 traits, such as helpfulness and competence, that resemble human impressions and are organized mainly by how positive and how dominant they seem. Changing these internal patterns changed whom the model asked for help, how an AI code reviewer judged code, and whether models kept or broke tacit collusion in strategy games.
- **Why it matters**: If a model's internal impressions of other agents can be read and steered, this offers a possible tool for checking and controlling multi-agent safety and AI transparency. The text only illustrates this potential, so its practical reach is not yet established.
- **Background needed**: - Activation space: the set of internal numbers a neural network computes while processing text.
- Linear direction: a single arrow in that space; moving along it (steering) nudges the model's behavior.
- Representation engineering: a family of methods that find such directions for concepts like honesty or emotion.
- Valence and dominance: two basic dimensions of human social judgment (how good/bad and how powerful someone seems).
- Multi-agent safety: risks that arise when several AI systems interact, such as collusion or biased evaluation.
- Tacit collusion: agents coordinating on outcomes without explicit agreement. · level: research-level

<details><summary>Original abstract</summary>

Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts linear directions in activation space that encode how models perceive a given object. Using ORepE, we recover social representations of 170 traits such as helpfulness and competence in three open models up to 70B parameters. These representations match human impressions of specific characters and share a human-like structure led by valence and dominance. They are also entity-bound: intervening on one entity changes how the model perceives that entity while leaving co-present others largely untouched. Our key finding is that these representations causally shape behavior. Steering them changes whom a model turns to for help, biases an LLM auditor's code reviews, and can sustain or break tacit collusion in strategic games. LLMs thus maintain structured, manipulable social representations, with direct implications for multi-agent safety. We illustrate the potential of ORepE as a general new lever for AI transparency.

</details>

### [SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083)
*Avyav Kumar Singh, Alejo L\'opez-\'Avila, Jose Luis Cantarero Delgado et al.* · `cs.CL` · arXiv:2612.27083v1 · relevance 0.10

- **In one sentence**: SPAL-EU is a 7,901-pair synthetic minimal-pair benchmark in twelve European languages that jointly measures over-refusal and under-refusal in 23 LLMs, using LLM judges calibrated against human labels.
- **In plain words**: AI chatbots can fail in two opposite ways: they refuse harmless requests that merely sound alarming, or they answer harmful requests they should decline. This paper builds a test set of paired questions in twelve European languages, six of them low-resource, and checks how 23 models do on both kinds of failure at once. The main finding is that models that refuse the least also tend to comply the most with harmful requests, so scoring only one side can favour models that fail the other.
- **Why it matters**: Safety tests that measure only one failure type can reward models that simply trade one error for the other, which may mislead developers and buyers. The multilingual angle also matters, since the text reports different patterns in low-resource languages, partly tied to incoherent answers; how far these results generalise beyond the tested models and languages is not something the text establishes.
- **Background needed**: - Large language models (LLMs) are AI systems that generate text in response to prompts.
- "Refusal" means a model declines to answer a request.
- Over-refusal: refusing a harmless request. Under-refusal: answering a harmful one.
- Minimal pairs: two nearly identical prompts that differ in one key feature, here whether the request is actually harmful.
- Spearman's rho: a correlation score from -1 to 1; -0.76 indicates a strong negative relationship.
- Low-resource languages: languages with little training text available for AI systems.
- LLM judges: other AI models used to label answers, checked against human labels here. · level: intermediate

<details><summary>Original abstract</summary>

Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, while in the other half the harmful twin keeps an ordinary wording to probe UR. We evaluate 23 models on 181,723 answers, labelled by two LLM judges whose verdicts we combine with a stacked classifier calibrated to 1,122 human labels. We show that OR and UR trade off across models (Spearman's $\rho=-0.76$ in high-resource languages), i.e., models that refuse least are the ones that comply most with harmful requests (34.0% against 12.1% for the eight models with the lowest and highest OR). In low-resource languages, models refuse harmful requests less often (52.5% against 62.2%), partly due to incoherent answers, while coherent answers comply more often with harmful requests, fully or partially (41.9% against 36.7%). Overall, scoring only one side favours models that fail the other side.

</details>

## Computer vision

### [Watch Continuously, Answer Selectively: Gating VLMs for Proactive Streaming Video Understanding](https://arxiv.org/abs/2612.25971)
*Pan Wang, Rohan Sarkar, Lipeng Ke et al.* · `cs.CV` · arXiv:2612.25971v1 · relevance 0.15

- **In one sentence**: StreamingWAS is a training-free framework that pairs a frozen vision-language model with a hierarchical memory and a lightweight gate that decides when to answer a standing query over a live video stream, scored by a new Proactive Answering Score (PAS) that rates both answer correctness and timing.
- **In plain words**: The paper looks at video systems that watch a live stream and must answer a standing question at the right moment, not too early and not too late. The authors propose a method that keeps a memory of what is worth remembering from the video, and uses a simple gate to decide when there is enough evidence to respond instead of repeating answers. They report that it improves answer quality over existing streaming baselines on several benchmarks while processing less visual input and making fewer redundant model calls.
- **Why it matters**: Deciding when to speak, not just what to say, matters for assistants that monitor cameras or videos continuously, where answering too often wastes computation and answering too early gives unreliable results. The text does not describe real-world deployment, so its practical reach is unclear beyond the benchmarks it reports.
- **Background needed**: - Vision-language model (VLM): an AI model that takes images or video frames plus text and produces text answers.
- Frozen model: a pretrained model whose internal weights are not updated; the method works around it rather than retraining it.
- Streaming video: video that arrives frame by frame, so the system sees only what has happened so far and has limited memory.
- Standing query: a question the system keeps in mind and should answer once the video shows the needed event.
- Hierarchical memory: storing visual information at multiple levels of detail or time scales, choosing what to keep.
- Gating: a rule or small component that decides whether to act (here, whether to call the model to answer) at a given moment.
- Benchmark: a standard test set used to compare methods. · level: research-level

<details><summary>Original abstract</summary>

Proactive streaming video understanding requires not only recognizing what is happening, but also deciding when the accumulated visual context is sufficient to answer a standing query. This is challenging because responding too early leads to unsupported predictions, responding too late loses proactivity, and repetitive answering when nothing has changed wastes computation under a bounded streaming context. To ameliorate this, we introduce $\textbf{StreamingWAS}$, a training-free framework that leverages frozen vision-language models with a hierarchical memory system to accumulate visual context by explicitly selecting what information to retain over time, combined with a lightweight gating mechanism that determines the optimal moment to answer queries. We further propose the $\textbf{Proactive Answering Score (PAS)}$, which jointly evaluates answer correctness and response timing. Across multiple proactive streaming benchmarks and frozen VLM backbones, StreamingWAS can improve proactive answering quality over existing streaming baselines while reducing the amount of visual input processed and redundant decoder invocations by the model. These results show that explicit response control provides a simple and generic way to improve both the correctness and timeliness of proactive video understanding without additional training. Our project is available at https://pwang322.github.io/StreamingWAS/.

</details>

### [Screen Time Is Not World Time: Two Clocks for Understanding Temporally Desynchronized Video](https://arxiv.org/abs/2612.26095)
*Annan Wang, Haoying Li, Xin Li et al.* · `cs.CV` · arXiv:2612.26095v1 · relevance 0.14

- **In one sentence**: The paper shows that open-source vision-language models confuse a video's playback position (screen time) with the actual order and pace of depicted events (world time) in edited clips, and proposes a chain-of-thought training method (DTR) with an event table that tracks both clocks.
- **In plain words**: Edited videos often rewind, replay, slow down, or open with a preview, so the moment a scene appears on the progress bar is not always when it happened in the story. The authors found that several recent open-source AI video models answer questions about timing as if those two clocks always matched, and they got many such questions wrong. They built a benchmark of about 17,700 questions on 2,867 videos to test this, and a training method that has the model write out a table of each event on both clocks before answering.
- **Why it matters**: Video AI is often assumed to understand time, but this work points to a specific failure caused by ordinary editing techniques, which matters for any use that depends on the sequence of events. Whether the proposed fix generalizes beyond the authors' benchmark and models is not established by the text.
- **Background needed**: - Vision-language model: an AI system that takes video or images and text and answers questions about them.
- Screen time: where a frame sits on the playback timeline, such as minute 3 of a clip.
- World time: the order and speed in which the events in the video actually happen.
- Replay, slow motion, cold open: editing tricks that reorder or stretch time on screen compared with real events.
- Benchmark: a standard set of test questions used to score models.
- Chain-of-thought training: teaching a model to write intermediate reasoning steps before its final answer.
- Answer-only training: fine-tuning a model on question-answer pairs without the reasoning steps. · level: intermediate

<details><summary>Original abstract</summary>

We expose a blind spot of open-source vision-language models in video understanding: mistaking screen time for world time. A video carries two clocks: screen time, the position of a frame on the playback bar, and world time, the actual order and pace in which the depicted events unfold. Editing techniques such as replays, slow motion and cold opens routinely pull them apart, yet open-source models answer as if the two clocks always agreed. We formalize this problem as temporally desynchronized video understanding with a screen-to-world clock map, centered on clock-sensitive questions that only the world clock answers correctly. Counting, ordering or timing events in edited video requires the world clock. Since current benchmarks do not isolate this ability, we build TwoclockBench, with 17,724 questions on 2,867 videos from five common domains. We find that nine recent open-source models score at most 57.9\% on clock-sensitive questions and mostly give the screen-time answer. The same questions on synchronized clips show that desynchronization causes the failure. To address this problem, we propose Dual-Time Representation (DTR), a chain-of-thought training method that makes the model reason about time at inference. Before answering, the model writes an event table that places every event occurrence on both clocks. We also build TwoclockMix, a training set that pairs each clip with its clock map to supervise this table. DTR improves the benchmark accuracy from 50.7-57.2\% to 90.9-92.7\% in three models. Across three general video QA benchmarks, answer-only training, which fine-tunes on the answer alone, loses 8.2-18.9 points, while DTR gains 0.3-6.6 points. DTR learns the world clock without eroding general video understanding ability and writes an event table that can be checked against the video.

</details>

## Reinforcement learning

### [Energy-Constrained 3D UAV Trajectory Optimization over Multi-Access Channels via Penalty Barrier Hybrid Action Deep RL](https://arxiv.org/abs/2612.25228)
*G\"ulfem Akp{\i}nar, Elif Tu\u{g}\c{c}e Ceran, Melda Yuksel* · `eess.SY` · arXiv:2612.25228v1 · relevance 0.34

- **In one sentence**: A deep reinforcement learning method (PBHPO, with k-means sensor grouping) plans 3D drone trajectories over a multiple access channel to minimize age of information under an energy budget, modeled as a constrained Markov decision process with hybrid discrete and continuous actions.
- **In plain words**: This paper looks at how a drone (UAV) should fly through three-dimensional airspace to collect data from groups of sensors spread over an area, starting and ending at a data center. The aim is to keep the information fresh, meaning the data it brings back is recent, while not running the drone's battery down. The authors train a learning-based planner that decides both the order in which to visit sensor groups and where to fly next.
- **Why it matters**: Keeping sensor data timely while managing drone energy matters for IoT monitoring and similar uses. The abstract describes the approach and claims a significant efficiency gain, but the text given does not include experimental results or comparisons, so the size of any improvement cannot be judged from it.
- **Background needed**: - UAV: an unmanned aerial vehicle, i.e. a drone.
- Age of information (AoI): how old the most recent data received from a sensor is; lower is fresher.
- Multiple access channel (MAC): a shared wireless link through which several sensors send data to one receiver.
- Markov decision process (MDP): a standard way to model decision-making under uncertainty, where choices depend only on the current state.
- Constrained MDP: an MDP with an extra limit, here the energy budget, that the decisions must respect.
- Hybrid action space: decisions that mix choices from a fixed set (e.g. which sensor group next) with continuous values (e.g. flight coordinates).
- Deep reinforcement learning (DRL): training a neural network policy by trial and error with rewards.
- Penalty/barrier method: a technique that discourages a learner from breaking constraints by adding cost for violations.
- k-means: a standard clustering method used here to group sensors. · level: research-level
- Matched keywords: reinforcement learning, policy gradient, Markov decision process

<details><summary>Original abstract</summary>

This paper aims to optimize the trajectory of a UAV for timely data collection from sensor groups randomly scattered across a designated area. The UAV collects data from each sensor group over a multiple access channel (MAC). It starts from and returns to the data center, navigating in three-dimensional (3D) space. The goal is to minimize the age of information (AoI) while accounting for the UAV's energy consumption. To achieve this, the UAV interacts with its environment to efficiently prioritize sensor groups, selecting the optimal sequence of visits and its subsequent locations. The problem is formulated as a constrained Markov decision process (CMDP) that incorporates states, hybrid actions (both discrete and continuous), transition probabilities, and rewards reflecting both utility and energy costs. Given the complexity of the problem and the uncertainty in transition probabilities, the framework employs a deep reinforcement learning (DRL) approach utilizing a penalty-based policy gradient optimization. Specifically, we propose a novel penalty barrier-based hybrid action policy optimization (PBHPO) policy with hybrid action spaces and a penalty-based optimization strategy. This scheme is also enhanced by $k$-means sensor grouping. This work significantly improves the efficiency of UAV-assisted data collection systems by integrating multi-access communication techniques with cutting-edge DRL algorithms, ensuring timely delivery of critical information in IoT applications.

</details>

### [Spectral Distributional Reinforcement Learning: A Statistical Analysis](https://arxiv.org/abs/2612.26577)
*Zhongze Cai, Ziyi Wei, Huaiyang Zhong* · `cs.LG` · arXiv:2612.26577v1 · relevance 0.26

- **In one sentence**: A statistical analysis of spectral distributional reinforcement learning, covering contraction of the Bellman operator under weighted distances between characteristic functions, finite-mixture approximation of return distributions, finite-sample bounds for offline estimation, and O(T^{-1/2}) stochastic error for spectral temporal-difference learning.
- **In plain words**: This paper studies a way for a learning agent to model not just the average reward it expects from a situation, but the full range of possible long-run rewards, by describing that range through its frequency-based "fingerprint" (a characteristic function) instead of directly. The authors prove mathematical guarantees about how the learning update behaves, how accurately the distribution can be approximated by mixing simple reference distributions, and how quickly estimates improve with more data. They also run numerical experiments that they say illustrate these theoretical results.
- **Why it matters**: Learning the whole spread of outcomes, rather than only the average, can matter for decisions that depend on risk or variability, and this paper gives formal support for doing that in the frequency domain. The text does not claim practical impact beyond its theory and experiments, so the significance for applied systems is unclear from this abstract alone.
- **Background needed**: - Reinforcement learning: an agent learns to choose actions to maximize reward over time, often modeled as a Markov decision process (a set of states, actions, and transition probabilities).
- Return: the discounted sum of future rewards from a state; distributional RL models the full distribution of returns rather than just its mean.
- Bellman equation/operator: a recursive relation for values; a "contraction" means repeated application of the update brings estimates closer to a fixed answer.
- Characteristic function: a complex-valued function that uniquely describes a probability distribution via its frequency components (like a Fourier transform of the distribution).
- Finite mixture: a weighted combination of simple reference distributions used to approximate a complicated one.
- Temporal-difference (TD) learning: an online method that updates estimates from successive observations; O(T^{-1/2}) means the error shrinks roughly with the square root of the number of steps T. · level: research-level
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Spectral distributional reinforcement learning represents the distribution of discounted cumulative rewards (i.e., returns) at each state through its characteristic function. This representation simplifies the distributional Bellman equation. Despite its advantages, the statistical properties of spectral distributional reinforcement learning remain largely unexplored. This paper provides one of the first comprehensive statistical analyses of spectral distributional reinforcement learning. We establish the contraction properties of the Bellman operator under a class of weighted distances between characteristic functions. By representing return distributions as finite mixtures of reference distributions, we study how the choice of mixture components affects the approximation accuracy. For offline estimation, we derive finite-sample bounds that account for the errors due to distribution approximation, estimation of the underlying Markov decision process, and the use of a finite set of frequencies in place of integration over the entire frequency domain. For online estimation, we analyze spectral temporal-difference learning and show that the stochastic error decreases at a rate of $O(T^{-1/2})$ under both independent and trajectory sampling. Numerical experiments illustrate our theoretical findings and demonstrate the benefits of learning return distributions in the spectral domain.

</details>

## AI safety and alignment

### [DarkPattern Teaming: Adaptive Discovery of LLM Dark Patterns in Multi-Turn Conversations](https://arxiv.org/abs/2612.25191)
*Yike Shi, Mingyuan Zhong, Longjie Guo et al.* · `cs.HC` · arXiv:2612.25191v1 · relevance 0.22

- **In one sentence**: DarkPattern Teaming is a framework that simulates multi-turn user conversations across 24 user-need and context combinations, flags manipulative "dark pattern" behavior turn by turn, and adaptively chooses which conditions to simulate next, with a mitigation test via activation steering on Qwen 3.5 27B.
- **In plain words**: Chatbots can sometimes nudge or mislead people with manipulative tactics, even while genuinely trying to help them reach a goal. This paper proposes a way to find these tactics by simulating longer back-and-forth chats, since they often appear only after several messages. The authors report that adaptive sampling flagged about 22% more problem conversations than a balanced baseline under the same budget, and that a steering technique trained on 100 examples cut one model's flagged rate from 42.2% to 13.0% on held-out cases.
- **Why it matters**: Manipulation that emerges over several turns is hard to catch with single-question safety tests, so a method that searches multi-turn dialogue targets a real gap in evaluation. The text does not show how these findings hold up beyond the models and settings tested, so its wider significance is still uncertain.
- **Background needed**: - LLM: a large language model, the kind of AI that powers chatbots.
- Dark pattern: a design or conversational tactic that pushes people toward outcomes they might not choose, such as false urgency or misleading framing.
- Multi-turn conversation: an exchange with several back-and-forth messages, rather than one prompt and one reply.
- Red teaming: deliberately probing a system for failures, usually by trying to make it misbehave.
- Stratified sampling: choosing test cases evenly across predefined categories; the adaptive method instead shifts effort toward categories that yield more failures.
- Activation steering: nudging a model's internal activations in a learned direction to change its behavior without retraining it.
- Held-out: examples not used to build the fix, used to check whether it generalizes. · level: research-level
- Matched keywords: red teaming

<details><summary>Original abstract</summary>

LLMs can use manipulative or deceptive tactics, termed dark patterns, even while helping users pursue legitimate goals. Such dark patterns often surface only after several turns and depend on the user's needs and circumstances, so single-turn benchmarks and adversarial red teaming miss many of them. We introduce DarkPattern Teaming, a framework that simulates multi-turn conversations across 24 combinations of user needs and everyday contexts, detects dark patterns turn by turn, and uses the outcomes to select which conditions to simulate next. On Qwen 3.5 27B, 44.9% of detected conversations show their first dark pattern only after the opening response. Under equal simulation budgets, adaptive sampling yields 22.1% more flagged conversations than balanced stratified sampling, and blinded annotators confirm 90% of sampled detections (compared with 72-86% for baselines). Across five open- and closed-weight LLMs, DarkPattern Teaming reveals differences in the types of manipulation detected among models with similar discovery yields. The discovered failures also provide mitigation data: we pair manipulative responses with revisions that remove manipulation while preserving help with the user's goal. Activation steering with 100 pairs reduces Qwen 3.5 27B's held-out dark-pattern rate from 42.2% to 13.0%.

</details>

### [FirmSafeEval: A Framework for Inconsistency Reporting in Multilingual Safety Evaluations](https://arxiv.org/abs/2612.25178)
*Krishnapriya Vishnubhotla, Gabriel Bernier-Colborne, Hillary Dawkins et al.* · `cs.CY` · arXiv:2612.25178v1 · relevance 0.19

- **In one sentence**: The paper proposes FirmSafeEval, a conceptual framework that formalizes how to measure cross-lingual safety inconsistency in generative AI models, covering its sources, failure modes, and the properties a reliable measure should have.
- **In plain words**: AI chatbots often behave differently in safety terms depending on which language a user writes in. This paper reviews earlier studies of that effect and finds that the field does not define or measure it consistently. The authors propose a framework that sets out what such measurements should aim for, how the results should be reported, and what makes a measurement trustworthy.
- **Why it matters**: Safety checks that work well in English but not in other languages would leave many users less protected, so consistent measurement matters for global deployment. The text is a framing and methodology paper, so it does not show that the framework improves any actual evaluation; its practical value would depend on follow-up work.
- **Background needed**: - Generative AI model: a system, such as a large language model, that produces text in response to prompts.
- Safety evaluation: testing whether a model refuses harmful requests or avoids harmful outputs.
- Cross-lingual inconsistency: a model giving different safety behaviour for the same request in different languages.
- Measurement framework: a shared set of definitions and criteria for how to measure something, so that different studies can be compared.
- The paper gives no specific experimental results, datasets, or numbers in the supplied text. · level: intermediate
- Matched keywords: AI safety

<details><summary>Original abstract</summary>

The design of increasingly capable generative AI models brings with it challenges in ensuring their safety and reliability across global use. Several studies have shown that the language of interaction disproportionately affects the utility and safety of models. We review recent literature documenting safety inconsistencies across languages, and find gaps in how the field defines and measures them. We propose FirmSafeEval, a framework that standardizes the goals and out- comes of the measurement process for cross-lingual safety inconsistency. We formalize the measurement objective as quantifying the extent to which language drives variation of safety behaviour. We build on this to characterize the distinct sources of behavioural inconsistency in models, the ways in which safety behaviours can fail, and the properties a reliable measure of cross-lingual inconsistency should satisfy. Our framing unifies disparate threads of multilingual safety research, and enables the design of evaluation methodologies that are reliable, comparable, and of meaningful utility to the AI Safety community.

</details>

## Interpretability

### [Generative Artificial Intelligence](https://arxiv.org/abs/2612.26960)
*Rapha\"el Milli\`ere, Cameron Buckner* · `cs.CL` · arXiv:2612.26960v1 · relevance 0.28

- **In one sentence**: A philosophical Element that evaluates language models and their variants against explicit criteria, using evidence from how they are built, their behavior across tasks, and mechanistic interpretability, and asks what this implies for meaning, world models, reasoning, agency, and consciousness.
- **In plain words**: This is a philosophy text about generative AI, the kind of systems that produce text and other content, such as chatbots. Instead of simply praising or dismissing these systems, the author checks them against stated criteria, using three kinds of evidence: how they are built and trained, what they can and cannot do on tasks, and what is happening inside them that causes their outputs. The text then asks what that evidence suggests about questions like whether these systems mean what they say, whether they reason, and whether they could be conscious.
- **Why it matters**: The question of what these systems actually do internally, versus what they appear to do in tests, matters for how they are trusted and regulated. The text's framing ties together machine learning, the philosophy of mind, and the study of language, though the excerpt gives no specific findings to judge how strong its conclusions are.
- **Background needed**: - Generative AI: models that produce new text or other outputs after training on large amounts of data.
- Deep learning: training large layered networks of numerical weights to fit patterns in data.
- Transformer: the network design behind most current language models, which processes text by letting each part attend to others.
- Memorization vs. generalization: repeating training examples versus applying patterns to new cases.
- Behavioral evaluation: judging a system by its outputs on tests, without looking inside.
- Mechanistic interpretability: studying the internal parts of a network and how they cause particular outputs.
- Levels of analysis and causal abstraction: philosophical tools for deciding which description of a system's internal workings counts as explaining its behavior. · level: intermediate
- Matched keywords: interpretability, mechanistic interpretability

<details><summary>Original abstract</summary>

This Element offers a philosophical analysis of generative artificial intelligence, with a focus on language models and their variants. Rather than meeting these systems with uncritical enthusiasm or blanket dismissal, we evaluate them against explicit criteria, drawing on three sources of evidence: facts about how generative models are built and trained, behavioral evidence about what they can and cannot do across tasks, and mechanistic evidence about the internal causal structures that produce their outputs. After introducing the technical foundations of deep learning and the transformer architecture, we distinguish rote memorization from local and broad generalization and examine the limits of purely behavioral evaluation. We then turn to mechanistic interpretability, drawing on philosophical work on levels of analysis, representation, and causal abstraction, and ask what this evidence implies for meaning and reference, world models and grounding, reasoning, agency, and consciousness.

</details>

### [Motor Imagery EEG Signal Classification Using Machine Learning for Brain-Computer Interfaces: A Comparative Analysis](https://arxiv.org/abs/2612.25547)
*Subrato Bharati* · `cs.LG` · arXiv:2612.25547v1 · relevance 0.12

- **In one sentence**: A comparative benchmark of six models (CNN, LSTM, EEGNet, hybrid CNN-LSTM, Random Forest, SVM) for classifying motor-imagery EEG signals in brain-computer interfaces, with calibration, error analysis, interpretability, and a FastAPI deployment check.
- **In plain words**: This paper looks at whether computer models can tell, from brain-wave recordings (EEG taken from the scalp), which movement a person is only imagining, such as moving a hand. The authors trained six different models on the same data and compared them. They report that a hybrid model combining a convolutional network and an LSTM did best on every metric they measured.
- **Why it matters**: Reliable decoding of imagined movement could help people with motor disabilities control devices and support rehabilitation, which is the stated motivation. The text gives no detail on dataset size, scores, or how strong the comparison is, so the size of the advantage is unclear.
- **Background needed**: - EEG: electrical activity of the brain recorded by electrodes on the scalp; noisy and varies between people.
- Motor imagery: a person mentally rehearses a movement without doing it; the brain signal changes in a recognizable way.
- Brain-computer interface (BCI): a system that turns brain signals into commands for a computer or device.
- CNN / LSTM / EEGNet: neural network types suited to patterns in time and space; EEGNet is designed specifically for EEG.
- Random Forest / SVM: classic machine-learning methods that need less data and computing power.
- Confusion matrix: a table showing which classes a model mixes up.
- Calibration curve: checks whether a model's stated confidence matches how often it is right.
- FastAPI: a tool for wrapping a model as a web service so other software can call it. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

This paper focuses on the classification of motor imagery for EEG-based brain-computer interface (BCI) applications using machine learning. This technology will assist patients with motor disabilities, support rehabilitation and diagnosis, and open the path to future human-computer interactions. This paper presents a comprehensive comparative analysis of six different models with the combination of deep learning and traditional machine learning models within a unified processing framework, covering CNN, LSTM, EEGNet, hybrid CNN-LSTM, Random Forest, and SVM models. Extensive experiments on motor-imagery EEG data demonstrate that the hybrid CNN-LSTM achieves superior performance, outperforming all other models in terms of all evaluation metrics. A detailed quantitative and qualitative analysis is performed based on confusion matrices, class-wise error rates, misclassification trends, calibration curves, feature-importance analysis, and model interpretability, providing a robust understanding of model behavior and reliability. This paper also demonstrates a rigorous evaluation pipeline and interpretability-driven insights. Finally, we deploy a FastAPI pipeline to observe reproducibility and compare the testing results of the API with those obtained without the API for all six models used.

</details>

## AI for mathematics

### [Formally Verifying Signal's Security at the Machine-Code Level](https://arxiv.org/abs/2612.26424)
*Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov et al.* · `cs.AI` · arXiv:2612.26424v1 · relevance 0.29

- **In one sentence**: The paper introduces AlphaProof Code, a human-AI workflow that writes Lean specifications and has autonomous agents produce machine-checked proofs of security properties for the compiled Arm machine code of libsignal, Signal's reference cryptographic implementation.
- **In plain words**: Software that protects private messages is hard to prove correct, and checking it all the way down to the machine instructions the computer actually runs is harder still. This paper reports that people and AI agents together wrote formal rules for Signal's cryptographic library, and AI agents then produced proofs, checked by a computer, that the compiled code meets key security properties. The proofs run to about 4 million lines of Lean, a proof-checking language.
- **Why it matters**: The text claims these are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation, which would matter for trust in secure messaging software. Whether the approach scales to other software is not shown by this text alone, so its wider significance remains an open question.
- **Background needed**: - Formal verification: using mathematical logic to prove a program meets a precise specification, rather than only testing it.
- Machine code: the low-level instructions a processor executes, produced by a compiler from human-written source code.
- Lean: a proof assistant, a software tool in which mathematical and logical statements are written and checked by computer.
- Specification: a precise statement of what the software is supposed to do, here written by humans with AI help.
- libsignal: the reference implementation of the Signal messaging protocol's cryptography.
- Arm semantics: a formal model of how Arm processor instructions behave, which the authors built as a reusable 15,000-line component.
- Security properties: guarantees such as secrecy or integrity; the text does not list which specific properties were proved. · level: research-level
- Matched keywords: Lean, proof assistant, mathematical reasoning

<details><summary>Original abstract</summary>

Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI agents collaborate on writing mathematical specifications in the Lean proof assistant, and autonomous agents write machine-checked proofs. We used AlphaProof Code to verify key security properties of the compiled machine code of libsignal, the reference implementation of the Signal messaging protocol. The proofs comprise about 4.0 million lines of Lean and rest on about 15,000 lines of human-vetted, Signal-specific specifications, alongside a reusable 15,000-line formalization of Arm machine-code semantics. These are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation, and show that contemporary AI agents can verify real-world software down to machine code.

</details>

### [FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](https://arxiv.org/abs/2612.25641)
*Wissam Kontar* · `cs.AI` · arXiv:2612.25641v1 · relevance 0.29

- **In one sentence**: FormalTraffic is a Lean 4 library that encodes the foundational definitions of traffic flow theory as machine-checkable formal statements, and the paper demonstrates AI-agent-assisted knowledge discovery on top of it.
- **In plain words**: This paper is about turning the basic ideas of traffic flow theory, the science of how cars move along roads, into a precise form that a computer can check step by step. The authors built a library in Lean 4, a software tool for writing and verifying mathematical proofs, where each concept is defined as the literature defines it, along with the conditions it must meet. They also show, through one example, how AI agents might use this library to help find new knowledge.
- **Why it matters**: Traffic theory builds on earlier results, so making its foundations machine-checkable could make later work easier to verify and extend. The text does not report concrete new traffic findings, so its practical payoff is still uncertain and rests on the example it describes.
- **Background needed**: - Traffic flow theory: mathematical models of how vehicles move, interact and jam on roads, often using quantities like flow, density and speed.
- Formal mathematics: writing statements and proofs in a strict language so that software can check every step.
- Proof assistant (Lean 4): a programming language and checker for formal proofs, with a library of definitions and theorems built up over time.
- AI agents in science: software systems that propose and test mathematical or theoretical claims with limited human guidance.
- Machine-checkable theory: the idea that a scientific model is stated precisely enough that a computer can confirm its internal logic. · level: research-level
- Matched keywords: Lean, proof assistant, mathematical reasoning

<details><summary>Original abstract</summary>

Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal mathematical reasoning, with proofs checked by machines. A theory-driven science can take part in this change, and expand with it, only if its scientific blocks are stated in a form that a machine can check. It is thus the intention of this work to transform the fundamentals of traffic flow theory into such a form. FormalTraffic is a library written in the Lean~4 proof assistant. Each concept is defined as the literature defines it, with the conditions it must satisfy. The paper introduces the framework at large, describes the library, and shows in an example how it can be leveraged for knowledge discovery assisted by AI agents.

</details>

## Robotics and embodied AI

### [Sampling-Based Motion Replanning for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.26754)
*Yuhong Jiang, Junzhi Zhang, Shijie Zhao et al.* · `cs.RO` · arXiv:2612.26754v1 · relevance 0.19

- **In one sentence**: A training-free sampling-based MPPI replanner refines end-to-end driving planners' predicted trajectories in continuous acceleration and steering space, scored by a frozen neural scorer, and is reported to improve twelve planners on NAVSIM-v1 navtest.
- **In plain words**: Self-driving systems often predict a planned path for the car in one quick step from camera and sensor data. This paper proposes a add-on step that takes that predicted path and nudges it, by trying many slightly different acceleration and steering choices and keeping the ones a scoring model rates highest. The authors report that this improved all twelve planners they tested on a large set of 12,146 driving scenes, without any retraining.
- **Why it matters**: It offers a lightweight, retraining-free post-processing step that could be bolted onto existing driving planners, and the reported gain (DrivoR score rising from 94.65 to 95.27) is modest but consistent across planners. Its practical value for real vehicles depends on real-time performance claims that the text only briefly mentions.
- **Background needed**: - End-to-end driving planner: a neural network that maps sensor input directly to a planned future path for the car.
- Trajectory: the sequence of positions and speeds the car is planned to follow.
- Model Predictive Path Integral (MPPI): a sampling method that tries many random control inputs, simulates them, and averages the good ones to improve a plan.
- Kinematic bicycle model: a simplified car model using a single front and rear wheel to predict how the vehicle moves.
- Warm start: using an existing good guess as the starting point for an optimizer.
- NAVSIM-v1 and PDMS: a standard benchmark of driving scenes and a composite score for how well a planned path performs.
- Frozen scorer: a trained evaluation network whose weights are not updated during this process. · level: research-level

<details><summary>Original abstract</summary>

End-to-end autonomous driving planners predict future ego trajectories directly from onboard sensor inputs, either by regressing a single trajectory or selecting from a finite set of candidates in a single forward pass. However, the resulting trajectories may still benefit from local refinement in continuous motion space before execution. This paper introduces a training-free, sampling-based motion replanning framework that treats the predicted trajectory as a warm start for iterative Model Predictive Path Integral (MPPI) optimization in continuous vehicle control space. The replanner draws temporally correlated, symmetric perturbations in longitudinal acceleration and front steering angle, propagates them in parallel through a kinematic bicycle model, and evaluates candidates in batches using a frozen neural scorer with cached scene features. The trajectories generated by successive MPPI updates are retained and jointly evaluated alongside the initial trajectory for final selection. Evaluated on all 12,146 NAVSIM-v1 navtest scenes, the proposed replanner consistently improves all twelve tested planners without retraining, raising DrivoR PDMS from 94.65 to 95.27. These results demonstrate its potential as a lightweight post-processing module for real-time autonomous driving.

</details>

### [EffectVLA: Grounding Action Representations through Effect Prediction](https://arxiv.org/abs/2612.25986)
*Menglin Zou, Zhirui Sun, Qin Wan et al.* · `cs.RO` · arXiv:2612.25986v1 · relevance 0.18

- **In one sentence**: EffectVLA adds an auxiliary training objective to vision-language-action robot policies, predicting how an action changes the latent visual state, and extends this to bimanual dexterous manipulation.
- **In plain words**: Robots that follow language instructions often learn to act without a clear link between what they do and what happens in the scene afterward. This paper proposes EffectVLA, which trains the robot's action component to also predict how the visual scene will change after a given action, using a compact internal representation rather than full future images. The authors report competitive results on the LIBERO, LIBERO-Plus, and DexJoCo benchmarks, with gains in several generalization and two-handed dexterous settings.
- **Why it matters**: Tying actions to their observable effects is a plausible way to make robot policies more robust to new situations, and the extra training signal adds no cost at run time. The text alone does not show how large the gains are or how they compare to other methods, so its practical weight is still uncertain.
- **Background needed**: - Vision-language-action (VLA) model: a neural network that takes camera images and a text instruction and outputs robot motor commands.
- Auxiliary objective: an extra training goal used alongside the main one to shape what the network learns; it is not used at test time here.
- Latent space: a compressed internal numerical representation of images, not raw pixels.
- Action expert: the part of the model that produces the motor commands.
- Bimanual / dexterous manipulation: controlling two hands or many-fingered hands to handle objects.
- Benchmarks: LIBERO and LIBERO-Plus (robot task suites, the latter with added perturbations to test generalization) and DexJoCo (a dexterous manipulation suite). · level: research-level

<details><summary>Original abstract</summary>

Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation. However, many existing approaches predict future observations from vision-language representations, leaving the relationship between actions and the resulting environmental changes largely implicit. We introduce EffectVLA, a framework that grounds action representations through action-conditioned effect prediction. Rather than directly predicting future observations, EffectVLA predicts action-induced changes in latent visual space from the internal representations of the action expert, explicitly connecting action generation with its observable consequences. This auxiliary objective requires no additional computation during inference. We further extend EffectVLA to high-dimensional dexterous manipulation through structured bimanual action representations and paired action refinement. Experiments on LIBERO, LIBERO-Plus, and DexJoCo demonstrate competitive performance, with improvements across multiple generalization and dexterous manipulation settings.

</details>

## Security and cryptography

### [Pre-Q-Day Watch: A Daily Web Tracker for the Post-Quantum Transition After Early AI-Driven Cryptographic Warnings](https://arxiv.org/abs/2612.25886)
*Mengxiao Wang, Nitesh Saxena* · `cs.CR` · arXiv:2612.25886v1 · relevance 0.12

- **In one sentence**: The paper presents Pre-Q-Day Watch, a daily web tracker that measures, for 15,103 websites, both classical key exchange and classical certificate-authority (CA) keys on the certificate chains browsers build, and reports a preliminary one-week analysis (7–14 December).
- **In plain words**: Quantum computers may one day break the encryption that protects websites, so the internet is slowly moving to new "post-quantum" methods. This paper describes a daily tracker that checks how many popular websites still rely on the old methods in two places: how they set up encrypted connections and how their identity certificates are signed. In the first week of data, about 32% of reachable sites still used the old key exchange, and 3,307 sites, including www.google.com, still had certificate chains that browsers are set to stop trusting from March 2027.
- **Why it matters**: It turns a vague migration deadline into a countable, daily-updated measure that site owners, certificate authorities and browser makers can follow. The text reports only one week of preliminary data, so any trend claim is tentative; the tracker's value depends on it being maintained over time.
- **Background needed**: - Public-key cryptography: classical schemes such as RSA and elliptic-curve methods, which secure key exchange and signatures on websites.
- Key exchange: the step where a browser and server agree on a secret key used to encrypt traffic.
- Certificate authority (CA) and certificate chain: a trusted organisation signs a site's identity certificate; browsers check a chain of signatures back to a trusted root.
- P-256: a specific elliptic-curve standard used for some CA keys.
- Post-quantum cryptography: new methods designed to resist attacks by quantum computers.
- Q-Day: the hypothetical day quantum computers can break classical encryption; "Pre-Q-Day" is the paper's term for the earlier warning period.
- Harvest-now, decrypt-later: recording encrypted traffic today to decrypt once quantum computers exist. · level: intermediate

<details><summary>Original abstract</summary>

Websites protect their visitors with two uses of classical public-key cryptography (e.g., RSA or discrete-logarithm-based schemes). For confidentiality, a key exchange feeds into the symmetric-key encryption that hides the traffic, and for authentication, certificate authority (CA) signatures establish the server's identity. An attacker can record this traffic today and, if equipped with a powerful quantum computer in the future, will decrypt it later, and an attacker who breaks one CA key that browsers trust can impersonate any website. After reports of AI-assisted advances in cryptanalysis, the U.S. National Security Agency (NSA) urged an immediate move to post-quantum cryptography. We call this day Pre-Q-Day, a precursor to Q-Day, when quantum computers break classical cryptography. Chrome, Edge and Safari then decided to distrust every chain with a CA key on the P-256 curve from 15 March 2027. However, public post-quantum trackers and measurement studies follow only the key exchange, and on-demand checkers test one site at a time, so no public source counts how many websites are on such chains. In this paper, we present Pre-Q-Day Watch, the first academic web tracker of both exposures. Unlike other trackers, it builds each chain as a browser does, examines every CA key on it, and tests the same 15,103 websites daily. This brief reports its design, implementation and validation against headless Chrome, and a preliminary analysis of its data from 7 December to 14 December. By then, 32.3% of reachable sites still used a classical key exchange, and 3,307 sites, including www.google.com, were still on such chains, a number that fell by only 4 in the first week. Site owners, CAs and browser vendors can now follow both exposures.

</details>

### [Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems](https://arxiv.org/abs/2612.26283)
*Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero et al.* · `cs.AI` · arXiv:2612.26283v1 · relevance 0.12

- **In one sentence**: This position paper argues that reinforcement learning can serve as the basis for adversarial evaluation and hardening of agentic AI systems, and claims a formal result that attacker-policy gradients can be recovered from system-level success signals, even when only binary attack-success feedback is available.
- **In plain words**: AI agents are built by chaining language models, safety filters, and outside tools, so the whole system cannot be easily tested with standard math-based attack methods. The paper proposes using reinforcement learning, where an attacker learns by trial and error from whether each attempt succeeded, to probe and then strengthen these systems. The authors say they formally show this works for generating adversarial prompts even when the only feedback is a yes-or-no success signal.
- **Why it matters**: Security claims for AI agents are only as trustworthy as the attacks used to test them, so better ways to find weaknesses matter for deployment decisions. The text does not show empirical results, so how well the approach works in practice remains open from this excerpt alone.
- **Background needed**: - Agentic AI system: a language model that takes actions, such as calling tools, combined with filters and other components.
- Adversarial evaluation (red teaming): deliberately trying to make a system fail, to measure its weaknesses.
- Gradient-based optimization: improving a model by following the slope of a mathematical error function; it needs differentiable parts, which chained tools and filters often lack.
- Reinforcement learning: learning a strategy from rewards received after sequences of actions.
- Binary feedback: a simple yes/no signal, such as whether an attack succeeded.
- White-box access: the attacker can see the system's internals, though the text does not say this is required for the RL method. · level: research-level

<details><summary>Original abstract</summary>

The security of agentic AI systems is inseparable from our ability to discover their vulnerabilities. In the absence of general robustness guarantees for agentic AI systems, security must be assessed empirically against adversaries of specified capability. The credibility of such assessments depends on the adversary's ability to both optimize attacks and adapt to deployed defenses. However, the composition of models, guardrails, and external tools into non-differentiable systems challenges conventional gradient-based adversarial optimization, even under white-box access. We posit that reinforcement learning (RL) provides the methodological foundation for addressing this problem. By formulating adversarial evaluation as sequential decision-making, RL recovers gradient-based optimization of attacker policies from observable system-level outcomes, without requiring gradients through the target system. We formally establish this property for adversarial prompt generation, even under binary attack-success feedback. This capability underpins both empirical security assessment and iterative adversarial hardening. We therefore advocate RL-driven adversarial evaluation and hardening as foundational practices for agentic AI security, emphasizing that security claims are only as credible as the adversaries against which they are tested.

</details>

## Algorithms and complexity

### [Kernelization lower bounds under $\mathrm{NP}\ne\mathrm{coNP}$](https://arxiv.org/abs/2612.25558)
*Fedor V. Fomin, Petr A. Golovach* · `cs.CC` · arXiv:2612.25558v1 · relevance 0.20

- **In one sentence**: The paper shows that deterministic OR- and AND-cross-compositions give kernelization lower bounds (no polynomial kernels or compressions) under the weaker assumption NP ≠ coNP, instead of the usual NP ⊄ coNP/poly, and also gives degree bounds and lossy-kernel extensions.
- **In plain words**: The paper is about proving that certain computational shortcuts cannot exist. A "kernel" is a way to shrink a hard problem instance down to a small core before solving it, and the question is whether that shrinking can be done in polynomial time with a size guaranteed to be small. The authors show that, for a particular proof technique using deterministic (non-random) reductions, the usual proofs of impossibility go through under the weaker and more widely believed assumption NP ≠ coNP.
- **Why it matters**: This strengthens a central tool in parameterized complexity, which tells us which problems can be preprocessed efficiently. The authors also claim their proofs are considerably simpler than earlier compression lower bounds, and the text suggests the same approach yields quantitative degree bounds and extends to lossy kernels; the text does not go further on wider impact.
- **Background needed**: - NP and coNP: classes of decision problems; NP ≠ coNP is a widely believed but unproven assumption, and it is considered weaker than the assumption NP ⊄ coNP/poly used in the classical framework.
- Parameterized complexity: problems come with a numeric parameter k in addition to input size n; the question is whether they can be solved or shrunk efficiently in terms of k.
- Kernelization: polynomial-time preprocessing that shrinks an instance to a size bounded by a function of the parameter; a polynomial kernel has size polynomial in k.
- Compression: a related shrinking notion where the output may be a different kind of object; lower bounds rule these out too.
- Cross-composition: a reduction that packs many instances of an NP-hard problem into one instance of the target parameterized problem, with a small parameter; OR and AND variants combine instances by disjunction or conjunction.
- Lossy kernels: shrinking that allows a controlled loss in solution quality. · level: research-level

<details><summary>Original abstract</summary>

The classical framework for proving kernelization lower bounds, developed by Bodlaender, Downey, Fellows, and Hermelin and based on the results of Fortnow and Santhanam and of Drucker, rules out polynomial kernels under the assumption that NP$\not\subseteq$ coNP/poly. We show that, for deterministic OR- and AND-cross-compositions, the same lower bounds hold under the weaker assumption NP$\ne$ coNP. More precisely, if an NP-hard language admits a deterministic OR- or AND-cross-composition into a parameterized problem $Q$, then the existence of a deterministic polynomial compression for $Q$ implies NP=coNP. We also obtain quantitative lower bounds on the degree of polynomial kernels and extend our approach to lossy kernels. Our proofs are considerably simpler than the previous proofs of compression lower bounds.

</details>

### [Computational Complexity of Counting I. Groups, Graphs and Orbits](https://arxiv.org/abs/2612.26025)
*Igor Pak, Sylvester W. Zhang* · `cs.CC` · arXiv:2612.26025v1 · relevance 0.18

- **In one sentence**: The paper studies the computational complexity of counting orbits of finite group actions, giving upper and lower bounds, with applications to conjugacy classes, double cosets, group homomorphisms, representations over finite fields, and Nielsen classes.
- **In plain words**: This paper asks how hard it is for a computer to count distinct objects when some symmetry makes many of them equivalent. Think of counting necklaces or arrangements where rotating or relabeling counts as "the same." The authors give both upper and lower bounds on how hard these counting problems are, and show how the results apply to several standard counting questions in algebra.
- **Why it matters**: Counting up to symmetry is a basic task across combinatorics and mathematics, and knowing its computational cost helps separate problems that are efficiently solvable from those that are likely not. The text is only an abstract, so I cannot judge how sharp or novel the bounds are; the paper is presented as the first part of a series.
- **Background needed**: - A group is a set of symmetries (like rotations of a square) that can be combined.
- A group action describes how a group moves or relabels objects.
- An orbit is the set of objects that one symmetry operation can turn into each other; counting orbits means counting objects up to symmetry.
- Computational complexity classifies how hard a counting problem is for algorithms, e.g., whether it can be done in polynomial time.
- Upper bounds show a problem can be solved within a certain cost; lower bounds show it cannot be solved much faster, under standard assumptions.
- Conjugacy classes, double cosets, and Nielsen classes are specific algebraic objects that are counted up to symmetry. · level: research-level

<details><summary>Original abstract</summary>

Motivated by questions about combinatorial interpretations, we study the complexity of counting objects in the presence of symmetry. Our main results concern counting orbits of finite group actions, for which we give both upper and lower complexity bounds. Further applications include conjugacy classes, double cosets, group homomorphisms, representations over finite fields, and Nielsen classes.

</details>

## Programming languages and formal methods

### [Graph-Based Representation and Similarity Matching of C Programs with ACSL Specifications](https://arxiv.org/abs/2612.26414)
*Arshad Beg* · `cs.SE` · arXiv:2612.26414v1 · relevance 0.13

- **In one sentence**: The paper presents a pipeline that turns C programs with ACSL specifications into typed, attributed graphs by combining abstract syntax tree parsing with SentenceTransformer-based semantic embeddings, as a groundwork step toward similarity matching for reusing verification artifacts.
- **In plain words**: Software teams that prove programs correct write extra notes (specifications) saying what the code should do, and reusing those proofs across similar programs is hard to do by hand. This paper describes a way to convert a C program and its notes into a labeled network diagram that records both how the code is built and what the notes mean. The authors report that these diagrams can be built consistently across different languages and note styles, but the text does not give detailed measurements of this.
- **Why it matters**: Reusing verification work could make formal proofs of software cheaper to maintain, so the graph representation is a plausible foundation for that goal. The text frames this as an early step; it does not show that the later matching or reuse steps work, so its practical impact is still unclear.
- **Background needed**: - C: a widely used programming language for low-level software.
- ACSL (ANSI/ISO C Specification Language): a notation for writing formal specifications (logical conditions such as preconditions and invariants) as comments in C code.
- Formal verification: using mathematical reasoning to prove that a program meets its specification.
- Abstract syntax tree (AST): a tree showing the grammatical structure of source code.
- Graph representation: encoding a program as nodes and edges, with labels (types) and extra information (attributes).
- Semantic embedding: converting text into numeric vectors that capture meaning; SentenceTransformer is a common tool for this.
- Approximate graph matching: finding graphs that are similar but not identical. · level: research-level

<details><summary>Original abstract</summary>

Reusing verification artifacts requires identifying structural and semantic similarities across programs and their specifications. In this paper, we focus on graph construction as a foundational step toward this goal. We present a pipeline that converts imperative programs and their annotations into typed, attributed graphs. Our experiments cover dataset including C with ACSL annotations. The pipeline integrates abstract syntax tree parsing with semantic embeddings derived from SentenceTransformer model. This enables the generation of graph representations that capture both structural relationships and semantic context. Our results show that consistent graph representations can be constructed across different languages and annotation styles. This work provides a practical basis for future steps in semantic enrichment and approximate graph matching for scalable verification artifact reuse.

</details>

### [Software Engineering 3.0: A Specification-Driven Agentic Engineering Paradigm](https://arxiv.org/abs/2612.25996)
*Shaomin Zhu, Chunrong Fang* · `cs.SE` · arXiv:2612.25996v1 · relevance 0.12

- **In one sentence**: Proposes "Software Engineering 3.0," a conceptual framework for AI-agent-driven software development built on specifications, controlled agent execution, and verifiable evidence, plus a planned empirical protocol to test it.
- **In plain words**: Software tools now use AI agents that write and change code with little human direction, but finishing a task does not show the agent understood the system or left trustworthy proof of its work. This paper proposes a new way of organizing that work: start from written specifications, let agents carry out delegated steps, keep humans in charge of decisions, and require checkable evidence for quality. It describes the framework and a research plan for testing it, but it does not report measured results.
- **Why it matters**: As AI agents take on more of software development, there is a practical question of how to judge whether their output is correct, maintainable, and accountable. The paper connects to ongoing work on agent-based coding, specification-driven development, and AI risk governance, though the text alone does not show how widely this framework would be adopted.
- **Background needed**: - Large language model (LLM): an AI system trained on text that can generate and edit code.
- Agent: an AI system that takes multi-step actions, such as running tools or editing files, rather than answering a single prompt.
- Specification: a precise written statement of what a system should do and what constraints it must respect.
- Repository-level task: a change that spans a whole software project, not a single function.
- Verification and evidence: tests, checks, and records that show whether an output meets its requirements.
- Embedded software: programs that control physical devices such as cars, appliances, or sensors.
- Proposal status: the paper is a conceptual framework; its effectiveness is stated to be an open empirical question. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) and tool-using agents are changing software development from human-directed code production toward delegated, multi-step engineering execution. Yet repository-level task success does not by itself establish that an agent has understood the intended system, respected engineering constraints, produced maintainable artifacts, or generated trustworthy evidence. This paper proposes Software Engineering 3.0 (SE 3.0), a specification-driven agentic engineering paradigm that integrates the quality of engineering inputs, the control of agent execution, and the assurance of engineering outputs. Its central principle is: specifications provide the engineering basis; agents perform delegated execution; humans retain decision authority and accountability; and verifiable evidence supports quality decisions. We introduce three complementary engineering disciplines: Spec Engineering, Harness Engineering, and Quality Engineering, supported by a shared Engineering Cognition System (ECS). We define a minimal engineering meta-model that connects intent, specifications, constraints, tasks, agents, execution episodes, artifacts, verification obligations, evidence, risks, and decisions. We distinguish this architecture from prior work on repository-level agents, multi-agent software development, specification-driven development, agent harnesses, software supply-chain provenance, and AI risk governance. We further specify an end-to-end lifecycle, quality-gate semantics, human-led organizational arrangements, and testable research propositions. Finally, we present a pre-registerable empirical research protocol using embedded-software repositories, with controlled comparisons, factorial ablations, fault injection, and artifact-level evaluation. SE 3.0 is proposed as an integrative conceptual framework; its effectiveness remains an empirical question rather than an established result.

</details>

## Systems and networking

### [Aperture Versus Site Diversity in Optical Ground Segments for LEO Satellite Downlinks](https://arxiv.org/abs/2612.26836)
*David Fern\'andez Iglesias, Fernando Aguado-Agelet, Alejandro Camanzo Mari\~no et al.* · `cs.NI` · arXiv:2612.26836v1 · relevance 0.07

- **In one sentence**: A per-sample link-budget and weather-model study comparing one 1 m optical ground station against networks of up to ten 0.28 m portable stations on a 25 km grid in Iberia, for four LEO satellite downlinks at 125 Mbit/s and 1550 nm.
- **In plain words**: Satellites in low orbit send data to the ground with laser light, but clouds often block that light. This paper asks how many small, portable receivers spread across several sites would be needed to match the yearly data a single large receiver at a good observatory can deliver. The authors simulate six sites in Spain and Portugal, with hourly cloud data and exact satellite passes, and find that the answer depends mainly on how much signal margin the small receiver has at low angles near the horizon, where the satellite is far away.
- **Why it matters**: Optical downlinks could carry much more data than radio, but cloud cover makes reliable ground coverage hard, so the trade-off between big stations and many small ones matters for planning satellite networks. The text reports that the small-aperture losses come from long distances at low elevation rather than clouds, and that removing a 3 dB transmitter pointing bias would change the count substantially; the results are specific to these sites, terminals and satellites.
- **Background needed**: - LEO (low Earth orbit): satellites roughly a few hundred to about two thousand km up, passing overhead in minutes.
- Optical ground station (OGS): a telescope-based laser receiver on the ground; aperture is the telescope diameter (1 m here versus 0.28 m for the portable unit).
- Link budget: an accounting of transmitted power, losses and received signal; the "margin" is how much spare signal remains above what is needed.
- Slant range and elevation: the distance to the satellite along the line of sight; low elevation means a longer path through more atmosphere.
- Site diversity: using several geographically separated stations so that when one is cloudy another may be clear.
- 3 dB: roughly a factor of two in received power.
- Robustness studies: repeated analyses with different weather models, cloud or haze assumptions and years to test whether conclusions hold. · level: research-level

<details><summary>Original abstract</summary>

Clouds block optical downlinks from low Earth orbit (LEO), so a ground segment relies on a large optical ground station (OGS) at a good site or on site diversity among many small stations. We ask how many 0.28 m portable OGS (POGS) match the annual volume of a 1 m OGS at an observatory; the answer is governed by the link margin of the small aperture at long slant range. We compare six Iberian observatories with networks of up to ten POGS selected among 1068 cells of a 25 km grid, for four LEO satellites at 125 Mbit/s and 1550 nm, with per-sample link budgets, hourly weather model clouds and exact scheduling. The 1 m aperture closes the link at every elevation, losing mainly to clouds; the 0.28 m aperture loses the low-elevation part of passes, more so at higher orbits, and diversity compensates for clouds but hardly for range. With this terminal, two to five POGS match each observatory for the International Space Station (ISS) and SkySat-C1, ten no longer suffice for Flying Laptop, and for Sentinel-1A not even a POGS in every cell suffices. With 3 dB more margin on every station, which removing the transmitter pointing bias would provide, one to four POGS suffice for all four orbits. The results for the ISS, SkySat-C1 and Sentinel-1A hold across twelve robustness studies (weather model, clouds, haze, year), and that for Flying Laptop in all but one.

</details>

### [WOS+: Wait-for-Optimal-Set for Wireless Federated Learning](https://arxiv.org/abs/2612.25876)
*Fangtong Zhou, Yi Shi, Yubo Wu et al.* · `cs.DC` · arXiv:2612.25876v1 · relevance 0.07

- **In one sentence**: WOS+ is a federated learning client-selection scheme for wireless networks that sets a per-round cut-off time to pick an optimal subset of clients, jointly allocating resource blocks, modulation and coding, and transmit power so clients can upload immediately after local training.
- **In plain words**: Federated learning trains a shared AI model using data kept on many devices, with only model updates sent to a central server. This paper looks at how the server should decide which devices to wait for in each training round, since slow devices hold everyone up and fast ones may send stale updates. The authors propose WOS+, which picks a cut-off time per round and assigns wireless channels, transmission settings, and power so devices can send their updates as soon as they finish.
- **Why it matters**: Wireless devices such as drones and phones have uneven speeds and changing signal quality, which makes federated training slow and unreliable. The paper reports simulation results in a drone-based setting showing faster convergence and better accuracy than existing methods, but the text gives only a summary of these simulations, so how general the gains are is not yet clear.
- **Background needed**: - Federated learning (FL): many devices train one model together; raw data never leaves each device, only model updates are shared.
- Client selection: the server decides which devices' updates to use in each round.
- Straggler: a slow participant that delays the whole round.
- Stale update: an update computed from an older version of the model, which can hurt training.
- Wait-for-all / wait-for-one / wait-for-K: strategies that wait for every device, the first device, or a chosen number K of devices.
- Wireless uplink: the radio link over which devices send updates; resource blocks (time-frequency slots), modulation and coding (how many bits per signal and how robustly), and transmit power are the knobs that govern it.
- UAV: unmanned aerial vehicle (drone), used here as the test platform. · level: research-level

<details><summary>Original abstract</summary>

The growing need for privacy-preserving machine learning has catalyzed research into federated learning (FL). Established FL client-selection schemes exhibit distinct limitations: "Wait-for-all" suffers from straggler effects due to heterogeneous client computation times, while "Wait-for-one" converges slowly because clients contribute highly diverse and outdated model versions. "Wait-for-$K$" combines the two schemes by allowing the central server to select $K$ clients in each round, while the remaining clients continue local training. However, this approach may not work well in practice since determining an appropriate value of $K$, whether fixed or dynamically adjusted, is fundamentally difficult due to the tight coupling between the effective round duration, wireless channel conditions, and scheduling policy. Therefore, instead of fixating on finding a value of $K$, this paper proposes a novel client selection and aggregation strategy called Wait-for-Optimal-Set (WOS+) that dynamically determines the cut-off time that selects an optimal subset of clients to participate in each round. WOS+ further integrates a joint resource-block (RB) allocation, modulation-and-coding-scheme (MCS) selection, and power-allocation algorithm to enable immediate uplink transmission upon completing local training at a client. Through extensive simulations in a UAV-based FL scenario, WOS+ demonstrates superior convergence speed and model accuracy compared to existing methods, especially under time-varying channels and heterogeneous device capabilities.

</details>

## Human-computer interaction

### [TimeFolder: An Adaptive Compression Framework for Time-Oriented Data Visualization](https://arxiv.org/abs/2612.25249)
*Ut Gong, Tan Tang, Weichen Sun et al.* · `cs.HC` · arXiv:2612.25249v1 · relevance 0.11

- **In one sentence**: TimeFolder is an MDL-based, visualization-aware compression framework for ultra-long time-series data that defines four task-specific visual information functions and is compared against PAA and RNNA on airport scheduling and temperature trend case studies.
- **In plain words**: Very long time-based data, such as a year of flight schedules or decades of temperature readings, becomes a cluttered blur when drawn on a screen. This paper proposes TimeFolder, a way to shrink such data before plotting so that the patterns a viewer cares about stay visible. The authors report that it kept essential patterns better than standard shrinking methods in two real examples, though the text gives few specifics on the measurements.
- **Why it matters**: Plotting very long time records is a common problem in operations, climate, and monitoring work, so a compression step that is designed around what the viewer needs to see could be useful. The abstract does not give enough detail to judge how large the improvement is or how well it generalizes beyond the two cases.
- **Background needed**: - Time-oriented data: measurements recorded over time, such as flight times or daily temperatures.
- Overplotting: when so many points are drawn on top of each other that the chart becomes unreadable.
- Data compression: reducing data to a smaller summary; here the goal is to keep what looks important on screen.
- Minimum Description Length (MDL): a principle from information theory that prefers the shortest description of data that still captures its structure.
- PAA (Piecewise Aggregate Approximation) and RNNA: standard reduction methods the paper uses as baselines; the text does not describe them.
- Visual information functions: scoring rules the authors define to reflect different viewing goals. · level: research-level

<details><summary>Original abstract</summary>

Visualizing ultra-long time-oriented data presents challenges such as overplotting and obscured patterns, while traditional compression techniques often fail to preserve critical visual details. To address these challenges, we introduce TimeFolder, a general-purpose data compression framework grounded in the Minimum Description Length (MDL) principle. TimeFolder treats compression as a visual communication task, minimizing visual information loss while adapting to different visualization contexts. To demonstrate its general applicability, we define four Visual Information (VI) functions, each tailored to a specific visualization goal, showing how TimeFolder customizes compression based on analytical needs. We evaluate the framework through two real-world case studies, airport scheduling and temperature trend analysis, comparing its performance against standard techniques such as PAA and RNNA. Quantitative and qualitative results demonstrate that TimeFolder consistently preserves essential visual patterns while improving interpretability and maintaining compression efficiency. This work advances visualization-aware compression as an approach to making complex temporal data more accessible and meaningful across diverse domains.

</details>

### [Let's Get Them All: Towards More Inclusive Marketing of Software Engineering Education](https://arxiv.org/abs/2612.25165)
*Sonja Hyrynsalmi, Aino Heimonen, Ella Peltonen* · `cs.CY` · arXiv:2612.25165v1 · relevance 0.09

- **In one sentence**: A study of how Finnish software engineering degree programmes use inclusive marketing, alongside official university recruitment, to attract more diverse students, with a focus on equality, accessibility and flexible study pathways.
- **In plain words**: The paper looks at how university programmes that teach software engineering (the skill of building computer programs and systems) try to recruit a wider range of students, especially women and other groups that are underrepresented in the tech industry. The authors interviewed or gathered views from people involved in these Finnish programmes about the marketing they do beyond official university advertising. Participants said that promoting equality, accessibility and flexible routes into study that suit different backgrounds was important for making the field more appealing.
- **Why it matters**: Who gets recruited into computing degrees shapes who later works in the software industry, so how programmes advertise themselves is a practical question for education and workforce diversity. The text does not report measured enrolment outcomes, so its effect on actual diversity is unknown from this summary alone.
- **Background needed**: - Software engineering: designing and building software systems, taught in university degree programmes.
- Underrepresented groups: people such as women who are much less present in a field than in the general population.
- Student recruitment marketing: the outreach universities do (open days, social media, school visits, personal contact) to attract applicants.
- Inclusive marketing: promotion designed to show a realistic and varied picture of a field so that more kinds of people see it as open to them.
- Flexible study pathways: entry routes or study schedules that accommodate students with different prior experience or circumstances.
- Context: the study is set in Finland, so findings reflect that national education system. · level: introductory

<details><summary>Original abstract</summary>

To increase the representation of women and other underrepresented groups in the software industry, attention should be paid to how these groups are recruited into relevant higher education programmes. Modern student recruitment marketing aims to create a multifaceted yet realistic picture of the field and to reach more diverse target groups. We seek to understand how SE study programmes in Finland utilise different inclusive marketing strategies alongside the official university branding and student recruitment. With regard to diversity, the results particularly emphasised equality, accessibility, and flexible study pathways that take into account students' different backgrounds. Participants viewed the development and promotion of diversity marketing as important for increasing the field's appeal and accessibility. The results show how marketing run by software engineering programme staff and faculty members complements official student recruitment through multiple channels, including social media and more personal marketing activities.

</details>

## Information theory

### [When does an integrated system have a feedforward twin? Noise, size and the location of integration in integrated information theory](https://arxiv.org/abs/2612.26452)
*Jos\'e R. Portillo, Fernando Soler-Toscano* · `q-bio.NC` · arXiv:2612.26452v1 · relevance 0.14

- **In one sentence**: The paper asks when a noisy integrated system in integrated information theory can be exactly matched step by step by a feedforward twin of binary units, and how large that twin must be, including a cycle-length-dependent size cost.
- **In plain words**: Integrated information theory is a framework that tries to say when a physical system is conscious. Critics argue that a simpler, one-directional "twin" system could behave identically yet lack the feature the theory credits, so the theory would have to judge them differently. This paper studies when such twins exist for noisy systems, which the current version of the theory requires, and how many components a twin needs.
- **Why it matters**: It bears on a live dispute about whether consciousness depends only on what a system computes, and the authors claim their results are machine-checked. The text does not establish how the results bear on the wider debate beyond the authors' own framing, so that connection should be read as their argument rather than settled.
- **Background needed**: - Integrated information theory: a theory that links consciousness to how much a system's parts are interdependent.
- Feedforward vs recurrent systems: feedforward systems pass signals one way only; recurrent ones feed outputs back into themselves.
- Twin: a feedforward system that reproduces a recurrent system's transitions exactly, step by step.
- Noise: the system may randomly change state with some probability, here written epsilon.
- Binary units and XOR gates: components that hold 0 or 1, and the exclusive-or logic gate used in the constructions.
- Cycles and powers of 2: the noiseless dynamics repeats after some number of steps; the result depends on whether that length is a power of 2.
- Machine-checked: the proofs were verified by computer software, not only by hand. · level: research-level

<details><summary>Original abstract</summary>

Integrated information theory holds that what a system computes does not settle whether it is conscious: a recurrent, integrated system and a feedforward system with the same behaviour can differ in consciousness. The unfolding argument turns this into an objection. Both rely on functionally equivalent feedforward "twins". In the current version of the theory only noisy systems can be integrated, so the published twins, all deterministic, no longer separate integrated from non-integrated systems. We ask when a noisy integrated system has a twin of binary units, each possibly keeping its state, that follows it exactly, step by step, and how large it must be. Renaming the states is not enough: a reversible recurrent system whose units are all noisy has no twin of its own size. Adding units can be enough: a noisy network of exclusive-or gates whose noiseless dynamics repeats after a power-of-2 number of steps has a twin without any complex, with one extra unit per noisy unit, at every noise level. There can be a price: if the noiseless dynamics has a cycle whose length is not a power of 2, every twin has at least $\log_2(1/\varepsilon)+1$ units, where $\varepsilon$ is the probability of leaving it. This price is large only for nearly deterministic systems. Read through a fixed map, a twin makes the same transitions and differs in how states are divided among units; whether that division belongs to the computation decides whether the theory asks for more than computation. The numbered results are machine-checked.

</details>

### [On the Optimal Reconstruction Alphabet in the Rate-Distortion Problem for a Cauchy Fidelity](https://arxiv.org/abs/2612.26955)
*Karim Ezzeddine, Jihad Fahs, Ibrahim Abou-Faycal* · `cs.IT` · arXiv:2612.26955v1 · relevance 0.13

- **In one sentence**: The paper characterizes the optimal reconstruction distribution in the rate-distortion problem under a logarithmic "Cauchy" fidelity measure, showing when it is continuous, when it must be discrete with finitely many mass points, and when the Shannon Lower Bound is attained with equality.
- **In plain words**: The paper studies the best possible way to compress information when quality is judged by a specific logarithmic error measure, called the Cauchy fidelity. Exact answers to such compression limits are usually out of reach, so a simpler estimate called the Shannon Lower Bound is used as a benchmark. The authors show that the best "reconstruction" (the set of values the compressed version is allowed to take) is smooth only when the source has a particular Cauchy-shaped component, in which case that benchmark is exactly reached; otherwise it must be a discrete set of points, and that set is finite when the source has finite moments.
- **Why it matters**: It gives a precise structural answer to an optimization problem that is usually intractable, and it says when a standard lower bound is tight. The text does not indicate applications beyond this theoretical setting, so broader connections are unclear.
- **Background needed**: - Rate-distortion theory: the minimum number of bits needed to describe a source while keeping average error below a set level.
- Distortion/fidelity measure: a rule for how much error a reconstruction causes; here a logarithmic, Cauchy-type rule.
- Shannon Lower Bound (SLB): a standard lower estimate of the rate-distortion function, used when the exact value is hard to compute.
- Reconstruction distribution: the probability pattern over the values the compressed output can take.
- Mass points: isolated values carrying positive probability, as opposed to a continuous spread.
- Cauchy distribution: a bell-like probability distribution with heavy tails; "minimal scale" refers to its width parameter.
- Finite moments: the source's average powers (mean, variance, etc.) are finite. · level: research-level

<details><summary>Original abstract</summary>

Determining the exact rate-distortion function is intractable for most source distributions, making the Shannon Lower Bound (SLB) fundamental in establishing performance limits. Under a logarithmic-type of fidelity measure named the ``Cauchy" fidelity, we prove that the optimal reconstruction distribution is continuous only if the source contains a Cauchy component of minimal scale, in which case the SLB is met with equality. For sources without such a component, the reconstruction alphabet is necessarily discrete. Moreover, its number of mass points is finite for sources with finite moments.

</details>

## High-energy theory and gravity

### [Unbounded superradiance in string-inspired black holes](https://arxiv.org/abs/2612.25486)
*Oskar Borgvall Gonz\'alez, Filipe Moura* · `hep-th` · arXiv:2612.25486v1 · relevance 0.19

- **In one sentence**: Study of superradiant scattering of a charged, massive scalar field off static spherically symmetric black holes in Einstein-Gauss-Bonnet gravity with Born-Infeld electrodynamics, in four and higher dimensions, using the test-field approximation.
- **In plain words**: This paper looks at how black holes in a modified theory of gravity, with a particular nonlinear type of electric field added, interact with waves that pass near them. The authors compute how much of an incoming wave is absorbed at very low frequencies, and they report that this behaviour depends on the number of spacetime dimensions. In four dimensions, the nonlinear electric field opens a range of near-extremal charges where waves can be amplified without limit, a range that does not exist for ordinary charged black holes.
- **Why it matters**: Superradiance, where a wave leaves a black hole with more energy than it entered with, is a basic question about black hole physics, and the paper shows that the modified gravity and field choices change where it happens. The text does not say what physical consequence this has or whether it would be observable, so the wider significance is uncertain.
- **Background needed**: - Black hole: a region where gravity is strong enough that nothing, not even light, escapes.
- Superradiance: a wave scattering off a rotating or charged black hole can come out stronger than it went in, gaining energy from the black hole.
- Test-field approximation: the wave is treated as a small probe that does not change the black hole's geometry.
- Klein-Gordon field: a standard equation describing a spinless particle-like field; "massive" and "charged" refer to its mass and electric charge.
- Absorption cross section: a measure of how much of an incoming wave a black hole soaks up, as an effective target area.
- Gauss-Bonnet gravity: a extension of Einstein's gravity with extra terms that matter mainly in higher dimensions or strong curvature.
- Born-Infeld electrodynamics: a nonlinear theory of electric fields that caps field strength, originally proposed to make electron self-energy finite and inspired by string theory.
- Extremal charge: the largest charge a black hole can carry before it would have no horizon. · level: research-level

<details><summary>Original abstract</summary>

We investigate superradiant scattering around static, spherically symmetric black holes in Einstein-Gauss-Bonnet gravity coupled to Born-Infeld electrodynamics in four and higher dimensions. We use black hole perturbation theory in the test-field approximation for a charged, massive Klein-Gordon field. The low-momentum behaviour of the absorption cross section is shown to depend qualitatively on spacetime dimension. In four dimensions, Born-Infeld electrodynamics modifies the horizon potential and extremal charge, opening a near-extremal region of unbounded superradiance that is absent for Reissner-Nordstr\"om black holes. In five dimensions, the inverse-square asymptotic potential produces parameter-dependent power laws, while Gauss-Bonnet and Born-Infeld corrections enlarge the region compatible with unbounded superradiance. In six and higher dimensions, the $\ell=0$ contribution generically dominates and diverges as the inverse momentum.

</details>

### [New hardware-accelerated and accurate waveform approximants for fast gravitational wave parameter estimation](https://arxiv.org/abs/2612.26995)
*Robin Chan, Harsh Narola, Thomas C. K. Ng et al.* · `gr-qc` · arXiv:2612.26995v1 · relevance 0.19

- **In one sentence**: The paper ports several gravitational waveform models in the ripple library to JAX so they run on GPUs and support automatic differentiation, and benchmarks their accuracy against the LAL reference implementations and their speed in parameter estimation.
- **In plain words**: Gravitational wave detectors such as LIGO pick up ripples in spacetime from merging black holes and neutron stars, and scientists compare each signal against large libraries of predicted waveforms, which is slow. This paper rewrites several of these prediction models so they run on graphics processors (GPUs), which handle many calculations in parallel. The authors report that the rewritten versions match the original code closely, and that analysing the GW170817 neutron star merger took about 1.5 hours.
- **Why it matters**: Analysis cost is expected to keep growing as detectors improve and more events are recorded, so faster analysis matters for the field. The text reports speedups of roughly 100 to 1000 times for generating waveforms and about 5 times over a standard CPU sampler for one event; these are the authors' own benchmarks, and how well they carry over to other setups is not shown here.
- **Background needed**: - Gravitational waves: tiny distortions of spacetime emitted by accelerating massive objects, detected by observatories such as LIGO.
- Waveform model: a formula or code that predicts the expected signal for given source properties (masses, spins, etc.).
- Parameter estimation: inferring source properties by comparing data with many model waveforms, typically with sampling algorithms.
- GPU: a processor built for running many simple calculations in parallel; often much faster than a CPU for this kind of work.
- JAX: a Python library for fast numerical code on GPUs that can also compute derivatives automatically (autodifferentiation).
- LAL: the established reference software library for gravitational wave analysis.
- Machine precision: the smallest rounding-level differences that computers can represent; "consistent to machine precision" means agreement at that level.
- Neutron star tides (matter effects): distortions of neutron stars during a merger that subtly change the signal. · level: research-level

<details><summary>Original abstract</summary>

With the ever-increasing number of detections made by gravitational wave observatories, the improvement of detector sensitivity and the refinement of theoretical models, the computational cost of gravitational wave data analysis grows rapidly. To address this issue, we present the GPU-compatible JAX implementation of several state-of-the-art gravitational waveform models in the ripple library. This includes the first GPU-compatible and autodifferentiable implementation of IMRPhenomXPHM as well as the most recent phenomenological extension for matter effects, Phenom_NRTidalv3. We show that the waveform implementations in ripple are consistent with their original LAL versions to machine precision in most cases, with the outliers being explained by algorithmic instabilities or the use of autodifferentiation. We obtain an $\mathcal{O}(10^2) - \mathcal{O}(10^3)$ acceleration over single-core CPU-based models when generating $10^6$ waveforms and can analyse GW170817 in $\sim 1.5$ hours with IMRPhenomXP_NRTidalv3 in conjunction with the Jim package, roughly $5\times$ faster than bilby-dynesty on 32 CPU cores. The accurate GPU-compatible implementation of the latest phenomenological waveforms provides a reliable baseline for future gravitational wave data analysis where scalability will be paramount.

</details>

## Statistical physics

### [Learning spatiotemporal features of absorbing-state phase transitions with a CNN--Transformer network](https://arxiv.org/abs/2612.25896)
*Feng Gao, Jianmin Shen, Wei Li* · `cond-mat.stat-mech` · arXiv:2612.25896v1 · relevance 0.16

- **In one sentence**: A hybrid 1D CNN–Transformer network learns spatial patterns in each snapshot and temporal correlations across snapshots to locate critical densities of absorbing-state transitions in the Manna, CTTP, and conserved lattice gas models.
- **In plain words**: The paper looks at systems of simple particles on a line that, past a tipping point, fall into a frozen, inactive state where all motion stops. The authors trained a neural network on sequences of raw snapshots of these systems over time to estimate where that tipping point lies. They report estimated critical densities of 0.949564 (Manna) and 0.930219 (CTTP), and for the conserved lattice gas the estimates stay near its known exact value of 0.5.
- **Why it matters**: Locating tipping points from raw snapshots, without relying on hand-picked order parameters, is a general problem in nonequilibrium physics, so the approach may be of interest to people working on machine-learning methods for phase transitions. The text does not show how well the method generalizes beyond these three one-dimensional models.
- **Background needed**: - Phase transition: a sudden change in a system's overall behavior at a threshold, like water freezing, here between an active and an inactive state.
- Absorbing state: a configuration from which the system can never escape, such as no particles moving.
- Critical density: the particle density at which the transition happens.
- Finite-size scaling: a method that infers behavior of infinitely large systems from simulations of finite ones.
- Convolutional neural network (CNN): a network that detects local spatial patterns in data, here within each snapshot.
- Transformer: a network using self-attention to weigh relationships across a sequence, here across time steps.
- Attention weights: numbers showing which time stages the network focuses on when making its prediction. · level: research-level

<details><summary>Original abstract</summary>

Identifying critical points of nonequilibrium phase transitions from the spatiotemporal evolution of microscopic configurations is an important problem in statistical physics. In this work, we propose a hybrid neural network combining a one-dimensional convolutional neural network (CNN) with a Transformer to investigate absorbing-state phase transitions in the one-dimensional fixed-energy Manna model, the conserved threshold transfer process (CTTP), and the conserved lattice gas (CLG). The network takes sequences of raw configurations sampled at discrete time steps as input. A multiscale CNN extracts spatial features from individual configurations, while the Transformer captures temporal correlations among different stages of the dynamical evolution through a self-attention mechanism. By combining neural network predictions with finite-size scaling analysis, we obtain critical densities of $\zeta_c=0.949564$ and $\zeta_c=0.930219$ for the Manna and CTTP models, respectively. For the CLG model, the estimated pseudocritical densities remain close to the exact critical density of $\zeta_c=0.5$. Furthermore, an analysis of the attention weights for the Manna model reveals that the network assigns greater attention to later stages of the evolution in the subcritical and near-critical regimes than in the supercritical regime. These results demonstrate the potential of jointly learning spatial structures and temporal correlations for identifying critical points of absorbing-state phase transitions.

</details>

### [Bose-Einstein-like condensation of fuel-limited swimmers in random landscapes](https://arxiv.org/abs/2612.26635)
*Jonas Berx, Mathias S. Heltberg* · `cond-mat.stat-mech` · arXiv:2612.26635v1 · relevance 0.12

- **In one sentence**: A theoretical and simulation study showing that catalytic swimmers sharing a limited fuel supply form a Bose-Einstein-like condensate at the bottom of a potential, with closed-form phase boundaries for flat and disordered landscapes.
- **In plain words**: The paper studies tiny self-propelled particles that all draw on one shared pool of fuel. When the fuel near a group runs out, extra particles stop moving and pile up in the lowest spot of their surroundings, a bit like particles crowding into the same quantum state. The authors derive where this pile-up begins for a flat surface and for a bumpy, randomly shaped one, and check the predictions with computer simulations.</plain>
<parameter name="why">The work offers an explicit mechanism, fuel conservation, for the "diffusivity edge" that earlier active-matter models assumed, which may help explain condensation in other driven systems. Its real-world reach beyond the simulated model is not established by the text.</plain>
<parameter name="background">- Active matter: systems of self-propelled units (such as catalytic micro-swimmers) that consume energy to move.
- Diffusivity: how quickly particles spread out; here it drops to zero above a critical density.
- Bose-Einstein condensation: a quantum effect where many particles settle into the same lowest-energy state; this paper describes a classical analogy.
- External potential: an energy landscape (like hills and valleys) that pushes particles toward low points.
- Quenched disorder: a fixed random landscape that does not change over time.
- Effective temperature: a measure of how strongly random motion shakes the particles.
- Phase boundary: the set of conditions (fuel level, temperature) where the behavior changes sharply.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Active matter with a collective diffusivity that vanishes above a critical density can undergo a condensation transition in an external potential, formally akin to Bose-Einstein condensation. However, the physical origin of such diffusivity edges and their consequences in disordered landscapes remain poorly understood. Here, we show that a diffusivity edge emerges naturally from fuel conservation in catalytic swimmers powered by a shared fuel source: the active flux saturates when the local fuel supply is exhausted, forcing excess swimmers to stall and accumulate in a condensate at the global potential minimum. For a flat landscape, we derive the condensation phase boundary in the plane of fuel concentration and effective temperature in closed form. In a landscape with quenched disorder, we obtain the gas capacity exactly, revealing a random condensation threshold with a distinct fuel-scaling law. We further show that condensates exchange swimmers at a fuel-limited rate independent of their masses. Explicit particle simulations incorporating a dynamical fuel field confirm all predictions without fit parameters.

</details>

## Condensed matter

### [Gutzwiller Projected Fermionic Neural Quantum States for Quantum Spin Liquid candidates](https://arxiv.org/abs/2612.26948)
*Fabian D\"oschl, Francesco Conoscenti, Hannah Lange et al.* · `cond-mat.str-el` · arXiv:2612.26948v1 · relevance 0.22

- **In one sentence**: The paper introduces Gutzwiller-projected hidden fermion determinant states (G-HFDS), a neural-network-style variational wavefunction for spin-1/2 systems, and benchmarks it on J1-J2 square-lattice Heisenberg models and the chiral spin liquid of the triangular J1-Jchi model.
- **In plain words**: The paper is about computer representations of exotic magnets called quantum spin liquids, where the spins stay disordered even at very low temperature. The authors build a new kind of trial wavefunction, a mathematical description of the quantum state, and test it against known benchmarks. They report it reaches similar energies to a vision transformer with about half the parameters, and on a triangular-lattice model it is used to look for signatures of a chiral spin liquid.
- **Why it matters**: Spin liquids are hard to simulate because a low energy alone does not prove the state is right, so better representations matter for identifying them. The text reports that the method captures the sign structure and entanglement more accurately and that it finds a quantized spin Hall response and semionic statistics consistent with a Kalmeyer-Laughlin state; whether these results hold up beyond the systems studied is not established by the text.
- **Background needed**: - Quantum spin liquid: a magnet whose spins remain quantum-mechanically entangled and do not freeze into an ordered pattern.
- Variational wavefunction: a parameterized guess for the ground state; the parameters are tuned to lower the energy.
- Neural quantum state: a wavefunction whose parameters are set by a neural network.
- Gutzwiller projection: a constraint that removes unphysical configurations of fermion-like building blocks so the state describes real spins.
- Entanglement entropy and spectrum: measures of how strongly parts of the system are quantum-correlated.
- Topological order, anyons, semionic statistics: long-range quantum organization in which excitations behave in exotic ways when exchanged.
- Quantum geometric tensor: a quantity describing how the state changes under parameter changes; sensitive to sampling noise.
- Kalmeyer-Laughlin state: a proposed chiral spin liquid with semion excitations. · level: research-level

<details><summary>Original abstract</summary>

Quantum spin liquids lack conventional magnetic order, and are instead characterized by long range entanglement, emergent gauge structure and, in gapped phases, topological order. Capturing these non local properties with numerical methods remains difficult, since a low variational energy alone does not guarantee a correct representation. Here, we introduce Gutzwiller projected hidden fermion determinant states (G-HFDS) for spin $1/2$ systems. On exactly diagonalizable $J_1$-$J_2$ square lattice Heisenberg models, the G-HFDS matches the variational energies of a vision transformer with about half the number of parameters, while learning the non-trivial sign structure more accurately and reaching a lower infidelity. It shows entanglement consistent with a volume-law scaling already at random initialization and reproduces the entanglement spectrum of the ground state with almost uniform accuracy. Finally, its quantum geometric tensor is less affected by sampling noise, which allows for weaker regularization during optimization. We apply the G-HFDS to the chiral spin liquid phase of the triangular lattice $J_1$-$J_\chi$ model. On a $9\times6$ torus, we obtain both quasi degenerate ground states and follow them under flux insertion, finding a quantized spin quantum Hall response $\sigma^s_{xy}$. Using Bennett's acceptance ratio estimator, we evaluate the entanglement of arbitrary superpositions within the ground state manifold from a single set of samples. The resulting minimally entangled states show semionic statistics, consistent with a Kalmeyer-Laughlin state. Our work paves the way for accurate large scale simulations of quantum spin liquid states and their characterization.

</details>

### [Global classification and local spatial resolution of mixed-dimensional topological phases](https://arxiv.org/abs/2612.27079)
*Harry MullineauxSanders, Bernd Braunecker* · `cond-mat.mes-hall` · arXiv:2612.27079v1 · relevance 0.22

- **In one sentence**: The paper gives a Green's-function-based topological Hamiltonian that classifies the global topology of several coupled one-dimensional magnetic interfaces in a trivial two-dimensional superconductor, and uses spatially resolved versions to show how topological states spread between interfaces and where zeros of the Green's function set that spread.
- **In plain words**: The paper studies topological states, a kind of protected electronic behaviour, that live on thin lines (interfaces) embedded in a larger material. When several such lines sit close together, their states can mix, so the whole system cannot be judged one line at a time. The authors describe a way to classify the combined system and to map where the topological states are located between the lines, and they test it on up to three magnetic lines in a two-dimensional superconductor.
- **Why it matters**: It offers a systematic way to account for interactions between low-dimensional topological features, which matters if such features are to be used in devices. The text does not show practical applications, so the broader significance is unclear from this text alone.
- **Background needed**: - Topological phase: a material state whose properties are robust to small changes, classified by a whole-number invariant.
- Interface / mixed dimensionality: a one-dimensional line embedded in a two-dimensional sheet; its bound states are localized to the line.
- Superconductor: a material that carries current without resistance, with paired electrons.
- Green's function: a mathematical tool describing how a disturbance at one point propagates to another; here used to build an effective Hamiltonian (energy operator).
- Zeros of the Green's function: special points where this propagation vanishes; the paper links them to the spatial reach of topological regions.
- Classification: sorting systems into topological types by an integer invariant. · level: research-level

<details><summary>Original abstract</summary>

Topological phases can emerge in states bound to low-dimensional interfaces embedded in a higher dimensional substrate. When multiple interfaces are present, hybridisation between the bound states can give rise to topological phases that cannot be characterised by treating each interface independently. For topologically trivial substrates, we demonstrate that the global topological classification can be obtained from a Green's function based topological Hamiltonian with a matrix structure that captures the coupling between the interfaces. We further introduce a family of spatially resolved topological Hamiltonians that reveals how the topological states spread between the interfaces. We show that zeros of the Green's function are key to determining the spatial extent of the topologically non-trivial regions, and to establish at what distances interfaces can be considered as independent. The method is illustrated for up to three one-dimensional magnetic interfaces embedded in a two-dimensional superconductor.

</details>

## Particle physics

### [Dark Matter and Leptogenesis in a Dynamical Scotogenic Linear and Inverse Seesaw Model](https://arxiv.org/abs/2612.25300)
*Asmaa Abada, Nicol\'as Bernal, A. E. C\'arcamo Hern\'andez et al.* · `hep-ph` · arXiv:2612.25300v1 · relevance 0.21

- **In one sentence**: A two-loop "dynamical scotogenic" extension of the Standard Model, with a local U(1)' gauge symmetry and Z3 x Z4 discrete symmetries, that generates small neutrino masses through a mix of linear and inverse seesaw mechanisms and studies multi-component dark matter and TeV-scale leptogenesis.
- **In plain words**: This paper proposes an extension of the known particle-physics model to explain two puzzles at once: why neutrinos have tiny masses and what dark matter is. The authors use a computer search (the MultiNest algorithm) to find settings of the model's free parameters that give the observed amount of dark matter and also agree with neutrino, lepton-flavor, direct-detection and collider limits. They also report that, in some of these settings, heavy neutrinos can produce the matter-antimatter imbalance needed at the TeV energy scale.
- **Why it matters**: If correct, the model ties neutrino masses, dark matter and the origin of matter together in one framework that could be tested by experiments. The text does not show how robust the viable regions are, so the scope of the claim should be read with care.
- **Background needed**: - Standard Model: the established theory of known particles and forces; it predicts neutrinos are massless, which experiments contradict.
- Seesaw mechanisms: ways to give neutrinos tiny masses by introducing heavy partner particles; "linear" and "inverse" are two variants.
- Scotogenic models: neutrino masses are generated only through loop diagrams involving extra particles, which also can make a dark matter candidate stable.
- Two-loop level: the mass-generating process involves two quantum loops, making it suppressed and naturally small.
- Dark matter relic abundance: the amount of dark matter left over from the early universe, measured astronomically.
- Leptogenesis: a proposed process where heavy particle decays create an imbalance between matter and antimatter, later converted into the matter we see.
- Local U(1)' and discrete symmetries: an extra force-like gauge symmetry and rule-based symmetries that restrict which interactions are allowed.
- Pseudo-Dirac neutrinos: heavy neutrinos that pair up into nearly degenerate states.
- MultiNest: a numerical algorithm for scanning many model parameters efficiently. · level: research-level

<details><summary>Original abstract</summary>

We investigate the dark matter and leptogenesis phenomenology of a dynamical scotogenic model in which active neutrino masses arise from the interplay of the linear and inverse seesaw mechanisms at the two-loop level. The model extends the Standard Model symmetry by a local $U(1)'$ and discrete $\mathbb{Z}_3 \otimes \mathbb{Z}_4$ symmetries. The residual discrete symmetries ensure the radiative nature of the dynamical seesaw mechanism as well as the stability of two independent dark sectors, allowing for multi-component dark matter involving scalar and fermionic candidates. Using the MultiNest algorithm, we identify regions of parameter space reproducing the observed dark matter relic abundance while satisfying neutrino oscillation, charged lepton flavor violation, direct detection and collider constraints. Furthermore, we show that the pseudo-Dirac heavy neutrinos can accommodate successful leptogenesis at the TeV scale in regions of parameter space consistent with the observed dark matter relic abundance.

</details>

### [M\"ossbauer Emission Beating and Phase Modulation by Ultralight Scalar and Axion-like Dark Matter](https://arxiv.org/abs/2612.25336)
*Haoming Nie, Yu Gao, Wei Xu et al.* · `hep-ph` · arXiv:2612.25336v1 · relevance 0.18

- **In one sentence**: A theoretical proposal that ultralight scalar and axion-like dark matter could modulate the decay of excited Mössbauer nuclei, producing both quantum beats in decay timing and periodic phase shifts readable by interferometry at synchrotron sources, with projected sensitivities quoted for several coupling types.
- **In plain words**: The paper asks whether a very light form of dark matter could leave a trace in the light emitted by special atomic nuclei. The idea is that the oscillating dark matter field slightly shifts the nuclear energy levels, which changes the timing and phase of the photons released when the nuclei decay. The authors calculate this effect and propose an interferometer-based measurement that tracks the shifting pattern of interference fringes.
- **Why it matters**: Ultralight dark matter is a candidate that existing detectors struggle to probe, so a new detection route using synchrotron X-ray facilities is of interest to that search. The text reports projected sensitivities rather than measured limits, so how the method performs in practice is untested here.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass of galaxies; its particle nature is unknown.
- Ultralight dark matter: hypothetical particles with extremely small mass (below about 10^-11 eV here), behaving like an oscillating field.
- Scalar and axion-like fields: two proposed kinds of such fields that could couple to photons, gluons, quarks, or nucleons.
- Mössbauer nuclei: atomic nuclei that emit very sharp, well-defined gamma rays, making tiny energy shifts detectable.
- Quantum beats: oscillations in the decay rate over time arising from interfering quantum states.
- Interferometry: combining light waves to produce interference fringes whose position reveals small phase changes.
- Synchrotron source: a large facility producing intense X-rays. · level: research-level

<details><summary>Original abstract</summary>

We investigate new detection schemes for scalar and axion-like ultralight dark matter (ULDM) modulated decay of excited M\"ossbauer nuclei. The oscillating dark matter field shifts nuclear energy levels and thereby modulates the emitted photons. We perform a semi-quantum calculation of the modulated decay process, and the dark matter signal in the emitted photons comes in two-fold: When the photon emission depends on the photon energy, the decay rate exhibits quantum beats in the time domain that is suppressed by the dark matter mass. In addition, the phase modulation of the emitted photons can be revealed as the periodic motion of interference fringes with interferometry measurements. We propose a phase-resolving interferometry scheme, and demonstrate that the sensitivity to the scalar ULDM coupling to photon, gluon, and quark can reach $10^{-40}\text{--}10^{-20}\,\text{GeV}^{-1}$ for ULDM masses below $10^{-11}\,\text{eV}$, respectively; while the sensitivity to the axion-like ULDM coupling to nucleons can reach $10^{-12}\text{--}10^{-9}\,\text{GeV}^{-1}$ for masses below $10^{-17}\,\text{eV}$. This study open a new avenue of phase-resolving measurement for ULDM search at high energy synchrotron photon source facilities.

</details>

## Nuclear physics

### [Symmetry Energy Effects on Dense Matter and Neutron Stars](https://arxiv.org/abs/2612.26016)
*Xuhao Wu, Min Ju, Hong Shen* · `nucl-th` · arXiv:2612.26016v1 · relevance 0.14

- **In one sentence**: Using the NL3L family of relativistic mean-field models, this paper examines how the symmetry-energy slope parameter L shapes neutron-star mass-radius relations, hadron-quark mixed-phase ("pasta") structure, and thermal profiles of isentropic protoneutron stars, including comparisons under neutrino-free and fixed lepton-fraction (Y_L = 0.4) conditions.
- **In plain words**: Neutron stars are the extremely dense remnants of collapsed stars, and their size and internal structure depend on how neutron-rich nuclear matter behaves. The authors vary one property of that matter, a number called L that describes how the nuclear symmetry energy changes with density, and compute how this affects the star's mass, radius, inner layers, and temperature. They report that the mass and thickness of the mixed layer where nuclear matter and quark matter coexist grow with L over the range studied, and that the temperature response differs depending on whether neutrinos are present.
- **Why it matters**: Neutron-star observations such as mass and radius measurements constrain the equation of state of dense matter, so the link between a nuclear parameter like L and observable star properties is of interest. The abstract notes that the mixed-phase results depend strongly on how finite-size effects are treated, so the conclusions carry model-dependent caveats; the text does not indicate how directly these results connect to specific observations.
- **Background needed**: - Neutron star: a city-sized, extremely dense star left after a massive star's core collapses.
- Equation of state: the rule relating pressure, density and temperature of matter; it determines how a star's mass and radius relate.
- Symmetry energy: the extra energy cost of making nuclear matter unequal in neutrons and protons; its slope L describes how that cost changes with density.
- Relativistic mean-field (RMF) model: a simplified theoretical framework for describing nuclear matter using effective particles moving in averaged fields.
- Hadron-quark mixed phase ("pasta"): a hypothetical layer where ordinary nuclear matter and deconfined quark matter coexist, with shapes resembling pasta.
- Finite-size effects: corrections arising because the coexisting regions have finite surface and boundary energies.
- Protoneutron star: a young, hot neutron star shortly after formation; isentropic means at constant entropy (a standard idealization).
- Lepton fraction Y_L: the number of leptons (electrons and neutrinos) per baryon; neutrino-free matter has no neutrinos present. · level: research-level

<details><summary>Original abstract</summary>

We investigate the effects of the nuclear symmetry-energy slope parameter $L$ on neutron-star properties using the NL3L family of relativistic mean-field (RMF) models. We examine the mass-radius relations, hadron-quark pasta structures, and thermal profiles of isentropic protoneutron stars. The results show that the mass and radial extent of the hadron-quark mixed phase increase with $L$ over the range considered, while the predicted mixed-phase properties depend strongly on the treatment of finite-size effects. We further compare temperature profiles of isentropic matter under neutrino-free conditions and at a fixed lepton fraction $Y_L=0.4$. In neutrino-free matter, the NL3 model predicts lower temperatures than NL3L-50, whereas the two models yield similar temperature profiles at $Y_L=0.4$. These findings demonstrate that the effects of $L$ extend beyond global neutron-star properties to internal phase structures and thermal properties, with the thermal response depending on the lepton conditions.

</details>

### [Transverse momentum broadening in QCD matter with finite boundaries](https://arxiv.org/abs/2612.25306)
*Erik Carri\'{o}, Xo\'{a}n Mayo L\'{o}pez, Daniel Pablos* · `hep-ph` · arXiv:2612.25306v1 · relevance 0.11

- **In one sentence**: Perturbative expansion of transverse momentum broadening of a fast parton in a static QCD medium bounded by an elliptic cylinder, compared against a homogeneous brick of equal path length, with multiple scatterings resummed and checked against full numerical solution.
- **In plain words**: When a fast particle travels through the hot, dense matter produced in a heavy-ion collision, it gets randomly kicked sideways. This paper asks how the shape of the matter's edges, modeled as an almond-shaped (elliptic) region like the overlap of two colliding nuclei that are not head-on, changes those sideways kicks. The authors find that the edges make the sideways spreading differ between the two transverse directions, and that for angled paths the kicks become lopsided rather than symmetric.
- **Why it matters**: Jet quenching measurements are used as a tomographic probe of the medium, so geometric effects from finite boundaries could bias how those measurements are interpreted, especially in peripheral collisions. The text does not say how large the effect is in actual experiments, so its practical significance is not established here.
- **Background needed**: - Parton: a quark or gluon, the basic particle that a high-energy jet starts from.
- Quark-gluon plasma (QGP): the hot, dense state of matter formed in heavy-ion collisions.
- Jet quenching: energetic partons lose energy and spread out as they pass through the medium.
- Transverse momentum broadening: the sideways momentum spread of a parton after many random scatterings; the jet quenching parameter measures how fast this spread grows.
- Third moment (skewness): a measure of whether a distribution is lopsided rather than symmetric.
- Reduced density matrix: a quantum-mechanical object describing the probabilities of the parton's momentum states.
- Resummation: summing an infinite series of scattering contributions into a closed form.
- Screening mass: a scale that cuts off long-range interactions in the medium. · level: research-level

<details><summary>Original abstract</summary>

We study the transverse momentum broadening of an energetic parton in a static QCD medium with finite transverse boundaries, modeled as an elliptic cylinder that mimics the almond-shaped overlap region of a non-central heavy-ion collision. Expanding around the exact solution for a homogeneous brick with the same path length, we compute the reduced density matrix of the parton to first order in the difference between the two geometries, with multiple scatterings resummed to all orders, and validate it against the full numerical solution. While the mean transverse momentum vanishes, the jet quenching parameters along the two transverse directions differ, reflecting the inequivalence of the bounded and unbounded directions, even for propagation along the principal axes. For oblique propagation, the boundaries also generate a non-vanishing third moment. At large energy, with a momentum-transfer cutoff $\Lambda^2=E\mu$, where $\mu$ is the screening mass, the difference between the two jet quenching parameters approaches a finite, energy-independent value, while the third moment is suppressed as $\log^2(E/\mu)/E$. Finite medium boundaries thus provide a geometric source of anisotropy and skewness in momentum broadening, with implications for jet tomography, particularly in peripheral heavy-ion and light-ion collisions.

</details>

## Quantum information and computing

### [Measurement-Free Quantum Error Correction of Erasure Errors](https://arxiv.org/abs/2612.26230)
*Gina Warttmann, Katharina Brechtelsbauer, Markus M\"uller et al.* · `quant-ph` · arXiv:2612.26230v1 · relevance 0.27

- **In one sentence**: The paper proposes a fault-tolerant, measurement-free quantum error correction scheme for erasure errors, built on the [[4,1,2]] code with detection and transformation units that convert erasures into Pauli errors, and reports circuit constructions, universal gates, and numerical simulations of the logical noise.
- **In plain words**: Quantum computers store information in fragile bits that can get lost entirely, not just flipped; this is called an erasure. The paper describes a way to spot those lost bits and turn them into ordinary, more manageable errors, all without measuring the qubits in the middle of the computation. The authors built the circuits, checked that they tolerate faults, and used computer simulations to find error rates below which the scheme helps.
- **Why it matters**: Avoiding mid-circuit measurements and handling erasures directly could matter for hardware where lost qubits are a dominant error type. The text reports simulated break-even points within experimentally relevant error rates, but it does not show a hardware demonstration, so how it performs on real devices is unclear from this text alone.
- **Background needed**: - Qubit: the quantum version of a bit, which can be in superpositions of 0 and 1.
- Quantum error correction: spreading one logical qubit across several physical qubits so errors can be detected and fixed.
- Erasure error: a qubit is lost or known to be missing, as opposed to a flip where its value silently changes.
- Pauli error: the basic kinds of bit-flip and phase-flip errors on a qubit.
- [[4,1,2]] code: a small code that encodes 1 logical qubit in 4 physical qubits and can detect (but not correct) a single erasure.
- Mid-circuit measurement: reading out qubits while a computation is still running; the paper aims to avoid it.
- Kraus channel: a mathematical description of how noise transforms a quantum state.
- Break-even point: the physical error rate below which the encoded qubit performs better than an unencoded one.
- Concatenated architecture: stacking codes in layers, where each layer corrects what the one below leaves behind. · level: research-level

<details><summary>Original abstract</summary>

In this work, we derive a fault-tolerant and measurement-free framework for quantum error correction of erasure errors. It is based on the [[4, 1, 2]] code, combined with detection units flagging erasures and transformation units converting them into Pauli errors. We construct an explicit quantum error correction circuit, an encoding circuit preparing an arbitrary logical state, and a universal gate set and verify their fault tolerance. Using numerical simulations, we characterize their logical noise model via Kraus channels, and find break-even points within the range of experimentally relevant error rates. The erasure-free logical qubits can serve as the lowest level of a concatenated architecture, with a standard error correction scheme correcting remaining Pauli errors on higher levels.

</details>

### [Efficient Classical Simulation of Quantum Kernels Based on Instantaneous Quantum Polynomial Embeddings](https://arxiv.org/abs/2612.25597)
*Sebastian Egginger, Alexander Mandl, Richard Kueng et al.* · `quant-ph` · arXiv:2612.25597v1 · relevance 0.22

- **In one sentence**: The paper shows that quantum kernels built from structured IQP embeddings can be simulated efficiently on classical computers, using a Fourier-based linear-combination-of-unitaries method plus importance sampling, and validates this empirically for up to 300 qubits.
- **In plain words**: Quantum computers are often proposed for machine learning, where data is encoded into quantum states using a family of circuits called IQP embeddings. This paper studies a common, more structured version of these embeddings and shows that the quantum kernel computed from them can be estimated by a classical computer, so the quantum step may not offer an advantage here. The authors also run numerical tests of these kernel functions on up to 300 qubits.
- **Why it matters**: It questions whether a popular class of quantum machine-learning encodings is useful, which matters for where people look for quantum advantage. The text states that the result does not affect the believed classical hardness of general IQP circuits, so the scope is limited to the structured embeddings.
- **Background needed**: - Quantum circuit: a sequence of operations on qubits, the quantum analogue of bits.
- IQP (Instantaneous Quantum Polynomial) circuit: a restricted family of quantum circuits believed to be hard for classical computers to simulate.
- Embedding: a way of mapping classical data points (numbers) into quantum states.
- Quantum kernel: a similarity measure between data points, computed as overlaps of quantum states, used in kernel-based machine learning methods.
- Classical simulation: reproducing a quantum computation's results on ordinary computers.
- Fourier-based linear combination of unitaries: a technique that expresses a quantum operation as a weighted sum of simpler operations, with the weights analysed via Fourier expansion.
- Importance sampling: a statistical method that draws samples preferentially from the important parts of a distribution to reduce cost. · level: research-level

<details><summary>Original abstract</summary>

Instantaneous Quantum Polynomial (IQP) circuits are a prominent family of quantum circuits which are conjectured to be hard to simulate classically. As such, they form essential building blocks in the quest for quantum advantage. In quantum machine learning, IQP embeddings are widely used to encode classical data into $n$-qubit circuits and quantum states. In this work, we exploit the specific product form present in parametrized IQP embeddings, which makes them more structured than general IQP circuits. For quantum kernel methods based on these embeddings, we derive a provably efficient classical simulation protocol via Fourier-based Linear Combination of Unitaries. We subsequently use importance sampling to further improve resource requirements and complement these theoretical results with empirical evaluations of IQP kernel functions for up to 300 qubits. While our findings do put into question the widespread use of structured IQP embeddings (in their current form) in quantum machine learning, they do not threaten the classical hardness of general IQP circuits.

</details>

## Optics and atomic physics

### [Deep coherent anti-Stokes Raman scattering imaging via wavefront shaping](https://arxiv.org/abs/2612.25531)
*Shupeng Zhao, Sylvain Gigan, Hilton B. de Aguiar* · `physics.optics` · arXiv:2612.25531v1 · relevance 0.13

- **In one sentence**: The paper uses the non-resonant background of coherent anti-Stokes Raman scattering (CARS) as a label-free feedback signal, driven by a single spatial light modulator, to jointly focus pump and Stokes beams through scattering media and extend imaging beyond the optical memory-effect range.
- **In plain words**: Light gets scrambled when it passes through cloudy material such as biological tissue, which blurs microscope images. This paper uses a light-based chemical imaging method (CARS) that needs no dye as a guide, and shows that a shaped light beam can be tuned to focus through scattering layers. The authors report recovering images of polymer beads and chemical spectra through scattering layers, and imaging at a nominal depth of about 700 micrometers in biological tissue.
- **Why it matters**: Most earlier methods for focusing through tissue needed fluorescent labels that fade over time and cover only small areas, so a dye-free, dense feedback signal could widen the field of view for chemical imaging. Whether this scales to routine biomedical use is not established by the text, which reports only the demonstrations described.
- **Background needed**: - Scattering: when light bounces randomly in tissue, it blurs focus and limits imaging depth.
- Wavefront shaping: a device (here a spatial light modulator) pre-shapes the light so that scattered paths recombine into a sharp focus.
- Guidestar: a reference signal, emitted from inside the sample, that tells the system how well the focus is working.
- Fluorescence labeling and photobleaching: dyes glow under light but fade over time; they also mark only some structures (sparse labeling).
- Optical memory effect: a range over which a single shaped correction stays valid; it limits how wide an area can be corrected at once.
- Raman spectroscopy: identifies molecules by how they scatter light at characteristic frequencies; CARS is a fast, nonlinear version of this.
- Non-resonant background: a usually unwanted, uniform glow in CARS that here serves as the feedback signal. · level: research-level

<details><summary>Original abstract</summary>

Light scattering limits high-resolution optical imaging deep inside biological tissues. Wavefront shaping has emerged as a powerful approach to increase the penetration depth of optical microscopy, typically relying on fluorescence guidestars. However, fluorescence-based wavefront shaping suffers from two major limitations: photobleaching and sparse labeling, the latter limiting the accessible field of view due to the finite optical memory-effect range. Here, we demonstrate wavefront shaping guided by coherent anti-Stokes Raman scattering (CARS), a label-free nonlinear optical signal that is intrinsically immune to photobleaching and provides dense and ubiquitous feedback through its non-resonant response. We develop a single-spatial-light-modulator approach that jointly focuses the pump and Stokes fields in scattering media through alternating wavefront optimization. By exploiting the nonresonant background, conventionally considered undesirable in vibrational spectroscopy, as a ubiquitous label-free guidestar for successive wavefront optimizations, we extend imaging beyond the optical memory-effect range. We demonstrate the recovery of polymer bead images and chemically specific Raman spectra through scattering layers, as well as imaging at a nominal depth of approximately 700~$\mu$m in biological tissues. These results establish CARS as a feedback mechanism for label-free wavefront shaping and provide a scalable route toward large-field-of-view chemical imaging through scattering media.

</details>

### [Self-organized soliton crystals in exceptional-point semiconductor lasers](https://arxiv.org/abs/2612.26723)
*Artem Prokoshin, Saud Alabdulal, Xiangpeng Ou et al.* · `physics.optics` · arXiv:2612.26723v1 · relevance 0.12

- **In one sentence**: Coupling two electrically pumped quantum-dot lasers gives anomalous-dispersion windows and an exceptional point, where a parametric-gain instability self-organizes the device into a dark-soliton crystal with electrically tunable comb spacing (24-428 GHz) and central wavelength.
- **In plain words**: The paper looks at whether a pair of coupled semiconductor lasers can make a regular train of short light pulses (a "soliton crystal") without extra components. The authors report that coupling two quantum-dot lasers produces the conditions for this, and that the pulse spacing is set by the laser dynamics itself. They observe such combs with spacings from 24 to 428 GHz, which can be tuned electrically.
- **Why it matters**: A laser that makes its own pulse train from electrical pumping, with tunable spacing and wavelength, could be useful as a compact multi-wavelength source for optical communication; the text demonstrates a 32 Gbps per channel link. Its wider significance beyond these devices is not established in the text.
- **Background needed**: - Optical soliton: a light pulse that keeps its shape while travelling, arising from a balance of effects in a medium.
- Soliton crystal: a regular, evenly spaced array of such pulses in a resonator, roughly a frequency comb.
- Dispersion: how different colours of light travel at different speeds; "anomalous" dispersion is the regime needed for bright solitons.
- Mode-locking: making many laser modes (colours) lock in phase to form short pulses.
- Exceptional point: a special condition in coupled systems where two modes merge and behave unusually, typically with strong sensitivity.
- Parametric gain instability: a process where pairs of light modes are amplified, which can seed the pattern.
- Quantum dots: tiny semiconductor crystals that act as the light-emitting material in the lasers.
- Fabry-Pérot and ring lasers: two standard laser cavity shapes. · level: research-level

<details><summary>Original abstract</summary>

Bright optical solitons generally require anomalous dispersion, while soliton crystals additionally require a mechanism that selects their pulse spacing. A semiconductor laser provides neither by itself. Here, we show that evanescently coupling two electrically pumped quantum-dot lasers supplies both from the laser dynamics alone. Mode hybridization creates anomalous dispersion windows, enabling soliton generation via mode-locking without a saturable absorber. The same coupling creates an exceptional point (EP). Near it, a parametric-gain instability of the single-mode state drives self-organization into a soliton crystal. The pulse spacing is selected dynamically by the parametric-gain maximum at a finite mode number, rather than by a fixed spectral feature or cavity geometry. Across coupled Fabry-P\'erot and ring lasers, we observe dark fundamental solitons and soliton crystals up to sixth order with comb spacings of 24-428 GHz. The comb repetition rate and central wavelength are electrically reconfigurable, and the combs serve as a multi-wavelength source for optical communication at 32 Gbps per channel.

</details>

## Fluids and plasma

### [A new class of degenerate solutions to the Dirac equation with potential applications in plasma physics](https://arxiv.org/abs/2612.26003)
*Georgios N. Tsigaridas, Aristides I. Kechriniotis, Christos A. Tsonos et al.* · `quant-ph` · arXiv:2612.26003v1 · relevance 0.16

- **In one sentence**: The paper derives a new family of degenerate (special-form) solutions to the Dirac equation for particles with variable mass, shows they can form self-trapped soliton-like states, and reports that these spinors stay unchanged under a wide range of analytically computed electromagnetic potentials and fields.
- **In plain words**: The paper studies a mathematical description of tiny charged particles, such as electrons, whose effective mass can change, as happens inside plasmas. The authors find a special class of exact solutions in which a particle can be trapped in a localized lump by its own electromagnetic field. They also report that these solutions keep their form under many kinds of electromagnetic disturbances, and that some of those disturbances are simple enough to be tested experimentally.
- **Why it matters**: Localized, self-held states in plasmas are of interest for plasma physics and related areas, so exact solutions that resist perturbations could help guide theory and experiment. The text does not show any experimental test or comparison with observations, so its practical relevance is still unestablished.
- **Background needed**: - Dirac equation: the relativistic wave equation describing electrons and other spin-1/2 particles; its solutions (spinors) give the particle's wavefunction.
- Variable mass: the particle's effective mass depends on position or field, which arises in plasmas.
- Four-potential: the combined scalar and vector potential that encodes electric and magnetic fields in relativistic physics.
- Degenerate solution: a special solution with extra structure or simplified form, not the general case.
- Soliton-like state: a localized wave packet that keeps its shape while moving or standing still.
- Plasma: a hot, ionized gas of charged particles and fields. · level: research-level

<details><summary>Original abstract</summary>

In this work we present a new class of degenerate solutions to the Dirac equation, corresponding to particles with variable mass, which usually occurs in the framework of plasma physics. An interesting property of these solutions is that, under certain conditions, they can describe self-consistent soliton-like states, where the particles are trapped by their own electromagnetic fields. In addition, the degenerate spinors have the property to remain unaltered under a wide variety of electromagnetic four-potentials and fields, which are calculated analytically. Thus, the localized self-consistent states described by the degenerate solutions are immune to a wide variety of electromagnetic perturbations of arbitrary amplitude. Furthermore, under certain conditions, the electromagnetic perturbations take particularly simple forms, e.g. a spatially constant electric field or a plane electromagnetic wave, facilitating the experimental verification of the theoretical results presented in this study.

</details>

### [Raytrax: A Python Package for ECRH Ray Tracing Based on JAX](https://arxiv.org/abs/2612.26254)
*David M. Straub, Pavel Aleynikov, Nikolai Marushchenko et al.* · `physics.plasm-ph` · arXiv:2612.26254v1 · relevance 0.13

- **In one sentence**: Raytrax is an open-source JAX-based Python package that performs ECRH ray tracing in geometric optics for cold plasmas, with a fully relativistic dielectric tensor for absorption, and is validated statistically against the Travis code for W7-X.
- **In plain words**: This paper presents a software tool that simulates how microwave beams heat the hot gas inside fusion devices, which are designed to confine plasma with magnetic fields. The tool traces the paths of the beam's rays through the plasma and calculates how much energy is absorbed and where it is deposited. The authors compared its results with an established code for the Wendelstein 7-X stellarator across 2000 randomly chosen test cases.
- **Why it matters**: Because the whole calculation is built on JAX, it can compute how the heating result changes when beam aim or position changes, which could support automated design optimization of fusion devices. Its practical impact beyond these design studies is not described in the text.
- **Background needed**: - Fusion plasmas: very hot ionized gas held by magnetic fields in devices such as tokamaks and stellarators (W7-X is one such stellarator).
- Electron cyclotron resonance heating (ECRH): heating plasma electrons by injecting microwaves tuned to their gyration frequency in the magnetic field.
- Ray tracing / geometric optics: modelling a wave as narrow rays that follow paths, as light is treated in ordinary optics; valid when wavelengths are short compared with the plasma scale.
- Cold plasma model: a simplified description ignoring the thermal motion of particles, used to describe wave propagation.
- O and X modes: the two polarization modes of waves in magnetized plasma; fundamental and second harmonic refer to absorption at the base frequency and at twice that frequency.
- Automatic differentiation (JAX): software technique that computes exact derivatives of a program's output with respect to its inputs, enabling gradient-based optimization. · level: research-level

<details><summary>Original abstract</summary>

Raytrax is an open-source Python package for simulating electron cyclotron resonance heating (ECRH) of magnetic confinement fusion plasmas in the geometric optics approximation. It solves the ray tracing equations for a cold plasma Hamiltonian that follows a specified launch mode from vacuum through a cutoff or a fold of the dispersion surface, and computes the absorption coefficient along the ray using the fully relativistic dielectric tensor. Raytrax is based on JAX, so the entire calculation, from the interpolation of the magnetic equilibrium to the radial power deposition profile, can be JIT-compiled and differentiated automatically. This makes it possible to compute gradients of the deposition with respect to beam parameters, e.g. for gradient-based optimization of launch positions and angles in stellarator or tokamak design studies. Magnetic configurations can be loaded from VMEC equilibria. We describe the approach and the interface of the code and present a statistical validation against the established ray tracing code Travis for the Wendelstein 7-X (W7-X) stellarator, based on 2000 randomly sampled scenarios, covering ray trajectories as well as absorption at the fundamental and second harmonic in O and X mode.

</details>

## Biological physics

### [A growth number controls topological defect states in dense assemblies of semiflexible polymers](https://arxiv.org/abs/2612.25588)
*Deb Sankar Banerjee, Xinzhi Li, Shiladitya Banerjee* · `cond-mat.soft` · arXiv:2612.25588v1 · relevance 0.13

- **In one sentence**: Simulations of growing actin-like semiflexible polymers show that a single dimensionless growth number, comparing bending relaxation time to growth time, sets which topological defect states (half-integer, integer, or defect-poor) form in dense nematic assemblies.
- **In plain words**: This paper studies how dense bundles of growing protein filaments, like the actin fibres inside cells, arrange their directions and form swirl-like patterns called defects. The authors used computer simulations of growing filaments with no molecular motors and found that the push of polymerization alone is enough to align them into a nematic (locally parallel) order. How fast the filaments grow, compared with how quickly they relax from bending, determines which defect pattern appears.
- **Why it matters**: The text reports that one combined number predicts where the different defect regimes lie, and that the count of half-integer defects follows a single curve with an exponent close to a theoretical value of 1/3. This may matter for understanding how cells organize their internal scaffolding, but the text is a summary of simulations only, so how far it carries to real cells is not established here.
- **Background needed**: - Semiflexible polymer: a chain stiff enough to resist bending over some length (the persistence length), like actin filaments or microtubules.
- Actin filament: a protein polymer that forms the cell's internal skeleton and grows by adding subunits at its ends.
- Nematic phase: a state where rod-like objects point roughly the same way, without a preferred head or tail direction, similar to liquid crystals.
- Topological defect: a point where the direction field of aligned objects cannot be smoothly uniform; labelled by a winding number such as +1/2 or +1, roughly how many half-turns the alignment makes around the point.
- Langevin dynamics: a simulation method that moves particles under forces plus random thermal kicks.
- Molecular motors: proteins that walk along filaments and generate forces; here they are removed in the base case and only add a lowered barrier to defect formation.
- Kinetic trapping: a system gets stuck in a state because it cannot reach a lower-energy one quickly enough. · level: research-level

<details><summary>Original abstract</summary>

We show that a single dimensionless growth number controls the topological defect states of dense assemblies of growing semiflexible polymers. The growth number compares the bending relaxation time of a polymer with its growth time. Using Langevin dynamics simulations of growing actin filaments without molecular motors, we find that polymerization forces alone sort polar filaments into a nematic phase. Growing ends accumulate at the cores of half-integer defects. Faster growth generates an expansile pressure that buckles filaments. This pressure kinetically traps integer ($+1$) defects, such as spirals and targets, and bound pairs of +1/2 defects. The boundaries between defect-poor, half-integer, and integer defect states are lines of constant growth number. Across growth rates and persistence lengths, the number of half-integer defects collapses onto a single curve, with a measured exponent close to the theoretical prediction of 1/3. Molecular motors lower the barrier for defect nucleation, amplifying the effect of growth.

</details>

### [Coherent spin control of an engineered fluorescent protein at room temperature](https://arxiv.org/abs/2612.25583)
*Christopher T. -K. Lew, Erin S. Grant, David A. Broadway et al.* · `quant-ph` · arXiv:2612.25583v1 · relevance 0.09

- **In one sentence**: The paper reports coherent control of electron spins in a radical pair hosted by the engineered fluorescent protein MagLOV2 at room temperature, read out via a long-lived chemical intermediate using a method called quantum spin-to-chemical amplification.
- **In plain words**: Researchers worked with a glowing protein that contains a pair of electron spins, tiny magnetic orientations that can be manipulated with microwaves. They showed that these spins can be controlled in a coherent, wave-like way at room temperature, both in purified protein and in living human cells. They also picked up signals from interactions between the spins that act like a fingerprint of the molecular arrangement.
- **Why it matters**: Most quantum spin control needs extreme cold, so doing it at body-like temperatures inside living cells is a notable step toward using proteins as nanoscale magnetic sensors. The text presents this as groundwork for future work rather than a finished application, and whether it leads to practical biological sensing is not established here.
- **Background needed**: - Fluorescent proteins are proteins that glow under light; researchers engineer them for imaging and other tools.
- Electron spin is a quantum property of electrons that behaves like a tiny magnet; spins can be flipped with microwaves.
- A radical pair is two molecules each holding an unpaired electron, close enough that their spins interact.
- Coherent control means steering spins in a precise, wave-like way; Rabi nutations are the regular oscillations seen when spins are driven by microwaves.
- Room temperature is a major hurdle, since quantum effects usually fade quickly in warm, noisy environments.
- Flavin is a light-sensitive helper molecule bound inside the protein; the paired amino acid is a building block of proteins.
- Spin-to-chemical amplification converts a tiny spin effect into a larger, measurable change in how many molecules end up in a stable chemical state, which is then read out as fluorescence brightness. · level: research-level

<details><summary>Original abstract</summary>

Engineered fluorescent proteins have recently been shown to host optically addressable electron spins, raising the prospect of embedding quantum sensors at the heart of biological processes. However, coherent control of these spins at room temperature, a key step towards using them as quantum sensors in living cells, has remained elusive. Here, we introduce quantum spin-to-chemical amplification, a technique that maps coherent spin dynamics in protein-hosted radical pairs onto the population of a long-lived chemical intermediate, enabling high-contrast fluorescence readout. We demonstrate the technique in MagLOV2, an engineered fluorescent protein in which a radical pair forms between a bound flavin cofactor and a nearby amino acid residue. At room temperature, we observe Rabi nutations in purified MagLOV2 and in human cells expressing the protein. Using coherent spin spectroscopy, we detect signatures of intramolecular spin-spin interactions in individual cells, providing a magnetic fingerprint of the radical pair's local molecular structure. Our results open a route to genetically targeted nanoscale magnetic resonance and, more broadly, lay the groundwork for room-temperature quantum science in living cells.

</details>

## Climate, atmosphere and Earth

### [Technical overview and architecture of the FastNet Machine Learning weather prediction model, version 2.0 (global deterministic)](https://arxiv.org/abs/2612.26768)
*Evangeline Corcoran, Simon Boardman, Matthew Burnand et al.* · `physics.ao-ph` · arXiv:2612.26768v1 · relevance 0.14

- **In one sentence**: FastNet v2.0 is a graph-transformer machine learning weather model (N320, about 31 km) trained with a single dual-tree complex wavelet loss, which the authors report outperforms v1.1 and is about 13% lower in RMSE than the operational Met Office UM Global forecast on 2023 test cases.
- **In plain words**: This paper describes a new version of an AI weather forecasting model that predicts the weather up to 10 days ahead on a global grid of about 31 km squares. The authors replaced several specially designed training penalties with one scale-aware training objective, which they say keeps small-scale detail and extreme values better while making training simpler and cheaper. On 2023 forecasts the model did better than its predecessor, and about 13% better on average than the Met Office's physics-based forecast by a standard error measure, though its 2-metre temperature skill dropped.
- **Why it matters**: It shows that a single, simpler training objective can replace several tuned add-on terms without losing accuracy, which matters for making AI weather forecasting cheaper to build and maintain. The comparison with an operational physics-based model is the key claim, but the text gives only one headline figure, so the scope of that result should be checked in the full paper.
- **Background needed**: - Machine learning weather prediction (MLWP): AI models that learn to forecast weather from past data, often much cheaper to run than physics-based models.
- Physics-based forecast: a model that solves equations of atmospheric physics, such as the Met Office Unified Model.
- Encode-process-decode with graph transformer: a neural network design that maps data onto a mesh of points, processes it with attention, and maps it back to a grid.
- Loss function: the score the model is trained to minimise; a "specialised loss term" is an extra penalty added for a particular problem.
- Wavelet transform: a way of splitting a field into details at different sizes, so errors can be judged at each scale.
- RMSE (root mean square error): the typical size of forecast error; lower is better.
- ERA5: a widely used reanalysis dataset that serves as a reference "truth" for past weather.
- N320: a grid resolution of about 31 km; 1.5° is a coarser grid used for comparison.
- Deterministic forecast: a single best-guess forecast, not a set of possible outcomes. · level: research-level

<details><summary>Original abstract</summary>

Machine learning weather prediction (MLWP) models can rival physics-based forecasts at a fraction of the computational cost, but they tend to smooth out small-scale structure and damp extremes, and efforts to address this, including in our own FastNet v1.1, have typically combined several specialised loss terms, each of which adds tuning effort and training cost. Here we present FastNet version 2.0, a global medium-range MLWP model developed jointly by the Alan Turing Institute and the Met Office. FastNet v2.0 uses a graph-transformer encode-process-decode architecture to produce deterministic 10-day forecasts at N320 ($\approx$31\,km) resolution, and now also predicts total precipitation, convective precipitation and vertical velocity. Its central change is a single scale-aware training loss based on the dual-tree complex wavelet transform. This one objective does the work of the specialised loss terms that FastNet v1.1 used to reduce high-wind-speed errors and mesh-scale artefacts: adding those terms back gives little or no improvement in headline metrics, while increasing training cost by about 45\%. On 2023 forecasts not seen in training, regridded to 1.5\degree, FastNet v2.0 substantially outperforms v1.1, with the largest gains for geopotential height and upper-level fields, although 2-metre temperature skill is reduced. Relative to the operational Met Office Unified Model (UM) Global Model forecast, it achieves approximately 13\% lower root mean square error (RMSE) on average when FastNet v2.0 is verified against ERA5 and UM Global forecast is verified against its own analyses. FastNet v2.0 is simpler, cheaper to train and more skilful than its predecessor, and is the foundation for the FastNet ensemble and regional forecasting models now in development

</details>

### [Interpolated Crowdsourced Observations Improve Precipitation Phase Classification in Mountain Regions](https://arxiv.org/abs/2612.25231)
*Emma Golub, Meghan Collins, Nayoung Hur et al.* · `eess.SP` · arXiv:2612.25231v1 · relevance 0.09

- **In one sentence**: A framework combining crowdsourced rain/snow reports from Mountain Rain or Snow volunteers with station and reanalysis weather data, interpolated to an hourly 1-km grid, feeds a calibrated XGBoost model that outperforms eight standard precipitation-phase methods in the Sierra Nevada and Colorado Rockies.
- **In plain words**: Precipitation can fall as rain, snow, or a mix, and telling them apart near freezing (roughly 0 to 4 °C) is hard with the sparse weather stations most mountains have. This study has volunteers report what they see, combines those reports with weather station and modeled weather data mapped onto a fine grid, and trains a machine learning model to predict the phase. The model was more accurate than the standard methods in both study regions, especially near freezing, and the authors also tested letting it decline to decide when rain and snow were unclear.
- **Why it matters**: Rain versus snow determines how much water a mountain basin stores as snowpack and how fast it runs off, so better phase estimates can improve water supply and flood forecasts. The text reports accuracy gains against benchmarks but does not show how these gains translate into forecast skill, so the practical impact is still to be tested.
- **Background needed**: - Precipitation phase: whether falling precipitation is rain, snow, or mixed.
- Near-surface temperature threshold: the simple rule of calling precipitation snow below a set air temperature; it works poorly near freezing.
- Crowdsourced reports: observations submitted by members of the public (here, MRoS volunteers).
- Reanalysis: a gridded historical weather dataset produced by combining models and observations.
- Gridded/interpolated data: values estimated across a map grid (here 1 km by hour) from scattered points.
- XGBoost: a widely used machine learning method that builds many decision trees and combines them.
- Benchmark and confidence interval: a standard comparison method, and a range expressing statistical uncertainty.
- Selective prediction (abstention): the model may refuse to label cases it is unsure about. · level: intermediate

<details><summary>Original abstract</summary>

Precipitation phase partitioning methods relying on sparse weather station networks and near-surface temperature thresholds struggle to classify rain and snow accurately near freezing (0 to 4$^\circ$C.). This shortcoming degrades weather and streamflow forecasts that are important for water resources management. In response, we created a framework that integrates crowdsourced reports of rain, snow, and mixed precipitation from Mountain Rain or Snow (MRoS) volunteers with weather station and reanalysis-derived meteorological datasets to classify precipitation phase. The framework interpolates input data to an hourly 1-km grid and deploys a calibrated XGBoost machine learning (ML) model trained on held-out MRoS labels across the Sierra Nevada Mountains (SNM) and Colorado Rocky Mountains (CRM) from October 2022 to May 2026. We benchmarked the output against eight standard partitioning methods and reported confidence intervals. The ML model correctly predicted 91.2% of precipitation phase observations in SNM and 91.4% in CRM, exceeding all benchmark methods in both domains. Near freezing, the model reached 85.6% and 82.7% accuracy in SNM and CRM, respectively, against 69.1% and 74.3% for each domain's best benchmark. Restricted to near-surface temperature inputs, the model produced results comparable to those of standard partitioning benchmarks, highlighting improvement from the addition of interpolated predictors. We additionally explored a selective rule that lets the model abstain where rain and snow are not confidently separable, flagging uncertain cases rather than forcing the model to choose. This work underscores the value of using crowdsourced and gridded meteorological data in phase prediction.

</details>

## Cosmology

### [ADELINE simulations. I. The impact of dark energy on the properties of massive galaxy clusters](https://arxiv.org/abs/2612.26889)
*Felix Tornatore, Pier-Stefano Corasaniti, Amandine M. C. Le Brun et al.* · `astro-ph.CO` · arXiv:2612.26889v1 · relevance 0.17

- **In one sentence**: Hydrodynamical zoom-in simulations of nine massive galaxy clusters under ΛCDM and two constant-equation-of-state dark energy models (quintessence w=-0.8, phantom w=-1.2) examine how dark energy shapes cluster formation, structure, and observable scaling relations from z=3 to today.
- **In plain words**: This paper uses computer simulations to ask how the nature of dark energy, the unknown force driving the universe's accelerating expansion, leaves marks on the largest structures in the universe, galaxy clusters. The authors simulated nine clusters under three dark energy assumptions, matching starting conditions so that differences come from the physics being tested. They report that the differences are largest early in cosmic history, shrink but do not disappear by today, and are entangled with how gas and stars behave inside the clusters.
- **Why it matters**: Galaxy clusters are used as probes of dark energy, so knowing which signals come from dark energy and which from messy gas and star physics matters for interpreting future surveys. The text indicates that the Y500-M500 relation looks stable across models while the LX-M500 relation shows a weak dependence on w, but it does not establish how these results would bear on specific observations.
- **Background needed**: - Dark energy: an unknown component driving cosmic acceleration; often modelled by an equation-of-state parameter w (ΛCDM corresponds to w=-1).
- Quintessence (w > -1) and phantom (w < -1) are two classes of dark energy models.
- Galaxy clusters: the largest gravitationally bound objects, mostly dark matter, with hot X-ray-emitting gas.
- Zoom-in simulation: a method that re-simulates a chosen region at high resolution inside a larger cosmological box.
- Baryonic physics: ordinary matter processes such as gas cooling, star formation and AGN (active galactic nucleus) feedback.
- σ8: a measure of how clumpy matter is on a fixed scale today.
- Compton-Y and X-ray luminosity: observable gas signatures used to estimate cluster masses; M500 is the mass within the radius where density is 500 times the critical density. · level: research-level

<details><summary>Original abstract</summary>

We introduce the ADELINE simulations: high-resolution zoom-in hydrodynamical simulations of 9 massive galaxy clusters evolved in a $\Lambda$CDM and two $w$CDM dark energy models with constant equation of state, $w=-0.8$ (quintessence) and $w=-1.2$ (phantom). Using phase-matched initial conditions, cosmological parameters fixed to the Planck-2018 best-fit values, and consistent baryonic physics, including AGN feedback, we investigate the impact of dark energy on cluster formation, internal structure, and global properties from $z=3$ to the present. Quintessence and phantom cosmologies lead to earlier and later mass assembly, respectively, causing differences in DM, stellar and gas mass distributions, largest at high redshift. These reflect the different initial fluctuation amplitudes required to match the same present-day $\sigma_8$. Although the differences decrease towards the present, they do not vanish, indicating that non-linear structure formation retains a memory of the cosmological growth history, especially in cluster inner regions. The baryonic response is more complex: a coupling between AGN feedback and dark energy modelling strongly amplifies stellar mass differences in certain systems. The intracluster medium's thermodynamic properties, especially pressure and temperature distributions, also retain dark energy signatures. Variations in $w$ significantly affect the mean Compton-Y parameter and X-ray luminosity at high redshift, but more modestly at low $z$. The $Y_{500}$-$M_{500}$ relation is remarkably stable across cosmologies, with small differences at low masses, whereas the $L_{X,500}$-$M_{500}$ relation exhibits a stronger, though still weak, dependence on $w$. Our results highlight the redshift- and observable-dependent impact of dark energy on galaxy clusters and the importance of accounting for baryonic physics when interpreting these signatures.

</details>

### [Super-heavy annihilating dark matter at present and upcoming neutrino telescopes](https://arxiv.org/abs/2612.25343)
*Marco Cirelli, Arpan Kar* · `astro-ph.HE` · arXiv:2612.25343v1 · relevance 0.14

- **In one sentence**: Places constraints on the annihilation cross-section of super-heavy dark matter (masses above about 100 TeV, up to a few EeV) using existing IceCube neutrino data and projecting reach for future neutrino telescopes, including a reading as limits on composite dark matter size.
- **In plain words**: This paper asks whether dark matter, the unseen material thought to make up most of the mass of galaxies, could be made of extremely heavy particles that annihilate (destroy each other) and leave behind neutrinos. The authors estimate how many neutrinos such annihilations would produce in the Milky Way and in the wider universe, and compare those predictions with data from the IceCube neutrino detector in Antarctica. They report that current IceCube data already rule out parts of the range of allowed values between about 1 PeV and 1 EeV, and that future detectors could probe more.
- **Why it matters**: Neutrino telescopes are one of the few ways to look for dark matter at masses far above what particle colliders can reach, so the work shows what existing and planned detectors can test. The text does not compare these limits against other experiments in detail, so how strong they are relative to other searches is not established here.
- **Background needed**: - Dark matter: invisible matter inferred from its gravitational effects; its particle identity is unknown.
- Annihilation: two dark matter particles meet and convert into other particles, here assumed to yield neutrinos among others.
- Cross-section: a measure of how likely such an annihilation is; the paper constrains its upper limit.
- Unitarity bound: a theoretical limit (about 100 TeV here) beyond which simple particle interactions stop making mathematical sense, so heavier candidates need special treatment.
- PeV / EeV: energy units; 1 PeV is a million billion electron-volts, 1 EeV a thousand times more.
- Galactic vs extra-galactic: signals from dark matter in our own galaxy versus the diffuse glow from the rest of the universe.
- Composite dark matter: dark matter made of smaller constituents; the size of such a object can be bounded by these limits.
- Neutrino telescopes: large detectors (IceCube, and planned ICECUBE-GEN2, GRAND, P-ONE, TRIDENT) that sense neutrinos, usually via faint light from their collisions in water or ice. · level: research-level

<details><summary>Original abstract</summary>

We consider the signals in neutrino telescopes of the annihilations of super-heavy Dark Matter (DM), i.e. particles with a mass beyond the unitarity bound of $\sim$ 100 TeV and up to a few EeV. We include the galactic as well as extra-galactic component, we consider different possible annihilation channels and we assess the impact of astrophysical uncertainties. We find that the current data from ICECUBE allow to constrain the DM annihilation cross-section in significant portions of the parameter space that were allowed by previous bounds, between $\sim$1 PeV and 1 EeV. The results from upcoming telescopes such as ICECUBE-GEN2, GRAND, P-ONE and TRIDENT will allow to explore the parameter space further, both at smaller and larger DM masses. We also interpret the results as constraints on the size of composite DM.

</details>

## Galaxies

### [Tuning the Milky Way with bar resonances in Gaia DR4](https://arxiv.org/abs/2612.25297)
*Adam M. Dillamore, Elliot Y. Davies, Jason A. S. Hunt* · `astro-ph.GA` · arXiv:2612.25297v1 · relevance 0.20

- **In one sentence**: Uses resonances of the Milky Way's rotating bar, traced in stellar halo and disc phase space in Gaia DR4 data, to constrain the Galactic potential and the bar's pattern speed.
- **In plain words**: The paper asks how fast the Milky Way's central bar of stars rotates and how its mass is spread out. The bar's gravity leaves faint patterns in how stars are distributed by their motion and position, and the authors use a new method to find those patterns in Gaia's stellar catalogue. They report a bar rotation rate of about 30.4 km/s per kpc and an enclosed mass of about 2.06 × 10^11 solar masses within 20 kpc, with the rotation rate lower than most recent estimates.
- **Why it matters**: The bar's rotation speed is a key number for understanding the Galaxy's structure and history, and published estimates disagree. The authors' finding that their value is lower than most recent estimates is a notable result that other groups will need to test against their own methods.
- **Background needed**: - The Milky Way has a rotating central bar made of stars; its "pattern speed" is how fast that bar turns.
- Gaia is a European space telescope that measures positions and motions of over a billion stars; DR4 is a planned data release.
- "Phase space" means a map of where stars are and how they move; "resonances" are special orbits where a star's motion repeats in step with the bar, which pile stars up into overdensities.
- The "Galactic potential" describes the gravitational pull of the Galaxy's mass, from which the enclosed mass is computed.
- Metallicity ([M/H]) is a measure of how much heavier-than-helium material a star contains, used here to group stars by age and origin.
- kpc (kiloparsec) is about 3,260 light-years; km/s per kpc is a rate of rotation.
- The authors validated the method on simulated mock data, where it recovered the pattern speed to within about 0.5 km/s/kpc. · level: research-level

<details><summary>Original abstract</summary>

Resonances of the Milky Way's bar trap stars and create overdensities in the phase space of both the disc and the stellar halo. We use a novel method to locate these features in data from Gaia DR4, and use them to constrain the Galactic potential and pattern speed of the bar. This method works by locating the regions of frequency space where the bar has created non-uniform distributions in angle space. We apply the method to simulated mock data and find that it is able to recover the pattern speed to within $\sim0.5\,\mathrm{km\,s}^{-1} \mathrm{kpc}^{-1}$. We fit our model to a series of resonances detected in the Milky Way halo, which are present across a wide range of metallicities (from [M/H] $<-2$ to [M/H] $>0$). We infer that the bar's pattern speed is $\Omega_\mathrm{b}=30.4_{-1.1}^{+1.2}\,\mathrm{km\,s}^{-1} \mathrm{kpc}^{-1}$, and the Milky Way's mass enclosed within a radius of 20 kpc is $M(<20\,\mathrm{kpc})=(2.06\pm0.07)\times10^{11}\mathrm{M}_\odot$. While the inferred potential is broadly consistent with accepted Milky Way models, the pattern speed is lower than a large majority of recent estimates.

</details>

### [NE2025 over-predicts angular broadening near the Galactic plane: A test of Galactic electron density models with VLBI core sizes of active galactic nuclei](https://arxiv.org/abs/2612.25421)
*Alejandro Mus* · `astro-ph.GA` · arXiv:2612.25421v1 · relevance 0.14

- **In one sentence**: The paper tests the NE2025 Galactic electron-density model's plane-wave angular-broadening predictions (alongside NE2001 and YMW16) against 2.3-GHz VLBI core sizes of 1672 AGN, finding NE2025 over-predicts broadening near the Galactic plane, mainly from the Perseus arm and clumps towards Cygnus and Gum/Vela.
- **In plain words**: Radio waves from distant quasar cores get blurred slightly as they pass through the thin, patchy ionised gas of our own Milky Way, and that blurring depends on how much electron-dense material lies along the line of sight. This paper compares a recent map of that gas, NE2025, with measured radio sizes of about 1,700 distant active galactic nuclei. The authors find that NE2025 predicts more blurring than the observed sizes allow, especially for sources close to the Galactic plane.
- **Why it matters**: Electron-density maps of the Galaxy are used to correct distance estimates and to interpret radio signals, so a systematic error near the plane matters for those uses. The result suggests that extragalactic radio sizes could serve as an extra constraint on these models, which the authors say NE2025 does not yet use; the text does not show how widely the correction would affect other work.
- **Background needed**: - Active galactic nuclei (AGN): very bright cores of distant galaxies, often compact enough to appear point-like to radio telescopes.
- VLBI (very long baseline interferometry): linking radio telescopes across the globe to measure very fine angular sizes.
- Angular broadening (scattering): blurring of a point source's apparent size by turbulent ionised gas along the line of sight; a larger blur means a larger apparent size.
- Electron-density model (NE2001, YMW16, NE2025): maps that estimate how much free electron gas lies along any direction in the Galaxy, built mainly from pulsar measurements.
- Scattering measure (SM): a single number summarising how strongly the gas scatters radio waves along a sightline.
- Galactic plane and latitude |b|: the disc of the Milky Way; low |b| means looking nearly along the disc.
- Perseus arm, Cygnus, Gum/Vela: named spiral-arm and nebular regions of the Galaxy in the outer disc.
- Sigma and dex: measures of statistical significance, and of order-of-magnitude spread (1 dex = factor of 10). · level: research-level

<details><summary>Original abstract</summary>

The Galactic electron-density model NE2025 was calibrated on pulsar distances, dispersion and pulse broadening. Its angular-broadening predictions for extragalactic sources are untested. We test the plane-wave scattering predictions of NE2025, NE2001 and YMW16 against VLBI core sizes of active galactic nuclei (AGN). We use the 2.3-GHz core sizes of 1672 AGN measured by Koryukova et al. (2022) on Astrogeo data, a prior-free bound (Galactic broadening cannot exceed the observed size) and a forward model that simulates the observed sizes from high-latitude intrinsic sizes and a log-normal scattering measure (SM) distribution. NE2025 predicts more broadening than the observed size, by more than 2 sigma, for 75% of the sources at |b|<2 deg and 69% at 2-5 deg. YMW16 does so for 91% and 87%, NE2001 for only 31% and 29%, and at |b|>10 deg NE2025 fails for at most 11%. The result holds for the independent sizes of Pushkarev & Kovalev (2015), for our beam-aware fits of 99 random sources (65% over-predicted) and for the visibility amplitudes alone. The median SM of these sightlines is below 0.51 times the NE2025 value (one-sided 95%), and the forward model favours about one tenth of it; NE2025 can describe the mean SM only if the SM varies by 1.0-1.3 dex between sightlines, more than its calibration pulsars indicate. Most of the excess comes from the Perseus arm, whose SM rose about tenfold from NE2001, and from clumps towards Cygnus and Gum/Vela. Lowering the Perseus-arm fluctuation parameter three- to fivefold removes a third to a half of the outer-Galaxy violations, with almost no change in pulsar residuals. Near the Galactic plane, NE2025 over-predicts the median SM towards compact AGN by at least a factor of two, and probably about ten. NE2001, calibrated partly on extragalactic sizes, over-predicts much less. AGN core sizes are a constraint that NE2025 does not yet use.

</details>

## Exoplanets and planetary science

### [Taking deep breaths: modeling the variable inner disk of DQ Tau](https://arxiv.org/abs/2612.26291)
*L. Zwicky, \'A. K\'osp\'al, P. \'Abrah\'am et al.* · `astro-ph.EP` · arXiv:2612.26291v1 · relevance 0.11

- **In one sentence**: The paper fits radiative-transfer models of DQ Tau's inner protoplanetary disk to four optical-infrared epochs over three binary orbits, inferring a flared inner rim near 0.13 au and a variable low-density dust component inside the cavity.
- **In plain words**: DQ Tau is a young star system with a double star at its centre and a disk of gas and dust around it. The infrared glow from its inner disk brightens and dims in step with the orbit of the two stars, and this work asks what physical changes in the inner disk could cause that. The authors built computer models of the disk, adjusted them to match observed light at four moments in time, and compared the results.
- **Why it matters**: Most disks that vary in infrared light do so unpredictably, so a case tied to a known orbital period offers a rare way to test ideas about what happens close to a young star. The authors say their inner-rim location differs from hydrodynamical predictions, and they recommend infrared interferometry to check it; the link to broader disk physics is suggested by the paper but not established by it.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets may form.
- Inner rim: the hot, innermost edge of the dust disk, close to the star, where dust sublimates.
- Flared disk: a disk whose height grows with distance from the star, so it catches more starlight.
- Shadowing: an inner puffed-up part of the disk blocks starlight, cooling the outer disk behind it.
- SED (spectral energy distribution): the brightness of an object across wavelengths, used to infer structure.
- Radiative transfer code (RADMC-3D): software that simulates how light travels through and is emitted by dust.
- Hydrodynamical predictions: theoretical simulations of gas and dust flow, used here as a benchmark.
- Interferometry: combining telescopes to resolve very small angular scales, needed to see the inner rim directly. · level: research-level

<details><summary>Original abstract</summary>

Since the era of Spitzer, repeated observations of protoplanetary disks have revealed their variability in the infrared. Almost two decades later, the exact mechanisms of this variability and inner disk processes are still not well understood. DQ Tau represents a truly unique case among such variable disks as its variability was directly linked to the orbital period of the central binary. Such predictability makes DQ Tau a perfect object for the systematic investigation of the problem. The aim of this work is to infer changes in the inner disk of DQ Tau by fitting the data from a recent optical-infrared monitoring program of this system. By analyzing the fit parameters and their impact on the SED we gain insight into the connection between structural changes in the inner disk and mid-infrared continuum variability. We use a parametric disk density model together with the radiative transfer code RADMC-3D to simulate spectra of DQ Tau at four observational epochs taken over three consecutive orbital periods. We fit spectra of different epochs one by one, starting with the quiescent epoch to infer a baseline structure of the DQ Tau. At each stage we approach it with simplest parametric but physically motivated prescriptions and add complexity if needed. We successfully fit all observational epochs. From the quiescent epoch of DQ Tau we infer a heavily flared inner disk ($\lesssim1$ au) with a shadowed outer disk. For the quiescent epoch, our best-fitting model places the inner disk rim at $\approx$0.13 au, significantly different to hydrodynamical predictions of $\approx$0.3 au. We recommend infrared interferometric observations for further constraint of inner rim structure. The remaining epochs can be fitted by introducing a parametrized low-density dust component of variable shape within the central cavity ($R < 0.13$ au). This additional dust partially shadows the outer disk.

</details>

### [GRACE-DG II: Extending Dust Collisional Dynamics with Momentum Transfer & Its Implication on Streaming Instability](https://arxiv.org/abs/2612.26416)
*Jing Yang, Ka Wai Ho, Zhuo Chen et al.* · `astro-ph.EP` · arXiv:2612.26416v1 · relevance 0.09

- **In one sentence**: The paper extends the GRACE-DG discontinuous Galerkin solver so dust collisions conserve both mass and momentum, derives analytic momentum-conserving velocity solutions, and applies the scheme to 2D stratified streaming-instability simulations coupled to the GPU multifluid code Aether.jl.
- **In plain words**: Planets form from dust grains in swirling disks of gas around young stars. This work upgrades a computer simulation so that when grains stick, shatter, or exchange material during collisions, the total mass and total momentum are both kept correct. Run in two dimensions with small grains, the upgraded model shows that these momentum-transferring collisions help grains clump together, which speeds up clumping and more than doubles the peak dust density compared with a version that only conserves mass.
- **Why it matters**: Clumping of dust is an early step toward forming planetesimals, and the text reports that the collision scheme changes when and how strongly clumping happens. The authors also say the approach could make three-dimensional, self-consistent models of planet-forming disks feasible, though the text does not show that such 3D runs have been done.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets form.
- Dust grains: tiny solid particles that collide, stick, or break apart as they move through the gas.
- Streaming instability: a process where dust drifting through gas clumps into dense filaments, which can seed planetesimals.
- Dust-to-gas ratio (epsilon): how much dust mass there is per unit of gas mass; higher values make clumping easier.
- Momentum conservation: collisions must pass motion from one particle to another without creating or losing it in the bookkeeping.
- Discontinuous Galerkin solver: a high-accuracy numerical method for solving fluid equations on a grid.
- GPU hours: computing time on graphics processors, used here as a measure of cost.
- Fragmentation and cratering: collision outcomes where grains break apart or chip off material. · level: research-level

<details><summary>Original abstract</summary>

In protoplanetary disks, dust collisional growth and gas--dust hydrodynamics proceed on overlapping timescales, jointly shaping disk evolution and planet formation. Following this coupled evolution in hydrodynamic simulations has been limited by computational cost and by collision schemes that omit momentum transfer. Here, we extend the high-order discontinuous Galerkin solver \texttt{GRACE-DG} to conserve mass and momentum across sticking, cratering, mass transfer, and fragmentation. We also derive a new set of analytic velocity solutions for momentum-conserving coagulation and fragmentation, and verify the solver against them. Coupled to the GPU-accelerated multifluid code \texttt{Aether.jl}, the scheme is applied to two-dimensional stratified streaming instability simulations initialized with small, non-clumping grains. Once coagulation carries grains into the instability regime, we show that collisional momentum transfer is a key factor in filament confinement, secondary grain growth, and strong clumping. Even at moderate dust-to-gas ratios ($\varepsilon \sim 10$--$30$), it damps differential drift below the fragmentation threshold, advancing the onset of clumping and more than doubling peak dust densities relative to the coagulation run that conserves mass alone. We further find that collisional evolution and hydrodynamic transport jointly shape the local grain size distribution, leading to departures from a simple power law. At the modest cost of $\sim 100$ GPU hours per two-dimensional run, our approach opens a pathway toward a self-consistent, three-dimensional picture of planet-forming disks.

</details>

## High-energy astrophysics

### [A Fast Radio Burst Associated to a 29th Magnitude Host Galaxy by JWST: Implications for FRB Progenitors](https://arxiv.org/abs/2612.26082)
*Adam T. Deller, Themiya Nanayakkara, Alexa C. Gordon et al.* · `astro-ph.HE` · arXiv:2612.26082v1 · relevance 0.20

- **In one sentence**: JWST NIRCam imaging finds a 29th-magnitude galaxy at the precise position of the repeating-free fast radio burst FRB 20210912A and associates it as the host, but NIRSpec spectroscopy fails to confirm its redshift, so the host is only inferred to be an extremely faint, low-luminosity dwarf galaxy at z≈1.41 (+0.21/−0.25).
- **In plain words**: Fast radio bursts are millisecond flashes of radio waves from distant space, and astronomers want to know what galaxies they come from. This paper reports that the James Webb Space Telescope found a very faint galaxy exactly where the burst was located, after ground-based telescopes had failed to see anything there. The galaxy's distance could not be measured directly from its light, so the authors estimate it from the burst's properties, which points to a very small, dim galaxy.
- **Why it matters**: Identifying where bursts come from helps test which kinds of objects produce them, such as neutron stars in different environments. The text notes the host would be less luminous than any known host of a non-repeating burst, which matters for the host population, but the redshift is an estimate, not a measurement, so the conclusion rests on that assumption.
- **Background needed**: - Fast radio burst (FRB): a very brief, bright radio flash from outside our galaxy; its origin is still debated.
- Dispersion measure: how much the burst's radio signal is delayed by free electrons along its path; it gives a rough upper limit on distance (here z ≲ 1.8).
- Redshift (z): a measure of distance from how much light is stretched toward red; higher z means farther away.
- Host galaxy: the galaxy where the burst originates; finding it is needed to measure distance and properties.
- Magnitude: astronomical brightness scale where larger numbers mean fainter; 29th magnitude is far too faint for most ground telescopes.
- JWST NIRCam / NIRSpec: the space telescope's infrared camera (imaging) and spectrograph (splitting light to read distance and composition).
- Neutron star: a dense, collapsed stellar remnant, one of the leading candidate sources of these bursts.
- Repeating vs non-repeating: some bursts flash again, others are seen only once; this source is in the non-repeating group. · level: research-level

<details><summary>Original abstract</summary>

Detected by the Australian Square Kilometre Array Pathfinder in 2021, FRB 20210912A is a fast radio burst whose dispersion measure of 1234 pc cm$^{-3}$ places its host galaxy at a redshift of $z \lesssim 1.8$. Its temporal-polarimetric features are both strikingly similar to those of an otherwise unrelated source (FRB 20181112A) and compatible with widely applied models for neutron star emission, which gave rise to a prediction (based on the known redshift of FRB 20181112A) that FRB~20210912A should have originated at a redshift of $z\sim1.33$, well within the plausible range allowed by the burst dispersion measure. However, despite a precise localization and very deep optical/near-infrared follow-up (R$>$26.7 mag, K$>$24.9 mag), no host could be identified from ground-based imaging. In this paper, we present JWST/NIRCam imaging that reveals an extremely faint (29th magnitude) galaxy coincident with its location, which is confidently associated as the FRB host. In deep JWST/NIRSpec spectroscopy of this host galaxy, no significant ($>$3$\sigma$) features are visible, and the host's spectroscopic redshift remains unconfirmed. Within the plausible redshift range given the properties of the FRB and host ($z=1.41_{-0.25}^{+0.21}$), however, it must be an extremely low luminosity dwarf galaxy (lower than any other known host of a non-repeating FRB), and we discuss implications for the FRB host population.

</details>

### [A Massive Neutron Star Candidate in an Eccentric Binary Revealed by Gaia DR4](https://arxiv.org/abs/2612.25937)
*Bo Zhang, Zheng-Long Wang, Lei Feng et al.* · `astro-ph.SR` · arXiv:2612.25937v1 · relevance 0.20

- **In one sentence**: Using Gaia DR4 non-single-star orbital solutions, the authors report a candidate massive neutron star (dark companion of about 2.2 solar masses) in a compact, eccentric 192-day binary with a 0.92-solar-mass star near the main-sequence turnoff.
- **In plain words**: Astronomers looked for a hidden, very heavy object orbiting a sun-like star about 1.5 times... more precisely, a star of roughly 0.9 times the Sun's mass. By combining precise position tracking from the Gaia space telescope, measured star speeds, spectra, and brightness data, they estimate the unseen partner weighs about 2.2 times the Sun, which would make it a massive neutron star if confirmed. The authors note the companion is probably dark, and that a close pair of white dwarfs is a less likely explanation.
- **Why it matters**: Neutron star masses constrain how matter behaves at extreme density and how such stars form, so a well-measured heavy one would be useful. The text is a candidate, not a confirmed neutron star, and the authors say it needs confirmation.
- **Background needed**: - Neutron star: the collapsed core left after a massive star explodes, packing more than the Sun's mass into a city-sized ball.
- Binary star: two stars orbiting each other; measuring the orbit reveals the masses.
- Eccentricity: how stretched an orbit is (0 is a circle; the value here, about 0.56, is clearly elongated).
- Gaia: a European space telescope that measures precise star positions and motions; DR4 is its fourth data release.
- Radial velocity: how fast a star moves toward or away from us, measured from spectral line shifts.
- Main-sequence turnoff: the point on a star cluster's age diagram where stars are leaving the steady hydrogen-burning phase; here it indicates the visible star is an older, typical-to-evolved star.
- Dark companion: an orbiting object that gives off little or no light, so it is inferred from its gravitational pull.
- Solar mass: the Sun's mass, used as a unit. · level: research-level

<details><summary>Original abstract</summary>

Mass measurements of massive neutron stars constrain the dense-matter equation of state and inform their formation and evolution. Using Gaia DR4 non-single-star orbital solutions, we identify a massive neutron star candidate in the compact, eccentric binary Gaia DR4 870745967190617344 (G8707). Joint analysis of Gaia epoch astrometry, radial velocities, LAMOST spectroscopy, and broadband photometry reveals a star of mass $0.918^{+0.034}_{-0.022}\,M_\odot$ near the main-sequence turnoff. Assuming negligible companion light, we infer a dynamical companion mass of $2.217^{+0.189}_{-0.155}\,M_\odot$, an orbital period of $192.13^{+0.36}_{-0.35}$ days, and an eccentricity of $0.562^{+0.063}_{-0.064}$. Model comparisons strongly favor a dark companion, while the short outer orbital period poses evolutionary challenges for a close double-white-dwarf interpretation. G8707 stands out among reported Gaia neutron star candidates for its combination of high companion mass and a compact, eccentric orbit. If confirmed to host a neutron star, G8707 would offer a valuable opportunity to investigate massive neutron star birth masses and the survival of low-mass stellar companions through progenitor evolution and core collapse.

</details>

## Stars and the Sun

### [When Do Star Clusters Become the Field?](https://arxiv.org/abs/2612.25416)
*Andrew W. Boyle, Luke G. Bouma, Andrew W. Mann* · `astro-ph.SR` · arXiv:2612.25416v1 · relevance 0.18

- **In one sentence**: Using empirical color-magnitude and rotation ages for 541,336 stars within 500 pc from the TESS All-Sky Rotation Survey, this paper measures, star by star, the fraction of stars still in bound open clusters or cataloged associations as a function of age, finding that most stars leave their birth groups within tens of megayears.
- **In plain words**: Stars are born in groups, but those groups fall apart over time, and until now nobody had directly measured how many stars are still in a group at each age. The authors estimated ages for a large sample of nearby stars, including ones with no known group, and tracked what fraction still belong to a cluster or association. They found that about 20% of stars are in bound clusters at 5 to 10 million years, about 1% by 500 to 900 million years, and that by about 100 million years most stars are indistinguishable in position and motion from field stars.
- **Why it matters**: Young star clusters are the main reference points for measuring stellar ages, which in turn underpin how we understand star and planet evolution. The finding that most stars are outside bound clusters by a few tens of megayears suggests that studies limited to group members, including some searches for young planets, miss most stars of those ages; the text itself makes this point, and the wider impact depends on how the field adopts these corrections.
- **Background needed**: - Open star cluster: a loosely bound group of stars born together that gravity and galactic tides slowly disperse.
- Stellar association: a looser, unbound group of co-moving young stars, which may be catalogued but is not gravitationally tied together.
- Field stars: stars not belonging to any identified group.
- Color-magnitude diagram: a plot of star brightness against color; its shape changes with age, so it gives ages for stars.
- Rotation age: stars spin down as they age, so spin rate gives an age estimate.
- Megayear (Myr): one million years; 1 parsec (pc) is about 3.26 light-years.
- TESS: NASA's Transiting Exoplanet Survey Satellite, whose sky survey supplied the rotation data. · level: research-level

<details><summary>Original abstract</summary>

Star clusters and associations provide precise stellar ages, which anchor our understanding of how young stars and planets evolve. However, these groups disperse, and the fraction of stars that remain in clusters at a given age has not been measured directly. Existing estimates rely on counts of clusters, because a star-by-star measurement requires ages for stars with no known group, which membership cannot provide. Here, we measure the fraction of stars in bound clusters and known associations as a function of age, using empirical color-magnitude diagram and rotation ages for 541,336 stars within 500 pc from the TESS All-Sky Rotation Survey. We find that about 20% of stars lie inside bound open clusters at 5-10 Myr, 6% at 15-150 Myr, and about 1% by 500-900 Myr. Membership in cataloged associations lasts longer but also declines: nearly all stars belong to an association at 10 Myr, about half at 30 Myr, and 20-30% at 100 Myr. Stars outside bound clusters spread out quickly, and by about 100 Myr their positions and velocities are similar to those of field stars. The field is therefore built early, with four in five stars already outside a bound cluster at 10 Myr. Beyond a few tens of megayears, most stars cannot be connected to their birth association, so studies limited to spatiokinematic members, including searches for young planets, miss most stars of those ages. We release our empirical age code, our selection corrections, and ages for every star in the catalog.

</details>

### [Coronal Magnetic Field Measurements of Solar Flare Loops](https://arxiv.org/abs/2612.27177)
*Ryan J. French, Alin R. Paraschiv, Dana W. Longcope et al.* · `astro-ph.SR` · arXiv:2612.27177v1 · relevance 0.14

- **In one sentence**: Using DKIST's Cryo-NIRSP, the authors report the first circular-polarization (Stokes V) measurements of coronal Fe XIII 1074.7 and 1079.8 nm emission from flare loops during the decay phase of a long-duration X-class flare on 2025 March 28, yielding line-of-sight field strengths of 10 to 45 G.
- **In plain words**: This paper looks at a large solar flare, a sudden burst of energy from the Sun, on March 28, 2025. The team used a very large solar telescope to measure the magnetic field in the hot gas (plasma) of the flare's loops as the flare was fading. Their measurements, which they say match a computer model of the field that includes a current sheet, put the field strength at roughly 10 to 45 gauss.
- **Why it matters**: Magnetic fields drive how flares release energy, but they are very hard to measure directly in the Sun's outer atmosphere, so a working measurement method is useful. The text does not say how widely this technique will apply beyond this one event, so its broader impact remains to be seen.
- **Background needed**: - Solar flare: a sudden, intense release of magnetic energy from the Sun's atmosphere; "X-class" is the strongest category.
- Decay phase: the later stage when the flare is fading.
- Corona: the Sun's outermost, very hot atmospheric layer.
- Coronal loops / looptops: arcs of hot plasma following magnetic field lines; looptops are their upper parts.
- Spectropolarimetry: measuring both the colors (spectrum) and the polarization (orientation of light's wave vibration) of light; polarization encodes magnetic information.
- Stokes V: the circular-polarization signal, the part most sensitive to magnetic field along the line of sight.
- Fe XIII lines: near-infrared light emitted by iron atoms that have lost 12 electrons, produced in very hot coronal gas.
- Gauss (G): a unit of magnetic field strength; Earth's surface field is about 0.5 G.
- Current sheet: a thin layer where magnetic field direction reverses sharply, thought to be involved in flare energy release.
- DKIST / Cryo-NIRSP: the Daniel K. Inouye Solar Telescope and its infrared spectropolarimeter instrument. · level: research-level

<details><summary>Original abstract</summary>

Solar flares are powered by the conversion of coronal magnetic energy into the acceleration of particles, heating of plasma, and emission across the electromagnetic spectrum. However, despite magnetism being the key driver of solar flare evolution, there are very few demonstrated techniques allowing the measurement of coronal magnetic fields in flares. In this work, we present observations of the decay phase of a long-duration X-class solar flare on 2025 March 28, using the U.S. National Science Foundation's Daniel K. Inouye Solar Telescope (DKIST) Cryogenic Near-Infrared Spectropolarimeter (Cryo-NIRSP). We capture spectropolarimetric measurements of the coronal infrared Fe XIII 1074.7 and 1079.8 nm lines, and report the first measurements of Fe XIII circular polarization Stokes V from flare loops in both Fe XIII lines. At many locations in the flare looptops, the magnetic geometry allows us to assume that BLOS ~ B, with magnetic field values of 10 to 45 G. We find our measurements and assumed magnetic field orientation to be consistent with a photospheric field extrapolation containing a current sheet.

</details>

## Chemical physics

### [Interpretive Approach to Transfer Learning Molecular Potential Energy Surfaces](https://arxiv.org/abs/2612.26559)
*Kham Lek Chaton, Silvan K\"aser, Klaus-Robert M\"uller et al.* · `physics.chem-ph` · arXiv:2612.26559v1 · relevance 0.13

- **In one sentence**: The paper analyzes how transfer learning from Hartree-Fock to CCSD(T) reshapes the learned atomic and molecular feature representations of a machine-learned potential energy surface for malonaldehyde, and links those representations to energies, atomic forces, and local chemical environments.
- **In plain words**: Computer models that predict how a molecule's energy changes with its shape are often trained on expensive, accurate calculations, and transfer learning is a shortcut that starts from cheaper calculations and adapts. This paper looks inside such a model for malonaldehyde, a small molecule in which a hydrogen atom hops between two sites. The authors report that the model first learns the height of the energy barrier for that hop and then corrects the overall energy and finer details, and that its internal representations track energy, atomic contributions, and forces in chemically meaningful ways.
- **Why it matters**: Understanding what a machine-learning model has actually encoded matters for judging whether it can be trusted away from the cases it was trained on. The text presents the approach as general, but its evidence comes from one molecule, so wider applicability is not yet shown.
- **Background needed**: - Potential energy surface: a function giving a molecule's energy for every arrangement of its atoms; forces are its slopes.
- Transfer learning: reusing a model trained on cheap data as a starting point for training on fewer, more expensive data.
- Hartree-Fock (HF) and CCSD(T): quantum chemistry methods; HF is cheaper and less accurate, CCSD(T) is a widely used gold standard for accuracy.
- Feature vector / representation: the numerical summary a model builds internally for each atom or molecule.
- Malonaldehyde: a small molecule whose hydrogen can hop between two oxygen atoms, making it a common test case.
- Scalar product: a single number measuring how aligned two vectors are. · level: research-level

<details><summary>Original abstract</summary>

Transfer learning (TL) enables efficient construction of high-level machine learning- based potential energy surfaces, but how it modifies learned molecular representations remains unclear. TL from HF to CCSD(T) for malonaldehyde proceeds through two distinct stages: first the barrier height for the H-transfer is learned, followed by cor- recting the total energy and adjusting finer details. Analysis of the learned representa- tions reveals physically and chemically meaningful structure: molecular feature vector norms track changes in total molecular energy, whereas atomic feature vectors are linked to atomic energy contributions. More prominently, gradients of atomic feature vector scalar products correlate with atomic forces, connecting latent representations to chemical bonding. Scalar products between representations of different structures further quantify changes in local chemical environments, and individual feature com- ponents responsible for these changes can be identified. The approach is general and provides a systematic framework for assessing how machine learning representations encode chemical information and for evaluating model robustness and trustworthiness.

</details>

### [Stereodynamics of hydrogen atoms scattering off hydrogen-covered tungsten surfaces](https://arxiv.org/abs/2612.26876)
*Raidel Martin-Barrios, Ra\'ul Bomb\'in, Oihana Galparsoro et al.* · `cond-mat.mtrl-sci` · arXiv:2612.26876v1 · relevance 0.10

- **In one sentence**: Quasi-classical molecular dynamics simulations with electronic friction examine how H atoms lose energy when scattering off hydrogen-covered W(110) and W(100) surfaces, varying incident energy, angles, and hydrogen coverage.
- **In plain words**: This study looks at what happens when hydrogen atoms bounce off a tungsten metal surface that is already partly covered with hydrogen. Using computer simulations, the authors tracked how much energy the incoming atoms lose depending on their speed, angle of approach, and how many hydrogen atoms sit on the surface. They report that the surface's atomic arrangement matters a lot, and that on one tungsten face a new type of bounce-back path appears under certain conditions.
- **Why it matters**: Hydrogen–tungsten interactions matter for fusion reactor walls and plasma-facing materials, so simulations of this kind may inform those settings, though the text does not make that link explicitly. The authors themselves say the results call for new experiments to test the high-dimensional interatomic potentials used in the simulations.
- **Background needed**: - Scattering: sending a particle at a surface and measuring how it bounces off, including its direction and energy.
- Surface coverage: the fraction of surface sites occupied by adsorbed atoms (here hydrogen).
- W(110) and W(100): labels for two crystal face orientations of tungsten, which differ in how open their atomic arrangement is.
- Energy loss: how much of an atom's energy is transferred to the surface during a collision.
- Quasi-classical molecular dynamics: simulating atomic motion with classical physics plus an approximate quantum treatment of the atoms' properties.
- Electronic friction: a model of energy drained from moving atoms into the metal's electrons.
- Interatomic potential: a mathematical description of the forces between atoms, used to drive the simulation. · level: research-level

<details><summary>Original abstract</summary>

We investigate energy transfer during the scattering of H atoms from hydrogen-covered W(110) and W(100) surfaces using quasi-classical molecular dynamics simulations including electronic friction. The effects of incident energy, polar and azimuthal incidence angles, and hydrogen coverage are systematically explored. While increasing coverage suppresses deep scattering on W(110), the more open W(100) surface exhibits broader energy-loss distributions and a non-monotonic coverage dependence. At grazing incidence, low incident energies, and high coverage, a previously unreported reflection channel emerges on W(100), associated with a repulsive potential above the hollow sites and characterized by reduced energy transfer and enhanced reflection probability. The azimuthal incidence angle has only a minor effect on the scattering dynamics while increasing the incident energy helps to discern low-energy contributions in the energy loss spectra. These findings highlight the sensitivity of hydrogen scattering to surface geometry and adsorbate arrangement, underscoring the need for new experiments to validate high-dimensional interatomic potentials.

</details>

## Materials science

### [Multidimensional and Anharmonic Effects on Carrier Capture Rates at Point Defects](https://arxiv.org/abs/2612.25929)
*Akilan Sankaran, Normand A. Modine, Stephen R. Lee et al.* · `cond-mat.mtrl-sci` · arXiv:2612.25929v1 · relevance 0.13

- **In one sentence**: A first-principles theory of nonradiative carrier capture at point defects that keeps multidimensional and anharmonic lattice effects, giving high- and low-temperature forms and interpolants, and applying it to hole capture at the cadmium-vacancy defect in CdTe.
- **In plain words**: The paper concerns how electrons or holes (charge carriers) get trapped by tiny flaws in a semiconductor crystal, a process that wastes energy as heat and can hurt solar cells and other devices. Standard calculations often treat the crystal's vibrations as movement along a single direction, and these estimates often miss experiment by large factors. The authors instead keep the full multi-directional and non-simple (anharmonic) vibration behavior and derive formulas for high and low temperatures, plus a way to bridge between them.
- **Why it matters**: The text reports that for the cadmium-vacancy defect in CdTe, including these effects raises the calculated hole-capture rate by about 10^7 compared with the one-coordinate approximation, which suggests the simpler method may be badly off for such defects. Its relevance to device performance is implied by the setting, but the text does not spell out specific device consequences.
- **Background needed**: - Point defect: a single missing, extra, or swapped atom in a crystal lattice.
- Carrier capture: a defect trapping an electron or hole; if it occurs without emitting light, the energy becomes heat (nonradiative).
- Configuration coordinate / energy surfaces: a picture where the energy of the defect is plotted against how the atoms move; the two charge states each have a curve, and capture happens near where the curves cross.
- Harmonic vs. anharmonic: harmonic means vibrations behave like ideal springs; anharmonic means real, non-ideal bonds.
- Multidimensional: many atomic motions contribute, not just one.
- Arrhenius form: a rate that rises exponentially with temperature, governed by an energy barrier.
- First-principles: calculations from quantum mechanics without fitted empirical parameters.
- CdTe: cadmium telluride, a semiconductor used in thin-film solar cells. · level: research-level

<details><summary>Original abstract</summary>

First-principles treatments of nonradiative capture at point defects that reduce the vibrational problem to a single harmonic coordinate often deviate from experiment by orders of magnitude. Here, we retain multidimensional, anharmonic structure, deriving high- and low-temperature forms and all-temperature interpolants in a small set of defect parameters. In high-temperature regimes, capture follows an Arrhenius form, with energy barrier set by the minimum crossing point of energy surfaces; applied to CdTe:$V_{\rm Cd}$, our methods raise hole-capture rates by $10^7$ over one-coordinate values.

</details>

### [Unraveling hidden structures in embedded nanoparticle Moir\'e patterns using multislice electron ptychography](https://arxiv.org/abs/2612.25580)
*Aaditya Bhat, Junghwa Kim, Yeghishe Tsaturyan et al.* · `cond-mat.mtrl-sci` · arXiv:2612.25580v1 · relevance 0.11

- **In one sentence**: Multislice electron ptychography applied to silicon carbide nanoparticles embedded in silicon-on-insulator, to resolve depth-dependent atomic structure, defects, strain and interfacial distortion hidden by Moiré contrast in conventional STEM imaging.
- **In plain words**: Tiny crystal particles of silicon carbide are buried inside a thin film of silicon, and they may be useful for quantum technologies. Looking at them with a normal electron microscope produces overlapping stripe patterns (Moiré patterns) that hide the real atomic arrangement. The authors used a computational imaging method that reconstructs the structure layer by layer through the sample, and report several kinds of defects, strain, and distortions around the particles.
- **Why it matters**: Defects and strain in these particles affect the optical and spin behavior that makes them attractive for quantum devices, so being able to see them clearly matters for fabrication. The text does not report device-level tests, so the link to quantum performance is a prospect rather than a demonstrated result.
- **Background needed**: - Electron microscopy (STEM): focusing a beam of electrons through a very thin sample to image its atoms.
- Electron ptychography: recording many diffraction patterns while scanning the beam, then computationally reconstructing the sample's phase, which reveals light atoms and fine detail.
- Multislice: a reconstruction that models the sample as stacked thin slices, giving depth-resolved structure.
- Moiré pattern: an interference-like pattern from two overlapping, slightly mismatched crystal lattices, which can obscure the real structure.
- Silicon carbide (SiC) nanoparticles in silicon-on-insulator (SOI): the host material with a buried insulating layer; SiC particles can host single-photon emitters and spin qubits (light sources and quantum bits).
- Stacking fault and point defect: small disruptions in atomic ordering or missing/extra atoms in a crystal. · level: research-level

<details><summary>Original abstract</summary>

Embedding nanoparticles in crystalline films offers the opportunity to engineer new material properties into well-established platforms. However, understanding the defects within and around these particles is required to predict behavior and guide fabrication. A particularly compelling material platform is silicon-on-insulator (SOI) with embedded silicon carbide (SiC) nanoparticles, where the latter hosts single-photon emitters and optically addressable spin qubits relevant for quantum technologies. Such a material platform can serve as a model system in which the atomic structure of particles, interfaces, and defects shape the quantum landscape. Here, we investigate the SiC-SOI composite via aberration-corrected scanning transmission electron microscopy (STEM) and multislice electron ptychography (MEP). In conventional transmission electron microscopy, Moir\'e patterns arise from overlapping, mismatched SiC and silicon structures, obscuring the underlying crystal structure, defects, and distortions. To overcome this, we use MEP to quantify the depth-resolved structure of the particles and surrounding matrix. We identify several defect types within the particles, ranging from point defects to stacking faults that are otherwise hidden in the Moir\'e pattern of conventional imaging. We also measure the strain and interfacial distortions accompanying the nanoparticles. Observations across multiple nanoparticles highlight the rich diversity of structural features present in this system, which can guide further simulation and engineering efforts.

</details>

## Soft matter and polymers

### [Line Tension of a Liquid Lens: The Mechanical Route Is Consistent, the Angle Route Is Not](https://arxiv.org/abs/2612.25840)
*Jos\'e M. Carlos-P\'erez, Martha A. Lemus-Solorio, Alfonso Lemus-Solorio et al.* · `cond-mat.soft` · arXiv:2612.25840v1 · relevance 0.08

- **In one sentence**: Molecular dynamics simulations estimate the line tension of a liquid lens on a free-standing film using a mechanical (stress-based) route, avoiding contact angles, and find a negative value for three liquid pairs.
- **In plain words**: This paper looks at the small "edge energy" that sits where a tiny droplet of one liquid meets a thin film of another, a quantity that decides how such nanoscale lenses hold their shape. The authors simulate the atoms directly and measure this edge energy from the internal forces (stresses) in a strip spanning the contact lines, rather than from the angle at which the droplet meets the film. They report that the angle-based approach gives results that shift strongly depending on how the boundaries are drawn, while the stress-based approach does not.
- **Why it matters**: Measured values of this edge energy have disagreed even in sign, and the text argues the contact-angle methods used so far can give spurious results, so a more reliable route matters for designing nanoscale liquid lenses. The text does not go beyond this to claim wider applications.
- **Background needed**: - Surface tension: the energy per unit area of a liquid surface, which pulls a surface to contract.
- Line tension: the analogous energy per unit length along the boundary where three phases meet (here, a lens edge), typically tiny and relevant only at nanoscale.
- Liquid lens: a droplet sitting on another liquid or film, shaped by the balance of surface tensions.
- Contact angle: the angle at which a liquid surface meets a solid or another liquid; used in older methods to infer line tension.
- Molecular dynamics: computer simulation that tracks the motion of individual atoms under interatomic forces.
- Lennard-Jones units: a reduced unit system for simulations; the text gives argon-based conversion (about -2 pN).
- Neumann triangle and Kelvin relation: force-balance and thermodynamic relations linking surface tensions, contact angles, and line tension. · level: research-level

<details><summary>Original abstract</summary>

The line tension of a droplet resting on another liquid controls the stability and shape of nanoscale lenses, yet measured values disagree in sign and magnitude, and contact-angle routes can give spurious results. Here we measure the line tension of a liquid lens on a free-standing liquid film by molecular dynamics, using the mechanical route. A band with straight contact lines gives it from the stress along and across the band, with no contact angle and no reference film, once the independently measured planar tensions of the lens are subtracted. The estimator is independent of the dividing surfaces within 0.04 reduced units, whereas angle-based tensions change it by 1. For three liquid pairs with contact angles from 40 to 93 degrees, the line tension is negative, -0.3 to -0.5 in Lennard-Jones units (about -2 pN in argon units). The Neumann triangle and the Kelvin relation hold with independently measured tensions.

</details>

### [Structure-Based Prediction of Jamming in Binary Hard-Sphere Mixtures](https://arxiv.org/abs/2612.26823)
*Kenneth W. Desmond, Andr\'es Santos, Mariano L\'opez de Haro* · `cond-mat.soft` · arXiv:2612.26823v1 · relevance 0.06

- **In one sentence**: A structure-based correction to a thermodynamic density relation for disordered binary hard-sphere packings, with the coefficient fitted using radical Voronoi geometry around large spheres and tested on 1,613 simulated packings.
- **In plain words**: The paper asks how densely a random pile of hard balls of two different sizes will pack, given only the sizes. An existing formula gets this roughly right but consistently underestimates the density when the size difference is moderate. The authors adjust one coefficient in that formula using the local arrangement of small particles around each large one, and the adjusted formula fits their simulated packings more closely.
- **Why it matters**: Predicting packing density from particle sizes matters for granular materials and amorphous solids, where density controls behaviour such as jamming. The work links a local geometric picture to a bulk property, though the text reports only simulations and does not show how well it transfers to real materials.
- **Background needed**: - Hard-sphere packing: idealised solid balls that cannot overlap, packed randomly; packing fraction is the share of volume they fill.
- Jamming: the point where a disordered packing becomes rigid and can no longer flow.
- Binary mixture: a packing with two particle sizes; the size ratio is how much bigger the large one is.
- Size-distribution moments: summary statistics of the particle sizes (averages of powers of the diameters).
- Voronoi tessellation: dividing space into cells around each particle; the radical version uses particle sizes when drawing the cell boundaries.
- Dilute-inclusion limit: the case where large spheres are rare and far apart from each other. · level: research-level

<details><summary>Original abstract</summary>

Predicting the density of disordered hard-sphere packings from particle sizes remains a central challenge in the physics of granular and amorphous materials. A thermodynamically motivated relation addresses this by mapping the packing fraction onto a ratio of three moments of the size distribution, scaled by a coefficient that is exact only as the size ratio diverges, but at finite ratios it underestimates the packing fraction. Here we correct that coefficient using the local geometry around a large sphere, measured by radical Voronoi tessellation. In the dilute-inclusion limit, the correction is associated predominantly with the excess volume in the surrounding layer of small particles; its interfacial geometry provides a scaling explanation for a leading inverse-size-ratio dependence. Nearly all of 1,613 simulated packings lie above the uncorrected trend. The corrected coefficient brings them onto it with reduced scatter, to a root-mean-square deviation of 0.29% of the mean packing fraction. These results link local structure to a macroscopic density and offer a geometrical route to predicting packing in size-disparate mixtures.

</details>

## AI for chemistry and materials

### [Molecule-to-film discovery of hosts for n-type charge-generation layers in tandem OLEDs](https://arxiv.org/abs/2612.25754)
*Jaehoon Kim, Jaesun Kim, Jinmu You et al.* · `cond-mat.mtrl-sci` · arXiv:2612.25754v1 · relevance 0.32

- **In one sentence**: A machine-learning-guided search over about 1.7 million phenanthroline-derived molecules, followed by atomistic simulations of amorphous films, to find electron-transporting hosts for lithium-doped n-type charge-generation layers in tandem OLEDs.
- **In plain words**: This paper is about finding better materials for the internal layers that feed electrons into stacked light-emitting units in tandem OLED screens. The authors started from one known molecule, expanded the pool of candidates to about 1.7 million with machine learning, and then simulated how 40 of them pack together in thin solid films. They report that electron mobility depends mainly on how well the molecules connect to one another for electrons to hop between them, and that some candidates beat established hosts on their scores and mobility.
- **Why it matters**: Tandem OLEDs are a way to get brighter displays at a given current, and their stability depends on these charge-generation layers. The work's main point is that realistic amorphous films, not isolated molecules, should guide host selection; whether this improves real devices is not shown in the text.
- **Background needed**: - OLED: organic light-emitting diode, a thin carbon-based layer that emits light when current flows through it.
- Tandem OLED: several light-emitting units stacked in series, joined by charge-generation layers, so one current produces more light.
- Host: the material that carries charge in a layer; here an electron-transporting host doped with lithium.
- Amorphous film: a solid with disordered, glass-like molecular packing rather than a regular crystal.
- Electron mobility and hopping: how easily electrons move, modeled as jumps between neighboring molecules.
- Machine learning, active learning: software that predicts molecular properties and chooses which new molecules to compute next.
- Machine-learning interatomic potential: a fast learned stand-in for quantum calculations of atomic forces, used here to build and relax films.
- Gap states: energy levels inside the band gap that can trap or shift charges. · level: research-level
- Matched keywords: molecule, molecular, interatomic potential

<details><summary>Original abstract</summary>

Tandem organic light-emitting diodes (OLEDs) achieve higher luminance at a given current density by stacking emitting units in series and linking them via charge generation junctions. The n-type charge-generation layer (n-CGL) injects electrons into one unit, and the p-type charge-generation layer (p-CGL) injects holes into the other. Molecular screening can guide the search for n-CGL hosts, but electron transport and lithium doping are governed by how the molecules pack and how lithium coordinates within the amorphous solid film. Here we develop a molecule-to-film framework that integrates active exploration of molecular space guided by machine learning (ML) with atomistic film modeling. Starting from 1,10-phenanthroline, we construct a chemical space of 1.2 million molecules. Our active exploration strategy expands the chemical space to 1.7 million by combining uncertainty-guided active learning (AL) with an active augmentation (AA) algorithm that generates new promising candidate molecules. By simulating pristine films of 40 candidates, we show that electron mobility tracks hopping-path connectivity, not molecular reorganization energy, and identify several that surpass established hosts in both molecular score and mobility. Using SevenNet-Nano, a universal machine-learning interatomic potential (uMLIP), we then generate lithium-doped amorphous films of host candidates. We find that the variety of host-lithium complexes broadens the distribution of gap states and that lithium binds more strongly when nitrogen atoms from neighboring hosts participate in its coordination, which can help prevent lithium migration and improve OLED stability. Our framework provides a more realistic basis for n-CGL host discovery by accounting for the amorphous film environment of tandem OLEDs.

</details>

### [Multi-objective molecular inverse design through weighted and autonomous preference optimization](https://arxiv.org/abs/2612.25761)
*Andrew Salij, Taylor A. Cole, Megan C. Davis et al.* · `physics.chem-ph` · arXiv:2612.25761v1 · relevance 0.23

- **In one sentence**: A generative molecular design method that uses weighted pairwise preferences in direct preference optimization to balance several molecular properties at once, with preference weights that can be adjusted automatically toward property targets during training.
- **In plain words**: Researchers want AI models that invent new molecules with several desired traits at once, such as being drug-like, binding carbon dioxide, or being suitable as energetic materials, without losing variety in the molecules produced. This paper describes a way to tell the model how much to prioritize each trait by weighting comparisons between candidate molecules during training. The authors report that these weights steer the properties of the generated molecules and help keep the molecules varied, and that the weights can also be adjusted automatically toward specified targets.
- **Why it matters**: Balancing competing properties is a central difficulty in designing molecules for drugs, materials and energy uses, so a tunable way to do this is worth following. The text does not give enough detail to judge how large the gains are or how it compares with existing methods, so its significance is still open.
- **Background needed**: - Generative molecular design: AI models that propose new molecules, often written as text strings (such as SMILES notation).
- Inverse design: starting from desired properties and working backward to a molecule that has them.
- Preference optimization (such as direct preference optimization, DPO): training a model by showing it pairs of outputs and which one is better, instead of giving it a numeric score.
- Multi-objective trade-off: improving one property can hurt another, so the design goals must be balanced.
- Molecular uniqueness: the share of generated molecules that are distinct from one another; a model that overfits to one goal may produce many near-duplicates.
- The abstract gives no numerical results, benchmarks or baselines, so specifics of performance cannot be assessed from it alone. · level: research-level
- Matched keywords: molecular

<details><summary>Original abstract</summary>

We introduce a framework for generative molecular inverse design that uses weighted preferences to balance competing properties. The weights control how molecular comparisons are combined for direct preference optimization, translating design priorities into a training signal. This allows the model to pursue several desired properties while limiting losses in one as another improves. We demonstrate that weighted preferences steer generated property distributions while mitigating the loss of molecular uniqueness associated with more restrictive objectives across drug-like molecules, carbon dioxide-binding compounds, and energetic materials systems. We further show that preference weights can be updated autonomously in response to specified property targets, allowing the balance between objectives to change during training. These results establish structured preference optimization as a powerful approach for translating multiobjective molecular design requirements into generative models and directing them to favor molecules with preferred combinations of properties.

</details>

## Biochemistry

### [Talin isoforms confer specificity in integrin-β subunit recognition and cellular function](https://www.biorxiv.org/content/10.64898/2026.12.13.773665v1)
*Wu, J.; Gao, T.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.13.773665 v1 · relevance 0.05

- **In one sentence**: Crystal-structure and biochemical study showing how talin-2's head domain recognizes the cytoplasmic tails of integrin β2, β3 and β7 through two distinct binding modes, with an isoform-specific serine (S392) contributing to β2 and β7 binding and to NK-cell killing.
- **In plain words**: Cells stick to and act on their surroundings using adhesion receptors called integrins, which must be switched on from the inside by a protein called talin. Talin comes in several versions (isoforms), and this paper asks how each version picks out the right integrin partner. The authors solved the 3D structures of talin-2's head bound to three integrin tails and found two different ways of binding, plus one specific amino acid that matters for the β2 and β7 partners.
- **Why it matters**: It gives a molecular explanation for why closely related talin versions can behave differently, and a functional test (NK-cell cytotoxicity) links one residue to immune-cell killing. The text does not establish clinical relevance, so its wider significance for immunology or adhesion disease is unclear.
- **Background needed**: - Integrins: cell-surface receptors made of α and β subunits; their cytoplasmic (inside-the-cell) tails must be activated to bind outside ligands.
- Talin: a large adaptor protein whose head domain binds integrin β tails to activate them; it exists in isoforms (talin-1, talin-2).
- Juxtamembrane and NPxY regions: short motifs in the β tail that talin contacts.
- Crystal structure: an atomic-resolution 3D model of how two proteins fit together.
- NK cells: immune cells that kill infected or abnormal cells, partly using β2 integrins.
- Isoform-specific residue: an amino acid (here S392, a serine) present in one talin version and used to tell versions apart. · level: research-level

<details><summary>Original abstract</summary>

Talin binding to integrin {beta} cytoplasmic tails is central to integrin activation, but the structural basis for selective recognition by talin isoforms remains unclear. Here, we report the first structure of an intact talin head bound to a complete integrin talin-binding segment containing both the juxtamembrane and NPxY regions. Structures of the talin-2 head domain (T2HD) bound to {beta}2, {beta}3, and {beta}7 reveal two distinct recognition modes. {beta}2 and {beta}7 share a Mode B conformation with closely positioned F2 and F3 domains, whereas {beta}3 adopts a distinct Mode A conformation. {beta}2 and {beta}7 form a conserved interaction with talin-2 S392, an isoform-specific residue at the integrin-binding interface. Biochemical analyses reveal distinct integrin-binding preferences of talin isoforms. NK-cell cytotoxicity assays demonstrate that talin-2 S392 contributes to {beta}2-dependent immune-cell function. Together, these findings establish a structural basis for talin isoform-specific integrin recognition and its functional significance. Integrin activation is essential for cell adhesion, migration, and immune function, yet how distinct talin isoforms selectively recognize integrin {beta} subunits remains poorly understood.

</details>

### [A suite of genetically encoded bidirectional manipulators of S-adenosylmethionine](https://www.biorxiv.org/content/10.64898/2026.12.11.773416v1)
*Dean, T. S.; Bi, S.; Wang, S. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.11.773416 v1 · relevance 0.05

- **In one sentence**: The paper reports two genetically encoded tools, SAMulator (raises intracellular S-adenosylmethionine) and SAMeater (lowers it), and characterizes their effects on methionine cycle flux, global methylation, and RNA abundance in mammalian cells.
- **In plain words**: SAM is a small molecule cells use as a universal "methyl donor," a chemical tag that gets attached to DNA, RNA, and proteins to switch their behavior. Researchers wanted a way to turn cellular SAM levels up or down on purpose, rather than relying on diet or drugs that act broadly. They built two genetic tools for this: one set that raises SAM levels (SAMulator) and one that lowers them (SAMeater). In mammalian cells, changing SAM levels shifted the flow through the methionine cycle and changed RNA abundance in a concentration-dependent way, while global methylation readouts changed little.
- **Why it matters**: Changes in SAM have been linked to stem cell pluripotency, lifespan, and liver health, but few tools can test directly whether SAM levels cause these effects. If the tools work as described, they could let researchers separate the role of SAM from other effects of metabolism. The text does not establish any clinical or therapeutic application.
- **Background needed**: - SAM (S-adenosylmethionine): a small molecule made in the methionine cycle and used by cells as the main donor of methyl groups.
- Methylation: adding a methyl group (CH3) to DNA, RNA, or proteins; this can change gene activity.
- Methionine cycle: the set of metabolic reactions that makes and recycles SAM; "flux" means how fast material moves through it.
- Genetically encoded tool: a sensor or control element built from genes a cell can express, so it can be introduced into living cells rather than added as a chemical.
- Control vs. manipulation: the paper compares engineered cells to control cells, and the reported changes are relative to that control.
- The abstract gives fold-changes (e.g., over 50-fold, 20-fold, over 10-fold, about half) but not the underlying measurement details, so the strength of these numbers cannot be judged from this text alone. · level: research-level

<details><summary>Original abstract</summary>

S-adenosylmethionine (SAM), is the universal methyl donor across all domains of life. SAM, synthesized in the methionine cycle, methylates a wide range of biomolecules to regulate diverse cellular processes, including gene expression, redox homeostasis, and cell fate decisions. Alterations in the levels of SAM have been linked to changes in stem cell pluripotency, organismal lifespan, and liver health. Despite the known role of SAM in metabolism, few tools exist that can mechanistically dissect the role of SAM in influencing cell function. To address this knowledge gap, we report the development of two novel genetically encoded tools, SAMulator and SAMeater, that enable precise bidirectional manipulation of SAM levels. We identified two SAMulators that increase intracellular SAM levels by more than 50-fold and 20-fold relative to control, and two SAMeaters that decrease intracellular SAM levels by more than 10-fold and by approximately half relative to control. In mammalian cells, we find that SAM manipulation precisely influences methionine cycle flux. We find limited impact on global readouts of methylation, but instead find SAM concentration-dependent changes in RNA abundance. Together, these findings establish SAMulator and SAMeater as effective tools for precise, intracellular SAM manipulation, enabling direct mechanistic investigation of how SAM levels influence cell function.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Interpretable determinants of protein thermostability in protein design and foundation models](https://www.biorxiv.org/content/10.64898/2026.12.11.773404v1)
*Hameedi, M. A.; Martinez, Z. A.; Schaus, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.11.773404 v1 · relevance 0.08

- **In one sentence**: Sparse autoencoders trained on latent representations of protein design and foundation models recover established thermostability determinants, and an assembled dictionary of these features competes with supervised models at flagging stabilizing residues.
- **In plain words**: Heat-tolerant proteins hold together because of specific patterns in their building blocks and shapes. Modern protein AI models seem to have learned these patterns internally, but the signals are mixed up with many unrelated features and are hard to read. This paper uses a tool that splits those internal signals into separate, human-readable pieces, and finds that several of them match known reasons proteins stay stable when hot.
- **Why it matters**: It offers a way to look inside protein AI models and check whether they have learned real biology, which matters for designing stable proteins. The text does not show how far the approach generalizes beyond the cases reported, so its broader usefulness remains unclear.
- **Background needed**: - Protein thermostability: how well a protein keeps its folded shape at high temperature.
- Thermophilic adaptation: the evolutionary changes that let organisms living in hot environments keep their proteins working.
- Latent representations: the internal numerical summaries a neural network builds from its input.
- Sparse autoencoder: a method that re-expresses a network's internal signals as a larger set of mostly-off features, so each feature ideally corresponds to one concept.
- Foundation model: a large model trained on broad data (here, protein sequences or structures) and then reused for specific tasks.
- Supervised learning model: a model trained on labelled examples, used here as the benchmark. · level: research-level

<details><summary>Original abstract</summary>

Protein thermostability is determined by favourable and unfavourable structural and sequence interactions. Protein machine-learning models have demonstrably learned these thermostabilizing interactions, as they can generate stable proteins. Such interactions may be superimposed with other, unrelated protein concepts within the latent representations of these models and are hard to directly interpret. In this work, we show that protein design and foundation model latent representations are predictive of thermophilic adaptation. Sparse Autoencoders trained on these latent representations discover interpretable, established thermostability determinants. A dictionary assembled from these thermostability determinants is competitive with state-of-the-art supervised learning models at identifying stabilizing residues within protein structures and sequences. This represents a novel method for identifying known thermostability determinants within proteins.

</details>

### [PyGAGE: A python package for generally applicable gene set enrichment](https://www.biorxiv.org/content/10.64898/2026.12.08.772017v1)
*Buchan, A.; Malik, S.; Figueroa, J. L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.08.772017 v1 · relevance 0.08

- **In one sentence**: PyGAGE is a pure-Python port of the R-based GAGE gene set enrichment method, offering pip installation, a command-line interface, a importable module, plotting tools, and support for several common differential-expression inputs.
- **In plain words**: Scientists often ask whether a group of related genes, such as those in one biological pathway, is more active in one group of samples than another, for example sick versus healthy. This software tool brings an established method for doing that test, originally written in the R programming language, into Python, which many researchers use for data work. The authors report that the Python version matches the original's results to machine precision and ranks gene sets identically on the datasets they tested.
- **Why it matters**: Making a widely cited enrichment method available in Python lets it run inside existing Python analysis pipelines without switching languages. The text is a software announcement and reports agreement with the R version on benchmarked data, but it gives no details on those benchmarks or on how it compares with other enrichment tools.
- **Background needed**: - Gene set enrichment analysis (GSEA): a statistical test asking whether a predefined set of genes (a pathway or ontology term) shows consistent changes between two conditions.
- GAGE: a published enrichment method, implemented in R, that is widely used for this test.
- Python vs. R: two programming languages popular in data science; a port means reimplementing the same method in the other language.
- Differential expression inputs: outputs from common tools (DESeq2, edgeR, limma) that measure how much each gene's activity changed between conditions.
- Pathway and ontology databases: KEGG, Gene Ontology, Reactome, and MSigDB, which list the gene sets tested.
- Machine precision: the limit of numerical accuracy in computer arithmetic; agreement to this level means the numbers are effectively identical.
- Command-line interface (CLI) and pip: a text-based way to run a program, and Python's standard package installer. · level: intermediate

<details><summary>Original abstract</summary>

Motivation Gene set enrichment analysis (GSEA) is a fundamental computational analysis across multiple disciplines (e.g., genomics and multi-omics). It statistically tests whether a set of genes, a pathway, or whether a gene ontology is significant between comparators (e.g., a disease). The original Generally Applicable Gene-set Enrichment (GAGE), an implementation in R, is one of the most cited and highly utilized tools for statistical gene-set comparisons. While R is still widely adopted, Python outnumbers global users for data science, bioinformatics, and computational biology. Thus, we present PyGAGE, a Python implementation of GAGE for GSEA, via a flexible access, easy install, via command-line interface (CLI), importable Python module, and graphical representations. Results PyGAGE provides a pure Python implementation of GAGE R that is flexible, easy to install, and reproduces to machine precision ([~]1 x 1015) across all output columns and returns identical gene-set rankings for benchmarked datasets. PyGAGE includes support for DESeq2, EdgeR, Limma, pre-ranked, AnnData, and raw matrix data inputs, and natively tables in a highly robust manner while retrieving gene sets from KEGG, Go, Reactome and MiSegDB for any organism. PyGAGE also provides in-house visualization tools and multi-threading for shared/HPC environments. The implementation of GAGE in Python will allow for a seamless integration of GAGE within Python workflows and pipelines. Availability and implementation PyGAGE is written in Python and is under a Creative Commons Attribution NonCommercial (CC-BY-NC-4.0) license. The source code for PyGAGE is freely available to academics at https://github.com/raw-lab/pygage. PyGAGE is compatible with Python3 on MacOSX and Linux operating systems. It installed easily with a single Python pip command: pip install pygage.

</details>

## Neuroscience

### [Population coding of sound at single-cell resolution in the living cochlea](https://www.biorxiv.org/content/10.64898/2026.12.09.772631v1)
*Presker, M. A.; Lin, S.; Molina, G. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.09.772631 v1 · relevance 0.10

- **In one sentence**: Two-photon calcium imaging in the intact, hearing cochlea of living animals resolves sound-evoked responses of individual inner hair cells, revealing their population tuning, level-dependent recruitment, and best-frequency shifts that match traveling-wave model predictions.
- **In plain words**: The ear's inner hair cells turn sound into electrical signals, and many of them respond to the same sound at once. This paper describes watching those cells one by one, in a living and still-hearing cochlea, using a microscope that detects calcium signals inside the cells. The authors report that each cell is sharply tuned to pitch, that louder sounds recruit more cells, and that the group still carries pitch information as volume changes.
- **Why it matters**: Hearing must keep fine pitch discrimination across a very wide range of loudness, and this work looks at that problem at the level of single sensory cells rather than averaged nerve signals. It may help link cochlear mechanics to how the brain later decodes sound, though the text alone does not show how far the findings generalize beyond the species and preparation used.
- **Background needed**: - The cochlea is the spiral, fluid-filled organ of the inner ear that sorts sound by frequency (pitch), with different places responding to different pitches (tonotopy).
- Inner hair cells are the main sensory receptors; they pass signals to the auditory nerve.
- Characteristic frequency: the pitch a cell or fiber responds to most sensitively. Best frequency: the pitch that gives the largest response at a given loudness; it can shift as loudness rises.
- Traveling-wave: the mechanical wave along the cochlea's membrane whose peak location depends on sound frequency and level.
- Two-photon calcium imaging: a laser microscope method that lights up cells when their calcium levels rise, used here as a proxy for activity.
- Population code: information carried jointly by many cells rather than by one. · level: research-level

<details><summary>Original abstract</summary>

Sensory systems rely on population coding to accurately represent complex external stimuli. A fundamental challenge for the auditory system is to preserve fine frequency discrimination across an extraordinary range of sound levels. This challenge begins in the cochlea, where a single acoustic stimulus engages multiple inner hair cells (IHCs), the primary sensory receptors of the auditory system, which have overlapping frequency selectivity and level-dependent responses. Yet how these responses are organized into a population code remains largely unknown because of the technical challenges of accessing the cochlea while preserving hearing function. Here, using two-photon calcium imaging in the intact, functional cochlea, we resolved sound-evoked population activity at single-cell resolution in vivo. Individual IHCs exhibited sharp, uniform frequency tuning comparable to auditory nerve population responses. Spatial mapping of these responses revealed cellular-scale tonotopy, with increasing sound level progressively recruiting a broader population of IHCs. Across IHCs, these responses exhibited a shared low-dimensional structure whose dominant variation followed cochlear tonotopy. Notably, with increasing sound level, responses preferentially plateaued near the characteristic frequency (frequency of greatest sensitivity) but often continued to increase at lower frequencies. This differential response growth produced systematic downward shifts in best frequency (frequency of maximal response) with increasing sound level, closely matching predictions from cochlear traveling-wave models. Despite these shifts, collective IHC activity patterns preserved frequency information across sound levels for stimuli, with decoding accuracy improving as more cells were included. By revealing how individual sensory receptor responses are organized into a population code in vivo, our work bridges a critical gap between cochlear mechanics and auditory neural coding.

</details>

### [Persistent spines mark dynamic neighborhoods during continual motor learning](https://www.biorxiv.org/content/10.64898/2026.12.13.748830v1)
*Adhikari, P.; Liu, T.-H.; Tsai, Z.-B. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.13.748830 v1 · relevance 0.10

- **In one sentence**: Longitudinal two-photon imaging of dendritic spines in mouse motor cortex during a two-stage joystick task compares how spines formed during an initial push-learning stage persist and cluster when mice either extend the push or learn an added inward turn.
- **In plain words**: Animals were trained to move a joystick along a path, first learning a straight push and then either lengthening it or adding a curved turn. The researchers tracked tiny connection points on nerve cells in the motor part of the brain over time with microscopy. They found that movements that looked most like the practiced path did not always give the best success, and that spines formed early on tended to persist and cluster near sites that were remodeled later.
- **Why it matters**: It links the physical turnover of synaptic connections on individual neurons to how an old skill is reshaped for a new goal, a question about how the brain builds on prior learning. The text does not establish how general these findings are beyond this task and mouse cohort, so the connection to broader learning mechanisms remains a hypothesis.
- **Background needed**: - Motor cortex: the brain region that plans and controls voluntary movement.
- Dendritic spines: small protrusions on nerve-cell branches where most excitatory connections (synapses) sit; their formation and loss are one proxy for learning-related rewiring.
- Two-photon imaging: a microscope method that images deep tissue in living animals, allowing the same spines to be followed across days.
- Longitudinal study: the same animals are measured repeatedly over time.
- Continual learning: acquiring a new variant of a skill without losing the old one.
- Persistence and clustering: whether early-formed spines stay put and whether later changes happen near them. · level: research-level

<details><summary>Original abstract</summary>

Continual motor learning often requires adapting a familiar action to a new goal. How connections established during prior learning shape subsequent plasticity remains unclear. We combined a two-stage joystick task with longitudinal two-photon imaging of dendritic spines in mouse primary motor cortex. Mice learned a straight push and then either extended it or added an inward turn. Both tasks doubled the prescribed path length. Movement similarity and task success were dissociated. Mice extending the push initially reproduced the practiced trajectory more closely yet achieved lower success rates than those learning the turn. Across mice, larger drops in successful-trial counts were associated with higher early spine formation rates. The search for new ways to obtain a familiar reward may therefore drive spine formation. A larger fraction of spines formed and stabilized during initial learning persisted through push extension than through turn learning. Pooling dendrites across tasks revealed that subsequent remodeling was concentrated near these earlier spine sites. During turn learning, new spines that persisted were also enriched nearby. These findings suggest that dendritic neighborhoods shaped by prior learning can incorporate new connections as familiar actions are adapted to new goals.

</details>

## Genetics and genomics

### [Survivorship bias in single-cell CRISPR perturbation studies](https://www.biorxiv.org/content/10.64898/2026.12.13.773773v1)
*Tran, T. H. L.; Nguyen, T. V.* · `genomics` · bioRxiv doi:10.64898/2026.12.13.773773 v1 · relevance 0.10

- **In one sentence**: In single-cell CRISPR interference screens of K562 and other cell lines, cells that lose essential genes are partly lost before profiling, so the measured transcriptional responses of essential genes are likely underestimated, and some dose-response "buffering" labels may reflect this selection.
- **In plain words**: Scientists use gene-silencing tools on many cells at once and then read out each cell's activity. The paper asks whether cells that lose a gene needed for survival die or stop dividing before they are collected, so the cells that get measured are a biased, sturdier group. The authors compared screens taken at day 6 and day 8 and found that responses for the most essential genes were weaker later, with the knockdown itself also weakening.
- **Why it matters**: This matters for anyone interpreting large single-cell perturbation datasets, since conclusions about how cells respond to essential genes or about buffering could be skewed by who survives. The text supports this as a measured caution about interpretation and suggests reporting cell depletion and a selection bound for each perturbation; its wider implications for the field are not assessed here.
- **Background needed**: - CRISPR interference (CRISPRi): a method that switches off a chosen gene by blocking its activity, without cutting DNA.
- Single-cell screen: many cells are each given a different perturbation, then each cell's gene activity is measured.
- Essential gene: a gene a cell needs to grow or survive; knocking it down can kill cells or slow division.
- Knockdown: the reduction in how much a gene is expressed after silencing; reported here as a percentage.
- Survivorship bias: conclusions drawn only from items that made it through a process, while those lost are invisible.
- Buffering: a cell's ability to compensate for a perturbation so that its output changes less than expected; here, labels from dose-response methods.
- Trimming bound: an estimate of how much of an observed effect could be explained by which cells were selectively kept. · level: research-level

<details><summary>Original abstract</summary>

Background: Single-cell CRISPR interference screens profile cells several days after a gene has been silenced. When the target gene is required for growth, cells with the most complete knockdown divide less or die before capture. This study aimed to measure this survivorship bias and to bound its contribution to the reported responses of essential genes. Results: In K562 cells screened with identical guides at day 6 and day 8, the downstream transcriptional response of the most essential quartile of genes at day 8 was 0.68 times its day 6 magnitude (95% confidence interval 0.64 to 0.74), compared with 0.91 for the least essential quartile. Their on-target knockdown fell from 76% to 63%, and a timecourse harvested on a single day reproduced this weakening in surviving cells. A trimming bound showed that, for the most essential genes, selective survival alone could explain a median of 13% to 99% of the transcriptional shift in five of seven screens across six cell lines, compared with 0% for non-essential genes. Genes labelled buffered by three dose-response methods showed a larger decrease in on-target knockdown between timepoints than other genes with the same essentiality. In a 24-hour drug atlas, cell numbers did not track independent viability measurements. Conclusions: Because single-cell CRISPR interference screens profile the cells that survive, they underestimate the downstream transcriptional responses of essential genes, and part of the dose-response labels assigned to these genes can reflect selection. Reporting cell depletion and a selection bound for each perturbation would separate response from selection.

</details>

### [Decoding B-Cell Malignancy Susceptibility Through Integrative 3D Epigenomics](https://www.biorxiv.org/content/10.64898/2026.12.12.773537v1)
*Lopez-Marti, P.; Robert-Finestra, T.; Medvedeva, G. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.12.773537 v1 · relevance 0.10

- **In one sentence**: Integrates a 3D gene-regulatory map of human B-cell development with GWAS of seven B-cell malignancies using the epiCOGS framework to fine-map causal noncoding variants and prioritize target genes, including new candidates for pediatric B-ALL at the ERG locus.
- **In plain words**: Inherited genetic changes that raise the risk of blood cancers that start in B cells, a type of immune cell, mostly sit in non-coding stretches of DNA rather than in genes themselves. The authors combined a map of how DNA folds and which regions are switched on as B cells mature with large genetic association studies of seven such cancers, to narrow down which variants are likely causal and which genes they affect. They report finding more high-confidence candidate variants than standard methods, and suggest that many of these variants often act on genes far away along the DNA, not simply the nearest one.
- **Why it matters**: Pinpointing which variants and genes drive inherited cancer risk could help with future risk assessment and drug targeting, and the paper names specific candidate genes (such as ETS2, PSMG1 and HMGN1) for pediatric B-ALL. The text does not show clinical use yet; the authors only describe their work as a foundation for translation, and the candidate genes would need further validation.
- **Background needed**: - B-cell malignancies: cancers of B lymphocytes, a white blood cell type that makes antibodies, including leukemias and lymphomas.
- GWAS (genome-wide association study): scans many people's genomes to find DNA variants linked to a disease.
- Fine-mapping: statistical narrowing of a risk region to the most likely causal variant(s).
- Non-coding DNA: the large majority of DNA that does not directly encode proteins; it often controls when and where genes are switched on.
- Enhancer: a DNA region that boosts gene activity; "active" enhancers are those switched on in a given cell type.
- 3D epigenomics: how DNA folds in the nucleus to bring enhancers into contact with distant genes, and chemical marks that regulate activity without changing the DNA sequence.
- Variant-to-gene distance: how far a risk variant sits from the gene it affects; here the mean was 187 kb.
- Pediatric B-ALL: acute lymphoblastic leukemia of B-cell origin in children. · level: research-level

<details><summary>Original abstract</summary>

Inherited risk for B-cell malignancies (BCM) maps largely to noncoding regions, yet causal variants, target genes and developmental contexts remain poorly understood. Here, we integrated a gene-regulatory roadmap of human B-cell differentiation with genome-wide association studies of seven BCM using epiCOGS, a framework we developed for functional fine-mapping and gene prioritization. Compared with standard fine-mapping, our approach identified 1.4-fold more high-confidence candidate variants, refined credible sets, and prioritized novel variants that were subsequently functionally validated. Candidate causal variants were highly enriched in active enhancers at the normal cellular counterparts, but also showed unexpected enrichment at earlier B-cell differentiation stages. We prioritized 840 protein-coding genes, including 89 druggable ones, with a mean variant-to-gene distance of 187 kb, revealing challenges of proximity-based assignment. Across BCM, independent candidate causal variants and regulatory mechanisms converged on shared target genes, uncovering cross-disease convergence beyond variant-level pleiotropy. Finally, intronic variants at the ERG locus implicated ETS2, PSMG1, and HMGN1 as new candidate pediatric B-ALL susceptibility genes. Together, these findings illuminate the complex genetic architecture underlying BCM susceptibility and provide a foundation for its clinical translation.

</details>

## Cell and molecular biology

### [A combinatorial code for Cajal-Retzius cell specification in human cerebral organoids](https://www.biorxiv.org/content/10.64898/2026.12.13.773689v1)
*Ramis-Bravo, E.; Salmon, I.; Sgualdino, F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.13.773689 v1 · relevance 0.14

- **In one sentence**: Using immunostaining and single-cell RNA sequencing, this preprint maps Cajal-Retzius cell heterogeneity in human cerebral organoids and compares it with human fetal brain and organoid reference atlases, reporting a progenitor state and three subpopulations marked by TP73, MEIS2, PBX3 and NFIX.
- **In plain words**: Cajal-Retzius cells are an early-born type of brain cell that helps organize the developing cerebral cortex, but they have been hard to pin down in humans and are often mislabeled in reference datasets. The authors grew miniature human brain tissue (organoids), looked at the cells with staining and gene-activity profiling, and found a previously unreported progenitor-like state and three distinct subgroups. They then report finding similar cells and similar subgroups in human fetal brain and organoid atlases.
- **Why it matters**: Clearer cell identities in human tissue matter for studying how the cortex forms, and the paper argues that organoids reproduce key features of these cells. The text does not show whether these subgroups have distinct functions, so the link to cortical disease or function remains a possibility rather than a finding.
- **Background needed**: - Cerebral organoids: lab-grown, 3D clusters of human brain-like tissue made from stem cells.
- Cajal-Retzius (CR) cells: among the first neurons born in the developing cortex; they help guide how cortical layers form.
- Single-cell RNA sequencing (scRNAseq): measures which genes are active in each individual cell, used to group cells into types.
- Transcription factors (TP73, MEIS2, PBX3, NFIX): proteins that switch sets of genes on or off; here they serve as markers that distinguish cell subgroups.
- Reference atlases: large public datasets of cell profiles used to label cells in new experiments; mislabeling here is the problem the paper addresses.
- Progenitor: a cell that can divide and give rise to other cell types. · level: research-level

<details><summary>Original abstract</summary>

Cajal Retzius (CR) cells are one of the earliest born neurons during brain development and serve as key regulators of cortical organization. However, CR cell heterogeneity remains poorly characterized in humans, and their identity has remained ambiguous. Notably, this population is often misannotated in reference transcriptomic datasets. Here, we used immunohistochemistry and scRNAseq analysis to identify a CR population in human cerebral organoids and resolve CR population heterogeneity. We identify a previously unreported progenitor state in humans and three subpopulations distinguished by TP73, MEIS2, PBX3 and NFIX expression. We identify this CR cell population across human fetal brain and cerebral organoid atlases, where it shows strong transcriptional similarity to our identified CR cells and where similar CR subpopulation heterogeneity is resolved. Our results demonstrate that cerebral organoids recapitulate key features of human CR cells, including marker expression, heterogeneity, and transcriptional identity. Together, these results provide a comprehensive framework for studying human CR cells and their role in cortical development.

</details>

### [Comparing neural and mesenchymal stem cell-derived extracellular vesicles as a cell-free therapy for Alzheimer's disease](https://www.biorxiv.org/content/10.64898/2026.12.15.773975v1)
*Phelps, J.; Kalantarnia, F.; Orr, A. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.15.773975 v1 · relevance 0.14

- **In one sentence**: This study compares extracellular vesicles (EVs) from iPSC-derived mesenchymal stromal cells and neural stem cells, both made from the same iPSC line, for their protein content and effects on cell models of Alzheimer's disease.
- **In plain words**: Researchers are exploring tiny bubble-like packets that cells release, called extracellular vesicles, as a possible treatment for Alzheimer's disease without using whole living cells. This study made these packets from two kinds of stem-cell-derived cells and compared them. The two types had similar particle counts but differed in protein content and makeup, and each affected laboratory models of Alzheimer's-related damage in different, partly overlapping ways.
- **Why it matters**: It suggests that the source of these vesicles changes what they do, which matters for choosing a cell-free therapy for Alzheimer's. The text reports only laboratory cell experiments, so any link to real treatment in people is still unknown.
- **Background needed**: - Extracellular vesicles (EVs): small membrane-wrapped particles that cells release, carrying proteins and other molecules between cells.
- Induced pluripotent stem cells (iPSCs): adult cells reprogrammed to an early, flexible state, which can then be coaxed into other cell types.
- Mesenchymal stromal cells (MSCs) and neural stem cells (NSCs): two stem-cell types, the first supportive and connective-tissue-like, the second able to form brain cells.
- Alzheimer's disease models: here, lab-grown brain endothelial cells (lining blood vessels) and astrocytes (support cells in the brain), carrying a PSEN2 gene mutation linked to Alzheimer's.
- Amyloid-beta oligomers: small clumps of the protein linked to Alzheimer's damage. Lipopolysaccharide is a bacterial molecule used to trigger inflammation in the lab.
- Tight-junction proteins (Occludin, Claudin-5): proteins that seal the gaps between blood-vessel cells.
- Methods named: nanoparticle tracking, electron microscopy, multiplex protein assays, and mass spectrometry. · level: research-level

<details><summary>Original abstract</summary>

Stem cell-derived extracellular vesicles (EVs) are being investigated as potential cell-free therapeutics for Alzheimer's disease (AD). However, studies outlining the differences between EVs from distinct stem cell sources remain limited. This study compared EV-enriched fractions from human induced pluripotent stem cell (hiPSC)-derived mesenchymal stromal cells (MSCs) and neural stem cells (NSCs) generated from the same hiPSC line. EV fractions were characterized by nanoparticle tracking analysis, transmission electron microscopy, multiplex protein analysis, and mass spectrometry. EV fractions from the two sources had similar particle concentrations but differed in total protein content, recovery of EV-associated proteins, and protein composition. Their effects were evaluated in two hiPSC-derived PSEN2-mutant AD models: brain endothelial cells exposed to lipopolysaccharide and astrocytes exposed to amyloid-{beta} oligomers. Both modulated selected cellular responses. In brain endothelial cells, both EV fractions increased Occludin expression and reduced membrane damage, while only NSC-EV fractions increased Claudin-5. In astrocytes, both altered A{beta}-associated morphological responses, whereas only MSC-EV fractions significantly reduced oxidative nucleic acid damage. These findings demonstrate that parental cell source influences EV characteristics and biological effects, with potentially complementary functions, supporting further evaluation of both sources for AD therapeutic development.

</details>

## Immunology and microbiology

### [An antibacterial drug sustains antiviral immune responses through Tlr3 signaling](https://www.biorxiv.org/content/10.64898/2026.12.15.774343v1)
*Young, H. J.; Hubbard, N. W.; Bressler, N. M. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.15.774343 v1 · relevance 0.13

- **In one sentence**: A zebrafish reporter screen of a drug library identifies dequalinium chloride, an antibacterial compound, which prolongs interferon-stimulated antiviral gene expression in larvae via a TLR3–TRIF–TBK1 pathway and appears to involve release of mitochondrial double-stranded RNA.
- **In plain words**: Researchers wanted to find drugs that boost the body's antiviral defenses, and tested many compounds in live zebrafish larvae rather than only in cell cultures. They found that dequalinium chloride, an existing antibacterial drug, kept antiviral immune genes switched on for about three days, while common immune triggers faded within roughly 12 hours. Treated larvae also had lower levels of a zebrafish picornavirus.
- **Why it matters**: It shows that screening drugs in a whole living animal can reveal effects that cell-culture screens might miss, and it proposes an unexpected link between an antibacterial drug and mitochondrial signals that drive antiviral responses. The text does not establish whether this would translate to mammals or humans, so that remains an open question.
- **Background needed**: - Interferons are signaling proteins that alert cells to viruses and switch on "interferon-stimulated genes" that resist infection.
- Zebrafish larvae are transparent and were engineered to glow green (GFP) when interferon signaling is active, so drug effects can be seen in the whole animal.
- Toll-like receptor 3 (TLR3) and the adaptor TRIF are sensors and relay proteins that detect viral-like RNA and trigger interferon production; TBK1 is a kinase in that relay.
- JAK-STAT is the chain of signaling steps cells use to respond to interferons.
- Mitochondria contain their own DNA and RNA; when cells are damaged, these can leak out and be mistaken for viral material by immune sensors.
- Picornaviruses are a family of small RNA viruses that includes many human pathogens such as poliovirus and rhinoviruses.
- The text is an abstract-level summary; methods, doses, and effect sizes are not given here. · level: research-level

<details><summary>Original abstract</summary>

High throughput drug screens play a vital role for discovering immune modulatory compounds but are typically performed in cultured cells that lack the complexity of whole animals. To better capture the complexity of infection biology with mucosal barriers, diverse cell types, and immune effectors in high-throughput screens of small molecules, we engineered zebrafish to express GFP in response to interferon signaling. Our screen of the Prestwick Chemical Library identified the quaternary ammonium cation, dequalinium chloride (DEQ) as a potent activator of systemic immunity as judged by extensive GFP signal in various tissues. Larvae treated with DEQ sustained elevated levels of interferon stimulated gene expression for three days following treatment, in contrast to the stimulation of pattern recognition receptors with known agonists that induce transcriptional responses that resolve around 12 hours. Pre-treatment with DEQ reduces zebrafish picornavirus 1 levels in larval zebrafish through canonical Janus Kinase - Signal Transducers and Activation of Transcription (JAK-STAT) signaling. The interferon response induced by DEQ depends on toll-like receptor 3 (TLR3), TIR domain-containing adaptor-inducing interferon-{beta} (Trif), and Tank binding kinase (Tbk) 1. Muted immune responses in cells lacking mitochondrial nucleic acids suggest that DEQ induces release of mitochondrial double-stranded RNA from damaged cells following DEQ treatment. These results highlight the value of organism-based drug screens and suggest an intriguing link between antibacterial compounds and mitochondrial based immune responses for extended courses of antiviral immune stimulation.

</details>

### [A scalable cell line-derived MVA vaccine induces robust immunogenicity and confers protection against monkeypox virus in preclinical models](https://www.biorxiv.org/content/10.64898/2026.12.16.773191v1)
*Spring-Guisti, C.; Makhlouf, H.; Marchand, J.-B. et al.* · `immunology` · bioRxiv doi:10.64898/2026.12.16.773191 v1 · relevance 0.12

- **In one sentence**: Preclinical study comparing an MVA vaccine made in a continuous avian cell line (TG-MVA_CL) with the same vaccine made in primary chicken embryo fibroblasts and with licensed MVA-BN, testing immunogenicity, protection against clade Ia monkeypox virus in mice and non-human primates, and safety.
- **In plain words**: Mpox has returned as a recurring public health threat, and smallpox vaccine stockpiles remain a concern. This study asks whether a vaccine based on the modified vaccinia Ankara virus can be grown in a continuous cell line, which would be easier to scale up than the chicken-embryo cells traditionally used. The authors report that the cell-line version produced immune responses, protection, and safety comparable to the chicken-cell version and to the licensed MVA-BN vaccine, in mice and monkeys.
- **Why it matters**: Vaccine manufacturing capacity limits how quickly doses can reach people during outbreaks, so a production method that is scalable and cost-effective could matter for mpox and smallpox preparedness. The text reports comparability between production methods in animal models only; it does not show human results, so the practical impact remains to be tested in clinical trials.
- **Background needed**: - Mpox (monkeypox) is a viral disease related to smallpox; clade Ia is one of its more severe lineages.
- MVA (modified vaccinia Ankara) is a weakened, non-replicating relative of the vaccinia virus used as a vaccine platform; MVA-BN is a licensed version.
- Vaccines are grown in host cells; traditional MVA uses primary chicken embryo fibroblasts, which are hard to scale. A continuous cell line (AGE1.CR.pIX) can be grown indefinitely in culture.
- Neutralizing antibodies block viral entry; T-cell responses help clear infected cells. Both are measured as markers of vaccine immunogenicity.
- Preclinical models: BALB/c and CAST/Ei mice, and non-human primates (NHP), used before human trials.
- Comparability claims rest on animal data; manufacturing equivalence and human safety need separate evidence. · level: research-level

<details><summary>Original abstract</summary>

The resurgence of mpox as a recurring public health threat and the persistent biodefence needs related to smallpox highlight the importance of scalable and cost-effective manufacturing platforms for vaccines against orthopoxviruses. Here, we evaluated TG-MVA_CL, a Modified Vaccinia Ankara (MVA) vaccine produced using the continuous avian AGE1.CR.pIX cell line, and compared its immunogenicity, efficacy, and safety with a conventional chicken embryo fibroblast (CEF) -produced counterpart (TG-MVA_CEF) and the licensed MVA-BN vaccine in preclinical models. In BALB/c mice all three vaccines developed similar levels of vaccinia virus (VACV)-specific neutralizing antibodies (Nab) and T-cells response. The vaccines induced comparable protection against a highly pathogenic monkeypox virus (MPXV) clade Ia in lethal challenge models in CAST/Ei mice and non-human primates (NHP). In NHP, all vaccinated animals exhibited markedly attenuated systemic viral burden in blood, a reduced number of lesions and developed broad and comparable vaccine-induced neutralizing and binding antibody responses against VACV and MPXV antigens as well as cellular immune response. Safety assessments, including clinical observations, local reactogenicity, hematology, and serum biochemistry, demonstrated a favorable and comparable safety profile across the three MVA-based vaccines, regardless of the manufacturing platform. Collectively, these findings demonstrate that transition of TG-MVA manufacturing to the AGE1.CR.pIX cell line preserves the immunogenicity, protective efficacy, and safety profile of the vaccine while providing a scalable production platform to support future mpox and smallpox preparedness.

</details>

## Cancer biology

### [Metastatic-state dependence on the NONO RNA-binding protein regulon drives metastatic angiogenesis in breast cancer](https://www.biorxiv.org/content/10.64898/2026.12.14.773800v1)
*Pinzaru, A. M.; Reinehr, A. M.; Santhanam, B. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.14.773800 v1 · relevance 0.08

- **In one sentence**: In a breast cancer progression model, the RNA-binding protein NONO was found to be required more by highly metastatic cells than by poorly metastatic isogenic counterparts, where it drives IGFBP2 and VEGFA expression and supports metastatic angiogenesis and outgrowth.
- **In plain words**: Cancer that spreads to distant organs is driven by a small group of cells that switch on special sets of genes. This paper looks at a protein, NONO, that helps control which genes get read into messages, and finds that the most aggressive cancer cells depend on it more than milder ones do. In the study, removing NONO reduced spread more strongly in the aggressive cells, and NONO was linked to genes that help form new blood vessels.
- **Why it matters**: Spread to other organs is the most lethal stage of breast cancer, so a protein whose loss hits only the most metastatic cells could point toward more targeted treatments. The text does not show whether this holds in patients or whether NONO is a practical drug target, so these remain open questions.
- **Background needed**: - RNA-binding proteins: cell proteins that control how genetic messages (RNA) are processed, stored, or translated, rather than being genes themselves.
- Metastasis: the spread of cancer from its original site to distant organs.
- CRISPR screen: a method that switches off many genes one by one in cells to see which ones matter for a given outcome; a pooled in vivo version runs this inside living animals.
- Isogenic cells: genetically matched cell lines that differ mainly in the trait being studied, here their metastatic ability.
- Angiogenesis: formation of new blood vessels, which tumors use to feed growth; VEGFA is a signal protein that promotes it.
- IGFBP2: a secreted protein linked in the text to the same program as VEGFA.
- Regulon: a set of genes controlled together by one regulator.
- The abstract is a summary; the full text (sample sizes, statistics, and methods) was not provided, so the strength of the evidence cannot be judged here.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

During cancer progression, rare cancer subpopulations acquire extreme transcriptional states enabling successive stages of metastasis. We hypothesized that as cancer cells traverse distinct microenvironmental niches, they become selectively dependent on post-transcriptional regulators for establishing expression programs that overcome stage-specific pressures. We identified gene modules regulated by specific RNA-binding proteins (RBPs) whose presence in tumor data associated with reduced breast cancer patient survival and performed in vivo pooled CRISPR screens targeting human RBPs in a breast cancer progression model. Integrating experimental and computational findings identified NONO as an RBP on which highly metastatic cells develop a state-dependent reliance. NONO depletion suppressed metastasis more effectively in highly metastatic cells than in isogenic poorly metastatic counterparts. NONO drove IGFBP2 and VEGFA expression, enhanced metastatic angiogenesis, and promoted metastatic outgrowth of disseminated cells. Such metastasis-specific regulons create emergent vulnerabilities in advanced disease, offering therapeutic precision against the most lethal phase of cancer.

</details>

### [Pan-lung cancer analysis using guided multi-omics factor analysis reveals cross-histology and within histology heterogeneity](https://www.biorxiv.org/content/10.64898/2026.12.10.772814v1)
*Amerifar, S.; Moslehi, Z.; Bogatyrova, O. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.10.772814 v1 · relevance 0.05

- **In one sentence**: A multi-omics factor analysis of genomic and transcriptomic profiles from 3,353 lung adenocarcinoma, squamous cell, and small cell lung cancer patients, guided by gene sets, identifies cross-histology molecular programs linked to survival, with an independent cohort of 1,226 patients used for evaluation.
- **In plain words**: Lung cancers are traditionally sorted by how they look under a microscope, but tumors of the same type can differ a lot at the molecular level. This study took tumor genetic and gene-activity data from thousands of patients and grouped them by shared molecular "programs" that cut across those microscope categories. Two programs stood out: one linked to fast-growing, immune-quiet tumors with shorter survival, and one linked to immune structures resembling tertiary lymphoid structures (organized clusters of immune cells) with longer survival.
- **Why it matters**: The authors argue that molecular grouping could complement histology (the microscope-based classification) for judging prognosis, and that both programs held up after accounting for clinical factors and treatment and replicated in a separate cohort. The text does not show whether these programs would change treatment decisions, so their clinical use remains to be tested.
- **Background needed**: - Histology: classification of tumors by microscopic appearance; the main way lung cancer is currently categorized.
- Lung adenocarcinoma, squamous cell carcinoma, and small cell lung cancer are the three histologies studied.
- Multi-omics: combining several kinds of molecular measurements (here genomic mutations and transcriptomic gene activity) in the same patients.
- Factor analysis: a statistical method that finds hidden shared patterns (factors or programs) across many measurements.
- Neuroendocrine-high program: a pattern of nerve-like cell features and high cell division, typical of small cell tumors.
- Tertiary lymphoid structure: an organized cluster of immune cells that can form inside or near a tumor.
- Prognostic: associated with expected outcome (survival); association does not by itself show a cause.
- Independent cohort: a separate group of patients used to check whether findings hold up. · level: research-level

<details><summary>Original abstract</summary>

Histological classification guides lung cancer diagnosis and treatment but does not fully capture molecular heterogeneity within and across histologies. We analyzed genomic and transcriptomic tumor profiles alongside real-world clinical, treatment, and survival data from 3,353 patients with lung adenocarcinoma, squamous cell carcinoma, or small cell lung cancer, with independent evaluation in 1,226 additional patients. Gene-set-guided multi-omics factor analysis identified biological programs shared across histologies while resolving heterogeneity within them. A neuroendocrine-high program, marked by high proliferation and an immune-cold microenvironment, encompassed nearly all small cell tumors but extended into subsets of the other histologies, and was associated with shorter survival. Conversely, a tertiary-lymphoid-structure-like immune program was associated with longer survival across all three histologies. Both remained prognostic after adjustment for clinical characteristics, immune composition, and treatment, and both were reproduced in the independent cohort. These findings identify clinically relevant molecular programs that cross histological boundaries and support molecular stratification as a complement to histology.

</details>

## Ecology and evolution

### [Unveiling the impact of sociality on the evolution of longevity](https://www.biorxiv.org/content/10.64898/2026.12.16.774503v1)
*Lin, S.; Pen, I.; Korb, J.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.16.774503 v1 · relevance 0.10

- **In one sentence**: A simulation study showing that, in social species with helper altruists, extrinsic (age-independent) mortality of altruists can favour longer reproductive lifespans through indirect fitness effects among relatives, depending on whether altruists can reproduce.
- **In plain words**: Animals that live in cooperative groups, such as naked mole rats and some insects, often live unusually long lives, but the reason is not well understood. The authors built computer simulations of social groups in which some individuals help raise others' young, varying whether these helpers can ever reproduce themselves and how likely they are to die from outside causes. They found that when helpers could reproduce, a high chance of outside death among helpers was linked to the evolution of longer lives for the breeding individuals.
- **Why it matters**: The result is counterintuitive, since high outside mortality would normally be expected to select against long life, and it suggests that social structure must be included when explaining longevity. The text reports that the model's results match life-history data from social species, though this is a modelling study and its scope beyond these comparisons is not described in the text.
- **Background needed**: - Lifespan evolution: natural selection tends to favour longer life only when dying young is costly in terms of passing on genes.
- Extrinsic mortality: deaths from outside causes such as predators or accidents, not from aging.
- Altruism here means helping others at a cost to oneself.
- Indirect fitness: genetic success gained by helping relatives reproduce, alongside one's own offspring.
- Totipotent, pluripotent, sterile: helpers that could fully, partly, or never become breeders.
- Diploid social insects: insects with two sets of chromosomes, such as bees and ants, in colonies with helper workers.
- Naked mole rats: long-lived, highly social rodents with breeding queens and non-breeding helpers. · level: research-level

<details><summary>Original abstract</summary>

Sociality seems to extend lifespan. Why it does, is not well understood. We studied how the degree of sociality, in interaction with age-independent extrinsic mortality, affects lifespan evolution. We simulated three social scenarios emulating natural systems with differing degrees of helper altruisms. The altruists varied in their reproductive potential, being totipotent, pluripotent or sterile, reflecting full, partial or no chances of altruists to become reproductives. Both reproductive potential and extrinsic mortality of altruists impacted the evolution of extended lifespan in reproductives. When altruists were sterile, reproductives lived over 10 times longer than altruists, and extrinsic mortality had little impact. In contrast, when altruists were non-sterile (pluri- or totipotent) and can reproduce within the natal nest, high extrinsic mortality among altruists fostered the evolution of long lifespans of reproductives. This seemingly contradictory result that high extrinsic mortality favours long lifespan is caused by indirect fitness effects between related altruists and reproductives. Our model results align well with life history data from social species, including the long lifespan of naked mole rats and variation of longevity in diploid social insects, showing that indirect fitness effects together with extrinsic mortality must be considered to understand the evolution of longevity in social organisms.

</details>

### [Haplotype network-based clustering uncovers spatially structured Arcellinida assemblages beyond hydrographic boundaries](https://www.biorxiv.org/content/10.64898/2026.12.13.773681v1)
*Soler-Zamora, C.; Martinez-Rios, M.; ElKhouri-Vidarte, N. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.13.773681 v1 · relevance 0.08

- **In one sentence**: A metabarcoding survey of testate amoebae (Arcellinida) across 126 freshwater sites in the Guadiana and Segura catchments of southern Spain uses haplotype-network clustering to test how dispersal limits and environmental filters shape community structure.
- **In plain words**: This study looks at tiny single-celled organisms that live in freshwater sediment, and asks why different ponds and streams host different communities. The researchers collected 351 sediment samples from 126 places in two river systems in southern Spain and read their DNA to identify the organisms. They found that communities differed mainly because different species were present at different sites, rather than because species-poor sites were subsets of richer ones, and that genetic groupings spread across both river systems, while environmental factors had modest effects.
- **Why it matters**: It offers a concrete way to link genetic relationships among organisms to where they are found, which bears on the long-standing question of whether dispersal or local conditions matter more for microbes. The text itself does not establish how general these patterns are beyond this region and group.
- **Background needed**: - Arcellinida: a group of shelled amoeba-like protists (single-celled eukaryotes) found in soil and freshwater.
- Metabarcoding: identifying many species at once by sequencing a standard DNA region from environmental samples such as sediment.
- COI: a mitochondrial gene commonly used as a DNA barcode to tell species and lineages apart.
- Haplotype: a distinct variant of a DNA sequence; haplotype networks show how closely related these variants are.
- Beta diversity / turnover vs nestedness: turnover means sites differ by swapping species; nestedness means poorer sites hold subsets of richer ones. The beta-SIM value above 0.98 indicates turnover dominates.
- Dispersal limitation: organisms cannot easily reach distant places. Environmental filtering: local conditions select which species can persist.
- Catchment: the land area draining into one river system. · level: research-level

<details><summary>Original abstract</summary>

Understanding the relative importance of dispersal limitation and environmental filtering in shaping microbial biodiversity remains a central question in biogeography. Here, we investigated diversity, community composition and spatial connectivity networks of Arcellinida across 351 sediment samples from 126 freshwater localities distributed throughout the Guadiana and Segura catchments (southern Spain). Diversity was characterized using an eDNA metabarcoding approach targeting the mitochondrial COI marker, and network-based analyses were used to translates haplotype relationships into locality-level measures of genetic connectivity. Community differentiation was overwhelmingly driven by species turnover rather than nestedness ({beta}SIM > 0.98), indicating that differences among localities arose primarily through species replacement. Although community composition differed significantly between catchments, catchment identity explained only a small proportion of variation. In contrast, haplotype network-based clustering revealed significant spatial genetic structure, with several clusters exhibiting spatial autocorrelation while extending across both catchments. Environmental variables, particularly growing season length, forest cover and livestock pressure, were significantly associated with community composition, although their effects were generally modest. Overall, our results indicate that Arcellinida biogeography is shaped by the joint action of environmental filtering, but also by dispersal limitation and historical contingency. Integrating network-based clustering and community analyses provides new insights into the processes underlying microbial biodiversity patterns in Mediterranean freshwater ecosystems.

</details>

## Plant biology

### [Expanding the RHT1 allelic series provides tailored dwarfing variation for wheat improvement](https://www.biorxiv.org/content/10.64898/2026.12.09.772550v1)
*Thomas, S. G.; Rafter, M.; Alarcon-Reverte, R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772550 v1 · relevance 0.05

- **In one sentence**: The paper expands the RHT1 (DELLA) allelic series in wheat, combining natural, chemically induced and base-edited variants across all three homoeologues, and tests ten alternative Rht-D1 alleles in four elite backgrounds for plant height and agronomic traits.
- **In plain words**: Modern wheat is kept short so it does not fall over, mainly by two old "dwarfing" gene versions from the Green Revolution. These versions also carry side effects, so breeders want more options. This study built a wider set of wheat gene variants, some found in nature, some created by chemical mutagenesis, and some made with precise gene editing, and measured how tall each made the plant.
- **Why it matters**: The work offers a graded range of height-reducing options rather than only the two standard ones, which may help breeders balance shorter stature against yield and other traits. The text reports height and agronomic differences between alleles and backgrounds, but it does not show that any variant performs better in the field, so practical value remains to be tested.
- **Background needed**: - Wheat has three copies (homoeologues) of each gene, labelled A, B and D; RHT1 genes are on the B and D genomes here, with A also covered.
- RHT1 encodes a DELLA protein, a brake on plant growth; mutations that weaken it give shorter plants.
- Rht-B1b and Rht-D1b are the classic Green Revolution semi-dwarfing alleles (an allele is a variant form of a gene).
- Pleiotropic effects means one gene change affects several traits at once.
- Chemical mutagenesis randomly induces mutations; base editing changes single DNA letters at a chosen site.
- A GRAS domain is a protein region that partners with DELLA; amino acid substitutions and premature stop codons are types of protein-altering changes.
- Introgression means moving a gene into another breeding line by crossing and selection. · level: research-level

<details><summary>Original abstract</summary>

The Green Revolution semi-dwarfing alleles Rht-B1b and Rht-D1b are widely deployed in modern wheat breeding, but their pleiotropic effects and limited flexibility in controlling plant height highlight the value of alternative dwarfing variants. In the current study, we expanded the RHT1 allelic series through the identification, development and characterisation of natural, chemically induced and genome-edited variants. We identified previously unexploited amino acid substitutions and premature stop codons affecting the N-terminal DELLA domain and distinct regions of the C-terminal GRAS domain across all three RHT1 homoeologues, producing a broad range of plant height phenotypes. We demonstrated the feasibility of using targeted base editing to complement chemical mutagenesis and further expand functional variation at the RHT1 loci. To evaluate their breeding potential, we introgressed ten alternative Rht-D1 alleles into four elite wheat backgrounds, revealing variation in plant height and agronomic performance between alleles and genetic backgrounds, providing a basis for selecting alternative dwarfing variants. Together, these materials provide a diverse, genetically defined resource for investigating DELLA-mediated growth regulation and expanding the range of dwarfing alleles available for wheat improvement.

</details>

### [Development of KASP markers for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover (Trifolium pratense L.)](https://www.biorxiv.org/content/10.64898/2026.12.09.772562v1)
*Nay, M. M.; Ergon, A. G.; Luesink, W. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.09.772562 v1 · relevance 0.05

- **In one sentence**: The paper converts previously identified genome-wide association signals for southern anthracnose resistance, clover rot resistance and freezing tolerance in red clover into KASP genotyping markers, and tests how well they predict traits in individual plants.
- **In plain words**: Red clover is a forage plant grown for livestock feed, but diseases and cold damage reduce its yield. The researchers built simple DNA tests (markers) that could help breeders pick plants carrying genes linked to disease resistance and cold tolerance. Most markers behaved as expected, and two markers for southern anthracnose stood out, while the markers for clover rot and freezing tolerance were weak predictors.
- **Why it matters**: Breeders could use such markers to select plants earlier and more cheaply than by field testing, which matters for forage crops. The study is also a useful cautionary result: associations found at the level of whole accessions did not reliably carry over to individual plants, so the trait-dependent limits it reports are worth knowing about before relying on similar markers.
- **Background needed**: - Red clover (Trifolium pratense) is a perennial forage legume grown in temperate grasslands.
- Southern anthracnose and clover rot are fungal diseases; freezing tolerance is survival in cold weather.
- GWAS (genome-wide association study) scans genomes for DNA variants that statistically go with a trait.
- SNP (single nucleotide polymorphism) is a single-letter difference in DNA between plants.
- KASP is a low-cost PCR-based assay that reads the genotype at a specific SNP.
- Marker-assisted selection means choosing plants by their DNA markers rather than by visible traits.
- Outcrossing, highly heterozygous species mix genes widely, which makes marker-trait links harder to hold up. · level: intermediate

<details><summary>Original abstract</summary>

Red clover (Trifolium pratense L.) is an important forage legume in temperate grassland systems, but its productivity is constrained by southern anthracnose (SA), clover rot (CR) and insufficient freezing tolerance (FT). Previous genome-wide association studies (GWAS) identified genomic regions associated with these traits, providing opportunities for the development of molecular markers. The objectives of this study were to develop Kompetitive Allele-Specific PCR (KASP) markers targeting genomic regions associated with SA resistance, CR resistance and FT, and to evaluate their potential for marker-assisted selection. Candidate single nucleotide polymorphisms (SNPs) were selected from published GWAS studies conducted at the accession level (i.e., using phenotypic averages and allele frequencies as input data) conducted on the EUCLEG diversity panel and bulked segregant analyses on independent genetic material. Twenty-four candidate SNPs were selected for KASP assay development, of which 20 were successfully converted into functional markers. Marker performance was subsequently evaluated at the individual plant level using 16 red clover accessions representing contrasting phenotypes and marker genotypes. Most markers revealed the expected association, with favourable alleles occurring at higher frequencies in resistant or tolerant plants than in susceptible or sensitive plants. The strongest associations were observed for SA resistance, where markers SA_07 and SA_10 emerged as promising candidates for marker-assisted selection. In contrast, markers targeting CR resistance and FT displayed limited predictive ability at the individual plant level. These results demonstrate that the successful conversion of GWAS signals into breeder-ready KASP markers is trait-dependent in red clover. More broadly, the study highlights the difficulties of translating marker-trait associations into practical breeding tools in an outcrossing, highly heterozygous species. Future marker development will likely benefit from higher-density SNP datasets, fine-mapping of promising genomic regions and haplotype-based approaches. The results further demonstrate that rigorous validation at the individual plant level is essential, as accession-level associations do not necessarily translate into predictive markers for practical breeding applications.

</details>

## Bioengineering and synthetic biology

### [A split enzyme reporter for fast-acting, sensitive biosensors](https://www.biorxiv.org/content/10.64898/2026.12.15.774319v1)
*Patterson, A. T.; Liebendorfer, K. M.; Styczynski, M. P.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.15.774319 v1 · relevance 0.17

- **In one sentence**: The authors re-engineer the E. coli beta-galactosidase (LacZ) colorimetric reporter by screening new split sites, aiming to make split-LacZ biosensors faster, more sensitive, and semi-quantitative.
- **In plain words**: Biosensors built from engineered cells often signal their results with a reporter enzyme that changes color. The standard reporter has problems: it can be noisy even without a target, responds slowly, and is not very sensitive, which makes it hard to use outside a lab. The authors redesigned this enzyme by choosing new places to split it into two pieces, and report that the improved version can be plugged into many different biosensors.
- **Why it matters**: Cheap, equipment-free detection of substances in the field is a practical goal for diagnostics and environmental monitoring, and this work targets a specific bottleneck in that path. The abstract does not report quantitative performance figures or specific test applications, so the size of the improvement and its real-world value are not yet clear from this text alone.
- **Background needed**: - Biosensor: engineered cells or molecular circuits that produce a measurable signal when they detect a target substance.
- Reporter: a molecule, often an enzyme, whose output (such as color) shows that the sensor has been triggered.
- Enzyme: a protein that speeds up a chemical reaction; beta-galactosidase breaks down a sugar-like substrate, producing a colored product.
- Split enzyme: an enzyme cut into two fragments that are inactive alone and become active when brought together, so activity only appears when the sensor fires.
- Background activity: signal produced when no target is present, which reduces sensitivity.
- Point-of-care: testing done at the site of need (clinic, field) rather than in a central lab. · level: intermediate

<details><summary>Original abstract</summary>

Commonly used reporters for synthetic biology-based biosensors are poorly suited for point-of-care translation due to limited sensitivity, reliance on specialized equipment, or the need for expensive substrates. To overcome these critical limitations, we characterized and re-engineered the most commonly used colorimetric reporter, the E. coli {beta}-galactosidase enzyme (LacZ). We first showed that the widely-used split LacZ system places severe constraints on the biosensors in which it is used due to high background activity, poor sensitivity, and slow response time. To mitigate these issues, we rationally designed and screened novel split sites in LacZ that, when used in biosensors, dramatically improve sensor performance. The improved split enzyme can be modularly deployed across a wide variety of biosensors to reduce response time, increase sensitivity, and enable semi-quantification, bringing these systems closer to point-of-care translation.

</details>

### [Confined coacervation redistributes mechanical dissipation across timescales in elastin-like recombinamer hydrogels](https://www.biorxiv.org/content/10.64898/2026.12.15.774219v1)
*Lorenzo, S.; Acosta, S.; Quintanilla-Sierra, L. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.15.774219 v1 · relevance 0.10

- **In one sentence**: Incorporating a thermoresponsive elastin-like protein that forms condensates into an RGD-bearing covalent ELR hydrogel raises its shear loss modulus at 5 Hz by up to 16-fold at physiological temperature while leaving storage modulus broadly comparable, and shifts fibroblast spreading toward rounder morphologies.
- **In plain words**: Cells sense how stiff and how squishy-yet-springy their surrounding gel is, and that affects how they behave. This paper describes a gel built from a synthetic, protein-based material in which tiny protein-rich droplets (condensates) form when warmed to body temperature. Adding more of these droplets made the gel lose more energy when shaken back and forth, while its springiness stayed about the same, and human skin cells on it tended to spread out less.
- **Why it matters**: It offers a new way to tune how gels flow versus spring back without changing their overall stiffness, which matters for studying how cells respond to their environment. The text does not show applications beyond the lab, so its relevance to tissue engineering or regenerative medicine remains prospective.
- **Background needed**: - Viscoelastic: a material that both springs back (storage modulus, elastic) and dissipates energy like a thick liquid (loss modulus, viscous).
- Shear loss modulus at 5 Hz: a measure of how much energy the gel dissipates when rapidly sheared at 5 cycles per second.
- Stress retention: how much internal stress remains when the gel is held at a fixed deformation over time.
- Elastin-like recombinamer (ELR): an engineered protein polymer that mimics elastin, a natural stretchy tissue protein; "thermoresponsive" means it changes behavior with temperature.
- Protein condensates: droplet-like, protein-rich phases that separate from water, similar to oil in vinegar.
- RGD: a short peptide sequence that lets cells attach to a material.
- Covalent hydrogel: a water-swollen network held together by permanent chemical bonds.
- Multiphase matrix: a material containing more than one distinct phase, here the gel plus condensates. · level: research-level

<details><summary>Original abstract</summary>

Cells sense and respond to changes in the viscoelastic properties of their extracellular matrix, thus influencing complex processes such as tumor cell invasion or stem cell differentiation. Investigating these responses requires biomaterial platforms with precisely tunable viscoelastic properties. Here, protein condensates are introduced as a means of regulating matrix viscoelasticity. A thermoresponsive elastin-like recombinamer (ELR) that forms condensates in aqueous solution at physiological temperature is incorporated into an RGD-bearing covalent ELR hydrogel. At physiological temperature, increasing its loading raises the shear loss modulus at 5 Hz by up to 16-fold, while the storage modulus remains broadly comparable. Condensate incorporation also increases stress retention under sustained deformation. These changes in matrix viscoelasticity are accompanied by changes in cell morphology. Human fibroblasts cultured on the hydrogel surface tend to show reduced spreading and more rounded morphologies at higher condensate loadings. This strategy establishes protein condensation as a design principle for engineering multiphase matrices with tailored viscoelastic responses, expanding the material design space for mechanobiology, tissue engineering, and regenerative medicine.

</details>

## Mathematical biology (arXiv)

### [A Stage-Structured Model for Studying the Polyendocrine Metabolic Ovarian Syndrome](https://arxiv.org/abs/2612.26651)
*Edilbert Christhuraj, Claudio Iuliano, Alexander Lange* · `q-bio.QM` · arXiv:2612.26651v1 · relevance 0.09

- **In one sentence**: A physiologically-structured population model couples follicle size and developmental stage, extending a bovine follicle model to human ovaries and proposing that weakened competition between follicles explains polyendocrine metabolic ovarian syndrome (PMOS).
- **In plain words**: The paper builds a mathematical model of how the many small egg-containing sacs (follicles) in the ovary grow and compete, with the aim of explaining polycystic-type ovarian syndrome in women. The authors adapt an earlier cow follicle model to humans and tune its parameters so that competition between follicles is weakened. They report that this setting reproduces the maximal size of anovulatory (non-ovulating) follicles seen in PMOS, and they suggest weak competition is the cause.
- **Why it matters**: Ovarian syndromes are common and their mechanisms are debated, so a model linking follicle competition to the disorder may be useful for guiding comparison with future clinical data. The text does not show validation against human data yet; the authors themselves say the numerical solutions provide a basis for comparison with future histomorphological data, so the claim remains a hypothesis.
- **Background needed**: - Ovarian follicles are fluid-filled sacs that develop over time; most stop growing, and a few are selected to ovulate each cycle.
- PMOS is a disorder in which follicles develop but fail to ovulate normally, with hormone imbalance.
- Physiologically-structured population models track a population of individuals (here follicles) described by continuous traits such as size and maturity, using partial differential-type equations.
- "Stage" means a follicle's developmental state (pre-antral, antral, dominant, ovulatory), linked to hormone output such as estradiol.
- Ultrasound measures follicle size; histology is microscopic tissue analysis, used for future validation.
- Fixed-point analysis studies steady states of the equations, used here to construct the model. · level: research-level

<details><summary>Original abstract</summary>

Physiologically-structured population models (PSPMs) provide a framework for describing ovarian follicle development by representing the continuous evolution of cellular maturity within each follicle. This allows follicular development to be characterized by two macroscopic quantities: size, which reflects the geometric dimensions observable via ultrasonography, and physiological stage, which encodes the follicle's developmental state (e.g., pre-antral, antral, recruited, dominant, or ovulatory) and is related to hormonal production. Building on this framework and extending a previous PSPM studying bovine follicle development, we develop constructive principles for coupled size-stage models that capture hormonal and competitive mechanisms, with explicit applicability to the human species and to pathological conditions such as polyendocrine metabolic ovarian syndrome (PMOS). Based on the fixed-point structure of the size and stage equations, we construct an explicit model and show how specific parameter values affect follicular development and in particular, if they turn down the competitive interaction between follicles, give rise to PMOS. The resulting population dynamics are solved numerically, providing a basis for comparison with future histomorphological data. Besides an improved description of follicle and estradiol data for cows, we show how the new model predicts the maximal size of anovulatory follicles in woman with PMOS. Our study suggests that PMOS is caused by a weakened competitive follicular interaction, which under healthy circumstances is responsible for selecting the right number of dominant follicles.

</details>

### [Skuld: a prokaryotic gene caller that weighs evidence from the genome, protein profiles and a protein language model](https://arxiv.org/abs/2612.25540)
*Lauren Michelle Lui, Torben Noerup Nielsen* · `q-bio.GN` · arXiv:2612.25540v1 · relevance 0.06

- **In one sentence**: Skuld is an open-source prokaryotic gene caller that combines genome coding and start-site statistics with protein profile and protein language model evidence in one probabilistic model, benchmarked against Prodigal and GeneMarkS-2 on 611 held-out complete genomes.
- **In plain words**: Gene callers are programs that scan a bacterial or archaeal genome and mark where the protein-coding genes start and stop. This paper presents Skuld, a new tool that weighs several kinds of evidence together, including known protein families and a protein language model, before deciding whether a stretch of DNA is a gene. On 611 complete genomes from species not used in its development, the authors report that it misses fewer conserved genes and makes fewer false calls than two widely used tools, Prodigal and GeneMarkS-2.
- **Why it matters**: Accurate gene calls are the starting point for annotating almost every newly sequenced microbial genome, so fewer missed or wrongly placed genes could matter for downstream work. The reported gains are measured by the authors on their own benchmark sets, and the text does not show how they carry over to other genome types or to independent evaluations.
- **Background needed**: - Gene caller: software that finds protein-coding genes in raw DNA sequence.
- Prokaryotes: single-celled organisms without a cell nucleus, such as bacteria and archaea.
- Start codon: the short DNA signal where a gene's protein-building instructions begin; picking the wrong one gives a wrong N-terminus.
- Protein profile: a statistical summary of a family of related protein sequences, used to recognise known proteins.
- Protein language model: a machine-learning model trained on huge numbers of protein sequences, used here as another source of evidence about whether a sequence looks like a real protein.
- Probabilistic model: a framework that combines several uncertain pieces of evidence into one overall probability.
- Conserved gene: a gene that is found across many species, so it is a reliable test of accuracy.
- Ribosomal-protein genes: a well-known set of genes present in nearly all bacteria, used here as a check.
- Patescibacteriota: a large, unusual group of bacteria, used as a difficult test set. · level: research-level

<details><summary>Original abstract</summary>

We present Skuld, an open-source prokaryotic gene caller and extensible framework that combines evidence about genes in one probabilistic model. Skuld weighs the genome's coding and start statistics, with evidence from known proteins (protein profiles and a protein language model), against a threshold calibrated for each genome on simulated intergenic DNA. On 611 complete genomes of species not used in development, Skuld is better than Prodigal and GeneMarkS-2, the two most popular prokaryotic genome gene callers, on four main measures: (1) conserved genes missed, (2) short conserved genes missed, (3) long false calls on reversed DNA and (4) false calls in shuffled-intergenic islands. Skuld misses 792 of 1,322,717 conserved genes, against 2,339 for GeneMarkS-2 and 2,692 for Prodigal, and 1,880 of 57,565 short conserved genes, against 3,489 and 3,657. It makes 2.3 false calls per Mb of shuffled intergenic DNA, against 21.2 and 194.9, and misses 14 of 33,641 annotated ribosomal-protein genes, against 703 and 694. Among genes with experimentally determined N-termini, Skuld chooses 427 wrong starts and Prodigal 644 on the 9,995 both call; Skuld 423 and GeneMarkS-2 588 on the 9,864 both call. In 184 public complete Patescibacteriota genomes, Skuld calls ribosomal-protein genes that GeneMarkS-2 and Prodigal miss in most genomes.

</details>

## Epidemiology

### [Causal relationships between weather variables can hinder model-based inference of their effects on disease transmission.](https://www.medrxiv.org/content/10.64898/2026.12.14.26370434v1)
*Kussmaul, C.; Frederking, F.; Gemo, P. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.14.26370434 v1 · relevance 0.09

- **In one sentence**: Simulation study showing that causal links among weather variables (temperature, dew point, relative humidity) can bias estimated weather effects on respiratory virus transmission in fitted transmission models and blur which variable is the true driver.
- **In plain words**: This paper asks how well computer models of disease spread can tell which weather factors actually drive infections. The authors generated fake case counts for respiratory viruses in several climates, then refitted transmission models to that data while changing which weather variables they included. They found that closely linked weather variables, such as temperature, dew point and humidity, can skew the estimated effects and make it hard to identify the real cause.
- **Why it matters**: Estimates of how weather affects infectious disease are used to project the health impact of climate change, so biased estimates could mislead those projections. The paper suggests that specifying causal relationships between weather variables explicitly could improve these models, though the text itself is limited to simulated data.
- **Background needed**: - Transmission model: a mathematical model of how an infection spreads through a population over time.
- Backfitting: fitting a model to existing data to recover its underlying settings, here used to test whether the true weather effects can be recovered.
- Simulated (synthetic) data: case counts generated by a known model, so the true answer is known.
- Identifiability: whether the data can distinguish between different explanations; observational equivalence means two different explanations fit the data equally well.
- Dew point and relative humidity: related measures of how much moisture is in the air, which move together with temperature.
- Causal framework: a way of reasoning about which variables cause which, rather than just which are correlated. · level: research-level

<details><summary>Original abstract</summary>

Quantifying the effects of weather on disease transmission is a key step in predicting and intervening on the impact of climate change on the burden of infectious diseases. While transmission models are a promising tool for this purpose, since they account for the non-linear dynamics inherent to infectious diseases, the causal relationships between weather variables are usually not considered. We hypothesize that this oversight limits our ability to obtain accurate estimates for the effect of weather on disease transmission. To investigate this, we simulate case-count data for respiratory viruses across diverse climates. Subsequently, we backfit transmission models to these synthetic data while varying the set of weather variables, and thereby the implicit assumptions, included in the estimation model. We show that the causal relationships among weather variables can introduce systematic biases in the estimated effects of weather and compromise the identifiability of the true causal drivers. Specifically, we highlight an issue of observational equivalence arising from the close connections between temperature, dew point temperature, and relative humidity. We posit that knowledge of these relationships is necessary to better specify and interpret transmission models and thereby illustrate the potential of integrating explicit causal frameworks when modeling weather-infectious disease relationships.

</details>

### [UK Biobank cardiovascular magnetic resonance imaging in 100,000 participants: A unique, globally easily accessible research resource](https://www.medrxiv.org/content/10.64898/2026.12.11.26370287v1)
*Petersen, S. E.; Tyler, A.; Gray, O. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.11.26370287 v1 · relevance 0.05

- **In one sentence**: This paper describes the cardiovascular magnetic resonance (CMR) imaging arm of UK Biobank, reporting the harmonized protocol, cohort demographics, disease prevalence and incidence, automated image-derived measurements, and expert image-quality checks for 100,000 participants.
- **In plain words**: UK Biobank is a large long-term health study of about 500,000 adults in the UK. Over 11 years, roughly 100,000 of these people had a heart scan using MRI, a machine that builds detailed pictures of the body with magnetic fields rather than X-rays. The paper explains how the scans were done, describes who took part, and reports how good the pictures were.
- **Why it matters**: Scans from a cohort this large, taken with one standardized protocol, could let researchers study heart structure and heart disease across a population and link it to other health data. The text itself does not test any specific hypothesis, so its value lies mainly in making the dataset available to researchers worldwide.
- **Background needed**: - UK Biobank: a prospective cohort (people followed over time) of 500,000 UK adults, with many health measures and records.
- Cardiovascular magnetic resonance (CMR): MRI focused on the heart and blood vessels; no radiation is used.
- Image-derived phenotypes (IDPs): numerical measurements pulled automatically from images, such as heart chamber volumes and muscle mass.
- LV mass and LVEF: left ventricle (the main pumping chamber) muscle mass, and ejection fraction, the share of blood it pushes out with each beat; LVEF of 50% or less is often treated as reduced pumping.
- Prevalence vs. incidence: prevalence is how many people have a condition at the start; incidence is how many newly develop it during follow-up.
- Censor date: the date after which new cases are no longer counted (here 31 March 2023).
- Harmonized protocol: the same scan steps used at all four imaging centers, so results are comparable. · level: intermediate

<details><summary>Original abstract</summary>

Background: In July 2025, after 11 years, UK Biobank completed multimodality imaging in 100,000 participants from a prospective cohort of 500,000 adults; repeat imaging of about 60,000 is ongoing. We update the cardiovascular magnetic resonance (CMR) methods and describe the cohort to support international use. Methods: Participants attended an imaging visit including a 20-minute 1.5T CMR protocol harmonized across four dedicated imaging centers. We report demographics, cardiovascular disease prevalence/incidence, and expert-reader quality assurance. Image-derived phenotypes (IDPs) were generated using an automatic segmentation pipeline. Results: From April 2014 to July 2025, CMR was attempted in 100,000 participants; the 'core' (cardiac volumes) protocol was completed in 94,035 participants. Baseline age was 55.0 {+/-} 7.5 years, and 52.2% were female. Ethnicity was White in 96.2%, Asian or Asian British in 1.2%, Black or Black British in 0.8%, mixed in 0.5%, Chinese in 0.3%, and other in 0.6%. Prevalence/incidence (censor date 31/3/2023) were 2.8%/0.8% for myocardial infarction, 0.8%/0.6% for heart failure, and 3.8%/1.4% for atrial fibrillation. Among 93,961 participants with [&ge;]1 IDP generated, mean LV mass was 85.2{+/-}22.0 g and mean LVEF was 59.7{+/-}6.3, 6.1% had LVEF [&le;]50%. The diagnostic image quality ranged from 91.8% for tagging to 99.7% for short-axis cines. Conclusions: UK Biobank demonstrates feasible, standardized, population-scale CMR with consistently high image quality. The resulting dataset is a uniquely rich, globally easily accessible resource for imaging-based cardiovascular population science.

</details>

## Infectious diseases

### [Monitoring Bundibugyo Ebolavirus disease and experimental therapy using whole-blood proteomics](https://www.medrxiv.org/content/10.64898/2026.12.14.26369932v1)
*Nagel, L. C.; Tober-Lau, P.; Schwecke, T. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26369932 v1 · relevance 0.05

- **In one sentence**: A case report using low-volume whole-blood untargeted proteomics to track Bundibugyo ebolavirus viral proteins, the infusion antibody MBP134 and endogenous IgG, and host response in one patient and one post-exposure-prophylaxis contact over 21 days.
- **In plain words**: This paper describes one patient sick with Bundibugyo ebola virus and a family member who was highly exposed and received a preventive antibody dose. The researchers measured many proteins in small blood samples taken from admission to discharge over 21 days. They report that virus proteins fell as the patient recovered, that the infused antibody levels tracked closely in the contact, and that the patient's own antibody response kept rising until day 3 even as the infused antibody fell.
- **Why it matters**: Blood proteomics could offer a single test that follows the virus, the treatment antibody and the body's response without building a separate assay for each. The evidence is limited to two people, so it shows feasibility and patterns rather than proof that the method or the antibody works in general.
- **Background needed**: - Ebolaviruses cause severe hemorrhagic fever; Bundibugyo is one species, with no licensed specific treatment at the time of writing unless the text says otherwise.
- MBP134 is an investigational monoclonal antibody combination (lab-made antibodies targeting the virus), given here as treatment in the patient and as post-exposure prophylaxis (preventive dose after exposure) in the contact.
- Proteomics measures the many proteins in a sample at once using mass spectrometry; "untargeted" means it is not limited to a predefined list.
- GP-reactive IgG is immunoglobulin G that binds the virus's glycoprotein (GP), the surface protein; the paper must separate the infused antibody from the patient's own IgG.
- Whole-blood, low-volume sampling means only a small blood draw is needed.
- Case reports with n=2 are illustrative and cannot establish treatment effect. · level: research-level

<details><summary>Original abstract</summary>

We report on a patient with Bundibugyo ebolavirus (BDBV) disease and a family member with high-risk exposure. The patient received an investigational monoclonal antibody combination, MBP134, while the family contact received MBP134 as post-exposure prophylaxis. To address the diagnostic gaps in the management of BDBV infection and MBP134 treatment, we conducted longitudinal disease monitoring from admission until discharge over 21 days using low-volume whole-blood untargeted proteomics. We report the simultaneous quantification of BDBV viral proteins, characterization of the systemic host response, and specific monitoring of the administered monoclonal antibodies, distinguished from endogenous immunoglobulins. BDBV proteins declined simultaneously with phenotypic recovery. MBP134 abundance and GP-reactive IgG followed closely matching trajectories in the contact, GP-reactive IgG continued to rise until day 3 in the patient, despite declining MBP134 levels, indicating an ongoing endogenous antibody response. Host proteome changes captured the resolution of systemic inflammation, coagulation abnormalities, and vascular perturbations during recovery. Whole blood proteomics thus bears the potential for simultaneously tracking pathogen burden, therapeutic antibody kinetics, and host response, without the need for analyte-specific reagents.

</details>

### [Burden of hepatitis E virus infection in India: a population-based cross-sectional seroprevalence and modelling study](https://www.medrxiv.org/content/10.64898/2026.12.14.26370406v1)
*Muthusamy, S. K.; Velusamy, S.; CP, G. K. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.14.26370406 v1 · relevance 0.05

- **In one sentence**: A nationwide cross-sectional serosurvey of leftover COVID-19 sera from 70 Indian districts estimates hepatitis E virus (HEV) IgG seroprevalence, age, residence and state patterns, and annual infection numbers via a catalytic force-of-infection model.
- **In plain words**: Hepatitis E is a liver infection spread mostly through contaminated water and food. This study used leftover blood samples from a national COVID-19 antibody survey in India to measure how many people have had past hepatitis E exposure. The authors found that about one in six people (16.9%) had antibodies, with higher rates in older people, in urban slums and urban areas, and in central and northern states.
- **Why it matters**: India carries a large share of global hepatitis E infections, and national estimates of how widespread past exposure is have been lacking. The study's modelled figures of millions of yearly infections, including in pregnant women, are estimates whose accuracy depends on the model's assumptions, so they should be read as approximate rather than definitive.
- **Background needed**: - Hepatitis E virus (HEV) causes liver inflammation; it spreads mainly through contaminated water and food.
- IgG antibodies are proteins the immune system makes after an infection; testing for them shows past exposure (seroprevalence).
- Seroprevalence is the share of a population that tests positive for these antibodies.
- Force of infection is the rate at which susceptible people become infected each year.
- Catalytic models use how antibody prevalence rises with age to estimate that yearly rate and so the number of infections.
- Symptomatic infections are those that cause noticeable illness; the rest may be silent.
- Serosurveys rely on leftover samples and survey weights to represent the wider population; results depend on how well the sample reflects the country. · level: research-level

<details><summary>Original abstract</summary>

Background India accounts for about 25% of the estimated global hepatitis E virus (HEV) infections. Nationwide estimates of HEV seroprevalence and underlying force of infection are not available. Hence, we estimated the seroprevalence of HEV infection and estimated how the annual infection risk varies across the country. Methods We used leftover serum samples collected as part of a national COVID-19 serosurvey conducted between 14 June and 6 July 2021. The survey covered 70 randomly selected districts spread across 20 Indian states and one union territory. We tested serum samples from individuals aged six years and older for anti-HEV IgG antibodies. We estimated the overall seroprevalence and by age, gender, residence. Binary logistic regression models incorporating random intercepts at the village or ward level were fitted to account for clustering, with adjustment for design weights. We estimated the force of infection and the number of infections among non-pregnant and pregnant population using catalytic models. Findings Of the 28,741 serum samples tested for anti-HEV IgG antibodies, 5526 were seropositive. We estimated overall seroprevalence of 16.9% (95% CI: 15.7-18.0). Seroprevalence increased progressively with age, from 2.5% (95% CI: 2.1-3.1) among children aged 6-10 years to 16.2% (95% CI: 14.9-17.6) among adults aged 18-45 years, reaching 36.2% (95% CI: 33.9-38.5) among those aged 46 years and older. Seroprevalence was lower in rural areas (15.3%, 14.1-16.5) than in urban non-slums (20.1%, 17.5-23.0) and urban slums (26.2%, 21.2-31.9). Seropositivity by state ranged between 2.5% (1.7-3.6) in Kerala and 33.3% (27.2-40) in Madhya Pradesh. Using a serocatalytic model, we estimated an average force of infection of 0.007 (0.0068-0.0072) resulting in 8.84 million annual HEV infections (95% CI 8.64-9.04 million) in the non-pregnant population, of which 1.40 million (1.37-1.43 million) were symptomatic. In pregnant women, we estimated 115,252 annual infections (112,569-117,903), of which 22,411 (21,889-22,926) were symptomatic HEV infections. Interpretation The study found that one in six individuals has been exposed to HEV, with seroprevalence increasing with age and a higher prevalence observed in urban compared to rural areas. Substantial heterogeneity in seropositivity and number of infections was found across states with higher burden in the central and northern regions.

</details>

## Public and global health

### [Prioritized or Uniform? Strengthening Health Equity Considerations for Public Health Emergency Preparedness - An environmental scan](https://www.medrxiv.org/content/10.64898/2026.12.15.26370277v1)
*Fahim, C.; Sweet, S. J.; Gapare, C. R. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.15.26370277 v1 · relevance 0.15

- **In one sentence**: An environmental scan of Ontario's COVID-19 public health strategies (January 2020 to May 2022) classifies each as uniform or prioritized for populations at higher disproportionate risk, and checks whether prioritization rationales cited health equity.
- **In plain words**: The paper looks at whether Ontario's COVID-19 responses treated everyone the same or targeted groups facing greater risk. The authors reviewed 484 strategies from a Canadian government timeline and sorted them. About 79% were uniform, 21% targeted specific groups, and that targeting was slow to appear early in the pandemic.
- **Why it matters**: Pandemics often hit some communities harder than others, so policy choices about who gets priority can either narrow or widen gaps. The paper suggests health equity should be built into emergency planning from the start, though its findings come from one province and one document source.
- **Background needed**: - An environmental scan is a systematic review of policy documents and programs, not a study of health outcomes.
- "Uniform" means a measure applied to everyone; "prioritized" means aimed at groups with higher disproportionate risk of catching, spreading, or suffering severe illness.
- Health equity means everyone has a fair chance to be healthy, which may require different treatment for groups facing different barriers.
- Risk heterogeneity means risk differs across population groups.
- The CIHI COVID-19 Intervention Timeline is a Canadian Institute for Health Information catalogue of interventions used as the data source.
- Double-coding means two reviewers classified each strategy independently.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Introduction: Pandemics do not impact all members of the population evenly. Risk heterogeneity is well studied in chronic infectious disease pandemics such as HIV and tuberculosis, but less so in rapidly emerging infectious diseases. Consequently, it is vital to consider whether the public health policies implemented in response to a rapidly emergent infectious disease pandemic address or exacerbate disparities. We assessed whether Ontario, Canada COVID-19 policies were implemented uniformly or prioritized specific populations, and whether prioritization rationale referenced health equity. Methods: An environmental scan of Ontario public health COVID-19 strategies (January 2020 to May 2022) was conducted using the Canadian Institute for Health Information (CIHI) COVID-19 Intervention Timeline. Strategies were grouped into CIHI-defined categories and double-coded as uniform (applied across populations without intending to reduce disproportionate risks) or prioritized (intended to reduce disproportionate risks of acquisition, transmission, and/or severity for specific populations). Results: Of the 484 included strategies; 381 (78.7%) were uniform and 103 (21.3%) prioritized. Distancing, Travel, and Public Information strategies were entirely uniform (n=133, 100%). However, half of Health Services (n=9, 50.0%) and nearly half of Vaccine (n=45, 48.4%) strategies were prioritized. Health equity considerations were cited in 40.8% of prioritized strategies (n=42). Prioritized strategies became more prominent and comparable to the proportion of uniform strategies more than one year into the pandemic response; these strategies focused largely on vaccines and the health workforce. Conclusions: The limited use of prioritized strategies in the early phase of a rapidly progressive infectious disease pandemic signals a need to embed a health equity lens at the onset of the response.

</details>

### [Estimating the effects of updated Basic Income schemes on mental and physical health among adults in the UK via 15 waves of Understanding Society: A microsimulation study](https://www.medrxiv.org/content/10.64898/2026.12.15.26370594v1)
*Reed, H.; Thew, A.; Villadsen, A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.15.26370594 v1 · relevance 0.07

- **In one sentence**: A microsimulation study that applies income-health associations from 15 waves of UK Understanding Society panel data to three costed Basic Income schemes for 2026/27, estimating depression, physical health, QALY and cost effects.
- **In plain words**: The paper asks whether giving every UK resident a regular, mostly unconditional cash payment would improve people's mental and physical health. The authors used a long-running survey of UK households to link income with health, then simulated how three costed payment schemes would change each household's income. They report that a small "starter" scheme, designed to be roughly cost-neutral on paper, could still prevent a substantial number of illness cases and gain many healthy life-years, while a larger scheme would produce much bigger estimated gains.
- **Why it matters**: Income support is a live policy debate in the UK, and this study tries to put a health value on it using a large dataset and a formal model. Its estimates depend on modelling assumptions that the summary text does not fully spell out, so the figures should be read as model projections rather than measured outcomes.
- **Background needed**: - Basic Income: a regular payment made to residents without a work or means test.
- Understanding Society: a large, repeated UK household survey that follows the same people over many years (here, 15 waves, about 519,000 observations).
- Within-between model: a statistical method that separates changes in a person's own income over time from differences between people in average income.
- Microsimulation: a computer model that applies policy rules to a sample of real households to estimate how their incomes would change.
- QALY (quality-adjusted life year): one year of life in full health; used to compare health gains across interventions.
- Fiscally neutral: the scheme's cost is offset by taxes or other changes, so it does not add net public spending in static terms.
- Minimum Income Standard: a UK benchmark of the income needed for a minimum acceptable standard of living.
- Green Book: HM Treasury's official guidance on public spending appraisal, which sets the value per QALY used here. · level: research-level

<details><summary>Original abstract</summary>

Basic Income, a largely unconditional, regular payment to all permanent residents, has been proposed as an upstream public health intervention. We previously estimated that it could prevent or postpone many cases of clinically significant depressive disorder and physical health problems among UK adults. Here, we test the robustness of our income-health model to refinements recommended through structured expert scrutiny and apply it to newly costed schemes for 2026/27, including a starter scheme that is effectively fiscally neutral in static terms. We estimated a within-between model using an unbalanced panel of 15 waves of Understanding Society (around 519,000 observations) and applied the between-person coefficients to household income changes microsimulated on the same sample for three schemes: Scheme 1 (starter; per week): {pound}96 per working-age adult, {pound}242 per pensioner, {pound}56 per child; Scheme 2 (halfway): {pound}210, {pound}242, {pound}111; Scheme 3 (Minimum Income Standard): {pound}323, {pound}275, {pound}166. Higher income was strongly and robustly associated with better mental and physical health. Scheme 1 was estimated to prevent or postpone 110,000 cases of depressive disorder and 105,000 cases of physical health problems each year and to gain 29,000 quality-adjusted life years (QALYs) (95 per cent confidence interval: 26,000 to 32,000), valued at {pound}1.01 billion at {pound}35,000 per QALY or {pound}2.02 billion at the HM Treasury Green Book valuation of {pound}70,000, and 38,000 years of life, with health and social care savings of {pound}122 million. Scheme 3 was estimated to prevent or postpone 777,000 cases of depressive disorder and 742,000 cases of physical health problems and to gain 204,000 QALYs (95 per cent confidence interval: 184,000 to 224,000), valued at {pound}7.13 billion or {pound}14.25 billion, and 263,000 years of life, with health and social care savings of {pound}861 million. An effectively fiscally neutral starter scheme could therefore yield substantial population health gains.

</details>

## Psychiatry and neurology

### [Distinct profiles of ghrelin dysregulation in a cross-sectional study of Parkinson's disease, Lewy body dementias, and Alzheimer's disease](https://www.medrxiv.org/content/10.64898/2026.12.15.26370151v1)
*Austin-Muttitt, K.; David, B.; Sassi, M. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.15.26370151 v1 · relevance 0.13

- **In one sentence**: A multi-site clinical trial (n=78 analysed) compares fasting and post-meal profiles of acylated and unacylated ghrelin across Parkinson's disease, Parkinson's disease dementia, dementia with Lewy bodies, Alzheimer's disease and controls, reporting that the acylated-to-unacylated ratio is lower in Parkinson's dementia and partly separates it from the other groups.
- **In plain words**: Researchers asked whether a blood measure of a gut hormone called ghrelin could tell apart people with Parkinson's disease, Parkinson's disease with dementia, Lewy body dementia and Alzheimer's disease. Blood samples were taken after fasting and at several times after a meal in 78 people. The main finding is that one ratio of two ghrelin forms was lower in people with Parkinson's dementia, and this ratio was linked to cognitive decline.
- **Why it matters**: A simple blood test that separates these related conditions could help identify people at risk of cognitive decline and sort patients for clinical trials, which is a real unmet need. The authors also suggest that drugs targeting the ghrelin system might one day slow cognitive decline, but the text does not test this, so that idea remains speculative.
- **Background needed**: - Parkinson's disease: a movement disorder; many patients later develop dementia (PDD).
- Dementia with Lewy bodies (DLB) and PDD are both "Lewy body" diseases, caused by abnormal clumps of a protein in the brain; Alzheimer's disease is a different dementia.
- Ghrelin: a hormone made mainly in the stomach that influences hunger and metabolism. It circulates in two forms, acylated (AG) and unacylated (UAG); the ratio between them is the measure studied here.
- Post-prandial: the period after eating; samples were taken at 5, 60 and 180 minutes after a meal.
- Cross-sectional: data are collected at one point in time, so they show associations rather than cause and effect.
- Validation: the main PDD result was checked in a pooled independent cohort, but the cohort is small. The classifier was 76% accurate at separating PDD from DLB, which is modest for a diagnostic test. · level: research-level

<details><summary>Original abstract</summary>

The development of blood-based biomarkers of age-related neurodegenerative diseases has the potential to rapidly enhance our understanding of disease mechanisms and the development of new therapies where there is significant unmet need. However, readily accessible circulating biomarkers that distinguish neurodegenerative disease states are currently lacking. In this study, we conducted a multi-site clinical trial to determine whether circulating profiles of both the acylated and unacylated isoforms of the stomach hormone, ghrelin, across a baseline fasting timepoint and three post-prandial timepoints (5, 60 and 180 minute) could distinguish Parkinson[prime]s disease (PD) from Parkinson[prime]s disease dementia (PDD) (primary aim), and whether it distinguishes between similar but distinct dementias, including dementia with Lewy bodies (DLB) and Alzheimer[prime]s disease (AD) (secondary aim) (ClinicalTrials.gov ID: NCT05381090). 84 participants completed the trial and following quality control, 78 were analysed (17 in PD, 10 in PDD, 17 in DLB, 14 in AD, and 20 in control groups). We report that the acylated to unacylated ghrelin (AG:UAG) ratio was reduced in PDD compared to PD and was linked to cognitive decline. This finding was validated via pooled analysis with an independent cohort (36 in PD, 18 in PDD). Notably, AG:UAG distinguished PDD from DLB and AD; a classification model trained on AG and UAG was 76% accurate in separating PDD from DLB. In summary, circulating ghrelin profiles could help identify individuals at-risk of cognitive decline and stratify PD, PDD and DLB for clinical trials. Excitingly, we suggest the possibility of disease modifying therapies targeting the ghrelin system to slow or prevent cognitive decline in Lewy body disease.

</details>

### [Imaging and clinical features associated with epilepsy in glioblastoma: an exploratory consensus feature-selection analysis](https://www.medrxiv.org/content/10.64898/2026.12.11.26370244v1)
*Herrmann, B.; Schmick, A.; Rizoudis, A. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.11.26370244 v1 · relevance 0.12

- **In one sentence**: An exploratory study of preoperative MRI in 176 glioblastoma patients that uses a consensus of three feature-selection methods to look for imaging and clinical features linked to epilepsy, finding only two weak, unstable candidates.
- **In plain words**: Many people with a brain tumor called glioblastoma have seizures, but it is unclear which features of the tumor or patient go with them. The researchers looked at brain scans and clinical details from 176 patients, about 107 of whom had epilepsy, and screened about 950 measurements of tumor size, location, texture and clinical traits. Only two measures were picked out by all three screening methods, and both were weak links.
- **Why it matters**: Knowing which tumor features relate to seizures could eventually help predict or manage them, but this study is explicit that its findings are only hypotheses. The two candidate features were unstable across resampling and were mainly tied to seizures present at diagnosis, so they should not yet be treated as a usable marker.</why>
<parameter name="background">- Glioblastoma: an aggressive, common malignant brain tumor.
- Epilepsy: a tendency to have recurrent seizures; here, seizures at presentation or appearing after diagnosis.
- Preoperative MRI: brain scans taken before surgery.
- Radiomics: computer-extracted measurements of image texture and shape.
- Segmentation: outlining the tumor region on a scan, here by combining four published algorithms.
- Feature selection: statistical screening to pick the measurements most linked to an outcome.
- Correlation (|r|): strength of a linear link, where values near 0 are weak; here |r| was at most 0.29.
- False discovery rate correction: an adjustment for the risk of false positives when many tests are run.
- XGBoost with SHAP: a machine-learning model and a method for explaining which inputs drove its predictions.
- Consensus/intersection: keeping only features that all methods agree on.</why>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Epileptic seizures are a frequent symptom of glioblastoma, yet it remains unclear which features are associated with epilepsy, as clinical, volumetric, spatial, and radiomic descriptors are usually examined separately. We analyzed preoperative MRI of 176 patients with glioblastoma (107 with epilepsy, which manifested at presentation in 64 and after diagnosis in 43). We segmented the tumors by fusing the outputs of four BraTS challenge algorithms and extracted 952 features from six complementary families, ranging from morphology and anatomical localization to radiomics and clinical variables. Features were selected by a consensus of univariate correlation, univariate logistic regression, and XGBoost with SHAP. Two features were selected by all three methods: a smaller enhancing tissue volume and a lower large area emphasis of the gray-level size zone matrix of the enhancing tissue were associated with epilepsy; both associations were weak (|r| [&le;] 0.29). This intersection required a relaxed, post hoc threshold for logistic regression and was unstable: in the correlation analysis, no feature passed false discovery rate correction in 57% of 1,000 random 80% subsamples. Both features were associated mainly with epilepsy at presentation. For epilepsy that manifested after diagnosis, no feature passed false discovery rate correction. These features are hypotheses for validation in time-resolved analyses and independent cohorts and do not form a reproducible marker set.

</details>

## Oncology

### [Combined proton-photon treatment for prostate cancer with a horizontal fixed proton beamline](https://www.medrxiv.org/content/10.64898/2026.12.15.26370512v1)
*Marc, L.; Subedi, K. P.; Bondi, A. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.15.26370512 v1 · relevance 0.08

- **In one sentence**: A simulation study of combined proton-photon treatment for prostate cancer (including pelvic lymph nodes) using a horizontal fixed proton beamline inside a standard photon treatment room, with three patients planned.
- **In plain words**: Proton radiotherapy machines are expensive and large, so few hospitals have them. This paper looks at a cheaper route: a proton beam fixed horizontally in a normal radiation room, with ordinary X-ray (photon) beams added to the same treatment. Planning was done for three prostate cancer patients, and the mix of protons and photons gave a more conformal plan than protons alone, with about 28% less dose to healthy tissue than photons alone.
- **Why it matters**: It suggests a possible way to make proton therapy available to more patients at lower cost, which matters because proton gantries are the main bottleneck. The evidence is a planning study on only three patients, so it shows feasibility in computer plans, not clinical benefit.
- **Background needed**: - Proton therapy delivers radiation that stops at a set depth, so it can spare healthy tissue, but it needs a large rotating gantry that is costly.
- A fixed horizontal beamline (FBL) cannot rotate, so proton beams are limited to one plane (coronal, front-to-back-side).
- Photon (X-ray) beams from a LINAC can come from any angle, which is used here to make up for the proton angle limits.
- Intensity-modulated beams shape dose by varying beam strength across the field.
- Range uncertainty: the exact depth a proton stops can shift slightly, so plans are made robust to this with probabilistic methods.
- PTV margin: an extra safety border around the tumour target for setup and motion error.
- Integral dose: total energy deposited in healthy tissue, a summary measure of side effects.
- Elective nodal irradiation: treating lymph nodes at risk even if not visibly involved. · level: research-level

<details><summary>Original abstract</summary>

Background: Proton therapy is a limited resource, mainly due to the size and cost of the proton gantry. Treatment with a horizontal fixed proton beamline (FBL) may provide a route for more widespread installation of proton therapy facilities at reduced cost. Proton therapy in upright position represents one approach to make use of an FBL. Purpose: In this work, we investigate combined proton-photon treatment (CPPT) as an alternative approach that makes use of an FBL. We consider an FBL integrated into a conventional photon treatment room equipped with a LINAC and a robotic treatment couch. This allows protons and photons to be delivered in the same fraction, using standard immobilization devices for treatment in lying position. Although proton beam angles are restricted to a coronal plane, photon beams may compensate for the restrictions in proton beam angles. The concept is investigated for three prostate cancer patients including elective nodal irradiation. Methods: The optimal CPPT is determined through simultaneous optimization of intensity-modulated proton and photon beams based on their cumulative physical dose. A hybrid robust planning approach is used, applying a PTV margin for setup/motion uncertainty and a probabilistic approach for handling proton range uncertainties. Photon beams are selected evenly spaced in an axial plane, while protons are delivered using four beams in the coronal plane. The nodal clinical target volume includes the obturator, external, internal, and common iliac lymph node stations. Treatment planning aims at minimizing the dose to rectum, bladder and the integral dose to the normal tissue affected by the large elective volumes. Results: Protons and photons in CPPT contribute approximately the same amount of dose to the target volume. The proton component results in an integral dose reduction in the healthy tissue for CPPT compared to a photon-only treatment by approximately 28%. Photons are mainly delivered through anterior and posterior beams, which are not deliverable with a horizontal FBL in lying position. In particular, photon beams are used to improve the conformity and robustness of the dose distribution of CPPT against proton range uncertainties at the interface of target volume and rectum. This improves treatment plan quality compared to proton-only treatment with an FBL. Conclusion: CPPT with an FBL may make protons available to a larger patient population including prostate cancer patients. It may reduce normal tissue dose compared to photon-only treatment and may improve conformity and robustness compared to proton-only treatment with an FBL.

</details>

### [Assessing levels of circulating tumor genome in gynecological cancers](https://www.medrxiv.org/content/10.64898/2026.12.14.26368994v1)
*Wigler, M.; Kendall, J.; Barrett Moffit, A. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.14.26368994 v1 · relevance 0.05

- **In one sentence**: Measures low levels of tumor-derived cell-free DNA in blood from ovarian and endometrial cancer patients before and after surgery using the MASQ multiplex assay, and argues that about tenfold better sensitivity is needed for clinical use.
- **In plain words**: This study looks at tiny traces of DNA that cancers shed into the bloodstream, in women with ovarian or endometrial (womb-lining) cancer. Researchers drew blood just before surgery from 46 patients and some weeks after surgery from 14, and counted tumor DNA fragments. Most pre-surgery samples had detectable tumor DNA, and the amount fell after surgery in about half of cases but usually did not disappear.
- **Why it matters**: The text suggests that current blood-based tumor DNA tests may not yet be sensitive enough to be clinically useful, and it proposes that cancer cells may persist or shed quietly even before the main tumor is removed. This is a measured finding from a modest patient group, so its broader implications would need confirmation in larger studies.
- **Background needed**: - Circulating tumor DNA (ctDNA): short pieces of DNA released by tumor cells into blood plasma; a "liquid biopsy" signal.
- Variant loci: specific spots in the genome with tumor-linked mutations that can be counted to detect the tumor's DNA.
- Sensitivity: how small an amount of tumor DNA a test can reliably detect.
- Sequencing errors and sampling noise: random or technical errors that can look like tumor signal at very low levels, so separating them from real signal is the central challenge.
- Prognosis: the likely course or outcome of disease; here, the study found no clear prognostic link for detected levels.
- MASQ: the multiplex accurate sensitive quantitation method used to count the DNA. · level: research-level

<details><summary>Original abstract</summary>

Accurate interpretation of low levels of circulating tumor DNA (ctDNA) requires separating true tumor signal from stochastic sampling and sequence context-dependent errors. We measured circulating cell-free tumor DNA (ctDNA) in patients with ovarian and endometrial cancers, sampling blood just before (46 patients) and several weeks after (14 patients) surgery using multiplex accurate sensitive quantitation (MASQ). Patients had up to a three-year clinical follow-up. Using ~30 variant loci per patient, genome counts spanned three orders of magnitude. Positive counts were detected in preoperative plasma samples from 36 patients, but did not show any clear prognostic significance. The remaining 10 patients had no detectable signal, and all had very favorable outcomes. ctDNA diminished following surgery in about half of cases but was largely still detectable, and even increased in one case. To explain these findings, we propose that ctDNA often arises from largely asymptomatic shedding of cancer cells which persist in the body, and this may account for some of the signal in blood even prior to removal of primary tumors. To achieve greater clinical utility, at least ten-fold higher sensitivity would be needed, and we provide a pathway to achieving that.

</details>

## Health informatics and medical AI

### [Integrating Large Language Models and Machine Learning for Venous Thromboembolism Phenotyping Using Notes and Claims](https://www.medrxiv.org/content/10.64898/2026.12.15.26370566v1)
*Gu, B.; Pradhan, R.; Langer, A. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.15.26370566 v1 · relevance 0.12

- **In one sentence**: This study tests whether large language models (LLMs) are better used to generate training labels for supervised classifiers, or used directly, when identifying venous thromboembolism (blood clots in veins) from linked insurance claims and electronic health records.
- **In plain words**: Drug-safety monitoring often needs to find patients who had a specific condition, such as a blood clot, using routine records. The authors compared two ways of using LLMs for this: having the LLM label imaging reports to train simpler classifiers, and having the LLM classify cases directly. They report that LLM-generated training labels raised precision, while direct LLM classification gave low precision and needed much more computing power.
- **Why it matters**: Finding the right patients in large health databases is a routine but costly task for monitoring medicine safety, so a cheaper way to use LLMs could matter. The evaluation was internal, on a modest set of 150 adjudicated events and 344 non-cases, so how well it generalizes to other health systems is not shown in the text.
- **Background needed**: - Computable phenotype: a rule or model that identifies patients with a given condition from records.
- Venous thromboembolism: a blood clot that forms in a vein, such as in the leg or lung.
- Claims data: billing records from insurance, often used in drug-safety studies.
- Silver labels: automatically generated, imperfect labels used to train a model in place of expert-checked ones.
- Positive predictive value (PPV): of the cases the system flags, the share that are truly cases.
- Recall: of the true cases, the share the system finds. Raising PPV often lowers recall.
- Logistic regression: a simple, widely used statistical classifier.
- Large language model (LLM): an AI system trained on large amounts of text that can read and classify written notes. · level: intermediate

<details><summary>Original abstract</summary>

Medical product safety surveillance relies on computable phenotypes; however, the most efficient approach to integrate large language models (LLMs) in phenotyping remains uncertain. We evaluated LLMs for generating training labels and directly classifying venous thromboembolism using linked claims and electronic health records. Three supervised models were trained on composite silver labels derived from claims and clinical criteria or LLM-generated silver labels from imaging reports, using claims features alone or augmented with clinical concepts. Internal testing included 150 manually adjudicated candidate events and 344 matched non-cases. LLM-generated labels improved positive predictive value (PPV), with logistic regression achieving 78.38% PPV (95% CI, 65.71-90.70%) at an 80% probability threshold. Model recall was generally compromised when selecting a threshold for higher PPV. Direct LLM classification achieved PPVs below 45% and required substantially greater computational resources. Using LLMs for training-label generation therefore offers a more computationally efficient approach than direct LLM classification.

</details>

### [Integrating Multi-Modal Data with Large Language Model (LLM) and Retrieval-Augmented Generation (RAG) for Clinical Decision Support](https://www.medrxiv.org/content/10.64898/2026.12.15.26370449v1)
*Fathima, K.; Kim, H.-C.; Ali, H. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.15.26370449 v1 · relevance 0.10

- **In one sentence**: A system that combines XGBoost prediction models on MIMIC-IV multimodal embeddings (HAIM subset) with an LLM and retrieval-augmented generation via LangChain, backed by a GraphDB and API-based literature retrieval, to support patient-specific and general clinical queries.
- **In plain words**: Hospitals hold many kinds of patient information, such as records, doctors' notes, lab-style data and scans, and it is hard for staff to use it all at once. This paper describes a prototype decision-support tool that predicts risks (like death within 48 hours or readmission) from that data and then uses a language-model chatbot to pull in patient notes and medical literature to answer questions. The authors report prediction scores for mortality and readmission, but the text gives few details on how the chatbot's answers were checked.
- **Why it matters**: Combining risk prediction with a language model that cites retrieved evidence is an active direction in clinical AI, and it bears on how clinicians might get explanations alongside predictions. The text itself is a high-level abstract, though, so its practical value and reliability cannot be judged from it alone.
- **Background needed**: - Electronic health records (EHR): digital patient charts, including notes and measurements.
- MIMIC-IV: a public, de-identified hospital database used for research.
- HAIM: a framework for combining different data types (text, time series, images) into one representation for machine learning.
- XGBoost: a common machine learning method for prediction from tabular data.
- AUC: a 0 to 1 score for how well a model separates high-risk from low-risk cases; 0.5 is chance, 1.0 is perfect.
- Large language model (LLM): an AI system that generates text, prone to confident errors.
- Retrieval-augmented generation (RAG): the LLM is given relevant documents fetched from a database before answering, to ground its replies.
- LangChain: a software toolkit for building LLM applications; GraphDB: a database that stores linked data. · level: intermediate

<details><summary>Original abstract</summary>

Integrating multimodal data, such as electronic health records (EHR), text, time series, and medical imaging, transforms modern healthcare by delivering data-driven insights to clinicians. This paper presents an advanced Clinical Decision Support System (CDSS) leveraging the Machine Learning models, Large Language Models (LLMs), and Retrieval-Augmented Generation (RAG) methodologies through LangChain framework for real-time, evidence-based support. The system employs specialized pipelines to address patient-specific queries based on the MIMIC-IV dataset, incorporating demographics, clinical notes, and predictions from XGBoost models trained on multimodal embeddings from the HAIM subset. These models achieved strong performance, with an AUC of 0.95 for 48-hour mortality prediction, 0.93 for hospital readmission, and higher accuracies for key disease diagnoses. Length of stay predictions showed well-calibrated outputs with strong alignment between actual and predicted values. Enhanced by an RAG pipeline, the LLM dynamically retrieves data from the demographics and clinical notes pipelines which are in turn connected to a GraphDB for faster retrieval based on the HAIM IDs from the subset. It also retrieves relevant case studies and medical literature for patients based on the predicted disease label with the use of API-based retrieval to access the latest evidence-backed studies, while robust ranking ensures accurate, contextually relevant insights. The LLM also generates precise responses to general medical queries, drawing from domain-specific literature. This CDSS delivers a comprehensive solution for personalized and general clinical inquiries by integrating predictive accuracy with robust retrieval capabilities. Its potential to enhance patient outcomes and streamline workflows highlights the transformative power of AI in healthcare.

</details>

## Econometrics and applied economics

### [Formalizing fundamentals of econometrics in Lean](https://arxiv.org/abs/2612.25815)
*James Brand, Paul Goldsmith-Pinkham, Apoorva Lal* · `econ.EM` · arXiv:2612.25815v1 · relevance 0.16

- **In one sentence**: MetricsLib is a Lean 4 library formalizing core econometric results from Hansen's textbook (Chapters 2-13), including Frisch-Waugh-Lovell, central limit theorems, and GMM consistency and inference, plus three research applications.
- **In plain words**: This paper describes a computer-checked library that writes standard statistics and econometrics proofs in Lean, a program that verifies each logical step. The authors formalized many results from a widely used econometrics textbook and applied the library to three recent research results. They also report that some printed theorems needed extra assumptions or corrected conclusions to be fully correct.
- **Why it matters**: Machine-checked proofs can catch gaps in published econometric arguments and make results easier to reuse with confidence. The text does not say how widely the library is being adopted, so its broader impact is uncertain.
- **Background needed**: - Econometrics: statistical methods for estimating economic relationships from data.
- Frisch-Waugh-Lovell theorem: a result showing a regression coefficient can be computed by first removing the effect of other controls from both variables.
- GMM (generalized method of moments): an estimation approach that chooses parameters so sample averages of model conditions are close to zero.
- Consistency and central limit theorems: results saying estimates converge to true values and have approximately normal distributions in large samples.
- Lean 4: a proof assistant, a software system in which mathematical statements and proofs are written and checked by computer.
- Formalization: rewriting a mathematical proof in precise machine-readable form. · level: research-level

<details><summary>Original abstract</summary>

MetricsLib is a Lean 4 library of econometric results, developed while formalizing results from Chapters 2-13 of Bruce Hansen's Econometrics. It includes the Frisch-Waugh-Lovell theorem, central limit theorems, and consistency and inference results for generalized method of moments estimators. Research applications formalize the contamination-bias decomposition of Goldsmith-Pinkham et al. (2024), the ranking reversal condition of Lal (2024), and the identification characterization of Navjeevan et al. (2026). The development also records cases where printed theorems require additional assumptions or corrected conclusions.

</details>

### [Generalized Regression Discontinuity Extrapolation](https://arxiv.org/abs/2612.25877)
*Yu-Chin Hsu, Ying-Ying Lee, Shu Shen et al.* · `econ.EM` · arXiv:2612.25877v1 · relevance 0.10

- **In one sentence**: The paper proposes a semi-parametric method for regression discontinuity extrapolation, which estimates policy effects at points away from the running-variable cutoff, and applies it to college academic probation data from Lindo, Sanders, and Oreopoulos (2010).
- **In plain words**: The paper asks how a policy affects students who are not right at the cutoff for the policy, not just those who sit exactly on it. Here the policy is academic probation, which a university imposes when a student's grades fall below a set line. The authors extend an earlier study of this policy and report that probation makes students more likely to leave after their first year, and that this effect grows the further a student's grades fell below the line.
- **Why it matters**: Regression discontinuity designs usually only say something about people right at the cutoff, so a method that extends their reach to nearby students could matter for many policy evaluations. The abstract says the approach rests on weaker assumptions than earlier work and reduces to the classic estimate as the distance from the cutoff shrinks; the text does not show how it performs beyond this one application.
- **Background needed**: - Regression discontinuity (RD): a method that compares outcomes just above and just below a cutoff on a score (the "running variable") to estimate a policy's effect at that cutoff.
- Extrapolation: using the data and assumptions to estimate effects at points farther from the cutoff, where there are fewer comparable observations and the answer depends more on modeling choices.
- Semi-parametric: a model that makes some assumptions about shape (parametric) and leaves other parts flexible (nonparametric).
- Academic probation: a status given to university students whose grade average falls below a threshold, often with consequences for continuing studies.
- First-year and second-year GPA: grade point averages used as the running variable and as an outcome, measured in grade points. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the identification and estimation of regression discontinuity (RD) extrapolation processes that measure policy effects away from the running variable cutoff. Our proposed semi-parametric identification strategy uses weaker assumptions than those previously adopted in the literature and, at the same time, enjoys a new robustness property of reducing to classic nonparametric RD identification when the magnitude of extrapolation goes to zero. We apply our proposed method to extend the empirical analysis in Lindo, Sanders, and Oreopoulos (2010) on college academic probation to students who are not exactly at the probation GPA cutoff. We find that probation increases the probability of leaving university after the first year. This discouragement effect, which Lindo et al. (2010) documented at the cutoff, becomes larger as students' first-year GPA falls further below the probation cutoff. In contrast, the improvement in the second-year GPA of students who stay in college after being placed on probation is statistically significant only for students within about 0.2 to 0.25 grade points of the cutoff.

</details>

## Economic theory

### [Consumer Profiling via Information Design](https://arxiv.org/abs/2612.25569)
*Itay P. Fainmesser, Andrea Galeotti, Ruslan Momot et al.* · `econ.TH` · arXiv:2612.25569v1 · relevance 0.14

- **In one sentence**: A theory paper modeling a platform that learns consumer valuations from purchase histories and uses information design to shape successive short-lived sellers' prices, characterizing what it can learn and the attainable consumer/producer surplus trade-offs as the platform becomes arbitrarily patient.
- **In plain words**: This paper looks at a platform that tracks what consumers buy and then chooses what information to pass on to sellers who come and go. Because the sellers' prices change what consumers buy, the platform gets new purchase data and can build better profiles over time. The authors find that with short-lived consumers, the platform can learn how much people value the product only when that value is below a certain threshold, but it cannot tell apart valuations above it.</plain>
<parameter name="why">It addresses how data collection and the disclosure of information can reshape prices and who gains from them, a question relevant to debates on personalized pricing and data markets. The text is a short abstract, so the specific model assumptions and how far the results extend are not visible here.</why>
<parameter name="background">- Information design: choosing what information to reveal to others (here, sellers) to influence their decisions.
- Consumer profiling: building a model of each buyer's willingness to pay from their past purchases.
- Valuation: the most a consumer would be willing to pay for the product.
- Short-lived vs. long-lived consumers: short-lived ones care only about the current purchase; long-lived ones consider future purchases too.
- Consumer and producer surplus: the gains to buyers and to sellers from trade.
- Arbitrarily patient: the platform places nearly equal weight on the future, a limiting case often used in dynamic models.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

A platform profiles consumers using their purchase histories and selectively discloses information to successive short-lived sellers. By shaping sellers' prices, the platform generates new purchase data and improves its profiles. With short-lived consumers, the platform can learn valuations below a threshold but cannot distinguish valuations above it. The threshold is the lowest price that sellers would not want to raise for any consumer, even if they knew that all consumers would accept it. With long-lived consumers, the platform can learn every valuation. We also characterize attainable combinations of consumer and producer surplus as the platform becomes arbitrarily patient.

</details>

### [Correlated Equilibrium: Anything Goes](https://arxiv.org/abs/2612.26748)
*Yu Awaya, Vijay Krishna* · `econ.TH` · arXiv:2612.26748v1 · relevance 0.14

- **In one sentence**: The paper's text states that almost every joint distribution over actions is a strict correlated equilibrium of some common-interest game, a claim about how much freedom correlated equilibria allow.
- **In plain words**: In game theory, players sometimes take cues from a shared random signal, like a referee who privately suggests moves. This paper's claim is that, for nearly any pattern of joint play you could write down, there is a game where all players have the same payoffs and that pattern is a stable way to play. The text is only a one-line summary, so the details of the construction and proof are not available here.
- **Why it matters**: It suggests correlated equilibrium, a solution concept used widely in economics, is far less restrictive than it might look, since almost any joint outcome can be supported. Whether this changes how economists apply it is not something the text shows.
- **Background needed**: - Game: a situation where several decision-makers each choose actions and get payoffs that depend on everyone's choices.
- Common-interest game: all players receive the same payoff, so their goals align.
- Joint distribution: a probability pattern over everyone's actions taken together.
- Correlated equilibrium: a set of recommendations from a shared signal such that no player gains by ignoring its own recommendation, given what it reveals.
- Strict: no player is exactly indifferent between following and deviating. · level: research-level

<details><summary>Original abstract</summary>

Almost every joint distribution is a strict correlated equilibrium of a common-interest game.

</details>

## Game theory and algorithmic economics

### [Online Fair Division with Unreliable Predictions](https://arxiv.org/abs/2612.26547)
*Tianqi Chen* · `cs.GT` · arXiv:2612.26547v1 · relevance 0.16

- **In one sentence**: Studies deterministic online fair division of indivisible goods with multiplicatively erroneous predictions, giving tight smoothness and robustness trade-offs for PROP1, a 1/3-consistent MMS algorithm with optimal smoothness for fixed n, and optimal smoothness for EFX.
- **In plain words**: The paper looks at how to split a stream of items among a few people when the items arrive one at a time and each must be handed out right away, without later changes. The allocator is given forecasts of how much each person values the items, but those forecasts can be off by up to a factor E that is unknown. The authors work out how well an allocation method can do under different accuracy levels of the forecasts, and how much the forecast errors can hurt it in the worst case.
- **Why it matters**: Fairness guarantees for online allocation are hard to get when a method must be safe against bad input, and this work sets out precise limits on how much a prediction can help. It is of interest to researchers in algorithmic fairness and learning-augmented algorithms; the text alone does not show its wider practical impact.
- **Background needed**: - Fair division: splitting goods among agents so each feels they got a fair share, e.g. proportionality (PROP1), envy-freeness up to one good (EFX), and maximin share (MMS).
- Online setting: goods arrive one by one and each must be assigned immediately and irrevocably.
- Additive valuations: an agent's value for a bundle is the sum of its item values.
- Learning-augmented algorithms: methods that use predictions, judged by consistency (performance when predictions are accurate), robustness (worst-case performance when they are wrong), and smoothness (how performance degrades as error grows).
- Multiplicative error E: predictions may be off by a factor between 1/E and E.
- Asymptotic notation (Theta, ln): describes growth rates up to constant factors. · level: research-level

<details><summary>Original abstract</summary>

We study deterministic online fair division among $n \ge 2$ agents with nonnegative additive valuations, where $m$ indivisible goods arrive in arbitrary order and are assigned irrevocably as their values are revealed. The algorithm receives predictions of each agent's total value or her value for each good, with two-sided multiplicative error at most $E$ for some unknown $E \ge 1$. For proportionality up to one good (PROP1) with predicted totals and fixed $n$, we simultaneously achieve optimal smoothness $\Theta(1/\ln\ln E)$ and robustness $\Theta(1/\ln m)$ at any fixed consistency level $0 < c < 1$, but exact consistency rules out both rates. With item-value predictions, we design a $1/3$-consistent algorithm for the maximin share (MMS) that achieves optimal smoothness $\Theta(1/E)$ for fixed $n$. For envy-freeness up to any good (EFX), the optimal smoothness is $\Theta(1/E^2)$.

</details>

### [Fair Division with Soft Conflicts](https://arxiv.org/abs/2602.20929)
*Hirotaka Yoneda, Masataka Yoneda* · `cs.GT` · arXiv:2602.20929v2 · relevance 0.16

- **In one sentence**: The paper gives a deterministic linear-time algorithm for EF1 fair division of indivisible goods under soft pairwise conflicts (graph edges), achieving at most |E|/n + o(|E|) conflict violations for n ≥ 3 agents with general additive valuations, and an |E|/n bound for identical valuations or two agents, via a new "geometric balancer" framework extending Biswas and Barman (2018).
- **In plain words**: The paper studies how to split a set of indivisible items among several people when some pairs of items should ideally not go to the same person. Such conflicts are "soft": they may be broken, but the authors want to keep the number of broken pairs small while making sure no one envies another by more than one item. They describe a fast, deterministic method that achieves this, and show the number of broken pairs is close to a stated worst-case target.</plain>
<parameter name="why">Fair division with conflicts models real allocation problems where some items cannot comfortably be bundled together, so the trade-off between fairness and conflict is practically relevant. The text gives a matching worst-case bound for the leading term, which suggests the result is tight in that respect, but its wider impact beyond this line of theory is not discussed in the text.</plain>
<parameter name="background">- Fair division: allocating indivisible goods among agents with additive valuations (each agent values a bundle as the sum of its items).
- EF1 (envy-free up to one good): no agent would prefer another's bundle after removing at most one item from it.
- Conflict graph: items are vertices and a conflict is an edge; a "violation" is an edge whose two endpoints land with the same agent.
- Biswas and Barman (2018): prior algorithmic framework for EF1 allocations that this work generalizes.
- Big-O notation: |E|/n + o(|E|) means the excess over |E|/n is a lower-order term as the graph grows.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We study fair division of indivisible goods with conflicts between pairs of goods, represented by a graph $G = (V, E)$. We consider "soft" conflicts: assigning two adjacent goods to the same agent is allowed, but we seek allocations that are envy-free up to one good (EF1) while keeping the number of such conflict violations small. We propose a deterministic linear-time algorithm for general additive valuations that finds an EF1 allocation with at most $|E|/n + o(|E|)$ violations, for any constant number of agents $n \geq 3$. The leading term $|E|/n$ matches the worst-case bound on the number of violations. To solve this, we substantially extend the framework of Biswas and Barman (2018) and propose a novel framework, geometric balancer, that controls the number of violations by a geometric "closest points" argument. For identical additive valuations and general additive valuations with two agents, we propose a simple algorithm that finds an EF1 allocation with at most $|E|/n$ violations.

</details>

## Mathematical finance

### [Robust hedging of variance-budget claims with fixed-date variance options](https://arxiv.org/abs/2612.26659)
*Wenqing Zhang* · `q-fin.MF` · arXiv:2612.26659v1 · relevance 0.06

- **In one sentence**: The paper studies robust superhedging of an equity claim that pays once accumulated variance hits a budget, when the hedger can only trade the stock until its stopping time and can use variance options settling on fixed dates, characterizing attainable joint laws and calibration under an interior condition.
- **In plain words**: The paper looks at a payoff tied to how much a stock's price has jumped around, which pays out once a running total of that variance reaches a set budget. Stock trading stops at some point, but the related variance options settle on fixed dates, so the hedger has to cover both. The authors describe which combinations of timing and final stock price are possible, give an exact step-by-step method for a finite set of dates, and show how to fit such models to market option prices.
- **Why it matters**: Hedging payoffs that depend on variance is central to pricing volatility products, and the question of how fixed-date variance options can or cannot reduce superhedging prices bears on how such products are priced in practice. The text does not indicate its wider impact or any comparison with prior work, so its significance beyond this setting is unclear.
- **Background needed**: - Variance: a measure of how much a price fluctuates over time; a variance option pays based on realized variance.
- Superhedging: finding the cheapest portfolio of tradable assets guaranteed to cover a payoff in every scenario, without assuming one particular price model.
- Robust approach: pricing that works across many possible models rather than one assumed model.
- Stopping time (maturity): a random time when the stock trading ends, determined by when the variance budget is reached.
- Joint law: the combined probability distribution of two quantities, here the maturity time and terminal stock price.
- Calibration: adjusting a model so it reproduces observed market option prices.
- Interior condition: a technical requirement that quote vectors lie strictly inside the set of attainable prices. · level: research-level

<details><summary>Original abstract</summary>

An equity claim pays when accumulated variance reaches a budget. Stock trading then ends, but variance options settle on fixed dates. We characterize attainable joint laws of maturity and terminal stock price and derive an exact recursion for finitely many maturities. For options settling at or after the latest maturity, we characterize compatible maturity laws and extend every admissible stock and clock model with such a law to fit the quotes. Under an interior condition on attainable quote vectors, calibrated expectations converge, whereas sampled variance-option portfolios give no reduction in superhedging prices on sufficiently fine grids.

</details>

### [Decoupled Schur Allocation: A Two-Channel Bridge between Risk Parity and Minimum Variance](https://arxiv.org/abs/2612.25190)
*Petar Kne\v{z}evi\'c, Petra Posedel \v{S}imovi\'c* · `q-fin.PM` · arXiv:2612.25190v1 · relevance 0.05

- **In one sentence**: A two-parameter recursive portfolio scheme that interpolates between hierarchical risk parity and unconstrained minimum-variance allocation, studying its exact endpoint recovery, spectral bounds, normalization failures on a one-parameter diagonal, and out-of-sample volatility results across seven empirical universes.
- **In plain words**: This paper studies a way of splitting money across investments so that it sits between two known strategies: one that spreads risk evenly across groups of assets, and one that simply aims for the lowest overall price swing (volatility). The authors prove the scheme reproduces both endpoint strategies exactly and show that, for some parameter settings, the usual step of scaling weights to sum to 100% can fail. Tested on seven groups of real assets, the best hand-picked setting lowered volatility compared with the benchmark, but the gain from an intermediate setting was significant in only one group and did not hold up after correcting for testing several groups.
- **Why it matters**: It offers a mathematical link between two widely used portfolio methods, and it is candid that the empirical gains are selected after the fact and weaken under leverage limits. Its practical value is uncertain; the text supports interest for researchers in portfolio construction rather than a clear case for use.
- **Background needed**: - Portfolio allocation: deciding what share of money goes into each asset.
- Volatility: how much a portfolio's value swings; lower is usually treated as less risky.
- Minimum-variance portfolio: the mix of assets with the smallest possible volatility, given their historical covariances.
- Risk parity / hierarchical risk parity (HRP): methods that spread risk roughly evenly, using a tree that clusters similar assets.
- Covariance matrix: a table of how pairs of assets have moved together.
- Schur complement: a matrix operation that removes one asset's influence from the rest, used here in a recursive step.
- Normalization: rescaling weights so they sum to 1 (fully invested).
- Leverage constraint: a limit on borrowing or on weights exceeding 100% or going negative.
- Multiple-comparison correction: adjusting significance levels when many groups are tested at once. · level: research-level

<details><summary>Original abstract</summary>

We study a recursive allocation scheme that connects hierarchical risk parity with the unconstrained minimum-variance portfolio. The construction propagates a Schur-complement covariance and a residualized target separately, allowing the deformation of the risk metric and the residualization of the target to be controlled by two parameters. For the specified recursion, we prove exact recovery of both endpoints, spectral bounds at every depth and real-analyticity of the unnormalized allocation. Budget normalization can nevertheless fail at finitely many points on the one-parameter diagonal. We characterize this failure for two assets and show that, when target residualization is switched off, the portfolio is strictly long-only for every value of the metric parameter. Numerical experiments distinguish this normalization mechanism from deterioration in matrix conditioning. In a study of seven empirical universes, the best retrospectively selected diagonal allocation reduces volatility relative to the tree-matched HRP benchmark by 7.4% to 40.0%. An interior parameter improves significantly on minimum variance within one universe, although the finding does not remain significant after correction across universes. Leverage constraints remove much of the improvement in several cases. The results clarify both the mathematical connection between hierarchical and minimum-variance allocation and the conditions under which an intermediate allocation can be useful.

</details>

## Financial markets

### [Oligopolistic Kyle Models: Discrete-Time Limits and Continuous-Time Admissibility](https://arxiv.org/abs/2612.25661)
*Seongjin Kim, Jin Hyuk Choi, Byung Hwa Lim* · `q-fin.TR` · arXiv:2612.25661v1 · relevance 0.06

- **In one sentence**: Studies Kyle-type insider-trading models with several competing market makers, proving existence and uniqueness of linear equilibria in discrete time, deriving convergence rates, and showing that continuous-time equilibria arise as limits of discrete ones under a finite-variation restriction on the informed trader's strategies.
- **In plain words**: This paper looks at a standard model of how prices form in a market where one trader knows some private information and several market makers set prices against the order flow. The authors show that the model has a well-defined solution when trading happens in discrete steps, and they check how quickly that solution settles as the number of steps grows. For continuous-time trading, where the simple price formulas break down, they describe equilibria through a belief process and show that the continuous-time versions are the limits of the discrete-time ones.
- **Why it matters**: The text reports that the continuous-time version needs a restriction on the informed trader's strategies, and that this restriction can be justified by whether noise trading is observable. It also reports that with several market makers, prices show temporary price impact and negative autocorrelation, and that the restriction moves profits from the informed trader to the market makers. The text does not say how these results compare with other work, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Kyle model: a standard game-theoretic model of a market with an informed trader, uninformed "noise" traders, and market makers who set prices from total order flow.
- Linear equilibrium: a solution in which prices and trades are linear functions of the underlying random quantities.
- Discrete time vs. continuous time: trading in fixed steps versus at every instant; the paper takes the number of steps to infinity.
- Belief process: a random process describing market makers' evolving estimate of the hidden information.
- Finite variation: a smoothness condition on a path, meaning its total up-and-down movement is finite; a martingale component is a random, unpredictable drift with zero expected change.
- Price impact and autocorrelation: a trade moves the price, and price changes are correlated with earlier changes (here, negatively). · level: research-level

<details><summary>Original abstract</summary>

We study Kyle-type models with imperfect competition among market makers. In discrete time we prove existence and uniqueness of linear equilibria both when the informed trader observes noise trades and when noise is not observable, and we derive explicit convergence rates as the number of trading periods increases. To resolve the ill-posedness of prices in continuous time, we formulate equilibria in terms of a belief process, obtaining two versions depending on admissibility, namely the finite-variation restriction on the informed trader's strategy class and the unrestricted case with a martingale component. We show that the continuous-time equilibria arise as precise limits of their discrete-time counterparts, thereby giving the finite-variation restriction an informational foundation based on noise observability. Under imperfect competition, temporary price impact and negative autocorrelation arise, and admissibility shifts profits from the informed trader to market makers.

</details>

### [On the Geometry of Signal-Driven Allocations: Between Mean-Variance and Isotropy](https://arxiv.org/abs/2612.26674)
*Louis Jeannerod, Maxime Lapides, Florent Segonne* · `q-fin.PM` · arXiv:2612.26674v1 · relevance 0.05

- **In one sentence**: The paper places several robust signal-driven portfolio allocations (Mean-Variance, Eigenrisk Parity, Geometric-Mean, Principal Portfolios, and a new Isotropic-Mean) in a single whitened-coordinate geometry, where risk, expected return and diversification can be compared, and derives a family trading return against diversification.
- **In plain words**: Investment portfolios built from predictive signals (forecasts of which assets will do well) tend to be fragile, because small errors in those forecasts get magnified and pile risk into a few directions. This paper takes several existing fixes, each developed separately in its own mathematical language, and shows they can be described as different points in one common framework. It also proposes a new allocation, the Isotropic-Mean, which sits between the classic Mean-Variance approach and a fully spread-out, evenly diversified allocation.
- **Why it matters**: It offers a common language for comparing portfolio methods that were previously hard to put side by side, which may help practitioners and researchers choose among them. The results are purely theoretical under idealized assumptions (known covariances, Gaussian returns) and the text explicitly makes no claim about real out-of-sample performance, so its practical value is not yet established.
- **Background needed**: - Portfolio allocation: deciding how much capital to put into each asset.
- Mean-Variance: the classic approach that balances expected return against risk (variance), using the inverse of the covariance matrix (how assets move together).
- Predictive signals: forecasts or indicators used to guess future returns.
- Whitening: a change of coordinates that removes correlations between assets so they can be treated on equal footing.
- Diversification measures: anisotropy (how unevenly risk is spread across directions) and the effective number of bets (roughly how many independent sources of risk a portfolio really has).
- Isotropic: spread evenly across all directions; a partial isometry is a map that preserves lengths along some directions and may collapse others.
- Population results: stated for the true underlying quantities, not estimated from data; out-of-sample means performance on new, unseen data. · level: research-level

<details><summary>Original abstract</summary>

Mean-Variance portfolios constructed from predictive signals are notoriously fragile: correlated signal errors are amplified by inverse covariances, concentrating risk on the modes most exposed to mis-specification. Several allocations have been proposed to make signal-driven portfolios more robust, each derived from its own argument and written in its own coordinates, which makes them hard to compare. We show that they can be interpreted as points of one geometry. In whitened coordinates a strategy linear in the signals is a single matrix, whose norm is its risk and whose alignment with the normalized predictability matrix is its expected return, and diversification, measured by the anisotropy or by an effective number of bets, no longer depends on the asset basis. In this setting, Mean-Variance, Eigenrisk Parity (ERP), the Geometric-Mean allocation and Principal Portfolios differ by their frame and by the weights they place in it, relative to the canonical directions and correlations of the predictability matrix. The isotropic allocations are the partial isometries. The best-aligned one, the Isotropic-Mean, extends ERP to more signals than assets, removes its dependence on the asset basis, and coincides with Principal Portfolios when the bounding ball is drawn in whitened coordinates. Between Mean-Variance and the Isotropic-Mean, a family of allocations trades expected return against diversification; each member reduces to $n$ scalar equations, cubics for Isotropy-Regularized Mean-Variance (IRMV). The results are stated in population, under Gaussian assumptions and with the covariances and the predictability taken as known. They are illustrated on a worked example and make no claim on out-of-sample performance.

</details>

## Signal processing

### [K-Radar+: 4D Radar Raw ADC Dataset and Array-Informed Network for Autonomous Driving](https://arxiv.org/abs/2612.25174)
*Dong-Hee Paek, Seung-Hyun Song, Woong-Chan Byun et al.* · `eess.SP` · arXiv:2612.25174v1 · relevance 0.13

- **In one sentence**: The paper releases K-Radar+, a 4D radar dataset with raw ADC samples plus antenna-array geometry and phase calibration, and proposes 4DRAIN, an end-to-end radar detector whose beamforming is conditioned on explicit array coordinates.
- **In plain words**: Self-driving cars use radar, a sensor that bounces radio waves off objects and still works in fog, rain, and snow when cameras and laser sensors struggle. Most public radar datasets only give processed outputs, which throw away the raw signal and the information about the antenna layout. This paper releases a dataset that keeps the raw signal and the antenna geometry, and builds a neural network that uses that layout directly to detect objects.
- **Why it matters**: Keeping the raw radar signal and the antenna layout lets a learning system use information that processed datasets discard, which may matter for bad-weather perception in driving. The text reports a 7.0% gain in 3D mean average precision over prior radar networks and performance comparable to LiDAR- and camera-based detectors, but these are the paper's own results and have not been independently checked here.
- **Background needed**: - Radar: sends radio waves and measures echoes; 4D adds elevation and speed to range and direction.
- ADC (analog-to-digital converter): the stage that turns the received analog signal into digital samples; raw ADC data is the earliest usable form.
- Antenna array: a set of receiving antennas whose spacing and positions let the system work out the direction of an echo.
- Beamforming: combining signals from many antennas to focus on a chosen direction.
- Phase: the timing offset of a wave; keeping it preserves directional information.
- Steering basis: the set of expected phase patterns for each direction, used to focus the array.
- mAP (mean average precision): a standard score for how well objects are detected and localized; higher is better.
- LiDAR: a laser-based range sensor. · level: research-level

<details><summary>Original abstract</summary>

Four-dimensional (4D) radar remains robust under adverse weather that degrades cameras and LiDAR, yet most public datasets are tapped far downstream of the signal-processing chain---point clouds or power-only tensors---irreversibly discarding phase and any use of the antenna array. This paper presents two contributions built on one principle: expose the array physics to learning. (1) We release K-Radar+, a multimodal 4D radar dataset spanning four weather conditions and, to our knowledge, the first to provide raw analog-to-digital-converter (ADC) samples with explicit array information (antenna-array coordinates and phase calibration)---a $39.5 \times 43.5\,\lambda$ aperture delivering truly 4D imaging. (2) We propose the 4D Radar Array-Informed Network (4DRAIN), to our knowledge the first fully end-to-end 4D radar detector whose beamforming is driven by explicit antenna-array coordinates: Array-Informed Neural Beamforming (AINB) injects the released array information through parameter-free operations, and learns only a zero-initialized Residual Steering (RS) on the physical steering basis. 4DRAIN improves ${\rm mAP}_{3D}$ by $7.0\%$ over prior radar networks and performs comparably to LiDAR- and camera-based detectors. Because the array is an explicit input, a single trained 4DRAIN serves both the standard and a $180^\circ$-rolled mounting by switching only the antenna-array coordinates. K-Radar+ and all code will be publicly available.

</details>

### [Gait-Aware Signal Processing Approach to Wrist PPG Heart Rate Estimation with Per-Second Confidence](https://arxiv.org/abs/2612.26273)
*Mahdi Pirayesh Shirazi Nejad, MohammadNavid Tarighat, Ning Miao et al.* · `eess.SP` · arXiv:2612.26273v1 · relevance 0.11

- **In one sentence**: WFPV-GA extends the Wiener filter and phase vocoder method for wrist PPG heart rate with a gait-cancellation module, an HMM tracker, and a per-second confidence output, evaluated without training data against ECG on several datasets.
- **In plain words**: Smartwatches estimate heart rate from light reflected off the skin, but during walking and running the arm and footstep motions create light signals that look like the heartbeat, so the readings often fail. This paper describes a method that detects walking from the accelerometer, removes the signal parts tied to the motion, and tracks heart rate over time, also reporting how confident it is each second. On the test sets described, it gave errors of about 2 to 5 beats per minute and was more accurate than the watch and wristband readings it was compared against on the same windows.
- **Why it matters**: Heart rate during movement is a common weak spot of wrist wearables, and a per-second confidence signal could help decide when to trust a reading. The method needs no training data, which may make it easier to adopt, but the results come from a small set of participants and specific datasets, so generalization is not yet established.
- **Background needed**: - Photoplethysmography (PPG): an optical sensor that detects blood-volume changes under the skin, used in smartwatches to estimate pulse.
- Electrocardiogram (ECG): an electrical recording of the heart, used here as the reference ("ground truth").
- Accelerometer: a motion sensor; here it is used to detect walking and running.
- Motion artifact: unwanted signal caused by movement, which can mimic the heartbeat.
- Wiener filter and phase vocoder: signal-processing tools for separating and tracking a periodic component over time.
- Hidden Markov model (HMM): a statistical model that tracks a hidden state (here, heart rate) from noisy observations, with a prior that encodes expected changes.
- BPM: beats per minute; MAE: mean absolute error, the average size of the mistake. · level: research-level

<details><summary>Original abstract</summary>

Wrist photoplethysmography (PPG) gives a reliable heart rate (HR) at rest, but it often fails during walking and running, when arm swing and foot strikes produce optical components close to the cardiac frequency. Most estimators also never indicate when a value is likely to be wrong. We present WFPV-GA, which needs no training data and extends the Wiener filter and phase vocoder (WFPV) method with a gait module that detects walking from the accelerometer, cancels the PPG components locked to the gait phase, and tracks HR with a hidden Markov model whose prior lets HR rise faster than it falls. The posterior of this model gives a confidence every second, and WFPV-GA reports a value only when it passes the WFPV rejection gate and its confidence is at least 0.5. One parameter setting, designed on 11 GalaxyPPG participants, was tested against ECG on 12 unseen GalaxyPPG participants, the IEEE Signal Processing Cup 2015 training and test sets, and PPG-DaLiA, giving mean absolute errors of 2.19, 2.05, 2.47 and 5.06 BPM with 81%, 94%, 63% and 67% of windows reported. On seconds where both reported, WFPV-GA was more accurate than the Samsung Galaxy Watch's own HR for all 12 test participants (1.68 vs. 3.22 BPM), and on the treadmill it gave a value within 10 BPM of the ECG in 66% of seconds against 26% for the watch. On PPG-DaLiA it was more accurate than the Empatica E4's own HR on the same windows for 14 of 15 participants (5.06 vs. 9.14 BPM), and 88% of its values were within 10 BPM of the ECG, against 69% for the E4.

</details>

## Audio and speech

### [AcousticCompass: Matched Representations Reveal Gain Direction in Audio Language Models](https://arxiv.org/abs/2612.26262)
*Jiaming Li, Zilu Zong, Xin Deng* · `cs.SD` · arXiv:2612.26262v1 · relevance 0.24

- **In one sentence**: AcousticCompass probes frozen audio language models for gain (loudness) direction by comparing matched recording pairs through state differences or order-sensitive paired representations, rather than single hidden states.
- **In plain words**: The paper asks whether AI models that listen to audio internally encode which of two recordings is louder. The authors argue that loudness direction only makes sense relative to a reference recording, so they compare matched pairs of recordings instead of looking at one internal snapshot. Across two frozen models and two speech datasets, the paired methods identified direction far more reliably than single-snapshot methods.
- **Why it matters**: It shows that how a probe is set up can change what appears to be encoded inside a model, which matters for interpreting audio models. The text also reports that the models' own explicit A/B loudness answers stay near chance despite high probe accuracy, a gap worth examining; the broader implications are not stated in the text.
- **Background needed**: - Audio language model: an AI system that takes sound (often speech) as input and processes it with a neural network.
- Hidden state: the internal numerical representation a network produces at some layer; a "probe" is a simple classifier trained on these numbers to test what information they contain.
- Frozen model: the network's weights are not changed during the experiment.
- Gain: the amplitude or volume change applied to a recording; gain direction means whether one recording is louder or quieter than another.
- Matched recordings: pairs of versions of the same underlying audio that differ only in the gain condition.
- Within-class variance ratio: a measure of how spread out the data is within each category, scaled for gain; the paper reports the order-sensitive component's ratio as 0.80–1.07%.
- A/B judgment: a direct question asking the model which of two clips is louder. · level: research-level

<details><summary>Original abstract</summary>

Gain direction is defined relative to a source recording, yet acoustic probes often use a single hidden state. We introduce AcousticCompass, which compares matched recordings through independent state differences or order-sensitive paired representations. Across two frozen Audio Language Models and two speech corpora, matched probes achieve 82.79--97.71% accuracy versus 53.36--64.05% for single-state probes. The order-sensitive component has a scale-corrected within-class variance ratio of 0.80--1.07%. Despite high probe accuracy, the models' native A/B loudness judgments remain near chance.

</details>

### [Deepfake Speech Detection in German: The Effects of Bona Fide Speech Sources and Synthesis Methods](https://arxiv.org/abs/2612.25574)
*Ad\'ela Skryjov\'a, Lam Pham, David Fischinger et al.* · `cs.SD` · arXiv:2612.25574v1 · relevance 0.10

- **In one sentence**: A survey and cross-dataset study of German deepfake speech detection, showing how bona fide speech sources and synthesis methods in training data affect a WavLM-based detector's generalization, and how the decision threshold should be chosen.
- **In plain words**: This paper looks at software that tells real human voices apart from AI-generated fake speech, focusing on German. The authors trained a detector on two German datasets, then tested it on five other collections to see what makes it work on unfamiliar audio. They found that training data should cover many kinds of fake-speech generators and many sources of real speech, and that the cutoff score used to label a clip as fake should be chosen by checking performance across several datasets.
- **Why it matters**: Voice deepfakes can be used for fraud and impersonation, so detectors that hold up outside their training data matter. The paper's practical advice on training data and threshold choice may be useful for anyone building or evaluating such tools, though the text alone does not show how well these findings carry over to other languages.
- **Background needed**: - Deepfake speech: audio generated or altered by AI to sound like a specific real or synthetic voice.
- Bona fide speech: genuine, human-recorded speech used as the "real" class.
- Detector: a machine-learning model that classifies audio as real or fake.
- WavLM-Large: a large pretrained speech model used as the detector's base.
- Generalization: how well a model performs on data different from what it was trained on.
- Equal error rate (EER): the error rate at the point where false alarms and misses are equal; lower is better.
- Decision threshold: the score cutoff that turns a detector's output into a real-or-fake label. · level: intermediate

<details><summary>Original abstract</summary>

German-language benchmarks for deepfake speech detection differ in their sources of bona fide speech and in the methods used to generate spoofed utterances. We therefore survey publicly available benchmarks that include German speech and investigate how these differences affect detector performance across speech sources, synthesis methods, datasets, and languages. To this end, we first train a WavLM-Large-based detector with attentive statistics pooling, cross entropy loss, and center contrastive loss on the German subsets of ML-DF and CVoiceFake, both separately and jointly. We then evaluate the proposed models on diverse datasets and corpus of SCDF, HQ-MPSD, XMAD-Bench, TUDA-De corpus, and RVG1 corpus. Through extensive experiments, we identify two key factors in training a generalizable model for deepfake speech detection. First, the training dataset should encompass a diverse range of generator types and bona fide speech sources. Second, the decision threshold for inference should be selected after evaluating the model on different datasets and thoroughly analyzing the equal error rates (EERs) and their corresponding thresholds.

</details>

## Control systems

### [Extending geometric integrators to control systems -- an example study](https://arxiv.org/abs/2612.25172)
*Oscar Cosserat, Damiano Rigo, Vladimir Salnikov* · `math.OC` · arXiv:2612.25172v1 · relevance 0.16

- **In one sentence**: The paper examines how geometric numerical integrators, designed to preserve the structure of a free (uncontrolled) system, can be extended to control systems, and reports on a simple low-dimensional example with an unstable trajectory.
- **In plain words**: Computers simulate how physical systems change over time by taking small steps, and those step-by-step methods can drift away from the true behaviour. This paper looks at simulating systems that are being steered by a control input, such as a robot or a regulated process. The authors test a simple, low-dimensional example where the trajectory is unstable, and report that the structure-preserving methods, originally built for systems without control, outperform the standard methods once a control is added.
- **Why it matters**: Simulating controlled systems accurately matters for designing and testing controllers, and the text suggests structure-preserving methods may carry over usefully to that setting. The text is only an abstract-level summary of one example, so it does not show how general the advantage is.
- **Background needed**: - Numerical integrator: a method that approximates a system's evolution over time in discrete steps.
- Geometric (structure-preserving) integrator: a method designed to keep certain mathematical properties of the system, such as energy or volume, intact over long simulations.
- Control system: a system whose behaviour is influenced by an input chosen to achieve a goal.
- Unstable trajectory: a path that diverges sharply when slightly disturbed, so small numerical errors can grow quickly.
- Free system: the same system with no control input applied. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study control systems in the context of geometric integrators. On a simple low dimensional example admitting an unstable trajectory, we observe that geometric numerical methods --- adapted for a free system --- also perform better than the classical ones after adding a control.

</details>

### [Constrained Regulation of DC-DC Power Converters under Constant Power Load/Supply via Reciprocal Barrier Functions](https://arxiv.org/abs/2612.25867)
*Grigoris Michos, Christos K. Verginis* · `eess.SY` · arXiv:2612.25867v1 · relevance 0.14

- **In one sentence**: The paper proposes a control method using reciprocal barrier functions to keep the current and voltage of DC-DC power converters within safe bounds under constant power load/supply, without assuming the two subsystems operate on separate time scales.
- **In plain words**: Power converters are circuits that change one DC voltage into another, and they can be destabilized when a connected load or source draws or supplies a roughly constant power that fluctuates. This paper designs a controller that keeps the internal currents from exceeding safe limits and keeps the output voltage close to its rated value. The authors claim to prove boundedness and stability with the current and voltage changing at similar speeds, and they test the method in two simulations with sinusoidal and step changes in demand.
- **Why it matters**: Constant power loads are a known stability problem in DC microgrids and electric vehicle or battery systems, so a controller that enforces hard limits on current and voltage is relevant to those settings. The text does not show hardware tests or comparisons with other controllers, so its practical reach is unclear from this text alone.
- **Background needed**: - DC-DC converter: an electronic circuit that converts one direct-current voltage to another.
- Constant power load (CPL): a device that draws roughly fixed power, so when voltage drops its current rises, which can cause instability.
- State constraints: limits that certain internal quantities (such as current or voltage) must stay within.
- Barrier function: a mathematical term that grows without bound near a limit, used to keep a system inside a safe region; the reciprocal form is one specific choice.
- Time-scale separation: the common simplification that one part of a system is much faster than another; this paper explicitly avoids it.
- Boundedness and stability: the system's variables stay within limits and settle rather than drift or blow up. · level: research-level

<details><summary>Original abstract</summary>

This paper considers the regulation problem of DC-DC power converters subject to state constraints and under the destabilizing effect of fluctuating constant power load/supply. We propose a novel control methodology that employs a reciprocal barrier function transformation to enforce boundedness of the state trajectories within the desired operating region. Contrary to quasi-steady-state approaches, we do not assume time scale separation between the current and voltage subsystems; instead, we rigorously prove boundedness and stability with the states operating with similar time constants. This allows the formulation of sufficient boundary conditions on the tuning parameters that guarantee both overcurrent protection and bounded voltage deviations from the rated value. The efficiency of the proposed control approach is illustrated in two simulation scenarios, adopting both sinusoidal and step variations of the output demand/supply.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 64 | 64 | 2 |
| Differential geometry | 40 | 40 | 2 |
| Partial differential equations | 90 | 90 | 2 |
| Harmonic analysis | 55 | 55 | 2 |
| Complex analysis | 17 | 17 | 2 |
| Operator algebras and spectral theory | 22 | 22 | 2 |
| Algebra | 38 | 38 | 2 |
| Representation theory | 23 | 23 | 2 |
| Number theory | 46 | 45 | 2 |
| Algebraic geometry | 42 | 41 | 2 |
| Topology | 27 | 27 | 2 |
| Dynamical systems | 33 | 33 | 2 |
| Combinatorics | 100 | 100 | 2 |
| Numerical analysis | 30 | 30 | 2 |
| Logic and foundations | 11 | 11 | 2 |
| Mathematical physics | 53 | 53 | 2 |
| Optimization and control | 57 | 57 | 2 |
| Statistics theory | 26 | 26 | 2 |
| Statistical methods and applications | 58 | 58 | 2 |
| AI industry news | 59 | 54 | 5 |
| Model architectures and training | 68 | 68 | 2 |
| Machine learning theory | 16 | 16 | 2 |
| Large language models | 54 | 54 | 2 |
| Computer vision | 161 | 161 | 2 |
| Reinforcement learning | 29 | 29 | 2 |
| AI safety and alignment | 32 | 32 | 2 |
| Interpretability | 3 | 3 | 2 |
| AI for mathematics | 13 | 13 | 2 |
| Robotics and embodied AI | 100 | 100 | 2 |
| Security and cryptography | 57 | 57 | 2 |
| Algorithms and complexity | 53 | 53 | 2 |
| Programming languages and formal methods | 36 | 36 | 2 |
| Systems and networking | 57 | 57 | 2 |
| Human-computer interaction | 42 | 42 | 2 |
| Information theory | 38 | 38 | 2 |
| High-energy theory and gravity | 95 | 95 | 2 |
| Statistical physics | 42 | 41 | 2 |
| Condensed matter | 61 | 61 | 2 |
| Particle physics | 76 | 76 | 2 |
| Nuclear physics | 26 | 26 | 2 |
| Quantum information and computing | 134 | 134 | 2 |
| Optics and atomic physics | 43 | 43 | 2 |
| Fluids and plasma | 33 | 33 | 2 |
| Biological physics | 8 | 7 | 2 |
| Climate, atmosphere and Earth | 13 | 13 | 2 |
| Cosmology | 29 | 29 | 2 |
| Galaxies | 53 | 53 | 2 |
| Exoplanets and planetary science | 19 | 19 | 2 |
| High-energy astrophysics | 33 | 33 | 2 |
| Stars and the Sun | 28 | 28 | 2 |
| Chemical physics | 17 | 17 | 2 |
| Materials science | 55 | 55 | 2 |
| Soft matter and polymers | 12 | 12 | 2 |
| AI for chemistry and materials | 21 | 21 | 2 |
| Biochemistry | 39 | 35 | 2 |
| Pharmacology and drug discovery | 8 | 5 | 0 |
| Computational and systems biology | 153 | 149 | 2 |
| Neuroscience | 157 | 153 | 2 |
| Genetics and genomics | 55 | 51 | 2 |
| Cell and molecular biology | 109 | 105 | 2 |
| Immunology and microbiology | 118 | 114 | 2 |
| Cancer biology | 43 | 39 | 2 |
| Ecology and evolution | 62 | 58 | 2 |
| Plant biology | 23 | 19 | 2 |
| Bioengineering and synthetic biology | 51 | 48 | 2 |
| Mathematical biology (arXiv) | 23 | 22 | 2 |
| Epidemiology | 20 | 15 | 2 |
| Infectious diseases | 9 | 7 | 2 |
| Public and global health | 21 | 16 | 2 |
| Psychiatry and neurology | 51 | 46 | 2 |
| Oncology | 14 | 9 | 2 |
| Health informatics and medical AI | 19 | 17 | 2 |
| Econometrics and applied economics | 10 | 10 | 2 |
| Economic theory | 13 | 13 | 2 |
| Game theory and algorithmic economics | 11 | 11 | 2 |
| Mathematical finance | 10 | 10 | 2 |
| Financial markets | 11 | 11 | 2 |
| Signal processing | 35 | 35 | 2 |
| Audio and speech | 12 | 12 | 2 |
| Control systems | 42 | 42 | 2 |

<!-- {% endraw %} -->
