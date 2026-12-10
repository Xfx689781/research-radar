# Research digest · 2026-12-10
<!-- {% raw %} -->

New papers posted from about 2026-12-09 to 2026-12-10 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)** (Computational and systems biology): Scientists want to work out which genes switch other genes on or off, using measurements of gene activity in individual cells. Different studies process the data and score results in different ways, which makes them hard to compare. This paper presents a shared, open framework that applies the same steps and scoring to 159 public datasets, and reports which simple approaches held up best.
- **[Verifying Distributed Systems with Self-Checking Workloads](https://arxiv.org/abs/2612.15270)** (Systems and networking): Distributed systems, such as databases and coordination services that run across many machines, are very hard to get fully right because failures and timing differences can cause rare bugs. This paper proposes writing a correctness check as a program that drives the system with client requests and asserts that results look correct, which is about as easy to write as an ordinary end-to-end test. The authors use an AI-agent framework, Holt, to build formal proofs that such a program never fails, and report this for nine open-source systems, including the linearizability of etcd's production Raft library.
- **[Genome-wide Association Studies for Categorical Traits](https://www.biorxiv.org/content/10.64898/2026.12.06.771649v1)** (Genetics and genomics): Genome-wide association studies look for small stretches of DNA that go along with a trait, such as disease or crop type. Most such studies handle yes/no traits or numbers, but many traits come in categories, such as groups with no order or scores like mild, moderate, severe. This paper presents a way to run these scans on categorical traits while accounting for the fact that people or plants in a study are often related to each other.

## Probability

### [Topological end structure of invariant percolations on planar graphs](https://arxiv.org/abs/2612.14884)
*Tom Garcia-Sanchez* · `math.PR` · arXiv:2612.14884v1 · relevance 0.18

- **In one sentence**: The paper classifies the possible "end structures" (how many topological ends each infinite cluster has, for k in {1, 2, infinity}) of invariant percolations on quasi-transitive planar graphs, separating amenable from nonamenable cases, and characterizes when the percolation can be reduced to an invariant forest with the same connectivity and end structure.</one_liner>
<parameter name="plain">The paper studies random networks in which each connection is kept or removed at random, in a way that looks the same from every location in the network. It asks how many infinite connected pieces there are and how many distinct ways each piece "escapes" to infinity, such as one way or two ways. The authors give a full list of the combinations that can occur, with examples for each case.
- **Why it matters**: Results like this clarify which geometric shapes random structures on symmetric planar networks can take, a question of interest in probability and statistical physics. The text does not say how far the results reach beyond this setting, so any wider significance is uncertain.
- **Background needed**: - Percolation: randomly keeping or deleting edges of a graph, leaving connected clusters.
- Invariant percolation: a random pattern whose statistics look the same from every vertex (a symmetry condition).
- Quasi-transitive graph: a graph with a finite number of vertex types that look alike up to symmetry.
- Planar graph: a graph that can be drawn on a plane without crossing edges.
- Topological end: a way an infinite graph can run off to infinity, roughly the number of "directions" of escape when the graph is viewed as a surface.
- Amenable vs. nonamenable: amenable graphs grow slowly (boundary small relative to volume); nonamenable graphs branch out rapidly.
- Invariant forest: a cycle-free random subgraph with the same symmetry property. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we study the geometry of infinite clusters in invariant percolations on quasi-transitive planar graphs. We investigate the number of infinite clusters having exactly $k$ topological ends, for each $k\in\{1,2,\infty\}$. We refer to the collection of these numbers as the end structure of the percolation. Our main result classifies the possible end structures in this setting, distinguishing between the amenable and nonamenable cases, with examples realizing all cases. As a byproduct of our proofs, we also determine when the percolation can be reduced to an invariant forest preserving both its connectivity and end structure.

</details>

### [Simple pure-jump strict local martingales from continuous-time Markov chains](https://arxiv.org/abs/2612.14129)
*Jesse Goodman* · `math.PR` · arXiv:2612.14129v1 · relevance 0.17

- **In one sentence**: The paper gives simple explicit examples of non-negative pure-jump strict local martingales built as non-negative harmonic functions of continuous-time discrete-space Markov chains, together with a simple test for when such a local martingale is a true martingale.
- **In plain words**: The paper studies random processes that move only by sudden jumps, such as a counter that hops between whole-number states at random times. A "fair game" in the probability sense is a martingale, and a local martingale is a weaker version that looks fair locally but can fail globally. The authors build very simple examples of non-negative jump processes that look fair locally but are not truly fair, and they give a straightforward check for telling when a given one is genuinely fair.
- **Why it matters**: Knowing when a locally fair process is truly fair matters for pricing and risk arguments in finance and for other stochastic models, where local-to-true fairness is a common stumbling point. The text here is only the abstract, so I cannot judge how far the simple test reaches beyond the examples given.
- **Background needed**: - Random process: a quantity that changes over time with chance involved.
- Markov chain: a random process on discrete states (like whole numbers) where the next step depends only on the current state.
- Continuous-time: changes can happen at any moment, not only at fixed ticks.
- Pure-jump: the process changes only by sudden jumps, not smooth drift.
- Martingale: a process whose expected future value, given the past, equals its current value (a "fair game").
- Local martingale: a process that is a martingale over short stretches of time but may fail this property over the long run.
- Strict local martingale: a local martingale that is not a true martingale.
- Harmonic function: a function whose value at each state equals the average of its values after one random step, in the sense of the chain's dynamics. · level: research-level

<details><summary>Original abstract</summary>

We present simple examples of non-negative pure-jump local martingales that are not martingales. These examples are constructed as non-negative harmonic functions applied to continuous-time discrete-space Markov chains. We give a simple test for determining whether such a local martingale will form a martingale.

</details>

## Differential geometry

### [Laplace Spectral Indices of Compact Helicoidal Minimal Surfaces in $\mathbb S^3$](https://arxiv.org/abs/2612.14670)
*Shilin Li* · `math.DG` · arXiv:2612.14670v1 · relevance 0.18

- **In one sentence**: The paper counts eigenvalues of the Laplace operator below 2 (and the multiplicity of 2) for compact positive-pitch helicoidal minimal surfaces in the unit 3-sphere, outside the Lawson boundary family, reducing the threshold case to a Lamé operator analysed by Floquet theory.
- **In plain words**: The paper studies special curved surfaces, called minimal surfaces, that spin in a helix-like way inside the three-dimensional sphere. For a certain family of these closed surfaces it gives explicit formulas for how many vibration-type modes (eigenvalues of the Laplace operator) fall below the value 2, and for how often the value 2 itself appears. The analysis splits the problem into simpler one-dimensional pieces and handles the borderline value 2 using a known equation, the Lamé operator.
- **Why it matters**: The result gives exact counts rather than estimates for a specific class of surfaces, and it links the spectral index to the surface being extremal for a normalized eigenvalue functional. The text does not show wider applications beyond this geometric setting, so its reach beyond differential geometry is unclear.
- **Background needed**: - Minimal surface: a surface that locally minimizes area, like a soap film, with zero mean curvature.
- The unit 3-sphere: the set of points at distance 1 from a center in four-dimensional space; a closed, curved 3D space.
- Helicoidal: invariant under a combined rotation and translation, like a spiral staircase.
- Pitch: how steeply the surface twists along the helix.
- Laplace spectrum: the list of characteristic frequencies of a surface's geometry, analogous to the notes of a drum; the index counts how many lie below a threshold.
- Multiplicity: how many independent modes share the same frequency.
- Sturm–Liouville problem and Floquet theory: standard tools for one-dimensional differential equations with periodic-type conditions.
- Lamé operator: a classical periodic differential operator from mathematical physics.
- Extremal: the surface is a critical point of a geometric functional, i.e., a best or balanced configuration in that sense. · level: research-level

<details><summary>Original abstract</summary>

We study the Laplace spectrum of compact helicoidal minimal surfaces in the unit $3$-sphere. For the compact members of positive pitch outside the Lawson boundary family, we give finite formulas for the number of eigenvalues below $2$, counted with multiplicity, and for the multiplicity of $2$ on the quotient by the full period lattice of the immersion. In the nonflat case, character decomposition and Fourier separation give weighted Sturm--Liouville problems with quasiperiodic boundary conditions. At the threshold $2$, comparison of quadratic forms reduces the count to a Lam\'e operator, whose eigenvalues we count by Floquet theory. The spectral index is odd, and the multiplicity of $2$ is even. The metric induced by the immersion is extremal for the normalized eigenvalue functional whose index equals the number of eigenvalues below $2$.

</details>

### [Harmonic Traceless Ricci Flow on Closed Three-Dimensional Manifolds: Local Well-Posedness and Dynamical Stability](https://arxiv.org/abs/2612.13904)
*Sergey Stepanov, Irina Tsyganok* · `math.DG` · arXiv:2612.13904v1 · relevance 0.18

- **In one sentence**: The paper introduces a volume-preserving second-order geometric flow on closed 3-manifolds, the harmonic traceless Ricci flow, and studies its variational structure, short-time well-posedness, and stability near hyperbolic, spherical, flat, and Berger-sphere metrics.
- **In plain words**: The paper studies a way of smoothly reshaping the geometry of a closed three-dimensional space, so that it gradually settles into a balanced, "Einstein" shape. The authors define a new version of this reshaping process, built to keep the volume fixed and to respect a harmonic constraint, and they check that it behaves well mathematically. They also report which shapes stay stable under it, and show that on Berger spheres (stretched spheres) the flow reaches the round sphere exponentially fast.
- **Why it matters**: The text claims that the flow's stationary points are exactly the Einstein metrics and that it coincides with a known volume-normalized Ricci flow only when scalar curvature is constant, so it is a variant of a known tool rather than a new field. Its value depends on the technical proofs, which the summary does not show, and its connections to other work are not stated in the text.
- **Background needed**: - Riemannian metric: a rule for measuring lengths and angles on a curved space.
- Geometric flow: a process that evolves a metric over time, as heat spreads through a plate; Ricci flow is the best-known example.
- Ricci curvature and traceless part: Ricci curvature measures how volume shrinks or grows along geodesics; the traceless part removes the average (scalar) component.
- Einstein metric: a metric whose Ricci curvature is a constant multiple of the metric; these are the balanced "equilibrium" shapes.
- Well-posedness: the equation has a unique solution for a short time that depends continuously on the starting data.
- DeTurck gauge: a standard trick that adds a term to make a geometric flow behave like a standard parabolic equation.
- Killing fields: symmetries of a metric; their presence complicates the analysis.
- Berger sphere: a sphere stretched evenly along one direction; the round sphere is the symmetric case. · level: research-level

<details><summary>Original abstract</summary>

The aim of this paper is to construct a volume-preserving second-order geometric flow governed by the Chen--Nagano harmonic variation constraint and to establish its analytical and dynamical properties. We introduce the harmonic traceless Ricci flow $\partial_tg=-2P_g(\Ric_g^0)$. Its stationary metrics are precisely the Einstein metrics, and its velocity coincides with the volume-normalized Ricci velocity if and only if scalar curvature is constant (Theorem A). In dimension three we establish exact variational and curvature evolution identities, normal ellipticity after DeTurck gauging, and short-time well-posedness in the absence of Killing fields and in specified invariant classes. A cancellation identity at space forms yields a uniform quadratic $L^2$ remainder on a divergence-free slice even when the Killing kernel changes dimension. The space-form spectrum yields nonlinear stability of closed hyperbolic metrics and normal stability of spherical and flat metrics under explicit symmetry hypotheses. A moving DeTurck gauge establishes stability of a regularized equation near the round sphere without symmetry restrictions. An integral pinching criterion ensures existence of a spherical equilibrium, while the original flow on Berger spheres converges exponentially to the round metric for all positive initial parameters, even though its traceless Ricci energy need not decrease.

</details>

## Partial differential equations

### [Gradient Flows and Evolution Variational Inequalities in Metric Spaces. II: Variational Convergence](https://arxiv.org/abs/2612.15092)
*Matteo Muratori, Giuseppe Savar\'e* · `math.AP` · arXiv:2612.15092v1 · relevance 0.19

- **In one sentence**: The paper studies when gradient flows defined by Evolution Variational Inequalities in complete metric spaces remain stable under Gamma-convergence perturbations of the driving functional, extending the Hilbert-space theory of Crandall, Liggett, Bénilan, Pazy and Attouch.
- **In plain words**: The paper is about how a process that moves steadily downhill on a landscape (a "gradient flow") behaves when the landscape itself is slightly changed, in a very general setting where points can be any objects with a notion of distance. The authors give several equivalent conditions under which the new flows converge to the flow for the limit landscape, and they show that the limit flow exists under suitable assumptions. They also include an example showing that one of the required conditions cannot be dropped.
- **Why it matters**: Gradient flows are a common tool for describing diffusion and evolution equations, so stability results of this kind matter for approximating hard equations by simpler ones. The text applies the results to nonlinear diffusion on Riemannian manifolds and to a generalization of a result of Sturm on RCD(K,∞) spaces, but the wider reach of these methods beyond these settings is not stated in the text.
- **Background needed**: - A gradient flow: a curve of points that continuously decreases a given energy, the metric analogue of rolling downhill.
- Metric space: a set with a distance function, with no need for coordinates or a linear structure.
- Gamma-convergence: a notion of convergence for functionals (energies) that preserves minimizers in the limit.
- Evolution Variational Inequality (EVI): an inequality characterizing gradient flows in metric spaces, with a parameter λ related to convexity.
- Moreau-Yosida regularization: a smoothed approximation of a functional, used to study its flows.
- Slope (metric slope): a measure of how steeply the energy decreases at a point.
- Riemannian manifold and RCD(K,∞) spaces: curved geometric spaces with lower Ricci curvature bounds in a synthetic sense.
- This is the second part of a series; the first paper is needed for full context. · level: research-level

<details><summary>Original abstract</summary>

We study the stability of gradient flows in a (complete) metric space $(X,\mathsf{d})$ characterized by Evolution Variational Inequalities ($\mathrm{EVI}_\lambda$) with respect to $\Gamma$-convergence perturbations of the generating functional, developing a metric counterpart of the classical theory of Crandall, Liggett, B\'enilan, Pazy and Attouch in Hilbert spaces. This is the second of a series of papers devoted to a thorough analysis of $\mathrm{EVI}_\lambda$-gradient flows in abstract metric spaces. Our main results are threefold. First, we characterize the $\Gamma$-$\limsup$ inequality for the metric slopes of a $\Gamma$-converging sequence of functionals in terms of the convergence of generalized Moreau-Yosida regularizations. Second, for a sequence of functionals all generating $\mathrm{EVI}_\lambda$-gradient flows, we identify four equivalent conditions for the convergence of the approximating flows to the limit flow, involving pointwise convergence of semigroups, convergence of Moreau-Yosida regularizations, the $\Gamma$-$\limsup$ inequality for the slopes and an asymptotic comparison of the energies along the flows for small times. Third, we prove that the $\mathrm{EVI}_\lambda$-gradient flow of the limit functional exists as a consequence of the existence of the approximating flows, under the $\Gamma$-$\limsup$ inequality for the slopes complemented by approximate $\lambda$-convexity of the limit functional. No coercivity assumption is required, and no weak topology needs to be available. An explicit example shows that the $\Gamma$-$\limsup$ inequality for the slopes cannot be dropped. Applications include nonincreasing sequences, Mosco-convergent sequences, nonlinear diffusion equations on Riemannian manifolds and a generalization of a result of Sturm on $\mathrm{EVI}_\lambda$-gradient flows on $\mathrm{RCD}(K,\infty)$ spaces without local compactness assumptions.

</details>

### [Regularity of $T$-junctions in the optimal partition problem](https://arxiv.org/abs/2612.13914)
*Daniela De Silva, Ovidiu Savin, Henrik Shahgholian* · `math.AP` · arXiv:2612.13914v1 · relevance 0.16

- **In one sentence**: The paper proves that blow-ups of the optimal partition problem at tetrahedral (T-junction) points in three dimensions are unique, and deduces that the free boundary near such points is a C^{1,α} deformation of the tetrahedral cone, with a partial extension to higher dimensions.
- **In plain words**: The paper studies how several regions meet when a space is divided up as efficiently as possible, such as soap films or cell boundaries. It looks at special points where three boundary walls meet in a tetrahedral, pyramid-like arrangement. The authors show that the shape of the boundary near such a point is well behaved and smooth enough to be described as a gently bent version of the ideal tetrahedral corner.
- **Why it matters**: The result gives a precise local description of singular points in an optimal partition problem, which is a known difficulty in this area. The text does not say how far the method extends beyond this setting, so its wider connections are uncertain.
- **Background needed**: - Optimal partition problem: dividing a space into regions that minimise total interface length or surface area, subject to constraints.
- Free boundary: the unknown dividing surface between regions, whose shape is part of the answer.
- Blow-up: zooming in very closely on a point to see the simplest shape the boundary looks like at that scale.
- Tetrahedral cone: the corner shape of a regular tetrahedron (pyramid) with its vertex at the point, the local pattern of three walls meeting at equal angles.
- C^{1,α} regularity: the boundary has a continuous tangent direction that varies in a controlled, Hölder-continuous way, which is smoother than merely continuous but less than fully smooth.
- Uniqueness of blow-ups: at a singular point, there is only one possible limiting cone shape, which is what allows a precise local description. · level: research-level

<details><summary>Original abstract</summary>

We prove uniqueness of blow-ups for the optimal partition problem in three dimensions at tetrahedral junctions ($T$-junctions), that is, at points where one blow-up has tetrahedral symmetry. We then deduce that, near each such point, the free boundary is a $C^{1,\alpha}$ deformation of the tetrahedral cone. We also consider points in higher dimensions with a cylindrical tetrahedral blow-up.

</details>

## Harmonic analysis

### [The correspondence of algebras and ideals in quantum harmonic analysis](https://arxiv.org/abs/2612.13976)
*Robert Fulsche* · `math.FA` · arXiv:2612.13976v1 · relevance 0.21

- **In one sentence**: The paper shows that the correspondence between function spaces and operator spaces in quantum harmonic analysis preserves algebra and ideal structure in both directions, and applies this to identify the Buchholz–Grundling resolvent algebra with the classical resolvent algebra in finite dimensions.
- **In plain words**: This paper is about a dictionary that links ordinary functions to operators (the mathematical objects that describe quantum measurements and motion). The authors show that this dictionary keeps two kinds of structure intact: the "algebra" property, meaning the collection is closed under its natural multiplication, and the "ideal" property, a more restrictive kind of closure. As a use of this, they show that two versions of a quantum "resolvent algebra" are the same object in any finite number of dimensions.
- **Why it matters**: The result gives a precise way to move questions between classical functions and quantum operators without losing algebraic structure, which may help in studying quantum systems. The text does not say more about wider impact, so the broader significance is uncertain from this summary alone.
- **Background needed**: - Harmonic analysis: the study of expressing functions as combinations of waves (Fourier-type tools).
- Quantum harmonic analysis: a framework that maps functions to operators on quantum-mechanical Hilbert spaces and back.
- Algebra (in this sense): a set of objects closed under addition, scaling and multiplication; for functions this is pointwise multiplication, for operators it is composition.
- Ideal: a special subset of an algebra that absorbs multiplication by any element of the algebra; one-sided and two-sided ideals differ in which side the absorption happens.
- Resolvent algebra: an algebra built from resolvents, which are inverses of shifted operators like (H - z)^{-1}, used in quantum mechanics to describe dynamics.
- Finite dimensions: systems with a finite number of degrees of freedom. · level: research-level

<details><summary>Original abstract</summary>

We show that the correspondence theory of quantum harmonic analysis preserves the algebra property in both directions: two corresponding spaces are algebras under pointwise multiplication and operator composition, respectively, if and only if one of them is an algebra. Moreover, we establish a corresponding result for ideals, showing that ideals on the function-space side correspond precisely to one-sided, and hence two-sided, ideals on the operator-space side. As an application, we prove that the resolvent algebra in the sense of Buchholz and Grundling corresponds to the classical resolvent algebra in arbitrary finite dimensions.

</details>

### [Parabola Decoupling Inequalities With Constant Loss](https://arxiv.org/abs/2612.14426)
*Jiahan Du* · `math.CA` · arXiv:2612.14426v1 · relevance 0.16

- **In one sentence**: The paper proves an ℓ²(L^p) decoupling inequality for the parabola in the plane with a constant independent of the scale parameter δ for 2 ≤ p < 6, via a weak-type bound obtained from wave packet decomposition and frequency pruning, and derives an O(log δ⁻¹) bound at p = 6.
- **In plain words**: The paper studies how a function built from pieces that each live in a thin band of frequencies can be controlled by the sizes of those pieces. It shows that, for a range of exponents up to 6, the loss in this control stays bounded no matter how fine the pieces are (the scale δ). At the endpoint exponent 6, the loss grows only logarithmically as δ shrinks.
- **Why it matters**: Decoupling inequalities are a central tool in harmonic analysis, linked to Fourier restriction and to PDE estimates and number-theory problems, so a constant-loss result is of interest to specialists. The text does not say how far the result extends beyond the parabola in the plane, so broader impact is unclear from this excerpt alone.
- **Background needed**: - Fourier transform: decomposing a function into waves of different frequencies.
- Decoupling inequality: a bound comparing the size of a sum of pieces (each with frequencies in a small region) to the sizes of the individual pieces.
- Parabola caps: the parabola is split into small arcs of width δ, each giving a frequency region of size δ by δ².
- L^p norms: measures of a function's size; p controls how strongly large values are weighted.
- Weak-type bound: a bound on how often a function exceeds a height α, used as a stepping stone.
- Wave packets: localized pieces of waves; frequency pruning removes parts of frequency content to make counting work.
- Constant versus logarithmic loss: a constant loss does not grow as δ shrinks; a logarithmic loss grows slowly. · level: research-level

<details><summary>Original abstract</summary>

Let $0<\delta\le 1/2$, and let $f_\theta$ have Fourier supports in $\delta\times\delta^2$ caps along the parabola. We prove an $\ell^2(L^p)$ decoupling inequality for the parabola in $\mathbb R^2$, with a constant independent of $\delta$ for $2\le p<6$. For $F=\sum_\theta f_\theta$, the main step is the weak bound \[ \sup_{\alpha>0}\alpha^6|\{|F|>\alpha\}| \lesssim\left(\sum_\theta\|f_\theta\|_\infty^2\right)^2 \sum_\theta\|f_\theta\|_2^2, \] obtained through wave packet decomposition and a frequency pruning procedure. We also establish an $O(\log \delta^{-1})$ bound for $\ell^2(L^6)$ parabola decoupling from the same weak bound.

</details>

## Complex analysis

### [Entire functions of small order with escaping sets of measure zero](https://arxiv.org/abs/2612.04909)
*Walter Bergweiler, Weiwei Cui* · `math.DS` · arXiv:2612.04909v1 · relevance 0.08

- **In one sentence**: The paper shows that for every preassigned positive order there is a transcendental entire function whose escaping set (points whose iterates tend to infinity) has Lebesgue measure zero.
- **In plain words**: The paper studies functions that take a complex number and repeatedly apply a rule, asking which starting points send the results off to infinity. It shows that, for any chosen positive "growth rate" (order), one can build such a function whose set of escaping starting points is so small it has zero area. The text given is only a one-sentence summary, so details of the construction are not available here.
- **Why it matters**: It answers a question about how large the escaping set can be for functions of a given growth rate, which is a topic of active interest in the iteration theory of entire functions. The connection to wider applications is not stated in the text, so its broader significance is unclear.
- **Background needed**: - Entire function: a function of a complex variable that is differentiable everywhere in the complex plane (no poles), such as e^z.
- Order: a measure of how fast an entire function grows; a function of order rho grows roughly like exp(|z|^rho) for large |z|.
- Iteration: applying a function repeatedly, f(f(f(z))), and watching where the sequence goes.
- Escaping set: the set of starting points whose iterates tend to infinity.
- Measure zero: a set with no "area" in the complex plane, so it is negligible in the sense of area, though it can still be infinite or dense. · level: research-level

<details><summary>Original abstract</summary>

It is shown that there exists an entire function of any preassigned positive order for which the escaping set has measure zero.

</details>

### [Weak factorization and Hankel forms for holomorphic Hardy type tent spaces](https://arxiv.org/abs/2612.14473)
*Jiale Chen, Bin Liu* · `math.CV` · arXiv:2612.14473v1 · relevance 0.07

- **In one sentence**: The paper proves weak factorizations for holomorphic Hardy-type tent spaces on the unit ball (for 1 ≤ p, q < ∞ and α > −n−1), using an atomic decomposition and sequence tent space factorization, and applies this to characterize bounded Hankel forms and small Hankel operators, including the endpoint cases p = 1 and q = 1.
- **In plain words**: This is a result in pure mathematics about certain families of analytic functions (functions that are smooth in the complex sense) defined on a ball in complex space. The authors show that every function in these spaces can be written as a combination of simpler pieces in a controlled way, which is a "weak factorization." They use this to describe exactly when a certain kind of bilinear pairing, called a Hankel form, is bounded.
- **Why it matters**: Factorization theorems of this kind are standard tools in function theory and operator theory, and they tie together questions about function spaces and operators acting on them. The text does not discuss applications beyond Hankel forms, so any wider connection is uncertain.
- **Background needed**: - Holomorphic function: a complex-valued function that is differentiable in the complex sense, here on the unit ball in complex n-dimensional space.
- Hardy-type spaces: spaces of functions whose size is measured by an integral norm with exponent p; tent spaces are a related family that measure functions via an integral over a cone-shaped region above the boundary.
- Atomic decomposition: writing a function as a sum of basic building blocks ("atoms") with controlled size.
- Weak factorization: expressing a function as a sum of products of two functions from specified spaces, with control on the total size.
- Hankel form/operator: a bilinear or linear map built from a product of functions, whose boundedness is a standard question in analysis.
- Exponents p, q and parameter α: indices that set the integrability and the weight of the measure. · level: research-level

<details><summary>Original abstract</summary>

We establish weak factorizations for holomorphic Hardy type tent spaces $\HT_{q,\alpha}^p$ on the unit ball for $1\leq p,q<\infty$ and $\alpha>-n-1$. The proof uses an atomic decomposition valid for all $0<p,q<\infty$, together with factorization of sequence tent spaces and finite sign averaging. As an application, we characterize bounded Hankel forms and the associated small Hankel operators, including the cases $p=1$ and $q=1$.

</details>

## Operator algebras and spectral theory

### [Solid group von Neumann algebras beyond biexactness](https://arxiv.org/abs/2612.15272)
*Yanyu Wang* · `math.OA` · arXiv:2612.15272v1 · relevance 0.29

- **In one sentence**: The paper constructs finitely generated groups whose group von Neumann algebras are solid, including nonexact groups and exact non-biexact groups, and characterizes relative biexactness for generalized wreath products via Schreier graphs and stabilizers at infinity.
- **In plain words**: This paper is about a question in operator algebra: which infinite groups give rise to "solid" algebras, a strong structural property of the operator algebra built from the group. The authors build new examples of finitely generated groups with this property, including some that are not exact and some that are exact but not biexact. They also give a criterion, phrased in terms of a graph and certain group behaviour at infinity, for when one family of constructed groups has the relative biexactness property.
- **Why it matters**: Solidity and exactness-type properties sit at the boundary between group theory and operator algebras, and new examples help map which property goes with which group structure. The text does not say how far these examples extend the known classification, so the wider significance is unclear from the abstract alone.
- **Background needed**: - A group: a set of symmetries with a combining rule; "finitely generated" means a few elements suffice to build all of it.
- Group von Neumann algebra: an algebra of bounded operators built from a group, acting on a Hilbert space (a space of possible quantum states).
- Solidity: a rigidity property saying that certain subalgebras must be close to amenable (roughly, "averageable" in a measure-theoretic sense).
- Exactness and biexactness: stability properties of groups under taking certain limits or actions; exact groups are the ones with a well-behaved reduced group C*-algebra, and biexactness is a stronger two-sided version.
- Amenability: a group is amenable if it admits an invariant mean, a notion of averaging over the group.
- Wreath products, Schreier graphs, and the Magnus embedding: standard constructions for building new groups from old ones, graphs recording group actions, and a specific embedding technique.
- Bernoulli crossed products and Chifan–Ioana theorem: a tool from the theory of von Neumann algebra actions used to derive solidity. · level: research-level

<details><summary>Original abstract</summary>

We construct finitely generated nonexact groups with solid group von Neumann algebras, using the Magnus embedding and Chifan-Ioana's theorem on Bernoulli crossed products. We also construct finitely generated exact, non-biexact groups with solid group von Neumann algebras as finite-lamp generalized wreath products over hyperbolic groups. For generalized wreath products over finitely generated groups, we characterize relative biexactness by uniform local amenability of the associated Schreier graph and amenability of stabilizers at infinity.

</details>

### [Akcoglu's maximal ergodic theorem on non-commutative $L_p$-spaces](https://arxiv.org/abs/2612.15450)
*Hiranmoy Ghorui, Guixiang Hong, Samya Kumar Ray* · `math.OA` · arXiv:2612.15450v1 · relevance 0.13

- **In one sentence**: The paper proves a maximal ergodic inequality for positive contractions on non-commutative L_p-spaces (1<p<∞, semifinite von Neumann algebras), using an argument that avoids dilation and also gives a new proof of Akcoglu's theorem in the classical commutative case.
- **In plain words**: The paper studies how averages of repeated applications of a "well-behaved" operator on a space of generalized functions can be controlled by the size of the starting input. It shows that the largest of these running averages, measured in a standard size norm, is bounded by a constant times the input's size. The authors reach this without the usual trick of enlarging the setting into a larger system, which is not available in this more general setting, and their route also gives a fresh proof of the classical result.
- **Why it matters**: Maximal ergodic theorems are basic tools for showing that averages of dynamical processes converge almost everywhere, so extending Akcoglu's theorem to non-commutative spaces, where the dilation method fails, is a meaningful step. The text does not discuss applications, so any wider connection is uncertain.
- **Background needed**: - Ergodic theorems: long-run averages of repeated operations (like a Markov chain or measure-preserving map) and their convergence.
- Maximal inequality: a bound on the supremum of all running averages, not just one, which is what gives pointwise convergence.
- L_p-spaces: spaces of functions whose p-th power is integrable; p measures the type of size norm.
- Von Neumann algebras: a noncommutative generalization of spaces of bounded functions; "non-commutative" means the order of multiplication matters.
- Trace and semifiniteness: a generalized notion of integration on such algebras.
- Positive contraction: a linear map that keeps positive elements positive and does not increase the norm.
- Dilation: embedding an operator into a larger space where it becomes a simpler, measure-preserving action; the paper avoids this. · level: research-level

<details><summary>Original abstract</summary>

Let $1<p<\infty$, and let $(\calM,\tau)$ be a semifinite von Neumann algebra equipped with a normal faithful semifinite trace $\tau$. Let $T:L_p(\calM)\to L_p(\calM)$ be a positive contraction on the associated non-commutative $L_p$-space. In this article, we prove the maximal ergodic inequality \[ \norm{(M_n(T)x)_{n\ge1}}_{L_p(\calM;\ell_\infty)}\le C_p\norm{x}_p \] for all $x\in L_p(\calM)$, where $C_p$ is a positive constant depending only on $p$. Our argument avoids the use of dilation, which is unavailable for general positive contractions in the non-commutative setting, and yields a completely new proof of Akcoglu's maximal ergodic theorem even in the classical setting.

</details>

## Algebra

### [Quasi-Noetherian and quasi-Artinian groups](https://arxiv.org/abs/2612.14909)
*Falih A. M. Aldosray, Ian Stewart* · `math.GR` · arXiv:2612.14909v1 · relevance 0.15

- **In one sentence**: The paper studies quasi-Noetherian and quasi-Artinian groups, which generalise the Noetherian and Artinian chain conditions on normal subgroups, and proves structural results about their radicals, soluble extensions, finite-index subgroups and FC-groups.
- **In plain words**: The paper looks at groups, which are collections of symmetries or transformations that can be combined, and at rules about how long chains of their special sub-collections can go on. It introduces and studies two related versions of these rules, called quasi-Noetherian and quasi-Artinian. The authors prove several results, such as that certain key subgroups can be written as intersections of finitely many prime subgroups, and that these conditions carry over to soluble extensions and to finite-index subgroups.
- **Why it matters**: The results parallel known theorems about rings and Lie algebras, which suggests a common structure across algebra, though the text does not claim wider applications. The authors also show that the Lie algebra analogues of some of these theorems are false, which is a useful boundary marker for how far the analogy goes.
- **Background needed**: - Group: a set with an operation (like combining symmetries) that is associative, has an identity and inverses.
- Normal subgroup: a subgroup that stays the same under conjugation by any group element.
- Noetherian / Artinian: chain conditions saying every ascending (Noetherian) or descending (Artinian) chain of normal subgroups eventually stops.
- Fitting and soluble radical: the largest nilpotent or soluble normal subgroups, used as measures of a group's structure.
- Prime and semiprime normal subgroups: analogues of prime and semiprime ideals in ring theory.
- Soluble-by-finite / finite-by-soluble: groups built from a soluble group and a finite group in a particular order.
- FC-group: a group in which every element has finitely many conjugates.
- Lie algebra: an algebraic structure with a bracket operation, used to study continuous symmetries. · level: research-level

<details><summary>Original abstract</summary>

We investigate various chain conditions in groups; in particular, quasi-Noetherian and quasi-Artinian groups. These notions generalise the usual Noetherian and Artinian conditions for normal subgroups, and some results are analogous to known theorems about rings and Lie algebras. We establish basic closure properties, study the Fitting and soluble radical, and discuss prime and semiprime normal subgroups. We prove that the radical is the intersection of finitely many prime normal subgroups in both quasi-Noetherian and quasi-Artinian groups; that any soluble extension of a Noetherian group is quasi-Noetherian, with a similar result for quasi-Artinian groups; and that any normal subgroup of finite index in a quasi-Noetherian (respectively quasi-Artinian) group is quasi-Noetherian (respectively quasi-Artinian), analogues of theorems of Wilson for Noetherian and Artinian groups. We give two examples to show that the natural analogues of these theorems for Lie algebras are false. Finally, we prove that for FC-groups the conditions quasi-Noetherian, quasi-Artinian, soluble-by-finite, and finite-by-soluble are equivalent.

</details>

### [First-order criteria for solvability of linear groups](https://arxiv.org/abs/2612.15392)
*Amir Borhani, Benjamin Martin* · `math.GR` · arXiv:2612.15392v1 · relevance 0.12

- **In one sentence**: The paper gives first-order (logic-sentence) axiomatisations of solvability for linear groups and linear algebraic groups, shows no universal sentence works for all linear groups, and shows solvability is not axiomatisable for topologically finitely generated profinite groups.
- **In plain words**: This paper is about when a group of symmetries (a mathematical object made of transformations that can be combined) can be taken apart in a series of simple steps, a property called solvability. The authors ask whether a single logical statement, written in the language of quantifiers "for all" and "there exists", can capture exactly which groups have this property. They show that it can for linear groups and for linear algebraic groups, but not with the simpler "for all" statements alone, and that it cannot be done for a certain class of profinite groups.
- **Why it matters**: It sharpens what logic can and cannot say about a basic structural property of groups, which matters for model theory, the study of how mathematical structures are described by logical formulas. The text does not indicate applications beyond this area.
- **Background needed**: - Group: a set of invertible operations closed under combining them.
- Solvable group: one that can be built up from abelian (order-independent) pieces through a chain of normal subgroups.
- Linear group: a group realised as invertible matrices.
- First-order sentence: a logical statement using "for all" and "there exists" over group elements, with no quantifiers over sets.
- Universal sentence: a first-order statement using only "for all" quantifiers.
- Axiomatisation: a set of sentences whose models are exactly the groups in a given class.
- Profinite group: a group built as a limit of finite groups, carrying a topology. · level: research-level

<details><summary>Original abstract</summary>

J. Wilson showed that the first-order sentence $\psi_{56}$ given by $$ (\forall g)\ g\neq 1 \implies (\forall h_1,\ldots, h_{56})\,(\forall k_1,\ldots, k_{56})\ \prod_{i=1}^{56} [g^{h_i}, g^{k_i}]\neq g $$ axiomatises solvability for the class of finite groups. We prove that solvability is axiomatised for the class of linear groups by a single sentence, and we find a parameter-free formula which characterises the elements of the solvable radical of every linear group. The proof rests on the following result: if $\Gamma$ is a nonsolvable linear group then, after successively factoring out at most three centralisers of conjugacy classes, we obtain a nontrivial group which is finite and nonsolvable, or has no nontrivial abelian normal subgroups. We prove that $\psi_{56}$ axiomatises solvability for the class of linear algebraic groups over an algebraically closed field, but that no universal sentence axiomatises solvability for the class of linear groups. We also prove that solvability is not axiomatised for the class of topologically finitely generated profinite groups by any set of sentences.

</details>

## Representation theory

### [A simplified version of OpenAI's proof of the Deligne--Drinfeld conjecture](https://arxiv.org/abs/2612.14051)
*Benjamin Enriquez, Leila Schneps* · `math.QA` · arXiv:2612.14051v1 · relevance 0.16

- **In one sentence**: This paper gives an alternative proof of the Deligne–Drinfeld conjecture, using a Lie subalgebra over F_2 of primitive elements in the universal enveloping algebra of the infinitesimal braid Lie algebra on four strands, equipped with a decreasing "u-filtration," together with a second part adapted from an earlier version of Willwacher's argument.
- **In plain words**: Mathematicians recently proved a long-standing conjecture of Deligne and Drinfeld, and a later paper by Willwacher proposed a simpler route to that proof. This paper offers a different version of the first half of that simplified route, which relies on a concrete calculation in a carefully chosen algebraic structure built from four-strand braids. The second half follows an argument from an earlier version of Willwacher's paper.
- **Why it matters**: The text presents this as a streamlining of a recently announced proof, so its value lies in offering a potentially more elementary path to the same result. I cannot tell from the text how much simpler it is in practice or what wider consequences the conjecture has, so the significance beyond this proof is unclear to me.
- **Background needed**: - Deligne–Drinfeld conjecture: a conjecture about the structure of a certain Lie algebra arising from braids (the text does not state it explicitly).
- Braid Lie algebra: an algebraic object encoding how strands can be braided and how they interact; the "infinitesimal" version is a linearised form.
- Lie algebra: a vector space with a bracket operation, used to capture symmetries and infinitesimal change.
- Universal enveloping algebra: a larger associative algebra built from a Lie algebra, in which the Lie algebra sits.
- Primitive elements: elements of that enveloping algebra behaving additively under the coproduct; they form a Lie subalgebra.
- Filtration and associated graded: a nested family of subspaces used to break a structure into simpler graded pieces.
- F_2: the field with two elements, so the argument works in characteristic 2 arithmetic. · level: research-level

<details><summary>Original abstract</summary>

The Deligne-Drinfeld conjecture was recently proved by OpenAI; later, Willwacher (arXiv:2610.15592) proposed a simplification of this proof consisting in two parts, of which we propose an alternative version. Regarding the first part, our argument, inspired by the OpenAI paper,is based on a Lie subalgebra $T_4$ over $\mathbb{F}_2$ of the Lie algebra of primitive elements in $U\mathfrak t_4$ (where $\mathfrak t_4$ is the infinitesimal braid Lie algebra with four strands) equipped with a certain decreasing filtration (the 'u-filtration'), and an elementary computation in a suitable quotient of the associated graded Lie algebra. For the second part, we adapt an argument from the first version of Willwacher's paper.

</details>

### [Matrix recursion for exotic realizations](https://arxiv.org/abs/2612.14064)
*Ben Elias, Amit Hazi* · `math.RT` · arXiv:2612.14064v1 · relevance 0.09

- **In one sentence**: The paper extends a matrix recursion functor to the exotic Hecke category at an l-th root of unity, relating ordinary affine Hecke category objects to "dilated" exotic objects and deriving a lower bound on the l-exotic Kazhdan-Lusztig basis in terms of the ordinary one.
- **In plain words**: This is about a mathematical framework built from symmetry transformations (the affine Weyl group) and the algebra of quantum groups. The authors take a known tool that links two such structures and adapt it to a version of the framework that works when a parameter is a root of unity, a special number whose powers cycle back to 1. By translating this into counting problems, they obtain a bound that relates the new objects to the older, better-understood ones.
- **Why it matters**: The text says the results give strong evidence for quantum geometric Satake at a root of unity and for the Lusztig-Williamson "philosophy of generations" of tilting characters for SL_n. Whether these connections are fully established rests on the full paper, which the given text does not include.
- **Background needed**: - Affine Weyl group: an infinite family of symmetries (reflections and shifts) tied to the root system of a Lie group, here of type A.
- Hecke category: a categorified version of the Hecke algebra, a deformation of the group algebra of a symmetry group with a parameter q.
- Kazhdan-Lusztig basis: a special basis of the Hecke algebra with positivity and combinatorial properties; the "canonical basis" here is its exotic analogue.
- Quantum group U_q(sl_n): a deformation of the Lie algebra sl_n, whose representations are related to the exotic Hecke category via the quantum Satake equivalence.
- Root of unity: a value of q for which some power equals 1; the paper works at an l-th root of unity.
- Tilting characters: certain special representations of reductive groups whose multiplicities are studied via the Lusztig-Williamson generation idea.
- Decategorification: passing from a category of objects to a numerical or algebraic shadow (e.g., counting classes), which yields the bases above. · level: research-level

<details><summary>Original abstract</summary>

The exotic realization is a $q$-deformation of the standard reflection representation of the affine Weyl group of type $\tilde{A}_{n-1}$. Its corresponding Hecke category is closely connected to the representation theory of Uq (sln) via the quantum Satake equivalence (of the first author and Thomas). We generalize the second author's matrix recursion functor to the exotic Hecke category at an $l$th root of unity. Broadly speaking, this gives a structural relationship between objects of the ordinary affine Hecke category, and "dilated" objects in the exotic Hecke category. By decategorifying we obtain a new lower bound on the corresponding canonical basis (the $l$-exotic Kazhdan-Lusztig basis) in terms of the ordinary Kazhdan-Lusztig basis. This provides strong evidence for quantum geometric Satake at a root of unity, and for the Lusztig-Williamson "philosophy of generations" of tilting characters for $\mathrm{SL}_n$.

</details>

## Number theory

### [Carmichael polynomials for Drinfeld modules](https://arxiv.org/abs/2612.14986)
*Alexis Lucas* · `math.NT` · arXiv:2612.14986v1 · relevance 0.14

- **In one sentence**: The paper defines Carmichael polynomials for Drinfeld modules via their L-series, proves prime number theorems for arithmetic progressions and a Brun-Titchmarsh-type bound for non-CM Drinfeld modules, and uses these to show there are infinitely many Carmichael polynomials for non-CM Drinfeld modules.
- **In plain words**: This paper works in a number-theory setting that resembles the study of elliptic curves, but with Drinfeld modules, which are analogues built over function fields rather than the usual integers. The author introduces a new kind of object called a "Carmichael polynomial" for these modules, using a generalized counting function (an L-series) as the main tool. The text reports proofs of several results about how primes are distributed, which are then used to show that there are infinitely many such polynomials for the non-CM case.
- **Why it matters**: Prime number theorems and their refinements are central tools in number theory, and this paper extends them to a function-field analogue of elliptic curves. The text does not say what applications the Carmichael polynomials have beyond this infinitude result, so their wider significance is unclear from the abstract alone.
- **Background needed**: - Prime number theorem: a statement about how densely primes occur, and in arithmetic progressions (numbers of a fixed form such as 4k+1).
- Brun-Titchmarsh theorem: an upper bound on how many primes lie in such progressions over a range.
- Function fields: number systems built from polynomials over a finite field, playing the role the integers play in ordinary number theory.
- Drinfeld modules: objects over function fields that act as analogues of elliptic curves.
- CM vs non-CM: "complex multiplication" is a special symmetry; CM modules are the special ones, non-CM are the generic ones.
- L-series: an analytic function encoding arithmetic data, used to study prime distribution. · level: research-level

<details><summary>Original abstract</summary>

The purpose of this paper is to introduce the notion of Carmichael polynomial for Drinfeld modules. The natural approach will be using the notion of $L$-series associated with Drinfeld modules, following the construction in the setting of elliptic curves. Then, we prove certain prime number theorems for arithmetic progressions and a Brun-Titchmarsh theorem for non-CM Drinfeld modules, which allows us to prove the infinitude of Carmichael polynomials for non-CM Drinfeld modules.

</details>

### [Modular symbols in arithmetic progressions and the squarefree case](https://arxiv.org/abs/2612.15022)
*Svenja zur Verth* · `math.NT` · arXiv:2612.15022v1 · relevance 0.09

- **In one sentence**: The paper restricts Petridis and Risager's average normal-distribution result for modular symbols to squarefree denominators, computing moments in arithmetic progressions with explicit dependence on the modulus.
- **In plain words**: The paper studies how certain number-theoretic quantities called modular symbols are spread out as their denominators vary. The authors show that when the denominators are restricted to squarefree numbers (numbers not divisible by any square other than 1), these quantities still follow a normal, bell-curve-shaped distribution on average. They do this by computing statistical moments over arithmetic progressions, and they also work out the leading terms of the fourth moment explicitly.
- **Why it matters**: The work refines a known result by restricting it to a natural subset of denominators, and it is motivated by conjectures of Mazur, Rubin and Stein about these distributions. The text does not say how far these conjectures are advanced by the result, so its wider significance is uncertain from the abstract alone.
- **Background needed**: - Modular symbols: arithmetic quantities attached to modular forms and rational numbers, used to study elliptic curves and L-functions.
- Normal distribution: the bell-curve pattern of values around an average.
- Moments: averages of powers of a quantity (for example the mean of its squares or fourth powers); matching moments is a standard way to identify a distribution.
- Arithmetic progressions: sets of numbers of the form a + kq, here used to split denominators into classes.
- Squarefree number: an integer not divisible by any perfect square greater than 1, such as 6 or 15 but not 12.
- Explicit dependence on the modulus: the error and main terms are tracked with clear formulas in terms of the modulus, not just shown to exist. · level: research-level

<details><summary>Original abstract</summary>

Motivated by conjectures of Mazur, Rubin and Stein, the distribution of modular symbols has received considerable attention in recent years. Notably Petridis and Risager established their normal distribution on average over all denominators. In this work we restrict this average to squarefree denominators and prove that the modular symbols remain normally distributed. To this end, we compute the moments in arithmetic progressions with explicit dependency on the modulus. We furthermore compute the first two coefficients for all even moments and the full main term of the fourth moment explicitly.

</details>

## Algebraic geometry

### [The moduli space of admissible $A_r$-stable curves](https://arxiv.org/abs/2612.14163)
*Davide Gori, Ludvig Modin, Michele Pernice* · `math.AG` · arXiv:2612.14163v1 · relevance 0.32

- **In one sentence**: The paper builds proper good moduli spaces (modular compactifications of the moduli of smooth pointed curves) from stacks of admissible A_r-stable curves, proving separatedness for r ≤ 5 via the valuative criteria of Alper, Halpern-Leistner and Heinloth, and showing these spaces are proper but not projective for r = 5 and not schemes for large genus with no marked points.</one_liner>
<parameter name="plain">The paper is about the space of all possible smooth curves (shapes like smooth loops with marked points), which mathematicians want to complete by adding limiting shapes so the space has no gaps. The authors build such completed spaces from a family of "admissible A_r-stable" curves they defined earlier. They show the resulting spaces are well-behaved for small values of r, and that for some cases they are not the simplest kind of geometric object.
- **Why it matters**: Compactifying the moduli space of curves is a central problem in algebraic geometry, and the paper gives concrete results on when a particular construction works and what kind of space it yields. The text does not say how these spaces compare with existing compactifications, so the wider significance is unclear from the abstract alone.</why>
<parameter name="background">- A "curve" here is a one-dimensional algebraic variety, roughly a smooth or singular loop-like shape; "smooth pointed curve" means a curve with chosen marked points.
- A moduli space parametrizes all such curves up to isomorphism; a "compactification" adds limiting objects so the space is complete.
- "Stacks" and "good moduli spaces" are tools that handle objects with symmetries; a good moduli space is a coarse quotient that remembers the essential geometry.
- "Separated" and "proper" are topological completeness and no-escape-to-infinity conditions; "projective" means embeddable in projective space.
- Valuative criteria test these properties by checking limits along families over a discrete valuation ring.
- "Genus" is the number of holes in the curve's surface; "not a scheme" means the space lacks the standard property that makes it a classical geometric space.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

In this paper we construct new modular compactifications of the moduli space of smooth pointed curves. These arise as proper good moduli spaces of the stacks of admissible \(A_r\)-stable curves we introduced in a previous paper. We use a beyond GIT approach for the construction, showing the existence of a separated good moduli space for $r \leq 5$, via valuative criteria introduced by Alper, Halpern-Leistner and Heinloth. The constructed moduli spaces are proper but not projective for $r=5$. Furthermore, we show that for big genera and no marked points, these moduli spaces are not schemes.

</details>

### [On the Chow ring of the moduli space $\mathcal{M}_{5,10}$](https://arxiv.org/abs/2612.14318)
*Yuhan Liu* · `math.AG` · arXiv:2612.14318v1 · relevance 0.26

- **In one sentence**: The paper proves that the rational Chow ring of the moduli space of genus 5 curves with 10 marked points is generated by tautological classes.
- **In plain words**: The paper studies the space of all possible smooth curves of a given complexity (genus 5, with 10 labeled points marked on them), a kind of catalogue of shapes. It asks whether the algebraic "building blocks" that describe this space can all be built from a standard family of natural pieces, called tautological classes. The text reports that the answer is yes for this case.
- **Why it matters**: Knowing whether the Chow ring is tautological tells specialists how far the simple, well-understood classes go in describing the moduli space, which is a central question in the field. The text itself gives only the main claim, so its wider significance and links to other results cannot be judged from it alone.
- **Background needed**: - Moduli space: a geometric space whose points correspond to families of mathematical objects, here smooth algebraic curves.
- Genus: the number of "holes" in a curve's surface; genus 5 means five holes.
- Marked points: labeled points chosen on the curve; 10 here.
- Chow ring: an algebraic structure that organizes the subvarieties of a space up to equivalence, used to measure its geometry.
- Rational coefficients: the calculation uses fractions, not integers.
- Tautological ring: the subring generated by natural classes built from the curve's geometry, such as psi-classes and kappa-classes.
- Background in algebraic geometry and intersection theory is needed to follow the proof. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we prove that the rational Chow ring $A^*(\mathcal{M}_{5,10})$ is tautological.

</details>

## Topology

### [Topology of Kaliman modifications](https://arxiv.org/abs/2612.14189)
*Masatomo Akagawa, Naohiko Kasuya, Sakumi Sugawara* · `math.GT` · arXiv:2612.14189v1 · relevance 0.13

- **In one sentence**: The paper recasts Kaliman modifications (blow-up based operations that build contractible complex algebraic varieties) as 2-handle attachments on a standard handle decomposition, and uses this to produce a Kirby diagram for the tom Dieck–Petrie surface A_{2,3} when M is C^2.
- **In plain words**: This paper looks at a specific geometric construction in algebraic geometry, called a Kaliman modification, which takes a complex algebraic shape and produces a new one by a "blow-up" (replacing a point with a larger curved piece). The authors describe this construction in the language of differential topology, which studies smooth shapes by gluing simple pieces together. Using that description, they give a method for drawing a Kirby diagram (a standard picture-code for 4-dimensional shapes) of the resulting object in the plane case, and apply it to a known contractible surface, the tom Dieck–Petrie surface A_{2,3}.
- **Why it matters**: The text presents this as a simpler, explicit picture of a known contractible algebraic surface, which can help in studying such surfaces with topological tools. The text does not state broader consequences, so further impact is unclear from this abstract alone.
- **Background needed**: - Complex algebraic variety: a shape defined by polynomial equations over complex numbers.
- Hypersurface: a shape of codimension one inside a space (e.g., a curve inside a plane).
- Blow-up: an operation that replaces a point with the set of directions through it, changing the shape locally.
- Contractible: a space that can be continuously shrunk to a point; it has no holes in the topological sense.
- Handle decomposition: building a shape by attaching pieces ("handles") of increasing dimension.
- 2-handle attachment: gluing a 2-dimensional handle onto a 4-dimensional shape along a circle.
- Kirby diagram: a link drawing with framings that encodes a 4-manifold. · level: research-level

<details><summary>Original abstract</summary>

A Kaliman modification is an operation that produces a new complex algebraic variety from a given one by means of a blow-up, and provides an effective method for constructing contractible algebraic varieties. In this paper, we study Kaliman modifications from the viewpoint of differential topology. Let $M$ be a smooth complex algebraic variety of dimension $n$, $F\subset M$ an irreducible hypersurface, and $a\in F$ a smooth point. We give an explicit differential-topological description of Kaliman modifications as $2$-handle attachments, using the standard handle decomposition of $\overline {\mathbb{C} P^n}$ associated with a blow-up. When $M=\mathbb{C}^2$, combining this description with a result of the third author, we give a method for constructing a Kirby diagram of $\mathrm{Kalmod}(M,F,a)$ as a $4$-manifold. As an application, we obtain a simple Kirby diagram for the tom Dieck--Petrie surface $A_{2,3}$, a well-known contractible algebraic surface.

</details>

### [Computing Homology Presentations from 3-parameter Filtrations Efficiently](https://arxiv.org/abs/2612.15321)
*Tamal K. Dey, Shubhankar Varshney* · `math.AT` · arXiv:2612.15321v1 · relevance 0.12

- **In one sentence**: The paper gives an algorithm, with implementation, for computing free presentations of homology modules from 3-parameter filtrations, adapting Lesnick–Wright's 2-parameter reduction and Kerber–Rolle's skipping strategy, and reports experiments against Macaulay2 and Singular.
- **In plain words**: The paper is about a way to describe shape information in data that is sorted by three settings at once, such as three scale or time parameters. A "presentation" is a compact list of generators (building blocks) and the relations between them, which is a standard summary used before further analysis. The authors propose a computation method for this summary in the three-parameter case and report that it runs faster than two existing computer algebra systems on their tests.
- **Why it matters**: Two-parameter persistence has received much more attention than three-parameter persistence, so faster tools for the harder case may matter for topological data analysis. The text reports only timing comparisons against two named systems and does not say how broadly the speedup holds on other data.
- **Background needed**: - Persistent homology: a method that tracks holes and connected pieces in data as a scale parameter grows.
- Multiparameter persistence: the same idea with two or more scale parameters at once, which is much harder to handle than one parameter.
- Persistence module: the algebraic object (a family of vector spaces with maps between them) that records this tracking.
- Free presentation: a matrix listing generators and the relations among them, which summarizes the module compactly.
- Matrix reduction: row and column operations on a matrix to simplify it, the core computational step.
- Macaulay2 and Singular: general computer algebra software used here as baselines. · level: research-level

<details><summary>Original abstract</summary>

A free presentation of a persistence module ${\sf M}$ is a morphism (matrix) from a free module representing relations to another free module representing a set of generators for ${\sf M}$. Computing presentation of a homology module induced by an input filtration or a chain complex is an essential step in multiparameter persistence for further postprocessing in topological data analysis (TDA). Considerable progress has been made in this respect for $2$-parameter persistence modules. The scenario for $3$-parameter is not settled as much. We propose and implement an algorithm for computing this presentation efficiently. This efficiency is derived from (i) a non-trivial adaptation of an algorithm by Lesnick and Wright~\cite{lensickwright} for $2$-parameter that reduces matrices with a traversal order in tandem with its storage order, and (ii) a strategy akin to Kerber and Rolle~\cite{Kerber2020FastMP} for identifying and skipping unnecessary reductions at certain grades. We present experimental results that significantly outperform {\sc Macaulay2} and {\sc Singular} for computing homology presentation in $3$-parameter.

</details>

## Dynamical systems

### [Revisiting some main results of infinite ergodic theory through perturbation theory](https://arxiv.org/abs/2612.15141)
*Ali Akhavi, Eda Cesaratto, Fr\'ed\'eric Paccaut et al.* · `math.DS` · arXiv:2612.15141v1 · relevance 0.20

- **In one sentence**: The paper gives an alternative, operator-theoretic proof of two infinite ergodic theory results (convergence in law of the normalized information function to a Mittag-Leffler law, and convergence in probability of the Shannon-McMillan-Breiman ratio to the entropy) for interval maps with a regularly varying indifferent fixed point, using a generating function built from the secant transfer operator.
- **In plain words**: The paper studies simple chaotic-style systems on an interval where a point is "sticky," so the system spends very long stretches near it. For such systems, the authors look at two probabilistic limit results that were previously derived from Darling-Kac theorems. They reprove both results by a different route, using generating functions and perturbation theory of operators, rather than relying on those theorems.
- **Why it matters**: The text presents this as an alternative proof method, not a new result, so its main value is in offering a different path to known conclusions. It may matter for researchers who want tools that do not depend on Darling-Kac theorems, but the text does not say more about wider applications.
- **Background needed**: - Dynamical system: a rule that repeatedly maps points of a space (here an interval) to new points.
- Indifferent (neutral) fixed point: a point the map leaves nearly in place, so orbits linger near it.
- Infinite ergodic theory: the study of such systems where the usual invariant measure has infinite total mass, so time averages behave unusually.
- Darling-Kac theorem: a limit theorem describing how occupation times behave in these infinite-measure settings, typically giving Mittag-Leffler limits.
- Mittag-Leffler law: a probability distribution generalizing the exponential, arising as a limit for such waiting-time-like quantities.
- Shannon-McMillan-Breiman ratio: a measure of how information content of long symbol sequences relates to the entropy of the system.
- Transfer (Perron-Frobenius) operator: an operator describing how densities evolve under the map; the secant version is a variant tailored to this setting.
- Generating function and perturbation theory: standard tools for extracting asymptotics from operator families. · level: research-level

<details><summary>Original abstract</summary>

The paper studies dynamical systems of the interval with an indifferent fixed point of regularly varying type. Such systems appear in a natural way in Infinite Ergodic Theory as simple instances of systems where Darling-Kac theorems apply. Then, two important probabilistic results -- the convergence in law of the normalized information function towards a Mittag-Leffler law and the convergence in probability of the Shannon-McMillan-Breiman ratio towards the entropy -- are obtained as applications of Darling-Kac theorems. We exhibit an alternative proof for these results without the help of Darling-Kac theorems, via generating functions, functional analysis and perturbation theory of operators. We use as a key tool a generating function that is expressed in terms of the secant transfer operator associated with the dynamical system.

</details>

### [Stability of non-autonomous linear systems with restricted connectivity](https://arxiv.org/abs/2612.14074)
*Mohamed-Ali Belabbas, Vladyslav Bivziuk, Daniel Liberzon et al.* · `math.DS` · arXiv:2612.14074v1 · relevance 0.18

- **In one sentence**: The paper gives necessary and sufficient conditions for asymptotic stability of discrete and continuous non-autonomous linear systems whose variable couplings are restricted by a connectivity graph.
- **In plain words**: The paper studies systems whose parts change over time and influence each other only through certain permitted links, such as in control or communication networks. It asks when such a system is guaranteed to settle back to rest after being disturbed. The authors state they found a complete set of conditions that decide, in either the discrete-time or continuous-time setting, whether this settling is possible or not.
- **Why it matters**: Networks where only some components can talk to each other are common in engineering, so knowing exactly when they stay stable is useful for design. The abstract does not say how the conditions are applied in practice, so their reach beyond the theory is unclear from the text given.
- **Background needed**: - Linear dynamical system: a set of variables that evolve over time by a linear rule, so each new state is a weighted combination of the old ones.
- Non-autonomous: the rules change with time rather than staying fixed.
- Asymptotic stability: after a disturbance, the system returns to zero over time.
- Connectivity graph: a diagram of nodes (variables) and lines (allowed interactions); missing lines mean forbidden couplings.
- Discrete vs continuous time: updates at steps versus smooth flow.
- Necessary and sufficient conditions: a test that is both required and enough for stability. · level: research-level

<details><summary>Original abstract</summary>

Discrete and continuous non-autonomous linear dynamical systems are studied. The coupling between the variables is formulated according to a connectivity graph which models the systems arising in control and communication problems where only certain interactions within the system are permitted. The full set of necessary and sufficient conditions is obtained for the possibility or the lack thereof of asymptotic stability.

</details>

## Combinatorics

### [Long Cycles in Random Subgraphs under an Average Degree Condition](https://arxiv.org/abs/2612.14648)
*Xinmin Hou, Zhi Yin* · `math.CO` · arXiv:2612.14648v1 · relevance 0.12

- **In one sentence**: The paper proves a conjecture of Krivelevich and Samotij: in a random edge-subgraph of any n-vertex graph with average degree d at least a constant, once the retention probability exceeds (1+ε)/d, the subgraph contains a cycle of length at least γd with probability at least 1 − 2e^(−an).
- **In plain words**: The paper studies what happens when you keep each connection in a network independently with some probability p. It shows that if the network is well connected on average and p is above a threshold of roughly 1/d (d being the average number of connections per point), the thinned network almost surely contains a long loop, of length proportional to d. The result holds for arbitrary networks, including ones where some points have many connections and others have none.
- **Why it matters**: It settles a conjecture of Krivelevich and Samotij and extends a known fact about classical random graphs to general host graphs, so it matters mainly to specialists in random graphs. The text does not claim applications beyond this setting.
- **Background needed**: - Random graph: a graph where each edge is kept independently with probability p.
- Average degree: the average number of edges touching a vertex.
- Supercritical threshold: a p-value above which a giant connected cluster and long cycles appear; here about (1+ε)/d.
- Cycle: a closed loop of connections passing through distinct points.
- Excess: edges beyond a spanning tree in a component; used as a tool to find long cycles.
- Depth-first search: a standard systematic way of exploring a graph.
- Multitype Poisson branching process: a probabilistic model of growing clusters, used in the appendix. · level: research-level

<details><summary>Original abstract</summary>

We prove a conjecture of Krivelevich and Samotij on long cycles in random subgraphs of graphs of large average degree. For every $\varepsilon>0$, there are constants $d_0,\gamma,a>0$ with the following property. Let $G$ be an $n$-vertex finite simple graph of average degree $d\ge d_0$, and let $G_p$ be the subgraph of $G$ obtained by retaining each edge independently with probability $p$. If $p\in[(1+\varepsilon)/d,1]$, then $$ \mathbb{P}\bigl(G_p\text{ contains a cycle of length at least }\gamma d\bigr) \ge 1-2e^{-an}. $$ This extends the classical supercritical long-cycle phenomenon in the Erd\H{o}s--R\'enyi random graph to arbitrary host graphs under an average-degree assumption, even when the degrees vary widely and many vertices are isolated. We split high-degree vertices to bound the maximum degree at the cost of a small loss in average degree. In the resulting graph, repeated truncated searches turn a local search estimate into a linear lower bound on the expected number of vertices in large components. The method of Krivelevich and Samotij then yields a long cycle via the total excess and depth-first search. The appendix gives an alternative proof of the excess bound using multitype Poisson branching processes and obtains an explicit lower bound on the expected total excess.

</details>

### [$h^*$-polynomial of graphical zonotope](https://arxiv.org/abs/2612.14165)
*Xinru Jiang, Yangbiao Zhou* · `math.CO` · arXiv:2612.14165v1 · relevance 0.11

- **In one sentence**: The paper gives a graph-theoretic description of the h*-polynomial of graphical zonotopes, builds a regular unimodular triangulation of them, proves the Integer Decomposition Property, deduces unimodality of the h*-polynomial, and characterizes which graphs give palindromic h*-polynomials.
- **In plain words**: The paper studies a family of geometric shapes (called graphical zonotopes) that are built from a network of points and connections, as described by graph theory. It counts the lattice points inside these shapes, using a polynomial that encodes that count, and describes that polynomial in terms of the underlying graph. The authors also cut the shapes into simple pieces in a controlled way and use this to establish several structural properties of the polynomial.
- **Why it matters**: Ehrhart and h*-polynomials link counting lattice points in shapes to their algebraic structure, so results about when these polynomials are symmetric (palindromic) or unimodal (rising then falling) are of interest in combinatorics. The text does not indicate applications beyond this area, so broader significance is unclear from the text alone.
- **Background needed**: - Zonotope: a convex shape formed as the Minkowski sum of line segments; graphical zonotopes come from the edges of a graph.
- Ehrhart polynomial: a polynomial that counts the integer lattice points in a scaled copy of a shape.
- h*-polynomial: the numerator of the generating function of the Ehrhart polynomial; its coefficients carry the counting information in a more refined form.
- Triangulation: cutting a shape into simplices (triangle-like pieces) that fit together without overlap; "regular" and "unimodular" are technical conditions on how these pieces sit in the lattice.
- Integer Decomposition Property: every lattice point multiple of the shape can be written as a sum of lattice points from the shape.
- Unimodality and palindromicity: properties of the sequence of coefficients (rising then falling; reading the same forwards and backwards).
- Stanley's 1990 result: a foundational theorem on Ehrhart polynomials of zonotopes, cited as background. · level: research-level

<details><summary>Original abstract</summary>

We study the Ehrhart polynomial of graphical zonotopes, which are classical polytopes whose rich structures establish a connection between graph theory and polyhedral geometry. The $h^*$-polynomial is the numerator of the generating function associated with the Ehrhart polynomial. Stanley \cite{stanley1990} established a remarkable result concerning the Ehrhart polynomials of general zonotopes. In this paper, we provide a graph-theoretic description of the $h^*$-polynomial of graphical zonotopes and construct a triangulation of their structure. We show that this triangulation is regular and unimodular, and prove that graphical zonotopes possess the Integer Decomposition Property. Consequently, we obtain the unimodality of their $h^*$-polynomials. Moreover, we characterize the graphs for which the $h^*$-polynomial of the corresponding graphical zonotope is palindromic.

</details>

## Numerical analysis

### [Geometric Surface Finite Elements](https://arxiv.org/abs/2612.15052)
*Valentin Vincent Neumann, Hanne Hardering, Simon Praetorius* · `math.NA` · arXiv:2612.15052v1 · relevance 0.17

- **In one sentence**: The paper builds finite element approximations for energy minimizers of maps from curved surfaces into Riemannian manifolds, combining piecewise-polynomial surface approximation with geometric finite elements that keep values exactly on the target manifold, and proves a priori error estimates under ellipticity along geodesic homotopies.
- **In plain words**: The paper looks at how to compute the most "relaxed" configuration of a map defined on a curved surface, where each point's value must stay on a constrained target shape such as a sphere. Previous methods either approximated the domain curve but let values drift off the target, or handled the constraint exactly but only on flat domains. The authors combine both, so the computed map stays on the target everywhere and the curved domain is approximated by piecewise polynomials, and they prove how the error shrinks as the mesh is refined.
- **Why it matters**: Problems like harmonic maps and orientation fields on surfaces appear in materials science, liquid crystals and computer graphics, so having error guarantees for exactly constrained approximations is useful. The numerical experiments for harmonic maps into the sphere support the predicted rates, and they also show that a low-degree surface approximation can cap the overall accuracy. How far the results extend beyond the harmonic energy and the stated curvature condition on the target is not addressed in the text.
- **Background needed**: - Finite element method: approximating a continuous problem by piecewise polynomial functions on a mesh of small cells.
- Hypersurface: a curved surface (or higher-dimensional analogue) embedded in a larger space.
- Riemannian manifold: a curved space with a notion of distance and angle, used here as the set of allowed values.
- Harmonic map: a map between curved spaces that minimizes Dirichlet energy, a measure of how much it stretches.
- Geodesic: the shortest path between two points on a curved space; geodesic homotopies are continuous deformations along such paths.
- A priori error estimate: a bound on approximation error derived before computing, showing how it decreases with mesh size and polynomial degree.
- Strang lemma: a classic tool that splits the approximation error into a part from the method and a part from consistency.
- Sobolev norms H^1 and L^2: measures of the size of a function and its gradient, respectively. · level: research-level

<details><summary>Original abstract</summary>

We study finite element approximations of energy minimization problems for maps from a curved hypersurface with boundary into a Riemannian manifold, with harmonic maps and orientation fields on surfaces as typical examples. Such problems involve two geometries: that of the curved domain and that of the target. Surface finite elements account for the former, but they approximate functions with values in linear spaces. On surfaces, the manifold constraint is therefore usually enforced only at the Lagrange nodes or relaxed by penalization. Geometric finite elements satisfy the constraint exactly, but their error analysis has so far been restricted to flat domains. We combine the two, approximating the domain by a piecewise polynomial surface and the map values by geometric finite elements. The discrete maps thus take values in the target manifold at every point, while the energy is evaluated on the approximate surface. A nonlinear Strang lemma separates the geometric consistency error caused by the surface approximation from the error of approximating manifold-valued maps. For local minimizers of energies that are elliptic along geodesic homotopies, we prove a priori error estimates of order $\min\{k_u,k_g\}$ in $H^1$ and, given adjoint regularity, $\min\{k_u+1,k_g+1\}$ in $L^2$, where $k_u$ and $k_g$ denote the polynomial degrees of the geometric finite elements and of the surface approximation, respectively. We verify these assumptions for the harmonic energy under a curvature condition on the target. Numerical experiments for harmonic maps from graph surfaces into the sphere confirm these rates and show that a surface approximation of lower degree than the geometric finite elements limits the convergence.

</details>

### [Performance Evaluation of Multiple-Precision Floating-Point Basic Linear Algebra Computations Optimized for Arm CPUs](https://arxiv.org/abs/2612.13748)
*Tomonori Kouya* · `cs.PF` · arXiv:2612.13748v1 · relevance 0.15

- **In one sentence**: The paper benchmarks SIMD-vectorized, branch-free multiple-precision (binary32/binary64 multi-component) basic linear algebra routines on three Arm CPUs and x86 CPUs, and applies them to LU decomposition and triangular solves.
- **In plain words**: Computers normally store numbers with a fixed amount of precision, and some scientific work needs far more digits than that. This paper looks at how to make those extra-precise calculations run faster on Arm processors, the kind found in phones and laptops, by using the chips' built-in parallel arithmetic units. The authors tested three Arm CPUs against x86 chips and used the speed-ups in a common method for solving systems of equations.
- **Why it matters**: Extra-precision linear algebra matters for numerical work where ordinary floating-point rounding errors build up, and Arm chips are increasingly used beyond phones, so tuning for them is practically relevant. The reported gains (up to 18.0x for LU decomposition and 11.1x for forward/backward substitution on three Arm CPUs) come from the paper's own benchmarks, so their generality to other workloads is not established by the text.
- **Background needed**: - Floating-point number: a way computers store decimals with limited precision; rounding errors accumulate in long calculations.
- Multiple-precision arithmetic: representing a number as several floating-point pieces to get more effective digits.
- SIMD (single instruction, multiple data): one instruction operates on several numbers at once; Arm Neon and SVE2 are Arm's versions.
- Branch-free code: code without data-dependent if/else jumps, which lets it be vectorized fully.
- Fused multiply-add (FMA): a single operation computing a*b+c with one rounding step.
- Basic linear algebra: core operations on vectors and matrices, such as dot products and matrix products.
- LU decomposition and forward/backward substitution: standard steps for solving a system of linear equations Ax = b. · level: research-level

<details><summary>Original abstract</summary>

Efficient computation on modern hardware, including CPUs and GPUs, requires effective use of parallel features such as SIMD instructions and multiple cores. On Arm CPUs, Arm Neon and SVE2 can be used to accelerate basic linear algebra computations. This paper demonstrates how IEEE binary32- and binary64-based multi-component-type multiple-precision arithmetic can be accelerated with Arm SIMD instructions through benchmark tests on three Arm CPUs -- Cortex-X925, Snapdragon X Plus (Oryon), and Cortex-A76 -- and compares the results with those obtained on x86 CPUs. The branch-free extended-precision algorithms of Zhang and Aiken are key to enabling fully vectorized implementations, because they contain no data-dependent conditional branches. Two of the three machines do not support SVE, and on the third the SVE vector length is equal to Neon's $128$ bits, suggesting that Neon is the more practical SIMD target. We also show that the benefit of switching to a fused multiply-add depends on architectural factors beyond SIMD width alone. As one application, we demonstrate that the optimized basic linear algebra computations accelerate a direct solver: LU decomposition and forward/backward substitution are accelerated by up to $18.0$ and 11.1 times, respectively, on three Arm CPUs while preserving the order of the numerical error.

</details>

## Logic and foundations

### [Local Stability in Infinitary Real-Valued Logic](https://arxiv.org/abs/2612.14132)
*Jos\'e Iovino, Franklin D. Tall* · `math.LO` · arXiv:2612.14132v1 · relevance 0.10

- **In one sentence**: The paper extends local stability (a dividing line in model theory) to infinitary real-valued logic, giving equivalent characterizations via the order property, separately continuous extensions, and definability of realized types, and showing that stable formulas can have realized-type spaces that are analytic and even non-Borel.
- **In plain words**: This is a mathematical logic paper about a way of sorting formulas into "tame" (stable) and "wild" ones, in a setting where statements can take graded truth values between 0 and 1 and can combine countably many conditions. The authors give a precise definition of stability in this setting and prove that it is equivalent to several other natural conditions. They also show that, even for tame formulas, the collection of possible "types" (descriptions of points in a model) can be quite irregular, including sets that are not Borel.
- **Why it matters**: The result clarifies which formulas behave well in an infinitary, real-valued version of model theory, and it shows that stability alone does not force regularity of the spaces involved. Its broader connections are not spelled out in the text, so the wider significance is uncertain from this abstract alone.
- **Background needed**: - Model theory: the study of mathematical structures through the formulas that hold in them.
- Real-valued logic: formulas take values in a range such as [0,1] rather than just true or false.
- Infinitary logic: formulas may combine countably many conditions at once.
- Types: descriptions of points (or tuples) in a model, and the limits of such descriptions.
- Stability and the order property: a dividing line between tame and wild behaviour of formulas, usually defined through patterns in the values a formula takes.
- Separately continuous extension: a function continuous in each argument separately, not necessarily jointly.
- Borel and analytic sets: classes of sets in descriptive set theory; non-Borel sets are more irregular than Borel ones. · level: research-level

<details><summary>Original abstract</summary>

We extend the theory of local stability to infinitary real-valued logic, Keisler's real-valued model theory with countable joins, where some limits of types go unrealized. Over a countable model and for a countable fragment of the logic, we call a formula stable when iterated limits of its values commute along realized limits of types, and prove stability equivalent to the absence of the order property with realized limits, to the existence of a unique separately continuous extension to the realized types, and to the definability of every realized type by a formula of the logic that is continuous on the realized types and compatible with their limits. The definitions are explicit and canonical: the upper limit of the instances along any approximating sequence from the model, with no separability hypothesis for the uniform metric, even when a stable formula has continuum many uniformly separated realized types. The key idea is a double limit criterion along arbitrary prescribed sets of limits, in which a failure of exchange produces an instance of the order property converging to the two prescribed limits at which exchange fails. For relational vocabularies the spaces of realized types are analytic, and even under stability no further regularity holds: every analytic set of binary sequences containing those with finitely many ones is the space of realized types of a stable formula, non-Borel sets included. A characterization of stability by free approximations, inspired by Harnik and Harrington, recovers the canonical value of a pair of realized types even when no joint realization takes that value.

</details>

### [Shelah's bounds at $\aleph_\omega$](https://arxiv.org/abs/2612.14263)
*Mohammad Golshani* · `math.LO` · arXiv:2612.14263v1 · relevance 0.08

- **In one sentence**: Gives self-contained proofs of Shelah's two upper bounds on the cardinal ℵ_ω^{ℵ_0} under the assumption 2^{ℵ_0} < ℵ_ω, avoiding general pcf theory by working directly with cofinalities of point-wise ordered products of regular cardinals, and re-deriving the key steps via generic ultrapowers.
- **In plain words**: This paper is about the size of a very large infinity, ℵ_ω raised to the power ℵ_0, in set theory. Shelah proved two upper limits on how large this number can be, and the author re-proves them in a self-contained way. The proofs use a more elementary route than the usual machinery (pcf theory), plus an alternative argument based on forcing, a technique for building models of set theory.
- **Why it matters**: Shelah's bounds on singular cardinal powers are a central result in modern set theory, so having a self-contained treatment makes them easier to check and teach. The text does not claim new results beyond these bounds; it also notes the power is a successor cardinal, which is a structural fact about it.
- **Background needed**: - Cardinals and infinite cardinal arithmetic: ℵ_0, ℵ_ω, and powers of infinite sets.
- Singular vs. regular cardinals: a singular cardinal like ℵ_ω is a limit of smaller cardinals with a shorter cofinal sequence.
- Successor cardinal: the next cardinal after some infinite cardinal.
- Cofinality: the smallest size of a set cofinal (unbounded) in an ordered set.
- Point-wise ordering of products: functions ordered by comparing values coordinate by coordinate.
- pcf theory (possible cofinalities): Shelah's theory of cofinalities of products, which this paper deliberately avoids.
- Forcing and generic ultrapowers: techniques for extending models of set theory and analyzing them. · level: research-level

<details><summary>Original abstract</summary>

Assume $2^{\aleph_0}<\aleph_\omega$. We give self-contained proofs of Shelah's two bounds on $\aleph_\omega^{\aleph_0}$, namely $ \aleph_\omega^{\aleph_0}<\min\{\aleph_{(2^{\aleph_0})^+},\aleph_{\omega_4}\}.$ We also show that $\aleph_\omega^{\aleph_0}$ is a successor cardinal. Instead of appealing to the theorems of pcf theory, we work with the cofinalities of products of regular cardinals ordered point-wise. We also give alternative forcing arguments for the main combinatorial steps, using generic ultrapowers.

</details>

## Mathematical physics

### [Statistical Mechanics of One-Dimensional Long Range Quantum Systems: Complex Time Evolution and Transfer Operators](https://arxiv.org/abs/2612.13803)
*Matteo Scandi, \'Alvaro M. Alhambra* · `quant-ph` · arXiv:2612.13803v1 · relevance 0.10

- **In one sentence**: The paper studies complex-time evolution and the analyticity of the free energy density for one-dimensional long-range quantum spin systems, proving absence of thermal phase transitions for translation-invariant Hamiltonians with interactions decaying faster than 1/r^α with α>2, using a quantum belief propagation modification of the transfer operator.
- **In plain words**: The paper concerns chains of quantum particles where each one interacts with others far away, not just with its neighbours. The authors ask whether such systems can undergo sudden changes in behaviour when heated or cooled, such as melting or magnetising, which is known as a thermal phase transition. They report that a standard mathematical tool breaks down for these long-range systems, so they build a modified version and show that, for interactions decaying at least as fast as 1/r^α with α>2, no such transition occurs at any temperature.</plain>
<parameter name="why">Whether long-range interactions can produce phase transitions in one dimension is a question of basic theoretical interest for quantum many-body physics. The text also reports improved bounds on how correlations decay, but it does not say how these results compare with experiments or other applications, so the wider relevance is uncertain.</why>
<parameter name="background">- A quantum spin chain is a line of tiny quantum magnets; long-range means distant pairs interact noticeably.
- A thermal phase transition is an abrupt change in a material's state (like water freezing) as temperature changes.
- The free energy density summarises a system's thermodynamics per unit length; its analyticity (smoothness in a precise mathematical sense) signals the absence of sudden transitions.
- Complex time evolution means running the system's dynamics with imaginary time-like parameters; it is a tool for proving analyticity.
- Lieb–Robinson bounds limit how fast information can spread in a quantum lattice system.
- The transfer operator is a mathematical object used to compute partition functions; quantum belief propagation is a related operator from quantum information.
- Decay of correlations describes how the influence between distant parts of a system weakens with distance.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The focus of this work is twofold: first, we characterize the behavior of complex time evolution for long range models in one dimension; second, we study the analyticity of the free energy density for translational invariant Hamiltonians. We show that complex time evolution is entire in the thermodynamic limit for exponentially decaying interactions, but that it develops a finite time singularity for any quasi--exponential potential. This raises the question of whether thermal phase transitions can appear for long range systems, as the standard method to study one-dimensional quantum spin chains hinges on the analyticity of the complex time evolution. This is shown to not be the case: we prove the absence of phase transitions at all temperatures for any translationally invariant Hamiltonian with bound energy across surfaces (i.e., with interactions decaying at least as $O(1/r^\alpha)$ with $\alpha>2$). To circumvent the limitation of previous methods, we introduce a modification of the transfer operator based on the quantum belief propagation operator, whose analyticity only relies on the existence of Lieb--Robinson bounds. In doing so, we also provide estimates for the decay of correlations that improve on previous results from the literature. Put together, the results complete the characterization of thermal properties of one--dimensional systems, and raise the question of whether the divergence of the complex time evolution has any concrete physical consequences.

</details>

### [WKB approximation of the fourth order Schr\"odinger equation in the oscillatory regime](https://arxiv.org/abs/2612.15359)
*Giulia Elena Aliffi, Giovanni Nastasi* · `math-ph` · arXiv:2612.15359v1 · relevance 0.08

- **In one sentence**: The paper adapts a WKB-based numerical scheme (previously built for the standard Schrödinger equation) to a fourth-order Schrödinger equation for oscillatory solutions, proving well-posedness, ε-uniform stability, and second-order nodal convergence for fixed ε in the initial-value setting, and comparing it against a classical finite-difference method.
- **In plain words**: The paper concerns a modified version of the Schrödinger equation, a standard model of quantum waves, that is used to describe how electrons move through semiconductor devices such as resonant tunneling diodes when electric fields are very strong. Solutions of this equation oscillate rapidly, so they are hard to compute accurately. The authors adapt an existing approximation technique (WKB, which tracks the wave's amplitude and phase) to this fourth-order version, prove mathematical guarantees for it, and compare its accuracy and cost with a standard grid-based method.
- **Why it matters**: Fast, reliable numerical methods for rapidly oscillating waves matter for simulating nanoscale electronic devices under high fields, where the usual model is no longer valid. The text supports the claim of proven convergence and a comparison with finite differences, but it does not report the size of the efficiency gains, so the practical benefit is not established from the abstract alone.
- **Background needed**: - Schrödinger equation: the basic equation describing quantum wave behaviour; here a fourth-order variant with more derivative terms.
- Semiconductor transport: how electrons flow in materials like those in transistors and diodes; the standard model assumes a simple parabolic energy-momentum relation, which fails at high fields.
- Resonant tunneling diode (RTD): a nanoscale device in which electrons tunnel quantum-mechanically through barriers.
- WKB approximation: a method that writes a rapidly oscillating wave in terms of a slowly varying amplitude and a phase, useful when wavelengths are short.
- Well-posedness: the problem has a unique solution that depends continuously on the initial data.
- ε-uniform stability: stability bounds that hold regardless of the small parameter ε (a scaling of the wave's wavelength).
- Second-order convergence: the error shrinks roughly with the square of the grid spacing.
- Finite-difference method: a standard approach that approximates derivatives on a grid of points. · level: research-level

<details><summary>Original abstract</summary>

The fourth-order Schrodinger equation (SE4) has recently been introduced in G.E. Aliffi, G. Nastasi, V. Romano, Z. Angew. Math. Phys., 76:155 (2025), to describe carrier transport in semiconductor devices, such as resonant tunneling diodes (RTDs), under high electric fields, where the parabolic band approximation is no longer valid. As in the standard Schrodinger equation, solutions of the SE4 are highly oscillatory, requiring specific numerical techniques for their efficient resolution. In this paper, we adapt a Wentzel-Kramers-Brillouin (WKB)-based numerical method, originally developed for the standard Schrodinger equation in A. Arnold, N. Ben Abdallah, C. Negulescu, SIAM Journal on Numerical Analysis, 49(4) (2011), to the fourth-order setting. For the initial-value formulation, we prove well-posedness, epsilon-uniform stability, and second-order nodal convergence for fixed epsilon, under the stated assumptions. The efficiency of the proposed approach is then assessed through a comparison with a classical finite-difference method, with particular emphasis on accuracy and computational cost.

</details>

## Optimization and control

### [A proximal gradient algorithm for entropy-regularized stochastic control: a convergence rate analysis](https://arxiv.org/abs/2612.14350)
*Winston Yu, Qiang Du, Wenpin Tang* · `math.OC` · arXiv:2612.14350v1 · relevance 0.18

- **In one sentence**: The paper proves convergence rates for a proximal gradient method applied to entropy-regularized stochastic control problems with arbitrary state dimension and control-dependent diffusion, under smallness and discounting conditions.
- **In plain words**: This paper studies how to find a good strategy for steering a randomly evolving system over time, where the strategy is chosen step by step and a small amount of randomness is deliberately added to the choices. The authors use an iterative improvement scheme and show that, under stated conditions, its guesses approach the best strategy quickly: faster than any polynomial rate in general, and exponentially fast in the finite-horizon case under a mild regularity assumption. They also run one numerical experiment, which suggests the conditions they need may be stronger than necessary.
- **Why it matters**: Reinforcement-learning-style methods for control often lack proven speed guarantees, so rate results like these add theoretical grounding. The text does not show how far the results extend beyond the stated assumptions, so the practical reach is uncertain.
- **Background needed**: - Stochastic control: choosing a decision rule (policy) over time for a system subject to random noise.
- Entropy regularization: adding a penalty for overly deterministic policies, which encourages exploration and makes the problem smoother.
- Proximal gradient method: an iterative update that moves toward better policies while staying close to the previous one.
- Convergence rate: how quickly the iterates approach the optimum; "superpolynomial" is faster than any fixed power of the iteration count, and "exponential" is faster still.
- Diffusion coefficient: the factor setting how strongly random noise affects the system's movement.
- Discount factor: how much future rewards are weighted relative to present ones. · level: research-level

<details><summary>Original abstract</summary>

We propose a proximal gradient method for solving entropy-regularized stochastic control problems, in which the state space has arbitrary dimension and the control may enter the diffusion coefficient nonlinearly. Under a smallness condition on the effect of the control on the diffusion coefficient, on the terminal reward in the finite-horizon case, and for a sufficiently large discount factor, we show that the iterates of the proximal method converge at a superpolynomial rate to the optimal policy. In the finite-horizon case, under a mild assumption on the regularity of the density of the initial condition, we show that the rate of convergence is exponential. Our assumptions concern only the model data, the initial policy, and the step sizes. Finally, we present a numerical experiment that suggests that our assumptions may be stronger than necessary.

</details>

### [Lipschitz continuous near-optimal Markov policies in risk-averse stochastic control](https://arxiv.org/abs/2612.14620)
*Jules Berry (L2S), Riccardo Bonalli (L2S), Laurent Pfeiffer (DISCO)* · `math.OC` · arXiv:2612.14620v1 · relevance 0.16

- **In one sentence**: For risk-averse stochastic control with a law-invariant coherent risk measure on the state cost and an expected control-effort penalty, the paper shows that for any ε > 0 there is an O(ε)-optimal Markov feedback that is Lipschitz in the state and accumulated cost and 1/2-Hölder in time, given as the gradient of a classical solution to a degenerate HJB equation.
- **In plain words**: This paper studies how to steer a system over time when the cost is judged with a cautious, worst-case-leaning measure of risk rather than a simple average. The authors show that a near-best control rule exists that changes smoothly with the current situation and with the cost already accumulated, and that it is also the exact best rule for a smoothed version of the risk measure. The smoothness is quantified, with constants that grow as the allowed suboptimality shrinks.
- **Why it matters**: Knowing that good controls are smooth functions of the state makes them easier to compute, analyse, and implement reliably. The text does not indicate specific applications, so the practical reach is unclear from the abstract alone.
- **Background needed**: - Stochastic optimal control: choosing actions over time under randomness to minimise a cost.
- Coherent risk measure: a way of valuing uncertain losses that emphasises bad outcomes, with formal consistency properties.
- Law-invariant: the risk depends only on the distribution of the outcome, not on how it is labelled.
- Time inconsistency: an optimal plan made at one time may stop being optimal later, because risk is not evaluated additively over time.
- Markov feedback: a rule that depends only on the current state and accumulated cost, not the full history.
- Lipschitz and Hölder continuity: mathematical measures of how smooth a function is in its inputs.
- Hamilton-Jacobi-Bellman (HJB) equation: a partial differential equation whose solution gives the value of the control problem; "degenerate" means it lacks diffusion in some directions.
- Moreau envelope: a smoothed approximation of a function. · level: research-level

<details><summary>Original abstract</summary>

We study risk-averse stochastic optimal control problems in which the state cost is evaluated through a law-invariant coherent risk measure $\rho$ and the control effort in expectation. Optimal relaxed controls of such time-inconsistent problems can be chosen Markov in the state and the accumulated running cost, but their regularity is unknown. We show that, for every $\epsilon$ > 0, there exists a feedback which is Lipschitz continuous in the state and the accumulated cost, 1/2-H{\"o}lder continuous in time, with constants of order O(1/$\epsilon$), and which is also O($\epsilon$)-optimal. Importantly, this feedback is optimal for the problem in which $\rho$ is replaced by its Moreau envelope, and it is given by the gradient of a classical solution to a degenerate Hamilton-Jacobi-Bellman equation.

</details>

## Statistics theory

### [Adaptive Bayesian Learning of Linear Operators](https://arxiv.org/abs/2612.14302)
*Jiaheng Chen, Wenwen Li, Daniel Sanz-Alonso* · `math.ST` · arXiv:2612.14302v1 · relevance 0.17

- **In one sentence**: The paper derives Bayesian posterior contraction rates for learning bounded linear operators between Sobolev spaces, first under a Gaussian prior and then under a multiscale hierarchical prior that adapts to unknown regularity and attains the minimax rate.
- **In plain words**: The paper studies how to learn a rule that maps one kind of smooth function to another (a "linear operator") from data, using Bayesian methods that start with a guess about the answer and update it as data arrive. The authors show how quickly the learned rule gets close to the truth when the guess is smooth to a different degree than the truth. They then build a layered prior that works out the smoothness level on its own and reaches the best achievable accuracy.
- **Why it matters**: Operator learning is an active area in scientific machine learning, and the paper ties it to established theory from Bayesian nonparametric regression. The text itself does not discuss applications or practical performance, so its practical reach beyond theory is unclear from this summary alone.
- **Background needed**: - Linear operator: a rule that takes a function and returns another function, in a linear way (e.g., differentiation or integration).
- Sobolev space: a family of function spaces where "regularity" (how smooth a function is, measured by derivatives) is quantified.
- Bayesian prior and posterior: a prior is the belief before seeing data; the posterior is the updated belief after data.
- Posterior contraction rate: how fast the posterior concentrates around the true answer as data grow.
- Minimax rate: the best error rate any estimator can guarantee in the worst case over a class of problems.
- Adaptivity: a method that automatically performs well without knowing the unknown smoothness parameter in advance.
- Nonparametric regression: estimating an unknown function from noisy samples without assuming a fixed parametric form. · level: research-level

<details><summary>Original abstract</summary>

This paper studies the learning of bounded linear operators between Sobolev spaces from a Bayesian perspective. We first establish posterior contraction rates under a natural Gaussian prior on operators, quantifying the effect of prior--truth regularity mismatch. We then construct a multiscale hierarchical prior whose posterior adapts to unknown regularity parameters and contracts at the minimax rate. These rates are two-sided analogues of those in nonparametric regression, and our results therefore contribute to bringing together operator learning and Bayesian nonparametrics.

</details>

### [Sanity in Gaussianity: Theoretical minimum for Gaussian process modeling](https://arxiv.org/abs/2612.14140)
*Mengwu Guo* · `math.ST` · arXiv:2612.14140v1 · relevance 0.08

- **In one sentence**: A set of lecture-style notes that connects Bayesian, variational, reproducing kernel Hilbert space, and approximation-theory views of Gaussian process modeling, including weight-space versus function-space equivalence and the link between posterior uncertainty and interpolation error.
- **In plain words**: This is a set of concise study notes about the mathematical foundations of Gaussian process models, a common tool for making predictions from data while stating how uncertain those predictions are. The notes explain how several different ways of describing these models relate to one another. The text summarizes the material as a coherent overview; it does not report new experiments or results.
- **Why it matters**: It is useful as a unified reference for readers who know the practical use of Gaussian processes but want the underlying theory. The text does not claim new findings, and its broader impact beyond teaching and consolidation is not stated.
- **Background needed**: - Gaussian process: a way of defining a random function so that any finite set of its values follows a normal (bell-curve) distribution.
- Bayesian inference: updating beliefs about unknown quantities using observed data.
- Kernel: a function measuring similarity between inputs, which shapes the predictions.
- Reproducing kernel Hilbert space: a space of functions whose geometry is controlled by the kernel.
- Variational formulation: describing a solution as the minimizer of some objective.
- Interpolation error: how far a predicted function can be from the true one at points between observations. · level: research-level

<details><summary>Original abstract</summary>

These notes provide a concise treatment of the mathematical foundations of Gaussian process modeling, with an emphasis on the connections between Bayesian inference, variational formulations, reproducing kernel Hilbert spaces, and approximation theory. Particular attention is devoted to the equivalence of weight-space and function-space formulations, the variational characterization of kernel-based predictors, and the relationship between posterior uncertainty and deterministic interpolation error estimates. The aim is to facilitate a coherent mathematical understanding of Gaussian process modeling.

</details>

## Statistical methods and applications

### [Weighted Composite Endpoint (WCE) Approach for Time-to-Event Hierarchical Endpoints in the Presence of non-Informative Censoring](https://arxiv.org/abs/2612.13962)
*Caroline Falvey, Huiman Barnhart, Sarah Rathwell et al.* · `stat.ME` · arXiv:2612.13962v1 · relevance 0.18

- **In one sentence**: The paper proposes a theoretical event-weighted survival basis for the weighted composite endpoint (WCE) for time-to-event hierarchical endpoints and extends its estimation to handle non-informative censoring.
- **In plain words**: In many clinical trials, patients can experience several different bad outcomes, such as hospital visits, complications, or death, and researchers want one combined measure of treatment benefit. This paper refines a method that combines these outcomes using importance weights and plots them like survival curves. The authors give it a formal mathematical foundation and extend it so it still works when some patients leave the study before their follow-up ends.
- **Why it matters**: Trials often need a single summary of several outcomes, and this work aims to make an existing, visually intuitive approach theoretically grounded and usable with incomplete follow-up. The text reports simulation studies and a clinical trial illustration, but it does not give the specific performance results, so its practical advantage cannot be judged from this text alone.
- **Background needed**: - Composite endpoint: one outcome that combines several events (e.g., death or hospitalization) into a single measure.
- Hierarchical endpoint: events are ranked by importance, and a more important event counts more than less important ones.
- Win statistics: a family of methods that compare patients pairwise on ranked outcomes; the text notes they may not use every event's timing.
- Time-to-event / survival analysis: studies the time until an event occurs, often displayed as Kaplan-Meier curves.
- Censoring: when a patient's follow-up ends before their event is observed; "non-informative" means dropout is assumed unrelated to the outcome.
- Simulation study: computer experiments with artificial data used to test how well a method performs. · level: research-level

<details><summary>Original abstract</summary>

The use of composite endpoints to estimate treatment efficacy in clinical trials is common, as it provides a way to capture the overall treatment effect across multiple relevant clinical outcomes. Approaches based on ordinal rank endpoints, such as win statistics, do not always utilize all events occurring in a patient's clinical course, nor account for relative magnitude of the importance between these endpoints. In contrast, the weighted composite endpoint (WCE) for time-to-event endpoints incorporates all event timings and relative magnitude on the importance between these events via weights within a weighted-survival framework. While the existing WCE approach is visually appealing as it resembles Kaplan-Meier curves, it is empirically based without underlying theoretical model and its estimation requires all subjects to have complete follow-up. We propose a theoretical event-weighted survival as the base for the WCE approach and extend current WCE estimation approach to incorporate censoring, broadening the applicability and interpretability of the WCE. In-depth simulation studies were conducted to evaluate the performance of the proposed approach, and clinical trial data was used for illustration.

</details>

### [Identifying Time Series with Common Transition Probability Matrices and Similar Regime Inferences in Markov-Switching Models](https://arxiv.org/abs/2612.15400)
*Edoardo Otranto, Luca Scaffidi Domianello* · `stat.AP` · arXiv:2612.15400v1 · relevance 0.18

- **In one sentence**: A two-phase frequentist clustering procedure that groups time series sharing a common transition probability matrix in Markov-switching models, then checks within each group whether their estimated regime paths also match, with Monte Carlo evaluation and an application to US stock indices and Treasury yields.
- **In plain words**: Many economic and financial series seem to switch between calm and turbulent "regimes," but the rules governing those switches may be shared across several series or may differ. This paper proposes a statistical method that sorts many series into groups that share the same switching rules, and then checks whether series in each group also show the same regime timing. The authors test the method with simulated data and apply it to US stock indices and Treasury bond yields.
- **Why it matters**: Deciding which series can be modeled together can make multivariate regime models simpler and more reliable, which matters for portfolio and macro-financial analysis. The text does not show how widely the approach has been adopted or how it compares with competing methods, so its practical reach is unclear from this abstract alone.
- **Background needed**: - Time series: data recorded over time, such as daily prices or yields.
- Markov-switching model: a model in which an unobserved "regime" (for example, calm or volatile) switches over time according to probabilities that depend only on the current regime.
- Transition probability matrix (TPM): a table of the probabilities of moving from each regime to each other regime.
- Frobenius distance: a single number measuring how different two TPMs are, computed from their entries.
- Wald test: a standard statistical test of whether estimated parameters equal specified values, here used to test whether transition probabilities are equal.
- Hamming distance: the count of time points at which two series' estimated regime labels disagree, divided by length or left as a count.
- Frequentist clustering: grouping items using estimates and tests based on repeated-sampling reasoning, without Bayesian priors.
- Monte Carlo experiment: simulating artificial data with known properties to check how well a method performs. · level: research-level

<details><summary>Original abstract</summary>

We propose a frequentist clustering algorithm to identify groups of time series sharing the same transition probability matrix (TPM) in Markov-Switching (MS) models and to assess whether they also exhibit common regime dynamics. The procedure comprises two sequential phases. First, series with similar TPMs are grouped using the Frobenius distance and Wald tests for transition probability equality. Second, within each group, series with similar regime inferences are identified via Hamming distances and likelihood-based comparisons of alternative multivariate MS specifications. This framework enables data-driven selection of parsimonious multivariate models, ranging from independent Markov chains to common and block-specific regime structures, without pre-specifying the number of groups. Monte Carlo experiments show strong performance across different data-generating processes and sample sizes. An empirical application to US stock indices and Treasury bond yields illustrates its ability to detect common transition dynamics while distinguishing groups with different regime inferences.

</details>

## AI industry news

### [What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)](https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.23

- **In one sentence**: A news item, titled as a 24-hour build challenge, about what can be built with small language models on a Lenovo ThinkStation PGX workstation using NVIDIA's GB10 chip, but the article body is empty so its actual content cannot be verified.
- **In plain words**: The title suggests an article about what developers can make in one day using smaller AI language models on a desktop computer from Lenovo that carries an NVIDIA chip. The text itself is missing, so I cannot tell what projects were built, how they performed, or what claims were made. Treat this as a headline only.
- **Why it matters**: Running capable AI models on small, local hardware instead of large cloud data centers is a topic of interest to developers and businesses. However, with no article text, I cannot say whether this piece offers anything substantive beyond a product promotion.
- **Background needed**: - Language models: AI systems trained on large amounts of text that can read, write and answer questions.
- Small language models: smaller versions that need less computing power, so they can run on a local machine rather than a remote server.
- Workstation: a powerful desktop computer used for demanding professional work.
- GPU/chip: specialized processors, here NVIDIA's GB10, commonly used to run AI models quickly.
- Hackathon-style build: a short, time-limited project to produce a working prototype. · level: introductory

<details><summary>Original abstract</summary>



</details>

### [AgentPhone raises $4.5M to give AI agents their own phone numbers](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.10

- **In one sentence**: A Y Combinator-backed startup, AgentPhone, has raised $4.5 million to let AI agents sign themselves up for phone numbers and communicate across several messaging platforms.
- **In plain words**: A small company called AgentPhone says it has raised $4.5 million to help AI programs get their own phone numbers. The idea is that these AI "agents," which act on a user's behalf, can register for a number themselves and send and receive messages through several chat and messaging services. The article is brief and does not describe how the system works in detail.
- **Why it matters**: As AI agents take on more tasks like booking, messaging, and making contact with other services, they need ways to be reachable and identifiable. This story is a small example of that trend, though the article alone does not show how widely the product is used or how it will perform.
- **Background needed**: - AI agent: a software program that carries out multi-step tasks on its own, rather than only answering one question at a time.
- Y Combinator (YC): a well-known startup accelerator that funds and mentors early-stage companies.
- Seed funding round: an early investment round; $4.5 million is a modest amount for a startup.
- Phone number as identity: many online services use phone numbers to verify accounts and send texts, so an agent with a number can sign up for and use these services.
- Messaging platforms: apps such as SMS text and other chat services through which people and businesses exchange messages.
- The article is a short funding announcement and gives few technical or business details. · level: introductory

<details><summary>Original abstract</summary>

The YC-backed startup lets AI agents sign themselves up for phone numbers and communicate across multiple messaging platforms.

</details>

### [Former product chief at X launches trust infrastructure startup called Foil](https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/)
*Lucas Ropek* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: A former product chief at X has launched Foil, a startup offering trust infrastructure meant to help companies distinguish good bots from bad bots as AI agents spread across online services.
- **In plain words**: A former product leader at X (the social media platform) has started a company called Foil. The article says it aims to help businesses tell helpful automated programs, or "bots," apart from harmful ones, as AI agents become a more common part of everyday online activity. The text is brief and does not describe how the product works or what results it has.
- **Why it matters**: Telling legitimate automated software from abusive software is a growing concern for websites and apps, so a new company focused on it is worth noting. The article is too short to show whether Foil's approach is effective or distinct from existing tools.
- **Background needed**: - "Bot": a software program that performs tasks automatically online; some are useful (search indexing, customer service) and some are abusive (spam, fraud, fake accounts).
- "AI agent": an AI system that can take actions on a user's behalf, such as browsing or making purchases.
- "Trust infrastructure": the underlying tools and systems that let services verify who or what they are interacting with.
- The article gives no details on Foil's technology, funding, customers, or the former executive's name. · level: introductory

<details><summary>Original abstract</summary>

A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life.

</details>

### [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.09

- **In one sentence**: A news item titled "Can Your Agent's Memory Find the Answer? Introducing recall-eval" presents a tool called recall-eval, apparently for testing whether an AI agent's memory can retrieve the right information, but the body text is missing so the details cannot be confirmed.
- **In plain words**: The title suggests a new testing tool for AI assistants that keep notes or memories of past interactions. The question it raises is whether such an assistant can actually find the right stored information when it needs it. The article text is not available, so I cannot say how the tool works or what it found.
- **Why it matters**: Reliable memory is a practical concern for AI agents that handle multi-step tasks, so a dedicated way to measure it could matter to developers. However, the text is empty, so I cannot confirm its scope, results, or adoption.
- **Background needed**: - An "AI agent" is a program that carries out multi-step tasks on a user's behalf, often using tools or stored notes.
- "Memory" in this context usually means information the agent saves from earlier sessions and looks up later, often via search over stored text.
- "Recall" means successfully retrieving that stored information when it is needed.
- An "eval" (evaluation) is a standardized test used to measure how well a system performs.
- The article body is missing, so the tool's design, methods, and results are unknown. · level: intermediate

<details><summary>Original abstract</summary>



</details>

### [Agents That Wake Up: How CUGA Listens, Acts and Reports Back](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)
** · `huggingface.co` · Hugging Face - Blog · relevance 0.08

- **In one sentence**: A news item titled "Agents That Wake Up: How CUGA Listens, Acts and Reports Back" appears to cover CUGA, an AI agent system, but no body text was provided, so its technical claims cannot be checked.
- **In plain words**: The item seems to be about CUGA, a software system that acts as an "AI agent," meaning a program that can take actions on a user's behalf rather than only answering questions. The title suggests it can receive requests, carry out tasks, and report results, but the article text itself is missing. Nothing about its methods or outcomes can be confirmed from what was supplied.
- **Why it matters**: AI agents that complete multi-step tasks are an active area of industry interest, so a description of how one listens, acts, and reports could matter to people building or evaluating such tools. Because the body text is absent, the significance of CUGA specifically is unclear.
- **Background needed**: - AI agent: a program that plans and carries out actions (such as running tools or software steps) toward a goal, not just generating text.
- "Wake up" in the title likely means the agent starts working in response to a trigger or request, but this is an inference from the title alone.
- The article text was not available, so details on CUGA's design, performance, or availability are unknown.
- Claims in industry news are often promotional; treat any statements about capability as unverified until checked against the original source. · level: intermediate

<details><summary>Original abstract</summary>



</details>

## Model architectures and training

### [Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model](https://arxiv.org/abs/2612.14880)
*\'Alvar-Gin\'es Legaz-Aparicio* · `cs.CL` · arXiv:2612.14880v1 · relevance 0.33

- **In one sentence**: A report on Alfa 1, a ~520M-parameter Spanish-centred language model trained from scratch with its own tokenizer, corpus and three-stage (warmup, WSD stable, annealing) recipe, plus an Instruct variant evaluated against a Qwen2.5-0.5B control.
- **In plain words**: The paper describes a small AI language model, Alfa 1, built mostly for Spanish and trained from zero rather than adapted from an existing model. The authors explain each design choice (model size, word-splitting tokenizer, training data mix, how the context window grows) and list defects they found along the way. On their own Spanish benchmark, it scored 6/10, above two similar-sized Qwen models (5 and 3) and behind only Salamandra-2B, which is four times larger.
- **Why it matters**: It is a documented, reproducible example of training a small model for a non-English language on modest hardware, which may matter for people wanting local Spanish-language AI, including on embedded devices and robots. The evidence is limited: the results come from the authors' own in-house benchmark and a single control model, and the paper itself says the instruction-tuning comparison is only indicative.
- **Background needed**: - Language model: a program that predicts and generates text; "parameters" are its learned numerical weights (~520M means about 520 million).
- Pretraining: the initial large-scale training on raw text; "Instruct" variants are further tuned to follow user instructions.
- Tokenizer: the component that splits text into units (tokens) the model reads.
- Architecture terms: RoPE, RMSNorm, SwiGLU and GQA are standard design components of modern models; they are not essential to the main message.
- Learning-rate schedule (WSD: warmup, stable, decay): controls how fast the model learns over time; annealing is the final low-rate phase.
- Context window: how much text the model can consider at once (here 8,192 tokens).
- Benchmarks: standardised tests; scores from one's own benchmark are less independent than public ones. · level: intermediate
- Matched keywords: pretraining, tokenizer, architecture

<details><summary>Original abstract</summary>

We present Alfa 1, a ~520M-parameter language model trained from scratch (own tokenizer, corpus and recipe, no pre-existing weights) with Spanish as the main language of the corpus and a Llama/Qwen-style architecture (RoPE, RMSNorm, SwiGLU, GQA). To the best of our knowledge, it is the first general-purpose model below one billion parameters, with a modern architecture and an Instruct variant, trained from scratch with Spanish as its main language. The report is written for readers who want to train their own model: each design decision (size, tokenizer, corpus mixture, progressive context window, WSD schedule) is justified by its principle and supporting data, and the defects found are documented. Training follows three stages: warmup, a WSD stable phase, and a final annealing phase in which the learning rate decays while the mixture is enriched with higher-quality sources, code, mathematical reasoning and general knowledge. The budget is 80B tokens (65B main pretraining, 15B annealing) with a final context of 8,192 tokens. The evaluation combines standard benchmarks, an in-house Spanish benchmark and an analysis of free-form generation, where Alfa 1 obtains the highest Spanish score among the evaluated models of its scale (6/10 versus 5 for Qwen2.5-0.5B and 3 for Qwen3-0.6B), second only to Salamandra-2B, a model four times larger. Alfa 1 Instruct is also evaluated on IFEval-es, MT-Bench and Spanish Bench against a control: the Qwen2.5-0.5B base fine-tuned with the same corpus and recipe. Instruction following barely changes with the base model, while reading comprehension improves with the larger pretraining budget; with a single control, this separation is indicative only. Training ran on a single consumer GPU; the model fits on embedded boards such as the Raspberry Pi and is meant as a base for autonomous systems and collaborative robotics that interpret instructions in Spanish.

</details>

### [Replacing QKV with a Comparison Operator](https://arxiv.org/abs/2612.14672)
*Lei Zhang, Zhaoen Qu* · `cs.AI` · arXiv:2612.14672v1 · relevance 0.30

- **In one sentence**: The paper proposes replacing query-key-value (QKV) attention in neural networks with a single antisymmetric pairwise comparison operator, shared across both orderings of each pair, and reports exact symmetry-style guarantees plus benchmark results on N-body dynamics, QM9 and MD17 ethanol.
- **In plain words**: Many AI models that reason about objects, such as particles or molecules, compare every pair of items using a standard mechanism called attention. This paper swaps that mechanism for one simpler rule that scores how item A relates to item B, and the reverse, so that the two scores cancel out in a built-in way. The authors report that this design keeps certain physical quantities, like total momentum, conserved by construction and makes predictions unchanged when the whole system is shifted or rotated.
- **Why it matters**: Attention is the default building block in modern models, so an alternative that gets physical rules for free rather than learning them could matter for simulating physical systems. The text gives only benchmark numbers from a few experiments, and the force result and the MD17 energy gain come from a single seed, so the practical value is not yet established.
- **Background needed**: - Attention: a mechanism where each item weighs how much to draw on every other item, usually computed with query, key and value vectors (QKV).
- Antisymmetric: a score where swapping the two items flips the sign, so A-to-B and B-to-A cancel.
- Conservation law: a quantity such as total momentum that stays constant over time; here it is kept exact by the model's structure.
- Translation and rotation invariance: predictions do not change if the whole system is moved or turned.
- Bradley-Terry and Plackett-Luce: classic statistical models for pairwise comparisons and ranking.
- N-body dynamics, QM9 and MD17: benchmarks of particle motion and small molecule properties (energy, forces).
- MAE (mean absolute error): average size of prediction errors; lower is better. · level: research-level
- Matched keywords: transformer, attention, architecture

<details><summary>Original abstract</summary>

Query-key-value (QKV) attention is the default primitive for modeling interacting entities. We replace the entire QKV machinery with a single antisymmetric comparison operator, evaluated by one shared network on both orderings of each pair. Antisymmetric interactions, relative geometric features, and bias-free aggregation provide exact discrete conservation, translation invariance, and layer-wise momentum conservation in the interaction channel, independent of training. The operator unifies antisymmetric attention scores, Bradley-Terry comparison, Plackett-Luce ranking, and Saaty's reciprocal AHP judgments. An odd-even decomposition separates pairwise interactions from shared environmental information while preserving the conservation guarantees. Experiments on N-body dynamics, QM9, and MD17 ethanol demonstrate translation invariance to floating-point precision and a conservation residual 5 million times smaller than attention baselines. The rotation-invariant variant achieves zero rotation gap at initialization for a 180-degree rotation and an MAE of 2.11 on QM9, compared with 15.62 for an identically configured Transformer. On MD17, gradient balancing reduces the energy MAE to 2.30 versus 2.45 for the Transformer in a single-seed experiment, while force prediction still favors the baseline. Symmetric padding masks preserve structural guarantees across variable-size systems. The resulting Comparison Machine establishes a QKV-free interaction architecture for physically grounded neural world models.

</details>

## Machine learning theory

### [Conditional optimal transport with mean-variance constraints](https://arxiv.org/abs/2612.13787)
*Bingyan Han* · `stat.ML` · arXiv:2612.13787v1 · relevance 0.41

- **In one sentence**: The paper builds a constrained conditional Wasserstein gradient flow, with Carlen–Gangbo mean-variance constraints, for training mean-field neural ODE residual networks, and proves well-posedness, a global Polyak–Lojasiewicz inequality, and exponential convergence under a quantitative condition.
- **In plain words**: The paper studies a mathematical way of training very large, idealized neural networks, where the network is treated as a continuous flow of parameters rather than a finite list of weights. The authors add constraints that keep the average and spread of the parameters under control, similar to normalization used in practice. They show that the resulting training dynamics are well-behaved, and that under a stated condition the training process converges exponentially fast to the best possible solution.
- **Why it matters**: Parameter normalization is common in deep learning, so a theory that explains it inside a geometric framework may help clarify why training converges. The text does not show practical training gains, and its connection to real-world networks is limited to verifying assumptions for three architectures, including softmax attention with a bounded value matrix.
- **Background needed**: - Neural ODE / residual network: a deep network viewed as a continuous-time process, where layers become small steps of a flow.
- Mean-field limit: the idea of studying infinitely many, infinitely narrow units by looking at their distribution rather than individual units.
- Optimal transport and Wasserstein distance: a way to measure how much "mass" must be moved to turn one distribution into another, giving a geometry on distributions.
- Wasserstein gradient flow: continuous descent of a quantity (here a free energy) along that geometry, described by a Fokker–Planck-type PDE.
- Free energy and entropy: a score combining a loss-like term with a spread-or-randomness term; convexity of entropy makes the minimizer unique and well-behaved.
- Polyak–Lojasiewicz inequality: a condition guaranteeing that gradient descent converges quickly even without convexity.
- Mean-variance constraints: restrictions fixing the mean and variance of the parameter distribution. · level: research-level
- Matched keywords: mean-field, Wasserstein gradient flow, optimal transport

<details><summary>Original abstract</summary>

We develop a constrained conditional Wasserstein gradient flow framework for training infinitely deep and wide residual neural networks, represented by mean-field neural ordinary differential equations. Motivated by parameter normalization in deep learning, we incorporate the mean-variance constraints of Carlen and Gangbo into the conditional optimal transport framework and study the resulting intrinsic geometry. We derive the associated nonlinear Fokker--Planck equation and prove its well-posedness. We establish chain rules, characterize the descending local slope of the free energy, and identify the solutions as constrained Wasserstein gradient flows. Exploiting the strong geodesic convexity of entropy under the moment constraints, we obtain a global Polyak--Lojasiewicz inequality and prove exponential convergence to the unique minimizer of the free energy under a quantitative condition. Finally, we verify our assumptions for three neural network architectures, including softmax attention with a bounded value matrix.

</details>

### [The Implicit Bias of Normalized Momentum Mirror Descent for Separable Linear Classification](https://arxiv.org/abs/2612.14387)
*Yixuan Yang, Gao Huang, Xiangkun Wu et al.* · `cs.LG` · arXiv:2612.14387v1 · relevance 0.31

- **In one sentence**: The paper proves that normalized momentum mirror flow and descent, applied to separable linear classification with exponential-tail losses and absolutely homogeneous mirror potentials, converge in direction to the maximum-margin classifier defined by the mirror geometry, with rates for the directional error and margin gap.
- **In plain words**: When a model is trained on data that can be perfectly separated, many different solutions fit the data equally well, and training gradually settles on one of them. This paper studies a family of training rules (with a "momentum" term and a chosen geometry) and shows that they settle on the same kind of solution that the chosen geometry defines as the best separating boundary. The authors also measure how quickly this happens, and report that experiments on linear models and small neural networks match the predictions.
- **Why it matters**: It makes a precise claim that the choice of optimizer geometry, not momentum, determines which solution training selects, which may help explain differences between methods such as Adam and Muon. The text does not show how far the result extends beyond linear classification, so its wider relevance is a conjecture the authors suggest rather than something established here.
- **Background needed**: - Classification: sorting inputs into two classes with a boundary; "separable" means a boundary exists that perfectly splits the classes.
- Implicit bias: when many solutions fit the data, the training algorithm itself tends to pick one.
- Maximum-margin classifier: the boundary with the largest gap to the nearest points of each class.
- Momentum: a training trick that carries past gradient steps forward to smooth and speed up updates.
- Mirror descent: a generalization of gradient descent that measures distance with a chosen geometry (a "mirror potential") rather than plain Euclidean distance.
- Exponential-tailed loss: a penalty for mistakes that shrinks exponentially as the margin grows, as in logistic-type losses.
- Convergence in direction: the direction of the weight vector settles, even if its length keeps growing. · level: research-level
- Matched keywords: implicit bias

<details><summary>Original abstract</summary>

Understanding the implicit bias of optimization algorithms is central to explaining which interpolating solutions are selected by overparameterized models. In this paper, we characterize the implicit bias of normalized momentum mirror flow (NMMF) and normalized momentum mirror descent (NMMD) for separable linear classification with exponentially tailed losses and absolutely homogeneous mirror potentials. Within a unified framework for the continuous and discrete dynamics, we prove that the NMMF trajectory and the iterates generated by NMMD converge in direction to the maximum-margin classifier induced by the mirror geometry. We further establish convergence rates for both the Bregman directional error and the maximum-margin gap. Our results distinguish the roles of geometry and momentum: the mirror potential determines the selected maximum-margin solution, while momentum affects the optimization dynamics without altering the implicit bias. This perspective also connects with existing implicit bias results for optimizers such as Adam and Muon, suggesting more broadly that differences in solution selection may reflect the geometry induced by the optimizer. Experiments on linear models and neural networks corroborate these theoretical predictions.

</details>

## Large language models

### [Pac{\`i}MT: Advancing Machine Translation for Underserved Eastern Lombard](https://arxiv.org/abs/2612.15190)
*Edoardo Signoroni, Pavel Rychl\'y* · `cs.CL` · arXiv:2612.15190v1 · relevance 0.19

- **In one sentence**: PacìMT presents the first Italian-to-Eastern Lombard machine translation models, built from scarce resources via LLM prompting, back-translation, and training small student models on the resulting data.
- **In plain words**: Eastern Lombard is a regional language with almost no translated text and no machine translation tool, and large AI chatbots do not write it reliably. The authors gathered a small amount of available material (dictionaries, proverbs, a Gospel translation, and about 27,000 Italian sentences) and used it to build Italian-to-Eastern Lombard translation models. They report that small trained models outperformed the chatbot setup that generated their training data, and that native speakers judged the outputs in line with the automatic scores.
- **Why it matters**: It shows a way to build translation tools for languages with very little data, which may matter for other endangered or regional languages. The reported gains are from automatic scores and two native-speaker raters on one language pair, so how well this carries over to other languages is not established by the text.
- **Background needed**: - Machine translation: software that converts text from one language to another.
- Parallel data: pairs of the same text in two languages; this is what translation systems usually learn from, and it is scarce here.
- Back-translation: translating text into the target language by machine and then using the pairs as training data.
- LLM (large language model): a large AI text generator, here prompted with instructions or example sentences.
- chrF++: an automatic score comparing character sequences between a system's output and a reference translation; higher is better.
- ByT5 and character models: models that work on individual characters or bytes rather than whole words, which can help with spelling variation in small languages.
- NLLB: a large multilingual translation model from Meta, fine-tuned here as a comparison.
- Eastern Lombard: a regional Romance language spoken in northern Italy, related to but distinct from standard Italian. · level: research-level

<details><summary>Original abstract</summary>

Eastern Lombard has almost no parallel data and no translation system of its own, and current LLMs do not write it reliably. We build Pac{\`i}MT, the first Italian-to-Eastern Lombard machine translation models, from few, readily available data from dictionaries, sayings, a Gospel translation, and 27k untranslated sentences. We compare eight LLMs with seven prompting strategies, and four model types trained on gold data, on our own back-translations, and on translations by the best LLM. Our own back-translation gives most of the gain from authentic text; LLM translations into Lombard add the rest. Two students, ByT5 (60.2 chrF++) and a 23M-parameter character model (58.4), outperform the LLM setup that created their data (57.3), and the character model outperforms a fine-tuned NLLB 27 times its size; the best LLM setup, with examples from the benchmark, reaches 65.0. Two native speakers rank the systems as chrF++ does and cannot distinguish ByT5 from the LLM given benchmark examples. Finally, for the three features we examine, the forms the systems write follow the description given to the LLM, and the students keep them. We release the relevant code, models, and data.

</details>

### [Leaving a Trait With TraitMark: Semantic Post-Hoc Text Watermarking](https://arxiv.org/abs/2612.14891)
*Janek Bevendorff, Alexandra Kublikova, Henry Plutz et al.* · `cs.CL` · arXiv:2612.14891v1 · relevance 0.15

- **In one sentence**: TraitMark proposes a training-free, post-hoc semantic watermark for existing human-written text, claiming high detection rates, good text quality, robustness, and a theoretically grounded null hypothesis for detection.
- **In plain words**: The paper addresses how to mark text so that people can later tell it apart from AI-generated text, with a focus on marking genuine human writing after it already exists. The authors propose a method called TraitMark that adds a hidden marker to finished text without retraining any model. According to the abstract, it aims to keep the text readable while still being detectable.
- **Why it matters**: Marking human text, rather than only AI output, could help against disinformation if the approach works in practice. The abstract is brief, however, and gives no experimental numbers, so its claims about detection rates and robustness can't be checked from this text alone.
- **Background needed**: - Watermarking text: hiding a statistical signal in wording so a detector can later spot it, usually invisible to readers.
- Generation-time watermark: a mark added while an AI model writes text; it only works for models that use it.
- Post-hoc watermark: a mark added to text after it has already been written, by anyone.
- Semantic watermark: one that relies on meaning rather than exact word choices, which may make it harder to remove by rewording.
- Training-free: the method needs no extra training of a language model.
- Null hypothesis: the default assumption (here, that the text is unmarked); a theoretical basis lets detection be stated as a statistical test. · level: research-level

<details><summary>Original abstract</summary>

Large language models have increased the need to mark AI-generated text to combat disinformation and other abuses. Watermarking generated text, however, solves only part of the problem, since not all language models are watermarked and watermarks are easy to remove. A better solution to the problem is to mark genuine human text instead. However, that requires embedding a watermark into existing text post hoc. Many suitable text watermarks were proposed before the advent of large language models. Yet, few post-hoc watermarks that use state-of-the-art language technology exist, and generation-time watermarks, while adaptable, are ill-suited to the task. This paper proposes TraitMark, a new training-free and robust semantic post-hoc watermark that combines high detection rates with high text quality and can be detected using a theoretically grounded null hypothesis.

</details>

## Computer vision

### [Decoupling Seeking from Reasoning for Streaming Video Understanding](https://arxiv.org/abs/2612.14518)
*Yupei Guo, Zongshang Pang, Mayu Otani et al.* · `cs.CV` · arXiv:2612.14518v1 · relevance 0.13

- **In one sentence**: BiSeek is a training-free streaming video framework that uses one frozen multimodal embedder to seek evidence for both reactive (past-looking) and proactive (wait-and-respond) queries, while a frozen multimodal LLM does the reasoning.
- **In plain words**: Some video assistants watch a live feed and must either answer questions about what already happened or speak up when something specific shows up later. BiSeek handles both by first using a fixed model to find the video moments that matter, then having a second fixed model reason over only those moments. The authors report better accuracy than the strongest baselines on the hour-long StreamArena benchmark, using a very small amount of stored memory.
- **Why it matters**: Streaming video assistants need to balance answer quality against limited compute and memory, and this paper argues that both query types share the same search step. The reported gains come from one benchmark and the text gives no details on how the approach fares elsewhere, so its wider significance is unclear.
- **Background needed**: - Streaming video: video that arrives continuously, so the system cannot see the whole clip at once.
- Reactive query: a question about the past, where the evidence already exists.
- Proactive query: a request to respond when a future event happens, so the evidence has not yet appeared.
- Multimodal embedder: a model that maps frames and text into a shared numeric space so they can be compared for similarity.
- Multimodal large language model (MLLM): a model that reads images or video frames together with text and produces answers.
- Training-free / frozen: the models are used as they are, without any further training on the task.
- Inference budget: the limit on computation and memory available at answer time. · level: research-level

<details><summary>Original abstract</summary>

A streaming video assistant must answer questions about the past (reactive queries) and respond when a certain event occurs (proactive queries), under a limited inference budget. Both types of queries share the same intermediate goal of spotting relevant evidence in the video stream. Nevertheless, prior work mostly handles them with separate pipelines, because the evidence for a reactive query already exists when the query arrives, whereas the evidence for a proactive query has yet to appear. Reactive methods therefore keep a memory of the past, and proactive methods train or prompt a model to decide when to respond. We present BiSeek, a lightweight and training-free framework that decouples evidence seeking from reasoning: one frozen multimodal embedder seeks the evidence for both kinds of query, and a frozen multimodal large language model (MLLM) reasons over it. For a reactive query, the embedder retrieves the past frames that best match the query, and the MLLM answers in one call from these frames and the recent frames. For a proactive query, the MLLM first generates visual evidence targets (VETs), short descriptions of what the evidence would look like. We then use the same frozen embedder to compute the relevance of the incoming frames to the query and its VETs to select candidate moments, and the MLLM answers the query only at these moments instead of at every step. BiSeek achieves the best overall results on three streaming video understanding benchmarks. On the hour-long StreamArena, it raises the accuracy for reactive queries from 15.1 to 18.8 and proactive accuracy from 13.4 to 20.3 over the strongest baselines. It also keeps only 2.27 MiB of embeddings for the past on average and keeps up with a live stream.

</details>

### [Parameter Efficient Domain Adaptive Object Detection via Noise-Guided Layer Selection](https://arxiv.org/abs/2612.14474)
*Tzuhsuan Huang, I-Sheng Fang, Pin-Yen Chiu et al.* · `cs.CV` · arXiv:2612.14474v1 · relevance 0.12

- **In one sentence**: The paper proposes NGLS, which picks which backbone layers of an object detector to fine-tune by checking how stable each layer's outputs stay under injected noise, to cut trainable parameters and GPU memory in domain-adaptive detection.
- **In plain words**: Object detectors trained on one set of images (for example, clear city scenes) often perform worse on images from a different setting (for example, foggy scenes). The usual fix retrains the whole model on the new images, which uses a lot of memory and updates many parameters. This paper proposes a way to pick only a subset of the model's layers to retrain, choosing the layers that respond stably to added noise, and reports that this can match or slightly beat full retraining.
- **Why it matters**: Reducing how much of a model must be retrained makes domain adaptation cheaper in memory and compute, which matters for deploying detectors on limited hardware. The text reports specific gains on one benchmark (Cityscapes to Foggy Cityscapes) but the wider significance beyond the reported experiments is not established from this text alone.
- **Background needed**: - Object detection: finding and labeling objects (such as cars or people) in images.
- Domain adaptation: adjusting a model trained on one data distribution so it works on another, here without labels on the new data.
- Source-free and unsupervised adaptation: SFOD works without access to the original training data; UDAOD uses both source and unlabeled target data.
- Backbone: the part of a neural network that extracts features from images; "layers" refers to its stages.
- Fine-tuning: updating some or all of a trained model's weights on new data.
- Trainable parameters and peak GPU memory: how many weights are updated and how much graphics memory training needs.
- Faster R-CNN and Deformable DETR: two common detector architectures.
- mAP: mean average precision, the standard accuracy score for detection. · level: research-level

<details><summary>Original abstract</summary>

Domain Adaptive Object Detection (DAOD) aims to adapt a detector trained on a labeled source domain so that it generalizes well to an unlabeled target domain with a different data distribution. Existing DAOD methods typically fine-tune the entire source model on the target domain, resulting in unnecessary parameter updates and increased GPU memory consumption. In contrast, we show that fine-tuning only a subset of backbone layers can achieve comparable or even superior performance. In this paper, we propose Noise-Guided Layer Selection, NGLS, to efficiently identify these layers. Specifically, we measure the stability of each backbone layer by assessing the similarity of its outputs on clean inputs and noise-injected inputs, and we select stable layers for fine-tuning. To demonstrate the effectiveness of NGLS, we integrate it into both Source-Free Object Detection (SFOD) and Unsupervised Domain Adaptive Object Detection (UDAOD) methods, which use different detectors such as Faster R-CNN (FRCNN) and Deformable DETR (DeDETR) as the base model. The experimental results demonstrate that our method significantly reduces the number of trainable parameters and GPU memory usage while maintaining comparable or even surpassing performance compared to baseline methods. For example, on the Cityscapes to Foggy Cityscapes adaptation, our method reduces 98% of trainable parameters and 20% of peak memory usage when adapting a DeDETR-based SFOD model, and improves the detection performance by 0.9% mAP.

</details>

## Reinforcement learning

### [Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](https://arxiv.org/abs/2612.14283)
*Sofia Gilardini, Kelly W. Zhang* · `cs.LG` · arXiv:2612.14283v1 · relevance 0.23

- **In one sentence**: Uses pretrained time series foundation models to forecast each arm's next reward and acts greedily on those forecasts with epsilon-greedy exploration, aiming to avoid per-environment hyperparameter tuning in non-stationary bandits.
- **In plain words**: This paper looks at a repeated decision problem: choosing among several options, each giving rewards that drift over time, while only seeing the reward of the option you picked. Instead of hand-tuning settings for how fast things change, the authors use large models pretrained on general time series data to predict each option's next reward. They report that this simple approach can match or beat several existing methods on synthetic and real-world data when no tuning is possible.
- **Why it matters**: Many adaptive decision methods are sensitive to settings that are hard to pick in practice, so a way to skip that tuning is practically relevant. It is an open question how well this carries over beyond the tested environments, and the summary text does not give details on the scale of the gains.
- **Background needed**: - Multi-armed bandit: repeatedly choosing one of several options (arms) to maximize total reward, learning only from the option you pick.
- Non-stationary: the reward patterns change over time, so old data can become misleading.
- Epsilon-greedy: usually pick the option with the best predicted reward, but occasionally pick at random (with probability epsilon) to keep learning.
- Time series foundation model: a large model pretrained on many time series so it can forecast new sequences without task-specific training.
- Hyperparameter: a setting chosen by the designer, not learned from data, that controls how an algorithm behaves. · level: intermediate
- Matched keywords: bandit

<details><summary>Original abstract</summary>

Non-stationary bandit algorithms commonly require hyperparameters that encode the structure or rate of environmental change, and their empirical performance can be highly sensitive to these choices. Setting such hyperparameters typically requires either sufficient historical data or prior knowledge of the environment, both of which are often unavailable in practice. We investigate whether pretrained time series foundation models can enable robust decision-making across diverse non-stationary bandit environments without environment-specific hyperparameters. A central challenge is that time series foundation models are generally trained with complete time series, whereas bandit policies must select actions to maximize cumulative reward under partial, action-dependent feedback. We use pretrained time series foundation models to forecast each arm's next-step reward and act on the forecasts with a simple epsilon-greedy decision rule. Across environments constructed from synthetic processes and real-world time series datasets, we find that these simple policies can match or outperform a range of non-stationary bandit baselines when environment-specific tuning is not possible.

</details>

### [Variance-Aware Sequence Policy Optimization](https://arxiv.org/abs/2612.14253)
*Fangxun Shu, Yue Liao, Lei Zhang et al.* · `cs.LG` · arXiv:2612.14253v1 · relevance 0.22

- **In one sentence**: VA-SPO is a reinforcement learning method for training vision-language models that replaces fixed policy-update clipping bounds with bounds adjusted by the policy ratio variance, expanding the upper bound for positive advantages and tightening the lower bound for negative ones.
- **In plain words**: This paper looks at how to train AI models that read images and solve reasoning problems using trial-and-error feedback. The authors argue that existing methods use one fixed limit on how much the model can change per update, even though some problems are much harder than others. Their proposed method, VA-SPO, adjusts those limits on the fly using a measure of how spread out the model's probability ratios are, and reports better results than the fixed-limit baselines DAPO and GSPO on four math-style visual benchmarks.
- **Why it matters**: Choosing how far a model is allowed to move per training step affects both stability and learning from rare successes, so a dynamic rule could matter for training reasoning models. The text reports gains over DAPO and GSPO on Qwen3-VL models at 2B and 8B sizes, but it gives no detail on the size of gains or how broadly they hold, so its wider significance is uncertain.
- **Background needed**: - Reinforcement learning (RL): training by rewarding good outputs and penalizing bad ones.
- Policy optimization: updating a model's behavior step by step, usually with a cap on how much each update may change it.
- Clipping: a limit that stops a single update from moving the model too far; here the limit is set by a fixed range.
- Advantage: how much better or worse an output turned out than expected; positive means better than average.
- Policy ratio: how much the updated model's probability for an output has changed compared with the old model.
- Vision-language model (VLM): an AI model that takes both images and text as input.
- Benchmarks named: MathVision, MathVista, DynaMath, WeMath (visual math reasoning tests).
- DAPO and GSPO: existing published RL methods used as baselines. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Eliciting complex visual reasoning capabilities in VLMs via Reinforcement Learning is uniquely challenging due to the extreme heterogeneity of multimodal prompts. Existing policy optimization algorithms such as DAPO and GSPO fundamentally rely on static mechanisms to constrain policy updates. We identify this as a critical \textit{Static Dilemma}: applying the exact same clipping range across all prompts completely ignores the drastic variations in task difficulty. Consequently, this rigid boundary truncates valuable exploration on complex tasks, while failing to suppress noisy updates on simpler ones. To address this, we propose Variance-Aware Sequence Policy Optimization (VA-SPO), a dynamic RL framework that replaces rigid constraints with a variance-aware, asymmetric clipping mechanism. Utilizing Policy Ratio Variance ($\sigma_r$) as a real-time confidence monitor, VA-SPO dynamically expands the upper clipping bound for positive advantages to secure rare, correct reasoning paths during high-variance exploration. Conversely, it strictly compresses the lower bound for negative advantages to rigidly filter out incorrect reasoning. Extensive experiments on Qwen3-VL models (2B and 8B) across challenging benchmarks (MathVision, MathVista, DynaMath, and WeMath) demonstrate that VA-SPO significantly outperforms standard static baselines, including DAPO and GSPO, establishing a new algorithmic paradigm for visual reasoning. Our code is publicly available at https://github.com/shufangxun/vaspo

</details>

## AI safety and alignment

### [SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment](https://arxiv.org/abs/2612.15066)
*Qingyuan Zhong, Zhan Yu, Jing Zhao et al.* · `cs.AI` · arXiv:2612.15066v1 · relevance 0.24

- **In one sentence**: SafeGuide is a bilingual (Chinese-English) supervised fine-tuning dataset of about 150,558 samples that trains LLMs to give constructive guidance, rather than bare refusals, to unsafe queries, organized under a two-level safety taxonomy of 10 domains and 56 categories.
- **In plain words**: Chatbots are usually trained to be safe, but often they just refuse risky requests or dodge them, which is unhelpful. This paper presents SafeGuide, a large set of example conversations in Chinese and English that teaches AI models to respond to risky questions with useful, constructive advice instead. The authors report that fine-tuning two open models (Llama-3.1 and Qwen3) on it improved safety and helpfulness and held up against some jailbreak attacks, and say it has been used in Tencent's production systems.
- **Why it matters**: Safety training often makes models less useful, a cost the field calls the "alignment tax." A training dataset aimed at helpful redirection rather than refusal addresses a gap the authors identify, since most prior work focuses on benchmarks and classifiers. The results are self-reported in the text, and the evidence available here is an abstract, so the size of the benefit and its independence from the authors' setup are not yet clear.
- **Background needed**: - LLM: a large language model, an AI system trained on huge amounts of text to generate responses.
- Safety alignment: training a model to behave in line with human values and avoid harmful outputs.
- Supervised fine-tuning (SFT): further training a model on curated question-and-answer examples.
- Alignment tax: the loss of usefulness or capability that can come with making a model safer.
- Jailbreak attack: a crafted prompt designed to trick a model into breaking its safety rules.
- Self-instruct: a method where a model generates new training examples, often from seed examples.
- Rejection sampling: generating several candidate answers and keeping only those that pass a quality check.
- 3H (Helpful, Honest, Harmless): a common set of criteria for judging AI responses. · level: intermediate
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

The rapid advancement of Large Language Models (LLMs) has highlighted the importance of ensuring their safety. However, progress in LLM safety alignment is hindered by two limitations: (1) current research mainly focuses on designing safety benchmarks and safety classifiers, with little emphasis on developing training datasets; and (2) existing public safety alignment datasets suffer from limitations, including limited coverage of safety categories, low-quality responses that rely on refusals or evasions, and a monolingual (primarily English) focus. These limitations hinder safety improvements and contribute to an infamous "alignment tax". To address these issues, we introduce SafeGuide, a large-scale, high-quality, and bilingual (Chinese-English) dataset designed for LLM safety alignment through Supervised Fine-Tuning. SafeGuide aims to enable models to provide more helpful and constructive positive guidance in response to unsafe queries, rather than issuing simple refusals. We first construct a two-level fine-grained safety taxonomy comprising 10 domains and 56 categories. Based on this, we expand the coverage of data categories using an improved self-instruct method. To ensure high-quality and diverse responses, we utilize a two-stage rejection sampling process guided by a unified 3H (Helpful, Honest, Harmless) Quality Assessment Model. SafeGuide comprises 150,558 samples. Our experiments on Llama-3.1 and Qwen3 demonstrate that fine-tuning on SafeGuide dataset enhances both safety and positive guidance capabilities, while mitigating the alignment tax, and demonstrates generalization to adversarial jailbreak attacks. Our method has been applied in Tencent's safety and trustworthy LLM production environment, demonstrating effective reduction of refusals and improved positive guidance performance. We release the code and data at: https://github.com/qing-yuan233/SafeGuide.

</details>

### [GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense](https://arxiv.org/abs/2612.14611)
*Xi Wang, Songlei Jian, Yiming Zhang et al.* · `cs.AI` · arXiv:2612.14611v1 · relevance 0.22

- **In one sentence**: GeoHyper is a proposed jailbreak defense for vision-language models that uses a hypernetwork to generate a per-request LoRA weight update from the joint image-text input, constrained to a safety-oriented subspace.
- **In plain words**: Vision-language models are AI systems that read both pictures and text, and attackers can hide harmful requests inside images or mix them with text to get around safety training. This paper says existing defenses rely on a safety signal that weakens when the attack is more complicated, so the authors propose a method that makes a small, tailored adjustment to the model for each request, based on the whole image and text together. The abstract reports that this improves resistance to attacks across five models while keeping general abilities intact.
- **Why it matters**: Jailbreaks that combine images and text are a practical concern for deployed AI assistants, and the paper's core claim is that defenses should respond to the full context rather than a single reference signal. The abstract's results are self-reported and the text gives no numbers, so the strength of the gains is not yet verifiable from this summary alone.
- **Background needed**: - Vision-language model (VLM): an AI that takes images and text as input and produces text.
- Jailbreak: a crafted prompt or input designed to make an AI produce content its safety training should block.
- Safety alignment: training that teaches a model to refuse harmful requests.
- LoRA (low-rank adaptation): a small add-on set of weight changes that adjusts a large model without retraining all of it.
- Hypernetwork: a network that outputs the weights of another network, here producing a LoRA update for each input.
- Refusal redirection: steering internal representations so the model declines harmful requests.
- Safety-utility trade-off: the tension where stronger safety can make a model less helpful on ordinary tasks. · level: research-level
- Matched keywords: alignment, jailbreak

<details><summary>Original abstract</summary>

Despite advances in safety alignment, Vision-Language Models (VLMs) frequently fail to generalize across structurally diverse and evasive attack scenarios. While recent defenses use independently derived safety-reference signals to guide inference-time decisions, they remain vulnerable to diverse jailbreaks. We first conduct an empirical study and discover that complex multimodal attack-context variations significantly weaken the safety-reference signals used for defense decisions, motivating safety interventions derived directly from the joint image--text context rather than from an isolated reference signal. To address this limitation, we propose GeoHyper, the first multimodal jailbreak defense framework that learns to generate an adaptive LoRA update for each request from its full image--text context. GeoHyper learns this mapping through representation-level refusal redirection and benign preservation, while constraining the generated updates to a safety-oriented subspace. Extensive experiments across five VLMs and diverse multimodal jailbreak attacks demonstrate that GeoHyper achieves superior jailbreak resistance over existing defenses, effectively mitigating the safety-utility trade-off and preserving the models' general capabilities.

</details>

## Interpretability

### [Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction](https://arxiv.org/abs/2612.14756)
*Lukas Moddemann, Alexander Diedrich, Ingo Pill et al.* · `cs.LG` · arXiv:2612.14756v1 · relevance 0.22

- **In one sentence**: DeepAutoDiag learns model-based diagnosis models automatically from cyber-physical system time-series data by combining sequential discretization, anomaly detection, explainability-based component dependency extraction, and SAT-based root-cause reasoning.
- **In plain words**: Engineered systems such as spacecraft and industrial plants record streams of sensor readings, but building the expert models needed to find the cause of a fault is slow and costly. This paper proposes a method that builds those diagnosis models directly from the recorded sensor data. It turns the readings into a small set of named operating states, flags anomalies, and works out which components each state depends on, then uses logical reasoning to point at likely causes.
- **Why it matters**: Hand-built diagnosis models are a bottleneck for maintaining complex systems, so learning them from data that is already collected could reduce that effort. The text claims the method works on two benchmarks and on data from the International Space Station, but the abstract gives no quantitative results, so its practical reach is not yet clear.
- **Background needed**: - Model-based diagnosis: finding which components are faulty by checking observations against a model of how the system should behave.
- Consistency-based diagnosis: a variant that asks which set of components being faulty would make the observations logically consistent with the model.
- Cyber-physical system: a system where computing controls physical hardware, such as spacecraft or plants.
- Time-series data: sensor measurements recorded over time.
- Discretization: converting continuous readings into a finite set of labelled states.
- Explainability methods (e.g., TimeSHAP): techniques that score how much each input signal contributed to a model's output.
- Predicate logic and satisfiability (SAT) solver: a formal way to encode facts and rules and have a program search for consistent explanations. · level: research-level
- Matched keywords: interpretability, explainability

<details><summary>Original abstract</summary>

Model-based diagnosis identifies the underlying causes of abnormal system behavior and requires operational observations and an expressive system representation. However, these representations are typically constructed by domain experts, making their construction and maintenance resource-intensive. Meanwhile, cyber-physical systems continuously generate time-series data that remain largely underutilized for diagnosis model learning. Automatically deriving diagnosis models from these data therefore remains an open challenge. To address this gap, we introduce DeepAutoDiag, an integrated methodology combining sequential discretization, anomaly detection, and component dependency extraction. Building on previous work, DeepAutoDiag introduces topology-oriented sequential state representations and replaces heuristic component mappings with dependencies learned directly from discretization models. Explainability methods, such as TimeSHAP, identify input signals relevant to each learned symbolic state. The relevance scores are combined with state-conditioned deviations from nominal signal behavior to select diagnostically relevant components. The resulting symbolic modes, anomaly symptoms, and component dependencies are encoded in predicate logic and used for root-cause reasoning within a satisfiability solver. We evaluate our methodology on two cyber-physical system benchmarks and a real-world application using data from the International Space Station. The results demonstrate that DeepAutoDiag can derive diagnostically useful system descriptions from time-series data without requiring manually specified diagnosis models, while preserving the interpretability of consistency-based diagnosis.

</details>

### [PIKA: A Physics-Informed Koopman Autoencoder for Glacier Mass Balance Forecasting](https://arxiv.org/abs/2612.13758)
*Hardik Iyer, Hetansh Waghela, Akshat Bhalani et al.* · `cs.LG` · arXiv:2612.13758v1 · relevance 0.17

- **In one sentence**: PIKA is a compact physics-informed Koopman autoencoder that forecasts five years of annual glacier mass balance from in situ records, climate variables and glacier attributes (no satellite imagery), benchmarked on 121 glaciers against an LSTM.
- **In plain words**: Glaciers are losing ice as the climate warms, which affects meltwater supplies and sea level. This paper describes a small forecasting model that predicts glacier mass balance (the yearly gain or loss of ice) up to five years ahead, using past measurements, weather data and basic glacier features. The authors report that it performs about as well as a standard, much larger neural network while using roughly one-ninth as many parameters, and that its uncertainty ranges are calibrated.
- **Why it matters**: Long-range glacier forecasts matter for water and energy planning, and a small, transparent model is easier to inspect than a large black-box network. The text does not show how well it would hold up outside its 121-glacier benchmark, and the authors themselves say sparse observations remain the main limit.
- **Background needed**: - Glacier mass balance: the net yearly change in a glacier's ice, from snow gained minus ice and snow lost.
- Forecasting with LSTM: a long short-term memory network, a common type of neural network for sequences over time.
- Koopman autoencoder: a model that compresses data into a latent space where complex dynamics are approximated by simpler, linear-like evolution.
- Physics-informed: the model is shaped by physical constraints or structure, not just fitted to data.
- Conformal prediction intervals: statistically calibrated ranges around a forecast, meant to contain the true value at a stated rate.
- Parameters: the adjustable numbers in a model; fewer parameters usually means a smaller, cheaper model.
- Ablation: testing a model with components removed to see what each contributes. · level: research-level
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

Anthropogenic warming is driving sustained glacier mass loss worldwide, threatening seasonal meltwater supplies and contributing to sea-level rise. Yet multi-year glacier mass-balance forecasting remains difficult because in situ observations are sparse and geographically biased. We present PIKA, a compact Physics-Informed Koopman Autoencoder that predicts five years of annual glacier mass balance from historical observations, climate variables, and glacier attributes, without satellite imagery. Across a global benchmark of 121 glaciers, PIKA achieves performance comparable to a standard LSTM while using roughly one-ninth as many parameters. It also provides conformally calibrated prediction intervals and exposes a bounded latent memory with an interpretable timescale of about 3.5 years. Seed-paired ablations do not resolve an IID accuracy advantage for any individual component. Instead, we suggest that the model's compact, structured design provides stability and interpretability without requiring a large recurrent network, while sparse in situ observations remain the main limitation on multi-year forecasting. These findings show that lightweight models trained on standard observational and climate data can provide transparent forecasts with calibrated uncertainty, offering a practical foundation for long-term water and energy planning as observational records expand.

</details>

## AI for mathematics

### [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](https://arxiv.org/abs/2612.15368)
*Lin Yao* · `cs.CL` · arXiv:2612.15368v1 · relevance 0.26

- **In one sentence**: HyperLean builds a multi-repository Lean 4 proof hypergraph with frozen, taint-tagged data splits and tests topology-guided fine-tuning of Qwen3-8B for multi-hop premise composition in theorem proving.
- **In plain words**: Computer proof assistants store mathematical proofs as code, and large collections of this code now come from research-level projects. This paper organizes about 72 such collections into one linked map of which results depend on which others, and labels parts that rely on unfinished proofs so they can be excluded. The authors then fine-tune an AI language model on pieces of this map and report gains on tasks that require combining several earlier results, without a drop on proving with no helper lemmas.
- **Why it matters**: Research-level formal mathematics is harder than competition problems, and training data that is clean and leak-free matters for fair evaluation. Whether the reported gains hold beyond this setup is not established by the text, which gives only a summary of results.
- **Background needed**: - Lean 4: a programming language and proof assistant in which mathematical statements and proofs are checked by a computer.
- Declaration: a named theorem, lemma or definition in Lean code.
- Hypergraph: a network where one node can depend on a set of inputs together, which suits proofs needing several premises at once (AND-OR structure).
- Premise: an earlier result a proof relies on.
- Sorry / axiom taint: placeholders for unfinished proofs or assumed statements; tainted items can contaminate training or testing.
- Data leakage: when test material appears in training, inflating scores.
- Fine-tuning: further training a pretrained model on a targeted dataset.
- Multi-hop composition: combining results that are several dependency steps apart. · level: research-level
- Matched keywords: Lean, theorem proving

<details><summary>Original abstract</summary>

Newly open-sourced research-level Lean 4 formalizations from Google DeepMind, OpenAI, Anthropic, and Teorth move neural theorem proving beyond self-contained competition problems, yet raw repositories remain unstratified, partially tainted by unfinished proofs, and flattened into isolated files. We introduce HyperLean, a unified multi-corpus Lean 4 AND-OR proof hypergraph, stratified dataset index, and hypergraph-guided training framework spanning 72 repository builds (17.24M declarations and 164.3M proof-premise records). We construct frozen whole-paper splits (train, val, test, and live-audited open_conjectures) with full provenance, domain, hop-depth, difficulty, and uniform sorry/axiom taint tags, releasing both a strictly leak-free training graph and a complete research graph. Over this hypergraph, we study controlled topological dependency-cone supervised fine-tuning on Qwen3-8B under a four-stage canonical Lean 4 kernel and declaration-signature verification gate, demonstrating substantial multi-hop composition gains over flat supervision without degrading bare no-premise proving, alongside a leak-free interactive hypergraph tool interface for active lemma extraction.

</details>

### [Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild](https://arxiv.org/abs/2612.14408)
*Hantao Lou, Zhe Ye, Hao Wang et al.* · `cs.LG` · arXiv:2612.14408v1 · relevance 0.22

- **In one sentence**: The paper proposes counterexample-based faithfulness (CEF), a reference-free metric for checking whether a formal repository translation between proof systems preserves meaning, and an LLM agent (Transformal) that searches for counterexamples using program-analysis tools.
- **In plain words**: Mathematicians and computer scientists have built large bodies of machine-checked proofs in different systems (Coq, Isabelle, Lean), and moving them between systems would let people reuse that work. The problem is knowing whether a translated version still means the same thing as the original. The authors check faithfulness by hunting for a "counterexample": an input in each system that should represent the same object but gives different results.
- **Why it matters**: Reliable checks on translation would make cross-system reuse of verified mathematics safer, and the counterexamples can also point translators to where a translation goes wrong. The reported gains come from the authors' own benchmarks (TF-judge with 297 expert-labeled pairs, and TF-translation), so their wider applicability is not yet shown.
- **Background needed**: - Proof assistants (Coq, Isabelle, Lean): software where mathematical statements and proofs are written and checked by a computer.
- Logics: the underlying formal rules each system uses; differences between them make translation hard.
- Faithfulness: whether a translation preserves the meaning of its source.
- Counterexample: a concrete case that shows two statements disagree.
- LLM agent: a large language model that runs tools in a loop to complete a task.
- Balanced accuracy: an accuracy score that weighs both kinds of error equally, useful when classes are uneven. · level: research-level
- Matched keywords: Lean, Isabelle

<details><summary>Original abstract</summary>

Large verified developments are scattered across proof systems with different logics, such as Coq, Isabelle, and Lean. Formal repository translation enables their reuse across systems, but checking translation faithfulness, i.e., whether a translation preserves the meaning of its source, is difficult. Most existing faithfulness metrics check a statement against a reference or an informal description within a single logic, so they do not directly apply to translation. To bridge this gap, we propose counterexample-based faithfulness (CEF), a reference-free metric that reduces faithfulness checking to counterexample finding. A counterexample consists of source and target inputs that semantically represent the same object but lead to incompatible observations. To make counterexample search more reliable and efficient, we build Transformal, an LLM agent supported by four stages of program-analysis tools. The stages extract dependencies and elaborated signatures from the compilers, derive candidate inputs from branch conditions, and replay each candidate in both proof systems. To evaluate Transformal, we construct TF-judge, a benchmark of 297 expert-labeled declaration pairs from 18 real-world Coq and Isabelle repositories translated into Lean. With GPT-5.6 Sol, Transformal reaches 94.92% accuracy and 93.30% balanced accuracy, compared with 80.54% and 78.33% for the same model judging directly. The counterexamples of Transformal also provide precise feedback for translation by showing where a translation diverges. On our translation benchmark TF-translation, using Transformal judge as feedback raises GPT-5.6 Sol's pass rate from 80.25% to 92.48%, four times the gain of compiler feedback. Counterexamples thus make translation faithfulness both measurable and repairable, and Transformal finds them more reliably and efficiently than baselines.

</details>

## Robotics and embodied AI

### [Autonomous Driving as Physical AI Coach for High-Performance Driving](https://arxiv.org/abs/2612.14212)
*Makoto Suminaka, Hiroshi Yasuda, Jonathan Y. Goh et al.* · `cs.HC` · arXiv:2612.14212v1 · relevance 0.16

- **In one sentence**: A small pilot between-subject study (N = 8) testing whether an autonomous driving system's ride-along demonstrations teach high-performance driving better than watching video of the same track.
- **In plain words**: The paper asks whether a self-driving car could act as a teacher for people learning to drive near the physical limits of a car, such as hard cornering and braking. Eight participants were split into two groups: one rode along in the autonomous car, and the other watched video of it. The authors report that the ride-along group showed larger improvement, kept more of it over a short period, and did somewhat better on a reversed track, but they stress the sample is too small to confirm this.
- **Why it matters**: It offers a concrete test of whether physically feeling a car's forces teaches skills that watching does not, which is relevant to how embodied AI systems might train people. Because the study has only eight participants and is labeled exploratory, it should be read as a hypothesis for a larger follow-up, not as evidence that the approach works.
- **Background needed**: - Vehicle dynamics: how a car's acceleration, braking, and sideways (lateral) force change as it moves, especially near grip limits.
- Load transfer: weight shifting between wheels during braking or cornering, which drivers sense through their body.
- Embodied learning: the idea that physical experience, not only seeing or describing an action, shapes skill.
- Between-subject study: each participant is in only one group, so comparisons are between different people.
- Pilot / exploratory study: a small early study used to generate hypotheses rather than prove them.
- Retention and transfer: how much of a skill remains after a delay, and whether it carries over to a new situation (here, a reversed track). · level: intermediate

<details><summary>Original abstract</summary>

Acquiring high-performance driving skills at the limits of vehicle dynamics is difficult, as it requires precise coordination of control inputs and bodily perception of acceleration and load transfer, which is unavailable outside the actual environment. This study investigates whether autonomous driving (AD) systems can serve as embodied teaching agents by providing physically experienced demonstrations. We compare AD ride-along with video-based observation in a between-subject study (N = 8). Despite the small sample size, results from this pilot study show consistent trends that motivate a larger confirmation study: AD ride-along led to greater performance improvement, better short-term retention, and stronger transfer to a reversed track, along with increased utilization of speed and lateral acceleration. These findings suggest that embodied exposure enabled recalibration of perceived control limits, supporting the development of generalizable skills rather than memorization of the trajectory and control. This highlights the potential of AD systems as an expert demonstration for driving skill acquisition. These results are exploratory and should be interpreted as hypothesis-generating rather than confirmatory.

</details>

### [MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies](https://arxiv.org/abs/2612.14899)
*Yifan Liu, Fangyi Dai, Shiyuan Wang et al.* · `cs.RO` · arXiv:2612.14899v1 · relevance 0.16

- **In one sentence**: MT-RWM is a learned multi-terrain world model (a neural network that predicts how a quadruped robot's state changes) that combines a terrain encoder, a causal Transformer predictor, and a contact-based correction step to train proprioceptive locomotion policies with far fewer simulator interactions.
- **In plain words**: Training robot dogs to walk with trial-and-error in physics simulators takes a huge number of simulated steps. This paper builds a learned model that predicts how the robot's body and feet will move across different kinds of ground, so the policy can practice on that model instead. The authors report lower prediction error than the baselines they tested, and a real robot policy trained with 4 million simulator steps that performs better than a standard method trained with 200 million.
- **Why it matters**: Cutting the simulation cost of training legged robots could make learning faster and cheaper to iterate on. The text does not show how broadly the results generalize beyond the terrains and robot tested, so the practical impact is still uncertain.
- **Background needed**: - Quadrupedal locomotion: legged robots with four legs, such as robot dogs.
- Proprioceptive policy: a controller that uses only the robot's own sensors (joint angles, velocities, body motion), not cameras or maps.
- World model: a learned predictive model of how the world responds to the robot's actions, used to generate practice data instead of a physics simulator.
- Reinforcement learning and PPO (Proximal Policy Optimization): trial-and-error training where a policy is improved from rewards; PPO is a standard algorithm for this.
- Teacher-student framework: a policy with privileged information (the "teacher") guides a simpler policy (the "student") that uses only onboard sensors.
- Variational autoencoder: a neural network that compresses data, here terrain geometry, into a compact representation.
- Transformer: a neural network architecture that processes sequences, here the recent history of states and actions.
- Foot contact and touchdown: the moment a foot hits the ground, which causes sudden changes in joint velocities that are hard to predict. · level: research-level

<details><summary>Original abstract</summary>

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the Action-Query-Based Primary World Model (AQPWM), and the World Model Local Corrector (WMLC). AQPWM combines encoded terrain representation with recent state-action history through a causal Transformer encoder and an action-query decoder to predict the next robot state, foot contacts, and terrain latent. WMLC then corrects the initial predicted state to improve consistency with foot contact constraints. We further develop the training framework for proprioceptive locomotion policies by integrating MT-RWM, Proximal Policy Optimization (PPO), and the teacher-student framework. Results show that MT-RWM achieves the lowest prediction error among the evaluated baselines and substantially reduces the physics-simulator interactions required for policy training. In real-world experiments, the resulting policy, trained with only 4 million physics-simulator interactions, achieves better control performance than a PPO baseline trained with 200 million interactions.

</details>

## Security and cryptography

### [pqc-mlir: Performance-Portable Compilation of Post-Quantum Cryptography Across CPU Architectures](https://arxiv.org/abs/2612.14665)
*Hsuan-Yun Hung, Jenq-Kuen Lee, Jia-Hui Su* · `cs.PL` · arXiv:2612.14665v1 · relevance 0.16

- **In one sentence**: pqc-mlir is an MLIR-based compiler using four domain-specific dialects to generate fast, portable implementations of the ML-KEM and ML-DSA post-quantum cryptography standards for RISC-V, x86-64, and AArch64, with vector lowering for RVV, AVX2, AVX-512, and NEON.
- **In plain words**: Post-quantum cryptography is a new family of encryption and signature methods designed to resist future quantum computers, but fast versions of them usually have to be hand-tuned for each type of processor. This paper describes a compiler that writes such code automatically from one shared description of the algorithms, targeting several common processor families. On 90 benchmark cases across five platform setups, the authors report that their generated code ran faster than the liboqs 0.16.0 library in every case, with the optimized builds being faster than the bundled native code in 86 of 90 cases.
- **Why it matters**: Performance-portable code for standardized post-quantum algorithms matters as these schemes move into real software, since hand-tuning per chip is costly. The results are benchmark-based and come from a self-described research prototype, and the paper explicitly excludes side-channel security and formal assurance, so the practical impact for deployment is not yet established.
- **Background needed**: - Post-quantum cryptography: encryption and signatures designed to stay secure against quantum computers.
- ML-KEM and ML-DSA: the NIST-standardized key-exchange and signature schemes this work targets.
- MLIR: a compiler framework in which code is transformed through layers called dialects.
- SIMD/vector instructions: processor features that do several arithmetic operations at once (AVX2, AVX-512, NEON, RVV are different vector instruction sets).
- Side-channel attacks: attacks that leak secrets through timing or power use; this paper does not address them.
- liboqs: an open-source library of post-quantum algorithm implementations, used here as the baseline. · level: research-level

<details><summary>Original abstract</summary>

Fast implementations of standardized post-quantum cryptography rely heavily on architecture-specific optimizations, making performance portability difficult to achieve. We present pqc-mlir, an MLIR-based compiler that generates high-performance implementations of ML-KEM and ML-DSA for RISC-V, x86-64, and AArch64 from a unified algorithmic description. Four domain-specific dialects preserve cryptographic semantics across algorithm expansion, module-lattice sampling, polynomial arithmetic, and SHA-3 computation. These abstractions enable both kernel-level and cross-kernel optimizations, including bound-aware modular arithmetic, vectorized rejection sampling, cost-driven Keccak batching, row-wise hashing, and sparse polynomial multiplication. A shared vector lowering framework targets RVV, AVX2, AVX-512, and NEON, complemented by target-specific configurations and generated Keccak assembly. Across 90 benchmark cases on five platform configurations, pqc-mlir achieves lower median execution times than liboqs 0.16.0 in all measured cases, with relative execution times ranging from 0.25 to 0.97 times the baseline. Compared with standalone builds of the native implementations bundled in liboqs 0.16.0, the generated code achieves lower median execution times in 86 of 90 cases. The proposed optimizations provide geometric-mean speedups of 2.0-4.9 times over scalar lowering with LLVM auto-vectorization enabled. Differential testing confirms output agreement with liboqs for all six parameter sets on the tested inputs. These results demonstrate the potential of domain-specific compilation to achieve performance portability for post-quantum cryptography. The current system is a performance-oriented research prototype; side-channel security and formal implementation assurance remain outside the scope of this work.

</details>

### [Post-quantum cryptography (PQC) in higher education: quantum security awareness, threat perception and anxiety among campus IT and cybersecurity leaders](https://arxiv.org/abs/2612.14013)
*Brady D. Lund, Andrew Holmes, Bryan Anderson et al.* · `cs.CY` · arXiv:2612.14013v1 · relevance 0.15

- **In one sentence**: A qualitative study of 13 US higher-education IT and cybersecurity leaders that examines their knowledge of post-quantum cryptography, perceived threat, and state anxiety, interpreted through institutional theory, technology adoption, and technology threat avoidance theory.
- **In plain words**: Future quantum computers could break the encryption that protects much of today's digital communication, and new encryption methods are being developed to resist them. This paper looks at how the IT and security leaders at US colleges and universities understand that risk and how they feel about it. Through interviews with 13 leaders, the authors found that knowledge was thin, that learning came mostly from informal sources, and that worry was low to moderate, with uncertainty weighing more than fear.
- **Why it matters**: Universities hold large amounts of research and personal data, so how their leaders prepare for this threat matters for institutional planning. The paper's suggestion that a threat which may never cause a visible incident could be a boundary case for threat-avoidance theory is interesting, though the small sample of 13 means the findings are preliminary and not generalizable.
- **Background needed**: - Public-key cryptography: the math-based locks that secure logins, websites, and data transfers.
- Quantum computers: machines that could, if built at sufficient scale, break some of these locks.
- Post-quantum cryptography (PQC): new encryption methods designed to resist quantum attacks.
- NIST: the US National Institute of Standards and Technology, which sets cryptographic standards, including for PQC.
- Qualitative study with thematic analysis: interviews are coded for recurring themes rather than measured statistically.
- State anxiety scale: a short questionnaire measuring feelings at a given moment; here the average was 1.97 on a four-point scale.
- Institutional theory, technology adoption, and threat avoidance: social-science frameworks for how organizations adopt technology and how people respond to perceived threats. · level: intermediate

<details><summary>Original abstract</summary>

This study examines post-quantum cryptography (PQC) awareness, threat perception and anxiety among higher education IT and cybersecurity leaders, whose understanding shapes institutional preparation for quantum cybersecurity risks. Semi-structured interviews with 13 leaders at US colleges and universities, conducted in Summer 2026, were analyzed using inductive thematic analysis. A ten-item state anxiety measure adapted from the State-Trait Anxiety Inventory was summarized descriptively. Knowledge of PQC was thin, and where leaders described how they learned about it, the sources were informal. While leaders did not deny the quantum threat to public-key cryptography, some questioned its relevance or urgency for their institutions. Anxiety was low to moderate (M = 1.97 on a four-point scale), with uncertainty outweighing fear. Awareness of National Institute of Standards and Technology standards and federal directives was limited and sometimes imprecise. Higher education needs trusted, neutral, plain-language quantum-safe guidance. Training should emphasize clear next steps rather than alarm. The study addresses a gap in empirical evidence on how higher education leaders understand and feel about PQC, interpreted through institutional theory, technology adoption research and technology threat avoidance theory. The findings suggest a possible boundary condition for that theory when threats are invisible and may never produce an observable incident.

</details>

## Algorithms and complexity

### [The Computational Complexity of Binary Phase-Mask Design](https://arxiv.org/abs/2612.13744)
*Bhilahari Jeevanesan, Peter Jung* · `cs.CC` · arXiv:2612.13744v1 · relevance 0.19

- **In one sentence**: The paper shows, by reduction from the CLIQUE decision problem on graphs, that the combinatorial optimization problem arising in binary phase-mask design is NP-hard.
- **In plain words**: The paper looks at a puzzle-like design problem that comes up when choosing patterns for binary phase masks, which are devices that shape light by flipping its phase between two states. The authors show that finding the best pattern is computationally hard in general, even though the problem looks simple and structured. They prove this by showing that a known hard problem about finding groups of mutually connected points in a network (CLIQUE) can be translated into it.
- **Why it matters**: The result tells designers that there is probably no fast, always-exact method for this problem as the sizes grow, so practical work should rely on approximations or special cases. The text does not say what specific applications or follow-up results it connects to, so beyond this its wider impact is unclear.
- **Background needed**: - NP-hard: a class of problems for which no fast exact algorithm is known, and which are believed to have none; a proof of hardness means the problem is at least as hard as those.
- Reduction: a way of proving hardness by showing that a known hard problem can be converted into the new one.
- CLIQUE: a classic hard graph problem asking whether a network contains a set of k nodes that are all linked to each other.
- Graph: a set of nodes (points) joined by edges (links).
- Binary phase mask: an optical element whose effect on light takes only two phase values, used to shape light patterns.
- Combinatorial optimization: choosing the best option from a large finite set of discrete choices. · level: research-level

<details><summary>Original abstract</summary>

We study the combinatorial optimization problem that appears in the design of binary phase masks. We prove by reduction from the CLIQUE decision problem on graphs that despite its apparent simplicity and structure, the optimization problem is NP-hard.

</details>

### [Unconditional quantum advantage at the Razborov-Smolensky frontier](https://arxiv.org/abs/2612.15452)
*Libor Caha, Xavier Coiteux-Roy* · `quant-ph` · arXiv:2612.15452v1 · relevance 0.15

- **In one sentence**: The paper extends unconditional quantum advantage over constant-depth classical circuits from AC^0 to AC^0[p] by proving a relation-problem separation via the Razborov-Smolensky polynomial-approximation method, and also separates AC^0[2] from noisy 2D-local QNC^0 circuits.
- **In plain words**: The paper asks whether very shallow quantum circuits can solve some problems that shallow classical circuits provably cannot. Earlier results covered one standard class of classical circuits; this work extends the separation to a somewhat stronger class that also allows counting-modulo-a-prime gates. The authors give a problem that shallow quantum circuits solve with high probability while the stronger classical class cannot solve it with reasonable probability, and they also get a related separation for noisy quantum hardware.
- **Why it matters**: It strengthens the known set of provable quantum-versus-classical gaps for very restricted circuit models, and it ties those gaps to a classical lower bound from 1987. The text notes that pushing the result to even slightly larger classical classes would need a major advance in classical circuit complexity, so the scope is clearly limited.
- **Background needed**: - Circuit complexity: studies how many simple logic gates (AND, OR, NOT, etc.) are needed to compute a function; "constant depth" means the number of layers does not grow with input size.
- AC^0: constant-depth classical circuits with unbounded fan-in AND/OR gates and NOT gates.
- AC^0[p]: AC^0 plus gates that report whether a count of ones is divisible by a prime p (MOD_p gates).
- QNC^0: constant-depth quantum circuits built from local gates.
- Relation problem: a task where many outputs are acceptable for each input, and the answer is checked rather than uniquely computed.
- Razborov-Smolensky: a classical lower bound showing certain modular-counting functions cannot be well approximated by AC^0[p] circuits.
- Unconditional separation: proven without relying on unproven complexity assumptions. · level: research-level

<details><summary>Original abstract</summary>

Constant-depth quantum circuits can solve relation problems that their classical counterparts provably cannot solve. Until now, the strongest complexity-theoretic separation for $QNC^0$-circuits was against $AC^0$, the class of constant-depth, polynomial-size classical circuits composed of unbounded fan-in AND and OR gates, as well as NOT gates. The classical lower bounds in all demonstrations of that separation rely on random restrictions and switching lemmas. Here we extend these separations to $AC^0[p]$, the class obtained by augmenting $AC^0$ with unbounded fan-in $MOD_p$ gates. In a first result, we give, for each prime $p$, a relation problem that $QNC^0$-circuits over a fixed finite gate set can solve with probability at least 99/100, but that cannot be solved by $AC^0[p]$-circuits with probability at least 2/3. The validity of a proposed solution can nevertheless be checked in $AC^0[p]$. The classical hardness is proven by deriving a contradiction with the fundamental lower bound by Razborov-Smolensky that $MOD_6$ cannot be approximated by $AC^0[p]$-circuits for any prime $p$. In a second result, we apply the polynomial-approximation method behind this lower bound. Using known fault-tolerant techniques, this yields a separation between $AC^0[2]$ and noisy 2D-local $QNC^0$-circuits. Since no lower bounds comparable to those of Razborov-Smolensky are known for even slightly stronger models such as $AC^0[6]$, extending this unconditional quantum advantage to such models will require a breakthrough in classical circuit complexity.

</details>

## Programming languages and formal methods

### [From Software Engineer to Vibe Coder: How LLMs are Redefining Computer Programming](https://arxiv.org/abs/2612.14747)
*Tailia Malloy, Tegawend\'e F. Bissyand\'e* · `cs.SE` · arXiv:2612.14747v1 · relevance 0.15

- **In one sentence**: A perspective article arguing that multi-modal LLM coding agents differ in kind from earlier programming tools, and proposing the Cognitive Software Engineering (CogSE) framework, which grounds AI coding tools in cognitive science via instance-based cognitive modeling.
- **In plain words**: Programmers have long been defined as people who reason analytically and understand logic, and that idea shapes how software engineers are trained and how teams work. This article argues that new AI coding agents, which can write programs from instructions, including the informal "vibe coding" style, change that picture more fundamentally than earlier tools such as high-level languages did. It lists the ways these agents differ from earlier tools and proposes a research agenda, CogSE, for studying them using ideas from cognitive science.
- **Why it matters**: Changes to who writes software raise open questions about security, maintainability, and who is accountable for code, and these affect education and team design. The text is a perspective piece without experiments, so its claims are arguments and a proposed agenda rather than demonstrated results.
- **Background needed**: - Software engineering: the work of designing, building and maintaining software.
- Large language model (LLM): an AI system trained on large amounts of text (and here, code) that generates human-like output.
- Multi-modal LLM: a model that handles more than one input type, such as text and images.
- Coding agent: an AI tool that writes, edits and runs code with some autonomy.
- Vibe coding: describing what you want in natural language and accepting AI-written code with little reading or checking of its internals.
- Cognitive science: the study of how people think, learn and reason, used here as a lens on how programmers and AI work.
- Instance-based modeling: explaining or predicting behaviour by comparing new cases to stored examples (the article's exact method is not detailed in the abstract). · level: intermediate

<details><summary>Original abstract</summary>

This perspective article reframes computer programming in response to multi-modal large language model (MLLM) coding agents. Past definitions of the programmer emphasized analytical reasoning, pattern recognition, and logical understanding, and these definitions shaped how software engineers are educated and how teams organize their work. Earlier shifts in software engineering, such as the move from machine code to high-level languages, changed which skills were valued, but they did not displace the human author of the program. We argue that MLLM coding agents are different in kind, not only in degree, and that the rise of vibe coding makes this difference clearly visible. Vibe coding has introduced new concerns about security, maintainability, and accountability. We propose the Cognitive Software Engineering (CogSE) framework that provides a novel research agenda by grounding AI coding tools in cognitive science. The concrete contributions of this article are an analysis of the dimensions along which MLLM coding agents differ in kind from earlier tools, and the CogSE framework itself, which operationalizes reasoning understanding prediction through instance-based cognitive modeling. The article is intended for researchers and practitioners working in software engineering education, automated program generation, and human-AI interaction.

</details>

### [Correcting Misconceptions About Quantum-Controlled Measurement](https://arxiv.org/abs/2612.14581)
*Ulrik de Muelenaere, Amr Sabry, Peter M. Kogge* · `cs.PL` · arXiv:2612.14581v1 · relevance 0.14

- **In one sentence**: The paper shows that an existing operational semantics for quantum-controlled measurement generalizes earlier denotational semantics (Bădescu–Panangaden and Ying) when parameters are chosen appropriately, and that the idempotent law "if q then S else S ≡ S" fails for quantum-controlled measurement, contrary to published claims.
- **In plain words**: In quantum programming, you may want an "if" statement whose condition is a quantum bit, so that both branches run in superposition. This paper looks at how such a construct behaves when a branch includes a measurement, which can break rules that hold for ordinary programs. The authors show that a recent formal rulebook for this case covers earlier approaches as a special setting, and that a common simplifying rule, that an if-statement with identical branches equals just running one branch, does not always hold.</plain>
<parameter name="why">Getting the meaning of quantum programs right matters for writing and verifying them correctly, and the paper corrects a claimed result in the literature. The text does not indicate wider practical consequences beyond this formal correction.
- **Background needed**: - Quantum bit (qubit): a unit of quantum data that can be in a superposition of 0 and 1.
- Superposition: a combination of several states at once; branches of a quantum-controlled "if" can run together.
- Measurement: reading a qubit, which yields a definite classical result and disturbs the quantum state.
- Denotational semantics: defining what a program means as a mathematical object.
- Operational semantics: defining what a program means by the step-by-step way it executes.
- Kraus decomposition: a standard mathematical way to describe a quantum operation or measurement as a set of operators.
- Idempotent law: a rule that doing something twice in a row gives the same result as doing it once; here, that an if-statement with identical branches can be replaced by one branch. · level: research-level

<details><summary>Original abstract</summary>

In a high-level quantum programming language, it is convenient to expose an if or case statement controlled on quantum data, so that the branches are executed in coherent superposition. The semantics for such a construct are relatively well understood when restricted to unitary branches, but its interaction with measurement introduces significant challenges. B\u{a}descu and Panangaden proposed a denotational semantics for quantum-controlled measurement based on Kraus decompositions, and Ying gave an equivalent formulation. Barsse et al. gave a denotational semantics based on coherent quantum operations, as well as an operational semantics. We show that this operational semantics is a generalization of the previous work, as a specific choice of parameters recovers the earlier semantics. Regardless of the semantics chosen, we investigate how quantum-controlled measurement violates classical intuitions. In particular, the idempotent law, that "if q then S else S" is equivalent to "S", does not hold in general, contrary to published results.

</details>

## Systems and networking

### [Verifying Distributed Systems with Self-Checking Workloads](https://arxiv.org/abs/2612.15270)
*Upamanyu Sharma, Joseph Tassarotti, M. Frans Kaashoek et al.* · `cs.DC` · arXiv:2612.15270v1 · relevance 0.18

- **In one sentence**: The paper proposes self-checking workloads, executable end-to-end test programs that assert properties like linearizability, as the top-level theorems for machine-checked proofs of Go distributed systems, with AI agents constructing the proofs via a framework called Holt.
- **In plain words**: Distributed systems, such as databases and coordination services that run across many machines, are very hard to get fully right because failures and timing differences can cause rare bugs. This paper proposes writing a correctness check as a program that drives the system with client requests and asserts that results look correct, which is about as easy to write as an ordinary end-to-end test. The authors use an AI-agent framework, Holt, to build formal proofs that such a program never fails, and report this for nine open-source systems, including the linearizability of etcd's production Raft library.
- **Why it matters**: It offers a practical way to state what "correct" means for complex systems without writing hard-to-read formal specifications, and the text says some code changes made to support the proofs were adopted by the systems' developers. Whether this scales beyond the nine systems and to other languages is not stated in the text.
- **Background needed**: - Distributed system: software spread across several machines that must agree despite crashes and lost messages.
- Formal verification: using mathematical proof, checked by a computer, to show a program meets a specification for all possible runs.
- Linearizability: a correctness condition saying concurrent operations appear to take effect one at a time, in an order consistent with real time.
- Raft: a widely used consensus protocol that keeps replicated copies of data in agreement; etcd is a production implementation.
- End-to-end test: a test that exercises the whole system from the outside, as a user would.
- Go: the programming language the framework targets.
- LLM / AI agent: a large language model that writes and checks code or proofs with limited human help. · level: research-level

<details><summary>Original abstract</summary>

Formal verification can establish the correctness of a distributed system across all executions, including concurrency, crashes, and network failures. While modern LLMs can write formal proofs with little human effort, formulating the right top-level theorems for complex systems remains challenging. We propose formulating correctness theorems for distributed systems using self-checking workloads (SCWs): executable programs that drive a system with client operations and assert end-to-end correctness properties, such as linearizability, on the results. Unlike traditional formal specifications, SCWs are as easy to write and understand as end-to-end tests, yet proving that an SCW never fails guarantees correctness across all concurrent interleavings, crashes, and network failures. Holt is our framework for using AI agents to automatically construct machine-checked proofs of SCW safety for Go distributed systems. Using Holt, we verified correctness properties for nine open-source production and research systems, including linearizability of etcd's production Raft library. Proving these theorems required several code changes to the systems, some of which have since been adopted by their developers.

</details>

### [Lauberhorn: Bypassing kernel bypass for flexible, ultra-low-overhead RPC](https://arxiv.org/abs/2612.14617)
*Pengcheng Xu, Sven Glinz, Jasmin Schult et al.* · `cs.OS` · arXiv:2612.14617v1 · relevance 0.09

- **In one sentence**: Lauberhorn proposes a cache-coherent smartNIC tightly integrated with the OS scheduler to cut RPC dispatch overhead while allowing request-granularity core reassignment, prototyped on a CPU-FPGA research platform.
- **In plain words**: Services in large data centers constantly send each other small remote requests, and handling those requests costs CPU time before any useful work happens. Production systems avoid some of this cost by bypassing the operating system's networking and pinning work to fixed cores, but that makes it hard to share cores flexibly. This paper describes Lauberhorn, a network card that works closely with the operating system's scheduler, and reports that on a research prototype it halves latency for small requests compared with kernel-bypass networking and reassigns cores faster than the state-of-the-art system Caladan.
- **Why it matters**: Per-request overhead matters at hyperscale because most requests are small, so savings in dispatch time could translate into lower cost and energy. The text is a paper abstract only, so the reported gains come from one prototype platform and their generality is not established here.
- **Background needed**: - RPC (remote procedure call): one program asking another, often on a different machine, to run a function and return the result.
- Kernel bypass: letting an application talk directly to the network card, skipping the operating system to save time.
- Core pinning: fixing a program to a particular CPU core so it does not move around.
- smartNIC: a network card with its own processing capability that can run logic beyond moving packets.
- Cache-coherent link: a connection that lets the card and CPU see the same memory state without explicit copying.
- CPU scheduler: the part of the OS that decides which work runs on which core and when.
- Tail latency: the slow end of response times (e.g., the 99th percentile), often what users notice most. · level: research-level

<details><summary>Original abstract</summary>

Remote procedure call (RPC) is the backbone of microservices and serverless computing. RPC systems suffer numerous CPU overheads, the data center tax, in addition to executing the desired remote function: CPU-NIC DMA costs, RPC dispatch, marshalling, and scheduler costs due to the need to colocate services. These overheads add latency, cost energy, and limit efficiency in hyperscale data centers, and disproportionately impact small requests -- the common case at hyperscale. In response, production systems use kernel-bypass networking and core pinning to avoid context-switch costs, trading flexibility and co-location for performance. Recent research tries to restore scheduling flexibility to these systems by dedicating CPU cores that re-balance core assignments based on queue observations. We take a radically different approach to low-latency networking with Lauberhorn, a cache-coherent smartNIC deeply integrated with the OS scheduler. Lauberhorn can reduce RPC dispatch to 3 CPU instructions through handler trampolines. Above this low-latency basis, Lauberhorn efficiently co-locates latency-sensitive applications, reassigning worker cores cooperatively according to OS-loaded NIC-side scheduling policies without requiring a dedicated CPU scheduling core. We prototype Lauberhorn on a cache-coherent CPU-FPGA research platform. For small requests, Lauberhorn shows half the latency of kernel-bypass networking yet allows scheduling at request granularity. Lauberhorn can also reassign cores on demand more than twice as fast as state-of-the-art systems like Caladan. Lauberhorn outperforms microsecond-level task schedulers both at median and tail for small requests while maintaining high flexibility, supporting complex RPC and non-RPC applications with specialized scheduling policies.

</details>

## Human-computer interaction

### [Critical Success Factors in Generative AI Implementation in Education: A Multi-Vendor Case Study Analysis](https://arxiv.org/abs/2612.14118)
*Anagi Gamachchi (Deakin Business School Deakin University, Melbourne, Australia) et al.* · `cs.CY` · arXiv:2612.14118v1 · relevance 0.08

- **In one sentence**: A qualitative multi-vendor case study of 78 published educational generative AI implementations that codes evidence against 18 literature-derived critical success factors, proposes three candidate education-specific factors, and organizes 21 factors into a three-layer architecture.
- **In plain words**: This paper looks at how schools and universities are putting generative AI tools (like chatbots) into use, and what seems to make those efforts succeed. The authors read 78 case-study write-ups that the big AI companies OpenAI, Anthropic, Microsoft, and Google Cloud published about education projects. They coded each case for factors that past research says matter, and found that evaluating impact, designing around users, and customising tools were the most often mentioned.
- **Why it matters**: Many institutions are adopting these tools quickly with little shared guidance, so a structured list of success conditions could help planners and policymakers. The evidence is vendor-published success stories, which tend to highlight positive outcomes, so the findings describe what vendors choose to report rather than independently verified results.
- **Background needed**: - Generative AI: software (such as large language model chatbots) that produces text, images, or code in response to prompts.
- Critical success factors (CSFs): conditions that research suggests are needed for a project to work well.
- Qualitative coding: reading documents and tagging passages by theme; "deductive" means starting from a preset list, "inductive" means letting new themes emerge from the text.
- Sensitivity analysis: rechecking whether results hold when key choices, such as the evidence threshold or which vendors are included, are changed.
- Vendor case studies: marketing-style reports published by a company about customers' projects, which are useful for detail but not independent evaluations. · level: intermediate

<details><summary>Original abstract</summary>

Generative artificial intelligence (GenAI) is being implemented rapidly across education, yet the conditions supporting successful, responsible, and sustainable implementation remain fragmented. This study examines critical success factors (CSFs) in 78 educational GenAI implementation cases published by OpenAI, Anthropic, Microsoft, and Google Cloud. Using hybrid deductive-inductive qualitative coding, we evaluated 18 literature-derived CSFs and identified additional education-specific conditions. Impact Evaluation, User-Centric Design, and Customisation were the most frequently evidenced established factors. Three candidate education-specific CSFs were identified: Pedagogical Alignment, Change Management and AI Readiness, and Accessible and Equitable Deployment. Sensitivity analyses showed that the leading patterns remained broadly stable across evidence thresholds and vendor compositions, although responsible implementation factors were less consistently disclosed. The study integrates the 21 CSFs into a three-layer architecture comprising Educational Value and Fit, Operational Embedding and Capability, and Responsible and Adaptive Sustainment, providing guidance for institutions, vendors, and policymakers.

</details>

### [AsymmAR: Effects of Asymmetric Augmented Reality Access in Co-located Collaboration](https://arxiv.org/abs/2612.14541)
*Michael Anderson, Rajas Kejriwal, Nelusa Pathmanathan et al.* · `cs.HC` · arXiv:2612.14541v1 · relevance 0.08

- **In one sentence**: A 24-participant study in which pairs solved tangram puzzles co-located, with AR overlay access either symmetric or asymmetric between partners, reports that AR sped up assembly even when only one partner had it, while changing communication, gaze, and engagement.
- **In plain words**: Augmented reality (AR) shows digital information over the real world, for example through smart glasses. This paper asks what happens when only one person in a two-person team can see the AR guide while the other sees only a paper poster. Twenty-four participants solved tangram puzzles (shape-fitting puzzles) in pairs under different access setups.
- **Why it matters**: Teams often will not all have the same equipment, so uneven access to information is a practical concern for workplaces and training. The text reports that AR helped speed in every condition, but also that communication, gaze, and engagement shifted, which the authors frame as challenges to solve. The text does not say how these findings would transfer to other tasks or settings.
- **Background needed**: - Augmented reality (AR): digital graphics overlaid on the physical world.
- Optical see-through display: smart glasses (here, a HoloLens 2) that let the wearer see the real room with graphics added.
- Co-located collaboration: people working together in the same physical space.
- Asymmetric vs. symmetric access: in asymmetric conditions only one partner has the AR guide; in symmetric ones both have it or both lack it.
- Tangram: a puzzle of flat geometric pieces that must be fitted into an outline.
- Gaze behavior: where people look, often used to infer attention during teamwork. · level: intermediate

<details><summary>Original abstract</summary>

Collaboration is a key application of augmented reality (AR) systems and has been extensively explored for both remote and co-located contexts. Especially in co-located collaboration, embedding information into the environment through AR can improve communication and efficiency. These benefits have been found in symmetric scenarios where everyone had access to AR. Asymmetric collaboration, where the access to AR content is limited, presents unique challenges arising from unequal access to information not present in symmetric scenarios. Nonetheless, this situation remains underexplored, and the impact of AR on communication, role definitions, and teamwork is unclear. To understand the effects of asymmetrical access to AR content, we conducted a user study with 24 participants solving tangram puzzles in pairs. Participants had to solve the task either with access to an AR outline of the puzzle shown on an optical see-through display (HoloLens 2) or only the outline on a poster on the wall. Participants solved the task in a symmetrical condition (both having no access to AR or both having access to AR) or an asymmetrical condition (only 1 partner having access to AR). Our findings show that AR always improved how fast participants assembled the puzzle, even in asymmetrical conditions. Additionally, access to AR overlays significantly affected communication, gaze behavior, and engagement of the participants, highlighting challenges that must be overcome to support smooth collaborations in asymmetric constellations.

</details>

## Information theory

### [Efficient Mismatch-Tolerant Coding for Model-Driven Compression](https://arxiv.org/abs/2612.14170)
*Aviv Adler, Jennifer Tang* · `cs.IT` · arXiv:2612.14170v1 · relevance 0.14

- **In one sentence**: The paper generalizes Probability Matching Interval Coding (PMATIC), a mismatch-robust entropy-coding framework, so that tighter theoretical bounds can guide design and parameter tuning for model-driven lossless compression.
- **In plain words**: When a learned model such as a large language model is used to compress data, the encoder and decoder must make identical predictions, but different machines can produce slightly different predictions, which can break decoding entirely. This paper builds on an existing method that tolerates such small prediction differences and proposes a generalized version that can use sharper theoretical results and be tuned more flexibly. The text reports that this yields substantial gains in compression efficiency and robustness, though the details of those gains are not given in the excerpt.
- **Why it matters**: Model-driven compression is an emerging use of predictive AI models, and reliability across hardware is a practical obstacle to it. The work may matter for anyone deploying learned compressors, but the excerpt gives no benchmark figures, so the size of the improvement is unverified here.
- **Background needed**: - Lossless compression: shrinking data so it can be restored exactly.
- Next-symbol prediction: a model guesses the probability of each next symbol; a coder (such as arithmetic coding) turns those guesses into short bit strings, with likely symbols costing fewer bits.
- Model non-determinism: the same model, with the same weights and input, can output slightly different probabilities on different hardware or software, so the decoder may diverge from the encoder.
- Bounded mismatch: the assumption that prediction differences stay within a known limit.
- Interval coding: a method that encodes a message as a sub-range of numbers between 0 and 1, narrowed by each symbol's probability. · level: research-level

<details><summary>Original abstract</summary>

A central insight in lossless data compression is the close connection between probabilistic next- symbol prediction and efficient sequence com- pression, whereby predictive models can be com- bined with classical coding techniques to achieve strong compression performance. Applying this approach with powerful modern learned mod- els, such as LLMs, has been shown to achieve markedly better compression than traditional techniques across a wide range of domains. However, significant practical challenges remain, including model non-determinism, in which a model produces different predictions on differ- ent machines despite identical parameters and in- puts; such mismatches between the encoder and decoder can lead to complete decoding failure. Probability Matching Interval Coding (PMATIC) was recently introduced as a drop-in framework for mismatch-robust coding and shown to enable reliable compression and decompression in the presence of bounded prediction mismatch (Adler & Tang, 2026). In this work, we present a gen- eralization of PMATIC that allows the incorpo- ration of tight theoretical results into the design and more flexible parameter optimization, result- ing in substantial improvements in compression efficiency and robustness.

</details>

### [Optimal compression for remote qubit gates](https://arxiv.org/abs/2612.14552)
*Yuxiang Yang, Jinzhao Wang* · `quant-ph` · arXiv:2612.14552v1 · relevance 0.12

- **In one sentence**: The paper determines the optimal leading-order communication cost (3 log2 n qubits with interleaved communication, (7/2) log2 n without) for compressing n parallel black-box queries to an unknown qubit gate U held by a remote party.
- **In plain words**: Two labs need to use a quantum device that performs an unknown operation on a quantum bit. One lab wants that device run many times, and the question is how little quantum information must be sent between the labs to make this happen. The paper gives the best possible amount of communication for this task, measured for large numbers of runs, under two settings: one where the labs can talk between runs and one where they cannot.
- **Why it matters**: Cutting the communication needed to run a remote quantum device matters for distributed quantum computing and sensing. The text gives only the headline cost results, so I cannot say how they would be applied in practice.
- **Background needed**: - Qubit: the quantum version of a bit, which can hold superpositions of 0 and 1.
- Qubit gate: a reversible quantum operation acting on one qubit, written U here.
- Black-box query: using a device that performs U without seeing how it works inside.
- Remote gate compression: packing many requested uses of a remote device into as little communication as possible.
- log2 n: the number of bits needed to label n items, so the cost grows slowly as n grows.
- "Leading-order cost": the main term of the cost as n becomes large, ignoring smaller terms.
- Interleaved communication: the two parties may exchange messages between successive uses of the device. · level: research-level

<details><summary>Original abstract</summary>

In quantum sensing or computing, it is a fundamental task for Alice, who holds an unknown input, to request the action of a quantum device from a remote party, Bob, with the goal of minimizing the total communication cost. We consider the task of remote qubit gate compression, where Alice's request is $n$ parallel queries of the device, which implements the same unknown qubit gate $U$ in each query, and Bob makes exactly $n$ black-box queries to $U$. We show that the optimal leading-order cost is $3\log_2 n$ qubits when the laboratories can communicate in between queries and $(7/2)\log_2 n$ otherwise.

</details>

## High-energy theory and gravity

### [Three-dimensional self-avoiding walks, restriction and conformal field theory](https://arxiv.org/abs/2612.14802)
*Denis Bernard* · `cond-mat.stat-mech` · arXiv:2612.14802v1 · relevance 0.14

- **In one sentence**: The paper uses the restriction property of self-avoiding walks in three dimensions to derive a conjectured boundary operator product expansion constraint, with the stress tensor as the leading boundary field, and tests the resulting angular exponent with cubic-lattice Monte Carlo simulations.
- **In plain words**: The paper studies random paths that are not allowed to cross themselves, drawn from one point on the edge of a ball to another point on the edge. It shows that a basic property of these paths, that conditioning them to avoid a region is the same as deleting that region, can be written in the language of quantum field theory. The authors conjecture a specific rule for how often such a path passes near the centre of the ball, and computer simulations of the paths give an exponent of 3.00 ± 0.01 that agrees well with that rule.
- **Why it matters**: The work links a classic problem in polymer and statistical physics to conformal field theory, a framework that constrains many critical systems. It is a conjecture supported by simulation rather than a proof, so its broader significance depends on whether the field-theory argument extends beyond this case.
- **Background needed**: - Self-avoiding walk: a random path (like a polymer chain) that never revisits a site.
- Restriction property: conditioning a walk to avoid a set is equivalent to removing that set from the domain.
- Conformal field theory: a quantum field theory with symmetry under angle-preserving transformations, used to describe critical phenomena.
- Operator product expansion (OPE): a way of writing the product of two field operators as a sum of simpler operators, with the stress tensor being a central one.
- Stress tensor: the field associated with energy and momentum flow, here appearing at the boundary.
- Monte Carlo simulation: estimating probabilities by generating many random samples on a computer lattice.
- Critical exponent: a power-law exponent describing how a probability scales with angle or distance. · level: research-level

<details><summary>Original abstract</summary>

The restriction property of self-avoiding walks (SAW) --- conditioning a walk to avoid a subset of its domain is equivalent to removing that subset --- holds in any dimension. We translate it into field theory and show how it constrains operator product expansions (OPE): conditioning the walk to visit infinitesimal boundary regions is implemented by the stress tensor, which therefore appears as the leading non-trivial field in boundary OPEs. In three dimensions this leads us to conjecture that the probability that a chordal SAW in the unit ball, from the north pole to a boundary point at polar angle $\theta$, visits a small ball at the centre behaves as $|\sin(\theta/2)|^3$. Monte Carlo simulations on the cubic lattice give the angular exponent $3.00\pm0.01$ and show good agreement with the conjectured $\theta$-dependence. Moving the small ball away from the centre provides a test of conformal invariance, and the simulations support the conformally covariant extension of the prediction.

</details>

### [Black Hole Optical Expansion Induced by Nonmetricity in Mimetic Eddington-Inspired Born-Infeld Gravity](https://arxiv.org/abs/2612.14502)
*Zi-Chao Lin, Hao Yu, Jin Li* · `gr-qc` · arXiv:2612.14502v1 · relevance 0.14

- **In one sentence**: The paper argues that mimetic Eddington-inspired Born-Infeld gravity lets vacuum (matter-free) neutral black holes show a nonmetricity-induced expansion of their shadow and photon ring, and forecasts whether horizon-scale telescopes could detect it.
- **In plain words**: The paper studies whether a modified theory of gravity could make black holes look slightly larger on the sky. In the standard version of this theory, the effect needs matter around the black hole, so it vanishes for the empty black holes that are most realistic. The authors add a "mimetic" twist that keeps a nontrivial structure even in empty space, and they report that this shifts the light ring and the innermost stable orbit outward.
- **Why it matters**: It tests whether black hole images from telescopes such as the Event Horizon Telescope can probe alternative gravity theories. The text's own forecast is that the effect is probably too small to see with present parameters, with a bound about 12 orders of magnitude below collider limits, so its observational relevance looks limited.
- **Background needed**: - General relativity describes gravity as the curvature of spacetime; many alternative theories modify this.
- Eddington-inspired Born-Infeld (EiBI) gravity is one such modification, adding a second geometric object (an affine connection) that can differ from the metric; the mismatch is called "nonmetricity".
- Mimetic gravity is a variant that adds an extra scalar field constraint, which the paper uses to get vacuum effects.
- The black hole "shadow" is the dark region seen against glowing gas; the "light ring" is the photon orbit that sets its edge, and the "innermost stable circular orbit" (ISCO) is the closest stable orbit for matter.
- Ray tracing numerically follows light paths to build a simulated image; the EHT, ngEHT and BHEX are present or proposed telescope arrays.
- Born-Infeld corrections are small nonlinear terms borrowed from a field theory, here treated to leading order in a low-curvature approximation. · level: research-level

<details><summary>Original abstract</summary>

In Eddington-inspired Born-Infeld (EiBI) gravity, the expansion of the black hole shadow serves as an observational signature of nonmetricity. In the standard EiBI formulation, however, this effect requires external matter sources, vanishing for astrophysically realistic neutral vacuum black holes. Here, we show that mimetic EiBI gravity sustains a nontrivial affine structure in vacuum, enabling the nonmetricity-induced expansion around neutral black holes. Within the low-curvature approximation, the leading Born-Infeld corrections was found. We demonstrate that the coupling between matter fields and the affine connection modifies particle trajectories, resulting in an outward displacement of the circular orbits and an overall expansion of the optical appearance. Numerical ray-tracing with thin-disk emission models reveals that this coupling shifts both the light ring and the innermost stable circular orbit outward, producing an overall enlargement of the shadow that persists across different disk cutoffs. Using 12 supermassive black hole candidates, we forecast the sensitivity limits for the EHT, ngEHT, and BHEX, yielding a detectable upper bound of $M_{\text{BI}}^{~}\lesssim10^{-30}_{~}\,\text{TeV}$. This threshold lies roughly 12 orders of magnitude below collider constraints, indicating that the effect is unlikely to be resolved by the horizon-scale observations within the present parameter space.

</details>

## Statistical physics

### [Scaling properties of measurement-induced phase transitions in one-dimensional free Majorana systems](https://arxiv.org/abs/2612.13997)
*Bo Fan, Igor Poboiko, Alexander D. Mirlin* · `quant-ph` · arXiv:2612.13997v1 · relevance 0.17

- **In one sentence**: Numerical and nonlinear sigma model analysis of measurement-induced phase transitions in a monitored Majorana chain, reporting critical exponents for a class D (measurement-only) and a class DIII (unitary plus measurement) transition, and mutual-information fluctuations at these points.
- **In plain words**: The paper studies a simulated chain of quantum bits that evolve under a fixed interaction while being continuously measured. Depending on how strong the measurements are, the chain either keeps its quantum entanglement spread across the system or settles into a localized state with little entanglement, and the paper looks closely at the boundary between these regimes. The authors compare simulations of chains up to 2048 sites with theoretical predictions from a field-theory mapping and report how the boundary behaves.
- **Why it matters**: The transitions are reported to have critical exponents clearly larger than those of the familiar 2D Anderson (disorder-driven) transition, which the authors tie to a difference in universality class. The text presents this as a numerical and theoretical comparison; it does not show practical applications, and the link to the quantum Hall transition is stated as a similarity rather than an established identity.
- **Background needed**: - Measurement-induced phase transition: in a quantum system that is repeatedly measured, entanglement can switch from growing with system size to staying small as measurement strength increases.
- Entanglement entropy: a measure of how strongly the parts of a system are quantum-correlated; "area-law" means it stays roughly constant with size.
- Majorana fermions: special particles whose behavior is described by a simplified "half" of a normal fermion; the chain is built from them.
- Symmetry classes (D, DIII): labels from random-matrix theory that sort systems by their symmetries and topology.
- Critical exponent ν: describes how the correlation length diverges near the transition.
- Nonlinear sigma model: a field theory used to describe large-scale behavior near such transitions.
- Anderson localization and quantum Hall transitions: disorder-driven transitions in electron systems that serve as reference points.
- Mutual information: a measure of the information shared between two parts of a system. · level: research-level

<details><summary>Original abstract</summary>

We explore the measurement-induced phase transitions (MIPTs) in a Majorana-chain model involving unitary evolution with a nearest-neighbor coupling $J$ and monitoring implemented via a quantum state diffusion protocol. The numerically obtained phase diagram and scaling of observables are consistent with analytical predictions using the mapping to the nonlinear sigma model (NLSM) theory. For $J\ne 0$, the problem belongs to symmetry class DIII and exhibits ``metal-insulator'' transitions between a phase with the half-chain entanglement entropy growing as $\ln^2 L$ (where $L$ is the chain length), and two topologically distinct area-law phases. In the measurement-only limit ($J=0$), the model is in symmetry class D, and there is a direct transition between the topologically distinct localized phases. This transition bears similarity with the conventional (class-A) quantum-Hall transition in two-dimensional (2D) disordered systems. Performing numerical simulations for system lengths up to $L=2048$, we determine scaling properties at these MIPTs, including the critical exponents $\nu$ of the correlation (localization) length and the multifractal spectra characterizing fluctuations of the two-point correlation function. We find $\nu \simeq 1.80$ for the quantum-Hall-like transition in class D and $\nu \simeq 2.4$ for the MIPT in class DIII. They are substantially larger than corresponding 2D Anderson-transition exponents, which demonstrates a difference in universality classes, with an increase in $\nu$ from the $R\to 0$ replica limit for Anderson transitions to the $R\to 1$ replica limit for MIPTs. Further, we study fluctuations of the mutual information of two disjoint subsystems, which exhibit scale invariance at MIPTs, scaling related to Kardar-Parisi-Zhang physics in the localized phases, and behavior akin to universal conductance fluctuations in the delocalized phase.

</details>

### [Distinguishability Geometry of Phase Transitions: A Structural Theory from First Principles](https://arxiv.org/abs/2612.13704)
*A. M. Tishin* · `cond-mat.stat-mech` · arXiv:2612.13704v1 · relevance 0.16

- **In one sentence**: The paper proposes a "Distinguishability Geometry" framework that defines phases as connected components of an accessibility structure among neighboring states and transitions as discontinuous changes in its invariants, and it reports a preliminary paraffin experiment with three sensor assemblies.
- **In plain words**: The paper asks whether phase transitions, such as water freezing, can be described without first assuming an order parameter (a quantity that measures how ordered a system is) and a smooth free energy, as standard Landau theory does. The authors build a geometric framework based on which neighboring states can be told apart by admissible procedures, and they report one small test: nine melting-and-freezing cycles of paraffin wax monitored by three resistive sensors. The sensors gave statistically indistinguishable crystallization durations but consistently different boundary temperatures.
- **Why it matters**: The work is a theoretical proposal with a single, thinly described experimental check, so its significance is not established by the text. It may connect to foundational questions about how measurement choices shape what counts as a phase, but the text itself does not show that the framework yields new predictions that conventional theory cannot.
- **Background needed**: - Phase transition: a change of state, such as melting or freezing, where properties change abruptly.
- Landau theory: the standard description of transitions using an order parameter and a smooth free energy.
- Order parameter: a number that is zero in one phase and nonzero in an ordered phase (e.g., magnetization).
- Symmetry breaking: when a system settles into a state that is less symmetric than the laws governing it.
- Automorphism group: the set of structure-preserving relabelings of a mathematical object.
- Finite-size scaling: how measured transition behavior changes with the size of the sample.
- Resistive sensor: a temperature sensor whose electrical resistance changes with temperature. · level: research-level

<details><summary>Original abstract</summary>

Landau theory provides the standard phenomenological description of phase transitions but assumes, rather than derives, the existence of an order parameter, analyticity of the free energy near the transition, and observer-independence of the transition temperature. We develop a Distinguishability Geometry (DG) framework in which physically admissible procedures define an accessibility structure for neighboring states. A phase is identified with a connected component of this structure, and a transition occurs when at least one of its structural invariants changes discontinuously. This Structural Phase Criterion unifies conventional symmetry-breaking transitions, topological transitions, and other structurally realized changes without postulating a predetermined order parameter. The Landau order parameter emerges from the automorphism group of the distinguishability category, while the conventional Landau description is recovered in the macroscopic observer-independent limit. The framework predicts threshold-dependent transition temperatures, apparatus- and protocol-dependent finite-size scaling, and structural magnetic endpoints under pressure. As a first dedicated test, nine thermal cycles of paraffin were monitored simultaneously by three resistive sensor assemblies. They yielded statistically indistinguishable crystallization durations but reproducibly different boundary temperatures, with the same sensor ordering in every cycle and persistence at common boundary times. The finite crystallization width is expected independently of DG; whether the sensor-dependent temperatures contain a DG contribution beyond

</details>

## Condensed matter

### [Triplet Pairing in an Altermagnetic Hubbard Model for Ultracold Atoms](https://arxiv.org/abs/2612.14288)
*Tao Cheng, Wei-Jian Liang, Jian-Jian Miao et al.* · `cond-mat.supr-con` · arXiv:2612.14288v1 · relevance 0.22

- **In one sentence**: Using a random-phase approximation study of an altermagnetic Hubbard model proposed for ultracold atoms, the paper finds that spin-triplet p-wave pairing can dominate over singlet pairing in a finite parameter window, with the competition controlled by Fermi-surface evolution toward a Lifshitz transition.
- **In plain words**: The paper studies how atoms in a certain magnetic-like lattice might pair up to flow without resistance, a state called superfluidity. The authors report that, for some settings, the paired atoms prefer a "triplet" arrangement (spins lined up together) over the usual "singlet" one. They link this choice to how the shape of the electron or atom energy pockets changes as they shrink, which shifts the magnetic fluctuations that drive the pairing.
- **Why it matters**: The text suggests tuning the Fermi-surface shape as a way to control which pairing state forms, and it points toward topological triplet superfluids in ultracold atoms. Whether these candidate states are realized experimentally is not established by the text; it is a theoretical proposal.
- **Background needed**: - Superfluidity: a state where particles pair up and flow without friction.
- Hubbard model: a simple lattice model of particles hopping between sites and interacting on the same site.
- Ultracold atoms: atoms cooled near absolute zero and held in optical lattices, used as controllable quantum simulators.
- Altermagnet: a magnetic order with alternating spin patterns that is not simply ferromagnetic or antiferromagnetic.
- Random-phase approximation (RPA): a standard approximation for estimating how fluctuations drive pairing.
- Singlet vs triplet pairing: singlet pairs have opposite spins; triplet pairs have parallel spins and an orbital angular momentum (p-wave here).
- Fermi surface and Lifshitz transition: the boundary between occupied and empty momentum states; a Lifshitz transition is when the pocket topology changes, e.g. a pocket vanishes.
- Topological superfluid: a paired state whose quantum properties are protected by a topological invariant, such as the Z_2 index in class DIII. · level: research-level

<details><summary>Original abstract</summary>

We study pairing in an altermagnetic Hubbard model proposed for ultracold atoms within the random-phase approximation. We find that diagonal-bond spin-triplet p-wave pairing dominates over singlet pairing in a finite parameter regime. This competition is governed by Fermi-surface evolution: as the {\alpha} pockets shrink toward the Lifshitz transition, the dominant wave vector of the magnetic response shifts toward {\Gamma} in the folded Brillouin zone, increasing the relative importance of small-momentum altermagnetic fluctuations. Near the magnetic instability, these fluctuations favor triplet pairing. The leading triplet channel belongs to the two-dimensional Eu representation, which supports two topologically distinct candidate configurations: a chiral state with |C_tot| = 6 and a helical state with a nontrivial Z_2 invariant in class DIII, {\nu}_DIII = 1. Our results establish Fermi-surface evolution as a means to control pairing and point to topological triplet superfluidity in ultracold atoms.

</details>

### [Electron correlation effects on the intrinsic anomalous Hall and Nernst effect](https://arxiv.org/abs/2612.14459)
*Takuya Matsumoto, Takashi Koretsune* · `cond-mat.str-el` · arXiv:2612.14459v1 · relevance 0.15

- **In one sentence**: The paper develops a Green's-function plus dynamical mean-field theory approach to compute intrinsic anomalous Hall and Nernst conductivities in correlated electron systems, tests it on the Haldane-Hubbard model, and examines when the Mott relation between Nernst response and chemical-potential derivative of Hall response holds.
- **In plain words**: Electrons moving through a crystal can produce a sideways voltage (Hall effect) or a sideways voltage from heat flow (Nernst effect) even without an external magnetic field, and these effects depend on the quantum shape of the electron bands. This paper builds a new calculation method that also accounts for strong electron-electron interactions, which standard band-based methods cannot handle systematically. Tested on a simple model of interacting electrons, the authors find that a common rule linking these effects to how the current changes with chemical potential can fail in strongly interacting cases, while a generalized version of the rule still holds.
- **Why it matters**: Strong electron interactions are central to frustrated lattices and twisted multilayer materials, where these transverse transport effects are used to probe electronic topology. The text suggests the method and the Mott-relation result offer guidance for interpreting such measurements, but it does not show experimental comparisons, so the practical impact is not established here.
- **Background needed**: - Anomalous Hall effect: a transverse voltage from current in a magnet, without an applied magnetic field, arising from the electrons' band geometry (Berry curvature).
- Anomalous Nernst effect: the analogous transverse voltage produced by a temperature gradient.
- Band topology: a mathematical classification of how electron energy bands are twisted over momentum space, which sets these transport responses.
- Mott relation: an approximate link between thermoelectric response and how conductivity changes with chemical potential (electron filling level).
- Electron correlations: interactions between electrons that a simple band picture misses; strongly correlated systems are where it matters most.
- Dynamical mean-field theory (DMFT): a standard method that approximates strong local electron interactions by a self-consistent impurity problem.
- Haldane-Hubbard model: a toy lattice model combining a topological band structure (Haldane model) with on-site electron repulsion (Hubbard term). · level: research-level

<details><summary>Original abstract</summary>

Recent progress on frustrated lattice systems and twisted multilayer systems has highlighted the importance of the interplay between electron correlations and electronic band topology in transport phenomena. However, theoretical analyses of anomalous Hall conductivity (AHC) and anomalous Nernst conductivity (ANC) are commonly based on the Bloch-wavefunction representation, which cannot systematically incorporate correlation effects. Here, we develop a Green's-function-based approach combined with dynamical mean-field theory (DMFT) for calculating the intrinsic AHC and ANC in correlated systems. By employing a recently proposed finite-temperature formulation of orbital magnetization, we efficiently include the magnetization-current correction required for the ANC. We apply the method to the Haldane-Hubbard model and demonstrate its validity in the noninteracting limit as well as its applicability to correlated regimes. We find that the conventional Mott relation based on the chemical-potential derivative of the AHC can break down in interacting systems, whereas the generalized relation between the ANC and the corresponding spectral Hall conductivity remains valid. These results provide useful guidance for discussing the Mott relation for transverse transport in strongly correlated electron systems.

</details>

## Particle physics

### [Non-Abelian Vector Dark Matter via an Axion Portal](https://arxiv.org/abs/2612.14546)
*Fatemeh Afzalzadeh, Sepehr Hassanabadi, Sara Khatibi* · `hep-ph` · arXiv:2612.14546v1 · relevance 0.21

- **In one sentence**: A theoretical study proposing that dark matter consists of mass-degenerate non-Abelian SU(2)_R gauge bosons from a hidden sector, coupled to Standard Model particles only through an axion-like particle portal, with relic abundance via thermal freeze-out and a survey of indirect, collider, beam-dump, and cooling constraints.
- **In plain words**: This paper asks whether dark matter, the unseen mass holding galaxies together, could be made of particles from a hidden sector that talks to ordinary matter through a single light particle called an axion-like particle. The authors assume these hidden particles were in thermal equilibrium in the early universe and check whether the amount left over today matches what is observed. They then test the remaining allowed settings against several existing experimental and astrophysical limits.
- **Why it matters**: Dark matter has not been detected directly, so models that explain the observed abundance while surviving current limits are a live area of study. The text does not show whether this framework will be tested or confirmed, and it is a theory proposal rather than an observation.
- **Background needed**: - Dark matter: invisible matter inferred from its gravitational effects; its particle identity is unknown.
- Hidden sector: a set of particles that interact with ordinary matter only weakly or through a narrow channel.
- Gauge bosons: force-carrying particles, like photons; SU(2) is a specific symmetry group that defines their interactions. Non-Abelian means the carriers interact with each other.
- Axion-like particle (ALP): a hypothetical light, spin-zero particle; here it acts as the "portal" linking the two sectors.
- Thermal freeze-out: dark matter particles are produced and destroyed in the hot early universe until expansion dilutes them and their numbers stop changing; the leftover amount is the relic abundance.
- Direct detection, indirect detection, collider, beam-dump, and stellar cooling searches: different experimental ways of looking for or ruling out such particles.
- Mass-degenerate: the candidate particles have equal masses. · level: research-level

<details><summary>Original abstract</summary>

We investigate a multi-component dark matter framework featuring a non-Abelian $SU(2)_R$ hidden sector that communicates with the Standard Model (SM) via an axion-like particle (ALP) portal. In this construction, the massive $SU(2)_R$ gauge bosons are mass-degenerate and serve as viable dark matter candidates. Because ALP interactions with SM fermion fields are loop-induced and suppressed by the symmetry-breaking scale $f_a$, the model naturally evades stringent direct detection limits. Assuming thermal equilibrium in the early universe, we evaluate dark matter production via the thermal freeze-out mechanism and demonstrate that the observed relic abundance can be successfully reproduced across a wide range of dark matter and ALP masses. Finally, we confront the viable parameter space with a comprehensive set of constraints from indirect detection, terrestrial collider searches, beam-dump experiments, and astrophysical cooling bounds, identifying promising near-resonant and unexcluded windows.

</details>

### [Regarding the Nature of Neutrinos and Quantum Magic](https://arxiv.org/abs/2612.14439)
*Hieu The Pham, Martin Spinrath* · `hep-ph` · arXiv:2612.14439v1 · relevance 0.17

- **In one sentence**: A study asks whether producing Dirac or Majorana neutrinos in a simplified early-Universe setup generates more "quantum magic" (a measure of computational complexity), finding that Dirac neutrinos carry much less magic for realistic parameters.
- **In plain words**: Neutrinos are tiny, nearly massless particles, and physicists do not yet know whether they are "Dirac" or "Majorana" particles, which differ in whether a neutrino is its own antiparticle. This paper looks at a quantity called "magic", which measures how computationally complex a quantum state is, and asks whether the early Universe would produce more of it for one type than the other. The authors report that, for realistic parameter values, Dirac neutrinos are associated with much less magic.
- **Why it matters**: The idea that nature might favour simpler, less complex quantum states is a speculative hint rather than an established principle, so the result should be read as exploratory. It may matter for how physicists think about the neutrino question and about links between quantum information and particle physics, but the text alone does not show how far that connection goes.
- **Background needed**: - Neutrinos: nearly massless, electrically neutral particles produced in nuclear reactions and the early Universe.
- Dirac vs Majorana: a Dirac neutrino is distinct from its antiparticle; a Majorana neutrino is its own antiparticle. Which one neutrinos are is an open question.
- Quantum magic (non-stabilizerness): a measure of how far a quantum state is from simple, easily simulated states; higher magic means more computational complexity.
- Early-Universe production: the idea that particles were created in the hot, dense conditions just after the Big Bang, here studied in a simplified model.
- The text is a short abstract only; methods, numbers and the exact definition of "realistic parameters" are not given. · level: research-level

<details><summary>Original abstract</summary>

The question if neutrinos are Dirac or Majorana fermions is an open issue. Recently, there have been hints that Nature might prefer parameters which are computationally less complex which can be measured in terms of a quantity called magic. In this paper we discuss the question if the production of Dirac or Majorana neutrinos in a simplified setup motivated by the early Universe leads to more magic. For realistic parameters Dirac neutrinos are associated with much less magic.

</details>

## Nuclear physics

### [A Fractional Power Law for Binary Neutron Star Tides](https://arxiv.org/abs/2612.14179)
*Hisham Anwer* · `nucl-th` · arXiv:2612.14179v1 · relevance 0.15

- **In one sentence**: The paper derives a fractional power-law scaling for the binary tidal contrast near a sharp phase transition in dense neutron-star matter, with the onset coefficient fixed by the threshold star and the density jump, and checks it against two SFHo sequences.
- **In plain words**: Neutron stars are extremely dense stellar remnants, and when two of them orbit each other, they stretch one another by tides; how easily they stretch depends on what their interior is made of. This paper looks at a hypothetical sudden change in the interior's matter, which would make two linked changes in tidal stretching as the pair's mass increases. The authors find a formula for how the size of this effect grows near the point where the two stars have equal masses, and they report that independent numerical calculations match their predicted coefficient to within 0.30% for two model equations of state.
- **Why it matters**: Tidal deformability in neutron star mergers is one of the signals gravitational-wave detectors can measure, so a predicted signature of a phase transition could in principle be searched for. The text does not show how far the result carries beyond the two model sequences, so its practical relevance to real observations is unclear.
- **Background needed**: - Neutron star: a collapsed star about 1.4 times the Sun's mass packed into roughly 20 km across.
- Tidal deformability: how much a star's shape is stretched by a companion's gravity; a measure of how squishy its interior is.
- Equation of state: the rule relating pressure and density inside a star; SFHo is one specific model of it.
- Phase transition: a sudden change in the state of matter, like water freezing, here possibly at very high density in the core.
- Chirp mass and mass ratio: combinations of the two stars' masses that set the binary's inspiral signal; the symmetric mass ratio eta is 0.25 when the masses are equal and smaller when they are unequal.
- Fractional power law: a relation where the output scales with a non-whole exponent, here 3/4 of the mass-asymmetry measure.
- Curvature estimator: a numerical way of locating sharp bends in a curve computed at two mass steps. · level: research-level

<details><summary>Original abstract</summary>

A sharp phase transition in dense matter predicts two linked crossings in the tidal deformability of a neutron star binary. At fixed mass ratio the heavier star reaches the threshold first as the chirp mass increases, followed by the lighter star. We derive the stellar law behind this pattern on a connected stable branch. Comparing stars at the same gravitational mass removes the regular shift along the dilute sequence and leaves a tidal contribution cubic in the core radius. For a nonzero coefficient, the residual grows as the three halves power of the mass excess above threshold. The threshold star and the density jump fix the coefficient and thereby fix both crossing amplitudes. As the crossings approach equal masses, the binary tidal contrast at the threshold chirp mass scales as $(1-4\eta)^{3/4}$ for a nonzero onset coefficient, where $\eta$ is the symmetric mass ratio. Independent integrations recover the predicted coefficient within $0.30\%$ for two SFHo sequences. A curvature estimator at two mass steps resolves both sharp crossings and quantifies their suppression by pressure rounding.

</details>

### [Electromagnetic probes from jet-medium interactions in heavy-ion collisions](https://arxiv.org/abs/2612.14079)
*Gojko Vujanovic* · `nucl-th` · arXiv:2612.14079v1 · relevance 0.15

- **In one sentence**: The paper proposes a higher-twist calculation of photon emission from jet-medium interactions at O(e²g_s²) that includes Glauber gluon and Glauber quark rescatterings, to probe flavor hydrodynamization, and introduces the JETSMITH Monte Carlo event generator with first vacuum results.
- **In plain words**: When heavy nuclei collide at very high energies, they briefly form a hot, dense soup of quarks and gluons, and energetic particle showers (jets) pass through it. This paper proposes a way to use photons (particles of light) produced when those jets interact with the soup to learn how the soup's quark and gluon population settles down over time. It also describes a new simulation tool, JETSMITH, and reports first results from it in vacuum, meaning without the medium.
- **Why it matters**: Photons escape the collision almost unchanged, so they could offer a window into the early stages of the medium that other signals cannot show. The text is a proposal and groundwork paper, so its usefulness depends on later comparisons with experimental data, which the text does not report.
- **Background needed**: - Heavy-ion collisions: nuclei smashed at near light speed to create quark-gluon plasma (QGP), a short-lived hot fluid.
- Jets: sprays of particles from a high-energy quark or gluon, used as probes of the medium.
- Photons: electromagnetic probes that leave the medium without strong interaction, so they carry information about where they were made.
- Glasma: an early, strongly colored field state before the medium becomes a fluid.
- Flavor hydrodynamization: the process by which different quark types (flavors) come into equilibrium in the medium.
- Glauber scattering: multiple soft momentum exchanges between a fast particle and the nuclear medium.
- Higher twist and next-to-leading twist: a systematic expansion used to calculate how jets lose energy and radiate in a medium.
- Monte Carlo event generator: a simulation program that produces random, physics-based collision events for comparison with data. · level: research-level

<details><summary>Original abstract</summary>

Modern simulations of relativistic heavy-ion collisions describe the nuclear medium using a multi-stage approach. Photons produced from jet-medium interactions can be used to constrain flavor hydrodynamization, thus exposing the dynamics of quark occupation number as the medium transitions from early-time Glasma to the viscous QGP fluid. A comprehensive calculation of electromagnetic radiation from jet-medium interactions at $O(e^2 g^2_s)$ and at next-to-leading twist, incorporating both Glauber gluon and Glauber quark scatterings with the nuclear medium, is proposed to study flavor hydrodynamization. Photon production from underexplored jet-medium transport coefficients associated with Glauber quark interactions is also presented. Thus, the necessary groundwork is in place to enable a new Monte Carlo event generator called JETSMITH (Jet and Electromagnetic Tomography in Strongly interacting Medium Inferred Through Higher-twist), to study jets in nuclear matter. First results of JETSMITH in the vacuum are also presented.

</details>

## Quantum information and computing

### [Exploiting Network Dynamics for Distributed Quantum Sensing via Cyclic Causal Routing](https://arxiv.org/abs/2612.14806)
*Binke Xia, Yuxiang Yang* · `quant-ph` · arXiv:2612.14806v1 · relevance 0.18

- **In one sentence**: The paper proposes a cyclic causal routing protocol that treats inter-node propagation and routing geometry in a distributed quantum sensor network as a metrological resource, and reports scaling results under unitary, dissipative and diffusive propagation.
- **In plain words**: Distributed quantum sensors are devices spread across several locations that work together to measure something very precisely. Usually, the way signals travel between these sensors is treated as a nuisance or ignored, and the sensors are linked mainly through shared quantum entanglement. This paper argues that the movement of signals through the network can itself be used to improve measurement, and describes a specific routing scheme that does this.
- **Why it matters**: It suggests a new kind of resource for quantum sensing networks beyond entanglement, which may matter for near-term devices. The text is an abstract only, so the practical scope, assumptions, and how far the claimed advantages hold outside the paper's model are not yet clear.
- **Background needed**: - Quantum sensing: using quantum states (superposition, entanglement) to measure quantities like fields or phases more precisely than classical methods allow.
- Distributed quantum sensing: several sensors at different locations cooperating on one measurement.
- Entanglement: a correlation between quantum systems that can boost measurement precision; the "entanglement-based benchmark" is the best performance achievable with it.
- Scaling with sensor number: how precision improves as more sensors are added; "exponential" and "polynomial" describe different growth rates.
- Unitary, dissipative and diffusive propagation: ideal lossless transfer of quantum information, transfer with energy loss, and transfer with random spreading/noise.
- NISQ: "noisy intermediate-scale quantum," the current era of imperfect quantum hardware with modest qubit counts. · level: research-level

<details><summary>Original abstract</summary>

Traditionally, distributed quantum sensing (DQS) focuses on using multipartite entanglement to surpass classical precision limits. By contrast, the network dynamics, including inter-node propagation and routing geometry, is either neglected or regarded as detrimental. Here, we establish network dynamics itself as a metrological resource for DQS. We identify a cyclic causal routing protocol as the key to activate the metrological power of network dynamics. Under suitable unitary propagation, the protocol attains optimal exponential scaling of accessible metrological information with the number of sensors. Under noisy propagation, the protocol can still surpass the optimal entanglement-based DQS benchmark for finite sensor numbers under dissipation and even retain a polynomial scaling advantage under diffusion. These results expand the metrological resources available for DQS and open a route toward practical quantum sensing networks in the noisy intermediate-scale quantum (NISQ) regime.

</details>

### [Quantum Simulation of Non-Markovian Open Quantum Dynamics](https://arxiv.org/abs/2612.14303)
*Runyu Ye, Tianyi Li, Long Xiong et al.* · `quant-ph` · arXiv:2612.14303v1 · relevance 0.16

- **In one sentence**: A gate-based quantum simulation framework combining coupled-Lindblad pseudomodes with a collision-model embedding, validated on spin-boson models with up to six pseudomodes, with an error budget separating bosonic truncation and Trotter errors.
- **In plain words**: This paper looks at how to simulate, on a quantum computer, a small quantum system whose memory of its surroundings lasts a while, so it does not simply lose information in one step. The authors build a full simulation pipeline in which the environment is represented by extra modes and ancilla qubits are reset and reused at each time step. They report that the way bosonic modes are encoded on qubits can cause errors larger than the circuit's own step-by-step errors, and that using two qubits per mode instead of one cut this error by several orders of magnitude.
- **Why it matters**: Simulating non-Markovian dynamics is hard for classical computers, so a method that tracks accuracy source by source is useful for judging when quantum hardware results can be trusted. The main finding is about where errors come from, not a new application, and the text does not show results on real hardware.
- **Background needed**: - Open quantum system: a quantum system exchanging energy or information with an environment it cannot fully track.
- Non-Markovian: the environment "remembers" past interactions, so the system's evolution is not a simple memoryless process.
- Spin-boson model: a standard toy model of a two-level system (qubit-like spin) coupled to a bath of harmonic oscillators.
- Pseudomode: an extra, artificial mode that stands in for a part of the environment, letting a memory-laden bath be written as a Markovian (memoryless) system of modes.
- Collision model: an embedding where the environment is built from a sequence of small, repeated interactions with fresh ancillas.
- Ancilla qubit: a helper qubit used during computation and reset afterward.
- Trotterization: approximating a continuous evolution by a sequence of small discrete steps; the step-size approximation error is the Trotter error.
- Bosonic truncation: representing an infinite-dimensional oscillator with a finite number of qubits, which introduces its own error. · level: research-level

<details><summary>Original abstract</summary>

Quantum simulation offers a promising route to study non-Markovian open quantum systems, but its practical accuracy depends on both the representation of the environment and the implementation of its dynamics on quantum hardware. Here, we develop a gate-based quantum simulation framework that combines coupled-Lindblad pseudomodes with a collision-model embedding, enabling ancilla qubits to be reset and reused at every time step without increasing the qubit overhead with simulation time. We validate the complete simulation pipeline for spin-boson models with up to six pseudomodes and establish a quantitative framework for identifying its dominant sources of error. In particular, we demonstrate that an exact representation of the bath correlation function does not guarantee an accurate qubit simulation: the finite-dimensional encoding of bosonic modes introduces an independent truncation error that can exceed the algorithmic error of the quantum circuit. Increasing the encoding from one to two qubits per mode reduces this error by several orders of magnitude, bringing it below \(10^{-4}\) in the converged regimes studied. By independently resolving the errors associated with the collision-model embedding and Trotterization, we further show that Trotter errors remain bounded in amplitude during long-time evolution, while their cumulative effect continues to grow. These results establish a quantitative accuracy framework for gate-based simulation of non-Markovian dynamics.

</details>

## Optics and atomic physics

### [Spinning metamaterial branes](https://arxiv.org/abs/2612.14965)
*F. E. A. de Souza, F. A. P. Alves-J\'{u}nior, A. B. Barreto et al.* · `physics.optics` · arXiv:2612.14965v1 · relevance 0.25

- **In one sentence**: The paper proposes optical metamaterials, engineered structures whose light-propagation behavior is set by a designed "optical metric," that mimic spin-1/2 particles moving in several brane-world models, and it claims the approach works in two or three dimensions.
- **In plain words**: This paper describes how to build artificial materials that make light behave like certain particles with spin moving through theoretical "brane" universes, which are models where our world is imagined as a sheet embedded in a higher-dimensional space. The authors start from a mathematical description (an ansatz for an optical metric) that they say lets such materials imitate spin-1/2 particles. The text states that this can be done in two or three dimensions.
- **Why it matters**: Lab metamaterials can serve as analogue simulators, letting researchers test predictions of hard-to-access gravity or particle theories with light on a table. The text does not give results or experiments, so its practical value and link to real brane-world physics are unclear from this excerpt alone.
- **Background needed**: - Metamaterial: a human-made structure, often patterned at sub-wavelength scale, whose optical properties come from its design rather than its chemistry.
- Optical metric: a mathematical description of how light travels through a material, chosen so light paths resemble paths of particles in curved spacetime.
- Analogue simulation: using one physical system (here light in a material) to mimic the equations of another (particles in curved space).
- Spin-1/2: the intrinsic angular momentum of particles such as electrons; described by Dirac-type equations.
- Brane model: a theory in which our universe is a lower-dimensional membrane inside a larger space.
- Ansatz: an assumed starting form for a solution, which is then checked against the equations. · level: research-level

<details><summary>Original abstract</summary>

In this work, we describe new optical metamaterials that simulate spinning particles in distinct brane models. For this purpose, we start from an ansatz for an optical metric that allows us to simulate the behavior of spin $1/2$ particles in metamaterials. A significant advantage of this approach is the possibility of creating two-dimensional or three-dimensional metamaterials, without loss of generality.

</details>

### [Freezing and thermalization of quantum membrane states in dipolar Rydberg arrays](https://arxiv.org/abs/2612.15348)
*Matthew A. Krebs, Sayak Guha Roy, Chenxi Huang et al.* · `cond-mat.quant-gas` · arXiv:2612.15348v1 · relevance 0.11

- **In one sentence**: A study of how dipole-dipole interactions in two-dimensional Rydberg atom arrays, extended by a synthetic dimension built from Rydberg states, produce an order-disorder transition from frozen "quantum membrane" states to a free gas, followed by thermalizing dynamics.
- **In plain words**: Researchers study tiny arrays of highly excited atoms in which the atoms pull on one another through their electric dipoles. They look at how a competition between these pulls and a hopping process between different excitation levels (treated as an extra dimension) can freeze the system into ordered "membrane" patterns or melt it into a disordered gas. They also look at how these patterns, once they come apart, settle into a state that spreads out and looks thermal.
- **Why it matters**: The work extends predictions of quantum membrane states into a higher-dimensional setting and describes how order forms and dissolves in such systems. The text itself does not say what practical applications it may lead to, so its wider significance is uncertain.
- **Background needed**: - Rydberg atoms: atoms with an electron excited to a very high energy level, so they are large and interact strongly with neighbors.
- Dipole-dipole interaction: a long-range pull between objects with separated positive and negative charge distributions, here between atoms.
- Atom arrays: atoms held in regular grids, often by laser light, that can be controlled one by one.
- Synthetic dimension: an extra "direction" created from a set of internal states rather than physical space; hopping between states acts like moving along that direction.
- Order-disorder transition: a sudden change from an ordered arrangement to a disordered one, similar to water freezing or melting.
- Thermalization: a system's internal energy spreading out until it reaches a statistically steady, heat-like state. · level: research-level

<details><summary>Original abstract</summary>

Dipole-dipole interactions drive collective phenomena across biology, chemistry, and physics -- from resonant energy transfer in biomolecular assemblies to quantum optical effects in metallic nanostructures. In cold atoms and molecules, these long-range couplings between dipolar spins can produce emergent quantum magnetism with unconventional properties. Here, we extend the study of dipolar spins, exploring the dynamics of recently predicted quantum membrane states in two-dimensional atom arrays augmented by an additional Rydberg state synthetic dimension. We study how the competition between dipolar interactions and synthetic-space tunneling drives an order-disorder transition between frozen quantum membrane states and a free gas of Rydberg electrons. We further investigate how the unbinding of quantum membrane states leads to thermalizing dynamics in the synthetic dimension, ushered in by rapid correlation spreading in real space. These studies demonstrate the rich quantum dynamics driven by interacting dipoles in higher-dimensional systems.

</details>

## Fluids and plasma

### [Structure-Preserving Prediction of Plasma Turbulence via Permutation Entropy-Guided Learning](https://arxiv.org/abs/2612.14744)
*Jiahong Chen, Wenhao Huang, Zhibin Wang et al.* · `physics.plasm-ph` · arXiv:2612.14744v1 · relevance 0.11

- **In one sentence**: A permutation-entropy-guided autoencoder-Transformer adds local ordering constraints to the loss function to improve reconstruction and long-horizon autoregressive prediction of Hasegawa-Wakatani drift-wave and ion-acoustic plasma turbulence.
- **In plain words**: Plasma turbulence, the chaotic swirling of hot charged gas seen in fusion devices and space, is very expensive to simulate in full detail. This paper proposes a machine-learning model that compresses turbulence snapshots into a small set of numbers and predicts how they evolve, with an added training rule that rewards keeping the local ordering of values (which points are higher or lower than their neighbours) correct. The authors report that this rule helps the model keep small-scale structure and the statistical timing of the flow more faithful than a baseline and a gradient-based alternative, across two turbulence test systems.
- **Why it matters**: Reduced-order models that stay faithful over long predictions could make turbulence studies and fusion-related modelling cheaper, so the approach is worth watching. The text does not show how it performs beyond the two test systems or against other modern methods, so its wider usefulness is unclear.
- **Background needed**: - Plasma turbulence: chaotic, multi-scale motion of ionised gas, relevant to fusion reactors and space plasmas.
- Reduced-order model: a simplified model that captures the essential behaviour of a complex system with far fewer variables.
- Autoencoder: a neural network that squeezes data into a compact representation and then reconstructs it.
- Transformer: a neural network architecture good at learning patterns across sequences, here used to predict the compact representation forward in time.
- Permutation entropy: a measure of complexity based on the ordering pattern of neighbouring values in a time series or grid; here turned into a differentiable training penalty.
- Power spectrum: a plot of how much energy the turbulence has at each spatial scale (wavenumber); used to check that small structures are reproduced.
- Autocorrelation function: how strongly a signal resembles a delayed copy of itself; long-lag deviations indicate the model has lost long-term timing statistics.
- Autoregressive prediction: forecasting by feeding each predicted step back in as input to predict the next. · level: research-level

<details><summary>Original abstract</summary>

Reconstruction and long-term prediction of plasma turbulence using reduced-order models remain challenging, particularly in accurately preserving multiscale spatial structures and temporal statistical characteristics. In this study, we develop a permutation entropy (PE)-guided autoencoder--Transformer framework that incorporates differentiable local ordinal constraints into both field reconstruction and latent-space temporal prediction. By penalizing discrepancies in local relative orderings, the proposed framework introduces structural information that complements conventional pointwise and grad-guided loss functions. We evaluate the framework using two different plasma turbulence systems: Hasegawa--Wakatani drift-wave turbulence and ion-acoustic turbulence. For field reconstruction, the PE-guided approach generally achieves better agreement with the reference power spectra than both the Baseline and Grad-guided models, particularly in the intermediate- and high-wavenumber ranges. For long-term autoregressive prediction, it more effectively preserves local ordinal statistics and temporal correlation characteristics, while mitigating deviations in the autocorrelation functions at long time lags. Furthermore, we investigate the influence of ordinal sequence length on spectral preservation across different wavenumber ranges. The results show that increasing the ordinal sequence length broadens the spatial range of the constraints, while its effectiveness in preserving different spatial scales depends on the underlying turbulence dynamics. Overall, these findings demonstrate the potential of local ordinal constraints to enhance multiscale structural fidelity and temporal statistical preservation in reduced-order modeling and long-term prediction of plasma turbulence.

</details>

### [Acceleration of nonrelativistic charged particles by weak quasi-magnetostatic kinetic turbulence in unmagnetized plasma](https://arxiv.org/abs/2612.15048)
*N. A. Emelyanov* · `physics.plasm-ph` · arXiv:2612.15048v1 · relevance 0.11

- **In one sentence**: A quasi-linear Fokker-Planck analysis of how weak, quasi-magnetostatic kinetic turbulence accelerates nonrelativistic charged particles in a homogeneous unmagnetized plasma, with attention to the velocity longitudinal diffusion coefficient and small- versus large-scale spectral components.
- **In plain words**: This paper studies how tiny, rapidly changing electric and magnetic ripples in a plasma (an electrically charged gas) can push slow-moving charged particles to higher speeds. The authors use a standard mathematical model that treats the particles' random kicks as a diffusion process, and they derive formulas for the resulting particle speed distribution and the flow of accelerated particles. They report that ripples with wavelengths shorter than the plasma skin length (a natural length scale of the plasma) are more effective at accelerating particles than longer-wavelength ones.
- **Why it matters**: Particle acceleration by plasma turbulence is a recurring question in space and astrophysical plasmas, so the analytical results may help frame such processes. The text is only an abstract, so how far the conclusions apply to real plasmas, and how they were checked, cannot be judged from it.
- **Background needed**: - Plasma: a gas of free electrons and ions, which responds to electric and magnetic fields.
- Unmagnetized plasma: one without a background magnetic field guiding particle motion.
- Kinetic turbulence: random, fluctuating fields whose effect depends on the detailed particle velocities.
- Plasma skin length: a characteristic length scale set by plasma density; wavenumber k·δ compares a wave's scale to it.
- Quasi-linear Fokker-Planck equation: an approximate equation describing particles' velocities spreading out (diffusing) through many small random kicks.
- Velocity diffusion coefficient: a measure of how fast particle velocities spread due to these kicks.
- Quasi-stationary distribution: a velocity distribution that changes slowly enough to be treated as steady. · level: research-level

<details><summary>Original abstract</summary>

Stochastic charged particles acceleration by kinetic weakly propagating (or non-propagating) electromagnetic turbulence in a homogeneous nonrelativistic unmagnetized plasma is considered in a framework of quasi - linear Fokker - Planck equation with generalized velocity diffusion tensor components. For the model type of turbulent fluctuations spectral distribution the analytical properties of the velocity longitudinal diffusion coefficient are investigated. Increased efficiency of particles stochastic acceleration by small-scale, i.e. $k\delta\gg1$ (where $\delta$ is a plasma skin length), in contrast to large-scale, $k\delta\ll1$, spectral component of a weak kinetic quasi - magnetostatic turbulence is revealed. The analytical expressions for the quasi-stationary velocity distribution function and the flux of accelerated charged particles in a weakly turbulent plasma are found.

</details>

## Biological physics

### [The Power-Law of Topological Contraction and Emergent Shuttle Flow in a Slime molds Model of Self-Propelled Particles](https://arxiv.org/abs/2612.13733)
*Luolan Chen, Bingyang Han, Tieyan Si* · `physics.bio-ph` · arXiv:2612.13733v1 · relevance 0.06

- **In one sentence**: An agent-based model treats the slime mold Physarum polycephalum as self-propelled particles that lay chemoattractant trails, reproducing network pruning, power-law relaxation of network genus and length, and oscillatory shuttle flow with a vectorial velocity order parameter.
- **In plain words**: Slime molds grow networks of tubes that link food sources efficiently, but it is unclear how this behavior arises from simple local interactions. This paper builds a computer simulation where the slime is modeled as many small moving particles that follow food cues and leave trails that reinforce frequently used paths. The simulated networks shed redundant paths and loops in a way that follows a power-law pattern, and the particles show back-and-forth oscillating flow similar to what has been seen in real slime molds.
- **Why it matters**: It offers a simple particle-level account of how a decentralized system can optimize a transport network and show oscillating flow without central control. The text suggests possible use in designing swarms of microrobots, but this is a proposal in the abstract rather than a tested application.
- **Background needed**: - Physarum polycephalum: a single-celled organism, often called a slime mold, that forms branching tube networks between food sources.
- Agent-based model: a simulation in which many simple individual units follow local rules, and large-scale patterns emerge.
- Self-propelled particles: units that move on their own energy, a common model in active matter physics.
- Chemoattractant: a chemical signal that draws movement toward it; here the particles deposit it themselves.
- Genus (network topology): a count of loops in a network; loop contraction means loops are removed over time.
- Power-law vs. exponential decay: power-law relaxation slows down gradually over time, while exponential decay falls off at a fixed rate; the distinction matters for how the system settles.
- Order parameter: a single number that summarizes how aligned a group of moving units is. · level: research-level

<details><summary>Original abstract</summary>

The unicellular Physarum polycephalum, usually termed as slime molds, can construct efficient transport networks among spatially distributed food sources, displaying an ability to solve optimized transportation problems. However, how such biological intelligence emerges from basic interactions remains unclear. Here, we develop an agent-based model in which the Physarum plasmodium is represented by interacting self-propelled particles. Static food sources provide large-scale chemotactic guidance, while chemoattractant deposited by moving particles reinforces efficient and frequently used paths. The simulated network evolution progressively eliminates redundant paths and contracts loops, approaching a near-optimal transport configuration. The network genus number and total length exhibit power-law relaxation rather than single-exponential decay. We introduced a nonlinear loop-elimination equation to describe the network relaxation dynamics, revealing a strong correlation among the topological contraction process of different loops. Within established veins, particle populations and mean velocities undergo periodic oscillations. A vectorial velocity order parameter reveals periodic reversals of particle motion and a strong correlation between local density and collective alignment, indicating the emergence of oscillatory shuttle flow qualitatively consistent with that observed in living Physarum. Our results demonstrate that adaptive network optimization, collective alignment, and oscillatory transport can emerge from particle-level dynamics without centralized control. This slime molds model provides a physical framework for reproducing Physarum-like network formation with active matter and designing decentralized network of swarming microrobots.

</details>

### [Quantum Dots as Electrostatic Nanoprobes for Functional Imaging of the Tumor Microenvironment Using the Quantum-Confined Stark Effect](https://arxiv.org/abs/2612.13746)
*Natalia D. Strekal (ITMO), Aleksandr A. Knysh (ITMO), Inna G. Motevich (ITMO) et al.* · `physics.bio-ph` · arXiv:2612.13746v1 · relevance 0.04

- **In one sentence**: Cysteamine-coated CdSe/ZnS quantum dots are proposed as electrostatic nanoprobes whose emission spectra and fluorescence lifetimes shift with local electric environment via the quantum-confined Stark effect, and are applied to hyperspectral and lifetime imaging of human colorectal tissue grades.
- **In plain words**: Tumors differ from healthy tissue in more than their shape; their chemical and electrical surroundings also change, which ordinary tissue staining does not show. This paper uses tiny glowing particles (quantum dots) whose light changes when the electric field around them changes, and reports using them to map colorectal tissue from normal mucosa through adenoma to two grades of cancer. The authors report that the glow's color shifts and how long it lasts differ between tissue states and between glands and surrounding stroma.
- **Why it matters**: It offers a possible new, non-morphological readout for pathology, which could add functional information to standard tissue slides. The text is a single abstract-level description, so the strength of the evidence (sample sizes, controls, reproducibility) cannot be judged from it, and its clinical relevance remains unclear.
- **Background needed**: - Quantum dots: nanometre-sized semiconductor crystals that emit light; their colour depends on their size and surroundings.
- Photoluminescence (PL) spectrum: the distribution of colours a glowing material emits; a shift means the peak moved.
- Fluorescence lifetime: how long a glow lasts after a brief flash of light; it can change with the local environment.
- Quantum-confined Stark effect: a shift in a tiny crystal's light emission when an electric field is applied.
- Electrostatic environment: the pattern of electric charges and ions surrounding a molecule or particle.
- Histopathology: examining stained tissue slices under a microscope to diagnose disease, usually by shape and structure.
- Adenoma and adenocarcinoma: benign precancerous growth and malignant cancer of gland-forming tissue; stroma is the supporting tissue around glands.
- Hyperspectral confocal microscopy: imaging that records the full colour spectrum at each point in a sample. · level: research-level

<details><summary>Original abstract</summary>

Understanding how the physicochemical microenvironment evolves during malignant transformation remains a major challenge because conventional histopathology primarily reveals tissue morphology rather than local functional properties. Here, we demonstrate that cysteamine (2mercaptoethylamine, MEA)-functionalized CdSe/ZnS quantum dots (MEA-QDs) can serve as electrostatic nanoprobes that report changes in their local electrostatic environment through the quantum-confined Stark effect (QCSE). Rather than acting as passive fluorescent labels, MEA-QDs translate variations in the surrounding ionic and electrostatic environment into measurable changes in their photoluminescence (PL) spectra and fluorescence lifetimes. We first establish a QCSE-based Stark-analysis framework using controlled pH-dependent aqueous environments. Field-induced spectral changes are analyzed through first-and second-derivative components of the QD spectra, providing information on the nature of the underlying electrostatic perturbation. We then apply this framework using hyperspectral confocal microscopy and fluorescence lifetime imaging microscopy to human colorectal tissues comprising normal mucosa, adenoma, low-grade adenocarcinoma, and poorly differentiated/high-grade adenocarcinoma. These tissue states exhibit distinct combinations of PL spectral shifts, fluorescence lifetimes, and Stark spectral signatures rather than a simple monotonic evolution of a single optical parameter. Fluorescence lifetimes increase from approximately 4.7 ns in normal glandular tissue to more than 13 ns in poorly differentiated carcinoma glands and exceed 17 ns in the corresponding stroma. Moreover, QCSE analysis resolves pronounced differences between glandular and stromal compartments, revealing spatially heterogeneous electrostatic remodeling that is not apparent from morphology alone. These results establish semiconductor QDs as functional electrostatic nanoprobes and introduce QCSE-based imaging as a strategy for mapping physicochemical heterogeneity in biological tissues, providing a new dimension for functional pathology and quantitative characterization of tumor microenvironments.

</details>

## Climate, atmosphere and Earth

### [Rapid hierarchical Bayesian estimates of high-Arctic methane hotspots by inverting sparse drone-based atmospheric measurements](https://arxiv.org/abs/2612.14578)
*Johan Fredrik Agerup, Kristoffer Aalstad, Geert Hensgens et al.* · `physics.ao-ph` · arXiv:2612.14578v1 · relevance 0.07

- **In one sentence**: A Bayesian inversion (GEM-UKI workflow) using a stationary advection-diffusion forward model estimates methane source rates at a high-Arctic pingo in Svalbard from sparse drone-based atmospheric concentration measurements, with calibrated hyperparameters for prior and observation error.
- **In plain words**: Methane, a potent greenhouse gas, bubbles out of some Arctic ground at small spots called hotspots. This paper uses small drones that fly through the air above one such spot, a mound-shaped feature called a pingo in Svalbard, to work out how much methane is coming out of the ground. The authors report that the drone data can pick out the bursts of bubbling gas, but the steady, weaker seep from the ground was hard to detect.
- **Why it matters**: Methane flux estimates from small, uneven Arctic hotspots are often biased and lack honest uncertainty ranges, so a method that quantifies that uncertainty matters for climate budgets. The text suggests drone measurements may complement chamber measurements, but it reports only one site and does not show how broadly the approach applies.
- **Background needed**: - Methane (CH4) is a strong greenhouse gas; a "flux" is the rate at which it leaves the ground, here in grams per hour.
- A "hotspot" is a small area emitting much more methane than its surroundings.
- A pingo is a permafrost-related hill of ice and soil; an open-system pingo vents gas.
- Ebullition means gas bubbles escaping; diffusive flux is slow, steady seepage.
- Floating chambers are a standard ground-level method for measuring gas flux.
- Bayesian inverse problem: inferring hidden causes (here, source rates) from indirect observations, while tracking uncertainty.
- Advection-diffusion: the model of gas being carried by wind and spreading out.
- Hyperparameters are settings for the error and prior assumptions, here calibrated with expectation-maximisation.
- Unscented Kalman inversion is a computationally efficient approximation for such problems. · level: research-level

<details><summary>Original abstract</summary>

Emission estimates from surfaces with large flux variations on small horizontal scales ($\sim 1\,\mathrm{m}$), such as areas in the Arctic with gaseous methane hotspots, are often biased and lack proper uncertainty quantification. Using drone-based atmospheric measurements, we estimate the surface methane flux from an open-system pingo, a known high-Arctic methane hotspot, in Moskus Lagoon in Adventdalen, Svalbard. By formulating a Bayesian inverse problem, we quantify uncertainty in parameters related to surface flux and atmospheric conditions. The approximate posterior was computed with the unscented Kalman inversion (UKI) scheme, using a forward model in which gas dispersion is represented by a stationary advection-diffusion equation. Therein, we use generalised expectation-maximisation (GEM) to calibrate hyperparameters related to the prior and observation error. We show that this GEM-UKI workflow provides a robust and efficient approximate solution to a hierarchical Bayesian inverse problem, demonstrating that methane hotspots can be quantified using drone-based atmospheric measurements despite low background-signal contrast and a low signal-to-noise ratio. The inferred methane source rates $\sim 1-100 \, \mathrm{g}\, \mathrm{h}^{-1}$, which are $10^3-10^6$ times higher than the flux we estimated from floating chamber measurements and roughly $10$ times higher than diffusive fluxes previously reported at the site. While the drone measurements were able to capture ebullition, capturing the much weaker but constant diffusive flux was inhibited by its small contribution to the atmospheric concentration. Thus, our results demonstrate the potential of complementing established techniques with drone-based atmospheric measurements, and that representative methane flux estimates require combining measurement techniques apt for specific emission processes.

</details>

### [Exponential decay of aftershocks following a strong earthquake: On the 10th anniversary of formulation of the inverse problem for aftershock dynamics](https://arxiv.org/abs/2612.14612)
*A. V. Guglielmi, O. D. Zotov* · `physics.geo-ph` · arXiv:2612.14612v1 · relevance 0.05

- **In one sentence**: The paper applies an inverse-problem method to aftershock activity after two strong earthquakes, estimating the source's deactivation coefficient and reporting exponential decay of aftershocks when time is measured in the source's proper time.
- **In plain words**: After a large earthquake, many smaller quakes (aftershocks) follow, and they fade over time. This paper uses a mathematical model of that fading, working backward from recorded aftershock counts to estimate how quickly the earthquake's source "switches off." The authors test the method on two strong earthquakes, including the 2011 Tohoku event.
- **Why it matters**: The reported finding is that aftershocks decay exponentially when time is measured in the source's own "proper time" rather than clock time, which may matter for how aftershock hazard is forecast. The text is a short abstract, so the strength of the evidence and how it compares with standard aftershock laws cannot be judged from it alone.
- **Background needed**: - Aftershocks: smaller earthquakes that follow a main quake, usually becoming less frequent over time.
- Forward vs. inverse problem: a forward problem predicts outcomes from known causes; an inverse problem infers hidden causes (here, the source's deactivation rate) from observed data.
- Deactivation coefficient: a number describing how fast the earthquake source stops producing aftershocks.
- Proper time: a time scale internal to the source, which the authors say runs differently from astronomical (clock) time.
- Exponential decay: activity falling by a fixed fraction over equal intervals, a common simple pattern for decaying processes. · level: research-level

<details><summary>Original abstract</summary>

The phenomenological theory of aftershocks is based on a postulate from which an equation for the evolution of aftershocks is derived. The concept of the source's proper time has been introduced into the theory. The proper time of a source differs significantly from astronomical time. Forward and inverse problems have been formulated for the aftershock evolution equation. The focus is on solving the inverse problem: calculating the deactivation coefficient of the source based on experimental data regarding aftershock activity. The effectiveness of a methodology based on solving the inverse problem is demonstrated through the study of two strong earthquakes. A logarithmic slowing and an irregularity in the flow of proper time relative to astronomical time have been detected. Exponential decay of aftershocks has been observed when using proper time as the temporal coordinate. Keywords: seismology, earthquake physics, phenomenological theory, source proper time, deactivation coefficient, Tohoku earthquake.

</details>

## Cosmology

### [Probing the Diffuse Gamma-Ray Background with Neural Posterior Estimation and AEGIS](https://arxiv.org/abs/2612.14067)
*Ian DSouza, Katharena Christy, Eric J. Baxter et al.* · `astro-ph.HE` · arXiv:2612.14067v1 · relevance 0.17

- **In one sentence**: A mock study applying neural posterior estimation (a simulation-based inference method) to separate dark matter annihilation signals in Milky Way subhalos from Poisson-distributed background in the diffuse gamma-ray sky, using photon-count histograms binned in energy and a new event generator called AEGIS.
- **In plain words**: This paper asks whether faint gamma-ray glow across the sky can be split into two parts: light from many unresolved point sources, possibly from dark matter annihilating in small clumps within our galaxy, and random background counts. The authors build simulated sky data with a new tool called AEGIS, train a neural network on it, and check whether the method recovers the known inputs. Using photon counts sorted by energy helped most when the dark matter and background spectra differed, and it helped somewhat even when they looked alike.
- **Why it matters**: The text reports that the method's credible regions have roughly the expected coverage and that it constrains the dark matter parameters about 6 times more tightly than an earlier approximate Bayesian computation analysis on a similar mock setup, which makes it a useful methodological comparison. Whether it will change real constraints on dark matter is not shown here, since the work is a mock analysis on simulated data.
- **Background needed**: - Diffuse gamma-ray background: the faint, roughly uniform gamma-ray glow from the whole sky, made of many sources too faint to see individually.
- Dark matter annihilation: hypothetical collisions of dark matter particles that could produce gamma rays; subhalos are small dark matter clumps inside the Milky Way.
- Poisson-distributed emission: photon arrivals that are random and independent, so counts scatter according to Poisson statistics.
- Simulation-based inference: estimating model parameters by running simulations instead of writing an explicit likelihood formula.
- Neural posterior estimation: training a neural network to output a probability distribution over parameters given the data.
- Approximate Bayesian computation (ABC): an older simulation-based method that accepts simulated datasets close to the observed one.
- Credible region and coverage: a range of parameter values that should contain the true value at a stated rate, and a check that it does so.
- Posterior width: how tightly the data pin down a parameter; narrower means more precise. · level: research-level

<details><summary>Original abstract</summary>

We present a mock analysis of the diffuse gamma-ray background (DGRB) using neural posterior estimation (NPE), a form of simulation-based inference. The aim is to separate the contribution of unresolved point sources, here dark matter annihilation in Milky Way subhalos, from Poisson-distributed emission, including when the two have similar spectra. To generate the simulated data used to train and test the networks, we introduce AEGIS, the Astrophysical Event Generator for Integration with Simulation-based inference. Using histograms of the photon counts in pixels, binned in energy, NPE recovers the input parameters, and its credible regions have coverage consistent with the expected levels. Energy information reduces the posterior widths by a factor of about 3 when the dark matter and background spectra differ, and by more than 20% when they are similar. In the latter case, a previous analysis using approximate Bayesian computation (ABC) found no improvement from adding energy information. When the dark matter mass is also inferred, NPE constrains the dark matter normalization and mass about 6 times more tightly than ABC did for a similar mock setup.

</details>

### [Cosmological Parameter Inference from Large-Scale Structure via Sparse Precision Matrices](https://arxiv.org/abs/2612.14659)
*Zehong Qiu, Zhongxu Zhai* · `astro-ph.CO` · arXiv:2612.14659v1 · relevance 0.15

- **In one sentence**: The paper tests sparse precision-matrix estimators (GLASSO and SCAD) for power-spectrum covariance in large-scale-structure cosmology, judging them by how well they recover cosmological parameter posteriors when mock realizations are scarce.
- **In plain words**: Cosmologists estimate the Universe's parameters by comparing galaxy-clustering measurements with theory, and that comparison needs a table of how the measurements jointly fluctuate, called a covariance matrix. Estimating this table reliably usually requires many simulated mock surveys, which are expensive to produce as the data grow larger. The authors show that by assuming the table is sparse (most entries are near zero) and using regularized estimators, the parameter results can still be recovered even when there are fewer mocks than data points.
- **Why it matters**: Large galaxy surveys are producing ever bigger data vectors, so the number of simulations needed for accurate error estimates is a practical bottleneck. The approach may help reduce that cost, but the text only covers two covariance models and does not show how it performs on full survey analyses.
- **Background needed**: - Covariance matrix: a table describing how measurements vary together with each other.
- Precision matrix: the inverse of the covariance matrix; used directly in parameter inference.
- Mock realizations: simulated versions of a survey used to estimate the covariance.
- Power spectrum: a statistic summarizing how strongly galaxies cluster at different scales.
- Sparse estimators (GLASSO, SCAD): statistical methods that penalize weak connections so most entries are set to zero, reducing the number of quantities that must be estimated.
- Posterior: the range of parameter values consistent with the data, given the analysis.
- Data vector length p versus number of mocks n: the case n smaller than p is where the usual sample estimate fails. · level: research-level

<details><summary>Original abstract</summary>

Accurate estimation of covariance matrix and its inverse, precision matrix, requires a large number of mock realizations and is crucial in cosmological inference using large-scale structure (LSS), especially when the length of the data vector \(p\) is large. Sparse precision matrix estimators from high-dimensional statistics, such as GLASSO and SCAD, offer a promising alternative by imposing structural regularization. Using two representative power spectrum covariance models in the LSS analysis with sparse precision matrices, we examine and evaluate those estimators directly through their impact on the parameter inference. We find that both GLASSO and SCAD remain capable of recovering the parameter posteriors even when the number of realizations \(n\) is smaller than \(p\), with a physics-informed structural constraint and an empirical correction for the regularization-induced reduction in the posterior volume. When \(n\gg p\), the regularized estimators approach the standard sample estimator. These results demonstrate that exploiting the matrix sparsity can substantially reduce the number of mock realizations required for cosmological observables with ever-increasing dimensionality.

</details>

## Galaxies

### [On growing massive black holes in VESTRAL: insights from high-$z$ galaxy formation simulations with a resolved interstellar medium](https://arxiv.org/abs/2612.14071)
*Shalini Kurinchi-Vendhan, Annalisa Pillepich, Dylan Nelson et al.* · `astro-ph.GA` · arXiv:2612.14071v1 · relevance 0.18

- **In one sentence**: Using the VESTRAL zoom-in cosmological simulations (evolved to z≈5.5, with a resolved multiphase ISM and intermediate-mass black hole seeds), the authors find that standard Bondi-type gas accretion barely grows early black holes, and test in post-processing which seeding, positioning, and "beyond-Bondi" accretion prescriptions could enable rapid growth.
- **In plain words**: The paper asks how supermassive black holes could have grown to very large sizes within the first billion years after the Big Bang, which is surprisingly fast. The authors ran detailed computer simulations of early galaxies in which black holes start as moderately heavy seeds, and found that the usual gas-feeding recipe leaves most of them close to their starting mass. They then tried alternative starting masses, placements, and feeding rules on the saved simulation data, and found that some rules, such as those based on gas torques, accretion disks, or tidal disruption of stars, could reach about ten million solar masses, though the results depend strongly on the chosen settings.
- **Why it matters**: Explaining how early supermassive black holes formed is an open problem in astrophysics, and the paper shows which accretion assumptions matter most for that growth. Because the alternative models are exploratory and neglect mergers and feedback effects on gas, the results are best read as guidance for future simulations rather than a settled answer.
- **Background needed**: - Supermassive black holes: millions to billions of solar masses, found at the centres of galaxies, including some very early ones.
- Seed black hole: a small initial black hole (here about 1000 solar masses) from which growth starts.
- Bondi-type accretion: a standard model where a black hole feeds on surrounding gas at a rate set by its mass and the local gas density and temperature.
- Eddington limit: the approximate maximum rate at which a black hole can accrete while its radiation pushes gas away; "super-Eddington" means briefly exceeding it.
- Zoom-in cosmological simulation: a computer model that re-simulates one region of the universe at high resolution while keeping the large-scale environment.
- Interstellar medium (ISM): the gas and dust between stars in a galaxy; "multiphase" means it contains gas at many temperatures, here down to 10 K.
- Post-processing: testing new recipes on already-computed simulation output rather than rerunning the full simulation. · level: research-level

<details><summary>Original abstract</summary>

The existence of rapidly growing supermassive black holes (SMBHs) in the early Universe challenges our understanding of black hole accretion and its interplay with the galactic environment. We present new results from the VESTRAL suite of zoom-in cosmological simulations evolved to $z \approx 5.5$, featuring a multiphase interstellar medium (ISM) down to 10~K, star-by-star stellar evolution and feedback, and intermediate mass black holes seeded at $\sim$1000 solar masses without repositioning nor prescriptions for dynamical friction. When adopting a Bondi-Hoyle-Lyttleton gas accretion model evolved self-consistently, the growth of SMBHs at early times is limited in VESTRAL: most black holes remain close to their initial seed mass. Using the resolved gaseous and stellar environments of these simulations as a framework, we test alternative seeding, positioning, and accretion models in post-processing to gain insight into the physical conditions required for rapid SMBH growth. By construction, these models neglect mergers and the evolving effects of SMBH accretion and feedback on the gas supply, and are therefore exploratory. Increasing seed masses, repositioning black holes to galaxy centers, or neglecting relative gas velocities enhances growth in only a small subset of cases. In contrast, torque-driven, accretion disk, and stellar-disruption models ``beyond'' Bondi would allow black holes to reach $M_\mathrm{BH} ~\sim 10^{7} \: \mathrm{M}_\odot$ within the first billion years in galaxies with $M_\mathrm{stellar} \sim 10^{5} - 10^{9} \: \mathrm{M}_\odot$, with super-Eddington episodes shortly after seeding, but the outcomes depend strongly on the adopted parameters. These pathways for early black hole growth can inform future implementations of SMBH accretion in simulations.

</details>

### [A paucity of low-mass black holes in Gaia DR4 binaries](https://arxiv.org/abs/2612.15148)
*Qing-Cang Shui, Xiao-Tian Xu, Thomas A. Baycroft et al.* · `astro-ph.SR` · arXiv:2612.15148v1 · relevance 0.16

- **In one sentence**: Using astrometric and spectroscopic orbits of 1,899 vetted binaries from Gaia DR4, the authors map the mass spectrum of unseen compact companions to main-sequence stars and report an empty gap between about 2.3 and 6.4 solar masses.
- **In plain words**: Stars that end their lives as black holes or neutron stars leave behind very dense remnants, and astronomers want to know how heavy these remnants can be. This paper uses precise position and velocity measurements from the Gaia space telescope to weigh hidden companions orbiting ordinary stars. It finds that, in this sample, there are no companions with masses between roughly 2.3 and 6.4 times the Sun's mass.
- **Why it matters**: A gap in the masses of remnants constrains how stellar explosions produce black holes, which matters for supernova models. The empty range overlaps a gap previously inferred from X-ray binaries, but the text does not establish how firmly the two gaps agree, and the authors offer two possible explanations rather than a settled one.
- **Background needed**: - Compact remnants: neutron stars and black holes are the dense leftovers of massive stars that die in supernovae.
- Mass gap: a range of remnant masses where few or no objects are found; its location constrains how stars collapse.
- Main-sequence star: an ordinary, hydrogen-burning star like the Sun.
- Binary orbit: two stars orbiting each other; measuring the orbit reveals the unseen companion's mass.
- Astrometric and spectroscopic orbits: position-wobble and Doppler-shift measurements that together give orbit size and mass.
- X-ray binaries: systems where a compact object pulls gas from a companion star and glows in X-rays.
- Natal kick: a push a newborn compact object may receive at birth, which can break apart its binary.
- Gaia DR4: the fourth data release of the Gaia mission, which the text refers to as the source of these orbits. · level: research-level

<details><summary>Original abstract</summary>

How massive stars form black holes at the end of their lives remains an open question in stellar astrophysics. Measuring the mass function of black holes can provide important insights into this issue. In particular, observationally determining to what extent neutron stars and black holes are separated by a mass gap would place strong constraints on models of core-collapse supernova. A preliminary mass gap between neutron stars and black holes, from 2.5 to 5 solar masses, has emerged from X-ray binary studies, while gravitational-wave observations reveal one object that might populate this gap. Here we use astrometric and spectroscopic orbits from the Gaia Data Release 4 to trace the mass spectrum of candidate compact companions around main-sequence primaries. Our vetted sample of 1,899 binaries, which encompass the high-confidence Gaia black holes reported by Gaia Collaboration, exhibit a clear and empty gap from ~2.3 to ~6.4 solar masses. This interval substantially overlaps the mass gap inferred from low-mass X-ray binaries. We conclude that either stellar evolution only produces black holes above ~5 solar masses, or lowerer-mass black holes are produced but receive strong natal kicks that unbind them from binaries.

</details>

## Exoplanets and planetary science

### [Comment on "No Significant Rotation of the Spiral Structure in the IM Lup Protoplanetary Disk"](https://arxiv.org/abs/2612.13800)
*Tomohiro C. Yoshida, Hideko Nomura, Kiyoaki Doi et al.* · `astro-ph.EP` · arXiv:2612.13800v1 · relevance 0.17

- **In one sentence**: A comment on a debate over whether spiral arms in the IM Lup protoplanetary disk rotate with the local Keplerian (orbital) speed, reporting that pattern-speed results depend on the assumed disk geometry but that most previously proposed geometries still support Keplerian rotation.
- **In plain words**: Young stars are often surrounded by spinning disks of gas and dust, and the spiral arms in these disks can reveal the physics inside them. This comment concerns a disagreement about the IM Lup disk: an earlier study said the spirals move at the speed expected for the disk's orbiting material, while a later reanalysis said their motion was consistent with standing still. The authors repeated the earlier method with other assumed disk shapes and found that the answer does shift with the assumed geometry, but that most of the suggested shapes still support the original conclusion.
- **Why it matters**: It matters because the result bears on whether spiral arms are being driven by orbiting material or by something else, which affects how planets and disk structure are thought to form. The text does not establish which interpretation is correct, and the outcome depends on modelling choices that the comment itself shows are uncertain.
- **Background needed**: - Protoplanetary disk: a rotating disk of gas and dust around a young star, where planets can form.
- Spiral structure: arm-like patterns in the disk, seen in millimetre-wavelength images of dust emission.
- Pattern speed: how fast a spiral pattern rotates around the star, compared with the speed of the disk material itself.
- Keplerian rotation: the orbital speed set by gravity, which drops off with distance from the star.
- Disk geometry: assumed parameters such as inclination and position angle that describe how the disk is tilted and oriented as seen from Earth. Changing them changes the inferred motion.
- Comment/reanalysis: a short response paper that re-examines another paper's data and methods. · level: research-level

<details><summary>Original abstract</summary>

Time-domain analysis of protoplanetary disk structures provides insights into the physical processes operating in disks. Yoshida et al. (2025) reported the detection of winding motion of spiral structures in the dust continuum disk around IM Lup and found that the inferred pattern speeds were consistent with local Keplerian rotation. Recently, Hiraide et al. (2026) reanalyzed the same observations using different disk geometries, found that the inferred spiral pattern speeds are consistent with zero within the uncertainties, and concluded that the previously inferred Keplerian rotation was an artifact. Here we perform an additional analysis using different geometries and the same method as in the original study. We confirm that the inferred pattern speed profiles depend non-negligibly on the adopted geometry. However, we find that almost all previously suggested geometries still support Keplerian rotation of the spirals.

</details>

### [Euclid: Asteroid and comet detections from the Euclid Ecliptic Survey](https://arxiv.org/abs/2612.13845)
*M. P\"ontinen (Department of Physics, P.O. Box 64, University of Helsinki et al.* · `astro-ph.EP` · arXiv:2612.13845v1 · relevance 0.13

- **In one sentence**: Detection of moving asteroids and a comet in the ecliptic-plane observations of the Euclid space telescope, using a StreakDet-based pipeline tuned on simulated images, with completeness, astrometric and colour results.
- **In plain words**: The Euclid space telescope spent a week in December 2023 looking at the band of sky where the Solar System's asteroids cluster, a region its main survey skips. The team used these images to test a computer method that finds the faint streaks left by moving objects and links them across several exposures. Of about 16,300 detections, roughly 12,000 matched known objects, mostly asteroids, and about 4,300 matched nothing catalogued and were fainter.
- **Why it matters**: It shows that a large wide-field survey telescope can systematically catch small Solar System bodies, including previously unclassified ones, and it quantifies how complete such detections are. The text does not say how these results will be used beyond this dataset, so wider implications are uncertain.
- **Background needed**: - Euclid: a European space telescope surveying the sky in visible and near-infrared light.
- Ecliptic: the plane of the Solar System's planets, where most asteroids orbit.
- Asteroid/comet "tracklet": a short, linked path of one moving object seen in a few consecutive exposures.
- Streak detection: finding a moving object as a trail rather than a point, because it moves during an exposure.
- Completeness: the fraction of real objects the pipeline successfully finds, here falling from 96% for bright objects to 50% at magnitude about 24 (fainter means larger magnitude).
- Magnitude: a logarithmic brightness scale where larger numbers mean fainter objects.
- Astrometry: precise measurement of object positions; ephemeris: a predicted position of a known object.
- Taxonomic class: a category of asteroid surface type, inferred here from colours.
- False positive: a detection that is not a real object. · level: research-level

<details><summary>Original abstract</summary>

Euclid spent a week in December 2023 observing the asteroid-rich ecliptic, which the Euclid Wide Survey avoids. We used the 149 visits of the Euclid Ecliptic Survey to test a StreakDet-based detection pipeline optimised on simulated images. In raw images we reduced ourselves, the pipeline detects the streaks of moving objects and links those from three or four exposures of a visit into a tracklet. Of the final 16 292 tracklets, 11 992 belong to 2720 known objects, nearly all main-belt asteroids but including near-Earth asteroids, Hildas, and a comet. The other 4300 match no known object and are 1.4 mag fainter in median magnitude. VIS magnitudes come, where available, from aperture photometry of the short exposures, since raw StreakDet magnitudes are typically 0.35 mag fainter. For known objects with precise predictions and usable trails in three or more exposures, the fitted completeness per visit is 96% for bright objects and decreases to 50% at a predicted V magnitude of 24.02 overall and 23.32 for objects faster than 50 arcsec h$^{-1}$. With our VIS epochs corrected for a start-up delay, positions agree with ephemerides on average, and the positional repeatability of single streaks is 35 mas along and 13 mas across the direction of motion. Tracklets linked between visits give arcs of at most about a day, too short for well-constrained orbits. Visible-to-near-infrared colours from VIS and NISP, the latter corrected for a non-stationary flux bias from onboard processing (about 0.2 mag for bright asteroids), give 991 previously unclassified known objects taxonomic classes whose main-belt distribution agrees with previous surveys. Streak detection optimised on simulations works on real VIS images, with losses near CCD quadrant edges, but the linking needed retuning against diffraction spikes, after which a visual review removed the remaining 0.13% of all tracklets as false positives.

</details>

## High-energy astrophysics

### [Disk formation and the lifetime of stars hosting small black holes](https://arxiv.org/abs/2612.13834)
*Nicolas Esser, Peter Tinyakov* · `astro-ph.HE` · arXiv:2612.13834v1 · relevance 0.21

- **In one sentence**: Analytical study of how a small black hole inside a main-sequence star accretes, showing that an accretion disk forms only above a threshold mass and that, for a moving black hole, the threshold rises to around 10^26 g, so disk-limited stellar survival does not apply.
- **In plain words**: The paper asks what happens when a tiny black hole sits inside an ordinary star and slowly swallows the stellar gas around it. The authors find that if the black hole is at rest, a rotating disk of gas forms around it once it reaches roughly 10^22 grams, and that disk slows the feeding enough to extend the star's life by at least about 10 million years. If the black hole moves through the star, as a captured primordial black hole would, the disk only forms at much larger masses (about 10^26 grams), so the delay disappears and the star is destroyed on the simple feeding timescale.
- **Why it matters**: It bears on whether small primordial black holes, a possible form of dark matter, could be detected by the stars they destroy; the text's conclusion is that such capture leads to destruction on the Bondi timescale, which limits that kind of signature. The text does not discuss observations, so any link to dark matter searches is an inference rather than a claim of the paper.
- **Background needed**: - Primordial black holes: hypothetical black holes formed in the early universe rather than from collapsed stars.
- Accretion: the process of a object pulling in surrounding gas or matter.
- Bondi rate: a standard estimate of the maximum rate at which a point mass can capture gas from a surrounding medium, set by its mass and the gas density and sound speed.
- Accretion disk: a flattened, spinning ring of gas that forms when the gas has enough angular momentum to orbit rather than fall straight in; it limits how fast material reaches the black hole.
- Angular momentum: the rotational "spin" quantity of moving matter about a point; gas that carries little of it falls in directly.
- Viscosity: internal friction in a fluid that transports angular momentum outward; the text considers only microscopic viscosity in the stellar core.
- Main-sequence star: an ordinary hydrogen-burning star such as the Sun. · level: research-level

<details><summary>Original abstract</summary>

We study accretion onto small black holes inside main-sequence stars, focusing on the role of stellar rotation. We first consider a static black hole at the center of the star. If microscopic viscosity is the only mechanism for angular momentum transport in the stellar core, we find, in agreement with previous work, that an accretion disk forms once the black hole reaches a mass $m\gtrsim10^{22}\text{ g}$. The disk lowers the accretion rate below the Bondi rate, delaying stellar destruction by $\gtrsim10^7$ years. We then consider the effect of the black hole's motion within the star, as expected for a dynamically captured primordial black hole. In this case, the angular momentum of the accreted matter with respect to the black hole is reduced, pushing the onset of disk formation to significantly higher masses $m\gtrsim10^{26}\text{ g}$. At such masses, the disk no longer causes any significant delay. We conclude that stars capturing asteroid-mass primordial black holes are inevitably destroyed on a Bondi timescale.

</details>

### [Probing Planets Around Fast Radio Burst Sources through Diffraction](https://arxiv.org/abs/2612.14589)
*Yu-Chen Huang, Song-Bo Zhang, Zi-Gao Dai* · `astro-ph.HE` · arXiv:2612.14589v1 · relevance 0.20

- **In one sentence**: A theoretical study showing that diffraction of a compact fast radio burst by an opaque planet along the line of sight could produce periodic spectral fringes whose spacing varies with orbital phase, offering a way to detect AU-scale planets around FRB sources.
- **In plain words**: Fast radio bursts are brief, very bright flashes of radio waves from distant galaxies. This paper asks whether a planet orbiting the source could block part of such a flash, and finds that wave bending around the planet's edge could leave a detectable, regularly spaced pattern in the radio spectrum. The pattern changes as the planet moves in its orbit, so it could help reveal the planet and estimate its size and orbital distance.
- **Why it matters**: If it works, it would offer a new way to find planets around objects too far away to see directly, and it may say something about the origin of FRB sources. The text is a theory paper and does not report an observed detection, and the authors say such events are expected to be rare, so the practical payoff is uncertain.
- **Background needed**: - Fast radio burst (FRB): a millisecond-scale burst of radio waves from outside our galaxy, whose origin is still debated.
- Coherent emission: the waves are in step with each other, which is why a small source can produce them.
- Geometric vs. wave optics: geometric optics treats light as straight rays, so a blocked source would vanish; wave optics accounts for bending of waves around edges (diffraction).
- Diffraction fringes: alternating bright and dark bands in a spectrum produced by interference of waves that bend around an object.
- AU (astronomical unit): the average Earth–Sun distance, used here as the scale of a planet's orbit.
- Neutron star magnetosphere: the magnetized region around a neutron star, one proposed home for FRB emission. · level: research-level

<details><summary>Original abstract</summary>

Fast radio bursts (FRBs) are extragalactic coherent radio transients with very small emission sizes, which make them excellent probes of wave-optics phenomena during propagation. In this work, we investigate the diffraction of an FRB signal by an opaque object along the line of sight and demonstrate that this wave-optics effect can be sensitive to planets at AU-scale distances from the FRB source. An FRB occulted by a planet would be invisible in the geometric-optics picture. However, in the wave-optics regime, diffraction can allow the signal to remain detectable and produce highly periodic spectral fringes with a constant frequency spacing. As the planet orbits its host, the fringe spacing is expected to vary with the orbital phase, which provides a distinctive signature that can be used to identify planetary occultations and distinguish them from other mechanisms of spectral modulation. We also discuss how to infer the size of the planet and the orbital radius from the observed fringes. For this diffraction signature to be observable, the FRB emission region must be sufficiently compact, potentially pointing to an emission site well within the magnetosphere of a neutron star. Although such events are expected to be rare, their detection in the future could provide valuable insights into the formation and evolutionary history of FRB progenitors.

</details>

## Stars and the Sun

### [Ultramassive white dwarf models for asteroseismology](https://arxiv.org/abs/2612.15407)
*Francisco C. De Ger\'onimo, Alejandro H. C\'orsico, Pilar Gil Pons et al.* · `astro-ph.SR` · arXiv:2612.15407v1 · relevance 0.10

- **In one sentence**: The paper presents two new grids of fully evolutionary models for ultra-massive white dwarfs (above about 1.05 solar masses), with oxygen-neon and carbon-oxygen cores, computed with the LPCODE code including time-dependent diffusion and phase separation on crystallization, to support asteroseismic tests of core composition.
- **In plain words**: White dwarfs are the dense, burnt-out cores left behind when Sun-like stars die, and the heaviest of them may have cores made of different elements depending on how they formed. Pulsating white dwarfs ring like bells, and the pattern of their pulsations can in principle reveal what is inside. This paper builds two new sets of computer models of these very heavy white dwarfs, one for oxygen-neon cores and one for carbon-oxygen cores, so that observed pulsations can be compared against them.
- **Why it matters**: Telling apart the possible core compositions would reveal which evolutionary paths produced these stars, which is a open question in the field. The text argues that asteroseismology is the most powerful route to this, but it does not show that the models already settle the question.
- **Background needed**: - White dwarf: the dense leftover core of a star, roughly the mass of the Sun squeezed to the size of Earth.
- Ultra-massive white dwarf: one heavier than about 1.05 times the Sun's mass.
- Core composition: oxygen-neon (ONe), carbon-oxygen (CO), or a mix (CONe); these may come from different progenitor stars.
- Asteroseismology: studying the vibration frequencies of a star to infer its interior structure, much as seismology does for Earth.
- ZZ Ceti stars: pulsating white dwarfs with hydrogen atmospheres.
- Model grid: a table of computed models over a range of masses and hydrogen amounts, used for comparison with observations.
- Element diffusion and phase separation: slow settling of heavier elements and separation of components as the core crystallizes. · level: research-level

<details><summary>Original abstract</summary>

The composition of ultra-massive white dwarfs (UMWD, MWD > 1.05M) has been subject of debate in recent years. These objects can emerge from distinct progenitor channels, leading to cores composed of either oxygen-neon (ONe), carbon-oxygen (CO), or even a hybrid carbon-oxygen-neon (CONe) composition. By means of asteroseismology, it would be possible to discern the internal composition of pulsating white dwarfs, thus differentiating their origins. Therefore, the development of an extended range of robust numerical models with up-to-date input physics that encompass the possible interior compositions is essential to disentangle their chemical structure and, in consequence, its diverse evolutionary pathways and origins. We present two extended grids of fully evolutionary UMWD models designed for asteroseismic studies. Our goal is to provide a theoretical framework to characterize the growing population of ultra-massive ZZ Ceti stars identified primarly through dedicated ground-based photometric campaigns. We focus on disentangling the differences between ONe and CO core compositions. We computed evolutionary sequences for stellar masses between 1.05 . MWD/M 1.29 and total hydrogen content in the range 10-11 . MH/MWD . 10-6 , for both CO- and ONe-core compositions using the LPCODE stellar evolutionary code, incorporating a self-consistent treatment of crucial physical processes such as time-dependent element diffusion and phase separation during core crystallization. These updated models provide a substantial improvement over existing ones, offering a denser and updated grid of in the case of the ONe-core composition and a completely new grid for CO-core compositions, resulting from a rotating progenitor scenario. Our results highlight that asteroseismology remains the most powerful tool for probing the internal composition of these stars.

</details>

### [The environment and nature of MWC 656 in Gaia DR4](https://arxiv.org/abs/2612.15447)
*P. Gandhi (Univ. Southampton), C. S. Stalin, S. Muneer et al.* · `astro-ph.HE` · arXiv:2612.15447v1 · relevance 0.06

- **In one sentence**: Using Gaia DR4 astrometry and spectroscopy, the paper argues that a nearby A0V star about 18 arcsec from the X-ray-emitting post-interaction Be binary MWC 656 is probably a physical companion, and constrains the inner binary's astrometric orbit against stripped-companion and black-hole scenarios.
- **In plain words**: The study looks at MWC 656, a pair of stars that emits X-rays and includes a hot, fast-spinning star that has already exchanged mass with its partner. While checking it, the authors found a third star nearby that appears to move through space in the same way and sits at about the same distance. Their spectra and distance estimates suggest the two are probably physically bound together, though the authors note that the stars' motions are not yet fully consistent with that.
- **Why it matters**: A wide third star that is genuinely bound to the system would help explain how such X-ray binaries form and what kind of companion sits inside them. The inner-orbit limits also bear on whether the hidden partner is a stripped star or a black hole, though the text does not settle that question.
- **Background needed**: - Be star: a rapidly rotating, hot massive star that often has a disc of gas around it.
- Post-interaction binary: two stars where one has transferred mass to the other, changing both.
- Gaia: a European space telescope measuring positions, distances (parallax) and sideways motion (proper motion) of stars very precisely.
- Parallax and proper motion: a star's distance and apparent drift across the sky; stars that are truly paired should show similar values.
- Chance alignment: two unrelated stars appearing close together on the sky by coincidence; the paper estimates how unlikely that is.
- Radial velocity: speed along the line of sight, measured from spectra (light split into colours).
- Photocentre orbit: the small wobble of a star's apparent light centre caused by a hidden companion, measured in milliarcseconds.
- Sigma (2.6σ): a statistical measure of how far two measurements differ, in units of their uncertainty. · level: research-level

<details><summary>Original abstract</summary>

During an investigation of the nature of the X-ray-emitting post-interaction Be binary MWC 656, we serendipitously identified a candidate tertiary star at an angular separation of $\approx$18 arcsec with very similar parallax as well as proper-motion magnitude and direction. Spectroscopic follow-up classifies this as a likely A0V star with a spectroscopic distance and mean radial velocity compatible with MWC 656. The catalogue parallaxes differ by $2.6\sigma$, but calibration against a sample of known visual binaries shows this tolerance to be within astrometric systematic uncertainties. Field densities give a chance-alignment probability of up to $9\times10^{-5}$ for a similarly bright astrometric match within 18 arcsec, and only two of 1002 displaced search positions yield an equally good match for fainter candidates. These facts together favour a physical association. At a common distance of 1.98 kpc, the projected separation is $3.5\times10^4$ au and the relative transverse speed is $0.49\pm0.05$ km s$^{-1}$ (formal error). For the adopted mass and measured transverse speed, binding requires an absolute radial-velocity difference below 0.57 km s$^{-1}$, beyond the precision of current spectra. We find some evidence for a wide and sparse co-moving population around MWC 656. For the inner binary, the 95 per cent upper limit on the photocentre orbit is 0.061 mas at the 59-d period, consistent with a stripped companion. In an alternative black-hole companion scenario, the predicted 0.120-mas orbit of the representative model exceeds the upper limit of the astrometric-orbit fits.

</details>

## Chemical physics

### [Training on sampled conformations brings learned Poisson-Boltzmann solvation to molecular dynamics](https://arxiv.org/abs/2612.14467)
*Yongxian Wu, Junhao Liu* · `q-bio.BM` · arXiv:2612.14467v1 · relevance 0.15

- **In one sentence**: DynaPB trains a learned correction, anchored on generalized Born, to Poisson-Boltzmann solvation energies and forces on sampled conformations so it can be used in molecular dynamics.
- **In plain words**: Simulating a protein in water means modeling how the surrounding solvent pulls on it, and the most accurate standard method (Poisson-Boltzmann) is too slow to compute at every step of a simulation. Cheaper approximations exist but can be inaccurate. This paper reports that a model trained to match Poisson-Boltzmann results, and built on top of a cheaper approximation, tracked the reference more closely on the energy differences and forces that drive simulations.
- **Why it matters**: Accurate and fast solvent models matter for simulating how biomolecules move and change shape, which underlies drug binding and protein function. The text reports results on 14 test peptides and proteins not seen in training, but it is a single preprint-style description and I cannot judge how it holds up on other systems or in longer simulations.
- **Background needed**: - Molecular dynamics: computer simulation of how atoms move over time, using forces derived from an energy function.
- Implicit solvent: representing water as a continuous background rather than explicit molecules, to save computing time.
- Poisson-Boltzmann (PB) equation: a physics equation for electrostatic energy of a charged molecule in salty water; accurate but expensive.
- Generalized Born (GB): a cheaper approximation to PB that many simulation packages use.
- Conformation: a particular 3D shape of a molecule; dynamics depends on energy differences between shapes and on forces.
- Learned model / surrogate: a machine-learning model trained to reproduce the output of a slower calculation.
- Conserved energy: in a stable simulation, total energy should stay roughly constant; drift signals errors in forces. · level: research-level

<details><summary>Original abstract</summary>

Solving the Poisson-Boltzmann (PB) equation at every step of molecular dynamics is too costly, so implicit-solvent simulations typically use generalized Born (GB) approximations. Learned models predict PB energies of single structures, but dynamics depends on energy differences between conformations and on forces. Agreement on single structures is not enough: models trained on them were not closer to PB than GB in conformational energy differences on any of 14 test peptides and proteins. DynaPB instead anchors a learned correction on GB and trains it on PB solutions for protein structures and GB-sampled conformations. On the same systems, none seen in training, it was closer to PB than each of 11 GB variants in conformational energy differences and forces, conserved energy in short simulations and, on a GPU, was a median of 417 times faster per evaluation than serial PB on one CPU core.

</details>

### [Molecules in Neutron-Star Magnetic Fields from a Magnetic Green's Function in Multiresolution Analysis](https://arxiv.org/abs/2612.14894)
*Armen Harutyunyan, Florian A. Bischoff* · `physics.chem-ph` · arXiv:2612.14894v1 · relevance 0.11

- **In one sentence**: A multiresolution-analysis Green's function method for Hartree–Fock calculations extends electronic-structure treatment of H2 and H3 molecules to neutron-star-scale magnetic fields (above 10^12 G), comparing several kernel choices for the magnetic kinetic-energy inverse.
- **In plain words**: The paper asks how molecules behave when placed in extremely strong magnetic fields, like those near neutron stars, where ordinary chemistry rules no longer hold. The authors use a new mathematical technique that works without assuming a special orientation of the molecule and reports that it reaches very high precision. They apply it to hydrogen molecules and three-hydrogen clusters across a wide range of field strengths.
- **Why it matters**: Molecules in such fields are relevant to the atmospheres of magnetars and other neutron stars, which are hard to model with existing methods. The text claims the method extends feasible field strengths by several orders of magnitude, but its applicability beyond the hydrogen cases shown is not established in the given text.
- **Background needed**: - Magnetic field strength is often given in gauss (G); the paper uses units of B0, the atomic unit of magnetic field, with 10^12 G ≈ 425 B0.
- Hartree–Fock: an approximate method for computing how electrons are arranged in a molecule.
- Green's function: a mathematical tool for solving equations by inverting an operator; here it inverts the kinetic energy of electrons in a magnetic field.
- Multiresolution analysis (MRA): a way of representing functions at multiple scales, giving controllable numerical precision.
- Gauge-origin invariance: the physical energy should not depend on the arbitrary choice of origin in the vector potential used to describe the field.
- Potential energy surface: how a molecule's energy changes with the positions of its atoms; equilibrium geometries are its minima.
- Zeeman term: the energy shift of electron spin in a magnetic field; diamagnetic and harmonic terms come from the orbital motion. · level: research-level

<details><summary>Original abstract</summary>

The electronic structure of molecules in a magnetic field of more than $B=10^{12}\,\text{G} = 425\,B_0$ is computed using a new Green's function approach in multiresolution analysis (MRA) in the Hartree--Fock formalism, extending the treatable field strengths by several orders of magnitude. No specific structure or orientation, e.g. along the magnetic field, of the molecule is required. The results are shown to have \si{\micro\hartree} accuracy. We determine the potential energy surface of triplet $\mathrm{H}_2$ at $1$, $10$, and $100\,B_0$ and the equilibrium geometries of quartet $\mathrm{H}_3$ from $1$ to $1000\,B_0$. The Green's function ansatz inverts the magnetic kinetic energy $\pi^2/2m$ with $\pi = p + eA$ to solve the integral Hartree--Fock equation. Different kernels for the Green's function are derived and discussed: the bound-state Helmholtz kernel inverts on only the canonical kinetic energy operator $p^2/2m$, the Mehler kernel includes the diamagnetic, harmonic potential, and two magnetic kernel variants also include the Zeeman term. All kernels give gauge-origin invariant energies up to the precision threshold of MRA.

</details>

## Materials science

### [Microscopic Origin of Avoided Crossings and Tunable Spin Hall Response in Bilayer Altermagnet Ni2I4](https://arxiv.org/abs/2612.14883)
*Ajit Singh Jhala, Poorva Singh* · `cond-mat.mtrl-sci` · arXiv:2612.14883v1 · relevance 0.14

- **In one sentence**: First-principles and symmetry-constrained tight-binding study of bilayer Ni2I4 as a compensated A-type altermagnet, tracing its spin-split avoided crossings to interlayer hybridization and reporting a finite, Fermi-level-tunable spin Hall response with spin-orbit coupling.
- **In plain words**: Magnets usually have electron spins that line up in one direction, but some antiferromagnets have opposite spins arranged so that electron bands still split by spin even though the net magnetization cancels out. This paper studies a two-layer nickel iodide material (Ni2I4) that behaves this way. The authors combine computer calculations of the material's energy and electronic structure with a simplified model, and report that the spin-split band gaps come from electrons hopping between the two layers, and that the spin Hall response can be increased by changing the Fermi level (the energy cutoff that sets which electron states are filled).
- **Why it matters**: Altermagnets are a recently studied class of magnets that may allow spin-dependent electronic effects without a net magnetic field, which is of interest for spintronics. The text supports the specific findings about this material's band structure and tunability, but it does not show device performance or experimental confirmation, so its broader significance is still uncertain.
- **Background needed**: - Antiferromagnet: a magnet whose neighboring atomic spins point in opposite directions, so the net magnetization is roughly zero.
- Altermagnet: a class of compensated magnets in which electron bands are spin-split even without spin-orbit coupling, yet the net magnetization is zero.
- Spin-orbit coupling (SOC): a relativistic interaction linking an electron's spin to its motion, needed for effects like the spin Hall response.
- Spin Hall effect: a sideways flow of spin-up and spin-down electrons produced by an applied electric current; conductivity measures its strength.
- Band structure and avoided crossings: electron energy levels plotted against momentum; when two bands would cross but instead repel, the gap at the crossing is an avoided crossing.
- Tight-binding / Slater-Koster model: a simplified model in which electrons hop between atomic orbitals, with hopping strengths fitted to calculations.
- Wannier functions: localized orbital-like functions built from the calculated electron states, used to compute properties such as conductivity.
- Fermi level: the energy up to which electron states are filled; shifting it changes which states contribute to transport. · level: research-level

<details><summary>Original abstract</summary>

We investigate bilayer Ni2I4 as a compensated A-type altermagnet using first-principles calculations, spin-group symmetry analysis, and a symmetry-constrained multiorbital Slater-Koster model. First-principles total-energy calculations reveal that the A-type antiferromagnetic (AFM) configuration is energetically favored among the magnetic configurations considered. In the absence of spin-orbit coupling (SOC), the antiunitary spin-group operation TC2(110) enforces degeneracy along the Gamma-M diagonals of the Brillouin zone while allowing nonrelativistic spin splitting along Gamma-X and Gamma-Y. Along these spin-split directions, orbital-resolved first-principles calculations reveal avoided crossings involving hybridized Ni 3d_xy, 3d_xz, and 3d_yz states and I 5p_x and 5p_y states. A Slater-Koster model fitted to the Gamma-X dispersion reproduces the avoided crossings, while the corresponding Gamma-Y bands follow from symmetry without independent refitting. The avoided crossings originate from interlayer hybridization. Staggered exchange modifies the orbital character of the electronic states, producing different effective couplings and unequal gaps in the two spin channels. We verify the interlayer origin of the gaps by varying the interlayer hopping strength in the tight-binding model and the layer separation in first-principles calculations. Compression enhances the spin-resolved gaps, while increasing the layer separation suppresses them. With SOC, the relativistic magnetic symmetry forbids a net linear anomalous Hall response while allowing a finite spin Hall response. Wannier-based calculations show that the spin Hall conductivity sigma_xy is strongly enhanced upon lowering the Fermi level.

</details>

### [A large language model mined database of defect levels in semiconductors](https://arxiv.org/abs/2612.14243)
*Md Habibur Rahman, Yi Yang, Arun Mannodi-Kanakkithodi* · `cond-mat.mtrl-sci` · arXiv:2612.14243v1 · relevance 0.14

- **In one sentence**: The paper presents DefectLevelDB, a curated database of 32,118 point-defect energy levels in 446 semiconductors, extracted from 1,256 papers with large language models and checked against sources for a 130-level sample.
- **In plain words**: Semiconductors, the materials inside computer chips and solar cells, often contain tiny flaws in their crystal structure that can give up or grab electric charge. Researchers have measured and calculated the energy levels of these flaws in many papers, but the numbers are hard to compare because each study uses different methods and conventions. The authors used AI language models to read the literature and pull out about 32,000 of these levels, recording for each one the reference points and method used, and they released the results as data files and a searchable website.
- **Why it matters**: A single, consistently organized collection of defect levels could help researchers compare calculated and measured values, match an experimental signal to candidate defects, and choose dopants. The text does not report how much these uses improve actual device work, and the accuracy of the AI-extracted records rests on a manual check of only 130 levels from 26 papers.
- **Background needed**: - Point defect: a single atom missing, out of place, or swapped in a crystal lattice.
- Defect level: an energy value, measured inside the band gap, at which a defect can gain or lose an electron.
- Band gap: the energy window between the filled and empty electron bands of a semiconductor; levels are usually reported relative to these band edges.
- Charge states: the electrical states a defect can take on, which affect how its energy level is defined.
- Dopant: an impurity added on purpose to change a semiconductor's electrical behavior.
- Large language model (LLM) extraction: using AI text models to read papers and pull out structured data; the paper reports both an initial extraction and independent re-reading by several models, with a manual spot check. · level: research-level

<details><summary>Original abstract</summary>

Point defects can supply charge carriers or trap them in semiconductors. However, published defect levels are difficult to compare because studies use different calculation methods, band gaps, energy references, and defect labels. Here, we present \texttt{DefectLevelDB}, a database of 32,118 defect levels from 1,256 papers for 446 semiconductors, including 1,712 experimental levels. Each record links the reported energy to its reference band edge, band gap, calculation or measurement method, charge states, and the passage or table cell of the source from which it was read. We used Opus~5.0 to collect the levels from papers and published datasets, and four additional models, GPT Sol~6.1, Opus~5.5, Muse Spark~1.3, and Fable~5.2, to read every source again without seeing the stored values. A manual check of 130 levels named in 26 papers compared each record with its source. The records are released as data files and a searchable website for comparing calculated and measured levels, finding candidate defects for an experimental signal, and selecting dopants.

</details>

## Soft matter and polymers

### [Field-driven structure formation in colloidal polymers of magnetic nanoparticles](https://arxiv.org/abs/2612.14998)
*Deniz Mostarac, Sofia S. Kantorovich, Philip J. Camp* · `cond-mat.soft` · arXiv:2612.14998v1 · relevance 0.12

- **In one sentence**: Large-scale Brownian-dynamics simulations with the egg model show that magnetic fields can drive irreversible aggregation of finite-anisotropy magnetic nanoparticle colloidal polymers into globular or prolate clusters, and that cluster morphology and particle-level structure are largely insensitive to anisotropy while polymer persistence length and orientation are not.
- **In plain words**: This paper uses computer simulations to study how tiny magnetic particles suspended in a liquid stick together into chains and clumps when a magnetic field is applied. The particles are only weakly attracted to each other on their own, so the field is what sets the assembly in motion. The authors report that the field produces either round clusters or elongated ones, depending on how strong the magnetic pull is compared with the attraction from the surrounding liquid.
- **Why it matters**: Controlling how magnetic nanoparticles self-assemble could matter for materials whose response to magnetic fields is tuned by structure. The text does not say which applications it targets, so any link to practical uses is unconfirmed here.
- **Background needed**: - Magnetic nanoparticles: particles tens of nanometres across that respond to magnetic fields.
- Colloid: fine particles dispersed in a liquid, which stay suspended and jiggle from collisions with the liquid molecules.
- Colloidal polymer: a chain or cluster of such particles linked together, behaving somewhat like a polymer.
- Magnetic anisotropy: the preference of a particle's magnetization to point along certain directions; "finite" means it is neither absent nor infinitely strong.
- Dipole-dipole interaction: the magnetic attraction or repulsion between two small magnets.
- Brownian dynamics simulation: a computer method that moves particles according to random thermal jiggling and their forces.
- Structure factor, Voronoi tessellation: standard tools for measuring spacing and local neighbourhoods of particles in a cluster.
- Persistence length: how far a chain stays straight before bending. · level: research-level

<details><summary>Original abstract</summary>

Colloidal polymers of magnetic nanoparticles (MNPs) with finite magnetic anisotropy are studied using large-scale Brownian-dynamics simulations and the egg model. Such systems exhibit enhanced magnetic response relative to conventional magnetic fluids. The MNPs interact via magnetic dipole-dipole and attractive central potentials, the latter mimicking solvent-mediated interactions in the suspension. The dipole-dipole interaction strength is sufficiently low that aggregation is not spontaneous; applied magnetic fields are used to drive and control self-assembly. The colloidal polymers exhibit irreversible, field-induced aggregation to form either globular or prolate clusters, depending on the balance between the magnetic and solvent-mediated interactions. The static structure factor reveals layering in the elongated clusters perpendicular to the field. Voronoi tessellation shows field-induced swelling and that the local environments of the MNPs can be resolved into distinct geometries forming core, shell, intermediate, and surface layers. To determine which structural properties are sensitive to magnetic anisotropy, the results are compared with zero- and infinite-anisotropy limiting cases. The field-induced cluster morphology and particle-level internal structure are largely independent of anisotropy, whereas the persistence length and orientation of the polymers within the clusters are not. These results identify the structural scale where finite anisotropy must be retained.

</details>

### [A critical size for heteroclinic switching in active nematics](https://arxiv.org/abs/2612.13780)
*Zhenlu Cui* · `cond-mat.soft` · arXiv:2612.13780v1 · relevance 0.06

- **In one sentence**: In two-dimensional Beris–Edwards active nematics, a heteroclinic cycle between orthogonal aligned states governs the dynamics between the first instability and chaos, with a parameter-free eigenvalue theory predicting its stability loss, a size-dependent existence window of 15–87 correlation lengths, and noise-induced switching.
- **In plain words**: Active nematics are materials made of self-driven units, such as cell skeletons, swimming bacteria or cell layers, that flow on their own and can become chaotic when pushed hard. This paper studies the calm-then-burst pattern that appears just before that chaos: the material sits almost still, then suddenly rotates its molecular alignment by 90 degrees, and repeats. The authors give a theory based on the stability numbers of the two aligned states that predicts when this pattern breaks down, and they check it with detailed simulations.
- **Why it matters**: The work offers a predictive, parameter-free account of how order gives way to chaos in active matter, and it shows how the size of the confining box controls whether the pattern exists. The text does not establish links to specific experiments, so any application to real biological or synthetic systems remains open.
- **Background needed**: - Active nematic: a fluid of rod-like units with local alignment (a director) that is driven to flow by its own internal activity.
- Beris–Edwards theory: a continuum model that tracks both the flow and the alignment (the tensor order parameter) of such a fluid.
- Heteroclinic cycle: a loop of unstable states, each leading to the next, so the system repeatedly visits them in turn.
- Eigenvalues: numbers describing whether a small disturbance grows or decays near a state; they set when the cycle loses stability.
- Correlation length: the typical distance over which the alignment stays coherent; the box size is measured in these units.
- Period doubling: a standard route in which a repeating pattern splits into one with twice the period, leading toward chaos. · level: research-level

<details><summary>Original abstract</summary>

Active nematics, such as cytoskeletal networks, bacterial suspensions and cell monolayers, flow spontaneously and become chaotic at high activity. What governs the dynamics between the first instability and chaos, and how confinement shapes it, remains poorly understood. Here, in the Beris--Edwards theory of two-dimensional active nematics, we show this regime is governed by a heteroclinic cycle between two orthogonally aligned states: quiescent intervals alternate with bursts rotating the director by $90^\circ$. An exact, parameter-free theory based on the eigenvalues of the aligned states predicts where the cycle loses stability and how the burst period diverges beyond it. Resolved simulations confirm the return-map slope to four digits and the predicted period divergence. Under noise, the cycle turns into nearly periodic switching whose interval grows logarithmically with inverse noise strength, at a rate set by these eigenvalues. The cycle exists only below a critical size of 15--87 correlation lengths, because in larger domains localized shear bands persist up to an intrinsic activity. Contractile activity gives a cycle born at onset, and a box with free-slip walls also supports one; both are limited by transverse eigenvalues. Beyond the cycle, period doubling leads to chaos whose unstable directions multiply with domain size.

</details>

## AI for chemistry and materials

### [Finite-Temperature Potential Energy Surfaces for Universal Machine Learning Interatomic Potentials](https://arxiv.org/abs/2612.14588)
*Abhishek Ojha, Hafijullah Rajaullah Khan, Shubham Sharma et al.* · `cond-mat.mtrl-sci` · arXiv:2612.14588v1 · relevance 0.38

- **In one sentence**: The paper proposes building training data for universal machine-learning interatomic potentials from one frozen-phonon configuration per material (atoms displaced along all vibrational modes at once), instead of many molecular-dynamics snapshots, and reports that the resulting FiTPES-trained MACE model performs comparably to the MD-sampled MatPES model on energies, forces, stresses, relaxations and vibrational frequencies.
- **In plain words**: Computer models that predict how atoms push and pull on each other learn from quantum-physics calculations, but those calculations mostly cover tidy, settled crystal structures, so the models are weak when atoms are jiggled away from rest. The usual fix is to run long simulations of shaking atoms and pick out many snapshots, which is costly. This work shows that one carefully displaced structure per material, set up from each material's own vibration pattern, can train a comparable model.
- **Why it matters**: Cutting the training data from millions of simulation steps to one structure per material could make it much cheaper to build these models, which matter for screening new materials. The text only reports comparison against one MD-sampled model on a set of test structures from MatterGen, so how broadly the approach holds is not yet shown.
- **Background needed**: - Interatomic potential: a fast formula or machine-learned model that estimates the energy and forces between atoms, standing in for slow quantum calculations.
- Density functional theory (DFT): the quantum-mechanical method used to produce the reference energies and forces.
- Potential softening: models trained mostly on relaxed (low-energy) structures underestimate the forces on atoms that are displaced from equilibrium.
- Phonons: collective vibration modes of a crystal lattice; the frozen-phonon method displaces atoms along these modes to mimic thermal motion.
- Molecular dynamics (MD): simulating how atoms move over time at a set temperature, used here as the older way of sampling distorted structures.
- MatterGen and MatPES: a generative model that proposes new materials, and an existing dataset/model fine-tuned on MD snapshots, used here as a benchmark. · level: research-level
- Matched keywords: molecular, materials discovery

<details><summary>Original abstract</summary>

Universal machine learning interatomic potentials (uMLIPs) are trained on large databases of density functional theory (DFT) calculations, which are dominated by relaxed structures. uMLIPs trained on such data underestimate the forces on atoms away from equilibrium, an effect known as potential softening. Finite-temperature configurations reduce this softening and are obtained either by rattling the atoms at random or by selecting snapshots from millions of molecular dynamics (MD) steps. In this work, we show that MD sampling can be replaced by a single configuration per material, which we generate with the one-shot frozen-phonon method. The atoms of each material are displaced along all phonon modes at once, at a temperature set from its own phonon spectrum. Using this method, we construct the FiTPES dataset and train a MACE model on it from scratch. To illustrate its use in materials discovery, we test the model on unrelaxed structures from the generative model MatterGen and compare it with the MatPES model, a model fine-tuned on MD-sampled configurations. We find that both models are of comparable accuracy for energies, forces and stresses, relax most structures to the DFT minimum and reproduce DFT vibrational frequencies. The FiTPES model reaches this accuracy after training from scratch on a single configuration per material, which enables the fast generation of training data for uMLIPs.

</details>

### [Beyond Shared Metrics: Learning Target-Aware Metrics for Protein-Ligand Affinity Ranking](https://arxiv.org/abs/2612.14272)
*Kelin Wu, Xin Hong, Jingbo Hu et al.* · `cs.LG` · arXiv:2612.14272v1 · relevance 0.31

- **In one sentence**: The paper argues that protein-ligand retrieval models should use a separate, target-specific scoring metric for each protein rather than one shared metric, and proposes DrugLens, which keeps a shared Lorentz representation space while adding lightweight target-conditioned metrics.
- **In plain words**: Drug discovery often means ranking candidate molecules by how strongly they stick to a particular protein target. Current AI models use one common scoring rule for all targets, even though different proteins may prefer different kinds of molecular differences. The authors show in theory that a single shared scoring rule cannot satisfy all targets once their preferences differ enough, and they build a model, DrugLens, that adjusts the scoring rule for each target.
- **Why it matters**: Ranking molecules by binding strength is a core step in choosing which compounds to test in the lab, so a more accurate ranking could save effort. The text reports gains on affinity-ranking benchmarks, activity-cliff prediction (cases where small chemical changes cause large potency shifts), and adapting to new targets with only five labeled ligands; how much these translate to real drug projects is not shown in the text.
- **Background needed**: - Binding affinity: how tightly a small molecule (ligand) binds a protein; higher affinity usually means a stronger candidate drug.
- Ranking/retrieval: ordering candidate molecules by predicted affinity for a target, rather than predicting exact values.
- Representation learning: training a model to turn molecules and proteins into numerical vectors that capture their features.
- Scoring metric: the rule that measures how close or compatible a protein and ligand vector are; here, a distance-like measure.
- Lorentz space: a geometric space used to embed hierarchical data; the paper keeps one such space shared across targets.
- Activity cliff: a pair of molecules that are structurally very similar but differ greatly in potency.
- Few-shot adaptation: adjusting a model to a new target using only a handful (here five) of labeled examples. · level: research-level
- Matched keywords: drug discovery, protein

<details><summary>Original abstract</summary>

Protein--ligand affinity ranking is a fundamental task in drug discovery, where candidate molecules are prioritized according to their relative binding affinity for a given target. Recent protein--ligand retrieval models have substantially improved representation learning, yet they all rely on a shared scoring metric across protein targets. This assumption overlooks the heterogeneous criteria by which different targets distinguish ligand variations. We show theoretically that, as target-specific ranking preferences become increasingly heterogeneous, no single shared metric can simultaneously satisfy all protein targets. Motivated by this insight, we propose DrugLens, a target-aware scoring framework that preserves a shared Lorentz representation space while learning lightweight target-aware metrics through target-conditioned adaptation. Extensive experiments demonstrate that DrugLens establishes state-of-the-art performance on affinity-ranking benchmarks, improves activity-cliff prediction, and efficiently adapts to previously unseen protein targets using only five labeled ligands, highlighting the practical value of target-aware metrics for drug discovery.

</details>

## Biochemistry

### [Measuring Spatially Resolved Metabolic Enzyme Activity in Reproductive Tissues](https://www.biorxiv.org/content/10.64898/2026.12.06.771704v1)
*Carrow, E. L.; Slaughter, M.; Geyer, C. B. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.06.771704 v1 · relevance 0.08

- **In one sentence**: A low-cost histochemical protocol that stains unfixed reproductive tissue sections with nitroblue tetrazolium to map oxidoreductase enzyme activity (demonstrated with lactate dehydrogenase and succinate dehydrogenase) alongside fluorescent cell labels, with image-based quantification.
- **In plain words**: Cells in reproductive tissues work at different metabolic rates depending on where they sit in the tissue. This paper describes a simple staining method that shows where enzymes are actually active in thin slices of unfixed tissue, rather than only measuring how much of each enzyme is present. The authors tested it on mouse testis, comparing regions of sperm-producing tissue and mice lacking a testis-specific lactate dehydrogenase enzyme.
- **Why it matters**: Most tools either break tissue apart or measure enzyme amounts, which can miss what the enzymes are doing in place. The method is presented as a cheap complement to spatial omics, aimed at generating hypotheses about metabolic organization; the text does not show how well it performs against other methods, so its wider value is not established here.
- **Background needed**: - Metabolism: cells convert sugars and fuels into energy using enzymes.
- Oxidoreductase enzymes: enzymes that move electrons between molecules; lactate dehydrogenase (LDH) and succinate dehydrogenase (SDH) are examples.
- Histochemistry: staining thin tissue slices so activity can be seen under a microscope.
- Nitroblue tetrazolium (NBT): a colourless dye that turns into an insoluble dark purple deposit (formazan) when enzymes reduce it, marking where activity occurs.
- Fluorescent co-labelling: extra dyes that show cell structures so the activity can be assigned to specific cell types or compartments.
- Spermatogenesis: the process by which sperm are produced in the testis, organised into stages.
- Cryopreservation: freezing tissue to preserve it for sectioning.
- Knockout mice: animals lacking a specific gene, here LDHC, used to test the enzyme's role. · level: intermediate

<details><summary>Original abstract</summary>

Reproductive tissues are metabolically heterogeneous, comprising distinct cell populations with physiological states that depend on their spatial organization and interactions with neighboring cells. Current methods for studying cellular metabolism often require tissue dissociation or rely on molecular abundance measurements rather than biochemical activity. Here, we describe a straightforward, low-cost, adaptable histochemical method for spatially resolving oxidoreductase enzyme activity in unfixed reproductive tissues. The method couples substrate-dependent reduction of nitroblue tetrazolium to insoluble formazan with fluorescent co-labeling of cellular or subcellular structures, enabling spatial segmentation and relative quantification of enzyme activity. We describe procedures for cryopreservation of delicate reproductive tissues, endpoint and time-series activity assays, and computational image analysis. Using lactate dehydrogenase (LDH) activity in the mouse seminiferous epithelium as a proof of concept, we demonstrate spatial differences in enzyme activity across spermatogenic compartments and epithelial stages, as well as genotype-associated differences in activity in mice lacking testis-specific lactate dehydrogenase C (LDHC). The method can be readily tailored to investigate alternative oxidoreductase reactions by choosing specific reaction substrates and cofactors. The method's adaptability is demonstrated using succinate dehydrogenase activity staining. This relatively low-cost and straightforward approach provides a practical complement to spatial omics technologies for generating and testing hypotheses concerning the functional metabolic organization of reproductive tissues.

</details>

### [Designed Binders for Therapeutic Modulation of Tau](https://www.biorxiv.org/content/10.64898/2026.12.05.771650v1)
*Liu, C.; Han, H. L.; Axell, E. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.05.771650 v1 · relevance 0.05

- **In one sentence**: Deep learning-designed compact binders that target the aggregation-prone VQIINK and VQIVYK motifs of tau show nanomolar affinity, inhibit and reverse tau fibril formation in vitro, and reduce tau in cell models when built into degradation-tagging constructs.
- **In plain words**: Tau is a protein that clumps into tangled fibers inside brain cells in Alzheimer's disease and related conditions. The authors used AI-based protein design to build small molecules, made of protein, that grab onto two short stretches of tau that drive this clumping. In lab and cell experiments, these binders slowed fiber formation, helped break up existing fibers, and when attached to a tag that marks proteins for destruction, led to substantial removal of tau.
- **Why it matters**: Tau has been hard to drug because it lacks a stable shape, so designing binders that work against its aggregation core is a notable step if it holds up. The text reports only in vitro and cell-model work plus a limited mRNA delivery result, so whether this applies to living brains or patients is not shown here.
- **Background needed**: - Tau: a brain protein that normally stabilizes internal cell tracks but can misfold and clump into fibers in Alzheimer's and other tauopathies.
- Hexapeptide motifs: short six-amino-acid sequences within tau that seed aggregation.
- Intrinsically disordered protein: one without a fixed 3D shape, making it hard for drugs to bind selectively.
- Binder affinity (nM): how tightly a molecule grips its target; lower nanomolar numbers mean tighter binding.
- Substoichiometric: working at less than one binder per tau molecule.
- bioPROTAC: a designed protein that links a target to the cell's garbage-disposal machinery to remove it.
- mRNA/lipid nanoparticles: a delivery method that gets genetic instructions into cells so they make the binder themselves. · level: research-level

<details><summary>Original abstract</summary>

Tau aggregation, a hallmark of Alzheimer's disease and other tauopathies, is driven by two short hexapeptide motifs, VQIINK and VQIVYK, within the microtubule-binding repeat domain. The intrinsic disorder of tau has made high-affinity selective targeting exceptionally difficult. Using deep learning-based protein design, we created compact binders that engage these sequence motifs with affinities ranging from 4 to 65 nM. The designs bind both monomeric tau and mature fibrils, potently inhibit tau fibril formation at substoichiometric ratios and promote disassembly of preformed fibrils in vitro. In cell models, the designs block fibril formation, and when engineered into bioPROTACs, lead to substantial tau clearance. Lipid nanoparticle delivery of binder-encoding mRNA showed reduction of phosphorylated tau in solution. These results establish de novo design as a programmable strategy for targeting the tau aggregation core and provide a foundation for developing next-generation therapeutics across the spectrum of tauopathies.

</details>

## Pharmacology and drug discovery

### [Early assessment of the pro-arrhythmic risk of pre-clinical drugs](https://www.biorxiv.org/content/10.64898/2026.12.06.771753v1)
*Heitmann, S.; Atif, M.; Arjunan, S. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.06.771753 v1 · relevance 0.06

- **In one sentence**: A proposed early-stage cardiac safety screen predicts a drug's pro-arrhythmic risk from its effect on hERG and Cav1.2 channels measured at one test concentration, using an "axis of arrhythmia" concept.
- **In plain words**: Some drugs have been withdrawn from the market because they can trigger dangerous heart rhythm problems. This paper describes a way to flag that risk early in development, using lab measurements of how a candidate drug affects two heart-cell ion channels at a single concentration. The text presents this as a practical triage method rather than a full safety test.
- **Why it matters**: Heart-rhythm side effects are a leading reason drugs are pulled, so earlier and cheaper screening could matter for drug developers and regulators. The text does not report validation results or how well the approach performs, so its real-world value is not yet shown here.
- **Background needed**: - Arrhythmia: an irregular or dangerous heartbeat.
- Ventricle action potential: the electrical pulse that makes the heart's main pumping chamber contract and reset. Its "repolarization" phase is the reset step.
- IKr current and hERG channel: a potassium ion flow through the hERG protein that helps reset the heart's electrical pulse. Blocking it by a drug is the main known cause of the withdrawn drugs mentioned.
- Cav1.2 channel: a calcium channel that drives the pulse in the opposite direction, counterbalancing potassium flow.
- Multi-channel assay: a test that measures several ion channels together, rather than one.
- Single test concentration: drug candidates are often tested at just one dose early on, which limits the data available.
- Axis of arrhythmia: a mathematical concept from the paper used to turn the two channel effects into a risk prediction. · level: research-level

<details><summary>Original abstract</summary>

Cardiac safety is a major concern for drug developers and regulators. Approximately one quarter of drugs withdrawn from the market between 1990 and 2006 were due to potentially lethal proarrhythmic side-effects. All of those drugs were found to interfere with the repolarization phase of the ventricular action potential by blocking the delayed rectifier potassium current (IKr) which is carried by the human ether-a-go-go related gene (hERG) channel. As a result, international safety guidelines now require drugs to be screened for hERG block prior to conducting clinical trials. Yet the hERG test ignores the contributions of other ion currents that counterbalance IKr. Multi-channel assays thus promise more accurate predictions of proarrhythmic risk, provided they can be applied in a practical manner. In the early stages of development, drug candidates are usually only tested at a single concentration. The present study presents a multi-channel assay which can be used to triage safety screening during the earliest stages of development. It uses the mathematical concept of the axis of arrhythmia to predict the pro-arrhythmic risk of a drug directly from its effect on the hERG and Cav1.2 channels at a single test concentration.

</details>

### [Modulation of NOD2 Activation through Structural Modifications of Muramyl Dipeptide](https://www.biorxiv.org/content/10.64898/2026.12.07.771232v1)
*Ocius, K. L.; Wittle, L.; Chordia, M. D. et al.* · `pharmacology and toxicology` · bioRxiv doi:10.64898/2026.12.07.771232 v1 · relevance 0.05

- **In one sentence**: A medicinal chemistry study that screens a diversity library for NOD2 agonists, then systematically modifies the minimal natural agonist muramyl dipeptide (MDP) through acylation, esterification, dimerization and ProTide phosphate masking to tune its NF-κB and immune activity, including with LPS co-stimulation.
- **In plain words**: The immune system uses a sensor protein called NOD2 to detect fragments of bacterial cell walls. A natural fragment, MDP, activates it well but breaks down quickly in the body, so it is hard to use as a drug. The authors screened a large set of compounds, found only weak hits, and then chemically altered the MDP molecule in a set of related versions to see how strongly each one switches on the sensor and what immune signals it produces.</plain>
<parameter name="why">NOD2 is linked to vaccine adjuvants, cancer immunotherapy and, according to the text, possibly disorders of the central nervous system, so a way to tune its activity could matter for those uses. The text does not report in vivo results or clinical outcomes, so its practical significance remains to be shown.</why>
<parameter name="background">- NOD2 is an intracellular immune sensor that detects bacterial peptidoglycan, a sugar-and-peptide mesh that forms bacterial cell walls.
- MDP (muramyl dipeptide) is the smallest natural molecule that activates NOD2.
- NF-κB is a central switch that turns on inflammatory genes when immune sensors fire.
- LPS (lipopolysaccharide) is a bacterial surface molecule that triggers a separate immune pathway; studying them together shows how signals combine.
- Medicinal chemistry terms: "acylation" adds fatty chains to sugar hydroxyl groups to make a molecule more fat-soluble; "ProTide" is a prodrug trick that masks a phosphate so it can enter cells and be released later.
- A "high-throughput screen" tests tens of thousands of compounds automatically; 72 weak hits were found from 25,260 compounds.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Nucleotide-binding oligomerization domain-containing protein 2 (NOD2) is a central innate immune sensor of bacterial peptidoglycan, essential for maintaining intestinal homeostasis and shaping adaptive immunity. Alongside its established roles in vaccine adjuvancy and cancer immunotherapy, the detection of NOD2 agonists within the central nervous system has broadened the range of disorders in which NOD2 pharmacology may be relevant. However, the therapeutic use of muramyl dipeptide (MDP), the minimal natural NOD2 agonist, is constrained by unfavorable pharmacological properties and rapid systemic clearance. A high-throughput screen of a 25,260-compound diversity library against a NOD2 reporter line yielded 72 modestly active hits, none approaching the potency of MDP, which led us to return to structural modification of the MDP scaffold. We then developed a modular chemical library that integrates carbohydrate hydroxyl acylation, peptide esterification, cysteine-enabled dimerization, and ProTide-based phosphate masking to systematically tune NOD2 agonism. Lipophilic masking of MurNAc hydroxyl groups and structural modification of the iso-D-Glu residue modulated NOD2 agonist activity, with the resulting compounds exhibiting distinct effects on NF-{kappa}B signaling and immune responses, particularly during co-stimulation with LPS. Together, these analogs define a framework for tuning the potency and immune output of NOD2 agonists.

</details>

## Computational and systems biology

### [GRNBench: from raw counts to held-out evaluation of gene regulatory network inference in single-cell RNA-seq](https://www.biorxiv.org/content/10.64898/2026.12.07.771939v1)
*Bambini, G.; De Santis, L.; Mascaro, L. et al.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.07.771939 v1 · relevance 0.19

- **In one sentence**: GRNBench is an open-source framework for reproducibly benchmarking gene regulatory network inference from raw single-cell RNA-seq counts, using held-out CollecTRI reference interactions and multi-dataset evaluation.
- **In plain words**: Scientists want to work out which genes switch other genes on or off, using measurements of gene activity in individual cells. Different studies process the data and score results in different ways, which makes them hard to compare. This paper presents a shared, open framework that applies the same steps and scoring to 159 public datasets, and reports which simple approaches held up best.
- **Why it matters**: Comparing methods fairly is a common problem in computational biology, and the authors argue that results can vary a lot from one dataset to another, so single-dataset comparisons may mislead. The findings suggest fixed preprocessing and simple expression-based methods as sensible starting points, though the text does not show how these carry over to other tasks or fields.
- **Background needed**: - Gene regulatory network: a map of which genes influence which other genes.
- Single-cell RNA-seq: a method that counts how active each gene is in each individual cell.
- Raw counts: the unprocessed numbers from sequencing, before cleaning and normalization.
- CollecTRI: a curated reference collection of known gene-to-gene regulatory interactions, used here as the answer key.
- Held-out evaluation: testing on reference interactions that were not used to choose the pipeline, to avoid tuning to the test.
- AUPRC (area under the precision-recall curve): a score of how well predicted edges match known ones, especially when true edges are rare.
- Mutual information, GENIE3, Pearson correlation: examples of methods that score how strongly pairs of genes are linked.
- Cis-regulatory motif prior: extra evidence from DNA sequence patterns showing where a regulator could bind near a gene.
- Doublets: cell measurements that accidentally capture two cells together. · level: research-level

<details><summary>Original abstract</summary>

Benchmarks of gene regulatory network inference from single-cell RNA sequencing differ in how they process the data, use reference interactions and summarize accuracy. GRNBench is an open-source framework that makes these choices reproducible from raw counts to network evaluation. It builds preprocessing pipelines from an evidence-graded knowledge base, gives all methods the same inputs and scores them on reference interactions held out from pipeline selection. Across six preregistered experiments on 159 public datasets, agreement with CollecTRI varied widely across datasets. In a non-blind comparison, a fixed preprocessing pipeline outscored one selected by edge stability, including with added doublets or damaged cells. Among 28 methods run at default settings, mutual information outscored several tree-ensemble and regression methods. It also ran much faster than GENIE3 in separate timing measurements. Different methods typically shared few of their top-ranked edges. Adding a cis-regulatory motif prior increased agreement with CollecTRI for all three methods tested. For Pearson co-expression, the prior increased the AUPRC ratio in 117 of 119 datasets from distinct studies and improved mean early precision. Together, these findings support fixed preprocessing and simple expression-based methods as starting points and show why comparisons need to span multiple datasets.

</details>

### [LipidBoltz: fine-tuning a co-folding method for structure prediction of non-annular lipid-protein complexes](https://www.biorxiv.org/content/10.64898/2026.12.05.771604v1)
*Yang, L.-Y.; Luo, Y.; McShan, A. C.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.05.771604 v1 · relevance 0.13

- **In one sentence**: LipidBoltz fine-tunes the Boltz-1 co-folding model on 1,839 experimental non-annular lipid-protein complexes, adding protein-based rigid alignment and a diffusion loss weighted toward lipid coordinates and interface geometry, to better predict lipid binding poses.
- **In plain words**: Proteins often grab fat-like molecules called lipids at specific pockets, and these pairings help control immune signals, fat transport, and cell messaging. Existing general-purpose prediction tools often place these lipids in the wrong spot or in physically implausible shapes. The authors retrained an open-source model on experimentally solved lipid-protein structures and reported better lipid placement on 54 held-out test complexes than the original model and AlphaFold 3.
- **Why it matters**: Predicting where lipids sit on proteins is a gap in tools used for drug and biology research, so a more accurate and open model could help researchers generate hypotheses to test in the lab. The text reports gains on a benchmark but notes that generalization to structurally distant complexes remains challenging, so its wider usefulness is not yet established.
- **Background needed**: - Lipids: fat-like molecules that cells use for membranes, signaling, and energy.
- Protein-ligand binding: how a small molecule fits into a protein pocket; "non-annular" means the lipid binds a specific pocket rather than surrounding the protein in a membrane-like ring.
- Co-folding: predicting the 3D structure of a protein and a bound molecule together from sequence and chemical information.
- Boltz-1 and AlphaFold 3: AI models for predicting biomolecular structures; LipidBoltz is a fine-tuned version of Boltz-1.
- Fine-tuning: further training a pretrained model on a narrower dataset.
- RMSD (root-mean-square deviation): average distance between predicted and experimental atom positions; a 3 Å threshold is a common success cutoff.
- PoseBusters validity: a check that a predicted molecular pose obeys basic physical and chemical rules.
- LDDT and TM-score: standard measures of how accurately a predicted protein structure matches the experimental one. · level: research-level

<details><summary>Original abstract</summary>

Lipids can bind to well-defined protein pockets to form non-annular lipid--protein complexes that regulate immune recognition, lipid transport, cell signaling, metabolism, and other biological processes. However, existing general- purpose docking and co-folding methods often struggle to accurately predict lipid binding poses while maintaining physical plausibility. To address this challenge, we introduce LipidBoltz, an open-source co-folding model that adapts Boltz-1 through fine-tuning on 1,839 curated experimental non-annular lipid--protein complexes, incorporating protein-based rigid alignment and an enhanced diffusion loss that emphasizes lipid coordinate accuracy and lipid--protein interfacial geometry. On a benchmark of 54 held-out lipid--protein complexes, LipidBoltz achieves higher mean lipid-pose success rates than pretrained Boltz-1 and AlphaFold 3 (60% versus 44% and 50% at a 3 [A] RMSD threshold, respectively). LipidBoltz also achieves higher mean PoseBusters-valid success rates at a 3 [A] RMSD threshold (54% versus 40% and 33%, respectively) while preserving high protein structure prediction accuracy (LDDT 0.91, TM-score 0.96). These improvements extend to lipid--protein complexes with low similarity to the training data, although generalization to structurally distant complexes remains challenging. By improving the accuracy and physical plausibility of predicted lipid binding poses, LipidBoltz provides a foundation for investigating lipid--protein binding modes at the atomic level and generating experimentally testable hypotheses in lipid biology.

</details>

## Neuroscience

### [Trajectory reorientation reflects the dynamics underlying motor-cognitive modulation in working memory](https://www.biorxiv.org/content/10.64898/2026.12.05.771615v1)
*Khanbeigi, A.-A.; Garg, S.; Litwinczuk, M. C. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771615 v1 · relevance 0.10

- **In one sentence**: Trial-level behaviour and fMRI in neurotypical adolescents and adolescents with neurofibromatosis type 1 show that cortical trajectory reorientation after a button press shrinks under higher working memory load, but not under low load.
- **In plain words**: The study asks how doing a physical action, like pressing a button, affects how well people hold information in short-term memory when the memory demand goes up. Researchers tested adolescents without a known condition and adolescents with neurofibromatosis type 1, a genetic condition that can affect learning, while scanning their brains. After a press, both groups responded more slowly on the next trial, while changes in accuracy depended on memory load and group.
- **Why it matters**: It offers a geometric way to measure how brain activity changes direction over time, which may help explain how memory and action interact. The text does not show whether this measure links to specific mechanisms or to clinical outcomes, so those connections remain open.
- **Background needed**: - Working memory: the brain's short-term holding of information for use within seconds.
- Working memory load: how many items or how much must be held at once; higher load is harder.
- fMRI (functional MRI): a scan that tracks blood-flow changes as a proxy for brain activity.
- State space: a way of plotting many brain measurements at once as a point moving through a multi-dimensional space, so activity over time traces a path (a trajectory).
- Trajectory reorientation angle: how sharply that path turns direction at a given moment; smaller values mean a sharper change in direction is less common under that condition.
- Neurofibromatosis type 1: a inherited genetic condition that can affect brain development and learning.
- Trial-level analysis: examining each individual task trial and how it relates to the one before. · level: research-level

<details><summary>Original abstract</summary>

Everyday behaviour often engages working memory and motor control together. In working memory tasks that require a motor response, it remains unclear how the preceding action relates to performance as memory load changes. We combine trial-level behavioural analysis with functional MRI in neurotypical adolescents and a neurodiverse cohort of adolescents with neurofibromatosis type 1. Following a button press, both groups respond more slowly on the next trial, whereas changes in accuracy vary with working memory load and participant group. We measure how sharply cortical activity changes direction in state space using the trajectory reorientation angle. Following a press, this angle decreases under higher load, with no detectable reduction under low load. Together, these findings suggest that cortical trajectory geometry is sensitive to the interplay between motor response history and working memory load. This geometric framework can guide mechanistic studies of how working memory and action interact in human cognition.

</details>

### [Shared behavioral effects conceal distinct neural signatures of MDMA and methylone](https://www.biorxiv.org/content/10.64898/2026.12.05.771433v1)
*Rosado, A. F.; George, A.; Aboharb, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.05.771433 v1 · relevance 0.09

- **In one sentence**: In male and female mice, MDMA and methylone (two structurally related entactogens) produced similar enhancement of fear extinction recall and similar suppression of serotonin-2A head-twitch behavior, yet showed distinct brain-wide c-Fos activation patterns and differing effects on somatostatin neurons, with hippocampal CA1 emerging as a point of difference.</one_liner>
<parameter name="plain">Researchers compared two related "empathy-type" drugs, MDMA (ecstasy) and methylone, which are being studied as possible aids for treating PTSD. In mice, both drugs helped the animals hold onto a fear-extinction memory (learning that a once-scary cue is no longer dangerous), but their effects on brain activity differed, especially in the hippocampus, a region central to memory. The authors used a machine-learning method to flag CA1, a hippocampal subregion, as a key place where the two drugs differed.</1_liner>
<parameter name="why">The drugs look alike in behavior but differ in brain activity, which matters if the goal is to design better treatments for PTSD. Whether these mouse findings carry over to people is not established by this text.
- **Background needed**: - Entactogens: a drug class (including MDMA and methylone) that tends to increase feelings of openness and social connection.
- Fear extinction: a learning process where an animal (or person) stops reacting to a cue once it is repeatedly presented without harm; it is a model for exposure-based PTSD therapy.
- Head-twitch response: a rapid head movement in rodents used as a marker of serotonin-2A receptor activation.
- c-Fos / immediate-early genes: genes switched on quickly when neurons fire, used to map which brain regions were active.
- Somatostatin (SST) neurons: a type of inhibitory brain cell that dampens activity in nearby circuits.
- Machine learning / explainable AI: statistical tools that identify which brain regions most strongly drive group differences. · level: research-level

<details><summary>Original abstract</summary>

BACKGROUND: MDMA and methylone are structural analogs in the entactogen class of drugs. Although both compounds show efficacy in the treatment of posttraumatic stress disorder and in facilitating fear extinction, their pharmacological differences, and the necessity of co-administration with therapy are unknown. METHODS: We compared MDMA and methylone in serotonin-2A behavioral effects (head-twitch responses; n = 24) and fear extinction (n = 32) in male and female mice. In a separate cohort (n=48) we administered drug with or without extinction training followed by whole brain mapping of immediate-early gene and somatostatin neuron expression mapping across 315 brain regions. A machine learning platform and multivariate statistical model are used to define multiscale activation patterns that are shared by and distinguish the compounds. RESULTS: Entactogens enhanced fear extinction recall similarly, while suppressing serotonin-2A related head-twitch behavior. Brain regional activation patterns strongly distinguished MDMA, methylone, and vehicle; extinction affected the drug effect for MDMA but not methylone. While thalamic activation characterized the effect of both compounds, significant differences were observed in hippocampal, septal, and thalamic regions. Machine learning (explainable AI) approaches identified hippocampal CA1, a core region in contextual memory, as a significant discrepancy between MDMA (increased) and methylone (decreased). Somatostatin interneuron activation across cortex was suppressed by both drugs, but hippocampal somatostatin neuron suppression was stronger with MDMA then methylone. CONCLUSIONS: Structurally related entactogens MDMA and methylone share effects on learned fear suppression but have distinct brain activity patterns and effects on SST neuron populations. Machine-learning enhanced brain-wide cellular mapping revealed a hippocampal CA1 locus of distinction between these two drugs, which may inform the development of next-generation therapeutics for posttraumatic stress disorder.

</details>

## Genetics and genomics

### [Genome-wide Association Studies for Categorical Traits](https://www.biorxiv.org/content/10.64898/2026.12.06.771649v1)
*Teng, C.-S.; Chen, G.; Liu, C. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.06.771649 v1 · relevance 0.19

- **In one sentence**: The paper introduces a GWAS method built on generalized linear mixed models that tests genetic markers against nominal and ordinal categorical traits while adjusting for relatedness via a genomic relationship matrix, with exact and faster approximate tests and an R package (CatGWAS).
- **In plain words**: Genome-wide association studies look for small stretches of DNA that go along with a trait, such as disease or crop type. Most such studies handle yes/no traits or numbers, but many traits come in categories, such as groups with no order or scores like mild, moderate, severe. This paper presents a way to run these scans on categorical traits while accounting for the fact that people or plants in a study are often related to each other.
- **Why it matters**: Categorical traits are common in human, plant and animal research, and the text says existing GWAS tools mostly cannot handle both unordered and ordered categories while correcting for relatedness. The reported simulations suggest the faster approximations give results close to the exact test, and the authors released an R package; the text does not show how widely it will be adopted.
- **Background needed**: - GWAS: scanning the genome marker by marker to see which ones associate with a trait.
- Categorical trait: outcome in discrete groups; nominal means unordered groups, ordinal means ordered scores.
- Generalized linear mixed model (GLMM): a statistical model that handles non-numeric outcomes and random effects, such as shared ancestry.
- Genomic relationship matrix (GRM): a table estimating how genetically similar each pair of individuals is, used to avoid false associations caused by relatedness.
- Pseudo response: a transformed stand-in outcome used to make the model computationally tractable.
- Approximation: a faster calculation that avoids refitting the full model for every marker. · level: research-level

<details><summary>Original abstract</summary>

Genome-wide association studies (GWAS) have primarily focused on continuous and binary traits, whereas many phenotypes of interest in human, plant, and animal studies are categorical in nature, including nominal clusters and ordinal scores. Accounting for sample relatedness through a genomic relationship matrix (GRM) is essential in GWAS settings, yet extending generalized linear mixed model (GLMM) association methods to categorical traits is computationally challenging. Existing methods are largely restricted to binary traits or a limited ordinal models. To our knowledge, no current GWAS methods provide GLMM support for nominal and ordinal traits while controlling genetic relatedness through a GRM. We present the first GWAS method for categorical traits with GLMM that accommodates both nominal and ordinal outcomes with polygenic background control. Using a pseudo response approach, we first develop an exact association test for nominal and ordinal traits and then propose several computationally efficient approximations that avoid repeatedly fitting the full model for each scanned marker. Simulation studies show that the approximate methods produce results similar to the exact method but require substantially reduced computational time. Applications to real rice and human data illustrate the practical utility of the proposed methods for categorical trait GWAS. The methods are implemented with an R package named CatGWAS, providing a practical and extensible tool for categorical trait association analysis in structured populations.

</details>

### [Wide-scale genetic structure, diversity, and connectivity of Asian black bears (Ursus thibetanus) across the range of the Japanese subspecies](https://www.biorxiv.org/content/10.64898/2026.12.05.766387v1)
*Koido, R.; Ohnishi, N.; Tsuda, Y.* · `genetics` · bioRxiv doi:10.64898/2026.12.05.766387 v1 · relevance 0.11

- **In one sentence**: A range-wide population genetics study of the Japanese subspecies of Asian black bear, combining nuclear microsatellite and mitochondrial DNA data to map genetic structure, connectivity, sex-biased dispersal, and effective population size.
- **In plain words**: This study looks at how the Japanese Asian black bear is divided into genetically distinct groups across its range. The researchers analyzed DNA from over 1,800 bears for nuclear markers and over 1,000 for maternally inherited mitochondrial DNA. They found three major maternal lineages, 16 genetic clusters, and a main genetic break across the Japanese Alps.
- **Why it matters**: The work gives a genetic basis for judging how well each regional bear population is doing and for drawing management boundaries. Its findings that low-diversity peripheral populations still add distinct genetic variety may matter for conservation planning; the text does not address direct policy outcomes.
- **Background needed**: - Microsatellites: short, repeated DNA segments that vary between individuals, used to measure relatedness and population structure.
- Mitochondrial DNA (mtDNA): DNA passed down through the mother only, so it traces female lineages.
- Haplotype: a distinct mtDNA sequence type; related haplotypes group into lineages.
- Genetic clusters (STRUCTURE analysis): statistical grouping of individuals by genetic similarity.
- Gene flow and connectivity: movement of genes between populations, here linked to landscape features such as mountains and cities.
- Philopatry: staying near one's birthplace; sex-biased dispersal means one sex moves farther than the other.
- Effective population size (Ne): the size of an idealized population that would lose genetic diversity at the same rate as the real one.
- Allelic diversity: the number of gene variants present in a population. · level: research-level

<details><summary>Original abstract</summary>

Wildlife species are integral to forest ecosystems, and characterizing their range-wide genetic variation is essential for preserving the evolutionary potential of both species and ecosystems. Here, we evaluated the population genetic structure and regional genetic status of the Japanese subspecies of the Asian black bear (Ursus thibetanus japonicus) across its distribution. We analyzed 16 nuclear microsatellite loci from 1,857 individuals and mitochondrial DNA (mtDNA) control region sequences from 1,052 individuals. The mtDNA analyses identified 63 haplotypes that formed three major lineages: eastern, western, and southern. Nuclear STRUCTURE analysis revealed 16 biologically meaningful genetic clusters. The main genetic gap occurred across the Japanese Alps, along the Itoigawa-Shizuoka tectonic line in central Honshu, as observed in other organisms, including oak species. Local genetic clusters and estimated effective migration surfaces identified reduced connectivity across several major basins and urbanized landscapes, suggesting that non-forest habitats restrict gene flow. Comparisons of spatial genetic structure across markers and sexes supported female philopatry and male-biased dispersal. Genetic diversity and effective population size (Ne) varied markedly among regions, with relatively high values in central Honshu and low values in several northern and western peripheral populations. Some populations with low diversity nevertheless contributed positively to between-population allelic diversity, highlighting their conservation significance. Together, these findings suggest that historical processes, landscape heterogeneity, and sex-biased dispersal have jointly shaped genetic variation in Japanese black bears, providing a genetic basis for evaluating regional conservation status and refining management units.

</details>

## Cell and molecular biology

### [The age-related decline of germline stem cells in C. elegans is regulated by Notch signaling](https://www.biorxiv.org/content/10.64898/2026.12.05.771601v1)
*Anderson, A. M.; Nugent, S.; Schedl, T. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.05.771601 v1 · relevance 0.22

- **In one sentence**: In C. elegans, age-related loss of germline stem cells tracks with reduced activity of the Notch pathway, and boosting Notch activity in those stem cells extends their function during aging, with ligand expression in the distal tip cell found to be stable.
- **In plain words**: Stem cells that make eggs in tiny roundworms become less active as the worms age, and this paper asks why. The authors measured a gene called sygl-1, a readout of a cell-signaling pathway called Notch, at the protein and RNA levels, and found it drops with age. When they boosted Notch activity in the stem cells with specific genetic changes, the stem cells kept working longer into old age.
- **Why it matters**: It points to the core Notch signaling pathway as a control point for stem cell decline, which may matter for understanding stem cell aging in general, including in mammals. The text does not show whether these findings carry over to mammals, and the signal source (the ligand LAG-2) being stable suggests the regulation may act inside the stem cells themselves rather than through the surrounding cells.</why>
<parameter name="background">- C. elegans is a tiny roundworm widely used to study aging and development.
- Germline stem cells produce eggs (or sperm) and can keep dividing to replace themselves.
- Notch is a cell-to-cell signaling pathway: a ligand on one cell binds a receptor (GLP-1) on another, switching on target genes.
- Target genes such as lst-1 and sygl-1 act as readouts of how active the pathway is.
- Protein levels, mature mRNA (finished messenger RNA), and nascent mRNA (newly made transcripts) measure gene activity at different points.
- Gain-of-function mutations make a gene more active; "cell autonomous" means the effect acts within the cell itself.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

A decline in adult stem cell activity is a hallmark of mammalian aging. However, mechanisms that regulate the age-related loss of stem cells are poorly defined. We are leveraging the Caenorhabditis elegans germline stem cell system to understand how adult stem cell fate and activity changes during aging and discover interventions that can preserve stem cell function and promote healthy aging. We previously identified a rapid, age-related reduction in the number and activity of germline stem cells in mated hermaphrodites. Stem cells are maintained in a self-renewal fate through GLP-1/Notch signaling; the GLP-1 receptor promotes transcription of target genes in the stem cells, lst-1 and sygl-1. The extent of LST-1 and SYGL-1 protein expression in the germline is reduced during aging, suggesting that Notch pathway activity declines with age. Here, we documented developmental and age-related expression patterns of the Notch target gene, sygl-1, at the protein, mature mRNA, and nascent mRNA levels. We discovered systematic, age-related reductions in sygl-1 at all levels, suggesting the core Notch pathway is a control point for germline stem cell functional decline. We found that the Notch ligands, lag-2 and dos-3, and receptor, glp-1, were necessary to maintain germline stem cells in adult animals. Increasing Notch pathway activity in germline stem cells with gain-of-function mutations in lst-1, sygl-1, or glp-1 was sufficient to extend their functionality during aging, placing the core Notch pathway in a key regulatory role for germline stem cell aging. We analyzed the abundance of LAG-2 in the distal tip cell, a major source of Notch ligand, and found stable age-related expression levels. Our work supports a model that reduced Notch pathway activity in germline stem cells may be driven by control points downstream or parallel of Notch ligand expression, suggesting germline stem cell aging may be regulated cell autonomously in C. elegans.

</details>

### [Mapping Organelle Remodeling Dynamics during Viral Infections](https://www.biorxiv.org/content/10.64898/2026.12.06.771648v1)
*Lee, S.-C.; Pradeep, S.; Hirata Miyasaki, E. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.06.771648 v1 · relevance 0.18

- **In one sentence**: A live-cell imaging atlas of 17 tagged organelles in A549 cells during dengue and Zika infection, paired with a deep learning framework (DynaCell) that embeds, phenotypes, and temporally aligns organelle remodeling.
- **In plain words**: Viruses reshape the parts inside our cells, such as the membranes and compartments that handle energy, transport, and waste, but past studies mostly took snapshots at single time points or looked at one compartment at a time. This paper builds a large set of cell lines, each with one compartment glowing under a fluorescent tag, and filmed them as dengue and Zika viruses spread through the cells. A computer model then tracked how each compartment changed shape over time and how those changes lined up with the moment of infection.
- **Why it matters**: The work aims to show the order in which different organelles change during infection, rather than only their end state, which could help explain how viruses take over cells. The text reports that the same model also measured remodeling during herpes simplex virus 1 infection without retraining, but the text does not show how broadly this will hold, so its general usefulness is still to be tested.
- **Background needed**: - Organelles: compartments inside a cell (for example the endoplasmic reticulum, which makes and folds proteins, and the Golgi, which sorts them).
- GFP tag: a gene for a green fluorescent protein attached to a cell's own protein, so the labeled structure glows and can be filmed.
- A549 cells: a standard human lung cell line used in laboratories.
- Dengue and Zika: mosquito-borne viruses; HSV-1 is herpes simplex virus 1.
- Quantitative phase imaging: a microscope method that measures how light bends through cells, visible without fluorescent dyes.
- Deep learning embedding: a neural network turns images into numerical descriptions so that similar cell states can be compared and grouped.
- Trajectory alignment: lining up time-series of changes from different cells or organelles so their sequence can be compared. · level: research-level

<details><summary>Original abstract</summary>

Cells remodel their organelles as they change state, but most studies measure this at fixed endpoints, in population averages, and one organelle at a time. This leaves the order, coordination, and heterogeneity unclear. We report the Infectomics Imaging Atlas: 23 A549 lines with endogenous GFP-3xHA tags across 17 organelles (Organelle Box), imaged live during dengue (DENV) and Zika (ZIKV) infection with an infection sensor and quantitative phase imaging (Infectomics Imaging Dataset). We analyze the cell and organelle morphodynamics with a deep learning framework (DynaCell) for embedding, phenotyping, and alignment of remodeling. Ranking markers by phenotypic shift identified virus-specific remodeling across organelles. We align remodeling trajectories to the infection sensor, resolving order of organelle remodeling. DynaCell enables measurement of infection and ER remodeling from the phase channel alone using fluorescent reporters for supervision. In a test of generalization, DynaCell detected the degree of organelle remodeling during herpes simplex virus 1 (HSV-1) infection without retraining. These tools form a reusable resource for modeling how perturbations rewire cellular organization.

</details>

## Immunology and microbiology

### [Retron-mediated reversal of mcr-1 restores colistin susceptibility in Escherichia coli](https://www.biorxiv.org/content/10.64898/2026.12.09.770726v1)
*Kaur, D.; MacLean, C.* · `microbiology` · bioRxiv doi:10.64898/2026.12.09.770726 v1 · relevance 0.17

- **In one sentence**: Proof-of-principle study using retron-mediated recombineering to rewrite the mcr-1 colistin resistance gene in E. coli, on both chromosomal and plasmid copies, and to transfer the editing system via a mobilizable plasmid.
- **In plain words**: Antibiotic resistance is spreading, and most tools for dealing with it kill resistant bacteria. This paper tests a different idea: using a bacterial defense-related element called a retron to directly edit a resistance gene so the bacteria become susceptible again. The authors used the colistin resistance gene mcr-1 in E. coli as a test case and report that editing reduced the share of colistin-resistant cells, reaching efficiencies they describe as approaching 99% within 24 hours.
- **Why it matters**: Most antimicrobial approaches either kill bacteria or select against them, so a method that rewrites resistance genes in place is a conceptually different route worth watching. The text is a short abstract, so it is unclear how well the approach works outside this lab model, in other bacteria, or in real clinical or environmental settings.
- **Background needed**: - Antimicrobial resistance (AMR): bacteria evolving to survive drugs meant to kill them.
- Colistin: a last-resort antibiotic; mcr-1 is a gene that lets bacteria resist it and can move between bacteria on plasmids.
- Plasmid: a small, separate loop of DNA in bacteria that can be copied and passed to other cells.
- Chromosome: the main DNA of the cell, as opposed to plasmids.
- Retron: a bacterial system that produces a short piece of DNA inside the cell; here it is repurposed to carry edits.
- Recombineering: introducing a targeted DNA change into a gene by using DNA-repair machinery and a synthetic template.
- Horizontal transfer: bacteria passing genetic material to one another, such as via a mobilizable plasmid.
- Editing efficiency: the fraction of cells that end up carrying the intended change. · level: intermediate

<details><summary>Original abstract</summary>

Antimicrobial resistance (AMR) is a growing threat to global health, creating an urgent need for approaches that can directly reverse bacterial resistance. Here, we demonstrate that retron-mediated recombineering can directly rewrite resistance determinants within bacterial populations, providing an alternative to strategies that rely on the elimination of resistant bacteria. Unlike bactericidal genome-editing approaches, retron-mediated editing enables the progressive conversion of resistant populations through targeted genetic modification. Using the mobile colistin resistance gene (mcr-1) as a model target, we engineered a retron-based editing system capable of introducing targeted mutations into both chromosomal and plasmid-encoded copies of mcr-1 in Escherichia coli. Retron-mediated editing rapidly reduced the frequency of colistin- resistant cells in populations carrying mcr-1, with editing efficiencies approaching 99% within 24 hours. We further demonstrate the horizontal transfer of an mcr-1-targeting retron editing system using a mobilizable plasmid, providing proof-of-principle for the dissemination of resistance-targeting editing machinery between bacterial populations. Collectively, these findings establish retron-mediated recombineering as a programmable approach for rewriting antimicrobial resistance determinants.

</details>

### [Retron ADP-ribosyltransferases target translation release factors to defend against phages](https://www.biorxiv.org/content/10.64898/2026.12.06.771716v1)
*Corona, F.; Moggridge, S.; Spatharas, P. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.06.771716 v1 · relevance 0.14

- **In one sentence**: Retron toxins (RcaTs) from anti-phage defense systems ADP-ribosylate a conserved histidine next to the GGQ catalytic motif of bacterial release factors RF1 and RF2, arresting translation at stop codons, and phage release-factor homologues lacking that histidine can evade this defense.
- **In plain words**: Bacteria defend themselves against viruses called phages using many systems, and this paper studies one family of them, called retrons. The authors report that the toxic part of these retron systems chemically tags a specific spot on the bacterial proteins that tell the ribosome, the cell's protein factory, when to stop building a protein. Because the tagged proteins can no longer do their job, the ribosome stalls at the stop signal and the cell's protein-making machinery jams, which helps shut down infection. Some phages carry versions of these proteins that lack the tagged spot, and two of these were able to get around the defense.
- **Why it matters**: It describes a bacterial defense that works by modifying a protein-making step rather than DNA or RNA, which the text says has not been reported before for this kind of defense. It may matter for understanding how phages and bacteria fight each other and for the wider study of host-virus arms races, though the text does not say how far these findings extend beyond the systems studied.
- **Background needed**: - Phages: viruses that infect bacteria.
- Retrons: bacterial defense systems that include a toxic effector protein, which is switched on during phage infection.
- ADP-ribosylation: attaching a chemical tag (ADP-ribose) to a protein, which can change its activity.
- Ribosome: the cell's machinery that builds proteins from messenger RNA.
- Translation termination: the normal end of protein building, triggered when the ribosome reaches a stop codon; release factors RF1 and RF2 recognize stop codons and release the finished protein.
- GGQ motif: a conserved three-amino-acid sequence in release factors needed for their catalytic activity.
- Ribosome profiling and cryo-electron tomography: methods used to map where ribosomes sit on RNA and to image them in 3D. · level: research-level

<details><summary>Original abstract</summary>

Post-translational modifications play a key role in host-pathogen interactions. Although numerous mammalian ADP-ribosyltransferases are known to target viral proteins during infection, ADP-ribosylation as a bacterial defense mechanism against phages has only been reported for nucleic acid targets. Here, we show that the toxic effectors of the largest family of retron bacterial defense systems, Retron cold-anaerobic toxins (RcaTs), specifically ADP-ribosylate host release factors RF1 and RF2, leading to translation arrest. ADP-ribosylation occurs at a conserved histidine, immediately adjacent to their conserved catalytic GGQ motif required for peptidyl-tRNA hydrolysis. Using Retron-Sen2 as a model, we demonstrate that RcaT is recruited to the ribosome by the ribosomal protein L7/L12, which facilitates access to release factors. Release factor ADP-ribosylation prevents nascent-polypeptide release, arresting translation at the termination codon, and triggers extensive ribosome collisions, as revealed by ribosome profiling and cryo-electron tomography. This specific histidine ADP-ribosylation of release factors also occurs by toxic RcaT retrons during phage infection and is essential for antiviral defense. At the same time, phages encode a plethora of release factors that lack the targeted histidine. We show that two such homologues can bypass RcaT toxicity and thereby circumvent retron-mediated immunity. Together, these findings establish release factor-specific ADP-ribosylation as a strategy to disable ribosome translation termination during host-pathogen interactions.

</details>

## Cancer biology

### [Chromosome mis-segregation biases revealed by Micronucleus and same-cell Main nucleus genome analysis (MnM-Seq)](https://www.biorxiv.org/content/10.64898/2026.12.06.771715v1)
*Xu, R.; Kukalev, A.; Bruckner, L. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.06.771715 v1 · relevance 0.08

- **In one sentence**: MnM-seq is a laser-microdissection method that sequences the genome of a micronucleus and the main nucleus from the same single cell, benchmarked with CRISPR-induced fragments, drug-induced mis-segregation, extrachromosomal DNA, and primary liposarcoma samples.
- **In plain words**: Cells sometimes lose pieces of their chromosomes during division, and these pieces can get wrapped in small extra bubbles called micronuclei next to the main nucleus. This paper describes a way to read the DNA inside a micronucleus and the main nucleus from the same cell, using a laser to cut out each part. The authors tested it on cells where chromosome fragments were made on purpose, on cells treated with drugs that disturb cell division, and on tumour samples.
- **Why it matters**: Micronuclei are thought to help tumours evolve by scrambling DNA, so a way to see exactly which chromosome pieces end up in them could help study chromosomal instability in cancer. The text reports that the method picked up a known cancer gene amplification (MDM2) in patient micronuclei, but its clinical usefulness is not shown in the text and remains to be tested.
- **Background needed**: - Chromosomes: the threadlike DNA packages in a cell's nucleus; each cell normally has a fixed set.
- Mis-segregation: when chromosomes fail to divide evenly between the two daughter cells during cell division.
- Micronucleus: a small separate compartment formed around lost chromosome pieces, outside the main nucleus.
- Chromosomal instability: a state where chromosomes are frequently gained or lost, common in cancer.
- Extrachromosomal DNA (ecDNA): circular DNA pieces floating outside the normal chromosomes, which can carry cancer genes.
- MDM2 amplification: extra copies of the MDM2 gene, a marker found in some liposarcomas.
- Laser microdissection: using a laser to cut out tiny selected cell regions for analysis.
- Single-cell sequencing: reading the DNA of individual cells rather than averages from many cells. · level: research-level

<details><summary>Original abstract</summary>

Mis-segregated chromosomes are frequently encapsulated into micronuclei, spatially distinct extranuclear structures adjacent to the primary (main) nucleus. Micronuclei contribute to tumour evolution through the generation of simple and complex rearrangements, highlighting the need for methods to systematically profile the identity of the micronuclear genomic content. Here, we present micronucleus and main nucleus sequencing (MnM-seq), a laser-microdissection-based method for parallel genomic profiling of the micronuclear and its corresponding primary nuclear content of the same single cell. We benchmarked MnM-seq on micronuclei containing CRISPR-Cas9 cleavage-induced acentric chromosome fragments. MnM-seq accurately resolved the CRISPR-Cas9 mediated breakpoint and targeted haplotype. MnM-seq also captured known chromosome biases of micronucleation induced by pharmacological perturbation of microtubule polymerisation or spindle assembly checkpoint. While both drug classes mainly generated whole chromosome mis-segregation, microtubule depolymerisation induced micronuclei with an increased number of fragments. Moreover, MnM-seq was able to detect micronucleated extrachromosomal DNA (ecDNA) in cancer cells. Finally, MnM-seq was applied to primary liposarcomas and detected pathognomonic MDM2 amplifications in micronuclei. Thus, MnM-seq enables accurate assessment and analysis of paired micronuclear and nuclear genomic content, combined with spatial information in patient samples, which has the potential to uncover clinically relevant insights about chromosomal instability in cancer.

</details>

### [Progesterone receptor reprograms estrogen signaling in endometrial cancer through altered genomic binding](https://www.biorxiv.org/content/10.64898/2026.12.04.771445v1)
*Rush, C. M.; Mackamul, R.; Kitchen, N. et al.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.04.771445 v1 · relevance 0.05

- **In one sentence**: In endometrial cancer cell lines with inducible progesterone receptor (PR), progesterone blunts estrogen-driven gene expression by redistributing estrogen receptor alpha (ER) binding, whereas breast cancer T-47D cells show a cooperative, growth-promoting response instead.
- **In plain words**: Hormones like estrogen and progesterone steer cell growth by switching genes on and off, and they do this by docking onto DNA at specific spots. This study compared how progesterone receptors and estrogen receptors interact in uterine (endometrial) cancer cells and in breast cancer cells. In the uterine cells, progesterone slowed growth and changed where estrogen receptors sit on DNA, which weakened estrogen's effect on genes; in breast cells, the same kind of change did not slow growth and the two hormones worked together.
- **Why it matters**: Progesterone is already used to oppose estrogen in endometrial cancer, so the paper offers a possible molecular explanation for why this works and why the same hormone behaves differently in breast cancer. The text does not show clinical consequences, and its findings come from cell lines, so any link to treatment is unproven.
- **Background needed**: - Estrogen receptor alpha (ER) and progesterone receptor (PR) are proteins that bind hormones and then attach to DNA to control gene activity.
- "Genomic binding" or "chromatin occupancy" means where these receptors sit on the DNA packed inside a cell's nucleus.
- Endometrial cancer is a cancer of the uterine lining; progesterone is a standard hormone approach to counter estrogen's growth signal.
- Ishikawa and HCI-EC-23 are endometrial cancer cell lines; T-47D is a breast cancer cell line, used as a comparison.
- "Inducible" PR expression means researchers switched the receptor on in the lab cells, so effects could be compared with and without it.
- Studies like this use gene expression profiling and binding-site mapping to see which genes change and where receptors act. · level: research-level

<details><summary>Original abstract</summary>

Progesterone is effective at opposing estrogen-driven growth in endometrial cancer (EC); however, the molecular basis of progesterone receptor (PR) and estrogen receptor alpha (ER) antagonism remains poorly understood. In breast cancer, where progesterone and estrogen can act cooperatively, ER and PR work together through shared genomic binding sites. To determine how PR and ER influence each other's actions in EC, we established Ishikawa and HCI-EC-23 cells with inducible PR expression. Treatment with progesterone reduced growth specifically in PR-expressing cells. The addition of progesterone to PR-expressing models attenuated estrogen-induced gene expression, while much of the progesterone-associated expression pattern remained unaffected by combined treatment. ER chromatin occupancy was altered at thousands of sites in the combination treatment compared to estrogen alone, with the majority of gained ER sites also occupied by PR. Reduced ER bound sites were found near estrogen-induced genes that lost their induction in the combination treatment, while gained ER sites were found near progesterone-induced genes that maintained expression in the combination treatment. In contrast to EC cells, T-47D breast cancer cells exhibited increased growth with progesterone treatment. T-47D cells showed similar relocalization of ER upon combination treatment, although there was more binding and transcriptional response overlap between estrogen-only and progesterone-only treated samples. PR bound sites differed substantially between cell-types, consistent with the opposite effects on growth. Overall, we found that similar molecular mechanisms underlie ER and PR joint activity in breast and EC cells, but with phenotypic and transcriptional cooperativity observed in breast cancer and antagonism found in EC.

</details>

## Ecology and evolution

### [Genomic insights into population structure and migratory connectivity in a Palearctic passerine,Blyth's reed warbler (Acrocephalus dumetorum)](https://www.biorxiv.org/content/10.64898/2026.12.05.771630v1)
*Ishtiaq, F.; Daroch, N.; Hansson, B. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.05.771630 v1 · relevance 0.10

- **In one sentence**: A genotyping-by-sequencing study of 308 neutral SNPs in Blyth's reed warbler finds low but significant genetic differentiation between Finnish and Kazakh breeding populations and Indian non-breeding birds, indicating that most wintering birds come from unsampled breeding populations.
- **In plain words**: This study looks at a small songbird, Blyth's reed warbler, that breeds across Eurasia and flies south to spend the winter almost entirely in India. The researchers used DNA markers to compare birds from breeding sites in Finland and Kazakhstan with birds caught in India during migration and winter. They found that most Indian birds have genetic profiles that differ from the Finnish and Kazakh birds, so most likely they came from breeding areas that were not sampled.
- **Why it matters**: The paper suggests that birds from a wide breeding range may all depend on a much smaller wintering area, so harm there could affect the whole species disproportionately. This is a plausible conservation point, but the text is based on a limited set of markers and sampling sites, so the strength of the conclusion should be treated with some caution.
- **Background needed**: - Migratory connectivity: how well the birds from one breeding area link to one wintering area.
- SNPs (single nucleotide polymorphisms): single-letter differences in DNA sequence used as genetic markers.
- Genotyping-by-sequencing (GBS): a cheap method that reads DNA at many selected sites across the genome.
- Population structure and genetic differentiation: how much groups of animals differ genetically; "low but significant" means the differences are small but statistically detectable.
- Neutral markers: DNA variants assumed not to be under natural selection, so they reflect population history and movement.
- Palearctic and Indo-European flyway: the Eurasian breeding region and the migration route linking Europe/Central Asia with South Asia. · level: research-level

<details><summary>Original abstract</summary>

The Blyth's reed warbler (BRW; Acrocephalus dumetorum) is a long-distance Palearctic migrant whose global population almost entirely winters in the Indian subcontinent. In migrating species, understanding population structure, genetic variation, and migratory connectivity between breeding and non-breeding areas is vital to predict population dynamics under global change. We used a genotyping-by-sequencing (GBS) approach to identify single nucleotide polymorphisms (SNPs) to explore the genetic structure and migratory connectivity between two breeding populations (Finland and Kazakhstan) and samples from stopover and wintering sites (India) of the BRW. A total of 308 unlinked, putatively neutral, genome-wide SNPs were identified. Our study found low, but significant, levels of genetic differentiation among the sampled BRW populations and a clear population structure. We show that the majority of BRW individuals sampled from North and South India display genetic profiles that are different from populations in Finland and Kazakhstan. This pattern suggests that some individuals from the Finland/Kazakhstan populations overwinter at these sites, whereas most of the birds may originate from unsampled breeding populations of this widely distributed species. The novel SNP markers provide a first insight into the population ecology and inform the conservation needs of an understudied species using the Indo-European flyway. Specifically, our data align with previous predictions that birds from across a broad breeding range converge in a substantially smaller wintering region. Thus, adverse changes at wintering sites may have a disproportionate impact on the whole species.

</details>

### [Modelling reveals the potential of gene drives for dengue control](https://www.biorxiv.org/content/10.64898/2026.12.05.771568v1)
*Han, Y.; Champer, J.* · `evolutionary biology` · bioRxiv doi:10.64898/2026.12.05.771568 v1 · relevance 0.09

- **In one sentence**: An individual-based simulation of Aedes mosquitoes and human dengue transmission that compares suppression and modification homing gene drives, including effects of drive failure and resistance.
- **In plain words**: Dengue is a viral illness spread by mosquitoes, and there is no specific antiviral treatment for it. This paper uses a computer model of Aedes mosquitoes and people to ask whether "gene drives," which are genetic tools that push a modified gene through a mosquito population, could reduce dengue. The authors report that these drives cut transmission substantially when they work well, and still offered some protection when they performed worse or mosquitoes developed resistance.
- **Why it matters**: Gene drives are being studied as a possible way to control disease vectors with fewer repeated releases than methods like the Sterile Insect Technique. The paper's main caution is that protection can be temporary, with dengue cases rebounding above baseline after the drive fails, which matters for any real-world planning. The text does not give details on how realistic the model's assumptions are, so its practical weight is uncertain.
- **Background needed**: - Dengue is spread mainly by Aedes mosquitoes, and its number of at-risk regions is growing.
- Genetic control: releasing mosquitoes or genes to reduce or change a wild population.
- Sterile Insect Technique (SIT): releasing sterilized males so wild females produce no offspring; needs sustained large releases.
- Gene drive: a genetic element that is copied into most offspring, so it spreads through a population faster than normal inheritance.
- Suppression drive reduces the population; modification drive aims to make mosquitoes unable to carry the virus.
- Resistance: mutations that stop the drive from copying, letting the drive fail.
- Individual-based model: a simulation that tracks each mosquito and person rather than averages. · level: research-level

<details><summary>Original abstract</summary>

Dengue fever, primarily transmitted by Aedes mosquitoes, is a global health threat. No specific antiviral treatments are available, and the number of regions at risk is increasing. Genetic control strategies such as the Sterile Insect Technique have shown effectiveness in mosquito population management but require sustained and large-scale releases, necessitating investment of substantial labor and economic resources. Gene drives represent a promising alternative with possibly greater efficiency and lower resource requirements. However, their potential effects on Aedes population dynamics and dengue transmission remain poorly understood. Here, we developed an Aedes-specific individual-based model incorporating human populations and dengue transmission to evaluate different gene drive systems. Both suppression and modification homing drives substantially reduced dengue transmission under favorable parameters and provided considerable protection even with reduced performance and increased vulnerability to resistance. However, temporary protection was followed by a rebound in dengue infections after drive failure, potentially exceeding baseline transmission. These findings highlight the potential of gene drives for dengue control while emphasizing the need for detailed evaluation of their long-term epidemiological consequences.

</details>

## Plant biology

### [Engineering conditional interference of gibberellin signalling to enhance warm-submergence tolerance in plants](https://www.biorxiv.org/content/10.64898/2026.12.03.771177v1)
*He, Y.; Sun, Y.; Chirinos, X. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.03.771177 v1 · relevance 0.06

- **In one sentence**: In Arabidopsis, warm submergence worsens flooding injury and drives growth-promoting gibberellin signalling; a synthetic genetic circuit (SynGAI) that represses gibberellin responses only under warm, oxygen-poor conditions improved survival, with a proof-of-concept extension to Camelina sativa.
- **In plain words**: Plants that are flooded often die, and this study asks how temperature changes that risk. The authors found that cold water let Arabidopsis plants survive flooding much better than warm water did, and that warm flooding pushed plants to keep growing, which hurt them. They built a genetic switch that holds back growth only when it is both warm and flooded, and it helped plants survive flooding while leaving normal growth alone.
- **Why it matters**: Flooding is a growing concern for crops as climate becomes less predictable, and the paper points to a way of balancing growth against stress survival. The text reports results in Arabidopsis and a single extension to Camelina; it does not show field performance, so its practical reach is still unclear.
- **Background needed**: - Submergence (flooding) starves plant tissues of oxygen, which is the core stress here.
- Gibberellin is a plant hormone that promotes stem and petiole elongation; GAI is a protein that represses gibberellin signalling when it is active.
- A synthetic genetic circuit is an engineered set of genes that switches on or off in response to chosen inputs, here temperature and oxygen.
- Starch retention matters because stored starch fuels plant survival when oxygen and light are limited.
- Arabidopsis thaliana is a small model plant; Camelina sativa is an oilseed crop.
- Growth-versus-stress trade-off: a plant that grows fast under flooding often uses up energy it needs to survive. · level: research-level

<details><summary>Original abstract</summary>

Flooding threatens plant survival, yet how temperature influences submergence tolerance remains poorly understood. Here, we identify temperature-dependent growth regulation as a potential determinant of flooding tolerance. In Arabidopsis thaliana, low temperature markedly improved survival, whereas elevated temperature intensified injury despite broadly conserved hypoxia-responsive transcription. Warm submergence enhanced growth-promoting hormone responses and stimulated growth, whereas constitutive repression of GA signalling improved survival, suggesting a trade-off between growth and flooding tolerance. To overcome this trade-off, we engineered SynGAI (Synthetic GAI system), a multilayer synthetic genetic circuit integrating temperature and oxygen signals to preferentially restrict growth during warm submergence. SynGAI restricted petiole elongation and promoted starch retention during warm submergence, improving flooding tolerance in Arabidopsis while maintaining normal growth under favourable conditions. Its application in the oilseed crop Camelina sativa further demonstrated the potential to extend this synthetic biology approach beyond model plants. Together, our findings highlight the potential of synthetic biology to integrate multiple environmental signals into adaptive plant responses, providing a versatile strategy for engineering crop resilience.

</details>

### [Evolutionary analysis of zinc acquisition identifies MpZIP1 and MpZIP2 as zinc transporters in Marchantia polymorpha](https://www.biorxiv.org/content/10.64898/2026.12.04.771424v1)
*Voccia, M.; Lefebvre-Legendre, L.; Rico-Resendiz, F. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.04.771424 v1 · relevance 0.06

- **In one sentence**: This paper examines the ZIP family of metal transporters in the liverwort Marchantia polymorpha and proposes MpZIP1 and MpZIP2 as the main candidates for zinc uptake in an early-diverging land plant.
- **In plain words**: Plants need zinc, a trace mineral, but we know much more about how flowering plants and green algae take it up from soil or water than about how the earliest land plants do it. This paper looks at a family of membrane proteins called ZIP transporters in Marchantia polymorpha, a small green liverwort, and flags two of them, MpZIP1 and MpZIP2, as the most likely zinc carriers. The summary text does not describe the experiments in detail, so the strength of the evidence cannot be judged from it.
- **Why it matters**: Liverworts are among the earliest-diverging land plant lineages, so understanding their mineral nutrition may help explain how plants adapted to life on land. The text does not show how far these findings extend beyond this one species.
- **Background needed**: - Zinc is an essential micronutrient: plants need it in small amounts for enzymes and growth.
- Transporters are proteins embedded in cell membranes that move ions or minerals into cells.
- ZIP proteins are a known family of transporters that move zinc and related metals into cells; they have been well studied in flowering plants and green algae.
- Marchantia polymorpha is a liverwort, a simple non-flowering land plant often used as a model for early land plant biology.
- "Terrestrialization" means the transition of plants from water to land, roughly 470 million years ago.
- Evolutionary analysis compares gene families across species to infer function and origin. · level: research-level

<details><summary>Original abstract</summary>

Zinc is an essential micronutrient for plant growth and development. While zinc uptake in angiosperms and green algae has been well characterized, the mechanisms underlying zinc acquisition in earliest-diverging land plant lineages, particularly liverworts, remain largely unknown. Characterizing metal transporters in these lineages is crucial to understanding the mineral nutrition in early land plants and the key evolutionary innovations that contributed to terrestrialization. Here, we investigated the ZIP family of metal transporters in Marchantia polymorpha and identified MpZIP1 and MpZIP2 as prime candidates for zinc acquisition.

</details>

## Bioengineering and synthetic biology

### [Modular Engineering of Saccharomyces boulardii toward Programmable Immunotherapy](https://www.biorxiv.org/content/10.64898/2026.12.05.771087v1)
*Son, J.; Wang, J.; Wang, W. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.05.771087 v1 · relevance 0.08

- **In one sentence**: This paper describes a modular engineering framework for the probiotic yeast Saccharomyces boulardii, combining surface display of tumor-targeting binders, secretion of cytokines, and NanoLuc bioluminescent reporters for gut immunotherapy.
- **In plain words**: Researchers modified a harmless, probiotic yeast so it could be programmed in three separate ways: to display molecules that recognize tumor markers, to make and release immune-signaling proteins, and to emit a light signal that can be detected from outside the body. They report that the yeast displayed several such binders, released three cytokines that slowed colon tumor growth in their tests, and that the light reporter could be detected in gastrointestinal samples after the yeast was given by mouth.
- **Why it matters**: Using a food-grade yeast that can be swallowed as a living drug is an interesting idea for delivering cancer immunotherapy in the gut, and the modular design could make such yeasts easier to reprogram. The text is a summary abstract only, so the strength of the tumor and detection results, and whether they translate to people, cannot be judged from it.
- **Background needed**: - Saccharomyces boulardii is a yeast used as a probiotic (a beneficial microbe taken by mouth), with a long record of safety in humans.
- Living therapeutic chassis: a microbe engineered to carry out a medical function, with its own genes and machinery serving as the platform.
- Surface display: attaching a protein to the outside of a cell so it can interact with its surroundings.
- scFv and VHH: small antibody fragments (single-chain variable fragments and single-domain antibodies) that bind specific targets such as tumor-associated antigens.
- CD3: a protein on T immune cells; binding it can trigger T cell activation.
- Cytokines: signaling proteins that regulate immune responses.
- NanoLuc: a small luciferase enzyme that produces bioluminescence (light), used as a reporter to track where and how much the engineered cells are present.
- Secretion signal peptide: a short tag that directs a protein out of the cell. · level: research-level

<details><summary>Original abstract</summary>

The probiotic yeast Saccharomyces boulardii is a promising living therapeutic chassis organism owing to its established safety in humans and capacity for mammalian protein expression. Its potential application in gut immunotherapy motivates the development of programmable antigen recognition, delivery of immunomodulatory proteins, and in vivo monitoring. Here, we established a modular engineering framework for S. boulardii comprising three independently implemented functional modules: recognition, effector, and reporter. The recognition module enabled functional surface display of single-chain variable fragments (scFvs) and single-domain antibodies (VHHs) targeting multiple tumor-associated antigens and supported T cell signaling through surface-displayed CD3 scFv. The effector module, after secretory signal peptide engineering, afforded efficient extracellular production of multiple heterologous proteins, including three bioactive cytokines that could suppress colon tumor growth. Finally, intracellular and secretion-associated NanoLuc reporter systems enabled noninvasive detection of yeast-associated bioluminescence and recovery of reporter activity in gastrointestinal samples following oral administration. Collectively, these findings expand the functional programmability of S. boulardii and establish a foundation for developing modular yeast-based gut immunotherapies.

</details>

### [Peptide Nucleic Acid-Based Biomolecular Condensates Enable Enzyme-Resistant Cargo Retention](https://www.biorxiv.org/content/10.64898/2026.12.06.770542v1)
*Beauchemin, L. W.; Sarabia-Castillo, D.; Loas, A. I. et al.* · `synthetic biology` · bioRxiv doi:10.64898/2026.12.06.770542 v1 · relevance 0.05

- **In one sentence**: The paper reports the first programmable condensates built from gamma-peptide nucleic acid (γPNA) incorporated into DNA nanostar scaffolds, which gains nuclease resistance and stabilizes hybrid condensates in nuclease-rich conditions.
- **In plain words**: Cells contain droplet-like compartments that form without a membrane and hold on to certain molecules. Researchers building synthetic versions of these droplets from DNA often find them break down when enzymes that chop DNA are present. This work swaps part of the DNA for a synthetic look-alike, peptide nucleic acid, which enzymes do not easily cut, and reports that the resulting droplets hold together better in enzyme-rich settings.
- **Why it matters**: Making synthetic droplets that survive harsh conditions could matter for designing small reaction chambers that concentrate reactants. The text proposes this as a future application (such as heat-resistant microreactors) but does not test it, so that use remains a hypothesis.
- **Background needed**: - Biomolecular condensates: membraneless droplets inside cells that concentrate molecules and regulate reactions.
- DNA nanotechnology: designing DNA strands that self-assemble into shapes and structures; "nanostars" are branched DNA scaffolds.
- Nucleases: enzymes that cut DNA or RNA, a main reason synthetic DNA breaks down.
- Peptide nucleic acids (PNAs): synthetic analogs of DNA with a peptide-like backbone instead of the sugar-phosphate backbone, so they resist enzymes and can pair with DNA.
- gamma-PNA (γPNA): a variant of PNA used here; the text does not detail its chemistry beyond this.
- Microreactor: a tiny compartment where reactions are concentrated and run in parallel. · level: research-level

<details><summary>Original abstract</summary>

Biomolecular condensates are membraneless liquid compartments, which concentrate and sequester key molecules to regulate biochemical activity in the cell. Sequence-programmable, highly-modular synthetic condensates can be designed using the principles of molecular programming to mimic cellular condensate functions for recruiting, organizing and protecting unstable reactants. However, these synthetic nucleic acid-based condensates are limited by their susceptibility to nuclease degradation and instability under harsh conditions, obstacles which limit the field of DNA nanotechnology at large. Peptide nucleic acids (PNAs), synthetic DNA analogs with pseudopeptide backbones instead of phosphodiester backbones, are highly stable even in the absence of counterions, enzyme-resistant, and easily conjugated with peptides, giving them the potential to overcome these stability challenges while retaining the self-assembly capabilities of canonical nucleic acids. In this work, we design and construct the first {gamma}PNA-based programmable condensates. We demonstrate that the incorporation of {gamma}PNA into DNA nanostar scaffolds confers nuclease resistance to otherwise degradable DNA components, effectively stabilizing hybrid condensates in nuclease-rich environments and demonstrating a transferable protective effect. We foresee the application of PNA-based condensates as heat-resistant, droplet-based microreactors capable of concentrating key reactants and accelerating reactions in a highly specific, parallel, and environment-insensitive manner. More broadly, this work is the first demonstration of {gamma}PNA-integration as a strategy for fortification of synthetic nucleic acid nanotechnology systems.

</details>

## Mathematical biology (arXiv)

### [Moving-Interface ODE model: Modeling Spatio-Temporal Heterogeneity in Infectious Disease Transmission](https://arxiv.org/abs/2612.13777)
*Yi Lu, Yanni Xiao, Zhen Jin et al.* · `q-bio.PE` · arXiv:2612.13777v1 · relevance 0.10

- **In one sentence**: Proposes a moving-interface ODE framework that embeds spatial heterogeneity in a finite-dimensional homogeneous compartmental model via a dynamically evolving transmission domain, analyzed for SIR dynamics with and without demographic turnover.
- **In plain words**: Models of disease spread often either ignore where people are or become very hard to analyze when they include geography in detail. This paper offers a middle path: it keeps a simple set of equations for the whole population, but lets the area where transmission happens grow or shrink over time, with its edge moving according to a rule. Using a basic SIR model as a test case, the authors report that uneven distribution of susceptible people over time can lower the final number infected and the herd immunity threshold.
- **Why it matters**: It offers a tractable way to add spatial unevenness to standard epidemic models, which may help connect theory with data, and the text says it recovers the authors' earlier data-driven model as a special case. The text does not show how broadly it applies beyond infectious disease, which it only suggests as a possibility.
- **Background needed**: - Compartmental model: splits a population into groups such as susceptible (S), infected (I), and recovered (R), with ODEs describing flows between them.
- ODE (ordinary differential equation): equations describing how quantities change continuously over time, without spatial variables.
- Free-boundary problem: a PDE setting in which the boundary of the region is itself unknown and evolves with the solution.
- Basic reproduction number (R0): the average number of secondary infections from one case in a fully susceptible population; a threshold for whether an outbreak dies out.
- Herd immunity threshold: the fraction of the population that must be immune to stop sustained spread.
- Final epidemic size: the total fraction of the population infected over the course of an outbreak.
- Bistability: the system can settle into one of two stable long-term states depending on starting conditions. · level: research-level

<details><summary>Original abstract</summary>

Spatially heterogeneous models can capture complex transmission patterns, but pose challenges to theoretical analysis and data integration, whereas homogeneous models may lose accuracy. To address this limitation, we introduce the concept of a moving-interface ODE model inspired by the boundary-evolution idea of free-boundary PDEs, in which a finite-dimensional homogeneous system is formulated over a dynamically evolving transmission domain bounded by a moving interface. For infectious disease transmission, we propose a general compartmental model with a general moving interface, where the interface evolution law encompasses three classical free-boundary conditions. Using an SIR model as a case study, we show that, without demographic dynamics, spatio-temporal heterogeneity of susceptibles can reduce both the final epidemic size and the herd immunity threshold. A specific interface evolution law recovers our previous data-driven model, and the consistency between the present theory and earlier empirical findings supports the proposed framework. With demographic dynamics, the basic reproduction number remains the threshold for disease extinction and persistence, with the interface evolution law determining whether persistence leads to a unique stable equilibrium or bistability. Overall, the proposed framework provides a flexible and analytically tractable approach for incorporating spatio-temporal heterogeneity into homogeneous models, with potential applications beyond infectious disease transmission.

</details>

### [Inverse modeling of thermal expansion coefficients in heterogeneous biological tissue, with application to porcine liver](https://arxiv.org/abs/2612.14062)
*Prakarsh Pandey, Alexander McGhee, Audrey Evans et al.* · `q-bio.QM` · arXiv:2612.14062v1 · relevance 0.04

- **In one sentence**: An inverse finite-element thermoelasticity framework estimates spatially varying, possibly orthotropic, coefficient-of-thermal-expansion tensor fields from measured full-field strains, and is applied to porcine liver tissue heated from about 35 to 50 °C.
- **In plain words**: When tissue is heated, it stretches or shrinks, and how much it does this depends on a material property called the thermal expansion coefficient. This paper proposes a computer method that works backward from measured strain patterns on the surface of tissue to estimate that property at each location and in each direction. The authors tested the method on simulated examples and then applied it to a porcine liver sample heated over roughly 35 to 50 °C, finding values on the order of 10^-4 per °C that differ by direction.
- **Why it matters**: Knowing how tissue expands when heated matters for energy-based treatments such as thermal ablation, where heat is used to destroy tissue, and the text notes this property is poorly characterized. The work is a methodological step toward mapping such properties from experiments; its usefulness for clinical planning is not established in the text.
- **Background needed**: - Coefficient of thermal expansion (CTE): the fractional change in length of a material per degree of temperature change.
- Strain: the fractional deformation of a material; full-field strain means measured across the whole surface.
- Digital image correlation (DIC): a camera-based method that tracks surface patterns to measure deformation.
- Linear thermoelasticity: a simplified theory linking temperature change, stress and strain in elastic solids.
- Finite element method: a numerical technique that splits a body into small pieces to solve equations approximately.
- Inverse problem: inferring hidden causes (here, material properties) from observed effects (measured strains).
- Tensor and orthotropic: a tensor holds direction-dependent values; orthotropic means properties differ along three perpendicular axes. · level: research-level

<details><summary>Original abstract</summary>

The thermal expansion of biological tissues is very relevant to energy-based therapeutic interventions, yet the coefficient of thermal expansion (CTE) remains insufficiently characterized, particularly its spatial variation and directional dependence. In this work, we develop an inverse modeling framework based on linear thermoelasticity and the finite element method to estimate CTE tensor fields from experimentally measured strain fields. For prescribed elastic properties and temperature changes, the formulation incorporates mechanical equilibrium and boundary conditions and estimates CTE coefficients by minimizing a discrete equilibrium residual. We evaluate the framework using one- and two-dimensional numerical examples with uniform and spatially varying CTE, including isotropic and orthotropic cases. The verification studies show close agreement for uniform CTE distributions and recover the spatial patterns of heterogeneous distributions. We then apply the framework to experimental measurements of a porcine liver specimen, where full-field strain data are obtained using digital image correlation (DIC) over temperature intervals spanning approximately $35^\circ C$ to $50^\circ C$. The computed CTE values are on the order of $10^{-4}$~$^\circ C^{-1}$ and reveal anisotropic thermal expansion behavior in the porcine liver tissue. This demonstrates a methodology for characterizing the thermal expansion coefficients of biological tissues, and provides a numerical framework to bridge the gap between full-field experimental measurements and mechanistically grounded thermal characterization.

</details>

## Epidemiology

### [Laundered Deaths: Reverse Causation, Estimands and the Implausible Hazard of Stopping GLP-1 Receptor Agonists](https://www.medrxiv.org/content/10.64898/2026.12.08.26369977v1)
*Brophy, J.* · `epidemiology` · medRxiv doi:10.64898/2026.12.08.26369977 v1 · relevance 0.07

- **In one sentence**: A methodological critique arguing that a reported hazard ratio of 4.81 for death after stopping GLP-1 receptor agonists in type 2 diabetes is better explained by reverse causation and immortal-time bias than by loss of drug effect, illustrated with a worked example and Monte Carlo simulation.
- **In plain words**: A recent study found that people with type 2 diabetes who stopped a class of diabetes and weight drugs called GLP-1 receptor agonists had much higher death rates. This paper argues that the result is more likely caused by people stopping because they were already seriously ill, not by the drug wearing off. The authors check the numbers against trial evidence, work through a small example with known answers, and run computer simulations of a drug that does nothing.
- **Why it matters**: Observational studies of stopping medicines shape real prescribing decisions, so a finding that could make patients keep or restart drugs deserves scrutiny. The paper offers a general checklist for such studies: compare with randomised trials, define the question before analysis, and test the design on simulated data. The paper is a critique of one published study, and its conclusions depend on the authors' reading of that study's text, which I have not verified against the original.
- **Background needed**: - Hazard ratio (HR): the ratio of death rates over time between two groups; 4.81 means roughly 4.8 times the rate.
- Randomised controlled trial: participants are assigned to drug or placebo by chance, which is the usual benchmark for cause.
- Reverse causation: an illness causes the outcome being measured (here, stopping the drug), so the link looks like the drug's absence causing harm.
- Immortal-time bias: time during which a person had to survive to qualify for a group gets counted in the wrong group, making that group look better.
- Estimand: the precise quantity a study aims to measure, such as the effect of stopping versus continuing from a set starting point.
- Target trial: an imagined randomised trial that the observational analysis is designed to mimic.
- Monte Carlo simulation: repeated random simulated datasets used to test how a method behaves when the true answer is known (here, no drug effect). · level: research-level

<details><summary>Original abstract</summary>

Background. Observational studies have evaluated the association between drug discontinuation and adverse outcomes. A recent cohort study reported that discontinuing a glucagon-like peptide-1 receptor agonist (GLP-1 RA) in type 2 diabetics was associated with a hazard ratio (HR) of 4.81 for all-cause death. This raises three methodological lessons for drug discontinuation studies. Methods. First, we compared the reported association with the randomised evidence on GLP-1 RAs, using cumulative mortality curves for a trial-like population. Second, we specified the estimand and, in a worked example with exact expected values, compared three ways of allocating person-time to discontinuation. We then defined the corresponding target trial. Third, we used Monte Carlo simulation (100 replications of 10,000 initiators per scenario) of a drug with no effect on any outcome to test whether the study's design and classification rules could reproduce its results. Findings. Inverted, the reported HR implies that continuing treatment reduces all-cause mortality by 79%, against the 12% reduction observed in placebo-controlled randomised trials. Applied to similar GLP-1 RA trial populations, it implies a projected 5-year mortality after stopping of 34%, three times that observed in placebo arms (11%). In the worked example, with no drug effect, the authors' time-split allocation recovered the true rate ratio of 1, whereas assigning discontinuers' earlier follow-up to discontinuation created immortal time favouring discontinuation. In the Monte Carlo simulation, when stopping was unrelated to health, the published design gave HRs of 0.78 to 0.96. When serious illness prompted stopping, it gave HRs of about 2 to 3 for death and near 1 for myocardial infarction or stroke, the pattern seen in the published data. Interpretation. The reported association is better explained by reverse causation, in which deaths that follow illness-driven discontinuation are attributed to the discontinuation, than by loss of drug effect. Studies of discontinuation should check their estimates against randomised evidence, specify the desired estimand and the target trial before analysis, and use simulation to test whether their design can distinguish a true effect of discontinuation from the reasons people stop.

</details>

### [Variant-dependent fecal shedding improves wastewater informed estimation of infectious disease prevalence](https://www.medrxiv.org/content/10.64898/2026.12.04.26369711v1)
*Beckett, S. J.; Cheung, C.; Weitz, J. S.* · `epidemiology` · medRxiv doi:10.64898/2026.12.04.26369711 v1 · relevance 0.06

- **In one sentence**: Compares wastewater-derived COVID-19 prevalence estimates in Scotland against the Community Infection Survey, reporting parameter-free agreement over Oct 2020 to Feb 2023 and attributing residual differences to variant-specific fecal shedding rates.
- **In plain words**: Estimating how many people in a population currently have an infection is hard when relying on clinical test results, since those miss many people with mild or no symptoms. This paper uses public data from Scotland to compare an estimate built from sewage virus levels with results from a large household survey of COVID-19. The authors report that the two agree without fitting any adjustable parameters, and that the remaining gaps appear to track differences in how much virus different variants shed into wastewater.
- **Why it matters**: Wastewater monitoring could give a cheaper, population-wide view of infection levels that does not depend on who gets tested, which matters for outbreak response. The variant-dependence finding suggests wastewater models need recalibration as new variants emerge; the text alone does not show how far this generalises beyond COVID-19 in Scotland.
- **Background needed**: - Prevalence: the share of a population infected at a given time, as distinct from new cases reported by clinics.
- Community Infection Survey: a large random household survey that tests people regardless of symptoms, used here as a reference.
- Wastewater surveillance: measuring viral genetic material in sewage to track infection across a community.
- Fecal shedding: how much virus an infected person releases in stool, which sets how much reaches sewage; this can differ by variant.
- Quasi-steady state approximation: a simplifying mathematical assumption that the amount of virus in sewage changes slowly relative to the process generating it.
- Zero-shot, parameter-free: the model was applied without tuning its settings to the comparison data.
- Genomic surveillance: sequencing viral genomes to track which variants are circulating. · level: research-level

<details><summary>Original abstract</summary>

Real-time disease prevalence is challenging to estimate, hampering outbreak response efforts. Clinical cases can under-ascertain disease prevalence because they are biased by test availability, uptake, and towards symptomatic carriers. Community wastewater monitoring offers an alternative approach to estimate disease prevalence at scale. However, there are relatively few direct comparisons between wastewater-inferred and appropriately weighted community surveys, raising questions on whether wastewater signals can be used as more than qualitative indicators of spread and, instead, as real-time proxies for infection prevalence. Here, we utilize publicly available data in Scotland to aggregate and compare wastewater-inferred prevalence against large-scale household surveys of COVID-19. Leveraging a quasi-steady state approximation, we show zero-shot, parameter-free concordance between a wastewater-derived prevalence model compared against Community Infection Survey data in Scotland between October 3, 2020 and February 28, 2023. We then show that differences between wastewater and community survey signals can be explained in terms of differences in shedding rates associated with different viral variants. Our results support the need for calibrating wastewater based epidemiological studies against contemporary viral infections, supporting an integrated wastewater, household survey, and genomic surveillance approach to assessing population-level disease prevalence estimates.

</details>

## Infectious diseases

### [Rapid LAMP Assay Development for Diverse Viral Threats using Machine Learning-Guided Primer Design](https://www.medrxiv.org/content/10.64898/2026.12.07.26369868v1)
*Levine, Z. C.; Abay, T.; Siddiqui, S. M. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.07.26369868 v1 · relevance 0.07

- **In one sentence**: This paper describes GLAMP, a machine-learning-guided platform for designing loop-mediated isothermal amplification (LAMP) primers that accommodate sequence diversity, tested on Mpox and Lassa virus assays and a synthetic library of over 100,000 LAMP reactions.
- **In plain words**: Diagnostic tests need to be designed quickly when a new outbreak starts, and viruses mutate so the test has to cope with variation. This paper reports a way to design a simple, portable virus test that works without lab equipment, which the authors used during a 2025 Mpox outbreak in Sierra Leone and for Lassa virus. They also ran a very large set of test reactions to learn which design features make the test work well, and used that data to train a model that predicts which designs will give a fast result.
- **Why it matters**: Fast, equipment-light tests matter most where outbreaks happen and labs are scarce, so a faster way to design them could help outbreak response. The text reports mixed results: strong agreement with the standard lab test for Mpox, but only 53% overall agreement for the highly variable Lassa virus, so the approach is promising rather than proven across pathogens.
- **Background needed**: - Nucleic acid test: detects a virus by finding its genetic material (DNA or RNA).
- qPCR: the standard lab method for this; it needs a thermal cycler and lab setup, and is used here as the reference.
- LAMP: a method that copies a short genetic target at a single constant temperature, so it needs less equipment than qPCR.
- Primers: short synthetic DNA pieces that tell the test which sequence to copy; LAMP uses several at once, which makes them hard to design.
- Mismatch: a difference between the primer and the virus sequence, which can weaken detection; the position matters.
- Concordance: the share of samples where the new test and the reference test agree.
- Ct value: the cycle number at which qPCR detects the virus; a lower Ct means more virus present.
- ROC-AUC: a score from 0 to 1 for how well a model separates good from poor cases; 0.5 is chance. · level: research-level

<details><summary>Original abstract</summary>

Diagnostics for effective outbreak response must be rapidly designed and deployed at the point-of-need while accommodating pathogen sequence diversity. Loop-mediated isothermal amplification (LAMP) offers rapid, low-equipment nucleic acid detection, but its complex primer architecture makes assay design challenging. Here, we optimized a high-throughput platform to accelerate LAMP assay development and generate large-scale experimental datasets for understanding and predicting LAMP primer performance. During the 2025 Mpox outbreak in Sierra Leone, we rapidly designed primers and incorporated them into an extraction-free, portable LAMP assay that achieved 97.8% and 87.5% concordance with the gold-standard qPCR on extracted DNA and direct clinical lesion swabs respectively. For Lassa virus, a highly diverse diagnostic challenge, iterative empirical screening and sequence-guided optimization achieved 53% overall concordance and up to 92.9% concordance to gold-standard RT-qPCR on samples with high viral loads (Ct <30). To identify general determinants of LAMP performance, we designed and tested a synthetic library of over 100,000 LAMP reactions, and found that target abundance, primer identity, and mismatch position strongly influence amplification. We leveraged these data to train a machine-learning (ML) model to predict rapid amplification (Tp <30 min) with ROC-AUC of 0.875 (95% CI, 0.866-0.883) and rank primer sets by amplification speed (Spearman {rho} = 0.739, 95% CI, 0.724-0.754). Together, these advances establish the GLAMP (Guided LAMP) primer design platform, an empirically informed framework for scalable diversity-aware LAMP assay design across any pathogen.

</details>

### [Mortality from tropical diseases in Peru, 2017-2026: a nationwide study of death certificates](https://www.medrxiv.org/content/10.64898/2026.12.08.26369940v1)
*Copaja-Corzo, C.; Ramal-Asayag, C.; Celis-Salinas, J. C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.08.26369940 v1 · relevance 0.04

- **In one sentence**: A nationwide Peruvian analysis of 2017–2026 death certificates estimates tropical-disease mortality, adjusted for unregistered deaths, and compares it with surveillance counts, focusing on dengue, leptospirosis, snakebite and yellow fever.
- **In plain words**: The paper asks how many people in Peru die from tropical infections and related causes, and how many of those deaths public health surveillance actually picks up. The authors went through about 1.6 million death certificates from 2017 to 2026 and found 2,528 deaths from eight tropical diseases, more than half of them from dengue. They also report that the two sources of counts disagree a lot: death certificates recorded more leptospirosis and dengue deaths than surveillance did, but only a third as many yellow fever deaths.
- **Why it matters**: Dengue deaths rose during the 2023–2024 El Niño and the authors say this rise is larger than better registration of deaths can explain, which matters because another strong El Niño is reported to be under way in Peru. The text suggests that relying on one data source would miss many deaths, though how well the findings generalise beyond Peru is not something the summary can judge.
- **Background needed**: - El Niño: a periodic warming of Pacific Ocean waters off South America that brings heavier rain and warmer temperatures, which can increase mosquito-borne and water-related diseases.
- Dengue: a mosquito-borne viral infection; the 2023–2024 epidemic in the Americas was the largest recorded.
- Leptospirosis: a bacterial infection spread through water or soil contaminated by animal urine, often after flooding.
- Death certificates vs. surveillance: certificates record causes of death registered by civil authorities; surveillance is the health system's case-reporting. They can count different deaths.
- Age-standardised rate: a death rate adjusted for the age structure of the population so that groups can be compared fairly.
- Confidence interval (CI): the range of values consistent with the data; wider intervals mean more uncertainty.
- Case fatality: the share of people with a disease who die from it. · level: intermediate

<details><summary>Original abstract</summary>

Background. The 2023-2024 coastal El Nino coincided with the largest dengue epidemic recorded in the Americas, and since March 2026 Peru has been going through another El Nino of extraordinary magnitude. Yet it is not known how many people die from tropical diseases in the country, or how many of these deaths surveillance detects. Methodology/Principal findings. We analysed 1,595,155 death certificates from 2017 to 2026 using age-standardised rates corrected for unregistered deaths. Of 2,528 deaths from eight tropical diseases, dengue caused more than half (1,360). During the 2023-2024 El Nino, 527 more dengue deaths than expected were registered (95% CI 481-563), 801 after correcting for unregistered deaths, and they rose with the number of cases, not with case fatality. In 2025, even after accounting for improved registration, dengue mortality was 2.28 times that of 2018-2019 (1.68-3.09); for leptospirosis, the apparent doubling (2.01) fell to 1.25 (0.85-1.83). Death certificates recorded twice as many leptospirosis deaths as surveillance (224 versus 109) and 32% more dengue deaths, but only one third of yellow fever deaths. In Loreto, in the rainforest, adjusted mortality was 15.56 times that of the rest of Peru for snakebite envenoming (5.98-40.53) and 11.56 times for leptospirosis (5.72-23.38), and people who died from dengue were 30 years younger (median 30 versus 60). Conclusions/Significance. Dengue mortality in Peru increased beyond what improved registration explains, and no single source captures all deaths from tropical diseases. With a new El Nino under way, combining death certificates and surveillance would provide the baseline for preparing the response.

</details>

## Public and global health

### [Automated genomic surveillance report cards to enable pathogen control and elimination exemplified by cholera](https://www.medrxiv.org/content/10.64898/2026.12.07.26369863v1)
*Naughton, E. P.; Kasonde, M.; Coghlan, A. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.07.26369863 v1 · relevance 0.12

- **In one sentence**: The paper presents VibReport, an open-source tool that turns Pathogenwatch genomic analysis output for Vibrio cholerae into four audience-tailored surveillance report cards that assess genomes against the GTFCC genomic definition for epidemic cholera.
- **In plain words**: Cholera is one of several vaccine-preventable diseases that countries aim to eliminate by 2030. This paper describes a free software tool, VibReport, that takes the results of routine genome analysis of cholera bacteria and turns them into short, plain reports for different readers, from a one-page summary to a full technical report. The reports check each bacterial genome against an international definition of epidemic cholera, which bears on whether a country can be declared free of the disease.
- **Why it matters**: Genome sequencing is getting cheaper, but its value depends on whether health officials can read and act on the results without specialist training. The approach may be useful for other pathogens that have a genomic case definition, though the text does not show any tests of how well officials actually use these reports.
- **Background needed**: - Genomic surveillance: tracking disease by sequencing the DNA of pathogens collected from patients.
- Vibrio cholerae: the bacterium that causes cholera, an acute diarrhoeal disease spread through contaminated water and food.
- Elimination target: a goal of ending transmission in a region, which is different from simply controlling cases.
- GTFCC: the Global Task Force on Cholera Control, which publishes international cholera control guidance.
- Genomic case definition: a rule based on specific DNA features that decides whether a bacterial genome counts as part of an epidemic strain.
- Pathogenwatch: an online platform that runs genome analysis on pathogen sequences.
- Open-source: software whose code is freely available for anyone to inspect, use and modify. · level: intermediate

<details><summary>Original abstract</summary>

Falling sequencing costs have made pathogen genomic surveillance increasingly attainable, but its true value depends on whether genomic data reach decision-makers in formats that inform actionable decisions. Several vaccine-preventable diseases, including cholera, are targeted for elimination by 2030. Meeting such targets requires genomic evidence to be interpretable by public health teams and decision-makers, not by bioinformaticians alone. Genomic definitions have been incorporated into international cholera control guidelines by the Global Task Force on Cholera Control (GTFCC), offering an opportunity to use genomic reporting to support data-driven public health decision-making. Here, we use cholera as the exemplar for genomic reporting in support of pathogen elimination by presenting VibReport, an open-source application that converts the output of a routine analysis in the Pathogenwatch platform, into four 'genomic surveillance report cards', tailored to distinct audiences, from one-page Executive Summaries to exhaustive reports. Crucially, our reports assess Vibrio cholerae genomes against the GTFCC definition for epidemic cholera, with direct implications for a country's cholera-free status. Together, Pathogenwatch and VibReport lower the barrier to using genomics to inform and report on cholera outbreaks, with VibReport's reporting framework being applicable to any pathogen for which a genomic case definition exists.

</details>

### [Cost-Effectiveness of Ibogaine-Assisted Therapy Compared With Methadone and Buprenorphine for Opioid Use Disorder: A US Medicaid Perspective](https://www.medrxiv.org/content/10.64898/2026.12.05.26369517v1)
*Marseille, E.; Bertozzi, S. M.; Kahn, J. G.* · `health economics` · medRxiv doi:10.64898/2026.12.05.26369517 v1 · relevance 0.07

- **In one sentence**: A three-arm, six-state Markov cohort model comparing ibogaine-assisted therapy with methadone and buprenorphine for opioid use disorder from a US Medicaid perspective, including expected value of perfect and sample information.
- **In plain words**: This paper asks whether a single ibogaine-assisted treatment session, a psychedelic-based approach to opioid addiction, is worth its cost to a public insurance program (Medicaid) compared with standard medicines like methadone. The authors built a computer simulation of adults starting treatment at age 40 and tested how the answer changes with how long people stay off opioids. They found that ibogaine is not cost-effective at 12 months or 5 years, and could become so over 20 years only if abstinence lasts well beyond the first year.
- **Why it matters**: Ibogaine is a controversial, largely unregulated treatment, so a cost analysis that shows how much the result depends on long-term abstinence data is useful for funders and trial designers. The paper's main message is about evidence gaps rather than a settled verdict on the drug.
- **Background needed**: - Opioid use disorder: a condition of compulsive opioid use; standard medicines such as methadone and buprenorphine reduce use and cravings.
- Ibogaine: a plant-derived psychedelic studied as a rapid addiction treatment; it is not approved for this use in the US and the evidence comes from observational series.
- Medicaid: the US government health insurance program for low-income people, which the analysis takes as its point of view on costs.
- Markov model: a simulation that moves a cohort of people between health states (e.g., abstinent, relapsed, dead) in fixed time steps.
- QALY (quality-adjusted life-year): one year of life in full health; used to compare benefits across treatments.
- Net monetary benefit: a way to combine cost and health gain into one dollar figure, using a willingness-to-pay threshold of $100,000 per QALY here.
- EVPI / EVSI: expected value of perfect information and of sample information; estimates of how much it would be worth to eliminate uncertainty or to run a further study.
- Key finding in the abstract: 29.5% of all who start ibogaine remain abstinent at 12 months, and the result hinges on whether abstinence continues beyond that point. · level: research-level

<details><summary>Original abstract</summary>

Objectives: To estimate the cost-effectiveness of ibogaine-assisted therapy (IAT) compared with methadone and buprenorphine for opioid use disorder from a US Medicaid perspective, and the value of further research. Methods: Three-arm, six-state Markov cohort model of adults starting treatment at age 40. Abstinence after IAT follows a relapse curve set so that 29.5% of all who start IAT remain abstinent at 12 months, pooled from the two observational series with 12-month follow-up; a durability input governs abstinence beyond 12 months. The ibogaine price was assumed to be $5,000 per course. Outcomes were net monetary benefit (NMB) at $100,000 per quality-adjusted life-year (QALY) at 12 months, 5 and 20 years, and the expected value of perfect and sample information. Results: At 12 months IAT cost $11,420 more than methadone for 0.0217 fewer QALYs and was not cost-effective at any price, including zero. At 5 years methadone remained preferred, by $5,149. If abstinence continues to decline along the fitted curve, IAT overtakes methadone at 6.7 years and exceeds its NMB by $33,790 at 20 years; if abstinence ended at 12 months, methadone would be preferred at every horizon. IAT and methadone tie at 5 years if 32.7% of all who start IAT remain abstinent at 12 months, and at 20 years if 20.5% do. Per-person EVPI was $4,240 (5 years) and $4,991 (20 years), of which abstinence at 12 months accounted for 48% and 30%, respectively. Extending follow-up of a 200-person study from 12 to 24 months raised its value from $1,027 to $1,453 per future patient for a 20-year decision. Conclusions: IAT is not cost-effective for Medicaid at 12 months or 5 years and becomes so at longer horizons only if abstinence persists well beyond 12 months. Trials should measure continuous abstinence among all who start treatment and follow participants beyond the endpoint that licensure requires.

</details>

## Psychiatry and neurology

### [PPP2R5D-related parkinsonism: results from a large global multi-ancestry analysis](https://www.medrxiv.org/content/10.64898/2026.12.08.26368981v1)
*Keller Sarmiento, I. J.; Bovenzi, R.; Cogan, G. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.08.26368981 v1 · relevance 0.15

- **In one sentence**: A large multi-ancestry genetic screen of Parkinson's disease cohorts links rare PPP2R5D gene variants to an early-onset, levodopa-responsive parkinsonism, with some carriers lacking the features of Jordan syndrome.
- **In plain words**: Researchers looked for rare changes in a gene called PPP2R5D in tens of thousands of people with Parkinson's disease and in a smaller group of people without it. They found seven changes judged likely to cause disease, carried by 23 unrelated people, and most of these people developed symptoms before age 50. The group's symptoms generally responded to levodopa, the standard Parkinson's medicine.
- **Why it matters**: The gene is already known to cause Jordan syndrome, a developmental disorder, so this links it to a movement disorder that could be missed without genetic testing. The authors suggest PPP2R5D should be included in testing for early-onset Parkinson's, though the rarity (about 0.046% of those screened) means its overall impact on clinical practice is likely modest.
- **Background needed**: - Parkinsonism: a group of movement problems (tremor, slowness, stiffness) like those of Parkinson's disease.
- Early-onset: symptoms starting before age 50.
- Levodopa: a drug that replaces the brain chemical dopamine; "responsive" means symptoms improve on it.
- Deep-brain stimulation: a surgically implanted electrode that modulates brain activity to ease symptoms.
- Gene variant: a change in a person's DNA sequence; "pathogenic/likely pathogenic" means judged to cause disease; "variant of uncertain significance" means its effect is not yet known.
- Missense vs loss-of-function: a missense change swaps one building block of a protein; a loss-of-function change likely disables the gene's protein.
- Jordan syndrome: a neurodevelopmental condition with intellectual disability, autism features and epilepsy, caused by PPP2R5D variants.
- Multi-ancestry: the study included people from many different genetic backgrounds. · level: research-level

<details><summary>Original abstract</summary>

Background: Pathogenic variants in PPP2R5D are known to cause Jordan syndrome, a neurodevelopmental disorder featuring intellectual disability, autism spectrum disorder, and epilepsy. Parkinsonism has been described in a small number of individuals. Objective: Here, we report the identification of PPP2R5D pathogenic or likely pathogenic variants in a large global Parkinson's disease cohort and define the genetic and clinical spectrum of PPP2R5D-related parkinsonism. Methods: We screened for exonic and splice-site PPP2R5D variants in 50,304 individuals with Parkinson's Disease across 11 ancestries from the Global Parkinson's Genetics Program, the Parkinson's Foundation PD GENEration study, and the Paris Brain Institute cohorts, and 15,312 controls from the Global Parkinson's Genetics Program. Results: Seven pathogenic or likely pathogenic missense variants were identified in 23 unrelated individuals with Parkinson's Disease (0.046%). Three additional missense variants of uncertain significance located within mutational hotspots and two predicted loss-of-function variants were identified in five individuals with PD and prioritized for further phenotypic characterization. Among pathogenic and likely pathogenic variant carriers, 87% (20/23) had early-onset parkinsonism (before age 50 years). Levodopa responsiveness was documented in all individuals with available data. Clinical benefit from deep-brain stimulation was reported in all three treated individuals with available outcome data. Clinical features of Jordan Syndrome were reported in 12 out of 16 individuals with available data (75%). Conclusions: Our study represents a large-scale, multi-ancestry characterization of PPP2R5D-related parkinsonism, showing that it frequently presents as an early-onset, levodopa-responsive parkinsonism phenotype, sometimes in the absence of Jordan syndrome features. These findings support inclusion of PPP2R5D in the diagnostic work-up of early-onset Parkinson's Disease.

</details>

### [Fast α-synuclein seeding kinetics and amyloid-β co-pathology predict accelerated cognitive decline in Parkinson's Disease: A Cross-Sectional and Longitudinal Analysis](https://www.medrxiv.org/content/10.64898/2026.12.07.26369817v1)
*Zeynali, M.; Xiao, B.; Hien Ng, J. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.07.26369817 v1 · relevance 0.10

- **In one sentence**: In Parkinson's disease patients from the PPMI cohort, faster cerebrospinal fluid α-synuclein seeding (time to threshold in seed amplification assays) was associated with lower Alzheimer-type CSF markers, and the subgroup with both fast seeding and amyloid-β positivity showed steeper MoCA decline over 10 years.</one_liner>
<parameter name="plain">Parkinson's disease is very varied from person to person, and some of that variation may come from the interaction between abnormal α-synuclein protein clumping and Alzheimer-type changes in the brain. The researchers used spinal fluid tests from about 931 patients, measuring how quickly the α-synuclein clumping reaction reaches a threshold and comparing this with Alzheimer-related markers. They found that faster reactions went with lower levels of several Alzheimer-type markers, and that patients with both fast reactions and amyloid-β positivity declined faster on a cognitive test over 10 years.</plain>
<parameter name="why">If confirmed, this suggests that measuring how fast a spinal fluid test turns positive could help separate Parkinson's patients who are more likely to develop cognitive decline, which matters for stratifying patients in research and trials. The text does not show whether this subtype is causal or whether it would hold in other cohorts, so it should be treated as an early association.</het>
<parameter name="background">- Parkinson's disease (PD): a movement disorder with abnormal α-synuclein protein clumps in the brain.
- Alzheimer's disease (AD) co-pathology: amyloid-β and tau protein changes that can occur alongside PD.
- Seed amplification assay (SAA): a lab test that multiplies tiny amounts of misfolded protein to detect them; "time to threshold" is how long the reaction takes to become positive.
- Fast vs slow time to threshold: a continuous measure of how quickly the reaction turns positive, used here to split patients into two groups.
- CSF biomarkers: measurements in spinal fluid, such as amyloid-β42/40 and tau/p-tau181.
- MoCA: a widely used 30-point cognitive screening test.
- PPMI: the Parkinson's Progression Markers Initiative, a large observational study that provided the data.
- Linear mixed models: statistical methods for tracking repeated measures over time within individuals.</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Background: Parkinson's disease (PD) heterogeneity may stem from interactions between -synuclein aggregation and Alzheimer's disease (AD) co-pathologies. Quantitative kinetic measures from cerebrospinal fluid (CSF) -synuclein seed amplification assays (SAAs), such as time to threshold (TTT), may capture biologically meaningful variation beyond binary positivity. However, the relationship between SAA-derived kinetics and AD biomarkers in PD remains unclear. We investigated cross-sectional and longitudinal associations between TTT and AD biomarkers in PD. We also assessed whether any novel biomarker-based PD subtype shows more severe progression. Methods: Baseline CSF AD biomarkers (A{beta}42, A{beta}40, t-tau, p-tau181) were compared across SAA qualitative (positive/negative) and quantitative (Fast/Slow TTT) groups. Linear mixed models were used to evaluate the longitudinal changes in AD biomarkers across SAA quantitative groups and disease trajectories for the potentially biological PD subtype. Findings: Among 931 idiopathic PD patients (Projects 125 and 159, n = 510; Project 283, n = 890) from the PPMI cohort, lower A{beta}42, A{beta}40, t-tau, and p-tau181 levels were significantly associated with the fast TTT group (all ORs<1, p<0.05). These biomarkers remained significantly lower in the fast TTT group across all available follow-up visits. Clinically, the subgroup with simultaneous A{beta} positivity and fast TTT showed a significantly steeper decline in MoCA scores than the A{beta}-positive/slow TTT group over 10 years of follow-up (-0.34 vs -0.18 points/year, p=0.016). Interpretation: Fast -synuclein seeding kinetics in PD were significantly associated with A{beta} positivity. This may help identify a potentially distinct biological PD subtype with concurrent fast TTT and A{beta} positivity that predicts aggressive cognitive decline over 10 years, supporting biomarker-based stratification for precision medicine.

</details>

## Oncology

### [The burden of cancer in Africa in 2024 and projected burden to 2050: a country-level analysis of GLOBOCAN estimates for 54 African countries and territories](https://www.medrxiv.org/content/10.64898/2026.12.07.26369830v1)
*Mate, O.; Ibrahim, B.; Mohammed, S.-a. H. et al.* · `oncology` · medRxiv doi:10.64898/2026.12.07.26369830 v1 · relevance 0.07

- **In one sentence**: A country-level analysis of GLOBOCAN 2024 cancer incidence and mortality estimates for 54 African countries and territories, with projections to 2050 that hold current age-specific rates constant to isolate the effect of population growth and ageing.
- **In plain words**: This paper looks at how many people in Africa get cancer and die from it, using the newest international estimates for 2024. The authors also asked what would happen by 2050 if only population growth and ageing changed, with cancer rates for each age group kept the same. They found about 1.2 million new cases and 726,000 deaths in 2024, and that these numbers would more than double by 2050 on demographic trends alone.
- **Why it matters**: Earlier continental estimates for Africa relied on older GLOBOCAN releases, so an updated, country-by-country picture can inform where prevention, screening and treatment capacity are needed. The projections are demographic only and do not model changes in risk, screening or treatment, so they show a baseline pressure rather than a forecast of what will happen.
- **Background needed**: - GLOBOCAN: the International Agency for Research on Cancer's periodic database of estimated cancer cases and deaths by country.
- Incidence: number of new cancer diagnoses in a period; mortality: number of deaths.
- Age-standardized rate (ASR): a rate adjusted to a standard age structure so countries with different age profiles can be compared, per 100,000 people.
- Mortality-to-incidence ratio (MIR): deaths divided by new cases; a higher value roughly signals poorer survival, while a lower value suggests better survival.
- Demographic projection: estimates that change only with population size and age structure, with rates held fixed.
- Breast and cervical cancer early detection is highlighted as a priority in the paper's conclusions. · level: intermediate

<details><summary>Original abstract</summary>

Background: Cancer is an increasing cause of premature death in Africa, but continental estimates rely on earlier GLOBOCAN releases. We used GLOBOCAN 2024 to describe the cancer burden in Africa by country, UN sub-region, sex and cancer site, and to quantify how population growth and ageing alone would change it by 2050. Methods: We analyzed GLOBOCAN 2024 estimates from the Global Cancer Observatory for 54 African countries and territories: new cases, deaths, age-standardized rates (ASR), projections to 2050, 35 cancer sites and deaths by sex. We calculated mortality-to-incidence ratios (MIR), male:female death ratios and projected changes. Projections hold 2024 age-specific rates constant, reflecting demographic change only. Results: In 2024 Africa had 1,215,256 new cancer cases and 726,250 deaths (MIR 0.60). Five countries (Nigeria, Egypt, South Africa, Ethiopia and Algeria) accounted for 44.7% of cases. National incidence ASR ranged from 54.5 to 266.3 and mortality ASR from 36.3 to 181.6 per 100,000. Breast (19.0% of cases), cervical, prostate, colorectal and liver cancers were most frequent. Women accounted for 53.9% of deaths; male predominance was largely confined to Northern Africa. By 2050, annual cases would reach 2.64 million (+118%) and deaths 1.64 million (+125%), with the fastest growth in Eastern and Middle Africa. Conclusions: On demographic trends alone, cancer cases and deaths in Africa would more than double. Absolute burden and age-standardized risk are concentrated in different countries, so planning should consider both. Priorities are stronger registration, prevention, early detection of breast and cervical cancer, and expanded treatment and palliative capacity.

</details>

## Health informatics and medical AI

### [A Multimuscle Surface EMG Study Relating Perceived Fatigue and Clinician-Rated Muscle Tightness During Isometric Contraction](https://www.medrxiv.org/content/10.64898/2026.12.09.26368929v1)
*Lim, J.; Lu, L.; Goonewardena, K. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.09.26368929 v1 · relevance 0.05

- **In one sentence**: A multi-muscle surface EMG study in 40 participants compares participant-reported and clinician-rated muscle fatigue after an isometric task, and tests whether machine learning on EMG features can classify fatigue against each assessment.
- **In plain words**: Doctors and therapists usually judge muscle fatigue by asking patients how tired they feel or by pressing on the muscle, and both methods are subjective and only occasional. This study recorded electrical activity from nine arm and shoulder muscles in 40 people doing a holding task, and asked both the participants and clinicians to rank which muscles felt most fatigued. The rankings disagreed significantly, and computer models trained on the electrical signals could partly predict each type of fatigue judgment.
- **Why it matters**: Objective, continuous fatigue measures could complement subjective checks in clinical or rehabilitation settings, but the study reports only moderate-to-good prediction, with the clinician-based model performing better (AUC 0.878) than the participant-based one (0.753). Its relevance to real clinical use is not established by these results alone.
- **Background needed**: - Surface EMG (sEMG): electrodes on the skin that record the electrical signals produced when muscles contract.
- Isometric contraction: holding a muscle at tension without the limb moving.
- Muscle fatigue: a temporary drop in a muscle's ability to produce force after sustained use.
- Palpation: a clinician feeling the muscle with their hands to judge tightness.
- Machine learning classifier: an algorithm trained to sort data into categories, here fatigued versus non-fatigued.
- AUC-ROC: a 0 to 1 score of how well a classifier separates two groups; 0.5 is chance and 1.0 is perfect.
- Mean absolute error (MAE): the average size of prediction errors, in the units of the score being predicted. · level: research-level

<details><summary>Original abstract</summary>

Muscle fatigue lacks a universally accepted assessment standard; while commonly used approaches, such as self-report or clinician palpation, are subjective and episodic for continuous monitoring. Surface electromyography (sEMG) provides objective, real-time information but remains underutilized due to poor interpretability, leaving a gap between sensor-derived measures and clinical practice. To address this, we collected high-quality sEMG signals from nine upper-limb muscles in 40 participants performing an isometric task, with fatigue evaluated by both clinicians and participants. First, by comparing post-task top-three fatigue rankings from subjects (SF) and clinicians (CF), we showed using a rank-based test that these rankings differed significantly, demonstrating inconsistency between subjective and clinical perspectives and supporting ranking as a practical means of identifying fatigued versus non-fatigued muscles. Building on this, we identified key sEMG features associated with the two types of fatigue assessment, and trained eight machine learning classifiers to discriminate between fatigued and non-fatigued states. The best area under the receiver operating characteristic curve (AUC-ROC) was 0.878 for CF assessment and 0.753 for SF assessment. We further performed regression analysis to examine associations between sEMG features and CF assessment scores, with the most accurate prediction yielded a mean absolute error (MAE) of 0.107 on the anterior deltoid muscle. These results characterize engineered sEMG features corresponding to perceived fatigue and palpation-based tightness. The study provides a quantitative basis for examining complementary information provided by perception, palpation and electrophysiology on muscle fatigue assessment.

</details>

### [From the computer lab to the clinic: a packaging approach for lifecycle management of AI clinical decision support tools](https://www.medrxiv.org/content/10.64898/2026.12.07.26369834v1)
*Free, R. C.; Ifeajika, N.; Maniatopoulos, G.* · `health informatics` · medRxiv doi:10.64898/2026.12.07.26369834 v1 · relevance 0.04

- **In one sentence**: This paper proposes and prototypes a software "packaging" approach that bundles an AI clinical decision support tool with its evidence and metadata so it can be reconstructed, evaluated and monitored across the translational lifecycle, tested on a synthetic dataset.
- **In plain words**: Many AI tools that help doctors make decisions never make it into routine clinical use, and part of the reason is technical: the work done to build, test, connect and monitor a tool is hard to carry from one stage to the next. The authors built a prototype software tool that wraps an example AI system, its records and its evidence into a single standardised package. They tested it on made-up patient data and found the package could be rebuilt and evaluated in different computing environments.
- **Why it matters**: Getting AI tools into real clinics is a widely recognised bottleneck, so a way to keep evidence and records attached to the tool across its life could be useful. However, the test was technical only, on synthetic data, and the authors state that further development and evaluation are needed to show whether it actually improves clinical implementation.
- **Background needed**: - Clinical decision support (CDS): software that gives clinicians advice or alerts to inform care.
- Translational lifecycle: the path from building a model, to testing it, to deploying it in hospitals and monitoring it afterwards.
- Serialisation: converting a software object into a stored file format so it can be saved and later rebuilt.
- Provenance: a record of where data, models and decisions came from.
- Model governance: rules and oversight for how an AI model is approved, updated and retired.
- Synthetic dataset: artificially generated data used for testing, not real patient records.
- Existing standards: the paper builds its package design on established data and software formats rather than inventing new ones. · level: intermediate

<details><summary>Original abstract</summary>

Objectives Despite their potential to address many challenges facing healthcare, a limited number of algorithmic and artificial intelligence-based clinical decision support tools (AI-CDS) have been deployed in clinical practice. Technical reasons for this extend beyond model development, across evaluation, integration, deployment and post-deployment monitoring. This study explores how a software-driven 'packaging' approach could reduce technical barriers to implementation. Methods A prototype software tool was developed to demonstrate and evaluate the packaging approach, incorporating a tiered serialisation and reconstruction methodology. An exemplar package for AI-CDS was created alongside a synthetic data set to evaluate the technical feasibility. Results Based on existing standards, a package design which can incorporate and manage information and evidence collected across the AI-CDS translational lifecycle was created. Its technical feasibility was demonstrated using the prototype tool. The exemplar AI-CDS package was successfully reconstructed and evaluated across different computational environments using the synthetic data set. Discussion Extrapolating the approach into a software-driven framework could enable information generated during tool development and evaluation to be reused or updated during subsequent stages. Mapping the proposed framework against recognised requirements for healthcare AI implementation identified multiple domains it could support including provenance, validation, explainability, monitoring, model governance and regulatory evidence generation. Conclusion This study demonstrates the feasibility of a packaging approach and explores its potential for reducing technical and implementation barriers that currently limit adoption of AI-CDS. However, further development and subsequent evaluation would be required to determine whether the approach would improve clinical implementation.

</details>

## Econometrics and applied economics

### [Structural density estimation under endogeneity](https://arxiv.org/abs/2612.13858)
*Alexander Mayer, Dominik Wied* · `econ.EM` · arXiv:2612.13858v1 · relevance 0.15

- **In one sentence**: The paper develops estimation and uniform inference for the structural density (the derivative of the structural distribution function) in a triangular model with endogenous regressors, comparing two distribution-regression-based estimators and showing they coincide asymptotically under local cubic specifications with robust bias correction.
- **In plain words**: The paper studies how to estimate the full shape of an outcome's distribution (how likely each value is) when the factor of interest is tangled up with unobserved influences, so simple comparisons would be misleading. The authors compare two related estimation methods and show that, under a particular smoothing choice, they give the same answer in large samples. They also build confidence bands around the estimated shape that are designed to hold their stated coverage, and test them in simulations and in applications to Engel curves (spending on goods as income changes) and to a distributional Mincer earnings equation (the wage-schooling-experience relationship).
- **Why it matters**: Reliable confidence bands for a whole density under endogeneity are a practical need in applied microeconomics, where researchers often report only averages. The text does not indicate how the methods compare with existing alternatives beyond what is stated, so the broader significance is best judged by specialists.
- **Background needed**: - Endogeneity: a explanatory variable is correlated with unobserved factors, so naive regression is biased.
- Triangular model: an instrument-based setup where the endogenous variable is first explained by instruments, then the outcome is explained by it and the first-stage residual.
- Distribution function and density: the distribution function gives the chance the outcome is below a value; the density is its slope, showing where outcomes concentrate.
- Distribution regression: modeling the probability that the outcome falls below each threshold as a function of covariates.
- Local polynomial smoothing: fitting simple polynomial curves over small windows of data to estimate a function.
- Robust bias correction and uniform confidence bands: adjusting for smoothing bias so that a band covering the whole curve has the stated probability of containing the true curve. · level: research-level

<details><summary>Original abstract</summary>

We develop techniques for estimation and inference on the structural density, the derivative of the distribution structural function, in a triangular model. We compare two estimators built on the same distribution regression: one smooths the estimated distribution structural function with local polynomials, the other differentiates the moment conditions. Both estimators coincide asymptotically for the local cubic specifications for which robust bias correction yields uniform confidence bands with asymptotically exact coverage. Simulations and applications to Engel curves and to a distributional Mincer earnings equation show the usefulness in finite samples.

</details>

### [Functional Difference-in-Differences](https://arxiv.org/abs/2612.15145)
*Florian Heinrichs (FH Aachen - University of Applied Sciences), Martin Schumann (Maastricht University)* · `econ.EM` · arXiv:2612.15145v1 · relevance 0.10

- **In one sentence**: The paper extends difference-in-differences causal methods to curve-valued outcomes, covering identification under pointwise parallel trends, a function-valued central limit theorem, multiplier-bootstrap simultaneous confidence bands, and equivalence tests for pre-trends in sup, mean, or RMS norms.
- **In plain words**: Difference-in-differences is a common way to estimate the effect of a policy or event by comparing how treated and untreated groups change over time. This paper adapts that method to outcomes that are whole curves, such as a household's electricity use across the day, rather than single numbers. The authors show how to estimate the average effect on the treated as a curve, build confidence bands around it, and test whether the groups were on similar paths before the event.
- **Why it matters**: Many datasets now record full profiles (daily load shapes, wage distributions by quantile) rather than one summary number, and this gives a way to study policy effects on those profiles directly. The text illustrates the methods with a London time-of-use electricity tariff and Monte Carlo experiments; it does not report how large or how general the gains are beyond these examples.
- **Background needed**: - Difference-in-differences: compares change over time between a treated group and a comparison group.
- Parallel trends: the key assumption that, without the event, both groups would have changed in the same way.
- Event study: regression showing effects in each period before and after the event; pre-period effects serve as placebo checks.
- Functional data: each observation is a curve (a function), analysed point by point along its domain.
- Central limit theorem and bootstrap: standard tools for approximating the distribution of estimates; the multiplier bootstrap is a resampling method for building confidence bands.
- Simultaneous confidence band: a band that covers the whole true curve with stated probability, not just one point.
- Equivalence test: tests whether an effect is small enough to be negligible, rather than merely not significant.
- Nadaraya-Watson smoothing: a kernel method that turns noisy grid measurements into a smooth curve. · level: research-level

<details><summary>Original abstract</summary>

We develop difference-in-differences methods for panel data with curve-valued outcomes. In the canonical simultaneous-adoption design, the functional average treatment effect on the treated is identified under parallel trends imposed pointwise along the curve, and the estimator coincides with the usual two-way fixed effects event-study regression run at every point of the curve. We establish a function-valued central limit theorem for the multi-period event-study process and construct multiplier-bootstrap simultaneous confidence bands. To assess parallel trends, we extend equivalence tests for pre-trends from scalars to curves, allowing researchers to test whether placebo deviations are negligible in the supremum, mean, or root-mean-square norm. The asymptotic theory remains valid when curves are observed on a discrete grid with measurement error after Nadaraya-Watson smoothing. Monte Carlo experiments and an application to London household half-hourly load curves around a time-of-use tariff illustrate the methods. A supplement illustrates staggered cohort contrasts of state wage quantile curves.

</details>

## Economic theory

### [Lim-Average Equilibrium in Stochastic Games](https://arxiv.org/abs/2612.15000)
*Abraham Neyman* · `econ.TH` · arXiv:2612.15000v1 · relevance 0.06

- **In one sentence**: The paper defines a long-run average-payoff equilibrium concept (lim-average ε-equilibrium) for stochastic games and proves existence under affine payoff and transition structure with convex semialgebraic action sets.
- **In plain words**: The paper studies games where several players repeatedly make choices, the situation changes randomly from round to round, and each player cares about the average payoff over a very long time. It introduces a new kind of "almost-best-response" stable outcome for such games, called a lim-average ε-equilibrium, where no player can gain more than a small amount ε by deviating. The authors show that such an outcome always exists under stated conditions, including all finite games where players can use mixed (randomized) strategies that others can see.
- **Why it matters**: Long-run average payoffs are a standard way to evaluate repeated strategic situations, and different papers use different definitions of them, so a concept that holds across four common criteria at once is useful for comparing results. The text does not discuss applications beyond the theoretical setting, so its practical reach is unclear from this excerpt alone.
- **Background needed**: - Stochastic game: a repeated game in which the current state of the world changes randomly depending on players' actions.
- Equilibrium: a profile of strategies where no single player gains by switching alone; an ε-equilibrium allows gains of at most a small amount ε.
- Stage payoff: the payoff in one round; the average payoff is the mean over many rounds, and the limit asks what happens as the number of rounds grows.
- Limit inferior / limit superior: the smallest and largest values an average payoff sequence approaches in the long run.
- Mixed action: a randomized choice among possible actions, described by probabilities.
- Affine: a relationship in which payoffs and transition probabilities change linearly (no squared or product terms) with each player's own action.
- Semialgebraic set: a set described by polynomial inequalities and equalities; a broad, tractable class of shapes.
- Patient valuation: a way of discounting future payoffs where players care about the future almost as much as the present. · level: research-level

<details><summary>Original abstract</summary>

We introduce a notion of long-run average equilibrium for stochastic games, called a lim-average $\varepsilon$-equilibrium. We prove existence for every $\varepsilon>0$ in stochastic games with finitely many players and states, bounded convex semialgebraic action sets in finite-dimensional Euclidean spaces, and stage payoffs and transition probabilities that are affine in each player's action. In particular, the result applies to finite stochastic games with observable mixed actions. Every lim-average $\varepsilon$-equilibrium is an $\varepsilon$-equilibrium under each of four familiar payoff criteria. One may take the expectation of the limit inferior or the limit superior of the realized average payoffs, or take the limit inferior or the limit superior of the expected average payoffs. For every player and every unilateral deviation, the limit superior, as $n\to\infty$, of the gain in expected $n$-stage average payoff is at most $\varepsilon$. Equivalently, the same profile is an $\varepsilon$-equilibrium for every patient valuation of the stream of expected stage payoffs.

</details>

### [Learning to Compete: Intellectual~Property and Generative AI](https://arxiv.org/abs/2612.15389)
*Peter Achim* · `econ.TH` · arXiv:2612.15389v1 · relevance 0.06

- **In one sentence**: A microeconomic model treats generative AI as a production technology that learns from existing works, and uses it to study how intellectual property rights (input rights and output protection) should be assigned when AI competes with human creators.
- **In plain words**: This paper asks how copyright-style rules should work when AI systems are trained on human-made creative works and then compete with those same creators. The authors build an economic model in which an AI's skill depends on how much and what kind of training material it sees. They use it to compare different ways of granting rights over that training material and over the AI's outputs.
- **Why it matters**: Debates over AI training data and creators' pay are active in law and policy, and this paper offers a formal economic framework for them. The abstract states its findings as conditional results, so the practical weight of any specific rule depends on the model's assumptions, which the summary here does not cover.
- **Background needed**: - Intellectual property (IP): legal rights over creative and inventive works, such as copyright.
- Generative AI: software that produces new text, images or other content in response to prompts.
- Differentiated-product competition: a market model where similar but not identical products compete, so each seller has some niche.
- Statistical learning: how a system improves its predictions or outputs by being trained on data.
- Input rights: rights over using existing works as training material. "Individual" means each creator controls their own work; "collective" means rights are pooled.
- Output protection: rights over the works an AI or person produces. · level: research-level

<details><summary>Original abstract</summary>

This paper develops a microeconomic framework for generative AI as a prompt-responsive production technology whose productive capabilities are learned from existing intellectual works. The quantity and composition of the training corpus determine how accurately the technology can produce works with particular characteristics. By integrating statistical learning with a model of differentiated-product competition, the paper examines the economic foundations and optimal design of intellectual property rights. Under individual input rights, competition from AI can reduce intellectual production sufficiently to constrain its own learning. Collective input rights sustain production incentives but can make the acquisition of training information commercially infeasible. Output protection can simultaneously increase human production and improve AI accuracy by inducing the production of informative works. The optimal assignment of intellectual property rights depends on the differentiation of intellectual works, the efficiency of learning, and the commercial feasibility of compensating creators.v `b

</details>

## Game theory and algorithmic economics

### [Tight Approximation Bounds for Clock Auctions](https://arxiv.org/abs/2612.15114)
*Mahyar Afshinmehr, Josh Ascher, Arash Ashuri et al.* · `cs.GT` · arXiv:2612.15114v1 · relevance 0.14

- **In one sentence**: The paper shows that clock auctions, and any obviously strategyproof auction, must lose a super-constant Omega(log n / log log n) factor of welfare in the worst case, and matches this with a randomized prior-free clock auction, with tight bounds under alternative parameterizations and a constant approximation for disjoint maximal feasible sets.
- **In plain words**: This paper studies auctions where a price goes up over time and bidders drop out once the price exceeds what they will pay. Such auctions are simple and hard to manipulate, but they can only learn about a bidder's value by raising the price, and a bidder who drops out cannot come back. The authors measure how much total value (welfare) this costs and find that the loss grows slowly with the number of bidders, at a rate of log n over log log n, with a matching guarantee from a randomized design.
- **Why it matters**: It settles a question the authors describe as the main open problem in this line of work: whether a constant approximation is possible for clock auctions. It also quantifies the price of making strategyproofness "obvious," which matters for designers who want auctions that participants can easily understand and trust.
- **Background needed**: - Auction and mechanism design: designing rules so bidders gain by reporting their true values.
- Strategyproof: truthful bidding is the best strategy, no matter what others do.
- Obviously strategyproof: truthfulness is easy to see, requiring no complicated reasoning.
- Clock auction: a descending or ascending price is announced; bidders stay in or drop out, and dropping out is permanent.
- Welfare and approximation factor: total value achieved by the auction compared with the best possible; a factor of c means the auction gets at least 1/c of the optimum in the worst case.
- Single-parameter, downward-closed feasibility: each bidder has one number (value) and the set of winners must satisfy a monotone constraint.
- Prior-free versus i.i.d. known distribution: whether the designer knows the distribution of values.
- Big-O and Omega notation: asymptotic upper and lower bounds on how the factor grows with n. · level: research-level

<details><summary>Original abstract</summary>

Clock auctions are a central object at the interface of algorithm design and mechanism design. They are attractive in practice because they are obviously strategyproof, credible, and privacy-preserving, but these properties come with an informational restriction: a clock auction learns about a bidder's value only by raising her price, and a bidder who rejects the price offered to her permanently drops out of the auction, so learning is destructive. We ask how much welfare this restriction costs in the canonical single-parameter setting with downward-closed feasibility constraints. The best previously known upper bound for clock auctions with $n$ bidders was $O(\log n)$, even if the values are drawn i.i.d. from a known distribution, but no super-constant lower bound was known even for randomized prior-free clock auctions. Whether a constant approximation is possible remained the main open question in this line of work. We settle this question by showing that the worst-case approximation factor for any clock auction is $\Omega\!\left(\frac{\log(n)}{\log\log(n)}\right)$, even in the known i.i.d.\ setting. In fact, this super-constant lower bound extends to any auction that is obviously strategyproof. We complement this result with a randomized prior-free clock auction that achieves a matching upper bound. Since plain strategyproofness can be achieved without any welfare loss in this setting, we thereby precisely characterize the welfare cost of making strategyproofness obvious in binary single-parameter allocation problems. We also prove tight bounds with respect to alternative parameterizations, yielding a constant approximation for the well-studied class of instances with disjoint maximal feasible sets. Finally, we prove that the approximation of any deterministic prior-free clock auction is $\Omega(\log n)$, matching the best known upper bound.

</details>

### [Would Firms Adopt LLM Pricing Agents? Algorithm-Choice Equilibria, Punishment Tests and Finite-Horizon Play](https://arxiv.org/abs/2612.15329)
*Martin Bichler, Philip Hierhager, Kassian K\"ock et al.* · `cs.GT` · arXiv:2612.15329v1 · relevance 0.05

- **In one sentence**: Game-theoretic analysis of whether firms would adopt LLM pricing agents in repeated Bertrand duopolies, how such agents respond to deviations, and how they behave near a finite end date.
- **In plain words**: Companies increasingly let software set their prices, and some of that software now runs on large language models (AI chatbots). This paper asks three questions: would competing firms choose such AI pricing agents, do the agents punish rivals who undercut them, and do they stop charging high prices when the market is about to end. The authors report that an AI reader of full price histories is a best reply to itself and becomes the unique equilibrium in their estimated game, that agents punish price cuts only when future profits matter enough (discount factor of at least 0.9), and that agents undercut the monopoly price one or two periods before a known end in 78 of 80 runs.
- **Why it matters**: The paper touches a live policy question about whether AI pricing tools could sustain high prices without explicit coordination, and it tests this with several kinds of game-theoretic checks rather than a single simulation. Its findings depend on specific model, prompt and data-format choices, so the broader implications are uncertain from the text alone.
- **Background needed**: - Bertrand duopoly: two sellers of an identical product who compete by setting prices.
- Nash equilibrium: a set of strategies where no firm gains by changing its choice alone.
- Best reply: the choice that does best given what rivals are doing.
- Monopoly markup and price elevation: how far prices sit above the competitive (marginal cost) level, scaled from 0 to 1 here.
- Discount factor: how much future profits count relative to today's; near 1 means the future matters a lot.
- Backward induction: reasoning from the last period backward; in a known finite game it predicts competitive prices at the end.
- Finite-horizon unraveling: cooperation breaking down near a known end date. · level: research-level

<details><summary>Original abstract</summary>

Large language model (LLM) agents are entering algorithmic pricing. We study specific LLM deployments, each defined by a model, an objective prompt and a market-history format, in repeated Bertrand duopolies with homogeneous goods, and ask three game-theoretic questions. First, would firms choose them? We estimate a game in which firms choose among twelve pricing algorithms, four deployments and eight tuned standard methods, and compute all its Nash equilibria. Replacing a standard method by Gemini reading period-by-period histories (GR) raises profit significantly only if the replaced method is a rule-based repricer. Yet GR is a best reply to itself, and mutual adoption is the unique equilibrium of the estimated game. Making GR available raises the equilibrium price elevation, the realized share of the monopoly markup, from 0.35-0.39 to 0.88; under resampling, GR is played in some equilibrium in every replicate, while uniqueness holds in 43%. Second, do the agents punish deviations? Forced price cuts from identical logged states reveal a one-period matching response that deters a cut only for discount factors of at least 0.9; agents reading summaries of the same data do not respond. Third, do they unravel? Given full market rules and an announced end, agents first undercut the monopoly price one or two periods before the end in 78 of 80 runs, at every tested horizon from 2 to 300, although backward induction prescribes marginal-cost pricing. Told that the rival is the same model, they hold the monopoly price through the last period in 57 of 60 runs; we show that, against a rival expected at the monopoly price, this is a best reply only under beliefs in which the rival's price depends on one's own, such as near-certain mirroring.

</details>

## Mathematical finance

### [Portfolio Risk Measurement and Optimization Based on Gaussian Mixture Models](https://arxiv.org/abs/2612.14586)
*Zhaolin Hu, Jing Li, Shushang Zhu et al.* · `q-fin.MF` · arXiv:2612.14586v1 · relevance 0.23

- **In one sentence**: The paper models asset returns as a Gaussian mixture, derives closed-form expressions for moments, CVaR and entropic risk, and uses them to turn stochastic portfolio problems into deterministic ones, linking Gaussian kernel density inputs to l2 regularization.
- **In plain words**: The paper looks at how to measure investment risk and choose portfolios when returns are uncertain. The authors describe the randomness of asset returns with a Gaussian mixture, which is a weighted blend of several bell-shaped distributions. They show that several standard risk measures can be written in closed form under this model, which lets the random problem be replaced by a simpler fixed one; they also run numerical tests.
- **Why it matters**: Replacing random portfolio problems with deterministic ones can make risk-based optimization easier to compute and analyze. The stated link between kernel density inputs and l2 regularization, and the connections to CVaR approximation and Bernstein approximation, place the work among known techniques in robust and chance-constrained optimization; the text does not show how well it performs against other methods beyond its own numerical experiments.
- **Background needed**: - Asset returns: the percentage gain or loss of an investment over a period, treated as random.
- Gaussian (normal) distribution: the familiar bell curve; a Gaussian mixture is a weighted sum of several such curves.
- Risk measures: CVaR (conditional value-at-risk) is the average loss in the worst tail of outcomes; entropic risk is an exponential-utility-based penalty for losses.
- Portfolio optimization: choosing asset weights to balance expected return against risk.
- l2 regularization: a penalty on the squared size of model parameters, commonly used to prevent overfitting.
- Chance-constrained programs: optimization problems requiring a constraint to hold with high probability; Bernstein approximation is a tractable way to handle them.
- Kernel density estimation: estimating a probability distribution from samples by placing smooth bumps (here Gaussian) on each data point. · level: research-level

<details><summary>Original abstract</summary>

In this paper, we propose a joint input modeling and computation approach in risk measurement and portfolio optimization. We propose to use the Gaussian mixture model (GMM) to learn the randomness of the asset returns. We show that under GMM, the moments, the conditional value-at-risk (CVaR) and the entropic risk measure (ERM) have analytical structures. Based on the structures, we study how to reduce the stochastic problems to deterministic ones for risk measurement and portfolio optimization. We build interesting connection between using Gaussian kernel density as input distribution and imposing $l_2$ regularization in portfolio optimization models. We also relate the results to the well known CVaR approximation and Bernstein approximation of chance constrained programs. We test our approach via a number of numerical experiments.

</details>

### [Correlated Risk in Agentic Liability](https://arxiv.org/abs/2612.13783)
*Shuo Li Liu* · `econ.TH` · arXiv:2612.13783v1 · relevance 0.05

- **In one sentence**: A theoretical model of joint pricing of insurance claims and producer compensation for a fixed portfolio under Knightian (unquantifiable) uncertainty, deriving how the affordable cost of enforceable evidence scales as tail risk narrows, with bounds on private production and procurement ceilings under CARA preferences.
- **In plain words**: The paper studies how an insurer might pay for solid evidence about claims when the chance of very large losses is uncertain and hard to pin down. Its main result is that, as the assessed tail of losses narrows, the affordable cost per unit of enforceable evidence falls at an inverse-logarithmic rate, and it gives a linear upper bound on private production along with an example that reaches that rate. The text also covers unequal expected losses, common-loss ambiguity, and a fee bound for enforceable delivery.
- **Why it matters**: The question of how much it is worth paying for verifiable evidence in liability settings is practically relevant to insurance and to AI-agent liability, but the text alone does not show how the results would be applied or tested. Its link to those areas is a plausible reading rather than something the abstract establishes.
- **Background needed**: - Knightian uncertainty: risk where probabilities themselves are not known precisely, as opposed to risk with known odds.
- Tail risk: the chance of rare, very large losses.
- Premium and producer compensation: the price an insurer charges and the pay given to the agent or producer who sells or delivers coverage.
- Enforceable evidence: documentation that can be legally verified and relied on in a dispute.
- CARA (constant absolute risk aversion): a standard utility function in economics describing how people weigh risk.
- Inverse-logarithmic rate: a cost that shrinks in proportion to 1 divided by the logarithm of a quantity, so it falls slowly.
- Upper bound and attainment: a limit on how large a quantity can be, and an example showing the limit can be reached. · level: research-level

<details><summary>Original abstract</summary>

Insurance finances evidence from premium savings. We price claims and producer compensation jointly for a fixed covered portfolio under Knightian uncertainty. As the assessed tail narrows, the affordable unit cost of enforceable evidence falls at an inverse-logarithmic rate. Nonnegative compensation and a uniform cost-reduction bound give a linear upper bound on private production; an example attains this rate. An expected-loss threshold extends the bound to unequal means. Common-loss ambiguity exhausts the evidence budget before filling the tail. Under CARA participation, the procurement ceiling has a positive interior maximum and tends to zero at high risk aversion. A finite comparison bounds the affordable fee for enforceable delivery.

</details>

## Financial markets

### [Actionable Signals in Prediction Markets: Evaluating Public and Private Information through Systematic Trading](https://arxiv.org/abs/2612.13723)
*Oriol Saguillo, Fabio Giacomelli, Lucianna Kiffer* · `q-fin.GN` · arXiv:2612.13723v1 · relevance 0.11

- **In one sentence**: An empirical study testing whether two trading signals derived from Polymarket trade histories (Risk Arbitrage and Information Asymmetry) reliably identify profitable opportunities across 26,964 markets from January 2024 to January 2026.
- **In plain words**: Prediction markets are online markets where people bet on real-world outcomes, and their prices act as public estimates of how likely each outcome is. This paper asks whether patterns in who trades what, and when, can tell an automated trading program where to make money. The authors found the two patterns behaved very differently: one lost money overall on false alarms, while the other earned large gross profits that were heavily concentrated in the 2024 U.S. presidential election.
- **Why it matters**: It offers a measured, data-based check on whether trading activity in prediction markets carries usable information, which matters for anyone building automated trading or judging how efficient these markets are. The text does not say how the findings generalize beyond Polymarket or this period.
- **Background needed**: - Prediction market: a market where shares pay out depending on whether an event happens, so the share price reads as a probability.
- Trading signal: an observable pattern (such as a large position or prices that have nearly settled) that a trader might act on.
- Risk Arbitrage here: buying outcomes that public information has effectively already decided, before prices fully reach the final value.
- Information Asymmetry here: large positions taken while prices still show real uncertainty, possibly reflecting private knowledge.
- Gross profit vs. net profit: gross is total winnings from good calls; net subtracts losses from wrong calls.
- False positive: a signal that appears to identify an opportunity but does not pay off.
- Concentration: a small number of accounts earn most of the profit. · level: intermediate

<details><summary>Original abstract</summary>

Prediction markets aggregate the private beliefs of many participants into publicly observable probability estimates. Beyond prices alone, the trading behavior they generate may reveal public and private signals that are actionable for automated trading agents. We study whether these observable market signals reliably identify profitable trading opportunities. Specifically, we evaluate two complementary classes of trading signals: Risk Arbitrage, which exploits periods where publicly available information has effectively determined an outcome before prices fully converge, and Information Asymmetry, which exploits large positions accumulated while market prices still reflect substantial uncertainty. Using the complete history of matched trades from Polymarket, spanning 26,964 markets between January 2024 and January 2026, we evaluate the reliability of these two classes of signals. We find that they exhibit markedly different levels of reliability. Risk Arbitrage identifies substantial opportunities around effective resolution but suffers significant losses from false positives, yielding a net loss of USD 23.4M despite USD 15.3M in gross profit. Information Asymmetry is considerably more concentrated, generating USD 139.3M in gross profit but only USD 7.8M net, with activity overwhelmingly driven by the 2024 U.S. presidential election. Across both regimes, profits concentrate among a small number of accounts, while position size reflects capital commitment more strongly than predictive skill.

</details>

### [Exploring the Performance of Lightweight LLMs for Portfolio Optimization](https://arxiv.org/abs/2612.13753)
*Deddy Jobson, Yuichi Takano* · `q-fin.PM` · arXiv:2612.13753v1 · relevance 0.07

- **In one sentence**: The paper benchmarks small language models (under 10B parameters, deployable on-premises) against classical and robust portfolio optimization methods, and uses prompt ablation sensitivity maps to probe how they make allocation decisions.
- **In plain words**: Investors often want to pick how to split money across stocks, but many powerful AI models run on outside company servers, which can be risky for sensitive financial data. This paper tests smaller AI language models that can run on a firm's own computers for this task. The authors report that these models did better than a standard textbook method on portfolios with few assets, and about as well as a strong modern method when there were more assets.
- **Why it matters**: It addresses a practical question for finance firms: whether models small enough to host privately can be useful for portfolio construction without sending data to third parties. The text does not show how robust these results are across markets or time periods, so the findings should be treated as preliminary. The authors also release their code, which lets others check the claims.
- **Background needed**: - Portfolio optimization: choosing how much to invest in each asset to balance expected return against risk.
- Markowitz mean-variance optimization: a classic 1950s method that balances average return against the variance (spread) of returns.
- Wasserstein Distributionally Robust Optimization (DRO): a modern method that plans for a range of possible return scenarios rather than one estimate, to guard against bad assumptions.
- Large language models (LLMs): AI systems trained on huge text collections; "small" versions here have fewer than 10 billion parameters (adjustable internal weights) and can run on modest hardware.
- On-prem deployment: running software on an organization's own servers rather than a cloud provider's.
- Prompt ablation sensitivity maps: a way of removing or altering parts of the input text to see which parts most influence the model's output. · level: intermediate

<details><summary>Original abstract</summary>

We investigate the performance of Small Language Models (SLMs) (lightweight LLMs with less than 10B parameters) on the task of portfolio optimization to assess their feasibility for financial tasks that require on-prem deployment of models to ensure the security of sensitive data. We explore a number of SLM providers and sizes to compare the relative performance within SLMs. We find that SLMs can outperform a number of standard methods like Markowitz mean-variance optimization for small-scale problems with few assets, while performing comparably to state-of-the-art methods like Wasserstein Distributionally Robust Optimization (DRO) for scenarios with larger number of assets. We deep dive into the SLM's decision making using prompt ablation sensitivity maps to explain how SLMs perform portfolio optimization. We release our codebase on GitHub to invite others to replicate and extend our work.

</details>

## Signal processing

### [Explainable Cross-Modal Foundation Model for ISAC Channel Estimation](https://arxiv.org/abs/2612.14490)
*Peihao Dong, Renbin Li, Shen Gao et al.* · `eess.SP` · arXiv:2612.14490v1 · relevance 0.13

- **In one sentence**: The paper proposes a cross-modal channel estimation foundation model (CM-CEFM) that fuses communication signals with raw radar echoes in an integrated sensing and communication system, uses Shapley values and gradient-based layer attribution for explainability, and derives a Cramér-Rao lower bound for sensing-aided channel estimation.
- **In plain words**: Future wireless networks may use the same hardware to both communicate and sense objects such as vehicles or people, and those objects can also reflect the communication signal. This paper builds a model, based on a large language model, that combines the communication signal with the raw radar echoes to estimate the wireless channel more accurately, without needing prior information about targets. The authors also use analysis tools to explain how much each input contributes and which parts of the model to fine-tune, and they check the model against a theoretical accuracy limit.
- **Why it matters**: Using sensing data to improve communication channel estimation is a plausible route to better integrated sensing and communication systems, and the explainability and theoretical bound aspects address common concerns about deploying large models in wireless hardware. The text reports simulation results only, so practical value on real systems is not yet shown.
- **Background needed**: - Integrated sensing and communication (ISAC): one system both transmits data and detects objects by reflections.
- Channel estimation: learning how a wireless signal is distorted on its path, needed to decode data.
- Radar echo: the reflected signal received back from objects.
- Foundation model / large language model (LLM): a large pretrained neural network adapted to new tasks; here, reused as a backbone.
- Fine-tuning: further training of selected layers on a specific task.
- Shapley value: a fairness-based score for how much each input contributes to an output.
- Cramér-Rao lower bound: a theoretical lower limit on the error any unbiased estimator can achieve. · level: research-level

<details><summary>Original abstract</summary>

In integrated sensing and communication systems, the information of targets that also act as scatterers can be utilized to improve the channel estimation accuracy. However, it is difficult to efficiently utilize the information due to the heterogeneity between communication and radar signals and the dependence on prior knowledge of overlapping information and target position information. In this article, a cross-modal channel estimation foundation model (CM-CEFM) is proposed to fuse the heterogeneous communication and radar signals. Via elaborating the preprocessing, embedding, and postprocessing modules, the large language model (LLM) module can be effectively incorporated into the backbone of CM-CEFM. Thus CM-CEFM can directly use the raw radar echo signal as the sensing modality input instead of relying on the prior information. The Shapley value is used to analyze the modality contributions of communication and radar sensing inputs, which helps disclose the enhancement mechanism of sensing-aided channel estimation. Then a gradient-based layer attribution method is developed to determine which layers of the LLM module are suitable to fine-tune, which provides the theoretical guidance for the sustainable design of CM-CEFM. With a tractable analytical approach, the Cramer-Rao lower bound of the sensing-aided channel estimation is derived to demonstrate whether the radar sensing information impacts the theoretical bound and to act as a reference bound to evaluate the performance of CM-CEFM. Simulation results visualize and validate the explainability of CM-CEFM, after which the effectiveness of CM-CEFM is verified in terms of the performance superiority, effects of the key modules and training strategy, and robustness to mismatched scenarios.

</details>

### [High-Dimensional Marginal Behavior of Multivariate Laplace Distributions: Application to Independent Vector Analysis](https://arxiv.org/abs/2612.13999)
*Weixin Wang, Trung Vu, Erdem Kumbasar et al.* · `eess.SP` · arXiv:2612.13999v1 · relevance 0.09

- **In one sentence**: The paper compares Type-I and Type-II multivariate Laplace distributions, showing that Type-II marginals become more Gaussian-like as dimension grows, and examines what this means for independent vector analysis.
- **In plain words**: The paper looks at two different mathematical ways of building a "multivariate Laplace" model, a shape used to describe spiky, heavy-tailed signals like speech or sensor data. It finds that one version keeps its Laplace shape for each individual channel no matter how many channels there are, while the other version drifts toward the familiar bell curve as the number of channels grows. The authors check this with theory and simulations, and then show that this drift can make it harder to separate mixed signals in a method called independent vector analysis.
- **Why it matters**: Choosing the wrong model of a multivariate distribution can quietly change how well source-separation algorithms work in high dimensions, which matters for applications that mix many signals. The text does not report application results beyond this simulation-based illustration, so its practical reach is best treated as suggestive rather than established.
- **Background needed**: - Marginal distribution: the distribution of a single component of a multivariate variable, ignoring the others.
- Laplace distribution: a sharply peaked, heavy-tailed shape, more spiky than a Gaussian (bell curve).
- Gaussian-like: behaving like a bell curve; less spiky and with lighter tails.
- Higher-order statistics (HOS): properties beyond mean and variance, such as skewness and tail heaviness, which capture non-Gaussian structure.
- Second-order statistics (SOS): mean and variance-type properties, including correlations between signals.
- Independent vector analysis (IVA): a technique that separates mixed multichannel signals by exploiting dependence within groups of sources while assuming independence between groups.
- Dimension: the number of channels or variables modeled together. · level: research-level

<details><summary>Original abstract</summary>

Multivariate Laplace distributions (MLDs) are widely used in statistical signal processing for modeling dependent, non-Gaussian, and heavy-tailed observations. Among their different multivariate constructions, the Type-II MLD is particularly attractive due to its simple exponential-form density, which facilitates modeling and algorithm development. However, different constructions all referred to as MLDs can exhibit fundamentally different statistical properties, particularly in high dimensions. In this work, we compare two commonly used constructions, referred to as Type-I and Type-II MLDs, with emphasis on their dimension-dependent marginal behavior. We show that the Type-I MLD retains Laplacian marginals independently of dimension, whereas the Type-II marginals become increasingly Gaussian-like and approach Gaussianity as the dimension increases. We theoretically characterize this behavior and validate it through numerical simulations. We further demonstrate its practical implications using independent vector analysis (IVA), where the decreasing higher-order statistical (HOS) information of Type-II sources can affect source identification, while sufficient second-order statistical (SOS) diversity can support separation. These results highlight the importance of distinguishing between MLD constructions when modeling and processing high-dimensional non-Gaussian signals.

</details>

## Audio and speech

### [A Systematic Study of Dysarthric Speech Recognition across Etiologies and Severity Levels](https://arxiv.org/abs/2612.13859)
*Elias Naske, Ling Sun, Ben Glidden et al.* · `eess.AS` · arXiv:2612.13859v1 · relevance 0.13

- **In one sentence**: A systematic benchmark of TDT and RNN-Transducer speech recognizers, adapted with LoRA or full fine-tuning and multi-task learning over etiology and severity, on the Speech Accessibility Project dataset, with error analysis across five dysarthria etiologies and severity levels.
- **In plain words**: Automatic speech recognition, the technology behind voice assistants and captioning, works well for typical speech but often fails for people whose speech is slurred or hard to understand because of neurological or motor conditions. This paper studies how well such systems can be adapted to that kind of speech, using recordings from people with ALS, cerebral palsy, Down syndrome, Parkinson's disease, and stroke. The best system reduced the word error rate from 22.78% to 15.54%, a relative improvement of about 31.8%.
- **Why it matters**: Speech recognition that fails for people with speech disorders limits the accessibility tools they most need, so measuring where and why errors happen is useful for future work. The paper's error analysis across conditions and severity levels, and its check on typical speech, are what make the findings informative beyond a single score; the text does not show how these systems perform in real-world use.
- **Background needed**: - Word error rate (WER): the share of words the system transcribes wrongly; lower is better.
- Dysarthria: weakened or poorly controlled speech caused by damage to the nerves or muscles used for talking.
- Etiology: the underlying cause of a condition (here, ALS, cerebral palsy, Down syndrome, Parkinson's, stroke).
- Transducer models (TDT, RNN-T): common neural network designs for converting audio into text word by word.
- Fine-tuning: further training a pre-built model on a new, specialized dataset. LoRA is a cheaper version that changes only a small set of added parameters.
- Multi-task learning: training one model on several related goals at once, here also predicting cause and severity labels.
- Disfluencies: stumbles, repetitions, and filler sounds in speech. · level: research-level

<details><summary>Original abstract</summary>

Automatic speech recognition (ASR) has achieved remarkable accuracy on typical speech. However, performance degrades substantially for speakers with motor speech disorders. This performance gap directly limits the assistive and downstream applications where ASR is needed most. In this work, we present a systematic study of ASR for dysarthric speech using the Speech Accessibility Project dataset, which contains speech from five etiologies: amyotrophic lateral sclerosis (ALS), cerebral palsy, Down syndrome, Parkinson's disease, and stroke. We evaluate two architectures, Token-and-Duration Transducers (TDT) and RNN-Transducers (RNNT), under both low-rank adaptation and full fine-tuning, augmented with multi-task learning over etiology and predicted severity labels to capture different populations alongside speech intelligibility and naturalness. Our best system achieves a word error rate (WER) of 15.54%, representing a 31.8% relative reduction from the 22.78% pre-trained baseline. Beyond benchmark performance, we conduct a detailed error analysis across disorder etiologies and severity levels, examining WER with and without disfluencies, frequent confusion pairs, insertion and deletion errors, as well as performance degradation on typical speech. These analyses provide diagnostic insight into how different approaches generalize across speaker populations, illuminating practical directions for future work on accessible ASR.

</details>

### [VoxNexus-ASR-v1: Compact On-Device Streaming Speech Recognition](https://arxiv.org/abs/2612.14803)
*Mingjie Chen, Hengyao Bao, Xiao Li et al.* · `cs.SD` · arXiv:2612.14803v1 · relevance 0.10

- **In one sentence**: Releases two sub-30M-parameter open-weight Zipformer transducer ASR models (Mandarin and English) that support both 0.96 s causal streaming and offline decoding, along with the Open VN bilingual benchmark and an on-device efficiency profile across six phones.
- **In plain words**: This paper is about speech-to-text software that runs directly on a phone instead of sending audio to a cloud service. The authors built two small models, one for Chinese Mandarin and one for English, and a benchmark that tests them on many kinds of speech, such as noisy, distant, accented, mixed-language, and child or senior speech. They report that the small models score better than several larger models on their test set and run faster than real time on the phones they tried.
- **Why it matters**: Small models that work offline could cut cloud costs and keep audio on the device, which matters for privacy and for places with poor connectivity. The reported gains are on the authors' own benchmark and a public leaderboard, so independent checks would be needed before drawing firm conclusions about real-world performance.
- **Background needed**: - ASR (automatic speech recognition): software that turns spoken audio into text.
- Streaming vs. offline: streaming transcribes as you speak with a short delay; offline waits for the full recording and can be more accurate.
- Transducer / Zipformer: a neural network architecture commonly used for streaming speech recognition.
- Parameters (e.g., 28M): the number of learned weights in a model; 28M means about 28 million, far smaller than the billions in large models.
- CER / WER: character or word error rate; lower is better.
- Real-time factor: processing speed relative to audio length; faster than real time means it processes audio quicker than it lasts.
- On-device / quantization: running on the phone itself, with weights stored at lower numerical precision (e.g., 8-bit) to save memory and compute. · level: intermediate

<details><summary>Original abstract</summary>

Automatic speech recognition (ASR) faces a dual divide in deployment and evaluation: cloud APIs incur recurring costs and require connectivity, server-scale models exceed mobile budgets, and mainstream benchmarks and compact models remain skewed toward clean read speech -- leaving noisy, far-field, accented, code-switched, and child/senior speech underserved. We show that sub-30M models can narrow this gap across diverse real-world domains while running faster than real time even on budget phones. We make three contributions: (1) we release VoxNexus-ASR-zh-28M-v1 and VoxNexus-ASR-en-24M-v1, open-weight Zipformer transducers supporting 0.96 s causal streaming and offline decoding from one set of weights; (2) we open-source Open VN, a unified Chinese Mandarin and English ASR benchmark (47 components, 1,246 h) scoring 115 streaming and offline configurations across on-device, server-scale, and cloud systems; and (3) we profile on-device efficiency across six phones down to a 2 GB, 32-bit entry device. On Open VN, our models reach 12.76% Chinese Mandarin CER and 13.09% English WER in 0.96 s streaming -- beating 154M X-ASR (0.96 s), 809M Whisper large-v3-turbo, and 4.4B X2Streaming-ASR (0.08 s) -- and 11.35% / 11.81% offline (also beating 980M Canary-1B-v2 on English), with the widest gains outside clean read speech. On the seven public Open ASR Leaderboard sets, VoxNexus-ASR-en-24M-v1 reaches 8.03% offline (9.00% streaming) WER, beating Whisper large-v3-turbo while rivaling Canary-1B-v2. Across all six phones, quantized exports run faster than real time on open-source runtimes, while the VoxNexus-proprietary engine reaches 7.5-185x real time with sub-second English first-word latency. Models (ONNX and 8-bit MNN): https://huggingface.co/collections/voxnexusai/voxnexus-asr Open VN benchmark: https://github.com/VoxNexusAI/voxnexus-asr-bench

</details>

## Control systems

### [Data-Driven Predictive Control for Autonomous Driving](https://arxiv.org/abs/2612.14706)
*Julius Beerwerth, Bassam Alrifaee* · `eess.SY` · arXiv:2612.14706v1 · relevance 0.14

- **In one sentence**: The paper applies data-driven predictive control (DPC), which uses recorded input-output trajectories instead of an explicit state-space model, with added practical design choices, to trajectory tracking on a scaled autonomous vehicle, and studies how dataset size affects tracking accuracy and computation time against a kinematic-bicycle-model MPC baseline.
- **In plain words**: This paper looks at a way of steering a vehicle using past recorded driving data rather than a detailed mathematical model of the car. The authors add several practical design tweaks to make the method numerically stable and accurate, then test it on a small-scale autonomous car that follows a path. They vary how much data is used and measure the trade-off: more data tends to predict better but makes the computation heavier.
- **Why it matters**: Driving conditions change (grip, load, weather), and hand-built models can be hard to keep accurate, so controllers that learn directly from data are of interest for autonomous vehicles. The text does not report the size of the tracking or timing differences, so its practical strength against the model-based baseline cannot be judged from this summary alone.
- **Background needed**: - Predictive control (MPC): at each moment, the controller plans several steps ahead by solving an optimisation problem, then applies only the first step and repeats.
- State-space model: a set of equations describing how a system's internal state evolves over time under its inputs.
- Kinematic bicycle model: a simple geometric model of a car treating the two axles as single wheels; it is the known-model baseline here.
- Input-output trajectories: recorded sequences of what the controller commanded and how the system responded.
- Trajectory tracking: making the vehicle follow a specified path over time.
- Numerical robustness: how well a computation stays reliable despite rounding errors and noise. · level: research-level

<details><summary>Original abstract</summary>

Data-driven predictive control (DPC) optimises a system's behaviour directly from measured input--output trajectories without relying on an explicit state-space model. This property is attractive for autonomous driving, where accurate models can be difficult to obtain across operating conditions. In practice, however, more data improves prediction quality at the cost of a larger optimisation problem, creating a tension between tracking accuracy and real-time feasibility. We complement the standard DPC formulation with a set of practical design choices that substantially affect numerical robustness and closed-loop performance in practice. We apply DPC to trajectory tracking on a scaled autonomous vehicle and investigate the trade-off between dataset size, tracking accuracy, and computational effort by varying the number of trajectories through random sampling. A model-based MPC controller using a known kinematic bicycle model serves as a baseline, providing context for the achievable tracking accuracy and computation time.

</details>

### [Decision-Sufficient History Attention for Model Predictive Control](https://arxiv.org/abs/2612.14461)
*Wenqi Cai, Muhammad Bakr Abdelghany, Kai Wang et al.* · `eess.SY` · arXiv:2612.14461v1 · relevance 0.14

- **In one sentence**: The paper proposes a selective-retrieval scheme for model predictive control that chooses which past data factors to reload, with a deterministic certificate bounding how much the control decision could change if omitted history were restored.
- **In plain words**: Controllers that steer machines in real time have limited computing time, so they cannot use all of their past data. This paper describes a way to pick the small subset of older data that actually matters for the current control action, and to check with a formal test whether the omitted data could have changed that action. In a simple convex benchmark the guarantees hold as stated, and in a nonlinear vessel simulation the method nearly matches the closed-loop cost of using all history while retrieving substantially fewer factors and cutting computation time.
- **Why it matters**: Keeping real-time controllers fast while still using relevant past information is a practical constraint in engineering systems. The attention-style ranking and the certify-then-expand fallback could connect to other settings where only a subset of stored data must be loaded for a decision, though the text does not address those applications.
- **Background needed**: - Model predictive control (MPC): at each time step, the controller solves an optimization over a short future horizon and applies only the first input.
- Active set: the set of constraints that are tight at the solution; preserving it means the same constraints govern the decision.
- Sensitivity: how much the optimal decision moves when an input or parameter changes slightly.
- Attention (query, key, value): a mechanism from machine learning that scores stored items against a request and retrieves the most relevant ones.
- Omission certificate: a check that guarantees a reduced-data decision stays close to the full-data decision.
- Closed-loop cost: the total performance cost accumulated while the controller runs in feedback with the plant. · level: research-level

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
| Computational and systems biology | 130 | 127 | 2 |
| Neuroscience | 119 | 115 | 2 |
| Genetics and genomics | 52 | 49 | 2 |
| Cell and molecular biology | 65 | 61 | 2 |
| Immunology and microbiology | 97 | 93 | 2 |
| Cancer biology | 28 | 23 | 2 |
| Ecology and evolution | 51 | 47 | 2 |
| Plant biology | 20 | 17 | 2 |
| Bioengineering and synthetic biology | 28 | 25 | 2 |
| Mathematical biology (arXiv) | 9 | 9 | 2 |
| Epidemiology | 23 | 18 | 2 |
| Infectious diseases | 12 | 8 | 2 |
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
