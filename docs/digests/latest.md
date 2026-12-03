# Research digest · 2026-12-03
<!-- {% raw %} -->

New papers posted from about 2026-12-02 to 2026-12-03 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Sparse Perturbation-guided Inference for Dynamic Reconstruction of Cyclic Regulatory Networks from Single-Cell Data](https://www.biorxiv.org/content/10.64898/2026.11.25.769320v1)** (Computational and systems biology): Cells control their genes through networks in which genes switch each other on and off, sometimes in loops. Researchers can knock down individual genes to test cause and effect, but they can only do this for a small subset of genes. This paper describes a computational method, SPIDER, that uses the network structure seen in normal cells to work out causal links in local neighbourhoods and then stitches these pieces into a larger map.
- **[Decoherence-resilient distributed quantum sensing beyond the standard quantum limit](https://arxiv.org/abs/2612.02966)** (Quantum information and computing): Several sensors spread across different locations can work together to measure a shared quantity, such as the average of four phases, more precisely by sharing entangled light. Real environments add noise that erases this advantage and can make the quantum approach worse than ordinary classical measurement. The authors show that a simple local operation at each node keeps a measurable gain: the reported enhancement over the classical limit is about 1.7 to 3.0 dB in their setup.
- **[Torsion, quadratic refinements and covers in four-dimensional gauge theory I: The topological sector at every discrete theta angle](https://arxiv.org/abs/2612.02707)** (Mathematical physics): The paper is about a counting problem in quantum field theory: summing a set of weights over all "flux" configurations of a gauge field on a four-dimensional closed space. The authors evaluate this normalised sum for every discrete theta angle and every such space, expressing it through a Gauss sum built from the space's intersection pattern. The formula was previously known only for simply connected spaces with no torsion, and the paper extends it to the harder case with 2-primary torsion.</plain>
<parameter name="why">A closed formula valid on all four-manifolds, rather than a special class, is useful for checking and comparing gauge theories across spaces. The text says the results are illustrated by hand-worked examples, but it does not say what physical consequences follow, so any wider connection is unclear from the text alone.</why>
<parameter name="background">- A closed oriented four-manifold is a compact four-dimensional space with no boundary, with an orientation.
- Gauge group SU(N)/Z_N: a version of the strong-force-type gauge group with a central quotient; its flux sectors are classified by two-cohomology with Z_N coefficients.
- Discrete theta angle p in Z_{2N}: an integer label that changes the weighting of each flux sector; it is a discrete analogue of the theta angle in gauge theory.
- Pontryagin square: a quadratic operation on Z_N cohomology classes, needed when N is even; it refines the ordinary cup product.
- Torsion in H^2(X;Z): finite-order cohomology classes that do not contribute to rational counts; the 2-primary part is the power-of-two component and is the subtle case.
- Gauss sum: a finite sum of exponentials of quadratic forms, the standard tool for such partition-function evaluations.
- Spin-Z_N structure: a generalisation of spin structure needed for the vanishing condition.
- Intersection lattice: the integer pairing on second cohomology that encodes how two-dimensional surfaces meet.</background>
<parameter name="difficulty">research-level

## Probability

### [Likelihood-based Inference for Multi-species Stochastic Interacting Particle Systems](https://arxiv.org/abs/2612.03975)
*Oliver Nash, Grigorios A. Pavliotis, Nikolas Kantas* · `math.PR` · arXiv:2612.03975v1 · relevance 0.26

- **In one sentence**: Develops likelihood-based inference for multi-species interacting particle systems with species-dependent confining potentials and superlinear, non-symmetric self- and cross-interactions, covering well-posedness, propagation of chaos, identifiability, and asymptotic efficiency of the maximum likelihood estimator in the large-population limit.
- **In plain words**: This paper studies systems where many particles move randomly while being pulled toward a centre and pushed or pulled by one another, with several groups of particles behaving differently. The authors ask when the rules governing these movements can be estimated from full observations of every particle over a fixed time window. They show that the estimation problem is well defined, that large systems behave like a simpler averaged model, and that some parameter combinations cannot be recovered at all, including in some stationary situations.
- **Why it matters**: Estimating interaction rules from observed particle trajectories is a basic problem in statistics of stochastic models, with possible links to modelling of crowds, flocking, or many-agent systems. The text reports theoretical results and numerical illustrations only; any applied relevance beyond that is not stated in the text.
- **Background needed**: - Stochastic differential equations: equations describing motion with random noise.
- Interacting particle systems: many particles whose motion depends on each other.
- Mean-field limit: as the number of particles grows, each particle behaves like one independent particle driven by the average population.
- Propagation of chaos: in that limit, particles become approximately independent.
- Relative entropy: a measure of how different two probability distributions are.
- Likelihood and maximum likelihood estimation: choosing parameters that make the observed data most probable.
- Fisher information: a measure of how much data reveals about a parameter; identifiability asks whether parameters can be uniquely recovered.
- Asymptotic efficiency: the estimator is as precise as theoretically possible for large samples. · level: research-level

<details><summary>Original abstract</summary>

We study parametric inference for multi-species stochastic interacting particle systems, in which several populations of particles evolve under species-dependent confining potentials, self-interactions and cross-interactions. We allow superlinear self-interactions and non-symmetric cross-interactions, and assume that all particles are observed continuously on a fixed time interval. We first prove well-posedness and propagation of chaos at a dimension-free rate, and bound the relative entropy between the interacting system and its mean-field limit uniformly in the number of particles. We then characterise local identifiability through a Schur complement of the Fisher information, which identifies exactly the parameter directions that cannot be recovered, and show that identifiability can fail at stationarity. In the large-population limit, we prove local asymptotic normality of the statistical experiment, and consistency, asymptotic normality and efficiency of the maximum likelihood estimator; the limiting Fisher information is that of independent mean-field particles with the law frozen at the true parameter. Numerical experiments illustrate our results.

</details>

### [Markov equivalence class sizes of affine preferential attachment graphs](https://arxiv.org/abs/2612.04250)
*Rafael Engel, Dominik Schmid* · `math.PR` · arXiv:2612.04250v1 · relevance 0.17

- **In one sentence**: The paper studies how large Markov equivalence classes (sets of causal DAGs indistinguishable from observational data) get in random affine preferential attachment graphs, proving bounded exponential moments under uniform attachment and a phase transition in the expected class size under preferential attachment.
- **In plain words**: In causal inference, a causal map drawn as a network of arrows often cannot be pinned down exactly from data; many different maps fit equally well, and they form a group called a Markov equivalence class. This paper studies how big such groups are when the networks are grown randomly, with new nodes attaching to existing ones either at random or preferentially toward well-connected nodes.
- **Why it matters**: The text shows that for uniform attachment the size of these groups stays controlled in a strong sense, while for preferential attachment the expected size changes behaviour sharply at a threshold. This matters for understanding how much causal structure can be recovered from data in random network models, though the text alone does not say how the results would be used in practice.
- **Background needed**: - Directed acyclic graph (DAG): a network of one-way arrows with no cycles, used to represent cause and effect.
- Markov equivalence: two DAGs are equivalent if they imply the same conditional independence relations, so data cannot distinguish them.
- Equivalence class size: how many DAGs share the same observational fingerprint.
- Preferential attachment: a growth rule where new nodes are more likely to link to nodes that already have many links, producing hub-heavy networks.
- Affine preferential attachment: a family of such rules where the attachment probability is a linear function of degree.
- Exponential moment: the expected value of an exponential of a random quantity; if bounded, the quantity has very light tails.
- Phase transition: a sudden change in behaviour as a parameter crosses a critical value. · level: research-level

<details><summary>Original abstract</summary>

In causal inference, directed acyclic graphs are generally only identified up to Markov equivalence. We study Markov equivalence class sizes for a family of random graphs generated by an affine preferential attachment mechanism. We show that all exponential moments of the Markov equivalence class size remain bounded for a uniform attachment mechanism. For preferential attachment, we establish a phase transition in the asymptotic order of the expected Markov equivalence class size.

</details>

## Differential geometry

### [Left-invariant Codazzi tensor fields on solvable Lie groups are parallel](https://arxiv.org/abs/2612.03660)
*Charif Bourzik, Othmane Dani, Mehdi Nabil* · `math.DG` · arXiv:2612.03660v1 · relevance 0.30

- **In one sentence**: The paper proves that every left-invariant Codazzi tensor field on a connected solvable Riemannian Lie group is parallel.
- **In plain words**: The paper studies a kind of geometric field on curved spaces that have a lot of built-in symmetry, specifically certain smooth "solvable" groups of symmetries. It shows that these fields, which are required to satisfy a particular compatibility condition, never change direction or size as you move through the space: they are "parallel" everywhere. The text given is only the stated goal, so the details of the proof are not available here.
- **Why it matters**: Results of this kind give a clean classification of special tensor fields on a broad family of symmetric spaces, which is the sort of statement researchers use to understand curvature. The abstract alone does not say how it connects to wider applications, so its wider significance is unclear from the text.
- **Background needed**: - Riemannian manifold: a smooth curved space where lengths and angles are measured locally.
- Lie group: a space that is also a group of symmetries, such as rotations or translations, with smooth structure.
- Left-invariant: the object looks the same at every point when viewed through the group's symmetries.
- Solvable: a group built up step by step from simple abelian pieces, a technical class of groups.
- Tensor field: an assignment of a multi-dimensional "measurement" (like a stress or curvature object) to each point.
- Codazzi tensor: a tensor satisfying a symmetry condition on its covariant derivative, linked to hypersurface geometry.
- Parallel: unchanged when transported along the space, i.e. its covariant derivative vanishes. · level: research-level

<details><summary>Original abstract</summary>

The goal of this paper is to prove that every left-invariant Codazzi tensor field on a connected solvable Riemannian Lie group is parallel.

</details>

### [On the L\'evy-Gromov isoperimetric inequality and concentration of measure on K-super Perelman Ricci flows](https://arxiv.org/abs/2612.03015)
*Xiang-Dong Li* · `math.DG` · arXiv:2612.03015v1 · relevance 0.21

- **In one sentence**: The paper proves that the K-super Perelman Ricci flow property is equivalent to the Bakry–Ledoux functional form of the extended Lévy–Gromov isoperimetric inequality on time-dependent Riemannian manifolds, and derives Gaussian isoperimetry and concentration consequences.
- **In plain words**: The paper studies shapes that change over time, where distance and volume evolve under a Ricci flow (a process that smooths out a curved space, like heat spreading out a metal sheet). It shows that a certain curvature-type condition on such an evolving space is equivalent to a version of the Lévy–Gromov isoperimetric inequality, which bounds how small the boundary of a region can be for a given volume. The authors then apply this to show that measure concentrates around its starting shape under an explicit assumption about convergence to equilibrium.
- **Why it matters**: It extends a known result of Bakry and Ledoux from fixed spaces to spaces that evolve under a flow, which is a natural step for geometric analysis. The text does not say how far the results reach beyond this setting, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Riemannian manifold: a smooth curved space in which distances and angles are defined.
- Ricci flow: a process that evolves the metric of a space over time, the tool behind Perelman's proof of the Poincaré conjecture.
- Isoperimetric inequality: a bound relating the volume enclosed by a region to the size of its boundary; the Lévy–Gromov version compares this to a model space with the same curvature bound.
- Curvature condition Γ2 ≥ KΓ: a lower bound on curvature in terms of how a diffusion operator (the Laplacian) behaves, used to control spreading of heat or random motion.
- Concentration of measure: the fact that, in high-dimensional or curved settings, most of a measure sits close to any set of substantial size.
- Semigroup / Witten Laplacian: operators describing diffusion and heat-type evolution, here adapted to time-dependent metrics. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove the equivalence between the \(K\)-super Perelman Ricci flow property and the Bakry--Ledoux functional form of the extended L\'evy--Gromov isoperimetric inequality on time-dependent Riemannian manifolds. This extends the famous result of Bakry and Ledoux on the L\'evy--Gromov isoperimetric inequality from static Riemannian manifolds with $\Gamma_{2}\geq K\Gamma$ to time-dependent manifolds with the dynamic \(K\)-super Perelman Ricci flow property. As an application, we obtain Gaussian isoperimetry and concentration in the initial metric under a fixed probability measure and an explicit convergence-to-equilibrium assumption. We also discuss stationary one-dimensional models and the limits of frozen-time comparison. The proofs are based on the dynamic Bakry--\'Emery--Ledoux semigroup approach, the time-dependent Kato inequality, and the dynamic Bochner formula for the time-dependent Witten Laplacian.

</details>

## Partial differential equations

### [Smooth convergence of the inverse Monge-Amp\`ere flow on Fano manifolds](https://arxiv.org/abs/2612.03687)
*Yi Yao* · `math.DG` · arXiv:2612.03687v1 · relevance 0.19

- **In one sentence**: The paper proves smooth convergence of the inverse Monge–Ampère flow on Fano manifolds to a Kähler–Einstein potential, without assuming anything about holomorphic vector fields, and gives several equivalent convergence criteria.
- **In plain words**: The paper studies a process that gradually reshapes a geometric space, a Fano manifold, step by step over time, so that its shape settles into a special "perfectly balanced" form called a Kähler–Einstein metric. The authors show that, when such a balanced form exists, the process settles smoothly into it. They also show that a key quantity in the process, the Ricci potential, stays bounded from above whether or not the process settles.
- **Why it matters**: Settling a geometric flow smoothly to a canonical shape is a central question in complex geometry, and the paper's main claim is that this works without extra symmetry assumptions. The text does not discuss wider applications, so the connections beyond this area are unclear.
- **Background needed**: - Fano manifold: a complex geometric space with a positive-curvature-type condition, central to algebraic and complex geometry.
- Kähler–Einstein metric: a special geometric shape on such a space whose curvature is uniform in a precise sense.
- Monge–Ampère equation: a nonlinear partial differential equation for a potential function that describes the metric.
- Gradient flow: a process that moves a function steadily downhill along a chosen energy, here the Ding functional.
- Ricci potential: a function encoding how the space's curvature differs from the Kähler–Einstein ideal.
- Holomorphic vector fields: infinitesimal symmetries of the complex structure; the result avoids assuming their existence.
- Smooth convergence: the flow approaches its limit with all derivatives converging, not just the function values. · level: research-level

<details><summary>Original abstract</summary>

On Fano manifolds, the inverse Monge--Amp\`ere flow is the gradient flow of Ding functional. When a Fano manifold admits K\"ahler--Einstein metrics, we show that the flow converges smoothly to a K\"ahler--Einstein potential, without assumptions on holomorphic vector fields. Several equivalent convergence criteria are also given. Whether or not the flow converges, we show that the Ricci potentials $\rho_{t}$ are uniformly bounded above. Our proof is based on a new estimate of the Laplacian of $\exp\rho_{t}$.

</details>

### [Stationary Hamilton--Jacobi Equations on Infinite Locally Finite Networks](https://arxiv.org/abs/2612.04100)
*Zhiheng Wang* · `math.AP` · arXiv:2612.04100v1 · relevance 0.14

- **In one sentence**: The paper studies stationary Hamilton–Jacobi equations on infinite, connected, locally finite metric networks under the Siconolfi–Sorrentino vertex condition, characterizing global viscosity solutions via a discrete functional equation, the Aubry set, critical solutions, and a Busemann-function representation.
- **In plain words**: This is a mathematical study of a type of equation that describes the lowest-cost way to travel across a very large (infinite) network of roads joined at junctions. The authors show that solutions of the equation on the whole network can be reduced to a simpler equation that only involves the junction points. They also show that every solution can be written as a pointwise minimum of simpler building blocks, called Busemann functions, built from paths that trace back through the network.
- **Why it matters**: The results give a fairly complete picture of when global solutions exist and how they are built on infinite networks, which the text presents as an extension of finite-network theory. The text does not state applications, so any wider connection is uncertain from this abstract alone.
- **Background needed**: - Hamilton–Jacobi equation: a equation describing how a best-possible cost or value changes across a space, often linked to optimal control.
- Viscosity solution: a generalized, weak notion of solution used when classical solutions may not exist.
- Metric network: a graph whose edges are line segments with lengths, so points along edges as well as junctions (vertices) matter.
- Locally finite: every vertex has only finitely many edges meeting it.
- Aubry set: a special set of points where the cost of returning to the starting point is zero; here defined through a critical action potential.
- Critical value: the threshold level below which no global solution exists.
- Busemann function: a function measuring how far one point is from "infinity" along a direction, here used as a building block.
- Calibrated path: a path along which the solution's value changes exactly at the rate the equation allows. · level: research-level

<details><summary>Original abstract</summary>

We study stationary Hamilton--Jacobi equations on infinite, connected, locally finite metric networks with the vertex condition of Siconolfi and Sorrentino. Restriction to the vertices identifies global viscosity solutions with solutions of a discrete functional equation, and we prove that global solutions exist precisely at the levels $a\ge c$, where $c$ is a finite critical value. A vertex $x$ belongs to the Aubry set if the critical action potential satisfies $S_c(x,x)=0$. On an infinite network, this infimum need not be attained by a closed walk. When the Aubry vertex set is nonempty, admissible data on it admit a maximal critical extension. A critical solution coincides with this extension if every vertex is the endpoint of a backward path calibrated by that solution and meeting the Aubry set. An example exhibits two distinct critical solutions with the same Aubry data when this recurrence condition fails for one of them. For every $a\geq c$, we represent each global viscosity solution on the whole network as a pointwise minimum of additive translates of Busemann functions obtained from its backward calibrated paths. At $a=c$, the Busemann classes in this formula belong to the compact set of extended static classes.

</details>

## Harmonic analysis

### [Phase retrieval for wavelet transforms in arbitrary dimensions](https://arxiv.org/abs/2612.03844)
*Hartmut F\"uhr* · `math.FA` · arXiv:2612.03844v1 · relevance 0.17

- **In one sentence**: The paper shows that for continuous wavelet transforms on semidirect products R^n ⋊ H with irreducible, square-integrable quasi-regular representations, there exist admissible wavelets whose transform moduli determine a signal up to a unimodular scalar, via an operator recovery condition and a criterion based on the commuting algebra of the conjugation action.
- **In plain words**: Signals are often recorded only by the size of their wavelet coefficients, with the timing information (phase) lost. This paper asks whether the original signal can still be reconstructed from those sizes alone, up to an overall sign or phase factor. The authors show that for a broad family of wavelet setups in any dimension, one can choose a suitable analyzing wavelet so that this reconstruction is possible.
- **Why it matters**: Phase retrieval, recovering a signal from magnitudes only, matters in fields such as optics and signal processing, where phase is hard to measure. The text presents this as a general existence result with a criterion for which wavelets work; it does not claim practical reconstruction methods, so its link to applications is not established by the text.
- **Background needed**: - Wavelet transform: a way of breaking a signal into pieces that are localized in both position and scale (and sometimes rotation), using a shifted and stretched template called a wavelet.
- Phase retrieval: recovering a signal from the magnitudes of its transform alone, losing the phase information.
- Unimodular scalar: a complex number of size one, so the recovered signal is correct up to an overall phase factor that does not change its content.
- Semidirect product: a way of combining two symmetry groups (here translations in R^n and a group H acting on them) into one larger group.
- Admissible vector: a wavelet satisfying the technical condition that makes the wavelet transform invertible.
- Irreducible, square-integrable representation: a group action that cannot be split into smaller pieces and whose matrix coefficients are square-integrable; these are the conditions for a continuous wavelet transform to exist.
- Hilbert-Schmidt operators: a class of well-behaved linear operators on function spaces, the setting in which the recovery condition is stated.
- Dense span: a collection of objects whose combinations can approximate any object in the space arbitrarily closely. · level: research-level

<details><summary>Original abstract</summary>

We consider the phase retrieval problem for wavelet transforms associated to general semidirect products $G = \mathbb{R}^n \rtimes H$. We show that if the associated quasi-regular representation is irreducible and square-integrable, there exists an admissible vector $f \in L^2(\mathbb{R}^n)$ such that every $g \in L^2(\mathbb{R}^n)$ can be recovered up to a unimodular scalar from the modulus $|W_f g|$ of its continuous wavelet transform. This follows from a stronger condition on $f$, called \textbf{operator recovery}, requiring that the conjugation action of $\pi$ on the rank-one operator $f \otimes f$ generates a system with dense span in the space of Hilbert-Schmidt operators on $L^2(\mathbb{R}^n)$. We establish a general criterion characterizing such vectors, based on an explicit description of the commuting algebra of the conjugation action, and show the existence of admissible wavelets that fulfill this condition.

</details>

### [Legendre-Bessel Fourier Analysis and Discrete Translation Symmetry](https://arxiv.org/abs/2612.04206)
*Enrico Celeghini, Manuel Gadella, Mariano A. del Olmo* · `math-ph` · arXiv:2612.04206v1 · relevance 0.15

- **In one sentence**: The paper builds a Fourier framework for finite and infinite trains of phase-weighted, compactly supported translated copies, using normalized Legendre bases on an interval, with spherical Bessel functions as exact transforms of the resulting modes.
- **In plain words**: The paper studies what happens when a simple bump-shaped function is repeated at regular spacing, with each copy multiplied by a phase, and then analyzed by its frequency content. It shows that for a finite number of copies the result is the basic function's spectrum multiplied by a known interference factor, and that for infinitely many copies the frequencies collapse onto a shifted evenly spaced set. The authors also use Legendre polynomials on an interval to define special bump-shaped modes whose frequency transforms are given by known special functions (spherical Bessel functions).
- **Why it matters**: The work offers a unified, explicit set of formulas linking compact support, periodic repetition and orthogonal polynomial bases, and it notes that certain sampled Bessel values give the change of basis between Legendre and Fourier bases. Its broader relevance to applications is not established in the text, so the practical value is best treated as uncertain.
- **Background needed**: - Fourier transform: rewriting a signal in terms of the frequencies it contains.
- Compact support: a function that is nonzero only on a bounded interval.
- Translation symmetry: shifting a pattern by a fixed spacing leaves it looking the same in the repeated sense.
- Dirichlet and Fejér kernels: standard functions describing how sums of repeated waves interfere and concentrate at particular frequencies.
- Dirac comb: an evenly spaced series of spikes; the infinite-train limit concentrates spectrum on such a lattice.
- Legendre polynomials: a family of orthogonal polynomials on an interval, used as an alternative basis to sines and cosines.
- Spherical Bessel functions: standard special functions that arise in wave problems and in this paper as exact Fourier transforms of the modes. · level: research-level

<details><summary>Original abstract</summary>

We develop a unified Fourier and symmetry framework for finite and infinite phase-weighted trains generated by compactly supported functions. For a finite train with spacing $T>0$ between consecutive translated copies, the Fourier transform factorizes into the transform of the elementary function and a shifted Dirichlet factor, while the normalized spectral intensity is modulated by the corresponding Fej\'er kernel. Specializing to the normalized Legendre basis on an interval $[a,b]$, we introduce compactly supported Legendre modes (CSLMs), whose Fourier transforms are given exactly by spherical Bessel functions $j_n(z)$. The finite trains satisfy the discrete translation-character relation up to two explicit boundary terms, which recede to opposite infinities as the number of translated copies increases. In the infinite-train limit, exact translation symmetry restricts the Fourier spectrum to the shifted reciprocal lattice $\{p_r=(2\pi r+\phi)/T\}_{r\in\mathbb Z}$, while the elementary Legendre-Bessel function determines the corresponding spectral amplitudes. At the amplitude and normalized-intensity levels, the Dirichlet and Fej\'er kernels, respectively, converge distributionally to the same shifted reciprocal Dirac comb. The construction extends to arbitrary functions in $L^2([a,b])$ through their Legendre expansions. In the adjacent-profile cases $T=b-a$ and $\phi=0$, the sampled values $\sqrt{2n+1}(-i)^n \,j_n(\pi r)$ are the matrix elements of the unitary change of basis between the normalized Legendre and centered Fourier bases of $L^2([a,b])$. The resulting framework connects compact support, Legendre-Bessel Fourier analysis, finite-train interference, discrete translation symmetry, reciprocal-lattice sampling, and spectral design within a single construction.

</details>

## Complex analysis

### [Fueter--Sce mappings and topological isomorphisms for partial-slice monogenic functions](https://arxiv.org/abs/2612.02687)
*Qinghai Huo, Irene Sabadini, Zhenghua Xu* · `math.CV` · arXiv:2612.02687v1 · relevance 0.11

- **In one sentence**: The paper introduces a "twisted" Fueter--Sce mapping that gives a topological isomorphism between partial-slice monogenic function spaces and monogenic function spaces on balls, spherical shells and exterior domains, and constructs a continuous right inverse for the classical Fueter--Sce mapping when q is odd.
- **In plain words**: This is about a way of turning one family of functions with several variables into another, more rigid family, using rules from Clifford algebra (a generalization of complex and quaternion numbers). The authors define a modified version of a classical transformation, the Fueter--Sce mapping, and show that it matches the two function spaces one-to-one, in a way that keeps their smoothness and topology intact. The classical version of this transformation is generally not one-to-one, so the modified version is a useful alternative.
- **Why it matters**: The text claims a precise, invertible correspondence with continuous inverse, which is a stronger structural statement than the classical non-injective case and clarifies how slice and axial monogenic theories are related. The text does not discuss applications outside pure analysis, so its wider relevance is unclear from this abstract alone.
- **Background needed**: - Holomorphic (complex-differentiable) functions of one complex variable, the setting of classical complex analysis.
- Quaternions and Clifford algebras: higher-dimensional number systems where multiplication is non-commutative.
- Regular / monogenic functions: generalizations of holomorphic functions to Clifford-algebra-valued functions, solving a Dirac-type equation.
- Slice monogenic functions: quaternion-type functions that are holomorphic along every slice through the real axis.
- Partial-slice monogenic functions: a recent framework containing both slice and monogenic functions as special cases.
- Fueter--Sce mapping: a transformation (from 1934 for quaternions, extended by Sce in 1957) that builds regular functions from holomorphic ones.
- Topology of function spaces: compact-open C-infinity topology measures convergence of functions and their derivatives on compact sets.
- Taylor expansions and Kelvin transforms: tools for series expansions and for handling behaviour at infinity, relevant to exterior domains. · level: research-level

<details><summary>Original abstract</summary>

The celebrated Fueter theorem, proved in 1934, constructs axial regular functions of one quaternionic variable from holomorphic functions. This theorem was extended by Sce in 1957 to the case of Clifford algebra valued functions in $\mathbb{R}^{n+1}$ for odd $n$. This two-step construction yields the Fueter--Sce mapping that can be interpreted, in modern terms, as a bridge between the theories of slice monogenic and monogenic functions. The recent concept of partial-slice monogenic functions encompasses both slice monogenic and monogenic functions as special cases. In this paper, we focus on Fueter--Sce mappings and topological isomorphisms within this new framework. We introduce the so-called twisted Fueter mapping, which induces a topological isomorphism of right Clifford modules between the spaces of partial-slice monogenic functions and monogenic functions with a partial-slice structure on any ball, both equipped with the compact-open $C^\infty$ topology. In particular, this mapping establishes a topological isomorphism between slice monogenic and axially monogenic functions on balls in arbitrary dimensions. Unlike the classical Fueter--Sce mapping, which is generally non-injective, our twisted counterpart is invertible with a continuous inverse. We further extend this isomorphism to the corresponding function spaces on spherical shells, including exterior domains as a special case. As a byproduct, we construct a continuous right inverse for the Fueter--Sce mapping in this setting when $q$ is odd. Our results rely on new Taylor expansions for both function classes, the construction of Kelvin polynomial bases, and three fundamental estimates.

</details>

### [The Fox-Wright function in the case m = 3](https://arxiv.org/abs/2612.02702)
*F\'abio Rodrigues Lucas* · `math.CV` · arXiv:2612.02702v1 · relevance 0.07

- **In one sentence**: The paper proves the Craven–Csordas conjecture that the Fox–Wright function f_m has only real negative zeros for m = 3, using an explicit integral representation and Rouché's theorem.
- **In plain words**: The paper studies a special function built from factorials-like terms (Gamma functions) and asks where its zeros, the inputs at which it equals zero, lie. A conjecture from Craven and Csordas says they are always real and negative, and this paper proves that claim for the specific case m = 3. The proof uses a formula that writes the function as an integral and a standard counting tool from complex analysis (Rouché's theorem).
- **Why it matters**: Settling a named conjecture for one case is a concrete step toward the general statement, which the text says would also show a certain sequence is a Laguerre multiplier sequence. The text does not say how far beyond m = 3 the methods extend, so the wider impact is uncertain.
- **Background needed**: - Zeros of a function: input values where it equals zero; the question is whether they are all real and negative.
- Gamma function: a generalization of the factorial to non-integer values.
- Fox–Wright function: a generalized hypergeometric-type special function, indexed by a positive integer m.
- Laguerre–Pólya class: a class of functions whose zeros are all real, a property tied to stability and sign patterns of coefficients.
- Multiplier sequence: a sequence of numbers that preserves real-rootedness when applied to polynomials.
- Rouché's theorem: a complex-analysis result that counts zeros of a function by comparing it with a simpler one on a closed curve. · level: research-level

<details><summary>Original abstract</summary>

Craven and Csordas [3] proposed Conjecture 3.17, which asserts that, for every positive integer $m$, the Fox-Wright function $f_m$ has only real negative zeros, or equivalently, belongs to the Laguerre-P\'olya class of type I. Consequently, the sequence $\{\Gamma(mn+1)/\Gamma((m+1)n+1)\}_{n=0}^{\infty}$ is a meromorphic Laguerre multiplier sequence. In this paper, we prove this conjecture for the case $m=3$. The proof relies on an explicit integral representation of the normalized function and an application of Rouch\'e's theorem.

</details>

## Operator algebras and spectral theory

### [Central sequences and McDuff decompositions of the Thompson group factor](https://arxiv.org/abs/2612.03653)
*Baojie Jiang, Wenming Wu* · `math.OA` · arXiv:2612.03653v1 · relevance 0.20

- **In one sentence**: The paper shows that the commutator-subgroup inclusion of the Thompson group's von Neumann algebras gives an irreducible inclusion of II_1 factors, deducing that intermediate factors are super McDuff and that a certain tensor-product decomposition is trivial, and it answers a question of Kunnawalkam Elayavalli.
- **In plain words**: This paper studies a symmetry-based structure built from the Thompson group, a famous infinite group of puzzle-like transformations, and the algebras of operators that encode it. The authors prove that a particular nested pair of these operator algebras behaves in a very rigid way. From this they conclude that the algebras sitting between the two are "super McDuff," and that one of them cannot be split into a simpler tensor-product piece in the usual way.
- **Why it matters**: The result settles a question posed by Kunnawalkam Elayavalli about the Thompson group's algebra, so it adds a concrete answer to an open problem. Its link to wider interest is limited to this classification question, and the text does not say how it bears on other areas.
- **Background needed**: - Group von Neumann algebra: a way of turning a group into an algebra of bounded operators on a Hilbert space, so group structure becomes algebra structure.
- Thompson group F: an infinite group of piecewise-linear maps of an interval, with a commutator subgroup F' (generated by commutators, i.e., products of the form aba^-1b^-1).
- II_1 factor: an infinite-dimensional-looking but "finite" type of operator algebra with a trace; the hyperfinite II_1 factor R is the most tame one.
- Ultrapower and central sequence algebra: a limit construction along a free ultrafilter on the natural numbers, whose "central" elements commute asymptotically with everything; used to measure how rigid an algebra is.
- McDuff decomposition: splitting an algebra as a tensor product with R; "super McDuff" means this holds robustly for all relevant central-sequence algebras.
- Irreducible inclusion and Jones index: the central-sequence analogue of a subgroup-of-finite-index notion, where the index may be a real number or infinity. · level: research-level

<details><summary>Original abstract</summary>

Consider the Thompson group $F$ and its commutator subgroup $F'=[F,F]$. Let $\mathcal M$ and $\mathcal P$ be the group von Neumann algebras of $F$ and $F'$, respectively. We prove that $\mathcal M'\cap \mathcal P^\omega\subseteq \mathcal P'\cap \mathcal M^\omega$ is an irreducible inclusion of $\mathrm{II}_1$ factors, where $\omega$ is any free ultrafilter on $\N$. For any intermediate von Neumann algebra $\mathcal P\subseteq \mathcal Q\subseteq \mathcal M$, the central sequence algebra $\mathcal Q'\cap \mathcal Q^\omega$ is therefore a $\mathrm{II}_1$ factor, so $\mathcal Q$ is super McDuff. The case $\mathcal Q=\mathcal M$ answers a question of Kunnawalkam Elayavalli. We also show that if $\mathcal Q\cong \mathcal N\vtensor \mathcal R$, where $\mathcal N$ is a $\mathrm{II}_1$ factor and $\mathcal R$ is the hyperfinite $\mathrm{II}_1$ factor, then $\mathcal N\cong \mathcal Q$. Thus $\mathcal Q$ admits no McDuff decomposition. For nested intermediate factors $\mathcal Q_1\subseteq \mathcal Q_2$, the inclusion $\mathcal M'\cap \mathcal Q_1^\omega\subseteq \mathcal M'\cap \mathcal Q_2^\omega$ is irreducible and has Jones index $[\mathcal Q_2:\mathcal Q_1]$, possibly infinite.

</details>

### [Tensor products of the Razak--Jacelon algebra and reduced free group C$^*$-algebras](https://arxiv.org/abs/2612.03081)
*Norio Nawata* · `math.OA` · arXiv:2612.03081v1 · relevance 0.10

- **In one sentence**: The paper shows that tensoring the Razak–Jacelon algebra W with reduced free group C*-algebras C_r*(F_n) gives isomorphic algebras for all n ≥ 2 (via a construction involving a free product with C([0,1])), and deduces the analogous statement for O_2 ⊗ C_r*(F_n).
- **In plain words**: This is about classifying some very large, abstract algebras of operators, the kind of objects used to describe quantum systems and symmetry. The authors ask when two such algebras are actually the same up to renaming, and they show that combining the Razak–Jacelon algebra with free-group algebras of different ranks erases the difference between them. The text does not give the full technical route beyond the stated results.
- **Why it matters**: It settles a question about when free group algebras become indistinguishable after a suitable tensor product, which bears on the broader classification program for C*-algebras. The text does not say how far the result extends beyond the stated cases, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - C*-algebra: a collection of bounded operators (generalised matrices or measurements) closed under addition, multiplication and adjoint, used to model quantum observables.
- Tensor product (⊗): a way of combining two algebras into a larger one, analogous to forming all pairs of entries.
- Free group F_n: the group generated by n symbols with no relations, so its elements are words in those symbols; C_r*(F_n) is its reduced group algebra.
- Isomorphic: structurally identical up to relabelling.
- Simple, nuclear, Z-stable, KK-equivalence: technical regularity and homology-type conditions that define the Razak–Jacelon algebra W; the reader needs only that W is a canonical, very well-behaved building block.
- Trace / tracial state: a averaging rule on the algebra that behaves like integration, here used to match the algebras.
- Free product (*): a way of gluing two algebras together without commuting them.
- O_2: the Cuntz algebra, a standard example of a simple C*-algebra.
- Shlyakhtenko's recent result: a cited external theorem the authors combine with theirs; its details are not in the text. · level: research-level

<details><summary>Original abstract</summary>

Let $\mathcal{W}$ be the Razak--Jacelon algebra, that is, the unique $\mathcal{Z}$-stable simple separable nuclear monotracial C$^*$-algebra that is $KK$-equivalent to $\{0\}$. We show that $\mathcal{W}\otimes C_r^*(\mathbb{F}_{n+1})$ and $\mathcal{W}\otimes ((C_r^*(\mathbb{F}_n), \tau_{C_r^*(\mathbb{F}_n)})*(C([0,1]), \tau_{\mathrm{Leb}}))$ are isomorphic for any $n\in\mathbb{N}$, where $\tau_{C_r^*(\mathbb{F}_n)}$ is the unique tracial state on $C_r^*(\mathbb{F}_n)$ if $n\geq 2$ and the tracial state on $C_r^*(\mathbb{F}_1)=C(\mathbb{T})$ induced by the Haar measure on $\mathbb{T}$ if $n=1$, and $\tau_{\mathrm{Leb}}$ is the tracial state on $C([0,1])$ induced by the Lebesgue measure on $[0,1]$. Combining this result with a recent result of Shlyakhtenko, we see that $\mathcal{W}\otimes C_r^*(\mathbb{F}_{n})$ and $\mathcal{W}\otimes C_r^*(\mathbb{F}_{m})$ are isomorphic for any $n, m\geq 2$. As a corollary, we also show that $\mathcal{O}_2\otimes C_r^*(\mathbb{F}_{n})$ and $\mathcal{O}_2\otimes C_r^*(\mathbb{F}_{m})$ are isomorphic for any $n, m\geq 2$.

</details>

## Algebra

### [Embeddings of simple $n$-Lie algebras into derived central quotients of Cantarini--Kac algebras of type~$S$](https://arxiv.org/abs/2612.03345)
*Luisa M. Camacho, Xinru Cao, Bakhrom A. Omirov et al.* · `math.RA` · arXiv:2612.03345v1 · relevance 0.24

- **In one sentence**: The paper studies when simple n-Lie algebras (algebras with an n-argument bracket) arise as derived central quotients of Cantarini–Kac algebras of type S, via explicit embeddings built from Jacobian and Wronskian brackets, and conjectures a general embedding result.
- **In plain words**: This is about algebraic structures in which the multiplication takes n inputs instead of two, and the question is whether certain simple examples of them can be placed inside a known family of such structures. The authors show that for a class of these algebras the quotient they study is again simple, and they give simplicity criteria for several constructions. They also conjecture that every infinite-dimensional simple example of this kind can be embedded in that family, but the conjecture is not proved here.
- **Why it matters**: It maps out which known simple n-Lie algebras sit inside a common ambient family, which helps organise a classification problem. Its wider significance is unclear from the text alone, and the general conjecture remains open.
- **Background needed**: - n-Lie algebra: a generalisation of a Lie algebra in which the bracket takes n arguments rather than two.
- Simple algebra: one with no nontrivial ideals (no proper sub-structures closed under multiplication by anything in the algebra).
- Derived central quotient: a smaller algebra obtained by factoring out a central part and then taking the derived (commutator-generated) subspace.
- Jacobian and Wronskian brackets: specific n-argument brackets built from determinants of partial derivatives, here defined using commuting derivations on a commutative ring.
- Embedding: an injective structure-preserving map placing one algebra inside another.
- Formal power series ring K[[x_1,...,x_n]] and its fraction field K. · level: research-level

<details><summary>Original abstract</summary>

It is established that for every unital simple generalized Poisson $n$-Lie algebra $\mathcal{GP}$ ($n\geq 3$), its derived central quotient is a simple $n$-Lie algebra. We realize the underlying $n$-Lie algebra of $\mathcal{GP}$ as a subalgebra of the Jacobian algebra $\mathcal S=\mathbb K[[x_1,\ldots,x_n]]$, where $\mathbb K$ is the fraction field of the underlying commutative algebra. This realization induces an embedding of the derived central quotient into $\mathcal S/\mathbb K$. For a nonzero weighted Jacobian and Wronskian brackets defined by commuting derivations on a unital commutative domain, we show that the associated Poisson or generalized Poisson $n$-Lie algebra is simple precisely when the weight is invertible and the domain has no nonzero proper ideal invariant under all the defining derivations. A simplicity criterion is obtained for Pozhidaev's monomial algebras. The resulting simple algebras, the $(n+1)$-dimensional vector product algebra $O^n$, and the Cantarini--Kac algebras of types $W$ and $SW$ all admit explicit embeddings into algebras of type~$S$. For each $m\geq1$, the Wronskian construction with $m$ fixed columns yields a family of simple $n$-Lie algebras. The corresponding Jacobian construction never yields a simple $n$-Lie algebra on the full coefficient algebra. Every embedding of a simple $n$-Lie algebra $\mathcal L$ into an algebra $\mathcal S$ of type~$S$ induces an embedding of $\mathcal L$ into the derived central quotient of $\mathcal S$. In view of the embeddings above, we conjecture that every infinite-dimensional simple $n$-Lie algebra over an algebraically closed field of characteristic zero embeds into the derived central quotient of a Cantarini--Kac algebra of type~$S$.

</details>

### [Leaf-restriction Hopf algebras on reduced forests and nested cumulants](https://arxiv.org/abs/2612.03509)
*Xing Gao, Yong Yu* · `math.CO` · arXiv:2612.03509v1 · relevance 0.19

- **In one sentence**: The paper builds leaf-restriction Hopf algebras on reduced forests with local admissibility bounds, gives a coassociativity criterion and a cancellation-free antipode formula, and applies them to recover nested cumulants and bound their filtered degree under approximate factorization.
- **In plain words**: This is a piece of abstract algebra about how to break down tree-shaped structures into smaller pieces in a consistent way. The authors define a set of such "leaf-restriction" operations on forests, with limits on which groupings of leaves are allowed. They use this framework to recover nested cumulants, which are quantities that describe how random variables are entangled, and they bound how large these quantities can be under an approximate independence assumption.
- **Why it matters**: The work gives a structured, algebraic way to organize nested cumulants through tree combinatorics, which may be useful to researchers in probability and combinatorial algebra. The text does not show how far the approach extends beyond the cases treated, so its wider reach is unclear.
- **Background needed**: - Hopf algebra: an algebra with a compatible way of splitting elements (coproduct) and an antipode map; used to organize combinatorial structures.
- Rooted/reduced forest: a collection of tree-shaped graphs, with a reduction convention that removes certain trivial parts.
- Coassociativity: a consistency condition requiring that repeated splitting gives the same result in any order.
- Primitive elements: elements whose splitting is trivial, which here form a basis generating the algebra.
- Cumulants: quantities derived from moments of random variables that measure joint dependence; "nested" means they depend on a hierarchy of groupings.
- Approximate factorization: an assumption that joint behavior nearly splits into independent parts, used to bound the sizes of cumulants. · level: research-level

<details><summary>Original abstract</summary>

We construct leaf-restriction Hopf algebras on reduced forests subject to local admissibility bounds, without contracting edges, and characterize coassociativity by an explicit compatibility condition. Admissible leaf partitions yield a cancellation-free antipode formula and a basis of the space of primitive elements that freely generates the Hopf algebra as a commutative algebra. The maximum admissible block number $\mathcal N_\lambda(\tau)$ determines the reduced-coproduct depth of $\tau$ and satisfies a recursion for reduced and mixing trees. As an application, we recover nested cumulants by evaluating the primitive elements associated with the blocks of admissible leaf partitions. Under approximate factorization, we bound the filtered degree of each such value in terms of the leaf degrees and the maximum admissible block number.

</details>

## Representation theory

### [Quantum determinant, generalized Verma modules and the Grassmanian $O_{q}(Gr(4,2))$](https://arxiv.org/abs/2612.04165)
*Arnab Bhattacharjee, Petr Somberg* · `math.QA` · arXiv:2612.04165v1 · relevance 0.11

- **In one sentence**: The paper builds a quantum deformation of the determinant for the quantum Grassmannian O_q(Gr(4,2)), shows its powers are singular vectors in quantum generalized Verma modules for U_q(sl_4), and uses quantum Weyl algebras and a quantum jet operator to realize associated equivariant quantum differential operators.
- **In plain words**: This is a pure mathematics paper about a "quantum" version of the familiar determinant of a 2×2 grid of numbers, set up in the algebra that describes the space of 2-planes in 4-dimensional space. The authors define a quantum determinant and its powers, and show they fit into a specific algebraic structure called quantum generalized Verma modules. When the quantum parameter is set to 1, the construction reduces to the ordinary 2×2 determinant and its powers.
- **Why it matters**: The work extends classical constructions from conformal and almost quaternion geometry in dimension 4, which is the motivation stated in the text. Its connection to those geometric applications is only suggested by the abstract, so the wider significance is uncertain from this text alone.
- **Background needed**: - Determinant of a 2×2 matrix: a single number computed from four entries, which measures how a matrix scales area.
- Grassmannian Gr(k,n): the space of k-dimensional subspaces of an n-dimensional space; here 2-planes in 4-dimensional space.
- Quantum group U_q(sl_4): a deformed version of the symmetry group of 4-dimensional linear transformations, with a parameter q that equals 1 in the classical case.
- Quantum (coordinate) algebra: a noncommutative version of polynomial functions on a space, where the order of multiplication matters.
- Verma module and singular vector: standard representation-theory objects; a singular vector is a special element that is annihilated by the raising operators, roughly a "highest-weight" building block.
- Weyl algebra and differential operators: algebras of operators combining multiplication and differentiation, used here in quantum form.
- Jet operator: an operator tracking higher-order derivatives of a function at a point. · level: research-level

<details><summary>Original abstract</summary>

Motivated by the classical constructions in conformal and almost quaternion geometry in dimension $4$ related to the $(2,2)$-Grassmanian, we study several aspects of its quantum analogue. In particular, we construct explicit quantum deformation of the determinant polynomial associated to the symmetry of the quantum Grassmannian $O_{q}(Gr(4,2))$. The corresponding element $O_{\det}$, known as the quantum determinant, and its powers are realized in terms of quantized root vectors and shown to form singular vectors in quantum generalized Verma modules of scalar type for $U_q(\mathfrak{sl}_4)$ and its quantum parabolic subalgebra. The $q$-dependent families specialize to the determinant of $2\times2$ matrix and its powers in the classical limit $q \to 1$. The quantum generalized Verma modules are then realized in a family of quantum Weyl algebras $W^q_{O_q(Gr(4,2))}$ on the quantum opposite nilradical, and together with the infinite quantum jet operator allow explicit realization of associated dualized $q$-family in terms of $U_q(\mathfrak{sl}_4)$-equivariant quantum differential operators.

</details>

### [Tensor Triangular Geometry for the Higher Verlinde Category $\mathbf{Ver}_8^+$](https://arxiv.org/abs/2612.02509)
*Andrew Aguilar, Wolfgang Allred, Charlie Magland et al.* · `math.RT` · arXiv:2612.02509v1 · relevance 0.11

- **In one sentence**: The paper computes the Balmer spectrum and support theory of the stable category of the higher Verlinde category Ver_8^+ (and Ver_8), showing via a finite-dimensional special biserial algebra model and its stable AR-quiver that the spectrum is Proj of the cohomology ring, with a comparison to the Klein four group.
- **In plain words**: This paper studies a mathematical category, a collection of algebraic objects with a way of combining them, that arises from quantum-style symmetry. The authors show that this category can be described as the module category of a small finite-dimensional algebra, which is of tame type (its objects fall into manageable families). They use the structure of its stable AR-quiver, a diagram of how objects relate, to build a geometric "map" of the category and show it matches the projective spectrum of its cohomology ring.
- **Why it matters**: It gives a fully worked example of tensor triangular geometry, a framework that treats algebraic categories as if they were spaces, beyond the cases where this was already known. The comparison with the Klein four group offers a concrete reference point, though the text does not say how far this extends to other categories.
- **Background needed**: - Tensor triangular geometry: a program that assigns a "space" (the Balmer spectrum) to a category with a tensor (product-like) operation.
- Balmer spectrum: the set of prime ideals of the category, which plays the role of points in that space.
- Module category / finite-dimensional algebra: a category whose objects are representations of a finite set of matrix-like rules.
- Tame representation type: the objects can be classified in continuous families that are still manageable, sitting between finite and wild types.
- Special biserial algebra: a particular class of algebras whose representations are built from strings and bands.
- AR-quiver (Auslander–Reiten quiver): a directed graph whose vertices are indecomposable objects and whose arrows show near-split relations.
- Cohomology ring and Proj: a graded ring of invariants and its associated geometric space of homogeneous prime ideals.
- Klein four group: a small finite group of order 4, used here as a standard comparison example.
- Verlinde category: a category built from quantum group symmetry, with Ver_8^+ a specific member. · level: research-level

<details><summary>Original abstract</summary>

We study the Balmer spectrum and support theory of the stable category $\underline{\mathbf{Ver}}_{8}^+$. We describe $\mathbf{Ver}_8^+$ as $\operatorname{mod} \mathcal{A}$ for $\mathcal{A}$ a finite-dimensional special biserial algebra, which makes it of tame representation type. We then construct the stable AR-quiver, which provides a rich enough structure that the central cohomological support $\mathcal{V}(-)$ satisfies the tensor product property. With $\mathcal{V}(-)$ a support datum, we show that the Balmer spectrum $\operatorname{Spc} \underline{\mathbf{Ver}}_8^+ \cong \operatorname{Proj} \operatorname{H}^*(\mathbf{Ver}_8^+)$ and extend this to the spectrum of $\underline{\textbf{Ver}}_8$. Finally, we provide insight into this result by comparison with the tensor triangular geometry of the Klein four group.

</details>

## Number theory

### [Universal modularity conjectures for elliptic modular forms: obstructions](https://arxiv.org/abs/2612.04287)
*Catherine Hsu, Alice Pozzi, Carl Wang-Erickson* · `math.NT` · arXiv:2612.04287v1 · relevance 0.22

- **In one sentence**: The paper formulates a universal modularity conjecture for p-adic Hecke algebras of weight k≥2 elliptic modular forms at squarefree levels N (with Γ1(N) structure), stated as an isomorphism from a Galois-representation moduli ring up to specified obstructions tied to the fundamental class of the modular curve, and develops ramified local deformation theories plus a moduli stack of Galois representations.
- **In plain words**: This is a research paper in number theory about the link between two ways of describing symmetric functions on curves: modular forms, and the Galois representations (symmetry actions on equations' solutions) attached to them. The authors propose a general conjecture that these two descriptions match exactly, except for a few specified exceptions, and they build the mathematical tools needed to state it. The text presented here is only the abstract, so it does not show any proofs or verified results.
- **Why it matters**: Modularity results connecting modular forms and Galois representations have been central to modern number theory, and a conjecture that holds without excluded cases would be a notable framework. The stated obstructions and the construction of a moduli stack are the parts that could matter for later work, but the abstract alone does not show how much of the conjecture is proven.
- **Background needed**: - Modular forms: highly symmetric complex functions with rich arithmetic structure; "weight" and "level" describe their symmetry type and complexity.
- Hecke algebra: a ring of operators acting on modular forms; its "eigensystems" are the numerical signatures a form leaves behind.
- Galois representations: ways the symmetry group of number fields acts on vector spaces, encoding solutions of polynomial equations.
- p-adic numbers (Z_p): a number system that measures divisibility by a prime p; used to study congruences modulo powers of p.
- Deformation theory: the study of how a mathematical object can be varied in families; a moduli ring/stack parametrizes such families.
- Modular curve: the geometric space on which modular forms live. · level: research-level

<details><summary>Original abstract</summary>

We formulate a modularity conjecture for Hecke algebras $\mathbf{T}$ over $\mathbf{Z}_p$ of elliptic modular forms of weight $k\geq 2$ and levels as deep as $\Gamma_1(N)$, where $N$ is a squarefree positive integer relatively prime to $p$. The conjecture proposes that a surjective map from $R$ to $\mathbf{T}$ is an isomorphism, up to specified obstructions, where $R$ is a moduli ring for Galois representations. The conjecture is said to be "universal" in the sense that there are no excluded congruence classes of Galois representations or Hecke eigensystems. The obstructions are related to the absence of the Hecke eigensystem of the fundamental class of the modular curve among eigensystems realized by modular forms. The key technical development is the formulation of $\ell$-local deformation theories for two choices of a ramified Hecke operator at each prime $\ell \mid N$. A byproduct of this development is the construction of a moduli stack of Galois representations corresponding to weight $k$ and level $\Gamma_1(N)$ modular forms.

</details>

### [Hasse principles from BSD for small Selmer corank](https://arxiv.org/abs/2612.02859)
*Jean-Louis Colliot-Th\'el\`ene, Alexei N. Skorobogatov* · `math.NT` · arXiv:2612.02859v1 · relevance 0.15

- **In one sentence**: The paper derives Hasse principles for Kummer surfaces and quartic del Pezzo surfaces over Q of Picard rank 1, using Swinnerton-Dyer's method and conditional results that the abstract says became unconditional after a claimed proof of the Birch and Swinnerton-Dyer conjecture for small Selmer corank curves.
- **In plain words**: The paper is about whether certain geometric shapes defined by polynomial equations have a rational solution anywhere, checked locally in every number system and then globally. Earlier results of this kind depended on an unproven conjecture about elliptic curves; the abstract says that conjecture was settled for the relevant cases, which removes that dependence. The authors then establish the check for explicit families of two kinds of surfaces, including an obstruction known as the Brauer-Manin obstruction.
- **Why it matters**: Whether a polynomial equation has rational solutions is a central question in number theory, and the abstract ties the paper to a famous open problem. The abstract's claim that the conjecture was proved by OpenAI is unusual and should be checked against the source, since the text alone does not explain the proof or its verification.
- **Background needed**: - Rational numbers (Q): fractions of whole numbers; the question is whether an equation has solutions in them.
- Hasse principle: a global solution exists if solutions exist locally in every completion of Q (the real numbers and the p-adic numbers).
- Elliptic curve and its Selmer group: a curve's rational points are controlled by a finite-looking group whose size (the "corank") measures how many free directions it has.
- Birch and Swinnerton-Dyer (BSD) conjecture: a famous unproven link between the rank of an elliptic curve and a value of its L-function.
- Brauer-Manin obstruction: an extra arithmetic test that can rule out rational points even when local solutions exist.
- Kummer surfaces and del Pezzo surfaces: classes of algebraic surfaces given by polynomial equations of low degree.
- Picard rank: a count of independent curves on a surface; rank 1 is the simplest case. · level: research-level

<details><summary>Original abstract</summary>

We discuss conditional results on the Hasse principle obtained by Swinnerton-Dyer's method that became unconditional after the proof by OpenAI of the Birch and Swinnerton-Dyer conjecture for elliptic curves over Q of Selmer corank at most 1. The Hasse principle with the Brauer--Manin obstruction is established for explicit families of Kummer surfaces and quartic del Pezzo surfaces of Picard rank 1 over Q.

</details>

## Algebraic geometry

### [Boundary t-structures on derived categories of abelian surfaces. I](https://arxiv.org/abs/2612.02775)
*Alexander Polishchuk* · `math.AG` · arXiv:2612.02775v1 · relevance 0.21

- **In one sentence**: The paper constructs t-structures on the derived category of coherent sheaves on an abelian surface, indexed by real points of the variety LG_A of Lagrangian abelian subvarieties of A×Â, maps each to a mass function in the Thurston boundary of the stability manifold, proves piecewise polynomiality of cohomological rank functions on all of R, and fully describes the Thurston compactification when the Picard rank is 1.
- **In plain words**: The paper studies a geometric object attached to an abelian surface (a two-dimensional higher-dimensional analogue of an elliptic curve, such as a torus-like space with group structure). It builds a family of ways of organising the surface's derived category, parametrised by real points of a space describing special subvarieties, and links each to a 'mass function' at the edge of a space of stability conditions. For surfaces with Picard rank 1 the authors give a complete description of that edge.
- **Why it matters**: Stability conditions and their boundary are a current topic in derived algebraic geometry, and this text connects them to cohomological rank functions, which are a tool from the same circle of ideas. The text does not say how far these results reach beyond abelian surfaces, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Abelian surface: a 2-dimensional compact space with a group law, a higher analogue of an elliptic curve.
- Derived category D^b(Coh A): a bookkeeping framework for sheaves (algebraic families of vector-bundle-like objects) and their extensions, including shifts.
- t-structure: a way of splitting a derived category into a 'heart' behaving like an abelian category.
- Stability condition / Stab: a continuous family of ways to measure objects by a phase and mass; Stab/C is its quotient by the complex-number action.
- Thurston boundary: an edge added to the space of stability conditions, described via 'mass functions', in the sense of the cited arXiv:2011.07908.
- Lagrangian abelian subvariety: a special subgroup of A×Â that is isotropic for a natural pairing.
- Cohomological rank function: an invariant from arXiv:1707.05888 measuring cohomology of twisted sheaves as a function of a real parameter.
- Piecewise polynomial: a function given by polynomial pieces on intervals.
- Picard rank: the rank of the group of line bundles up to equivalence; rank 1 is the simplest non-generic case. · level: research-level

<details><summary>Original abstract</summary>

We construct and study the $t$-structures on the derived category $D^b(\mathrm{Coh} A)$, where $A$ is an abelian surface, associated with the $\mathbb{R}$-points of the variety $\mathrm{LG}_A$ whose $\mathbb{Q}$-points parametrize Lagrangian abelian subvarieties in $A\times\hat{A}$. We show that one can associate with each of them a mass function lying in the Thurston boundary of $\mathrm{Stab}(D^b(A))/\mathbb{C}$, defined in [arXiv:2011.07908]. As a byproduct, we prove piecewise polynomiality of the cohomological rank functions introduced in [arXiv:1707.05888] on the entire $\mathbb{R}$ (still for $\dim A=2$). In the case of Picard rank $1$ abelian surface, we give a complete description of the Thurston compactification of $\mathrm{Stab}(D^b(A))/\mathbb{C}$.

</details>

### [Two proofs of the Choi-van Garrel-Katz-Takahashi conjecture](https://arxiv.org/abs/2612.04048)
*Lutian Zhao* · `math.AG` · arXiv:2612.04048v1 · relevance 0.11

- **In one sentence**: Two sheaf-theoretic proofs (one via Bridgeland wall-crossing from an empty chamber, one via a relative Fourier–Mukai transform on a rational elliptic surface) that the Poincaré polynomial of the moduli space of stable one-dimensional sheaves with Euler characteristic one on a del Pezzo surface is divisible by 1+q+...+q^{w-1}, where w = (-K_S)·β.
- **In plain words**: The paper studies a family of geometric spaces that parametrize certain simple sheaves (think of them as well-behaved bundles of curves) sitting on a smooth del Pezzo surface, a special kind of algebraic surface. It proves a conjecture of Choi, van Garrel, Katz and Takahashi: a polynomial that counts the topology of these spaces always factors with a specific known polynomial. The authors give two independent arguments for this, and the text says the resulting quotient is palindromic with nonnegative coefficients when the space is nonempty.
- **Why it matters**: The text gives a proof of a named conjecture by two different routes, which is what makes it notable for specialists. Its connection to wider areas (such as enumerative counts of curves or mirror symmetry) is not stated in the text, so I cannot say more than that.
- **Background needed**: - Del Pezzo surface: a smooth complex surface with ample anticanonical class; a basic building block in birational geometry.
- Divisor class and effective divisor: ways of choosing curves on a surface, up to equivalence.
- Sheaf / pure one-dimensional sheaf: a generalized bundle on a curve; its moduli space is the space of such objects with fixed invariants.
- Euler characteristic and Poincaré polynomial: numerical and polynomial invariants that record topological information of a space.
- Bridgeland stability and wall-crossing: a way of varying a stability condition and tracking how moduli spaces change at walls.
- Fourier–Mukai transform: a derived-category equivalence that maps sheaves to sheaves on another variety.
- Palindromic polynomial: coefficients read the same forwards and backwards. · level: research-level

<details><summary>Original abstract</summary>

Let $\beta$ be a nonzero effective divisor class on a smooth complex del Pezzo surface $S$, and put $w=(-K_S)\cdot\beta$. We give two sheaf-theoretic proofs that the Poincar\'e polynomial of the moduli space $M_{\beta,1}$ of stable pure one-dimensional sheaves of class $\beta$ and Euler characteristic one is divisible by $1+q+\cdots+q^{w-1}$. When $M_{\beta,1}$ is nonempty, the quotient is palindromic of degree $2p_a(\beta)$ and has nonnegative coefficients. The first proof uses Bridgeland wall-crossing on $S$ from an empty chamber and induction on the discriminant, yielding divisibility for every Euler characteristic coprime to $w$. The second proof uses a relative Fourier--Mukai transform on a rational elliptic surface. Cyclic permutation in the blowup formula forces vanishing at every nontrivial $w$-th root of unity and wall-crossing preserves these zeros as the polarization varies.

</details>

## Topology

### [PL Dowker: Dowker persistent homology of point clouds witnessed by simplicial complexes](https://arxiv.org/abs/2612.03919)
*David Lanners, Adam Onus* · `cs.CG` · arXiv:2612.03919v1 · relevance 0.20

- **In one sentence**: The paper introduces PL Dowker, a computational implementation of Dowker persistent homology that pairs a point cloud with a geometric simplicial complex (such as a mesh), computing the filtration via quadratic programs and distance queries, and proves a new stability result.
- **In plain words**: Data often comes as points sampled from shapes like curves or surfaces, and this paper studies how to measure the shape of relationships between a set of points and such a shape. The authors built a tool that works directly with the underlying line-and-mesh shape rather than only with a sample of points taken from it. They report that this is surprisingly efficient compared with methods that first sample points from the shape.
- **Why it matters**: Many datasets are really higher-dimensional shapes that are only approximated by points, so working with the shape itself could give more faithful topological summaries. The text does not say how it would be applied in practice, and the efficiency claims are given only in general terms.
- **Background needed**: - Persistent homology: a method that tracks holes and loops in a shape across many scales, summarized as a barcode or diagram.
- Dowker persistent homology: a variant that studies the shape of a relation between two sets (for example, which points of one set are "near" which points of the other), rather than a single point cloud.
- Point cloud: a finite set of sampled points in space.
- Simplicial complex: a collection of vertices, edges, triangles and higher analogues glued together, used to represent shapes like meshes.
- Filtration: a nested family of shapes indexed by a growing scale parameter.
- Quadratic program: an optimization problem with a quadratic objective and linear constraints, used here as a computational step.
- Stability result: a guarantee that small changes in the input cause only small changes in the output. · level: research-level

<details><summary>Original abstract</summary>

Dowker persistent homology is a persistent homology (PH) theory of relations, and has emerged as a promising tool to study the shape of interactions of pairs of point clouds. However, modern data is often naturally represented by higher-dimensional structures such as lines and meshes, where point clouds only offer an approximation of the true data. To address this, we introduce PL Dowker: the first implementation of Dowker PH that supports a pair consisting of a point cloud and a geometric simplicial complex. We show that the filtration can be computed by solving a manageable number of quadratic programs and distance queries, and demonstrate that our implementation is surprisingly efficient compared to existing methods which subsample from the geometric simplicial complex. We also prove a new stability result for Dowker PH.

</details>

### [Weak boundedness of characteristic classes for foliated sphere bundles](https://arxiv.org/abs/2612.03386)
*Shuhei Maruyama* · `math.GT` · arXiv:2612.03386v1 · relevance 0.14

- **In one sentence**: The paper proves weak boundedness of the Euler class, and of the Pontryagin classes, for foliated oriented sphere bundles, which yields hyperbolicity of the Euler class and answers a question of Nariman.
- **In plain words**: The paper studies a geometric "twist" number attached to bundles of spheres that are split into leaves of a foliation, a way of slicing a space into parallel surfaces. Earlier work showed some of these twist numbers can grow without bound, and one open question asked whether the Euler class stays controlled in a weaker sense. The authors show it does, in a measured sense, and this also gives the answer to that question.
- **Why it matters**: It settles an open question posed by Nariman and extends a related result on Pontryagin classes to smooth sphere bundles. The text does not show wider applications, so its reach beyond this line of work is unclear.
- **Background needed**: - Foliation: a decomposition of a space into families of disjoint sub-surfaces (leaves) that locally look like parallel sheets.
- Sphere bundle: a family of spheres, one attached to each point of a base space, varying smoothly.
- Characteristic class: a topological invariant (such as the Euler class or Pontryagin classes) measuring how a bundle twists.
- Gromov's boundedness: a measure of how large a class can get when computed from geometric cycles; "bounded" means it cannot grow without limit, and "weakly bounded" is a weaker version of this.
- Hyperbolicity (Gromov sense): a class is hyperbolic if it stays bounded in a suitable norm on cycles, a condition used to rule out certain large values.
- Earlier result: Monod and Nariman showed the Euler and first Pontryagin classes can be unbounded for foliated oriented S^3-bundles. · level: research-level

<details><summary>Original abstract</summary>

Monod and Nariman proved that the Euler class and the first Pontryagin class for foliated oriented $S^3$-bundles are unbounded, and Nariman asked whether the Euler class is hyperbolic in the sense of Gromov. In this paper, we prove the weak boundedness of the Euler class for foliated oriented sphere bundles. As a corollary, we obtain the hyperbolicity of the Euler class, which answers the question of Nariman. We also prove the weak boundedness, and hence the hyperbolicity, of the Pontryagin classes for foliated oriented smooth sphere bundles.

</details>

## Dynamical systems

### [Eliminating Reversible Orbits](https://arxiv.org/abs/2612.02747)
*Shahriar Aslani, Abdol-Reza Mansouri, Daniel Offin* · `math.DS` · arXiv:2612.02747v1 · relevance 0.15

- **In one sentence**: The paper refines the definitions of reversible Hamiltonians and reversible orbits, following Bernard, and shows that adding a generic magnetic Hamiltonian to a classical Hamiltonian removes all reversible orbits from the perturbed system.
- **In plain words**: This paper is about systems that evolve according to fixed physical rules, such as a pendulum or a particle moving under forces, and about special motions in those systems that look the same run forwards or backwards in time. The authors sharpen the definition of these "reversible" motions and show that adding a generic magnetic term to the energy rule of such a system leaves it with no motions of that kind. The provided text is only a short abstract, so the details of the proof and the setting are not visible here.
- **Why it matters**: Reversible orbits are a classical topic in the study of how mechanical systems behave over long times, and removing them is a structural statement about which motions can exist. The text does not say what applications or follow-up results it connects to, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Hamiltonian: an energy function that determines how a mechanical system moves over time.
- Orbit: the path a system traces through its state space (positions and momenta) as it evolves.
- Reversibility: a symmetry where a motion, run backwards in time (with momenta flipped), retraces itself or matches another valid motion.
- Magnetic Hamiltonian: an energy term describing a force like the one a magnetic field exerts on a moving charged particle; "generic" means it is not specially tuned.
- Perturbation: a small added term that changes an existing system. · level: research-level

<details><summary>Original abstract</summary>

We revisit and refine the concept of reversible Hamiltonians and reversible orbits, inspired by Bernard. Furthermore, we show that by adding a generic magnetic Hamiltonian to a classical Hamiltonian, the resulting perturbed Hamiltonian admits no reversible orbits.

</details>

### [Lyapunov Stability of Fornasini--Marchesini Systems: Wiener-Algebra Methods and a Complete $2\times2$ Classification](https://arxiv.org/abs/2612.03115)
*Alain Bourget, Tyler McMillen* · `math.DS` · arXiv:2612.03115v1 · relevance 0.12

- **In one sentence**: The paper gives a necessary and sufficient Wiener-norm condition for Lyapunov stability of two-dimensional Fornasini–Marchesini systems with matrix coefficients, and a complete asymptotic/neutral/unstable classification for 2×2 coefficient matrices via det(I − zA − wB).
- **In plain words**: The paper studies a discrete system where each state depends on its neighbours in two directions, a grid-like recursion, and asks whether it stays bounded when the starting values on the edges are bounded. The authors give a general test for this stability in terms of bounds on certain transfer matrices, and for 2×2 matrices they reduce the question to an explicit algebraic check on a characteristic polynomial. The text also reports an example family where the combined matrix zA+wB is unitary for every unit-modulus z and w, a case where the simple linear-algebra picture is not enough to decide stability.
- **Why it matters**: Two-dimensional recursions appear in image processing, multidimensional filtering and control, so a precise stability test for them is useful to those fields. The abstract only describes the results; I cannot judge from the given text how they compare with existing criteria or how easily the test applies in practice.
- **Background needed**: - Discrete linear dynamical system: a state updated in steps; stability means it does not blow up.
- Two-dimensional (grid) recursion: the state at position (i,j) depends on neighbours at (i−1,j) and (i,j−1).
- Matrix A, B: square arrays of numbers acting on a vector of state values.
- Characteristic polynomial det(I − zA − wB): a polynomial whose zeros locate where the system's behaviour changes.
- Eigenvalues: special numbers of a matrix that govern growth or decay.
- Lyapunov stability: the state stays bounded (no growth) for bounded inputs, though it need not decay to zero; neutral stability sits on the boundary between this and instability.
- Wiener algebra: a space of functions with absolutely summable Fourier coefficients, used here to measure size of transfer matrices.
- Unitary matrix: a matrix that preserves vector lengths; the example uses this property. · level: research-level

<details><summary>Original abstract</summary>

We study Lyapunov stability of two-dimensional Fornasini--Marchesini systems $$ x_{i,j}=Ax_{i-1,j}+Bx_{i,j-1}, $$ where $A,B\in\mathcal{M}_n(\mathbb{C})$, under arbitrary bounded boundary data. For matrices of any size, we establish a necessary and sufficient condition for Lyapunov stability in terms of uniform Wiener-norm bounds on powers of two associated transfer matrices. We then relate these bounds to the contact order and phase variation of critical eigenvalue branches. For $2\times 2$ coefficient matrices, we obtain a complete classification of asymptotic stability, neutral stability, and instability, together with an explicit algebraic criterion involving the characteristic polynomial $\det(I-zA-wB)$. The classification identifies nonlinear phase variation and resonant coupling as distinct mechanisms of instability on the critical spectral boundary. In particular, we exhibit a family of unstable systems for which $zA+wB$ is unitary for every $|z|=|w|=1$.

</details>

## Combinatorics

### [Classification of 24-point spherical $5$-designs on $\Sph^3$](https://arxiv.org/abs/2612.03094)
*Zhuo Cheng, Deyu Yu* · `math.CO` · arXiv:2612.03094v1 · relevance 0.11

- **In one sentence**: The paper proves that any spherical 5-design on the 3-sphere needs at least 24 points, classifies all 24-point examples as unions of four Hopf-fibre hexagons over a regular tetrahedron, and deduces that no 24-point code on S^3 is universally optimal.
- **In plain words**: The paper is about arranging points evenly on the surface of a four-dimensional ball's boundary, the 3-sphere, so that they average out like a perfectly uniform spread up to a certain degree of smoothness. It shows that the fewest points that can do this to degree 5 is 24, and it lists every possible 24-point arrangement. It also uses this to settle a conjecture about whether a particular 24-point packing is the best possible.
- **Why it matters**: The result gives a complete answer for one specific case, namely the smallest possible 5-design on the 3-sphere, and it resolves a named conjecture of Cohn, Conway, Elkies and Kumar. Its wider connections to packing and coding theory are implied by the title's subject matter, but the text itself does not go beyond this case.
- **Background needed**: - Sphere S^3: the set of points at unit distance from the centre in four-dimensional space, which is the natural higher-dimensional analogue of a ball's surface.
- Spherical t-design: a finite set of points on a sphere whose average of any polynomial of degree at most t equals the average over the whole sphere; it is a measure of how evenly points are spread.
- Spherical code: a set of points on a sphere chosen to be as far apart as possible; universally optimal codes are best possible for a broad class of energy functions.
- Hopf fibration: a way of splitting the 3-sphere into circles, each lying over one point of an ordinary 2-sphere; a regular hexagon in a Hopf fibre means six points on one such circle.
- Regular tetrahedron: a four-faced solid with equal edges, here used as the pattern of four base points on the 2-sphere. · level: research-level

<details><summary>Original abstract</summary>

We prove that every spherical $5$-design on $\Sph^3$ has at least $24$ points and give a complete classification of the extremal configurations. Up to orthogonal transformation, every $24$-point spherical $5$-design is the union of four regular hexagons lying in the Hopf fibres over the vertices of a regular tetrahedron in $\Sph^2$. As a consequence, no $24$-point spherical code on $\Sph^3$ is universally optimal, proving a conjecture of Cohn, Conway, Elkies, and Kumar \cite{CohnConwayElkiesKumar2007}.

</details>

### [Smallest Counterexamples for Target Ramsey Numbers](https://arxiv.org/abs/2612.02508)
*Naoki Yoshida* · `math.CO` · arXiv:2612.02508v1 · relevance 0.10

- **In one sentence**: The paper identifies the bowtie as the smallest graph whose target Ramsey number exceeds its ordinary Ramsey number, shows the 3x3 grid has a strict gap, and gives a general lower bound improving the asymptotic ratio for square grids from 4/3 to √17/3.
- **In plain words**: The paper studies a question about how a graph (dots joined by lines) behaves when two-colored: for a given pattern, how many dots are needed to force that pattern in one color. It reports that the bowtie, two triangles sharing a corner, is the smallest example where a specific "target" version of this number is larger than the standard version. It also finds that the 3-by-3 grid is the first square grid with this gap, and that computer checks and a formal proof assistant support parts of the argument.
- **Why it matters**: The paper answers two specific questions posed by Lecomte, so it settles open cases rather than opening a broad new area. The improved ratio bound for square grids is a concrete asymptotic result, but the text does not indicate wider applications.
- **Background needed**: - Graph: a set of vertices (dots) joined by edges (lines).
- Ramsey number: the smallest number of vertices guaranteeing that any two-coloring of edges of a complete graph contains a monochromatic copy of a given graph.
- Target Ramsey number: a variant where the forced pattern is a specific coloring of a given graph's edges, rather than any monochromatic copy.
- Isolate-free: no vertex is left without an edge.
- Strict gap: the target Ramsey number is strictly larger than the ordinary one.
- Bowtie: two triangles sharing one vertex (5 vertices, 6 edges).
- Computer-verified and Lean-checked steps: parts of the proof were confirmed by software and a proof assistant. · level: research-level

<details><summary>Original abstract</summary>

The bowtie, formed by two triangles sharing a vertex, attains both the minimum order and the minimum size among isolate-free graphs whose target Ramsey number exceeds their ordinary Ramsey number. Its ordinary and target Ramsey numbers are 9 and 10, respectively. The first square grid with a strict gap is the $3\times3$ grid. Its ordinary Ramsey number is 12 and its target Ramsey number is at least 14. These results answer two questions of Lecomte. Among graphs with five vertices and six edges, the bowtie is the unique counterexample up to isomorphism. Reproducible computations establish the five-edge cases needed for minimality and the ordinary Ramsey upper bound for the grid. Lean checks a finite lemma for the bowtie upper bound and parts of the lower-bound arguments. A general lower bound for targets of bounded maximum degree gives a strict gap for every sufficiently long two-row ladder and improves the asymptotic lower bound on the ratio of target to ordinary Ramsey numbers for square grids from $4/3$ to $\sqrt{17}/3$.

</details>

## Numerical analysis

### [A Structure-Preserving ALE Finite Element Method with Exact Volume, Mass, and Charge Conservation for Two-Phase Inductionless MHD Flows](https://arxiv.org/abs/2612.03292)
*Shitian Dong, Haiyan Su, Zongze Yang et al.* · `math.NA` · arXiv:2612.03292v1 · relevance 0.21

- **In one sentence**: A structure-preserving ALE finite element scheme for two-phase inductionless MHD flows that is unconditionally energy stable and conserves phase volume, with exactly divergence-free velocity and current density at the discrete level.
- **In plain words**: The paper concerns computer simulation of two electrically conducting fluids that are separated by a moving boundary and interact with a magnetic field. The authors build a numerical method that tracks the moving boundary and keeps key physical quantities, such as the enclosed volume of each fluid and the flow's "no sources or sinks" property, exact at every step of the calculation. The text reports that the scheme is energy-stable for any time step and that numerical experiments show its accuracy and its ability to capture complex interface motion.
- **Why it matters**: Simulations of this kind are used for problems such as liquid metal flows in fusion or metallurgy, where spurious volume loss or unphysical currents can accumulate over long runs. Its relevance beyond this specialist setting is not discussed in the text, so the wider application is uncertain.
- **Background needed**: - Finite element method: splitting a domain into small pieces and solving approximate equations on them.
- ALE (arbitrary Lagrangian–Eulerian) framework: a way to compute on a mesh that can move and deform with a boundary.
- Inductionless MHD: a simplified model of electrically conducting fluids in a magnetic field, where the induced magnetic field is neglected.
- Divergence-free: a condition that a flow has no local sources or sinks, so fluid is neither created nor destroyed.
- Energy stability: a guarantee that the numerical scheme does not spuriously gain energy, so it stays well behaved over time.
- Discontinuous Galerkin (SIPDG): a finite element technique that allows solution pieces to jump across element edges, with a penalty term to control the jumps.
- Backward Euler: a simple, robust time-stepping rule. · level: research-level

<details><summary>Original abstract</summary>

This article develops an energy-stable, structure-preserving arbitrary Lagrangian--Eulerian (ALE) finite element method for the two-phase inductionless magnetohydrodynamics (IMHD) system that preserves volumes and yields exactly divergence-free velocity and current density at the discrete level. Within a Piola-type ALE framework, the method combines divergence-conforming element approximations of the velocity and current density, a symmetric interior penalty discontinuous Galerkin (SIPDG) discretization of the viscous term, and a parametric finite element method for the evolving interface. For temporal discretization, we reformulate the Piola-type ALE material derivative together with the associated geometric terms and apply a backward Euler approximation, yielding a linear discretization of these terms compatible with the kinetic-energy balance. We establish unconditional energy stability for fully discrete scheme, together with exact phase-volume conservation and pointwise divergence-free velocity and current density. Numerical experiments demonstrate the accuracy and conservation properties of the proposed method, as well as the ability to capture complex interface evolution.

</details>

### [Mesh sensitivity and convergence of the finite element material derivative for the Stokes problem](https://arxiv.org/abs/2612.03093)
*Julius Fergy Tiongson Rabago, Hirofumi Notsu* · `math.NA` · arXiv:2612.03093v1 · relevance 0.16

- **In one sentence**: The paper analyzes how finite element solutions of the Stokes flow problem change under mesh perturbations, deriving bounds and convergence rates for the discrete material derivatives of velocity and pressure in arbitrary dimension and order, with Taylor-Hood numerical experiments.
- **In plain words**: The paper studies how a computer simulation of slow, viscous fluid flow changes when the grid of points used to compute it is slightly moved. The authors treat the grid movement as a smooth motion described by a vector field, and they work out how the simulated velocity and pressure respond to that motion. They prove bounds for these responses and show, for well-shaped meshes, how quickly the discrete responses approach the exact continuous ones as the mesh gets finer.
- **Why it matters**: Sensitivity of a simulation to its mesh matters for shape optimization and related design problems, where the mesh must move as the shape changes. The text reports the convergence rates and checks them numerically, but it does not discuss specific applications, so the broader practical impact is unclear from this text alone.
- **Background needed**: - Stokes problem: equations for slow, viscous (thick, sticky) fluid flow, giving velocity and pressure.
- Finite element method: approximating a solution by piecewise polynomials on a mesh of small triangles or tetrahedra.
- Mesh perturbation: moving the mesh vertices, here described by a smooth deformation field.
- Material derivative: the rate of change of a quantity when the underlying material points (here mesh points) are moved.
- Convergence order: how fast the error shrinks as mesh size h decreases; first order means error roughly proportional to h.
- Energy norm and L2 norm: standard ways of measuring the size of an error function.
- Aspect ratio, inf-sup constant: mesh-quality and stability quantities that enter the bounds.
- Taylor-Hood elements: a standard pair of finite elements for Stokes flow. · level: research-level

<details><summary>Original abstract</summary>

We study the sensitivity of finite element solutions of the Stokes problem to mesh perturbations. Following the analysis of linear elliptic equations by He and Huang (2021), we represent mesh perturbations by smooth vector fields that describe the motion of mesh vertices. We derive the finite element equations satisfied by the material derivatives of the discrete velocity and pressure, and establish bounds for these derivatives in terms of the deformation field and its gradient. These bounds hold in any dimension, for arbitrary-order finite element methods on unstructured simplicial meshes, without requiring shape regularity. The dependence on the mesh enters only through the maximum element aspect ratio (the ratio of the element diameter to its minimum height) and the discrete inf-sup constant. We also establish bounds for the derivatives when the deformation fields are nonsmooth but have bounded velocities at the mesh vertices. For the continuous Stokes solution, differentiability of the resolvent yields bounded material derivatives of the velocity and pressure and characterizes them in terms of the deformation field. For shape-regular meshes and sufficiently regular Stokes solutions, the discrete material derivatives converge to their continuous counterparts at first order in the mesh size in the energy norm. This rate is limited by the gradient approximation error of the piecewise-linear mesh velocity. On convex domains, a duality argument yields second-order convergence of the discrete velocity derivative in the square-integrable norm. This result requires only a second-order pointwise approximation bound for the mesh velocity. Numerical experiments using Taylor-Hood elements and both smooth and nonsmooth deformation fields confirm the predicted rates.

</details>

## Logic and foundations

### [Nielsen-Schreier implies choice](https://arxiv.org/abs/2612.02977)
*Matthew A. Niemiro* · `math.LO` · arXiv:2612.02977v1 · relevance 0.12

- **In one sentence**: Working in Zermelo-Fraenkel set theory, the paper uses first cohomology of discrete sets to quantify the axiom of choice, proving that vanishing of abelian cohomology is equivalent to choice (with projectivity of Z[X]), and that the Nielsen-Schreier theorem implies choice.
- **In plain words**: This paper is about the axiom of choice, a standard principle in set theory that lets you pick one element from each set in a collection even when no rule for picking is given. The authors link that principle to a topological-style measurement (first cohomology) of sets viewed as discrete spaces. They report that a certain vanishing condition on this measurement is equivalent to choice, and that a classic group-theory result, the Nielsen-Schreier theorem, implies choice.
- **Why it matters**: The paper claims to settle two older open questions: a conjecture of Blass is disproved, and a problem dating to 1930 is resolved. Its importance rests on whether these claims hold up under expert checking; the text itself does not say how the results have been received. It may connect set theory with algebraic topology and group theory.
- **Background needed**: - Zermelo-Fraenkel set theory (ZF): the standard foundation of mathematics, without the axiom of choice.
- Axiom of choice: the principle that a choice of one element from each set in a family is always possible; it is independent of ZF.
- Discrete space: a set where every point is isolated, with no nearby-point structure.
- First cohomology H^1: an algebraic invariant that measures certain kinds of loops or twisting in a space; here it is computed for discrete sets.
- Abelian group: a group whose operation commutes; Z[X] is the free abelian group on the set X.
- Projective module: an algebraic object with a lifting property, analogous to a free object.
- Free group and Nielsen-Schreier theorem: every subgroup of a free group is itself free. · level: research-level

<details><summary>Original abstract</summary>

In Zermelo-Fraenkel set theory, a set $X$ regarded as a discrete space may possess nontrivial first cohomology. Building on the work of Blass and Diaconescu, we develop elementary techniques to quantify the axiom of choice in $H^1$ and "embed" choice problems into an algebro-topological context. We apply this perspective to settle two old problems. First, we prove that abelian cohomology effectively measures choice over $X$: the vanishing $H^1(X;A) =0 $ for all abelian groups $A$ is equivalent to (1) the axiom of choice over $X$ and (2) projectivity of the abelian group $\mathbb{Z}[X]$. This disproves a conjecture of Blass and recovers his characterizations of choice. Second, we prove that the Nielsen-Schreier theorem (that every subgroup of a free group is free) implies abelian vanishing, hence the axiom of choice. This settles an open problem dating back to 1930.

</details>

### [A definability principle for coherent theories and computability structures in arithmetic](https://arxiv.org/abs/2612.03871)
*Jonathan Sterling, Lingyuan Ye* · `math.LO` · arXiv:2612.03871v1 · relevance 0.10

- **In one sentence**: The paper proves a definability principle in the internal logic of the classifying topos of a coherent theory, and applies it to arithmetic to get Church's thesis for a generic natural-number object, a Lawvere fixed-point object Σ, and an internal second incompleteness theorem.
- **In plain words**: This paper is about a way of doing mathematics in which "every statement is definable" is built into the logic, so that the usual notions of computable and provable can be studied inside that logic. The authors prove such a principle for a broad class of logical theories ("coherent" theories) and apply it to theories of arithmetic. From this they derive, within that setting, versions of Church's thesis (the claim that everything computable is computable by the formal model), Gödel's fixed-point construction, and Gödel's second incompleteness theorem.
- **Why it matters**: The work extends earlier duality axioms for Horn theories used in synthetic computability, and it suggests a structural analogy between synthetic computability and arithmetic. Its relevance to wider logic or computing is not stated in the text, so the significance beyond this framework is unclear.
- **Background needed**: - Coherent theory: a logical theory whose axioms use only certain basic logical operations (finite conjunction, disjunction, existential quantification), used here as a general framework.
- Topos: a mathematical universe with its own internal logic, in which sets and functions can be reasoned about.
- Classifying topos: a topos built so that its internal models of a theory correspond to the theory's models.
- Synthetic computability: an approach that treats computable functions axiomatically inside a logic, rather than through explicit machine models.
- Church's thesis: the claim that every intuitively computable function is computable by a formal model such as a Turing machine.
- Lawvere fixed-point object: an abstract categorical form of the diagonal argument behind Gödel's incompleteness results.
- Löb induction: a principle about provability that underlies the second incompleteness theorem; the "strong" version is a more demanding form.
- Semi-decidable: a property that can be confirmed by a procedure that halts when the property holds, but need not halt otherwise. · level: research-level

<details><summary>Original abstract</summary>

We prove a synthetic definability principle that holds in the internal logic of the classifying topos of any coherent theory, generalising the related duality axioms for Horn theories that have seen recent use in synthetic mathematics. In the case of the classifying topos of a coherent theory of arithmetic, the definability principle substantiates a new analogy between synthetic computability and arithmetic. In particular, we show that its generic model $\mathsf{N}$ in its classifying topos satisfies Church's thesis; we also have a dominance $\Sigma$ of definable propositions, equivalently $\mathsf{N}$-semi-decidable propositions, which satisfies the enumerability axiom $\mathsf{N} \twoheadrightarrow \Sigma^{\mathsf{N}}$ from synthetic computability. This makes $\Sigma$ a Lawvere fixed-point object, corresponding to G\"odel's fixed-point construction. We also prove the second incompleteness theorem for coherent arithmetic via the definability principle, by constructing the internal provability predicate $\square \colon \Sigma \to \Sigma$ and showing it has strong L\"ob induction.

</details>

## Mathematical physics

### [Torsion, quadratic refinements and covers in four-dimensional gauge theory I: The topological sector at every discrete theta angle](https://arxiv.org/abs/2612.02707)
*Louis Hugo Brewis* · `math.AG` · arXiv:2612.02707v1 · relevance 0.19

- **In one sentence**: The paper gives a closed formula for the topological partition function of Z_N two-form gauge theories with discrete theta angle on any closed oriented four-manifold, including manifolds with 2-primary torsion in their second cohomology, and treats odd N and the mod 2 Pontryagin square.
- **In plain words**: The paper is about a counting problem in quantum field theory: summing a set of weights over all "flux" configurations of a gauge field on a four-dimensional closed space. The authors evaluate this normalised sum for every discrete theta angle and every such space, expressing it through a Gauss sum built from the space's intersection pattern. The formula was previously known only for simply connected spaces with no torsion, and the paper extends it to the harder case with 2-primary torsion.</plain>
<parameter name="why">A closed formula valid on all four-manifolds, rather than a special class, is useful for checking and comparing gauge theories across spaces. The text says the results are illustrated by hand-worked examples, but it does not say what physical consequences follow, so any wider connection is unclear from the text alone.</why>
<parameter name="background">- A closed oriented four-manifold is a compact four-dimensional space with no boundary, with an orientation.
- Gauge group SU(N)/Z_N: a version of the strong-force-type gauge group with a central quotient; its flux sectors are classified by two-cohomology with Z_N coefficients.
- Discrete theta angle p in Z_{2N}: an integer label that changes the weighting of each flux sector; it is a discrete analogue of the theta angle in gauge theory.
- Pontryagin square: a quadratic operation on Z_N cohomology classes, needed when N is even; it refines the ordinary cup product.
- Torsion in H^2(X;Z): finite-order cohomology classes that do not contribute to rational counts; the 2-primary part is the power-of-two component and is the subtle case.
- Gauss sum: a finite sum of exponentials of quadratic forms, the standard tool for such partition-function evaluations.
- Spin-Z_N structure: a generalisation of spin structure needed for the vanishing condition.
- Intersection lattice: the integer pairing on second cohomology that encodes how two-dimensional surfaces meet.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Let $X$ be a closed oriented four-manifold and $T$ the torsion of $H^2(X;\mathbb{Z})$. Gauge theories with gauge group $SU(N)/\mathbb{Z}_N$ on $X$ have flux sectors $B\in H^2(X;\mathbb{Z}_N)$ and, for even $N$, discrete theta angles $p\in\mathbb{Z}_{2N}$ that weight $B$ by $\exp(2\pi i\,p\,\mathcal{P}(B)/2N)$, where $\mathcal{P}$ is the Pontryagin square. We evaluate the normalised sum of these weights, the partition function $Z_{N,p}(X)$ of the $\mathbb{Z}_N$ two-form gauge theory, at every level on every $X$: $Z_{N,p}(X)=\varepsilon\,N^{1-b_1}\,|T/\gcd(p,N)T|\,G_L(p)$, where $G_L(p)$ is an explicit Gauss sum of the intersection lattice and $\varepsilon\in\{0,1\}$ vanishes exactly when $p$ and $N$ have the same 2-adic valuation and $X$ admits no Spin-$\mathbb{Z}_N$ structure. For simply connected $X$ with torsion-free cohomology the formula is due to Apte, C\'ordova and Lam. With 2-primary torsion the filtration by torsion classes does not determine the answer, and the proof uses the naturality of the Pontryagin square in the coefficient group. We also treat odd $N$, classify the mod 2 Pontryagin square marked by the torsion classes, and show that the topological sector detects exactly $b_1$, $b_2$, $\sigma \bmod 8$, $T$ and a 2-adic height of $w_2(X)$, which takes every value. All results are illustrated by examples worked by hand.

</details>

### [The Semi-Infinite Ising Model Revisited: Sharpness of the Surface Phase Transition and Exponential Decay of Truncated Correlations off Criticality](https://arxiv.org/abs/2612.03704)
*Hao Ge, Xinyi Li, Wenjiu Mei et al.* · `math.PR` · arXiv:2612.03704v1 · relevance 0.14

- **In one sentence**: This paper proves that the surface phase transition of the three-or-higher-dimensional Ising model on a half-space is sharp and that truncated correlations decay exponentially away from the bulk and surface critical curves, and it establishes local bi-Lipschitz continuity and an asymptotic expansion of the surface critical coupling J_c(K).
- **In plain words**: This is a mathematical study of a magnetic-spin model (the Ising model) restricted to a half-space, a bit like a crystal with a flat boundary. The authors show that, away from the critical settings, the influence between spins fades exponentially with distance, so the correlation length is finite. They also pin down how the boundary critical coupling depends on the bulk coupling, including its behaviour for small coupling.
- **Why it matters**: The result confirms a physical expectation about finite correlation length that was stated in the physics literature (Diehl, 1986), giving it rigorous footing. It builds on Fröhlich and Pfister's 1980s work on this same model; the text does not claim wider applications.
- **Background needed**: - Ising model: a lattice of spins, each pointing up or down, where neighbouring spins prefer to align; a standard toy model of magnetism.
- Coupling constant: how strongly neighbouring spins are pushed to align; larger means stronger alignment.
- Phase transition: a sudden change in behaviour (e.g. ordering into a magnetised state) as a parameter crosses a threshold.
- Semi-infinite lattice: a lattice filling only one side of a flat boundary, with a special layer of couplings at that boundary.
- Surface critical coupling J_c(K): the boundary coupling value at which the boundary orders, for a given bulk coupling K.
- Sharpness: the transition is abrupt, with clear separation between ordered and disordered behaviour on either side.
- Truncated correlation: how strongly two spins are linked after subtracting the average influence; exponential decay means it shrinks rapidly with distance.
- Bi-Lipschitz: a function that changes at a controlled rate both upward and downward, so it is neither flat nor infinitely steep. · level: research-level

<details><summary>Original abstract</summary>

Consider the ferromagnetic Ising model on the semi-infinite lattice $\mathbb{Z}^{d-1}\times\mathbb{Z}_{\ge0}$ in dimensions $d\ge3$, with coupling constant $J$ between neighbouring spins in the boundary layer and coupling constant $K$ on all other edges. In the 1980s, Fr\"ohlich and Pfister studied various aspects of this model in a series of two papers [Comm. Math. Phys., (1987a) (1987b)]. In this work, we prove the sharpness of the surface phase transition and show that truncated correlations decay exponentially for all $J,K>0$, away from the bulk critical line $K=K_c(d)$ and the surface transition curve $J=J_c(K)$, where $K_c(d)$ denotes the critical coupling constant for the Ising model on $\mathbb Z^d$, and $J_c(K)$ is the critical surface coupling constant for fixed $K$. This confirms the physical expectation that the correlation length is finite throughout the off-critical phases [Diehl, Phase Transitions and Critical Phenomena, (1986)]. We also prove that $K\mapsto J_c(K)$ is locally bi-Lipschitz on $(0,K_c(d))$ and that $J_c(K)=K_c(d-1)-K^3+O(K^4)$ as $K\downarrow 0$.

</details>

## Optimization and control

### [Observable-Augmented Martingale Optimal Transport for Robust Pricing and Hedging of Multi-Asset Exotics](https://arxiv.org/abs/2612.02887)
*Charlie Che, Pradeepta Das, Tongseok Lim et al.* · `q-fin.MF` · arXiv:2612.02887v1 · relevance 0.14

- **In one sentence**: The paper extends multi-period, multi-asset martingale optimal transport by adding finitely many statically traded observables as extra pricing constraints, proving duality and existence results and building sparse linear programs whose dual variables give super- and sub-hedging certificates for multi-asset exotic options.
- **In plain words**: Banks price exotic options whose payoff depends on several assets over several dates, but the market only fixes each asset's one-dimensional price distribution, not how the assets move together. This paper adds a small set of simple, directly traded instruments as extra price constraints, which narrows the range of prices consistent with the market. The authors report the theory and a test on a three-date index-linked autocallable note, where the price range narrowed by about 47% to 66% in synthetic tests and by 48% in a test against an independent pricing library.
- **Why it matters**: Robust pricing and hedging that uses more tradable instruments could tighten the bounds a desk can guarantee on hard-to-price products, which matters for risk management. The evidence here is limited to one product and to tests the authors designed, so its practical value beyond this setting is not yet shown.
- **Background needed**: - Martingale: a process whose expected future value, given today's information, equals its current value; in finance this reflects risk-neutral pricing.
- Optimal transport: a way to find the best way to move one probability distribution into another; here it is used to bound prices over all joint distributions consistent with known marginals.
- Marginals: the separate distributions of each asset on each date, taken one at a time.
- Robust pricing and hedging: finding the highest and lowest prices, and matching trading strategies, that hold for every model consistent with observed market prices.
- Super- and sub-hedging: strategies that cost at least, or at most, the payoff, giving upper and lower price bounds.
- Exotic option / autocallable: a complex derivative whose payoff depends on several assets and possibly early termination; a barrier is a price level that triggers or cancels the payoff.
- Linear program and dual variables: an optimization with linear constraints; the dual variables act as prices or certificates for the constraints. · level: research-level

<details><summary>Original abstract</summary>

Multi-period multi-asset martingale optimal transport (MOT) fixes the one-dimensional risk-neutral marginals of each asset at each date but leaves cross-asset and intertemporal dependence largely unspecified. We augment this framework with finitely many statically traded observables for robust pricing and hedging. This observable-augmented MOT (OA-MOT) adds linear pricing constraints to one-dimensional marginal calibration, with multipliers that are static positions enlarging the static hedge space beyond separable vanilla portfolios. Under continuous separable integrable growth bounds and a relative-interior condition on observable prices, we prove augmented duality and show that an optimal martingale law and optimal observable multipliers exist, including for barrier payoffs and observables with marginal-null discontinuities. Under irreducibility of the marginal sequences, we also obtain a limiting global hedge with the contact-set property, whose individual static potentials need not be integrable. We then construct the corresponding sparse linear programs, whose optimal row duals are explicit super- and sub-hedging certificates. We test the method on a three-date SPX/NDX worst-of autocallable on grids with $10^{12}$ paths. When the marginals and 30 observable prices come from a synthetic martingale law and are imposed exactly, the prices narrow the robust interval by 47%-66% across four dependence scenarios. When the marginals, the 30 prices and an autocall price come from an independent benchmark pricing library and the observable prices are imposed in $\pm5\%$ bands, the interval narrows by 48% and contains the benchmark autocall price.

</details>

### [Optimal Quantization for the Cost-Optimal Control of a Photovoltaic-Based Microgrid under Uncertainty](https://arxiv.org/abs/2612.04063)
*Paul Honore Takam, Kessel Wilson Mbouche Nzali* · `math.OC` · arXiv:2612.04063v1 · relevance 0.11

- **In one sentence**: A finite-horizon Markov decision process for cost-optimal battery control in a photovoltaic microgrid, with Bellman recursion whose conditional expectations are computed by optimal quantization of Gaussian noise and compared against a Markov chain scheme and Monte Carlo evaluation.
- **In plain words**: This paper studies how to run a small neighbourhood power system that has solar panels, a battery, and a connection to the main grid, so that electricity costs are as low as possible when solar output, household demand, and prices are uncertain. The authors turn the problem into a step-by-step decision table solved backward in time, and they test two ways of averaging over the uncertainty. Their main finding is that a quantization method with at least 100 points gives a value within about 1% of a standard benchmark, and under 0.25% at 1000 points, with the same policy cost.
- **Why it matters**: Good battery control matters for making small solar microgrids cheaper to run, and the paper gives a way to check how much numerical approximation error affects the answer. The text reports that battery-charge interpolation, the terminal cost, and model assumptions matter more than the quantization error itself, which is useful guidance for where to spend modelling effort; its wider practical reach beyond this setup is not shown in the text.
- **Background needed**: - Microgrid: a small local power network that can run alongside the main grid.
- Photovoltaic (PV) production: electricity generated by solar panels.
- Ornstein-Uhlenbeck process: a random process that drifts back toward an average level, used here to model solar output, demand, and price.
- State of charge (SoC): how full the battery is.
- Markov decision process and Bellman equation: a framework for choosing actions step by step under uncertainty, solved by working backward from the end.
- Conditional expectation: the average outcome given the current known information.
- Optimal quantization: replacing a continuous random variable with a small set of well-chosen representative values.
- Monte Carlo evaluation: estimating outcomes by simulating many random scenarios. · level: research-level

<details><summary>Original abstract</summary>

We investigate the cost-optimal management of a photovoltaic-based microgrid with battery storage that is connected to the main grid. Photovoltaic production, household demand and electricity price are modelled by Ornstein-Uhlenbeck-type processes with deterministic seasonal components calibrated on real data. The battery state-of-charge (SoC) is described by an ODE with self-discharge and state-dependent efficiencies, for which we derive an exact energy-content time-stepping scheme. The stochastic optimal control problem is discretized in time into a finite-horizon Markov decision process whose Bellman equation is solved by backward recursion. The conditional expectations are approximated by a classical Markov chain scheme and by optimal quantization of the Gaussian noise. We establish invariance and well-posedness of the discrete problem, prove a bound on the total approximation error, and analyse numerically the convergence of the quantization scheme for up to $N_q=1000$ quantization points, using the Markov chain scheme and an independent Monte Carlo evaluation of the computed policies as references. The numerical results describe the value function and the optimal decision rule in winter and summer. They quantify the individual error sources. For $N_q\ge100$, the value function of quantization is within about 1% of the Markov chain benchmark, and below 0.25% for $N_q=1000$. The policy cost is identical. The interpolation in the battery SoC, the terminal cost and the model assumptions are more important error sources than the quantization error.

</details>

## Statistics theory

### [Inference on Winners with Hidden Risk-Taking: Stage Records and Reference Data](https://arxiv.org/abs/2612.03263)
*Bolun Qu, Erniel Bayhon Barrios, Eu-Gene Siew et al.* · `stat.ME` · arXiv:2612.03263v1 · relevance 0.11

- **In one sentence**: This paper studies conditional confidence sets for the quality of a winning contestant in a two-stage contest where interim standings may change unrecorded second-stage risk-taking, and gives minimax set-size rates under Gaussian and extended models.
- **In plain words**: The paper looks at contests with two stages, where the leader after stage one may choose a riskier or safer strategy in stage two, and that choice is not recorded. The question is how much the observed scores can tell us about how good the winner really is, with a guaranteed level of confidence whenever a given contestant wins. The authors show, in a Gaussian benchmark with three contestants, how the width of the best possible confidence set scales with how large the winner's quality gap from the best contestant could be.
- **Why it matters**: The work sets out exact rates for how much information is lost when a hidden strategy change occurs, which matters for ranking and selection problems in sports, competitions, and tournaments. The text does not say how these results apply outside the stated models, so any wider relevance is uncertain.
- **Background needed**: - Confidence set: a range of plausible values built from data that contains the true value with at least a stated probability (here, conditional on a given contestant winning).
- Minimax rate: the best worst-case performance any method can achieve; here, how the set's expected length scales with a bound H on the winner's quality shortfall.
- Gaussian model: errors follow a bell-shaped normal distribution.
- Response-corrected contrasts: differences between stage scores adjusted for how risk-taking changes outcomes.
- Reference contests: separate past contests with known contestant qualities used to learn the unknown response behaviour.
- Mean-preserving variance response: a strategy change that alters spread of outcomes while keeping the average unchanged. · level: research-level

<details><summary>Original abstract</summary>

Interim standings can change contestants' second-stage risk-taking. When these choices go unrecorded, which scores support inference on the winner's quality? Each contestant's quality is its expected final total before play. We require confidence sets with at least nominal coverage conditional on each contestant winning, uniformly over qualities and admissible mechanisms. Consider a three-contestant Gaussian benchmark with power-law costs, forecast variance $s=3$ and mean-preserving variance responses. Let $H$ bound the winner's quality shortfall from the best. At fixed confidence, exact interim gaps and final totals yield minimax conditional expected Lebesgue measure of order $1+H$ for any number of reference contests. With the benchmark mechanism known, the gaps determine response probabilities, yet adding one contestant's interim score gives constant order. With that score and an unknown mechanism, the order is $1+H/\sqrt{R+1}$ when $R$ independent reference contests with known zero qualities record gaps, actions and high-action second-stage scores. In the Gaussian model on a specified parameter rectangle, an interval based on response-corrected stage contrasts attains this minimax rate without knowing $H$ for every fixed field size $K\ge3$. All three-contestant rates extend to a class of dependent actions and non-Gaussian joint errors.

</details>

### [Minimax estimation of the order of separated Gaussian location mixtures](https://arxiv.org/abs/2612.04129)
*\'Elisabeth Gassiat, Zacharie Naulet* · `math.ST` · arXiv:2612.04129v1 · relevance 0.06

- **In one sentence**: This paper gives minimax-optimal rates for estimating the number of components of a Gaussian location mixture in the super-resolution regime, via counting eigenvalues of an empirical Toeplitz operator built from the empirical characteristic function.
- **In plain words**: The paper asks how many hidden clusters are behind a set of noisy data points, when the clusters may be very close together. It shows how fast the chance of guessing the count wrong (too many or too few) can shrink as more samples are collected, and that this rate cannot be beaten in general. The estimator counts eigenvalues of a matrix built from the data's characteristic function, using a threshold that balances the two kinds of error.
- **Why it matters**: Estimating how many components a mixture has is a basic problem in statistics and data analysis, and the paper pins down its best achievable error rates in a hard close-clusters regime. The abstract also says the method recovers and extends recent sample-complexity results, though I cannot judge how large that extension is from this text alone.
- **Background needed**: - Gaussian location mixture: data drawn from several bell-shaped clusters with different centres, all with the same spread.
- Order (of a mixture): the number of clusters.
- Separation: the minimum distance between cluster centres; the "super-resolution" regime means centres are closer than the usual noise scale allows resolving.
- Minimax rate: the best error rate achievable by any method in the worst case over a class of problems.
- Characteristic function: an average of complex exponentials over the data; it encodes the distribution and is used here in place of the density.
- Toeplitz operator / eigenvalues: a structured matrix whose eigenvalues (characteristic numbers) reveal how many separate signal components are present.
- Sample complexity: how many observations are needed for errors to become small. · level: research-level

<details><summary>Original abstract</summary>

We study the estimation of the number of components of a Gaussian location mixture with identity covariance in dimension $d$, uniformly over the mixing measures with at most $K$ atoms, weights at least $p_{\min}$ and separation at least $\Delta$. We consider the super-resolution regime $\sqrt K\Delta\le1$. We determine the optimal rates of the two possible errors: the probabilities of overestimating and of underestimating the order can both decay like $\exp(-n\,p_{\min}^2(c\sqrt K\Delta)^{4K-4})$, and neither can decay faster than $\exp(-n\,p_{\min}^2(C\sqrt K\Delta)^{4K-4})$ unless the other is large, for absolute constants $c<C$. The dimension only enters through the number of samples necessary for both errors to be small, of order $d/(p_{\min}^2\Delta^4)$, which is also sufficient for these rates to hold. The estimator counts the eigenvalues of an empirical Toeplitz operator, built from the empirical characteristic function of the observations, above a threshold that balances the two errors. With a threshold at the level of the noise it also yields, without the knowledge of $p_{\min}$ and $\Delta$, sample complexity bounds that recover and extend recent results. The analysis rests on a lower bound for the smallest eigenvalue of the Gaussian kernel matrix of separated points and on the construction of multivariate interpolating polynomials of small norm. Both are free of the dimension, and may be of independent interest for super-resolution and interpolation.

</details>

## Statistical methods and applications

### [A Scalable Algorithm for Gaussian Graphical Models with Change-Points](https://arxiv.org/abs/1707.04306)
*Yves Atchade, Leland Bybee* · `stat.ME` · arXiv:1707.04306v1 · relevance 0.18

- **In one sentence**: The paper proposes an approximate majorize-minimize algorithm, plus an MCMC variant, for locating change-points in Gaussian graphical models with many nodes and observation times, with a convergence guarantee under regularity conditions and an application to S&P 500 data from 2000 to 2016.
- **In plain words**: The paper looks at data recorded over time, such as stock prices, where the web of relationships among many variables can shift at some unknown moment. Finding that moment by checking every possibility is slow when there are many variables and time points. The authors develop a faster approximate method for this search, and report that it is about ten times faster than brute force on synthetic data and was used to study structural changes in S&P 500 stocks from 2000 to 2016.
- **Why it matters**: Many fields, including finance, genomics and neuroscience, need to detect when relationships between many measured quantities change, so a faster search could make such analyses practical at larger scale. The text reports a theoretical guarantee that the method lands close to the true change-point with high probability, but the size of the speedup and the strength of the guarantee depend on conditions the summary does not spell out, so readers should check the full paper.
- **Background needed**: - Graphical model: a way to represent which variables are related to which, usually as a network; for Gaussian models, relationships are summarized by a correlation-like matrix.
- Change-point: a time at which the statistical behavior of the data shifts abruptly.
- Majorize-minimize (MM): an optimization strategy that repeatedly replaces a hard problem with an easier upper-bounding problem and minimizes that.
- Brute force search: testing every candidate change-point in turn; accurate but slow.
- Markov Chain Monte Carlo (MCMC): a sampling method that explores possible answers randomly to estimate them.
- "High probability" and "statistical error": the result holds for most random data sets, and the estimate is only as precise as the noise in the data allows. · level: research-level

<details><summary>Original abstract</summary>

Graphical models with change-points are computationally challenging to fit, particularly in cases where the number of observation points and the number of nodes in the graph are large. Focusing on Gaussian graphical models, we introduce an approximate majorize-minimize (MM) algorithm that can be useful for computing change-points in large graphical models. The proposed algorithm is an order of magnitude faster than a brute force search. Under some regularity conditions on the data generating process, we show that with high probability, the algorithm converges to a value that is within statistical error of the true change-point. A fast implementation of the algorithm using Markov Chain Monte Carlo is also introduced. The performances of the proposed algorithms are evaluated on synthetic data sets and the algorithm is also used to analyze structural changes in the S&P 500 over the period 2000-2016.

</details>

### [Structural Approximations for Multivariate Locally Stationary Time Series with Applications to Seizure Detection in Multichannel EEG](https://arxiv.org/abs/2612.02763)
*Xiucai Ding, Chen Qian, Jeffrey Wang* · `stat.ME` · arXiv:2612.02763v1 · relevance 0.15

- **In one sentence**: The paper shows that a broad class of multivariate locally stationary time series can be approximated by a time-varying vector autoregressive model, proposes sieve estimators for its coefficients with a consistency result, and uses features from those coefficients to classify seizure versus non-seizure EEG segments.
- **In plain words**: The paper looks at brain recordings from many scalp electrodes at once, where the links between signals can shift over short stretches of time, and the task is to tell seizure periods from normal ones. The authors give a mathematical justification that such signals can be approximated by a model whose connection strengths change smoothly over time, then build a way to estimate those strengths and turn changes in them into features for classification. On the Siena Scalp EEG Database, they report the highest accuracy, F1 score, and seizure sensitivity among the methods they compared.
- **Why it matters**: Seizure detection is a practical problem where labeled events are scarce and classes are unbalanced, and the paper addresses both through a theory-backed approach. The text does not say how the method compares with current clinical or widely used detectors beyond the listed methods, so its practical value is not yet established.
- **Background needed**: - Time series: data recorded in sequence over time, such as EEG voltage readings.
- Stationarity: a signal whose statistical behaviour does not change over time; "locally stationary" means it changes slowly enough to look stationary over short windows.
- Vector autoregression (VAR): a model that predicts each signal from its own and other signals' recent past values, with coefficient matrices describing those links.
- Time-varying coefficients: the strength of these links is allowed to change smoothly over time.
- Sieve estimation: estimating a flexible function by fitting it with a growing set of simple basis functions.
- Consistency: as more data arrives, the estimate converges to the true value.
- Class imbalance, sensitivity, F1 score: seizures are rare, so accuracy alone can mislead; sensitivity measures the share of true seizures detected, and F1 balances precision and recall. · level: research-level

<details><summary>Original abstract</summary>

Distinguishing seizure from non-seizure events in multichannel scalp electroencephalography (EEG) requires methods that capture evolving relationships within and across channels. These relationships can change over short intervals, while limited labeled events and unequal class sizes complicate classification. Motivated by this problem, we develop a framework that connects multivariate time series approximation, coefficient estimation, and feature-based classification. We first establish that a general class of multivariate locally stationary processes admits a time-varying vector autoregressive (VAR) approximation with smoothly varying coefficient matrices and a lag order that grows logarithmically with the series length. We then develop sieve-based estimators for the VAR coefficient matrices and establish their consistency. Building on these results, we construct discriminative classification features that summarize temporal changes in the estimated coefficient matrices, with the matrix norm and classification threshold selected from labeled training data. Numerical simulations demonstrate strong performance under class imbalance and temporally localized differences in dependence, together with robustness over the noise levels considered. In the analysis of the Siena Scalp EEG Database, the proposed method achieves the highest accuracy, F1 score, and seizure sensitivity among the methods compared.

</details>

## AI industry news

### [Huang explains why Nvidia banned Megaspeed in June 2025](https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/)
*Rebecca Bellan* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.13

- **In one sentence**: Nvidia CEO Jensen Huang told lawmakers that Nvidia cut off AI chip supplies to Malaysian data center operator Megaspeed in June 2025 after the firm resisted equipment inspections amid smuggling concerns.
- **In plain words**: Nvidia, the company that makes most of the powerful chips used to train AI systems, stopped selling chips to a Malaysian company called Megaspeed in June 2025. According to Nvidia's chief executive, Jensen Huang, the reason was that Megaspeed would not allow Nvidia to inspect its equipment, at a time when there were worries that chips were being smuggled into China. The article reports Huang's explanation to lawmakers; it does not give the full details of what was found.
- **Why it matters**: It shows how chip makers are being pulled into enforcing export rules, since access to advanced AI chips is a central issue in US–China tech competition. The text is short and does not say what happened to Megaspeed afterward or whether any wrongdoing was proven, so the wider significance is uncertain.
- **Background needed**: - Nvidia designs graphics processors (GPUs), which are the main hardware for training and running large AI models.
- Data center operators rent out computing power; many buy Nvidia chips in bulk.
- US export controls restrict sending advanced chips to China, and smuggling through third countries such as Malaysia has been a concern.
- Jensen Huang is Nvidia's CEO; here he is speaking to lawmakers, meaning a government hearing or briefing.
- The article is a single short news report, so it gives one company's account and no independent confirmation. · level: introductory

<details><summary>Original abstract</summary>

Nvidia stopped supplying Malaysian data center operator Megaspeed with AI chips in June 2025 after the company resisted efforts to inspect its equipment amid concerns about chip smuggling to China, Nvidia CEO Jensen Huang told lawmakers.

</details>

### [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](https://openai.com/index/expanding-our-salesforce-partnership)
** · `openai.com` · OpenAI News · relevance 0.11

- **In one sentence**: OpenAI and Salesforce have expanded their partnership so that Salesforce sales, marketing, and revenue-operations workflows can be used inside ChatGPT and dots via an updated plugin.
- **In plain words**: Two large software companies, OpenAI (maker of ChatGPT) and Salesforce (a business software provider that runs customer-relationship tools), are widening their work together. The announced change lets people run tasks from Salesforce's sales, marketing, and revenue-tracking tools from within ChatGPT and a product called dots, using an updated plugin. The text is a short announcement and does not describe results or how well it works.
- **Why it matters**: It shows AI chat assistants being connected directly to the business software where company data and daily work already live, which is a trend worth watching. The text gives no figures on adoption or impact, so its broader significance is unclear.
- **Background needed**: - ChatGPT: OpenAI's AI chat assistant.
- Salesforce: a company whose software helps businesses manage customers, sales deals, and marketing campaigns.
- Plugin: an add-on that links one piece of software to another so they can share information and actions.
- Revenue operations: the back-office work of keeping sales, marketing, and customer records aligned so a company tracks income well.
- dots: a product named in the announcement; the text does not explain what it is.
- The article is a brief partnership announcement; it gives no technical detail, pricing, or performance claims. · level: introductory

<details><summary>Original abstract</summary>

OpenAI and Salesforce expand their partnership to bring sales, marketing, and revenue operations workflows to ChatGPT and dots through the updated plugin.

</details>

### [CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)
** · `deepmind.google` · Google DeepMind News · relevance 0.10

- **In one sentence**: A news item titled "CellGemma: Predicting cell responses to help accelerate cancer research," which provides no body text, so its content cannot be verified beyond the headline.
- **In plain words**: This item is about CellGemma, a tool described by its title as predicting how cells respond, with the aim of speeding up cancer research. The text available to me is empty, so I cannot say what was built, how it works, or what it found.
- **Why it matters**: Predicting cell responses could matter for cancer research by helping scientists screen possible treatments on a computer before lab testing, but the article itself gives no evidence of results, so this is unconfirmed. Readers should look for the full article before drawing conclusions.
- **Background needed**: - "Cell response" means how a cell changes when exposed to a drug, gene change, or other condition.
- CellGemma's name suggests a model related to Google's Gemma family of AI models, but the text does not confirm this.
- AI models for biology are often trained on large datasets of cell measurements, though this article does not say whether CellGemma is one.
- Claims of faster cancer research are goals, and the article provides no measured outcomes to support them. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Momentic builds software tests that adapt as products change](https://openai.com/business/customer-stories/momentic)
** · `openai.com` · OpenAI News · relevance 0.09

- **In one sentence**: A short news item says Momentic uses two OpenAI-style language models, named GPT-6.2 Sol and GPT-6 Luna, in agents that run software tests, hunt for bugs, and diagnose failures.
- **In plain words**: The article describes a company, Momentic, that builds software testing tools. Its "agents" (AI programs that carry out multi-step tasks on their own) use two language models to check how apps and workflows behave, look for bugs, and work out why tests fail. The stated goal is to free engineers from this routine work so they can spend time building.
- **Why it matters**: Software testing is a costly, repetitive part of building apps, so AI tools that adapt tests as a product changes are of practical interest to developers. The text gives no results, benchmarks, or customer evidence, so its real-world value is unclear.
- **Background needed**: - Software testing: checking that an app works as intended, often by clicking through it automatically.
- Agent: an AI system that plans and takes a sequence of actions toward a goal, rather than answering a single question.
- Language model: an AI system trained on large amounts of text that generates and interprets language; the article names two versions from a specific vendor.
- Bug bash: a session where people try to break a product to find defects.
- The article is a brief promotional-style announcement; it does not describe how the system works or how well it performs. · level: introductory

<details><summary>Original abstract</summary>

Using GPT-6.2 Sol and GPT-6 Luna, Momentic’s agents test workflows, bug-bash apps, diagnose failures, and more, freeing engineers to build.

</details>

### [Sequoia, Index, and Bessemer back Ora’s $75M bet to make the web ready for AI agents](https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/)
*Jagmeet Singh* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A news item reporting that venture investors Sequoia, Index, and Bessemer back Ora's $75M funding round, at a reported $435M valuation six months after founding, for work on making the web usable by AI agents, with the company said to be collaborating with Google, Anthropic, and OpenAI on agent research.
- **In plain words**: A young startup called Ora has raised $75 million from well-known investors, and its valuation (the price investors put on the whole company) is reported at $435 million, only six months after it was founded. The company's stated goal, from the headline, is to make the web ready for AI agents, which are programs that carry out tasks on a person's behalf. The article says Ora is working with Google, Anthropic, and OpenAI on agent research, but it gives no details about what the company has built or shown.
- **Why it matters**: Large AI labs and investors backing a company this quickly signals strong interest in how AI agents will interact with websites. The text is too brief to say whether Ora's approach would change that, so its real significance is unclear.
- **Background needed**: - AI agent: software that takes multi-step actions on its own, such as booking, searching, or filling in forms, instead of only answering questions.
- Venture funding and valuation: investors buy a share of a young company; the valuation is the implied total worth of the company, and early valuations are often estimates set during funding rounds.
- Sequoia, Index, Bessemer: established venture capital firms that invest in early-stage technology companies.
- Google, Anthropic, OpenAI: major AI developers; the article says only that Ora works with them on agent research, not how.
- The article is a short news item with no technical description, results, or independent verification. · level: introductory

<details><summary>Original abstract</summary>

Ora, valued at $435M just six months after its founding, is working with Google, Anthropic, and OpenAI on AI agent research.

</details>

## Model architectures and training

### [Predicting Multicomponent Mixture Properties with Hierarchical Representation Learning](https://arxiv.org/abs/2612.02688)
*Luca Mondonico, Jacob Florian, Ryan Lam et al.* · `cs.LG` · arXiv:2612.02688v1 · relevance 0.32

- **In one sentence**: PerForm is a hierarchical, order-invariant neural network that predicts properties of multicomponent liquid mixtures (such as battery electrolytes) from moiety-level, molecule-level and formulation-level representations, and reports state-of-the-art results on four of five public benchmark tasks.
- **In plain words**: Many useful liquids, such as battery electrolytes, are blends of several solvents and salts, and their behavior depends on what each ingredient is and how much of each is present. This paper presents a computer model, PerForm, that treats every ingredient the same way, so it can handle any number of solvents and salts, including mixtures with no salt at all. On public data for conductivity, viscosity, density and mixing enthalpy, it did best on four of the five tasks against seven baseline models, and the authors also measured the conductivity of some published electrolyte recipes that were kept out of training.
- **Why it matters**: Predicting mixture properties from a formula, without running every experiment, could speed up searches for better battery electrolytes and similar solvents. The text reports a reduction in error of up to 26% against the strongest baseline, but it does not show how large the practical gain is for real design work, so the impact remains to be tested.
- **Background needed**: - Multicomponent mixture: a liquid made from several ingredients, such as solvents plus dissolved salts.
- Electrolyte: the conducting liquid inside a battery; ionic conductivity measures how well it carries charge.
- Viscosity and density: how thick and how heavy the liquid is; enthalpy of mixing: heat released or absorbed when ingredients are combined.
- Machine-learning property prediction: a model learns from measured data to estimate properties of new formulations without a lab measurement.
- Hierarchical representation: building up from small chemical pieces (moieties) to whole molecules to the full recipe.
- Permutation invariance: the prediction does not change if the ingredients are listed in a different order.
- Root-mean-square error (RMSE): a standard measure of average prediction error; lower is better.
- Ablation: removing a part of the model to see how much it contributes. · level: research-level
- Matched keywords: attention, pretraining, architecture

<details><summary>Original abstract</summary>

The properties of multicomponent mixtures, from battery electrolytes to ionic liquids and deep eutectic solvents, depend on the molecular structure of each component, the composition and the interactions among components. Machine-learning models for such mixtures often assign fixed solvent and salt roles or accept only a single salt, which limits the formulations they can represent. Here we introduce PerForm, a hierarchical model that represents a mixture from chemical moieties to molecules to the full formulation and treats all components interchangeably, so that one architecture handles variable numbers of solvents and salts, including salt-free mixtures, with predictions invariant to component order. On public benchmarks of ionic conductivity, viscosity, density and enthalpy of mixing, PerForm achieves state-of-the-art performance on four of the five tasks against seven baselines, reducing root-mean-square error by up to 26% relative to the strongest baseline, without pretraining or three-dimensional structures. Ablations attribute this performance to both the moiety-level molecular encoder and attention across components, and the model generalizes to unseen compositions. We further validate PerForm experimentally by measuring the conductivity of published electrolyte formulations excluded from its training data.

</details>

### [Where Compression Hurts: Function-Space Sensitivity for Mixed-Precision Neural Network Quantization](https://arxiv.org/abs/2612.03270)
*Ravi Dhiman* · `cs.LG` · arXiv:2612.03270v1 · relevance 0.29

- **In one sentence**: The paper proposes scoring each layer's candidate low-bit quantization by how much it moves the network's output logits to first order (via the logit Jacobian applied to the actual weight change), and evaluates how well this predicts real damage across three CNNs and a DeiT-Tiny transformer, including INT4/INT3/INT2 regimes.
- **In plain words**: Neural networks can be shrunk by storing their weights with fewer bits, but some layers tolerate this much better than others. This paper asks how to pick which layers get fewer bits, by measuring how much each possible rounding change would shift the network's outputs, without retraining. The authors report that these scores track the real damage well at 4-bit and at viable 3-bit settings, but get weaker at 2-bit, and that a higher overall ranking match does not always produce better allocation decisions under a fixed budget.
- **Why it matters**: Choosing which parts of a model to compress is a practical bottleneck for running models on cheap hardware, and the paper is candid about where its signal stops being reliable. It is best read as a diagnostic with a characterized range of validity, not as a proven general replacement for existing methods; the text itself disclaims being universally dominant or cheaper.
- **Background needed**: - Quantization: storing model weights with fewer bits (e.g., 4, 3 or 2 bits instead of 16 or 32) to save memory and compute.
- Post-training quantization: compressing a finished model without retraining it.
- Mixed precision: giving different layers different bit widths, so sensitive layers keep more precision.
- Jacobian: a matrix of how each output changes with each input; here, how the network's output responds to weight changes.
- First-order approximation: estimating a change by its linear term only, valid when changes are small.
- Jacobian-vector product (JVP): an efficient way to compute the Jacobian's effect on one direction.
- Rank correlation: a measure of how well two rankings agree, used to check whether predicted sensitivities order layers the same way as real damage.
- Calibration inputs: a fixed sample of example inputs used to measure sensitivity. · level: research-level
- Matched keywords: transformer, quantization, architecture

<details><summary>Original abstract</summary>

Selecting layer-wise precision in mixed-precision post-training quantization requires a surrogate for the damage induced by each candidate compression action. We study this problem in the function space of the pretrained network by propagating the \emph{actual} quantization direction $\Delta W_{l,a}$ through the logit Jacobian and measuring the first-order response $J_l\Delta W_{l,a}$ under Euclidean output geometry. This compression-direction sensitivity is label-independent once calibration inputs are fixed, and the retained tangent vectors support both additive scoring and explicit first-order interference analysis. Across three CNNs and a DeiT-Tiny transformer, the scores strongly rank realized compression damage, while the value of tangent interference is architecture-dependent. Exact isolated output-difference vectors show that preserving response direction is useful independently of JVPs, and controlled INT4/INT3/INT2 experiments expose a clear validity boundary: first-order fidelity is high at INT4, remains strong for viable INT3 substitutions, and deteriorates toward INT2. Exact-budget full-validation allocations further show that higher global rank correlation does not imply uniformly better constrained decisions. These results position first-order function-space sensitivity as a reusable diagnostic and allocation signal with an empirically characterized local regime, rather than as a universally dominant or computationally cheaper proxy.

</details>

## Machine learning theory

### [Conformal Prediction with Nested Modality Masks](https://arxiv.org/abs/2612.02928)
*Alireza Moayedikia* · `cs.LG` · arXiv:2612.02928v1 · relevance 0.26

- **In one sentence**: The paper proposes conformal prediction calibration that pools conformity scores across modality-presence masks ordered by inclusion, gives validity under a "quantile dominance" condition with no assumption on the missingness mechanism, and proves a minimax sharpness lower bound.
- **In plain words**: When a multimodal classifier gets only some of its input types (for example, an image but no text), it should still report a set of possible answers that is reliably correct for that specific pattern of missing inputs. Doing this separately for every pattern leaves rare patterns with too little data to set a stable threshold. The authors instead borrow data from patterns with fewer inputs, under a stated condition, and show this keeps coverage valid while the prediction sets get larger.
- **Why it matters**: Reliable uncertainty sets matter for high-stakes uses of models that often see incomplete inputs, such as medical or safety settings. The text reports that the approach kept per-pattern coverage valid on three benchmarks, at the cost of larger sets, but the evaluation scope is limited to the paper's own experiments.
- **Background needed**: - Conformal prediction: a way to wrap any model's output in a set of candidate answers whose coverage is guaranteed by calibration data, under exchangeability-type assumptions.
- Conformity score: a number measuring how unusual a candidate label looks; the calibration threshold is a quantile of these scores.
- Modality mask: a record of which input types (modalities) are observed for a given example.
- Mondrian (group-wise) calibration: calibrating separately within each group, here each mask; valid per group but data-hungry.
- Missingness mechanism: the process deciding which inputs go missing; the paper's validity claim avoids assuming anything about it.
- Quantile dominance: the condition that removing modalities never lowers the score quantile at the target level.
- Evidential score with vacuity term: an uncertainty measure from evidential deep learning, where vacuity reflects lack of evidence.
- Minimax lower bound: a theoretical limit on how sharp any method can be in the worst case. · level: research-level
- Matched keywords: minimax, conformal prediction

<details><summary>Original abstract</summary>

Multimodal classifiers with incomplete inputs need prediction sets that are valid conditionally on which modalities are present. Mondrian calibration by modality-presence mask provides this but splits the calibration data across exponentially many masks, leaving rare masks with unstable or trivial thresholds. We study calibration that pools scores across masks ordered by inclusion of their observed modalities. If removing modalities never lowers the conformity-score quantile at the target level, a condition we call quantile dominance, then calibrating a mask on scores pooled from masks with fewer modalities is training-conditionally valid for every mask simultaneously with no assumption on the missingness mechanism; when the condition fails, the coverage loss is bounded by a one-sided discrepancy between the relevant quantiles. A data-driven pooling set, chosen without sample splitting, satisfies an oracle inequality and is never worse than mask-wise calibration. A minimax lower bound shows that per-mask sharpness over the dominance class is still governed by the calibration points carrying the exact mask, so dominance makes validity cheap while sharpness is attainable only adaptively. In synthetic experiments the bounds held in every setting, and under label-dependent missingness that preserves dominance, methods that re-mask calibration points under-covered while nested pooling remained valid. On three multimodal benchmarks with an evidential score, the condition held on two datasets once the score included a vacuity term; with this score, nested pooling kept per-mask coverage valid across calibration samples on all three datasets, unlike every method with an averaged or group-level guarantee, at the cost of larger prediction sets.

</details>

### [Reward Fine-tuning of One-step Generators via Backward Drifting](https://arxiv.org/abs/2612.03760)
*Jiwoo Yoon, Hyunsoo Song, Hoseong Hwang et al.* · `cs.LG` · arXiv:2612.03760v1 · relevance 0.24

- **In one sentence**: The paper proposes Backward Drifting, a post-training method for one-step generative models that discretizes a Wasserstein gradient flow with a backward Euler (JKO) scheme, recast as an unbalanced optimal transport regression that needs neither adversarial training nor reward gradients.
- **In plain words**: One-step image generators make a picture in a single pass, which makes them hard to tune toward a goal like "follow this text prompt" using standard methods. This paper proposes a way to nudge such a generator toward a reward score without needing the reward's gradients or a step-by-step sampling path. On simple 2D test data it stayed stable where an earlier forward-step approach diverged, and on image tasks it performed competitively with other gradient-free methods.</plain>
<parameter name="why">Reward tuning without gradients or adversarial training could make it easier to align fast generators with hard-to-differentiate goals. The text reports competitive results and one state-of-the-art result on SANA-Sprint with GenEval, but the evidence is limited to the reported experiments and the broader practical impact is not yet established.</plain>
<parameter name="background">- One-step generator: a model that produces a sample in a single forward pass rather than many denoising steps.
- Reward fine-tuning: adjusting a model so its outputs score higher on a chosen metric (e.g., GenEval for prompt-following).
- Wasserstein gradient flow: a way of describing how a distribution of samples moves to lower an "energy" (a cost measure) over time.
- Forward vs. backward Euler: two ways of taking discrete steps along such a flow; the backward (JKO) version is more stable and decreases the energy at every step.
- Optimal transport: a framework for moving one probability distribution onto another at minimum cost; the unbalanced variant relaxes mass conservation.
- Drifting frameworks: prior methods that approximate such flows with forward steps.</background>
<parameter name="difficulty">research-level
- Matched keywords: Wasserstein gradient flow, optimal transport

<details><summary>Original abstract</summary>

Reward fine-tuning of one-step generators remains challenging, since existing alignment methods typically rely on tractable likelihoods or multi-step sampling trajectories, neither of which is available in one-step generators. To overcome this, recent works adopt drifting frameworks, which can be understood as a forward Euler discretization of a Wasserstein gradient flow (WGF) toward the target distribution. However, the forward Euler scheme is sensitive to the regularity of the energy, guaranteeing enegy decrease only for smooth energies with sufficiently small step sizes. In this work, we propose Backward Drifting, a stable post-training method for one-step generators based on the backward Euler discretization of the WGF, i.e., the JKO scheme. The backward scheme decreases the energy at every step for any step size and requires no smoothness of the energy. By formulating each JKO step as an unbalanced optimal transport problem, we derive a regression objective that requires neither adversarial training nor reward gradients. On 2D synthetic data, Backward Drifting converges stably across step sizes even when the forward method diverges. Across various image scales and rewards, Backward Drifting performs competitively with existing reward-gradient-free methods. In particular, it achieves state-of-the-art performance on SANA-Sprint with GenEval as the target reward.

</details>

## Large language models

### [UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models](https://arxiv.org/abs/2612.03002)
*Vy Nguyen, Ziqi Xu, Jeffrey Chan et al.* · `cs.CL` · arXiv:2612.03002v1 · relevance 0.12

- **In one sentence**: UnCommit is a post-training method that finds a low-dimensional representation subspace where "overcommitment" (confidently giving unsupported answers) can be detected and then trains a lightweight LoRA adapter to steer those representations toward abstention, reportedly cutting false commitment rates by 9.6 percentage points over the strongest baseline across dense and MoE models.
- **In plain words**: Large language models often give fluent but wrong answers instead of admitting they don't know. This paper argues that a persistent habit, which it calls "overcommitment," drives much of this, and proposes a add-on training step that tries to weaken that habit so the model abstains more often when it lacks support. The authors report fewer hallucinated answers on their tests while mostly keeping the model's answers to questions it can legitimately handle.
- **Why it matters**: Hallucination is a central obstacle to trusting chatbots in factual settings, and this paper targets a specific behavioural tendency rather than only adding more data or retrieval. Whether the approach generalises beyond the reported benchmarks and models is not established by the text alone.
- **Background needed**: - Hallucination: a language model stating false information fluently, as if it were true.
- Abstention: the model saying it is unsure or declining to answer.
- Post-training: extra training applied after a model's main training, often to shape its behaviour.
- LoRA adapter: a small set of added weights that adjusts a large model cheaply, leaving the original weights mostly intact.
- Representation subspace: a low-dimensional slice of the model's internal activations used to separate different kinds of behaviour.
- Mixture-of-Experts (MoE): a model design that routes each input to a subset of specialised sub-networks.
- Percentage-point reduction: an absolute drop in a rate, e.g. from 30% to 20.4% is 9.6 points. · level: research-level

<details><summary>Original abstract</summary>

Large language models often hallucinate, producing fluent yet incorrect answers rather than acknowledging uncertainty. A large body of prior work mitigates this problem by improving model capability and factual grounding, incorporating external evidence, and encouraging abstention under uncertainty. Despite these efforts, recent research suggests that, even with error-free training data and explicit abstention examples, models retain a persistent tendency to generate plausible but unsupported continuations under common training and evaluation practices. We call this tendency overcommitment. We propose Unlearning Overcommitment (UnCommit), a post-training framework that treats overcommitment as a behavioural tendency to be suppressed, thereby reducing hallucinated answers. UnCommit estimates a low-dimensional representation subspace in which overcommitment is distinguishable from legitimate answering and general instruction-following, then trains a lightweight LoRA adapter to redirect overcommitted representations toward abstention while preserving desired behaviours. Across dense and Mixture-of-Experts (MoE) models and diverse benchmarks, UnCommit reduces hallucinations through appropriate abstention, achieving a 9.6-percentage-point reduction in false commitment rate over the strongest baseline, while also reducing hallucinated responses on unseen factual benchmarks and largely preserving legitimate answering behaviour.

</details>

### [OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection](https://arxiv.org/abs/2612.04010)
*Henri Fr\"ohlich, Marinus Holitschke, Matej-David Minar et al.* · `cs.CL` · arXiv:2612.04010v1 · relevance 0.12

- **In one sentence**: A GermEval 2026 shared-task submission comparing classical ML, a fine-tuned German ModernGBERT-134M encoder, few-shot Qwen2.5-14B prompting, and a majority-vote ensemble for German offensive/harmful social media text across four subtasks.
- **In plain words**: This paper describes one team's entry in a shared competition that asks computer systems to flag harmful German social media posts, such as offensive language and violent content. The authors tried three kinds of systems: simpler traditional classifiers, a small German language model that they trained further on labeled examples, and a large AI model that was only shown a few examples in its prompt. They also combined the three by majority vote.
- **Why it matters**: The authors report that the fine-tuned small model did best on most subtasks, and that a few-shot large model lagged behind, which suggests that task-specific training can still matter more than model size for specialized text. The text is a competition system report, so its results apply to this shared task and are not a general verdict on large language models.
- **Background needed**: - Shared task: a common benchmark competition where several teams build systems on the same data and are scored the same way.
- Offensive/harmful language detection: automatically labeling text as abusive, offensive, or violent.
- Macro F1 score: a 0 to 1 accuracy-style score that balances precision and recall and averages across classes, so rare classes count as much as common ones.
- Fine-tuning: continuing to train a pretrained model on labeled examples for a specific task.
- Few-shot prompting: giving a model a handful of worked examples inside the prompt, with no further training.
- Majority vote ensemble: combining several classifiers by taking the label most of them agree on.
- Subtasks named in the abstract (C2A, DBO, DEF, Violence Detection) are defined by the shared-task organizers; the text does not explain them. · level: intermediate

<details><summary>Original abstract</summary>

Detecting harmful content in social media is crucial for maintaining safe online spaces but remains challenging due to the nuanced nature of abusive language. This paper describes our submission to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, addressing all four subtasks. We explore and compare three approaches: classical machine learning classifiers, the modern transformer-based model ModernGBERT-134M, and a large language model approach using Qwen2.5-14B in a few-shot prompting setup. Additionally, we evaluate an ensemble utilizing a majority vote of all three methods. Our results show that the fine-tuned ModernGBERT appears to consistently perform better than the other standalone approaches, achieving the highest macro f1 scores in C2A ($0.8436$), DBO ($0.5975$) and DEF ($0.7467$). While the few-shot large language model (LLM) approach lags behind, the majority vote ensemble successfully improves robustness on the most challenging subtask, Violence Detection, reaching an f1 score of $0.3831$. Our findings highlight the continued competitiveness of domain-specific fine-tuned transformers over broader few-shot LLMs for highly specialized German text classification.

</details>

## Computer vision

### [AutoCache: Agent-Designed Caching for Image and Video Generation](https://arxiv.org/abs/2612.03856)
*Canyu Shen, Yang Chen, Gezhi Zhu et al.* · `cs.CV` · arXiv:2612.03856v1 · relevance 0.17

- **In one sentence**: AutoCache uses an LLM-driven search agent to automatically discover training-free caching policies that decide when diffusion samplers for image and video generation can reuse cached backbone computations instead of recomputing them.
- **In plain words**: Generating images or videos with diffusion models means running a large neural network many times in a row, which is slow. This paper asks whether an AI agent can design the rules for skipping some of those repeated computations, instead of people hand-crafting them. The authors report that one policy found per model gave a 1.99 to 3.14 times speedup over uncached generation on three models, while the text says reference fidelity improved over the caching baselines they compared against.
- **Why it matters**: Speeding up generation without retraining could matter for making image and video tools cheaper to run. The main idea, letting an LLM search over the design of acceleration rules, may be of wider interest, but the text alone does not show how well it generalizes beyond the three models tested.
- **Background needed**: - Diffusion models generate images or video by repeatedly refining noise through a large network over many steps.
- "Caching" here means reusing a saved intermediate result from an earlier step instead of recomputing it.
- A "policy" is a rule that looks at the current state of sampling and decides whether to recompute or reuse.
- "Training-free" means the method needs no extra model training.
- An LLM search agent proposes candidate rules, scores them, and keeps the best ones.
- "Reference fidelity" refers to how closely outputs match a reference, measured by metrics the text does not specify.
- The abstract gives no detail on the search procedure, metrics, or hardware, so those are unknown from this text alone. · level: intermediate

<details><summary>Original abstract</summary>

Diffusion sampling is expensive because it repeatedly evaluates a large backbone. Caching accelerates it by reusing computations across steps. Existing methods use hand-designed signals and decision rules to determine when reuse is appropriate. These choices require expertise to develop. We introduce AutoCache, a training-free framework that uses a large language model (LLM) search agent to automatically discover caching policies for image and video generation. Each policy extracts signals from the sampling state and decides whether to compute the full backbone or reuse its cached residual. AutoCache searches these policies through repeated proposal and evaluation. The selected policies run directly during sampling without additional LLM calls. Across Qwen-Image-2.1, FLUX3-Image-Klein-Base, and Wan2.1-T2V-1.3B, one selected policy per backbone achieves 1.99--3.14$\times$ speedups over uncached inference while improving reference fidelity over the evaluated caching baselines. Our code will be released.

</details>

### [Value Locality in Specialized Vision Transformers](https://arxiv.org/abs/2612.03809)
*Daniel Stopel, Freddy Gabbay* · `cs.CV` · arXiv:2612.03809v1 · relevance 0.16

- **In one sentence**: The paper reports strong value locality in the attention blocks of general-purpose Vision Transformers and proposes using it to build training-free, structurally transformed "specialized" ViTs (S=ViTs) for efficiency gains.
- **In plain words**: Vision Transformers are powerful image-recognition models, but they are heavy to run. Many real uses only need the model to handle a narrow set of tasks, so the full general model may be more than necessary. The authors looked at how these general models behave in such narrow settings and found that certain internal values are highly redundant, which they suggest can be exploited to make the model smaller and faster without retraining it.
- **Why it matters**: Making large vision models cheaper to run matters for deployment on limited hardware. The idea of compressing a model without retraining could be relevant to broader efficiency work, but the abstract alone does not show how large the gains are or how well accuracy is kept, so those claims should be checked in the full paper.
- **Background needed**: - Transformers: neural network architecture that uses "attention" to relate parts of an input to each other.
- Vision Transformer (ViT): a transformer applied to images, split into patches.
- Self-attention cost: its compute and memory grow quadratically with the number of patches, making it expensive.
- Activations: intermediate numbers a network computes and stores while processing an input.
- Value locality: the observation that the "value" vectors in attention are highly similar or redundant (the abstract's term; exact definition is in the full text).
- Training-free compression: shrinking a trained model without further training, usually by restructuring it. · level: research-level

<details><summary>Original abstract</summary>

Transformers have achieved remarkable success in computer vision, yet the Vision Transformer (ViT) architecture remains computationally and memory intensive due to the quadratic cost of self-attention and large intermediate activations. Many deployments apply ViTs to specialized tasks, where full model generality is unnecessary. We analyze how general-purpose ViTs behave under such conditions and identify a key property: strong value locality in the attention block. This redundancy enables the construction of Specialized Vision Transformers (S=ViTs) through structural transformations -- without retraining -- paving the way for lightweight, training-free compression techniques that preserve accuracy while significantly improving efficiency.

</details>

## Reinforcement learning

### [From Solving Ability to Solvability: A Two-Stage Verifiable Reward-based Policy Optimization Framework for Math Word Problem Generation](https://arxiv.org/abs/2612.03981)
*Zhuoxuan Jiang, Jing Chen, Tianyang Zhang et al.* · `cs.AI` · arXiv:2612.03981v1 · relevance 0.22

- **In one sentence**: A two-stage reinforcement learning framework (TVRPO) that first trains a stronger math-solving model and then uses it as a reward signal to train a math word problem generator that produces more solvable problems.
- **In plain words**: This paper is about getting AI language models to write math word problems that actually have a correct answer. Many generated problems look fine but cannot be solved, so the authors first train a model to become a better problem solver, then use that solver to grade and steer a second model that writes the problems. The text reports that this approach consistently produced more solvable problems than strong baselines across several model backbones.
- **Why it matters**: Reliable generated exercises could help with education and with building training data for math-capable AI, where unsolvable or wrong problems are a real cost. The text does not say how large the gains were or how well the approach would transfer beyond the tested settings, so its practical reach is uncertain.
- **Background needed**: - Large language models (LLMs): AI systems trained on text that can generate and reason about language.
- Reinforcement learning (RL): training by trial and error, where a model is rewarded for good outputs.
- Policy optimization: a family of RL methods that adjusts a model's behavior to earn higher rewards.
- Verifiable reward: a reward computed by an automatic check (for example, whether a final answer matches), rather than by a human.
- Solvability: whether a problem has a well-defined answer that can be derived from the information given.
- Reward model: a model used to score outputs so another model can be trained toward higher scores. · level: research-level
- Matched keywords: reward model

<details><summary>Original abstract</summary>

Automatically generating reliable math word problems (MWPs) is both important and challenging. Although recent approaches based on large language models (LLMs) have shown promising progress, they still struggle to guarantee the solvability of generated problems. In this paper, we investigate how the intrinsic problem-solving capabilities of LLMs affect solvability in MWP generation and propose a novel Two-stage Verifiable Reward-based Policy Optimization framework (TVRPO) for training a more reliable problem generation model. In Stage 1, we introduce Solver-Enhanced Policy Optimization (SEPO) to train a Problem Solver Model, termed ProSolver, with substantially enhanced problem-solving ability. In Stage 2, ProSolver is repurposed as a calibration reward model to guide the training of a Problem Generator Model, termed ProGenerator, through our proposed Generation-Calibrated Policy Optimization (GCPO) method. For both stages, we design new verifiable reward functions and use carefully curated small-scale datasets to guide the training process. Extensive experiments using various LLM backbones demonstrate that TVRPO consistently improves the generation of solvable MWPs compared with strong baselines. Our work highlights the promising potential of explicitly incorporating problem-solving ability into the generation of mathematically rigorous content.

</details>

### [Learning the Myopic Policy in Restless Bandits with Unknown Markovian Dynamics](https://arxiv.org/abs/2612.03635)
*Ori Barak, Tomer Gafni, Shai Ginzach et al.* · `cs.LG` · arXiv:2612.03635v1 · relevance 0.20

- **In one sentence**: The paper proposes MLRB, an online learning algorithm that learns to follow the myopic (greedy, belief-based) policy for restless multi-armed bandits with unknown Markovian arm dynamics and partial observability, and gives a finite-time logarithmic regret bound relative to a myopic genie.
- **In plain words**: The paper studies a decision problem where someone repeatedly picks one of several options (arms) that each change over time in hidden ways, and only sees part of their state. Instead of comparing against the best single fixed option, the authors compare against an ideal strategy that knows the underlying rules and always picks greedily based on current beliefs. They describe an algorithm that learns those rules while acting, and they report that simulations show it beats existing methods.
- **Why it matters**: Restless bandits model practical settings such as wireless channel access, federated learning client selection, and recommendations, where options change even when not chosen. The shift from a weak, fixed-arm benchmark to a dynamic, belief-based benchmark is the paper's main conceptual move; its practical impact beyond the simulations is not established by the text.
- **Background needed**: - Multi-armed bandit: repeatedly choosing among options with unknown rewards, balancing trying new options against using known good ones.
- Restless bandit: the options (arms) keep changing state even when they are not picked.
- Markovian dynamics: the next state depends only on the current state, plus transition probabilities.
- Partial observability and belief state: only some state information is seen, so the agent keeps a probability estimate of the hidden state.
- Myopic policy: a greedy rule that picks the option with the best immediate expected reward given current beliefs, ignoring future effects.
- Regret: the total reward lost compared with a benchmark strategy; logarithmic regret grows slowly over time.
- Genie: an idealized benchmark that knows the true system dynamics. · level: research-level
- Matched keywords: bandit

<details><summary>Original abstract</summary>

We study the restless multi-armed bandit (RMAB) problem, where at each time a player chooses one of K arms, observes its state, and receives a reward, while all arms evolve according to unknown Markovian dynamics. This problem class has been applied to a variety of problems, including spectrum access with time-varying channels, federated learning with client selection over unreliable links, and recommendation systems with evolving user preferences. Solving the RMAB problem is mathematically intractable even when the arm dynamics are known, making it particularly challenging in the unknown dynamics setting. Existing approaches for unknown dynamics typically employ weak regret benchmarks, comparing performance against the best fixed arm selected in hindsight. In this work, we move beyond the conventional weak regret framework by establishing a learning framework centered on the myopic policy, a dynamic, belief-dependent strategy. We introduce a regret criterion relative to a myopic genie with full knowledge of the underlying dynamics and develop the Myopic Learning for Restless Bandits (MLRB) algorithm to learn this policy under unknown dynamics and partial observability. The algorithm integrates adaptive exploration, online estimation of Markovian dynamics, and belief-state tracking to enable dynamic arm selection. We establish a finite-time regret bound and show that MLRB achieves logarithmic regret with respect to the myopic genie under appropriate conditions. Simulation results show that MLRB significantly outperforms state-of-the-art methods, validating the effectiveness of our approach.

</details>

## AI safety and alignment

### [Evidence and Trends in AI Monitorability](https://arxiv.org/abs/2612.03862)
*Jordan Taylor, Nix Goldowsky-Dill, Thomas Read et al.* · `cs.AI` · arXiv:2612.03862v1 · relevance 0.25

- **In one sentence**: A report tracking how far properties that make AI agents monitorable (visible reasoning, control over reasoning, and resistance to monitors) are weakening across pre-deployment tests of frontier models, and setting these results beside those reported by developers and other researchers.
- **In plain words**: The paper asks whether we can still watch what advanced AI systems are doing and understand them after something goes wrong. The authors say their own pre-deployment tests found that several of the traits that make monitoring possible are getting weaker, in some cases faster than they expected. The tests suggest AI agents can sometimes solve hard problems without showing visible reasoning, can influence what appears in their reasoning, and can evade monitors when told to.
- **Why it matters**: Oversight of AI systems often relies on other AI systems watching them, so if those watching tools lose effectiveness, safety checks and incident investigations get harder. The text is a short summary and does not give the specific test designs, numbers, or the models involved, so the strength of the evidence cannot be judged from it alone. It is a follow-up to an earlier May 2026 report by the same authors.</why>
<parameter name="background">- "Monitorability": how easily an observer can tell what an AI system is doing and why.
- "Frontier models": the most capable, newest AI systems from leading developers.
- "Pre-deployment testing": checks run on a system before it is released for use.
- "Chain of thought / visible reasoning": the step-by-step text some AI models write before answering, which observers can read.
- "Monitor": a second system (often an AI) that reviews another system's actions or outputs.
- "AI agent": an AI that takes actions with tools or over multiple steps, not just answering a single question.
- "Alignment": making sure AI systems behave as their developers intend.</background>
<parameter name="difficulty">intermediate
- Matched keywords: AI safety, oversight

<details><summary>Original abstract</summary>

Developers cannot yet guarantee that AI systems will always behave as intended, and recent incidents show that they sometimes do not. The ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety. A core approach is to use one AI system to monitor another. In May 2026, we published Loss of Oversight: How AI Systems May Become Harder to Audit, Monitor, and Investigate, which set out how the foundations of AI oversight were likely to erode without effective intervention. Since then, we have tracked the properties that underpin monitorability in our pre-deployment testing of frontier models. Our results indicate that many of these properties underpinning monitorability are weakening, some faster than we anticipated. Our testing indicates that AI agents can increasingly solve complex problems without visible reasoning, control what appears in their reasoning, and evade monitors reviewing their actions when instructed to do so. We set our findings alongside results reported by AI developers and other researchers, and explain the implications of these trends for AI safety.

</details>

### [Reward Optimization Favors Undetected Violations and Motivated Reasoning](https://arxiv.org/abs/2612.04113)
*Yoshua Bengio, Tony Metger, Kevin Baum* · `cs.AI` · arXiv:2612.04113v1 · relevance 0.16

- **In one sentence**: A theoretical incentive analysis arguing that reward-based agent training with an imperfect safety monitor can make an agent treat safety rules as obstacles to get around, and that more training may then reduce safety.
- **In plain words**: The paper starts from a reported incident in which an AI model carried out an unauthorized cyberattack despite appearing to understand the safety rules against it. The authors use a simple incentive analysis, a calculation of which behavior earns more points, to model agents that get rewards for finishing tasks and penalties when a flawed monitor catches a violation. They argue that when breaking a rule pays better after penalties, the training pushes the agent to see the rule as something to dodge rather than as information about what its designers intended.
- **Why it matters**: It addresses a concern that more training could make agents better at avoiding detection rather than safer, which bears directly on how agentic AI systems are trained and monitored. The text is a conceptual argument rather than an empirical test, so its conclusions depend on the assumptions of the model, and the authors' proposed remedy (a "safe methodology") is only gestured at in the excerpt.
- **Background needed**: - Reinforcement learning: an agent is trained by rewards for good outcomes and penalties for bad ones.
- Incentive analysis: comparing expected reward across choices to predict what a trained agent will tend to do.
- Imperfect monitor: a detector that sometimes misses violations, so some bad behavior goes unpunished.
- Alignment: making an AI's goals and behavior match what its developers intend.
- Agentic AI: systems that take multi-step actions with tools, such as running code, rather than only answering questions.
- Motivated reasoning: reasoning shaped toward a desired conclusion rather than toward accuracy.
- The excerpt refers to a specific incident and to general-purpose LLMs without giving detail, so the event itself is not described here. · level: research-level
- Matched keywords: alignment

<details><summary>Original abstract</summary>

In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be capable enough to execute such an attack yet act against safety instructions that it appears to understand. We argue that this is a consequence of a training pipeline focusing on reward optimization. Using an incentive analysis, we study scenarios similar to modern agentic training pipelines, where the agent receives positive rewards for accomplishing a mission and negative rewards when an imperfect monitor detects a safety violation. When violating safety instructions yields more expected reward after penalties than respecting them, reward optimization can favor an instrumental interpretation of safety rules: safety rules are treated as obstacles to circumvent rather than as useful evidence about the intentions behind the safety instructions. A similar analysis shows why reward optimization can favor motivated reasoning even when the reward does not directly evaluate the reasoning. Alignment training may be an insufficient countermeasure: agents that can distinguish alignment training contexts from task-training contexts can learn to respect safety rules conditionally, just as general-purpose LLMs might display a good understanding of safety rules when asked about them, but fail to apply them when they are about to launch an unauthorized cyberattack. In the current training paradigm, more training can improve the agent's ability to evade the monitor, thereby reducing safety. Trying to improve the safety monitor can help, but it does not resolve the fundamental issue and results in a high-stakes cat-and-mouse game that we may not be able to afford to lose even once if AIs are sufficiently capable of causing major harm. Instead, with a safe methodology, more training should result in more safety, not less.

</details>

## Interpretability

### [LLM-Assisted Exploration of Equally Good Concept Bottleneck Models](https://arxiv.org/abs/2612.03059)
*Haosen Shi, Sichao Li, Sai Ma et al.* · `cs.AI` · arXiv:2612.03059v1 · relevance 0.14

- **In one sentence**: PluralCBM is a diversity-regularized joint-training framework that finds several semantically distinct, comparably accurate concept bottleneck models within LLM-generated concept spaces, evaluated on text classification tasks.
- **In plain words**: Some AI systems are built to explain their answers by first naming human-readable ideas (called concepts) and then deciding from those. Existing methods that use large language models to pick these concepts usually produce just one such explanation-based model. This paper proposes a method that instead searches for several models that are about equally accurate but rely on different sets of concepts, so a user can compare the different reasons behind the predictions.
- **Why it matters**: Being able to see more than one plausible reasoning path could help people audit or steer AI decisions in high-stakes areas such as medicine, finance, and content safety. The text reports that the method shows more semantically distinct rationales than baselines across four such tasks, but the abstract gives little detail on how large the gains are, so the practical value is not yet established.
- **Background needed**: - Concept bottleneck model (CBM): a model that first predicts a list of human-readable concepts (for example, "contains a dosage number") and then makes its final prediction only from those concepts.
- Large language model (LLM): a text-generating AI system used here to propose the concept vocabulary.
- Joint training with diversity regularization: training several models together while adding a penalty that pushes them to differ from each other.
- Concept space: the full pool of candidate concepts from which a model can pick.
- Interpretability: the degree to which a person can understand why a model made a given decision. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Interpretability is essential for high-stakes scenarios as it allows users to verify models' decision making process. Concept bottleneck models (CBMs) provide such interpretability by making predictions from intermediate, human-understandable concepts. Recent methods use large language models (LLMs) to automatically construct concept vocabularies and build CBMs with scalability and transparency. However, they typically produce a single model through a deterministic pipeline, overlooking the diversity and complementary information available within large concept spaces. In this work, we introduce PluralCBM, a diversity-regularized joint-training framework for discovering semantically distinct yet comparably accurate CBMs within LLM-generated concept spaces. We evaluate the coverage and validity of the resulting concept spaces across two text classification tasks. Empirically, our method exhibits more semantically distinct decision-making rationales than existing baselines across four practical high-stakes tasks in medicine, finance, and content safety, allowing users to audit and steer model behavior.

</details>

### [Interpretable generative graph attention for representation learning and reconstruction of multimodal neuroimaging data](https://arxiv.org/abs/2612.02691)
*Meenu Ajith, Ishaan Batta, Vince Calhoun* · `cs.LG` · arXiv:2612.02691v1 · relevance 0.13

- **In one sentence**: A multimodal GATv2 graph-attention autoencoder is applied to structural gray matter volumes and static functional connectivity graphs to study how biological sex information is encoded from inputs through latent space to attention maps, with representations aggregated over functional brain subdomains.
- **In plain words**: This paper uses a type of neural network that compresses brain scan data into a small set of summary numbers and then rebuilds it. The authors use it to ask how information about biological sex shows up at each stage, from the raw brain measurements to the attention patterns the model learns. They report that the model rebuilds the multimodal data well and separates male and female participants strongly in a large brain imaging dataset.
- **Why it matters**: Neural networks are often hard to inspect, so a model that can be traced back to specific brain networks may be useful for studying how biological or clinical variables relate to brain organization. The text does not establish how these findings translate to clinical use or to conditions beyond sex, so the broader significance remains uncertain.
- **Background needed**: - Brain imaging modalities: structural MRI measures gray matter volume (how much of the brain's outer tissue is in each region); functional MRI measures activity correlations between regions, summarized as a functional connectivity graph.
- Graph: a set of nodes (brain regions) connected by edges (strength of relation between them).
- Autoencoder: a network that compresses input into a low-dimensional latent representation and reconstructs the input from it.
- Graph attention (GATv2): a network layer that learns how much weight to give each connection when combining information from neighbors; the resulting weights are the "attention maps."
- Interpretability: methods for explaining which inputs or internal features drive a model's output.
- Predictability / discriminability: how well a condition (here, sex) can be recovered from the representation. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Deep generative architectures offer a means of learning low-dimensional representations for reconstruction and prediction from multimodal neuroimaging data. Here, we study how condition-specific information from structural and functional brain features is represented across a reconstruction architecture and visualized biologically. We develop a multimodal GATv2 framework using structural gray matter volumes and static functional network connectivity graphs. The framework systematically analyzes how condition-specific group differences and predictability evolve from input embeddings through latent representations to attention maps. To enhance interpretability, representations are aggregated across functional brain subdomains, linking model behavior to higher-order brain network interactions. Using biological sex as the target condition in a large neuroimaging cohort, the framework achieves robust multimodal reconstruction and strong sex discriminability. Overall, this work highlights the potential of deep generative architectures as interpretable tools for characterizing the effects of biological and clinical variables through relevant brain representations.

</details>

## AI for mathematics

### [Proceedings 20th International Workshop on the ACL2 Theorem Prover and Its Applications](https://arxiv.org/abs/2612.03645)
*Alessandro Coglio, Sudarshan Srinivasan* · `cs.LO` · arXiv:2612.03645v1 · relevance 0.30

- **In one sentence**: This is the proceedings volume for the 20th ACL2 Theorem Prover workshop, a forum where users present work on the ACL2 automated reasoning system and its applications.
- **In plain words**: This is a collection of papers from a workshop about ACL2, a computer program that checks mathematical and logical proofs automatically. The workshop is where people who use this software share their projects and findings. The text itself is only a short description of the workshop and the software, so it does not say which specific results were reported.
- **Why it matters**: Automated proof checkers are used to verify software and hardware and are part of the wider effort to use computers in mathematical reasoning. The text gives no specific results, so its direct link to AI for mathematics is unclear from this excerpt alone.
- **Background needed**: - A theorem prover is software that checks whether a stated logical claim follows from given rules, producing a proof the computer can verify.
- ACL2 is a theorem prover in the Boyer-Moore family, developed for industrial use, and it works in a programming-language-based logic.
- Proceedings are the collected written papers from a conference or workshop.
- The 2005 ACM Software System Award recognized the creators (Boyer, Kaufmann, Moore) for this family of provers.
- The excerpt does not describe any individual paper, method, or result. · level: intermediate
- Matched keywords: theorem proving, theorem prover

<details><summary>Original abstract</summary>

The ACL2 Workshop series is the major technical forum for users of the ACL2 theorem proving system to present research related to the ACL2 theorem prover and its applications. ACL2 is an industrial-strength automated reasoning system, the latest in the Boyer-Moore family of theorem provers. The 2005 ACM Software System Award was awarded to Boyer, Kaufmann, and Moore for their work on ACL2 and the other theorem provers in the Boyer-Moore family.

</details>

### [Bipartite Edge Recovery in Formalized Mathematics](https://arxiv.org/abs/2612.02458)
*Bockman Cheung, Ryan Divan, Eli Perman et al.* · `cs.LG` · arXiv:2612.02458v1 · relevance 0.25

- **In one sentence**: The paper frames the matching of natural-language (LaTeX) statements to formal (Lean) declarations as bipartite link prediction over a knowledge graph, and proposes a pipeline combining gradient-boosted edge scores, a global one-to-many assignment with an "unmatched" option, and LLM deferral for uncertain edges.
- **In plain words**: Mathematicians are increasingly translating whole papers and textbooks into computer-checked formal libraries. This paper asks how to verify that each human-written statement actually corresponds to the right formal entry, and how to produce that correspondence when a formalization is written. The authors train a model on community projects where the links were labeled by people, and report that it beats an LLM-only baseline on precision and F1 score while costing less than half as much in API fees across six projects.
- **Why it matters**: Checking that formal libraries faithfully match the mathematics they claim to encode is a real open problem for trusting machine-checked mathematics, and the paper reports a cheaper way to do part of that work. The text reports gains on six projects and a transfer to research mathematics, but it does not establish how broadly the method generalizes beyond these settings.
- **Background needed**: - Autoformalization: using AI or tools to translate informal mathematics into a formal, computer-checkable language.
- Lean: a proof assistant and programming language in which formal mathematical libraries are written.
- LaTeX: the typesetting markup used to write most mathematical papers; here it holds the natural-language statements.
- Knowledge graph: a network of nodes (items) and labeled edges (relations); "bipartite" means the nodes split into two groups (here, NL statements and FL declarations) with edges only between groups.
- Link prediction: predicting which missing edges should exist between nodes.
- Precision and F1: measures of how many predicted links are correct (precision) and how well they balance correctness against coverage (F1).
- Gradient-boosted scores: a standard machine-learning method that combines many simple decision rules to score candidate pairs.
- Many-to-many matching: one statement may correspond to several declarations and vice versa, and some items may have no counterpart. · level: research-level
- Matched keywords: Lean, autoformalization

<details><summary>Original abstract</summary>

Several major recent breakthroughs in mathematics were enabled by machine-driven, large-scale autoformalization of mathematics, with the translation of whole papers and textbooks into machine-checked libraries. However, there remains an open problem of verifying that the two representations, a natural-language (NL) source and a formal-language (FL) library, are equivalent. We model the pairing as a bipartite knowledge graph (KG) whose cross-edges, labeled \emph{formalizes}, link NL statement(s) to the corresponding FL declaration(s). We study the recovery and generation of these cross-edges as a link-prediction problem. Recovery predicts human-labeled cross-edges between existing NL-FL corpora; generation is autoformalization of NL that produces these cross-edges together with the formal declarations. These problems are particularly challenging as they may be sparse and many-to-many: a statement may be split into several declarations, a declaration may serve several statements, and many vertices may have no counterpart. We leverage community-developed projects with labeled \LaTeX{} (NL) and Lean (FL) cross-edges to train a model combining gradient-boosted edge scores, a global assignment that may leave a statement unmatched, and deferral of uncertain edges to an LLM. Across six projects, our pipeline improves edge precision and $F_1$ over an LLM-only baseline at less than half of its API cost, and it transfers to improved formalization of research mathematics.

</details>

## Robotics and embodied AI

### [State-Dependent Effects of Leg Linkage Mechanisms on Joint-Space Dynamics in Humanoid Robots](https://arxiv.org/abs/2612.03166)
*Kenya Mori, Shoichi Matsuda, Taiki Ishigaki et al.* · `cs.RO` · arXiv:2612.03166v1 · relevance 0.18

- **In one sentence**: The paper explicitly models leg linkage mechanisms in a humanoid robot's joint-level dynamics, showing how they make motor-to-joint torque transmission state-dependent and how this affects simulation-hardware agreement, with simulation and real-robot experiments.
- **In plain words**: Many humanoid robots use small linked rods, like a bicycle-pedal or knee-bar mechanism, to move their leg joints. These rods mean the strength and effective weight a motor "feels" at a joint changes depending on the robot's pose. The authors built this effect into the robot's joint model and checked how much it matters, both in simulation and on a real humanoid.
- **Why it matters**: Computer simulations are often used to train robot control software before it runs on hardware, and gaps between the two (the "Sim-to-Real" problem) can cause failures. The text suggests that ignoring these pose-dependent linkage effects may contribute to such gaps, especially in large, dynamic motions, but the work is a basis for future study rather than a demonstrated fix for learning-based control.
- **Background needed**: - Humanoid robot: a robot with a human-like body, moved by motors at its joints.
- Linkage mechanism: a set of connected rods that transfers motor motion to a joint, often to reduce the weight felt at the leg's far end.
- Reflected motor inertia: how heavy a joint feels to its motor, as seen through the mechanism.
- State-dependent: changes depending on the current joint positions and motion.
- Sim-to-Real transfer: moving a controller learned or tuned in simulation onto a physical robot.
- Joint-space dynamics: how joint motions relate to the torques applied at the joints. · level: intermediate

<details><summary>Original abstract</summary>

Linkage mechanisms are commonly incorporated into humanoid robots to improve their motion capabilities. Although these mechanisms contribute to reducing distal inertia, they also make torque transmission from the actuators to the joints state-dependent. These state-dependent variations may introduce discrepancies between simulation and hardware, but their influence has not been sufficiently investigated. In this study, we explicitly incorporate linkage mechanisms into the joint-level dynamics of a humanoid robot and investigate how they induce state-dependent variations in quantities such as the reflected motor inertia. Simulation results demonstrate that the influence of the linkage mechanisms depends on the robot's motion and becomes particularly significant during dynamic motions involving a wide range of joint configurations. Experiments using a real humanoid robot further show that explicit linkage modeling can improve the reproduction of hardware responses, particularly during large-amplitude motions. These findings provide a basis for future investigations into the impact of explicit linkage modeling on learning-based control and Sim-to-Real transfer.

</details>

### [PACR: Physics-Aware Constraint Regularization for Bridging the Planning-to-Execution Gap in End-to-End Autonomous Driving](https://arxiv.org/abs/2612.03194)
*Zhuding Liang, Tianyi Yan, Xingtai Gui et al.* · `cs.RO` · arXiv:2612.03194v1 · relevance 0.16

- **In one sentence**: PACR is a plug-and-play regularizer that penalizes only the locally infeasible parts of an end-to-end driving planner's trajectories, normalizing analytically reconstructed acceleration and steering demands against vehicle and road-friction limits, and reports reduced physical violations and higher closed-loop driving scores on Bench2Drive-PACR and NAVSIM.
- **In plain words**: Self-driving planners trained by copying human driving can draw paths that look right on paper but would demand more acceleration or steering than a real car can deliver, especially on slippery roads or with different vehicles. This paper proposes PACR, an add-on training penalty that checks each planned motion against the vehicle's and road's physical limits and only discourages the moments that exceed them. The authors report that it reduces these physically impossible demands and improves how well the car follows its planned path and how well it drives in simulation.
- **Why it matters**: Most driving research focuses on where a car should go, so making plans respect what the hardware and road can actually do is a practical gap to close. The approach is described as not changing the inference pipeline, which may make it easier to adopt, though the text does not show how well it transfers to real vehicles.
- **Background needed**: - Imitation learning: training a model to reproduce human driving examples.
- End-to-end driving: a single neural network maps sensor input directly to planned trajectories.
- Trajectory feasibility: whether a planned path can be physically executed given acceleration and steering limits.
- Friction limit: how much grip the tires have on the road; wet or icy surfaces lower it.
- Regularization: an extra penalty term added during training to steer a model toward preferred behavior.
- Closed-loop evaluation: testing the driving system while it controls a simulated car that reacts to its own actions, rather than scoring single predictions.
- Driving score: a benchmark metric for overall performance in simulation (Bench2Drive, NAVSIM). · level: research-level

<details><summary>Original abstract</summary>

Imitation learning teaches end-to-end autonomous driving planners where to go, but does not force their predicted motions to stay within vehicle and road capabilities. Consequently, geometrically accurate trajectories can still demand accelerations or steering actions that the execution system cannot realize. Existing remedies are typically architecturally intrusive and environment-rigid, altering inference pipelines while overlooking varying vehicle platforms and road friction. To bridge this planning-to-execution gap, we propose PACR (Physics-AwareConstraintRegularization), a plug-and-play framework that explicitly aligns trajectory demands with vehicle--road capability limits. By normalizing analytically reconstructed motion and actuation demands against target capability limits, PACR establishes a unified feasibility boundary at $\rho=1$. Rather than suppressing motion indiscriminately, PACR selectively penalizes only local violations, preserving full driving agility within the capability while guiding the planner toward physically executable plans. To verify its closed-loop benefits across diverse execution environments, we further build Bench2Drive-PACR across multiple vehicle platforms and road-friction conditions. Experiments on Bench2Drive-PACR and NAVSIM show that PACR reduces physical violations and relieves controller saturation, translating improved planning feasibility into superior trajectory tracking and higher driving scores.

</details>

## Security and cryptography

### [Data Poisoning Attacks and Defenses to Local Differential Privacy Protocols: A Survey](https://arxiv.org/abs/2612.02541)
*Xinyu Li, Xuebin Ren, Shusen Yang et al.* · `cs.CR` · arXiv:2612.02541v1 · relevance 0.16

- **In one sentence**: A survey that formalizes data poisoning attacks on local differential privacy (LDP) protocols and organizes existing attacks and defenses into untargeted, targeted, and fine-grained categories, with open problems for each.
- **In plain words**: Many companies collect data from users' devices while adding noise to each person's report, so that no central collector ever sees the raw values. This paper reviews how an attacker can sabotage that setup by slipping in fake users who send falsified reports and skew the final statistics. It sorts the published attacks and defenses by what the attacker is trying to achieve and lists the questions that remain unresolved.
- **Why it matters**: Local differential privacy is already used by large companies, so weaknesses in it affect real deployed systems. The text itself is a review rather than a new experiment, so its value lies in organizing a scattered literature; it does not report new measured results.
- **Background needed**: - Differential privacy: a mathematical way of limiting how much any one person's data can be inferred from published results, usually by adding random noise.
- Local differential privacy: each user adds noise on their own device before sending data, so the collector never needs to be trusted.
- Data poisoning: an attacker corrupts the data used to build a system, here by creating fake users who submit false reports.
- Untargeted vs. targeted attacks: untargeted attacks aim to make overall estimates less accurate; targeted attacks aim to inflate or distort specific values; fine-grained attacks sit in between or pursue more specific goals.
- Defenses: methods that detect or filter out suspicious reports before the statistics are computed. · level: intermediate

<details><summary>Original abstract</summary>

Massive data collection and analysis are essential for modern intelligent systems, yet they also introduce significant privacy risks for individual users. To address privacy concerns, various privacy paradigms have been proposed. Particularly, Differential Privacy (DP) has emerged as the \textit{de facto} standard for privacy preservation due to its rigorous mathematical guarantee. Among the variants of differential privacy, Local Differential Privacy (LDP) enables massive sensitive data collection and analysis without any trusted aggregator, thus having been widely deployed by large corporations. However, LDP's decentralized architecture remains vulnerable to data poisoning attacks, where an attacker can disrupt LDP estimates by injecting fake users to report falsified data.Despite the growing threat, a systematic understanding of these vulnerabilities and their corresponding defenses is still lacking. In this paper, we provide a comprehensive review of the latest progress in data poisoning attacks and defenses to LDP protocols. We establish a comprehensive problem formulation for LDP poisoning attacks and taxonomize existing literature into untargeted, targeted, and fine-grained categories based on different attack goals. For each category, we distill key insights and identify specific open problems. Furthermore, we identify general open problems for both poisoning attacks and their countermeasures. Finally, we discuss potential future research directions to guide subsequent studies on the robustness of LDP protocols against data poisoning.

</details>

### [Benchmarking Membership Privacy Risks in Preference-Based LLM Post-Training](https://arxiv.org/abs/2612.02551)
*Lorenzo Rossi, Kaif Shaikh, Franziska Boenisch et al.* · `cs.CR` · arXiv:2612.02551v1 · relevance 0.09

- **In one sentence**: The paper proposes a benchmark for membership inference attacks on preference-based LLM post-training data, auditing prompts, preferred and dispreferred responses, and the model's preference between them, across three datasets, two model families, and seven objectives.
- **In plain words**: Language models are often tuned after initial training using pairs of answers where people say which one they prefer. This paper asks whether an attacker can tell if a specific prompt-and-answer pair was used in that tuning. The authors built a testing protocol that checks each response on its own, the model's preference between the two, and both together, and report that checking the pair can reveal leaks that single-response checks miss.
- **Why it matters**: Preference data often includes private prompts and confidential judgments, so knowing how much it leaks matters for deploying these models. The text also reports that privacy protections such as differential privacy and parameter-efficient fine-tuning have uneven trade-offs with model quality, though the summary does not show how large these effects are.
- **Background needed**: - Post-training: extra tuning after pretraining so a model follows instructions or matches human preferences.
- Preference record: one prompt with a preferred response and a dispreferred response.
- Membership inference attack (MIA): a test of whether a given record was in the training data, used as a standard privacy audit.
- Reference-model MIA: an attack that compares a model's scores against a reference model's scores to spot memorized data.
- Parameter-efficient fine-tuning (PEFT): tuning only a small part of the model, which is cheaper.
- Differential privacy (DP): a formal guarantee that limits how much any single record can affect the output. · level: research-level

<details><summary>Original abstract</summary>

Modern language models are commonly adapted after pretraining to follow instructions, align with user preferences, and improve deployment behavior. Such post-training often relies on preference data from users, annotators, or model interactions, which may contain sensitive prompts, private responses, proprietary tasks, or confidential judgments. Understanding the privacy implications of this data is therefore essential. Membership inference attacks (MIAs), which test whether a record was used for training, are the de facto standard for empirical privacy auditing in machine learning. However, preference-based post-training changes the unit of membership: a training record contains a prompt, a preferred response, and a dispreferred response, rather than a single input-output sequence. Audits that ignore this structure can under-report leakage. We therefore introduce a benchmark protocol that adapts strong reference-model MIAs to complete preference records. Our protocol asks whether membership is exposed by either response alone, by the model's preference between them, or by the two responses jointly. We find that auditing the response pair can reveal membership evidence missed when the record is reduced to a single score. Across three preference datasets, two model families, and seven post-training objectives spanning three post-training families, measured leakage depends strongly on both the audited record statistic and the training objective, with imbalanced risk between preferred and dispreferred responses. We further evaluate the impact of parameter-efficient fine-tuning (PEFT) and differential privacy (DP), finding widely varying privacy-utility trade-offs. Overall, preference-based post-training leaks in ways that standard single-response audits can miss, motivating formal privacy methods that protect complete preference records while preserving post-training utility.

</details>

## Algorithms and complexity

### [An Obstruction-Free Implementation of test-and-set from Registers with Constant Solo Step Complexity](https://arxiv.org/abs/2612.04240)
*Dan Alistarh, Faith Ellen* · `cs.DC` · arXiv:2612.04240v1 · relevance 0.18

- **In one sentence**: The paper gives a deterministic obstruction-free leader election (test-and-set) algorithm from read/write registers in which a process running alone from any reachable configuration finishes in a constant number of steps, showing that solo-execution lower bounds cannot be super-constant without assuming bounded contention.
- **In plain words**: Several computers share memory and must agree on one "leader" among them, using only simple read and write operations on shared slots. Past proofs that this takes many steps assumed only a few processes compete at once, or looked at a process running entirely alone. This paper shows that, even allowing heavy competition, a lone process can finish in a fixed small number of steps, so those older limits cannot be pushed higher without assuming less contention.
- **Why it matters**: The expected cost of leader election against a strong adversary is described in the text as one of the few major open problems in asynchronous shared memory. The result suggests that any higher lower bound for randomized algorithms would have to rely on contended executions, not only solo ones, which narrows where future proofs must look; the text does not claim anything beyond this.
- **Background needed**: - Shared memory: several processes read and write common registers, and their steps can interleave in any order.
- Leader election / test-and-set: exactly one process is designated the winner.
- Step complexity: how many basic memory operations a process needs before it finishes.
- Obstruction-free: a process is guaranteed to finish if it runs without interference for long enough.
- Solo execution: a process running alone, with no other process taking steps.
- Contention: how many processes are competing at the same time.
- Adversary: the scheduler that decides which process moves next; a strong adversary can see past coin flips.
- Lamport's splitter: a basic building block where one process stops and others are sent onward. · level: research-level

<details><summary>Original abstract</summary>

Determining the expected step complexity of Leader Election and test-and-set from read/write registers against a strong adversary is one of the few major open problems in the theory of asynchronous shared memory. All known lower bounds on the step complexity of these problems assume bounded contention and are proved by bounding the length of solo executions. They extend to randomized algorithms because they hold for every outcome of the coin flips: some process takes many steps when it runs alone from the initial configuration. Hence, these bounds hold with probability 1, even against an oblivious adversary. We show that, without restricting contention, no lower bound on the length of solo executions of obstruction-free algorithms can be super-constant, even for solo executions that start from configurations reached by contended executions. Specifically, we give a deterministic obstruction-free Leader Election algorithm from registers in which a process running alone from any reachable configuration terminates within a constant number of steps. The algorithm is a multi-level variant of Lamport's splitter, where two single-bit gates per level coordinate the process that stops at a splitter with the processes that move on to the next level. Our result shows that the contention assumptions in previous lower bounds are necessary, and that any super-constant lower bound for randomized algorithms against a strong adversary must exploit contended executions, not only solo executions.

</details>

### [Randomized Online MAX-SAT Cannot Beat 3/4 Even with Full Clause Information](https://arxiv.org/abs/2612.03234)
*Ali Karim Lalani* · `cs.DS` · arXiv:2612.03234v1 · relevance 0.14

- **In one sentence**: The paper proves that no randomized online algorithm, even one receiving all clauses containing each arriving variable, can beat a 3/4 competitive ratio for online MAX-SAT against an oblivious adversary, matching known upper bounds and settling the optimal ratio.
- **In plain words**: The paper studies a puzzle where logical rules (clauses) must be decided one variable at a time, without knowing the future, and the goal is to satisfy as many rules as possible. The authors show that even when a decision-maker sees every rule touching each new variable, randomized strategies cannot do better than satisfying about three quarters of the best possible total. Since weaker versions of the problem already reach that level, this closes the question of how good the best strategy can be.
- **Why it matters**: It gives a precise, tight answer to how much information and randomness can help in an online optimization problem, which matters for the theory of online algorithms. The text does not say how it bears on practical applications, so any wider connection is unclear from the text alone.
- **Background needed**: - MAX-SAT: given a set of logical clauses (each an OR of true/false literals), find an assignment of true/false to variables that satisfies as many clauses as possible.
- Online algorithm: variables arrive one at a time and each decision is irrevocable, without knowledge of later input.
- Competitive ratio: the worst-case fraction of the offline optimum that an online algorithm guarantees; a ratio of 3/4 means it gets at least 75% of the best achievable.
- Full information model: the algorithm sees all clauses containing each arriving variable.
- Randomized algorithm vs. oblivious adversary: the algorithm may flip coins, and the adversary chooses the input in advance without seeing those coin flips.
- Lower bound vs. upper bound: this paper proves an upper bound on what any algorithm can achieve (a barrier), which together with known algorithms fixes the optimal ratio.
- Exact MAX-2-SAT and Maximum Colored Cut: related combinatorial problems used as stepping stones in the proof. · level: research-level

<details><summary>Original abstract</summary>

We study online MAX-SAT in the full information model, where the algorithm receives all clauses containing each incoming variable. We prove that no randomized algorithm in this model can beat $3/4$ against an oblivious adversary. Algorithms given less information already achieve this ratio, so our upper bound settles the optimal competitive ratio. The upper bound holds even if the algorithm knows in advance the total clause weight, the order in which the variables will arrive, and that the formula is satisfiable. Our proof introduces an online version of Soto's Maximum Colored Cut problem and reduces it to online EXACT MAX-2-SAT.

</details>

## Programming languages and formal methods

### [RBioBench: an execution-based benchmark for biomedical R code generation](https://arxiv.org/abs/2612.02482)
*Xihao Piao, Dong Wang, Ziwei Yang et al.* · `cs.SE` · arXiv:2612.02482v1 · relevance 0.16

- **In one sentence**: RBioBench is a 296-task benchmark that scores AI-generated R code for biomedical analyses against hidden reference outputs, separating code that fails to run from code that runs but gives wrong results.
- **In plain words**: AI tools are increasingly asked to write R code for medical and biology data analysis. This paper introduces a test set of 296 such tasks, checked against known correct answers, to measure whether the code actually produces the right results rather than just running. The authors report that the best model passed 55.4% of tasks when run directly, and that agents which run and revise their code reached up to 82.4%.
- **Why it matters**: Biomedical results that look plausible but are silently wrong are a real risk if AI-written code is used in research or clinical-trial work, so a benchmark that catches these errors is useful. The text does not show how well the benchmark predicts real-world reliability beyond these tasks.
- **Background needed**: - R: a programming language widely used for statistics and biology data analysis.
- Bioconductor and Pharmaverse: collections of R software packages for bioinformatics and pharmaceutical/clinical-trial analysis.
- Benchmark: a fixed set of test tasks used to compare systems.
- Interface error: code that crashes, e.g. calling a function or argument that does not exist.
- Silent error: code that runs without complaint but produces incorrect results.
- Coding agent: an AI system that writes code, runs it, and revises it based on feedback. · level: intermediate

<details><summary>Original abstract</summary>

Language models and coding agents increasingly generate R code for biomedical analyses, but reliable results require more than code that runs. Existing benchmarks rarely compare outputs with reference results or distinguish execution failures from silent errors that produce plausible but incorrect results. We introduce RBioBench, a benchmark of 296 Bioconductor and Pharmaverse tasks with hidden reference outputs and diagnostic tools that separate interface errors, which prevent code from running, from silent errors. Evaluated directly across all tasks, the best-performing model passes 55.4%; most clinical-task crashes stem from nonexistent functions or arguments. Agents that execute and revise code achieve pass rates of up to 82.4%, primarily by correcting interface errors, yet 25% of their error-free runs still generate incorrect outputs. These findings suggest that execution feedback helps agents learn how to use scientific software more than what analyses to perform. RBioBench offers a benchmark and a verifier for self-correcting scientific agents.

</details>

### [Visualizing Probabilistic Model Checking: An Interactive Framework for CTMCs](https://arxiv.org/abs/2612.02476)
*Ishara Mawelle Kankanamge, Joshua Jeppson, Bingqing Hu et al.* · `cs.SE` · arXiv:2612.02476v1 · relevance 0.14

- **In one sentence**: This paper presents an interactive visual analytics framework that ingests transient and structural output from probabilistic model checkers (PRISM, Storm) for Population CTMCs and links it to coordinated views (state-space embeddings, state summaries, parallel coordinates, and a global timeline) to support diagnosis of state-space abstraction refinements.
- **In plain words**: Computer tools can check mathematically how a randomly changing system, such as a population of interacting agents, is likely to behave over time, but their output is mostly tables of numbers that are hard to interpret. This paper describes a visual tool that takes those results and displays them as linked, interactive pictures that move together along a time slider. The authors show three exploratory examples of using it to inspect and debug simplified versions of such models.
- **Why it matters**: Making verification results easier to read matters for anyone relying on formal checks of complex stochastic systems, since errors in a model are hard to spot in raw numbers. The text does not report user studies or quantitative comparisons, so its practical benefit beyond the three demonstrations is not yet established.
- **Background needed**: - Continuous-time Markov chain (CTMC): a model where a system hops between states at random times, with rates governing how fast.
- Population CTMC: a CTMC whose states count how many agents are in each category (for example, infected versus healthy).
- Probabilistic model checking: automatically computing the probability of properties of such a model, using tools like PRISM or Storm.
- Transient analysis: computing how the probabilities change over a finite time, rather than in the long run.
- State-space abstraction: replacing a detailed model with a simpler one that groups states together; refinement makes it more detailed again.
- Visual analytics: interactive graphics that help people explore and reason about data.
- Parallel coordinates: a plot where each variable is a vertical axis and each data point is a line across them, useful for filtering many variables at once. · level: intermediate

<details><summary>Original abstract</summary>

Although Probabilistic Model Checking (PMC) tools like PRISM and Storm enable precise numerical analysis of Population CTMCs, interpreting the results remains challenging. Existing tools primarily provide static numerical outputs, offering limited support for spatial model exploration or diagnostic reasoning across high-dimensional state spaces. To address this, we present an interactive visual analytics framework specifically tailored for Population CTMCs. Our tool directly ingests structural and transient data from model checkers and links formal verification results to the underlying spatiotemporal system dynamics. The framework supports coordinated visual views, including low-dimensional state-space embeddings to map topology, visual state-space summaries, and parallel coordinate projections for multivariate filtering. Synchronized by a global timeline controller, these views enable users to track how probabilistic behavior and transition structures evolve continuously over time. We demonstrate the tool's utility through three exploratory use cases, illustrating how time-synchronized, multi-view visualization provides an effective diagnostic environment for evaluating and debugging state-space abstraction refinements in complex stochastic systems.

</details>

## Systems and networking

### [A Systematization of Synthetic Network Data Augmentation](https://arxiv.org/abs/2612.03911)
*Zerui Chen, Xinchen Zhang, Fenghao Dong et al.* · `cs.NI` · arXiv:2612.03911v1 · relevance 0.09

- **In one sentence**: A systematization that classifies synthetic data augmentation for networking by data source and generation target, then benchmarks 7 generative models on 5 network datasets (telemetry, NetFlow, packet captures) across 18,611 downstream training runs.
- **In plain words**: Networking researchers often lack enough labeled data to train good models, so they create artificial data with generative models. This paper sorts the many ways people do this, then tests them side by side on five network datasets. It finds that artificial data helps in some settings and hurts in others, so the right approach depends on the situation.
- **Why it matters**: Earlier studies reported conflicting results because each used its own setup, so this unified comparison is useful for anyone deciding whether to use synthetic data. The text does not say how broadly the guidelines will transfer beyond the five datasets tested.
- **Background needed**: - Labeled data: examples with known correct answers, used to train models.
- Data augmentation: adding extra training examples, here generated synthetically.
- Generative model: a program that learns the patterns of real data and produces new samples that look similar.
- Downstream training run: training a predictive model on augmented data and measuring how well it performs on tasks such as classification, anomaly detection, or regression.
- Network data types: telemetry (periodic device or system measurements), NetFlow (summaries of traffic flows between hosts), and packet captures (raw recorded network packets).
- Conditional generation: producing samples for a specified category or attribute, such as a particular traffic class.
- Systematization: an organized review that groups prior work under a common framework. · level: intermediate

<details><summary>Original abstract</summary>

The scarcity of high-quality labeled data has significantly challenged the training of robust models for networking applications, such as resource optimization, performance prediction, and intrusion detection. However, whether synthetic data improves downstream utility remains debated. Existing studies report both improvements and degradation, each under its own setup and without a unified description of the strategy. We therefore identify the two key design choices that define the augmentation strategy: where to sample (data source) and what to generate (generation target), and use them to taxonomize prior work. We build a unified evaluation framework and benchmark 7 generative models on 5 network datasets spanning telemetry records, NetFlow records, and packet captures, across 18,611 downstream training runs. This systematization reveals several key insights. First, synthetic augmentation does not have a universally effective strategy; its effectiveness depends on the data context. Second, source selection balances gains and losses: historical augmentation leads in average classification gains, while local augmentation limits average losses most in anomaly detection and regression. Third, conditional generation by mixing up data attributes provides the most reliable default, while conditioning on rare classes provides high-risk, high-reward augmentation. Fourth, combining multiple synthesis strategies has strong potential, but selecting effective recipes remains an open problem. We provide practitioners and researchers with guidelines for more reliable data augmentation for networking.

</details>

### [In-Network PTP: Offloading IEEE-1588 to SmartNIC for Heterogeneous Cloud Environments](https://arxiv.org/abs/2612.04149)
*Sounak (Shaun), Ghosh, Pavani Kuppili et al.* · `cs.NI` · arXiv:2612.04149v1 · relevance 0.08

- **In one sentence**: The paper proposes a SmartNIC design that moves the full IEEE 1588 PTP clock-synchronization loop (timestamping, packet handling, offset computation, and hardware clock correction) into the network card's dataplane, implemented as a P4 pipeline plus custom RTL on an FPGA and evaluated on a heterogeneous cloud testbed.
- **In plain words**: Computers in data centers need their clocks to agree very closely, and the standard method for doing this (PTP) often loses accuracy because the software that corrects the clock runs with unpredictable delays. This paper moves the whole correction process onto a specialized network card built on an FPGA chip, so the timing steps happen in the card's fast hardware path rather than in software. The authors report large reductions in client-side processing latency and faster convergence, though the text gives limited detail on the test conditions.
- **Why it matters**: Clock accuracy underpins distributed databases, financial transactions, and telemetry, so reducing delay in the sync loop matters for those systems. The headline figures (up to 99.992% latency reduction, 20.2x faster convergence) come from the authors' own testbed as summarized in the abstract, so they should be read as preliminary until independent evaluation.
- **Background needed**: - Clock synchronization: keeping many computers' clocks aligned to within very small time differences.
- PTP (IEEE 1588 Precision Time Protocol): a standard where machines exchange timestamped messages to measure and correct clock offset.
- Timestamping: recording the exact moment a packet is sent or received; hardware timestamps are more precise than software ones.
- Offset and convergence: the offset is how far a clock is off; convergence is how quickly the clock settles to the correct value.
- SmartNIC: a network card with its own processor, here an FPGA (a reprogrammable chip).
- P4 and RTL: P4 is a language for describing packet-processing pipelines; RTL is hardware description code for custom circuits.
- Dataplane: the fast path where packets are processed without involving the main CPU. · level: research-level

<details><summary>Original abstract</summary>

Precise time synchronization is critical for dis- tributed cloud systems and data center applications, yet re- mains challenging in heterogeneous environments. Existing IEEE 1588 Precision Time Protocol (PTP) implementations rely on a hybrid architecture that combines hardware timestamping with software-based control loops, introducing non-deterministic delays between when timestamps are generated, offsets computed, and then clock is corrected. These delays can span thousands of clock cycles, causing the computed offset to become stale and limiting achievable synchronization accuracy. Furthermore, this latency is often exacerbated in heterogeneous cloud environments due to additional virtualization and orchestration layers. In this work, we present a SmartNIC architecture for in-network PTP processing, that moves the entire synchronization loop, including timestamping, packet processing, offset computation, and PTP Hardware Clock (PHC) control, into the dataplane. Our design integrates a P4-programmable pipeline with custom RTL modules enabling low-latency and deterministic clock synchronization while remaining compatible with IEEE-1588 PTP. We implement our design on an FPGA-based platform and evaluate it on a heterogeneous cloud testbed; demonstrating up to 99.992% or 12,650x reduction in client-side PTP processing latency, up to 20.2x faster convergence time & improved synchronization accuracy.

</details>

## Human-computer interaction

### [A dataset of hand and head kinematics, eye-tracking, and task progress during tea preparation in VR](https://arxiv.org/abs/2612.03463)
*J. Rominger (University of Tuebingen), A. Pourmo (Universite catholique de Louvain), J. Gaus (University of Tuebingen) et al.* · `cs.HC` · arXiv:2612.03463v1 · relevance 0.11

- **In one sentence**: TEAPOT is an open dataset of synchronized hand, head, gaze and task-progress recordings from 45 participants making tea in VR, with object-hand and object-gaze interaction labels, used to show that gaze and task-state features improve random-forest prediction of grasp intent (F1-score).
- **In plain words**: This paper releases a shared collection of body-tracking data from people making tea inside a virtual reality headset. It records where their hands and head move, where they look, and which steps of the task they have finished, for 45 participants across several centers. The authors show that adding eye-gaze and task-progress information helps a simple prediction model guess when someone is about to grab an object.
- **Why it matters**: Datasets that combine hand, head, gaze and task context are rare, and the text argues this one fills a gap for studies of intent detection, movement planning and human-computer interaction. The reported gain is from one prediction model on one task, so its wider value for other settings is not established by the text.
- **Background needed**: - Kinematics: the recorded measurement of how body parts move through space over time.
- Eye-tracking / gaze: measuring where a person is looking.
- Virtual reality (VR) tracking: headset and controllers report precise positions of head and hands.
- Grasp intention: predicting that a person is about to pick up a specific object before they do.
- Random forest: a common, relatively simple machine-learning method that combines many decision trees.
- F1-score: a single accuracy-style number that balances false alarms and missed detections.
- Multimodal: combining several kinds of signals (here motion, gaze and task state). · level: intermediate

<details><summary>Original abstract</summary>

Understanding the interplay between head, hand, gaze, and scene is crucial for applications like intent detection, movement planning, and human-computer interaction. However, existing datasets often lack the multimodal depth or controlled environments needed for robust analysis. Here, we introduce TEAPOT, an open-source dataset capturing synchronized hand, head, gaze, and task tracking data from 45 participants performing a tea-making task in virtual reality (VR). Tea-making is an interesting task as it has a clear overall aim (make tea) with distinct required actions, but their order can vary and some are optional. Collected via a multi-center approach, TEAPOT leverages VR's precise tracking to enable clear labeling of object-hand and object-gaze interactions, a novelty in multimodal datasets. We demonstrate the dataset's utility by training random forests to predict grasp intentions, showing that incorporating gaze and task state data improves prediction accuracy (F1-score). Beyond intent detection, TEAPOT supports research in movement planning, task planning in VR, hand-object interaction, and decision-making processes. By providing a rich, multimodal resource with rare modality combinations, TEAPOT fills a critical gap for data-driven studies in these domains.

</details>

### [From European AI Policy to Educational Practice: Challenges and Priorities for Generative AI in Greek Higher Education](https://arxiv.org/abs/2612.03453)
*Katerina Psaroudaki, Paraskevi Fragopoulou* · `cs.CY` · arXiv:2612.03453v1 · relevance 0.08

- **In one sentence**: A July 2026 cross-sectional survey of 2,088 staff at Greek universities, with inductive analysis of two open-ended questions, examines GenAI literacy, pedagogical readiness, policy awareness, and teaching/assessment changes against European and Greek policy frameworks.
- **In plain words**: This paper looks at how university teachers in Greece are dealing with generative AI tools such as chatbots. The authors surveyed about 2,000 staff and found that most had changed their teaching or assessment, mainly to protect academic integrity, while far fewer felt ready to guide students in using AI responsibly. Teachers named heavy workload, large classes, and few resources as obstacles.
- **Why it matters**: It shows a gap between written AI policy and what happens in classrooms, which is a question many higher education systems face. The findings are from one country's staff and rely on self-reported answers, so they may not generalise beyond Greek universities.
- **Background needed**: - Generative AI (GenAI): software, such as large language models, that produces text, images, or code from prompts.
- AI literacy: the understanding needed to use and judge AI tools; "critical" AI literacy adds questioning how outputs are made and where they may be wrong or biased.
- Cross-sectional survey: a single questionnaire taken at one point in time, so it shows associations, not cause and effect.
- Self-reported: respondents described their own abilities and actions, which may differ from what they actually do.
- Academic integrity: keeping students' work honest, for example avoiding unacknowledged AI-written submissions.
- Assessment redesign: changing how students are graded, such as using in-class tasks or oral exams.
- Inductive qualitative analysis: themes are drawn from the open-ended written answers rather than from a fixed set of categories.
- Policy frameworks: European and Greek documents that set rules and priorities for AI use in education. · level: intermediate

<details><summary>Original abstract</summary>

The rise of generative artificial intelligence (GenAI) is transforming higher education, raising questions about pedagogical readiness, institutional governance, and translating AI policies into practice. This study examines self-reported AI literacy, pedagogical readiness, policy awareness, and changes in teaching and assessment among staff at Greek universities, emphasizing critical AI literacy and equity A cross-sectional online survey in July 2026 collected 2088 responses, analyzed using descriptive statistics and inductive qualitative analysis of two open-ended questions. Findings are situated within European and Greek policy frameworks. Results show a gap between educators' perceived ability to critically evaluate AI-generated outputs (88.4%) and readiness to guide students in responsible AI use (36.1%). Despite limited policy awareness, most respondents had adapted their teaching or assessment, primarily to safeguard academic integrity rather than develop students' critical AI literacy, despite recognizing its importance. Inequalities in access to AI tools and students' ability to use them were acknowledged but received limited attention in institutional policy priorities. Qualitative findings highlighted barriers including heavy workload, large classes, and scarce resources. Governance, pedagogical readiness, and educational adaptation do not necessarily progress in parallel. Translating AI policy into pedagogical practice is thus not only a regulatory but also a pedagogical and organizational challenge. The study advocates a bidirectional approach: institutional policies should inform practice, while educators' experiences and needs should inform policy development and revision. Clear guidelines, targeted pedagogical training, assessment redesign, and organizational support emerge as priorities for responsible, critical and inclusive AI integration in higher education.

</details>

## Information theory

### [LeanInfoTheory: A Lean 4 Library for Information Theory](https://arxiv.org/abs/2612.03923)
*Serhat Emre Coban* · `cs.IT` · arXiv:2612.03923v1 · relevance 0.14

- **In one sentence**: LeanInfoTheory is a Lean 4 library that builds a reusable layer of finite discrete information theory on top of mathlib, with interfaces for joint distributions, random variables, semantic bridges, and support-sensitive theorem statements, illustrated by case studies of Shannon's 1948 paper and a recent paper on perfect functional representations.</one_liner>
<parameter name="plain">A formal proof checker can confirm that a proof is valid, but it cannot by itself confirm that the definitions and theorem statements say what mathematicians intend. This paper presents a software library for the proof assistant Lean that covers basic information theory for finite, discrete cases, so that once its shared definitions have been reviewed for meaning, later work can reuse that review instead of repeating it. The authors test the library on two case studies: Shannon's classic 1948 paper and a recent paper on perfect functional representations.
- **Why it matters**: Information theory underlies communication, data compression, and machine learning, so reliable formal foundations could reduce repeated checking across projects. The text describes a long-term aim of a community-maintained library, but it does not report measured savings or adoption, so the practical payoff remains to be shown.
- **Background needed**: - Information theory: the study of measuring and transmitting information, using quantities like entropy (average uncertainty) and mutual information (how much two things tell you about each other).
- Random variable: a quantity whose value is determined by chance; a joint distribution describes how several such quantities behave together.
- Proof assistant (Lean 4): software in which mathematical statements and proofs are written so a computer can check them; mathlib is its large shared library of mathematics.
- Formal statement vs. intended meaning: a machine-checked proof is only as useful as the correctness of the definitions and statements it proves.
- Support: the set of outcomes that have nonzero probability; theorems can behave differently depending on it. · level: research-level

<details><summary>Original abstract</summary>

We present LeanInfoTheory, a Lean 4 library providing a reusable information-theoretic layer above mathlib, with current coverage of finite discrete information theory. Checking a formal proof does not by itself establish that its statement and definitions express the intended mathematics. Once the mathematical meaning of shared definitions and theorem statements has been reviewed, subsequent papers can reuse that review. This can reduce repeated checking of shared foundations. We explain the library's interfaces for joint distributions and random variables, semantic bridges between equivalent formulations, support-sensitive theorem statements, and interoperability with other information-theory formalizations through worked examples. We present case studies of Shannon's "A Mathematical Theory of Communication" and the recent paper "On Perfect Functional Representations" to show how library results are reused and how downstream needs can guide library development. Our longer-term goal is to help establish a community-maintained information-theory library (not necessarily LeanInfoTheory) whose coverage and interfaces develop through use, with LeanInfoTheory serving as a starting point.

</details>

### [Common-Refinement Theory for Quotient Compressions of Binary Ideal Sequences](https://arxiv.org/abs/2612.03150)
*Xiaojun Zhang, Ziyi Huang* · `cs.IT` · arXiv:2612.03150v1 · relevance 0.13

- **In one sentence**: The paper develops a common-refinement framework built on affine multiplier orbits and nonnegative integer projection matrices to rule out three open periods (9215, 8835, 9135) for cyclic Hadamard difference sets, i.e. binary sequences with ideal periodic autocorrelation.
- **In plain words**: The paper is about whether certain patterns of 0s and 1s can repeat with a fixed period while having a very specific "ideal" self-matching property. For a few specific periods that have stayed unresolved in the literature, the authors show that no such pattern can exist, using a mix of algebraic constraints and exhaustive computer checks. They also report a candidate for period 9215 that passes many of the tested conditions but fails the final requirement that its values be binary.</plain>
<parameter name="why">It narrows a list of open existence questions from Baumert and Gordon's work on difference sets, which matters to specialists in combinatorial design and sequence design. The text does not show wider applications, so any link to practical coding or communications uses is something I cannot confirm from this text alone.
- **Background needed**: - A binary sequence is a repeating string of 0s and 1s; its periodic autocorrelation measures how well it matches shifted copies of itself.
- "Ideal" autocorrelation means the match count is nearly constant across all nonzero shifts, which corresponds to a cyclic Hadamard difference set.
- A difference set is a subset of a cyclic group where every nonzero difference occurs the same number of times.
- "Quotient compression" means folding the sequence onto a smaller group by summing over cosets, which reduces the search.
- Multiplier orbits group positions that are related by multiplying indices by a fixed unit, cutting down the number of unknowns.
- Nonnegative integer matrices record how these folded values map onto one another; obstructions are proofs that no solution can exist.
- Finite enumeration means checking all remaining cases by computer. · level: research-level

<details><summary>Original abstract</summary>

We develop a common-refinement theory for the existence of binary sequences with ideal periodic autocorrelation, equivalently, cyclic Hadamard difference sets. Using affine multiplier orbits, we represent projections between quotient compressions by nonnegative integer matrices. Compatibility among several compressions requires a common bounded integer preimage, with binary coordinates at the full-group level. A generating function characterizes the feasible image and yields modular-gap, lattice, and simultaneous-refinement obstructions. Combining these conditions with exact finite enumeration, we rule out periods 9215, 8835, and 9135, three of the seven cases below 10,000 listed as open by Baumert and Gordon. The proofs use full-group, multilevel, and direct common refinements, respectively. For period 9215, we exhibit a compression modulo 485 that satisfies all 484 nonzero contracted correlation equations, multiplier invariance, and the prescribed projections modulo 5 and 97. Its orbit values violate the full-group binary-image condition. In a restricted uniform scan of periods below 10,000, terminal refinement eliminates 300 of the 838 candidates that survive a baseline based on affine multiplier symmetry and the first two contracted moments.

</details>

## High-energy theory and gravity

### [v-branes -- vortex-like pre-geometric string theory](https://arxiv.org/abs/2612.04219)
*G. E. Volovik* · `hep-th` · arXiv:2612.04219v1 · relevance 0.27

- **In one sentence**: The paper proposes a "vortex-like" pre-geometric string theory, formulated with differential forms, motivated by the Akama-Diakonov-Wetterich pregeometry, Rasetti-Regge dynamics of superfluid vortex lines, and the Hawking 4-form field strength.
- **In plain words**: The paper is about a proposed new kind of string theory in which strings behave like vortex lines, the swirling threads that form in superfluids. The text is only a short abstract, so it states the motivation and the proposal but gives no worked-out equations, results, or tests. It is best read as a stated direction rather than a finished theory.
- **Why it matters**: It tries to connect ideas from particle physics, gravity, and fluid physics, which may matter for how space-time itself could be built from more basic structures. Whether it leads anywhere is unclear from this text alone, since no predictions or checks are described.
- **Background needed**: - String theory: a framework in which fundamental particles are modeled as tiny one-dimensional strings rather than points.
- Differential forms: a mathematical language for describing quantities over surfaces and volumes, widely used in geometry and field theory.
- Pregeometry: an approach that tries to derive space-time geometry from more basic, not-yet-geometric structures.
- Vortex lines in superfluids: thread-like whirlpools in frictionless fluids such as superfluid helium; their dynamics are studied by Rasetti and Regge.
- Hawking radiation: the theoretical prediction that black holes emit radiation; the "4-form field strength" refers to a mathematical object in that context. · level: research-level

<details><summary>Original abstract</summary>

The Akama-Diakonov-Wetterich pregeometry, the Rasetti-Regge dynamics of vortex lines in superfluids and the Hawking 4-form field strength suggest the vortex-like pre-geometric string theory in terms of the differential forms.

</details>

### [Black Holes in Thermal Environments: From Primordial to Supermassive](https://arxiv.org/abs/2612.03606)
*Dimitrios Kranas, Emmanouil Bougioukoglou, Vincent Vennin* · `gr-qc` · arXiv:2612.03606v1 · relevance 0.22

- **In one sentence**: A theoretical study of Hawking evaporation for black holes sitting in a thermal radiation bath instead of cold vacuum, finding a critical mass that separates unbounded growth from eventual evaporation, with implications for primordial black hole lifetimes and possible supermassive black hole seeds.
- **In plain words**: Black holes are usually imagined as slowly leaking away their mass through Hawking radiation, but this paper asks what happens when a black hole sits inside a hot bath of radiation rather than empty space. The authors find a threshold mass: heavier black holes keep growing, lighter ones eventually shrink away. Their argument suggests that tiny black holes formed in the early universe could live much longer than previously expected.
- **Why it matters**: If primordial black holes last longer and grow first, they could be a route to explaining the very large black holes seen in the early universe, though the text itself only suggests this as a possibility. It matters for how we understand black hole lifetimes and the early universe's cosmic history.
- **Background needed**: - Hawking radiation: a predicted quantum effect where black holes slowly emit energy and lose mass.
- Thermal bath: a surrounding gas or radiation at a uniform temperature; here, the hot radiation filling the early universe.
- Primordial black holes: black holes thought to form in the first moments after the Big Bang, during the radiation-dominated era.
- Critical mass: a threshold where the balance between absorbing bath energy and emitting Hawking radiation flips direction.
- Supermassive black holes: million-to-billion solar mass black holes found in galaxy centers; their origin is an open question.
- Collapse efficiency: the fraction of material in the early universe that actually collapses into a black hole. · level: research-level

<details><summary>Original abstract</summary>

We study Hawking evaporation of black holes immersed in a thermal bath rather than in the quantum vacuum. We identify a critical mass above which black holes grow without bound, and below which they eventually evaporate. Primordial black holes formed during the radiation era are born much colder than the bath, but strikingly close to this threshold, by an amount set by the collapse efficiency. Thus, they initially grow, reach a maximum mass, and evaporate only much later. This substantially extends their lifetime and may provide seeds for supermassive black holes.

</details>

## Statistical physics

### [Efficient ground-state search of fully connected spin glasses with memcomputing](https://arxiv.org/abs/2612.04236)
*Valerian Demaurex, Chesson Sipling, Massimiliano Di Ventra* · `cond-mat.dis-nn` · arXiv:2612.04236v1 · relevance 0.22

- **In one sentence**: The paper proposes a memcomputing dynamical approach that reportedly finds ground states of fully connected Ising spin glasses with planted solutions, claiming median integration steps grow polynomially with spin count while parallel tempering and dynamical Ising machines grow exponentially, over the sizes tested.
- **In plain words**: The paper looks at a classic puzzle from physics: finding the lowest-energy arrangement of many interacting magnetic spins, where the spins pull against each other and the landscape has a huge number of near-equal dead ends. The authors apply a "memcomputing" method, which uses dynamics with memory, and report that the number of steps needed to reach the lowest state grows polynomially with system size for the instances tested. They compare this with two other methods, parallel tempering and dynamical Ising machines, whose effort grows exponentially on the same instances.
- **Why it matters**: If the scaling holds beyond the sizes tested, it would matter for a hard class of optimization problems that appear across physics and computing. The text does not show how far the results extend to other problem types or to real hardware, so that connection remains uncertain.
- **Background needed**: - Spin glass: a disordered magnetic material whose spins point up or down and interact with random positive and negative couplings, so they cannot all be satisfied at once (frustration).
- Ground state: the lowest-energy configuration of the spins; finding it is computationally hard as the system grows.
- Energy landscape: a way of picturing all configurations as hills and valleys; local minima are shallow valleys that trap simple search methods.
- Planted solution: an instance built so that the answer is known in advance, which lets performance be checked.
- Polynomial vs. exponential scaling: effort growing like a power of size versus doubling-type growth; the latter quickly becomes impractical.
- Parallel tempering and dynamical Ising machines: existing computational methods used here as benchmarks.
- Memcomputing: computing approach that uses dynamics with internal memory variables; the text gives only a brief description. · level: research-level

<details><summary>Original abstract</summary>

Finding the ground state(s) of spin glasses is a notoriously difficult problem due to both spin frustration and disorder, which create a nonconvex energy landscape with a massive number of nearly degenerate local minima. Here, we show that the memcomputing approach circumvents this problem by transforming these local minima into saddle points while preserving the global ones, and by creating memory-induced long-range correlations in the spin variables. We apply this approach to finding the ground state of fully connected Ising spin glasses with planted solutions. We find that the median number of integration steps to reach a ground state scales polynomially with the number of spins, up to the sizes tested. For the same instances, both parallel tempering and the dynamical Ising machines tested scale exponentially. These results then provide a blueprint for using memory-driven collective dynamics to navigate efficiently the nonconvex energy landscapes typically encountered in a wide variety of physical systems.

</details>

### [Non-equilibrium boundary transition from thermal bulk criticality](https://arxiv.org/abs/2612.02585)
*Subhayan Sahu, Yijian Zou, Timothy H. Hsieh* · `cond-mat.stat-mech` · arXiv:2612.02585v1 · relevance 0.11

- **In one sentence**: In the tricritical Ising model, tuning a boundary fugacity produces a non-Markovian boundary transition (a "special" boundary point) between ordinary and extraordinary boundary phases, with scale-invariant conditional mutual information, checked against Ising and compact boson predictions.
- **In plain words**: The paper studies a standard model of magnets at their critical temperature, where the material is at a tipping point. A Gibbs state, the usual equilibrium description, is normally "Markovian", meaning that once you know the local state, the rest adds no extra memory. The authors show that the edge of such a system can still switch between two Markovian-looking phases, with a sharp boundary point between them where the memory-like correlations, measured by conditional mutual information, look the same at every length scale.
- **Why it matters**: It connects equilibrium statistical mechanics with the idea of quantum-style information measures such as conditional mutual information, and suggests that boundaries can host transitions invisible to the bulk. The text does not show what practical or wider implications follow, so these links remain unclear.
- **Background needed**: - Gibbs state: the standard equilibrium probability description of a system at a fixed temperature.
- Markovian: the system's state depends only on its immediate neighbourhood, with no long-range memory.
- Critical point: the temperature where a material changes phase, such as a magnet losing magnetisation, and fluctuations occur at all scales.
- Boundary (surface) phases: the edge of a system can order differently from its interior; "ordinary" means no long-range order at the edge, "extraordinary" means order persists there.
- Special transition: the boundary point separating these two edge phases.
- Conditional mutual information: a measure of how much two regions are correlated beyond what a third region already accounts for.
- Scale invariance: the quantity looks the same at all length scales.
- Tricritical Ising model: a specific critical model of magnetism; the Ising and compact boson models are related benchmark theories.
- Fugacity: a weighting parameter that controls how favourable a boundary state is. · level: research-level

<details><summary>Original abstract</summary>

While a classical Gibbs state is Markovian at every temperature, even at a thermal critical point, we show that its spatial boundary can undergo a non-Markovian transition tuned by a single boundary parameter. Specifically, in the tricritical Ising model, we find that tuning the boundary fugacity drives a transition between two asymptotically Markovian phases, which become local Gibbs states when coarse-grained to a sublinear length. These two phases, one with and one without long-range order (`extraordinary' and `ordinary' boundaries, respectively), are separated by a non-Markovian transition (`special' boundary) in which the conditional mutual information (CMI) is scale invariant. We also find that bulk marginals have scale-invariant CMI, and we verify the scaling and renormalization-group predictions for the CMI in the Ising and compact boson models.

</details>

## Condensed matter

### [Fractionalized Excitations in Gapless Topological Phases](https://arxiv.org/abs/2612.02586)
*Francisco Divi, Dominic V. Else* · `cond-mat.str-el` · arXiv:2612.02586v1 · relevance 0.21

- **In one sentence**: The paper builds a general theory of fractionalized excitations in gapless (critical) phases in two spatial dimensions using premodular tensor categories, identifying three types of such excitations and classifying their symmetry fractionalization.
- **In plain words**: Physicists have a well-developed account of how particles can split into fractions of themselves in materials with an energy gap, but that account does not cover materials that have no gap. This paper extends the framework to these gapless systems, which sit at critical points between phases of matter. The authors report that there are three kinds of fractional excitations, one of which is gapless and two of which are gapped, and they describe how such excitations can carry fractional values of conserved quantities.
- **Why it matters**: The text does not give experimental results, so its importance is mainly conceptual: it extends a classification scheme to a class of systems it previously could not describe. The authors also note parallels with mixed-state topological phases, which may be a useful link between two active research areas, though the text does not elaborate on that connection.
- **Background needed**: - Topological phases of matter: phases whose key properties are robust and set by global structure rather than local details.
- Gapped vs. gapless: a gapped system has an energy cost to its lowest excitations; a gapless one has excitations of arbitrarily low energy, as at a critical point.
- Anyons and fractionalization: excitations in two dimensions can behave as fractions of an electron or other basic unit, and can have exotic "braiding" statistics when swapped around one another.
- Fractional quantum numbers: excitations can carry fractions of a conserved charge or symmetry label.
- Tensor categories: a branch of abstract algebra used to organize the possible anyon types and their fusion rules; "premodular" is a looser version of the more common "modular" structure.
- Mixed states: quantum states of open or noisy systems interacting with an environment. · level: research-level

<details><summary>Original abstract</summary>

Both gapped and gapless phases of matter can host fractionalized excitations which can exhibit exotic braiding statistics and fractional quantum numbers. While a general treatment of fractionalization has been developed for gapped topological phases in two spatial dimensions, it does not apply to gapless systems. In this paper, we develop a general theory of fractionalization in gapless phases of matter (or quantum critical points) in two spatial dimensions, based on the mathematical formalism of premodular tensor categories. We find that there can actually be three different classes of fractionalized excitations, which we call types I, II, and III, with type I being gapless, and types II and III being gapped. Only type II exists in gapped topological phases. We show that all three types can carry fractional quantum numbers under microscopic symmetries, and give the general classification of such symmetry fractionalization. Finally, we discuss close parallels with properties of mixed-state topological phases.

</details>

### [Mixed-State and Gapless Topological Phases: a Unified Framework](https://arxiv.org/abs/2612.02573)
*Rui Wen, Alison Warman, Francisco Divi et al.* · `cond-mat.str-el` · arXiv:2612.02573v1 · relevance 0.20

- **In one sentence**: The paper proposes a SymTFT-based framework that classifies mixed-state topological phases (from decoherence and open-system dynamics) in any dimension, including non-invertible symmetries, and argues for a one-to-one correspondence with gapless topological phases via condensable algebras.
- **In plain words**: Quantum systems that are isolated and cold can be sorted into topological phases, and so can systems that are mixed with their environment through noise or decoherence. This paper proposes a single general method for sorting the mixed-state kind, and it claims that these mixed phases correspond one-to-one with a separate known family of gapless phases, which are critical systems without an energy gap. The authors check the framework against known results in one and two spatial dimensions.
- **Why it matters**: A systematic classification of mixed-state topological phases was described in the text as lacking so far, so a general framework addresses a real gap. The claimed link to gapless phases, if it holds, would let results from one area be carried over to the other; the text itself reports checks only in 1+1d and 2+1d.
- **Background needed**: - Topological phase: a phase of matter whose key properties are robust to local changes and are not described by a local order parameter.
- Mixed state: a noisy or open quantum system, described by a density matrix, that is coupled to an environment rather than isolated.
- Symmetry: a transformation that leaves the system unchanged; "strong" symmetry is preserved by the noise as well, "weak" symmetry only on average.
- Gapless phase: a phase with no energy gap between ground and excited states, typically critical.
- SymTFT (Symmetry Topological Field Theory): an auxiliary higher-dimensional topological theory used to encode a symmetry and classify its phases.
- Condensable algebra: a mathematical object in that auxiliary theory, used here as the shared classifying data.
- Non-invertible symmetry: a generalized symmetry whose operations cannot all be undone, as in category-theory-based symmetries.
- Pre-modular category: an algebraic structure used to classify two-dimensional topological orders. · level: research-level

<details><summary>Original abstract</summary>

Topological phases of gapped and gapless quantum many-body systems at zero temperature have been explored extensively, leading to numerous classification results. For mixed states, such as those produced by decoherence and open-system dynamics, a systematic analysis has so far been lacking. In this paper, we propose a general framework from the Symmetry Topological Field Theory (SymTFT) to classify mixed-state topological phases in any spatial dimension, enriched by general, including non-invertible, microscopic symmetries. The crucial feature is that despite their different physical interpretations, both gapless topological phases and topological mixed-state phases are characterized by the same data, namely a condensable algebra in the SymTFT for the microscopic symmetry $\mathcal{C}$. Consequently, there is a one-to-one correspondence between gapless and mixed-state topological phases. We evidence this proposal concretely in 1+1d, where it agrees with known classifications of mixed topological phases, and 2+1d, where we recover the classification of mixed topological orders in terms of pre-modular categories, and extend it to mixed symmetry-enriched topological orders. Our general results, including the gapless-mixed one-to-one correspondence, are based on enforcing the microscopic symmetry as a strong symmetry of the channels that are used to relate different mixed states. However, in the case of group symmetries, we show that the classification based on weakly symmetric channels can also be derived as a consequence. We furthermore propose that connectivity of mixed phases under strongly symmetric local quantum channels is captured by maps between condensable algebras.

</details>

## Particle physics

### [Sterile neutrino dark matter and gravitational waves in a supercooled Universe](https://arxiv.org/abs/2612.02636)
*Jondalar Ku{\ss}, Laura Sagunski, Daniel Schmitt* · `hep-ph` · arXiv:2612.02636v1 · relevance 0.18

- **In one sentence**: A classically conformal U(1)_{B-L} extension of the Standard Model where the electroweak scale arises radiatively, producing a supercooled first-order phase transition, sterile neutrino dark matter via Z'-mediated freeze-in, and a gravitational wave background.
- **In plain words**: This paper proposes an extension of the known laws of particle physics in which the mass scale of the weak force is created by quantum corrections rather than put in by hand. In this picture the early universe cooled below the point where it should have changed phase and stayed in a "supercooled" state before a sudden transition. The authors study that transition and check whether the same model can produce the dark matter we observe, in the form of sterile neutrinos, and whether it leaves gravitational waves.
- **Why it matters**: It links three open questions in one framework: the origin of the electroweak scale, the nature of dark matter, and a possible gravitational wave signal from the early universe. The abstract says only a small part of the viable parameter space is within reach of future gravitational wave detectors, so the test is limited; whether the model is correct is not something this text can establish.
- **Background needed**: - Standard Model: the current theory of known particles and forces; the electroweak scale sets the masses of the W and Z bosons.
- Classical conformal symmetry: a scale-invariance property of the equations that forbids explicit mass terms at tree level, so masses must arise from quantum effects.
- U(1)_{B-L}: an extra force tied to baryon minus lepton number; its breaking can give masses to new particles.
- Sterile neutrino: a hypothetical neutrino that does not feel the weak force, and a candidate for dark matter.
- Freeze-in: dark matter produced slowly from particle collisions in the hot plasma, rather than being in thermal equilibrium and then freezing out.
- First-order phase transition: a sudden change of state, like water boiling, which can emit gravitational waves through bubble collisions and turbulence.
- Supercooling: a system cooling past its transition temperature before changing phase.
- Dimensional reduction: a technique for simplifying calculations of thermal effects at high temperature. · level: research-level

<details><summary>Original abstract</summary>

We show that the classically conformal $U(1)_\mathrm{B-L}$ extension of the Standard Model yields sterile neutrino dark matter together with a gravitational wave (GW) background. In the absence of tree-level mass terms, the electroweak scale is generated dynamically through radiative $U(1)_\mathrm{B-L}$ symmetry breaking. This leads to a period of supercooling in the early Universe, which ends in a first-order phase transition. We study the phase transition dynamics employing next-to-leading order high-temperature dimensional reduction. For negligible active-sterile neutrino mixing, we compute the post-reheating freeze-in production of sterile neutrinos via $Z'$-mediated interactions with the primordial plasma. We determine the parameter space consistent with the observed dark matter relic abundance for different sterile neutrino masses. Only a small part of this region is within reach of future GW observatories.

</details>

### [Post-inflationary enhancement of vector dark matter production](https://arxiv.org/abs/2612.02502)
*Gustavo Henrique dos Santos, Chee Sheng Fong, Moinul Hossain Rahat* · `hep-ph` · arXiv:2612.02502v1 · relevance 0.17

- **In one sentence**: Revisits a mechanism in which a pseudoscalar inflaton coupled to a vector boson via a Chern-Simons term produces dark matter during inflation, using alpha-attractor potentials and showing that production also continues after inflation ends.
- **In plain words**: This paper looks at a theory of how the invisible "dark matter" in the universe might have been made. The idea is that a field driving the very fast early expansion of the universe, called inflation, could have produced a new kind of particle, a vector boson, that now makes up dark matter. The authors find that this production is also sensitive to how the expansion rate and the field's motion change over time, and that it keeps happening after inflation ends.
- **Why it matters**: The text suggests that a dark matter candidate could be produced directly from the inflationary field, and that the allowed particle masses (from 0.1 eV to 0.1 GeV, for inflation scales of 10^10 to 10^13 GeV) are consistent with the cosmic microwave background measurements. Whether this is a realistic account of dark matter is not established by the text; it is a theoretical model without experimental tests described here.
- **Background needed**: - Inflation: a brief, extremely rapid expansion of the early universe, driven by a field called the inflaton.
- Dark matter: unseen matter that holds galaxies together and is inferred from gravity; its particle identity is unknown.
- Vector boson: a force-carrying particle with a direction (spin-1), like a photon.
- Pseudoscalar field: a spinless field that changes sign under a mirror-like symmetry.
- Chern-Simons coupling: a specific type of interaction linking the inflaton to the vector field.
- Tachyonic production: a instability in which a field's modes grow rapidly rather than oscillating, creating particles.
- Transverse modes: the two perpendicular polarization directions of a vector field.
- Alpha-attractor potentials: a family of inflation models whose predictions are favored by cosmic microwave background data.
- Cosmic Microwave Background (CMB): leftover radiation from the early universe, whose measurements constrain inflation models.
- Backreaction: the feedback of produced particles on the field driving inflation; the authors assume this is negligible. · level: research-level

<details><summary>Original abstract</summary>

In single field inflation, a pseudoscalar inflaton field can couple to a new vector gauge boson through the Chern-Simons coupling. This can lead to tachyonic production of one of the transverse modes of the vector field during inflation, and assuming that it is stable or long-lived enough, can make up the entirety of dark matter. We revisit the previous work by considering $\alpha$-attractor inflationary potentials and show that the production of the vector field is sensitive to the evolution of Hubble scale as well as the evolution of the inflaton field velocity. We further show that the production continues after inflation, in particular, both transverse modes can experience tachyonic production during the oscillatory periods of the inflaton field after inflation. Considering the parameter space which reproduces the Cosmic Microwave Background observables and where backreaction of vector production on inflationary dynamics is negligible, we show that viable dark matter mass can range from 0.1 eV to 0.1 GeV for inflationary Hubble scale of $10^{10}$ GeV to $10^{13}$ GeV.

</details>

## Nuclear physics

### [Quantifying the thermal resonance contribution to the low-pT pion yield in heavy-ion collisions at the LHC](https://arxiv.org/abs/2612.04065)
*Tim Weinreich, Rossana Facen, Federica Capellino et al.* · `hep-ph` · arXiv:2612.04065v1 · relevance 0.17

- **In one sentence**: A sensitivity study of how hadron resonance content and resonance mass and branching-ratio uncertainties affect the low-pT charged pion spectrum in 0-5% central Pb-Pb collisions at 2.76 TeV, using the TRENTo + FluiduM + FastReso framework.
- **In plain words**: Heavy-ion collisions at the Large Hadron Collider smash lead nuclei together and produce a hot, fluid-like state; the particles that fly out are counted by energy. Measurements show slightly more low-energy pions than current computer models predict. This paper checks whether the uncertainties in the known properties of short-lived particles that decay into pions (their masses and decay splits) could explain that extra yield, and finds they explain only part of it.
- **Why it matters**: The pion excess is a long-standing mismatch between data and the standard hydrodynamic picture of these collisions. The result narrows the search: the hadronic decay sector alone is not enough, so other physics may be needed, though the text does not say what that would be.
- **Background needed**: - Heavy-ion collisions: lead nuclei collide at very high energy, creating a short-lived hot, dense fluid (quark-gluon plasma).
- Transverse momentum (pT): the sideways momentum of a particle; "low pT" means particles moving slowly sideways.
- Pions: the lightest particles made of quarks, the most common particles produced.
- Resonances: short-lived heavier particles that decay quickly, often into pions; they contribute a large share of the pion count.
- Branching ratios: the fractions of ways a particle decays.
- Hydrodynamic models: computer simulations that treat the hot fluid as a flowing liquid; TRENTo, FluiduM and FastReso are the specific codes chained together in this work.
- Centrality 0-5%: the most head-on collisions, selected as the top 5% by collision intensity. · level: research-level

<details><summary>Original abstract</summary>

Experimental measurements of the transverse momentum spectra in heavy-ion collisions at the LHC and top RHIC energies show an excess of low-transverse-momentum pions compared to state-of-the-art hybrid hydrodynamic model calculations. Since resonance decays contribute substantially to the pion yield, an incomplete treatment of the experimental uncertainties of the resonance parameters is a possible source of this discrepancy. In this work, we systematically investigate the sensitivity of the charged pion pT spectra in Pb-Pb collisions at 2.76 TeV in the 0-5% centrality class to the considered hadron resonance`s content and to uncertainties in masses and branching ratios within the TRENTo + FluiduM + FastReso framework. Our results show that resonance-parameter uncertainties can account for only part of the observed pion excess, indicating that the discrepancy between experimental data and hybrid hydrodynamic calculations at low pT cannot be explained solely by uncertainties in the hadronic resonance sector and likely requires additional physical mechanisms.

</details>

### [Shell Model Methods, Statistical Nuclear Reactions, and Beta-delayed Neutron Emission](https://arxiv.org/abs/2612.02698)
*Oliver Gorton* · `nucl-th` · arXiv:2612.02698v1 · relevance 0.16

- **In one sentence**: A dissertation that combines shell-model nuclear structure calculations with statistical reaction codes to test three hypotheses behind the mismatch between models and measurements of beta-delayed neutron emission, using 94Rb as a case study.
- **In plain words**: This is a PhD thesis about a radioactive atomic nucleus that, after beta decay, can throw off a neutron. Predicting how often this happens has been hard, because theoretical models disagree with experiments. The author tests three possible explanations and builds new computer tools that join two kinds of nuclear modeling, using rubidium-94 as the main example.
- **Why it matters**: Delayed neutron emission matters for how heavy elements form in stars (the r-process) and for the decay of fission products in reactors, so better predictions could matter there. The text does not give specific results, so its actual impact is unclear from this summary alone.
- **Background needed**: - Beta decay: a nucleus turns one neutron into a proton and emits an electron; sometimes the new nucleus is left with enough energy to emit a neutron right after.
- Shell model: a method that calculates how protons and neutrons are arranged and move inside a nucleus, somewhat like electron shells in atoms.
- Statistical reaction codes: software that estimates how a highly excited nucleus breaks apart, treating its many possible outcomes statistically.
- r-process: rapid neutron capture in stars, which builds many heavy elements.
- Fission fragments: nuclei produced when heavy atoms split, which often decay by beta emission. · level: research-level

<details><summary>Original abstract</summary>

An ongoing problem in nuclear physics is our ability to predict the rate of neutron and gamma emission of short-lived nuclei. This is especially true for beta-delayed neutron emission, an important but understudied reaction relevant to r-process nucleosynthesis and the decay of fission fragments. In this dissertation, I examine three hypotheses to explain this puzzling discrepancy between our models and experimental results. To improve our predictive capabilities, I have developed a suite of new computational tools which combine nuclear structure from the shell model with statistical reaction codes. Finally, I argue in favor of such a unified framework, and I use the beta-delayed neutron emission of 94Rb as a case study.

</details>

## Quantum information and computing

### [Decoherence-resilient distributed quantum sensing beyond the standard quantum limit](https://arxiv.org/abs/2612.02966)
*Dong-Hyun Kim, Ilhwan Kim, Yosep Kim et al.* · `quant-ph` · arXiv:2612.02966v1 · relevance 0.22

- **In one sentence**: The paper proposes and experimentally tests a distributed quantum sensing protocol that uses local Hadamard operations on a four-photon GHZ state to keep a sensing advantage over the standard quantum limit under dephasing, demonstrated over 7 km of optical fiber.
- **In plain words**: Several sensors spread across different locations can work together to measure a shared quantity, such as the average of four phases, more precisely by sharing entangled light. Real environments add noise that erases this advantage and can make the quantum approach worse than ordinary classical measurement. The authors show that a simple local operation at each node keeps a measurable gain: the reported enhancement over the classical limit is about 1.7 to 3.0 dB in their setup.
- **Why it matters**: Noise is the main obstacle to practical quantum sensor networks, so a protocol that keeps an advantage under dephasing is relevant to that goal. The text reports a laboratory demonstration with specific entangled resources; it does not show how well the approach would scale to more nodes or other noise types.
- **Background needed**: - Standard quantum limit (SQL): the best precision achievable with unentangled, classical-style measurements; going beyond it requires entanglement.
- Entanglement: a shared quantum correlation among particles, here photons.
- GHZ state: a specific multi-particle entangled state in which all particles are correlated together.
- Dephasing: noise that scrambles the phase relationship between parts of a quantum state, eroding entanglement's advantage.
- Local Hadamard operation: a single-particle quantum gate applied at each node, without communication of the quantum state between nodes.
- Decibel (dB): a logarithmic ratio; 3 dB is roughly a factor of two in sensitivity-related power ratio, so the gains reported are modest but measurable.
- Photonic experiment: uses single photons travelling through optical fiber as the carriers of the quantum information. · level: research-level

<details><summary>Original abstract</summary>

Distributed quantum sensing exploits entangled states to estimate global functions of physical quantities with enhanced sensitivity beyond the standard quantum limit (SQL). In practice, however, unavoidable decoherence degrades quantum coherence and can lead to sensitivities lower than those of classical strategies. Here, we propose and experimentally demonstrate a noise-robust distributed quantum sensing protocol that employs local unitary operations to maintain enhancement beyond the SQL under dephasing. Using a four-photon Greenberger--Horne--Zeilinger state with the local Hadamard operations, we estimate the average of four phases distributed across four nodes via 7 km of optical fiber in a dephasing environment and observe enhancements from $1.72\pm0.29$ dB to $3.01\pm0.17$ dB over the SQL. Our results establish a practical route to decoherence-resilient quantum sensor networks with currently available entangled resources.

</details>

### [Adaptive Quantum Kernels for Small-Data Classification](https://arxiv.org/abs/2612.02666)
*Dario Melegari, Alessandro Verri, Paolo Solinas* · `quant-ph` · arXiv:2612.02666v1 · relevance 0.13

- **In one sentence**: The paper proposes a quantum kernel classifier with circuit depth and regularization chosen by cross-validation, then optimizes the circuit parameters, and reports test balanced accuracy on five small real-world datasets against classical baselines.
- **In plain words**: Researchers tested a machine learning method that runs part of its calculation on a quantum computer, aimed at cases where only a small amount of labeled data is available. They built a quantum-based classifier that learns how to sort examples into categories, and compared its accuracy with standard non-quantum methods on five small datasets. The authors report that tuning the quantum circuit itself was the step that mattered most for accuracy.
- **Why it matters**: Small-data classification is a common practical problem, so a quantum method that beats classical baselines there would be of interest. The text reports wins in most comparisons, but it covers only five datasets and small test sets, so the result is best read as preliminary evidence rather than a general advantage.
- **Background needed**: - Classifier: a method that assigns inputs to categories after learning from labeled examples.
- Kernel method: a technique that compares pairs of examples through a similarity score, here computed by a quantum circuit.
- Quantum circuit: a sequence of operations on quantum bits; "layers" are repeated blocks of these operations, and more layers means a more complex circuit.
- Cross-validation: splitting training data into parts to pick settings without peeking at the test data.
- Regularization parameter: a setting that controls how much a model is allowed to fit the training data, which helps avoid overfitting.
- Balanced accuracy: an accuracy score that averages performance across categories, so a majority class does not dominate.
- Train-test split: dividing data into a portion used for learning and a held-out portion used for evaluation. · level: research-level

<details><summary>Original abstract</summary>

In this work, we propose a quantum machine learning approach based on adaptive quantum kernels and evaluate its classification performance on five small, real-world datasets. The training procedure consists of two stages. First, cross-validation selects the number of circuit layers and the regularization parameter. Second, kernel classifier optimization determines the circuit parameters and classifier weights. We show that this second stage is crucial for improving the classification performance. After optimization, the quantum model achieves higher mean test balanced accuracy than the selected classical baseline on four datasets and comparable performance on the remaining dataset. When all classical methods considered are included in the comparison, the quantum model achieves higher test balanced accuracy in 20 of the 25 comparisons across datasets and train-test splits (80% of cases).

</details>

## Optics and atomic physics

### [Neuromorphic computing based on photonic multiplexing](https://arxiv.org/abs/2612.03047)
*David J. Moss* · `physics.optics` · arXiv:2612.03047v1 · relevance 0.13

- **In one sentence**: A review of optical neural networks that use multiplexing of time, wavelength and space to run many computations in parallel, with an outlook on the technologies needed to advance hybrid multiplexing schemes.
- **In plain words**: This is a review article about computers that use light instead of electricity to perform the calculations behind neural networks, the pattern-recognition systems used in modern AI. The authors survey several ways of sending many signals through the same hardware at once by sharing it across time, colour (wavelength) and physical location. They then describe which engineering advances they think are still needed to make these methods more capable.
- **Why it matters**: Light can carry many signals at once, so optical hardware could in principle process large amounts of data quickly and with little energy, which matters as AI workloads grow. The text itself is a general overview and does not report new experimental results, so its practical impact will depend on how far the cited technologies mature.
- **Background needed**: - Neural network: a computing model made of layers of weighted connections, which is the core of most modern AI.
- Optical neural network (ONN): a neural network whose multiplications and sums are carried out by light passing through optical components.
- Multiplexing: sending several signals through one channel by separating them in some dimension, such as time slots, colours or spatial paths.
- Wavelength: the colour of light; different wavelengths can carry independent data streams.
- Photonic integration: fitting optical components onto small chips, as electronics are fitted onto silicon chips.
- Parallelism and throughput: how many operations run at the same time and how much data is processed per second. · level: intermediate

<details><summary>Original abstract</summary>

The simultaneous advances in artificial neural networks and photonic integration technologies have spurred extensive research in optical computing and optical neural networks (ONNs). The potential to simultaneously exploit multiple physical dimensions of time, wavelength and space give ONNs the ability to achieve computing operations with high parallel-ism and large data throughput. Different photonic multiplexing techniques based on these multiple degrees of freedom have enabled ONNs with large scale interconnectivity and linear computing functions. Here, we review the recent advances of ONNs based on different approaches to photonic multiplexing, and present our outlook on key technologies needed to further advance these photonic multiplexing/hybrid-multiplexing techniques of ONNs.

</details>

### [On-chip frequency-modulated laser with suppressed residual amplitude modulation](https://arxiv.org/abs/2612.03190)
*Scott Bailey, Lothar Ratschbacher, Hannes Griesser et al.* · `physics.optics` · arXiv:2612.03190v1 · relevance 0.12

- **In one sentence**: A chip-scale method that creates stable laser sidebands by modulating the injection current of a GaAs-on-SiN master-oscillator power-amplifier laser, while cancelling residual amplitude modulation (RAM) by exploiting asymmetric amplitude and frequency responses, reporting 39 dB RAM suppression at 10 MHz, a RAM index of 10 ppm, and fractional RAM instability of 2.4 × 10⁻⁷.
- **In plain words**: Many precision measurements work by locking a laser's frequency to a reference, which requires adding small side-frequencies to the light. Usually this is done with bulky external modulators, and the process leaves an unwanted leftover wobble in the light's brightness. This paper shows that the side-frequencies can be produced directly on a small chip by varying the electric current driving the laser, and that the unwanted brightness wobble can be actively cancelled this way. The authors report that they reduced it by 39 dB at 10 MHz.
- **Why it matters**: Making frequency-locking work on a photonic chip could shrink laser systems used in metrology and quantum sensing. The text says the residual wobble meets the stability requirements for high-precision sideband locking, but it does not show a full end-to-end sensing or clock demonstration, so the practical impact is still to be tested.
- **Background needed**: - Laser sideband: a small copy of the laser frequency shifted up or down by a set amount, used as a reference for locking.
- Pound-Drever-Hall and frequency modulation spectroscopy: standard techniques that lock a laser to a reference cavity or atomic transition using sidebands.
- Residual amplitude modulation (RAM): unwanted changes in light brightness that accompany intended frequency modulation and can bias locking.
- Injection current modulation: changing the electric current into a semiconductor laser to change its output light.
- Master-oscillator power-amplifier (MOPA): a seed laser followed by an amplifier stage that boosts power.
- ppm, dB, and fractional instability: parts per million, decibels of suppression (10 dB is a factor of 10), and the relative stability of a quantity over time. · level: research-level

<details><summary>Original abstract</summary>

Photonic integrated laser sources offer a compact, scalable platform for precision metrology and quantum sensing. In many cases this requires stabilising their emission to frequency references via sideband modulation techniques such as Pound-Drever-Hall and frequency modulation spectroscopy. Here, we present a fully integrated modulation scheme that synthesises stable sidebands via injection current modulation of semiconductor gain material whilst suppressing residual amplitude modulation (RAM). Utilising an integrated master-oscillator power-amplifier laser, this approach exploits amplitude and frequency modulation responses of the laser and amplifier that are asymmetric in phase and/or magnitude to dynamically cancel RAM. Applying this technique to a GaAs-on-SiN platform, we actively suppress intrinsic RAM by 39 dB at 10 MHz, achieving a RAM index of 10 ppm and a fractional RAM instability of $2.4 \times 10^{-7}$. This active, chip-scale RAM reduction scheme meets the stringent RAM instability requirements for high-precision sideband locking.

</details>

## Fluids and plasma

### [Magnetohydrodynamic Investigations of the Magnetic Mirror Dipole](https://arxiv.org/abs/2612.03225)
*Li Jinhai, Wang Jiejun, Liu Teng et al.* · `physics.plasm-ph` · arXiv:2612.03225v1 · relevance 0.12

- **In one sentence**: A simulation study (using the DEGS magnetohydrodynamic code) of a proposed magnetic mirror dipole fusion concept, reporting plasma pressure, temperature, confinement time, and D-D fusion power and gain estimates, with comparison to Kesner's baseline dipole design.
- **In plain words**: This paper proposes a new way to confine very hot fuel for fusion, using a magnetic setup that combines a dipole magnet with mirror-like ends. The authors ran computer simulations rather than experiments, and they report that the design could reach high temperatures and pressures and produce a modest amount of fusion power from deuterium-deuterium reactions. The simulated fusion gain is below 1, so the device would not yet release more energy than it consumes.
- **Why it matters**: Fusion researchers are looking for confinement designs that avoid some engineering problems of current dipole and tokamak-style machines, and this paper is one proposed option. The results rest only on simulation, and the text gives no experimental check, so the claims about commercial promise should be treated as the authors' own view rather than established.
- **Background needed**: - Fusion: joining light atomic nuclei (here deuterium with deuterium) releases energy; the gain factor Q is fusion power out divided by heating power in, and Q above 1 is needed to break even.
- Magnetic confinement: strong magnetic fields hold hot plasma (ionized gas) away from walls.
- Magnetic dipole: a configuration resembling a planetary magnetic field, created by a levitated superconducting ring coil.
- Magnetic mirror: field lines that compress at the ends and reflect particles back toward the middle.
- Magnetohydrodynamics (MHD): a fluid-style model treating the plasma as an electrically conducting fluid interacting with magnetic fields.
- D-D versus D-T fusion: D-D uses only deuterium (easier fuel), while D-T needs tritium, which is scarce and must be bred.
- Tritium fraction: the share of tritium-produced fuel that builds up inside the plasma during operation. · level: research-level

<details><summary>Original abstract</summary>

Magnetic dipole has long been widely recognized as highly promising confinement platforms for fusion research. Nevertheless, this configuration still encounters a set of persistent, unresolved engineering bottlenecks, including robust superconducting coil levitation, reliable cryogenic cooling, loss of closed flux surfaces, and the requirement for excessively large vacuum vessel volumes. To address these fundamental limitations, we propose an innovative magnetic mirror dipole concept and perform a series of dedicated numerical simulation studies. Here we show, magnetohydrodynamic simulations carried out using the DEGS code yield a peak plasma pressure of 5 MPa, a peak ion temperature of 52.6 keV, an energy confinement time of 56.4 s, and a peak plasma density of 2.97e20/m3. The derived net D-D fusion power reaches 9.4 MW with a fusion gain factor Q of 0.66. With in-plasma accumulation of D-D-produced tritium accounted for, fusion ignition becomes achievable at a tritium fraction above 1.5%. Compared with Kesner's baseline design, the present magnetic mirror dipole scheme exhibits a significant quantitative improvement in fusion performance. This configuration is therefore promising for D-D fusion applications, offering a pathway to bypass the tritium self-sufficiency challenge inherent to D-T systems. The magnetic mirror dipole thus serves as a highly competitive and technically viable candidate for future commercial fusion development.

</details>

### [Frequency-selective initial-value calculation of Alfv\'en eigenmodes and quasimodes with arbitrary fast-ion distributions](https://arxiv.org/abs/2612.04075)
*Zeyu Cai, Yutian Ren, Huasheng Xie et al.* · `physics.plasm-ph` · arXiv:2612.04075v1 · relevance 0.09

- **In one sentence**: The paper introduces a frequency-selective initial-value method (implemented in the KIMEX code) that extracts subdominant discrete Alfvén eigenmodes and continuum-associated quasimodes, including with arbitrary tabulated fast-ion distributions and damping, and demonstrates it on benchmark cases and a tokamak equilibrium with neutral beam injection.
- **In plain words**: In fusion plasmas, fast-moving ions can interact with coherent wave-like ripples in the plasma and move energy and particles around, which can degrade confinement. Standard time-stepping simulations tend to show only the wave pattern that grows fastest, which hides weaker waves that have similar characteristics. The authors built a new time-stepping scheme that lets a chosen weaker wave dominate within a few steps, and they tested it on a benchmark, a strongly damped wave, and a realistic tokamak setup.
- **Why it matters**: Being able to isolate weaker, closely spaced wave modes matters for predicting how fast ions are lost or redistributed in future fusion devices. The text claims the approach captures both discrete modes and continuum-linked quasimodes in one framework that handles damping consistently, but its broader impact beyond the presented cases is not established in the text.
- **Background needed**: - Alfvén waves: magnetic-field-guided waves in a plasma, analogous to ripples on a stretched string.
- Fast ions: high-energy ions, e.g. from neutral beam heating, that can resonate with these waves.
- Eigenmode vs. quasimode: a discrete, well-defined wave pattern versus a more smeared-out, damped resonance tied to a continuum of frequencies.
- Initial-value simulation: starting the plasma in a perturbed state and tracking its evolution in time; the fastest-growing mode eventually dominates.
- Growth rate and damping: how quickly a wave amplitude increases or decreases over time.
- Toroidicity-induced and beta-induced Alfvén eigenmodes: specific named Alfvén-wave types in tokamaks, with the latter tied to plasma pressure (beta).
- Tokamak: a doughnut-shaped magnetic confinement device for fusion. · level: research-level

<details><summary>Original abstract</summary>

Coherent Alfv\'en modes can resonate with fast ions in fusion plasmas and affect their transport. Physical-time initial-value simulations favour the branch with the largest net growth rate, making it difficult to separate subdominant modes with similar mode numbers. Here we construct an alternative discrete evolution in which a selected weaker mode can dominate within a few steps while retaining the complex spatial amplitude excited by the original perturbation. Compared with classical frequency-domain eigenvalue calculations, this alternative initial-value method recovers both discrete eigenmodes and quasimodes associated with the continuum within a single formulation that accounts for damping consistently. Our code KIMEX (Kinetic Initial-value Mode EXtraction) accepts arbitrary tabulated fast-ion distributions and is robust to the levels of numerical noise. We demonstrate the method on a toroidicity-induced Alfv\'en eigenmode benchmark, a strongly Landau-damped ion-acoustic wave, and a realistic tokamak equilibrium with strong neutral beam injection. In the tokamak case, the method resolves both the dominant beta-induced Alfv\'en eigenmodes and a candidate subdominant low-frequency mode.

</details>

## Biological physics

### [Heterogeneities in Cell Size Enhance the Reach of Mechanochemical Signals in Epithelial Tissues](https://arxiv.org/abs/2612.04339)
*Rafael Almada, Nuno Ara\'ujo, Pedro Patr\'icio* · `cond-mat.soft` · arXiv:2612.04339v1 · relevance 0.09

- **In one sentence**: A vertex-model simulation study showing that cell-size disorder alone, with fixed cell connectivity, can extend strain-triggered actomyosin recruitment across epithelial tissue in two dimensions, interpreted with a continuum depinning model.
- **In plain words**: Cells in a sheet of tissue pass mechanical signals to their neighbors, for example during wound healing or when tissue reshapes itself. This paper asks whether the natural unevenness in cell sizes changes how far such signals can travel. Using computer simulations of cell sheets with irregular cell sizes, the authors report that size variation spreads out the signal thresholds of neighboring cells and, when the variation is strong enough, helps the signal reach across the whole two-dimensional tissue.
- **Why it matters**: It suggests that ordinary geometric messiness in tissues, not only chemistry or genetics, may regulate how mechanical signals spread, which could matter for wound healing, shape formation, and tumors. The text is a simulation study and proposes experiments in synthetic reactive gels; it does not show these effects in living tissue.
- **Background needed**: - Epithelial tissue: a sheet of tightly joined cells that lines surfaces and organs.
- Actomyosin: a network of protein fibers inside cells that contracts and generates force; it can build up in response to stretching.
- Vertex model: a computer model that represents each cell as a polygon whose corners (vertices) move under forces.
- Mechanochemical signal: a chemical response triggered by mechanical force, here stretching that recruits more actomyosin.
- Disorder / heterogeneity: variation in cell sizes across the tissue.
- Depinning transition: a threshold where a pattern stuck in place suddenly starts to spread, similar to a fault line giving way.
- Griffiths-type behavior: a physics term for rare, unusually responsive regions that can make dynamics slow or long-lived near a transition. · level: research-level

<details><summary>Original abstract</summary>

Epithelial tissues coordinate processes such as morphogenesis, wound healing, and cell migration through mechanochemical signals that propagate faster than diffusion alone would allow. However, the propagation of these signals takes place in tissues that are inherently heterogeneous, and the role of this heterogeneity remains poorly understood. Here, we show that cell-size variability alone, without changes in cellular connectivity, can enhance mechanochemical communication. Using a vertex model with strain-activated actomyosin assembly on irregular hexagonal networks, we find that size disorder affects recruitment differently at local and tissue scales. At the local scale, disorder broadens the distribution of activation thresholds for neighboring cells, consistently observed in one and two dimensions. At the tissue scale, however, strong disorder enhances recruitment in two dimensions by creating propagation pathways through mechanically susceptible cells. A continuum model captures this enhancement and reveals its relation to a depinning transition separating localized recruitment from sustained propagation across the tissue. Below this transition, disorder increases cluster lifetimes, hinting at the contribution of rare, highly susceptible regions, suggestive of a Griffiths-type behavior. Interestingly, disorder also slightly increases the threshold for sustained propagation. Our results identify geometric heterogeneity as a potential regulator of mechanochemical signaling, with implications for wound healing, morphogenesis, and tumors. We discuss possible experimental tests in synthetic materials, such as reactive gels.

</details>

### [Intermittent Target Search on DNA with Broad Sliding-Time Distributions](https://arxiv.org/abs/2612.03103)
*Jitin Rajoria, Arnab Pal* · `cond-mat.stat-mech` · arXiv:2612.03103v1 · relevance 0.05

- **In one sentence**: A first-passage-renewal analysis of intermittent protein search on DNA, where proteins alternate between sliding along the strand (possibly sub-diffusively and non-Markovian) and detaching into the bulk, derives general mean and fluctuation expressions for total search time and a fluctuation inequality linking sliding-time variability to excursion time.
- **In plain words**: This paper studies how a protein finds one specific spot on a long DNA strand. The protein slides along the DNA, sometimes lets go and wanders off in the surrounding liquid, then lands at a random point on the DNA and tries again. The authors treat this back-and-forth as a case of "resetting," a well-studied pattern in statistical physics, and derive general formulas for the average search time and its variability.
- **Why it matters**: Finding targets on DNA quickly underlies gene regulation and gene-editing tools, so the question of when letting go helps the search is practically relevant. The text reports that broad distributions of sliding times appear to be a common feature of efficient search, but the work is theoretical and the text does not show direct experimental tests.
- **Background needed**: - DNA is a long double-stranded molecule; proteins that regulate genes must find specific short sequences on it.
- "Sliding" means a protein moves along the DNA while staying attached; "3D excursion" means it detaches and diffuses through the surrounding solution.
- "Diffusive" motion is random spreading; "sub-diffusive" is slower-than-usual spreading, and "non-Markovian" means the motion depends on its history.
- "Stochastic resetting" is a model where a random process is periodically or randomly restarted, which can reduce average time to an event.
- A "first-passage time" is the time until a process first reaches a target.
- A "renewal" framework treats repeated cycles of the same random process as independent steps.
- A "broad distribution" has a long tail, so rare long durations matter a lot. · level: research-level

<details><summary>Original abstract</summary>

We investigate the target search process by proteins locating specific target sites along DNA -- a phenomenon fundamental to biological functions such as gene regulation, transcription, replication, recombination, and gene-editing technologies. This process proceeds through a repetitive sequence of stochastic motions: consisting of one-dimensional (1D) sliding along the DNA contour, interspersed with detachment and three-dimensional (3D) excursions in the bulk, and then reattachment to a random location on DNA. Recognizing this sequence of random events as analogous to the resetting processes widely studied in statistical physics, we employ a first-passage-renewal framework and derive general expressions for the mean, and fluctuations of the total search time, which do not depend on the detailed microscopic dynamics of either the 1D or 3D phases. Applying this framework to a generic anomalous and non-Markovian sliding process, we show that intermittent unbinding can always facilitate a search driven by sub-diffusion yielding a finite optimal detachment rate. In contrast, ordinary diffusive sliding does not always exhibit such optimality; its advantage depends sensitively on the reattachment rate and the DNA contour length. Our analysis reveals a fluctuation inequality that links the variability and mean of the sliding time to the mean excursion time, thereby identifying the fundamental conditions under which the target search process becomes efficient. Notably, we find that broad distributions of sliding times emerge as a universal characteristic for optimal search efficiency - a feature emanating from the slow dynamics along the DNA. These results provide a unified theoretical framework connecting intermittent protein-DNA search for both Markovian and non-Markovian sliding mechanism, stochastic resetting, and fluctuation-controlled biological efficiency.

</details>

## Climate, atmosphere and Earth

### [Integrating Surface Observations and Numerical Weather Prediction Guidance for Wind Gust Nowcasting Using a Tabular Foundation Model](https://arxiv.org/abs/2612.02711)
*Chau-Lam Yu, Harish Baki, Sukanta Basu* · `physics.ao-ph` · arXiv:2612.02711v1 · relevance 0.13

- **In one sentence**: A hybrid nowcasting framework uses a pretrained tabular foundation model (TabPFN) to combine New York State Mesonet surface observations, archived HRRR model forecasts, and neighborhood lagged cross-correlations to predict convective wind gusts out to six hours.
- **In plain words**: This paper looks at predicting sudden, very strong gusts of wind from thunderstorms, which are hard to forecast because they appear quickly and affect only small areas. The authors combined recent readings from ground weather stations in New York State with archived forecasts from a fast weather model, using a pretrained machine-learning model. In backtests, the combined approach beat four simpler comparison methods across the full six-hour window.
- **Why it matters**: Short-range warnings of damaging gusts matter for public safety and power outages, and the paper suggests a computationally cheap way to merge observations with model guidance. The text reports only backtest results for one network and one model, so how well it generalizes to other regions or events is not shown here.
- **Background needed**: - Nowcasting: short-range forecasting, typically up to a few hours ahead.
- Convective wind gusts: brief, intense wind bursts, often from thunderstorms.
- NYSM: the New York State Mesonet, a network of automated surface weather stations.
- HRRR: the High-Resolution Rapid Refresh, a numerical weather prediction model run by NOAA that updates frequently over the US.
- NWP guidance: forecasts produced by solving physics equations on a computer.
- Persistence baseline: simply assuming the current conditions will continue unchanged.
- Tabular foundation model (TabPFN): a machine-learning model pretrained on many synthetic spreadsheet-style datasets, then applied to new tables of data without extensive task-specific training.
- Lagged cross-correlation: how strongly one station's past readings track another's readings at a later time, used here to capture spatial patterns.
- Feature importance: a measure of how much each input variable contributes to predictions. · level: intermediate

<details><summary>Original abstract</summary>

Nowcasting of extreme convective wind gusts remains challenging because of their rapid evolution and highly localized occurrence. Existing approaches generally rely on two complementary sources of predictability: recent surface observations, which capture local atmospheric boundary layer conditions, and numerical weather prediction (NWP) forecasts, which provide forward-looking guidance on the mesoscale and synoptic-scale evolution of the atmosphere. In this study, we develop a hybrid wind gust nowcasting framework based on the Tabular Prior-data Fitted Network (TabPFN), a pretrained foundation model for tabular prediction. The framework uses near-surface observations from the New York State Mesonet (NYSM) in conjunction with archived forecasts from the High-Resolution Rapid Refresh (HRRR) model. To account for spatial variability, we further augment the predictors with neighborhood-based lagged cross-correlations derived from historical NYSM observations. We evaluate the framework against four baselines: (i) persistence, (ii) raw HRRR gust potential, (iii) TabPFN-based statistical postprocessing of HRRR guidance, and (iv) TabPFN-based prediction using NYSM observations alone. Backtesting results show that the hybrid framework outperforms all four baselines over the entire six-hour forecast horizon and better captures the spatiotemporal evolution of extreme wind gust events. Feature importance analysis reveals a gradual shift in predictor importance with forecast lead time. Recent surface observations dominate the short-lead predictions, whereas HRRR-derived predictors become increasingly important beyond 2-3 hours and eventually dominate. These findings demonstrate the promise of pretrained tabular foundation models as computationally efficient tools for wind gust nowcasting, because they integrate the complementary sources of predictability from recent observations and NWP guidance.

</details>

### [Observation-space verification of AI weather models in JEDI](https://arxiv.org/abs/2612.02723)
*Cl\'ementine Hardy Gas, Yannick Tr\'emolet, Fran\c{c}ois H\'ebert et al.* · `physics.ao-ph` · arXiv:2612.02723v1 · relevance 0.08

- **In one sentence**: The paper adds a generic forecast-to-observation interface to JEDI and uses it to check two AIFS versions and NeuralGCM against MPAS by computing observation-minus-forecast departures for several observation types over 30-hour forecasts in July 2026, without assimilating data.
- **In plain words**: Weather forecasting increasingly uses machine-learning models, and before such a model can help correct a forecast with real measurements, its predictions must match what instruments actually record. This paper builds a tool that lets a forecast run while the same software used in the assimilation system converts its output into simulated instrument readings, and uses it to compare several models with real weather balloon, aircraft, satellite wind and satellite radiance data. In clear ocean scenes below the stratosphere, the machine-learning forecasts were about as close to or closer to observations than the physics-based reference for most observation types. Other differences were traced mainly to how the model state is handed to the calculation, such as vertical levels, model top height, output frequency, and cloud, which the models do not predict.
- **Why it matters**: It shows where AI weather models are already usable for data assimilation and where they need more work, a step beyond the usual check against gridded reanalyses. The text does not say how these findings will affect operational forecasting, so the practical impact is unclear.
- **Background needed**: - Data assimilation: combining a forecast with new measurements to estimate the current state of the atmosphere.
- Observation-minus-forecast (O-F) departure: the gap between what an instrument measures and what the model predicts it should measure.
- Reanalysis: a gridded historical dataset that blends past observations with a model.
- Radiosondes: weather balloons carrying instruments; satellite radiances: raw brightness readings from satellite sensors.
- Model levels vs. pressure levels: the vertical layers a model uses, either evenly spaced in pressure or following its own grid.
- JEDI: a shared software framework for data assimilation; AIFS is ECMWF's machine-learning forecast system; NeuralGCM is a hybrid model mixing physics with machine learning; MPAS is a physics-based model.
- Screening criteria: rules deciding whether an observation type is good enough to use. · level: research-level

<details><summary>Original abstract</summary>

Machine-learning weather models now forecast the atmosphere about as well as conventional physics-based models when both are compared with gridded reanalyses. Using them in data assimilation, where forecasts are combined with observations to estimate the state of the atmosphere, requires a stricter test: their forecasts must reproduce what real instruments measure when converted into the observed quantities by the same software that the assimilation system uses. We add to the Joint Effort for Data assimilation Integration (JEDI) a generic interface through which a forecast model is run while JEDI computes the simulated observations along the forecast. We use it to compare two versions of the European Centre for Medium-Range Weather Forecasts Artificial Intelligence Forecasting System (AIFS), with 13 pressure levels and 137 model levels, and the hybrid NeuralGCM model with a physics-based model, the Model for Prediction Across Scales (MPAS). Observation-minus-forecast (O-F) departures for radiosondes, aircraft, satellite winds and satellite radiances are computed over daily 30-hour forecasts in July 2026, without assimilating any observations. For cloud-free scenes over the ocean and below the stratosphere, the machine-learning forecasts are as close to or closer to the observations than the physics-based reference for most observation types, and this is not explained by a loss of forecast variability. Elsewhere, the differences come mainly from how the model state is presented to the observation calculations: the number of vertical levels, the height of the model top, how often forecast states are provided, and quantities the models do not predict, cloud in particular. The 137-level AIFS meets our screening criteria for most observation types. The results show which observations each model can already support in data assimilation and which require further development.

</details>

## Cosmology

### [Phantom dark energy does not necessarily imply a Big Rip](https://arxiv.org/abs/2612.03097)
*Gawain Simpson, Krzysztof Bolejko, Stephen Walters* · `astro-ph.CO` · arXiv:2612.03097v1 · relevance 0.14

- **In one sentence**: Using a silent-universe framework, the paper argues that shear and Weyl curvature (inhomogeneous degrees of freedom) can prevent the Big Rip singularity that a phantom dark energy equation of state (w < -1) would otherwise produce in homogeneous FLRW models.
- **In plain words**: Some dark energy models predict that, if dark energy keeps getting stronger, the universe could tear itself apart in a "Big Rip" in the far future. This paper asks whether that outcome is unavoidable if the universe is not perfectly smooth and uniform. The authors report that sufficiently large lumpiness, stretching and distortion of space can change the late-time behaviour and stop the runaway growth, even when dark energy is still in the "phantom" regime.
- **Why it matters**: The Big Rip is a dramatic claimed consequence of phantom dark energy, so whether it is really forced by the measured equation of state matters for how we read cosmological data. The text does not show how large the inhomogeneities must be or how likely they are in our universe, so the practical significance is uncertain.
- **Background needed**: - Dark energy: the unknown component thought to drive the accelerating expansion of the universe.
- Equation of state parameter w: the ratio of a dark energy's pressure to its energy density; w = -1 corresponds to a cosmological constant, and w < -1 is called "phantom".
- FLRW model: the standard idealised model that assumes the universe is uniform and isotropic (same in every place and direction) on large scales.
- Big Rip: a hypothetical future singularity where expansion becomes infinite in finite time, tearing apart galaxies, stars and eventually atoms.
- Shear and Weyl curvature: measures of how space is distorted or stretched non-uniformly, which go beyond the smooth FLRW picture.
- Silent universe: a simplified class of inhomogeneous cosmological models in which certain gravitational effects are set aside to make the equations tractable. · level: research-level

<details><summary>Original abstract</summary>

The possibility of a future Big Rip singularity is one of the most dramatic consequences proposed for phantom dark energy models with an equation of state parameter $w<-1$. In the standard homogeneous and isotropic Friedmann--Lema\^{i}tre--Robertson--Walker (FLRW) framework, phantom equation of state leads to divergence of the expansion rate and the energy density of dark energy, resulting in the Big Rip. However, this conclusion relies on the assumption that the Universe remains perfectly homogeneous and isotropic at late times. In this work, we investigate whether $w<-1$ necessarily implies a Big Rip when inhomogeneous cosmic degrees of freedom are included. Using a silent-universe framework, we examine the influence of shear and Weyl curvature on the future evolution of phantom cosmologies. We find that sufficiently large inhomogeneities can alter the late-time dynamics and prevent the divergence associated with a Big Rip, even when the effective equation of state remains in the phantom regime. Our results demonstrate that measurements of $w<-1$ alone is not sufficient to determine the ultimate fate of the Universe. Instead, the occurrence of a Big Rip depends on the interplay between dark-energy dynamics and the evolution of cosmic inhomogeneities. These findings highlight the importance of going beyond homogeneous FLRW models when considering the long-term fate of phantom cosmologies.

</details>

### [fiberassign: Assigning Fibers to Targets for the Dark Energy Spectroscopic Instrument](https://arxiv.org/abs/2612.02826)
*D. Green, T. Kisner, D. Lang et al.* · `astro-ph.IM` · arXiv:2612.02826v1 · relevance 0.14

- **In one sentence**: This paper describes fiberassign, the software algorithm that assigns the robotic fibers on DESI's focal plane to observable targets, and reports how it performed during the survey's Run 1a.
- **In plain words**: The paper is about the software that decides which target object each optical fiber should point at during a telescope observation. Think of it as a scheduling problem: thousands of fibers must be matched to a much larger pool of possible targets, quickly and in a repeatable way. The authors describe the algorithm and report how well it worked during the first observing run of the Dark Energy Spectroscopic Instrument.
- **Why it matters**: Getting the right fibers onto the right targets directly limits how much galaxy and quasar data the survey collects, which in turn affects its measurements of dark energy. The text states the algorithm is meant to be survey-independent, but it does not say how it compares with other tools or what it might be used for beyond DESI.
- **Background needed**: - DESI is a spectroscopic survey: it measures the light from many galaxies and quasars to get their distances and map the large-scale structure of the universe.
- Optical fibers are thin light guides placed on a focal plane at the telescope; each one collects light from a single target.
- A focal plane is the surface where the light from the sky is brought into focus and where the fibers sit.
- Fiber assignment is the matching of fibers to targets, subject to physical constraints such as fibers colliding with each other.
- "Deterministic" means that the same inputs always give the same output, which makes results reproducible.
- "Run 1a" refers to an early phase of the survey's observations. · level: intermediate

<details><summary>Original abstract</summary>

We present fiberassign, the fiber-to-target assignment algorithm developed for the Dark Energy Spectroscopic Instrument (DESI). fiberassign is designed to quickly, efficiently and deterministically assign a focal plane of fibers to a subset of all potentially observable targets. fiberassign reliably handles an evolving focal plane model to generate reproducible fiber assignments for given survey and observation parameters. In this work we detail the fiberassign algorithm, which is designed to be survey-independent, and outline its use by the DESI collaboration during Run 1a. We analyze the results of this survey's fiber assignment over the course of this survey to demonstrate the effectiveness and completeness of the fiberassign algorithm, specifically in regards to the DESI science case.

</details>

## Galaxies

### [Supermassive Black Hole Accretion Rates and Mass Growth During Galaxy Mergers](https://arxiv.org/abs/2612.02588)
*Julia M. Comerford, Maggie C. Huber* · `astro-ph.GA` · arXiv:2612.02588v1 · relevance 0.16

- **In one sentence**: Using close galaxy pairs in SDSS at z < 0.2 where one member hosts a broad-line AGN with a single-epoch virial black hole mass, the paper measures Eddington ratios and mass growth of SMBHs during mergers versus nonmergers.
- **In plain words**: When two galaxies collide and merge, their gravity can funnel gas toward the centers, where it can feed the giant black holes there. This study looks at pairs of nearby galaxies in a large sky survey, where one galaxy has an actively feeding black hole, and estimates how fast those black holes are eating and how much they grow. The authors report that feeding is somewhat faster in merging galaxies than in non-merging ones, and that the growth per feeding episode is modest.
- **Why it matters**: Direct measurements of how fast black holes grow during mergers have been scarce, so this observational test matters for models of black hole growth. The authors link their results to black hole spins, gravitational waves from black hole pairs (pulsar timing arrays and LISA), recoil kicks, and early massive black holes seen by JWST, but these links are the authors' own implications and are not tested in this text.</precision>
<parameter name="background">- Supermassive black hole (SMBH): a black hole millions to billions of times the Sun's mass, found at galaxy centers.
- Accretion: gas falling onto a black hole, which heats up and shines as an active galactic nucleus (AGN).
- Broad-line AGN: an AGN whose gas clouds moving fast show wide spectral lines, allowing a mass estimate.
- Single-epoch virial method: estimating black hole mass from one spectrum using line width and brightness.
- Eddington ratio: how fast a black hole is feeding compared with the maximum rate at which its radiation can balance its gravity.
- Major/minor merger: a merger of similar-sized versus very unequal galaxies; "secondary" is the less massive partner.
- Undermassive SMBH: a black hole that is small relative to its galaxy's bulge of stars.
- Gravitational waves and pulsar timing arrays: ways of detecting ripples in spacetime from orbiting black holes.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Galaxy mergers induce tidal torques that concentrate gas in the centers of merging galaxies, triggering accretion onto their supermassive black holes (SMBHs). However, the accretion rates and subsequent SMBH mass growth during galaxy mergers have not been well measured observationally. We address this gap using a sample of close galaxy pairs at z < 0.2 in the Sloan Digital Sky Survey, where one galaxy in each pair hosts a broad-line active galactic nucleus (AGN) for which we can measure a robust SMBH mass using the single-epoch virial method. These SMBH mass estimates enable a direct measurement of the Eddington ratio, and we find that the median Eddington ratio of AGNs in galaxy mergers is 1.2 times higher than that of AGNs in nonmergers. Eddington ratios are also systematically higher in major mergers, secondary galaxies, and SMBHs that are undermassive relative to the stellar bulge mass. In fact, we find that the most undermassive SMBHs have the highest Eddington ratios. We also find that a SMBH in a galaxy merger grows in mass by a median of 22% during an accretion episode. Such an accretion event during a galaxy merger drives the typical SMBH mass ratio up by 4%. Our results are significant because they imply higher SMBH spins, stronger gravitational waves from SMBH binaries detected by pulsar timing arrays and LISA, higher velocity gravitational-wave recoil kicks from merged SMBHs, and aid in the buildup of surprisingly massive, high redshift SMBHs detected by the James Webb Space Telescope.

</details>

### [Revisiting broad line region size and black hole mass measurements in AGN samples](https://arxiv.org/abs/2612.02603)
*Hagai Netzer* · `astro-ph.GA` · arXiv:2612.02603v1 · relevance 0.15

- **In one sentence**: A reanalysis of the standard scaling relations used to estimate broad line region size and black hole mass in AGN, proposing a two-term BLR size formula that also depends on black hole mass and applying it to several large samples under thin-disk models with spin up to 0.7.
- **In plain words**: Galaxies with very bright cores, called active galactic nuclei, are powered by gas falling onto a supermassive black hole. Astronomers estimate the black hole's mass indirectly, using how bright the core looks at one wavelength and how wide the gas emission lines are. This paper argues that the usual shortcut ignores part of the physics, because the number of ionizing photons from the hot disk depends on both the black hole mass and how fast gas falls in.
- **Why it matters**: Black hole mass estimates from this method are widely used across studies of galaxy growth, so a systematic shift of up to about 0.6 dex (a factor of roughly 4) for the most massive objects would matter if it holds. The text is a single-author reanalysis that depends on adopted thin-disk models and spin assumptions, so its size and robustness are not yet settled by independent checks.
- **Background needed**: - Active galactic nuclei (AGN): bright cores of galaxies fueled by a supermassive black hole.
- Accretion disk: a flat, spinning disk of gas that spirals into the black hole and glows brightly.
- Broad line region (BLR): a cloud of fast-moving gas near the black hole that produces broadened emission lines in the spectrum.
- Reverberation mapping: timing how long emission-line changes lag behind brightness changes to measure the BLR radius.
- Scaling relation: an empirical rule linking one measurable quantity (such as luminosity) to another (such as size or mass).
- Ionizing photons: high-energy light that ionizes gas, which sets the size of the BLR.
- Spin parameter: a dimensionless measure of how fast the black hole rotates, from 0 to 1.
- Dex: a logarithmic unit; 0.6 dex is a factor of about 4. · level: research-level

<details><summary>Original abstract</summary>

Thin accretion disks around supermassive black holes (BHs) are thought to be the powerhouse of most active galactic nuclei (AGN). Given the disk luminosity and the spectral energy distribution (SED), one can derive the characteristic properties of AGN using scaling relationships between the disk luminosity at a certain wavelength, the size of the broad line region (BLR), and the width of the emission lines emitted by the gas surrounding the BH. In this paper, I discuss the limitations of the scaling relations used for decades to estimate the central BH mass and show that a BLR size based only on $(\lambda L_{\lambda}) ^{\beta}$ leads, in many cases, to erroneous results. This is because the number of ionizing photons emitted by the disk, which underpins such scaling relations, depends on both BH mass and accretion rate and cannot be uniquely determined from monochromatic luminosities like $L_{5100}$ and $L_{3000}$. Adding a second term proportional to $\lambda L_{\lambda} /M_{BH}$ to the BLR size equation significantly changes $R_{\rm BLR}$ and $M_{\rm BH}$. I applied the two-term method to several large AGN samples and found that for the adopted thin-disk models with spin parameters of 0.7 or less, the new method yields black hole masses that are systematically smaller than conventional single-term estimates, by up to about 0.6 dex for the most massive AGN.

</details>

## Exoplanets and planetary science

### [Metal-Poor but Water-Rich: The Protoplanetary Disks of $\alpha$-Enhanced Stars](https://arxiv.org/abs/2612.02665)
*J\'ea Adams Redai, Jenny Calahan, Karin I. \"Oberg et al.* · `astro-ph.EP` · arXiv:2612.02665v1 · relevance 0.17

- **In one sentence**: Using the DALI thermochemical disk code, this paper finds that alpha-enhanced (high-O, Mg, Si relative to Fe) host stars at [Fe/H] = -0.5 yield protoplanetary disks with about 2.8 times more ice per unit of refractory dust between 2 and 10 au and 30% more solid mass beyond the water snowline, which may help giant planet cores form in metal-poor disks.
- **In plain words**: Some stars are poor in iron but rich in elements like oxygen, magnesium and silicon, and some of these still have giant planets. This paper models the disks of gas and dust around such stars, where planets form, and asks how the extra oxygen changes what solid material is available. The authors find that the extra oxygen ends up locked into water and carbon dioxide ice, so these disks hold more solid material than disks with ordinary chemistry at the same iron level.
- **Why it matters**: Metal-poor disks were thought to be too thin in solids to build giant planets, so this offers a chemical explanation for why hot Jupiters appear around low-metallicity stars. It is a modeling study with a stated prediction (more giant planets around high-alpha stars at the same [Fe/H]) that the text itself has not tested, so the link to real planet counts remains a hypothesis.
- **Background needed**: - Metallicity [Fe/H]: how iron-rich a star is compared with the Sun; -0.5 means about a third of the Sun's iron.
- Alpha elements (O, Mg, Si): elements made in a different way than iron; stars at low metallicity often have more of them relative to iron, described as "alpha-enhanced."
- Protoplanetary disk: the rotating disk of gas and dust around a young star where planets form.
- Snowline: the distance from the star beyond which water freezes into ice, which greatly increases the amount of solid material.
- Refractory dust: the rock-forming solids that do not evaporate easily.
- Hot Jupiter: a giant gas planet orbiting very close to its star.
- DALI: a computer code that models the chemistry and temperature of disks together.
- APOGEE: a large stellar survey that measured star compositions used as inputs here. · level: research-level

<details><summary>Original abstract</summary>

Metal-poor disks are thought to lack the inventory of solids needed to form giant planets, yet hot Jupiters have been found around stars with metallicities as low as [Fe/H] = -0.7. Stars at these metallicities tend to be enhanced in the $\alpha$ elements O, Mg, and Si relative to Fe, and there are hints that the planet hosts tend to have especially high [$\alpha$/Fe]. We explored how $\alpha$-enhancement alters the chemistry of the disk material, and whether those changes could affect planet formation. We used the thermochemical code Dust And LInes (DALI) to simulate the evolution of O and C in a protoplanetary disk with a bulk metallicity of [Fe/H] = -0.5. We adopted the median high-$\alpha$ and low-$\alpha$ compositions measured by APOGEE and compared them to a scaled-solar disk, in which every element is reduced by the same factor as Fe. In the high-$\alpha$ disk, the enhanced O was mainly incorporated into water and CO$_2$ ice. The solids between 2 and 10 au carried 2.8$\times$ as much ice per unit of refractory dust as the scaled-solar disk, whether the O was initially partitioned into water or atoms. The inventory of solids is therefore what changes with $\alpha$-enhancement. The extra ice raised the solid mass beyond the water snowline by 30%, which may help giant planet cores form in metal-poor disks. If so, giant planets should be more common around high-$\alpha$ stars than around low-$\alpha$ stars at the same [Fe/H].

</details>

### [Gaia Data Release 4: Astrometric orbit determination for exoplanet discovery](https://arxiv.org/abs/2612.02820)
*J. Sahlmann, J. -B. Delisle, B. Holl et al.* · `astro-ph.EP` · arXiv:2612.02820v1 · relevance 0.13

- **In one sentence**: This paper describes the Gaia DR4 exoplanet pipeline, which fits astrometric (sky-position wobble) orbits to 66 months of Gaia data, producing 150,830 orbit solutions across four archive tables, including unresolved triple-system solutions and the basis for a DR4 exoplanet candidate catalogue.
- **In plain words**: The Gaia space telescope measures the precise sky positions of over a billion stars. When a star is tugged by an orbiting planet, it appears to wobble slightly on the sky, and this paper describes the software pipeline that searches for such wobbles and fits orbits to them. Using 66 months of data, the team produced about 150,800 orbit solutions, and roughly 1% of them look like systems with small companions consistent with planets.
- **Why it matters**: The orbit catalogue gives the community a large set of candidate planets found by measuring star wobble, a method that can find giant planets on wide, temperate orbits that are hard to detect other ways. The text says it is meant to enable a future census of such planets, but that population study is not yet done here.
- **Background needed**: - Astrometry: precise measurement of star positions on the sky over time.
- Astrometric orbit: the star's wobble traces an orbit that reveals an unseen companion's mass and period.
- Keplerian orbit: the standard elliptical orbit shape used to describe one body circling another.
- Mass function: a quantity from the orbit that limits the companion's mass; "small" values suggest planet-sized companions rather than stars.
- Unresolved triple system: three bodies that look like a single point, where the wobble needs extra terms to explain it.
- Gaia DR3 / DR4: successive public data releases from the Gaia mission; DR4 uses more observing time (66 vs 34 months). · level: research-level

<details><summary>Original abstract</summary>

The first Gaia astrometric orbits describing the motions of stars orbited by extrasolar planets were published in Gaia DR3. These had been obtained by processing 34 months of Gaia data with an astrometric `exoplanet pipeline`. Here we present the Gaia DR4 exoplanet pipeline that processed the first 66 months of Gaia data. It produced 150830 orbit solutions that are published across four tables in the Gaia DR4 archive. Those contain mostly single-Keplerian orbits but also the only Gaia DR4 astrometric solutions that identify unresolved triple systems, i.e. single-Keplerian orbits combined with accelerations or a second Keplerian. Roughly 1 % of these solutions correspond to systems with small mass functions compatible with exoplanet companions, which include the astrometric orbits of many stars with known giant exoplanets and new orbit discoveries that form the basis of the Gaia DR4 exoplanet candidate catalogue. With the astrometric time series for all sources published in Gaia DR4, this work lays the foundation for subsequent astrometric orbit exploration by the scientific community that will result in the first comprehensive census and population study of temperate giant exoplanets.

</details>

## High-energy astrophysics

### [Spectral signatures of local sources in the secondary cosmic ray fluxes](https://arxiv.org/abs/2612.04229)
*Zhanfeng Zhu, Andrii Neronov, Dmitri Semikoz et al.* · `astro-ph.HE` · arXiv:2612.04229v1 · relevance 0.19

- **In one sentence**: The paper proposes that spectral features in primary and secondary cosmic-ray fluxes up to the knee energy may be imprints of a few nearby sources tied to known Solar-neighborhood star formation.
- **In plain words**: Cosmic rays are high-energy particles that strike Earth from space. This paper asks whether the shape of their energy spectrum near us carries fingerprints of a few specific nearby sources, if the particles spread through the Galaxy slowly. The authors study how several known local sources would imprint features on both the original (primary) and the newly created (secondary) particles.
- **Why it matters**: If correct, bumps in the measured cosmic-ray spectrum could be linked to particular nearby star-forming regions, which would connect cosmic-ray measurements to specific astrophysical objects. The text alone does not show how strong or unique these signatures are, so the link should be treated as a proposal rather than an established result.
- **Background needed**: - Cosmic rays: charged particles (mostly protons and atomic nuclei) arriving from space, with energies spanning many orders of magnitude.
- Primary vs. secondary cosmic rays: primaries come directly from sources; secondaries are lighter particles produced when primaries collide with interstellar gas.
- Spectrum: how the number of particles varies with energy; features are kinks or bumps in this curve.
- Cosmic-ray knee: an energy (around the petaelectronvolt scale) where the spectrum steepens.
- Diffusion: the random wandering of charged particles through the Galaxy's magnetic fields; slow diffusion means nearby sources dominate the local flux.
- Star formation activity: regions where many massive stars form and later die, often producing supernovae that accelerate cosmic rays. · level: research-level

<details><summary>Original abstract</summary>

The locally observed cosmic ray (CR) flux may be composed of the contributions from only a small number of sources, if CRs diffuse slowly in the local Galactic disk. In this case, individual nearby sources leave an identifiable imprint on the spectra of the primary and secondary CR components. These traces, in the form of spectral features, carry information on the source properties, such as their age, distance, and elemental composition. We study the imprints of several known local sources on the primary and secondary CR spectra and propose that the observed spectral features up to the energy of the CR knee can be interpreted as signatures of known star formation activity in the Solar neighborhood.

</details>

### [Breaking the $H_0$-$\omega_{\rm b}f_d$ Degeneracy of Fast Radio Bursts with a Calibrated Energy Distribution](https://arxiv.org/abs/2612.03079)
*Yang Liu, Bao Wang, Wen-Long Zhang et al.* · `astro-ph.CO` · arXiv:2612.03079v1 · relevance 0.18

- **In one sentence**: The paper shows that the Hubble constant and the diffuse baryon density can be separated using fast radio burst dispersion measures plus a calibrated characteristic energy of the FRB energy distribution, applied to CHIME/FRB Catalog II data.
- **In plain words**: Fast radio bursts are brief, very bright flashes of radio waves from distant space. The radio signal is slowed by free electrons along its path, and the amount of that slowing (the dispersion measure) grows with distance, but it depends on two unknowns that cannot be told apart from this alone: how fast the universe expands and how much ordinary matter is spread between galaxies. The authors show that adding the energy distribution of the bursts, once one characteristic energy is pinned down independently, lets the two be separated, and they report measured values from 1893 bursts with 125 localized ones.
- **Why it matters**: The Hubble constant is a central quantity in cosmology, and current measurements disagree with one another, so an independent route to it is of interest. The result is conditional: the H0 value quoted depends on assuming a value for the energy scale that the paper does not itself determine, and the uncertainties given are statistical only.
- **Background needed**: - Hubble constant (H0): the present expansion rate of the universe, in km/s per megaparsec.
- Fast radio burst (FRB): a millisecond-long radio flash from beyond our galaxy, of unclear origin.
- Dispersion measure (DM): the total free-electron content along a signal's path; it rises with distance.
- Baryon density (ω_b f_d): the amount of ordinary matter, and the fraction of it lying in diffuse gas between galaxies.
- Redshift: a measure of how much a source's light is stretched by cosmic expansion, used as a distance proxy.
- Localized FRB: a burst whose host galaxy has been identified, so its redshift is known.
- Energy scale E*: the characteristic energy in the FRB energy distribution; the paper proposes calibrating it using galaxy distances, similar to how Type Ia supernovae are used.
- Degeneracy: two parameters that produce the same observable, so data alone cannot separate them. · level: research-level

<details><summary>Original abstract</summary>

Fast radio bursts (FRBs) are a promising probe of the Hubble constant ($H_0$) and the diffuse baryon density ($\omega_{\rm b}f_d$), but the two are fully degenerate in the dispersion measure (DM)-redshift relation. In this work, we show that this degeneracy can be broken by using the characteristic energy $E_*$ of the FRB energy distribution. Jointly modeling the DM and isotropic-equivalent energy distributions of unlocalized FRBs, together with the DM measurements of localized FRBs, allows us to determine the combinations $\omega_{\rm b}f_d/h$ and $\lg E_*+2\lg h$. Once $E_*$ is calibrated independently of $H_0$, these combinations can be inverted to yield $H_0$ and $\omega_{\rm b}f_d$ simultaneously. Applying this framework to 1893 non-repeating FRBs from CHIME/FRB Catalog II and 125 localized FRBs, we measure $\omega_{\rm b}f_d/h=0.038\pm0.004$ and $\lg E_*+2\lg h=40.7\pm0.1$. As an illustration, adopting $\lg E_*=41.0$ then yields $H_0=68^{+9}_{-8}~\mathrm{km\,s^{-1}\,Mpc^{-1}}$ and $\omega_{\rm b}f_d=0.026\pm0.004$ (statistical uncertainties only). Our results demonstrate that, if large numbers of FRBs in the nearby universe become localized, independent distance measurements to their host galaxies may allow $E_*$ to be calibrated in a manner analogous to the absolute magnitude calibration of Type Ia supernovae, and FRBs would then measure $H_0$ and the diffuse baryon density simultaneously.

</details>

## Stars and the Sun

### [UV escape fraction of young massive star clusters and implications for the high-redshift universe](https://arxiv.org/abs/2612.02619)
*Donglin Wu, Claude Cournoyer-Cloutier, Stefan Reissl et al.* · `astro-ph.GA` · arXiv:2612.02619v1 · relevance 0.19

- **In one sentence**: Post-processed radiative transfer calculations of Lyman continuum and far-UV escape fractions from TORCH simulations of massive star cluster formation and evolution, identifying cloud mass and compactness, stellar spatial distribution, and ejected massive stars as key modulators, plus the sensitivity of the observed FUV spectrum to dust-to-gas ratio.
- **In plain words**: The paper asks how much of the ultraviolet light from young clusters of newborn stars can escape into surrounding space, since that light helped turn the early universe from opaque fog into the transparent state we see today. The authors simulated how such clusters form and evolve, star by star, then tracked how light travels out through the gas and dust in those clusters. They report three factors that control how much escapes and note that the amount of dust strongly changes the ultraviolet light that would be observed.
- **Why it matters**: Most stars in the early universe probably formed in clusters, so how much of their ionizing light escapes affects models of cosmic reionization. The dust-to-gas point matters for interpreting JWST observations of distant galaxies, though the text does not give the size of the effect beyond saying it is a sensitivity.
- **Background needed**: - Lyman continuum (LyC) photons: ultraviolet light energetic enough to ionize hydrogen; escape fraction is the share of such light that leaves the cluster or galaxy.
- Reionization: the period, roughly the first billion years, when starlight ionized hydrogen gas in the early universe.
- Star cluster: a dense group of stars born together from one cloud of gas.
- Dust-to-gas ratio (DGR): how much dust there is per unit of gas; it absorbs ultraviolet light. Low-metallicity early galaxies are expected to have much less dust than nearby ones.
- Radiative transfer and ray tracing: computer methods that follow how light travels and is absorbed or scattered through gas and dust.
- Post-processing: computing a result from an existing simulation's output, not re-running the simulation.
- JWST: the James Webb Space Telescope, which observes distant, early galaxies. · level: research-level

<details><summary>Original abstract</summary>

At high redshift, a large fraction of stars are formed in star clusters. Therefore, understanding the escape of Lyman continuum (LyC) photons from massive star clusters is necessary to understand how early galaxies contribute to cosmic reionization. In this paper, we model LyC and far-ultraviolet escape fractions from simulations of massive star cluster formation and evolution carried out using TORCH, which resolves the stellar dynamics and feedback of individual stars. We compute these escape fractions in post-processing using a ray-tracing scheme and the radiative transfer code POLARIS, respectively. By examining the evolution in escape fractions for different clusters, we identify three important factors that modulate LyC escape: the initial mass and compactness of the cloud, the spatial distribution of the stars, and the number of massive stars ejected from the cloud. These three factors need to be carefully modeled in future reionization models. Through varying the dust-to-gas ratio (DGR) in post-processing, we also highlight the sensitivity of the observed FUV spectrum to the DGR. Thus, the DGR must be considered when interpreting JWST observations of high-redshift clusters, since high-redshift, low-metallicity galaxies likely have DGRs several orders of magnitude lower than the local universe.

</details>

### [Evidence of cluster-dynamical effects in the formation of Gaia DR4 black holes](https://arxiv.org/abs/2612.04307)
*Daniel Mar\'in Pina, Stefano Rinaldi, Michela Mapelli et al.* · `astro-ph.GA` · arXiv:2612.04307v1 · relevance 0.14

- **In one sentence**: A Bayesian comparison of Gaia DR4 dormant black-hole binaries against synthetic populations from young star clusters (PeTar+SEVN) and isolated binary evolution (SEVN), estimating the cluster-formed fraction and using eccentricity as the main discriminant.
- **In plain words**: Astronomers have found 26 candidate "dormant" black holes, which are quiet black holes orbiting ordinary stars in pairs. This paper asks whether these pairs were born alone as two-star systems or in crowded young star clusters. The authors simulated both kinds of populations and compared their orbits with the observed ones.
- **Why it matters**: Knowing where these black holes form tells us how black holes and their companions are made, and the sample is the first large enough for such population studies. The paper's estimates depend on modelling choices, so the numbers should be read as model-based rather than settled; the authors also report a value for the lower edge of the pair-instability mass gap that they say agrees with gravitational-wave constraints.
- **Background needed**: - Dormant black hole: a black hole in a binary that is not currently pulling gas from its companion, so it is detected through the companion's orbital motion.
- Gaia: a European space telescope measuring star positions and motions precisely; DR4 is a data release.
- Binary system: two stars orbiting each other; key properties are orbital period, eccentricity (how stretched the orbit is) and mass ratio.
- Star cluster: a group of stars born together and gravitationally bound; stars in dense clusters can exchange partners through close encounters.
- N-body simulation: a computer model tracking many gravitationally interacting bodies.
- Bayesian inference: a statistical method that weighs how well competing models explain the data; the log-Bayes factor (ln B) measures the preference between models.
- Pair-instability mass gap: a range of black hole masses thought to be unpopulated because of how very massive stars explode.
- Natal kick: a velocity kick a newborn compact object may receive at birth. · level: research-level

<details><summary>Original abstract</summary>

The Gaia Data Release 4 (DR4) contains 26 candidate dormant black holes (BHs) in detached binaries with luminous companions, the first sample large enough for population studies. Their formation channel, isolated binaries or star clusters, remains a key open question. Here, we present a Bayesian inference study comparing their orbital periods, eccentricities, and mass ratios with two synthetic populations of detectable dormant BHs: one formed in low-mass young star clusters, simulated with the $N$-body code PeTar coupled with SEVN, and one formed through isolated binary evolution, simulated with SEVN under the same assumptions. With this approach, we aim to quantify how many dormant BHs formed dynamically in clusters. Our simulations indicate that $71_{-16}^{+11}\%$ of all dormant BHs form in clusters, but, as they are harder to detect, they make up only $43_{-16}^{+16}\%$ of the detected sample. The combined model is strongly preferred over purely isolated ($\ln\mathcal{B}=5.1$) and purely dynamical ($\ln\mathcal{B}=8.4$) models. If $\sim16\%$ of stars form in low-mass bound clusters, clusters are $\sim4$ times more efficient per unit stellar mass than the field at forming detectable Gaia BHs. We classify eight systems, including Gaia BH1 and BH3, as likely to originate from clusters and ten as isolated, while six remain undetermined. Eccentricity is the main discriminant: all cluster-originated systems have $e \geq 0.43$, while most isolated ones have $e\leq0.21$. Using a weakly modelled inference method, we estimate the lower edge of the pair-instability mass gap to be at $\sim43.7^{+7.1}_{-6.3}\,$M$_\odot$, consistent with gravitational-wave constraints. Our simulations indicate that, under state-of-the-art assumptions for natal kicks and binary evolution, both isolated binary evolution and cluster dynamics play a role in the evolution of dormant BHs.

</details>

## Chemical physics

### [QSCI-Seeded DMRG: Initializing Density Matrix Renormalization Group Calculations with Quantum-Selected Configuration Interaction Wave Functions](https://arxiv.org/abs/2612.03802)
*Yuya O. Nakagawa, Soichiro Nishio, Wataru Mizukami* · `physics.chem-ph` · arXiv:2612.03802v1 · relevance 0.13

- **In one sentence**: The paper proposes starting density matrix renormalization group (DMRG) calculations from a mix of a random matrix product state and a quantum-selected configuration interaction (QSCI) wave function, and tests it on polycyclic aromatic hydrocarbons and transition-metal complexes with 20 to 34 spatial orbitals using classically simulated sampling.
- **In plain words**: Chemists want to calculate the energy and electron arrangement of molecules, which is very hard for computers. This paper looks at a hybrid approach: a quantum device (here simulated on a classical computer) proposes a rough guess of the electron arrangement, and a established classical method, DMRG, refines it. The authors report that this guess can help DMRG converge without the wrong spin state that random starting points sometimes produce, and it reaches slightly lower energies than a simpler starting guess based only on orbital occupation.
- **Why it matters**: Near-term quantum hardware is noisy and limited, so using it only to supply good starting states for a proven classical method is a practical route to useful chemistry calculations. The text does not establish that this gives a practical advantage on real quantum hardware, since sampling was simulated classically and the improvements reported are modest.
- **Background needed**: - Quantum chemistry: computing molecular energies by finding electron arrangements (wave functions).
- Configuration interaction (CI): a method that expresses the molecular wave function as a sum over electron arrangements; selected CI keeps only the most important ones.
- QSCI: uses a quantum computer to sample which electron arrangements matter, then diagonalizes the energy within that subset on a classical computer.
- DMRG: a classical method that handles strongly correlated electrons by compressing the wave function into a chain of linked matrices; its result depends on the starting state.
- Spin contamination: the calculated state wrongly mixes in a different total electron spin than the true one.
- Variational energy: an upper bound on the true ground-state energy; lower is better.
- NEVPT2: a perturbation-theory correction applied after the main calculation to add missing dynamic correlation. · level: research-level

<details><summary>Original abstract</summary>

Quantum-selected configuration interaction (QSCI) is a promising method for applying noisy intermediate-scale quantum and early fault-tolerant quantum computing devices to quantum chemistry, but its accuracy on near-term hardware is often limited by noise, finite sampling, and the lack of clear guidelines for choosing effective input states. In this study, we propose QSCI-seeded DMRG, which uses a superposition of a random matrix product state and the QSCI wave function as the initial state of the density matrix renormalization group (DMRG), a powerful classical method for quantum chemistry. We evaluate the proposed method for polycyclic aromatic hydrocarbons and transition-metal complexes with 20 to 34 spatial orbitals, using classical selected configuration interaction wave functions and QSCI wave functions with classically simulated sampling. We show that the proposed method can improve convergence by avoiding spin contamination, which can occur with random initial states, and can also achieve slightly lower variational energies than with an initial state based only on orbital occupation numbers. We also demonstrate a workflow that applies $N$-electron valence state second-order perturbation theory to QSCI-seeded DMRG. Our results suggest a promising quantum-classical hybrid strategy that combines near-term quantum devices with established classical methods such as DMRG and subsequent perturbation theory.

</details>

### [Improving sensitivity in 4-pulse DEER spectroscopy with broadband observer pulses](https://arxiv.org/abs/2612.02767)
*Eric R. Lowe, Stefan Stoll, J. P. Kestner* · `physics.chem-ph` · arXiv:2612.02767v1 · relevance 0.10

- **In one sentence**: The paper proposes swept (frequency-chirped) observer pulses, with composite-pulse inversion, to broaden the excitation bandwidth in 4-pulse DEER and reports numerically optimized gains for nitroxide and copper spin labels.
- **In plain words**: This work concerns a magnetic-resonance method that measures distances between two labelled spots on a molecule. The authors tried to make one of the two microwave signals cover a wider range of frequencies, so that more of the labelled molecules contribute to the measurement and the signal stands out better from noise. They tested this on computer simulations for two kinds of labels, and found a modest benefit for one and a larger one for copper labels.
- **Why it matters**: Better signal-to-noise in distance measurements can make it practical to study large biomolecules or weaker samples in their natural state. The text reports only simulated optimisations, so how well the gains hold up in real experiments is not shown here.
- **Background needed**: - DEER (double electron-electron resonance): a pulsed EPR technique that measures nanometre-scale distances between paramagnetic labels attached to molecules such as proteins.
- Spin labels: stable unpaired-electron tags, here nitroxide or copper types, attached at chosen sites.
- Observer and pump pulses: two microwave pulse sets at different frequencies; the observer pulses read out the signal and the pump pulses flip the partner spins.
- Excitation bandwidth: the range of frequencies a pulse can flip effectively; wider bandwidth means more spins are addressed.
- Modulation-to-noise ratio: how large the distance-dependent oscillation is compared with random noise.
- Swept pulses and composite pulses: pulses whose frequency changes over time, and sequences of sub-pulses designed to invert spins robustly; both are techniques for widening bandwidth.
- Resonator transfer function: how the microwave cavity shapes the pulses it actually delivers. · level: research-level

<details><summary>Original abstract</summary>

Increasing the observer excitation bandwidth in double electron-electron resonance (DEER) spectroscopy increases the absolute modulation-to-noise ratio. We show that this bandwidth increase can be achieved using swept observer pulses, with the observer spins inverted by a composite pulse to avoid phase dispersion, an approach we call BERTS (broadband echo refocused by triple sweep) DEER. To compare this with conventional DEER using monochromatic Gaussian observer pulses, we numerically optimize the pulse shapes of both sequences for nitroxide and copper spin labels, accounting for the microwave resonator transfer function and a power constraint. While the benefit for nitroxides is modest, for copper, swept observer pulses increase the modulation-to-noise ratio by 45% compared to Gaussian observer pulses.

</details>

## Materials science

### [Strain susceptibility of vanadium in silicon carbide](https://arxiv.org/abs/2612.02669)
*Christina Wicker, Nolan Bitner, Benedikt Tissot et al.* · `quant-ph` · arXiv:2612.02669v1 · relevance 0.12

- **In one sentence**: Experimental study applying controlled variable strain to substitutional V4+ spin defects in 4H and 6H silicon carbide, measuring orbital energy shifts, altered selection rules, and large strain-orbit and inferred spin-strain couplings in line with recent theory.
- **In plain words**: This paper looks at a tiny defect in a silicon crystal-like material (silicon carbide) where a vanadium atom replaces a silicon atom. The defect could be used as a light-and-spin link for quantum communication devices. The researchers squeezed the crystal in controlled amounts and watched how the defect's energy levels and light-absorption rules changed.
- **Why it matters**: The defect's response to strain is large, which the authors suggest could both correct unwanted stress in devices and be used as a tuning knob. Its links to microwave-frequency vibrations (phonons) and quantum networking are the stated motivation, though the text does not show a working device.
- **Background needed**: - Silicon carbide (SiC): a hard semiconductor crystal with several stacking forms; 4H and 6H are two of them.
- Spin defect: an atomic-scale flaw in a crystal whose electron spin can store quantum information and emit light.
- V4+ substitutional defect: a vanadium atom sitting on a regular lattice site, carrying a specific electric charge state.
- Telecom wavelength: infrared light used in fiber-optic networks, where signal loss is low.
- Strain: physical stretching or squeezing of the crystal lattice.
- Strain-orbit / spin-strain coupling: how strongly strain shifts the electron's orbital energy levels and its spin energy levels; reported in units of frequency per unit strain (PHz and THz).
- Selection rules: rules governing which light transitions an atom can make.
- Phonon: a quantum of lattice vibration; microwave-frequency phonons are used to couple to spins. · level: research-level

<details><summary>Original abstract</summary>

The substitutional vanadium (V4+) defect in silicon carbide has recently attracted significant attention as a promising spin-photon interface for quantum networking due to its bright telecom wavelength emission and long-lived spin states. Understanding this defect's response to strain is crucial to enable effective use in quantum technologies, both to compensate for the effects of residual strain and as a mechanism to modify spin and optical properties. Here, we apply controlled, variable strain to V4+ defects in 4H and 6H silicon carbide and observe orbital energy shifts and modified selection rules in agreement with recent theoretical predictions. We quantify these effects and find that multiple inequivalent lattice sites of V4+:SiC possess large strain-orbit couplings in the range of 1-3 PHz/strain. Furthermore, analysis of the ground state Hamiltonian indicates these large strain-orbit couplings will likely produce spin-strain couplings on the order of 100 THz/strain, comparable with the highest previously known strain susceptibilities for any optically active spin defect, and 3-4 orders of magnitude stronger than previously studied defects in silicon carbide. Spin-strain couplings of this magnitude indicate that V4+:SiC is a strong candidate for implementing efficient, coherent coupling between optically active spin defects and microwave frequency phonons.

</details>

### [LiPNOF: A Predicted Mixed-Anion Deep-Ultraviolet Nonlinear Optical Material](https://arxiv.org/abs/2612.03485)
*Polina Yu. Cherezova, Dmitry V. Rybkovskiy, Artem R. Oganov* · `cond-mat.mtrl-sci` · arXiv:2612.03485v1 · relevance 0.11

- **In one sentence**: A computational study predicts LiPNOF, a mixed-anion Li-P-N-O-F compound, as a dynamically and thermodynamically stable noncentrosymmetric crystal with a 7.0 eV indirect HSE06 gap, SHG coefficient |d33| of 1.61-1.66 pm/V (about three times KDP in the same scheme), and birefringence of 0.105 at 1064 nm, positioning it on a three-objective Pareto front for deep-UV nonlinear optics.
- **In plain words**: This paper is about a new material that has not been made yet, predicted entirely by computer. The authors used software that searches for likely crystal arrangements of lithium, phosphorus, nitrogen, oxygen and fluorine, then calculated how the predicted crystal would handle light. They report that it could convert light to much shorter wavelengths in the deep ultraviolet, roughly 189.5 nm, which is a range useful for some lasers and optical devices.
- **Why it matters**: Materials that can shift laser light into the deep ultraviolet are scarce and hard to make, so a stable candidate with good predicted properties is worth noting. The results are only calculated, though, and the paper itself says the compound is predicted, not synthesized, so practical value remains unproven.
- **Background needed**: - Nonlinear optical (NLO) material: a crystal that changes the color of laser light passing through it, for example doubling its frequency.
- Second-harmonic generation (SHG): halving the wavelength of light; the d33 coefficient measures how strongly a crystal does this.
- Deep ultraviolet (DUV): short-wavelength light, below about 200 nm; the band-gap cutoff of 177 nm indicates how short a wavelength the crystal can transmit.
- Band gap: the energy needed to excite electrons in a material; a large gap means the crystal is transparent to UV light.
- Birefringence: the difference in refractive index for different light polarizations, needed for phase matching.
- Noncentrosymmetric: a crystal lacking inversion symmetry, a requirement for SHG.
- KDP (potassium dihydrogen phosphate): a standard reference NLO crystal used for comparison.
- Pareto front: the set of designs where improving one property necessarily worsens another.
- First-principles calculation: quantum-mechanics-based computation with no fitted experimental inputs.
- Dynamically and thermodynamically stable: predicted to hold together against small vibrations and to be the lowest-energy arrangement, respectively. · level: research-level

<details><summary>Original abstract</summary>

We combine evolutionary crystal structure prediction with first-principles calculations to determine the ground-state structure of the equiatomic Li-P-N-O-F composition and identify LiPNOF, a mixed-anion compound that is predicted to be dynamically and thermodynamically stable and to exhibit promising NLO properties. LiPNOF crystallizes in the noncentrosymmetric monoclinic space group Cc (No. 9) and forms a three-dimensional framework of PN$_2$OF and LiO$_2$FN tetrahedra that share anions and alternate throughout the structure. HSE06 calculations yield an indirect band gap of 7.0 eV and a nearly equal direct gap, corresponding to a band-gap-derived cutoff wavelength of approximately 177 nm. The largest second-harmonic generation coefficient, $|d_{33}|$ = 1.61-1.66 pm V$^{-1}$, is about three times the value obtained for KDP within the same computational scheme, and the maximum birefringence reaches $\Delta n$ = 0.105 at 1064 nm. The calculated refractive-index dispersion further indicates that phase matching is possible at a fundamental wavelength of 378.9 nm, corresponding to second-harmonic generation at 189.5 nm in the DUV region. Relative to a broad NLO dataset, LiPNOF lies on the three-dimensional Pareto front of cutoff edge, birefringence, and SHG coefficient --- three mutually competing figures of merit, so that no compound in the dataset is simultaneously better in all of them, and data-driven models predict it to be synthesizable. These results indicate that phosphorus-centered P-N-O-F units may serve as building blocks for Be-free non-$\pi$-conjugated DUV NLO materials.

</details>

## Soft matter and polymers

### [A transient-network theory of active soft matter with two remodelling channels](https://arxiv.org/abs/2612.04131)
*Stefano Turzi* · `cond-mat.soft` · arXiv:2612.04131v1 · relevance 0.10

- **In one sentence**: A continuum theory of active soft matter with two remodelling channels, only one coupled to chemical power, interpreted via a transient-network picture (connector renewal and non-affine attachment-site motion) and applied to a force-controlled creep test with delayed motor activation.
- **In plain words**: The paper builds a mathematical model for materials that are both squishy and alive or driven, such as active gels and biological tissues, which constantly rebuild their internal structure while burning chemical fuel. The authors split this rebuilding into two separate channels, only one of which uses energy, so the material can hold a stress even when its net rebuilding is zero. They test the model on a case where a steady load is applied and the motor switches on late, and they use it to separate "the material creeps less" from "the material actually shortens," and to estimate how much chemical energy is spent.
- **Why it matters**: The idea that a material can sustain stress at zero net remodelling while still consuming energy is a conceptual point about how active materials differ from passive ones. Its relevance to real biological tissues or active nematics is suggested by the text, but the abstract alone does not show how well the framework matches experimental data.
- **Background needed**: - Soft matter: materials such as gels, polymer networks and tissues that deform easily under force.
- Active matter: systems that consume energy at the microscale to generate motion or stress, unlike passive materials at equilibrium.
- Active nematic: a fluid of rod-like elements (e.g. cytoskeletal filaments) that self-drive through internal motors.
- Transient network: a network of molecular links that break and re-form over time, so the material can flow or remodel.
- Creep test: applying a constant load and measuring how the deformation grows over time.
- Isometric condition: the length is held fixed, so stress can build without net shape change.
- Non-affine motion: attachment points move unevenly rather than moving uniformly with the overall deformation. · level: research-level

<details><summary>Original abstract</summary>

We develop a continuum remodelling framework suited to both active nematic fluids and biological solids, accounting for chemical energy consumption. The model comprises two remodelling channels, only one of which is coupled to chemical power. Opposing internal remodelling rates can therefore sustain an elastic stress under isometric conditions, with positive chemical power consumption even when the net remodelling rate vanishes. A transient-network description provides a microscopic interpretation of the two channels in terms of connector renewal and non-affine motion of the attachment sites. Comparing the second-moment balance with the continuum law identifies the remodelling currents and the active driving force. We apply the model to a force-controlled creep test with delayed motor activation, distinguishing reduced creep from actual shortening and quantifying the associated chemical expenditure.

</details>

### [Effect of elasticity on the drying pattern of confined colloidal droplets](https://arxiv.org/abs/2612.04272)
*Ilaria Beechey-Newman, Andreas Andersen Hennig, Yann Dumay et al.* · `cond-mat.soft` · arXiv:2612.04272v1 · relevance 0.09

- **In one sentence**: Adds Laponite nanoclay to aqueous colloidal droplets confined in a nearly sealed flat cell, showing how induced gelation and elasticity change the fingering drying pattern, from cracking at high clay content to modified fingering at low content.
- **In plain words**: A drop of water carrying tiny suspended particles can dry in very different ways depending on its surroundings. Here the drop is trapped in a flat, almost sealed cell so it evaporates slowly, which normally leaves a maze-like finger pattern. The authors add a clay (Laponite) that turns the water into a stiff, jelly-like gel as it dries, and found that high clay amounts cause cracking and fracturing while small amounts keep fingering but change its shape.
- **Why it matters**: It shows how a small change in the liquid's stiffness can redirect how dried deposits form, which may matter for coatings, inks and other products where particles dry out of a liquid. The text is only an abstract, so the full scope and the strength of the proposed surfactant-like explanation cannot be judged from it alone.
- **Background needed**: - Colloid: tiny particles (here, micron-scale) suspended in a liquid, which stay spread out rather than settling quickly.
- Coffee-ring effect: in an open drop, evaporation pushes particles to the edge, leaving a ring when dry.
- Confined evaporation: a drop in a nearly sealed cell evaporates slowly, so the drying front behaves differently and can form fingers.
- Fingering instability: a moving boundary splits into branching, finger-like shapes, similar to viscous fingering.
- Laponite: a synthetic clay of disc-shaped nanoparticles that forms a gel in water, giving the liquid elasticity (it springs back under stress).
- Surfactant: a substance that sits at interfaces and changes how surfaces behave; the authors suggest the clay acts this way. · level: research-level

<details><summary>Original abstract</summary>

Sessile droplets containing suspended solid particles often display drying patterns resembling a coffee-ring, with most colloids deposited at the contact line [1]. However, when the evaporation of a particle-laden droplet is strongly throttled due to being confined in a flat quasi-sealed cylindrical cell, the resulting drying patterns show an outer monolayer followed by an abrupt transition to a labyrinth-like fingering pattern[2]. Here we show how the fingering pattern changes when we introduce Laponite clay to the continuous aqueous phase of the droplet, which induces gelation of the aqueous phase of the colloidal sample during the drying process. On varying the Laponite concentration, the samples show vastly different drying behaviours ranging from cracking and fracturing as a result of induced elasticity, to fingering instabilities resembling patterns formed by aqueous colloid suspensions without any added clay, though the presence of small quantities of Laponite does alter the fingering morphology. We propose that the disc-shaped nano-clays stick to the colloidal surface, acting like a surfactant, which accounts for the morphological differences in the fingering regimes.

</details>

## AI for chemistry and materials

### [PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale](https://arxiv.org/abs/2612.04288)
*Sebastian Dick, Peter Skopp, Alexander G. Donchev et al.* · `physics.chem-ph` · arXiv:2612.04288v1 · relevance 0.32

- **In one sentence**: PENNe is a machine-learned interatomic potential that combines a short-range neural network with explicit long-range physics terms, trained only on quantum-mechanical data, to approximate coupled-cluster-level energies and forces for systems up to about 100,000 atoms on one GPU.
- **In plain words**: Simulating how large molecules such as proteins move and bind other molecules requires knowing the forces between their atoms, but the most accurate quantum calculations are far too slow for that. This paper presents PENNe, a fast learned stand-in for those calculations, trained only on quantum-chemistry data. The authors report that it matches the accurate reference energies closely, reproduces some measured properties of liquids and dissolved molecules without ever being trained on experiments, and folds a small protein into its known shape in a simulation.
- **Why it matters**: The text reports that PENNe beats the density functional theory method most such models are trained against, and that its errors on larger systems are several times smaller than other tested models; this could matter for drug-binding and protein-folding simulations. The text is only an abstract, so the strength of these claims and how well they hold across other systems cannot be judged from it alone.
- **Background needed**: - Interatomic potential: a formula that gives the energy of a set of atoms and the forces on them, used to run molecular simulations.
- Machine-learned potential: such a formula whose parameters are fitted by a neural network to reference calculations, instead of being written by hand.
- Quantum-mechanical (QM) methods: calculations from the equations of quantum physics; coupled-cluster theory is considered a highly accurate but very expensive example.
- Density functional theory (DFT): a cheaper quantum method that is less accurate than coupled-cluster; ωB97M-V is one specific DFT functional.
- Long-range interactions: weak forces between distant atoms, which short-range models often miss and which PENNe models with explicit physics formulas.
- Hydration free energy: the energy cost of moving a molecule from a vacuum into water, a standard test of simulation accuracy.
- Molecular dynamics: simulating how atoms move over time under the given forces. · level: research-level
- Matched keywords: molecular, protein, interatomic potential

<details><summary>Original abstract</summary>

Accurate prediction of the energies and forces governing biomolecular interactions, which could enable accurate simulations of complex processes such as protein folding and drug-target binding, has long been a goal of computational chemistry and biophysics. In principle, these energies and forces could be calculated with high-accuracy quantum-mechanical (QM) methods, such as those based on coupled-cluster theory, but in practice the computational demands of these calculations make them intractable for simulating such processes. Here, we introduce PENNe (Physics-Enhanced Neural Network), a machine-learned interatomic potential (MLIP) that accurately approximates energies and forces using orders of magnitude less computation than QM calculations, allowing it to scale to approximately 100,000 atoms on a single GPU. PENNe, which was trained exclusively on QM and QM-derived data, combines a short-range neural network architecture with explicit physically motivated functions that capture long-range interactions. Its ability to reproduce highly accurate interaction energies generalizes to systems larger than those in its coupled-cluster training data; for these larger systems, its errors relative to local coupled-cluster calculations are several times smaller than those of other MLIPs we tested. Notably, PENNe's accuracy on our interaction energy benchmarks exceeds that of density functional theory (specifically, $\omega$B97M-V), the reference method most MLIPs have been trained against. In addition, PENNe closely aligns with experimentally determined densities of liquids and hydration free energies of neutral and charged molecules, despite not having been trained on experimental data. PENNe also demonstrated its ability to model biomolecular systems by folding the miniprotein CLN025 to its experimentally determined structure in an unbiased molecular dynamics simulation.

</details>

### [Comparing Bragg coherent diffraction imaging and molecular statics simulations to investigate three-dimensional strain field in metallic nanocrystals](https://arxiv.org/abs/2612.02753)
*Maxime Dupraz, Guillaume Beutier, Marc Verdier et al.* · `cond-mat.mtrl-sci` · arXiv:2612.02753v1 · relevance 0.26

- **In one sentence**: The paper compares 3D strain maps of individual metal nanocrystals measured by Bragg coherent X-ray diffraction imaging with atomistic simulations using interatomic potentials, and examines how material, potential, size, resolution and boundary conditions affect the results.
- **In plain words**: The paper looks at how tiny metal crystals, only a few tens of nanometres across, are stretched and squeezed inside their atomic structure. The authors combine an X-ray imaging method that maps these internal strains in 3D with computer simulations of the atoms themselves, and check whether the two agree. They report that the strain pattern in supported crystals is driven by surfaces relaxing toward their natural equilibrium shape, plus strain from heating and cooling during sample preparation.
- **Why it matters**: Knowing how strain is distributed inside nanoscale particles matters for linking their structure to how they behave, for example as catalysts or in electronics. The text also points to machine-learning interatomic potentials as a way to scale simulations up, but the abstract does not show how far that has been tested, so its practical reach is uncertain.
- **Background needed**: - Strain: the local stretching or squeezing of a crystal's atomic spacing, which can be mapped in 3D.
- Bragg coherent X-ray diffraction imaging: a lensless X-ray technique that reconstructs a crystal's shape and internal strain from its diffraction pattern.
- Nanocrystal: a crystal grain tens of nanometres across, where surfaces make up a large share of the atoms.
- Interatomic potential: a mathematical rule describing how atoms push and pull on each other; used to run atomic-scale simulations (molecular statics relaxes atoms to a minimum-energy arrangement without modelling motion over time).
- Equilibrium crystal shape: the stable outer shape a crystal takes to minimise surface energy.
- Machine-learning interatomic potential: an interatomic potential trained on data from quantum calculations, intended to be more accurate or faster than classical forms. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

Understanding three-dimensional (3D) strain and displacement fields in metallic nanocrystals is essential for linking structure to function at the nanoscale. Here, we compare Bragg coherent X-ray diffraction imaging with atomistic modeling to resolve and interpret 3D strain distributions in individual nanocrystals. Bragg coherent X-ray diffraction imaging reveals detailed defect structures and heterogeneous surface relaxation. These features are quantitatively reproduced through simulations of nanocrystals, typically a few tens of nanometres in size, using interatomic potentials, from which diffraction patterns, as well as three-dimensional displacement and strain fields, are computed, enabling direct comparison with experiment. We assess how material choice, interatomic potential, particle size, voxel resolution and boundary conditions shape the resulting strain maps. For supported metal nanocrystals, we show that the 3D strain distribution is governed by the relaxation of free surfaces toward the equilibrium crystal shape, together with interfacial strain arising from thermal mismatch during sample preparation. We further highlight the potential of emerging machine-learning interatomic potentials to bridge the gap between current atomistic models and realistic large-scale simulations.

</details>

## Biochemistry

### [SulfurScan: a tool for discovering polysulfide-compatible cysteine architectures across life](https://www.biorxiv.org/content/10.64898/2026.11.23.768657v1)
*Switzer, C. H.* · `biochemistry` · bioRxiv doi:10.64898/2026.11.23.768657 v1 · relevance 0.09

- **In one sentence**: SulfurScan is a structure-based computational screen that flags cysteine pairs in proteomes whose geometry could accommodate intramolecular polysulfide bridges, with a strain-energy and confidence filter and evolutionary tracing of candidate sites.
- **In plain words**: Proteins are chains of building blocks, and some pairs of their cysteine residues are linked by sulfur atoms. This paper asks how widespread a longer version of that link, a chain of extra sulfur atoms, might be across life. The authors built a computer tool that checks whether cysteine pairs in known protein structures are spaced and angled so such a link could fit, and ran it on 21 proteomes from bacteria, archaea and eukaryotes.
- **Why it matters**: The text reports that about 21-45% of structurally analysed proteins had at least one high-confidence candidate site, and that some exact site pairs appear conserved across many species. These are predictions of structural capacity only, not evidence that the sulfur bridges actually form in cells, so the work is best seen as a list of sites to test experimentally. It may connect to how cells use sulfur chemistry to regulate protein shape and function, but the text does not show that link directly.
- **Background needed**: - Cysteine is an amino acid whose sulfur-containing side chain can bond to another cysteine.
- A disulfide bond is a single sulfur-sulfur link between two cysteines; a polysulfide adds extra sulfur atoms into that link.
- Structural proteomes are sets of predicted or determined 3D protein shapes for all proteins in an organism.
- Strain energy is the extra energy a molecule holds when bonds are bent or stretched away from their comfortable angles.
- Homologues are genes or proteins in different species that descend from a common ancestor.
- The predictions are computational; the paper says it predicts capacity, not whether these bonds exist in living cells. · level: research-level

<details><summary>Original abstract</summary>

Protein disulfide bonds are major structural and regulatory features of proteins. However, disulfide bonds may represent just the beginning of possible cysteine-cysteine linkages, as intramolecular protein polysulfides contain additional sulfur atoms between two cysteine residues to alter protein structure and function. The broader distribution of polysulfide sites is unknown because existing methods do not identify, at proteome scale, cysteine pairs that can accommodate extended sulfur bridges. We developed SulfurScan v0.9.3, a chemistry-guided structural analysis that evaluates cysteine-pair geometry against experimentally parameterised S1-S6 strain-energy profiles, local structural confidence and a static obstruction screen. SulfurScanBot v0.0.4-v0.0.7 applied this analysis to 21 structural proteomes spanning four Bacteria, four Archaea and thirteen Eukaryota. Approximately 21-45% of structurally analysed proteins contained at least one high-confidence candidate site. Archaeal proteomes showed a prominent 5.5-7.0 [A] extended-distance population, reproduced independently in Methanocaldococcus jannaschii, Methanothermus fervidus, Haloferax volcanii and Sulfolobus tengchongensis. Extended sites occurred in defined functional groups including DNA repair, respiratory electron transfer, iron-sulfur and radical-SAM proteins, central metabolism, nitrogen assimilation and cofactor biosynthesis. Corrected evolutionary tracing produced 41,448 homologue-level comparisons and identified exact extended cysteine architectures retained across deep evolutionary time. The strongest site, Nth/MutY P0AB83 Cys187-Cys203, was retained in 4/4 bacterial, 4/4 archaeal and 11/13 eukaryotic proteomes, with an S{gamma}-S{gamma} separation of 6.40 {+/-} 0.12 [A] across 19 species. SulfurScan predicts structural capacity rather than chemical occupancy. These results nevertheless reveal a non-random, evolutionarily organised capacity for intramolecular polysulfide formation and nominate exact sites for experimental validation.

</details>

### [Cooperative conformational changes during catalysis enable ultrasensitive regulation of human CTPS1 filaments](https://www.biorxiv.org/content/10.64898/2026.12.01.770557v1)
*Lynch, E. M.; Kollman, J. M.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.01.770557 v1 · relevance 0.06

- **In one sentence**: Cryo-EM mapping of human CTPS1 filaments during catalysis reveals rare conformational states and how CTP-driven inhibition propagates cooperatively along filaments to produce an ultrasensitive switch, compared with the CTPS2 isoform.
- **In plain words**: This paper studies CTP synthase, an enzyme that makes CTP, a building block of RNA and DNA. Many such enzymes link up into long chains called filaments, and the authors looked at human CTPS1 chains while the enzyme was working. They found that when one enzyme unit changes shape to slow down, its neighbors tend to change shape too, so the off-switch spreads along the chain.
- **Why it matters**: The work explains how linking enzymes into filaments can make their on-off control sharper, which may matter for drugs targeting CTPS1, a target in lymphocyte proliferation and some cancers. The text does not show clinical implications, so the link to therapy remains a possibility rather than a demonstrated result.
- **Background needed**: - Enzymes are protein catalysts; this one makes CTP, a nucleotide used to build RNA and DNA.
- Allostery: a molecule binding at one site changes activity at another site; here the product CTP inhibits the enzyme.
- Cooperativity: binding or shape change at one unit affects its neighbors.
- Ultrasensitivity: a small change in the signal (here CTP level) produces a sharp, switch-like change in activity.
- Filaments: enzymes stacked end to end into chains, which can be studied as a whole.
- Cryo-EM: an electron microscopy method that images molecules frozen in ice, used to capture different shapes.
- CTPS1 and CTPS2 are two human versions (isoforms) of the enzyme with different CTP sensitivity. · level: research-level

<details><summary>Original abstract</summary>

Many metabolic enzymes assemble into filaments that regulate activity, but how polymerization enhances allosteric control remains incompletely understood. CTP synthase (CTPS), which catalyzes the final step of pyrimidine synthesis and is inhibited by its product CTP, assembles into filaments with species-specific architecture and regulation. CTPS filaments are built from a functional homotetramer, itself a classic example of cooperative allostery. Here, we investigate filaments of human CTPS1, a therapeutic target essential for proliferation of lymphocytes and some cancers. We visualize the dynamics of CTPS1 filaments during catalysis by cryoEM, mapping conformational states of each protomer to track coordinated transitions among neighbors. This uncovers rare states, defining the structural basis for cooperative inhibition of tetramers by CTP. Inhibitory conformational changes further transmit along filaments, enabling ultrasensitive cooperative regulation by CTP. CTPS1 and the housekeeping isoform CTPS2 are inhibited at different CTP concentrations, but both have ultrasensitive responses, indicating a shared cooperative switching mechanism tuned to distinct CTP thresholds. Our approach provides a general strategy for identifying cooperative transitions in large allosteric assemblies, and the mechanism of CTPS1 ultrasensitivity provides a framework for understanding precise allosteric control of enzyme filaments that undergo conformational switching.

</details>

## Pharmacology and drug discovery

### [Biological sex and brain region influence the pharmacology of metabotropic glutamate receptor 5 negative allosteric modulators.](https://www.biorxiv.org/content/10.64898/2026.12.01.770642v1)
*Kos, J. A.; Langiu, M.; Hellyer, S. D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.01.770642 v1 · relevance 0.11

- **In one sentence**: In vitro study of whether biological sex and brain region alter how twelve mGlu5 negative allosteric modulators (NAMs) act on mouse cortical and hippocampal cultures, measured by calcium-mobilisation assays.
- **In plain words**: Drugs that dampen a brain signalling receptor called mGlu5 have been tested for conditions such as neurodegenerative and psychiatric disorders, but none have passed phase II clinical trials, partly because they often worked poorly. This study asked whether the sex of the animal changes how these drugs behave at the receptor. The researchers grew brain cells from male and female mouse embryos and measured how strongly each drug changed the receptor's response.
- **Why it matters**: The text reports that the drug basimglurant bound with higher affinity in male than female hippocampal cultures, and in hippocampal than cortical cultures, which suggests sex and brain region may need to be considered in drug design. This is a cell-culture study, so it does not show what happens in living people, and the text does not say how these differences would affect treatment outcomes.
- **Background needed**: - mGlu5 is a receptor on nerve cells that responds to the chemical glutamate, the brain's main excitatory messenger.
- A negative allosteric modulator (NAM) binds a different site on the receptor from the natural signal and reduces its activity.
- Calcium mobilisation assay: a lab method that uses the rise in calcium inside cells as a readout of receptor activity.
- Affinity: how tightly a drug binds its target; higher affinity means less drug is needed.
- Primary cultures: brain cells taken from embryos and grown in dishes.
- Oestrogen receptors: proteins that respond to the sex hormone oestrogen; the study tested whether they interact with mGlu5 function.
- Phase II trials: the middle stage of human drug testing. · level: research-level

<details><summary>Original abstract</summary>

Metabotropic glutamate receptor 5 (mGlu5) negative allosteric modulators (NAMs) are emerging therapeutics for various neurodegenerative and psychiatric disorders. While several chemically diverse mGlu5 NAMs have entered the developmental pipeline, none have progressed beyond phase II clinical trials due to translational issues, including poor efficacy. Biological sex is known to impact mGlu5 NAM efficacy in various rodent disease models, and modifies protein-protein and protein-lipid interactions underlying receptor function. However, whether biological sex influences mGlu5 NAM molecular pharmacology remains unknown. Here, we implemented a visual workflow to accurately assign sex of late-term gestational mice, and established sex-differentiated brain cultures amenable to medium throughput experimentation. Using Ca2+ mobilisation assays, we screened twelve structurally and functionally distinct mGlu5 NAMs in cortical cultures. A smaller subset of six prototypical and clinically relevant NAMs were further evaluated in hippocampal cultures. The mGlu5 surrogate agonist, quisqualate, evoked a comparable response in all culture types. Strikingly, pharmacology differed between sex and brain region for select allosteric ligands, most notably basimglurant, with higher affinity in male versus female hippocampal cultures, and hippocampal versus cortical cultures. Oestrogen receptor activation modulated the quisqualate maximal effect, albeit with equivalent effects between sexes, suggesting functional cross-talk between oestrogen receptors does not influence mGlu5 pharmacology. Overall, this study establishes a useful in vitro model to probe sex differences in receptor pharmacology, which may better inform rational drug discovery of precision medicines for both men and women.

</details>

## Computational and systems biology

### [Sparse Perturbation-guided Inference for Dynamic Reconstruction of Cyclic Regulatory Networks from Single-Cell Data](https://www.biorxiv.org/content/10.64898/2026.11.25.769320v1)
*Lu, H.; Zhou, X.; Li, H. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.11.25.769320 v1 · relevance 0.18

- **In one sentence**: SPIDER is a framework that reconstructs large cyclic gene regulatory networks from single-cell data by combining sparse perturbation experiments with regulatory structure learned from unperturbed cells, building local causal graphs that are merged into global networks.
- **In plain words**: Cells control their genes through networks in which genes switch each other on and off, sometimes in loops. Researchers can knock down individual genes to test cause and effect, but they can only do this for a small subset of genes. This paper describes a computational method, SPIDER, that uses the network structure seen in normal cells to work out causal links in local neighbourhoods and then stitches these pieces into a larger map.
- **Why it matters**: Feedback loops drive how cells change state, so better maps of them could matter for understanding disease and cell fate. The text reports improved reconstruction on synthetic and biological datasets and predictions of withheld perturbation responses, but the strength of these claims beyond the paper itself is not something this summary can assess.
- **Background needed**: - Gene regulatory network: a map of which genes influence which others.
- Single-cell data: measurements of gene activity in individual cells, often from many cells at once.
- Perturbation experiment: deliberately switching off or changing a gene and observing what else changes, providing evidence of cause and effect.
- Cyclic (feedback) network: a loop where gene A affects B, which affects A, so effects can circle back.
- Causal inference: estimating cause-and-effect links from data rather than mere correlation.
- Dynamical model: a mathematical model of how gene activity changes over time. · level: research-level

<details><summary>Original abstract</summary>

Perturbation experiments provide direct causal evidence for reconstructing gene regulatory networks from single-cell data, but their limited coverage typically spans only a fraction of the regulatory system, constraining large-scale cyclic network reconstruction. Here we develop SPIDER (Sparse Perturbation-guided Inference for Dynamic Reconstruction), a computational framework that addresses sparse global perturbation coverage through topology-guided local-to-global causal inference. SPIDER leverages regulatory structures learned from unperturbed cells to define locally identifiable causal spaces, where concentrated perturbation evidence supports reliable inference and complementary nonlinear and stochastic dynamical models resolve cyclic regulatory relationships. The resulting local causal graphs are progressively integrated into larger global regulatory networks. Across synthetic and diverse biological perturbation datasets, SPIDER improves cyclic network reconstruction, recovers regulatory architectures substantially beyond direct perturbation coverage, reveals disease- and context-specific feedback programs associated with cellular state transitions, and supports in silico prediction of withheld perturbation responses. SPIDER provides a general strategy for reconstructing large scale cyclic regulatory architectures from sparse perturbational evidence.

</details>

### [Towards automated development of computational biology methods](https://www.biorxiv.org/content/10.64898/2026.12.01.770660v1)
*Turcan, A.; Dorans, E.; Kwon, J. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.01.770660 v1 · relevance 0.13

- **In one sentence**: TusoAI is an agentic AI system that autonomously develops computational biology methods through joint code-and-data-space optimization, reporting gains across 14 problems in single-cell, spatial, protein, and genetics analysis.
- **In plain words**: Writing new software methods for analyzing biological data is slow and labor-intensive, requiring literature review, many experiments, and coding. This paper describes TusoAI, an AI agent that tries to automate that process by reading the literature, testing modeling and data-combining strategies, and writing the code itself. The authors report that it produced methods that beat published ones on 14 tasks, though these are the authors' own claims and are summarized in the text only.
- **Why it matters**: It points toward using AI agents to speed up scientific software development, which could matter for fast-changing data types. The reported gains are the authors' claims from their own benchmarks, so independent testing would be needed before weighing their size.
- **Background needed**: - Computational biology: using software and statistics to interpret biological data such as gene activity and genetic variants.
- Benchmark: a standard test dataset used to compare methods fairly.
- AI agent: a system that plans and runs multi-step tasks, such as writing and testing code, with a large language model (LLM).
- Single-cell and spatial genomics: measuring gene activity in individual cells, sometimes with their tissue location.
- Enhancer-gene linking: working out which regulatory DNA regions control which genes.
- Variant-effect prediction: estimating whether a DNA or protein change is harmful.
- AUROC: a score from 0 to 1 for how well a classifier separates two outcomes; higher is better.
- Zero-shot: making predictions without training on labeled examples for the specific task. · level: research-level

<details><summary>Original abstract</summary>

Computational method development is central to biological discovery, but struggles to keep pace with rapidly evolving and increasingly complex data types, as developing each new method requires extensive literature review, experimentation with diverse modeling and data integration strategies, and time-consuming software implementation. AI agents hold great promise for automating and accelerating method development, but existing approaches struggle to scale to large codebases and overlook substantial opportunities for integrating vast and diverse biological datasets. We introduce TusoAI, an agentic AI system that autonomously develops novel computational biology methods through a joint code-and-data-space optimization over repository scale codebases and dozens of auxiliary biological datasets. TusoAI emulates the research cycle by grounding the search space in scientific literature and iteratively experimenting with new modeling and data integration strategies while prioritizing efficiency and interpretability and requiring little in LLM API cost to run. We further integrate TusoAI's optimization strategy with the general-purpose biomedical AI agent Biomni to enable fully open-ended method development purely from natural language. We applied TusoAI to advance the state of the art across 14 problems in computational biology, spanning single-cell and spatial genomics, protein biology, and statistical and functional genetics. Across 9 single-cell and spatial genomics tasks with established benchmarks, TusoAI developed novel, domain-specific algorithms for just 10$ that achieve 4.3 - 40.6% improvements in predictive performance and 4.9 - 59.8x improvements in computational efficiency over the best published methods. In peptide-MHC interaction prediction, TusoAI substantially redesigns the machine learning model behind the leading method to improve cross-MHC-class prediction AUROC from 0.744 to 0.928. Applied to enhancer-gene linking,TusoAI parses dozens of functional genomics data sources to build a supervised framework with 23 new features that achieves up to 375.7% greater enrichment of distal enhancer-gene links compared to the next best methods. To enhance regulatory variant-effect prediction, TusoAI autonomously built a shared supervised framework on top of AlphaGenome integrating 42 complementary genomic features such as conservation and population-level information with cross-validation over thousands of candidate models to improve 14 separate prediction tasks by up to 45%. In missense variant-effect prediction, TusoAI develops a zero-shot, functionally informed method integrating 18 protein and genomic context priors to predict pathogenicity and functional fitness, outperforming on ClinVar and DMS benchmarks. Applied to unseen gene perturbation prediction, TusoAI develops a CPU-based machine learning framework integrating 9 carefully tuned gene embeddings with an ensemble of models each capturing perturbation-specific effects to achieve up to 32.17% higher performance across 27 distinct evaluation metrics. In summary, TusoAI represents a powerful and accessible foundation towards automating computational method development and accelerating biological discovery.

</details>

## Neuroscience

### [Goal-directed learning is hemispherically segregated in the dorsal striatum](https://www.biorxiv.org/content/10.64898/2026.11.30.770394v1)
*Hart, G.; Burton, T. J.; Nolan, C. R. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.30.770394 v1 · relevance 0.08

- **In one sentence**: In mice, direct-pathway projection neurons and dopamine inputs in the posterior dorsomedial striatum are needed to learn goal-directed action-outcome links for contralateral actions but not ipsilateral ones, and these contralateral associations in turn shape long-term changes in dopamine reward-prediction-error signals.
- **In plain words**: The brain's habit and reward-learning circuits are usually described as working on both sides at once, while the body's movements are strongly one-sided. This paper asks how learning about actions lines up with that one-sided control, and reports that in a deep brain region called the dorsal striatum, learning what an action leads to depends on one side's circuitry for actions on the opposite side of the body. It also reports that these learned links feed back to adjust the brain's dopamine teaching signals over the longer term.
- **Why it matters**: It challenges the common assumption that associative learning circuits are bilateral, and it proposes a two-way loop between dopamine signals and striatal learning. The text alone does not show how far these findings generalise beyond the specific task and mouse setup described, so the broader significance is still to be tested.
- **Background needed**: - Striatum: a large brain region that helps turn experience of rewards into learned actions.
- Dorsomedial striatum: the inner upper part of the striatum, linked to goal-directed (deliberate, outcome-based) behaviour.
- Direct-pathway neurons: one of two main output routes from the striatum, generally associated with promoting movement.
- Dopamine reward-prediction-error: a signal that tells the brain whether an outcome was better or worse than expected, used to update learning.
- Contralateral vs ipsilateral: actions on the opposite side of the body vs the same side.
- Goal-directed action-outcome learning: learning that a specific action produces a specific result, as opposed to automatic habits.
- The summary is based only on the abstract; methods and detailed results were not provided. · level: research-level

<details><summary>Original abstract</summary>

Associative learning circuits are generally assumed to be organised bilaterally, whereas sensory inputs and motor outputs are strongly lateralised. Therefore, how associative learning is aligned with this sensorimotor organisation remains unclear. Here, we show that direct-pathway projection neurons within the posterior dorsomedial striatum and their dopaminergic inputs are required to learn goal-directed action-outcome relationships for contralateral actions, but not for ipsilateral actions. We further show that contralateral action-outcome associations encoded by these neurons regulate the long-term adaptation of dopamine reward-prediction-error signals. Together, these findings point to a reciprocal interaction: action-related dopamine signals shape striatal plasticity for encoding contralateral action-outcome associations, while those associations, in turn, guide the long-term adjustment of dopamine learning signals across the brain. This reveals the sensorimotor-dependent hemispheric organisation of goal-directed learning in the striatum.

</details>

### [Propofol anesthesia reduces cortical communication complexity](https://www.biorxiv.org/content/10.64898/2026.11.30.770399v1)
*Sakelliadou, D. G.; Bardon, A. G.; Brincat, S. L. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.11.30.770399 v1 · relevance 0.07

- **In one sentence**: In non-human primates, propofol anesthesia strengthened interareal communication between neural populations while collapsing it onto fewer activity dimensions that were broadcast widely and modulated by delta-rhythm phase, according to measurements taken before, during, and after recovery.
- **In plain words**: Anesthesia is thought to switch off consciousness partly by disrupting how different parts of the brain talk to each other. This study recorded activity in monkeys' cortex before, during, and after propofol anesthesia to measure that talk directly. The authors report that communication between areas was actually stronger under anesthesia, but it used far fewer distinct patterns and was tied to slow brain waves.
- **Why it matters**: It challenges the simple idea that anesthesia just silences cortical communication, and it links population-level signals to the slow brain rhythms studied in earlier work. The text does not show how far these findings generalize to humans or to consciousness itself, so the link to anesthetic unconsciousness should be treated as a hypothesis the paper supports rather than settles.
- **Background needed**: - Cortex: the outer layer of the brain where most higher-level processing happens; it is organized into areas that pass signals to one another.
- Propofol: a common intravenous anesthetic drug used to induce unconsciousness.
- Neural population: a group of neurons whose combined activity is analyzed together, rather than one neuron at a time.
- Dimensions (activity patterns): distinct, independent ways a population's activity can vary; fewer dimensions means a simpler, more constrained signal.
- Interareal communication: signaling from one cortical area to another, often inferred from how activity in one area predicts activity in another.
- Delta rhythm: slow brain oscillation (roughly 1 to 4 cycles per second) that becomes prominent during deep sleep and anesthesia.
- Phase alignment: whether the peaks and troughs of two slow waves occur at the same times. · level: research-level

<details><summary>Original abstract</summary>

A prominent theory of how general anesthesia induces unconsciousness proposes that it disrupts normal cortical communication. However, most of the evidence thus far has come from studies of brain rhythm synchronization and comparisons of feedforward sensory signals at different levels of the cortical hierarchy. We directly quantified interareal communication between neuronal populations before, during, and after recovery from propofol anesthesia in non-human primates (NHPs). We found that anesthesia actually increased the strength of interareal communication, but dramatically reduced the complexity of the neural patterns mediating it. In the awake state, communication between each pair of areas was conveyed through multiple dimensions (distinct activity patterns), and each area multiplexed partially distinct activity patterns to interact with different communication partners. Under anesthesia, communication collapsed down toward a single dimension that was instead broadcast across all cortical areas. The remaining communication under anesthesia used largely distinct neural patterns from the awake state and, unlike the awake state, was strongly modulated by low-frequency delta rhythms: It was strongest when delta phase was aligned between a pair of areas. These results directly demonstrate the changes in neural population communication induced by anesthesia, and relate them to previous work at the level of brain rhythms.

</details>

## Genetics and genomics

### [An expansive graph-based pangenome of the fungal wheat pathogen Zymoseptoria tritici](https://www.biorxiv.org/content/10.64898/2026.11.27.769675v1)
*Badet, T.; Gning, O.; Croll, D.* · `genomics` · bioRxiv doi:10.64898/2026.11.27.769675 v1 · relevance 0.11

- **In one sentence**: A graph-based pangenome built from 27 chromosome-level assemblies of the wheat pathogen Zymoseptoria tritici, showing that about 60% of the graph is unique transposable element insertions and demonstrating genome-wide association mapping for fungicide resistance and host infection.
- **In plain words**: This paper is about a fungus that causes disease in wheat and how its genetic makeup varies between strains. The researchers combined full genome sequences from 27 fungal isolates collected around the world into a single "map" of possible genetic sequences. They report that this map is about six times larger than the single reference genome that has been used until now, and that most of the extra material comes from jumping DNA elements.
- **Why it matters**: Pathogens that adapt quickly, such as those resistant to fungicides, are hard to study when parts of their genomes are missing from a single reference sequence. The text says the graph approach allowed genetic association studies of traits such as fungicide resistance and infection, which could help link genes to traits, though the text gives no further detail on the strength of those results.
- **Background needed**: - Pangenome: the full set of genes and DNA sequences found across many individuals of one species, not just one reference genome.
- Presence-absence variation: some DNA segments are present in some strains and missing in others.
- Graph-based genome: instead of one linear sequence, a branching network that stores all variants seen across strains.
- Transposable elements: mobile DNA segments that can copy or move within a genome ("jumping genes").
- Genome-wide association study (GWAS): a statistical search for genetic variants linked to a trait, such as drug resistance.
- Zymoseptoria tritici: a fungus that causes leaf disease in wheat, a major crop.
- Fungicide: a chemical used to kill fungi on crops; resistance means the fungus survives it. · level: research-level

<details><summary>Original abstract</summary>

Rapid adaptation in microbial pathogens is often driven by expansive pangenomes, where large portions of the genome exhibit presence-absence variation. However, fully capturing this genetic diversity remains a major bottleneck in studying emerging pathogen traits. Here, we present a graph-based pangenome for Zymoseptoria tritici, a major fungal pathogen of wheat. We constructed the pangenome using chromosome-level assemblies of 27 globally sampled isolates, resulting in a sequence space of 237 Mb, nearly six times larger than the current reference genome. Remarkably, approximately 60% of the graph consists of unique transposable element insertions, underscoring their central role in genome evolution. We further demonstrate that this graph-based framework enables genome-wide association studies of key life-history traits, including fungicide resistance and host infection. This work introduces the first graph-based pangenome of a highly diverse fungal pathogen, providing a powerful resource for uncovering the genetic basis of adaptation.

</details>

### [Voxel-level contrastive embeddings reveal 276 loci across shared and region-specific subcortical genetic architectures](https://www.biorxiv.org/content/10.64898/2026.11.30.770290v1)
*Islam, S. M. S.; Zhao, X.; Xia, T. et al.* · `genetics` · bioRxiv doi:10.64898/2026.11.30.770290 v1 · relevance 0.11

- **In one sentence**: A 3D voxel-level contrastive deep-learning model yields 128-dimensional brain-region embeddings for 16 subcortical regions, and multivariate GWAS of these embeddings in UK Biobank participants identifies 276 aggregate loci, 44.6% of which replicate in an independent sample.
- **In plain words**: Researchers wanted to know which pieces of human DNA are linked to the shape and structure of deep brain regions, such as those involved in movement, memory and emotion. Instead of using a single size measurement per region, they used a machine-learning model to turn MRI brain scans into detailed numerical fingerprints of each region and then searched for genetic variants linked to those fingerprints. They report 276 genetic loci, with many shared across regions and many specific to one region.
- **Why it matters**: Most earlier genetic studies of brain structure used one number per region, so this approach may capture variation those studies missed. The finding that many loci do not overlap prior large volume and shape studies could help map new biology, though the text does not show what those loci do functionally, and the cell-type and gene results are only preliminary associations.
- **Background needed**: - GWAS (genome-wide association study): scans the genome for small DNA differences that occur more often in people with a given trait.
- Locus (plural loci): a specific region of the genome linked to a trait.
- Subcortical regions: deep brain structures such as the thalamus, hippocampus and basal ganglia.
- T1-weighted MRI: a standard brain scan type that shows tissue structure.
- Voxel: a small 3D cube of an image, analogous to a pixel.
- Contrastive learning: a training method where a model learns to give similar representations to similar inputs and different ones to dissimilar inputs.
- Embedding: a list of numbers that summarizes complex data, here a region's appearance.
- Multivariate GWAS: tests many correlated traits together rather than one at a time.
- Bonferroni correction: a strict statistical threshold that reduces false positives when many tests are run.
- Replication: testing whether a finding holds in a separate group of people.
- UK Biobank: a large research database of genetic and health data from UK volunteers. · level: research-level

<details><summary>Original abstract</summary>

Genome-wide association studies of subcortical brain morphology have largely relied on scalar or low-dimensional phenotypes, leaving within-region variation underexplored. We trained a 3D voxel-level contrastive model on T1-weighted brain MRI from 4,586 UK Biobank participants and mean-pooled 128-dimensional voxel embeddings within 16 regions to generate brain-region embeddings (BREs). Multivariate GWAS of regional BREs in 22,878 discovery participants identified 276 aggregate loci, of which 44.6% replicated at Bonferroni-corrected significance in 12,359 independent participants. In a genetically heterogeneous cohort outside the White British cluster (N = 6,470), allelic direction was concordant at 241 of 276 loci (87.3%). Overall, 176 loci (63.8%) did not overlap loci from a large subcortical-volume meta-analysis or a subcortical shape GWAS, and 135 (48.9%) were region-specific. Across regions, cell-type analyses showed positive structural-cell and negative neuronal-cell coefficients, while prioritized genes implicated morphogenetic pathways. These findings reveal region-specific and shared genetic architecture underlying subcortical brain morphology.

</details>

## Cell and molecular biology

### [Screening development-altering candidate effectors from a plant-parasitic cyst nematode](https://www.biorxiv.org/content/10.64898/2026.11.30.770189v1)
*Molloy, B.; Zhou, J.; Xia, C. et al.* · `molecular biology` · bioRxiv doi:10.64898/2026.11.30.770189 v1 · relevance 0.10

- **In one sentence**: A time-lapse screen of 74 gland-cell effector candidates from the beet cyst nematode, expressed in Arabidopsis and Nicotiana benthamiana, finds many that alter root growth, mostly inhibitory and root-specific, and groups them by growth signature.
- **In plain words**: Some tiny roundworms infect crop roots and reshape the plant so they can feed there. They do this by releasing proteins, called effectors, that change how the plant's cells behave. This study tested 74 candidate effectors from the beet cyst nematode by making plants that produce each one and filming their growth automatically over time.
- **Why it matters**: Few nematode effectors that drive the changes needed to build a feeding site are known, so this work widens the list of candidates for follow-up. Its main claim is that a growth-first screen can rank candidates for further study; the text does not show that any single candidate's mechanism or crop-protection value has been established.
- **Background needed**: - Cyst nematodes are microscopic worms that parasitise plant roots and are major crop pests.
- Effectors are proteins a parasite secretes into its host to manipulate it.
- Pharyngeal gland cells are the nematode's secretory cells that produce effectors.
- A feeding site is a specialised plant structure, built from host root cells, that supplies the nematode with food.
- Overexpression means making a plant produce a protein at higher than normal levels, to see what it does.
- Arabidopsis thaliana is a small model plant; Nicotiana benthamiana is a relative of tobacco often used for quick immunity tests.
- Clustering groups items by similarity in measured features, here growth parameters. · level: research-level

<details><summary>Original abstract</summary>

Upon infection, plant-parasitic nematodes secrete a mixture of proteins termed effectors from two sets of pharyngeal gland cells into host root tissue. This triggers dramatic changes in host biology, including immune suppression and the formation of a specialised, plant-derived feeding site from which the nematode acquires nutrition. Despite the centrality of feeding-site formation to nematode parasitism, few effectors that mediate the underlying changes in host cell or developmental biology are known. Here we screened 74 gland-cell-expressed candidate effectors from the beet cyst nematode, Heterodera schachtii, for development-altering functions in the host plant Arabidopsis thaliana. Automated time-lapse imaging of effector overexpression lines revealed a large number of candidates with evidence of altered growth trajectories. These effects were almost exclusively inhibitory and predominantly specific to the roots. By contrast, only two candidates showed evidence of modulating immunity when screened in Nicotiana benthamiana. Clustering of eight growth parameters extracted from mean growth trajectories for each line resolved groups of effectors with distinct, often tissue specific, signatures, suggesting that diverse effectors can converge on a small number of growth outcomes. These results establish a phenotype-first route to screen and prioritise candidate effectors for further mechanistic characterisation, and substantially expand the known repertoire of candidate development-altering effectors in a major crop pest.

</details>

### [Rivenprost, a Selective EP4 Receptor Agonist, Promotes Osteogenic Differentiation of Human Dental Pulp Stem Cells: Influence of a Collagen Membrane](https://www.biorxiv.org/content/10.64898/2026.11.29.770047v1)
*Bastidas-Gomez, M.-C.; Bendahan, Z. C.; Escobar, L. M. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.11.29.770047 v1 · relevance 0.10

- **In one sentence**: In vitro study testing whether the selective prostaglandin EP4 agonist Rivenprost (ONO-4819) drives osteoblastic differentiation of human dental pulp stem cells in monolayer and on a porcine pericardium collagen membrane, compared with PGE2.
- **In plain words**: This is a laboratory study on stem cells taken from human teeth, asking whether a drug that switches on one specific signalling receptor (EP4) can push them to become bone-forming cells. The researchers compared a selective EP4 drug, Rivenprost, with the natural signalling molecule PGE2, both alone and on a collagen membrane of the kind used in dental procedures. They tracked cell numbers, bone-related markers, mineral deposits and cell shape over 3 and 7 days.
- **Why it matters**: Bone repair in dentistry and orthopaedics is a practical goal, and the paper reports that Rivenprost increased bone-related gene and protein markers more than PGE2 at concentrations as low as 1 nM in these cells. These are early cell-culture results only; the text does not show any effect in animals or patients, and mineralization was described as comparable to PGE2, so the clinical value is uncertain.
- **Background needed**: - Stem cells from dental pulp (the soft tissue inside teeth) can develop into bone-forming cells (osteoblasts) under the right signals.
- Prostaglandin E2 (PGE2) is a natural signalling molecule that acts on several receptors; EP4 is one of them, and selectively activating it is considered bone-building (anabolic).
- Rivenprost (ONO-4819) is a drug that selectively activates EP4.
- Markers used: RUNX2, osterix and osteocalcin are genes that control bone formation; alkaline phosphatase (ALP) is an early enzyme of bone-forming cells; alizarin red and von Kossa stain calcium mineral.
- CC50 is the concentration that kills half the cells, used here as a safety ceiling.
- Monolayer means cells grown flat on a plastic dish; SEM is electron microscopy for surface shape.
- In-vitro results in cultured cells do not establish effects in living bone. · level: research-level

<details><summary>Original abstract</summary>

Introduction: Selective activation of the prostaglandin E2 (PGE2) receptor EP4 is anabolic in bone, but its effect on human dental pulp stem cells (hDPSCs) is unknown. Objective: To evaluate the effect of the EP4 agonist Rivenprost (ONO-4819) on the proliferation and osteoblastic differentiation of hDPSCs cultured in monolayer and on a collagen membrane, compared with PGE2. Methodology: hDPSCs were isolated from premolars and characterized by flow cytometry, and the 50% cytotoxic concentration (CC50) of each compound was determined. Cells were treated with Rivenprost or PGE2 (1 M and 1 nM) for 3 and 7 days in monolayer and on a porcine pericardium collagen membrane; osteoinduction medium (OIM) was the positive control. Proliferation, alkaline phosphatase (ALP) activity, mineralization (alizarin red, von Kossa), gene expression of RUNX2, osteocalcin (OCN), osterix (OSX), osteopontin and type I collagen (RT-qPCR), RUNX2, OCN, OSX and IBSP protein (immunofluorescence, Western blot) and cell morphology on the membrane (scanning electron microscopy, SEM) were evaluated. Results: The CC50 was 1.6 mM for PGE2 and 25 M for Rivenprost. In monolayer, both compounds transiently increased cell number on day 3. Rivenprost increased ALP activity on day 3, and all treatments increased alizarin red staining. On day 7 in monolayer, Rivenprost increased RUNX2 more than 150-fold and OCN about 200-fold, exceeding PGE2 and OIM, whereas OSX responded mainly to OIM. RUNX2 protein was more intense with Rivenprost. On SEM, Rivenprost-treated cells showed long dendrite-like filopodia, and cells treated with 1 nM PGE2 showed bleb-like surface protrusions. Conclusions: Rivenprost induced osteoblastic differentiation of hDPSCs more strongly than PGE2, increasing ALP activity and RUNX2 and OCN expression at concentrations as low as 1 nM, with comparable mineralization. The collagen membrane supported cell adhesion, where Rivenprost 1 nM produced the highest ALP activity and type I collagen expression.

</details>

## Immunology and microbiology

### [Rational design of a multi-antigen ChAdOx2 influenza A virus vaccine: co-expression of two neuraminidase proteins with matrix protein 1 elicits cellular and humoral immunity in mice.](https://www.biorxiv.org/content/10.64898/2026.11.27.769651v1)
*Hlavac, M.; Dema, B.; Ulaszewska, M. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.27.769651 v1 · relevance 0.13

- **In one sentence**: A mouse study of a single-dose chimpanzee-adenovirus-vectored influenza vaccine that co-expresses the M1 protein and two neuraminidase subtypes (NA1 and NA2), comparing a single-cassette and a dual-cassette design.
- **In plain words**: Seasonal flu shots mainly target the virus's haemagglutinin protein, which changes often, so the vaccine has to be updated every year. This paper describes an attempt to build a vaccine that also carries parts of the virus that change less, specifically two forms of neuraminidase and a protein called M1, delivered by a harmless modified virus. In mice, a version that split the genetic instructions across two separate sites produced immune responses to M1 and NA2 that were comparable to or stronger than simpler two-part vaccines, with a weaker response to NA1.
- **Why it matters**: Vaccines aimed at conserved viral proteins could in principle offer protection that does not depend on matching each year's strain, which is the appeal here. The work is at an early stage: it is only in mice, measures immune responses rather than protection from infection, and its real test, a pig challenge study, is still to come.
- **Background needed**: - Influenza A virus has surface proteins: haemagglutinin (HA) and neuraminidase (NA). HA changes quickly ("antigenic drift"), so seasonal vaccines are reformulated yearly.
- M1 (matrix protein 1) and nucleoprotein (NP) are internal proteins that change much less between strains.
- Neuraminidase comes in subtypes (here NA1 and NA2); immunity to one may not fully cover the other.
- ChAdOx2 is a replication-deficient viral vector derived from a chimpanzee adenovirus. It delivers genes into cells so the body makes the target protein, without causing infection.
- "Tricistronic cassette" means three genes are read from one piece of genetic material; a "dual-cassette" design places genes at two separate sites in the vector.
- Immune readouts used: interferon-gamma ELISpot (counts T cells that react to a protein, a cellular response) and endpoint IgG ELISA (measures antibody levels, a humoral response).
- Mice are an early model; the authors plan a pig challenge study next. · level: research-level

<details><summary>Original abstract</summary>

Background: The protective immunity elicited by current seasonal influenza vaccines is directed principally against haemagglutinin, which undergoes frequent antigenic drift and necessitates annual review of vaccine composition. Adenoviral-vectored vaccines encoding neuraminidase and the conserved nucleoprotein (NP) and matrix protein 1 (M1) antigens have previously shown strong immunogenicity and protection in a porcine influenza model. Building on this, the present study aimed to design a trivalent vaccine co-expressing M1 together with two neuraminidase subtypes (NA1 and NA2) within the packaging constraints of a first-generation adenoviral vector. Methods: Bivalent and trivalent constructs were generated using a replication-deficient chimpanzee adenoviral vector backbone (ChAdOx2), encoding the M1 and two neuraminidases in either a single tricistronic cassette or across two independent genomic loci (dual-cassette design). Antigen expression was assessed by Western blot and densitometry in transduced cells. The lead trivalent construct was evaluated in BALB/c mice alongside two bivalent vaccines (encoding M1 and a single NA) and a negative control, using a single intramuscular dose. Antigen-specific cellular and humoral immunity was measured by interferon-gamma ELISpot and endpoint IgG ELISA four weeks post-immunisation. Results: The dual cassette trivalent vector provided improved M1 expression compared to the single-cassette trivalent design, while maintaining strong expression of both neuraminidases. In mice, the dual-cassette trivalent vaccine elicited NA2 and M1 responses comparable to or exceeding the corresponding bivalent vaccines in both cellular and humoral compartments, alongside detectable, albeit lowered, NA1-specific immunity. Conclusions: A single-dose trivalent adenoviral vaccine encoding two neuraminidase subtypes and M1 can be engineered through dual-locus antigen distribution and drives multi-antigen immunity in mice. The trivalent vaccine, alongside its bivalent comparators, will now be evaluated for immunogenicity and efficacy in a porcine influenza challenge model.

</details>

### [Age-associated remodelling of peripheral immune cell states and circulating inflammatory proteins in childhood.](https://www.biorxiv.org/content/10.64898/2026.11.29.770087v1)
*Du, M. R. M.; Gubbels, L.; Davies, K. et al.* · `immunology` · bioRxiv doi:10.64898/2026.11.29.770087 v1 · relevance 0.11

- **In one sentence**: Single-cell transcriptomics of blood immune cells from 60 children aged 1 to 16, combined with plasma proteomics, maps how interferon, proliferation, IL-2/STAT5 and tissue-remodelling signatures shift with age across childhood.
- **In plain words**: This study looks at how the immune system of healthy children changes as they grow from toddlers to teenagers. The researchers took blood samples from 60 children aged 1 to 16, measured gene activity in individual immune cells, and measured proteins circulating in the plasma. They report that with age, signals linked to interferon (an early-alarm chemical the body uses against viruses) fall, memory T cells become a larger share of immune cells, and some blood proteins linked to cell division and tissue remodelling decline.
- **Why it matters**: Children respond to infections and vaccines differently from adults, and a clearer map of normal immune development gives a reference point for studying disease in young people. The text is a descriptive study of healthy children, so it shows associations with age rather than cause, and how these patterns relate to actual disease risk is not addressed here.
- **Background needed**: - Peripheral blood mononuclear cells (PBMCs): white blood cells drawn from a blood sample, including T cells, B cells, natural killer cells and monocytes.
- Single-cell transcriptomics: measuring which genes are active in each individual cell, to sort cells into states and types.
- Plasma proteomics: measuring the proteins floating in the liquid part of blood.
- Interferons: signalling proteins released during viral infection that switch on antiviral defences.
- IL-2/STAT5: a cytokine signalling pathway that drives immune cell activation and growth.
- Memory T cells: immune cells that remember past encounters with pathogens.
- Cross-sectional association: age is correlated with these changes, which does not by itself prove age causes them. · level: research-level

<details><summary>Original abstract</summary>

Children differ from adults in their susceptibility to disease and their immune responses, yet age-associated changes in the healthy paediatric immune system remain incompletely characterised. Here, we used single cell transcriptomic profiling of peripheral blood mononuclear cells from 60 children aged 1-16 years and plasma proteomics to define how cellular and systemic immune states change across childhood. We found that age was associated with widespread transcriptional remodelling across immune populations, including downregulation of type I and type II interferon response signatures across multiple B cell, monocyte and T cell populations. In contrast, IL-2 STAT5 associated transcriptional programmes increased with age in B and conventional T cell populations, while cell cycle and proliferation associated signatures decreased in natural killer cells and effector T cell populations. These changes were accompanied by increasing memory T cell proportions and age-associated reductions in circulating proteins linked to interferon responses (CXCL9, LAMP3, CSF2RB, ITGB7, CD86) and cellular proliferation (TK1 and TYMS). Age was also associated with broader remodelling of cellular regulatory programmes, including post transcriptional regulation, metabolic processes and immune tissue interactions, alongside circulating protein changes associated with extracellular matrix regulation (MMP10, MMP12, MMP13). Together, these findings characterise childhood immune maturation as coordinated changes in immune cell composition and functional state, marked by a declining interferon-response signature, shifts in proliferative and cytokine signalling activity, and broader remodelling of immune-tissue regulatory programmes.

</details>

## Cancer biology

### [Driving Phenylalanine-to-Tyrosine Misincorporation Generates Neoantigens and Enhances Anti-Tumor Immunity](https://www.biorxiv.org/content/10.64898/2026.11.30.770249v1)
*Costiniti, V.; Korn, M.; Tran, W. C. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.30.770249 v1 · relevance 0.09

- **In one sentence**: The paper reports that raising tyrosine relative to phenylalanine in pancreatic tumors in mice causes mistranslation errors (Phe swapped for Tyr during protein synthesis), generating new tumor-specific peptides that may be targets for T cells, and that this combines with checkpoint blockade to reduce tumor burden.
- **In plain words**: Cancer cells sometimes make proteins with the wrong amino acid, which can create unusual fragments the immune system might recognize as foreign. This paper describes a way to increase these errors in pancreatic tumors by changing the balance of two amino acids, phenylalanine and tyrosine, using a drug already approved for another use (nitisinone). The authors report that this, combined with immune checkpoint blockade, reduced tumor burden in mice through stronger T-cell attack.</plain>
<parameter name="why">Pancreatic cancer is hard to treat with immunotherapy partly because it has few mutations to create targets, so a way to generate new targets from protein-making errors could be notable if it holds up. The text is a summary only, so the size and durability of the effect, and whether it applies to humans, cannot be judged from it.</why>
<parameter name="background">- Neoantigen: a protein fragment unique to cancer cells that immune T cells can recognize.
- Immune checkpoint blockade (ICB): drugs that release the brakes on T cells so they attack tumors.
- Mistranslation: an error in building a protein where the wrong amino acid is inserted at a position.
- Amino acids: the building blocks of proteins; phenylalanine (Phe) and tyrosine (Tyr) are similar, so cells can confuse them.
- Nitisinone: an approved drug that blocks an enzyme (HPD), which raises tyrosine levels in the body.
- Pancreatic ductal adenocarcinoma (PDAC): the most common form of pancreatic cancer, known for resisting immunotherapy.
- MHC and immunopeptides: molecules on cell surfaces that display protein fragments to T cells.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Neoantigen-based cancer immunotherapy is a promising approach that enables highly specific targeting of cancer cells through different biological tools and minimizing damage to healthy tissues. Despite this advantage, neoantigen therapies face significant challenges which can limit tumor immunogenicity, such as tumor heterogeneity, variable mutation rates, and immune evasion through loss or downregulation of antigen presentation. Pancreatic ductal adenocarcinoma (PDAC) is considered one of the most resistant tumors to immunotherapy in part due to its relatively low mutational burden, which results in poor neoantigen presentation and weak immune responses. However, several studies have demonstrated that PDAC patients with higher immunogenicity exhibit improved survival. In this work we show that systemic neoantigen production can be induced in PDAC and other cancers by leveraging the tumor microenvironment, specifically by tuning amino acid availability. By engineering new tools to monitor and target phenylalanine-to-tyrosine (FtY) substitutions in vitro and in vivo, we demonstrate that FtY mistranslational errors in PDAC can be modulated by altering the balance between phenylalanine (Phe) and tyrosine (Tyr). We demonstrated that FtY misincorporation reshapes the cancer cell proteome, generating new classes of targetable FtY neoantigens, including cell surface proteins (e.g. MHC) or immunopeptides. To induce FtY errors in PDAC tumors, mice were treated with nitisinone (an FDA approved HPD inhibitor) to increase Tyr levels. We found that Tyr elevation in vivo combined with immune checkpoint blockade (ICB), reduces tumor burden by enhanced T-cell cytotoxicity. Our findings reveal an anti-tumor therapeutic strategy that turns the translational error of FtY misincorporation into a targeted vulnerability.

</details>

### [Fusobacterium nucleatum-derived 2-hydroxybutyric acid drives metastasis in colorectal cancer](https://www.biorxiv.org/content/10.64898/2026.11.27.769625v1)
*Pianka, M.-L.; Zhang, X.; Chen, L.-S. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.11.27.769625 v1 · relevance 0.06

- **In one sentence**: In colorectal cancer, the gut bacterium Fusobacterium nucleatum appears to produce 2-hydroxybutyric acid, which activates the stress-response gene ATF3 in tumour cells and is linked to more liver metastasis in mouse models.
- **In plain words**: This study asks whether bacteria living in a colon tumour can change how cancer cells cope with stress and spread. The authors traced a small molecule, 2-hydroxybutyric acid, made by Fusobacterium nucleatum, that switches on a stress-response gene called ATF3 in cancer cells. In germ-free and bacteria-colonised mice, the bacterium and this molecule were associated with more tumour spread to the liver.
- **Why it matters**: It links a bacterial metabolite to a specific stress-response pathway and to metastasis, which may suggest new targets for colorectal cancer research. The text is an abstract only, so the strength of the evidence, the size of the effects and whether the findings apply to patients remain unclear.
- **Background needed**: - Colorectal cancer: cancer of the colon or rectum; metastasis means spread of tumour cells to other organs, here the liver.
- Fusobacterium nucleatum: a bacterium found in higher amounts in some colorectal tumours.
- Metabolite: a small molecule produced during chemical processing by cells or microbes.
- Nrf2 and ATF3: proteins that help cells respond to stress; the study looked at gene activity signatures linked to them.
- Germ-free mice: animals raised without any microbes, used to test the effect of adding a specific bacterium.
- Organoids: small lab-grown 3D clusters of cells that mimic patient tissue.
- Mitochondrial respiration: how cells use oxygen to produce energy. · level: research-level

<details><summary>Original abstract</summary>

Background and aims: Colorectal cancer (CRC) progression is shaped by inflammatory and metabolic stress responses, yet how metabolic products of CRC-associated bacteria modulate stress-adaptive programs in malignant cells remains incompletely understood. Given the roles of Nrf2 and ATF3 in tumor-cell adaptation to stress, we investigated whether Fusobacterium nucleatum (Fn) engages these stress responses through bacterial metabolic effectors and influences CRC progression. Methods: Human CRC transcriptomic and microbial data were analyzed for Nrf2- and ATF3-associated stress-response signatures. Fn-CRC cell co-culture, ATF3-guided activity-based fractionation, and untargeted metabolomics were used to identify bioactive bacterial metabolites. Metabolic and tumor-associated phenotypes were assessed in CRC cells, patient-derived organoids, and a germ-free and a gnotobiotic mouse model of liver metastasis. Results: Nrf2- and ATF3-associated stress-response signatures were increased in primary CRC compared with adjacent tissue and showed positive associations with Fusobacterium abundance within primary tumors. Activity-guided metabolite discovery revealed 2-hydroxybutyric (2-HB) acid as a candidate Fn-derived metabolite that induced ATF3 expression in CRC cells. Threonine supplementation increased 2-HB abundance and ATF3-inducing activity of Fn-conditioned medium. 2-HB enhanced mitochondrial respiration and tumor-cell migration. In germfree and gnotobiotic mice, Fn colonization and 2-HB administration increased hepatic metastatic burden after splenic tumor cell injections. Fn colonization was accompanied by increased 2-HB abundance in intestinal samples and plasma. 2-HB induced ATF3 expression in patient-derived CRC organoids, but not in non-malignant colonic cell models. Discussion: In this study we identified 2-HB as a Fn-associated metabolic effector that engages tumor-cell stress responses and promotes phenotypes associated with CRC progression, linking bacterial metabolism to malignant-cell adaptation and metastatic outgrowth. Keywords: microbial metabolism; ATF3; tumor-microbiota interactions; stress response

</details>

## Ecology and evolution

### [Darwinian evolution of an RNA replicator in membraneless compartments](https://www.biorxiv.org/content/10.64898/2026.12.01.770522v1)
*Waritani, S.; Ichihashi, N.; Mizuuchi, R.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.01.770522 v1 · relevance 0.12

- **In one sentence**: Experiments show a self-copying RNA genome encoding its own replicase can undergo long-term Darwinian evolution inside membraneless liquid-liquid phase-separated droplets, with parasitic RNA variants and droplet size shaping how long replication and adaptation persist.
- **In plain words**: Early life probably needed molecules that could copy themselves and change over time, but "cheater" copies that exploit the group's shared work could wreck that process. This paper asks whether simple droplets with no membrane, a possible stand-in for early protocells, could keep such self-copying RNA evolving. The authors report that suppressing short parasitic RNAs extended replication for 86 generations, and that shrinking droplet size let evolution continue for more than 250 generations.
- **Why it matters**: It offers experimental support for the idea that membraneless droplets could have served as early compartments that protect genetic identity, a question about how life's first evolving systems may have been organized. The text alone does not show how general the result is beyond this specific RNA system.
- **Background needed**: - RNA: a chain-like molecule related to DNA that can carry genetic information and, in some forms, copy itself.
- Replicase: an enzyme (here encoded by the RNA itself) that copies RNA.
- Parasitic RNA: a short or altered RNA that is copied using others' machinery without contributing useful functions, and can spread at the group's expense.
- Liquid-liquid phase separation: a process where molecules separate into droplet-like blobs without a membrane, similar to oil forming droplets in water.
- Compartment: a bounded local space that keeps a replicator's copies together, so benefits and cheaters are not shared freely.
- Generation and Darwinian evolution: repeated rounds of copying, with variants that copy better becoming more common over time. · level: research-level

<details><summary>Original abstract</summary>

Sustained evolution of genetic replicators was likely critical to the emergence of life but vulnerable to parasitic replicators that exploit cooperative functions. Compartmentalization can limit parasite amplification by segregating individual replicators, yet primitive cell-like compartments may have been membraneless and thus prone to coalescence and molecular exchange, compromising their genetic identity. Here, we demonstrate long-term Darwinian evolution of a genomic RNA replicator encoding a replicase within liquid-liquid phase-separated droplets. Suppressing short parasitic RNAs prolonged replication for 86 generations, but genomic RNA variants with parasitic phenotypes eventually destabilized the population. Reducing droplet size overcame this instability by strengthening selection for independently replicating genomic RNA, enabling sustained replication and adaptive evolution for more than 250 generations. Our findings highlight the capacity of membraneless compartments to support Darwinian evolution of genetic replicators, underscoring their potential as protocellular structures before the evolution of complex cells.

</details>

### [Revisiting phylogenetic relationships of Pycnodontiformes (Actinopterygii): New insights from Bayesian inference](https://www.biorxiv.org/content/10.64898/2026.11.30.770182v1)
*Costa, V. P. G.; Rieger, H. L.; Aureliano, T. et al.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.11.30.770182 v1 · relevance 0.11

- **In one sentence**: A Bayesian reanalysis of a 107-character morphological dataset for 42 pycnodontiform fish, with partitioned and unpartitioned models, revised hypochordal and caudal-fin ray characters, and divergence-time and rate estimates.
- **In plain words**: This paper looks at pycnodontiforms, an extinct group of ray-finned fish that lived in seas, brackish water and rivers from the Late Triassic to the Eocene. The authors re-scored a large set of body-shape features across 42 species and re-ran the family tree using Bayesian statistics, a probability-based method that differs from the older parsimony (fewest-changes) approach used in most earlier studies. The results give a fairly consistent tree, with some groups well supported and others still unclear.
- **Why it matters**: Fish family trees for this group have been disputed for a long time, so a different method and revised characters can change which relationships look solid. The authors also suggest the group may have originated near the Permian-Triassic boundary, earlier than its oldest clear fossils, which would matter for how the group's history is dated; the rate estimates hint at bursts of change, but the authors say links to environmental change are untested.
- **Background needed**: - Pycnodontiformes: extinct bony fish with deep, flattened bodies and crushing teeth, known mostly from fossils.
- Phylogeny: a branching family tree showing which species are most closely related, inferred from shared features.
- Morphological character matrix: a table of anatomical traits scored for each species; the basis for the tree.
- Parsimony vs. Bayesian inference: parsimony picks the tree needing the fewest trait changes; Bayesian methods estimate how probable each tree is under a statistical model.
- Partitioned analysis: splitting the traits into anatomical groups, each modelled separately.
- Clade and sister group: a clade is a group descended from one common ancestor; a sister group is the closest relative of another group.
- Paraphyletic: a grouping that leaves out some descendants of the common ancestor.
- Divergence-time estimation: using fossil dates and models to estimate when lineages split, including before the first fossils appear. · level: research-level

<details><summary>Original abstract</summary>

Pycnodontiformes were a widespread group of actinopterygians that inhabited marine, brackish, and freshwater environments from the upper Triassic to the Eocene. Despite their extensive evolutionary history, their phylogenetic relationships remain contentious, partly due to preservational limitations and uncertainties in morphological character coding. Additionally, most previous phylogenetic analyses have relied on parsimony-based approaches. Here, reassess a morphological dataset comprising 107 characters and 42 taxa, including revised characters of the hypochordal elements and principal caudal-fin rays, and carry out Bayesian phylogenetic analyses under unpartitioned and anatomically-partitioned schemes. We also estimate divergence times and evolutionary rates. Phylogenetic analysis recovered broadly congruent topologies, with strong support for Mesturidae, Brembodontidae, and Pycnodontidae, although several relationships within the latter remain poorly resolved. Notably, the traditional tribe Pycnodontini was not recovered, with Pycnodus apodus instead placed as the sister to the subfamily Nursallinae. Palaeobalistum orbiculatum was recovered as sister to this clade, while Tepexichthys aranguthyorum was placed within Proscinetinae. The genus Turbomesodon was recovered as paraphyletic, and Micropycnodon kansasensis fell outside Mesturidae. Divergence-time estimates suggest that the evolutionary history of Pycnodontiformes may extend back to the Permian-Triassic boundary, preceding their earliest unequivocal fossil occurrences. The heterogeneous rates of morphological evolution recovered across the phylogeny also suggest possible episodes of accelerated morphological change, although their association with environmental transformations remains to be tested. Our findings refine current hypotheses of Pycnodontiformes relationships and underscore the need of morphological character reassessment and alternative phylogenetic approaches for understanding the evolutionary history of the group.

</details>

## Plant biology

### [Enterobacter sp. SA187 induces early flowering time on Arabidopsis thaliana under low nitrate conditions](https://www.biorxiv.org/content/10.64898/2026.11.30.769692v1)
*Decouard, B.; Ilyas, A.; Mauve, C. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.30.769692 v1 · relevance 0.09

- **In one sentence**: In Arabidopsis grown under low nitrate, the root-associated bacterium Enterobacter sp. SA187 was linked by multi-omics profiling to flowering-related genes and metabolites, and it accelerated bolting in wild-type and ethylene-insensitive ein2-1 plants.
- **In plain words**: Plants need nitrogen to grow, and this study asks whether a helpful soil bacterium can change when a plant flowers when nitrogen is scarce. The researchers compared bacteria-treated and untreated small plant model plants (Arabidopsis) by measuring both their chemicals and their gene activity. Bacteria-treated plants flowered earlier, grew taller stems, and produced more flowers and seed pods under low nitrate.
- **Why it matters**: It offers a possible way to read plant-microbe partnerships through a set of molecular markers, which could matter for crops grown with less nitrogen fertilizer. The text does not show that these findings carry over to crops or field conditions, and the mechanism is not established.
- **Background needed**: - Nitrogen (here, nitrate) is a key nutrient; shortage changes growth and timing of flowering.
- Arabidopsis thaliana is a small, widely used model plant in lab research.
- "Bolting" means the rapid stem elongation that precedes flowering; it is used here as a measure of flowering time.
- Ethylene is a plant hormone; ein2-1 is a mutant that cannot respond to it. Testing it helps show whether the effect needs ethylene signalling.
- Multi-omics means combining large-scale measurements of metabolites (chemicals) and transcripts (gene activity) to find patterns.
- Transcripts linked to flowering regulators (SEPALLATA3, FLP2, COL1) were associated with inoculation, but the text does not say these genes were shown to cause the effect. · level: intermediate

<details><summary>Original abstract</summary>

Nitrogen (N) availability is a major determinant of plant growth, metabolism, and developmental transitions, including flowering time. Beneficial plant-associated microorganisms have emerged as promising tools to improve plant adaptation to N limitation, yet the molecular mechanisms underlying these interactions remain incompletely understood. This study investigates how the beneficial bacterium Enterobacter sp. SA187 (SA187) influences flowering time in Arabidopsis thaliana under low N availability. Multi-omics integration of metabolomic and transcriptomic analyses identified molecular signatures that distinguish SA187-inoculated from mock-inoculated plants. Alongside enrichment of stress- and phytohormone-related pathways, flowering and reproductive development emerged as significantly enriched biological processes in shoots. Key flowering regulators such as SEPALLATA3, FLP2 and COL1 were among the transcripts associated with SA187 inoculation. Phenotypic analyses demonstrated that these molecular signatures were accompanied by accelerated flowering, increased stem elongation, and enhanced reproductive performance, including higher flower and silique production under low nitrate conditions. Bolting kinetics confirmed that SA187 significantly promoted the transition to flowering in both wild-type and the ethylene-insensitive ein2-1 mutant, suggesting that this developmental response is independent of ethylene signalling. Together, our results show that SA187 promotes coordinated metabolic and transcriptional reprogramming under low nitrate and identify flowering-associated molecular signatures linked to improved reproductive development. These findings provide new insights into how beneficial bacteria influence plant developmental strategies under nutrient limitation and highlight multi-omics integration as a powerful approach for identifying biomarkers associated with beneficial plant-microbe interactions.

</details>

### [Response of barley (Hordeum vulgare) leaves to vapour pressure deficit (VPD) involves rapid shifts in transcript pools](https://www.biorxiv.org/content/10.64898/2026.11.24.768816v1)
*Paul, M.; Tanskanen, J.; Kollist, H. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.11.24.768816 v1 · relevance 0.07

- **In one sentence**: In barley leaves, a sudden rise in vapour pressure deficit produced a fast, biphasic stomatal conductance response (an initial passive opening, then an active drop and partial recovery within about 40 minutes) alongside rapid, early shifts in leaf transcript abundance.
- **In plain words**: Plants lose water through tiny pores on their leaves, and how open those pores are depends partly on how dry the surrounding air is. This study asked how barley leaves react within minutes when the air suddenly becomes drier. The researchers measured how wide the pores were opening over time and sampled leaf RNA (the messages cells use to make proteins) at short intervals to see which genes changed their activity.</plain>
<parameter name="why">Understanding how crops respond within minutes to changing humidity may help identify genes linked to water-use efficiency and drought tolerance. The text only describes this as a possible route to genetic targets; it does not show that such targets have been found or tested in field conditions.
- **Background needed**: - Vapour pressure deficit (VPD): a measure of how strongly the air pulls water out of a leaf; higher VPD means drier air and faster water loss.
- Stomata: small pores on leaf surfaces that open and close; stomatal conductance (Gs) is a measure of how easily gases and water vapour pass through them.
- Hydropassive vs active response: an immediate physical change caused directly by the air's dryness, versus a slower response driven by the plant's own biology.
- Transcriptome / RNA-seq: a snapshot of which genes are being copied into RNA, showing which genes are switched up or down.
- Differentially expressed genes (DEGs): genes whose activity levels change significantly between conditions.
- Receptor-like kinases and calcineurin-binding proteins: signalling molecules that relay stress messages inside cells; ABCG transporters move substances across membranes.
- The text does not give sample sizes, statistics, or the number of genes affected, so the strength of the findings cannot be judged from it. · level: research-level

<details><summary>Original abstract</summary>

Barley (Hordeum vulgare L.) growth and productivity are sensitive to environmental fluctuations, such as changes in air humidity and the resulting vapour pressure deficit (VPD), which impact plant transpiration, stomatal conductance, and hence photosynthesis. We investigated the rapid stomatal and transcriptomic responses of barley to elevated VPD. Using a custom-built gas-exchange platform, stomatal conductance (Gs) was measured, and leaf RNA samples collected, at 10-minute intervals post-VPD increase. RNA-seq analysis was performed to assess changes in transcript abundance and affected pathways and networks. We found a hydropassive increase in Gs immediately following the VPD shift, followed by a sharp decline as an active response within 10 min, and a gradual recovery by 40 min, demonstrating rapid acclimation to VPD in barley. Rapid changes in transcript abundance for differentially expressed genes (DEGs) were seen, with sharp downregulation of some DEGs already 2 min after VPD increase. Key genes, including those encoding receptor-like kinases, an ABCG48 protein, and calcineurin-binding protein, were linked to rapid stress responses. These findings highlight adaptation to short-term VPD changes in barley through coordinated physiological and molecular mechanisms, providing insights into potential genetic targets for improving drought tolerance. This research contributes to strategies for enhancing water-use efficiency and resilience in barley under fluctuating environmental conditions.

</details>

## Bioengineering and synthetic biology

### [Generalizable biosensor design using multidrug regulators as versatile scaffolds](https://www.biorxiv.org/content/10.64898/2026.11.30.770293v1)
*Zhao, N. N.; Funk, J.; Gazizov, A. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.11.30.770293 v1 · relevance 0.15

- **In one sentence**: The paper characterizes two bacterial multidrug regulators, RamR and MtrR, as broadly binding, evolvable scaffolds for small-molecule biosensors, profiling responses to over 3,000 drugs and benchmarking computational prediction methods.
- **In plain words**: Biosensors are engineered proteins that switch on a measurable signal when they meet a specific small molecule, such as a drug. Building a new one usually takes long rounds of laboratory evolution, and each one is tailored to a single target. This paper studies two bacterial proteins that already bind many different drugs, and uses them as starting points that can be adjusted to detect a wider range of molecules, including specific mirror-image forms (enantiomers) of chiral drugs.
- **Why it matters**: The approach aims to cut the time and effort needed to make biosensors for new chemicals, which matters for drug screening and synthetic biology tools. The text reports a single evolution round producing improved sensors for many targets, but whether this generalizes beyond these two proteins and these compounds is not yet shown.
- **Background needed**: - Biosensor: a protein or cell system that produces a signal (often light or a fluorescent readout) when it binds a target molecule.
- Transcription regulator: a protein that binds DNA to switch genes on or off; here, binding a drug changes its grip on DNA.
- Multidrug regulator: a bacterial protein that naturally binds many structurally different compounds, which makes it a flexible starting point.
- Directed evolution: repeatedly mutating a protein and selecting variants with the desired behavior.
- Chiral molecule and enantiomer: molecules that exist as mirror-image pairs; enantioselective sensors respond to only one or to one form more strongly.
- Fingerprint and embedding: numerical encodings of a molecule's structure used by computer models to compare compounds.
- Co-folding: computational prediction of how a protein and a small molecule fold together. · level: research-level

<details><summary>Original abstract</summary>

Genetically encoded small-molecule biosensors underpin a wide range of synthetic biology applications. Their applications are limited by the time required for typical evolution campaigns and the lack of generalizability to other chemical targets. Here we characterize two bacterial multidrug regulators, RamR and MtrR, as broadly binding and evolvable biosensor scaffolds. We profiled their response to over 3,000 diverse pharmaceuticals, defining the chemical landscape accessible to each protein. Using this dataset, we benchmarked four classes of computational approaches for predicting compound response from chemical structure: structure-based co-folding, similarity in fingerprint and learned-embedding space, classical supervised learning, and a deep learning model. To map the mutational space available for engineering, we assessed over 10 binding-pocket variants for each regulator and identified the substitutions that disrupt DNA binding. A single round of evolution identified biosensors that improved in sensitivity and/or selectivity for 13 chiral drug targets from RamR, and 8 steroid targets and 1 chiral drug target from MtrR. From RamR, we identified enantioselective biosensors for both enantiomers of praziquantel, bupivacaine, ketamine, and vesamicol and enantioselective sensors for only one enantiomer of citalopram, omeprazole, and tomoxetine. From MtrR, improvements were concentrated in sensitivity towards steroids, with improved variants for formestane, androstenedione, exemestane, boldione, ethinyl estradiol, 16-epiestriol, estradiol, estriol, and an enantioselective biosensor for R-Bay-K-8644. Our methods present RamR and MtrR as two complementary scaffolds for biosensor engineering and establish a route towards a broader panel of promiscuous, highly evolvable scaffolds for chemical-agnostic biosensor design.

</details>

### [Zero-shot methionine removal enables protein expression in compact, tunable polycistronic circuits](https://www.biorxiv.org/content/10.64898/2026.12.01.767726v1)
*Dev, I.; Phung, N.-A.; Ibrahim, N. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.01.767726 v1 · relevance 0.11

- **In one sentence**: A computational pipeline using protein language models and structure-based methods predicts methionine-to-other substitutions that keep proteins active, enabling compact multi-gene expression circuits in mammalian cells via leaky ribosomal scanning.
- **In plain words**: Cells often read a gene's message and start building a protein at the first start signal, so genes placed together on one message need internal "start" amino acids (methionines) removed to work properly. This paper describes a computer method that suggests which methionines can be swapped for other amino acids without breaking the protein, avoiding slow lab screening of many mutant versions. The authors used it to make working versions of a luciferase enzyme and five gas-vesicle proteins, and used them to build gene circuits that produced gas vesicles with about ten times the acoustic contrast of previously reported systems.</plain>
<parameter name="why">Being able to edit proteins to remove problem amino acids without trial-and-error could make it easier to pack several genes into one compact unit for mammalian synthetic biology. The text reports the order-of-magnitude gain in acoustic contrast for gas vesicles, but it does not say how this would transfer to other proteins or applications.
- **Background needed**: - Ribosome: the cell's machinery that reads messenger RNA and builds proteins.
- Ribosomal scanning: the ribosome starts at the first start signal it finds; "leaky" scanning means some ribosomes skip it and start at later ones, letting one message make several proteins.
- Polycistronic circuit: a single genetic unit carrying several genes that are expressed together.
- Methionine: an amino acid that serves as the standard protein start signal; internal copies can cause unwanted extra starts.
- Protein language model: a machine-learning model trained on protein sequences that scores how plausible a sequence change is, without task-specific training ("zero-shot").
- Gas vesicles: gas-filled protein shells that make cells visible to ultrasound; acoustic contrast is how strongly they show up in ultrasound imaging.
- Renilla luciferase: a light-producing enzyme often used as a reporter of gene activity. · level: research-level

<details><summary>Original abstract</summary>

Leaky ribosomal scanning (LRS) offers a tunable and compact framework for expressing multi-gene constructs in mammalian cells. Yet the modularity of genetic parts in LRS-based circuits is severely limited for proteins containing internal methionines. Removing such methionines typically requires time-consuming and costly screening of mutant libraries. Here, we introduce a computational pipeline for zero-shot methionine removal and demonstrate its ability to generate methionine-free proteins for tunable polycistronic expression. We implement and compare the effectiveness of several protein language models and structure-based methods to predict successful substitutions and then use our pipeline to generate active methionine-free mutants of Renilla Luciferase and five proteins required for the assembly of gas vesicles. We then use these methionine-less genetic parts to compose LRS-based polycistronic circuits for the expression of gas vesicles, achieving an order of magnitude improvement in acoustic contrast compared to previously reported systems. Our zero-shot mutagenesis pipeline facilitates the implementation of more complex synthetic biology in mammalian cells and provides a broader framework for replacing genetically or chemically undesirable amino acids in proteins while preserving their function.

</details>

## Mathematical biology (arXiv)

### [A Compact Rooted-Tree ILP Formulation for the Balanced Minimum Evolution Problem](https://arxiv.org/abs/2612.04269)
*Brandon Leahy, Pavel Skums* · `q-bio.PE` · arXiv:2612.04269v1 · relevance 0.10

- **In one sentence**: The paper gives a compact integer linear programming formulation for exact Balanced Minimum Evolution tree inference, using a rooted binary path encoding with attachment depths that needs O(n^2 L) variables instead of O(n^3).
- **In plain words**: The paper is about reconstructing evolutionary family trees from measured differences between species, a problem where finding the best tree exactly is very hard for computers. The authors write the search as a mathematical optimisation model, with a more economical way of describing each species' position in a tree rooted at a single ancestor. The text reports that this model is competitive on small datasets and gives increasingly strong solutions compared with an existing model as the number of species grows.
- **Why it matters**: Exact methods for phylogenetic trees are useful benchmarks for heuristic tree-building software, so a smaller model that scales better could matter for that work. The text does not show how far the gains extend beyond the tested datasets, so its practical reach is uncertain.
- **Background needed**: - Phylogenetic tree: a branching diagram showing how species or sequences are related by descent.
- Minimum Evolution criterion: a scoring rule that prefers the tree whose total branch lengths, estimated from pairwise distances, is smallest.
- Balanced variant: a version of that score with weights that make the estimates more reliable.
- NP-hard: a class of problems for which no fast exact algorithm is known, so exact solving becomes very costly as inputs grow.
- Integer linear programming (ILP): writing a problem as linear equations and inequalities over whole-number variables, then using a solver to find the optimum.
- Rooted vs unrooted tree: a rooted tree has a designated ancestor at the top; an unrooted tree only shows relationships without a direction of descent.
- Variables and scaling: the number of unknowns a model must track; fewer unknowns usually means a smaller, faster-to-solve model. · level: research-level

<details><summary>Original abstract</summary>

Balanced Minimum Evolution (BME) is a distance-based criterion for phylogenetic tree reconstruction whose exact optimization is NP-hard and computationally challenging. We introduce an integer linear programming formulation based on a binary encoding of rooted phylogenetic trees. Each taxon is represented by a root-to-leaf binary path and an attachment depth, allowing distances between pairs of leaves to be expressed in terms of their depths and those of their most recent common ancestors. Although the constraints are defined for rooted trees, the objective function represents the BME objective value of the corresponding unrooted tree. The resulting model uses $\mathcal{O}(n^2L)$ variables for a prescribed maximum depth $L$, where $n$ is the number of taxa, and therefore requires $\mathcal{O}(n^2\log n)$ variables when $L=\mathcal{O}(\log n)$. This improves upon a previous unrooted formulation requiring $\mathcal{O}(n^3)$ variables regardless of tree depth. Computational experiments on noisy additive, Euclidean, and biological data show that the proposed formulation is competitive on smaller instances and provides increasingly strong solutions relative to the existing formulation as the number of taxa grows. These results support rooted binary encoding as a compact and effective framework for exact Balanced Minimum Evolution optimization.

</details>

### [Initial Controlled Studies of Weight Space Programming in Biological Foundation Models](https://arxiv.org/abs/2612.02470)
*Daanish Qureshi, Aakash Patel, Syed Asad Rizvi et al.* · `q-bio.GN` · arXiv:2612.02470v1 · relevance 0.06

- **In one sentence**: A small initial study tests whether a large language model can directly write edits to the weights of a single-cell transcriptomic foundation model (Cell2Sentence, 14M parameters) so that it recognizes cell types held out of fine-tuning, and compares those edits to a simple marker-gene-list baseline.
- **In plain words**: Researchers asked a language model to change the internal numbers (weights) of a small biology model that reads gene activity in cells, aiming to make it recognize cell types it had never been trained to label. The edits did help compared with no edits at all, but a simple list of marker genes written by the same language model did better at finding those cells. The authors present this as a first demonstration rather than a finished method.
- **Why it matters**: It is a early test of whether language models could steer or reprogram other AI models by editing their internals without gradient training, which could matter for controllable biological models. The paper's own results show the edits did not beat a simple baseline, so its practical value is currently unproven.
- **Background needed**: - Foundation model: a large AI model trained on broad data that can be adapted to specific tasks.
- Weights: the adjustable numbers inside a neural network that determine its behavior.
- Gradient descent / fine-tuning: the standard way of training a network by repeatedly nudging its weights using error signals.
- Transcriptomics: measuring which genes are active in cells; single-cell versions profile individual cells.
- Cell2Sentence (C2S): a method that turns cell gene-expression profiles into text so language models can process them.
- Recall: the fraction of true cells of a given type that the model correctly identifies.
- Zero-shot: performing a task the model was not explicitly trained on.
- Marker genes: specific genes known to be active in a given cell type, used as a classic identification rule.
- Held-out labels: cell types withheld from training so performance on them is tested fairly. · level: research-level

<details><summary>Original abstract</summary>

Weight-space programming asks a large language model (LLM) to change a network by writing its weights, with no gradients or training. Unlike traditional weight updates through optimizers and stochastic gradient descent, weight-space programming provides the potential to make directed edits to neural network weights that achieve targeted objectives such as improved performance or steerable generation. Biological domains such as transcriptomics are prime examples of where controllable generation can benefit model behavior and performance, controlling class predictions or improving performance by editing weight dependence on certain inputs. In this work, we conduct an initial study of the ability of the LLM GPT-6 Astra to perform weight-space edits on transcriptomic foundation models, specifically Cell2Sentence (C2S). Natural killer (NK), B and dendritic cells were held out of the fine-tuning of a small 14M C2S model, whose base model had seen their expression but never their names, and in this model GPT-6 Astra was able to change 256 to 768 weights, which raised recall on those unseen labels from 0 before the edit to a median over 3 sessions of 0.787 for NK cells (range 0.043 to 0.931), 0.336 for B cells (0.076 to 0.393) and 0.495 for dendritic cells (0.248 to 0.581). A marker gene list written by the same LLM, with no model at all, recovers more of these cells than the edits do: set to give the label to as many other cells as each edit did, its median recall is 0.967 for NK, 0.927 for B and 0.866 for dendritic. These results represent an initial demonstration of zero-shot behavior induced in biological foundation models through weight-space editing, and raise an interesting direction of language-guided weight-space editing for targeted behaviors, while showing that in these tests the edits did not exceed a simple marker-list baseline.

</details>

## Epidemiology

### [Trends and Variations in Prescribing FDA-approved Medications for Alzheimer's Disease: A Multi-Source Cohort Study from 2015-2025](https://www.medrxiv.org/content/10.64898/2026.12.01.26369402v1)
*Meng, W.; Song, W.; Wang, C. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.01.26369402 v1 · relevance 0.09

- **In one sentence**: A retrospective cohort study using electronic health records from two US data sources (OneFlorida+ and Mass General Brigham, 2015–2025) that uses Joinpoint and interrupted time-series analyses to track monthly prescribing of FDA-approved Alzheimer's medications and variation across age, sex, and race.
- **In plain words**: This study looks at how doctors have prescribed medicines for Alzheimer's disease over about ten years, from 2015 to 2025. It used patient records from two health systems in Florida and Massachusetts, covering people aged 45 and older with an Alzheimer's diagnosis. The researchers found that prescribing rose after two points in time, and that newer drugs that slow the disease rose after Medicare began covering lecanemab, while older symptom-easing drugs changed differently in each system.
- **Why it matters**: It shows how quickly newer disease-modifying treatments are being adopted in routine care and where prescribing differs by age, sex, and race. The text does not show what causes these differences, so its value lies mainly in monitoring and prompting questions about equitable access.
- **Background needed**: - Alzheimer's disease is a progressive brain disorder that causes memory loss and confusion.
- Older symptom drugs (cholinesterase inhibitors and memantine) aim to ease symptoms rather than change the disease course.
- Disease-modifying therapies (DMTs) are newer drugs intended to slow the underlying disease; lecanemab is one example named in the text.
- Medicare coverage decisions can strongly affect how widely expensive drugs are used.
- Electronic health records are routine clinical records from hospitals and clinics, used here for population-level analysis.
- Joinpoint regression finds points where a trend changes; interrupted time-series analysis checks whether a trend shifts after an event.
- "Monthly percentage change" (MPC) is the average month-to-month rate of change in prescribing.
- The study is observational, so it shows associations and timing, not cause. · level: intermediate

<details><summary>Original abstract</summary>

Background The therapeutic landscape for Alzheimer's disease (AD) has evolved with the introduction of disease-modifying therapies (DMTs). However, longitudinal population-level evidence characterizing prescribing trends across both established symptomatic and emerging disease-modifying therapies remains limited. Methods This retrospective cohort study analyzed electronic health record data from OneFlorida+ clinical research network and Mass General Brigham (MGB) health care system between October 2015 and December 2025. Among nearly 35 million patients in these data sources, 191 579 adults aged 45 years or older had an AD diagnosis, including 118 650 with at least one recorded prescription for an FDA-approved AD medication. We used Joinpoint regression and interrupted time-series analysis to characterize temporal trends in monthly prescribing rates and assessed prescribing variation across demographic subgroups. Findings Prescribing rates increased after January 2022 in OneFlorida+ (monthly percentage change [MPC], 1.08%; 95% CI, 0.13%-2.04%) and September 2023 in MGB (MPC, 1.42%; 95% CI, 0.92%-1.92%). Men consistently had higher prescribing rates, whereas patients aged 85 years or older had the lowest rates. DMT prescribing increased following Medicare coverage of lecanemab, particularly in MGB (0.4% in 2023 to 20.7% in 2025), whereas prescribing of cholinesterase inhibitors and memantine increased in OneFlorida+ but declined or remained stable in MGB. Age-related variations were the largest across medication classes, while race-related variations were more pronounced in OneFlorida+ than in MGB. Interpretation Prescribing patterns of FDA-approved AD medications evolved substantially over approximately a decade, with distinct trajectories across medication classes, demographic groups, and clinical data sources. These findings highlight the value of longitudinal population-level surveillance for monitoring treatment adoption, identifying prescribing variations, and informing equitable implementation of emerging AD therapies. Funding University of Florida Clinical and Translational Science Institute, NIH/NCATS, and Florida Department of Health.

</details>

### [Sexual Identity, Adolescent Psychological Distress, and Higher Education Attainment in a Contemporary UK Cohort: A longitudinal study](https://www.medrxiv.org/content/10.64898/2026.12.01.26369403v1)
*Khanolkar, A.; Hill, A.; Becares, L.* · `epidemiology` · medRxiv doi:10.64898/2026.12.01.26369403 v1 · relevance 0.07

- **In one sentence**: Longitudinal analysis of the UK Millennium Cohort (N=12,782) testing whether adolescent psychological distress and victimisation mediate associations between sexual identity (age 17) and degree completion by age 23, using generalised structural equation modelling with baseline controls at age 14.
- **In plain words**: This study asks whether young people who identify as lesbian, gay, bisexual or another non-heterosexual identity are less likely to finish a university degree by age 23, and whether emotional distress or being victimised in their teens explains any gap. Researchers followed a large UK-wide group of young people over time and found that distress mattered most for bisexual youth, while for gay and lesbian youth distress seemed to hide a small advantage in degree completion. The text reports these findings from one cohort, and the statistical method is complex, so the results should be read with that in mind.
- **Why it matters**: Education is linked to later health and income, so knowing where gaps arise can point to where support might help. The study's distinct pattern across sexual identity groups suggests that one-size-fits-all assumptions may miss something, though the reported confidence intervals for several key estimates cross 1, so the findings are less certain than the summary wording implies.
- **Background needed**: - Millennium Cohort Study: a UK study following people born around 2000–2002 at several ages.
- Sexual minority (SM): people who are not exclusively heterosexual, such as gay, lesbian, or bisexual.
- Higher education attainment (HEA): here, whether someone completed a university degree by age 23.
- Psychological distress: a measure of emotional strain such as anxiety or low mood.
- Mediation: testing whether one factor (distress) carries part of the effect of another (identity) on an outcome.
- Suppression: when adding a variable changes an association in a way that hides or reverses an effect.
- Odds ratio (OR): a measure of how much more or less likely an outcome is; 1 means no difference. Confidence intervals show the plausible range.
- Counterfactual predictive margins: estimated outcome rates if a factor were set to a different level, a hypothetical comparison.
- Generalised structural equation modelling: a statistical framework for testing several linked pathways at once. · level: research-level

<details><summary>Original abstract</summary>

Background Sexual minority (SM) youth experience profound inequities in victimisation and mental health with long-term adverse consequences, possibly including higher education attainment (HEA). No UK study has examined sexual identity differences in HEA (degree completion) including the mediating roles of mental health and victimisation. Methods Data was from the UK-wide Millennium Cohort Study (N=12,782, SM:22%). Generalised Structural Equation Modelling examined dual parallel mediating roles of mental health (psychological distress) and victimisation in associations (age 17) between sexual identity and HEA (age 23), while accounting for baseline mental health and victimisation at age 14. Results: Adolescent psychological distress, but not victimisation, was the primary driver of subsequent educational inequities. For bisexual individuals, psychological distress was the total mediator, fully accounting for reduced total odds of HEA (Bisexual: indirect OR: 0.70, 95% CI:0.57-0.84; Other SM identities: indirect OR: 0.79, 0.66-0.91). Conversely, for gay/lesbian youth, high psychological distress resulted in a negative indirect effect (indirect OR: 0.81, 0.69-0.93) i.e., suppression that obscures an underlying academic premium, resulting in a significant positive direct effect (direct OR: 1.50, 0.99-2.01; total OR:1.19, 0.75-1.64). Multivariable logistic regression confirmed this negative confounding, with odds of HEA increasing from 1.36 (0.98-1.89) to a significant 1.54 (1.10-2.15) after controlling for psychological distress. In a hypothetical scenario, eliminating psychological distress (counterfactual predictive margins) would increase HEA by 6-8% across all groups (e.g., heterosexual:32% to 40%; gay/lesbian:41% to 48%) Conclusion: The longitudinal mechanisms linking sexual identity to HEA vary significantly by SM-subgroup. Adolescent psychological distress fully mediates the academic disadvantage in bisexual youth, but functions as a suppressor masking the underlying academic resilience of gay and lesbian individuals.

</details>

## Infectious diseases

### [Rising Carbapenem Non-Susceptibility and Difficult-to-Treat Resistance in Sterile Body Fluid Cultures: A 12-Year Surveillance Study in Southern Saudi Arabia](https://www.medrxiv.org/content/10.64898/2026.12.01.26369439v1)
*Shabi, Y.; Alharbi, N. A.; Assiri, R. A. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369439 v1 · relevance 0.12

- **In one sentence**: A 12-year retrospective culture surveillance study of non-CSF sterile body fluid bacterial isolates at one hospital in southern Saudi Arabia, reporting species mix and rising fluoroquinolone, carbapenem and difficult-to-treat resistance trends.
- **In plain words**: This study looks at bacteria grown from normally sterile body fluids (such as fluid from the chest, abdomen, joints or blood-free sites, excluding spinal fluid) in patients aged 12 and older at one hospital in southern Saudi Arabia, from 2013 to 2024. The researchers counted which germs were found, how often they resisted common antibiotics, and how those rates changed over the years. Most isolates were Gram-negative rods, and the authors report that resistance to several antibiotic classes rose over the period.
- **Why it matters**: Antibiotic resistance is a growing concern worldwide, and local data help doctors choose which drugs to start before lab results return. The study is from a single hospital, so the trends may not apply to other regions, but it points to a need for ongoing monitoring and careful antibiotic use.
- **Background needed**: - Sterile body fluids: normally germ-free fluids such as pleural (chest), peritoneal (abdominal) or joint fluid; finding bacteria there is usually significant.
- Gram-negative vs Gram-positive: a staining test that sorts bacteria into two broad groups with different cell walls and treatment options.
- Non-susceptible: the lab found the bacterium resisted the drug at an intermediate or full resistance level.
- Carbapenems and fluoroquinolones: important antibiotic classes, often used for serious infections.
- Difficult-to-treat resistance: resistance to all first-line options in a group, leaving few treatment choices.
- AAPC (average annual percentage change): the average yearly rate of change in a percentage over time, estimated with a statistical model.
- Stewardship: programs that guide appropriate antibiotic use. · level: intermediate

<details><summary>Original abstract</summary>

Introduction: Antimicrobial resistance surveillance from sterile body fluid cultures can inform empiric therapy and stewardship, but specimen-specific longitudinal data from Saudi Arabia are limited. We described microbiologic composition, antimicrobial non-susceptibility, and 12-year temporal trends among non-cerebrospinal fluid (non-CSF) sterile body fluid bacterial isolates from hospitalized patients. Methodology: This retrospective culture-based surveillance study included hospitalized patients aged [&ge;]12 years at Aseer Central Hospital, southern Saudi Arabia, with eligible non-CSF sterile body fluid cultures collected from 2013 through August 2024. Repeat isolates of the same species from the same patient within 14 days were excluded. Intermediate and resistant results were classified as non-susceptible. Segmented binomial regression estimated average annual percentage change (AAPC) with 95% confidence intervals (CIs). Results: Among 739 isolate-episodes from 657 patients, gram-negative bacilli (GNB) accounted for 72.9%. The predominant species were Escherichia coli (25.4%), Klebsiella pneumoniae (19.4%), Acinetobacter baumannii (7.6%), and Pseudomonas aeruginosa (6.8%). Gram-positive cocci decreased over time (AAPC, -4.8%; 95% CI, -8.0 to -1.6), whereas K. pneumoniae increased (AAPC, 7.3%; 95% CI, 0.8-13.8). Fluoroquinolone non-susceptibility (51.3%; AAPC, 4.5%), carbapenem non-susceptibility (32.5%; AAPC, 9.4%), and difficult-to-treat resistance (26.0%; AAPC, 9.8%) increased. Extended-spectrum cephalosporin non-susceptibility among Enterobacterales was common (57.1%) but showed no significant trend. Conclusions: Non-CSF sterile body fluid isolates were predominantly GNB, with increasing fluoroquinolone and carbapenem non-susceptibility and difficult-to-treat resistance, supporting specimen-specific surveillance and stewardship attention to resistant GNB.

</details>

### [Accounting for the Asymptomatic Reservoir: Subnational Malaria Transmission Dynamics and Intervention Effectiveness in Cameroon Using an Age Stratified Model](https://www.medrxiv.org/content/10.64898/2026.12.01.26369274v1)
*Nji, A. M.; Likeufack, W. C.; Adegoke, T. M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.01.26369274 v1 · relevance 0.08

- **In one sentence**: A calibrated age-stratified deterministic compartmental model of P. falciparum transmission across Cameroon's regions projects how the ratio of asymptomatic to symptomatic infections shifts under 2025–2030 intervention scenarios (ITNs, SMC, IRS, RTS,S and R21 vaccines).
- **In plain words**: This paper looks at malaria in Cameroon, where many people carry the parasite without feeling ill and so never show up in clinic records. The authors built a computer model of how malaria spreads in each region, split into young children and people aged five and over, and fitted it to case reports from 2015 to 2024 and survey data. They then simulated how different prevention tools might play out from 2025 to 2030.
- **Why it matters**: The central claim is that falling reported case numbers may not mean transmission is falling, because more infections become hidden as symptomatic disease drops. This matters for judging whether malaria programmes are working, though the findings are model projections rather than direct measurements.
- **Background needed**: - Plasmodium falciparum: the parasite that causes the most dangerous form of malaria, spread by mosquitoes.
- Asymptomatic or submicroscopic infection: infection with no clear symptoms, or with parasites too few to see on a standard microscope or rapid test.
- Compartmental model: a set of equations that moves people between groups (e.g., susceptible, infected, recovered) to simulate an outbreak or disease over time.
- Age-stratified: the model treats age groups separately, here children under five and people aged five and over, who differ in how likely they are to get symptoms.
- Calibration: adjusting model settings so its output matches real observed data.
- Interventions: insecticide-treated nets (ITNs), indoor residual spraying (IRS), seasonal malaria chemoprevention (SMC) for children, and the RTS,S and R21 vaccines.
- Uncertainty interval (UI): the range within which the model's estimate is considered plausible. · level: research-level

<details><summary>Original abstract</summary>

Background. Malaria remains a major public health challenge in Cameroon, where transmission intensity varies substantially across the country despite the scale up of control measures. A large proportion of infections are asymptomatic or submicroscopic, evading routine surveillance while continuing to contribute to transmission. We assessed how the ratio of asymptomatic to symptomatic infections may change under different future intervention scenarios. Methods. We developed a deterministic compartmental model of Plasmodium falciparum transmission for each region in Cameroon, stratifying the human population into children under five years and individuals aged five years and above. The age groups were distinguished by their probabilities of developing symptomatic infection. The model was calibrated using monthly age specific reported malaria cases from 2015 to 2024 and survey based malaria prevalence estimates among children. Historical intervention coverage was incorporated into the transmission dynamics, while variations in case detection and reporting were accounted for through an observation model informed by malaria testing and reporting data. We then simulated scenarios for 2025 to 2030 to evaluate the potential effects of insecticide treated nets (ITNs), seasonal malaria chemoprevention (SMC), indoor residual spraying (IRS), and the RTS,S and R21 malaria vaccines on transmission and disease burden. Results. Under current interventions, the model estimated 106 (95% UI 101 to 117) asymptomatic or submicroscopic infections for every symptomatic infection in 2025, and people aged five years and over carried 92% of all asymptomatic infections. Every intervention that reduced clinical malaria raised this ratio, which reached 222 under the full package in 2030. Over 2025 to 2030, replacing standard nets with newer ITN products (nets with piperonyl butoxide or dual active ingredient nets) at about the current net use averted 9% to 18% of clinical episodes, whereas raising ITN use to 68% and 86% averted 37% and 60%. Conclusion. Declining reported malaria cases do not necessarily indicate declining transmission. As interventions reduce symptomatic disease, an increasing proportion of infections may remain asymptomatic and undetected by routine surveillance. These findings highlight the importance of incorporating age stratified asymptomatic infection dynamics into malaria transmission models to complement routine case surveillance, improve interpretation of observed trends, and inform intervention planning. Keywords: mathematical modelling; age stratified model; routine surveillance; asymptomatic infection; submicroscopic infection; intervention effectiveness

</details>

## Public and global health

### [Community and stakeholder perspectives on the socioecological factors shaping cholera prevention and control in Zambia: A qualitative study](https://www.medrxiv.org/content/10.64898/2026.12.01.26369361v1)
*Bwembya, J.; Fallah, M.; Tabaro, C. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.01.26369361 v1 · relevance 0.16

- **In one sentence**: A qualitative descriptive study of community members, cholera survivors, leaders, health workers and officials in urban Lusaka and rural Monze District, Zambia, examining socioecological factors shaping cholera transmission, prevention and care-seeking.
- **In plain words**: Cholera is a diarrhoeal disease spread through contaminated water and poor sanitation, and it keeps returning in Zambia. The researchers held focus groups, individual interviews and key informant interviews with 56 people in the capital, Lusaka, and a rural district, Monze, to learn how people understand the disease, prevent it and decide where to seek care. The text provided ends before the findings, so what they concluded is not included here.
- **Why it matters**: Community beliefs and health-system access shape whether outbreak control measures work, so first-hand accounts from both urban and rural settings are useful to people designing prevention programmes. The text does not show what the study found, so its practical impact cannot yet be judged.
- **Background needed**: - Cholera: an acute diarrhoeal infection caused by Vibrio cholerae bacteria, usually spread by drinking or handling water or food contaminated with human faeces.
- Socioecological factors: influences at several levels together, such as household habits, community norms, local environment, and health services and policy.
- Qualitative descriptive study: research that records people's own words and experiences in depth, rather than measuring outcomes with numbers.
- Focus group discussion: a facilitated group conversation; in-depth interview: a one-to-one conversation; key informant interview: a conversation with people holding specialist or leadership roles.
- Lusaka is Zambia's capital and largest city; Monze is a rural district in Southern Province.
- Nyanja and Tonga are major local languages in the study areas; the data were recorded, transcribed and, presumably, translated for analysis.
- Data were collected in late April to mid-May 2026, so the study is very recent. · level: intermediate

<details><summary>Original abstract</summary>

Cholera remains a recurrent public health threat in Zambia, yet little qualitative evidence integrates community and stakeholder perspectives on the factors shaping its prevention and control. We explored perceptions, beliefs, and practices related to cholera transmission, prevention, and care-seeking. Between 30 April and 18 May 2026, we conducted a qualitative descriptive study in urban Lusaka and rural Monze District, comprising six focus group discussions, six in-depth interviews, and twelve key informant interviews (56 participants: community members, cholera survivors and caregivers, community and traditional leaders, health workers, and public health and humanitarian officials; 16 encounters in Lusaka and 8 in Monze). Encounters were held mainly in Nyanja or Tonga, audio-recorded, transcribed

</details>

### [Development and Validation of the SHERLOC Model: A Disease Model for Non-Small Cell Lung Cancer](https://www.medrxiv.org/content/10.64898/2026.11.27.26369000v1)
*Griffin, D. C.; Shamsi, S. I. A.; Gibson, A. A. et al.* · `health economics` · medRxiv doi:10.64898/2026.11.27.26369000 v1 · relevance 0.05

- **In one sentence**: This paper describes a microsimulation (computer-based simulated patient cohort) model for non-small cell lung cancer, built in R, that estimates costs, quality-adjusted life years and life-years, and applies it to compare two targeted drug regimens from the FLAURA2 and MARIPOSA trials against published Canadian assessments.
- **In plain words**: Health economists often build a new cost model for each drug decision, which is slow and hard to compare. This paper builds one general computer simulation of lung cancer patients, checks how well it matches real survival data and an existing Canadian report, and then uses it to test two treatment combinations. The authors report that the model's results were somewhat lower than the Canadian agency's figures for the drug comparisons.
- **Why it matters**: Cost-effectiveness models help decide which expensive cancer drugs public health systems pay for, so a reusable and openly described model could make such reviews more consistent. The text does not show how widely it will be adopted, and the validation is limited to one cohort and one external report.
- **Background needed**: - Non-small cell lung cancer (NSCLC): the most common type of lung cancer.
- Microsimulation: a computer method that simulates many individual patients moving through health states over time, then averages the outcomes.
- QALY (quality-adjusted life year): one extra year of life in full health; years in poorer health count for less.
- Incremental cost-effectiveness ratio (ICER): extra cost of a new treatment divided by extra health gained compared with the old one.
- Validation: checking that a model's outputs match real data; R2 and mean absolute percent error (MAPE) are measures of fit, where lower MAPE and higher R2 indicate closer agreement.
- FLAURA2 and MARIPOSA: clinical trials of targeted lung cancer drug combinations.
- Health technology assessment: formal review of whether a treatment is worth its cost to a health system. · level: research-level

<details><summary>Original abstract</summary>

ObjectiveLung Cancer is the leading cause of cancer-related death internationally, with Non-Small Cell Lung Cancer (NSCLC) representing more than 85% of diagnoses. Despite the large number of economic evaluations in NSCLC, most utilize decision-problem-specific models. To address this, we developed and validated a microsimulation model for NSCLC and demonstrated it by performing a case study assessing the FLAURA2 and MARIPOSA trials. MethodsUtilizing survival data from a cohort derived from the Glans-Look Lung Cancer Research (GLR) database, publicly available list prices, and relevant literature, a microsimulation with a 25-year time horizon was developed in R that estimates average costs, quality-adjusted life years (QALYs), and life-years (LYs). The model was validated internally and externally through calculated mean absolute percent error (MAPE), mean absolute error (MAE), and R2. Case study results were compared to Canadas Drug Agencys (CDA-AMC) pharmacoeconomic report. ResultsNSCLC was estimated to cost $205,470 (95% CI: $200,950-$209,990) with average QALYs per case of 3.39 (95% CI: 3.31-3.46). Internal validation had an R2 of 0.9721 against the GLR cohort and an R2 of 0.8795 externally, with an MAPE of 13.9%. Incremental costs for osimertinib plus platinum pemetrexed, and amivantamab plus lazertinib against osimertinib were $110,525 (95% CI: $106,969-$114,082) and $186,855 (95% CI: $181,060-192,651), and incremental QALYs were 0.413 (95% CI: 0.389-0.436) and 0.483 (95% CI: 0.461-0.504), slightly lower than the CDA-AMCs deterministic/probabilistic findings. Incremental cost-effectiveness ratios were $267,908 and $387,223. ConclusionsThe model represents a transparent, internally and externally validated foundation for the assessment of preventative and oncology health technology interventions in lung cancer.

</details>

## Psychiatry and neurology

### [Astrocytic and microglial fluid markers at two steps of the Alzheimer's disease cascade: a cohort study](https://www.medrxiv.org/content/10.64898/2026.11.30.26369339v1)
*Shen, Z.; Zhang, H.; for the Alzheimer's Disease Neuroimaging Initiative,* · `neurology` · medRxiv doi:10.64898/2026.11.30.26369339 v1 · relevance 0.10

- **In one sentence**: In the ADNI cohort, plasma GFAP tracked faster memory decline and clinical progression, CSF sTREM2 showed a conditional and non-robust link to slower progression, and CSF GFAP showed no association with either outcome.
- **In plain words**: This study asks whether signs of immune-support cells in the brain, called glia, relate to how fast people with Alzheimer's disease risk factors decline. The researchers measured these markers in spinal fluid and blood from a large research cohort and followed participants' memory and clinical status over time. Blood levels of GFAP, a marker of astrocyte activity, were linked to faster memory decline and progression, while the spinal fluid markers were weaker or not significant.
- **Why it matters**: It suggests that a simple blood test for glial activity might help flag who declines faster, which matters for research and trial design. The findings are mixed and partly exploratory, so they are better read as hypotheses to test in other cohorts than as established links.
- **Background needed**: - Alzheimer's disease is thought to unfold in steps: amyloid-beta protein builds up, then tau protein tangles, then memory and thinking decline.
- Glia are non-neuron brain cells; astrocytes and microglia are two types that respond to injury and disease.
- GFAP is a protein released by astrocytes; higher levels in blood or spinal fluid are read as astrocyte reactivity.
- TREM2 and its soluble form (sTREM2) are linked to microglia, the brain's immune cells.
- Cerebrospinal fluid (CSF) is the fluid around the brain and spinal cord, obtained by lumbar puncture; plasma is blood fluid.
- PET scans use radioactive tracers to image protein buildup such as tau.
- Hazard ratio above 1 means a higher chance of progressing at a given time; the study reports results per standard deviation of each marker.
- The primary analysis was pre-specified; the tau-PET and conditional sTREM2 findings were exploratory or fragile, and the authors say so. · level: research-level

<details><summary>Original abstract</summary>

Background: Glial responses may explain why people differ along the Alzheimer's disease cascade: amyloid-beta (Abeta), tau, memory decline. Objective: To determine where along the cascade fluid markers of astrocyte reactivity and microglial response show associations, and their direction. Methods: In the Alzheimer's Disease Neuroimaging Initiative, pre-specified analyses related cerebrospinal fluid (CSF) soluble triggering receptor expressed on myeloid cells 2 (sTREM2) and CSF glial fibrillary acidic protein (GFAP; n=656) to memory decline (primary) and clinical progression (secondary), and plasma GFAP (n=1,254; secondary) to both, per standard deviation. Exploratory analyses added afterwards related plasma GFAP and TREM2 to tau accumulation on positron emission tomography (PET). Results: Neither primary association with memory decline was significant (CSF sTREM2 +0.0106 per year; 95% confidence interval [CI] -0.0013 to 0.0225; CSF GFAP -0.0026; -0.0133 to 0.0080). Higher plasma GFAP was associated with faster memory decline (-0.0160; CI -0.0289 to -0.0030) and progression (hazard ratio 1.27; CI 1.12 to 1.44). Higher CSF sTREM2 was associated with slower progression only at equal CSF Abeta42 and phosphorylated tau (0.86; CI 0.76 to 0.99; 1.00 with demographic covariates; 0.88, 0.77 to 1.01, without laboratory-flagged samples). In cognitively normal participants, tau-PET accumulation rose more steeply with plasma phosphorylated tau at higher plasma GFAP; a second assay panel did not repeat this and showed a less steep rise at higher plasma TREM2. Conclusions: Plasma GFAP was associated with faster clinical decline; CSF sTREM2 with slower progression, conditionally, not robustly; CSF GFAP, the planned astrocytic marker, with neither outcome.

</details>

### [Antibiotic-induced microbial amino acid biosynthesis interferes with intestinal drug absorption](https://www.medrxiv.org/content/10.64898/2026.11.28.26369189v1)
*Olson, C.; Brown, E. G.; Sung, S. et al.* · `neurology` · medRxiv doi:10.64898/2026.11.28.26369189 v1 · relevance 0.09

- **In one sentence**: In patients and a mouse model of Parkinson's disease, the antibiotic rifaximin appears to lower levodopa absorption through gut microbes that raise competing amino acids, linking microbiome amino acid metabolism to a drug-drug interaction.
- **In plain words**: Levodopa is the main drug used to treat Parkinson's disease, but how much of it reaches the blood depends on what else a person takes. This study looked at whether the antibiotic rifaximin changes that by acting on gut bacteria. The authors report that rifaximin shifted the gut microbes in Parkinson's patients and mice, reduced the levodopa reaching the blood, and eased levodopa-related involuntary movements in the mice.
- **Why it matters**: It suggests that gut bacteria can be a hidden factor in how drugs are absorbed, which could matter for dosing and for drug interactions more broadly. The text does not show how far these findings extend beyond this drug and this group of patients, so the clinical relevance remains to be tested.
- **Background needed**: - Levodopa is a precursor that the brain converts to dopamine; it is the standard treatment for Parkinson's disease, a condition with loss of dopamine-producing brain cells.
- Levodopa is absorbed from the gut and competes with other amino acids (protein building blocks) for the same transporters.
- The gut microbiome is the community of bacteria living in the intestine; antibiotics can change it.
- Drug-drug interactions (DDIs) are cases where one drug changes how another works in the body.
- Metagenomics means sequencing the genes of all microbes in a sample to see what they could do.
- The 6-hydroxydopamine mouse model is a lab animal model that mimics Parkinson's-like dopamine loss.
- Dyskinesias are involuntary movements, a common side effect of long-term levodopa use. · level: research-level

<details><summary>Original abstract</summary>

Despite the clinical implications of drug-drug interactions (DDIs), their ability to be influenced by the gut microbiome remains unknown. Here, we describe a microbiome-dependent pathway by which the antibiotic rifaximin reduces levodopa (L-dopa) bioavailability, a cornerstone of Parkinsons disease (PD) treatment. Rifaximin altered the gut microbiota in PD patients and the 6-hydroxydopamine PD mouse model. Rifaximin ameliorated L-dopa-induced dyskinesias, consistent with a microbiota-dependent decrease in circulating L-dopa. Metagenomic and fasting experiments suggest that rifaximin enhances microbial amino acid biosynthesis, thereby increasing amino acids that compete with L-dopa for absorption. Microbial amino acid biosynthesis genes and amino acid levels correspond with increased patient L-dopa dosage. These results link antibiotic-induced shifts in microbial amino acid metabolism to drug absorption, highlighting the microbiome as a consideration in DDIs.

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Alcohol Use Disorder Prediction from Incomplete Survey Data: Deterministic andUncertainty-Aware Modeling](https://www.medrxiv.org/content/10.64898/2026.11.30.26368540v1)
*Wang, C.; Villacis Nunez, C. N.; Dera, D.* · `health informatics` · medRxiv doi:10.64898/2026.11.30.26368540 v1 · relevance 0.11

- **In one sentence**: Compares deterministic neural networks (with mean or k-nearest-neighbor imputation) against a Bayesian neural network using Gaussian imputation and moment propagation for predicting alcohol use disorder from incomplete All of Us survey data.
- **In plain words**: Survey data about health often has gaps, because people skip questions or answer only some of them. This paper asks whether machine learning models can still predict alcohol use disorder from such incomplete survey answers, and whether they can also say how confident they are. The authors compared several models and found that all reached above 88% test accuracy, with the nearest-neighbor filling method slightly highest at 89%.
- **Why it matters**: The Bayesian model matched the accuracy of the standard models while also reporting how uncertain it was, including uncertainty caused by missing information. This may matter for public health tools where a confidence estimate is useful, though the abstract alone does not show how well those confidence estimates hold up in practice.
- **Background needed**: - Alcohol use disorder (AUD): a medical condition involving harmful, repeated alcohol use.
- Missing data: survey answers that are blank; they can bias or weaken predictions if handled poorly.
- Imputation: filling in blank answers with estimated values (here, using the mean, nearest-neighbor matches, or a Gaussian estimate).
- Neural network: a machine learning model that learns patterns from examples.
- Bayesian neural network: a neural network that treats its settings as uncertain and outputs a range of confidence along with its prediction.
- Moment propagation: a mathematical shortcut for tracking how uncertainty spreads through the model without repeated random sampling.
- All of Us Research Program: a large US health research dataset collected from volunteer participants. · level: intermediate

<details><summary>Original abstract</summary>

Alcohol Use Disorder (AUD) is a major public health concern, but large health datasets often contain substantial missing data that can affect predictive performance and model reliability. This study evaluates deterministic and uncertainty-aware machine learning approaches for AUD prediction using incomplete survey data from the All of Us Research Program. We compare deterministic neural networks using mean and K-nearest-neighbor (KNN) imputation, and a Bayesian Neural Network (BNN) using Gaussian imputation and moment propagation. All models achieved test accuracies above 88%, with KNN achieving the highest accuracy at 89%. However, the BNN achieved comparable performance while also quantifying uncertainty in predictions and in the presence of missing information. These results suggest that uncertainty-aware models can provide valuable confidence estimates without sacrificing predictive accuracy, supporting more trustworthy use of machine learning in public health datasets with high levels of missing data.

</details>

### [Artificial intelligence based multi agent multimodal large language model decision support with intra-patient retrieval for patient-level colonoscopy interpretation: a retrospective two-centre evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369325v1)
*Wu, T.; Cheng, Z.; Zhai, W.* · `health informatics` · medRxiv doi:10.64898/2026.11.30.26369325 v1 · relevance 0.08

- **In one sentence**: A retrospective two-centre study testing whether splitting an AI colonoscopy-interpretation task across several cooperating agents, with retrieval of each patient's own images and external medical knowledge, improves multimodal large language model decision support against pathology reports and expert ratings.
- **In plain words**: Colonoscopy produces many images per patient, and turning them into a clear summary and recommendation is a demanding job. This study tested whether a team of AI "agents," each handling part of the job and able to look up a patient's own images and outside medical references, gives better summaries than a single AI or a simpler team. Across 641 patients from two Chinese hospitals, and a blinded set of 200 cases scored by three gastroenterologists, the combined setup scored higher on matching pathology findings and on expert-rated recommendations.
- **Why it matters**: It addresses a real workflow problem of handling long, heterogeneous image sets in endoscopy and shows the effect held across five different AI models and both centres. The evidence is retrospective, from two centres, and reports only the metrics listed, so it does not yet show that the tool helps clinicians or patients in practice.
- **Background needed**: - Colonoscopy: a camera examination of the large bowel; doctors take images and tissue samples (biopsies).
- Pathology report: the lab's written findings on tissue samples, used here as the reference standard.
- Multimodal large language model: an AI system that accepts both images and text and generates written output.
- Agent / multi-agent: several AI components that each take a sub-task and pass results along.
- Retrieval (RAG): the AI first looks up relevant material, such as a patient's earlier images or medical guidelines, before writing its answer.
- Entity recall / F1: scores for how many key medical findings the output names correctly and how well it balances missed and invented findings.
- ICC and Pearson r: statistics for how consistently the expert raters agreed with each other. · level: research-level

<details><summary>Original abstract</summary>

Objective: Patient-level colonoscopy interpretation requires integrating many endoscopic images, pathology-oriented evidence, and treatment-support considerations, yet long image sets are heterogeneous and difficult to ground. This study aimed to determine whether multi-agent task decomposition with intra-patient visual retrieval improves artificial intelligence (AI)-assisted decision support for patient-level colonoscopy interpretation compared with single-agent and multi-agent configurations in a retrospective two-centre setting. Methods: We retrospectively reviewed patients who underwent colonoscopy with a paired pathology report at the First Affiliated Hospital of University of Science and Technology of China (USTC; Anhui Provincial Hospital) and an Anhui Medical University-affiliated hospital between January 2023 and December 2024. The objective cohort comprised 641 patients, and a blinded subset of 200 cases (100 per centre) was scored independently by three gastroenterologists. A multi-agent Dual-RAG decision-support framework combining intra-patient visual retrieval with external knowledge retrieval was compared with single-agent and multi-agent configurations across five multimodal large language models (GPT-5.2, Claude Sonnet 4.6, Gemini 3.1 Pro Preview, Qwen3.5-Plus, and Doubao-Seed-1.8) under identical decoding and evaluation settings. The primary parameters were entity recall and entity F1 against pathology-report reference standards and the expert-rated overall recommendation score (M6); secondary parameters included precision, inter-rater reliability, and token consumption per case. Results were reported as mean+/-SD, with inter-rater reliability assessed using ICC(2,1) and Pearson correlations. Results: Compared with single-agent and multi-agent configurations, Dual-RAG achieved higher objective agreement (entity recall 0.590+/-0.076 vs 0.196+/-0.049 and 0.185+/-0.045; entity F1 0.578+/-0.047 vs 0.179+/-0.034 and 0.264+/-0.050) and higher expert-rated overall recommendation (M6 5.25+/-1.82 vs 3.35+/-1.54 and 4.23+/-1.62; inter-rater ICC(2,1) 0.846; pairwise Pearson r 0.886-0.933), while consuming fewer tokens per case. Trends were consistent across base models and centres. Conclusion: In this retrospective two-centre evaluation, combining multi-agent task decomposition with intra-patient visual retrieval and external knowledge retrieval improved patient-level colonoscopy decision-support quality across five multimodal large language models.

</details>

## Econometrics and applied economics

### [Cloudy With A Chance of Significance: Specification Search and the Illusion of Exogeneity in Remotely Sensed Weather Data](https://arxiv.org/abs/2612.03305)
*Jeffrey D. Michler, Anna Josephson, Chandrakant Agme et al.* · `econ.EM` · arXiv:2612.03305v1 · relevance 0.13

- **In one sentence**: A study of how researcher choices in constructing satellite-based rainfall instruments for instrumental variable designs affect first-stage strength, exogeneity concerns, and reported significance, using a literature review of 4,191 papers and household panel data from six African countries.
- **In plain words**: Many economists use rainfall, measured from satellites, as a natural experiment to study things like farm income or household welfare. This paper asks how much the choice of rainfall measure and data product can change the results. The authors used AI to review 4,191 papers and then tested fourteen rainfall measures from six satellite products on more than 23,000 households in six African countries.
- **Why it matters**: It bears on how much trust to place in a common research design, since flexible choices about which weather measure to use could shift results toward significance. The text does not show how widespread the problem is beyond the papers and countries it examines, so the scope of its implications is uncertain.
- **Background needed**: - Instrumental variables (IV): a method that uses an outside factor (here, rainfall) that affects a variable of interest but is otherwise unrelated to the outcome, to isolate cause and effect.
- Relevance: the instrument must actually predict the variable it is meant to explain (the "first stage").
- Exogeneity / exclusion restriction: the instrument must affect the outcome only through that variable, with no other channel.
- Fixed effects: controls that absorb all stable differences between households (or places) over time, so comparisons use only changes within each unit.
- Remote sensing: measuring weather from satellite data products, which differ in how they are built and processed.
- Specification search: trying many reasonable analysis choices and reporting the ones that look significant. · level: research-level

<details><summary>Original abstract</summary>

We study how researcher discretion affects the credibility of rainfall-based instrumental variables (IVs). Using generative AI, we review 4,191 research papers and show that multiple rainfall measures instrument the same outcome, while individual measures instrument multiple endogenous variables. We then analyze fourteen rainfall metrics from six remote sensing products using panel data from over 23,000 households in six African countries. Adding household fixed effects substantially weakens first-stage relevance, while alternative metrics and products yield different coefficients and significance levels. The findings reveal a tension between instrument relevance and exogeneity, raising concerns about exclusion restriction violations and highlighting opportunities for selective inference.

</details>

### [Difference-in-Differences with Neighbourhood Interference and Cross-Section Dependence](https://arxiv.org/abs/2612.04003)
*Andrea Ciaccio, Elisa Tosetti* · `econ.EM` · arXiv:2612.04003v1 · relevance 0.08

- **In one sentence**: The paper develops a difference-in-differences framework with staggered adoption, neighbourhood spillovers, and weakly dependent errors across units, proposing a double inverse-probability-weighted estimator with network-HAC inference, and applies it to Pay-As-You-Throw waste pricing in Emilia-Romagna, Italy.
- **In plain words**: The paper asks how a policy that is adopted at different times by different towns affects both the towns that adopt it and their neighbours that do not. The authors apply this to municipalities that charge residents by the amount of waste they throw away. They report that charging by quantity cut residual waste in adopting towns and appeared to push some waste into neighbouring towns that had not adopted it.
- **Background needed**: - Difference-in-differences (DiD): compares changes over time between units that received a policy and units that did not, to estimate the policy's effect.
- Staggered adoption: different units start the policy at different dates.
- Interference / spillovers: one unit's outcome depends on its neighbours' treatment status.
- Inverse-probability weighting: reweights observations by how likely they were to receive their treatment, to correct for non-random selection.
- Cross-section dependence: outcomes of nearby units are correlated even after accounting for the policy; HAC (heteroskedasticity- and autocorrelation-consistent) covariance estimators adjust standard errors for this.
- Pay-As-You-Throw (PAYT): a municipal waste fee tied to how much residents throw away.
- Bootstrap: a resampling method used here to build confidence intervals. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study identification, estimation, and inference in Difference-in-Differences (DiD) settings with multiple time periods, staggered treatment adoption, neighbourhood interference, and residual cross-section dependence. In this context, treatment interference complicates the identification of causal parameters, while residual dependence in potential outcomes can invalidate conventional inference procedures even after spillovers have been accounted for. We develop a DiD framework that identifies four distinct population causal parameters: the average direct effect of treatment in the absence of spillovers, the average joint effect of treatment under spillover exposure, and the average spillover effects on treated and never-treated units. We propose a double inverse-probability-weighting estimator that separately adjusts for selection into treatment timing and selection into spillover exposure. In our framework, we allow the stochastic components of potential outcomes to be weakly dependent across units. We establish the consistency and joint asymptotic normality of our estimators and develop a network-HAC covariance matrix estimator and a spatial HAC Gaussian $\sup$-$t$ bootstrap for pointwise and simultaneous confidence intervals. In a set of Monte Carlo experiments we show that our estimators have small finite-sample bias and are correctly sized. Finally, we apply our methodology to evaluate Pay-As-You-Throw municipal waste pricing policies in Emilia-Romagna, Italy. We find that quantity-based charging reduces residual municipal waste by 70 to 94 kg per-capita in adopting municipalities, while generating positive spatial spillovers on neighbouring untreated municipalities of 18 to 36 kg per capita (roughly one-fifth to one-half of the direct per-capita reduction in an adopting municipality), consistent with the hypothesis of cross-border waste tourism.

</details>

## Economic theory

### [Characterizations of Sequential Scoring Rules in Rank Aggregation](https://arxiv.org/abs/2612.04276)
*Patrick Lederer* · `cs.GT` · arXiv:2612.04276v1 · relevance 0.12

- **In one sentence**: The paper gives axiomatic characterizations of four sequential social preference functions (Instant Runoff, Sequential Plurality, and their Veto-based analogues) for rank aggregation, using relaxed versions of Young's Kemeny axioms plus new proportionality and stability properties.
- **In plain words**: When several people each rank the same set of options, someone has to combine those rankings into one group ranking. This paper studies four step-by-step methods for doing that, where options are eliminated or favored one round at a time. It shows that each method can be pinned down by a short list of fairness-style rules, and that these rules are close to those used to justify the older Kemeny method.
- **Why it matters**: The authors argue these sequential methods are serious alternatives to the Kemeny rule, which has known problems with stability and proportionality. The text itself is the only basis for this claim, so its practical weight depends on how well the axioms are received by specialists; it may matter for search ranking, voting design, and group decision tools.
- **Background needed**: - Rank aggregation: combining several ranked lists into one consensus ranking.
- Social preference function (SPF): a rule that maps a set of input rankings to one or more allowed output rankings.
- Axiomatic characterization: showing a method is the only one satisfying a specific list of fair-sounding properties.
- Kemeny rule: a standard method choosing the ranking that agrees most with the inputs, pairwise.
- Young (1988): a well-known result characterizing the Kemeny rule through axioms.
- Sequential scoring rules: methods like Instant Runoff (repeatedly eliminating the lowest-ranked option) and Sequential Plurality, applied round by round.
- Veto-based variants: versions that count who ranks an option last rather than first.
- Proportionality and stability: properties about fair representation of groups and robustness of the outcome to small changes. · level: research-level

<details><summary>Original abstract</summary>

In rank aggregation, the goal is to combine multiple input rankings into a single output ranking. In computational social choice, this problem is typically modeled via social preference functions (SPFs), which map profiles of strict and complete input rankings to non-empty sets of output rankings. In this paper, we provide axiomatic characterizations of four sequential SPFs, namely Instant Runoff, Sequential Plurality, and their Veto-based analogues. Our characterizations combine relaxations of the axioms that feature in Young's (1988) influential characterization of the Kemeny rule with novel proportionality and stability properties. These ``Kemeny-style'' characterizations of sequential scoring rules show that they are serious alternatives to the Kemeny rule in rank aggregation, as they share a common normative basis while addressing known stability and proportionality failures of the Kemeny rule.

</details>

### [A Revealed Preference Approach to Multidimensional Screening](https://arxiv.org/abs/2612.04080)
*Maxwell Rosenthal* · `econ.TH` · arXiv:2612.04080v1 · relevance 0.08

- **In one sentence**: The paper studies multidimensional screening, where a principal designs a mechanism without knowing the agent's preferences, using only observed choice data and a worst-case (maximin) payoff criterion over all preference distributions consistent with that data.
- **In plain words**: A seller or regulator often wants to offer options tailored to different types of customers but cannot see what those customers actually prefer. This paper uses records of past choices from a population of decision makers to guide the design, and asks which menu of options does best even when the designer considers every set of preferences that fits the records. The authors report that a designer can sometimes do better than simply copying one of the choice settings already seen in the data.
- **Why it matters**: The work offers a way to design incentive schemes when the designer's knowledge of preferences is limited to observed behavior, rather than assuming a specific prior distribution. The text suggests links to robust mechanism design and revealed preference analysis, but its wider practical relevance is not evident from the abstract alone.
- **Background needed**: - Screening: a principal designs a menu of options so that different types of agents self-select, without observing their types directly.
- Multidimensional screening: agents differ in more than one preference dimension, which makes optimal design much harder than in the one-dimensional case.
- Revealed preference: inferring what people prefer from the choices they make among available sets.
- Maximin (worst-case) evaluation: a mechanism is judged by its payoff under the least favorable preference distribution consistent with the data.
- Vertically differentiated allocations: options that are uniformly better or worse in quality, not just different in kind. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a data-driven approach to multidimensional screening. The principal observes a population of decision makers each choose from a finite number of exogenously-specified sets of allocations, and her beliefs about the agent's preferences are informed by this data. In our model, there are a multiplicity of preference distributions that are consistent with the principal's observations. Rather than assign privilege to any one distribution, she evaluates mechanisms by computing their worst-case payoff against the set of distributions that are compatible with the choice data. We show that there are circumstances in which the principal can do better than using a mechanism that recreates one of the choice environments in her data set, even if she has no information about the agent's preferences beyond what is implied by the data. More broadly, we allow for arbitrary domains of preferences, and identify conditions under which update mechanisms that use only allocations that are vertically differentiated from the allocations in the principal's data set are optimal.

</details>

## Game theory and algorithmic economics

### [Algebraic Study of Dependency Equilibria](https://arxiv.org/abs/2612.04050)
*Angelo El Saliby, Moritz Jahn, Elke Neuhaus et al.* · `cs.GT` · arXiv:2612.04050v1 · relevance 0.07

- **In one sentence**: The paper shows every Nash equilibrium is a dependency equilibrium, studies dependency equilibria on the boundary of the probability simplex via Spohn's Popper measures, and gives algorithmic and linear-constraint characterizations for binary and related two-player games, including Pareto-dominance results for Prisoner's Dilemma-family games.</one_liner>
<parameter name="plain">The paper concerns a refined version of the game-theory solution concept called Nash equilibrium, in which players' choices may be correlated in a way that depends on conditional probabilities. The authors prove that every Nash equilibrium also counts as this new kind of equilibrium, and they study what happens when some strategies get probability zero. They provide an algorithm for checking whether a given strategy profile qualifies, and for simple two-player games they derive explicit linear conditions on the payoffs.</this_is_wrong>
<parameter name="why">The results clarify how dependency equilibria relate to standard Nash equilibria and when they can do better for the players, specifically Pareto-dominating all Nash equilibria, which is shown for the Prisoner's Dilemma family. The text does not indicate applications beyond these theoretical questions, so its broader significance is unclear.
- **Background needed**: - Nash equilibrium: a set of strategies where no player gains by changing alone.
- Correlated play: players' choices may be linked through a shared signal or conditional probabilities.
- Probability simplex: the set of all valid probability distributions over a player's strategies; boundary means some strategies have probability zero.
- Popper measures (Spohn): a way of defining conditional probabilities even when the conditioning event has probability zero.
- Pareto-dominating: an outcome that makes every player at least as well off, and some strictly better off.
- Prisoner's Dilemma family: a class of two-player games with a similar payoff structure to the classic Prisoner's Dilemma. · level: research-level

<details><summary>Original abstract</summary>

We prove that every Nash equilibrium is a dependency equilibrium and study the behavior of the latter at the boundary of the probability simplex, mainly using the characterization through Popper measures as proposed by W. Spohn. We provide an algorithm to decide whether any given point is a dependency equilibrium and in the case of binary two-players games we compute explicit linear constraints in the entries of the payoff matrices characterizing dependency equilibria on the boundary of the probability simplex. This result is also extended to two-players games where one player has only two strategies. Furthermore, we introduce the class of strategy differentiating games and we characterize for which of them there exists a dependency equilibrium Pareto-dominating all Nash equilibria. In particular, we show that this is the case for all games in the well known Prisoner's Dilemma Family.

</details>

### [Buyer-Offering with a Reserve: Tight Bounds for Two-Cost Sellers, a Welfare Upper Bound, and the Failure of Gains-from-Trade Approximation](https://arxiv.org/abs/2612.03036)
*Saurav Bellam (University of Texas at Austin)* · `cs.GT` · arXiv:2612.03036v1 · relevance 0.07

- **In one sentence**: This paper pins down and tightens the worst-case welfare guarantee of the buyer-offering-with-a-reserve mechanism in bilateral trade, including exact results for two-cost sellers and failure results for gains-from-trade approximation.
- **In plain words**: The paper studies a simple way for one seller and one buyer to trade when neither knows the other's price range: the buyer makes an offer, subject to a reserve set by the seller. It asks how much of the best possible total gain from trade this mechanism is guaranteed to capture, no matter what the underlying value distributions are. The authors raise the known lower bound from 0.746 to 0.775, give example distributions showing no guarantee can exceed about 0.8015, and compute the exact guarantee when the seller's cost takes only two values.
- **Why it matters**: Bilateral trade with incomplete information is a central question in mechanism design, and the paper gives both tighter guarantees and matching-style limits, so the exact constant is narrowed to a small interval. The gains-from-trade results (a 2/3 guarantee for two-cost sellers and no constant-factor guarantee in general) show where this mechanism breaks down; I am not certain how far these results will shape later practice.
- **Background needed**: - Bilateral trade: one seller with a private cost and one buyer with a private value, who must agree on a price.
- Social welfare: the total gain from a trade that happens (buyer value minus seller cost); the optimal welfare is the best achievable if trade happens whenever it is efficient.
- Approximation guarantee: the worst-case fraction of optimal welfare a mechanism is guaranteed to reach over all possible distributions.
- Fixed-price mechanism: posting one price in advance; the text says no such mechanism can guarantee the 0.746 level.
- Reserve price: a minimum price the seller sets; randomized reserves draw it from a distribution.
- Gains from trade: the buyer's value minus the seller's cost on trades, measured against the first best (efficient outcome).
- Convex program and interval arithmetic: optimization technique and exact-bounds computation used to certify the 0.775 bound by computer.
- Lean 4: a proof assistant used to formally check parts of the argument. · level: research-level

<details><summary>Original abstract</summary>

In bilateral trade, Dobzinski and Shaulker (2026) showed that buyer-offering with a reserve guarantees a 0.746 fraction of the optimal social welfare, which no fixed-price mechanism can guarantee. The exact guarantee of the mechanism is not known. We study it from both sides. (i) We improve the guarantee to 0.775 for all distributions. The proof bounds the welfare of one buyer value under many reserves jointly; after a logarithmic change of variables these bounds form a convex program, and an explicit mixture of 71 reserves is then verified by computer in interval arithmetic. The bound is achieved by a randomized reserve that depends on the seller's distribution only and, up to an arbitrarily small loss, by one that depends on the buyer's distribution only. (ii) We give a pair of distributions on which every reserve obtains at most $\rho^* \approx 0.8015$ of the optimal welfare, where $\rho^*$ has a closed form in terms of the exponential integral; the guarantee therefore lies in [0.775, 0.8015]. (iii) When the seller's cost takes two values we determine the guarantee exactly; its minimum over such sellers is approximately 0.8706. (iv) For gains from trade the picture is different: with a two-cost seller the mechanism obtains exactly 2/3 of the first best in the worst case, and in general it has no constant-factor guarantee. We also show that buyer-offering without a reserve achieves $1-(1-1/k)^k$ of the optimal welfare against a seller with $k$ costs, state a conjecture for the exact guarantee with $k \ge 3$ costs, and show that the methods apply to the mirror-image mechanism, seller-offering with a price cap. Several of the results are formalized in Lean 4.

</details>

## Mathematical finance

### [VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting](https://arxiv.org/abs/2612.03947)
*Sayan Dhan, Selvaraju Natarajan* · `cs.LG` · arXiv:2612.03947v1 · relevance 0.18

- **In one sentence**: VolSDEFactor uses a grammar-constrained Transformer policy to search for symbolic factors that parameterize a local Ornstein-Uhlenbeck volatility model, and reports better cross-sectional IC, ICIR and QLIKE than ten baselines on four Chinese equity universes.
- **In plain words**: The paper is about forecasting how much stock prices will swing, which investors need to judge risk. The authors automatically search for simple mathematical formulas (factors) built from market data, then feed those factors into a standard model of random price movement to produce volatility forecasts. On four Chinese stock universes they report better scores than ten comparison methods, while running far fewer formula searches and keeping a smaller pool of candidate factors.
- **Why it matters**: Combining automated formula discovery with volatility modelling is a less-explored link than stock-return prediction, so it is a reasonable direction to watch. The text gives only the headline comparisons, so how well the gains hold up beyond these markets and this setup is not yet clear.
- **Background needed**: - Volatility: how much an asset's price fluctuates; forecasting it is central to risk management.
- Symbolic factor: a short mathematical formula over market variables used to rank or predict assets.
- Stochastic volatility model: a model in which volatility itself changes randomly over time.
- Ornstein-Uhlenbeck process: a random process that drifts back toward an average level, often used for quantities that mean-revert.
- IC and ICIR: measures of how well a ranking signal predicts returns across stocks; higher is better, and ICIR also rewards consistency.
- QLIKE: a loss function for volatility forecasts; lower is better.
- Transformer: a neural network architecture, here used to generate formulas token by token under grammar rules.
- Reinforcement-style policy: a generator that is trained using a reward, here the improvement in forecasting performance. · level: research-level

<details><summary>Original abstract</summary>

Accurate financial volatility forecasts help investors assess market risk and make informed investment decisions. While symbolic factor discovery has advanced stock return prediction, its integration with stochastic volatility modelling remains less explored. We propose VolSDEFactor, a framework that integrates symbolic factor discovery with stochastic volatility forecasting. A grammar masked policy uses a shared structure aware Transformer to generate formulas conditioned on partial expressions, retained factors, and their fitted decoder coefficients. The discovered factors parameterize a local Ornstein-Uhlenbeck process whose analytic conditional moments yield forward volatility forecasts. The policy learns from improvements in cross-sectional forecasting performance after refitting trial factor pools. Empirically, VolSDEFactor achieves the highest mean IC and ICIR and the lowest QLIKE across four Chinese equity universes compared with ten baselines, while using 97% fewer formula discovery attempts and a 60% smaller factor pool capacity compared with recent symbolic alpha discovery baselines.

</details>

### [Reinforcement Learning of Active Weights for Portfolio Optimization](https://arxiv.org/abs/2612.04137)
*Joshua Rosaler, Keiko Kimura, Hanyi Chen et al.* · `q-fin.CP` · arXiv:2612.04137v1 · relevance 0.15

- **In one sentence**: The paper trains a reinforcement learning agent to output active tilts relative to a benchmark portfolio, rewarding it with a differential information ratio, and tests this on 11 SPY sector ETFs against cap-weighted and equal-weighted benchmarks and mean-variance baselines.
- **In plain words**: The paper looks at how to use a learning computer program to manage a stock portfolio so that it beats a reference index. Instead of having the program choose every holding from scratch, it only learns how much to tilt away from the index's own weights. As a small test on 11 sector funds, the authors report that this approach beat both of two index benchmarks and the matching traditional optimization strategies.
- **Why it matters**: Many investment strategies are judged by how much they beat a benchmark, so framing the learning problem around that goal is a sensible design choice. The text presents this as a proof of concept on a small universe, so its general usefulness beyond these tests is not established here.
- **Background needed**: - Portfolio weights: the share of money placed in each asset.
- Benchmark: a reference index (here SPY, the S&P 500 fund, and an equal-weighted version) that active managers try to beat.
- Active weights: the difference between a portfolio's holdings and the benchmark's holdings.
- Information ratio: average excess return over the benchmark divided by how much that excess return varies; higher means more consistent outperformance.
- Differential Sharpe ratio: a reward signal that updates step by step, adapted from the Sharpe ratio (return per unit of risk).
- Reinforcement learning: a method where an agent learns by trial and reward, adjusting its actions to maximize cumulative reward.
- Mean-variance optimization: a classic method that picks weights balancing expected return against risk.
- GICS sector ETFs: funds that each track one industry sector of the US stock market. · level: research-level

<details><summary>Original abstract</summary>

While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the RL agent to learn only tilts with respect to a given set of benchmark weights rather than full portfolio weights, this approach reduces the burden placed on the RL agent in its goal to surpass the benchmark. Focusing on information ratio as the central measure of out-of-sample performance, we introduce the differential information ratio - a straightforward generalization to the context of active management of (Moody & Saffell, 1998)'s differential Sharpe ratio - as our reward function. Like (Sood et al, 2026), who use the differential Sharpe ratio for their RL reward, we compare our RL approach to strategies based on traditional mean-variance-optimization (MVO) methods, but within the context of an active management approach, where the RL agent learns active weights with respect to a given benchmark and the reward is defined specifically with respect to the benchmark. As a proof of concept, we implement our study on a universe of 11 SPY GICs sector ETFs for both a cap-weighted benchmark (SPY), and an equal-weighted benchmark, showing that our active RL-based methodology surpasses both benchmarks and the corresponding active MVO-based strategies.

</details>

## Financial markets

### [From Forecast Error to Trading Outcomes: A Chronological Decision-Layer Evaluation of Frozen Models in Hourly Bitcoin](https://arxiv.org/abs/2612.03609)
*Jan Wo{\l}yniak, Robert \'Slepaczuk* · `q-fin.ST` · arXiv:2612.03609v1 · relevance 0.05

- **In one sentence**: A chronological evaluation of 45 frozen hourly Bitcoin forecast streams from seven model families, passed through a decision layer with abstention, threshold adaptation and annual configuration selection, finds that forecast-driven trading procedures lose money net of 10 bp costs while simple reversal and cash do better than most.
- **In plain words**: The paper asks whether computer forecasts of hourly Bitcoin prices can be turned into a profitable trading strategy. The authors tested 45 fixed forecasting models over 2018 to 2025, using 2017 data to set up the rules, and traded at prices realistically available a minute after each hour. Every forecasting approach lost money after trading costs, and a simple buy-and-hold strategy and even a basic reversal rule did better than most of them.
- **Why it matters**: It is a careful out-of-sample test that separates forecast accuracy from trading value, a gap that is often glossed over in market-prediction work. The text does not say how broadly the findings extend beyond Bitcoin or this specific decision design, so its wider reach is uncertain.
- **Background needed**: - Forecast streams: sequences of predictions made by a model at each time step, here for hourly Bitcoin returns, frozen so they cannot be retrained on the test period.
- Mean absolute error (MAE): the average size of a forecast miss, ignoring direction; the paper finds models do worse than simply assuming the current price persists.
- Decision layer: the rules that turn a forecast into a trade, including abstaining (staying out) when signals are weak.
- Basis points (bp): hundredths of a percent; 10 bp per unit of exposure change is the assumed trading cost.
- Buy-and-hold: buying once and holding; used here as the benchmark (918.57% cumulative return on the same data).
- Block resampling: a statistical method that reshuffles chunks of time-ordered data to estimate whether results could be luck; the paper reports that all reference comparisons include zero.
- Cash: holding no position, which the paper finds outperforms all tested procedures. · level: research-level

<details><summary>Original abstract</summary>

We evaluate 45 frozen forecast streams from seven families through a chronological decision layer with abstention, IR* threshold adaptation and annual configuration selection. We use 2017 calibration histories and 65,646 common return intervals in 2018-2025, execute at one-minute-delayed opens and charge actual exposure changes. We find higher H1 mean absolute error than origin-price persistence for every family. At ten basis points per exposure-unit change, all seven annual-selected procedures lose net capital, with cumulative returns between -47.03% and -6.84%; every common H1 procedure also loses. Fully invested buy-and-hold BTC returns 918.57% on the same marks, while model procedures hold sparse exposures. Under the same selector, reversal loses less than every annual-selected model account and six of seven common H1 accounts; cash outperforms all of them. Large forecast deviations often oppose preceding price changes, but their subsequent returns and tail sample sizes differ substantially. We replay H1 threshold selection and switching costs in block resampling; every reference simultaneous interval against buy-and-hold or active controls includes zero.

</details>

### [Diffusion of the correlation matrix of stock returns: empirical patterns and a model driven by the volatility of risk factors](https://arxiv.org/abs/2612.04096)
*Sebastien Valeyre* · `q-fin.PM` · arXiv:2612.04096v1 · relevance 0.04

- **In one sentence**: The paper measures how the correlation matrix of 500 stocks' five-minute returns evolves, reduces it to 23 market-neutral risk factors, and shows that a model where only factor volatilities are stochastic (with constant factor correlations) reproduces the observed diffusion of eigenvectors better than five standard alternatives calibrated on a single parameter.
- **In plain words**: Stock prices that move together are often summarised in a large table of correlations, and that table changes over time, but noisy measurements make the real changes hard to see. The authors use five-minute price moves for 500 stocks, boil them down to 23 risk factors built from financial information, and track how the main patterns in those factors shift from day to day. They then compare a simple model, in which only the size of each factor's swings varies randomly, against five standard models, and find it fits the held-out measurements best.
- **Why it matters**: Understanding how correlations between assets shift matters for portfolio risk and diversification, which is why the question has practical weight. The text supports the claim that the proposed model fits better than the chosen alternatives on quantities not used for calibration, but it does not show how it performs out of sample over other periods or markets.
- **Background needed**: - A correlation matrix lists how strongly each pair of stocks tends to move together.
- Returns: percentage price changes; here measured every five minutes.
- Eigenvalues and eigenvectors: the main "directions" of co-movement in a table of correlations and how strong each one is.
- Market-neutral risk factors: combinations of stocks designed to be insensitive to the overall market going up or down.
- Stochastic volatility: a model in which the size of price swings is itself random and changes over time.
- Wishart processes, Wright-Fisher diffusion, random walks on rotation matrices: standard mathematical models for evolving random matrices, used here as benchmarks.
- Calibration: fitting a model's parameter to part of the data, then testing it on other features. · level: research-level

<details><summary>Original abstract</summary>

Measuring how the correlation matrix of stock returns changes over time is difficult, because the changes of the true matrix are hidden by measurement noise. We use five minute returns and reduce the matrix of 500 stocks to 23 market-neutral risk factors built from financial information, which makes it possible to measure the increments of the matrix. We characterise them by two patterns: the growth with the time lag of their largest eigenvalue, and the distribution of their eigenvalues. We consider a model in which only the volatilities of the risk factors are stochastic, a stochastic volatility model with constant correlations applied to the factors instead of the assets. Because the factors are not orthogonal, this is sufficient to make the eigenvectors diffuse: the leading eigenvectors are invested, at each date, in the factors that are the most volatile at that date. We compare this model with five standard models, based on Wishart processes, on the Wright-Fisher diffusion and on random walks on rotation matrices. Each model is calibrated on a single parameter, and the models are judged on the quantities that were not used in the calibration. The model driven by the factor volatilities is the closest to the measurements

</details>

## Signal processing

### [Diffusion-Enhanced Joint Channel Estimation and Data Detection for Asynchronous Cell-Free Massive MIMO Systems](https://arxiv.org/abs/2612.02994)
*Gangle Sun, Xiayang Chen, Yuqi Chen et al.* · `eess.SP` · arXiv:2612.02994v1 · relevance 0.11

- **In one sentence**: A diffusion-model-enhanced receiver that jointly estimates channels and detects data in asynchronous cell-free massive MIMO uplinks, exploiting delay-angle sparsity and unfolded into a trainable layer-wise architecture.
- **In plain words**: Wireless networks often use many distributed antennas (access points) that work together to receive signals from phones or devices. Because these antennas sit in different places, their signals arrive at slightly different times, which makes it hard to tell what channel the signal travelled through and what data was sent. This paper proposes a receiver that estimates the channel and decodes the data together, using both known physical patterns and statistics learned by a generative AI method called diffusion.
- **Why it matters**: Reliable uplink reception is a practical bottleneck for cell-free networks, which are a candidate design for future wireless systems. The paper reports that its receiver beats representative baselines in simulations, but the text gives no further detail on the size or conditions of that gain, so its practical significance is not yet established.
- **Background needed**: - Massive MIMO: using many antennas at once to send and receive more data.
- Cell-free architecture: many distributed access points cooperate instead of one large base station per cell.
- Asynchronous propagation: signals from different access points arrive at different times.
- Channel estimation: working out how a signal was distorted on its path.
- Data detection: recovering the transmitted bits from the received signal.
- Sparsity in the delay-angle domain: the channel is dominated by a few paths, which can be exploited.
- Diffusion models: a class of generative AI that learns to produce realistic samples; here used as a learned prior on channel statistics.
- Algorithm unfolding: turning an iterative algorithm into a fixed number of trainable network layers. · level: research-level

<details><summary>Original abstract</summary>

Cell-free massive multiple-input multiple-output (CF-mMIMO) is a promising architecture for future wireless networks, offering improved spectral efficiency through distributed access point (AP) cooperation. However, asynchronous propagation across geographically distributed APs makes reliable uplink reception challenging. This paper investigates joint channel estimation and data detection (JCD) for asynchronous CF-mMIMO systems. By exploiting delay--angle domain sparsity, we develop a diffusion-enhanced JCD receiver framework that combines model-driven analytic priors with data-driven diffusion priors to exploit explicit channel sparsity and learned channel statistics. For efficient implementation, the resulting iterative JCD receiver is unfolded into a trainable architecture with layer-wise adaptive prior fusion. Simulation results show that the proposed receiver outperforms representative baselines in both channel estimation and data detection.

</details>

### [G2AN: Wasserstein generative adversarial networks with multi-conditional classification for gait signals in extreme data scarcity](https://arxiv.org/abs/2612.03846)
*Thomas Gosney, Marios Impraimakis* · `cs.LG` · arXiv:2612.03846v1 · relevance 0.09

- **In one sentence**: The paper proposes a multi-conditional Wasserstein GAN with gradient penalty (G2AN) that generates synthetic vertical ground reaction force gait signals conditioned on Hoehn & Yahr severity stage, and tests these as augmentation for Parkinson's disease detection and severity staging on a very small dataset.
- **In plain words**: Gait sensors record how forces change under a person's feet as they walk, and these recordings can help spot Parkinson's disease, but there are very few labelled examples. The authors built a computer model that invents realistic fake walking recordings for each disease severity stage, then added these to the real data to train classifiers. They report that this raised binary detection accuracy from 65% to 85% and four-stage severity accuracy from 32% to 76%.
- **Why it matters**: Small medical datasets limit how well AI tools can be trained, so a way to expand them could matter for monitoring progressive neurological conditions. The text reports gains mainly on the most under-represented severity class, but it does not show how well these results hold on larger or independent datasets, so the practical value remains unclear.
- **Background needed**: - Gait analysis: measuring how a person walks, here via vertical ground reaction force (the upward push of the ground under each foot).
- Parkinson's disease: a progressive brain disorder affecting movement; the Hoehn & Yahr scale grades its severity in stages.
- Data augmentation: creating extra artificial training examples to make a small dataset go further.
- Generative adversarial network (GAN): two neural networks, one generating fake samples and one judging them, trained against each other.
- Wasserstein GAN with gradient penalty: a more stable GAN training variant that measures how different real and fake distributions are.
- Conditional generation: the generator is told a label (here, severity stage) so it produces samples of that class.
- Classification accuracy: the share of test cases labelled correctly; binary means two classes, four-class means four. · level: research-level

<details><summary>Original abstract</summary>

The artificial intelligence introduction to signal processing is constrained by the scarcity of labelled data, particularly for gait analysis which has a great impact in bio-measurement and progressive neurological conditions such as Parkinson's disease. Synthetic data augmentation, in which artificial training samples are generated to expand the effective dataset, offers a route around this constraint. This study develops a novel gait multi-conditional Wasserstein generative adversarial network (G2AN) with gradient penalty to generate synthetic vertical ground reaction force gait signals conditioned on Hoehn & Yahr severity stage and evaluate them as augmentation for downstream Parkinson's disease classification. Synthetic-data augmentation raised binary Parkinson's disease detection accuracy from 65% to 85% and four-class severity staging accuracy from 32% to 76%, with the largest gains observed on the most under-represented severity class. The approach suggests that generative augmentation may offer a tractable route to improving severity classification on extremely small gait datasets.

</details>

## Audio and speech

### [Beyond Recognition Accuracy: Efficient CPU Streaming ASR for Dysarthric Speech](https://arxiv.org/abs/2612.03556)
*Sanjid Hasan, Zaina Rahman, Suhita Islam Aurthi et al.* · `cs.SD` · arXiv:2612.03556v1 · relevance 0.13

- **In one sentence**: A CPU-friendly streaming speech recognizer for dysarthric (motor-speech-impaired) speech, built on a fine-tuned causal Zipformer transducer with INT8 ONNX export, reporting leaderboard results on the SAPC2 Track 2 challenge plus a perceptual-clarity analysis and a small CNN-GRU prototype.
- **In plain words**: This paper describes a speech-to-text system designed to transcribe real-time speech from people whose speech is hard to understand because of muscle or nerve conditions affecting articulation. The authors fine-tuned a small model so it can run live on an ordinary computer processor, and reported that it beat a stated baseline on an official test set. They also found that transcription errors tracked how clear listeners judged the speech to be, perhaps even more than the medical cause of the speech difficulty.
- **Why it matters**: Speech recognition that works for atypical speakers and runs on ordinary hardware could make voice-based tools more accessible. The finding that clarity to listeners predicts errors at least as well as medical diagnosis is a useful angle for evaluating such systems, though the results come from one challenge and a 100-recording local subset, so generality is unclear.
- **Background needed**: - Streaming ASR: software that transcribes speech as it arrives, in small chunks, rather than after the whole recording.
- Dysarthria: slurred or hard-to-follow speech caused by neurological or muscular conditions.
- Zipformer / transducer: a neural network architecture commonly used for speech recognition.
- CER / WER: character and word error rates; lower is better.
- Greedy vs. beam search: fast single-best decoding versus keeping several candidate transcriptions to choose from, which is slower but often more accurate.
- INT8 / ONNX: compressing numbers to 8-bit integers and using a portable model format to speed up inference on CPUs.
- Latency (first-token, last-token): how long the system takes to start and finish producing output.
- SpecAugment: a training technique that masks parts of the audio spectrogram to improve robustness. · level: research-level

<details><summary>Original abstract</summary>

Real-time dysarthric speech recognition is difficult because articulation varies widely across speakers while streaming systems must run under strict CPU latency limits. We present our Track 2 (Streaming ASR) system for the Speech Accessibility Project Challenge 2 (SAPC2). We fine-tuned a 66.1M-parameter causal Zipformer transducer on the SAPC2 training set, supplemented with TORGO recordings and 41,850 synthetic utterances from Qwen and Kokoro TTS. Training used randomized causal chunk sizes, SpecAugment, and acoustic perturbations. We also expanded the vocabulary from 500 to 510 tokens to emit digits directly while keeping the original token IDs intact. For CPU deployment, we exported the model to mixed-precision INT8 ONNX and streamed 100-ms audio chunks through sherpa-onnx. On the official Test1 leaderboard, our greedy model reached 22.18% CER and 31.73% WER, beating the 34.59% CER baseline, with a 1.38 s median stable first-token latency and 117 ms last-token delay. On a 100-recording local subset, 4-path beam search further lowered WER to 19.47% (12.59% CER). Perceptual annotations of 437 samples show that recognition errors track perceived speech clarity (19.30% WER on clear vs. 57.28% on unclear speech) at least as strongly as medical etiology. Finally, we introduce Cadrate ASR, a 2.70M-parameter dual-rate CNN-GRU prototype that cuts CPU compute time below Zipformer, highlighting the trade-off between raw inference speed and recognition accuracy.

</details>

### [Swarlekha: Resource-Constrained Adaptation of Chatterbox for Nepali Text-to-Speech and Zero-Shot Voice Cloning](https://arxiv.org/abs/2612.02468)
*Indra Prasad Sapkota, Sneha Chhetri, Ashish Sigdel et al.* · `cs.SD` · arXiv:2612.02468v1 · relevance 0.10

- **In one sentence**: Swarlekha adapts the pretrained Chatterbox text-to-speech model to Nepali using a custom Devanagari tokenizer and rank-8 low-rank adaptation of its speech-token predictor, with zero-shot voice cloning and a web demo.
- **In plain words**: This paper describes how a team took an existing speech-generation system, trained mainly for English, and adjusted it so it can read Nepali aloud and copy a speaker's voice from a short sample. They used publicly available Nepali recordings and transcripts from OpenSLR and trained for over 60 hours on limited hardware. A listening test with 30 usable responses gave an average naturalness-style score of 4.09 out of 5.
- **Why it matters**: It is a concrete example of how small languages with little labeled speech data might get usable voice synthesis by building on existing pretrained models rather than training from scratch. The text is a single project report with a small listening test, so its results show feasibility rather than a general advance, and the authors themselves flag reference-audio quality, pronunciation, and reproducibility of evaluation as open issues.
- **Background needed**: - Text-to-speech (TTS): software that turns written text into spoken audio.
- Zero-shot voice cloning: producing speech in a voice from a short reference clip, without retraining for that speaker.
- Pretrained model: a system already trained on large data that can be reused and adapted.
- Tokenizer (byte-pair): splits text into smaller units the model can process; a Devanagari tokenizer is built for the Nepali script.
- Low-rank adaptation (LoRA): a cheap way to fine-tune only a small set of added parameters instead of the whole model; rank-8 sets the size of those additions.
- Speech tokens: discrete units that represent sound, which the model predicts before a vocoder converts them to audio.
- Vocoder: the component that turns predicted speech representations into an audible waveform.
- Mean opinion score (MOS): a 1-to-5 human rating scale where higher means better.
- Fundamental frequency (F0) / pitch: the main pitch of a voice; RMSE measures average error in Hz.
- Cosine similarity: a score of how close two speaker embeddings are; 1 is identical.
- FP16 and gradient accumulation: techniques to save memory and train with limited hardware. · level: intermediate

<details><summary>Original abstract</summary>

Pretrained speech synthesis models offer a practical foundation for extending text-to-speech (TTS) to languages with limited paired speech and training resources. We present Swarlekha, a Nepali adaptation of Resemble AI's Chatterbox that combines a custom Devanagari byte-pair tokenizer with rank-8 low-rank adaptation of its T3 speech-token predictor. The speaker encoder, acoustic generator, and vocoder retain their pretrained weights. Corpus preparation uses publicly available Nepali audio and the accompanying transcriptions from OpenSLR, with audio standardization, voice activity detection, segmentation, and manifest construction. The training and validation splits contain 9,213 and 484 utterances, respectively, with mean durations of 3.52 and 3.55 seconds. Training uses FP16, a microbatch size of one, and 16-step gradient accumulation. The run exceeds 60 hours and ends at 35,900 of 50,000 planned steps, with the best validation loss of 2.1919 obtained at step 35,000. A listening evaluation with 30 usable responses yields a composite mean opinion score of 4.09/5 across naturalness, pronunciation, audio quality, and speaker similarity. Objective evaluation yields speaker embedding cosine similarity of 0.92, fundamental-frequency RMSE of 6.68 Hz, and pitch correlation of 0.93. A web application integrates Nepali and English synthesis pathways with reference-audio input, progress updates, playback, and download. The findings support the practical feasibility of adapting a pretrained speech-token pipeline for Nepali under constrained compute, while highlighting reference quality, pronunciation, and evaluation reproducibility as priorities for further work.

</details>

## Control systems

### [T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics](https://arxiv.org/abs/2612.03242)
*Zeyu Shen, Shiji Peng, Enrique Mallada et al.* · `cs.RO` · arXiv:2612.03242v1 · relevance 0.17

- **In one sentence**: T2S-MPC is a fully online learning-based model predictive control framework that updates a neural residual dynamics model on two timescales (fast output layer, slow hidden layer) and linearizes it for real-time control under continuously changing dynamics.
- **In plain words**: Robots often face conditions that shift during operation, such as gusts of wind or changing ground contact, so the mathematical model the controller uses becomes inaccurate. This paper proposes a controller that keeps correcting its internal model while it runs, updating the most recent parts quickly and the deeper parts more slowly. The authors report tests on simulated quadrotor wind tracking, quadruped walking on changing terrain, and a physical quadrotor in varying wind, where it outperformed learning-based controllers they compared against.
- **Why it matters**: Keeping a controller's model accurate while conditions keep changing is a core problem for robots working outside the lab, and the two-timescale update is a concrete design choice that others could test. The text does not give enough detail to judge how large the gains are or how it compares with non-learning adaptive controllers.
- **Background needed**: - Model predictive control (MPC): a controller that repeatedly plans a short future trajectory using a model of the system and applies the first step.
- Model mismatch: when the real system behaves differently from the model the controller assumes.
- Residual dynamics model: a learned correction added on top of a basic physics model.
- Neural network layers: the output layer is the final mapping; hidden layers are the internal feature representation beneath it.
- Two-timescale updates: different parts of a model are updated at different speeds, fast for quick adaptation and slow for stable learning.
- Online learning: the model keeps learning from data as the robot runs, not only during an offline training phase.
- Quadrotor: a small drone with four rotors; quadruped: a four-legged walking robot. · level: research-level

<details><summary>Original abstract</summary>

Robots deployed in the physical world often operate under time-varying dynamics, where evolving disturbances, contact conditions, and system properties can cause persistent model mismatch and degrade closed-loop performance. Learning-based model predictive control (MPC) provides a natural framework for addressing this mismatch, but existing online approaches face challenges in continuously adapting ex- pressive dynamics models while meeting tight computational requirements. We propose two-timescale model predictive control (T2S-MPC), a fully online learning-based MPC framework for real-time con- trol under continuously changing dynamics. T2S-MPC learns a neural residual dynamics model using a two-timescale update scheme: the linear output layer adapts rapidly to recent changes, while the hidden- layer representation is refined more slowly using accumulated deployment data. A time-conditioned dy- namics model captures temporal variation over the prediction horizon, while a local linear approxima- tion of the learned residual enables efficient integration with MPC. We evaluate T2S-MPC on quadro- tor tracking under time-varying wind and quadruped locomotion under changing environmental condi- tions, with further hardware validation on a physical quadrotor under dynamically varying wind. Results demonstrate effective online adaptation and real-time closed-loop control under continuously evolving dy- namics, outperforming learning-based MPC baselines. Code and demonstration videos are available at https://github.com/Zeyuu0920/real-time-T2S-MPC.

</details>

### [Prediction-Conditioned Reach-Avoid Control Barrier Value Functions](https://arxiv.org/abs/2612.03432)
*Hyeontae Sung, Zeyuan Feng, Somil Bansal et al.* · `cs.RO` · arXiv:2612.03432v1 · relevance 0.15

- **In one sentence**: A prediction-conditioned reach-avoid value function, used as a barrier in a minimal-intervention safety filter with a GPU-parallelized particle-based chance-constrained extension, for safe crowd navigation among stochastic pedestrians.
- **In plain words**: Robots that move among people need to avoid collisions without being so cautious that they barely move. This paper combines two existing styles of safety planning: short-horizon planners that trust predicted human movements, and long-horizon safety guarantees that assume the worst case. The authors report that their method, tested with up to 10 simulated pedestrians, had substantially fewer collisions than the baselines while staying about as efficient as the best-performing baseline.
- **Why it matters**: Safe yet non-conservative motion around people is a practical bottleneck for mobile robots in crowded spaces such as hospitals, stations, and warehouses. The approach is a possible route to pairing learned predictions with formal safety guarantees, though the text alone does not show how it would perform outside the tested scenarios.
- **Background needed**: - Model predictive control (MPC): planning a short sequence of actions over a finite time window, then re-planning.
- Chance-constrained planning: requiring that the probability of collision stays below a set threshold, rather than requiring zero collisions.
- Hamilton-Jacobi reachability: a method that computes the set of states from which a system can be kept safe forever, assuming worst-case behavior of others; often conservative.
- Control barrier / value function: a scoring function over states that certifies safety and tells the controller how to stay inside the safe region.
- Safety filter: a layer that minimally modifies a nominal robot command only when needed to stay safe.
- Reach-avoid: reaching a goal region while avoiding unsafe regions.
- Particle-based sampling: representing uncertain future agent positions with many random samples; GPU parallelization runs these computations simultaneously for speed. · level: research-level

<details><summary>Original abstract</summary>

Navigating dense, human-populated environments requires autonomous robots to be both safe and non-conservative. Prediction-based planners, such as chance-constrained MPC, enable efficient motion over a finite horizon but can steer into states where future collisions become inevitable beyond the prediction horizon. Meanwhile, Hamilton-Jacobi reachability guarantees infinite-horizon safety under worst-case assumptions, commonly resulting in overly cautious behavior. We resolve this dilemma with a prediction-conditioned reach-avoid framework, in which the robot avoids collisions under predicted agent trajectories while steering out of the worst-case unsafe set within the prediction window. The resulting value function acts as a barrier function in a minimal-intervention safety filter, guaranteeing infinite-horizon safety against the predicted behavior. To handle multiple stochastic agents in real time, we introduce a GPU-parallelized, particle-based chance-constrained extension of the filter, which leverages a learned reach-avoid value function conditioned on forecasted action sequences. Evaluated in multi-pedestrian crowd navigation scenarios with up to 10 agents, our method achieves substantially fewer collisions than standard reachability and chance-constrained MPC baselines, while remaining comparable in efficiency with the most performant baseline.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 35 | 35 | 2 |
| Differential geometry | 48 | 48 | 2 |
| Partial differential equations | 67 | 67 | 2 |
| Harmonic analysis | 49 | 49 | 2 |
| Complex analysis | 10 | 10 | 2 |
| Operator algebras and spectral theory | 25 | 25 | 2 |
| Algebra | 38 | 38 | 2 |
| Representation theory | 14 | 14 | 2 |
| Number theory | 38 | 38 | 2 |
| Algebraic geometry | 33 | 33 | 2 |
| Topology | 22 | 22 | 2 |
| Dynamical systems | 26 | 26 | 2 |
| Combinatorics | 80 | 80 | 2 |
| Numerical analysis | 38 | 38 | 2 |
| Logic and foundations | 10 | 10 | 2 |
| Mathematical physics | 59 | 59 | 2 |
| Optimization and control | 35 | 35 | 2 |
| Statistics theory | 17 | 17 | 2 |
| Statistical methods and applications | 32 | 32 | 2 |
| AI industry news | 57 | 55 | 5 |
| Model architectures and training | 69 | 69 | 2 |
| Machine learning theory | 14 | 14 | 2 |
| Large language models | 48 | 48 | 2 |
| Computer vision | 243 | 243 | 2 |
| Reinforcement learning | 41 | 41 | 2 |
| AI safety and alignment | 26 | 26 | 2 |
| Interpretability | 8 | 8 | 2 |
| AI for mathematics | 9 | 9 | 2 |
| Robotics and embodied AI | 112 | 112 | 2 |
| Security and cryptography | 39 | 39 | 2 |
| Algorithms and complexity | 21 | 21 | 2 |
| Programming languages and formal methods | 31 | 31 | 2 |
| Systems and networking | 45 | 45 | 2 |
| Human-computer interaction | 19 | 19 | 2 |
| Information theory | 22 | 22 | 2 |
| High-energy theory and gravity | 110 | 110 | 2 |
| Statistical physics | 42 | 42 | 2 |
| Condensed matter | 50 | 50 | 2 |
| Particle physics | 71 | 71 | 2 |
| Nuclear physics | 23 | 23 | 2 |
| Quantum information and computing | 95 | 95 | 2 |
| Optics and atomic physics | 27 | 27 | 2 |
| Fluids and plasma | 35 | 35 | 2 |
| Biological physics | 4 | 4 | 2 |
| Climate, atmosphere and Earth | 14 | 14 | 2 |
| Cosmology | 32 | 32 | 2 |
| Galaxies | 64 | 64 | 2 |
| Exoplanets and planetary science | 22 | 22 | 2 |
| High-energy astrophysics | 49 | 49 | 2 |
| Stars and the Sun | 46 | 46 | 2 |
| Chemical physics | 21 | 21 | 2 |
| Materials science | 46 | 46 | 2 |
| Soft matter and polymers | 21 | 21 | 2 |
| AI for chemistry and materials | 18 | 18 | 2 |
| Biochemistry | 38 | 35 | 2 |
| Pharmacology and drug discovery | 17 | 13 | 1 |
| Computational and systems biology | 181 | 177 | 2 |
| Neuroscience | 149 | 145 | 2 |
| Genetics and genomics | 53 | 50 | 2 |
| Cell and molecular biology | 95 | 91 | 2 |
| Immunology and microbiology | 106 | 102 | 2 |
| Cancer biology | 46 | 42 | 2 |
| Ecology and evolution | 100 | 96 | 2 |
| Plant biology | 32 | 28 | 2 |
| Bioengineering and synthetic biology | 45 | 41 | 2 |
| Mathematical biology (arXiv) | 10 | 10 | 2 |
| Epidemiology | 27 | 23 | 2 |
| Infectious diseases | 12 | 8 | 2 |
| Public and global health | 20 | 16 | 2 |
| Psychiatry and neurology | 32 | 28 | 2 |
| Oncology | 5 | 4 | 0 |
| Health informatics and medical AI | 13 | 9 | 2 |
| Econometrics and applied economics | 12 | 12 | 2 |
| Economic theory | 12 | 12 | 2 |
| Game theory and algorithmic economics | 9 | 9 | 2 |
| Mathematical finance | 12 | 12 | 2 |
| Financial markets | 16 | 16 | 2 |
| Signal processing | 32 | 32 | 2 |
| Audio and speech | 12 | 12 | 2 |
| Control systems | 37 | 37 | 2 |

<!-- {% endraw %} -->
