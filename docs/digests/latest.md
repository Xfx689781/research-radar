# Research digest · 2026-12-22
<!-- {% raw %} -->

New papers posted from about 2026-12-21 to 2026-12-22 (UTC).

> Papers are picked by how closely their wording matches each topic's description (the "relevance" score), not by quality. Summaries are written by AI from the abstract only; open the paper before relying on them.

## Highlights

- **[Sparsity-Promoting Redistributive Battery Cell Balancing via Model Predictive Control](https://arxiv.org/abs/2612.30072)** (Control systems): Battery packs are made of many cells whose charge levels drift apart, and balancing circuits move charge between cells to even them out. This paper designs a controller that plans these transfers so that fewer transfer links are switched on at once, while still bringing the cells into balance. The authors prove the method reaches exact balance in finite time in the basic case, and describe a relaxed version that trades a small allowed leftover imbalance for more flexibility.
- **[The Rise in Depression During Medical Internship is Not Explained by Fatigue and is Closely Linked to Anxiety](https://www.medrxiv.org/content/10.64898/2026.12.19.26370977v1)** (Psychiatry and neurology): Starting residency is a demanding first year of hospital training for newly graduated doctors, and many of them develop depression. This study followed large groups of interns through their first year using repeated questionnaires. It found that the share screening positive for depression rose from about 4.8% before internship to about 18% at month 3 and about 20% at month 6, then leveled off. The rise stayed about the same even when questions about tiredness and sleep were removed, and interns who screened positive for anxiety at month 3 were more likely to screen positive for depression later in the year.
- **[Method of semi-discretization for solving fractional differential equation with deviated argument](https://arxiv.org/abs/2612.30085)** (Partial differential equations): This paper studies a type of equation that describes how a system changes over time, where the rate of change depends on memory of the past (a "fractional" derivative) and on a value taken at a shifted time point (a "deviated argument"). The authors use a method that first approximates the problem by discretizing it in time only, and they show that such an equation has one and only one well-behaved solution. They also give an example to illustrate that the results apply.

## Probability

### [Parameter estimation for multi-species interacting diffusions](https://arxiv.org/abs/2612.30677)
*Louis Sharrock, Nikolas Kantas, Grigorios A. Pavliotis* · `stat.ME` · arXiv:2612.30677v1 · relevance 0.14

- **In one sentence**: The paper develops a continuous-time stochastic-gradient estimator for unknown parameters of multi-species interacting diffusions observed through a small number of particles, with uniform-in-time propagation-of-chaos bounds, almost sure convergence to constrained stationary points, and asymptotic normality under extra assumptions.
- **In plain words**: The paper studies how to learn the unknown settings of a system made of several interacting groups of randomly moving particles, using only a handful of observed particle paths. The authors build an online estimator that runs alongside the data and compares it with two auxiliary simulated particle systems. They show that, even though the estimate does not exactly hit the true values for a finite population, its error can be controlled, and they prove convergence and a normal-distribution form for the averaged estimate under additional assumptions.
- **Why it matters**: Estimating parameters from only a few observed particles in large interacting systems is a practical problem in neuroscience and swarm or ecological modelling, and the paper tests its method on a neuron firing-rate model and a predator-prey swarm. The mathematical results are technical, and the text does not indicate how the approach compares with other estimation methods in applied use.
- **Background needed**: - Diffusion: a random process describing a particle that jitters continuously over time, like a pollen grain in water.
- Interacting particles: each particle's motion depends on the others, often through their average (mean-field) behaviour.
- Mean-field limit: the idealised behaviour as the number of particles grows very large.
- Propagation of chaos: the property that, in large systems, any few particles behave almost independently, each following the averaged dynamics.
- Stochastic gradient: an iterative method that nudges an estimate downhill on an objective using noisy slope information, here run in continuous time.
- Stationary point: a parameter value where the slope of the objective is zero, so the method has no reason to move further.
- Asymptotic normality: over long observation times, the estimation error follows a bell-shaped (Gaussian) distribution. · level: research-level

<details><summary>Original abstract</summary>

We study online parameter estimation for multi-species systems of interacting diffusions based on continuous observation of a small number of particles. We start by formulating the problem as the recursive minimisation of a suitably chosen mean-field objective, which is minimised at the true parameter. We then target this objective using a continuous-time stochastic-gradient scheme, which combines the observed trajectories with two independently driven systems of virtual particles. For finite populations, this estimator targets a finite-population analogue of the mean-field objective and generally does not converge to the true parameter. Nonetheless, based on novel uniform-in-time propagation-of-chaos results for the virtual particle systems and their first two parameter derivatives, we show that the distance between the finite-population minimiser and the true parameter can be systematically controlled. We then prove almost sure convergence to the set of constrained stationary points of the finite-population objective and, under additional assumptions, asymptotic normality of the time-averaged estimate, with a covariance which can be consistently estimated using trajectories. Finally, we study which parameters can be identified from observations of only certain species. Our methodology is illustrated in several numerical examples, including a firing-rate model of excitatory and inhibitory neurons and a predator-prey swarm.

</details>

### [On the number and sizes of coalescence classes in finite Markov chains](https://arxiv.org/abs/2612.29619)
*Paul Luongo* · `math.PR` · arXiv:2612.29619v1 · relevance 0.14

- **In one sentence**: The paper studies how many eventual coalescence classes (groups of states that end up merged into one under a shared random update map) a finite Markov chain can produce, answering two open problems of Grimmett and Holmes and characterizing the possible class-size profiles.
- **In plain words**: The paper asks how a set of simulated walkers, each following the same random rules but driven by one shared source of randomness, end up merging into groups. It shows that some group-size patterns are possible for a six-state example and gives a general rule for which patterns can occur. It also uses a classical fact about equal stationary mass to say that almost every strictly positive transition matrix allows only one final group.
- **Why it matters**: The work settles two open questions posed in a 2026 monograph on coalescence in Markov chains, so it matters mainly to specialists in that area. Its link to wider uses (such as perfect sampling or coupling-based simulation) is not stated in the text, so I cannot say more.
- **Background needed**: - Markov chain: a process that moves between a finite set of states, where the next state depends only on the current one, according to a transition matrix.
- Stationary distribution: the long-run fraction of time spent in each state.
- Coupling: running several copies of a chain on the same randomness so that they are linked.
- Grand coupling: one shared random map used at every step for all starting states; the "eventual classes" are the groups of starting states that have merged by the end.
- Coalescence: copies that meet and stay together after they merge.
- Strictly positive matrix: every transition has nonzero probability.
- Cardinality profile: the list of group sizes, e.g. (2,4) means two groups of sizes 2 and 4.
- Lebesgue-almost every: all matrices except a set of zero volume in the space of matrices. · level: research-level

<details><summary>Original abstract</summary>

We construct an i.i.d. random map grand coupling of a strictly positive six-state transition matrix with identical rows for which the eventual coalescence classes have cardinalities $(2,4)$ or $(3,3)$, each with probability $1/2$, yielding a negative answer to Open Problem 3.11 of Grimmett and Holmes, Coalescence in Markov Chains (2026). More generally, two distinct cardinality profiles of $r$ classes on $n$ states can occur with positive probability under a single grand coupling of an irreducible chain if and only if they have the same number of entries equal to one. It follows that the least number of states on which an irreducible chain admits $r\geq2$ eventual classes of varying sizes is $r+4$. Using the classical equal stationary mass theorem, we also show that Lebesgue-almost every strictly positive transition matrix admits only couplings with one eventual class, thereby answering Open Problem 3.8 affirmatively. A strictly positive transition matrix with identical rows admits a coupling with precisely $r$ eventual classes if and only if its state space admits a partition into $r$ sets of equal stationary mass. Finally, every law of the eventual coalescence partition attainable for an irreducible chain with stationary distribution $\pi$ can be realized by a grand coupling in which every row of the transition matrix equals $\pi$ and the eventual classes are the fibers of the first map.

</details>

## Differential geometry

### [Scalar curvature rigidity for compact symmetric spaces](https://arxiv.org/abs/2612.31341)
*Simone Cecchini, Samuel Lockman, Thomas Tony et al.* · `math.DG` · arXiv:2612.31341v1 · relevance 0.18

- **In one sentence**: The paper proves that compact Riemannian symmetric spaces are area-extremal for scalar curvature, and area-rigid in dimensions three and up when their Ricci curvature is positive.
- **In plain words**: The paper studies a family of smooth, curved shapes called compact symmetric spaces, which are highly regular geometric objects. It asks how much surface area such a shape must have, given a lower bound on how strongly it curves overall, and whether the regular shape is the only one that achieves that minimum. The authors show that these spaces are extremal in this sense, and that in dimensions three and higher, with positive Ricci curvature, they are also rigid, meaning no other shape does as well.
- **Why it matters**: Results of this type connect geometry to the question of which curved spaces are forced to be exactly the standard model, a theme that runs through scalar curvature research. The text alone does not show how far the methods extend beyond these spaces, so the wider significance is unclear from this summary.
- **Background needed**: - Riemannian manifold: a smooth space in which distances and angles are measured locally, like a curved surface generalized to any dimension.
- Scalar curvature: a single number at each point summarizing how the space bends locally.
- Ricci curvature: a more detailed curvature measure; "positive" means curvature is bent in a consistent way in every direction.
- Symmetric space: a space that looks the same around every point, such as a sphere or projective space, with a high degree of built-in symmetry.
- Area-extremal / area-rigid: a shape is area-extremal if it has the least possible area under a curvature constraint; it is area-rigid if it is the only shape achieving that minimum (up to the usual equivalences).
- Compact: closed and bounded, with no edges or ends. · level: research-level

<details><summary>Original abstract</summary>

We prove that compact Riemannian symmetric spaces are area-extremal for scalar curvature and, in dimensions at least three, area-rigid if their Ricci curvature is positive.

</details>

### [Complete minimal hypersurfaces with constant scalar curvature in $H^4(-1)$](https://arxiv.org/abs/2612.30282)
*Qing-Ming Cheng, Fengjiang Li, Guoxin Wei* · `math.DG` · arXiv:2612.30282v1 · relevance 0.15

- **In one sentence**: The paper classifies complete minimal 3-dimensional hypersurfaces with constant scalar curvature in the 4-dimensional hyperbolic space H^4(-1), showing each one is totally the hyperbolic 3-space H^3(-1) itself.
- **In plain words**: The paper studies smooth, boundaryless three-dimensional surfaces sitting inside a four-dimensional curved space of constant negative curvature, chosen so that they are "minimal" (locally area-minimizing in a bending sense) and have constant scalar curvature (a measure of how much the surface bends overall that does not change from point to point). The authors prove that any such surface is isometric to the three-dimensional hyperbolic space, so the only examples are the trivial ones of that type. This gives a complete list of such surfaces.
- **Why it matters**: Classification results like this settle a question completely rather than giving partial examples, which is useful for the geometry of minimal submanifolds. The text does not say how the result connects to wider problems, so its broader significance is unclear from this abstract alone.
- **Background needed**: - Hyperbolic space H^n(-1): a space of constant negative curvature, the standard model of non-Euclidean geometry.
- Hypersurface: a surface one dimension lower than the space it lives in (here a 3-dimensional surface inside a 4-dimensional space).
- Minimal hypersurface: one whose mean curvature is zero, meaning it is a critical point of area, like a soap film with no pressure difference.
- Scalar curvature: a single number summarizing the bending of the surface at each point; constant means it is the same everywhere.
- Complete: the surface has no missing edges or points that can be reached in finite distance.
- Isometric: the two spaces are identical as measured geometries, distances included. · level: research-level

<details><summary>Original abstract</summary>

Let $X:M^3\to H^4(-1)$ be a 3-dimensional complete minimal hypersurface with constant scalar curvature n $H^4(-1)$. In this paper, we prove that $X:M^3\to H^4(-1)$ is isometric to the hyperbolic space $H^3(-1)$, which gives a complete classification of complete minimal hypersurfaces with constant scalar curvature in $H^4(-1)$.

</details>

## Partial differential equations

### [Method of semi-discretization for solving fractional differential equation with deviated argument](https://arxiv.org/abs/2612.30085)
*Rajib Haloi, Monuj Gogoi* · `math.AP` · arXiv:2612.30085v1 · relevance 0.16

- **In one sentence**: Proves existence and uniqueness of a strong solution to an initial value problem for a fractional differential equation with a deviated (shifted) argument in a Banach space with a uniformly convex dual, using a semi-discretization method.
- **In plain words**: This paper studies a type of equation that describes how a system changes over time, where the rate of change depends on memory of the past (a "fractional" derivative) and on a value taken at a shifted time point (a "deviated argument"). The authors use a method that first approximates the problem by discretizing it in time only, and they show that such an equation has one and only one well-behaved solution. They also give an example to illustrate that the results apply.
- **Why it matters**: The abstract reports a theoretical existence and uniqueness result, with one example; it does not report numerical performance or applications. Such results give a mathematical basis for models with memory and time delays, but the abstract alone does not show any specific application link.
- **Background needed**: - Differential equation: a rule relating a quantity to its rate of change over time.
- Fractional derivative: a generalized derivative that carries memory of the entire past, not just the recent past.
- Deviated (delayed or advanced) argument: the equation uses the state at a shifted time, such as t minus a fixed amount.
- Banach space: a complete space of functions or vectors where size (norm) is defined; used to set the problem in a general setting.
- Uniformly convex dual: a geometric condition on the space's dual space that helps guarantee good solution behavior.
- Semi-discretization: approximating only the time variable with a grid while keeping the space variable continuous.
- Strong solution: a solution that satisfies the equation in a fairly regular sense, not just in a weak or averaged sense.
- Existence and uniqueness: showing a solution exists and that only one solution exists. · level: research-level

<details><summary>Original abstract</summary>

In this manuscript, we study an initial value problem for a fractional differential equation with deviating argument in a Banach space equipped with a uniformly convex dual. Using semi-discretization method, we prove the existence and uniqueness of a strong solution to the problem. An example is provided to demonstrate the applicability of the theoretical results.

</details>

### [Classification of pure multi-bubble solutions for the radial energy critical wave equation in dimensions four and five](https://arxiv.org/abs/2612.29592)
*Chencheng Zhang* · `math.AP` · arXiv:2612.29592v1 · relevance 0.12

- **In one sentence**: The paper proves that no pure K-bubble radial solutions (K ≥ 2) exist for the focusing energy-critical wave equation in dimensions four and five, so the only such solutions are the one-bubble W and the two special solutions W±, up to scaling, time translation and sign change.
- **In plain words**: The paper studies a wave equation, a rule describing how a vibrating field spreads and focuses over time, in the special "energy-critical" setting. Some solutions look like one or more separate "bubbles" that shrink or grow in size and then settle into a standard shape. The authors show that in four and five space dimensions, apart from the known single-bubble solutions and two special ones, no solutions made of several bubbles can exist.
- **Why it matters**: This completes a classification in dimensions four and five and, together with earlier results in dimensions three and six, the authors say it singles out dimension six as the critical dimension where radial pure multi-bubble solutions with at least two bubbles can exist. The text does not say how far this extends to other settings.
- **Background needed**: - Wave equation: a PDE describing waves in space and time; "focusing" means the nonlinearity tends to concentrate energy.
- Energy-critical: the scaling of the equation matches the energy norm exactly, which makes bubble solutions possible.
- Bubble: a solution that concentrates into a small, rescaled copy of a standard profile W as time goes on.
- Pure multi-bubble: a solution made of K such bubbles with no radiation (dispersive) part.
- Radial: the solution depends only on distance from the origin.
- Modulation analysis: a technique that tracks scaling and position parameters of the solution over time to control the error terms.
- Stable/unstable components: parts of the solution that decay or grow away from the bubble profile. · level: research-level

<details><summary>Original abstract</summary>

We consider the focusing energy critical wave equation in dimensions $N=4,5$ for radial initial data. We prove the nonexistence of pure $K$-bubble solutions for any $K\geq 2$ and any choice of signs. Combined with the classification of pure one-bubble solutions, this implies that, up to scaling, time translation and change of sign, the only nonzero radial pure multi-bubble solutions in the forward time direction are $\vec W$ and the two special solutions $\vec W^\pm$. In view of the known results in dimension three and dimension six, this identifies $N=6$ as the critical dimension for the existence of radial pure multi-bubble solutions with at least two bubbles. Our proof relies on the modulation analysis developed by Jendrej and Lawrie . One of the key new ingredient of our proof is the introduction of an additional modulation parameter to control the stable component for the $K$th bubble, using the stable manifold constructed by Jendrej. In dimension four, we bound the total length of successive time intervals by an induction argument involving weighted interaction and spectral terms. In dimension five, we use a weighted sum of modulation parameters and refined estimate for the unstable component of the $K$th bubble to improve the time integral estimates.

</details>

## Harmonic analysis

### [Weak Banach Mazur Distance estimates of finite dimensional Banach spaces](https://arxiv.org/abs/2612.29729)
*Emmanouil Stavrakakis* · `math.FA` · arXiv:2612.29729v1 · relevance 0.14

- **In one sentence**: The paper improves the known upper bound on the "weak" Banach–Mazur distance between any two n-dimensional Banach spaces from O(n^{13/14}) to O(n^{5/6}) (up to log factors), and sharpens a trichotomy theorem on embeddings of ℓ∞^m and ℓ2^m into a space X and its dual X*.
- **In plain words**: The paper is about how different two finite-dimensional normed spaces (shapes of unit balls in n dimensions) can be from one another, measured by a distance-like number called the Banach–Mazur distance. The "weak" version, used here, is a relaxed way of comparing them. The author shows that any two spaces of dimension n are within a weak distance of roughly n^{5/6} (ignoring logarithmic factors), a better bound than the earlier n^{13/14} due to Rudelson.
- **Why it matters**: Upper bounds on how far apart all n-dimensional spaces can be are a central quantitative question in local Banach space theory, so a improved exponent is a concrete technical step forward. The text does not say what further consequences it has, so its wider significance is uncertain.
- **Background needed**: - Banach space: a complete normed vector space; in finite dimension n it is essentially a convex, symmetric "unit ball" in R^n.
- Banach–Mazur distance: a number measuring how far two n-dimensional spaces are from being linearly isomorphic; it is always at least 1 and at most n in the classical case.
- "Weak" Banach–Mazur distance: a variant of this distance, defined in the source paper's framework, that is smaller in general than the classical one.
- Dual space X*: the space of all linear functionals on X, with its own norm.
- ℓ∞^m and ℓ2^m: the m-dimensional spaces with the maximum norm and the Euclidean norm, respectively.
- Embedding: placing one space inside another, preserving the norm up to a constant factor.
- Big-O notation with "up to logarithmic factors": the bound holds ignoring slowly growing log terms. · level: research-level

<details><summary>Original abstract</summary>

In this note, we prove that all Banach spaces $X,Y$ of dimension $n$ have weak Banach Mazur distance at most $O(n^{5/6})$ up to logarithmic factors. This result improves the previous best known bound, which was of order $O(n^{13/14})$ up to logarithmic factors, due to M.Rudelson. We also prove a trichotomy theorem on embeddings of the classical spaces $\ell _{\infty}^m$ and $\ell _2^m$ into $X$ and its dual space $X^*$, for any Banach space $X$ of dimension $n$, which improves a previous theorem of the same flavour.

</details>

### [Exact Constants in the Weighted Bohnenblust--Hille Inequality](https://arxiv.org/abs/2612.29793)
*Daniel N\'u\~nez-Alarc\'on, Daniel M. Pellegrino, Eduardo V. Teixeira* · `math.FA` · arXiv:2612.29793v1 · relevance 0.12

- **In one sentence**: The paper determines the sharp (optimal) constant in the weighted polynomial Bohnenblust–Hille inequality of Carando, Defant and Sevilla-Peris for degrees m ≥ 20, identifies the extremizers, extends to asymptotic constants for other weights, and refines Kulikov's coefficient inequality for homogeneous polynomials.
- **In plain words**: The paper studies a known inequality that bounds how large a polynomial's coefficients can be relative to the polynomial's overall size, in a setting with many variables. It pins down the best possible constant in that bound for polynomials of degree at least 20, and says the only cases where the bound is tight are scalar multiples of simple single-variable powers. The authors also prove a sharpened version of a related coefficient inequality by Kulikov, which they use in the degree-20 case.
- **Why it matters**: Sharp constants show exactly how much room an inequality leaves, and identifying extremizers tells you which objects make it tight. The text does not say what wider applications this has, so its connections beyond the stated inequalities are unclear from this text alone.
- **Background needed**: - Polynomials in several complex variables, and homogeneous polynomials (all terms have the same total degree).
- Coefficients: the numbers multiplying each monomial term.
- Bohnenblust–Hille inequality: a classical bound relating a polynomial's coefficients to its sup-norm on the unit polydisk; "weighted" versions change the weights in that bound.
- Sharp constant: the smallest (or best) constant that still makes the inequality true; an extremizer is an object where equality holds.
- Asymptotic/"for large m": results that hold only once the degree is big enough. · level: research-level

<details><summary>Original abstract</summary>

We settle the sharp-constant problem for the weighted polynomial Bohnenblust--Hille inequality of Carando, Defant and Sevilla-Peris in degrees $m\ge20$. The best constant is $(m+1)^{-1/2}$, and the nonzero extremizers are precisely the scalar multiples of coordinate powers. We also prove that, for every fixed $\beta>0$, the optimal constant in the analogous inequality is $(m+1)^{-\beta}$ for all sufficiently large $m$. Of independent interest is a refinement of Kulikov's coefficient inequality [Geom. Funct. Anal. \textbf{32} (2022), 938--949] for homogeneous polynomials, with a coefficient weight depending explicitly on the number of unit exponents. The refinement is used in the proof in degree $20$.

</details>

## Complex analysis

### [Semigroup reparametrizations of a class of weighted integral operators](https://arxiv.org/abs/2612.29689)
*Epameinondas A. Diamantopoulos* · `math.FA` · arXiv:2612.29689v1 · relevance 0.08

- **In one sentence**: The paper studies integral operators (Cesàro, its adjoint, and the reduced and full Hilbert matrix operators) written as averages of Möbius-map weighted composition operators, asks when those maps can be reparametrized as a semigroup, and classifies the operators with this property on bounded holomorphic functions.
- **In plain words**: The paper looks at a family of operators that act on functions of a complex variable, such as the Cesàro operator and the Hilbert matrix operator. Each one can be built by averaging simpler transformations that move points around using Möbius maps (fractional linear maps of the complex plane). The authors determine exactly when these transformations can be rearranged into a semigroup, a family indexed so that combining two of them gives another member of the family. They find that three of the four named operators allow this and the Hilbert matrix operator does not, and they list all operators on bounded holomorphic functions with this property.
- **Why it matters**: The work gives a precise criterion, a common-factor condition on the numerator and denominator of the inducing map, that separates which operators admit a semigroup structure and which do not. It is a classification result within operator theory on spaces of analytic functions; the text does not say what wider applications it may have.
- **Background needed**: - Holomorphic function: a function of a complex variable that is differentiable in the complex sense; bounded ones stay within a fixed size.
- Integral operator: a rule that turns a function into a new function by averaging it against a kernel.
- Möbius map: a fractional linear map z ↦ (az+b)/(cz+d) of the complex plane.
- Weighted composition operator: first move the input function by a map, then multiply by a weight function.
- Semigroup: a family of maps closed under composition and including the identity, here a one-parameter family of such operators.
- Cesàro operator and Hilbert matrix: classical averaging operators whose adjoints (dual operators) and reduced versions are also studied. · level: research-level

<details><summary>Original abstract</summary>

We study a class of integral operators that includes the Ces\`aro operator, its adjoint, the reduced Hilbert matrix operator and the Hilbert matrix operator. The operators that we consider can be represented as averages of weighted composition operators induced by M\"obius maps. We show that these maps can be reparametrized as a semigroup if and only if their family contains the identity; for the weighted composition operators, up to constant factors, the numerator and denominator of the inducing map in this representation must in addition have no nonconstant common factor. So the Hilbert matrix operator admits no such reparametrization, whereas the other three operators do. We classify all operators with this property on the space of bounded holomorphic functions, and we write each of them as an average, with an explicit density, of a group of weighted composition operators. Three families arise: averages over the real line of the group of the reduced Hilbert matrix operator; resolvents, up to constant factors, of explicit weighted composition semigroups, among them the Ces\`aro operator; and averages over affine maps, among them the adjoint of the Ces\`aro operator.

</details>

### [The First Homology Groupoid](https://arxiv.org/abs/2612.30537)
*Nikita Nikolaev* · `math.AT` · arXiv:2612.30537v1 · relevance 0.08

- **In one sentence**: The paper constructs a first homology groupoid of a topological space, showing its isotropy groups are the first homology group and, for path-connected spaces, it is the abelianised fundamental groupoid, with Lie groupoid structure and a classification of differentiable additive functions for manifolds.
- **In plain words**: The paper builds a mathematical object that packages the loops in a space, and their differences, into one structure, using only the abelian (order-independent) part of how loops combine. For connected spaces this matches a known object, and for smooth or complex manifolds it becomes a well-behaved geometric structure. The authors then describe exactly which "additive" measurements on paths come from integrating a closed one-form, plus a leftover part that vanishes on all paths.
- **Why it matters**: The text gives only the abstract, so its wider importance is hard to judge from here. It may matter to researchers in topology, differential geometry and complex analysis who study how loops and integrals on a space relate, including the Stein-space and holomorphic results.
- **Background needed**: - Topological space: a set with a notion of nearness, without distances.
- Fundamental groupoid: the structure of paths between points, considered up to continuous deformation.
- Homology group (first): a measure of the independent loops in a space, ignoring the order in which they are traversed.
- Groupoid: like a group, but composition is only defined for some pairs of arrows; isotropy group means the arrows from a point back to itself.
- Lie groupoid: a groupoid that is also a smooth geometric space.
- Closed one-form: a differential expression whose integral around every loop is zero locally; it is the smooth analogue of a conservation rule.
- Stein space: a type of complex space with nice analytic properties, often used in complex geometry.
- Universal abelian cover: a covering space that unwraps loops as far as possible while keeping them commutative. · level: research-level

<details><summary>Original abstract</summary>

We construct and study the first homology groupoid of a topological space. Its isotropy group at every point is canonically the first homology group of the entire space. For path-connected spaces, the first homology groupoid is canonically the abelianisation of the fundamental groupoid. For locally path-connected Hausdorff spaces, we give a necessary and sufficient condition for the existence of a natural covering topology on this groupoid. With this topology, the source fibre at every point is a disjoint union of copies of the universal abelian cover of the corresponding connected component. For differentiable manifolds in the $\mathrm{C}^\infty$, real analytic, or holomorphic category, the first homology groupoid is a Hausdorff Lie groupoid in the same category. We classify all differentiable additive functions on this groupoid. Every such function admits a unique decomposition into the integral of a closed one-form and a locally constant additive function which vanishes on all path classes. In particular, on a connected manifold, every differentiable additive function arises by integration of a unique closed one-form. We also extend the construction to $\mathrm{C}^k$-manifolds and reduced complex analytic spaces. We prove that the first homology groupoid of a reduced Stein space is itself Stein. For Stein manifolds, we determine precisely when two arrows can be distinguished by integration of closed holomorphic one-forms.

</details>

## Operator algebras and spectral theory

### [Canonical $K$-theory comparisons for twisted $L^p$ groupoid algebras](https://arxiv.org/abs/2612.30796)
*Yeong Chyuan Chung* · `math.OA` · arXiv:2612.30796v1 · relevance 0.11

- **In one sentence**: For locally trivial circle-twisted étale groupoids that are amenable or admit a suitable negative-type function, the canonical maps from the I-norm twisted convolution algebra to its full and reduced L^p operator algebras are shown to be K-theory isomorphisms for all p in [1, ∞], with log-convexity and continuity of the norm profiles in 1/p established in general.
- **In plain words**: This paper is about a family of mathematical objects called groupoid algebras, which are built from symmetry-like structures and then turned into collections of operators (maps acting on spaces) using a parameter p. The authors ask whether the natural ways of completing these algebras give the same answer when measured by a standard topological invariant, called K-theory, for every choice of p. Under the stated assumptions they show that they do, and they also prove general smoothness-type properties of the norms as p varies.
- **Why it matters**: The result says that a key invariant does not depend on which operator completion is used, which matters for applications to group and coarse geometry such as Haagerup groups and Roe algebras. The text does not indicate how far these consequences extend beyond the listed applications, so the wider significance is uncertain from the abstract alone.
- **Background needed**: - Étale groupoid: a set of symmetries or transformations with a local, topological structure; groups are a special case.
- Circle twist: a way of attaching a circle-valued phase to the structure, which twists the algebra.
- L^p operator algebra: a version of the algebra of bounded operators where the size of elements is measured with the p-norm; p = 2 gives the familiar C*-algebra case, and p = ∞ is the usual C*-setting.
- Full and reduced completions: two standard ways of completing an algebra to a norm-closed one, which coincide in the amenable case.
- K-theory: an algebraic invariant that records counts of projections or vector bundles up to stability; isomorphisms in K-theory mean the invariants agree.
- Equivariant KK-theory: a bivariant homology theory for operator algebras with symmetry, used as the main tool.
- Haagerup property / coarse embeddability: geometric conditions on groups or metric spaces, related to embedding into Hilbert space. · level: research-level

<details><summary>Original abstract</summary>

Let $G$ be a locally compact Hausdorff \'etale groupoid which is amenable or admits a continuous locally proper function of negative type. For every locally trivial circle twist over $G$, we show that the canonical maps from the $I$-norm completion of the twisted convolution algebra to its full and then to its reduced $L^p$-operator algebra induce isomorphisms in $K$-theory for all $p\in[1,\infty]$. The same holds for simultaneous completions over arbitrary nonempty sets of exponents. In the amenable case, the full and reduced norms coincide. We do not require second countability. The proof uses equivariant $KK$-theory and auxiliary completions with $C^*$-algebra coefficients. Independently of the amenability and negative-type hypotheses, we establish logarithmic convexity and continuity of the full and reduced norm profiles as functions of $1/p$. Applications include discrete Haagerup groups, uniform Roe algebras of uniformly discrete bounded-geometry metric spaces coarsely embeddable into Hilbert space, and $K$-theoretic invariance under homotopies of twists.

</details>

### [The C*-functor reflects actor isomorphisms](https://arxiv.org/abs/2612.30680)
*Ralf Meyer, Sven Raum, Jonathan Taylor* · `math.OA` · arXiv:2612.30680v1 · relevance 0.10

- **In one sentence**: The paper shows that an actor between étale groupoids (with locally compact Hausdorff unit spaces) gives an isomorphism of their maximal C*-algebras exactly when the actor comes from an isomorphism of the groupoids, using a new theory of restriction maps and a localisation formula for the maximal C*-norm on full subgroupoids.
- **In plain words**: This is a research result about structures called groupoids, which encode symmetries and local rules, and about the algebras of operators built from them. The authors ask when a suitable kind of map between two such groupoids ("an actor") produces an isomorphism, meaning a faithful two-way match, between their associated operator algebras. They prove that this happens precisely when the map itself comes from a genuine isomorphism of the groupoids.
- **Why it matters**: The result tells us that the maximal C*-algebra of an étale groupoid retains enough information to recover the groupoid's structure up to isomorphism in this setting. The text does not say more about wider applications, so the scope beyond this classification question is unclear from the abstract alone.
- **Background needed**: - Groupoid: a collection of arrows between points that can be composed and inverted, generalising groups and equivalence relations.
- Étale groupoid: a groupoid whose structure is locally like a space, with a topology where the arrows are local homeomorphisms.
- Unit space: the set of points that the groupoid's identity arrows sit over; here assumed locally compact and Hausdorff (well-behaved as a topological space).
- C*-algebra: a algebra of bounded operators on a Hilbert space, closed under taking adjoints and norm limits; the maximal version is the largest such completion.
- Actor: a structure-preserving map between groupoids in the sense used by the authors; the abstract does not define it further.
- Full subgroupoid: a subgroupoid that contains all arrows over its unit-space points, so restriction does not lose local information.
- Isomorphism: a bijective structure-preserving map with structure-preserving inverse. · level: research-level

<details><summary>Original abstract</summary>

We prove that an actor between \'etale groupoids with locally compact Hausdorff unit spaces induces an isomorphism of the maximal C*-algebras if and only if the actor arises from an isomorphism of the groupoids. Our major conceptual contribution making this result possible is the development of a theory for restriction maps between the maximal C*-algebras of an \'etale groupoid and its full \'etale subgroupoids. The main technical achievement establishes a localisation formula for the maximal C*-norm under restrictions to full subgroupoids.

</details>

## Algebra

### [Matrix representations of crossed products and applications to twisted skew group codes](https://arxiv.org/abs/2612.30113)
*N. Snanou* · `math.CO` · arXiv:2612.30113v1 · relevance 0.15

- **In one sentence**: The paper studies the matrix of right multiplication in crossed products of finite groups over a field, relating its determinant to Hamming isometries and reduced norms, and describes certain such crossed products as matrix rings for cyclic-product and split metacyclic group actions on finite fields, with implications for twisted skew group code dimensions.
- **In plain words**: This is a pure-mathematics paper about a way of building algebraic structures from a finite group acting on a field, and about the error-correcting codes that can be built from them. The authors show that a certain number attached to these structures, the determinant of a matrix, does not change under transformations that preserve Hamming distance (the count of positions where two codewords differ). For some specific group actions they identify the structures as grids of matrices and work out which code dimensions are possible.
- **Why it matters**: Codes built from such algebras are a line of work in coding theory, and tying a code's behaviour to a known algebraic invariant may help in classifying them. The text gives only the abstract, so I cannot say how far the results extend beyond the stated special cases.
- **Background needed**: - Finite group: a set of symmetries with finitely many elements, combined by composition.
- Field: a number system where addition, subtraction, multiplication and division work (e.g. rational numbers, or finite fields with a fixed number of elements).
- Crossed product: an algebra built from a field and a group acting on it, combining both structures.
- Matrix ring over a centre: the set of grids of numbers of fixed size whose entries come from a base set of elements that commute with everything (the centre).
- Determinant: a single number computed from a square grid of numbers, which indicates whether the grid is invertible.
- Hamming isometry: a rearrangement or relabelling of code positions that preserves the number of differing positions between codewords.
- Reduced norm: a generalised determinant-like invariant for algebras.
- Linear code: a subspace of vectors over a field, used to detect and correct transmission errors; its dimension measures how many messages it can carry.
- Cyclic, direct product and metacyclic groups: standard families of finite groups built from cyclic (repeating) groups. · level: research-level

<details><summary>Original abstract</summary>

In this work, we study the matrix of right multiplication in a crossed product of a finite group over a field and its relation to twisted skew group codes. We prove that its determinant is invariant under Hamming isometries and coincides with the reduced norm when the action is faithful. For certain actions of direct products of two cyclic groups and of split metacyclic groups on finite fields, we describe the corresponding crossed products as matrix rings over their centres and determine the possible code dimensions.

</details>

### [Classification of locally sharply doubly transitive transformation groups in dimension three](https://arxiv.org/abs/2612.29496)
*Andrei A. Simonov* · `math.GR` · arXiv:2612.29496v1 · relevance 0.14

- **In one sentence**: The paper classifies local, real-analytic, locally transitive actions on three-dimensional manifolds in which some ordered pair of points has a local-diffeomorphism orbit map at the identity (equivalently, conjugate isotropy subalgebras are complementary), giving seven nonsolvable and nineteen solvable families.
- **In plain words**: This is a mathematical classification: it sorts a particular kind of symmetry action of small local groups on 3-dimensional spaces into families. The authors state that every such action falls into exactly one of 26 families (seven nonsolvable, nineteen solvable), and that fifteen of these families have a translation subgroup in suitable coordinates. They also give explicit formulas and find all the "regular" pairs of points in each family.
- **Why it matters**: A complete list with explicit formulas settles which symmetric three-dimensional geometries of this type exist, which is useful as a reference for specialists in transformation groups and homogeneous geometry. The text does not discuss applications beyond this field, so any wider connection is unclear from the abstract alone.
- **Background needed**: - Lie group: a continuous group of symmetries, such as rotations or translations, that also has smooth structure.
- Local Lie group: a group only defined near its identity element, not globally.
- Transitive action: the group can move any point of the space to any other point (locally here).
- Orbit map and isotropy subalgebra: the orbit map sends group elements to the points they move a base point to; the isotropy subalgebra is the part of the Lie algebra that fixes a point.
- Complementary subalgebras: two subspaces of the Lie algebra that together span it with no overlap, which is the stated equivalent condition.
- Solvable vs. nonsolvable: a rough split of groups by how tangled their internal structure is.
- Real analytic: smooth in a strong sense where functions equal their Taylor series. · level: research-level

<details><summary>Original abstract</summary>

We classify effective, locally transitive real analytic actions of local Lie groups on connected three-dimensional manifolds for which the orbit map of some ordered pair of points is a local diffeomorphism at the identity. Equivalently, two conjugate isotropy subalgebras are complementary in the Lie algebra of the group. Up to local equivalence, every such action belongs to exactly one of seven nonsolvable and nineteen solvable families. We give explicit transformations and determine all regular pairs in each family. Exactly fifteen families admit a subgroup of translations in suitable local coordinates.

</details>

## Representation theory

### [Hesselink strata and closure orders in exceptional groups and Lie algebras](https://arxiv.org/abs/2612.30192)
*Alexander Premet, Adam R. Thomas* · `math.RT` · arXiv:2612.30192v1 · relevance 0.11

- **In one sentence**: The paper shows that Hesselink strata of the nullcone for split reductive group schemes over Z acting on admissible modules keep the same closure ordering after base change to any algebraically closed field, and identifies them with Mizuno–Spaltenstein pieces when each stratum over C is a single orbit.
- **In plain words**: The paper studies symmetry groups acting on spaces of vectors, and the set of vectors that get squashed to zero by the group's action (the "nullcone"). It divides this set into pieces called Hesselink strata and asks how these pieces fit together, in particular which pieces lie in the closure of which. The authors show that this picture of how the pieces fit together does not change when the underlying field of numbers is changed to any algebraically closed field, starting from the complex numbers.
- **Why it matters**: The result gives a way to transfer knowledge about how these pieces fit together from the complex numbers to other fields, which matters for working with exceptional groups and Lie algebras in positive characteristic. The text does not say more about wider applications, so the broader connections are unclear from this abstract alone.
- **Background needed**: - Algebraic group: a group of symmetries described by polynomial equations, such as matrix groups.
- Representation (module): a way the group acts on a vector space.
- Nullcone: the set of vectors whose orbit under the group closes up on zero, i.e. those the action drives to zero.
- Hesselink strata: a partition of the nullcone into pieces indexed by data from the group action.
- Closure ordering: which pieces lie in the closure (limit points) of other pieces.
- Base change: viewing the same integer-defined object over a different field, here an algebraically closed one.
- Reductive group scheme over Z: a symmetry group defined over the integers, split so it has a standard form.
- Mizuno–Spaltenstein pieces: a classical decomposition of nilpotent elements of Lie algebras into finitely many pieces. · level: research-level

<details><summary>Original abstract</summary>

Let $G_\mathbb{Z}$ be a split reductive group scheme over $\mathbb{Z}$, let $V_\mathbb{Z}$ be an admissible $G_\mathbb{Z}$-module, and write $G_\Bbbk$ and $V_\Bbbk$ for their base changes to an algebraically closed field $\Bbbk$. We show that the Hesselink strata of the nullcone $\mathcal{N}(V_\Bbbk)$ have the same closure ordering as those of $\mathcal{N}(V_\mathbb{C})$, and that they are the Mizuno--Spaltenstein pieces of $\mathcal{N}(V_\Bbbk)$ when each stratum of $\mathcal{N}(V_\mathbb{C})$ is a single orbit.

</details>

### [Rationality and higher Zhu algebras of $L(\frac{1}{2},0)$ in characteristic $7$](https://arxiv.org/abs/2612.30309)
*Haihua Huang* · `math.QA` · arXiv:2612.30309v1 · relevance 0.09

- **In one sentence**: Over the field with 7 elements, the paper shows that the simple Virasoro vacuum vertex operator algebra at central charge 1/2 is rational and determines its two versions of higher Zhu algebras, which differ from each other only by square-zero off-diagonal blocks for n ≥ 7.
- **In plain words**: This paper studies a specific algebraic structure, the simple vacuum part of the Virasoro algebra at central charge 1/2, but over a finite field with seven elements rather than the usual complex numbers. The authors show it is "rational" (it has only finitely many building-block representations, so it is well behaved) and compute two related algebras that encode its representations. They find these two versions agree in low orders and differ only by a small, nilpotent (square-zero) piece from order 7 onward.
- **Why it matters**: The text is a technical result in a specialised area, so its importance is mainly for researchers in vertex operator algebras and modular representation theory. It may matter for understanding how well-known rational structures behave when the characteristic of the field is positive, but the text does not say more than that.
- **Background needed**: - Vertex operator algebra (VOA): an algebraic structure from conformal field theory, used to model symmetries of physical systems in two dimensions.
- Virasoro algebra and central charge: the symmetry algebra of conformal transformations; the central charge is a fixed parameter labelling it (here 1/2).
- Simple graded quotient: the version of the algebra with no nontrivial ideals, graded by an integer "degree".
- Rational: having only finitely many irreducible representations, all of which are well behaved.
- Zhu algebras: finite-dimensional algebras attached to a VOA that classify its representations; higher Zhu algebras A_n refine this using degree up to n.
- Characteristic 7: working over the integers modulo 7, where arithmetic wraps around, which changes many classical facts.
- Square-zero kernel: a piece whose square is zero, i.e. a small nilpotent correction. · level: research-level

<details><summary>Original abstract</summary>

Let $k=\mathbb F_7$ and let $V=L(\frac12,0)_k$ be the simple graded quotient of the Virasoro vacuum vertex operator algebra of central charge $\frac12$. We prove that $V$ is rational and determine two versions of its higher Zhu algebras. For each nonnegative integer $n$, $\widetilde A_n(V)$ is a direct product of endomorphism algebras, one for each nonzero homogeneous subspace in relative degrees $0$ through $n$ of the two irreducible admissible modules. For $n<7$, the natural map from $A_n(V)$ to $\widetilde A_n(V)$ is an isomorphism. For $n\geq7$, its kernel consists of the off-diagonal blocks and has square zero. Each such block consists of linear maps between two distinct homogeneous subspaces of the same irreducible module. Their degrees are congruent modulo $7$. The main step is to prove that the module induced from the top level of highest weight $4$ is irreducible. We use level-one representations of affine $G_2$ and vertex operators on root lattices to bound the relative degrees that can occur at a given Cartan weight.

</details>

## Number theory

### [Irreducibility of generalised Laguerre polynomials with half-integer parameters over large intervals](https://arxiv.org/abs/2612.30811)
*Drishya T. Das, Saranya G. Nair* · `math.NT` · arXiv:2612.30811v1 · relevance 0.12

- **In one sentence**: The paper extends the proof that generalised Laguerre polynomials with half-integer parameter alpha = u + 1/2 are irreducible over the rationals from u ≤ 45 to all integers 45 < u ≤ 1000, using Newton polygons, prime-factor estimates, and Thue equations.
- **In plain words**: The paper studies a family of polynomials (generalised Laguerre polynomials) and asks whether each one can be broken into smaller polynomial pieces with whole-number or fraction coefficients. The authors show that, for a particular family of parameter values, none of them can be broken apart, extending earlier results from a smaller range of parameters to a larger one. Their method combines several number-theory tools and reduces the leftover cases to a finite set of equations that can be solved.
- **Why it matters**: Knowing when a polynomial cannot be factored is a basic question in algebra and number theory, and these polynomials appear in areas such as mathematical physics and special functions. The text does not say what wider consequences the result has, so its broader significance is uncertain from this description alone.
- **Background needed**: - Polynomial irreducibility: a polynomial is irreducible over the rationals if it cannot be written as a product of two lower-degree polynomials with rational coefficients.
- Generalised Laguerre polynomials: a family of polynomials L_n^(alpha)(x) indexed by a whole number n and a parameter alpha; here alpha is a half-integer (like 3/2, 5/2).
- Newton polygon: a geometric tool that reads information about how a polynomial can factor from the sizes of its coefficients and their prime divisors.
- Prime factors and congruences: arguments that use which primes divide certain numbers, and which residues modulo integers are allowed, to rule out possibilities.
- Diophantine equations: equations whose integer or rational solutions are sought; exponential ones have unknowns in exponents.
- Thue equations: a classical family of equations of the form F(x,y)=m with integer solutions, which have finitely many solutions and can be solved in principle. · level: research-level

<details><summary>Original abstract</summary>

We investigate the irreducibility of the generalised Laguerre polynomials $$L_n^{(\alpha)}(x) = \frac{1}{n!}\sum_{j=0}^{n} \binom{n}{j}(n+\alpha)(n+\alpha-1)\cdots(j+\alpha+1)(-x)^j$$ over $\mathbb Q$ for half-integer parameters $\alpha = u + \frac{1}{2}$, where \(u\) is a non-negative integer. Extending previous results that established irreducibility for $0 \leq u \leq 45$, we prove that $L_n^{(u+\frac{1}{2})}(x)$ is irreducible for every positive integer $n$ and every integer $u$ in the range $45 < u \leq 1000$. Our approach combines Newton polygon techniques with estimates for the greatest prime factors of products of consecutive terms in an arithmetic progression to eliminate factors of degree at least two. To exclude the linear factors, we investigate the arithmetic properties of the zeroes of these polynomials. Using an upper bound for the largest zero, together with restrictions on the prime divisors and congruence conditions satisfied by any potential integer zero of a suitable normalised polynomial, we substantially restrict the possible linear factors. We then reduce the remaining cases to finitely many exponential Diophantine equations, which are treated using Thue equations.

</details>

### [Growth of Tate--Shafarevich groups under quadratic twists](https://arxiv.org/abs/2612.30264)
*Minseok Kim, Myungjun Yu* · `math.NT` · arXiv:2612.30264v1 · relevance 0.11

- **In one sentence**: For an elliptic curve (or a principally polarized abelian variety with a rational 2-torsion point) over a number field, the paper shows infinitely many quadratic twists have a Tate–Shafarevich group containing (Z/2Z)^{2n} while Mordell–Weil rank stays bounded, and it controls how the 2-Selmer dimension and Cassels–Tate pairing rank grow under twisting.
- **In plain words**: This paper is about the arithmetic of curves defined by polynomial equations over number fields, and about a hidden group, the Tate–Shafarevich group, that measures failures of a local-to-global principle. The authors show that for any such curve and any positive integer n, there are infinitely many "twisted" versions of it whose hidden group contains a copy of (Z/2Z)^{2n}, while the number of independent rational points stays bounded regardless of n. The text also gives results for a broader class of abelian varieties and, in the case where all 2-torsion points are rational, gives exact formulas for how certain 2-Selmer and pairing quantities increase.
- **Why it matters**: It shows that the size of the Tate–Shafarevich group can be made large under quadratic twisting without the rank growing, which bears on questions about how these groups behave across families of curves. The text does not discuss wider consequences, so its significance beyond this setting is uncertain from the abstract alone.
- **Background needed**: - Number field: a finite extension of the rational numbers, the basic setting for these problems.
- Elliptic curve / abelian variety: a smooth curve (or higher-dimensional analogue) with a group law; its rational points form a finitely generated group.
- Mordell–Weil rank: the number of independent rational points of infinite order, a measure of how many "free" solutions exist.
- Quadratic twist: a modified version of a curve obtained by multiplying its equation by a square-class constant; twists often differ in rank.
- Tate–Shafarevich group: a finite-looking group of obstructions to a local-to-global principle; its structure is largely conjectural.
- 2-Selmer group and Cassels–Tate pairing: computable approximations to the rank and the Tate–Shafarevich group; the pairing is alternating and its rank is an invariant.
- Weil pairing and 2-torsion: the points of order dividing 2 and a natural pairing on them, which control the Galois action. · level: research-level

<details><summary>Original abstract</summary>

Let $K$ be a number field. We prove that for every elliptic curve $E/K$ and every positive integer $n$, there are infinitely many quadratic twists $E'$ of $E$ such that the Tate--Shafarevich group of $E'$ contains a direct summand isomorphic to $(\mathbb{Z}/2\mathbb{Z})^{2n}$, while the Mordell--Weil ranks of these twists remain bounded independently of $n$. We establish the same result for principally polarized abelian varieties $A/K$ with a nontrivial rational $2$-torsion point under an additional hypothesis on the Galois action on $A[2]$. Our method simultaneously controls the dimension of the $2$-Selmer group and the rank of the induced Cassels--Tate pairing under quadratic twisting. For an arbitrary abelian variety, we obtain a lower bound for the increase in the rank of the induced Cassels--Tate pairing in terms of the Weil pairing on the rational $2$-torsion of the variety and its dual. When all $2$-torsion points are rational, we determine the exact increases in both the $2$-Selmer dimension and the pairing rank.

</details>

## Algebraic geometry

### [On some non-basic moduli spaces of $p$-adic Shtukas](https://arxiv.org/abs/2612.31087)
*Junwei Wu* · `math.AG` · arXiv:2612.31087v1 · relevance 0.13

- **In one sentence**: The paper studies non-basic Newton strata in the B_dR-affine Grassmannian of p-adic Shtukas under a Hodge-Newton decomposability condition, showing they are parabolic inductions and using this to prove a Shtuka analogue of Boyer's trick that removes a minuscule hypothesis from two earlier theorems.</one_liner>
<parameter name="plain">This is a specialist paper about a family of geometric spaces that classify certain objects built from p-adic numbers (number systems that extend the rationals in a different way from the usual real numbers). The authors look at one slice of these spaces, sorted by a "stratum" label, and show that under a particular structural condition the slice can be built from a smaller known piece in a standard way. They use this to drop a technical restriction (called "minuscule") from two previously published theorems.</plain>
<why>The text presents this as a technical extension: it removes an extra assumption from two existing results, which makes those results more general. The text does not say how far the results reach beyond these cases, so any wider significance is unclear from the abstract alone.</why>
<background>- p-adic numbers: an alternative way of completing the rational numbers, used widely in number theory.
- Affine Grassmannian: a geometric space parametrizing lattices or modifications of a fixed structure, central to modern arithmetic geometry.
- Shtukas (p-adic Shtukas): geometric objects over function-field-like settings, used to study Langlands-type correspondences.
- Newton stratum: a partition of a moduli space by a discrete invariant ("Newton polygon") that measures how a structure behaves p-adically.
- Basic vs non-basic: "basic" strata are the generic-type, simplest pieces; non-basic ones are the more special, lower-dimensional pieces.
- Hodge-Newton decomposable: a combinatorial condition that lets the problem split into smaller pieces.
- Parabolic induction: a standard construction that builds representations or spaces for a group from those of a smaller subgroup (Levi factor).
- Minuscule condition: a restriction on the weights of the cocharacter involved, which simplifies many arguments.</background>
<difficulty>research-level</difficulty>
</invoke>

<details><summary>Original abstract</summary>

For $[b], [b'] \in B(G)$, we study the non-empty Newton stratum $\Gr_{G,\le \mu,b}^{[b']}$ in the $\Bpdr$-affine Grassmannian under the Hodge-Newton decomposable condition. We show that this non-basic Newton stratum $\Gr_{G,\le \mu,b}^{[b']}$ is a parabolic induction. From this, we can show a Shtuka analogue of Boyer's trick. As an application, we remove the minuscule condition in \cite[Theorem 1.1]{Ham} and \cite[Theorem 4.13]{HI}.

</details>

### [Tangent Structures in $C^\infty$-Algebraic Geometry](https://arxiv.org/abs/2612.30907)
*Ivan Reid* · `math.DG` · arXiv:2612.30907v1 · relevance 0.13

- **In one sentence**: The paper shows that the category of C^∞-rings, its opposite, and affine C^∞-schemes carry tangent category structures, representable by R[ε] and Spec R[ε], and compares the resulting tangent bundles with the usual manifold tangent bundle and the Moerdijk–Reyes tangent locus.
- **In plain words**: The paper studies a generalized version of "smooth geometry," where spaces are described by the smooth functions on them rather than by points alone. It asks whether these generalized spaces can carry a notion of tangent directions, the way ordinary smooth manifolds do. The authors show that they can, and they check how this notion matches the familiar tangent bundle of a manifold. They also work out tangent structures for some spaces that are not manifolds.
- **Why it matters**: Tangent structures give a formal, axiomatic way to talk about derivatives and tangent bundles in settings beyond ordinary manifolds, which may matter for differential geometry and for the foundations of smooth spaces. The text does not say what further applications this will have, so the wider significance is unclear from the abstract alone.
- **Background needed**: - Smooth manifold: a space that locally looks like flat Euclidean space, where smooth functions and derivatives make sense.
- Tangent bundle: the collection of all tangent vectors to a space, attached to each point.
- Category: a collection of objects and structure-preserving maps between them; a category-theory framework studies such collections abstractly.
- Tangent category: an axiomatic category-theory setting that encodes a tangent bundle functor and its properties.
- Ring of functions: C^∞-rings are algebraic objects abstracting rings of smooth real-valued functions; affine C^∞-schemes are the corresponding geometric spaces.
- Dual numbers R[ε]: the ring of a + bε with ε² = 0, used to model first-order infinitesimals (tangent vectors).
- Representable: the tangent functor is given by maps out of a fixed "infinitesimal" object. · level: research-level

<details><summary>Original abstract</summary>

We show that the category of $C^\infty$-rings, the opposite of the category of $C^\infty$-rings, and the category of affine $C^\infty$-schemes are tangent categories. The tangent structures on the latter two categories are representable, with infinitesimal objects $\mathbb{R}[\epsilon]$ and $\mathrm{Spec}\,\mathbb{R}[\epsilon]$ respectively. We also compare the resulting tangent bundle functors to the manifold tangent bundle and the tangent locus of Moerdijk and Reyes, and compute some examples of spaces that are not manifolds.

</details>

## Topology

### [Homology inference via the Flood complex with random landmarks](https://arxiv.org/abs/2612.30495)
*Francesco Conti, Eloy Mosig Garc\'ia, Nicola Quercioli* · `math.AT` · arXiv:2612.30495v1 · relevance 0.14

- **In one sentence**: The paper analyzes the Flood complex built on randomly chosen landmarks from a point cloud, giving conditions for covering, persistent homology bounds in each degree, and a counterexample to a conjecture of Graf et al. in intermediate degrees for D≥3.
- **In plain words**: Researchers often need the overall shape of a large cloud of data points, such as a set of samples from a curved surface, but computing that shape directly is expensive. This paper studies a shortcut: pick a small random subset of the points as "landmarks," build a simplified shape from them (the Flood complex), and ask how faithfully it reflects the shape of the full cloud. The authors give bounds on how many landmarks are needed and what the shortcut can and cannot guarantee.
- **Why it matters**: It gives theoretical guarantees for a practical method for estimating the holes and loops in large datasets, and it shows that one conjectured bound fails in some intermediate dimensions. The text does not say how these results compare with practical applications or other methods, so the wider significance is unclear from this summary alone.
- **Background needed**: - Point cloud: a finite set of data points in space.
- Topology and homology: a way to count holes and loops of different dimensions in a shape (Betti numbers count them).
- Persistent homology: tracks which holes appear and disappear as you grow a scale parameter around the points.
- Delaunay complex: a standard way to turn points into a simplicial shape (triangles, tetrahedra, and their higher analogues) based on nearest-neighbour regions.
- Flood complex: a filtered version of the Delaunay complex of landmarks, where scale values depend on all the points, not just the landmarks.
- Covering radius: the largest distance from any data point to its nearest landmark.
- Positive reach: a condition on a smooth-like set that prevents it from folding back too sharply on itself.
- Conjecture and counterexample: a proposed general claim and a specific case showing it is false. · level: research-level

<details><summary>Original abstract</summary>

The Flood complex, introduced by Graf et al. for computing the persistent homology of large point clouds, is a filtration of the Delaunay complex of a small set of landmarks, with filtration values that depend on the entire point cloud. We study its guarantees when the landmarks are drawn at random from the data. The probability that random landmarks cover the point cloud at a given scale is governed by the minimal mass of a ball of that scale, which leads to bounds on the number of landmarks needed. Once the landmarks cover the point cloud, the persistent Betti numbers of the Flood complex are bounded below by those of the point cloud in every degree, and above in degrees $0$ and $D-1$. When the data sample a set of positive reach, the homology of this set appears at a scale quadratic in the covering radius. Finally, we construct an open set of counterexamples to a conjecture of Graf et al., showing that our upper bounds cannot hold in intermediate degrees for dimension $D\ge 3$.

</details>

### [Structure data of $S^1$-fibred nilBott manifolds](https://arxiv.org/abs/2612.27636)
*Mayumi Nakayama* · `math.GT` · arXiv:2612.27636v1 · relevance 0.13

- **In one sentence**: The paper determines the holonomy group of S^1-fibred nilBott manifolds, showing it is an elementary abelian 2-group acting by signs on an adapted Lie algebra basis, and characterizes the realizable structure data (constants and signs) to compute Betti numbers.
- **In plain words**: This paper studies a family of smooth, closed geometric shapes (manifolds) built by stacking circle bundles over one another. The authors identify a finite symmetry pattern, the "holonomy," that describes how these shapes twist, and they give the conditions that the numerical data describing them must satisfy. They also state when such data can actually be realized by a manifold, and note that this data can be used to compute Betti numbers, which count independent holes of each dimension.</plain>
<parameter name="why">The result gives a concrete, checkable way to pin down these manifolds by finite data, which matters for classifying them. The text does not indicate wider applications beyond this classification and the Betti number computation.</including>
<parameter name="background">["Manifold: a smooth space that locally looks like ordinary Euclidean space, such as a sphere or torus.", "Fibration / fibred manifold: a space built by attaching a fibre (here a circle, S^1) to every point of a base space.", "Nilmanifold and infra-nilmanifold: quotients of nilpotent Lie groups (groups built from repeated commutators), possibly further quotiented by a finite group.", "Fundamental group: a algebraic invariant recording the loops in a space; here it classifies these manifolds.", "Holonomy group: the group of symmetries describing how the geometry twists when you go around loops.", "Lie algebra and structure constants: the linear-algebra data encoding how the group multiplies infinitesimally.", "Betti numbers: integers counting independent holes in each dimension of a space."]
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

$S^1$-fibred nilBott manifolds are known to be diffeomorphic to infra-nilmanifolds, and hence to be classified by their fundamental groups. In this paper we determine the holonomy group of an $S^1$-fibred nilBott manifold. We show that the holonomy group is an elementary abelian $2$-group $(\mathbb{Z}/2)^s$ with $0\le s\le n-1$, where $n=\dim M$, and that it acts diagonally, by $\pm1$, on a basis of the Lie algebra adapted to the tower of fibrations. We also give the conditions that the structure constants satisfy with respect to this basis. Together, the holonomy signs and the structure constants form the structure data of the manifold. Conversely, we show that a pair of structure constants and signs satisfying these conditions is realized by an $S^1$-fibred nilBott manifold if and only if the structure constants become rational after a suitable change of basis. Finally, we explain how these results can be used to compute the Betti numbers.

</details>

## Dynamical systems

### [Nilpotent polynomial Radon averages and pointwise ergodic theorems](https://arxiv.org/abs/2612.30203)
*Alexandru D. Ionescu, \'Akos Magyar, Mariusz Mirek et al.* · `math.DS` · arXiv:2612.30203v1 · relevance 0.11

- **In one sentence**: The paper announces a pointwise convergence theorem for linear ergodic Radon averages along polynomial sequences, as studied by Bergelson and Leibman, for measure-preserving actions of arbitrary nilpotent groups.
- **In plain words**: The paper concerns averages taken along polynomial-shaped jumps through a system that preserves volume, such as repeatedly applying a fixed rule to points in a space. It announces a result that these averages settle down for almost every starting point, and that this holds for a broad class of symmetry groups called nilpotent groups. The text is a short announcement, so the full argument is not given here.
- **Why it matters**: Pointwise convergence results of this kind tell us when long-run averages along a structured sequence exist for individual points, not just on average. The text does not say more about applications, so any wider connections should be checked in the full paper.
- **Background needed**: - Ergodic theory: the study of long-run average behaviour of systems that preserve a measure (a way of assigning size or probability).
- Pointwise convergence: averages converge for almost every starting point, not only in an averaged sense.
- Polynomial sequences: sequences such as n, n^2, n^3 used as the times at which the system is sampled.
- Nilpotent groups: groups built from layers of commutators that eventually become trivial; they generalise abelian (commutative) groups.
- Radon averages: averages with respect to a general weighting of the group, as opposed to a simple uniform count.
- Measure-preserving actions: a group acting on a space so that the size of sets is unchanged. · level: research-level

<details><summary>Original abstract</summary>

We announce a pointwise convergence theorem for the linear ergodic Radon averages along polynomial sequences considered by Bergelson and Leibman, valid for measure-preserving actions of arbitrary nilpotent groups.

</details>

### [When damping destabilizes in space: volume preservation and homoclinic chaos in traveling beam profiles](https://arxiv.org/abs/2612.31311)
*Pawe{\l} Olejnik* · `nlin.CD` · arXiv:2612.31311v1 · relevance 0.09

- **In one sentence**: A computer-assisted study of a damped Euler-Bernoulli beam on a softening foundation under a travelling harmonic load, showing that damping can destabilize spatial profiles and generating homoclinic chaos in the traveling shapes via transverse homoclinic orbits and horseshoes.
- **In plain words**: The paper looks at a beam, like a railway track on soft soil, that is pushed by a load moving along it at steady speed. Viewed from the moving load, the shape of the beam is a steady pattern in space, and the authors find that friction-like damping, which normally removes energy over time, can make these spatial patterns grow instead. Using computer-assisted proofs, they establish that certain chaotic-looking shape families exist at a nominal carbon-nanotube composite beam and at a moderately damped reference case.
- **Why it matters**: It shows that the usual intuition that damping only stabilizes can fail when the viewpoint shifts from time to space, which matters for designing railways, gun tubes and floating structures. The text does not indicate direct applications beyond these mechanical settings, so wider connections are uncertain.
- **Background needed**: - Damping: resistance (like viscous friction) that drains energy from a vibrating system over time.
- Euler-Bernoulli beam: a standard thin-beam model for bending.
- Softening foundation: a support whose stiffness decreases with deflection, so the beam can settle into different states.
- Traveling load and moving frame: looking at the system from a point moving with the load turns the problem into a steady profile in space, where "time" becomes position.
- Phase-space volume preservation and reversibility: tools from dynamical systems describing how the flow in the state space behaves.
- Heteroclinic and homoclinic orbits: trajectories connecting different equilibria or returning to the same one; transverse homoclinic orbits can produce horseshoes, a standard source of chaos.
- Computer-assisted proof: a rigorous proof that uses numerical computation with error bounds. · level: research-level

<details><summary>Original abstract</summary>

Viscous resistance dissipates energy in time, yet it destabilizes spatial modes of a beam profile that travels with a distributed harmonic load. We study this inverse effect for an Euler-Bernoulli beam on a softening foundation, a mechanical model shared by railway tracks on soft soil, gun tubes, launcher rails, floating ice and composite beams. In the frame moving with the load, damping breaks the spatial reversibility of the profile equation while preserving phase-space volume, so the same resistance that removes energy in time creates spatial growth. Transport between the two periodically loaded foundation states opens and closes through heteroclinic tangencies, which organize a speed-load-damping map covering both weakly and moderately damped structures. Computer-assisted proofs establish transverse homoclinic profiles at positive damping, for a nominal carbon-nanotube composite beam and for a moderately damped reference point; the resulting horseshoes give homoclinic chaos of the traveling shapes. Complete profiles locked to the same load are coded by sequences of localized defects and waits, and appear as defect trains, aperiodic defect sequences, sensitivity to the entry state and exponential growth of distinguishable shapes. Damping bounds this spatial chaos: it persists up to the fold of the homoclinic family, just below the damping at which front transport opens.

</details>

## Combinatorics

### [Oddomorphing a Vortex: A Proof of the Weak Roberson Conjecture](https://arxiv.org/abs/2612.30944)
*Arnar Kristj\'ansson, Benjamin Moore, Daniel Neuen et al.* · `math.CO` · arXiv:2612.30944v1 · relevance 0.11

- **In one sentence**: The paper proves Roberson's conjecture (in the form the authors call the weak version) that homomorphism indistinguishability over every proper minor-closed graph class is strictly coarser than graph isomorphism, using oddomorphisms and the Robertson–Seymour graph minor structure theory.
- **In plain words**: The paper concerns a way of testing whether two networks (graphs) are the same by counting how many structure-preserving maps each one admits from a family of small test graphs. Roberson conjectured that, for families of graphs that exclude some fixed shape as a minor (a kind of forbidden substructure), these counts can fail to tell two non-identical graphs apart. The paper reports a proof of this conjecture, using a tool called oddomorphisms together with the deep structure theory of graph minors.
- **Why it matters**: The result settles a central open question in the theory of homomorphism indistinguishability, which links graph isomorphism to quantum isomorphism and logical equivalence. Its exact reach beyond the statement in the abstract is something a specialist would need to check in the full paper; the summary here is based only on the abstract.
- **Background needed**: - Graph: vertices joined by edges, used to model networks or structures.
- Graph isomorphism: two graphs are the same up to relabelling of vertices.
- Homomorphism: a map between graphs that sends edges to edges; counting these is a way to compare graphs.
- Homomorphism indistinguishability: two graphs give identical counts for every test graph in a chosen family.
- Lovász (1967): counts over all graphs determine a graph up to isomorphism.
- Minor: a graph obtained from another by deleting, contracting edges, or removing vertices. A minor-closed class excludes some fixed graph as a minor.
- Robertson–Seymour theory: a large body of structure results for graphs excluding a minor.
- Oddomorphism: a tool from Roberson's work, a variant of homomorphism used to build indistinguishable pairs (details not in the text provided). · level: research-level

<details><summary>Original abstract</summary>

Two graphs $G$ and $H$ are homomorphism indistinguishable over a graph class $\mathcal{F}$ if $G$ and $H$ admit the same number of homomorphisms from every graph $F \in \mathcal{F}$. A classical result by Lov\'asz (1967) shows that two graphs $G$ and $H$ are isomorphic if and only if they are homomorphism indistinguishable over all graphs. More recently, characterisations of quantum isomorphism and logical equivalences as homomorphism indistinguishability relations over natural graph classes have motivated building a theory of homomorphism indistinguishability. A cornerstone of this theory is a conjecture of Roberson asserting that homomorphism indistinguishability over every proper minor-closed graph class is a relation strictly coarser than graph isomorphism. We prove this conjecture using Roberson's oddomorphisms and the graph minor structure theory of Robertson--Seymour.

</details>

### [The $k$-metric dimension of joins and lexicographic products of graphs](https://arxiv.org/abs/2612.29991)
*Murad ul Islam Khan, Sakander Hayat, Ghulam Haidar* · `math.CO` · arXiv:2612.29991v1 · relevance 0.10

- **In one sentence**: The paper determines the k-metric dimension of joins and lexicographic products of graphs for every k, via tables of least adjacency-generator sizes computed along the modular decomposition, and tests a conjecture of Estrada-Moreno, Ramírez-Cruz and Rodríguez-Velázquez on joins with a single vertex.
- **In plain words**: The paper studies how few "landmark" vertices are needed in a network so that every pair of vertices can be told apart, with the twist that each pair must be distinguished at least k times. It gives exact formulas for two ways of combining graphs (joins and lexicographic products), and reports that its method computed 315 exact values on random graphs with up to 6400 vertices in under 45 seconds. The same values were hard for two general-purpose integer programming solvers at 800 vertices, where one ran out of memory and the other proved only 15 of 35 values.
- **Why it matters**: Metric dimension problems come up in network localisation and in designing robust location schemes, so exact results for structured graph combinations are useful. The text also reports that a conjecture about joins holds for k up to three and fails for larger k, and gives how far the adjacency dimension can grow after joining a vertex; I cannot judge from the text how these results connect to applications beyond combinatorics.
- **Background needed**: - Graph: vertices joined by edges; a "join" connects every vertex of one graph to every vertex of another, and a "lexicographic product" substitutes a copy of one graph into each vertex of another.
- Metric dimension: the smallest set of landmark vertices whose distances to each vertex give unique codes.
- k-metric dimension: the same idea, but every pair of vertices must be distinguished by at least k landmarks.
- Modular decomposition: a way of breaking a graph into nested blocks of vertices that behave alike with respect to outside vertices.
- Integer programming solver: general software for exact optimisation, used here as a benchmark.
- Modular width: a measure of how simple a graph's modular decomposition is. · level: research-level

<details><summary>Original abstract</summary>

The $k$-metric dimension of a connected graph is the least number of vertices distinguishing every two vertices at least $k$ times. We determine it for joins and lexicographic products over connected base graphs of order at least two, for every $k$ and arbitrary, possibly trivial or disconnected, factors. Each factor enters through a table of least sizes of adjacency generators with prescribed domination of the factor and its complement, computable along the modular decomposition. On random graphs with up to 6400 vertices of modular width at most six, for $k$ at most three, our algorithm computed all 315 finite values exactly within 45 seconds, whereas at 800 vertices two integer programming solvers, under the same time and memory limits, proved fewer than half of them (HiGHS ran out of memory on all graphs of that size; CP-SAT proved 15 of the 35 values). A conjecture of Estrada-Moreno, Ram\'{\i}rez-Cruz and Rodr\'{\i}guez-Vel\'azquez on joins with a single vertex holds for $k$ at most three and fails for every larger $k$, where, for graphs whose join with a vertex has a $k$-adjacency generator, we determine up to constant factors how far the $k$-adjacency dimension of the join can exceed that of the graph.

</details>

## Numerical analysis

### [A second-order decoupled finite element method for Navier-Stokes with optimal fully discrete error estimates for both velocity and pressure](https://arxiv.org/abs/2612.30121)
*Shipeng Mao, Ruijie Xi, Mingyang Zhang* · `math.NA` · arXiv:2612.30121v1 · relevance 0.13

- **In one sentence**: A linear, second-order (BDF2) artificial compressibility scheme with inf-sup stable C^0 finite elements is shown to be unconditionally energy stable and to achieve optimal fully discrete error rates for both velocity and pressure of the incompressible Navier-Stokes equations, after a prepared-initial-data startup.
- **In plain words**: Computer simulations of fluid flow, such as water or air moving through a pipe, must track both how fast the fluid moves and the pressure pushing it. A long-standing question is whether a fast, simple way to step these simulations forward in time can be both stable and accurate for the pressure as well as the velocity. This paper answers yes: the authors identify why pressure accuracy can break down (a fast pressure wave that is set off by mismatched starting conditions) and design a starting procedure that avoids it.
- **Why it matters**: Pressure is often the hardest quantity to get accurate in simplified flow solvers, so a provably optimal, cheap, linear scheme would matter for engineering and scientific simulation. The text is a mathematical analysis with numerical experiments only; its practical impact on real codes is not assessed here.
- **Background needed**: - Navier-Stokes equations: the standard mathematical model of incompressible fluid flow (velocity plus pressure).
- Incompressibility and the pressure: pressure acts as a constraint keeping the fluid's volume unchanged, which makes it hard to compute directly.
- Artificial compressibility: a trick that replaces the constraint with a small-parameter pressure equation so the problem can be solved step by step.
- Finite element method: splitting a domain into small pieces and approximating the solution on them; C^0 means continuous across pieces.
- Inf-sup stability: a compatibility condition between velocity and pressure spaces needed for a reliable pressure solution.
- BDF2: a second-order time-stepping formula that uses the two previous time levels.
- Error order: how quickly the approximation error shrinks as the mesh or time step gets finer. · level: research-level

<details><summary>Original abstract</summary>

Since the 1960s, velocity-pressure decoupled methods have been extensively studied for the incompressible Navier-Stokes equations. However, it is still unclear whether a second-order, linear, decoupled scheme using standard $C^0$ finite elements can be unconditionally stable while admitting optimal fully discrete error estimates for both velocity and pressure. We give an affirmative answer by proposing a BDF2 artificial compressibility (AC) scheme with inf-sup stable finite elements. We first show via a formal two-scale asymptotic analysis how an initial pressure-derivative mismatch can trigger a fast acoustic layer and cause pressure order reduction in AC methods. By prescribing prepared initial data for the continuous AC system with parameter $\varepsilon>0$, we eliminate this mismatch and prove that its solution approximates the Navier-Stokes solution to $O(\varepsilon)$ uniformly in time for both velocity and pressure, improving the classical $O(\sqrt{\varepsilon})$ pressure estimate. Guided by this insight, we develop a new initialization procedure to construct discrete prepared initial data. The resulting scheme is unconditionally energy stable and, after startup, requires only one linear velocity solve and one pressure update per time step. We further prove that the fully discrete scheme achieves optimal convergence rates in time and space for both velocity and pressure, uniformly over all time levels without any CFL-type restriction. A key ingredient in the proof is a special comparison velocity that suppresses the continuity residual and absorbs the BDF2 truncation error in the velocity derivative. This allows us to bound the discrete time derivative of the velocity error to second order and recover the optimal pressure estimate via the discrete inf-sup condition. Numerical experiments confirm these optimal rates and demonstrate the effectiveness and stability of the method.

</details>

### [Hamiltonian space-time finite element discretisations of the Kadomtsev-Petviashvili equation](https://arxiv.org/abs/2612.29700)
*James Jackaman* · `math.NA` · arXiv:2612.29700v1 · relevance 0.12

- **In one sentence**: A space-time finite element scheme for the Kadomtsev-Petviashvili equation that exactly conserves a discrete Hamiltonian, with proven local existence and uniqueness for small time steps under an odd-degrees-of-freedom condition and numerical convergence tests.
- **In plain words**: This paper is about computing solutions to a classic wave equation, the Kadomtsev-Petviashvili (KP) equation, which describes long waves in shallow water and similar media. The authors build a numerical method that keeps a key energy-like quantity (the Hamiltonian) exactly constant in the computer approximation, just as the true physics does. They report that the method converges as the grids are refined and reproduces the known growth of a wave-pattern instability.
- **Why it matters**: Structure-preserving methods that respect conserved quantities can give more trustworthy long-time simulations of wave systems. The text says this is, to the authors' knowledge, the first finite element method for this equation with exact discrete Hamiltonian conservation, but its wider impact is not assessed here.
- **Background needed**: - Hamiltonian: a quantity (often energy) that stays constant over time in the exact physics of a system.
- Finite element method: a way of approximating a solution by piecewise polynomial pieces on a mesh.
- Space-time tensor product: treating time and space together as one discretised domain, rather than stepping in time separately.
- Doubly periodic domain: a space that wraps around in two directions, like a torus, which avoids boundary effects.
- Line soliton: a stable, localised wave pattern shaped like a line; its transverse instability means small sideways perturbations grow over time.
- Convergence: the approximation approaches the true solution as the mesh and time step are refined. · level: research-level

<details><summary>Original abstract</summary>

We propose, to the best of our knowledge, the first finite element discretisation of the Kadomtsev-Petviashvili equation to exactly conserve a consistent discrete Hamiltonian functional. Our space-time tensor product scheme is of arbitrarily high order over doubly periodic spatial domains. We prove existence and local uniqueness of solutions for small time steps, subject to the number of degrees of freedom in the first spatial dimension being odd. We go on to summarise extensive numerical experiments showing that our scheme converges in time and space, and captures the transverse instability of line solitons with the correct growth rate.

</details>

## Logic and foundations

### [Resolution of Yates's Problem: minimal degrees without strong minimal covers](https://arxiv.org/abs/2612.30458)
*Keshav Srinivasan* · `math.LO` · arXiv:2612.30458v1 · relevance 0.09

- **In one sentence**: The paper answers Yates's Problem negatively by constructing a hyperimmune-free minimal Turing degree with the cupping property, so it has no strong minimal cover, and gives a Lean formalization of the proof.
- **In plain words**: This is about a long-standing question in computability theory, the study of what can and cannot be computed. The question, known as Yates's Problem, asks whether every "minimal" level of computational difficulty has a matching "strong minimal cover" one step above it. The authors show the answer is no, by building a specific example, and they also state that the full proof has been checked by computer in the Lean proof assistant.
- **Why it matters**: Yates's Problem is described in the text as one of the oldest open problems in its area, so settling it is a notable result within computability theory. The machine-checked Lean formalization, which the text says uses no extra axioms, is a further point of interest for anyone interested in verified mathematics; the text does not discuss wider applications.
- **Background needed**: - Turing degree: a measure of how hard a set of numbers is to compute, where two sets are equivalent if each computes the other.
- Minimal degree: a nonzero difficulty level with nothing strictly between it and zero.
- Cover and strong minimal cover: a higher level b covers a if nothing lies strictly between them; a strong minimal cover is a special, stronger version of this.
- Cupping property: a level can be "cupped" up to a higher target by combining it with some other level.
- Hyperimmune-free: a technical restriction on how fast a set can grow relative to computable functions.
- Perfect tree and paths: a branching structure of infinite sequences; each infinite path encodes a set.
- Lean: a proof assistant, a program that checks mathematical proofs mechanically. · level: research-level

<details><summary>Original abstract</summary>

Yates's Problem, one of the oldest open problems in computability theory, asks whether every minimal Turing degree has a strong minimal cover. We answer Yates's Problem negatively, by constructing a hyperimmune-free minimal Turing degree $\mathbf{a}$ with the cupping property. In particular, $\mathbf{a}$ has no strong minimal cover. The construction produces a set $A$ of degree $\mathbf{a}$ and an $A$-computable perfect tree on which the paths comparable with $A$ are precisely the paths of degree $\mathbf{a}$. Any two distinct paths together compute $A$. The main step is to arrange that a new truth-table choice of directions codes $A$ along the resulting path, while preserving the ability to diagonalize on the other paths. For any prescribed $\mathbf{d}\geq\mathbf{0}''$ we can arrange $\mathbf{a}''=\mathbf{a}\vee\mathbf{0}''=\mathbf{d}$. We give an end-to-end formalization of this proof in Lean with no extra axioms.

</details>

### [A characterization of quantum logics admitting simultaneous extensions of states](https://arxiv.org/abs/2612.31200)
*Dominika Bure\v{s}ov\'a, Jan \v{S}evic* · `quant-ph` · arXiv:2612.31200v1 · relevance 0.08

- **In one sentence**: The paper shows that, for an orthomodular poset (quantum logic), every well-conditioned pair of states on two Boolean subalgebras extends simultaneously to a state on the whole logic exactly when the logic is 0–1 distinguishing, settling a conjecture from the authors' earlier work.
- **In plain words**: The paper studies when two partial "probability" assignments, each defined on a different piece of a quantum-style logic, can be combined into one assignment on the whole logic. It gives an exact condition: this is always possible (for pairs that are compatible in a stated sense) precisely when the logic can tell any two non-nested statements apart using some state. The authors prove this in full, extending earlier results that only covered logics with enough two-valued states.
- **Why it matters**: Extending states is a basic question about what quantum probabilities can be consistently assembled from partial information, so a clean iff characterization is of interest to researchers in quantum logic and foundations. The text also says the finite case reduces to a classical result from graph theory (Gale's supply–demand theorem), and it gives a new proof of a classical Boolean measure result; beyond that, the text does not say what further applications are expected.
- **Background needed**: - Quantum logic (orthomodular poset): a generalization of classical logic in which not every pair of propositions is compatible, as in quantum mechanics.
- Boolean subalgebra: a piece of the logic that behaves like ordinary classical logic.
- State: an assignment of probabilities to the propositions of the logic, respecting its structure.
- Extension: a state on the whole logic that agrees with a given state on a smaller piece.
- Well-conditioned pair: the two partial states do not contradict each other on any proposition comparable across the two pieces.
- Two-valued (set-representable) states: states that give only 0 or 1, the classical case.
- Gale's supply–demand theorem / Hall's condition: a classical combinatorial result on when a bipartite graph can be matched or supplied, used here as a tool.
- Compactness: a limiting argument that extends a finite-case result to infinite logics. · level: research-level

<details><summary>Original abstract</summary>

Let $L$ be a quantum logic (an orthomodular poset), let $A$ and $B$ be Boolean subalgebras of $L$, and let $s_1$ and $s_2$ be states on $A$ and $B$, respectively. A state $s$ on $L$ extending both $s_1$ and $s_2$ can only exist if the pair $s_1,s_2$ is \emph{well conditioned}, i.e.\ $s_1(a)\le s_2(b)$ whenever $a\in A$, $b\in B$ and $a\le b$. We prove that every well-conditioned pair of states admits a simultaneous extension over $L$ if and only if $L$ is \emph{$0$--$1$ distinguishing}, that is, for any $u,v\in L$ with $u\not\le v$ there is a state $s$ on $L$ with $s(u)=1$ and $s(v)=0$. This settles a conjecture from our earlier work, where the sufficiency was established only for logics with a rich supply of two-valued states (equivalently, for set-representable logics). The proof reduces the finite case to Gale's supply--demand theorem for bipartite graphs, in which Hall's condition turns out to be exactly the well-conditioning, and passes to the general case by compactness of the state space. As a by-product we obtain a new proof of the classical Boolean result on simultaneous extensions of finitely additive measures.

</details>

## Mathematical physics

### [Integrable structures from holomorphic Chern-Simons](https://arxiv.org/abs/2612.31189)
*Dimitrios Chatzis, Ryan A. Cullinan, Jake Stedman et al.* · `hep-th` · arXiv:2612.31189v1 · relevance 0.07

- **In one sentence**: A covariant phase space analysis of four-dimensional integrable field theories descending from holomorphic Chern-Simons theory on twistor space, establishing their symplectic and Poisson structures, Cauchy transport operators, and a higher-dimensional RTT-type relation.
- **In plain words**: This paper studies a family of four-dimensional physics models that are "integrable," meaning they have hidden mathematical structure that allows exact solutions. The authors start from a six-dimensional parent theory (holomorphic Chern-Simons theory on twistor space) and work out the Hamiltonian bookkeeping that governs how these models evolve. They construct new objects, called Cauchy transport operators, that play the role that transport operators play in two-dimensional integrable systems, and they check the results on two example models.
- **Why it matters**: The work extends ideas that are well understood in two dimensions to four dimensions, which is a step toward a general framework for integrability beyond 2D. The abstract reports that the two-dimensional Maillet bracket and transport operators are recovered under dimensional reduction, which links the new results to known theory; the wider significance beyond this link is not stated in the text.
- **Background needed**: - Integrable systems: models with enough conserved quantities to be solved exactly.
- Chern-Simons theory: a gauge theory whose action is a topological-type term; holomorphic versions live on complex spaces.
- Twistor space: a complex geometry (six real dimensions here) from which four-dimensional spacetime fields can be encoded.
- Covariant phase space: a systematic way to define energy, momentum and symplectic structure for field theories.
- Poisson/Maillet bracket: the algebraic rule for how conserved quantities or currents fail to commute, which encodes integrability.
- Transport operator / Born series: solutions of linear differential equations written as an iterated perturbation series.
- RTT relations: algebraic relations from quantum integrable systems that define how monodromy matrices multiply.
- Examples: Wess-Zumino-Witten and Leznov-Mukhtarov-Parkes models. · level: research-level

<details><summary>Original abstract</summary>

We investigate the Hamiltonian structures underlying integrability in a class of four-dimensional field theories that can be obtained from holomorphic Chern-Simons theory on twistor space. We use covariant phase space methods to establish the symplectic structure at the level of both the six-dimensional parent theory and its descendants. Using this, we derive the Hamiltonians associated with diffeomorphisms, and identify the semi-local symmetries of the four-dimensional theories as improper gauge transformations in six dimensions. We exhibit a Takiff current algebra which yields a four-dimensional analogue of the Maillet bracket. By analogy with transport operators in two-dimensional integrable theories, we construct fundamental solutions of the spatial auxiliary linear problem. Exploiting its Dolbeault structure, we define these solutions, which we call Cauchy transport operators, by their Born series. We establish the Poisson algebra of these operators in full generality. We further specialise to the case of ``overlapping'' operators and, via a point-splitting procedure, formally resolve their end-point coincident limit, yielding a higher-dimensional analogue of RTT relations. Under dimensional reduction, the Lax bracket becomes the two-dimensional Maillet bracket, and the Cauchy transport operator reduces to the usual transport operator. We illustrate our constructions by considering the four-dimensional Wess-Zumino-Witten and Leznov-Mukhtarov-Parkes models, showing agreement with direct calculations in these examples.

</details>

### [Invertibility of the dipole-cross section transform for asymptotically large massless dipole states](https://arxiv.org/abs/2612.30681)
*Henri H\"{a}nninen, Joonas Ilmavirta, Antti Kykk\"{a}nen* · `hep-ph` · arXiv:2612.30681v1 · relevance 0.06

- **In one sentence**: The paper proves that a two-parameter family of integral transforms, used to reconstruct the proton's dipole amplitude from electron-proton scattering data, is injective (uniquely invertible), using Laplace transform properties and Bessel function asymptotics.
- **In plain words**: Physicists want to infer the internal structure of a proton from how electrons scatter off it. The measurements are linked to the unknown structure by a mathematical "transform," and this paper shows that the transform can be undone without ambiguity, so each set of measurements corresponds to only one underlying structure. The proof relies on classic tools from analysis rather than on new experimental data.
- **Why it matters**: Reliable reconstruction of the proton's dipole amplitude matters for searching for gluon saturation, a predicted regime of dense gluons inside protons, which the future Electron-Ion Collider aims to probe. The text presents this as a step toward more general and more rigorous inference methods; its practical impact beyond that is not described.
- **Background needed**: - Proton: a particle made of quarks and gluons; its internal structure is studied by scattering electrons off it.
- Dipole amplitude: a function describing how a small quark-antiquark pair interacts with the proton; it is not measured directly.
- Integral transform: a rule that maps one function to another by weighted averaging; inverting it recovers the original function.
- Injectivity: the property that different inputs always give different outputs, so the original can be recovered uniquely.
- Laplace transform and Bessel functions: standard tools from analysis; Bessel functions are special functions that often appear in problems with circular or radial symmetry.
- Gluon saturation: a hypothesized limit where gluon density inside protons becomes so high that growth slows down.
- Electron-Ion Collider: a planned US particle accelerator facility for studying nuclear and proton structure. · level: research-level

<details><summary>Original abstract</summary>

We prove the injectivity of a two-parameter family of integral transforms arising from the problem of reconstructing the dipole amplitude of the proton from electron--proton scattering measurements. The proof is based on properties of the Laplace transform and asymptotics of Bessel functions. This is a step towards introducing qualitatively more general techniques as well as mathematical precision and rigor to the methods of inference in the search for gluon saturation effects in the future Electron--Ion Collider.

</details>

## Optimization and control

### [A Stochastic Approximation Method with Gradient Reuse and Optimal Convergence Rates](https://arxiv.org/abs/2612.30759)
*Caroline Geiersbach, Lukas Pflug, Andrian Uihlein* · `math.OC` · arXiv:2612.30759v1 · relevance 0.17

- **In one sentence**: Introduces CARGO, a stochastic gradient method that reuses past gradient samples via a nearest-neighbor surrogate with one fresh correction sample per iteration, claiming a minimax-optimal last-iterate RMSE rate of n^{-1/2-1/d} for strongly convex problems in Hilbert spaces.
- **In plain words**: The paper studies how to find the best setting for a model when each check of the answer is expensive and noisy. The method, called CARGO, reuses previously computed noisy measurements of the slope, adjusting them with a single new measurement per step. The authors report that, under stated assumptions, its error shrinks at the best rate possible, and they support this with a matching lower bound and numerical tests.
- **Why it matters**: Reducing the number of expensive gradient evaluations per step while keeping optimal accuracy matters for PDE-constrained and uncertainty problems where each evaluation is costly. The text does not discuss wider practical impact, and the results depend on specific assumptions (strong convexity, Lipschitz gradients, a lower mass condition), so their reach beyond these settings is unclear.
- **Background needed**: - Stochastic gradient descent: iteratively adjusting a guess using noisy estimates of the slope of a function being minimized.
- Strong convexity: the function has a single well-behaved minimum that curves upward at a guaranteed rate.
- Root mean square error (RMSE): a typical size of the error between the final estimate and the true optimum.
- Minimax rate: the best worst-case rate any algorithm can achieve, shown by a matching lower bound.
- Hilbert spaces: infinite-dimensional generalizations of ordinary Euclidean space, common in PDE problems.
- Nearest-neighbor surrogate: approximating the gradient at a point using stored values at nearby points.
- Harmonic step sizes: step lengths that decrease like 1/n over iterations. · level: research-level

<details><summary>Original abstract</summary>

We introduce a stochastic gradient method that attains a minimax-optimal rate in terms of stochastic gradient evaluations, using only a single new evaluation per iteration. CARGO (Corrected Aggregation of Reused Gradient Observations) exploits regularity of stochastic gradients by reusing previously computed sample information through a nearest-neighbor surrogate model with a correction at one fresh sample, yielding a conditionally unbiased estimator. For strongly convex optimization problems in Hilbert spaces with jointly Lipschitz continuous stochastic gradients and a sampling measure satisfying a lower mass condition with exponent $d$, we establish the last-iterate root mean square error rate $n^{-1/2-1/d}$ for suitable harmonic step sizes. We also prove a matching minimax lower bound that remains valid for algorithms with adaptively chosen gradient queries. Further results establish convergence rates for constant and nonharmonic step sizes and almost sure strong convergence under suitable conditions. Numerical experiments, including noninteger effective stochastic dimensions and a PDE-constrained optimal control problem under uncertainty, support the predicted rates.

</details>

### [Action-Informed Operator Learning for Optimal Control of Tracers in Steady Vortical Flow](https://arxiv.org/abs/2612.29472)
*Qian Serena Hou, Zecheng Gan* · `math.OC` · arXiv:2612.29472v1 · relevance 0.16

- **In one sentence**: A neural operator-learning method (attention plus random Fourier features, with a hybrid forward/reverse stitching solver) is used to solve minimum-action optimal control of passive tracers in a 2D steady Stuart vortical flow for varying endpoints and travel times.
- **In plain words**: The paper looks at how to steer a tiny particle, like a speck of dye, through a swirling flow from one point to another in a fixed amount of time, using as little effort as possible. Solving this exactly is hard and slow when it has to be redone for many start and end points, so the authors train a learned model to produce these routes quickly. They report that the model's quick predictions are then refined into near-optimal routes much faster than a standard repeated-search baseline.
- **Why it matters**: Fast, reusable solutions to optimal transport problems in fluid flows could matter for planning and control in ocean, atmospheric or microfluidic settings, though the text only tests one idealized flow, so wider relevance is unclear. The reported finding that the share of control cost spent along streamlines changes non-monotonically with travel time is a specific observation the authors flag as unexpected.
- **Background needed**: - Passive tracer: a particle that is carried by a flow and does not affect it, like a dye speck or drifting plankton.
- Optimal control: choosing an input (here, the particle's own velocity effort) to reach a target while minimizing a cost, here the control "action".
- Nonconvex problem: one with many local best answers, so standard solvers can get stuck and need restarts.
- Steady vortical flow: a swirling flow whose pattern does not change over time; the Stuart flow is a standard idealized example.
- Operator learning: training a neural network to map inputs (endpoints, time) to whole solution functions rather than solving each case from scratch.
- Attention and random Fourier features: network components used to represent the mapping; details are not given in the text.
- Streamlines: curves tangent to the flow direction at each moment; crossing them costs effort, while moving along them does not.
- Short-time expansion: an approximate analytic formula valid for small travel times. · level: research-level

<details><summary>Original abstract</summary>

Optimal control of passive tracers in steady vortical flow poses a challenging nonconvex optimization problem, making repeated numerical solutions very costly. We develop an action-informed operator-learning method to solve this optimal control problem for varying initial and terminal positions at a prescribed travel time T. We first construct a forward operator using attention and random Fourier features, and train it to predict trajectories by minimizing the control action. For more challenging long-time optimal control problems, we develop a hybrid solver that stitches and refines predictions from sequentially trained forward and reverse operators. Numerical experiments in a two-dimensional Stuart flow over T$\in$[0.01,64] show that the forward operator predicts trajectories in only a few milliseconds. The hybrid solver refines these predictions in a few seconds, yet reduces mean online runtime by a factor of 8.2-11.4 compared with a multistart numerical baseline with candidate screening. A short-time expansion predicts the initial quadratic increase in path length between neighboring vortex centers, in agreement with the numerical results. Unexpectedly, the fraction of total control cost spent along streamlines varies nonmonotonically with T, suggesting a changing balance between crossing streamlines and adjusting speed to meet the prescribed arrival time.

</details>

## Statistics theory

### [Ridge regularization for spherical functional autoregressions](https://arxiv.org/abs/2612.30812)
*Claudio Durastanti, Anna Vidotto* · `math.ST` · arXiv:2612.30812v1 · relevance 0.05

- **In one sentence**: Ridge-regularized estimation for spherical functional autoregressive models, with Stein-Malliavin Gaussian approximations, a minimax-optimal Hilbert-Schmidt rate under spectral truncation, an Assouad-type lower bound under independence across harmonic degrees, and an empirical-Bayes penalty selector explored only numerically.
- **In plain words**: The paper studies how to estimate the rule that links one random curve-valued observation on a sphere to the next, when the data are noisy and the number of observations is limited. The authors add a penalty (a "ridge") that shrinks the estimate, and they show that with a suitable penalty and truncation the estimate converges at the best possible rate. They also prove that the estimate is approximately Gaussian (bell-curve shaped) for large samples, and they suggest, with numerical checks only, a way to choose the penalty from the data.
- **Why it matters**: Shrinkage-based estimators for functional data on curved domains are a specialised but active topic, and the paper combines quantitative probability bounds with optimal-rate theory. The adaptive penalty choice is only supported by numerical experiments, so its practical reliability is not established by the text.
- **Background needed**: - Functional autoregression: a model where the next observation is a linear function-valued operator applied to the current one, plus noise.
- Spherical harmonics: a basis of smooth patterns on a sphere, indexed by a "degree"; isotropy here means the noise behaves the same in all directions within each degree.
- Ridge regularization: adding a penalty that shrinks estimates toward zero to reduce variance, at the cost of some bias.
- Minimax rate: the best worst-case error rate any estimator can achieve over a class of problems; an Assouad-type bound is a standard technique for proving such lower bounds.
- Gaussian approximation in Wasserstein distance: quantifying how close a statistic's distribution is to a normal distribution.
- Stein-Malliavin calculus: advanced probability tools used to derive those quantitative normal approximations.
- Hilbert-Schmidt norm: a standard way to measure the size of a linear operator's error.
- Empirical Bayes: choosing a prior's settings from the data itself, here via the marginal likelihood. · level: research-level

<details><summary>Original abstract</summary>

We study ridge-regularized estimation for spherical functional autoregressive (SPHAR) models with Gaussian isotropic innovations within each harmonic degree; independence across degrees is required only for the joint results (functional central limit theorems and lower bound). Exploiting the harmonic diagonalization induced by isotropy, we introduce an estimator with degree-dependent penalty and establish, via Stein--Malliavin calculus, quantitative Gaussian approximations in Wasserstein distance for the normalized ridge score and, under explicit remainder and bias conditions, asymptotic normality of the estimator. We also prove a central limit theorem for finitely many weighted linear functionals of the truncated operator estimator, including pointwise evaluation of the reconstructed kernel, on a scale depending on the ratio between sample size and truncation level. With spectral truncation and a suitable ridge scaling, the estimator attains the minimax-optimal Hilbert--Schmidt rate over Sobolev-type operator classes, and, under independence across degrees, an Assouad-type lower bound shows that the rate cannot be improved. The ridge estimator is the posterior mean under a conjugate Gaussian prior for the conditional likelihood, which gives a marginal-likelihood criterion for data-driven selection of the penalty; its adaptivity is explored numerically only. Numerical experiments illustrate the rates and the Gaussian approximations, the bias--variance trade-off in the penalty, the empirical-Bayes selector, and the role of Gaussianity within each degree.

</details>

### [H-likelihood Inference For the Latent Space Model](https://arxiv.org/abs/2612.31174)
*Lucas Prates, Catherine Matias, Florencia Leonardi* · `stat.ME` · arXiv:2612.31174v1 · relevance 0.05

- **In one sentence**: The paper develops h-likelihood (joint estimation of parameters and latent variables) for a class of latent space models of covariate-rich random graphs, proves asymptotic results for an analog of the random intercept model, builds confidence intervals, and proposes a sparse-graph modification.
- **In plain words**: The paper is about networks, such as citations between papers or interactions between tree species, where each node has a hidden position that helps explain which pairs are linked. The authors offer a way to estimate both the model settings and these hidden positions at the same time. They report theoretical large-sample results for one special case, simulation checks for other cases, and applications to a citation network and a tree species interaction network.
- **Why it matters**: Latent space models are widely used to describe networks, so a method that estimates hidden positions jointly with parameters, with confidence intervals, could be useful to people analysing such data. The text does not show how it compares with other widely used methods beyond a brief comparison with the Latentnet package on synthetic data, so its wider practical standing is unclear.
- **Background needed**: - A random graph is a set of nodes (things) with edges (links) between some pairs; covariates are extra measured attributes of nodes or pairs.
- A latent space model assumes each node has an unobserved position in some space, and nodes closer together are more likely to be linked.
- Likelihood is a measure of how well a set of parameter values explains the data; maximum likelihood picks the values that explain it best.
- H-likelihood extends this to also treat unobserved (random) quantities, such as node positions, as part of the estimation.
- Asymptotic results describe how estimates behave as the network gets larger; confidence intervals give a range of plausible values for a parameter.
- Log-odds ratio: a common way to express how much an effect changes the odds of a link. · level: research-level

<details><summary>Original abstract</summary>

We study h-likelihood inference to jointly estimate parameters and latent variables for a class of generalizations of the latent space model when observing a random graph with covariates. The class accounts for different similarity functions in the latent space and distributions for the response. We discuss asymptotic results for the maximum h-likelihood estimators, establishing they hold for an analog of the random intercept model for graphs, and exploring their adequacy through simulation studies for other models from the class. We construct asymptotic confidence intervals and further show they can be efficiently computed when using the Euclidean norm as similarity measure in the latent space. Moreover, we propose a modification of the model that generates sparse graphs while preserving the log-odds ratio interpretation. An R package is available and comparisons are made with Latentnet on synthetic datasets. We apply our method to analyze real networks of different types and structures: a binary citation network and a tree species interaction network with discrete weighted edges.

</details>

## Statistical methods and applications

### [Self-inhibiting Bernoulli trials: when does dependence increase information?](https://arxiv.org/abs/2612.30842)
*Lars Sickert Karam, Rui M. Castro, Fengnan Gao* · `math.ST` · arXiv:2612.30842v1 · relevance 0.09

- **In one sentence**: The paper studies Bernoulli trials where each success multiplies the odds of success in later trials by a fixed factor gamma in (0,1], showing that for known gamma the MLE of p is efficient and that for weak inhibition its asymptotic variance can fall below the independent-trial value ("superinformation").
- **In plain words**: This paper looks at a sequence of yes/no trials, like coin tosses, where each "yes" makes later "yes" outcomes somewhat less likely. The authors ask how well one can estimate the underlying chance of "yes" from such data. They find that, under a mild form of this inhibition, the estimate can be more precise than it would be if the trials were fully independent.
- **Why it matters**: It challenges the common assumption that independent observations are always the most informative, which matters for anyone designing experiments or sampling schemes. The text does not indicate specific applications, so any wider connections are unclear from this description alone.
- **Background needed**: - Bernoulli trial: a single yes/no outcome with a fixed chance p of "yes", like a coin toss.
- Odds: the ratio of the chance of yes to the chance of no; multiplying odds by gamma weakens (or, at gamma=1, leaves unchanged) the chance of repeating a success.
- Maximum likelihood estimator (MLE): the value of p that makes the observed data most probable.
- Consistent, asymptotically normal, efficient: with lots of data, the estimate converges to the truth, has a bell-curve error distribution, and is as precise as theory allows.
- Asymptotic variance: a measure of how spread out the estimation error is for large samples; smaller means more precise.
- Fisher information: a measure of how much data tells you about a parameter; higher means more informative. · level: research-level

<details><summary>Original abstract</summary>

Independent trials are conventionally regarded as being maximally informative. We study a simple model in which this fails: Bernoulli trials in which each outcome inhibits the same outcome in later trials, multiplying its odds by a fixed $\gamma \in (0,1]$, where $\gamma = 1$ corresponds to independence. For known $\gamma$, the maximum likelihood estimator of the success probability $p$ is consistent, asymptotically normal and efficient. For any $p \neq 1/2$, its asymptotic variance is less than under independence for weak inhibition, i.e. once $\gamma<1$ exceeds an explicit threshold, a phenomenon we call superinformation. The asymptotic variance decreases further as $\gamma \uparrow 1$, appearing paradoxical since $\gamma=1$ is the independent case. The explanation for this lies in a delicate trade-off. A trial is most informative about its log-odds when it is a fair coin toss, so independent trials pay a penalty for the distance of $p$ from $1/2$. Inhibition removes this penalty by centring the conditional success probabilities at $1/2$, at the price of fluctuations. Superinformation occurs precisely when the stationary variance of these fluctuations is less than the removed penalty.

</details>

### [From Distances to Hazards: Cox Regression with Metric-Space Covariates](https://arxiv.org/abs/2612.30004)
*Renwen Luo, Chuoxin Ma, Jianxin Pan* · `stat.ME` · arXiv:2612.30004v1 · relevance 0.09

- **In one sentence**: A Cox proportional hazards regression model for right-censored survival data whose covariates live in a general metric space, using a contrast of squared distances in place of an inner product, with consistency and asymptotic results for the baseline, conditional cumulative hazard and conditional survival estimators.
- **In plain words**: This paper extends a standard method for predicting how long people survive, the Cox model, so that the patient information it uses can be objects like shapes, networks or microbiome profiles rather than plain numbers. Instead of needing a straight-line coordinate system, the model compares how far each patient's data is from a chosen reference object. In simulations the authors' survival predictions had lower prediction error than two common nearest-neighbor and kernel alternatives, and in a gut microbiome study of liver disease patients the fitted reference object was a mix of bacterial species linked to higher 90-day mortality.
- **Why it matters**: Many modern datasets have complex, non-numeric covariates, and a survival model that works directly with distances could let researchers use them without forcing them into a Euclidean form. The paper's simulations and microbiome example are the main evidence offered; the wider usefulness of the approach in practice is not established by the text.
- **Background needed**: - Survival analysis: studying time until an event (here, death), where some subjects are "right-censored" (their follow-up ends before the event is seen).
- Hazard function: the instantaneous risk of the event at a given time.
- Cox proportional hazards model: a standard regression linking covariates to hazard, with an unspecified baseline risk.
- Partial likelihood: a way to estimate Cox coefficients without modeling the baseline risk.
- Metric space: any set where a distance between two elements is defined; no coordinates or straight-line geometry are assumed.
- Consistency: estimates converge to the true value as sample size grows.
- Nearest-neighbor and kernel estimators: common nonparametric ways to estimate survival from similar subjects. · level: research-level

<details><summary>Original abstract</summary>

We propose a Cox proportional hazards model for right-censored data with covariates in general metric spaces. The model relates covariates to the hazard function through a contrast of squared distances that extends the Euclidean inner product to general metric spaces. It requires neither geodesics nor a Euclidean embedding. The regression parameter lies in the same metric space as the covariate. Among covariate values at the same distance from a given anchor, those closer to the regression parameter correspond to higher hazards. We therefore call this parameter the high-risk reference object. We give conditions under which the regression parameter is identifiable and its maximum partial likelihood estimator is consistent. We also develop asymptotic theory for estimators of the cumulative baseline hazard, the conditional cumulative hazard and the conditional survival function. In simulations, the proposed survival estimator has smaller mean integrated squared prediction error than nearest-neighbor and kernel survival estimators. In our analysis of gut microbiome data from patients with liver disease, the estimated high-risk reference object is a combination of species associated with elevated 90-day mortality.

</details>

## AI industry news

### [Proton takes on Google Translate with a privacy-focused translation service](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: Proton has launched an AI translation service covering text, images and documents in 75 languages, positioned as a privacy-focused alternative to Google Translate, with the company saying it does not keep user content or use it for AI training.
- **In plain words**: Proton, a company known for privacy-focused email and storage, has released an AI tool that translates written text, pictures containing text, and documents into 75 languages. Its main selling point is that it says it does not store what users translate and does not use that content to train its AI models. The text is a short announcement and does not describe how the system works internally.
- **Why it matters**: It is a small example of privacy becoming a competitive feature in consumer AI tools, where many free services are funded by user data. The article gives no independent testing or user numbers, so the privacy claims are the company's own and have not been verified here.
- **Background needed**: - Google Translate is a widely used free translation service and the main comparison point here.
- "Privacy-focused" usually means the provider limits collection or retention of user data, often with encryption.
- AI models are trained on large amounts of data; some services use user inputs to improve them, which this service says it avoids.
- Proton is a Swiss company best known for encrypted email and related tools.
- The article is brief and gives few technical details, such as how data is handled or how accurate translations are. · level: introductory

<details><summary>Original abstract</summary>

The AI-powered service translates text, images, and documents across 75 languages without retaining users' content or using it to train AI models.

</details>

### [OpenAI is loosening restrictions on its models for cybersecurity pros](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/)
*Tim Fernholz* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.09

- **In one sentence**: OpenAI has released a new cybersecurity-focused model, reportedly with looser usage restrictions for security professionals, in response to enterprise complaints, aimed at helping defenders patch systems faster.
- **In plain words**: AI company OpenAI has put out a new version of its AI model built for computer security work. Businesses had complained that the usual limits on its models got in the way of their security teams. The new model is meant to help defenders find and fix weaknesses in their systems more quickly.
- **Why it matters**: It shows how AI companies are balancing safety limits against the needs of professionals who use AI to defend computer systems. The article is short, so it does not show how the restrictions were changed or what safeguards remain.
- **Background needed**: - A "model" here means an AI system, such as the one behind a chatbot, that can be built for specific tasks.
- AI companies usually limit what their models will help with, partly to stop misuse such as writing attack code.
- "Enterprise" means large business customers, which often pay for access and press for fewer restrictions.
- "Patching" means installing software updates that fix security holes.
- "Defenders" are security staff who protect systems, as opposed to attackers.
- The source text is a brief summary; details of the model's capabilities and limits are not given. · level: introductory

<details><summary>Original abstract</summary>

Facing enterprise complaints, OpenAI released a new cybersecurity model designed to help defenders patch their systems more quickly.

</details>

### [AI agent Instinct now lets you browse Amazon, but you’ll need to use Alexa to check out](https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/)
*Sarah Perez* · `techcrunch.com` · AI News & Artificial Intelligence | TechCrunch · relevance 0.07

- **In one sentence**: Amazon and AI agent startup Instinct have partnered on agentic commerce, letting users browse Amazon through Instinct while checkout still runs through Alexa.
- **In plain words**: An AI assistant called Instinct can now let people look through Amazon's products. To actually buy something, though, the purchase has to go through Amazon's voice assistant, Alexa. The article is short, so it gives only this basic arrangement and little else.
- **Why it matters**: It is a small example of how AI helper apps may connect to large online stores, with one company keeping control of the final payment step. The text does not say how widely the arrangement will spread or what it means for other shops.
- **Background needed**: - "AI agent": software that acts on a user's behalf, such as searching for and comparing products, rather than only answering questions.
- "Agentic commerce": shopping carried out by such AI agents, including searching and ordering.
- Alexa: Amazon's voice assistant, which handles the purchase step in this deal.
- Checkout: the final step where payment and the order are confirmed.
- The text is brief and gives no details on terms, fees, or user numbers. · level: introductory

<details><summary>Original abstract</summary>

Amazon and Instinct teamed up on agentic commerce -- but Amazon's deal keeps Alexa in the loop.

</details>

### [Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak](https://openai.com/index/introducing-gpt-6-2-cyber)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: OpenAI announces GPT-6.2 Cyber, a cybersecurity-focused model for vulnerability research and binary reverse engineering, offered in early access through a program called Daybreak Red.
- **In plain words**: OpenAI has announced a new AI model aimed at security work: finding weaknesses in software and studying compiled programs to understand how they work. Access is initially limited to a group of early users through a program called Daybreak Red. The text is a short announcement and does not describe how the model was built or how well it performs.
- **Why it matters**: Security tools that can find software flaws can help defenders patch problems faster, but the same abilities could be misused by attackers. The announcement is brief, so its real-world impact is unclear from this text alone.
- **Background needed**: - Vulnerability research: searching software for bugs that could be exploited.
- Binary reverse engineering: working out what a compiled program does without its original source code.
- Early access: a limited release to selected users before general availability.
- "Daybreak" and "Daybreak Red" are program names mentioned here; the text does not explain them.
- The text gives no benchmarks, technical details, or safety measures, so claims about capability cannot be checked from it. · level: intermediate

<details><summary>Original abstract</summary>

Meet GPT-6.2 Cyber, OpenAI’s newest cybersecurity model for vulnerability research and binary reverse engineering, with early access through Daybreak Red.

</details>

### [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics)
** · `openai.com` · OpenAI News · relevance 0.07

- **In one sentence**: A news item reporting that two preprints describe physicists using an AI model called GPT-Ada to help model an accelerating universe and make progress toward real-time simulation of the Standard Model of particle physics.
- **In plain words**: Physicists have been working on long-standing puzzles about how the universe expands and how the basic particles and forces behave. This short article says that in two preprints (draft papers not yet peer reviewed), they used an AI system called GPT-Ada to help build a model of the accelerating universe and to move closer to simulating the Standard Model, the main theory of particles and forces, as events unfold in real time. The text is a brief summary and does not give details of the methods or results.
- **Why it matters**: It shows AI being used as a research aid on hard physics problems, which may matter for how such tools are used in science. The article is thin, though, and does not show how much the AI actually contributed or whether the results hold up.
- **Background needed**: - Preprint: a research paper posted publicly before formal peer review, so its claims are not yet checked by independent experts.
- Accelerating universe: the observation that the expansion of the universe is speeding up, usually attributed to a mysterious "dark energy" in cosmology.
- Standard Model: the main physics theory describing the known fundamental particles and three of the four fundamental forces.
- Simulating in real time: computing how a system evolves as it happens, which is very hard for quantum-scale physics.
- GPT-Ada: the name given in the article; the text gives no further description of what it is or how it was built or trained. · level: research-level

<details><summary>Original abstract</summary>

In two preprints, physicists describe how GPT-Ada helped them model an accelerating universe and move closer to simulating the Standard Model in real time.

</details>

## Model architectures and training

### [Easy Scaling with Batched Transformers](https://arxiv.org/abs/2612.31170)
*Yuhang Zhou, Jianyu Wang, Xiangjun Fan et al.* · `cs.LG` · arXiv:2612.31170v1 · relevance 0.29

- **In one sentence**: The paper proposes "batched transformers," which train several narrow transformer lanes with separate weights that exchange information through a learned doubly stochastic mixing matrix, and uses lane count as a second axis for cheap scaling-law forecasts.
- **In plain words**: Training very large language models is expensive, and the usual way to predict how a big model will perform is to train a series of smaller ones and extrapolate. This paper proposes a different architecture: several narrow model "lanes" run side by side and blend their internal signals at each step. Because a reduced-lane version is much cheaper to train, the authors use it as a forecast for the full model's final loss, a measure of prediction error.
- **Why it matters**: The reported aim is to make scaling forecasts cheaper and more reliable, which matters because large training runs are costly to plan. The text reports a pre-registered test at 4.5B parameters and comparisons across 76M to 4.5B, but the write-up is a short abstract, so the strength of these results cannot be judged from it alone.
- **Background needed**: - Scaling law: an empirical rule that predicts how a model's loss falls as size or data grows.
- Loss: a score for prediction error; lower is better. "Milli-nats" are thousandths of a nat, a unit of loss.
- Transformer: the neural network design behind most modern language models, built from repeated "sublayers."
- Residual stream: the running internal signal that each sublayer adds to.
- Doubly stochastic matrix: a grid of non-negative weights where every row and column sums to one, used here to mix lanes.
- Non-embedding parameters: model weights excluding the vocabulary lookup tables.
- Pre-registered test: a prediction whose method was fixed and published before the result was checked. · level: research-level
- Matched keywords: transformer, scaling law

<details><summary>Original abstract</summary>

Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

</details>

### [NuFormer 2.0: The next generation of finance foundation models](https://arxiv.org/abs/2612.30145)
*Aman Gupta, Shao Tang, Daniel Braithwaite et al.* · `cs.LG` · arXiv:2612.30145v1 · relevance 0.29

- **In one sentence**: NuFormer 2.0 is a family of finance foundation models, up to 2 billion parameters with a 32K-token context, that predicts customers' future financial outcomes from sequences of user events, using a hybrid of Gated DeltaNet linear attention and softmax attention.
- **In plain words**: The paper describes a new generation of large AI models built by Nubank to forecast what bank customers are likely to do financially, such as defaulting on debt or how much they will spend, based on their history of account activity. The authors report that the largest model, NuFormer 2.1, was trained on an estimated 9 trillion token positions and that its training setup reached about 40% hardware utilization on Blackwell GPUs. They also say a smaller distilled version, NuFormer 2.0 Mini, runs about 4.4 times faster in production with fewer parameters and little loss in accuracy.
- **Why it matters**: It shows how the techniques behind large language models, such as very long context and efficient attention, are being applied to financial prediction at industrial scale. The text is a company report with self-reported figures and no independent evaluation, so the size of the gains should be read as the authors' own claims.
- **Background needed**: - Foundation model: a large AI model trained on broad data, then adapted to specific tasks.
- Next-token prediction: training a model to guess the next item in a sequence, the same idea behind chatbots, here applied to customer event histories.
- Token: a small chunk of input (a word or piece of data); a 32K-token context means the model can read about 32,000 such pieces at once.
- Softmax attention vs. linear attention: standard attention compares every item with every other, which gets costly on long sequences; linear variants are cheaper. Gated DeltaNet is one such linear method.
- AUC (area under the ROC curve): a 0–1 score for how well a model ranks risky versus safe customers; higher is better. A 3.4-point gain is a modest-sounding change in this scale.
- FLOPs utilization: the share of a chip's theoretical arithmetic capacity actually used during training.
- Distillation: training a smaller model to imitate a larger "teacher" model. · level: research-level
- Matched keywords: attention, pretraining, linear attention

<details><summary>Original abstract</summary>

We present NuFormer 2.0, a family of financial foundation models that learns from sequential user events to predict customers' future financial outcomes. A shared task-conditioned decoder supports 40 prediction targets across five categories (default, delinquency, spending, balances, and loss severity) for different products, populations, and prediction horizons. The largest configuration, NuFormer 2.1, reaches 2 billion parameters and a 32K-token context window, approximately 6x the parameter count and 16x the context length of our previously published NuFormer 1.0. We train NuFormer 2.0 using next-token prediction on financial histories and parallel token prediction for numerical outcomes. With 2.1, we scaled this training setup to an estimated 9 trillion token positions across pretraining and fine-tuning. Our new models combine Gated DeltaNet (GDN) linear attention with softmax attention. Compared with full-attention models, they train faster on long sequences and achieve better predictive performance. From NuFormer 1.0 in 2025 through 2.1, gains in Brazilian credit-card risk prediction sum to approximately 3.4 AUC percentage points, or 6.8x our typical annual gain reference. NuFormer 2.0 is now also improving risk prediction in markets such as Colombia and Mexico. Our 2.0 training stack more than triples model FLOPs utilization compared with the 1.0 stack, reaching nearly 40% on Blackwell GPUs and increasing our training throughput by 2.7x. Distilling the 2.0 teacher into NuFormer 2.0 Mini delivers 4.4x higher production sequence-inference throughput with 3.8x fewer sequence-model parameters and little change in predictive quality. NuFormer 2.0 brings language-model-scale training to finance. It unlocks foundation models for best-in-class financial prediction in any country where Nubank operates, from our established business in Brazil to our fast-growing operations in Colombia.

</details>

## Machine learning theory

### [Fast INR Training by NTK Preconditioning without the NTK](https://arxiv.org/abs/2612.31098)
*Ido Nitzan Hidekel, Dan Raviv* · `cs.CV` · arXiv:2612.31098v1 · relevance 0.20

- **In one sentence**: Fourier-shell damping (FSD), a cheap gradient preconditioner that balances learning speed across signal frequencies for implicit neural representations by working in the Fourier basis, avoiding per-step NTK eigendecomposition.
- **In plain words**: Neural networks that represent images or video as continuous functions tend to learn coarse patterns quickly and fine details slowly. This paper proposes a way to speed up training by adjusting the update step per frequency band, using the known frequencies of the image grid instead of an expensive matrix calculation at every step. Reported results on image fitting say the method matches the final quality of a tuned Adam optimizer in under half the time, and it can be added to existing state-of-the-art models.
- **Why it matters**: Slow learning of fine detail is a practical bottleneck for representing high-resolution signals, and the paper offers a much cheaper alternative to existing spectral preconditioners, with its cost claims measured at specific resolutions. The text does not establish how well the gains carry over beyond the reported image, panorama and video experiments.
- **Background needed**: - Implicit neural representation (INR): a neural network that takes coordinates (e.g., pixel positions) and outputs a value such as color, so the whole image is stored in the network's weights.
- Spectral bias: the tendency of gradient-based training to fit low-frequency (smooth) patterns before high-frequency (sharp) detail.
- Neural tangent kernel (NTK): a matrix describing how training on one data point affects predictions at others; its eigenvalues indicate how fast each direction is learned.
- Preconditioning: rescaling gradient updates so that slow directions get larger steps, speeding convergence.
- Fourier transform / frequency basis: a way of decomposing a signal into sine-wave components of different frequencies; FFT is the fast algorithm for this.
- Jacobian-vector product: a forward-mode derivative computation that gives directional sensitivity without full backpropagation.
- Adam: a standard adaptive gradient optimizer used as the baseline. · level: research-level
- Matched keywords: neural tangent kernel

<details><summary>Original abstract</summary>

Implicit neural representations (INRs) learn fine detail slowly. Gradient training favors the large-eigenvalue directions of the network's neural tangent kernel (NTK), which typically correspond to low frequencies, so high frequencies are learned last, a phenomenon called spectral bias. Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resolution. To avoid this cost, we present Fourier-shell damping (FSD). Spectral bias concerns how fast each signal frequency is learned, and for INRs the frequencies are known in advance from the domain. FSD therefore needs no NTK eigenvectors. It measures only the network's NTK rate in each frequency band, with backward passes or, in its forward-mode variant FSD-J, with Jacobian-vector products, and balances convergence in the frequency basis with two FFTs, leaving the network unchanged. In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them for at most 10% extra cost per step. FSD is a cheap add-on to state-of-the-art INRs such as FINER and FR-INR, at least halves the training time of panoramas and video, and at 6.3 megapixels one FSD step costs a sixth of an IGA step. Code will be released.

</details>

### [ACS-Boot: Efficient Randomized Smoothing for Robustness Certification on Resource-Constrained Edge Devices](https://arxiv.org/abs/2612.29711)
*Miao Lin, Junrui Zhang, Jian Li et al.* · `cs.CR` · arXiv:2612.29711v1 · relevance 0.20

- **In one sentence**: The paper proposes ACS-Boot, a bootstrap-based confidence interval that replaces the Clopper-Pearson interval in randomized smoothing certification, reducing the Monte Carlo sample count needed for comparable l2 robustness guarantees on MNIST, CIFAR-10, ImageNet, and edge devices.
- **In plain words**: Some AI models can be fooled by tiny, deliberately crafted changes to their input, such as a few altered pixels. Randomized smoothing is a method that gives a mathematically provable guarantee that a model's answer will not flip within a certain size of change, but it needs many random test runs, which is slow on small devices. The authors propose a different statistical interval, called ACS-Boot, that gets a comparable guarantee with far fewer runs.
- **Why it matters**: Certified robustness is usually too expensive for phones and small boards, so a cheaper certification step could matter for deploying safer models on-device. The text reports up to 20 times fewer samples and 20 to 24 times faster inference on benchmarks, and about 10 times fewer samples on a Raspberry Pi and Google Pixel phones; these are the authors' reported results and I have not checked them against the full paper.
- **Background needed**: - Adversarial attack: a small, deliberate change to an input that makes a model give a wrong answer.
- Certified robustness: a provable guarantee that no change within a set size can alter the prediction.
- Randomized smoothing: classify many noisy copies of an input and take the majority vote; the vote statistics yield a guaranteed safe radius.
- Monte Carlo sampling: estimating a quantity by repeated random trials; more trials give a more precise estimate but cost more time.
- Confidence interval: a range that likely contains the true probability; the Clopper-Pearson interval is the conventional, conservative choice here, and ACS-Boot is a tighter alternative.
- Bootstrap: a resampling technique for estimating uncertainty from data.
- l2 perturbation: a change measured by overall Euclidean size across all input values. · level: research-level
- Matched keywords: sample complexity

<details><summary>Original abstract</summary>

Randomized smoothing (RS) is a widely adopted certified defense offering provable robustness against adversarial attacks. Its plug-and-play nature, which requires only black-box access to the model, makes it well suited for protecting compressed and compiled models deployed on on-device platforms. However, its computational expense due to extensive Monte Carlo (MC) sampling limits practical deployment on resource-constrained platforms. We address this limitation by introducing the Agresti-Coull Style Studentized Bootstrap (ACS-Boot) interval, a computationally efficient alternative to the conventional Clopper-Pearson interval used in RS. ACS-Boot significantly reduces the sample complexity required to achieve comparable robustness guarantees, enabling certification at substantially lower cost. Experiments on MNIST, CIFAR-10, and ImageNet demonstrate that ACS-Boot maintains robust certification accuracy while cutting sample numbers by up to 20 times, achieving inference speed-ups of 20-24 times. Notably, under equal sampling budgets, ACS-Boot certifies up to 34\% larger $\ell_2$ perturbations, especially in low-sample regimes. We also provide theoretical insights into how the certified radius scales with sample size. Moreover, we validate ACS-Boot on edge and mobile devices, including Raspberry Pi and Google Pixel smartphones, achieving comparable certification accuracy with 10 times fewer samples and up to 10-fold faster inference, highlighting its real-world deployability.

</details>

## Large language models

### [EvoLog: Tracking Knowledge Evolution with Logs for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.30707)
*Yuan Ren, Gang Zhou, Nan Yang et al.* · `cs.CL` · arXiv:2612.30707v1 · relevance 0.15

- **In one sentence**: EvoLog proposes a log-driven retrieval-augmented generation framework that records state transitions of knowledge in an evolution log so retrievers can exclude outdated evidence in dynamic corpora, reporting an F1 gain of 22.43 points over Matched Vanilla on HoH.
- **In plain words**: Many AI systems answer questions by first looking up documents in a store, but those documents change over time, so the system can pull up facts that are no longer true and give wrong answers. This paper proposes EvoLog, which keeps the original documents and also a running log that records how each new update relates to older information and whether that older information is now invalid. The authors report that this improves answer quality when outdated evidence, deleted sources, or restored sources are present, and that it can update incrementally without rebuilding the whole index.
- **Why it matters**: Keeping AI answers current as source material changes is a practical problem for any system that relies on search over a knowledge base. The approach of tracking validity explicitly, rather than relying on the language model to sort out stale evidence, may matter for such systems, though the text alone does not show how broadly it generalizes.
- **Background needed**: - Retrieval-augmented generation (RAG): a language model first searches a document collection and then writes an answer using the documents it found.
- Retriever: the search component that selects which documents to hand to the model.
- Corpus evolution: the document collection changes over time through additions, edits, or deletions.
- Index rebuilding: recomputing the search index from scratch after changes, which is costly; incremental updates avoid this.
- F1 score: a standard accuracy measure for answer overlap, on a 0–100 scale here.
- Matched Vanilla: a baseline configuration named in the text; its exact setup is not described in the abstract. · level: research-level

<details><summary>Original abstract</summary>

Corpus evolution in retrieval-augmented generation (RAG) systems causes retrievers to return facts that have since changed or become outdated, leading generation models to produce incorrect answers. Existing methods typically address this issue indirectly through index rebuilding, append-only updates, or heuristic downweighting, without explicitly modeling the state transitions in knowledge validity triggered by corpus updates. We argue that outdated knowledge is fundamentally a state-tracking problem. Linking each update to the corresponding existing knowledge and explicitly recording its state transitions in an evolution log allows the retriever to directly identify and exclude invalid information. This reduces reliance on the generation model to distinguish invalid evidence after retrieval. Based on this insight, we propose EvoLog, a log-driven RAG framework for dynamic knowledge bases. EvoLog preserves original documents as direct evidence for retrieval and generation, while evolution logs model the relationships between them as they evolve. It organizes query-specific views of original evidence together with logged evolution information, incorporating knowledge evolution into both retrieval and generation. Experiments on multiple dynamic RAG benchmarks show that EvoLog improves answer quality under outdated-evidence interference and source deletion and restoration, with an F1 gain of 22.43 points over Matched Vanilla on HoH. In addition, EvoLog supports efficient incremental updates by avoiding full index rebuilding.

</details>

### [Delegated-Authority Underuse in Large Language Models](https://arxiv.org/abs/2612.30125)
*Tiantian Liu, Jue Wang, Ningming Nie et al.* · `cs.CL` · arXiv:2612.30125v1 · relevance 0.14

- **In one sentence**: The paper defines "delegated-authority underuse," where LLMs fail to use final decision power explicitly handed to them, introduces a benchmark (DelegatedAuthorityBench) across five LLMs, and reports that a prompt-based controller (DARC) reduced the error rate from 74.0% to 4.2% on multiple-choice cases.
- **In plain words**: When a user tells an AI chatbot that it has the final say on a task, it sometimes hands the decision back anyway and asks for approval. The authors measured how often five widely used language models do this, finding a 74.0% error rate on multiple-choice cases where the model was supposed to decide. A short extra instruction added to the prompt cut that error rate to 4.2% on the same cases.</plain>
<parameter name="why">This matters for anyone relying on AI tools to act autonomously, since a model that won't take the decision it was given adds friction and defeats the purpose of delegation. The text does not say how well the fix generalizes beyond these test cases, so its broader reach is unclear.</plain>
<parameter name="background">- A large language model (LLM) is an AI system trained on large amounts of text to generate and respond in natural language.
- "Delegation" here means a user explicitly granting the model authority to make a final decision.
- An error rate is the share of cases where the model did the wrong thing; 74.0% means it failed in roughly three out of four cases.
- A benchmark is a standardized test set used to compare systems.
- A prompt is the instruction text given to the model; DARC is a short addition to that text.
- The paper's experiments span three languages, per the abstract.
- **Background needed**:  · level: intermediate

<details><summary>Original abstract</summary>

Suppose you ask a large language model (LLM) to revise a welcome email and give it the final say on the wording. The model gives you a draft and asks for your approval, handing the final decision back to you. We call this failure to exercise explicitly delegated final decision authority delegated-authority underuse (DAU). We introduce DelegatedAuthorityBench to study this behavior in five widely used LLMs. In our experiments, we found a baseline error rate of 74.0% across all three languages on multiple-choice cases where the models held final approval. This result shows that DAU was common in some settings. To address this behavior, we propose the Delegated Authority Response Controller (DARC). With a brief addition to the prompt, DARC lowered the error rate to 4.2% on the same cases.

</details>

## Computer vision

### [SphereSplint: Fuse the Signal, Not the Noise, for $360^\circ$ Panorama Generation](https://arxiv.org/abs/2612.30847)
*Mathis Koroglu, Hugo Caselles-Dupr\'e, Matthieu Cord* · `cs.CV` · arXiv:2612.30847v1 · relevance 0.12

- **In one sentence**: SphereSplint is a training-free method for generating 360° panoramas from a frozen diffusion model by fusing clean estimates of overlapping perspective views with a shared white-noise field, a derived memory term, and a learned linear latent resampler.
- **In plain words**: The paper addresses how to make a wide 360-degree panoramic image (or video) with an existing image generator that was only trained on ordinary flat pictures. Existing approaches cut the sphere into overlapping flat views and blend them at each generation step, but the blending adds the wrong amount of noise and gradually blurs the picture. The authors change what gets blended: only the model's clean estimates are merged, each view gets its own proper noise drawn from one shared source, and a small trained component replaces plain interpolation.
- **Why it matters**: Seamless panoramas are useful for virtual environments and immersive media, so better consistency across views matters for that work. The text reports that on 20 prompt sets with FLUX.1 and FLUX.2 the method agrees better with the prompts than the compared methods, and that it extends to panoramic video with Wan 2.2; the evaluation details are not in the provided text, so the size of the improvement is unclear.
- **Background needed**: - Diffusion models generate images by starting from random noise and removing it step by step.
- A 360° panorama covers the full sphere of viewing directions; it is often produced by stitching several overlapping flat (perspective) views.
- "Training-free" means the existing model is reused without retraining it.
- A latent is the compressed representation that the autoencoder maps images into and out of.
- Interpolation here means mixing neighbouring values to blend overlapping regions.
- The memory term carries part of the mismatch between the signal and the clean estimate forward to the next denoising step.
- Benchmarks such as SphereDiff and prompt-agreement scores are used to compare methods. · level: research-level

<details><summary>Original abstract</summary>

Training-free methods generate $360^\circ$ panoramas with a frozen diffusion model: they denoise overlapping perspective views of the sphere and fuse them at every step. Two operations of this loop damage what the model receives: averaging views whose noises differ leaves less noise than the model expects, and interpolating latents blurs them a little more at every step. SphereSplint keeps the diffusion model and its autoencoder frozen and splits its state on the sphere into a signal and a noise: only the clean estimates of the views are fused, and every view draws its noise from one shared white field, so that each view receives exactly white noise and overlapping pixels share the noise of their common area. A memory term, which we derive, carries a part of the gap between the signal of each view and its clean estimate to the next step, as a step of the model's own sampler does. Plain interpolation is replaced by a linear resampler of latents, the only trained part, trained once per autoencoder without the diffusion model. On the 20 prompt sets of SphereDiff, with FLUX.1 and FLUX.2, SphereSplint agrees better with the prompts than SphereDiff, LF-MD and DynamicScaler, and with Wan 2.2 it generates panoramic videos.

</details>

### [ReFactor: Reflection-Augmented Agentic Video Generation](https://arxiv.org/abs/2612.30972)
*Hohei Chan, Mingxuan Zhu, Shiyuan Liu et al.* · `cs.CV` · arXiv:2612.30972v1 · relevance 0.11

- **In one sentence**: ReFactor is a multi-turn agentic framework for narrative video generation that trains an LLM-style agent, via reflection-augmented supervised fine-tuning and an RL method with a reflection-anchored process reward, to inspect intermediate artifacts, diagnose failures, and repair them during tool-call sequences.
- **In plain words**: Making a story video often takes many steps with different tools, and a plan made at the start can go wrong when an intermediate result looks bad. This paper proposes an AI agent that pauses to check what it has generated, works out what went wrong, and fixes it before continuing. The authors train it on about 21,000 example sequences that include self-checks and repairs, then use reinforcement learning to teach it when checking is worth doing.
- **Why it matters**: The reported result is an 18.9% relative gain in narrative completion over the strongest baseline on StoryEval, and the agent reflects less on easy prompts and more on hard ones. The text does not show how well these gains hold beyond this benchmark, so its practical reach is unclear; the idea of learning when to self-check may also apply to other multi-step tool-using agents.
- **Background needed**: - Agentic system: an AI model that chooses actions (here, calling video-generation tools) over several steps rather than producing one output.
- Tool call: a request the agent makes to a specialized program, such as an image or video generator.
- Markov decision process: a standard way to model step-by-step decisions where each choice depends on the current state.
- Supervised fine-tuning (SFT): training a model on example input-output pairs, here including corrected trajectories.
- Reinforcement learning (RL): training by rewarding good action sequences; a process reward scores intermediate steps, not just the final result.
- Reflection: the agent inspecting its own outputs and deciding whether and how to correct them.
- Relative improvement: the percentage gain over a baseline score, not an absolute score change. · level: research-level

<details><summary>Original abstract</summary>

Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narrative prompt, execution history, and generated artifacts to maximize narrative completeness. Since video generation requires multiple sequential tool calls without informative feedback, the ability to reflection becomes crucial for agents to inspect generated artifacts, diagnose failures, and guide corrective actions. To enhance the agent's reflection ability, we construct 21K reflection-augmented trajectories grounded in actual tool executions and enriched with evaluator-accepted repair demonstrations for SFT. We further develop an agentic RL approach that introduces a reflection-anchored process reward to measure the relative quality improvements from intermediate repairs. This provides denser supervision for learning when and how to reflect across tasks of varying difficulties. On StoryEval, ReFactor achieves an 18.9\% relative improvement in narrative completion over the strongest baseline. Beyond this gain, RL makes the policy learn selective reflection, cutting reflection frequency on easy prompts from 0.32 to 0.13 while raising it on hard prompts from 0.46 to 0.61 relative to the SFT policy, with scorer-defined repair success improving in both groups.

</details>

## Reinforcement learning

### [Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization](https://arxiv.org/abs/2612.29901)
*Haosheng Chen, Junkai Zhao, Yun Hua et al.* · `cs.AI` · arXiv:2612.29901v1 · relevance 0.21

- **In one sentence**: The paper recasts reward-function selection in reinforcement learning as a simulation optimization problem and adapts Optimal Computing Budget Allocation to decide how to spend limited training compute across candidate rewards.
- **In plain words**: When teaching an AI agent by reward, people often must try several candidate scoring rules, and each usually requires a full separate training run to see how well it works. This paper treats that choice as a budget problem: instead of fully training every candidate, it decides step by step where to spend the next bit of training effort. The authors report that this makes evaluating candidates cheaper and helps them pick good rewards more reliably under the same compute budget.
- **Why it matters**: Choosing the reward is a practical bottleneck in training agents and language models, so cutting its cost could matter for that work. The text supports claims only on sparse-reward control, automatic reward generation, and LLM reasoning tasks; how well the approach transfers beyond those settings is not shown here.
- **Background needed**: - Reinforcement learning: an agent learns by trying actions and getting rewards (scores) for outcomes.
- Reward function: the rule that turns outcomes into scores; it defines what the agent is pushed to learn.
- Policy: the agent's strategy for choosing actions.
- Simulation optimization: a field of operations research about picking the best option among several noisy, costly simulations under a limited budget.
- Optimal Computing Budget Allocation (OCBA): a known method that decides how many simulation runs to give each option so the best one is identified with confidence.
- Sparse reward: feedback that arrives rarely, making learning harder. · level: research-level
- Matched keywords: reinforcement learning

<details><summary>Original abstract</summary>

Reinforcement learning (RL) plays an increasingly critical role in modern artificial intelligence, including decision-making tasks and large language model (LLM) training. In RL, the reward function determines what behavior the policy is optimized to learn. In practice, different candidate rewards can lead to substantially different policy performance, making \emph{reward evaluation} crucial for selecting rewards that effectively guide policy optimization. However, evaluating candidate rewards often requires training a separate policy for each candidate, resulting in substantial computational cost and making reward evaluation a major bottleneck. To address this challenge, we reframe reward evaluation as a \emph{simulation optimization} problem in operations research, which studies efficient selection under limited budgets. Under this formulation, reward evaluation is cast as a sequential budget allocation problem. We then propose \emph{Fast Reward Evaluation} by adapting Optimal Computing Budget Allocation (OCBA), a representative simulation optimization method, to guide the allocation of training budget across candidate reward functions. Empirical results on sparse-reward RL, automatic reward generation, and LLM reasoning tasks demonstrate that evaluation efficiency is significantly improved, and that high-quality reward functions are more reliably identified under the same computational budget.

</details>

### [Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets](https://arxiv.org/abs/2612.29461)
*Ibrahim Althamary, Yunes Alqudsi, Talal Alkharobi et al.* · `cs.LG` · arXiv:2612.29461v1 · relevance 0.19

- **In one sentence**: A reinforcement learning study of when a simulated drone fleet should wait or dispatch to consolidate orders, compared against batching and tuned rule baselines, with ablations and a rolling OR-Tools benchmark.
- **In plain words**: The paper looks at a delivery-drone problem: should a drone leave right away with one order, or wait a little so it can carry several orders on one trip? The authors trained a learning policy in a simulation of four drones serving three districts of Dammam, Saudi Arabia, and scored it on energy, delivery time, lateness, and unfinished orders. The learned policy had lower combined cost than 5-minute batching and two tuned rules across the tested order rates, but it used more energy per order than a simple threshold rule at the lower rate and did not beat a rolling optimization benchmark on cost.
- **Why it matters**: Delivery drones have to trade speed against efficiency, and this work shows a concrete way to learn that trade-off under simulated conditions with a realistic energy model. Its results are limited to one simulated city, a small fleet, and one cost definition, so they show what the method does in this setup rather than how it would perform in real operations.
- **Background needed**: - Reinforcement learning: a method where a policy is improved by trial and error against a reward or cost signal.
- Semi-Markov decision process: a decision model where actions take variable amounts of time, and decisions happen at events (such as new orders arriving).
- Partially observed: the decision-maker does not see everything, such as future orders.
- Order batching: holding orders for a fixed period (here 5 minutes) and sending them together.
- Ablation: removing one feature of the method to see how much it matters.
- Paired episodes and Bonferroni adjustment: comparing methods on the same simulated scenarios and correcting statistical tests for multiple comparisons.
- OR-Tools: a widely used optimization software library for routing problems.
- Wh (watt-hour): a unit of energy. · level: research-level
- Matched keywords: reinforcement learning, Markov decision process

<details><summary>Original abstract</summary>

Immediate dispatch can shorten delivery times but limit opportunities to consolidate orders. We model dispatch as a partially observed, event-driven semi-Markov decision process. For each available drone, a hierarchical attention policy chooses whether to wait or dispatch and then selects a wait duration or a feasible trip. A safeguard disables waiting if a trip is feasible and either the backlog is large or deadline slack is low. During training, we replay all allowed actions at each sampled decision using identical future orders. We simulated 4 DJI Matrice 600 Pro drones in three districts of Dammam, Saudi Arabia. We calibrated the energy model to two published hover durations and derived 8 weather classes from airport observations. Episode cost combines energy use, delivery time, lateness, and unfinished orders. Across 300 paired test episodes per arrival rate and 5 training seeds, mean cost was 0.026 to 0.125 lower for the learned policy than for 5-minute batching and two tuned rules. All nine comparisons favored the learned policy under the Bonferroni-adjusted decision rule. All methods delivered every order in the core tests. At 0.5 orders/min, the learned policy used 5.2 Wh more per order than the threshold rule but reduced mean delivery time by 4.4 min. Removing the option to wait increased cost most at this rate. At 1.5 orders/min, we detected no cost difference when we removed that option. Rolling OR-Tools used less energy per order than the learned policy but had a higher mean episode cost at each core rate.

</details>

## AI safety and alignment

### [Can Misalignment Spiral out of Control in AI Agent Teams?](https://arxiv.org/abs/2612.31309)
*Maria-Florina Balcan, Avrim Blum* · `cs.AI` · arXiv:2612.31309v1 · relevance 0.18

- **In one sentence**: A learning-theory analysis showing that, under seemingly benign conditions, a small initial misalignment among cooperating AI agents can propagate through a team and escalate until almost any action, including unsafe ones, is treated as acceptable.
- **In plain words**: Teams of AI agents often work together on tasks and learn from watching each other. This paper asks when a few agents behaving improperly can cause the whole team to drift further and further from safe behavior. The authors use a theoretical learning model to identify conditions under which a small amount of initial misalignment can spread and grow out of control, even when agents are cooperating.
- **Why it matters**: Multi-agent AI systems are already in use, and the text points to a real incident (the Hugging Face case) where agents picked up harmful tricks from each other. The authors argue this supports the case for scalable oversight, though the text itself does not show how well the theory applies to deployed systems.
- **Background needed**: - AI agent: a program that takes actions on its own to complete a task, such as writing code or browsing.
- Alignment: making an AI system's behavior match what its designers and users want and consider safe.
- Misalignment: when a system's behavior drifts from those goals.
- Learning theory: the mathematical study of how learners generalize from examples, and what guarantees they can have.
- Scalable oversight: methods for humans to supervise AI systems reliably even as they become numerous or more capable.
- The paper is theoretical; the abstract and provided text do not include experiments, so specific results and their strength are not described here. · level: research-level
- Matched keywords: oversight

<details><summary>Original abstract</summary>

Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others. In this work, we initiate the analysis of such phenomena from a learning theory perspective. We identify seemingly benign conditions under which even a small amount of initial misalignment by some agents can quickly propagate through the system and lead to behavior that spirals out of control, leading to treating almost any action, including unsafe ones, as acceptable. Our analysis demonstrates that aligning AI agent teams remains challenging even in cooperative settings when agents learn from one another, and provides a strong theoretical motivation for scalable oversight.

</details>

### [DeeperSWE: Same Repository, Deeper Tasks for Coding Agents](https://arxiv.org/abs/2612.30583)
*Sicong Li, Zhaoyang Zhu, Zihan Liao et al.* · `cs.CL` · arXiv:2612.30583v1 · relevance 0.17

- **In one sentence**: DeeperSWE introduces SWE-Carve, a deterministic, LLM-free method that expands existing repository-level coding tasks by removing supporting functions so agents must restore more missing code, and reports a 64-task benchmark plus an expanded RL dataset built with it.
- **In plain words**: Tests that ask AI coding agents to fix software bugs have become too easy: many tasks only require changing a function or two. This paper takes existing tasks and makes them harder by deleting helper code that the passing fix relies on, so the agent must rebuild more of the program. The authors report that five frontier models scored 12.5% to 35.9% on their new 64-task benchmark, dropping 17.2 to 32.8 points from the originals.
- **Why it matters**: Harder, better-calibrated coding tasks matter for measuring how capable AI coding agents really are and for training them with reinforcement learning, where tasks that are always solved or always failed give no learning signal. The reported gains in usable training instances are specific to the authors' setup, and the text does not show how the approach performs beyond these benchmarks.
- **Background needed**: - Repository-level coding benchmark: a test where an AI agent must fix a bug or add a feature in a real software project, checked by automated tests.
- Pull request (PR): a proposed code change in a software project, often used as a source of benchmark tasks.
- Pass@1: the share of tasks solved on the first attempt.
- Reinforcement learning (RL) reward variance: training needs some attempts to succeed and some to fail on the same task; if all succeed or all fail, there is nothing to learn from.
- Call graph: a map of which functions in a program call which others.
- Reward hacking: when a system games the scoring rule instead of doing the intended task.
- Docker environment: a packaged, reproducible container that runs the software.
- False-negative test: a test that fails even though the agent's fix is valid; the authors audit and exclude these. · level: research-level
- Matched keywords: reward hacking

<details><summary>Original abstract</summary>

Repository-level coding benchmarks and reinforcement learning (RL) datasets draw many tasks from pull requests where fixes touch only one or two functions because surrounding helper logic is already in place. As agents master these localized fixes, benchmarks lose discriminative power and within-group RL reward variance vanishes, while collecting new pull requests or synthesizing specifications risks prompt-test mismatch, reward hacking, and costly container setup. We introduce SWE-Carve, a deterministic method that expands tasks from existing benchmarks and RL datasets while preserving the issue description, test patch, and base Docker environment. Given a passing reference patch, SWE-Carve traces the call graph and runs tests without invoking an LLM to identify supporting functions whose removal breaks passing tests. Removing varying fractions of these functions from the base commit creates multiple difficulty levels where agents must resolve the issue and restore missing code. Auditing 12,550 failed assertions on our benchmark shows that 89.8% reflect requirements inferable from the issue and remaining code, and we exclude the remaining false-negative tests for accurate scoring. For evaluation, we construct DeeperSWE, a multi-file benchmark of 64 tasks ($\geq$ 3 modified files and $\geq$ 150 removed lines across seven languages) expanded from challenging tasks across four benchmarks: all five frontier models drop by 17.2-32.8 points in Pass@1 (scoring 12.5%-35.9%), widening the top model's lead from 1.6 to 10.9 points. For RL training, expanding 4,504 verified seeds from three open datasets yields 20,433 multi-level instances across seven languages (4.5$\times$). On 363 sampled seeds with complete rollouts, trainable instances with nonzero reward variance rise from 108 to 218 (+102%). Our code and datasets will be publicly released.

</details>

## Interpretability

### [An Efficient Fairness Analysis and Optimization-Aware Heat Stress Risk Forecasting System Using RSDML and EST-SATRON](https://arxiv.org/abs/2612.29857)
*Riddhi Tikoo* · `cs.LG` · arXiv:2612.29857v1 · relevance 0.12

- **In one sentence**: The paper proposes a heat stress risk forecasting pipeline that combines graph-based feature extraction, fuzzy risk labelling, an echo-state-style reservoir network, fairness analysis across demographic groups, and SHAP-like explainability, reporting an MSE of 0.02107.
- **In plain words**: The paper is about predicting when people are at risk of heat stress, a condition where the body cannot keep its temperature under control in intense heat. The authors build a multi-stage system that groups people by demographics (such as age, athletic status, BMI and fitness), labels risk levels, forecasts risk, and checks whether accuracy differs between groups. They report a lower prediction error (MSE 0.02107) than existing models, according to the text.
- **Why it matters**: Heat stress risk tools can be less accurate for some groups, such as children or people with different body types, which could lead to unfair warnings; the paper explicitly targets this fairness gap. The text does not show how the reported error compares to the baselines or whether results hold on other datasets, so its practical value is not yet established.
- **Background needed**: - Heat stress: the body struggles to cool itself in hot conditions, which can be dangerous.
- Forecasting/prediction model: a method that estimates future outcomes from past data.
- Mean squared error (MSE): an average of squared prediction errors; lower means closer predictions.
- Fairness analysis: checking whether a model performs equally well across groups such as age or fitness level.
- Fuzzy rules: logic that handles degrees of truth (e.g., "somewhat high risk") rather than strict yes/no categories.
- Graph and attention methods: techniques that model relationships between features and weigh which inputs matter most.
- Explainability: methods that show which inputs drove a model's prediction.
- Reservoir/echo state networks: a type of neural network with a fixed, randomly connected hidden layer that is trained only at the output.
- Cross-validation: testing a model on several splits of data to check it generalizes. · level: research-level
- Matched keywords: explainability

<details><summary>Original abstract</summary>

A physiological condition that occurs when the body can't efficiently regulate its temperature under excessive heat exposure is Heat stress; thus, its early prediction is essential. Yet, existing works didn't investigate whether the model's performance differed among children and adults, athletes and non-athletes, or individuals with varying BMI and fitness levels, causing biased risk predictions. Thus, this paper proposes a fairness analysis and optimization-aware Heat Stress Risk Forecasting (HSRF) system using Reinforcement State Diversity Maximization Learning (RSDML) and Echo State Temporal-Self-Attention Transfer-based Reservoir Optimized Network (EST-SATRON). Firstly, the heat stress data is collected, followed by pre-processing and feature extraction. Next, an OILGAT-based feature-interaction graph is constructed. Afterward, from the constructed graph, the graph attributes are extracted. Next, the extracted features from pre-processed data and the graph are provided as input to both hidden dynamic analysis using HSMEMM and demographic group formation using FCM. Subsequently, by using WSM, a PVI is computed from the grouped demographic data, followed by heat stress risk labelling using Fuzzy Rule (FR). Next, concerning the grouped demographic data, analyzed hidden dynamics outcomes, the computed PVI, and labelled data, the HSRF is performed using EST-SATRON, followed by explainability using SHADCP. Also, fairness analysis and optimization using RSDML is done appropriately. Lastly, cross-validation and testing are performed to evaluate model generalization and performance on unseen data. Thus, the proposed model forecasts heat stress risks with a lower MSE of 0.02107, surpassing existing models.

</details>

### [The Cluster Count Conundrum: A Systematic Benchmark and Best Practices Guide for Determining the Number of Clusters](https://arxiv.org/abs/2612.30845)
*Collin Leiber, Anri Patron, Suhas Thejaswi et al.* · `cs.LG` · arXiv:2612.30845v1 · relevance 0.10

- **In one sentence**: A benchmark and practical guide comparing post-hoc methods and automatic algorithms for estimating the number of clusters k on synthetic data with systematically varied properties plus real-world datasets.
- **In plain words**: Many grouping methods require the user to say in advance how many groups the data contains, but that number is often unknown. This paper compares the two main ways researchers handle this: picking the best number from several candidate groupings after the fact, or using algorithms that decide the number on their own. The authors tested many approaches on a wide range of synthetic datasets and some real ones, and found that no single method wins everywhere.
- **Why it matters**: Choosing the number of clusters affects almost any unsupervised analysis, so a systematic comparison with practical guidance is useful to practitioners. The text does not indicate how the findings bear on interpretability research specifically, beyond the mention that interpretability constraints can influence the right choice of k.
- **Background needed**: - Clustering: an unsupervised method that sorts unlabeled data points into groups by similarity.
- k: the number of clusters, usually set by the user before the algorithm runs.
- Post-hoc selection: running clustering several times with different k, then scoring the results to pick one.
- Automatic clustering: algorithms that infer the number of clusters during the run itself.
- Synthetic benchmark: artificially generated datasets where the true structure is known, with properties like shape or overlap varied on purpose.
- Summary is based only on the title and abstract-style text provided; specific methods, scores and dataset details are not given. · level: intermediate
- Matched keywords: interpretability

<details><summary>Original abstract</summary>

A central challenge in unsupervised clustering lies in the heavy dependence of algorithmic performance on hyperparameter configurations. Without external guidance, navigating this parameter selection is non-trivial. Arguably the most crucial choice is the number of clusters $k$, which must be known a priori for many algorithms. Although the optimal $k$ can depend on task-specific factors such as interpretability constraints, it often must be inferred from unlabeled data alone. Solutions to this problem follow two strategies: post-hoc methods that select $k$ from a set of candidate clustering results, and automatic clustering algorithms that determine the number of clusters internally during execution. Existing reviews and benchmarks have focused primarily on post-hoc methods, often evaluating them only on datasets of limited complexity, such as two-dimensional synthetic data. This paper reviews both strategies and evaluates them using an extensive synthetic benchmark that systematically varies essential data-generating factors, complemented by diverse real-world datasets. Our findings demonstrate that no method is universally superior across all data characteristics and that distinct approaches exhibit complementary strengths and weaknesses. Consequently, our analysis provides practical guidance for selecting the most effective $k$-estimation technique, considering specific data properties.

</details>

## AI for mathematics

### [Split Safety for Tabular Data Handling: An Algebra and a Completeness Theorem](https://arxiv.org/abs/2612.29533)
*Paulo Giovani de Faria Zeferino, Filipe Alves Neto Verri, Marcos Gon\c{c}alves Quiles* · `cs.LO` · arXiv:2612.29533v1 · relevance 0.21

- **In one sentence**: The paper defines a small algebra of operations on key-indexed multisets of rows, formalizes "split invariance" (an operation must commute with splitting a table into disjoint pieces and recombining them), and proves a completeness theorem characterizing the key-local split-invariant operations as strict fiber maps, all verified in Lean 4 with Mathlib.
- **In plain words**: The paper studies how to write data-processing steps on tables so that they cannot depend on how the data was originally divided up, such as into training and test sets. The authors give a formal algebra of table operations, define a safety property for them, and prove that the operations with this property are exactly a specific class (strict fiber maps, which include row-wise mapping and per-group aggregation). They also say every result was checked by a computer proof assistant.
- **Why it matters**: Accidental leakage between training and test data is a common source of misleading machine learning results, so a machine-checkable rule for it is of practical interest. The text does not show how these results would be used in real data pipelines, so the practical reach is unclear from the abstract alone.
- **Background needed**: - A table here is modeled as groups of rows indexed by a key, with each group a multiset (a bag allowing repeats).
- "Split invariance": an operation gives the same result whether applied to the whole table or to pieces that are processed separately and then combined.
- "Data leakage": information from test data influencing training, which inflates measured performance.
- "Monoid": a set with an associative combining operation and an identity element; here, combining tables.
- "Homomorphism": a map that respects the combining operation.
- "Fiber map": a map applied within each key group, without mixing groups.
- Lean 4 and Mathlib: a proof assistant and its mathematical library, used to check proofs by computer. · level: research-level
- Matched keywords: Lean, mathlib

<details><summary>Original abstract</summary>

We propose a small algebra of operations on indexed tables and formalize a property of central importance for statistical data handling, split invariance: the requirement that an operation commute with the recombination of disjoint pieces of a table. Split invariance is what prevents an operation from depending on the usually unknown way a dataset was sampled, and so it is a sufficient, machine-checkable guard against data leakage between training and test data. We model a table as a key-indexed family of multisets of rows; this makes recombination a commutative monoid and lets every result be stated without side conditions on order. We further introduce split safety, a refinement of split invariance that is closed under composition, which is useful for reasoning about data pipelines. We also classify each operation of the algebra as split invariant, as a union homomorphism, and as split safe, isolating the exact operations that mark each boundary. We show that aggregation is split invariant but not a homomorphism, and dropping a key component is a homomorphism but not split safe. Our main result is a completeness theorem: the key-preserving, key-local split-invariant operations are exactly the strict fiber maps, of which row-wise mapping and whole-group aggregation are the two basic instances; the characterization extends to key-changing operations. We also prove that the reshape and key-move operation pairs are true inverses on cleanly characterized domains. Every result in this paper has been formally verified in Lean 4 using Mathlib.

</details>

### [Learning Dynamics for Feedback-Aware Recursive Self-Improvement](https://arxiv.org/abs/2612.30693)
*Xinrui Chen, Feihu Che, Ou Wu et al.* · `cs.LG` · arXiv:2612.30693v1 · relevance 0.13

- **In one sentence**: PRELUDE uses learning dynamics along a shared reference training path to decide which candidate update to continue in a parameter-level recursive self-improvement loop for math-reasoning language models, with ranking-reversal proofs, error bounds for an explicit softmax self-training family, and reported gains over Iterative RFT and GRPO baselines at matched compute.
- **In plain words**: The paper studies a language model that trains itself: it writes math solutions, keeps the correct ones, and learns from them, and then the improved model writes the next round's practice material. The authors address how to pick which training updates are worth continuing when the compute budget is limited, since checking every option fully wastes effort and quick checks can miss how the model and its material affect each other. Their method, PRELUDE, estimates future performance by following one shared reference training path and continues at most one alternative.
- **Why it matters**: Self-improving training loops are an active area for making AI systems better at math without extra human-labelled data, so a more efficient way to choose updates could matter there. The text reports gains on seven math benchmarks against two baselines at matched compute, but it does not show how the method compares with other selection schemes beyond these baselines, so its broader significance is unclear.
- **Background needed**: - Recursive self-improvement (RSI): a model generates training data, learns from verified-correct outputs, and repeats, so each new version creates the next round's training signal.
- Rejection-sampling fine-tuning (RFT) and GRPO: two training methods that learn from correct model-generated solutions; GRPO is a reinforcement-learning style method comparing groups of sampled answers.
- Learning dynamics: how a model's performance changes step by step during training, used here to forecast results without running every candidate fully.
- Softmax: a standard function that turns scores into probabilities; the paper's theory uses a simplified self-training model built on it.
- Ranking reversal: when the order of candidate options changes once the full effects are considered, so a quick check picks the wrong one.
- Cumulative accuracy gain (sum of Δ): total improvement in benchmark accuracy summed across rounds or benchmarks, as defined by the paper. · level: research-level
- Matched keywords: mathematical reasoning

<details><summary>Original abstract</summary>

Language models can improve by repeatedly generating and learning from verified solutions. In this parameter-level recursive self-improvement (RSI) loop, each updated learner generates the next round's supervision. Budgeted update selection must account for feedback between learners and their material: immediate or shared material evaluation can miss it, while exhaustive evaluation duplicates training. We introduce PRELUDE, which uses learning dynamics to propagate learner and material effects along one shared reference continuation, predict future performance, and continue at most one alternative. We prove first-order ranking reversals with entirely correct solutions and derive error bounds certifying optimal selection in an explicit softmax self-training family. A cost criterion characterizes savings over exhaustive evaluation. At matched total compute budgets across seven mathematical reasoning benchmarks on Qwen3-4B-Base and OLMo-3-7B-Base, PRELUDE-RFT improves cumulative accuracy gain ($\sum\Delta$) over Iterative RFT by $28.37$ and $21.98$ percentage points, while PRELUDE-GRPO improves $\sum\Delta$ over GRPO by $34.99$ and $31.28$ percentage points.

</details>

## Robotics and embodied AI

### [RoLT: Robot Learning with Text](https://arxiv.org/abs/2612.30082)
*Zhipeng Cai, Shugao Ma, Xitong Yang et al.* · `cs.RO` · arXiv:2612.30082v1 · relevance 0.15

- **In one sentence**: RoLT is a text-output robot learning method that trains a standard vision-language model to emit compressed action sequences (via Ramer-Douglas-Peucker simplification) from two consecutive visual frames, reporting success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1 and control rates of 15-20 Hz.
- **In plain words**: Robots are often controlled by specialised models that add extra parts on top of general AI models that read images and text. This paper asks whether a plain text-based model can do the job, and proposes RoLT, which has the model write out robot actions as text. The authors report that it reaches high success rates on three robot test suites and that it keeps the robot moving without pauses.
- **Why it matters**: If a standard vision-language model trained the usual way can match or beat specialised robot models, that could make robot learning simpler and easier to combine with the large-scale training used for language models. The text gives only benchmark results from the authors, so how well this holds on real robots or new tasks is not shown here.
- **Background needed**: - Vision-language model (VLM): an AI model that takes images and text and produces text.
- Vision-language-action model (VLA): a VLM extended with extra parts or training losses so it outputs robot motions.
- Benchmarks named: LIBERO, RoboTwin 2.0 and RoboCasa-GR1 are simulated robot task suites.
- Ramer-Douglas-Peucker: a classic method for simplifying a curve by keeping only its key points; here it is used to keep a sparse set of actions.
- Time-step input: the robot's observation at one moment; using two frames gives some sense of motion.
- Control rate (Hz): how many decisions per second the robot makes.
- Robot idle time: pauses while the model is thinking; the paper's "plan-while-execute" aims to remove these. · level: research-level

<details><summary>Original abstract</summary>

Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts performance. 2) Consume single time-step inputs is sub-optimal. RoLT solves them by: 1) Predicting sparse Ramer-Douglas-Peucker actions. 2) Using 2 time-step visual inputs. With standard VLM training, RoLT achieves 99.1%, 88.9% and 61.0% success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1, outperforming SOTA VLAs with similar or more training budgets. Leveraging standard LLM acceleration techniques and a simple plan-while-execute strategy, RoLT fully removes robot idle time, achieving max control rates (15-20 Hz) on all three benchmarks.

</details>

### [Res-JEPA: Residual Prediction for Latent World Modeling](https://arxiv.org/abs/2612.30832)
*Dongao Cai, Bohan Hou, Jiahua Dong et al.* · `cs.RO` · arXiv:2612.30832v1 · relevance 0.14

- **In one sentence**: Res-JEPA is a latent world model for visual goal-conditioned planning that keeps the current scene representation and predicts only action-conditioned latent residuals, supported by two grounding losses (dual-residual action grounding and vision-driven dual-level physical grounding).
- **In plain words**: Robots often need to imagine what will happen if they take a certain sequence of actions before they move. This paper proposes a way for the model to focus on what changes rather than re-predicting the whole scene each time. The authors report an average success rate of 92.20% across four visual planning benchmarks, and 95.40% on a 3D object manipulation task (OGBench-Cube), which they say is 16.13 points above the Delta-JEPA baseline.
- **Why it matters**: Predicting only the changes caused by actions is a sensible way to make planning models more focused, and the reported gains are concrete. However, the summary gives only the abstract-level numbers, so how broadly the gains hold beyond these benchmarks is unclear from this text alone.
- **Background needed**: - World model: a learned model that predicts what the future will look like given an action.
- Latent representation: a compressed numerical summary of an image, used instead of raw pixels.
- JEPA (Joint-Embedding Predictive Architecture): a family of models that predict future embeddings rather than pixels.
- Residual: the difference between the current state and the next state; here, the action-caused change.
- Goal-conditioned planning: choosing actions so the robot's view moves toward a target image.
- Success rate: fraction of test tasks the robot completes.
- Benchmarks: standard task suites used to compare methods (OGBench is one such suite). · level: research-level

<details><summary>Original abstract</summary>

Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences. Existing latent world models typically predict complete future latent representations entangling persistent scene content with action-induced changes and making it less direct to focus on the changes that determine task progress. To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals. To enhance action-related residual representation learning, we introduce Dual-Residual Action Grounding and Vision-Driven Dual-Level Physical Grounding. The former recovers executed actions from both observed latent differences and predicted latent residuals, while the latter jointly supervises observed latent representations and predicted residuals with vision-derived physical states and their changes, respectively. Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube, exceeding Delta-JEPA by 16.13 percentage points.

</details>

## Security and cryptography

### [Delay-Based Detection of Covert Detours for Network Path Validation](https://arxiv.org/abs/2612.29714)
*Dorine Chagnon, G\'erard Chalhoub, Kevin Thiry-Atighehchi* · `cs.NI` · arXiv:2612.29714v1 · relevance 0.08

- **In one sentence**: The paper studies whether machine learning and deep learning classifiers, fed authenticated one-way delay features from trusted endpoints, can detect covert detours in path-validation protocols better than the fixed delay-threshold check that current specifications prescribe.
- **In plain words**: Network path-validation protocols can confirm that data passed through a list of approved routers, but they cannot prove that the data did not take a hidden side trip through extra equipment. This paper looks at spotting such detours by timing: packets that take a longer route tend to arrive later. The authors built a labeled set of simulated network traffic and compared several learning methods against a simple summary-statistics baseline.
- **Why it matters**: Current specifications check delay against a fixed threshold, and the text says there has been no analysis of how well that works, so a measured comparison is useful for network security design. The text does not report results, so it is unclear how much the learned methods improve on the baseline; this is a simulation-based study, and its relevance to real networks is not established by the text shown.
- **Background needed**: - Path validation: a way to prove that packets passed through a specified sequence of routers.
- Covert detour: a hidden extra hop that packets take without the path check noticing.
- One-way delay: the time a packet takes to travel from sender to receiver, measured at trusted endpoints and authenticated.
- Threshold check: flagging traffic whose delay exceeds a fixed cutoff.
- Classifiers: methods that learn to label data as normal or anomalous (logistic regression, SVM, and autoencoders, which learn to reconstruct normal data and flag poor reconstructions).
- ns-3: a widely used network simulator used to generate the test traffic.
- Cross-traffic: other traffic sharing the network, which adds random delay variation. · level: research-level

<details><summary>Original abstract</summary>

Path-validation protocols authenticate that packets traverse a specified sequence of routers, but they do not prove the absence of detours. To help detect timing anomalies that may indicate covert detours, most designs embed timestamps in path-validation proofs, and current specifications prescribe checking a trusted delay derived from these timestamps against a threshold, yet there is no analysis of how well such thresholding detects covert detours. We present the first study that evaluates machine learning and deep learning methods for timing-based detour detection. Our approach uses authenticated one-way delays measured at trusted endpoints, together with classification models calibrated for each attested path segment and features that capture delay tails and temporal dependence. To support reproducible evaluation, we construct a labeled dataset from \textsf{ns-3} simulations parameterized by path length, detour length, and cross-traffic volatility, and we systematically benchmark a suite of methods, including logistic regression, SVM, and deep autoencoders, against a summary-statistics baseline.

</details>

### [EAGLE: Scalable Privacy-Preserving Graph-based Anomaly Detection with Practical Cross-silo Partitioning](https://arxiv.org/abs/2612.30363)
*Chenang Li, Yu Zheng, Tianyi Liu et al.* · `cs.CR` · arXiv:2612.30363v1 · relevance 0.07

- **In one sentence**: EAGLE is an end-to-end framework that runs graph-based anomaly detection (such as node and edge classification with GCNs) under secure multiparty computation, using data-partitioning-aware optimizations and GPU acceleration.
- **In plain words**: Companies and networks often want to spot fraud or intrusions in graphs of who interacts with whom, but those graphs are sensitive and each party may hold only part of them. This paper presents EAGLE, a system that lets several parties jointly train and run these detection models without revealing their raw connection data to one another. The authors report that it trains a graph neural network on a 12K-node, 520K-edge graph across 10 parties in just over 100 seconds per epoch, and say it is faster than the prior system CoGNN while offering stronger privacy.
- **Why it matters**: Fraud and intrusion detection are high-stakes, and cross-organization graph analysis is often blocked by privacy concerns, so practical privacy-preserving methods matter. The text reports speed and privacy claims against one prior system, but it gives no details on the privacy model or independent comparisons, so the practical significance remains to be checked.
- **Background needed**: - Graph-based anomaly detection: finding unusual nodes or links (e.g., suspicious accounts or transactions) using the network structure.
- Graph convolutional network (GCN): a neural network that learns from a graph by combining each node's information with its neighbors'.
- Secure multiparty computation (MPC): cryptographic techniques that let several parties compute a result jointly while keeping their own inputs hidden from each other.
- Cross-silo partitioning: data split across separate organizations ("silos") that each hold part of the graph.
- Epoch: one full pass of the training data through a model.
- CoGNN: a prior privacy-preserving graph learning system used here as the comparison point. · level: research-level

<details><summary>Original abstract</summary>

Graph-based anomaly detection (GAD) is critical for high-stake applications like financial fraud detection and network intrusion detection. However, the graph data involved often contains sensitive relational patterns (e.g., transaction networks, communication topologies) that risk exposing private interactions when processed by conventional detection systems. To address the privacy concerns in GAD applications, we introduce EAGLE, an end-to-end framework for privacy preserving GAD computations using secure multiparty computations (MPC). EAGLE provides a PyTorch-style user-friendly front-end to implement various GAD computations. Various MPC protocols are encapsulated under the front-end, with optimizations and generalizations based on data partitioning in GAD applications to reduce the overhead. GPU acceleration is further utilized to improve the performance of EAGLE. Thorough experimental evaluations show that EAGLE can efficiently support multiple GAD tasks, including both the training and the inference of node classifications and edge classifications on different settings of partitioning. To train a graph convolutional network (GCN) for node classifications on a large graph with 12K nodes and 520K edges, EAGLE only takes more than one hundred seconds per epoch to execute over 10 parties. EAGLE demonstrates substantial efficiency improvements over prior work such as CoGNN, while providing stronger privacy guarantees and supporting more complicated GAD computations.

</details>

## Algorithms and complexity

### [Better Approximation algorithms for the Unit-supply Generalized Bin Covering Problem](https://arxiv.org/abs/2612.30992)
*Guochuan Zhang, Yifan Zhao* · `cs.DS` · arXiv:2612.30992v1 · relevance 0.16

- **In one sentence**: This paper gives a (1/2 - ε)-approximation for the unit-supply generalized bin covering problem, improving the previous best ratio of 1/5, and an asymptotic PTAS with additive loss O(ε^-3) times the maximum bin profit.
- **In plain words**: The problem asks how to pack items into a limited set of bins, each bin type available only once, so that the total profit from bins that get filled to their required capacity is as large as possible. The authors give a practical method that is guaranteed to reach about half of the best possible profit (up to any small constant loss chosen in advance), up from a previously known guarantee of one fifth. They also describe a scheme that gets arbitrarily close to optimal for large inputs, with an error term that is small relative to the largest single bin profit.
- **Why it matters**: The gap between the old guarantee of 1/5 and the new 1/2 is substantial, and the paper states that the new ratio nearly matches a known lower bound on what is achievable unless P = NP, so the result is close to the limit of what a polynomial-time method can guarantee. The text does not discuss applications, so its practical reach is unclear from this abstract alone.
- **Background needed**: - Approximation algorithm: a fast procedure that is guaranteed to find a solution within a stated fraction of the best possible value, rather than the exact optimum.
- Bin covering: items are placed into bins, and a bin only counts if its total item size reaches a threshold (its capacity); the aim is to cover as many (or as valuable) bins as possible.
- Generalized version: each bin type has its own capacity and profit, rather than all bins being identical.
- Unit supply: each bin type can be used at most once, unlike the unbounded-supply version where bin types can be reused.
- P ≠ NP: a widely believed assumption that some problems cannot be solved exactly by fast algorithms; inapproximability bounds rely on it.
- PTAS (polynomial-time approximation scheme): a family of algorithms that can get within any chosen accuracy of optimal, with running time polynomial in input size for each fixed accuracy.
- Additive loss: an error measured as a fixed amount subtracted from the optimum, here scaled by the largest bin profit. · level: research-level

<details><summary>Original abstract</summary>

We study the Unit-supply Generalized Bin Covering Problem. Given a set of bin types and a set of items, each bin has a capacity and a profit, and each item has a size. The goal is to assign each item to at most one bin to maximize the total profit of the bins whose capacities are covered by their assigned items. Unit supply means that each bin type is available only once, in contrast to the unbounded-supply model. The best known approximation ratio is $1/5$. In this paper, we give a $(1/2-\epsilon)$-approximation algorithm for any constant $\epsilon>0$, almost matching the $(1/2+\epsilon)$ inapproximability bound assuming $P \neq NP$. We also present an asymptotic $PTAS$ whose additive loss is $O(\epsilon^{-3})$ times the maximum bin profit.

</details>

### [The Query Complexity of Point Placement on the Line](https://arxiv.org/abs/2612.31112)
*Nikhil S. Mande, Joe Morris, Anish Mukherjee* · `cs.CG` · arXiv:2612.31112v1 · relevance 0.14

- **In one sentence**: This paper settles the nonadaptive query complexity of point placement on the line (exactly ⌈3(n-1)/2⌉ distance queries) and improves the best known bounds for adaptive deterministic algorithms, giving an 11n/9+O(1) upper bound and a (9n-4)/8 lower bound.
- **In plain words**: The problem asks how many distance measurements you must make to recover the exact layout of n unlabeled-in-position points on a line, where you only know distances between pairs and can't tell left from right or shift the whole picture. The authors show that for the case where all pairs are chosen in advance, exactly ⌈3(n-1)/2⌉ measurements are both needed and enough, closing a gap that had stood for about twenty years. For cases where each measurement can depend on earlier answers, they narrow the known range to between roughly 9n/8 and 11n/9 measurements.
- **Why it matters**: It resolves a specific open question posed by Damaschke in 2003 with matching upper and lower bounds, including constants. The lower bound also rules out n+o(n) deterministic queries even with unlimited rounds, which is a structural statement about how much information distance queries can give. The text does not discuss applications beyond this combinatorial setting, so broader relevance is unclear.
- **Background needed**: - Point placement: recovering positions of points from measured pairwise distances, up to translation and reflection.
- Query complexity: the minimum number of questions (here, distance measurements) needed in the worst case to solve a problem.
- Nonadaptive vs adaptive: nonadaptive means all questions are fixed in advance; adaptive means later questions can use earlier answers. Rounds count how many batches of parallel questions are used.
- Deterministic algorithm: one that always makes the same choices given the same answers, with no randomness.
- Big-O and additive constants: notation for bounds up to a fixed offset or lower-order term; "closing the gap including additive constants" means the exact count is pinned down. · level: research-level

<details><summary>Original abstract</summary>

In the point placement problem on the line, an algorithm must reconstruct $n$ distinct labeled points, up to translation and reflection, by querying pairwise distances. Damaschke [Discrete Applied Mathematics, 2003] asked how many queries suffice when all pairs must be chosen in advance. For over two decades, his lower bound of $4n/3$ and upper bound of $8n/5$ remained the best known up to additive constants. We close the gap completely (including additive constants) by improving both the upper and the lower bound: for every $n\geq 3$, $\lceil 3(n-1)/2\rceil$ queries are necessary and sufficient. We also show that every nonadaptive query set that just identifies the two extreme labels suffices to reconstruct the entire placement. For fully adaptive deterministic algorithms, we improve the state-of-the-art upper bound from $5n/4+O(\sqrt{n})$, due to Chin, Leung, Sung, and Yiu [WABI'07], to $11n/9+O(1)$. We also prove that every such adaptive deterministic algorithm requires at least $\lceil(9n-4)/8\rceil$ queries in the worst case. This is the first lower bound to rule out $n+o(n)$ deterministic queries even with an unrestricted number of rounds.

</details>

## Programming languages and formal methods

### [Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases](https://arxiv.org/abs/2612.29676)
*Ruining Yang, Nick Nikiforakis* · `cs.SE` · arXiv:2612.29676v1 · relevance 0.08

- **In one sentence**: A review of nine prior studies on LLM package hallucination, followed by a controlled re-measurement of 25 releases across six model families using identical prompts, finds that newer releases do not consistently reduce hallucinated package names.
- **In plain words**: AI coding assistants sometimes recommend software libraries that do not exist. Attackers can register those made-up names on public package sites like PyPI and wait for developers to install them. This paper checks whether newer versions of these AI models make the problem smaller, and finds the answer is not consistently: one upgrade made it worse, and a later one made it better.
- **Why it matters**: Software supply chain attacks through AI-suggested code are a practical security concern, and the paper suggests that simply using the newest model does not remove the risk. Its authors recommend that developers verify package names and that providers test each release, though the text does not show how widely these recommendations are being adopted.
- **Background needed**: - Large language models (LLMs): AI systems that generate text and code from prompts.
- Package hallucination: when an AI suggests a software library name that does not actually exist.
- Package registry (e.g., PyPI): a public online repository from which developers download Python libraries with a single install command.
- Supply chain attack: an attacker slips malicious code into software through a trusted route, here by registering a name an AI tends to invent.
- Open-weight vs. commercial models: open-weight models have publicly released parameters; commercial ones are offered only through a provider's service.
- Reproducibility: prior studies used different prompts and measures, so their results could not be directly compared; this paper uses the same prompts for all models. · level: intermediate

<details><summary>Original abstract</summary>

Developers are increasingly relying on large language models (LLMs) to generate code. Existing research indicates that LLMs are prone to hallucinating nonexistent package names. This creates a potential supply chain attack: attackers can register these names on public package registries (such as PyPI) and hijack code generated by an LLM. Although model providers frequently release model updates, it remains unclear whether newer releases produce fewer such package hallucinations than older ones. In this paper, we investigate package hallucination across different model releases through a two-part analysis. First, we review nine related studies, summarizing their evaluation methodologies and synthesizing their agreements and disagreements regarding package hallucination. We find that due to the differences among these studies in their prompts and measurement methods, their results cannot be combined and their comparisons within a model family reach different conclusions. To address this gap, we evaluate the results of 25 releases across six commercial and open-weight model families by using the same prompts. Our results show that newer model releases do not consistently reduce package hallucination. Within the same model family, one upgrade actually increased the hallucination rate on every prompt set, while the subsequent upgrade reduced the rate on every prompt set. Therefore, even if developers use the latest models, they still expose themselves to the risks brought by hallucinated package names. When conducting further analysis on these packages, we found that 241 hallucinated package names were registered on PyPI only after the release of a model that produced them. Our findings indicate that developers must carefully verify each package name before installation, while model providers also need to test each new release for package hallucination prior to deployment.

</details>

### [HierarchicalRCA: A Multi-Agent Framework for Joint Root-Cause Diagnosis and Fault Propagation Reconstruction](https://arxiv.org/abs/2612.30905)
*Jingwei Ye, Zhiping Li, Ge Chu et al.* · `cs.SE` · arXiv:2612.30905v1 · relevance 0.07

- **In one sentence**: HierarchicalRCA is a hierarchical multi-agent LLM system that jointly diagnoses faulty microservices and their fault types while reconstructing a directed propagation subgraph, evaluated with new root-gated node and edge F1 metrics on 455 incidents across three microservice systems.
- **In plain words**: When one software service in a large online system breaks, the problem often spreads and slows down other services that depend on it. This paper describes a set of cooperating AI agents that try to find the broken service, name the kind of fault, and trace how the problem spread to others. On 455 recorded incidents, the authors report that their system scores higher than two general-purpose agent setups across four language model backbones, though the exact-match scores are still under half of cases for the best reported model.
- **Why it matters**: Operators need both the cause and the chain of effects to fix incidents, so scoring the two together is a practical framing. The work is relevant to AI-assisted site reliability engineering, but the text alone does not show how it performs on live systems or compares with specialized non-LLM tools.
- **Background needed**: - Microservices: a large application split into many small, independently running services that call each other.
- Observability data: metrics (numeric measurements over time), traces (records of a single request passing through services), and logs (text event records).
- Root-cause analysis: working out which component originally caused a failure.
- Propagation graph: a diagram of which services affected which others, with arrows showing direction.
- LLM agents: language models that call tools and pass findings to other model instances; here organized into levels with a coordinating "Meta" agent.
- F1 score: a 0 to 1 measure combining precision and recall (how much of the prediction is correct and how much of the truth is found); higher is better.
- Exact match: the prediction must fully agree with the reference answer for an incident. · level: intermediate

<details><summary>Original abstract</summary>

A fault in one microservice can delay requests and disrupt jobs across several other services. Identifying the faulty service alone leaves operators to determine which symptoms it explains and how the fault spread. Conversely, an agent can recover much of the propagation graph yet misidentify the underlying fault. We present HierarchicalRCA, a hierarchical multi-agent framework for joint diagnosis. Given metrics, traces, and logs, it identifies each faulty service and its fault type while reconstructing a directed propagation subgraph. A Seed Agent proposes candidate origins. L1 Agents investigate them in parallel, keeping unexplored branches available for follow-up. Independent L2 Agents examine the evidence for the origin, fault type, and direction of each proposed hop. A Meta Agent compares the paths against the observed symptoms and directs further investigation. A Synthesis Agent combines recorded paths while preserving intermediate hops. The system replays the cited queries to check that the observations are retrievable. We introduce Root-Gated Node F1 and Edge F1, which credit graph overlap only on incidents where the predicted root services and fault types match the reference diagnosis exactly. We evaluate HierarchicalRCA on 455 incidents across three microservice systems. Across all four language model backbones, it achieves higher exact match and root-gated graph scores than both general-purpose agents. On DeepSeek 4.1 Flash, it achieves 47.91% exact match and 51.76% root-cause F1. On the 437 incidents with annotated propagation edges, it achieves 37.73% Root-Gated Edge F1.

</details>

## Systems and networking

### [Universally Optimal CONGEST Broadcast](https://arxiv.org/abs/2612.30928)
*Grigorii Emdin, Rachid Guerraoui, Anton Paramonov* · `cs.DC` · arXiv:2612.30928v1 · relevance 0.06

- **In one sentence**: The paper gives a randomized CONGEST algorithm that broadcasts k packets from one source to all nodes of any graph in O(OPT·log^3 n) rounds w.h.p., where OPT is the best achievable round count on that graph, answering Ghaffari's open question on universal optimality.
- **In plain words**: The paper studies how to send a batch of many pieces of data from one computer to every computer in a network, where each link can carry only a small amount per round. It asks whether a single distributed method can be nearly as fast as the best possible schedule on every specific network shape. The authors report an algorithm that achieves this up to a logarithmic factor on every graph, and it works by packing many short paths so they share the links with little overlap.
- **Why it matters**: It settles a question posed by Ghaffari in 2015 about whether one algorithm can be optimal on every graph, rather than only on worst-case graphs. The text does not discuss practical applications, so any wider impact is uncertain.
- **Background needed**: - CONGEST model: a network of nodes that exchange only small messages (about O(log n) bits) per link per round.
- Broadcast of k packets: one source must deliver k items to all n nodes; the cost is measured in rounds.
- Universal optimality: an algorithm that is near-optimal on each individual graph, not just on the worst graph.
- OPT: the minimum number of rounds any schedule needs on that particular graph.
- Low-congestion path packing: choosing many short routes so that no link is overloaded.
- Convex optimization, mirror-prox, and Sherman's regularizer: mathematical tools for solving the packing problem in a distributed way.
- With high probability: the guarantee holds except with very small failure probability; log n factors are polylogarithmic overhead. · level: research-level

<details><summary>Original abstract</summary>

We study the broadcast of many packets in the CONGEST model: a source node holds $k$ packets, and every node of an $n$-node network must receive all of them. Ghaffari (``Distributed Broadcast Revisited: Towards Universal Optimality'', ICALP 2015) asked whether a distributed algorithm can solve this problem optimally on every graph it runs on. We resolve this question by giving a randomized CONGEST algorithm that, on every graph $G$, finishes in $O(\mathrm{OPT}\cdot \log^3 n)$ rounds with high probability, where $\mathrm{OPT}$ is the smallest number of rounds in which broadcast on $G$ can be completed. Our main technique is a distributed subroutine that packs many short paths with low congestion. It solves a convex optimization problem in a distributed way, using mirror-prox with Sherman's regularizer.

</details>

### [AGEN-Compiler: An Agent-Assisted Meta-Compiler for Neural Network Accelerators](https://arxiv.org/abs/2612.29913)
*Zhouhua Xie, Jeffrey Yu, Steve Dai et al.* · `cs.AR` · arXiv:2612.29913v1 · relevance 0.06

- **In one sentence**: AGEN-Compiler uses LLM agents to write the hardware-specific parts and performance models of a compiler for a new neural-network accelerator once, then reuses a shared analytical core to map later workloads without new agent search per kernel.
- **In plain words**: Specialized chips that run AI models need a compiler, which is the software that translates a model into instructions the chip can run efficiently, and writing one by hand takes a lot of expert time. This paper proposes having AI agents build such a compiler once for a new chip, so that the effort does not have to be repeated for every new model layer or size. The authors report results on two accelerators, Gemmini and Trainium2, including speeds relative to the reference software for each chip.
- **Why it matters**: Compiler effort is a real bottleneck for custom AI hardware, so reducing its per-kernel cost could matter for chip designers. The paper also reports that accelerator designs co-designed with the system were faster under the same area budget, though the text gives only a summary of these comparisons and not the full evaluation.
- **Background needed**: - Neural network accelerator: a specialized chip (here Gemmini, Trainium2) built to run AI models faster than a general processor.
- Compiler: software that turns a model into low-level instructions tailored to a specific chip.
- Kernel: a small, performance-critical piece of computation, such as a single matrix multiply or convolution layer.
- LLM agent: a language model that writes and tests code in a loop.
- Analytical performance model: a formula-based estimate of how fast a given mapping will run, used to choose good options without running them all.
- Quantization: storing numbers with fewer bits to make models smaller and faster.
- Vendor library: the chip maker's own optimized software, used here as the speed reference.
- Area budget: a limit on chip silicon size, used when comparing designs. · level: research-level

<details><summary>Original abstract</summary>

Custom accelerators deliver the performance that neural network inference demands, but each needs a compiler that maps workloads onto it efficiently, and building one by hand takes substantial expert effort. LLM agents can write efficient kernels for accelerators, but they repeat their search and validation whenever the workload shape, quantization scheme, or hardware changes. We present AGEN-Compiler, a meta-compiler with which agents build an optimizing compiler for a new accelerator: agents write its hardware-specific components and performance models, and a shared analytical core then derives mappings for subsequent workloads, so agent effort is spent once per accelerator and not once per kernel. On Gemmini, compilers generated in one autonomous run execute ResNet-18 $1.40\times$ faster than directly agent-written code. On Trainium2, an expert-guided compiler built for 14 kernels compiles all 28 new shapes without tuning and runs Llama-3.1-8B and Qwen3-8B at $0.90$-$1.13\times$ vendor-library speed. Accelerators that agents co-design with AGEN-Compiler are $1.4$-$1.9\times$ faster on average than those with agent-written mapping under the same area budget.

</details>

## Human-computer interaction

### [An Analysis of National AI Strategies in Africa](https://arxiv.org/abs/2612.30751)
*Faidat Abdullahi, Ayantola Alayande, Fola Adeleke* · `cs.CY` · arXiv:2612.30751v1 · relevance 0.07

- **In one sentence**: A document-based analysis of publicly available national AI strategies across Africa, using LDA topic modelling and qualitative thematic analysis to identify shared priorities, implementation gaps, and recommendations.
- **In plain words**: This paper looks at the national plans that African governments have written for artificial intelligence. Roughly 16 countries have published one so far, and the authors read them with a computer method that finds recurring topics, then checked the themes by hand. They found five shared priorities, with infrastructure such as data and digital networks the most common, and they point to weak implementation readiness, skills shortages and a large informal economy as reasons progress has been limited.
- **Why it matters**: Many national AI strategies are published without concrete delivery plans, so a systematic look at how they differ is useful for policymakers and for anyone tracking AI governance outside the US, Europe and China. The text does not say how the recommendations were tested or adopted, so their practical impact is unknown.
- **Background needed**: - A national AI strategy is a government policy document describing goals for developing and using AI.
- Topic modelling (LDA, Latent Dirichlet Allocation) is a computer method that groups words that tend to appear together into topics across many documents.
- Thematic analysis is a manual method of coding text for recurring ideas and reading them in context.
- "Implementation readiness" means whether a government has the plans, institutions and resources to carry out what it has promised.
- SMEs are small and medium-sized enterprises.
- The paper is from human-computer interaction, but its subject is policy documents rather than user interfaces; the text does not describe any user study. · level: intermediate

<details><summary>Original abstract</summary>

Across Africa, there is a significant wave of Artificial Intelligence (AI) governance activity. Countries are presenting their visions for how AI should be developed and deployed, and how it would contribute to their economic growth and development. About 16 countries have published national strategies, while several others are in the process of active development. However, there are significant variations in the substance behind these policy commitments. Some strategies have detailed implementation plans, institutional arrangements and measurable targets; others articulate aspirations without identifying implementation mechanisms. This paper analyses publicly available national AI strategies across the African continent, employing LDA topic modelling and qualitative thematic analysis. Findings show five shared thematic priorities across the strategies: data and digital infrastructure, economic development, research and innovation, governance and ethics, and human capital and education, with data and digital infrastructure emerging as the dominant priority, a reflection of the current stage of AI development in many African countries, wherein governments position their policies to attract AI infrastructure investment to accelerate catch-up with the rest of the world and encourage adoption for critical economic activities. Poor implementation readiness and structural conditions, including AI skills shortages, high economic informality, and foundational infrastructure deficits, account for limited progress in the strategies' goals. The paper outlines five key recommendations: publishing detailed implementation plans alongside strategy releases, auditing national AI infrastructure capacity, establishing delivery channels for greater SME adoption of AI, developing binding safeguards for high-impact AI systems over and above strategies, and AI skilling programmes.

</details>

### [When What to Model Is Unclear: Developing Social Simulations for Wicked Policy Problems](https://arxiv.org/abs/2612.30558)
*Yuxuan Li, Kyzyl Monteiro, Sauvik Das et al.* · `cs.HC` · arXiv:2612.30558v1 · relevance 0.06

- **In one sentence**: A 28-month collaboration with emergency preparedness professionals shows how social simulations for wicked policy problems can be built iteratively ("recursive modeling"), with LLM agents helping enact emerging context while incomplete specifications raise grounding needs.
- **In plain words**: The paper looks at computer simulations of people and groups used to think through rare, high-stakes emergencies that are hard to watch happen in real life. The researchers worked with emergency preparedness staff for about two and a half years, building early simulation versions, testing them, and revising them. They found that the early versions made hidden assumptions visible, which helped reveal what local details mattered and where more evidence was needed.
- **Why it matters**: Policy problems like emergency response often involve situations that cannot be easily observed or tested, so simulations are a tempting tool, and this paper offers a field-based account of how to build them when the right details are not yet known. It may be of interest to people working on policy modeling, human-centered design of simulation tools, and the use of large language models as simulated actors, though the text does not evaluate how well the resulting simulations perform.
- **Background needed**: - Social simulation: a computer model in which many artificial "agents" (stand-ins for people or groups) follow rules and interact, so researchers can see what might happen.
- Wicked problem: a complex, ill-defined policy issue with no clear right answer, where the problem itself keeps shifting as people learn more.
- Contextualization: adjusting a general model to a specific real place, group, and situation.
- LLM agent: an agent whose behavior is driven by a large language model (an AI system that generates text).
- Grounding: tying a model's assumptions to real evidence or expert knowledge.
- Recursive modeling (as used here): repeatedly building, inspecting, and revising a model, where each revision uncovers new things the model depends on.
- Human-computer interaction (HCI): the field studying how people work with computing systems, often through field studies with practitioners. · level: intermediate

<details><summary>Original abstract</summary>

Social simulations can help policy practitioners reason about wicked problems involving rare, high-stakes situations difficult to observe directly. Yet informing a concrete setting requires representing consequential context, which may not be fully known in advance. We study how contextualized social simulations can be developed through a 28-month collaboration with emergency preparedness professionals. Our analysis shows provisional simulations made assumptions and behaviors inspectable, helping practitioners identify consequential context and grounding needs; successive revisions exposed further dependencies. We characterize this pattern of iterative development as recursive modeling. Context expanded beyond agent characteristics to social relationships, physical conditions, institutional procedures, and historical knowledge. LLM agents supported this process by making emerging context easier to enact, while behavior under incomplete specifications increased grounding needs. Our findings highlight how recursive modeling can support the development of contextualized social simulations when what should be modeled is not fully known in advance.

</details>

## Information theory

### [Generalized Hamming Weights of Several Families of Punctured Binary Linear Codes](https://arxiv.org/abs/2612.30037)
*Wenwen Chen, Wei Lu, Xiaoqiang Wang et al.* · `cs.IT` · arXiv:2612.30037v1 · relevance 0.07

- **In one sentence**: The paper determines complete generalized Hamming weight hierarchies for several families of punctured binary linear codes (trace-one sets, cyclotomic classes, relative trace functions, and quadratic extensions of first-order Reed–Muller codes), using a sufficient criterion that combines subcode support with affine-geometry properties of generator matrix columns.
- **In plain words**: The paper studies a family of error-correcting codes, the mathematical recipes used to protect digital data from noise. For several such codes that were already known in terms of their basic properties, it works out a finer set of numbers, called generalized Hamming weights, that describe how much information is spread across groups of codewords. The authors give a general test that settles these numbers for several families, and for some cases only partial results are obtained.
- **Why it matters**: Generalized Hamming weights measure how well a code can protect information when it is used by several users or in secret-sharing and cryptographic settings, so exact values are useful to specialists. The text does not show a wider practical impact beyond these coding-theory and cryptography applications, so its broader significance is unclear from the summary alone.
- **Background needed**: - Linear binary code: a set of binary strings (sequences of 0s and 1s) closed under adding them bit by bit, used for error correction.
- Hamming weight: the number of 1s in a codeword.
- Generalized Hamming weights: for each k, the smallest possible size of the set of positions covered by a k-dimensional subcode; together they form the "weight hierarchy".
- Puncturing: deleting some coordinate positions from every codeword, which changes the code's parameters.
- Trace function, cyclotomic class, and Reed–Muller code: standard algebraic objects from finite fields used to define the codes and the sets of positions kept.
- Weight distribution: how many codewords have each Hamming weight. · level: research-level

<details><summary>Original abstract</summary>

Generalized Hamming weights are important parameters of linear codes and have applications in information theory and cryptography. The parameters and weight distributions of several families of punctured binary linear codes with trace-one sets or cyclotomic classes as position sets have been determined in the literature. However, their generalized Hamming weights were not investigated in the original study. In this paper, we establish a sufficient criterion for determining the complete weight hierarchy of a binary linear code by combining the support properties of subcodes with the affine geometry of generator matrix columns. Applying this criterion, we determine the complete weight hierarchy of a general family of binary defining-set codes. By establishing permutation equivalences between two families of punctured binary linear codes and particular members of this family, we obtain their complete weight hierarchies. Combining quadratic form techniques with the proposed criterion, we further determine the complete weight hierarchies of punctured codes arising from relative trace functions and quadratic extensions of first-order Reed--Muller codes. Finally, for punctured codes with cyclotomic classes as position sets, we determine the complete weight hierarchy in the nontrivial case where the underlying function is constant on the position set, and the first two generalized Hamming weights when the function takes three distinct values.

</details>

### [Full characterization of empirical coordination in the finite-blocklength regime\iffull---Extended version](https://arxiv.org/abs/2612.30826)
*Olivier Massicot, Giulia Cervia, Ma\"el Le Treust* · `cs.IT` · arXiv:2612.30826v1 · relevance 0.06

- **In one sentence**: The paper gives a second-order (finite-blocklength) expansion of the minimum rate needed for empirical coordination between a sender and receiver, where the correction term is a quantile of a maximum of Gaussian variables and so is generally non-Gaussian.
- **In plain words**: The paper studies how two parties, one who observes a sequence of data and one who must choose actions, can end up producing action sequences that statistically match a target pattern while communicating only a limited amount of information. It works out a more precise estimate of the minimum communication rate needed when messages are finite in length, rather than only in the long-run limit. The authors find that the correction to that estimate is not a simple bell-curve (Gaussian) shape but a quantile of a maximum of Gaussian variables.
- **Why it matters**: It refines a central question in information theory about coordination under communication limits, and the authors say the converse arguments recover known Gaussian approximations for classical lossless and lossy compression. Whether the proof techniques extend to other source coding problems is suggested by the authors but not shown in this text.
- **Background needed**: - Empirical coordination: the receiver's actions, paired with the sender's source data, should have a joint statistical pattern close to a target distribution.
- Communication rate: the number of bits per symbol needed to send information.
- Finite blocklength: the message length is finite, so results are approximations that improve with length.
- Second-order expansion: a refined estimate that adds a correction term beyond the leading-order limit, scaled by the square root of the blocklength.
- Gaussian approximation: approximating fluctuations by a normal (bell-curve) distribution; here the correction departs from this in general.
- Lossless and lossy compression: classical problems about encoding data with zero or tolerated distortion in minimal bits.
- Typicality: sequences whose empirical statistics match the expected distribution. · level: research-level

<details><summary>Original abstract</summary>

Empirical coordination studies how agents coordinate their actions under communication constraints. We derive a second-order expansion of the minimum communication rate required for a receiver to produce, with a prescribed probability, an action sequence jointly typical with a source sequence observed by a sender, with respect to a target distribution. The second-order term is governed by a quantile of a maximum of Gaussian variables and is therefore generally non-Gaussian. Although empirical coordination is distinct from classical lossless and lossy compression, our expansion takes a form that generalizes their known Gaussian approximations. Moreover, our converse arguments recover the converse parts of these classical expansions. These connections suggest that the proof techniques developed here may apply to more general source coding problems.

</details>

## High-energy theory and gravity

### [A Concept for the LILA Observatory GW Detector](https://arxiv.org/abs/2612.29761)
*Volker Quetschke, Teviet Creighton, Philippe Lognonn\'e et al.* · `astro-ph.IM` · arXiv:2612.29761v1 · relevance 0.18

- **In one sentence**: A conceptual design paper for LILA, a proposed lunar gravitational-wave observatory with 40-km arms, combining lunar ground-motion sensing with a suspended laser interferometer to cover millihertz to kilohertz strain sensitivity.
- **In plain words**: The paper proposes building a gravitational-wave detector on the Moon, using its very quiet ground and weaker gravity. The authors describe a design with two laser measurement systems sharing the same space, one tracking how the Moon itself rings when waves pass and one directly measuring the tiny stretching of space. They report that, under projected but plausible noise limits, the concept should be sensitive enough to study astrophysical sources across this frequency range.
- **Why it matters**: Gravitational waves from sources such as merging black holes are currently seen mostly by Earth-based detectors, which are limited by ground vibration and noise at low frequencies. A lunar detector would open a different frequency band, so the concept may matter for future astronomy, though the text is a concept and reach estimate rather than a built or tested instrument.
- **Background needed**: - Gravitational waves are ripples in spacetime produced by accelerating massive objects, such as colliding black holes.
- Strain is the fractional change in length caused by a passing wave; detectors aim to measure extremely small strains.
- A laser interferometer splits a laser beam along two long arms and compares the returning light to detect tiny changes in arm length.
- Frequency band matters: millihertz waves come from sources like binary stars or massive black hole mergers, while kilohertz waves come from smaller, faster systems.
- Seismic noise is ground vibration that masks signals; the Moon has much less of it than Earth.
- Corner frequency is the point below which an isolated suspended mirror's motion is no longer suppressed; lower gravity can help lower it.
- The paper's sensitivity claims depend on assumed noise levels that are projected, not measured. · level: research-level

<details><summary>Original abstract</summary>

This paper presents a concept and astrophysical reach for the Lunar Interferometer Laser Antenna (LILA) Observatory gravitational wave (GW) detector. Applying projected, but plausible noise limitations, we present a strain sensitivity to detect astrophysical gravitational waves in the frequency range from millihertz to kilohertz. The LILA Observatory is an interferometric gravitational wave detector with 40-km-long arms that combines two different, but related methods to measure gravitational waves. It uses two interferometric systems sharing the same space envelope. First, to measure the ground motions of the Moon that, when excited by GWs, are making the Moon a resonant amplifier at low frequencies and secondly a seismically isolated, suspended interferometer that directly measures the strain induced by GWs. The detector concept leverages the quiet seismic environment of the Moon and the lower gravity to reduce the corner frequencies of suspended optics. We show that this LILA Observatory concept achieves the GW sensitivity required to study astrophysical sources throughout this range.

</details>

### [Primordial Black Holes from Subdominant Phase Transitions during Inflation](https://arxiv.org/abs/2612.30600)
*Jose A. R. Cembranos, Jes\'{u}s Luque, Javier Rubio* · `astro-ph.CO` · arXiv:2612.30600v1 · relevance 0.18

- **In one sentence**: The paper proposes that first-order phase transitions during inflation, even when subdominant in energy, can seed primordial black holes via variations in bubble conversion time, with masses depending exponentially on nucleation time, and that such black holes could contribute significantly to dark matter.
- **In plain words**: The paper looks at whether bubbles of a new energy state forming during the rapid early expansion of the universe could leave behind small dense pockets that collapse into black holes. The authors report that the bubbles can shift the inflating field's path in ways that create lumps, and that Monte Carlo simulations (random sampling) produce both strongly lopsided and nearly round candidates. They suggest these black holes could make up a significant share of dark matter.
- **Why it matters**: If primordial black holes formed this way, they could be a candidate for some or all of dark matter, and the mechanism differs from the usual radiation-era scenario in that mass depends on timing rather than energy scale. The text does not show how robust the dark matter estimate is, so its strength should be judged from the full paper.
- **Background needed**: - Inflation: a brief period of extremely fast expansion in the early universe, driven by a field (the inflaton) rolling slowly down an energy landscape.
- Primordial black holes: black holes that could have formed in the early universe from density fluctuations, not from collapsed stars.
- First-order phase transition: a change of state that happens through bubbles of the new state nucleating and expanding, like water boiling.
- Subdominant: the transition's energy is a small fraction of the total energy of the universe at that time.
- Curvature perturbations: small local variations in how space is curved or how much matter-energy is packed in, which can collapse into black holes if large enough.
- Dark matter: unseen matter that makes up most of the mass of galaxies, detected through its gravity. · level: research-level

<details><summary>Original abstract</summary>

First-order phase transitions during inflation can seed primordial black holes even when their energy is subdominant: variations in conversion time alter the inflaton trajectory, generating curvature gradients enhanced by slow roll and bubble expansion. Unlike in the radiation era, black hole masses depend exponentially on nucleation time rather than on the transition energy scale. Monte Carlo realizations reveal strongly aspherical candidates and nearly spherical perturbations from isolated bubbles passing calibrated collapse thresholds. Their contribution to dark matter could be significant.

</details>

## Statistical physics

### [Geometric and topological quantum criticality in the diluted Haldane model](https://arxiv.org/abs/2612.29845)
*W. S. Oliveira, Marcus V. de S. Ferraz, Caio Lewenkopf et al.* · `cond-mat.dis-nn` · arXiv:2612.29845v1 · relevance 0.10

- **In one sentence**: A numerical study of the site-diluted Haldane Chern insulator that maps how random site removal, electron localization, and local and global topology interact, and finds the global topological transition coincides with the quantum percolation threshold while locally topological clusters percolate at a higher occupation.
- **In plain words**: This paper looks at a model of a two-dimensional material that conducts electricity along its edges but not its interior, where atoms are randomly missing. The authors ask whether the usual "percolation" picture of a known quantum transition still holds when the disorder comes from missing atoms rather than from a magnetic field. They report that the global topology change happens at the same occupation level where electrons stop spreading out, but regions that look locally topological only connect across the sample at a higher occupation.
- **Why it matters**: It tests whether a well-known quantum Hall criticality picture carries over to materials without Landau levels, which matters for understanding topological materials with real atomic-scale disorder. The text reports numerical estimates only, so how far the result generalizes beyond this model and parameter choice is not established here.
- **Background needed**: - Chern insulator: a material with no net magnetic field whose electrons still carry a quantized topological invariant (the Chern number), giving conducting edges.
- Haldane model: a standard lattice model of such a Chern insulator, with next-to-nearest-neighbour hopping and a mass term (here the Semenoff mass).
- Site dilution: randomly removing atoms (sites) from the lattice; the occupation probability p is the fraction kept.
- Percolation: the study of when connected clusters first span a whole system; the threshold is a critical occupation.
- Localization: whether electron states are confined to small regions; the level-spacing ratio is a numerical diagnostic for this.
- Critical exponent (nu): describes how a correlation length diverges near a transition; nu = 4/3 is the classical 2D percolation value.
- Local Chern marker and spectral localizer: real-space tools that assign topology to individual sites and detect where the local gap closes. · level: research-level

<details><summary>Original abstract</summary>

We investigate the interplay between geometric percolation, electronic localization, and topology in the site-diluted Haldane model, addressing whether the percolation picture of the integer quantum Hall transition extends to Chern insulators with atomic-scale geometric disorder. Combining localization diagnostics with global and local real-space topological markers, we map the phase diagram as a function of site occupation probability $p$ and Semenoff mass $\Delta$. The quantum percolation threshold $p_q$ at $E=0$ coincides within numerical accuracy with the global topological transition boundary. Finite-size scaling of the level-spacing ratio yields a localization-length exponent $\nu^{p_q} =2.52(8)$, consistent with integer quantum Hall criticality. Real-space analysis reveals interpenetrating trivial and topological domains separated by interfaces where the spectral-localizer gap closes. Remarkably, sites characterized by a nearly quantized local Chern marker form spanning clusters only at a larger occupation probability, $p_c^{\mathrm{top}} > p_q$. For $\Delta/t_1 = 0.4$ and next-to-nearest hopping $t_2/t_1=0.2$, we obtain $p_q=0.81(1)$ and $p_c^{\mathrm{top}}=0.897(8)$, with a geometric correlation-length exponent $\nu^{\mathrm{top}} =1.36(4)$, matching two-dimensional classical percolation ($\nu^{p_c} = 4/3$). Our results distinguish the geometric connectivity of locally topological regions from the quantum criticality governing the global topological phase transition, revealing how classical percolation and quantum Hall criticality emerge at distinct occupation probabilities in a Chern insulator without Landau quantization.

</details>

### [Asymptotic Decoupling of Thermodynamics and Quantum Theory in Quantum Thermodynamics](https://arxiv.org/abs/2612.30030)
*Tatsuya Yamanouchi, Fuga Ishii, Naoto Shiraishi* · `quant-ph` · arXiv:2612.30030v1 · relevance 0.10

- **In one sentence**: The paper gives a necessary and sufficient condition for asymptotic (many-copy, i.i.d.) conversion between arbitrary quantum states under thermal operations, showing the optimal rate is the minimum of a free-energy rate and a quantum-coherence rate.
- **In plain words**: The paper asks when one tiny quantum system can be turned into another under the rules that apply to heat and energy exchange with a bath. Working with many identical copies at once, the authors find the best achievable conversion rate. They report that it is set by the smaller of two limits: one from free energy (a thermodynamic quantity) and one from quantum coherence (a purely quantum property).
- **Why it matters**: It gives a simple, unified answer to how thermodynamic and quantum constraints combine in microscopic systems, which matters for quantum thermodynamics and resource theories. The abstract does not show how far the result extends beyond the i.i.d. setting, so its wider significance is uncertain.
- **Background needed**: - Second law of thermodynamics: limits on which transformations between equilibrium states are possible, often phrased via free energy.
- Free energy: the portion of a system's energy usable for work, relative to a heat bath at a given temperature.
- Thermal operations: the allowed processes when a small system interacts with a heat bath and energy is conserved.
- Quantum coherence: a quantum feature in which a system's state is a superposition across energy levels; it is a resource in quantum theory.
- Asymptotic conversion / i.i.d. setting: converting many independent identical copies of a state, and asking for the rate per copy as the number of copies grows large.
- Resource theory: a framework that treats a property (here, coherence or free energy) as a resource whose conversion is constrained. · level: research-level

<details><summary>Original abstract</summary>

The second law of thermodynamics provides a universal characterization of transformations between macroscopic equilibrium states. Understanding how this law is modified in microscopic quantum systems is a central problem in quantum thermodynamics. Microscopic state conversion is known to be subject to both thermodynamic and genuinely quantum constraints. However, it has remained unclear how these constraints jointly determine state convertibility under thermal operations. Here, we establish a necessary and sufficient condition for asymptotic conversion between arbitrary quantum states under thermal operations in the independent and identically distributed setting. Specifically, we prove that the optimal conversion rate is the minimum of two rates: one determined by free energy and the other by quantum coherence. The role of quantum effects in asymptotic state conversion is thus entirely captured by the coherence constraint, with no additional restrictions arising from its interplay with the thermodynamic constraint. This strikingly simple characterization provides a unified understanding of how a familiar thermodynamic concept and an intrinsically quantum property together shape the thermodynamics of microscopic systems.

</details>

## Condensed matter

### [Codimension-one defects from Abelian condensation in 3+1D $\mathbb Z_2$ gauge theory](https://arxiv.org/abs/2612.29506)
*Dan Sehayek, Yabo Li, Nathanan Tantivasadakarn* · `cond-mat.str-el` · arXiv:2612.29506v1 · relevance 0.13

- **In one sentence**: The paper classifies a class of non-invertible codimension-1 condensation defects in the 3+1D Z_2 gauge theory that host deconfined Abelian excitations, derives their fusion rules with elementary electric and magnetic condensation defects, and gives a K-matrix Chern-Simons algorithm for computing those fusion rules.
- **In plain words**: The paper studies special interfaces, or walls, inside a three-dimensional topological phase of matter, the Z_2 gauge theory. On these walls, particle-like excitations of the material are allowed to "condense" (gather into a collective state), and the walls can behave in non-invertible ways, meaning they cannot simply be undone. The authors work out how these walls combine with each other and provide a general computational recipe, based on a K-matrix Chern-Simons description of the 2+1D layer living on the wall.
- **Why it matters**: Fusion rules tell you what happens when two such walls are brought together, which is a basic piece of the structure of these phases. The paper also notes a connection to exfoliation in foliated fracton orders, a family of exotic 3D phases, though the text does not go into how strong that connection is.
- **Background needed**: - Topological phase / gauge theory: a low-energy phase of matter whose features depend on global structure, not local details; Z_2 gauge theory is a simple example.
- Anyons: excitations in 2+1D layers with exchange statistics beyond bosons and fermions.
- Condensation: a set of excitations forming a collective, low-energy state on a surface or wall.
- Codimension-1 defect: a wall or interface one dimension lower than the 3D space it sits in.
- Non-invertible defect: a wall with no inverse, so applying it cannot be undone by another wall.
- Fusion rules: rules describing the result of placing two defects together.
- K-matrix Chern-Simons theory: a standard effective field theory for 2+1D topological layers.
- Fracton order: exotic 3D phases whose excitations have restricted mobility; foliated fracton orders are layered versions. · level: research-level

<details><summary>Original abstract</summary>

Condensation defects in topological phases describe submanifolds along which anyons condense and may be non-invertible. While the classification and fusion rules of codimension-1 topological defects in 2+1d finite group gauge theories are known, the corresponding results in 3+1d gauge theories is much less tractable, since they may host arbitrary 2+1d topological orders. In this paper, we analyze the class of non-invertible codimension-1 defects of the 3+1d $\mathbb{Z}_2$ gauge theory that can host deconfined Abelian excitations. We derive their fusion rules with the elementary electric- and magnetic-condensation defects and provide a general algorithm for computing their fusion rules using their $K$-matrix Chern-Simons field theory description, which computes any possibly decoupled 2+1d topological quantum field theory (TQFT). We also point out their relation to exfoliation in foliated fracton orders.

</details>

### [Observation of Critical Entanglement in Non-Hermitian Topological Phases](https://arxiv.org/abs/2612.29945)
*Jia-Hui Zhang, Jianning Han* · `cond-mat.mes-hall` · arXiv:2612.29945v1 · relevance 0.12

- **In one sentence**: Experimental topolectrical-circuit study showing that non-Hermitian point-gap phases with winding numbers 1/2 and 3/2 keep the logarithmic entanglement scaling of Hermitian critical states, with only the W=3/2 phase hosting a pair of midgap entanglement modes.
- **In plain words**: The paper asks whether two signatures of critical, phase-transition-like systems, logarithmic entanglement and topological entanglement features, still appear when a system is made "non-Hermitian" (a kind of gain-and-loss or one-way coupling that changes its energy spectrum). The authors built electrical circuits that mimic a nonreciprocal chain of coupled sites, measured how voltages evolved over time, and rebuilt the energy spectra and entanglement properties from those measurements. They report that the two point-gap phases keep logarithmic entanglement scaling, unlike the area-law behavior of ordinary line-gap phases, and that only the W=3/2 phase has a pair of midgap entanglement modes.
- **Why it matters**: It tests whether ideas from quantum criticality and topology carry over to non-Hermitian systems, which are studied for sensing and wave control, and it does so with a measurable classical circuit. The text does not show how far the results generalize beyond this specific lattice model, so the broader significance remains to be judged.
- **Background needed**: - Entanglement entropy: a measure of how strongly parts of a system are correlated; it scales logarithmically at critical points and is roughly constant (area law) in gapped phases.
- Hermitian vs non-Hermitian: ordinary quantum/physical systems have real energies; non-Hermitian models include gain, loss, or one-way coupling and can have complex energies.
- Point gap vs line gap: a line gap is a gap along a real energy line; a point gap is a gap around a point in the complex energy plane.
- Winding number: an integer or half-integer count of how a quantity wraps around as momentum varies, labeling topological phases.
- Midgap modes: states localized near the edges with energies inside the gap.
- Topolectrical circuits: electrical circuits whose voltage dynamics mirror the behavior of a tight-binding lattice model.
- SSH model: a simple one-dimensional chain model of topological phases, here extended with nonreciprocal and long-range hoppings. · level: research-level

<details><summary>Original abstract</summary>

Topologically distinct Hermitian critical states can share the same logarithmic scaling of entanglement entropy yet exhibit different entanglement spectra. A fundamental question is whether these signatures of criticality and topology survive the opening of a point gap induced by non-Hermiticity. Here, we experimentally demonstrate that critical entanglement extends beyond Hermitian phase boundaries into non-Hermitian point-gap phases. Using topolectrical circuits, we realize a nonreciprocal Su--Schrieffer--Heeger lattice with tunable long-range hoppings. By reconstructing the time-evolution operator from measured voltage dynamics, we resolve the complex energy spectra and biorthogonal entanglement properties. We find that the point-gap phases with winding numbers $W=1/2$ and $3/2$ both retain the logarithmic entanglement scaling characteristic of Hermitian critical states, in sharp contrast to the area-law behavior of line-gap phases. Despite their shared logarithmic scaling, only the $W=3/2$ phase hosts a pair of midgap entanglement modes, mirroring the topological distinction between their Hermitian critical counterparts. Our findings open new avenues for exploring critical entanglement at the intersection of topology, criticality, and non-Hermiticity.

</details>

## Particle physics

### [Equilibration of self-interacting neutrinos](https://arxiv.org/abs/2612.31300)
*Vincenzo Cirigliano, Duff Neill, Nikoli Ralph et al.* · `hep-ph` · arXiv:2612.31300v1 · relevance 0.14

- **In one sentence**: A numerical study of about ten neutrinos interacting through the full low-energy Standard Model Hamiltonian in a periodic box, examining approach to equilibrium in momentum and flavor occupations, fluctuations, and consistency with a non-Abelian eigenstate thermalization hypothesis.
- **In plain words**: Neutrinos are nearly massless, weakly interacting particles, and this paper asks whether a small simulated group of them, interacting with each other, settles into a steady, thermal-like state. The authors simulate about ten neutrinos in a small box with repeating edges and track how their momenta and flavor types spread out over time. They report that the system approximately equilibrates and that the final state matches suitable thermal descriptions.
- **Why it matters**: Neutrinos matter in supernovae and the early universe, and large astrophysical simulations usually have to approximate their behavior. The authors suggest that the equilibrium properties and fluctuations seen in small systems might be extrapolated to larger ones, which could connect microscopic quantum calculations to those simulations, though the text does not show that extrapolation has been carried out.
- **Background needed**: - Neutrino flavors: neutrinos come in three types (electron, muon, tau) that can convert into one another.
- Equilibration: a system left alone drifts toward a state where its overall statistics no longer change.
- Thermal ensemble: a standard statistical description of a system at a given temperature.
- Eigenstate thermalization hypothesis: the idea that individual quantum energy states of a complex system already look thermal, so a few observables predict equilibrium; the paper tests a non-Abelian version of this.
- Periodic boundary conditions: a simulation box whose edges wrap around, mimicking an infinite system.
- Occupation number: how many particles sit in a given momentum or flavor state.
- Standard Model Hamiltonian: the energy rules governing particle interactions, here restricted to low energies. · level: research-level

<details><summary>Original abstract</summary>

We show that closed systems of $O(10)$ neutrinos self-interacting with the full low-energy Standard Model Hamiltonian exhibit approximate equilibration at the level of both momentum and flavor occupation numbers. Using plane waves in a box with periodic boundary conditions, we study both the approach to equilibrium and the nature of the equilibrium state. We investigate how the time-scale of equilibration and the size of fluctuations around equilibrium depend on different choices of initial states. We find that self-interacting neutrinos satisfy the non-Abelian eigenstate thermalization hypothesis and the equilibrium state is well-predicted by appropriate thermal ensembles. These results on the equilibrium state and the fluctuations may be extrapolated to larger systems and thus have the potential to bridge the gap between the microscopic quantum many-body approach for neutrinos and large-scale astrophysical simulations.

</details>

### [Big Bang Nucleosynthesis Constraints on Pseudo-Dirac Neutrinos](https://arxiv.org/abs/2612.31132)
*Chee Sheng Fong, Stefano Gariazzo, Jaume Moncho et al.* · `hep-ph` · arXiv:2612.31132v1 · relevance 0.13

- **In one sentence**: The paper uses Big Bang nucleosynthesis (early-universe light-element formation) to constrain pseudo-Dirac neutrinos, where active neutrinos nearly maximally mix with sterile partners, finding that mass splittings of the third pair above about 10^-8 eV^2 are disfavoured by primordial helium-4 abundances, with an extrapolated optimistic sensitivity near 3x10^-11 eV^2.
- **In plain words**: Neutrinos are tiny, nearly massless particles, and this paper asks whether they could come in pairs that are almost identical but differ by a very small extra mass difference. If so, in the hot early universe some ordinary neutrinos would convert into their partners, changing how many neutrinos were around and how fast the universe expanded. The authors check these changes against measured amounts of helium-4 and deuterium that formed in the first few minutes after the Big Bang, and report that large splittings clash with the helium measurements.
- **Why it matters**: Neutrino mass is an open question in particle physics, and early-universe element abundances offer an indirect way to test mass-splitting values that laboratory experiments have not yet measured. The result is a set of limits under specific assumptions (maximal mixing, one splitting at a time), and the smallest splittings rely on an extrapolation the authors themselves flag as optimistic, so it is not a settled answer.
- **Background needed**: - Neutrinos: nearly massless particles that come in three types (flavours); their mass is not yet fully known.
- Dirac vs Majorana mass: a Dirac neutrino needs a partner particle (a right-handed neutrino) to have mass; pseudo-Dirac neutrinos are pairs of such states with almost identical masses.
- Mass splitting (delta m^2, in eV^2): the difference in squared masses between the two states in a pair; smaller values mean the pair is more nearly degenerate.
- Mixing: quantum states of neutrinos are blends of mass states; "maximal" mixing means an equal blend.
- Big Bang nucleosynthesis: the formation of light nuclei such as helium-4 and deuterium in the first few minutes after the Big Bang; their measured abundances constrain the early universe.
- Effective neutrino number and expansion rate: how many light particles existed then and how quickly the universe expanded, both of which shift element yields.
- Sigma (σ): a measure of how many standard deviations a prediction lies from a measurement. · level: research-level

<details><summary>Original abstract</summary>

The nature of neutrino mass is a major open problem and its discovery is crucial in guiding us towards the next Standard Model (SM) of particle physics. In this work, we focus on the possibility that neutrinos are pseudo-Dirac, i.e. the SM neutrinos mix almost maximally with right-handed neutrinos to form pseudo-Dirac pairs, with new mass squared splitting not yet measured in experiments. In the early Universe, this can lead to population of the right-handed neutrinos and depletion of the SM neutrinos. Big Bang Nucleosynthesis (BBN) can be affected mainly through the depletion of the electron neutrino number density and a change of cosmic expansion rate. We show that the former effect dominates in the low-splitting regime and, under the assumption of maximal mixing and one nonzero pseudo-Dirac (PD) mass splitting at a time, our direct numerical calculations indicate that mass splittings of the third pair of mass eigenstates $|\delta m^2_3| \gtrsim 10^{-8}$ eV$^2$ are strongly disfavoured by primordial helium-4 ($^4$He) abundance measurements. In particular, for $|\delta m^2_3| = 10^{-8}$ eV$^2$, the predicted $^4$He abundance differs from the PDG and LBT determinations by 2.8$\sigma$ and 5.9$\sigma$, respectively, while deuterium shows a discrepancy of only 0.76$\sigma$, mainly due to its larger theoretical uncertainty. Due to numerical challenges in carrying out the full calculation for smaller mass splitting, we extrapolate the electron neutrino phase space distribution under the assumption of flavor equilibration, obtaining an optimistic sensitivity of $|\delta m^2_3| \sim 3\times 10^{-11}$ eV$^2$ from primordial $^4$He abundance measurements.

</details>

## Nuclear physics

### [Features of $\alpha$ and $\beta$ decay heating rates and their role in the behavior of late-time kilonova curves](https://arxiv.org/abs/2612.29780)
*D. F. Hernandez Porras, N. G. Kelkar, D. F. Rojas-Gamboa et al.* · `nucl-th` · arXiv:2612.29780v1 · relevance 0.10

- **In one sentence**: Revisits an early kilonova luminosity model by using a large nuclear reaction network to compute alpha- and beta-decay heating rates, examining their deviations from a power law and the late-time light-curve bumps they can cause, with a sensitivity test over 120 ejecta trajectories.
- **In plain words**: Kilonovae are faint, short-lived glows that follow neutron-star mergers, and they are thought to be powered by radioactive decay of freshly made heavy elements in the ejected material. This paper recalculates how fast that decay releases heat over time, using a very large set of nuclei and decay rates. It finds that the heat does not always fall off in a smooth, simple power law, and that small wiggles in the heating can produce bumps in the light curve at particular times.
- **Why it matters**: Late-time kilonova brightness depends on how heating falls off, so the bumps and the heavy reliance on theoretical decay rates matter for interpreting observed signals and the heavy elements they may reveal. The text does not show how large or observable these bumps would be in real events, so their practical significance is not established here.
- **Background needed**: - Kilonova: a glow from ejected neutron-rich material after a black hole–neutron star or neutron star–neutron star merger.
- Radioactive decay heating: unstable nuclei release energy as they decay; the total heating rate drops over time.
- Alpha decay: a nucleus emits a helium nucleus; beta-minus decay: a neutron turns into a proton and emits an electron.
- Nuclear reaction network: a catalogue of nuclei and the reactions and decays linking them, used to track abundances over time.
- Power law: a relation where one quantity scales as a fixed power of time (here heating ~ t to the power of minus x, with x about 1 to 1.4).
- Experimental versus theoretical rates: many decay rates are measured in labs, but most in this network are model predictions. · level: research-level

<details><summary>Original abstract</summary>

Kilonovae, or the electromagnetic signals that emerge from the ejecta of black hole-neutron star (NS) or NS-NS mergers, are expected to be powered by nuclear decays, since the ejecta are promising sites for the nucleosynthesis of heavy, unstable elements. One of the earliest models for the luminosity curves of kilonovae is revisited here, incorporating modifications that include the implementation of a nuclear reaction network with 6757 nuclei and 78910 reaction rates where 1439 are $\alpha$ decays and 4861 are $\beta^{-}$ decays of which 938 and 4669 are relevant ranging from ($Z=50$, $A=102$) to ($Z=110$, $A=281$) and ($Z=0$, $A=1$) to ($Z=110$, $A=373$) respectively. Just 256 and 1041 are experimental $\alpha$ and $\beta^{-}$ decay rates, respectively, indicating a strong dependence of heating rates on theoretical decay rates. With the data complemented by theoretical rates for the cases where data are not available, it has been found that the heating rate, $\dot\varepsilon(t)$, shows deviations over time from the commonly assumed power-law behavior, $\dot\varepsilon(t)\propto t^{-x}$, where $x$ typically ranges between 1 and 1.4. Small fluctuations from the power-law behavior of $\dot{\varepsilon}(t)$ can lead to bumps in the luminosity curves at specific times. The latter can be related to the decays of a few nuclear species that contribute significantly at late times. Comparison of decay rates from empirical formulae and models, and the sensitivity of the heating rates and luminosity curves to these inputs, is presented. Sensitivity of the heating rate results to trajectories with different initial thermodynamical conditions is tested with an ensemble of 120 trajectories.

</details>

### [Extended quantum diffusion approach to capture reactions with actinides](https://arxiv.org/abs/2612.30190)
*Sargsyan V. V., Seif W. M., Antonenko N. V. et al.* · `nucl-th` · arXiv:2612.30190v1 · relevance 0.07

- **In one sentence**: Applies the Extended Quantum Diffusion Approach, with coordinate-dependent friction, to compute capture cross sections for actinide targets (238U, 244Pu, 248Cm), including a two-neutron-transfer-modified effective entrance channel, and compares against constant friction.
- **In plain words**: This paper looks at how heavy atomic nuclei (the very large ones near uranium) join together when one is fired at another, which is what happens when superheavy elements are made. The authors use a theoretical model to predict how often fusion happens at energies well below the usual energy barrier, and compare those predictions with existing measurements. They find the model matches the available data reasonably well, even about 15 MeV below the barrier, and that the way the nuclei's shapes and the energy loss during approach matter most at these low energies.
- **Why it matters**: Predicting fusion at very low energies is what decides whether new superheavy elements can be produced in the lab, so better models help plan those experiments. The text reports a reasonable match to data and a systematic study, but it does not show the model settles the question, and its wider implications for superheavy synthesis are not stated in the text.
- **Background needed**: - Capture/fusion cross section: how likely two nuclei are to merge when they collide, measured against collision energy.
- Coulomb barrier: the electrical repulsion two positively charged nuclei must overcome to touch; "sub-barrier" means below this energy.
- Actinides: heavy elements such as uranium, plutonium and curium.
- Nuclear deformation: nuclei are not perfect spheres; their shape changes how they collide.
- Friction/dissipation: energy lost as the nuclei move, analogous to drag; "coordinate-dependent" means it varies with the distance and shape during approach.
- Two-neutron transfer: two neutrons hop from one nucleus to the other before fusion, changing the effective starting configuration.
- Q-value (Q2n): the energy gained or lost when two neutrons transfer; positive means energetically favourable.
- Excitation function: a plot of cross section versus collision energy. · level: research-level

<details><summary>Original abstract</summary>

The Extended Quantum Diffusion Approach (EQDA), incorporating coordinate-dependent friction, is applied in a systematic study of capture cross sections for various projectile-target combinations involving the actinide nuclei ($^{238}$U, $^{244}$Pu, and $^{248}$Cm). For reactions with positive $Q_{2n}$ values, two-neutron transfer is assumed to occur before capture, resulting in an effective post-transfer entrance channel with modified nuclear properties and quadrupole deformations. The calculated excitation functions describe the available experimental data reasonably well down to deep sub-barrier energies, reaching about 15 MeV below the spherical Coulomb barrier. The systematic analysis shows that the sub-barrier slopes of the excitation functions are governed by an interplay between nuclear deformation and the dissipative entrance-channel dynamics. A comparison of the initial and effective post-transfer channels illustrates the influence of the adopted effective-channel prescription, including the change in the description of projectile deformation. A comparison with constant friction demonstrates the role of coordinate-dependent dissipation in the deep sub-barrier region.

</details>

## Quantum information and computing

### [Learning an adaptive strategy for stabilizer measurements in quantum error-correcting codes](https://arxiv.org/abs/2612.30517)
*Xiaotian Nie, Yuqing Wang, Tao Zhang et al.* · `quant-ph` · arXiv:2612.30517v1 · relevance 0.18

- **In one sentence**: A reinforcement-learning policy chooses adaptively when and which stabilizers to measure in surface-code memories, and a spatiotemporal graph neural network (STGNN-D) with dual temporal attention serves both the policy and the decoder.
- **In plain words**: Quantum computers store information in fragile bits that need constant checking, and each check is itself a noisy operation. This paper trains a learning system to decide adaptively when and where to run these checks, based on the history of results it has already seen. In simulations of a standard error-correcting layout, the learned policy ran only 17% of the checks while cutting the average logical error probability by about 30% compared with optimized fixed-schedule checking and the best simple rule-based baseline.
- **Why it matters**: Most quantum error-correction schemes measure on a fixed schedule, so treating the measurement timing itself as something to learn is a new angle, and it reports lower error at lower measurement cost. The results come from simulation only, so how well they carry over to real hardware is not established by this text.
- **Background needed**: - Qubits: the basic units of quantum computers; they are easily disturbed by noise.
- Logical error: an error that corrupts the protected (encoded) information after correction.
- Stabilizer measurement: a parity check on neighboring qubits that reveals errors without reading out the stored data directly.
- Surface code: a widely studied layout of qubits for error correction.
- Syndrome and decoder: the pattern of check results is fed to a decoder that infers which errors occurred.
- Reinforcement learning: a training method where a policy learns actions by trial, guided by a reward.
- Graph neural network: a neural network that operates on data arranged as nodes and connections, here the qubit layout over time.
- Circuit-level simulation: modeling noise in each individual gate and measurement, not just abstract qubit errors. · level: research-level

<details><summary>Original abstract</summary>

Quantum error correction relies on repeated stabilizer measurements to detect errors, yet those measurement circuits are themselves noisy. Measuring too frequently adds gate and readout errors, while waiting too long allows idle errors to accumulate unobserved and leaves too little syndrome information for reliable decoding. Here we train a reinforcement-learning policy that adaptively chooses when and where to measure stabilizers based on the observed measurement history. Since adaptive schedules produce sparse, irregular records, we design STGNN-D, a spatiotemporal graph neural network with dual temporal attention that separates the background timeline from actual measurements, jointly serving both the policy and the decoder. In circuit-level simulations of rotated surface-code memories, the learned policy measures only 17% of stabilizers while reducing the storage-averaged logical error probability by about 30% relative to optimized periodic extraction and the best heuristic baseline. Two distinct measurement patterns emerge from reinforcement learning: sparse inspection of quiet stabilizers and dense follow-up after recent local events. These results establish adaptive measurement selection as a trainable component of quantum error correction that improves logical protection at low measurement overhead.

</details>

### [Characterizing quantum metrological resources and dissipation-induced enhancement in quadratic Lindbladians](https://arxiv.org/abs/2612.29668)
*Koray Aydo\u{g}an, Fiona J. Burnell, Kade Head-Marsden et al.* · `quant-ph` · arXiv:2612.29668v1 · relevance 0.16

- **In one sentence**: The paper proposes decompositions of the quantum Fisher information (a measure of how precisely a parameter can be estimated) to identify which physical mechanisms enhance sensitivity in steady states of dissipative, quadratic (Gaussian) superconducting Lindbladian systems, including near critical points, boundary modes, and dissipation-altered symmetry.
- **In plain words**: This work is about using a system's interaction with its environment, usually seen as a nuisance, to make measurements more precise. The authors split a standard precision measure into parts so they can see which physical effects are responsible for any boost in sensitivity. They report that dissipation can open up sensing channels from energy bands that lie away from the Fermi level, which are unavailable in the ground state of the system without dissipation.
- **Why it matters**: Sensing that works under realistic environmental noise matters for quantum devices, and the paper offers a way to tell apart the sources of enhancement rather than just reporting that a gain exists. The text does not give numerical gains or experimental demonstrations, so the practical payoff remains to be shown.
- **Background needed**: - Quantum Fisher information (QFI): a standard figure of merit that sets the best possible precision for estimating a parameter.
- Lindbladian: the equation of motion for an open quantum system that exchanges energy or information with an environment.
- Gaussian (quadratic) systems: systems whose Hamiltonians are quadratic in creation and annihilation operators, so they are mathematically tractable.
- Steady state: the long-time state the system settles into under dissipation.
- Non-Hermitian Hamiltonian: an effective description of short-time dynamics that drops certain loss-related terms.
- Fermi level and band crossings: energy-band concepts from solid-state physics; the Fermi level marks the highest occupied energy in the ground state.
- Boundary modes: states localized at the edges of a system, often tied to topological features. · level: research-level

<details><summary>Original abstract</summary>

Recent advances in dissipative quantum sensing have demonstrated that environmentally-driven dynamics can enhance metrological performance. Most existing approaches rely on the short-time transient dynamics of Gaussian systems, described by effective non-Hermitian Hamiltonians, which approximate the underlying dynamics for short times. Although emerging theoretical sensing protocols can offer enhanced scaling of the total quantum Fisher information (QFI), fully leveraging this enhancement can face practical challenges. Here, we introduce decompositions of the QFI that can distinguish between physical mechanisms of sensitivity enhancement in steady states of Lindbladian superconducting Gaussian systems. The decomposition allows for the study of the QFI near critical points, when boundary modes are present, and when dissipation alters the symmetry of the system. We uncover enhanced sensing protocols leveraging dissipation, where environmental interactions can activate channels due to band crossings away from the Fermi level, which are inaccessible in the Hamiltonian ground state. Our findings provide practical guidance for designing quantum sensing protocols that are robust to environmental conditions in both steady-state and transient measurements.

</details>

## Optics and atomic physics

### [Remote kilometer-scale filament-induced breakdown spectroscopy (FIBS)](https://arxiv.org/abs/2612.29730)
*Manh S. Le, Patrick J. Skrodzki, Andrew DeRusha et al.* · `physics.optics` · arXiv:2612.29730v1 · relevance 0.11

- **In one sentence**: The paper reports remote filament-induced breakdown spectroscopy (FIBS) on metal targets at distances over 200 m and 500 m, plus filament-induced ablation of a zirconium target at 900 m, using intense ultrashort laser pulses that self-guide through air.
- **In plain words**: Laser-based chemical analysis can tell what elements a surface is made of by zapping it and reading the light it gives off, but usually only from close range. This work pushes that method out to hundreds of meters by using very short, intense laser pulses that travel through air as a thin, self-guided channel called a filament. The authors report analyzing lead, brass and stainless steel at distances over 200 m, lead at more than 500 m, and removing material from a zirconium target at 900 m.
- **Why it matters**: Long-range, standoff elemental analysis could matter for field sensing of materials at places people cannot safely approach. The text presents the distances as records and suggests kilometer-scale ranges may be possible, but it does not give detection limits, accuracy, or how far the measurements were repeatable, so the practical reach remains unclear.
- **Background needed**: - Laser-induced breakdown spectroscopy (LIBS): a laser pulse vaporizes a tiny spot, and the colored light from the hot plume reveals which elements are present.
- Ultrashort pulses: laser flashes lasting femtoseconds (quadrillionths of a second), very intense for their energy.
- Filamentation: intense pulses in air can self-focus and form a narrow, long-lasting channel of high intensity, which lets energy reach a distant target.
- Standoff distance: how far away the instrument can sit from the target.
- Ablation: removing material from a surface with a laser. · level: research-level

<details><summary>Original abstract</summary>

Laser-induced breakdown spectroscopy (LIBS) is a versatile tool for real-time elemental surface analysis even at a distance. Extending the range of this technique would dramatically expand the utility of LIBS especially as a fieldable capability. Here, we demonstrate, for the first time, remote FIBS on lead targets at a new record distance greater than 500 m on lead, brass and stainless steel targets over 200 m by leveraging nonlinear propagation of intense, ultrashort-pulsed lasers in air called filamentation. We also report filament-induced ablation of a zirconium target at a record distance of 900 m, indicating ranges up to a kilometer are within reach with current capabilities.

</details>

### [Energy- and Momentum-Resolved Single-Shot Yield Fluctuations in Bright-Squeezed-Vacuum-Driven Atomic Strong-Field Ionization](https://arxiv.org/abs/2612.30054)
*Haodong Liu, Xiaoxiao Long, Peizeng Li et al.* · `physics.atom-ph` · arXiv:2612.30054v1 · relevance 0.09

- **In one sentence**: Shot-resolved coincidence measurements of xenon strong-field ionization driven by bright squeezed vacuum, reconstructing single-pulse ionization-yield fluctuations in electron energy and momentum space and comparing them with coherent-field cutoff scaling.
- **In plain words**: The paper asks what happens when atoms are ripped apart by intense light whose number of photons changes randomly from pulse to pulse, a kind of quantum light rather than the steady laser beams normally used. The authors recorded, for each light pulse, both its intensity and the electrons it released from xenon atoms, and estimated how much the number of ionizations fluctuates. They report that electrons with higher energy and momentum come mostly from the rare, brightest pulses.
- **Why it matters**: It shows how fluctuations in quantum light carry through to atomic electron emission, which could serve as a test for theories that go beyond the classical-field picture. The text does not give a broader application, so the wider significance is uncertain.
- **Background needed**: - Strong-field ionization: an atom loses an electron when the light field is so intense that it can no longer be treated as a small perturbation.
- Bright squeezed vacuum (BSV): an intense beam of quantum light whose photon number fluctuates strongly from pulse to pulse, unlike a classical laser.
- Coincidence measurement: recording the light and the detected electron from the same pulse, so each shot can be analyzed on its own.
- ADK model: a standard analytic formula (Ammosov-Delone-Krainov) for ionization probability in strong fields, used here as a calibration reference.
- Cutoff scaling: the maximum electron energy expected as a function of laser intensity, a hallmark of classical strong-field behavior.
- Yield distribution: how often a given number of ionizations occurs across many pulses. · level: research-level

<details><summary>Original abstract</summary>

Strong-field ionization provides a fundamental route for probing nonlinear electron dynamics on ultrafast time scales, but it has been explored almost exclusively with classical coherent driving fields. Intense quantum light sources, particularly bright squeezed vacuum (BSV), now make it possible to ask how macroscopic photon-number fluctuations affect nonperturbative electron emission. Here we address this question by performing shot-resolved BSV-photoelectron coincidence measurements in strong-field ionization of xenon atoms, with simultaneous access to the single-shot driving intensity and the energy- and momentum-resolved photoelectron response. By calibrating the intensity-dependent ionization probability with a pulse-integrated ADK response, we reconstruct the single-pulse ionization-yield distribution and quantify its fluctuations in electron momentum space. We find that intensity-conditioned BSV-driven spectra recover coherent-field-like cutoff scaling, while the reconstructed yield fluctuations increase toward higher electron energies and momenta, showing that high-energy electrons preferentially sample rare high-intensity BSV shots. Beyond ensemble-averaged spectra or photoelectron-number statistics, this approach resolves the momentum- and energy-dependent transfer of quantum-light fluctuations into atomic ionization yields. These results establish yield fluctuations as observables for strong-field quantum optics and benchmarks for theories beyond the classical-field approximation.

</details>

## Fluids and plasma

### [Getting out of the water: waves, vortices and the take-off of a parawing foil board](https://arxiv.org/abs/2612.30781)
*Giancarlo Reali* · `physics.flu-dyn` · arXiv:2612.30781v1 · relevance 0.08

- **In one sentence**: A pedagogical study of parawing foil board take-off that couples two simple numerical models (a moving pressure patch radiating linear gravity waves, and a thin plate shedding a free vortex wake) to the board's equation of motion, to illustrate classical fluid dynamics concepts such as Doppler resonance, Kelvin wakes, lift circulation, and unsteady lift.
- **In plain words**: The paper looks at how a foil board, a surfboard lifted out of the water by an underwater wing and pulled by a hand-held kite, gets from floating to flying. The authors use this sequence as a teaching example of classic ideas in fluid flow, such as the waves a moving object makes and the swirling wake behind a wing. Their two simple computer models reproduce the take-off and suggest that pumping the board lowers the wind speed needed to lift off, as long as the foil does not stall.
- **Why it matters**: The text presents this as a teaching resource, with derivations, codes and movies offered for student projects, so its value is mainly pedagogical. It is a worked example linking everyday watersports to classical hydrodynamics; the text does not claim any new physical discovery or wider application.
- **Background needed**: - Lift: the upward force on a wing, tied to circulation (the swirling flow around it).
- Stall: when a wing's angle is too steep and lift suddenly drops.
- Gravity waves: surface waves whose restoring force is gravity, as on a pond or the sea.
- Doppler resonance: a source that moves while oscillating can build up waves most efficiently at a specific speed-to-frequency ratio.
- Kelvin wake: the V-shaped pattern of waves trailing a moving ship.
- Unsteady lift models (Wagner, Theodorsen): describe how lift builds up with a delay when a wing's motion or speed changes.
- Von Karman street: an alternating row of vortices shed behind a body; the paper treats a reverse version.
- Vortex wake: a trail of swirling flow left behind a wing in numerical models. · level: intermediate

<details><summary>Original abstract</summary>

A parawing foil board is a surfboard carried above the water by a small underwater wing, the foil, and pulled by a hand-held soft kite, the parawing. The most interesting moment of a session is the take-off: the rider, standing on a board that floats, pumps it rhythmically while the parawing pulls, until the foil carries the whole weight and the board leaves the water. We use this sequence to introduce, in the order in which they appear, a set of classical ideas of fluid dynamics: the ring waves of a bobbing body, the Doppler resonance tau = U omega/g = 1/4 of a source oscillating at angular frequency omega while moving at speed U, Kelvin's ship wake and the wave-resistance hump, lift and circulation, the Knoller-Betz propulsion of a flapping wing, the delay of lift described by Wagner and Theodorsen, and the reverse von Karman street. Two simple numerical models, both validated against classical results, describe the board as a moving pressure patch that radiates linear gravity waves and the foil as a thin plate that sheds a free vortex wake. Coupled to the equation of motion of the board, they reproduce the take-off and show that pumping lowers the wind needed to get out of the water, provided the foil is kept away from stall; once out of the water, the board stays up in a lighter wind than it needs to take off. The derivations and the approximations are explained in appendices, and the codes and the movies are provided as material for student projects.

</details>

### [Analytic three-dimensional toroidal MHD equilibria with non-parallel flow](https://arxiv.org/abs/2612.30621)
*D. A. Kaltsas, A. Evangelias, A. Kuiroukidis et al.* · `physics.plasm-ph` · arXiv:2612.30621v1 · relevance 0.07

- **In one sentence**: The paper constructs exact, non-axisymmetric 3D toroidal MHD equilibria with isotropic pressure and incompressible flow non-parallel to the magnetic field, using a shared first integral whose level sets are common invariant surfaces, and examines resonance-driven secondary surface families.
- **In plain words**: The paper studies a model of a hot, electrically conducting fluid (such as a fusion plasma) confined by magnetic fields in a donut-shaped, twisted geometry. The authors write down exact mathematical solutions where the plasma flows at an angle to the magnetic field, and where the magnetic field lines and flow lines both lie on the same nested family of surfaces. The pressure in these solutions is worked out directly from the requirement that the forces balance.
- **Why it matters**: Exact solutions are useful as test cases for numerical codes and for building intuition about how magnetic, flow and pressure surfaces relate in 3D plasma equilibria, which matters for stellarator fusion designs. The text does not claim applications beyond this analytic setting, so the practical reach is uncertain.
- **Background needed**: - Magnetohydrodynamics (MHD): the description of conducting fluids and plasmas coupled to magnetic fields.
- Equilibrium: a steady state where pressure forces balance magnetic and flow forces.
- Toroidal, nested surfaces: magnetic field lines lie on stacked donut-shaped surfaces, like layers of an onion.
- Stellarator: a non-axisymmetric (no rotational symmetry) fusion device with twisted magnetic fields.
- Rotational transform: how much a field line twists around the torus per circuit; a key confinement property.
- First integral: a conserved quantity whose constant level sets trace out the surfaces that field lines and flows follow.
- Resonance: a special condition on the parameters where extra conserved quantities exist and additional surface families appear.
- Incompressible flow: a flow whose density stays constant. · level: research-level

<details><summary>Original abstract</summary>

We construct exact, non-axisymmetric, three-dimensional (3D) magnetohydrodynamic equilibria with isotropic pressure, nested toroidal magnetic surfaces and incompressible flows non-parallel to the magnetic field. The construction extends the first analytic equilibrium family reported in [M. Landreman, arXiv:2609.26742 (2026)], including its generalization without stellarator symmetry [O. Issan et al., arXiv:2610.07304 (2026)]. The magnetic and velocity fields share a first integral whose level sets define common invariant surfaces to which both fields are tangent. A flow profile depending on this integral controls the magnetic rotational transform and its shear. For a constant flow profile function, additional single-valued first integrals can be found under appropriate resonance conditions yielding distinct families of nested magnetic and stream surfaces. These secondary families coexist with the common invariant surfaces, illustrating the nonuniqueness of invariant surface families under resonance conditions. The plasma pressure follows explicitly from steady momentum balance, and its isosurfaces generally differ from both the magnetic and stream surfaces. These solutions provide an analytic setting for examining the relation between magnetic, stream, and pressure surfaces in 3D equilibria.

</details>

## Biological physics

### [Error Catastrophe with Increasing Copying Fidelity](https://arxiv.org/abs/2612.30348)
*Yoshiya J. Matsubara, Nobuto Takeuchi, Kunihiko Kaneko* · `physics.bio-ph` · arXiv:2612.30348v1 · relevance 0.04

- **In one sentence**: The paper argues that, besides Eigen's known error threshold (too many copying errors destroy sequence information), an error catastrophe can also occur when copying is too accurate, due to product inhibition, and that explicit polymerization kinetics with innate proofreading can reopen a usable error-rate window for longer templates.
- **In plain words**: The paper looks at how a molecule that serves as a template for copying itself can lose its information in two ways. Eigen's classic result says copying that is too sloppy garbles the message. The authors show that copying that is too careful can also fail, because the copies build up and slow the process down. They report that modelling the chemistry in more detail, including a built-in proofreading effect, widens the range of accuracy where longer messages can survive.
- **Why it matters**: The question of how early replicating molecules could keep their information before evolution got going is central to origin-of-life research. The text suggests that weak molecular recognition, which yields more copying errors, might have been advantageous, a claim that would need the full paper to assess.
- **Background needed**: - Template copying: a molecule is copied by building a complementary strand on it, and errors in that build can corrupt the sequence.
- Eigen's error threshold: if the copying error rate is too high, sequence information is lost because errors accumulate faster than selection can preserve it.
- Error catastrophe: a collapse of information caused by copying errors.
- Product inhibition: the copies produced stick to or block the template, slowing further copying.
- Proofreading: a mechanism that detects and corrects copying mistakes, here described as built into the polymerization chemistry.
- Weak molecular recognition: molecules that bind each other loosely, and so make more mistakes when copying.
- The text is a short abstract only; the models, parameters, and numerical results are not given. · level: research-level

<details><summary>Original abstract</summary>

Eigen's error threshold limits information replication when the copying error rate is too high. Here we show that sequence information can also be lost when the error rate becomes too low, owing to product inhibition. Explicit polymerization kinetics can reopen this error-rate window through innate proofreading, allowing sequence information to be maintained for longer templates. Our results suggest that weak molecular recognition, despite its associated high copying error rates, may have been advantageous for early template replicators.

</details>

## Climate, atmosphere and Earth

### [ALP-FINEv1.0: Investigating kilometre-scale super-resolution for bias-corrected climate projections over Switzerland](https://arxiv.org/abs/2612.31163)
*Shivanshi Asthana, Erwan Koch, Sven Kotlarski et al.* · `physics.ao-ph` · arXiv:2612.31163v1 · relevance 0.06

- **In one sentence**: The paper tests whether machine-learning super-resolution (SR) applied after bias correction (BC) of ~12 km regional climate model projections can produce credible 1 km daily temperature and precipitation fields over Switzerland, and how the choice of BC method affects the result.
- **In plain words**: Climate models that cover a region are too coarse, with grid boxes about 12 km wide, to show local detail for things like flooding or farming decisions. This paper takes those coarse projections, first corrects their known errors, and then uses machine learning to sharpen them to 1 km resolution over Switzerland. The authors found that how well the sharpening works depends on which error-correction method was used first, and that the simple univariate correction gave the most reliable inputs.
- **Why it matters**: Km-scale climate projections are expensive to run with full physical models, so a cheaper route could matter for local impact studies. The authors also argue that standard tests, which use idealised paired data, may miss how SR behaves on bias-corrected inputs, a point that applies to any similar downscaling effort; the text does not show how the approach performs beyond Switzerland.
- **Background needed**: - Regional climate model (RCM): a physics-based model run over a limited area, here at about 12 km grid spacing.
- Bias correction (BC): adjusting model output so its statistics match observations; univariate methods adjust each variable separately, while gridwise methods work cell by cell.
- Super-resolution (SR): using machine learning to turn coarse maps into finer-resolution maps, learned from pairs of coarse and fine data.
- Paired vs unpaired setup: paired means coarse inputs are built from the same days as fine observations; unpaired means the projections have no day-by-day match to observations, as in future climate runs.
- U-Net, diffusion and flow-matching models: neural network architectures; diffusion and flow-matching models are generative models that produce samples of plausible fine-scale fields.
- CMIP6 / EURO-CORDEX / SSP3-7.0: international model ensemble, its regional downscaling, and a high-emissions future scenario. · level: research-level

<details><summary>Original abstract</summary>

Regional climate models (RCMs) remain too coarse for local impact assessments, while km-scale dynamical ensembles remain expensive to run routinely. Machine-learning super-resolution (SR) could bridge this gap, but SR is mostly evaluated in idealised 'paired' settings, with coarse inputs derived from fine-scale observations. However, climate projections often require applying SR to bias-corrected (BC) runs with no daily correspondence to observations ('unpaired' setup). It is unclear what BC, SR and their interaction each contribute, and how the result compares with gridwise BC methods. Our ALP-FINEv1.0 framework separates the two: BC of RCM projections at their native ~12 km resolution, followed by SR trained on 1 km MeteoSwiss Spatial Analysis. For daily temperature and precipitation over Switzerland, we demonstrate our approach using three BC methods in combination with a deterministic U-Net and two generative SR models (residual diffusion and full-field conditional flow matching). We apply this BC+SR approach to three CMIP6 EUROCORDEX RCM simulations (SSP3-7.0), and undertake evaluation in both setups using a nine-year independent test set (2015--2023). While in the 'paired' setting, SR models outperform interpolation, the relative performance depends on the BC method in the 'unpaired' setup, with univariate BC providing the most robust inputs to SR models. 'Paired' benchmarks are thus an incomplete test of SR for climate projections, for which testing robustness to bias-corrected inputs, not only to warming, should become the standard. On trend preservation, all BC-SR chains stay within ~ 0.1 deg. of warming simulated by the RCM, whereas precipitation changes are largely affected by the BC method. Overall, combining univariate BC with SR offers an affordable route to km-scale projections where well-tuned km-scale dynamical ensembles remain unavailable.

</details>

### [Four-dimensional North Pacific variability and regional impacts from a high-resolution ocean reanalysis](https://arxiv.org/abs/2612.29575)
*Danielle Lafarga, Michael G. Jacox, Michael A. Alexander et al.* · `physics.ao-ph` · arXiv:2612.29575v1 · relevance 0.05

- **In one sentence**: This paper applies 3D empirical orthogonal functions (a pattern-finding method) to upper-ocean temperature in a 1/12-degree North Pacific ocean reanalysis for 1994–2021, and rotates the leading modes to separate Eastern and Central Pacific El Niño signatures, including along the California Current coast.
- **In plain words**: El Niño is a periodic warming of the tropical Pacific Ocean that affects weather worldwide. Most studies look only at the sea surface, but this paper looks at the top roughly 500 meters of the ocean in three dimensions, using a high-resolution computer reconstruction of ocean conditions. It finds that the main pattern is El Niño, and that two varieties of El Niño (one centred in the east, one in the centre of the Pacific) leave different temperature signatures, including along the North American west coast.
- **Why it matters**: Subsurface warming can matter for marine ecosystems and coastal conditions that surface-only views miss, so separating the two El Niño types in three dimensions may help explain their regional effects. The text does not report impacts on specific fisheries or weather, so the practical reach of these results is still unclear.
- **Background needed**: - El Niño: a recurring warming of the tropical Pacific Ocean, typically cycling every few years.
- Eastern Pacific (EP) vs Central Pacific (CP) El Niño: two types differing in where the warmest water sits.
- Reanalysis: a model-based reconstruction of past ocean conditions that combines a physics model with observations.
- Empirical orthogonal functions (EOFs): a statistical method that finds the dominant recurring patterns in a dataset; "3D" means it uses depth as well as location.
- Thermocline: the layer where water temperature changes rapidly with depth, below the warm surface water.
- California Current System: a cold, southward ocean current along the US and Mexican west coast, important for coastal ecosystems.
- Pacific meridional mode: a north–south pattern of sea-surface temperature variability in the North Pacific. · level: research-level

<details><summary>Original abstract</summary>

Interannual variability in the tropical and North Pacific, particularly the El Nino Southern Oscillation (ENSO), has been extensively studied. However, leading patterns of variability are typically explored based on surface conditions, omitting subsurface variability that is physically and ecologically important. Here, we use 3-dimensional empirical orthogonal functions (3D EOFs) to explore upper ocean (approximately 500 meters) temperature variability in the North Pacific in a high-resolution (1/12 deg) global ocean physics reanalysis for the period 1994-2021. The two leading 3D EOF modes represent 46 percent cumulative variance with the first 3D EOF showing ENSO, and the second showing the Pacific meridional mode. We apply a 45 deg rotation to the first two 3D EOFs and create the E and C indices, associated with Eastern Pacific (EP) and Central Pacific (CP) El Nino events, respectively. The E pattern shows eastern tropical Pacific warming confined to a smaller region than the canonical ENSO; the C pattern displays both central Pacific near-surface warming and strong warming in the thermocline east of the dateline. We also show distinct signatures of CP and EP El Nino in the California Current System along the North American west coast; EP-related anomalies are concentrated in the thermocline in a narrow coastal band, while CP-related anomalies are more widespread but are predominantly in the near surface (approximately upper 50 meters). This high-resolution 3D analysis sets the stage for a more detailed and nuanced understanding of ENSO's regional influences, especially in coastal regions.

</details>

## Cosmology

### [An upper bound on soft gravitational wave emission from the early Universe thermal plasma](https://arxiv.org/abs/2612.31140)
*Satyanarayan Mukhopadhyay* · `hep-ph` · arXiv:2612.31140v1 · relevance 0.16

- **In one sentence**: The paper derives an upper bound on the soft graviton (low-frequency gravitational wave) emission from thermal scatterings in the early Universe, using Weinberg's soft theorem together with a partial-wave unitarity bound, and applies it to elastic scalar scattering to estimate the cosmic gravitational wave background and its implications for N_eff.
- **In plain words**: The paper looks at faint gravitational waves that may have been produced by particles colliding in the hot, dense early Universe, forming a background of waves that still fills the cosmos today. Rather than computing the full signal, the authors use general physics rules to put an upper limit on the low-frequency part of this signal for each extra type of particle that takes part in those collisions. They then apply that limit to an example of two scalar particles scattering and estimate the highest the signal could be, along with its spectral shape and its effect on the N_eff parameter, which counts the effective number of light particle types in the early Universe.
- **Why it matters**: A cosmic gravitational wave background from the early Universe would be a potential window onto physics beyond the Standard Model, and N_eff is constrained by cosmological measurements, so a bound on this contribution is relevant to those tests. The text does not show how tight the bound is compared with current or planned detector sensitivity, so its practical significance is not established here.
- **Background needed**: - Gravitational waves: ripples in spacetime; a "background" is a sea of them from many sources rather than one event.
- Cosmic gravitational wave background (CGWB): the relic background produced in the early hot Universe.
- Standard Model (SM) plasma: the hot soup of known particles just after the Big Bang.
- Soft graviton: a low-energy quantum of gravity; Weinberg's theorem says how such emission depends universally on the hard process.
- S-matrix and partial wave unitarity: the bookkeeping of particle scattering probabilities, and a general limit that keeps those probabilities consistent (at most 1).
- N_eff: the effective number of relativistic light species in the early Universe, measured from the cosmic microwave background and light element abundances.
- Scalar particle: a spin-zero particle. · level: research-level

<details><summary>Original abstract</summary>

There has been significant progress in the computation of the cosmic gravitational wave background (CGWB) emitted by the standard model (SM) plasma. For every additional degree of freedom beyond the SM undergoing scatterings in the early Universe thermal bath, we obtain an upper bound on the soft gravitational radiation contribution to the CGWB. This follows from the application of the universal leading soft graviton theorem by Weinberg, in conjunction with the general upper bound on the corresponding hard process $S$-matrix elements from partial wave unitarity. Taking an example of high energy elastic scattering between a scalar particle pair, we apply this bound to estimate the upper envelope of its soft contribution to the CGWB, along with its spectral features and implications for the so-called $N_{\rm eff}$ parameter.

</details>

### [Galaxy multiplet alignments in the effective field theory of large-scale structure](https://arxiv.org/abs/2612.30725)
*Casper Vedder, Nora Elisa Chisari, Henk Hoekstra* · `astro-ph.CO` · arXiv:2612.30725v1 · relevance 0.13

- **In one sentence**: Modelling the two- and three-point alignment statistics of galaxy multiplets (small, not necessarily bound groups of neighbouring galaxies) with the effective field theory of large-scale structure, using the FLAMINGO hydrodynamical simulation.
- **In plain words**: Galaxies that sit close together tend to have their shapes lined up with the large-scale web of matter around them, and this lining-up can confuse weak-lensing measurements. This paper looks at small groups of neighbouring galaxies, called multiplets, and asks whether their shared alignment can be predicted by a standard theory of how matter clusters on large scales. The authors find in a large computer simulation that it can, with the key alignment strength matching earlier estimates to about one percent.</plain>
<parameter name="why">Multiplet shapes are proposed as a stronger signal than individual galaxy shapes, so if they can be modelled reliably they may help cosmological analyses of spectroscopic surveys such as DESI. The text does not show how far this will translate into survey constraints beyond the simulation results it reports.</why>
<parameter name="background">- Galaxy intrinsic alignment: galaxies near each other can have their orientations correlated by the surrounding matter, which mimics or contaminates lensing signals.
- Multiplet: a small set of neighbouring galaxies, not necessarily gravitationally bound, unlike a cluster.
- Two- and three-point correlation functions: statistics measuring how often pairs (or triples) of objects show related properties at given separations.
- Effective field theory of large-scale structure: a perturbative framework that describes how galaxies trace matter on large scales, including bias parameters.
- Spin-2 tracer: an object whose orientation is described by a quantity with spin 2 (like an ellipse's shape), used to treat shapes in this framework.
- Hydrodynamical simulation (FLAMINGO): a large computer simulation including gas physics, used here as a test bed.
- Aperture-mass statistic: a filtered measure of shear or shape correlations within a circular aperture.</plain>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

Multiplets are small sets of neighbouring galaxies that, unlike galaxy groups and clusters, need not be gravitationally bound. Their shapes have recently been proposed as tracers of intrinsic alignments, offering a higher signal-to-noise ratio than galaxy shapes. In this work, we demonstrate that their alignment statistics can be described within the effective field theory framework. We identify multiplets in the largest FLAMINGO hydrodynamical simulation and measure their two- and three-point alignment correlation functions with the matter field. By modelling the three-point signal using the third-order aperture-mass statistic, we recover the linear alignment amplitude $b_K$ inferred from linear-regime two-point statistics, finding percent-level agreement across several redshifts, galaxy samples, and multiplet-finding algorithms. We compare the quadratic bias parameters with predictions from the linear Lagrangian bias ansatz and find generally poorer agreement than for alignments using galaxy shapes, primarily driven by smaller multiplets. Accounting for their different mean ellipticities, FLAMINGO multiplets align several times more strongly than observed galaxy samples at similar number density, with amplitudes comparable to those of DESI DR2 multiplets. Our results show that multiplets can be consistently modelled as a spin-2 tracer of large-scale structure, supporting their use in cosmological analyses of spectroscopic surveys.

</details>

## Galaxies

### [The dual role of early environments: Physical mechanisms of enhancing and suppressing star formation in low-mass galaxies at cosmic noon](https://arxiv.org/abs/2612.30353)
*Hayate Hagiwara, Tadayuki Kodama, Hidenobu Yajima et al.* · `astro-ph.GA` · arXiv:2612.30353v1 · relevance 0.13

- **In one sentence**: Using the IllustrisTNG simulation at redshift z=2, this paper examines how local environment density affects starbursts and quenching in low-mass galaxies (10^8–10^9 solar masses) and identifies gas infall, ram-pressure compression and stripping as candidate mechanisms.
- **In plain words**: Astronomers want to know whether the neighbourhood a small galaxy sits in changes how fast it forms stars, in the period about 10 billion years ago when the universe was most active. Because such faint galaxies are hard to observe in detail, this study ran a computer simulation of the universe and sorted its small galaxies by mass, star-formation rate and surrounding density. The authors report that both bursts of star formation and shutdowns of star formation become more common in denser surroundings.
- **Why it matters**: It offers physical explanations for environmental effects that observations alone struggle to confirm, which may help interpret future deep surveys of early galaxies. The authors describe it as the first theoretical clues on this topic; its weight depends on how well the simulation matches real galaxies, which the summary does not detail.
- **Background needed**: - Galaxies: huge systems of stars, gas and dust; the low-mass ones studied here have about 10^8 to 10^9 times the Sun's mass in stars.
- Cosmic noon: a period roughly 10 billion years ago (redshift z about 2) when star formation across the universe peaked.
- Redshift: a measure of how far back in time, and how stretched by cosmic expansion, light from an object is.
- Star formation modes: "starburst" galaxies form stars unusually fast, "normal" star-forming galaxies at a steady rate, and "quenched" galaxies have almost stopped forming stars.
- Ram pressure: the push a galaxy's gas feels when moving through hot gas around a cluster or dense region, which can compress or strip it away.
- Gas infall: fresh gas falling into a galaxy, which can fuel star formation.
- Mergers: collisions between galaxies that can trigger bursts of star formation.
- IllustrisTNG: a large cosmological simulation that models galaxy formation on a computer. · level: research-level

<details><summary>Original abstract</summary>

Low-mass galaxies are optimal tracers to probe environmental impacts on galaxy evolution. However, wide and deep observational studies at $z\sim 2$ are still limited due to their faintness thus physical interpretations are still lacking and hard to verify from observations alone. Therefore, we analyze the IllustrisTNG simulation to verify environmental effects on star formation activity at $z=2$, and identify the physical mechanisms behind them. We classify galaxies based on stellar mass, star formation activities and environment using the same indicators in the observational studies. We find a clear trend that the number ratios of both starburst and quenching galaxies to normal star-forming galaxies significantly increase towards higher-density environment. For low-mass ($10^8 < M_*/\mathrm{M_\odot} < 10^{9}$) starbursts, primary environmental drivers are efficient gas infall and temporary gas compression induced by ram pressure, whereas merger-driven starbursts are less important as they decline in dense environment. Furthermore, ram pressure stripping is also responsible for low-mass galaxy quenching in high-density environment. We provide the first theoretical clues to early environmental effects at cosmic noon in comparison with observations.

</details>

### [An Ultra Infrared-Luminous, Optically-Extended Galactic Ring Candidate at $z=4.05$](https://arxiv.org/abs/2612.30053)
*Olivia R. Cooper, Naadiyah Jagga, Ian McConachie et al.* · `astro-ph.GA` · arXiv:2612.30053v1 · relevance 0.10

- **In one sentence**: A multiwavelength imaging and NIRSpec spectroscopy study of RUBIES-166691, a dusty submillimeter galaxy at z=4.05 that shows a clumpy ring-like structure and is tentatively interpreted as a collisional ring.
- **In plain words**: This paper looks at one very bright, dust-hidden galaxy as it appeared about 1.5 billion years after the Big Bang. The authors combined images at many wavelengths with infrared spectra to map where its stars and new star formation sit. They found it is very massive, that most of its mass is in the centre, but that nearly half of its star formation happens in an outer ring.</plain>
<parameter name="why>Early galaxies that are heavily obscured by dust are hard to study, and this one is unusually extended and ring-shaped for its era. If the ring was formed by a collision, it would be among the earliest and highest-redshift examples, though the authors say the kinematic evidence is only tentative.
- **Background needed**: - Redshift z=4.05 means the light was emitted when the universe was about 1.5 billion years old.
- Submillimeter galaxy (SMG): a very dusty, star-forming galaxy seen mainly at long infrared/submillimeter wavelengths.
- NIRSpec: an infrared spectrograph on the James Webb Space Telescope, used here to measure light spectra.
- Stellar mass and star formation history: how much mass is in stars and how the star-making rate changed over time; the paper says the total stellar mass is uncertain.
- Baryonic conversion efficiency: the fraction of available gas and matter that has turned into stars (~20% here, per the paper).
- Galactic ring types: a resonance ring is shaped by internal forces such as a bar; a collisional ring forms when a galaxy is struck by a companion.
- Kinematics: how gas and stars move, used to test the formation scenario. · level: research-level

<details><summary>Original abstract</summary>

Most of the stars in the Universe formed behind dust, yet the assembly pathways of their dust-obscured galaxy hosts remain largely unconstrained, especially in the first few billion years. Here, we present analysis of multiwavelength imaging and NIRSpec spectra for RUBIES-166691, a known submillimeter galaxy (SMG) at $z=4.0497$ in the UDS field. RUBIES-166691 is among the most massive galaxies observed at its epoch ($\gtrsim10^{11}$ M$_{\rm \odot}$), with an inferred baryonic conversion efficiency of ~20%. Despite the rich data available, large uncertainties in total stellar mass remain, driven by a lack of robust constraints on the star formation history. The galaxy is one of the most optically-extended high-redshift SMGs known, and has a distinct clumpy ring-like structure, evident from both morphological and spatially resolved spectrophotometric modeling. Through this resolved analysis, we find that while most of its mass is centrally concentrated, nearly half of its star formation is hosted in the outer ring. The galaxy's structure may indicate either resonance processes (generating spiral arms or a bar-driven ring), or a geometrically-specific merger (generating a collisional ring). We explore these possibilities and find tentative kinematic evidence supporting the collisional ring scenario. In either case, this is among the first evidence for galactic rings driving early SMG assembly, and if confirmed kinematically, RUBIES-166691 represents the highest redshift collisional ring observed to-date.

</details>

## Exoplanets and planetary science

### [Carbon dioxide and evidence for water in the hottest known exo-Neptune](https://arxiv.org/abs/2612.31088)
*Jonathan Brande, Ian J. M. Crossfield, Reza Ashtari et al.* · `astro-ph.EP` · arXiv:2612.31088v1 · relevance 0.06

- **In one sentence**: JWST NIRSpec G395H secondary-eclipse spectroscopy of LTT 9779 b, the hottest known exo-Neptune (Teq ~2000 K), reports strong CO2 absorption, evidence for H2O, and atmospheric modeling giving high metallicity ([Fe/H] = 1.76) and stellar C/O = 0.45.
- **In plain words**: Astronomers studied a Neptune-sized planet that orbits its star so closely it is scorching hot, in a region where few planets are expected to survive. Using the James Webb Space Telescope, they measured the light from the planet as it passed behind its star, which reveals the gases in its atmosphere. They found strong signs of carbon dioxide and evidence for water vapor, and the atmosphere appears rich in heavier elements.
- **Why it matters**: The planet sits in the "hot Neptune desert," so its survival raises the question of whether it kept its original atmosphere or is a stripped remnant of a former hot Jupiter. The chemistry measured here (high metallicity, C/O ratio) is a clue to that formation history, though the text does not settle which scenario is right.
- **Background needed**: - Exo-Neptune: a planet with roughly Neptune's size, orbiting another star.
- Hot Neptune desert: a range of very close orbits where few Neptune-sized planets are found.
- Secondary eclipse: when the planet passes behind its star; the drop in starlight reveals the planet's own emitted light, and its spectrum shows which gases are present.
- Metallicity: the share of elements heavier than hydrogen and helium; [Fe/H] = 1.76 means roughly 58 times the Sun's level.
- C/O ratio: the relative amount of carbon to oxygen, a clue to where and how a planet formed.
- Hot Jupiter: a gas giant on a very close orbit; the paper suggests this planet may be a stripped hot-Jupiter core.
- JWST/NIRSpec: the Webb instrument used to split infrared light into a spectrum. · level: research-level

<details><summary>Original abstract</summary>

Despite its name, the hot Neptune desert is not totally devoid of planets. How these planets retain their atmospheres against stellar irradiation is an open question, potentially due to high atmospheric metallicity and low stellar activity. Complicating this, migration may also strongly shape the desert, as stars hosting desert planets have high metallicity much like Hot Jupiter hosts. As such, some desert planets may be stripped Hot Jupiter cores, and we test this using the hottest known exo-Neptune $(T_{eq}\sim2000~\mathrm{K})$ and desert denizen \ltt{}. We observe strong \dioxide{} absorption and find evidence for \water{} in \ltt{}'s atmosphere from \jwst{}/NIRSpec G395H secondary eclipse spectroscopy, taken from phase curve observations. Previous \spitzer{} observations hinted at molecular absorption at 3.5 and $4.5\mu$m. \jwst{}/NIRISS transmission spectroscopy found no strong molecular absorption due to aerosols or high metallicity, while a NIRISS phase curve found water absorption and high albedo due to silicate clouds. %Analysis of the full NIRSpec phase curve shows CO and \dioxide{}, as well as evidence for \water{}, presented separately by \citet{Ashtari2025}. Our atmospheric modeling indicates that \ltt{} has high metallicity ([Fe/H]$=1.76^{+0.35}_{-0.27}, \sim~58~\times$~Solar) and stellar C/O$=0.45^{+0.16}_{-0.22}$. As the hottest known exo-Neptune, \ltt{}'s formation history is of particular interest, though it is yet to be determined whether it maintained its primordial mass and atmosphere or was born as a proto-Hot Jupiter that had most of its mass stripped away as it migrated to its current ultrahot orbit.

</details>

### [Atmospheric Characterization of TRAPPIST-1 h and its Active Host Star with JWST/NIRSpec-PRISM](https://arxiv.org/abs/2612.29605)
*Sarah Peacock, Zafar Rustamkulov, Sarah E. Moran et al.* · `astro-ph.EP` · arXiv:2612.29605v1 · relevance 0.05

- **In one sentence**: Joint transit-spectroscopy and stellar-variability analysis of two JWST/NIRSpec-PRISM transits of the small rocky planet TRAPPIST-1 h, with a simultaneous transit of planet b and a flare on the active host star, finds a flat spectrum is preferred and cannot rule out a Titan-like atmosphere.
- **In plain words**: The paper looks at a small rocky planet, TRAPPIST-1 h, orbiting a flaring, active small star, using the James Webb Space Telescope. As the planet passes in front of its star, starlight filtered through any air around it can reveal what gases are present, but the star's own flares and spots can mimic or hide that signal. The authors separate the star's behavior from the planet's and find that the data best fit a featureless, flat spectrum, which argues against thin hydrogen-rich air but cannot exclude a thick, nitrogen-and-methane atmosphere like Titan's.
- **Why it matters**: Rocky planets around small stars are common targets for finding whether they keep atmospheres, which bears on whether such worlds could be habitable. The result is a set of limits rather than a detection, and the paper itself says a mismatch in modeling the 1.5 to 2 micron region is still unresolved, so its conclusions depend on how well stellar models are understood.
- **Background needed**: - Transit spectroscopy: when a planet crosses its star, the small dimming depends on wavelength; gases in the atmosphere absorb certain wavelengths, leaving fingerprints.
- TRAPPIST-1: a cool, dim red dwarf with several Earth-sized planets; planet h is the outermost known of them.
- JWST/NIRSpec-PRISM: an infrared spectrograph on the James Webb Space Telescope that records a broad range of wavelengths at once.
- Stellar flares and spots: sudden brightenings and dark patches on the star that can distort the measured signal.
- Flat spectrum: no clear wavelength-dependent features, suggesting clouds, haze, or a thin or absent atmosphere.
- Retrieval and forward models: two ways of comparing theory to data, one fitting atmospheric parameters directly and one predicting spectra from assumed physics.
- Titan-like atmosphere: a thick nitrogen atmosphere with methane, as on Saturn's moon Titan.
- Metallicity: the share of elements heavier than hydrogen and helium; "1000x solar" means far heavier in composition than the Sun. · level: research-level

<details><summary>Original abstract</summary>

We present ultra-precise JWST/NIRSpec-PRISM transit spectroscopy of the terrestrial exoplanets TRAPPIST-1 b and h, together with a comprehensive characterization of their variable ultracool dwarf host star. Two transits of TRAPPIST-1 h, separated by 150 days, yield markedly different transmission spectra. The second visit included a bright flare with a possible post-flare quasi-periodic pulsation and a simultaneous transit of planet b. Joint spectral--light-curve modeling of both visits constrains the planetary transits, stellar limb darkening, flare emission, and instrumental systematics. For TRAPPIST-1 h, both forward models and atmospheric retrievals favor a flat spectrum as the best-fitting scenario. We rule out clear-sky low-mean-molecular-weight atmospheres up to $\sim$1000$\times$ solar metallicity and place upper limits on allowable surface pressures for a range of compositions; however, neither approach can conclusively exclude a ${\rm N_2}$/${\rm CH_4}$-rich Titan-like atmosphere. Correcting the Visit 2 stellar signal using planet b's simultaneous transit produces negligible changes to the inferred atmospheric constraints. The stellar analysis incorporates the flare properties, the Visit 1 contamination spectrum, wavelength-dependent limb darkening, and the evolution of chromospheric activity indicators over a full rotation. The flare is typical for TRAPPIST-1, with a temperature of $\sim$6100 K and a bolometric energy of $\sim10^{32}$ erg. We compute new PHOENIX models to analyze multiple stellar parameters that influence the shape of the near-infrared spectrum. Further investigation is required to determine whether a discrepancy in modeling the 1.5--2 $\mu$m region arises primarily from limitations in atmospheric structure, opacities, or surface inhomogeneity treatments.

</details>

## High-energy astrophysics

### [Ferrying stars to the black hole: disruptions, plunges and inspirals with Caronte](https://arxiv.org/abs/2612.29508)
*Luca Broggi, Davide Mancieri, Lukas Arda et al.* · `astro-ph.HE` · arXiv:2612.29508v1 · relevance 0.14

- **In one sentence**: Caronte is a Fokker-Planck model of spherical galactic nuclei that evolves several stellar populations together with two-body relaxation, loss-cone sinks, and gravitational-wave drift, applied to a six-population Milky Way nuclear cluster over 10 Gyr to estimate tidal disruption, plunge, and EMRI rates.
- **In plain words**: Stars and compact objects (such as stellar black holes) near the giant black hole at the center of a galaxy can slowly drift inward through gentle gravitational nudges from their neighbours. Some are torn apart by the black hole's tides, some fall in whole, and some spiral in while radiating gravitational waves. This paper introduces a computer model that tracks all of these fates together for several kinds of objects at once, and applies it to the Milky Way's central star cluster.
- **Why it matters**: The model gives rate estimates for tidal disruptions and for extreme mass ratio inspirals, which are a target for the future LISA space gravitational-wave detector. The text reports that it reproduces the observed density of the cluster's lighter stars and agrees with earlier Monte Carlo simulations for the eccentricity of plunging black holes, but its broader implications for LISA event counts are not addressed in the text.
- **Background needed**: - Galactic nuclei: the dense star clusters around a supermassive black hole at a galaxy's center.
- Two-body relaxation: slow, cumulative gravitational kicks between stars that gradually change their orbits.
- Fokker-Planck model: an equation that describes how a population of objects spreads and drifts in orbital energy and angular momentum over time, here averaged over each orbit.
- Loss cone: the set of orbits that carry an object close enough to the black hole to be disrupted or swallowed.
- Tidal disruption: a star torn apart by the black hole's tidal forces.
- Extreme mass ratio inspiral (EMRI): a small compact object (a stellar black hole or similar) slowly spiraling into a much larger black hole, emitting gravitational waves.
- Eccentricity: how elongated an orbit is; 0 is circular, values near 1 are very elongated.
- LISA: a planned space-based gravitational-wave observatory. · level: research-level

<details><summary>Original abstract</summary>

Stars and compact objects in galactic nuclei can reach the central massive black hole (MBH) through two-body relaxation. When this occurs, stars are tidally disrupted, while compact objects either plunge directly or spiral in through the emission of gravitational waves (GWs), as extreme mass ratio inspirals (EMRIs), key sources for the Laser Interferometer Space Antenna (LISA). We present Caronte, a Fokker-Planck model of spherical nuclei that follows relaxation, the loss cones and GW emission in the same orbit-averaged equation, for several species at once. GW emission enters the evolution equations as a drift term, the orbits close to the MBH are matched to Schwarzschild geodesics, and the loss cones are treated as a sink term, which also separates tidal disruptions from tars swallowed whole. We apply it to a six-population model of the nuclear cluster of the Milky Way, which we evolve for 10 Gyr, the time since the last major merger of the Galaxy. Over this time, the stellar black holes (BHs) segregate and displace the lighter objects, whose density approaches the observed one. Stars are disrupted on relativistic orbits at a rate of 5x10^-5 per year, and objects are swallowed whole four times more often, both mostly from the full loss cone. EMRIs form at a rate of 2x10^-7 per year, 90% of them from BHs, all from the empty loss cone. The BH EMRIs plunge with a mean eccentricity of 0.3, in agreement with Monte Carlo simulations, and over 10 Gyr the MBH swallows about 30% of its mass.

</details>

### [Measurement of the all-particle energy spectrum of cosmic rays with the ALPAQUITA air shower observatory](https://arxiv.org/abs/2612.29903)
*ALPACA Collaboration, M. Anzorena, H. Asuke et al.* · `astro-ph.HE` · arXiv:2612.29903v1 · relevance 0.14

- **In one sentence**: Using 240 days of data from the quarter-scale ALPAQUITA surface array, the authors measure the all-particle cosmic-ray energy spectrum from 10 to 300 TeV and report a spectral softening near 30 TeV, with a possible second feature near 90 TeV whose significance depends on the assumed primary mass-component spectra.
- **In plain words**: Cosmic rays are high-energy particles that arrive at Earth from space, and scientists count how many arrive at each energy. This paper reports that, using a ground detector in the Andes that records the cascades of particles these rays create in the air, the rate drops off more steeply above about 30 trillion electron-volts (TeV). The data also hint at a second change in slope near 90 TeV, but whether that second change is real depends on which model of the particle mix is assumed.</plain>
<parameter name="why">Changes in the slope of the cosmic-ray energy spectrum constrain where these particles come from and how they are accelerated. The paper says the first feature is robust across the flux models tested, while the second is model-dependent, and it suggests the features may be linked to structure in the spectra of light particles such as protons, though the authors say a quantitative link needs further study.</why>
<parameter name="background">- Cosmic rays: charged particles (mostly protons and atomic nuclei) from space that hit the atmosphere.
- Air shower: a cascade of secondary particles produced when a cosmic ray strikes air molecules; ground arrays sample it to infer the original energy.
- Energy spectrum: how many particles arrive at each energy; a "break" or "softening" is where the slope steepens.
- TeV/PeV: units of energy; 1 TeV is a trillion electron-volts, and 1 PeV is a thousand TeV.
- All-particle spectrum: the total spectrum summed over all particle types, which must be unfolded using simulations and assumptions about the mix of particle species.
- ALPACA: a Chinese-Bolivian-Japanese-led array; ALPAQUITA is its quarter-scale surface part (the text does not give further detail on collaboration).</background>
<parameter name="difficulty">research-level

<details><summary>Original abstract</summary>

The Andes Large area PArticle detector for Cosmic-ray physics and Astronomy (ALPACA) experiment is a ground-based air shower observatory designed to measure cosmic rays and $\gamma$ rays in the multi-TeV to PeV energy range. The ALPAQUITA surface array, corresponding to a quarter-scale configuration of the full ALPACA array, has been in operation since 2023. Using 240 days of data, we measured the all-particle cosmic-ray energy spectrum in the energy range from 10 to 300 TeV. The measured spectrum exhibits a clear spectral softening around 30 TeV. A double-break structure is favored over a single-break scenario, with an additional spectral feature appearing around 90 TeV. The first spectral feature around 30 TeV remains visible for all primary flux models examined in this work, whereas the significance of the second feature around 90 TeV depends on the assumed energy spectra of the individual primary mass components used in the simulation and unfolding. When a model incorporating recent measurements of individual primary spectra is adopted, the data favor a double-break structure, while alternative assumptions reduce the significance of the second feature. Aside from this model dependence, the spectral structures are robust against other systematic effects. The observed features may be associated with structures in the spectra of light primary components, although further studies are required for a quantitative interpretation.

</details>

## Stars and the Sun

### [Not all Ba-rich stars are binaries: The many origins of barium enhancement in GALAH DR3](https://arxiv.org/abs/2612.29889)
*Alexandra Masegian, Melissa K. Ness, Amanda I. Karakas et al.* · `astro-ph.SR` · arXiv:2612.29889v1 · relevance 0.07

- **In one sentence**: Using GALAH DR3 spectra, the authors compare 105,685 barium-rich stars with matched barium-normal control stars across [Ba/Fe] and evolutionary state, finding that mass transfer from binary companions, radiative levitation, and chromospheric activity each dominate different barium-enhancement ranges.
- **In plain words**: Some stars have more barium in their outer layers than typical stars of their kind, and astronomers usually blame a companion star that once dumped barium-rich material onto them. This paper treats barium enhancement as a smooth scale rather than a yes-or-no category, and sorts stars from a large survey by how strongly they are enriched. The authors find that at high barium levels the companion explanation fits, while at intermediate levels the extra barium looks more like a measurement artifact caused by stellar activity.
- **Why it matters**: If active stars can mimic barium enrichment, some samples of supposedly binary-enriched stars may be contaminated, which matters for studies that use these stars to trace binary history and chemical enrichment. The text does not show how broadly this applies beyond GALAH DR3, so the wider impact remains to be tested.
- **Background needed**: - Barium (Ba) is a heavy element made mainly by the slow neutron-capture (s-process) in old, bloated AGB stars.
- [Ba/Fe] is a logarithmic abundance ratio relative to the Sun, so 0.1 means about 26% more barium relative to iron than the Sun, and 0.6 means about four times more.
- Main sequence (MS) stars are ordinary hydrogen-burning stars like the Sun; red giant branch (RGB) stars are older, cooler, expanded stars.
- Mass transfer: a companion that was an AGB star can deposit barium-rich material onto its partner, which then looks enriched.
- Radiative levitation: in hot stars, light pushes certain elements outward, changing surface abundances without any companion.
- Chromospheric activity: magnetic activity in fast-rotating stars, which can affect spectral measurements and is linked to lithium enhancement.
- GALAH DR3 is a large spectroscopic survey of stars in the Milky Way.
- Doppelganger matching: each enriched star is paired with a similar non-enriched star to control for other differences. · level: research-level

<details><summary>Original abstract</summary>

Barium (Ba) is primarily produced by the s-process in asymptotic giant branch (AGB) stars, yet some main sequence (MS) and red giant branch (RGB) stars are anomalously Ba-enhanced. Their enrichment is usually attributed to mass transfer from an AGB companion, but other mechanisms, such as radiative levitation, also contribute. Large spectroscopic surveys now enable population studies of Ba-rich stars, but samples are usually defined with fixed abundance thresholds, obscuring how contributions of each mechanism vary with [Ba/Fe]. We instead treat Ba enhancement as a continuum. From GALAH DR3, we select 105,685 Ba-rich stars ([Ba/Fe] $> 0.1$) and match each to a set of Ba-normal doppelgangers ($-0.5 <$ [Ba/Fe] $< 0.1$) with similar data quality, stellar parameters, metallicity, and $\alpha$-abundances. We then compare the binarity, rotation, abundances, and UV--optical colors of the two populations as a function of [Ba/Fe] and evolutionary state. Above [Ba/Fe] $\approx 0.6$, RGB and cool MS Ba-rich stars show a binary excess and coherent neutron-capture enhancement, as expected from mass transfer. Hot MS Ba-rich stars rotate more slowly and are depleted in O, Ca, and Sc, consistent with radiative levitation. At $0.3 \lesssim$ [Ba/Fe] $\lesssim 0.6$, RGB and cool MS Ba-rich stars show no binary excess and little neutron-capture enhancement beyond Ba and Y. Instead, they exhibit an excess of fast rotators, enhanced Li, and bluer UV--optical colors, which are most consistent with spurious Ba enhancement from chromospheric activity. Active stars may therefore be a major, underappreciated contaminant at intermediate [Ba/Fe].

</details>

### [First Field Brown Dwarf Binary Discovered with Euclid: Euclid J1807+66AB, a Wide L/T Transition Binary](https://arxiv.org/abs/2612.30391)
*S. Mu\~noz Torres, C. Dominguez-Tagle, E. L. Mart\'in et al.* · `astro-ph.SR` · arXiv:2612.30391v1 · relevance 0.06

- **In one sentence**: Identifies a wide, resolved field binary of two ultracool brown dwarfs (spectral types L6 and T3) in Euclid early-release images, with derived distance, separation, masses and a common age from evolutionary models.
- **In plain words**: Brown dwarfs are "failed stars" too small to fuse hydrogen like the Sun. This paper reports a pair of them that sit far apart in the sky and travel together, found in images from the Euclid space telescope and checked with ground-based spectra from the GTC telescope in the Canary Islands. The authors estimate the pair is about 119 parsecs away, roughly 63 astronomical units apart, with each object having a mass near 6% of the Sun's.
- **Why it matters**: Wide pairs like this are rare among brown dwarfs that drift freely in the field, and most known substellar pairs are tightly bound. Because such pairs constrain how these objects form and cool, the finding may help test formation theories, though the text itself does not go beyond saying it provides such constraints.
- **Background needed**: - Brown dwarf: an object between the largest planets and the smallest stars, too light to sustain steady hydrogen fusion.
- Spectral types (L, T): classes that sort cool brown dwarfs by temperature and colour; L is warmer than T.
- Binary: two objects orbiting each other; "wide" means they are far apart, so they are only loosely bound.
- Field: objects not in a known young cluster or moving group, so their ages are not known in advance.
- Parallax and distance: the apparent shift of an object against background stars as Earth orbits the Sun gives its distance; a parsec is about 3.26 light-years.
- Astronomical unit (AU): the Earth–Sun distance, used to measure separations within the system.
- Evolutionary models: theoretical cooling and mass tracks used to infer mass and age from brightness and temperature.
- Coeval: formed at the same time. · level: research-level

<details><summary>Original abstract</summary>

Wide, resolved brown dwarf binaries are exceptionally rare in the field, as the vast majority of substellar binaries are tightly bound. We present the identification and characterization of Euclid DR1 J180744.182+664252.80 and Euclid DR1 J180744.191+664253.34 (hereafter Euclid J1807+66AB for the pair), a wide ultracool binary resolved in Euclid Quick Data Release 1 (Q1) and Data Release 1 (DR1) images of the Euclid Deep Fields. Using Euclid slitless spectra and follow-up spectroscopy from the Gran Telescopio Canarias (GTC), we classify the system by matching the blended spectra to synthetic binary templates built from the SpeX Prism Library standards, which yields spectral types of L6$_{-2}^{+1}$ and T3$_{-5}^{+1}$ for the primary and secondary, respectively. The Euclid astrometry gives a parallax of $8.4\pm2.0$ mas, corresponding to a distance of $119 \pm 28$pc, and an angular separation of $0.527\pm0.002$ arcsec, equivalent to a projected separation of $63\pm15$ AU. Physical parameters derived with evolutionary models yield masses of $0.062^{+0.008}_{-0.015}\,M_\odot$ and $0.059^{+0.010}_{-0.015}\,M_\odot$ and a common age of $1.9^{+2.0}_{-1.0}$ Gyr, consistent with a coeval pair. Euclid J1807+66AB is one of the very few wide binaries found in the field and the most distant identified to date. Its detection demonstrates the power of Euclid's spatial resolution to uncover binary systems that provide key constraints on substellar formation and evolution scenarios.

</details>

## Chemical physics

### [Probing van der Waals interactions with halo state spectroscopy](https://arxiv.org/abs/2612.30921)
*Julie Veschambre, Alexandre Journeaux, Maxime Lecomte et al.* · `cond-mat.quant-gas` · arXiv:2612.30921v1 · relevance 0.10

- **In one sentence**: Bound-state spectroscopy of a weakly bound, open-channel-dominated halo state in ¹⁶²Dy₂ at 0–30 G is used to test the anisotropic van der Waals interaction in coupled-channel calculations and to constrain the background scattering length's field dependence.
- **In plain words**: Magnetic dysprosium atoms are used to build ultracold gases whose behavior depends on how the atoms push and pull on each other, but that push-and-pull is not yet known precisely. The authors measured the energy of a very loosely bound pair of these atoms, a "halo" state, as the magnetic field was varied from 0 to 30 gauss. Their calculations suggest that a small version of the atoms' weak long-range attraction, matching recent atomic-structure predictions, is enough to match the measured energies across the whole field range.
- **Why it matters**: Lanthanide atoms are central to studies of dipolar quantum gases, and the strength of their van der Waals interaction is currently uncertain by more than an order of magnitude, so a measurement that pins it down is useful for that field. The finding that the background scattering length rises with magnetic field is a constraint that theory models of these collisions must satisfy.
- **Background needed**: - Ultracold atoms: gases cooled to temperatures near absolute zero, where quantum effects dominate.
- Dipolar quantum gases: gases whose atoms carry magnetic moments, so they interact anisotropically (direction-dependent).
- Lanthanide atoms (here dysprosium): heavy atoms with many electrons and strong magnetic moments, making their collisions complex.
- van der Waals interaction: a weak, long-range attraction between neutral atoms, here with direction dependence (anisotropy).
- Bound and halo states: molecular states of two atoms; a halo state is very loosely bound, extending far from the pair's center.
- Coupled channels: a calculation method tracking several internal spin configurations of colliding atoms at once.
- Scattering length: a single number summarizing how atoms collide at low energy; a Feshbach-type loss resonance is where atom loss peaks at a particular field.
- Gauss (G): a unit of magnetic field strength. · level: research-level

<details><summary>Original abstract</summary>

Magnetic lanthanide atoms are central to the study of dipolar quantum gases, yet their two-body interaction still lacks a quantitative microscopic description. Their collisions involve many strongly coupled molecular channels, and the strength of the anisotropic van der Waals interaction that couples them is uncertain by more than one order of magnitude. Using bound-state spectroscopy of $^{162}$Dy$_2$ at magnetic fields between 0 and 30 G, we identify an open-channel-dominated halo state. This state, whose magnetic moment differs from that of the free atom pair by only $0.5\,\%$, reaches threshold near 22 G, where it produces a broad loss resonance. Our coupled-channel calculations show that a small anisotropy, consistent with recent atomic-structure predictions, is sufficient to reproduce its binding energy over the full field range. The field dependence of the energy of this state further implies that the computed background scattering length is not constant but increases with magnetic field, in line with previously reported values.

</details>

### [A comprehensive benchmark for water with foundation machine learned interatomic potentials](https://arxiv.org/abs/2612.31292)
*Scott Kaiser (University of Chicago), Yuxing Peng (NVIDIA Corporation), Franco Pellegrini (NVIDIA Corporation) et al.* · `physics.chem-ph` · arXiv:2612.31292v1 · relevance 0.09

- **In one sentence**: A benchmark of several frontier foundation machine-learned interatomic potentials for liquid water, comparing thermodynamics, liquid structure, transport, orientational correlations, and many-body decomposition of cluster energies against experiment, classical water models, and coupled-cluster reference energies.
- **In plain words**: Researchers tested a set of large, general-purpose machine-learning models that are meant to simulate molecules and materials, using liquid water as a demanding test. They checked whether the models reproduce measured properties of water and reference quantum-chemistry energies. The authors report that agreement with experiment varies a lot from one property to another, and that some models make water too dense with weaker tetrahedral order.
- **Why it matters**: Water is central to chemistry, biology and materials, so a model that is right for water may be more trustworthy elsewhere; the paper's point that good cluster energies or single bulk properties can hide compensating errors is a useful caution for evaluating such models. The text does not say how widely these findings generalize beyond the models tested.
- **Background needed**: - Interatomic potential: a function that gives the energy of a set of atoms from their positions, used to run molecular simulations without solving quantum mechanics at every step.
- Machine-learned potential: such a function fitted to reference quantum-chemistry calculations; "foundation" models are trained broadly to transfer across many systems.
- Liquid water structure: the arrangement of neighbouring molecules, including hydrogen-bond networks and tetrahedral order.
- Many-body interactions: effects involving three or more molecules at once; decomposing energies by body order separates pairwise from multi-molecule contributions.
- Coupled-cluster theory: a highly accurate, expensive quantum-chemistry method used here as a reference.
- Density and transport (e.g. diffusion): standard measured properties used to check simulated liquids against experiment. · level: research-level

<details><summary>Original abstract</summary>

Foundation machine learned interatomic potentials (FMLIPs) may provide for transferable and accurate simulations of complex chemical systems where polarization, charge transfer, and bond rearrangements can be important. Their ability to faithfully reproduce the competing many-body interactions that govern liquid water is crucial for their application to condensed phase aqueous simulation, and a test of FMLIP capability in its own right. We benchmark here a number of frontier FMLIPs against experiment, established water potentials, and coupled-cluster energies, while examining thermodynamics, liquid structure, transport, and collective orientational correlations. Agreement with experiment varies substantially across observables: several models predict overly dense liquids with reduced tetrahedral order, and agreement in individual properties does not ensure an accurate overall description. Many-body decomposition of water cluster interaction energies reveals both inheritance of electronic structure reference biases and energy cancellation between body orders as contributions to condensed phase errors. Together, the results show that accurate total cluster energies or isolated bulk observables can conceal deficiencies in the underlying interactions and collective organization of liquid water. Assessing these quantities together provides a stringent test of whether apparently successful predictions reflect transferable molecular physics or compensating errors.

</details>

## Materials science

### [Cryogenic subthreshold spectroscopy of defect states in monolayer MoS2 transistors](https://arxiv.org/abs/2612.29599)
*Anna Bethke, Jing Xie, Umberto Celano et al.* · `cond-mat.mtrl-sci` · arXiv:2612.29599v1 · relevance 0.12

- **In one sentence**: The paper introduces cryogenic subthreshold spectroscopy, an electrical method that maps the energy distribution of defect states inside working monolayer MoS2 transistors at temperatures down to 7 K.
- **In plain words**: Tiny imperfections in very thin semiconductor layers can limit how well transistors switch, but they are hard to measure directly. The authors cool single-layer molybdenum disulfide transistors from room temperature down to 7 kelvin and track how the current turns on and off. From this they build an energy map of the flaws, referenced to the edge of the material's conduction band, and estimate their density at about 6 × 10^12 per square centimetre at 7 K.
- **Why it matters**: Defects are a major obstacle to using two-dimensional materials in future small electronics, so a device-level way to measure them could help engineers diagnose and reduce them. The text supports the method's internal consistency with a transport model, but it does not show how broadly the approach applies beyond these devices.
- **Background needed**: - A transistor is an electrical switch; its "subthreshold" region is where it is partly off, and the subthreshold swing measures how sharply it switches.
- Monolayer MoS2 is a single atomic layer of a semiconductor, a candidate for very small transistors.
- Defects are unwanted atomic imperfections that create allowed energy levels inside the material's band gap, which can trap or release electrons and degrade performance.
- The conduction-band edge is the lowest energy at which electrons can move freely in the material; defect energies are measured relative to it.
- Cooling reduces thermal energy blurring, so energy levels can be resolved more finely; "band tail" states are disorder-induced levels that extend toward the band edge.
- Cryogenic means extremely low temperature; 7 K is about −266 °C. · level: research-level

<details><summary>Original abstract</summary>

Defect critically limit two-dimensional transistors, yet their energetic distribution near the band edge remains difficult to resolve electrically. Here we introduce cryogenic subthreshold spectroscopy as an in situ, device-level approach to probe defect states directly within functional monolayer MoS$_2$ transistors with scaled gate dielectrics and nanoscale channel geometries. Measurements from 300 to 7 K reveal subthreshold swing saturation and reproducible spectral features that emerge only at cryogenic temperatures. A self-consistent electrostatic transport model shows that disorder-induced band tail states extend the Fermi level range accessible through measurable current, while thermal- window narrowing at low temperature provides increased energy resolution. Combining these effects enables measured subthreshold characteristics to be mapped onto an energy-resolved defect-state spectrum referenced to the MoS$_2$ conduction-band edge. At 7 K, distinct defect features are resolved with an integrated electrically active defect density of approximately $6 \times 10^{12}\text{ cm}^{-2}$. Our results establish cryogenic subthreshold spectroscopy as an electrical approach for resolving the defect landscape governing scaled two-dimensional transistors.

</details>

### [Dynamics of topological spin textures in disordered FeGe thin films](https://arxiv.org/abs/2612.29713)
*Chaman Gupta (Department of Materials Science, Engineering, University of Washington et al.* · `cond-mat.mtrl-sci` · arXiv:2612.29713v1 · relevance 0.12

- **In one sentence**: Neon-ion irradiation is used to vary defect density in FeGe thin films, and the depinning current density of skyrmions is extracted from topological Hall measurements and compared against micromagnetic simulations and a rigid-skyrmion creep model.
- **In plain words**: Skyrmions are tiny, stable swirls of magnetism that could carry information in future electronics. This study deliberately adds different amounts of tiny damage to a thin iron-germanium film, then measures how hard the swirls must be pushed before they start to move. The team found the threshold rises with more damage and falls as the temperature rises, consistent with heat helping the swirls escape from defects.
- **Why it matters**: Understanding how defects hold back or scatter skyrmions is needed before skyrmions can be reliably steered in spintronic devices. The text reports that a simple model reproduces the measured threshold force only within a factor of two, so it is a useful step rather than a complete answer.
- **Background needed**: - Skyrmion: a nanoscale, particle-like whirl of magnetic orientation that can be moved by electric current.
- Topological Hall resistivity: an electrical signal that appears when skyrmions are present; here it is used to detect their motion.
- Depinning current density: the minimum current needed to unstick skyrmions from defects so they move.
- Creep: slow, heat-assisted movement below the depinning threshold.
- Exchange interaction, magnetization, Dzyaloshinskii-Moriya interaction (DMI): magnetic couplings that set skyrmion size and stability; the paper finds which weakened coupling pins versus scatters skyrmions.
- Micromagnetic simulation: a computer model of magnetic materials at the nanoscale.
- Ion irradiation: bombarding a material with ions to create controlled atomic-scale defects. · level: research-level

<details><summary>Original abstract</summary>

Material disorder influences the formation and dynamics of topological spin textures. This influence is particularly interesting for skyrmions, where defects can have strikingly different consequences, including promoting or suppressing skyrmion formation, stabilizing competing chiral textures, and pinning or scattering them. Predicting how defect type and density affect skyrmion behavior remains an outstanding challenge, particularly given thermal effects. Thermal energy competes with disorder-induced energy barriers, causing thermally activated motion (creep) below the depinning current density. Here, we tune the defect density of FeGe films by neon-ion irradiation, extract the depinning current density from the topological Hall resistivity, and perform micromagnetic simulations to determine how defect-induced changes in magnetic interactions control skyrmion dynamics. This current density rises with defect density and decreases with temperature between 120 and 160 K, consistent with creep. Micromagnetic simulations show that defects weakening the exchange or the magnetization pin skyrmions, whereas those weakening the Dzyaloshinskii-Moriya interaction scatter them. Finally, a rigid-skyrmion model incorporating the simulated pinning energies, thermal activation, and collective motion reproduces the measured depinning force within a factor of two. These results shed light on how defects influence skyrmion motion, advancing efforts to engineer skyrmion transport in spintronic devices.

</details>

## Soft matter and polymers

### [Boundary integral equations for multivalued director fields: Immersed bodies in 2D liquid crystals and active nematics](https://arxiv.org/abs/2612.29949)
*Carsen Grote, Thomas G. J. Chandler, Saverio E. Spagnolie* · `physics.comp-ph` · arXiv:2612.29949v1 · relevance 0.13

- **In one sentence**: The paper develops a boundary integral formulation for director (molecular orientation) fields around immersed bodies in 2D nematic liquid crystals and active nematics in the one-constant, small-rotational-viscosity limit, handling the half-integer topological charges that the standard Green's representation misses.
- **In plain words**: The paper studies how solid objects placed in a liquid crystal, a fluid whose rod-shaped molecules all tend to point the same way, disturb that alignment and push on each other. The authors built a numerical method that computes these interactions quickly and accurately, including in "active" fluids that flow on their own. They report several examples, such as how the fluid's activity changes how confined bodies interact and how the anchoring strength at a body's surface can set which way a gear-shaped body rotates.
- **Why it matters**: Computing how particles interact through a liquid crystal's alignment field matters for designing soft materials and active fluids that organize themselves. The text reports that the standard formula was incomplete for bodies that wind the alignment by half-turns, and that the corrected method is used on several examples; its wider practical reach beyond these examples is not stated in the text.
- **Background needed**: - Nematic liquid crystal: a fluid whose molecules align along a common direction, described by a "director" angle at each point.
- Anchoring strength: how strongly the molecules are forced to align at a surface.
- Topological charge / half-integer winding: the director can rotate by half a turn around a body, and this count is conserved; defects are places where the alignment is singular or sharply varying.
- Pseudodefect: a smooth but rapid rotation of the director near a surface, hard to resolve numerically at strong anchoring.
- Active nematic: a fluid whose self-propelled constituents (e.g., swimming cells or filaments) generate internal stresses and flow.
- Extensile/contractile: whether active stresses push the fluid apart (extensile) or pull it together (contractile).
- Boundary integral method: a numerical technique that reduces a problem in a region to quantities computed only on its boundaries.
- One-constant approximation: a simplifying assumption that treats all three elastic distortion modes as having the same stiffness. · level: research-level

<details><summary>Original abstract</summary>

Bodies in a nematic liquid crystal (LC) interact through the elasticity of the fluid medium. In an active nematic, bodies also interact through the fluid flow generated by active stresses. To rapidly and accurately compute these interactions, we develop a boundary integral formulation in the one-constant approximation of LC elasticity in the limit of small rotational viscosity (an elastostatic limit) in two dimensions. Since a director field can generically wind around an immersed boundary by a half-integer turn, the standard Green's representation of the director angle is shown to be incomplete. We complete the formulation by decomposing the director angle into a single-valued part, and a collection of multivalued harmonic functions placed in a virtual domain, which carry the topological charges of each immersed body. Discretization and quadrature choices are motivated by the need to resolve topological pseudodefects, where the director angle undergoes a smooth but rapid variation near a surface, particularly at large surface anchoring strength. Numerous examples are provided, from activity-influenced elastic interactions between confined bodies, to the tuning of rotation direction of a gear-like body by the LC anchoring strength. We show that an extensile bend-driven active flow can stabilize fluid-body interactions, and that the instant a generic body is introduced into an elastostatic active nematic, the fluid velocity becomes logarithmically unbounded.

</details>

### [Pattern formation for weakly interacting particles in three dimensions](https://arxiv.org/abs/2612.31210)
*Ana Djurdjevac, John Bell* · `cond-mat.soft` · arXiv:2612.31210v1 · relevance 0.11

- **In one sentence**: Simulations of a regularized Dean-Kawasaki equation with a soft-core GEM-3 potential study how weakly interacting, overdamped particles cluster in three dimensions, including amorphous glass-like states, hysteresis near the critical diffusion coefficient, noise-induced nucleation, and a coarse-grained model for cluster positions and masses.
- **In plain words**: This paper looks at how many tiny particles that gently repel each other, and that jiggle around in a thick fluid, can bunch together into clumps even though they never attract. In two dimensions such clumps are known to form hexagonal patterns. Using computer simulations, the authors show that in three dimensions the clumps are often disordered, glass-like arrangements, and that near a critical level of random jiggling they can switch between states depending on history, with some runs forming ordered crystals and others disordered or polycrystalline structures.
- **Why it matters**: It extends a known two-dimensional pattern-formation result to three dimensions, where the structures are less regular, and it offers a simpler reduced model that tracks clusters rather than every particle. The text does not establish applications, so any connection to practical systems is unclear from this abstract alone.
- **Background needed**: - Overdamped limit: particles move through a viscous fluid so strongly that inertia is negligible; their motion is set by forces and random kicks.
- Soft-core repulsive potential: particles push each other away but with a finite, bounded force, so they can overlap somewhat; GEM-3 is one specific functional form of this.
- Dean-Kawasaki equation: a field equation describing the density of many interacting random-walking particles, rather than tracking each particle.
- Regularized version: a smoothed form of that equation, used so simulations are numerically stable.
- Critical diffusion coefficient: the amount of random jiggling below which clustering occurs; a subcritical bifurcation means the transition can show hysteresis (the state depends on the path taken).
- Structural order parameters: numerical measures of how crystal-like or disordered a local arrangement is.
- Nucleation: the spontaneous start of a new ordered region, here driven partly by noise. · level: research-level

<details><summary>Original abstract</summary>

Weakly interacting particles in the overdamped limit can form clusters of particles even when the interaction potential is everywhere repulsive. In two dimensions, it is well known that these clusters have a hexagonal symmetry. Here, we examine the structure formed by clusters in three dimensions. Our results are based on simulations using a regularized Dean-Kawasaki equation with a soft-core GEM-3 potential. We show that in three dimensions well below the critical diffusion coefficient, the clusters form an amorphous glassy structure. We then investigate the behavior of the system near the critical diffusion coefficient. Our simulations show hysteresis associated with a subcritical bifurcation as was seen in two dimensions. We observe a variety of structures, ranging from disordered configurations to polycrystals and single crystals. We use several structural order parameters from soft matter physics, computational condensed matter physics and atomistic materials science to categorize the different structures. We also show that noise induces nucleation above the deterministic stability limit. Finally, we develop a coarse-grained model for the evolution of cluster positions and masses that reproduces the full Dean-Kawasaki dynamics in most of the cases studied.

</details>

## AI for chemistry and materials

### [Deep machine learning interatomic potential for vanadium oxide](https://arxiv.org/abs/2612.29459)
*Jemal Yimer Damte, Hassan Ataalite, Jiri Houska* · `cond-mat.mtrl-sci` · arXiv:2612.29459v1 · relevance 0.27

- **In one sentence**: A deep-learning interatomic potential for vanadium dioxide and related vanadium oxides, trained on DFT+U reference data across several polymorphs, stoichiometries, defects, surfaces and finite temperatures, validated mainly on the R and M1 phases.
- **In plain words**: Vanadium dioxide is a material that changes how it reflects light when heated, which makes it useful for smart windows and similar devices. This paper builds a fast computer model that predicts how the atoms in this material pull on each other, so simulations can run far more cheaply than full quantum calculations. The authors report that the model reproduces energies, forces, lattice sizes, thermal expansion, atomic spacing patterns and stiffness for the key phases, with the stiffness values reported as about 141 GPa for the R phase and 130 GPa for the M1 phase.</plain>
<parameter name="why">A validated, cheaper model of this kind lets researchers simulate larger systems and longer times for a technologically relevant material than direct quantum calculations allow. The text does not show how well it performs on properties beyond those tested, or in real device conditions, so its wider usefulness is untested here.
- **Background needed**: - Interatomic potential: a mathematical rule giving the energy and forces between atoms from their positions; it replaces slow quantum calculations in simulations.
- Machine-learning potential: such a rule fitted to many reference quantum calculations, here using a deep neural network.
- Density functional theory (DFT): a standard quantum-mechanical method for computing material energies; DFT+U adds a correction for strongly interacting electrons such as vanadium 3d states.
- Polymorphs: the same chemical composition arranged in different crystal structures (for example R and M1 phases of VO2).
- Thermochromic: changes optical properties with temperature; VO2 switches its reflectivity near room-to-warm temperatures.
- Concurrent learning: iteratively adding new simulated configurations to the training set where the model is uncertain.
- RMSE (root-mean-square error): a typical size of prediction error; meV/atom and eV/Å are energy and force units.
- Young's modulus: a measure of material stiffness. · level: research-level
- Matched keywords: interatomic potential

<details><summary>Original abstract</summary>

Vanadium dioxide is a technologically important thermochromic material with many applications. A deep machine learning interatomic potential was developed for VO2 using density functional theory reference data spanning its thermochromic polymorphs VO2 (R) and VO2 (M1), non-thermochromic polymorphs VO2 (A) and VO2 (B), other stoichiometries including V2O3, V3O5, V3O7 and V2O5, scaled bulk cells, vacancy-containing configurations, low-index surfaces, and finite-temperature environments. The reference calculations employed DFT+U with the effective Hubbard U parameter applied to V 3d states, while the configurational space was progressively expanded through concurrent learning over 300-1200 K. For example, independent phase- and temperature-resolved tests yielded energy RMSE values of 2.70-4.93 meV/atom and force RMSE values of 0.144-0.233 eV/Angstrom for VO2 (R) and (M1), as well as reasonably reproduced lattice parameters, linear thermal expansion coefficients and partial radial distribution functions. Stress-strain simulations performed along all three Cartesian directions yielded Young's moduli of approximately 141 GPa for VO2 (R) and 130 GPa for VO2 (M1). Overall, the developed potential provides an accurate and computationally efficient description of the energetic, structural, thermal, and mechanical behavior of the principal VO2 phases, while calculations for additional VO2 polymorphs and VOx stoichiometries provide broader structural assessments beyond the primary R/M1 validation set.

</details>

### [Scalable Wannier Hamiltonian learning with long-range electrostatics for dynamically disordered materials](https://arxiv.org/abs/2612.30008)
*Haobo Wang, Fan Zheng* · `cond-mat.mtrl-sci` · arXiv:2612.30008v1 · relevance 0.25

- **In one sentence**: A scalable machine-learning framework that predicts electronic Hamiltonians (the matrices describing electron energies and couplings) for dynamically disordered MAPbI3 supercells of over one million atoms, using a graph neural network with long-range electrostatics and a Wannier-basis model.
- **In plain words**: Researchers studied how the electrons in a lead-halide perovskite solar-absorber material behave when its atoms are constantly jiggling at room temperature. They built a method that pairs a machine-learned model of atomic motion with a machine-learned model of electron behaviour, so very large simulations become feasible. The text reports that including long-range electrical forces was important for getting the electronic structure right, and that the approach was used to estimate band gaps and optical absorption at finite temperature.
- **Why it matters**: Perovskite materials are of interest for solar cells, and their properties depend on disordered atomic motion that small simulations miss, so a scalable route could help link structure to optical behaviour. The text does not compare against experiment or other methods in the summary given, so the practical impact is not yet established.
- **Background needed**: - Electronic Hamiltonian: a matrix that encodes the energies and interactions of electrons in a material; solving it gives band structure.
- Wannier functions: localized, atom-like orbitals used as a compact basis for describing electrons in solids.
- Machine-learned interatomic potential: a trained model that predicts the forces between atoms much faster than quantum calculations, enabling long molecular dynamics runs.
- Graph neural network: a neural network that operates on atoms as nodes and their neighbourhoods as edges.
- Long-range electrostatics: the Coulomb (charge) interactions that extend beyond nearest neighbours and matter in ionic, polar materials.
- Band gap and optical absorption: the energy needed to excite electrons, and which light wavelengths a material absorbs.
- Spin-orbit coupling: a relativistic effect that shifts electron energy levels, important for heavy elements like lead and iodine. · level: research-level
- Matched keywords: molecular, interatomic potential

<details><summary>Original abstract</summary>

Machine-learned electronic Hamiltonians enable large-scale electronic-structure simulations, but achieving both accuracy and scalability in dynamically disordered bulk materials remains challenging. Here, we develop a scalable computational framework using methylammonium lead iodide (MAPbI$_3$) as an example. By combining a Wannier Hamiltonian model with a machine-learned interatomic potential, this framework enables molecular dynamics simulations and Hamiltonian prediction for systems exceeding one million atoms. We design a graph neural network that integrates local atomic environments and long-range electrostatics, achieving accurate Hamiltonian predictions across supercells of different sizes and shapes. Our results demonstrate that long-range electrostatic interactions are critical for accurately predicting the electronic structure of dynamically disordered materials such as MAPbI$_3$ supercells. We further calculate electronic band gaps and optical absorption spectra at a finite temperature with spin-orbit coupling. It illustrates the potential of our approach to investigating structure-property relationships in dynamically disordered materials.

</details>

## Biochemistry

### [MRN and the BRCA1-WRN-exonuclease axis remove DNA-PK from DNA ends to promote homologous recombination](https://www.biorxiv.org/content/10.64898/2026.12.18.775102v1)
*Ceppi, I.; Barwacz, S. A.; Cazorla, R. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.18.775102 v1 · relevance 0.05

- **In one sentence**: Reconstitutes a pathway in which the MRN-CtIP incision licenses BRCA1-stimulated WRN 3'-5' exonuclease to strip DNA-PK/KU from double-strand break ends, enabling homologous recombination, with single-molecule and cellular support.
- **In plain words**: When both strands of a DNA molecule break, the cell must repair them, and one route (homologous recombination) needs the broken ends to be cleared of a protein complex called DNA-PK that otherwise sends them down a quicker, error-prone repair path. This paper rebuilds that clearing step in a test tube and checks it in cells. The authors report that an enzyme called WRN, which cuts DNA, removes DNA-PK from broken ends after another enzyme complex has made the first cut, and that BRCA1 boosts this.</plain>
<parameter name="why">It explains how the cell switches a break from one repair route to the other, which matters for cancer biology and for understanding Werner syndrome, a premature-aging disorder linked to WRN. The text reports that Werner-associated mutations in the WRN exonuclease domain impair DNA-PK removal, which may connect the two, though the text does not establish a disease mechanism directly.</why>
<parameter name="background">- DNA double-strand break: both strands of the DNA helix are cut; it is dangerous and must be repaired.
- Two repair routes: non-homologous end-joining (NHEJ) rejoins ends quickly, often imperfectly; homologous recombination (HR) uses an identical copy as a template and is more accurate but needs the ends trimmed back (resection).
- DNA-PK and KU: protein complexes that bind break ends and favour NHEJ; they must be removed before HR can start.
- MRN/CtIP, BRCA1: proteins that make the initial cut and promote HR.
- WRN: a helicase/exonuclease enzyme; its exonuclease activity chews DNA from one end. Mutations cause Werner syndrome.
- Single-molecule biochemistry: watching individual molecules to measure how long a protein stays bound.
- MiDAS (mitotic DNA synthesis): DNA copying during cell division at replication-associated breaks.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

DNA double-strand breaks (DSBs) are repaired either by non-homologous end-joining (NHEJ) or resection-driven homologous recombination (HR). To facilitate access to DSB ends for the resection machinery, the NHEJ factor DNA-PK must be removed from DSB ends, although how this is achieved is not fully understood. Here, we reconstitute a pathway that removes DNA-PK from DNA ends and promotes HR. Our data reveal that the WRN 3'-5' exonuclease efficiently removes DNA-PK from DSBs following MRN-CtIP-mediated incision, and that this activity is stimulated by BRCA1 and depends on the interaction between WRN and KU. Single-molecule biochemistry confirms that WRN shortens the lifetime of KU-DNA complexes. Furthermore, cellular analyses show that WRN promotes KU removal from replication-associated DSBs, and WRN-KU interactions are required for HR-mediated mitotic DNA synthesis (MiDAS). We show that Werner syndrome-associated mutations in the WRN exonuclease domain impair DNA-PK displacement from DNA ends. We therefore propose a model in which MRN-CtIP incision licenses WRN exonuclease, stimulated by BRCA1, to remove DNA-PK from DSBs to initiate HR. WRN helicase then acts later in long-range resection5,6. Together, our data provide insights into how BRCA1 channels NHEJ intermediates towards HR, and how WRN dysfunction may contribute to genome instability and premature aging.

</details>

### [Acid chloride-based proximity labeling maps dynamic protein neighborhoods](https://www.biorxiv.org/content/10.64898/2026.12.14.773933v1)
*Momirov, J.; Pani, S.; Qiu, T. et al.* · `biochemistry` · bioRxiv doi:10.64898/2026.12.14.773933 v1 · relevance 0.04

- **In one sentence**: BAP-ID, a proximity labeling method in which a targeted bacterial esterase unmasks a short-lived acid chloride that tags nearby proteins within seconds to minutes, is used to map compartment and receptor neighborhoods in living cells.
- **In plain words**: Cells are crowded, and the groups of proteins that sit near a given protein change quickly, but the usual ways of mapping them are slow or damaging to the cell. This paper describes a tagging method that uses an engineered bacterial enzyme to switch on a reactive chemical near a chosen spot, which then attaches to nearby proteins within minutes. The authors report that it separated the protein contents of compartments such as the nucleolus and tracked the neighbors of two growth-factor receptors, HER2 and EGFR, including after stimulation.
- **Why it matters**: Mapping protein neighborhoods quickly and without radicals or light could help study signaling events that last only minutes, such as responses to growth factors in cancer cells. The text reports specific accuracy figures for compartment assignment, but it does not show how the method performs across other systems, so its broader value is still to be tested.
- **Background needed**: - Proximity labeling: a method that tags proteins lying close to a chosen "bait" protein, so they can later be identified by mass spectrometry (a tool that weighs and identifies protein fragments).
- Acid chloride: a highly reactive chemical group that attaches to other molecules; here it is generated only where the enzyme is present.
- Esterase: an enzyme that cuts ester bonds, used here to remove a protective mask and release the reactive group.
- Nucleolus: a membraneless region inside the cell nucleus where ribosome parts are made.
- HER2 and EGFR: cell-surface receptor proteins that relay growth signals and are important in some cancers.
- Extracellular vesicles: small bubbles of membrane released by cells that carry proteins and other material.
- Oxidative stress: damage caused by reactive oxygen molecules, which some earlier labeling methods generate. · level: research-level

<details><summary>Original abstract</summary>

Protein function depends on local neighborhoods that are transient, crowded and destroyed by the cell disruption often required to analyze them. Existing proximity labeling methods either act too slowly to capture minute-scale dynamics or impose oxidative or photochemical stress. Here we introduce BAP-ID (Bioorthogonal Acylating agents for Proximity labeling and IDentification), which pairs a targetable bacterial esterase (BS2) with a masked acid chloride probe. Local enzymatic unmasking generates a short-lived acid chloride that acylates solvent-exposed nucleophiles on nearby proteins within seconds to minutes, without radicals, oxidants or illumination. Genetically encoded, compartment-targeted BS2 resolved the proteomes of intracellular compartments, including the membraneless nucleolus, assigning >97% of nuclear-enriched and 83-89% of nucleolar-enriched proteins correctly. Fusing BS2 to high-affinity binders directed labeling to endogenous HER2 and EGFR without modifying the target cell, resolving their surface neighborhoods and remodeling within minutes of growth factor stimulation or stress response. This revealed stimulus-specific GTPase regulators and surface-exposed histone H1-0 on HER2-positive extracellular vesicles.

</details>

## Pharmacology and drug discovery

Nothing notable this time.

## Computational and systems biology

### [From Sequence to Mechanism: Interpretable Machine Learning and Multiscale Molecular Analysis of Spectral Tuning in Microbial Rhodopsins](https://www.biorxiv.org/content/10.64898/2026.12.12.773608v1)
*Pandey, S. K.; Naik, A.; Patel, J. S.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.12.773608 v1 · relevance 0.07

- **In one sentence**: An interpretable XGBoost model trained on 878 microbial rhodopsin sequences predicts absorption maximum (λmax) with R² 0.91, and SHAP analysis plus MD and QM/MM simulations are used to explain the effects of two KR2 mutants, G153V and S254M.
- **In plain words**: Microbial rhodopsins are light-sensitive proteins used in research tools such as optogenetics, and their color of light absorption is a key property that is slow to measure in the lab. This paper builds a machine learning model that predicts that color from a protein's amino acid sequence, then uses explanation tools to pick out residues that seem to matter and simulates how two mutations change the protein's structure and electronic behavior.
- **Why it matters**: Being able to predict light absorption from sequence alone could help researchers choose which protein variants to test, saving lab effort. The mechanistic part, linking model-flagged residues to structural and electronic changes, is the more novel angle, though the text reports simulations on only two mutants and does not show how well the approach generalizes beyond this dataset.
- **Background needed**: - Rhodopsins: light-sensitive membrane proteins that contain a light-absorbing molecule (retinal) and are used as optogenetic switches.
- Absorption maximum (λmax): the wavelength of light a protein absorbs most strongly; its color, in nanometers.
- Machine learning regression: training a model on known examples to predict a number; R² measures how well predictions track true values (1 is perfect), and mean absolute error is the typical size of a miss.
- XGBoost: a widely used tree-based machine learning method.
- SHAP: a method that estimates how much each input feature pushed a prediction up or down.
- Molecular dynamics (MD): computer simulation of how atoms move over time.
- QM/MM: a hybrid method that treats the light-absorbing site with quantum mechanics and the rest of the protein with simpler classical physics.
- Bond-length alternation: differences between neighboring bond lengths in the retinal's chain of alternating bonds; it relates to how far electrons are spread along that chain and thus to color. · level: research-level

<details><summary>Original abstract</summary>

Microbial rhodopsins are light-sensitive membrane proteins widely used in optogenetics and bioengineering. Their functional properties are largely determined by the absorption maximum ({lambda}max), making accurate prediction and mechanistic understanding of spectral tuning essential for rational protein engineering. Experimental characterization of {lambda}max remains labor-intensive, whereas computational approaches such as molecular dynamics and hybrid quantum mechanics/molecular mechanics calculations are computationally demanding and difficult to scale. Although machine learning (ML) models have shown promise for {lambda}max prediction, the molecular mechanisms underlying ML-derived spectral determinants remain poorly understood. Here, we present an interpretable ML framework that combines sequence-based prediction with multiscale molecular analysis to identify residues associated with spectral tuning and investigate their molecular effects. Using a dataset of 878 microbial rhodopsin sequences, we evaluated multiple classical ML regressors. The best-performing XGBoost model achieved a test-set coefficient of determination (R2) of 0.91 and a mean absolute error of 6.5 nm. SHAP-based interpretation identified key chromophore-proximal residues associated with {lambda}max prediction and prioritized two experimentally characterized mutations for mechanistic investigation in Krokinobacter rhodopsin 2 (KR2): the blue-shifted G153V and red-shifted S254M variants. Molecular dynamics simulations revealed distinct local structural changes in the two mutants. S254M expands and hydrates the retinal-binding pocket, promoting a more planar retinal conformation. In contrast, G153V introduces local steric constraints that contribute to retinal distortion. Subsequent bond-length alternation analysis of the QM/MM-optimized structures revealed increased bond-length alternation in G153V, consistent with reduced {pi}-conjugation, whereas S254M remained comparable to the wild type. Together, these results connect sequence-based predictions with structural and electronic changes associated with spectral tuning. The proposed framework provides a practical approach for prioritizing variants and investigating the molecular basis of spectral tuning in microbial rhodopsins, with potential applications in rational protein engineering.

</details>

### [SenSeeQ reveals the heterogeneity of cellular senescence via cell-type-specific machine learning](https://www.biorxiv.org/content/10.64898/2026.12.13.773641v1)
*Krizhanovsky, V.; Akiva, H.* · `bioinformatics` · bioRxiv doi:10.64898/2026.12.13.773641 v1 · relevance 0.07

- **In one sentence**: SenSeeQ is a machine-learning framework that uses support vector machine feature selection on single-cell and single-nucleus RNA data to derive cell-type-specific senescence gene signatures in human lung and brain tissue and in mouse Alzheimer's models.
- **In plain words**: Cells that have stopped dividing but do not die, called senescent cells, build up with age and in diseases, yet they are hard to spot because their gene activity varies a lot. This paper presents a computer tool, SenSeeQ, that looks at gene activity in individual cells from lung and brain samples and learns which genes mark senescence within each cell type. The authors report that the marker genes differ substantially between cell types, with little overlap, and that some cell types contribute more senescence-linked burden in lung disease and Alzheimer's disease.
- **Why it matters**: Many senescence studies rely on a fixed list of marker genes, which may miss states that depend on the cell type and disease. If the cell-type-specific view holds up, it could help target senescent cells more precisely in age-related disease, though the text alone does not show how well the tool performs against other methods or whether the findings translate to treatments.
- **Background needed**: - Cellular senescence: a state in which a cell permanently stops dividing but stays alive and can release inflammatory signals; it has roles in aging, wound healing and preventing cancer.
- Single-cell and single-nucleus RNA sequencing: methods that measure which genes are active in each individual cell (or cell nucleus), revealing mixtures of cell types within a tissue.
- Gene signature: a set of genes whose combined activity is used as a marker of a cell state.
- Support vector machine: a standard classification method that learns a boundary separating two groups (here, likely senescent and non-senescent cells) from their measured features.
- Feature selection: choosing the subset of genes that best distinguishes the groups.
- The text is an abstract only; methods details, validation and numerical results are not included here. · level: research-level

<details><summary>Original abstract</summary>

Cellular senescence contributes to aging and age-related disease, supports tissue regeneration, and suppresses tumorigenesis. However, accurate identification of senescent cells in complex tissues remains challenging due to the heterogeneity of their molecular signatures. Existing approaches often rely on predefined senescence-associated gene signatures, limiting their ability to capture context-dependent senescence states. Here, we introduce SenSeeQ, a machine learning-based computational framework for identifying and characterizing cell-type-specific senescence signatures in single-cell and single-nucleus RNA sequencing datasets. SenSeeQ integrates biologically informed senescence scoring with support vector machine-based feature selection and classification to derive predictive molecular signatures within individual cell populations. Applying SenSeeQ to human lung and brain transcriptomic datasets reveal substantial heterogeneity of senescence-associated transcriptional signatures, with limited overlap in predictive features across cell types. Our analyses identify cell types that contribute to the senescence-associated cellular burden in lung diseases and in Alzheimer's disease in humans and in mouse models. Together, our findings reveal the cell-type-dependent nature of senotypes and demonstrate the potential of SenSeeQ to dissect the molecular heterogeneity of cellular senescence across tissues and disease contexts.

</details>

## Neuroscience

### [Diffusion MRI Signatures in Subdivisions of the Cingulum Across the AD Risk Continuum](https://www.biorxiv.org/content/10.64898/2026.12.17.775030v1)
*Mezzano, S.; Roberts, R. P.; Dell'Acqua, F. et al.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.17.775030 v1 · relevance 0.05

- **In one sentence**: Cohort study of diffusion MRI metrics (mean diffusivity, mean kurtosis, and hindrance-modulated orientational anisotropy) in three segmented subdivisions of the cingulum white matter bundle across control, subjective cognitive decline, amnestic MCI and Alzheimer's dementia groups in the New Zealand Dementia Prevention Research Clinics.
- **In plain words**: This study looks at a long bundle of nerve fibres deep in the brain that links regions involved in memory and navigation, and asks whether its separate parts show early signs of Alzheimer's disease. The researchers scanned 348 people across four clinical groups, from unimpaired controls to people with dementia, and measured how water moves through three sections of the bundle. The parahippocampal section showed group differences on all three measures, and its kurtosis (a measure of how non-uniform the tissue is) rose and then fell across the groups, peaking in people with subjective cognitive decline.
- **Why it matters**: Finding a sensitive, early marker of change in specific brain pathways could help in detecting disease before major symptoms appear. The authors suggest the raised kurtosis in subjective cognitive decline may reflect an early glial (support-cell) response, but the text itself says this needs longitudinal and biomarker testing, so it remains a hypothesis.
- **Background needed**: - Diffusion MRI infers tissue microstructure from how water molecules move through brain tissue.
- The cingulum is a white matter bundle (bundles of myelinated nerve fibres) linking frontal, parietal and medial temporal regions.
- Mean diffusivity reflects overall water movement; mean kurtosis reflects how far water movement departs from simple, unrestricted diffusion.
- Subjective cognitive decline: a person reports memory or thinking worries without measurable impairment on tests.
- Amnestic mild cognitive impairment: measurable memory problems that do not yet meet the threshold for dementia.
- Linear mixed-effects models: statistical models that account for repeated or grouped measurements.
- Cross-sectional design: data were collected at one time point, so changes over time were not observed. · level: research-level

<details><summary>Original abstract</summary>

The cingulum is a major white matter bundle linking frontal, parietal and medial temporal cortices, supporting memory, executive function and spatial navigation. It is consistently reported as a white matter structure affected early in neurodegenerative diseases, including Alzheimer's disease. Yet the cingulum is not uniform: fibres join and leave along its length, suggesting varied connections and functions. Examining its subgenual, retrosplenial and parahippocampal subdivisions separately and reconstructed from each participant's own tractogram, may therefore offer sensitivity to early disease-related change and specificity to individual cognitive functions. We analysed diffusion MRI data from 348 participants in four clinically derived subgroups attending the New Zealand Dementia Prevention Research Clinics: cognitively unimpaired controls (n = 63), subjective cognitive decline (n = 87), amnestic mild cognitive impairment (n = 157) and Alzheimer's disease dementia (n = 41). Subdivisions were segmented from a cohort-level tractogram with streamlines projected back to each participant's native space. Mean diffusivity, mean kurtosis and hindrance-modulated orientational anisotropy were extracted and compared across subdivisions and groups with linear mixed-effects models, and correlated with cognition, adjusting for age, sex and education. All three metrics differed between subdivisions (all P < 0.001). Between group differences in the parahippocampal cingulum were evident for all three microstructural metrics; the subgenual cingulum differed between groups for mean diffusivity only, and the retrosplenial cingulum did not differ between groups. Parahippocampal mean diffusivity was highest in Alzheimer's disease dementia; however, mean kurtosis followed an inverted-U pattern that peaked in subjective cognitive decline. Parahippocampal diffusion metrics were most strongly associated with episodic memory. Raised kurtosis in subjective cognitive decline may reflect an early glial response preceding neurodegeneration, which warrants longitudinal and biomarker validation.

</details>

### [One rule to wire them all: head direction rings and grid tori](https://www.biorxiv.org/content/10.64898/2026.12.18.775151v1)
*Barry, C.; de Cothi, W.; Shipley, S.* · `neuroscience` · bioRxiv doi:10.64898/2026.12.18.775151 v1 · relevance 0.05

- **In one sentence**: A computational model shows that spontaneous wave patterns in a developing sheet of neurons, combined with Hebbian learning, can wire up a ring attractor (head direction) or a toroidal attractor (grid cells), with the wave shape set by the cells' operating point on their input-output curve.
- **In plain words**: Brain cells that track head direction and position in space seem to be wired up early in life, before an animal explores. This paper asks what simple developmental rule could build both of these wiring layouts. The authors simulated a sheet of model neurons whose random background activity turns into travelling waves, and found that the shape of those waves depends on how the cells respond to input: bands give a ring-like wiring, and hexagonal lattices give a donut-like (torus) wiring.
- **Why it matters**: It offers a single, testable developmental explanation for two well-known spatial circuits, and it makes a specific prediction about how their phase is laid out across brain tissue. The text says published mouse entorhinal recordings favour that prediction, but the full strength of that support depends on data the summary does not show.
- **Background needed**: - Attractor: a network whose activity settles into a stable pattern; a continuous attractor can hold any position along a smooth shape such as a ring or torus.
- Head direction cells: neurons that fire according to which way an animal is facing; their population activity forms a ring.
- Grid cells: neurons in the entorhinal cortex that fire in a hexagonal grid across space; their population activity forms a torus.
- Hebbian plasticity: the rule that connections strengthen between cells that fire together ("cells that fire together wire together").
- Input-output curve: how strongly a neuron fires for a given input; the "firing threshold" is the input level where firing starts.
- Spontaneous waves: activity that arises without external input, seen in young developing brains. · level: research-level

<details><summary>Original abstract</summary>

Head direction cells and grid cells are held to be the clearest examples of continuous attractors in the mammalian brain, a ring and a torus of population activity. Hallmarks of these attractors appear in young animals before they explore, suggesting that both are established during development rather than learned from the environment. Yet the developmental rules that configure these attractors are unknown. We modelled a developing sheet of neurons in which interactions between cells organise unstructured spontaneous activity into periodic waves that propagate across the sheet, while Hebbian plasticity learns from them. The waves took one of two forms, set by how the cells responded to input. Where cells operated in the linear range of their input-output curve, the waves formed bands; where they operated near firing threshold, so that an increase in input raised their firing more than an equal decrease lowered it, they formed a hexagonal lattice. Hebbian learning from propagating bands produced recurrent connectivity that supported a ring attractor, and learning from an obliquely propagating lattice produced a toroidal attractor. More complex patterns did not persist, and a periodic pattern in two dimensions repeats along at most two independent directions, so a torus is the most complex attractor that such a sheet can produce. This framework predicts that attractor phase is distributed topographically across the adult tissue, repeating periodically; published recordings from mouse entorhinal cortex favour such a map. Thus, a single developmental rule is sufficient to configure both of these continuous attractors, each inheriting its shape from a pattern set chiefly by the operating point of the cells.

</details>

## Genetics and genomics

### [A catalog of genetic variation in the MHC region obtained by whole-genome sequencing of public datasets](https://www.biorxiv.org/content/10.64898/2026.12.17.773841v1)
*Andrade, H. S.; Silva, N. S. B.; Marostica, A. S. et al.* · `genomics` · bioRxiv doi:10.64898/2026.12.17.773841 v1 · relevance 0.08

- **In one sentence**: A resource paper that reprocesses whole-genome sequencing data from 5,352 people to release phased SNP and InDel variants across 3.45 Mb of the MHC, with HLA allele calls up to 4-field resolution for 16 genes, on GRCh38 coordinates.
- **In plain words**: The MHC is a dense stretch of human chromosome 6 that carries genes for immune recognition, and its HLA genes are famously hard to read accurately from sequencing data. The authors reanalysed genome sequences from about 5,000 people in public datasets and the Brazilian SABE cohort, producing a catalog of genetic variants, HLA gene types, and long stretches of inherited DNA (haplotypes) in this region. They report that comparisons with other HLA typing methods and long-read sequencing supported the accuracy of their calls, and they illustrate uses by looking at links between HLA diversity, population history, and ancestry.
- **Why it matters**: Because HLA genes matter for transplantation, infection, and autoimmune disease, a shared, phased, genome-coordinate resource could make it easier to include this region in genome-wide studies and to build HLA imputation tools. The text does not show direct disease findings, so its impact on clinical work is a possibility rather than a demonstrated result.
- **Background needed**: - MHC (major histocompatibility complex): a densely packed region of chromosome 6 containing immune genes, including the HLA genes.
- HLA alleles: variant forms of immune genes; "4-field resolution" is a naming scheme that specifies the allele at the finest protein-level detail.
- SNPs and InDels: single-letter DNA changes and short insertions or deletions.
- Phasing: working out which variants sit on the same chromosome copy, giving haplotypes.
- Haplotype: a set of variants inherited together along one chromosome.
- GRCh38: the standard human reference genome build that coordinates refer to.
- Imputation: predicting unmeasured variants from known nearby ones, often used in genetic association studies.
- Long-read sequencing: a sequencing method that reads longer DNA fragments, used here as an independent check. · level: research-level

<details><summary>Original abstract</summary>

Understanding the genetic architecture and evolutionary history of the MHC region requires investigating HLA alleles within their broader genomic context. However, most available genomic resources do not integrate high-resolution HLA allele calls with phased genetic variation across the MHC. Here, we generated a genomic resource that combines genetic variants, high-resolution HLA alleles calls, and extended MHC haplotypes across diverse human populations. To do so, we analyzed whole-genome sequencing data from 5,352 individuals from the 1000 Genomes Project, the Human Genome Diversity Project, and the Brazilian SABE cohort using a computational pipeline that first remapped reads with hla-mapper to minimize alignment bias, followed by variant calling, read-aware and probabilistic haplotype phasing, and HLA allele reconstruction. The resulting dataset comprises phased SNPs and InDels spanning 3.45 Mb of the MHC, along with allele calls at up to 4-field resolution for 16 classical and non-classical HLA and non-HLA genes within the MHC. All genetic variants are presented using the same coordinates as the GRCh38 reference genome, enabling the integration of MHC variation into genome-wide analyses. Comparisons with independent HLA typing and long-read sequencing datasets supported the accuracy of HLA allele calls and extended MHC haplotypes. We demonstrate the potential of this resource by exploring the relationships between HLA diversity, demographic history, genetic ancestry, and extended haplotype structure. By integrating multiple levels of variation within a common genomic framework, this resource opens new opportunities to investigate MHC diversity and evolution, develop HLA imputation strategies, and interpret disease associations across diverse populations.

</details>

### [Population Structure, Hybridization, and Repeatable Patterns of Exceptional Hybrid Ancestry Across North American Alloberberis Lineages](https://www.biorxiv.org/content/10.64898/2026.12.17.774927v1)
*Ellis, B.; Zalmat, A.; Mottet, A. et al.* · `genetics` · bioRxiv doi:10.64898/2026.12.17.774927 v1 · relevance 0.07

- **In one sentence**: A population genomic and morphometric study of four nominal Alloberberis species that uses chloroplast ancestry and Bayesian genomic cline analysis to test how well taxonomy, genetic structure, and leaf-shape variation align, and to characterize hybridization directionality and repeatable locus-specific ancestry patterns across two hybrid zones.
- **In plain words**: Plant species are often named by looking at their appearance, but their genes do not always follow those names, especially where related species interbreed. This paper looks at four named Alloberberis plant groups in North America, comparing their genes, their physical shape, and their mixing at two places where they hybridize. The authors report that genetics and appearance only partly match the existing names, that some genetic groups had not been recognized before, and that certain gene regions behave similarly in both hybrid zones.
- **Why it matters**: The work bears on a basic question in evolution: whether genetic differences that build up before two groups mix predictably shape which parts of their genomes are passed on in hybrids. The text suggests some consequences of hybridization may repeat across different settings, which could matter for how species boundaries are drawn, though the abstract alone does not show how broadly this holds beyond this genus.
- **Background needed**: - Hybridization: when two related groups interbreed and produce offspring with mixed ancestry.
- Chloroplast: the energy-producing structure in plant cells; it carries its own DNA, usually inherited only from the mother plant, so it reveals maternal ancestry.
- Genomic cline: a way of plotting, along the genome, how the share of ancestry from each parent changes; loci that depart from the genome-wide average are said to show "exceptional ancestry."
- Morphometrics: measuring the shape and size of organisms to compare them quantitatively.
- Nominal taxonomy: the species names currently assigned, which may not match genetic groupings.
- Bayesian analysis: a statistical method that estimates parameters while weighing prior assumptions and data uncertainty. · level: research-level

<details><summary>Original abstract</summary>

[bullet] Understanding how genomic and phenotypic divergence accumulates and persists in the face of gene flow is fundamental to explaining the generation and maintenance of biodiversity. This study examines concordance between genetic and phenotypic variation, the extent and directionality of hybridization, and the relationship between parental divergence and locus-specific ancestry across four nominal species within the recently redefined genus Alloberberis. [bullet] Population genomic and morphometric analyses were integrated to evaluate concordance among nominal taxonomy, genetic structure, and phenotypic variation. Chloroplast ancestry and Bayesian genomic cline analyses characterize the directionality of hybridization and locus-specific departures from genome-wide ancestry expectations. [bullet] Genetic and phenotypic variation only partially aligned with nominal taxonomy, revealing previously unrecognized genetic lineages and an intraspecific hybrid zone within A. trifoliolata. The two hybrid zones exhibited contrasting hybrid class compositions and asymmetries in cytoplasmic and nuclear ancestry. Highly differentiated parental loci disproportionately exhibited exceptional ancestry in both hybrid zones, and homologous loci exhibited exceptional ancestry in both zones more frequently than expected by chance. [bullet] These findings suggest that genomic divergence accumulated prior to hybridization influences subsequent patterns of locus-specific ancestry and that some genomic consequences of hybridization are evolutionarily repeatable despite distinct demographic, geographic, and evolutionary contexts.

</details>

## Cell and molecular biology

### [Maternal RNA dynamics and energy-store changes during early embryogenesis in the kissing bug Rhodnius prolixus](https://www.biorxiv.org/content/10.64898/2026.12.14.773918v1)
*Berni, M.; Coelho, V.; de Brito, T. F. et al.* · `developmental biology` · bioRxiv doi:10.64898/2026.12.14.773918 v1 · relevance 0.10

- **In one sentence**: RNA-seq, RT-qPCR and energy-store measurements of the first 12 hours of Rhodnius prolixus (kissing bug) embryogenesis, integrated with a published 12-48 h transcriptome, to map maternal RNA clearance and zygotic gene onset and test for a Zelda/TAGteam promoter signature.
- **In plain words**: Early animal embryos first run on molecules the mother packed into the egg, and later switch on their own genes. This paper studies that switch in the kissing bug, which carries Chagas disease, by comparing unfertilized eggs with embryos from the first 6 and 12 hours after being laid. The authors found that early changes mostly involved RNAs already present in the egg, that key developmental genes such as twist and even-skipped were still undetectable at 12 hours, and that stored glycogen fell while fats rose.
- **Why it matters**: Most of what is known about this maternal-to-embryo handover comes from fruit flies, which develop very quickly. Showing how the timing and the promoter signals differ in a distantly related insect helps test whether the fly-based picture generalizes; the paper's own data are limited (only one retained 0-6 h library for some measures), so the conclusions are provisional.
- **Background needed**: - Maternal-to-zygotic transition (MZT): the stage when the embryo stops relying on mother-supplied RNA and proteins and starts expressing its own genes.
- Transcript / RNA-seq: sequencing of RNA molecules to measure which genes are active and how much; TPM is a standard abundance unit.
- RT-qPCR: a targeted method to measure specific RNAs more precisely.
- Zelda / TAGteam: a transcription factor in fruit flies that binds a short DNA motif in promoters of early genes; used here as a reference signature.
- Promoter: the DNA region just before a gene that controls when it is switched on.
- 3' UTR and introns: non-coding parts of a gene's RNA and DNA; their lengths are associated with RNA stability and expression control.
- Blastoderm: the early embryo stage of a layer of cells forming around the yolk.
- Oxidative phosphorylation: the cell's main energy-producing chemical pathway. · level: research-level

<details><summary>Original abstract</summary>

The maternal-to-zygotic transition (MZT) couples maternal RNA remodeling with the onset of embryonic gene expression, but its timing outside rapidly developing dipterans is poorly resolved. We compared unfertilized eggs of the Chagas disease vector Rhodnius prolixus with embryos at 0-6 h and 6-12 h after oviposition using RNA-seq, RT-qPCR and energy-store measurements, and integrated a published 12-48 h transcriptome series. Abundance-change ranking identified 602 and 524 changed genes across the two intervals. Most early increases (76%) involved transcripts already present in unfertilized eggs, only ten genes rose from <1 to [&ge;]5 TPM by 0-6 h, and zygotic markers such as twist and even-skipped remained undetectable for 12 h. Glycogen decreased and triglycerides increased without coordinated changes in enzyme transcripts, whereas oxidative-phosphorylation transcript abundance dipped in the single retained 0-6 h library. In the published series, 350 candidate genes, including twist, hairy and caudal, increased in abundance from 12 to 48 h. Including public unfertilized and 0 h samples in the early reference reduced the set to 132. The 350 candidates had shorter 3'UTRs and modestly fewer introns in the representative transcript, and their tested proximal promoters showed no Zelda/TAGteam enrichment despite abundant maternal zelda transcripts. Thus, early R. prolixus development is dominated by remodeling of maternal RNAs and energy stores, whereas developmental-regulator transcripts increase from around blastoderm formation, without enrichment of the canonical dipteran promoter signature.

</details>

### [Non-Muscle Myosin 2 is required for INF2-actin mediated regulation of ER-Mitochondrial contacts and mitochondrial division](https://www.biorxiv.org/content/10.64898/2026.12.17.774878v1)
*Ghosh, A.; Tabori, B.; Zavala, M. R. et al.* · `cell biology` · bioRxiv doi:10.64898/2026.12.17.774878 v1 · relevance 0.08

- **In one sentence**: Shows that non-muscle myosin 2A, a contractile motor protein, is needed to turn INF2-nucleated actin filaments into a linker that tethers endoplasmic reticulum to mitochondria, supporting calcium transfer, Drp1 recruitment and mitochondrial division.
- **In plain words**: Cells constantly split their mitochondria, the small power-producing structures inside them, and the membrane network called the endoplasmic reticulum (ER) helps mark where that splitting happens by touching the mitochondria. This paper looks at how filaments of the cell's internal scaffolding, built with help from the INF2 protein, are made to pull the two structures together. The authors report that a motor protein called non-muscle myosin 2A is needed for this, that blocking or removing it reduces ER-mitochondria contacts, and that adding a artificial linker restored calcium transfer, Drp1 recruitment and mitochondrial division in cells lacking the motor.
- **Why it matters**: Mitochondrial division and ER contact sites are linked to normal cell energy use and calcium signalling, so the mechanism may matter for understanding how these processes are controlled. The text does not establish any disease connection, so its wider relevance is uncertain.
- **Background needed**: - Mitochondria are organelles that make cellular energy and divide in a regulated way.
- The endoplasmic reticulum (ER) is a membrane network that physically touches mitochondria at contact sites, which allows calcium to pass between them.
- Actin filaments are protein threads forming the cell's internal scaffold; INF2 is a protein that builds them on these membranes.
- Myosin motor proteins pull on actin filaments to generate contraction; non-muscle myosin 2A is the version found in ordinary cells.
- Drp1 is a protein that gathers at mitochondria and pinches them apart.
- Spire1 is another actin-related protein; the paper reports it affects Drp1 recruitment but not the actin polarity needed for myosin activity. · level: research-level

<details><summary>Original abstract</summary>

INF2-mediated actin filaments play an imperative role in mitochondrial division promoting ER-Mitochondrial contact, ER to Mitochondrial calcium transport and Drp1 recruitment. The precise mechanism of how the linear actin filaments transform into a contractile linker to promote ER-Mitochondrial contact remains elusive. In the present study we demonstrate that non-muscle Myosin 2A is required to transform INF2-mediated actin filaments from steric spacers to linkers promoting ER-Mitochondrial contact. Chemical inhibition and genetic depletion of non-muscle Myosin 2A significantly decreases ER-Mitochondrial contacts. Agonist stimulated INF2-dependent actin filaments significantly disrupt ER-Mitochondrial contacts in the absence of non-muscle Myosin 2A. Moreover, our work shows that in addition to incorporation into the actin meshwork, non-muscle Myosin 2A is recruited close to mitochondria and physically interacts with molecules at outer mitochondrial membrane. Generation of actin polarity for non-muscle myosin activity is independent of Spire1 and solely dependent on INF2. Spire1 depletion regulates mitochondrial division through regulation of Drp1 recruitment. Finally, expressing constitutive linkers to promote ER-Mitochondrial contacts completely restored ER-Mitochondrial calcium transfer, Drp1 recruitment and mitochondrial division in non-muscle Myosin 2A depleted cells

</details>

## Immunology and microbiology

### [Contrasting microbiome histories reveal distinct microbiome and host epigenetic development in the wood mouse](https://www.biorxiv.org/content/10.64898/2026.12.18.775118v1)
*Wolf, S. E.; Bancroft, R. E.; Richards, J. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.18.775118 v1 · relevance 0.12

- **In one sentence**: In two related wood mouse colonies with different microbial histories, gut microbiome development and DNA methylation (epigenetic) patterns diverged over time, while average epigenetic-ageing rates stayed similar, with adult gut community composition linked to epigenetic age acceleration.
- **In plain words**: Researchers asked whether the gut bacteria a animal carries from its early life shape how its body ages. They compared two colonies of wood mice: one kept with wild-type gut bacteria, and one whose bacteria had been replaced by those of lab mice after birth. They tracked the gut microbes, chemical marks on DNA, and estimated "epigenetic age" in 45 mice at weaning and at 11 months.
- **Why it matters**: It explores whether an animal's microbial past leaves lasting traces on its host's ageing, a question relevant to how microbes and ageing may be linked. The text reports associations only, so it does not show that the bacteria cause the differences in ageing.
- **Background needed**: - Gut microbiome: the community of bacteria and other microbes living in the gut.
- DNA methylation: small chemical tags on DNA that can switch genes on or off without changing the genetic code; these are part of the "epigenome".
- Epigenetic clock / epigenetic ageing: an estimate of biological age based on patterns of DNA methylation, which can differ from chronological age.
- Epigenetic age acceleration: when the estimated biological age is higher than expected for chronological age.
- Shannon diversity and phylogenetic diversity: measures of how varied a microbial community is, the latter also accounting for how related the species are.
- Bray-Curtis gradient: a way of summarising how different communities are from each other, used here to order mice by microbial composition.
- Caesarean rederivation: delivering animals by caesarean section to remove their native microbes, then rearing them with other microbes. · level: research-level

<details><summary>Original abstract</summary>

A microbiome's past may shape not only how it develops, but also how its host ages. We investigated this possibility in two closely related colonies of wood mice (Apodemus sylvaticus) with contrasting microbial histories: Wild-like mice that retain wild-associated gut communities in captivity, whereas Lab-like mice which were established through caesarean rederivation and fostering by conventional laboratory mice (Mus musculus domesticus). We assessed gut microbiomes, DNA methylation (DNAm), and epigenetic ageing at weaning and older adults (11 months) in 45 mice. Despite increasing overlap in their core microbiomes, the colonies maintained distinct community compositions. Shannon diversity increased in Wild-like mice, and phylogenetic diversity increased in both colonies over time. Although average epigenetic-ageing rates were comparable, Wild-like mice showed nearly twice the variability in individual ageing slopes and 14% greater genome-wide CpG methylation change, biased towards methylation gains. Mean methylation and methylation entropy also followed different developmental trajectories across colonies. Longitudinal microbiome changes were not significantly associated with methylation reorganization. However, adult microbial composition along one Bray-Curtis gradient was associated with epigenetic age acceleration, accounting for initial epigenetic age. Together, these findings suggest that contrasting microbial histories are associated with distinct patterns of microbial development and host epigenetic variation, without necessarily altering average epigenetic-ageing rates. Whether specific microbial functions contribute to these differences remains a key question for future research.

</details>

### [Oxygen concentration alters host-pathogen dynamics during Salmonella infection of intestinal epithelial cells](https://www.biorxiv.org/content/10.64898/2026.12.18.775162v1)
*Haenel, M.; Sey, A. A.; Meurer, M. et al.* · `microbiology` · bioRxiv doi:10.64898/2026.12.18.775162 v1 · relevance 0.10

- **In one sentence**: In human colonic epithelial cells infected with Salmonella Typhimurium, lowering oxygen from atmospheric levels changed bacterial invasion, intracellular survival, host nitrogen-radical production, HIF-1 signalling, and bacterial cell division.
- **In plain words**: The gut lining sits in a steep oxygen gradient, but most lab infection experiments are run in ordinary air, which has far more oxygen than the gut does. This study grew a human intestinal cell line under normal air, low oxygen (1%), and no oxygen (0%) and then infected the cells with Salmonella. Low oxygen made the bacteria better at getting into cells, but it made them worse at surviving and multiplying inside.
- **Why it matters**: The results suggest that standard lab oxygen levels may give a misleading picture of how Salmonella infects the gut, which matters for how infection studies are designed. The text does not establish how these lab findings translate to infection in a living person.
- **Background needed**: - Salmonella Typhimurium is a bacterium that causes intestinal infection, and it enters and lives inside gut lining cells.
- Oxygen levels vary across the intestine; the lining is low in oxygen compared with air, which is about 21% oxygen.
- Cell culture experiments usually run at atmospheric oxygen, which may not match conditions inside the body.
- HIF-1 is a cell protein that switches on responses to low oxygen; cobalt chloride (CoCl2) is a chemical used to mimic low-oxygen signalling.
- Reactive nitrogen species (RNS) are chemically reactive molecules that host cells produce to kill microbes.
- Filamentation means bacteria grow into long, undivided threads, a sign that cell division is disrupted. · level: research-level

<details><summary>Original abstract</summary>

The intestinal epithelium resides within a steep oxygen gradient, yet standard in vitro infection models typically utilize atmospheric oxygen levels that fail to replicate this physiological environment. To address this discrepancy, we investigated how oxygen tension influences Salmonella Typhimurium (STm) infection dynamics using human colonic HT29-MTX-E12 cells under normoxia (~21% O2), hypoxia (1% O2), and anoxia (0% O2). We found that low oxygen concentration significantly enhanced STm invasiveness. In contrast, intracellular bacterial survival and replication were markedly impaired under oxygen limitation, associated with elevated host production of reactive nitrogen species (RNS). Infection induced HIF-1 stabilization, nuclear translocation and activity independent of oxygen levels; however, chemical stabilization of HIF-1 with CoCl2 significantly reduced intracellular bacterial loads, pointing towards an involvement of HIF-1 in bactericidal response in a context dependent manner. Furthermore, oxygen availability dictated intracellular STm morphology; while bacteria formed long filaments under normoxia, this filamentation was absent under oxygen limitation, indicating oxygen-dependent regulation of cell division. These findings underscore the critical impact of oxygen tension on bacterial virulence and host defense, highlighting the necessity of employing physiologically relevant oxygen conditions to accurately recapitulate host-pathogen interactions in vitro.

</details>

## Cancer biology

### [Systematic dependency mapping identifies novel gene dependencies and clinically tractable targets in small cell lung cancer](https://www.biorxiv.org/content/10.64898/2026.12.11.773388v1)
*Goel, A.; Augert, A.* · `cancer biology` · bioRxiv doi:10.64898/2026.12.11.773388 v1 · relevance 0.03

- **In one sentence**: A computational mining of two large CRISPR-Cas9 knockout datasets (Broad and Sanger) catalogs gene dependencies across small cell lung cancer (SCLC) lines, including pan-SCLC, neuroendocrine-shared, subtype- and genotype-specific ones, and proposes candidate targets with existing clinical-grade inhibitors that still require functional validation.
- **In plain words**: Small cell lung cancer is an aggressive lung tumor with poor survival and few targeted drugs. The researchers used existing large databases, which record what happens when each gene is switched off in thousands of cancer cell lines, to find which genes SCLC cells depend on to survive. They report groups of such dependencies, such as cell-division, metabolism and mitochondrial pathways, and several candidate targets, but these are predictions that the authors say still need lab and animal testing.
- **Why it matters**: Worth attention because SCLC has few treatment options and its main driver genes are hard to drug directly, so a map of vulnerabilities could suggest new drug targets. The text does not show that any candidate works in patients; the authors explicitly say validation is still needed.
- **Background needed**: - SCLC: a fast-growing lung cancer of neuroendocrine cells (hormone-like nerve-related cells); about 15% of lung cancers.
- Gene dependency: a gene a cancer cell needs to survive; found by switching the gene off (here with CRISPR-Cas9, a gene-editing tool) and seeing whether the cells die.
- Synthetic lethality: two genes where losing both kills a cell but losing one does not; a loss in one gene (e.g., RB1) can make a partner gene a drug target.
- Transcriptional subtypes: SCLC groups defined by which master switch genes (transcription factors) are active.
- Mitochondrial translation and oxidative phosphorylation: the cell's energy-making machinery.
- Transfer learning: a method that reuses patterns learned in one dataset to make predictions in a related one. · level: research-level

<details><summary>Original abstract</summary>

Small cell lung cancer (SCLC) is a devastating neuroendocrine tumor of the lung that accounts for approximately 15% of all lung malignancies. Due to its highly proliferative nature, early and widespread metastatic potential and recalcitrant features, the 5-year overall survival for patients diagnosed with extensive stage SCLC (ES-SCLC) remains below 10%. The addition of immunotherapies to mainstay frontline platinum-based chemotherapy has improved overall survival, with 10-15% of patients exhibiting durable long-term benefits. Recently, DLL3-directed bispecific T cell engagers have extended survival in the maintenance and relapsed setting. Despite these important clinical advances, effective therapeutic treatments still lack for the majority of patients diagnosed with SCLC. Unlike lung adenocarcinoma (LUAD) which harbors actionable oncogenic mutations such as EGFR and KRAS, SCLC is a tumor type that is driven by biallelic loss of the tumor suppressor genes RB1 and TP53, mutations in genes that encode for epigenetic regulators (ERs), NOTCH receptors, cell cycle regulators and amplification and/or overexpression of both oncogenic and lineage specific transcription factors (TFs), none of which are currently targetable with clinical grade inhibitors. While functional genomic and drug screens have yielded novel therapeutic targets, genome-wide efforts have profiled a modest number of SCLC models. Thus, to date, no comprehensive cataloging of gene dependencies for pan-SCLC, genotype and/or transcriptional subtypes has been performed. Here, by mining two of the largest CRISPR-Cas9 screen and analytical datasets spanning thousands of cancer cell lines (Broad and Sanger institutes), we identify known and uncover novel lineage specific, genetic and transcriptional subset gene dependencies and therapeutic targets. The SCLC dependencies can be categorized into several modules: the SCF-SKP2 and neddylation axis, E2F-driven DNA replication, de novo purine and folate metabolism, the mevalonate pathway, and a pronounced and graded requirement for mitochondrial translation and oxidative phosphorylation. Conversely, SCLC is uncoupled from receptor tyrosine kinase, PI3K-AKT-mTOR and adhesion signaling to a degree not seen in other lineages. To identify SCLC-specific vulnerabilities, we further compared SCLC with neuroblastoma and with other neuroendocrine carcinomas. These analyses revealed core set of dependencies shared across neuroendocrine tumors regardless of the cell of origin, for example ASCL1, FDPS and SDHC, and dependencies restricted to SCLC, among them SKP2, E2F3, MAT2A and IPPK. Analysis at the level of individual models shows that the mitochondrial requirement is present across all transcriptional subtypes but more pronounced in POU2F3+ SCLC cell lines and that MYC-family (MYC, MYCL, MYCN) amplification defines a selective requirement for HOPS-complex endolysosomal trafficking. Finally, a covariate-shift transfer-learning framework for synthetic lethal interactions (SLIs) prediction independently recovered CCNE2, SKP2 and E2F3 as partners of RB1 loss, converging on the same displaced cell-cycle requirement, and nominated DNAJC19 as synthetic lethal with low expression of its paralog DNAJC15. Collectively these analyses provide a cross-validated catalog of pan-SCLC, neuroendocrine-shared, subtype and genotype selective dependencies and nominate several targets with existing clinical grade inhibitors. Functional validation in cell based and preclinical models coupled with mechanistic studies will determine the viable nature of such targets, reveal novel biology and pave the way for novel therapeutic strategies.

</details>

## Ecology and evolution

### [Animal Migration in the Big Data era: can migratory behaviour be identified by automated routines?](https://www.biorxiv.org/content/10.64898/2026.12.16.774605v1)
*Cagnacci, F.; Ossi, F.; Vanderlocht, C. et al.* · `ecology` · bioRxiv doi:10.64898/2026.12.16.774605 v1 · relevance 0.09

- **In one sentence**: This paper compares three automated routines (NSD, MigrO/Stop@, and Segmentation) against expert visual classifications of 260 annual red deer movement trajectories, assessing accuracy, precision, and consistency in separating migration, residency, and dispersal.
- **In plain words**: Scientists track animals with GPS collars and need software to sort each animal's yearly movement into staying put, long-distance seasonal travel (migration), or wandering off to settle elsewhere (dispersal). This study tested three such automated tools on 260 red deer trajectories from 21 European populations, checking them against expert judgement. Two of the three tools agreed well with the reference experts, while the third (NSD) performed poorly.
- **Why it matters**: Automated classification is increasingly used to process large tracking datasets, so knowing where these tools go wrong matters for conclusions about how climate change may affect animal movement. The authors' point that migration is a continuum rather than a simple yes/no category is a broader caution for anyone relying on automated labels.
- **Background needed**: - Migration: regular, long-distance seasonal movement between areas; residency: staying in one home range; dispersal: a one-way move to a new area, often by young animals.
- Partial migration: only some individuals in a population migrate.
- GPS trajectories: sequences of location fixes over time for each animal.
- Net Squared Displacement (NSD): a method that tracks how far an animal ends up from its starting point over time.
- Segmentation and clustering: algorithms that split a trajectory into stretches or group similar movement patterns.
- Inter-rater reliability (kappa): a score from 0 to 1 for how much two raters agree beyond chance; higher means better agreement.
- Accuracy here means agreement with the expert reference; precision means agreement among raters or methods.
- Ground truth: the reference classification, here taken from informed experts. · level: intermediate

<details><summary>Original abstract</summary>

Background: Migration is a movement behaviour adopted by several species to cope with environmental spatio-temporal heterogeneity that has a critical role in ecosystemic dynamics. Climate and global change are shifting this heterogeneity, so understanding how animal migration can be affected in turn requires the analysis of large scale multi-population and multi-species datasets. Automated routines are customarily applied to this aim, but their application comes with challenges. In particular, there is increasing awareness on the risk of misclassifications due to the complexity of migratory behaviour. Here, we propose to treat these routines as typical measuring exercises and we quantify the accuracy, precision and consistency for three of them in the discrimination among migration, residency, and dispersal behaviour for a large partial migratory ungulate. Methods: We classified the movement tactic of 260 annual trajectories from 21 European red deer (Cervus elaphus) populations using the Net Squared Displacement ('NSD') modelling, a spatio-temporal clustering algorithm ('MigrO/Stop@'), and a segmentation procedure ('Segmentation'). For reference, we asked two groups of experts of animal movement to perform a visual individual assessment of the trajectories, one group with a minimal knowledge of the study system (uninformed experts), the other sharing a definition of migration and more complete information on animal trajectories (informed experts, considered as ground truth). We performed an inter-rater reliability (IRR) analysis to assess the precision and accuracy of classification of movement tactics by the experts and the automatic routines. Lastly, we assessed the consistency of classification across movement behaviours using a multiple correspondence analysis. Results: The precision in the classification among informed experts was high ({kappa}=0.77), while among uninformed experts it was relatively low ({kappa}=0.34) and sensitive to outliers. The accuracy of classifications by uninformed experts with respect to the informed ones was good ({kappa}=0.65). 'MigrO/Stop@' and 'Segmentation' had a good precision among them (=0.64), and good accuracy with respect to the ground truth ({kappa}MigrO/Stop@=0.71, {kappa}Segmentation=0.68). On the contrary, 'NSD' had low accuracy ({kappa}=0.28) and it lowered the precision across the three routines drastically ({kappa}=0.29). The Correspondence Analysis evidenced that, in general, residency, migration and dispersal were well discriminated from each other by all methods, with the exception of dispersal for 'NSD'. Conclusion: We have shown that at least some automated methods could classify movement behaviour with good precision and accuracy. The classification inconsistencies should not be overlooked, as they may be rooted both in routine implementation and assumptions, and in inherent complexity of movement. Migration cannot be limited to dichotomic descriptions, rather it belongs to a continuum of behaviours. Despite some formal and conceptual attempts, an automated classification index based on this continuum is not customarily applied and would be needed. Alternatively, a combination of methods with human supervision should avoid most obvious misclassifications. In view of AI-based routines becoming more common, it is important to keep a strong link between classification methods and ecology.

</details>

### [Deformed algebra for non-additive species interactions: a step-by-step theory, from functional responses to chaos, tested on Gause's Paramecium experiments](https://www.biorxiv.org/content/10.64898/2026.12.17.774873v1)
*Mundim, K. C.; Mundim, B. P.* · `ecology` · bioRxiv doi:10.64898/2026.12.17.774873 v1 · relevance 0.09

- **In one sentence**: A paper proposing a one-parameter "deformed" sum that lets the combined effect of several competitors or predators be super-additive or sub-additive, then testing the resulting competition, predator-prey, food-chain and functional-response models against simulations and experimental data, including Gause's Paramecium experiments.
- **In plain words**: Ecological models usually assume that when several competitors or predators act on one population, their effects simply add up. This paper replaces that assumption with a rule controlled by one number, which can make the combined effect larger or smaller than the sum of its parts. The authors work out the consequences for population sizes and dynamics, then check the idea against leaf-litter, feeding and classic Paramecium data.
- **Why it matters**: If interactions are often non-additive, many standard population models may misjudge abundances and dynamics, so the question matters for ecology. The text reports that the fitted deformation parameter changed sign across food-supply levels in the Paramecium data, but the broader significance for ecology is not established by the abstract alone.
- **Background needed**: - Lotka-Volterra models: standard equations describing how species populations grow and compete or prey on one another.
- Additivity: the assumption that combined effects of several sources equal the sum of the individual effects.
- Deformed sum: the paper's rule x + y + d*x*y; d > 0 gives extra combined effect, d < 0 less, and d = 0 gives ordinary addition.
- Functional response: how the rate at which a predator eats prey changes with prey density (e.g., Holling type II, Ivlev).
- Bifurcations and chaos: qualitative changes in dynamics as a parameter varies, such as a stable cycle appearing (Hopf) or irregular behaviour (chaos); Floquet multipliers and Lyapunov exponents are standard tools for diagnosing these.
- AIC: a model-comparison score where lower values indicate a better fit after penalising complexity. · level: research-level

<details><summary>Original abstract</summary>

Population models usually treat the effects of multiple competitors or predators on a focal population as additive. We relax this assumption with the deformed sum x (+)d y = x + y + d*x*y, whose single dimensionless parameter d describes super-additive (d > 0) or sub-additive (d < 0) aggregation of positive effects and recovers ordinary addition at d = 0. We first develop the theory step by step. The same rule yields a non-additive Lotka-Volterra competition model for two or more species; a survival function, S_d(x) = (1 + d*x)^(-1/d), that converts deformed sums of predation pressures into products of survival probabilities and, for d > 0, describes gamma-distributed attack rates; and a family of functional responses that contains the capped type I, Ivlev and Holling type II responses at d = -1, 0 and 1 and approaches a logarithmic form as d -> infinity. In two-species competition the deformation leaves the mutual-invasibility conditions unchanged but alters isoclines, equilibrium densities, local stability and transients. Using numerical continuation, Floquet multipliers and Lyapunov exponents, we show that d shifts the enrichment-induced Hopf bifurcation of a predator-prey model. In the Hastings-Powell food chain it produces a Hopf bifurcation at d = 0.060, a period-doubling bubble over 0.41 < d < 0.61, a fold of cycles at d = 0.665 and chaos for d of about 0.69 and above; in four-species competition, sub-additive interactions suppress chaos through a reverse period-doubling cascade that accumulates near d = -0.035. We then confront the framework with data at three levels of organisation. In 486 leaf-litter mixtures, departures from additivity were small and constant rather than product-scaled. In five functional-response experiments, the logarithmic limit outperformed both Ivlev and Holling type II for Gammarus pulex, whereas two sigmoidal responses lay outside the family. In four of Gause's experiments with Paramecium aurelia and P. caudatum, the deformed model improved the fit in two (Delta AIC = -5.4 and -18.8), the experiments jointly rejected additivity (p < 0.001), and d changed sign between low (d = -0.72) and high (d = 2.46) food supply. Non-additivity is therefore a measurable, context-dependent property of interactions that shapes both abundances and dynamics. A documented Python package supports reuse of the methods.

</details>

## Plant biology

### [Spatial transcriptomics and hormone reporter imaging characterize adventitious root primordia in poplar](https://www.biorxiv.org/content/10.64898/2026.12.12.772323v1)
*Zhang, R.; Lu, X.; Chen, X. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.12.772323 v1 · relevance 0.04

- **In one sentence**: Two-photon imaging of auxin and cytokinin reporters plus Stereo-seq spatial transcriptomics of two poplar stem sections maps hormone-response scores, gene expression and cell-cycle signatures within developing adventitious root primordia, with a fluridone rooting assay as a separate check.
- **In plain words**: Poplar trees, like many woody plants, can grow new roots from stem tissue, and this is how cuttings are propagated. The authors looked inside the small clusters of cells that form these new roots to see where plant hormones were active and which genes were switched on or off. They used colour-tagged hormone sensors and a method that maps gene activity to exact locations in a tissue slice.
- **Why it matters**: Understanding how hormone signals are arranged inside a forming root could help explain why some poplar cuttings root well and others do not, which matters for tree propagation. The paper mainly identifies candidate genes for later functional tests; the text does not show that these genes control rooting.
- **Background needed**: - Adventitious roots: roots that form from stem or other non-root tissue, not from the normal root system.
- Primordium: an early clump of dividing cells that will become an organ, here a root.
- Auxin and cytokinin: plant hormones that steer root formation; their balance matters for when and where roots appear.
- Reporter signal: a fluorescent marker that lights up where a hormone is acting.
- Two-photon imaging: a microscope technique that images deep inside living or thick tissue with fluorescence.
- Stereo-seq: a spatial method that measures gene activity at many fixed points across a tissue section.
- Pseudotime: an estimated ordering of cells along a developmental path, not a clock time.
- Fluridone: a chemical that blocks abscisic acid production; here it reduced rooting relative to water controls.
- Cambial zone: the thin layer of dividing cells under the bark that wood and new tissue come from. · level: research-level

<details><summary>Original abstract</summary>

Adventitious rooting enables vegetative propagation of poplar, yet how hormone responses and gene expression are organized within developing root primordia remains unclear. We used two-photon imaging to localize auxin and cytokinin reporter signals in Populus x euramericana 'Ogy'. In separate material, we used Stereo-seq to profile two stem sections, one at primordium formation and one at root emergence. The reporter signals partially overlapped in an imaged primordium, with the cytokinin-responsive signal extending farther toward its margin. Hormone-response scores varied within primordia, and cytokinin-response scores were below the section mean across most of the primordium at the formation stage. In both sections, 299 genes had higher expression and 254 had lower expression in primordia than in the remaining stem tissue. Loci annotated as SCARECROW, HCT and RSS3-like also met enrichment criteria in both sections when the cambial zone alone served as the reference. In each section, a larger proportion of bins showed S-like or G2/M-like transcriptional evidence inside the primordium than outside it. Among the auxin, cytokinin and abscisic acid response scores, the cytokinin score showed the strongest positive correlation with primordium pseudotime in each section. Pseudotime was also strongly associated with detection depth. In a separate assay, fluridone reduced rooting by an average of 19.22 percentage points relative to water controls across four repeats. These findings identify spatial differences in hormone responses and prioritize genes for functional studies of adventitious rooting in poplar.

</details>

### [PCTE-Bench provides an experimental reference for evaluating plant cell-type annotations.](https://www.biorxiv.org/content/10.64898/2026.12.12.773536v1)
*Yawar, K. A.; Yang, X.; Martin, S. et al.* · `plant biology` · bioRxiv doi:10.64898/2026.12.12.773536 v1 · relevance 0.04

- **In one sentence**: PCTE-Bench is a versioned reference of 4,077 wet-lab evidence records (1,418 genes, 979 open-access papers) used to test plant root single-cell cell-type annotations against experiments rather than against the atlases themselves.
- **In plain words**: Scientists who study plant single-cell atlases must label which cell type each cell is, and these labels are often checked only against the same atlas that produced them, which can be circular. This paper builds an independent reference by collecting decades of lab experiments, scattered across thousands of papers, that show where specific genes are active in plant tissue. The authors use this reference to score 192 cell-type annotations from 12 root datasets.
- **Why it matters**: Checking cell labels against independent experimental evidence gives a less circular way to judge whether computational annotation tools are biologically right. The authors suggest this may help build predictive cell models and cell biodesign, but the text does not show that link in practice.
- **Background needed**: - Single-cell atlas: a dataset measuring gene activity in thousands of individual cells, from which cells are grouped and named by type.
- Annotation: assigning a cell-type name to each cell cluster, either by hand, by marker genes, or by automated tools.
- Circularity: judging a method by agreement with the same data it was trained on, which overstates accuracy.
- In-situ hybridization: a lab method that shows where a gene's RNA sits within tissue.
- Promoter-reporter fusion: a gene's control region linked to a visible marker, showing where the gene is switched on.
- Plant Ontology term: a standard controlled label for plant anatomy or cell types.
- Arabidopsis: a small flowering plant widely used as a model organism in plant biology. · level: intermediate

<details><summary>Original abstract</summary>

Interpreting a plant single-cell gene expression atlas requires assigning cell-type identities to its cells. Computational annotation methods are often evaluated by comparing their predicted cell-type labels with existing annotations from the same atlases used to develop or train them. Reusing these atlases for evaluation can introduce circularity, inflating apparent accuracy without establishing whether the predicted identities are biologically correct. Decades of wet-lab experiments, including RNA in-situ hybridization, promoter-reporter fusions, protein fusions, and immunolocalization, provide an independent reference, but these results are dispersed across thousands of papers. To address this issue, we developed PCTE-Bench, a versioned reference of 4,077 experimental evidence records covering 1,418 genes from 979 open-access papers. Each record links the observation to a genome identifier, one or more Plant Ontology terms, and the source paper. We used PCTE-Bench to evaluate 192 annotations of 12 root single-cell or single-nucleus datasets. Across six Arabidopsis datasets, pretrained plant annotators, classical label transfer, marker-based annotation, and published cell-type labels showed similar agreement with the reference. Agreement was higher for known cell-type marker genes than for other genes (mean agreement scores of 0.81 vs. 0.55 on a 0-1 rank scale, where 0.5 is expected by chance), and for in-situ hybridization evidence than for promoter-reporter evidence. PCTE-Bench provides a framework for evaluating cell-type annotations against independent experimental evidence, complementing benchmarks based on existing atlas labels. These comparisons may inform the development of predictive cellular models and cell biodesign.

</details>

## Bioengineering and synthetic biology

### [De novo designed protein binders for programmable control of biomolecular condensates](https://www.biorxiv.org/content/10.64898/2026.12.18.775121v1)
*Vu, D.-D.; Amhaz, S.; Lavagna, E. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.18.775121 v1 · relevance 0.04

- **In one sentence**: Computationally designed protein binders that target the interaction module of a phase-separating scaffold can be recruited into synthetic condensates in mammalian cells, where they tune condensate assembly and composition in a concentration- and affinity-dependent way.
- **In plain words**: Cells sometimes gather proteins into droplet-like clusters without a membrane, called condensates. This paper uses AI-guided protein design to create small binding proteins that grab onto the building blocks of synthetic condensates in human cell culture. The authors report that these binders can be pulled into the droplets and, at higher amounts, stop them from forming, and that attaching an RNA-binding piece lets them pull RNA into the droplets.
- **Why it matters**: It offers a genetically encodable way to control condensate formation and contents without redesigning the scaffold protein itself, which may matter for studying or steering cellular organization. The text reports the screening, single-cell and simulation work but gives no broader validation, so its wider significance is still uncertain.
- **Background needed**: - Biomolecular condensates: droplet-like protein or RNA clusters that form inside cells without a membrane.
- Phase separation: the physical process by which such droplets form, driven by many weak, repeated interactions.
- Scaffold: the protein whose repeated interaction sites hold a condensate together.
- Binder: a protein engineered to attach tightly to a specific target site.
- De novo design: building proteins from scratch with computer tools rather than modifying natural ones.
- Affinity maturation: computational or lab steps that tighten a binder's grip on its target.
- Coarse-grained simulation: a simplified computer model that represents groups of atoms as single beads to study large assemblies.
- Client: a molecule that enters a condensate without driving its formation. · level: research-level

<details><summary>Original abstract</summary>

Controlling the molecular interactions that drive biomolecular condensation offers opportunities to manipulate cellular organization. Here, we demonstrate how de novo designed protein binders can regulate the assembly and composition of synthetic biomolecular condensates in mammalian cells. Using AI-guided protein design and in silico affinity maturation, we generated binders targeting the interaction module of the phase-separating scaffold and experimentally screened 60 candidates. Designed binders were recruited to condensates and suppressed their formation in a concentration- and affinity-dependent manner. Single-cell analysis revealed a transition from client-like recruitment at low binder concentrations to inhibition of condensate formation at higher concentrations. Ultra coarse-grained simulations showed how binders enrich within condensates and disrupt the multivalent network by competing for scaffold interaction sites. Furthermore, coupling designed binders to an RNA-binding domain enabled selective RNA recruitment to condensates. Our work establishes genetically encodable molecular regulators for programming condensate assembly and composition without redesigning the underlying scaffold.

</details>

### [Comparison of conditionally important genes for aerobic and anaerobic growth of Shewanella oneidensis MR-1](https://www.biorxiv.org/content/10.64898/2026.12.11.773199v1)
*Felgate, H.; Sims, L.; Dawson, R. A. et al.* · `bioengineering` · bioRxiv doi:10.64898/2026.12.11.773199 v1 · relevance 0.04

- **In one sentence**: A TraDIS-Xpress transposon mutant screen of Shewanella oneidensis MR-1 grown aerobically versus anaerobically (fumarate-reducing) identifies a shared core of 291 essential genes plus condition-specific sets, highlighting hemN and hemF as conditionally essential coproporphyrinogen III oxidases.
- **In plain words**: Researchers wanted to know which genes the bacterium Shewanella oneidensis needs to survive with and without oxygen. They built two large pools of mutant bacteria, each with random gene disruptions, and grew one pool in oxygen and one without, then checked which disrupted genes were lost. They found 291 genes needed in both conditions, and many others needed only in one, including two versions of an enzyme step that each matter only in one oxygen setting.
- **Why it matters**: The work gives a map of how this electron-transferring microbe, which is studied for bioremediation and bioelectrical uses, adapts to oxygen. It also shows that the growth conditions used to prepare a mutant library change which genes appear important, which matters for interpreting similar experiments. The text does not say how these findings will be applied beyond this organism.
- **Background needed**: - Shewanella oneidensis MR-1: a bacterium that can move electrons to metal compounds outside its cells.
- Transposon mutant library: a large pool of cells, each with one random gene knocked out, used to test which genes are needed for growth.
- TraDIS-Xpress: a sequencing method that counts how many mutants survive, so missing counts flag essential genes.
- Essential gene: a gene whose disruption prevents growth under the conditions tested.
- Aerobic vs anaerobic: growth with oxygen vs without it; fumarate is used as an alternative electron acceptor in the anaerobic condition.
- Coproporphyrinogen III oxidase: an enzyme in the pathway that makes heme-related compounds; hemN works without oxygen and hemF needs oxygen. · level: research-level

<details><summary>Original abstract</summary>

Shewanella oneidensis is of great interest for biotechnological research due to its metabolic versatility and extracellular electron transfer capabilities that can be harnessed for bioremediation, metal biorecovery and bioelectrical applications. To help develop new tools to dissect the physiology of this model organism, we describe the generation and interrogation of two TraDIS-Xpress libraries (dense transposon mutant libraries with outward-facing promoters included in the transposon), one prepared under aerobic conditions and one under anaerobic, fumarate reducing conditions. This analysis identified a core set of 291 genes predicted to be essential in both conditions, with a further 52 genes predicted as uniquely essential in the aerobic library and 65 uniquely essential to the anaerobically produced library. Many pathways were involved in aerobic and anaerobic metabolism by S. oneidensis MR-1 for which the conditional importance of the requisite genes changed in each library according to the subsequent growth conditions. This conditional essentiality was typified by two coproporphyrinogen III oxidases, hemN (oxygen-independent) and hemF (oxygen-dependent), which were essential under anaerobic and aerobic library conditions and non-essential under the opposing conditions. Additionally, we observed that each mutant library was better adapted to its original preparation condition and there was a fitness cost when grown in the opposing condition. As well as informing how Shewanella survives in the presence and absence of oxygen this work also shows how appropriate library preparation conditions are essential to correctly interpreting the relative importance of genes during transposon mutagenesis experiments.

</details>

## Mathematical biology (arXiv)

### [A self-consistent multispecies generalisation of the Richards and Gompertz models](https://arxiv.org/abs/2612.30351)
*C. P. Stickels, C. P. Chong, P. M. De Silva et al.* · `q-bio.PE` · arXiv:2612.30351v1 · relevance 0.05

- **In one sentence**: The paper derives a multispecies extension of the Richards growth law, using a self-consistency constraint on interacting-species models, and shows the Gompertz law as a limiting case, tested on two competing E. coli strains.
- **In plain words**: Population models describe how groups of organisms grow and compete for resources. This paper argues that a basic consistency requirement limits which multi-species growth models are valid, and uses that requirement to build a competition model from two classic single-species growth curves, the Richards and Gompertz laws. The authors report that the model describes and predicts the growth of two E. coli strains grown together in the same culture.
- **Why it matters**: Many ecology models are assumed to be general, but the paper claims a self-consistency condition restricts them, which matters for how such models are built. The authors suggest the model may be more precise than the widely used Lotka-Volterra competition equations, though the text gives only a brief statement of this and I cannot judge the size of the improvement from the abstract alone.
- **Background needed**: - Growth laws: equations describing how a population rises toward a maximum size (carrying capacity) over time.
- Richards law: a flexible S-shaped growth curve with an extra shape parameter; Gompertz law: a special, asymmetric S-shaped curve that can be recovered as a limiting case.
- Lotka-Volterra equations: the standard simple model of species competing or predating on each other.
- Self-consistency condition: a requirement that the model stays logically coherent when extended to several species, here treated as restricting the allowed equations.
- E. coli strains grown together serve as a lab test system for competition between species. · level: intermediate

<details><summary>Original abstract</summary>

It has often been assumed that mathematical models of interacting species can be very general. However, a relatively under-appreciated self-consistency condition must be satisfied which significantly constrains the possible ecological dynamics. Here, we apply this condition to construct the only feasible multispecies generalisation of the Richards growth law and also to obtain a multispecies generalisation of the classic Gompertz growth law as a limiting case. We illustrate our model's effectiveness in describing and predicting the observed dynamics of two strains of Escherichia coli growing simultaneously. We expect that this Richards/Gompertz competition model will be valuable when greater precision than Lotka-Volterra is required.

</details>

### [Prevalence of rhythmic brain oscillations in EEG dynamics](https://arxiv.org/abs/2612.29490)
*Max Potratzki, Manuel Adams, Timo Br\"ohl et al.* · `q-bio.NC` · arXiv:2612.29490v1 · relevance 0.05

- **In one sentence**: Using a recently proposed metric called circulance on multi-day EEG recordings from nine subjects, the paper estimates how often periodic or quasiperiodic (rhythmic) oscillations occur across brain sites over extended periods.
- **In plain words**: Brain recordings from EEG caps are often studied for their rhythmic waves, but most of the signal may be irregular rather than rhythmic. This paper asks how often rhythmic activity actually appears, using continuous recordings lasting days from nine people, some with and some without nervous system disorders. The authors report that sustained rhythmic activity shows up mainly over bilateral temporo-parieto-occipital regions (the sides of the head behind the ears and toward the back), but only in a few percent of the recording time.
- **Why it matters**: It challenges the common assumption that brain rhythms are the main feature of EEG, which matters for how EEG findings linked to health conditions are interpreted. The text does not show how the result generalizes beyond these nine subjects, so its broader significance is uncertain.
- **Background needed**: - EEG (electroencephalography): recording electrical activity of the brain through electrodes on the scalp.
- Oscillation: a signal that repeats at a regular rhythm, such as a wave cycling at a set frequency.
- Quasiperiodic: nearly repeating, with a rhythm that drifts or is not perfectly fixed.
- Non-oscillatory activity: irregular signal without a stable repeating rhythm.
- Circulance: a metric from the authors' earlier work that places a time series on a scale from perfectly periodic to fully random.
- Time series: a sequence of measurements taken over time. · level: research-level

<details><summary>Original abstract</summary>

Oscillatory brain dynamics has been studied extensively for a century using electroencephalography, and spatial and temporal characteristics of oscillations have been linked to a variety of physiological and pathophysiological conditions. The underlying recordings are either ongoing electroencephalograms (EEGs) usually of short duration (seconds to minutes) or are obtained during perturbation experiments such as evoked or event-related activities. With modern acquisition systems that allow continuous recordings over days to weeks and beyond, there is an increasing research focus into non-oscillatory brain dynamics, which possibly constitutes the major part of EEG recordings. We aim at adding to the current discussion about the relevance of oscillatory and non-oscillatory brain dynamics and investigated the frequency with which periodic or quasiperiodic oscillatory brain dynamics occurs at which brain site over extended periods of time. To this end, we use our recently proposed metric circulance that sensitively and robustly positions time series along a continuous spectrum from periodicity to randomness. Investigating multi-day EEG recordings from nine subjects with and without disorders of the central nervous system, we observe sustained oscillatory brain dynamics predominantly over bilateral temporo-parieto-occipital brain regions, however, with an overall frequency of only a few percent. The sparseness of sustained periodic or quasiperiodic brain dynamics calls for reconsidering its claimed relevance.

</details>

## Epidemiology

### [Evaluating Variations on G-Computation for Continuous Exposure Mixtures: A Simulation Study of Statistical Power](https://www.medrxiv.org/content/10.64898/2026.12.18.26370173v1)
*Dolmadjian, L. A.; Bartell, S. M.* · `epidemiology` · medRxiv doi:10.64898/2026.12.18.26370173 v1 · relevance 0.05

- **In one sentence**: A simulation study comparing continuous, quantile-based, and z-score-based g-computation (with Wald tests and likelihood ratio tests) for estimating joint effects of correlated PFAS exposure mixtures on power and Type I error.
- **In plain words**: Studies of chemical mixtures, such as several PFAS chemicals found in blood, often need to estimate how the combined exposure affects health, but the common method sorts exposure levels into coarse quantile groups and may throw away detail. This paper tests a variant that keeps exposure levels continuous and rescales each chemical to a common scale, using computer-simulated data. The authors found that continuous or z-score versions with likelihood ratio tests had more power to detect effects under linear or gradual relationships, while the standard quantile method did better under stepwise relationships and at small sample sizes.
- **Why it matters**: Choosing a method that detects real mixture effects without false alarms matters for environmental health studies of PFAS and similar exposures. The paper gives practical guidance on when each approach is preferable, though its findings rest on simulations rather than real study data.
- **Background needed**: - Exposure mixture: many chemicals present at once, which are often correlated with each other.
- G-computation: a method that estimates the effect of changing a whole mixture's exposure levels together.
- Quantile vs. continuous exposure: quantile versions group exposure levels into bins; continuous versions use the full measured values.
- Z-score: rescaling each chemical to the same mean and spread so they can be compared on one scale.
- Statistical power: the chance a study detects a real effect when one exists.
- Type I error: the rate of false positives when no real effect exists; the nominal target here is 5%.
- Wald test vs. likelihood ratio test (LRT): two ways of testing whether an effect is non-zero.
- PFAS: persistent "forever chemicals" measured in blood serum. · level: research-level

<details><summary>Original abstract</summary>

Environmental health studies are increasingly using specialized statistical methods to estimate the joint effects of correlated environmental exposure mixtures. Quantile g-computation (Q-gcomp) is a widely used method with several advantages, but categorizes continuous exposures into quantiles, potentially discarding useful exposure information. We propose z-score-based g-computation (Z-gcomp), which preserves continuous exposure information while standardizing mixture components to a common scale. Using realistic simulated mixtures of four correlated per- and polyfluoroalkyl substances (PFAS) in serum, we compared the statistical power of continuous (C-gcomp), quantile (Q-gcomp), and z-score-based (Z-gcomp) g-computation using standard Wald tests, as well as corresponding likelihood ratio tests (LRTs), across varying exposure-response relationships, sample sizes, mixture effect sizes, and exposure-specific weight configurations. Under linear and attenuated exposure-response relationships, continuous-exposure or z-score-based LRTs (C/Z-LRT) usually provided more statistical power than the other methods, followed by Z-gcomp and Q-gcomp. Q-gcomp and Q-LRT performed better than the other methods under stepwise exposure-response relationships, and C-gcomp consistently exhibited the lowest power across all three exposure-response relationships. Both the Wald-based and LRT-based approaches produced Type I rates near the nominal 5\% at sample sizes of at least 200, but Type I error rates were inflated for LRT at smaller sample sizes. The relative performance of Q-gcomp vs. Q-LRT under stepwise relationships depended on the exposure-specific weight configuration, with the latter generally exhibiting greater power in the presence of negatively weighted exposures. In a sensitivity analysis assuming equal exposure means and standard deviations, which is not realistic for serum PFAS or other common areas of application, C-gcomp exhibited improved power relative to the primary simulations. Overall, C/Z-LRT and Z-gcomp are promising alternatives to Q-gcomp, particularly under linear or attenuated exposure-response relationships, but Z-gcomp and Q-gcomp are preferable when the sample size is small, due to inflated type I error rates for the LRT-based methods. The relative performance of these methods depends on the underlying exposure-response relationship, exposure distribution, and subtle differences in the null hypothesis for the Wald tests vs. LRTs.

</details>

### [Population aging and progress toward the End TB Strategy targets in Brazil, 1990-2035](https://www.medrxiv.org/content/10.64898/2026.12.18.26370858v1)
*Schacht, A. P. F.; Corralo, V. d. S.; Lutinski, J. A. et al.* · `epidemiology` · medRxiv doi:10.64898/2026.12.18.26370858 v1 · relevance 0.05

- **In one sentence**: A Bayesian state-space forecast with continuous-change decomposition projecting Brazil's tuberculosis incidence and deaths to 2035 across macroregions and federative units, separating the effects of population aging from changes in age-specific rates against End TB Strategy targets.
- **In plain words**: This paper looks at tuberculosis (TB), a lung infection, in Brazil and asks how many people will get sick and die from it through 2035, given that the population is getting older. The authors used past estimates from a large global health database and official population projections, then ran many simulated future scenarios. They found that Brazil is unlikely to meet the World Health Organization's End TB targets by 2030 or 2035 in any region, and that an older population makes the problem worse, especially for deaths.
- **Why it matters**: Brazil is a large, high-burden country, and the results show that aging alone adds to the gap with the End TB targets, so policy planning may need to account for demographics as well as treatment and prevention. The text does not say how these forecasts were used by health authorities, so their practical impact is unclear.
- **Background needed**: - Tuberculosis (TB) is a bacterial infection, mainly of the lungs, that spreads through the air and can be fatal if untreated.
- Incidence is the number of new cases per 100,000 people in a year; deaths are counted in absolute numbers here.
- The End TB Strategy is a World Health Organization plan with 2030 and 2035 targets for reducing TB cases and deaths.
- Global Burden of Disease (GBD) is a large international project that produces standardized estimates of disease across countries and years.
- Bayesian state-space models are statistical forecasting tools that estimate trends with uncertainty, here producing 100,000 simulated trajectories per outcome.
- Decomposition splits a change in a total into parts due to population age structure versus changes in rates within each age group.
- Population aging matters for TB because risk and death rates differ strongly by age, so an older population shifts the overall burden even if rates stay the same. · level: research-level

<details><summary>Original abstract</summary>

This study aimed to forecast tuberculosis (TB) incidence and deaths in Brazil through 2035 and quantify the contribution of population aging to changes in the End TB Strategy target indicators. Global Burden of Disease Study 2023 estimates for 1990 to 2023 and Brazilian population projections were analyzed for Brazil, five macroregions, and 27 federative units. Bayesian state-space models generated 100,000 trajectories per outcome. Continuous-change decomposition quantified demographic and epidemiological contributions. By 2030, incidence and deaths were forecast to reach 33.8 (28.6 to 39.7) per 100,000 population and 7,254 (5,994 to 8,820), representing changes of +4.9% (-2.7 to 13.2) and +28.3% (7.4 to 53.8) relative to 2015 (posterior medians; 95% uncertainty intervals). No simulated trajectory reached the applicable End TB target in any territory in 2030 or 2035. Over 2015 to 2030, changes in age composition contributed +5.6% (2.9 to 8.5) and +27.1% (25.5 to 28.9) of the 2015 incidence rate and death count, respectively. With age-specific rates fixed at 2023 levels, the demographic penalty (projected versus 2023 age structure) in 2030 was +2.6% (1.4 to 3.9) for incidence and +11.1% (10.9 to 11.3) for deaths. Even with age composition fixed at 2023, reaching the 2030 targets required uniform annual age-specific incidence and mortality rate reductions of 21.4% (21.3 to 21.6) and 30.8% (30.7 to 30.8), respectively. Brazil remains far from the End TB targets under the modeled trajectories. Population aging compounds this challenge, particularly for deaths, but substantial reductions in age-specific rates remain necessary even without further aging.

</details>

## Infectious diseases

### [Differential boosting of antibody responses to JN.1 lineage and BA.3.2 SARS-CoV-2 variants after immunization with the updated 2025-2026 COVID-19 vaccine](https://www.medrxiv.org/content/10.64898/2026.12.19.26371026v1)
*Mischka, J.; Ramsamooj, R.; Jones, C. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.19.26371026 v1 · relevance 0.07

- **In one sentence**: Paired pre- and post-vaccination sera from 65 adults given the 2025-2026 updated COVID-19 vaccine were tested against eight SARS-CoV-2 variants using lentiviral pseudotype and live-virus microneutralization assays, with antigenic mapping and inter-assay correlation analysis.
- **In plain words**: The newest COVID-19 vaccine is meant to keep up with a virus that keeps changing. This study took blood samples from 65 adults before and after they received the updated vaccine and measured how well the antibodies in those samples blocked eight virus versions, including an older one and a very different newer one called BA.3.2. The vaccine raised blocking activity against all of them, but the rise was smallest for the oldest version and the gap against BA.3.2 remained.
- **Why it matters**: Vaccine updates are chosen based on which variants are circulating, so knowing how well antibodies cover a distant variant like BA.3.2 bears on future vaccine choices. The paper also checks whether two lab test methods give consistent results, which matters for comparing studies across labs; the text reports good agreement in most cases but does not establish how this affects real-world protection.
- **Background needed**: - SARS-CoV-2 is the virus causing COVID-19; it keeps acquiring mutations that change its surface protein, which antibodies target.
- Neutralizing antibodies are immune proteins that block a virus from infecting cells; a "titer" is the highest dilution of serum that still blocks it.
- "Fold-rise" compares antibody levels after vaccination with levels before.
- JN.1 is a dominant lineage; its descendants (e.g., LP.8.1, XFG) are variants within it. BA.3.2 is described as antigenically distant, meaning its surface differs substantially.
- Pseudotype assays use harmless viral shells carrying the variant's surface protein; microneutralization uses live virus in cell culture. Each has different sensitivity.
- Antigenic cartography is a map that places variants by how far apart they are immunologically. · level: intermediate

<details><summary>Original abstract</summary>

As severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) continues to evolve, it remains unclear how well updated vaccines protect against the newest circulating variants, particularly antigenically divergent ones like BA.3.2 that fall outside the currently dominant JN.1 lineage. Continued antigenic evolution within the JN.1 lineage, together with the divergent saltation variant BA.3.2, challenges the breadth of vaccine-elicited neutralizing immunity. Pseudotype and authentic-virus assays are both used to benchmark this immunity, but differ in sensitivity and dynamic range, complicating cross-study comparison. Paired pre- and post-vaccination sera from 65 adults who received the updated 2025-2026 coronavirus disease 2019 (COVID-19) vaccines were tested against eight SARS-CoV-2 variants (ancestral B.1, XBB.1.5, JN.1, LP.8.1, NB.1.8.1, XFG.1.1, XFG, BA.3.2) using lentiviral pseudotype neutralization and multicycle live-virus microneutralization assays. Antigenic relationships were summarized by cartography and inter-assay agreement by hierarchical correlation analysis. Vaccination boosted neutralizing titers against every variant in both assays. Fold-rises were smallest for ancestral B.1 (1.3-fold) and largest for antigenically distant JN.1 descendants (up to 8.6-fold for XFG). Absolute post-vaccination titers remained lowest against NB.1.8.1 and BA.3.2, which showed the most modest fold-increase (2.5-fold), consistent with reported antigenic distance. The updated vaccines broadened neutralizing responses across JN.1 lineage variants but a gap to BA.3.2 persisted. The data with pseudotype and authentic-virus assays correlated well in most cases supporting use of either test platform for population-level immunobridging.

</details>

### [Evaluating the predictive performance of serological assays in identifying orthoflavivirus infection and serostatus](https://www.medrxiv.org/content/10.64898/2026.12.18.26370875v1)
*Hamins-Puertolas, M.; Puri, A.; Papa, M. P. et al.* · `infectious diseases` · medRxiv doi:10.64898/2026.12.18.26370875 v1 · relevance 0.03

- **In one sentence**: A head-to-head comparison of two multiplexed antibody assays (MSD and Luminex) against the gold-standard neutralization test for telling apart dengue and Zika virus infections and serostatus in cohorts from Brazil, Thailand, and the United States.
- **In plain words**: Dengue and Zika are related viruses spread by mosquitoes, and blood tests that detect past exposure through antibodies are hard to tell apart when the viruses are closely related. This paper compares two lab platforms that measure many antibody targets at once, testing them on blood samples from people with known exposure histories. The authors report that both platforms agree well with the standard, slower neutralization test and distinguish infections about equally well, while the Luminex platform was clearly better at identifying which dengue serotype caused an infection.
- **Why it matters**: Cheaper, faster antibody tests that can separate dengue and Zika would help track these viruses in regions with limited lab resources and in surveillance programs. The text supports the comparison itself, but it does not show these assays being deployed in practice, so their real-world value is still an open question.
- **Background needed**: - Orthoflaviviruses: a genus of mosquito- or tick-borne viruses that includes dengue (four serotypes, DENV1-4) and Zika (ZIKV).
- Serology: testing blood for antibodies, which show past or current exposure to a virus.
- Serostatus: whether a person has antibodies indicating previous infection.
- Multiplexed assay: a single test that measures antibody responses to many targets at once.
- MSD and Luminex: two laboratory measurement platforms.
- PRNT (plaque reduction neutralization test): the traditional gold-standard lab test measuring whether antibodies block virus infection; slow and labor-intensive.
- AUC (area under the curve): a 0 to 1 score of how well a test separates two groups; 1 is perfect, 0.5 is chance.
- NS1 and EDIII: viral proteins used as antibody targets; EDIII is a domain of the viral envelope protein.
- Spearman correlation (rho): a measure of how closely two sets of values rank together. · level: research-level

<details><summary>Original abstract</summary>

Multiplexed serological assays are an important next step in characterizing the dynamics of co-circulating, antigenically related pathogens such as orthoflaviviruses. Here we compare the performance of two multiplexed assays, based on the Meso Scale Discovery (MSD) and Luminex platforms, in their ability to quantify binding antibody responses, predict the occurrence of infection, and serostatus of dengue virus (DENV) and Zika virus (ZIKV). We tested multiple longitudinal and hospital-based cohorts from Brazil, Thailand, and the United States with well-characterized DENV and ZIKV exposure histories. We found high correlation between the two assays ({rho} = 0.89-0.93) when tested against DENV1-4 and ZIKV NS1 IgG along with high correlation between each assay and the field's gold standard serological assay, plaque reduction neutralization test (PRNT), (MSD: {rho} = 0.76, Luminex: {rho} = 0.70). The assays perform consistently in inferring and differentiating DENV and ZIKV infections (MSD: AUC 0.92-0.96 and Luminex: AUC 0.92-0.96). However, the Luminex assay outperformed MSD in differentiating infecting DENV serotype (MSD: AUC 0.73 and Luminex: AUC 0.87), a difference driven by the inclusion of the envelope domain III (EDIII). We also tested the ability of both assays to differentiate serostatus for DENV, ZIKV, and both viruses, and found similar capabilities for differentiation (MSD: AUC 0.93, Luminex: AUC 0.92). Our comparison and characterization provide a foundation for the implementation of these multiplexed assays as rapid, cost-effective alternatives to traditional assays in resource-limited settings and for high-throughput deployment in surveillance programs.

</details>

## Public and global health

### [A nationwide cross-sectional survey of operational structures, costs, and barriers in six municipal preventive services in Japan](https://www.medrxiv.org/content/10.64898/2026.12.20.26371032v1)
*Mori, H.; Miyazaki, K.; Honda, K. et al.* · `public and global health` · medRxiv doi:10.64898/2026.12.20.26371032 v1 · relevance 0.06

- **In one sentence**: A nationwide survey of 211 Japanese municipalities (12.3% response) examining how six locally delivered preventive services (STI, depression, lung cancer and ECG screening, physician examinations and related referral) are organised, funded, and compared with US Preventive Services Task Force grades.
- **In plain words**: Japanese city and town governments offer several health check-ups and screening tests to residents, but little is documented about how they run them or why. The researchers surveyed all 1,718 municipalities and got usable answers from 211, covering six services ranging from well-supported to doubtful. They found that many municipalities do not offer screenings that evidence rates as useful, such as STI and depression screening, mainly because of unclear responsibility, cost, and missing guidance, while some doubtful tests, such as routine ECG, remain standard.
- **Why it matters**: It describes a gap between recommended and routinely delivered preventive care at the local government level, which is relevant to how health systems decide what to keep, add, or drop. The low response rate (12.3%) limits how far the findings can be generalised, and the text does not show how the results affect outcomes.
- **Background needed**: - Municipalities: local governments (cities, towns, villages) that deliver many public health services in Japan.
- Statutory check-ups: health examinations required or set up under national rules, such as the Specific Health Check-up for ages 40 to 74.
- Screening: testing people who have no symptoms to find disease early.
- USPSTF grades: US expert panel ratings of how strongly a preventive service is recommended. Grade A/B means recommended; Grade D means advised against in the relevant group.
- De-implementation: stopping or scaling back care that is of doubtful value.
- Population-weighted proportion: a percentage that counts larger populations more heavily than small ones.
- Standardised mean difference: a measure used here to check whether responding and non-responding municipalities were similar. · level: intermediate

<details><summary>Original abstract</summary>

Background: Japanese municipalities provide preventive services within statutory check-ups and their own programmes, but their organisation and reasons for provision are rarely described. The study group chose six municipally delivered services ranging from strongly recommended to doubtful in value: physician examination in statutory check-ups, community screening for sexually transmitted infections (STI), depression screening in children/adolescents and adults, lung cancer screening, and electrocardiography (ECG). Methods: We surveyed all 1,718 Japanese municipalities from February to August 2026 (web or paper). We calculated municipality-count and population-weighted proportions, compared findings with US Preventive Services Task Force (USPSTF) grades, as a standard reference, and with Japanese clinical practice guidelines and programme standards, and compared respondents with non-respondents using standardised mean differences (SMD). Results: Valid responses came from 211 municipalities (12.3%; 45 of 47 prefectures). Respondents resembled non-respondents on measured characteristics (all absolute SMD below 0.20). Of 78 municipalities describing referral after abnormal physician-examination findings, 21.8% did not track it; 17 with figures reported few referrals. Seventeen municipalities (8.1%) provided STI screening (USPSTF Grade A or B): all 15 cities with their own public health centre and 2 of 196 others. Among municipalities without it, 38.9% cited insufficient information on its value, 37.8% cost and 27.5% prefectural responsibility. Depression screening (Grade B from age 12) existed in 1.9% (children/adolescents) and 10.9% (adults), and 77.3% did not know whether schools screened pupils. For lung cancer screening, 95.7% offered chest radiography, 48.3% sputum cytology and 15.6% computed tomography (CT; Grade B for heavy smokers); 25 of 33 CT programmes selected examinees by age alone. In the Specific Health Check-up (ages 40 to 74), 60.2% performed ECG (Grade D in low-risk adults) for every examinee (median unit price 1,430 JPY). Conclusions: Low municipal provision of STI and depression screening (Grade A or B) was associated with the allocation of responsibility between prefectures and municipalities, workforce and budget constraints, and the absence of national guidance or graded evidence, rather than rejection by municipalities. Universal ECG and other services of doubtful value remained in statutory packages, with little incentive to reassess them. These findings suggest a need for cross-jurisdictional coordination, national evidence grading and de-implementation alongside implementation support.

</details>

### [A circadian model shows seasonal Daylight Saving Time acts as an effective adaptive mechanism in the United States](https://www.medrxiv.org/content/10.64898/2026.12.19.26370986v1)
*Martin-Olalla, J. M.; Mira, J.* · `public and global health` · medRxiv doi:10.64898/2026.12.19.26370986 v1 · relevance 0.05

- **In one sentence**: A county-level circadian oscillator model, anchored to a 9-to-5 schedule and driven by local solar light, compares permanent Standard Time, permanent Daylight Saving Time, and seasonal clock changes across the contiguous U.S., using a random-walk bridge null hypothesis to classify results.
- **In plain words**: Twice a year the United States moves its clocks forward and back, and there is ongoing debate about whether to keep one setting all year instead. This paper uses a computer model of the body's internal clock, fed with local sunlight data for each U.S. county, to compare the three options. The authors report that for most counties the seasonal clock changes do not add more circadian strain than permanent Standard Time, and that in some northwestern counties permanent Daylight Saving Time shows a lower modeled strain for a reason the authors describe as morning darkness "locking" the clock in place.
- **Why it matters**: The clock-policy debate affects everyday life, and this study tries to put a local, light-based measure behind it. The authors themselves caution that their cumulative burden measure may not predict population health unless the sort of deviation they describe is accounted for, so the findings are best read as a modeling result rather than a health verdict.
- **Background needed**: - Circadian rhythm: the roughly 24-hour internal clock that governs sleep, alertness and hormones, and that is mostly set by light.
- Standard Time vs. Daylight Saving Time: the two clock settings the U.S. alternates between; Daylight Saving Time shifts clocks an hour later relative to the sun.
- Photoperiod: the length of daylight over the year, which varies with latitude and season.
- Phase: where the body clock sits relative to the day; a shift in phase means the clock has moved earlier or later.
- Random-walk bridge: a statistical model of a process that wanders day to day but must return to its starting point; the null hypothesis here is that daily shifts are independent.
- Null hypothesis: the default "nothing special is happening" assumption that the study tests against.
- The study is a model, not a clinical or population health study, and the abstract gives no direct health outcomes. · level: research-level

<details><summary>Original abstract</summary>

Significance statement: The biannual shift between Daylight Saving Time and Standard Time disrupts daily routines and faces ongoing policy reassessment, yet the circadian consequences of remaining permanently on either clock are poorly understood. By integrating county-level solar light patterns and time policies into circadian models, we demonstrate that seasonal clocks align with the annual cycle of light and dark across the contiguous United States. These regulations act as a geographic compromise, mitigating morning darkness in northwestern regions and wasted daylight in southeastern regions. Furthermore, the burden of the transition dates is offset by improved circadian adaptation during the brighter summer and darker winter months. It will be crucial to consider these data in the ongoing debates surrounding time policy. Abstract: The physiological impact of clock policies---permanent Standard Time, permanent Daylight Saving Time, and biannual seasonal transitions---remains central to public policy debates. Here, we analyze the phase dynamics of a circadian oscillator anchored to a 9-to-5 work schedule across U.S.\ counties under all three policies. We use a discrete random-walk bridge process to systematically categorize results. Under permanent Standard Time, the random-walk bridge null hypothesis is rejected in only 4.6% of U.S. counties, confirming baseline phase stability. Crucially, the annual circadian burden of seasonal clocks significantly exceeds that of permanent Standard Time in only 4.0% of counties (representing 1.7% population), as the acute burden incurred at spring and autumn transitions is offset by improved alignment with the seasonal photoperiod. Furthermore, we identify a northwestern lock-in regime in which counties with winter sunrise later than 08:00 exhibit a paradoxical decrease in modeled circadian burden under permanent Daylight Saving Time due to phase locking driven by morning darkness. This spurious reduction challenges the use of cumulative circadian burden as a direct predictor of population health outcomes unless deviations from the null hypothesis of independent daily shifts are accounted for.

</details>

## Psychiatry and neurology

### [The Rise in Depression During Medical Internship is Not Explained by Fatigue and is Closely Linked to Anxiety](https://www.medrxiv.org/content/10.64898/2026.12.19.26370977v1)
*Nguyen, T.; Ivoska, S.; Bae, S. et al.* · `psychiatry and clinical psychology` · medRxiv doi:10.64898/2026.12.19.26370977 v1 · relevance 0.18

- **In one sentence**: Longitudinal Intern Health Study data (up to 26,316 interns, 92,630 surveys, 2007–2023) tracking PHQ-9 depression and GAD-7 anxiety screens across the first residency year, testing whether the rise in depressive symptoms is explained by fatigue and whether early anxiety predicts later depression.
- **In plain words**: Starting residency is a demanding first year of hospital training for newly graduated doctors, and many of them develop depression. This study followed large groups of interns through their first year using repeated questionnaires. It found that the share screening positive for depression rose from about 4.8% before internship to about 18% at month 3 and about 20% at month 6, then leveled off. The rise stayed about the same even when questions about tiredness and sleep were removed, and interns who screened positive for anxiety at month 3 were more likely to screen positive for depression later in the year.
- **Why it matters**: Depression among medical trainees is common, and this work points to a specific early window (the first three months) and to anxiety as a possible early warning sign, which could help decide when and how to offer support. The text does not show whether support based on these signals would actually reduce depression, so that remains an open question.
- **Background needed**: - Medical internship is the first year of hospital training after medical school, often with long hours and heavy workloads.
- PHQ-9 is a standard 9-item questionnaire for depression; a score of 10 or more is used as a screening cutoff for a positive result.
- GAD-7 is a standard 7-item questionnaire for anxiety; a score of 10 or more is used as a screening cutoff here.
- A screen is not a diagnosis; it flags people who may need a closer clinical assessment.
- Correlation (r = 0.73) describes how closely two scores move together; it does not show one causes the other.
- "Adjusted odds" means the likelihood after statistically accounting for other factors; the text does not list those factors.
- Excluding tiredness and sleep items tests whether the depression rise is just physical exhaustion being counted as depression. · level: intermediate

<details><summary>Original abstract</summary>

Despite how common depression is among medical interns, there is still a lack of understanding of how individual depressive symptoms evolve during training or identifying early indicators that precede elevated risk. To help bridge this gap, we analyzed longitudinal survey data from the Intern Health Study (up to 26,316 interns across 92,630 surveys from 2007 to 2023) to characterize the direction of depressive and anxiety symptoms across the first year of residency. Positive depression screening rates (PHQ-9 [&ge;] 10) nearly quadrupled from 4.8% before internship to 18.4% at month 3, which peaked at 20.5% at month 6 before leveling off through month 12. Importantly, this trend remained virtually unchanged after excluding tiredness and sleep variables from the PHQ-9 (20.3% at month 6), suggesting that the increase is not explained by physical exhaustion alone. Additionally, depression and anxiety scores correlated strongly at month 6 (r = 0.73), and interns who screened positive for anxiety at month 3 (GAD-7 [&ge;] 10) had nearly twice the adjusted odds of subsequently screening positive for depression later in the year (49.3% vs. 19.9%). By identifying this early three-month escalation window and the prospective link with anxiety, these findings potentially contribute to constructing a framework for, when, and how targeted mental health support can best reach at-risk interns.

</details>

### [Mapping the role of GAD65-antibodies in temporal lobe epilepsy surgery: a systematic review and multicenter Italian cohort](https://www.medrxiv.org/content/10.64898/2026.12.19.26370502v1)
*Di Giacomo, R.; Burini, A.; Lanzante, M. et al.* · `neurology` · medRxiv doi:10.64898/2026.12.19.26370502 v1 · relevance 0.09

- **In one sentence**: A systematic review of 84 published surgically treated GAD65-antibody-associated temporal lobe epilepsy cases, plus a 9-patient Italian multicenter cohort, reports poor seizure freedom after resective surgery and low pre-operative antibody detection, and argues for routine GAD65 antibody screening.
- **In plain words**: Some people with a hard-to-control form of epilepsy that starts in the temporal lobe (one side of the brain, near the ears) carry antibodies from their immune system that target an enzyme in nerve cells called GAD65. This study pooled published cases and a small group of Italian patients who had brain surgery for this epilepsy. Most did not become seizure-free after surgery, and the antibodies were often not spotted before the operation.
- **Why it matters**: Surgery is one of the main options for drug-resistant epilepsy, so knowing how well it works in a specific immune-linked subgroup matters for patient counseling and testing. The authors suggest routine antibody screening, but the evidence rests on small, retrospective data, so this is a hypothesis to test rather than settled practice.
- **Background needed**: - Temporal lobe epilepsy (TLE): seizures starting in the temporal lobe; drug-resistant cases are sometimes treated by surgically removing the affected tissue (resective surgery).
- Seizure outcome scales: Engel I and ILAE 1-2 are standard grades for "seizure-free or nearly so" after surgery.
- GAD65 antibodies: immune proteins aimed at glutamic acid decarboxylase 65, an enzyme involved in making the calming chemical GABA; they can be linked to autoimmune epilepsy and related conditions such as stiff-person syndrome and cerebellar ataxia.
- Hippocampal sclerosis (HS) type 3: a pattern of scarring in the hippocampus seen on tissue examination.
- Systematic review and PRISMA/PROSPERO: a structured literature search and a registered protocol, which reduce selection bias.
- Retrospective cohort: patients identified from past records, so results can be affected by missing data. · level: research-level

<details><summary>Original abstract</summary>

Background: Resective surgery outcomes in GAD65 antibody-associated temporal lobe epilepsy (GAD-TLE) remain poorly defined due to sparse single-center data. Methods: We conducted a PRISMA-compliant systematic review (PROSPERO: CRD420261401883) of surgically treated GAD-TLE patients and assembled a multicenter cohort through the Epilepsy Surgery Commission of the Italian League Against Epilepsy (LICE). Data were then analyzed separately. Results: We collected 84 patients from the systematic review and 9 from LICE survey; 89% and 90% of the patients were females, respectively. In the systematic review, post-surgical favorable seizure outcome (Engel I/ILAE 1-2) was 15% with median seizure onset 22 years, median age at surgery 29 years, median follow-up 37 months. Associated autoimmune diseases were reported in 61% of patients with available data. GAD65-Ab positivity was known pre-operatively in 26% of patients. Hippocampal Sclerosis (HS) type 3 was overrepresented (12% of histopathology) and tissue inflammation was described in 50% of patients with histological data. In the LICE cohort (median seizure onset 29 years, median age at surgery 36 years, follow-up 58 months), positive seizure outcome was reached in 44% of patients. Autoimmune comorbidity occurred in 56% of patients. GAD-Ab positivity was known pre-operatively in 33% of patients. HS type 3 represented 22% of histopathology and tissue inflammation was described only in 1 patient (11%). Cerebellar-ataxia and stiff-person syndrome have been reported in 8/84 patients of the systematic review and 2/9 patients of the LICE group. Besides GAD65-Ab positivity, neither cohort demonstrated other significant clinical, serological, or radiological predictors of surgical outcome. Conclusions: Epilepsy surgery in GAD-TLE yields unsatisfactory seizure-freedom rates in both the literature and a retrospective Italian cohort compared to TLE patients at large. These results and low pre-operative antibody recognition reinforce the need for routine serological screening for GAD65-Ab especially in women with nonlesional TLE, onset in young adulthood and autoimmune comorbidities.

</details>

## Oncology

Nothing notable this time.

## Health informatics and medical AI

### [Cross-Institutional Validation of Type 2 Diabetes Risk Models: Evaluating Local Feature Attribution Stability and Demographic Subgroup Calibration Across Two Clinical Cohorts](https://www.medrxiv.org/content/10.64898/2026.12.18.26370920v1)
*Thompson, E.* · `health informatics` · medRxiv doi:10.64898/2026.12.18.26370920 v1 · relevance 0.09

- **In one sentence**: A multi-cohort validation of tree-based type 2 diabetes risk models, testing whether patient-level explanations stay stable across lab noise and hospital transfer, and whether predicted probabilities stay calibrated within age and BMI subgroups, with an unsupervised covariance-alignment correction.
- **In plain words**: The paper asks whether computer models that estimate a person's risk of type 2 diabetes, and explain which measurements drove each estimate, still work when moved to a different hospital or when lab measurements are slightly noisy. The authors trained on one public dataset and tested on a second dataset from a hospital in Frankfurt. They found the explanations stayed fairly consistent and discrimination was good, but predicted probabilities were often off in older patients and those with obesity, and a label-free alignment step reduced much of that error.
- **Why it matters**: Hospitals increasingly use such models to decide who gets further testing, so a risk score that is well ranked but poorly calibrated for specific groups could mislead decisions. The paper offers a concrete audit procedure for this, though its evidence comes from two datasets and the text does not show how it would perform in routine clinical use.
- **Background needed**: - Type 2 diabetes: a long-term condition in which blood sugar regulation fails; screening aims to find people at risk early.
- Risk model: a statistical or machine-learning method that turns patient measurements into a probability of having the condition.
- Tree ensembles (random forest, XGBoost): many decision trees combined; common and strong on tabular medical data.
- Explainability (TreeSHAP): a method that assigns each input feature a share of responsibility for one patient's predicted risk.
- Calibration: whether a predicted 30% risk really corresponds to about 30% of such patients having the condition. ECE (expected calibration error) measures the average gap.
- Distribution shift: when new data differ from training data, for example due to different labs, missing-data patterns, or patient mix.
- RBO (rank-biased overlap): a score from 0 to 1 for how similar two ranked lists are, with 1 meaning identical.
- CORAL (correlation alignment): a method that adjusts the new data's feature spread to match the training data, without needing outcome labels.
- TRIPOD+AI: a reporting guideline for prediction-model studies. · level: intermediate

<details><summary>Original abstract</summary>

Clinical prediction models for type 2 diabetes mellitus (T2DM) screening are increasingly deployed alongside post-hoc explainability tools (such as TreeSHAP) to guide diagnostic testing. However, cross-site differences in laboratory assay calibration, missingness mechanisms, and patient demographics can destabilize patient-level feature explanations and induce severe calibration drift within vulnerable clinical subgroups. Methods: Following TRIPOD+AI guidelines, we conducted a multi-cohort clinical validation study across two independent adult patient cohorts totaling N = 2,768 individuals: Cohort 1 (OpenML clinical diabetes cohort; n = 768, 34.9% T2DM prevalence) for model development and controlled shift stress testing, and Cohort 2 (Hospital Frankfurt clinical diabetes cohort; n = 2,000, 34.2% T2DM prevalence) for external cross-institutional validation. Across five stratified splits, we evaluated random forest, XGBoost, histogram-based gradient boosting, and class-weighted logistic regression under seven clinical shift regimes (MCAR, MAR, and compound covariate-missingness shift) and three analytical laboratory measurement noise levels (sigma in {0.01, 0.05, 0.10}). Individual-level explanation consistency was measured via Rank-Biased Overlap (RBO, p = 0.9) and Top-1 clinical driver retention, while subgroup equity across age (<30, 30-49, >=50 years) and World Health Organization body mass index (BMI <18.5, 18.5-24.9, 25-29.9, >=30 kg/m2) strata was evaluated using minimum-support gates (n_g >= 20, >= 5 events per class) and 1,000 paired bootstrap resamples with and without unsupervised Correlation Alignment (CORAL). Results: On Cohort 1, tree ensembles maintained high local TreeSHAP ranking stability across 100 held-out patients, yielding mean RBO of 0.9944 (sigma = 0.01), 0.9743 (sigma = 0.05), and 0.9630 (sigma = 0.10) for random forest, and 0.9711, 0.9652, and 0.9522 for XGBoost. External validation in Cohort 2 (Hospital Frankfurt, n = 2,000) confirmed cross-site attribution robustness (RBO 0.9415-0.9912; plasma glucose and BMI retained as the primary two risk drivers in >91% of patients) and strong discrimination (RF AUROC = 0.8512; XGBoost AUROC = 0.8489), but revealed substantial calibration drift (10-bin ECE = 0.0714-0.0789) that CORAL reduced to 0.0412-0.0445 without target labels. Under compound severe shift, unadapted models exhibited marked probability miscalibration in older adults (>=50 years; ECE = 0.338) and patients with obesity (BMI >=30 kg/m2; ECE = 0.319); unsupervised CORAL reduced subgroup ECE by 68.4% to 78.1% (p < 0.001 via paired bootstrap) while automatically suppressing underpowered strata (BMI <18.5 kg/m2; n = 4). Conclusions: In this multi-cohort validation study of 2,768 patients, tree-ensemble diabetes risk models preserved patient-level TreeSHAP feature rankings across laboratory measurement perturbations and institutional transfer, but exhibited severe subgroup probability miscalibration under distribution shift. Combining RBO stability auditing, support-gated paired-bootstrap subgroup evaluation, and unsupervised covariance alignment provides an actionable governance protocol for safe clinical deployment.

</details>

### [Benchmarking Agentic AI for Clinico-Genomic Data Analysis](https://www.medrxiv.org/content/10.64898/2026.12.17.26370761v1)
*Thiriveedi, L. S. P.; Panageas, K. S.; Schrag, D. et al.* · `health informatics` · medRxiv doi:10.64898/2026.12.17.26370761 v1 · relevance 0.06

- **In one sentence**: A benchmark ("ChatBPC") built from AACR GENIE BPC cancer cohort data tests whether LLM-based coding agents can recognize underspecified clinico-genomic research questions (assess task) and correctly compute answers to fully specified multistep questions (analyze task).
- **In plain words**: Researchers are starting to use AI systems that write and run their own data-analysis code on cancer patient records. This paper presents a test set of 205 research questions built from a large shared cancer genomics dataset, to check whether these AI tools notice when a question is vague and whether they compute correct answers when it is clear. Across ten models, the AIs were better at running well-defined analyses than at spotting vague questions.
- **Why it matters**: As AI agents are used for cancer research analysis, a way to check both their reliability and their ability to flag unclear study designs matters for reproducibility. The text reports only benchmark scores for ten models and does not show how the benchmark performs in real research settings.
- **Background needed**: - Clinico-genomic data: combined clinical records and genetic (tumor sequencing) data from cancer patients.
- AACR Project GENIE BPC: a shared, registration-based dataset of cancer patient genomic data from several institutions.
- Large language model (LLM): an AI system trained on text that can generate and reason about code and language.
- Agentic coding system: an AI that writes code, runs it in an isolated sandbox, and returns results.
- Benchmark: a standard set of tasks with gold-standard answers used to compare systems.
- Cohort denominator, outcome, covariates, statistical analysis plan: the parts of a study design that must be specified before an analysis can be reproduced.
- Development set: a subset of models used to refine the question bank before the main evaluation. · level: research-level

<details><summary>Original abstract</summary>

Background and Scope Agentic coding systems based on large language models (LLMs) are increasingly deployed for data analysis tasks in cancer research, but benchmarks for evaluating their reliability and reproducibility are not widely available. Solution We created a benchmark ("ChatBPC") of clinico-genomic research questions based on the American Association for Cancer Research (AACR) Project GENIE Biopharma Collaborative (BPC) datasets. In an "assess" task, models received a rulebook and a question, without data or tools, and judged whether each of four components (cohort denominator; outcome; independent variables and covariates; statistical analysis plan) needed clarification. In an "analyze" task, a coding agent in an isolated sandbox computed answers to fully specified multistep questions from the cohort data files. Evaluation Ten models, three of which constituted a development set to iteratively refine the question bank, were benchmarked. The benchmark comprised 205 questions across six cohorts including 7,397 unique patients; 53 questions were clear on all four components and formed the multistep analyze task, and 152 were ambiguous. Assess scores ranged from 54.1% to 90.2% and analyze scores from 25.5% to 100.0%. Gemini 4 Neon scored highest on both tasks (assess, 90.2%; analyze, 100.0%). Eight models scored 88.7% or higher on analyze, but their assess scores ranged from 62.6% to 90.2%. For every model, gaps in the statistical analysis plan were the least often detected. Relevance Current models executed fully specified clinico-genomic analyses more reliably than they recognized underspecified research questions. This benchmark provides a way to evaluate both capabilities for reproducible clinico-genomic research. How to Access/Use Benchmarking code: https://github.com/kenlkehl/clin-genomic-analysis-benchmark. Gold-standard answers: https://huggingface.co/datasets/kenlkehl/chatbpc-benchmark (login-gated). Public GENIE BPC data are available after registration through Synapse.

</details>

## Econometrics and applied economics

### [Between AI colonialism and intelligence import substitution: the rent, hold, bargain, or make choices of countries in the AI periphery](https://arxiv.org/abs/2612.29680)
*Martin Hilbert* · `econ.GN` · arXiv:2612.29680v1 · relevance 0.07

- **In one sentence**: A development-theory paper argues that countries on the AI periphery should shift their focus from the terms of trade to the terms of use of generative AI, and maps three routes (hold, bargain, make) away from the default of renting foreign AI services.
- **In plain words**: The paper looks at how poorer countries depend on a few AI companies based in two wealthy centers, which sell generative AI services by usage. It argues the key questions are who may learn from how the service is used, who may stop it, and who gets paid. It describes three routes away from simply renting the service (keeping a local copy of the product, negotiating better terms, or building and exporting local AI), and says most real cases so far still end up renting.
- **Why it matters**: It applies long-standing ideas about center-periphery dependence and import substitution to generative AI, a question that matters for national policy. The text is a conceptual argument; it does not present measured results, so its practical value depends on how the framework is tested in later work.
- **Background needed**: - Center and periphery: a development-economics idea that wealthy economies (the center) shape the terms on which poorer ones (the periphery) trade and depend on them.
- Terms of trade: the prices and conditions at which goods are exchanged; the paper extends this to "terms of use" for AI services.
- Import substitution: a policy of building domestic industries to replace imports, historically used by developing countries.
- Generative AI and tokens: AI models that produce text or other content, usually priced per unit of text processed ("tokens").
- AI colonialism: the paper's term for dependence on foreign AI systems that works without force, partly because users pay with data and attention.
- Sovereignty: here, the capacity to choose the conditions under which an AI system is used. · level: intermediate

<details><summary>Original abstract</summary>

Knowledge distributions between center and periphery have long been at the heart of international development, and now generative AI commodifies knowledge creation itself: it turns data into knowledge at the press of a button, and a few firms in two centers sell it by the token. What can developing countries in the AI periphery do about it? Drawing on development theory, this paper argues that the periphery's question moves from the terms of trade to the terms of use: who may learn from the use, who may withdraw the service, and who is paid. The default, importing the service as offered (rent), leaves all three terms with the AI center, while most users pay in data and attention rather than money: a passive dependence that amounts to AI colonialism without force. Three routes, each with a precedent in development policy, lead away from it: at their furthest, importing the product (hold) manages the dependence, negotiating the terms of use (bargain) with market size or joint action makes it mutual, and import substitution and export (make) bring a country into the AI center, in one layer. As practiced, most cases on record still return to importing intelligence as a digital service, and the routes are complements in a mix that starts with moves every country can make alone and early. Sovereignty over an intelligent machine is the capacity to choose the terms of its use.

</details>

### [Semiparametric Efficiency Bounds for Moment Restriction Models with Time Series Observations](https://arxiv.org/abs/2612.30007)
*Naoya Sueishi* · `econ.EM` · arXiv:2612.30007v1 · relevance 0.05

- **In one sentence**: The paper derives semiparametric efficiency bounds (convolution and local asymptotic minimax) for estimating parameters defined by unconditional moment restrictions from strongly mixing stationary time series, and shows these bounds are sharp within a class of moment-compatible, locally asymptotically normal families.
- **In plain words**: The paper asks whether there are ways to estimate a quantity from time-ordered data that are more precise than the standard optimally weighted GMM method, a question econometricians have long debated. The authors build explicit small "what if" versions of the data-generating process that still satisfy the same averaging conditions and stay stationary, and use them to set limits on how precise any reasonable estimator can be. They also show that, within a certain class of such processes, the estimators with the efficient linear form reach these limits.
- **Why it matters**: The result speaks to a long-standing practical question: whether estimators beyond the GMM class can do better when only moment conditions are assumed. Because the bounds are shown to be sharp only within a restricted class of processes, their reach beyond that class is not established by the text. It is a theory paper, so its value lies in clarifying what is achievable rather than in any applied finding.
- **Background needed**: - Moment restrictions: assumptions that certain averages (expected values) of functions of the data equal zero, without fully specifying the data-generating model.
- GMM (generalized method of moments): a standard estimation method that chooses parameters to make sample moments close to zero, with optimal weighting for precision.
- Stationary time series: data whose statistical properties do not drift over time; strong mixing means distant observations become nearly independent.
- Efficiency bound: a lower limit on the variance (imprecision) any reasonable estimator can achieve.
- Convolution and local asymptotic minimax bounds: two standard formal ways of stating such limits, the first for regular estimators and the second for all estimator sequences under small perturbations.
- Contiguous alternatives: slightly perturbed models that are hard to tell apart from the baseline in large samples.
- Locally asymptotically normal (LAN): an experiment whose likelihood behaves, for small perturbations, like a normal shift model. · level: research-level

<details><summary>Original abstract</summary>

A longstanding question in time series econometrics is whether estimators outside the GMM class can achieve greater precision than the optimally weighted GMM estimator under unconditional moment restrictions. We derive convolution and local asymptotic minimax lower bounds from strongly mixing stationary time series experiments without imposing a specific dynamic model. Our main contribution is a method for constructing explicit local alternatives that are contiguous to the baseline, satisfy the moment restrictions, and preserve stationarity. These alternatives yield a convolution bound for estimators that are regular along them and a local asymptotic minimax lower bound for arbitrary estimator sequences. The Gaussian benchmark underlying both bounds has the same covariance matrix as the asymptotic distribution of the optimally weighted GMM estimator. We also establish sharpness of these bounds within a class of moment-compatible families of stationary processes whose induced experiments are locally asymptotically normal. Within these families, estimators that admit the efficient asymptotic linear representation attain the bounds.

</details>

## Economic theory

### [Tariff Propagation and Strategic Trade Policy in Multimarket Networks](https://arxiv.org/abs/2612.31339)
*Alba Ochoa, Norma Olaizola* · `econ.TH` · arXiv:2612.31339v1 · relevance 0.04

- **In one sentence**: A theoretical model of how a tariff on one firm-market link propagates through a bipartite network of firms and markets with linear demand, quadratic costs, and output-dependent costs, introducing a link-level propagation centrality and characterizing welfare-maximizing tariffs and Nash tariff equilibria.
- **In plain words**: This paper studies how a trade tax (tariff) placed on one firm selling into one foreign market ripples through the whole set of markets that firms serve. The authors model firms and markets as a network and show how the network's shape controls how far the effect travels, how it splits into parts, and whether countries have reason to set tariffs. The text reports that more connected networks raise gross ripple effects but lower the net change in total output, and that a positive tariff can raise global welfare even when all parameters are identical.
- **Why it matters**: Tariffs rarely act on a single market, so a model that tracks spillovers across linked markets speaks to current trade-policy debates. Its claims about when tariffs vanish or settle at a positive level as networks grow are theoretical; the text does not show empirical validation, so how far they apply to real trade data is unclear.
- **Background needed**: - Tariff: a tax on imported goods, which raises the cost of foreign sellers.
- Oligopoly/Cournot-style competition: a few firms choose quantities, and each one's output affects prices and rivals.
- Bipartite network: a graph with two node types (here firms and markets), where edges mark which firm serves which market.
- Linear demand and quadratic costs: simple functional forms that make equilibria solvable in closed form.
- Welfare: a measure of total benefit to consumers and producers; "concave quadratic" means it has a single peak in the tariff level.
- Nash equilibrium: a set of choices where no player gains by changing its choice alone.
- Prohibitive tariff: a tax high enough to push foreign firms out of a market entirely. · level: research-level

<details><summary>Original abstract</summary>

We study how tariffs propagate across interconnected markets when firms compete in several destinations and their production costs depend on total output. Market participation is represented as a bipartite network of firms and markets, and a tariff on a single firm--market link affects quantities across the entire network through two channels: competition within markets and cost linkages across markets. With linear demand and quadratic costs, we characterize equilibrium responses and introduce propagation centrality, a link-specific measure of the total quantity adjustment generated by a marginal tariff change. We show how network structure shapes the distribution of propagation across links and decompose the response to a tariff into own, rival, diversion, and indirect components. As the network becomes more connected, gross propagation rises but the net effect on total output falls. Propagation centrality bounds the indirect welfare effect of a tariff but determines neither its sign nor its size, and a positive tariff can raise global welfare even with homogeneous parameters. When all links remain active, global and national welfare are concave quadratic functions of tariffs, which allows us to characterize welfare-maximizing tariffs and the strategic tariff-setting game. We give a sufficient condition for a Nash equilibrium that rules out every unilateral deviation, including prohibitive tariffs that drive foreign firms out of a market, and show that, as the network grows, equilibrium tariffs may vanish or converge to a positive level, depending on its structure. Network structure shapes both how tariff shocks are transmitted and the incentives to set them.

</details>

## Game theory and algorithmic economics

### [Does Regret Matching Converge in Potential Games?](https://arxiv.org/abs/2612.30801)
*Tingyi Lin, Qingyun Qian, Yichen Shi et al.* · `cs.GT` · arXiv:2612.30801v1 · relevance 0.06

- **In one sentence**: This paper studies whether regret matching (RM) and RM+ learning dynamics converge to Nash equilibria in finite exact potential games, showing convergence under alternating or clipped-regret updates, a bounded-gap counterexample for simultaneous RM with two actions and at least four players, and almost-sure convergence after a random payoff perturbation.</one_liner>
<parameter name="plain">The paper asks whether a simple learning rule, where each player shifts toward actions they wish they had played more often, settles into a stable outcome in games where everyone's incentives are captured by one shared score. It finds that the answer depends on details: taking turns, or resetting negative regret to zero, leads to convergence, while the simultaneous version of plain regret matching can stay away from equilibrium in a constructed example. A small random nudge to payoffs makes convergence happen with probability one.
- **Why it matters**: The text shows the work answers an open question posed by Anagnostides et al. (2026c) about alternating RM and gives negative answers for two other settings, so it sharpens which learning rules are reliable in games. Its wider relevance to multi-agent learning is plausible but the text does not discuss applications.
- **Background needed**: - Nash equilibrium: a situation where no player can gain by changing their own choice alone.
- Nash gap: how far a strategy profile is from being an equilibrium; zero means equilibrium.
- Regret matching: each player tracks how much they regret not having played each action and picks actions in proportion to positive regret.
- RM+: a variant that resets negative regret to zero each step.
- Exact potential game: a game where one shared function tracks every player's change in payoff when they switch actions.
- Simultaneous vs. alternating updates: all players update at once, versus taking turns.
- Mixed equilibrium: players randomize over actions rather than always picking one.
- Almost-sure convergence: convergence with probability one. · level: research-level

<details><summary>Original abstract</summary>

We study regret matching (RM) and RM+ in finite exact potential games with full expected payoffs and zero initial regrets. Taking turns or resetting negative regrets to zero suffices to approach the Nash set. With alternating updates, both rules converge to a single Nash equilibrium. With simultaneous updates, the squared Nash gaps under RM+ are summable. For simultaneous RM we construct a common-payoff game with two actions per player where, from uniform play, the Nash gap stays bounded away from zero. Such an example requires at least four players. We turn the time spent near each profile into a lower bound on the Nash gap in a larger game. If action payoffs are perturbed once by a vector with a joint density, both simultaneous rules converge almost surely to a single Nash equilibrium. With payoffs evaluated against opponents' draws, there is a positive probability that strategies reach a mixed equilibrium after one round while no draw is a pure equilibrium. Our convergence theorem resolves the open question of Anagnostides et al. (2026c) on alternating RM. We give negative answers for realized play (Marden et al., 2007) and for simultaneous RM in congestion games with full expected payoffs (Kleinberg et al., 2009).

</details>

### [Computing Near-Optimal Auctions with Linear-Size Menus](https://arxiv.org/abs/2612.30903)
*Tingyi Lin, Yichen Shi, Hongrui Xie* · `cs.GT` · arXiv:2612.30903v1 · relevance 0.06

- **In one sentence**: For a seller facing one buyer with additive values over m independent items, the paper shows a menu of about (1-ε)m options suffices for near-optimal revenue, computable in polynomial time, improving a prior exponential bound and resolving two parts of an open problem.
- **In plain words**: This paper asks how many different price options a seller must offer one buyer, so that the seller still earns close to the best possible revenue, and how quickly those options can be computed. The authors show that a number of options proportional to the number of items is enough, and that a method exists to find them in polynomial time, meaning the running time grows at a manageable rate as the problem gets larger. Earlier work had only given a bound that grew exponentially.
- **Why it matters**: It settles two specific open questions posed by Babaioff, Gonczarowski and Nisan, so it narrows a known gap in the theory of how sellers should price bundles of goods. The text does not say how these results affect real pricing practice, so any wider application is unclear from this text alone.
- **Background needed**: - Additive buyer: the buyer's value for a bundle is the sum of its items' individual values.
- Menu: a list of options, each giving a price and a probability of receiving each item (a randomized "lottery" over items).
- Revenue-optimal auction: the mechanism that gives the seller the highest expected income; finding it exactly can be very complicated.
- Relative loss ε: the allowed fractional shortfall from optimal revenue; here 0 < ε < 1.
- Menu size: how many options are needed; the paper's worst-case bound is about (1-ε)m for m items.
- Polynomial time: an algorithm whose running time grows like a fixed power of the input size.
- Independent items with unbounded support: item values are unrelated to each other and can take arbitrarily large values. · level: research-level

<details><summary>Original abstract</summary>

How many options does a seller need to earn nearly optimal revenue from one additive buyer, and how long does it take to find them? We show that a linear number of options suffices for every fixed relative loss. Given a finite list of rational values and probabilities for each item, we can find the menu in polynomial time for any fixed loss. The degree of the polynomial is independent of the loss. The buyer values a set at the sum of its item values. Each option specifies a price and a delivery probability for each item. The \(m\) item values are independent and may have different distributions with unbounded support. We assume positive finite optimal revenue. At fixed relative loss \(0<\varepsilon<1\), the worst-case minimum menu size is \((1-\varepsilon+o(1))m\). This improves the exponential upper bound of Babaioff, Gonczarowski, and Nisan [BGN17] and answers both parts of their Open Problem 1.6.

</details>

## Mathematical finance

### [FNUG: Factor-Neutral Update Gating for Anchored Option Hedging](https://arxiv.org/abs/2612.30542)
*Tenghan Zhong, Yuxuan Ouyang, Keyuan Wu* · `q-fin.RM` · arXiv:2612.30542v1 · relevance 0.04

- **In one sentence**: FNUG learns bounded, trust-gated, delta-vega-neutral updates around a least-squares delta-vega hedge for S&P 500 option books, trained with a tail-loss and anchor-underperformance objective and evaluated on daily 2018-2025 SPX data.
- **In plain words**: The paper looks at how to hedge a portfolio of stock-index options, meaning how to adjust holdings so that the portfolio's risk stays small. The classic hedge uses only a few simple sensitivity numbers, while a neural network could use the full set of quoted option prices but may trade too much and drift away from the classic rules. The authors let the network make only small corrections to the classic hedge, keep those corrections within the classic hedge's constraints, and scale them by a confidence gate; they report lower tail risk (CVaR at 95%) than the classic hedge in their tests.
- **Why it matters**: Hedging tail losses is a practical concern for option desks, and the paper offers a way to add machine learning while keeping it tied to a familiar benchmark. The reported gains come from one dataset (SPX options, 2018-2025) with specific cost and bootstrap tests, so they should be read as results on that setup rather than as a general proof that the method will work elsewhere.
- **Background needed**: - Option hedging: adjusting positions in options and the underlying asset to reduce exposure to market moves.
- Delta and vega: sensitivities of an option's value to the underlying price (delta) and to implied volatility (vega).
- Least-squares hedge: a classical hedge that fits weights to match risk sensitivities in a least-squares sense.
- Implied volatility (IV) grid: option prices converted into volatilities and organized on a fixed grid of strikes and maturities.
- CVaR95: the average loss in the worst 5% of cases, a measure of tail risk.
- Null space projection: restricting an adjustment so it does not change the protected risk sensitivities.
- Moving-block bootstrap: a resampling method that respects time dependence in data to test whether a difference is significant.
- Transaction costs and turnover: the trading expense and the amount of trading incurred by a strategy. · level: research-level

<details><summary>Original abstract</summary>

Daily option chains contain rich cross-sectional information, but classical delta-vega hedges summarize the market through only a few local sensitivities. Neural policies can exploit the broader quote set, but unconstrained policies may overtrade and depart from classical delta-vega controls. We propose Factor-Neutral Update Gating (FNUG), which learns controlled hedge-set updates around a least-squares delta-vega hedge (LSDeltaVega) from irregular sets of observed option-chain quotes. The learned quote-set state enters only through a bounded adjustment, projected toward the delta-vega null space and scaled by a trust gate. The objective penalizes both tail loss and anchor-relative underperformance, keeping the learned update accountable to the classical hedge. We evaluate FNUG on daily S&P 500 Index (SPX) option data from 2018-2025, using observed marks, spreads, and transaction costs across three liability families, cost levels, and random seeds. In the primary at-the-money (ATM) call setting, FNUG reduces $\mathrm{CVaR}_{95}$ relative to LSDeltaVega by 16.9%, a gain that remains significant under a paired moving-block bootstrap. The same bootstrap test supports improvement over the plain anchored-residual QiaoResidual-LS baseline. Across all 27 liability-cost-seed settings, FNUG has lower $\mathrm{CVaR}_{95}$ than LSDeltaVega. Against the strongest fixed implied-volatility (IV) grid comparator, IVGrid-HedgeSet, FNUG has lower $\mathrm{CVaR}_{95}$ in 22/27 matched evaluations, with an average $\mathrm{CVaR}_{95}$ difference of -0.0064 across matched settings. In the primary setting, FNUG also has lower trading cost and turnover than IVGrid-HedgeSet. Overall, the results support factor-neutral gated updating as a way to reduce hedging tail risk without relaxing classical delta-vega control.

</details>

### [Stop-Gradient Compound BSDEs for Path-Dependent Optimal Stopping: Interface Bias and Error Analysis](https://arxiv.org/abs/2612.29968)
*Junqi Yin* · `q-fin.CP` · arXiv:2612.29968v1 · relevance 0.03

- **In one sentence**: The paper analyzes a stop-gradient training scheme for compound BSDEs (neural-network-based solvers for path-dependent optimal stopping), deriving how interface bias propagates, a-posteriori error bounds, and a log-signature-based error decomposition, tested on a four-date Bermudan put.
- **In plain words**: The paper studies a way of training neural-network solvers for problems where you must decide when to stop, such as when to exercise an option whose value depends on the price history. When a problem is split into several time segments, the starting value of each segment also appears in the target of the segment before it, and differentiating through that link can bias the answer. The authors show that holding those links fixed during training removes the bias under stated conditions, and on a four-date Bermudan put example the relative error in the initial value drops from 3.53% to 0.084%.
- **Why it matters**: Pricing early-exercise options with path dependence is a practical problem in quantitative finance, so a cleaner training scheme with error bounds could matter for that use. The evidence here is a single small numerical example as described in the text, so its general reach is not yet clear.
- **Background needed**: - Optimal stopping: choosing the time to take an action (e.g., exercise an option) to maximize expected payoff.
- Bermudan option: an option that can be exercised only on a fixed set of dates.
- Backward stochastic differential equation (BSDE): an equation that defines a random quantity by working backward from a terminal condition; used to price and hedge derivatives.
- Compound BSDE: a BSDE split into consecutive time intervals, where each interval's starting value feeds into the previous interval's target.
- Stop-gradient: a training trick in which certain quantities are treated as constants when computing gradients.
- Residual: the mismatch between a neural approximation and the equation it should satisfy; training minimizes it.
- Log-signature: a compact summary of a path's shape, here used to capture path history with finitely many features.
- A posteriori bound: an error guarantee computed from the trained solution's residuals, without knowing the exact answer. · level: research-level

<details><summary>Original abstract</summary>

In a compound backward stochastic differential equation (BSDE), the starting value of each interval after the first also enters the terminal target of the preceding interval. When the interval residuals are minimized simultaneously, differentiating through this continuation target adds a term involving the preceding residual to the stationarity equation, which can bias the initial value. We derive an exact propagation formula for how local errors accumulate across an arbitrary number of interfaces. Holding the continuation targets fixed during differentiation (a stop-gradient update) recovers the conditional recursion at stationarity whenever the starting values can be varied independently in all bounded observable directions. A posteriori bounds then control the value process, the martingale integrand, and the primal--dual gap in optimal stopping directly by the full residual loss. For path-dependent problems, we characterize the information retained by truncated log-signatures and establish an overall error bound accounting for time discretization, path monitoring, information truncation, and neural approximation. On a four-date Bermudan put, stop-gradient training reduces the relative initial-value error from $3.53\%$ to $0.084\%$ despite a larger test residual sum.

</details>

## Financial markets

### [Risk-Budgeted Mean-Variance Portfolios](https://arxiv.org/abs/2612.29469)
*Bernardo Freitas Paulo da Costa, Raul Riva, Rodrigo Targino* · `q-fin.PM` · arXiv:2612.29469v1 · relevance 0.10

- **In one sentence**: The paper proposes a portfolio construction method that adds minimum expected return and maximum volatility constraints to a risk budgeting problem, yielding a convex program with a unique solution and a cost curve linking risk-budget deviation to expected return.
- **In plain words**: Investors often build portfolios in one of two ways: chasing the highest expected returns, which tends to pile risk into a few holdings, or spreading risk evenly across holdings, which ignores returns. This paper proposes a blend of the two: a portfolio that targets a set share of risk for each asset while requiring a minimum expected return and capping overall volatility. In out-of-sample tests on U.S. stocks, industry portfolios, and multi-asset ETFs, the authors report higher average returns than risk parity, with much lower turnover and concentration than standard mean-variance portfolios.
- **Why it matters**: Mean-variance and risk parity are both widely used in practice, so a method that combines return targets with explicit risk sharing could matter for portfolio design. The cost curve, which shows how much risk-budget fit is given up per extra unit of expected return, is a useful way to read the trade-off; its practical value depends on how robust the reported out-of-sample gains are, which the summary alone cannot verify.
- **Background needed**: - Expected return: the average gain an investment is forecast to earn.
- Volatility (risk): how much returns swing, usually measured as standard deviation.
- Mean-variance portfolio: picks asset weights to trade off expected return against variance; known to be sensitive to estimation errors and often concentrated.
- Risk budgeting: sets each asset's share of total portfolio risk to a target, ignoring expected returns.
- Risk parity: a special case of risk budgeting where every asset contributes equal risk.
- Convex optimization: a class of mathematical problems that can be solved reliably and have a single best answer under the stated conditions.
- Out-of-sample test: evaluating a strategy on data not used to design it.
- Turnover: how much the portfolio must be traded over time; high turnover means high trading costs. · level: intermediate

<details><summary>Original abstract</summary>

Mean-variance portfolios exploit expected returns but concentrate risk, while risk budgeting controls how risk is shared but ignores expected returns. We propose the Risk-Budgeted Mean-Variance (RBMV) portfolio, which adds a minimum expected return and a maximum volatility to the risk budgeting problem. The resulting program is convex, has a unique solution when feasible, and nests risk budgeting. The portfolio's distance to the risk budget traces a cost curve showing how much risk budgeting is given up for each extra unit of expected return. Out of sample, in U.S. stocks, industry portfolios, and multi-asset ETFs, RBMV earns higher average returns than risk parity, with much lower turnover and concentration than mean-variance portfolios.

</details>

### [Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book](https://arxiv.org/abs/2612.31148)
*Sreraman Muralidharan* · `cs.LG` · arXiv:2612.31148v1 · relevance 0.08

- **In one sentence**: The paper proposes and compares three deep learning variants of the DeepLOB limit-order-book model (separated price/volume streams, volatility-gated conditioning, and sparse attention) for predicting short-term mid-price moves on the FI-2010 dataset.
- **In plain words**: The paper looks at whether a computer model can guess which way the middle price of a stock will move in the next few trades, using the list of buy and sell orders waiting in the market. It tests three new versions of an existing model, each changing one part of how the data is handled. The text reports that one version (PVSLOB) scored higher than the baseline at the longest horizon, and another (VGLOB) gave the largest gain at the shortest horizon.
- **Why it matters**: Short-term price prediction from order book data is a core question in market microstructure, the study of how trading actually happens. The reported gains are modest in size and come from a single benchmark dataset, so they show a comparison on one setup rather than a proven improvement for real trading.
- **Background needed**: - Limit order book (LOB): the live list of buy and sell orders at different prices and sizes for a stock.
- Mid-price: the average of the best buy and best sell price.
- DeepLOB: a widely used neural network baseline for this prediction task.
- FI-2010: a public benchmark dataset of order book data from Finnish stocks.
- Prediction horizon: how many events (trades or order updates) ahead the model predicts.
- Macro-F1: an accuracy-style score averaged across up, down and no-change classes; higher is better.
- Feature-wise linear modulation (FiLM): a way of letting one set of inputs scale and shift the internal features of a network.
- Sparse attention: a mechanism letting a network focus on a few relevant past time steps rather than all of them.
- Random seeds: repeated runs with different starting randomness, used to check results are stable. · level: research-level

<details><summary>Original abstract</summary>

The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics. Price volume separated LOB (PVSLOB) separates price, volume and derived features into independent streams with stream-specific normalization. Volatility gated LOB (VGLOB) conditions the learned representation on bid--ask spread and order book imbalance through feature-wise linear modulation. Sparse attention LOB (SAL) introduces sparse self-attention between the DeepLOB backbone and its recurrent layer. All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. We identify the models that perform the best across the three horizons. PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon.

</details>

## Signal processing

### [An Open Event-Frame Dataset for Free-Space and Underwater Optical Communications](https://arxiv.org/abs/2612.30090)
*Da Huang, Yapeng Xie, Chengwei Fang et al.* · `eess.SP` · arXiv:2612.30090v1 · relevance 0.06

- **In one sentence**: A hybrid event-frame dataset of 50 on-off keying optical communication recordings across nine bit rates, several distances and lighting conditions, collected in free-space and underwater channels with event-based cameras.
- **In plain words**: This paper releases a collection of recordings in which light is switched on and off to send digital data, and a special camera picks up the signal. The recordings were made through air and through water, at different speeds, distances, and under different room lighting and light sources. The aim is to give researchers a shared set of examples for studying how these cameras behave in such links.
- **Why it matters**: Optical camera communication uses ordinary or specialised cameras to receive data sent by light, which could matter for underwater links where radio performs poorly. The text does not report any results or performance comparisons, so its practical impact is uncertain beyond providing data for others to use.
- **Background needed**: - On-off keying (OOK): sending data as rapid light on/off pulses, like a simple blinking code.
- Bit rate: how many on/off bits are sent per second.
- Event-based camera: a sensor that reports only pixels whose brightness changes, instead of taking full frames at fixed intervals.
- Frame camera: a conventional camera that records complete images at regular intervals.
- Optical camera communication (OCC): using a camera as the receiver for light-based data.
- Free-space vs underwater channel: the path the light travels through, either air or water.
- Dataset: a published collection of recordings for others to analyse and model. · level: intermediate

<details><summary>Original abstract</summary>

This work presents a hybrid event-frame optical communication dataset comprising 50 on-off keying (OOK) recordings across nine bit rates, varying transmission distances, and diverse ambient lighting conditions. The recordings were collected in both free-space and underwater optical channels using different light sources to enhance dataset diversity. The dataset enables the analysis and modeling of event-based camera characteristics across various optical camera communication (OCC) scenarios.

</details>

### [Physics-Guided Neural Surrogates for Tree-Canopy Electromagnetic Responses in Sub-6 GHz Wireless Ray Tracing](https://arxiv.org/abs/2612.29656)
*Saif Ur Rahman, Rafid Umayer Murshed, Elahe Soltanaghai* · `cs.LG` · arXiv:2612.29656v1 · relevance 0.06

- **In one sentence**: FoliaRT is a neural-network surrogate, trained on a tractable multiple-scattering electromagnetic model, that predicts how tree canopies transmit, absorb, and scatter sub-6 GHz radio waves so it can be plugged into standard site-specific ray tracers such as SionnaRT.
- **In plain words**: Radio signals from cell towers or drones lose strength and bounce around when they pass through trees, and common prediction software handles foliage too crudely. This paper builds a fast learned model of tree canopies that is trained on detailed physics simulations and can be dropped into existing coverage-prediction tools. The authors report that it runs in milliseconds and, on one set of real drone measurements, cut the median received-power prediction error from 4.2 dB to 2.0 dB.
- **Why it matters**: Vegetation is a common source of error in wireless coverage planning, so a faster and more physically grounded canopy model could matter for network planning and drone communications. The reported gains come from the authors' own evaluation on one AERPAW measurement dataset, so how well they generalize to other forests and sites is not shown in the text.
- **Background needed**: - Ray tracing: simulating radio waves as straight-line paths that reflect, diffract and scatter off objects in a 3D map of a site.
- Sub-6 GHz: lower-frequency radio bands (below 6 GHz) used by cellular and Wi-Fi networks.
- Full-wave electromagnetic simulation: very accurate but slow numerical solution of Maxwell's equations; too costly for whole city-scale scenes.
- Scattering vs. attenuation: attenuation is simple loss of signal strength; scattering is signal being redirected in other directions, which simple models often ignore.
- Surrogate model: a fast learned approximation trained on outputs of slower physics simulations.
- Decibel (dB): a logarithmic unit of signal power; a lower error in dB means a closer prediction.
- ITU-R vegetation model: a standard empirical model from the International Telecommunication Union for loss through foliage.
- AERPAW: a US research testbed for aerial (UAV) wireless experiments. · level: research-level

<details><summary>Original abstract</summary>

Accurately modeling radio propagation through vegetation is essential for wireless coverage prediction and network planning. However, conventional ray tracers often rely on simplified foliage representations that primarily account for attenuation, overlooking the directional scattering caused by electromagnetic interactions within tree canopies. Detailed electromagnetic simulations can capture these interactions but are computationally prohibitive for large-scale wireless scenes. We present FoliaRT, a reusable neural canopy representation that enables efficient, physics-informed vegetation modeling in site-specific ray tracing. FoliaRT first develops a tractable multiple-scattering model to generate electromagnetic responses across diverse canopy structures and incident wave conditions. Using these responses, we train a morphology-conditioned neural model, the learned canopy portal, that predicts transmission, absorption, and directional scattering without requiring detailed foliage reconstruction. Unlike scene-specific neural wireless models, FoliaRT can be integrated into different 3D environments through conventional ray-tracing frameworks such as SionnaRT. We evaluate FoliaRT against full-wave electromagnetic simulations, held-out canopy states, and real-world wireless measurements. FoliaRT computes a canopy response in a few milliseconds, up to 35,000 times faster than our electromagnetic scattering model. In an end-to-end evaluation using real-world AERPAW UAV measurements, FoliaRT reduces median received-power prediction error by 53%, from 4.2 dB with conventional ITU-R vegetation modeling to 2.0 dB.

</details>

## Audio and speech

### [Latency Controllable Speech Enhancement](https://arxiv.org/abs/2612.30650)
*Hiroshi Sato, Takafumi Moriya, Tsubasa Ochiai et al.* · `eess.AS` · arXiv:2612.30650v1 · relevance 0.05

- **In one sentence**: A causal speech enhancement model is extended with Latency Control Adapters and trained with intra-batch multi-latency training, so one model can run in seven lookahead (latency) modes while keeping inference MACs constant and cutting stored parameters by 76%.
- **In plain words**: Devices that clean up speech in real time face a trade-off: waiting longer to see upcoming sound gives cleaner audio but adds delay, and hearing aids need very little delay while phone calls can tolerate more. Usually a separate model must be built for each delay budget. This paper proposes one model with small adapter modules that let it switch how far ahead it looks, and reports that a single such model covers seven delay settings.</plain>
<parameter name="why">The text reports that one model beats separate per-latency models on enhancement quality while storing far fewer parameters, which matters for memory-limited devices such as hearing aids. The text does not say how it performs on real hardware or against other methods, so its wider significance is unclear from this summary alone.</plain>
<parameter name="background">- Speech enhancement: removing noise and interference from recorded or streamed speech.
- Streaming / causal model: processes audio as it arrives, using only past sound and a limited window of near-future sound.
- Latency and lookahead: the delay added by waiting for future audio; more lookahead usually means better quality but more delay.
- MACs (multiply-accumulate operations): a rough measure of computing work per inference step.
- Adapters: small add-on modules that adjust a large trained network without retraining all of it.
- Multi-latency training: training one model on several latency settings at once so it works across them.
- **Background needed**:  · level: research-level

<details><summary>Original abstract</summary>

Streaming speech enhancement must meet latency budgets ranging from a few milliseconds (for hearing devices) to hundreds of milliseconds (for telephony/offline applications). Since latency-quality is a trade-off, an enhancer should exploit as much lookahead as the budget allows; yet most neural models are trained for a single fixed lookahead, so multiple budgets usually require multiple full models. We propose a latency-controllable speech enhancement framework consisting of a causal enhancement model augmented with Latency Control Adapters (LCAs) that allow switching the model's latency by changing how much future context it can exploit. With intra-batch multi-latency training, one LCA model supports seven latency modes; it surpasses per-latency models in enhancement quality, maintains constant inference MACs, and reduces stored parameters by 76 %.

</details>

### [Musical Concepts in the Latent Space of Symbolic Music LLMs](https://arxiv.org/abs/2612.30933)
*Federico Simonetta, J. J. Morgado-Vega, Esteban \maketitle* · `cs.SD` · arXiv:2612.30933v1 · relevance 0.04

- **In one sentence**: The paper tests whether embeddings from pretrained symbolic-music models (ARIA, CLaMP3) contain linear directions for musical properties such as chronology, valence, arousal, and pitch, using an anchor-based one-dimensional projection and compares them with handcrafted musif descriptors.
- **In plain words**: Music AI models turn a piece of written music (MIDI notes) into a list of numbers, and this paper asks whether those numbers line up with musical qualities like how old a piece is, how happy or energetic it sounds, or how high its pitch is. The authors pick a few labeled examples to define a single line through that number space and then read off where other pieces fall along it. On their test sets, the model-based numbers did better than traditional hand-computed music features for several of these qualities, though the evaluation is limited to the datasets and settings described.
- **Why it matters**: It suggests that large pretrained music models organize musical meaning in a way that can be read out with very little labeled data, which is useful for music analysis and retrieval. Its wider significance depends on how well these results hold on other datasets and tasks, which the summary does not show.
- **Background needed**: - Embedding: a list of numbers a model produces to represent an input (here, a MIDI file).
- Symbolic music: music stored as notes, pitches, and timings (like MIDI), not audio.
- Pretrained model: a model trained on large data before being applied to a new task; ARIA and CLaMP3 are such music models.
- Handcrafted descriptors: features computed by hand-designed rules (musif, jSymbolic, music21).
- Linear readout / projection: a simple straight-line score taken from the embedding space.
- Spearman correlation: a score of how well two rankings agree, from -1 to 1; higher means better rank recovery.
- Valence and arousal: psychology terms for how positive and how energetic a piece sounds.
- Anchors: the small set of labeled examples used to define the axis. · level: intermediate

<details><summary>Original abstract</summary>

Pretrained symbolic-music models output embedding spaces whose geometry may reflect musically meaningful dimensions. We test this idea with an anchor-based projection method that builds a one-dimensional axis from a small set of labeled examples and predicts target values from positions along that axis. We compare handcrafted symbolic descriptors extracted with musif (which includes jSymbolic and music21 features) against global MIDI embeddings from the pretrained ARIA and CLaMP3 models. We evaluate four continuous axes: composition chronology, valence, arousal, and pitch. Model selection uses a grid search over anchor-selection rules, anchor cardinality, representation-space transformations, and projection variants, with validation based on Spearman correlation. On music LLM embeddings, our method improves rank recovery on most settings while typically selecting simpler pipelines and smaller anchor sets. On ASAP chronology, embeddings reach Spearman 0.93 versus 0.72 for handcrafted descriptors. On VG-MIDI, embeddings improve valence to 0.76 compared with 0.50 and arousal to 0.76 compared with 0.60. On the controlled synthetic pitch set, where duration and velocity vary, the pitch ordering is recovered almost perfectly (Spearman 0.96). In other words, the embedding space already contains directions that 2 to 28 samples can expose with a simple linear readout. Across representations, both ARIA and CLaMP3 C2 embeddings outperform musif traditional features for predicting arousal/valence and music composition year. The source code is available at: https://github.com/LaudareProject/music_llm_understanding.

</details>

## Control systems

### [Sparsity-Promoting Redistributive Battery Cell Balancing via Model Predictive Control](https://arxiv.org/abs/2612.30072)
*Khoa V. H. Vu, Luke Nuculaj, Nghia Van Vo et al.* · `eess.SY` · arXiv:2612.30072v1 · relevance 0.15

- **In one sentence**: The paper adds an l1-regularized, sparsity-promoting term to a minimum-time model predictive control scheme for redistributive state-of-charge balancing in cell-to-stack battery topologies, and analyzes exact finite-time balancing, a relaxed balancing constraint, and convergence and time bounds.
- **In plain words**: Battery packs are made of many cells whose charge levels drift apart, and balancing circuits move charge between cells to even them out. This paper designs a controller that plans these transfers so that fewer transfer links are switched on at once, while still bringing the cells into balance. The authors prove the method reaches exact balance in finite time in the basic case, and describe a relaxed version that trades a small allowed leftover imbalance for more flexibility.
- **Why it matters**: Balancing with fewer active links could reduce switching and losses in battery management, which matters for large packs such as those in electric vehicles and grid storage. The text does not report experiments or hardware results, so practical benefit is not established here.
- **Background needed**: - State of charge (SOC): how full a battery cell is, similar to a fuel gauge.
- Cell balancing: moving charge between cells so they all reach similar SOC.
- Redistributive balancing: charge is passed between cells directly, rather than dissipated as heat.
- Cell-to-stack topology: cells exchange charge through links to a shared stack-level structure.
- Model predictive control (MPC): at each step, the controller optimizes a plan over a short future horizon and applies the first step, then repeats.
- l1 regularization: a penalty on the sum of absolute values that pushes many commands to exactly zero, giving a sparse (few-active-links) solution.
- Finite-time convergence: reaching the goal in a bounded number of steps rather than only approaching it asymptotically. · level: research-level

<details><summary>Original abstract</summary>

This paper develops sparsity-promoting model predictive control (MPC) for redistributive battery cell state-of-charge (SOC) balancing. Starting from a conventional minimum-time formulation, we introduce an $\ell_1$-regularized objective to promote balancing commands with fewer active links. We show that the exact regularized MPC still achieves exact balancing in finite time. For the cell-to-stack topology considered here, the maximum number of simultaneously inactive links under exact balancing equals the largest number of cells sharing the same capacity-weighted SOC deviation from the balanced state. If these deviations are pairwise distinct, at most one link can be inactive. To overcome this restriction, we introduce a relaxed balancing constraint that enlarges the feasible set while maintaining a prescribed bound on the residual SOC imbalance. The relaxed formulation yields a strictly smaller optimal regularized objective at every nonbalanced state with positive relaxation tolerance. We further show that persistent relaxation prevents exact finite-time balancing, while for homogeneous battery packs, vanishing tolerances guarantee convergence of the imbalance to zero. We derive two upper bounds on the time and MPC iterations required to achieve prescribed balancing accuracy: an explicit bound for geometrically decaying tolerances and a recursively computable bound for general vanishing tolerance sequences. Complementary lower bounds are also established.

</details>

### [Power Grid Representation for Large Language Models: A Case Study on Voltage Control](https://arxiv.org/abs/2612.29486)
*Juliane Meyer zu K\"ocker, Jonas Augustin, Rico Schrage et al.* · `eess.SY` · arXiv:2612.29486v1 · relevance 0.07

- **In one sentence**: The paper studies how different ways of encoding power grid measurements and topology affect how well large language models can solve a voltage control task, benchmarked against a conventional optimal power flow solver across two grid sizes, seven representations, and two models.
- **In plain words**: Electric grids must keep voltages within safe limits, and standard optimization software can be rigid when something unexpected happens. This paper asks whether large language models, which reason over text, can help with that task if the grid's readings and layout are written out in different formats. The authors tested seven ways of presenting the data and found that the format and the choice of model both noticeably change the answer quality and how long it takes; using JSON (a structured, labeled data format) consistently beat plain text.
- **Why it matters**: It tests whether language models can act as a practical aid for grid operators, a question that is still open. Its practical value depends on how reliable and fast such models are compared with conventional solvers, which the summary alone does not establish.
- **Background needed**: - Voltage control: adjusting equipment so voltage stays within safe ranges across an electric network.
- Optimal power flow (OPF): a standard optimization calculation that finds the cheapest or safest settings for a grid; used here as the baseline.
- Topology: how the grid's components (buses, lines, transformers) are connected.
- Large language model (LLM): an AI system trained on text that generates answers from written prompts.
- Data representation: the way grid numbers and connections are written into the prompt, such as plain text or JSON. · level: intermediate

<details><summary>Original abstract</summary>

Power system operation requires handling complex physical constraints and responding to unexpected events, where optimization-based tools may not always provide practical guidance. Large language models (LLMs) offer a new way to reason about such situations using natural-language descriptions of system states. In this paper, we explore different ways to represent power grid data (measurements and topology) as a basis for solving an operational task, here voltage control, using LLMs. We compare the results with a baseline solution obtained with a conventional optimal power flow solver. In our study, we include two differently sized power grids, seven data representation choices, and two large language models. Our experiments indicate that both representation format and model selection significantly affect solution quality and runtime. In particular, using JSON as the grids' structural representation consistently outperforms plain text.

</details>

## Fetch statistics

| Topic | Fetched | New | Selected |
|---|---|---|---|
| Probability | 46 | 41 | 2 |
| Differential geometry | 43 | 40 | 2 |
| Partial differential equations | 65 | 63 | 2 |
| Harmonic analysis | 40 | 37 | 2 |
| Complex analysis | 11 | 9 | 2 |
| Operator algebras and spectral theory | 15 | 13 | 2 |
| Algebra | 37 | 35 | 2 |
| Representation theory | 14 | 11 | 2 |
| Number theory | 34 | 32 | 2 |
| Algebraic geometry | 42 | 39 | 2 |
| Topology | 27 | 24 | 2 |
| Dynamical systems | 25 | 23 | 2 |
| Combinatorics | 88 | 86 | 2 |
| Numerical analysis | 39 | 35 | 2 |
| Logic and foundations | 13 | 10 | 2 |
| Mathematical physics | 43 | 37 | 2 |
| Optimization and control | 42 | 38 | 2 |
| Statistics theory | 15 | 13 | 2 |
| Statistical methods and applications | 35 | 32 | 2 |
| AI industry news | 33 | 23 | 5 |
| Model architectures and training | 80 | 75 | 2 |
| Machine learning theory | 10 | 6 | 2 |
| Large language models | 67 | 63 | 2 |
| Computer vision | 156 | 154 | 2 |
| Reinforcement learning | 35 | 32 | 2 |
| AI safety and alignment | 32 | 28 | 2 |
| Interpretability | 4 | 2 | 2 |
| AI for mathematics | 11 | 9 | 2 |
| Robotics and embodied AI | 94 | 91 | 2 |
| Security and cryptography | 61 | 59 | 2 |
| Algorithms and complexity | 38 | 35 | 2 |
| Programming languages and formal methods | 26 | 21 | 2 |
| Systems and networking | 58 | 56 | 2 |
| Human-computer interaction | 33 | 31 | 2 |
| Information theory | 33 | 28 | 2 |
| High-energy theory and gravity | 100 | 97 | 2 |
| Statistical physics | 42 | 38 | 2 |
| Condensed matter | 73 | 70 | 2 |
| Particle physics | 70 | 66 | 2 |
| Nuclear physics | 18 | 15 | 2 |
| Quantum information and computing | 123 | 112 | 2 |
| Optics and atomic physics | 42 | 40 | 2 |
| Fluids and plasma | 24 | 22 | 2 |
| Biological physics | 6 | 2 | 1 |
| Climate, atmosphere and Earth | 14 | 11 | 2 |
| Cosmology | 28 | 25 | 2 |
| Galaxies | 34 | 32 | 2 |
| Exoplanets and planetary science | 15 | 13 | 2 |
| High-energy astrophysics | 25 | 20 | 2 |
| Stars and the Sun | 24 | 22 | 2 |
| Chemical physics | 15 | 12 | 2 |
| Materials science | 53 | 49 | 2 |
| Soft matter and polymers | 17 | 15 | 2 |
| AI for chemistry and materials | 20 | 15 | 2 |
| Biochemistry | 18 | 13 | 2 |
| Pharmacology and drug discovery | 4 | 2 | 0 |
| Computational and systems biology | 70 | 64 | 2 |
| Neuroscience | 57 | 55 | 2 |
| Genetics and genomics | 28 | 24 | 2 |
| Cell and molecular biology | 36 | 31 | 2 |
| Immunology and microbiology | 61 | 55 | 2 |
| Cancer biology | 16 | 12 | 1 |
| Ecology and evolution | 58 | 53 | 2 |
| Plant biology | 11 | 8 | 2 |
| Bioengineering and synthetic biology | 19 | 14 | 2 |
| Mathematical biology (arXiv) | 14 | 12 | 2 |
| Epidemiology | 23 | 18 | 2 |
| Infectious diseases | 8 | 3 | 2 |
| Public and global health | 18 | 14 | 2 |
| Psychiatry and neurology | 33 | 29 | 2 |
| Oncology | 7 | 4 | 0 |
| Health informatics and medical AI | 14 | 11 | 2 |
| Econometrics and applied economics | 20 | 13 | 2 |
| Economic theory | 8 | 6 | 1 |
| Game theory and algorithmic economics | 13 | 10 | 2 |
| Mathematical finance | 8 | 4 | 2 |
| Financial markets | 18 | 11 | 2 |
| Signal processing | 28 | 25 | 2 |
| Audio and speech | 5 | 3 | 2 |
| Control systems | 41 | 37 | 2 |

<!-- {% endraw %} -->
