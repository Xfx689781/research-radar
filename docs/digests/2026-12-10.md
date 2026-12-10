# Research digest · 2026-12-10
<!-- {% raw %} -->

New papers posted from about 2026-12-09 to 2026-12-10 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)** (Computational and systems biology): Researchers try to work out which genes switch other genes on or off by looking at gene activity measured in individual cells. Different studies process this data and score their results in different ways, so their answers are hard to compare. This paper presents a shared, open toolkit that runs the whole pipeline from raw counts to scoring, and uses it to test many methods on many public datasets.
- **[Verifying Distributed Systems with Self-Checking Workloads](https://arxiv.org/abs/2612.15270)** (Systems and networking): Distributed systems, such as databases and coordination services that run across many machines, are hard to get fully right because of crashes, network failures, and many operations happening at once. This paper describes a way to state correctness goals as ordinary test-like programs that send client requests and check the results, and then uses AI agents to produce machine-checked mathematical proofs that these programs never fail. The authors report applying this to nine open-source production and research systems, including a linearizability check of etcd's Raft library.
- **[Genome-wide Association Studies for Categorical Traits](https://www.biorxiv.org/content/10.64898/2026.12.06.771649v1)** (Genetics and genomics): Genetic studies often look for DNA variants linked to a trait, but most tools only handle yes/no traits or simple measurements. This paper describes a way to run these searches on traits with several categories, such as unordered groups or ranked scores, while accounting for the fact that people or plants in a study may be related. The authors report that faster approximate versions give results similar to the exact method on simulated data, and they show examples using rice and human data.

## Probability

### [Topological end structure of invariant percolations on planar graphs](https://arxiv.org/abs/2612.14884)
*Tom Garcia-Sanchez* · `math.PR` · arXiv:2612.14884v1 · relevance 0.18

- **In one sentence**: The paper classifies, for invariant percolations on quasi-transitive planar graphs, the possible counts of infinite clusters with exactly 1, 2, or infinitely many topological ends, separating amenable from nonamenable cases, and shows when the percolation can be reduced to an invariant forest with the same connectivity and end structure.
- **In plain words**: The paper studies random patterns of connected pieces on an infinite, evenly repeating network drawn in a flat plane. It asks how many infinite connected pieces there can be, and how many "ends" each one has (ends describe how a piece escapes to infinity, such as along one path or in many directions). The authors give a full list of the possible combinations, with examples for each, and show when the random pattern can be simplified to a tree-like structure without changing its connections or ends.
- **Why it matters**: Its results tell us which combinations of infinite connected pieces are possible in random models on regular planar networks, which is a central question in percolation theory. The text does not say which applications or further connections the authors have in mind, so the wider significance is unclear from this summary alone.
- **Background needed**: - Percolation: each edge or vertex of a graph is randomly kept or removed, producing connected clusters.
- Infinite graph and invariance: the random rule looks the same from every vertex of an evenly repeating (quasi-transitive) graph.
- Planar graph: a network that can be drawn on a plane without edges crossing.
- Amenable vs. nonamenable: amenable graphs grow slowly (like a grid), nonamenable ones branch out very fast (like a tree).
- Topological ends: the number of distinct ways an infinite connected piece escapes to infinity, measured in the plane's topology.
- Forest: a graph with no cycles, made of tree components. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the geometry of infinite clusters in invariant percolations on quasi-transitive planar graphs. We investigate the number of infinite clusters having exactly $k$ topological ends, for each $k\in\{1,2,\infty\}$. We refer to the collection of these numbers as the end structure of the percolation. Our main result classifies the possible end structures in this setting, distinguishing between the amenable and nonamenable cases, with examples realizing all cases. As a byproduct of our proofs, we also determine when the percolation can be reduced to an invariant forest preserving both its connectivity and end structure.

</details>

### [Simple pure-jump strict local martingales from continuous-time Markov chains](https://arxiv.org/abs/2612.14129)
*Jesse Goodman* · `math.PR` · arXiv:2612.14129v1 · relevance 0.17

- **In one sentence**: The paper gives simple explicit examples of non-negative pure-jump strict local martingales, built as non-negative harmonic functions of continuous-time discrete-space Markov chains, and a simple test for when such a local martingale is a true martingale.
- **In plain words**: The paper studies random processes that move only by sudden jumps, such as a counter that changes in discrete steps at random times. A "fair game" in the probability sense is a martingale, and a local martingale is a weaker version that is fair only locally, so it can drift in a way that breaks the fairness over the long run. The authors build very simple examples of non-negative jumping processes of this weaker kind and give a checkable test for when they do behave as true fair games.
- **Why it matters**: Knowing when a local martingale is a genuine martingale matters for pricing and risk models in finance, where a model that looks fair locally can give wrong prices if it is not. The text is short, so its wider significance and any links to applications are not shown here.
- **Background needed**: - Martingale: a process whose expected future value, given the past, equals its current value (a "fair game").
- Local martingale: a process that is a martingale only up to random stopping times; it can fail to be a true martingale.
- Strict local martingale: a local martingale that is not a true martingale.
- Continuous-time Markov chain: a process that jumps between discrete states at random times, where the next move depends only on the current state.
- Harmonic function: a function whose value at each state equals the average of its values after one random move; here it is used to build the processes.
- Pure-jump process: one that changes only by jumps, with no smooth drift or diffusion. · level: research-level

<details><summary>Original abstract</summary>

We present simple examples of non-negative pure-jump local martingales that are not martingales. These examples are constructed as non-negative harmonic functions applied to continuous-time discrete-space Markov chains. We give a simple test for determining whether such a local martingale will form a martingale.

</details>

## Differential geometry

### [Laplace Spectral Indices of Compact Helicoidal Minimal Surfaces in $\mathbb S^3$](https://arxiv.org/abs/2612.14670)
*Shilin Li* · `math.DG` · arXiv:2612.14670v1 · relevance 0.18

- **In one sentence**: The paper counts eigenvalues below 2 (and the multiplicity of 2) of the Laplace operator on compact positive-pitch helicoidal minimal surfaces in the unit 3-sphere outside the Lawson boundary family, reducing the threshold case to a Lamé operator analysed by Floquet theory.
- **In plain words**: The paper studies a family of special curved surfaces, called helicoidal minimal surfaces, that sit inside a round three-dimensional sphere and are closed up by repeating along a lattice. For the closed ones of positive pitch (a twist parameter) outside one known family, it gives finite formulas for how many natural vibration modes (Laplace eigenvalues) fall below a set threshold of 2, and for how often the threshold itself appears. The method splits the problem into simpler one-dimensional pieces and handles the borderline case with a known equation from physics, the Lamé equation.
- **Why it matters**: Counting spectral quantities of a surface tells us about its geometry and stability, and the text notes the induced metric is extremal for a normalized eigenvalue functional, which links the count to a variational property. The text does not say how broadly the methods extend beyond this family, so wider significance is uncertain.
- **Background needed**: - Minimal surface: a surface with zero mean curvature, locally the shape of a soap film.
- Unit 3-sphere: the set of points at unit distance from a center in four-dimensional space, a curved analogue of space.
- Helicoidal: invariant under a combined rotation and translation, like a screw or spiral staircase; pitch measures how tight the twist is.
- Laplace spectrum: the set of characteristic frequencies of a surface's geometry, analogous to the notes of a drum.
- Eigenvalue index and multiplicity: how many frequencies lie below a threshold, and how many independent modes share a given frequency.
- Sturm–Liouville problem: a standard one-dimensional eigenvalue problem for ordinary differential equations.
- Floquet theory: a method for periodic differential equations that describes their solutions via a monodromy matrix.
- Lamé operator: a specific periodic differential operator from mathematical physics. · level: research-level

<details><summary>Original abstract</summary>

We study the Laplace spectrum of compact helicoidal minimal surfaces in the unit $3$-sphere. For the compact members of positive pitch outside the Lawson boundary family, we give finite formulas for the number of eigenvalues below $2$, counted with multiplicity, and for the multiplicity of $2$ on the quotient by the full period lattice of the immersion. In the nonflat case, character decomposition and Fourier separation give weighted Sturm--Liouville problems with quasiperiodic boundary conditions. At the threshold $2$, comparison of quadratic forms reduces the count to a Lam\'e operator, whose eigenvalues we count by Floquet theory. The spectral index is odd, and the multiplicity of $2$ is even. The metric induced by the immersion is extremal for the normalized eigenvalue functional whose index equals the number of eigenvalues below $2$.

</details>

### [Harmonic Traceless Ricci Flow on Closed Three-Dimensional Manifolds: Local Well-Posedness and Dynamical Stability](https://arxiv.org/abs/2612.13904)
*Sergey Stepanov, Irina Tsyganok* · `math.DG` · arXiv:2612.13904v1 · relevance 0.18

- **In one sentence**: The paper defines a volume-preserving second-order geometric flow, the harmonic traceless Ricci flow on closed three-manifolds, and studies its local well-posedness, stationary Einstein metrics, and stability of hyperbolic, spherical, flat and Berger-sphere metrics.
- **In plain words**: The paper studies a way of gradually reshaping the geometry of a closed three-dimensional space, so that its curvature evolves while its volume is kept fixed. It proposes a new version of this reshaping, called the harmonic traceless Ricci flow, and checks that it behaves well for a short time. It also reports which shapes stay stable under the flow, including a case of Berger spheres, which the text says settle exponentially to the round sphere.
- **Why it matters**: Geometric flows such as Ricci flow have been central tools for understanding the shapes of three-dimensional spaces, so new flows with controlled volume and clear equilibria may be of interest to specialists in that area. The text does not compare this flow with existing results in detail, so its wider significance is unclear from the abstract alone.
- **Background needed**: - Riemannian metric: a rule for measuring lengths and angles on a curved space.
- Ricci curvature and scalar curvature: standard measures of how a space bends; the traceless part removes the overall scale-like component.
- Geometric flow: a rule that changes the metric over time, like a heat equation for shape.
- Einstein metric: a metric whose Ricci curvature is a constant multiple of the metric; these are the stationary points of the flow.
- Well-posedness: a solution exists, is unique, and depends continuously on the starting data for a short time.
- DeTurck gauge: a standard device that adds a correction so the equation becomes elliptic and solvable.
- Killing fields: symmetries of a metric; their presence complicates the analysis.
- Hyperbolic, spherical, flat, Berger spheres: standard model geometries with constant or structured curvature.
- Exponential convergence: the distance to the target shrinks at a rate proportional to a decaying exponential in time. · level: research-level

<details><summary>Original abstract</summary>

The aim of this paper is to construct a volume-preserving second-order geometric flow governed by the Chen--Nagano harmonic variation constraint and to establish its analytical and dynamical properties. We introduce the harmonic traceless Ricci flow $\partial_tg=-2P_g(\Ric_g^0)$. Its stationary metrics are precisely the Einstein metrics, and its velocity coincides with the volume-normalized Ricci velocity if and only if scalar curvature is constant (Theorem A). In dimension three we establish exact variational and curvature evolution identities, normal ellipticity after DeTurck gauging, and short-time well-posedness in the absence of Killing fields and in specified invariant classes. A cancellation identity at space forms yields a uniform quadratic $L^2$ remainder on a divergence-free slice even when the Killing kernel changes dimension. The space-form spectrum yields nonlinear stability of closed hyperbolic metrics and normal stability of spherical and flat metrics under explicit symmetry hypotheses. A moving DeTurck gauge establishes stability of a regularized equation near the round sphere without symmetry restrictions. An integral pinching criterion ensures existence of a spherical equilibrium, while the original flow on Berger spheres converges exponentially to the round metric for all positive initial parameters, even though its traceless Ricci energy need not decrease.

</details>

## Partial differential equations

### [Gradient Flows and Evolution Variational Inequalities in Metric Spaces. II: Variational Convergence](https://arxiv.org/abs/2612.15092)
*Matteo Muratori, Giuseppe Savar\'e* · `math.AP` · arXiv:2612.15092v1 · relevance 0.19

- **In one sentence**: The paper studies when gradient flows defined by Evolution Variational Inequalities in complete metric spaces remain stable under Gamma-convergence perturbations of the generating functional, extending the Hilbert-space theory to metric settings.
- **In plain words**: The paper looks at how a process that steadily slides downhill on a landscape behaves when the landscape itself is slightly changed. The setting is a general "space of possible states" with a notion of distance, not just ordinary Euclidean space. The authors give conditions under which the sliding paths for the changed landscapes converge to the path for the limit landscape, and they show one condition cannot simply be dropped.
- **Why it matters**: It is a technical contribution to the theory of gradient flows in metric spaces, which underlies parts of geometric analysis and the study of diffusion equations. The text does not indicate impact beyond this theory, so its wider significance is uncertain to me.
- **Background needed**: - Gradient flow: the continuous-time path a state follows while steadily decreasing an energy, like a ball rolling downhill.
- Metric space: a set with a notion of distance, used here instead of flat Euclidean space.
- Evolution Variational Inequality (EVI): an inequality characterizing such flows in metric spaces without needing derivatives.
- Gamma-convergence: a way of saying a sequence of energy functionals converges in a sense that preserves minimization behavior.
- Moreau-Yosida regularization: a smoothed approximation of a functional, used to study it.
- Lambda-convexity: a curvature-type condition on the energy that gives good behavior of flows.
- The text is the second part of a series; the first part's results are assumed. · level: research-level

<details><summary>Original abstract</summary>

We study the stability of gradient flows in a (complete) metric space $(X,\mathsf{d})$ characterized by Evolution Variational Inequalities ($\mathrm{EVI}_\lambda$) with respect to $\Gamma$-convergence perturbations of the generating functional, developing a metric counterpart of the classical theory of Crandall, Liggett, B\'enilan, Pazy and Attouch in Hilbert spaces. This is the second of a series of papers devoted to a thorough analysis of $\mathrm{EVI}_\lambda$-gradient flows in abstract metric spaces. Our main results are threefold. First, we characterize the $\Gamma$-$\limsup$ inequality for the metric slopes of a $\Gamma$-converging sequence of functionals in terms of the convergence of generalized Moreau-Yosida regularizations. Second, for a sequence of functionals all generating $\mathrm{EVI}_\lambda$-gradient flows, we identify four equivalent conditions for the convergence of the approximating flows to the limit flow, involving pointwise convergence of semigroups, convergence of Moreau-Yosida regularizations, the $\Gamma$-$\limsup$ inequality for the slopes and an asymptotic comparison of the energies along the flows for small times. Third, we prove that the $\mathrm{EVI}_\lambda$-gradient flow of the limit functional exists as a consequence of the existence of the approximating flows, under the $\Gamma$-$\limsup$ inequality for the slopes complemented by approximate $\lambda$-convexity of the limit functional. No coercivity assumption is required, and no weak topology needs to be available. An explicit example shows that the $\Gamma$-$\limsup$ inequality for the slopes cannot be dropped. Applications include nonincreasing sequences, Mosco-convergent sequences, nonlinear diffusion equations on Riemannian manifolds and a generalization of a result of Sturm on $\mathrm{EVI}_\lambda$-gradient flows on $\mathrm{RCD}(K,\infty)$ spaces without local compactness assumptions.

</details>

### [Regularity of $T$-junctions in the optimal partition problem](https://arxiv.org/abs/2612.13914)
*Daniela De Silva, Ovidiu Savin, Henrik Shahgholian* · `math.AP` · arXiv:2612.13914v1 · relevance 0.16

- **In one sentence**: The paper proves that blow-up limits at tetrahedral (T-junction) points of the optimal partition problem in three dimensions are unique, which yields C^{1,α} regularity of the free boundary near such points, and extends the cylindrical tetrahedral case to higher dimensions.
- **In plain words**: The paper studies how a space can be divided into regions that minimise a shared cost, where the dividing walls meet. It focuses on special points where three walls meet along an edge in a shape like a tetrahedron, and shows that the way the walls look when zoomed in at such a point is uniquely determined. From this, the author(s) conclude that the walls near these points are smooth in a controlled, bending-but-not-jagged way, a deformed version of the tetrahedral corner.
- **Why it matters**: Knowing how dividing walls meet at junctions is a basic question about optimal partitions, a problem that appears in geometry and in applied settings such as cell or foam-like structures. The text does not say which applications, if any, depend on this result, so any wider connection is unconfirmed.
- **Background needed**: - Optimal partition problem: divide a region into pieces so that a total cost (often the total boundary area) is as small as possible.
- Free boundary: the unknown dividing surface that must be found as part of the solution.
- Blow-up: zooming in very closely on a point to see the simplest shape the boundary looks like at that scale.
- Tetrahedral cone: the corner shape formed by a regular tetrahedron's vertex, where three flat-like walls meet at 120-degree-type angles along edges.
- Uniqueness of blow-ups: showing that only one zoomed-in shape can occur at a point.
- C^{1,α} regularity: the boundary has a continuous tangent direction that varies in a controlled (Hölder) way, so it is smooth enough to have a well-defined tangent everywhere. · level: research-level

<details><summary>Original abstract</summary>

We prove uniqueness of blow-ups for the optimal partition problem in three dimensions at tetrahedral junctions ($T$-junctions), that is, at points where one blow-up has tetrahedral symmetry. We then deduce that, near each such point, the free boundary is a $C^{1,\alpha}$ deformation of the tetrahedral cone. We also consider points in higher dimensions with a cylindrical tetrahedral blow-up.

</details>

## Harmonic analysis

### [The correspondence of algebras and ideals in quantum harmonic analysis](https://arxiv.org/abs/2612.13976)
*Robert Fulsche* · `math.FA` · arXiv:2612.13976v1 · relevance 0.21

- **In one sentence**: The paper shows that the correspondence between function spaces and operator spaces in quantum harmonic analysis preserves algebra and ideal structure in both directions, and applies this to identify the Buchholz–Grundling resolvent algebra with the classical resolvent algebra in finite dimensions.
- **In plain words**: This paper is about a dictionary that translates between ordinary functions and quantum-style operators, used in a mathematical area called quantum harmonic analysis. The authors show that when a collection of functions is closed under ordinary multiplication, the matching collection of operators is closed under operator composition, and vice versa. They also show that special sub-collections called ideals translate correctly, and use this to show that two versions of a "resolvent algebra" describe the same object in any finite number of dimensions.
- **Why it matters**: The result clarifies when the translation between functions and operators keeps algebraic structure intact, which matters for anyone building quantum models on that dictionary. The text does not say more about wider uses, so the broader significance is best treated as uncertain.
- **Background needed**: - Algebra (here): a set closed under a multiplication-like operation, such as pointwise multiplication of functions or composition of operators.
- Ideal: a special subset of an algebra that absorbs multiplication by any element of the algebra.
- Operator: a mathematical map acting on functions or vectors, the quantum analogue of a measurement or observable.
- Quantum harmonic analysis: a framework that maps functions on phase space to operators and back, extending Fourier analysis to quantum settings.
- Resolvent algebra: an algebra built from resolvents (inverses of shifted operators), used to model quantum systems with position and momentum.
- Finite dimensions: systems with a finite number of degrees of freedom. · level: research-level

<details><summary>Original abstract</summary>

We show that the correspondence theory of quantum harmonic analysis preserves the algebra property in both directions: two corresponding spaces are algebras under pointwise multiplication and operator composition, respectively, if and only if one of them is an algebra. Moreover, we establish a corresponding result for ideals, showing that ideals on the function-space side correspond precisely to one-sided, and hence two-sided, ideals on the operator-space side. As an application, we prove that the resolvent algebra in the sense of Buchholz and Grundling corresponds to the classical resolvent algebra in arbitrary finite dimensions.

</details>

### [Parabola Decoupling Inequalities With Constant Loss](https://arxiv.org/abs/2612.14426)
*Jiahan Du* · `math.CA` · arXiv:2612.14426v1 · relevance 0.16

- **In one sentence**: The paper proves an ℓ²(L^p) decoupling inequality for the parabola in the plane with a constant independent of the scale parameter δ for 2 ≤ p < 6, via a weak-type bound obtained from wave packet decomposition and frequency pruning, and gives an O(log δ⁻¹) bound at p = 6.</one_liner>
<parameter name="plain">The paper studies how a function built from many pieces, each living on a thin strip of frequencies along a curve (a parabola), can be controlled by its separate pieces. The authors show that, for a range of exponents up to but not including 6, the control holds with a fixed constant that does not grow as the strip width shrinks. At the endpoint exponent 6 they get a bound that grows only logarithmically.
- **Why it matters**: Decoupling inequalities are a central tool in harmonic analysis, used for questions about wave equations and exponential sums, so a constant that does not depend on scale is a sharper statement than the usual losses. The text does not show what downstream results this would affect, so the wider significance is uncertain.
- **Background needed**: - Fourier transform: decomposing a function into frequencies (waves of different oscillation rates).
- Caps / frequency supports: small pieces of frequency space near a curve; δ sets their size.
- Parabola decoupling: splitting a function into pieces by frequency and bounding the whole by the pieces, measured in L^p norms.
- L^p norms: ways of measuring the size of a function; larger p emphasises peaks.
- Weak-type bound: a bound on how often a function exceeds a height α.
- Wave packet decomposition: writing pieces as localized wave-like bursts; frequency pruning removes parts of frequency sets to simplify the argument.
- Constant loss: how much a bound grows as the scale parameter shrinks; here the main claim is that it does not grow for 2 ≤ p < 6. · level: research-level

<details><summary>Original abstract</summary>

Let $0<\delta\le 1/2$, and let $f_\theta$ have Fourier supports in $\delta\times\delta^2$ caps along the parabola. We prove an $\ell^2(L^p)$ decoupling inequality for the parabola in $\mathbb R^2$, with a constant independent of $\delta$ for $2\le p<6$. For $F=\sum_\theta f_\theta$, the main step is the weak bound \[ \sup_{\alpha>0}\alpha^6|\{|F|>\alpha\}| \lesssim\left(\sum_\theta\|f_\theta\|_\infty^2\right)^2 \sum_\theta\|f_\theta\|_2^2, \] obtained through wave packet decomposition and a frequency pruning procedure. We also establish an $O(\log \delta^{-1})$ bound for $\ell^2(L^6)$ parabola decoupling from the same weak bound.

</details>

## Complex analysis

### [Entire functions of small order with escaping sets of measure zero](https://arxiv.org/abs/2612.04909)
*Walter Bergweiler, Weiwei Cui* · `math.DS` · arXiv:2612.04909v1 · relevance 0.08

- **In one sentence**: The paper shows that for every preassigned positive order there is an entire function whose escaping set has zero area (Lebesgue measure zero).
- **In plain words**: The paper is about functions that take complex numbers as inputs and outputs, and about the set of starting points whose repeated application sends them off to infinity. It shows that for any chosen positive "growth rate" (order), one can build such a function where this escaping set is so small it has zero area. The text is a single short statement, so the methods and any wider consequences are not described here.
- **Why it matters**: It settles existence for every positive order, which is a concrete question about how small these escaping sets can be. The text does not say how it connects to other work, so its wider significance is unclear from this summary alone.
- **Background needed**: - Entire function: a function of a complex variable that is analytic (smooth in the complex sense) everywhere on the plane, such as polynomials or exp(z).
- Order: a number measuring how fast a function grows; larger order means faster growth.
- Escaping set: the set of starting points z for which repeated iteration of the function sends the values to infinity.
- Measure zero: a set with no "area" in the sense of Lebesgue measure, roughly a set too thin to have any size in the plane.
- Iteration: applying the same function over and over, feeding each output back in as the next input. · level: research-level

<details><summary>Original abstract</summary>

It is shown that there exists an entire function of any preassigned positive order for which the escaping set has measure zero.

</details>

### [Weak factorization and Hankel forms for holomorphic Hardy type tent spaces](https://arxiv.org/abs/2612.14473)
*Jiale Chen, Bin Liu* · `math.CV` · arXiv:2612.14473v1 · relevance 0.07

- **In one sentence**: The paper proves weak factorizations for holomorphic Hardy-type tent spaces on the unit ball (for 1 ≤ p, q < ∞ and α > −n−1), using an atomic decomposition, factorization of sequence tent spaces and finite sign averaging, and applies this to characterize bounded Hankel forms and small Hankel operators, including the cases p = 1 and q = 1.</one_liner>
<parameter name="plain">The paper studies a family of function spaces of complex-valued functions defined on the unit ball in complex space, which are measured in a way that combines a "tent" over the boundary with a weighting. The authors show that every function in these spaces can be written as a combination of simpler pieces in a controlled way, a property called weak factorization. They use this to decide exactly when certain operators built from these functions, called Hankel forms and small Hankel operators, are bounded.</parameter>
<parameter name="why">Factorization results of this kind are a standard tool in function theory, and they let researchers turn questions about operators into checks on simpler building blocks. The text does not discuss applications beyond the characterization of Hankel forms, so its wider significance is unclear from this abstract alone.
- **Background needed**: - Holomorphic function: a complex-valued function that is complex-differentiable, here on the unit ball in several complex variables.
- Hardy space: a space of holomorphic functions whose boundary behaviour is controlled by an integrability exponent p.
- Tent space: a space defined by integrating a function over cones ("tents") attached to the boundary, with exponents p and q and a weight parameter α.
- Atomic decomposition: writing a function as a sum of standard small building blocks ("atoms").
- Weak factorization: expressing a function as a sum of products of two functions from given spaces, with control on the norms.
- Hankel form / operator: a bilinear or linear operator built from a symbol function, important in operator theory.
- Boundedness: the operator's output is controlled in size by its input, with a finite constant. · level: research-level

<details><summary>Original abstract</summary>

We establish weak factorizations for holomorphic Hardy type tent spaces $\HT_{q,\alpha}^p$ on the unit ball for $1\leq p,q<\infty$ and $\alpha>-n-1$. The proof uses an atomic decomposition valid for all $0<p,q<\infty$, together with factorization of sequence tent spaces and finite sign averaging. As an application, we characterize bounded Hankel forms and the associated small Hankel operators, including the cases $p=1$ and $q=1$.

</details>

## Operator algebras and spectral theory

### [Solid group von Neumann algebras beyond biexactness](https://arxiv.org/abs/2612.15272)
*Yanyu Wang* · `math.OA` · arXiv:2612.15272v1 · relevance 0.29

- **In one sentence**: The paper constructs finitely generated groups whose group von Neumann algebras are solid, including nonexact groups and exact non-biexact groups, and characterizes relative biexactness for generalized wreath products via Schreier graphs and stabilizers at infinity.
- **In plain words**: This paper is about a question in operator algebra: which infinite groups give rise to "solid" algebras of operators, a structural property that is tied to how the group behaves at infinity. The authors build new examples of groups with this property, including some that are not "nonexact" in the usual sense of the term and some that are exact but not "biexact." They also give a criterion, in terms of a graph associated with the group, for when one of these properties holds for a class of constructed groups.
- **Why it matters**: The text only gives the abstract, so the wider significance is not shown here. It seems to extend the known classes of groups with solid group algebras beyond earlier results on biexact groups, which may matter for classification questions in operator algebras, but the abstract does not spell out those consequences.
- **Background needed**: - Group von Neumann algebra: an algebra of bounded operators built from a group, linking group theory to functional analysis.
- Solid: a von Neumann algebra property saying that the algebra's "diagonal-like" part behaves nicely; checked through amenability.
- Amenable group: a group admitting an invariant averaging (mean) over its elements, roughly "not too expansive."
- Exact group: a group whose action on compact spaces behaves well; nonexact groups fail this.
- Biexact group: a stronger version of exactness used in solidity results.
- Magnus embedding, Bernoulli crossed product, generalized wreath product: specialist constructions used to build the examples.
- Schreier graph: a graph encoding how a group acts on cosets of a subgroup; "stabilizers at infinity" refers to subgroups' behaviour far out in this structure. · level: research-level

<details><summary>Original abstract</summary>

We construct finitely generated nonexact groups with solid group von Neumann algebras, using the Magnus embedding and Chifan-Ioana's theorem on Bernoulli crossed products. We also construct finitely generated exact, non-biexact groups with solid group von Neumann algebras as finite-lamp generalized wreath products over hyperbolic groups. For generalized wreath products over finitely generated groups, we characterize relative biexactness by uniform local amenability of the associated Schreier graph and amenability of stabilizers at infinity.

</details>

### [Akcoglu's maximal ergodic theorem on non-commutative $L_p$-spaces](https://arxiv.org/abs/2612.15450)
*Hiranmoy Ghorui, Guixiang Hong, Samya Kumar Ray* · `math.OA` · arXiv:2612.15450v1 · relevance 0.13

- **In one sentence**: The paper proves a maximal ergodic inequality for positive contractions on non-commutative L_p-spaces (1<p<∞, semifinite von Neumann algebras), using a dilation-free argument that also gives a new proof of Akcoglu's theorem in the classical case.
- **In plain words**: The paper studies how the largest values of a repeatedly averaged, well-behaved transformation of a quantity can be controlled. It works in a generalized "non-commutative" setting, where the usual numbers are replaced by operators, and it shows that the maximum over all averaging steps stays bounded in size by the original quantity, with a constant depending only on p. The authors do this without a standard tool called dilation, which is not available for general operators here.
- **Why it matters**: Maximal inequalities like this underpin pointwise convergence results for averages, and extending them to non-commutative spaces is a natural step in the theory. The text also claims a new proof even for the classical case, which may be of interest to specialists, though the text does not say how far the method reaches beyond this setting.
- **Background needed**: - Ergodic theory: studies long-run averages of repeated transformations of a space; a "contraction" is a map that does not increase size.
- Maximal ergodic inequality: a bound on the supremum of all running averages, usually in an L_p norm (a way of measuring average size of a function raised to power p).
- L_p-spaces: spaces of functions whose p-th power is integrable; the non-commutative version replaces functions with operators.
- von Neumann algebra with a semifinite trace: a generalized measure-theoretic setting from operator algebras, where the trace plays the role of integration.
- Positive contraction: a linear map preserving positivity and not increasing the norm.
- Dilation: a standard technique that embeds an operator into a larger, better-behaved setting; the paper avoids it.
- Akcoglu's theorem: the classical result this generalizes. · level: research-level

<details><summary>Original abstract</summary>

Let $1<p<\infty$, and let $(\calM,\tau)$ be a semifinite von Neumann algebra equipped with a normal faithful semifinite trace $\tau$. Let $T:L_p(\calM)\to L_p(\calM)$ be a positive contraction on the associated non-commutative $L_p$-space. In this article, we prove the maximal ergodic inequality \[ \norm{(M_n(T)x)_{n\ge1}}_{L_p(\calM;\ell_\infty)}\le C_p\norm{x}_p \] for all $x\in L_p(\calM)$, where $C_p$ is a positive constant depending only on $p$. Our argument avoids the use of dilation, which is unavailable for general positive contractions in the non-commutative setting, and yields a completely new proof of Akcoglu's maximal ergodic theorem even in the classical setting.

</details>

## Algebra

### [Quasi-Noetherian and quasi-Artinian groups](https://arxiv.org/abs/2612.14909)
*Falih A. M. Aldosray, Ian Stewart* · `math.GR` · arXiv:2612.14909v1 · relevance 0.15

- **In one sentence**: The paper studies quasi-Noetherian and quasi-Artinian groups, defined via chain conditions on normal subgroups, and proves structural results about their radicals, soluble extensions, finite-index normal subgroups, and FC-groups.
- **In plain words**: Mathematicians study groups, which are sets of symmetries with a rule for combining them. This paper looks at a condition on how chains of "special sub-collections" (normal subgroups) can behave, a relaxed version of conditions that are already well understood. The authors prove several results about these groups and show that the natural analogues of some theorems for Lie algebras (a related algebraic structure) fail.
- **Why it matters**: The work extends known results on Noetherian and Artinian groups, and it shows where the parallel with rings and Lie algebras breaks down. It is mainly of interest to specialists in group theory and may connect to structure theory of algebraic objects more broadly; the text does not indicate further applications.
- **Background needed**: - Group: a set with an operation obeying basic rules, such as the symmetries of a shape.
- Normal subgroup: a subgroup that stays unchanged under conjugation by any group element.
- Noetherian / Artinian: chain conditions saying every ascending (Noetherian) or descending (Artinian) chain of normal subgroups eventually stops.
- Quasi-Noetherian / quasi-Artinian: the paper's relaxed versions of these conditions.
- Radical, Fitting subgroup, soluble radical: canonical large normal subgroups that capture a group's "non-simple" structure.
- Prime and semiprime normal subgroups: analogues of prime and semiprime ideals in ring theory.
- Soluble and finite-by-soluble, soluble-by-finite: group-structure properties built from solvable pieces and finite pieces.
- FC-group: a group in which every element has finitely many conjugates.
- Lie algebra: an algebraic structure with a bracket operation, used here only as a comparison point. · level: research-level

<details><summary>Original abstract</summary>

We investigate various chain conditions in groups; in particular, quasi-Noetherian and quasi-Artinian groups. These notions generalise the usual Noetherian and Artinian conditions for normal subgroups, and some results are analogous to known theorems about rings and Lie algebras. We establish basic closure properties, study the Fitting and soluble radical, and discuss prime and semiprime normal subgroups. We prove that the radical is the intersection of finitely many prime normal subgroups in both quasi-Noetherian and quasi-Artinian groups; that any soluble extension of a Noetherian group is quasi-Noetherian, with a similar result for quasi-Artinian groups; and that any normal subgroup of finite index in a quasi-Noetherian (respectively quasi-Artinian) group is quasi-Noetherian (respectively quasi-Artinian), analogues of theorems of Wilson for Noetherian and Artinian groups. We give two examples to show that the natural analogues of these theorems for Lie algebras are false. Finally, we prove that for FC-groups the conditions quasi-Noetherian, quasi-Artinian, soluble-by-finite, and finite-by-soluble are equivalent.

</details>

### [First-order criteria for solvability of linear groups](https://arxiv.org/abs/2612.15392)
*Amir Borhani, Benjamin Martin* · `math.GR` · arXiv:2612.15392v1 · relevance 0.12

- **In one sentence**: The paper gives first-order logical sentences that characterise solvability for linear groups, including a single sentence for linear groups in general, a sentence that works for linear algebraic groups over algebraically closed fields, and negative results for universal sentences and for profinite groups.
- **In plain words**: The paper asks whether "being solvable" (a group can be built up step by step from abelian pieces) can be pinned down by a logical rule written in the language of first-order logic. For groups made of matrices (linear groups), the authors show one such rule suffices, and they find a formula that picks out the solvable part of any linear group. They also show that some natural simpler kinds of rule cannot do the job, and that the same fails for a class of profinite groups.
- **Why it matters**: It connects group theory with model theory, showing how a structural property of groups can be captured by a logical sentence in a uniform way. The text does not indicate applications beyond this logical and algebraic setting, so its wider importance is unclear from the abstract alone.
- **Background needed**: - Group: a set with an operation (like multiplication) that is associative, has an identity and inverses; matrices with invertible entries form linear groups.
- Solvable group: one that can be broken into layers of abelian (commutative) groups; finite groups of this kind are a classical notion.
- First-order sentence: a logical statement using "for all" and "there exists" over group elements, with no quantifiers over sets of elements.
- Axiomatise: find a set of sentences that holds in exactly the groups of a given kind.
- Centraliser: the set of elements that commute with a given element or subgroup.
- Universal sentence: a first-order sentence with only "for all" quantifiers.
- Profinite group: a group built as a limit of finite groups, arising in number theory and Galois theory. · level: research-level

<details><summary>Original abstract</summary>

J. Wilson showed that the first-order sentence $\psi_{56}$ given by $$ (\forall g)\ g\neq 1 \implies (\forall h_1,\ldots, h_{56})\,(\forall k_1,\ldots, k_{56})\ \prod_{i=1}^{56} [g^{h_i}, g^{k_i}]\neq g $$ axiomatises solvability for the class of finite groups. We prove that solvability is axiomatised for the class of linear groups by a single sentence, and we find a parameter-free formula which characterises the elements of the solvable radical of every linear group. The proof rests on the following result: if $\Gamma$ is a nonsolvable linear group then, after successively factoring out at most three centralisers of conjugacy classes, we obtain a nontrivial group which is finite and nonsolvable, or has no nontrivial abelian normal subgroups. We prove that $\psi_{56}$ axiomatises solvability for the class of linear algebraic groups over an algebraically closed field, but that no universal sentence axiomatises solvability for the class of linear groups. We also prove that solvability is not axiomatised for the class of topologically finitely generated profinite groups by any set of sentences.

</details>

## Representation theory

### [A simplified version of OpenAI's proof of the Deligne--Drinfeld conjecture](https://arxiv.org/abs/2612.14051)
*Benjamin Enriquez, Leila Schneps* · `math.QA` · arXiv:2612.14051v1 · relevance 0.16

- **In one sentence**: A proposed alternative proof of the Deligne–Drinfeld conjecture, built on a Lie subalgebra over F_2 of the primitive elements of the universal enveloping algebra of the infinitesimal braid Lie algebra on four strands, with a u-filtration and a graded-quotient computation, plus an argument adapted from an earlier version of Willwacher's paper.
- **In plain words**: This paper is about the Deligne–Drinfeld conjecture, a statement about the algebraic structure behind braids (ways of intertwining strands, like plaits of hair). The text says OpenAI recently proved it, and that Willwacher later proposed a simpler route in two parts. The authors offer their own version of the first part, which relies on a filtered algebraic structure and a short calculation, and they reuse an argument from an earlier Willwacher version for the second part.
- **Why it matters**: The conjecture is a known open problem in the algebra of braids and deformation theory, and the paper matters mainly to specialists checking or simplifying a recent proof. The text does not say how far the simplification goes or what further consequences follow, so its wider significance is unclear from this passage alone.
- **Background needed**: - Braid groups: mathematical descriptions of strands that can cross and be woven, up to deformation.
- Lie algebra: an algebraic structure capturing infinitesimal symmetries; here, a version tied to braids.
- Universal enveloping algebra: a larger associative algebra built from a Lie algebra, used to translate between the two.
- Primitive elements: a special subset of such an algebra that forms a Lie algebra of its own.
- Filtration: a nested family of subspaces used to organise an algebra by "size"; the associated graded algebra is the simplified version obtained by looking at the leading pieces.
- Field F_2: arithmetic with only 0 and 1, where 1+1=0.
- Deligne–Drinfeld conjecture: a claim about the structure of these braid-related algebras, previously an open problem before the recent proof. · level: research-level

<details><summary>Original abstract</summary>

The Deligne-Drinfeld conjecture was recently proved by OpenAI; later, Willwacher (arXiv:2610.15592) proposed a simplification of this proof consisting in two parts, of which we propose an alternative version. Regarding the first part, our argument, inspired by the OpenAI paper,is based on a Lie subalgebra $T_4$ over $\mathbb{F}_2$ of the Lie algebra of primitive elements in $U\mathfrak t_4$ (where $\mathfrak t_4$ is the infinitesimal braid Lie algebra with four strands) equipped with a certain decreasing filtration (the 'u-filtration'), and an elementary computation in a suitable quotient of the associated graded Lie algebra. For the second part, we adapt an argument from the first version of Willwacher's paper.

</details>

### [Matrix recursion for exotic realizations](https://arxiv.org/abs/2612.14064)
*Ben Elias, Amit Hazi* · `math.RT` · arXiv:2612.14064v1 · relevance 0.09

- **In one sentence**: The paper extends a matrix recursion functor to the exotic Hecke category at an l-th root of unity, relating ordinary affine Hecke category objects to "dilated" exotic objects and deriving a new lower bound on the l-exotic Kazhdan-Lusztig canonical basis.
- **In plain words**: This paper is about a mathematical framework built from symmetries of shapes and their algebraic "deformations." The authors show how a known construction for one such framework can be carried over to a related version, which is linked to the representation theory of quantum groups. Working through this relationship yields a lower bound on a special canonical set of building blocks in the related version, expressed in terms of the better-understood ordinary version.
- **Why it matters**: The authors say the result gives strong evidence for a quantum geometric Satake equivalence at a root of unity and for the Lusztig-Williamson "philosophy of generations" of tilting characters for SL_n. Whether it settles either conjecture is not stated in the text, so these should be read as supporting evidence rather than proof.
- **Background needed**: - Affine Weyl group: a symmetry group of repeating geometric patterns, here of type A (related to SL_n).
- Hecke category: a categorified version of the Hecke algebra, a deformation of the group algebra of a symmetry group with a parameter q.
- Exotic realization: a specific q-deformed version of the standard reflection representation of the affine Weyl group.
- Quantum Satake equivalence: a correspondence linking the Hecke category to representations of the quantum group U_q(sl_n).
- Root of unity: q is set to a complex number with a finite order l, which changes the algebra's behaviour.
- Kazhdan-Lusztig basis: a distinguished basis of the Hecke algebra whose coefficients encode representation-theoretic information.
- Tilting characters: certain representation-theoretic multiplicities; the "philosophy of generations" is a conjectural pattern relating them.
- Decategorification: passing from a categorical structure to its numerical or algebraic shadow (e.g. a Grothendieck group). · level: research-level

<details><summary>Original abstract</summary>

The exotic realization is a $q$-deformation of the standard reflection representation of the affine Weyl group of type $\tilde{A}_{n-1}$. Its corresponding Hecke category is closely connected to the representation theory of Uq (sln) via the quantum Satake equivalence (of the first author and Thomas). We generalize the second author's matrix recursion functor to the exotic Hecke category at an $l$th root of unity. Broadly speaking, this gives a structural relationship between objects of the ordinary affine Hecke category, and "dilated" objects in the exotic Hecke category. By decategorifying we obtain a new lower bound on the corresponding canonical basis (the $l$-exotic Kazhdan-Lusztig basis) in terms of the ordinary Kazhdan-Lusztig basis. This provides strong evidence for quantum geometric Satake at a root of unity, and for the Lusztig-Williamson "philosophy of generations" of tilting characters for $\mathrm{SL}_n$.

</details>

## Number theory

### [Carmichael polynomials for Drinfeld modules](https://arxiv.org/abs/2612.14986)
*Alexis Lucas* · `math.NT` · arXiv:2612.14986v1 · relevance 0.14

- **In one sentence**: The paper defines Carmichael polynomials for Drinfeld modules via their L-series, proves prime number theorems for arithmetic progressions and a Brun-Titchmarsh-type bound for non-CM Drinfeld modules, and uses these to show there are infinitely many Carmichael polynomials for non-CM Drinfeld modules.
- **In plain words**: This paper works in a number-theory setting that mirrors elliptic curves but uses Drinfeld modules, which are objects built over function fields rather than the usual whole numbers. The authors define a new kind of "Carmichael polynomial" for these objects, using an analogue of the L-series tools that are standard for elliptic curves. They then prove counting results about primes in arithmetic progressions and an upper-bound estimate on how many primes fall in such progressions, and use these to argue that infinitely many such polynomials exist for non-CM Drinfeld modules.
- **Why it matters**: The work extends ideas from classical and elliptic-curve number theory into the function-field setting of Drinfeld modules, which is a research area of active interest. The text does not state broader applications, so its wider significance beyond this analogue is unclear from the excerpt alone.
- **Background needed**: - Prime number theorem for arithmetic progressions: how primes are distributed among residue classes, such as numbers of the form 4k+1 versus 4k+3.
- Brun-Titchmarsh theorem: an upper bound on how many primes lie in a progression up to a given size.
- L-series: a generating function that encodes arithmetic data of an object, used to study its primes.
- Elliptic curves: smooth cubic curves with rich arithmetic, the classical setting that this paper imitates.
- Drinfeld modules: analogues of elliptic curves over function fields (polynomial rings over finite fields) instead of the integers.
- CM (complex multiplication): a special, highly symmetric case; "non-CM" means the generic case without this symmetry.
- Carmichael polynomial: the paper's new notion, presumably an analogue of Carmichael numbers; the excerpt does not define it precisely. · level: research-level

<details><summary>Original abstract</summary>

The purpose of this paper is to introduce the notion of Carmichael polynomial for Drinfeld modules. The natural approach will be using the notion of $L$-series associated with Drinfeld modules, following the construction in the setting of elliptic curves. Then, we prove certain prime number theorems for arithmetic progressions and a Brun-Titchmarsh theorem for non-CM Drinfeld modules, which allows us to prove the infinitude of Carmichael polynomials for non-CM Drinfeld modules.

</details>

### [Modular symbols in arithmetic progressions and the squarefree case](https://arxiv.org/abs/2612.15022)
*Svenja zur Verth* · `math.NT` · arXiv:2612.15022v1 · relevance 0.09

- **In one sentence**: The paper shows that modular symbols, suitably normalized, remain normally distributed when the averaging over denominators is restricted to squarefree denominators, and computes moments in arithmetic progressions with explicit dependence on the modulus.
- **In plain words**: The paper studies a set of rational-number quantities called modular symbols and asks how their values are spread out. A earlier result showed they follow a bell-curve (normal) pattern when averaged over all denominators. This work narrows the average to denominators that are squarefree (not divisible by any square other than 1), and finds the same bell-curve pattern still holds.
- **Why it matters**: The results refine a distribution question raised by conjectures of Mazur, Rubin and Stein, which concern how these symbols behave in arithmetic. The text does not claim how far these results go toward resolving those conjectures, so their wider significance is uncertain from this summary alone.
- **Background needed**: - Modular symbols: arithmetic quantities attached to modular forms and rational numbers, used to study elliptic curves and L-functions.
- Normal distribution: the bell-shaped pattern of values around an average, described by its mean and spread (moments).
- Moments: averages of powers of a quantity (second moment, fourth moment, and so on), used to describe a distribution.
- Arithmetic progressions: sets of integers of the form a + kq for fixed a and q, here used to sort denominators by residue.
- Squarefree number: an integer not divisible by the square of any prime, e.g. 10 is squarefree but 12 is not.
- Petridis and Risager: earlier authors who proved the normal distribution result over all denominators. · level: research-level

<details><summary>Original abstract</summary>

Motivated by conjectures of Mazur, Rubin and Stein, the distribution of modular symbols has received considerable attention in recent years. Notably Petridis and Risager established their normal distribution on average over all denominators. In this work we restrict this average to squarefree denominators and prove that the modular symbols remain normally distributed. To this end, we compute the moments in arithmetic progressions with explicit dependency on the modulus. We furthermore compute the first two coefficients for all even moments and the full main term of the fourth moment explicitly.

</details>

## Algebraic geometry

### [The moduli space of admissible $A_r$-stable curves](https://arxiv.org/abs/2612.14163)
*Davide Gori, Ludvig Modin, Michele Pernice* · `math.AG` · arXiv:2612.14163v1 · relevance 0.32

- **In one sentence**: The paper constructs new proper good moduli spaces (modular compactifications of the moduli space of smooth pointed curves) from stacks of admissible A_r-stable curves, proving separatedness for r ≤ 5 via valuative criteria, and showing properness but not projectivity at r = 5 and non-schemeness for large genus with no marked points.</one_liner>
<parameter name="plain">The paper studies the space of all possible shapes of smooth curves (one-dimensional geometric figures) and how to add limiting "degenerate" shapes so the space is complete. The authors build such completed spaces from a family of allowed degenerate curves they defined earlier, using a newer method that goes beyond standard tools. They report that the construction works cleanly for small cases, that the resulting space is complete but cannot always be embedded in ordinary projective space, and that for large genus it is not even a scheme.
- **Why it matters**: Compactifying moduli spaces of curves is a central problem in algebraic geometry, and the paper shows where a new family of compactifications stops behaving like classical ones. The work connects to the theory of stacks and good moduli spaces, though the text itself does not spell out wider applications.
- **Background needed**: - Moduli space: a geometric space whose points classify objects (here, curves) up to isomorphism.
- Compactification: adding limit points so a space becomes "complete," meaning sequences of objects can converge.
- Stack vs. space: a stack records objects together with their symmetries; a good moduli space is a coarser space that still captures the points well.
- Separated and proper: separated means limits are unique; proper means the space is complete in a strong sense.
- Projective: can be embedded in projective space, a classical and very well-behaved kind of space.
- Scheme: the basic type of space in algebraic geometry; "not a scheme" means it lacks this structure.
- Valuative criteria: tests on curves over special number-like rings used to check properness and separatedness.
- Pointed curve: a smooth curve with specified marked points; genus measures the number of holes. · level: research-level

<details><summary>Original abstract</summary>

In this paper we construct new modular compactifications of the moduli space of smooth pointed curves. These arise as proper good moduli spaces of the stacks of admissible \(A_r\)-stable curves we introduced in a previous paper. We use a beyond GIT approach for the construction, showing the existence of a separated good moduli space for $r \leq 5$, via valuative criteria introduced by Alper, Halpern-Leistner and Heinloth. The constructed moduli spaces are proper but not projective for $r=5$. Furthermore, we show that for big genera and no marked points, these moduli spaces are not schemes.

</details>

### [On the Chow ring of the moduli space $\mathcal{M}_{5,10}$](https://arxiv.org/abs/2612.14318)
*Yuhan Liu* · `math.AG` · arXiv:2612.14318v1 · relevance 0.26

- **In one sentence**: The paper proves that the rational Chow ring of the moduli space of genus 5 curves with 10 marked points is generated by tautological classes.
- **In plain words**: The paper studies the space of all possible smooth curves of a given complexity (genus 5, with 10 labelled points marked on them), a kind of catalogue of shapes. It asks whether a standard family of natural geometric building blocks, called tautological classes, accounts for all the ways these shapes can be counted and combined. The text states that the answer is yes for this case.
- **Why it matters**: Knowing which classes are tautological is a central question about these moduli spaces, and the result settles it for one specific case. The abstract alone does not show how far the methods extend to other genera or numbers of points, so its wider reach is uncertain from this text.
- **Background needed**: - Moduli space: a geometric space whose points parametrize objects of a given type, here smooth algebraic curves.
- Genus: the number of holes in a curve's surface-like shape; genus 5 here.
- Marked points: extra labelled points chosen on each curve; 10 in this case.
- Chow ring: an algebraic invariant built from the subvarieties of a space, counting how they intersect, with rational coefficients.
- Tautological ring: the subring generated by natural classes defined from the geometry of curves, such as certain divisors and psi-classes.
- Generated by: every class in the full Chow ring can be written as sums and products of tautological ones. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that the rational Chow ring $A^*(\mathcal{M}_{5,10})$ is tautological.

</details>

## Topology

### [Topology of Kaliman modifications](https://arxiv.org/abs/2612.14189)
*Masatomo Akagawa, Naohiko Kasuya, Sakumi Sugawara* · `math.GT` · arXiv:2612.14189v1 · relevance 0.13

- **In one sentence**: The paper recasts Kaliman modifications (blow-up-based operations that produce contractible complex algebraic varieties) as 2-handle attachments in differential topology, and uses this to build a Kirby diagram for the tom Dieck–Petrie surface A_{2,3} when M = C^2.
- **In plain words**: This paper studies a specific geometric construction that takes a shape defined by polynomial equations and produces a new one, which is "contractible" (it can be shrunk to a point). The authors describe this construction in the language of differential topology, the study of smooth shapes and how they glue together. They then use that description to draw a simple diagram for a known example, a four-dimensional surface called the tom Dieck–Petrie surface.
- **Why it matters**: Contractible algebraic varieties are a classic source of hard questions about whether purely algebraic and purely topological descriptions of a space agree, so a topological picture of a standard construction is useful. The text does not claim any broader consequence, and I cannot tell from it how far the diagram method extends beyond the examples mentioned.
- **Background needed**: - Complex algebraic variety: a solution set of polynomial equations with complex coefficients, viewed as a geometric space.
- Blow-up: a standard operation that replaces a point (or subspace) of a space with the set of directions through it, to change its shape in a controlled way.
- Contractible: a space that can be continuously shrunk to a single point; topologically it looks trivial.
- Hypersurface: a space of one dimension less than the ambient space, e.g. a curve inside a plane.
- Handle decomposition: building a manifold by gluing pieces ("handles") of increasing index onto a base piece; a 2-handle attachment adds a 2-dimensional piece.
- Kirby diagram: a picture of a four-dimensional manifold given as a link of circles with integer labels, encoding how handles are attached.
- tom Dieck–Petrie surface A_{2,3}: a known contractible complex algebraic surface. · level: research-level

<details><summary>Original abstract</summary>

A Kaliman modification is an operation that produces a new complex algebraic variety from a given one by means of a blow-up, and provides an effective method for constructing contractible algebraic varieties. In this paper, we study Kaliman modifications from the viewpoint of differential topology. Let $M$ be a smooth complex algebraic variety of dimension $n$, $F\subset M$ an irreducible hypersurface, and $a\in F$ a smooth point. We give an explicit differential-topological description of Kaliman modifications as $2$-handle attachments, using the standard handle decomposition of $\overline {\mathbb{C} P^n}$ associated with a blow-up. When $M=\mathbb{C}^2$, combining this description with a result of the third author, we give a method for constructing a Kirby diagram of $\mathrm{Kalmod}(M,F,a)$ as a $4$-manifold. As an application, we obtain a simple Kirby diagram for the tom Dieck--Petrie surface $A_{2,3}$, a well-known contractible algebraic surface.

</details>

### [Computing Homology Presentations from 3-parameter Filtrations Efficiently](https://arxiv.org/abs/2612.15321)
*Tamal K. Dey, Shubhankar Varshney* · `math.AT` · arXiv:2612.15321v1 · relevance 0.12

- **In one sentence**: The paper proposes and implements an algorithm for computing free presentations of homology modules from 3-parameter persistence filtrations, adapting Lesnick–Wright's 2-parameter reduction and borrowing Kerber–Rolle's skipping strategy, and reports experiments against Macaulay2 and Singular.
- **In plain words**: Topological data analysis studies the shape of data by tracking features as a scale changes. When the data is measured with three scale settings at once, the bookkeeping becomes much harder. This paper describes a faster method for computing a compact algebraic summary (a "presentation") of these shape features, and the authors report that it runs much faster than two existing computer algebra systems on test cases.
- **Why it matters**: Summaries of multi-parameter shape data are a needed step before further analysis, and the 3-parameter case has received less attention than the 2-parameter case. The text reports speed comparisons against Macaulay2 and Singular but gives no further details here, so the practical reach of the gains is not established by this text alone.
- **Background needed**: - Persistence module: an algebraic object that records how topological features (such as loops or clusters) appear and disappear as one or more scale parameters increase.
- Multiparameter persistence: the version where there are two or more scale parameters, here specifically three.
- Filtration: a nested family of spaces or complexes indexed by the scale parameters.
- Homology: a standard way of counting holes and loops of each dimension in a space.
- Free presentation: a matrix listing generators of a module together with the relations among them, analogous to a compact description of a system of equations.
- Matrix reduction: the row and column operations used to simplify such matrices, which is the core computational task.
- Macaulay2 and Singular: established computer algebra software used as benchmarks. · level: research-level

<details><summary>Original abstract</summary>

A free presentation of a persistence module ${\sf M}$ is a morphism (matrix) from a free module representing relations to another free module representing a set of generators for ${\sf M}$. Computing presentation of a homology module induced by an input filtration or a chain complex is an essential step in multiparameter persistence for further postprocessing in topological data analysis (TDA). Considerable progress has been made in this respect for $2$-parameter persistence modules. The scenario for $3$-parameter is not settled as much. We propose and implement an algorithm for computing this presentation efficiently. This efficiency is derived from (i) a non-trivial adaptation of an algorithm by Lesnick and Wright~\cite{lensickwright} for $2$-parameter that reduces matrices with a traversal order in tandem with its storage order, and (ii) a strategy akin to Kerber and Rolle~\cite{Kerber2020FastMP} for identifying and skipping unnecessary reductions at certain grades. We present experimental results that significantly outperform {\sc Macaulay2} and {\sc Singular} for computing homology presentation in $3$-parameter.

</details>

## Dynamical systems

### [Revisiting some main results of infinite ergodic theory through perturbation theory](https://arxiv.org/abs/2612.15141)
*Ali Akhavi, Eda Cesaratto, Fr\'ed\'eric Paccaut et al.* · `math.DS` · arXiv:2612.15141v1 · relevance 0.20

- **In one sentence**: The paper gives an alternative, operator-theoretic proof of two Infinite Ergodic Theory results (a Mittag-Leffler limit law for the normalized information function and convergence in probability of the Shannon-McMillan-Breiman ratio) for interval maps with a regularly varying indifferent fixed point, using a generating function built from the secant transfer operator.
- **In plain words**: The paper studies a simple kind of chaotic deterministic motion on an interval, where the system lingers for long stretches near a special "sticky" point. For such systems, two probabilistic results were already known, and they are usually derived from Darling-Kac theorems. The authors reprove both results by a different route, using generating functions and perturbation theory of operators instead of those theorems.
- **Why it matters**: Infinite ergodic theory describes systems that spend very unequal amounts of time in different regions, so ordinary averaging rules fail. Offering a proof that avoids the Darling-Kac route may give new tools for such systems, but the text does not say how far the method extends beyond the interval maps studied.
- **Background needed**: - Dynamical system: a rule that moves a point repeatedly through a space, here an interval.
- Indifferent (neutral) fixed point: a point the system returns to or lingers near without being pushed away strongly.
- Regularly varying: a tail behaviour that follows a power-law type pattern up to slowly changing factors.
- Infinite ergodic theory: the branch dealing with systems that have an infinite invariant measure, so time averages do not settle to a fixed value in the usual way.
- Darling-Kac theorem: a limit theorem describing how time spent in a set is distributed in such systems.
- Mittag-Leffler law: a probability distribution that generalizes the exponential and appears as a limit here.
- Shannon-McMillan-Breiman ratio: a ratio comparing information content of long orbits to the entropy of the system.
- Transfer operator: a linear operator that tracks how densities of points are pushed forward by the map; the secant version is a variant tailored to this setting.
- Generating function and perturbation theory: standard tools for analysing sums and for how operators change under small modifications. · level: research-level

<details><summary>Original abstract</summary>

The paper studies dynamical systems of the interval with an indifferent fixed point of regularly varying type. Such systems appear in a natural way in Infinite Ergodic Theory as simple instances of systems where Darling-Kac theorems apply. Then, two important probabilistic results -- the convergence in law of the normalized information function towards a Mittag-Leffler law and the convergence in probability of the Shannon-McMillan-Breiman ratio towards the entropy -- are obtained as applications of Darling-Kac theorems. We exhibit an alternative proof for these results without the help of Darling-Kac theorems, via generating functions, functional analysis and perturbation theory of operators. We use as a key tool a generating function that is expressed in terms of the secant transfer operator associated with the dynamical system.

</details>

### [Stability of non-autonomous linear systems with restricted connectivity](https://arxiv.org/abs/2612.14074)
*Mohamed-Ali Belabbas, Vladyslav Bivziuk, Daniel Liberzon et al.* · `math.DS` · arXiv:2612.14074v1 · relevance 0.18

- **In one sentence**: The paper gives necessary and sufficient conditions for asymptotic stability of discrete- and continuous-time non-autonomous linear systems whose variables are coupled only along a prescribed connectivity graph.
- **In plain words**: The paper studies systems that change over time and whose parts influence one another only through a fixed pattern of allowed links, like a network where some connections are missing by design. The authors work out a complete set of conditions that decide whether such a system settles back to rest over time or not. The abstract states that these conditions are both necessary and sufficient, so they cover every case in either direction.
- **Why it matters**: Control and communication systems often have only certain components allowed to talk to each other, so a clean stability test for that structure is useful to engineers designing them. The text provided is only the abstract, so I cannot say how the conditions compare with existing results or how they would be applied in practice.
- **Background needed**: - Linear dynamical system: a rule where the next state (or rate of change) is a linear function of the current state, updated over time.
- Non-autonomous: the rules themselves change with time, rather than staying fixed.
- Asymptotic stability: any starting state eventually decays toward zero.
- Connectivity graph: a diagram of nodes (variables) and edges (allowed direct interactions).
- Necessary and sufficient conditions: a test that is both required for stability and enough to guarantee it.
- Discrete vs continuous time: updates at steps versus smoothly over time. · level: research-level

<details><summary>Original abstract</summary>

Discrete and continuous non-autonomous linear dynamical systems are studied. The coupling between the variables is formulated according to a connectivity graph which models the systems arising in control and communication problems where only certain interactions within the system are permitted. The full set of necessary and sufficient conditions is obtained for the possibility or the lack thereof of asymptotic stability.

</details>

## Combinatorics

### [Long Cycles in Random Subgraphs under an Average Degree Condition](https://arxiv.org/abs/2612.14648)
*Xinmin Hou, Zhi Yin* · `math.CO` · arXiv:2612.14648v1 · relevance 0.12

- **In one sentence**: The paper proves a conjecture of Krivelevich and Samotij: for any graph with average degree at least a large constant, keeping each edge with probability p above (1+ε)/d yields, with overwhelming probability, a cycle of length linear in d.
- **In plain words**: The paper asks what happens when you randomly delete edges from a network and keep only each connection with some probability p. For a graph with enough connections on average, it shows that once p is above a threshold, the surviving graph almost surely contains a long loop of connections. The result works for arbitrary graphs, including ones where some points have many links and others have none.
- **Why it matters**: It settles a specific conjecture by Krivelevich and Samotij and extends a known fact about standard random graphs to general graphs, so it sharpens our understanding of when long cycles appear. The text does not say what applications it may have beyond this area of graph theory.
- **Background needed**: - Graph: vertices (points) joined by edges (links); a cycle is a closed loop of edges.
- Average degree: the average number of edges per vertex.
- Random subgraph G_p: keep each edge independently with probability p.
- Erdős–Rényi random graph: the standard model of random graphs; above a critical density it develops a giant component.
- Supercritical threshold: the density (here about 1/d) past which large connected pieces form.
- Depth-first search and "excess" (edges beyond those needed for a tree) are the tools used to find the cycle.
- Branching processes: a way to model how connections spread, used in the appendix.
- Probability at least 1 − 2e^(−an) means failure is exponentially unlikely in the number of vertices n. · level: research-level

<details><summary>Original abstract</summary>

We prove a conjecture of Krivelevich and Samotij on long cycles in random subgraphs of graphs of large average degree. For every $\varepsilon>0$, there are constants $d_0,\gamma,a>0$ with the following property. Let $G$ be an $n$-vertex finite simple graph of average degree $d\ge d_0$, and let $G_p$ be the subgraph of $G$ obtained by retaining each edge independently with probability $p$. If $p\in[(1+\varepsilon)/d,1]$, then $$ \mathbb{P}\bigl(G_p\text{ contains a cycle of length at least }\gamma d\bigr) \ge 1-2e^{-an}. $$ This extends the classical supercritical long-cycle phenomenon in the Erd\H{o}s--R\'enyi random graph to arbitrary host graphs under an average-degree assumption, even when the degrees vary widely and many vertices are isolated. We split high-degree vertices to bound the maximum degree at the cost of a small loss in average degree. In the resulting graph, repeated truncated searches turn a local search estimate into a linear lower bound on the expected number of vertices in large components. The method of Krivelevich and Samotij then yields a long cycle via the total excess and depth-first search. The appendix gives an alternative proof of the excess bound using multitype Poisson branching processes and obtains an explicit lower bound on the expected total excess.

</details>

### [$h^*$-polynomial of graphical zonotope](https://arxiv.org/abs/2612.14165)
*Xinru Jiang, Yangbiao Zhou* · `math.CO` · arXiv:2612.14165v1 · relevance 0.11

- **In one sentence**: The paper gives a graph-theoretic description of the h*-polynomial of graphical zonotopes, constructs a regular unimodular triangulation, and uses it to derive the Integer Decomposition Property, unimodality, and a characterization of when the h*-polynomial is palindromic.
- **In plain words**: The paper studies a family of geometric shapes (zonotopes) built from graphs, meaning networks of nodes joined by edges. For each shape, counting the whole-number points inside it when it is scaled up follows a formula, and the paper studies the simplified numerator of that formula. The authors describe that numerator using the structure of the underlying graph, split the shape into simple pieces in a controlled way, and use this to establish several regularity properties of the numerator.
- **Why it matters**: Ehrhart-type counting formulas and their numerators link discrete counting to geometry, and results of this kind extend a known theorem of Stanley for general zonotopes to a specific graph-based family. The text does not indicate applications beyond combinatorics, so its wider significance is unclear from this text alone.
- **Background needed**: - Polytope: a convex, many-sided shape in any number of dimensions.
- Zonotope: a polytope formed as a Minkowski sum of line segments; graphical zonotopes arise from graphs by assigning a segment to each edge.
- Ehrhart polynomial: a formula giving the number of whole-number lattice points in a scaled copy of a polytope.
- h*-polynomial: the numerator of the generating function of the Ehrhart polynomial; its coefficients are nonnegative integers.
- Triangulation: cutting a shape into simplices (triangles, tetrahedra, and higher analogues) that meet cleanly; "unimodular" and "regular" are special properties of such cuttings.
- Integer Decomposition Property: every lattice point in a scaled copy can be written as a sum of lattice points from the original shape.
- Unimodal: the coefficient sequence rises then falls. Palindromic: the sequence reads the same forwards and backwards. · level: research-level

<details><summary>Original abstract</summary>

We study the Ehrhart polynomial of graphical zonotopes, which are classical polytopes whose rich structures establish a connection between graph theory and polyhedral geometry. The $h^*$-polynomial is the numerator of the generating function associated with the Ehrhart polynomial. Stanley \cite{stanley1990} established a remarkable result concerning the Ehrhart polynomials of general zonotopes. In this paper, we provide a graph-theoretic description of the $h^*$-polynomial of graphical zonotopes and construct a triangulation of their structure. We show that this triangulation is regular and unimodular, and prove that graphical zonotopes possess the Integer Decomposition Property. Consequently, we obtain the unimodality of their $h^*$-polynomials. Moreover, we characterize the graphs for which the $h^*$-polynomial of the corresponding graphical zonotope is palindromic.

</details>

## Numerical analysis

### [Geometric Surface Finite Elements](https://arxiv.org/abs/2612.15052)
*Valentin Vincent Neumann, Hanne Hardering, Simon Praetorius* · `math.NA` · arXiv:2612.15052v1 · relevance 0.17

- **In one sentence**: The paper builds finite element approximations for energy minimization of maps from curved hypersurfaces into Riemannian manifolds, using piecewise polynomial surface approximations together with geometric finite elements that keep discrete values exactly on the target manifold, and proves a priori error estimates with a nonlinear Strang-type lemma.
- **In plain words**: The paper studies how to compute approximate solutions to problems where a quantity is spread over a curved surface and must take values on a curved target space, such as harmonic maps from a surface into a sphere. Standard methods either approximate the surface and the values with flat, linear pieces, which can violate the constraint that values lie on the target, or enforce that constraint only at certain points. The authors combine a polynomial approximation of the surface with geometric finite elements, so the computed values stay on the target everywhere, and they prove how accurate the result is.
- **Why it matters**: Keeping computed values exactly on a constrained space, while also handling curved geometry, is a common need in computational geometry and materials modelling, such as orientation fields on surfaces. The text reports error estimates and numerical experiments for harmonic maps into the sphere, which supports the rates claimed, but it does not show applications beyond those examples.
- **Background needed**: - Finite element method: approximating a continuous problem by splitting the domain into small pieces (elements) and using simple polynomial functions on each.
- Harmonic map: a map between curved spaces that minimizes a energy (roughly, a stretching or distortion measure); the paper uses these as main examples.
- Riemannian manifold: a smooth curved space in which distances and angles are defined locally; the sphere is the example used in experiments.
- Hypersurface: a curved surface (or higher-dimensional analogue) embedded in a larger space.
- Geometric finite elements: elements whose values are constrained to lie on the target manifold, not just on a flat linear space.
- A priori error estimate: a guaranteed bound on how far the computed answer can be from the true one, derived before computing; the order (e.g. k_u, k_g) describes how fast the error shrinks as the mesh is refined.
- Strang lemma: a classical tool that splits the total error into an approximation part and a consistency part.
- Sobolev norms H^1 and L^2: ways of measuring the size of errors in the function and its gradient, or in the function alone. · level: research-level

<details><summary>Original abstract</summary>

We study finite element approximations of energy minimization problems for maps from a curved hypersurface with boundary into a Riemannian manifold, with harmonic maps and orientation fields on surfaces as typical examples. Such problems involve two geometries: that of the curved domain and that of the target. Surface finite elements account for the former, but they approximate functions with values in linear spaces. On surfaces, the manifold constraint is therefore usually enforced only at the Lagrange nodes or relaxed by penalization. Geometric finite elements satisfy the constraint exactly, but their error analysis has so far been restricted to flat domains. We combine the two, approximating the domain by a piecewise polynomial surface and the map values by geometric finite elements. The discrete maps thus take values in the target manifold at every point, while the energy is evaluated on the approximate surface. A nonlinear Strang lemma separates the geometric consistency error caused by the surface approximation from the error of approximating manifold-valued maps. For local minimizers of energies that are elliptic along geodesic homotopies, we prove a priori error estimates of order $\min\{k_u,k_g\}$ in $H^1$ and, given adjoint regularity, $\min\{k_u+1,k_g+1\}$ in $L^2$, where $k_u$ and $k_g$ denote the polynomial degrees of the geometric finite elements and of the surface approximation, respectively. We verify these assumptions for the harmonic energy under a curvature condition on the target. Numerical experiments for harmonic maps from graph surfaces into the sphere confirm these rates and show that a surface approximation of lower degree than the geometric finite elements limits the convergence.

</details>

### [Performance Evaluation of Multiple-Precision Floating-Point Basic Linear Algebra Computations Optimized for Arm CPUs](https://arxiv.org/abs/2612.13748)
*Tomonori Kouya* · `cs.PF` · arXiv:2612.13748v1 · relevance 0.15

- **In one sentence**: The paper vectorizes branch-free multiple-precision (multi-component floating-point) basic linear algebra routines using Arm Neon and SVE2 SIMD instructions, benchmarks them on three Arm CPUs against x86 CPUs, and applies them to LU decomposition and forward/backward substitution.
- **In plain words**: Computers normally store numbers with limited precision, and some calculations need far more digits for accuracy. This paper speeds up such high-precision arithmetic on Arm processors (the chips in many phones and laptops) by making the processor work on several numbers at once. The authors report that LU decomposition, a standard way to solve systems of equations, became up to 18.0 times faster and the follow-up substitution step up to 11.1 times faster on three Arm CPUs, with numerical error of the same order.
- **Why it matters**: Faster extended-precision linear algebra on Arm hardware matters for scientific computing that needs more accuracy than standard double precision, and for the growing use of Arm CPUs in laptops and servers. The text reports that Neon, not SVE2, was the more practical SIMD target on the test machines, which is useful for anyone choosing an implementation strategy; wider applicability beyond these benchmarks is not established in the text.
- **Background needed**: - Floating-point numbers: how computers approximate real numbers; "precision" is how many significant digits are kept.
- Multiple-precision / multi-component arithmetic: representing one high-precision number as a sum of several ordinary floating-point numbers.
- Branch-free code: code without data-dependent "if" choices, which lets many values be processed in lockstep.
- SIMD (single instruction, multiple data): one instruction operates on a vector of values at once. Arm Neon and SVE2 are Arm's SIMD extensions; Neon uses 128-bit vectors, SVE2 uses scalable vectors.
- Fused multiply-add (FMA): a single instruction computing a*b+c with one rounding step.
- LU decomposition: factoring a matrix into lower and upper triangular parts to solve linear systems; forward/backward substitution finishes the solve.
- Benchmarks: timed tests on specific hardware, so results depend on those machines. · level: research-level

<details><summary>Original abstract</summary>

Efficient computation on modern hardware, including CPUs and GPUs, requires effective use of parallel features such as SIMD instructions and multiple cores. On Arm CPUs, Arm Neon and SVE2 can be used to accelerate basic linear algebra computations. This paper demonstrates how IEEE binary32- and binary64-based multi-component-type multiple-precision arithmetic can be accelerated with Arm SIMD instructions through benchmark tests on three Arm CPUs -- Cortex-X925, Snapdragon X Plus (Oryon), and Cortex-A76 -- and compares the results with those obtained on x86 CPUs. The branch-free extended-precision algorithms of Zhang and Aiken are key to enabling fully vectorized implementations, because they contain no data-dependent conditional branches. Two of the three machines do not support SVE, and on the third the SVE vector length is equal to Neon's $128$ bits, suggesting that Neon is the more practical SIMD target. We also show that the benefit of switching to a fused multiply-add depends on architectural factors beyond SIMD width alone. As one application, we demonstrate that the optimized basic linear algebra computations accelerate a direct solver: LU decomposition and forward/backward substitution are accelerated by up to $18.0$ and 11.1 times, respectively, on three Arm CPUs while preserving the order of the numerical error.

</details>

## Logic and foundations

### [Local Stability in Infinitary Real-Valued Logic](https://arxiv.org/abs/2612.14132)
*Jos\'e Iovino, Franklin D. Tall* · `math.LO` · arXiv:2612.14132v1 · relevance 0.10

- **In one sentence**: The paper extends local stability theory to infinitary real-valued logic (with countable joins), giving equivalent characterizations of stable formulas via commuting limits, the order property, unique separately continuous extensions, and definability of realized types, and it reports descriptive-set-theoretic limits on the spaces of realized types.
- **In plain words**: The paper studies a branch of mathematical logic that describes how properties of objects can be measured by real numbers rather than just true or false. It asks when a "stable" measurement rule behaves predictably when you take repeated limits, and shows that several different-looking ways of defining this stability turn out to be equivalent. It also finds that, even for stable rules, the collections of "types" (descriptions of possible points) can be very irregular, including sets that are not Borel.
- **Why it matters**: The results give a precise, canonical way to define stability in a setting where some limits are not realized by actual points, which may matter for model theory and its links to analysis and probability. The text itself does not indicate wider applications, so the broader significance is uncertain.
- **Background needed**: - Model theory: studying mathematical structures through the formulas of a formal language.
- Real-valued logic: formulas return numbers in an interval instead of true/false.
- Infinitary logic: formulas may use countably many conjunctions or joins.
- Types and limits: a type is a description of possible points; some limits of types may not be realized by an actual point in the model.
- Order property: a combinatorial pattern whose absence is the usual mark of "tame" behaviour in model theory.
- Separately continuous extension: a function extended continuously in each argument separately.
- Borel and analytic sets: classes of sets in descriptive set theory measuring how definable or regular a set is. · level: research-level

<details><summary>Original abstract</summary>

We extend the theory of local stability to infinitary real-valued logic, Keisler's real-valued model theory with countable joins, where some limits of types go unrealized. Over a countable model and for a countable fragment of the logic, we call a formula stable when iterated limits of its values commute along realized limits of types, and prove stability equivalent to the absence of the order property with realized limits, to the existence of a unique separately continuous extension to the realized types, and to the definability of every realized type by a formula of the logic that is continuous on the realized types and compatible with their limits. The definitions are explicit and canonical: the upper limit of the instances along any approximating sequence from the model, with no separability hypothesis for the uniform metric, even when a stable formula has continuum many uniformly separated realized types. The key idea is a double limit criterion along arbitrary prescribed sets of limits, in which a failure of exchange produces an instance of the order property converging to the two prescribed limits at which exchange fails. For relational vocabularies the spaces of realized types are analytic, and even under stability no further regularity holds: every analytic set of binary sequences containing those with finitely many ones is the space of realized types of a stable formula, non-Borel sets included. A characterization of stability by free approximations, inspired by Harnik and Harrington, recovers the canonical value of a pair of realized types even when no joint realization takes that value.

</details>

### [Shelah's bounds at $\aleph_\omega$](https://arxiv.org/abs/2612.14263)
*Mohammad Golshani* · `math.LO` · arXiv:2612.14263v1 · relevance 0.08

- **In one sentence**: Gives self-contained proofs of Shelah's two upper bounds on the cardinal ℵ_ω^{ℵ_0} under the assumption 2^{ℵ_0} < ℵ_ω, avoiding the machinery of pcf theory and using generic ultrapowers for the forcing arguments.
- **In plain words**: This paper is about how large the number ℵ_ω^{ℵ_0} can be, which is a question about infinite sizes (cardinal numbers) in set theory. The author reproves two upper limits that Shelah originally proved, using direct arguments instead of the more specialized theory Shelah built for this purpose. The paper also shows that this number is a successor cardinal, meaning it is the next infinite size after some other one.
- **Why it matters**: Shelah's bounds are a central result about the behavior of infinite cardinal arithmetic, and making them accessible without the full pcf toolkit may help more researchers follow and use them. The text does not claim further consequences, so the wider significance beyond set theory is unclear from the abstract alone.
- **Background needed**: - Cardinal numbers: sizes of infinite sets, such as ℵ_0 (countable infinity), ℵ_1, ℵ_ω (the first size beyond all ℵ_n).
- Exponentiation of cardinals: ℵ_ω^{ℵ_0} is the size of the set of countable sequences of ordinals below ℵ_ω.
- The continuum hypothesis-style assumption 2^{ℵ_0} < ℵ_ω limits how big the continuum can be.
- Singular cardinals: ℵ_ω is a limit of smaller cardinals, which makes its arithmetic subtle.
- pcf theory: Shelah's theory of possible cofinalities of products of regular cardinals; the paper avoids it.
- Forcing and generic ultrapowers: techniques for building models of set theory with prescribed properties. · level: research-level

<details><summary>Original abstract</summary>

Assume $2^{\aleph_0}<\aleph_\omega$. We give self-contained proofs of Shelah's two bounds on $\aleph_\omega^{\aleph_0}$, namely $ \aleph_\omega^{\aleph_0}<\min\{\aleph_{(2^{\aleph_0})^+},\aleph_{\omega_4}\}.$ We also show that $\aleph_\omega^{\aleph_0}$ is a successor cardinal. Instead of appealing to the theorems of pcf theory, we work with the cofinalities of products of regular cardinals ordered point-wise. We also give alternative forcing arguments for the main combinatorial steps, using generic ultrapowers.

</details>

## Mathematical physics

### [Statistical Mechanics of One-Dimensional Long Range Quantum Systems: Complex Time Evolution and Transfer Operators](https://arxiv.org/abs/2612.13803)
*Matteo Scandi, \'Alvaro M. Alhambra* · `quant-ph` · arXiv:2612.13803v1 · relevance 0.10

- **In one sentence**: The paper studies complex-time evolution and the analyticity of the free energy density for one-dimensional long-range quantum spin chains, proves absence of thermal phase transitions for translationally invariant Hamiltonians with interactions decaying faster than 1/r^α with α>2, and introduces a quantum belief propagation based transfer operator to bypass the limits of earlier methods.
- **In plain words**: The paper asks whether long-range quantum chains in one dimension, where particles interact over long distances, can undergo sudden thermal changes like melting or magnetization, as short-range chains can. The authors show that the standard mathematical tool for ruling this out breaks down for some long-range interactions, so they build a modified version of that tool. With it, they prove that for interactions that fall off reasonably fast with distance, such phase transitions do not occur at any temperature.
- **Why it matters**: It closes a gap in the understanding of thermal behavior in one-dimensional quantum systems, where long-range interactions had been a known obstacle. The authors also say the finite-time singularity they find raises an open question about whether it has concrete physical consequences, which the text does not resolve.
- **Background needed**: - Quantum spin chain: a line of tiny quantum magnets, each interacting with its neighbours.
- Long-range interaction: a coupling that weakens with distance but more slowly than in short-range models.
- Thermal phase transition: an abrupt change in a material's collective state as temperature varies, such as freezing or magnetization.
- Free energy density: a per-site quantity from which thermodynamic properties are derived; its analyticity (smoothness in the mathematical sense) signals the absence of sharp transitions.
- Complex time evolution: running the system's dynamics with imaginary-valued time, a standard technical device.
- Lieb–Robinson bounds: limits on how fast effects can spread through a quantum system.
- Transfer operator: a matrix-like object used to compute partition functions and correlations.
- Quantum belief propagation: a method for building approximate local operators from a Hamiltonian. · level: research-level

<details><summary>Original abstract</summary>

The focus of this work is twofold: first, we characterize the behavior of complex time evolution for long range models in one dimension; second, we study the analyticity of the free energy density for translational invariant Hamiltonians. We show that complex time evolution is entire in the thermodynamic limit for exponentially decaying interactions, but that it develops a finite time singularity for any quasi--exponential potential. This raises the question of whether thermal phase transitions can appear for long range systems, as the standard method to study one-dimensional quantum spin chains hinges on the analyticity of the complex time evolution. This is shown to not be the case: we prove the absence of phase transitions at all temperatures for any translationally invariant Hamiltonian with bound energy across surfaces (i.e., with interactions decaying at least as $O(1/r^\alpha)$ with $\alpha>2$). To circumvent the limitation of previous methods, we introduce a modification of the transfer operator based on the quantum belief propagation operator, whose analyticity only relies on the existence of Lieb--Robinson bounds. In doing so, we also provide estimates for the decay of correlations that improve on previous results from the literature. Put together, the results complete the characterization of thermal properties of one--dimensional systems, and raise the question of whether the divergence of the complex time evolution has any concrete physical consequences.

</details>

### [WKB approximation of the fourth order Schr\"odinger equation in the oscillatory regime](https://arxiv.org/abs/2612.15359)
*Giulia Elena Aliffi, Giovanni Nastasi* · `math-ph` · arXiv:2612.15359v1 · relevance 0.08

- **In one sentence**: The paper adapts a WKB-based numerical scheme, previously built for the standard Schrödinger equation, to a fourth-order Schrödinger equation (SE4) used for carrier transport in semiconductor devices, and proves well-posedness, epsilon-uniform stability and second-order nodal convergence for fixed epsilon in the initial-value setting.
- **In plain words**: The paper concerns a mathematical model of how electrons move through very small semiconductor devices, such as resonant tunneling diodes, when the electric field is high and the usual simple description of electron energy no longer holds. Its solutions oscillate rapidly, so they are hard to compute directly. The authors adapt an existing shortcut method for the standard version of this equation to the fourth-order version, prove that the resulting problem is mathematically sound and that the method's error shrinks predictably, and compare its accuracy and cost against a standard finite-difference calculation.
- **Why it matters**: Accurate and cheap numerical solvers for highly oscillatory wave-type equations matter for simulating nanoscale electronics, where direct brute-force computation becomes expensive. The text does not report the size of the efficiency gain or any device-level results, so the practical payoff is not yet shown here.
- **Background needed**: - Schrödinger equation: a wave equation describing quantum particles such as electrons; its solutions oscillate quickly in space.
- Fourth-order version: a variant with higher-order derivatives, used here to capture electron behaviour beyond the simple parabolic energy approximation.
- WKB approximation: a technique that writes rapidly oscillating waves as a smooth amplitude times a fast phase, making them easier to compute.
- Well-posedness: the problem has a unique solution that depends continuously on the initial data.
- Epsilon-uniform stability: the method stays stable as the small parameter epsilon (tied to how fast the waves oscillate) goes to zero.
- Second-order convergence: halving the grid spacing roughly quarters the error.
- Finite-difference method: a standard numerical technique that approximates derivatives on a grid of points.
- Resonant tunneling diode: a semiconductor device in which electrons pass through a barrier by quantum tunnelling. · level: research-level

<details><summary>Original abstract</summary>

The fourth-order Schrodinger equation (SE4) has recently been introduced in G.E. Aliffi, G. Nastasi, V. Romano, Z. Angew. Math. Phys., 76:155 (2025), to describe carrier transport in semiconductor devices, such as resonant tunneling diodes (RTDs), under high electric fields, where the parabolic band approximation is no longer valid. As in the standard Schrodinger equation, solutions of the SE4 are highly oscillatory, requiring specific numerical techniques for their efficient resolution. In this paper, we adapt a Wentzel-Kramers-Brillouin (WKB)-based numerical method, originally developed for the standard Schrodinger equation in A. Arnold, N. Ben Abdallah, C. Negulescu, SIAM Journal on Numerical Analysis, 49(4) (2011), to the fourth-order setting. For the initial-value formulation, we prove well-posedness, epsilon-uniform stability, and second-order nodal convergence for fixed epsilon, under the stated assumptions. The efficiency of the proposed approach is then assessed through a comparison with a classical finite-difference method, with particular emphasis on accuracy and computational cost.

</details>

## Optimization and control

### [A proximal gradient algorithm for entropy-regularized stochastic control: a convergence rate analysis](https://arxiv.org/abs/2612.14350)
*Winston Yu, Qiang Du, Wenpin Tang* · `math.OC` · arXiv:2612.14350v1 · relevance 0.18

- **In one sentence**: The paper proves convergence rates for a proximal gradient method that finds optimal policies for entropy-regularized stochastic control problems with high-dimensional states and nonlinear control effects on the diffusion term, under smallness and discounting conditions.
- **In plain words**: This paper is about how to steer a randomly evolving system, such as a noisy process that changes over time, toward the best behavior when the controller also adds some randomness to its choices. The authors propose an iterative update method and show, under stated conditions, that its guesses approach the optimal policy quickly: faster than any polynomial rate in the general case, and exponentially fast in the finite-horizon case under a mild regularity assumption. They also run a numerical experiment suggesting some of their assumptions may be stronger than needed.
- **Why it matters**: Entropy regularization, which encourages a controller to keep its choices spread out, is used in reinforcement learning and related fields, so faster guaranteed convergence for such methods matters for both theory and computation. The text does not show how the results would perform in applied settings beyond the one numerical experiment, so practical impact is uncertain.
- **Background needed**: - Stochastic control: choosing actions over time for a system that evolves under random noise, aiming to maximize an expected reward.
- Policy: a rule that maps the current state to an action.
- Entropy regularization: adding a penalty for overly deterministic policies, which makes the problem smoother and easier to solve.
- Proximal gradient method: an iterative optimization scheme that takes gradient-style steps, with a term that keeps each step close to the previous one.
- Convergence rate: how quickly the iterates approach the optimum; "exponential" is faster than "superpolynomial," which is faster than any fixed power of the iteration count.
- Diffusion coefficient: the factor that sets how strongly random noise affects the state.
- Discount factor: the weight on future rewards relative to present ones. · level: research-level

<details><summary>Original abstract</summary>

We propose a proximal gradient method for solving entropy-regularized stochastic control problems, in which the state space has arbitrary dimension and the control may enter the diffusion coefficient nonlinearly. Under a smallness condition on the effect of the control on the diffusion coefficient, on the terminal reward in the finite-horizon case, and for a sufficiently large discount factor, we show that the iterates of the proximal method converge at a superpolynomial rate to the optimal policy. In the finite-horizon case, under a mild assumption on the regularity of the density of the initial condition, we show that the rate of convergence is exponential. Our assumptions concern only the model data, the initial policy, and the step sizes. Finally, we present a numerical experiment that suggests that our assumptions may be stronger than necessary.

</details>

### [Lipschitz continuous near-optimal Markov policies in risk-averse stochastic control](https://arxiv.org/abs/2612.14620)
*Jules Berry (L2S), Riccardo Bonalli (L2S), Laurent Pfeiffer (DISCO)* · `math.OC` · arXiv:2612.14620v1 · relevance 0.16

- **In one sentence**: For risk-averse stochastic control with a law-invariant coherent risk measure on the state cost and an expected control-effort penalty, the paper shows that for every ε > 0 there is an O(ε)-optimal feedback that is Lipschitz in the state and accumulated cost (constants of order O(1/ε)) and 1/2-Hölder in time, obtained as the gradient of a classical solution to a degenerate Hamilton-Jacobi-Bellman equation.
- **In plain words**: The paper studies how to steer a system over time when the outcome is judged cautiously, so that bad tail outcomes count heavily rather than only the average. Optimal strategies for this kind of problem can be written as simple rules that depend only on the current state and the cost accumulated so far, but nothing was known about how smoothly those rules change. The authors show that, for any tolerance ε > 0, a nearly optimal rule exists that changes smoothly (Lipschitz in state and cost, Hölder in time), with the smoothness constants growing as ε gets smaller.
- **Why it matters**: Smoothness of a feedback rule matters for whether it can be reliably computed and implemented, and the paper gives a concrete regularity result for a time-inconsistent problem where such guarantees are not obvious. The text does not indicate specific applications, so its wider relevance is uncertain from the abstract alone.
- **Background needed**: - Stochastic optimal control: choosing a strategy over time under randomness to minimize a cost.
- Feedback (Markov) policy: a rule that picks the action using only the current state and accumulated cost, not the full history.
- Coherent risk measure: a way of scoring uncertain losses that penalizes bad outcomes in a consistent, averaging-like way; law-invariant means it depends only on the outcome distribution.
- Time inconsistency: an optimal plan made at one time may stop being optimal later, since the risk criterion does not satisfy the usual dynamic-programming consistency.
- Moreau envelope: a smoothed approximation of a function, used here to replace the risk measure by a regularized version.
- Hamilton-Jacobi-Bellman (HJB) equation: a partial differential equation whose solution gives the value function and optimal feedback; "degenerate" means it lacks diffusion in some directions, and "classical solution" means it is smooth enough to satisfy the equation pointwise.
- Lipschitz continuity: the rule's output changes at most at a bounded rate with its inputs; Hölder continuity in time is a related, slightly weaker smoothness notion. · level: research-level

<details><summary>Original abstract</summary>

We study risk-averse stochastic optimal control problems in which the state cost is evaluated through a law-invariant coherent risk measure $\rho$ and the control effort in expectation. Optimal relaxed controls of such time-inconsistent problems can be chosen Markov in the state and the accumulated running cost, but their regularity is unknown. We show that, for every $\epsilon$ > 0, there exists a feedback which is Lipschitz continuous in the state and the accumulated cost, 1/2-H{\"o}lder continuous in time, with constants of order O(1/$\epsilon$), and which is also O($\epsilon$)-optimal. Importantly, this feedback is optimal for the problem in which $\rho$ is replaced by its Moreau envelope, and it is given by the gradient of a classical solution to a degenerate Hamilton-Jacobi-Bellman equation.

</details>

## Statistics theory

### [Adaptive Bayesian Learning of Linear Operators](https://arxiv.org/abs/2612.14302)
*Jiaheng Chen, Wenwen Li, Daniel Sanz-Alonso* · `math.ST` · arXiv:2612.14302v1 · relevance 0.17

- **In one sentence**: The paper proves Bayesian posterior contraction rates for learning bounded linear operators between Sobolev spaces, first under a Gaussian prior and then with a multiscale hierarchical prior that adapts to unknown regularity and attains the minimax rate.
- **In plain words**: The paper looks at how to learn a mathematical rule that turns one function into another, such as a map from an input signal to its output, using Bayesian methods. The authors show how fast the learned guess closes in on the true rule when the prior belief is smooth or rough by a different amount than the truth. They then build a more flexible prior that adjusts to the unknown smoothness and still achieves the best possible rate.
- **Why it matters**: Learning operators between function spaces is an active topic in scientific machine learning, and the paper ties that work to established Bayesian nonparametric theory. The text itself does not discuss applications, so its practical reach beyond theory is unclear from this abstract alone.
- **Background needed**: - Bayesian inference: starting with a prior belief, updating it with data to get a posterior distribution.
- Posterior contraction rate: how quickly the posterior concentrates around the true answer as data grows.
- Linear operator: a rule mapping functions to functions that respects addition and scaling.
- Sobolev space: a family of function spaces measuring smoothness, indexed by how many derivatives are controlled.
- Minimax rate: the best error rate any method can guarantee in the worst case over a class of problems.
- Adaptivity: a method that works well without knowing the true smoothness in advance.
- Nonparametric regression: estimating an unknown function without assuming a fixed finite parametric form. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the learning of bounded linear operators between Sobolev spaces from a Bayesian perspective. We first establish posterior contraction rates under a natural Gaussian prior on operators, quantifying the effect of prior--truth regularity mismatch. We then construct a multiscale hierarchical prior whose posterior adapts to unknown regularity parameters and contracts at the minimax rate. These rates are two-sided analogues of those in nonparametric regression, and our results therefore contribute to bringing together operator learning and Bayesian nonparametrics.

</details>

### [Sanity in Gaussianity: Theoretical minimum for Gaussian process modeling](https://arxiv.org/abs/2612.14140)
*Mengwu Guo* · `math.ST` · arXiv:2612.14140v1 · relevance 0.08

- **In one sentence**: A set of lecture-style notes that connects Bayesian, variational, reproducing kernel Hilbert space, and approximation-theory views of Gaussian process modeling, including weight-space versus function-space equivalence and the link between posterior uncertainty and interpolation error.
- **In plain words**: This is a set of notes explaining the mathematical foundations of a common tool for making predictions from data, called Gaussian process modeling. It walks through how several different ways of describing the same method (probability-based, optimization-based, and approximation-based) relate to one another. The text is a summary of the theory and does not report new experiments or results.
- **Why it matters**: Gaussian processes are widely used for prediction and for quantifying uncertainty, so a unified account of their theory may help readers see how the different viewpoints fit together. The text itself gives no evidence of new findings, so its value lies mainly in its teaching role.
- **Background needed**: - Gaussian process: a way of defining a probability distribution over functions, where any finite set of values has a joint bell-curve (normal) distribution.
- Bayesian inference: updating beliefs about unknowns using observed data and a prior assumption.
- Kernel: a function measuring similarity between inputs, which sets the smoothness and shape of predicted functions.
- Reproducing kernel Hilbert space: a space of smooth functions tied to a kernel, where the kernel's properties make calculations tractable.
- Variational formulation: describing a solution as the minimizer of some objective, rather than as a direct formula.
- Interpolation error: how far a predicted curve can be from the true function between known data points. · level: research-level

<details><summary>Original abstract</summary>

These notes provide a concise treatment of the mathematical foundations of Gaussian process modeling, with an emphasis on the connections between Bayesian inference, variational formulations, reproducing kernel Hilbert spaces, and approximation theory. Particular attention is devoted to the equivalence of weight-space and function-space formulations, the variational characterization of kernel-based predictors, and the relationship between posterior uncertainty and deterministic interpolation error estimates. The aim is to facilitate a coherent mathematical understanding of Gaussian process modeling.

</details>

## Statistical methods and applications

### [Weighted Composite Endpoint (WCE) Approach for Time-to-Event Hierarchical Endpoints in the Presence of non-Informative Censoring](https://arxiv.org/abs/2612.13962)
*Caroline Falvey, Huiman Barnhart, Sarah Rathwell et al.* · `stat.ME` · arXiv:2612.13962v1 · relevance 0.18

- **In one sentence**: The paper proposes a theoretical event-weighted survival framework for weighted composite endpoints (WCE) with time-to-event hierarchical outcomes, extending the existing empirical WCE estimator to handle censored (incomplete follow-up) data.
- **In plain words**: Clinical trials often track several bad outcomes for each patient, such as hospitalization or death, and combine them into one score that counts more serious events more heavily. This paper gives that kind of score a firmer mathematical footing and adapts it so it still works when some patients leave the study before their follow-up ends. The authors report simulation studies of how the method performs and show it on clinical trial data.
- **Why it matters**: Trials that combine outcomes into one weighted measure are common, so a method with a stated theoretical basis that handles incomplete follow-up could make such results easier to interpret and use. The text does not report how large the practical gain is over existing approaches, so its real-world impact remains to be judged.
- **Background needed**: - Composite endpoint: a single outcome made by combining several clinical events (e.g., death or hospital admission).
- Time-to-event analysis: studies the time until an event happens, not just whether it happens.
- Kaplan-Meier curve: a standard plot showing the share of patients still event-free over time.
- Censoring: when a patient's follow-up ends before the event is observed; the paper assumes this censoring is non-informative, meaning it is unrelated to the patient's risk of the event.
- Win statistics: methods that rank patient pairs by which one did better on a hierarchy of outcomes.
- Weights: numbers that express how much more important one event is than another. · level: research-level

<details><summary>Original abstract</summary>

The use of composite endpoints to estimate treatment efficacy in clinical trials is common, as it provides a way to capture the overall treatment effect across multiple relevant clinical outcomes. Approaches based on ordinal rank endpoints, such as win statistics, do not always utilize all events occurring in a patient's clinical course, nor account for relative magnitude of the importance between these endpoints. In contrast, the weighted composite endpoint (WCE) for time-to-event endpoints incorporates all event timings and relative magnitude on the importance between these events via weights within a weighted-survival framework. While the existing WCE approach is visually appealing as it resembles Kaplan-Meier curves, it is empirically based without underlying theoretical model and its estimation requires all subjects to have complete follow-up. We propose a theoretical event-weighted survival as the base for the WCE approach and extend current WCE estimation approach to incorporate censoring, broadening the applicability and interpretability of the WCE. In-depth simulation studies were conducted to evaluate the performance of the proposed approach, and clinical trial data was used for illustration.

</details>

### [Identifying Time Series with Common Transition Probability Matrices and Similar Regime Inferences in Markov-Switching Models](https://arxiv.org/abs/2612.15400)
*Edoardo Otranto, Luca Scaffidi Domianello* · `stat.AP` · arXiv:2612.15400v1 · relevance 0.18

- **In one sentence**: A two-phase frequentist clustering procedure that groups time series by shared Markov-switching transition probability matrices (using Frobenius distances and Wald tests) and then by similarity of estimated regime paths (using Hamming distances and likelihood comparisons), without fixing the number of groups in advance.
- **In plain words**: Many economic and financial series seem to move between calm and turbulent phases, and a statistical model can estimate those phases and how likely each switch is. This paper offers a method for sorting many series into groups that share the same switching behaviour, and then checking whether they also share the same timing of those phases. The authors report Monte Carlo simulations showing the method performs well, and an application to US stock indices and Treasury bond yields.
- **Why it matters**: Deciding which series can be modelled together is a practical question for anyone fitting regime-switching models to many assets, and the method aims to choose simpler multivariate models from the data. The text does not report how it compares with existing alternatives, so its relative advantage is unclear from the abstract alone.
- **Background needed**: - Markov-switching model: a model where an unobserved "regime" (for example calm or volatile) changes over time according to fixed switching probabilities.
- Transition probability matrix (TPM): a table giving the probability of moving from each regime to each other regime.
- Frobenius distance: a standard way to measure how far apart two matrices are, by summing squared differences of their entries.
- Wald test: a statistical test of whether estimated parameters equal specified values, here whether transition probabilities are equal across series.
- Hamming distance: the count of positions where two sequences differ, here used to compare estimated regime sequences.
- Frequentist clustering: grouping data using estimates and tests based on repeated-sampling reasoning, rather than Bayesian priors.
- Monte Carlo experiment: simulated data with known truth, used to check how well a method works. · level: research-level

<details><summary>Original abstract</summary>

We propose a frequentist clustering algorithm to identify groups of time series sharing the same transition probability matrix (TPM) in Markov-Switching (MS) models and to assess whether they also exhibit common regime dynamics. The procedure comprises two sequential phases. First, series with similar TPMs are grouped using the Frobenius distance and Wald tests for transition probability equality. Second, within each group, series with similar regime inferences are identified via Hamming distances and likelihood-based comparisons of alternative multivariate MS specifications. This framework enables data-driven selection of parsimonious multivariate models, ranging from independent Markov chains to common and block-specific regime structures, without pre-specifying the number of groups. Monte Carlo experiments show strong performance across different data-generating processes and sample sizes. An empirical application to US stock indices and Treasury bond yields illustrates its ability to detect common transition dynamics while distinguishing groups with different regime inferences.

</details>

## AI industry news

### [What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.23

- **In one sentence**: A news piece, titled around building projects in 24 hours with small language models on a Lenovo ThinkStation PGX workstation using NVIDIA's GB10 chip, but the provided text is empty, so its actual content cannot be confirmed.
- **In plain words**: The article appears to be about what people can make in a single day using smaller AI language models on a desktop computer from Lenovo that carries an NVIDIA chip. The text supplied with it is empty, so I cannot tell what was built, how well it worked, or what conclusions the author drew. Only the title is available.
- **Why it matters**: Running capable AI models on a personal desktop rather than in a large data center is a topic of practical interest for developers and small teams. Beyond the title, however, I cannot say whether this piece offers anything new or reliable, so treat it as unverified.
- **Background needed**: - Language models: AI systems trained on large amounts of text to read, write, and answer questions.
- Small language models: versions with fewer internal settings (parameters), so they need less computing power and can run on local hardware.
- Workstation: a powerful desktop computer aimed at professional work.
- GPU/accelerator chip: a processor well suited to the math AI models require; NVIDIA is a major maker of these.
- Note: the source text is missing, so no results or claims can be checked. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AgentPhone raises $4.5M to give AI agents their own phone numbers](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A Y Combinator-backed startup, AgentPhone, has raised $4.5 million to let AI agents sign up for their own phone numbers and communicate across several messaging platforms.
- **In plain words**: A small company called AgentPhone has raised $4.5 million in funding. Its product gives AI programs, often called agents, their own phone numbers so they can sign themselves up for service and send and receive messages on different chat and messaging apps. The text is a short announcement and does not describe how the system works in detail.
- **Why it matters**: It is a small example of AI software being given its own identity and way to contact people or services, which could matter as more AI tools act on users' behalf. The source is brief, so it is unclear how widely the product will be used.
- **Background needed**: - AI agent: a program that carries out tasks on its own, such as booking, messaging, or signing up for accounts, rather than only answering questions.
- Y Combinator (YC): a well-known startup accelerator that provides early funding and mentoring to young companies.
- Seed funding: an early round of investment, here $4.5 million, used to build a product and find customers.
- Phone number as identity: many online services use phone numbers to verify accounts, so a number gives an agent a way to pass those checks and reach people.
- Messaging platforms: apps such as SMS text messaging and other chat services that people use to communicate. · level: introductory

<details><summary>Original abstract</summary>

The YC-backed startup lets AI agents sign themselves up for phone numbers and communicate across multiple messaging platforms.

</details>

### [Former product chief at X launches trust infrastructure startup called Foil](https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A former X product chief has launched Foil, a startup aimed at helping companies distinguish legitimate bots from malicious ones as AI agents spread across online services.
- **In plain words**: A new company called Foil wants to help businesses tell apart "good" bots from "bad" ones online. The article says AI agents are becoming a normal part of everyday digital activity, which makes this kind of sorting more important. The text is brief and does not describe how the product works or what results it has.
- **Why it matters**: Worth noting because more automated software is acting on websites and apps, so companies may need better ways to verify it. The article gives few details, so it is unclear how large or practical this effort will be.
- **Background needed**: - A "bot" is an automated program that performs tasks online; some are harmless (like search indexing), others are abusive (like spam or fraud).
- An "AI agent" is software that can take actions for a user, such as booking, browsing, or making purchases, with little direct human input.
- "Trust infrastructure" generally means the tools and systems that verify who or what is acting online; the article uses the term without defining it.
- The founder previously led product at X (the social media company formerly called Twitter).
- The article is a short announcement and does not include technical detail, data, or independent evaluation. · level: introductory

<details><summary>Original abstract</summary>

A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life.

</details>

### [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Can Your Agent's Memory Find the Answer? Introducing recall-eval" appears to announce a tool for testing whether AI agents can retrieve the right information from their stored memory, but the article text is missing, so its details cannot be confirmed.
- **In plain words**: The title suggests a new testing tool called recall-eval, aimed at checking whether AI assistants that keep a memory of past information can find the correct answer when they need it. The article body is empty, so I cannot say how the tool works, what it measures, or what results were reported.
- **Why it matters**: Reliable memory is a practical concern for AI agents that handle ongoing tasks, since a memory that fails to surface the right fact can lead to wrong answers. Because the text is unavailable, I cannot say how significant this release is or how it compares with existing evaluation methods.
- **Background needed**: - An "AI agent" is a program that carries out multi-step tasks on a user's behalf, often by calling tools or consulting stored information.
- "Agent memory" usually means information the system saves from earlier sessions or documents and looks up later, often through search over stored text.
- An "evaluation" (eval) is a standardized test used to measure how well a system performs a specific skill.
- "Recall" here refers to a system's ability to retrieve the correct stored information when asked.
- The article text is missing, so this brief relies only on the title. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Agents That Wake Up: How CUGA Listens, Acts and Reports Back](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.08

- **In one sentence**: A news piece titled "Agents That Wake Up: How CUGA Listens, Acts and Reports Back" that appears to cover CUGA, an AI agent system, but the supplied text is empty, so its content cannot be verified.
- **In plain words**: This item is titled as a story about CUGA, a system that seems to be an AI "agent" able to listen for requests, carry out actions, and report results. The article body was not provided, so I cannot say what CUGA does in detail, who built it, or how well it works.
- **Why it matters**: AI agents that act on a user's behalf are a growing area of interest, so the topic may matter. However, with no text available, I cannot confirm any claims or assess its significance.
- **Background needed**: - An AI "agent" is a program that does multi-step tasks on its own, rather than only answering a single question.
- "Listens, acts and reports back" describes the usual agent loop: take a request, perform steps (such as using tools or software), then return a result.
- The title alone does not show what CUGA is, its design, or its results; a full article is needed for those details. · level: introductory

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model](https://arxiv.org/abs/2612.14880)
*\'Alvar-Gin\'es Legaz-Aparicio* · `cs.CL` · arXiv:2612.14880v1 · relevance 0.33

- **In one sentence**: A technical report on Alfa 1, a roughly 520M-parameter Spanish-focused language model trained from scratch with its own tokenizer, corpus, and three-stage training recipe, plus an Instruct variant evaluated against a Qwen2.5-0.5B control.
- **In plain words**: This report describes a small AI language model built mainly for Spanish, trained from nothing rather than adapted from an existing model. The authors explain each design choice, such as model size, vocabulary, training data mix, and learning-rate schedule, and they also record the mistakes they found along the way. On their own Spanish test, the model scored highest among similarly sized models they compared, second only to a model four times its size.
- **Why it matters**: Most capable language models are English-centred or large, so a small model designed around Spanish and written up as a how-to for others to train their own may be useful to smaller research groups and to low-power robotics or embedded use. The evidence is limited, though: the comparison relies on the authors' in-house Spanish benchmark and a single control model, and the report itself says that separation is only indicative.
- **Background needed**: - Language model: a program trained on large amounts of text to predict and generate words; "parameters" are its adjustable internal numbers (520M means about 520 million).
- Pretraining and fine-tuning: first training on broad text, then further training on instructions so the model follows requests.
- Tokenizer: the step that splits text into word-pieces the model reads.
- Architecture terms (RoPE, RMSNorm, SwiGLU, GQA): standard design components used in modern models like Llama and Qwen.
- Learning-rate schedule (WSD: warmup, stable, decay): how quickly the model's training adjustments are made over time; annealing means slowing them down at the end.
- Context window: how much text the model can consider at once (here 8,192 tokens).
- Benchmarks: standardized tests used to compare models; the IFEval and MT-Bench tests measure instruction following and conversation quality. · level: intermediate
- Matched keywords: pretraining, tokenizer, architecture

<details><summary>Original abstract</summary>

We present Alfa 1, a ~520M-parameter language model trained from scratch (own tokenizer, corpus and recipe, no pre-existing weights) with Spanish as the main language of the corpus and a Llama/Qwen-style architecture (RoPE, RMSNorm, SwiGLU, GQA). To the best of our knowledge, it is the first general-purpose model below one billion parameters, with a modern architecture and an Instruct variant, trained from scratch with Spanish as its main language. The report is written for readers who want to train their own model: each design decision (size, tokenizer, corpus mixture, progressive context window, WSD schedule) is justified by its principle and supporting data, and the defects found are documented. Training follows three stages: warmup, a WSD stable phase, and a final annealing phase in which the learning rate decays while the mixture is enriched with higher-quality sources, code, mathematical reasoning and general knowledge. The budget is 80B tokens (65B main pretraining, 15B annealing) with a final context of 8,192 tokens. The evaluation combines standard benchmarks, an in-house Spanish benchmark and an analysis of free-form generation, where Alfa 1 obtains the highest Spanish score among the evaluated models of its scale (6/10 versus 5 for Qwen2.5-0.5B and 3 for Qwen3-0.6B), second only to Salamandra-2B, a model four times larger. Alfa 1 Instruct is also evaluated on IFEval-es, MT-Bench and Spanish Bench against a control: the Qwen2.5-0.5B base fine-tuned with the same corpus and recipe. Instruction following barely changes with the base model, while reading comprehension improves with the larger pretraining budget; with a single control, this separation is indicative only. Training ran on a single consumer GPU; the model fits on embedded boards such as the Raspberry Pi and is meant as a base for autonomous systems and collaborative robotics that interpret instructions in Spanish.

</details>

### [Replacing QKV with a Comparison Operator](https://arxiv.org/abs/2612.14672)
*Lei Zhang, Zhaoen Qu* · `cs.AI` · arXiv:2612.14672v1 · relevance 0.30

- **In one sentence**: The paper proposes replacing query-key-value (QKV) attention with a single antisymmetric pairwise comparison operator, shared across both orderings of each pair, and reports exact conservation and invariance properties plus benchmark results on N-body dynamics, QM9, and MD17 ethanol.
- **In plain words**: Many AI models that reason about objects interacting, such as particles or molecules, use a standard mechanism called attention, which decides how much each item should pay attention to every other item. This paper swaps that machinery for one simpler rule that compares each pair of items in a way that is flipped when the order is reversed, so that the push one item gives another is matched by an equal and opposite push back. The authors report that this design keeps certain physical rules, such as conservation of momentum and invariance to shifting or rotating a system, built in by construction, and that it performs better than a Transformer on some tests while doing worse on others.
- **Why it matters**: Building physical laws into a model's structure, rather than hoping training teaches them, could matter for learned simulators and molecular models. The text is a preprint with limited evidence: the MD17 energy result is from a single seed, and force prediction favored the baseline, so the broader claims need independent testing.
- **Background needed**: - Attention: a mechanism in Transformer models where each item weighs how relevant every other item is.
- QKV (query, key, value): the three learned projections that standard attention uses to compute those weights.
- Conservation law: a quantity, such as total momentum, that stays constant over time in a physical system.
- Translation and rotation invariance: a model's outputs do not change when the whole system is shifted or rotated in space.
- N-body dynamics: simulating many bodies that pull on each other, such as planets or particles.
- QM9 and MD17: standard benchmark datasets of small molecules, used to predict properties and atomic forces.
- MAE (mean absolute error): the average size of prediction errors; lower is better.
- Antisymmetric: a function f(a,b) equal to minus f(b,a), so the two orderings cancel. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Query-key-value (QKV) attention is the default primitive for modeling interacting entities. We replace the entire QKV machinery with a single antisymmetric comparison operator, evaluated by one shared network on both orderings of each pair. Antisymmetric interactions, relative geometric features, and bias-free aggregation provide exact discrete conservation, translation invariance, and layer-wise momentum conservation in the interaction channel, independent of training. The operator unifies antisymmetric attention scores, Bradley-Terry comparison, Plackett-Luce ranking, and Saaty's reciprocal AHP judgments. An odd-even decomposition separates pairwise interactions from shared environmental information while preserving the conservation guarantees. Experiments on N-body dynamics, QM9, and MD17 ethanol demonstrate translation invariance to floating-point precision and a conservation residual 5 million times smaller than attention baselines. The rotation-invariant variant achieves zero rotation gap at initialization for a 180-degree rotation and an MAE of 2.11 on QM9, compared with 15.62 for an identically configured Transformer. On MD17, gradient balancing reduces the energy MAE to 2.30 versus 2.45 for the Transformer in a single-seed experiment, while force prediction still favors the baseline. Symmetric padding masks preserve structural guarantees across variable-size systems. The resulting Comparison Machine establishes a QKV-free interaction architecture for physically grounded neural world models.

</details>

## Machine learning theory

### [Conditional optimal transport with mean-variance constraints](https://arxiv.org/abs/2612.13787)
*Bingyan Han* · `stat.ML` · arXiv:2612.13787v1 · relevance 0.41

- **In one sentence**: The paper builds a constrained conditional Wasserstein gradient flow, with Carlen–Gangbo mean-variance constraints, for training mean-field neural ODE residual networks, and proves well-posedness, a global Polyak–Lojasiewicz inequality, and exponential convergence under a quantitative condition.
- **In plain words**: The paper studies a mathematical way of training very deep and wide neural networks, treating the network as a continuous flow of many small steps. The training is constrained so that the average and spread of the network's parameters stay fixed, which mirrors normalization used in practice. The authors show that under these constraints the training dynamics are well defined and converge exponentially to the best possible solution, provided a stated quantitative condition holds.
- **Why it matters**: Parameter normalization is common in deep learning, so a theory that builds it into the training geometry could help explain why normalized networks train reliably. The text does not show practical training gains; the link to practice is a motivation the authors state, not a demonstrated result.
- **Background needed**: - Neural network training: adjusting weights to reduce a loss or energy.
- Residual network (ResNet): a deep network where each layer adds a small correction to its input; in the limit it becomes an ordinary differential equation (neural ODE).
- Mean-field limit: describing very wide networks by the distribution of their parameters rather than individual weights.
- Optimal transport / Wasserstein distance: a way to measure how much "mass" must move to turn one distribution into another, giving a geometry on distributions.
- Gradient flow: a continuous path that steadily decreases an energy, here the free energy.
- Fokker–Planck equation: a partial differential equation describing how a distribution evolves under drift and random spreading.
- Polyak–Lojasiewicz inequality: a condition implying that gradient descent converges quickly, without needing convexity.
- Mean-variance constraints: fixing the mean and variance of the parameter distribution during optimization.
- Softmax attention: the weighting mechanism used in transformer models. · level: research-level
- Matched keywords: mean-field, Wasserstein gradient flow, optimal transport

<details><summary>Original abstract</summary>

We develop a constrained conditional Wasserstein gradient flow framework for training infinitely deep and wide residual neural networks, represented by mean-field neural ordinary differential equations. Motivated by parameter normalization in deep learning, we incorporate the mean-variance constraints of Carlen and Gangbo into the conditional optimal transport framework and study the resulting intrinsic geometry. We derive the associated nonlinear Fokker--Planck equation and prove its well-posedness. We establish chain rules, characterize the descending local slope of the free energy, and identify the solutions as constrained Wasserstein gradient flows. Exploiting the strong geodesic convexity of entropy under the moment constraints, we obtain a global Polyak--Lojasiewicz inequality and prove exponential convergence to the unique minimizer of the free energy under a quantitative condition. Finally, we verify our assumptions for three neural network architectures, including softmax attention with a bounded value matrix.

</details>

### [The Implicit Bias of Normalized Momentum Mirror Descent for Separable Linear Classification](https://arxiv.org/abs/2612.14387)
*Yixuan Yang, Gao Huang, Xiangkun Wu et al.* · `cs.LG` · arXiv:2612.14387v1 · relevance 0.31

- **In one sentence**: The paper proves that normalized momentum mirror flow and its discrete version (NMMD) converge in direction to the maximum-margin linear classifier defined by the mirror geometry, with stated convergence rates, for separable linear classification with exponential-type losses and absolutely homogeneous mirror potentials.
- **In plain words**: When a model can perfectly separate its training data, many possible solutions fit equally well, and the optimizer's own habits quietly pick one. This paper studies a particular optimization method, normalized momentum mirror descent, in the simple setting of drawing a dividing line between two classes of points. It shows that the method's final direction settles on the same "widest-gap" dividing line that a chosen geometry determines, and that momentum speeds up the path there without changing which line is chosen.
- **Why it matters**: It gives a precise statement of which solution an optimizer selects when many solutions fit the data, and it argues that the geometry of the optimizer, not momentum, drives that choice. The text suggests this links to known results for Adam and Muon, but the link is a suggestion in the abstract and is not tested here beyond the linear and neural-network experiments it reports.
- **Background needed**: - Classification: sorting inputs into two labelled groups, here with a linear boundary.
- Separable data: the two groups can be split perfectly by some boundary.
- Implicit bias: the tendency of an optimizer to pick a particular solution among many that fit the data equally well.
- Maximum-margin classifier: the boundary with the largest gap to the nearest points of each class.
- Mirror descent: a generalization of gradient descent that measures distance with a chosen geometry (the mirror potential) rather than plain Euclidean distance.
- Momentum: a technique that carries past update directions forward to speed up training.
- Normalized updates: steps scaled to a fixed length, so only their direction matters.
- Exponentially tailed loss: a penalty for mistakes that shrinks exponentially as the margin grows, as in logistic or exponential loss.
- Continuous flow vs discrete iterations: the idealized smooth-time version of an algorithm versus its actual step-by-step version. · level: research-level
- Matched keywords: implicit bias

<details><summary>Original abstract</summary>

Understanding the implicit bias of optimization algorithms is central to explaining which interpolating solutions are selected by overparameterized models. In this paper, we characterize the implicit bias of normalized momentum mirror flow (NMMF) and normalized momentum mirror descent (NMMD) for separable linear classification with exponentially tailed losses and absolutely homogeneous mirror potentials. Within a unified framework for the continuous and discrete dynamics, we prove that the NMMF trajectory and the iterates generated by NMMD converge in direction to the maximum-margin classifier induced by the mirror geometry. We further establish convergence rates for both the Bregman directional error and the maximum-margin gap. Our results distinguish the roles of geometry and momentum: the mirror potential determines the selected maximum-margin solution, while momentum affects the optimization dynamics without altering the implicit bias. This perspective also connects with existing implicit bias results for optimizers such as Adam and Muon, suggesting more broadly that differences in solution selection may reflect the geometry induced by the optimizer. Experiments on linear models and neural networks corroborate these theoretical predictions.

</details>

## Large language models

### [Pac{\`i}MT: Advancing Machine Translation for Underserved Eastern Lombard](https://arxiv.org/abs/2612.15190)
*Edoardo Signoroni, Pavel Rychl\'y* · `cs.CL` · arXiv:2612.15190v1 · relevance 0.19

- **In one sentence**: PacìMT is a set of Italian-to-Eastern Lombard machine translation models built from scarce, mostly non-parallel resources, comparing LLM prompting, back-translation, and small trained student models against a fine-tuned NLLB baseline.
- **In plain words**: Eastern Lombard is a regional language spoken in northern Italy that has almost no translated text and no machine translation system, and current AI language models handle it unreliably. The authors built the first Italian-to-Eastern Lombard translators using small sources such as dictionaries, proverbs, a Gospel translation, and about 27,000 untranslated sentences. Small specialized models trained on this data beat the large language model that generated their training data, and two native speakers judged the outputs in line with the automatic scoring.
- **Why it matters**: It shows a practical route for building translation tools for low-resource languages with little parallel text, using AI-generated and back-translated data. Its relevance beyond this one language is plausible but the text only covers Eastern Lombard and a limited set of features.
- **Background needed**: - Machine translation: software that converts text from one language to another.
- Parallel data: pairs of the same sentence in two languages, used to train translators.
- Back-translation: translating real text from the target language back into the source language to create synthetic training pairs.
- Large language model (LLM): a large AI text generator; "prompting" means instructing it with written descriptions or example pairs.
- chrF++: an automatic score that compares character sequences between a system's output and a reference translation; higher is better.
- ByT5 and NLLB: neural translation models; ByT5 works on individual characters, and NLLB is a large multilingual translation model.
- Eastern Lombard: a regional Romance language related to Italian, with little written standardization. · level: research-level

<details><summary>Original abstract</summary>

Eastern Lombard has almost no parallel data and no translation system of its own, and current LLMs do not write it reliably. We build Pac{\`i}MT, the first Italian-to-Eastern Lombard machine translation models, from few, readily available data from dictionaries, sayings, a Gospel translation, and 27k untranslated sentences. We compare eight LLMs with seven prompting strategies, and four model types trained on gold data, on our own back-translations, and on translations by the best LLM. Our own back-translation gives most of the gain from authentic text; LLM translations into Lombard add the rest. Two students, ByT5 (60.2 chrF++) and a 23M-parameter character model (58.4), outperform the LLM setup that created their data (57.3), and the character model outperforms a fine-tuned NLLB 27 times its size; the best LLM setup, with examples from the benchmark, reaches 65.0. Two native speakers rank the systems as chrF++ does and cannot distinguish ByT5 from the LLM given benchmark examples. Finally, for the three features we examine, the forms the systems write follow the description given to the LLM, and the students keep them. We release the relevant code, models, and data.

</details>

### [Leaving a Trait With TraitMark: Semantic Post-Hoc Text Watermarking](https://arxiv.org/abs/2612.14891)
*Janek Bevendorff, Alexandra Kublikova, Henry Plutz et al.* · `cs.CL` · arXiv:2612.14891v1 · relevance 0.15

- **In one sentence**: TraitMark proposes a training-free, post-hoc semantic watermark for existing human-written text, claiming high detection rates, good text quality, robustness, and a theoretically grounded null hypothesis for detection.
- **In plain words**: The paper addresses how to mark text so people can later tell where it came from. Instead of marking only AI output, it proposes adding a hidden signal to genuine human text after it is written. The authors present TraitMark as a method that aims to keep the text readable while still being detectable.
- **Why it matters**: Watermarks on AI text can be removed and only work for models that use them, so marking human text is an alternative approach that matters for fighting disinformation. The abstract gives only the high-level claims, so how well it performs in practice is not shown in this text.
- **Background needed**: - Watermark: a hidden, statistically detectable signal embedded in text that is hard for readers to notice.
- Generation-time watermark: added while a language model writes text; does not apply to text already written.
- Post-hoc watermark: added to text after it already exists, such as a finished human-written document.
- Semantic: works on the meaning of the text rather than only on individual word choices.
- Training-free: needs no extra model training to apply.
- Null hypothesis: the default assumption that the text is unmarked; detection tests whether the evidence rejects it.
- Detection rate and text quality: how often the mark is found, and how natural the marked text still reads. · level: research-level

<details><summary>Original abstract</summary>

Large language models have increased the need to mark AI-generated text to combat disinformation and other abuses. Watermarking generated text, however, solves only part of the problem, since not all language models are watermarked and watermarks are easy to remove. A better solution to the problem is to mark genuine human text instead. However, that requires embedding a watermark into existing text post hoc. Many suitable text watermarks were proposed before the advent of large language models. Yet, few post-hoc watermarks that use state-of-the-art language technology exist, and generation-time watermarks, while adaptable, are ill-suited to the task. This paper proposes TraitMark, a new training-free and robust semantic post-hoc watermark that combines high detection rates with high text quality and can be detected using a theoretically grounded null hypothesis.

</details>

## Computer vision

### [Decoupling Seeking from Reasoning for Streaming Video Understanding](https://arxiv.org/abs/2612.14518)
*Yupei Guo, Zongshang Pang, Mayu Otani et al.* · `cs.CV` · arXiv:2612.14518v1 · relevance 0.13

- **In one sentence**: BiSeek is a training-free framework that splits streaming video question answering into a frozen multimodal embedder that seeks relevant evidence for both reactive and proactive queries and a frozen multimodal LLM that reasons over that evidence.
- **In plain words**: Some video assistants watch a live feed and must either answer questions about what already happened (reactive) or speak up when something specific happens later (proactive). This paper proposes BiSeek, which uses one fixed model to search the video for the moments that matter and a second fixed model to reason about what it finds, so neither needs retraining. For proactive questions, the language model first describes what the missing evidence would look like, and the search model checks incoming frames against those descriptions so the language model only runs at promising moments.
- **Why it matters**: The authors report the best overall results on three streaming benchmarks, including gains on the hour-long StreamArena (reactive accuracy 15.1 to 18.8, proactive 13.4 to 20.3 over the strongest baselines), with a small memory footprint of about 2.27 MiB of past embeddings. Whether this shared-search design generalizes beyond these benchmarks is not shown in the text.
- **Background needed**: - Streaming video: video that arrives continuously, so the system cannot see the future and has limited compute.
- Reactive query: a question about the past, such as "what did the person pick up earlier?"
- Proactive query: a request to respond when a future event occurs, such as "tell me when the door opens."
- Multimodal embedder: a model that maps frames and text into a shared numeric space so that relevance can be measured by similarity.
- Multimodal large language model (MLLM): a model that takes images or video plus text and produces a text answer.
- Training-free / frozen: the models are used as they are, without any further training on this task.
- Inference budget: the limit on how much computation can be spent answering in real time. · level: research-level

<details><summary>Original abstract</summary>

A streaming video assistant must answer questions about the past (reactive queries) and respond when a certain event occurs (proactive queries), under a limited inference budget. Both types of queries share the same intermediate goal of spotting relevant evidence in the video stream. Nevertheless, prior work mostly handles them with separate pipelines, because the evidence for a reactive query already exists when the query arrives, whereas the evidence for a proactive query has yet to appear. Reactive methods therefore keep a memory of the past, and proactive methods train or prompt a model to decide when to respond. We present BiSeek, a lightweight and training-free framework that decouples evidence seeking from reasoning: one frozen multimodal embedder seeks the evidence for both kinds of query, and a frozen multimodal large language model (MLLM) reasons over it. For a reactive query, the embedder retrieves the past frames that best match the query, and the MLLM answers in one call from these frames and the recent frames. For a proactive query, the MLLM first generates visual evidence targets (VETs), short descriptions of what the evidence would look like. We then use the same frozen embedder to compute the relevance of the incoming frames to the query and its VETs to select candidate moments, and the MLLM answers the query only at these moments instead of at every step. BiSeek achieves the best overall results on three streaming video understanding benchmarks. On the hour-long StreamArena, it raises the accuracy for reactive queries from 15.1 to 18.8 and proactive accuracy from 13.4 to 20.3 over the strongest baselines. It also keeps only 2.27 MiB of embeddings for the past on average and keeps up with a live stream.

</details>

### [Parameter Efficient Domain Adaptive Object Detection via Noise-Guided Layer Selection](https://arxiv.org/abs/2612.14474)
*Tzuhsuan Huang, I-Sheng Fang, Pin-Yen Chiu et al.* · `cs.CV` · arXiv:2612.14474v1 · relevance 0.12

- **In one sentence**: The paper proposes NGLS, which picks the stable backbone layers of an object detector (by comparing outputs on clean versus noise-injected inputs) to fine-tune when adapting it to a new image domain, reducing trainable parameters and GPU memory.
- **In plain words**: Object detectors trained on one kind of image often perform poorly on another, such as clear street scenes versus foggy ones, and fixing this usually means retraining the whole model, which is costly. This paper shows that updating only a selected part of the model can work as well or better, and it picks that part by checking which layers give stable outputs when the input is slightly noisy. The authors report large savings in trainable parameters and GPU memory, with a small accuracy gain on one example.
- **Why it matters**: Cutting the cost of adapting detection models to new domains matters for running them on limited hardware, such as in driving or surveillance settings. The text reports results on two adaptation settings and several detectors, but the evidence shown here is limited to the abstract, so the generality of the gains is not yet clear.
- **Background needed**: - Object detection: finding and labeling objects (like cars or people) in images.
- Domain adaptation: adjusting a model trained on one data source (the source domain) so it works on different data (the target domain), here without labels on the target data.
- Source-free and unsupervised adaptation: the first uses only the trained model, not the original source data; the second uses unlabeled target images.
- Backbone: the feature-extracting part of a network that the detector builds on; "layers" are its stacked processing stages.
- Fine-tuning: updating a model's weights on new data; fewer trainable parameters means less computation and memory.
- Faster R-CNN and Deformable DETR: two common detector architectures.
- mAP: mean average precision, a standard score for detection accuracy. · level: research-level

<details><summary>Original abstract</summary>

Domain Adaptive Object Detection (DAOD) aims to adapt a detector trained on a labeled source domain so that it generalizes well to an unlabeled target domain with a different data distribution. Existing DAOD methods typically fine-tune the entire source model on the target domain, resulting in unnecessary parameter updates and increased GPU memory consumption. In contrast, we show that fine-tuning only a subset of backbone layers can achieve comparable or even superior performance. In this paper, we propose Noise-Guided Layer Selection, NGLS, to efficiently identify these layers. Specifically, we measure the stability of each backbone layer by assessing the similarity of its outputs on clean inputs and noise-injected inputs, and we select stable layers for fine-tuning. To demonstrate the effectiveness of NGLS, we integrate it into both Source-Free Object Detection (SFOD) and Unsupervised Domain Adaptive Object Detection (UDAOD) methods, which use different detectors such as Faster R-CNN (FRCNN) and Deformable DETR (DeDETR) as the base model. The experimental results demonstrate that our method significantly reduces the number of trainable parameters and GPU memory usage while maintaining comparable or even surpassing performance compared to baseline methods. For example, on the Cityscapes to Foggy Cityscapes adaptation, our method reduces 98% of trainable parameters and 20% of peak memory usage when adapting a DeDETR-based SFOD model, and improves the detection performance by 0.9% mAP.

</details>

## Reinforcement learning

### [Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](https://arxiv.org/abs/2612.14283)
*Sofia Gilardini, Kelly W. Zhang* · `cs.LG` · arXiv:2612.14283v1 · relevance 0.23

- **In one sentence**: Uses pretrained time series foundation models to forecast each arm's next reward and acts greedily on those forecasts with epsilon-greedy exploration, as a hyperparameter-free approach to non-stationary multi-armed bandits.
- **In plain words**: This paper looks at the problem of repeatedly choosing among several options whose payoffs drift over time, such as a set of ads or prices where the best choice changes. Usually, algorithms for this need settings that depend on how fast things change, and those settings are hard to pick without past data. The authors use large models pretrained on general time series to predict each option's next payoff and then make simple choices based on those predictions.
- **Why it matters**: The text reports that these simple policies can match or outperform several non-stationary bandit baselines when no environment-specific tuning is possible, which makes it relevant to practitioners facing unknown dynamics. The text does not establish how general this is beyond the synthetic and real-world datasets tested, so the scope of the claim is still open.
- **Background needed**: - Multi-armed bandit: a repeated choice among options ("arms") where you only see the reward of the option you pick.
- Non-stationary: the reward patterns change over time, so past averages can become misleading.
- Epsilon-greedy: mostly pick the option that currently looks best, but occasionally pick at random to keep learning.
- Hyperparameter: a setting chosen by the user before running an algorithm, which here often depends on how fast the environment changes.
- Time series foundation model: a large model pretrained on many time series so it can forecast new ones without task-specific training.
- Partial feedback: you only learn the reward for the option you chose, which makes forecasting harder than with complete data. · level: intermediate
- Matched keywords: bandit

<details><summary>Original abstract</summary>

Non-stationary bandit algorithms commonly require hyperparameters that encode the structure or rate of environmental change, and their empirical performance can be highly sensitive to these choices. Setting such hyperparameters typically requires either sufficient historical data or prior knowledge of the environment, both of which are often unavailable in practice. We investigate whether pretrained time series foundation models can enable robust decision-making across diverse non-stationary bandit environments without environment-specific hyperparameters. A central challenge is that time series foundation models are generally trained with complete time series, whereas bandit policies must select actions to maximize cumulative reward under partial, action-dependent feedback. We use pretrained time series foundation models to forecast each arm's next-step reward and act on the forecasts with a simple epsilon-greedy decision rule. Across environments constructed from synthetic processes and real-world time series datasets, we find that these simple policies can match or outperform a range of non-stationary bandit baselines when environment-specific tuning is not possible.

</details>

### [Variance-Aware Sequence Policy Optimization](https://arxiv.org/abs/2612.14253)
*Fangxun Shu, Yue Liao, Lei Zhang et al.* · `cs.LG` · arXiv:2612.14253v1 · relevance 0.22

- **In one sentence**: VA-SPO proposes an RL policy-optimization method for vision-language models that sets the clipping range per prompt using the variance of the policy ratio, with asymmetric bounds for positive and negative advantages.
- **In plain words**: This paper looks at how to train AI models that read images and reason through math problems using trial-and-error feedback. The authors argue that existing training methods use one fixed limit on how much the model may change per update, which is a poor fit because problems vary widely in difficulty. They propose a method that adjusts that limit on the fly based on how uncertain the model's own predictions are, and report that it beats two standard baselines on four math-reasoning benchmarks with Qwen3-VL models.
- **Why it matters**: Stabilizing reinforcement learning for multimodal reasoning is an active problem, and a per-prompt adaptive limit is a simple idea that could matter if the gains hold up. The text gives only the abstract, so the size of the improvements and how robust they are cannot be judged from it; the phrase "new algorithmic paradigm" is the authors' own framing.
- **Background needed**: - Vision-language models (VLMs): AI models that take both images and text as input.
- Reinforcement learning (RL): training by rewarding good outputs and penalizing bad ones.
- Policy optimization: updating the model's behavior step by step, with each update kept within a limit so training stays stable.
- Clipping: a cap on how far one update can move the model; here the cap is set per prompt.
- Advantage: how much better or worse an answer turned out than expected; positive means better than average.
- Policy ratio: how much the new model's probability for an answer differs from the old model's.
- DAPO and GSPO: existing published training methods that use fixed clipping limits and serve as baselines.
- Benchmarks named: MathVision, MathVista, DynaMath, WeMath (math reasoning tests with images). · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Eliciting complex visual reasoning capabilities in VLMs via Reinforcement Learning is uniquely challenging due to the extreme heterogeneity of multimodal prompts. Existing policy optimization algorithms such as DAPO and GSPO fundamentally rely on static mechanisms to constrain policy updates. We identify this as a critical \textit{Static Dilemma}: applying the exact same clipping range across all prompts completely ignores the drastic variations in task difficulty. Consequently, this rigid boundary truncates valuable exploration on complex tasks, while failing to suppress noisy updates on simpler ones. To address this, we propose Variance-Aware Sequence Policy Optimization (VA-SPO), a dynamic RL framework that replaces rigid constraints with a variance-aware, asymmetric clipping mechanism. Utilizing Policy Ratio Variance ($\sigma_r$) as a real-time confidence monitor, VA-SPO dynamically expands the upper clipping bound for positive advantages to secure rare, correct reasoning paths during high-variance exploration. Conversely, it strictly compresses the lower bound for negative advantages to rigidly filter out incorrect reasoning. Extensive experiments on Qwen3-VL models (2B and 8B) across challenging benchmarks (MathVision, MathVista, DynaMath, and WeMath) demonstrate that VA-SPO significantly outperforms standard static baselines, including DAPO and GSPO, establishing a new algorithmic paradigm for visual reasoning. Our code is publicly available at https://github.com/shufangxun/vaspo

</details>

## AI safety and alignment

### [SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment](https://arxiv.org/abs/2612.15066)
*Qingyuan Zhong, Zhan Yu, Jing Zhao et al.* · `cs.AI` · arXiv:2612.15066v1 · relevance 0.24

- **In one sentence**: SafeGuide is a bilingual (Chinese-English) supervised fine-tuning dataset of about 150,558 samples that trains LLMs to give constructive guidance instead of bare refusals to unsafe queries, built on a 10-domain, 56-category safety taxonomy.
- **In plain words**: Chatbots are trained to avoid harmful requests, but often they just refuse or dodge, which is unhelpful. This paper introduces SafeGuide, a large set of example conversations in Chinese and English that teaches AI models to respond to risky questions with useful, safe advice instead. The authors report that fine-tuning two models (Llama-3.1 and Qwen3) on this data improved safety and helpfulness, and they say it also held up against some adversarial "jailbreak" prompts.
- **Why it matters**: Making safe models less needlessly unhelpful is a practical problem that affects how usable AI assistants are, and the paper targets the training data side, which the authors say has received less attention than benchmarks. The text reports that the method was applied in a Tencent production setting, but it gives no independent evaluation details, so the size of the real-world benefit is unclear from the abstract alone.
- **Background needed**: - Supervised fine-tuning: further training a language model on labeled example question-and-answer pairs.
- Safety alignment: training models to avoid harmful outputs.
- "Alignment tax": the loss of usefulness or capability that can come with added safety training.
- Refusal vs. guidance: a flat "I can't help" versus a response that explains risks and offers safe alternatives.
- Self-instruct: a method where a model generates new training examples from seed examples.
- Rejection sampling: generating several candidate answers and keeping only those that pass a quality check.
- 3H (Helpful, Honest, Harmless): the three quality criteria used to judge responses.
- Jailbreak attacks: prompts crafted to trick a model into ignoring its safety rules. · level: intermediate
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

The rapid advancement of Large Language Models (LLMs) has highlighted the importance of ensuring their safety. However, progress in LLM safety alignment is hindered by two limitations: (1) current research mainly focuses on designing safety benchmarks and safety classifiers, with little emphasis on developing training datasets; and (2) existing public safety alignment datasets suffer from limitations, including limited coverage of safety categories, low-quality responses that rely on refusals or evasions, and a monolingual (primarily English) focus. These limitations hinder safety improvements and contribute to an infamous "alignment tax". To address these issues, we introduce SafeGuide, a large-scale, high-quality, and bilingual (Chinese-English) dataset designed for LLM safety alignment through Supervised Fine-Tuning. SafeGuide aims to enable models to provide more helpful and constructive positive guidance in response to unsafe queries, rather than issuing simple refusals. We first construct a two-level fine-grained safety taxonomy comprising 10 domains and 56 categories. Based on this, we expand the coverage of data categories using an improved self-instruct method. To ensure high-quality and diverse responses, we utilize a two-stage rejection sampling process guided by a unified 3H (Helpful, Honest, Harmless) Quality Assessment Model. SafeGuide comprises 150,558 samples. Our experiments on Llama-3.1 and Qwen3 demonstrate that fine-tuning on SafeGuide dataset enhances both safety and positive guidance capabilities, while mitigating the alignment tax, and demonstrates generalization to adversarial jailbreak attacks. Our method has been applied in Tencent's safety and trustworthy LLM production environment, demonstrating effective reduction of refusals and improved positive guidance performance. We release the code and data at: https://github.com/qing-yuan233/SafeGuide.

</details>

### [GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense](https://arxiv.org/abs/2612.14611)
*Xi Wang, Songlei Jian, Yiming Zhang et al.* · `cs.AI` · arXiv:2612.14611v1 · relevance 0.22

- **In one sentence**: GeoHyper is a proposed jailbreak defense for vision-language models that uses a hypernetwork to generate a per-request LoRA weight update from the joint image-and-text context, constrained to a safety-oriented subspace.
- **In plain words**: Vision-language models are AI systems that read both pictures and text, and attackers can hide harmful requests across both to trick them into answering. The authors first found that these tricks weaken the safety signals that existing defenses rely on. They propose GeoHyper, which builds a small, request-specific adjustment to the model so it refuses harmful inputs while still answering normal ones.
- **Why it matters**: Jailbreaks that combine image and text are a practical safety concern for deployed AI systems, and the paper reports tests on five models and several attack types. The text reports results only as claims of superior resistance and a better safety-utility balance; without the full experiments, the size and reliability of those gains are not yet clear.
- **Background needed**: - Vision-language model (VLM): an AI that takes images and text as input and produces text.
- Jailbreak: a crafted input meant to make an AI ignore its safety training.
- Safety alignment: training that makes a model refuse harmful requests.
- LoRA (low-rank adaptation): a small add-on set of weights that changes a model's behavior without retraining all of it.
- Hypernetwork: a network that outputs the weights of another network, here producing a LoRA update for each input.
- Safety-utility trade-off: the tension between refusing harmful requests and remaining helpful on ordinary ones.
- Refusal redirection: steering the model's internal representations toward refusing when harm is detected. · level: research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Despite advances in safety alignment, Vision-Language Models (VLMs) frequently fail to generalize across structurally diverse and evasive attack scenarios. While recent defenses use independently derived safety-reference signals to guide inference-time decisions, they remain vulnerable to diverse jailbreaks. We first conduct an empirical study and discover that complex multimodal attack-context variations significantly weaken the safety-reference signals used for defense decisions, motivating safety interventions derived directly from the joint image--text context rather than from an isolated reference signal. To address this limitation, we propose GeoHyper, the first multimodal jailbreak defense framework that learns to generate an adaptive LoRA update for each request from its full image--text context. GeoHyper learns this mapping through representation-level refusal redirection and benign preservation, while constraining the generated updates to a safety-oriented subspace. Extensive experiments across five VLMs and diverse multimodal jailbreak attacks demonstrate that GeoHyper achieves superior jailbreak resistance over existing defenses, effectively mitigating the safety-utility trade-off and preserving the models' general capabilities.

</details>

## Interpretability

### [Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction](https://arxiv.org/abs/2612.14756)
*Lukas Moddemann, Alexander Diedrich, Ingo Pill et al.* · `cs.LG` · arXiv:2612.14756v1 · relevance 0.22

- **In one sentence**: DeepAutoDiag learns model-based diagnosis models automatically from cyber-physical system time-series data by combining sequential discretization, anomaly detection, explainability-based component dependency extraction, and SAT-solver root-cause reasoning.
- **In plain words**: Engineered systems such as spacecraft and industrial equipment record streams of sensor readings, but turning those readings into a model that explains which part caused a fault usually requires experts to write that model by hand. This paper proposes a method that builds such a diagnosis model directly from the sensor data. The authors report that it produces diagnostically useful descriptions of the system on two benchmark systems and a real application using International Space Station data.
- **Why it matters**: Hand-building diagnosis models is costly to create and maintain, so learning them from data that is already collected could matter for monitoring complex systems. The text does not give quantitative results, so how well it performs relative to expert-built models is unclear from this summary alone.
- **Background needed**: - Model-based diagnosis: finding which components of a system are faulty by checking observations against a model of how the system should behave.
- Consistency-based diagnosis: a style of diagnosis that flags components whose assumed-healthy behaviour conflicts with what was observed.
- Cyber-physical system: a system combining computing with physical machinery, such as spacecraft or plants, monitored by sensors.
- Time-series data: measurements recorded repeatedly over time.
- Discretization: turning continuous sensor values into a small set of named states or modes.
- Explainability (e.g., TimeSHAP): methods that estimate how much each input signal contributed to a model's output.
- Predicate logic and satisfiability (SAT) solver: a formal logic language and a tool that searches for assignments making all logical statements true; here used to find candidate root causes. · level: research-level
- Matched keywords: interpretability, explainability

<details><summary>Original abstract</summary>

Model-based diagnosis identifies the underlying causes of abnormal system behavior and requires operational observations and an expressive system representation. However, these representations are typically constructed by domain experts, making their construction and maintenance resource-intensive. Meanwhile, cyber-physical systems continuously generate time-series data that remain largely underutilized for diagnosis model learning. Automatically deriving diagnosis models from these data therefore remains an open challenge. To address this gap, we introduce DeepAutoDiag, an integrated methodology combining sequential discretization, anomaly detection, and component dependency extraction. Building on previous work, DeepAutoDiag introduces topology-oriented sequential state representations and replaces heuristic component mappings with dependencies learned directly from discretization models. Explainability methods, such as TimeSHAP, identify input signals relevant to each learned symbolic state. The relevance scores are combined with state-conditioned deviations from nominal signal behavior to select diagnostically relevant components. The resulting symbolic modes, anomaly symptoms, and component dependencies are encoded in predicate logic and used for root-cause reasoning within a satisfiability solver. We evaluate our methodology on two cyber-physical system benchmarks and a real-world application using data from the International Space Station. The results demonstrate that DeepAutoDiag can derive diagnostically useful system descriptions from time-series data without requiring manually specified diagnosis models, while preserving the interpretability of consistency-based diagnosis.

</details>

### [PIKA: A Physics-Informed Koopman Autoencoder for Glacier Mass Balance Forecasting](https://arxiv.org/abs/2612.13758)
*Hardik Iyer, Hetansh Waghela, Akshat Bhalani et al.* · `cs.LG` · arXiv:2612.13758v1 · relevance 0.17

- **In one sentence**: PIKA is a compact physics-informed Koopman autoencoder that forecasts five years of annual glacier mass balance from in situ observations, climate variables and glacier attributes, without satellite imagery, and is benchmarked on 121 glaciers against an LSTM.
- **In plain words**: Glaciers are shrinking worldwide as the climate warms, which threatens meltwater supplies and adds to sea-level rise. This paper presents PIKA, a small machine-learning model that predicts how much glacier mass each year will be gained or lost over the next five years, using past measurements, weather data and basic glacier details. Across 121 glaciers, it performed about as well as a standard recurrent neural network (an LSTM) while using roughly one-ninth as many parameters.
- **Why it matters**: Reliable multi-year glacier forecasts matter for water and energy planning, and the model's calibrated uncertainty ranges and readable memory timescale may make it easier to trust. The authors themselves say sparse field observations, not model design, remain the main limit, and the text does not show the approach would generalise beyond this benchmark.
- **Background needed**: - Glacier mass balance: the yearly net change in a glacier's ice, from snow gained minus ice and snow melted.
- Koopman autoencoder: a model that compresses data into a simpler hidden space where patterns evolve in a more linear way over time.
- Physics-informed: the model is built or constrained using known physical rules rather than learning everything from data alone.
- LSTM: a common neural network type for sequences, with many more parameters than PIKA.
- Conformal prediction intervals: a statistical method for attaching error ranges to predictions with a stated coverage level.
- Seed-paired ablation: removing one part of a model and re-running it with matched random starting points to test whether that part helps. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Anthropogenic warming is driving sustained glacier mass loss worldwide, threatening seasonal meltwater supplies and contributing to sea-level rise. Yet multi-year glacier mass-balance forecasting remains difficult because in situ observations are sparse and geographically biased. We present PIKA, a compact Physics-Informed Koopman Autoencoder that predicts five years of annual glacier mass balance from historical observations, climate variables, and glacier attributes, without satellite imagery. Across a global benchmark of 121 glaciers, PIKA achieves performance comparable to a standard LSTM while using roughly one-ninth as many parameters. It also provides conformally calibrated prediction intervals and exposes a bounded latent memory with an interpretable timescale of about 3.5 years. Seed-paired ablations do not resolve an IID accuracy advantage for any individual component. Instead, we suggest that the model's compact, structured design provides stability and interpretability without requiring a large recurrent network, while sparse in situ observations remain the main limitation on multi-year forecasting. These findings show that lightweight models trained on standard observational and climate data can provide transparent forecasts with calibrated uncertainty, offering a practical foundation for long-term water and energy planning as observational records expand.

</details>

## AI for mathematics

### [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](https://arxiv.org/abs/2612.15368)
*Lin Yao* · `cs.CL` · arXiv:2612.15368v1 · relevance 0.26

- **In one sentence**: HyperLean builds a multi-repository Lean 4 proof hypergraph with taint-tagged, frozen data splits and reports that topology-guided fine-tuning of Qwen3-8B improves multi-hop lemma composition over flat supervision without hurting bare proving.
- **In plain words**: Computer-checked math proofs written in the Lean 4 language are often stored as large, tangled collections of files. This paper organizes many such collections into one linked map of which results depend on which others, and marks parts that are unfinished or use unproven assumptions. The authors then train a language model on pieces of that map and report that it gets better at combining several earlier results into a new proof, while its ability to prove things with no helper results does not drop.
- **Why it matters**: Research-level formal math is a harder test for AI provers than textbook competition problems, and better-organized training data could matter for that. The text does not show how much the gains would carry over to other models or to unseen research problems, so the practical reach is still unclear.
- **Background needed**: - Lean 4: a programming language and proof assistant where a computer checks each step of a math proof.
- Declaration / lemma: a named, proven statement that later proofs can reuse.
- Premise: an earlier result a proof relies on.
- Hypergraph: a network where one node can depend on a group of inputs at once, useful for showing which lemmas together support a proof.
- Multi-hop composition: chaining several reasoning steps or lemmas to reach a result.
- "sorry" / axiom taint: markers showing a proof is unfinished or relies on assumed, unproven statements; the paper excludes these from its leak-free training graph.
- Supervised fine-tuning: further training a language model on example data with known correct answers.
- Qwen3-8B: the open language model used in the experiments. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

Newly open-sourced research-level Lean 4 formalizations from Google DeepMind, OpenAI, Anthropic, and Teorth move neural theorem proving beyond self-contained competition problems, yet raw repositories remain unstratified, partially tainted by unfinished proofs, and flattened into isolated files. We introduce HyperLean, a unified multi-corpus Lean 4 AND-OR proof hypergraph, stratified dataset index, and hypergraph-guided training framework spanning 72 repository builds (17.24M declarations and 164.3M proof-premise records). We construct frozen whole-paper splits (train, val, test, and live-audited open_conjectures) with full provenance, domain, hop-depth, difficulty, and uniform sorry/axiom taint tags, releasing both a strictly leak-free training graph and a complete research graph. Over this hypergraph, we study controlled topological dependency-cone supervised fine-tuning on Qwen3-8B under a four-stage canonical Lean 4 kernel and declaration-signature verification gate, demonstrating substantial multi-hop composition gains over flat supervision without degrading bare no-premise proving, alongside a leak-free interactive hypergraph tool interface for active lemma extraction.

</details>

### [Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild](https://arxiv.org/abs/2612.14408)
*Hantao Lou, Zhe Ye, Hao Wang et al.* · `cs.LG` · arXiv:2612.14408v1 · relevance 0.22

- **In one sentence**: The paper proposes counterexample-based faithfulness (CEF), a reference-free metric for checking whether a formal repository translated between proof assistants (Coq/Isabelle to Lean) preserves meaning, and an LLM agent, Transformal, that searches for counterexamples with program-analysis tools.
- **In plain words**: Mathematical proofs are written in several computer proof systems that use different underlying logics, so a large body of verified work in one system cannot easily be reused in another. This paper looks at how to check that an automatic translation between such systems keeps the original meaning, and it introduces a method that searches for inputs on which the source and translated versions give different results. The authors report that their agent, Transformal, found such disagreements more accurately than the same language model judging directly, and that its feedback helped improve translations.
- **Why it matters**: Reusing verified mathematics across proof systems is a practical goal, and a reliable way to check translation faithfulness is a prerequisite for it. The reported gains are from the authors' own benchmarks (297 expert-labeled declaration pairs and a translation benchmark), so their generality beyond these settings is not established by the text.
- **Background needed**: - Proof assistants (Coq, Isabelle, Lean): software where mathematical statements and proofs are checked by a computer.
- Logic/foundations: each system rests on a different formal logic, so the same statement may not mean exactly the same thing when moved.
- Formal repository translation: automatically converting a whole codebase of formal proofs from one system to another.
- Faithfulness: whether the translated item means the same as the original.
- Counterexample: a concrete input on which two versions disagree; finding one shows a translation is not faithful.
- LLM agent: a language model that uses external tools (here, compiler-based analysis) in a loop.
- Balanced accuracy: an accuracy score that averages performance across correct and incorrect cases, so it is not inflated by a majority class. · level: research-level
- Matched keywords: Lean, Isabelle

<details><summary>Original abstract</summary>

Large verified developments are scattered across proof systems with different logics, such as Coq, Isabelle, and Lean. Formal repository translation enables their reuse across systems, but checking translation faithfulness, i.e., whether a translation preserves the meaning of its source, is difficult. Most existing faithfulness metrics check a statement against a reference or an informal description within a single logic, so they do not directly apply to translation. To bridge this gap, we propose counterexample-based faithfulness (CEF), a reference-free metric that reduces faithfulness checking to counterexample finding. A counterexample consists of source and target inputs that semantically represent the same object but lead to incompatible observations. To make counterexample search more reliable and efficient, we build Transformal, an LLM agent supported by four stages of program-analysis tools. The stages extract dependencies and elaborated signatures from the compilers, derive candidate inputs from branch conditions, and replay each candidate in both proof systems. To evaluate Transformal, we construct TF-judge, a benchmark of 297 expert-labeled declaration pairs from 18 real-world Coq and Isabelle repositories translated into Lean. With GPT-5.6 Sol, Transformal reaches 94.92% accuracy and 93.30% balanced accuracy, compared with 80.54% and 78.33% for the same model judging directly. The counterexamples of Transformal also provide precise feedback for translation by showing where a translation diverges. On our translation benchmark TF-translation, using Transformal judge as feedback raises GPT-5.6 Sol's pass rate from 80.25% to 92.48%, four times the gain of compiler feedback. Counterexamples thus make translation faithfulness both measurable and repairable, and Transformal finds them more reliably and efficiently than baselines.

</details>

## Robotics and embodied AI

### [Autonomous Driving as Physical AI Coach for High-Performance Driving](https://arxiv.org/abs/2612.14212)
*Makoto Suminaka, Hiroshi Yasuda, Jonathan Y. Goh et al.* · `cs.HC` · arXiv:2612.14212v1 · relevance 0.16

- **In one sentence**: A small between-subject pilot (N = 8) testing whether an autonomous driving system's ride-along, used as an expert demonstration, improves high-performance driving skill more than watching video of the same driving.
- **In plain words**: Learning to drive a car at its physical limits is hard, partly because the feel of acceleration and weight shifting is hard to get from watching. This study asked whether riding along in a self-driving car that drives at the limit can teach people better than watching videos of it. Eight participants were split into two groups, and the ride-along group showed larger improvement, better retention over the short term, and better performance on a reversed track.
- **Why it matters**: It suggests that physically experiencing a demonstration, rather than just seeing it, may help people build skills that transfer to new situations, which could matter for driver training and other motor-skill coaching. The authors themselves describe the results as exploratory and hypothesis-generating, and with only eight participants the trends are not yet reliable.
- **Background needed**: - Between-subject study: each participant is in only one condition (ride-along or video), so groups are compared rather than the same person under both.
- Vehicle dynamics: how a car's acceleration, braking, and cornering forces change with speed and grip, and how weight shifts between wheels.
- Lateral acceleration: sideways force felt in a corner; a measure of how hard the car is being pushed.
- Retention and transfer: retention is how well skill holds after a delay; transfer is how well it carries over to a different task, here a reversed track.
- Pilot study: a small preliminary study used to decide whether a larger confirmatory study is worth running.
- Embodied learning: learning that relies on bodily sensation and physical experience, not only on seeing or reading. · level: intermediate

<details><summary>Original abstract</summary>

Acquiring high-performance driving skills at the limits of vehicle dynamics is difficult, as it requires precise coordination of control inputs and bodily perception of acceleration and load transfer, which is unavailable outside the actual environment. This study investigates whether autonomous driving (AD) systems can serve as embodied teaching agents by providing physically experienced demonstrations. We compare AD ride-along with video-based observation in a between-subject study (N = 8). Despite the small sample size, results from this pilot study show consistent trends that motivate a larger confirmation study: AD ride-along led to greater performance improvement, better short-term retention, and stronger transfer to a reversed track, along with increased utilization of speed and lateral acceleration. These findings suggest that embodied exposure enabled recalibration of perceived control limits, supporting the development of generalizable skills rather than memorization of the trajectory and control. This highlights the potential of AD systems as an expert demonstration for driving skill acquisition. These results are exploratory and should be interpreted as hypothesis-generating rather than confirmatory.

</details>

### [MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies](https://arxiv.org/abs/2612.14899)
*Yifan Liu, Fangyi Dai, Shiyuan Wang et al.* · `cs.RO` · arXiv:2612.14899v1 · relevance 0.16

- **In one sentence**: MT-RWM is a learned multi-terrain world model (a neural network that predicts how a quadruped robot's state changes) that, combined with PPO and teacher-student training, lets a proprioceptive locomotion policy be trained with about 4 million simulator interactions instead of 200 million.
- **In plain words**: Training a legged robot to walk usually requires huge numbers of trial runs in a physics simulator, which is slow and costly. This paper builds a learned model that predicts how a four-legged robot's body and feet will move on different kinds of ground, so the controller can practice against that model instead. The authors report that their model predicts more accurately than the baselines they tested, and a walking policy trained with it needed far fewer simulator runs and performed better on a real robot than a standard baseline trained with about 50 times more interactions.
- **Why it matters**: Cutting the simulation cost of training walking controllers could make learning faster and cheaper for legged robots that must handle varied terrain. The text reports real-robot results, but it is a single paper, and the comparison details (baselines, terrains, variance) are not given in this brief, so the broader significance is uncertain.
- **Background needed**: - Quadrupedal locomotion: legged robots with four legs that must walk and balance.
- Physics simulator: software that imitates physical motion, used to train robot controllers through many trial runs.
- World model: a learned model that predicts the next state of a system from its past states and actions.
- Proprioceptive policy: a controller that uses the robot's own internal sensors (joint angles, velocities) rather than cameras or depth maps.
- PPO (Proximal Policy Optimization): a standard reinforcement learning method for training controllers by trial and reward.
- Teacher-student framework: a method where a policy with privileged information (the "teacher") guides a simpler policy (the "student") that runs on real sensors.
- Transformer and variational autoencoder: neural network architectures; the autoencoder compresses terrain shape into a compact code.
- Foot contact and touchdown: the moment a foot hits the ground, which causes sudden changes in joint motion that are hard to predict. · level: research-level

<details><summary>Original abstract</summary>

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the Action-Query-Based Primary World Model (AQPWM), and the World Model Local Corrector (WMLC). AQPWM combines encoded terrain representation with recent state-action history through a causal Transformer encoder and an action-query decoder to predict the next robot state, foot contacts, and terrain latent. WMLC then corrects the initial predicted state to improve consistency with foot contact constraints. We further develop the training framework for proprioceptive locomotion policies by integrating MT-RWM, Proximal Policy Optimization (PPO), and the teacher-student framework. Results show that MT-RWM achieves the lowest prediction error among the evaluated baselines and substantially reduces the physics-simulator interactions required for policy training. In real-world experiments, the resulting policy, trained with only 4 million physics-simulator interactions, achieves better control performance than a PPO baseline trained with 200 million interactions.

</details>

## Security and cryptography

### [pqc-mlir: Performance-Portable Compilation of Post-Quantum Cryptography Across CPU Architectures](https://arxiv.org/abs/2612.14665)
*Hsuan-Yun Hung, Jenq-Kuen Lee, Jia-Hui Su* · `cs.PL` · arXiv:2612.14665v1 · relevance 0.16

- **In one sentence**: pqc-mlir is an MLIR-based compiler using four domain-specific dialects to generate optimized ML-KEM and ML-DSA (post-quantum cryptography) code for RISC-V, x86-64, and AArch64 from one algorithm description, with a shared vector lowering layer and reported benchmarks against liboqs 0.16.0.
- **In plain words**: Post-quantum cryptography is the family of encryption and signature schemes designed to resist future quantum computers, and its fastest versions usually have to be hand-tuned for each type of processor. This paper describes a compiler that writes those fast versions automatically for three processor families from a single description of the algorithms. On the authors' own tests, the generated code ran faster than the liboqs library's versions in every measured case, though the results come from a research prototype and not a production tool.
- **Why it matters**: Hand-tuning cryptographic code for every chip is slow and error-prone, so a compiler that gets portable speed would matter if it holds up. The paper explicitly excludes side-channel security and formal verification, so its output is not yet ready for real deployment; it is best read as evidence that compiler techniques can help with this problem.
- **Background needed**: - Post-quantum cryptography (PQC): cryptographic schemes meant to stay secure against quantum computers; ML-KEM (key exchange) and ML-DSA (digital signatures) are standardized examples.
- liboqs: an open-source library implementing PQC algorithms, used here as the baseline.
- MLIR: a compiler infrastructure from the LLVM project for building domain-specific compilers out of reusable "dialects" (layers of representation).
- Vectorization: running one instruction over several data values at once, using SIMD units such as AVX2, AVX-512, NEON, or RVV.
- Side-channel attack: extracting secrets by measuring timing, power, or similar physical effects; not addressed in this paper.
- Median execution time and geometric-mean speedup: standard ways of summarizing benchmark runtimes across many test cases. · level: research-level

<details><summary>Original abstract</summary>

Fast implementations of standardized post-quantum cryptography rely heavily on architecture-specific optimizations, making performance portability difficult to achieve. We present pqc-mlir, an MLIR-based compiler that generates high-performance implementations of ML-KEM and ML-DSA for RISC-V, x86-64, and AArch64 from a unified algorithmic description. Four domain-specific dialects preserve cryptographic semantics across algorithm expansion, module-lattice sampling, polynomial arithmetic, and SHA-3 computation. These abstractions enable both kernel-level and cross-kernel optimizations, including bound-aware modular arithmetic, vectorized rejection sampling, cost-driven Keccak batching, row-wise hashing, and sparse polynomial multiplication. A shared vector lowering framework targets RVV, AVX2, AVX-512, and NEON, complemented by target-specific configurations and generated Keccak assembly. Across 90 benchmark cases on five platform configurations, pqc-mlir achieves lower median execution times than liboqs 0.16.0 in all measured cases, with relative execution times ranging from 0.25 to 0.97 times the baseline. Compared with standalone builds of the native implementations bundled in liboqs 0.16.0, the generated code achieves lower median execution times in 86 of 90 cases. The proposed optimizations provide geometric-mean speedups of 2.0-4.9 times over scalar lowering with LLVM auto-vectorization enabled. Differential testing confirms output agreement with liboqs for all six parameter sets on the tested inputs. These results demonstrate the potential of domain-specific compilation to achieve performance portability for post-quantum cryptography. The current system is a performance-oriented research prototype; side-channel security and formal implementation assurance remain outside the scope of this work.

</details>

### [Post-quantum cryptography (PQC) in higher education: quantum security awareness, threat perception and anxiety among campus IT and cybersecurity leaders](https://arxiv.org/abs/2612.14013)
*Brady D. Lund, Andrew Holmes, Bryan Anderson et al.* · `cs.CY` · arXiv:2612.14013v1 · relevance 0.15

- **In one sentence**: A qualitative interview study (13 US higher-education IT and cybersecurity leaders, Summer 2026) with a descriptive state-anxiety measure, examining awareness of post-quantum cryptography and interpreting the results through institutional theory, technology adoption, and technology threat avoidance theory.
- **In plain words**: Future quantum computers could eventually break the encryption that protects much of today's digital data, and new replacement methods are being developed. This paper asks how campus IT and security leaders understand that risk and how they feel about it. Through interviews with 13 leaders, the authors found that their knowledge was thin, mostly picked up informally, and that their anxiety was low to moderate, with more uncertainty than fear.
- **Why it matters**: Universities hold large amounts of sensitive research and student data, so how their leaders perceive this threat may shape whether they prepare for it. The authors suggest the threat's invisibility may be a boundary condition for threat-avoidance theory, but with only 13 interviews this is a tentative idea rather than an established finding.
- **Background needed**: - Public-key cryptography: the math-based locks that secure web traffic, email and logins.
- Post-quantum cryptography (PQC): replacement encryption methods designed to resist attacks from future quantum computers.
- NIST standards and federal directives: US government standards bodies and mandates guiding the move to PQC.
- Thematic analysis: a method for finding recurring themes in interview transcripts.
- State-Trait Anxiety Inventory: a psychology questionnaire; the study used a shortened, adapted ten-item version of its state measure.
- Institutional theory, technology adoption, and threat avoidance: social-science frameworks for why organizations adopt or ignore technologies and how people respond to threats.
- Small qualitative sample: findings describe these 13 people and are not generalizable to all institutions. · level: research-level

<details><summary>Original abstract</summary>

This study examines post-quantum cryptography (PQC) awareness, threat perception and anxiety among higher education IT and cybersecurity leaders, whose understanding shapes institutional preparation for quantum cybersecurity risks. Semi-structured interviews with 13 leaders at US colleges and universities, conducted in Summer 2026, were analyzed using inductive thematic analysis. A ten-item state anxiety measure adapted from the State-Trait Anxiety Inventory was summarized descriptively. Knowledge of PQC was thin, and where leaders described how they learned about it, the sources were informal. While leaders did not deny the quantum threat to public-key cryptography, some questioned its relevance or urgency for their institutions. Anxiety was low to moderate (M = 1.97 on a four-point scale), with uncertainty outweighing fear. Awareness of National Institute of Standards and Technology standards and federal directives was limited and sometimes imprecise. Higher education needs trusted, neutral, plain-language quantum-safe guidance. Training should emphasize clear next steps rather than alarm. The study addresses a gap in empirical evidence on how higher education leaders understand and feel about PQC, interpreted through institutional theory, technology adoption research and technology threat avoidance theory. The findings suggest a possible boundary condition for that theory when threats are invisible and may never produce an observable incident.

</details>

## Algorithms and complexity

### [The Computational Complexity of Binary Phase-Mask Design](https://arxiv.org/abs/2612.13744)
*Bhilahari Jeevanesan, Peter Jung* · `cs.CC` · arXiv:2612.13744v1 · relevance 0.19

- **In one sentence**: The paper shows that the combinatorial optimization problem arising in binary phase-mask design is NP-hard, via a polynomial-time reduction from the CLIQUE decision problem.
- **In plain words**: This paper looks at a design task where you must choose a pattern of two-valued settings (like plus or minus signs) for a mask that shapes light. The authors show that finding the best such pattern is computationally hard in general, even though the problem looks simple. They prove this by showing that a known hard problem about finding groups of mutually connected nodes in a network can be converted into it.
- **Why it matters**: The result tells designers that they should not expect a fast exact algorithm for the general case and may need approximations or special-case methods. The text does not say which optical applications are affected or how large the practical impact is.
- **Background needed**: - Combinatorial optimization: choosing the best option from a huge set of discrete choices.
- Phase mask: an optical element that shifts the phase of light passing through it; a binary version uses only two phase values.
- NP-hard: at least as hard as the hardest problems whose solutions can be checked quickly but not, as far as is known, found quickly; no efficient exact method is expected.
- CLIQUE: given a network and a number k, decide whether k nodes all connect to each other; a classic NP-complete problem.
- Reduction: a way of translating one problem into another so that solving the second solves the first, used to prove hardness. · level: research-level

<details><summary>Original abstract</summary>

We study the combinatorial optimization problem that appears in the design of binary phase masks. We prove by reduction from the CLIQUE decision problem on graphs that despite its apparent simplicity and structure, the optimization problem is NP-hard.

</details>

### [Unconditional quantum advantage at the Razborov-Smolensky frontier](https://arxiv.org/abs/2612.15452)
*Libor Caha, Xavier Coiteux-Roy* · `quant-ph` · arXiv:2612.15452v1 · relevance 0.15

- **In one sentence**: The paper extends unconditional quantum advantage for constant-depth circuits from AC^0 to AC^0[p] (classical circuits with mod-p gates), proving a relation-problem separation via Razborov-Smolensky and a separation between AC^0[2] and noisy 2D-local QNC^0 circuits.
- **In plain words**: The paper studies whether very shallow quantum circuits can solve certain search-style puzzles that shallow classical circuits provably cannot. Earlier results showed this for classical circuits built from AND, OR and NOT gates; this work extends the gap to classical circuits that also have "count modulo p" gates. The authors say the classical hardness comes from a known 1987-era lower bound on how well such circuits can compute a mod-6 function.
- **Why it matters**: It moves the best known provable quantum-versus-classical gap for shallow circuits to a stronger classical model, which is a concrete result in complexity theory. The text notes that pushing the gap to even slightly stronger classical models such as AC^0[6] would need new lower-bound techniques, so the scope is limited.
- **Background needed**: - Circuit complexity: a circuit is a network of logic gates; "constant depth" means the number of layers does not grow with input size.
- AC^0: constant-depth classical circuits with unbounded AND, OR and NOT gates.
- AC^0[p]: AC^0 plus gates that test whether a count of inputs is divisible by a prime p.
- QNC^0: constant-depth quantum circuits with small local gates.
- Relation problem: a task where many outputs are valid answers, and a candidate answer can be checked efficiently.
- Razborov-Smolensky lower bound: a classical result showing AC^0[p] circuits cannot approximate the MOD_6 function well.
- Switching lemmas and random restrictions: standard proof tools used in earlier classical lower bounds. · level: research-level

<details><summary>Original abstract</summary>

Constant-depth quantum circuits can solve relation problems that their classical counterparts provably cannot solve. Until now, the strongest complexity-theoretic separation for $QNC^0$-circuits was against $AC^0$, the class of constant-depth, polynomial-size classical circuits composed of unbounded fan-in AND and OR gates, as well as NOT gates. The classical lower bounds in all demonstrations of that separation rely on random restrictions and switching lemmas. Here we extend these separations to $AC^0[p]$, the class obtained by augmenting $AC^0$ with unbounded fan-in $MOD_p$ gates. In a first result, we give, for each prime $p$, a relation problem that $QNC^0$-circuits over a fixed finite gate set can solve with probability at least 99/100, but that cannot be solved by $AC^0[p]$-circuits with probability at least 2/3. The validity of a proposed solution can nevertheless be checked in $AC^0[p]$. The classical hardness is proven by deriving a contradiction with the fundamental lower bound by Razborov-Smolensky that $MOD_6$ cannot be approximated by $AC^0[p]$-circuits for any prime $p$. In a second result, we apply the polynomial-approximation method behind this lower bound. Using known fault-tolerant techniques, this yields a separation between $AC^0[2]$ and noisy 2D-local $QNC^0$-circuits. Since no lower bounds comparable to those of Razborov-Smolensky are known for even slightly stronger models such as $AC^0[6]$, extending this unconditional quantum advantage to such models will require a breakthrough in classical circuit complexity.

</details>

## Programming languages and formal methods

### [From Software Engineer to Vibe Coder: How LLMs are Redefining Computer Programming](https://arxiv.org/abs/2612.14747)
*Tailia Malloy, Tegawend\'e F. Bissyand\'e* · `cs.SE` · arXiv:2612.14747v1 · relevance 0.15

- **In one sentence**: A perspective article arguing that multi-modal LLM coding agents differ in kind from earlier programming tools, and proposing a Cognitive Software Engineering (CogSE) research agenda grounded in cognitive science.
- **In plain words**: The article looks at how AI systems that write code, including the informal practice called "vibe coding" (describing what you want in plain language and accepting whatever the AI produces), are changing what it means to be a programmer. It argues that these tools are a different kind of change from past shifts, such as moving from machine code to high-level languages, which altered the skills valued but kept a human as the author of the program. The authors propose a framework, CogSE, for studying these tools using ideas from cognitive science, and they list concerns about security, maintainability and accountability.
- **Why it matters**: Software engineering education and team organization rest on an older idea of what a programmer does, so a claim that this idea is changing matters for how people are trained and how work is structured. The text is a perspective piece and presents a proposed agenda rather than tested results, so its framework's value is still to be shown.
- **Background needed**: - Programming means writing instructions a computer can run; high-level languages are easier for people to read than machine code.
- Large language models (LLMs) are AI systems trained on text that can generate code from natural-language prompts.
- "Multi-modal" means the model handles more than one input type, such as text and images.
- "Coding agents" are AI tools that act on a codebase with some autonomy, not just suggest single lines.
- "Vibe coding" is a loose term for building software by prompting an AI and relying on outputs without fully inspecting them.
- Cognitive science studies how people reason, understand and predict; the paper uses this to model how programmers and AI work.
- Maintainability means how easily software can be changed later; accountability means who is responsible when it fails. · level: intermediate

<details><summary>Original abstract</summary>

This perspective article reframes computer programming in response to multi-modal large language model (MLLM) coding agents. Past definitions of the programmer emphasized analytical reasoning, pattern recognition, and logical understanding, and these definitions shaped how software engineers are educated and how teams organize their work. Earlier shifts in software engineering, such as the move from machine code to high-level languages, changed which skills were valued, but they did not displace the human author of the program. We argue that MLLM coding agents are different in kind, not only in degree, and that the rise of vibe coding makes this difference clearly visible. Vibe coding has introduced new concerns about security, maintainability, and accountability. We propose the Cognitive Software Engineering (CogSE) framework that provides a novel research agenda by grounding AI coding tools in cognitive science. The concrete contributions of this article are an analysis of the dimensions along which MLLM coding agents differ in kind from earlier tools, and the CogSE framework itself, which operationalizes reasoning understanding prediction through instance-based cognitive modeling. The article is intended for researchers and practitioners working in software engineering education, automated program generation, and human-AI interaction.

</details>

### [Correcting Misconceptions About Quantum-Controlled Measurement](https://arxiv.org/abs/2612.14581)
*Ulrik de Muelenaere, Amr Sabry, Peter M. Kogge* · `cs.PL` · arXiv:2612.14581v1 · relevance 0.14

- **In one sentence**: The paper shows that a recent operational semantics for quantum-controlled measurement generalizes earlier denotational semantics (Bădescu–Panangaden and Ying) under a specific parameter choice, and that the idempotent law "if q then S else S ≡ S" fails for quantum-controlled measurement, contrary to published claims.
- **In plain words**: Quantum programming languages sometimes need an "if" statement whose condition is a quantum bit, so that both branches run in superposition. This paper looks at how such a construct behaves when the branches include measurements, which is harder to define than for ordinary reversible operations. The authors show that one recent formal definition covers earlier ones as a special case, and that a familiar rule from classical programming, that an if-statement whose two branches are identical can be dropped, does not hold here.
- **Why it matters**: Getting the meaning of program constructs right matters for verifying quantum programs, and the paper corrects a published result that many could rely on. Its practical impact depends on how widely these semantics are adopted, which the text does not address.
- **Background needed**: - Quantum bit (qubit): a system that can be in a superposition of 0 and 1.
- Superposition: running several possibilities at once, weighted by amplitudes.
- Measurement: reading a qubit, which yields a random outcome and disturbs the state.
- Denotational semantics: defining a program's meaning as a mathematical object.
- Operational semantics: defining meaning by describing step-by-step execution.
- Kraus decomposition: a standard way to describe a quantum operation that includes measurement effects.
- Idempotent law: a rule that doing something twice (here, choosing between identical branches) equals doing it once. · level: research-level

<details><summary>Original abstract</summary>

In a high-level quantum programming language, it is convenient to expose an if or case statement controlled on quantum data, so that the branches are executed in coherent superposition. The semantics for such a construct are relatively well understood when restricted to unitary branches, but its interaction with measurement introduces significant challenges. B\u{a}descu and Panangaden proposed a denotational semantics for quantum-controlled measurement based on Kraus decompositions, and Ying gave an equivalent formulation. Barsse et al. gave a denotational semantics based on coherent quantum operations, as well as an operational semantics. We show that this operational semantics is a generalization of the previous work, as a specific choice of parameters recovers the earlier semantics. Regardless of the semantics chosen, we investigate how quantum-controlled measurement violates classical intuitions. In particular, the idempotent law, that "if q then S else S" is equivalent to "S", does not hold in general, contrary to published results.

</details>

## Systems and networking

### [Verifying Distributed Systems with Self-Checking Workloads](https://arxiv.org/abs/2612.15270)
*Upamanyu Sharma, Joseph Tassarotti, M. Frans Kaashoek et al.* · `cs.DC` · arXiv:2612.15270v1 · relevance 0.18

- **In one sentence**: The paper proposes self-checking workloads, executable end-to-end test programs whose never-failing runs are proven correct via AI-agent-built machine-checked proofs, and applies this (Holt framework) to nine Go distributed systems.
- **In plain words**: Distributed systems, such as databases and coordination services that run across many machines, are hard to get fully right because of crashes, network failures, and many operations happening at once. This paper describes a way to state correctness goals as ordinary test-like programs that send client requests and check the results, and then uses AI agents to produce machine-checked mathematical proofs that these programs never fail. The authors report applying this to nine open-source production and research systems, including a linearizability check of etcd's Raft library.
- **Why it matters**: Writing the top-level correctness statement is often the hard part of formal verification, and this work suggests that tests people already understand can serve that role. The authors say that some of the code changes needed for the proofs were adopted by the system developers, which is a concrete practical signal, though the text does not describe how broadly the approach would scale to other systems.
- **Background needed**: - Distributed system: software running on several machines that must agree on shared data.
- Linearizability: a correctness rule saying each operation appears to take effect at one instant, in an order consistent with real time.
- Raft: a widely used consensus algorithm that keeps replicas of data in agreement; etcd is a key-value store built on it.
- Formal verification: using mathematical proof, checked by a computer, to show a program meets its specification for all possible executions.
- Self-checking workload: a test-style program that issues operations and asserts properties on the outcomes.
- Machine-checked proof: a proof whose every step is verified by a proof assistant rather than by a human reader. · level: research-level

<details><summary>Original abstract</summary>

Formal verification can establish the correctness of a distributed system across all executions, including concurrency, crashes, and network failures. While modern LLMs can write formal proofs with little human effort, formulating the right top-level theorems for complex systems remains challenging. We propose formulating correctness theorems for distributed systems using self-checking workloads (SCWs): executable programs that drive a system with client operations and assert end-to-end correctness properties, such as linearizability, on the results. Unlike traditional formal specifications, SCWs are as easy to write and understand as end-to-end tests, yet proving that an SCW never fails guarantees correctness across all concurrent interleavings, crashes, and network failures. Holt is our framework for using AI agents to automatically construct machine-checked proofs of SCW safety for Go distributed systems. Using Holt, we verified correctness properties for nine open-source production and research systems, including linearizability of etcd's production Raft library. Proving these theorems required several code changes to the systems, some of which have since been adopted by their developers.

</details>

### [Lauberhorn: Bypassing kernel bypass for flexible, ultra-low-overhead RPC](https://arxiv.org/abs/2612.14617)
*Pengcheng Xu, Sven Glinz, Jasmin Schult et al.* · `cs.OS` · arXiv:2612.14617v1 · relevance 0.09

- **In one sentence**: Lauberhorn is a cache-coherent smartNIC, tightly integrated with the OS scheduler, that aims to cut RPC dispatch overhead while letting cores be reassigned between services at request granularity, prototyped on a CPU-FPGA research platform.
- **In plain words**: Computers that answer requests from other services spend a lot of effort on overhead: moving data between the network card and the processor, deciding which worker handles a request, and switching between tasks. This paper proposes a network card that works closely with the operating system's scheduler so that much of that overhead is removed, while still letting busy and idle workers share the machine. According to the authors, a prototype shows about half the latency of kernel-bypass networking for small requests, and core reassignment more than twice as fast as the state-of-the-art system Caladan.
- **Why it matters**: Small remote requests dominate large data centers, so shaving overhead from each one could save latency and energy at scale. The approach is a different path from kernel bypass, which trades away flexibility for speed; it is unclear from the text how well these prototype results carry over to production hardware or workloads.
- **Background needed**: - RPC (remote procedure call): one program asking another program on a networked machine to run a function and return the result; the basis of microservices.
- Kernel bypass: letting applications talk to the network card directly, skipping the operating system, for speed.
- Core pinning: fixing a program to a specific CPU core, which avoids switching costs but makes sharing machines harder.
- smartNIC: a network card with its own processor that can run logic such as scheduling or packet handling.
- Cache-coherent link: a connection where the card and the CPU share a consistent view of memory, so data need not be copied explicitly.
- OS scheduler: the part of the operating system that decides which task runs on which core and when.
- Tail latency: the slowest requests (for example the 99th percentile), which matter a lot for user-facing services. · level: research-level

<details><summary>Original abstract</summary>

Remote procedure call (RPC) is the backbone of microservices and serverless computing. RPC systems suffer numerous CPU overheads, the data center tax, in addition to executing the desired remote function: CPU-NIC DMA costs, RPC dispatch, marshalling, and scheduler costs due to the need to colocate services. These overheads add latency, cost energy, and limit efficiency in hyperscale data centers, and disproportionately impact small requests -- the common case at hyperscale. In response, production systems use kernel-bypass networking and core pinning to avoid context-switch costs, trading flexibility and co-location for performance. Recent research tries to restore scheduling flexibility to these systems by dedicating CPU cores that re-balance core assignments based on queue observations. We take a radically different approach to low-latency networking with Lauberhorn, a cache-coherent smartNIC deeply integrated with the OS scheduler. Lauberhorn can reduce RPC dispatch to 3 CPU instructions through handler trampolines. Above this low-latency basis, Lauberhorn efficiently co-locates latency-sensitive applications, reassigning worker cores cooperatively according to OS-loaded NIC-side scheduling policies without requiring a dedicated CPU scheduling core. We prototype Lauberhorn on a cache-coherent CPU-FPGA research platform. For small requests, Lauberhorn shows half the latency of kernel-bypass networking yet allows scheduling at request granularity. Lauberhorn can also reassign cores on demand more than twice as fast as state-of-the-art systems like Caladan. Lauberhorn outperforms microsecond-level task schedulers both at median and tail for small requests while maintaining high flexibility, supporting complex RPC and non-RPC applications with specialized scheduling policies.

</details>

## Human-computer interaction

### [Critical Success Factors in Generative AI Implementation in Education: A Multi-Vendor Case Study Analysis](https://arxiv.org/abs/2612.14118)
*Anagi Gamachchi (Deakin Business School Deakin University, Melbourne, Australia) et al.* · `cs.CY` · arXiv:2612.14118v1 · relevance 0.08

- **In one sentence**: A qualitative multi-vendor case study of 78 published educational generative AI implementations from OpenAI, Anthropic, Microsoft and Google Cloud, coding them against 18 literature-derived critical success factors and proposing three education-specific candidate factors and a three-layer architecture.
- **In plain words**: Schools and universities are adopting generative AI tools quickly, but there is no shared picture of what makes these rollouts work well. This paper reviewed 78 customer success stories that four AI companies published about education projects and sorted them by the conditions that seemed to matter. The authors report that measuring impact, designing for users, and customising the tools were the most often shown, while responsible-use practices were less often described.
- **Why it matters**: It offers a structured checklist for institutions, vendors and policymakers planning AI rollouts in education. Because the evidence comes from vendor-published case studies, which tend to highlight successes, the findings may reflect what companies choose to report rather than verified outcomes; the text does not say how independent the evidence is.
- **Background needed**: - Critical success factors (CSFs): the conditions that tend to make a project succeed, here drawn from prior literature and then checked against cases.
- Qualitative coding: reading texts and tagging passages with categories; "deductive" means starting from existing categories, "inductive" means letting new ones emerge from the material.
- Sensitivity analysis: rerunning the analysis with different thresholds or subsets to see whether conclusions hold.
- Vendor case studies: marketing-style reports from technology companies describing customer deployments.
- Generative AI: systems such as chatbots that produce text, images or code from prompts. · level: intermediate

<details><summary>Original abstract</summary>

Generative artificial intelligence (GenAI) is being implemented rapidly across education, yet the conditions supporting successful, responsible, and sustainable implementation remain fragmented. This study examines critical success factors (CSFs) in 78 educational GenAI implementation cases published by OpenAI, Anthropic, Microsoft, and Google Cloud. Using hybrid deductive-inductive qualitative coding, we evaluated 18 literature-derived CSFs and identified additional education-specific conditions. Impact Evaluation, User-Centric Design, and Customisation were the most frequently evidenced established factors. Three candidate education-specific CSFs were identified: Pedagogical Alignment, Change Management and AI Readiness, and Accessible and Equitable Deployment. Sensitivity analyses showed that the leading patterns remained broadly stable across evidence thresholds and vendor compositions, although responsible implementation factors were less consistently disclosed. The study integrates the 21 CSFs into a three-layer architecture comprising Educational Value and Fit, Operational Embedding and Capability, and Responsible and Adaptive Sustainment, providing guidance for institutions, vendors, and policymakers.

</details>

### [AsymmAR: Effects of Asymmetric Augmented Reality Access in Co-located Collaboration](https://arxiv.org/abs/2612.14541)
*Michael Anderson, Rajas Kejriwal, Nelusa Pathmanathan et al.* · `cs.HC` · arXiv:2612.14541v1 · relevance 0.08

- **In one sentence**: A 24-participant user study in which pairs solved tangram puzzles, with one or both partners either using a HoloLens 2 AR outline or a paper poster, examines how asymmetric AR access affects speed, communication, gaze, and engagement in co-located collaboration.
- **In plain words**: This paper looks at what happens when only one person in a pair can see digital overlays through augmented reality (AR) glasses while working on a shared task. Twenty-four people worked in pairs to assemble tangram puzzles, using either an AR outline shown on a see-through headset or a plain outline printed on a wall poster. The authors compared cases where both partners had the same access with cases where only one partner had AR.
- **Why it matters**: The text reports that AR sped up puzzle assembly even when only one partner had access, but that access to AR overlays also changed how people talked, looked at each other and the task, and how engaged they were. This suggests that uneven access to shared information can create coordination problems that matter for real teamwork with AR tools, though the text alone does not show how far the findings extend beyond puzzles.
- **Background needed**: - Augmented reality (AR): digital images or information overlaid on the real world, here viewed through a see-through headset.
- Optical see-through display: a headset where the user sees the real room directly, with digital content projected over it.
- Co-located collaboration: people working together in the same physical space, face to face.
- Asymmetric vs. symmetric collaboration: in asymmetric setups, partners have different access to tools or information; in symmetric setups, they have the same access.
- Tangram: a traditional Chinese puzzle of flat geometric pieces that must be arranged into a target shape.
- Gaze behavior: where people look during a task, used as a signal of attention and coordination. · level: intermediate

<details><summary>Original abstract</summary>

Collaboration is a key application of augmented reality (AR) systems and has been extensively explored for both remote and co-located contexts. Especially in co-located collaboration, embedding information into the environment through AR can improve communication and efficiency. These benefits have been found in symmetric scenarios where everyone had access to AR. Asymmetric collaboration, where the access to AR content is limited, presents unique challenges arising from unequal access to information not present in symmetric scenarios. Nonetheless, this situation remains underexplored, and the impact of AR on communication, role definitions, and teamwork is unclear. To understand the effects of asymmetrical access to AR content, we conducted a user study with 24 participants solving tangram puzzles in pairs. Participants had to solve the task either with access to an AR outline of the puzzle shown on an optical see-through display (HoloLens 2) or only the outline on a poster on the wall. Participants solved the task in a symmetrical condition (both having no access to AR or both having access to AR) or an asymmetrical condition (only 1 partner having access to AR). Our findings show that AR always improved how fast participants assembled the puzzle, even in asymmetrical conditions. Additionally, access to AR overlays significantly affected communication, gaze behavior, and engagement of the participants, highlighting challenges that must be overcome to support smooth collaborations in asymmetric constellations.

</details>

## Information theory

### [Efficient Mismatch-Tolerant Coding for Model-Driven Compression](https://arxiv.org/abs/2612.14170)
*Aviv Adler, Jennifer Tang* · `cs.IT` · arXiv:2612.14170v1 · relevance 0.14

- **In one sentence**: The paper generalizes PMATIC, a mismatch-robust interval coding framework, so that tighter theoretical bounds can guide design and parameter choice for model-driven compression that tolerates small prediction differences between encoder and decoder.
- **In plain words**: Compression programs that use a learned predictor, such as a large language model, can fail to decompress if the encoder and decoder machines compute slightly different predictions. This paper builds on an earlier method, PMATIC, that is designed to keep working when such small differences occur. The authors describe a more general version that can use tighter theory and more flexible parameter tuning, and they report that it improves compression efficiency and robustness.
- **Why it matters**: Using modern predictive models for compression only works reliably if both sides agree exactly, so tolerating small mismatches matters for practical deployment. The text does not give the size of the gains or the experimental setup, so the scale of the improvement cannot be judged from this excerpt alone.
- **Background needed**: - Lossless compression: shrinking data so it can be restored exactly.
- Predictive coding: a model guesses the next symbol, and a coder spends fewer bits on likely symbols.
- Arithmetic/interval coding: encodes a message as a sub-range of numbers, with sub-range sizes set by the predicted probabilities.
- Model non-determinism: the same model can give slightly different probabilities on different hardware, which can break decoding.
- PMATIC: the prior framework (Adler & Tang, 2026) that handles bounded prediction mismatch. · level: research-level

<details><summary>Original abstract</summary>

A central insight in lossless data compression is the close connection between probabilistic next- symbol prediction and efficient sequence com- pression, whereby predictive models can be com- bined with classical coding techniques to achieve strong compression performance. Applying this approach with powerful modern learned mod- els, such as LLMs, has been shown to achieve markedly better compression than traditional techniques across a wide range of domains. However, significant practical challenges remain, including model non-determinism, in which a model produces different predictions on differ- ent machines despite identical parameters and in- puts; such mismatches between the encoder and decoder can lead to complete decoding failure. Probability Matching Interval Coding (PMATIC) was recently introduced as a drop-in framework for mismatch-robust coding and shown to enable reliable compression and decompression in the presence of bounded prediction mismatch (Adler & Tang, 2026). In this work, we present a gen- eralization of PMATIC that allows the incorpo- ration of tight theoretical results into the design and more flexible parameter optimization, result- ing in substantial improvements in compression efficiency and robustness.

</details>

### [Optimal compression for remote qubit gates](https://arxiv.org/abs/2612.14552)
*Yuxiang Yang, Jinzhao Wang* · `quant-ph` · arXiv:2612.14552v1 · relevance 0.12

- **In one sentence**: The paper determines the optimal leading-order communication cost (3 log2 n qubits with interleaved communication, 7/2 log2 n without) for remotely implementing n parallel black-box queries to an unknown qubit gate U, a task called remote qubit gate compression.
- **In plain words**: Two labs are involved: Alice has an unknown quantum operation she wants applied, and Bob owns a device that performs that operation and can use it only as a black box. The paper asks how few quantum bits must be sent between them for Bob to run n uses of the device on Alice's behalf. The stated result is that the optimal cost grows like 3 log2 n qubits if the labs may talk between uses, and (7/2) log2 n qubits if they may not.
- **Why it matters**: It gives exact leading-order costs for a basic communication task in quantum computing and sensing, so it sets a benchmark for how efficiently remote quantum devices can be shared. The text does not say what practical systems it would affect, so its wider significance is uncertain.
- **Background needed**: - Qubit: the quantum analogue of a bit; the basic unit of quantum information.
- Quantum gate: a quantum operation (a unitary U) applied to qubits.
- Black-box query: using a device that performs U without seeing how U is built.
- Communication cost: the number of qubits sent between the two parties.
- Leading-order cost: the dominant term as n grows large, here proportional to log2 n, ignoring smaller terms.
- Information theory: the mathematical study of how much information can be stored, sent, and processed. · level: research-level

<details><summary>Original abstract</summary>

In quantum sensing or computing, it is a fundamental task for Alice, who holds an unknown input, to request the action of a quantum device from a remote party, Bob, with the goal of minimizing the total communication cost. We consider the task of remote qubit gate compression, where Alice's request is $n$ parallel queries of the device, which implements the same unknown qubit gate $U$ in each query, and Bob makes exactly $n$ black-box queries to $U$. We show that the optimal leading-order cost is $3\log_2 n$ qubits when the laboratories can communicate in between queries and $(7/2)\log_2 n$ otherwise.

</details>

## High-energy theory and gravity

### [Three-dimensional self-avoiding walks, restriction and conformal field theory](https://arxiv.org/abs/2612.14802)
*Denis Bernard* · `cond-mat.stat-mech` · arXiv:2612.14802v1 · relevance 0.14

- **In one sentence**: The paper uses the restriction property of self-avoiding walks in three dimensions to derive a conjectured boundary operator-product constraint involving the stress tensor, and tests the resulting angular exponent of 3 with cubic-lattice Monte Carlo simulations.
- **In plain words**: The paper studies random paths that never cross themselves, a standard model of long polymer chains. The authors observe that forcing such a path to avoid a region is the same as deleting that region from the space, and they turn this into a statement about the field theory describing the model. For a path in a ball, they predict how likely it is to pass near a small ball at the centre, depending on the angle to its endpoint, and computer simulations on a cubic lattice give an angular exponent of 3.00 ± 0.01 that agrees well with the prediction.
- **Why it matters**: It links an exact-looking geometric property of polymers to conformal field theory, a framework that also describes critical phenomena in physics. The result is a conjecture supported by simulations rather than a proof, so its broader reach is not yet established.
- **Background needed**: - Self-avoiding walk: a random path on a lattice that never revisits a site; a simple model of polymer chains.
- Restriction property: conditioning a walk to avoid a set is equivalent to removing that set from the domain.
- Conformal field theory: a quantum field theory with symmetry under local angle-preserving rescalings, used in critical systems.
- Operator product expansion (OPE): a way of writing the product of two field operators as a sum of simpler operators, here applied near a boundary.
- Stress tensor: the field associated with energy and momentum flow; here it is the leading field in the boundary expansion.
- Monte Carlo simulation: estimating probabilities by generating many random samples on a computer.
- Critical exponent: a power-law exponent describing how a quantity scales near a special point. · level: research-level

<details><summary>Original abstract</summary>

The restriction property of self-avoiding walks (SAW) --- conditioning a walk to avoid a subset of its domain is equivalent to removing that subset --- holds in any dimension. We translate it into field theory and show how it constrains operator product expansions (OPE): conditioning the walk to visit infinitesimal boundary regions is implemented by the stress tensor, which therefore appears as the leading non-trivial field in boundary OPEs. In three dimensions this leads us to conjecture that the probability that a chordal SAW in the unit ball, from the north pole to a boundary point at polar angle $\theta$, visits a small ball at the centre behaves as $|\sin(\theta/2)|^3$. Monte Carlo simulations on the cubic lattice give the angular exponent $3.00\pm0.01$ and show good agreement with the conjectured $\theta$-dependence. Moving the small ball away from the centre provides a test of conformal invariance, and the simulations support the conformally covariant extension of the prediction.

</details>

### [Black Hole Optical Expansion Induced by Nonmetricity in Mimetic Eddington-Inspired Born-Infeld Gravity](https://arxiv.org/abs/2612.14502)
*Zi-Chao Lin, Hao Yu, Jin Li* · `gr-qc` · arXiv:2612.14502v1 · relevance 0.14

- **In one sentence**: The paper argues that mimetic Eddington-inspired Born-Infeld gravity allows a nonmetricity-driven enlargement of the shadow and photon ring around neutral vacuum black holes, which standard EiBI gravity does not, and forecasts observational sensitivity using supermassive black hole candidates.
- **In plain words**: This paper looks at a modified theory of gravity and asks whether it could leave a visible mark on the dark outline (the "shadow") that a black hole casts on the light around it. In standard versions of the theory, the effect needs matter nearby and so vanishes for an empty, electrically neutral black hole. The authors report that a mimetic variant of the theory keeps the effect alive in empty space, so the shadow and the orbits of light and matter move outward slightly.
- **Why it matters**: Black hole shadows are now being imaged by telescope networks, so any theory that predicts a measurable shift in them is worth testing against data. The text itself concludes, however, that the predicted effect is probably too small to see with current or planned instruments, since the bound it reaches is many orders of magnitude below collider limits. Its connection to real observations is therefore mainly a limit on the theory rather than a detection.
- **Background needed**: - General relativity describes gravity as the curvature of spacetime; black holes are regions where light cannot escape.
- The black hole "shadow" is the dark disk seen against glowing gas, set by the light ring (unstable circular photon orbit).
- The innermost stable circular orbit (ISCO) is the closest orbit where matter can circle stably before falling in.
- Eddington-inspired Born-Infeld (EiBI) gravity is an alternative theory that modifies gravity at high curvature and uses a second, independent connection that can differ from the metric; "nonmetricity" measures this difference.
- Mimetic gravity is a variant that adds a constraint so that a scalar field plays a role in the geometry, which the authors use to obtain a nontrivial structure in vacuum.
- Born-Infeld parameter (M_BI) sets the scale of the correction; the bound quoted is in TeV, a particle-physics energy unit.
- EHT, ngEHT and BHEX are Earth- or space-based very-long-baseline interferometry projects that image black hole shadows. · level: research-level

<details><summary>Original abstract</summary>

In Eddington-inspired Born-Infeld (EiBI) gravity, the expansion of the black hole shadow serves as an observational signature of nonmetricity. In the standard EiBI formulation, however, this effect requires external matter sources, vanishing for astrophysically realistic neutral vacuum black holes. Here, we show that mimetic EiBI gravity sustains a nontrivial affine structure in vacuum, enabling the nonmetricity-induced expansion around neutral black holes. Within the low-curvature approximation, the leading Born-Infeld corrections was found. We demonstrate that the coupling between matter fields and the affine connection modifies particle trajectories, resulting in an outward displacement of the circular orbits and an overall expansion of the optical appearance. Numerical ray-tracing with thin-disk emission models reveals that this coupling shifts both the light ring and the innermost stable circular orbit outward, producing an overall enlargement of the shadow that persists across different disk cutoffs. Using 12 supermassive black hole candidates, we forecast the sensitivity limits for the EHT, ngEHT, and BHEX, yielding a detectable upper bound of $M_{\text{BI}}^{~}\lesssim10^{-30}_{~}\,\text{TeV}$. This threshold lies roughly 12 orders of magnitude below collider constraints, indicating that the effect is unlikely to be resolved by the horizon-scale observations within the present parameter space.

</details>

## Statistical physics

### [Scaling properties of measurement-induced phase transitions in one-dimensional free Majorana systems](https://arxiv.org/abs/2612.13997)
*Bo Fan, Igor Poboiko, Alexander D. Mirlin* · `quant-ph` · arXiv:2612.13997v1 · relevance 0.17

- **In one sentence**: Numerical study of measurement-induced phase transitions in a monitored one-dimensional Majorana chain, comparing critical exponents and fluctuation spectra to nonlinear sigma model predictions and to 2D Anderson and quantum-Hall transitions.
- **In plain words**: The paper looks at a quantum system of linked fermion-like sites that is repeatedly measured while it evolves, and asks when its entanglement changes character as measurements become stronger relative to the coupling between sites. The authors simulate chains up to 2048 sites and find that the transitions have critical exponents larger than those of known 2D disordered-system transitions, which they read as a different universality class. They also study how mutual information between two separate pieces of the chain fluctuates at these transitions.
- **Why it matters**: Measurement-induced transitions are an active topic in quantum information, and the paper ties them to established mappings from condensed-matter theory, which may help classify them. The text reports the numerical agreement with theory but gives no independent assessment of how general the results are, so the broader significance remains open.
- **Background needed**: - Entanglement entropy: a measure of how strongly parts of a quantum system are correlated; it grows with size in some phases and stays roughly constant (area law) in others.
- Measurement-induced phase transition: a change in behavior of a quantum system as the rate of measurements on it increases.
- Majorana fermions: particle-like excitations whose description reduces to a simpler real-valued form; the chain here is a model built from them.
- Symmetry classes (D, DIII): labels from random-matrix theory that sort systems by their symmetries and topology.
- Nonlinear sigma model: a field theory used to describe scaling behavior near transitions.
- Critical exponent nu: describes how the correlation length diverges near the transition.
- Anderson transition: a disorder-driven change from conducting to insulating behavior, here used as a comparison point.
- Multifractal spectrum, universal conductance fluctuations, KPZ scaling: statistical signatures of fluctuations used to characterize the phases. · level: research-level

<details><summary>Original abstract</summary>

We explore the measurement-induced phase transitions (MIPTs) in a Majorana-chain model involving unitary evolution with a nearest-neighbor coupling $J$ and monitoring implemented via a quantum state diffusion protocol. The numerically obtained phase diagram and scaling of observables are consistent with analytical predictions using the mapping to the nonlinear sigma model (NLSM) theory. For $J\ne 0$, the problem belongs to symmetry class DIII and exhibits ``metal-insulator'' transitions between a phase with the half-chain entanglement entropy growing as $\ln^2 L$ (where $L$ is the chain length), and two topologically distinct area-law phases. In the measurement-only limit ($J=0$), the model is in symmetry class D, and there is a direct transition between the topologically distinct localized phases. This transition bears similarity with the conventional (class-A) quantum-Hall transition in two-dimensional (2D) disordered systems. Performing numerical simulations for system lengths up to $L=2048$, we determine scaling properties at these MIPTs, including the critical exponents $\nu$ of the correlation (localization) length and the multifractal spectra characterizing fluctuations of the two-point correlation function. We find $\nu \simeq 1.80$ for the quantum-Hall-like transition in class D and $\nu \simeq 2.4$ for the MIPT in class DIII. They are substantially larger than corresponding 2D Anderson-transition exponents, which demonstrates a difference in universality classes, with an increase in $\nu$ from the $R\to 0$ replica limit for Anderson transitions to the $R\to 1$ replica limit for MIPTs. Further, we study fluctuations of the mutual information of two disjoint subsystems, which exhibit scale invariance at MIPTs, scaling related to Kardar-Parisi-Zhang physics in the localized phases, and behavior akin to universal conductance fluctuations in the delocalized phase.

</details>

### [Distinguishability Geometry of Phase Transitions: A Structural Theory from First Principles](https://arxiv.org/abs/2612.13704)
*A. M. Tishin* · `cond-mat.stat-mech` · arXiv:2612.13704v1 · relevance 0.16

- **In one sentence**: The paper proposes a "Distinguishability Geometry" framework that defines phases as connected components of an accessibility structure among neighbouring states and transitions as discontinuous changes in its structural invariants, and reports a first experimental test on paraffin freezing with three sensor types.
- **In plain words**: The paper asks how to define a phase transition, such as water freezing into ice, without assuming in advance which quantity (the "order parameter") changes. It proposes a geometric definition based on which states can be told apart by admissible procedures, and it reports a first test: paraffin was cooled and melted nine times while three sets of resistive sensors recorded it. The sensors gave the same crystallization durations but consistently different boundary temperatures, in the same order each cycle.
- **Background needed**: - Phase transition: a sudden change in a material's state, such as melting or magnetization appearing.
- Landau theory: the standard textbook description, which assumes an order parameter (a measure of how ordered the system is) and a smooth free energy near the transition.
- Order parameter: a quantity that is zero in one phase and nonzero in the other.
- Automorphism group: the set of structure-preserving relabelings of a system; here it is said to generate the order parameter.
- Finite-size scaling: how measured transition behaviour shifts with the size of the sample.
- Resistive sensor: a temperature sensor whose electrical resistance changes with temperature.
- The paper's key claim is that transition temperatures may depend on the measuring threshold and apparatus, which the authors state is only partly tested. · level: research-level

<details><summary>Original abstract</summary>

Landau theory provides the standard phenomenological description of phase transitions but assumes, rather than derives, the existence of an order parameter, analyticity of the free energy near the transition, and observer-independence of the transition temperature. We develop a Distinguishability Geometry (DG) framework in which physically admissible procedures define an accessibility structure for neighboring states. A phase is identified with a connected component of this structure, and a transition occurs when at least one of its structural invariants changes discontinuously. This Structural Phase Criterion unifies conventional symmetry-breaking transitions, topological transitions, and other structurally realized changes without postulating a predetermined order parameter. The Landau order parameter emerges from the automorphism group of the distinguishability category, while the conventional Landau description is recovered in the macroscopic observer-independent limit. The framework predicts threshold-dependent transition temperatures, apparatus- and protocol-dependent finite-size scaling, and structural magnetic endpoints under pressure. As a first dedicated test, nine thermal cycles of paraffin were monitored simultaneously by three resistive sensor assemblies. They yielded statistically indistinguishable crystallization durations but reproducibly different boundary temperatures, with the same sensor ordering in every cycle and persistence at common boundary times. The finite crystallization width is expected independently of DG; whether the sensor-dependent temperatures contain a DG contribution beyond

</details>

## Condensed matter

### [Triplet Pairing in an Altermagnetic Hubbard Model for Ultracold Atoms](https://arxiv.org/abs/2612.14288)
*Tao Cheng, Wei-Jian Liang, Jian-Jian Miao et al.* · `cond-mat.supr-con` · arXiv:2612.14288v1 · relevance 0.22

- **In one sentence**: Using a random-phase approximation study of an altermagnetic Hubbard model proposed for ultracold atoms, the paper reports that diagonal-bond spin-triplet p-wave pairing can dominate over singlet pairing in a finite parameter range, with the competition controlled by how the Fermi surface evolves toward a Lifshitz transition.
- **In plain words**: The paper looks at a model of particles on a lattice, of the kind that cold-atom experiments can build, where the particles' spins are arranged in an unusual magnetic pattern called altermagnetism. The authors ask which way the particles pair up at low temperature: in a spin-singlet arrangement or a spin-triplet one. They report that, within a certain range of settings, the spin-triplet pairing wins, and that the shape of the particles' energy surface helps decide the outcome.
- **Why it matters**: Triplet pairing with nontrivial topology is a long-sought state of matter that can host exotic excitations, so a proposed route to it in cold-atom systems is of interest. The text is a theoretical study only; it does not describe an experiment, and whether the predicted states can be realized in practice is not addressed in the given text.
- **Background needed**: - Hubbard model: a simple lattice model of interacting particles hopping between sites; widely used to describe electrons in solids and atoms in optical lattices.
- Ultracold atoms: atoms cooled near absolute zero and trapped with lasers, used as clean, tunable quantum simulators.
- Altermagnet: a magnetic order whose spin pattern has zero net magnetization but breaks spin symmetry in a way that splits electron energies, unlike ordinary antiferromagnets.
- Pairing: particles binding into pairs (as in superconductivity or superfluidity). Singlet pairs have opposite spins; triplet pairs have parallel spins and a directional (p-wave) orbital shape.
- Random-phase approximation (RPA): a standard approximate method for computing how a system responds and which instability (magnetic or pairing) appears first.
- Fermi surface and Lifshitz transition: the boundary in momentum space between occupied and empty particle states; a Lifshitz transition is when the topology of this surface changes, e.g. a pocket shrinks to nothing.
- Topological invariants (Chern number, Z2 invariant in class DIII): integers that label robust, global properties of a quantum state, used to classify topological superfluids.
- Eu representation: a two-dimensional symmetry label for the pairing state's behavior under lattice symmetries. · level: research-level

<details><summary>Original abstract</summary>

We study pairing in an altermagnetic Hubbard model proposed for ultracold atoms within the random-phase approximation. We find that diagonal-bond spin-triplet p-wave pairing dominates over singlet pairing in a finite parameter regime. This competition is governed by Fermi-surface evolution: as the {\alpha} pockets shrink toward the Lifshitz transition, the dominant wave vector of the magnetic response shifts toward {\Gamma} in the folded Brillouin zone, increasing the relative importance of small-momentum altermagnetic fluctuations. Near the magnetic instability, these fluctuations favor triplet pairing. The leading triplet channel belongs to the two-dimensional Eu representation, which supports two topologically distinct candidate configurations: a chiral state with |C_tot| = 6 and a helical state with a nontrivial Z_2 invariant in class DIII, {\nu}_DIII = 1. Our results establish Fermi-surface evolution as a means to control pairing and point to topological triplet superfluidity in ultracold atoms.

</details>

### [Electron correlation effects on the intrinsic anomalous Hall and Nernst effect](https://arxiv.org/abs/2612.14459)
*Takuya Matsumoto, Takashi Koretsune* · `cond-mat.str-el` · arXiv:2612.14459v1 · relevance 0.15

- **In one sentence**: The paper develops a Green's-function plus dynamical mean-field theory (DMFT) method to compute intrinsic anomalous Hall and Nernst conductivities in correlated electron systems, tests it on the Haldane-Hubbard model, and examines whether the Mott relation holds with interactions.
- **In plain words**: Electrons moving through a crystal can produce a sideways voltage (the Hall effect) even without an external magnetic field, and a temperature gradient can produce one too (the Nernst effect). Standard calculations of these effects ignore strong electron-electron interactions, which matter in some materials. This paper builds a calculation method that includes those interactions and tests it on a simplified model of a material.
- **Why it matters**: Strongly interacting electrons in frustrated lattices and twisted layered materials are an active research area, and this work offers a way to include interaction effects in these transverse transport calculations. The text reports that a commonly used relation (the Mott relation) can fail in interacting systems while a generalized version still holds, which may guide how experiments are interpreted; the wider impact beyond this model is not established in the text.
- **Background needed**: - Anomalous Hall effect: a sideways voltage from current flow in a material with internal magnetism or band topology, without an applied magnetic field.
- Anomalous Nernst effect: the analogous sideways voltage produced by a temperature gradient.
- Band topology: a mathematical property of how electron energy levels are arranged across the crystal's momentum space, which controls these effects.
- Electron correlations: strong repulsion between electrons that standard single-particle band pictures do not capture.
- Dynamical mean-field theory (DMFT): a standard approximation for handling strong electron correlations by mapping a lattice onto a single impurity problem.
- Green's function: a mathematical tool describing how electrons propagate and interact in a material.
- Mott relation: an approximate link between transverse transport response and how it changes with chemical potential (the energy level set by electron filling).
- Haldane-Hubbard model: a toy lattice model combining a topological band structure (Haldane) with on-site electron repulsion (Hubbard). · level: research-level

<details><summary>Original abstract</summary>

Recent progress on frustrated lattice systems and twisted multilayer systems has highlighted the importance of the interplay between electron correlations and electronic band topology in transport phenomena. However, theoretical analyses of anomalous Hall conductivity (AHC) and anomalous Nernst conductivity (ANC) are commonly based on the Bloch-wavefunction representation, which cannot systematically incorporate correlation effects. Here, we develop a Green's-function-based approach combined with dynamical mean-field theory (DMFT) for calculating the intrinsic AHC and ANC in correlated systems. By employing a recently proposed finite-temperature formulation of orbital magnetization, we efficiently include the magnetization-current correction required for the ANC. We apply the method to the Haldane-Hubbard model and demonstrate its validity in the noninteracting limit as well as its applicability to correlated regimes. We find that the conventional Mott relation based on the chemical-potential derivative of the AHC can break down in interacting systems, whereas the generalized relation between the ANC and the corresponding spectral Hall conductivity remains valid. These results provide useful guidance for discussing the Mott relation for transverse transport in strongly correlated electron systems.

</details>

## Particle physics

### [Non-Abelian Vector Dark Matter via an Axion Portal](https://arxiv.org/abs/2612.14546)
*Fatemeh Afzalzadeh, Sepehr Hassanabadi, Sara Khatibi* · `hep-ph` · arXiv:2612.14546v1 · relevance 0.21

- **In one sentence**: A theoretical study proposing that dark matter consists of mass-degenerate SU(2)_R non-Abelian vector bosons that reach Standard Model particles only through an axion-like particle portal, and checking the resulting relic abundance against indirect, collider, beam-dump and cooling constraints.
- **In plain words**: This paper asks whether dark matter, the invisible material that makes up most of the universe's mass, could be made of a hidden family of force-carrying particles that interact with ordinary matter only through a light, hypothetical particle called an axion-like particle. The authors calculate how such particles would have been produced and then frozen out in the early universe, and report that the observed amount of dark matter can be reproduced over a wide range of masses. They then compare the allowed settings against several existing experimental and astrophysical limits and point to a few windows that remain unexcluded.
- **Why it matters**: The model is built so that direct detection experiments, which search for dark matter hitting atoms, are naturally less sensitive to it, which is why the authors bother to test it against other kinds of searches. Whether these windows survive future experiments is not something the text establishes.
- **Background needed**: - Dark matter: unseen matter inferred from gravity; its identity is unknown.
- Relic abundance and thermal freeze-out: dark matter particles were once in equilibrium with the early universe; as it expanded they stopped annihilating, leaving a fixed leftover amount.
- Non-Abelian gauge group SU(2): a hidden force whose carriers (vector bosons) interact with each other, unlike photons.
- Axion-like particle (ALP): a light hypothetical particle that can act as a "portal" linking hidden and visible sectors.
- Direct/indirect detection, collider, beam-dump and stellar cooling searches: different experimental ways of looking for dark matter or light new particles.
- Mass-degenerate: the candidate particles share the same mass. · level: research-level

<details><summary>Original abstract</summary>

We investigate a multi-component dark matter framework featuring a non-Abelian $SU(2)_R$ hidden sector that communicates with the Standard Model (SM) via an axion-like particle (ALP) portal. In this construction, the massive $SU(2)_R$ gauge bosons are mass-degenerate and serve as viable dark matter candidates. Because ALP interactions with SM fermion fields are loop-induced and suppressed by the symmetry-breaking scale $f_a$, the model naturally evades stringent direct detection limits. Assuming thermal equilibrium in the early universe, we evaluate dark matter production via the thermal freeze-out mechanism and demonstrate that the observed relic abundance can be successfully reproduced across a wide range of dark matter and ALP masses. Finally, we confront the viable parameter space with a comprehensive set of constraints from indirect detection, terrestrial collider searches, beam-dump experiments, and astrophysical cooling bounds, identifying promising near-resonant and unexcluded windows.

</details>

### [Regarding the Nature of Neutrinos and Quantum Magic](https://arxiv.org/abs/2612.14439)
*Hieu The Pham, Martin Spinrath* · `hep-ph` · arXiv:2612.14439v1 · relevance 0.17

- **In one sentence**: The paper asks whether neutrinos are Dirac or Majorana particles by comparing the "quantum magic" (a measure of computational complexity of the state) produced in a simplified early-Universe production setup for each case.
- **In plain words**: Neutrinos are tiny, nearly massless particles, and physicists do not yet know whether they are their own antiparticles (Majorana) or are distinct from them (Dirac). This paper looks at that question through a quantity called "magic," which measures how hard a quantum state is to simulate on a normal computer. The authors compare how much magic is produced when neutrinos are created in a simplified model of the early Universe, and report that for realistic parameters Dirac neutrinos come with much less magic.
- **Why it matters**: The idea that nature may favor physically "simpler" parameter choices is a speculative hint, so the result is worth noting as an unusual way to frame a open question. The text does not show how strongly the magic measure constrains the real neutrino nature, so its wider significance remains unclear.
- **Background needed**: - Dirac vs Majorana: two possible kinds of neutrino; a Majorana neutrino is its own antiparticle, a Dirac neutrino is not.
- Neutrinos: nearly massless, weakly interacting particles produced abundantly in the early Universe and in nuclear reactions.
- Quantum magic (non-stabilizer resource): a measure of how far a quantum state is from states that are easy to simulate classically; higher magic means harder to simulate.
- Early-Universe production: the idea that particles were created in the hot, dense early cosmos, here used as a simplified test setup.
- The text is a short abstract; it gives no equations, numbers, or full method, so details cannot be checked from it. · level: research-level

<details><summary>Original abstract</summary>

The question if neutrinos are Dirac or Majorana fermions is an open issue. Recently, there have been hints that Nature might prefer parameters which are computationally less complex which can be measured in terms of a quantity called magic. In this paper we discuss the question if the production of Dirac or Majorana neutrinos in a simplified setup motivated by the early Universe leads to more magic. For realistic parameters Dirac neutrinos are associated with much less magic.

</details>

## Nuclear physics

### [A Fractional Power Law for Binary Neutron Star Tides](https://arxiv.org/abs/2612.14179)
*Hisham Anwer* · `nucl-th` · arXiv:2612.14179v1 · relevance 0.15

- **In one sentence**: The paper derives a fractional power-law scaling for the binary tidal contrast near the threshold of a sharp phase transition in dense neutron-star matter, and checks the predicted coefficient against numerical integrations of two SFHo equation-of-state sequences.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and when two orbit each other they stretch one another through tides, which is measured by a quantity called tidal deformability. This paper looks at a hypothetical sharp change in the density of the star's interior (a phase transition) that would create two linked kinks in that tidal response as the binary's mass changes. The authors derive a formula for how large these kinks are near the point where they appear, and report that independent numerical calculations match the predicted coefficient to within 0.30%.
- **Why it matters**: The text claims a specific, checkable scaling law for how the tidal signal from a phase transition appears and grows, which could help interpret future gravitational-wave measurements of neutron-star mergers. The text does not show how directly this would apply to real observations, so that connection is uncertain.
- **Background needed**: - Neutron star: the collapsed core of a massive star, extremely dense, typically about 1.4 solar masses packed into roughly 20 km.
- Binary neutron star: two such stars orbiting each other, which can merge and emit gravitational waves.
- Tidal deformability: how easily a star's shape is distorted by its companion's gravity; it depends on the internal structure, which in turn depends on the equation of state (the rule relating pressure and density).
- Phase transition: a sudden change in the state of matter at high density, analogous to water freezing, but here in the dense core.
- Chirp mass and symmetric mass ratio: combinations of the two stars' masses that set the binary's gravitational-wave signal; the symmetric mass ratio is 1 when the masses are equal and falls toward 0 as they become unequal.
- Power law: a relation where a quantity scales as some fixed power of another, here a fractional power (3/4 for the binary contrast, 3/2 for the stellar residual).
- SFHo: a named family of nuclear equation-of-state models used in simulations.
- Gravitational mass: the mass measured from the star's gravitational pull as seen from outside. · level: research-level

<details><summary>Original abstract</summary>

A sharp phase transition in dense matter predicts two linked crossings in the tidal deformability of a neutron star binary. At fixed mass ratio the heavier star reaches the threshold first as the chirp mass increases, followed by the lighter star. We derive the stellar law behind this pattern on a connected stable branch. Comparing stars at the same gravitational mass removes the regular shift along the dilute sequence and leaves a tidal contribution cubic in the core radius. For a nonzero coefficient, the residual grows as the three halves power of the mass excess above threshold. The threshold star and the density jump fix the coefficient and thereby fix both crossing amplitudes. As the crossings approach equal masses, the binary tidal contrast at the threshold chirp mass scales as $(1-4\eta)^{3/4}$ for a nonzero onset coefficient, where $\eta$ is the symmetric mass ratio. Independent integrations recover the predicted coefficient within $0.30\%$ for two SFHo sequences. A curvature estimator at two mass steps resolves both sharp crossings and quantifies their suppression by pressure rounding.

</details>

### [Electromagnetic probes from jet-medium interactions in heavy-ion collisions](https://arxiv.org/abs/2612.14079)
*Gojko Vujanovic* · `nucl-th` · arXiv:2612.14079v1 · relevance 0.15

- **In one sentence**: The paper proposes a higher-twist calculation of photon production from jet-medium interactions at O(e²g_s²) that includes Glauber gluon and Glauber quark scatterings, to probe flavor hydrodynamization, and introduces the JETSMITH Monte Carlo event generator, with first vacuum results.
- **In plain words**: The paper looks at how fast-moving particle sprays (jets) and photons (light particles) created in high-energy collisions of heavy atomic nuclei can reveal what the hot matter formed in those collisions is like. The authors propose a detailed calculation of photon production from jets passing through that matter, and describe a new computer simulation tool, JETSMITH, to carry it out. They also report first results from the tool for the case of jets in vacuum, meaning without any medium present.
- **Why it matters**: The photons could help track how the matter changes from an early dense state to a flowing fluid, which matters for understanding the quark-gluon plasma. The text does not show any results for the medium itself, so its value depends on the later calculations, which are not described here.
- **Background needed**: - Heavy-ion collisions: smashing large nuclei together at near light speed to briefly create a hot, dense state of matter.
- Quark-gluon plasma (QGP): a state of matter where quarks and gluons are not locked inside protons and neutrons; the text treats it as a viscous (sticky) fluid.
- Jets: narrow sprays of particles from high-energy quarks or gluons.
- Photons as probes: electromagnetic particles that escape the collision largely unchanged, carrying information about where they were made.
- Glasma: an early-time state of colour fields before the plasma forms.
- Flavor hydrodynamization: the process by which different quark types (flavors) come into equilibrium and the fluid-like behaviour sets in.
- Higher twist and Glauber scattering: technical terms for corrections beyond the leading approximation and for jets scattering off nuclear matter in a specific way.
- Monte Carlo event generator: a computer program that simulates random collision events so they can be compared with experiments. · level: research-level

<details><summary>Original abstract</summary>

Modern simulations of relativistic heavy-ion collisions describe the nuclear medium using a multi-stage approach. Photons produced from jet-medium interactions can be used to constrain flavor hydrodynamization, thus exposing the dynamics of quark occupation number as the medium transitions from early-time Glasma to the viscous QGP fluid. A comprehensive calculation of electromagnetic radiation from jet-medium interactions at $O(e^2 g^2_s)$ and at next-to-leading twist, incorporating both Glauber gluon and Glauber quark scatterings with the nuclear medium, is proposed to study flavor hydrodynamization. Photon production from underexplored jet-medium transport coefficients associated with Glauber quark interactions is also presented. Thus, the necessary groundwork is in place to enable a new Monte Carlo event generator called JETSMITH (Jet and Electromagnetic Tomography in Strongly interacting Medium Inferred Through Higher-twist), to study jets in nuclear matter. First results of JETSMITH in the vacuum are also presented.

</details>

## Quantum information and computing

### [Exploiting Network Dynamics for Distributed Quantum Sensing via Cyclic Causal Routing](https://arxiv.org/abs/2612.14806)
*Binke Xia, Yuxiang Yang* · `quant-ph` · arXiv:2612.14806v1 · relevance 0.18

- **In one sentence**: The paper proposes a cyclic causal routing protocol that uses the propagation and routing dynamics of a sensor network as a metrological resource for distributed quantum sensing, and reports scaling results under unitary, dissipative, and diffusive propagation.
- **In plain words**: Distributed quantum sensing means several quantum sensors spread across locations work together to measure something more precisely than they could alone. Usually the way signals travel between the sensors is treated as a nuisance or ignored, and the usual gain comes from sharing entangled (linked) quantum states among them. This paper argues that the way information moves through the network can itself help, and describes a cyclic routing scheme that exploits it.
- **Why it matters**: The idea reframes network travel, which is normally considered a drawback, as a possible source of measurement power, and the text claims it could still help in noisy hardware of the kind available today. Whether this holds up in practice is not something the summary can judge; the claims are theoretical and the text gives no experimental results.
- **Background needed**: - Quantum sensing: using quantum states (such as superpositions or entangled states) to measure physical quantities very precisely.
- Entanglement: a quantum link between particles that can make joint measurements more precise than separate ones.
- Scaling with sensor number: how precision improves as more sensors are added; the text compares "exponential" and "polynomial" advantages.
- Unitary vs. noisy propagation: unitary means signals move without loss or disturbance; dissipation (energy loss) and diffusion (random spreading) are noisy cases.
- Causal routing: the order and paths in which quantum information is passed between nodes.
- NISQ: "noisy intermediate-scale quantum," the current era of imperfect quantum devices with tens to hundreds of qubits. · level: research-level

<details><summary>Original abstract</summary>

Traditionally, distributed quantum sensing (DQS) focuses on using multipartite entanglement to surpass classical precision limits. By contrast, the network dynamics, including inter-node propagation and routing geometry, is either neglected or regarded as detrimental. Here, we establish network dynamics itself as a metrological resource for DQS. We identify a cyclic causal routing protocol as the key to activate the metrological power of network dynamics. Under suitable unitary propagation, the protocol attains optimal exponential scaling of accessible metrological information with the number of sensors. Under noisy propagation, the protocol can still surpass the optimal entanglement-based DQS benchmark for finite sensor numbers under dissipation and even retain a polynomial scaling advantage under diffusion. These results expand the metrological resources available for DQS and open a route toward practical quantum sensing networks in the noisy intermediate-scale quantum (NISQ) regime.

</details>

### [Quantum Simulation of Non-Markovian Open Quantum Dynamics](https://arxiv.org/abs/2612.14303)
*Runyu Ye, Tianyi Li, Long Xiong et al.* · `quant-ph` · arXiv:2612.14303v1 · relevance 0.16

- **In one sentence**: A gate-based quantum simulation framework combining coupled-Lindblad pseudomodes with a collision-model embedding, validated on spin-boson models with up to six pseudomodes, with an error budget separating bosonic truncation and Trotter errors.
- **In plain words**: This paper looks at how to run simulations of a small quantum system that is coupled to a surrounding environment, where the environment remembers its past (the "non-Markovian" case). The authors build a quantum-circuit method that reuses ancilla qubits at every time step and test it on a standard spin-boson model. They find that encoding the environment's bosonic modes in a finite number of qubits adds an error that can be larger than the error from the circuit steps themselves, and that using two qubits per mode cuts this error by several orders of magnitude.
- **Why it matters**: Accurate simulation of memory effects in open quantum systems matters for designing and checking quantum hardware and chemistry models, and the paper's main point, that an exact bath description does not guarantee an accurate qubit simulation, is a useful caution for the field. The text does not show how far these results carry beyond the spin-boson models tested.
- **Background needed**: - Open quantum system: a quantum system that exchanges energy and information with an environment, which causes decoherence.
- Non-Markovian: the environment has memory, so its influence depends on the system's past, not only its present.
- Spin-boson model: a two-level quantum system (a "spin") coupled to a bath of harmonic oscillators (bosonic modes); a standard test case.
- Pseudomode: a small set of extra, effective modes that stand in for a structured environment, with simple damping.
- Collision model: an approximation where the environment is modeled as ancilla qubits that interact with the system one after another and are then reset.
- Qubit encoding of bosons: bosonic modes have infinitely many levels, so they must be truncated to finitely many levels, which introduces truncation error.
- Trotterization: splitting a continuous evolution into many small discrete gate steps; the approximation error is the Trotter error.
- Ancilla qubit: a helper qubit used during computation and then reset or reused. · level: research-level

<details><summary>Original abstract</summary>

Quantum simulation offers a promising route to study non-Markovian open quantum systems, but its practical accuracy depends on both the representation of the environment and the implementation of its dynamics on quantum hardware. Here, we develop a gate-based quantum simulation framework that combines coupled-Lindblad pseudomodes with a collision-model embedding, enabling ancilla qubits to be reset and reused at every time step without increasing the qubit overhead with simulation time. We validate the complete simulation pipeline for spin-boson models with up to six pseudomodes and establish a quantitative framework for identifying its dominant sources of error. In particular, we demonstrate that an exact representation of the bath correlation function does not guarantee an accurate qubit simulation: the finite-dimensional encoding of bosonic modes introduces an independent truncation error that can exceed the algorithmic error of the quantum circuit. Increasing the encoding from one to two qubits per mode reduces this error by several orders of magnitude, bringing it below \(10^{-4}\) in the converged regimes studied. By independently resolving the errors associated with the collision-model embedding and Trotterization, we further show that Trotter errors remain bounded in amplitude during long-time evolution, while their cumulative effect continues to grow. These results establish a quantitative accuracy framework for gate-based simulation of non-Markovian dynamics.

</details>

## Optics and atomic physics

### [Spinning metamaterial branes](https://arxiv.org/abs/2612.14965)
*F. E. A. de Souza, F. A. P. Alves-J\'{u}nior, A. B. Barreto et al.* · `physics.optics` · arXiv:2612.14965v1 · relevance 0.25

- **In one sentence**: The paper proposes optical metamaterials, engineered structures whose light-propagation properties mimic the geometry in which spinning particles move in certain brane models, built from an optical-metric ansatz that is said to simulate spin-1/2 particles in 2D or 3D.
- **In plain words**: The paper describes engineered materials designed so that light moving through them behaves like spinning particles in certain theoretical "brane" models of space. The authors start from a chosen mathematical form for an optical metric (a rule for how light's path is bent and stretched) that they say can imitate spin-1/2 particles. They note the approach can be applied to two- or three-dimensional materials.
- **Why it matters**: Optical analogues of gravity-like geometries let physicists test ideas that are hard to probe directly, so this may connect brane-world theory with laboratory optics. The provided text is only a short abstract, so the specific results and how well the simulation works cannot be judged from it.
- **Background needed**: - Metamaterial: an engineered material with structure designed to control light in ways natural materials cannot.
- Optical metric: a mathematical description of space, derived from how light travels through a material, that can mimic the curved geometry of gravity.
- Brane model: a theory in which our universe is a lower-dimensional sheet (a "brane") embedded in a higher-dimensional space.
- Spin-1/2 particle: a particle with intrinsic angular momentum of one half, such as an electron; its behaviour is described by the Dirac equation.
- Analogue simulation: using a different physical system with the same mathematics to study a hard-to-test system. · level: research-level

<details><summary>Original abstract</summary>

In this work, we describe new optical metamaterials that simulate spinning particles in distinct brane models. For this purpose, we start from an ansatz for an optical metric that allows us to simulate the behavior of spin $1/2$ particles in metamaterials. A significant advantage of this approach is the possibility of creating two-dimensional or three-dimensional metamaterials, without loss of generality.

</details>

### [Freezing and thermalization of quantum membrane states in dipolar Rydberg arrays](https://arxiv.org/abs/2612.15348)
*Matthew A. Krebs, Sayak Guha Roy, Chenxi Huang et al.* · `cond-mat.quant-gas` · arXiv:2612.15348v1 · relevance 0.11

- **In one sentence**: A theory-style study of how dipole-dipole interactions in a 2D array of Rydberg atoms, with an extra synthetic dimension built from Rydberg states, produce an order-disorder transition between frozen "quantum membrane" states and a free gas, and how these membranes unbind into thermalizing dynamics.
- **In plain words**: The paper looks at a set of atoms arranged in a flat grid, where each atom is excited to a very large, loosely bound electron orbit (a Rydberg state). The authors study how the pull between these atoms, which act like tiny magnets, competes with the electron hopping between neighboring excitation levels, which acts as a made-up extra dimension. They report that this competition can lock the system into frozen membrane-like patterns or let it melt into a free gas, and that once the membranes come apart the system spreads out and settles toward equilibrium.
- **Why it matters**: Atom arrays with Rydberg states are a active platform for simulating quantum magnetism, so a clearer picture of when order freezes and when it thermalizes may guide future experiments. The text does not report experimental results, so its direct practical reach is uncertain.
- **Background needed**: - Rydberg atoms: atoms with an electron pushed into a very large orbit, making them strongly interacting over relatively long distances.
- Dipole-dipole interaction: a force between objects with aligned electric "polarity," here linking excited atoms across the array.
- Quantum magnetism: collective ordering of many quantum spins, analogous to magnets but governed by quantum rules.
- Synthetic dimension: using a set of internal states (here, Rydberg levels) as if they were extra spatial positions, so hopping between states mimics motion in a new direction.
- Order-disorder transition: a sudden change from an ordered, frozen pattern to a disordered, mobile phase, like ice melting into water.
- Thermalization: a system spreading its energy until it reaches a stable, equilibrium-like state. · level: research-level

<details><summary>Original abstract</summary>

Dipole-dipole interactions drive collective phenomena across biology, chemistry, and physics -- from resonant energy transfer in biomolecular assemblies to quantum optical effects in metallic nanostructures. In cold atoms and molecules, these long-range couplings between dipolar spins can produce emergent quantum magnetism with unconventional properties. Here, we extend the study of dipolar spins, exploring the dynamics of recently predicted quantum membrane states in two-dimensional atom arrays augmented by an additional Rydberg state synthetic dimension. We study how the competition between dipolar interactions and synthetic-space tunneling drives an order-disorder transition between frozen quantum membrane states and a free gas of Rydberg electrons. We further investigate how the unbinding of quantum membrane states leads to thermalizing dynamics in the synthetic dimension, ushered in by rapid correlation spreading in real space. These studies demonstrate the rich quantum dynamics driven by interacting dipoles in higher-dimensional systems.

</details>

## Fluids and plasma

### [Structure-Preserving Prediction of Plasma Turbulence via Permutation Entropy-Guided Learning](https://arxiv.org/abs/2612.14744)
*Jiahong Chen, Wenhao Huang, Zhibin Wang et al.* · `physics.plasm-ph` · arXiv:2612.14744v1 · relevance 0.11

- **In one sentence**: A permutation-entropy-guided autoencoder-Transformer adds local ordering constraints to the loss function to improve reconstruction and long-term autoregressive prediction of two plasma turbulence systems (Hasegawa-Wakatani drift-wave and ion-acoustic turbulence).
- **In plain words**: Plasma turbulence is chaotic swirling motion inside hot ionized gas, and simulating it in full detail is expensive. This paper trains a machine-learning model that compresses turbulence snapshots into a small set of numbers and then predicts how they evolve over time. The authors add a penalty that checks whether small neighbouring patches keep the same relative ordering of values as the reference data. Compared with a baseline and a model that uses a gradient-based penalty, this approach generally matched the energy-by-scale spectrum better, especially at fine scales, and kept time correlations closer to the reference over long predictions.
- **Why it matters**: Reduced-order models that stay faithful over long times could make turbulence studies and fusion-device modelling cheaper, but the text reports results only on two model systems, so broader usefulness is untested. The ordinal-sequence-length finding suggests the benefit depends on the scales being examined.
- **Background needed**: - Plasma turbulence: chaotic, multi-scale fluctuations in ionized gas, relevant to fusion devices and space plasmas.
- Reduced-order model: a compact stand-in for a full simulation that captures the main behaviour with far fewer variables.
- Autoencoder: a neural network that squeezes data into a short code and rebuilds it from that code.
- Transformer: a neural network architecture that predicts sequences by weighing relationships among past steps; here it predicts the compact code forward in time.
- Power spectrum: a plot of how much fluctuation energy sits at each spatial scale; checking it shows whether fine-scale structure is preserved.
- Permutation entropy: a measure of complexity based on the ordering pattern of nearby values rather than their exact sizes.
- Autocorrelation: how strongly a signal resembles a delayed copy of itself, used to judge whether timing statistics are preserved. · level: research-level

<details><summary>Original abstract</summary>

Reconstruction and long-term prediction of plasma turbulence using reduced-order models remain challenging, particularly in accurately preserving multiscale spatial structures and temporal statistical characteristics. In this study, we develop a permutation entropy (PE)-guided autoencoder--Transformer framework that incorporates differentiable local ordinal constraints into both field reconstruction and latent-space temporal prediction. By penalizing discrepancies in local relative orderings, the proposed framework introduces structural information that complements conventional pointwise and grad-guided loss functions. We evaluate the framework using two different plasma turbulence systems: Hasegawa--Wakatani drift-wave turbulence and ion-acoustic turbulence. For field reconstruction, the PE-guided approach generally achieves better agreement with the reference power spectra than both the Baseline and Grad-guided models, particularly in the intermediate- and high-wavenumber ranges. For long-term autoregressive prediction, it more effectively preserves local ordinal statistics and temporal correlation characteristics, while mitigating deviations in the autocorrelation functions at long time lags. Furthermore, we investigate the influence of ordinal sequence length on spectral preservation across different wavenumber ranges. The results show that increasing the ordinal sequence length broadens the spatial range of the constraints, while its effectiveness in preserving different spatial scales depends on the underlying turbulence dynamics. Overall, these findings demonstrate the potential of local ordinal constraints to enhance multiscale structural fidelity and temporal statistical preservation in reduced-order modeling and long-term prediction of plasma turbulence.

</details>

### [Acceleration of nonrelativistic charged particles by weak quasi-magnetostatic kinetic turbulence in unmagnetized plasma](https://arxiv.org/abs/2612.15048)
*N. A. Emelyanov* · `physics.plasm-ph` · arXiv:2612.15048v1 · relevance 0.11

- **In one sentence**: A quasi-linear Fokker-Planck analysis of how weak, non-propagating kinetic electromagnetic turbulence stochastically accelerates nonrelativistic charged particles in a homogeneous unmagnetized plasma, finding higher acceleration efficiency from small-scale (kδ≫1) than large-scale (kδ≪1) spectral components.
- **In plain words**: This paper studies how tiny, chaotic electromagnetic waves in a plasma (a gas of charged particles) can gradually push particles to higher speeds. The author models this as a random kick process and works out formulas for the resulting particle speed distribution and the flux of accelerated particles. The main reported finding is that short-wavelength fluctuations, compared with long-wavelength ones, are more effective at accelerating particles in this setting.
- **Why it matters**: Stochastic acceleration of charged particles is a basic process invoked in space and astrophysical plasmas, so analytical results on which fluctuation scales matter can help frame such models. The text does not say how these results compare with observations or specific sources, so any connection to particular phenomena is unverified.
- **Background needed**: - Plasma: an ionized gas whose charged particles respond to electric and magnetic fields.
- Unmagnetized plasma: the analysis assumes no background magnetic field guiding particles.
- Turbulence: a random, chaotic mix of fluctuations across many scales.
- Stochastic acceleration: particles gain energy through many random small kicks rather than one directed push.
- Fokker-Planck equation: a standard equation describing how a population's velocity distribution spreads and drifts under random kicks.
- Quasi-linear: an approximation that treats the waves as weak and their effect on particles as a diffusion.
- Skin length δ: a characteristic length scale of the plasma; k is wavenumber, so kδ compares wave scale to this length.
- Velocity diffusion coefficient: a measure of how fast particle velocities spread randomly. · level: research-level

<details><summary>Original abstract</summary>

Stochastic charged particles acceleration by kinetic weakly propagating (or non-propagating) electromagnetic turbulence in a homogeneous nonrelativistic unmagnetized plasma is considered in a framework of quasi - linear Fokker - Planck equation with generalized velocity diffusion tensor components. For the model type of turbulent fluctuations spectral distribution the analytical properties of the velocity longitudinal diffusion coefficient are investigated. Increased efficiency of particles stochastic acceleration by small-scale, i.e. $k\delta\gg1$ (where $\delta$ is a plasma skin length), in contrast to large-scale, $k\delta\ll1$, spectral component of a weak kinetic quasi - magnetostatic turbulence is revealed. The analytical expressions for the quasi-stationary velocity distribution function and the flux of accelerated charged particles in a weakly turbulent plasma are found.

</details>

## Biological physics

### [The Power-Law of Topological Contraction and Emergent Shuttle Flow in a Slime molds Model of Self-Propelled Particles](https://arxiv.org/abs/2612.13733)
*Luolan Chen, Bingyang Han, Tieyan Si* · `physics.bio-ph` · arXiv:2612.13733v1 · relevance 0.06

- **In one sentence**: An agent-based model treats the slime mold Physarum polycephalum as self-propelled particles that deposit chemoattractant, reproducing network pruning, power-law relaxation of network genus and length, and oscillatory shuttle flow within established veins.
- **In plain words**: Slime molds can grow efficient transport networks linking food sources, but how that behavior arises from simple local rules is unclear. The authors built a computer simulation in which the slime mold is made of many moving particles that follow food cues and leave a trail that reinforces frequently used paths. The simulated networks pruned redundant paths and approached near-optimal layouts, with loop counts and total length shrinking in a power-law pattern, and the flow inside established channels oscillated back and forth.
- **Why it matters**: It suggests that network optimization, collective alignment, and oscillating transport can emerge from particle-level rules without central control, which the authors propose could inform decentralized swarm microrobot designs. The text does not show how far the model matches real experiments beyond a qualitative comparison, so its broader applicability is unclear.
- **Background needed**: - Physarum polycephalum: a single-celled organism, a large multinucleate blob, that forms tube-like vein networks between food.
- Agent-based model: a simulation in which many individual units follow simple rules, and large-scale patterns emerge from their interactions.
- Self-propelled particles: units that move under their own power, a common model in active matter physics.
- Chemoattractant: a chemical signal that draws movement toward it; here the particles deposit it along paths they use.
- Network genus: a count of independent loops in a network; fewer loops means a simpler, more tree-like structure.
- Power-law relaxation: slow decay following a power function, in contrast to a fast exponential decay.
- Order parameter: a single measure that tracks whether the moving particles are collectively aligned. · level: research-level

<details><summary>Original abstract</summary>

The unicellular Physarum polycephalum, usually termed as slime molds, can construct efficient transport networks among spatially distributed food sources, displaying an ability to solve optimized transportation problems. However, how such biological intelligence emerges from basic interactions remains unclear. Here, we develop an agent-based model in which the Physarum plasmodium is represented by interacting self-propelled particles. Static food sources provide large-scale chemotactic guidance, while chemoattractant deposited by moving particles reinforces efficient and frequently used paths. The simulated network evolution progressively eliminates redundant paths and contracts loops, approaching a near-optimal transport configuration. The network genus number and total length exhibit power-law relaxation rather than single-exponential decay. We introduced a nonlinear loop-elimination equation to describe the network relaxation dynamics, revealing a strong correlation among the topological contraction process of different loops. Within established veins, particle populations and mean velocities undergo periodic oscillations. A vectorial velocity order parameter reveals periodic reversals of particle motion and a strong correlation between local density and collective alignment, indicating the emergence of oscillatory shuttle flow qualitatively consistent with that observed in living Physarum. Our results demonstrate that adaptive network optimization, collective alignment, and oscillatory transport can emerge from particle-level dynamics without centralized control. This slime molds model provides a physical framework for reproducing Physarum-like network formation with active matter and designing decentralized network of swarming microrobots.

</details>

### [Quantum Dots as Electrostatic Nanoprobes for Functional Imaging of the Tumor Microenvironment Using the Quantum-Confined Stark Effect](https://arxiv.org/abs/2612.13746)
*Natalia D. Strekal (ITMO), Aleksandr A. Knysh (ITMO), Inna G. Motevich (ITMO) et al.* · `physics.bio-ph` · arXiv:2612.13746v1 · relevance 0.04

- **In one sentence**: Cysteamine-coated CdSe/ZnS quantum dots are proposed as electrostatic nanoprobes whose emission spectra and fluorescence lifetimes shift with local electric fields via the quantum-confined Stark effect, and the approach is applied to human colorectal tissue grades.
- **In plain words**: Researchers coated tiny light-emitting particles called quantum dots so that they act as sensors of the electrical charge around them, rather than just as glowing tags. They first calibrated this sensing in liquids with different acidity, then used microscopy to image human colon tissue ranging from normal lining to aggressive cancer. The reported result is that the glow's color and how long it lasts differ between tissue types and between gland and supporting tissue (stroma).
- **Why it matters**: The work suggests that optical imaging could map local electrical and chemical conditions in tissue, not just its shape, which could add a functional layer to pathology. The text does not establish diagnostic accuracy, sample sizes, or reproducibility, so its clinical value remains to be tested.
- **Background needed**: - Quantum dots: nanometer-sized semiconductor crystals that emit light whose color depends on their size and surroundings.
- Quantum-confined Stark effect: a shift in a crystal's light emission caused by an applied electric field.
- Photoluminescence (PL) spectrum: the color profile of light a material emits after being excited by light.
- Fluorescence lifetime: how long a glowing molecule or particle stays lit after excitation; it can change with its environment.
- Hyperspectral confocal microscopy: imaging that records a full color spectrum at each point in a thin, sharply focused slice of a sample.
- Histopathology: examining stained tissue under a microscope to diagnose disease, usually by structure.
- Tumor microenvironment: the surrounding cells, fluid, and chemistry around a tumor.
- Stroma: the connective tissue supporting glands in an organ. · level: research-level

<details><summary>Original abstract</summary>

Understanding how the physicochemical microenvironment evolves during malignant transformation remains a major challenge because conventional histopathology primarily reveals tissue morphology rather than local functional properties. Here, we demonstrate that cysteamine (2mercaptoethylamine, MEA)-functionalized CdSe/ZnS quantum dots (MEA-QDs) can serve as electrostatic nanoprobes that report changes in their local electrostatic environment through the quantum-confined Stark effect (QCSE). Rather than acting as passive fluorescent labels, MEA-QDs translate variations in the surrounding ionic and electrostatic environment into measurable changes in their photoluminescence (PL) spectra and fluorescence lifetimes. We first establish a QCSE-based Stark-analysis framework using controlled pH-dependent aqueous environments. Field-induced spectral changes are analyzed through first-and second-derivative components of the QD spectra, providing information on the nature of the underlying electrostatic perturbation. We then apply this framework using hyperspectral confocal microscopy and fluorescence lifetime imaging microscopy to human colorectal tissues comprising normal mucosa, adenoma, low-grade adenocarcinoma, and poorly differentiated/high-grade adenocarcinoma. These tissue states exhibit distinct combinations of PL spectral shifts, fluorescence lifetimes, and Stark spectral signatures rather than a simple monotonic evolution of a single optical parameter. Fluorescence lifetimes increase from approximately 4.7 ns in normal glandular tissue to more than 13 ns in poorly differentiated carcinoma glands and exceed 17 ns in the corresponding stroma. Moreover, QCSE analysis resolves pronounced differences between glandular and stromal compartments, revealing spatially heterogeneous electrostatic remodeling that is not apparent from morphology alone. These results establish semiconductor QDs as functional electrostatic nanoprobes and introduce QCSE-based imaging as a strategy for mapping physicochemical heterogeneity in biological tissues, providing a new dimension for functional pathology and quantitative characterization of tumor microenvironments.

</details>

## Climate, atmosphere and Earth

### [Rapid hierarchical Bayesian estimates of high-Arctic methane hotspots by inverting sparse drone-based atmospheric measurements](https://arxiv.org/abs/2612.14578)
*Johan Fredrik Agerup, Kristoffer Aalstad, Geert Hensgens et al.* · `physics.ao-ph` · arXiv:2612.14578v1 · relevance 0.07

- **In one sentence**: A Bayesian inversion (GEM-UKI workflow) using a stationary advection-diffusion forward model estimates methane source rates at an Arctic pingo in Svalbard from sparse drone-based atmospheric concentration measurements, with calibrated hyperparameters for prior and observation error.
- **In plain words**: Methane leaking from the ground at a small Arctic hill in Svalbard was measured by flying drones through the air above it and working backwards to estimate how much gas is coming out. The authors used a statistical method that also estimates how uncertain the answer is. They report that drone measurements can pick up these hotspots even when the signal is weak, and that they capture bursts of bubbling gas better than the slow, steady seepage.
- **Why it matters**: Methane from Arctic permafrost is a concern for climate feedback, and emissions from small, uneven hotspots are hard to measure and often biased. The paper suggests combining drone air sampling with chamber measurements, since each method sees different emission processes; the text does not establish how widely this would apply beyond this site.
- **Background needed**: - Methane (CH4) is a potent greenhouse gas; Arctic permafrost regions can release it.
- A pingo is a permafrost-core hill; an "open-system" pingo vents gas and water at the surface.
- Surface flux means the rate at which gas leaves the ground per unit area.
- Ebullition means gas bubbles released episodically; diffusive flux is slow, steady seepage.
- Floating chambers are boxes placed on the water/ground to measure local gas release directly.
- Bayesian inverse problem: inferring hidden causes (here, emission rates) from observations, with uncertainty quantified via probability distributions.
- Advection-diffusion equation: a model of gas being carried by wind and spreading by mixing.
- Unscented Kalman inversion (UKI) and generalised expectation-maximisation (GEM) are computational tools for fitting such models and tuning their settings.
- Hyperparameters: settings governing assumed prior uncertainty and measurement error. · level: research-level

<details><summary>Original abstract</summary>

Emission estimates from surfaces with large flux variations on small horizontal scales ($\sim 1\,\mathrm{m}$), such as areas in the Arctic with gaseous methane hotspots, are often biased and lack proper uncertainty quantification. Using drone-based atmospheric measurements, we estimate the surface methane flux from an open-system pingo, a known high-Arctic methane hotspot, in Moskus Lagoon in Adventdalen, Svalbard. By formulating a Bayesian inverse problem, we quantify uncertainty in parameters related to surface flux and atmospheric conditions. The approximate posterior was computed with the unscented Kalman inversion (UKI) scheme, using a forward model in which gas dispersion is represented by a stationary advection-diffusion equation. Therein, we use generalised expectation-maximisation (GEM) to calibrate hyperparameters related to the prior and observation error. We show that this GEM-UKI workflow provides a robust and efficient approximate solution to a hierarchical Bayesian inverse problem, demonstrating that methane hotspots can be quantified using drone-based atmospheric measurements despite low background-signal contrast and a low signal-to-noise ratio. The inferred methane source rates $\sim 1-100 \, \mathrm{g}\, \mathrm{h}^{-1}$, which are $10^3-10^6$ times higher than the flux we estimated from floating chamber measurements and roughly $10$ times higher than diffusive fluxes previously reported at the site. While the drone measurements were able to capture ebullition, capturing the much weaker but constant diffusive flux was inhibited by its small contribution to the atmospheric concentration. Thus, our results demonstrate the potential of complementing established techniques with drone-based atmospheric measurements, and that representative methane flux estimates require combining measurement techniques apt for specific emission processes.

</details>

### [Exponential decay of aftershocks following a strong earthquake: On the 10th anniversary of formulation of the inverse problem for aftershock dynamics](https://arxiv.org/abs/2612.14612)
*A. V. Guglielmi, O. D. Zotov* · `physics.geo-ph` · arXiv:2612.14612v1 · relevance 0.05

- **In one sentence**: The paper applies an inverse-problem method to aftershock activity after two strong earthquakes, estimating the source's deactivation coefficient and reporting exponential decay of aftershocks when time is measured in the source's own proper time.
- **In plain words**: After a large earthquake, many smaller aftershocks follow over days and weeks. This paper uses a mathematical model of how that activity fades, and works backward from observed aftershock counts to estimate how quickly the fault region "switches off." The authors report that, when time is counted in a source-specific "proper time" rather than ordinary clock time, the aftershock decline looks exponential, and they test the method on two strong earthquakes.
- **Why it matters**: Forecasting how long aftershocks persist matters for hazard planning, so a method that infers this from data is of practical interest. The text does not show how well the proper-time approach compares with established aftershock models, so its wider significance is uncertain.
- **Background needed**: - Aftershocks: smaller earthquakes that follow a main quake in the same area.
- Omori-type decay: the standard empirical pattern in which aftershock rates fall off roughly with the inverse of elapsed time.
- Exponential decay: a decline where activity drops by a fixed fraction per unit time, a different shape from a power-law fall-off.
- Forward vs. inverse problem: a forward problem predicts outcomes from known causes; an inverse problem infers the hidden causes (here, the deactivation coefficient) from observed outcomes.
- Deactivation coefficient: a rate describing how fast a source region stops producing aftershocks.
- Proper time: the paper's term for a time scale intrinsic to the source, which the authors say runs differently from astronomical (clock) time.
- Tohoku earthquake: the 2011 magnitude ~9 Japan earthquake, one of the two cases the abstract names as a test case. · level: research-level

<details><summary>Original abstract</summary>

The phenomenological theory of aftershocks is based on a postulate from which an equation for the evolution of aftershocks is derived. The concept of the source's proper time has been introduced into the theory. The proper time of a source differs significantly from astronomical time. Forward and inverse problems have been formulated for the aftershock evolution equation. The focus is on solving the inverse problem: calculating the deactivation coefficient of the source based on experimental data regarding aftershock activity. The effectiveness of a methodology based on solving the inverse problem is demonstrated through the study of two strong earthquakes. A logarithmic slowing and an irregularity in the flow of proper time relative to astronomical time have been detected. Exponential decay of aftershocks has been observed when using proper time as the temporal coordinate. Keywords: seismology, earthquake physics, phenomenological theory, source proper time, deactivation coefficient, Tohoku earthquake.

</details>

## Cosmology

### [Probing the Diffuse Gamma-Ray Background with Neural Posterior Estimation and AEGIS](https://arxiv.org/abs/2612.14067)
*Ian DSouza, Katharena Christy, Eric J. Baxter et al.* · `astro-ph.HE` · arXiv:2612.14067v1 · relevance 0.17

- **In one sentence**: A mock study uses neural posterior estimation, a simulation-based inference method, with a new simulator (AEGIS) to separate dark matter annihilation signals in Milky Way subhalos from Poisson-distributed background photons in the diffuse gamma-ray background, including when their energy spectra are similar.
- **In plain words**: The paper asks whether faint, unresolved gamma-ray sources, possibly from dark matter annihilating in small clumps within our galaxy, can be told apart from random background glow coming from the sky. The authors build simulated sky data, train a neural network to estimate the likely input parameters, and test whether it recovers them correctly. They report that adding energy information makes the estimates noticeably tighter, including in a case where an earlier method saw no gain.
- **Why it matters**: The text reports a mock (simulated) analysis, not real observations, so its results apply only to the assumed setup. It is worth attention because it compares directly with an earlier approximate Bayesian computation analysis, reporting narrower constraints on dark matter normalization and mass (about 6 times tighter for a similar mock setup), which suggests a more efficient inference method for this kind of search.
- **Background needed**: - Diffuse gamma-ray background: faint high-energy light from across the sky, made of many sources too dim to resolve individually.
- Dark matter annihilation: a hypothesized process where dark matter particles collide and produce gamma rays; possibly concentrated in small clumps (subhalos) of the Milky Way.
- Poisson-distributed emission: photon counts that fluctuate randomly, as expected for rare independent events.
- Simulation-based inference: estimating model parameters by running simulations rather than writing an exact likelihood formula.
- Neural posterior estimation: training a neural network to output a probability distribution over parameters given the data.
- Posterior width and credible regions: how precisely parameters are pinned down, and the range that should contain the true value at a stated probability.
- Approximate Bayesian computation (ABC): an older simulation-based method that compares simulated and observed summaries within a tolerance.
- Coverage: a check that stated uncertainty ranges contain the true value as often as claimed. · level: research-level

<details><summary>Original abstract</summary>

We present a mock analysis of the diffuse gamma-ray background (DGRB) using neural posterior estimation (NPE), a form of simulation-based inference. The aim is to separate the contribution of unresolved point sources, here dark matter annihilation in Milky Way subhalos, from Poisson-distributed emission, including when the two have similar spectra. To generate the simulated data used to train and test the networks, we introduce AEGIS, the Astrophysical Event Generator for Integration with Simulation-based inference. Using histograms of the photon counts in pixels, binned in energy, NPE recovers the input parameters, and its credible regions have coverage consistent with the expected levels. Energy information reduces the posterior widths by a factor of about 3 when the dark matter and background spectra differ, and by more than 20% when they are similar. In the latter case, a previous analysis using approximate Bayesian computation (ABC) found no improvement from adding energy information. When the dark matter mass is also inferred, NPE constrains the dark matter normalization and mass about 6 times more tightly than ABC did for a similar mock setup.

</details>

### [Cosmological Parameter Inference from Large-Scale Structure via Sparse Precision Matrices](https://arxiv.org/abs/2612.14659)
*Zehong Qiu, Zhongxu Zhai* · `astro-ph.CO` · arXiv:2612.14659v1 · relevance 0.15

- **In one sentence**: The paper tests whether sparse precision-matrix estimators (GLASSO and SCAD) can reduce the number of mock catalogs needed to infer cosmological parameters from large-scale structure power spectrum covariances, evaluated through their effect on parameter posteriors.
- **In plain words**: Cosmologists infer the universe's parameters by comparing measured galaxy clustering with predictions, and that comparison needs a table of how measurements co-vary, which must be estimated from many simulated mock surveys. This paper checks whether assuming the table is mostly sparse (many entries near zero) and applying known regularization methods lets accurate results come from far fewer simulations. The authors report that both methods can recover parameter estimates even when the number of simulations is smaller than the number of data points, provided a physics-based structural constraint and a correction for the shrinking of the uncertainty range are applied.
- **Why it matters**: Producing enough realistic simulations is a major computational cost for upcoming galaxy surveys whose data vectors keep growing in size, so fewer required mocks could matter. The text does not say how these methods compare with existing practice on real survey data, so its practical impact remains to be seen.
- **Background needed**: - Covariance matrix: a table describing how pairs of measurements vary together, including noise.
- Precision matrix: the inverse of the covariance matrix; it is needed to compute likelihoods.
- Large-scale structure (LSS): the cosmic web of galaxies and dark matter on very large scales.
- Power spectrum: a summary of how strongly structure appears at different scale sizes.
- Mock realizations: simulated surveys used to estimate covariances.
- Sparse precision estimators (GLASSO, SCAD): statistical methods that force many table entries toward zero to make estimation possible with limited samples.
- Posterior: the range of parameter values consistent with the data after analysis. · level: research-level

<details><summary>Original abstract</summary>

Accurate estimation of covariance matrix and its inverse, precision matrix, requires a large number of mock realizations and is crucial in cosmological inference using large-scale structure (LSS), especially when the length of the data vector \(p\) is large. Sparse precision matrix estimators from high-dimensional statistics, such as GLASSO and SCAD, offer a promising alternative by imposing structural regularization. Using two representative power spectrum covariance models in the LSS analysis with sparse precision matrices, we examine and evaluate those estimators directly through their impact on the parameter inference. We find that both GLASSO and SCAD remain capable of recovering the parameter posteriors even when the number of realizations \(n\) is smaller than \(p\), with a physics-informed structural constraint and an empirical correction for the regularization-induced reduction in the posterior volume. When \(n\gg p\), the regularized estimators approach the standard sample estimator. These results demonstrate that exploiting the matrix sparsity can substantially reduce the number of mock realizations required for cosmological observables with ever-increasing dimensionality.

</details>

## Galaxies

### [On growing massive black holes in VESTRAL: insights from high-$z$ galaxy formation simulations with a resolved interstellar medium](https://arxiv.org/abs/2612.14071)
*Shalini Kurinchi-Vendhan, Annalisa Pillepich, Dylan Nelson et al.* · `astro-ph.GA` · arXiv:2612.14071v1 · relevance 0.18

- **In one sentence**: Using VESTRAL zoom-in cosmological simulations to z≈5.5 with a resolved multiphase ISM and intermediate-mass black hole seeds, the authors find self-consistent Bondi-Hoyle accretion leaves early black holes near their seed masses, and then use post-processing to test alternative seeding, positioning, and "beyond-Bondi" accretion models for rapid supermassive black hole growth.
- **In plain words**: The question is how the very large black holes seen when the universe was under about a billion years old could grow so fast. The authors ran detailed computer simulations of early galaxies, with a finely resolved gas environment and black holes starting around 1000 times the Sun's mass. In their main setup the black holes barely grew, so they then tested other growth rules afterward on the same simulated galaxies.
- **Why it matters**: Early supermassive black holes are hard to explain with standard growth models, so the comparison of which physical rules can produce them is relevant to galaxy and black hole formation. The paper is exploratory: it neglects mergers and feedback effects on the gas, so its growth results are indicative rather than definitive.
- **Background needed**: - Supermassive black holes: millions to billions of Solar masses, found at the centres of galaxies.
- Redshift z: a measure of how far back in time we look; z≈5.5 corresponds to roughly a billion years after the Big Bang.
- Zoom-in simulation: a method that models one region of the universe at high resolution.
- Interstellar medium (ISM): the cold, dusty gas between stars; a multiphase ISM includes gas down to about 10 K.
- Seeding: the initial mass a black hole is assumed to start with.
- Bondi-Hoyle-Lyttleton accretion: a standard formula for how fast a black hole pulls in surrounding gas, which depends on gas density and the relative speed of gas.
- "Beyond Bondi" models: alternative growth rules such as torque-driven inflow, accretion disks, and tidal disruption of stars.
- Eddington limit: a rough upper bound on growth rate from radiation pressure; super-Eddington means exceeding it briefly.
- Post-processing: applying new rules to saved simulation output without rerunning the full simulation. · level: research-level

<details><summary>Original abstract</summary>

The existence of rapidly growing supermassive black holes (SMBHs) in the early Universe challenges our understanding of black hole accretion and its interplay with the galactic environment. We present new results from the VESTRAL suite of zoom-in cosmological simulations evolved to $z \approx 5.5$, featuring a multiphase interstellar medium (ISM) down to 10~K, star-by-star stellar evolution and feedback, and intermediate mass black holes seeded at $\sim$1000 solar masses without repositioning nor prescriptions for dynamical friction. When adopting a Bondi-Hoyle-Lyttleton gas accretion model evolved self-consistently, the growth of SMBHs at early times is limited in VESTRAL: most black holes remain close to their initial seed mass. Using the resolved gaseous and stellar environments of these simulations as a framework, we test alternative seeding, positioning, and accretion models in post-processing to gain insight into the physical conditions required for rapid SMBH growth. By construction, these models neglect mergers and the evolving effects of SMBH accretion and feedback on the gas supply, and are therefore exploratory. Increasing seed masses, repositioning black holes to galaxy centers, or neglecting relative gas velocities enhances growth in only a small subset of cases. In contrast, torque-driven, accretion disk, and stellar-disruption models ``beyond'' Bondi would allow black holes to reach $M_\mathrm{BH} ~\sim 10^{7} \: \mathrm{M}_\odot$ within the first billion years in galaxies with $M_\mathrm{stellar} \sim 10^{5} - 10^{9} \: \mathrm{M}_\odot$, with super-Eddington episodes shortly after seeding, but the outcomes depend strongly on the adopted parameters. These pathways for early black hole growth can inform future implementations of SMBH accretion in simulations.

</details>

### [A paucity of low-mass black holes in Gaia DR4 binaries](https://arxiv.org/abs/2612.15148)
*Qing-Cang Shui, Xiao-Tian Xu, Thomas A. Baycroft et al.* · `astro-ph.SR` · arXiv:2612.15148v1 · relevance 0.16

- **In one sentence**: Using astrometric and spectroscopic orbits from Gaia DR4, the authors map the mass distribution of 1,899 vetted candidate compact companions to main-sequence stars and report an empty interval between about 2.3 and 6.4 solar masses.
- **In plain words**: Stars that end their lives as very dense remnants, either neutron stars or black holes, come in a range of masses, and astronomers want to know whether there is a missing range between the heaviest neutron stars and the lightest black holes. This paper uses the Gaia space telescope's fourth data release to track the wobble of ordinary stars orbiting unseen companions. Among 1,899 vetted systems, which include the high-confidence Gaia black holes, the companion masses show a clear gap from about 2.3 to 6.4 solar masses.
- **Why it matters**: A mass gap constrains how supernovae form compact remnants, so a clean empty interval matters for those models. The authors note that it overlaps a gap previously inferred from X-ray binaries, but the text offers only two possible explanations, so the cause remains open.
- **Background needed**: - Compact remnants: neutron stars and black holes are what remain after a massive star's core collapses.
- Mass gap: a range of masses with few or no observed objects, which would suggest a sharp dividing line in how remnants form.
- Astrometric and spectroscopic orbits: measured wobbles of a star's position on the sky and of its light's Doppler shifts, from which an unseen companion's mass can be inferred.
- Main-sequence primary: an ordinary, hydrogen-burning star like the Sun that the compact companion orbits.
- X-ray binaries: systems where a compact object pulls gas from a companion star and glows in X-rays; these are the earlier source of the proposed gap.
- Natal kick: a push given to a newborn compact object during its formation, which can break it free from its binary partner.
- Gravitational waves: ripples in spacetime from merging compact objects, one of which may fall in the gap. · level: research-level

<details><summary>Original abstract</summary>

How massive stars form black holes at the end of their lives remains an open question in stellar astrophysics. Measuring the mass function of black holes can provide important insights into this issue. In particular, observationally determining to what extent neutron stars and black holes are separated by a mass gap would place strong constraints on models of core-collapse supernova. A preliminary mass gap between neutron stars and black holes, from 2.5 to 5 solar masses, has emerged from X-ray binary studies, while gravitational-wave observations reveal one object that might populate this gap. Here we use astrometric and spectroscopic orbits from the Gaia Data Release 4 to trace the mass spectrum of candidate compact companions around main-sequence primaries. Our vetted sample of 1,899 binaries, which encompass the high-confidence Gaia black holes reported by Gaia Collaboration, exhibit a clear and empty gap from ~2.3 to ~6.4 solar masses. This interval substantially overlaps the mass gap inferred from low-mass X-ray binaries. We conclude that either stellar evolution only produces black holes above ~5 solar masses, or lowerer-mass black holes are produced but receive strong natal kicks that unbind them from binaries.

</details>

## Exoplanets and planetary science

### [Comment on "No Significant Rotation of the Spiral Structure in the IM Lup Protoplanetary Disk"](https://arxiv.org/abs/2612.13800)
*Tomohiro C. Yoshida, Hideko Nomura, Kiyoaki Doi et al.* · `astro-ph.EP` · arXiv:2612.13800v1 · relevance 0.17

- **In one sentence**: A comment on a dispute over whether spiral arms in the IM Lup protoplanetary disk rotate with the local Keplerian (orbital) speed, reporting that the disk geometry assumed strongly affects the inferred pattern speeds while most geometries still support Keplerian rotation.
- **In plain words**: Young stars are often surrounded by disks of gas and dust, and some disks show spiral arms. Earlier work claimed these spiral patterns move around the star at the speed expected for material orbiting at its local distance, and a later reanalysis argued that this was an artifact of how the disk shape was modeled. This comment repeats the original method using several other assumed disk shapes and finds that the answer does depend on that assumption, but that nearly all of the shapes proposed so far still show the spirals moving at orbital speed.
- **Why it matters**: It bears on whether spiral arms in planet-forming disks are driven by something that makes them move with the gas, such as an embedded planet, which matters for how planets may form. The text does not establish which side of the dispute is correct, and the result depends on modeling choices.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets can form.
- IM Lup: a specific young star whose disk was observed with radio telescopes (ALMA).
- Spiral structure: curved arm-like patterns in the disk's dust brightness.
- Pattern speed: how fast a spiral pattern rotates around the star, compared with the speed of orbiting material.
- Keplerian rotation: the orbital speed expected for material at a given distance from the star, which falls off with distance.
- Disk geometry: assumed tilt and shape of the disk on the sky; errors here can shift the inferred speeds.
- Comment/reply: a short published critique of an earlier paper, followed by a reanalysis of the same data. · level: research-level

<details><summary>Original abstract</summary>

Time-domain analysis of protoplanetary disk structures provides insights into the physical processes operating in disks. Yoshida et al. (2025) reported the detection of winding motion of spiral structures in the dust continuum disk around IM Lup and found that the inferred pattern speeds were consistent with local Keplerian rotation. Recently, Hiraide et al. (2026) reanalyzed the same observations using different disk geometries, found that the inferred spiral pattern speeds are consistent with zero within the uncertainties, and concluded that the previously inferred Keplerian rotation was an artifact. Here we perform an additional analysis using different geometries and the same method as in the original study. We confirm that the inferred pattern speed profiles depend non-negligibly on the adopted geometry. However, we find that almost all previously suggested geometries still support Keplerian rotation of the spirals.

</details>

### [Euclid: Asteroid and comet detections from the Euclid Ecliptic Survey](https://arxiv.org/abs/2612.13845)
*M. P\"ontinen (Department of Physics, P.O. Box 64, University of Helsinki et al.* · `astro-ph.EP` · arXiv:2612.13845v1 · relevance 0.13

- **In one sentence**: Using the Euclid space telescope's Ecliptic Survey (149 visits in December 2023), the authors test a StreakDet-based pipeline on real images, detecting 16,292 tracklets of which 11,992 match 2,720 known solar system objects, and report completeness, astrometric and photometric performance, and visible-to-near-infrared taxonomic classes for 991 previously unclassified known objects.
- **In plain words**: The Euclid space telescope was built mainly to map distant galaxies, but for one week it also looked along the plane of the solar system, where many asteroids and some comets lie. This paper describes a computer program that finds the faint moving streaks these objects leave across a set of images and links them into short tracks. Most of the tracks matched objects already catalogued, and about 4,300 did not match any known object, which are fainter on average.
- **Why it matters**: It shows that a wide-field space survey not designed for solar system work can still yield useful asteroid detections and colour data, including for many objects that had no classification before. The text reports that the links between visits span only about a day, so orbits cannot yet be well constrained; the wider value for future surveys is a judgement the text does not fully spell out.
- **Background needed**: - Asteroids are rocky bodies orbiting mainly between Mars and Jupiter (the main belt); comets are icy bodies that can develop glowing tails.
- The ecliptic is the flat plane in which the planets orbit the Sun; asteroids cluster near it.
- A streak is the trail a moving object leaves when a camera exposure is long enough that the object moves during it.
- A tracklet is a short chain of detections of the same moving object across a few exposures from one visit.
- Completeness is the fraction of real objects of a given brightness that the pipeline actually finds.
- Magnitude is a brightness scale where larger numbers mean fainter objects.
- Taxonomic class is a grouping of asteroids by surface colour, which hints at composition.
- VIS and NISP are Euclid's visible-light and near-infrared instruments. · level: research-level

<details><summary>Original abstract</summary>

Euclid spent a week in December 2023 observing the asteroid-rich ecliptic, which the Euclid Wide Survey avoids. We used the 149 visits of the Euclid Ecliptic Survey to test a StreakDet-based detection pipeline optimised on simulated images. In raw images we reduced ourselves, the pipeline detects the streaks of moving objects and links those from three or four exposures of a visit into a tracklet. Of the final 16 292 tracklets, 11 992 belong to 2720 known objects, nearly all main-belt asteroids but including near-Earth asteroids, Hildas, and a comet. The other 4300 match no known object and are 1.4 mag fainter in median magnitude. VIS magnitudes come, where available, from aperture photometry of the short exposures, since raw StreakDet magnitudes are typically 0.35 mag fainter. For known objects with precise predictions and usable trails in three or more exposures, the fitted completeness per visit is 96% for bright objects and decreases to 50% at a predicted V magnitude of 24.02 overall and 23.32 for objects faster than 50 arcsec h$^{-1}$. With our VIS epochs corrected for a start-up delay, positions agree with ephemerides on average, and the positional repeatability of single streaks is 35 mas along and 13 mas across the direction of motion. Tracklets linked between visits give arcs of at most about a day, too short for well-constrained orbits. Visible-to-near-infrared colours from VIS and NISP, the latter corrected for a non-stationary flux bias from onboard processing (about 0.2 mag for bright asteroids), give 991 previously unclassified known objects taxonomic classes whose main-belt distribution agrees with previous surveys. Streak detection optimised on simulations works on real VIS images, with losses near CCD quadrant edges, but the linking needed retuning against diffraction spikes, after which a visual review removed the remaining 0.13% of all tracklets as false positives.

</details>

## High-energy astrophysics

### [Disk formation and the lifetime of stars hosting small black holes](https://arxiv.org/abs/2612.13834)
*Nicolas Esser, Peter Tinyakov* · `astro-ph.HE` · arXiv:2612.13834v1 · relevance 0.21

- **In one sentence**: Analytic study of how accretion onto a small black hole inside a main-sequence star forms a disk, comparing a static black hole with one moving through the stellar core as a dynamically captured primordial black hole.
- **In plain words**: The paper asks what happens when a tiny black hole sits inside a Sun-like star and slowly eats it from the inside. If the black hole stays still and only tiny friction within the star moves angular momentum around, a swirling disk forms only once the black hole reaches about 10^22 grams, and that disk slows the feeding enough to delay the star's destruction by at least about 10 million years. If the black hole moves through the star, as a captured primordial black hole would, the disk only forms at much larger masses (around 10^26 grams), and the delay mostly disappears.
- **Why it matters**: It bears on whether stars could survive hosting primordial black holes, a hypothesized class of early-universe objects sometimes proposed as dark matter. The authors conclude that stars capturing asteroid-mass primordial black holes are inevitably destroyed on the basic Bondi timescale, which, if correct, would constrain that idea; the text does not show how robust this conclusion is to other assumptions.
- **Background needed**: - Main-sequence star: a star in the stable, hydrogen-burning phase of its life, like the Sun.
- Primordial black hole: a black hole formed in the early universe rather than from a collapsed star; asteroid-mass ones weigh roughly a small asteroid's worth of mass but are squeezed into a tiny size.
- Accretion: the gradual falling of surrounding gas onto an object.
- Bondi rate: a standard estimate of the maximum rate at which a compact object can capture gas from its surroundings, set by its mass and the gas conditions.
- Accretion disk: a rotating, flattened ring of gas that forms when the falling material has enough angular momentum (spin) that it cannot fall in directly; a disk slows the inflow.
- Angular momentum transport and viscosity: how gas shares out its spin so material can drift inward; here only microscopic viscosity is considered in the core. · level: research-level

<details><summary>Original abstract</summary>

We study accretion onto small black holes inside main-sequence stars, focusing on the role of stellar rotation. We first consider a static black hole at the center of the star. If microscopic viscosity is the only mechanism for angular momentum transport in the stellar core, we find, in agreement with previous work, that an accretion disk forms once the black hole reaches a mass $m\gtrsim10^{22}\text{ g}$. The disk lowers the accretion rate below the Bondi rate, delaying stellar destruction by $\gtrsim10^7$ years. We then consider the effect of the black hole's motion within the star, as expected for a dynamically captured primordial black hole. In this case, the angular momentum of the accreted matter with respect to the black hole is reduced, pushing the onset of disk formation to significantly higher masses $m\gtrsim10^{26}\text{ g}$. At such masses, the disk no longer causes any significant delay. We conclude that stars capturing asteroid-mass primordial black holes are inevitably destroyed on a Bondi timescale.

</details>

### [Probing Planets Around Fast Radio Burst Sources through Diffraction](https://arxiv.org/abs/2612.14589)
*Yu-Chen Huang, Song-Bo Zhang, Zi-Gao Dai* · `astro-ph.HE` · arXiv:2612.14589v1 · relevance 0.20

- **In one sentence**: A theoretical study showing that diffraction of a compact fast radio burst by an opaque planet along the line of sight can produce periodic spectral fringes whose spacing varies with orbital phase, offering a possible way to detect AU-scale planets around FRB sources.
- **In plain words**: Fast radio bursts are brief, very bright flashes of radio waves from distant galaxies. The paper asks whether a planet passing in front of such a source could be detected by how it bends and scatters the radio waves, rather than by simply blocking them. The authors report that, under the right conditions, the burst still gets through as a pattern of evenly spaced bands in its spectrum, and that the spacing of these bands changes as the planet orbits.
- **Why it matters**: If observed, this pattern would give a new way to find planets at distances of about an astronomical unit from a source far outside our galaxy, and it could help distinguish planets from other causes of spectral modulation. The text does not show any actual detection, and the authors themselves say such events are expected to be rare, so the practical payoff remains uncertain.
- **Background needed**: - Fast radio burst (FRB): a millisecond-long pulse of radio waves from an extragalactic source, thought to come from compact objects such as neutron stars.
- Geometric optics vs. wave optics: geometric optics treats light as rays that cast sharp shadows; wave optics accounts for waves bending around edges (diffraction), which can let signal reach regions a ray picture would call dark.
- Diffraction fringes: alternating bright and dark bands produced when waves pass an edge or obstacle; here they appear as bands across radio frequency.
- Spectral fringes: the pattern of brightness versus radio frequency in the received signal.
- AU (astronomical unit): the average Earth–Sun distance, used here as the scale of the orbit.
- Magnetosphere: the magnetic field region around a neutron star; the paper suggests a compact emission site would lie within it.
- Occultation: an object passing in front of a source and blocking it. · level: research-level

<details><summary>Original abstract</summary>

Fast radio bursts (FRBs) are extragalactic coherent radio transients with very small emission sizes, which make them excellent probes of wave-optics phenomena during propagation. In this work, we investigate the diffraction of an FRB signal by an opaque object along the line of sight and demonstrate that this wave-optics effect can be sensitive to planets at AU-scale distances from the FRB source. An FRB occulted by a planet would be invisible in the geometric-optics picture. However, in the wave-optics regime, diffraction can allow the signal to remain detectable and produce highly periodic spectral fringes with a constant frequency spacing. As the planet orbits its host, the fringe spacing is expected to vary with the orbital phase, which provides a distinctive signature that can be used to identify planetary occultations and distinguish them from other mechanisms of spectral modulation. We also discuss how to infer the size of the planet and the orbital radius from the observed fringes. For this diffraction signature to be observable, the FRB emission region must be sufficiently compact, potentially pointing to an emission site well within the magnetosphere of a neutron star. Although such events are expected to be rare, their detection in the future could provide valuable insights into the formation and evolutionary history of FRB progenitors.

</details>

## Stars and the Sun

### [Ultramassive white dwarf models for asteroseismology](https://arxiv.org/abs/2612.15407)
*Francisco C. De Ger\'onimo, Alejandro H. C\'orsico, Pilar Gil Pons et al.* · `astro-ph.SR` · arXiv:2612.15407v1 · relevance 0.10

- **In one sentence**: The paper presents two new evolutionary model grids of ultra-massive white dwarfs (above about 1.05 solar masses) with oxygen-neon or carbon-oxygen cores, built with the LPCODE code and including time-dependent element diffusion and phase separation during crystallization, to support asteroseismic tests of their interior composition.
- **In plain words**: White dwarfs are the dense, burned-out cores of old stars, and the heaviest ones may have cores made of oxygen and neon, of carbon and oxygen, or of a mix of these. The authors built large sets of computer models covering masses from about 1.05 to 1.29 times the Sun's mass, for both core types. These models are meant to be compared with the pulsations (wobbles in brightness) of such stars, which can reveal what is inside them.
- **Why it matters**: The core composition of these stars is debated, and it hints at which evolutionary paths produced them. The text argues that asteroseismology (reading internal structure from pulsation patterns) is the strongest available test, which makes an updated set of reference models useful to observers studying ultra-massive ZZ Ceti stars; the text does not report a direct comparison with observations.
- **Background needed**: - White dwarf: the dense leftover core of a star that has stopped fusing fuel, roughly Earth-sized but with about a Sun's worth of mass.
- Ultra-massive white dwarf: one heavier than about 1.05 times the Sun's mass; these form from more massive progenitors and can crystallize.
- ZZ Ceti star: a pulsating white dwarf whose brightness varies over minutes.
- Asteroseismology: inferring a star's interior structure from the frequencies of its oscillations, much as seismology uses earthquake waves.
- Core composition: oxygen-neon (ONe), carbon-oxygen (CO), or a hybrid carbon-oxygen-neon (CONe).
- Evolutionary model grid: a table of simulated stars over a range of masses and hydrogen amounts, used to match observations.
- Element diffusion and phase separation: slow sinking of heavier elements and separation of chemical species as the core freezes; these change the internal structure. · level: research-level

<details><summary>Original abstract</summary>

The composition of ultra-massive white dwarfs (UMWD, MWD > 1.05M) has been subject of debate in recent years. These objects can emerge from distinct progenitor channels, leading to cores composed of either oxygen-neon (ONe), carbon-oxygen (CO), or even a hybrid carbon-oxygen-neon (CONe) composition. By means of asteroseismology, it would be possible to discern the internal composition of pulsating white dwarfs, thus differentiating their origins. Therefore, the development of an extended range of robust numerical models with up-to-date input physics that encompass the possible interior compositions is essential to disentangle their chemical structure and, in consequence, its diverse evolutionary pathways and origins. We present two extended grids of fully evolutionary UMWD models designed for asteroseismic studies. Our goal is to provide a theoretical framework to characterize the growing population of ultra-massive ZZ Ceti stars identified primarly through dedicated ground-based photometric campaigns. We focus on disentangling the differences between ONe and CO core compositions. We computed evolutionary sequences for stellar masses between 1.05 . MWD/M 1.29 and total hydrogen content in the range 10-11 . MH/MWD . 10-6 , for both CO- and ONe-core compositions using the LPCODE stellar evolutionary code, incorporating a self-consistent treatment of crucial physical processes such as time-dependent element diffusion and phase separation during core crystallization. These updated models provide a substantial improvement over existing ones, offering a denser and updated grid of in the case of the ONe-core composition and a completely new grid for CO-core compositions, resulting from a rotating progenitor scenario. Our results highlight that asteroseismology remains the most powerful tool for probing the internal composition of these stars.

</details>

### [The environment and nature of MWC 656 in Gaia DR4](https://arxiv.org/abs/2612.15447)
*P. Gandhi (Univ. Southampton), C. S. Stalin, S. Muneer et al.* · `astro-ph.HE` · arXiv:2612.15447v1 · relevance 0.06

- **In one sentence**: Using Gaia DR4 astrometry and spectroscopy, the paper argues that a nearby A0V star about 18 arcsec from the X-ray-emitting post-interaction Be binary MWC 656 is probably a physical companion, and constrains the inner binary's astrometric orbit under stripped-companion and black-hole scenarios.
- **In plain words**: The paper studies MWC 656, a pair of stars where a hot, fast-spinning star has interacted with a companion and now emits X-rays. While checking it, the authors noticed a third star about 18 arcseconds away that seems to move through space in the same way and sits at about the same distance. Their checks suggest this star is probably physically bound to the system, and the wobble of the inner pair is too small to tell whether the hidden companion is a leftover star or a black hole.
- **Why it matters**: It matters for working out what kind of object sits in this X-ray binary, and the chance-alignment estimates are a careful way to test whether a nearby star is really a companion. The text does not show wider implications beyond this system, and the inner-orbit limits are upper bounds rather than measurements.
- **Background needed**: - Be star: a rapidly spinning, hot massive star that sheds a disc of gas.
- Binary system: two stars orbiting each other; a "post-interaction" binary has already exchanged mass.
- X-ray emission: high-energy light from hot gas, often from a compact companion.
- Gaia: a European space telescope that measures star positions, distances (parallax) and sideways motion (proper motion) very precisely.
- Parallax and proper motion: used together to test whether two stars share a distance and move together.
- Chance alignment: the chance that an unrelated star just happens to lie nearby on the sky.
- Radial velocity: speed along the line of sight, measured from spectra.
- Astrometric orbit: a tiny wobble of a star's position on the sky caused by an unseen companion; "mas" means milliarcseconds.
- Sigma (σ): a measure of how many standard errors apart two values are. · level: research-level

<details><summary>Original abstract</summary>

During an investigation of the nature of the X-ray-emitting post-interaction Be binary MWC 656, we serendipitously identified a candidate tertiary star at an angular separation of $\approx$18 arcsec with very similar parallax as well as proper-motion magnitude and direction. Spectroscopic follow-up classifies this as a likely A0V star with a spectroscopic distance and mean radial velocity compatible with MWC 656. The catalogue parallaxes differ by $2.6\sigma$, but calibration against a sample of known visual binaries shows this tolerance to be within astrometric systematic uncertainties. Field densities give a chance-alignment probability of up to $9\times10^{-5}$ for a similarly bright astrometric match within 18 arcsec, and only two of 1002 displaced search positions yield an equally good match for fainter candidates. These facts together favour a physical association. At a common distance of 1.98 kpc, the projected separation is $3.5\times10^4$ au and the relative transverse speed is $0.49\pm0.05$ km s$^{-1}$ (formal error). For the adopted mass and measured transverse speed, binding requires an absolute radial-velocity difference below 0.57 km s$^{-1}$, beyond the precision of current spectra. We find some evidence for a wide and sparse co-moving population around MWC 656. For the inner binary, the 95 per cent upper limit on the photocentre orbit is 0.061 mas at the 59-d period, consistent with a stripped companion. In an alternative black-hole companion scenario, the predicted 0.120-mas orbit of the representative model exceeds the upper limit of the astrometric-orbit fits.

</details>

## Chemical physics

### [Training on sampled conformations brings learned Poisson-Boltzmann solvation to molecular dynamics](https://arxiv.org/abs/2612.14467)
*Yongxian Wu, Junhao Liu* · `q-bio.BM` · arXiv:2612.14467v1 · relevance 0.15

- **In one sentence**: DynaPB trains a learned correction on top of generalized Born solvent models, using Poisson-Boltzmann solutions for protein structures and GB-sampled conformations, so that conformational energy differences and forces track Poisson-Boltzmann more closely in molecular dynamics.
- **In plain words**: Simulations of proteins in water need a fast way to estimate how the surrounding solvent affects the molecule's energy. The accurate method, Poisson-Boltzmann, is too slow to run at every step, so faster approximations are used, but they can be inaccurate. This paper shows that a learned model trained only on single structures does not beat the faster approximation at comparing energies between shapes, and it proposes a model trained on sampled shapes that does.
- **Why it matters**: Molecular dynamics depends on energy differences and forces rather than absolute energies of single snapshots, so the paper targets the quantity that actually drives simulations. The reported speedup and energy conservation in short runs suggest practical value for implicit-solvent simulation, though the text does not establish performance beyond the 14 test systems described.
- **Background needed**: - Poisson-Boltzmann (PB): a physics equation giving the electrostatic energy of a molecule in a salty solvent; accurate but computationally expensive.
- Generalized Born (GB): a cheaper approximation to PB used in simulations; many variants exist.
- Implicit solvent: representing water as a continuous background rather than individual molecules.
- Molecular dynamics: computer simulation of how atoms move over time by repeatedly computing forces from energies.
- Conformation: a particular 3D shape a molecule can adopt.
- Energy conservation: in a good simulation without external input, total energy should stay roughly constant; drift signals numerical errors.
- Generalization: performance on systems not seen during training, as tested here. · level: research-level

<details><summary>Original abstract</summary>

Solving the Poisson-Boltzmann (PB) equation at every step of molecular dynamics is too costly, so implicit-solvent simulations typically use generalized Born (GB) approximations. Learned models predict PB energies of single structures, but dynamics depends on energy differences between conformations and on forces. Agreement on single structures is not enough: models trained on them were not closer to PB than GB in conformational energy differences on any of 14 test peptides and proteins. DynaPB instead anchors a learned correction on GB and trains it on PB solutions for protein structures and GB-sampled conformations. On the same systems, none seen in training, it was closer to PB than each of 11 GB variants in conformational energy differences and forces, conserved energy in short simulations and, on a GPU, was a median of 417 times faster per evaluation than serial PB on one CPU core.

</details>

### [Molecules in Neutron-Star Magnetic Fields from a Magnetic Green's Function in Multiresolution Analysis](https://arxiv.org/abs/2612.14894)
*Armen Harutyunyan, Florian A. Bischoff* · `physics.chem-ph` · arXiv:2612.14894v1 · relevance 0.11

- **In one sentence**: A multiresolution-analysis Green's function method for Hartree–Fock calculations extends electronic-structure treatment of H2 and H3 molecules to neutron-star-strength magnetic fields (above 10^12 G), with several Green's function kernel choices compared for gauge-origin invariance.
- **In plain words**: The paper asks how molecules behave when placed in extremely strong magnetic fields, like those near neutron stars, where ordinary calculation methods break down. The authors use a new mathematical technique based on multiresolution analysis, which represents functions at several zoom levels, to compute the electronic structure of hydrogen molecules (H2 and H3) across a wide range of field strengths. They report that their results reach micro-Hartree accuracy and that the energies do not depend on the choice of coordinate origin, though the text does not give a broader verdict on the physics.
- **Why it matters**: Molecules in strong fields matter for modelling neutron-star atmospheres and spectra, and the paper claims to extend the feasible field strengths by several orders of magnitude. The text does not show how these results compare with other methods or observations, so their wider significance for astrophysics is not established here.
- **Background needed**: - Molecules are bound groups of atoms whose electrons are described by quantum mechanics.
- Hartree–Fock is a standard approximate method that treats each electron as moving in the average field of the others.
- A magnetic field changes how electrons move; the kinetic-energy term includes the vector potential A, which depends on the choice of coordinate origin (gauge).
- A Green's function is a mathematical tool that solves an equation by inverting an operator; here it inverts the magnetic kinetic energy.
- Multiresolution analysis (MRA) represents functions with adjustable precision across scales, giving a controlled accuracy threshold.
- B0 is the atomic unit of magnetic field strength (about 2.35 × 10^5 T); 10^12 G is about 425 B0.
- Neutron stars have surface fields around 10^12 G and above, which is why such fields are of astrophysical interest. · level: research-level

<details><summary>Original abstract</summary>

The electronic structure of molecules in a magnetic field of more than $B=10^{12}\,\text{G} = 425\,B_0$ is computed using a new Green's function approach in multiresolution analysis (MRA) in the Hartree--Fock formalism, extending the treatable field strengths by several orders of magnitude. No specific structure or orientation, e.g. along the magnetic field, of the molecule is required. The results are shown to have \si{\micro\hartree} accuracy. We determine the potential energy surface of triplet $\mathrm{H}_2$ at $1$, $10$, and $100\,B_0$ and the equilibrium geometries of quartet $\mathrm{H}_3$ from $1$ to $1000\,B_0$. The Green's function ansatz inverts the magnetic kinetic energy $\pi^2/2m$ with $\pi = p + eA$ to solve the integral Hartree--Fock equation. Different kernels for the Green's function are derived and discussed: the bound-state Helmholtz kernel inverts on only the canonical kinetic energy operator $p^2/2m$, the Mehler kernel includes the diamagnetic, harmonic potential, and two magnetic kernel variants also include the Zeeman term. All kernels give gauge-origin invariant energies up to the precision threshold of MRA.

</details>

## Materials science

### [Microscopic Origin of Avoided Crossings and Tunable Spin Hall Response in Bilayer Altermagnet Ni2I4](https://arxiv.org/abs/2612.14883)
*Ajit Singh Jhala, Poorva Singh* · `cond-mat.mtrl-sci` · arXiv:2612.14883v1 · relevance 0.14

- **In one sentence**: First-principles and symmetry-constrained tight-binding study of bilayer Ni2I4, a compensated A-type altermagnet, tracing its nonrelativistic spin splitting to interlayer hybridization and reporting a spin Hall response that is tunable via Fermi level, strain-like layer-separation changes, and spin-orbit coupling.
- **In plain words**: This paper studies a two-layer nickel iodide material whose magnetic moments cancel out overall but still split electron energies in a direction-dependent way, a class called altermagnets. The authors used computer simulations of the electronic structure, a symmetry analysis, and a simplified model to find where the energy bands cross or avoid crossing, and they traced those features to coupling between the two layers. They also report that a spin Hall response, a sideways flow of spin, can be finite even though a normal sideways charge-type response is forbidden by symmetry, and that it grows when the Fermi level is lowered.
- **Why it matters**: Altermagnets are an active topic because they may allow spin-dependent electronic effects without a net magnetization, which could matter for spintronics. This paper links a specific material's band features to interlayer coupling and to a tunable spin Hall response, but the text alone does not show how large the effect would be in experiments or whether it would be practically useful.
- **Background needed**: - Antiferromagnet: neighboring magnetic moments point in opposing directions so the net magnetization is near zero.
- Altermagnet: a magnetic class where opposite spins have different electron energies in some directions, despite zero net magnetism.
- Spin-orbit coupling (SOC): an interaction linking electron spin to its motion, which can produce relativistic effects.
- Spin Hall effect: a flow of spin transverse to an applied electric current; anomalous Hall effect is the analogous charge response.
- Band structure and avoided crossing: energy levels versus momentum; two bands that would cross instead repel and split apart.
- Tight-binding / Slater-Koster model: a simplified model of electron hopping between atomic orbitals, fitted to computed results.
- Wannier functions: localized orbital-like basis used to compute transport properties. · level: research-level

<details><summary>Original abstract</summary>

We investigate bilayer Ni2I4 as a compensated A-type altermagnet using first-principles calculations, spin-group symmetry analysis, and a symmetry-constrained multiorbital Slater-Koster model. First-principles total-energy calculations reveal that the A-type antiferromagnetic (AFM) configuration is energetically favored among the magnetic configurations considered. In the absence of spin-orbit coupling (SOC), the antiunitary spin-group operation TC2(110) enforces degeneracy along the Gamma-M diagonals of the Brillouin zone while allowing nonrelativistic spin splitting along Gamma-X and Gamma-Y. Along these spin-split directions, orbital-resolved first-principles calculations reveal avoided crossings involving hybridized Ni 3d_xy, 3d_xz, and 3d_yz states and I 5p_x and 5p_y states. A Slater-Koster model fitted to the Gamma-X dispersion reproduces the avoided crossings, while the corresponding Gamma-Y bands follow from symmetry without independent refitting. The avoided crossings originate from interlayer hybridization. Staggered exchange modifies the orbital character of the electronic states, producing different effective couplings and unequal gaps in the two spin channels. We verify the interlayer origin of the gaps by varying the interlayer hopping strength in the tight-binding model and the layer separation in first-principles calculations. Compression enhances the spin-resolved gaps, while increasing the layer separation suppresses them. With SOC, the relativistic magnetic symmetry forbids a net linear anomalous Hall response while allowing a finite spin Hall response. Wannier-based calculations show that the spin Hall conductivity sigma_xy is strongly enhanced upon lowering the Fermi level.

</details>

### [A large language model mined database of defect levels in semiconductors](https://arxiv.org/abs/2612.14243)
*Md Habibur Rahman, Yi Yang, Arun Mannodi-Kanakkithodi* · `cond-mat.mtrl-sci` · arXiv:2612.14243v1 · relevance 0.14

- **In one sentence**: The paper presents DefectLevelDB, a database of 32,118 point-defect energy levels in 446 semiconductors, collected from 1,256 papers and published datasets using large language models and cross-checked against a manual sample of 130 levels from 26 papers.
- **In plain words**: Semiconductors, the materials inside computer chips and solar cells, contain tiny flaws or impurities that can hold or release electric charge, and their energy levels are often reported in papers in incompatible ways. The authors used AI language models to read about 1,256 papers and datasets and gather 32,118 of these reported levels into one searchable database, recording how each value was obtained. A manual check of 130 entries against their sources was used to test the extraction.
- **Why it matters**: Putting scattered, inconsistently reported defect data into one comparable format could help researchers match measured signals to candidate defects and choose dopants, though the text does not report how accurate the database is beyond the manual check of 130 levels. Its practical value depends on how reliable those extracted records are, which the summary alone cannot establish.
- **Background needed**: - Semiconductors conduct electricity only under certain conditions; their behaviour is tuned by adding impurities (dopants) and by natural crystal flaws (point defects).
- A defect "level" is an energy position within the band gap (the forbidden energy range) where a defect can capture or release a charge carrier (electron or hole).
- Band gap and band edges are reference energies needed to compare levels across materials.
- Levels can come from calculations (e.g., first-principles simulations) or experiments, and the methods differ, which makes direct comparison hard.
- Large language models are AI systems that read and extract text; here they were used to pull data from papers, with a second set of models re-reading the sources independently. · level: research-level

<details><summary>Original abstract</summary>

Point defects can supply charge carriers or trap them in semiconductors. However, published defect levels are difficult to compare because studies use different calculation methods, band gaps, energy references, and defect labels. Here, we present \texttt{DefectLevelDB}, a database of 32,118 defect levels from 1,256 papers for 446 semiconductors, including 1,712 experimental levels. Each record links the reported energy to its reference band edge, band gap, calculation or measurement method, charge states, and the passage or table cell of the source from which it was read. We used Opus~5.0 to collect the levels from papers and published datasets, and four additional models, GPT Sol~6.1, Opus~5.5, Muse Spark~1.3, and Fable~5.2, to read every source again without seeing the stored values. A manual check of 130 levels named in 26 papers compared each record with its source. The records are released as data files and a searchable website for comparing calculated and measured levels, finding candidate defects for an experimental signal, and selecting dopants.

</details>

## Soft matter and polymers

### [Field-driven structure formation in colloidal polymers of magnetic nanoparticles](https://arxiv.org/abs/2612.14998)
*Deniz Mostarac, Sofia S. Kantorovich, Philip J. Camp* · `cond-mat.soft` · arXiv:2612.14998v1 · relevance 0.12

- **In one sentence**: Brownian-dynamics simulations with the egg model show how applied magnetic fields drive colloidal polymers of finite-anisotropy magnetic nanoparticles into globular or prolate clusters, and how cluster morphology, internal layering, and polymer persistence length depend on particle anisotropy.
- **In plain words**: Magnetic nanoparticles floating in a liquid can link together into chains and clumps. This study uses computer simulations to show that a magnetic field can trigger these particles to clump together irreversibly, forming either round blobs or stretched-out clusters depending on how strongly the particles attract each other through the surrounding liquid. The authors compare particles with finite, zero, and infinite magnetic anisotropy (how strongly they prefer to line up in one direction) to see which structural features depend on that property.
- **Why it matters**: The text suggests that cluster shape and internal layering are largely insensitive to anisotropy, while chain persistence length and polymer orientation are not, which points to the length scale where finite anisotropy matters. Possible relevance to designing field-responsive magnetic fluids is plausible but not stated in the text, so this is an inference rather than a demonstrated application.
- **Background needed**: - Colloid: tiny particles dispersed in a liquid, too small to settle quickly but large enough to behave as a single unit.
- Magnetic nanoparticle (MNP): a nanoscale magnetic particle; dipole-dipole interaction is the magnetic attraction or repulsion between such particles.
- Anisotropy: a preference for a particular orientation; "zero" means no preference, "infinite" means fully locked to one axis.
- Brownian dynamics: a simulation method that tracks particles jiggling from random thermal motion in a liquid.
- Self-assembly: particles organizing into structures without being manually placed.
- Persistence length: how far a chain keeps its direction before bending, a measure of stiffness.
- Structure factor: a standard measure of spatial ordering, often obtained by scattering experiments.
- Voronoi tessellation: a way of dividing space around each particle into cells to describe its local neighborhood.
- Egg model: a simulation framework for describing particle-based systems; the text does not elaborate further. · level: research-level

<details><summary>Original abstract</summary>

Colloidal polymers of magnetic nanoparticles (MNPs) with finite magnetic anisotropy are studied using large-scale Brownian-dynamics simulations and the egg model. Such systems exhibit enhanced magnetic response relative to conventional magnetic fluids. The MNPs interact via magnetic dipole-dipole and attractive central potentials, the latter mimicking solvent-mediated interactions in the suspension. The dipole-dipole interaction strength is sufficiently low that aggregation is not spontaneous; applied magnetic fields are used to drive and control self-assembly. The colloidal polymers exhibit irreversible, field-induced aggregation to form either globular or prolate clusters, depending on the balance between the magnetic and solvent-mediated interactions. The static structure factor reveals layering in the elongated clusters perpendicular to the field. Voronoi tessellation shows field-induced swelling and that the local environments of the MNPs can be resolved into distinct geometries forming core, shell, intermediate, and surface layers. To determine which structural properties are sensitive to magnetic anisotropy, the results are compared with zero- and infinite-anisotropy limiting cases. The field-induced cluster morphology and particle-level internal structure are largely independent of anisotropy, whereas the persistence length and orientation of the polymers within the clusters are not. These results identify the structural scale where finite anisotropy must be retained.

</details>

### [A critical size for heteroclinic switching in active nematics](https://arxiv.org/abs/2612.13780)
*Zhenlu Cui* · `cond-mat.soft` · arXiv:2612.13780v1 · relevance 0.06

- **In one sentence**: In the two-dimensional Beris–Edwards model of active nematics, a heteroclinic cycle between orthogonal aligned states governs the dynamics between the first instability and chaos, with a parameter-free eigenvalue theory predicting its loss of stability and a critical domain size of 15–87 correlation lengths.
- **In plain words**: Active nematics are materials made of self-propelled units, such as cell layers, bacteria, or cytoskeletal filaments, that start flowing on their own and can become chaotic when driven hard. This paper studies the calm-then-burst regime just before that chaos: the flow alternates between quiet periods and sudden bursts that turn the local alignment by 90 degrees. The authors show that a simple, parameter-free theory based on the eigenvalues of the aligned states predicts when this pattern breaks down, and simulations agree with the predictions.
- **Why it matters**: The text reports that this switching cycle exists only in domains smaller than a critical size, and that noise turns it into nearly periodic switching, which may matter for how confined active materials behave. The text does not establish connections to specific experiments or applications, so the broader relevance is not assessed here.
- **Background needed**: - Active nematics: fluids of elongated units that align locally and generate their own flow (e.g., cell monolayers, bacteria, cytoskeleton).
- Director: the local average direction of alignment; a 90-degree rotation means the alignment turns to a perpendicular direction.
- Beris–Edwards theory: a continuum model combining alignment (order) and flow for such fluids.
- Heteroclinic cycle: a loop of motion passing between unstable saddle-like states, producing alternating quiet phases and bursts.
- Eigenvalues: numbers describing how quickly small perturbations grow or decay near a state; they set stability.
- Correlation length: the typical distance over which alignment is coherent; domain size is measured in these units.
- Period doubling and chaos: a route by which a regular oscillation becomes irregular. · level: research-level

<details><summary>Original abstract</summary>

Active nematics, such as cytoskeletal networks, bacterial suspensions and cell monolayers, flow spontaneously and become chaotic at high activity. What governs the dynamics between the first instability and chaos, and how confinement shapes it, remains poorly understood. Here, in the Beris--Edwards theory of two-dimensional active nematics, we show this regime is governed by a heteroclinic cycle between two orthogonally aligned states: quiescent intervals alternate with bursts rotating the director by $90^\circ$. An exact, parameter-free theory based on the eigenvalues of the aligned states predicts where the cycle loses stability and how the burst period diverges beyond it. Resolved simulations confirm the return-map slope to four digits and the predicted period divergence. Under noise, the cycle turns into nearly periodic switching whose interval grows logarithmically with inverse noise strength, at a rate set by these eigenvalues. The cycle exists only below a critical size of 15--87 correlation lengths, because in larger domains localized shear bands persist up to an intrinsic activity. Contractile activity gives a cycle born at onset, and a box with free-slip walls also supports one; both are limited by transverse eigenvalues. Beyond the cycle, period doubling leads to chaos whose unstable directions multiply with domain size.

</details>

## AI for chemistry and materials

### [Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.14588)
*Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma et al.* · `cond-mat.mtrl-sci` · arXiv:2612.14588v1 · relevance 0.38

- **In one sentence**: The paper proposes building training data for universal machine-learning interatomic potentials from one frozen-phonon configuration per material (atoms displaced along all vibration modes at once, at a temperature set by each material's phonon spectrum) instead of many molecular dynamics snapshots, and reports that the resulting FiTPES-trained MACE model performs comparably to the MD-sampled MatPES model on the tests described.
- **In plain words**: Computer models that predict how atoms push and pull on each other are often trained on data from materials sitting in their most stable shapes, so they underestimate forces when atoms are jiggled away from that shape. The usual fix is to collect many snapshots from simulations of hot, moving atoms, which is expensive. This paper shows that one carefully shaken arrangement per material can give similar results, and that a model trained this way handles unrelaxed candidate materials about as well as a model trained on the snapshot approach.
- **Why it matters**: Generating training data is a major cost in building these models, so a method that needs only one configuration per material could make dataset creation much faster. The text reports comparable accuracy to MatPES on energies, forces, stresses, relaxations and vibrational frequencies, but it is a single preprint and the wider reach of the approach beyond the tested cases is not shown here.
- **Background needed**: - Interatomic potential: a fast formula or machine-learned model that estimates the energy and forces between atoms, standing in for slow quantum calculations.
- Universal model (uMLIP): one model meant to work across many kinds of materials, trained on a large public database.
- DFT (density functional theory): the standard quantum-mechanical calculation used to produce the reference energies and forces.
- Potential softening: the tendency of a model to underestimate restoring forces when atoms are far from their equilibrium positions.
- Phonons: collective atomic vibrations in a crystal; a phonon spectrum describes which vibrations exist and at what frequencies.
- Frozen-phonon method: displacing atoms along vibration patterns in a fixed arrangement to sample non-equilibrium structures.
- Molecular dynamics (MD): simulating how atoms move over time, here used to generate varied atomic arrangements.
- MatterGen: a generative AI model that proposes new candidate materials; the test structures here are unrelaxed outputs from it.
- MACE: a specific neural-network architecture for interatomic potentials. · level: research-level
- Matched keywords: molecular, materials discovery

<details><summary>Original abstract</summary>

Universal machine learning interatomic potentials (uMLIPs) are trained on large databases of density functional theory (DFT) calculations, which are dominated by relaxed structures. uMLIPs trained on such data underestimate the forces on atoms away from equilibrium, an effect known as potential softening. Finite-temperature configurations reduce this softening and are obtained either by rattling the atoms at random or by selecting snapshots from millions of molecular dynamics (MD) steps. In this work, we show that MD sampling can be replaced by a single configuration per material, which we generate with the one-shot frozen-phonon method. The atoms of each material are displaced along all phonon modes at once, at a temperature set from its own phonon spectrum. Using this method, we construct the FiTPES dataset and train a MACE model on it from scratch. To illustrate its use in materials discovery, we test the model on unrelaxed structures from the generative model MatterGen and compare it with the MatPES model, a model fine-tuned on MD-sampled configurations. We find that both models are of comparable accuracy for energies, forces and stresses, relax most structures to the DFT minimum and reproduce DFT vibrational frequencies. The FiTPES model reaches this accuracy after training from scratch on a single configuration per material, which enables the fast generation of training data for uMLIPs.

</details>

### [Beyond Shared Metrics: Learning Target-Aware Metrics for Protein-Ligand Affinity Ranking](https://arxiv.org/abs/2612.14272)
*Kelin Wu, Xin Hong, Jingbo Hu et al.* · `cs.LG` · arXiv:2612.14272v1 · relevance 0.31

- **In one sentence**: The paper proposes DrugLens, which replaces the single shared scoring metric used by protein-ligand retrieval models with lightweight target-specific metrics on top of a shared Lorentz representation space, and reports gains on affinity-ranking, activity-cliff, and few-shot adaptation tests.
- **In plain words**: When drug researchers look for molecules that stick well to a protein, they rank candidate molecules by how strongly each one binds. This paper argues that current models use one fixed way of measuring similarity for every protein, even though different proteins care about different differences between molecules. The authors propose DrugLens, which keeps a shared map of molecules but adds a small, protein-specific scoring rule, and report that it performs better on the tests described in the abstract.
- **Why it matters**: Ranking candidate drugs by binding strength is a core early step in drug discovery, so a better scoring approach could matter if the gains hold up. The text is only an abstract, so the size of the improvement, the benchmarks used, and how the theoretical claim applies in practice cannot be judged from it.
- **Background needed**: - Protein-ligand binding: how strongly a small molecule (ligand) attaches to a target protein; higher affinity is usually better for a drug.
- Affinity ranking: ordering candidate molecules by predicted binding strength for one target.
- Representation learning: training a model to turn molecules and proteins into numerical vectors that capture their properties.
- Scoring metric: the rule that measures how close or relevant two vectors are; a shared metric uses the same rule for all targets.
- Lorentz space: a non-Euclidean geometry used to embed hierarchical or tree-like data; here it is the shared space where embeddings live.
- Activity cliff: a case where a small structural change to a molecule causes a large change in binding strength.
- Few-shot adaptation: adjusting a model to a new target using only a handful of labeled examples (here, five ligands). · level: research-level
- Matched keywords: drug discovery, protein

<details><summary>Original abstract</summary>

Protein--ligand affinity ranking is a fundamental task in drug discovery, where candidate molecules are prioritized according to their relative binding affinity for a given target. Recent protein--ligand retrieval models have substantially improved representation learning, yet they all rely on a shared scoring metric across protein targets. This assumption overlooks the heterogeneous criteria by which different targets distinguish ligand variations. We show theoretically that, as target-specific ranking preferences become increasingly heterogeneous, no single shared metric can simultaneously satisfy all protein targets. Motivated by this insight, we propose DrugLens, a target-aware scoring framework that preserves a shared Lorentz representation space while learning lightweight target-aware metrics through target-conditioned adaptation. Extensive experiments demonstrate that DrugLens establishes state-of-the-art performance on affinity-ranking benchmarks, improves activity-cliff prediction, and efficiently adapts to previously unseen protein targets using only five labeled ligands, highlighting the practical value of target-aware metrics for drug discovery.

</details>

## Biochemistry

### [Measuring Spatially Resolved Metabolic Enzyme Activity in Reproductive Tissues](https://www.biorxiv.org/content/10.64898/2026.12.06.771704v1)
*Carrow, E. L.; Slaughter, M.; Geyer, C. B. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771704 v1 · relevance 0.08

- **In one sentence**: A low-cost histochemical protocol that stains unfixed reproductive tissue sections for oxidoreductase enzyme activity (nitroblue tetrazolium reduced to insoluble formazan, co-labeled with fluorescent markers), demonstrated on lactate dehydrogenase in mouse seminiferous epithelium and adapted to succinate dehydrogenase.
- **In plain words**: Cells in reproductive tissues work differently depending on where they sit and who their neighbours are. This paper describes a simple lab method that colours tissue slices wherever an enzyme is actively working, and then measures how strong that colour is in each region. The authors tested it on mouse testis, looking at an enzyme called LDH, and also on mice that lack one version of that enzyme (LDHC).
- **Why it matters**: Most tools either break tissue apart or measure how much of a molecule is present, not how active an enzyme is in place. The text presents this as a cheaper complement to spatial omics for generating hypotheses about where metabolism happens in tissue; it does not claim it replaces those methods, and the text gives no detail on how well results compare with other techniques.
- **Background needed**: - Enzymes are proteins that speed up chemical reactions; their activity can differ from how much of them is present.
- Oxidoreductase enzymes move electrons between molecules; a dye (nitroblue tetrazolium) changes to a dark insoluble formazan when reduced, which shows where activity is.
- Lactate dehydrogenase (LDH) converts lactate and pyruvate; LDHC is a testis-specific form.
- Succinate dehydrogenase is a second enzyme used to show the method can be adapted.
- Seminiferous epithelium is the tissue in the testis where sperm develop, organised in stages.
- Cryopreservation means freezing tissue so its structure is kept; fluorescent co-labelling marks cell structures for alignment and segmentation.
- Spatial omics maps molecules (genes, proteins) across tissue slices. · level: intermediate

<details><summary>Original abstract</summary>

Reproductive tissues are metabolically heterogeneous, comprising distinct cell populations with physiological states that depend on their spatial organization and interactions with neighboring cells. Current methods for studying cellular metabolism often require tissue dissociation or rely on molecular abundance measurements rather than biochemical activity. Here, we describe a straightforward, low-cost, adaptable histochemical method for spatially resolving oxidoreductase enzyme activity in unfixed reproductive tissues. The method couples substrate-dependent reduction of nitroblue tetrazolium to insoluble formazan with fluorescent co-labeling of cellular or subcellular structures, enabling spatial segmentation and relative quantification of enzyme activity. We describe procedures for cryopreservation of delicate reproductive tissues, endpoint and time-series activity assays, and computational image analysis. Using lactate dehydrogenase (LDH) activity in the mouse seminiferous epithelium as a proof of concept, we demonstrate spatial differences in enzyme activity across spermatogenic compartments and epithelial stages, as well as genotype-associated differences in activity in mice lacking testis-specific lactate dehydrogenase C (LDHC). The method can be readily tailored to investigate alternative oxidoreductase reactions by choosing specific reaction substrates and cofactors. The method's adaptability is demonstrated using succinate dehydrogenase activity staining. This relatively low-cost and straightforward approach provides a practical complement to spatial omics technologies for generating and testing hypotheses concerning the functional metabolic organization of reproductive tissues.

</details>

### [Designed Binders for Therapeutic Modulation of Tau](https://www.biorxiv.org/content/10.64898/2026.12.05.771650v1)
*Liu, C.; Han, H. L.; Axell, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.05.771650 v1 · relevance 0.05

- **In one sentence**: Deep learning-designed compact protein binders that target the aggregation-prone VQIINK and VQIVYK motifs of tau, shown in vitro and in cell models to block and reverse tau fibril formation and enable tau clearance when built into degrader constructs.
- **In plain words**: Tau is a protein that clumps into tangles inside brain cells in Alzheimer's disease and related conditions, and it is hard to target because it has no fixed shape. The researchers used AI-based protein design to build small molecules made of protein that grab two short stretches of tau that drive clumping. The designed binders stuck to tau at nanomolar strengths, slowed clump formation, broke up existing fibrils in test tubes, and helped remove tau when placed in cells.
- **Why it matters**: Tau has been notoriously difficult to drug, so a designed binder that targets its aggregation core is a notable proof of concept. The text reports only lab and cell results, with a single mention of lipid nanoparticle mRNA delivery reducing phosphorylated tau in solution; whether this works in animals or people is not shown here.
- **Background needed**: - Tau: a brain protein that normally stabilizes microtubules but can misfold and clump into fibrils and tangles in Alzheimer's and other tauopathies.
- Hexapeptide motif: a short six-amino-acid sequence that drives clumping; here VQIINK and VQIVYK.
- Intrinsically disordered protein: one that lacks a stable 3D shape, making it hard for drugs to grip.
- De novo protein design: using AI tools to create new protein sequences that bind a chosen target, rather than modifying existing ones.
- Affinity (nM): how tightly a binder holds its target; lower nanomolar numbers mean tighter binding.
- Substoichiometric: working at less binder than tau molecules, which suggests potency.
- PROTAC / bioPROTAC: a molecule that tags a target protein for the cell's disposal machinery; bioPROTAC uses a protein-based version.
- Lipid nanoparticle mRNA: a delivery method that packages genetic instructions so cells make the binder themselves. · level: research-level

<details><summary>Original abstract</summary>

Tau aggregation, a hallmark of Alzheimer's disease and other tauopathies, is driven by two short hexapeptide motifs, VQIINK and VQIVYK, within the microtubule-binding repeat domain. The intrinsic disorder of tau has made high-affinity selective targeting exceptionally difficult. Using deep learning-based protein design, we created compact binders that engage these sequence motifs with affinities ranging from 4 to 65 nM. The designs bind both monomeric tau and mature fibrils, potently inhibit tau fibril formation at substoichiometric ratios and promote disassembly of preformed fibrils in vitro. In cell models, the designs block fibril formation, and when engineered into bioPROTACs, lead to substantial tau clearance. Lipid nanoparticle delivery of binder-encoding mRNA showed reduction of phosphorylated tau in solution. These results establish de novo design as a programmable strategy for targeting the tau aggregation core and provide a foundation for developing next-generation therapeutics across the spectrum of tauopathies.

</details>

## Pharmacology and drug discovery

### [Early assessment of the pro-arrhythmic risk of pre-clinical drugs](https://www.biorxiv.org/content/10.64898/2026.12.06.771753v1)
*Heitmann, S.; Atif, M.; Arjunan, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.06.771753 v1 · relevance 0.06

- **In one sentence**: A proposed early-stage multi-channel cardiac safety assay that uses the "axis of arrhythmia" concept to estimate a drug's pro-arrhythmic risk from its effects on hERG and Cav1.2 channels at a single test concentration.
- **In plain words**: Some drugs have been pulled from the market because they can disturb the heart's electrical rhythm and cause potentially deadly irregular beats. This paper describes a quicker screening method meant for the earliest stage of drug development, when each candidate is tested at only one dose level. The method uses the heart's several ion channels, not just one, to estimate a drug's risk of triggering such rhythm problems.
- **Why it matters**: Drug safety failures for heart rhythm are a costly and serious problem, so a practical way to screen candidates earlier could matter for drug developers and regulators. The text does not report validation results, so how well the method performs is unclear from this summary alone.
- **Background needed**: - The heart beats through electrical signals carried by ion channels, which are protein pores that let charged particles flow across cell membranes.
- Arrhythmia means an irregular heartbeat; some forms can be fatal.
- The hERG channel carries the IKr current, which helps reset the heart cell after each beat (repolarization). Blocking it is a known cause of drug-induced arrhythmia.
- Cav1.2 is a calcium channel that also shapes the heartbeat; the current hERG-only test ignores effects like this that counterbalance hERG block.
- Multi-channel assays test several channels together to better predict risk.
- The "axis of arrhythmia" is a mathematical summary of how a drug shifts the balance between channel effects; its details are not described in the text. · level: intermediate

<details><summary>Original abstract</summary>

Cardiac safety is a major concern for drug developers and regulators. Approximately one quarter of drugs withdrawn from the market between 1990 and 2006 were due to potentially lethal proarrhythmic side-effects. All of those drugs were found to interfere with the repolarization phase of the ventricular action potential by blocking the delayed rectifier potassium current (IKr) which is carried by the human ether-a-go-go related gene (hERG) channel. As a result, international safety guidelines now require drugs to be screened for hERG block prior to conducting clinical trials. Yet the hERG test ignores the contributions of other ion currents that counterbalance IKr. Multi-channel assays thus promise more accurate predictions of proarrhythmic risk, provided they can be applied in a practical manner. In the early stages of development, drug candidates are usually only tested at a single concentration. The present study presents a multi-channel assay which can be used to triage safety screening during the earliest stages of development. It uses the mathematical concept of the axis of arrhythmia to predict the pro-arrhythmic risk of a drug directly from its effect on the hERG and Cav1.2 channels at a single test concentration.

</details>

### [Modulation of NOD2 Activation through Structural Modifications of Muramyl Dipeptide](https://www.biorxiv.org/content/10.64898/2026.12.07.771232v1)
*Ocius, K. L.; Wittle, L.; Chordia, M. D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.07.771232 v1 · relevance 0.05

- **In one sentence**: A medicinal chemistry study that screens a compound library for NOD2 agonists, then systematically modifies the natural agonist muramyl dipeptide (MDP) with lipophilic masking groups, peptide esters, dimerization, and phosphate prodrug masking to tune NOD2 activity and NF-κB signalling, alone and with LPS.
- **In plain words**: The immune system uses a sensor called NOD2 to detect fragments of bacterial cell walls. The natural molecule that activates it, MDP, is a weak drug candidate because it is cleared from the body quickly and has other poor drug-like properties. The authors first screened about 25,000 compounds and found only 72 weakly active hits, then chemically modified MDP itself in a modular set of variants to see which changes adjust how strongly and in what way NOD2 is switched on.
- **Why it matters**: Tuning NOD2 agonists could matter for vaccine adjuvants, cancer immunotherapy, and, according to the authors, disorders involving the central nervous system, though the text does not show results in those settings. The work is a chemistry framework rather than a tested therapy, so its practical significance is still open.
- **Background needed**: - NOD2 is an innate immune sensor inside cells that recognises bacterial peptidoglycan (a sugar-and-peptide mesh that forms bacterial cell walls).
- MDP (muramyl dipeptide) is the smallest natural molecule that activates NOD2.
- NF-κB is a central switch that turns on inflammatory and immune genes when activated.
- LPS (lipopolysaccharide) is a bacterial surface molecule that triggers a separate immune pathway; co-stimulation with LPS was tested.
- Medicinal chemistry terms: 'acylation' adds fatty acid-like groups to sugar hydroxyls to make a molecule more fat-soluble; 'ProTide' is a prodrug strategy that masks a phosphate so it can enter cells, then is released.
- A 'reporter line' is a cell line engineered to produce a measurable signal when the pathway is active. · level: research-level

<details><summary>Original abstract</summary>

Nucleotide-binding oligomerization domain-containing protein 2 (NOD2) is a central innate immune sensor of bacterial peptidoglycan, essential for maintaining intestinal homeostasis and shaping adaptive immunity. Alongside its established roles in vaccine adjuvancy and cancer immunotherapy, the detection of NOD2 agonists within the central nervous system has broadened the range of disorders in which NOD2 pharmacology may be relevant. However, the therapeutic use of muramyl dipeptide (MDP), the minimal natural NOD2 agonist, is constrained by unfavorable pharmacological properties and rapid systemic clearance. A high-throughput screen of a 25,260-compound diversity library against a NOD2 reporter line yielded 72 modestly active hits, none approaching the potency of MDP, which led us to return to structural modification of the MDP scaffold. We then developed a modular chemical library that integrates carbohydrate hydroxyl acylation, peptide esterification, cysteine-enabled dimerization, and ProTide-based phosphate masking to systematically tune NOD2 agonism. Lipophilic masking of MurNAc hydroxyl groups and structural modification of the iso-D-Glu residue modulated NOD2 agonist activity, with the resulting compounds exhibiting distinct effects on NF-{kappa}B signaling and immune responses, particularly during co-stimulation with LPS. Together, these analogs define a framework for tuning the potency and immune output of NOD2 agonists.

</details>

## Computational and systems biology

### [GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)
*Bambini, G.; De Santis, L.; Mascaro, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.07.771939 v1 · relevance 0.19

- **In one sentence**: GRNBench is an open-source framework for reproducibly benchmarking gene regulatory network inference from raw single-cell RNA-seq counts, using held-out reference interactions (CollecTRI) for evaluation across 159 public datasets.
- **In plain words**: Researchers try to work out which genes switch other genes on or off by looking at gene activity measured in individual cells. Different studies process this data and score their results in different ways, so their answers are hard to compare. This paper presents a shared, open toolkit that runs the whole pipeline from raw counts to scoring, and uses it to test many methods on many public datasets.
- **Why it matters**: The main points are that agreement with the reference network varied widely from dataset to dataset, and that comparisons need to span several datasets to be meaningful. The authors suggest a fixed preprocessing step and simple expression-based methods as sensible starting points. The text does not show how these findings carry over to other tools or to practical biology questions.
- **Background needed**: - Gene regulatory network: a map of which genes influence which other genes.
- Single-cell RNA-seq: a method that counts gene activity (transcripts) separately in each cell.
- Raw counts: the unprocessed numbers from sequencing, before cleaning and normalization.
- Preprocessing: cleaning and filtering steps applied before analysis; choices here change results.
- Reference interactions (CollecTRI): a curated list of known gene-gene regulatory links, used as an answer key.
- Held-out evaluation: scoring methods on links not used to choose the pipeline, to avoid overfitting.
- AUPRC and early precision: measures of how well a ranked list of predicted links finds true ones, especially the top-ranked ones.
- Mutual information, GENIE3, co-expression: different ways of scoring whether two genes' activity levels are related; GENIE3 is a tree-based method.
- Cis-regulatory motif prior: DNA sequence evidence that a transcription factor can bind near a gene, used to add information to predictions. · level: research-level

<details><summary>Original abstract</summary>

Benchmarks of gene regulatory network inference from single-cell RNA sequencing differ in how they process the data, use reference interactions and summarize accuracy. GRNBench is an open-source framework that makes these choices reproducible from raw counts to network evaluation. It builds preprocessing pipelines from an evidence-graded knowledge base, gives all methods the same inputs and scores them on reference interactions held out from pipeline selection. Across six preregistered experiments on 159 public datasets, agreement with CollecTRI varied widely across datasets. In a non-blind comparison, a fixed preprocessing pipeline outscored one selected by edge stability, including with added doublets or damaged cells. Among 28 methods run at default settings, mutual information outscored several tree-ensemble and regression methods. It also ran much faster than GENIE3 in separate timing measurements. Different methods typically shared few of their top-ranked edges. Adding a cis-regulatory motif prior increased agreement with CollecTRI for all three methods tested. For Pearson co-expression, the prior increased the AUPRC ratio in 117 of 119 datasets from distinct studies and improved mean early precision. Together, these findings support fixed preprocessing and simple expression-based methods as starting points and show why comparisons need to span multiple datasets.

</details>

### [LipidBoltz: fine-tuning a co-folding method for structure prediction of non-annular lipid-protein complexes](https://www.biorxiv.org/content/10.64898/2026.12.05.771604v1)
*Yang, L.-Y.; Luo, Y.; McShan, A. C.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.05.771604 v1 · relevance 0.13

- **In one sentence**: LipidBoltz fine-tunes the Boltz-1 co-folding model on 1,839 experimental non-annular lipid-protein complexes, using protein-based rigid alignment and a lipid-focused diffusion loss, to better predict lipid binding poses while keeping them physically plausible.
- **In plain words**: Proteins often grab fat-like molecules called lipids at specific pockets, and these pairings affect immune signaling, fat transport, and metabolism. This paper presents LipidBoltz, an open-source AI model that predicts the 3D position of a lipid bound to a protein. The authors retrained an existing model on experimentally solved lipid-protein structures and tested it on 54 complexes it had not seen, where it placed lipids more accurately than the original model and AlphaFold 3.
- **Why it matters**: Predicting where lipids sit on proteins is hard for general-purpose tools, and better predictions could help researchers form testable ideas about lipid biology. The text reports gains on a 54-complex benchmark and notes that performance on structurally distant complexes remains challenging, so its broader reach is not yet established.
- **Background needed**: - Proteins are chains of amino acids that fold into 3D shapes; some have pockets that bind small molecules.
- Lipids are fatty molecules that help form cell membranes and act as signals.
- "Non-annular" means the lipid binds in a defined pocket rather than wrapping around a membrane protein in a ring of surrounding lipids.
- Co-folding models predict the structure of a protein and a ligand together from sequence and chemical information.
- Boltz-1 and AlphaFold 3 are AI structure-prediction models; fine-tuning means further training an existing model on a specialized dataset.
- RMSD (root-mean-square deviation) measures how far predicted atom positions are from the experimental ones; success is commonly counted under 3 Å.
- PoseBusters checks whether a predicted molecular pose is physically and chemically sensible.
- LDDT and TM-score are standard measures of how accurate a predicted protein structure is. · level: research-level

<details><summary>Original abstract</summary>

Lipids can bind to well-defined protein pockets to form non-annular lipid--protein complexes that regulate immune recognition, lipid transport, cell signaling, metabolism, and other biological processes. However, existing general- purpose docking and co-folding methods often struggle to accurately predict lipid binding poses while maintaining physical plausibility. To address this challenge, we introduce LipidBoltz, an open-source co-folding model that adapts Boltz-1 through fine-tuning on 1,839 curated experimental non-annular lipid--protein complexes, incorporating protein-based rigid alignment and an enhanced diffusion loss that emphasizes lipid coordinate accuracy and lipid--protein interfacial geometry. On a benchmark of 54 held-out lipid--protein complexes, LipidBoltz achieves higher mean lipid-pose success rates than pretrained Boltz-1 and AlphaFold 3 (60% versus 44% and 50% at a 3 [A] RMSD threshold, respectively). LipidBoltz also achieves higher mean PoseBusters-valid success rates at a 3 [A] RMSD threshold (54% versus 40% and 33%, respectively) while preserving high protein structure prediction accuracy (LDDT 0.91, TM-score 0.96). These improvements extend to lipid--protein complexes with low similarity to the training data, although generalization to structurally distant complexes remains challenging. By improving the accuracy and physical plausibility of predicted lipid binding poses, LipidBoltz provides a foundation for investigating lipid--protein binding modes at the atomic level and generating experimentally testable hypotheses in lipid biology.

</details>

## Neuroscience

### [Trajectory reorientation reflects the dynamics underlying motor-cognitive modulation in working memory](https://www.biorxiv.org/content/10.64898/2026.12.05.771615v1)
*Khanbeigi, A.-A.; Garg, S.; Litwinczuk, M. C. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771615 v1 · relevance 0.10

- **In one sentence**: Trial-level behaviour and fMRI in neurotypical adolescents and adolescents with neurofibromatosis type 1 show that cortical trajectory reorientation after a button press shrinks under higher working memory load, but not under low load.
- **In plain words**: The study asks how making a physical button press affects the next memory task, when the memory load goes up or down. Researchers tracked both how quickly and how accurately people responded, and recorded brain activity with fMRI in two groups of teenagers, one neurotypical and one with neurofibromatosis type 1. They also measured how sharply the brain's activity pattern changed direction over time.
- **Why it matters**: It offers a geometric way to describe how action and memory interact in the brain, which may help guide later mechanistic studies. The text does not show how far this framework generalises beyond these two adolescent groups, so its wider importance is still uncertain.
- **Background needed**: - Working memory: holding a small amount of information in mind for a short time.
- Memory load: how many items must be held; higher load is harder.
- fMRI: a brain scan that measures blood-flow changes as a proxy for neural activity.
- State space: a way of plotting many brain signals at once as a point moving through a multidimensional space; the path of that point is a "trajectory".
- Trajectory reorientation angle: how sharply that path turns direction at a given moment.
- Neurofibromatosis type 1: a genetic condition that can affect cognition and attention, making it a neurodiverse comparison group.
- Trial-level analysis: examining each individual task attempt rather than averaging across a session. · level: research-level

<details><summary>Original abstract</summary>

Everyday behaviour often engages working memory and motor control together. In working memory tasks that require a motor response, it remains unclear how the preceding action relates to performance as memory load changes. We combine trial-level behavioural analysis with functional MRI in neurotypical adolescents and a neurodiverse cohort of adolescents with neurofibromatosis type 1. Following a button press, both groups respond more slowly on the next trial, whereas changes in accuracy vary with working memory load and participant group. We measure how sharply cortical activity changes direction in state space using the trajectory reorientation angle. Following a press, this angle decreases under higher load, with no detectable reduction under low load. Together, these findings suggest that cortical trajectory geometry is sensitive to the interplay between motor response history and working memory load. This geometric framework can guide mechanistic studies of how working memory and action interact in human cognition.

</details>

### [Shared behavioral effects conceal distinct neural signatures of MDMA and methylone](https://www.biorxiv.org/content/10.64898/2026.12.05.771433v1)
*Rosado, A. F.; George, A.; Aboharb, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771433 v1 · relevance 0.09

- **In one sentence**: In mice, MDMA and methylone (two structurally related entactogens) produced similar enhancement of fear extinction recall and similar suppression of the serotonin-2A head-twitch response, yet differed in brain-wide activation patterns, hippocampal CA1 activity, and somatostatin neuron suppression.
- **In plain words**: MDMA (ecstasy) and a related compound called methylone are both being studied as possible aids for treating PTSD, where they may help people weaken painful fear memories during therapy. This study compared the two drugs in mice, looking at behavior and at which brain regions were switched on across 315 areas. The drugs looked alike in behavior, helping fear extinction and reducing a serotonin-linked head-twitch, but their brain activity patterns differed, most notably in the hippocampus.
- **Why it matters**: The brain-wide differences, especially in hippocampal CA1 (a region tied to contextual memory), could help explain why two similar drugs might behave differently in therapy and guide design of future treatments. The text does not show these differences translate to people, and the findings come from a mouse study with a limited number of animals.
- **Background needed**: - Entactogens: a drug class (including MDMA and methylone) that raises serotonin and related signals and promotes feelings of openness and connection.
- Fear extinction: a learning process in which an animal or person repeatedly experiences a feared cue without harm, so the fear response fades; used as a model for exposure-based therapy.
- Head-twitch response: a rapid head-shaking behavior in mice used as a marker of serotonin-2A receptor activation, a pathway linked to hallucinogen effects.
- Immediate-early genes: genes switched on quickly when neurons are active, used as a marker of recent brain activity.
- Somatostatin (SST) neurons: a type of inhibitory brain cell that dampens activity in nearby circuits.
- Explainable AI / multivariate modeling: statistical and machine-learning tools that identify which brain regions contribute most to distinguishing the groups. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: MDMA and methylone are structural analogs in the entactogen class of drugs. Although both compounds show efficacy in the treatment of posttraumatic stress disorder and in facilitating fear extinction, their pharmacological differences, and the necessity of co-administration with therapy are unknown. METHODS: We compared MDMA and methylone in serotonin-2A behavioral effects (head-twitch responses; n = 24) and fear extinction (n = 32) in male and female mice. In a separate cohort (n=48) we administered drug with or without extinction training followed by whole brain mapping of immediate-early gene and somatostatin neuron expression mapping across 315 brain regions. A machine learning platform and multivariate statistical model are used to define multiscale activation patterns that are shared by and distinguish the compounds. RESULTS: Entactogens enhanced fear extinction recall similarly, while suppressing serotonin-2A related head-twitch behavior. Brain regional activation patterns strongly distinguished MDMA, methylone, and vehicle; extinction affected the drug effect for MDMA but not methylone. While thalamic activation characterized the effect of both compounds, significant differences were observed in hippocampal, septal, and thalamic regions. Machine learning (explainable AI) approaches identified hippocampal CA1, a core region in contextual memory, as a significant discrepancy between MDMA (increased) and methylone (decreased). Somatostatin interneuron activation across cortex was suppressed by both drugs, but hippocampal somatostatin neuron suppression was stronger with MDMA then methylone. CONCLUSIONS: Structurally related entactogens MDMA and methylone share effects on learned fear suppression but have distinct brain activity patterns and effects on SST neuron populations. Machine-learning enhanced brain-wide cellular mapping revealed a hippocampal CA1 locus of distinction between these two drugs, which may inform the development of next-generation therapeutics for posttraumatic stress disorder.

</details>

## Genetics and genomics

### [Genome-wide Association Studies for Categorical Traits](https://www.biorxiv.org/content/10.64898/2026.12.06.771649v1)
*Teng, C.-S.; Chen, G.; Liu, C. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.06.771649 v1 · relevance 0.19

- **In one sentence**: This paper proposes a genome-wide association method (GLMM-based, with a genomic relationship matrix for relatedness control) for nominal and ordinal categorical traits, with exact and computationally cheaper approximate association tests, implemented in the R package CatGWAS.
- **In plain words**: Genetic studies often look for DNA variants linked to a trait, but most tools only handle yes/no traits or simple measurements. This paper describes a way to run these searches on traits with several categories, such as unordered groups or ranked scores, while accounting for the fact that people or plants in a study may be related. The authors report that faster approximate versions give results similar to the exact method on simulated data, and they show examples using rice and human data.
- **Why it matters**: Many real traits (such as clusters or graded scores) do not fit the yes/no or numeric models that GWAS tools usually use, so a method that handles them while controlling for relatedness could be useful to plant, animal, and human geneticists. The text does not compare its performance against other existing tools beyond the exact-versus-approximate comparison, so its practical advantage over alternatives is not established here.</why>
<parameter name="background">- GWAS (genome-wide association study): scanning the genome for DNA variants that occur more often in people or organisms with a given trait.
- Categorical trait: a trait with discrete categories. Nominal means categories have no order (e.g., blood type groups); ordinal means they are ranked (e.g., mild, moderate, severe).
- Binary trait: a trait with just two outcomes, such as disease present or absent.
- Generalized linear mixed model (GLMM): a statistical model that handles non-normal outcomes and random effects, such as hidden shared ancestry.
- Genomic relationship matrix (GRM): a table estimating how genetically similar each pair of individuals is, used to correct for relatedness in structured populations.
- Pseudo response approach: a computational trick that transforms the categorical outcome into a working variable so existing model-fitting machinery can be reused.
- Approximation: a faster calculation that avoids refitting the full model for every DNA marker tested, trading some exactness for speed.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Genome-wide association studies (GWAS) have primarily focused on continuous and binary traits, whereas many phenotypes of interest in human, plant, and animal studies are categorical in nature, including nominal clusters and ordinal scores. Accounting for sample relatedness through a genomic relationship matrix (GRM) is essential in GWAS settings, yet extending generalized linear mixed model (GLMM) association methods to categorical traits is computationally challenging. Existing methods are largely restricted to binary traits or a limited ordinal models. To our knowledge, no current GWAS methods provide GLMM support for nominal and ordinal traits while controlling genetic relatedness through a GRM. We present the first GWAS method for categorical traits with GLMM that accommodates both nominal and ordinal outcomes with polygenic background control. Using a pseudo response approach, we first develop an exact association test for nominal and ordinal traits and then propose several computationally efficient approximations that avoid repeatedly fitting the full model for each scanned marker. Simulation studies show that the approximate methods produce results similar to the exact method but require substantially reduced computational time. Applications to real rice and human data illustrate the practical utility of the proposed methods for categorical trait GWAS. The methods are implemented with an R package named CatGWAS, providing a practical and extensible tool for categorical trait association analysis in structured populations.

</details>

### [Wide-scale genetic structure, diversity, and connectivity of Asian black bears (Ursus thibetanus) across the range of the Japanese subspecies](https://www.biorxiv.org/content/10.64898/2026.12.05.766387v1)
*Koido, R.; Ohnishi, N.; Tsuda, Y.* · `genetics` · bioRxiv doi:10.64898/2026.12.05.766387 v1 · relevance 0.11

- **In one sentence**: Range-wide analysis of nuclear microsatellite markers (1,857 bears) and mtDNA control-region sequences (1,052 bears) to infer population structure, sex-biased dispersal, landscape barriers, and regional diversity in the Japanese Asian black bear.
- **In plain words**: This study looks at how Japan's Asian black bears are genetically divided across the country. The researchers compared DNA from many bears, using two kinds of genetic markers, to see which groups are separated, where movement between groups is blocked, and which regions have the most or least genetic variety. They found three maternal lineages and 16 genetic clusters, with the largest split across the Japanese Alps.
- **Why it matters**: The results give a genetic basis for judging which bear populations are at risk and how to draw management units, which matters for conservation planning. The text reports that the Alps split matches patterns seen in other organisms such as oak trees, but it does not test a broader explanation, so the link to shared historical processes remains a suggestion.
- **Background needed**: - Microsatellites: short, repeated DNA segments from the nuclear genome, used to measure how individuals relate and how populations mix.
- mtDNA (mitochondrial DNA): DNA passed down only through mothers, so comparing it with nuclear markers can reveal differences in male and female movement.
- Philopatry: the tendency of animals to stay near where they were born; male-biased dispersal means males usually travel farther.
- Gene flow and connectivity: how much breeding exchange happens between groups; barriers reduce it.
- Effective population size (Ne): a measure of how many breeding individuals effectively contribute genes, related to how fast genetic diversity can be lost.
- Tectonic line: a major geological fault zone that can shape landscapes and species ranges over long periods. · level: intermediate

<details><summary>Original abstract</summary>

Wildlife species are integral to forest ecosystems, and characterizing their range-wide genetic variation is essential for preserving the evolutionary potential of both species and ecosystems. Here, we evaluated the population genetic structure and regional genetic status of the Japanese subspecies of the Asian black bear (Ursus thibetanus japonicus) across its distribution. We analyzed 16 nuclear microsatellite loci from 1,857 individuals and mitochondrial DNA (mtDNA) control region sequences from 1,052 individuals. The mtDNA analyses identified 63 haplotypes that formed three major lineages: eastern, western, and southern. Nuclear STRUCTURE analysis revealed 16 biologically meaningful genetic clusters. The main genetic gap occurred across the Japanese Alps, along the Itoigawa-Shizuoka tectonic line in central Honshu, as observed in other organisms, including oak species. Local genetic clusters and estimated effective migration surfaces identified reduced connectivity across several major basins and urbanized landscapes, suggesting that non-forest habitats restrict gene flow. Comparisons of spatial genetic structure across markers and sexes supported female philopatry and male-biased dispersal. Genetic diversity and effective population size (Ne) varied markedly among regions, with relatively high values in central Honshu and low values in several northern and western peripheral populations. Some populations with low diversity nevertheless contributed positively to between-population allelic diversity, highlighting their conservation significance. Together, these findings suggest that historical processes, landscape heterogeneity, and sex-biased dispersal have jointly shaped genetic variation in Japanese black bears, providing a genetic basis for evaluating regional conservation status and refining management units.

</details>

## Cell and molecular biology

### [The age-related decline of germline stem cells in C. elegans is regulated by Notch signaling](https://www.biorxiv.org/content/10.64898/2026.12.05.771601v1)
*Anderson, A. M.; Nugent, S.; Schedl, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.05.771601 v1 · relevance 0.22

- **In one sentence**: In C. elegans, age-related loss of germline stem cells tracks with reduced activity of the Notch pathway, and boosting Notch signaling in these cells extends their function during aging, with the ligand LAG-2 in the distal tip cell found to be stable with age.
- **In plain words**: Stem cells that produce eggs in a tiny roundworm become less active as the worm ages, and the same kind of decline is seen in adult stem cells of mammals. This study tracked a key signaling switch, the Notch pathway, and found its output gene sygl-1 drops with age at the protein and RNA levels. When the researchers made the pathway more active in the stem cells, those cells kept working longer into old age.
- **Why it matters**: It points to the core Notch signaling pathway as a control point for stem cell aging, which may be relevant to the broader question of why adult stem cells decline in mammals. The text does not show whether the same mechanism operates in mammals, so that link remains a hypothesis.
- **Background needed**: - Adult stem cells maintain tissues by self-renewing and producing specialized cells; their activity often declines with age.
- Notch signaling is a cell-to-cell communication pathway: a ligand on a neighboring cell activates a receptor (here GLP-1), which switches on target genes.
- C. elegans is a small roundworm widely used in aging research; its germline (egg-producing tissue) contains a well-mapped stem cell pool.
- sygl-1 and lst-1 are Notch target genes used as readouts of pathway activity.
- Protein, mature mRNA, and nascent (newly made) mRNA measure gene output at different stages.
- Gain-of-function mutations make a gene's activity stronger; loss-of-function experiments test whether a gene is needed.
- "Cell autonomous" means the process is controlled within the cell itself rather than by outside signals. · level: research-level

<details><summary>Original abstract</summary>

A decline in adult stem cell activity is a hallmark of mammalian aging. However, mechanisms that regulate the age-related loss of stem cells are poorly defined. We are leveraging the Caenorhabditis elegans germline stem cell system to understand how adult stem cell fate and activity changes during aging and discover interventions that can preserve stem cell function and promote healthy aging. We previously identified a rapid, age-related reduction in the number and activity of germline stem cells in mated hermaphrodites. Stem cells are maintained in a self-renewal fate through GLP-1/Notch signaling; the GLP-1 receptor promotes transcription of target genes in the stem cells, lst-1 and sygl-1. The extent of LST-1 and SYGL-1 protein expression in the germline is reduced during aging, suggesting that Notch pathway activity declines with age. Here, we documented developmental and age-related expression patterns of the Notch target gene, sygl-1, at the protein, mature mRNA, and nascent mRNA levels. We discovered systematic, age-related reductions in sygl-1 at all levels, suggesting the core Notch pathway is a control point for germline stem cell functional decline. We found that the Notch ligands, lag-2 and dos-3, and receptor, glp-1, were necessary to maintain germline stem cells in adult animals. Increasing Notch pathway activity in germline stem cells with gain-of-function mutations in lst-1, sygl-1, or glp-1 was sufficient to extend their functionality during aging, placing the core Notch pathway in a key regulatory role for germline stem cell aging. We analyzed the abundance of LAG-2 in the distal tip cell, a major source of Notch ligand, and found stable age-related expression levels. Our work supports a model that reduced Notch pathway activity in germline stem cells may be driven by control points downstream or parallel of Notch ligand expression, suggesting germline stem cell aging may be regulated cell autonomously in C. elegans.

</details>

### [Mapping Organelle Remodeling Dynamics during Viral Infections](https://www.biorxiv.org/content/10.64898/2026.12.06.771648v1)
*Lee, S.-C.; Pradeep, S.; Hirata Miyasaki, E. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.06.771648 v1 · relevance 0.18

- **In one sentence**: The authors build a live-imaging atlas of 17 tagged organelles in A549 cells during dengue and Zika infection and use a deep learning tool (DynaCell) to embed, phenotype, and temporally align organelle remodeling, including a test on HSV-1 infection.
- **In plain words**: Viruses force infected cells to reshape their internal compartments, but past studies usually looked at single snapshots, one compartment at a time, averaged across many cells. This paper instead filmed cells over time as dengue and Zika viruses infected them, tracking 17 kinds of organelles at once. A computer model then measured how each compartment changed and in what order.
- **Why it matters**: The work offers a reusable dataset and analysis tools for seeing how infection rewires cell structure in sequence and across individual cells, which could help in studying virus-host interactions. The text reports the HSV-1 generalization test only briefly, so how far the approach transfers to other viruses or perturbations is not yet clear from this description.
- **Background needed**: - Organelles: membrane-bound compartments inside cells (e.g., endoplasmic reticulum, the ER, a folded membrane network that makes proteins).
- Fluorescent tagging (GFP): attaching a green glowing protein to a cell component so it can be seen under a microscope.
- Live imaging: filming cells over time rather than fixing them at one moment.
- Quantitative phase imaging: a microscope method that measures how light bends through a cell, showing structure without fluorescent labels.
- Dengue (DENV), Zika (ZIKV), HSV-1: mosquito-borne and herpes-family viruses that infect human cells.
- Deep learning: a machine-learning approach that learns patterns from images; "embedding" means turning images into numerical summaries for comparison.
- A549: a common human lung cell line used in laboratories. · level: research-level

<details><summary>Original abstract</summary>

Cells remodel their organelles as they change state, but most studies measure this at fixed endpoints, in population averages, and one organelle at a time. This leaves the order, coordination, and heterogeneity unclear. We report the Infectomics Imaging Atlas: 23 A549 lines with endogenous GFP-3xHA tags across 17 organelles (Organelle Box), imaged live during dengue (DENV) and Zika (ZIKV) infection with an infection sensor and quantitative phase imaging (Infectomics Imaging Dataset). We analyze the cell and organelle morphodynamics with a deep learning framework (DynaCell) for embedding, phenotyping, and alignment of remodeling. Ranking markers by phenotypic shift identified virus-specific remodeling across organelles. We align remodeling trajectories to the infection sensor, resolving order of organelle remodeling. DynaCell enables measurement of infection and ER remodeling from the phase channel alone using fluorescent reporters for supervision. In a test of generalization, DynaCell detected the degree of organelle remodeling during herpes simplex virus 1 (HSV-1) infection without retraining. These tools form a reusable resource for modeling how perturbations rewire cellular organization.

</details>

## Immunology and microbiology

### [Retron-mediated reversal of mcr-1 restores colistin susceptibility in Escherichia coli](https://www.biorxiv.org/content/10.64898/2026.12.09.770726v1)
*Kaur, D.; MacLean, C.* · `microbiology` · bioRxiv doi:10.64898/2026.12.09.770726 v1 · relevance 0.17

- **In one sentence**: A retron-based recombineering system (a bacterial-derived DNA-editing tool) is used to rewrite the mcr-1 colistin resistance gene in E. coli, both on the chromosome and on plasmids, and the editing machinery is shown to transfer between bacteria via a mobilizable plasmid.
- **In plain words**: Antibiotic resistance is a growing health problem, and most approaches try to kill resistant bacteria. This paper tests a different idea: using a bacterial-derived DNA-editing system to rewrite the gene that makes bacteria resistant to colistin, a last-resort antibiotic, so they become sensitive again. The authors report that editing reduced the share of colistin-resistant cells in mixed populations, with efficiencies they describe as approaching 99% within 24 hours.
- **Why it matters**: Rewriting a resistance gene rather than killing the bacteria is a distinct strategy that could matter for resistance that spreads on mobile genetic elements. The text is an abstract only, so it does not show how general the approach is, how it performs outside the lab, or whether the transfer result holds up.
- **Background needed**: - Colistin is a last-resort antibiotic; mcr-1 is a mobile gene that makes bacteria resistant to it.
- Plasmids are small, circular DNA molecules that bacteria can share with one another, carrying genes such as mcr-1.
- Retrons are natural bacterial elements that produce single-stranded DNA; here they are engineered to carry edits.
- Recombineering is a lab technique that uses enzymes to swap or rewrite short DNA sequences inside cells.
- "Editing efficiency" is the fraction of cells that end up carrying the intended change.
- A mobilizable plasmid can be transferred from one bacterium to another, which is how the editing system is said to spread. · level: research-level

<details><summary>Original abstract</summary>

Antimicrobial resistance (AMR) is a growing threat to global health, creating an urgent need for approaches that can directly reverse bacterial resistance. Here, we demonstrate that retron-mediated recombineering can directly rewrite resistance determinants within bacterial populations, providing an alternative to strategies that rely on the elimination of resistant bacteria. Unlike bactericidal genome-editing approaches, retron-mediated editing enables the progressive conversion of resistant populations through targeted genetic modification. Using the mobile colistin resistance gene (mcr-1) as a model target, we engineered a retron-based editing system capable of introducing targeted mutations into both chromosomal and plasmid-encoded copies of mcr-1 in Escherichia coli. Retron-mediated editing rapidly reduced the frequency of colistin- resistant cells in populations carrying mcr-1, with editing efficiencies approaching 99% within 24 hours. We further demonstrate the horizontal transfer of an mcr-1-targeting retron editing system using a mobilizable plasmid, providing proof-of-principle for the dissemination of resistance-targeting editing machinery between bacterial populations. Collectively, these findings establish retron-mediated recombineering as a programmable approach for rewriting antimicrobial resistance determinants.

</details>

### [Retron ADP-ribosyltransferases target translation release factors to defend against phages](https://www.biorxiv.org/content/10.64898/2026.12.06.771716v1)
*Corona, F.; Moggridge, S.; Spatharas, P. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.06.771716 v1 · relevance 0.14

- **In one sentence**: Retron toxins (RcaTs) from bacterial anti-phage defense systems ADP-ribosylate a conserved histidine next to the GGQ catalytic motif of release factors RF1 and RF2, arresting translation at stop codons and causing ribosome collisions, with some phage release-factor homologues evading this immunity.
- **In plain words**: Bacteria defend themselves against viruses called phages using many systems, and this paper looks at one of them, a retron. When a retron's toxic part is activated, it attaches a small chemical tag to the bacterial protein that tells ribosomes (the cell's protein factories) to stop a chain of protein at the right place. The tag blocks that stop signal, so protein production jams at the end of genes and ribosomes pile up. The authors also found that some phages carry versions of the same release protein that lack the tagged site, and two of these let the phage slip past the retron's defense.
- **Why it matters**: It shows that bacteria use chemical tagging of a core protein-making machinery component as an antiviral weapon, which had only been reported for nucleic acid targets before. It also shows how phages may evolve around the defense; the broader significance beyond these bacteria and phages is not yet clear from this text alone.
- **Background needed**: - Phages: viruses that infect bacteria.
- Retrons: bacterial defense systems; here, the toxic effector protein RcaT is the active piece.
- ADP-ribosylation: attaching a small chemical tag (from NAD+) to a protein, which changes its function.
- Ribosome: the cell's machine that builds proteins from messenger RNA.
- Translation termination: the end step where a release factor (RF1 or RF2) recognizes a stop codon and frees the finished protein.
- GGQ motif: a conserved three-amino-acid sequence in release factors needed for their catalytic activity.
- Ribosome collisions: trailing ribosomes crashing into stalled ones, a sign of translation stress.
- Ribosome profiling and cryo-electron tomography: methods that map ribosome positions and image them in 3D. · level: research-level

<details><summary>Original abstract</summary>

Post-translational modifications play a key role in host-pathogen interactions. Although numerous mammalian ADP-ribosyltransferases are known to target viral proteins during infection, ADP-ribosylation as a bacterial defense mechanism against phages has only been reported for nucleic acid targets. Here, we show that the toxic effectors of the largest family of retron bacterial defense systems, Retron cold-anaerobic toxins (RcaTs), specifically ADP-ribosylate host release factors RF1 and RF2, leading to translation arrest. ADP-ribosylation occurs at a conserved histidine, immediately adjacent to their conserved catalytic GGQ motif required for peptidyl-tRNA hydrolysis. Using Retron-Sen2 as a model, we demonstrate that RcaT is recruited to the ribosome by the ribosomal protein L7/L12, which facilitates access to release factors. Release factor ADP-ribosylation prevents nascent-polypeptide release, arresting translation at the termination codon, and triggers extensive ribosome collisions, as revealed by ribosome profiling and cryo-electron tomography. This specific histidine ADP-ribosylation of release factors also occurs by toxic RcaT retrons during phage infection and is essential for antiviral defense. At the same time, phages encode a plethora of release factors that lack the targeted histidine. We show that two such homologues can bypass RcaT toxicity and thereby circumvent retron-mediated immunity. Together, these findings establish release factor-specific ADP-ribosylation as a strategy to disable ribosome translation termination during host-pathogen interactions.

</details>

## Cancer biology

### [Chromosome mis-segregation biases revealed by Micronucleus and same-cell Main nucleus genome analysis (MnM-Seq)](https://www.biorxiv.org/content/10.64898/2026.12.06.771715v1)
*Xu, R.; Kukalev, A.; Bruckner, L. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.06.771715 v1 · relevance 0.08

- **In one sentence**: MnM-seq is a laser-microdissection method that sequences the genome of a micronucleus and the main nucleus from the same single cell, validated with CRISPR-induced fragments, spindle and microtubule drugs, extrachromosomal DNA, and primary liposarcoma samples.
- **In plain words**: Cells sometimes pack chromosome pieces that were lost during cell division into small extra bubbles called micronuclei, which sit beside the main nucleus. This paper describes a way to cut out and read the DNA of one of these bubbles alongside the main nucleus of the same cell. The authors tested it on cells where chromosome breaks were induced on purpose, on cells treated with drugs that disrupt cell division, and on tumour samples.
- **Why it matters**: Micronuclei are thought to help tumours evolve by scrambling DNA, so a way to see exactly which chromosomes end up in them could help researchers study that process. The text reports that the method detected a known cancer gene amplification (MDM2) inside micronuclei of patient liposarcoma samples, but its clinical relevance is only suggested by the authors and has not been shown here.
- **Background needed**: - Chromosomes are the packages of DNA carried in a cell's nucleus; they are normally split evenly between two daughter cells when a cell divides.
- Mis-segregation means chromosomes are split unevenly; the lagging pieces can form micronuclei, small separate compartments with their own DNA.
- Chromosomal instability: a pattern of frequent chromosome errors, common in cancer.
- CRISPR-Cas9: a gene-editing tool that can cut DNA at chosen sites.
- Spindle assembly checkpoint and microtubules: cell-division machinery; drugs that target them can cause chromosome errors.
- Extrachromosomal DNA (ecDNA): circular DNA pieces floating outside the normal chromosomes, linked to cancer gene amplification.
- MDM2: a gene whose amplification is a hallmark of liposarcoma.
- Laser microdissection: using a laser to cut out a tiny part of a sample under a microscope. · level: research-level

<details><summary>Original abstract</summary>

Mis-segregated chromosomes are frequently encapsulated into micronuclei, spatially distinct extranuclear structures adjacent to the primary (main) nucleus. Micronuclei contribute to tumour evolution through the generation of simple and complex rearrangements, highlighting the need for methods to systematically profile the identity of the micronuclear genomic content. Here, we present micronucleus and main nucleus sequencing (MnM-seq), a laser-microdissection-based method for parallel genomic profiling of the micronuclear and its corresponding primary nuclear content of the same single cell. We benchmarked MnM-seq on micronuclei containing CRISPR-Cas9 cleavage-induced acentric chromosome fragments. MnM-seq accurately resolved the CRISPR-Cas9 mediated breakpoint and targeted haplotype. MnM-seq also captured known chromosome biases of micronucleation induced by pharmacological perturbation of microtubule polymerisation or spindle assembly checkpoint. While both drug classes mainly generated whole chromosome mis-segregation, microtubule depolymerisation induced micronuclei with an increased number of fragments. Moreover, MnM-seq was able to detect micronucleated extrachromosomal DNA (ecDNA) in cancer cells. Finally, MnM-seq was applied to primary liposarcomas and detected pathognomonic MDM2 amplifications in micronuclei. Thus, MnM-seq enables accurate assessment and analysis of paired micronuclear and nuclear genomic content, combined with spatial information in patient samples, which has the potential to uncover clinically relevant insights about chromosomal instability in cancer.

</details>

### [Progesterone receptor reprograms estrogen signaling in endometrial cancer through altered genomic binding](https://www.biorxiv.org/content/10.64898/2026.12.04.771445v1)
*Rush, C. M.; Mackamul, R.; Kitchen, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.04.771445 v1 · relevance 0.05

- **In one sentence**: In endometrial cancer cell lines with inducible progesterone receptor (PR), progesterone blunts estrogen-driven gene expression and shifts where estrogen receptor alpha (ER) binds the genome, in contrast to the cooperative PR–ER behavior seen in breast cancer cells (T-47D).
- **In plain words**: Estrogen fuels the growth of the uterine lining cancer, and progesterone normally works against it, but the molecular reason is unclear. The researchers gave progesterone and estrogen to lab-grown endometrial and breast cancer cells and tracked which genes switched on and where the estrogen receptor sat on DNA. In endometrial cells progesterone slowed growth and dampened estrogen's effects, while in breast cells it tended to work with estrogen and even increased growth.
- **Why it matters**: The paper suggests that the same binding-site mechanism can produce opposite outcomes in two cancer types, which may help explain why progesterone treatment works in some endometrial cancers and not others. The text is based on cell lines only, so any link to patient treatment is not shown here.
- **Background needed**: - Hormone receptors: proteins inside cells that switch genes on or off when a hormone such as estrogen or progesterone binds them.
- Genomic binding sites: specific stretches of DNA where a receptor attaches to control nearby genes; measuring where a receptor sits shows which genes it may regulate.
- Endometrial cancer: a cancer of the uterine lining that is often estrogen-driven; progesterone is an established treatment option.
- Breast cancer comparison: many breast tumors also depend on estrogen and progesterone receptors, so the T-47D cell line serves as a contrast.
- Cell models: Ishikawa and HCI-EC-23 are endometrial cancer cell lines; "inducible" means PR expression is switched on experimentally.
- Gene expression: how actively a gene is turned into RNA, used here as a readout of hormone effects. · level: research-level

<details><summary>Original abstract</summary>

Progesterone is effective at opposing estrogen-driven growth in endometrial cancer (EC); however, the molecular basis of progesterone receptor (PR) and estrogen receptor alpha (ER) antagonism remains poorly understood. In breast cancer, where progesterone and estrogen can act cooperatively, ER and PR work together through shared genomic binding sites. To determine how PR and ER influence each other's actions in EC, we established Ishikawa and HCI-EC-23 cells with inducible PR expression. Treatment with progesterone reduced growth specifically in PR-expressing cells. The addition of progesterone to PR-expressing models attenuated estrogen-induced gene expression, while much of the progesterone-associated expression pattern remained unaffected by combined treatment. ER chromatin occupancy was altered at thousands of sites in the combination treatment compared to estrogen alone, with the majority of gained ER sites also occupied by PR. Reduced ER bound sites were found near estrogen-induced genes that lost their induction in the combination treatment, while gained ER sites were found near progesterone-induced genes that maintained expression in the combination treatment. In contrast to EC cells, T-47D breast cancer cells exhibited increased growth with progesterone treatment. T-47D cells showed similar relocalization of ER upon combination treatment, although there was more binding and transcriptional response overlap between estrogen-only and progesterone-only treated samples. PR bound sites differed substantially between cell-types, consistent with the opposite effects on growth. Overall, we found that similar molecular mechanisms underlie ER and PR joint activity in breast and EC cells, but with phenotypic and transcriptional cooperativity observed in breast cancer and antagonism found in EC.

</details>

## Ecology and evolution

### [Genomic insights into population structure and migratory connectivity in a Palearctic passerine,Blyth's reed warbler (Acrocephalus dumetorum)](https://www.biorxiv.org/content/10.64898/2026.12.05.771630v1)
*Ishtiaq, F.; Daroch, N.; Hansson, B. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.05.771630 v1 · relevance 0.10

- **In one sentence**: A genotyping-by-sequencing study using 308 neutral genome-wide SNPs to assess weak but significant population structure and migratory connectivity in Blyth's reed warbler between Finnish and Kazakh breeding samples and Indian wintering and stopover samples.
- **In plain words**: Blyth's reed warbler is a small songbird that breeds across a wide range of Eurasia and spends the winter mostly in India. The researchers used DNA markers to ask which breeding populations the birds caught in India come from, and whether the populations are genetically distinct. They found only small but statistically significant genetic differences between populations, and most Indian birds did not match the Finnish or Kazakh samples.
- **Why it matters**: Because nearly the whole species funnels into a small wintering region, problems there could affect the whole species, which matters for conservation planning. The study's authors note that this fits earlier predictions, but the text does not show how large the effect is.
- **Background needed**: - Migratory connectivity: how birds from different breeding areas link to particular wintering areas.
- Population genetics: comparing DNA across groups to see whether they are separated or mixing.
- SNPs (single nucleotide polymorphisms): single-letter differences in DNA used as genetic markers.
- Genotyping-by-sequencing (GBS): a cheap method for reading many marker positions across the genome at once.
- Neutral markers: DNA variants assumed not to be shaped by natural selection, so they mainly reflect history and movement.
- Palearctic and Indo-European flyway: the Eurasian breeding region and the migration route linking it to South Asia. · level: research-level

<details><summary>Original abstract</summary>

The Blyth's reed warbler (BRW; Acrocephalus dumetorum) is a long-distance Palearctic migrant whose global population almost entirely winters in the Indian subcontinent. In migrating species, understanding population structure, genetic variation, and migratory connectivity between breeding and non-breeding areas is vital to predict population dynamics under global change. We used a genotyping-by-sequencing (GBS) approach to identify single nucleotide polymorphisms (SNPs) to explore the genetic structure and migratory connectivity between two breeding populations (Finland and Kazakhstan) and samples from stopover and wintering sites (India) of the BRW. A total of 308 unlinked, putatively neutral, genome-wide SNPs were identified. Our study found low, but significant, levels of genetic differentiation among the sampled BRW populations and a clear population structure. We show that the majority of BRW individuals sampled from North and South India display genetic profiles that are different from populations in Finland and Kazakhstan. This pattern suggests that some individuals from the Finland/Kazakhstan populations overwinter at these sites, whereas most of the birds may originate from unsampled breeding populations of this widely distributed species. The novel SNP markers provide a first insight into the population ecology and inform the conservation needs of an understudied species using the Indo-European flyway. Specifically, our data align with previous predictions that birds from across a broad breeding range converge in a substantially smaller wintering region. Thus, adverse changes at wintering sites may have a disproportionate impact on the whole species.

</details>

### [Modelling reveals the potential of gene drives for dengue control](https://www.biorxiv.org/content/10.64898/2026.12.05.771568v1)
*Han, Y.; Champer, J.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.05.771568 v1 · relevance 0.09

- **In one sentence**: An individual-based model of Aedes mosquitoes and human dengue transmission that compares suppression and modification homing gene drives, including their effects under reduced performance, resistance, and after drive failure.
- **In plain words**: Dengue is a viral illness spread by mosquitoes, and there are no specific antiviral drugs for it. This paper uses a computer simulation of mosquito populations and people to ask whether "gene drives," which are genetic edits designed to spread through a mosquito population, could reduce dengue. The authors report that both suppression and modification types cut transmission when conditions are favorable, and still gave useful protection when performance was weaker or resistance appeared.
- **Why it matters**: Gene drives are being discussed as a possibly cheaper alternative to repeated mosquito releases, so this modelling helps define what could go right or wrong. The text's main caution is that protection was temporary and dengue infections rebounded after the drive failed, possibly above baseline. The text does not give the size of these effects, so its practical weight is unclear from the abstract alone.
- **Background needed**: - Dengue is spread mainly by Aedes mosquitoes and has no specific antiviral treatment.
- The Sterile Insect Technique releases sterilised males to reduce mosquito numbers; it needs sustained, large-scale releases.
- A gene drive is a genetic element that is inherited by most offspring, so it can spread through a population faster than ordinary genes.
- Suppression drives aim to reduce the population; modification drives aim to make mosquitoes unable to carry the virus.
- Drive "resistance" means mutations that stop the drive from copying itself.
- An individual-based model simulates each mosquito and person separately rather than using averages. · level: research-level

<details><summary>Original abstract</summary>

Dengue fever, primarily transmitted by Aedes mosquitoes, is a global health threat. No specific antiviral treatments are available, and the number of regions at risk is increasing. Genetic control strategies such as the Sterile Insect Technique have shown effectiveness in mosquito population management but require sustained and large-scale releases, necessitating investment of substantial labor and economic resources. Gene drives represent a promising alternative with possibly greater efficiency and lower resource requirements. However, their potential effects on Aedes population dynamics and dengue transmission remain poorly understood. Here, we developed an Aedes-specific individual-based model incorporating human populations and dengue transmission to evaluate different gene drive systems. Both suppression and modification homing drives substantially reduced dengue transmission under favorable parameters and provided considerable protection even with reduced performance and increased vulnerability to resistance. However, temporary protection was followed by a rebound in dengue infections after drive failure, potentially exceeding baseline transmission. These findings highlight the potential of gene drives for dengue control while emphasizing the need for detailed evaluation of their long-term epidemiological consequences.

</details>

## Plant biology

### [Engineering conditional interference of gibberellin signalling to enhance warm-submergence tolerance in plants](https://www.biorxiv.org/content/10.64898/2026.12.03.771177v1)
*He, Y.; Sun, Y.; Chirinos, X. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.03.771177 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, warm submergence worsens flooding injury and boosts growth-hormone (gibberellin) signalling, and a synthetic genetic circuit (SynGAI) that restricts growth only under warm flooding improved survival, with a proof-of-concept extension to Camelina sativa.
- **In plain words**: Plants that are flooded often die, and this study asks how temperature changes that risk. The authors found that cold water let Arabidopsis plants survive flooding much better than warm water did, and that warm flooding pushed the plants to grow more. They then built a synthetic genetic switch that slows growth only when a plant is both warm and submerged, which improved survival in Arabidopsis and was also tested in the oilseed crop Camelina.
- **Why it matters**: Flooding is a growing concern for crops as climate becomes more variable, and the paper points to a trade-off between growth and flood survival that could be managed without hurting normal growth. The text does not report field trials or yield data, so practical value for farms remains untested from this abstract alone.
- **Background needed**: - Submergence: when floods cover a plant, oxygen becomes scarce (hypoxia) because water slows gas exchange.
- Gibberellin (GA): a plant hormone that promotes stem and leaf elongation; GAI is a protein that represses GA signalling.
- Petiole: the leaf stalk; elongating it fast can use up energy reserves that the plant needs to survive.
- Starch: the stored energy a plant can draw on while it is short of oxygen.
- Synthetic genetic circuit: engineered genes arranged to act like a switch, here responding to both temperature and oxygen levels.
- Arabidopsis thaliana: a small model plant widely used in lab research; Camelina sativa is an oilseed crop. · level: research-level

<details><summary>Original abstract</summary>

Flooding threatens plant survival, yet how temperature influences submergence tolerance remains poorly understood. Here, we identify temperature-dependent growth regulation as a potential determinant of flooding tolerance. In Arabidopsis thaliana, low temperature markedly improved survival, whereas elevated temperature intensified injury despite broadly conserved hypoxia-responsive transcription. Warm submergence enhanced growth-promoting hormone responses and stimulated growth, whereas constitutive repression of GA signalling improved survival, suggesting a trade-off between growth and flooding tolerance. To overcome this trade-off, we engineered SynGAI (Synthetic GAI system), a multilayer synthetic genetic circuit integrating temperature and oxygen signals to preferentially restrict growth during warm submergence. SynGAI restricted petiole elongation and promoted starch retention during warm submergence, improving flooding tolerance in Arabidopsis while maintaining normal growth under favourable conditions. Its application in the oilseed crop Camelina sativa further demonstrated the potential to extend this synthetic biology approach beyond model plants. Together, our findings highlight the potential of synthetic biology to integrate multiple environmental signals into adaptive plant responses, providing a versatile strategy for engineering crop resilience.

</details>

### [Evolutionary analysis of zinc acquisition identifies MpZIP1 and MpZIP2 as zinc transporters in Marchantia polymorpha](https://www.biorxiv.org/content/10.64898/2026.12.04.771424v1)
*Voccia, M.; Lefebvre-Legendre, L.; Rico-Resendiz, F. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.04.771424 v1 · relevance 0.06

- **In one sentence**: This paper uses evolutionary comparison of ZIP metal transporters to identify MpZIP1 and MpZIP2 as candidate zinc uptake proteins in the liverwort Marchantia polymorpha.
- **In plain words**: Plants need zinc, a trace mineral, but we know little about how the earliest land plant groups, such as liverworts, pull it in from soil. This paper looks at a family of metal-carrying proteins called ZIP transporters in the liverwort Marchantia polymorpha. The authors name two of them, MpZIP1 and MpZIP2, as their leading candidates for zinc uptake.
- **Why it matters**: Understanding how early land plants obtained minerals may shed light on the changes that let plants move onto land. The text is a short summary, so it does not show how strong the evidence is for the two candidates.
- **Background needed**: - Zinc is an essential micronutrient: plants need it in small amounts for growth.
- Transporters are proteins embedded in cell membranes that move ions or molecules into cells.
- The ZIP family is a group of related transporters that move zinc and other metals into cells.
- Liverworts are small non-vascular land plants, among the earliest-diverging lineages of land plants.
- Marchantia polymorpha is a common liverwort widely used as a lab model organism.
- "Evolutionary analysis" means comparing gene families across species to infer their history and function. · level: intermediate

<details><summary>Original abstract</summary>

Zinc is an essential micronutrient for plant growth and development. While zinc uptake in angiosperms and green algae has been well characterized, the mechanisms underlying zinc acquisition in earliest-diverging land plant lineages, particularly liverworts, remain largely unknown. Characterizing metal transporters in these lineages is crucial to understanding the mineral nutrition in early land plants and the key evolutionary innovations that contributed to terrestrialization. Here, we investigated the ZIP family of metal transporters in Marchantia polymorpha and identified MpZIP1 and MpZIP2 as prime candidates for zinc acquisition.

</details>

## Bioengineering and synthetic biology

### [Modular Engineering of Saccharomyces boulardii toward Programmable Immunotherapy](https://www.biorxiv.org/content/10.64898/2026.12.05.771087v1)
*Son, J.; Wang, J.; Wang, W. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.05.771087 v1 · relevance 0.08

- **In one sentence**: This paper describes a modular engineering framework for the probiotic yeast Saccharomyces boulardii, combining surface display of tumor-targeting binders, secretion of cytokines, and NanoLuc bioluminescent reporters for gut immunotherapy.
- **In plain words**: Researchers modified a harmless probiotic yeast so it could be programmed with three separate add-on parts: one that shows tumor-recognizing antibody fragments on its surface, one that releases immune-signaling proteins, and one that makes the yeast glow so it can be tracked. They report that the yeast displayed such antibody fragments, released three immune-signaling proteins that slowed colon tumor growth, and that the glow signal could be detected in gut samples after the yeast was given by mouth.
- **Why it matters**: Living microbes that can be designed to deliver drugs inside the gut are an active area of interest, and this work shows that a probiotic yeast can carry several engineered functions at once and be monitored without surgery. The text does not report how well these effects translate beyond the tested setting, so its clinical relevance remains uncertain.
- **Background needed**: - Synthetic biology: redesigning living cells with standardized, swappable genetic parts.
- Saccharomyces boulardii: a yeast used as a probiotic, considered safe in humans, that can make mammalian proteins.
- Antibody fragments (scFvs and VHHs): small pieces of antibodies that bind specific targets, such as tumor markers.
- Surface display: attaching a protein to the outside of a cell so it can interact with its surroundings.
- Cytokines: signaling proteins that regulate immune responses.
- Secretion signal peptide: a short sequence that tells a cell to export a protein outward.
- NanoLuc: a small, bright luciferase enzyme used as a light-producing reporter.
- Immunotherapy: treatments that harness the immune system to fight disease, here cancer. · level: research-level

<details><summary>Original abstract</summary>

The probiotic yeast Saccharomyces boulardii is a promising living therapeutic chassis organism owing to its established safety in humans and capacity for mammalian protein expression. Its potential application in gut immunotherapy motivates the development of programmable antigen recognition, delivery of immunomodulatory proteins, and in vivo monitoring. Here, we established a modular engineering framework for S. boulardii comprising three independently implemented functional modules: recognition, effector, and reporter. The recognition module enabled functional surface display of single-chain variable fragments (scFvs) and single-domain antibodies (VHHs) targeting multiple tumor-associated antigens and supported T cell signaling through surface-displayed CD3 scFv. The effector module, after secretory signal peptide engineering, afforded efficient extracellular production of multiple heterologous proteins, including three bioactive cytokines that could suppress colon tumor growth. Finally, intracellular and secretion-associated NanoLuc reporter systems enabled noninvasive detection of yeast-associated bioluminescence and recovery of reporter activity in gastrointestinal samples following oral administration. Collectively, these findings expand the functional programmability of S. boulardii and establish a foundation for developing modular yeast-based gut immunotherapies.

</details>

### [Peptide Nucleic Acid-Based Biomolecular Condensates Enable Enzyme-Resistant Cargo Retention](https://www.biorxiv.org/content/10.64898/2026.12.06.770542v1)
*Beauchemin, L. W.; Sarabia-Castillo, D.; Loas, A. I. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.06.770542 v1 · relevance 0.05

- **In one sentence**: The paper reports the first programmable condensates built with gamma-modified peptide nucleic acid (γPNA) incorporated into DNA nanostar scaffolds, which confers nuclease resistance and stabilizes hybrid condensates in nuclease-rich environments.
- **In plain words**: Cells sometimes gather molecules into droplet-like blobs that have no surrounding membrane, and scientists build synthetic versions out of DNA. The problem is that DNA is chopped up by enzymes called nucleases and can fall apart under harsh conditions. The authors swapped part of the DNA for a synthetic look-alike, peptide nucleic acid, and found that the resulting droplets survived better in enzyme-rich surroundings.
- **Why it matters**: Making these DNA droplets more durable could matter for using them as small reaction vessels that hold reactants and speed up chemistry. The text itself only proposes this as a future application, such as heat-resistant microreactors, so its practical value is still unproven.
- **Background needed**: - Biomolecular condensates: membraneless liquid droplets that concentrate molecules inside cells.
- DNA nanotechnology: designing DNA strands that self-assemble into programmed shapes and structures.
- DNA nanostars: branched DNA structures used as building blocks that form condensates.
- Nucleases: enzymes that cut DNA and RNA, a major weakness of DNA-based materials.
- Peptide nucleic acid (PNA): a synthetic DNA analog with a peptide-like backbone instead of a sugar-phosphate one; it resists enzymes and still pairs with DNA/RNA bases.
- Gamma PNA (γPNA): a PNA variant that the authors used in their construct.
- Microreactor: a tiny compartment where a chemical reaction is confined and sped up. · level: research-level

<details><summary>Original abstract</summary>

Biomolecular condensates are membraneless liquid compartments, which concentrate and sequester key molecules to regulate biochemical activity in the cell. Sequence-programmable, highly-modular synthetic condensates can be designed using the principles of molecular programming to mimic cellular condensate functions for recruiting, organizing and protecting unstable reactants. However, these synthetic nucleic acid-based condensates are limited by their susceptibility to nuclease degradation and instability under harsh conditions, obstacles which limit the field of DNA nanotechnology at large. Peptide nucleic acids (PNAs), synthetic DNA analogs with pseudopeptide backbones instead of phosphodiester backbones, are highly stable even in the absence of counterions, enzyme-resistant, and easily conjugated with peptides, giving them the potential to overcome these stability challenges while retaining the self-assembly capabilities of canonical nucleic acids. In this work, we design and construct the first {gamma}PNA-based programmable condensates. We demonstrate that the incorporation of {gamma}PNA into DNA nanostar scaffolds confers nuclease resistance to otherwise degradable DNA components, effectively stabilizing hybrid condensates in nuclease-rich environments and demonstrating a transferable protective effect. We foresee the application of PNA-based condensates as heat-resistant, droplet-based microreactors capable of concentrating key reactants and accelerating reactions in a highly specific, parallel, and environment-insensitive manner. More broadly, this work is the first demonstration of {gamma}PNA-integration as a strategy for fortification of synthetic nucleic acid nanotechnology systems.

</details>

## Mathematical biology (arXiv)

### [Moving-Interface ODE model: Modeling Spatio-Temporal Heterogeneity in Infectious Disease Transmission](https://arxiv.org/abs/2612.13777)
*Yi Lu, Yanni Xiao, Zhen Jin et al.* · `q-bio.PE` · arXiv:2612.13777v1 · relevance 0.10

- **In one sentence**: The paper introduces a "moving-interface ODE" framework that models infectious disease spread in a homogeneous compartmental system whose transmission domain is bounded by an evolving interface, and analyzes an SIR case study with and without demographic dynamics.
- **In plain words**: Disease models often either treat a population as uniformly mixed, which can lose accuracy, or use detailed spatial models that are hard to analyze and fit to data. This paper proposes a middle path: a simple set of equations for the whole population, where the region in which transmission happens grows or shifts over time along a boundary that moves according to a rule. In an SIR (susceptible-infected-recovered) case study, the authors report that uneven spread of susceptible people over space can lower the final epidemic size and the herd immunity threshold.
- **Why it matters**: It offers a way to bring spatial unevenness into models that stay mathematically tractable, and the text says a specific interface rule recovers the authors' earlier data-driven model, which they present as supporting evidence. Its relevance beyond epidemiology is suggested but not demonstrated in the text.
- **Background needed**: - Compartmental model (SIR): the population is split into susceptible, infected and recovered groups, with equations for how people move between them.
- ODE (ordinary differential equation): equations describing how quantities change over time, without spatial variables.
- Free-boundary problem: a PDE setting where the boundary of the domain is itself unknown and evolves with the solution.
- Basic reproduction number (R0): the average number of new infections caused by one case in a fully susceptible population; a threshold for whether an outbreak takes off.
- Herd immunity threshold: the fraction of the population that must be immune for an outbreak to stop spreading.
- Final epidemic size: the total fraction of the population infected over an outbreak.
- Bistability: the system can settle into one of two stable long-run states depending on starting conditions. · level: research-level

<details><summary>Original abstract</summary>

Spatially heterogeneous models can capture complex transmission patterns, but pose challenges to theoretical analysis and data integration, whereas homogeneous models may lose accuracy. To address this limitation, we introduce the concept of a moving-interface ODE model inspired by the boundary-evolution idea of free-boundary PDEs, in which a finite-dimensional homogeneous system is formulated over a dynamically evolving transmission domain bounded by a moving interface. For infectious disease transmission, we propose a general compartmental model with a general moving interface, where the interface evolution law encompasses three classical free-boundary conditions. Using an SIR model as a case study, we show that, without demographic dynamics, spatio-temporal heterogeneity of susceptibles can reduce both the final epidemic size and the herd immunity threshold. A specific interface evolution law recovers our previous data-driven model, and the consistency between the present theory and earlier empirical findings supports the proposed framework. With demographic dynamics, the basic reproduction number remains the threshold for disease extinction and persistence, with the interface evolution law determining whether persistence leads to a unique stable equilibrium or bistability. Overall, the proposed framework provides a flexible and analytically tractable approach for incorporating spatio-temporal heterogeneity into homogeneous models, with potential applications beyond infectious disease transmission.

</details>

### [Inverse modeling of thermal expansion coefficients in heterogeneous biological tissue, with application to porcine liver](https://arxiv.org/abs/2612.14062)
*Prakarsh Pandey, Alexander McGhee, Audrey Evans et al.* · `q-bio.QM` · arXiv:2612.14062v1 · relevance 0.04

- **In one sentence**: An inverse finite-element thermoelasticity framework estimates spatially varying, possibly orthotropic coefficient-of-thermal-expansion tensor fields from full-field DIC strain measurements, demonstrated on numerical tests and on a porcine liver specimen heated from about 35°C to 50°C.
- **In plain words**: Tissues like liver swell or shrink slightly when they are heated, and this matters for treatments that deliver heat, such as ablation. This paper proposes a computer method that works backward from measured surface-strain maps of heated tissue to estimate how strongly, and in which directions, each part of the tissue expands. The authors tested the method on simulated cases and then applied it to a piece of pig liver heated over roughly 35 to 50 degrees Celsius, reporting expansion values on the order of 10^-4 per degree and some directional (anisotropic) behavior.
- **Why it matters**: Thermal expansion is rarely measured in soft tissue with spatial detail, and it bears on how heat-based therapies deform tissue. The text supports the method's validity only on simulated cases and a single liver specimen, so its general applicability to tissue is not yet shown.
- **Background needed**: - Coefficient of thermal expansion (CTE): fractional change in length per degree of temperature change.
- Tensor field: a direction-dependent quantity that can vary from point to point; "orthotropic" means it has three perpendicular preferred axes.
- Linear thermoelasticity: the standard model of how elastic solids deform under stress and temperature change.
- Finite element method: a numerical technique that splits a body into small pieces to solve equations approximately.
- Inverse modeling: inferring hidden parameters from observed effects, here inferring CTE from measured strains.
- Digital image correlation (DIC): an optical method that tracks surface patterns in photos to compute full-field strain.
- Equilibrium residual: the mismatch left when the estimated parameters are inserted into the force-balance equations; minimizing it is the fitting criterion. · level: research-level

<details><summary>Original abstract</summary>

The thermal expansion of biological tissues is very relevant to energy-based therapeutic interventions, yet the coefficient of thermal expansion (CTE) remains insufficiently characterized, particularly its spatial variation and directional dependence. In this work, we develop an inverse modeling framework based on linear thermoelasticity and the finite element method to estimate CTE tensor fields from experimentally measured strain fields. For prescribed elastic properties and temperature changes, the formulation incorporates mechanical equilibrium and boundary conditions and estimates CTE coefficients by minimizing a discrete equilibrium residual. We evaluate the framework using one- and two-dimensional numerical examples with uniform and spatially varying CTE, including isotropic and orthotropic cases. The verification studies show close agreement for uniform CTE distributions and recover the spatial patterns of heterogeneous distributions. We then apply the framework to experimental measurements of a porcine liver specimen, where full-field strain data are obtained using digital image correlation (DIC) over temperature intervals spanning approximately $35^\circ C$ to $50^\circ C$. The computed CTE values are on the order of $10^{-4}$~$^\circ C^{-1}$ and reveal anisotropic thermal expansion behavior in the porcine liver tissue. This demonstrates a methodology for characterizing the thermal expansion coefficients of biological tissues, and provides a numerical framework to bridge the gap between full-field experimental measurements and mechanistically grounded thermal characterization.

</details>

## Epidemiology

### [Laundered Deaths: Reverse Causation, Estimands and the Implausible Hazard of Stopping GLP-1 Receptor Agonists](https://www.medrxiv.org/content/10.64898/2026.12.08.26369977v1)
*Brophy, J.* · `epidemiology` · medRxiv doi:10.64898/2026.12.08.26369977 v1 · relevance 0.07

- **In one sentence**: A methods paper arguing that a reported hazard ratio of 4.81 for death after stopping GLP-1 receptor agonists in type 2 diabetes is better explained by reverse causation and immortal-time bias than by loss of drug effect, illustrated with a worked example and a null-effect Monte Carlo simulation.
- **In plain words**: Some people who take a diabetes and weight-loss drug (a GLP-1 receptor agonist) stop taking it, and an earlier study linked stopping to a much higher risk of death. This paper checks that claim against randomised trial results and tests, with simulated data for a drug that does nothing, whether the earlier study's method could produce such a result anyway. The authors find that it can: when people stop because they are seriously ill, the method yields inflated death risks.
- **Why it matters**: The reported association is large enough that, if taken at face value, it would matter for clinical advice about stopping treatment. The paper's main contribution is a general warning that discontinuation studies need to be checked against trial evidence and tested by simulation before their results are trusted.
- **Background needed**: - GLP-1 receptor agonists: a class of drugs used for type 2 diabetes and weight loss.
- Hazard ratio (HR): a ratio of how fast events happen in two groups over time; 1 means no difference.
- Randomised trial: participants are assigned to treatment or placebo by chance, which makes comparisons fairer than observational data.
- Reverse causation: the illness causes the outcome-linked behaviour (here, stopping the drug), so the behaviour is wrongly read as the cause.
- Immortal-time bias: time during which a person had to survive to be classified in a group gets credited to that group, which flatters it.
- Estimand: the precise quantity a study aims to measure.
- Target trial: an idealised randomised trial that an observational analysis tries to emulate.
- Monte Carlo simulation: repeated random computer simulations used to test how a method behaves when the true answer is known (here, no drug effect). · level: intermediate

<details><summary>Original abstract</summary>

Background. Observational studies have evaluated the association between drug discontinuation and adverse outcomes. A recent cohort study reported that discontinuing a glucagon-like peptide-1 receptor agonist (GLP-1 RA) in type 2 diabetics was associated with a hazard ratio (HR) of 4.81 for all-cause death. This raises three methodological lessons for drug discontinuation studies. Methods. First, we compared the reported association with the randomised evidence on GLP-1 RAs, using cumulative mortality curves for a trial-like population. Second, we specified the estimand and, in a worked example with exact expected values, compared three ways of allocating person-time to discontinuation. We then defined the corresponding target trial. Third, we used Monte Carlo simulation (100 replications of 10,000 initiators per scenario) of a drug with no effect on any outcome to test whether the study's design and classification rules could reproduce its results. Findings. Inverted, the reported HR implies that continuing treatment reduces all-cause mortality by 79%, against the 12% reduction observed in placebo-controlled randomised trials. Applied to similar GLP-1 RA trial populations, it implies a projected 5-year mortality after stopping of 34%, three times that observed in placebo arms (11%). In the worked example, with no drug effect, the authors' time-split allocation recovered the true rate ratio of 1, whereas assigning discontinuers' earlier follow-up to discontinuation created immortal time favouring discontinuation. In the Monte Carlo simulation, when stopping was unrelated to health, the published design gave HRs of 0.78 to 0.96. When serious illness prompted stopping, it gave HRs of about 2 to 3 for death and near 1 for myocardial infarction or stroke, the pattern seen in the published data. Interpretation. The reported association is better explained by reverse causation, in which deaths that follow illness-driven discontinuation are attributed to the discontinuation, than by loss of drug effect. Studies of discontinuation should check their estimates against randomised evidence, specify the desired estimand and the target trial before analysis, and use simulation to test whether their design can distinguish a true effect of discontinuation from the reasons people stop.

</details>

### [Variant-dependent fecal shedding improves wastewater informed estimation of infectious disease prevalence](https://www.medrxiv.org/content/10.64898/2026.12.04.26369711v1)
*Beckett, S. J.; Cheung, C.; Weitz, J. S.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369711 v1 · relevance 0.06

- **In one sentence**: Compares COVID-19 prevalence inferred from Scottish wastewater viral data, using a quasi-steady-state model, against the Community Infection Survey, and attributes the remaining gaps to variant-dependent differences in fecal shedding.
- **In plain words**: Clinical case counts miss many infections, because they depend on who gets tested and who has symptoms. This paper asks whether testing sewage can give a reasonable estimate of how many people in a population currently have the virus. The authors used public Scottish data from October 2020 to February 2023 and compared a wastewater-based estimate with results from a large household survey.
- **Why it matters**: Wastewater monitoring is cheap and covers whole communities, so if its numbers can be turned into prevalence estimates, it could support outbreak response. The paper suggests the mismatch between sewage and survey signals may reflect how much virus different variants shed, which matters for interpreting future wastewater data; the text does not show how broadly this applies beyond Scotland and COVID-19.
- **Background needed**: - Prevalence: the share of a population that currently has an infection, as opposed to new cases.
- Wastewater surveillance: measuring viral genetic material in sewage to track infection across a community.
- Fecal shedding: how much virus a person excretes in stool, which determines how much reaches the sewer.
- Variant: a genetically distinct version of a virus that may shed differently.
- Community Infection Survey: a large randomly sampled household survey that tests people regardless of symptoms, used as a reference.
- Quasi-steady state approximation: a simplifying mathematical assumption that the system changes slowly enough to be treated as balanced at each moment.
- Zero-shot, parameter-free: the model was applied without being fitted to the survey data beforehand. · level: research-level

<details><summary>Original abstract</summary>

Real-time disease prevalence is challenging to estimate, hampering outbreak response efforts. Clinical cases can under-ascertain disease prevalence because they are biased by test availability, uptake, and towards symptomatic carriers. Community wastewater monitoring offers an alternative approach to estimate disease prevalence at scale. However, there are relatively few direct comparisons between wastewater-inferred and appropriately weighted community surveys, raising questions on whether wastewater signals can be used as more than qualitative indicators of spread and, instead, as real-time proxies for infection prevalence. Here, we utilize publicly available data in Scotland to aggregate and compare wastewater-inferred prevalence against large-scale household surveys of COVID-19. Leveraging a quasi-steady state approximation, we show zero-shot, parameter-free concordance between a wastewater-derived prevalence model compared against Community Infection Survey data in Scotland between October 3, 2020 and February 28, 2023. We then show that differences between wastewater and community survey signals can be explained in terms of differences in shedding rates associated with different viral variants. Our results support the need for calibrating wastewater based epidemiological studies against contemporary viral infections, supporting an integrated wastewater, household survey, and genomic surveillance approach to assessing population-level disease prevalence estimates.

</details>

## Infectious diseases

### [Rapid LAMP Assay Development for Diverse Viral Threats using Machine Learning-Guided Primer Design](https://www.medrxiv.org/content/10.64898/2026.12.07.26369868v1)
*Levine, Z. C.; Abay, T.; Siddiqui, S. M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.07.26369868 v1 · relevance 0.07

- **In one sentence**: A high-throughput platform for designing loop-mediated isothermal amplification (LAMP) primers, tested on Mpox and Lassa virus samples and used to train a machine-learning model that predicts primer amplification speed.
- **In plain words**: Outbreak tests need to be designed quickly and work in simple field settings, even as viruses mutate. This paper describes a faster way to design a simple, equipment-light DNA test (LAMP) and reports how it performed on Mpox samples from Sierra Leone and on Lassa virus samples. The authors also tested over 100,000 synthetic reactions to learn what makes these tests work well and used that data to train a model that predicts which primer designs will amplify quickly.
- **Why it matters**: Field-deployable tests that can keep pace with diverse, changing pathogens matter for outbreak response. The machine-learning element could make future test design more systematic, but the text does not show how it performs on real-world outbreaks beyond the reported agreement figures, and the Lassa results were considerably weaker overall (53% concordance) than for Mpox.
- **Background needed**: - LAMP: a DNA-copying method that runs at a single constant temperature, so it needs no thermal cycler, unlike the qPCR used as the reference standard.
- Primers: short DNA pieces that tell the test which target sequence to copy; LAMP uses several primers at once, making design hard.
- Concordance: the share of samples where the new test and the reference qPCR agree.
- Ct value: the qPCR cycle number at which signal appears; a lower Ct means more virus, so Ct under 30 indicates high viral load.
- Tp: time to positive signal in LAMP.
- ROC-AUC: a 0 to 1 score of how well a model separates positive from negative cases; 0.5 is chance, 1 is perfect.
- Spearman rho: a correlation measure of how well rankings match, from -1 to 1.
- Mpox and Lassa: viral diseases; Lassa virus is genetically diverse across strains. · level: research-level

<details><summary>Original abstract</summary>

Diagnostics for effective outbreak response must be rapidly designed and deployed at the point-of-need while accommodating pathogen sequence diversity. Loop-mediated isothermal amplification (LAMP) offers rapid, low-equipment nucleic acid detection, but its complex primer architecture makes assay design challenging. Here, we optimized a high-throughput platform to accelerate LAMP assay development and generate large-scale experimental datasets for understanding and predicting LAMP primer performance. During the 2025 Mpox outbreak in Sierra Leone, we rapidly designed primers and incorporated them into an extraction-free, portable LAMP assay that achieved 97.8% and 87.5% concordance with the gold-standard qPCR on extracted DNA and direct clinical lesion swabs respectively. For Lassa virus, a highly diverse diagnostic challenge, iterative empirical screening and sequence-guided optimization achieved 53% overall concordance and up to 92.9% concordance to gold-standard RT-qPCR on samples with high viral loads (Ct <30). To identify general determinants of LAMP performance, we designed and tested a synthetic library of over 100,000 LAMP reactions, and found that target abundance, primer identity, and mismatch position strongly influence amplification. We leveraged these data to train a machine-learning (ML) model to predict rapid amplification (Tp <30 min) with ROC-AUC of 0.875 (95% CI, 0.866-0.883) and rank primer sets by amplification speed (Spearman {rho} = 0.739, 95% CI, 0.724-0.754). Together, these advances establish the GLAMP (Guided LAMP) primer design platform, an empirically informed framework for scalable diversity-aware LAMP assay design across any pathogen.

</details>

### [seropredictor: an open-source tool for the joint estimation of antibody kinetics and time-since-infection from serological data](https://www.medrxiv.org/content/10.64898/2026.12.07.26369621v1)
*Bongiovanni, F.; Yman, V.; Smith, L. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.07.26369621 v1 · relevance 0.04

- **In one sentence**: The paper presents seropredictor, an open-source R package that uses a hierarchical Bayesian model (fit in Stan) with a bi-phasic antibody decay model to jointly estimate antibody kinetics and time since infection from serological titre data.
- **In plain words**: Blood tests that measure antibody levels can hint at when a person was last infected, but existing methods often ignore how differently each person's antibodies rise and fall. This paper describes a free software tool, seropredictor, that estimates both how antibodies change over time and how long ago an infection happened, and it tests this on malaria and typhoid data plus simulated data. The authors report that it recovers time since infection reliably across the two pathogens and different antibody measures, and they point out factors that can bias the estimates.
- **Why it matters**: Estimating when infections happened from antibody levels could help researchers work out infection rates and attack rates in populations where case counts are missing. The text does not show how it performs against other established methods, so its practical value beyond these test cases is still to be seen.
- **Background needed**: - Antibody titre: a measure of how much of a specific antibody is in a blood sample.
- Time since infection (TSI): how long ago a person was infected, inferred from antibody levels.
- Bi-phasic decay: antibody levels typically fall quickly at first and then more slowly.
- Hierarchical Bayesian model: a statistical approach that estimates patterns for individuals and the wider group together, while expressing uncertainty through prior assumptions.
- Stan and R: a probabilistic programming language and the statistics software environment in which the tool is built.
- Attack rate and incidence: measures of how many people in a population get infected, and how fast new infections occur.
- Plasmodium falciparum (malaria parasite) and typhoidal Salmonella (causes typhoid fever) are the two pathogens used as examples. · level: research-level

<details><summary>Original abstract</summary>

Serological measures of antibody titres can provide information on immunity to disease and allow for inference of time-since-infection (TSI). Traditional serological methods for characterising infection history do not account for individual variation in antibody titres, while current, more advanced methods can be less accessible because of complex algorithms or designs tailored to specific datasets and diseases. To address these challenges, we created an open-source R package called seropredictor that uses a hierarchical Bayesian framework in Stan, built on a mechanistic bi-phasic decay model to both infer antibody kinetic dynamics and estimate TSI for a cohort of individuals. Using two serological samples from patients with Plasmodium falciparum and typhoidal Salmonella infections, together with simulated data, we show that seropredictor reliably recovers TSI across pathogen types and different types of antibody measurement. Additionally, we outline potential sources of bias in estimates, such as sample timing, intervals between samples, and the choice of prior when predicting TSI. Our analysis outlines key considerations for users of seropredictor to ensure reliable TSI estimation. Our study highlights seropredictor as a robust and flexible tool adaptable to different diseases for accurately inferring infections even with limited serological data. This open-source framework helps users extract information on immune responses and the relationship between antibody levels and infection time, with potential applications for calculating epidemiological measures such as incidence and attack rate.

</details>

## Public and global health

### [Automated genomic surveillance report cards to enable pathogen control and elimination exemplified by cholera](https://www.medrxiv.org/content/10.64898/2026.12.07.26369863v1)
*Naughton, E. P.; Kasonde, M.; Coghlan, A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.07.26369863 v1 · relevance 0.12

- **In one sentence**: The paper presents VibReport, an open-source tool that turns Pathogenwatch genomic analysis output for Vibrio cholerae into four tiered report cards, checking genomes against the GTFCC genomic definition of epidemic cholera.
- **In plain words**: Cholera is a diarrhoeal disease that several countries aim to eliminate by 2030. This paper describes a free software tool, VibReport, that takes the output of a standard genome-analysis platform and writes plain reports for different readers, from a one-page summary to a full technical report. The reports check bacterial genomes against an internationally agreed genetic definition of epidemic cholera, which bears on whether a country can be declared cholera-free.
- **Why it matters**: Genome sequencing only helps public health if its results reach officials in a usable form, and this paper addresses that gap for a disease with a formal elimination target. The text presents the reporting approach as applicable to any pathogen that has a genomic case definition, but it does not report any field testing or outcome data, so its practical impact is not yet shown.
- **Background needed**: - Genomic surveillance: routinely sequencing pathogen genomes to track outbreaks and spread.
- Vibrio cholerae: the bacterium that causes cholera.
- Pathogenwatch: an online platform that analyses bacterial genome data.
- GTFCC (Global Task Force on Cholera Control): an international group whose guidelines define epidemic cholera partly by genetic markers.
- Genomic case definition: a rule that classifies a case as part of an outbreak based on its genome sequence.
- Elimination target: the 2030 goal to end certain vaccine-preventable diseases in set areas.
- Open-source: software whose code is publicly available for anyone to use or modify. · level: intermediate

<details><summary>Original abstract</summary>

Falling sequencing costs have made pathogen genomic surveillance increasingly attainable, but its true value depends on whether genomic data reach decision-makers in formats that inform actionable decisions. Several vaccine-preventable diseases, including cholera, are targeted for elimination by 2030. Meeting such targets requires genomic evidence to be interpretable by public health teams and decision-makers, not by bioinformaticians alone. Genomic definitions have been incorporated into international cholera control guidelines by the Global Task Force on Cholera Control (GTFCC), offering an opportunity to use genomic reporting to support data-driven public health decision-making. Here, we use cholera as the exemplar for genomic reporting in support of pathogen elimination by presenting VibReport, an open-source application that converts the output of a routine analysis in the Pathogenwatch platform, into four 'genomic surveillance report cards', tailored to distinct audiences, from one-page Executive Summaries to exhaustive reports. Crucially, our reports assess Vibrio cholerae genomes against the GTFCC definition for epidemic cholera, with direct implications for a country's cholera-free status. Together, Pathogenwatch and VibReport lower the barrier to using genomics to inform and report on cholera outbreaks, with VibReport's reporting framework being applicable to any pathogen for which a genomic case definition exists.

</details>

### [Cost-Effectiveness of Ibogaine-Assisted Therapy Compared With Methadone and Buprenorphine for Opioid Use Disorder: A US Medicaid Perspective](https://www.medrxiv.org/content/10.64898/2026.12.05.26369517v1)
*Marseille, E.; Bertozzi, S. M.; Kahn, J. G.* · `health economics` · medRxiv doi:10.64898/2026.12.05.26369517 v1 · relevance 0.07

- **In one sentence**: A three-arm Markov cohort model from a US Medicaid perspective compares ibogaine-assisted therapy with methadone and buprenorphine for opioid use disorder, reporting net monetary benefit at 12 months, 5 years and 20 years alongside value-of-information estimates.
- **In plain words**: This paper asks whether ibogaine, a psychedelic plant compound given in a supervised treatment course, is worth paying for under public insurance (Medicaid) as a treatment for opioid addiction, compared with the standard medicines methadone and buprenorphine. The authors built a computer model of adults starting treatment at age 40 and estimated costs and health gains. They found ibogaine is not cost-effective at 12 months or 5 years, and only looks favorable over 20 years if people stay abstinent well beyond the first year.
- **Why it matters**: Medicaid coverage decisions for new addiction treatments depend heavily on how long benefits last, and this paper shows the answer hinges on a single uncertain input: long-term abstinence. It also suggests that future trials should follow participants for longer and count abstinence among everyone who starts treatment, not only those who finish. The text does not establish whether real-world abstinence will persist, so the conclusions depend on assumptions the model makes.
- **Background needed**: - Opioid use disorder: a chronic condition of compulsive opioid use; standard medications include methadone and buprenorphine.
- Ibogaine: a psychoactive compound from an African shrub, studied as a one-time treatment for addiction; its evidence base is small observational series, and it carries cardiac safety risks not discussed in this summary.
- Medicaid perspective: costs are counted from the view of the US public insurance program.
- Markov model: a simulation that moves a hypothetical cohort between health states (e.g., abstinent, relapsed, dead) in time steps.
- QALY (quality-adjusted life-year): one year of life in full health; used to compare benefits.
- Net monetary benefit: health gains converted to dollars at a set price per QALY ($100,000 here), minus cost.
- EVPI / EVSI: expected value of perfect information and of sample information; estimates of how much it is worth to resolve uncertainty, here through further research. · level: research-level

<details><summary>Original abstract</summary>

Objectives: To estimate the cost-effectiveness of ibogaine-assisted therapy (IAT) compared with methadone and buprenorphine for opioid use disorder from a US Medicaid perspective, and the value of further research. Methods: Three-arm, six-state Markov cohort model of adults starting treatment at age 40. Abstinence after IAT follows a relapse curve set so that 29.5% of all who start IAT remain abstinent at 12 months, pooled from the two observational series with 12-month follow-up; a durability input governs abstinence beyond 12 months. The ibogaine price was assumed to be $5,000 per course. Outcomes were net monetary benefit (NMB) at $100,000 per quality-adjusted life-year (QALY) at 12 months, 5 and 20 years, and the expected value of perfect and sample information. Results: At 12 months IAT cost $11,420 more than methadone for 0.0217 fewer QALYs and was not cost-effective at any price, including zero. At 5 years methadone remained preferred, by $5,149. If abstinence continues to decline along the fitted curve, IAT overtakes methadone at 6.7 years and exceeds its NMB by $33,790 at 20 years; if abstinence ended at 12 months, methadone would be preferred at every horizon. IAT and methadone tie at 5 years if 32.7% of all who start IAT remain abstinent at 12 months, and at 20 years if 20.5% do. Per-person EVPI was $4,240 (5 years) and $4,991 (20 years), of which abstinence at 12 months accounted for 48% and 30%, respectively. Extending follow-up of a 200-person study from 12 to 24 months raised its value from $1,027 to $1,453 per future patient for a 20-year decision. Conclusions: IAT is not cost-effective for Medicaid at 12 months or 5 years and becomes so at longer horizons only if abstinence persists well beyond 12 months. Trials should measure continuous abstinence among all who start treatment and follow participants beyond the endpoint that licensure requires.

</details>

## Psychiatry and neurology

### [PPP2R5D-related parkinsonism: results from a large global multi-ancestry analysis](https://www.medrxiv.org/content/10.64898/2026.12.08.26368981v1)
*Keller Sarmiento, I. J.; Bovenzi, R.; Cogan, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.08.26368981 v1 · relevance 0.15

- **In one sentence**: A large multi-ancestry genetic screen of Parkinson's disease cohorts links rare pathogenic PPP2R5D variants to a mostly early-onset, levodopa-responsive parkinsonism, sometimes without the classic Jordan syndrome features.
- **In plain words**: Researchers looked for rare changes in a single gene, PPP2R5D, in tens of thousands of people with Parkinson's disease and in a smaller group of healthy controls. They found disease-causing changes in 23 unrelated people, which is about 0.046% of those with Parkinson's. Most of these carriers developed symptoms before age 50, and most responded to levodopa, the standard Parkinson's medication.
- **Why it matters**: Finding a gene that explains some early-onset Parkinson's cases could help with diagnosis and treatment choices for those patients. The paper also suggests the gene's link to Parkinson's can appear without the developmental and seizure features seen in Jordan syndrome, which may widen how doctors think about the condition. The work is observational and rests on a small number of carriers, so the size of the effect across all patients is still uncertain.</why>
<parameter name="background">- Parkinsonism: a group of movement symptoms (tremor, slowness, stiffness) like those of Parkinson's disease.
- Early-onset: symptoms beginning before age 50.
- PPP2R5D: a gene that helps regulate other proteins in brain cells; rare changes in it cause Jordan syndrome, a developmental disorder with intellectual disability, autism features and epilepsy.
- Pathogenic / likely pathogenic variant: a genetic change judged to cause disease. "Variant of uncertain significance" means the effect is not yet known.
- Missense variant: a change that swaps one amino acid for another in the protein. Loss-of-function variant: a change that likely switches the gene off.
- Levodopa: a drug that replaces the brain chemical dopamine; response to it is a common feature of Parkinson's.
- Deep-brain stimulation: surgery placing electrodes in the brain to ease movement symptoms.
- Multi-ancestry: the study includes people of many genetic backgrounds.</background>
<parameter name="difficulty">intermediate

<details><summary>Original abstract</summary>

Background: Pathogenic variants in PPP2R5D are known to cause Jordan syndrome, a neurodevelopmental disorder featuring intellectual disability, autism spectrum disorder, and epilepsy. Parkinsonism has been described in a small number of individuals. Objective: Here, we report the identification of PPP2R5D pathogenic or likely pathogenic variants in a large global Parkinson's disease cohort and define the genetic and clinical spectrum of PPP2R5D-related parkinsonism. Methods: We screened for exonic and splice-site PPP2R5D variants in 50,304 individuals with Parkinson's Disease across 11 ancestries from the Global Parkinson's Genetics Program, the Parkinson's Foundation PD GENEration study, and the Paris Brain Institute cohorts, and 15,312 controls from the Global Parkinson's Genetics Program. Results: Seven pathogenic or likely pathogenic missense variants were identified in 23 unrelated individuals with Parkinson's Disease (0.046%). Three additional missense variants of uncertain significance located within mutational hotspots and two predicted loss-of-function variants were identified in five individuals with PD and prioritized for further phenotypic characterization. Among pathogenic and likely pathogenic variant carriers, 87% (20/23) had early-onset parkinsonism (before age 50 years). Levodopa responsiveness was documented in all individuals with available data. Clinical benefit from deep-brain stimulation was reported in all three treated individuals with available outcome data. Clinical features of Jordan Syndrome were reported in 12 out of 16 individuals with available data (75%). Conclusions: Our study represents a large-scale, multi-ancestry characterization of PPP2R5D-related parkinsonism, showing that it frequently presents as an early-onset, levodopa-responsive parkinsonism phenotype, sometimes in the absence of Jordan syndrome features. These findings support inclusion of PPP2R5D in the diagnostic work-up of early-onset Parkinson's Disease.

</details>

### [Fast α-synuclein seeding kinetics and amyloid-β co-pathology predict accelerated cognitive decline in Parkinson's Disease: A Cross-Sectional and Longitudinal Analysis](https://www.medrxiv.org/content/10.64898/2026.12.07.26369817v1)
*Zeynali, M.; Xiao, B.; Hien Ng, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.07.26369817 v1 · relevance 0.10

- **In one sentence**: In Parkinson's disease patients from the PPMI cohort, faster alpha-synuclein seeding kinetics (time to threshold in CSF seed amplification assays) were associated with lower CSF amyloid-β and tau levels, and patients with both amyloid-β positivity and fast kinetics showed steeper MoCA cognitive decline over 10 years in this analysis.
- **In plain words**: This study looks at whether Parkinson's disease is partly shaped by a second protein problem linked to Alzheimer's, and whether the speed at which a lab test detects abnormal protein clumps in spinal fluid matters. Researchers measured Alzheimer's-related markers in spinal fluid from almost 1,000 people with Parkinson's and followed a subgroup for up to 10 years. They report that faster-seeding cases had lower levels of these markers, and that people with both amyloid and fast seeding declined faster on a cognitive test.
- **Why it matters**: Parkinson's varies widely from person to person, and a way to sort patients into biologically defined groups could help predict who will decline faster and who might be suited to particular treatments. The finding is still preliminary: it is an observational association from one cohort, and the summary does not show whether the subgroup pattern would hold in other populations or whether it changes treatment decisions.
- **Background needed**: - Parkinson's disease (PD) is a brain disorder marked by movement problems; it can also affect thinking.
- Alpha-synuclein is a protein that clumps abnormally in PD; amyloid-β and tau are proteins linked to Alzheimer's disease.
- Seed amplification assay (SAA): a lab test that amplifies tiny amounts of misfolded alpha-synuclein so they can be detected in spinal fluid (CSF).
- Time to threshold (TTT): how many hours the SAA takes to produce a detectable signal; shorter times are called "fast."
- PPMI: the Parkinson's Progression Markers Initiative, a large public study that collects clinical data and biological samples.
- MoCA: Montreal Cognitive Assessment, a brief screening test for thinking ability.
- Odds ratio (OR) below 1 means a lower chance of the marker being present or higher in the group compared.
- Linear mixed models: statistics for tracking repeated measurements over time in the same people. · level: research-level

<details><summary>Original abstract</summary>

Background: Parkinson's disease (PD) heterogeneity may stem from interactions between -synuclein aggregation and Alzheimer's disease (AD) co-pathologies. Quantitative kinetic measures from cerebrospinal fluid (CSF) -synuclein seed amplification assays (SAAs), such as time to threshold (TTT), may capture biologically meaningful variation beyond binary positivity. However, the relationship between SAA-derived kinetics and AD biomarkers in PD remains unclear. We investigated cross-sectional and longitudinal associations between TTT and AD biomarkers in PD. We also assessed whether any novel biomarker-based PD subtype shows more severe progression. Methods: Baseline CSF AD biomarkers (A{beta}42, A{beta}40, t-tau, p-tau181) were compared across SAA qualitative (positive/negative) and quantitative (Fast/Slow TTT) groups. Linear mixed models were used to evaluate the longitudinal changes in AD biomarkers across SAA quantitative groups and disease trajectories for the potentially biological PD subtype. Findings: Among 931 idiopathic PD patients (Projects 125 and 159, n = 510; Project 283, n = 890) from the PPMI cohort, lower A{beta}42, A{beta}40, t-tau, and p-tau181 levels were significantly associated with the fast TTT group (all ORs<1, p<0.05). These biomarkers remained significantly lower in the fast TTT group across all available follow-up visits. Clinically, the subgroup with simultaneous A{beta} positivity and fast TTT showed a significantly steeper decline in MoCA scores than the A{beta}-positive/slow TTT group over 10 years of follow-up (-0.34 vs -0.18 points/year, p=0.016). Interpretation: Fast -synuclein seeding kinetics in PD were significantly associated with A{beta} positivity. This may help identify a potentially distinct biological PD subtype with concurrent fast TTT and A{beta} positivity that predicts aggressive cognitive decline over 10 years, supporting biomarker-based stratification for precision medicine.

</details>

## Oncology

### [The burden of cancer in Africa in 2024 and projected burden to 2050: a country-level analysis of GLOBOCAN estimates for 54 African countries and territories](https://www.medrxiv.org/content/10.64898/2026.12.07.26369830v1)
*Mate, O.; Ibrahim, B.; Mohammed, S.-a. H. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.07.26369830 v1 · relevance 0.07

- **In one sentence**: A country-by-country analysis of GLOBOCAN 2024 cancer estimates for 54 African countries and territories, covering incidence, mortality, sex and site patterns, and demographic-only projections to 2050.
- **In plain words**: This paper looks at how many people in Africa get cancer and die from it, using the newest global cancer estimates for 2024. The authors break the numbers down by country, region, sex and type of cancer. They also estimate how much the totals would rise by 2050 if only population growth and ageing changed, with disease rates held as they are today.
- **Why it matters**: The continent-wide figures the paper cites rely on earlier estimate releases, so updated country-level numbers can help health planners set priorities. The paper's point that large countries and high-risk countries differ is useful for planning, though the projections only reflect demographics and do not model future changes in risk or care.
- **Background needed**: - GLOBOCAN is a periodic global estimate of cancer cases and deaths produced by the International Agency for Research on Cancer, published through the Global Cancer Observatory.
- Incidence means new cases; mortality means deaths.
- Age-standardized rate (ASR) adjusts for differences in age structure, so countries with young or old populations can be compared fairly, per 100,000 people.
- Mortality-to-incidence ratio (MIR) is deaths divided by new cases; a higher value roughly signals poorer survival.
- Projections here hold 2024 age-specific rates constant, so they show only the effect of population growth and ageing.
- Registration means systematic recording of cancer cases; many African countries have limited registries, so estimates rely on modelling. · level: intermediate

<details><summary>Original abstract</summary>

Background: Cancer is an increasing cause of premature death in Africa, but continental estimates rely on earlier GLOBOCAN releases. We used GLOBOCAN 2024 to describe the cancer burden in Africa by country, UN sub-region, sex and cancer site, and to quantify how population growth and ageing alone would change it by 2050. Methods: We analyzed GLOBOCAN 2024 estimates from the Global Cancer Observatory for 54 African countries and territories: new cases, deaths, age-standardized rates (ASR), projections to 2050, 35 cancer sites and deaths by sex. We calculated mortality-to-incidence ratios (MIR), male:female death ratios and projected changes. Projections hold 2024 age-specific rates constant, reflecting demographic change only. Results: In 2024 Africa had 1,215,256 new cancer cases and 726,250 deaths (MIR 0.60). Five countries (Nigeria, Egypt, South Africa, Ethiopia and Algeria) accounted for 44.7% of cases. National incidence ASR ranged from 54.5 to 266.3 and mortality ASR from 36.3 to 181.6 per 100,000. Breast (19.0% of cases), cervical, prostate, colorectal and liver cancers were most frequent. Women accounted for 53.9% of deaths; male predominance was largely confined to Northern Africa. By 2050, annual cases would reach 2.64 million (+118%) and deaths 1.64 million (+125%), with the fastest growth in Eastern and Middle Africa. Conclusions: On demographic trends alone, cancer cases and deaths in Africa would more than double. Absolute burden and age-standardized risk are concentrated in different countries, so planning should consider both. Priorities are stronger registration, prevention, early detection of breast and cervical cancer, and expanded treatment and palliative capacity.

</details>

## Health informatics and medical AI

### [A Multimuscle Surface EMG Study Relating Perceived Fatigue and Clinician-Rated Muscle Tightness During Isometric Contraction](https://www.medrxiv.org/content/10.64898/2026.12.09.26368929v1)
*Lim, J.; Lu, L.; Goonewardena, K. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26368929 v1 · relevance 0.05

- **In one sentence**: A multi-muscle surface EMG study of 40 people performing an isometric task compares self-reported and clinician-rated muscle fatigue and tests machine learning classifiers and regression models that link EMG features to each assessment.
- **In plain words**: Doctors and therapists often judge muscle fatigue by touch or by asking patients how tired they feel, and both methods are subjective. This study recorded electrical activity from nine arm and shoulder muscles in 40 people holding a steady contraction, and had both the participants and clinicians rank which muscles felt most fatigued. The rankings differed significantly, and computer models trained on the electrical signals could partly tell fatigued from non-fatigued muscles.
- **Why it matters**: Objective, continuous sensor measures of fatigue could complement subjective judgement in rehabilitation and workplace health monitoring, but the signals are hard to interpret clinically. The text suggests this work tries to connect sensor features to what people perceive and what clinicians feel by palpation, though its clinical value beyond this sample is not shown.
- **Background needed**: - Surface EMG (sEMG): electrodes on the skin that record the electrical activity of muscles when they contract.
- Isometric contraction: muscle works hard without visibly changing length, like pushing against a fixed wall.
- Muscle fatigue: the temporary drop in a muscle's ability to produce force after sustained effort.
- Palpation: a clinician assessing tissue by pressing and feeling it with the hands.
- Classifier: a machine learning model that sorts inputs into categories, here fatigued versus non-fatigued.
- AUC-ROC: a 0 to 1 score of how well a classifier separates two groups; 0.5 is chance, 1 is perfect.
- Mean absolute error (MAE): the average size of prediction errors, in the units of the score being predicted. · level: research-level

<details><summary>Original abstract</summary>

Muscle fatigue lacks a universally accepted assessment standard; while commonly used approaches, such as self-report or clinician palpation, are subjective and episodic for continuous monitoring. Surface electromyography (sEMG) provides objective, real-time information but remains underutilized due to poor interpretability, leaving a gap between sensor-derived measures and clinical practice. To address this, we collected high-quality sEMG signals from nine upper-limb muscles in 40 participants performing an isometric task, with fatigue evaluated by both clinicians and participants. First, by comparing post-task top-three fatigue rankings from subjects (SF) and clinicians (CF), we showed using a rank-based test that these rankings differed significantly, demonstrating inconsistency between subjective and clinical perspectives and supporting ranking as a practical means of identifying fatigued versus non-fatigued muscles. Building on this, we identified key sEMG features associated with the two types of fatigue assessment, and trained eight machine learning classifiers to discriminate between fatigued and non-fatigued states. The best area under the receiver operating characteristic curve (AUC-ROC) was 0.878 for CF assessment and 0.753 for SF assessment. We further performed regression analysis to examine associations between sEMG features and CF assessment scores, with the most accurate prediction yielded a mean absolute error (MAE) of 0.107 on the anterior deltoid muscle. These results characterize engineered sEMG features corresponding to perceived fatigue and palpation-based tightness. The study provides a quantitative basis for examining complementary information provided by perception, palpation and electrophysiology on muscle fatigue assessment.

</details>

### [From the computer lab to the clinic: a packaging approach for lifecycle management of AI clinical decision support tools](https://www.medrxiv.org/content/10.64898/2026.12.07.26369834v1)
*Free, R. C.; Ifeajika, N.; Maniatopoulos, G.* · `health informatics` · medRxiv doi:10.64898/2026.12.07.26369834 v1 · relevance 0.04

- **In one sentence**: This paper proposes and feasibility-tests a software "packaging" approach that bundles an AI clinical decision support tool with its data, evidence and metadata so it can be reconstructed and reused across its lifecycle, evaluated on a synthetic dataset.
- **In plain words**: Few AI tools meant to help doctors make decisions actually get used in hospitals, and part of the reason is technical: moving a model from a developer's computer into clinical systems and then monitoring it is hard. The authors built a prototype software tool that wraps a sample AI decision-support tool, its evidence and its information into one package. They showed that this package could be rebuilt and tested in different computing setups, using fake patient data.
- **Why it matters**: Getting AI tools from research into routine care is a widely recognised problem, so a standard way to carry tools and their evidence through each stage could matter. The text, however, only shows technical feasibility with synthetic data and states that clinical impact is still untested, so its practical value is unproven.
- **Background needed**: - Clinical decision support (CDS): software that suggests or flags information to help clinicians make decisions.
- AI-CDS: CDS that uses machine learning or other AI models.
- Translational lifecycle: the path from building a tool, to testing it, to installing it in clinics, to monitoring it afterwards.
- Serialisation: saving a software object as a file or data structure that can be stored and later restored.
- Provenance: a record of where data and models came from and how they were made.
- Model governance: rules and oversight for how models are approved, updated and retired.
- Synthetic data: artificial records that mimic real data without describing real patients.
- Feasibility: showing something can work technically, not that it works well in practice. · level: intermediate

<details><summary>Original abstract</summary>

Objectives Despite their potential to address many challenges facing healthcare, a limited number of algorithmic and artificial intelligence-based clinical decision support tools (AI-CDS) have been deployed in clinical practice. Technical reasons for this extend beyond model development, across evaluation, integration, deployment and post-deployment monitoring. This study explores how a software-driven 'packaging' approach could reduce technical barriers to implementation. Methods A prototype software tool was developed to demonstrate and evaluate the packaging approach, incorporating a tiered serialisation and reconstruction methodology. An exemplar package for AI-CDS was created alongside a synthetic data set to evaluate the technical feasibility. Results Based on existing standards, a package design which can incorporate and manage information and evidence collected across the AI-CDS translational lifecycle was created. Its technical feasibility was demonstrated using the prototype tool. The exemplar AI-CDS package was successfully reconstructed and evaluated across different computational environments using the synthetic data set. Discussion Extrapolating the approach into a software-driven framework could enable information generated during tool development and evaluation to be reused or updated during subsequent stages. Mapping the proposed framework against recognised requirements for healthcare AI implementation identified multiple domains it could support including provenance, validation, explainability, monitoring, model governance and regulatory evidence generation. Conclusion This study demonstrates the feasibility of a packaging approach and explores its potential for reducing technical and implementation barriers that currently limit adoption of AI-CDS. However, further development and subsequent evaluation would be required to determine whether the approach would improve clinical implementation.

</details>

## Econometrics and applied economics

### [Structural density estimation under endogeneity](https://arxiv.org/abs/2612.13858)
*Alexander Mayer, Dominik Wied* · `econ.EM` · arXiv:2612.13858v1 · relevance 0.15

- **In one sentence**: The paper develops estimation and uniform inference methods for the structural density (the derivative of the structural distribution function) in a triangular model with endogenous regressors, comparing two distribution-regression-based estimators and showing they coincide asymptotically under local cubic specifications with robust bias correction.
- **In plain words**: The paper is about estimating the full shape of a relationship's outcome distribution when the explanatory variable is correlated with unobserved factors, so ordinary methods would be biased. The authors build two related estimators of that distribution's density and show they give the same answer in large samples under a specific smoothing choice. They also report simulations and two applications, to Engel curves (spending on goods as income changes) and to an earnings equation.
- **Why it matters**: Uniform confidence bands with asymptotically exact coverage give researchers a principled way to show uncertainty across the whole density, not just at single points. The text does not say how widely these methods will be adopted, so their practical reach is unclear.
- **Background needed**: - Structural distribution function: the distribution of an outcome had the explanatory variable been set exogenously, as in a causal model.
- Density: the derivative of a distribution function, describing how likely values are to fall in each range.
- Endogeneity and triangular model: the regressor is correlated with the error, and an instrument is used in a two-stage system to handle this.
- Distribution regression: modelling the probability that the outcome falls below each threshold, as a function of covariates.
- Local polynomial smoothing: estimating a curve by fitting low-order polynomials within a moving window of data.
- Bias correction and uniform confidence bands: adjusting estimates for smoothing bias and constructing bands that cover the whole curve with a stated probability. · level: research-level

<details><summary>Original abstract</summary>

We develop techniques for estimation and inference on the structural density, the derivative of the distribution structural function, in a triangular model. We compare two estimators built on the same distribution regression: one smooths the estimated distribution structural function with local polynomials, the other differentiates the moment conditions. Both estimators coincide asymptotically for the local cubic specifications for which robust bias correction yields uniform confidence bands with asymptotically exact coverage. Simulations and applications to Engel curves and to a distributional Mincer earnings equation show the usefulness in finite samples.

</details>

### [Functional Difference-in-Differences](https://arxiv.org/abs/2612.15145)
*Florian Heinrichs (FH Aachen - University of Applied Sciences), Martin Schumann (Maastricht University)* · `econ.EM` · arXiv:2612.15145v1 · relevance 0.10

- **In one sentence**: The paper extends difference-in-differences causal methods to curve-valued outcomes, with identification under pointwise parallel trends, a function-valued central limit theorem, multiplier-bootstrap simultaneous bands, and functional equivalence tests for pre-trends.
- **In plain words**: The paper studies how to measure the effect of a policy or event when each unit's outcome is a whole curve over time or across a day, such as half-hourly electricity use, rather than a single number. The authors show that, with simultaneous adoption, the effect can be estimated by running the usual two-way fixed effects event-study regression at every point of the curve. They also provide confidence bands around the effect curve and tests for whether the pre-event trends are close enough to parallel.
- **Why it matters**: Many datasets now record full curves (load profiles, wage quantile curves) rather than scalars, and standard difference-in-differences tools do not directly handle them. The text's application to London household load curves around a time-of-use tariff shows one concrete use; broader impact beyond these examples is not established in the text.
- **Background needed**: - Difference-in-differences: comparing the change over time in a treated group against a comparison group, to estimate a causal effect.
- Parallel trends: the assumption that, absent treatment, treated and comparison groups would have changed by the same amount.
- Event study: a regression that tracks the effect in periods before and after treatment; pre-treatment coefficients act as placebo checks.
- Two-way fixed effects: regression controls for unit-specific and time-specific levels.
- Functional data: observations that are curves; here the analysis is done separately at each point of the curve and then combined.
- Central limit theorem (function-valued): the result that averages of curves are approximately normally distributed, used to build confidence bands.
- Multiplier bootstrap: a resampling method for approximating the distribution of test statistics.
- Equivalence test: tests whether an effect is small enough to be negligible, rather than whether it is zero.
- Nadaraya-Watson smoothing: a kernel method for turning noisy, discretely sampled points into a smooth curve. · level: research-level

<details><summary>Original abstract</summary>

We develop difference-in-differences methods for panel data with curve-valued outcomes. In the canonical simultaneous-adoption design, the functional average treatment effect on the treated is identified under parallel trends imposed pointwise along the curve, and the estimator coincides with the usual two-way fixed effects event-study regression run at every point of the curve. We establish a function-valued central limit theorem for the multi-period event-study process and construct multiplier-bootstrap simultaneous confidence bands. To assess parallel trends, we extend equivalence tests for pre-trends from scalars to curves, allowing researchers to test whether placebo deviations are negligible in the supremum, mean, or root-mean-square norm. The asymptotic theory remains valid when curves are observed on a discrete grid with measurement error after Nadaraya-Watson smoothing. Monte Carlo experiments and an application to London household half-hourly load curves around a time-of-use tariff illustrate the methods. A supplement illustrates staggered cohort contrasts of state wage quantile curves.

</details>

## Economic theory

### [Lim-Average Equilibrium in Stochastic Games](https://arxiv.org/abs/2612.15000)
*Abraham Neyman* · `econ.TH` · arXiv:2612.15000v1 · relevance 0.06

- **In one sentence**: The paper defines a long-run average-payoff equilibrium concept (lim-average ε-equilibrium) for stochastic games and proves existence under affine payoffs and transitions over convex semialgebraic action sets.
- **In plain words**: The paper studies games where several players repeatedly make choices while the state of the world changes randomly over time, and they care about their average payoff over a very long horizon. The authors define a notion of "almost-optimal" play, called an ε-equilibrium, that works across several standard ways of measuring long-run average payoffs. They show that such an equilibrium always exists under certain conditions, including finite games where players randomize.
- **Why it matters**: Long-run average payoffs are a common way to evaluate repeated strategic interaction, but different reasonable measures can disagree, so an equilibrium that holds under all of them is useful. The text claims it covers finite games with mixed actions as a special case; its wider relevance beyond that is not established in the excerpt.
- **Background needed**: - Game theory: a equilibrium is a set of strategies where no player gains by unilaterally switching; an ε-equilibrium allows gains of at most ε.
- Stochastic game: a repeated game in which the state changes randomly depending on players' actions.
- Mixed action: randomizing over pure choices with set probabilities.
- Average payoff: the mean of per-period payoffs over many periods; "limit inferior/superior" are the lowest and highest values such averages approach.
- Semialgebraic set: a set describable by polynomial inequalities, a technical condition on action spaces.
- Patient valuation: a way of weighting future payoffs that values the future nearly as much as the present. · level: research-level

<details><summary>Original abstract</summary>

We introduce a notion of long-run average equilibrium for stochastic games, called a lim-average $\varepsilon$-equilibrium. We prove existence for every $\varepsilon>0$ in stochastic games with finitely many players and states, bounded convex semialgebraic action sets in finite-dimensional Euclidean spaces, and stage payoffs and transition probabilities that are affine in each player's action. In particular, the result applies to finite stochastic games with observable mixed actions. Every lim-average $\varepsilon$-equilibrium is an $\varepsilon$-equilibrium under each of four familiar payoff criteria. One may take the expectation of the limit inferior or the limit superior of the realized average payoffs, or take the limit inferior or the limit superior of the expected average payoffs. For every player and every unilateral deviation, the limit superior, as $n\to\infty$, of the gain in expected $n$-stage average payoff is at most $\varepsilon$. Equivalently, the same profile is an $\varepsilon$-equilibrium for every patient valuation of the stream of expected stage payoffs.

</details>

### [Learning to Compete: Intellectual~Property and Generative AI](https://arxiv.org/abs/2612.15389)
*Peter Achim* · `econ.TH` · arXiv:2612.15389v1 · relevance 0.06

- **In one sentence**: A differentiated-product competition model in which generative AI is a production technology that learns from existing works, used to analyze how intellectual property rights over training inputs and outputs should be assigned.
- **In plain words**: This paper asks how copyright-style rules should treat generative AI, which learns from existing creative works and then competes with the people who made them. The authors build an economic model in which the AI's accuracy depends on how much and what kind of material it was trained on. They report that individual rights over training inputs can let AI competition shrink human output enough to limit the AI's own future learning, while collective rights keep creators producing but may make gathering training data commercially impractical.
- **Why it matters**: The text summarizes theoretical findings only, with no empirical data, so its conclusions depend on the model's assumptions. It is relevant to ongoing debates over AI training data, licensing, and creator compensation, but the text does not show how the results would apply in practice.
- **Background needed**: - Intellectual property (IP): legal rights such as copyright that control who may use or copy creative works.
- Generative AI: software that produces new text, images, or other content in response to prompts, after being trained on large collections of existing works.
- Differentiated-product competition: a economic model where products are similar but not identical, so sellers compete on variety and quality rather than only price.
- Statistical learning: methods by which a system improves its predictions or outputs by analyzing examples; here, more and better training works mean more accurate AI output.
- Input rights vs. output protection: input rights govern whether works may be used to train AI; output protection governs whether AI-generated or competing works can copy or substitute for protected ones.
- Theoretical paper: it builds and analyzes a model rather than reporting experiments or measured data. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a microeconomic framework for generative AI as a prompt-responsive production technology whose productive capabilities are learned from existing intellectual works. The quantity and composition of the training corpus determine how accurately the technology can produce works with particular characteristics. By integrating statistical learning with a model of differentiated-product competition, the paper examines the economic foundations and optimal design of intellectual property rights. Under individual input rights, competition from AI can reduce intellectual production sufficiently to constrain its own learning. Collective input rights sustain production incentives but can make the acquisition of training information commercially infeasible. Output protection can simultaneously increase human production and improve AI accuracy by inducing the production of informative works. The optimal assignment of intellectual property rights depends on the differentiation of intellectual works, the efficiency of learning, and the commercial feasibility of compensating creators.v `b

</details>

## Game theory and algorithmic economics

### [Tight Approximation Bounds for Clock Auctions](https://arxiv.org/abs/2612.15114)
*Mahyar Afshinmehr, Josh Ascher, Arash Ashuri et al.* · `cs.GT` · arXiv:2612.15114v1 · relevance 0.14

- **In one sentence**: The paper shows that clock auctions, and any obviously strategyproof auction, must lose a Θ(log n / log log n) factor in welfare in binary single-parameter settings, via a matching randomized prior-free upper bound, and that deterministic prior-free clock auctions lose Ω(log n).
- **In plain words**: This paper studies auctions that sell items by raising a price on a clock until bidders drop out, a format valued for being simple and hard to manipulate. Because a bidder who rejects a price leaves for good, the auction learns little and can lose some value it could have captured. The authors show that the best possible performance of such auctions is worse than what was previously known by a growing factor, and they give a matching method that achieves this.
- **Why it matters**: The question of whether a constant-factor loss was achievable was the main open question in this line of work, and the paper answers it negatively with tight bounds. It gives a precise measure of the efficiency cost of requiring that strategies be "obvious" to participants, which may matter for the design of practical auctions, though the text itself does not discuss applications.
- **Background needed**: - Auction welfare: the total value to bidders of the items they win; an approximation factor compares the best achievable welfare to what the auction achieves in the worst case.
- Clock auction: a price rises over time and bidders drop out when the price exceeds their value; it is simple to describe.
- Strategyproof: truthfully reporting your value is optimal; "obviously" strategyproof means this is easy to see without complex reasoning.
- Prior-free vs. i.i.d. known distribution: prior-free means no knowledge of how values are distributed; i.i.d. assumes values are independent draws from a known distribution.
- Downward-closed feasibility: the set of winning groups is closed under removing winners, a common constraint model.
- Big-O notation: Ω gives a lower bound on growth, O an upper bound, and Θ a matching bound up to constants. · level: research-level

<details><summary>Original abstract</summary>

Clock auctions are a central object at the interface of algorithm design and mechanism design. They are attractive in practice because they are obviously strategyproof, credible, and privacy-preserving, but these properties come with an informational restriction: a clock auction learns about a bidder's value only by raising her price, and a bidder who rejects the price offered to her permanently drops out of the auction, so learning is destructive. We ask how much welfare this restriction costs in the canonical single-parameter setting with downward-closed feasibility constraints. The best previously known upper bound for clock auctions with $n$ bidders was $O(\log n)$, even if the values are drawn i.i.d. from a known distribution, but no super-constant lower bound was known even for randomized prior-free clock auctions. Whether a constant approximation is possible remained the main open question in this line of work. We settle this question by showing that the worst-case approximation factor for any clock auction is $\Omega\!\left(\frac{\log(n)}{\log\log(n)}\right)$, even in the known i.i.d.\ setting. In fact, this super-constant lower bound extends to any auction that is obviously strategyproof. We complement this result with a randomized prior-free clock auction that achieves a matching upper bound. Since plain strategyproofness can be achieved without any welfare loss in this setting, we thereby precisely characterize the welfare cost of making strategyproofness obvious in binary single-parameter allocation problems. We also prove tight bounds with respect to alternative parameterizations, yielding a constant approximation for the well-studied class of instances with disjoint maximal feasible sets. Finally, we prove that the approximation of any deterministic prior-free clock auction is $\Omega(\log n)$, matching the best known upper bound.

</details>

### [Would Firms Adopt LLM Pricing Agents? Algorithm-Choice Equilibria, Punishment Tests and Finite-Horizon Play](https://arxiv.org/abs/2612.15329)
*Martin Bichler, Philip Hierhager, Kassian K\"ock et al.* · `cs.GT` · arXiv:2612.15329v1 · relevance 0.05

- **In one sentence**: Using an estimated game over twelve algorithms, four LLM-based pricing deployments and eight tuned standard methods, the paper asks whether firms would adopt LLM pricing agents, whether those agents punish price cuts, and whether they unravel cooperation near a known final period in repeated Bertrand duopolies.
- **In plain words**: Companies increasingly let large language model (AI chatbot-type) programs set their prices, and there is concern these programs could push prices up without any agreement between firms. This paper checks three things with a game-theory model and controlled experiments: whether firms would pick these AI pricers over simpler tools, whether the AIs punish a rival's price cut, and whether they stop holding high prices when the market is about to end. The main reported findings are that one Gemini-based deployment becomes the equilibrium choice in the estimated game, and that the agents often cut prices one or two periods before a known end rather than following the textbook prediction.
- **Why it matters**: The paper bears on competition policy: if AI pricing tools settle on high prices and are adopted for strategic reasons, regulators may need new tests. The text does not show how far the results extend beyond the specific models, prompts and market-history formats tested, so the external relevance is uncertain.
- **Background needed**: - Bertrand duopoly: two sellers of identical goods who compete on price; the standard benchmark predicts prices near marginal cost.
- Monopoly markup and price elevation: how far prices sit above cost, measured against the joint-profit-maximizing (monopoly) price.
- Nash equilibrium: a set of strategy choices where no firm gains by switching alone; a best reply is the best choice given what others do.
- Discount factor: how much future profits count relative to today's; values near 1 mean firms care a lot about the future.
- Backward induction and unravelling: reasoning from a known last period backward, which in textbook models pushes prices down to marginal cost.
- Large language model (LLM) agent: an AI system that reads a prompt and market data and outputs a price. · level: research-level

<details><summary>Original abstract</summary>

Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions. First, would firms choose them? We estimate a game in which firms choose among twelve pricing algorithms, four deployments and eight tuned standard methods, and compute all its Nash equilibria. Replacing a standard method by Gemini reading period-by-period histories (GR) raises profit significantly only if the replaced method is a rule-based repricer. Yet GR is a best reply to itself, and mutual adoption is the unique equilibrium of the estimated game. Making GR available raises the equilibrium price elevation, the realized share of the monopoly markup, from 0.35-0.39 to 0.88; under resampling, GR is played in some equilibrium in every replicate, while uniqueness holds in 43%. Second, do the agents punish deviations? Forced price cuts from identical logged states reveal a one-period matching response that deters a cut only for discount factors of at least 0.9; agents reading summaries of the same data do not respond. Third, do they unravel? Given full market rules and an announced end, agents first undercut the monopoly price one or two periods before the end in 78 of 80 runs, at every tested horizon from 2 to 300, although backward induction prescribes marginal-cost pricing. Told that the rival is the same model, they hold the monopoly price through the last period in 57 of 60 runs; we show that, against a rival expected at the monopoly price, this is a best reply only under beliefs in which the rival's price depends on one's own, such as near-certain mirroring.

</details>

## Mathematical finance

### [Portfolio Risk Measurement and Optimization Based on Gaussian Mixture Models](https://arxiv.org/abs/2612.14586)
*Zhaolin Hu, Jing Li, Shushang Zhu et al.* · `q-fin.MF` · arXiv:2612.14586v1 · relevance 0.23

- **In one sentence**: The paper models asset returns with a Gaussian mixture model, derives analytical forms for moments, CVaR and entropic risk, reduces the resulting stochastic problems to deterministic ones for risk measurement and portfolio optimization, and links the Gaussian kernel density input to l2 regularization.
- **In plain words**: The paper looks at how to measure investment risk and choose a mix of assets when returns are random. It assumes those random returns follow a blend of several bell-shaped (Gaussian) distributions, which lets many risk formulas be written in closed form. The authors also report numerical experiments testing the approach, and they connect it to existing techniques used in risk control.
- **Why it matters**: Replacing hard random-simulation calculations with exact formulas can make portfolio optimization faster and easier to analyze. The stated link between a kernel-density input and l2 regularization may interest researchers who use regularization in finance or machine learning, though the text does not show how large the practical gains are.
- **Background needed**: - Asset returns: the percentage gain or loss of an investment over a period, treated here as random.
- Gaussian (normal) distribution: the familiar bell curve; a Gaussian mixture is a weighted blend of several such curves.
- Risk measures: CVaR (conditional value-at-risk) is the average loss in the worst fraction of cases; entropic risk is an exponential-weighted penalty on losses.
- Portfolio optimization: choosing asset weights to balance expected return against risk.
- l2 regularization: a penalty on the squared size of model parameters, used to stop overfitting.
- Chance-constrained programs: optimization problems requiring a constraint to hold with high probability.
- Kernel density: a smooth estimate of a probability distribution built from data points. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose a joint input modeling and computation approach in risk measurement and portfolio optimization. We propose to use the Gaussian mixture model (GMM) to learn the randomness of the asset returns. We show that under GMM, the moments, the conditional value-at-risk (CVaR) and the entropic risk measure (ERM) have analytical structures. Based on the structures, we study how to reduce the stochastic problems to deterministic ones for risk measurement and portfolio optimization. We build interesting connection between using Gaussian kernel density as input distribution and imposing $l_2$ regularization in portfolio optimization models. We also relate the results to the well known CVaR approximation and Bernstein approximation of chance constrained programs. We test our approach via a number of numerical experiments.

</details>

### [Correlated Risk in Agentic Liability](https://arxiv.org/abs/2612.13783)
*Shuo Li Liu* · `econ.TH` · arXiv:2612.13783v1 · relevance 0.05

- **In one sentence**: A theoretical mathematical-finance paper that jointly prices insurance claims and producer compensation for a fixed portfolio under Knightian (unquantifiable) uncertainty, deriving how the affordable cost of enforceable evidence scales as the assessed tail narrows, with bounds on private production and procurement.
- **In plain words**: The paper studies how an insurer might pay for strong, checkable evidence about rare, large losses when the risk itself is only partly known. It works through a mathematical model rather than real data. The main reported findings are that the affordable cost of such evidence falls at an inverse-logarithmic rate as the assessed tail narrows, and that a linear upper bound on private production holds, with an example reaching that rate.
- **Why it matters**: Insurance and liability pricing under deep uncertainty is a practical concern, and the paper's results are formal bounds on what evidence can cost. The text is a short abstract, so its relevance beyond this model (for example to real agentic or AI-related liability) is not established here.
- **Background needed**: - Knightian uncertainty: risk where the probabilities themselves are not known precisely, as opposed to risk with known odds.
- Tail risk: the chance of rare, very large losses at the extreme end of a distribution.
- Premium and producer compensation: the price charged for coverage and the payment to the agent or intermediary who sells or produces it.
- CARA (constant absolute risk aversion): a standard utility function used to model how strongly a decision-maker dislikes risk.
- Inverse-logarithmic rate: a cost that shrinks very slowly, roughly in proportion to 1 divided by the logarithm of a quantity.
- Interior maximum: a best value found strictly inside a range, not at its edge. · level: research-level

<details><summary>Original abstract</summary>

Insurance finances evidence from premium savings. We price claims and producer compensation jointly for a fixed covered portfolio under Knightian uncertainty. As the assessed tail narrows, the affordable unit cost of enforceable evidence falls at an inverse-logarithmic rate. Nonnegative compensation and a uniform cost-reduction bound give a linear upper bound on private production; an example attains this rate. An expected-loss threshold extends the bound to unequal means. Common-loss ambiguity exhausts the evidence budget before filling the tail. Under CARA participation, the procurement ceiling has a positive interior maximum and tends to zero at high risk aversion. A finite comparison bounds the affordable fee for enforceable delivery.

</details>

## Financial markets

### [Actionable Signals in Prediction Markets: Evaluating Public and Private Information through Systematic Trading](https://arxiv.org/abs/2612.13723)
*Oriol Saguillo, Fabio Giacomelli, Lucianna Kiffer* · `q-fin.GN` · arXiv:2612.13723v1 · relevance 0.11

- **In one sentence**: An empirical evaluation of two systematic trading signals, Risk Arbitrage and Information Asymmetry, on the full matched-trade history of Polymarket prediction markets (26,964 markets, January 2024 to January 2026).
- **In plain words**: The paper asks whether the trading activity on betting-style prediction markets can reveal bets that automated traders could profit from. It tests two kinds of signals: one that looks for prices that lag behind an outcome already known from public news, and one that looks for large positions taken while the outcome still seems uncertain. The authors report that the first kind caught real gains but lost more overall to false alarms, while the second earned large gross profits that were heavily concentrated in the 2024 U.S. presidential election.
- **Why it matters**: It tests whether the trading footprints in prediction markets are reliable enough to act on, which matters for anyone building automated trading or judging how well these markets reflect information. The text does not say how these findings generalize beyond Polymarket or this period.
- **Background needed**: - Prediction market: an exchange where people trade contracts that pay out depending on whether an event happens, so prices can be read as probabilities.
- Polymarket: a prediction market platform; the study uses its complete record of matched trades.
- Automated trading agent: a program that places trades by following fixed rules, without a person deciding each trade.
- Risk arbitrage (as used here): trading on an outcome that public information has effectively settled before the price fully moves to match it.
- Information asymmetry (as used here): large positions taken by some traders while prices still show real uncertainty, possibly reflecting private knowledge.
- Gross profit vs. net profit: gross is total winnings before losses; net subtracts losses from wrong signals.
- False positive: a signal that flags an opportunity which turns out not to be one. · level: intermediate

<details><summary>Original abstract</summary>

Prediction markets aggregate the private beliefs of many participants into publicly observable probability estimates. Beyond prices alone, the trading behavior they generate may reveal public and private signals that are actionable for automated trading agents. We study whether these observable market signals reliably identify profitable trading opportunities. Specifically, we evaluate two complementary classes of trading signals: Risk Arbitrage, which exploits periods where publicly available information has effectively determined an outcome before prices fully converge, and Information Asymmetry, which exploits large positions accumulated while market prices still reflect substantial uncertainty. Using the complete history of matched trades from Polymarket, spanning 26,964 markets between January 2024 and January 2026, we evaluate the reliability of these two classes of signals. We find that they exhibit markedly different levels of reliability. Risk Arbitrage identifies substantial opportunities around effective resolution but suffers significant losses from false positives, yielding a net loss of USD 23.4M despite USD 15.3M in gross profit. Information Asymmetry is considerably more concentrated, generating USD 139.3M in gross profit but only USD 7.8M net, with activity overwhelmingly driven by the 2024 U.S. presidential election. Across both regimes, profits concentrate among a small number of accounts, while position size reflects capital commitment more strongly than predictive skill.

</details>

### [Exploring the Performance of Lightweight LLMs for Portfolio Optimization](https://arxiv.org/abs/2612.13753)
*Deddy Jobson, Yuichi Takano* · `q-fin.PM` · arXiv:2612.13753v1 · relevance 0.07

- **In one sentence**: The paper benchmarks small language models (under 10B parameters, deployable on-premises) on portfolio optimization, comparing them with Markowitz mean-variance and Wasserstein distributionally robust optimization, and uses prompt ablation sensitivity maps to probe their decision-making.
- **In plain words**: Investment firms often want AI tools that run on their own servers so sensitive financial data never leaves the building. This paper tests smaller, lightweight AI language models on the task of choosing how to split money across a set of assets. The authors report that these models beat a classic textbook method (Markowitz mean-variance) on small problems with few assets, and performed about as well as a more advanced robust method when there were many assets.
- **Why it matters**: It addresses a practical constraint in finance: the need to keep data private while still using modern AI, and it reports how these models compare with established optimization methods. The text does not show how well the results hold beyond the tested scenarios, so the scope of the claim should be read with care.
- **Background needed**: - Portfolio optimization: deciding what share of money to put in each asset to balance expected return against risk.
- Markowitz mean-variance optimization: a classic method from 1952 that uses average returns and their variability (risk) to pick weights.
- Distributionally robust optimization: a method that plans for uncertainty in the estimated inputs rather than trusting them exactly.
- Large vs. small language models: LLMs are large AI text models; SLMs here are smaller ones (under 10 billion parameters, the adjustable numbers inside the model) that can run on local hardware.
- On-prem deployment: running software on an organization's own machines rather than a third-party cloud.
- Prompt ablation sensitivity maps: a way of removing parts of the input text one at a time to see which parts most influence the model's output. · level: intermediate

<details><summary>Original abstract</summary>

We investigate the performance of Small Language Models (SLMs) (lightweight LLMs with less than 10B parameters) on the task of portfolio optimization to assess their feasibility for financial tasks that require on-prem deployment of models to ensure the security of sensitive data. We explore a number of SLM providers and sizes to compare the relative performance within SLMs. We find that SLMs can outperform a number of standard methods like Markowitz mean-variance optimization for small-scale problems with few assets, while performing comparably to state-of-the-art methods like Wasserstein Distributionally Robust Optimization (DRO) for scenarios with larger number of assets. We deep dive into the SLM's decision making using prompt ablation sensitivity maps to explain how SLMs perform portfolio optimization. We release our codebase on GitHub to invite others to replicate and extend our work.

</details>

## Signal processing

### [Explainable Cross-Modal Foundation Model for ISAC Channel Estimation](https://arxiv.org/abs/2612.14490)
*Peihao Dong, Renbin Li, Shen Gao et al.* · `eess.SP` · arXiv:2612.14490v1 · relevance 0.13

- **In one sentence**: The paper proposes a cross-modal channel estimation foundation model (CM-CEFM) that fuses communication signals with raw radar echoes in integrated sensing and communication (ISAC) systems, uses Shapley-value and gradient-based layer attribution for explainability, and derives a Cramér-Rao lower bound as a performance reference.
- **In plain words**: Wireless networks are starting to use the same signals both to send data and to sense objects such as vehicles or people, and the reflections from those objects can help estimate the wireless channel more accurately. This paper builds a large-language-model-based system that combines the communication signal with the raw radar echo, so it does not need separate prior knowledge about targets. The authors also use analysis tools to show how much each input contributes and which model layers are worth fine-tuning, and they report simulations supporting the approach.
- **Why it matters**: Joint sensing and communication is a likely feature of future wireless standards, so methods that use sensing data to improve communication are of interest. The explainability analysis and the theoretical bound are the parts that may matter beyond this one model, though the text alone does not show how it compares with other methods in practice.
- **Background needed**: - ISAC: one hardware system that both communicates and senses (radar-like detection) at the same time.
- Channel estimation: working out how a radio signal is distorted on its path, needed to decode data well.
- Radar echo: the reflected signal received back after a transmitted pulse bounces off objects.
- Foundation model / LLM: a large pretrained neural network adapted to new tasks through fine-tuning.
- Shapley value: a fairness-based score for how much each input contributes to an output.
- Cramér-Rao lower bound: a theoretical limit on how precisely a quantity can be estimated from noisy data. · level: research-level

<details><summary>Original abstract</summary>

In integrated sensing and communication systems, the information of targets that also act as scatterers can be utilized to improve the channel estimation accuracy. However, it is difficult to efficiently utilize the information due to the heterogeneity between communication and radar signals and the dependence on prior knowledge of overlapping information and target position information. In this article, a cross-modal channel estimation foundation model (CM-CEFM) is proposed to fuse the heterogeneous communication and radar signals. Via elaborating the preprocessing, embedding, and postprocessing modules, the large language model (LLM) module can be effectively incorporated into the backbone of CM-CEFM. Thus CM-CEFM can directly use the raw radar echo signal as the sensing modality input instead of relying on the prior information. The Shapley value is used to analyze the modality contributions of communication and radar sensing inputs, which helps disclose the enhancement mechanism of sensing-aided channel estimation. Then a gradient-based layer attribution method is developed to determine which layers of the LLM module are suitable to fine-tune, which provides the theoretical guidance for the sustainable design of CM-CEFM. With a tractable analytical approach, the Cramer-Rao lower bound of the sensing-aided channel estimation is derived to demonstrate whether the radar sensing information impacts the theoretical bound and to act as a reference bound to evaluate the performance of CM-CEFM. Simulation results visualize and validate the explainability of CM-CEFM, after which the effectiveness of CM-CEFM is verified in terms of the performance superiority, effects of the key modules and training strategy, and robustness to mismatched scenarios.

</details>

### [High-Dimensional Marginal Behavior of Multivariate Laplace Distributions: Application to Independent Vector Analysis](https://arxiv.org/abs/2612.13999)
*Weixin Wang, Trung Vu, Erdem Kumbasar et al.* · `eess.SP` · arXiv:2612.13999v1 · relevance 0.09

- **In one sentence**: The paper compares how the marginal (single-variable) distributions of two common multivariate Laplace constructions behave as dimension grows, and what this means for independent vector analysis.
- **In plain words**: Statisticians use "Laplace" distributions to model signals that are spikier and have heavier tails than the familiar bell curve. This paper points out that two different formulas both called multivariate Laplace behave quite differently when many variables are involved. The authors report that one type keeps Laplace-shaped single-variable behavior regardless of dimension, while the other becomes more Gaussian (bell-curve-like) as dimension rises, and they test this with simulations.
- **Why it matters**: Many source-separation methods pick one of these models without regard to dimension, so the finding suggests the choice can change results in high-dimensional problems. The text does not show how large the practical effect is across real applications, so its significance beyond the stated IVA example is unclear.
- **Background needed**: - Marginal distribution: the probability pattern of a single variable, ignoring the others.
- Laplace distribution: a sharply peaked, heavy-tailed distribution, unlike the Gaussian (bell curve).
- Gaussianity: how closely a variable's pattern resembles a bell curve; Gaussian signals carry less higher-order information.
- Higher-order statistics (HOS) vs. second-order statistics (SOS): HOS describe shape beyond average and spread; SOS are covariances and correlations.
- Independent vector analysis (IVA): a method that separates mixed signals into groups of sources by exploiting dependence within groups and independence between them.
- Dimension: the number of variables modeled jointly. · level: research-level

<details><summary>Original abstract</summary>

Multivariate Laplace distributions (MLDs) are widely used in statistical signal processing for modeling dependent, non-Gaussian, and heavy-tailed observations. Among their different multivariate constructions, the Type-II MLD is particularly attractive due to its simple exponential-form density, which facilitates modeling and algorithm development. However, different constructions all referred to as MLDs can exhibit fundamentally different statistical properties, particularly in high dimensions. In this work, we compare two commonly used constructions, referred to as Type-I and Type-II MLDs, with emphasis on their dimension-dependent marginal behavior. We show that the Type-I MLD retains Laplacian marginals independently of dimension, whereas the Type-II marginals become increasingly Gaussian-like and approach Gaussianity as the dimension increases. We theoretically characterize this behavior and validate it through numerical simulations. We further demonstrate its practical implications using independent vector analysis (IVA), where the decreasing higher-order statistical (HOS) information of Type-II sources can affect source identification, while sufficient second-order statistical (SOS) diversity can support separation. These results highlight the importance of distinguishing between MLD constructions when modeling and processing high-dimensional non-Gaussian signals.

</details>

## Audio and speech

### [A Systematic Study of Dysarthric Speech Recognition across Etiologies and Severity Levels](https://arxiv.org/abs/2612.13859)
*Elias Naske, Ling Sun, Ben Glidden et al.* · `eess.AS` · arXiv:2612.13859v1 · relevance 0.13

- **In one sentence**: A systematic benchmark of TDT and RNN-Transducer speech recognizers, fine-tuned with LoRA or full fine-tuning plus multi-task learning on etiology and severity labels, evaluated on dysarthric speech from the Speech Accessibility Project across five etiologies.
- **In plain words**: Speech recognition software that turns spoken words into text works well for typical speech but often struggles with speech affected by motor disorders, such as after a stroke or with Parkinson's disease. This study tests two recognition designs on recordings from people with five such conditions, and tries training them with extra labels about the speaker's condition and how severe the speech problem is. The best setup lowered the word error rate from 22.78% to 15.54%, and the authors also examine where the remaining errors occur.
- **Why it matters**: Speech recognition is often most needed by people whose speech is hardest for it to understand, so the gap matters for assistive tools. The paper's error breakdown by condition and severity, and its check on typical speech, may help guide future accessible speech systems, though the text alone does not show how well these gains would hold in real use.
- **Background needed**: - Automatic speech recognition (ASR): software that converts speech to text.
- Word error rate (WER): share of words wrongly transcribed (substitutions, deletions, insertions); lower is better.
- Dysarthria: slurred or hard-to-control speech caused by weakened or uncoordinated muscles.
- Etiology: the underlying cause of a condition (here ALS, cerebral palsy, Down syndrome, Parkinson's, stroke).
- Transducer models (TDT, RNN-T): neural network designs that map audio directly to text sequences.
- Fine-tuning: further training a pre-trained model on new data; LoRA is a cheaper variant that adjusts only a small set of added parameters.
- Multi-task learning: training one model on several related goals at once.
- Speech Accessibility Project: a dataset of recordings from people with speech disorders. · level: research-level

<details><summary>Original abstract</summary>

Automatic speech recognition (ASR) has achieved remarkable accuracy on typical speech. However, performance degrades substantially for speakers with motor speech disorders. This performance gap directly limits the assistive and downstream applications where ASR is needed most. In this work, we present a systematic study of ASR for dysarthric speech using the Speech Accessibility Project dataset, which contains speech from five etiologies: amyotrophic lateral sclerosis (ALS), cerebral palsy, Down syndrome, Parkinson's disease, and stroke. We evaluate two architectures, Token-and-Duration Transducers (TDT) and RNN-Transducers (RNNT), under both low-rank adaptation and full fine-tuning, augmented with multi-task learning over etiology and predicted severity labels to capture different populations alongside speech intelligibility and naturalness. Our best system achieves a word error rate (WER) of 15.54%, representing a 31.8% relative reduction from the 22.78% pre-trained baseline. Beyond benchmark performance, we conduct a detailed error analysis across disorder etiologies and severity levels, examining WER with and without disfluencies, frequent confusion pairs, insertion and deletion errors, as well as performance degradation on typical speech. These analyses provide diagnostic insight into how different approaches generalize across speaker populations, illuminating practical directions for future work on accessible ASR.

</details>

### [VoxNexus-ASR-v1: Compact On-Device Streaming Speech Recognition](https://arxiv.org/abs/2612.14803)
*Mingjie Chen, Hengyao Bao, Xiao Li et al.* · `cs.SD` · arXiv:2612.14803v1 · relevance 0.10

- **In one sentence**: The paper releases two sub-30M-parameter open-weight streaming/offline Zipformer transducer ASR models (Chinese and English), a 1,246-hour Chinese-English benchmark called Open VN, and on-device speed profiles across six phones.
- **In plain words**: Most speech-to-text systems either run in the cloud, which costs money and needs an internet connection, or are too large for phones, and the standard tests mostly use clean, read-aloud speech. This paper presents two small models, one for Mandarin Chinese and one for English, that can transcribe as you speak or after a full recording. The authors report that these small models score better than several larger systems on their own mixed-condition benchmark, and that they run faster than real time on six tested phones.
- **Why it matters**: Small models that work offline on cheap phones could matter for privacy and for users without reliable connectivity, and a benchmark that includes noisy, accented, code-switched and child or senior speech widens how such systems are judged. The results are self-reported by the authors, and the comparisons depend on their own benchmark, so independent checks would be needed before drawing firm conclusions.
- **Background needed**: - ASR (automatic speech recognition): software that turns spoken audio into text.
- WER / CER: word or character error rate; the share of words or characters transcribed wrongly, so lower is better.
- Streaming vs. offline: streaming transcribes live with little delay (here 0.96 s of look-ahead); offline processes a whole recording at once and is usually more accurate.
- Transducer / Zipformer: a neural network architecture commonly used for streaming speech recognition.
- Parameters (e.g., 28M): the number of learned weights in the model; 28M means about 28 million, far smaller than the 1B+ models compared.
- Real-time factor: processing speed relative to audio length; faster than real time means a minute of speech is processed in under a minute.
- Quantization: storing model weights at lower numerical precision (e.g., 8-bit) to make them smaller and faster.
- Code-switching: mixing two languages within one utterance. · level: research-level

<details><summary>Original abstract</summary>

Automatic speech recognition (ASR) faces a dual divide in deployment and evaluation: cloud APIs incur recurring costs and require connectivity, server-scale models exceed mobile budgets, and mainstream benchmarks and compact models remain skewed toward clean read speech -- leaving noisy, far-field, accented, code-switched, and child/senior speech underserved. We show that sub-30M models can narrow this gap across diverse real-world domains while running faster than real time even on budget phones. We make three contributions: (1) we release VoxNexus-ASR-zh-28M-v1 and VoxNexus-ASR-en-24M-v1, open-weight Zipformer transducers supporting 0.96 s causal streaming and offline decoding from one set of weights; (2) we open-source Open VN, a unified Chinese Mandarin and English ASR benchmark (47 components, 1,246 h) scoring 115 streaming and offline configurations across on-device, server-scale, and cloud systems; and (3) we profile on-device efficiency across six phones down to a 2 GB, 32-bit entry device. On Open VN, our models reach 12.76% Chinese Mandarin CER and 13.09% English WER in 0.96 s streaming -- beating 154M X-ASR (0.96 s), 809M Whisper large-v3-turbo, and 4.4B X2Streaming-ASR (0.08 s) -- and 11.35% / 11.81% offline (also beating 980M Canary-1B-v2 on English), with the widest gains outside clean read speech. On the seven public Open ASR Leaderboard sets, VoxNexus-ASR-en-24M-v1 reaches 8.03% offline (9.00% streaming) WER, beating Whisper large-v3-turbo while rivaling Canary-1B-v2. Across all six phones, quantized exports run faster than real time on open-source runtimes, while the VoxNexus-proprietary engine reaches 7.5-185x real time with sub-second English first-word latency. Models (ONNX and 8-bit MNN): https://huggingface.co/collections/voxnexusai/voxnexus-asr Open VN benchmark: https://github.com/VoxNexusAI/voxnexus-asr-bench

</details>

## Control systems

### [Data-Driven Predictive Control for Autonomous Driving](https://arxiv.org/abs/2612.14706)
*Julius Beerwerth, Bassam Alrifaee* · `eess.SY` · arXiv:2612.14706v1 · relevance 0.14

- **In one sentence**: The paper applies data-driven predictive control (DPC), which builds its controller directly from recorded input-output trajectories, to trajectory tracking on a scaled autonomous car, studying how dataset size trades off against tracking accuracy and computation time and benchmarking against a kinematic-bicycle-model MPC baseline.
- **In plain words**: Self-driving controllers usually need a mathematical model of the vehicle, which can be hard to get right in all conditions. This paper looks at a method that skips the explicit model and instead learns directly from recorded driving data, then tests it on a small-scale autonomous car. The authors also show that using more data makes the calculation heavier, so there is a balance between how closely the car follows its path and how fast the controller can compute.
- **Why it matters**: It addresses a practical tension in data-driven control: more data can improve predictions but slows the real-time optimisation. The text does not report results in detail, so how well the approach compares with the model-based baseline is not something this summary can confirm.
- **Background needed**: - Model predictive control (MPC): a controller that repeatedly plans the next few moves by solving an optimisation problem.
- Kinematic bicycle model: a simple geometric description of a car's motion, treating two wheels as one front and one rear.
- Input-output trajectories: recorded sequences of what the controller commanded and how the system responded.
- Trajectory tracking: making a vehicle follow a desired path over time.
- Scaled vehicle: a small-size research car used to test ideas before full-size deployment.
- Numerical robustness: how well a calculation stays reliable despite rounding errors and difficult conditions. · level: intermediate

<details><summary>Original abstract</summary>

Data-driven predictive control (DPC) optimises a system's behaviour directly from measured input--output trajectories without relying on an explicit state-space model. This property is attractive for autonomous driving, where accurate models can be difficult to obtain across operating conditions. In practice, however, more data improves prediction quality at the cost of a larger optimisation problem, creating a tension between tracking accuracy and real-time feasibility. We complement the standard DPC formulation with a set of practical design choices that substantially affect numerical robustness and closed-loop performance in practice. We apply DPC to trajectory tracking on a scaled autonomous vehicle and investigate the trade-off between dataset size, tracking accuracy, and computational effort by varying the number of trajectories through random sampling. A model-based MPC controller using a known kinematic bicycle model serves as a baseline, providing context for the achievable tracking accuracy and computation time.

</details>

### [Decision-Sufficient History Attention for Model Predictive Control](https://arxiv.org/abs/2612.14461)
*Wenqi Cai, Muhammad Bakr Abdelghany, Kai Wang et al.* · `eess.SY` · arXiv:2612.14461v1 · relevance 0.14

- **In one sentence**: The paper proposes a deterministic, certificate-based method for choosing which historical data factors an MPC controller should retrieve, using query-key-value attention, with guarantees that a passing certificate preserves the active set, the preferred solution branch, and bounds the first-input deviation.
- **In plain words**: Model predictive control is a method where a controller repeatedly solves an optimization problem to pick its next action, and it can only afford to look at a limited amount of past data in real time. This paper gives a way to decide which pieces of old data actually matter for the current decision, and how many to pull in, with a check that tells you whether leaving the rest out could change the result. In a simple convex test the guarantees held, and in a nonlinear vessel simulation the method closely matched the closed-loop cost of using all the history while using far fewer historical pieces and less computation time.
- **Why it matters**: It addresses a practical tension in real-time control, namely how much history a controller can afford to process without changing its decisions. The text reports guarantees under stated verifiable conditions and one simulation study; how broadly it generalizes beyond these examples is not shown in the text.
- **Background needed**: - Model predictive control (MPC): a controller that solves an optimization problem at each time step over a short future horizon and applies only the first input.
- Active set: the set of constraints that are tight at the optimal solution.
- Closed-loop cost: the total performance cost accumulated while the controller runs in feedback with the plant.
- Attention (query, key, value): a mechanism from machine learning where queries are matched against keys to decide which values to retrieve and how much weight to give them.
- Sensitivity: how much the optimal decision changes when an input or parameter changes a little.
- Certificate: a computable test that guarantees a bound on the effect of omitted information.
- Convex problem: an optimization problem with no spurious local optima, so solutions are easier to certify. · level: research-level

<details><summary>Original abstract</summary>

Real-time budgets limit how much history controllers can process, yet data that improve an estimate need not significantly change the current control decision. This paper develops decision-sufficient history attention for model predictive control (MPC) to determine what history to retrieve and how much is sufficient. The construction gives attention a concrete query--key--value interpretation: local MPC sensitivities define query directions, cache-derived factor influences provide keys, and the original nonlinear factors with their raw data serve as values. Matching queries with keys ranks the historical factors to selectively retrieve their raw values. This yields a deterministic omission certificate for how much the MPC decision could change if the omitted history were restored. Under verifiable conditions, a passing certificate preserves the active set and preferred solution branch, and bounds the first-input deviation from the full-history input on that branch. If the certificate fails, a certify--expand algorithm increases the query rank or retrieves more factors. A convex benchmark corroborates the theoretical guarantees, whereas a nonlinear vessel study demonstrates that the method closely matches the full-history closed-loop cost while retrieving substantially fewer historical factors and reducing computation time.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 39 | 39 | 2 |
| Differential geometry | 35 | 35 | 2 |
| Partial differential equations | 65 | 65 | 2 |
| Harmonic analysis | 35 | 35 | 2 |
| Complex analysis | 12 | 12 | 2 |
| Operator algebras and spectral theory | 10 | 10 | 2 |
| Algebra | 28 | 28 | 2 |
| Representation theory | 10 | 10 | 2 |
| Number theory | 35 | 35 | 2 |
| Algebraic geometry | 40 | 40 | 2 |
| Topology | 24 | 24 | 2 |
| Dynamical systems | 36 | 36 | 2 |
| Combinatorics | 65 | 65 | 2 |
| Numerical analysis | 26 | 26 | 2 |
| Logic and foundations | 11 | 11 | 2 |
| Mathematical physics | 28 | 28 | 2 |
| Optimization and control | 44 | 44 | 2 |
| Statistics theory | 19 | 19 | 2 |
| Statistical methods and applications | 40 | 40 | 2 |
| AI industry news | 39 | 36 | 5 |
| Model architectures and training | 72 | 72 | 2 |
| Machine learning theory | 14 | 14 | 2 |
| Large language models | 56 | 56 | 2 |
| Computer vision | 203 | 203 | 2 |
| Reinforcement learning | 26 | 26 | 2 |
| AI safety and alignment | 37 | 37 | 2 |
| Interpretability | 10 | 10 | 2 |
| AI for mathematics | 11 | 11 | 2 |
| Robotics and embodied AI | 111 | 111 | 2 |
| Security and cryptography | 42 | 42 | 2 |
| Algorithms and complexity | 29 | 29 | 2 |
| Programming languages and formal methods | 24 | 24 | 2 |
| Systems and networking | 65 | 65 | 2 |
| Human-computer interaction | 30 | 30 | 2 |
| Information theory | 25 | 25 | 2 |
| High-energy theory and gravity | 77 | 77 | 2 |
| Statistical physics | 31 | 31 | 2 |
| Condensed matter | 44 | 44 | 2 |
| Particle physics | 64 | 64 | 2 |
| Nuclear physics | 18 | 18 | 2 |
| Quantum information and computing | 93 | 93 | 2 |
| Optics and atomic physics | 29 | 29 | 2 |
| Fluids and plasma | 29 | 29 | 2 |
| Biological physics | 4 | 4 | 2 |
| Climate, atmosphere and Earth | 8 | 8 | 2 |
| Cosmology | 21 | 21 | 2 |
| Galaxies | 40 | 40 | 2 |
| Exoplanets and planetary science | 17 | 17 | 2 |
| High-energy astrophysics | 29 | 29 | 2 |
| Stars and the Sun | 26 | 26 | 2 |
| Chemical physics | 12 | 12 | 2 |
| Materials science | 47 | 47 | 2 |
| Soft matter and polymers | 14 | 14 | 2 |
| AI for chemistry and materials | 17 | 17 | 2 |
| Biochemistry | 22 | 19 | 2 |
| Pharmacology and drug discovery | 16 | 13 | 2 |
| Computational and systems biology | 131 | 128 | 2 |
| Neuroscience | 119 | 115 | 2 |
| Genetics and genomics | 52 | 49 | 2 |
| Cell and molecular biology | 64 | 60 | 2 |
| Immunology and microbiology | 97 | 93 | 2 |
| Cancer biology | 28 | 23 | 2 |
| Ecology and evolution | 51 | 47 | 2 |
| Plant biology | 20 | 17 | 2 |
| Bioengineering and synthetic biology | 28 | 25 | 2 |
| Mathematical biology (arXiv) | 9 | 9 | 2 |
| Epidemiology | 23 | 18 | 2 |
| Infectious diseases | 11 | 7 | 2 |
| Public and global health | 19 | 15 | 2 |
| Psychiatry and neurology | 30 | 26 | 2 |
| Oncology | 6 | 3 | 1 |
| Health informatics and medical AI | 14 | 9 | 2 |
| Econometrics and applied economics | 14 | 14 | 2 |
| Economic theory | 8 | 8 | 2 |
| Game theory and algorithmic economics | 7 | 7 | 2 |
| Mathematical finance | 4 | 4 | 2 |
| Financial markets | 12 | 12 | 2 |
| Signal processing | 46 | 46 | 2 |
| Audio and speech | 21 | 21 | 2 |
| Control systems | 48 | 48 | 2 |

<!-- {% endraw %} -->
