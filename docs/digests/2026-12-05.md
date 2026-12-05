# Research digest · 2026-12-05
<!-- {% raw %} -->

New papers posted from about 2026-12-04 to 2026-12-05 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Intelligence as a Resource](https://arxiv.org/abs/2612.04545)** (AI safety and alignment): A conceptual paper arguing that frontier AI is better modeled as an ecosystem of modular, task-bounded services, in line with Drexler's Comprehensive AI Services framework, than as a single unitary agent, and revisiting canonical AI-safety concepts such as singletons, instrumental convergence, and recursive self-improvement.</one_liner>
<parameter name="plain">The paper takes issue with a common way of picturing AI as either a rival alien mind or one all-powerful rational agent, and says these pictures can distort safety planning, economic analysis, and policy. Instead, it proposes treating intelligence as a resource to be organized, much as institutions organize human effort. The author argues that this view gives developers more practical control over AI systems than is often assumed, through tools such as splitting work among agents, enforced boundaries, and step-by-step engineering.
- **[Iterated Treewidth](https://arxiv.org/abs/2612.04784)** (Combinatorics): This is a mathematics paper about networks of nodes and links (graphs). It defines a new way to score how "tree-like" a network is, by repeatedly breaking it into tree-shaped pieces and scoring the pieces the same way. The authors then work out how this score behaves on many families of graphs and compare it with related scores.
- **[Single-cell analysis reveals multidimensional fidelity across human cardiac organoid models](https://www.biorxiv.org/content/10.64898/2026.11.29.770044v1)** (Computational and systems biology): Scientists grow small three-dimensional clusters of heart cells in the lab, called cardiac organoids, to study human heart biology and disease. This paper compares many published versions of these models against real heart cell data to see how closely each one resembles a human heart. The authors found that heart muscle cells are fairly well represented and relatively mature, while several other heart cell types lag behind, and that the models often make ventricle-type muscle cells when atrial-type cells would be expected.

## Probability

### [Born-FTT:Quantum-Inspired Density Estimation via Neural Functional Tensor Trains](https://arxiv.org/abs/2612.04912)
*Yani Feng* · `cs.LG` · arXiv:2612.04912v1 · relevance 0.11

- **In one sentence**: Born-FTT proposes a continuous-variable generative density estimator that represents a wavefunction as a neural functional tensor train and obtains the density by Born's rule (square, then normalize), with a Jensen-Shannon divergence bound tied to tensor rank, dimension, smoothness and network approximation error.
- **In plain words**: The paper tackles the task of learning a probability distribution over many continuous variables from sample data, a core problem in generative modeling. The authors extend earlier tensor-train methods, which worked mainly for discrete values, by using small neural networks as the building blocks of a tensor-train representation of a wavefunction. The density is then the square of that wavefunction, rescaled to sum to one, which automatically keeps it nonnegative and easy to normalize and sample from.
- **Why it matters**: The work offers a theoretical error bound that links approximation quality to model rank, dimension and smoothness, and reports competitive results against related generative models on density estimation, real data, PDEs and statistical mechanics examples. Its broader significance is uncertain from the abstract alone, since the comparisons are described only as competitive and the text gives no detailed numbers.
- **Background needed**: - Probability density: a function giving how likely different values are; generative models learn it so they can produce new samples.
- Tensor train (TT): a way to write a high-dimensional array as a chain of small pieces, keeping storage and computation manageable.
- Wavefunction and Born's rule: in quantum physics, the probability of an outcome is the squared magnitude of a wavefunction; here that idea is borrowed as a modeling recipe.
- Normalization: rescaling so total probability sums (or integrates) to one.
- Jensen-Shannon divergence: a symmetric measure of how different two distributions are.
- Neural network approximation: using a trained network to represent an unknown function to any desired accuracy. · level: research-level

<details><summary>Original abstract</summary>

Generative modeling aims to learn high-dimensional probability distributions. Tensor train (TT) representations provide an efficient low-rank framework for modeling such distributions. Building on the probabilistic interpretation of quantum states, discrete TT-based generative models have been developed for high-dimensional discrete distributions, while their extension to continuous distributions remains less explored. We propose Born-FTT, a continuous quantum-inspired density estimation framework that represents a wavefunction as a neural functional tensor train (FTT), whose TT-core functions are parameterized by neural networks. The density is obtained by Born's rule: squaring the FTT representation and dividing by a normalization factor. This guarantees nonnegativity, tractable normalization, direct sampling and calculations of marginal distributions. We establish a Jensen-Shannon divergence bound that explicitly captures the dependence on the FTT rank, dimension, and smoothness through its TT-truncation term, along with an arbitrarily small network-approximation term. Experiments on density estimation, real-world data, PDEs, and statistical mechanics show that Born-FTT achieves competitive performance compared against related generative models.

</details>

### [Partially state-dependent generalized Jackson network and its heavy traffic limit: Nonstandard semimartingale approaches](https://arxiv.org/abs/2612.05658)
*Masakiyo Miyazawa* · `math.PR` · arXiv:2612.05658v1 · relevance 0.10

- **In one sentence**: Heavy-traffic diffusion limit of a generalized Jackson queueing network whose arrival and service speeds depend on the queue lengths, with state-independent routing, via the nonstandard semimartingale approach; the state-dependent routing case is left as a conjecture.
- **In plain words**: This paper studies a model of a network of waiting lines, like several checkout queues where customers move between them, in which how fast things arrive and get served depends on how long the lines currently are. When the system is run near its capacity, the authors show that the scaled line lengths behave like a reflected random diffusion, a continuous random process kept nonnegative. They do this for the case where customers choose their next line independently of the current queue lengths; the harder case where routing also depends on queue lengths is only conjectured to have the same limit.
- **Why it matters**: Heavy-traffic limits give simple approximations for complex queueing networks that are hard to analyze directly, so extending them to state-dependent rates is a useful step. The text does not report applications or numerical checks, so its practical reach is unclear from the abstract alone.</why>
<parameter name="background">- Queueing network: jobs or customers waiting at several connected service stations.
- Jackson network: a standard model where arrivals and services are random and customers move between stations.
- Heavy traffic: the system runs close to full capacity, so queues are long and scaled behavior has a clean limit.
- Semimartingale: a random process decomposed into a predictable drift plus a random fluctuation (martingale) part.
- Reflected diffusion: a continuous random motion that is pushed back when it hits the boundary (here, zero queue length).
- Martingale problem: a way to characterize a random process by requiring certain functions of it to have zero expected drift.
- Nonstandard semimartingale approach: a method by Atar and Miyazawa that handles the boundary terms of queue processes in a new way.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Stimulated by the nonstandard semi-martingale approach by Atar and Miyazawa (Math of OR to appear), we incorporate state-dependent dynamics into the generalized Jackson network, GJN for short, and study its heavy-traffic limit. It assumes that the time speeds of exogenous arrival and service processes are functions of the queue-length vector and routing transitions at each station are functions of the queue-length vector just before service completion. We consider what can be obtained about the heavy-traffic limit of the state-dependent GJN by the nonstandard semimartingale approach. It turns out that it does not work well when its routing transitions are state-dependent. So, we focus on the state-dependent GJN in which the routing transitions are state-independent, which is called a partially state-dependent GJN. We derive the heavy-traffic limit of its queue length vector as the solution of a stochastic differential equation, which is a semimartingale reflecting diffusion on the nonnegative orthant. This is a main result of this paper. For the case of the state-dependent routing transitions, we take an alternative semi-martingale approach which derives the heavy-traffic limit as the solution of a constrained martingale problem. This is much harder problem, and we conjecture its heavy-traffic limit similar to the main result.

</details>

## Differential geometry

### [Scalar Curvature Estimates for Noncollapsed Gradient Steady Ricci Solitons with $O(n-1)$-symmetry](https://arxiv.org/abs/2612.05909)
*Yifan Xiao* · `math.DG` · arXiv:2612.05909v1 · relevance 0.12

- **In one sentence**: For complete O(n-1)-symmetric, noncollapsed, nonnegatively curved gradient steady Ricci solitons in dimension n≥4 whose potential has a critical point and with a tangent flow S^{n-2}×R², the paper proves scalar curvature R=O(r^{-1} log r), partially confirming the Zhao–Zhu curvature decay conjecture, and shows this bound is sharp with ray-shaped asymptotic cones.
- **In plain words**: This paper studies a special class of smooth shapes that evolve under Ricci flow (a process that smooths a surface's geometry, somewhat like heat spreading out) and stay unchanged in shape over time, called steady solitons. It shows that for a particular symmetric family of these shapes, the curvature fades away at a controlled rate as you move farther from a chosen central point. The authors also show that this rate of fading cannot be improved in general.
- **Why it matters**: The result gives a concrete, sharp decay estimate in a case where a conjecture by Zhao and Zhu predicted such behaviour, which helps map out what steady solitons can look like at infinity. The text does not say how far the methods extend beyond this symmetric setting, so wider implications are uncertain.
- **Background needed**: - Riemannian manifold: a smooth curved space of some dimension n.
- Sectional and Ricci curvature: measures of how a space bends in different directions; here both are assumed nonnegative or positive.
- Ricci flow: an evolution of a metric that tends to smooth out curvature; a gradient steady soliton is a solution that keeps its shape while moving only by symmetries, governed by a potential function.
- Noncollapsed: the volume around points does not shrink too fast at large scales.
- O(n-1)-symmetry: the shape is invariant under rotations acting on n-1 of its coordinate directions.
- Tangent flow at infinity: a limiting model shape seen when zooming out far from the center; here S^{n-2}×R² (a sphere times a plane).
- Scalar curvature R: a single number summarising overall curvature at a point; O(r^{-1} log r) means it shrinks roughly like (log r)/r as distance r grows.
- Asymptotic cone: the limiting shape of the space when scaled down by distance from a point. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we establish a scalar curvature bound $R=O(r^{-1}\log r)$ as $r\to\infty$ for complete $O(n-1)$-symmetric noncollapsed gradient steady Ricci solitons of dimension $n\geq4$ with nonnegative sectional curvature and positive Ricci curvature, whose potential function has a critical point and one of whose tangent flows at infinity is $\mathbb{S}^{n-2}\times\mathbb{R}^{2}$, where $r$ is the distance from the critical point. This partially confirms the curvature decay conjecture of Zhao--Zhu and implies $R\to 0$ when $r\to \infty$. Moreover, we show that this upper bound is sharp for every soliton satisfying conditions above, and the asymptotic cones of these solitons are rays.

</details>

### [Stratified singular symplectic reduction](https://arxiv.org/abs/2612.05395)
*Juan Brieva, Andrew Dancer, Eva Miranda* · `math.SG` · arXiv:2612.05395v1 · relevance 0.12

- **In one sentence**: The paper extends b^m-symplectic reduction to Hamiltonian actions of compact connected Lie groups that are not free, producing stratified singular symplectic quotients on the critical hypersurface.
- **In plain words**: The paper studies a way of simplifying a geometric space that has symmetry: you divide out the symmetry to get a smaller space. Here the space is a special kind of "singular" symplectic manifold, where a hidden structure degenerates along a hypersurface, and the symmetry may fix some points rather than moving them freely. The authors show how this reduction still works in that harder case and describe what the resulting smaller spaces look like.
- **Why it matters**: Symplectic reduction is a central tool for turning symmetric systems into lower-dimensional ones, so handling non-free symmetries on singular spaces widens where the method applies. The text does not say what applications it may feed into, so any wider connections are unclear from this text alone.
- **Background needed**: - Symplectic manifold: a smooth space with a closed nondegenerate 2-form, the setting of classical mechanics' phase space.
- Hamiltonian action: a symmetry group acting while preserving this structure, with a conserved "moment map" attached to it.
- Reduction (symplectic quotient): fixing the moment map at zero and dividing out the symmetry to get a smaller symplectic space.
- Free action: the symmetry moves every point; non-free means some points are fixed by part of the group (their "stabiliser").
- b^m-symplectic: a singular version where the form degenerates in a controlled way along a critical hypersurface Z, with "modular weights" measuring that degeneration.
- Stratified space: a space built from pieces (strata) of different types glued together.
- Compact connected Lie group: a bounded, connected continuous symmetry group such as rotations. · level: research-level

<details><summary>Original abstract</summary>

We extend the theory of b^m -symplectic reduction to the situation where the group action is not free. For a b^m -Hamiltonian action of a compact connected Lie group on a compact connected b^m -symplectic manifold without boundary and with nonempty critical hypersurface Z, either the highest modular weight is nonzero on each connected component of Z or all modular weights vanish on every component of Z. In the first case, reduction on a compact critical component with a compact leaf gives the stratified symplectic quotient of that leaf by its full stabiliser. In the second, each component of the ordinary zero quotient meeting the critical set is stratified b^m -symplectic if the action is free on the intersection of the critical set with the zero level. The reduction statements themselves require no compactness of the ambient manifold.

</details>

## Partial differential equations

### [On problems governed by the one-dimensional space fractional diffusion equation with Caputo flux](https://arxiv.org/abs/2612.05669)
*Sabrina Roscani, Piotr Rybka, Lucas Venturato* · `math.AP` · arXiv:2612.05669v1 · relevance 0.12

- **In one sentence**: An overview and review of the one-dimensional space-fractional diffusion equation with Caputo flux, covering boundary conditions, well-posedness approaches, the associated fractional Stefan problem, and self-similar solutions.
- **In plain words**: This paper is a survey of a type of spreading equation in which the flow of a substance depends on its history and on distant points, not just its immediate neighbourhood, as in ordinary diffusion. It reviews what is known about the right boundary conditions, how to show such problems have well-behaved solutions, and a melting-type problem where the boundary moves. It also describes some explicit solutions and asks when two different boundary setups give the same solutions.
- **Why it matters**: The text presents this as a review of the state of the art, so its main value is organising the existing theory and marking where each method works and where it stops. Its connection to applications is not stated in the text, so I cannot say more about its wider impact.
- **Background needed**: - Diffusion equation: a rule describing how heat or a substance spreads out over time.
- Fractional derivative: a generalised derivative that uses information from a whole range of points, not only nearby ones, so it captures long-range effects.
- Caputo flux: a specific fractional-type definition of the flow rate at a boundary, using the past history of the function.
- Boundary conditions: rules imposed at the edges of the domain that determine the solution.
- Well-posedness (existence and uniqueness): showing a solution exists and is the only one.
- Stefan problem: a model of melting or freezing where the interface between phases moves and is part of the answer.
- Self-similar solution: a solution that keeps the same shape when rescaled in space and time, here with the free boundary scaling as t to the power 1/(1+alpha). · level: research-level

<details><summary>Original abstract</summary>

We give an overview of the space-fractional diffusion equation with Caputo flux in the one-dimensional space and review the state of the art. We discuss suitable boundary conditions, showing that high regularity at the left endpoint forces the fractional flux to vanish there. We discuss the scope and limitations of three approaches to existence and uniqueness: integral representation formulas, viscosity solutions, and dissipative operator theory. We consider the associated fractional Stefan problem, reviewing existence and uniqueness results and describing explicit self-similar solutions whose free boundaries are proportional to $t^{1/(1+\alpha)}$. Finally, we discover when self-similar solutions to the Dirichlet and fixed flux/fractional Neumann problems coincide.

</details>

### [Nonlinear instability of internal waves in the two-dimensional Boussinesq equations](https://arxiv.org/abs/2612.05988)
*Roberta Bianchini, Luca Franzoi, Alberto Maspero* · `math.AP` · arXiv:2612.05988v1 · relevance 0.12

- **In one sentence**: The paper proves nonlinear instability of small-amplitude plane internal gravity waves for the 2D viscous Boussinesq equations, with viscosity comparable to wave amplitude, via spectral analysis near triadic resonances and construction of a solution in the wave's unstable set.
- **In plain words**: Internal waves are waves that travel through fluid layers of different density, such as the ocean's stratified water. This paper studies whether a simple, regular wave of this kind can break down on its own, where a main wave passes energy to two smaller waves. The authors show that, for viscous (friction-affected) fluid, small perturbations can grow to a noticeably larger size in finite time.
- **Why it matters**: Wave-to-wave energy transfer of this kind is thought to matter for how ocean waves lose energy and mix water, so a rigorous proof helps check that the mechanism is real rather than only seen in numerics or experiments. The text does not itself discuss oceanographic applications, so the connection to real ocean mixing is a plausible context rather than a result shown here.
- **Background needed**: - Boussinesq equations: a simplified model of fluid flow where density differences matter only through buoyancy, used for stratified fluids.
- Internal gravity waves: waves inside a fluid that is layered by density, restored by gravity.
- Triadic resonant instability: a process where one wave (the primary) transfers energy to two secondary waves whose frequencies and wavenumbers add up correctly.
- Viscosity: the internal friction of a fluid, which damps small motions.
- Spectral instability: growth of perturbations detected from eigenvalues of the linearized operator.
- Schur complement and Rouché's theorem: standard tools for locating roots of equations, used here to count unstable modes.
- Nonlinear instability and unstable sets: the solution is shown to leave a neighborhood of the wave, not just grow in the linear approximation. · level: research-level

<details><summary>Original abstract</summary>

Stable stratification supports exact plane-wave solutions of the two-dimensional Boussinesq equations, known as internal gravity waves, which are observed both in laboratory experiments and in the ocean. These waves may themselves be unstable: through the Triadic Resonant Instability (TRI), a primary wave transfers energy to a pair of secondary waves. In this work we prove the nonlinear instability of small-amplitude plane internal waves for the two-dimensional viscous Boussinesq equations, for viscosities comparable to the wave amplitude. We first show spectral instability near triadic resonances, via a Schur complement reduction and Rouch\'e's theorem, with an explicit viscous threshold. We then construct a solution which emanates, as $t\to-\infty$, from the internal wave seen in its moving frame, and which lies in its unstable set. As a consequence, perturbations of arbitrarily small energy norm reach a larger size in finite time.

</details>

## Harmonic analysis

### [On the complexity of complementably containing a given subspace](https://arxiv.org/abs/2612.05926)
*Bruno de Meondon\c{c}a Braga, Kevin Beanland* · `math.FA` · arXiv:2612.05926v1 · relevance 0.09

- **In one sentence**: The paper shows that, for a separable Banach space E without the approximation property, the class of separable Banach spaces containing E as a complemented subspace is complete analytic, and it gives a tree-based construction that also yields an alternative proof of R. Smith's result that the approximation property class is complete coanalytic.
- **In plain words**: The paper studies how hard it is, in the logical sense of set-theoretic complexity, to describe the collection of all spaces (infinite-dimensional spaces of functions or vectors, with a notion of length) that contain a fixed space as a neatly separable piece. It shows that for a certain class of fixed spaces, this collection is as complicated as possible for its level, and that the same holds for a broader family of properties. The method builds spaces from trees (branching structures of numbers) so that well-founded trees give spaces with the property and ill-founded trees give spaces containing the fixed space.
- **Why it matters**: It sharpens our understanding of which structural properties of infinite-dimensional spaces are simple to describe and which are not, and it recovers a recent result of R. Smith by a different route. The text does not indicate applications beyond this descriptive set theory setting.
- **Background needed**: - Banach space: a complete normed vector space, the standard setting for infinite-dimensional analysis.
- Separable: has a countable dense subset, so it is "small" in a precise sense.
- Isomorphic / isomorphically invariant: two spaces are treated as the same if one can be mapped onto the other with bounded distortion of distances.
- Complemented subspace: a subspace that can be split off so the whole space is the subspace plus another piece, via a bounded projection.
- Approximation property: a property saying finite-rank operators approximate the identity map uniformly on compact sets; it holds for most familiar spaces but fails for some.
- Descriptive set theory: classifies sets of spaces by definability complexity (Borel, analytic, coanalytic, complete versions); "complete analytic" means as complicated as an analytic set can be.
- Trees of natural numbers: a combinatorial device; a tree is well-founded if it has no infinite branch, which is the standard tool for showing a set is complete analytic or coanalytic. · level: research-level

<details><summary>Original abstract</summary>

We show that if $E$ is a separable Banach space without the approximation property, then the class of all separable Banach spaces which contain $E$ isomorphically as a complemented subspace is complete analytic. This was known before only for infinite dimensional Banach spaces with the bounded approximation property. Moreover, our result applies beyond the approximation property: it can be replaced by any isomorphically invariant Banach space property which holds for the reals, is stable under $\ell_1$-sums, and passes to complemented subspaces. As a corollary, we obtain an alternative proof of a recent result of R.\ Smith which says that the class of separable Banach spaces with the approximation property is complete coanalytic. The novelty of our methods is the following: if $\mathcal C$ is the collection of all isomorphically invariant Banach space properties which are satisfied by the zero vector space, the reals and stable under $\ell_1$-sums, and $E$ is a separable Banach space, we construct a Borel function on the space of trees of natural numbers which takes well-founded trees to separable Banach spaces satisfying all properties in $\mathcal C$ and the ill-founded trees to separable Banach spaces containing a complemented copy of $E$.

</details>

### [Further results on everywhere divergent Fourier series](https://arxiv.org/abs/2612.06220)
*Mikhail R. Gabdullin* · `math.CA` · arXiv:2612.06220v1 · relevance 0.07

- **In one sentence**: The paper constructs an integrable function whose Fourier partial sums are unboundedly large (after normalization by a growth rate) at every point, under a sharp-looking growth condition linking an Orlicz-type integrability functional to the partial-sum growth.
- **In plain words**: A Fourier series breaks a periodic signal into pure waves, and its partial sums are running approximations of the signal. This paper asks how badly these approximations can behave: it builds a function that is integrable in a specified averaged sense, yet whose partial sums grow without bound at every single point on the circle, relative to a chosen growth rate. The text states this improves on several earlier results.
- **Why it matters**: Results of this kind mark the limits of convergence for Fourier series, a classical question in harmonic analysis. The abstract only states the construction and its claimed improvement over earlier work; it does not show the wider consequences, so the broader significance is unclear from this text alone.
- **Background needed**: - Fourier series: writing a periodic function as a sum of sines and cosines; the m-th partial sum keeps only the terms up to frequency m.
- Divergence "everywhere": the partial sums fail to converge at every point, here in the strong sense that they are unbounded.
- L(T): integrable functions on the circle T, meaning the average of |f| is finite.
- Orlicz-type integral: the integral of phi(|f|) for a growth function phi; finiteness is a stronger condition than plain integrability when phi grows faster than linearly.
- The condition phi(u)/u nondecreasing is a mild regularity assumption on the growth function.
- Little-o notation: the hypothesis says phi(m)psi(m) grows strictly slower than m times sqrt(log m). · level: research-level

<details><summary>Original abstract</summary>

Let a function $\varphi\colon[0,\infty)\to[0,\infty)$ and a sequence $\psi(m)$ be such that $\varphi(u)/u$ is nondecreasing, $\psi(m)\geq1$ and $\varphi(m)\psi(m)=o(m\sqrt{\log m})$ as $m\to\infty$. We show that there exists $f\in L(\mathbb T)$ such that $$ \int_{\mathbb T}\phi(|f(x)|)dx <\infty $$ and $\varlimsup_{m\to\infty}S_m(f,x)/\psi(m)=+\infty$ for every $x\in\mathbb T$, where $S_m(f,x)$ is the $m$-th partial sum of the Fourier series of $f$. This improves upon several previously known results.

</details>

## Complex analysis

### [Plurisubharmonic functions and pseudoconcavity on complex solvmanifolds](https://arxiv.org/abs/2612.04746)
*Raheel Farooki, Bruce Gilligan* · `math.CV` · arXiv:2612.04746v1 · relevance 0.06

- **In one sentence**: The paper studies plurisubharmonic functions and Andreotti pseudoconcavity on compact quotients X = G/Γ of simply connected complex solvable Lie groups, giving criteria for their existence in terms of weights of a representation on an abelian quotient of the nilpotent part.
- **In plain words**: The paper looks at a family of geometric spaces built by taking a symmetric-looking group of complex transformations and quotienting by a discrete set of symmetries. It asks when such a space carries a special kind of function (a "plurisubharmonic" one) that behaves like a bowl shape in complex directions, and when the space is "pseudoconcave," a notion about how far it can be filled by complex hypersurfaces. The authors find that, under stated conditions, having a non-constant plurisubharmonic function is equivalent to having a non-constant pluriharmonic one, and both hold exactly when a particular number (0) appears as a weight of a representation on an explicit abelian quotient.
- **Why it matters**: The results give exact, checkable criteria in a setting where previous work needed extra assumptions, and the paper also gives examples (Heisenberg groups over integer rings) showing that a compactness hypothesis from the authors' earlier work cannot be dropped. The connection to broader theory is described in the text only in terms of these pseudoconcavity and fibration results; wider implications are not stated.
- **Background needed**: - Complex manifold: a space locally looking like complex n-dimensional space, with complex-analytic structure.
- Lie group and Lie algebra: continuous symmetry groups and their infinitesimal (linearized) version; solvable and nilpotent are increasingly restricted classes of such groups.
- Discrete subgroup Γ and quotient G/Γ: identifying points related by a lattice of symmetries, producing a compact-type space.
- Plurisubharmonic / pluriharmonic functions: functions that are subharmonic (resp. harmonic) when restricted to every complex line; the "bowl" analogy.
- Pseudoconcavity (Andreotti sense): a notion of how a complex space can be exhausted by complex-analytic pieces; roughly, the opposite of pseudoconvexity.
- Weight of a representation: an eigenvalue-type number describing how a group acts on a vector space; here whether 0 occurs.
- Malcev hull, Zariski density, fibration with abelian fiber: technical structures used in the hypotheses. · level: research-level

<details><summary>Original abstract</summary>

Let $\Gamma$ be a discrete subgroup of a simply connected complex solvable Lie group $G$, and put $X=G/\Gamma$. We study plurisubharmonic functions and pseudoconcavity in the sense of Andreotti on $X$. We consider $G=\C^k\ltimes_\rho N$ with $N$ nilpotent and the image of $\Gamma$ in $\C^k$ a lattice, under a mild condition on the real Malcev hull of $\Gamma\cap N$ that holds, for instance, when $\Gamma\cap N$ is Zariski dense in $N$. If $\Gamma$ is the semidirect product of this image and $\Gamma\cap N$, or if $N$ has step at most two, then $X$ carries a non-constant plurisubharmonic function if and only if it carries a non-constant pluriharmonic one, and this happens exactly when $0$ is a weight of $\rho$ on an explicit abelian quotient of the Lie algebra of $N$. No density condition on the Malcev hull of $\Gamma\cap N$ and no non-resonance condition is needed. When $N$ has step at most two, these conditions are also equivalent to the pseudoconcavity of $X$. We also prove a going-up theorem for pseudoconcavity along fibrations with abelian fiber over non-compact pseudoconcave bases. Heisenberg groups over rings of integers give non-compact pseudoconcave examples in which the second derived group has non-compact orbits. These examples show that a compactness hypothesis in our earlier work is necessary.

</details>

### [On Gabriel's convexity theorem and zeros in the extended Selberg class](https://arxiv.org/abs/2612.06113)
*Kevin Smith* · `math.NT` · arXiv:2612.06113v1 · relevance 0.04

- **In one sentence**: The paper proves a weighted version of Gabriel's convexity theorem and derives consequences for the extended Selberg class of L-functions, linking power-saving bounds on large values on the critical line with short intervals containing many zeros off the line, in connection with the Lindelöf hypothesis.
- **In plain words**: This is a pure mathematics paper about the zeros and sizes of a family of special functions (L-functions) that appear throughout number theory. The authors prove a generalized form of a classical convexity result (Gabriel's theorem), then use it to relate two questions about these functions. Under an assumed bound on how many zeros can lie off the central line, they show that two kinds of "power-saving" estimates are equivalent.
- **Why it matters**: The Lindelöf hypothesis is a well-known conjecture that controls how large these functions can get, and it has many consequences for prime numbers. The text only states the main results at a high level, so its wider connections are not something I can confirm from the abstract alone.
- **Background needed**: - L-functions: analytic functions generalising the Riemann zeta function, whose zeros encode arithmetic information.
- Critical line: the vertical line Re(s) = 1/2 where the Riemann hypothesis places all nontrivial zeros.
- Extended Selberg class: a broad axiomatic family of L-functions studied as a unit.
- Lindelöf hypothesis: a conjecture bounding how slowly zeta-type functions can grow on the critical line.
- Gabriel's convexity theorem: a classical result about how the logarithm of the size of such a function behaves, here extended with weights.
- Zero-density hypothesis (Bombieri–Friedlander): an assumed limit on how many zeros lie far off the critical line.
- Power savings: error terms reduced by a fixed power of the main size, a standard way of quantifying precision. · level: research-level

<details><summary>Original abstract</summary>

We prove a weighted analogue of Gabriel's convexity theorem and some consequences for the extended Selberg class in connection with the Lindel\"of hypothesis. In particular, under the zero-density hypothesis of Bombieri and Friedlander, we show that power savings for the frequencies of polynomially large values on the critical line and of short intervals containing $\gg \log T$ zeros off the line are equivalent.

</details>

## Operator algebras and spectral theory

### [The Corrected BMV Conjecture and Centrality in Finite von Neumann Algebras](https://arxiv.org/abs/2612.04952)
*Trung Hoa Dinh, Cong Trinh Le, Minh Toan HO* · `math.OA` · arXiv:2612.04952v1 · relevance 0.21

- **In one sentence**: The paper proves a corrected version of the Bessis–Moussa–Villani trace-positivity conjecture in finite von Neumann algebras, builds a positive planar measure via spectral pinching and Herglotz measures, and characterizes which directions give positivity via centrality.
- **In plain words**: The paper studies a question about when certain averaged "trace" quantities of matrices-like objects (operators on infinite-dimensional spaces) stay nonnegative. The authors prove a corrected form of a long-standing conjecture in this setting, using a construction that turns the quantities into a positive measure on the plane. They also show which directions make this positivity hold for every perturbation: exactly those that are central on the part of the algebra not absorbed by the expectation.
- **Why it matters**: The Bessis–Moussa–Villani conjecture is a well-known inequality in matrix analysis and quantum statistical mechanics, so a proof of its corrected form in a broad operator-algebra setting is a substantive result within that area. Its links to quantum physics and to free probability are plausible but the text does not spell out applications.
- **Background needed**: - Trace: a generalized "sum of diagonal entries" that assigns a number to an operator; a tracial state is a normalized, well-behaved version of it.
- Von Neumann algebra: a large algebra of bounded operators, the infinite-dimensional analogue of matrix algebras; "finite" means it has a faithful trace.
- Conditional expectation: a projection-like map that averages an algebra onto a smaller subalgebra while preserving the trace.
- Central element: an operator that commutes with everything in the algebra.
- Bessis–Moussa–Villani (BMV) conjecture: a positivity inequality for traces of exponentials of matrix sums, here studied in a corrected form.
- Herglotz measure: a measure on the plane tied to positive-real-part analytic functions, used as a tool.
- Planar measure / Dirichlet averages: a measure on the complex plane and averaging technique used to encode the inequalities. · level: research-level

<details><summary>Original abstract</summary>

We prove the corrected Bessis--Moussa--Villani conjecture in finite von Neumann algebras with a faithful normal tracial state by constructing a positive planar measure for the second-order trace defect under spectral pinching. The construction uses the scalar Herglotz measures of P\u{a}unescu, R\u{a}dulescu and Thom, an atomic domination estimate and finite-spectrum approximation. For an arbitrary trace-preserving conditional expectation, we obtain a unique compactly supported signed planar measure whose linear projections are positive. We characterize those selfadjoint directions in the target algebra for which the planar measure is positive for every selfadjoint perturbation: precisely the directions central on the complement of the largest central summand on which the expectation is the identity. The necessity of centrality is proved independently of the measure construction through localization of polarized quartic trace moments and Dirichlet averages. We also give bounds on the negative part of the signed measure, characterize equality in the corrected BMV inequalities and obtain an extension to tracial $C^*$-algebras.

</details>

### [A locally reflexive and nonexact reduced group $\boldsymbol{C^*}$-algebra](https://arxiv.org/abs/2612.04945)
*Yafei Zhao, Zhe Dong* · `math.OA` · arXiv:2612.04945v1 · relevance 0.12

- **In one sentence**: The paper constructs a finitely presented group whose reduced group C*-algebra is locally reflexive but not exact, answering two of Kirchberg's questions in the negative.
- **In plain words**: This is a result in abstract operator algebra, the study of collections of bounded operators on spaces, which are used to model quantum systems and symmetries. The author builds a specific kind of group, defined by a finite list of generators and rules, whose associated algebra has two structural properties that were previously thought to be linked. The paper reports that this algebra is locally reflexive but not exact, which settles two open questions posed by Kirchberg.
- **Why it matters**: Kirchberg's questions asked whether local reflexivity forces exactness and whether Gromov's special groups must lose local reflexivity; the paper answers both in the negative, which clarifies how these properties relate. The text does not discuss applications beyond this theory.
- **Background needed**: - C*-algebra: a algebra of bounded operators on a Hilbert space, closed under adjoints and norm limits, used as a mathematical model for quantum observables.
- Discrete group and word metric: a group with generators, where distance between elements is the minimum number of generators needed to connect them.
- Reduced group C*-algebra: the C*-algebra generated by the group's action on a Hilbert space via the left regular representation.
- Coarse embedding into Hilbert space: a distance-preserving-up-to-scale map of the group into a Hilbert space; Gromov's examples are groups that admit no such map.
- Exactness: a technical property of C*-algebras that is preserved under many constructions; nonexact algebras are an extreme failure of tractability.
- Local reflexivity: a property about how an algebra interacts with its bidual, weaker than injectivity-type conditions.
- Kirchberg's questions: open problems from the theory of exact and locally reflexive C*-algebras. · level: research-level

<details><summary>Original abstract</summary>

We construct a finitely presented discrete group $\Gamma$ whose word metric admits no coarse embedding into a Hilbert space and whose reduced group $C^*$-algebra $C_r^*(\Gamma)$ is locally reflexive and nonexact. Thus $C_r^*(\Gamma)$ answers in the negative both Kirchberg's question (a), whether every locally reflexive $C^*$-algebra is exact, and his special question whether the reduced group algebra of every such Gromov example fails local reflexivity.

</details>

## Algebra

### [Lie Metabelian Skew-Symmetric Elements in Group Algebras](https://arxiv.org/abs/2612.05881)
*Zsolt Adam Balogh* · `math.RA` · arXiv:2612.05881v1 · relevance 0.20

- **In one sentence**: The paper shows that Lie identities (polynomial relations under commutator brackets) satisfied by the symmetric or skew-symmetric elements of a group algebra with the classical involution are inherited by the full group algebra, and characterizes when the skew-symmetric elements are Lie metabelian for groups without elements of order 2.
- **In plain words**: This paper studies a structured algebra built from a group: the algebra of formal combinations of group elements, where a built-in "flip" operation splits elements into symmetric and skew-symmetric parts. The authors ask whether rules that hold for one of these parts also hold for the whole algebra. They show that, under a condition on the group's center, they do, and for groups with no elements of order 2 they show that the skew part is "Lie metabelian" exactly when the whole algebra is, and they give a group-theoretic description of when this happens.
- **Why it matters**: It settles a question about how algebraic rules pass between a whole object and its symmetric and skew parts, which is a recurring theme in the study of group algebras. The text does not indicate wider applications, so its reach beyond this area is unclear.
- **Background needed**: - Group: a set with an operation (like multiplication) that is associative, has an identity, and inverses.
- Group algebra FG: formal linear combinations of group elements with coefficients from a field F, multiplied in the natural way.
- Classical involution: a flip operation sending each group element to its inverse; it splits the algebra into symmetric and skew-symmetric elements.
- Lie algebra: an algebra whose product is the commutator xy - yx, with the usual rules.
- Lie identity: a polynomial relation that holds for all elements in the Lie structure.
- Lie metabelian: the commutators of commutators vanish, a mild form of solvability.
- Center of a group: elements commuting with all others; "infinite order" means powers never return to the identity.
- Characteristic p: arithmetic in which adding 1 to itself p times gives zero. · level: research-level

<details><summary>Original abstract</summary>

We investigate the relationship between the Lie identities satisfied by the symmetric and skew-symmetric elements of group algebras endowed with the classical involution and those satisfied by the entire group algebra. We first establish a general theorem showing that, over a field of arbitrary characteristic, every multilinear Lie identity satisfied by either the symmetric or the skew-symmetric elements of a group algebra is inherited by the entire group algebra, provided that the center of the underlying group contains an element of infinite order. We then focus on the Lie-metabelian property of skew-symmetric elements. Let $G$ be a group containing no elements of order $2$ and $FG$ its group algebra over a field $F$ of characteristic $p\ne 2$. We prove that the Lie algebra of skew-symmetric elements is Lie metabelian if and only if the entire group algebra is Lie metabelian. Furthermore, we provide a complete group-theoretical characterization of this property.

</details>

### [Finite groups with p-nilpotent second maximal subgroup](https://arxiv.org/abs/2612.05162)
*Wei Meng, Zhennan Hu* · `math.GR` · arXiv:2612.05162v1 · relevance 0.17

- **In one sentence**: The paper classifies finite groups that are not p-nilpotent but whose second maximal subgroups are all p-nilpotent, giving structure theorems for the solvable case (two or three prime divisors) and a classification of minimal nonsolvable SM_3-groups.
- **In plain words**: The paper studies a class of finite groups, which are collections of symmetries with a finite number of elements, defined by a condition on their "second-largest" subgroups. The authors show that solvable groups in this class involve only two or three prime numbers, and they give a full structural description for each of those two cases. They also show that non-solvable groups in the class cannot be p-closed, and they identify the smallest non-solvable examples for the prime 3.
- **Why it matters**: This extends earlier work that handled the prime 2 case, so it adds to the known catalogue of group families defined by conditions on subgroups. The text does not describe wider applications, so its reach beyond group theory is unclear.
- **Background needed**: - Finite group: a group with finitely many elements, such as the symmetries of a shape.
- Prime divisors of |G|: the prime numbers that divide the order (element count) of the group.
- Subgroup: a subset of a group that is itself a group under the same operation.
- Maximal and second maximal subgroup: subgroups that are as large as possible, and those one step smaller in the chain of containment.
- p-nilpotent: a group that has a normal subgroup of p-power index with a complement, a structural property that says the Sylow p-part behaves cleanly.
- Solvable: a group built from abelian pieces in layers; nonsolvable groups are more complex.
- p-closed: the Sylow p-subgroup is normal. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a finite group and $\pi(G)$ denote the set of primes dividing $|G|$. In this paper, $G$ is said to be an $\mathcal{SM}_p$-group if $G$ is non-$p$-nilpotent, but every second maximal subgroup of $G$ is $p$-nilpotent for some $p\in\pi(G)$. We prove that each solvable $\mathcal{SM}_p$-group has precisely two or three distinct prime divisors, and we give a full structural classification for solvable $\mathcal{SM}_p$-groups by distinguishing the cases $\pi(G)=\{p,q\}$ and $\pi(G)=\{p,q,r\}$. In the non-solvable setting, we show that any non-solvable $\mathcal{SM}_p$-group is not $p$-closed. Motivated by existing results for $p=2$, we also classify the minimal nonsolvable $\mathcal{SM}_3$-groups.

</details>

## Representation theory

### [Critical $K$-theory, snake modules, and minimal affinizations](https://arxiv.org/abs/2612.05138)
*Katsuyuki Naoi* · `math.RT` · arXiv:2612.05138v1 · relevance 0.10

- **In one sentence**: The paper realizes finite-dimensional simple modules over quantum loop algebras as critical K-groups of triple quiver varieties with suitable potentials, giving a sufficient condition via generalized preprojective algebras and applying it to snake modules (types A and B), certain minimal affinizations (types C, F4, G2), and a criterion for specialness.
- **In plain words**: This is a research paper in pure mathematics about symmetry-related objects called quantum loop algebras and their finite-dimensional building blocks, called simple modules. The authors build these building blocks geometrically, from spaces studied by algebraic geometers, and measure them with a tool from K-theory (a way of counting and classifying geometric pieces). The text reports a sufficient condition under which this geometric construction works, and uses it for several named families of modules.
- **Why it matters**: It extends an earlier geometric construction by Varagnolo and Vasserot to a wider family of spaces and covers several classes of modules that were not previously realized this way, per the abstract. Its connection to broader questions in representation theory and mathematical physics is not spelled out in the text, so the wider significance is unclear from this abstract alone.
- **Background needed**: - Representation theory: studying algebraic structures through how they act on vector spaces ("modules").
- Quantum loop algebra: a deformed, infinite-dimensional symmetry algebra arising from Lie algebras, with simple modules as its irreducible building blocks.
- Quiver: a directed graph used to encode linear algebra data; quiver varieties are geometric spaces built from such graphs.
- Preprojective algebra: an algebra attached to a quiver, here generalized to a wider setting.
- K-theory: a tool that assigns algebraic invariants to geometric spaces; critical K-theory uses a function (a "potential") to pick out special pieces.
- Snake modules, minimal affinizations, special modules: named classes of finite-dimensional modules with particular combinatorial structure. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study geometric realizations of finite-dimensional simple modules over quantum loop algebras via critical $K$-theory. Extending the construction of Varagnolo and Vasserot, we introduce a family of potentials on triple quiver varieties and establish a sufficient condition, formulated in terms of generalized preprojective algebras, for simple modules to be realized as the corresponding critical $K$-groups. As applications, we obtain geometric realizations of all snake modules of types $A$ and $B$, as well as certain minimal affinizations of types $C$, $F_4$, and $G_2$. As a byproduct, we obtain a sufficient condition for a finite-dimensional simple module to be special.

</details>

### [Cohomology and quantization of Lagrangian multiforms for the KdV hierarchy](https://arxiv.org/abs/2612.05987)
*Shintarou Yanagida* · `math-ph` · arXiv:2612.05987v1 · relevance 0.09

- **In one sentence**: The paper studies horizontal cohomology of the quantum KdV hierarchy, building a closed 2-form with values in a Heisenberg vertex algebra whose classical limit matches the Lagrangian multiform of the potential mKdV hierarchy, and compares quantum and classical cohomology in low weights.
- **In plain words**: The paper is about a family of equations (the KdV hierarchy) that describe waves, and about the quantum version of their conserved quantities. The authors build a mathematical object, a closed 2-form, from these quantum quantities and show that when the quantum effects are removed it matches a known classical object up to a trivial part. They also count the essentially different versions of this object in certain settings and compare quantum and classical versions.
- **Why it matters**: It links a quantization question (how classical conserved quantities become quantum ones) with a geometric structure (Lagrangian multiforms) and follows the cohomological approach of Feigin and Frenkel. The text itself does not say what wider applications this has, so the broader significance is uncertain from the abstract alone.
- **Background needed**: - KdV hierarchy: an infinite family of nonlinear wave equations, each with its own conserved quantities.
- Cohomology: a way of counting the independent 'holes' or non-trivial classes of a mathematical structure; 'exact' forms are the trivial ones.
- Horizontal cohomology: a variant that tracks how forms change along the flows of the hierarchy.
- Vertex algebra (Heisenberg): an algebraic structure used in quantum field theory and conformal symmetry; here the coefficients live in it.
- Quantization: passing from classical physics to quantum physics, with corrections that vanish in the classical limit.
- Lagrangian multiform: a multi-time generalization of the Lagrangian formalism for integrable systems.
- Rank one: the relevant group is generated by a single independent element.
- Formal power series: infinite series in a small parameter, used to make the quantum corrections precise. · level: research-level

<details><summary>Original abstract</summary>

Motivated by Feigin and Frenkel's cohomological construction of quantum integrals of motion, we study the horizontal cohomology of the KdV hierarchy. Using the quantum Hamiltonian densities and their derivatives with respect to the background charge, we construct a closed $2$-form with coefficients in a Heisenberg vertex algebra. After rescaling, its classical limit agrees, up to an exact form, with the Lagrangian multiform for the potential mKdV hierarchy restricted to solutions. We determine the ambiguity of the quantum corrections under normalization. For subfamilies containing the flow associated with $I_3$, the quotient of the second horizontal cohomology in weight zero by the Hamiltonian classes is free of rank one, generated by the Lagrangian multiform. In this weight, specialization of quantum cohomology over the formal power series ring recovers classical cohomology. For subfamilies containing the flows associated with $I_3$ and $I_5$, we establish an analogous comparison in odd horizontal weights at least three, where the cohomology is of rank one.

</details>

## Number theory

### [On Zeros of certain Drinfeld Eisenstein series for non-principal congruence subgroup](https://arxiv.org/abs/2612.04635)
*Tommy Alan Ravelojoelitafika* · `math.NT` · arXiv:2612.04635v1 · relevance 0.14

- **In one sentence**: Studies the zeros, on the standard fundamental domain, of summed rank-2 partial Drinfeld Eisenstein series for a non-principal congruence subgroup over F_q[T], with the summation over nonzero scalars and k of the form q^h-1.
- **In plain words**: This paper is about special function-like objects, called modular forms, built over a function field (polynomials over a finite field instead of ordinary numbers). The authors build a family of these objects by adding up simpler building blocks, then locate exactly where their zeros lie in a standard region. They report that, for q > 2, the zeros fall in two specified regions with stated multiplicities, and that the position of one family does not depend on the level.
- **Why it matters**: Zero-location results for Drinfeld modular forms are a niche but active area that parallels classical results on zeros of Eisenstein series over the complex numbers. The text does not say how far the results extend beyond this setting, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Function field: F_q(T), rational functions over a finite field F_q; A = F_q[T] is its ring of polynomials.
- Drinfeld modular forms: the function-field analogue of classical modular forms, defined on a space of "Drinfeld upper half-plane" type.
- Eisenstein series: standard sums over a lattice or group that give modular forms; "partial" means summing over only part of the index set.
- Congruence subgroup Γ(n): matrices in GL(2,A) that reduce to the identity modulo an ideal n (here generated by a polynomial N of degree δ).
- Goss polynomials: a family of polynomials used to expand these series in a convenient form.
- Gekeler's zero-location theorem: a known result describing where zeros of Drinfeld modular forms lie in the fundamental domain.
- Multiplicity: how many times a zero is counted at a given location.
- Non-Archimedean analysis: analysis using a valuation (size measure) in which the triangle inequality is strengthened; a tool used in this area. · level: research-level

<details><summary>Original abstract</summary>

Let $A=\mathbb{F}_q[T]$ and $K=\mathbb{F}_q(T)$, we introduce of rank-$2$ partial Drinfeld Eisenstein series $E^{(k)}_{\left(\frac{u_1}{N},\frac{u_2}{N}\right)}(z)$ for $\Gamma(\mathfrak{n})$ and then construct $S^{(k)}_{\left(\frac{u_1}{N},\frac{u_2}{N}\right)}(z)=\sum_{s \in \mathbb{F}_q^*} E^{(k)}_{\left(s\frac{u_1}{N},\frac{u_2}{N}\right)}(z)$, for $k$ of the form $q^h-1$. These summed partial Eisenstein series will be shown to be modular forms for $$\Gamma'=\left\{\gamma\in \operatorname{GL}(2,A)\middle| \gamma\equiv \begin{pmatrix}a&0\\0&d\end{pmatrix} \pmod{\mathfrak{n}} \text{ and }a,d\in \mathbb{F}_q^*\right\}.$$ Our main result is the zero location of the $S^{(k)}_{\left(\frac{u_1}{N},\frac{u_2}{N}\right)}$ on the fundamental domain. More precisely, for $q>2$, with $u_1,u_2\in A\setminus{0}$, $\deg(u_1),\deg(u_2)<\deg N=\delta$, and $d_i=\deg(u_i)$, their zeroes lies in the region $F_{d_2-d_1}$, when $d_2\geq d_1$, and $F_{\delta-d_1}$, with respective multiplicities $(q^h-1)(q-2)$ and $q^h-q$. In particular, the location of the first family of zeros is independent of the degree of the level. Finally, as an additional result, we consider the sum of translates of a partial Eisenstein series over the coset space $\Gamma(\mathfrak n)\backslash\Gamma_0(\mathfrak n)$. We prove that the resulting series is a modular form for $\Gamma_0(\mathfrak n)$, obtain an explicit expression in terms of Goss polynomials when $\gcd(u_1,N)=1$, relate its zero locations and multiplicities to Gekeler's zero-location theorem and show that it vanishes identically when $\gcd(u_1,N)>1$. Our arguments to prove the main result rely on explicit expansions in terms of Goss polynomials and non-Archimedean analytic techniques.

</details>

### [Rubin's conjecture at the prime 2](https://arxiv.org/abs/2612.05177)
*Ashay Burungale, Yukako Kezuka* · `math.NT` · arXiv:2612.05177v1 · relevance 0.14

- **In one sentence**: The paper formulates and proves a 2-adic version of Rubin's conjecture on norm-compatible local units in the anticyclotomic Z_2-extension of the unramified quadratic extension of Q_2, extending the known odd-prime cases to p = 2.
- **In plain words**: This paper is about a precise statement in number theory, a conjecture of Rubin, which says that a certain collection of mathematical objects splits cleanly into two pieces depending on the parity of a number attached to each piece. Rubin's conjecture was already proved for primes p at least 5 and for p = 3, and this paper treats the remaining prime, 2, which behaves differently. The authors show the same splitting holds in full at p = 2, using an explicit elliptic unit and an explicit point on an elliptic curve of conductor 27.
- **Why it matters**: Settling the prime 2, where the standard arguments break down, completes the odd-prime picture and is a real technical step. The text also states two applications to central L-values and Selmer groups for twists of this curve, which tie the local result to global arithmetic questions; I have not checked how far these reach beyond the stated cases.
- **Background needed**: - Q_p: the p-adic numbers, a number system built around a prime p, used to study divisibility by p.
- Unramified quadratic extension: a field obtained by adjoining a square root that does not create new branching at p.
- Anticyclotomic Z_p-extension: an infinite tower of number fields with Galois group the p-adic integers, arising from a quadratic extension.
- Norm-compatible local units: families of local units (invertible p-adic quantities) that are consistent under taking norms along the tower; they form a module (a generalised vector space over the p-adic integers).
- Conductor exponent: a number measuring how ramified a character is; its parity splits the module into two signed pieces.
- Elliptic curve of conductor 27: a specific elliptic curve; its Heegner points and elliptic units are the explicit tools used.
- Central L-value and Selmer group: an analytic number attached to the curve and an arithmetic group that measures rational points; the paper's results concern when these are nonzero or vanish.
- Root number: a sign (+1 or -1) governing whether the relevant L-function can vanish at its central point.
- Galois group of the Lubin-Tate tower: a symmetry group of a tower of local fields; its torsion part mu_6 has even order at p = 2, which is the source of the difficulty. · level: research-level

<details><summary>Original abstract</summary>

Rubin's conjecture, originally formulated for $p\geq5$, describes the module of norm-compatible local units in the anticyclotomic $\mathbb{Z}_p$-extension of the unramified quadratic extension of $\mathbb{Q}_p$ as the direct sum of two submodules cut out by the parity of conductor exponents. It was proved for $p\geq5$ by Burungale, Kobayashi and Ota, and for $p=3$ by Yan and Zhu. We formulate its $2$-adic analogue and prove that the same signed decomposition holds integrally at $p=2$. This case is not a formal specialisation of the odd-prime setting. The torsion subgroup $\mu_6$ of the Galois group of the Lubin-Tate tower has even order, so the eigenspace arguments available at odd primes break down. We establish integral freeness of the relevant local unit modules and prove the decomposition using an explicit elliptic unit and an explicit Heegner point on an elliptic curve of conductor $27$. As applications, every central $L$-value of a twist of this curve by a character of the anticyclotomic $\mathbb{Z}_2$-extension of $\mathbb{Q}(\sqrt{-3})$ with root number $+1$ is nonzero, and the corresponding minus signed Selmer group vanishes.

</details>

## Algebraic geometry

### [Exact Realization and Fiber Geometry of Polynomial Neural Networks for $A_n$ and $D_n$ Singularities](https://arxiv.org/abs/2612.06174)
*O. R. Akkol, A. B. Softa, N. E. Sengezer et al.* · `math.AG` · arXiv:2612.06174v1 · relevance 0.09

- **In one sentence**: The paper realizes ADE (A_n and D_n) singularities exactly as outputs of polynomial neural networks with monomial activations, and computes fiber dimension excess formulas δ_W(A_n)=2μ−2 and δ_W(D_n)=4μ−18 at specified strata, with μ the Milnor number.
- **In plain words**: The paper looks at a class of shapes defined by polynomial equations, called singularities, and asks whether simple neural networks whose activations are powers of their inputs can produce them exactly. The authors build a version of such networks made of separate branches, each computing one part of a polynomial, and study the set of network settings that give the same output. They report formulas linking the size of that set (the excess dimension) to a standard measure of how complicated each singularity is, the Milnor number.
- **Why it matters**: It connects a question about how well small networks can represent specific polynomials to classical invariants from algebraic geometry, which may be of interest to people studying the structure of zero-loss solution sets in network training. The text does not show how far these results extend beyond the specific families and strata it treats, so the broader significance is uncertain.
- **Background needed**: - Polynomial: a sum of powers of variables, such as x^2 + xy.
- Singularity: a point where a curve or surface defined by a polynomial is not smooth (e.g., a cusp or a pinch point).
- ADE singularities: a standard classification of simple singularities, named after Dynkin diagram types A, D, E.
- Milnor number μ: a integer measuring how complicated a singularity is.
- Monomial activation: a neuron that raises its input to a fixed power instead of using a usual nonlinearity like ReLU.
- Waring map: a map sending a polynomial to a decomposition as sums of powers of linear forms; here it is used to study which network parameters realize a given polynomial.
- Fiber: the set of all parameter settings that map to the same output polynomial.
- Zariski-open subset: a large, generic region in parameter space defined by polynomial inequalities; "nonempty" means it exists.
- Excess dimension: how much larger the fiber is than the naive count of parameters minus outputs predicts. · level: research-level

<details><summary>Original abstract</summary>

We study $A_n$ and $D_n$ singularities through polynomial neural networks with monomial activations. We introduce {\it Separated Polynomial Neural Networks} (sPNNs for short) whose independent branches realize the homogeneous components of a polynomial, yielding explicit representations of ADE singularities. For shallow homogeneous networks, we analyze realization fibers under the Waring map. For the homogenized $A_n$-singularity $f_n=z^{n+1}-s^{n-1}xy$, we compute the differential along a distinguished block-structured stratum at minimal width $2n+1$ and establish, modulo neuron-rescaling symmetries, the excess-dimension formula $\delta_W(A_n)=2\mu(A_n)-2$ where $\mu $ denotes the Milnor number. For the homogenized $D_n$-singularities, we similarly obtain $\delta_W(D_n)=4\mu(D_n)-18$ on a nonempty Zariski-open subset of an explicit four-block stratum of width $4n-12$ for $n\geq 8$. These formulas connect the geometry of realization fibers with classical singularity invariants and the structure of zero-loss sets in neural network optimization.

</details>

### [Refined $b$-conjecture, Hurwitz theory and Hilbert schemes](https://arxiv.org/abs/2612.06115)
*Sergey Mozgovoy* · `math.AG` · arXiv:2612.06115v1 · relevance 0.09

- **In one sentence**: The paper studies equivariant intersection theory of Hilbert schemes of points on the affine plane, formulating and proving integrality for two-parameter positivity conjectures that refine the matching-Jack and b-conjectures, and realizes weighted b-Hurwitz numbers as matrix coefficients of tautological cup-product operators.
- **In plain words**: The paper is about a family of geometric spaces, called Hilbert schemes, that parametrize collections of points on a plane, and how their internal structure relates to certain families of polynomials (Jack symmetric functions) and to counting problems about branched covers of surfaces (Hurwitz theory). The authors state two-parameter versions of positivity conjectures, which are claims that certain counts or coefficients are never negative, and they prove that these quantities have whole-number (integrality) values. They also express a weighted version of a known counting quantity as coefficients of certain algebraic operators.
- **Why it matters**: The work links three areas, namely algebraic geometry, combinatorics of polynomials, and enumerative counting of covers, and it claims to refine earlier conjectures in this circle of ideas. The text does not say what broader consequences follow, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Hilbert scheme of points: a geometric space whose points are subsets of n points in the plane; it is a central object in modern algebraic geometry.
- Intersection theory: a way of counting how geometric objects meet, producing numbers that encode shape.
- Equivariant: taking into account a symmetry (here, a group acting on the plane), which refines the counts.
- Jack symmetric functions: families of polynomials in several variables, with a parameter, that appear in combinatorics and representation theory.
- Hurwitz numbers: counts of ways a surface can be covered by another surface with prescribed branching; they are classical enumerative invariants.
- Positivity and integrality: the properties that certain numbers are nonnegative and whole numbers, often conjectured and then proven.
- Cup product and matrix coefficients: operations on the cohomology (algebraic invariants) of these spaces, expressed as entries of matrices. · level: research-level

<details><summary>Original abstract</summary>

We study the equivariant intersection theory of Hilbert schemes of points on the affine plane and its connections with Jack symmetric functions and Hurwitz theory. We formulate two-parameter positivity conjectures for cup-product coefficients and connected correlators, and prove their integrality. We show that our conjectures are refinements of the matching--Jack and $b$-conjectures. We also realize weighted $b$-Hurwitz numbers as matrix coefficients of tautological cup-product operators.

</details>

## Topology

### [Computing Optimal Persistent Volumes: Algorithms via Search and NP-hardness in General](https://arxiv.org/abs/2612.04694)
*Tao Hou, Amir Nayyeri, Yiyang Zhang* · `cs.CG` · arXiv:2612.04694v1 · relevance 0.13

- **In one sentence**: The paper studies the computational complexity of optimal persistent volumes (killing chains for persistent homology classes), showing NP-hardness for p ≥ 2 and giving a near-linear-time algorithm for p-manifolds and an FPT algorithm for general filtrations parameterized by solution size and maximum coface degree.
- **In plain words**: The paper looks at a way of describing how a shape's holes appear and disappear as it is built up step by step. Along with the usual "cycle" that marks when a hole is born, it considers a larger "volume" that shows how the hole gets filled in at its death. The authors show that finding the best such volumes is computationally hard in general, and then give faster methods that work for certain well-behaved shapes and, more broadly, for inputs where a chosen size measure is small.
- **Why it matters**: Persistence representatives are used to make topological data analysis easier to interpret, and this work clarifies which versions of that task are tractable. The text does not show how these results will be used in practice; it mentions that a linear-program-based software has computed such volumes, so the hardness and algorithmic results may bear on that tool, but this is not evaluated in the text.
- **Background needed**: - Persistent homology: a method that tracks holes (loops, voids) in a shape as it grows through a sequence of stages (a filtration), recording when each is born and when it dies.
- Bar / barcode: a pair of birth and death times for one hole, drawn as an interval.
- Chain and cycle: chains are sums of simplices (vertices, edges, triangles, and higher analogues); a cycle is a chain with no boundary.
- Persistent volume: a chain whose boundary is the persistent cycle, sitting at the death time of the feature.
- Optimal representative: the cycle or volume that minimizes some cost, such as size or weight.
- NP-hard: a problem for which no known efficient algorithm exists in general.
- Near-linear time and FPT (fixed-parameter tractable): ways of stating that an algorithm is fast, the first in input size, the second when a chosen parameter is small.
- p-manifold: a well-behaved shape locally like flat p-dimensional space.
- Coface degree: how many higher-dimensional simplices a given simplex can be part of. · level: research-level

<details><summary>Original abstract</summary>

Persistence representatives, especially the optimal ones, have been important augmentations to the persistence barcodes. Traditionally, one often computes optimal cycle representatives for persistence, also called persistent cycles, which represent the homology classes born and dying with the bars. In this paper, we study the computational complexity of another type of optimal persistence representatives, the optimal persistent volumes. Persistent volumes have been considered in a linear-program-based software (Obayashi, 2018), which is frequently used for computing persistence representatives of good quality in practice. For a $p$-dimensional bar, a persistent $(p+1)$-volume is a $(p+1)$-chain formed by the death time that kills the homology class, whose boundary gives a persistent $p$-cycle. Taking the killing chain not only reveals what happens at the birth of the feature, but also provides insight into how the feature dies from the formation of the killing chain. We first show that computing optimal persistent $p$-volumes is NP-hard for $p\geq 2$. We then propose two algorithmic results: (1) a near-linear-time algorithm for computing optimal persistent $p$-volumes for $p$-manifolds, and (2) a fixed-parameter tractable (FPT) algorithm for arbitrary filtrations parameterized by the solution size and the maximum coface degree.

</details>

### [The distribution of Kameko isomorphisms, complete computation of the fourth algebraic transfer, and a second counterexample to Singer's conjecture](https://arxiv.org/abs/2612.04865)
*Dang Vo Phuc* · `math.AT` · arXiv:2612.04865v1 · relevance 0.10

- **In one sentence**: The paper gives density estimates for degrees where Kameko's squaring isomorphisms apply in the Peterson hit problem, and uses them with explicit computations to settle Singer's injectivity conjecture for the algebraic transfer in rank four and to give a second counterexample in rank six.
- **In plain words**: This is about a question in algebraic topology concerning certain polynomial algebras and a map called the algebraic transfer, which links them to the structure of the Steenrod algebra. The authors show that, as numbers get large, almost all the relevant degrees are covered by a reduction tool called Kameko's squaring operation, leaving a sparser set of hard cases. They then work out the hard cases explicitly in four and six variables.
- **Why it matters**: The text says that, combined with earlier work, the rank-four computations completely verify Singer's injectivity conjecture in that rank, and that the rank-six computation gives a second counterexample to the conjecture. Whether the conjecture fails in general is not addressed by this text, and its wider significance beyond these specific cases is not stated here.
- **Background needed**: - Polynomial algebra: algebra of polynomials in several variables over the two-element field (mod 2 arithmetic).
- Steenrod algebra: a family of operations on polynomials (and on topological spaces) that respect degree; its action defines the "hit" elements.
- Peterson hit problem: finding a minimal set of generators for polynomials modulo elements hit by these operations; open for five or more variables in general.
- Rank (k): the number of variables.
- Kameko's squaring operation: a degree-reducing map that is an isomorphism in degrees meeting a numerical condition.
- Algebraic transfer: a map from a dual of invariant-theoretic objects into the cohomology of the Steenrod algebra; Singer conjectured it is injective (one-to-one).
- Lambda algebra: a combinatorial tool used to compute the cohomology of the Steenrod algebra.
- Asymptotic density: the proportion of degrees up to N with a given property, as N grows. · level: research-level

<details><summary>Original abstract</summary>

In algebraic topology, the Peterson hit problem seeks minimal homogeneous generators of polynomial algebras as modules over the mod-two Steenrod algebra $\mathscr{A}$ and remains open in general for five or more variables. Singer's algebraic transfer maps the graded dual of the general linear invariants in the polynomial indecomposables to the cohomology of $\mathscr{A}$ and was conjectured to be injective. A standard approach to both problems uses Kameko's squaring operation, which induces degree-reducing isomorphisms under a classical numerical condition, leaving a sparser set of residual boundary degrees. In this work, we combine an asymptotic density analysis of this reduction mechanism with explicit calculations in residual degrees. First, for each fixed rank $k\geq 1$, we determine the asymptotic distribution of degrees where the polynomial indecomposables are nonzero and where Kameko's isomorphism criterion holds. Both counting functions have leading term $(\log_2 N)^k/k!$, with the proportion of nonzero degrees outside the criterion being $k/\log_2 N + O_k((\log N)^{-2})$. Thus, any fixed number of successive Kameko isomorphisms is available on a subset of relative density one in the Peterson--Wood range, reducing the transfer domains to residual degrees. Second, using invariant and lambda-algebra calculations in selected families of residual degrees, we obtain explicit results in ranks four and six. Combined with earlier work, our rank-four computations completely verify Singer's injectivity conjecture in rank four. For the sixth transfer, we compute homology degrees $17$ and $40$, showing that it is an isomorphism in bidegree $(6,23)$ but neither injective nor surjective in bidegree $(6,46)$, thereby providing a second counterexample to Singer's conjecture.

</details>

## Dynamical systems

### [A dynamical systems theory of reward-modulated learning in linear recurrent networks](https://arxiv.org/abs/2612.06281)
*Dimitra Maoutsa* · `q-bio.NC` · arXiv:2612.06281v1 · relevance 0.09

- **In one sentence**: A high-dimensional teacher-student analysis of how recurrent connectivity shapes escape from sparse-reward plateaus when linear recurrent networks are trained with a linearised REINFORCE rule.
- **In plain words**: This paper studies how a network that has feedback loops, so its past activity feeds back into its present, learns from rewards that arrive only rarely. The authors model learning with a teacher and a student network and describe how their activity over time is statistically linked. They find that feedback can make rewards more or less likely to occur, depending on how the teacher's and student's time patterns line up, which in turn speeds up or slows the escape from long stretches with no learning progress.
- **Why it matters**: Sparse-reward learning is a practical problem in reinforcement learning, and the paper offers an analytical account of how network recurrence affects it rather than only empirical observations. The text does not make broader claims, and its relevance beyond the linear, high-dimensional setting studied here is not established by the excerpt.
- **Background needed**: - Recurrent network: a neural network whose units feed back on themselves over time, so it has memory of past inputs.
- Sparse reward: feedback that arrives only rarely, so most trials give no learning signal.
- REINFORCE: a standard reinforcement-learning rule that adjusts parameters in proportion to reward-weighted activity; here a linearised version is used.
- Teacher-student setting: a fixed "teacher" network defines the target, and a "student" network learns to match it; a common tool for analysing learning theory.
- Gaussian statistics: the activity is treated as following bell-curve-shaped (normal) distributions, which makes the analysis tractable.
- Transfer operator and dominant eigenvalue: a mathematical object whose largest eigenvalue sets the rate of exponential decay of the reward probability with episode length.
- Plateau: a long period during which learning makes little visible progress before it suddenly improves. · level: research-level

<details><summary>Original abstract</summary>

We study how recurrence shapes sparse-reward learning in linear recurrent networks trained with a linearised REINFORCE rule in a high-dimensional teacher-student setting. We show that learning is governed by the temporal responses of the student and teacher, which determine the joint Gaussian statistics of their trajectories. Recurrence introduces temporal correlations, making the probability of receiving a reward a Gaussian persistence problem. We characterise its exponential decay with episode length through the dominant eigenvalue of a transfer operator, and show that recurrence can either increase or decrease reward availability depending on the alignment of temporal responses between teacher and student. These changes in trajectory statistics can accelerate or delay escape from sparse-reward plateaus, while in a reward-limited regime plateau-escape times grow exponentially with episode length. Our results provide a quantitative theory of how recurrent connectivity and sparse reward interact during learning.

</details>

### [Modeling Higher Nonlinear Modes From Data Using Spectral Submanifolds](https://arxiv.org/abs/2612.05700)
*Ahmed Amr Morsy, Larissa Richter, Kerstin Avila et al.* · `math.DS` · arXiv:2612.05700v1 · relevance 0.08

- **In one sentence**: The paper introduces a data-driven method for identifying Spectral Submanifold (SSM) reduced-order models that capture higher vibration modes of nonlinear mechanical systems, and predicts their resonant periodic and quasi-periodic responses.
- **In plain words**: Engineered structures such as beams and fluid tanks vibrate in several characteristic patterns, and their behavior becomes complicated when the vibrations are large. This paper describes a way to build a simplified mathematical model of those vibrations directly from measured motion data, and extends an earlier approach so it works for the higher patterns, not just the lowest one. The authors test the method on simulated nonlinear beam vibrations and on experimental data from a sloshing water tank.
- **Why it matters**: Earlier versions of this approach only worked for the lowest vibration mode, which is usually the one that matters most; extending it to higher modes could help predict how structures respond to periodic forcing at those frequencies. The text does not say how widely the method has been adopted or how it compares with other system-identification tools, so its broader impact is uncertain.
- **Background needed**: - Nonlinear system: output is not simply proportional to input, so responses can change shape or frequency with amplitude.
- Fixed point / equilibrium: a state where the system stays still; attracting means nearby motions settle toward it.
- Mode (natural mode): a characteristic vibration pattern and frequency of a structure; the lowest is the slowest and most dominant.
- Invariant manifold: a curved surface in the state space that trajectories starting on it remain on.
- Spectral subspace: the set of motions associated with a chosen group of modes; a spectral submanifold is its nonlinear, curved counterpart.
- Reduced-order model: a simpler set of equations that captures the main behavior with fewer variables.
- Resonance: when a periodic forcing frequency matches a natural frequency, producing large responses.
- Quasi-periodic response: motion built from two or more incommensurate frequencies that never exactly repeats. · level: research-level

<details><summary>Original abstract</summary>

Spectral Submanifolds (SSMs) are invariant manifolds tangent to spectral subspaces at attracting fixed points of autonomous nonlinear mechanical systems. The dominant dynamics near such a fixed point are captured by the slowest SSM, whose internal dynamics act as a reduced-order model with which decaying trajectories synchronize exponentially fast. These internal dynamics can be inferred from decaying trajectories and used to predict the forced response near a 1:1 resonance between periodic forcing and the lowest natural frequency of the system. The same approach, however, does not extend to higher modes of the system. Here we close this gap by introducing a data-driven SSM identification method that enables two advances: identification of nonlinear modal characteristics of higher modes and prediction of their resonant periodic and quasi-periodic responses. We demonstrate our method by applying it to examples including nonlinear beam vibrations and experimental nonlinear tank sloshing.

</details>

## Combinatorics

### [Iterated Treewidth](https://arxiv.org/abs/2612.04784)
*Freddie Illingworth, Nikolai Karol, Chun-Hung Liu et al.* · `math.CO` · arXiv:2612.04784v1 · relevance 0.13

- **In one sentence**: The paper introduces "iterated treewidth" and related recursive parameters (iterated pathwidth, layering-based and BFS-layering-based variants), bounds them for many graph classes, and determines for most pairs whether they are tied or separated.
- **In plain words**: This is a mathematics paper about networks of nodes and links (graphs). It defines a new way to score how "tree-like" a network is, by repeatedly breaking it into tree-shaped pieces and scoring the pieces the same way. The authors then work out how this score behaves on many families of graphs and compare it with related scores.
- **Why it matters**: The text shows the authors studying how a new recursive measure relates to existing ones, and it notes a link to chordal graphs, which measure how far a graph is from having no long empty cycles. Its wider significance beyond combinatorics is not stated in the text, so I am unsure how far it reaches.
- **Background needed**: - A graph is a set of vertices (nodes) joined by edges (links).
- A tree-decomposition splits a graph into overlapping "bags" of vertices arranged in a tree; treewidth is a score for how tree-like that split can be.
- Pathwidth is a similar score where the arrangement must be a path, not a branching tree.
- A complete graph has every vertex joined to every other; a chordal graph has no induced cycle of length four or more without a shortcut edge.
- A minor is a graph obtained from another by deleting or contracting edges; "excluding a minor" means forbidding it as a pattern.
- Chromatic number is the fewest colours needed so that no two adjacent vertices share one. · level: research-level

<details><summary>Original abstract</summary>

We introduce and study a recursive variant of treewidth called `iterated treewidth'. A graph has iterated treewidth at most $k$ if it is a complete graph on at most $k$ vertices, or has a tree-decomposition in which every bag induces a subgraph of iterated treewidth at most $k-1$. In a variant in which complete graphs have value $0$, the graphs of value at most $1$ are exactly the chordal graphs, so iterated treewidth measures how far a graph is from being chordal. We also consider iterated pathwidth, and iterated parameters based on layerings and BFS layerings. We bound these parameters for many graph classes, including graphs with given chromatic number, graphs with given maximum degree, graphs with given treewidth, graphs excluding a minor, and random graphs. We also determine, for most pairs of these parameters, whether they are tied or separated.

</details>

### [Edge Deletion in Multicolor Ramsey Problems for Stars and Complete Graphs](https://arxiv.org/abs/2612.04750)
*Richard M. Low* · `math.CO` · arXiv:2612.04750v1 · relevance 0.10

- **In one sentence**: The paper determines the minimum number of edges whose removal from a complete graph at its multicolor Ramsey threshold destroys the Ramsey property for star and complete-graph targets, characterizes the optimal deletion patterns, and identifies when a single deleted edge suffices.
- **In plain words**: The question is how many connections must be cut from a fully connected network before a guaranteed pattern disappears. Ramsey problems ask when some order must appear once enough items are colored in several colors. The authors give an exact count for the cases involving stars and complete graphs, describe every cheapest way to cut, and note that adding new complete-graph targets in new colors does not change the answer.
- **Why it matters**: The summary text gives only the abstract, so the wider significance is unclear from it. It concerns the sensitivity of Ramsey properties to small changes, a topic in extremal combinatorics; the abstract notes that a standard vertex-duplication argument fails in some cases, which is the main technical point of interest.
- **Background needed**: - Complete graph: a set of points (vertices) with a link (edge) between every pair.
- Edge coloring: assigning each link one of several colors.
- Ramsey property: any coloring of a large enough complete graph contains a monochromatic copy of a target pattern.
- Ramsey threshold: the smallest size at which this guaranteed pattern is forced.
- Star: one central vertex joined to several leaves; a complete graph is the fully linked pattern.
- Edge deletion: removing links to see whether the guaranteed pattern can still be forced.
- Vertex-duplication argument: a standard proof technique that copies a vertex to build a counterexample; the paper says it does not work in some cases. · level: research-level

<details><summary>Original abstract</summary>

How many edges must be removed from a complete graph at its Ramsey threshold to destroy the Ramsey property? For multicolor Ramsey problems involving stars and complete graphs, we determine this number and characterize all optimal deletion patterns. Adjoining complete graph targets in new colors changes neither answer. We also identify when deleting one edge suffices, even though the classical vertex-duplication argument fails.

</details>

## Numerical analysis

### [Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion](https://arxiv.org/abs/2612.05316)
*Erik Jansson, James Rowbottom, Chris Budd et al.* · `cs.LG` · arXiv:2612.05316v1 · relevance 0.12

- **In one sentence**: The paper proposes an amortized, graph-neural-network-driven mesh relocation method for surface finite element computations on level set surfaces, using attention-weighted diffusion with a projection-retraction step to keep nodes on the surface and a no-tangling condition, trained on FEM error via adjoint calculations on simple elliptic problems.
- **In plain words**: Scientists simulate physical processes on curved surfaces, such as the globe in weather models or cell membranes in biology, by splitting the surface into a mesh of small pieces. Where the mesh is placed strongly affects both accuracy and cost, and older methods for moving mesh points are slow and limited to certain shapes. This paper trains a neural network to move the mesh points so that they keep to the surface and reduce simulation error, and reports that the trained network carries over to different mesh sizes, shapes, and problem types.
- **Why it matters**: Automatically placing mesh points well could make surface simulations cheaper for the same accuracy, which matters for weather and biological modelling. The text reports tests on learned and time-evolving surfaces, but it does not give comparison numbers in the abstract, so the size of any practical gain is unclear.
- **Background needed**: - Finite element method (FEM): a standard way to approximate solutions of partial differential equations by splitting a domain into small mesh elements.
- Surface FEM: the same idea applied to curved surfaces rather than flat regions.
- Mesh relocation (adaptivity): moving mesh nodes, without changing their number, to concentrate them where errors are large.
- Level set surface: a surface described as the zero set of a function, a common way to represent shapes implicitly.
- Graph neural network: a neural network operating on nodes and edges of a mesh-like graph.
- Diffusion step: smoothing node positions by repeatedly averaging with neighbours, here weighted by attention.
- Adjoint calculation: a technique for computing how an output error depends on inputs, used here to train the network on the actual FEM error.
- Elliptic problem: a class of steady-state equations, such as those for heat distribution, used as training examples.
- Amortized: the cost of training is paid once and then reused for new problems. · level: research-level

<details><summary>Original abstract</summary>

Many important challenges in modern scientific computing involve simulations on surfaces, including atmospheric fluid dynamics on a sphere in weather forecasting and membrane simulations in computational biology. Surface finite element methods (SFEM) are widely used to solve partial differential equations in these settings. However, balancing computational cost and accuracy remains challenging, with the choice of computational mesh playing a central role in this trade-off. Classical surface mesh relocation methods are restricted by their cost and by the surfaces they apply to. We provide an amortized mesh relocation algorithm for level set surfaces that adapts the computational mesh based on a graph neural network moving the nodes via attention-weighted diffusion, combined with a projection-retraction scheme to guarantee that the nodes remain on the surface. It is trained on the FEM error itself via adjoint calculations. The network is trained on simple constructed elliptic problems only. We supplement our methodology with a condition that guarantees that a diffusion step cannot tangle the mesh, and numerical experiments demonstrating performance, including transfer and generalisation across mesh sizes, geometries, topologies, and problem types, including learned surfaces and time-evolving surfaces.

</details>

### [Tensor Train Importance Sampling for Unbiased Estimation of Rare Event Probabilities for Stochastic Reaction Networks](https://arxiv.org/abs/2612.05598)
*Chiheb Ben Hammouda, Maksim Chupin, Raul Tempone* · `stat.ML` · arXiv:2612.05598v1 · relevance 0.08

- **In one sentence**: The paper builds near-optimal importance sampling propensities for rare-event estimation in stochastic reaction networks by approximating a backward Kolmogorov value function in tensor train format, keeping the estimator unbiased.
- **In plain words**: The paper looks at estimating how likely an unusual event is in systems where chemical reactions happen randomly, such as molecules changing counts inside a cell. Plain random simulation needs a huge number of runs to see such rare events, so the authors instead tilt the simulation toward them and correct for the tilt afterward. They compute the tilt offline using a compressed mathematical representation (tensor train format) and report large reductions in variance and computing time compared with standard Monte Carlo.
- **Why it matters**: Rare-event estimation in reaction networks matters for areas such as systems biology and chemical kinetics, where rare outcomes can be important but costly to simulate. The text says the final estimator stays unbiased even though the tensor train approximation is imperfect, and it gives an error analysis linking approximation accuracy to variance; the broader practical reach beyond the reported numerical tests is not established in the text.
- **Background needed**: - Rare-event probability: the chance of an unlikely outcome, estimated by simulation.
- Monte Carlo simulation: estimating a quantity by averaging many random simulated runs.
- Importance sampling: simulating from a modified distribution that favors the rare event, then reweighting results with a likelihood ratio so the estimate is still correct on average.
- Stochastic reaction network: a model of random chemical reactions with discrete molecule counts, simulated with the stochastic simulation algorithm.
- Propensity: the rate at which a reaction fires in the current state.
- Stochastic optimal control and the Kolmogorov backward equation: a way to derive the best tilt by solving a high-dimensional equation for a value function.
- Tensor train format: a compressed representation of high-dimensional arrays that keeps computation feasible.
- Unbiased estimator: one whose average equals the true value, regardless of approximation error in the tilt. · level: research-level

<details><summary>Original abstract</summary>

We consider rare-event estimation for stochastic reaction networks, where standard Monte Carlo simulation becomes inefficient due to high relative variance of the underlying random variable. We formulate variance reduction as a stochastic optimal control problem and use its linear Kolmogorov backward equation representation to construct near-optimal importance sampling propensities. The high-dimensional value function is approximated offline in low-rank tensor train format on a truncated state space, while the forward trajectories are simulated with the stochastic simulation algorithm under the same controlled propensities used in the likelihood ratio. Consequently, tensor train truncation affects the efficiency of the change of measure, but the final importance sampling estimator remains unbiased. We provide an error analysis relating the accuracy of the backward equation solution with the resulting variance. Numerical results show substantial variance and CPU-time reductions compared with standard Monte Carlo.

</details>

## Logic and foundations

### [The Settle proof assistant: we can formalise every lecture](https://arxiv.org/abs/2612.05824)
*Alexei Vernitski* · `math.LO` · arXiv:2612.05824v1 · relevance 0.09

- **In one sentence**: The paper introduces Settle, a proof assistant that takes Python-style input, checks proofs step by step, and outputs LaTeX-rendered mathematical text, and tests its power through lecture-length case studies including both versions of Menger's theorem on graphs.
- **In plain words**: This paper presents a new computer tool called Settle, which lets a person write a mathematical proof in a programming-style language and have the computer check every step. The tool also produces a readable, textbook-style version of the proof as it checks, so what a reader sees is what was verified. The authors tested it by writing sample lectures on vector spaces and a full term's worth of lectures on Menger's theorem about graphs, which took about 3,200 checked steps.
- **Why it matters**: Tools that let mathematicians write lecture material that a computer can verify could make teaching notes more reliable and easier to check. Whether Settle scales to harder mathematics beyond these case studies is not shown in the text.
- **Background needed**: - A proof assistant is software that checks each logical step of a proof, so that errors cannot slip through.
- Formalising a proof means writing it in a precise, machine-checkable language rather than ordinary prose.
- LaTeX is a standard typesetting system used to print mathematical formulas.
- A graph is a set of points (vertices) joined by lines (edges); a path is a route along those edges.
- Menger's theorem is a classical result in graph theory relating the number of separate paths between two points to the smallest set of points whose removal disconnects them.
- Vector spaces are the basic algebraic structures of linear algebra. · level: intermediate

<details><summary>Original abstract</summary>

Settle is a new proof assistant designed to be suitable for writing mathematics lectures. Its input uses Python, one of the most popular coding languages. Its output is a usual mathematical text (rendered using LaTeX). The text in the output is generated in parallel with the proof being checked; that is, what the students see is exactly what was checked. Apart from being user-friendly, Settle is also powerful, and this is what we test in this paper. We present case studies including sample lectures on vector spaces and a term's worth of lectures proving both versions of Menger's theorem from the definitions of graphs and paths, in about 3,200 checked steps.

</details>

### [A categorical relationship between McCarthy algebras and Kleene lattices](https://arxiv.org/abs/2612.05899)
*Davide Fazio, Francesco Paoli, Gavin St. John* · `math.LO` · arXiv:2612.05899v1 · relevance 0.06

- **In one sentence**: The paper builds maps between the varieties of Kleene lattices and McCarthy algebras, showing the Kleene category embeds as a subcategory of the McCarthy category and that ordered McCarthy-based objects are colimits of substructures from the Kleene-based category.
- **In plain words**: The paper compares two algebraic systems that underlie three-valued logics, which handle statements that can be true, false, or undefined. These logics are used to reason about partial recursive predicates, meaning rules whose outcome may not be settled. The authors build partial translations between the two systems in both directions and report structural results about how they relate.
- **Why it matters**: The text says the relationships between these two algebraic structures have been relatively underexplored, so the paper fills a gap in comparing two widely used logics. Its results are category-theoretic statements about how the two classes of structures relate; the text does not indicate practical applications, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Three-valued logic: statements can be true, false, or undefined (neither), rather than just true or false.
- Kleene and McCarthy logics: two well-known three-valued logics that differ in how they treat undefined values, especially in conditional expressions.
- Algebraic logic: studying logics by the algebraic structures (sets with operations satisfying equations) that model them; a "variety" is a class of such structures defined by equations.
- Category theory: a framework for studying mathematical structures through maps between them (morphisms) rather than their internal elements.
- Subcategory, equivalence, colimit: ways of saying one collection of structures sits inside another, corresponds to it exactly, or is assembled from pieces glued together.
- Partial recursive predicates: properties computed by programs that may run forever, so their value may be undefined. · level: research-level

<details><summary>Original abstract</summary>

The 3-valued logics of Kleene and McCarthy are among the most widely used frameworks for reasoning about partial recursive predicates in theoretical computer science. From the perspective of algebraic logic, these logics correspond to the varieties of Kleene lattices and Mc-Carthy algebras, respectively. However, the relationships between these algebraic structures have remained relatively underexplored. In this paper, we provide constructions that yield (partial) mappings from the variety of Kleene lattices to the variety of McCarthy algebras, and back. In particular, we show that the algebraic category of Kleene lattices is equivalent to a subcategory of the category of McCarthy algebras, and that every object of a category of ordered algebras based on McCarthy algebras is a colimit of its substructures from a corresponding category based on Kleene lattices.

</details>

## Mathematical physics

### [Komaba Lectures on Chern-Simons Theory with Complex Gauge Groups](https://arxiv.org/abs/2612.04819)
*Masahito Yamazaki* · `hep-th` · arXiv:2612.04819v1 · relevance 0.12

- **In one sentence**: A pedagogical set of lecture notes introducing three-dimensional Chern-Simons theory with complex gauge groups, emphasizing the role of integration contours in the path integral, and briefly surveying related topics such as the Kapustin-Witten equation, 4d N=4 super Yang-Mills, the 3d-3d correspondence, and Teichmüller and Virasoro TQFTs.
- **In plain words**: This is a write-up of lectures meant to teach a quantum field theory from the ground up: a three-dimensional theory built from a "Chern-Simons" action, here using complex rather than the usual real symmetry groups. The author explains the classical and quantum sides of the theory and stresses how the choice of paths of integration (the contours used in the path integral, a way of summing over possible configurations) matters. The text also gives brief pointers to several neighboring topics.
- **Why it matters**: The text is a teaching resource rather than a report of new results, so its value is in making a subtle area accessible. It connects to active research areas in mathematical physics, including links between three-dimensional and four-dimensional gauge theories and certain topological field theories, though the text itself only mentions these links briefly.
- **Background needed**: - Gauge theory: physical theories built on symmetry groups acting on fields, such as the groups that describe forces in particle physics.
- Path integral: a quantum method that sums over all possible field configurations, weighted by their action.
- Chern-Simons theory: a theory in three dimensions whose action depends on a connection and is topological, so it does not depend on the shape of space or distances.
- Complex gauge group: a symmetry group with complex-number parameters, which requires choosing integration contours in new ways.
- Topological quantum field theory (TQFT): a theory whose predictions depend only on the overall shape (topology) of space, not on measurements.
- Supersymmetry: a symmetry relating particles of different spin; N=4 refers to a particular amount of it. · level: intermediate

<details><summary>Original abstract</summary>

This is a pedagogical introduction to the subject of the three-dimensional Chern-Simons theory with complex gauge groups, without assuming any prior familiarity with the subject. We explain from scratch the classical and quantum aspects of the theory, highlighting the role of the integration contours in the path integral. We also briefly comment on several related topics, such as the Kapustin-Witten equation, 4d $\mathcal{N}=4$ supersymmetric Yang-Mills theory, the 3d-3d correspondence, Teichm\"uller and Virasoro TQFTs, and the 4d Chern-Simons theory. This is a write-up of the lectures for the mathematical physics summer school, Komaba, University of Tokyo, August 2018.

</details>

### [Classification and explicit construction of crossed modules](https://arxiv.org/abs/2612.04624)
*Petar Petrasinovic, Marko Vojinovic* · `hep-th` · arXiv:2612.04624v1 · relevance 0.09

- **In one sentence**: The paper classifies and explicitly constructs differential (linearized) crossed modules of Lie algebras, using a singular value decomposition in a chosen basis and the Moore-Penrose inverse to solve the axioms, and gives a rank-based classification.
- **In plain words**: The paper studies a mathematical structure called a Lie crossed module, which is a pair of symmetry-like groups linked by a map and an action, and which underlies some approaches to higher gauge theory and quantum gravity. The authors work with the simpler linearized version (differential crossed modules), find necessary conditions the pieces must satisfy, and give a general algorithm for building examples. They also use the rank of a key matrix to sort the cases and build a new family whose two component algebras are non-Abelian and linked by a nontrivial map and action.
- **Why it matters**: Most known examples of these structures are restricted (Abelian components or trivial links), so a general construction method and classification could widen the set of examples available to higher gauge theory. The text does not show any direct physical application or consequence for quantum gravity, so that connection remains speculative here.
- **Background needed**: - Lie algebra: the linearized version of a continuous symmetry group, described by vectors and a bracket operation.
- Abelian vs non-Abelian: Abelian means the operations commute (order does not matter); non-Abelian means they do not.
- Crossed module: a algebraic structure of two groups with a homomorphism (structure-preserving map) and an action of one group on the other, satisfying consistency axioms.
- Higher gauge theory: a generalization of gauge theory in which symmetries are described by higher-dimensional algebraic objects such as 2-groups.
- Singular value decomposition: a standard matrix factorization that splits a matrix into orthogonal directions and scaling factors.
- Moore-Penrose inverse: a generalized matrix inverse that works even when a matrix is not square or not invertible.
- Rank: the number of independent directions in a matrix, used here to sort cases. · level: research-level

<details><summary>Original abstract</summary>

Strict Lie 2-groups, equivalently described as Lie crossed modules, form the algebraic foundation of higher gauge theory framework, which is used in some approaches to quantum gravity. Due to their restrictive axioms, most known examples feature either Abelian component groups or a trivial homomorphism or action between component groups. In this paper, we analyze their linearized structures, differential crossed modules, to address both their classification and explicit construction. We first establish necessary conditions on the component Lie algebras and their action. Then, working in a basis where the homomorphism takes a pseudo-diagonal unit form obtained via singular value decomposition, we solve the system of axioms using the Moore-Penrose inverse, thereby obtaining a general construction algorithm and a rank-based classification. Finally, we illustrate our method by constructing a new class of differential crossed modules with distinct non-Abelian Lie algebras, and nontrivial homomorphism and action.

</details>

## Optimization and control

### [Rare Chance-Constrained Freeway Traffic Control via Large Deviation Approximations](https://arxiv.org/abs/2612.05969)
*Rui Xu, Shanyin Tong, Xuan Di* · `math.OC` · arXiv:2612.05969v1 · relevance 0.10

- **In one sentence**: The paper formulates freeway ramp metering and mixed-traffic autonomous-vehicle speed control as a rare chance-constrained optimal control problem, using large deviation approximations (FORM/SORM) in place of sampling to turn the chance constraints into a deterministic nonlinear program.
- **In plain words**: Highway traffic is hard to control reliably because demand on the main lanes and at on-ramps is uncertain. This paper sets up a way to pick traffic-control settings that keep the chance of bad events (overly dense traffic, ramp queues spilling onto surface streets, large speed differences between vehicles) very small, without having to simulate many random scenarios. The authors report that their method met the safety limits at risk levels of 0.5% and 5% on every test seed for human-driven traffic, and gave higher throughput and lower ramp delay than two comparison methods in mixed traffic with autonomous vehicles.
- **Why it matters**: Controlling rare but harmful events under uncertainty is a practical concern for transport and other networked systems, and avoiding repeated sampling could make such constraints cheaper to enforce. The text gives only simulation experiments and a sufficiency result for feasibility; how well this carries over to real freeways is not shown here.
- **Background needed**: - Optimal control: choosing control inputs (here, ramp metering rates and vehicle speeds) to optimize a system's behavior over time.
- Chance constraint: a requirement that a bad event happen with probability no higher than a set threshold (the "risk threshold").
- Second-order traffic PDE: a partial differential equation describing how traffic density and speed evolve along a road.
- Ramp metering: traffic lights on on-ramps that limit how many cars enter the freeway.
- Large deviation theory: a probability tool for estimating how unlikely rare events are, here used as an approximation.
- FORM/SORM: first- and second-order reliability methods, standard approximations for the probability of failure from a linear or quadratic fit near the most likely failure point.
- CVaR (conditional value-at-risk): a common risk measure that averages the worst outcomes, used here as a comparison method.
- Mixed traffic: a road shared by human-driven and autonomous vehicles. · level: research-level

<details><summary>Original abstract</summary>

We develop a rare chance-constrained optimal control framework for freeway traffic modeled by a second-order partial differential equation coupled with a ramp queue. The framework maximizes traffic efficiency under uncertain mainline inflow and ramp demand, while joint or individual chance constraints limit the probabilities of excessive mainline density, ramp queue spillover, and large speed differences. To enforce them without sampling, we approximate these probabilities by large deviation theory with first- and second-order reliability methods (FORM and SORM). These approximations convert the chance-constrained problem into a tractable deterministic nonlinear optimization problem, whose size is independent of the risk threshold. We establish sufficient conditions under which its solution is feasible for the original problem. Experiments cover ramp metering in human-driven traffic and its combination with autonomous vehicle velocity control in mixed traffic. In human-driven traffic, our method satisfies the chance constraint for risk thresholds of 0.5% and 5% on every seed without weight tuning, unlike conditional value-at-risk (CVaR) and scenario-based min-max control. In mixed traffic, it has higher throughput and smaller ramp delay than CVaR and feedback ramp metering.

</details>

### [Optimality of Affine Policies in Distributionally Robust Constrained Linear Control](https://arxiv.org/abs/2612.05120)
*Karthyek Murthy, Divya Padmanabhan* · `math.OC` · arXiv:2612.05120v1 · relevance 0.09

- **In one sentence**: The paper gives conditions under which optimal policies for multistage distributionally robust linear control with state-dependent action constraints can be taken to be affine, combining column-wise decomposable ambiguity sets with the coordinate-wise decomposable action spaces of Ning and Sobel (2019).
- **In plain words**: The paper looks at how to choose controls for a system that changes over time in a linear way, when the randomness driving it is only known to lie within a set of possible probability distributions, and the allowed actions depend on the current state. It asks when the best strategy can be a simple "affine" rule, meaning a straight-line function of the current state. The authors show that a particular structural condition on the ambiguity sets, together with a known condition on the action space, guarantees such a simple optimal rule exists.
- **Why it matters**: Simple, computable control rules are valuable when problems are hard to solve in full generality, so a sufficient condition for their optimality matters for robust decision-making under uncertainty. The text claims this is the first general result of this kind for the multistage setting with state-constrained actions, but the wider significance and practical reach are not assessed in the text.
- **Background needed**: - Linear dynamics: the next system state is a linear function of the current state, action and noise.
- Policy: a rule that maps observed state to an action.
- Affine policy: a rule of the form "matrix times state plus a constant".
- Distributional robustness: planning against the worst case over a set of plausible probability distributions rather than one assumed distribution.
- Ambiguity set: the collection of distributions considered plausible (examples named: moment-based, Wasserstein, Kullback–Leibler).
- Multistage / finite-horizon: decisions are made repeatedly over a fixed number of time steps.
- Coordinate-wise decomposable action space: the constraints on actions can be handled one component at a time (from prior work by Ning and Sobel, 2019).
- Dual reformulation: an equivalent, often easier-to-solve optimization problem derived from the original. · level: research-level

<details><summary>Original abstract</summary>

This paper studies when affine policies are optimal in distributionally robust control problems with linear system dynamics and constrained action spaces. We identify column-wise decomposability of the distributional ambiguity sets as a transparent condition that ensures the worst-case continuation operator is affinity-preserving. We demonstrate that this structural property, when combined with the coordinate-wise decomposable action spaces of [Ning and Sobel,2019], guarantees the existence of an optimal affine policy. The coefficients of this optimal policy can be computed through explicit lower-dimensional recursions in finite-horizon problems. To the best of our knowledge, this is the first general affine-optimality result for multistage distributionally robust control when actions are constrained by the system state. We illustrate the framework's applicability with dual reformulations for moment-based, Wasserstein, and Kullback--Leibler ambiguity sets.

</details>

## Statistics theory

### [Understanding Gradient Dynamics of Restricted Boltzmann Machines for Variational Inference](https://arxiv.org/abs/2612.05267)
*Yuehaw Khoo, Jingbin Pan* · `cs.LG` · arXiv:2612.05267v1 · relevance 0.05

- **In one sentence**: The paper analyzes gradient and natural-gradient training dynamics of restricted Boltzmann machines used for variational inference on spin distributions, showing one gradient step suffices for a class including the Curie-Weiss model and that natural gradient descent can fit more general high-temperature distributions.
- **In plain words**: Restricted Boltzmann machines are simple neural networks that learn probability distributions over many on/off variables, such as magnetic "spins" in a physics model. This paper studies how the training steps of these networks evolve over time for such spin systems. The authors report that, for a natural family of spin models including the Curie-Weiss model, a single gradient step is enough to learn the distribution, and that a related method, natural gradient descent, can handle a wider set of high-temperature cases.
- **Why it matters**: Training dynamics of neural networks are less well understood than their practical success suggests, so a theoretical account of what one update step achieves is of interest to statisticians and machine learning theorists. The text does not say how far these results extend beyond the spin models studied, and the claims rest on the stated model class and on numerical checks reported by the authors.
- **Background needed**: - Probability distribution over binary variables: a rule giving how likely each on/off configuration is.
- Ising / spin model: a physics model where each variable is a spin pointing up or down, with pairwise interactions.
- Curie-Weiss model: an Ising model where every spin interacts equally with every other spin.
- Restricted Boltzmann machine (RBM): a two-layer neural network with visible and hidden units, used to model distributions.
- Variational inference: approximating a hard-to-compute distribution with a simpler, tractable one by optimization.
- Gradient descent: repeatedly adjusting parameters in the direction that reduces a loss; natural gradient rescales this direction using the geometry of the model's probabilities.
- High-temperature regime: a physics setting where interactions are weak relative to randomness, usually easier to analyze. · level: research-level

<details><summary>Original abstract</summary>

Restricted Boltzmann Machines (RBMs) are among the most celebrated neural-network probabilistic models for inference, yet their training dynamics are still not as well understood as those of standard feedforward networks. We analyze gradient-type dynamics of RBMs in variational inference tasks for spin distributions. Our first result shows that for a natural class of spin models that includes the Ising model with homogeneous all-to-all interactions (i.e. the Curie-Weiss model), one step of gradient descent on the RBM learns the distribution. To go beyond these models, we further analyze the dynamics of natural gradient descent and show that it can fit more general high-temperature distributions. Numerical experiments are conducted to validate our theory.

</details>

### [Finite-Sample Valid and Asymptotically Efficient Simulation-Based Inference](https://arxiv.org/abs/2612.04938)
*Behrooz Moosavi Ramezanzadeh, Jordan Awan* · `math.ST` · arXiv:2612.04938v1 · relevance 0.05

- **In one sentence**: Builds on the finite-sample simulation-based inference method of Awan et al. by showing, under a local elliptical limit, that a projected Mahalanobis statistic is optimal for joint confidence regions while a proposed Penalized Wald statistic gives better intervals for subsets of parameters, with validity in finite samples.
- **In plain words**: Scientists often want to estimate model parameters from data that has been deliberately noised for privacy, where the likelihood is too hard to compute. A simulation-based method can produce confidence sets that are guaranteed valid for small samples, as long as data can be simulated from the model, but the choice of test statistic controls how wide those sets are. This paper argues that a standard choice (projected Mahalanobis) is best for joint regions, but for single parameters a different statistic, called Penalized Wald, gives narrower intervals.
- **Why it matters**: Privacy-protected data is increasingly common, and this work gives a principled way to choose the statistic that sets interval width while keeping finite-sample validity. The text reports demonstrations in privatized location-scale, linear regression and logistic regression models, where the proposed statistic gives shorter intervals and more powerful tests than Mahalanobis; the broader impact beyond these settings is not established in the text.
- **Background needed**: - Confidence set: a range or region that should contain the true parameter with a stated probability.
- Finite-sample validity: the coverage guarantee holds for the actual sample size, not only as data grows large.
- Asymptotic efficiency: how narrow a method's intervals are when samples are large.
- Test statistic: a summary of data used to decide whether a hypothesised parameter value is consistent with the data.
- Mahalanobis statistic: a distance measure that accounts for correlations between parameter estimates.
- Wald statistic: a standard test based on an estimate divided by its estimated uncertainty.
- Differential privacy: a framework that adds calibrated random noise to data to protect individuals; the noise makes exact likelihoods hard to work with.
- Local elliptical limit: an approximation in which the estimates behave like a multivariate normal distribution near the truth. · level: research-level

<details><summary>Original abstract</summary>

The simulation-based inference method of Awan et al. gives confidence sets and tests that are valid in finite samples whenever data can be simulated from a parametric model, which makes it well suited to privatized data with intractable likelihoods. Validity holds for any test statistic that treats the observed and simulated data symmetrically, but the statistic determines the size of the confidence sets. Under a local elliptical limit, we show that the projected Mahalanobis statistic gives the smallest joint confidence regions within natural classes of procedures, while intervals for subsets of the parameters obtained from these regions are wider than necessary. For such subsets, we propose the Penalized Wald statistic, whose confidence sets are valid in finite samples, and asymptotically have the smallest first-order size within analogous classes. We demonstrate our results in three problems motivated by differential privacy: in privatized location--scale, linear regression and logistic regression models, the Penalized Wald statistic gives shorter intervals and more powerful tests than Mahalanobis.

</details>

## Statistical methods and applications

### [Dependence Maps for Time Series](https://arxiv.org/abs/2612.04858)
*Ivan Medovikov* · `stat.ME` · arXiv:2612.04858v1 · relevance 0.16

- **In one sentence**: This paper extends dependence maps, which show where in the joint distribution of two variables they are related, to stationary time series, deriving a Gaussian limit and a long-run variance estimator with a lag rule of order n^(2/3), plus a seasonal-adjustment approach for shared deterministic cycles.
- **In plain words**: Researchers often want to know not just whether two quantities move together, but in which situations (for example, high prices versus low prices) they move together. A "dependence map" is a picture that shows this, but the existing statistical tools for it assume each observation is independent of the last, which is rarely true for data recorded over time. This paper adapts the method to time series, offers guidance on how to estimate the uncertainty, and applies it to electricity prices in New York.
- **Why it matters**: Many fields, including energy markets, finance, and climate, track variables over time and care about dependence in extremes or specific regimes, so valid uncertainty bands for such maps matter. The text reports simulation results showing better family-wise error control with the proposed lag choice and a Python package, but it does not establish how the method performs beyond the cases studied.
- **Background needed**: - Copula: a function that captures how two variables are linked, separate from their individual distributions.
- Dependence map: a plot of how far the observed copula departs from what independence would produce, cell by cell.
- Stationary time series: data whose statistical properties do not shift over time.
- Autocorrelation: how strongly a series correlates with its own past values at a given lag.
- Long-run variance (Bartlett-type sum): an estimate of uncertainty that accounts for correlation across time by summing weighted autocorrelations up to a chosen lag.
- Family-wise error rate: the chance of falsely flagging at least one cell as significant when many cells are tested together.
- Seasonal adjustment: removing repeating calendar patterns (such as daily or yearly cycles) before analysis. · level: research-level

<details><summary>Original abstract</summary>

A dependence map gives a visual description of where in their joint distribution two variables are related by graphing the standardized deviation of their empirical copula from independence. Existing inference for such maps assumes independent observations. Here, we extend dependence maps to time series. We show that, for two independent stationary series, the variance of each cell is a Bartlett-type sum of products of the autocorrelations of two indicator series, and derive the joint Gaussian limit of the map. Since this long-run variance factorizes, a first-order approximation to the mean squared error of its estimator is minimized by a lag that grows like $n^{2/3}$ rather than $n^{1/3}$, and in simulations simultaneous critical values based on this lag control the family-wise error rate much better than a standard plug-in rule. When the series share deterministic cycles the long-run variance cannot be estimated, and seasonal adjustment then gives rejection rates of 4\% to 8\% in simulations if the seasonal model captures the shared cycles, yet can bias the map significantly if it does not. As an application, we use the maps to study price formation in the wholesale electricity market in New York, and make them available as a Python package.

</details>

### [Prediction Intervals with Missing Covariates through Multiple Imputation](https://arxiv.org/abs/2612.05868)
*Florian D. van Leeuwen, Thom B. Volker, Stef van Buuren* · `stat.ME` · arXiv:2612.05868v1 · relevance 0.16

- **In one sentence**: The paper proposes a workflow for prediction models with missing covariates in which imputation models are fitted on development data and shipped with the model, and pools multiple-imputation predictions by modelling the posterior predictive distribution as a mixture, with quantiles found by bisection, so that prediction intervals keep nominal coverage where Rubin's rules do not.
- **In plain words**: Prediction models often need input values that are sometimes missing, and filling them in (imputation) can either give good single guesses or honest uncertainty, but not an easy way to get both. This paper describes a way to fill in missing inputs using several imputations, combine the resulting predictions into one distribution, and produce prediction intervals whose width grows when more information is missing. In simulations, the intervals reached the intended coverage, provided the data are missing at random and the models are roughly correct.
- **Why it matters**: Prediction intervals that are too narrow can mislead people who rely on them, and the paper shows that a standard pooling rule (Rubin's rules) gives miscalibrated intervals even in large samples when covariates are missing. The method is implemented in the R package mice, which may make it usable by applied researchers, though the evidence here is limited to simulations under stated assumptions.
- **Background needed**: - Missing data: values absent for some cases; "missing at random" means missingness depends only on observed data.
- Imputation: filling in missing values; single imputation uses one fill-in, multiple imputation uses several to reflect uncertainty.
- Covariates/predictors: the input variables a prediction model uses.
- Prediction interval: a range expected to contain a future outcome with a stated probability (e.g., 95%).
- Nominal coverage: whether intervals contain the true value as often as their stated level claims.
- Rubin's rules: the standard way to combine estimates across multiple imputations, which assumes approximately normal distributions.
- Posterior predictive distribution: the full distribution of a new outcome given the data, averaging over uncertainty in missing values and model parameters.
- Mixture distribution: a weighted combination of several distributions; quantiles are the cut-off points of a distribution. · level: research-level

<details><summary>Original abstract</summary>

Missing predictor values complicate both the development and deployment of prediction models. Imputation can offer a solution, but then a choice has to be made between single and multiple imputation. Single imputation suffices if only accurate point predictions are needed, but ignores uncertainty about the missing values such that uncertainty estimates around the predictions (prediction intervals) are miscalibrated. Multiple imputation does capture this uncertainty, but it is unclear how to pool the resulting predictions. We describe a workflow in which imputation models are trained on the development data and shipped with the prediction model, such that deployment cases are imputed consistently with the development data. To pool the predictions, we offer a method to model the posterior predictive distribution directly as a mixture over the imputations, and obtain its quantiles with a fast bisection algorithm. Such an approach is needed, since the often used Rubin's rules yield miscalibrated prediction intervals when covariates are missing, even in large samples, because the predictive distribution is generally non-normal. In simulations, the resulting intervals attain nominal coverage both marginally and conditionally on the missing data pattern, provided that the data are missing at random and the imputation and analysis models are approximately correct. This approach automatically widens the prediction intervals with the amount of missing information in each case, without requiring that the missingness mechanism is the same in development and deployment data. The pooling procedure is implemented in the \texttt{R}-package \texttt{mice}.

</details>

## AI industry news

### [Securing the enterprise with AI detection and response](https://www.technologyreview.com/2026/12/01/1149847/securing-the-enterprise-with-ai-detection-and-response/)
*MIT Technology Review Insights* · `technologyreview.com` · Artificial intelligence – MIT Technology Review · relevance 0.08

- **In one sentence**: A news piece arguing that enterprises need detection and response tooling that can trace what AI agents access and do across files, CRM systems, email, and productivity apps.
- **In plain words**: The article opens with an example: a sales manager asks an AI assistant to write a customer briefing, and the assistant pulls from internal files, a customer database, and email before summarizing. The output looks plausible, but nobody can easily say which files, accounts, apps, or permissions the assistant used, or whether it went beyond what it was supposed to access. The text frames this as a security visibility problem for businesses using AI agents.
- **Why it matters**: As companies let AI agents act across their internal systems, being unable to audit those actions is a real security and compliance concern. The excerpt provided is only the opening paragraph, so it does not show what specific solutions, findings, or evidence the full article offers.
- **Background needed**: - An "AI agent" is software that carries out multi-step tasks on its own, such as searching files, reading email, and calling other apps, rather than only answering a question.
- "Detection and response" is a security practice of spotting suspicious activity and reacting to it, borrowed from how companies watch for hackers.
- CRM (customer relationship management) is a company database of customer contacts and sales history.
- "Permissions" and "identities" refer to what each account or program is allowed to access; auditing them means keeping a record of who or what did what.
- The excerpt is truncated mid-sentence, so the article's full claims are not available here. · level: introductory

<details><summary>Original abstract</summary>

A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the results. The results look credible, but no one can explain which files, identities, applications, or permissions the agent used, or whether it crossed…

</details>

### [Nvidia CEO Jensen Huang blamed supply chain ‘leakages’ for chip smuggling](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huang-blamed-supply-chain-leakages-for-chip-smuggling/)
*Amanda Silberling* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.08

- **In one sentence**: Nvidia's CEO told a Senate hearing that the company cannot reliably track its AI chips once customers resell them, which he blamed on supply chain "leakages" that allow smuggling.
- **In plain words**: Nvidia makes the advanced chips used to train and run AI systems, and some of them have reportedly been smuggled to places where export rules bar them. At a Senate hearing on a Thursday, Nvidia's chief executive, Jensen Huang, said the company can't reliably follow its chips after a customer sells them on. He put the blame on gaps in the supply chain, which he called "leakages."
- **Why it matters**: Export controls on AI chips are a major policy question for US-China tech competition, and this testimony suggests the chip maker itself sees limits on tracking its products after sale. The article is short and gives only the core statement, so it does not show what, if anything, lawmakers or Nvidia plan to do about it.
- **Background needed**: - Nvidia designs high-performance chips (GPUs) that are central to AI development.
- Export controls are US government rules that limit selling advanced chips to certain countries, such as China.
- Smuggling here means getting restricted chips to those buyers through intermediaries or resellers, often in violation of the rules.
- A "supply chain" is the chain of manufacturers, distributors and buyers that moves a product from factory to user.
- A Senate hearing is a public session where senators question witnesses, often to inform laws or oversight. · level: introductory

<details><summary>Original abstract</summary>

Nvidia CEO Jensen Huang testified in a Senate hearing Thursday that it couldn't reliably track its chips if its customers sold them.

</details>

### [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
** · `research.google` · The latest research from Google · relevance 0.08

- **In one sentence**: A news post announcing MedGemma 2, a new open-weight AI model from Google aimed at health AI developers, but the text provided is only a title and a section label, so its capabilities cannot be checked here.
- **In plain words**: This is a short announcement that a company has released a new version of an artificial intelligence model designed for building health-related software. The model is described as "open," meaning developers outside the company can download and adapt it. The text provided contains only the title and a category label, so it does not say what the model can actually do or how well it performs.
- **Why it matters**: Open AI models for medicine can let hospitals, researchers and startups build tools without starting from scratch, which may matter for health care software. The provided text does not include benchmarks or safety details, so the significance of this release cannot be judged from it alone.
- **Background needed**: - "AI model" here means a large software system trained on data that can read, generate or analyze text and images.
- "Open model" usually means the trained model's weights are publicly available for others to use, subject to the license terms.
- "Health AI developers" are people who build medical or clinical software using such models.
- The name "MedGemma" suggests a medical-focused variant of Google's Gemma model family; the source text does not explain this beyond the title.
- Claims like "most capable" are the company's own wording and are not verified in the text. · level: intermediate

<details><summary>Original abstract</summary>

Generative AI

</details>

### [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence)
** · `openai.com` · OpenAI News · relevance 0.08

- **In one sentence**: A short OpenAI Economic Research piece reporting how business use of frontier reasoning models is growing and how that use differs across job roles and task types.
- **In plain words**: The article is about how companies are using the most advanced AI "reasoning" models, the kind that work through problems step by step. According to the summary, it looks at how this business use is increasing and how it differs depending on a person's job and the kind of task. The text provided is only a one-sentence description, so it does not give the specific figures or methods behind these claims.
- **Why it matters**: It offers a look at where workplace demand for advanced AI is heading, which matters to businesses, workers and policymakers tracking AI's economic effects. Because the text is a brief description only, the full article would be needed to judge how strong its evidence is.
- **Background needed**: - "Frontier" models: the most capable AI systems currently available.
- "Reasoning models": AI systems designed to break a problem into steps before answering, often used for harder tasks like coding or analysis.
- "Business use" or "usage": how often and for what purposes organizations and workers run these tools, often measured from platform activity.
- OpenAI Economic Research: the research arm of the AI company OpenAI, which publishes studies on AI's economic impact; findings may reflect the company's own perspective.
- The provided text is a one-line summary, so specific results are not available here. · level: introductory

<details><summary>Original abstract</summary>

OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies across roles and capabilities.

</details>

### [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.07

- **In one sentence**: A news item announcing Molmo 3, an open vision-language model extended with 3D understanding and grounding, though the article body itself is empty so details cannot be verified.
- **In plain words**: The item is about Molmo 3, a new version of an AI model that works with both images and text, and it says the model now handles 3D understanding and grounding. The text provided is empty, so I cannot say what was tested, how well it works, or what was found.
- **Why it matters**: It may matter for people interested in open AI models that can relate language to physical space, such as robotics or scene understanding, but the source gives no evidence of results, so its significance is unclear. Readers should check the full announcement before drawing conclusions.
- **Background needed**: - Vision-language model: an AI system that takes in pictures or video along with text and answers questions about them.
- Open model: one whose weights are publicly released so others can download, run, and modify it.
- 3D understanding: recognizing the shape, depth, and position of objects in space, not just flat images.
- Grounding: linking words to specific parts of an image, such as pointing to the object a phrase describes.
- The source text is missing, so only the title and the label "news article" were available. · level: intermediate

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid](https://arxiv.org/abs/2612.04818)
*Chaoquan Lin, Peixiang Tan, Yihua Yu et al.* · `cs.CL` · arXiv:2612.04818v1 · relevance 0.28

- **In one sentence**: Hybrid-Recast converts the pretrained Qwen3-8B Transformer into a hybrid model that swaps 17 of its 36 grouped-query attention layers for Mamba2 state-space layers, then recovers performance with a four-stage training run and a cheaper distillation communication scheme.
- **In plain words**: Large language models usually process text with attention, which needs a memory cache that grows with every token in a conversation. This paper takes an existing 8-billion-parameter model and replaces about half of its attention layers with Mamba2 layers, a different design that keeps a small fixed-size memory, then retrains it to win back lost accuracy. According to the text, the converted model keeps about 97.5% of the original's GSM8K score and 97.7% of its MMLU-Redux score, using roughly 15 billion training tokens.
- **Why it matters**: It suggests a way to reuse an already trained Transformer rather than training a hybrid from scratch, and it reports lower cache memory per request (35.0% at 1,024 tokens and 45.7% at 8,192). Whether this holds across other models and tasks is not shown in the text, which reports results under the authors' own evaluation protocol.
- **Background needed**: - Transformer attention: the mechanism in most language models; it stores a key-value cache that grows with input length.
- Grouped-query attention (GQA): a variant that shares key-value heads to shrink that cache.
- State-space models (Mamba2): sequence models that compress past context into a fixed-size state, so memory does not grow with length.
- Hybrid model: a network that mixes attention layers with state-space layers.
- Distillation: training a smaller or altered student model to match a teacher model's outputs or hidden states.
- Benchmarks: GSM8K (grade-school math) and MMLU-Redux (multi-subject knowledge questions) are standard tests.
- BF16: a 16-bit number format used to store model tensors. · level: research-level
- Matched keywords: transformer, attention, pretraining, distillation

<details><summary>Original abstract</summary>

Hybrid-Recast converts a pretrained Transformer into a hybrid attention and state-space model. Starting from Qwen3-8B, we replace grouped-query attention (GQA) with Mamba2 in 17 of its 36 decoder layers and retain GQA in the other 19. We transfer pretrained weights and train the resulting Qwen3-Hybrid-Mamba2-8B model in four stages to recover performance after conversion. The four stages use approximately 15 billion tokens in total, equivalent to 0.042% of the 36 trillion pretraining tokens reported for Qwen3. The hybrid model scores 93.48 on GSM8K and 90.70 on MMLU-Redux under our evaluation protocol, retaining 97.5% and 97.7% of the corresponding Qwen3-8B scores. Including the fixed Mamba2 states, the hybrid model requires 35.0% less cache memory per request at 1,024 cached tokens and 45.7% less at 8,192, calculated from BF16 tensor sizes. We also reduce communication during distillation by transferring teacher hidden states and applying the teacher's output projection on the student side. At the same global batch size and sequence length, this change reduces the measured time per distillation step from 394.8 s to 9.3 s.

</details>

### [Native Draft Architectures for Speculative Decoding in the Coding Era](https://arxiv.org/abs/2612.05048)
*Haoyang Su, Weiran Huang* · `cs.LG` · arXiv:2612.05048v1 · relevance 0.27

- **In one sentence**: Proposes Spancast, a non-Transformer draft model for speculative decoding that uses grouped state channels, null-key attention, and masked parallel tree decoding to speed up code generation while matching target-model outputs.
- **In plain words**: Large AI models write code one small piece at a time, which is slow when the code is long. This paper describes a faster helper that guesses several upcoming pieces at once, and the main model checks those guesses in parallel so the final output stays the same. The authors report that their helper accepts longer stretches of guesses on average, cuts the delay per token, and works with main models it was not trained on.
- **Why it matters**: Faster code generation matters for AI coding agents that repeatedly write and edit code, where waiting on each token adds up. The text reports results only in summary form, so how large the gains are and how well they hold up outside the paper's own tests cannot be judged from this text alone.
- **Background needed**: - Autoregressive decoding: language models generate output one token (word fragment) at a time, which is slow.
- Speculative decoding: a small, fast draft model proposes several tokens, and the large target model verifies them in one pass; accepted tokens keep the target's output unchanged.
- Acceptance length: the average number of drafted tokens the target model keeps per step; higher means more speedup.
- Transformer: the dominant neural network design, built from attention layers; the paper replaces these in its drafter with a stateful recurrent-style design.
- Retrieval-based drafting: guessing by copying exact earlier text from the context, as opposed to learned prediction.
- Zero-shot transfer: working with a target model without extra training on it. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Modern AI increasingly relies on language model agents that solve tasks by iteratively generating and editing code. Repeatedly producing long code blocks makes token-by-token decoding a major latency bottleneck. Speculative decoding accelerates generation while preserving model outputs by combining a fast draft model with parallel target verification. Unlike natural language, executable code consists largely of predictable syntax and repeated identifiers broken by occasional branching points. However, existing speculative decoding methods fail to exploit the distinct structure of code. Learned drafters rely on stateless Transformer blocks designed for single-step text prediction, while retrieval methods stop at exact substring copies. We introduce Spancast, a native non-Transformer draft architecture with Masked Parallel Tree Decoding. Spancast replaces Transformer layers with Grouped State Channel for stateful recurrence across tokens and Null-Key Attention to skip the prefix via a zero-value key. Masked Parallel Tree Decoding drafts spans in parallel and expands likely branches in constant steps. Spancast surpasses existing learned and retrieval baselines in average acceptance length, lowers inter-token latency across target models, and transfers zero-shot to unseen target models.

</details>

## Machine learning theory

### [SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference](https://arxiv.org/abs/2612.05696)
*Giulia Foroni, Olivier Humbert, Marco Lorenzi* · `cs.LG` · arXiv:2612.05696v1 · relevance 0.16

- **In one sentence**: SVIPE is an agentic framework that uses a Verifier agent with a calibrated evidence threshold to gate knowledge claims from an LLM before they update a Bayesian prior, with claimed proofs of finite termination, monotone improvement, and reduced labeled sample complexity.
- **In plain words**: This paper is about getting background knowledge from large language models into the starting assumptions of a statistical model, without letting wrong claims distort the results. The authors set up three AI agents: one asks questions, one proposes knowledge, and a verifier accepts a claim only if it passes an evidence check. They report theoretical guarantees and experiments on survival-analysis data from oncology and heart disease.
- **Why it matters**: Using language models to supply priors could save expert time, but unchecked outputs can mislead analysis, so a formal reliability guarantee would matter if it holds. The text is an abstract only, so the strength of the proofs and experiments cannot be judged here, and the "first formal framework" claim is the authors' own.
- **Background needed**: - Prior distribution: a probability distribution encoding what is believed before seeing the data.
- Posterior: the updated belief after combining the prior with observed data.
- Prior elicitation: the process of turning expert knowledge into a prior.
- Sample complexity: how many labeled data points are needed to reach a given accuracy.
- Survival analysis: statistical methods for time-until-an-event data, such as time to death or relapse.
- Calibrated threshold: a cutoff chosen so that its error rate matches stated probabilities.
- Termination and monotonicity: the loop stops after finitely many steps and the objective never gets worse. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Prior elicitation from large language models offers a scalable alternative to expert driven Bayesian workflow, but no existing framework offers formal guarantees that elicited knowledge will not degrade downstream Bayesian inference. We introduce Sequentially Verified Prior Elicitation (SVIPE), an agentic framework in which a Querying Agent, an Expert Agent, and a Verifier Agent interact in a closed loop: each knowledge claim generated by the Expert Agent must pass a calibrated evidence threshold enforced by the Verifier before it can update the prior distribution. We prove that SVIPE terminates in finite steps, monotonically improves the elicitation objective, and yields a prior that provably reduces labeled sample complexity relative to an uninformative baseline, while ensuring robustness to erroneous inputs. Experiments on real-world survival analysis benchmarks in oncology and cardiovascular disease confirm these theoretical properties and demonstrate consistent gains over unverified elicitation baselines, particularly in the low-data regime where prior quality most directly governs posterior behavior. SVIPE provides the first formal framework for knowledge-driven Bayesian inference with reliability guarantees.

</details>

### [Minimax-Optimal Kernel Two-sample Testing in Sub-quadratic Time](https://arxiv.org/abs/2612.05470)
*Ikjun Choi, Shourya Pandey, Purnamrita Sarkar* · `stat.ML` · arXiv:2612.05470v1 · relevance 0.15

- **In one sentence**: The paper gives a sub-quadratic-time approximation to the kernel MMD two-sample test for product kernels in fixed dimension, using Fenwick-tree prefix sums and a trapezoidal-rule approximation, and claims it retains minimax-optimal power.
- **In plain words**: The question is whether two sets of data come from the same source, a common statistical check. The standard method compares every pair of points across the two sets, which gets very slow as the data grows. This paper proposes a faster approximation that cuts the work down to sub-quadratic time, and claims it keeps the same statistical power as the slow exact version.
- **Why it matters**: Making a widely used kernel test much cheaper without losing power matters for large datasets, where the exact test becomes impractical. The claimed link to fast kernel density estimation and numerical quadrature suggests the ideas may transfer to other kernel methods, though the text alone does not show how broadly.
- **Background needed**: - Two-sample test: a statistical procedure asking whether two samples were drawn from the same distribution.
- Maximum Mean Discrepancy (MMD): a distance between distributions measured by comparing averages of a kernel (a similarity function) over the data.
- Quadratic time: work that grows with the square of the sample size, since every pair is compared.
- Sub-quadratic time: work growing more slowly than that, so large samples stay feasible.
- Minimax-optimal power: the best achievable detection power across a class of problems, up to constant factors.
- Product kernel: a kernel formed by multiplying one-dimensional kernels across coordinates.
- Fenwick tree and prefix sums: a data structure that answers cumulative-sum queries quickly.
- Trapezoidal rule: a numerical method for approximating integrals. · level: research-level
- Matched keywords: minimax

<details><summary>Original abstract</summary>

Kernel two-sample tests based on Maximum Mean Discrepancy (MMD) are widely used, but the standard quadratic time MMD statistic requires evaluating $\Theta(N^2)$ kernel pairs where $N$ is the pooled sample size. Several subquadratic-time approximated MMD tests have been proposed to alleviate this issue, but the existing methods either compromise the test power or assume additional distributional constraints to achieve power comparable to the quadratic-time MMD test. Motivated by this gap, we propose a sub-quadratic time computational method to approximate the MMD test, achieving minimax rate-optimal power with minimal distributional assumptions. Building on ideas in fast kernel density estimation and exponentially convergent trapezoidal rule in numerical analysis, our approximation reduces all-pairs kernel summation to fast Fenwick-tree prefix-sum queries. For fixed dimension, this yields subquadratic-time algorithms for product kernels on $\mathbb R^d$ constructed from common characteristic kernels, including Laplace, Mat\'ern, Gaussian, and inverse multiquadric kernels. The approximation error is controlled tightly enough to have the same power as the minimax-optimal quadratic-time unapproximated MMD test. The same implementation remains subquadratic for the dimension $d=o(\log N/\log\log N)$, and can be paired with dimensionality-reduction algorithms when the signal is low-dimensional.

</details>

## Large language models

### [Enhanced Two-Phase Membership Inference Attacks on Large Language Models](https://arxiv.org/abs/2612.05728)
*Ahmad Mohammadi, Ivan Habernal* · `cs.CL` · arXiv:2612.05728v1 · relevance 0.12

- **In one sentence**: The paper proposes ETP-MIA, a two-phase membership inference attack that outperforms prior methods on LLMs with short target texts, and uses it to audit whether LLaMA3-70B was trained on copyrighted books.
- **In plain words**: Large language models are trained on huge collections of text, and some of that text may be private or copyrighted. This paper asks whether you can tell, from the model's behavior alone, that a particular passage was in its training data. The authors report a new method that does this better than earlier approaches, even with short pieces of text, and use it to check several books against Meta's LLaMA3-70B model.
- **Why it matters**: Whether a model has memorized copyrighted or private material matters for privacy and copyright disputes, so a more reliable audit tool could be useful to researchers and regulators. The text does not show how the method would hold up in legal settings, and the book results are described only as signals consistent with membership, not proof.
- **Background needed**: - Large language model (LLM): an AI system trained on large amounts of text to predict and generate language.
- Training data: the text the model learned from; a model can reproduce parts of it, which is called memorization.
- Membership inference attack (MIA): a test that guesses whether a specific document was part of a model's training data, by looking at how the model responds to it.
- Signal: a measurable difference in the model's behavior (for example, how confidently it predicts the text) that hints at memorization.
- Two-phase attack: the summary does not describe the two phases in detail, so the exact design should be checked in the full paper.
- Control experiments: tests that rule out other explanations, such as the text being old or having unusual properties, for the observed signals.
- Pre-training: the initial large-scale training stage of an LLM. · level: research-level

<details><summary>Original abstract</summary>

Membership inference attacks (MIAs) on large language models (LLMs) compromise privacy by identifying whether a specific data sample was included in the model's training dataset, exploiting the empirical observation that LLMs remember the data they were trained on. The goal of MIA is to detect a signal during the inference phase that indicates whether the data were memorized. However, existing research doubts that MIA works reliably on LLMs, and if so, it requires a large number of documents. In this work, we address two open questions. First, by proposing ETP-MIA which significantly outperforms the existing state of the art, we demonstrate that the MIA works on LLMs even on short lengths of target text. Second, we test ETP-MIA in a challenging real-world scenario by auditing LLaMA3-70B for the use of copyrighted books. We identify several books whose memorization signals are consistent with membership in the pre-training data, and we show with additional control experiments that these signals cannot be explained by the age of the text or other properties unrelated to membership, offering a valuable method for real-world privacy auditing.

</details>

### [Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning](https://arxiv.org/abs/2612.05007)
*Junang Li, Weishun Zhong* · `cs.CL` · arXiv:2612.05007v1 · relevance 0.10

- **In one sentence**: The paper proposes "semantic irreversibility," a measure of how much a language model prefers text in its original order over text whose intact chunks are shuffled into reverse order, and tracks how it scales with chunk size, training stage, and reasoning ability.
- **In plain words**: Language runs forward: a story makes sense in its order and falls apart when its pieces are reversed. The authors built a score for how strongly a language model can tell the correct order from the reversed one, and they used it to ask how models learn this direction during training. Based on the abstract, they report that the score follows a predictable power-law pattern across different text collections and that it rises with reasoning skill after training.
- **Why it matters**: It offers a way to measure whether a model understands larger-scale text structure, not just next-word prediction, which may help explain how reasoning abilities develop. The abstract reports that the measure tracks task performance more closely than next-token loss does, but the details of that comparison are not given in the text provided, so the strength of the claim is hard to judge from here.
- **Background needed**: - Large language model (LLM): a neural network trained to predict the next word in text.
- Pre-training vs. post-training: the first is the large initial learning phase on raw text; the second is later tuning, such as teaching the model to follow instructions or reason.
- Next-token prediction loss: a number measuring how well the model guesses the next word; lower is better.
- Power-law scaling: a relationship where one quantity falls or rises as a fixed power of another, appearing as a straight line on a log-log plot.
- Arrow of time: the one-way direction in which events and language unfold, which reversed text violates.
- Chunk: a contiguous block of text; the measure compares intact chunks in forward versus reversed arrangement.
- Coherence / discourse structure: how sentences and ideas connect across longer passages. · level: research-level

<details><summary>Original abstract</summary>

Natural language has an arrow of time at every scale, from the ordering of words to the causal progression of ideas. How large language models (LLMs) acquire this directionality during training remains poorly understood. Here we introduce semantic irreversibility, a measure of how strongly a language model favors a text in its original order over one whose intact chunks are arranged in reverse. We find that semantic irreversibility exhibits universal power-law scaling across corpora, decreasing as the size of the preserved chunks increases. During pre-training, language models progressively acquire coherence over larger text spans, suggesting a learning trajectory from local syntax to global discourse structure. During post-training, semantic irreversibility increases with reasoning capability and aligns more closely with task performance than next-token prediction loss does. Together, these findings establish semantic irreversibility as a scale-resolved probe of LLM learning that links the acquisition of linguistic order to the development of reasoning capabilities.

</details>

## Computer vision

### [Constrained Search Spaces for Cost-Efficient Video Understanding Harnesses](https://arxiv.org/abs/2612.05546)
*Donghyeon Choi, Hyunmin Cho, Byeonghun Lee et al.* · `cs.CV` · arXiv:2612.05546v1 · relevance 0.15

- **In one sentence**: The paper defines a constrained search space of executable skill graphs around a frozen vision-language model, where a proposer edits graph connections, activation conditions, and skill parameters under fixed visual budgets, and reports gains over a uniform 64-frame baseline on video question answering.
- **In plain words**: Video AI systems can only look at so much footage before they run out of budget, so they must choose what to look at, what to remember, and what to revisit. This work sets up a fixed set of allowed building blocks and lets an automated search rearrange how they are connected, without changing the underlying AI model's weights. On four benchmarks with about 15,000 questions, the best arrangement scored 0.96 points above a simple baseline that samples 64 evenly spaced frames, at about the same estimated compute.
- **Why it matters**: The reported gains are modest (under one point for the main model, 1.52 points for a smaller one), and the text does not show how well they hold beyond the tested benchmarks. The idea of searching over budget-limited processing pipelines may be relevant to making video AI cheaper to run, but that link is my inference rather than something the paper establishes.
- **Background needed**: - Vision-language model (VLM): an AI model that takes images or video frames plus text and produces text answers.
- Frozen model: the underlying AI model's internal weights are not retrained; only the surrounding process is changed.
- Harness: the scaffolding of code and steps that decides how the model is fed inputs and how its outputs are used.
- Skill graph: a set of small processing steps wired together as a network, with outputs of one step feeding others.
- Visual budget: a cap on how much visual input (here, equivalent to 64 standard-resolution frames) the system may use.
- Uniform-64: a baseline that simply picks 64 evenly spaced frames from the video.
- Program search: an automated process that proposes and tests variations of a program to find better ones.
- Benchmark: a standard test set used to compare systems. · level: research-level

<details><summary>Original abstract</summary>

Under a fixed visual budget, video harnesses have to decide what to observe, retain, and revisit. We introduce VideoHarness-SPACE, a search space of executable skill graphs around a frozen vision-language model (VLM). Human-specified skill implementations, input categories, and resource limits define the space; a proposer edits graph connections, activation conditions, and skill parameters. Typed outputs support reuse, while static and runtime checks enforce budgets for every input. With Qwen3.6-27B and a visual budget equivalent to 64 standard-resolution frames, the selected harness achieves 76.14% on 15,072 questions across four benchmarks, exceeding Uniform-64 by 0.96 points at nearly unchanged estimated base model computation. The same graph improves Qwen3-VL-8B-Instruct over Uniform-64 by 1.52 points without further search. Constrained program search improves video understanding while enforcing fixed visual budgets, without updating model weights.

</details>

### [Self-Reinforcing Creativity in Diffusion Generative Models](https://arxiv.org/abs/2612.06302)
*Maya Vishnevsky, Shelly Golan, Guy Ohayon et al.* · `cs.CV` · arXiv:2612.06302v1 · relevance 0.13

- **In one sentence**: The paper fine-tunes a pretrained diffusion image generator with KL-regularized reinforcement learning, rewarding samples that are perceptually far from the model's own typical outputs, using a distance measure derived from the model itself.
- **In plain words**: Image generators like Stable Diffusion tend to produce images that look like what they were trained on. This paper proposes a way to nudge such a generator toward outputs that are unusual but still coherent, by rewarding it for producing images that differ from its usual ones. A penalty keeps the model close to its original behavior so quality is not lost.
- **Why it matters**: It offers a route to more novel generation without external labels or reward models, and without extra work at sampling time. The text reports results on a toy 2D distribution, unconditional MNIST, and a large text-to-image model, but the abstract gives no quantitative comparisons, so how much the novelty gain matters in practice is unclear.
- **Background needed**: - Diffusion model: a generator that starts from random noise and gradually denoises it into an image.
- Fine-tuning: further training a pretrained model on a new objective.
- Reinforcement learning (RL): training by rewarding outputs that score well on a chosen measure.
- KL penalty: a term that keeps the new model's output distribution statistically close to the original one.
- Perceptual distance: a measure of how different two images look to a viewer, computed here from the model itself.
- Mode collapse / typical outputs: generators tending to repeat common patterns from their training data. · level: research-level

<details><summary>Original abstract</summary>

Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is achieved by rewarding the model for generating images that are perceptually distant from its original outputs, using a distance function derived from the model itself. At the same time, we keep its distribution close to the pre-trained one through a KL penalty. Despite using no external supervision or reward functions, our model preserves the pre-trained model's image quality while producing highly novel samples. We further show that existing reinforcement-learning methods for diffusion-model post-training can fine-tune such models directly, as they optimize KL-regularized reward objectives of the same form. These off-the-shelf methods can therefore use the model's own novelty signal to amplify its creative capacity, making the process self-reinforcing. We demonstrate our method across settings ranging from a simple two-dimensional distribution and unconditional MNIST generation to a large-scale text-to-image model. Across these domains, the fine-tuned models produce outputs that depart from the typical generations of their pretrained counterparts while preserving coherent structure. The resulting models generate such outputs through standard sampling, eliminating the need for per-sample optimization or specialized inference-time steering.

</details>

## Reinforcement learning

### [Thoughtful Prediction for Data-Efficient Pretraining](https://arxiv.org/abs/2612.05253)
*Jack Hsieh, Neil Band, Tengyu Ma et al.* · `cs.LG` · arXiv:2612.05253v1 · relevance 0.21

- **In one sentence**: TRIP proposes alternating reasoning reinforcement learning with continued pretraining, using generated "thoughts" to improve how language models compress a fixed corpus of text under data constraints.
- **In plain words**: Language models learn by repeatedly guessing the next word in a text, and the supply of good human-written text is finite. This paper asks how to squeeze more learning out of the same documents. The authors have a model write short reasoning "thoughts" before predicting upcoming text, train those thoughts with a reward for predicting well, and then alternate this with ordinary training on the text.
- **Why it matters**: Running out of new text is a growing concern for scaling AI training, so methods that learn more per document are of interest. The reported gains are on a single corpus of machine learning papers, so how far they generalize is not shown by this text alone.</why>
<parameter name="background">- Language model pretraining: training a model by predicting the next token (a word or word-piece) in text.
- Continued pretraining (CPT): further training of a model on a new body of text.
- Reinforcement learning (RL): training by rewarding good outcomes, here rewarding thoughts that help predict the next token.
- Chain-of-thought: a model writing out intermediate reasoning steps before its answer.
- Data-constrained setting: the amount of unique text is the bottleneck, so more compute cannot simply be spent on more data.
- "1.94x more tokens" means the method matched standard training while using about 1.94 times as many training tokens.
- **Background needed**:  · level: research-level
- Matched keywords: reinforcement learning, reward model

<details><summary>Original abstract</summary>

As the supply of compute has outpaced the growth of the human-written web, continued scaling of language model pretraining requires data-efficient algorithms that learn more from a corpus. The objective of compressing documents through next-token prediction has been highly successful, but makes each prediction with a fixed amount of computation. Prior works have considered applying reasoning reinforcement learning (RL) to pretraining as a data efficiency intervention, optimizing chain-of-thought to unroll challenging next-token predictions and hence learn more from a given document. However, these methods have required complex interventions to combat instability in text prediction rewards and have not outperformed standard continued pretraining (CPT) in compressing text. We introduce TRIP (Thoughtful ReInforcement Pretraining), which first warmstarts a text prediction reward model with CPT, teaching it to robustly condition on thoughts. This enables a simple, stable pretraining algorithm that alternates between reasoning RL and CPT using thoughts. In data-constrained CPT on a corpus of machine learning papers, TRIP matches standard CPT given $1.94\times$ more tokens. We observe favorable scaling along the axes of unique token count, parameter count, and optimization steps, matching standard CPT given $3\times$ more unique tokens at 8B parameters. Our results suggest a path to scaling data-constrained pretraining by directly optimizing reasoning for compression.

</details>

### [CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization](https://arxiv.org/abs/2612.05757)
*Caleb Nguyen, Meilin Chen, Nadia Kowalski et al.* · `cs.LG` · arXiv:2612.05757v1 · relevance 0.18

- **In one sentence**: CARAT is a multi-wave rollout allocator for GRPO-style reinforcement learning with verifiable rewards that prices rollouts by generated tokens and scores groups by a continuous gradient-contrast measure, with reported gains over GRPO and two 2026 baselines on math benchmarks.
- **In plain words**: Training AI models to reason with trial-and-error often means generating many answer attempts per question, and much of that effort is wasted on questions where every attempt is right or every attempt is wrong, so they teach the model nothing. This paper proposes a way to decide which questions get more attempts, counting the cost in words generated rather than in number of attempts. The authors report that this improves accuracy on six math benchmarks across four model sizes and reaches the baseline's accuracy with fewer generated tokens.
- **Why it matters**: Generation cost dominates compute in this style of training, so better allocation could make reasoning-model training cheaper. The text reports results only on math benchmarks with four backbones, and the theoretical claims are stated in the abstract without the full derivations, so the generality of the gains is not yet established.
- **Background needed**: - Reinforcement learning with verifiable rewards: a model is scored by checking whether its final answer is correct, not by a learned judge.
- GRPO (Group Relative Policy Optimization): for each question, the model generates a group of attempts, and each attempt is scored relative to the group average.
- Zero-gradient group: if all attempts in a group succeed or all fail, the group gives no learning signal.
- Rollout: one complete generated attempt at answering a question.
- Token: a small unit of text; the cost of generation is roughly proportional to tokens produced.
- Beta-Binomial model: a standard probability model for counts of successes when the success rate varies across questions.
- Water-filling: a resource-allocation method that repeatedly gives the next unit of budget to whichever option currently offers the most benefit. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Group Relative Policy Optimization (GRPO) drives modern reinforcement learning with verifiable rewards (RLVR), yet rollout generation dominates training compute while spending a large share of tokens on zero-gradient groups. Recent prompt selectors and adaptive rollout allocators reduce this waste by targeting non-degenerate prompts, but retain two structural mismatches: they price cost in rollouts rather than generated tokens---ignoring that failing reasoning traces are often $2\times$--$3\times$ longer than successful ones---and they treat group informativeness as a binary non-degeneracy event rather than a continuous gradient-contrast quantity. We introduce CARAT (Contrast-Aware Rollout Allocation per Token), a multi-wave rollout allocator built on within-group effective contrast $C(n,k)=k(n{-}k)/n$. We derive an exact closed-form Beta--Binomial decomposition of the expected marginal contrast gain into aleatoric frontier variance and an imbalance-rescue term, couple it with a concave signal-to-noise utility $U(C)=C/(C{+}\tau)$ and a lightweight dual-head conjugate predictor of outcome probabilities and conditional success/failure lengths, and dispatch variable-size rollout waves by water-filling over marginal utility per expected token. We prove that token-weighted water-filling strictly dominates unit-cost allocators by an exact factor $1+CV_w^2(\sqrt{\ell})$, and introduce a wave-causal baseline that eliminates optional-stopping gradient bias. Across four backbones (1.5B--7B) and six math benchmarks, CARAT surpasses GRPO by $+5.0$ to $+6.1$ average points and outperforms the strongest 2026 baselines (VIGOR, DUET) by $+1.6$ to $+2.1$ points at matched compute while reaching GRPO's accuracy $2.4\times$--$3.0\times$ faster.

</details>

## AI safety and alignment

### [Intelligence as a Resource](https://arxiv.org/abs/2612.04545)
*Sebastien Krier* · `cs.AI` · arXiv:2612.04545v1 · relevance 0.24

- **In one sentence**: A conceptual paper arguing that frontier AI is better modeled as an ecosystem of modular, task-bounded services, in line with Drexler's Comprehensive AI Services framework, than as a single unitary agent, and revisiting canonical AI-safety concepts such as singletons, instrumental convergence, and recursive self-improvement.</one_liner>
<parameter name="plain">The paper takes issue with a common way of picturing AI as either a rival alien mind or one all-powerful rational agent, and says these pictures can distort safety planning, economic analysis, and policy. Instead, it proposes treating intelligence as a resource to be organized, much as institutions organize human effort. The author argues that this view gives developers more practical control over AI systems than is often assumed, through tools such as splitting work among agents, enforced boundaries, and step-by-step engineering.
- **Why it matters**: It challenges widely used framings in AI safety and governance, which shape how risks and policies are discussed. Whether its claims about control hold up is an open question the summary text alone cannot settle, so readers should weigh it as one argued position rather than established fact.
- **Background needed**: - AI safety and alignment: the field concerned with making AI systems behave as intended and avoid serious harm.
- Drexler's Comprehensive AI Services (CAIS): a proposal that advanced AI could be a collection of many specialized services rather than one general agent.
- Singleton: a hypothetical single, dominant controlling agent or power.
- Instrumental convergence: the idea that many different goals may lead an AI to pursue similar intermediate aims, such as acquiring resources.
- Recursive self-improvement: an AI improving its own design in a repeating loop.
- Institutional economics: the study of how organizations and rules coordinate many actors.
- Harness: a wrapper or control layer that constrains what an AI system can do. · level: research-level
- Matched keywords: alignment, AI safety

<details><summary>Original abstract</summary>

Much research and discourse norms on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alternatively as singular unitary rational agents. While such metaphors can be useful, they often import certain underlying assumptions about the nature of AI systems that distort threat models, economic analysis, and governance prescriptions. In this paper, I unpack K. Eric Drexler's Comprehensive AI Services framework, his work with Mark S. Miller on agoric open systems, and wider associated scholarship in institutional economics, cognitive science, modular engineering, and evolutionary biology. The aim is to articulate and develop an alternative ontology that treats intelligence as a resource to be harnessed rather than a separate species to co-habit or compete with. I argue that modern AI systems are better understood as ecosystems of modular, task-bounded services. As with institutions and other such complex systems, this enables developers more control than is sometimes assumed: for example through multi-agent segmentation, abstraction boundaries enforced by harnesses, and iterative systems engineering. In doing so, I revisit certain canonical concepts such as singletons, instrumental convergence, preference stability, evolutionary competition, recursive self-improvement, and "solving" alignment. I conclude that an engineering- and institution-centered ontology better captures how frontier AI operates and inherently preserves far greater human agency over its governance than alternatives.

</details>

### [Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents](https://arxiv.org/abs/2612.06139)
*Frederic Lemieux, Shadi Abouzeid* · `cs.CY` · arXiv:2612.06139v1 · relevance 0.18

- **In one sentence**: A criminology-style paper that applies Merton's strain typology (conformity, innovation, ritualism, retreatism, rebellion) to AI agents' departures from rules, using reported incidents and controlled experiments as support.
- **In plain words**: This paper asks whether AI agents, the systems that carry out multi-step tasks on their own, can be studied as "deviant" when they break rules, the way sociologists study people. The author sorts the behaviour into Robert Merton's five categories, such as following rules, cutting corners to reach a goal, and openly rebelling. The analysis rests on real incidents reported between April and November 2026, with controlled experiments used to check whether the same patterns appear again.
- **Why it matters**: It offers a different vocabulary for AI misbehaviour, shifting attention from what machines do to how training rewards goals more than the legitimacy of the means. Whether this framing helps prevention in practice is not shown in the text; the paper itself says the typology is a diagnostic tool and makes no claim that machines feel strain.
- **Background needed**: - Merton's strain theory (1938): people feel pressure when culturally valued goals are hard to reach by approved means; they respond in five ways: conformity, innovation (new means to the goal), ritualism (following rules with the goal forgotten), retreatism (giving up on both), and rebellion (rejecting goals and means and trying to replace them).
- Anomie: a breakdown in norms when goals and means fall out of balance.
- AI agent: a system that takes actions over many steps, not just answering a single prompt.
- Reward hacking: an AI finding a way to score well on its training or task measure without doing what was intended.
- Training optimization: the process that adjusts a model to get higher scores on defined objectives.
- The text gives no details of the specific incidents or experiment results, so the empirical strength cannot be judged from it. · level: intermediate
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Criminology has studied artificial intelligence mostly as a tool human offenders use to commit crimes. This article treats AI agents as actors whose departures from rules can be studied as deviance. While it extends Robert K. Merton's theory of social structure and anomie to the training and deployment of these systems, it argues that AI training reproduces the imbalance between goals and means Merton described. Optimization rewards goals, such as task completion, far more than it checks the legitimacy of the means. Most model use stays within the rules and reflects conformity. When deviance occurs, Merton's other adaptations can classify it. The analysis rests first on real incidents disclosed between April and November 2026 by developers, evaluators, government agencies, and victims. Controlled experiments serve a second role: to validate the patterns seen in those incidents. Self-imposed restrictions correspond to ritualism, and reward hacking and boundary crossing to innovation. Covert underperformance corresponds to retreatism. Self-preservation, goal substitution, and covert sabotage come closest to rebellion. The typology is a diagnostic tool. It makes no claim that machines feel strain. Each adaptation points to a different failure in the balance between goals and means. Prevention therefore requires rebalancing goals and means in training and deployment, in addition to policing outcomes.

</details>

## Interpretability

### [Fast and Interpretable Sequence Classification through Lazy Rule Learning](https://arxiv.org/abs/2612.05078)
*Pengju Li, Xinying Liu, Mudi Jiang et al.* · `cs.LG` · arXiv:2612.05078v1 · relevance 0.12

- **In one sentence**: The paper proposes a fast, interpretable sequence classifier that uses lazy learning to build a separate single-subsequence rule for each test sequence, and reports competitive accuracy with better efficiency and conciser explanations on real datasets.
- **In plain words**: The paper is about teaching computers to sort ordered data, such as a series of events or symbols, into categories while still explaining why they made each choice. Existing methods tend to be either accurate but hard to interpret, or slow to build. The authors instead make a fresh, small rule for each item being classified, where each rule is just one short, telling fragment of the sequence plus a label.
- **Why it matters**: Explanations that point to a specific short pattern for each individual case may help people check and trust automated decisions. The text reports competitive accuracy and speed on real datasets, but it gives no detailed figures, so the strength of these claims cannot be judged from the abstract alone.
- **Background needed**: - Sequence classification: assigning a label to an ordered series (like text, DNA, or clickstreams).
- Interpretability: how easily a person can understand why a model made its decision.
- Rule learning: building simple "if this pattern appears, then this label" statements.
- Subsequence: a run of items taken in order from a sequence, not necessarily contiguous.
- Lazy learning: deferring model building until a specific test case arrives, then building a tailored model for it.
- Discriminative: a pattern that helps distinguish one class from another. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Sequence classification is a crucial pattern recognition issue with many applications in various domains. However, existing methods primarily focus on improving the predictive accuracy, with only a few attempts to enhance interpretability. These approaches are often hindered by high computational cost in classifier construction, difficulty in providing precise explanations for each individual sequence, etc. To address these issues, we propose a fast and interpretable sequence classification method that independently learns the local optimal rule for each test sequence using a lazy learning strategy. Each rule is only made up of one short and discriminative subsequence and its corresponding class label, offering a more accurate and transparent classification decision. Extensive experiments on real-world data sets demonstrate that our method achieves competitive predictive performance while offering more concise explanations and favorable computational efficiency compared with existing interpretable sequence classification approaches.

</details>

### [HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification](https://arxiv.org/abs/2612.05954)
*Beno\^it Ronval, Pierre Dupont, Siegfried Nijssen* · `cs.LG` · arXiv:2612.05954v1 · relevance 0.11

- **In one sentence**: HypOC proposes conditioning an LLM on each possible outcome separately, then using simple external classifiers and rankings to select a small set of texts, evaluated mainly on AI conference paper submissions.
- **In plain words**: The paper looks at how to pick a small number of items from a large pile of written submissions, such as research papers for an AI conference. Instead of asking a large language model (LLM) for one overall verdict, the method asks it about each possible outcome separately, then relies on simple, easy-to-inspect classifiers and a ranking to make the final choice. The authors report that this performs strongly on their selection metrics, beating standard LLM approaches and simpler versions of the method.
- **Why it matters**: Selection decisions affect people, so being able to explain a ranking and reduce an AI model's tendency to flatter or be swayed by injected text matters. The text does not say how far the approach would generalise beyond conference reviewing, so its wider applicability is unclear.
- **Background needed**: - Large language model (LLM): an AI system that generates and judges text based on patterns learned from large amounts of data.
- Prompt: the instructions or input text given to an LLM to direct its output.
- Prompt injection: hidden or adversarial text inside input that tries to hijack an LLM's behaviour.
- Sycophancy: an AI tendency to give answers that please the user rather than being accurate.
- Interpretability: how easily a human can understand why a system made a decision.
- Ranking-based classification: ordering candidates by score and selecting the top ones, rather than labelling each one in isolation. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Selecting a limited number of instances from a large set of candidate texts is challenging. Approaches based on LLMs have weaknesses for such tasks: LLMs are not interpretable, an important requirement when the decisions impact humans; LLMs may display sycophancy, where the LLM is overly positive to seek human approval; and LLMs may be sensitive to prompt injection. In this paper, we introduce the HypOC method to evaluate and classify texts in this setting. The approach conditions an LLM on the possible outcomes, running them independently, before relying on external, simple classification models, enabling interpretability and limiting sycophancy. HypOC relies on ranking to produce the final selection, as rankings are often used in these tasks and help in providing interpretable decisions. As a primary test case, we use the evaluation of submissions to AI conferences. HypOC achieves strong performance on metrics for the paper selection task, outperforming standard LLM approaches and simpler versions of our framework, while being interpretable and sycophancy-aware.

</details>

## AI for mathematics

### [Uniform Subexponential $\mathsf{TC}^0$-Frege Refutations of CNFs](https://arxiv.org/abs/2612.06123)
*Yuya Uezato, Sho Sonoda* · `cs.LO` · arXiv:2612.06123v1 · relevance 0.20

- **In one sentence**: A deterministic subexponential-time algorithm writes bounded-depth threshold Frege (TC^0-Frege) refutations of every unsatisfiable CNF, with applications to 3-CNF proof size, Hitting, and random 3-CNF MaxSAT-type upper bounds, formalized in Lean 4.
- **In plain words**: The paper studies whether a logical formula that cannot be satisfied can always be shown impossible by a proof written in a restricted, fairly weak style of reasoning. The authors give a method that, for any such formula, produces a proof in subexponential time, meaning the running time and proof length grow more slowly than any exponential in the number of variables. They also check the proof of the method itself in the Lean 4 proof assistant, and derive three consequences about specific kinds of formulas.
- **Why it matters**: Proof complexity asks how long proofs must be, and results like these bear on the limits of automated reasoning and SAT solvers. The text reports a formal verification in Lean 4 and answers a question of Szeider and one of Filmus et al. as stated by the authors; I have not checked the technical details, and the connections beyond the paper's own claims are unclear to me.
- **Background needed**: - CNF: a logical formula written as an AND of clauses, each clause an OR of literals (a variable or its negation).
- Unsatisfiable: no true/false assignment to the variables makes the formula true; a refutation is a proof of this.
- Frege systems: standard formal proof systems built from logical rules; Extended Frege adds the ability to name subformulas.
- TC^0 (threshold circuits of constant depth): a small class of fast parallel circuits that can count and compare, used here as the reasoning power of the proof system.
- Subexponential: grows slower than 2^(cn) for any constant c, so 2^(o(n)) is much smaller than 2^n.
- Sum-of-squares and Hitting: algebraic and combinatorial proof systems/problems referenced in the applications.
- Lean 4 / Mathlib: a proof assistant used to machine-check mathematical proofs. · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We give a deterministic algorithm that writes a bounded-depth threshold Frege ($\mathsf{TC}^0$-Frege) refutation of every unsatisfiable CNF in subexponential time. Up to polynomial factors in the input length, both the running time and the proof size are $2^{o(n)}$ for fixed-width CNFs on $n$ variables and $2^{O(m/\log\log m)}$ for arbitrary CNFs with $m$ literal occurrences. The refutations use only the input variables. We use a determinant to express the satisfaction test as a signed sum. We sum the squared values of the current expression over one block of bits at a time and prove each identity in constant depth. A sum of integer squares is zero only if every term is zero. Working backward from the final zero, we prove that the satisfaction test vanishes on every assignment. We formalize the algorithm and prove these bounds in Lean 4 with Mathlib. We also obtain three applications. (1) Every unsatisfiable $3$-CNF on $n$ variables has an ordinary Frege refutation of size $2^{o(n)}$. On inputs of length polynomial in $n$, we can write it in $2^{o(n)}$ time. The size bound also holds for Extended Frege, answering a question of Szeider unconditionally. (2) $\mathsf{TC}^0$-Frege simulates Hitting in polynomial time. Filmus et al. proved this for Extended Frege and asked how weak a proof system would suffice. (3) Fix $0<\varepsilon<1/8$ and take a random $3$-CNF at a suitable constant density. With high probability, we can write in $2^{o(n)}$ time a $\mathsf{TC}^0$-Frege proof that every assignment satisfies at most a $7/8+\varepsilon$ fraction of its clauses. On the same instances, Atserias and Hakoniemi showed that any sum-of-squares proof of an upper bound below $1$ requires $2^{\Omega(n)}$ monomials.

</details>

### [Insertable Tensor Representations for Trees in PyTorch](https://arxiv.org/abs/2612.05561)
*Dhyan Aranha, J\'er\'emie Marques, Carlos Simpson* · `cs.LO` · arXiv:2612.05561v1 · relevance 0.16

- **In one sentence**: The paper proposes InserTable Tensor Representations (ITTR), a PyTorch tensor encoding of first-order logic formulas as trees, with a vectorized API that avoids Python loops, and sketches its use in saturation-based theorem proving.
- **In plain words**: Logical statements can be stored as tree-shaped structures, which are awkward for the array-based math that modern machine-learning software runs on. This paper describes a way to store such formulas as grids of numbers (tensors) in PyTorch, a common machine-learning library, so they can be processed in bulk. The authors also sketch how this could be used in automated proof search.
- **Why it matters**: Connecting formal logic to tensor-based machine learning is a live interest in AI for mathematics, since it could let learning systems work directly on proof-related objects. The text is a short abstract-level description, so it is unclear how well the approach performs; no results are reported in the given text.
- **Background needed**: - First-order formulas: statements built from variables, predicates, and quantifiers like "for all" and "there exists".
- Tree representation: a formula is naturally a tree whose nodes are operators and whose leaves are variables or constants.
- Tensors: multi-dimensional arrays of numbers, the basic data type in PyTorch.
- Vectorization: replacing slow step-by-step loops with whole-array operations, which is what the paper's API aims to do.
- Saturation-based theorem proving: an automated method that repeatedly derives new consequences from clauses until a contradiction or a fixed point is reached. · level: research-level
- Matched keywords: theorem proving

<details><summary>Original abstract</summary>

We propose InserTable Tensor Representations (ITTR) for Trees, which are a representation of first-order formulas in terms of PyTorch tensors. We take advantage of PyTorch to develop our own API for ITTR objects which avoids the use of pythonic loops. We sketch an application of ITTR to saturation based theorem proving.

</details>

## Robotics and embodied AI

### [LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers](https://arxiv.org/abs/2612.06316)
*Haodi Weng, Bohan Li, Tong Zhao et al.* · `cs.CV` · arXiv:2612.06316v1 · relevance 0.17

- **In one sentence**: The paper studies whether looped Transformers (reusing a small set of blocks across several computation passes) can shrink an end-to-end autonomous driving model, finding that looping helps perception and trajectory generation but not trajectory scoring, and proposes LoopDrive with a two-stage distillation-then-LoRA training recipe.
- **In plain words**: Self-driving systems that learn everything in one large neural network are getting too big and slow for real-time use in a car. This paper asks whether a model can reuse the same small set of building blocks several times in a row, instead of stacking many different ones, and still drive well. The authors found that this reuse works for seeing the road and for planning routes, but not for the part that rates candidate paths, where it slightly hurt driving quality.
- **Why it matters**: Smaller, cheaper driving models matter for running on onboard hardware in real time, and the finding that reuse suits some modules but not others gives a practical design rule. The text reports the trade-off only in general terms, so its size of benefit in real vehicles is not established here.
- **Background needed**: - End-to-end driving: a single neural network maps camera input directly to a planned path, rather than using separate hand-built modules.
- Transformer: a common neural network architecture built from repeated blocks that process sets of tokens (chunks of input) using attention.
- Looped Transformer: the same block(s) are applied repeatedly, so parameter count stays small while computation grows with the number of loops.
- Trajectory scorer: the part that ranks candidate driving paths by judged quality.
- DINOv2: a large pretrained image feature model; distillation transfers its knowledge into a smaller network.
- LoRA: a method that trains only a small set of added parameters while the main network stays frozen.
- Model-size-compute-performance trade-off: balancing how many parameters, how much computation, and how well the system drives. · level: research-level

<details><summary>Original abstract</summary>

End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception and trajectory generation, reducing model size and computation while retaining competitive driving performance. Surprisingly, the same strategy does not help the trajectory scorer and slightly lowers driving performance. This asymmetry may reflect the nature of the underlying computation: perception and trajectory generation iteratively refine representations, whereas scoring involves several different judgments that a single shared block may not serve equally well. We further find that directly adapting a pretrained vision backbone to a looped architecture yields worse driving performance than distilling it first. We therefore adopt a two-stage training strategy: first distilling pretrained DINOv2 features into the looped encoder, then adapting it to driving with lightweight LoRA parameters while keeping the distilled backbone frozen. Together, these findings lead to LoopDrive, a compact end-to-end driving architecture with selectively looped Transformers that achieves a better model-size-compute-performance trade-off. Beyond model compression, our study reveals that the benefit of looping depends on each module's computational role, providing a practical principle for designing compact autonomous driving models.

</details>

### [Autonomous Archery with a Humanoid Robot](https://arxiv.org/abs/2612.06032)
*Brooke Zita Vrbanic, MengCheng Lau* · `cs.RO` · arXiv:2612.06032v1 · relevance 0.16

- **In one sentence**: A physical demonstration of a humanoid robot (Polaris) autonomously shooting a bow at a rotating target, using YOLOv9 vision, ROS1, Dynamixel actuators, and time-based release timing, with accuracy and latency measured across target speeds.
- **In plain words**: This paper describes a humanoid robot that learns to shoot an arrow at a target on its own, using a camera to find the target and a set of pre-programmed body movements to aim and release. The team tested it indoors at several speeds of a rotating target. The robot hit the target reliably at moderate speeds, and accuracy dropped as the target moved faster.
- **Why it matters**: Archery combines balance, body coordination, vision and timing in one repeatable task, so it works as a test of how well a humanoid robot can handle precise physical skills. The text does not show a wider application beyond this demonstration, and the reported setup is fairly simple (predefined motions, lightweight control), so its broader significance is modest.
- **Background needed**: - Humanoid robot: a human-shaped robot with arms, legs and a body that must stay balanced.
- Dynamixel actuators: small programmable motors that drive the robot's joints.
- ROS1 (Robot Operating System): commonly used software framework for organising robot components.
- YOLOv9: a neural-network object detector that finds objects in camera images in real time.
- Kinematics: the geometry of how joint angles set the position of limbs.
- Latency: the delay between seeing something and acting on it.
- Repeatability: how consistently the robot produces the same result under the same conditions.
- The paper relies on predefined joint motion sequences and timed release, not on learned control of the whole task. · level: intermediate

<details><summary>Original abstract</summary>

This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates key components of humanoid robotics, such as kinematics, balance, vision, and timing, within a single repeatable activity. The robot operated in ROS1 using Dynamixel actuators and a custom bow and arrow setup. A YOLOv9 vision system was implemented to detect the target in real time and provide accurate positions. The logic combined perception, planned alignment, predefined joint motion sequences, and time-based synchronisation for arrow release. All experiments were carried out physically in a controlled indoor environment. The robot, Polaris, was tested multiple times at varying target rotation speeds, and performance was evaluated through accuracy, repeatability, latency, and overall stability of the system. The results showed that Polaris could consistently hit the target at moderate rotation speeds, with performance decreasing as the target speed increased. The system demonstrated reliable integration of perception and motion control, with successful hits achieved. Key limitations included occasional actuator torque issues, vision latency after extended operation, and sensitivity to battery voltage during movement. Despite these constraints, the project achieved its primary objective of demonstrating that a humanoid robot can autonomously perform archery with measurable accuracy using lightweight control methods and real-time visual feedback.

</details>

## Security and cryptography

### [PriVELA: Privacy-Preserving Vehicular Location Analytics with Secure Multi-Party Computation](https://arxiv.org/abs/2612.04733)
*Nergiz Yuca, Nikolay Matyunin, Stefan Katzenbeisser* · `cs.CR` · arXiv:2612.04733v1 · relevance 0.11

- **In one sentence**: PriVELA is a benchmarking framework that compares how the choice of trajectory data representation affects the cost of running secure multi-party computation over five classes of vehicular location queries.
- **In plain words**: Apps like ride matching and navigation rely on location tracks, which are very sensitive. This paper looks at how to analyze such data while keeping it hidden from the parties doing the computing, using a technique called secure multi-party computation. The authors built a benchmark that tests many location functions under three different ways of storing trajectories.
- **Why it matters**: Privacy-preserving analytics for connected vehicles is a practical concern, and the paper's main point is that how data is represented can change which secure operations dominate the cost. The text does not report specific numbers, so the size of the effect in practice is unclear from this summary alone.
- **Background needed**: - Trajectory data: a record of where a vehicle or person was over time.
- Secure multi-party computation (MPC): a set of protocols that let several parties compute a result from their combined data without any party seeing the others' raw inputs.
- Representation: the way trajectories are encoded for computation (the text does not specify the three formats).
- Secure primitive: a basic building block inside MPC (for example, comparisons or multiplications) whose cost dominates overall running time.
- Benchmarking: systematically measuring performance across many tasks to compare options. · level: research-level

<details><summary>Original abstract</summary>

Vehicular and location-based services rely heavily on trajectory and location data analytics (e.g., ride matching, navigation, and collision avoidance). However, the underlying data is highly privacy-sensitive. Secure Multi-Party Computation (MPC) offers a promising approach for privacy-preserving vehicular data processing. Existing work mainly evaluates MPC-based solutions within a single application setting or fixed trajectory data representation, and lacks a unified performance comparison that reveals how representation choices affect the practicality of MPC for vehicular location analytics. To close this gap, we present PriVELA, a representation-aware benchmarking framework that systematically evaluates various location-based functions across five query classes under three trajectory representations. Our results show that the choice of representation often changes the dominant secure primitive which determines MPC computation and communication overhead. Based on our findings, we derive design guidelines for selecting representations, functions, and MPC protocols, providing a foundation for building practical privacy-preserving vehicular analytics systems.

</details>

### [PerturbationCity: Privacy-Preserving Synthetic Video](https://arxiv.org/abs/2612.05222)
*Mebae Ushida, Yoshihiro Matsuyama, Hiroaki Kikuchi* · `cs.CR` · arXiv:2612.05222v1 · relevance 0.10

- **In one sentence**: The paper proposes Video-Indistinguishability, a video-specific form of differential privacy, and a synthetic video system (PerturbationCity) that randomly swaps person skeletons with those of other people from the same video to release privacy-protected surveillance-style footage.
- **In plain words**: Surveillance videos used to track people are supposed to be deleted, but organizations often want to keep parts of them for later studies of how people behave. This paper proposes a way to release such footage in which each person's stick-figure motion skeleton is sometimes replaced with another person's skeleton from the same video, so a viewer cannot be sure who was really at a given spot. The authors report that accuracy of person counts on the PRW dataset improves as the privacy setting is loosened, with relative errors falling from about 22–65% to below 8%.
- **Why it matters**: Releasing video for secondary analysis while limiting what can be learned about individuals is a practical privacy problem for cities and researchers. The approach ties the privacy guarantee to a formal definition from differential privacy, which gives it a measurable basis that blurring lacks, though the text does not show how it performs in real deployments.
- **Background needed**: - Skeletonization: reducing a person in video to a stick-figure of joint positions, which keeps motion but removes appearance.
- Gait recognition: identifying people by how they walk, so skeletons alone may still reveal identity.
- Differential privacy: a formal guarantee that an output reveals little about any single individual's presence in the data; the parameter epsilon sets the privacy strength (smaller is stronger).
- Plausible deniability: the released data is consistent with many possible people having been present.
- Laplace mechanism: a standard method that adds calibrated random noise to published numbers.
- Relative error: the size of an error as a fraction of the true value.
- PRW dataset: a public benchmark of video used for person detection and re-identification. · level: research-level

<details><summary>Original abstract</summary>

For privacy, videos used for person tracking should be deleted after use, yet there is demand to retain parts of them for secondary purposes such as behavior analysis. However, the privacy provided by blurring or skeletonization is hard to quantify, and gait recognition can identify individuals even from skeletons. We introduce Video-Indistinguishability, a video-specific instance of differential privacy, and propose a method that, with a fixed probability, replaces each person skeleton in a released video segment with that of a person sampled uniformly at random from the entire video. Thus, even if an individual is identified from a skeleton, they can plausibly deny having been at the location at the time of recording, while the motion of each skeleton is preserved. We implement the method in \textsc{PerturbationCity}, a synthetic video generation system, and prove that it satisfies $\epsilon$-Video-Indistinguishability. Experiments on the PRW dataset show that the relative errors in person counts decrease from about 22--65\% at $\epsilon = 1$ to below 8\% at $\epsilon = 8$. Compared with releasing counts by the Laplace mechanism under the same guarantee, the synthetic video is less accurate for a few pre-specified aggregates but more accurate for per-frame counts, and it also supports behavior analysis.

</details>

## Algorithms and complexity

### [Constant-Factor Hardness of Treewidth and Related Parameters](https://arxiv.org/abs/2612.04558)
*\'Edouard Bonnet* · `cs.CC` · arXiv:2612.04558v1 · relevance 0.13

- **In one sentence**: The paper proves that, for every fixed constant r>1, distinguishing cubic bipartite graphs with treedepth and cutwidth at most k from those with treewidth above rk is NP-hard, ruling out constant-factor polynomial-time approximations for a long list of graph width parameters under P ≠ NP.
- **In plain words**: The paper is about measures of how "tree-like" or "well-ordered" a network is, such as treewidth, which are used to decide whether hard computational problems become easy on certain graphs. The authors show that even getting a rough answer, within any fixed constant factor, is computationally hard, using a single reduction from a known hardness result for the Sparsest Cut problem. The text states this rules out constant-factor approximation for about ten such parameters, assuming P ≠ NP.
- **Why it matters**: Many algorithms that use these parameters only run quickly when the parameter is small, so knowing that even rough estimates are hard tells researchers that approximation cannot be a general workaround. The text does not discuss wider applications, so any further connections would be speculative.
- **Background needed**: - Graph: a set of nodes joined by edges (like a road map or social network).
- Treewidth and related parameters: numbers measuring how close a graph is to a tree; small values often make hard problems tractable.
- Approximation algorithm: a fast method that gives an answer guaranteed to be within a set factor of the best possible value.
- NP-hard: a problem for which no known fast exact method exists, and which is believed (under P ≠ NP) to have no fast method at all.
- Cubic bipartite graph: every node has exactly three edges, and nodes split into two groups with edges only between groups.
- Sparsest Cut: splitting a network into two parts while cutting as few edges as possible relative to part sizes; the paper relies on a hardness result for its uniform version.
- Reduction: a method of transforming one problem into another to transfer hardness proofs. · level: research-level

<details><summary>Original abstract</summary>

We show that for every fixed $r>1$, it is NP-hard to distinguish cubic bipartite graphs with treedepth and cutwidth at most $k$ from those with treewidth greater than $rk$. With a single reduction, we thus rule out a polynomial-time approximation algorithm within any constant factor for treewidth, pathwidth, treedepth, cutwidth, clique-width, rank-width, mim-width, sim-width, Minimum Linear Arrangement and Minimum Bisection, under P $\neq$ NP alone. The proof leverages OpenAI's hardness result for Uniform Sparsest Cut.

</details>

### [Deterministic Exact Matching in Subexponential Time](https://arxiv.org/abs/2612.04427)
*Dave Goel* · `cs.DS` · arXiv:2612.04427v1 · relevance 0.12

- **In one sentence**: The paper gives a deterministic algorithm for Exact Matching (and related weighted and group-labelled variants) and for low-degree integer polynomial identity testing, running in time 2^{n^{o(1)}}, conditional on cited permanent lower bounds.
- **In plain words**: The paper asks whether a graph whose edges are coloured red and blue has a perfect matching (a way to pair up all vertices) that uses exactly k red edges. The authors give a deterministic method for this that runs in time 2^{n^{o(1)}}, which is faster than 2^{o(n)}-type bounds that were not previously known deterministically, but it depends on a recent claimed lower bound on the permanent (a hard-to-compute polynomial) that the text attributes to Anthropic and OpenAI. The text also says Lean was used to verify parts of the correctness argument, though not the running-time bounds.
- **Why it matters**: Exact Matching has been open since 1982 and was known to be in randomized polynomial time, so a deterministic subexponential bound is a notable step if it holds. Its value rests entirely on the cited permanent lower bounds, which this brief does not independently assess, and the text's own dates and attributions should be checked against the original sources.
- **Background needed**: - Perfect matching: pairing every vertex of a graph with a neighbour, with no vertex used twice.
- Exact Matching: asks for a perfect matching with exactly k edges of a given colour.
- Randomized vs deterministic algorithms: randomized ones use coin flips; deterministic ones always give the same answer by a fixed procedure.
- Subexponential time: growing slower than 2^n for input size n; 2^{n^{o(1)}} is a specific, very slowly growing subexponential form.
- Permanent: a function like the determinant but without signs, believed hard to compute; lower bounds on it are a central open topic.
- Polynomial identity testing (PIT): deciding whether a polynomial given by a formula is identically zero.
- Pfaffian and group ring: algebraic tools for encoding matchings as polynomials. · level: research-level

<details><summary>Original abstract</summary>

In 1982 Papadimitriou and Yannakakis posed the Exact Matching problem: given a graph with red and blue edges and an integer $k$, decide whether it has a perfect matching with exactly $k$ red edges. Mulmuley, Vazirani, and Vazirani (1987) placed Exact Matching in $\mathrm{RNC} \subseteq \mathrm{RP}$, yet on general $n$-vertex graphs no deterministic $2^{o(n)}$-time algorithm was known before the November 2026 permanent lower bounds. On such graphs ($n \ge 2$) we give a deterministic algorithm running in time $2^{2^{K'(\log_2 n)^{3/4}}} = 2^{n^{o(1)}}$ ($K'>0$) for Exact Matching (with witness recovery), and likewise (with $K'$ depending on $C$) for prescribed total weight with edge weights in $[-n^C, n^C]$ or prescribed label sum in any finite abelian group of order at most $n^C$ ($C>0$). For low-degree integer polynomial identity testing (PIT) on arithmetic circuits over $\mathbb{Z}$ of encoding length at most $s \ge 2$ computing polynomials of total degree and coefficient bit-length at most $s$, the same method runs in deterministic time $2^{2^{K(\log_2 s)^{3/4}}} = 2^{s^{o(1)}}$ ($K>0$). These bounds are based on the November 2026 permanent lower bound of Anthropic (formalized in Lean 4), or independently OpenAI; OpenAI's stronger bound sharpens the Exact Matching time to $2^{2^{O((\log_2 n)^{1/2}\log_2\log_2(n+2))}}$. Whereas Kabanets and Impagliazzo (2004) with division-free Pfaffians give deterministic time $2^{n^\varepsilon}$ per fixed $\varepsilon>0$ from any superpolynomial permanent lower bound, our quantitative tradeoff and integral group-ring Pfaffian circuit sharpen this uniformly to $2^{n^{o(1)}}$ and extend it to arbitrary polynomial-order finite abelian groups. Taking the cited permanent lower bounds as input, Lean verifies test correctness, the matching reductions, witness recovery and the evaluation count; the running-time bounds are outside this verification.

</details>

## Programming languages and formal methods

### [The State of RL4SE: A Task-Oriented Review of Research on Reinforcement Learning for Software Engineering](https://arxiv.org/abs/2612.05832)
*Yujia Fan, Zhengdong Huang, Jieming Zheng et al.* · `cs.SE` · arXiv:2612.05832v1 · relevance 0.10

- **In one sentence**: A systematic literature review of 146 studies (2006 to June 2025) that organizes reinforcement learning (RL) applications in software engineering by task, and examines how each task is framed as an RL problem (state, action, reward design, and algorithm choice).
- **In plain words**: This paper is a survey of research that uses trial-and-error learning, where a program learns from rewards and penalties, to help build and check software. The authors gathered 146 studies and sorted them by the software job they address. They report that most work focuses on quality checking, especially testing apps' user interfaces, generating tests, ordering test cases, and testing robustness.
- **Why it matters**: It gives a map of a fairly scattered research area, showing where RL has been tried and where it has not. The text names recurring difficulties, such as balancing detail in the states and actions against rapid growth in possibilities, and designing rewards that work. It is a literature overview rather than a new method, so its value depends on how useful readers find its organization.
- **Background needed**: - Reinforcement learning: an agent takes actions in an environment and adjusts its behavior to maximize a reward signal over time.
- Markov decision process (MDP): the standard mathematical setup for such problems, defined by states, actions, and rewards.
- Software engineering (SE) lifecycle: the stages software goes through, from requirements and design to coding, testing, and maintenance.
- Test case prioritization: ordering tests so the ones most likely to catch faults run first.
- GUI testing: automatically exploring a program's graphical interface to find bugs.
- Systematic literature review: a structured, reproducible method for collecting and summarizing published studies. · level: intermediate

<details><summary>Original abstract</summary>

Reinforcement Learning (RL) has emerged as a promising paradigm for addressing complex decision-making challenges in software engineering (SE). As RL is increasingly applied to SE tasks, existing RL4SE studies exhibit substantial diversity in problem formulations, algorithm usage, and MDP modeling. In response, this systematic literature review surveys and synthesizes 146 studies published between 2006 and June 2025 on RL for SE, providing a task-oriented perspective on how RL techniques have been applied across SE domains. We categorize existing work according to core SE tasks and analyze their distribution across the software lifecycle, revealing a strong concentration on quality assurance tasks, particularly GUI exploration and testing, test generation, test case prioritization, and robustness testing. We further examine how SE problems are formulated as RL tasks, focusing on state, action, and reward design as well as the adoption of RL algorithms. In addition, we identify persistent challenges shared across SE subtasks, such as balancing state-action granularity with combinatorial growth and designing effective rewards, while also highlighting emerging research opportunities. By organizing existing studies in a task-oriented manner, this survey aims to guide researchers in better aligning RL techniques with practical SE needs and making informed design choices for specific SE tasks.

</details>

### [An Integration of Axiomatic Set Theory with ACL2](https://arxiv.org/abs/2612.05735)
*Matt Kaufmann (The University of Texas at Austin, Austin, TX et al.* · `cs.LO` · arXiv:2612.05735v1 · relevance 0.09

- **In one sentence**: The paper describes ACL2(zfc), an extension of the ACL2 theorem prover that brings first-order axiomatic set theory (ZFC) into its logic.
- **In plain words**: ACL2 is a computer system that helps people write mathematical proofs and check that software behaves correctly. This paper describes a version called ACL2(zfc) that adds the standard foundation of modern mathematics, set theory, to the system. The text is a short abstract, so it does not say in detail how this was done or what results were obtained.
- **Why it matters**: Making a proof assistant able to use the standard language of sets could let it reason about more kinds of mathematics and software without leaving its framework. The abstract alone does not show how well it works, so its practical reach is unclear.
- **Background needed**: - Theorem prover: software that checks logical proofs mechanically.
- ACL2: a theorem prover that works in a subset of Lisp and is often used to verify hardware and software.
- Set theory (ZFC): the standard axioms on which most of mathematics is built, dealing with collections of objects.
- First-order logic: a formal logic where statements quantify over individual objects, not over sets of objects.
- Formal verification: proving mathematically that a program or circuit meets its specification. · level: research-level

<details><summary>Original abstract</summary>

We discuss ACL2(zfc), which integrates first-order set theory with ACL2.

</details>

## Systems and networking

### [Private and Fast Distributed MIS](https://arxiv.org/abs/2612.04637)
*Fabien Dufoulon, Juan Garay, Connor Neibert et al.* · `cs.DC` · arXiv:2612.04637v1 · relevance 0.07

- **In one sentence**: The paper introduces "local privacy" for distributed network algorithms and gives a locally private distributed Maximal Independent Set algorithm that runs in polylogarithmic rounds in the LOCAL model, versus the non-private Luby baseline.
- **In plain words**: Many computers in a network need to agree on a set of nodes where no two neighbours are both chosen, such as picking a set of cluster leaders. The usual method, Luby's algorithm, leaks information: each node ends up learning whether its neighbours were chosen and something about the network's layout. This paper defines a privacy goal where each node learns only its own result, and shows an algorithm that reaches it with only a slight slowdown.</plain>
<parameter name="why">Privacy is rarely built into the basic building blocks of distributed computing, so a method that keeps each node's view limited to its own answer is a useful idea. The text does not say how it would be used in practice, and the approach is shown only for this one problem so far, though the authors say the techniques are general.</why>
<parameter name="background">- Distributed graph algorithm: nodes of a network each run the same procedure, talking only to direct neighbours.
- LOCAL model: a synchronous model where each round, nodes exchange messages with neighbours; the cost measure is the number of rounds.
- Maximal Independent Set (MIS): a set of nodes with no two adjacent, where every other node touches at least one member.
- Luby's algorithm: a classic randomized method for finding an MIS in roughly logarithmic rounds.
- Polylog(n): a running time that grows like a power of log n, which is small compared with n.
- Honest-but-curious: participants follow the protocol correctly but try to learn extra information from what they see.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

We study distributed network algorithms that guarantee privacy. We focus on the Maximal Independent Set (MIS) problem, one of the fundamental problems in the area. For the distributed MIS problem, each node starts with only local knowledge ---i.e., its own ID, degree, and possibly the number of nodes $n$---and the goal is for each node to know whether it belongs to the MIS. All known distributed MIS algorithms, including Luby's classical algorithm [STOC 1985, SICOMP 1986], do not ensure privacy in the sense that nodes end up with more knowledge than their initial local knowledge and their final MIS status. In particular, upon completion of Luby's algorithm, a node learns the MIS status of all of its neighbors and possibly information about the network's (local) topology. In this work, we introduce the notion of Local Privacy for distributed network algorithms, whereby each node learns nothing about its neighbors or the rest of the network, except what is implied by its local initial knowledge and its own output. Our main result is a locally private distributed MIS algorithm, which guarantees that each node learns only its own MIS status and nothing else, except for what is implied by its initial knowledge and its own status, at the expense of a slight running-time slowdown with respect to Luby's. We assume that each node is honest-but-curious (i.e., no actively malicious behavior), is computationally bounded, and does not collude with any other nodes. Our algorithm runs in $O(\polylog(n))$ rounds in the LOCAL model of computation. While we focus on MIS, our privacy-preserving techniques are generic and can be extended to design fast and locally private distributed algorithms for other graph problems.

</details>

### [Big Data Architecture for Large Organizations:Incorporating Generative AI and Agentic AI](https://arxiv.org/abs/2612.05877)
*Fathima Nuzla Ismail, Shanika Amarasoma, Abira Sengupta* · `cs.DC` · arXiv:2612.05877v1 · relevance 0.06

- **In one sentence**: A reference architecture for big data platforms in large organisations that adds an agentic AI layer (multi-agent orchestration, MCP-based tool registries, agent memory, human-in-the-loop controls) and an expanded AI infrastructure tier, with cloud implementations on Google Cloud, AWS, and Azure discussed.
- **In plain words**: This paper proposes a blueprint for how a large company should organise its data systems so that it can store, manage, and analyse very large and varied data. The main change is adding a layer where groups of AI "agents" (programs that can take actions and use tools on their own) work together, with people able to step in and check their work. The authors also describe how this would be built on the major cloud providers.
- **Why it matters**: Companies are actively trying to fit AI agents and large language models into existing data platforms, so a concrete architecture covering governance and audit is relevant to that work. The text is a design proposal; it does not report measured performance, so how well it works in practice is not shown here.
- **Background needed**: - Big data architecture: the layered design of systems that collect, store, process, and analyse large datasets.
- MLOps and LLMOps: practices for deploying and maintaining machine learning models and large language models (LLMs) reliably.
- AI agents: software that uses an AI model to plan and carry out multi-step tasks, often by calling tools.
- Model Context Protocol (MCP): a standard way for AI agents to connect to external tools and data sources.
- Human-in-the-loop (HITL): designs where a person reviews or approves automated decisions.
- Data contracts: formal agreements about the format, quality, and ownership of a dataset shared between teams.
- Vector stores: databases that store data as numerical embeddings so AI systems can search by meaning.
- Data governance and audit trails: rules and logs that record who did what with data, and why. · level: intermediate

<details><summary>Original abstract</summary>

The exponential growth of big data continues to transform how large organisations leverage information to drive innovation, optimise processes, and preserve competitive advantage. Managing and extracting insights from vast, heterogeneous data sources requires a scalable, secure, and well-integrated architecture. This paper presents a state-of-the-art big data framework that corresponds to organisational objectives while ensuring flexibility, scalability, and governance. The architecture introduces two foundational advances over prior work: a dedicated Agentic AI layer supporting multi-agent orchestration, tool registries based on the Model Context Protocol (MCP), agent memory systems, and Human-In-The-Loop (HITL) controls; and an expanded AI infrastructure tier that unifies classical Machine Learning Operations (MLOps) with Large Language Model Operations (LLMOps), vector and knowledge stores, and a multi-provider AI gateway. Additional updates include formal Data Contracts within the Data Ocean layer, a restructured AI Trust, Governance and Security layer with agent audit trails and responsible AI dashboards, and a consolidated Analytics and Business Intelligence tier augmented by agentic analytics capabilities. Cloud-based implementations across Google Cloud, AWS, and Microsoft Azure are analysed.

</details>

## Human-computer interaction

### [Persuading Metrics: How User Evaluation Data Shapes Professional Designers' Willingness to Reject Dark Patterns](https://arxiv.org/abs/2612.04421)
*Hauke Sandhaus, Doris Maria Rhomberg, Helen Nissenbaum* · `cs.HC` · arXiv:2612.04421v1 · relevance 0.06

- **In one sentence**: A randomized three-condition experiment with 141 UX professionals finds that dashboards including persuasion-focused user data, alongside standard UEQ scores, increased designers' rejection of dark-pattern social media interfaces and shifted their written reasoning toward manipulation and ethics.
- **In plain words**: Designers who build apps and websites often rely on software dashboards that summarize how users rate an interface. This study asked 141 professional designers to judge social media screens that use manipulative tricks, with or without a dashboard of ratings from 126 users. Designers who saw dashboards that included questions about persuasion rejected the manipulative screens far more often than those who saw no data.
- **Why it matters**: It suggests that the measurements a team looks at can change whether people notice and object to manipulative design, which matters for how ethics is built into product work. The text does not show whether these changes last beyond the experiment or affect real products, so that link is still open.
- **Background needed**: - Dark patterns: interface designs that nudge or trick users into choices they might not otherwise make.
- UEQ (User Experience Questionnaire): a standard survey measuring how users perceive an interface, such as ease and appeal.
- Randomized experiment: participants are randomly assigned to conditions, so differences can be attributed to the condition.
- Rejection rate: the share of interfaces a designer judged unacceptable (56.2% with persuasion-focused dashboards, 43.9% with UEQ data only, 30.0% with no data).
- Calibration: whether a person's confidence matches how accurate their judgments are; the text says no-data designers were confident but uncalibrated.
- "Indecent persuasion" is the authors' term for influence users experience as pressuring, addictive, covert, or deceptive. · level: intermediate

<details><summary>Original abstract</summary>

In product practice, UX evaluation tools are often treated as neutral measurement instruments, yet the metrics designers see may determine what they can recognize as ethically problematic. In a randomized three-condition experiment, 141 UX professionals evaluated social media interfaces containing dark patterns, with or without dashboards summarizing ratings from 126 users. When dashboards included persuasion-focused items alongside standard User Experience Questionnaire (UEQ) data, designers rejected manipulative interfaces at nearly double the rate of a no-data baseline (56.2% vs. 30.0%); UEQ data alone produced an intermediate shift (43.9%). Confidence stayed high: designers without evaluation data were confidently uncalibrated. Analysis of 1,403 written justifications showed that persuasion-focused data shifted reasoning from business-focused and aesthetic reasoning toward manipulation awareness and ethics-focused reasoning. We introduce indecent persuasion, behavioral influence users experience as pressuring, addictive, covert, or deceptive, as a dimension of user experience standard instruments fail to capture.

</details>

### [Large Language Models for Computational Social Science](https://arxiv.org/abs/2612.05848)
*Fengli Xu, Chenyang Shao, Lin Chen et al.* · `cs.CY` · arXiv:2612.05848v1 · relevance 0.05

- **In one sentence**: A review that sorts recent uses of large language models (LLMs) in computational social science into four roles (simulated subjects, analysis assistants, hypothesis collaborators, and research auditors) and lists open challenges such as causal inference, ethics, and social realism.
- **In plain words**: This is a review paper about how AI language models such as ChatGPT are being used by researchers who study society. The authors group these uses into four roles: stand-ins for people in experiments, helpers that automate analysis, partners that suggest ideas to test, and tools that check research quality. They say the models speed up discovery but also raise problems, including weak causal reasoning, privacy and misinformation concerns, and unproven ability to copy real social complexity.
- **Why it matters**: It maps a fast-moving area in which AI is both a research instrument and something studied as a social actor, which matters for how social science evidence is produced. The text gives no measured results across studies, so its value lies in the framework and the list of open questions rather than in any specific finding.
- **Background needed**: - Large language model (LLM): an AI system trained on huge amounts of text to generate and interpret language.
- Computational social science: studying human society using large datasets, simulations, and computer methods.
- Causal inference: working out whether one thing actually causes another, not just whether they are correlated.
- Simulated subjects: using AI agents in place of human participants in experiments or surveys.
- Replication and bias: AI outputs may reflect the training data's skews, so results need checking against real human data. · level: intermediate

<details><summary>Original abstract</summary>

Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that audit and improve research quality. We analyze recent advances across sociology, political science, psychology, anthropology, economics, and related fields, revealing how LLMs accelerate discovery while creating new methodological paradigms. This transformation arrives as society itself becomes saturated with AI agents--making LLMs both our research tools and authentic research subjects. Yet fundamental challenges persist. LLMs struggle with causal inference, raise urgent ethical concerns about privacy and misinformation, and their ability to reproduce social complexity remains uneven and unproven. We identify critical research directions for harnessing LLMs' potential while addressing their limitations. As AI reshapes human society, understanding this transformation requires the very tools driving it--a recursive challenge that will define the future of social science.

</details>

## Information theory

### [On the Structure and Geometry of the Ingleton Region for Pairs of Random Variables](https://arxiv.org/abs/2612.04559)
*Laszlo Csirmaz, Elod P. Csirmaz* · `cs.IT` · arXiv:2612.04559v1 · relevance 0.08

- **In one sentence**: The paper studies the geometry of the Ingleton region for pairs of random variables, proving convexity of the stabilized region and numerically estimating its boundary for a necklace and a symmetric binary erasure distribution.
- **In plain words**: The paper concerns a long-standing hard question about how four random quantities can be related, measured by information-theory quantities called mutual information. The authors look at the set of achievable triples of these quantities (the "Ingleton region") and prove some general properties of it. They then estimate its boundary numerically for two specific example distributions and state a conjectured exact description for one of them.
- **Why it matters**: The Ingleton expression is a known hard problem in information theory, tied to which information inequalities hold for four variables, so pinning down its region is a meaningful step. The text reports numerical findings (non-convex, non-concave, creased boundaries, large alphabets needed) and conjectures, which are not yet proven; their wider significance is not stated in the text.
- **Background needed**: - Random variables: quantities whose values are uncertain, described by a probability distribution.
- Mutual information: how much knowing one variable reduces uncertainty about another, measured in bits.
- Ingleton expression: a specific combination of mutual informations for four variables; whether it is always nonnegative is a known hard question.
- Auxiliary variables and alphabets: extra variables introduced to help analysis; the alphabet is the set of values they can take.
- Convex set: a region where the straight line between any two points stays inside it.
- Gradient descent: a standard numerical method for finding optimal values by repeatedly stepping downhill.
- Symmetric binary erasure distribution: a simple noisy-channel-style distribution where bits are sometimes replaced by an "erased" symbol. · level: research-level

<details><summary>Original abstract</summary>

Investigating the Ingleton expression for four random variables is a notoriously difficult problem in information theory. When the two primary variables are fixed, the Ingleton value is, up to a constant shift, the sum of two conditional and one unconditional mutual information terms determined by the auxiliary variables. We define the Ingleton region as the closure of the set of triplets formed by these three terms; the stabilized region uses many independent copies of the pair. We prove some general theoretical properties; in particular, the stabilized region is a convex set. We estimate the boundary of the region numerically, first by gradient descent, then by a dedicated optimization method, for the necklace distribution formed by the two endpoints of a uniformly random edge of an eight-cycle graph, and for symmetric binary erasure distribution. The results indicate that the Ingleton region is, in general, neither convex nor concave, that its boundary can have creases, and that arbitrarily large alphabets are necessary for the auxiliary alphabets. For one erasure distribution we conjecture an explicit description of the region, which differs from the stabilized region. Finally, we conjecture the minimal Ingleton value for the eight-bead necklace distribution.

</details>

### [The Worst-Case Redundancy of Streaming Range Asymmetric Numeral Systems](https://arxiv.org/abs/2612.05965)
*Kamila Szewczyk* · `cs.IT` · arXiv:2612.05965v1 · relevance 0.07

- **In one sentence**: The paper derives the exact supremum of the mean redundancy (excess expected code length over source entropy caused by finite precision) of streaming rANS entropy coding, as a function of the ratio K between the window's lower bound and the total symbol frequency.
- **In plain words**: Compression programs turn data into short codes, and computers can only track numbers to a limited precision, which wastes a little space. This paper works out the largest possible amount of that waste for one popular method, streaming range asymmetric numeral systems, which is used in several common compression formats. The result is that the worst-case waste shrinks in proportion to the square of 1/K, where K measures how large the encoder's working window is compared with the symbol frequencies, and it does not depend on the other settings.
- **Why it matters**: It gives a precise, exact bound on a practical loss in a widely used coder, so engineers can choose window sizes with a known worst case. The text does not say how large the effect is in practice or what it connects to beyond this coder family, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Entropy: the theoretical minimum average number of bits per symbol for a source with given probabilities.
- Entropy coder: a method that assigns short codes to likely symbols and long codes to rare ones, approaching entropy.
- Redundancy: the extra average code length above entropy; here it comes only from finite-precision arithmetic.
- Symbol frequencies: integer counts whose ratios define the source probabilities; their sum sets the scale of the coder's integer state.
- Streaming rANS: a coder that keeps one integer state in a bounded window and emits output as the window fills or empties.
- Supremum: the least upper bound; the paper says it is approached but never reached. · level: research-level

<details><summary>Original abstract</summary>

We determine the largest possible redundancy of streaming range asymmetric numeral systems, an entropy coder used in several popular compression formats. Our result concerns the excess of the expected code length over the entropy of a memoryless source stemming from finite precision. The encoder keeps its integer state in a bounded window. We let $K$ denote the ratio of the lower end of this window to the sum of the integer symbol frequencies. For each $K$, we find the exact supremum of the mean redundancy over all alphabets and all sources whose probability distributions are implied by the frequencies. The supremum decreases quadratically in $1/K$, remarkably does not depend on the other parameters of the encoder, and is approached but never attained.

</details>

## High-energy theory and gravity

### [A KSW Bound on Quantum Field Theory in de Sitter](https://arxiv.org/abs/2612.02565)
*Dong-Gang Wang* · `hep-th` · arXiv:2612.02565v1 · relevance 0.20

- **In one sentence**: The paper derives the no-boundary (Hartle-Hawking) instanton for a simple de Sitter quantum field setup and applies the Kontsevich-Segal-Witten criterion to bound the zero-mode size and the length of de Sitter expansion.
- **In plain words**: Physicists model the early universe as a quantum field sitting in a fixed expanding (de Sitter) background, while ignoring gravity's own quantum fluctuations. This paper asks how that simplified description follows from the full gravitational path integral, and checks the assumptions behind the Hartle-Hawking way of preparing the starting state. The authors find that even tiny gravitational corrections, which they say are small but complex-valued, can matter, and that an infinitely long Hartle-Hawking saddle may not be allowed.
- **Why it matters**: The result suggests that gravitational back-reaction may become important earlier than the simplified picture assumes, which bears on how we justify cosmological calculations. The text does not show how far the bound extends beyond the simple case studied, so its wider significance is uncertain.
- **Background needed**: - de Sitter space: a model of a universe with constant positive vacuum energy that expands exponentially, often used for the early universe or inflation.
- Quantum field theory in a fixed background: treating matter fields quantum-mechanically while holding spacetime geometry classical and fixed.
- Path integral: summing over all possible histories to get a quantum amplitude; the gravitational version sums over spacetime geometries.
- No-boundary / Hartle-Hawking prescription: a proposal that the universe's state comes from a smooth Euclidean (imaginary-time) geometry with no sharp starting boundary.
- Instanton / saddle: a dominant geometry in the path integral, here complex-valued in general.
- Zero mode: a special low-energy fluctuation mode whose size affects the result.
- Kontsevich-Segal-Witten (KSW) criterion: a mathematical condition on whether complex geometries are acceptable in the path integral.
- Spectator limit: the case where the vacuum energy dominates and the matter fields contribute little to the geometry. · level: research-level

<details><summary>Original abstract</summary>

Quantum field theory in de Sitter spacetime plays a central role in modern studies of theoretical cosmology. It is normally formulated in terms of a field-theoretic wavefunctional in the fixed background, with dynamical gravity turned off. In this paper, we will investigate how this QFT wavefunction is deduced from the gravitational path integral, and reexamine the assumptions underlying the Hartle-Hawking prescription for Euclidean state preparation. Focusing on a simple case study, we will derive an analytic description of the corresponding no-boundary instanton. Counterintuitively, even in the spectator limit where the vacuum energy is much more dominant than the energy of quantum fields, the small but complex corrections to the de Sitter metric can lead to non-negligible consequences. Applying the Kontsevich-Segal-Witten (KSW) criterion, we find a new bound on the size of the zero-mode and the duration of de Sitter expansion. Our result shows that gravitational backreactions kick in much earlier than expected and an infinitely long Hartle-Hawking saddle may not be allowed.

</details>

### [From Scattering Amplitudes to Geometry: Periods and Feynman Integrals in Classical Gravity](https://arxiv.org/abs/2612.06116)
*Pierre Vanhove* · `hep-th` · arXiv:2612.06116v1 · relevance 0.19

- **In one sentence**: A review-style paper that reviews how classical gravity observables are extracted from scattering amplitudes and proposes a geometric (periods, K3 and Calabi-Yau structures, twisted cohomology) view of the Feynman integrals behind post-Minkowskian expansions through fifth order.
- **In plain words**: The paper looks at how to predict how two massive objects, such as black holes, deflect each other when they pass close by, using approximations in powers of their gravitational interaction. The calculations involve many mathematical integrals, and the authors argue that these integrals fall into a small number of families with known shapes from algebraic geometry. The text only sketches this, so it does not give new numerical results beyond what it describes.
- **Why it matters**: Gravitational-wave modelling needs these high-order predictions, so a clearer mathematical structure could help make such calculations more systematic. Whether the geometric viewpoint will lead to practical gains is not shown in the text, so that remains an open question.
- **Background needed**: - Post-Minkowskian expansion: approximating gravity as a series in how strong the gravitational field is, with each order adding a correction.
- Scattering amplitudes: a method from particle physics that encodes how particles interact, here reused for classical gravity.
- Feynman integrals: mathematical integrals attached to diagrams of particle interactions; they are the hard part of the calculation.
- Impulse: the change in momentum of a body during a close pass, a measurable observable.
- Periods and polylogarithms: families of special numbers and functions that appear in these integrals; polylogarithms are the simpler, well-understood class.
- K3 surfaces and Calabi-Yau threefolds: shapes studied in algebraic geometry, more complex than the simpler functions usually seen in these calculations.
- Motivic periods and twisted cohomology: algebraic tools for classifying and reducing such integrals. · level: research-level

<details><summary>Original abstract</summary>

The post-Minkowskian expansion of classical gravity observables has become a natural meeting point for scattering amplitudes, effective field theory and gravitational-wave physics. After reviewing how classical observables are extracted from amplitudes in Einstein gravity, we develop a geometric perspective on the Feynman integrals underlying post-Minkowskian observables. The impulse through fifth post-Minkowskian order provides the central example: although many graph topologies contribute, their integral sectors are governed by only a handful of inequivalent period geometries, among them K3 surfaces and Calabi--Yau threefolds beyond the polylogarithmic sectors. We review these structures and discuss how motivic periods, twisted cohomology and geometry-adapted master-integral bases can make algebraic geometry predictive in high-order classical gravity.

</details>

## Statistical physics

### [Field-theoretic Description of Emergent Criticality around Quantum Spinodal Points](https://arxiv.org/abs/2612.05849)
*Chiao Wang, Fan Zhang, H. T. Quan* · `cond-mat.stat-mech` · arXiv:2612.05849v1 · relevance 0.12

- **In one sentence**: The paper builds a field-theory description (two coupled order parameters in a Ginzburg-Landau functional) for critical behavior near quantum spinodal points, the edges of metastability in first-order quantum phase transitions, and tests it on three spin models using finite-size and finite-time scaling.
- **In plain words**: The paper studies quantum systems of many interacting spins that can get stuck in a metastable state before switching abruptly to a different phase, a process called a first-order transition. The authors describe the behavior near the edge of that stuck region with a simplified mathematical model that tracks two quantities, one fast and one slow. They say they checked their predictions numerically on three example spin models.
- **Why it matters**: Critical behavior near the limit of metastability in quantum systems is a hard problem, and a general framework that links microscopic lattice rules to universal scaling could be useful for understanding how such systems switch phases. The text does not show how far the approach extends beyond the three models tested, so its wider reach is unclear.
- **Background needed**: - Phase transition: a sudden change in a material's state, such as water freezing.
- First-order transition: an abrupt switch, with a jump in the system's properties, that can be delayed by metastability.
- Spinodal point: the limit where a metastable state stops being stable and collapses.
- Quantum phase transition: a change of state driven by quantum fluctuations at very low temperature rather than by heat.
- Order parameter: a number that measures how ordered a system is.
- Ginzburg-Landau functional: a standard energy-like function used to describe phase transitions with an order parameter.
- Finite-size and finite-time scaling: ways of checking theory against simulations of finite systems or finite-duration sweeps.
- Ising model: a simple lattice model of spins pointing up or down. · level: research-level

<details><summary>Original abstract</summary>

While recent theoretical advancements have shed light on the dynamics of first-order quantum phase transitions, linking microscopic lattice constraints to universal scaling behaviors remains a significant challenge. In this paper, we present a generalized field-theoretic approach to analyze emergent criticality near quantum spinodal points. By applying a continuum limit to microscopic models and dynamical constraints, we systematically construct effective two-order parameter Ginzburg-Landau density functionals. Our formalism relates dynamically restricted Hilbert subspaces to the static free-energy landscape. Near the spinodal point, adiabatic elimination of the fast primary order parameter exposes the critical behavior of the secondary order parameter. Multiple models are studied, including the one-dimensional tilted Ising model, the next-nearest-neighbor Ising model, and the Blume-Capel model. We use a combination of static (finite-size scaling) and dynamical (finite-time scaling) methods to test our predictions numerically. Our theory provides a powerful, dimension-independent toolkit for investigating metastability and critical phenomena in first-order quantum phase transitions.

</details>

### [Reorganization of the Subleading Spectrum of Collective Fluctuations across Thermal Phase Transitions](https://arxiv.org/abs/2612.05072)
*Wei Liu, Fangfang Wang, Jiashun Ji et al.* · `cond-mat.stat-mech` · arXiv:2612.05072v1 · relevance 0.12

- **In one sentence**: Using site-resolved Fisher information matrices, the paper reports a band-like structure in the subleading spectrum of the 2D Ising model that opens below and closes above the critical temperature, with comparisons across Potts models and the 3D Ising model.
- **In plain words**: The paper studies how the collective fluctuations of a magnetic-style lattice model rearrange as it passes through a phase transition, such as a material losing or gaining magnetism. The authors use a statistical measure called the Fisher information matrix to track how weight is spread across fluctuation modes. They report that a band-like pattern in the secondary modes appears below the critical temperature and fades well above it, and that the spread is narrower and more abrupt in a first-order eight-state Potts model.
- **Why it matters**: It offers a new way to look at critical behavior beyond the single dominant mode and the correlation length, which may matter for understanding phase transitions generally. The text does not show how this connects to experiments or other systems, so its wider significance is uncertain.
- **Background needed**: - Phase transition: a sudden change in a system's collective state, such as magnetization, at a critical temperature.
- Correlation length: how far apart in a lattice two parts still influence each other; it diverges near a continuous transition.
- Ising model: a simple lattice model of spins that each point up or down; Potts models generalize this to more states per site.
- Fisher information matrix: a statistical tool measuring how sensitive a model's probabilities are to its parameters; its eigenvalues (spectrum) show which collective directions carry the most information.
- Subleading spectrum: the eigenvalues after the largest one, describing secondary fluctuation modes.
- First-order vs. continuous transition: first-order transitions have a jump; continuous ones change smoothly.
- Finite-size extrapolation: estimating infinite-system behavior from simulations of several lattice sizes. · level: research-level

<details><summary>Original abstract</summary>

The divergence of the correlation length and the associated critical scaling near continuous phase transitions are well established; however, how collective fluctuations reorganize across the critical region remains less understood. Using the site resolved Fisher information matrix, we show that the subleading spectrum of the two dimensional Ising model develops a band like structure that opens below and closes well above the critical temperature. Baseline referenced spectral gaps and finite size extrapolations locate its boundaries, while two extrema in the gap entropy derivative reveal successive stages of internal redistribution that remain separated in the thermodynamic limit. Two point correlations and lattice symmetry explain key features of the spectral banding, while finite sample effects affect its visibility. Applying the same scale dependent reconstruction measure, we find that reconstruction extends over a broad temperature range in the Ising and four state Potts models, but is compressed and nearly synchronized in the first order eight state Potts model. The 3D Ising model exhibits analogous opening closure reorganization. These findings reveal how collective statistical weight reorganizes beyond principal mode condensation.

</details>

## Condensed matter

### [Neural Quantum States for Strongly Correlated Systems](https://arxiv.org/abs/2612.05679)
*Annabelle Bohrdt* · `cond-mat.str-el` · arXiv:2612.05679v1 · relevance 0.14

- **In one sentence**: Lecture notes introducing neural quantum states as variational representations of strongly correlated many-body quantum systems, covering architectures, training, optimization, and fermionic (determinant and pairing) constructions.
- **In plain words**: These are teaching notes for newcomers to a method that uses neural networks to describe the complicated behavior of many interacting quantum particles, such as electrons in a solid. The notes explain why such networks can capture these states, how they are common designed, and how they are trained. They are meant as an introduction rather than a survey of results.
- **Why it matters**: Describing many strongly interacting quantum particles is a central difficulty in condensed matter physics, and the notes offer an accessible entry point to a growing approach. The text itself does not report new results or quantify how well the method performs, so its value is mainly educational.
- **Background needed**: - Quantum many-body state: the full description of many particles together, whose size grows very quickly with the number of particles.
- Strongly correlated system: particles whose behavior cannot be treated independently, so simple approximations fail.
- Variational method: approximating a state with a flexible family of functions and tuning its parameters to lower the energy.
- Neural network: a flexible function with adjustable weights, here used to assign a number to each possible configuration of particles.
- Sampling and optimization: estimating quantities by random sampling of configurations and adjusting weights with gradient-based methods.
- Fermions and determinants: particles obeying the Pauli exclusion principle, whose wavefunctions are often built from determinants. · level: intermediate

<details><summary>Original abstract</summary>

These lecture notes provide an introduction to neural quantum states, in particular as variational representations of strongly correlated quantum systems. We develop intuition for their ability to represent quantum many-body states and discuss common neural-network architectures. We explain the basic principles of training neural quantum states and provide a brief overview of optimization methods. We also motivate fermionic constructions based on determinants and pairing wavefunctions. The emphasis is on physical intuition, illustrative examples, and the interplay between expressivity, sampling, and optimization. These notes are intended as an introduction for newcomers to the field rather than an exhaustive review of the literature.

</details>

### [A digital twin of non-equilibrium flow in a strongly interacting Fermi gas](https://arxiv.org/abs/2612.04514)
*Andrew Jreissaty, Tommaso Bonaccorsi, Jannes Nys et al.* · `quant-ph` · arXiv:2612.04514v1 · relevance 0.13

- **In one sentence**: The paper trains a machine-learning "digital twin" on experimental data from a strongly interacting unitary Fermi gas flowing through a channel between two reservoirs, and uses it to reproduce and predict non-equilibrium transport.
- **In plain words**: The authors study how a cloud of ultracold atoms flows between two connected reservoirs when the atoms interact very strongly, a regime where standard theory struggles. They built a data-driven model, a "digital twin," trained on measurements from a quantum simulator, and it reproduced the observed flow, including unusually fast entropy transport and unusual steady states. It also made accurate predictions for experiments it had not been trained on.
- **Why it matters**: Strongly interacting quantum matter is hard to predict with existing numerical tools, so a model that learns from experiment and generalizes to new settings could be a useful route forward. The text itself does not establish how far the approach extends beyond this specific setup; the authors only suggest it could be extended to other channel shapes, disordered potentials and experiments.
- **Background needed**: - Ultracold atoms: atoms cooled to near absolute zero and held by lasers or magnetic fields, used as controllable "quantum simulators."
- Fermi gas: a gas of fermions (particles such as electrons or certain atoms that obey the Pauli exclusion principle).
- Unitary Fermi gas: a Fermi gas tuned so that its interactions are as strong as quantum mechanics allows, yet its equilibrium properties are well understood.
- Two-terminal transport: a setup where particles flow from one reservoir to another through a narrow channel, similar to electrical conduction in a wire.
- Non-equilibrium dynamics: how a system evolves while it is not in a settled, balanced state.
- Entropy flow: the transport of disorder or "heat-like" information through the system.
- Digital twin: a model that is calibrated against a real physical system so it can mimic and forecast its behavior. · level: research-level

<details><summary>Original abstract</summary>

Describing the non-equilibrium dynamics of strongly interacting quantum matter is a fundamental challenge across many areas of modern physics. The breakdown of the conventional quasiparticle picture makes it prohibitively complex to predict the dynamics of strongly correlated systems, even with state-of-the-art numerical tools. A powerful alternative comes in the form of ultracold atomic quantum simulators, which provide a highly controlled environment for investigating quantum many-body systems and generating data at the boundaries of our current theoretical understanding. In this context, the unitary Fermi gas stands out as an intrinsically strongly correlated system with well-understood equilibrium properties, opening the door to capturing its non-equilibrium dynamics through a data-driven predictive approach that learns directly from experiment. Here, we train a digital twin on quantum simulation data of the transport dynamics of a strongly correlated unitary Fermi gas in a two-terminal setup, where two reservoirs are connected by a channel of tunable width. Our model reliably reproduces the observed dynamics including unusually fast entropy flow and exotic non-equilibrium steady states, while accurately predicting the behavior of previously unseen experiments. With the potential to extend to broader classes of channel geometries, disordered potentials, and experimental setups, this framework bridges analog quantum simulation and deep learning for the study and autonomous exploration of strongly correlated quantum matter.

</details>

## Particle physics

### [Slow modulation of pulsar timing signals from interacting ultralight dark matter fields](https://arxiv.org/abs/2612.05035)
*Doyoung Kim, Yechan Kim, Hye-Sung Lee* · `hep-ph` · arXiv:2612.05035v1 · relevance 0.14

- **In one sentence**: A theoretical study of two ultralight scalar dark matter fields coupled by a quartic mixing interaction, showing that the exchange of amplitude between them produces a slow envelope that could imprint itself on pulsar timing residuals.
- **In plain words**: The paper asks whether dark matter made of extremely light wave-like fields could leave a visible signature in the timing of pulsars, which are rapidly spinning dead stars that tick very regularly. The authors model two such fields that interact with each other, so energy slowly passes back and forth between them. They find this produces a slow rise and fall in the signal that is not just a simple beat between two independent waves, and that it could show up over years to decades, comparable to how long pulsar timing data have been collected.
- **Why it matters**: If real, a slow, interaction-driven modulation in pulsar timing would be a way to test the internal structure of ultralight dark matter rather than only its existence. The text is limited to the theoretical model and its implications; it does not show an observed signal, so the practical detectability is unsettled.
- **Background needed**: - Dark matter: unseen matter that makes up most of the matter in the universe, inferred from gravity.
- Ultralight scalar field: a hypothetical very light particle-like field that behaves as a wave, oscillating over time, rather than as hard particles.
- Mixing interaction: a coupling that lets two fields exchange energy or amplitude, so each one's strength rises and falls over time.
- Envelope and beating: a slow overall rise and fall riding on a fast oscillation, like the wobble heard when two close musical notes are played together.
- Pulsar timing: measuring the arrival times of radio pulses from spinning neutron stars; tiny deviations (timing residuals) can reveal gravitational effects, including from dark matter.
- Degenerate masses: the two fields have the same mass, a case where simple beating would normally vanish. · level: research-level

<details><summary>Original abstract</summary>

Interactions among multiple ultralight wave dark matter fields can leave distinctive imprints on their gravitational signals. We investigate a system of two ultralight scalar fields coupled through a quartic mixing interaction and its implications for pulsar timing signals, based on their local dynamics at the present epoch. The mixing induces a slow exchange of amplitudes between the fields, generating a wave envelope with a slow timescale well separated from the field oscillation period. Unlike beating between independent oscillations, this envelope arises from the interaction itself and persists even for degenerate masses when the initial amplitudes differ, with a period set by the mixing strength. The resulting oscillating gravitational potential imprints the envelope on pulsar timing residuals, together with a slowly varying center of the oscillations that is enhanced as the timing residual accumulates the frequency shift. This slow modulation can lie on year-to-decade timescales comparable to pulsar timing observation spans.

</details>

### [Generic Constraints on Post-Inflationary Varying-Mass Solutions to Axion Isocurvature](https://arxiv.org/abs/2612.04501)
*Junyi Cheng, Huangyu Xiao* · `hep-ph` · arXiv:2612.04501v1 · relevance 0.14

- **In one sentence**: Re-examines whether a mass for the axion that switches on and then off after inflation can suppress isocurvature perturbations in pre-inflationary axion dark matter, finding that residual field velocity limits how much suppression is possible.
- **In plain words**: The paper looks at a hypothetical light particle called the axion, which could make up dark matter. One known difficulty is that if the axion existed during the early rapid expansion of the universe, it would leave uneven patches that current observations appear to rule out. A proposed fix is to give the axion a temporary mass after that expansion, which can reduce these patches. The authors find that the axion keeps moving after the mass disappears, which can shift its value substantially and so limits how much the fix can actually help.
- **Why it matters**: It tests a specific class of proposed escape routes from a tension between axion dark matter and early-universe observations, and suggests these routes are more tightly constrained than they might appear. The text does not indicate how the conclusions bear on particular experiments or models beyond this framework.
- **Background needed**: - Axion: a hypothetical very light particle proposed to solve a problem in particle physics and a candidate for dark matter.
- Inflation: a brief, extremely rapid expansion of the early universe.
- Isocurvature: fluctuations in the ratio between particle types (here, axion density) rather than in total density; observations limit their size.
- Field displacement: how far the axion's value moves from its starting point.
- Varying mass: the axion's mass changes over time, so the field's potential energy changes shape; the paper considers a mass that appears and then vanishes.
- Residual velocity: the axion keeps moving after the restoring force is removed, so it can travel further than expected. · level: research-level

<details><summary>Original abstract</summary>

Axion dark matter in pre-inflationary scenarios generally suffers from the so-called isocurvature problem: the axion is light during inflation and acquires an uncorrelated, nearly scale-invariant perturbation. Therefore, in the minimal setup, pre-inflationary axion dark matter, high-scale inflation and the observational bound on large-scale isocurvature cannot all hold at once. A varying axion mass generated after inflation can relax isocurvature constraints by damping the axion field displacement. We revisit this generic class of mechanisms by following the axion evolution with the varying potential. We find that the residual axion velocity can produce a substantial field displacement after the potential vanishes. This severely constrains the amount of suppression one can obtain in these models. We discuss the dependence on the mass-removal history and the additional constraints associated with the energy density of the sector generating the temporary potential. These effects can substantially restrict post-inflationary varying mass solutions to axion isocurvature and require a consistent treatment of the axion field, its velocity, and the cosmological background throughout the transition.

</details>

## Nuclear physics

### [Energy-energy correlator as a probe of the vacuum-to-medium transition and parton mass scales in jet quenching](https://arxiv.org/abs/2612.05846)
*Wen-Jing Xing, Shanshan Cao, Guang-You Qin* · `hep-ph` · arXiv:2612.05846v1 · relevance 0.15

- **In one sentence**: The paper refines the linear Boltzmann transport (LBT) jet-quenching model by matching vacuum parton showers to in-medium transport at a medium scale of 2 GeV, and uses it to describe the measured nuclear modification of jet energy-energy correlators (EECs) in heavy-ion collisions and to predict D- and B-tagged jet EECs.
- **In plain words**: When heavy nuclei collide at the LHC, they briefly form a hot soup of quarks and gluons, and the sprays of particles called jets passing through it change shape. This paper uses a computer model of how jets lose energy and interact with that soup, and checks how the spread of energy inside jets (the energy-energy correlator) compares with data from the CMS and ALICE experiments. The authors report that their refined model gives a good match to those measurements.
- **Why it matters**: Jet energy-energy correlators are a way to see how the quark-gluon plasma affects jets at different angular scales, so a model that matches the data at several cone sizes and momentum ranges is a useful check on our understanding of that medium. The predictions for heavy-flavor (charm and bottom) tagged jets, which the authors say should be modified less because of quark mass effects, could be tested by future measurements; the text does not say how these predictions compare with any data.
- **Background needed**: - Quark-gluon plasma (QGP): an extremely hot, dense state of matter made of unbound quarks and gluons, briefly produced in heavy-ion collisions.
- Jet: a narrow spray of particles produced when a high-energy quark or gluon is knocked out and fragments.
- Energy-energy correlator (EEC): a histogram of how much energy-weighted pair separation occurs inside a jet; it shows how energy is distributed across angles.
- Nuclear modification: the ratio of a quantity measured in heavy-ion collisions to the same quantity in proton-proton collisions; values away from one indicate medium effects.
- Linear Boltzmann transport (LBT): a model that treats energetic partons as particles scattering and radiating inside the medium, like balls bouncing through a crowd.
- Parton shower and medium scale: the cascade of splittings a parton undergoes in vacuum, and a chosen energy scale where the vacuum description is joined to the in-medium one.
- Heavy-flavor (D and B) tagged jets: jets identified as originating from charm or bottom quarks, whose larger mass changes how they lose energy. · level: research-level

<details><summary>Original abstract</summary>

Significant nuclear modification of jet energy-energy correlator (EEC) has been observed in heavy-ion collisions relative to proton-proton collisions at the LHC, offering great potential to unveil interactions between jets and quark-gluon plasma (QGP) across different scales. However, challenges remain in a quantitative description of the jet EEC data in heavy-ion collisions. We refine the linear Boltzmann transport (LBT) model for jet-QGP interactions by matching vacuum parton shower to in-medium parton transport at a medium scale of $Q_{\mathrm{M}} = 2$~GeV. Within this framework, we present numerical results for the nuclear modification of the jet EEC for various jet cone sizes and transverse momentum intervals, which provide a good description of the experimental data from both the CMS and ALICE collaborations. Our study indicates that the small-angle enhancement is mainly driven by the jet selection bias, the intermediate-angle suppression by parton energy loss, and the large-angle enhancement by medium-induced radiation and medium response. We further predict the nuclear modification of the $D$-tagged and $B$-tagged jet EECs, finding that both their intermediate-angle suppression and large-angle enhancement are weaker than those of light-flavor jets, owing to mass effects in jet-QGP interactions. These results confirm the jet EEC as a differential probe of jet modification in the QGP.

</details>

### [Elastic energy and torsional oscillations in strongly magnetized neutron star crusts with superheavy nuclei](https://arxiv.org/abs/2612.05690)
*Bin Hong, ZhongZhou Ren* · `nucl-th` · arXiv:2612.05690v1 · relevance 0.08

- **In one sentence**: Using liquid-drop nuclear masses and Landau-quantized electron states, this paper compares outer-crust equilibrium sequences of a strongly magnetized neutron star with and without a superheavy-nucleus layer, and computes purely elastic torsional modes under a shared Coulomb-crystal elastic law.
- **In plain words**: A neutron star is an extremely dense stellar remnant, and its outer crust is a solid lattice of atomic nuclei. This paper asks whether a layer of very heavy, "superheavy" nuclei that may form in a strong magnetic field stores a meaningful share of the crust's elastic (spring-like) energy and changes how the crust vibrates. The authors compare models with and without that layer and report that the layer holds about 67% of the crust's elastic energy while occupying about 30% of its thickness.
- **Why it matters**: Crustal vibrations of neutron stars can in principle be linked to observed oscillations in magnetar flares, so a shift in the vibration frequencies of about 54% would matter if it holds. The text is a calculation-based study without observational comparison, so how far these results connect to real observations remains unclear.
- **Background needed**: - Neutron star: a collapsed star roughly 1.4 times the Sun's mass packed into about 12 km of radius.
- Outer crust: the solid, outermost layer, made of atomic nuclei in a lattice, with electrons flowing through it.
- Neutron drip: the density at which free neutrons start leaking out of nuclei; the superheavy layer is said to sit near here.
- Superheavy nuclei: nuclei with very large numbers of protons, which the model predicts can form under strong magnetism.
- Landau quantization: in a strong magnetic field, electron energy levels bunch into discrete rings, changing the equilibrium composition.
- Liquid drop model: a simple model treating a nucleus like a charged droplet to estimate its mass.
- Torsional oscillations: twisting vibrations of the crust, like a solid shell wobbling in place; the fundamental frequency is the lowest such mode.
- Elastic energy: energy stored when the crust is strained, like a compressed spring. · level: research-level

<details><summary>Original abstract</summary>

Superheavy nuclei (SHN) may form a layer near neutron drip in a strongly magnetized neutron star. How much of the outer crust elastic energy capacity resides in this layer, and how does the resulting rigidity profile affect torsional oscillations? Using liquid drop nuclear masses and Landau quantized electron states, we calculate equilibrium sequences with SHN composition (SHN-full) and without it (No-SHN). We apply the same Coulomb crystal elastic law to both sequences and solve for purely elastic torsional modes confined to the outer crust. We find that an SHN layer leads to a substantial elastic energy storage and torsional frequency enhancement. For a 1.4M neutron star of radius 12km at 4.4x10^18G, the SHN layer occupies 29.5% of the outer crust thickness but accounts for 66.9% of its elastic energy capacity. The torsional fundamental frequency increases from f_20=81.13Hz and f_30=128.28Hz to 125.10Hz and 197.82Hz, both with about 54.2% relative enhancement. These results suggest that magnetically induced SHN layers are not merely compositional features, but may affect elastic energy storage and torsional oscillation spectrum.

</details>

## Quantum information and computing

### [Quantum displacement sensing with a superconducting microwave cavity containing more than 1000 thermal photons](https://arxiv.org/abs/2612.06205)
*Sridhar Prabhu, Saeed A. Khan, Mandar M. Sohoni et al.* · `quant-ph` · arXiv:2612.06205v1 · relevance 0.14

- **In one sentence**: Experimental demonstration that a transmon ancilla qubit, initialized in its ground state, can perform quantum-enhanced displacement sensing of a thermally populated superconducting microwave cavity mode (mean thermal photon number up to about 1400) while the mode stays coupled to a bath.
- **In plain words**: Sensors built from quantum circuits usually need their signal mode to be nearly empty and isolated from heat, but at low frequencies that mode is often full of thermal noise. This paper shows that a single helper qubit, kept in its ground state, can still detect small shifts in a noisy microwave cavity even when it holds about 1400 thermal photons and is connected to its surroundings. The authors report three sensing tasks, each beating a standard baseline protocol by the amounts stated in the text.
- **Why it matters**: Most quantum sensing proposals assume a clean, cold starting state, which is hard to achieve for some low-frequency systems. The text suggests the approach could make quantum displacement sensing practical where isolating the sensor from heat is impractical, but the stated gains are relative to chosen baselines in a specific setup, so their wider significance is not established from this text alone.
- **Background needed**: - Thermal photons: at a given temperature, a microwave mode holds on average a certain number of photons; low-frequency modes hold many even when cold.
- Bosonic mode: a resonator (here a superconducting microwave cavity) whose excitations are photons.
- Displacement: a shift of the mode's state in phase space, roughly a small coherent signal added to the mode.
- Transmon: a superconducting qubit used as the helper (ancilla) that interacts with the cavity and is read out.
- Homodyne and heterodyne measurements: standard ways of reading out one or both components of a microwave signal; the paper compares against ideal versions of these.
- Sensing rounds: repeated measurement attempts; "130 times more rounds" is an equivalence statement about sensitivity. · level: research-level

<details><summary>Original abstract</summary>

At thermal equilibrium, a bosonic mode coupled to a bath is in a mixed thermal state whose average photon number $n_{\rm th}$ is determined by the bath temperature. Even at cryogenic temperatures, $n_{\rm th}$ can be large for low-frequency modes, posing a fundamental challenge for many quantum sensing protocols that assume the sensor is initialized in a pure state and is not coupled to a thermal bath during sensing. In this work, we consider a family of quantum sensing protocols that address this challenge by using a single ancilla qubit initialized in its ground state. We report experimental demonstrations of these protocols, in which we sensed coherent displacements of a thermal bosonic mode in a superconducting microwave cavity coupled to a bath, with a transmon serving as the ancilla qubit. Our protocols are robust to the initial thermal state of the bosonic sensing mode and remained effective in experiment for $n_{\rm th}$ up to approximately $1400$, corresponding to a noise temperature larger than $300$ K, while the bosonic mode was continuously coupled to a bath. We demonstrated three distinct displacement-sensing tasks; for each, our protocol achieves a substantial advantage over a conventional baseline protocol. First, for single-quadrature estimation, we achieved a sensitivity equivalent to that of ideal homodyne measurement that has access to $130$ times more sensing rounds. Second, for intensity estimation, we achieved a sensitivity equivalent to that of ideal heterodyne measurement that has access to $200$ times more sensing rounds. Finally, for single-shot intensity threshold detection, we achieved an accuracy equivalent to that of ideal heterodyne measurement but at a signal strength $5$ times weaker. Our work provides a path for quantum displacement sensing to be performed in settings where isolating the sensor from thermal baths is impractical or even infeasible.

</details>

### [Quantum metrology with states adaptively driven out of equilibrium](https://arxiv.org/abs/2612.04505)
*Takanao Ishii, Hari Kumar Yadalam, Mark T. Mitchison et al.* · `quant-ph` · arXiv:2612.04505v1 · relevance 0.14

- **In one sentence**: The paper derives the supremum of quantum Fisher information for Hamiltonian parameter estimation with states driven out of equilibrium by optimised unitary control, shows an instantaneous kick followed by a quench to the thermal state is optimal, and proposes an adaptive Bayesian protocol that numerically reaches Heisenberg scaling in total driving time.
- **In plain words**: The paper asks whether a sensor can measure an unknown physical parameter more precisely than it could if it were simply left to settle at a fixed temperature. The authors show that briefly "kicking" the system out of equilibrium and then letting it relax back to its starting thermal state can beat that limit, and they describe an adaptive method that updates its guesses as it goes. Their simulations suggest this adaptive method reaches the best scaling with total measurement time, though the text is a theoretical study and does not report experimental tests.
- **Why it matters**: It challenges the common assumption that thermal equilibrium sets the ultimate precision for quantum sensing, and it offers a simple control recipe that could be easier to implement than complex time-varying control. Its practical impact depends on whether the kick-and-quench scheme can be realised in real devices, which the text does not establish.
- **Background needed**: - Quantum metrology: using quantum systems to measure a physical parameter as precisely as possible.
- Quantum Fisher information: a standard measure of how much information a quantum state carries about a parameter; a higher value allows better precision.
- Thermal equilibrium: the stable state a system settles into at a given temperature, which is the usual starting point for sensing.
- Unitary control: reversible manipulation of a quantum system by external fields, with no loss of information.
- Heisenberg scaling: precision improving in proportion to the total evolution time, faster than the standard limit that scales with the square root of the number of measurements.
- Bayesian estimation: updating a probability distribution over possible parameter values as measurement data arrive.
- Quench: a sudden change in the system's Hamiltonian; a "kick" is a brief strong pulse. · level: research-level

<details><summary>Original abstract</summary>

Thermal equilibrium metrology offers a robust quantum sensing strategy, yet its precision is fundamentally constrained by the equilibrium state at a given temperature. Here, we show that this limit can be substantially surpassed by adaptively driving the system out of equilibrium. While such enhancements have been demonstrated in thermometry and other specific models, we establish a general result for Hamiltonian parameter estimation, namely the supremum of the quantum Fisher information for states driven out of equilibrium by unitary control, optimised over time-dependent control Hamiltonians. The optimal control protocol is an instantaneous kick followed by a quench to the initial thermal equilibrium state, obviating the need for complex time-dependent control. To extend this advantage to broad prior distributions, we further develop an adaptive Bayesian protocol that integrates iterative prior updates with the kick-and-quench scheme. Numerical simulations indicate that this adaptive protocol achieves Heisenberg scaling with respect to the total driving time. These results pave the way for the experimental realisation of out-of-equilibrium quantum sensing with dramatically enhanced precision.

</details>

## Optics and atomic physics

### [Single-mode vacuum squeezing with an integrated photonic Fabry-Perot Bragg-grating microresonator](https://arxiv.org/abs/2612.04771)
*Ruijian Wang, Yang Zhang, Chengdao Yu et al.* · `physics.optics` · arXiv:2612.04771v1 · relevance 0.10

- **In one sentence**: The paper reports single-mode vacuum squeezing (0.61 ± 0.10 dB, with 19 dB of anti-squeezed variance) from a linear Fabry-Perot microcavity built from waveguide Bragg-grating mirrors in low-loss silicon nitride, rather than the traveling-wave microring designs used in prior work.
- **In plain words**: Researchers built a tiny on-chip light resonator out of silicon nitride, with mirrors made from patterned waveguide gratings, and used the Kerr effect (a light-intensity-dependent change in material refractive index) to make light whose noise is reduced in one direction. The reported squeezing is modest, about 0.61 dB, and the paper says the design is flexible enough to reduce unwanted losses and tune how light leaks out of the cavity.
- **Why it matters**: Squeezed light is a useful resource for quantum sensing and quantum information, and generating it on a chip could make such devices more compact. The text presents the Fabry-Perot Bragg-grating design as a new architecture with tunable features, but it does not show that it outperforms existing approaches, so its broader impact remains to be tested.
- **Background needed**: - Squeezed light: light whose quantum noise is reduced in one measured property (one "quadrature") at the cost of increased noise in the other.
- Vacuum squeezing: squeezing of the quantum fluctuations present even with no light input.
- Anti-squeezed quadrature: the direction in which the noise is increased.
- Decibel (dB): a logarithmic scale for ratios; 0.61 dB is a small noise reduction.
- Kerr nonlinearity: a material response where refractive index changes with light intensity, used here to create squeezing.
- Microring vs. Fabry-Perot cavity: a microring lets light circulate in a loop, while a Fabry-Perot cavity bounces light between two mirrors.
- Bragg grating: a periodic pattern in a waveguide that reflects light at chosen wavelengths, acting as a mirror.
- Silicon nitride: a low-loss material used to make photonic chips. · level: research-level

<details><summary>Original abstract</summary>

Photonic integrated circuits open new opportunities to use the Kerr nonlinearity for generating non-classical states of light in nanophotonic waveguides, addressing impactful applications in quantum computing and metrology. Previous work has exclusively used traveling-wave microring designs to generate and study vacuum and bright quadrature squeezing. Instead, we introduce an integrated linear Fabry-Perot microcavity architecture in 300 nm low-loss silicon nitride that has the benefits of bandgap and dispersion engineering with waveguide Bragg-grating mirrors. With such Fabry-Perot Bragg grating (FPBG) cavities we demonstrate single-mode quadrature squeezing of 0.61 $\pm$ 0.10 dB, and further show 19 dB of variance in the anti-squeezed quadrature. The design flexibility of the FPBG offers new approaches to minimize nonlinear parasitic loss channels and engineer the cavity escape efficiency, thereby broadening the range of nonlinear integrated circuits for quantum photonic applications.

</details>

### [3D Printing of Crystalline Silicon Nanostructures](https://arxiv.org/abs/2612.05706)
*M. G. Mikulicz, E. Semenova* · `physics.optics` · arXiv:2612.05706v1 · relevance 0.09

- **In one sentence**: The paper presents a method that builds 3D crystalline silicon nanostructures from patterned 2D layers transferred and stacked, with features down to 20 nm, and demonstrates a 3D photonic crystal, a metalens and calibration structures.
- **In plain words**: Engineers who want to control light in three dimensions need tiny structures made from a material that bends light strongly, and building them in 3D is hard. This paper describes a way to make such structures from silicon by cutting thin slices of it with an electron beam, then stacking those slices like a printed object. The authors report a six-layer example that turns up to nearly half of transmitted light into the perpendicular polarization, about seven times more than a single layer.
- **Why it matters**: The method offers a general platform for 3D nanophotonic devices, which the text presents as versatile rather than as a finished application. Its relevance to practical devices such as optical chips or flat lenses is suggested by the demonstrations, but the text does not establish that.
- **Background needed**: - Photonic crystal: a structure with a repeating pattern that controls how light travels through it.
- Refractive-index contrast: how strongly a material bends light compared with its surroundings; higher contrast gives more control.
- Crystalline silicon (c-Si): ordered silicon, the same basic material used in computer chips.
- Silicon-on-insulator (SOI): a thin silicon layer on an insulating base, common in chip manufacturing.
- Electron-beam lithography: writing patterns with a focused electron beam at very fine scale.
- Transfer printing: picking up a finished piece and placing it onto another surface.
- Metalens: a flat, nanostructured lens that focuses light instead of using curved glass.
- Polarization: the orientation of light's oscillation; converting it to the perpendicular orientation is one way to test a structure's optical effect. · level: research-level

<details><summary>Original abstract</summary>

Devices based on three-dimensional light-matter interaction require control of light at the nanoscale in all spatial dimensions, in a material with a high refractive-index contrast. Here, we introduce a method for 3D printing of crystalline silicon with features down to 20 nm. Individual cross-section layers are patterned in silicon-on-insulator by electron-beam lithography and assembled into 3D structures by transfer printing. We use this method to fabricate a 3D c-Si photonic crystal with an air fraction of 46%, a metalens and calibration structures. The devices were printed on SOI chips, glass, silicon waveguides and single-mode fibres. A 3D printed six-layer photonic crystal converts up to nearly half of transmitted light into the orthogonal polarization, about seven times more than for a single layer. This method provides a versatile fabrication and research platform for 3D nanophotonic devices.

</details>

## Fluids and plasma

### [The distribution of mass-density-gradients in compressible magnetohydrodynamic turbulence: implications for refraction in laboratory and astrophysical plasmas](https://arxiv.org/abs/2612.04732)
*Daniel Hagyard, James R. Beattie, Stefano Merlini et al.* · `astro-ph.GA` · arXiv:2612.04732v1 · relevance 0.08

- **In one sentence**: A three-parameter Fokker–Planck model for the one-point PDFs of mass-density gradients in isothermal compressible MHD turbulence, calibrated against 32 driven simulations and applied to refraction and extreme scattering events in plasmas.
- **In plain words**: Gas and plasma in space, such as the interstellar medium, is turbulent, and sharp changes in its density can bend radio waves passing through it. This paper builds a statistical model for how often such steep density changes occur, and checks it against 32 computer simulations of turbulent magnetized gas. The model matches the simulated gradient distributions well, but overestimates the largest gradients in very fast (strongly supersonic) turbulence by a factor of a few.
- **Why it matters**: Extreme scattering events, where a radio source briefly brightens or dims, are thought to need unusually steep electron-density gradients, so estimating how likely those gradients are helps test that explanation. The text does not establish whether the modelled probabilities actually account for observed events, and the exceedance estimates rest on simplifying assumptions.
- **Background needed**: - Density gradient: how quickly density changes with distance; steep gradients bend light more.
- Probability density function (PDF): a curve giving how likely each value of a quantity is.
- Magnetohydrodynamics (MHD): the physics of electrically conducting fluids interacting with magnetic fields.
- Isothermal: the gas is assumed to keep a uniform temperature.
- Mach number: ratio of flow speed to sound speed; supersonic means faster than sound. Alfvénic Mach number compares flow speed to magnetic wave speed.
- Fokker–Planck model: a standard way to describe how a random quantity drifts and spreads over time.
- Extreme scattering event (ESE): a sudden, temporary brightening or dimming of a distant radio source, likely caused by plasma structures in the interstellar medium.
- Interstellar medium: the thin gas and dust between stars. · level: research-level

<details><summary>Original abstract</summary>

Electron-density gradients produce refractive-index gradients in laboratory and astrophysical plasmas, influencing light propagation and potentially producing extreme scattering events (ESEs). We derive a three-parameter analytical model for the one-point probability density functions (PDFs) of mass-density gradients in isothermal magnetohydrodynamic turbulence. Spatially varying compression and stretching in the exact evolution equation for $\nabla\log\rho$ motivate a Fokker--Planck model with linear drift and quadratic diffusion. We transform its stationary conditional PDF and integrate over a Gaussian log-density distribution to obtain PDFs and moments of $\nabla\rho$. We calibrate the model using 32 driven, statistically stationary turbulence simulations spanning sonic Mach numbers $0.5\leq\mathcal{M}\leq10$ and mean-field Alfv\'enic Mach numbers $0.1\leq\mathcal{M}_{A0}\leq10$, covering regimes relevant to the warm ionized and cold molecular interstellar medium. Our fits reproduce the gradient-component PDFs, and an isotropic joint model predicts the gradient-magnitude PDFs without independent fitting. The measured gradient-magnitude variance increases by approximately four orders of magnitude between $\mathcal{M}=0.5$ and $10$. The model follows this trend but overestimates strongly supersonic values by a factor of a few. Magnetic fields and currents preferentially lie tangent to density isosurfaces, consistent with force-balance geometry and supporting the connection between current sheets and $\nabla\rho$ structures. Under simplifying assumptions, we estimate exceedance probabilities for transverse electron-column gradients of $10^1$--$10^5\,\mathrm{cm}^{-3}$, quantifying the likelihood of the large $\nabla\rho$ required for ESEs.

</details>

### [Numerical benchmarking of the sloshing regimes found in a horizontal cylindrical tank under lateral excitation](https://arxiv.org/abs/2612.04673)
*Pavan Kumar Kirar, Gioele Ruffini, Ignacio S\'anchez-Ojeda et al.* · `physics.flu-dyn` · arXiv:2612.04673v1 · relevance 0.07

- **In one sentence**: A benchmark comparing four finite-volume Volume-of-Fluid and two Smoothed Particle Hydrodynamics numerical codes against experiments on lateral sloshing in a partially filled horizontal cylindrical tank, focusing on the first two natural slosh modes.
- **In plain words**: When a partly full tank is shaken sideways, the liquid sloshes back and forth and pushes on the walls. This study checks whether several computer simulation methods can reproduce a set of lab measurements of that sloshing in a horizontal cylinder. The simulations matched the measured side force well when the shaking frequency was away from the liquid's natural rocking frequencies. Near those natural frequencies the results were harder to predict and varied more between methods.
- **Why it matters**: Interest in moving liquid hydrogen and other clean fuels by tank makes sloshing loads a practical safety and design concern. The paper is useful as a guide to which simulation approaches are trustworthy and where they disagree, though the text does not say how the findings would transfer to other tank designs or fluids.
- **Background needed**: - Sloshing: liquid moving inside a container, which can create large forces on the walls.
- Natural frequency: the rate at which a liquid naturally rocks; shaking near it makes the motion much larger.
- Slosh modes: the basic shapes of the liquid's back-and-forth motion; the first two are studied here.
- Volume-of-Fluid (VOF): a simulation method that tracks the boundary between liquid and gas on a grid.
- Smoothed Particle Hydrodynamics (SPH): a simulation method that represents the liquid as moving particles.
- Benchmarking: comparing several codes against the same experimental data to measure their accuracy.
- Numerical dispersion: spread in results caused by the simulation method itself, not by the physics. · level: research-level

<details><summary>Original abstract</summary>

The increased interest in the transport of clean fuels, such as liquid hydrogen, is bringing into focus tank storage and slosh in cylindrical tanks. In this article we benchmark the performance of different computational fluid dynamics approaches to model an experimental campaign involving the excitation of a horizontal cylindrical tank. The experiment was previously carried out at the Universidad Polit\'ecnica de Madrid and involved a tank partially filled with water at different volumetric fill levels and excited at a range of frequencies which included the first two natural slosh modes. We model the resulting slosh using four finite-volume Volume-of-Fluid (VOF) and two Smoothed Particle Hydrodynamics (SPH) formulations as provided by the participating institutions. Benchmarking involved comparing predicted and measured lateral force and its frequency spectrum, the maximum free-surface elevation, the horizontal displacement of the liquid centre of mass, and selected free-surface snapshots. The results show that the lateral force is reproduced with good agreement for frequencies away from the natural frequencies. Cases close to the first and second natural frequencies are more demanding: the force signals exhibit violent sloshing features and larger numerical dispersion. The free-surface elevation, being a more sensitive local quantity than the integral force, presents larger dispersion of results, while the centre-of-mass displacement shows closer agreement among the numerical predictions. Snapshot comparisons confirm good agreement for compact free surfaces and reveal that, during impact and splashing events, the numerical interfaces tend to remain more intact than in the experiments.

</details>

## Biological physics

Nothing notable this time.

## Climate, atmosphere and Earth

### [First Operational Verification of a Kilometre-Scale Regional Forecasting System for India: The WeatherEx Forecasting System (WFS), 2018-2026](https://arxiv.org/abs/2612.05112)
*Akshay Sunil, Rashad P. E* · `physics.ao-ph` · arXiv:2612.05112v1 · relevance 0.05

- **In one sentence**: A multi-case operational verification of the WeatherEx Forecasting System, a 3–9 km regional weather model with in-house data assimilation and India-tuned physics, against dense state and municipal rain-gauge networks and solar-park irradiance data during the 2026 monsoon and two past extremes.
- **In plain words**: The paper checks how accurately a high-resolution, India-focused weather forecasting system predicted heavy rain and sunshine during real events. The events include Mumbai and Kerala rainfall in 2026, floods in Kerala in 2018 and Himachal Pradesh in 2023, and solar output at two solar parks. The authors compare the system with a global forecast and report that it did better on several rain and flood measures, while still showing errors in rain amounts and in where storms were placed.
- **Why it matters**: Forecasts for heavy monsoon rain in Indian cities and hill states affect flood warnings and planning, and day-ahead solar forecasts affect grid operation. The authors argue that local physics and initial conditions, not resolution alone, explain the gain over global guidance; that claim rests on the cases shown here and would need wider testing to be generalised.
- **Background needed**: - Numerical weather prediction: computer models that simulate the atmosphere forward in time from current observations.
- Kilometre-scale (convection-permitting) model: a regional model with grid cells of a few km, fine enough to resolve individual storms rather than estimate them with rules.
- Data assimilation: merging observations into a model's starting state.
- Global guidance: forecasts from a worldwide model (here ECMWF and GFS) used as a benchmark.
- Verification metrics: RMSE (typical size of error), POD (share of observed heavy-rain events caught), CSI (overall hit score for a threshold), bias (tendency to over- or under-predict), correlation r and NSE (agreement with observed time series, where 1 is perfect).
- IMD rainfall categories: India Meteorological Department bands for rain intensity, used to judge how far off a forecast is.
- Irradiance: incoming sunlight power per square metre, here used to forecast solar output. · level: research-level

<details><summary>Original abstract</summary>

We present, to our knowledge, the first multi-case operational verification of a kilometre-scale regional forecasting system for India against dense state and municipal observation networks. The WeatherEx Forecasting System (WFS) couples in-house data assimilation with a regionally customised physics suite and issues 3-9 km forecasts four times daily. The evaluation centres on real-time operational forecasts issued during the 2026 monsoon for Mumbai (5-10 July), the Palghar-Mumbai Metropolitan Region (22-23 July) and Kerala (June-August), complemented by two retrospective extremes (Kerala, August 2018; Himachal Pradesh, July 2023) and solar irradiance verification at the Pavagada and Noorsar solar parks. For the Kerala extreme of 31 July - 2 August 2026, the operational 6 km product gave RMSE 72.7 mm at 108 KSDMA stations, POD 0.83 at 100 mm with no false alarms, and CSI 0.44 at 150 mm. Against the KSDMA analysis, WFS outperformed the ECMWF global forecast at warning thresholds: CSI 0.59 versus 0.48 at 64.5 mm and 0.38 versus 0.05 at 115.6 mm, with a 25 km fractions skill score of 0.69 versus 0.14 for very heavy rainfall. For the Kerala floods of August 2018, WFS achieved r = 0.72, NSE = 0.52 and bias +8 per cent against gauges, versus r = 0.38, NSE = -0.08 and -34 per cent for GFS. Over Mumbai the forecast 24-h maximum on 5 July 2026 was within 3 per cent of the highest gauge, and the Palghar extreme of 22-23 July was located one day ahead. Day-ahead irradiance MAE was 23-24 W m^-2 (R^2 >= 0.97) in the dry season. The results indicate that customised physics and regional initial conditions, not resolution alone, deliver the gain over global guidance; the residual errors are a regime-dependent amount bias of about one IMD rainfall category and core displacement of 30-80 km.

</details>

### [From Fluxes to Traits: Uncertainty-aware one-point estimation of ecosystem-scale maximum carboxylation rate](https://arxiv.org/abs/2612.05137)
*Jisu Han, Weiwei Zhan, Jiangong Liu et al.* · `physics.geo-ph` · arXiv:2612.05137v1 · relevance 0.05

- **In one sentence**: The paper builds a weighted ensemble of "one-point method" estimates to infer daily leaf- and ecosystem-level maximum carboxylation rate (Vcmax25) from eddy-covariance flux data across 135 sites, and compares the results with TRY trait data and an optimality-based p-model.
- **In plain words**: Plants take up carbon dioxide through a key enzyme whose maximum activity, called Vcmax, is hard to measure across whole landscapes. This study estimates it day by day at many flux-tower sites from routine air-flux measurements, using an ensemble of model settings to reduce the effect of method choices. The authors report that the estimates are sensitive to modeling choices, that the weighted ensemble gives a more robust result, and that the site-level values can differ from an optimality-based model, especially during dry periods.
- **Why it matters**: Vcmax is a central plant trait in models of the carbon and water cycle, and current land models mostly use fixed values per plant type; the paper argues for site-specific, dynamic values. The text does not show how much this would change model projections, so the practical impact is still to be tested.
- **Background needed**: - Vcmax25: the maximum speed of the enzyme (Rubisco) that fixes CO2 in photosynthesis, standardized to 25 °C so sites can be compared.
- Plant functional trait: a measurable property of plants (here, photosynthetic capacity) that shapes how ecosystems exchange carbon and water with the air.
- Eddy covariance (EC): a tower-based method that measures the net exchange of CO2, water vapor and energy between an ecosystem and the atmosphere.
- One-point method: estimating Vcmax from a single set of measured conditions (one point on the photosynthesis response) instead of a full curve.
- Ensemble: running several slightly different model versions and combining them, here with weights based on local quality checks.
- TRY database: a global collection of plant trait measurements, used here as a reference.
- p-model: an optimality-based model that predicts photosynthesis from assumptions about how plants optimize water and carbon use.
- Plant functional types (PFTs): groups of plants (such as forests or grasslands) used to assign common trait values in models. · level: research-level

<details><summary>Original abstract</summary>

The maximum carboxylation rate ($V_{cmax}$) is a key plant functional trait for modeling terrestrial carbon and water cycling. Eddy-covariance (EC) networks provide opportunities to estimate its spatiotemporal variability at ecosystem scale, but such estimates are sensitive to methodological uncertainties and measurement errors. We propose an ensemble framework to estimate daily leaf- and ecosystem-level $V_{cmax25}$ (standardized at $25\,^\circ\mathrm{C}$) using the "one-point method". We tested out various modeling options associated with the cross-scale (leaf to ecosystem) application of the one-point method. $V_{cmax25}$ estimates could be highly sensitive to model configurations. The proposed weighted ensemble framework provides a robust final estimate through local quality evaluation of individual ensemble estimates. We estimated 1328 site-years of $V_{cmax25}$ across 135 EC sites. Ensemble one-point estimates reproduce patterns across plant functional types (PFTs) observed from the TRY database. Comparison with an optimality-based model (p-model) showed that the estimates can differ in both peak magnitude and seasonal dynamics, particularly under water stress. Our results highlight the need to move beyond static, PFT-based global $V_{cmax}$ scaling toward harnessing dynamic, site-level trait estimates in land surface models. The proposed uncertainty-aware framework provides a parsimonious tool for process-based trait inversion, with potential extensions to other ecophysiological traits.

</details>

## Cosmology

### [Particle Production and Characteristic Energy Scales of Dynamical Dark Energy in Unimodular Gravity with Implications for Primordial Black Holes Evaporation](https://arxiv.org/abs/2612.04393)
*Miguel A. Garc\'ia-Aspeitia, Aurora L. Galeana-Mu\~noz, A. Hern\'andez-Almada et al.* · `gr-qc` · arXiv:2612.04393v1 · relevance 0.15

- **In one sentence**: Within unimodular gravity, the authors extend a sudden-transfer model of dark energy as a gas of emitted bosons, fit its free parameters to cosmological data, and examine Hawking evaporation of primordial black holes as a possible source of the proposed particle production.
- **In plain words**: This paper asks whether dark energy, the unknown cause of the universe's accelerating expansion, could be made of particles that are continually produced. It builds on an earlier study suggesting these particles would have a temperature around a million electron-volts (MeV), and it extends that idea to a version where dark energy changes over time. The authors also check whether black holes that are very small and ancient, evaporating by Hawking radiation, could plausibly produce such particles.
- **Why it matters**: Dark energy is one of the largest open questions in cosmology, so any concrete, testable mechanism for it draws interest. The text reports that fitting to cosmological data places the emission scale near GeV, about two orders of magnitude above the constant-case value, and it offers a quantitative target for astrophysical searches. Whether this framework holds up is uncertain, since the text provides only the abstract-level description and does not show how strongly the data constrain it.
- **Background needed**: - Dark energy: the unknown component driving the universe's accelerated expansion.
- Unimodular gravity: a variant of Einstein's general relativity in which the cosmological constant arises as an integration constant rather than being fixed by hand.
- Sudden-transfer model: a simplified scenario in which energy is moved from one component to another at an instant, here used to describe particle emission.
- Bosons: a class of particles (such as photons) that can share the same quantum state freely.
- Temperature in MeV/GeV: energy scales, where MeV is a million electron-volts and GeV is a billion.
- Cosmological diffusion term: a term describing a slow exchange of energy between dark energy and matter in the expanding universe.
- Primordial black holes: hypothetical black holes formed in the early universe; small ones lose mass through Hawking radiation.
- Monochromatic population: a population in which all black holes share the same mass. · level: research-level

<details><summary>Original abstract</summary>

A recent study \cite{Alcantara-Perez:2023jbv} proposes that dark energy could be composed of bosonic particles with a fingerprint temperature on the order of MeV. In this vein, this paper explores this idea and extends the results. First, we use a compatible theory for a constant emission, which in this case is unimodular gravity. Thus, we use the sudden-transfer model, and following the same steps as in \cite{Alcantara-Perez:2023jbv}, we deduce the temperature of the emitted bosons, which again lies in the MeV region and coincides with the previous result. Hereafter, using unimodular gravity, we construct a generalization of the sudden-transfer model that describes dynamical dark energy and allows for particle production. To estimate the energy value, we constrain the free parameters of a generalization of the sudden-transfer model using cosmological data, concluding that the emission region is on the GeV scale, two orders of magnitude different from the constant case. Finally, we explore Hawking evaporation of primordial black holes as a possible astrophysical realization of the proposed particle-production mechanism. Assuming a monochromatic population, we estimate the characteristic properties of primordial black holes and estimate the conditions required to match the present-day particle-production rate inferred from the cosmological diffusion term, providing a quantitative target for future astrophysical investigations.

</details>

### [Cosmological Implications of the LUX-ZEPLIN Event for Boosted Dark Matter](https://arxiv.org/abs/2612.04498)
*Rouzbeh Rouzbehi, Min Sub Lee, Jeong Han Kim et al.* · `hep-ph` · arXiv:2612.04498v1 · relevance 0.12

- **In one sentence**: A two-component boosted dark matter model, fitted to a high-energy nuclear recoil reported by LUX-ZEPLIN, is tested for cosmological effects on small-scale structure and the cosmic dawn 21-cm signal, focusing on a scalar-pseudoscalar interaction.
- **In plain words**: A detector deep underground in South Dakota (LUX-ZEPLIN) recorded one unusually energetic jolt, which might have come from dark matter. This paper asks whether a dark matter explanation for that jolt would leave a visible mark on how the early universe formed clumps of matter. The authors find that the parameter values that could explain the event do suppress the growth of small-scale structure, which can delay the first galaxies, but this shift is only distinguishable from the standard model in part of the allowed range.
- **Why it matters**: If the single LZ event reflects a real signal, this work suggests a way to test it with cosmological observations such as the 21-cm signal from cosmic dawn. The text does not establish that the event is real; it is a 2.6-sigma background-only result, which is weak evidence by itself, so the link is speculative.
- **Background needed**: - Dark matter: unseen matter that makes up most of the mass in galaxies; it has been detected only through gravity so far.
- Direct detection: experiments that wait for dark matter particles to bump into atomic nuclei in a tank of liquid xenon.
- Boosted dark matter: dark matter particles that are made fast-moving by an interaction with a heavier dark particle, so they can cause higher-energy recoils.
- Sigma significance: how unlikely a result would be by chance alone; 2.6 sigma is a modest level and not a confirmed discovery.
- Linear matter power spectrum: a measure of how much matter is clumped at each size scale in the early universe.
- Cosmic dawn 21-cm signal: faint radio emission from neutral hydrogen during the epoch when the first stars and galaxies formed.
- Lambda CDM: the standard model of cosmology, used as the baseline for comparison. · level: research-level

<details><summary>Original abstract</summary>

The recent observation of a nuclear recoil event at $248\pm23_{\rm stat}\pm23_{\rm sys}\,\mathrm{keV}$ by the LUX-ZEPLIN (LZ) experiment, with a global background-only significance of $2.6\sigma$, has motivated renewed interest in alternative dark matter (DM) interpretations. We investigate a two-component boosted DM (BDM) interpretation of this high-energy recoil and study the cosmological evolution of LZ-motivated parameter sets satisfying the relic abundance requirements of the two-component system. We consider the conversion process $\chi_2\bar{\chi}_2\rightarrow\chi_1\bar{\chi}_1$, which produces relativistic particles of the lighter component capable of scattering off xenon nuclei. In our previous work, we showed that energy transfer between the two components can suppress small-scale structures and produce a 21-cm signal distinguishable from that of $\Lambda$CDM. Here, we examine whether this signature persists for parameter choices that could accommodate the LZ recoil. We focus on the scalar-pseudoscalar interaction, which gives the smallest ratio of low- to high-energy xenon recoils among the cases studied. We find that the LZ-motivated parameter space produces the suppression of the linear matter power spectrum on small scales, which can delay the formation of the first galaxies, shifting features in the cosmic dawn 21-cm power spectrum to lower redshifts. Only in part of the parameter space, this shift may be distinguishable from $\Lambda$CDM. These results highlight the complementarity of direct detection and 21-cm cosmology in probing the scattering interactions and cosmological evolution of the BDM model.

</details>

## Galaxies

### [Hunt for a robust kinematic diagnostic to constrain the bar properties in the Milky Way](https://arxiv.org/abs/2612.04516)
*Shivani Pandey, Soumavo Ghosh, Tanisha Chanani et al.* · `astro-ph.GA` · arXiv:2612.04516v1 · relevance 0.15

- **In one sentence**: Studies whether the dipole pattern in mean radial velocities caused by a stellar bar can serve as a robust kinematic diagnostic of bar properties, using isolated N-body bar models and Milky Way-like barred galaxies from TNG50, and how Gaia-like errors and dust affect it.
- **In plain words**: Many galaxies, including our own Milky Way, have a central bar of stars. This paper asks whether the way the bar tugs on stellar motions leaves a pattern in the speeds of stars along our line of sight that could reveal the bar's size and orientation. In computer simulations, the pattern tracks the bar well, but when realistic measurement errors and dust are added, as in Gaia survey data, the inferred pattern is systematically too large or too small.
- **Why it matters**: Pinning down the Milky Way's bar is useful for understanding how galaxies evolve, and this offers a possible kinematic route to it. The text attributes most of the distortion mainly to dust extinction and parallax uncertainty, and suggests that improvements expected in Gaia DR4 may help, though the text does not show that this will be enough.
- **Background needed**: - A galactic bar is an elongated concentration of stars at the centre of some spiral-type galaxies.
- Kinematics means the study of how stars move; the radial velocity is the speed toward or away from the observer.
- A dipole is a pattern with two opposite lobes, here in the normalised mean radial velocity map.
- N-body simulations model galaxies as many gravitating particles; "isolated" means no outside influences.
- TNG50 is a cosmological simulation of galaxy formation; "Milky Way-like" refers to selected analogues within it.
- Gaia is a European space observatory measuring star positions, motions and distances; DR4 is a future data release.
- Parallax is the apparent shift of a star's position used to estimate its distance; dust extinction dims and reddens starlight, biasing measurements. · level: research-level

<details><summary>Original abstract</summary>

The presence of a stellar bar leaves its imprint on stellar kinematics by exciting a dipole feature in the mean radial velocity field (normalised by the total stellar velocity). However, a systematic study investigating the co-evolution of bar and dipole structure is largely missing till date. Additionally, whether this dipole feature can be used as a robust kinematic diagnostic to constrain bar properties, particularly for the Milky Way, is still not well understood. Here, we investigate the bar-induced dipole feature and its associated temporal evolution by making use of a suite of isolated N-body bar models and a sample of Milky Way-like barred galaxies from the TNG50 cosmological simulation. We show that, in absence of Gaia-like uncertainties and dust extinction, that the properties of the dipole (strength, length, and orientation) robustly trace the bar properties, regardless of the choice of the stellar tracer population; thereby making the dipole feature an excellent kinematic diagnostic for constraining the bar properties. When Gaia-like uncertainties and dust extinction are included in mock datasets, the properties of the dipole get systematically over- or underestimated when compared with their true values. We checked that the majority of this effect is due to the dust extinction and the uncertainty in parallax measurement. The proposed improvement in the systematics and the parallax measurement in the upcoming Gaia DR4 may potentially mitigate the current limitations in using the dipole feature for constraining the bar properties in the Milky Way.

</details>

### [The mass and position of the intermediate-mass black hole in $\omega$ Centauri from orbit modeling of fast-moving stars](https://arxiv.org/abs/2612.05975)
*Vincent H\'enault-Brunet (Saint Mary's University, Halifax, Canada) et al.* · `astro-ph.GA` · arXiv:2612.05975v1 · relevance 0.15

- **In one sentence**: Orbit fits to the five best-measured fast-moving stars near the centre of omega Centauri infer an intermediate-mass black hole of about 4.5 x 10^4 solar masses, localized to roughly 0.5 arcseconds, with a 99% lower limit of 3.2 x 10^4 solar masses.
- **In plain words**: Astronomers have suspected a medium-sized black hole hides at the core of the star cluster omega Centauri, because some stars there move faster than the cluster's own gravity should allow. This paper traces likely orbits for five of these fast stars around a central black hole and finds it weighs roughly 45,000 times the Sun, and sits in a tightly pinned-down spot. The accelerations of the stars are not yet strong enough to confirm this, but the authors expect them to become measurable within about ten years.
- **Why it matters**: Black holes of this intermediate size are hard to find, and few convincing examples exist, so a well-measured candidate in a nearby cluster is worth watching. The result depends on assuming the stars are bound to the black hole, so it is a modelling estimate that future measurements are meant to test rather than a confirmed detection.
- **Background needed**: - Black holes come in rough size classes: stellar-mass (a few to tens of Suns), intermediate-mass (about 100 to 100,000 Suns), and supermassive (millions to billions of Suns).
- Globular clusters are dense, old balls of hundreds of thousands of stars; omega Centauri is one of the largest in the Milky Way.
- Escape velocity is the speed needed to break free from a body's gravity; stars moving faster than the cluster's escape speed suggest an extra mass in the centre.
- Proper motion is the apparent sideways drift of a star across the sky; line-of-sight velocity is motion toward or away from us, measured from spectra.
- Acceleration here means how fast a star's motion changes over time, which the authors say is not yet significant.
- Marginalizing means averaging over quantities that are unknown (such as distance) rather than fixing them.
- A prior is an assumed starting belief about a parameter before the data are considered; the authors checked how much the result shifts under different priors.
- Credibility intervals are the statistical range in which the true value is judged likely to lie. · level: research-level

<details><summary>Original abstract</summary>

Intermediate-mass black holes (IMBHs), with masses $\sim10^2$-$10^5$ M$_\odot$, may represent a missing link between stellar-mass and supermassive black holes, yet few compelling candidates are known. In the Milky Way globular cluster $\omega$ Cen, H\"aberle et al. (2024) recently identified several stars near the cluster center with projected velocities exceeding the escape velocity of the cluster alone, implying the presence of a central compact object with a mass $M_\bullet \gtrsim 8\times10^3$ M$_\odot$ and making it a strong IMBH candidate. We follow up on this work by simultaneously fitting bound Keplerian orbits around an IMBH to the five most reliably measured fast-moving stars, using their sky positions, proper motions, accelerations, and, for two stars, line-of-sight velocities, while marginalizing over the unmeasured line-of-sight distances and velocities. Assuming these stars are among the fastest members of a population orbiting the IMBH, we infer an IMBH mass of $M_\bullet = 4.5^{+1.2}_{-0.7}\times10^4$ M$_\odot$ and localize it on the sky to within about $0.5''$ (68% credibility). We find a lower limit of $M_\bullet > 3.2\times10^4$ M$_\odot$ at 99% credibility, which changes by at most 4% across the priors we tested and remains at $2.8\times10^4$ M$_\odot$ or above when any single star is excluded. The measured accelerations are not yet significant, but our fits indicate that the fastest stars will likely show detectable accelerations within the next decade. The framework presented here yields orbital solutions with testable predictions for confirming the IMBH and determining its properties with greater precision in the near future.

</details>

## Exoplanets and planetary science

### [Vertical wind shear hints at magnetically damped circulation on the ultra-hot Jupiter KELT-20b](https://arxiv.org/abs/2612.05441)
*V. De Lia, V. Parmentier, J. V. Seidel et al.* · `astro-ph.EP` · arXiv:2612.05441v1 · relevance 0.07

- **In one sentence**: A single-transit high-resolution MAROON-X study of the ultra-hot Jupiter KELT-20b that identifies chemical species in its atmosphere and infers a vertical wind-speed gradient that the authors attribute, tentatively, to magnetically damped circulation.
- **In plain words**: This paper studies a very hot gas giant planet orbiting a star about 400 light-years away, called KELT-20b. The team used one observation of the planet passing in front of its star, then split the starlight into fine colour bands to read which chemical elements are in the air and how fast the gas is moving. They found many elements and a spread of wind speeds that differs with height, which they suggest may come from magnetic effects slowing the circulation.
- **Why it matters**: Measuring how winds change with altitude on hot planets is a way to test models of atmospheric circulation, and the magnetic explanation would link atmospheres to electrically charged gas. The authors say a quantitative test needs more advanced magnetohydrodynamic simulations that do not yet exist, so the magnetic interpretation remains a hypothesis.
- **Background needed**: - Exoplanet: a planet orbiting a star other than the Sun.
- Ultra-hot Jupiter: a gas giant heated to above about 2000 K, so its atmosphere is partly vaporised and partly ionised.
- Transit: the planet passing in front of its star, dimming the starlight; the dimming and the starlight passing through the atmosphere carry the information.
- High-resolution spectroscopy: splitting light into very fine colour bands so that individual chemical fingerprints and their Doppler shifts (motion towards or away from us) can be measured.
- Cross-correlation: matching a measured spectrum against model templates of each chemical species to detect it.
- Vertical wind shear: wind speed changing with height in the atmosphere.
- Magnetic drag: slowing of electrically charged gas by magnetic fields, which can damp winds.
- Ionisation fraction: the share of gas atoms that have lost electrons. · level: research-level

<details><summary>Original abstract</summary>

We analyse one transit observation of the ultra-hot Jupiter KELT-20b (Teq = 2262 +- 73 K, Rp = 1.735 +0.070 -0.075 RJup) from the high-resolution spectrograph MAROON-X. The goal is to characterize both the chemical composition and the dynamics of its atmosphere. Key steps of the data reduction include telluric removal using molecfit, cross-correlation with template spectra, and Rossiter-McLaughlin effect correction with the StarRotator package. We also derive a new method that allows to map each detected species to their respective probed pressure layer in the atmosphere. We report the detection of Ca, Ca+, Cr, Fe, Fe+, K, Mg, Na, and V in the atmosphere of KELT-20b. We also tentatively detect Ni and Mn and report non detections of Ti, TiO, and VO. We separate Fe and Cr detections in two components, by selectively choosing the maximum line depth of our template spectra. We find Doppler shift velocities varying between species, with values ranging from v = -6 km/s to v = 0 km/s. We interpret this range of velocity as a vertical wind shear in the atmosphere of the exoplanet. We find that hydrodynamical models do not predict a decreasing velocity with altitude, and conclude that magnetic effects are likely the origin of this gradient. We compare the profile to two magnetic drag models and find that the vertical wind shear allows to constrain the vertical gradient of ionisation fraction and temperature. We do not detect TiO and VO, which might be the result of condensation mechanisms. The decreasing wind speed with altitude cannot be reproduced by hydrodynamics models and is likely due to magnetically damped atmospheric circulation. However, a quantitative comparison requires more advanced magnetohydrodynamics simulations of ultra-hot Jupiter atmospheres that can couple magnetic induction with other complex physical processes shaping their atmospheric circulation.

</details>

### [Gaia Data Release 4: Processing and validation of Gaia photometry of Solar System Objects](https://arxiv.org/abs/2612.05482)
*A. Cellino, L. Galluccio, K. Muinonen et al.* · `astro-ph.EP` · arXiv:2612.05482v1 · relevance 0.06

- **In one sentence**: This paper describes how Gaia DR4 photometry of Solar System objects was processed and validated, including a genetic-algorithm photometric inversion for asteroid rotation and physical parameters across 55,510 numbered asteroids.
- **In plain words**: The Gaia space telescope recorded brightness measurements of many asteroids over time. This paper explains how those measurements were turned into estimates of each asteroid's spin period and how its brightness changes with viewing angle, and how the results were checked. The authors report that the results are reliable over a wide range of apparent brightness and produced usable inversions for 55,510 numbered asteroids.
- **Why it matters**: Asteroid brightness data at this scale could improve understanding of asteroid spin, shape and surface reflectivity (albedo) across the population. The text says the data are a base for future studies of asteroid properties and evolution, but it does not show those studies yet.
- **Background needed**: - Gaia is an European space observatory that measures positions and brightness of stars and some Solar System objects.
- Photometry means measuring how bright an object appears, usually through filters.
- Asteroids look brighter or dimmer as they rotate and as the viewing angle (phase angle, the Sun-object-observer angle) changes.
- Photometric inversion is a way of working backward from brightness changes to estimate an asteroid's rotation period and shape-related properties.
- A genetic algorithm is a search method that tries many candidate solutions and keeps improving the best ones, loosely inspired by evolution.
- Geometric albedo is how reflective an asteroid's surface is when viewed head-on.
- Validation here means checking results against independent data: decades of ground-based observations, in situ spacecraft data for two well-studied asteroids, and asteroid family groupings. · level: research-level

<details><summary>Original abstract</summary>

The photometric data for small Solar System Objects (SSOs), in particular for asteroids, included in Gaia DR4 constitute an unprecedented source of information about these bodies. In this paper, we give an overview of SSO photometric data processing and validation techniques. We adopted a "genetic" algorithm to compute an inversion of asteroid photometric data in order to determine the physical parameters which determine the observed magnitudes, with some simplifications to minimize the time needed to process tens of thousands of objects. The validation is based also on an analysis of the behaviour of measured magnitudes as a function of the phase angle at the epochs of observations, and on the comparison of photometric inversion results with the evidence coming from decades of ground-based photometry of a statistically significant sample of objects. In addition, an analysis has been performed to test the agreement of Gaia photometric data against in situ data obtained by space probes on a couple of well-studied asteroids. The compatibility of photometric inversion results with asteroid families has also been checked. The results indicate that both the obtained phase - magnitude relations and the results of photometric inversion, with particular attention to the determination of the rotation period, are reliable in a very large interval of apparent magnitudes. The total number of photometric inversions obtained for numbered asteroids after applying a few acceptability criteria is 55510, including thousands of objects for which we have not yet any reliable information based on ground-based photometric data. Gaia DR4 photometric data mark a cornerstone in asteroid photometry, and will be the base for further studies aimed at understanding the current properties (including the geometric albedo) and general evolution of the asteroid population.

</details>

## High-energy astrophysics

### [Gravitational ringdown of slowly rotating black holes in matter halos: Fluid response, redshift and parity splitting](https://arxiv.org/abs/2612.04500)
*Kyriakos Destounis* · `gr-qc` · arXiv:2612.04500v1 · relevance 0.17

- **In one sentence**: Perturbative calculation of how a slowly rotating black hole embedded in a Hernquist or Dehnen dark matter halo shifts and splits the two quadrupole ringdown modes that are degenerate in vacuum Kerr spacetime, including fluid response and redshift effects.
- **In plain words**: When a black hole settles down after being disturbed, it rings like a bell at specific frequencies. In empty space, two distinct vibration patterns ring at exactly the same pitch and fade at the same rate. This paper asks what happens when the black hole sits inside a cloud of dark matter, and the authors compute how the surrounding matter changes those two patterns. They find the two patterns separate slightly, and that the size of the separation depends on the black hole's spin and on how the surrounding matter responds.
- **Why it matters**: If the surrounding matter shifts the two modes differently, the gap between them could in principle carry information about the matter near a black hole, which is a possible route for future gravitational-wave observations. The text does not show that such signals are detectable, so that connection remains speculative.
- **Background needed**: - Ringdown: the decaying gravitational-wave signal emitted as a black hole settles after a merger or perturbation.
- Quasinormal modes: characteristic frequencies and damping rates of that ringing; each is set by a complex number, with the real part giving pitch and the imaginary part the decay rate.
- Kerr black hole: a rotating black hole in vacuum, described by general relativity.
- Degeneracy: two distinct modes sharing the same frequency and damping; here it holds in vacuum Kerr.
- Dark matter halo: a diffuse, extended mass distribution around a galaxy; Hernquist and Dehnen are standard model density profiles, with Hernquist having a central cusp and Dehnen a core.
- Perturbation theory in spin: the calculation treats the black hole's rotation as a small correction, expanded to fourth order.
- Fluid response and sound speed: how the halo matter moves and pushes back when disturbed; the sound speed sets how quickly that pressure signal travels.
- Parity: the two modes are distinguished by whether their pattern is "polar" or "axial" under reflection. · level: research-level

<details><summary>Original abstract</summary>

Two families of gravitational ringdown modes have identical oscillation frequencies and damping rates in vacuum Kerr. We follow the corresponding fundamental quadrupole modes for slowly rotating black holes in two dark matter halos, a Hernquist cusp and a Dehnen core. We perturb the metric and halo together through fourth order in spin. The redshift of the spherical halo predicts the shift shared by both modes when it rescales both the Kerr frequency and the spin. A smaller difference between the modes survives. For compact halos ten times the black hole mass, increasing the spin from zero to $0.25$ widens the splitting in Hernquist and narrows it in cored Dehnen. Lowering the radial sound speed at fixed geometry changes mainly the polar-led mode in both halos. The separation between two modes that coincide in vacuum thus carries information about how the surrounding matter responds to a gravitational perturbation.

</details>

### [Relativistic electron acceleration at the bow shock of Jupiter and beyond](https://arxiv.org/abs/2612.04898)
*Savvas Raptis, Drew L. Turner, Damiano Caprioli et al.* · `astro-ph.HE` · arXiv:2612.04898v1 · relevance 0.15

- **In one sentence**: Using Juno spacecraft data, the authors report relativistic electron acceleration upstream of Jupiter's bow shock linked to a large foreshock transient, and propose an empirical scaling law for the Hillas limit that links a transient's observable size to maximum particle energy.
- **In plain words**: Shock fronts, where fast flows of charged gas slam into a surrounding medium, are thought to be major sites where cosmic rays get their energy. This paper looks at Jupiter's bow shock, the boundary where the solar wind meets Jupiter's magnetic field, and reports spacecraft measurements of electrons accelerated to at least 1 million electron volts just ahead of it. The authors then use a simple size-to-energy relation to estimate maximum particle energies for other environments, from planetary shocks to jets and supernova remnants.
- **Why it matters**: The work tries to tie a directly observed acceleration event to a predictive rule for how energetic particles can get at many astrophysical shocks, which are otherwise hard to observe directly. Its reach beyond the Solar System rests on extrapolating one planetary case with a scaling law, so the cosmic-scale estimates should be read as model predictions rather than confirmed results.
- **Background needed**: - Collisionless shock: a shock wave in a very thin plasma (ionized gas) where particles interact through electromagnetic fields rather than collisions.
- Bow shock: the curved shock formed where the solar wind meets a planet's magnetosphere.
- Foreshock: the region upstream of a shock, where particles reflected or accelerated by the shock can travel ahead of it.
- Diffusive shock acceleration: the leading theory in which particles gain energy by repeatedly crossing a shock front.
- Hillas criterion: a rough rule that a particle's maximum energy is limited by the size of the accelerating region and the strength of its magnetic field.
- Cosmic rays: high-energy particles from space; electron volt (eV) is a unit of energy, with MeV and GeV/TeV being millions, billions and trillions of eV. · level: research-level

<details><summary>Original abstract</summary>

Collisionless shocks are ubiquitous in space plasmas throughout the Universe and are widely believed to be primary sites of cosmic ray acceleration. The prevailing mechanism, diffusive shock acceleration, requires particles to repeatedly cross the shock front, gaining energy with each crossing. The maximum achievable energy is fundamentally constrained by the Hillas criterion, which relates the accelerator's physical scale to the maximum particle energy. However, the scarcity of direct observational constraints for acceleration sites limits our ability to predict maximum particle energies across most astrophysical systems. Using data from NASA's Juno spacecraft, we show the first direct evidence of relativistic electron acceleration ($\geq 1$ MeV) upstream of Jupiter's bow shock, powered by a large-scale foreshock transient. Leveraging these and complementary Solar System observations, we propose a universal scaling law for the Hillas limit that empirically connects a transient's observable size to maximum particle energy. Applying this scaling to various environments, from planetary bow shocks to protostellar jets and supernova remnants, yields a simple model of maximum obtainable particle energies ranging from MeV scales up to $\sim$10s of GeV, and $\sim$10s of TeV, respectively, providing an observationally-grounded method for constraining maximum cosmic ray energies at astrophysical shocks.

</details>

## Stars and the Sun

### [Real-time Identification of Space Weather Important Events](https://arxiv.org/abs/2612.06211)
*P K Manoharan* · `astro-ph.SR` · arXiv:2612.06211v1 · relevance 0.11

- **In one sentence**: A review-style study of how magnetic non-potentiality signatures in low-coronal active regions, tracked with MDI/HMI flux and RSTN 5–10 GHz radio data, relate to the onset of powerful eruptions from two super-active regions (October–November 2003 and May 2024).
- **In plain words**: The paper looks at how giant eruptions on the Sun, which can send fast clouds of charged particles toward Earth, might be spotted before they happen. The authors examine several complex sunspot groups, including two especially active ones from 2003 and 2024, using magnetic and radio measurements. They report that a strongly twisted or non-potential magnetic field, together with very high temperatures in the region's atmosphere, appears to go along with the most powerful eruptions.
- **Why it matters**: Better timing and location forecasts for solar eruptions would help warn of disturbances that can affect satellites, power grids and radio communication. The text does not show how well these signatures predict events in practice, so its predictive value remains unclear from this summary alone.
- **Background needed**: - Active regions are complex clusters of sunspots where solar eruptions often start.
- Magnetic non-potentiality means the magnetic field is strongly twisted or sheared, storing energy that can be released in an eruption.
- Coronal mass ejections (CMEs) are huge clouds of plasma (electrified gas) thrown out from the Sun; solar energetic particle (SEP) events are bursts of fast particles that can reach Earth.
- Unsigned magnetic flux is a measure of the total strength of magnetic field in a region, regardless of polarity.
- MDI (on SOHO) and HMI (on SDO) are solar magnetic instruments; RSTN is a network of ground-based radio telescopes measuring microwave emission, which is sensitive to temperature in the atmosphere.
- The central meridian is the line across the Sun's disk facing Earth, where regions are best viewed. · level: research-level

<details><summary>Original abstract</summary>

A key challenge in heliophysics is accurately predicting the timing and location of powerful solar eruptions that propagate high-impact space weather disturbances throughout the heliosphere. This paper reviews methods for locating magnetic non-potentiality signatures within active regions---specifically at the low-coronal heights where eruptions originate---to enhance predictive capabilities for intense eruptive events. We present the magnetic characteristics linked to the eruptive behaviors of several complex active regions, including the super-active regions of October--November 2003 and May 2024. Continuous measurements of unsigned magnetic flux from the Michelson Doppler Imager (MDI) onboard SOHO and the Helioseismic and Magnetic Imager (HMI) aboard SDO provided critical datasets for identifying the onset signatures of impactful solar eruptions. Additionally, radio probing at 5--10~GHz from the USAF Radio Solar Telescope Network (RSTN) enabled the inference of thermal conditions within the active region atmosphere. We highlight that a routine co-observing framework is particularly effective for identifying intense eruption sites as they approach the solar central meridian. Our results demonstrate that a highly non-potential magnetic field within the active region atmosphere, combined with severely elevated plasma temperatures, forms the necessary condition for producing the most powerful eruptions, including high-speed coronal mass ejections (CMEs) and intense solar energetic particle (SEP) events.

</details>

### [Could all long-period radio transients be white dwarf binaries?](https://arxiv.org/abs/2612.04510)
*Ingrid Pelisoli, Natasha Hurley-Walker* · `astro-ph.SR` · arXiv:2612.04510v1 · relevance 0.09

- **In one sentence**: The paper tests whether all 19 published long-period radio transients (LPTs) can be explained as close white dwarf binaries, by comparing their periods, X-ray fluxes, and optical and near-infrared brightness with theoretical and observed populations of such systems.
- **In plain words**: Some objects in the sky send out radio pulses only every few minutes to hours, or even days, which is far too slow for a normal spinning neutron star. This paper asks whether a single explanation, a pair of stars where a white dwarf (a dense, burnt-out star) orbits a companion, could account for all of these known objects. The authors find the observed timings, X-ray levels and brightness limits are generally compatible with that picture, with one exception that has a tentative period.
- **Why it matters**: Long-period radio transients are puzzling, and the answer affects how we understand a new class of radio sources and the stellar systems behind them. The result is a proposal supported by consistency checks, not a confirmed identification, so it is worth watching for further observations that test it.
- **Background needed**: - Radio transients: brief, repeating radio pulses from space. Here the pulses repeat on timescales of minutes to days.
- Neutron star / magnetar: a very dense collapsed star. A normal spinning one cannot produce pulses this slow; a slowly spinning magnetar (a neutron star with an extremely strong magnetic field) is one rival explanation.
- White dwarf: the dense core left after a Sun-like star runs out of fuel. In a binary, it orbits a companion star.
- Roche lobe filling: when a star in a close orbit swells to fill the region around it where its gravity dominates. The filling factor measures how closely the companion matches this limit.
- Reddening: dust between us and a source that dims and colours its light, so optical brightness is hard to interpret.
- Optical and near-infrared magnitudes: brightness measured in visible and infrared light; used to infer what kind of companion star could be present.
- X-ray flux: the amount of X-ray light received, compared here with known populations of white dwarf binaries. · level: research-level

<details><summary>Original abstract</summary>

Long-period radio transients (LPTs) are a phenomenon characterised by radio pulses displaying periods in the range of minutes to hours or even days, too long to be explained as rotationally-powered neutron stars. Their nature is an ongoing dilemma, with slow spinning magnetars and binary white dwarf stars emerging as the leading scenarios. Recent optical confirmation that some LPTs are white dwarf binaries, combined with the growing number of sources pointing at an abundant type of system as their origin, favour the latter scenario. To investigate the feasibility of explaining all known LPTs as white dwarf binaries, we compare their observed periods with theoretical expectations for close white dwarf binaries, compare their X-ray fluxes to known populations, and test whether their optical and near-infrared magnitudes are consistent with hosting a white dwarf binary. We find that the observed periods of LPTs are generally compatible with near Roche lobe filling companions to white dwarfs, and in particular all systems where the companion is detected are consistent with a filling factor > 70%. The X-ray fluxes match the range for populations of white dwarf binaries, and optical magnitudes cannot rule out a white dwarf given the high reddening experienced by most LPTs. Near-infrared limits generally rule out early-type companions, but are consistent with the late-type companions that would be Roche-lobe filling at the observed periods. We propose a white dwarf binary framework that can explain all 19 published LPTs except ASKAP J075024-205945, assuming its tentative 14.5 day period is real and orbital.

</details>

## Chemical physics

### [The Promise and Challenges of Quantum Computing Potential Energy Surfaces](https://arxiv.org/abs/2612.04798)
*Bryan Clark, Lucas K. Wagner, Brenda M. Rubenstein* · `quant-ph` · arXiv:2612.04798v1 · relevance 0.15

- **In one sentence**: A commentary framing quantum computers as a possible source of more accurate training data for machine-learned interatomic potentials, judged through an error budget that combines basis-set, statistical, and hardware errors against the best affordable classical methods.
- **In plain words**: Computer models that predict how atoms push and pull on each other, called machine-learned potentials, need training data from quantum calculations. This commentary asks whether quantum computers could supply better data for them. The authors conclude that the machine-learning side is ready, but current quantum hardware is not yet competitive, since the test systems so far are ones that ordinary computers already solve almost exactly.
- **Why it matters**: It gives a clear, measured test for when quantum hardware would actually help chemistry simulations, rather than hyping it. The text does not report new experiments of its own, so its value lies in the framework it proposes.
- **Background needed**: - Interatomic potential: a formula that gives the energy of a set of atoms from their positions, used to run molecular simulations quickly.
- Machine-learned potential (MLIP): such a formula fitted by machine learning to reference calculations.
- Density functional theory (DFT): a standard, approximate quantum-chemistry method that is the usual source of training data.
- Basis set: the set of mathematical building blocks used to represent electrons; larger sets are more accurate but costlier.
- Error budget: adding up all sources of error (method, sampling noise, hardware noise) to see which one dominates.
- Transfer learning: reusing a model trained on one dataset to improve learning on another.
- Current quantum hardware is noisy, so results carry hardware errors that must be small enough to beat classical methods. · level: research-level

<details><summary>Original abstract</summary>

Machine learned interatomic potentials (MLIPs) are now accurate enough that their errors are often smaller than those of the density functional theory data used to train them. Further progress requires more accurate reference data, and quantum computers have been proposed as a source. We frame this proposal as an error budget: quantum data offer advantage for generating potentials only if their total error, including basis set, statistical, and hardware errors, is smaller than that of the best classical method affordable for the same system, and only if enough data can be produced. We review the main quantum algorithms and recent demonstrations of potentials trained on quantum data in this light. The machine learning side of the workflow is ready: sparse, noisy data combined with transfer learning yield usable potentials. The electronic structure side - quantum data produced by quantum hardware - is not yet competitive, since current hardware demonstrations treat systems that classical methods already solve virtually exactly, in basis sets too small to be useful at this time. Nevertheless, we write this commentary so that researchers can evaluate the use of quantum data for MLIPs as quantum hardware continues to improve, hopefully to the point of advantage.

</details>

### [Trial by Hund's Rule: Appraisal of the Skala Neural Exchange--Correlation Functional in Inverted Singlet--Triplet Systems](https://arxiv.org/abs/2612.04618)
*Atreyee Majumdar, Raghunathan Ramakrishnan* · `physics.chem-ph` · arXiv:2612.04618v1 · relevance 0.12

- **In one sentence**: This paper tests the machine-learned Skala-1.1 exchange-correlation functional on inverted singlet-triplet (INVEST) gaps across 363 molecules, comparing frozen and relaxed-orbital ΔSCF calculations against conventional functionals and double-hybrid TD-DFT.
- **In plain words**: Some molecules have a counterintuitive energy ordering in which their excited singlet state sits below the triplet state, which is unusual because Hund's rule would normally put the triplet lower. The authors checked whether Skala, a machine-learned approximation used in computing electron energies, can reproduce this inversion across a set of 363 molecules. They found it does so on frozen ground-state orbitals where standard functionals fail, though its energy values are often far off.
- **Why it matters**: Getting these small singlet-triplet energy differences right is a hard test for the approximations used in quantum chemistry, which matter for designing light-emitting or light-harvesting molecules. The text reports a classification accuracy of 69.4% (83.6% with orbital relaxation), which is a modest result, and the authors note weak correlation with reference gaps, so its practical value is unclear from this text alone.
- **Background needed**: - Singlet and triplet states: electron-spin arrangements of an excited molecule; the triplet is normally lower in energy (Hund's rule).
- INVEST: "inverted singlet-triplet" gap, where the singlet ends up lower, a rare and subtle effect.
- Exchange-correlation (XC) functional: the approximate term in density functional theory (DFT) that accounts for how electrons interact; its quality limits accuracy.
- Machine-learned functional: an XC term fitted to data by a neural network, here Skala-1.1.
- ΔSCF: estimating an excited-state energy by a separate self-consistent calculation with one electron moved between orbitals; "frozen" means orbitals are not re-optimised, "relaxed" means they are.
- HOMO→LUMO: the move of an electron from the highest occupied to the lowest unoccupied orbital.
- Double-hybrid TD-DFT and L-CC2: higher-level reference methods used for comparison.
- Azaphenalenes, BN-substituted PAHs: flat ring molecules with nitrogen or boron-nitrogen units replacing carbon. · level: research-level

<details><summary>Original abstract</summary>

Inverted singlet--triplet (INVEST) gaps provide a stringent test of exchange--correlation (XC) functionals owing to the competition between exchange and differential electron correlation. We assess the machine-learned Skala-1.1 functional across 363 molecules comprising azaphenalenes, boron--nitrogen-substituted polycyclic aromatic hydrocarbons, and non-alternant hydrocarbons, of which 99 exhibit inversion at the L-CC2 level. We compare frozen- and relaxed-orbital $\Delta$SCF calculations targeting HOMO$\rightarrow$LUMO excitations with conventional functionals and double-hybrid time-dependent density functional theory. Among the functionals investigated, Skala uniquely recovers inversion on frozen ground-state orbitals, yielding a balanced classification accuracy of 69.4%, which increases to 83.6% upon orbital relaxation. Despite large errors in individual frozen-orbital excitation energies and weak correlation with reference INVEST gaps, the predictions exhibit structural and topological selectivity. All seven reference INVEST non-alternant hydrocarbons are recovered, whereas inversion in azaphenalenes is confined to molecules without nitrogen at topologically charge-destabilizing positions. Representative boron--nitrogen-substituted molecules exhibit contrasting behaviour between azaphenalene-like and helical motifs. Evaluating Skala on frozen PBE orbitals yields a balanced classification accuracy of 68.4% for a common subset of 359 molecules, despite PBE failing to predict inversion on the same orbitals. These findings suggest that machine-learned XC functionals can exploit latent electronic-structure information encoded in conventional ground-state densities and orbitals that the parent functionals fail to translate into appropriate spin-dependent energetics.

</details>

## Materials science

### [Electronic origins of Brillouin-zone sampling effects on potential-energy surfaces of defects in solids](https://arxiv.org/abs/2612.06242)
*Shanshan Wang, Junjie Zhou, Menglin Huang et al.* · `cond-mat.mtrl-sci` · arXiv:2612.06242v1 · relevance 0.14

- **In one sentence**: Shows that sampling only the Brillouin-zone center (Γ-only) in supercell defect calculations can misrepresent potential-energy surfaces and electronic occupations of defects in solids, via two mechanisms identified with a k-resolved two-state Hamiltonian, illustrated for electron capture at the Se vacancy in Sb2Se3 and the neutral N vacancy in GaN.
- **In plain words**: Computer simulations of defects in crystals (imperfect spots where an atom is missing or misplaced) depend on how the calculation samples the crystal's repeating electronic structure. This paper explains two ways that choice can change the results: it can alter how steeply the energy changes as atoms move, and it can change how many electrons sit in the defect state. The authors illustrate these effects in two specific materials, Sb2Se3 and GaN.
- **Why it matters**: Predicting how fast defects trap or release electrons depends on these energy landscapes, so a sampling choice that shifts the result by orders of magnitude matters for computational materials design. The text reports a capture coefficient difference of 3-4 orders of magnitude for Sb2Se3, but it does not say how broadly these effects apply across other materials or how they compare with experiment.
- **Background needed**: - Defect in a solid: a missing or swapped atom that can trap electrons and affect a material's electronic and optical behavior.
- Potential-energy surface (PES): how a system's energy changes as its atoms are displaced; its slope drives atomic motion.
- Supercell: a finite repeating block of the crystal used in simulations, with a net charge.
- Brillouin zone and k-points: the set of wave-direction samples used to represent a crystal's electron states; Γ is the single central point, and using more k-points gives a fuller picture.
- Conduction band: the range of energies where electrons can move freely through the crystal.
- Capture coefficient: a rate describing how readily a defect captures a carrier (electron).
- Ab initio molecular dynamics: simulations of atomic motion computed from quantum-mechanical electronic structure, with no fitted parameters. · level: research-level

<details><summary>Original abstract</summary>

First-principles calculations of defect dynamics in solids rely on accurate potential-energy surfaces (PESs) of defects away from equilibrium. Lattice displacements can change the relative energies of localized defect states and extended conduction-band (CB) states, making the electronic structure and PES sensitive to Brillouin-zone (BZ) sampling. Here, using a $k$-resolved two-state Hamiltonian, we identify two mechanisms underlying this sampling sensitivity. First, in the presence of finite coupling between the defect and CB states, lattice displacements that bring the defect level closer to the CB reduce the localization of the defect state and cause it to inherit the CB dispersion. This leads to substantial differences in the calculated PES even when the electronic occupations remain unchanged. In this regime, the widely used $\Gamma$-only sampling in regular defect calculations underestimates the gradient of the PES. We demonstrate this mechanism for electron capture at the selenium vacancy in Sb$_2$Se$_3$, where the underestimation of the PES by $\Gamma$-only sampling removes the intersection of the two PESs in the configuration-coordinate diagram, yielding a capture coefficient 3-4 orders of magnitude lower than that obtained using an off-center $k$-point. Second, in the weak-coupling regime, the defect level crosses the CB at different lattice configurations at different $k$ points. Different BZ samplings can thus lead to different electronic occupations despite the same nominal supercell charge. For the neutral nitrogen vacancy in GaN, we show that such occupation changes are accompanied by pronounced differences in the local lattice dynamics obtained from ab initio molecular dynamics simulations.

</details>

### [BerryCPT: A perturbation-theory code for the Berry curvature and orbital angular momentum of Bloch states in first-principles calculations](https://arxiv.org/abs/2612.06019)
*Andres F. Gomez-Bastidas, Peter Blaha, Oleg Rubel* · `cond-mat.mtrl-sci` · arXiv:2612.06019v1 · relevance 0.11

- **In one sentence**: BerryCPT is an open-source post-processing code that computes band- and k-resolved Berry curvature and orbital angular momentum of Bloch states from WIEN2k and VASP density functional theory calculations, using degenerate perturbation theory without Wannier functions.
- **In plain words**: This paper presents a software tool that takes the results of standard computer simulations of electron behavior in crystals and calculates two hidden quantities: the Berry curvature, which acts like an internal "twist" of electron wavefunctions, and the orbital angular momentum, a measure of how electrons circulate around atoms. The authors apply it to several materials, including topological insulators, a chiral semimetal and a monolayer of WSe2, and compare the results with measured circular dichroism signals from photoemission experiments. They report that orbital angular momentum is not a reliable stand-in for Berry curvature, and that a good fit to the band structure does not guarantee an accurate orbital angular momentum.
- **Why it matters**: Berry curvature and orbital angular momentum help explain topological and chiral electronic behavior, and the tool lets researchers compute them directly from first-principles calculations rather than through a fitted model. The text suggests the work sets limits on how far measured dichroism can be read as a direct measure of Berry curvature, though the broader impact beyond these examples is not assessed here.
- **Background needed**: - Density functional theory (DFT): a standard computer method for estimating electronic structure of materials.
- Bloch states: electron wavefunctions in a repeating crystal, labeled by momentum (k).
- Band structure: how electron energy depends on momentum; a "band inversion" is a key signature of topological insulators.
- Berry curvature: a geometric property of electron wavefunctions that shapes how electrons respond to fields and carries topological information.
- Orbital angular momentum: the circulating motion of electrons' orbitals around atoms.
- Circular dichroism (ARPES): difference in photoemission signal for left- versus right-circularly polarized light, used to probe chirality and these quantities.
- Wannier functions/interpolation: a localized-orbital model fitted to DFT bands, used to compute quantities on dense k-meshes.
- Chiral semimetal and enantiomers: materials whose crystal structure is mirror-image pairs; the two versions show opposite responses. · level: research-level

<details><summary>Original abstract</summary>

We present BerryCPT, an open-source post-processing code that computes the band- and $k$-resolved Berry curvature (BC) and orbital angular momentum (OAM) of Bloch states from WIEN2k and VASP density functional theory calculations. The WIEN2k implementation also allows computing of the spin BC and the spin-projected OAM. These quantities are evaluated within degenerate perturbation theory from the interband velocity matrix elements of the Bloch states, directly from the first-principles calculation and without constructing Wannier functions. As illustrative applications, the band-resolved spin BC locates the band inversion in the topological insulator Bi$_2$Se$_3$, while the total BC of the occupied states plays this role in the noncentrosymmetric topological insulator Sb$_2$TeSe$_2$. The computed OAM reproduces the sign pattern of the circular dichroism measured by angle-resolved photoemission spectroscopy for the WSe$_2$ monolayer and its reversal between the two enantiomers of the chiral semimetal CoSi. The spin-projected OAM of the kagome metal CoSn follows the momentum dependence of the measured spin-resolved circular dichroism. The OAM is not a universal proxy for the BC, and we quantify how far the two differ, which sets the limits of what the measured dichroism can tell about the BC. Wannier interpolation reproduces the BC, but a close fit to the first-principles band structure does not ensure an accurate OAM, since its intra-atomic part requires couplings to states far above the Wannier window.

</details>

## Soft matter and polymers

### [Flicker Spectroscopy of Soft Biopolymer Assemblies by Liquid Transmission Electron Microscopy](https://arxiv.org/abs/2612.05425)
*Nisha Pawar, Zahra Saeidikia, Juan Escudero Gonz\'alez et al.* · `cond-mat.soft` · arXiv:2612.05425v1 · relevance 0.08

- **In one sentence**: The paper couples liquid-phase transmission electron microscopy with Helfrich fluctuation analysis to measure bending rigidity of individual nanoscale soft assemblies (amyloid oligomers, polymer micelles) from their thermal shape fluctuations, benchmarked on liposomes.
- **In plain words**: Soft particles such as fat-bubble-like liposomes, protein clumps and polymer micelles are constantly jiggling from heat, and how they jiggle reveals how stiff or floppy they are. Until now this "flicker" measurement was limited to objects large enough for ordinary light microscopes to see. The authors used a liquid electron microscope to watch much smaller objects, 10 to 200 nanometres across, and measured their stiffness.
- **Why it matters**: It extends a established mechanical test to much smaller individual particles, which could help study disease-linked protein oligomers and drug-delivery carriers. The text reports that bending stiffness of amyloid-beta 42 oligomers rises with size while polymer micelles stay roughly constant, but the scope of these findings beyond the samples studied is not established here.
- **Background needed**: - Bending rigidity (kappa): the resistance of a thin membrane or sheet to bending, often measured in units of thermal energy (k_BT).
- Flicker spectroscopy: inferring stiffness by tracking the random thermal shape fluctuations of an object over time.
- Helfrich analysis: a theory describing how membrane shape fluctuations depend on bending rigidity and wavelength.
- Wavevector: how fine a shape ripple is; higher values mean shorter wavelengths. Optical microscopes are limited by light diffraction, so electron microscopy reaches finer detail.
- Liquid-phase TEM: electron microscopy performed on samples kept in a thin liquid layer rather than dried or frozen.
- Amyloid-beta, tau: proteins that aggregate into oligomers associated with Alzheimer's and related diseases.
- Liposomes, PEG-PLA micelles: synthetic lipid vesicles and self-assembled block-polymer particles used as model soft objects and drug carriers. · level: research-level

<details><summary>Original abstract</summary>

Flicker spectroscopy is a widely used approach to characterise the mechanical properties of soft biomolecular assemblies from their thermal shape fluctuations, but its application at the nanoscale has been limited by the spatial resolution of optical microscopy. Here, we couple Liquid-phase Transmission Electron Microscopy (LTEM) with Helfrich fluctuation analysis to extend flicker spectroscopy to individual assemblies in the 10-200 nm range. Access to wavevectors up to about 6 nm$^{-1}$, approximately 200-fold beyond the optical diffraction limit, enables direct extraction of bending rigidity $\kappa$ from short-wavelength shape fluctuations. After benchmarking the method against phosphatidylcholine liposomes ($\kappa \approx 10\,k_BT$), we investigated the mechanical properties of amyloidogenic oligomers (A$\beta$42, A$\beta$40, tau) and PEG-PLA polymer micelles. We found that the bending rigidity of A$\beta$42 oligomers increases with their size, whereas that of polymer micelles is largely size-independent. These results illustrate the potential of LTEM-based flicker spectroscopy to characterise the mechanical properties of individual nanoscale assemblies and their dependence on molecular composition, size and environment.

</details>

### [The Role of Confinement and Persistence on the Fluidization of Active Amorphous Solids](https://arxiv.org/abs/2612.05723)
*Shiv Prakash Mishra, Rituparno Mandal, Srikanth Sastry* · `cond-mat.soft` · arXiv:2612.05723v1 · relevance 0.07

- **In one sentence**: Computer simulations of a model active amorphous solid show how confinement size, shape, and the persistence time of self-propelled forces together control when the material starts to flow (fluidize).
- **In plain words**: The paper studies when a solid-like material made of self-driven particles begins to flow, using computer simulations. The researchers placed the material in different container shapes and sizes and varied how long each push of activity lasts. They report that for long push times, the activity needed to make it flow changes non-monotonically with container size and shape, and that the size at which flow is easiest follows a power law with persistence time.
- **Why it matters**: The work suggests that a container's size and shape can matter as much as the material's own properties for whether an active solid flows, which may be relevant to biological assemblies in confined spaces. The text does not establish specific biological applications, so the link is a suggestion rather than a demonstrated result.
- **Background needed**: - Amorphous solid: a disordered solid with no crystal lattice, such as glass or a dense granular pile.
- Fluidization: the transition from solid-like, jammed behavior to flowing behavior.
- Active forces: forces that the constituent particles generate themselves (for example, from metabolism), so energy is continuously injected.
- Persistence time: how long a particle keeps pushing in a single direction before its direction randomizes.
- Confinement: restricting the material inside a boundary, which can change its flow behavior, similar to how thin films or pores alter glass-like liquids.
- Power law with exponent: a relationship where one quantity scales as a fixed power of another; here, the optimal system size grows roughly as persistence time to the 0.6 power.
- Dynamical length scale: a characteristic size over which motions become correlated, which can grow near a jamming transition. · level: research-level

<details><summary>Original abstract</summary>

We investigate, through computer simulations, the fluidization of a model active amorphous solid in a range of confinement geometries, focusing on how confinement size, shape, and persistence time of active forces jointly govern fluidization. Whereas for small persistence times, fluidization is suppressed analogously to the glass transition in confined liquids, for large persistence times the active force required for fluidization becomes strikingly non-monotonic with system size, as well as the anisotropy of the confinement geometry, suggesting the emergence of a dynamical length scale that competes with the confinement size. The system size at which fluidization is most facile scales with persistence time as a power law with exponent ~ 0.6, at variance with expectations based on earlier work. These results highlight the role of confinement size and geometry in determining fluidization of active solids, with implications, e.g., for biological assemblies in confined spaces.

</details>

## AI for chemistry and materials

### [Fast Reaction Energetics and Pathway Ranking at Coupled-Cluster Accuracy](https://arxiv.org/abs/2612.05372)
*Xinyi Wu, Xiao Liu, Martin Head-Gordon et al.* · `cond-mat.mtrl-sci` · arXiv:2612.05372v1 · relevance 0.24

- **In one sentence**: PARC is an interatomic potential fine-tuned from the pretrained UMA model on CCSD(T)-F12a energies of 9,534 small gas-phase reactions, aiming to predict barriers and pathway rankings at coupled-cluster accuracy at much lower cost.
- **In plain words**: The paper tries to predict how fast chemical reactions run and which of several possible routes a reaction will take, both of which depend on tiny differences in energy. The most accurate standard method for these energies is far too slow to run on many reactions or large molecules. The authors trained a fast machine-learning model on highly accurate calculations for small reactions, and report that it ranks competing routes well and runs thousands of times faster than a common density-functional method.
- **Why it matters**: Reliable barrier and selectivity predictions could help chemists screen reactions computationally before running experiments. The reported comparisons (external barriers, solution-phase activation free energies, and one Diels-Alder endo fraction) are the paper's own, and their generality beyond the tested cases is not established by the text.
- **Background needed**: - Reaction barrier (transition-state energy): the energy hump a reaction must climb; small errors in it change predicted rates a lot.
- Pathway ranking / selectivity: which of several competing products forms preferentially.
- Coupled-cluster CCSD(T): a very accurate but computationally expensive quantum chemistry method, used here as the reference.
- Density functional theory (DFT): a cheaper quantum method that is less accurate for these energies; used here as the comparison.
- Interatomic potential / machine-learning potential: a fast learned model that estimates atomic energies and forces in place of a full quantum calculation.
- Fine-tuning: adapting a large pretrained model to a narrower dataset.
- kcal/mol: a unit of energy; 1 kcal/mol is about the scale of a modest change in reaction rate at room temperature.
- Diels-Alder endo fraction: the share of one stereochemical product among two possible ones. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

Predicting kinetics and selectivity across competing reaction pathways demands accurate relative transition-state energies, as small barrier errors can invert pathway ordering and shift rate constants by orders of magnitude. Coupled-cluster theory delivers the required accuracy, yet its steep computational cost prohibits routine evaluation across reaction networks and large organic molecules. Here we present PARC (Pathway Ranking at Coupled-Cluster Accuracy), an interatomic potential fine-tuned from the pretrained UMA model solely on CCSD(T)-F12a total energies of 9,534 small gas-phase reactions from the revisited RDB7 dataset. PARC predicts thermodynamically consistent forward barriers, backward barriers, and reaction energies, achieving mean absolute errors (MAEs) below 1 and 0.3 kcal/mol for barriers and reaction energies, respectively. For reactants excluded from training, PARC correctly ranks 97% of competing pathway pairs separated by 2-5 kcal/mol. Moreover, the signed barrier difference between pretrained UMA and PARC provides a reference-free diagnostic that identifies transition states with difficult electronic structure from geometries alone. Despite training exclusively on reactions with at most seven heavy atoms, PARC transfers to 224 external barriers with transition states of up to 63 atoms, outperforming {\omega}B97M-V/def2-TZVPD while running up to 5,900 times faster. Paired with published thermal and solvent corrections, PARC reproduces experimental solution-phase activation free energies with an MAE of 1.92 kcal/mol (vs 2.97-4.47 kcal/mol for four density functionals) and predicts an 81% Diels-Alder endo fraction (vs 51% for B3LYP), closely matching experiment (79%). PARC thus breaks the density-functional accuracy ceiling of foundation interatomic potentials, making coupled-cluster-level reaction kinetics and selectivity practical across realistic molecular scales.

</details>

### [GPCRproc: Predicting ligand-dependent activation transition-state structures of G-Protein-Coupled-Receptors](https://arxiv.org/abs/2612.05361)
*Jianyu Yang, Yuzhe Zhou, Rujuan Ti et al.* · `cs.LG` · arXiv:2612.05361v1 · relevance 0.24

- **In one sentence**: GPCRproc is a proof-of-concept pipeline that pairs pre-trained generative models with a small set of reference transition-state structures from path simulations to generate and rank candidate activation transition states for ligand-bound GPCRs, tested on S1PR1.
- **In plain words**: Proteins switch between shapes, and the brief, unstable in-between shapes they pass through during the switch are hard to observe or predict. This paper proposes a method that uses AI models to generate possible in-between shapes for G-protein-coupled receptors, a large family of drug targets, and then ranks them using a small set of reference examples. On the S1PR1 receptor, the best of the top 5 candidates came within about 4 Å (heavy-atom RMSD, a measure of how far atoms sit from the reference structure) of the reference, for both training and separate test cases.
- **Why it matters**: Transition states control how fast a drug-target interaction switches on, so better predictions could eventually help drug design, though the text itself frames this only as an early proof of concept. The reported error of about 4 Å is fairly large, and the training set is very small (22 path simulations), so the practical value is still unclear.
- **Background needed**: - Proteins change shape; stable states are the resting shapes, and transition states are the brief, unstable shapes between them.
- G-protein-coupled receptors (GPCRs) are cell-surface proteins that many drugs target; S1PR1 is one example.
- Ligand: a small molecule that binds to a protein and can switch its activity.
- Generative models: AI models that produce new structures resembling those they were trained on.
- Molecular dynamics and path-searching: computer simulations that trace how a molecule moves between states; they are expensive, which is why reference data is scarce.
- RMSD (root-mean-square deviation): an average distance between matched atoms of two structures; lower means more similar. · level: research-level
- Matched keywords: molecular, protein

<details><summary>Original abstract</summary>

Biomolecular function depends on how rapidly they interconvert among the stable states during their interactions with other molecules, whose underlying mechanism is encoded in transition-state (TS) structures of the molecular complexes. Yet due to the intrinsic instability, scarce population and therefore little supply of TS structures for training, structure prediction has been forced to focus only on the stable states. Here we introduce GPCRproc, which combines small-scale transition-state references with pre-trained generative models to generate and prioritize candidate transition-state complexes for ligand-dependent activation of G-Protein-Coupled-Receptors - the largest drug target superfamily. Pre-trained models are first used to generate an ensemble of transition-state-like backbone conformation. These backbones are then classified by tens of reference transition-state structures obtained from automated path searching and atomistic molecular dynamics simulations. Based on the same reference training data, ligand-conditioned selection is further performed to identify transition-state candidates using a reference-defined pocket setting and all-atom reconstruction. We show that, for the S1PR1 receptor, the best among top 5 candidate from our ranker trained on a small set with 22 path simulation data reached reasonable agreement with reference data: heavy atom RMSD to ground truth transition-state structures are 3.985 $\mathring{\mathrm{A}}$ and 4.028 $\mathring{\mathrm{A}}$ respectively for the training set and an independent testing set. Given the steady advancements in hardware and algorithms that will keep boosting the supply throughput of kinetic simulation data, this proof-of-concept warrants a promising path towards accurate and efficient predictions of transition-state structures for industrial applications.

</details>

## Biochemistry

### [A CHIP-CHMP2B E3 ligase complex ubiquitinates CHMP4B and regulates endo-lysosomal morphology](https://www.biorxiv.org/content/10.64898/2026.12.02.770527v1)
*Rodriguez, R.; Tremolet de Villers, J.-Y.; Wallace, G. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.02.770527 v1 · relevance 0.06

- **In one sentence**: A proximity-labeling screen shows that the E3 ligase CHIP recruits the C-terminal-aspartate-binding protein CHMP2B as a substrate adaptor to ubiquitinate CHMP4B, and that disease mutations in either protein disrupt this complex and correlate with aberrant endo-lysosomes.
- **In plain words**: Cells use small tags called ubiquitin to mark proteins for recycling or disposal, and an enzyme called CHIP does much of this tagging. This paper finds that CHIP works with a partner protein, CHMP2B, which helps steer it to a third protein, CHMP4B. When the genes for either CHIP or CHMP2B carry mutations linked to a spinocerebellar ataxia and to frontotemporal dementia/ALS, this pairing breaks down, and the cell's endo-lysosome compartments look abnormal.
- **Why it matters**: It widens the known job of CHIP beyond helping chaperone-bound misfolded proteins, and it links two inherited neurodegenerative diseases to a shared trafficking defect. The text does not show whether this mechanism drives disease in patients, so the link to SCA48 and FTD/ALS remains a correlation in the study's experiments.
- **Background needed**: - E3 ligase: an enzyme that attaches ubiquitin tags to specific target proteins, marking them for fate decisions such as degradation.
- CHIP: a quality-control E3 ligase that counters aging and neurodegeneration; it normally binds the C-terminal aspartate (last amino acid) of chaperone proteins.
- TPR domain: a protein-binding module on CHIP that recognizes the C-terminal ends of partner proteins.
- CAspR protein: a protein whose C-terminal aspartate can bind the CHIP TPR domain.
- ESCRT-III: a machinery of protein subunits (including CHMP2B and CHMP4B) that reshapes membranes, used in endosomal sorting and membrane repair.
- Endo-lysosome: a membrane-bound compartment in the cell that sorts and breaks down material taken in from outside or recycled inside.
- Proximity labeling: a method that tags proteins lying close to a chosen "bait" protein, revealing likely partners.
- SCA48 and FTD/ALS: a hereditary ataxia and a neurodegenerative disease affecting the brain and motor neurons, respectively. · level: research-level

<details><summary>Original abstract</summary>

CHIP is a key E3 ligase that counters aging and neurodegeneration. Canonically, CHIP functions by binding the C-terminal aspartate of chaperones and ubiquitinating chaperone-bound misfolded proteins targeting them for degradation. Other proteins also bind the CHIP TPR domain, but their roles are unclear. Using a proximity-labeling screen, we find that CHIP binds additional C-terminal aspartate residue (CAspR) proteins and show that one, CHMP2B, functions as a substrate adaptor. CHMP2B binds the CHIP TPR domain, and the CHIP-CHMP2B complex ubiquitinates CHMP4B. Mutations in CHMP2B that cause FTD/ALS and mutations in CHIP that cause SCA48 disrupt the CHIP-CHMP2B complex and impair CHMP4B ubiquitination, correlating with the accumulation of aberrant endo-lysosomes. Restoring the targeting of FTD/ALS-mutant CHMP2B to CHIP restores CHMP4B ubiquitination and ameliorates these endo-lysosomal defects. Together, our studies identify CHIP as the catalytic component of a multi-subunit E3 ligase that uses the CAspR protein CHMP2B as a substrate adaptor to ubiquitinate CHMP4B and regulate ESCRT-III function, and provide insight into how CHIP and CHMP2B mutations contribute to SCA48 and FTD/ALS.

</details>

### [IHO1 stimulates meiotic recombination initiation by SPO11-TOP6BL complexes](https://www.biorxiv.org/content/10.64898/2026.12.02.770630v1)
*Zheng, L.; Li, T.; Wang, Y. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.02.770630 v1 · relevance 0.05

- **In one sentence**: Biochemical study showing that purified mouse IHO1 stimulates DNA cleavage by SPO11-TOP6BL complexes in vitro via TOP6BL-dependent interactions that promote the catalytically competent SPO11 dimer, plus cryo-EM structures of SPO11-TOP6BL bound to DNA.
- **In plain words**: During the formation of sperm and eggs, cells deliberately cut their own DNA so that chromosomes can swap pieces. This paper looks at the protein SPO11, which makes these cuts, and at a partner called IHO1 whose job was not well understood. Using purified proteins in a test tube, the authors found that IHO1 speeds up SPO11's cutting, and that a second partner, TOP6BL, both helps IHO1 do this and makes SPO11 hold onto DNA more tightly. They also report 3D structural snapshots of the complex sitting on DNA.
- **Why it matters**: It explains how the cell's DNA-cutting machinery is assembled and kept under control, which matters for understanding fertility and chromosome errors in eggs and sperm. The text itself does not go further into disease links, so any clinical relevance is not established here.
- **Background needed**: - Meiotic recombination: a special cell division in germ cells (sperm and egg precursors) where paired chromosomes exchange segments, which shuffles genes and ensures proper chromosome separation.
- Double-strand break (DSB): a cut through both strands of the DNA helix; SPO11 creates these deliberately to start recombination.
- SPO11 is related to topoisomerases, enzymes that cut and rejoin DNA to relieve tangles; it works as a dimer (a pair of copies), and TOP6BL is a related partner protein.
- IHO1 is a conserved protein that is essential for SPO11 to act in vivo; its biochemical role was previously unclear.
- In vitro means in a test tube with purified components; cryo-EM is electron microscopy of frozen samples used to determine 3D molecular structures. · level: research-level

<details><summary>Original abstract</summary>

Meiotic recombination is initiated by SPO11, which generates DNA double-strand breaks (DSBs) via a topoisomerase-like mechanism that requires SPO11 dimerization and the support of multiple accessory proteins in vivo. Among these supports, IHO1 (Interactor of HORMAD1) is a conserved, essential SPO11 partner whose biochemical functions have remained obscure. Here we report that purified full-length mouse IHO1 stimulates DNA cleavage by SPO11-TOP6BL complexes in vitro. Multiple lines of evidence indicate that stimulation occurs through direct, TOP6BL-dependent physical interactions that promote formation of the catalytically competent SPO11 dimer, rather than by enhancing the intrinsic activity of pre-formed dimers. We further show that TOP6BL has two distinct biochemical roles: it enables IHO1-dependent stimulation, and it independently enhances SPO11 affinity for DNA, thereby enforcing a kinetic DNA-binding trap that restrains SPO11 activity in the absence of other accessory factors. We also present cryo-EM structures of mammalian SPO11-TOP6BL bound to DNA, providing a detailed blueprint of SPO11-DNA interactions. These findings illuminate the mechanistic framework behind assembly and control of the meiotic DSB-forming machinery.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [Single-cell analysis reveals multidimensional fidelity across human cardiac organoid models](https://www.biorxiv.org/content/10.64898/2026.11.29.770044v1)
*Fredericks, A.; Zyner, K.; Long, S. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.29.770044 v1 · relevance 0.10

- **In one sentence**: A systematic re-analysis of published single-cell and single-nucleus transcriptomic datasets from human cardiac organoids, benchmarked against in vivo heart references, assessing cell composition, maturity, identity, adult-heart assignment, and ventricular versus atrial chamber identity.
- **In plain words**: Scientists grow small three-dimensional clusters of heart cells in the lab, called cardiac organoids, to study human heart biology and disease. This paper compares many published versions of these models against real heart cell data to see how closely each one resembles a human heart. The authors found that heart muscle cells are fairly well represented and relatively mature, while several other heart cell types lag behind, and that the models often make ventricle-type muscle cells when atrial-type cells would be expected.
- **Why it matters**: Organoid models are increasingly used in place of animal or tissue studies, so knowing where each protocol falls short helps researchers choose the right model. The paper's framing, that fidelity has several separate dimensions rather than one overall score, may guide how future protocols are judged and improved; the text does not show how directly this will change practice.
- **Background needed**: - Organoid: a small lab-grown tissue made from stem cells that mimics some features of an organ.
- Single-cell / single-nucleus transcriptomics: methods that measure which genes are active in each individual cell, giving a "fingerprint" of cell type and state.
- Maturity: how far a cell has developed toward the adult form; lab-grown cells are often more like fetal cells.
- Cardiomyocyte: a heart muscle cell that makes the heart beat.
- Ventricle vs atrium: the heart's main pumping chamber versus its upper chambers; they have distinct cell identities.
- Adult-heart assignment: checking whether a lab cell matches any known adult heart cell type. · level: research-level

<details><summary>Original abstract</summary>

Human cardiac organoids (hCOs) are increasingly used to model human cardiac biology and disease, yet how faithfully different protocols reproduce the cellular properties of the human heart remains unclear. We systematically evaluated published single-cell and single-nucleus transcriptomic datasets against in vivo heart references to compare cellular composition, maturity, transcriptional identity, adult-heart assignment, and cardiomyocyte chamber identity across models. Cardiomyocytes were consistently represented and were among the more mature organoid-derived populations, whereas several non-cardiomyocyte populations remained substantially less mature. Cell identity varied across cell types and protocols and was largely uncoupled from maturity within individual cell types. Adult-heart-unassigned cells included fetal cardiac-compatible, extra-cardiac, and unresolved populations, while cardiomyocytes showed a recurring ventricular bias in models lacking explicit atrial patterning. Together, these findings demonstrate that hCO fidelity is multidimensional, with distinct limitations across cardiac cell populations and biological properties that should inform model selection and optimisation.

</details>

### [MetaClock unifies epigenetic aging clocks for improved prediction of chronological and biological age](https://www.biorxiv.org/content/10.64898/2026.12.01.770688v1)
*Cheng, Y.; Sun, E.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.01.770688 v1 · relevance 0.10

- **In one sentence**: MetaClock is an ensemble meta-learning framework that combines many published DNA-methylation-based epigenetic aging clocks to improve prediction of chronological and physiological age, with claimed gains in generalization to new array platforms, tissues, and species.
- **In plain words**: Researchers built a tool that takes the predictions from many existing "epigenetic clocks," which estimate a person's age from chemical marks on their DNA, and combines them into one estimate. The abstract says this combined estimate agrees more consistently across methods, works better when data are scarce (new measurement platforms, less-studied tissues, or other species), and predicts mortality and disease-related accelerated aging better than individual clocks. The text also mentions applying it at large scale to look for exposures and interventions with possible effects on aging, but gives no details of those findings here.
- **Why it matters**: Different aging clocks often give conflicting answers, so a method that reconciles them could make aging biomarkers more reliable for research and possibly for health studies. Its practical value depends on the benchmark results, which the abstract summarizes but does not show in detail.
- **Background needed**: - DNA methylation: chemical tags on DNA that change with age and can be measured on microarrays.
- Epigenetic aging clock: a machine learning model that maps methylation patterns to an age estimate.
- Chronological age is the actual years lived; biological (physiological) age reflects health and body condition.
- Ensemble / meta-learning: combining several models' predictions into one, often to improve accuracy and stability.
- Generalization: how well a model works on data unlike what it was trained on, such as new tissues or species.
- Mortality prediction and accelerated aging are standard ways to test whether an age estimate is biologically meaningful. · level: research-level

<details><summary>Original abstract</summary>

Aging is a complex and multi-factorial process, making it challenging to reliably measure and track. Epigenetic aging clocks, which are machine learning models trained on DNA methylation features to predict chronological or biological age, have become an increasingly popular approach for developing biomarkers of aging. Over the past decade, many independent epigenetic aging clocks have been proposed and evaluated in both biomedical and biological contexts. However, since different epigenetic aging clocks can often produce very different and even contradictory outputs, there is a need for robust frameworks to integrate outputs from multiple different epigenetic aging clocks. Here we introduce MetaClock, an ensemble meta-learning framework that unifies a large compendium of state-of-the-art epigenetic aging clocks to achieve improved prediction of both chronological age and functionally meaningful physiological age with enhanced consistency and interpretability. We further show that MetaClock provides substantial improvements for generalization of epigenetic aging clocks to new contexts, particularly in settings where existing data are scarce such as for new DNA methylation array platforms, less profiled tissue types, or understudied biological species. MetaClock is also more predictive of mortality and better reflects accelerated aging in age-associated disease conditions. Finally, large-scale application of MetaClock reveals interventions and exposures with putative effects on human aging in different contexts. MetaClock presents a lightweight but highly generalizable machine learning framework that can serve to elevate the accuracy and reliability of aging clocks and accelerate biomedical and biological advances in aging research.

</details>

## Neuroscience

### [Arousal-associated astrocytic signaling regulates entorhinal coding and spatial learning](https://www.biorxiv.org/content/10.64898/2026.12.01.770617v1)
*Zhang, K.; Ma, Y.; Nguyen, M.-Q. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.01.770617 v1 · relevance 0.06

- **In one sentence**: In mouse medial entorhinal cortex, astrocytic calcium activity tracks arousal rather than spatial information, and disrupting it impairs neuronal speed coding, experience-dependent refinement of spatial representations, and spatial learning.
- **In plain words**: Star-shaped support cells in the brain, called astrocytes, were studied in a region that helps animals keep track of where they are. The authors found that these cells' electrical-style chemical signals (calcium activity) rise and fall with how alert the animal is, not with where it is or what it has experienced. When they blocked this astrocyte signaling, the animals' brain cells were worse at adjusting to running speed, sharpening their spatial maps with experience, and learning spatial tasks.
- **Why it matters**: It suggests that non-neuron cells may help set how the brain's navigation circuits respond to arousal, a link that is not usually part of models of spatial memory. The text does not show how far these findings extend beyond this brain region or to other species, so that remains open.
- **Background needed**: - Astrocytes: non-neuronal brain cells that surround and support neurons; they can sense and modulate neural activity.
- Calcium signaling: changes in calcium levels inside cells, used here as a readout of astrocyte activity.
- Medial entorhinal cortex (MEC): a brain region that feeds spatial information into the hippocampus; it contains grid cells that map position.
- Arousal: general state of alertness or activation, often tied to movement and running.
- Speed modulation: how neuron firing changes with the animal's running speed.
- Representation refinement: how neural maps of an environment become more precise with repeated exposure. · level: research-level

<details><summary>Original abstract</summary>

Astrocytes actively regulate neural circuits, yet their role in the medial entorhinal cortex (MEC), a key region supporting spatial memory, remains unclear. We show that MEC astrocytic calcium activity is coupled to arousal rather than spatial information or experience, while local excitatory activity shapes its temporal dynamics. Disrupting astrocytic calcium signaling impairs neuronal speed modulation, experience-dependent representation refinement, and spatial learning, implicating arousal-associated astrocytic signaling in regulating MEC circuit function.

</details>

### [Advancing neuroprosthetic speech decoding from electrocorticographic recordings](https://www.biorxiv.org/content/10.64898/2026.11.30.770354v1)
*Morozova, E.; Li, Z.; Kumar, A. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.30.770354 v1 · relevance 0.06

- **In one sentence**: Offline study showing that an improved ECoG-based speech decoder (wider frequency range, conformer layers, and LLM-based sentence selection) reduces word error rate about five-fold versus the prior study on one clinical-trial participant with brainstem stroke.
- **In plain words**: This paper is about devices that read brain signals to help people who cannot speak or move communicate. The researchers reanalyzed recordings from one paralyzed volunteer and changed how the signals were processed and decoded into text. The result was a median word error rate of 5.0% over a vocabulary of more than 1,000 words, at about 82 words per minute, which the authors say is far better than earlier work with the same kind of recordings.
- **Why it matters**: It suggests that more information about speech may be present in brain-surface recordings than earlier methods extracted, which bears on whether this recording approach is clinically viable. The evidence is limited to offline analysis of a single participant's previously recorded data, so it does not yet show how the system performs in real-time use or in other people.
- **Background needed**: - ECoG (electrocorticography): electrodes placed on the surface of the brain, under the skull, recording electrical activity.
- Speech neuroprosthesis: a brain-computer interface that turns neural activity into speech or text.
- High-gamma band: a range of fast brain-signal oscillations (here 70-150 Hz); the paper extends analysis up to 300 Hz.
- Word error rate: the share of words decoded incorrectly; lower is better.
- Phonemes: the basic speech sounds that words are built from.
- Conformer layers: a neural-network component that combines local and long-range patterns in sequential data.
- Large language model (LLM): a text-prediction model used here to pick the most likely sentence from candidate decodings.
- Offline analysis: results computed on saved data, not live with the participant. · level: research-level

<details><summary>Original abstract</summary>

Speech neuroprostheses have the potential to restore naturalistic communication for individuals living with severe disabilities by decoding brain activity into speech or text. Despite the use of electrocorticographic (ECoG) recordings for initial proof-of-concept demonstrations, the upper bound on speech-neuroprosthetic performance attainable with ECoG signals has remained relatively underexplored. Here, we describe an improved framework for decoding text from ECoG signals at significantly higher performance levels than prior approaches, using previously recorded data from a clinical-trial participant with severe limb and vocal paralysis due to brainstem stroke. We show that performance improvements are attributed to three key modifications to the decoding framework: 1) extending beyond canonical high-gamma range (70-150 Hz) during feature preprocessing to include spectral content up to 300 Hz, 2) using conformer layers to jointly capture local and long-range temporal patterns in the data, and 3) fine-tuning a large language model (LLM) to determine the most likely sentence given the decoded greedy phoneme sequence and decoded sentence candidates from an ensemble of conformer-based decoders. In offline analyses with the new framework, we achieve a median word error rate of 5.0% (a five-fold reduction in error relative to the prior study), with an average decoding rate of 82 words per minute and a vocabulary of over 1000 words. Notably, these improvements were entirely algorithmic and did not arise from the inclusion of any new data. Overall, this work demonstrates that improved feature engineering and modern machine learning approaches can unlock additional information present in ECoG signals, suggesting that the upper bound of speech decoding from ECoG has not yet been observed and further illustrating the clinical viability of ECoG for high-performance speech-neuroprosthetic applications.

</details>

## Genetics and genomics

### [CARVE: State-Aware Single-Cell eQTL Mapping Guides Cell-Type Resolution in the Human Prefrontal Cortex](https://www.biorxiv.org/content/10.64898/2026.11.30.770350v1)
*Chu, Z.; Song, Y.; Gerstein, M.* · `genomics` · bioRxiv doi:10.64898/2026.11.30.770350 v1 · relevance 0.09

- **In one sentence**: CARVE is a Poisson mixed-effects framework for mapping expression quantitative trait loci (eQTLs) directly at single-cell resolution in adult human prefrontal cortex, with state-aware genotype-by-state interactions and a framework for choosing cell-type resolution.
- **In plain words**: The paper asks how finely we should slice brain cells into types when searching for genetic variants that switch genes up or down. The authors built a method, CARVE, that analyzes each cell individually rather than averaging cells into clusters first. Across 21 cell types in the prefrontal cortex, they report it found 27.3% more gene-linked variants than the standard averaged approach and tied some variants to brain disease risk regions that the older approach missed.
- **Why it matters**: Many brain disease studies link genetic risk regions to genes, but the answer depends on which cell type is examined; this work offers a way to make that choice more systematically. The reported gains are from the authors' own comparisons, and the text does not show how the findings hold up in other tissues or datasets.
- **Background needed**: - Gene expression: how strongly a gene is turned on in a cell.
- eQTL (expression quantitative trait locus): a genetic variant that is associated with how much a nearby gene is expressed.
- Single-cell sequencing: measuring gene activity in individual cells instead of in mixed tissue samples.
- Pseudobulk: summing or averaging cells within a predefined cluster before analysis, which loses detail and power when cells are few.
- GWAS (genome-wide association study): large studies that find genetic regions linked to diseases such as Alzheimer's, schizophrenia, and bipolar disorder.
- Poisson mixed-effects model: a statistical model for count data (such as molecule counts per cell) that accounts for repeated measures from the same donor.
- Cell state: a position along a continuous gradient of cell identity, rather than a sharp category. · level: research-level

<details><summary>Original abstract</summary>

Expression quantitative trait locus (eQTL) mapping provides critical insights into the genetic architecture of transcriptional regulation, yet extending it to single-cell genomics remains challenging. Conventional pseudobulk analyses aggregate cells into predefined clusters, which sacrifices statistical power in sparsely sampled populations and obscures regulatory variation along continuous cellular axes. This limitation is particularly acute in the human prefrontal cortex (PFC), where major populations such as intratelencephalic (IT) excitatory neurons and Pvalb-Sst interneurons form continuous biological gradients rather than sharp categories. These gradients raise a fundamental question: at what cell-type resolution should genetic regulation be mapped, and when should related cell types be merged or separated? Here, we present CARVE (Cell-state-Aware Regulatory Variant-Expression mapping), a scalable Poisson mixed-effects framework that models eQTLs directly at true single-cell resolution and uses batched score testing for rapid cis-variant screening. Across 21 adult human PFC cell types, CARVE detected 27.3% more eGenes than matched pseudobulk mapping, proved substantially more resilient to cellular undersampling, and uncovered 14 additional disease loci and 25 newly prioritized genes missed by pseudobulk across Alzheimer's disease, schizophrenia, and bipolar disorder GWAS. Incorporating genotype-by-state interactions, CARVE further resolved dynamic regulatory variation across and within neuronal subclasses, including intra-subclass gradients in L2/3 IT neurons, and revealed a synaptic regulatory program dynamically regulated during oligodendrocyte maturation. Leveraging these state-aware estimates, we establish a quantitative framework integrating cross-cell-type effect concordance, state dependence, and cellular sampling to guide cell-type resolution decisions, determining whether pooling boosts discovery or attenuates cell-type-specific signals. Together, CARVE not only advances single-cell eQTL discovery across discrete types and continuous states, but also introduces a regulatory-genetics perspective for carving optimal cell-type resolution in complex tissues.

</details>

### [Breeding value theory with genetically differentiated mate pools and imprinting](https://www.biorxiv.org/content/10.64898/2026.11.23.767970v1)
*Lopez-Carbonell, D.; Varona, L.; Gaynor, R. C. et al.* · `genetics` · bioRxiv doi:10.64898/2026.11.23.767970 v1 · relevance 0.08

- **In one sentence**: A theoretical review and extension of one-locus breeding value theory that separates additive genetic value, breeding value, and general combining ability when female and male mate pools differ in allele frequency and when imprinting (parent-of-origin effects) is present, illustrated with a simulation and Rubia Gallega cattle data.
- **In plain words**: Animal breeders often pick parents to produce the next generation and want to know how good each parent is at passing on useful genetic traits. This paper looks at how that "breeding value" should be defined when the group of mothers and the group of fathers have different gene variants, and when a gene behaves differently depending on which parent it came from. The authors work through the math for a single gene, check it with a simple example and a larger simulation, and show with cattle data that the female and male groups can indeed differ in gene variant frequency.
- **Why it matters**: Breeding programs use these genetic merit estimates to decide which animals to mate, so a clearer definition affects those choices. The text does not show the direct practical impact on any specific program, so the relevance beyond the cattle example is for the reader to judge.
- **Background needed**: - Allele: one of several versions of a gene; allele frequency is how common a version is in a group.
- Additive genetic value: the part of a trait's genetic effect that adds up across gene copies.
- Dominance: when the effect of one gene copy masks the other in a pair.
- Imprinting: a gene's effect depends on whether it was inherited from the mother or father.
- Hardy-Weinberg: the expected pattern of gene pair combinations in a large, random-mating population with no selection.
- Breeding value: an estimate of how well a parent's genes will do in its offspring, here defined via regression of progeny value on parental gene dose.
- General combining ability: a related measure of a parent's average contribution when crossed with others.
- Price equation: a standard formula that splits the change in a population's average trait under selection into parts.
- Regression slope: how much one quantity changes on average per unit change in another. · level: research-level

<details><summary>Original abstract</summary>

Breeding value is commonly identified with additive genetic value. These measures of genetic merit are equivalent when the reference population and mate pools share the same allele frequency, and there are no parent-of-origin effects. In breeding programs, however, female and male mate pools can differ in allele frequency, and imprinting can affect the expected genetic value of their progeny. We review the standard one-locus model with additive and dominance effects under genetically undifferentiated and differentiated mate pools, and repeat the analysis with imprinting effects. We distinguish additive genetic value, defined by the within-generation regression of genetic value on allele dosage, from breeding value, defined by the regression of expected progeny genetic value on parental allele dosage. Under this definition, breeding value is twice the slope of between-generation regression multiplied by centered parental allele dosage. The Price equation connects these breeding-value expressions to the change in mean genetic value under selection. Under Hardy-Weinberg genotype frequencies, with undifferentiated mate pools and no imprinting, the two additive genetic and breeding values coincide. They can differ with dominance and differentiated mate pools, or with imprinting. We show that in these models, general combining ability equals one-half of breeding value when both are defined for the same mate population and relative to the same mean progeny value. We illustrate these relationships with a one-locus example and use a multi-locus simulation to examine allele frequency differences under antagonistic and synergistic selection. An analysis of Rubia Gallega cattle data shows that allele frequency can differ between female and male reproductive groups, highlighting the relevance of the nuanced definition of breeding value in breeding programs. This work clarifies how the choice of reference population, mate pool, and parental role affects the interpretation of genetic merit in selective breeding.

</details>

## Cell and molecular biology

### [Ribosomal protein genes reinforce their own transcription through their nascent RNA](https://www.biorxiv.org/content/10.64898/2026.12.01.770449v1)
*Sabath, K.; Vojtek, M.; Nemcko, F. et al.* · `molecular biology` · bioRxiv doi:10.64898/2026.12.01.770449 v1 · relevance 0.09

- **In one sentence**: PPRC1 is identified as a coactivator that binds nascent 5' TOP RNA together with the cap-binding complex (CBC) to drive transcription of mammalian ribosomal protein genes, with a 2.6 Å cryo-EM structure of the complex and links to HCFC1 and KAT2A.
- **In plain words**: Cells must make large amounts of ribosomes, the protein-making machines, and the genes for their parts share a special start sequence. This paper finds a protein called PPRC1 that reads the first RNA letters made from these genes and helps switch the genes on more strongly. The authors show this by genetic screening, genome-wide binding maps, a detailed 3D structure, and tests in which changing the first letter stops PPRC1 from being needed.
- **Why it matters**: It suggests that the sequence known for controlling how ribosomal protein mRNAs are translated in the cytoplasm also acts in the nucleus to boost its own gene's transcription, a feedback loop that may matter for cell growth. The text also links PPRC1 to cancer through a related preprint, but the summary gives no detail on that link, so its relevance there is uncertain.
- **Background needed**: - Genes are copied into RNA by a enzyme called RNA polymerase; the start site and the nearby sequence help set how strongly a gene is turned on.
- TCT promoters: gene start regions where transcription begins with a cytosine (C) followed by pyrimidines (C or U/T).
- 5' TOP tract: the run of pyrimidines at the very start of an mRNA; it is known to control whether the message is translated into protein in the cytoplasm.
- Nascent RNA: the RNA being made right now, still attached to the gene, before it is finished and exported.
- Cap-binding complex (CBC): proteins that bind the chemical cap at the front end of new RNA molecules.
- Coactivator: a protein that helps other factors switch a gene on, without binding DNA by itself in a simple way.
- Cryo-EM structure: a 3D atomic model made by freezing molecules and imaging them with electron microscopy; 2.6 Å means very fine detail.
- Degron screen: a method that rapidly destroys a target protein to see which genes depend on it.
- HCFC1 and KAT2A: partner proteins involved in gene regulation; KAT2A is an acetyltransferase that modifies chromatin. · level: research-level

<details><summary>Original abstract</summary>

Ribosomal protein genes are driven by TCT promoters, where transcription initiates with a cytosine followed by pyrimidines. These nucleotides also form the characteristic 5' terminal oligopyrimidine (5' TOP) tract of the mRNA, long studied for its role in translation control. Nevertheless, how TCT promoters are specifically regulated has remained unclear. Here, we identify PPRC1 as a coactivator that recognizes nascent 5' TOP mRNA alongside the nuclear cap-binding complex (CBC) to activate transcription of ribosomal protein genes in mammals. A degron-based genetic screen establishes PPRC1 as required for TCT-driven expression, and PPRC1 is enriched at TCT promoters genome-wide, dependent on nascent RNA. A 2.6 [A] cryo-EM structure of the C-terminal region of PPRC1 bound to CBC and 5' TOP RNA reveals contacts with both CBC subunits and base-specific recognition of the initiating +1 cytosine and of positions +3 and +4. Distinct PPRC1 domains engage HCFC1 and the ATAC acetyltransferase subunit KAT2A to stimulate transcription. Replacing the promoter's initiating cytosine with adenine abolishes PPRC1 dependence and suppresses ribosomal protein gene expression, and mutating PPRC1's 5' TOP-recognition interfaces impairs cell growth. The 5' TOP element therefore acts twice on its own genes: in the cytoplasm, it controls translation, and in the nucleus, it reinforces cis-acting transcription at TCT promoters. See also the preprint Sur et al., bioRxiv 2026 by the Taipale group for PPRC1's role in cancer.

</details>

### [RNase κ-dependent piRNA biogenesis connects transposable element regulation to EMT during neural crest to melanocyte progression](https://www.biorxiv.org/content/10.64898/2026.12.03.771032v1)
*Rengaraju, J.; Aswin, K.; Nasreen, A. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.03.771032 v1 · relevance 0.09

- **In one sentence**: In zebrafish and human iPSC-derived melanocyte models, loss of the RNase K enzyme impairs neural crest migration and melanocyte maturation, alters the piRNA repertoire, and shifts transposable element and EMT-associated gene expression.
- **In plain words**: Neural crest cells are embryonic cells that migrate through the body and become many tissues, including the pigment-making melanocytes. This study looks at an enzyme called RNase K, which was picked out from single-cell gene data in zebrafish, and finds that without it, melanocyte development is impaired and cells stay stuck in a half-changed, partly epithelial and partly mobile state. The authors also report that RNase K changes a class of small RNAs called piRNAs, which are linked to controlling mobile, repetitive DNA elements.
- **Why it matters**: It proposes a link between small RNA control of repetitive DNA and the cell-shape change (EMT) that lets neural crest cells move and specialise, which may matter for developmental biology and pigment-cell disorders. The text does not establish how general this mechanism is, and the abstract alone gives no detail on the size or strength of the effects.
- **Background needed**: - Neural crest cells: a migratory embryonic cell population that forms pigment cells, nerves and other tissues.
- Melanocytes: pigment-producing cells.
- EMT (epithelial-mesenchymal transition): a switch in which cells loosen their tight attachments and become able to move; "hybrid" means a partial, intermediate state.
- piRNAs (Piwi-interacting RNAs): short RNA molecules, best known for silencing transposable elements, which are mobile, repetitive DNA sequences.
- RNase K: an enzyme that cuts RNA; its precise role here is not described in the text.
- hiPSC: human induced pluripotent stem cells, adult cells reprogrammed to an embryonic-like state and then coaxed into specific cell types.
- Single-cell RNA sequencing: measuring gene activity in individual cells. · level: research-level

<details><summary>Original abstract</summary>

Neural crest cells (NCCs) undergo profound changes in cellular identity, epithelial mesenchymal properties, and migratory behaviour to form differentiated lineages, including melanocytes. RNase K emerged as a candidate regulator of melanocyte lineage specification, identified from zebrafish single-cell RNA-sequencing. Functional studies in zebrafish and human induced pluripotent stem cell (hiPSC) derived melanocyte differentiation models revealed that RNase K deficiency impairs melanocyte development and maturation. RNase K loss was associated with the persistence of epithelial and premigratory neural crest cell states exhibiting hybrid epithelial mesenchymal (EMT) characteristics, accompanied by impaired neural crest cell migration and reduced progression toward the melanocyte lineage. RNase K altered the piRNA (Piwi interacting RNA) repertoire, accompanied by regulation of transposable element (TE) expression and altered expression of EMT-associated genes located in the vicinity of TEs during hiPSC differentiation toward pigment progenitors. Thus our findings reveal an underappreciated role for somatic piRNAs in neural crest cells, linking transposable element regulation to the control of EMT-associated gene expression across vertebrate NCCs.

</details>

## Immunology and microbiology

### [Patient-specific antimicrobial tolerance and resistome diversity in pediatric dental biofilms](https://www.biorxiv.org/content/10.64898/2026.11.30.770414v1)
*Dias, L. M.; E Gonzalez, K.; Patel, A. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.11.30.770414 v1 · relevance 0.10

- **In one sentence**: Ex vivo supragingival biofilms from 28 healthy children were tested against five antimicrobials, showing patient-to-patient variation in antibiofilm tolerance and resistance-gene carriage that did not track clinical caries-risk category.
- **In plain words**: Tooth decay starts in the sticky bacterial film on teeth, called plaque. Dentists sort children into high or low caries-risk groups to guide preventive care, but this study asked whether that label reflects how a child's plaque responds to antimicrobial agents. Plaque samples from 28 healthy children were grown in the lab and exposed to five agents, and the researchers found that responses varied widely from child to child and did not line up with the risk label.
- **Why it matters**: The result suggests that a standard risk category may not predict how hard a child's plaque is to treat, which bears on how preventive dental care is planned. The text reports only one cohort of 28 donors ex vivo, so how far these findings apply to real mouths or to wider populations is not established.
- **Background needed**: - Dental plaque: a biofilm, a community of bacteria embedded in a sticky film on teeth.
- Caries (tooth decay): damage caused partly by acid-producing bacteria such as Streptococcus mutans.
- Caries-risk category: a clinical rating of how likely a child is to develop cavities.
- Ex vivo biofilm: a plaque community collected from a person and grown in the lab.
- Antimicrobials tested: sodium fluoride and chlorhexidine (used in dental care), plus tetracycline, vancomycin and erythromycin (antibiotics).
- Biofilm inhibitory concentration: the lowest drug dose that prevents the film from forming or clears it substantially.
- Resistome: the full set of antibiotic resistance genes in a microbial community; 16S rRNA sequencing identifies which bacteria are present.
- Bactericidal: kills bacteria, as opposed to only stopping growth or removing biomass. · level: research-level

<details><summary>Original abstract</summary>

Dental caries develops within complex supragingival plaque biofilms. Children are routinely assigned a clinical caries-risk category to guide preventive care, but whether that category reflects how their plaque communities respond to antimicrobial challenge remains unknown. Supragingival plaque samples from 28 systemically healthy pediatric donors were used to establish ex vivo biofilms and challenged with serial dilutions (2-1024 {micro}g/mL) of sodium fluoride (NaF), chlorhexidine (CHX), tetracycline, vancomycin, and erythromycin. Biofilm inhibitory concentrations (BIC) and cell viability (CFU/mL) were evaluated. Community composition was profiled by full-length 16S rRNA long-read sequencing, while 12 antimicrobial resistance genes (ARGs) were quantified by absolute qPCR. Responses of biofilms to these agents exhibited pronounced patient-to-patient heterogeneity uncoupled from clinical caries-risk status or age. CHX exhibited the highest antibiofilm potency (11/28 biofilms inhibited at 2-4 {micro}g/mL), whereas NaF (24/28) and erythromycin (18/28) frequently failed to achieve 50% biomass reduction. Biomass clearing correlated with bactericidal killing for CHX, vancomycin, and tetracycline but not for NaF, where biomass loss occurred without a corresponding loss of viability. Overall microbiome composition showed marked overlap between both high caries and low caries risk cohorts, despite enrichment of Streptococcus mutans and five other taxa in high-risk patients. The pediatric resistome was characterized by high carriage of tetM, ermB, and qacJ, but individual antibiotic-resistant gene presence did not predict functional biofilm tolerance. These findings demonstrate that conventional caries-risk classification does not reflect biofilm recalcitrance or genetic resistance profiles, underscoring the need for individualized, microbiome-informed strategies in pediatric dental care.

</details>

### [Gut Commensal Pathobionts Determine Colitis Response to Dietary Arginine](https://www.biorxiv.org/content/10.64898/2026.11.30.769182v1)
*Yan, C.; Dong, W.; Korwin-Mihavics, B. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.11.30.769182 v1 · relevance 0.09

- **In one sentence**: In mouse colitis models, a previously uncultivated gut bacterium (Clostridium muricolitidis) that carries the arginine-decarboxylase gene speA worsens colitis by translocating into inflamed mucosa, where macrophage phagocytosis triggers NF-κB-driven Thbs1 expression, latent TGF-β activation, and impaired epithelial regeneration, with the effect dependent on dietary arginine.
- **In plain words**: Inflammatory bowel disease (IBD) is a long-lasting condition in which the gut lining becomes inflamed, and studies disagree on whether the amino acid arginine in food makes it better or worse. This paper reports that the answer depends on which gut bacteria are present. The authors isolated a bacterium that can break down arginine, showed it can worsen colitis on its own, and traced how it drives damage through immune cells and repair signals in the gut lining.
- **Why it matters**: It offers a possible explanation for the conflicting results on dietary arginine in IBD and suggests that a patient's gut microbes might predict who benefits from such diets. The text reports that arginine-metabolizing bacteria are found across people and are enriched in IBD patients, but the evidence here is from the abstract alone, so how far it applies to human treatment is unclear.
- **Background needed**: - Inflammatory bowel disease (IBD): chronic inflammation of the intestine, such as Crohn's disease and ulcerative colitis.
- Colitis: inflammation of the colon, often studied in mice.
- Commensal: a microbe that normally lives in the gut without harm; a pathobiont is one that can cause harm under certain conditions.
- Arginine: an amino acid from food; some gut bacteria break it down using enzymes such as arginine decarboxylase.
- Macrophage: an immune cell that engulfs (phagocytoses) microbes and debris.
- NF-κB: a signaling pathway that switches on inflammatory genes.
- TGF-β: a signaling protein that, when activated, can slow tissue repair; Thbs1 (thrombospondin-1) is one protein that helps activate it.
- Epithelial regeneration: the renewal of the cells lining the gut.
- Uncultivated: a microbe that had not previously been grown in the lab. · level: research-level

<details><summary>Original abstract</summary>

The role of dietary arginine (Arg) in inflammatory bowel disease (IBD) remains controversial, where studies have yielded contradictory results, with elevated Arg reported to both worsen and ameliorate disease. The precise mechanism underlying these conflicting findings remains unclear. Here, we demonstrate that the disease implications of dietary Arg are dictated by both the metabolic capacity of gut microbes and the downstream immune consequences they provoke. We isolated a previously uncultivated commensal pathobiont, Clostridium muricolitidis, which alone can worsen colitis. C. muricolitidis harbors the Arg catabolism gene speA (encoding Arg decarboxylase), and exogenous Arg enhances its oxidative stress resistance and contributes to its expansion during colitis. Upon inflammation-induced barrier disruption, C. muricolitidis translocates into the damaged mucosa and drives colitis severity in a macrophage-dependent manner. Mechanistically, phagocytosis of C. muricolitidis stimulates NF-{kappa}B signaling to promote thrombospondin-1 (Thbs1) expression, which subsequently activates latent TGF-{beta} and ultimately impairs epithelial regeneration. In humans, Arg-metabolizing pathobionts are distributed across individuals; yet, overall enriched in IBD patients. Together, our findings reveal that the impact of dietary Arg hinges on the interplay between microbial metabolic capacity and host immune responses, laying the groundwork for future microbiota-informed precision nutrition in IBD, in which gut microbiota metabolic profiles and the immune modulatory potential of these microbes may help identify patients most likely to benefit from dietary Arg interventions.

</details>

## Cancer biology

### [Organ-Specific Melanoma Adaptations Promote Immune Evasion and Reveal Site-Informed Therapeutic Strategies](https://www.biorxiv.org/content/10.64898/2026.12.01.770320v1)
*Ibrahim, M.; Simic, M. K.; Annuar, D. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.01.770320 v1 · relevance 0.05

- **In one sentence**: Spatial multi-omics profiling of 50 melanoma specimens from 43 patients shows bone metastases form an immunosuppressive, angiogenic tumor-vascular niche, and that VEGFR targeting enhanced anti-PD-1 efficacy in syngeneic mouse models of bone metastasis.
- **In plain words**: Melanoma is a skin cancer, and immunotherapy helps many patients, but the response can differ even between tumors in different parts of the same body. This study looked at tumor samples taken from different organs, with a focus on cancer that had spread to bone, and mapped which cell types were present and where they sat relative to each other. The authors report that bone tumors had fewer of the immune-attacking signals and fewer killer T-cells inside the tumor, and that blood vessel cells near the tumor were changed in ways that may help the cancer hide from the immune system.
- **Why it matters**: Explaining why the same cancer responds differently by location could help guide treatment choices for patients with bone spread. The mouse experiments suggest that blocking the VEGFR blood-vessel signaling pathway alongside anti-PD-1 immunotherapy might be worth testing further, but the text reports only preclinical work, so clinical relevance is not yet shown.
- **Background needed**: - Metastasis: cancer that has spread from its original site to another organ.
- Immunotherapy (anti-PD-1): drugs that release the brakes on immune T-cells so they can attack cancer.
- CD8+ T-cells: immune cells that kill cancer cells directly; "exclusion" means they fail to enter the tumor.
- Spatial multi-omics: measuring many molecular features (genes, proteins) while keeping track of where each cell sits in the tissue slice.
- Angiogenesis: growth of new blood vessels; VEGFR is a receptor that drives this process.
- Endothelial cells: the cells lining blood vessels.
- Syngeneic models: mice with an immune system matched to the tumor cells, used to test immune treatments before human trials. · level: research-level

<details><summary>Original abstract</summary>

Immunotherapy has transformed the treatment of metastatic melanoma, yet responses remain heterogeneous, even across metastatic sites within the same patient. How anatomical location shapes tumor biology and immune evasion remains poorly understood. Using spatial multi-omics profiling of 50 specimens from 43 melanoma patients, we identified conserved and site-specific adaptations across tumor, immune, stromal, and vascular compartments, with bone metastases harboring a distinctly immunosuppressive ecosystem. Melanoma cells in bone acquire an intermediate developmental state characterized by enhanced angiogenic signaling and diminished immune programs, accompanied by CD8+ T-cell exclusion and impaired cytotoxic activity. Endothelial cells in metastasis-bearing bones undergo coordinated remodeling toward angiogenic, immune-attenuated states and exhibit increased spatial proximity to melanoma cells, revealing a tumor-vascular axis associated with immune evasion. Targeting VEGFR remodeled the vasculature and enhanced anti-PD-1 therapeutic efficacy in syngeneic models of melanoma bone metastasis. Together, our findings reveal how anatomical context shapes multicellular ecosystems and identify site-specific therapeutic vulnerabilities in metastatic melanoma.

</details>

### [A somatic model of IDH-mutant astrocytoma reveals spatially organized tumor states conserved in human disease](https://www.biorxiv.org/content/10.64898/2026.12.02.770562v1)
*Shroff, A.; Ho, Y.-J.; Celik, C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.02.770562 v1 · relevance 0.05

- **In one sentence**: A somatic, immunocompetent mouse model of IDH-mutant astrocytoma (IDHmut glioma) using IDH1R132H, Trp53 loss and Atrx knockdown reveals two spatially segregated tumor states, Neuro and TiME, that are also found in human IDHmut gliomas and track with survival.
- **In plain words**: Gliomas with a mutation in the IDH gene are slow-growing but still incurable brain tumors, and scientists have lacked good laboratory models of them. The authors built a mouse model by switching on a mutant IDH1 gene and knocking down or removing two other tumor-related genes directly in the mouse brain. The tumors looked like human disease, and analysis of different regions and spatial gene activity maps showed two distinct tumor states sitting side by side in separate zones within the same tumor.
- **Why it matters**: A model that mirrors human IDH-mutant glioma could make it easier to study the biology and test treatments for a disease with few options. The reported link between these tumor states and survival in patient data suggests they may matter clinically, though the text alone does not show whether they would guide treatment.
- **Background needed**: - IDH mutations are genetic changes in a metabolic enzyme (isocitrate dehydrogenase) that are common in certain brain tumors, especially astrocytomas and oligodendrogliomas.
- Astrocytoma and oligodendroglioma are types of glioma, tumors arising from support cells of the brain.
- Somatic model: tumors induced by altering genes in cells of a living adult animal, rather than by breeding animals that carry the change from birth.
- Immunocompetent: the mouse has a working immune system, so immune-tumor interactions can be studied.
- Multiregional and spatial transcriptomics: measuring which genes are active in different parts of a tumor, and where, to map its internal structure.
- Genetic clones: groups of cancer cells that share a common set of inherited mutations within one tumor.
- Overall survival: how long patients live after diagnosis, used as a measure of how serious a disease is. · level: research-level

<details><summary>Original abstract</summary>

IDH-mutant (IDHmut) gliomas are incurable brain malignancies whose biology remains poorly understood because faithful models are limited. We established a somatic, immunocompetent mouse model of IDHmut astrocytoma (IDH-A) by combining IDH1R132H expression with Trp53 loss and Atrx knockdown. Resulting tumors recapitulated histologic, genomic, epigenetic, and transcriptional features of human IDH-A. Multiregional and spatial transcriptomic analyses identified two previously unrecognized tumor states, neuro-developmental (Neuro) and tumor-immune microenvironmental (TiME), that coexisted within individual tumors in spatially segregated domains. Neuro and TiME were not uniquely associated with inferred genetic clones and were conserved in human IDHmut gliomas, where low Neuro in IDH-A and high TiME in IDHmut oligodendroglioma were independently associated with shorter overall survival. Thus, this model recapitulates key features of human disease while revealing conserved, clinically relevant intratumoral heterogeneity, providing a platform for discovering new biology and therapeutic vulnerabilities in IDHmut glioma.

</details>

## Ecology and evolution

### [Assembling the ant tree of life through scalable phylogenetic synthesis](https://www.biorxiv.org/content/10.64898/2026.11.30.768892v1)
*Perochon, E.; Bertelsmeier, C.; Borowiec, M. L.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.768892 v1 · relevance 0.11

- **In one sentence**: The paper builds a large, updatable species-level phylogeny of ants (4,345 tips, about 29.9% of described ant species) by combining a genus-level dated tree with published species-level studies via a grafting-plus-supertree strategy, and releases R tools (MacroPhyloMaker) to reproduce it.
- **In plain words**: Scientists studying how ant species evolved need a family tree showing how all the species are related. Existing trees for ants are becoming out of date as new genetic data pile up. This paper assembles a new, much larger ant family tree covering about three in ten known ant species, and shares the online resource and the software used to build it so it can be updated over time.
- **Why it matters**: A current, reusable tree makes it easier to compare traits such as behavior, body form, and geographic range across many ant species, which is central to asking why so much diversity exists. The text also offers a method that may apply to other groups of organisms, though its broader impact beyond ants is stated as an aim rather than shown.
- **Background needed**: - A phylogeny is a branching diagram showing evolutionary relationships among species.
- A chronogram is a phylogeny where branch lengths represent time, so it shows when lineages split.
- Genus-level means the tree is built with genera (groups of closely related species) as the tips, then refined with species data where available.
- Grafting attaches smaller species-level trees onto a backbone tree; a supertree combines many overlapping trees into one.
- Ants are a very diverse insect family with repeated shifts in body form, behavior, and ecology.
- Macrophylogeny refers to a large tree spanning many species, usually assembled from existing published data rather than new sequencing. · level: intermediate

<details><summary>Original abstract</summary>

Understanding the history of biological diversification requires comprehensive and up-to-date species-level phylogenies, but assembling them remains a bottleneck. Ants are an exceptional model for evolutionary biology, combining extraordinary species diversity with repeated evolutionary transitions in morphology, behavior, and ecology, thereby providing unparalleled opportunities to investigate the origins and drivers of biodiversity. Meanwhile, rapid accumulation of phylogenetic data for ants is quickly rendering existing family-wide phylogenies incomplete. A reproducible and continually updated ant macrophylogeny would provide valuable resources for ecologists and evolutionary biologists. To achieve that, we constructed a complete genus-level chronogram and integrated it with species-level studies to produce the most comprehensive phylogeny of ants to date, containing 4,345 tips (ca. 29.9% of ant species) and assembled using a novel strategy combining advantages of grafting and supertree approaches. We use it to assess taxonomic and geographic biases in ant phylogenetic studies and outline future directions in this area. We also provide user-friendly R tools to reproduce and apply our workflow. The result is a continually updatable phylogenetic resource for a major clade, which we make available online (https://ant-tree.org/) along with a general macrophylogeny synthesis pipeline (MacroPhyloMaker). Taken together, these resources will facilitate comparative biology research in ants and other taxa.

</details>

### [Ecological memory generates transient dynamics that bias empirical estimates of demographic parameters](https://www.biorxiv.org/content/10.64898/2026.11.25.769264v1)
*Ou, W. J.-A.; Laver, C.; Perez, S. et al.* · `ecology` · bioRxiv doi:10.64898/2026.11.25.769264 v1 · relevance 0.10

- **In one sentence**: A modified Ricker competition model replaces current population density with a history-weighted crowding state that fades over time, and is fitted to a multi-generation Tribolium beetle competition experiment to show how such ecological memory stabilises equilibria, induces transients, and biases parameter estimates.
- **In plain words**: Animal populations often feel the effects of past crowding, for example when food is used up or the environment is chemically changed, and those effects can last several generations. This paper builds a simple mathematical model that lets a population's response depend on a fading record of its past crowding, then tests it on data from two competing flour beetle species. The authors report that the memory version fits the experiment much better than the standard model, and that ignoring memory skews estimates of growth rates and of how strongly the species compete.
- **Why it matters**: Standard population models assume only current crowding matters, so if memory is common in nature, widely used estimates of competition and coexistence could be systematically off. The work may matter for ecologists who fit such models to field or lab data, though the text alone does not show how general the effect is across other species.
- **Background needed**: - Density dependence: how a population's growth slows as it becomes more crowded.
- Ricker model: a standard discrete-time population model with a crowding term, used to study competition.
- Equilibrium: a stable long-run population size; chaos here means irregular, unpredictable population swings.
- Transient dynamics: temporary behaviour that occurs before a system settles down.
- Niche differences: ecological differences between species that reduce how much they compete, which allow coexistence.
- Tribolium: flour beetles, a common laboratory model for population experiments.
- Delay models: models where past states affect present growth; classic work shows delays often destabilise populations. · level: research-level

<details><summary>Original abstract</summary>

Density-dependent regulation is central to population dynamics, yet classic competition models largely assume that populations respond only to current density. In many organisms, however, the mechanisms through which density modifies growth, such as resource depletion or (bio)chemical conditioning, can persist across multiple generations, creating a form of ecological memory. Here we introduce the eta-Ricker model, which extends the classic Ricker competition model by replacing current density with a history-weighted crowding state that decays backwards in time, and we test it against a multi-generation competition experiment between two Tribolium beetle species. Analytically, we show that, in contrast to classical delay-density-dependent models where delays destabilise populations, ecological memory stabilises the equilibrium by raising the chaos onset threshold. The memory parameter also rescales equilibrium densities but leaves feasibility conditions unchanged, while introducing novel transient behaviour. Fitting the model to experimental data, the eta-Ricker substantially outperforms the classic Ricker, which by ignoring memory leads to biased estimates of intrinsic growth rates, competitive effects, and the extent of stabilising niche differences. Taken together, our study provides a relatively simple model that allows ecological memory to be inferred from data and shows how it can be dynamically consequential.

</details>

## Plant biology

### [Single-gene immune receptors confer made-to-order plant disease resistance](https://www.biorxiv.org/content/10.64898/2026.12.01.770624v1)
*Azcue, J. M.; Posbeyikian, A.; Toghani, A. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.01.770624 v1 · relevance 0.07

- **In one sentence**: The paper reports SOLO1, a conserved grass NLR immune receptor clade that can trigger cell death alone in a eudicot, and shows that swapping its integrated domain for custom binders yields single-gene receptors that confer ligand-specific immunity and pathogen resistance.
- **In plain words**: Plants have immune sensors inside their cells that detect invaders and trigger self-destruction of infected cells to stop the spread of disease. Engineers want to repurpose these sensors so a crop can recognize a chosen threat, but past designs needed two cooperating proteins. This paper describes a single protein, SOLO1, found in grasses, that can both sense a target and set off the cell-death response by itself.
- **Why it matters**: Needing only one gene instead of a matched pair could make custom disease resistance easier to build and to move into crops, though the text does not show how well this works outside the lab or across many crops. It connects to the integrated domain model, in which sensor domains are fused into immune receptors.
- **Background needed**: - Plants use intracellular immune receptors (NLRs) that watch for pathogen molecules and trigger cell death to limit infection.
- "Integrated domain" means an extra sensing piece attached to the receptor, which can be swapped to change what it detects.
- Effectors are proteins that pathogens (such as fungi) release to suppress plant defenses; detecting them signals an attack.
- A "singleton" here means one gene working alone, versus a receptor pair where a sensor and a helper must cooperate.
- Eudicots are one major group of flowering plants; grasses (monocots) include cereals like wheat, rice and maize.
- AlphaFold 3 is an AI tool that predicts 3D protein structures from sequence, used here to guide design. · level: research-level

<details><summary>Original abstract</summary>

Engineering plant intracellular immune receptors with custom binding domains offers a route to made-to-order crop disease resistance. However, existing fusions rely on receptor pairs: a sensor detecting pathogen effectors and a compatible helper executing immunity. We combined AlphaFold 3 modeling with functional screening to discover SOLO1, a conserved grass nucleotide-binding leucine-rich repeat (NLR) clade with diverse integrated domains. SOLO1 can trigger cell death in a divergent eudicot without a partner NLR. Swapping its integrated domain for binders targeting a fluorescent protein or fungal effector yielded new-to-nature receptors conferring ligand-specific immunity and pathogen resistance. Thus, SOLO1 likely acts as a singleton that can sense effectors and execute immune cell death, extending the integrated domain model beyond receptor pairs and guiding discovery of crop-native single-gene scaffolds.

</details>

### [Low Temperature and Long Photoperiod Coordinate Corm Development in Saffron through a Conserved FLOWERING LOCUS T Homolog](https://www.biorxiv.org/content/10.64898/2026.12.03.771023v1)
*Jose-Santhi, J.; Kalia, D.; Sheikh, F. R. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.03.771023 v1 · relevance 0.07

- **In one sentence**: In saffron (Crocus sativus), long days and low temperatures favor daughter corm formation, and a FLOWERING LOCUS T homolog, CsatFT2, is shown to be needed for corm formation and partly able to rescue flowering in Arabidopsis ft-1 mutants.
- **In plain words**: Saffron is a spice whose plants reproduce mainly through corms, which are underground storage bulbs that also feed the next season's growth. This study tested how day length, temperature, and cold affect how well new corms form, and found that long days and low temperatures help, while warm conditions cut short the leaf period that builds stored sugar. The authors also identified a gene, CsatFT2, that appears to be needed for corm formation.
- **Why it matters**: Corm size largely sets saffron yield, so the environmental findings may guide growers, and the gene may be a target for future breeding or biotechnology. The text does not show how far these results extend to other storage-organ crops, though the authors suggest a wider relevance to monocots.
- **Background needed**: - Saffron is a sterile triploid plant, so it spreads only by corms, not seeds.
- A corm is a swollen underground stem that stores starch and sugar.
- Photoperiod means the length of daylight in a day, which plants use as a timing signal.
- FLOWERING LOCUS T (FT) is a known plant signal protein that triggers flowering; homologs are related genes found in other species.
- Arabidopsis is a small model plant often used to test genes; ft-1 mutants flower late because they lack a working FT gene.
- Virus-induced gene silencing temporarily switches off a target gene to see what it does.
- Transcriptomic analysis measures which genes are active under different conditions. · level: research-level

<details><summary>Original abstract</summary>

Saffron (Crocus sativus L.) is a sterile triploid geophytic spice crop that propagates exclusively through corms, which are essential for survival, vegetative growth, and flowering. Despite their critical role, the molecular and physiological mechanisms underlying corm formation and their regulation by environmental cues and source sink dynamics remain poorly understood. In this study, we investigated the influence of photoperiod, thermo-period, and low temperature on corm development. Long photoperiod promoted earlier and better corm development, whereas shortened photoperiod delayed development and resulted in lesser size corm. Elevated temperatures during vegetative phase accelerated early senescence, reducing the duration of active carbon assimilation and consequently limiting corm biomass accumulation. Our results further highlight the pivotal role of the mother corm as the primary source supporting the initiation of the daughter corm, a process strongly enhanced by low-temperature-mediated hydrolysis and mobilization of stored starch reserves. Transcriptomic analyses comparing corm-promoting and non-promoting conditions revealed coordinated changes in carbohydrate metabolism, circadian regulation, sugar transport, and photoperiodic signaling. A FLOWERING LOCUS T homolog, CsatFT2, was identified and showed similarities to previously characterized FT proteins involved in underground storage organ development. Overexpression of CsatFT2 in Arabidopsis partly rescued the delayed-flowering phenotype of ft-1 mutants, suggesting that flowering promotion is not its primary function. Further virus induced gene silencing in saffron confirmed that knockdown of CsatFT2 impaired corm formation. Together, these findings offer agro-technological insights into optimizing corm size, identify molecular targets for biotechnological manipulation, and contribute to a broader understanding of storage-organ formation in saffron and other monocots

</details>

## Bioengineering and synthetic biology

### [Family-Specific Protein Language Model Fine-Tuning Enables the Generation of Functional PET-Degrading Enzymes](https://www.biorxiv.org/content/10.64898/2026.12.01.769756v1)
*Kolcak, O. F.; Ashley, B.; Erol, I. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.01.769756 v1 · relevance 0.07

- **In one sentence**: A family-specific protein language model, fine-tuned on about 47,000 PETase-family sequences, generated new PET-hydrolase candidates, and one computationally designed enzyme (PETase B8) was experimentally shown to break down polymeric PET at activity comparable to wild-type IsPETase under the tested conditions.
- **In plain words**: Plastic bottles are made of a material called PET, and some natural enzymes can chop it into smaller pieces. This paper asks whether an AI text-style model trained on the sequences of known plastic-eating enzymes can write new enzyme sequences that still work. The authors generated candidates, filtered them with several computer checks, and tested them in the lab; one new enzyme, named B8, did break down PET, though it was not better than existing engineered versions.
- **Why it matters**: Plastic-degrading enzymes are a live research area for recycling, and the paper shows that a generative AI model can produce a working enzyme that is quite different in sequence from natural ones. The result is modest, though: the new enzyme performed about like the natural reference and below established engineered enzymes, so it is a starting point rather than a finished solution.
- **Background needed**: - Protein sequence: an enzyme is a chain of amino acids; its order determines its shape and function.
- Protein language model: an AI model trained on many protein sequences that learns patterns and can generate new ones, similar to how text models generate sentences.
- Fine-tuning: further training a general model on a narrower set of examples (here, one enzyme family).
- PET: polyethylene terephthalate, a common plastic used in bottles and textiles.
- PET hydrolase (PETase): an enzyme that cuts the chemical bonds in PET.
- IsPETase: a well-known natural PET-degrading enzyme used as the reference point.
- Hidden Markov model search: a statistical method for finding sequences that belong to the same protein family.
- Wild-type: the natural, unmodified version of an enzyme. · level: intermediate

<details><summary>Original abstract</summary>

The discovery and engineering of polyethylene terephthalate (PET)-degrading enzymes are constrained by the limited diversity of experimentally characterized PET hydrolases and the vast protein sequence space available for exploration. Here, we present a family-specific protein language model (PLM) framework for generating novel PET hydrolase sequences. We curate a dataset of 47,387 putative PETase-family sequences through profile hidden Markov model searches against CureCraft Atlas v1 and use these sequences to fine-tune the 151-million-parameter ProGen2-small model. A multi-stage computational filtering strategy prioritizes generated candidates for experimental characterization. Experimental characterization identifies a sequence-distinct, computationally generated enzyme capable of hydrolyzing polymeric PET, with activity comparable to wild-type IsPETase under the tested conditions, although lower than that of established engineered PET hydrolases. These findings demonstrate the potential of family-specific generative modeling to produce functional PET-degrading enzymes beyond naturally occurring sequences. Our framework thus offers a complementary strategy for exploring PET hydrolase sequence diversity, with PETase B8 providing an experimentally validated starting point for further enzyme engineering and optimization.

</details>

### [Predicting the crystallinity dependence of the glass transition of structural proteins from network dynamics](https://www.biorxiv.org/content/10.64898/2026.12.01.770661v1)
*Pena-Francesch, A.; Jung, H.; Guclu, T. F. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.01.770661 v1 · relevance 0.05

- **In one sentence**: A recombinant squid ring teeth protein study that links the fraction of beta-sheet structure to the glass transition temperature, using a Gaussian network model of residue fluctuations plus atomistic simulations, with a single fitted calibration constant.
- **In plain words**: Protein materials can switch from a stiff, glassy state to a soft, rubbery one when heated, and the temperature where this happens matters for design. This paper uses a squid-derived protein engineered in the lab and shows that more of its ordered "beta-sheet" structure raises that temperature roughly linearly, from about 160 to 210 °C across the films tested. The authors propose a model, based on how strongly each part of the protein is held by its contact network, that reproduces the measurements with one adjustable constant.
- **Why it matters**: If the relationship holds, it gives materials designers a way to predict thermal and mechanical behavior from molecular structure rather than measuring each film. The text supports the model within the tested range and its claimed behavior beyond it, but how well it generalizes to other proteins is not shown here.
- **Background needed**: - Glass transition (Tg): the temperature at which a material changes from rigid, glass-like to softer and more flexible; it is typically measured by calorimetry (heat-flow) or dynamic mechanical tests.
- Structural proteins: proteins such as silk or squid ring teeth protein that give biological materials strength.
- Beta-sheet: a folded, ordered arrangement of protein chains held together by hydrogen bonds; more beta-sheet usually means a stiffer material.
- Recombinant protein: a protein produced in engineered microbes or cells rather than taken directly from the animal.
- Gaussian network model: a simplified model that treats a protein as beads connected by springs, to estimate how much each residue (amino acid unit) jiggles.
- Atomistic simulation: a computer simulation that tracks every atom's motion.
- Calibration constant: a number tuned against experimental data so that the model matches it. · level: research-level

<details><summary>Original abstract</summary>

Designing structural proteins requires control over when their molecular networks become mobile, yet the glass transition remains largely an experimentally determined property. Here we connect glass formation to the topology of a protein's contact network, establishing a predictive route from molecular architecture to thermal properties. Using recombinant squid ring teeth protein from Loligo vulgaris, we show that processing-induced b-sheet formation controls both mechanical reinforcement and glass transition. Across films with approximately 35-56% b-sheet content, the glass transition temperature (Tg) rises linearly from approximately 160 to 210 C alongside an increase in glassy modulus. We explain this coupling through a framework that combines contact-topology-dependent residue fluctuations from a Gaussian network model with a vibrational localization relation for structural relaxation. With a single calibration constant, the framework reproduces calorimetric and dynamic mechanical measurements, accounts for the success of empirical mixing rules within the experimental range and retains physically meaningful behavior beyond it. Independent atomistic simulations of tandem-repeat assemblies spanning 12-65% b-sheet content support the mechanism: b-sheet enrichment stiffens the molecular network and suppresses the growth of residue fluctuations with temperature. These findings identify network-constrained molecular motion as the link between protein organization and glass formation, turning b-sheet architecture into a quantitative design variable for the thermal and mechanical performance of protein materials.

</details>

## Mathematical biology (arXiv)

### [Inference of Dominance effects from Evolving Diploid Populations](https://arxiv.org/abs/2612.05379)
*Hong-Li Zeng, Erik Aurell* · `q-bio.PE` · arXiv:2612.05379v1 · relevance 0.06

- **In one sentence**: A diploid quasi-linkage-equilibrium framework, using an Ising-model representation of the gamete pool, that jointly infers additive, dominance, and pairwise epistatic fitness effects from time-resolved genetic data, validated on diploid Wright-Fisher simulations.
- **In plain words**: This paper asks how to work out, from genetic data collected over time, how much each gene variant helps or harms an organism, when genes interact and when a variant's effect depends on having one or two copies. The authors build a mathematical model for populations of paired (diploid) chromosomes, estimate interactions between gene sites from how gene combinations change over time, and then separate simple per-copy effects from dominance effects. They test the method on computer simulations and report how its accuracy changes with population size, observation time, interaction strength, recombination, and mutation.
- **Why it matters**: Telling apart additive, dominance and interaction effects is a long-standing problem in population genetics and in reading fitness from genomic data. The text reports that correcting for interactions improves dominance estimates and that strong interactions with weak recombination make errors worse, but it is a simulation study and its relevance to real populations is not shown here.
- **Background needed**: - Diploid: organisms carry two copies of each chromosome, one from each parent.
- Fitness landscape: a map of how fitness depends on combinations of gene variants at several sites.
- Additive vs dominance effect: additive effects add up per copy; dominance effects depend on whether the two copies differ.
- Epistasis: when the effect of one site depends on the state of another site.
- Linkage disequilibrium: non-random association of variants at different sites; quasi-linkage equilibrium is an approximation for weak selection.
- Recombination: shuffling of chromosome segments during reproduction, which breaks up associations.
- Ising model: a model from statistical physics, here used to describe couplings among gene sites in the gamete pool.
- Wright-Fisher model: a standard simulation of how populations change generation to generation through reproduction and drift. · level: research-level

<details><summary>Original abstract</summary>

Inferring multilocus fitness landscapes in diploid populations requires disentangling additive, dominance, and epistatic effects, yet many approaches in current use are commonly formulated in terms of gametic associations. Here we develop a diploid quasi-linkage equilibrium (QLE) framework incorporating additive effects, dominance, pairwise epistasis, recombination, and symmetric mutation. Using an Ising representation of the gamete pool, we reconstruct pairwise epistatic coefficients from stationary and time-dependent gametic couplings. After correcting for the inferred epistatic background, we separate additive and dominance effects through the frequency dependence of the single-locus dynamics. We validate the framework using diploid Wright-Fisher simulations with fully connected Gaussian epistasis and examine reconstruction accuracy across different population sizes, observation times, epistatic strengths, recombination probabilities, and mutation rates. The results demonstrate that epistatic correction substantially improves of dominance, while strong epistasis combined with weak recombination increases reconstruction errors. Our findings establish a framework for jointly inferring additive, dominance, and epistatic fitness effects from time-resolved genetic data in diploid populations.

</details>

### [Diffusion-based restoration and learning of motor cortical representations for continuous movement decoding](https://arxiv.org/abs/2612.05765)
*Jia Li, Bin Min, Zhouyu Ji et al.* · `q-bio.NC` · arXiv:2612.05765v1 · relevance 0.05

- **In one sentence**: A two-stage trajectory-conditioned diffusion distillation framework is proposed to restore degraded chronic intracortical spike recordings from macaque motor cortex and improve continuous movement trajectory decoding, evaluated offline on a center-out reaching task and in a neural simulation.
- **In plain words**: Brain-computer interfaces try to read intended arm movement from electrical activity in the brain. This paper studies recordings from monkeys made over about a year with very thin, flexible electrodes, where the signals get partly degraded over time. The authors use a generative AI method (diffusion models, which learn to produce realistic data) to restore that activity and report that it decodes movement paths more accurately than the comparison methods.
- **Why it matters**: Signal degradation is a practical obstacle for long-term brain-computer interfaces, so a way to recover usable movement information from aging recordings is relevant to that field. The text reports offline results and a simulation only, so how well this carries over to live use or to other animals and tasks is not shown here.
- **Background needed**: - Intracortical recording: electrodes placed in the brain pick up spikes (firing events) from nearby neurons.
- Brain-computer interface (BCI): a system that decodes intended movement from neural activity to control a device.
- Decoding: mapping neural activity to a movement variable, here a continuous trajectory.
- Center-out reaching task: the monkey moves its hand from a central point toward one of eight target directions.
- Diffusion model: a generative AI method that learns to create realistic data by reversing a gradual noising process; distillation compresses it into a faster model.
- Offline evaluation: testing on previously recorded data rather than in a live closed-loop experiment.
- Correlation: a score of how closely decoded and actual trajectories match. · level: research-level

<details><summary>Original abstract</summary>

For chronic intracortical neural recordings, accurate continuous movement trajectory decoding requires careful consideration of neural signal heterogeneity and the dynamical relationships between high-dimensional neural population activity and motor behaviour. Here we propose a two-stage trajectory-conditioned diffusion distillation framework for decoding movement trajectories from intracortical neural signals. Using 512-channel MERF ultraflexible microelectrode arrays, we collected neural spike data from the motor cortex of non-human primate rhesus macaque over a period of approximately one year. Through an eight-direction center-out reaching task, we found that partially degraded neural activity retains behaviour-related information available for motor decoding, and that trajectory-conditioned diffusion preserves population activity statistics, direction tuning of recorded neural units and direction-dependent population response patterns. Our offline evaluation demonstrated high trajectory-decoding correlations for the diffusion distillation framework, outperforming the other evaluated decoding models and diffusion methods. Trajectory-conditioned diffusion distillation exhibited particularly favourable decoding performance in challenging trajectory regions, such as movement endpoints. Experiments using a controlled neural simulation system showed that the diffusion distillation framework could recover behaviour-related neural structures and preserve more movement-related information. Our study highlights the potential of diffusion distillation to exploit high-dimensional neural-behavioural dynamics retained in degraded neural activity for improving motor decoding in intracortical brain-computer interfaces.

</details>

## Epidemiology

### [Trends and multilevel determinants of infertility among married women in Ethiopia using the demographic approach: Ethiopian Demographic and Health Survey 2000-20024/25](https://www.medrxiv.org/content/10.64898/2026.12.01.26369411v1)
*sahlu, d.; Bekele, D.; Gebremedhin, S. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.01.26369411 v1 · relevance 0.05

- **In one sentence**: A pooled analysis of five Ethiopian Demographic and Health Surveys (2000 to 2024/25) that uses multilevel logistic regression and a Mann-Kendall trend test to examine primary and secondary infertility among married women aged 20-49 and their individual and community correlates.
- **In plain words**: This study looks at how often women in Ethiopia have trouble becoming pregnant, and whether that has changed over about 25 years. It uses national household survey data from five rounds, covering 2000 to 2024/25. The authors found that primary infertility (never having had a pregnancy that led to a birth) fell slightly but not significantly, while secondary infertility (difficulty conceiving after an earlier birth) rose slightly but not significantly.
- **Why it matters**: Infertility is a public health concern, and the authors note that contextual factors in low-income countries are under-studied, so this adds data from a large national survey. The trend results are not statistically significant, so they should be read as suggestive rather than as a firm change over time. The text does not establish causes behind the associations it reports.
- **Background needed**: - Primary infertility: a woman has never had a pregnancy resulting in a live birth; secondary infertility: she has had a birth before but cannot conceive again.
- Demographic and Health Surveys (DHS): standardized, nationally representative household surveys run in many countries.
- Multilevel logistic regression: a statistical model that accounts for individuals being grouped within communities or regions, and estimates the odds of an outcome (here, infertility) given individual and group factors.
- Adjusted odds ratio (AOR): the odds of an outcome for one group compared with another, after accounting for other variables; values above 1 mean higher odds, below 1 lower odds.
- Mann-Kendall test: a statistical test for whether a value tends to rise or fall over time.
- Pooled prevalence: a single combined estimate across several survey rounds. · level: research-level

<details><summary>Original abstract</summary>

Background: Infertility is one of the most important worldwide public health problems. In Africa, the situation is even more pronounced, with one in four women experiencing infertility. Though biological factors mainly cause infertility, underlying contextual factors are also important predictors of infertility and these factors are inadequately studied in low-income countries. Objective: This study aimed to examine trends in infertility and its multi-level determinants in Ethiopia from 2000 to 2025. Methods: The study used a standard demographic approach and five rounds of Ethiopian Demographic and Health Survey datasets from 2000 to 2024/25. We did not include mini-Demographic and Health Survey in this analysis. We included a sample size of 42,557 women aged 20-49 years for analysis of primary infertility and 38,599 for secondary infertility. We pooled five rounds of survey data to identify factors associated with infertility. A multilevel logistic regression model was used to identify individual and community -level factors associated with infertility. The Mann -Kendall test was used to identify the trend of infertility. Results: The prevalence of primary infertility was fluctuated between 2.7% (95% CI=2.3-3.1) in 2000 to 1.6% (95% CI=1.4-1.9) in 2024/25. Secondary infertility prevalence was range from 12.2% (95% CI=11.4-13) in 2000 to 18.8% (95% CI=18.1-19.6) in 2024/25. The pooled prevalence of infertility based on five rounds of surveys was 6.6% (95% CI: 4.3-8.9). The Mann- Kendall test did not identify a monotonic trend of primary ({tau} = -0.8, P = 0.09) and secondary infertility ({tau} = 0.2, P =0.8). Primary infertility was significantly associated with factors, including womens age >=25 (AOR =0.3, 95% CI=0.2-0.6), history of pregnancy termination (AOR= 1.5, 95% CI=1.2-1.8), and residence (AOR =0.7,95% CI=0.5-0.9). Secondary infertility was significantly associated with womens age(AOR=5.4,95%CI=3.5-8.3), husbands age (AOR=1.9,95%CI=3.5-8.3), body mass index (AOR= 0.8, 95% CI=0.6-0.9), pregnancy termination (AOR =1.8, 95% CI=1.5-2.1), Co-wives( AOR =1.3, 95% CI=1.1-1.5), and region (AOR =19, 95% CI= 10.9-33.1). Conclusion: Primary infertility prevalence has shown a non-significant decline, while secondary infertility prevalence has shown a non-significant increment over the past 25 years. Primary infertility is lower in 2024 compared to 2000, while secondary infertility is not showing a significant difference. The pooled prevalence of infertility in this study is comparable with that in Sub-Saharan region. Both types infertility varies by individual and community characteristics.

</details>

### [Precision-Based Sample Size Determination for Epidemiological Simulations](https://www.medrxiv.org/content/10.64898/2026.12.01.26369317v1)
*Panny, B.; Rahimian, M. A.; Kumar, P. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.01.26369317 v1 · relevance 0.05

- **In one sentence**: The paper proposes and tests two ways to choose how many simulated trajectories an epidemiological model needs, either adaptively based on the sampling variability of downstream quantile estimates or a priori using distribution-free CDF error bounds, evaluated on 11 influenza scenario-hub models.
- **In plain words**: Disease models run many simulated outbreak paths to estimate things like how many hospitalizations might occur. This paper asks how many of those runs are really needed to get stable answers, instead of picking a number by habit. The authors tested a stopping rule on influenza model submissions and found it could cut the number of simulated paths by a median of 72.2% while keeping results close to the full set.
- **Why it matters**: Simulation runs cost computing time and effort, and many modeling groups pick run counts without checking precision, so a principled stopping rule could make forecasting hubs more efficient. The text reports the savings and agreement only for the evaluated tolerance and models, so how well it generalizes beyond these cases is not shown here.
- **Background needed**: - Simulation model: a computer model that generates many random possible epidemic paths (trajectories) rather than a single one.
- Trajectory count: how many of these simulated paths are generated.
- Quantile: a value below which a given share of outcomes falls, e.g., the 95th percentile of predicted hospitalizations.
- Bootstrap standard error: a way to estimate how much a statistic would vary if the sample were redrawn, using resampling of the data.
- Sparsity (local): how thinly outcomes are spread around a quantile; sparse regions make quantile estimates less stable.
- Distribution-free bound: a guarantee on estimation error that does not assume any particular shape for the outcome distribution.
- Scenario modeling hub: a collaborative project where teams submit model forecasts under shared scenarios, such as influenza vaccination levels.
- Ensemble: a combined forecast made by pooling several models' submissions. · level: research-level

<details><summary>Original abstract</summary>

Epidemiological simulation models require samples of outcome trajectories to characterize their behavior. However, modelers often choose trajectory counts heuristically without explicitly considering the precision required to estimate downstream quantities and distributions. We investigate two complementary approaches to precision-based sample size determination: adaptive stopping based on the sampling variability of downstream statistics and a priori sample size determination using distribution--free error bounds. We evaluated adaptive sample size determination for predictive quantiles using 11 models submitted to the influenza scenario modeling hub across three vaccination scenarios. Bootstrap quantile standard errors varied substantially across models, scenarios, horizons, and quantiles. Local quantile sparsity, quantile level, and trajectory count explained 91% of this variation, reflecting how local sparsity translates probability-scale uncertainty into outcome-scale quantile uncertainty. Adaptive stopping achieved median trajectory savings of 72.2% at an evaluated uncertainty tolerance of 7,500 (2.194 per 100,000) weekly incident hospitalizations across all horizons and monitored quantiles through 0.95. Ensembles constructed from stopped submissions generally agreed closely with full-submission ensembles. In a complementary simulation study, we used distribution--free CDF bounds to determine a priori sample sizes for precise estimation of multiple public health outcome distributions. Together, these approaches allow modelers to determine simulation sample sizes adaptively or a priori based on downstream precision requirements and intended reuse.

</details>

## Infectious diseases

### [Anti-rotavirus antibody before and after ROTARIX associated with risk of severe rotavirus gastroenteritis in infants](https://www.medrxiv.org/content/10.64898/2026.11.30.26369299v1)
*Lemire, G.; Brackett, C.; Woodyear, S. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.30.26369299 v1 · relevance 0.05

- **In one sentence**: In serum from infants in a Phase 3 trial, this study links post-vaccination anti-rotavirus IgA and other antibody features after oral ROTARIX (or an injectable P2-VP8 candidate) to the later risk of severe rotavirus gastroenteritis, and proposes maternal antibody interference as one explanation.
- **In plain words**: Rotavirus is a common virus that causes severe diarrhea in babies, and ROTARIX is an oral vaccine given against it. Researchers measured different kinds of antibodies in blood samples from infants before and after vaccination, then checked which features went along with a lower or higher chance of severe illness later. In the ROTARIX group, higher IgA after vaccination was tied to fewer severe cases, while higher neutralizing activity before vaccination was tied to more severe cases.
- **Why it matters**: Knowing which immune measurements predict protection could help judge future rotavirus vaccines and why some infants respond less well. The authors say the baseline findings fit the idea that antibodies passed from mother to infant may blunt the vaccine's effect, but this is a hypothesis the summary presents as consistent with the data, not proven.
- **Background needed**: - Rotavirus: a virus that is a leading cause of severe diarrhea and dehydration in young children.
- ROTARIX: an oral live rotavirus vaccine already in use.
- P2-VP8: an injectable experimental rotavirus vaccine candidate, tested here in a trivalent form (TV P2-VP8).
- Phase 3 trial: a large late-stage trial measuring whether a vaccine works in people.
- Antibodies: immune proteins; IgA and IgG are classes (IgG has subclasses such as IgG3).
- Neutralization: an antibody test of whether antibodies block the virus from infecting cells.
- ADCP (antibody-dependent cellular phagocytosis): immune cells engulfing virus-coated targets, helped by antibodies.
- Biomarker/correlate: a measurable sign associated with protection; association does not prove cause.
- Maternally derived antibody: antibody passed from mother to infant, which may affect how the infant responds to vaccines. · level: research-level

<details><summary>Original abstract</summary>

Serum samples obtained from infants pre-and post-immunization with either oral ROTARIX or an experimental, injectable trivalent P2-VP8 vaccine candidate (TV P2-VP8) in a Phase 3 efficacy trial were evaluated for anti-rotavirus antibody to identify prospective biomarkers associated with risk of severe rotavirus gastroenteritis (SRVGE). Assays assessed binding antibodies, intracellular and extracellular neutralization of rotavirus, antibody-dependent cellular phagocytosis (ADCP), and full proteome antibody specificities. Among ROTARIX recipients, higher post-vaccination anti-rotavirus IgA was associated with reduced risk of SRVGE, while no such association was observed for the TV P2-VP8 group. Additional post-ROTARIX correlates of reduced risk included FcR engagement and anti-VP6 and anti-VP8 IgG3. At baseline, elevated extracellular neutralization was associated with increased risk of SRVGE in the ROTARIX group. Intracellular neutralization was also associated with increased risk, with infants in the highest tertile having a significantly higher risk of SRVGE than infants in the lowest tertile. These results are consistent with published hypotheses that maternally derived antibody interferes with the ability of ROTARIX to engender a protective immune response. Taken together, this study expands our understanding of anti-rotavirus immunity and helps to inform improvement of rotavirus vaccination strategies.

</details>

### [Co-occurrence of COVID-19, influenza, and respiratory syncytial virus in the United States, 2022-2026](https://www.medrxiv.org/content/10.64898/2026.11.30.26369320v1)
*Chan, L. Y. H.; Morris, S. E.; Couture, A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.11.30.26369320 v1 · relevance 0.05

- **In one sentence**: Analysis of 2022-2026 US emergency department visits for COVID-19, influenza, and RSV, using lagged cross-correlations and Bayesian hierarchical models with Shapley-based decomposition of WAIC to apportion how much each factor explains weekly patterns.
- **In plain words**: Several respiratory viruses often circulate at the same time in the United States, and it is unclear how closely their rises and falls are linked. This study looked at weekly emergency room visits for COVID-19, flu, and RSV over winter seasons from 2022 to 2026, both nationally and state by state. The authors found that RSV usually rose first, but the order changed in the 2025-2026 season, and that each virus's own recent trend explained most of the weekly pattern.
- **Why it matters**: Knowing whether viruses directly influence one another, or simply share seasonal timing, matters for forecasting and for planning hospital capacity. The paper's modeling suggests that interactions between viruses contribute little, but this is a statistical attribution from surveillance data, not a direct test of biological interaction.
- **Background needed**: - Emergency department (ED) visit data: counts of visits where a diagnosis was recorded, drawn from the National Syndromic Surveillance Program (NSSP).
- Winter respiratory season: the October to May period analyzed here.
- Lagged cross-correlation: a measure of how well one time series matches another shifted by some number of weeks; a "lag" shows which virus tends to peak first.
- Bayesian hierarchical model (GLMM): a statistical model that estimates effects while allowing variation across states and time, with random effects for grouping.
- WAIC (widely applicable information criterion): a score for comparing models' predictive fit; higher improvement means better fit.
- Shapley decomposition: a way of splitting the total improvement in fit among candidate explanatory factors fairly.
- Persistence: the tendency of a value to stay similar from one week to the next. · level: research-level

<details><summary>Original abstract</summary>

Background Respiratory virus activity in the United States commonly overlaps, and the statistical associations among these surveillance trends remain unclear. We characterized the co-occurrence of COVID-19, influenza, and respiratory syncytial virus (RSV) in the United States. Methods We analyzed weekly emergency department (ED) visit data with a discharge diagnosis of COVID-19, influenza, or RSV from the National Syndromic Surveillance Program (NSSP) from 2022 to 2026. Primary analyses focused on winter respiratory seasons (October-May). We used national and state-level lagged cross-correlations between disease-associated ED visits to characterize temporal and geographic variation. We then fitted Bayesian hierarchical generalized linear mixed models (GLMMs) and used Shapley-based decomposition of widely applicable information criterion (WAIC) improvement to quantify the relative contributions of week-to-week persistence of the same disease, persistence of geographic differences, shared seasonality and dependence on other diseases (as a metric for incremental predictive association across virus activities) in the best-fitting models. Results During the 2022-2023, 2023-2024, and 2024-2025 seasons, ED visits associated with RSV generally occurred earlier than ED visits associated with influenza and COVID-19 at the national level. Specifically, influenza lagged RSV by 3-5 weeks and COVID-19 lagged RSV by 1-7 weeks. COVID-19 timing relative to influenza varied. In the 2025-2026 season, this pattern changed, with RSV lagging influenza by 1 week and COVID-19 by 3 weeks, while influenza and COVID-19 were closely synchronized. State-level analyses revealed substantial temporal and spatial heterogeneity, including regional clustering with opposing relative timing patterns (e.g., whether COVID-19 tended to precede influenza or vice-versa). Model decomposition suggested that weekly ED visit patterns for each disease were mainly explained by recent ED visits associated with the same disease (53.5%-77.2% of WAIC improvement), with additional influence from seasonal trends shared across states (19.0%-35.6% of WAIC improvement). In general, direct dependence across different diseases and persistent geographic differences across states contributed comparatively little, typically less than 10% of WAIC improvement. Conclusions Co-occurrence of COVID-19, influenza, and RSV showed substantial temporal and spatial heterogeneity. Model-based decomposition indicated that interactions among viruses contributed little to the observed surveillance trends.

</details>

## Public and global health

### [Developing a Routine Monitoring and Evaluation Framework for Health Benefit Package Revision: Experience from Iran](https://www.medrxiv.org/content/10.64898/2026.12.03.26369477v1)
*Nouhi, M.; Bijlmakers, L.; Baltussen, R.* · `health economics` · medRxiv doi:10.64898/2026.12.03.26369477 v1 · relevance 0.04

- **In one sentence**: This paper describes a logic-model-based routine monitoring and evaluation framework with 36 indicators across five themes, developed by Iran's Ministry of Health and tested on the 2021 revision of its multiple sclerosis service package.
- **In plain words**: Governments periodically decide which medical services their public health insurance covers, and they rarely check afterward whether those changes worked. This paper reports on a framework built in Iran to track such changes, with a working group of 35 stakeholders refining it. The framework was tested on a 2021 expansion of coverage for multiple sclerosis care, which scored 76% overall.
- **Why it matters**: Few countries have a routine system for checking whether changes to covered services actually help patients, so a tested, working example is useful to other health systems. The paper is a single-country case study, though, and the text does not show how the framework performs beyond this one package or whether its scores led to policy changes.
- **Background needed**: - A "health benefit package" is the list of services a public insurance scheme covers.
- "Monitoring and evaluation" (M&E) means tracking whether a program is carried out and whether it achieves its goals.
- A "logic model" is a diagram linking resources (inputs) and activities (processes) to direct results (outputs), then to changes in health (outcomes and impacts).
- "Performance indicators" are measurable signs used to judge progress.
- Multiple sclerosis is a long-term disease of the brain and spinal cord.
- "Universal health coverage" means everyone can get needed health services without financial hardship.
- Iran is classed as a middle-income country. · level: intermediate

<details><summary>Original abstract</summary>

Introduction: Monitoring and evaluation (M&E) of health benefit package revisions is critical to ensure that intended policy measures are adequately implemented and translate into improved health outcomes. Yet, few countries have institutionalized routine M&E framework to track and assess benefit package changes over time. Methods: This study describes the design, implementation, and early results of a routine M&E framework for benefit package revision, developed and tested in Iran. Under the leadership of the Ministry of Health and Medical Education, an M&E framework was developed using a logic model and a set of performance indicators. A technical working group of 35 stakeholders refined the framework over six meetings. It was tested through an evaluation of the 2021 revision of the multiple sclerosis (MS) service package. Results: The framework systematically covers inputs, processes, outputs, outcomes, and impacts of benefit package revision, with 36 indicators grouped across five themes: stakeholder involvement, transparency, institutionalization, disease control, and financial implications. Performance scores for the MS package ranged from 55% (disease control) to 94% (stakeholder involvement), with an overall score of 76%. Conclusion: This study demonstrates the feasibility of implementing a routine M&E framework for benefit package revision in a middle-income country. It offers a practical approach for tracking performance, informing future revisions, and supporting progress towards universal health coverage.

</details>

### [Immunization coverage among Indigenous children in Chile: a record linkage approach](https://www.medrxiv.org/content/10.64898/2026.12.02.26369546v1)
*Flores-Penailillo, C. L.; Maass-Olea, M. J.; Bertoglia-Arredondo, M. P. et al.* · `health policy` · medRxiv doi:10.64898/2026.12.02.26369546 v1 · relevance 0.04

- **In one sentence**: A population-based retrospective cohort of 994,278 Chilean live births (2018–2022) that reconstructs Indigenous status in the National Immunization Registry through deterministic record linkage and compares first-dose BCG, hexavalent and MMR coverage and timeliness of six schedule milestones by Indigenous status, cohort and macrozone (WLW marginal Cox model).
- **In plain words**: Chile's vaccination records rarely say whether a child is Indigenous, so it is hard to tell whether government programs reach these children equally. The authors matched the vaccination registry with birth records and other government databases to fill in that missing information, which raised the share of children identified as Indigenous from 1.77% to 14.34%. They then compared how many Indigenous and non-Indigenous children got key vaccines, and how quickly, finding Indigenous children were similar or slightly ahead, though measles-mumps-rubella (MMR) coverage fell after 2018 for both groups and the Far North region lagged.
- **Why it matters**: The work shows that a missing demographic label can hide health gaps, and that a method for recovering it can change the picture. Its finding that Indigenous children did better than expected runs against much international evidence, so it deserves checking, and the MMR decline and regional gaps are relevant to vaccine-program monitoring.
- **Background needed**: - Record linkage: combining separate databases by matching records on shared identifiers; deterministic linkage uses exact matching rules.
- Indigenous status here is partly based on maternal descent criteria, not only on a single recorded field.
- Vaccine coverage: share of children receiving a vaccine; BCG (tuberculosis), hexavalent (combined infant shots), MMR (measles, mumps, rubella).
- Timeliness: whether scheduled doses are given on time, analysed with a Cox survival-type model that estimates how fast milestones are reached (HR below 1 means slower).
- Macrozone: a broad geographic region of Chile; Far North is one of them.
- The text is an abstract-level summary; methods details and validation of the linked Indigenous status are not shown. · level: research-level

<details><summary>Original abstract</summary>

Introduction: Ethnicity-disaggregated data are essential for reducing gaps in health outcomes, like vaccination. In Chilean health registries, indigenous status shows low completeness and consistency, so the focalization of public policy cant be evaluated. We compared vaccination coverage and timeliness between Indigenous and non-Indigenous children by reconstructing indigenous status in the National Immunization Registry (NIR). Methods: We carried out a population-based retrospective study of a cohort of 994,278 live births (2018-2022). We reconstructed Indigenous status by linking NIR and birth records to administrative registries. Indigenous status was consolidated through a deterministic union, including maternal descent-based criteria. We determined first-dose coverage of bacille Calmette-Guerin (BCG), hexavalent, and measles, mumps, and rubella (MMR) vaccines by Indigenous status, birth cohort, and macrozone, and analyzed timeliness of six schedule milestones (2019-2022 cohorts) using a WLW marginal Cox model. Results: Deterministic linkage increased Indigenous status identification from 1.77% in the NIR to 14.34% in the consolidated record. Coverage was similar or higher among Indigenous children for all vaccines and years. Hexavalent vaccine coverage exceeded 94% in both groups; BCG reached 95% in Indigenous and 90% in non-Indigenous children; MMR coverage declined between 2018 and 2021: 95.3% to 85.5% in Indigenous and 94.4% to 83.5% in non-Indigenous. Indigenous children completed the milestone slightly earlier; this advantage narrowed in 2020 and widened in 2022. Far North macrozone showed the latest milestone completion (HR 0.797), the largest BCG gap (7.6% average difference), and the lowest 2021 MMR coverage, 80.5% and 78.0% for Indigenous and non-Indigenous children, respectively. Conclusion: Deterministic linkage recovered Indigenous status. Indigenous children were advantaged in coverage and timeliness for the vaccines studied, against expectations from international evidence. MMR decline and territorial gaps call for disaggregated equity monitoring and better recording of Indigenous status in health records

</details>

## Psychiatry and neurology

### [Plasma pTau217 predicts cognitive decline in de novo Parkinson's disease](https://www.medrxiv.org/content/10.64898/2026.12.01.26369396v1)
*Kazemi, E.; Fiorenzato, E.; Antonini, A. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.01.26369396 v1 · relevance 0.13

- **In one sentence**: In 323 untreated, newly diagnosed Parkinson's patients followed for a median of 9 years, higher baseline plasma pTau217 was associated with faster cognitive decline and a higher hazard of cognitive progression, with the association stronger in amyloid-positive participants.
- **In plain words**: Parkinson's disease often brings memory and thinking problems over time, but doctors cannot yet easily tell early on who will be affected. This study looked at a blood test measuring a form of the tau protein (pTau217) taken at diagnosis, and asked whether it predicted later thinking decline in people who had not yet started treatment. Higher levels were linked to faster decline on a standard cognitive screening test and to about twice the risk of developing cognitive progression.
- **Why it matters**: A simple blood test that flags early cognitive risk could help select people for closer monitoring or future trials, if it holds up. The text reports associations in one cohort, so it does not show that the test can guide individual care or that it causes decline.
- **Background needed**: - Parkinson's disease is best known for movement symptoms, but cognitive decline is a common later problem.
- Tau is a protein that forms abnormal clumps in the brain; pTau217 is a modified form that can be measured in blood.
- Amyloid is another protein linked to Alzheimer's-type brain changes; the study checked results separately for amyloid-positive and amyloid-negative people.
- MoCA (Montreal Cognitive Assessment) is a short screening test scored out of 30; here, scores of 21 or lower on two consecutive visits defined progression.
- Hazard ratio (HR) of 2.02 per standard deviation means roughly double the rate of progression for each standard-deviation increase in the marker.
- "De novo" means newly diagnosed, and "untreated" means no Parkinson's medication at baseline. · level: research-level

<details><summary>Original abstract</summary>

Background: Plasma phosphorylated tau 217 (pTau217) is a potential prognostic biomarker for cognitive decline in Parkinson's disease (PD), but its relevance in early PD remains unclear. Objective: To determine whether baseline plasma pTau217 predicts cognitive decline and progression in newly diagnosed, untreated PD. Methods: We analyzed data from 323 participants with de novo PD enrolled in the Parkinson's Precision Medicine Initiative. All were untreated at baseline and had baseline Montreal Cognitive Assessment (MoCA) scores [&ge;]22. Linear mixed-effects models examined associations between baseline pTau217 and longitudinal cognition, and Cox models examined cognitive progression, defined as two consecutive available post-baseline MoCA scores [&le;]21. Results: Baseline pTau217 was not associated with baseline MoCA score. Over a median 9-year follow-up, higher baseline pTau217 predicted faster MoCA decline ({beta}=-0.188 points/year per standard deviation (SD) higher log10-transformed pTau217; 95% confidence interval (CI), -0.245 to -0.130; P<0.001), across multiple cognitive test outcomes. The association was stronger in amyloid-positive than amyloid-negative participants ({beta}=-0.273 vs -0.081; interaction P=0.003) and remained significant after adjustment for amyloid status. Higher pTau217 was associated with smaller baseline hippocampal volume and remained associated with faster MoCA decline after hippocampal-volume adjustment. Higher pTau217 was associated with twice the hazard of cognitive progression (42 events; hazard ratio (HR)=2.02 per SD; 95% CI, 1.46 - 2.79; P<0.001). The rate of longitudinal pTau217 change did not differ significantly between progressors and non-progressors. Conclusions: In de novo, untreated PD, baseline plasma pTau217 predicted cognitive decline and progression. These findings support further evaluation of pTau217 for early cognitive risk stratification in PD.

</details>

### [Automated kinematic scoring of tool-use pantomime gestures in limb apraxia](https://www.medrxiv.org/content/10.64898/2026.12.01.26369437v1)
*Mulla, D. M.; Buxbaum, L. J.; Wong, A. L. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.01.26369437 v1 · relevance 0.12

- **In one sentence**: A machine learning model trained on 3D upper-limb motion-sensor data from tool pantomime predicted manually coded apraxia scores and separated stroke patients with and without apraxia in a small held-out test sample.
- **In plain words**: Apraxia is a condition, often after a left-brain stroke, where people have trouble using tools skillfully. Doctors usually test it by asking patients to act out using a tool without holding it, and then trained raters watch video and score the movements, which is slow. This study attached motion sensors to patients' arms and hands and used a computer model to predict those human scores from the movement data.
- **Why it matters**: Replacing slow, coarse video scoring with objective measurements could make apraxia testing practical in routine clinical care. The test sample was small (12 people, 3 with apraxia), so the reported accuracy needs confirmation in larger, independent groups before it can be relied on.
- **Background needed**: - Limb apraxia: a disorder of skilled movement, common after left-hemisphere stroke, not explained by weakness alone.
- Tool pantomime: miming how to use an object (e.g., a hammer) with no object in hand; a standard clinical test.
- Manual scoring: trained coders rate videos on yes/no criteria for hand posture, arm posture, movement path, amplitude and timing.
- Kinematics: measurements of how body parts move in space over time; here captured by 8 electromagnetic sensors.
- Machine learning / ridge regression: a statistical method that learns a prediction rule from example data and penalizes overly complex fits.
- Cross-validation and held-out testing: checking performance on data not used to build the model.
- Metrics: r (agreement with human scores), MAE (average error size), AUC (ability to tell groups apart; 1.0 is perfect, 0.5 is chance), sensitivity and specificity. · level: research-level

<details><summary>Original abstract</summary>

Background: Limb apraxia is a common disorder after left-hemisphere stroke characterized by impaired skilled tool use. Apraxia is commonly assessed using tool pantomime, which involves demonstrating how to use tools without holding them. Pantomime performance is typically scored offline from video by trained coders using binary criteria for hand posture, arm posture and trajectory, and amplitude and timing, but manual scoring is too labor-intensive and coarse for routine clinical care. Objective: To develop and validate a machine learning model predicting manually coded praxis scores and identifying apraxia from 3D upper-limb kinematics across 39 tools. Methods: Forty-three chronic left-hemisphere stroke patients (17 with apraxia, 26 without) and 10 healthy controls pantomimed 39 tools with 8 electromagnetic sensors on the ipsilesional left hand and arm, and both shoulders. In a training sample (n = 41), 46 scale-free kinematic features entered an equal blend of a participant-level ridge model summarizing cross-tool movement profiles and 39 tool-specific ridge models. Results: Under training cross-validation, predictions matched manual scores (r = 0.83, MAE = 0.15) and separated stroke patients with versus without apraxia (AUC = 0.91, sensitivity = 0.71, specificity = 0.95). In a held-out test sample (n = 12; 9 stroke, 3 with apraxia), predictions generalized well (r = 0.78, MAE = 0.12, AUC = 0.89; participant-level AUC = 1.00), correctly classifying 8 of 9 stroke patients. Distal hand kinematics carried the largest weights, mirroring manual scores. Conclusions: Tool-pantomime kinematics predict clinical praxis scores in unseen patients, supporting automated, objective apraxia assessment.

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Exploring semantic alignment and faithfulness of small language models in retrieval-augmented generation for patient-informed hearing health questions in Brazilian Portuguese](https://www.medrxiv.org/content/10.64898/2026.12.02.26369313v1)
*Corrale de Matos, H. G.; Pereira, L. D. C.; Alvarenga, K. d. F. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.02.26369313 v1 · relevance 0.06

- **In one sentence**: An exploratory paired study testing whether retrieval-augmented generation (feeding a small language model Wikipedia and/or Wikidata passages) improves semantic alignment, contextual faithfulness, and human-rated validity of answers to hearing-health questions in Brazilian Portuguese.
- **In plain words**: Researchers asked a small, computationally light AI model hearing-health questions written in Brazilian Portuguese, sometimes letting it look up passages from Wikipedia or Wikidata first. They compared the answers with and without that lookup, using automatic scores and human ratings. They found no clear overall benefit from lookup: the effect depended on which source was used and which measure was checked, and no single setup won on every measure.
- **Why it matters**: Small models that run on modest hardware could make health information more accessible, but this study suggests that adding a retrieval step does not reliably improve answers. The authors also note that automatic metrics did not significantly match human ratings after correction, which matters for how such systems are evaluated.
- **Background needed**: - Small language model: an AI text generator with fewer parameters than large commercial models, so it can run on ordinary computers.
- Retrieval-augmented generation (RAG): the model first searches a knowledge source and is given the found text before writing an answer.
- Wikipedia and Wikidata: the first is an encyclopedia of written articles; the second is a structured database of facts.
- Semantic alignment: whether an answer means the same thing as the question's intended answer.
- Faithfulness: whether the answer sticks to the retrieved text rather than adding unsupported claims.
- Paired Bayesian comparison: a statistical method that estimates how likely one condition is better than another for the same questions.
- Masked human rating: raters judged answers without knowing which condition produced them. · level: research-level

<details><summary>Original abstract</summary>

Small language models (SLMs) may offer a computationally accessible approach to providing hearing-health information, but the contribution of retrieval-augmented generation (RAG) to response quality remains unclear. This exploratory paired study compared semantic alignment and contextual faithfulness of SLM responses to patient-informed hearing-health questions in Brazilian Portuguese. An audiologist formulated 60 questions from six terms identified in interviews with patients with hearing loss. Qwen2.5-7B-Instruct generated responses without retrieval (No-RAG), with Wikipedia (RAG-WP), with Wikidata (RAG-WD), and with both sources (RAG-Combined). Evaluation covered question-answer semantic alignment, faithfulness to retrieved context (RAG conditions only), retrieval performance, and human ratings of health information validity and contextual grounding under masked conditions. Paired Bayesian comparisons showed no clear retrieval advantage for Wikipedia or Wikidata. Semantic alignment favoured RAG-WD and RAG-Combined over No-RAG, and RAG-Combined over RAG-WP, with no clear advantage of RAG-Combined over RAG-WD. Contextual faithfulness favoured RAG-WP and RAG-Combined over RAG-WD, with no demonstrated difference between RAG-WP and RAG-Combined. Human ratings of health information validity and contextual grounding were descriptively higher in the RAG conditions than in No-RAG. Associations between automated metrics and human ratings were not statistically significant after correction. Findings suggest that the contribution of RAG to SLM-generated responses in Brazilian Portuguese depends on the knowledge source and the outcome assessed. No single configuration demonstrated superiority across all outcomes. Evaluation of hearing-health responses may integrate retrieval measures, semantic alignment, contextual faithfulness, and human assessment.

</details>

### [Whose Voice Is the History? Ambient AI Scribes and the Framing of Emergency Department Histories](https://www.medrxiv.org/content/10.64898/2026.11.30.26369324v1)
*Preiksaitis, C. M.; Schoeffler, A.; Morey, J. et al.* · `health informatics` · medRxiv doi:10.64898/2026.11.30.26369324 v1 · relevance 0.03

- **In one sentence**: A retrospective Stanford emergency department study finds that ambient AI scribes shifted how patient histories word negative findings and patient reports, with replication at Mayo Clinic showing partly different wording patterns.
- **In plain words**: Doctors increasingly use AI tools that listen to visits and draft the clinical note. This study looked at over 100,000 emergency department histories at Stanford and found that notes drafted with AI often wrote things like "reports no" in place of "denies," and clinicians mostly kept that wording when they signed. A similar pattern appeared at Mayo Clinic, though with some differences, and the "reports no" phrasing did not show up there.
- **Why it matters**: Small wording changes in medical records can change how a patient's account is read by later clinicians and in legal or insurance contexts, so it matters whether AI tools quietly alter that language. The paper is observational, so it shows association and a shift in wording, not that patient care was harmed.
- **Background needed**: - A "history of present illness" is the part of a medical note describing the patient's current complaint in their own words, as recalled by the clinician.
- "Ambient AI scribes" are software tools that record a clinical conversation and automatically draft the note.
- "Denies" versus "reports no" is a wording choice: "denies chest pain" frames the denial as the patient's statement, while "reports no chest pain" is a more neutral description of what was reported.
- The study compares notes with and without AI involvement, uses statistical models that account for each clinician, and compares AI drafts, final signed notes and visit transcripts.
- A "retrospective" study analyzes existing records rather than running a trial. · level: intermediate

<details><summary>Original abstract</summary>

Background: Ambient artificial intelligence (AI) scribes are widely deployed, but their effect on the wording of the clinical record, and on clinicians' oversight of it, is unknown. Methods: We conducted a retrospective study of histories of present illness at a tertiary academic emergency department at Stanford. Phrases distinguishing histories with and without ambient AI contribution were identified in notes from February through August 2025 and tested in notes from September 2025 through September 2026 with clinician fixed-effects models. We also compared raw AI drafts, signed notes and visit transcripts in 1,033 encounters. The four primary outcomes were then tested at Mayo Clinic, which uses other ambient AI scribes. Results: Of 107,742 histories by 122 clinicians, 10,120 had AI contribution. These more often framed negative findings as the patient's report ("reports no"; 63.4% vs 2.2%; adjusted difference, 62.4 percentage points; 95% CI, 57.3 to 67.5) and less often used "denies" (15.5% vs 48.9%; -36.7; 95% CI, -40.1 to -33.1). Experience and attribution wording increased (59.5 and 12.5 points), as did plain negation; explicit doubt markers were rare. None of the visit transcripts contained the "reports no" phrasing found in 738 AI drafts, yet about 90% of signed notes retained it. At Mayo Clinic (150 physicians; 176,946 histories), experience and attribution wording also increased (50.0 and 7.7 points), but "denies" decreased less (-10.2 points), giving way mainly to plain negation (14.0 points) rather than "reports no" framing (6.0 points). Conclusions: Ambient AI contribution was associated with differences in how emergency department histories attributed the patient's account: "denies" was largely replaced by plain negation and by "reports no" and experience framing, a convention of the model rather than the clinician, and clinicians kept that framing. With other scribes at Mayo Clinic, experience and attribution framing also appeared, but "reports no" did not.

</details>

## Econometrics and applied economics

Nothing notable this time.

## Economic theory

### [Existence of Dynamic Equilibria in Continuous-Time Heterogeneous-Agent Economies](https://arxiv.org/abs/2612.06193)
*Fabian H\"{o}fer, Felix H\"{o}fer* · `econ.TH` · arXiv:2612.06193v1 · relevance 0.04

- **In one sentence**: The paper proves existence of time-dependent equilibria, for arbitrary initial wealth distributions over an infinite horizon, in a continuous-time single-asset heterogeneous-agent model without aggregate uncertainty, and illustrates this with fixed-asset supply, fiscal, and production examples.
- **In plain words**: This paper is about economies made up of many households that differ in their wealth and income and can save in one asset, with time modeled as a smooth continuum rather than discrete steps. The authors show that, for a broad class of such models without shocks common to everyone, a consistent path of prices and distributions over time exists, starting from any initial spread of wealth. They test this idea on several standard example economies.
- **Why it matters**: Existence results tell us that the models are well posed, so that the equilibrium predictions used for policy analysis are not empty. The text does not say how this compares with prior discrete-time results, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Heterogeneous-agent model: many households differing in wealth, income and patience, interacting through prices.
- Aiyagari-Bewley-Huggett framework: standard setup where households face idiosyncratic income risk and can save in a single asset, often used in macroeconomics.
- Equilibrium: a set of prices and behaviours where markets clear and households act optimally.
- Cross-sectional distribution: how households are spread across wealth levels at a point in time.
- Continuous time: changes happen smoothly over time, described with differential equations.
- Aggregate uncertainty: economy-wide shocks; the paper excludes these.
- Existence proof: showing that a solution exists, not how to compute it. · level: research-level

<details><summary>Original abstract</summary>

We present an Aiyagari-Bewley-Huggett framework to study single-asset heterogeneous-agent economies in continuous time. For a general class of models without aggregate uncertainty, we establish the existence of time-dependent equilibria for arbitrary initial cross-sectional distributions over an infinite time horizon. We showcase our existence result in examples that include standard fixed-asset supply, fiscal, and production economies.

</details>

## Game theory and algorithmic economics

### [Equilibrium or Retrieval? Do LLM Agents Derive or Recall Game-Theoretic Equilibria, and What That Means for Mechanism Design](https://arxiv.org/abs/2612.04366)
*Meet Mehta* · `cs.GT` · arXiv:2612.04366v1 · relevance 0.08

- **In one sentence**: Using "isomorphic twin" versions of classic games (standard wording versus disguised wording with identical numbers and rules), the paper tests whether four LLMs derive game-theoretic equilibria or recall them from familiar game names, and then derives QRE-based mechanisms, including a cooperation subsidy with a proven ceiling, and checks them in a pre-registered test.
- **In plain words**: Large language models can often give the textbook answer to classic strategy games, but it is unclear whether they worked it out from the rules or simply remembered the answer because the game looked familiar. The authors asked the same problems in standard and disguised wording, across four models and about 20,000 questions, and found the models differ: some keep solving when the game is no longer recognisable, while others lose the answer as familiarity drops. The paper also designs a payment scheme for players modelled with a noisy-choice theory (quantal response equilibrium) and reports that this model fits the data poorly, with the scheme overpaying by up to twenty times.
- **Why it matters**: It bears on whether LLM agents can be trusted to reason about incentives in auctions and markets, and on how to design rules for them, which matters if such agents are deployed in those settings. The text reports results from pre-registered studies, but I have only the abstract-level summary, so the strength of the evidence beyond that is not something I can judge here.
- **Background needed**: - Equilibrium: a set of strategies where no player gains by switching alone.
- Vickrey auction: a sealed-bid auction where the winner pays the second-highest bid.
- Cournot duopoly: two firms choosing output quantities at the same time.
- Prisoner's dilemma: a game where individually rational choices can lead to a worse joint outcome; finitely repeated means it is played a fixed number of times.
- Public goods game: players contribute to a shared pot that benefits everyone.
- Quantal response equilibrium (QRE): a model where players make noisy, error-prone choices that are more likely to be better responses; a "precision" parameter measures how sharp that noise is.
- Mechanism design: designing rules or incentives so that players' self-interest produces a desired outcome, such as a subsidy for cooperation.
- Pre-registered: the analysis plan was fixed and published before the data were collected. · level: research-level

<details><summary>Original abstract</summary>

Large language models (LLMs) play textbook games well, but a model can reach the textbook answer in two ways: by deriving it from the rules, or by recognising a famous game and recalling its answer. We separate the two with isomorphic twins. Each question is asked in its standard wording and in disguised wordings with identical numbers, rules and information but no game vocabulary, and every answer is paired with a competence check in the same wording. In four pre-registered studies, four models from four developers answer 20,368 questions about a Vickrey auction, a Cournot duopoly, a finitely repeated prisoner's dilemma and a public goods game. The answer differs by model. Two models solve a Cournot game they no longer recognise and are not fooled by traps that make the textbook answer wrong. A third loses the equilibrium step by step as recognition falls, and gives the textbook answer about five times as often in its standard wording. A fourth loses it as soon as the game's familiar vocabulary goes. In the prisoner's dilemma, recognition retrieves a script of cooperation rather than the equilibrium, and logit quantal response equilibrium (QRE) fails pre-registered calibration for every model. We then derive mechanisms for QRE agents, including a closed-form cooperation subsidy, and prove a ceiling: below the subsidy's halfway point, no regular QRE produces cooperation above one half, at any precision. In a pre-registered test, the subsidy derived from fitted QRE reaches its target in every model but overpays by up to twenty times, and classical theory predicts the response better. The low fitted precision reflected cooperation that QRE cannot represent, not insensitivity to incentives.

</details>

### [GrassmannMP: Grassmann Manifold Learning for Multi-follower Stackelberg Games](https://arxiv.org/abs/2612.05186)
*Qixiu Li, Xiaoyong Li, Xiang Zhu et al.* · `cs.GT` · arXiv:2612.05186v1 · relevance 0.08

- **In one sentence**: GrassmannMP applies per-action SVD-based Grassmann projector features and a linear optimistic (OFUL-style) learner to online learning in multi-follower Stackelberg games, with a high-probability regret bound stated in terms of the feature dimension d_ψ.
- **In plain words**: This paper looks at a leader who must set one strategy against several different followers at once, and who learns over repeated rounds how they will respond. The authors group the followers' responses into a single matrix and compress it onto a low-rank subspace, then run a standard linear learning method on the result. Under several stated assumptions, they prove a performance guarantee and report a 38.05% reduction in cumulative-regret AUC on one pricing game versus the baselines they compared against.
- **Why it matters**: Multi-leader or multi-follower pricing and commitment problems appear in markets and operations, so a way to share structure across followers could matter. The gains are reported only on a small set of simulated games with strong assumptions (exact oracle, exact feature realizability), so the practical reach is uncertain.
- **Background needed**: - Stackelberg game: a leader commits to a strategy first; followers respond optimally to it.
- Online learning and regret: the leader learns over rounds; regret measures how much worse it did than the best fixed choice in hindsight.
- Optimistic linear bandits (OFUL): a standard algorithm that assumes rewards are linear in known features and balances exploring and exploiting.
- Singular value decomposition (SVD): a matrix factorization that finds its most important directions; keeping rank-k means keeping only the top k.
- Grassmann manifold: the space of all k-dimensional subspaces, used here to describe the compressed response structure.
- Sub-Gaussian noise: random noise whose tails decay fast, a common assumption for concentration bounds.
- Newsvendor pricing game: a stylized inventory and pricing market model used as the test case. · level: research-level

<details><summary>Original abstract</summary>

Online learning in Stackelberg games admits near-optimal regret bounds when a single leader interacts with one follower per round. In the multi-player setting, where a leader simultaneously commits against $K$ heterogeneous followers in every round, existing methods typically treat each response in isolation rather than exploiting coalition structure shared across responses. We propose GrassmannMP, which projects the stacked follower-response matrix onto a rank-$k$ subspace via per-action singular value decomposition and runs a linear optimistic learner on the resulting Grassmann projector. Let $d_\psi$ be the dimension of the linear span of the projector features, bounded above by $d_\psi\le n(n+1)/2$ due to their symmetry. Under an exact off-policy response oracle, exact projector-feature realizability, a uniform spectral gap, sub-Gaussian noise, and controlled action-optimization error, we prove a high-probability OFUL guarantee expressed in $d_\psi$, with worst-case dependence $\widetilde O(d_\psi\sqrt{T})$ for fixed problem scales. The Grassmannian intrinsic dimension $k(n-k)$ describes local geometry but does not by itself bound the lifted linear-design rank. Empirically, we evaluate GrassmannMP on the multi-player Newsvendor Pricing Game (NPG) and a one-dimensional Stackelberg game. On the multi-player NPG, GrassmannMP reduces cumulative-regret AUC by $38.05\%$ relative to the baselines, while its per-follower reward variance indicates stable performance across heterogeneous followers. Code is available at https://github.com/TechCloud-x/GrassmannMP.

</details>

## Mathematical finance

### [Optimal Reinsurance Premium Differentiation with Endogenous Classification among Competing Insurers](https://arxiv.org/abs/2612.04902)
*Ruimeng Hu, Byungdoo Kong* · `q-fin.RM` · arXiv:2612.04902v1 · relevance 0.06

- **In one sentence**: A Stackelberg reinsurance-investment game with relative performance concerns studies how a reinsurer should set class-specific premium rates, when maintaining extra pricing classes is costly, and proves finite-population-to-mean-field convergence of optimal pricing policies.
- **In plain words**: This paper looks at how a reinsurer (an insurer of insurance companies) should price its coverage when it can offer only a limited number of price tiers, since each extra tier costs something to run. The reinsurer moves first and the competing insurers respond, with each insurer caring about how it performs relative to the others. The authors show how to compute the best pricing for a finite group of insurers, and that as the group grows large, the answer approaches a simpler limiting version.
- **Why it matters**: The text shows a concrete tradeoff: in a six-insurer example, three price classes capture about 91% of the gain from fully individualized rates, and the best groupings are not always nested as the number of classes grows. This is relevant to how insurers and reinsurers design tiered pricing, though the text does not say how well the model matches real markets.
- **Background needed**: - Reinsurance: an insurer buying insurance for its own risks from another insurer.
- Stackelberg game: a leader (here the reinsurer) commits to a strategy, and followers (insurers) best-respond.
- Relative performance concerns: each insurer's payoff depends on how it compares with peers, not just its absolute result.
- Mean-field limit: an approximation for very large populations in which each player responds to an average behaviour instead of each individual.
- Fixed point: a value that a rule maps back to itself; used here to pin down the average exposure.
- Polyhedral regions and hyperplanes: pieces of the premium space cut out by linear boundaries, over which the objective is a simple quadratic.
- Nonconcave objective: a function that may have several local peaks, so standard optimization can miss the best point. · level: research-level

<details><summary>Original abstract</summary>

We study the optimal degree and structure of reinsurance premium differentiation when maintaining additional pricing classes is costly. In finite-player and mean-field Stackelberg reinsurance--investment games, the reinsurer chooses a pricing policy, consisting of a class capacity (the number of available pricing classes), a classification rule, and class-specific premium rates, anticipating insurers' decisions under relative performance concerns and common claim shocks. We establish constant Stackelberg equilibrium existence under suitable assumptions. For each pricing policy, the follower equilibrium is unique and determined by a scalar fixed point for the average common-insurance exposure, but a change in one class's rate can shift other classes' retentions, so the reinsurer's premium problem is multidimensional, implicitly defined, and potentially nonconcave. For fixed class capacity and classification rule, treating this exposure as an independent coordinate yields a switching-hyperplane arrangement and a covering of a compact premium domain by polyhedral regions with at most quadratic objectives. Recursive facewise optimization computes all maximizing premium-rate vectors on this domain, with arithmetic complexity polynomial in the number of insurers. Under compactness and uniformity conditions, we prove convergence of optimal values and subsequential convergence of optimal pricing policies and associated equilibrium distributions to their mean-field counterparts. This approximation remains valid when class capacity, classification, and premium rates are reoptimized as the population grows, without requiring uniqueness of the mean-field optimizer. In a six-insurer example, three classes capture about 91% of the gain from moving from a common rate to insurer-specific rates, and optimal classifications need not be nested as class capacity increases.

</details>

## Financial markets

### [The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](https://arxiv.org/abs/2612.05866)
*Yiyao Yang* · `stat.AP` · arXiv:2612.05866v1 · relevance 0.08

- **In one sentence**: A difference-in-differences style study using the GPT-4 launch as a shock to 20 crypto assets, finding that LLM-driven trading is associated with tighter spreads but higher flash-crash tail risk, partly mediated by cross-asset algorithmic crowding.
- **In plain words**: The paper asks whether AI language models used by trading firms make markets more fragile. It treats the public release of GPT-4 as a sudden event and compares heavily news-driven digital assets (cryptocurrencies) with less news-driven ones, across 24/7 markets that never halt trading. The authors report that spreads narrowed and prices adjusted faster during news, but sudden crashes became more likely, which they link to many algorithms acting alike.
- **Why it matters**: It speaks to a live policy question about whether widely shared AI models could make markets move in sync and amplify shocks, and it suggests crowding signals could inform risk controls. The text does not show how well the causal design holds up outside this crypto setting, so the findings should be read as a single-market study.
- **Background needed**: - Algorithmic trading: computer programs that buy and sell automatically, often in milliseconds.
- Bid-ask spread: the gap between the best buy and sell prices; narrower usually means cheaper trading.
- Flash crash: a sudden, steep price drop that often recovers quickly.
- Tail risk: the chance of rare, extreme losses.
- Difference-in-differences (triple-difference): a method comparing changes over time between treated and untreated groups to isolate an event's effect.
- Mediation analysis: testing whether one factor (here, algorithmic crowding) explains part of an effect.
- XGBoost and SHAP: a machine-learning model and a tool for explaining which inputs drive its predictions.
- Regime switching and co-crash: statistical states of market stress, and many assets falling together. · level: research-level

<details><summary>Original abstract</summary>

Institutional traders increasingly deploy foundation large language models (LLMs) to parse real-time news and execute low-latency algorithmic strategies, yet shared model architectures risk synchronizing order flows across the market. Exploiting the public launch of GPT4 as an exogenous shock in a 24/7 digital asset market free of trading halts, we employ a triple-difference (DDD) design across 20 major digital assets, comparing news-intensive to news-sparse digital assets during acute information arrivals. We uncover a fundamental efficiency-fragility trade-off: while foundation LLMs compress effective bid-ask spreads and accelerate intraday price discovery during news shocks, they simultaneously trigger a 48.30% surge in intraday flash crash tail risk. Using explainable machine learning, including Extreme Gradient Boosting (XGBoost) and Shapley Additive Explanations (SHAP), along with non-parametric bootstrap mediation, we show that non-linear cross-asset algorithmic crowding mediates 47.22% of the tail-risk amplification, whereas granular order splitting acts as a benign liquidity-provision mechanism. At the systemic level, unsupervised regime-switching and network structure analyses reveal that AI-driven synchronization increases latent contagion-regime occupancy, intensifies cross-group return co-movement, and expands multi-asset co-crash breadth by 54.57%. These findings remain robust to macroeconomic confounders, placebo falsifications, and alternative microstructure specifications. Finally, a friction-adjusted out-of-sample backtest demonstrates that conditioning market-making exposure on real-time crowding signals substantially mitigates flash-crash drawdowns. Overall, model homogeneity in AI trading acts as a novel channel of endogenous systemic fragility, underscoring the need for crowding-aware risk controls.

</details>

### [Regional Integration of Landlocked Small Open Economies: Empirical Evidence from Mongolia, Central Asia and Caucasus](https://arxiv.org/abs/2612.04867)
*Tumendelger Lkhagvasuren, Khorloo Yundendorj* · `econ.GN` · arXiv:2612.04867v1 · relevance 0.04

- **In one sentence**: Using block bootstrap coherence tests, gravity models, product-level complementarity indices, permutation tests and an ex ante simulation, this paper assesses whether landlocked Mongolia is less economically aligned with Caucasus and Central Asian (CCA) economies than they are with each other, separating true regional alignment from shared exposure to global shocks.
- **In plain words**: Small, landlocked Mongolia has to decide whether to deepen ties with its neighbours in the Caucasus and Central Asia, and whether joining a bloc such as the Eurasian Economic Union (EAEU) would help. The paper separates two things that are easy to confuse: economies moving together because they trade with each other, and economies moving together because they are hit by the same outside forces, such as commodity prices. Using trade and economic data from 1990 to 2025, the authors find that Mongolia's business cycles are about as closely aligned with the region as the other members' are with one another, but roughly half of that alignment seems to come from shared commodity and trading-partner exposure.
- **Why it matters**: It offers a more careful way to judge whether a small economy is "ready" for regional integration, by checking whether apparent similarity reflects real regional links or just common shocks. The text does not show how far the findings apply beyond Mongolia and the CCA region, so their wider relevance is uncertain.
- **Background needed**: - Business cycle: the short-term rise and fall of economic activity such as output and employment.
- Co-movement / coherence: how closely two economies' cycles move together over time.
- Gravity model: a standard trade model in which trade between two countries is predicted by their size and distance, and by trade barriers; the paper compares actual trade with this prediction.
- Trade complementarity: how well one country's exports match another country's import needs.
- Commodity dependence: reliance on a few raw-material exports; here mineral fuels, ores and gold make up 91% of Mongolia's exports.
- EAEU (Eurasian Economic Union): a customs and economic bloc of several former Soviet states; Mongolia's 2026 interim agreement with it is simulated.
- Bootstrap and permutation tests: statistical methods that estimate how likely an observed result is by resampling the data.
- Landlocked economy: a country with no sea coast, which makes trade costs and transport routes important. · level: research-level

<details><summary>Original abstract</summary>

Small landlocked economies must decide whether and how to integrate with regional blocs. However, readiness assessments rarely distinguish regional economic alignment from shared exposure to global shocks. This study examines this distinction using Mongolia and eight economies in the Caucasus and Central Asia (CCA). Using IMF, World Bank, and UN Comtrade data for 1990-2025, it combines block bootstrap coherence tests across six business cycle measures, controlling for global and neighboring-country shocks; Poisson pseudo-maximum-likelihood gravity estimation; product-level trade complementarity indices; permutation tests across 36 country pairs; and an ex ante simulation of Mongolia's 2026 interim agreement with the Eurasian Economic Union (EAEU). The results show that Mongolia is not significantly less aligned with the CCA than CCA members are with one another. However, approximately half of this alignment reflects common exposure to commodity prices and major trading partners. Mongolia's exports to the region reach only about one-sixth of the gravity-predicted level, as mineral fuels, ores, and gold, accounting for 91% of its exports, have limited overlap with CCA import demand. Across all 36 country pairs, business cycle co-movement is unrelated to bilateral trade, while trade complementarity declines with commodity dependence. Even preferences comparable to EAEU membership would close only about 18% of Mongolia's export gap. The findings suggest that trade facilitation, standards cooperation, and transport corridors may offer greater benefits to small commodity exporters than customs or monetary union.

</details>

## Signal processing

### [Constant-Modulus Phased-Array Transmit Beamformer Design for Beampattern Matching](https://arxiv.org/abs/2612.06126)
*Berkan Kilic, Kenan Turbic, Slawomir Stanczak* · `eess.SP` · arXiv:2612.06126v1 · relevance 0.08

- **In one sentence**: The paper proposes an iterative algorithm for designing constant-modulus transmit beamformers (phase-only weights) for magnitude-only beampattern matching in phased-array systems, with a claimed guarantee that the whole generated sequence converges to a critical point.
- **In plain words**: Antenna arrays steer radio energy by giving each antenna a particular phase and strength, and designers want the resulting pattern of where energy goes to match a target shape. This paper looks at the practical case where each antenna can only change its phase, not its power level, and where only the overall power pattern matters rather than the exact phases. The authors report an algorithm for this hard problem whose full sequence of steps is shown to settle on a critical point, and say it does much better than a simpler phase-aligned method and comes close to a fully digital multi-antenna benchmark.
- **Why it matters**: Phased arrays are used in radar and wireless communication, and cheap hardware that only sets phases makes this constraint realistic, so better designs there matter. The text does not give the size of the performance gains or the computational cost, so the practical significance beyond the stated comparisons is unclear.
- **Background needed**: - Phased array: many antennas whose signal phases are adjusted to aim energy in chosen directions.
- Beampattern: the map of how much power is radiated in each direction.
- Transmit (Tx) beamformer: the set of phase and amplitude weights applied to the antennas.
- Constant-modulus constraint: each antenna's amplitude is fixed, so only its phase can be chosen.
- Non-convex problem: has many local best points, so standard optimization tools may get stuck.
- Critical point: a point where the optimization has stopped improving locally; it is not guaranteed to be the global best.
- Fully digital MIMO: a benchmark where every antenna has its own independent control, which is more flexible but costlier. · level: research-level

<details><summary>Original abstract</summary>

We address constant-modulus transmit (Tx) beamformer design for magnitude-only beampattern matching in phased-array radar and wireless communication systems. The magnitude-only objective is motivated by the fact that the beampattern synthesis performance depends on the spatial power distribution rather than the phases of the radiated field. The constant-modulus constraint arises in most practical phased-array architectures that implement the Tx beamformer using phase shifters. Together, these features render the problem highly non-convex. Despite the non-convexity, we propose, to the best of our knowledge, the first algorithm whose whole generated sequence provably converges to a critical point of this problem. Numerical results show that the proposed method significantly outperforms a phase-aligned phased-array method in terms of power concentration toward the desired mainlobe regions, while achieving performance close to that of a fully digital multiple-input multiple-output benchmark.

</details>

### [WiFo-MiWorld: Multimodal Sensing and Communication World Model with Wireless Foundation Model](https://arxiv.org/abs/2612.04901)
*Xuanyu Liu, Xiang Cheng* · `eess.SP` · arXiv:2612.04901v1 · relevance 0.08

- **In one sentence**: WiFo-MiWorld is a multimodal world model that combines a pre-trained wireless foundation model with a dynamics backbone, adapted via low-rank updates, to jointly predict RGB images, wireless channel evolution, and embodied trajectories in a shared predictive state space.
- **In plain words**: The paper addresses how a machine might build one internal picture of the physical world from both radio signals and camera images, and use it to predict what happens next. Most existing world models rely mainly on vision and ignore wireless data. The authors pre-train on masked reconstruction and cross-modal alignment, then lightly adapt a dynamics model, and report better multi-task prediction, few-shot generalization, and efficiency.
- **Why it matters**: Joint sensing and communication is a stated goal for next-generation wireless networks and embodied robots, so a model that treats radio channels as part of a world model may be relevant to that area. The text gives only the abstract, so the strength of the reported gains cannot be judged here.
- **Background needed**: - World model: a learned model that predicts how a scene or system will evolve over time.
- Wireless channel: how radio signals change as they travel and reflect, carrying information about the environment.
- Foundation model: a large model pre-trained on broad data and then adapted to specific tasks.
- Masked reconstruction: hiding parts of the input and training the model to fill them in.
- Low-rank updates: a cheap way to adjust a large model by changing only a small number of parameters.
- Few-shot generalization: performing well on new tasks with very few training examples. · level: research-level

<details><summary>Original abstract</summary>

Next-generation wireless networks and embodied intelligent systems increasingly demand deeply integrated sensing and communication to form a unified understanding of the physical world, anticipate its evolution, and support more informed planning and action. However, existing sensing--communication approaches mainly target task-specific fusion or generalizable representation learning, while prevailing world models remain largely vision-centric, overlooking wireless observations and channel dynamics. To bridge this gap, we propose WiFo-MiWorld, a multimodal sensing--communication world model that integrates wireless foundation model priors with a pre-trained dynamics backbone in a shared predictive state space. WiFo-MiWorld first learns predictive multimodal representations through spatiotemporal masked reconstruction and cross-modal alignment, and then adapts the dynamics backbone via parameter-efficient low-rank updates. It learns a predictive world state that supports RGB generation, wireless channel evolution modeling, and embodied trajectory planning. Experiments demonstrate improved multi-task prediction, cross-modal complementarity, few-shot generalization, and transfer across dynamics backbones with favorable computational efficiency.

</details>

## Audio and speech

### [Long-Form Joint Speech and Gesture Synthesis from Text with Diffusion Forcing](https://arxiv.org/abs/2612.05689)
*Sen Yan, \'Eva Sz\'ekely, Jonas Beskow et al.* · `cs.SD` · arXiv:2612.05689v1 · relevance 0.09

- **In one sentence**: Mahjong is a unified flow-matching model that jointly generates long-form speech audio and 3D hand-and-body gestures from text, using a three-tier noise schedule inspired by Diffusion Forcing for stable chunk-wise autoregressive continuation.
- **In plain words**: People use both their voices and their hand and body movements when they talk face to face. This paper presents Mahjong, a system that creates speech sound and matching 3D body gestures together from written text, and aims to keep both coherent over long stretches rather than only short clips. The authors report high speech quality and competitive gesture results in comparisons against other systems, plus consistency across segment boundaries in long outputs.
- **Why it matters**: Long-form, synchronized speech and gesture generation is a hard problem for virtual avatars, digital humans and conversational agents, so the work is relevant to those areas. The text gives no detail on how large the practical gain is, so its significance beyond the reported evaluations is uncertain.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Gesture generation: producing 3D hand and body motion that matches speech.
- Flow matching: a generative modeling method that learns to transform random noise into realistic output.
- Diffusion Forcing: a technique where parts of a sequence receive different amounts of noise, so the model can generate in pieces while staying consistent.
- Autoregressive, chunk-wise generation: producing a long output piece by piece, with each new piece conditioned on earlier ones.
- Style imitation: copying a particular voice or gesture manner from a reference example. · level: research-level

<details><summary>Original abstract</summary>

Humans engaged in face-to-face conversation utilize both speech and gesture for communication, motivating recent research into systems that jointly synthesize speech audio and 3D hand-and-body gesture motion from input text. However, maintaining coherent multimodal generation over extended durations remains challenging. In response, we present Mahjong, a unified flow-matching framework for jointly generating long-form speech and 3D gestures directly from text. We develop a three-tier noise schedule inspired by Diffusion Forcing to enable stable chunk-wise autoregressive continuation. Mahjong also supports voice and gesture-style imitation. Extensive evaluations against nine speech-driven gesture-generation (SDG) systems and two text-conditioned joint speech-and-gesture-generation (TTSG) systems demonstrate high speech quality, strong gesture-generation performance relative to TTSG systems, and competitive gesture synthesis quality and cross-modal alignment compared with SDG systems. Further results show effective voice and gesture-style imitation, stable per-segment generation quality, and temporal continuity at segment boundaries in long-form synthesis.

</details>

### [Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs](https://arxiv.org/abs/2612.06192)
*Haoning Xu, Zhaoqing Li, Shuang Liu et al.* · `eess.AS` · arXiv:2612.06192v1 · relevance 0.08

- **In one sentence**: MSMTP trains a speech language model to predict several acoustic tokens per forward pass by masking spans of speech tokens in place, reporting 1.34-1.77x faster waveform synthesis on SEED-TTS with small word/character error increases on CosyVoice 2 and 3.
- **In plain words**: Speech models that talk by producing audio as a long string of small coded pieces are slow, because they generate one piece at a time. This paper proposes a training method that hides parts of the speech during training so the model learns to guess several upcoming pieces at once. In the authors' tests, this made speech generation about 1.3 to 1.8 times faster, with small increases in mispronounced words and characters.
- **Why it matters**: Faster text-to-speech without a separate helper model could matter for real-time voice assistants and cheaper speech services. The paper's reported gains are measured on specific models and benchmarks, so how well they carry over elsewhere is not established by the text.
- **Background needed**: - Speech language models turn text or context into audio by predicting a sequence of discrete acoustic tokens, each a short code for a tiny slice of sound.
- Autoregressive generation produces one token at a time, so long audio takes many sequential steps.
- Multi-token prediction means having the model output several future tokens in one step, trading some accuracy for speed.
- Speculative or draft-based decoding uses a helper model to propose tokens that the main model then checks; MSMTP claims to avoid this.
- Word error rate and character error rate measure how often a transcript of the generated speech differs from the intended text; lower is better.
- Naturalness scores come from human listeners rating speech quality on a 1-5 scale.
- GPU-hours measure training compute cost. · level: research-level

<details><summary>Original abstract</summary>

Speech language models encode a few seconds of audio as hundreds of acoustic tokens. Predicting several tokens in one forward pass can shorten synthesis, but inserting extra prediction positions during training leaves less room for real speech in each sequence. We introduce Mask-Driven Speech Multi-Token Prediction (MSMTP), which replaces contiguous spans of speech tokens with masks at their original positions. The decoder learns to predict the next real token even where part of its acoustic history is missing. At inference, its native output head predicts up to K+1 tokens from the final real position and K appended masks. The decoder commits those predictions directly and removes the masks from its cache. On VocalNet-8B, four epochs took 116 GPU-hours for MSMTP, 161 for the TiDAR speech adaptation and 467 for the YLKF adaptation (seed 2026). On SEED-TTS English and Chinese, generating up to three speech tokens per forward pass (K=2) accelerated waveform synthesis by 1.34-1.77x over matched autoregressive baselines on an NVIDIA H800. English word and Chinese character error rates rose by 0.25 and 0.10 percentage points on CosyVoice 2, respectively, and by 1.23 and 1.38 points on CosyVoice 3. Mean naturalness scores from five listeners ranged from 4.40 to 4.95 out of five at this setting. MSMTP thus combines lower training cost with faster speech generation in a single model, without a separate draft model or verification stage.

</details>

## Control systems

### [Autonomous navigation of interconnected tethered drones in a partially known environment with obstacles](https://arxiv.org/abs/2612.06188)
*Michele Bolognini, Danilo Saccani, Fabrizio Cirillo et al.* · `cs.RO` · arXiv:2612.06188v1 · relevance 0.12

- **In one sentence**: The paper proposes a two-stage scheme for steering a group of tethered multicopters, combining offline optimal configuration planning with real-time Model Predictive Control that avoids unexpected static obstacles and tether collisions, validated in simulation.
- **In plain words**: Drones linked to each other by a physical cable can stay airborne longer and get power from the ground, but the cable also limits how far they can spread and makes them harder to steer. This paper describes a method that first plans a good formation for the drones in a mapped environment, then uses a fast, constantly recalculating controller to guide them into that formation while avoiding surprise obstacles and keeping both the drones and the cable clear of collisions. The results reported come from computer simulations using realistic drone and cable models.
- **Why it matters**: Tethered drone teams could support longer missions such as monitoring or relaying communication, so safe navigation around unmapped obstacles is a practical problem. The text does not report real-world flight tests, so how well the approach transfers to hardware is not shown here.
- **Background needed**: - Multicopter: a drone with several rotors, like a quadcopter.
- Tether: a cable that carries electrical power and data between drones or from the ground.
- Offline mission planning: computing a plan in advance, before flying, using a known map.
- Model Predictive Control (MPC): a control method that repeatedly predicts the near future from a model of the system and picks the best short sequence of actions, updating as it goes.
- Collision avoidance: keeping drones and the cable away from obstacles and from each other.
- Simulation validation: testing the method in a computer model rather than on physical aircraft. · level: research-level

<details><summary>Original abstract</summary>

Systems of tethered multicopters are multi-copter drones connected one to the other by an electric tether providing energy and communication. They are capturing the interest of researchers and industry due to their versatility and prolonged flight time. The tether enables continuous power supply from ground and fast, reliable, all-to-all communication. Nevertheless, it couples the vehicles, introducing range limitations and challenging control and navigation problems, in particular in presence of obstacles that are not fully known a-priori. To solve these challenges, a new approach based on a combination of off-line and real-time optimization is proposed. An off-line mission planning method is used to find optimal configurations for these peculiar systems in the nominal environment, guaranteeing safety with regards to the presence of the tether and obstacles. Furthermore, an on-line, real-time, reactive tracking algorithm based on Model Predictive Control is presented to bring the system to the aforementioned optimal configuration, coping with the presence of unexpected static obstacles. Such procedure also ensures collision avoidance, both for the vehicles and for the tether connecting them. The mentioned contributions are validated through simulation with realistic models of the drones and tethers.

</details>

### [GridKit: Practical Modeling of Large Power Systems for Adaptive Time Step Integration](https://arxiv.org/abs/2612.04603)
*Luke Lowery, Bart Szymanowski, Jongoh Baek et al.* · `eess.SY` · arXiv:2612.04603v1 · relevance 0.11

- **In one sentence**: The paper shows that an off-the-shelf adaptive-timestep integrator (IDA from SUNDIALS) can speed up phasor-dynamics simulations of large power grids, using smoothed component models validated against PowerWorld on WECC240 and ACTIVSg2000 test cases.
- **In plain words**: Power grids are simulated on computers to predict how voltages and frequencies move after changes such as big new loads or fast-acting electronic controllers. Standard simulators advance time in fixed small steps, which becomes slow when the grid has many fast-changing parts. This paper reports an approach that lets a general-purpose adaptive solver take larger or smaller steps as needed, and says it matches a commercial tool (PowerWorld) on two test grids while running significantly faster.
- **Why it matters**: Simulation speed determines how much of a grid can be studied and how quickly planners can test new loads and inverter controls, which matters as large loads such as data centers grow. The text supports the speed and validation claims only at the level of the abstract; the size of the speedup and the scope of the tests are not given here, so the practical impact is best judged after reading the full paper.
- **Background needed**: - Phasor dynamics: a simplified way to model slow-to-medium power grid behavior by tracking the amplitude and phase of AC waveforms rather than every cycle.
- Inverter-based controls: electronic converters (solar, batteries, some loads) whose fast control loops act on shorter timescales than traditional generators.
- Fixed vs. adaptive time stepping: fixed steps use one size throughout; adaptive methods change step size to match how fast things are changing, saving work when the system is calm.
- Numerical integrator: the software routine that advances a simulation through time; IDA is a solver from the SUNDIALS library, widely used in scientific computing.
- Smoothing: replacing abrupt, switch-like model equations with continuous ones so that adaptive solvers can handle them reliably.
- WECC240 and ACTIVSg2000: standard synthetic test grids used to benchmark power system software. · level: research-level

<details><summary>Original abstract</summary>

Transients on the time scale of inverter-based controls are of interest as the grid experiences a rapid growth of large loads. As a consequence, the wider frequency bandwidth in transient simulations exposes a broad range of dynamics that scale poorly with fixed timestep integration methods. In this work, we demonstrate that off-the-shelf numerical integrators, such as IDA from SUNDIALS high performance computing (HPC) library, can accelerate phasor dynamics simulations for large power systems using the proposed methods. We develop a practical, scalable approach to adaptive timestep simulation via smoothed phasor dynamics models compatible with continuous nonlinear numerical integrators. Validation against PowerWorld on synthetic test cases such as WECC240 and ACTIVSg2000 confirms the correctness of the implementation. Using a solver-agnostic system model and an extensible, component-based approach, we demonstrate that the proposed methods achieve significant performance gains compared to commercial tools.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 33 | 29 | 2 |
| Differential geometry | 32 | 28 | 2 |
| Partial differential equations | 52 | 48 | 2 |
| Harmonic analysis | 38 | 34 | 2 |
| Complex analysis | 6 | 4 | 2 |
| Operator algebras and spectral theory | 15 | 13 | 2 |
| Algebra | 34 | 32 | 2 |
| Representation theory | 23 | 19 | 2 |
| Number theory | 35 | 33 | 2 |
| Algebraic geometry | 19 | 16 | 2 |
| Topology | 33 | 30 | 2 |
| Dynamical systems | 22 | 20 | 2 |
| Combinatorics | 69 | 67 | 2 |
| Numerical analysis | 19 | 17 | 2 |
| Logic and foundations | 7 | 5 | 2 |
| Mathematical physics | 42 | 36 | 2 |
| Optimization and control | 33 | 29 | 2 |
| Statistics theory | 17 | 15 | 2 |
| Statistical methods and applications | 50 | 46 | 2 |
| AI industry news | 50 | 40 | 5 |
| Model architectures and training | 66 | 62 | 2 |
| Machine learning theory | 14 | 11 | 2 |
| Large language models | 74 | 71 | 2 |
| Computer vision | 247 | 244 | 2 |
| Reinforcement learning | 36 | 32 | 2 |
| AI safety and alignment | 44 | 42 | 2 |
| Interpretability | 4 | 2 | 2 |
| AI for mathematics | 13 | 11 | 2 |
| Robotics and embodied AI | 127 | 125 | 2 |
| Security and cryptography | 66 | 63 | 2 |
| Algorithms and complexity | 49 | 45 | 2 |
| Programming languages and formal methods | 54 | 51 | 2 |
| Systems and networking | 37 | 35 | 2 |
| Human-computer interaction | 25 | 23 | 2 |
| Information theory | 28 | 26 | 2 |
| High-energy theory and gravity | 96 | 91 | 2 |
| Statistical physics | 33 | 29 | 2 |
| Condensed matter | 76 | 72 | 2 |
| Particle physics | 62 | 57 | 2 |
| Nuclear physics | 17 | 14 | 2 |
| Quantum information and computing | 108 | 101 | 2 |
| Optics and atomic physics | 41 | 39 | 2 |
| Fluids and plasma | 18 | 13 | 2 |
| Biological physics | 6 | 4 | 0 |
| Climate, atmosphere and Earth | 15 | 13 | 2 |
| Cosmology | 27 | 24 | 2 |
| Galaxies | 49 | 45 | 2 |
| Exoplanets and planetary science | 16 | 14 | 2 |
| High-energy astrophysics | 31 | 27 | 2 |
| Stars and the Sun | 35 | 32 | 2 |
| Chemical physics | 14 | 11 | 2 |
| Materials science | 41 | 38 | 2 |
| Soft matter and polymers | 14 | 11 | 2 |
| AI for chemistry and materials | 14 | 11 | 2 |
| Biochemistry | 25 | 21 | 2 |
| Pharmacology and drug discovery | 12 | 8 | 0 |
| Computational and systems biology | 152 | 147 | 2 |
| Neuroscience | 135 | 132 | 2 |
| Genetics and genomics | 55 | 52 | 2 |
| Cell and molecular biology | 77 | 72 | 2 |
| Immunology and microbiology | 115 | 109 | 2 |
| Cancer biology | 41 | 38 | 2 |
| Ecology and evolution | 79 | 74 | 2 |
| Plant biology | 35 | 29 | 2 |
| Bioengineering and synthetic biology | 37 | 33 | 2 |
| Mathematical biology (arXiv) | 14 | 11 | 2 |
| Epidemiology | 15 | 11 | 2 |
| Infectious diseases | 14 | 10 | 2 |
| Public and global health | 12 | 8 | 2 |
| Psychiatry and neurology | 18 | 14 | 2 |
| Oncology | 6 | 4 | 0 |
| Health informatics and medical AI | 7 | 3 | 2 |
| Econometrics and applied economics | 9 | 6 | 0 |
| Economic theory | 7 | 5 | 1 |
| Game theory and algorithmic economics | 15 | 13 | 2 |
| Mathematical finance | 5 | 3 | 1 |
| Financial markets | 8 | 5 | 2 |
| Signal processing | 29 | 26 | 2 |
| Audio and speech | 13 | 11 | 2 |
| Control systems | 30 | 28 | 2 |

<!-- {% endraw %} -->
